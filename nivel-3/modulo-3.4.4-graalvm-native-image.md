# Módulo 3.4.4 — GraalVM Native Image: AOT, Reflection e PGO

## 1. Motivação

JVM tradicional: startup em segundos, JIT warm-up em minutos, memória alta. Para microsserviços serverless, CLIs e containers com cold starts frequentes, isso é um problema crítico.

**GraalVM Native Image** resolve isso compilando Java para binários nativos em tempo de build (AOT — Ahead-Of-Time). Resultado: startup < 100ms, memória 5-10× menor, peak performance sem warm-up. O tradeoff: menos otimizações JIT adaptativas, restrições em reflection/classloading dinâmico.

Este módulo cobre os mecanismos internos do native image, como resolver o problema de reflection, e como usar Profile-Guided Optimization (PGO) para recuperar performance.

---

## 2. Modelo Mental

```
JVM Tradicional:
  .java → .class → [JVM runtime] → JIT (warm-up 30s-5min) → código nativo otimizado
  Startup: lento. Peak throughput: alto. Memória: alta.

GraalVM Native Image:
  .java → .class → [native-image build] → binário nativo (ELF/PE)
  Build: 1-5 minutos (análise estática completa)
  Startup: <100ms. Peak throughput: menor (sem JIT adaptativo). Memória: baixa.

Closed-World Assumption:
  ┌─────────────────────────────────────────────────────────┐
  │ Native Image Analysis                                   │
  │                                                         │
  │ "Tudo que não é alcançável em tempo de build            │
  │  NÃO EXISTE em tempo de execução"                       │
  │                                                         │
  │ Classes não alcançadas → removidas do binário           │
  │ Métodos não chamados → dead code eliminated             │
  │ Reflection não declarada → ClassNotFoundException!      │
  └─────────────────────────────────────────────────────────┘
```

---

## 3. Mecânica Interna

### 3.1 Fases do Native Image Build

```
1. POINTS-TO ANALYSIS (análise de alcançabilidade)
   - Começa das "entry points" (main, methods registrados)
   - Propaga: se método A chama B, B é incluído
   - Encontra todas as classes/métodos/campos alcançáveis
   - Determina o que PODE existir em runtime
   
2. HEAP SNAPSHOTTING
   - Executa código de inicialização (static initializers)
   - Snapshot do estado do heap após inicialização
   - Esse heap "congelado" é embutido no binário (image heap)
   - Ex: configurações carregadas de arquivo → embutidas no binário
   
3. AOT COMPILATION (Graal JIT como compilador offline)
   - Compila todo código alcançável para código nativo
   - Menos informação de runtime que JIT tradicional (sem perfil)
   - Mas: todo código está compilado desde o início (sem warm-up)
   
4. LINKING
   - Produz binário nativo (ELF no Linux, PE no Windows)
   - Inclui: código compilado + image heap + GC (Serial ou G1) + runtime mínimo
```

### 3.2 O Problema da Reflection

```
Reflection = acesso dinâmico a classes por nome em runtime
           = incompatível com closed-world assumption!

// Código com reflection
Class<?> cls = Class.forName(className);  // className pode ser qualquer String!
Method method = cls.getDeclaredMethod(methodName);
method.invoke(instance, args);

// Native Image não sabe QUAIS classes serão acessadas via reflection
// Se não declarar → ClassNotFoundException em runtime

Solução: Reflection Configuration Files
  {
    "name": "com.example.MyService",
    "allDeclaredConstructors": true,
    "allDeclaredMethods": true,
    "allDeclaredFields": true
  }

Onde declarar:
  1. reflect-config.json (manual)
  2. META-INF/native-image/ (empacotado com biblioteca)
  3. Gerado automaticamente pelo native-image-agent
```

### 3.3 Native Image Agent

```bash
# O agent rastreia toda reflection/resources/serialization em runtime
# Gera os arquivos de configuração automaticamente

# Passo 1: rodar aplicação com agent (JVM normal)
java -agentlib:native-image-agent=config-output-dir=META-INF/native-image \
     -jar myapp.jar

# Passo 2: Exercitar TODOS os caminhos de código (cobertura total!)
# O agent só registra o que foi REALMENTE executado!

# Passo 3: Gerar native image com configurações geradas
native-image -jar myapp.jar --no-fallback \
    -H:ReflectionConfigurationFiles=META-INF/native-image/reflect-config.json

# Arquivos gerados pelo agent:
# META-INF/native-image/
#   ├── reflect-config.json    # classes acessadas via reflection
#   ├── proxy-config.json      # dynamic proxies
#   ├── resource-config.json   # resources do classpath
#   ├── serialization-config.json
#   └── jni-config.json
```

