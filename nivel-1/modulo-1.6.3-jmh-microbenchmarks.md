# Módulo 1.6.3 — JMH: Microbenchmarks Corretos na JVM

> **Pré-requisitos:** Módulo 1.4.1 (JIT Compilation), Módulo 1.6.1 (JFR e async-profiler)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Benchmarks naïve na JVM são instrumentos de medição quebrados. As otimizações do JIT — dead code elimination, constant folding, inlining, loop unrolling — tornam benchmarks ingênuos completamente inválidos sem que o desenvolvedor perceba.

```java
// Este benchmark parece correto. Está fundamentalmente quebrado:
long start = System.currentTimeMillis();
for (int i = 0; i < 1_000_000; i++) {
    result = compute(i);
}
System.out.println("Tempo: " + (System.currentTimeMillis() - start) + "ms");
```

Problemas que invalidam este resultado:
1. **Dead code elimination:** `result` não é usado fora do loop → JIT elimina o loop inteiro → tempo: 0ms.
2. **Constant folding:** se `compute(i)` é pura e `i` é "constante" do ponto de vista do JIT → resultado pre-calculado.
3. **Sem warm-up:** primeiras iterações rodam no interpretador (100× mais lento) → média distorcida.
4. **Resolução de timer:** `currentTimeMillis()` tem resolução de 1–15ms no Windows — inútil para operações de microssegundos.
5. **JIT re-compilation durante medição:** deoptimização e re-otimização acontecem dentro do loop de medição.

JMH (Java Microbenchmark Harness), criado por Aleksey Shipilëv no Oracle Labs, resolve todos esses problemas sistematicamente.

### Por que isso importa

Microbenchmarks corretos são essenciais para:

- **Validar otimizações:** confirmar que um fix de performance realmente melhorou, e quanto.
- **Comparar alternativas:** `HashMap` vs `TreeMap`, `synchronized` vs `ReentrantLock`, JSON vs MessagePack.
- **Detectar regressões em CI:** benchmarks rodando em cada PR detectam degradações antes de ir a produção.
- **Guiar decisões de design:** escolher entre abordagens com dados, não suposições.

### Impacto real em produção

| Situação | Sem JMH | Com JMH |
|---|---|---|
| "Otimizamos a serialização" | Benchmark ingênuo mostra 10× — pode ser DCE | Medição real mostra 1.3× — expectativa calibrada |
| Comparação de algoritmos | Resultados invertem dependendo da ordem de execução | Resultados reproduzíveis com IC < 2% |
| PR com regressão de 15× | Testes unitários passam — ninguém percebe | JMH no CI bloqueia o merge com evidência |
| "TreeMap é mais rápido que HashMap" | Benchmark com estado contaminado confirma incorretamente | JMH correto mostra HashMap 3–5× mais rápido |

### Sintomas de benchmarks incorretos

- Resultados variam 10× entre runs do mesmo benchmark.
- "0 ns/op" ou números impossíveis (método que faz cálculo pesado em 1ns).
- Ordem de execução dos benchmarks afeta os resultados.
- Ambiente de CI com 2 cores dá resultados completamente diferentes do desenvolvimento com 16 cores.

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**JMH (Java Microbenchmark Harness):** framework oficial do OpenJDK para benchmarks de baixo nível em Java. Usa geração de código (annotation processor) para criar harness de medição preciso que contorna as otimizações do JIT.

**Dead code elimination (DCE):** otimização do JIT que remove código cujo resultado nunca é observado. O JIT prova que o valor computado não afeta nenhuma saída → elimina o código.

**Constant folding:** otimização do JIT que pre-calcula expressões cujos operandos são constantes em compile-time. `Math.sqrt(4.0)` → substituído por `2.0` sem chamar `sqrt`.

**Warm-up:** período em que o JIT compila o código de interpretado para nativo. Benchmarks medidos durante warm-up capturam o interpretador, não o código otimizado.

**Blackhole:** objeto especial do JMH que "consome" valores de forma que o JIT não pode provar que não são usados — impedindo DCE sem overhead mensurável.

**Fork:** execução do benchmark em uma JVM separada com estado JIT limpo. Cada fork começa do zero, eliminando contaminação de JIT history entre benchmarks.

**Steady state:** estado em que o código está totalmente compilado pelo JIT (tier 4, C2) e as otimizações se estabilizaram. É o que se quer medir.

**`@State`:** classe anotada que contém o estado do benchmark — campos usados pelos métodos `@Benchmark`. Inicializado antes da medição, fora do loop cronometrado.

### Terminologia técnica

| Termo | Significado |
|---|---|
| Iteration | Uma rodada de medição (ex: 1 segundo de execuções do método) |
| Trial | Uma série completa de warm-up + measurement iterations em um fork |
| Fork | Execução em JVM separada — elimina contaminação de JIT |
| `ops/s` | Operações por segundo (modo Throughput) |
| `µs/op` | Microssegundos por operação (modo AverageTime) |
| IC (Intervalo de Confiança) | `±X` no resultado JMH — range de incerteza estatística |
| `gc.alloc.rate.norm` | Bytes alocados por operação (medido pelo profiler `-prof gc`) |
| Safepoint poll | Instrução inserida pelo JIT para permitir pausas do GC durante benchmark |
| `@CompilerControl` | Anotação para controlar inlining do JIT em um método específico |

### Modos de benchmark

| Modo | Output | Melhor para |
|---|---|---|
| `Throughput` | ops/s | Comparar throughput relativo, operações rápidas |
| `AverageTime` | µs/op ou ns/op | Latência média de uma operação |
| `SampleTime` | p50/p90/p99/p99.9/max | Tail latency, distribuição completa |
| `SingleShotTime` | ms/op (uma execução) | Cold start, inicialização, estado inicial |
| `All` | Todos os acima | Exploração inicial |

### Níveis de `@Setup` / `@TearDown`

| Level | Quando executa | Uso típico |
|---|---|---|
| `Trial` | Uma vez por fork | Inicializar estruturas pesadas, conexões |
| `Iteration` | Uma vez por iteration (1s) | Reset de contadores, limpeza entre rodadas |
| `Invocation` | Antes de CADA chamada | Raramente — overhead distorce medição se > 1µs |

