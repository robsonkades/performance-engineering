# Módulo 3.2.2 — GraalVM JIT vs C2: Quando e Por Quê Usar

> **Pré-requisitos:** 3.2.1 (Template Interpreter e C2), 2.4.1 (PrintCompilation)
> **Tempo estimado:** 4 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 3 — Advanced

## 1. Por que isto importa

GraalVM como JIT (compilador substituto ao C2, escrito em Java) não é uma curiosidade acadêmica. Em benchmarks de produção da Oracle, Netflix e Twitter, GraalVM JIT supera C2 em 5-30% em workloads específicos. Mas em outros workloads, C2 ganha. Entender as diferenças arquiteturais permite escolher com dados, não com marketing.

Além disso, o GraalVM introduz técnicas que estão sendo incorporadas ao OpenJDK: Partial Escape Analysis, Speculative Optimization, e o pipeline de compilação que alimenta a native-image (Módulo 3.4.4).

---

## 2. Modelo Mental

```
C2 (HotSpot JIT, escrito em C++)         GraalVM JIT (escrito em Java)
┌──────────────────────────┐             ┌──────────────────────────────┐
│ IR: Sea-of-nodes (ideal) │             │ IR: HIR → MIR → LIR (phases) │
│ Linguagem: C++           │             │ Linguagem: Java              │
│ Escrito: anos 90         │             │ Escrito: 2012+               │
│ Otimizações maduras      │             │ Otimizações modernas         │
│ Partial Escape: não      │             │ Partial Escape: SIM!         │
│ Profile guided: C1 data  │             │ Profile guided: C1 data      │
│ Tempo de compilação: N   │             │ Tempo de compilação: 1.2-3×N │
│ Peak throughput: base    │             │ Peak throughput: +5-30%      │
└──────────────────────────┘             └──────────────────────────────┘

Como ativar:
  GraalVM JIT como substituto do C2:
  java -XX:+UnlockExperimentalVMOptions \
       -XX:+UseJVMCICompiler \           ← ativa JVMCI (Java-level JIT interface)
       -XX:+EnableJVMCI \
       MyApp
  
  Já incluso se usar GraalVM JDK:
  $GRAALVM_HOME/bin/java MyApp          ← usa GraalVM JIT por default
```

---

## 3. Mecânica Interna

### 3.1 JVMCI: Java-level Compiler Interface

A interface que permite GraalVM funcionar como JIT é a **JVMCI** (JVM Compiler Interface), padronizada em JEP 243 (JDK 9). JVMCI permite que código Java substitua o compilador C2:

```java
// JVMCI permite implementar um compilador JIT em Java:
// O HotSpot passa o bytecode (como BCI) + profiling data (TypeProfiles)
// O compilador retorna código nativo (byte[] de instruções de máquina)
// O HotSpot instala o código nativo e começa a despachar para ele

// Estrutura simplificada da API:
interface JVMCICompiler {
    CompilationResult compileMethod(CompilationRequest request);
}
```

A JVM continua responsável por: interpreter, C1 (nível 1-3), GC, threading. Apenas o C2 é substituído pelo GraalVM.

### 3.2 Pipeline de compilação do GraalVM JIT

```
Bytecode + Profiling Data
         │
         ▼
    ┌─────────────────────────────────────────────────┐
    │ GraphBuilder: Bytecode → Graal IR (HIR/MIR)     │
    │ - Parsing de bytecodes para nós de IR           │
    │ - Inserção de guards para type assumptions      │
    │ - Inlining (mais agressivo que C2)              │
    └─────────────────────────────────────────────────┘
         │
         ▼
    ┌─────────────────────────────────────────────────┐
    │ High-Level Optimizations                        │
    │ - Partial Escape Analysis (PEA)                 │
    │ - Conditional Elimination                       │
    │ - Phi Simplification                            │
    │ - Loop transformations                          │
    └─────────────────────────────────────────────────┘
         │
         ▼
    ┌─────────────────────────────────────────────────┐
    │ Low-Level Optimizations                         │
    │ - Linear Scan Register Allocation               │
    │ - Machine code emission (AMD64/AArch64)         │
    └─────────────────────────────────────────────────┘
```

### 3.3 Partial Escape Analysis: a vantagem principal do GraalVM

O C2 tem escape analysis "total" (todo-ou-nada): se um objeto escapa em qualquer caminho do código, assume-se que sempre escapa e o objeto é alocado no heap.

