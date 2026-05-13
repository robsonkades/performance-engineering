# Módulo 2.5.4 — False Sharing e @Contended

## 1. Motivação

Você adiciona 8 contadores independentes para rastrear métricas por CPU. Sem nenhum lock. Sem nenhum dado compartilhado. E ainda assim o throughput cai 5× conforme você adiciona threads.

O problema é invisível no código: **false sharing**. Dois campos que nunca são acessados pela mesma thread vivem na mesma linha de cache (64 bytes). Cada write em um campo invalida a linha inteira em todos os outros cores. O protocolo de coerência MESI torna seus dados "independentes" em armas de auto-destruição de performance.

---

## 2. Modelo Mental

```
Cache Line (64 bytes):
┌──────────────────────────────────────────────────────────────────┐
│ counter_A (8B) │ counter_B (8B) │ padding... (48B)              │
└──────────────────────────────────────────────────────────────────┘
     ↑                  ↑
  Thread 0           Thread 1
  Core 0             Core 1

Thread 0 escreve counter_A:
→ Marca cache line como MODIFIED no Core 0
→ Core 1 deve invalidar sua cópia (protocolo MESI: M→I)
→ Thread 1 lê counter_B: CACHE MISS (busca da RAM ou L3)
→ Thread 1 escreve counter_B: outro round-trip de coerência
→ ... ping-pong infinito entre cores!

Com padding (64 bytes por field):
┌─────────────────────────────────────────┐
│ counter_A (8B) │ padding (56B)          │ ← linha exclusiva de Core 0
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│ counter_B (8B) │ padding (56B)          │ ← linha exclusiva de Core 1
└─────────────────────────────────────────┘
Zero invalidações cruzadas!
```

---

## 3. Mecânica Interna

### 3.1 Protocolo MESI e Coerência de Cache

Cada cache line tem um estado:
- **M**odified: somente este core tem a cópia, está "suja"
- **E**xclusive: somente este core tem a cópia, está limpa
- **S**hared: múltiplos cores têm cópia, nenhum modificou
- **I**nvalid: a cópia neste core está desatualizada

**Custo de false sharing em ciclos:**

| Operação | Ciclos |
|----------|--------|
| L1 cache hit | 4 |
| L2 cache hit | 12 |
| L3 cache hit | 40 |
| RAM (cache miss) | 200+ |
| Cache line invalidation + fetch from remote L2 | 60–300 |

False sharing transforma acessos L1 (4 ciclos) em round-trips inter-core (60–300 ciclos) — 15–75× overhead.

### 3.2 Tamanho da Cache Line

A maioria dos processadores x86/ARM modernos usa linhas de 64 bytes. Alguns processadores ARM (Apple M-series) usam 128 bytes. Sempre que possível, use 128 bytes de padding para ser seguro entre arquiteturas.

```java
// Verificar em runtime:
// Não existe API padrão, mas:
// -XX:+PrintFlagsFinal | grep CacheLineSize
// Geralmente: 64 bytes em x86, 64 ou 128 em ARM
```

### 3.3 @Contended (sun.misc.Contended / jdk.internal.vm.annotation.Contended)

A JVM tem suporte nativo para padding de cache line via `@Contended`:

```java
import jdk.internal.vm.annotation.Contended;

class PaddedCounter {
    @Contended
    volatile long value;
    // JVM adiciona automaticamente 128 bytes de padding
    // antes e/ou depois do campo anotado
}
```

**Ativar em código de aplicação:**

```bash
# Necessário para usar @Contended fora de módulos internos da JDK:
--add-opens java.base/jdk.internal.vm.annotation=ALL-UNNAMED

# E a JVM respeita @Contended apenas com:
-XX:-RestrictContended    # (default já habilitado desde JDK 8 para módulos não-core)
```

A JVM usa `@Contended` internamente em classes críticas: `Thread.threadLocalRandomSeed`, `ForkJoinPool.WorkQueue.base`, `AtomicLong` internals.

