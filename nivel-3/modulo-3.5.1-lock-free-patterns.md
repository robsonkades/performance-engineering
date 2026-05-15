# Módulo 3.5.1 — Lock-Free Patterns: CAS, ABA e Disruptor

## 1. Motivação

Locks têm custos ocultos: contention, context switches, priority inversion, deadlock risk. Para estruturas de dados de alta concorrência — filas de mensagens, contadores, caches — algoritmos lock-free via CAS (Compare-And-Swap) oferecem throughput ordens de magnitude superior.

Mas lock-free é notoriamente difícil: o problema ABA, memory ordering sutil, starvation. O LMAX Disruptor demonstrou que com o design certo, é possível alcançar 6 milhões de operações/segundo em uma fila de thread-safe — sem um único lock.

Este módulo ensina CAS correto, o problema ABA e sua solução, e a arquitetura do Disruptor.

---

## 2. Modelo Mental

```
LOCK-BASED (mutex):                    LOCK-FREE (CAS):
  Thread A: acquire lock ──┐           Thread A: read value
  Thread B: blocked...     │           Thread B: read value (concurrent!)
  Thread A: update         │           Thread A: CAS(expected, new) → success
  Thread A: release lock ──┘           Thread B: CAS(expected, new) → FAIL
  Thread B: acquire lock               Thread B: retry with new value
  Thread B: update
  Thread B: release lock
  
CAS: hardware instruction (x86: CMPXCHG)
  atomically: if (*addr == expected) { *addr = new; return true; }
              else { return false; }
  
  Uma única instrução de CPU — não pode ser interrompida a meio
  Sem context switch, sem kernel, sem lock

PROGRESS GUARANTEES:
  Lock-free:   ao menos UMA thread progride por ciclo (mas alguns podem starve)
  Wait-free:   TODAS as threads progridem em tempo finito (mais forte)
  Obstruction-free: uma thread em isolamento sempre progride
```

---

## 3. Mecânica Interna

### 3.1 CAS em Java

```java
import java.util.concurrent.atomic.*;

// AtomicInteger — wraps int com operações atômicas
AtomicInteger counter = new AtomicInteger(0);

// CAS básico
boolean success = counter.compareAndSet(expected, newValue);

// Fetch-and-add (mais comum que CAS para contadores)
int previous = counter.getAndIncrement();  // CAS internamente

// Operação arbitrária com retry-loop
counter.updateAndGet(current -> current > 0 ? current - 1 : 0);

// AtomicReference — para referências
AtomicReference<Node> head = new AtomicReference<>(null);

// AtomicLong, AtomicBoolean, AtomicIntegerArray, etc.

// VarHandle (JDK 9+) — mais flexível e eficiente
// (ver módulo 3.5.2)
```

### 3.2 O Problema ABA

```
ABA: falso sucesso de CAS quando valor foi A→B→A entre read e CAS

Sequência problemática (lista encadeada lock-free):
  1. Thread A lê head = NodeA (valor esperado para CAS futuro)
  2. Thread A é preemptada
  3. Thread B remove NodeA (head = NodeB)
  4. Thread B remove NodeB
  5. Thread B aloca NOVO NodeA (mesmo endereço! memória reusada)
  6. Thread B insere NodeA (head = NodeA novamente)
  7. Thread A retoma, faz CAS(head, NodeA, NodeC) → SUCCESS!
  8. PROBLEMA: NodeA.next aponta para NodeB antigo (já removido!)
               Head = NodeC → NodeB (dangling!!)

Resultado: corrupção da estrutura de dados, loop infinito, crash

SOLUÇÃO 1: AtomicStampedReference (versão estampada)
  AtomicStampedReference<Node> head = new AtomicStampedReference<>(null, 0);
  int[] stamp = new int[1];
  Node current = head.get(stamp);           // lê valor E stamp
  head.compareAndSet(current, newHead,       // CAS em valor E stamp
                     stamp[0], stamp[0]+1);  // stamp sempre cresce → ABA impossível

SOLUÇÃO 2: AtomicMarkableReference (bit de marca)
  AtomicMarkableReference<Node> ptr = new AtomicMarkableReference<>(node, false);
  // Marca node como "logically deleted" antes de remoção física

SOLUÇÃO 3: Evitar reuso de endereços de memória
  Java GC resolve ABA para referências de objetos!
  Objetos Java nunca são "realocados" no mesmo endereço enquanto uma referência existe
  ABA em Java só é problema se usar long endereços (off-heap / Unsafe)
```

