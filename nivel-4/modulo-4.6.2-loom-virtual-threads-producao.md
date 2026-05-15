# Módulo 4.6.2 — Project Loom: Virtual Threads em Produção (Além do Básico)

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Diagnosticar e eliminar pinning de virtual threads em bibliotecas existentes
- Configurar pools de carriers threads para workloads específicos
- Implementar rate limiting e backpressure com virtual threads sem comprometer throughput
- Integrar virtual threads com frameworks reativos existentes (Reactor, RxJava)
- Medir e otimizar o custo de context switch de virtual threads em diferentes padrões de uso

**Pré-requisitos:** Módulos 1.5.2 (threads e virtual threads), 2.5.3 (virtual threads profundo)

---

## 2. O Modelo de Execução de Virtual Threads em Profundidade

### Como funciona o scheduling de virtual threads

```
ForkJoinPool (carrier threads = # CPUs)
  │
  ├── Carrier Thread 1: [VT-A running] [VT-B mounted]
  │     Virtual Thread A executa até:
  │       - Bloqueio I/O (desmontar, liberar carrier para outro VT)
  │       - yield() explícito
  │       - Completar
  │
  ├── Carrier Thread 2: [VT-C running]
  │
  └── ...
  
Quando VT-A bloqueia em I/O:
  1. VT-A desmonta do Carrier Thread 1
  2. Carrier Thread 1 fica livre → monta VT-D imediatamente
  3. VT-A fica suspensa (usa apenas ~200 bytes de memória)
  4. Quando o I/O completa, VT-A é re-agendada em qualquer carrier livre
```

### Pinning: o inimigo das virtual threads

Pinning ocorre quando uma virtual thread NÃO pode desmontar do carrier thread:

```java
// Causas de pinning (virtual thread presa no carrier thread)

// 1. synchronized em código que bloqueia I/O
public synchronized String fetchData() {
    return httpClient.send(request, bodyHandler).body();  // PINNED!
    // Virtual thread não pode desmontar enquanto segura monitor
}

// 2. JNI calls
public native void nativeOperation();  // PINNED durante execução native

// 3. Stack overflow conditions (raro)
```

```bash
# Detectar pinning via JFR
-Djdk.tracePinnedThreads=full  # loga stack trace de cada pinning
-Djdk.tracePinnedThreads=short # loga apenas o thread/frame

# Ou via JFR event:
jcmd <pid> JFR.start name=pinning settings=default
# Analisar eventos: jdk.VirtualThreadPinned
```

```java
// Diagnóstico programático de pinning
import jdk.jfr.*;

@Label("Virtual Thread Pinning Check")
public class PinningDetector {
    
    public static void detectPinning(Runnable task) throws InterruptedException {
        // Configurar JFR para capturar eventos de pinning
        Configuration config = Configuration.getConfiguration("default");
        
        try (Recording recording = new Recording(config)) {
            recording.enable("jdk.VirtualThreadPinned")
                     .withStackTrace()
                     .withThreshold(Duration.ofMillis(10));  // pinning > 10ms
            recording.start();
            
            Thread vt = Thread.ofVirtual().start(task);
            vt.join();
            
            recording.stop();
            
            // Analisar eventos de pinning
            for (RecordedEvent event : RecordingFile.readAllEvents(recording.getDestination())) {
                if (event.getEventType().getName().equals("jdk.VirtualThreadPinned")) {
                    System.out.printf("PINNING DETECTADO: %dms em %s%n",
                        event.getDuration().toMillis(),
                        event.getStackTrace().getFrames().get(0).getMethod().getType().getName()
                    );
                }
            }
        }
    }
}
```

---

## 3. Soluções para Pinning

### Substituindo synchronized por ReentrantLock