### 3.4 Inicialização: Build-Time vs Runtime

```java
// Por padrão: static initializers rodam em BUILD TIME
// O resultado é embutido no image heap

// Exemplo: configuração carregada em static initializer
public class Config {
    static final Properties PROPS;
    static {
        PROPS = new Properties();
        PROPS.load(ClassLoader.getSystemResourceAsStream("config.properties"));
        // Este código roda em BUILD TIME → config é snapshot no binário!
    }
}

// PROBLEMA: se config depende de environment variable → valor em build time, não runtime!

// Solução 1: @Reinitialize (roda em runtime)
@TargetClass(className = "com.example.Config")
final class Target_Config {
    @Alias
    @RecomputeFieldValue(kind = RecomputeFieldValue.Kind.Reset)
    static Properties PROPS;
}

// Solução 2: --initialize-at-run-time (flag do native-image)
native-image --initialize-at-run-time=com.example.Config

// Solução 3: Mover inicialização para primeiro uso (lazy init)
```

### 3.5 Profile-Guided Optimization (PGO)

```bash
# PGO: coleta perfil real de execução → usa para otimizar compilação

# Passo 1: Build "instrumented" binary (com coleta de perfil)
native-image --pgo-instrument -jar myapp.jar -o myapp-instrumented

# Passo 2: Executar com carga representativa (coleta perfil)
./myapp-instrumented --profile-output=profile.iprof
# Execute load test / workload real por vários minutos

# Passo 3: Build final com perfil
native-image --pgo=profile.iprof -jar myapp.jar -o myapp-optimized

# PGO benefícios:
# - Inlining guiado por frequência real (não estimativas)
# - Melhor layout de código (código quente agrupado)
# - Branch prediction baseada em dados reais
# - Speedup típico: 10-30% vs sem PGO
```

---

## 4. Observar

### 4.1 Métricas de Build

```bash
# Ver análise detalhada do build
native-image -jar myapp.jar \
    --verbose \
    -H:+PrintAnalysisCallTree \
    -H:PrintAnalysisStatisticsFile=analysis-stats.json

# Relatório de tamanho do binário
native-image -jar myapp.jar \
    -H:+PrintImageObjectTree \
    -H:ImageObjectTreeExpandAllClasses=true

# Tempo de build e tamanho resultante
time native-image -jar myapp.jar
ls -lh myapp  # tamanho do binário
```

### 4.2 Comparação de Métricas Runtime

```bash
# Startup time
time java -jar myapp.jar --dry-run    # JVM
time ./myapp --dry-run                # Native

# Memória
java -jar myapp.jar &
PID=$!
sleep 5
cat /proc/$PID/status | grep VmRSS   # JVM RSS

./myapp &
PID=$!
sleep 5
cat /proc/$PID/status | grep VmRSS   # Native RSS

# Throughput (via wrk ou k6)
wrk -t4 -c100 -d60s http://localhost:8080/api  # JVM (após warm-up)
wrk -t4 -c100 -d60s http://localhost:8080/api  # Native (sem warm-up!)
```

---

## 5. Medir

### 5.1 NativeImageLab

```java
// NativeImageLab.java
// Demonstra o que funciona e o que precisa de configuração

import java.lang.reflect.*;
import java.util.*;

public class NativeImageLab {
    
    // Classe que será acessada via reflection (precisa de config)
    public static class Service {
        private String name;
        
        public Service() { this.name = "DefaultService"; }
        public Service(String name) { this.name = name; }
        
        public String getName() { return name; }
        public void process(String input) {
            System.out.println(name + " processing: " + input);
        }
    }
    
    // Registro de serviços por nome (pattern comum em frameworks)
    static Map<String, Class<?>> registry = new HashMap<>();
    
    static {
        registry.put("service", Service.class);
    }
    
    // Criação via reflection (precisa de reflect-config.json!)
    static Object createByName(String className, Object... args) throws Exception {
        Class<?> cls = Class.forName(className);
        if (args.length == 0) {
            return cls.getDeclaredConstructor().newInstance();
        }
        Class<?>[] argTypes = Arrays.stream(args)
            .map(Object::getClass).toArray(Class[]::new);
        return cls.getDeclaredConstructor(argTypes).newInstance(args);
    }
    
    // Performance: comparar JVM vs Native para cálculo intensivo
    static long computeFibonacci(int n) {
        if (n <= 1) return n;
        long a = 0, b = 1;
        for (int i = 2; i <= n; i++) {
            long c = a + b; a = b; b = c;
        }
        return b;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Native Image Lab ===");
        System.out.printf("VM: %s%n%n", 
            System.getProperty("java.vm.name"));
        
        // Teste 1: computação pura (funciona igualmente em JVM e Native)
        long start = System.nanoTime();
        long fib = 0;
        for (int i = 0; i < 10_000_000; i++) {
            fib = computeFibonacci(40);
        }
        System.out.printf("Fibonacci(40)=%d, tempo: %.2fs%n%n",
            fib, (System.nanoTime() - start) / 1e9);
        
        // Teste 2: reflection (FALHA em native sem reflect-config.json)
        System.out.println("Testando reflection...");
        try {
            Service svc = (Service) createByName(
                "NativeImageLab$Service", "TestService");
            svc.process("hello");
            System.out.println("Reflection: OK");
        } catch (Exception e) {
            System.out.println("Reflection falhou: " + e.getMessage());
            System.out.println("  → Adicione ao reflect-config.json!");
        }
        
        // Teste 3: startup time (compare tempo total de execução)
        System.out.println("\nInspect startup via: time ./myapp");
    }
}
```