---

## 3. Base Teórica

### Estatística de benchmarks: intervalos de confiança

JMH reporta IC 99% (`± X`) para cada benchmark. Esse número é calculado a partir da variância entre iterations:

```
Dado N iterations com tempo médio t̄ e desvio padrão s:

IC 99% = t̄ ± t_{α/2, N-1} × (s / √N)

Para N=10 iterations, t_{0.005, 9} ≈ 3.25

Exemplo:
  Tempos (µs): 42.1, 41.8, 42.5, 42.0, 43.1, 41.9, 42.3, 42.7, 41.6, 42.4
  t̄ = 42.24 µs, s = 0.43 µs
  IC 99% = 42.24 ± 3.25 × (0.43 / √10) = 42.24 ± 0.44 µs

Resultado JMH: 42.240 ± 0.441 µs/op  ← confiável (IC < 2%)

Se IC > 10% do valor médio: benchmark instável
  → Aumentar iterations ou fork
  → Verificar interferência de GC ou JIT re-compilation
```

### Comparação de dois benchmarks: significância estatística

Dois benchmarks com scores sobrepostos não podem ser distinguidos:

```
A: 42.0 ± 5.0 µs/op
B: 44.0 ± 5.0 µs/op
→ ICs se sobrepõem: diferença NÃO é estatisticamente significativa
  (o intervalo de A inclui valores maiores que a média de B)

A: 42.0 ± 1.0 µs/op
B: 44.0 ± 1.0 µs/op
→ ICs não se sobrepõem: diferença É significativa (B é ~5% mais lento)

Regra: para afirmar que A > B, o IC inferior de B deve estar acima
       do IC superior de A (ou usar t-test formal).
```

### Effect size: o que a diferença significa na prática

Além de significância estatística, avaliar relevância prática:

```
Diferença absoluta: B - A = 2.0 µs
Diferença relativa: (B - A) / A = 4.7%

Relevância:
  Em hot path chamado 1M vezes: 2µs × 1M = 2s por ciclo → relevante
  Em path chamado 1x por request: 2µs em p99 de 500ms = 0.0004% → irrelevante

Lei de Amdahl: speedup_max = 1 / (1 - p + p/speedup_método)
  p = fração do tempo que o método representa no sistema completo
  Se p = 0.001 (0.1%): speedup_max = 1.001× — não vale otimizar
```

### JIT tiered compilation e warm-up

O HotSpot usa compilação em camadas (tiered compilation). Um benchmark não aquecido mede camadas erradas:

```
Execuções do método    Nível de compilação     Velocidade relativa
─────────────────────────────────────────────────────────────────
1   – ~2.000           Nível 0: Interpretador   1× (baseline)
2.000 – ~10.000        Nível 1-2: C1 simples    3–5×
10.000 – ~20.000       Nível 3: C1 + profiling  5–10×
> 20.000               Nível 4: C2 (full optim) 10–100×

Warm-up adequado:
  @Warmup(iterations=5, time=2s)
  = ~10s de execução contínua antes de medir
  = método chamado milhões de vezes → garantidamente em Nível 4

Sintoma de warm-up insuficiente:
  Primeiras iterations têm score muito diferente das últimas
  JMH reporta: "iteration 1: 5.2µs, iteration 2: 4.8µs, ..., iteration 5: 0.9µs"
  → Os primeiros valores eram C1; o último é C2
```

---

## 4. Funcionamento na JVM

### Como o annotation processor do JMH gera código

JMH usa `jmh-generator-annprocess` para gerar código de benchmark em tempo de compilação:

```
Código do usuário:              Código gerado (simplificado):
                                
@Benchmark                      // BenchmarkClass_myMethod_jmhTest.java:
public int myMethod() {         public void myMethod_avgt_jmhStub(
    return compute(x);              InfraControl control,
}                                   RawResults results,
                                    BenchmarkClass_jmhState state,
                                    Blackhole blackhole) {
                                    long startTime = System.nanoTime();
                                    long operations = 0;
                                    do {
                                        blackhole.consume(
                                            state.myMethod() // chama seu código
                                        );
                                        operations++;
                                    } while (!control.isDone());
                                    results.operations = operations;
                                    results.time = System.nanoTime() - startTime;
                                }

O loop gerado garante:
  - Blackhole.consume() em todo resultado
  - Timing com System.nanoTime() (resolução ~1ns em Linux)
  - Controle de término por tempo (não por contagem)
  - Overhead do loop subtraído calibração interna
```

### Blackhole: como previne DCE internamente

```java
// Implementação simplificada do Blackhole:
public final class Blackhole {
    // Campos voláteis: JIT não pode provar que outro thread não lê
    public volatile Object o1;
    public volatile Object o2;

    public final void consume(Object obj) {
        // Alterna entre o1 e o2 para evitar que JIT elimine a escrita:
        if (tlr > tlrMask) {
            o1 = obj;
        } else {
            o2 = obj;
        }
    }

    public final void consume(int value) {
        // Para primitivos: campos voláteis int
        if (tlr > tlrMask) { i1 = value; } else { i2 = value; }
    }
}

// Por que funciona:
// O JIT não pode provar que nenhuma outra thread lê o1/o2
// → Deve manter o valor "vivo" → Não pode eliminar a computação que o produziu
// Overhead: ~1ns por consume() — desprezível para métodos > 10ns
```

### Como o JIT interage com benchmarks JMH

Otimizações que JMH previne ou controla:

**1. Dead Code Elimination (DCE):**
```java
// JIT vê:
int result = heavyCompute(x);  // result nunca lido depois
// → Elimina heavyCompute(x)

// JMH previne via Blackhole.consume(result) ou return result
```

**2. Constant Folding:**
```java
// JIT vê: Math.sqrt(4.0) → sempre 2.0 → substitui por constante
// JMH previne via @State com campo não-final:
@State(Scope.Benchmark)
class S { double value = 4.0; } // não final → JIT não assume constante
```