O GraalVM implementa **Partial Escape Analysis** (PEA): um objeto pode "virtualizar" (ser mantido como escalar) na maioria dos caminhos de execução, sendo materializado no heap **apenas nos caminhos onde realmente escapa**.

```java
// Exemplo de PEA:
void processEvent(Event e) {
    Result r = new Result();  // alocado aqui
    
    if (e.isError()) {
        log.warn("Error: " + r.getMessage());  // r escapa para logging
        return;  // 1% dos casos
    }
    
    // 99% dos casos: r só é usado localmente
    r.compute(e.getData());
    publish(r.getValue());  // só o VALUE é passado, não o objeto r
}
```

Com C2: `r` escapa para `log.warn()` no ramo de erro → C2 assume que sempre escapa → aloca no heap em 100% dos casos.

Com PEA do GraalVM: `r` é virtualizado nos 99% de casos sem erro. Apenas nos 1% de erro, o objeto é materializado. Resultado: 99% menos alocações no heap para esse objeto.

### 3.4 Speculative Optimizations e Deoptimização no GraalVM

```java
// GraalVM pode especular mais agressivamente que C2:

// Especulação de tipo: assumir que um campo nunca é null
// e eliminar null-check, inserindo deoptimização se a assunção falhar.

// Especulação de método: assumir que um método abstrato nunca será
// substituído por uma nova subclasse (stable class assumption).
// Eliminar vtable dispatch → inline direto.

// Se a assunção falhar (nova subclasse carregada):
// → Deoptimização do método
// → Recompilação com assunção mais conservadora
// Custo: uma deoptimização é caro (μs), mas a especulação ganha ns em cada chamada
```

### 3.5 Comparação de características

| Característica | C2 (HotSpot) | GraalVM JIT |
|---|---|---|
| Linguagem de implementação | C++ | Java |
| Partial Escape Analysis | Não | Sim (grande vantagem) |
| Speculative optimizations | Limitado | Extensivo |
| Tempo de compilação (vs C2) | 1× baseline | 1.2-3× mais lento |
| Compilation thread count | Proporcional a nCPU | Proporcional a nCPU |
| Peak throughput típico | Baseline | +5-30% em workloads selecionados |
| Latência de warmup (JIT) | Baseline | ~20-40% mais lento p/ warming |
| Suporte a native-image | Não (JIT only) | Sim (AOT) |
| Maturidade | Muito alta | Alta (production desde 2019) |
| Overhead de CPU | Baseline | +5-15% em compilação |

### 3.6 Quando GraalVM JIT supera C2

```
GraalVM JIT ganha em:
  ✓ Workloads com muitas alocações temporárias (PEA elimina mais)
  ✓ Código com muitas interfaces e chamadas polimórficas (especulação)
  ✓ Frameworks de alto nível (Spring, Hibernate) com muito boxing
  ✓ Código gerado dinamicamente (lambdas, streams complexos)
  ✓ Workloads de longa duração (JIT tem mais tempo para otimizar)

C2 ganha em:
  ✓ Código numérico intensivo (C2 tem mais intrinsics maduros)
  ✓ Loops simples com operações de array (C2 vectorization bem calibrada)
  ✓ Warmup rápido necessário (C2 compila mais rápido)
  ✓ Ambientes com CPU limitada (GraalVM JIT usa mais CPU para compilar)
```

---

## 4. Como Observar

### Ativar GraalVM JIT em OpenJDK 21

```bash
# Método 1: usar GraalVM JDK (recomendado para produção)
sdk install java 21.0.2-graalce  # via SDKMan
export JAVA_HOME=$GRAALVM_HOME
java MyApp  # usa GraalVM JIT automaticamente

# Método 2: usar community GraalVM compiler como JVMCI em OpenJDK
# Baixar graal-compiler.jar da página de releases do GraalVM
java -XX:+UnlockExperimentalVMOptions \
     -XX:+EnableJVMCI \
     -XX:+UseJVMCICompiler \
     --module-path graal-compiler.jar \
     MyApp

# Verificar que GraalVM está ativo:
java -XX:+PrintCompilation 2>&1 | grep -E "JVMCI|Graal"
# Output: GraalCompiler aparece como compilador
```

### Comparar compiladores com JMH

```bash
# Benchmark com C2:
java -jar benchmarks.jar MyBench -f 3 -rff c2-results.json -rf json

# Benchmark com GraalVM JIT:
$GRAALVM_HOME/bin/java -jar benchmarks.jar MyBench -f 3 \
    -rff graal-results.json -rf json

# Comparar:
python compare_benchmarks.py c2-results.json graal-results.json
```

### Diagnóstico de compilação GraalVM

