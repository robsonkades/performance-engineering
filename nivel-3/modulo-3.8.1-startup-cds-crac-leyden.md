# Módulo 3.8.1 — Startup: CDS, AppCDS, CRaC e Project Leyden

## 1. Motivação

JVM startup lento (2-15 segundos) mata:
- **Serverless (AWS Lambda, Knative):** cold start > 5s → timeout ou SLA violado
- **CLIs em Java:** 500ms para `java --version` → usuários fogem para Go/Rust
- **Kubernetes:** pod reinicia sob scale, startup lento → requests perdidos no boot
- **CD pipelines:** testes de integração lentos por startup repetido

Este módulo cobre quatro tecnologias complementares para startup rápido:
- **CDS/AppCDS:** compartilhamento de class metadata entre processos (JDK 1.5+/JDK 10+)
- **CRaC (Coordinated Restore at Checkpoint):** snapshot de processo em execução
- **Project Leyden:** AOT linking e class preloading (JDK 24+, em evolução)
- **GraalVM Native Image:** (coberto em 3.4.4, referenciado aqui para comparação)

---

## 2. Modelo Mental

```
STARTUP COSTS breakdown:
  
  Cold JVM startup:
  ├── JVM initialization: ~50ms (invariante)
  ├── Class loading (rt.jar/modules): ~200-500ms
  │   └── Verificação, resolução, linking de bytecode
  ├── JIT compilation warm-up: ~1000-5000ms
  │   └── Métodos compilados de C1→C2 conforme são chamados
  └── Application initialization: varia (Spring: +5000ms!)
  
TÉCNICAS DE OTIMIZAÇÃO:
  
  CDS/AppCDS:
    Salva class metadata (layout em heap, links) em arquivo .jsa
    Próxima JVM: carrega .jsa via mmap → pula verificação/linking
    Speedup: 20-50% em startup de class loading
    Limitação: não elimina JIT warm-up
    
  CRaC:
    Tira "foto" do processo Java em execução (depois de warm-up!)
    Restore: process image → execução retoma em milissegundos
    Speedup: de 10s → 50ms (incluindo warm-up!)
    Limitação: conexões de rede/BD precisam ser reabertas no restore
    
  GraalVM Native Image:
    Compilação AOT completa → binário nativo
    Startup: <100ms sem JVM overhead
    Limitação: throughput peak menor, reflection restrito
```

---

## 3. Mecânica Interna

### 3.1 CDS (Class Data Sharing)

```bash
# CDS: compartilha class data entre JVM instances
# Fase 1: DUMP — cria o shared archive
java -Xshare:dump
# Cria: /usr/lib/jvm/java-21/lib/server/classes.jsa (JDK built-in classes)

# Fase 2: RUN — usa o shared archive
java -Xshare:on -jar myapp.jar

# Verificar se está usando CDS:
java -Xshare:on -verbose:class -jar myapp.jar 2>&1 | grep -c "source: shared"
# Número de classes carregadas do shared archive

# AppCDS (JDK 10+): inclui classes da aplicação
# Passo 1: listar classes usadas
java -XX:DumpLoadedClassList=app-classes.lst -jar myapp.jar
# (rodar por alguns segundos para capturar classes warm-up)

# Passo 2: criar archive com classes da app
java -Xshare:dump \
     -XX:SharedClassListFile=app-classes.lst \
     -XX:SharedArchiveFile=app-classes.jsa \
     --class-path myapp.jar

# Passo 3: rodar com archive
java -Xshare:on \
     -XX:SharedArchiveFile=app-classes.jsa \
     -jar myapp.jar
```

### 3.2 Dynamic CDS (JDK 13+)

```bash
# Dynamic CDS: dump automático no exit do processo
# Mais simples que o processo de 3 passos acima

# Passo 1: dump automático
java -XX:ArchiveClassesAtExit=app-dynamic.jsa -jar myapp.jar
# Execute a app, depois mate com Ctrl+C ou deixe terminar
# JVM gera app-dynamic.jsa no exit

# Passo 2: usar o archive
java -XX:SharedArchiveFile=app-dynamic.jsa -jar myapp.jar

# Comparar startup:
time java -jar myapp.jar
time java -XX:SharedArchiveFile=app-dynamic.jsa -jar myapp.jar
```

### 3.3 CRaC (Coordinated Restore at Checkpoint)