**3. Loop Unrolling:**
```java
// JIT pode unroll o loop de medição → métricas de "por iteração" distorcidas
// JMH controla: usa loops calibrados com threshold de iterações
// e mede "overhead do loop" separadamente (via baseline)
```

**4. Inlining indesejado:**
```java
// JIT pode inlinar callee no caller, mudando o que está sendo medido:
@Benchmark
public int measureCaller() {
    return helper(); // JIT inlina helper() → mede código inlinado, não chamada
}

// Controlar com @CompilerControl:
@CompilerControl(CompilerControl.Mode.DONT_INLINE)
private int helper() { return heavyCompute(); }
```

### Fork e estado JIT: por que cada fork começa do zero

```
Sem fork (@Fork(0)):
  JVM 1: benchmark A → benchmark B → benchmark C
  Estado JIT da JVM:
    Após A: JIT compilou código de A, criou perfil de frequência
    B inicia: JIT history de A pode influenciar compilação de B
    C inicia: JIT history de A+B contamina C
  → Resultados não reproduzíveis, ordem-dependentes

Com @Fork(3):
  Fork 1 (JVM nova): benchmark A | benchmark B | benchmark C
  Fork 2 (JVM nova): benchmark A | benchmark B | benchmark C  
  Fork 3 (JVM nova): benchmark A | benchmark B | benchmark C
  
  Cada JVM começa com JIT profile vazio.
  Cada benchmark vê o mesmo estado JIT inicial.
  Resultados de 3 forks agregados: média e IC refletem variação real.
```

---

## 5. Ferramentas e Instrumentação

### Setup do projeto JMH

```xml
<!-- pom.xml — configuração completa para JMH 1.37 -->
<dependencies>
    <dependency>
        <groupId>org.openjdk.jmh</groupId>
        <artifactId>jmh-core</artifactId>
        <version>1.37</version>
    </dependency>
    <dependency>
        <groupId>org.openjdk.jmh</groupId>
        <artifactId>jmh-generator-annprocess</artifactId>
        <version>1.37</version>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.5.1</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals><goal>shade</goal></goals>
                    <configuration>
                        <finalName>benchmarks</finalName>
                        <transformers>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                <mainClass>org.openjdk.jmh.Main</mainClass>
                            </transformer>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                        </transformers>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### Anotações essenciais com explicação de cada parâmetro

```java
@BenchmarkMode(Mode.AverageTime)
// Throughput: ops/s | AverageTime: µs/op | SampleTime: percentis | SingleShotTime: cold

@OutputTimeUnit(TimeUnit.MICROSECONDS)
// Granularidade do resultado: NANOSECONDS para operações rápidas, MICROSECONDS para médias

@Warmup(iterations = 5, time = 2, timeUnit = TimeUnit.SECONDS)
// 5 rodadas de 2s cada = 10s de warm-up → JIT atinge tier 4 (C2)

@Measurement(iterations = 10, time = 2, timeUnit = TimeUnit.SECONDS)
// 10 rodadas de 2s cada = 20s de medição → IC estatístico confiável

@Fork(value = 3, jvmArgs = {"-Xmx512m", "-Xms512m", "-XX:+UseG1GC"})
// 3 JVMs separadas; jvmArgs controla condições idênticas ao ambiente alvo

@State(Scope.Thread)
// Thread: instância por thread | Benchmark: compartilhada | Group: por grupo
public class MyBenchmark {

    @Param({"10", "1000", "100000"})
    // Executa o benchmark com cada valor — útil para medir comportamento por tamanho
    int size;

    List<Integer> data;

    @Setup(Level.Trial)
    public void setup() {
        data = new ArrayList<>(size);
        IntStream.range(0, size).forEach(data::add);
    }

    @Benchmark
    public int sumList() {
        int sum = 0;
        for (int x : data) sum += x;
        return sum;   // retornar previne DCE — JMH consome automaticamente
    }
}
```

### Executando benchmarks: comandos essenciais

```bash
# Build e execução completa:
mvn clean package -q
java -jar target/benchmarks.jar

# Filtrar benchmarks por nome (regex):
java -jar target/benchmarks.jar MyBenchmark
java -jar target/benchmarks.jar ".*serialize.*"

# Flags da linha de comando (sobrescreve anotações):
java -jar target/benchmarks.jar \
  -wi 5    \   # warm-up iterations
  -w  2s   \   # warm-up time
  -i  10   \   # measurement iterations
  -r  2s   \   # measurement time
  -f  3    \   # forks
  -t  4    \   # threads
  MyBenchmark

# Output JSON para CI e comparação programática:
java -jar target/benchmarks.jar -rf json -rff results.json MyBenchmark

# Listar todos os benchmarks disponíveis:
java -jar target/benchmarks.jar -l
```

### Profilers integrados do JMH

```bash
# GC profiler — imprescindível para detectar pressão de GC:
java -jar target/benchmarks.jar -prof gc MyBenchmark
# Saída adicional por benchmark:
#   gc.alloc.rate          = MB/s alocados
#   gc.alloc.rate.norm     = bytes/operação ← o mais importante
#   gc.count               = número de GC collections durante o benchmark
#   gc.time                = tempo total em GC

# Stack profiler — sampling básico de CPU:
java -jar target/benchmarks.jar -prof stack MyBenchmark

# async-profiler integrado (JMH 1.35+):
java -jar target/benchmarks.jar \
  -prof "async:event=cpu;output=flamegraph;dir=/tmp/jmh-flames" \
  MyBenchmark
# Gera flame graph por benchmark — correlaciona hotspot com benchmark específico

# perfnorm — contadores de hardware por operação (Linux, requer perf):
java -jar target/benchmarks.jar -prof perfnorm MyBenchmark
# Saída: cycles/op, instructions/op, branch-misses/op, cache-misses/op

# perfasm — assembly gerado pelo JIT com anotações de perf:
java -jar target/benchmarks.jar -prof perfasm MyBenchmark
# Saída: código assembly do método benchmarkado com contagem de ciclos por instrução
```

---

## 6. Metodologia Prática

### Processo de desenvolvimento de benchmark confiável

```
1. DEFINIR o que medir
   └── "Quero medir o throughput de serialização JSON com Jackson
        em objetos de 10, 100, e 1000 campos"