```bash
# GraalVM tem seu próprio log de compilação:
java -Dgraal.PrintCompilation=true \
     -Dgraal.Dump=:2 \            # dump do IR (requer IGV para visualizar)
     MyApp

# Ideal Graph Visualizer (IGV): ferramenta de visualização do IR do GraalVM
# Download: labs.oracle.com/technology/igv
```

---

## 5. Como Medir Corretamente

### Warmup mais longo para GraalVM JIT

```java
// GraalVM JIT compila mais devagar → warmup maior é necessário
@Warmup(iterations = 10, time = 2)  // C2: 5 iterações suficiente
                                     // GraalVM: 10+ iterações para estabilizar

// Verificar estabilização: score não deve variar > 5% entre iterações
// JMH com -v EXTRA mostra score por iteração:
// java -jar benchmarks.jar -f 1 -v EXTRA MyBench
```

### Isolar efeito do compilador de efeito de GC

```bash
# GraalVM JDK usa G1 por padrão. Para isolar efeito do JIT:
# usar MESMO GC em ambos os testes

java -XX:+UseG1GC MyBench  # C2 com G1
$GRAALVM_HOME/bin/java -XX:+UseG1GC MyBench  # GraalVM com G1
```

---

## 6. Tuning & Decisões

### Quando migrar para GraalVM JIT

```
Candidatos fortes para migração:
  □ Aplicação Java heavy-allocation (muitos objetos temporários)
  □ Uso intenso de lambdas, streams, Optional, boxing
  □ Frameworks como Spring, Quarkus, Micronaut
  □ Aplicações de processamento de dados (Flink, Spark jobs)
  □ Long-running services (horas a dias de uptime)
  
Não migrar:
  □ Latência de startup crítica (GraalVM JIT demora mais para warming)
  □ CPU muito limitada (GraalVM usa mais CPU p/ compilação)
  □ Código numérico especializado sem alocações (C2 normalmente igual ou melhor)
  □ Ambientes onde native-image é mais adequado (Módulo 3.4.4)
```

### Flags de tuning específicas do GraalVM JIT

```bash
# Controlar agressividade de especulação:
-Dgraal.MaximumEscapeAnalysisArrayLength=128  # EA para arrays até 128 elems
-Dgraal.PartialEscapeAnalysis=true           # default: true (PEA ativa)

# Limitar uso de CPU pelo compilador:
-Dgraal.CompilerThreads=4                    # limitar threads de compilação

# Habilitar dump de IR para análise (CUIDADO: muito verboso):
-Dgraal.Dump=:2 -Dgraal.MethodFilter=MyClass::myMethod
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Comparar sem aquecer corretamente

```bash
# ERRADO: comparar throughput no primeiro minuto
# GraalVM JIT ainda está compilando métodos nesse período
# Resultado: GraalVM parece mais lento quando na verdade está em warmup

# CORRETO: aguardar 5-10 minutos de carga antes de coletar métricas
# Ou usar JMH com warmup suficiente (10+ iterações de 2s)
```

### Anti-pattern 2: Assumir que GraalVM JIT sempre ganha

```bash
# Fazer testes de benchmark ANTES de migrar produção
# Workloads numéricos intensivos podem ser MAIS lentos com GraalVM
# (ex: código de image processing, serialização binária)

# Processo correto:
# 1. Identificar os 3 métodos mais quentes (async-profiler)
# 2. Criar benchmarks JMH para esses métodos
# 3. Comparar C2 vs GraalVM JIT nesses benchmarks específicos
# 4. Decisão baseada em dados, não em promessas de marketing
```

### Anti-pattern 3: Confundir GraalVM JIT com GraalVM native-image

```
GraalVM JIT: substituto do C2, compilação JIT em runtime
             → código Java roda na JVM, mas compilado pelo GraalVM
             → startup similar ao HotSpot, peak performance melhor

GraalVM native-image: AOT compilation, código compilado em build-time
             → startup muito mais rápido (~10-100ms)
             → sem JVM em runtime (executável standalone)
             → sem JIT em runtime → peak performance pode ser inferior
             → restrições: reflexão, proxies, serialização precisam de config