### 3.4 Onde False Sharing Acontece na JVM

**Header de objeto:** object header ocupa 12-16 bytes. O primeiro campo do objeto começa na mesma linha que o header. Se dois objetos estão alocados adjacentemente (provável em heap jovem), seus campos podem compartilhar linhas.

**Arrays de primitivos:** `long[]` com 8 bytes por elemento → 8 elementos por cache line. Threads acessando índices consecutivos → false sharing.

```java
long[] counters = new long[N_THREADS];
// Thread i escreve counters[i]
// counters[0] e counters[7] estão na MESMA cache line!
// = false sharing entre threads 0-7
```

**Campos de objeto próximos:** campos declarados sequencialmente em uma classe frequentemente ficam na mesma linha de cache.

---

## 4. Observar

### Perf stat (Linux)

```bash
# Eventos de cache miss relacionados a false sharing:
perf stat -e cache-misses,cache-references,L1-dcache-load-misses,\
            LLC-load-misses,node-load-misses \
    java FalseSharingDemo

# Sinal de false sharing: cache-misses muito alto mesmo com dataset pequeno
# LLC-load-misses em proporção anormal ao trabalho
```

### async-profiler: perf eventos de hardware

```bash
# Usar PMU events para detectar invalidações de cache:
./profiler.sh -e L1-dcache-load-misses -d 30 -f false-sharing.html <pid>

# Comparar com versão paddada — drastic reduction em L1-dcache-load-misses
```

### JMH com perfnorm

```java
@BenchmarkMode(Mode.Throughput)
@Warmup(iterations = 5)
@Measurement(iterations = 10)
@State(Scope.Benchmark)
public class FalseSharingBenchmark {
    
    @Benchmark
    public void withFalseSharing(FalseSharingState state) { ... }
    
    @Benchmark
    public void withPadding(PaddedState state) { ... }
}
// Run com: java -jar benchmarks.jar -prof perfnorm
// Observar: CPI (cycles per instruction), L1-dcache-load-misses:norm
```

---

## 5. Medir

### Identificar false sharing com JFR + async-profiler

```bash
# 1. Perfil de CPU com modo wall
./profiler.sh -e cpu -d 30 --wall -f cpu.html <pid>

# 2. Perfil de L1-miss
./profiler.sh -e L1-dcache-load-misses -d 30 -f l1miss.html <pid>

# Hot frames que aparecem em L1-miss mas NÃO em CPU = suspeita de false sharing
```

### Microbenchmark de diagnóstico

```java
// Se throughput cai super-linearmente com número de threads → false sharing
// Esperado: throughput linear até nCPU
// Com false sharing: throughput pode CAIR com mais threads
```

---

## 6. Tuning

### Estratégia 1: @Contended (JDK interno ou próprio)

```java
// Para classes internas (módulo java.base):
@jdk.internal.vm.annotation.Contended
class HighContention {
    volatile long value;
}

// Para código de aplicação — padding manual mais portável:
class PaddedLong {
    // 7 longs de padding antes (56 bytes)
    long p1, p2, p3, p4, p5, p6, p7;
    volatile long value;
    // 7 longs de padding depois (56 bytes)
    long p8, p9, p10, p11, p12, p13, p14;
}
```

**Atenção:** JVM pode eliminar campos não usados em otimizações. Use `@Contended` sempre que possível; padding manual pode não funcionar com JIT agressivo.

### Estratégia 2: Striped64 / LongAdder

`LongAdder` já usa `@Contended` internamente via `Striped64`:

```java
// Internamente, LongAdder tem um array de Cell onde cada Cell é:
@Contended static final class Cell {
    volatile long value;
}
// Cada Cell ocupa sua própria cache line — zero false sharing por design
```

### Estratégia 3: Thread-local accumulation

```java
// Para contadores de alta frequência: accumulate localmente, flush periodicamente
class ThreadLocalCounter {
    private long localCount = 0;
    private final AtomicLong global;
    private static final int FLUSH_THRESHOLD = 1000;
    
    void increment() {
        if (++localCount >= FLUSH_THRESHOLD) {
            global.addAndGet(localCount);
            localCount = 0;
        }
    }
}
```