2. ISOLAR a variável
   └── O benchmark deve medir APENAS a serialização — não:
       - Construção do objeto (mover para @Setup)
       - Parsing do resultado (benchmark separado)
       - I/O de rede (pertence a benchmark de integração)

3. ESCREVER o benchmark
   └── @State com dados de entrada em @Setup(Level.Trial)
   └── @Benchmark que retorna ou consume o resultado
   └── @Param para variação de entrada

4. VALIDAR a sanidade
   └── Resultado = 0 ns? → DCE provável
   └── Variance > 20%? → Interferência de GC, JIT re-compilation
   └── Ordem de execução muda resultados? → Falta de fork

5. INTERPRETAR com cuidado
   └── ICs se sobrepõem? → Diferença não é significativa
   └── Diferença percentual × frequência de chamada = impacto real?
   └── Condições do benchmark representam produção?

6. INTEGRAR ao CI
   └── Threshold: benchmark não pode regredir > 10% vs baseline
   └── Armazenar results.json por PR para comparação histórica
```

### Fluxo de decisão: qual modo usar

```
O que você quer medir?
│
├─ Quantas operações por segundo (comparação relativa)?
│   └─ Mode.Throughput
│
├─ Tempo médio por operação (latência média)?
│   └─ Mode.AverageTime + OutputTimeUnit.MICROSECONDS
│
├─ Distribuição de latência (p99, p99.9)?
│   └─ Mode.SampleTime — único modo que mostra tail latency
│
├─ Quanto tempo demora a primeira execução (cold start)?
│   └─ Mode.SingleShotTime com @Warmup(iterations=0)
│
└─ Explorar sem saber o que esperar?
    └─ Mode.All — mostra todos os modos simultaneamente
```

### Checklist de validação de benchmark

```java
// Antes de publicar resultados de um JMH benchmark:

// 1. IC < 5%?
//    Resultado: 42.3 ± 0.8 µs/op  ← OK (1.9%)
//    Resultado: 42.3 ± 9.1 µs/op  ← RUIM (21.5%) → aumentar iterations/forks

// 2. Varredura de sanidade — método identidade deve ser ~1ns:
@Benchmark
public int baseline() { return 1; }  // se >> 1ns: overhead de harness alto

// 3. Teste de DCE — dobrar trabalho deve dobrar tempo:
@Benchmark
public int single() { return compute(x); }

@Benchmark
public int double_work(Blackhole bh) {
    bh.consume(compute(x));
    return compute(x + 1);  // se tempo não dobrou: DCE ou caching
}

// 4. Teste de warm-up adequado:
// Rode com -wi 1 e -wi 10 — resultados devem ser idênticos
// Se diferem > 10%: warm-up insuficiente
```

---

## 7. Hands-on / Laboratório

### Setup

```bash
cd lab-1.6.3
mvn clean package -q
java -jar target/benchmarks.jar -l  # listar benchmarks disponíveis
```

### Benchmark 1: estruturas de dados (complexidade algorítmica)

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;
import java.util.*;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 2)
@Fork(value = 3, jvmArgs = {"-Xmx256m", "-Xms256m"})
@State(Scope.Thread)
public class CollectionBenchmark {

    @Param({"100", "10000", "1000000"})
    int size;

    List<Integer> arrayList;
    Set<Integer> hashSet;
    Map<Integer, Integer> hashMap;
    int[] lookupKeys;

    @Setup(Level.Trial)
    public void setup() {
        arrayList = new ArrayList<>(size);
        hashSet   = new HashSet<>(size * 2);
        hashMap   = new HashMap<>(size * 2);
        lookupKeys = new int[1000];
        Random rng = new Random(42);

        for (int i = 0; i < size; i++) {
            arrayList.add(i);
            hashSet.add(i);
            hashMap.put(i, i * 2);
        }
        for (int i = 0; i < lookupKeys.length; i++) {
            lookupKeys[i] = rng.nextInt(size);
        }
    }

    // O(n) — degradação linear com tamanho
    @Benchmark
    public void arrayListContains(Blackhole bh) {
        for (int key : lookupKeys) bh.consume(arrayList.contains(key));
    }

    // O(1) amortizado
    @Benchmark
    public void hashSetContains(Blackhole bh) {
        for (int key : lookupKeys) bh.consume(hashSet.contains(key));
    }

    // O(1) amortizado — compara get vs contains
    @Benchmark
    public void hashMapGet(Blackhole bh) {
        for (int key : lookupKeys) bh.consume(hashMap.get(key));
    }
}
```

**Resultado esperado:**
```
CollectionBenchmark.arrayListContains  size=100        avgt  30       842 ±   12  ns/op
CollectionBenchmark.arrayListContains  size=10000      avgt  30     85312 ±  943  ns/op
CollectionBenchmark.arrayListContains  size=1000000    avgt  30   8753291 ± 8821  ns/op
CollectionBenchmark.hashSetContains    size=100        avgt  30        48 ±    1  ns/op
CollectionBenchmark.hashSetContains    size=10000      avgt  30        51 ±    2  ns/op
CollectionBenchmark.hashSetContains    size=1000000    avgt  30        54 ±    3  ns/op
CollectionBenchmark.hashMapGet         size=1000000    avgt  30        56 ±    2  ns/op

→ arrayListContains: O(n) — 10000× mais lento com size=1M vs size=100
→ hashSetContains: O(1) — praticamente constante
```

### Benchmark 2: ❌ broken vs ✅ correto — DCE e constant folding

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(3)
@State(Scope.Benchmark)
public class CorrectnessDemo {

    double value = 4.0;  // não-final: impede constant folding

    // ❌ BROKEN: DCE elimina o cálculo (resultado não usado)
    @Benchmark
    public void brokenDCE() {
        Math.sqrt(value);  // resultado ignorado → JIT elimina
    }

    // ❌ BROKEN: constant folding (valor literal)
    @Benchmark
    public double brokenConstantFolding() {
        return Math.sqrt(4.0);  // JIT calcula em compile-time
    }

    // ✅ CORRETO: retornar o resultado (JMH consume)
    @Benchmark
    public double correctReturn() {
        return Math.sqrt(value);  // campo não-final → calculado a cada vez
    }

