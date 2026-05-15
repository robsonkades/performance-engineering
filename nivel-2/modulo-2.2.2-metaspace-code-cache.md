# Módulo 2.2.2 — Metaspace e Code Cache: Sizing, Monitoramento e Vazamentos

> **Pré-requisitos:** módulos 1.2.1 (Mapa da JVM), 1.2.2 (Class Loading), 2.2.1 (Bytecode)
> **Tempo estimado:** 4 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um serviço de processamento de relatórios entrava em crash todo final de semana com `java.lang.OutOfMemoryError: Metaspace`. Durante a semana, processava relatórios parametrizados usando Groovy scripts compilados dinamicamente. Cada script diferente gerava um ClassLoader e dezenas de classes. O heap estava saudável — 2 GB de 8 GB usados. Mas o Metaspace estava crescendo linearmente desde o deploy.

O diagnóstico revelou que os `ClassLoader`s não eram desalocados porque o cache de scripts mantinha referências fortes. Cada `ClassLoader` retinha suas classes no Metaspace. Após 4 dias, 1,2 GB de Metaspace estava ocupado com classes de scripts que nunca mais seriam executados.

Em outro sistema: um microserviço em produção parava de aceitar requisições após 6 horas. `jcmd` mostrava Code Cache cheio. O JIT havia parado de compilar novos métodos, e toda execução estava no interpretador — 10-50× mais lento. O sistema "parava" sem crash, sem OOM, sem exception.

Metaspace e Code Cache são regiões de memória **fora do heap** que afetam diretamente a estabilidade e performance da JVM. Ambas são invisíveis para os GC collectors que monitoram apenas o heap — e por isso frequentemente negligenciadas até causarem incidentes.

> 📚 **Fonte primária:** JEP 122 (Metaspace — remoção de PermGen), JEP 197 (Segmented Code Cache), HotSpot Memory Model (OpenJDK wiki). Jon Masamitsu — "Java's Metaspace" (blog Oracle, 2015).

---

## 2. Modelo mental

### 2.1 Layout de memória não-heap da JVM

```
Processo JVM
│
├── Heap (gerenciado pelo GC)
│   ├── Young Generation (Eden, S0, S1)
│   └── Old Generation
│
├── Metaspace (off-heap, nativo)
│   ├── Class metadata (klass structures)
│   ├── Method bytecode
│   ├── Constant pools
│   └── Annotations, etc.
│
├── Code Cache (off-heap, nativo)
│   ├── Non-method (runtime stubs, adapters)
│   ├── Profiled code (C1 compilation)
│   └── Non-profiled code (C2 compilation)
│
├── Thread Stacks (off-heap)
│   └── Um por thread (padrão 512KB-1MB)
│
├── Direct Buffers (off-heap)
│   └── ByteBuffer.allocateDirect()
│
└── Native Memory (JNI, outros)
```

### 2.2 Metaspace: ciclo de vida de classes

```
ClassLoader criado
    ↓
Classe carregada → metadata criada no Metaspace
    ↓
ClassLoader ainda referenciado → classes NUNCA coletadas pelo GC
    ↓ (quando ClassLoader não tem mais referências fortes)
GC detecta ClassLoader como lixo
    ↓
Full GC ou Metaspace GC
    ↓
Metadata da classe desalocada do Metaspace

ATENÇÃO: Classes nunca são desalocadas individualmente.
         A unidade de desalocação é o ClassLoader inteiro.
```

---

## 3. Mecânica interna

### 3.1 Metaspace: estrutura interna

Antes do Java 8, os metadados de classe ficavam no **PermGen** (Permanent Generation) — parte do heap, com tamanho fixo (-XX:MaxPermSize). O PermGen era uma fonte constante de OOM em aplicações com muitas classes.

O Java 8 substituiu o PermGen pelo **Metaspace**, que:
1. Vive em **memória nativa** (fora do heap gerenciado pelo GC)
2. Cresce dinamicamente por padrão (até `MaxMetaspaceSize`, que é ilimitado por padrão)
3. Usa alocação em **chunks** do sistema operacional

