# Módulo 2.6.4 — JMH Avançado

## 1. Motivação

Você escreveu um benchmark JMH básico com `@Benchmark` e `@Warmup`. Agora o resultado é "2.5 ns/op" mas a implementação real leva 50 ms. Por quê? O JIT eliminou o cálculo inteiro porque o resultado não foi consumido. O benchmark estava medindo exatamente zero trabalho.

JMH avançado é sobre entender as armadilhas que tornam benchmarks inválidos — e as técnicas para contorná-las: `Blackhole`, `@State`, `@Param`, modos de medição, e o profiler `perfasm` que mostra exatamente quais instruções assembly estão sendo executadas.

---

## 2. Modelo Mental

```
Pipeline de um benchmark JMH:

  @Setup(Level.Trial)          ← executa uma vez por test run
  @Setup(Level.Iteration)      ← executa antes de cada iteração
  @Setup(Level.Invocation)     ← executa antes de CADA chamada (caro!)
  
  Warmup iterations            ← JIT compila e otimiza
  ├── JIT nível 1 (C1): interpretado → compilado básico
  ├── JIT nível 2-3 (C1+profiling): coleta perfil de branch/type
  └── JIT nível 4 (C2/Graal): compilação otimizada completa
  
  Measurement iterations       ← o que você mede
  
  Dead Code Elimination (DCE): JIT percebe resultado não é usado → remove tudo!
  Solution: Blackhole.consume(result) ou retornar valor do @Benchmark
```

---

## 3. Mecânica Interna

### 3.1 BenchmarkMode: o que exatamente você está medindo

```java
@BenchmarkMode(Mode.Throughput)     // ops/segundo — mais comum
@BenchmarkMode(Mode.AverageTime)    // tempo médio por op
@BenchmarkMode(Mode.SampleTime)     // distribui amostras (percentis!)
@BenchmarkMode(Mode.SingleShotTime) // uma única execução (SSD warmup, etc)
@BenchmarkMode(Mode.All)            // todos ao mesmo tempo
```

**Quando usar cada modo:**
- `Throughput`: latência < 1 μs (comparar implementações rápidas)
- `AverageTime`: latência 1 μs–1 ms (alocações, parsing, serialização)
- `SampleTime`: precisa de percentis (P99, P999) — mede tail latency
- `SingleShot`: cold-start, I/O, operações que não devem ser repetidas em loop

### 3.2 TimeUnit e OutputTimeUnit

```java
@OutputTimeUnit(TimeUnit.MICROSECONDS)  // exibe em μs
@OutputTimeUnit(TimeUnit.NANOSECONDS)   // exibe em ns (para sub-μs)
@OutputTimeUnit(TimeUnit.MILLISECONDS)  // para operações lentas
```

### 3.3 Forks: por que múltiplos processos JVM

```java
@Fork(3)  // executa o benchmark em 3 JVMs distintas

// Por quê? JIT tem comportamento não-determinístico:
// - JIT pode escolher diferentes estratégias de compilação por run
// - Estado inicial da JVM afeta otimizações
// - Com 1 fork: resultado pode ser artefato de uma JVM específica
// - Com 3 forks: média mais confiável + desvio padrão honesto
```

**Regra:** use `@Fork(1)` para exploração rápida; `@Fork(3)` ou `@Fork(5)` para resultados publicáveis.

### 3.4 @Param: testar múltiplos valores

```java
@State(Scope.Benchmark)
public class MyBenchmark {
    @Param({"10", "100", "1000", "10000"})
    int size;
    
    List<Integer> list;
    
    @Setup
    public void setup() {
        list = new ArrayList<>(size);
        for (int i = 0; i < size; i++) list.add(i);
    }
    
    @Benchmark
    public int binarySearch() {
        return Collections.binarySearch(list, size / 2);
    }
}
// JMH roda o benchmark para cada combinação de parâmetros
// Output: size=10: X ops/s, size=100: Y ops/s, etc.
```

### 3.5 Dead Code Elimination: o inimigo número 1

```java
// PROBLEMA: JIT detecta que resultado nunca é usado → elimina cálculo
@Benchmark
public void badBenchmark() {
    Math.sqrt(x);  // resultado ignorado → JIT remove a chamada inteira!
    // Mede apenas: chamada de função vazia = 0.3 ns
}

// SOLUÇÃO 1: retornar o resultado (JMH usa Blackhole interno)
@Benchmark
public double goodBenchmark1() {
    return Math.sqrt(x);  // JMH consome o retorno
}

// SOLUÇÃO 2: Blackhole explícito (para múltiplos resultados)
@Benchmark
public void goodBenchmark2(Blackhole bh) {
    bh.consume(Math.sqrt(x));
    bh.consume(Math.log(x));
    // Ambos são "consumidos" — JIT não pode eliminá-los
}
```