    // ✅ CORRETO: Blackhole explícito
    @Benchmark
    public void correctBlackhole(Blackhole bh) {
        bh.consume(Math.sqrt(value));
    }
}
```

**Como diagnosticar DCE:**
```bash
# Executar e comparar:
java -jar target/benchmarks.jar CorrectnessDemo

# Esperado:
# brokenDCE:             ~0.3 ns/op  ← DCE eliminado o método
# brokenConstantFolding: ~0.3 ns/op  ← JIT substituiu por constante
# correctReturn:         ~4.0 ns/op  ← Math.sqrt() real
# correctBlackhole:      ~4.1 ns/op  ← Math.sqrt() real + Blackhole overhead
```

### Benchmark 3: contadores concorrentes

```java
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 2)
@Fork(3)
@State(Scope.Benchmark)
public class CounterBenchmark {

    AtomicLong atomic  = new AtomicLong();
    LongAdder  adder   = new LongAdder();
    volatile long vol  = 0;

    // Synchronized counter
    long synced = 0;
    synchronized void syncedIncrement() { synced++; }

    @Benchmark
    @Threads(1)
    public long atomicSingle() { return atomic.incrementAndGet(); }

    @Benchmark
    @Threads(8)
    public long atomicContended() { return atomic.incrementAndGet(); }

    @Benchmark
    @Threads(8)
    public void longAdderContended() { adder.increment(); }

    @Benchmark
    @Threads(8)
    public void synchronizedContended() { syncedIncrement(); }
}
```

**Resultado esperado com 8 threads:**
```
atomicContended:    ~150M ops/s  (CAS: contenção com 8 threads)
longAdderContended: ~800M ops/s  (striped: sem contenção central)
synchronizedContended: ~100M ops/s (monitor lock: mais lento)
atomicSingle:      ~400M ops/s  (sem contenção: mais rápido que contended)

→ LongAdder > AtomicLong sob alta contenção (módulo 1.5.1: por quê?)
→ AtomicLong sem contenção (1 thread) > AtomicLong com 8 threads
```

### Executar com profiler GC

```bash
# Ver alocações por operação (bytes/op):
java -jar target/benchmarks.jar -prof gc CollectionBenchmark

# Saída extra esperada:
# gc.alloc.rate.norm = 0 B/op (hashSetContains — sem alocação)
# gc.alloc.rate.norm = 0 B/op (arrayListContains — sem alocação)
# Isso confirma que o bottleneck é CPU (scan linear), não GC
```

### Critério de sucesso

- `hashSetContains` é ≥ 100× mais rápido que `arrayListContains` para `size=1000000`.
- `brokenDCE` e `brokenConstantFolding` mostram < 1 ns/op (confirmando DCE/folding).
- `correctReturn` e `correctBlackhole` mostram ~4 ns/op (Math.sqrt real).
- `longAdderContended` tem throughput > `atomicContended` com 8 threads.
- IC de todos os benchmarks < 5% do valor médio.

---

## 8. Casos Reais

### Caso 1 — "TreeMap mais rápido que HashMap? Benchmark quebrado."

**Sistema:** equipe avaliando trocar `HashMap` por `TreeMap` para manter ordem de inserção (mal entendido — `LinkedHashMap` seria a escolha correta).

**Benchmark original:**
```java
// Benchmark rodando na mesma JVM sem fork, compartilhando estado:
@Benchmark public boolean treeMapGet()  { return treeMap.containsKey(key); }
@Benchmark public boolean hashMapGet()  { return hashMap.containsKey(key); }
// Resultado: TreeMap 30% mais rápido — impossível pela complexidade O(log n) vs O(1)
```

**Root cause:** sem `@Fork`, o JIT compilou `treeMapGet()` primeiro — aquecendo o cache de classe `Integer` (usada como chave). Quando `hashMapGet()` rodou, encontrou um estado de cache diferente. A **ordem de declaração** dos métodos `@Benchmark` mudava o resultado em 50%.

**Fix com JMH correto:**
```java
@Fork(3)  // JVM separada por benchmark
@State(Scope.Thread)
public class MapBenchmark {
    @Setup(Level.Trial)  // estado independente por fork
    public void setup() { /* ... */ }
    // Resultado correto: HashMap 3-5× mais rápido que TreeMap
}
```

---

### Caso 2 — "JMH detecta regressão de 15× que testes unitários ignoraram"

**Sistema:** serviço de mensageria. PR "trivial" que mudou `byte[]` pre-alocado para `new byte[]`.

**Mudança:**
```java
// Antes:
private static final byte[] BUFFER = new byte[1024]; // reutilizado

// Depois (PR):
byte[] buffer = new byte[1024]; // alocado por chamada — "mais limpo"
```

**Testes unitários:** passaram. Funcionalmente idêntico.

**JMH CI:**
```
BEFORE: SerializationBenchmark.serialize  avgt  30   42.3 ± 0.8  µs/op
        gc.alloc.rate.norm               = 40 B/op

AFTER:  SerializationBenchmark.serialize  avgt  30  634.1 ± 9.2  µs/op  ← 15× MAIS LENTO
        gc.alloc.rate.norm               = 624 B/op  ← 15× mais alocação

CI falhou: regressão detectada (+1399%)
```

PR bloqueado automaticamente. Root cause: `new byte[1024]` × 10M ops/s = 10GB/s de alocação → GC a cada 100ms → p99 disparou.

**Lição:** benchmarks JMH em CI detectam regressões de performance que testes unitários são estruturalmente incapazes de detectar.

---

## 9. Anti-patterns

### Anti-pattern 1 — `@Fork(0)`: estado JIT contaminado

```java
// ❌ NUNCA fazer:
@Fork(0)
public class ContaminatedBenchmark { ... }

// Problema: todos os benchmarks rodam na JVM do runner
// JIT history de benchmark A contamina compilação de benchmark B
// Reprodutibilidade: zero — ordem de execução muda resultados em 20-50%

