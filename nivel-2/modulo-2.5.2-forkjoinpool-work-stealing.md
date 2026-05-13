# Módulo 2.5.2 — ForkJoinPool e Work-Stealing

## 1. Motivação

Você tem 16 cores ociosos enquanto sua pipeline de processamento de dados espera I/O ou subtarefas desiguais. O `ThreadPoolExecutor` tradicional tem uma única fila global — toda thread concorre pelo mesmo lock. Com 16 threads, esse bottleneck destrói o throughput antes mesmo de você perceber.

O `ForkJoinPool` resolve isso com **work-stealing**: cada thread tem sua própria `Deque` e só rouba de vizinhas quando sua fila esvazia. O resultado são 16 threads genuinamente paralelas, cada uma ocupada quase 100% do tempo.

Mas ForkJoinPool tem semântica e armadilhas que diferem radicalmente de um pool comum. Entender seus internos é a diferença entre 10× speedup e deadlock silencioso.

---

## 2. Modelo Mental

```
Thread 0          Thread 1          Thread 2          Thread 3
┌────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐
│ WorkQueue  │   │ WorkQueue  │   │ WorkQueue  │   │ WorkQueue  │
│ [T][T][T]◄─┼───┼─steal──    │   │ [T][T]     │   │ (vazia)    │
│  top  base │   │            │   │            │   │    └──steal─┼──►Thread 2
└────────────┘   └────────────┘   └────────────┘   └────────────┘
     ▲                                                   
     │ fork → push no topo (LIFO local)
     │ join → pop do topo (LIFO local) 
     │ steal → pop da base (FIFO remoto)
```

**Insight central:** o dono da fila trabalha no **topo** (LIFO), enquanto ladrões roubam da **base** (FIFO). Isso significa:
- Tarefas recém-criadas (mais "quentes" em cache) ficam no topo para o dono
- Ladrões pegam tarefas mais antigas (maior granularidade) — menos roubo, mais trabalho por roubo
- **Zero contention** na fila na maioria do tempo (só o dono acessa o topo)

---

## 3. Mecânica Interna

### 3.1 Estrutura de Dados: WorkQueue como Deque Lock-Free

```
class WorkQueue {
    ForkJoinTask<?>[] array;  // ring buffer
    int top;    // índice do topo (owner usa)
    int base;   // índice da base (volatile — ladrões usam)
    
    // push (só owner): escreve array[top], incrementa top
    // pop  (só owner): decrementa top, CAS para evitar race com ladrão
    // poll (ladrões):  CAS em base para mover base → topo
}
```

O CAS em `base` serializa ladrões entre si, mas **nunca bloqueia o owner**. É o segredo do desempenho.

### 3.2 Parallelism vs Threads

```java
// Parallelism = número de threads de trabalho
// Default: Runtime.getRuntime().availableProcessors()
ForkJoinPool pool = new ForkJoinPool(
    parallelism,          // worker threads
    ForkJoinPool.defaultForkJoinWorkerThreadFactory,
    null,                 // UncaughtExceptionHandler
    asyncMode            // true = FIFO para event-driven (stream sem join)
);
```

| Parâmetro | CPU-bound | I/O-bound |
|-----------|-----------|-----------|
| `parallelism` | `nCPU` | `nCPU × (1 + wait/service)` |
| `asyncMode` | `false` (LIFO) | `true` (FIFO) |

### 3.3 ForkJoinTask: fork() e join() internos

```
task.fork()
  └─► se está dentro de ForkJoinWorker: push na WorkQueue local
  └─► caso contrário: submete ao pool (externalPush)

task.join()
  └─► se resultado já pronto: retorna
  └─► se ainda na WorkQueue local: executa diretamente (sem enfileirar)
  └─► senão: helpStealer() — ajuda a executar outras tarefas enquanto espera
              (evita deadlock de pool exhaustion!)
```

`helpStealer` é o mecanismo que previne deadlock: em vez de bloquear esperando `join()`, a thread procura e executa outras tarefas. Isso é radicalmente diferente de `Future.get()` em `ThreadPoolExecutor`.

### 3.4 CompletableFuture e ForkJoinPool