**Como Blackhole funciona:** `bh.consume(value)` é uma chamada para um método que o JIT **não pode inline** (marcado especialmente no bytecode). Isso força o JIT a computar `value` mas descarta o resultado sem escrever em memória.

### 3.6 Constant Folding: outra forma de DCE

```java
// PROBLEMA: o JIT detecta que x é constante e computa resultado em compile time
@State(Scope.Benchmark)
public class FoldingProblem {
    final int x = 42;  // constante! JIT resolve em compile time
    
    @Benchmark
    public int bad() {
        return x * x;  // JIT substitui por 1764 — mede literalmente nada
    }
    
    // SOLUÇÃO: usar campo não-final e definir em @Setup
    int y;
    
    @Setup
    public void setup() { y = 42; }
    
    @Benchmark
    public int good() {
        return y * y;  // JIT não pode dobrar — y pode mudar
    }
}
```

### 3.7 perfasm: ver o assembly gerado

```bash
# Requer: hsdis (HotSpot Disassembler) instalado
# Download: https://github.com/AdoptOpenJDK/jitwatch/tree/master/hsdis

# Perfil com perfasm:
java -jar benchmarks.jar MyBenchmark -prof perfasm -f 1 -wi 3 -i 3

# Output: assembly anotado com frequência de execução
# Buscar: SIMD instructions (ymm/xmm registers) = auto-vectorization
# Buscar: call instructions inesperadas = JIT não inlinou algo
# Buscar: CAS instructions = lock ou AtomicX em uso
```

### 3.8 Profilers JMH disponíveis

```bash
-prof gc         # métricas de GC por operação
-prof stack      # sampling de CPU durante benchmark
-prof perfnorm   # hardware counters normalizados por op (cycles/op, L1miss/op)
-prof perfasm    # assembly annotado
-prof jfr        # gera arquivo JFR durante o benchmark
-prof async      # integração com async-profiler
-prof xperfasm   # Linux perf + asm (mais detalhado que perfasm)
```

---

## 4. Observar

### Lendo output JMH

```
Benchmark                 (size)  Mode  Cnt    Score    Error  Units
MyBench.binarySearch          10  avgt    5    0.042 ±  0.003  us/op
MyBench.binarySearch         100  avgt    5    0.089 ±  0.011  us/op
MyBench.binarySearch        1000  avgt    5    0.142 ±  0.009  us/op
MyBench.binarySearch       10000  avgt    5    0.198 ±  0.017  us/op
                                                │        │
                                                │        └─ ± = 95% CI
                                                └─ Score = média

Error < 5% do Score → resultado confiável
Error > 10% do Score → JVM instável, aumentar warmup ou forks
```

### Detectar benchmark problemático

```
Score = 0.001 ns/op → provavelmente DCE (JIT eliminou o trabalho)
Score alto com error muito alto → interferência do GC ou JIT
Score diminui conforme warmup aumenta → JIT ainda não estabilizou
```

---

## 5. Medir

### Setup de benchmark para CI

```bash
# Executar subset de benchmarks com resultado em JSON:
java -jar benchmarks.jar ".*HashMap.*" \
    -f 3 -wi 5 -i 10 \
    -rff results.json -rf json \
    -bm avgt -tu us

# Comparar com JMH-Visualizer ou script Python:
python3 compare_benchmarks.py baseline.json current.json
```

---

## 6. Tuning do JMH

### Configuração para benchmarks de microbenchmark (< 1 μs)

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 10, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(value = 3, jvmArgsAppend = {
    "-XX:+UseG1GC",
    "-Xms256m", "-Xmx256m",  // heap fixo: evita GC durante medição
    "-XX:+AlwaysPreTouch"    // pré-alocar páginas: evita page faults
})
@State(Scope.Benchmark)
public class PreciseBenchmark { ... }
```

### Configuração para benchmarks de latência com percentis

```java
@BenchmarkMode(Mode.SampleTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 5)
@Measurement(iterations = 10, time = 10)  // mais tempo = mais amostras
@Fork(3)
// JMH SampleTime dá P50, P90, P95, P99, P99.9, P99.99, P100
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Setup no nível Invocation (muito caro)

```java
// ERRADO: @Setup(Level.Invocation) executa ANTES DE CADA benchmark call
// Com 1M ops/s, isso significa 1M vezes por segundo de setup!
@Setup(Level.Invocation)  // ← overhead domina o resultado
public void setupData() {
    data = new byte[1024];
}

// CORRETO: fazer setup no nível Trial ou Iteration
@Setup(Level.Iteration)   // uma vez por iteração de medição (~1s)
public void setupData() {
    data = new byte[1024];
}
```

### Anti-pattern 2: Estado compartilhado entre threads sem @State correto