// ✅ Correto: sempre @Fork(2) ou mais para benchmarks sérios
@Fork(value = 3, jvmArgs = {"-Xmx512m"})
```

---

### Anti-pattern 2 — Dead code elimination silencioso

```java
// ❌ Resultado não usado → JIT elimina:
@Benchmark
public void broken() {
    String json = mapper.writeValueAsString(obj);  // resultado descartado
    // JIT vê que 'json' nunca é usado → elimina a chamada inteira
    // Tempo medido: ~0 ns (overhead do harness apenas)
}

// ✅ Retornar ou usar Blackhole:
@Benchmark
public String correct() {
    return mapper.writeValueAsString(obj);  // JMH consume o resultado
}

// ✅ Ou com Blackhole explícito:
@Benchmark
public void correctBH(Blackhole bh) {
    bh.consume(mapper.writeValueAsString(obj));
}
```

---

### Anti-pattern 3 — `@Setup(Level.Invocation)` para métodos rápidos

```java
// ❌ Setup por invocação para benchmark de nanosegundos:
@Setup(Level.Invocation)  // executa ANTES de cada chamada
public void clearList() {
    list.clear();  // se list tem 1M elementos: O(n) = milissegundos
}
// Resultado: você está medindo list.clear(), não o benchmark real

// ✅ Correto: pre-alocar cópias no Trial setup:
@Setup(Level.Trial)
public void setup() {
    copies = new List[10_000];
    for (int i = 0; i < copies.length; i++) {
        copies[i] = new ArrayList<>(originalData);
    }
    idx = 0;
}

@Benchmark
public List<Integer> sort() {
    List<Integer> list = copies[idx++ % copies.length]; // lista pré-pronta
    Collections.sort(list);
    return list;
}
```

---

### Anti-pattern 4 — Comparar variantes que medem coisas diferentes

```java
// ❌ Comparação inválida — variáveis diferentes:
@Benchmark public void varA() { new ArrayList<>(1000).add(item); } // cria lista
@Benchmark public void varB() { existingList.add(item); }           // reutiliza lista

// Não é comparação de ArrayList.add() — é comparação de (criação + add) vs add

// ✅ Correto: isolar a variável sendo medida:
@State(Scope.Thread)
public class AddState {
    List<Integer> list;
    @Setup(Level.Iteration) public void reset() { list = new ArrayList<>(1000); }
}

@Benchmark public void varA(AddState s) { s.list.add(item); } // só mede add()
@Benchmark public void varB(AddState s) { s.list.add(item); } // idêntico — baseline
// Agora A e B medem exatamente a mesma coisa (útil para comparar implementações)
```

---

### Anti-pattern 5 — Usar benchmark para decidir sem contexto de produção

```java
// ❌ "Benchmark mostrou que B é 3% mais rápido → usar B em produção"

// Problemas:
// 1. IC de 3% com ±2%: diferença dentro do erro estatístico
// 2. Método chamado 1000x/request mas request é I/O-bound (99% em banco):
//    ganho de 3% em 1% do tempo = 0.03% de ganho no p99 — irrelevante
// 3. Benchmark usa dados uniformes; produção tem distribuição diferente (skew)

// ✅ Correto: benchmark + Lei de Amdahl + representatividade dos dados:
// - Medir fração p do método no sistema completo (via flame graph)
// - Calcular impacto máximo: 1/(1-p+p/speedup)
// - Só otimizar se impacto > 5% do p99 de produção
// - Usar @Param com distribuição representativa de produção
```

---

### Anti-pattern 6 — Benchmark sem verificação de GC durante medição

```java
// ❌ Benchmark que causa GC durante medição → variance alta, resultados ruins:
@Benchmark
public List<Map<String,Object>> createHeavyObjects() {
    List<Map<String,Object>> list = new ArrayList<>();
    for (int i = 0; i < 10_000; i++) {
        list.add(Map.of("key", "value-" + i));
    }
    return list;
}
// Se GC pausa durante medição: iteration leva 3× mais que as outras
// IC esplode: 2.3 ± 1.8 ms/op (78% de erro)

// ✅ Usar -prof gc para quantificar:
// java -jar benchmarks.jar -prof gc MyBenchmark
// Se gc.count > 0 durante medição: aumentar heap ou reduzir alocação por iteração
// Garantir: @Fork jvmArgs="-Xmx2g" ou usar dados menores por iteration
```

---

## 10. Checklist Operacional

### Antes de escrever o benchmark

- [ ] Definido o que exatamente será medido (isolar a variável)?
- [ ] Dados de entrada preparados em `@Setup(Level.Trial)` (fora do loop cronometrado)?
- [ ] Resultado retornado ou consumido por `Blackhole` (prevenir DCE)?
- [ ] `@State` com campos não-final para prevenir constant folding?
- [ ] `@Param` adicionado para variar tamanho de entrada se relevante?

### Configuração do benchmark

- [ ] `@Fork(value ≥ 2)` para eliminar contaminação de JIT?
- [ ] `@Warmup(iterations ≥ 5, time ≥ 1s)` para atingir steady state?
- [ ] `@Measurement(iterations ≥ 10, time ≥ 1s)` para IC confiável?
- [ ] Modo correto selecionado: `SampleTime` para tail latency?
- [ ] `jvmArgs` no `@Fork` refletem condições de produção (heap, GC)?

### Validação dos resultados

- [ ] IC < 5% do valor médio?
- [ ] Teste de sanidade (método identidade ~1ns)?
- [ ] Teste de DCE (dobrar trabalho dobra o tempo)?
- [ ] `-prof gc` executado para verificar alocações por operação?
- [ ] ICs de benchmarks comparados não se sobrepõem (diferença é real)?
- [ ] Impacto avaliado pela Lei de Amdahl antes de otimizar?

### Integração ao CI

- [ ] Benchmark adicionado ao CI com threshold de regressão (ex: +10%)?
- [ ] `results.json` armazenado por commit para comparação histórica?
- [ ] Baseline atualizado após otimizações intencionais?

---

## 11. Deep Dive — Nível Expert

### `@CompilerControl`: controle fino de inlining

```java
import org.openjdk.jmh.annotations.CompilerControl;

public class InliningControl {