```
CRaC usa CRIU (Checkpoint/Restore In Userspace) do Linux
para fazer snapshot completo do processo Java em execução.

CHECKPOINT: snapshot do processo
  - Dump de toda a memória (heap, stack, off-heap)
  - Estado de todos os file descriptors, sockets, threads
  - Escrito em arquivos no filesystem

RESTORE: retomada do processo a partir do snapshot
  - Reimporta estado da memória
  - Reabre/recria recursos externos (via notificação CRaC)
  - Processo continua de onde parou

LIFECYCLE CRaC:
  1. Start normal
  2. Warm-up (receber requests reais ou sintéticos)
  3. jcmd <pid> JDK.checkpoint → dispara checkpoint
     → app recebe beforeCheckpoint() notifications
     → CRIU cria snapshot
     → processo para
  4. Para restore: java -XX:CRaCRestoreFrom=<checkpoint-dir>
     → app recebe afterRestore() notifications (reabrir conexões)
     → execução retoma
  
CÓDIGO NECESSÁRIO para conexões externas:
```

```java
import jdk.crac.*;

@Component  // Spring bean
public class DatabaseConnectionCRaC implements Resource {
    
    @Autowired
    private DataSource dataSource;
    
    @PostConstruct
    void registerWithCRaC() {
        // Registra este componente para receber notificações
        Core.getGlobalContext().register(this);
    }
    
    @Override
    public void beforeCheckpoint(Context<? extends Resource> context) throws Exception {
        // Fechar conexões ANTES do checkpoint
        // (CRIU não consegue snapshottear sockets ativos de forma portável)
        if (dataSource instanceof HikariDataSource hikari) {
            hikari.getHikariPoolMXBean().suspendPool();  // suspende o pool
        }
        System.out.println("CRaC: database connections suspended before checkpoint");
    }
    
    @Override
    public void afterRestore(Context<? extends Resource> context) throws Exception {
        // Reabrir conexões APÓS o restore
        if (dataSource instanceof HikariDataSource hikari) {
            hikari.getHikariPoolMXBean().resumePool();  // retoma conexões
        }
        System.out.println("CRaC: database connections resumed after restore");
    }
}
```

### 3.4 Project Leyden — O Futuro (JDK 24+)

```
Project Leyden: mover mais trabalho para antes do startup (static link time)

COMPONENTES:
  1. AOT Class Loading & Linking
     - Resolve e verifica classes em compile time
     - Muito além do AppCDS — inclui linking e inicialização
     
  2. AOT Compilation (Ahead-of-Time JIT)
     - Compila métodos quentes para código nativo em build time
     - Combina com profile data para otimização guiada
     
  3. Premain (futura)
     - Snapshot de estado de heap inicial
     - Mais flexível que CRaC (sem CRIU, sem Linux específico)

STATUS (JDK 24+):
  - JEP 483: Ahead-of-Time Class Loading & Linking (JDK 24 preview)
  - Mais JEPs em desenvolvimento
  - Objetivo: reduzir startup 10× sem restrições de reflection/dynamic

COMANDO (JDK 24, experimental):
  # Fase 1: collect training run
  java -XX:AOTMode=record -XX:AOTConfiguration=app.aotconf -jar myapp.jar
  
  # Fase 2: create AOT cache
  java -XX:AOTMode=create -XX:AOTConfiguration=app.aotconf \
       -XX:AOTCache=app.aot -jar myapp.jar
  
  # Fase 3: run with cache
  java -XX:AOTCache=app.aot -jar myapp.jar
```

---

## 4. Observar

### 4.1 Medir Startup com Precisão