**Estrutura de alocação:**

```
Metaspace
│
├── VirtualSpaceList: lista de VirtualSpaces (reservados do OS)
│   └── VirtualSpace: região reservada (ex: 64 MB)
│       └── Chunks: blocos de alocação (1 KB a 4 MB)
│           └── Metachunks: alocados por ClassLoader
│               └── Metadata de cada classe
│
└── ClassLoaderMetaspace: metadata específica de um ClassLoader
    ├── Chunk list (chunks alocados para este CL)
    └── Pointer para próxima alocação livre no chunk atual
```

**Quando um ClassLoader é coletado:**
- Todos os seus Metachunks são devolvidos ao pool de chunks livres
- A memória nativa pode ser devolvida ao OS (depende do tamanho e fragmentação)
- A partir do Java 16+, o Metaspace tem melhor retorno de memória ao OS (JEP 387: Elastic Metaspace)

### 3.2 JEP 387: Elastic Metaspace (Java 16+)

Antes do JEP 387 (Java 16), a memória do Metaspace era retornada ao OS de forma ineficiente — grandes blocos ficavam reservados mesmo após a desalocação de classes.

Com JEP 387, a alocação usa chunks menores e mais granulares, permitindo que memória seja devolvida ao OS de forma mais agressiva. Em Java 21, quando um ClassLoader morre, a memória do Metaspace é devolvida ao OS quase imediatamente (exceto fragmentação).

```bash
# Verificar retorno de memória (Java 16+)
# RSS deve diminuir após GC de ClassLoaders:
ps -o pid,vsz,rss -p $(pgrep java)
```

### 3.3 Code Cache: compilação em três heaps

A partir do JDK 9 (JEP 197), o Code Cache é dividido em três segmentos:

| Segmento | Conteúdo | Tamanho padrão (JDK 21) |
|----------|---------|------------------------|
| Non-method heap | Stubs de runtime, adaptadores, interpretor | 7-8 MB |
| Profiled code heap | Código C1 (compilação de nível 1-3) | ~1/3 do restante |
| Non-profiled code heap | Código C2 (compilação nível 4) | ~2/3 do restante |

**Flags relevantes:**
```
-XX:ReservedCodeCacheSize=<size>    # tamanho total (default: 240-256 MB)
-XX:InitialCodeCacheSize=<size>     # tamanho inicial
-XX:CodeCacheExpansionSize=<size>   # incremento por expansão
```

> ⚠️ **Armadilha:** `ReservedCodeCacheSize` é o limite TOTAL dos três segmentos somados. Em Java 21, o padrão é 240 MB. Aplicações com muitas classes podem precisar de mais.

### 3.4 Quando o Code Cache fica cheio

Quando o Code Cache está cheio (`UseCodeCacheFlushing=true`, padrão):

1. O JIT para de compilar novos métodos (entra em "emergency mode")
2. Métodos antigos menos usados são descompilados e removidos do Code Cache
3. Esses métodos voltam para o interpretador até serem recompilados
4. O sistema fica dramaticamente mais lento

Sinais de Code Cache cheio:
- Log: `CodeCache is full. Compiler has been disabled.`
- `jcmd <pid> VM.native_memory summary` mostra Code Cache próximo do limite
- CPU cresce (mais trabalho no interpretador) sem aumento de carga

```bash
# Verificar estado do Code Cache
jcmd <pid> Compiler.codecache

# Output típico:
# CodeCache: size=245760Kb used=181423Kb max_used=181423Kb free=64337Kb
# CodeHeap 'non-nmethods': size=5700Kb used=2834Kb max_used=2834Kb free=2865Kb
# CodeHeap 'profiled nmethods': size=120064Kb used=85634Kb max_used=85634Kb free=34430Kb
# CodeHeap 'non-profiled nmethods': size=120000Kb used=92955Kb max_used=92955Kb free=27045Kb
```