### Estratégia 4: Padding em arrays

```java
// Array com stride para separar elementos em cache lines diferentes
class StridedCounters {
    // 8 longs por entrada = 64 bytes = 1 cache line
    private final long[] data = new long[N_THREADS * 8];
    
    void increment(int threadId) {
        data[threadId * 8]++;  // cada thread usa índice separado por 8
    }
    
    long total() {
        long sum = 0;
        for (int i = 0; i < N_THREADS; i++) sum += data[i * 8];
        return sum;
    }
}
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Arrays de contadores sem padding

```java
// ERRADO: todos os contadores na mesma(s) cache line(s)
static final long[] threadCounters = new long[N_THREADS];

// CORRETO: stride de 8 para separar cache lines
static final long[] threadCounters = new long[N_THREADS * 8];
// usar threadCounters[threadId * 8]
```

### Anti-pattern 2: Padding manual removido pelo JIT

```java
// ARRISCADO: JIT pode ver que p1..p7 "não são usados" e otimizá-los
long p1, p2, p3, p4, p5, p6, p7;  // pode ser eliminado!
volatile long value;

// SEGURO: usar @Contended que é reconhecido pela JVM e não otimizado
```

### Anti-pattern 3: Não medir antes de paddear

```java
// Padding adiciona 128+ bytes por campo/objeto
// Se o objeto já é acessado por uma thread só → desperdício de memória
// SEMPRE medir false sharing antes de aplicar padding
```

### Anti-pattern 4: Compartilhar objetos mutáveis próximos no heap

```java
// Objetos alocados sequencialmente ficam próximos no heap jovem
// Se duas threads escrevem nesses objetos simultâneamente: false sharing
Metrics m1 = new Metrics();  // thread 0 escreve aqui
Metrics m2 = new Metrics();  // thread 1 escreve aqui
// m1 e m2 provavelmente na mesma ou adjacent cache lines!

