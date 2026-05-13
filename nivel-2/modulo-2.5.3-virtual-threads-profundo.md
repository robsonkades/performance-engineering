# Módulo 2.5.3 — Virtual Threads Profundo

## 1. Motivação

Virtual Threads (Project Loom, JDK 21 GA) prometem escalar I/O-bound workloads para milhões de threads sem o overhead de threads de SO. Mas a promessa tem asteriscos: **pinning**, **carrier thread starvation**, e interação com GC podem destruir o benefício se você não souber onde olhar.

Este módulo vai além da API — examina o scheduler, o mecanismo de parking/unmounting, e como Virtual Threads interagem com ZGC e G1 em produção.

---

## 2. Modelo Mental

```
Platform Thread (SO Thread / Carrier)
┌──────────────────────────────────────────────────────┐
│  ForkJoinPool scheduler (= ForkJoinPool.commonPool)   │
│                                                        │
│  Carrier 0: [VT-A running] → VT-A bloca em I/O →     │
│             VT-A unmounted → Carrier 0 livre          │
│             Carrier 0: [VT-B mounted]                  │
│                                                        │
│  Carrier 1: [VT-C running] — synchronized block →    │
│             VT-C PINNED (carrier não pode ser reutilizado!) │
└──────────────────────────────────────────────────────┘

Virtual Thread lifecycle:
NEW → STARTED → RUNNING → PARKING (unmounted) → RUNNABLE → RUNNING → TERMINATED
                               ↕ (stack salvo no heap via Continuation)
```

**Chave:** o "stack" de uma Virtual Thread pausada vive no **heap Java** como um objeto `Continuation`. O GC precisa ser capaz de mover essas continuations.

---

## 3. Mecânica Interna

### 3.1 Continuation: o stack no Heap

```java
// Internamente, Virtual Thread usa java.lang.Continuation (package-private)
// Quando VT bloca em I/O bloqueante:
// 1. Continuation.yield() é chamado
// 2. Stack frames são "copiados" para o heap (StackChunk objects)
// 3. Carrier thread é liberada
// 4. Quando I/O completa: Continuation.run() é re-agendado no FJP
```

StackChunk é um objeto GC-managed. Com G1, ele vive em regions normais. Com ZGC, pode ser movido durante concurrent relocation. O stack de uma VT bloqueada tem overhead de memória proporcional à profundidade da pilha.

### 3.2 Scheduler: ForkJoinPool com asyncMode=true

```java
// Virtual Thread scheduler interno (desde JDK 21):
// -Djava.lang.virtualThreads.maxPoolSize=N   (default: availableProcessors)
// -Djava.lang.virtualThreads.parallelism=N   (alias)

// O scheduler usa ForkJoinPool em modo FIFO (asyncMode=true)
// porque VTs não fazem fork/join — são continuations independentes
```

O número de carrier threads é `Runtime.getRuntime().availableProcessors()` por padrão. Mais VTs do que CPUs é esperado e desejado — o scheduler as multiplexará.

### 3.3 Pinning: quando o carrier não pode ser liberado

**Causa 1: `synchronized` blocks/methods**

```java
// PINNED — carrier bloqueada até sair do bloco synchronized
virtual_thread.start(() -> {
    synchronized (lock) {
        httpClient.get(url);  // bloqueia I/O mas carrier NÃO é liberada!
    }
});
```

O JDK 21 não consegue desmontar uma VT dentro de `synchronized` porque o monitor de objeto Java está ligado ao thread de OS. **Solução**: substituir por `ReentrantLock`.

**Causa 2: JNI calls**

```java
// Qualquer chamada JNI pina o carrier enquanto estiver em código nativo
virtual_thread.start(() -> {
    nativeMethod();  // VT pinned durante toda a execução nativa
});
```

**Detectar pinning:**

```bash
# Flag de diagnóstico (JDK 21+)
-Djdk.tracePinnedThreads=full    # imprime stack trace ao pin
-Djdk.tracePinnedThreads=short   # só o frame onde ocorreu

# JFR event: jdk.VirtualThreadPinned
```

### 3.4 Structured Concurrency (JDK 21 Preview → JDK 23 Preview)