### 3.5 Vazamento de Metaspace: padrões comuns

**Padrão 1: ClassLoader sem referência liberada (o mais comum)**

```java
// PROBLEMA: cache forte de ClassLoaders gerados dinamicamente
Map<String, ClassLoader> cache = new HashMap<>();

// A cada nova configuração, um novo ClassLoader é criado
// Se o mapa nunca expira, o Metaspace cresce infinitamente
ClassLoader cl = new URLClassLoader(urls, parent);
Class<?> clazz = cl.loadClass("GeneratedClass");
cache.put(configKey, cl);  // referência forte — nunca será GC'd
```

**Solução:**
```java
// Usar WeakReference ou cache com eviction
Map<String, WeakReference<ClassLoader>> weakCache = new WeakHashMap<>();
// Ou: expiring cache com Caffeine
LoadingCache<String, ClassLoader> cache = Caffeine.newBuilder()
    .expireAfterAccess(10, TimeUnit.MINUTES)
    .removalListener((key, cl, cause) -> {
        if (cl instanceof Closeable c) {
            try { c.close(); } catch (IOException e) { /* log */ }
        }
    })
    .build(key -> createClassLoader(key));
```

**Padrão 2: Frameworks que criam ClassLoaders sem fechar**

```java
// Spring, Hibernate, CGLIB, ByteBuddy criam ClassLoaders para proxies
// Em hot-reload de desenvolvimento, antigos ClassLoaders ficam vivos
// porque algum objeto ainda os referencia (ex: ThreadLocal, static field)
```

**Padrão 3: Static fields em classes carregadas por ClassLoaders temporários**

```java
// Se uma classe temporária tem um campo static que referencia um objeto
// que referencia de volta o ClassLoader (ou outra classe do mesmo CL),
// o ClassLoader nunca é coletado — "ClassLoader leak"
```

---

## 4. Como observar (instrumentação)

### 4.1 Monitorando Metaspace

```bash
# Via jstat: metaspace usage em tempo real
jstat -gcmetacapacity <pid> 1000  # a cada 1 segundo

# Output:
# MCMN  MCMX   MC    CCSMN CCSMX CCS   YGC   FGC   FGCT   CGC   CGCT   GCT
# 0.0 1048576.0 65536.0 0.0 1048576.0 8192.0 ...

# MC: Metaspace Capacity (KB usados)
# MCMX: Max Metaspace Capacity

# Via jcmd: detalhe completo
jcmd <pid> VM.native_memory summary scale=MB

# Output relevante:
# Metaspace (reserved=65MB, committed=32MB)
#   Class space (reserved=1024MB, committed=4MB)
```

```java
// Via JMX: programático
MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
MemoryPoolMXBean metaspace = ManagementFactory.getMemoryPoolMXBeans()
    .stream()
    .filter(p -> p.getName().contains("Metaspace"))
    .findFirst()
    .orElseThrow();

MemoryUsage usage = metaspace.getUsage();
System.out.printf("Metaspace: used=%dMB, committed=%dMB, max=%dMB%n",
    usage.getUsed() / 1_048_576,
    usage.getCommitted() / 1_048_576,
    usage.getMax() / 1_048_576);
```

### 4.2 Detectando ClassLoader leaks com heap dump

```bash
# 1. Tirar heap dump (inclui metaspace references)
jcmd <pid> GC.heap_dump /tmp/heap.hprof

# 2. Abrir no Eclipse MAT
# 3. Ir em: Leak Suspects → System Overview → Class Loaders
# 4. Ordenar por "Defined Classes" — ClassLoaders com muitas classes são suspeitos
# 5. Para cada ClassLoader suspeito: verificar "Shortest path to GC Root"
#    — isso mostra o que está impedindo a coleta
```

```bash
# Via jcmd: contar ClassLoaders em runtime
jcmd <pid> VM.classloaders
# Lista todos os ClassLoaders e quantas classes cada um carregou
```