### 3.3 Lock-Free Stack (Treiber Stack)

```java
import java.util.concurrent.atomic.*;

public class LockFreeStack<T> {
    
    private static class Node<T> {
        final T item;
        Node<T> next;
        Node(T item) { this.item = item; }
    }
    
    private final AtomicReference<Node<T>> top = new AtomicReference<>();
    
    public void push(T item) {
        Node<T> newNode = new Node<>(item);
        Node<T> current;
        do {
            current = top.get();
            newNode.next = current;
        } while (!top.compareAndSet(current, newNode));  // retry on failure
        // Garantia: se CAS falha, outra thread fez progresso (lock-free!)
    }
    
    public T pop() {
        Node<T> current;
        Node<T> next;
        do {
            current = top.get();
            if (current == null) return null;  // empty
            next = current.next;
        } while (!top.compareAndSet(current, next));
        return current.item;
        // Note: em Java, ABA não é problema aqui pois GC evita reuso de endereço
        // enquanto 'current' ainda é referenciado pelo stack
    }
}
```

### 3.4 LMAX Disruptor — Arquitetura

```
Disruptor: ring buffer + sequências + wait strategies
  Throughput: ~6M mensagens/s (vs ~5K/s com ArrayBlockingQueue)

Ring Buffer:
  ┌───┬───┬───┬───┬───┬───┬───┬───┐
  │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │  (size = potência de 2)
  └───┴───┴───┴───┴───┴───┴───┴───┘
        ↑producer              ↑consumer
  sequence: long que cresce monotonicamente
  slot = sequence & (size-1)  → acesso O(1) sem modulo real

Sequências:
  - Producer Sequence: próximo slot a preencher
  - Consumer Sequence: próximo slot a processar
  - Backpressure natural: produtor aguarda quando buffer cheio
  
Wait Strategies (tradeoff CPU vs latência):
  BusySpinWaitStrategy:  spin infinito → mínima latência, CPU 100%
  YieldingWaitStrategy:  spin + Thread.yield() → baixa latência
  SleepingWaitStrategy:  spin + yield + sleep → balanceado
  BlockingWaitStrategy:  lock + condition → mínimo CPU, maior latência

Por que é rápido:
  1. PRE-ALOCAÇÃO: ring buffer pré-aloca todos os Event objects
     → zero GC durante operação normal
  2. SEM FALSE SHARING: @Contended em sequências
  3. CACHE-FRIENDLY: ring buffer é array contíguo em memória
  4. LOCK-FREE: CAS apenas para claim de sequência
  5. BATCH PROCESSING: consumers processam em lote quando atrás
```

---

## 4. Observar

### 4.1 Medir Contenção de CAS

```java
// LongAdder vs AtomicLong: diferença quando há contenção
// LongAdder usa striping (múltiplos contadores) para reduzir CAS failures

// Medir taxa de falha de CAS via JFR não é direto,
// mas podemos medir throughput:
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class CASContentionMetrics {
    
    static final int THREADS = Runtime.getRuntime().availableProcessors();
    
    public static void main(String[] args) throws Exception {
        benchmark("AtomicLong", new AtomicLong(), (al) -> ((AtomicLong)al).incrementAndGet());
        benchmark("LongAdder",  new LongAdder(),  (la) -> ((LongAdder)la).increment());
    }
    
    static void benchmark(String name, Object counter, java.util.function.Consumer<Object> op) 
            throws Exception {
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(THREADS);
        long[] counts = new long[THREADS];
        
        for (int t = 0; t < THREADS; t++) {
            final int tid = t;
            Thread.ofPlatform().start(() -> {
                try {
                    start.await();
                    long count = 0;
                    long end = System.nanoTime() + 5_000_000_000L; // 5 seconds
                    while (System.nanoTime() < end) {
                        op.accept(counter);
                        count++;
                    }
                    counts[tid] = count;
                } catch (InterruptedException e) { } 
                finally { done.countDown(); }
            });
        }
        
        start.countDown();
        done.await();
        
        long total = Arrays.stream(counts).sum();
        System.out.printf("%s: %,d ops/s (%d threads)%n",
            name, total / 5, THREADS);
    }
}
```

---

## 5. Medir

### 5.1 LockFreePatternLab