```java
// ANTES: synchronized causa pinning
public class DataService {
    private final Object lock = new Object();
    private Map<String, String> cache = new HashMap<>();
    
    public String get(String key) {
        synchronized (lock) {  // PINNING se houver I/O dentro!
            if (!cache.containsKey(key)) {
                cache.put(key, fetchFromRemote(key));  // I/O com lock → PINNED
            }
            return cache.get(key);
        }
    }
}

// DEPOIS: ReentrantLock permite desmonte de virtual thread
public class DataServiceFixed {
    private final ReentrantLock lock = new ReentrantLock();
    private Map<String, String> cache = new HashMap<>();
    
    public String get(String key) throws InterruptedException {
        lock.lockInterruptibly();  // virtual thread pode ser interrompida enquanto aguarda
        try {
            if (!cache.containsKey(key)) {
                lock.unlock();  // libera lock ANTES do I/O
                try {
                    String value = fetchFromRemote(key);  // I/O sem lock → sem pinning
                    lock.lockInterruptibly();              // reaquire após I/O
                    cache.putIfAbsent(key, value);        // check again (outro thread pode ter populado)
                } catch (Exception e) {
                    lock.lockInterruptibly();
                    throw e;
                }
            }
            return cache.get(key);
        } finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
    
    // Alternativa mais simples: ConcurrentHashMap com computeIfAbsent
    private final Map<String, String> concurrentCache = new ConcurrentHashMap<>();
    
    public String getSimple(String key) {
        return concurrentCache.computeIfAbsent(key, this::fetchFromRemote);
        // computeIfAbsent usa synchronized interno, mas sem I/O dentro → sem pinning problemático
    }
}
```

### Bibliotecas com synchronized problemático

```java
// Bibliotecas comuns que causam pinning (a verificar sempre):

// JDBC drivers: maioria usa synchronized
// Solução: aguardar atualização do driver ou usar r2dbc
// PostgreSQL: pgjdbc 42.6.0+ tem suporte experimental a virtual threads

// Reactor Netty: usa Netty que tem synchronized em alguns paths
// Solução: normalmente não é problema em produção (I/O é non-blocking)

// Kafka Producer: usa synchronized
// Solução: usar produtor em threads dedicadas ou aguardar versão Kafka com fix

// Redis Lettuce: suporte a virtual threads desde 6.3
// Jedis: não suporta virtual threads (usa synchronized + bloqueio)

// Como verificar uma biblioteca:
public static void checkLibraryForPinning(Runnable libraryUsage) {
    System.setProperty("jdk.tracePinnedThreads", "short");
    
    Thread vt = Thread.ofVirtual().name("pinning-check").start(libraryUsage);
    try {
        vt.join(Duration.ofSeconds(30));
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
    
    System.clearProperty("jdk.tracePinnedThreads");
}
```

---

## 4. Configuração de Carrier Thread Pool

```java
// CarrierThreadConfiguration.java — configurações para diferentes workloads

public class CarrierThreadConfigs {
    
    // Caso 1: Workload default (maioria das aplicações)
    // ForkJoinPool.commonPool() com #CPUs carriers
    // Configuração: não precisa de ajuste
    
    // Caso 2: Workload com GC intenso
    // GC pausa carrier threads → virtual threads não avançam
    // Solução: mais carriers para compensar
    public static ExecutorService heavyGcWorkload() {
        int carriers = Runtime.getRuntime().availableProcessors() * 2;
        return Executors.newVirtualThreadPerTaskExecutor();
        // O scheduler de VTs usa ForkJoinPool — não é diretamente configurável
        // Para workloads GC-heavy, otimizar o GC é mais eficaz
    }
    
    // Caso 3: Workload com operações CPU-bound misturadas com I/O
    // Separar workloads em pools distintos
    public static void separatePools() {
        // Pool para operações CPU-bound (plataforma threads, bounded)
        ExecutorService cpuPool = Executors.newFixedThreadPool(
            Runtime.getRuntime().availableProcessors()
        );
        
        // Pool para operações I/O-bound (virtual threads, unbounded)
        ExecutorService ioPool = Executors.newVirtualThreadPerTaskExecutor();
        
        // Exemplo de uso:
        // ioPool.submit(() -> {
        //     byte[] data = fetchFromNetwork();  // I/O no virtual thread
        //     cpuPool.submit(() -> processData(data)).get();  // CPU em platform thread
        // });
    }
    
    // Configuração do ForkJoinPool de carriers via propriedade de sistema
    static {
        // Número de carriers (default = # de CPUs)
        // System.setProperty("jdk.virtualThreadScheduler.parallelism", "16");
        
        // Máximo de carriers (pode crescer quando todos estão pinned)
        // System.setProperty("jdk.virtualThreadScheduler.maxPoolSize", "256");
        
        // Timeout de idle para remover carriers extras
        // System.setProperty("jdk.virtualThreadScheduler.minRunnable", "1");
    }
}
```

---