```java
// Por padrão, CompletableFuture usa o ForkJoinPool.commonPool()
CompletableFuture.supplyAsync(() -> heavyWork());

// Mas o commonPool tem parallelism = nCPU - 1
// E é compartilhado entre TODA a JVM!

// Para isolar: sempre passe seu próprio pool
CompletableFuture.supplyAsync(() -> heavyWork(), myPool);
```

**Armadilha crítica:** `thenApply` é executado na thread que completou o stage anterior — pode ser qualquer thread do pool, ou a thread que chamou `complete()`. Isso quebra suposições de thread-locality.

### 3.5 Stealing Rate e Eficiência

```
Eficiência ideal = 1 - (steal_count / total_tasks)

steal_count alto → tarefas muito pequenas (overhead de steal > trabalho)
steal_count baixo → tarefas grandes, desequilíbrio de carga

Granularidade ideal: task leva ≥ 1000 instruções de trabalho
```

### 3.6 Compensation Threads (Managed Blocking)

ForkJoinPool permite **compensação**: se uma thread bloca (ex: I/O), o pool pode criar uma thread extra temporária para manter o `parallelism`. Mas isso tem limite (`maximumPoolSize`, default 256).

```java
// Para I/O dentro de ForkJoinPool, use ManagedBlocker:
ForkJoinPool.managedBlock(new ForkJoinPool.ManagedBlocker() {
    public boolean block() throws InterruptedException {
        result = blockingCall();  // aqui pode bloquear
        return true;
    }
    public boolean isReleasable() {
        return result != null;  // já completou?
    }
});
```

---

## 4. Observar

### Flags de diagnóstico

```bash
# Estado do ForkJoinPool (via toString())
pool.toString()
# java.util.concurrent.ForkJoinPool@...
# [Running, parallelism = 8, size = 8, active = 3, 
#  running = 2, steals = 1547, tasks = 0, submissions = 0]

# JFR events relevantes:
# jdk.ThreadPark — threads bloqueadas esperando work
# jdk.JavaMonitorWait — contention em pool interno
```

### JMX beans

```java
// ForkJoinPool expõe via ThreadPoolMXBean
ForkJoinPool pool = ForkJoinPool.commonPool();
System.out.println("Steal count: " + pool.getStealCount());
System.out.println("Active threads: " + pool.getActiveThreadCount());
System.out.println("Queue size: " + pool.getQueuedTaskCount());
System.out.println("Pool size: " + pool.getPoolSize());
```

---

## 5. Medir

### JMH: granularidade de tarefa vs throughput

```bash
# Clonar lab e compilar
javac -cp jmh.jar WorkStealingBenchmark.java
java -jar benchmarks.jar -f 3 -wi 5 -i 10
```

### Visualizar work-stealing com async-profiler

```bash
# Wall-clock mode para ver idle time de workers
./profiler.sh -e wall -t -d 30 -f stealing.html <pid>

# Procurar frames: WorkQueue.poll (steal), WorkQueue.push (fork)
```

---

## 6. Tuning

### Receita para CPU-bound

```java
// Pool dedicado com parallelism = nCPU
int parallelism = Runtime.getRuntime().availableProcessors();
ForkJoinPool pool = new ForkJoinPool(parallelism);

// Threshold de divisão: pare de fork quando trabalho < threshold
static final int THRESHOLD = 10_000;

class SumTask extends RecursiveTask<Long> {
    final long[] array;
    final int from, to;
    
    protected Long compute() {
        if (to - from <= THRESHOLD) {
            return sumSequential(array, from, to);  // leaf task
        }
        int mid = (from + to) / 2;
        SumTask left = new SumTask(array, from, mid);
        SumTask right = new SumTask(array, mid, to);
        left.fork();                    // assíncrono
        long rightResult = right.compute();  // síncrono (mais eficiente)
        return left.join() + rightResult;
    }
}
```

**Padrão**: `left.fork(); right.compute(); left.join()` — **não** faça `fork()` em ambos antes de `compute()`. Isso desperdiça a thread atual que fica ociosa esperando pelos dois joins.

### Calibrar THRESHOLD