```json
// reflect-config.json (para native-image funcionar com reflection acima)
[
  {
    "name": "NativeImageLab$Service",
    "allDeclaredConstructors": true,
    "allDeclaredMethods": true,
    "allDeclaredFields": true
  }
]
```

```bash
# Build commands
# JVM:
javac NativeImageLab.java
java NativeImageLab

# Native Image:
native-image -H:ReflectionConfigurationFiles=reflect-config.json \
             --no-fallback \
             NativeImageLab

# Comparar startup:
time java NativeImageLab      # ~200-500ms JVM startup
time ./nativeimageminglab      # <50ms native startup
```

---

## 6. Tuning

### 6.1 Otimizações de Build

```bash
# Otimização de build básica
native-image -O3 -jar myapp.jar       # máxima otimização (mais lento para buildar)
native-image -Ob -jar myapp.jar       # build rápido (menos otimização)

# Remover símbolos de debug para binário menor
native-image -jar myapp.jar --strip-debug

# Compressão de strings (reduz tamanho)
native-image -jar myapp.jar -H:+CompressEncoding

# GC choice:
# SerialGC: padrão, menor footprint, stop-the-world
# G1GC: menor pauses, maior footprint (enterprise only)
native-image -jar myapp.jar --gc=G1

# Permitir G1 para menores pauses em native:
native-image -jar myapp.jar --gc=G1 -H:G1HeapRegionSize=1m
```

### 6.2 Framework-Specific

```bash
# Micronaut (suporte nativo excelente)
./mvnw package -Dpackaging=native-image

# Quarkus (melhor suporte nativo atualmente)
./mvnw package -Pnative

# Spring Boot 3.x + GraalVM
./mvnw -Pnative native:compile

# Helidon (Oracle, nativo desde o início)
mvn package -Pnative-image
```

---

## 7. Anti-Patterns

### 7.1 Usar Fallback Image sem Perceber

```bash
# native-image sem --no-fallback pode criar "fallback image"
# = binário que embutete JVM e executa via JVM (não nativo!)
# Você pensa que tem native image, mas tem JVM disfarçada

# Sempre use:
native-image --no-fallback -jar myapp.jar
# Se falhar, o problema é explícito (reflection/dynamic não declarado)
```

### 7.2 Esquecer de Exercitar Todos os Caminhos com o Agent

```bash
# RUIM: rodar agent com apenas um request simples
java -agentlib:native-image-agent=... -jar myapp.jar
curl localhost:8080/health  # apenas health check!
# Resultado: reflect-config.json incompleto
# Runtime: ClassNotFoundException para caminhos não exercitados

# BOM: exercitar coverage completa antes de capturar config
java -agentlib:native-image-agent=... -jar myapp.jar
# Execute suite de testes de integração
# Exercite todos os endpoints com dados variados
# Use casos extremos (erros, timeouts, etc.)
```

### 7.3 Static Initializers com Efeitos Colaterais

```java
// RUIM: conexão com banco em static initializer
static {
    dataSource = createDataSource(System.getenv("DB_URL")); // roda em BUILD TIME!
}
// Em build time: DB_URL = ""  → conexão falha → erro de build
// Ou: conexão com banco do CI → snapshot do banco do CI no binário!

// BOM: lazy initialization via CDI/DI ou @Lazy
@Singleton
@Requires(notEnv = Environment.TEST)  // Micronaut example
class DataSourceFactory {
    @Bean
    DataSource dataSource(DataSourceConfig config) {
        return createDataSource(config.getUrl()); // criado em runtime
    }
}
```

---

## 8. War Stories

### 8.1 Lambda com Native Image: 90% Menos Custo

**Contexto:** AWS Lambda em Java (Spring Boot). Cold start: 12 segundos. Timeout de 30 segundos era frequentemente violado em cold starts. Custo: alto (Lambda cobra por tempo × memória).