### 4.3 JFR para Metaspace e Code Cache

```bash
jcmd <pid> JFR.start settings=profile duration=60s filename=metaspace.jfr

# Eventos relevantes no JMC:
# jdk.ClassLoad: quando classes são carregadas
# jdk.ClassUnload: quando classes são descarregadas
# jdk.MetaspaceAllocationFailure: falha de alocação no Metaspace
# jdk.CodeCacheFull: Code Cache cheio
# jdk.Compilation: compilações JIT (para ver rate de compilação)
```

---

## 5. Como medir corretamente

### 5.1 Distinguindo Metaspace "esperado" de "vazamento"

Metaspace cresce normalmente durante o startup (classes sendo carregadas) e se estabiliza. Um crescimento contínuo após estabilização indica vazamento.

```python
# Script para analisar crescimento de Metaspace via logs GC
# (gc log deve incluir metaspace com -Xlog:gc*:...)

import re

class MetaspaceGrowthAnalyzer:
    def __init__(self, gc_log_path):
        self.data = []
        pattern = r'Metaspace: (\d+)K->\d+K\((\d+)K\)'
        with open(gc_log_path) as f:
            for line in f:
                m = re.search(r'(\d+\.\d+)s.*' + pattern, line)
                if m:
                    ts = float(m.group(1))
                    used_kb = int(m.group(2))
                    self.data.append((ts, used_kb))
    
    def growth_rate_kb_per_hour(self, window_secs=3600):
        if len(self.data) < 2:
            return 0
        recent = [(t, u) for t, u in self.data 
                  if t >= self.data[-1][0] - window_secs]
        if len(recent) < 2:
            return 0
        elapsed = recent[-1][0] - recent[0][0]
        growth = recent[-1][1] - recent[0][1]
        return growth / elapsed * 3600
    
    def report(self):
        rate = self.growth_rate_kb_per_hour()
        print(f"Taxa de crescimento: {rate:.0f} KB/hora")
        if rate > 1024:
            print("⚠️ ALERTA: crescimento > 1MB/hora — investigar ClassLoader leaks")
        elif rate > 0:
            print("ℹ️ Crescimento lento — monitorar. Pode ser carregamento tardio de classes.")
        else:
            print("✅ Metaspace estável")
```

### 5.2 Baseline de classes por tipo de aplicação

| Tipo de aplicação | Classes esperadas no Metaspace |
|-------------------|-------------------------------|
| Hello World JDK | ~2.000 classes |
| Spring Boot básico | ~15.000-25.000 classes |
| Spring Boot + JPA + Web | ~30.000-50.000 classes |
| Quarkus (nativo) | ~500-5.000 classes |
| App com Groovy/scripts | Depende de geração dinâmica |

Metaspace de ~50 MB para Spring Boot moderno é normal. Mais de 200 MB no steady state merece investigação.

---

## 6. Tuning & decisões

### 6.1 Sizing do Metaspace

**Estratégia:**

1. Rodar a aplicação em staging sem `MaxMetaspaceSize`
2. Deixar estabilizar (30-60 minutos de carga representativa)
3. Medir o Metaspace no steady state
4. Configurar `MaxMetaspaceSize = steady_state × 1.5`

```bash
# Para medir steady-state Metaspace:
jstat -gcmetacapacity <pid> 10000 30  # 10s intervalo, 30 amostras
# Olhar coluna MC (Metaspace Committed, em KB)
```

**Flags de Metaspace:**

| Flag | Default | Descrição |
|------|---------|-----------|
| `-XX:MetaspaceSize` | ~20 MB | Tamanho inicial antes do primeiro GC de Metaspace |
| `-XX:MaxMetaspaceSize` | ilimitado | Limite máximo (recomendado: sempre definir) |
| `-XX:MinMetaspaceFreeRatio` | 40 | Mínimo % livre após GC de Metaspace |
| `-XX:MaxMetaspaceFreeRatio` | 70 | Máximo % livre antes de shrink |
| `-XX:MetaspaceExpansionSize` | 5 MB | Incremento por expansão |