```
THRESHOLD muito pequeno: overhead de fork/join > trabalho útil
THRESHOLD muito grande: menos paralelismo, threads ficam ociosas

Regra empírica: medir com array sizes variados
Geralmente: 10K–100K elementos por leaf task
```

### Receita para I/O-bound (CompletableFuture)

```java
// Pool maior — threads vão bloquear em I/O
int ioParallelism = Runtime.getRuntime().availableProcessors() * 4;
ExecutorService ioPool = Executors.newFixedThreadPool(ioParallelism);

// Pipeline async sem bloquear ForkJoinPool.commonPool()
CompletableFuture<Result> pipeline = 
    CompletableFuture.supplyAsync(this::fetchFromDB, ioPool)
        .thenApplyAsync(this::transform, computePool)  // CPU-bound: FJP
        .thenApplyAsync(this::writeToCache, ioPool);   // I/O: separate pool
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Blocking no ForkJoinPool sem ManagedBlocker

```java
// ERRADO: bloqueia uma thread de trabalho indefinidamente
pool.submit(() -> {
    String response = httpClient.get(url).join();  // bloqueia!
    return process(response);
});

// Sintoma: todas as threads bloqueiam, pool starvation, deadlock
// Fix: usar ManagedBlocker ou pool separado para I/O
```

### Anti-pattern 2: Usar commonPool para trabalho longo

```java
// ERRADO: polui o pool compartilhado da JVM
CompletableFuture.supplyAsync(() -> {
    Thread.sleep(30_000);  // trabalho longo!
    return result;
});
// Afeta TODOS que usam commonPool: Streams paralelas, outras CFs

// Fix: pool dedicado isolado
```

### Anti-pattern 3: Fork sem join (fire-and-forget em RecursiveTask)

```java
// ERRADO: tarefa never join'd pode vazar silenciosamente
class LeakyTask extends RecursiveTask<Void> {
    protected Void compute() {
        new OtherTask().fork();  // fork sem join — pode não executar nunca!
        return null;
    }
}
// Fix: sempre dar join() ou usar RecursiveAction se resultado não importa
```

### Anti-pattern 4: Granularidade muito fina

```java
// ERRADO: fork para cada elemento de array pequeno
for (int i = 0; i < array.length; i++) {
    new ProcessElement(array[i]).fork();  // milhões de tasks!
}
// Overhead de task creation > trabalho útil
// Fix: threshold-based splitting (ver seção 6)
```

### Anti-pattern 5: Compartilhar estado mutável entre tarefas

```java
// ERRADO: race condition clássica
class AccumulatorTask extends RecursiveAction {
    static long total = 0;  // compartilhado!
    
    protected void compute() {
        total += processChunk();  // race!
    }
}
// Fix: RecursiveTask retorna valor, combina no pai
```

---

## 8. War Stories

### "Nossas Streams paralelas travaram em produção"

Uma equipe de analytics usava `parallelStream()` extensivamente em código de processamento. Em produção, o sistema parou de responder. Diagnóstico:

```
Thread dump: 8 threads em WAITING
  at ForkJoinPool.commonPool-worker-1: waiting on DatabaseConnection.query()
  at ForkJoinPool.commonPool-worker-2: waiting on DatabaseConnection.query()
  ...todas as 8 threads em I/O blocking...