```bash
# Script para comparar startup de várias configurações
#!/bin/bash
# startup_benchmark.sh

APP_JAR="myapp.jar"
CHECKPOINT_DIR="/tmp/crac-checkpoint"
AOT_ARCHIVE="app-dynamic.jsa"
RUNS=10

measure_startup() {
    local name="$1"
    local cmd="$2"
    local times=()
    
    for i in $(seq 1 $RUNS); do
        start=$(date +%s%N)
        eval "$cmd" > /dev/null 2>&1
        end=$(date +%s%N)
        times+=( $(( (end - start) / 1000000 )) )  # ms
    done
    
    # Calculate average
    total=0
    for t in "${times[@]}"; do total=$((total + t)); done
    avg=$((total / RUNS))
    
    printf "%-30s: avg %,d ms (%s)\n" "$name" "$avg" "${times[*]}"
}

echo "=== Startup Benchmark ($RUNS runs each) ===\n"

# Sem otimização
measure_startup "No optimization" \
    "java -jar $APP_JAR --exit-after-start"

# Com AppCDS
measure_startup "AppCDS" \
    "java -XX:SharedArchiveFile=$AOT_ARCHIVE -jar $APP_JAR --exit-after-start"

# Com CRaC (se disponível)
if command -v java-crac &>/dev/null; then
    measure_startup "CRaC restore" \
        "java-crac -XX:CRaCRestoreFrom=$CHECKPOINT_DIR"
fi

# Com GraalVM Native Image
if [ -f "./myapp" ]; then
    measure_startup "GraalVM Native" "./myapp --exit-after-start"
fi
```

### 4.2 Verificar Efetividade do CDS

```bash
# Contar classes carregadas do archive vs classpath
java -Xshare:on -XX:SharedArchiveFile=app.jsa \
     -verbose:class -jar myapp.jar 2>&1 | \
     awk '
       /source: shared/ { shared++ }
       /source: / && !/source: shared/ { disk++ }
       END { printf "Shared: %d, From disk: %d, Ratio: %.1f%%\n", 
             shared, disk, 100.0*shared/(shared+disk) }'
```

---

## 5. Medir

### 5.1 StartupLab

```java
// StartupLab.java — app com logging de startup para benchmark
// Run: java StartupLab --exit-after-start (para benchmark de startup)

public class StartupLab {
    
    static final long START_TIME = System.nanoTime();  // inicializado cedo
    
    // Simula inicialização de componentes (Spring-like)
    static final String COMPONENT_A = initComponent("ComponentA", 50);
    static final String COMPONENT_B = initComponent("ComponentB", 30);
    static final String COMPONENT_C = initComponent("ComponentC", 20);
    
    static String initComponent(String name, long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        return name + " initialized";
    }
    
    public static void main(String[] args) throws Exception {
        // Marca "ready" antes de servir
        long readyNs = System.nanoTime();
        double startupMs = (readyNs - START_TIME) / 1e6;
        
        System.out.printf("Startup time: %.1f ms%n", startupMs);
        System.out.printf("Components: %s, %s, %s%n", COMPONENT_A, COMPONENT_B, COMPONENT_C);
        System.out.printf("JVM: %s%n", System.getProperty("java.vm.name"));
        System.out.printf("Xshare: %s%n",
            java.lang.management.ManagementFactory.getRuntimeMXBean()
                .getInputArguments().stream()
                .filter(a -> a.contains("Xshare") || a.contains("SharedArchive"))
                .findFirst().orElse("default"));
        
        if (args.length > 0 && args[0].equals("--exit-after-start")) {
            System.out.println("Exiting (benchmark mode)");
            System.exit(0);
        }
        
        // Servidor simples se não for benchmark
        System.out.println("Server ready. Ctrl+C to stop.");
        Thread.sleep(Long.MAX_VALUE);
    }
}
```

```bash
# Criar AppCDS para StartupLab:

# Passo 1: gerar class list
java -XX:DumpLoadedClassList=startup-classes.lst StartupLab --exit-after-start

# Passo 2: criar archive
java -Xshare:dump \
     -XX:SharedClassListFile=startup-classes.lst \
     -XX:SharedArchiveFile=startup-lab.jsa \
     -cp .

# Ou Dynamic CDS (mais simples):
java -XX:ArchiveClassesAtExit=startup-lab.jsa StartupLab --exit-after-start

# Passo 3: benchmark
echo "Sem CDS:"
time java StartupLab --exit-after-start

echo "Com AppCDS:"
time java -XX:SharedArchiveFile=startup-lab.jsa StartupLab --exit-after-start
```

---

## 6. Tuning

### 6.1 CRaC em Kubernetes