```java
// StructuredTaskScope garante que subtarefas são gerenciadas como um grupo
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Future<String> user = scope.fork(() -> fetchUser(userId));
    Future<List<Order>> orders = scope.fork(() -> fetchOrders(userId));
    
    scope.join();           // espera ambas
    scope.throwIfFailed();  // propaga primeira falha
    
    return new Response(user.get(), orders.get());
}
// Ao sair do try-with-resources: TODAS as subtarefas são canceladas
// Sem escapes, sem leaks — hierarquia garantida
```

### 3.5 Virtual Threads e GC Interaction

**G1GC:** StackChunks são objetos normais. Durante pause GC, stacks de VTs bloqueadas são percorridos como referências normais. Muito mais VTs bloqueadas = mais memória em StackChunks = mais trabalho para GC.

**ZGC:** VTs interagem bem pois stacks são heap objects e ZGC é concurrent. Mas se uma VT está em execução durante concurrent phase, seu stack precisa de barreira de carga ao acessar referências.

**Métrica importante:**

```bash
# NMT: ver memória de StackChunks (aparecem em "Java Heap")
# Aumento anormal em Java Heap com muitas VTs bloqueadas
# = stack leak ou VTs que nunca terminam

# Monitorar:
jcmd <pid> VM.native_memory summary
# Buscar "Java Heap" — inclui StackChunks de VTs suspensas
```

### 3.6 Thread-Local Variables com Virtual Threads

```java
// ThreadLocal funciona em VTs, mas é um anti-pattern de escala:
static ThreadLocal<Connection> dbConn = ThreadLocal.withInitial(...);
// Com 100K VTs: 100K instâncias de Connection em memória!

// MELHOR: passar connection explicitamente, ou usar ScopedValue (JDK 21+)
static final ScopedValue<Connection> DB_CONN = ScopedValue.newInstance();

ScopedValue.where(DB_CONN, conn).run(() -> {
    processRequest();  // DB_CONN.get() retorna conn dentro deste escopo
});
// Ao sair: automaticamente removido, sem leak
```

---

## 4. Observar

### JFR Events para Virtual Threads

```bash
# Iniciar com JFR e coletar eventos de VT
java -XX:StartFlightRecording=filename=vt.jfr,settings=profile \
     -Djdk.tracePinnedThreads=full \
     VirtualThreadApp

# Eventos relevantes:
# jdk.VirtualThreadStart        — VT iniciou
# jdk.VirtualThreadEnd          — VT terminou
# jdk.VirtualThreadPinned       — VT foi pinada (carrier bloqueada)
# jdk.VirtualThreadSubmitFailed — scheduler rejeitou (pool esgotado?)
```

### Monitoramento de carriers

```bash
# Ver threads carrier no thread dump (JDK 21+)
jcmd <pid> Thread.dump_to_file -format=json threads.json

# Carriers aparecem como: "ForkJoinPool-1-worker-X"
# VTs aparecem com nome e carrier associado quando em execução
```

---

## 5. Medir

### Throughput: VT vs Platform Thread

Usar `wrk` ou `k6` para medir RPS de servidor I/O-bound:

```bash
# Servidor com ThreadPool tradicional (200 threads)
java -Dserver.threads=200 -jar server.jar &
wrk -t4 -c1000 -d30s http://localhost:8080/api

# Servidor com Virtual Threads (ilimitado)
java -Dvirtual.threads=true -jar server.jar &
wrk -t4 -c1000 -d30s http://localhost:8080/api
```

**Expectativa:** VTs ganham em conexões simultâneas > número de platform threads; empate ou perda em CPU-bound.

### Latência de scheduling

```java
// Medir overhead de montar/desmontar uma VT
long start = System.nanoTime();
Thread vt = Thread.ofVirtual().start(() -> {});
vt.join();
long elapsed = System.nanoTime() - start;
// Esperado: 50–200 μs para VT vs 1–2 ms para plataform thread (create)
// Scheduling overhead per-yield: ~1–5 μs
```

---

## 6. Tuning

### Aumentar carriers para workload misto

```bash
# Se há muitas operações CPU-bound misturadas com I/O:
-Djdk.virtualThreadScheduler.parallelism=32   # default = nCPU
-Djdk.virtualThreadScheduler.maxPoolSize=256  # limite superior
```