```

O `parallelStream()` usava `ForkJoinPool.commonPool()` — e todas as 8 threads estavam bloqueadas em queries ao banco. Como o commonPool não cria threads de compensação por padrão para código não-`ManagedBlocker`, o sistema entrou em starvation completo.

Fix: `parallelStream()` foi executado dentro de um pool dedicado via `pool.submit(() -> list.parallelStream()...)`, separando o pool de I/O do de CPU.

### "Fork/join era mais lento que sequencial"

Uma equipe paralelizou ordenação de listas com ForkJoinPool. Para listas de 100 elementos: 3× mais lento. O problema: threshold de 1 elemento — o código fazia `fork()` para listas de 2 elementos, criando overhead monumental de task objects e CAS operations para quase zero trabalho.

Ajustar threshold para 1.000 elementos resultou em 4× speedup para listas de 1 milhão.

---

## 9. Lab Prático

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.Arrays;
import java.util.Random;

/**
 * Lab: ForkJoinPool work-stealing e granularidade
 *
 * Compile: javac WorkStealingLab.java
 * Run:     java WorkStealingLab
 */
public class WorkStealingLab {
    
    static final int ARRAY_SIZE = 50_000_000;
    static final long[] DATA = new long[ARRAY_SIZE];
    
    static {
        Random rng = new Random(42);
        for (int i = 0; i < ARRAY_SIZE; i++) DATA[i] = rng.nextLong();
    }
    
    // ── Tarefa recursiva com threshold configurável ──────────────────────
    static class SumTask extends RecursiveTask<Long> {
        final int from, to, threshold;
        
        SumTask(int from, int to, int threshold) {
            this.from = from;
            this.to = to;
            this.threshold = threshold;
        }
        
        @Override
        protected Long compute() {
            if (to - from <= threshold) {
                return sumSequential(from, to);
            }
            int mid = (from + to) / 2;
            SumTask left = new SumTask(from, mid, threshold);
            SumTask right = new SumTask(mid, to, threshold);
            left.fork();
            long rightResult = right.compute();  // executa na thread atual
            return left.join() + rightResult;
        }
        
        private long sumSequential(int from, int to) {
            long sum = 0;
            for (int i = from; i < to; i++) sum += DATA[i];
            return sum;
        }
    }
    
    // ── Benchmark com diferentes thresholds ─────────────────────────────
    static void benchmarkThresholds() throws Exception {
        int[] thresholds = {100, 1_000, 10_000, 100_000, 1_000_000};
        int nCPU = Runtime.getRuntime().availableProcessors();
        ForkJoinPool pool = new ForkJoinPool(nCPU);
        
        System.out.println("nCPU = " + nCPU);
        System.out.println("Array size = " + ARRAY_SIZE);
        System.out.println();
        System.out.printf("%-15s %10s %10s %12s%n", 
            "Threshold", "Time(ms)", "Speedup", "Steals");
        System.out.println("-".repeat(50));
        
        // Baseline sequencial
        long t0 = System.nanoTime();
        long seqResult = 0;
        for (long v : DATA) seqResult += v;
        long seqTime = System.nanoTime() - t0;
        System.out.printf("%-15s %10.1f %10s%n", 
            "Sequential", seqTime / 1e6, "1.0×");
        
        for (int threshold : thresholds) {
            // Warmup
            for (int w = 0; w < 3; w++) {
                pool.invoke(new SumTask(0, ARRAY_SIZE, threshold));
            }
            
            long stealsBefore = pool.getStealCount();
            t0 = System.nanoTime();
            long result = pool.invoke(new SumTask(0, ARRAY_SIZE, threshold));
            long elapsed = System.nanoTime() - t0;
            long steals = pool.getStealCount() - stealsBefore;
            
            assert result == seqResult : "Resultado incorreto!";
            
            double speedup = (double) seqTime / elapsed;
            System.out.printf("%-15d %10.1f %10.2f× %12d%n",
                threshold, elapsed / 1e6, speedup, steals);
        }
        
        pool.shutdown();
    }
    
    // ── Demonstrar work-stealing com tarefas desiguais ───────────────────
    static void demonstrateWorkStealing() throws Exception {
        ForkJoinPool pool = new ForkJoinPool(4);
        AtomicLong totalWork = new AtomicLong();
        
        // Tarefas com cargas muito diferentes (simula desequilíbrio real)
        int[] workloads = {1_000_000, 100, 50, 10_000_000, 200, 5_000_000};
        
        System.out.println("\n--- Work-Stealing com cargas desiguais ---");
        System.out.println("Workloads: " + Arrays.toString(workloads));
        
        CountDownLatch latch = new CountDownLatch(workloads.length);
        long t0 = System.nanoTime();
        
        for (int workload : workloads) {
            final int w = workload;
            pool.submit(() -> {
                long sum = 0;
                for (int i = 0; i < w; i++) sum += i;  // trabalho proporcional
                totalWork.addAndGet(sum);
                latch.countDown();
            });
        }
        
        latch.await();
        long elapsed = System.nanoTime() - t0;
        System.out.printf("Completado em %.1f ms%n", elapsed / 1e6);
        System.out.println("Pool: " + pool);
        
        pool.shutdown();
    }
    
    // ── CompletableFuture pipeline com pool dedicado ─────────────────────
    static void completableFuturePipeline() throws Exception {
        ForkJoinPool cpuPool = new ForkJoinPool(
            Runtime.getRuntime().availableProcessors()
        );
        
        System.out.println("\n--- CompletableFuture com pool dedicado ---");
        
        long t0 = System.nanoTime();
        
        // Pipeline: fetch → transform → aggregate (paralelo)
        var futures = new CompletableFuture[10];
        for (int i = 0; i < 10; i++) {
            final int taskId = i;
            futures[i] = CompletableFuture
                .supplyAsync(() -> simulateFetch(taskId), cpuPool)
                .thenApplyAsync(data -> transform(data), cpuPool);
        }
        
        // Aguarda todos e agrega
        CompletableFuture.allOf(futures).join();
        
        long elapsed = System.nanoTime() - t0;
        System.out.printf("10 pipelines paralelas em %.1f ms%n", elapsed / 1e6);
        System.out.printf("Pool steals: %d%n", cpuPool.getStealCount());
        
        cpuPool.shutdown();
    }
    
    static int[] simulateFetch(int id) {
        int[] data = new int[10_000];
        for (int i = 0; i < data.length; i++) data[i] = id * 10_000 + i;
        return data;
    }
    
    static long transform(int[] data) {
        long sum = 0;
        for (int v : data) sum += v * v;  // quadrado de cada elemento
        return sum;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== ForkJoinPool Work-Stealing Lab ===\n");
        
        benchmarkThresholds();
        demonstrateWorkStealing();
        completableFuturePipeline();
        
        System.out.println("\n✓ Lab concluído.");
    }
}
```