```yaml
# Padrão recomendado para CRaC em K8s:
# 1. Init container faz o checkpoint
# 2. Checkpoint é armazenado em volume compartilhado
# 3. Containers regulares fazem restore

apiVersion: v1
kind: Pod
spec:
  initContainers:
    - name: warmup-and-checkpoint
      image: my-java-app:latest
      command: 
        - /bin/sh
        - -c
        - |
          # Inicia app normalmente
          java -XX:CRaCCheckpointTo=/checkpoint app.jar &
          APP_PID=$!
          
          # Aguarda app estar pronta
          sleep 10
          
          # Dispara checkpoint
          jcmd $APP_PID JDK.checkpoint
          
          # Aguarda checkpoint completar
          wait $APP_PID
      volumeMounts:
        - name: checkpoint-volume
          mountPath: /checkpoint
          
  containers:
    - name: app
      image: my-java-app:latest
      command:
        - java
        - -XX:CRaCRestoreFrom=/checkpoint
      volumeMounts:
        - name: checkpoint-volume
          mountPath: /checkpoint
          
  volumes:
    - name: checkpoint-volume
      emptyDir: {}
```

### 6.2 Compatibilidade por Cenário

```
┌──────────────────┬────────┬────────┬────────┬─────────────┐
│ Técnica          │Startup │Throughput│Portável│Complexidade │
├──────────────────┼────────┼────────┼────────┼─────────────┤
│ Sem otimização   │baseline│ alto   │ sim    │ baixa       │
│ AppCDS           │ -30%   │ alto   │ sim    │ baixa       │
│ CRaC             │ -95%   │ alto   │ Linux  │ média       │
│ Native Image     │ -98%   │ -15%   │ sim    │ alta        │
│ Leyden (JDK 24+) │ -60%?  │ alto   │ sim    │ baixa       │
└──────────────────┴────────┴────────┴────────┴─────────────┘

Recomendação por caso de uso:
  Serverless, CLIs: Native Image (startup crítico, throughput aceitável)
  Kubernetes long-running: CRaC (melhor startup sem perder JIT)
  Qualquer caso: AppCDS (grátis, zero risco)
  JDK 24+ future: Leyden (quando estável)
```

---

## 7. Anti-Patterns

### 7.1 CRaC sem Gerenciar Conexões Externas

```java
// RUIM: conexões de banco abertas no checkpoint
// No restore: conexões são inválidas (timeout, host diferente)
// Resultado: NullPointerException ou connection timeout na primeira query

// Sempre implemente Resource para componentes com estado externo:
// - Conexões de banco de dados
// - Conexões Kafka/RabbitMQ
// - Sockets HTTP abertos
// - Caches em memória com TTL (podem estar expirados no restore)
// - Timestamps absolutos (tempo parou durante o checkpoint!)
```

### 7.2 AppCDS com Archive Desatualizado

```bash
# RUIM: usar archive de versão anterior do JAR
# Classes mudam → archive incompatível → JVM usa disco (sem speedup, erro silencioso)

# JVM detecta incompatibilidade e desabilita o archive silenciosamente!
# Verificar:
java -Xshare:on -verbose:gc -jar myapp.jar 2>&1 | grep "archive"
# "Unable to use shared archive" → archive desatualizado

# BOM: regenerar archive em cada build/deploy
# Adicionar ao CI/CD pipeline:
java -XX:ArchiveClassesAtExit=app.jsa -jar myapp.jar --exit-after-start
```

---

## 8. War Stories

### 8.1 Spring Boot Lambda com CRaC: 12s → 200ms

**Contexto:** Spring Boot 3.2 em AWS Lambda. Cold start: 12 segundos (timeout 30s frequentemente violado). Custo: alto. Usuários desistindo durante cold starts.

**Tentativa 1: GraalVM Native Image**
- Reflection em frameworks externos → configuração complexa
- 3 semanas de trabalho para fazer funcionar
- Resultado: 400ms cold start ✓
- Throughput peak: -15% (sem JIT adaptativo)

**Tentativa 2: CRaC com Spring Boot 3.2 (suporte nativo)**
```bash
# Spring Boot 3.2+ tem suporte built-in para CRaC
./mvnw spring-boot:build-image  # imagem com CRaC support
docker run -e JAVA_TOOL_OPTIONS="-XX:CRaCCheckpointTo=/checkpoint" myapp:latest

# Aguarda startup, depois:
jcmd PID JDK.checkpoint
# → cria checkpoint em /checkpoint

# Lambda: restore do checkpoint no cold start
java -XX:CRaCRestoreFrom=/checkpoint
```

**Resultado CRaC:**
- Cold start: 12s → 200ms (60× melhor!)
- Throughput: idêntico ao baseline (JIT presente!)
- Implementação: 2 dias (Spring gerenciou a maioria dos Resources)