```java
// LockFreePatternLab.java
// Compile: javac LockFreePatternLab.java
// Run: java LockFreePatternLab

import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.*;

public class LockFreePatternLab {
    
    static volatile Object sink;
    
    // =============================================
    // Lock-Free Stack (Treiber)
    // =============================================
    static class LockFreeStack<T> {
        private static class Node<T> {
            final T item; Node<T> next;
            Node(T item) { this.item = item; }
        }
        private final AtomicReference<Node<T>> top = new AtomicReference<>();
        private final AtomicLong retries = new AtomicLong();
        
        public void push(T item) {
            Node<T> n = new Node<>(item);
            Node<T> cur;
            do { cur = top.get(); n.next = cur; } 
            while (!top.compareAndSet(cur, n));
        }
        
        public T pop() {
            Node<T> cur, next;
            do {
                cur = top.get();
                if (cur == null) return null;
                next = cur.next;
                retries.incrementAndGet();
            } while (!top.compareAndSet(cur, next));
            return cur.item;
        }
        
        public long getRetries() { return retries.get(); }
    }
    
    // =============================================
    // Benchmark: Lock-Free vs Synchronized Stack
    // =============================================
    static class SyncStack<T> {
        private final LinkedList<T> list = new LinkedList<>();
        public synchronized void push(T item) { list.push(item); }
        public synchronized T pop() { return list.isEmpty() ? null : list.pop(); }
    }
    
    static <T> long benchmarkStack(String name, int threads, Runnable pushOp, Runnable popOp)
            throws Exception {
        ExecutorService exec = Executors.newFixedThreadPool(threads);
        long start = System.nanoTime();
        
        List<Future<?>> futures = new ArrayList<>();
        for (int t = 0; t < threads; t++) {
            futures.add(exec.submit(() -> {
                for (int i = 0; i < 100_000; i++) {
                    pushOp.run();
                    popOp.run();
                }
            }));
        }
        for (Future<?> f : futures) f.get();
        long elapsed = System.nanoTime() - start;
        exec.shutdown();
        
        long opsPerSec = (long)(threads * 200_000L * 1e9 / elapsed);
        System.out.printf("  %s (%d threads): %,d ops/s%n", name, threads, opsPerSec);
        return elapsed;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Lock-Free Patterns Lab ===\n");
        
        // Teste 1: CAS contention
        System.out.println("1. CAS vs LongAdder (8 threads):");
        int threads = 8;
        AtomicLong atomic = new AtomicLong();
        LongAdder adder = new LongAdder();
        
        runConcurrent(threads, () -> { for (int i = 0; i < 100_000; i++) atomic.incrementAndGet(); });
        long atomicTime = System.nanoTime();
        runConcurrent(threads, () -> { for (int i = 0; i < 100_000; i++) atomic.incrementAndGet(); });
        atomicTime = System.nanoTime() - atomicTime;
        
        runConcurrent(threads, () -> { for (int i = 0; i < 100_000; i++) adder.increment(); });
        long adderTime = System.nanoTime();
        runConcurrent(threads, () -> { for (int i = 0; i < 100_000; i++) adder.increment(); });
        adderTime = System.nanoTime() - adderTime;
        
        System.out.printf("  AtomicLong: %,d ns%n", atomicTime);
        System.out.printf("  LongAdder:  %,d ns (%.1f× faster)%n%n",
            adderTime, (double)atomicTime / adderTime);
        
        // Teste 2: Stack comparison
        System.out.println("2. Stack performance:");
        LockFreeStack<Integer> lfStack = new LockFreeStack<>();
        SyncStack<Integer> syncStack = new SyncStack<>();
        
        for (int t = 1; t <= 8; t *= 2) {
            int tFinal = t;
            benchmarkStack("LockFree", t, 
                () -> lfStack.push(42), 
                () -> sink = lfStack.pop());
            benchmarkStack("Synchronized", t, 
                () -> syncStack.push(42), 
                () -> sink = syncStack.pop());
            System.out.printf("  LockFree retries (total): %,d%n%n", lfStack.getRetries());
        }
    }
    
    static void runConcurrent(int threads, Runnable task) throws Exception {
        Thread[] ts = new Thread[threads];
        CountDownLatch start = new CountDownLatch(1);
        for (int i = 0; i < threads; i++) {
            ts[i] = Thread.ofPlatform().start(() -> {
                try { start.await(); } catch (InterruptedException e) {}
                task.run();
            });
        }
        start.countDown();
        for (Thread t : ts) t.join();
    }
}
```