> ⚠️ **Armadilha:** Não definir `MaxMetaspaceSize` em containers! Sem limite, a JVM pode crescer o Metaspace até consumir toda a memória do container, causando OOM kill pelo kernel — sem `OutOfMemoryError` JVM, sem heap dump, sem diagnóstico.

```bash
# Para containers: definir explicitamente
java -XX:MaxMetaspaceSize=256m -jar app.jar
```

### 6.2 Sizing do Code Cache

**Regra geral:**
- Aplicações pequenas: 64-128 MB é suficiente
- Spring Boot médio: 128-256 MB (padrão JDK 21)
- Aplicações grandes com muitas classes: 256-512 MB

```bash
# Verificar se o Code Cache está próximo do limite:
jcmd <pid> Compiler.codecache | grep "used="
# Se used/size > 80%: considerar aumentar ReservedCodeCacheSize

# Aumentar Code Cache:
java -XX:ReservedCodeCacheSize=512m -jar app.jar
```

**Flags do Code Cache:**

| Flag | Default (JDK 21) | Descrição |
|------|-----------------|-----------|
| `-XX:ReservedCodeCacheSize` | 240-256 MB | Tamanho total |
| `-XX:InitialCodeCacheSize` | 2 MB | Tamanho inicial |
| `-XX:CodeCacheExpansionSize` | 64 KB | Incremento |
| `-XX:+UseCodeCacheFlushing` | true | Descompilar métodos quando cheio |
| `-XX:CodeCacheMinimumFreeSpace` | 500 KB | Espaço mínimo livre antes de flush |

### 6.3 Native Memory Tracking (NMT)

NMT permite rastrear toda a memória nativa da JVM, incluindo Metaspace e Code Cache:

```bash
# Habilitar NMT (overhead ~5-10% de CPU)
java -XX:NativeMemoryTracking=summary -jar app.jar

# Tirar baseline:
jcmd <pid> VM.native_memory baseline

# Comparar após algum tempo:
jcmd <pid> VM.native_memory summary.diff scale=MB

# Output exemplo:
# Total: reserved=2045MB +156MB, committed=823MB +89MB
# -          Java Heap (reserved=1024MB, committed=512MB)
# -              Class (reserved=1052MB, committed=14MB +3MB)  ← Metaspace
# -              Code  (reserved=240MB, committed=89MB +12MB)  ← Code Cache
# -           Compiler (reserved=1MB, committed=1MB)
# -           Internal (reserved=12MB, committed=12MB)
# -             Thread (reserved=89MB, committed=89MB)
```

---

## 7. Anti-patterns & armadilhas

### 7.1 `-XX:MaxMetaspaceSize` muito pequeno

Configurar `MaxMetaspaceSize=64m` em uma aplicação Spring Boot vai causar OOM durante o startup, quando dezenas de milhares de classes são carregadas. O erro é:

```
java.lang.OutOfMemoryError: Metaspace
```

Muitas documentações antigas sugerem valores baixos copiados da era do PermGen (que era menor). O Metaspace moderno precisa de mais espaço por padrão.

### 7.2 Não monitorar Code Cache em produção

Code Cache cheio é silencioso — não há exception, não há log óbvio de aplicação, o sistema apenas fica lento. Sem monitoramento ativo (`jcmd Compiler.codecache` ou JFR `jdk.CodeCacheFull`), o problema pode passar despercebido por horas.

Adicionar ao dashboard de monitoramento:
```
- code_cache_used_bytes
- code_cache_max_bytes  
- code_cache_used_ratio = used / max
- alerta se ratio > 0.80
```

### 7.3 Confundir Metaspace Reserved com Committed

- **Reserved:** memória endereçada no espaço de endereços virtual (não ocupa RAM física)
- **Committed:** memória que realmente ocupa RAM física (paginável)