    // Forçar inlining (default para métodos pequenos):
    @CompilerControl(CompilerControl.Mode.INLINE)
    private int smallHelper() { return x + 1; }

    // Proibir inlining — mede custo de chamada de método:
    @CompilerControl(CompilerControl.Mode.DONT_INLINE)
    private int measureCallOverhead() { return x + 1; }

    // Proibir otimização completamente (para simular código não-otimizado):
    @CompilerControl(CompilerControl.Mode.EXCLUDE)
    private int noOptimization() { return expensiveCompute(); }
}

// Uso: quando você quer medir especificamente o overhead de chamada de método
// vs o custo do código inlinado:
@Benchmark
public int withInlining() { return smallHelper(); }      // inlinado: ~1ns

@Benchmark
public int withoutInlining() { return measureCallOverhead(); } // call: ~3ns
// Diferença = custo de uma chamada de método virtual
```

### perfasm: ver o assembly gerado pelo JIT

```bash
# Requer: hsdis (hotspot disassembler plugin)
# Download: https://github.com/openjdk/jdk/tree/master/src/utils/hsdis

# Rodar com perfasm:
java -jar target/benchmarks.jar -prof perfasm \
     -jvmArgs "-XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly" \
     MyBenchmark.myMethod

# Output (trecho):
#   0x00007f3a4b1b2a40:   mov    %eax,%r11d    ; move resultado
#   0x00007f3a4b1b2a43:   add    $0x1,%r11d    ; incremento
#   0x00007f3a4b1b2a47:   mov    %r11d,%eax    ; salvar resultado
#   0x00007f3a4b1b2a4a:   ret                  ; retornar

# Por que usar:
# - Ver se JIT vetorizou um loop (instruções ymm/xmm = SIMD)
# - Confirmar que inlining aconteceu (método não aparece como call)
# - Verificar que Blackhole não está sendo otimizado pelo JIT
# - Detectar safepoint polls excessivos que adicionam overhead
```

### Comparação estatística formal com JMH Result Comparator

```java
// Comparar dois conjuntos de resultados JMH programaticamente:
import org.openjdk.jmh.results.RunResult;
import org.openjdk.jmh.results.format.*;

// Executar e coletar resultados:
Options opts = new OptionsBuilder()
    .include("MyBenchmark")
    .resultFormat(ResultFormatType.JSON)
    .result("results.json")
    .build();
Collection<RunResult> results = new Runner(opts).run();

// Para cada resultado, extrair IC e comparar:
for (RunResult r : results) {
    Statistics stats = r.getPrimaryResult().getStatistics();
    System.out.printf("%s: %.3f ± %.3f %s/op (IC 99%%)%n",
        r.getParams().getBenchmark(),
        stats.getMean(),
        stats.getConfidenceIntervalAt(0.99)[1] - stats.getMean(),
        r.getParams().getTimeUnit());
}
```

### JMH no CI: threshold de regressão automático

```bash
#!/bin/bash
# ci-benchmark.sh — roda benchmarks e falha se houver regressão > 10%

# Baseline (armazenado em artifact do CI):
BASELINE="benchmarks-baseline.json"

# Executar benchmarks do PR:
java -jar target/benchmarks.jar \
  -wi 5 -i 10 -f 2 \
  -rf json -rff pr-results.json \
  CriticalPathBenchmarks

# Comparar com baseline:
python3 compare-benchmarks.py \
  --baseline "$BASELINE" \
  --current pr-results.json \
  --threshold 0.10 \
  --fail-on-regression

# compare-benchmarks.py:
# - Parse os dois JSONs
# - Para cada benchmark: calcular diferença percentual
# - Se qualquer benchmark regredir > threshold: exit(1) → CI falha
# - Reportar quais benchmarks regrediram e quanto
```

### Benchmarks de latência com `SampleTime` e percentis

```java
@BenchmarkMode(Mode.SampleTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 5)  // mais tempo para amostrar tail events
@Fork(3)
@State(Scope.Benchmark)
public class LatencyBenchmark {

    @Benchmark
    public String serializeWithJackson() throws Exception {
        return MAPPER.writeValueAsString(data);
    }
}

// Output de SampleTime:
// Benchmark             p0.00  p0.50   p0.90   p0.99   p0.999  p1.00
// serializeWithJackson   1.2µs  4.3µs  12.1µs  45.2µs  280µs  1200µs
//                                              ^p99    ^GC pauses

// O p99 alto (45µs vs p50 de 4µs) indica outliers periódicos
// Executar com -prof gc para confirmar se são GC pauses
```

### Armadilha de loop unrolling e overhead de harness

```java
// JMH gera um loop de medição — o overhead do loop não é zero:
// Em benchmarks de operações de 1-2ns, o loop em si pode ser ~0.3ns

// Subtrair overhead do harness:
@Benchmark
public void baseline() { }  // mede apenas o harness

@Benchmark
public int measure() { return myOperation(); }

// Overhead real = measure() - baseline()
// JMH faz isso automaticamente para Throughput e AverageTime
// Para SampleTime: o overhead não é subtraído — incluir no IC

// Para operações < 5ns: usar JMH com loop manual dentro do @Benchmark:
@Benchmark
@OperationsPerInvocation(1000)
public void loopedOps(Blackhole bh) {
    for (int i = 0; i < 1000; i++) {
        bh.consume(veryFastOp(i));
    }
}
// JMH divide o tempo total por 1000 (operações por invocação)
// Reduz overhead relativo do harness para 0.03%
```

---

## 12. Exercícios

### Básico

**B1 — Identificar problemas:**
Para cada benchmark abaixo, identifique o problema e corrija:

```java
// a)
@Benchmark
public void benchmarkA() {
    int result = expensiveCompute(data);
}

// b)
@Benchmark
public double benchmarkB() {
    return Math.log(2.71828);  // e ≈ Math.E
}