---

## 6. Tuning

### 6.1 Quando Usar Cada Abordagem

```
AtomicLong / AtomicInteger:
  ✓ Operações simples (increment, decrement, CAS único)
  ✓ Baixa contenção (< 4 threads)
  ✗ Alta contenção → usar LongAdder

LongAdder / LongAccumulator:
  ✓ Contadores com alta contenção (muitas threads incrementando)
  ✓ Throughput máximo para soma/max/min
  ✗ Não suporta CAS arbitrário (apenas operações cumulativas)

AtomicReference + retry loop:
  ✓ Estruturas de dados lock-free customizadas
  ✓ Operações compare-and-swap em referências complexas
  ✗ Starvation possível se contenção muito alta

Disruptor (LMAX):
  ✓ Filas de mensagens de ultra-alto throughput
  ✓ Pipeline de processamento (múltiplos consumers)
  ✓ Latência previsível (sem GC pressure)
  ✗ API mais complexa que BlockingQueue
  ✗ Tamanho fixo (ring buffer)
```

### 6.2 Disruptor Basic Usage

```java
// Adicionar ao pom.xml:
// <dependency>
//   <groupId>com.lmax</groupId>
//   <artifactId>disruptor</artifactId>
//   <version>4.0.0</version>
// </dependency>

import com.lmax.disruptor.*;
import com.lmax.disruptor.dsl.*;

// Event: pré-alocado no ring buffer
class ValueEvent {
    long value;
    static final EventFactory<ValueEvent> FACTORY = ValueEvent::new;
}

// Setup básico
int bufferSize = 1024;  // DEVE ser potência de 2
Disruptor<ValueEvent> disruptor = new Disruptor<>(
    ValueEvent.FACTORY,
    bufferSize,
    DaemonThreadFactory.INSTANCE,   // thread factory
    ProducerType.SINGLE,            // ou MULTI para múltiplos produtores
    new YieldingWaitStrategy()      // tradeoff CPU vs latência
);

// Handler (consumer)
disruptor.handleEventsWith((event, sequence, endOfBatch) -> {
    System.out.println("Processing: " + event.value);
});

disruptor.start();
RingBuffer<ValueEvent> ringBuffer = disruptor.getRingBuffer();

// Produzir
long sequence = ringBuffer.next();          // claim slot
try {
    ValueEvent event = ringBuffer.get(sequence);
    event.value = 42;                       // preenche evento (sem new!)
} finally {
    ringBuffer.publish(sequence);           // publica para consumer
}

disruptor.shutdown();
```

---

## 7. Anti-Patterns

### 7.1 Retry Loop sem Backoff

```java
// RUIM: retry infinito sem backoff → livelock em alta contenção
while (!ref.compareAndSet(expected, newValue)) {
    expected = ref.get();
    // sem pause → threads competem infinitamente, desperdiçando CPU
}

// MELHOR: Thread.onSpinWait() (JDK 9+, dica para CPU de spin wait)
while (!ref.compareAndSet(expected, newValue)) {
    expected = ref.get();
    Thread.onSpinWait();  // instrução PAUSE no x86, reduz consumo de energia
}

// Para contenção muito alta: exponential backoff (raro em Java)
```

### 7.2 Usar Lock-Free Onde Lock é Suficiente

```
Lock-free é mais complexo, mais difícil de raciocinar,
e pode ter PIOR performance em baixa contenção.

Lock (synchronized/ReentrantLock):
  ✓ Zero overhead em zero contenção (biased locking / fast path)
  ✓ Código mais simples e correto
  ✓ JIT pode fazer lock elision (escape analysis)

Lock-free:
  ✓ Melhor sob alta contenção e muitas threads
  ✗ Overhead de CAS mesmo sem contenção

Regra: meça primeiro. Só vá lock-free se locks provadamente limitam throughput.
```

---

## 8. War Stories

### 8.1 O Contador que Travou o Sistema

**Contexto:** Sistema de billing contava requests via `AtomicLong.incrementAndGet()` em 64 threads. CPU estava em 95% mas throughput era 20× menor que o esperado.

**Diagnóstico:** `perf` mostrava 80% do tempo em `cmpxchg` (a instrução CAS do x86). Com 64 threads tentando fazer CAS no mesmo `AtomicLong`, apenas 1 tinha sucesso por ciclo → 63 threads em retry loop → spinning na cache line.