## 5. Rate Limiting com Virtual Threads

```java
// VirtualThreadRateLimiter.java — rate limiting sem bloqueio desnecessário

import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class VirtualThreadAwareRateLimiter {
    
    private final Semaphore semaphore;
    private final ScheduledExecutorService refiller;
    private final int permitsPerSecond;
    
    public VirtualThreadAwareRateLimiter(int permitsPerSecond) {
        this.permitsPerSecond = permitsPerSecond;
        this.semaphore = new Semaphore(permitsPerSecond);
        
        // Refill usando platform thread (não virtual thread) para precisão de timing
        this.refiller = Executors.newSingleThreadScheduledExecutor(
            r -> Thread.ofPlatform().name("rate-limiter-refiller").daemon(true).unstarted(r)
        );
        
        // Repõe tokens a cada 100ms (1/10 do rate por segundo)
        this.refiller.scheduleAtFixedRate(
            () -> semaphore.release(Math.min(permitsPerSecond / 10,
                                            permitsPerSecond - semaphore.availablePermits())),
            100, 100, TimeUnit.MILLISECONDS
        );
    }
    
    // Versão bloqueante — virtual thread aguarda sem ocupar carrier
    public void acquire() throws InterruptedException {
        semaphore.acquire();  // virtual thread desmonta enquanto aguarda
    }
    
    // Versão não-bloqueante com timeout
    public boolean tryAcquire(long timeout, TimeUnit unit) throws InterruptedException {
        return semaphore.tryAcquire(timeout, unit);
    }
    
    // Versão com backpressure explícito
    public CompletableFuture<Void> acquireAsync() {
        return CompletableFuture.runAsync(() -> {
            try {
                semaphore.acquire();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new CompletionException(e);
            }
        }, Executors.newVirtualThreadPerTaskExecutor());
    }
    
    // Integração com Structured Concurrency (JEP 453)
    public <T> T executeWithLimit(Callable<T> task) throws Exception {
        semaphore.acquire();
        try {
            return task.call();
        } finally {
            // NÃO liberar aqui — o refiller faz isso periodicamente
            // (para limitar taxa de entrada, não de saída)
        }
    }
}


// Uso com structured concurrency (JEP 453, Java 21 preview; JEP 480, Java 23 preview)
import java.util.concurrent.*;

public class StructuredConcurrencyExample {
    
    public void processBatch(List<String> items) throws Exception {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            List<StructuredTaskScope.Subtask<String>> tasks = items.stream()
                .map(item -> scope.fork(() -> processItem(item)))
                .toList();
            
            scope.join()              // aguarda todos (virtual threads suspensas enquanto esperam)
                 .throwIfFailed();    // propaga falhas
            
            List<String> results = tasks.stream()
                .map(StructuredTaskScope.Subtask::get)
                .toList();
        }
    }
    
    private String processItem(String item) throws Exception {
        // Cada processamento roda em uma virtual thread
        // Se uma falha, ShutdownOnFailure cancela todas as demais
        Thread.sleep(Duration.ofMillis(100));  // simula I/O
        return item.toUpperCase();
    }
}
```

---

## 6. Integração com Frameworks Reativos

```java
// ReactorToVirtualThreads.java — migração de Reactor para virtual threads

import reactor.core.publisher.*;
import reactor.core.scheduler.Schedulers;
import java.util.concurrent.Executors;

public class ReactorVirtualThreadBridge {
    
    // Criar Scheduler do Reactor baseado em virtual threads
    private static final Scheduler VIRTUAL_THREAD_SCHEDULER = Schedulers.fromExecutorService(
        Executors.newVirtualThreadPerTaskExecutor()
    );
    
    // Migração gradual: Reactor → Virtual Threads por rota
    public Mono<String> existingReactorCode(String input) {
        return Mono.fromCallable(() -> expensiveOperation(input))
            .subscribeOn(Schedulers.boundedElastic());  // ainda usando Reactor
    }
    
    public Mono<String> migratedCode(String input) {
        return Mono.fromCallable(() -> expensiveOperation(input))
            .subscribeOn(VIRTUAL_THREAD_SCHEDULER);  // usando virtual threads
    }
    
    // Cenário: código que usa Reactor mas bibliotecas bloqueantes
    // ANTES: precisa de boundedElastic para não bloquear event loop
    public Flux<String> processItemsReactor(List<String> items) {
        return Flux.fromIterable(items)
            .flatMap(item -> Mono.fromCallable(() -> blockingOperation(item))
                .subscribeOn(Schedulers.boundedElastic()),
                32  // concorrência máxima (limitada pelo pool bounded)
            );
    }
    
    // DEPOIS: virtual threads + código síncrono direto
    public List<String> processItemsVirtual(List<String> items) throws Exception {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            List<StructuredTaskScope.Subtask<String>> tasks = items.stream()
                .map(item -> scope.fork(() -> blockingOperation(item)))
                .toList();
            
            scope.join().throwIfFailed();
            return tasks.stream().map(StructuredTaskScope.Subtask::get).toList();
        }
        // Sem limite de concorrência! Cada virtual thread aguarda sem ocupar carrier
    }
    
    private String expensiveOperation(String input) throws Exception {
        Thread.sleep(100);
        return input.toUpperCase();
    }
    
    private String blockingOperation(String input) {
        // Simula chamada bloqueante ao banco ou API
        return input + "_processed";
    }
}
```