São produtos COMPLETAMENTE diferentes com trade-offs opostos!
Módulo 3.4.4 cobre native-image em detalhe.
```

---

## 8. War Stories

### "GraalVM JIT eliminou 40% de GC pressure"

Um serviço de processamento de eventos da Shopify processava 500K events/s com G1GC. GC pause frequentes (a cada 2s, 80ms de pause). Migração experimental para GraalVM JIT (mesmo hardware, mesma carga):

- Allocation rate: 4.2 GB/s → 2.5 GB/s (40% menos alocações)
- GC frequency: 1 pause a cada 2s → 1 pause a cada 5s
- P99 latência: 180ms → 95ms

A análise com async-profiler revelou que PEA eliminava objetos intermediários criados pelo framework de serialização interno. O framework criava `Wrapper<T>` para cada event que raramente "escapava" do pipeline de processamento — exatamente o cenário ideal para PEA.

### "GraalVM JIT deixou startup 3× mais lento"

Uma equipe migrou um job de Lambda AWS (Java, máx 500ms para responder) para GraalVM JIT esperando melhora. O resultado: cold starts de 1.2 segundos → 1.8 segundos. O time reverteu imediatamente.

A razão: GraalVM JIT demora mais para compilar os métodos quentes (compilações mais complexas). Para workloads com tempo de vida curto (Lambdas, jobs batch de 30s), o investimento em compilação nunca paga o retorno em throughput.

Para esse caso, a solução correta era GraalVM native-image (startup de 50ms, zero JIT em runtime).

---

## 9. Lab Prático

```java
import org.openjdk.jmh.annotations.*;
import java.util.*;
import java.util.concurrent.TimeUnit;
import java.util.stream.*;

/**
 * Lab: C2 vs GraalVM JIT — benchmarks para comparação
 *
 * Run com C2 (OpenJDK padrão):
 *   java -jar target/benchmarks.jar GraalVsC2Lab -f 3 -wi 10 -i 15 \
 *        -rff c2.json -rf json
 *
 * Run com GraalVM JIT:
 *   $GRAALVM_HOME/bin/java -jar target/benchmarks.jar GraalVsC2Lab -f 3 -wi 10 -i 15 \
 *        -rff graal.json -rf json
 *
 * Comparar: python compare_benchmarks.py c2.json graal.json
 */
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 10, time = 2)
@Measurement(iterations = 15, time = 2)
@Fork(3)
public class GraalVsC2Lab {
    
    @Param({"1000", "10000"})
    int size;
    
    List<String> strings;
    List<Integer> integers;
    
    @Setup
    public void setup() {
        Random rng = new Random(42);
        strings = new ArrayList<>(size);
        integers = new ArrayList<>(size);
        for (int i = 0; i < size; i++) {
            strings.add("value-" + rng.nextInt(1000));
            integers.add(rng.nextInt(1000));
        }
    }
    
    // ── Caso 1: Streams com boxing (GraalVM tende a ganhar com PEA) ─────
    @Benchmark
    public long streamSum() {
        return integers.stream()
            .filter(i -> i % 2 == 0)
            .mapToLong(Integer::longValue)
            .sum();
        // Integer.longValue() cria/usa boxing
        // GraalVM PEA pode eliminar os boxes em caminhos de acumulação
    }
    
    // ── Caso 2: Stream com objetos temporários ───────────────────────────
    record Pair(String key, int count) {}
    
    @Benchmark
    public long groupAndCount() {
        return strings.stream()
            .collect(Collectors.groupingBy(s -> s, Collectors.counting()))
            .entrySet().stream()
            .mapToLong(Map.Entry::getValue)
            .max()
            .orElse(0);
        // Muitos objetos temporários: Entry, Optional, collectors internos
        // GraalVM PEA pode eliminar objetos que não escapam
    }
    
    // ── Caso 3: Código numérico simples (C2 pode ganhar) ─────────────────
    double[] data;
    
    @Setup
    public void setupData() {
        data = new double[size];
        Random rng = new Random(42);
        for (int i = 0; i < size; i++) data[i] = rng.nextDouble();
    }
    
    @Benchmark
    public double numericalComputation() {
        double sum = 0;
        for (int i = 0; i < data.length; i++) {
            sum += Math.sqrt(data[i]) * Math.log1p(data[i]);
        }
        return sum;
        // Operações escalares simples: C2 e GraalVM tendem a empatar
        // C2 pode ter vantagem por intrinsics mais maduros em x86
    }
    
    // ── Caso 4: Polimorfismo (GraalVM especulação pode ganhar) ───────────
    interface Processor { String process(String s); }
    
    static final Processor upper = String::toUpperCase;
    static final Processor lower = String::toLowerCase;
    static final Processor trim  = String::trim;
    
    // Monomorphic: 1 implementação concreta
    @Benchmark
    public String monomorphicStream() {
        return strings.stream()
            .map(upper::process)
            .collect(Collectors.joining(","));
    }
    