**Fix:**
```java
// Antes: AtomicLong
AtomicLong requestCount = new AtomicLong();
requestCount.incrementAndGet();  // bottleneck!

// Depois: LongAdder (striping automático)
LongAdder requestCount = new LongAdder();
requestCount.increment();  // vai para cell local da thread
// Para ler: requestCount.sum()  (leve inconsistência, aceitável para métricas)
```

**Resultado:** 18× melhora de throughput do contador. CPU caiu para 40%.

---

## 9. Lab Prático

**Experimentos:**
1. Execute `LockFreePatternLab` com 1, 2, 4, 8, 16 threads — onde LockFree vence?
2. Observe os "retries" do CAS: aumentam com mais threads?
3. Substitua `YieldingWaitStrategy` no Disruptor por `BusySpinWaitStrategy` — latência muda?
4. Implemente uma fila MPSC (multi-producer single-consumer) lock-free usando CAS

---

## 10. Leitura Canônica

- **Maurice Herlihy — The Art of Multiprocessor Programming** (capítulos 10-11)
- **LMAX Disruptor technical paper:** lmax-exchange.github.io/disruptor/disruptor.html
- **Nitsan Wakart — Lock Free Queue** (psy-lob-saw.blogspot.com — série lock-free e JCTools)
- **Doug Lea — JSR-166 source code** (java.util.concurrent — gold standard lock-free)
- **JEP 193** — Variable Handles (VarHandle, memória ordering)

---

## 11. Auto-Avaliação

1. Qual a diferença entre lock-free e wait-free em termos de garantias de progresso?
2. Por que o problema ABA não é uma preocupação para referências de objetos Java?
3. Por que `LongAdder` escala melhor que `AtomicLong` sob alta contenção?
4. Quais são as três razões principais pelas quais o Disruptor é mais rápido que `ArrayBlockingQueue`?
5. O que `Thread.onSpinWait()` faz e por que é útil em spin loops?

<details>
<summary>Gabarito</summary>

1. **Lock-free**: garante que ao menos UMA thread faz progresso em qualquer instante. Threads individuais podem ser postergadas indefinidamente (starvation possível). **Wait-free**: garante que TODA thread faz progresso em número finito de passos, independente do comportamento das outras threads. Wait-free é mais forte e mais difícil de implementar — ex: `AtomicInteger.getAndIncrement()` é wait-free na maioria das arquiteturas modernas.

2. O GC Java garante que um objeto só é coletado quando não há mais referências para ele. Enquanto uma thread tem uma referência para um objeto (ex: `Node current = head.get()`), esse objeto não será coletado nem seu endereço de memória reutilizado por outro objeto. Portanto, se uma thread lê `head = AddressX`, AddressX permanece o mesmo objeto enquanto a thread mantém a referência. ABA (mesmo endereço, objeto diferente) não pode acontecer com referências Java no heap gerenciado pelo GC.

3. `AtomicLong` usa um único long com CAS. Sob alta contenção, todas as N threads competem pela mesma cache line — apenas 1 vence por ciclo, N-1 tentam novamente. Isso gera cache line bouncing entre os núcleos de CPU. `LongAdder` mantém um array de "cells" (uma por thread em contenção). Cada thread incrementa sua célula local via CAS — contenção dispersa em múltiplos cache lines. Para ler o total, soma todas as cells. Throughput escala linearmente com threads; o preço é leve inconsistência e overhead de `sum()`.

4. (1) **Pré-alocação**: todos os Event objects existem desde o início — zero GC durante operação (sem alocação de objetos de mensagem). (2) **Cache-friendly**: ring buffer é um array contíguo em memória; acesso sequencial tem excelente localidade de cache. (3) **Lock-free com CAS mínimo**: producers fazem CAS apenas para reservar o próximo slot — sem lock, sem contenção em consumo; consumers avançam sua sequência sem CAS (apenas o produtor escreveu, consumidor apenas lê e avança).

5. `Thread.onSpinWait()` gera a instrução `PAUSE` do x86 (ou equivalente em ARM). Essa instrução: (a) informa ao processador que estamos em spin wait, permitindo que ele reduza consumo de energia no spin; (b) previne que o processador especule demais no loop (memory ordering hints); (c) em CPUs com Hyper-Threading, libera recursos do core físico para o irmão lógico. Sem ela, spin loops desperdiçam recursos e podem causar starvation do thread irmão. Especialmente importante em loops de CAS retry.

</details>