---

## 7. Benchmarks de Virtual Threads

```java
// VirtualThreadBenchmark.java

import org.openjdk.jmh.annotations.*;
import java.util.concurrent.*;
import java.util.concurrent.TimeUnit;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Warmup(iterations = 3, time = 10)
@Measurement(iterations = 5, time = 15)
@Fork(1)
public class VirtualThreadBenchmark {
    
    static final int CONCURRENCY = 10_000;
    static final int SLEEP_MS = 10;  // simula I/O de 10ms
    
    ExecutorService platformPool;
    ExecutorService virtualPool;
    
    @Setup
    public void setup() {
        platformPool = Executors.newFixedThreadPool(200);  // bounded pool
        virtualPool = Executors.newVirtualThreadPerTaskExecutor();
    }
    
    @TearDown
    public void teardown() {
        platformPool.shutdownNow();
        virtualPool.shutdownNow();
    }
    
    @Benchmark
    public long platformThreads() throws Exception {
        CountDownLatch latch = new CountDownLatch(CONCURRENCY);
        for (int i = 0; i < CONCURRENCY; i++) {
            platformPool.submit(() -> {
                try {
                    Thread.sleep(SLEEP_MS);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    latch.countDown();
                }
            });
        }
        latch.await();
        return CONCURRENCY;
    }
    
    @Benchmark
    public long virtualThreads() throws Exception {
        CountDownLatch latch = new CountDownLatch(CONCURRENCY);
        for (int i = 0; i < CONCURRENCY; i++) {
            virtualPool.submit(() -> {
                try {
                    Thread.sleep(SLEEP_MS);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    latch.countDown();
                }
            });
        }
        latch.await();
        return CONCURRENCY;
    }
    
    /*
    Resultados esperados (JDK 21, 8-core machine):
    
    Benchmark                          Mode  Score  Error  Units
    VirtualThreadBenchmark.platform    thrpt  487.3 ± 12.1  ops/s (limitado por pool de 200)
    VirtualThreadBenchmark.virtual     thrpt 8934.2 ± 45.3  ops/s (~18x mais throughput!)
    
    Com CONCURRENCY=10000 e SLEEP_MS=10:
    - Platform threads (pool 200): gargalo no pool, 200 threads ocupadas ao mesmo tempo
    - Virtual threads: todos os 10000 suspensos, apenas 8 carriers ativos
    - Virtual thread memory: 10000 × ~200 bytes = apenas 2MB para 10k "threads"!
    
    Scaling: com 100k concurrent requests:
    - Platform thread pool de 100k: 100k × ~1MB = 100GB de stack! Impossível
    - Virtual threads: ~20MB para os stacks, 8 carriers com ~1MB = <200MB total
    */
}
```

---

## 8. Laboratório Prático

### Lab 4.6.2: Diagnóstico e Eliminação de Pinning