### Eliminar pinning: migrar synchronized → ReentrantLock

```java
// ANTES (pina VTs):
synchronized (this) {
    // código com I/O bloqueante
}

// DEPOIS (VT-friendly):
private final ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    // código com I/O bloqueante — VT pode ser desmontada aqui!
} finally {
    lock.unlock();
}
```

### Limitar concorrência com semáforo (evitar thundering herd)

```java
// 100K VTs tentando conectar ao DB ao mesmo tempo = problema
// Limitar com semáforo:
Semaphore dbSemaphore = new Semaphore(100);  // máx 100 conexões ao DB

Thread.ofVirtual().start(() -> {
    dbSemaphore.acquire();  // bloqueia VT (não carrier!) se > 100
    try {
        db.query(...);
    } finally {
        dbSemaphore.release();
    }
});
```

### Memory footprint: dimensionar heap para StackChunks

```
Estimativa conservadora por VT bloqueada:
- Stack depth média (frameworks Java): ~30–50 frames
- Cada frame: 40–100 bytes
- Por VT bloqueada: ~2–5 KB de StackChunks

1000 VTs bloqueadas × 5 KB = 5 MB (aceitável)
100K VTs bloqueadas × 5 KB = 500 MB (significativo!)
```

---

## 7. Anti-Patterns

### Anti-pattern 1: CPU-bound em Virtual Threads

```java
// ERRADO: VTs não ajudam em trabalho CPU-bound
for (int i = 0; i < 100_000; i++) {
    Thread.ofVirtual().start(() -> {
        heavyCPUWork();  // 100K VTs disputando nCPU carriers
    });
}
// Resultado: overhead de scheduling + zero ganho de throughput

// Fix: usar ForkJoinPool com platform threads para CPU-bound
```

### Anti-pattern 2: ThreadLocal para estado volumoso

```java
// ERRADO: escala linearmente com número de VTs
static ThreadLocal<byte[]> buffer = ThreadLocal.withInitial(() -> new byte[64_KB]);
// 100K VTs = 6.4 GB em buffers!

// Fix: pool de buffers, ou ScopedValue sem estado pesado
```

### Anti-pattern 3: Ignorar pinning de bibliotecas de terceiros

```java
// OCULTO: frameworks JDBC antigos, logging libraries, drivers nativos
// usam synchronized internamente → pinning transparente!

// Verificar com:
// -Djdk.tracePinnedThreads=full
// e monitorar jdk.VirtualThreadPinned no JFR
```

### Anti-pattern 4: Thread.sleep() como "yield" deliberado

```java
// Em VTs, Thread.sleep(0) ou Thread.yield() funcionam corretamente
// mas Thread.sleep(N) faz a VT dormir N ms sem consumir carrier
// Não use sleep() para coordenação — use mecanismos de sincronização adequados
```

---

## 8. War Stories

### "Migrei para VTs e a latência piorou"

Uma equipe migrou um servidor REST para Virtual Threads esperando melhora. Latência aumentou 40%. Diagnóstico com `-Djdk.tracePinnedThreads=full`:

```
Thread[#42,ForkJoinPool-1-worker-1] pinned at java.sql.DriverManager.getConnection (DriverManager.java:683)
  ... synchronized em 8 lugares no driver JDBC legado
```

O driver JDBC interno usava `synchronized` em quase todo método. Com 1000 conexões simultâneas, todos os 8 carriers estavam pinados. Solução: migrar para driver JDBC assíncrono (R2DBC) ou wrappear o pool de conexões para nunca bloquear com synchronized.

### "GC pauses aumentaram 3× depois de VTs"

Um sistema de trading migrou handlers para VTs. As GC pauses do G1 triplicaram. Investigação com NMT:

```
Java Heap: antes 4 GB → depois 11 GB
```

O sistema mantinha 200K VTs conectadas aguardando eventos de mercado. Cada VT tinha stack depth de 45 frames com objetos grandes. 200K × 8 KB ≈ 1.6 GB apenas em StackChunks. O G1 agora tinha muito mais memória para varrer.

Solução: limitar VTs simultâneas a 50K com semáforo, usar objetos mais leves nas VTs, e migrar para ZGC (melhor para heaps grandes com muitos objetos pequenos de vida curta).

---