    // Trimorphic: 3 implementações alternando
    final Processor[] processors = {upper, lower, trim};
    
    @Benchmark
    public String polymorphicStream() {
        return IntStream.range(0, strings.size())
            .mapToObj(i -> processors[i % 3].process(strings.get(i)))
            .collect(Collectors.joining(","));
        // Megamorphic dispatch: GraalVM especulação pode ajudar
    }
}
```

**Análise esperada:**
- `streamSum` e `groupAndCount`: GraalVM JIT provavelmente 10-25% mais rápido (PEA)
- `numericalComputation`: C2 provavelmente igual ou marginalmente melhor
- `polymorphicStream`: GraalVM pode ter vantagem via especulação de tipo

---

## 10. Leitura Canônica

- **Thomas Würthinger et al.** — "One VM to Rule Them All" (2013) — paper seminal do GraalVM
- **Christian Wimmer** — "Partial Escape Analysis and Scalar Replacement for Java" (PLDI 2013) — paper do PEA
- **JEP 243** — JVMCI: Java-level JVM Compiler Interface — spec da interface
- **GraalVM Blog** (medium.com/graalvm) — posts técnicos dos desenvolvedores
- **Chris Seaton** — "Understanding How GraalVM Works" (YouTube) — análise acessível

---

## 11. Auto-Avaliação

1. O que é Partial Escape Analysis e como ela difere do Escape Analysis do C2?
2. Qual é a diferença entre GraalVM JIT e GraalVM native-image? Quando usar cada um?
3. Por que GraalVM JIT tem maior latência de warmup que C2?
4. Cite dois tipos de workload onde C2 provavelmente supera GraalVM JIT.
5. O que é JVMCI e como ele permite que GraalVM funcione como JIT numa JVM HotSpot padrão?

<details>
<summary>Gabarito</summary>

1. PEA (Partial Escape Analysis): o C2 faz EA "all-or-nothing" — se um objeto escapa em qualquer caminho de execução (mesmo em ramo raramente executado como tratamento de erro), é alocado no heap em todos os casos. A PEA do GraalVM analisa cada caminho de execução separadamente: o objeto é "virtualizado" (mantido como escalar) nos caminhos onde não escapa, sendo materializado no heap somente nos caminhos onde realmente precisa escapar. Em código onde 95% dos casos não alocam mas 5% alocam, PEA resulta em 95% menos alocações para esses objetos.

2. GraalVM JIT: substitui o compilador C2 em tempo de execução. O código ainda roda na JVM, com JIT dinâmico baseado em profiling. Startup similar ao HotSpot (~segundos), peak performance melhor em workloads adequados. GraalVM native-image: compila o código Java em um executável nativo (AOT) em build-time. Startup de ~10-100ms, sem JVM em runtime, mas sem JIT → peak performance pode ser limitada, e há restrições de uso de reflexão/proxies. Usar JIT para serviços long-running onde peak throughput importa; usar native-image para CLIs, Lambdas, microservices com startup crítico.

3. GraalVM JIT executa análises mais complexas durante compilação (PEA, especulação mais agressiva), o que demora mais por método. C2 compila métodos em menos tempo com análises mais simples. Durante o warming, GraalVM tem mais métodos em fila de compilação e leva mais tempo para completar a compilação de todos os hot methods. O trade-off: mais tempo de compilação resulta em código gerado de melhor qualidade que paga dividendos em workloads de longa duração.

4. Código numérico intensivo com loops simples de array (ex: FFT, matrix multiply, DSP): C2 tem intrinsics altamente otimizados para x86 nessas operações e a vectorização está bem calibrada. Workloads com muito poucos objetos temporários e código simples (ex: serialização binária de protocolos simples): a vantagem da PEA não se materializa quando há poucas alocações para eliminar, e C2 compila mais rápido.

5. JVMCI (JVM Compiler Interface, JEP 243): uma API Java que permite que código Java substitua o compilador C2 da JVM. A JVM expõe bytecode, dados de profiling (TypeProfiles, contagens de invocação) e hooks de instalação de código nativo através desta interface. Um compilador que implementa JVMCI recebe uma `CompilationRequest` com os dados do método, compila em Java usando seu próprio IR e otimizações, e retorna o código nativo compilado como bytes. A JVM instala esse código nativo e começa a despachar chamadas do método para ele. GraalVM implementa JVMCI em Java puro, permitindo que ele funcione como JIT em qualquer JVM que suporte JVMCI (OpenJDK 9+).

</details>