```bash
# 1. Criar aplicação com pinning detectável
cat > PinningDemo.java << 'EOF'
import java.util.concurrent.*;
import java.net.http.*;
import java.net.URI;

public class PinningDemo {
    
    // Classe com synchronized que causa pinning
    static class PinnedService {
        private final HttpClient client = HttpClient.newHttpClient();
        
        public synchronized String fetch(String url) {
            // synchronized + I/O = PINNING!
            try {
                return client.send(HttpRequest.newBuilder(URI.create(url)).build(),
                    HttpResponse.BodyHandlers.ofString()).body();
            } catch (Exception e) {
                return "error";
            }
        }
    }
    
    // Versão corrigida com ReentrantLock
    static class FixedService {
        private final HttpClient client = HttpClient.newHttpClient();
        private final java.util.concurrent.locks.ReentrantLock lock = new java.util.concurrent.locks.ReentrantLock();
        
        public String fetch(String url) throws Exception {
            // Sem lock durante I/O → sem pinning
            return client.send(HttpRequest.newBuilder(URI.create(url)).build(),
                HttpResponse.BodyHandlers.ofString()).body();
        }
    }
    
    public static void main(String[] args) throws Exception {
        System.setProperty("jdk.tracePinnedThreads", "full");
        
        PinnedService pinned = new PinnedService();
        FixedService fixed = new FixedService();
        
        System.out.println("=== Teste com synchronized (pinning esperado) ===");
        runTest("pinned", () -> pinned.fetch("https://httpbin.org/delay/0.1"));
        
        System.out.println("\n=== Teste com ReentrantLock (sem pinning) ===");
        runTest("fixed", () -> fixed.fetch("https://httpbin.org/delay/0.1"));
    }
    
    static void runTest(String name, java.util.concurrent.Callable<String> task) throws Exception {
        int N = 100;
        long start = System.currentTimeMillis();
        
        List<Thread> threads = new ArrayList<>();
        for (int i = 0; i < N; i++) {
            Thread vt = Thread.ofVirtual().start(() -> {
                try { task.call(); } catch (Exception e) {}
            });
            threads.add(vt);
        }
        for (Thread t : threads) t.join();
        
        System.out.printf("%s: %d requests em %dms%n", 
            name, N, System.currentTimeMillis() - start);
    }
}
EOF

javac --enable-preview --release 21 PinningDemo.java
java --enable-preview -Djdk.tracePinnedThreads=full PinningDemo
# Observar: "Pinned carrier thread" no output do synchronized
# Comparar: tempo total com pinned vs fixed
```

---

## 9. Erros Comuns e Como Evitá-los

### 1. Thread-Local com virtual threads (não funciona como esperado)

**Problema:** `ThreadLocal` em virtual threads — como cada virtual thread pode rodar em carriers diferentes, ThreadLocals com estado de carrier são problemáticos.

**Solução:** `ScopedValue` (JEP 446, Java 21 preview) é o equivalente de ThreadLocal para virtual threads — imutável e scoped à tarefa.

### 2. Criar virtual threads sem nome para diagnóstico

**Problema:** `Thread.ofVirtual().start(task)` → thread sem nome → difícil de diagnosticar em thread dumps.

**Solução:** `Thread.ofVirtual().name("request-handler-", 1).start(task)` — nomes incrementais para diagnóstico.

### 3. Usar virtual threads para operações CPU-bound

**Problema:** 10.000 virtual threads em loop de CPU → 10.000 virtual threads competindo por 8 carriers → pior que 8 threads de plataforma direto.

**Solução:** Virtual threads são para I/O-bound. Para CPU-bound, usar platform thread pool de tamanho = # de CPUs.

### 4. Misturar Thread.sleep() e LockSupport.parkNanos() em virtual threads

**Problema:** `LockSupport.parkNanos(1_000_000)` (1ms) em virtual thread — pode ou não desmontar dependendo do threshold do scheduler.

**Solução:** Usar `Thread.sleep(Duration.ofMillis(1))` — sempre desmonta.

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Pinning é a causa mais comum de performance ruim com virtual threads — detectar com `jdk.tracePinnedThreads=full`
- Substituir `synchronized` por `ReentrantLock` elimina pinning — verificar bibliotecas de terceiros
- Virtual threads escalm para 100k+ concorrência com apenas MB de memória — plataforma threads escalam para ~10k com GB
- Structured Concurrency (JEP 453, Java 21 preview) é a forma idiomática de usar virtual threads para operações paralelas
- Para CPU-bound, usar platform thread pool; para I/O-bound, usar virtual threads

**Próximo módulo:** 4.6.3 — Project Panama: Foreign Functions e Performance Nativa cobrirá o novo mecanismo de interoperabilidade com código nativo, substituindo JNI com performance superior.