// Fix: padding no objeto ou alocar com "espaçadores" entre eles
```

---

## 8. War Stories

### "Nosso LRU cache estava mais lento com mais threads"

Um time adicionou um cache LRU para requests frequentes. Com 1 thread: 10M ops/s. Com 8 threads: 6M ops/s (pior que linear!). O cache tinha um campo `accessCount` atualizado a cada acesso — sem padding. Com 8 threads atualizando `accessCount` em frequência alta, o false sharing destruía a coerência de cache.

Fix: remover `accessCount` do hot path (atualizar lazily em batch) e adicionar `@Contended`. Resultado: 78M ops/s com 8 threads.

### "Adicionar um campo novo causou regressão de 30%"

Um desenvolvedor adicionou um novo campo `boolean debugMode` a uma classe de configuração altamente acessada. O campo booleano (1 byte) ficou alocado imediatamente após o campo `volatile long requestCount` — na mesma cache line. Threads de request atualizavam `requestCount`; threads de monitoramento liam `debugMode`. False sharing criou invalidações constantes entre os dois grupos de threads.

Fix: separar os campos com padding, ou mover `debugMode` para uma classe separada.

---

## 9. Lab Prático

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import jdk.internal.vm.annotation.Contended;

/**
 * Lab: False Sharing - medir e eliminar
 *
 * Compile: javac --add-opens java.base/jdk.internal.vm.annotation=ALL-UNNAMED \
 *                FalseSharingLab.java
 * Run:     java  --add-opens java.base/jdk.internal.vm.annotation=ALL-UNNAMED \
 *                FalseSharingLab
 */
public class FalseSharingLab {
    
    static final int N_THREADS = Runtime.getRuntime().availableProcessors();
    static final int ITERATIONS = 100_000_000;
    
    // ── Versão 1: False Sharing (campos adjacentes) ───────────────────────
    static class FalseShared {
        volatile long counter0 = 0;
        volatile long counter1 = 0;
        volatile long counter2 = 0;
        volatile long counter3 = 0;
        volatile long counter4 = 0;
        volatile long counter5 = 0;
        volatile long counter6 = 0;
        volatile long counter7 = 0;
    }
    
    // ── Versão 2: Padded com @Contended ──────────────────────────────────
    static class PaddedFields {
        @Contended volatile long counter0 = 0;
        @Contended volatile long counter1 = 0;
        @Contended volatile long counter2 = 0;
        @Contended volatile long counter3 = 0;
        @Contended volatile long counter4 = 0;
        @Contended volatile long counter5 = 0;
        @Contended volatile long counter6 = 0;
        @Contended volatile long counter7 = 0;
    }
    
    // ── Versão 3: Array com stride ────────────────────────────────────────
    static final long[] STRIDED = new long[8 * 8];  // 8 threads × stride 8
    
    // ── Benchmark ─────────────────────────────────────────────────────────
    static long runBenchmark(String name, Runnable[] tasks) throws Exception {
        Thread[] threads = new Thread[tasks.length];
        for (int i = 0; i < tasks.length; i++) {
            threads[i] = new Thread(tasks[i]);
        }
        
        long t0 = System.nanoTime();
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();
        long elapsed = System.nanoTime() - t0;
        
        System.out.printf("%-20s: %8.1f ms  (%,.0f ops/sec/thread)%n",
            name, elapsed / 1e6,
            (double) ITERATIONS * tasks.length / (elapsed / 1e9) / tasks.length);
        return elapsed;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== False Sharing Lab ===");
        System.out.printf("Threads: %d, Iterations/thread: %,d%n%n", 
            N_THREADS, ITERATIONS);
        
        int n = Math.min(N_THREADS, 8);
        
        // Warmup
        FalseShared fs = new FalseShared();
        for (int i = 0; i < 1_000_000; i++) fs.counter0++;
        
        // ── Teste 1: False Sharing ──
        FalseShared shared = new FalseShared();
        Runnable[] falseTasks = new Runnable[n];
        long[] fields = {0};  // indirection para lambda
        for (int i = 0; i < n; i++) {
            final int idx = i;
            falseTasks[i] = () -> {
                for (int j = 0; j < ITERATIONS; j++) {
                    switch (idx) {
                        case 0 -> shared.counter0++;
                        case 1 -> shared.counter1++;
                        case 2 -> shared.counter2++;
                        case 3 -> shared.counter3++;
                        case 4 -> shared.counter4++;
                        case 5 -> shared.counter5++;
                        case 6 -> shared.counter6++;
                        case 7 -> shared.counter7++;
                    }
                }
            };
        }
        long falseTime = runBenchmark("False Sharing", falseTasks);
        
        // ── Teste 2: Padded com @Contended ──
        PaddedFields padded = new PaddedFields();
        Runnable[] paddedTasks = new Runnable[n];
        for (int i = 0; i < n; i++) {
            final int idx = i;
            paddedTasks[i] = () -> {
                for (int j = 0; j < ITERATIONS; j++) {
                    switch (idx) {
                        case 0 -> padded.counter0++;
                        case 1 -> padded.counter1++;
                        case 2 -> padded.counter2++;
                        case 3 -> padded.counter3++;
                        case 4 -> padded.counter4++;
                        case 5 -> padded.counter5++;
                        case 6 -> padded.counter6++;
                        case 7 -> padded.counter7++;
                    }
                }
            };
        }
        long paddedTime = runBenchmark("@Contended", paddedTasks);
        
        // ── Teste 3: Strided Array ──
        Runnable[] stridedTasks = new Runnable[n];
        for (int i = 0; i < n; i++) {
            final int idx = i;
            stridedTasks[i] = () -> {
                for (int j = 0; j < ITERATIONS; j++) {
                    STRIDED[idx * 8]++;  // stride de 8 = 64 bytes por entrada
                }
            };
        }
        long stridedTime = runBenchmark("Strided Array", stridedTasks);
        
        // ── Teste 4: LongAdder (baseline perfeito) ──
        LongAdder[] adders = new LongAdder[n];
        for (int i = 0; i < n; i++) adders[i] = new LongAdder();
        Runnable[] adderTasks = new Runnable[n];
        for (int i = 0; i < n; i++) {
            final int idx = i;
            adderTasks[i] = () -> {
                for (int j = 0; j < ITERATIONS; j++) {
                    adders[idx].increment();
                }
            };
        }
        long adderTime = runBenchmark("LongAdder", adderTasks);
        
        System.out.println();
        System.out.printf("Speedup @Contended vs False Sharing: %.2f×%n",
            (double) falseTime / paddedTime);
        System.out.printf("Speedup Strided vs False Sharing:    %.2f×%n",
            (double) falseTime / stridedTime);
        System.out.printf("Speedup LongAdder vs False Sharing:  %.2f×%n",
            (double) falseTime / adderTime);
        
        System.out.println("\n✓ Lab concluído.");
        System.out.println("\nPróximos passos:");
        System.out.println("  - Executar com async-profiler -e L1-dcache-load-misses");
        System.out.println("  - Comparar com 1 thread (sem contention) para ver overhead real");
        System.out.println("  - Aumentar N_THREADS além de nCPU para ver saturação");
    }
}
```