## 9. Lab Prático

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.time.Duration;

/**
 * Lab: Virtual Threads - pinning, throughput, e ScopedValue
 *
 * Compile: javac --enable-preview --release 21 VirtualThreadLab.java
 * Run:     java  --enable-preview VirtualThreadLab
 */
public class VirtualThreadLab {
    
    static final int CONCURRENT_TASKS = 10_000;
    static final int SIMULATED_IO_MS = 10;
    
    // ── Experimento 1: Throughput VT vs Platform Thread ──────────────────
    static void throughputComparison() throws Exception {
        System.out.println("=== Throughput: VT vs Platform Threads ===");
        
        // Platform threads (pool fixo de 200)
        var platformPool = Executors.newFixedThreadPool(200);
        long t0 = System.nanoTime();
        var futures = new java.util.ArrayList<Future<?>>();
        for (int i = 0; i < CONCURRENT_TASKS; i++) {
            futures.add(platformPool.submit(() -> {
                Thread.sleep(SIMULATED_IO_MS);  // simula I/O
                return null;
            }));
        }
        for (var f : futures) f.get();
        long platformTime = System.nanoTime() - t0;
        platformPool.shutdown();
        
        // Virtual threads (ilimitado)
        var vtPool = Executors.newVirtualThreadPerTaskExecutor();
        t0 = System.nanoTime();
        futures = new java.util.ArrayList<>();
        for (int i = 0; i < CONCURRENT_TASKS; i++) {
            futures.add(vtPool.submit(() -> {
                Thread.sleep(SIMULATED_IO_MS);
                return null;
            }));
        }
        for (var f : futures) f.get();
        long vtTime = System.nanoTime() - t0;
        vtPool.shutdown();
        
        System.out.printf("Platform threads (200): %.1f ms%n", platformTime / 1e6);
        System.out.printf("Virtual threads (%d):   %.1f ms%n", CONCURRENT_TASKS, vtTime / 1e6);
        System.out.printf("Speedup: %.2f×%n%n", (double) platformTime / vtTime);
    }
    
    // ── Experimento 2: Detectar pinning ──────────────────────────────────
    static final Object MONITOR = new Object();
    