`jcmd VM.native_memory` mostra ambos. `Reserved` pode ser alto (a JVM reserva espaço de endereços virtual) sem impacto em RAM. O que importa para `ulimit` e OOM killer do kernel é `Committed`.

### 7.4 Usar `System.gc()` para forçar coleta de ClassLoaders

```java
// INEFICAZ e perigoso:
System.gc();  // força Full GC, mas não garante coleta de ClassLoaders
              // ClassLoaders só são coletados se não há mais referências

// CORRETO: remover as referências primeiro, depois deixar o GC operar
cache.remove(key);  // remove referência forte
// GC irá coletar o ClassLoader na próxima oportunidade
```

---

## 8. Casos reais / war stories

### 8.1 O microserviço que ficava lento às 14h toda terça

Um serviço de análise de dados ficava progressivamente lento a partir das 14h toda terça. Às 18h estava inutilizável. Às 20h era reiniciado manualmente.

Investigação com `jcmd Compiler.codecache`:
```
CodeCache: size=245760Kb used=238412Kb max_used=238973Kb free=7348Kb
```

Code Cache estava 97% cheio. O serviço processava centenas de queries Spark SQL às terças (relatório semanal), gerando muitas classes via Janino (compilador SQL em runtime). Cada query SQL compilava ~10 novas classes Java.

Solução: aumentar `ReservedCodeCacheSize` para 512MB e adicionar cache de expressões SQL compiladas (reduzir geração de novas classes). O problema não ocorreu mais.

### 8.2 O ClassLoader leak que consumia 300 MB por dia

Serviço de integração carregava plugins em runtime. Cada plugin tinha seu próprio ClassLoader. Após reload de configuração, os ClassLoaders antigos não eram coletados porque um `ThreadLocal` em um pool de threads mantinha referência a um objeto do ClassLoader antigo.

Diagnóstico via Eclipse MAT:
1. Heap dump mostrava 150+ instâncias de `URLClassLoader`
2. Cada uma tinha ~2 MB de classes no Metaspace
3. "Shortest path to GC root": `ThreadLocal` → `Thread` (pool thread) → `CustomPlugin` → `ClassLoader`

Solução: limpar o `ThreadLocal` no finalização de cada processamento (`try/finally`). Metaspace estabilizou em ~80 MB constante.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Provocar e diagnosticar um ClassLoader leak, usando as ferramentas corretas para identificar o gargalo no Metaspace.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Ferramentas: jstat, jcmd, Eclipse MAT (opcional)
Tempo esperado: 60 minutos
```

### 9.3 Código do ClassLoader leak

```java
// ClassLoaderLeak.java — simula um leak real
import java.net.*;
import java.util.*;

public class ClassLoaderLeak {
    // Cache sem eviction — o leak
    static final Map<String, ClassLoader> CACHE = new HashMap<>();
    
    static byte[] generateClass(String name) {
        // Gera um .class mínimo em memória (bytecode válido)
        // Em produção seria Groovy script, Janino, etc.
        // Para simplificar: use um ClassLoader que carrega de um JAR externo
        return new byte[0]; // placeholder
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Gerando ClassLoaders — observe o Metaspace crescer");
        System.out.println("Execute: jstat -gcmetacapacity <pid> 2000");
        
        URL[] urls = { ClassLoaderLeak.class.getResource("/") };
        
        for (int i = 0; i < 10_000; i++) {
            String key = "config-" + i;
            
            // Cria um novo ClassLoader para cada "configuração"
            URLClassLoader cl = new URLClassLoader(urls, null);
            
            // Carrega a própria classe (força metadados no Metaspace)
            try {
                cl.loadClass("ClassLoaderLeak");
            } catch (Exception e) { /* ok */ }
            
            CACHE.put(key, cl);  // referência forte — nunca será GC'd
            
            if (i % 100 == 0) {
                System.out.printf("Iteration %d — ClassLoaders em cache: %d%n",
                    i, CACHE.size());
                Thread.sleep(500);
            }
        }
        
        System.out.println("Pressionando ENTER limpa o cache...");
        System.in.read();
        CACHE.clear();
        System.gc();
        Thread.sleep(5000);
        System.out.println("Após clear + GC — observe Metaspace diminuindo");
    }
}
```

### 9.4 Procedimento de observação

```bash
# Terminal 1: compilar e iniciar com NMT
javac ClassLoaderLeak.java
java -XX:NativeMemoryTracking=summary \
     -Xmx256m \
     -XX:MaxMetaspaceSize=256m \
     ClassLoaderLeak