```java
// Scope.Benchmark = uma instância compartilhada entre todas as threads
// Scope.Thread    = uma instância por thread (sem sharing)
// Scope.Group     = uma instância por grupo de threads (avançado)

// ERRADO para benchmark paralelo com estado mutável:
@State(Scope.Benchmark)  // compartilhado → race condition nas medições!
public class SharedMutableState {
    int counter = 0;  // threads concorrentes escrevem aqui!
}

// CORRETO para estado independente por thread:
@State(Scope.Thread)
public class PerThreadState {
    int counter = 0;  // cada thread tem o seu
}
```

### Anti-pattern 3: Heap insuficiente causando GC durante medição

```java
// GC durante medição = spikes de latência que poluem resultados
// SEMPRE definir heap fixo e pré-alocar em benchmarks sensíveis:
@Fork(jvmArgsAppend = {"-Xms2g", "-Xmx2g", "-XX:+AlwaysPreTouch"})
// Xms = Xmx: heap nunca cresce → sem GC de expansão
// AlwaysPreTouch: pages mapeadas na inicialização → sem page faults
```

### Anti-pattern 4: Não especificar @Fork — usar default

```java
// Default do JMH pode ser @Fork(1) dependendo da versão
// Um fork = um run = sem validação estatística

// SEMPRE especificar explicitamente:
@Fork(3)  // mínimo para publicar resultados
// Com @Fork(1): resultado pode ser ruído de JVM específica
```

### Anti-pattern 5: Comparar benchmarks compilados com versões de JDK diferentes

```java
// JDK 17 vs JDK 21 podem ter JIT diferente, GC padrão diferente
// Comparações devem ser feitas com EXATAMENTE o mesmo JDK + flags
// Usar @Fork com -jvmVersion para fixar versão se possível
```

---

## 8. War Stories

### "Nosso novo algoritmo era 1000× mais rápido" (era DCE)

Uma equipe benchmarkjou um novo algoritmo de compressão e obteve "0.001 ns/op" vs "10 μs/op" do algoritmo antigo. Parecia um breakthrough. O problema: o novo algoritmo retornava um `byte[]` que não era consumido pelo benchmark. O JIT eliminou toda a compressão.

```java
// Benchmark "milagroso" (ERRADO):
@Benchmark
public void compress() {
    newAlgorithm.compress(data);  // resultado ignorado → DCE!
}

// Fix: retornar ou usar Blackhole
@Benchmark
public byte[] compress() {
    return newAlgorithm.compress(data);  // resultado consumido pelo JMH
}
```

Após o fix: novo algoritmo era 15% mais rápido — excelente, mas não 1000×.

### "Benchmark mostrava speedup que produção não replicava"

Um benchmark de HashMap vs ConcurrentHashMap mostrava ConcurrentHashMap 20% mais rápido. Em produção: 30% mais lento. O benchmark usava `@State(Scope.Thread)` — uma instância de HashMap por thread, sem contention real. O ConcurrentHashMap é mais lento para acesso single-threaded; seu overhead de coerência só se paga com múltiplas threads.

Fix: benchmark com `@State(Scope.Benchmark)` + `@Threads(8)` para simular contention real.

---

## 9. Lab Prático

```java
import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;
import org.openjdk.jmh.runner.Runner;
import org.openjdk.jmh.runner.options.*;
import java.util.*;
import java.util.concurrent.TimeUnit;

/**
 * Lab: JMH avançado — demonstrando DCE, Blackhole, @Param, perfasm
 *
 * Compile: mvn clean package (ou via jmh archetype)
 * Run:     java -jar target/benchmarks.jar -f 1 -wi 3 -i 5
 * Perfasm: java -jar target/benchmarks.jar -prof perfasm -f 1 -wi 3 -i 5
 */
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(value = 2, jvmArgsAppend = {"-Xms128m", "-Xmx128m", "-XX:+AlwaysPreTouch"})
public class AdvancedJMHLab {
    
    // ── Experimento 1: DCE vs Blackhole ──────────────────────────────────
    double x = Math.PI;
    
    @Benchmark
    public void mathSqrt_dce() {
        Math.sqrt(x);  // ← DCE! JIT elimina esta chamada
    }
    
    @Benchmark
    public double mathSqrt_return() {
        return Math.sqrt(x);  // ← correto: JMH consome o retorno
    }
    
    @Benchmark
    public void mathSqrt_blackhole(Blackhole bh) {
        bh.consume(Math.sqrt(x));  // ← correto: Blackhole consume
    }
    
    // ── Experimento 2: @Param para testar múltiplos tamanhos ─────────────
    @Param({"8", "64", "512", "4096"})
    int listSize;
    
    List<Integer> sortedList;
    
    @Setup
    public void setupList() {
        sortedList = new ArrayList<>(listSize);
        for (int i = 0; i < listSize; i++) sortedList.add(i * 2);
    }
    
    @Benchmark
    public int binarySearch() {
        return Collections.binarySearch(sortedList, listSize);
    }
    
    @Benchmark
    public int linearSearch() {
        int target = listSize;
        for (int i = 0; i < sortedList.size(); i++) {
            if (sortedList.get(i) == target) return i;
        }
        return -1;
    }
    
    // ── Experimento 3: Constant Folding ──────────────────────────────────
    final int constantX = 12345;  // constante! JIT pode dobrar
    int variableX;
    
    @Setup
    public void setupVariable() {
        variableX = 12345;  // mesmo valor mas não-final
    }
    
    @Benchmark
    public int multiply_constant() {
        return constantX * constantX;  // JIT resolve para 152399025 em compile time!
    }
    
    @Benchmark
    public int multiply_variable() {
        return variableX * variableX;  // JIT não pode dobrar
    }
    
    // ── Experimento 4: String operations (allocation benchmark) ──────────
    String[] words = {"hello", "world", "java", "performance", "benchmark"};
    
    @Benchmark
    public String concat_plus() {
        String result = "";
        for (String w : words) result += w;  // cria N Strings intermediárias!
        return result;
    }
    
    @Benchmark
    public String concat_builder() {
        StringBuilder sb = new StringBuilder(32);
        for (String w : words) sb.append(w);
        return sb.toString();
    }
    
    @Benchmark
    public String concat_join() {
        return String.join("", words);
    }
    
    // ── Programmatic runner ───────────────────────────────────────────────
    public static void main(String[] args) throws Exception {
        Options opts = new OptionsBuilder()
            .include(AdvancedJMHLab.class.getSimpleName())
            .forks(1)
            .warmupIterations(3)
            .measurementIterations(5)
            .build();
        
        new Runner(opts).run();
    }
}
```