// c)
@Fork(0)
@Benchmark
public int benchmarkC() {
    return hashMap.get(key);
}
```

---

**B2 — Interpretação de resultados:**
Dado o resultado JMH abaixo, responda:

```
Benchmark                Mode  Cnt   Score    Error  Units
MyService.methodA        avgt   30  142.3  ±  87.4  µs/op
MyService.methodB        avgt   30   48.2  ±   0.9  µs/op
MyService.methodC        avgt   30   48.9  ±   1.1  µs/op
```

a) Qual benchmark tem resultado não confiável? Por quê?
b) `methodB` e `methodC` são diferentes? Justifique estatisticamente.
c) O que você faria para tornar `methodA` confiável?

---

**B3 — Configuração correta:**
Escreva as anotações JMH completas para um benchmark que: mede serialização JSON de um objeto de 50 campos, testa com tamanhos de 1, 10, e 100 objetos, precisa de IC < 3%, e deve detectar tail latency (p99).

---

### Intermediário

**I1 — Benchmark de comparação:**
Implemente um benchmark JMH que compara `String.format()`, `StringBuilder`, e `String.concat()` para construção de uma string com 5 variáveis. Use `Mode.AverageTime` e `@Param` para variar o número de concatenações (1, 10, 100). Execute com `-prof gc` e compare `gc.alloc.rate.norm`. Explique os resultados em termos do que o JIT faz com cada abordagem.

---

**I2 — Detectar e corrigir benchmark quebrado:**
O benchmark abaixo produz resultados inconsistentes (IC > 30%). Identifique todas as causas e corrija:

```java
@BenchmarkMode(Mode.Throughput)
@Warmup(iterations = 1)
@Measurement(iterations = 3)
@Fork(0)
@State(Scope.Benchmark)
public class BrokenBenchmark {
    List<String> items;

    @Setup(Level.Invocation)
    public void setup() {
        items = new ArrayList<>();
        for (int i = 0; i < 100_000; i++) items.add("item-" + i);
    }

    @Benchmark
    public void sort() {
        Collections.sort(items);
    }
}
```

---

### Avançado

**A1 — Benchmark com `SampleTime` e análise de percentis:**
Implemente um benchmark que mede latência de `HashMap.computeIfAbsent()` com `@Threads(4)` e `Mode.SampleTime`. Analise: (a) qual é o p99 em comparação com o p50, (b) o que causa os outliers de cauda (use `-prof gc` para confirmar), (c) como reduzir o p99 mantendo o mesmo throughput.

---

**A2 — CI benchmark pipeline:**
Projete um pipeline completo de benchmark em CI para um serviço de serialização crítico. Inclua: (a) quais benchmarks incluir, (b) como gerar e armazenar o baseline, (c) threshold de regressão e justificativa, (d) como lidar com variação estatística legítima (CI tem menos cores que dev), (e) o que fazer quando um benchmark regride.

---

**A3 — Análise de assembly com perfasm:**
Configure `hsdis` e execute um benchmark com `-prof perfasm` para o método `hashSetContains`. Analise o assembly gerado: (a) o JIT usou instruções SIMD? (b) há safepoint polls no loop? (c) o método foi inlinado ou há uma `call` instrução? (d) o que o assembly revela sobre a implementação interna de `HashSet.contains()`?

---

## 13. Resumo Executivo

- **Benchmarks naïve na JVM são inválidos** — DCE, constant folding, e falta de warm-up produzem números sem sentido (0ns, 1000× mais rápido que possível).
- **JMH resolve sistematicamente todos os problemas** — geração de código, Blackhole, forks separados, warm-up controlado, IC estatístico.
- **`@Fork(0)` invalida o benchmark** — o JIT history de benchmarks anteriores contamina a compilação; sempre usar `@Fork(≥2)`.
- **Retornar ou usar Blackhole é obrigatório** — qualquer cálculo cujo resultado não é "observado" pode ser eliminado pelo JIT.
- **`@State` com campos não-final previne constant folding** — campos `final` ou literais permitem que o JIT pre-calcule tudo em compile-time.
- **IC > 10% = resultado não confiável** — aumentar `iterations` ou `fork`; verificar se GC está pausando durante medição.
- **ICs sobrepostos = diferença não significativa** — não concluir que A > B se os intervalos se sobrepõem.
- **`Mode.SampleTime` é o único modo que revela tail latency** — `Throughput` e `AverageTime` escondem outliers.
- **`-prof gc` é obrigatório para otimizações de alocação** — `gc.alloc.rate.norm` (bytes/op) confirma se o fix reduziu pressão de GC.
- **JMH em CI detecta regressões que testes unitários ignoram** — mudanças "triviais" podem ser 15× mais lentas; benchmarks com threshold automático bloqueiam merges problemáticos.

---

## 14. Próximo Módulo

Este módulo fecha o Pilar 6 — Profiling, Observabilidade & Diagnóstico. Você agora tem o kit completo: JFR para observabilidade contínua (1.6.1), flame graphs para encontrar bottlenecks (1.6.2), e JMH para medir o impacto de otimizações com precisão (1.6.3).

O **Módulo 1.7.1 — Linux e OS para JVM Engineers** abre o Pilar 7 — Hardware e OS. Você aprenderá como o sistema operacional interage com a JVM: scheduler de threads (CFS no Linux), gerenciamento de memória virtual (pages, huge pages, swap), impact de NUMA em alocações de heap, e como syscalls de I/O (epoll, io_uring) afetam o throughput de aplicações Java. Esses conceitos transformam o entendimento de por que um flame graph mostra `SocketRead` como bottleneck e o que você pode fazer no nível de OS para reduzir essa latência.

---

*Fontes canônicas:*

| Fonte | Por que ler |
|---|---|
| OpenJDK JMH — GitHub (jmh-samples/) | Exemplos oficiais cobrindo todas as armadilhas |
| Aleksey Shipilëv — "JMH: The Lesser Of Many Evils" (blog.shipilev.net) | Por que benchmarks Java são difíceis, por quem criou o JMH |
| Aleksey Shipilëv — "Nanotrusting the Nanotime" (FOSDEM 2014) | Por que medir tempo em nanosegundos é profundamente difícil |
| Scott Oaks — *Java Performance* (O'Reilly 2020), Cap. 2 | Benchmarking methodology e JMH na prática |
| Nitsan Wakart — "JMH Tutorial" (psy-lob-saw.blogspot.com) | Tutorial detalhado com pitfalls e casos edge |