**Experimentos:**
1. Observe como o stealing count diminui conforme o threshold aumenta
2. Encontre o threshold ótimo para seu hardware
3. Compare speedup real vs teórico (Lei de Amdahl)
4. Modifique `demonstrateWorkStealing` para adicionar Thread.sleep() e observe starvation

---

## 10. Leitura Canônica

- **Doug Lea** — "A Java Fork/Join Framework" (2000) — paper original, ainda relevante
- **OpenJDK ForkJoinPool.java** — código-fonte com comentários de Lea, especialmente os comentários sobre o algoritmo de roubo
- **Java 21 Docs** — `ForkJoinPool`, `RecursiveTask`, `ManagedBlocker`
- **Shipilëv** — "Arrays.parallelSort: What and How" — análise de granularidade em prática real

---

## 11. Auto-Avaliação

1. Por que ladrões roubam da **base** da deque em vez do topo?
2. O que acontece quando uma thread chama `join()` numa tarefa ainda na fila?
3. Qual é o risco de usar `ForkJoinPool.commonPool()` para operações I/O?
4. Por que `left.fork(); right.compute(); left.join()` é mais eficiente que `left.fork(); right.fork(); left.join(); right.join()`?
5. O que é `ManagedBlocker` e quando você deve usá-lo?

<details>
<summary>Gabarito</summary>

1. Ladrões roubam da base (tarefas mais antigas) para minimizar contention com o owner (que trabalha no topo). Tarefas da base tendem a ser maiores, reduzindo a frequência de roubo e o overhead de CAS.

2. O mecanismo `helpStealer` entra em ação: a thread procura outras tarefas para executar enquanto espera, em vez de bloquear. Isso previne deadlock por pool exhaustion.

3. Se as threads I/O bloqueiam sem `ManagedBlocker`, o commonPool fica sem workers disponíveis para outras tarefas (parallelStream, outras CFs), causando starvation em toda a JVM.

4. No padrão `fork/compute/join`, a thread atual executa `right.compute()` localmente (sem overhead de fork/join) enquanto `left` pode ser executada por outro worker. Fazer dois forks desperdiça a thread atual que fica bloqueada esperando ambos.

5. `ManagedBlocker` é uma interface que permite ao ForkJoinPool criar threads de compensação quando uma thread vai bloquear. Use quando código dentro do pool precisa fazer operações bloqueantes (I/O, locks externos) para evitar starvation.

</details>