    static void demonstratePinning() throws Exception {
        System.out.println("=== Pinning Detection ===");
        System.out.println("(Execute com -Djdk.tracePinnedThreads=full para ver stack trace)");
        
        AtomicInteger pinnedCount = new AtomicInteger();
        CountDownLatch latch = new CountDownLatch(100);
        
        for (int i = 0; i < 100; i++) {
            Thread.ofVirtual().start(() -> {
                synchronized (MONITOR) {  // ← PINA o carrier!
                    try {
                        Thread.sleep(10);  // I/O simulado — carrier BLOQUEADA
                        pinnedCount.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                }
                latch.countDown();
            });
        }
        
        latch.await();
        System.out.println("Tarefas completadas com synchronized (potencialmente pinadas): " 
            + pinnedCount.get());
        
        // Versão VT-friendly com ReentrantLock
        var lock = new ReentrantLock();
        AtomicInteger goodCount = new AtomicInteger();
        CountDownLatch latch2 = new CountDownLatch(100);
        
        for (int i = 0; i < 100; i++) {
            Thread.ofVirtual().start(() -> {
                lock.lock();
                try {
                    Thread.sleep(10);  // carrier LIBERADA aqui!
                    goodCount.incrementAndGet();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    lock.unlock();
                }
                latch2.countDown();
            });
        }
        
        latch2.await();
        System.out.println("Tarefas completadas com ReentrantLock (sem pinning): "
            + goodCount.get() + "\n");
    }
    
    // ── Experimento 3: ScopedValue vs ThreadLocal ─────────────────────────
    static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();
    
    static void demonstrateScopedValue() throws Exception {
        System.out.println("=== ScopedValue (VT-friendly context) ===");
        
        CountDownLatch latch = new CountDownLatch(5);
        
        for (int i = 0; i < 5; i++) {
            final String reqId = "REQ-" + i;
            Thread.ofVirtual().start(() -> {
                ScopedValue.where(REQUEST_ID, reqId).run(() -> {
                    processRequest();  // pode acessar REQUEST_ID.get()
                    latch.countDown();
                });
            });
        }
        
        latch.await();
        System.out.println();
    }
    
    static void processRequest() {
        String id = REQUEST_ID.get();
        // Simula processamento em múltiplos métodos sem passar o ID explicitamente
        System.out.printf("Processando %s na thread %s%n",
            id, Thread.currentThread().getName());
        try { Thread.sleep(5); } catch (InterruptedException e) {}
    }
    
    // ── Experimento 4: Semáforo para limitar concorrência ────────────────
    static void demonstrateSemaphore() throws Exception {
        System.out.println("=== Limitando concorrência com Semáforo ===");
        
        Semaphore dbLimit = new Semaphore(10);  // máx 10 "conexões" simultâneas
        AtomicInteger activeDB = new AtomicInteger();
        AtomicInteger maxActive = new AtomicInteger();
        CountDownLatch latch = new CountDownLatch(100);
        
        for (int i = 0; i < 100; i++) {
            Thread.ofVirtual().start(() -> {
                try {
                    dbLimit.acquire();
                    int active = activeDB.incrementAndGet();
                    maxActive.accumulateAndGet(active, Math::max);
                    
                    Thread.sleep(20);  // simula query ao DB
                    
                    activeDB.decrementAndGet();
                    dbLimit.release();
                    latch.countDown();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
        }
        
        latch.await();
        System.out.printf("100 VTs, semáforo(10): máx concurrent DB = %d (esperado: 10)%n%n",
            maxActive.get());
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Virtual Threads Lab ===\n");
        
        throughputComparison();
        demonstratePinning();
        demonstrateScopedValue();
        demonstrateSemaphore();
        
        System.out.println("✓ Lab concluído.");
        System.out.println("\nPróximos passos:");
        System.out.println("  - Rerun com -Djdk.tracePinnedThreads=full");
        System.out.println("  - Medir StackChunk memory com: jcmd <pid> VM.native_memory summary");
        System.out.println("  - Adicionar JFR: -XX:StartFlightRecording=filename=vt.jfr");
    }
}
```

---

## 10. Leitura Canônica

- **JEP 444** — Virtual Threads (JDK 21) — spec oficial com detalhes de pinning e scheduler
- **JEP 453** — Structured Concurrency (Preview) — gerenciamento de ciclo de vida
- **JEP 446** — Scoped Values (Preview) — alternativa a ThreadLocal
- **Ron Pressler (Oracle)** — talks sobre Project Loom no YouTube — co-autor do JEP
- **Helidon, Quarkus, Spring Boot 3.2** — frameworks que habilitam VTs por default

---

## 11. Auto-Avaliação

1. O que é uma `Continuation` no contexto de Virtual Threads e onde ela vive na memória?
2. Cite duas causas de pinning e como detectar cada uma.
3. Por que `ThreadLocal` é um anti-pattern com Virtual Threads em alta escala?
4. Qual é a diferença entre `ScopedValue` e `ThreadLocal`?
5. Como Virtual Threads interagem com GC — especificamente, o que são StackChunks?

<details>
<summary>Gabarito</summary>

1. Uma `Continuation` é a representação do stack de execução de uma Virtual Thread pausada, armazenada no heap Java como `StackChunk` objects. Quando a VT bloca em I/O, seu stack é "salvo" no heap e o carrier thread é liberado.

2. (a) `synchronized` blocks/methods — detectar com `-Djdk.tracePinnedThreads=full` ou JFR event `jdk.VirtualThreadPinned`. (b) Chamadas JNI — mesma detecção. Fix: substituir `synchronized` por `ReentrantLock`.

3. Com 100K VTs, `ThreadLocal` cria 100K instâncias do valor inicial. Se cada instância é grande (buffer, conexão), o consumo de memória cresce linearmente e pode esgotar o heap.

4. `ScopedValue` é imutável, tem escopo léxico delimitado (removido automaticamente ao sair do `where().run()`), e é mais seguro para VTs pois não vaza entre tarefas. `ThreadLocal` é mutável e persiste enquanto a thread existir.

5. StackChunks são objetos GC-managed que armazenam os frames do stack de VTs suspensas. Com muitas VTs bloqueadas, o heap contém muitos StackChunks, aumentando o trabalho do GC durante marking e aumentando o footprint do heap.

</details>