---

## 10. Leitura Canônica

- **Martin Thompson** — "False Sharing" blog posts (mechanical-sympathy.blogspot.com) — exemplos detalhados com medições
- **Nitsan Wakart** — "JOL (Java Object Layout)" — ferramenta para inspecionar layout de campos em memória
- **OpenJDK: Striped64.java** — implementação de referência com `@Contended` interno
- **Intel Architecture Manual Vol 3** — seção sobre MESI e cache coherency protocols
- **"The Art of Multiprocessor Programming"** (Herlihy & Shavit) — Cap. 3: concurrent objects e contention

---

## 11. Auto-Avaliação

1. Explique o protocolo MESI em termos de o que acontece quando Thread A escreve num campo que Thread B também tem em cache.
2. Por que um array `long[]` sem stride sofre false sharing mesmo que threads acessem índices diferentes?
3. Qual é a diferença entre `@Contended` e padding manual com campos extras?
4. Por que `LongAdder` é mais eficiente que `AtomicLong` sob alta contention?
5. Em que cenários o padding **não** ajuda (ou pode prejudicar)?

<details>
<summary>Gabarito</summary>

1. Quando Thread A escreve, sua cache line vai para estado M (Modified). O controlador de coerência envia um RFO (Request For Ownership) que invalida a cópia de Thread B (M→I). Na próxima leitura de Thread B, há cache miss e a linha é buscada de L3 ou RAM — 40–200+ ciclos de overhead.

2. Uma cache line tem 64 bytes = 8 `long`s. Se Thread 0 acessa `array[0]` e Thread 1 acessa `array[1]`, ambos estão na mesma cache line. Qualquer write de um invalida a linha do outro — false sharing clássico.

3. `@Contended` é reconhecido pela JVM como diretiva de padding e nunca é eliminado por JIT. Padding manual (campos extras não usados) pode ser removido por otimizações do JIT ou JVM durante object layout. `@Contended` também adiciona padding antes E depois do campo.

4. `AtomicLong` usa CAS num único campo — sob alta contention, todas as threads disputam o mesmo campo (false sharing + CAS failures). `LongAdder` distribui o trabalho em múltiplas `Cell`s com `@Contended`, cada thread incrementa sua própria cell. O total é computado somando todas as cells apenas no `sum()`.

5. Padding prejudica quando: (a) o objeto é acessado por uma thread só (memória desperdiçada sem ganho), (b) o acesso é read-only compartilhado (S-state em MESI não causa invalidações), (c) o padding espalha o objeto por múltiplas linhas de cache, reduzindo localidade de dados relacionados.

</details>