**Migração para Native Image (Quarkus):**
```bash
./mvnw package -Pnative
# Build: 4 minutos
# Binário: 45MB
```

**Resultados:**
- Cold start: 12s → 0.3s (40× melhor)
- Memória: 512MB → 128MB (Lambda tier mais barato)
- Custo mensal: -87%
- P99 latência: -60% (sem JIT warm-up variability)

**Overhead:** Throughput peak 15% menor vs JVM após warm-up (sem JIT adaptativo). Irrelevante para Lambda (single request per instance).

---

## 9. Lab Prático

**Setup:**
```bash
# Instalar GraalVM (JDK 21+ com native-image incluído)
sdk install java 21.0.1-graalce  # via SDKMAN
# ou
winget install GraalVM.GraalVM.21  # Windows

# Verificar
native-image --version
```

**Exercícios:**
1. Compile `NativeImageLab` sem `reflect-config.json` → observe a falha de reflection
2. Adicione `reflect-config.json` e recompile → reflection funciona
3. Compare startup: `time java NativeImageLab` vs `time ./nativeimageminglab`
4. Use o native-image-agent para gerar configs automaticamente:
   ```bash
   java -agentlib:native-image-agent=config-output-dir=config/ NativeImageLab
   native-image -H:ConfigurationFileDirectories=config/ NativeImageLab
   ```
5. Meça memória RSS com `ps aux` ou `/proc/PID/status` — nativo usa menos?

---

## 10. Leitura Canônica

- **GraalVM Native Image documentation:** graalvm.org/latest/reference-manual/native-image/
- **JEP 295** — Ahead-of-Time Compilation (contexto histórico)
- **Thomas Wuerthinger — One VM to Rule Them All** (OOPSLA 2013)
- **Quarkus + GraalVM guide:** quarkus.io/guides/building-native-image
- **Alina Yurenko — GraalVM Native Image deep-dive** (Devoxx talks)
- **SubstrateVM paper:** doi.org/10.1145/3237009.3237019

---

## 11. Auto-Avaliação

1. O que é "closed-world assumption" e por que ela é necessária para Native Image?
2. Por que reflection exige configuração extra em Native Image?
3. O que o native-image-agent faz e qual é sua limitação principal?
4. O que é heap snapshotting e quais problemas pode causar?
5. Por que PGO é especialmente importante para Native Image?

<details>
<summary>Gabarito</summary>

1. Closed-world assumption: em tempo de build, o analisador assume que o conjunto de classes e métodos alcançáveis é completo e fechado. Nenhuma nova classe será carregada dinamicamente em runtime (exceto as explicitamente declaradas). Isso permite dead code elimination agressiva — classes e métodos não alcançáveis são removidos. Sem essa assumption, o binário teria que incluir toda a JDK para lidar com possível classloading dinâmico, anulando os benefícios de tamanho.

2. Reflection usa strings para referenciar classes/métodos em runtime (`Class.forName("com.example.Foo")`). O analisador de native image não pode inferir o valor de strings em tempo de build (podem vir de config files, banco de dados, entrada do usuário). Sem saber quais classes serão acessadas via reflection, o analisador não pode incluí-las no binário. A solução é declarar explicitamente quais classes/métodos precisam ser acessíveis via reflection.

3. O native-image-agent instrumenta a JVM para rastrear todos os usos de reflection, resources, proxies e JNI durante execução normal. Gera arquivos de configuração (reflect-config.json, etc.) automaticamente. Limitação principal: registra apenas o que foi EXECUTADO durante a sessão de coleta. Se um caminho de código não for exercitado (ex: handler de erro raro, feature não testada), ele não aparece nos arquivos — causando falha em runtime para esses caminhos.

4. Heap snapshotting: native image executa os static initializers das classes em BUILD TIME e congela o estado do heap resultante no binário. Isso acelera o startup (a inicialização já foi feita). Problemas: (a) variáveis de ambiente lidas em static initializers têm valor do ambiente de build, não de runtime; (b) conexões com serviços externos abertas no static initializer apontam para serviços do ambiente de build; (c) classes que mudam comportamento baseado em ambiente (dev vs prod) podem ter comportamento errado.

5. Em JVM tradicional, o JIT coleta perfil de execução real continuamente e recompila métodos quentes com otimizações baseadas em dados reais (inlining decisions, branch prediction, type speculation). Native Image não tem JIT em runtime — o código é compilado apenas uma vez em build time sem informação de perfil. PGO provê esse perfil coletado antecipadamente, permitindo que o compilador faça as mesmas decisões que o JIT faria adaptativamente, resultando em 10-30% de melhora de throughput.

</details>