# Terminal 2: monitorar Metaspace
PID=$(pgrep -f ClassLoaderLeak)
watch -n 2 "jstat -gcmetacapacity $PID"

# Terminal 3: NMT diff
jcmd $PID VM.native_memory baseline
# ... aguardar 30 segundos ...
jcmd $PID VM.native_memory summary.diff scale=MB
```

### 9.5 Critérios de sucesso

1. Observar Metaspace crescendo continuamente durante a geração dos ClassLoaders (coluna MC no jstat)
2. Após pressionar ENTER (clear do cache + System.gc()), observar Metaspace diminuindo
3. O NMT diff deve mostrar `+N MB` em Class space antes do clear e `-N MB` depois
4. Identificar corretamente no código a linha que cria o leak (CACHE.put com referência forte)

---

## 10. Leitura adicional canônica

1. **JEP 122 — Remove the Permanent Generation**
   - https://openjdk.org/jeps/122 — Motivação e design do Metaspace como substituto do PermGen.

2. **JEP 387 — Elastic Metaspace**
   - https://openjdk.org/jeps/387 — Detalhes da alocação por chunks e retorno de memória ao OS.

3. **JEP 197 — Segmented Code Cache**
   - https://openjdk.org/jeps/197 — Arquitetura dos três segmentos do Code Cache.

4. **Jon Masamitsu — "Java's Metaspace" (Oracle Blog, 2015)**
   - Ainda relevante. Explica a estrutura interna com detalhe técnico.

5. **Kirk Pepperdine — "Memory Leaks in ClassLoaders" (JFokus 2016)**
   - Palestra focada em diagnóstico de ClassLoader leaks com MAT.

6. **Native Memory Tracking — OpenJDK Wiki**
   - https://wiki.openjdk.org/display/HotSpot/Native+Memory+Tracking — Referência completa das categorias de NMT.

---

## 11. Auto-avaliação

**Questão 1 — Diagnóstico:**
Um serviço tem `MaxMetaspaceSize=128m` configurado. Após 2 dias em produção, o serviço crasha com `OutOfMemoryError: Metaspace`. O heap dump mostra 200 instâncias de `groovy.lang.GroovyClassLoader`. Qual é a causa mais provável? Como você confirmaria o diagnóstico e qual seria a correção?

**Questão 2 — Observação:**
Você está suspeito de que o Code Cache está causando lentidão em produção. Quais dois comandos `jcmd` você executaria para confirmar, e quais valores nos outputs indicariam que o Code Cache é o problema?

**Questão 3 — Por que:**
Por que classes não podem ser desalocadas individualmente do Metaspace — apenas quando seu ClassLoader inteiro é coletado? Descreva a invariante de design que impõe essa restrição.

**Questão 4 — O que aconteceria se:**
Você configura `MaxMetaspaceSize=32m` em uma aplicação Spring Boot com ~40.000 classes carregadas. O que acontece durante o startup? E se você não configurar `MaxMetaspaceSize` em um container Docker com 512 MB de RAM?

**Questão 5 — Projeto:**
Um sistema de plugins carrega código de usuário dinamicamente. Cada plugin tem seu próprio ClassLoader. Você precisa garantir que quando um plugin é "desinstalado", toda a sua memória (Metaspace + heap) seja liberada. Descreva as verificações necessárias para garantir que não haja ClassLoader leak, incluindo: (a) como detectar referências que impedem a coleta, (b) os padrões comuns de leak em frameworks, e (c) como validar que o leak foi resolvido.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
Causa provável: ClassLoader leak de `GroovyClassLoader`. Cada script Groovy diferente cria um `GroovyClassLoader` que carrega a classe gerada. Se esses ClassLoaders são mantidos em uma estrutura (cache, lista, etc.) com referência forte, nunca são GC'd. 200 instâncias × N classes cada = Metaspace crescendo sem limite. Confirmação: (1) Eclipse MAT → System Overview → Class Loaders, verificar se os 200 `GroovyClassLoader` deveriam ter sido coletados; (2) "Shortest path to GC root" para cada um — identificar qual estrutura está mantendo a referência. Correção: usar `WeakReference<GroovyClassLoader>` ou cache com eviction (Caffeine) + fechar o ClassLoader ao remover do cache.

**Q2:**
`jcmd <pid> Compiler.codecache` — verificar `used` vs `size`. Se `used/size > 90%`, Code Cache está quase cheio. `jcmd <pid> VM.compilation status` ou buscar no log de GC por `CodeCache is full. Compiler has been disabled.` Indicadores de problema: (1) ratio usado/total > 80-90%; (2) log de `Compiler has been disabled`; (3) `jstat -compiler <pid>` mostrando `Failed` compilations crescendo.

**Q3:**
Classes são interdependentes: uma classe pode referenciar constantes, campos, e métodos de outras classes do mesmo ClassLoader. A resolução dessas referências (linking) cria ponteiros internos entre as estruturas de metadata no Metaspace. Desalocar uma classe individualmente requereria atualizar todos esses ponteiros — custo proibitivo e propenso a race conditions. A unidade de isolamento é o ClassLoader: todas as classes de um ClassLoader são um grupo coeso que pode ser descartado atomicamente, sem deixar ponteiros dangling.

**Q4:**
Com `MaxMetaspaceSize=32m`: OOM durante startup. Spring Boot carrega 30.000-50.000 classes, cada uma precisando de metadados no Metaspace. 32 MB é insuficiente — o startup falha antes de a aplicação estar pronta. Sem `MaxMetaspaceSize` em container com 512 MB: A JVM cresce o Metaspace ilimitadamente. Se a aplicação tem um ClassLoader leak, o Metaspace consome progressivamente a RAM disponível. Quando excede 512 MB, o kernel OOM killer mata o processo — sem `OutOfMemoryError`, sem heap dump, sem log da JVM. O container simplesmente "desaparece" do ponto de vista do orchestrador.

**Q5:**
(a) Para detectar referências impedindo coleta: (1) Tirar heap dump após "desinstalar" o plugin; (2) No MAT, encontrar instâncias do ClassLoader do plugin; (3) "Shortest path to GC root" — isso mostra exatamente o caminho de referências que impede a coleta. Focar em: `static` fields (classes que referenciam objetos do plugin), `ThreadLocal` em threads de pools (threads não morrem com o plugin), listeners/callbacks registrados em barramento global, shutdown hooks. (b) Padrões comuns: (1) EventBus/listeners: plugin registra listener em bus global mas não desregistra ao desinstalar; (2) ThreadLocal: plugin usa ThreadLocal em threads de pool reutilizável; (3) Static fields em classes do próprio plugin que referenciam objetos de outros ClassLoaders (inverte o leak); (4) Serialização: objeto do plugin é serializado e mantido em cache; (5) Finalizers: objeto com finalizador pendente — o finalizador thread mantém referência. (c) Validação: após desinstalar, usar `WeakReference<ClassLoader>` para o ClassLoader do plugin. Executar `System.gc()` múltiplas vezes. Se `weakRef.get() == null`, o ClassLoader foi coletado — sem leak. Se ainda não null após vários GCs, o leak persiste. Automatizar isso em testes de integração.

</details>