**Lição:** CRaC > Native Image para aplicações com muito framework (Spring, Quarkus com CRaC support), especialmente quando throughput peak é crítico.

---

## 9. Lab Prático

**Exercícios:**
1. Meça startup do `StartupLab` sem CDS — anote o baseline
2. Crie AppCDS archive e compare startup — qual o percentual de melhora?
3. Investigue quantas classes são carregadas do archive: `java -verbose:class -XX:SharedArchiveFile=...`
4. Se tiver JDK com suporte a CRaC (Azul Zulu Prime, OpenJDK CRaC builds):
   - Faça checkpoint do StartupLab após inicialização
   - Meça restore time: qual a diferença vs startup normal?

---

## 10. Leitura Canônica

- **JEP 310** — Application Class-Data Sharing (AppCDS)
- **JEP 483** — Ahead-of-Time Class Loading & Linking (JDK 24, Leyden)
- **CRaC documentation:** openjdk.org/projects/crac/
- **Spring Boot + CRaC guide:** docs.spring.io/spring-framework/reference/integration/checkpoint-restore.html
- **Project Leyden:** openjdk.org/projects/leyden/ — design documents e JEPs

---

## 11. Auto-Avaliação

1. Qual a diferença entre CDS e AppCDS?
2. Por que CRaC é superior a Native Image para aplicações com JIT-intensive workloads?
3. O que um componente Java precisa fazer para ser compatível com CRaC?
4. Por que é necessário regenerar o AppCDS archive a cada deploy?
5. Qual o risco de usar um archive CRaC em um ambiente com IP diferente?

<details>
<summary>Gabarito</summary>

1. **CDS (Class Data Sharing)**: compartilha apenas as classes do JDK (java.*, javax.*, etc.) em um archive pré-gerado junto com o JDK. Todos os processos JVM compartilham o mesmo arquivo via mmap — economiza memória e elimina verificação/linking repetido das classes do JDK. **AppCDS**: extensão que permite incluir classes da APLICAÇÃO no archive (suas classes, dependências). Requer um "training run" para gerar a lista de classes, então um dump explícito. Mais speedup de startup porque elimina loading/linking de bibliotecas de terceiros também.

2. CRaC captura o estado completo do processo **depois do JIT warm-up**. No restore, o processo continua com o código JIT já compilado e os perfis de otimização coletados — throughput peak desde o primeiro request após o restore. Native Image compila tudo em AOT sem informação de perfil real e sem JIT adaptativo em runtime. Para workloads que mudam de padrão ou precisam de otimizações especulativas do JIT (type specialization, devirtualization), CRaC mantém throughput de pico; Native Image tem throughput consistentemente menor (tipicamente 10-25%).

3. Um componente deve implementar `jdk.crac.Resource` e se registrar com `Core.getGlobalContext().register(this)`. Deve implementar dois métodos: **beforeCheckpoint()**: chamado antes do snapshot — deve fechar/suspender todos os recursos externos (conexões de banco, sockets, files) porque o CRIU não consegue snapshottear sockets de rede de forma portável. **afterRestore()**: chamado após restore — deve reabrir/retomar os recursos externos fechados em beforeCheckpoint(). Timestamps, randomness seeds e outros dados sensíveis ao tempo também precisam ser reinicializados.

4. O AppCDS archive contém representações binárias das classes (metadados, bytecode verificado, etc.) atreladas à versão específica do JAR. Quando o JAR muda (novo deploy), os checksums dos class files mudam. A JVM detecta a incompatibilidade e desabilita o archive silenciosamente (sem erro visível, mas sem speedup). Para garantir o benefício, o archive deve ser regenerado com o mesmo JAR que será usado em produção — idealmente como parte do pipeline de CI/CD.

5. **Risco de IP/hostname diferente**: O checkpoint CRIU captura o estado completo de memória, incluindo strings com endereços IP embutidos em configurações e objetos de pool de conexão. Se a aplicação foi checkpointada conectada a `db.prod.internal:5432` e o restore ocorre em um novo pod com novo IP, as conexões falham (timeout ou host inacessível). Além disso, alguns SDKs registram o IP local do processo; após restore em novo IP, autenticação pode falhar. O padrão correto é implementar `Resource.afterRestore()` para reconectar a todos os serviços externos usando endereços resolvidos em tempo de execução.

</details>