**Experimentos:**
1. Compare `mathSqrt_dce` vs `mathSqrt_return` — deve mostrar grande diferença (DCE em ação)
2. Use `-prof gc` e compare `concat_plus` vs `concat_builder` — ver allocations/op
3. Use `-prof perfasm` em `binarySearch` — observar instruções de comparação e branch
4. Adicione `@Param` a listSize e plote curva de performance vs tamanho

---

## 10. Leitura Canônica

- **JMH Samples** (openjdk/jmh/samples) — exemplos oficiais cobrindo todos os pitfalls
- **Aleksey Shipilëv** — "JMH: State of the Art Microbenchmarking" — talk essencial no YouTube
- **Nitsan Wakart** — "JMH — Death by 1000 Cuts" — armadilhas avançadas
- **Brendan Gregg** — "perf Examples" (brendangregg.com) — contexto para `perfasm`

---

## 11. Auto-Avaliação

1. O que é Dead Code Elimination no contexto de JMH e como `Blackhole` a previne?
2. Por que usar múltiplos `@Fork` em vez de só um?
3. Qual é a diferença entre `Mode.Throughput` e `Mode.SampleTime`?
4. Quando você usaria `@State(Scope.Thread)` vs `@State(Scope.Benchmark)`?
5. O que `perfasm` mostra que outros profilers não mostram?

<details>
<summary>Gabarito</summary>

1. DCE: JIT percebe que o resultado de um cálculo não é usado e remove o cálculo inteiro. `Blackhole.consume(value)` é um método que o JIT não pode inline (marcado internamente), forçando o JIT a computar `value` mas sem escrever em memória. Retornar o valor do `@Benchmark` também funciona — JMH consome o valor internamente.

2. Cada fork é um processo JVM novo com estado de JIT e compilação fresh. Um único fork pode ter comportamento específico daquela JVM: o JIT pode ter escolhido uma estratégia de compilação particular, estado inicial de memória pode diferir. Com múltiplos forks, a média e desvio padrão representam comportamento mais geral, não um artefato de uma JVM.

3. `Throughput` mede quantas operações por segundo o benchmark executa — adequado para operações rápidas onde você quer maximizar volume. `SampleTime` amostra o tempo de cada invocação individualmente, permitindo calcular percentis (P99, P999) — adequado para analisar tail latency onde outliers importam.

4. `Scope.Thread`: uma instância por thread de benchmark — simula acesso sem sharing, ideal quando você quer medir uma estrutura de dados em uso single-threaded. `Scope.Benchmark`: uma instância compartilhada entre todas as threads — simula concorrência real, ideal quando você quer medir comportamento sob contention (ex: ConcurrentHashMap vs synchronized HashMap).

5. `perfasm` mostra o código assembly gerado pelo JIT com anotações de frequência de execução para cada instrução. Isso revela: se o JIT está usando SIMD (vetorização automática), se há CAS instructions inesperadas (lock implícito), se o JIT está gerando código eficiente ou bloated, e quais instruções específicas são os hotspots dentro de um método — informação que nenhum profiler de stack sampling pode fornecer.

</details>
