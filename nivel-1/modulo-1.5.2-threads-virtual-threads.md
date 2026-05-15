# Módulo 1.5.2 — Threads, Thread Pools e Virtual Threads

> **Pré-requisitos:** Módulo 1.5.1 (JMM Foundations), Módulo 1.2.1 (Mapa da JVM)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

A maioria dos serviços Java usa o modelo **thread-per-request**: cada requisição ocupa uma thread durante toda sua execução — enquanto espera I/O de banco, resposta de API, ou leitura de disco, a thread existe mas não produz trabalho. Esse modelo tem um teto físico: cada thread de plataforma consome ~1 MB de stack, e o kernel suporta dezenas de milhares de threads antes de degradar em context switches.

Em março de 2023, uma plataforma de e-commerce viu o p99 do serviço de checkout saltar de 120 ms para 4.200 ms sob carga de Black Friday. O diagnóstico inicial apontou CPU alta — mas `top` mostrava apenas 40% de utilização. Um thread dump revelou 800 threads em `WAITING`, todas presas aguardando conexões de banco. O problema não era CPU: era **threading model impedance mismatch**. As 800 threads ocupavam ~800 MB apenas em stacks, e a maioria ficava bloqueada 95% do tempo.

### Por que isso importa

Threads são a unidade fundamental de paralelismo na JVM. Entender seu custo, ciclo de vida, e as diferenças entre threads de plataforma e Virtual Threads é essencial porque:

- Thread pools subdimensionados causam filas, latência alta e erros 503.
- Thread pools superdimensionados causam thrashing de context switch e OOM.
- Virtual Threads (GA no JDK 21) eliminam o teto de 1 MB/thread — mas introduzem novas armadilhas.
- O sizing incorreto de pools é a causa mais comum de regressões de performance em produção.

### Impacto real em produção

| Sintoma | Causa raiz provável |
|---|---|
| p99 alto com CPU baixa | Thread pool subdimensionado; threads bloqueadas em I/O |
| OOM com `java.lang.OutOfMemoryError: unable to create native thread` | Threads demais; -Xss muito alto |
| CPU alta com pouco throughput | Context switch thrashing; threads demais disputando cores |
| Virtual Threads sem melhoria após migração | Pinning por `synchronized` em biblioteca legada |
| ThreadLocal com leak de memória | Pool de objetos em ThreadLocal com Virtual Threads |

### Sintomas comuns

- Thread dump mostra centenas de threads em `WAITING (parking)` no mesmo stack frame.
- Métricas mostram `thread.pool.queue.size` crescendo indefinidamente sob carga.
- JFR mostra eventos `jdk.VirtualThreadPinned` frequentes.
- Heap dump mostra milhares de objetos pesados referenciados por `ThreadLocal` entries.

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**Thread de plataforma (OS thread):** entidade do kernel do sistema operacional que representa uma sequência de execução. Mapeamento 1:1 entre objeto `Thread` Java e thread do kernel (`pthread` no Linux). Tem stack dedicado alocado fora do heap Java (tamanho controlado por `-Xss`).

**Virtual Thread (Project Loom, JDK 21+):** thread Java gerenciada pela JVM, mapeada M:N para threads de plataforma chamadas **carrier threads**. Stack armazenada no heap Java como objetos GC-managed (`StackChunk`). Custo de criação ~100× menor que thread de plataforma.

**Carrier thread:** thread de plataforma do `ForkJoinPool` interno da JVM que executa Virtual Threads. Por padrão, uma por núcleo de CPU.

**Continuation:** mecanismo que permite suspender e retomar a execução de uma Virtual Thread. Quando uma VT bloqueia em I/O, sua stack é serializada como continuation no heap e a carrier fica livre.

**Thread pool (ThreadPoolExecutor):** gerenciador de um conjunto reutilizável de threads de plataforma. Evita o custo de criação/destruição de threads por requisição.

**Pinning:** estado em que uma Virtual Thread não pode ser desmontada da carrier mesmo bloqueada — ocorre dentro de blocos `synchronized` que bloqueiam (JDK ≤ 23) ou em chamadas JNI bloqueantes.

### Terminologia técnica

| Termo | Significado |
|---|---|
| `corePoolSize` | Mínimo de threads mantidas vivas mesmo ociosas |
| `maximumPoolSize` | Teto de threads simultâneas no pool |
| `keepAliveTime` | Tempo que threads acima de core ficam ociosas antes de terminar |
| `workQueue` | Fila de tarefas pendentes entre produtor e workers |
| `RejectedExecutionHandler` | Política quando fila cheia e pool no máximo |
| Context switch | Troca de thread em execução: salva/restaura estado de CPU |
| Mount/unmount | Associar/desassociar uma Virtual Thread de uma carrier |
| `StackChunk` | Objeto heap que armazena frames da stack de uma VT suspensa |
| `ScopedValue` | Alternativa ao `ThreadLocal` para Virtual Threads (JDK 21+) |

### Classificações importantes

**Por custo de criação:**

| Tipo | Tempo de criação | Memória (stack) | Gerenciado por |
|---|---|---|---|
| Thread de plataforma | ~50–100 µs | ~512 KB–1 MB | Kernel (OS) |
| Virtual Thread | ~0.5–2 µs | ~1–10 KB (inicial) | JVM / heap |
| Thread de pool (reuso) | ~0.5–1 µs | Já alocada | ThreadPoolExecutor |

**Por modelo de agendamento:**

| Modelo | Quem agenda | Exemplos |
|---|---|---|
| 1:1 (kernel threads) | Sistema operacional | Threads de plataforma Java |
| M:N (green threads) | Runtime da linguagem | Virtual Threads, goroutines Go |
| N:1 (cooperative) | Runtime single-threaded | Node.js event loop |

**Políticas de rejeição do ThreadPoolExecutor:**

| Política | Comportamento | Quando usar |
|---|---|---|
| `AbortPolicy` (default) | Lança `RejectedExecutionException` | Quando falha deve ser explícita |
| `CallerRunsPolicy` | Produtor executa a tarefa ele mesmo | Backpressure natural |
| `DiscardPolicy` | Descarta silenciosamente | Métricas não-críticas |
| `DiscardOldestPolicy` | Descarta a tarefa mais antiga da fila | Tarefas com validade temporal |

---

## 3. Base Teórica

### Lei de Little aplicada a thread pools

A Lei de Little (vista no módulo 1.1.3) tem aplicação direta em thread pools:

```
L = λ × W

L = número médio de requisições no sistema (threads ocupadas + fila)
λ = taxa de chegada (req/s)
W = tempo médio no sistema (latência média por requisição)

Exemplo:
  λ = 500 req/s
  W = 100ms = 0.1s
  L = 500 × 0.1 = 50 threads necessárias em média

Para suportar picos (×3):
  L_peak = 1500 × 0.1 = 150 threads
```

**Consequência prática:** o tamanho do pool deve ser calculado pela combinação de throughput esperado e latência média, não por uma regra de polegar.

### Fórmula de sizing de Goetz

Brian Goetz propõe em *Java Concurrency in Practice*:

```
N_threads = N_cpu × U_target × (1 + W/C)

N_cpu    = availableProcessors()
U_target = utilização desejada de CPU (0.0–1.0)
W        = tempo médio aguardando (I/O, lock, rede)
C        = tempo médio usando CPU

Exemplo (serviço REST com DB):
  N_cpu = 8 cores
  U_target = 0.80 (80%)
  W = 50ms (latência DB)
  C = 5ms (processamento Java)
  
  N = 8 × 0.80 × (1 + 50/5) = 8 × 0.80 × 11 = 70 threads
```

**Limitação crítica:** essa fórmula assume que o downstream (banco, API) suporta N_threads conexões simultâneas. Se o pool de conexões do banco tem 10 slots, o pool de threads upstream não deve exceder 10 sem backpressure explícita — o excedente apenas acumula na fila do banco.

### Lei de Amdahl e paralelismo de threads

A Lei de Amdahl define o speedup máximo de paralelização:

```
Speedup(N) = 1 / (S + (1-S)/N)

S = fração serial (não paralelizável)
N = número de threads/cores

Exemplo:
  S = 0.10 (10% do código é serial: inicialização, logging)
  N = 8 threads
  Speedup = 1 / (0.10 + 0.90/8) = 1 / 0.2125 ≈ 4.7×

  Mesmo com N → ∞:
  Speedup_max = 1/S = 1/0.10 = 10×
```

**Implicação para threads:** adicionar threads além de certo ponto não traz ganho — e adiciona overhead de sincronização e context switch. Para workloads I/O-bound, S é baixo (maior parte da "serialização" é espera), então Virtual Threads eliminam a barreira de S sem aumentar paralelismo de CPU.

### Teoria de filas: utilização e latência

A teoria M/M/c (chegadas Poisson, serviço exponencial, c servidores) prevê:

```
U = λ / (c × μ)     (utilização por servidor)

Onde μ = 1/W_service (taxa de serviço por thread)

Quando U → 1.0 (pool saturado):
  Latência de fila → ∞ (exponencialmente)

Regra prática:
  U < 0.70: latência de fila negligível
  U = 0.80: latência de fila = ~2× tempo de serviço
  U = 0.90: latência de fila = ~9× tempo de serviço
  U > 0.95: sistema instável sob variação normal de carga
```

**Conclusão:** manter pool com headroom de 30% é crítico para absorver bursts sem degradação exponencial de latência.

---

## 4. Funcionamento na JVM

### Criação de thread de plataforma

Quando você chama `new Thread(r).start()`:

1. JVM chama `pthread_create()` no Linux (ou `CreateThread()` no Windows).
2. Kernel aloca stack do kernel (~8–64 KB) e stack de usuário (~512 KB–1 MB, controlado por `-Xss`).
3. Thread entra no scheduler do kernel como entidade agendável.
4. Context switch tem custo de salvar/restaurar ~16 registradores de propósito geral + registradores FPU/SIMD.
5. Custo típico de context switch: 1–10 µs dependendo de CPU, pressão de cache, e carga do scheduler.

```
Memória por thread de plataforma:
  Stack Java (-Xss):   512 KB (default em JDK 11+)
  Stack kernel:        ~8–64 KB (não configurável)
  Thread metadata OS:  ~2–4 KB
  JVM Thread object:   ~300 bytes no heap
  ─────────────────────────────────────────
  Total estimado:      ~520 KB – 1.1 MB
```

### ThreadPoolExecutor: algoritmo interno de criação

```java
// Simplificação do algoritmo de submit():
if (workerCount < corePoolSize) {
    addWorker(command, true);   // cria nova thread, executa imediatamente
} else if (workQueue.offer(command)) {
    // enfileira; cria thread apenas se pool ficou vazio
    if (workerCount == 0) addWorker(null, false);
} else if (!addWorker(command, false)) {
    // fila cheia E não pode criar mais → rejeitar
    reject(command);
}
```

**Estados de worker threads:**
- `RUNNING`: executando tarefa — consome CPU.
- `WAITING` em `workQueue.take()`: idle, aguardando tarefa — não consome CPU mas existe no kernel.
- `TIMED_WAITING` em `workQueue.poll(keepAlive)`: idle com timeout — será terminada se não receber tarefa.

### Virtual Threads: mecanismo de continuation

Quando uma Virtual Thread faz uma operação bloqueante cooperativa (socket I/O via NIO, `LockSupport.park()`, `Thread.sleep()`):

```
1. VirtualThread.park() é chamado
2. JVM serializa a stack da VT como objetos StackChunk no heap
3. VT é desmontada da carrier (unmount)
4. Carrier fica livre para executar outra VT
5. Evento de I/O ocorre (Selector/epoll notifica)
6. VT é agendada de volta no ForkJoinPool do scheduler
7. VT é montada em qualquer carrier disponível (mount)
8. Stack é restaurada dos StackChunks
9. Execução continua do ponto exato de suspensão
```

```
ForkJoinPool (scheduler de VTs)
┌──────────────────────────────────────────────────┐
│  RunQueue: [VT-1, VT-7, VT-23, ...]              │
│                                                   │
│  Carrier-1 ────→ VT-4 (rodando)                  │
│  Carrier-2 ────→ VT-9 (rodando)                  │
│  Carrier-3 ────→ VT-15 (rodando)                 │
│  Carrier-4 ────→ idle                            │
│                                                   │
│  Heap: StackChunk[VT-1], StackChunk[VT-7], ...   │
│        (VTs suspensas esperando I/O)              │
└──────────────────────────────────────────────────┘
```

### Pinning: quando VTs não podem ser desmontadas

Uma VT fica **pinned** (presa na carrier) em dois cenários:

**1. Bloco `synchronized` bloqueante (JDK ≤ 23):**

A implementação de `synchronized` usa o monitor associado ao OS thread (carrier). Quando a VT bloqueia dentro de `synchronized`, ela não pode soltar a carrier sem soltar o monitor — que é do OS thread, não da VT.

```java
// JDK 21-23: causa pinning
public synchronized void method() {
    Thread.sleep(10);  // VT bloqueada + carrier presa
}

// JDK 24+ (JEP 491): synchronized reworked — não causa mais pinning
// Monitores agora associados à VT, não à carrier
```

**2. Código nativo (JNI) bloqueante:**

JNI não tem mecanismo de yield cooperativo. Qualquer chamada nativa que bloqueia mantém a carrier presa indefinidamente. Isso inclui drivers JDBC antigos com sockets nativos.

### HotSpot: otimizações de JIT para threads

O C2 JIT pode:
- **Eliminar locks desnecessários**: se análise de escape prova que um objeto não escapa da thread, `synchronized` é eliminado.
- **Lock coarsening**: mesclar vários `synchronized` consecutivos no mesmo monitor em um único lock maior.
- **Lock elision**: com `-XX:+EliminateLocks` (default on), remove locks provadamente não-compartilhados.
- **Biased locking** (JDK ≤ 14): otimizava para threads que obtêm o mesmo lock repetidamente. Removido no JDK 15+ (JEP 374) — overhead de revogação superava benefício com VTs.

---

## 5. Ferramentas e Instrumentação

### Thread dump: análise de estado

```bash
# Via jcmd (recomendado — suporta Virtual Threads):
jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json
jcmd <pid> Thread.dump_to_file -format=text /tmp/threads.txt

# Via jstack (clássico — Virtual Threads podem não aparecer completamente):
jstack <pid> > /tmp/threads.txt

# Contar threads por estado:
grep "java.lang.Thread.State:" /tmp/threads.txt | sort | uniq -c | sort -rn

# Output típico que indica problema de pool:
#  483 java.lang.Thread.State: WAITING (parking)   ← quase todas esperando
#   15 java.lang.Thread.State: RUNNABLE
#    2 java.lang.Thread.State: TIMED_WAITING
```

**Limitação:** `jstack` em aplicações com milhões de Virtual Threads pode demorar e gerar arquivo enorme. Use `-format=json` com `jcmd` para parsing programático.

### JFR: eventos de thread e Virtual Thread

```bash
# Recording com profile settings (inclui eventos de thread):
jcmd <pid> JFR.start name=threads settings=profile duration=60s filename=/tmp/threads.jfr

# Analisar pinning (o mais importante para VTs):
jfr print --events jdk.VirtualThreadPinned /tmp/threads.jfr

# Eventos relevantes:
# jdk.VirtualThreadStart      — VT iniciada
# jdk.VirtualThreadEnd        — VT terminada
# jdk.VirtualThreadPinned     — VT ficou pinned (stack trace incluído)
# jdk.VirtualThreadSubmitFailed — scheduler rejeitou nova VT
# jdk.JavaMonitorEnter        — contenção em synchronized
# jdk.JavaMonitorWait         — thread em wait()
```

**Flag para log de pinning sem JFR:**
```bash
-Djdk.tracePinnedThreads=full    # stack trace completo no stderr
-Djdk.tracePinnedThreads=short   # apenas localização (classe:linha)
```

### Métricas JMX para thread pools

```java
ThreadPoolExecutor pool = (ThreadPoolExecutor) executor;

// Métricas críticas para alertas:
int active     = pool.getActiveCount();      // threads executando agora
int queued     = pool.getQueue().size();     // tarefas na fila (alerta se cresce)
int poolSize   = pool.getPoolSize();         // threads atuais no pool
int maxSeen    = pool.getLargestPoolSize();  // high watermark histórico
long completed = pool.getCompletedTaskCount(); // total completadas

// Utilização calculada:
double utilization = (double) active / pool.getMaximumPoolSize();
// Alertar se utilization > 0.80 por mais de 30s
```

```java
// Registrar em Micrometer (Spring Boot Actuator):
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
Metrics.gauge("vt.active.tasks", activeTaskCounter); // contador próprio necessário
// newVirtualThreadPerTaskExecutor não expõe métricas de pool — instrumentar manualmente
```

### async-profiler: wall-clock profiling de threads bloqueadas

```bash
# Wall-clock profiling (inclui threads bloqueadas em I/O — essencial para diagnosticar onde threads passam o tempo):
./profiler.sh -e wall -t -d 30 -f wall.html <pid>

# Lock contention profiling:
./profiler.sh -e lock -d 30 -f locks.html <pid>

# Virtual Threads com async-profiler 3.0+:
./profiler.sh -e wall --vtid -d 30 -f vt-wall.html <pid>
# --vtid: mostra IDs de Virtual Threads em vez de carriers
```

**Interpretando wall-clock flamegraph:**
- Frames largos com `LockSupport.park` → threads bloqueadas em lock/I/O.
- Frames largos com `Object.wait` → threads em `wait()`.
- Se a maioria das threads está em estado de bloqueio → considerar Virtual Threads.

---

## 6. Metodologia Prática

### Processo de diagnóstico de problema de threading

```
1. OBSERVAR sintoma
   ├── Latência alta com CPU baixa → threads bloqueadas
   ├── OOM "unable to create native thread" → threads demais
   ├── CPU alta com throughput baixo → context switch thrashing
   └── VTs sem melhoria → verificar pinning

2. COLETAR evidências
   ├── Thread dump: distribuição de estados
   ├── JFR 60s: eventos de monitor + VirtualThreadPinned
   └── async-profiler wall-clock: onde threads passam o tempo

3. IDENTIFICAR bottleneck
   ├── Pool subdimensionado → aumentar pool ou migrar para VTs
   ├── Pinning frequente → substituir synchronized por ReentrantLock
   ├── ThreadLocal leak → remover ou converter para ScopedValue
   └── Fila unbounded → adicionar limite + política de rejeição

4. CORRIGIR com medição
   ├── Antes: medir p50/p99/p999 + thread pool metrics
   ├── Aplicar fix
   └── Depois: confirmar melhoria com mesmo benchmark

5. VALIDAR em produção
   └── Monitorar por 30min após deploy com métricas de pool + latência
```

### Fluxo de decisão: qual modelo de threading usar

```
Qual é o perfil do workload?
│
├─ I/O-bound (>80% do tempo em espera de I/O)
│   └─ Virtual Threads (newVirtualThreadPerTaskExecutor)
│       └─ Verificar: biblioteca faz pinning? → substituir synchronized
│
├─ CPU-bound (>80% do tempo em processamento)
│   └─ ThreadPoolExecutor com N = availableProcessors()
│       └─ Ou ForkJoinPool.commonPool() para tasks independentes
│
├─ Misto (I/O + CPU significativos)
│   └─ Virtual Threads para I/O + CompletableFuture com pool CPU para compute
│
└─ Streaming / long-running (tasks que duram minutos)
    └─ Platform threads com pool fixo pequeno
        └─ VTs têm overhead de mount/unmount em loops tight sem yield
```

### Configuração recomendada para serviços REST (JDK 21+)

```java
// Spring Boot 3.2+ (mais simples):
// application.properties:
spring.threads.virtual.enabled=true
// Configura automaticamente Tomcat/Jetty/Undertow para usar VTs

// Manual (qualquer framework):
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

// Limitar concorrência máxima (sem limitar com pool size):
Semaphore concurrencyLimit = new Semaphore(500);
executor.submit(() -> {
    concurrencyLimit.acquire();
    try {
        handleRequest(req);
    } finally {
        concurrencyLimit.release();
    }
});

// Thread factory com nome para debugging:
ThreadFactory factory = Thread.ofVirtual()
    .name("request-handler-", 0)  // nomes: request-handler-0, request-handler-1, ...
    .factory();
ExecutorService executor = Executors.newThreadPerTaskExecutor(factory);
```

### Sizing de pool para migração de VTs

Ao migrar de thread pool para Virtual Threads, o bottleneck muda:

```
ANTES (threads de plataforma):
  Bottleneck: número de threads → limita concorrência
  Fix: aumentar pool

DEPOIS (Virtual Threads):
  Bottleneck: recurso downstream (DB connections, semáforos)
  Fix: dimensionar HikariCP, semáforos, rate limiters

Regra: pool de conexões do banco deve ser aumentado
       proporcionalmente ao aumento de concorrência.
       HikariCP default: maximumPoolSize=10 (geralmente insuficiente com VTs)
```

---

## 7. Hands-on / Laboratório

### Setup

```bash
# Requisitos: JDK 21+
java -version

cd lab-1.5.2
mvn clean package -q
```

### Cenário 1: I/O-bound — platform threads vs Virtual Threads

```java
// ❌ PROBLEMÁTICO: pool fixo de plataforma satura sob carga I/O
public class PlatformPoolDemo {
    public static void main(String[] args) throws Exception {
        int CONCURRENT_TASKS = 1000;
        int IO_MS = 50; // simula DB query

        ExecutorService pool = new ThreadPoolExecutor(
            50, 50, 60, TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(CONCURRENT_TASKS)
        );

        long start = System.currentTimeMillis();
        CountDownLatch latch = new CountDownLatch(CONCURRENT_TASKS);

        for (int i = 0; i < CONCURRENT_TASKS; i++) {
            pool.submit(() -> {
                try {
                    Thread.sleep(IO_MS); // simula I/O — thread bloqueada mas ocupada
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    latch.countDown();
                }
            });
        }

        latch.await();
        long elapsed = System.currentTimeMillis() - start;
        System.out.printf("[Platform 50 threads] %d tasks em %dms (esperado com VT: ~%dms)%n",
            CONCURRENT_TASKS, elapsed, IO_MS + 50);
        pool.shutdown();
    }
}
// Resultado esperado: ~1000ms (1000 tasks / 50 threads × 50ms cada)
// Threads bloqueadas desperdiçam capacidade de processamento
```

```java
// ✅ CORRETO: Virtual Threads — cada task tem sua própria VT
public class VirtualThreadDemo {
    public static void main(String[] args) throws Exception {
        int CONCURRENT_TASKS = 1000;
        int IO_MS = 50;

        long start = System.currentTimeMillis();
        CountDownLatch latch = new CountDownLatch(CONCURRENT_TASKS);

        try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < CONCURRENT_TASKS; i++) {
                exec.submit(() -> {
                    try {
                        Thread.sleep(IO_MS); // VT cede carrier — não bloqueia nada
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally {
                        latch.countDown();
                    }
                });
            }
        }

        latch.await();
        long elapsed = System.currentTimeMillis() - start;
        System.out.printf("[Virtual Threads] %d tasks em %dms%n",
            CONCURRENT_TASKS, elapsed);
    }
}
// Resultado esperado: ~55ms (todas as 1000 tasks executam "em paralelo")
```

### Cenário 2: Pinning por synchronized

```java
// ❌ PROBLEMÁTICO: synchronized + I/O = pinning de carrier
public class PinningDemo {
    static class LegacyService {
        public synchronized String fetchData() throws InterruptedException {
            Thread.sleep(10); // I/O dentro de synchronized = pinning no JDK 21-23
            return "data";
        }
    }

    // ✅ CORRETO: ReentrantLock permite unmount durante bloqueio
    static class ModernService {
        private final ReentrantLock lock = new ReentrantLock();

        public String fetchData() throws InterruptedException {
            lock.lock();
            try {
                Thread.sleep(10); // VT cede carrier livremente
                return "data";
            } finally {
                lock.unlock();
            }
        }
    }

    public static void main(String[] args) throws Exception {
        int TASKS = 200;

        // Legacy (pinning):
        LegacyService legacy = new LegacyService();
        long t1 = System.currentTimeMillis();
        try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
            var futures = IntStream.range(0, TASKS)
                .mapToObj(i -> exec.submit(() -> legacy.fetchData()))
                .toList();
            for (var f : futures) f.get();
        }
        System.out.printf("[LegacyService - synchronized] %dms%n",
            System.currentTimeMillis() - t1);

        // Modern (sem pinning):
        ModernService modern = new ModernService();
        long t2 = System.currentTimeMillis();
        try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
            var futures = IntStream.range(0, TASKS)
                .mapToObj(i -> exec.submit(() -> modern.fetchData()))
                .toList();
            for (var f : futures) f.get();
        }
        System.out.printf("[ModernService - ReentrantLock] %dms%n",
            System.currentTimeMillis() - t2);
    }
}
```

### Análise comparativa

```
CENÁRIO 1 — 1000 tasks com I/O de 50ms:
┌──────────────────────────────────────────────────────┐
│ Modelo                    │ Tempo total │ Observação  │
├───────────────────────────┼─────────────┼─────────────┤
│ Platform (50 threads)     │ ~1000ms     │ Fila satura │
│ Platform (1000 threads)   │ ~55ms       │ OOM em prod │
│ Virtual Threads           │ ~55ms       │ Ideal        │
└──────────────────────────────────────────────────────┘

CENÁRIO 2 — 200 tasks com I/O de 10ms dentro de lock:
┌──────────────────────────────────────────────────────┐
│ Implementação             │ Tempo total │ Observação  │
├───────────────────────────┼─────────────┼─────────────┤
│ synchronized (JDK 21)     │ ~400ms      │ Pinning     │
│ ReentrantLock             │ ~15ms       │ Sem pinning │
│ synchronized (JDK 24+)    │ ~15ms       │ JEP 491 fix │
└──────────────────────────────────────────────────────┘
```

### Executar

```bash
java -cp target/lab.jar lab.PlatformPoolDemo
java -cp target/lab.jar lab.VirtualThreadDemo

# Com log de pinning:
java -Djdk.tracePinnedThreads=full \
     -cp target/lab.jar lab.PinningDemo
```

### Critério de sucesso

- `VirtualThreadDemo` completa em < 100ms (todos os 50ms de I/O sobrepõem).
- `PlatformPoolDemo` completa em ~1000ms (pool de 50 threads é o bottleneck).
- `PinningDemo` com `LegacyService` emite warnings `VirtualThreadPinned` no stderr e demora ≥ 3× mais que `ModernService`.

---

## 8. Casos Reais

### Caso 1 — "400 → 100.000 req/s com uma linha de código"

**Sistema:** API de pagamentos. Java 17 → 21. Tomcat. Spring Boot 2.7 → 3.2.

**Antes:**
- 200 threads de plataforma × ~1 MB = 200 MB só em stacks.
- Pico de carga: fila do Tomcat saturava em ~150 requisições concorrentes.
- Latência p99: 3.200 ms — filas dentro de filas.
- Erros 503 frequentes durante picos de PIX (cenário de alto volume súbito).

**Mudança aplicada:**
```properties
# application.properties — única mudança:
spring.threads.virtual.enabled=true
```

**Depois:**
- Stacks de VTs: ~5–10 KB por continuation ativa (GC-managed).
- 100.000 requisições concorrentes sem degradação.
- Latência p99: 87 ms (redução de 97%).
- Zero erros 503 nos primeiros 30 dias.

**Armadilha encontrada:** HikariCP estava com `maximumPoolSize=10` (default). Com VTs, todas as requisições competiam pelos mesmos 10 slots de conexão — banco virou o novo gargalo. Após aumentar para 50 (capacidade do banco), p99 caiu para 31 ms.

**Lição:** migrar para VTs expõe o bottleneck real. Sempre auditar pool de conexões após migração.

---

### Caso 2 — "Virtual Threads sem melhoria: pinning silencioso"

**Sistema:** serviço de recomendação. Java 21. Driver JDBC proprietário da empresa (legado, 2015).

**Sintoma:** após migração para `newVirtualThreadPerTaskExecutor`, latência p99 não melhorou. CPU de carriers estava alta mesmo com requisições supostamente em I/O.

**Diagnóstico:**
```bash
java -Djdk.tracePinnedThreads=full -jar app.jar 2>&1 | grep "pinned" | head -5
# Thread[#23,ForkJoinPool-1-worker-1,5,CarrierThreads]
#   com.acme.jdbc.SocketConnection.read(SocketConnection.java:134) <-- synchronized
#   com.acme.jdbc.ResultSet.next(ResultSet.java:89)
```

Cada `ResultSet.next()` chamava código `synchronized` que fazia leitura de socket — causando pinning em todas as queries.

**Solução:** substituir driver JDBC proprietário por PostgreSQL JDBC 42.7+ (reworked para `ReentrantLock` em 2023). Resultado: p99 caiu de 2.100 ms para 110 ms após substituição do driver.

**Lição:** antes de migrar para VTs, auditar todos os drivers e bibliotecas de I/O com `-Djdk.tracePinnedThreads=full` em ambiente de teste de carga.

---

## 9. Anti-patterns

### Anti-pattern 1 — ThreadLocal com objetos pesados em Virtual Threads

```java
// ❌ Pool de conexões via ThreadLocal — devastador com VTs:
private static final ThreadLocal<Connection> connLocal =
    ThreadLocal.withInitial(() -> createConnection());

// Com 1 milhão de VTs: 1 milhão de Connection objects alocados
// DB provavelmente suporta 100–500 conexões máximas → maioria falha na criação

// ✅ Correto: semáforo para limitar conexões, pool explícito:
private static final Semaphore dbSemaphore = new Semaphore(poolSize);
// Ou: usar HikariCP normalmente — pools de conexão são compatíveis com VTs
```

---

### Anti-pattern 2 — synchronized + I/O em código compartilhado com VTs (JDK 21-23)

```java
// ❌ Causa pinning — carrier bloqueada durante I/O:
public class FileCache {
    private final Map<String, byte[]> cache = new HashMap<>();

    public synchronized byte[] load(String path) throws IOException {
        return cache.computeIfAbsent(path, p -> Files.readAllBytes(Path.of(p)));
        // Files.readAllBytes faz I/O de disco DENTRO de synchronized = pinning
    }
}

// ✅ Correto: separar lock do I/O:
public class FileCache {
    private final Map<String, byte[]> cache = new ConcurrentHashMap<>();
    private final ReentrantLock lock = new ReentrantLock();

    public byte[] load(String path) throws IOException {
        byte[] cached = cache.get(path);
        if (cached != null) return cached;

        // I/O FORA do lock:
        byte[] data = Files.readAllBytes(Path.of(path));

        // Lock apenas para atualização do mapa (sem I/O):
        lock.lock();
        try {
            return cache.computeIfAbsent(path, p -> data);
        } finally {
            lock.unlock();
        }
    }
}
```

---

### Anti-pattern 3 — Fila unbounded em ThreadPoolExecutor

```java
// ❌ OOM silencioso: Executors.newFixedThreadPool usa LinkedBlockingQueue sem limite
ExecutorService bad = Executors.newFixedThreadPool(10);
// Produtor muito rápido + consumers lentos = fila cresce até OOM

// ✅ Correto: fila limitada com política de backpressure explícita:
ThreadPoolExecutor good = new ThreadPoolExecutor(
    10, 10,
    60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(1000),            // teto explícito
    new ThreadPoolExecutor.CallerRunsPolicy()  // produtor executa se fila cheia
);
```

---

### Anti-pattern 4 — Virtual Threads para CPU-bound

```java
// ❌ VTs para processamento pesado de CPU:
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        exec.submit(() -> heavyCPUComputation()); // nunca cede carrier — mesmo que thread de plataforma
    }
}
// Resultado: 1M VTs todas em execução contínua, N carriers (N = cores)
// Overhead de mount/unmount sem benefício — idêntico ao pool fixo de N threads

// ✅ Correto para CPU-bound:
ForkJoinPool.commonPool().submit(() -> heavyCPUComputation());
// Ou:
ExecutorService cpuPool = Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors());
```

---

### Anti-pattern 5 — Criar thread para cada tarefa sem pool

```java
// ❌ Threads de plataforma criadas por tarefa — custo de 50-100µs cada:
for (Request req : requests) {
    new Thread(() -> handle(req)).start(); // pthread_create por tarefa
}

// ✅ Correto: reusar threads via pool (plataforma) ou criar VTs (muito mais barato):
// Opção A: pool de plataforma
ExecutorService pool = Executors.newFixedThreadPool(50);
for (Request req : requests) pool.submit(() -> handle(req));

// Opção B: Virtual Thread por tarefa (custo de criação ~0.5µs)
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Request req : requests) exec.submit(() -> handle(req));
}
```

---

### Anti-pattern 6 — Não configurar nome de threads para debugging

```java
// ❌ Threads sem nome — thread dump inútil:
ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor();
// Threads aparecem como: "virtual-1", "virtual-2", ...

// ✅ Correto: factory com nome contextual:
ThreadFactory factory = Thread.ofVirtual()
    .name("checkout-handler-", 0)
    .factory();
ExecutorService exec = Executors.newThreadPerTaskExecutor(factory);
// Thread dump: "checkout-handler-0", "checkout-handler-1", ...
// Imediatamente identificável de qual serviço vem a thread
```

---

## 10. Checklist Operacional

### Antes de ir para produção

- [ ] Calculado N_threads com fórmula de Goetz ou Lei de Little para o workload real?
- [ ] Thread pool tem fila limitada (`ArrayBlockingQueue`) com política de rejeição explícita?
- [ ] Monitoramento de `pool.getQueue().size()` e `pool.getActiveCount()` configurado com alertas?
- [ ] Se usando Virtual Threads: testou com `-Djdk.tracePinnedThreads=full` sob carga real?
- [ ] Todos os drivers JDBC/AMQP/HTTP auditados para compatibilidade com VTs (sem pinning)?
- [ ] `ThreadLocal` com objetos pesados removidos ou substituídos por `ScopedValue`?
- [ ] Pool de conexões do banco (HikariCP) redimensionado para suportar concorrência de VTs?
- [ ] Threads de plataforma têm `-Xss` dimensionado adequadamente (não aumentar sem necessidade)?
- [ ] Thread factory com nomes descritivos configurada para facilitar debugging?
- [ ] Testes de carga validaram headroom de ≥ 30% na utilização do pool?

### Durante incidente de threading

- [ ] Thread dump coletado com `jcmd <pid> Thread.dump_to_file`?
- [ ] Distribuição de estados analisada (RUNNING vs WAITING vs BLOCKED)?
- [ ] JFR recording coletado com eventos de monitor (60s mínimo)?
- [ ] async-profiler wall-clock executado para identificar onde threads passam o tempo?
- [ ] Métricas de pool (`activeCount`, `queueSize`) comparadas com baseline?
- [ ] Verificado se pool downstream (banco, API externa) é o bottleneck real?
- [ ] Para VTs: verificado `jdk.VirtualThreadPinned` no JFR?

---

## 11. Deep Dive — Nível Expert

### ForkJoinPool como scheduler de Virtual Threads

O scheduler de VTs não é o `ForkJoinPool.commonPool()` — é um pool dedicado, configurável via propriedades de sistema:

```bash
# Tamanho do pool de carriers (default: availableProcessors()):
-Djdk.virtualThreadScheduler.parallelism=16

# Máximo de carriers extras criados sob alta carga (default: 256):
-Djdk.virtualThreadScheduler.maxPoolSize=512

# Tamanho do pool de continuations (buffer interno):
-Djdk.virtualThreadScheduler.minRunnable=1
```

O scheduler usa **work-stealing**: cada carrier tem sua própria deque de VTs. Quando uma carrier fica ociosa, ela "rouba" VTs da deque de outra carrier — maximizando utilização de CPU sem sincronização centralizada.

### StructuredConcurrency: o futuro de concorrência estruturada

JEP 453 (preview JDK 21, GA JDK 25+) introduz `StructuredTaskScope` para tornar concorrência tão estruturada quanto código sequencial:

```java
// Padrão: "falhar rápido" — cancela tudo se qualquer subtask falhar
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<String> user    = scope.fork(() -> fetchUser(userId));
    Subtask<Order>  order   = scope.fork(() -> fetchOrder(orderId));
    Subtask<Stock>  stock   = scope.fork(() -> fetchStock(itemId));

    scope.join();           // aguarda todas
    scope.throwIfFailed();  // propaga exceção se alguma falhou

    // Todas completaram com sucesso:
    return buildResponse(user.get(), order.get(), stock.get());
}
// Garantia estrutural: ao sair do try, todas as subtasks estão finalizadas
// (sucesso, falha, ou canceladas) — sem threads escapando do escopo

// Alternativa: "primeiro que ganhar" — usa o resultado da subtask mais rápida
try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {
    scope.fork(() -> fetchFromPrimaryDB());
    scope.fork(() -> fetchFromReplicaDB());

    scope.join();
    return scope.result(); // retorna o primeiro que completou
}
```

**Por que importa:** elimina vazamentos de threads em código concorrente — problema endêmico com `CompletableFuture` e `ExecutorService` sem try-with-resources.

### ScopedValue: ThreadLocal para o mundo de Virtual Threads

```java
// ThreadLocal: mutable, herança acidental, vaza entre tasks reusadas
private static final ThreadLocal<User> CURRENT_USER = new ThreadLocal<>();

// ScopedValue (JDK 21 preview, JDK 23+ stable — JEP 481):
private static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();

// Uso: binding léxico explícito — só existe dentro do bloco
ScopedValue.where(CURRENT_USER, user).run(() -> {
    processOrder();    // pode ler CURRENT_USER.get() aqui
    sendNotification(); // e aqui
    // fora deste bloco: CURRENT_USER.get() lança NoSuchElementException
});

// ScopedValue é imutável dentro do escopo (sem set() acidental)
// Herança para subtasks é explícita e controlada por StructuredTaskScope
```

### Custo de mount/unmount de Virtual Threads

Cada mount/unmount envolve:
1. Copiar frames da stack entre heap e stack da carrier (~microsegundos para stacks pequenas).
2. Atualizar ponteiros internos da JVM.
3. Rescheduling no ForkJoinPool.

Custo estimado: ~1–5 µs por mount/unmount. Para tarefas que duram < 10 µs (CPU-bound tight loops), esse overhead torna VTs ineficientes.

**Regra de ouro:** VTs são benéficas quando o tempo de bloqueio >> tempo de mount/unmount. Para I/O de dezenas de milissegundos, o overhead é < 0.01% — invisível.

### Continuations e GC: impacto de stacks de VT

Stacks de VTs suspensas são objetos heap comuns — sujeitos a GC. Isso tem implicações:

```
Impacto positivo:
  - Stacks não utilizadas são coletadas automaticamente
  - Sem fragmentação de memória nativa (ao contrário de -Xss)
  - GC compacta StackChunks junto com o heap

Impacto negativo:
  - Pausas de GC podem ocorrer durante mount (GC pode precisar mover StackChunks)
  - Com G1GC e muitas VTs suspensas, Young GC pode ser mais frequente
  - Monitorar GC logs após migração: procurar aumento em Young GC pause frequency
```

### Integração com frameworks: compatibilidade em JDK 21

| Componente | Compatível com VTs? | Observação |
|---|---|---|
| Tomcat 10.1+ | Sim | `spring.threads.virtual.enabled=true` |
| Jetty 12+ | Sim | `VirtualThreadPool` disponível |
| Undertow (WildFly 30+) | Sim | Configuração manual necessária |
| HikariCP 5.0+ | Sim | Pool de conexões funciona normalmente |
| PostgreSQL JDBC 42.7+ | Sim | Sem pinning |
| MySQL Connector/J 8.2+ | Sim | Reescrito para VTs |
| R2DBC | Sim | Reativo — não precisa de VTs, mas compatível |
| Spring WebFlux | Parcial | Reativo funciona; misturar com VTs é desnecessário |
| Kafka Clients 3.6+ | Sim | Compatível |

---

## 12. Exercícios

### Básico

**B1 — Cálculo de pool:**
Um serviço tem 4 cores de CPU, deseja 80% de utilização, latência média de DB de 80ms, e tempo de CPU por requisição de 8ms. Calcule o tamanho do pool recomendado usando a fórmula de Goetz. Qual a utilização esperada do pool se a taxa de chegada for 100 req/s e cada requisição demorar 88ms?

*Resposta esperada:* N = 4 × 0.8 × (1 + 80/8) = 4 × 0.8 × 11 = 35 threads. Com Lei de Little: L = 100 × 0.088 = 8.8 threads médias — pool de 35 tem muita folga. Revisar: talvez 15–20 seja suficiente com headroom.

---

**B2 — Identificar problema de threading:**
Qual o problema neste código e como corrigi-lo?

```java
ExecutorService executor = Executors.newFixedThreadPool(10);
for (int i = 0; i < 1_000_000; i++) {
    executor.submit(() -> processItem(i));
}
```

*Resposta esperada:* Dois problemas: (1) `LinkedBlockingQueue` sem limite — com 1M de itens e 10 threads lentas, a fila pode crescer até OOM. (2) `i` não é efetivamente final — erro de compilação ao capturar em lambda. Fix: `final int item = i;`, fila limitada com `CallerRunsPolicy`.

---

**B3 — Virtual Threads vs platform threads:**
Liste 3 cenários onde Virtual Threads trazem benefício e 2 onde não trazem. Justifique cada um.

---

### Intermediário

**I1 — Diagnóstico de thread dump:**
Dado um thread dump com 200 threads em `WAITING (parking)` em `HikariPool.getConnection()`, qual é o problema e quais são os passos para diagnosticar e resolver?

*Resposta esperada:* Pool de HikariCP esgotado — threads aguardam connection livre. Passos: (1) verificar `pool.getActiveCount()` vs `maximumPoolSize`; (2) se pool 100% ocupado, verificar por que connections não são liberadas (leak? timeout curto?); (3) checar `leakDetectionThreshold`; (4) aumentar `maximumPoolSize` ou reduzir tempo de connection (query lenta?).

---

**I2 — Migração para Virtual Threads:**
Você tem este código que roda bem com threads de plataforma mas ficou mais lento com Virtual Threads:

```java
class SessionManager {
    private static final ThreadLocal<Session> session =
        ThreadLocal.withInitial(() -> new Session(createDBConnection()));

    public void handle(Request req) {
        session.get().execute(req.query());
    }
}
```

Identifique os dois problemas e reescreva corretamente para Virtual Threads.

*Resposta esperada:* (1) ThreadLocal cria 1 Session (com DB connection) por VT — com 10K VTs simultâneas, 10K connections. (2) Sessions não são fechadas (leak). Fix: remover ThreadLocal, passar connection como parâmetro ou usar HikariCP com `try-with-resources` por request.

---

### Avançado

**A1 — Benchmark de threading:**
Implemente um benchmark JMH comparando: (a) `ThreadPoolExecutor` com 50 threads, (b) `newVirtualThreadPerTaskExecutor`, e (c) `newVirtualThreadPerTaskExecutor` com pinning intencional (usando `synchronized` + sleep). Use 500 tasks com I/O simulado de 20ms. Analise os resultados e explique os números obtidos.

---

**A2 — StructuredConcurrency:**
Implemente um serviço de produto que busca em paralelo: preço (API externa, 50ms), estoque (DB, 30ms), e avaliações (cache, 5ms). Use `StructuredTaskScope.ShutdownOnFailure()`. O serviço deve: (a) completar em ~50ms em vez de 85ms, (b) cancelar as outras subtasks se qualquer uma falhar, (c) ter timeout de 200ms no total.

---

**A3 — Diagnóstico end-to-end:**
Um serviço Spring Boot 3.2 com `spring.threads.virtual.enabled=true` não melhorou após migração. JFR mostra `jdk.VirtualThreadPinned` frequente. async-profiler wall-clock mostra tempo em `redis.clients.jedis.Connection.readWithCheckingBroken()`.

Descreva o processo completo de diagnóstico e resolução, incluindo: como confirmar o pinning, como identificar a versão problemática do Jedis, qual versão corrigiu o problema (Jedis 3.x vs 4.x), e o que fazer se atualizar a biblioteca não for possível.

*Resposta esperada:* Jedis 3.x usa `synchronized` em operações de socket. Fix: migrar para Jedis 4.x ou Lettuce (reativo, sem pinning). Se impossível: usar `VirtualThreadPinningThreadFactory` (workaround) ou manter um pool de plataforma separado para operações Jedis.

---

## 13. Resumo Executivo

- **Thread de plataforma custa ~1 MB de stack e 50–100 µs para criar** — o teto de threads no sistema é uma restrição física real, não uma escolha de design.
- **Virtual Threads custam ~1–10 KB e ~1 µs para criar** — o teto prático é a memória do heap, que o GC gerencia automaticamente.
- **VTs são ideais para workloads I/O-bound** — enquanto a VT espera I/O, a carrier executa outra VT; sem bloqueio de OS thread.
- **VTs não ajudam em workloads CPU-bound** — sem I/O, a VT nunca cede a carrier; comportamento idêntico a thread de plataforma.
- **Pinning é o principal problema de migração para VTs** — ocorre com `synchronized` + I/O em JDK ≤ 23; corrigido no JDK 24 (JEP 491).
- **ThreadLocal é um anti-pattern com VTs** — com milhões de VTs, objetos em ThreadLocal causam OOM e esgotam recursos downstream. Use `ScopedValue`.
- **O bottleneck muda após migração** — de threads para recurso downstream (conexões de banco, semáforos). Redimensionar HikariCP é obrigatório.
- **Lei de Little dimensiona pools** — N_threads = λ × W; fórmula de Goetz adiciona headroom de CPU. Manter utilização < 70–80%.
- **Filas ilimitadas causam OOM** — `Executors.newFixedThreadPool()` usa `LinkedBlockingQueue` sem limite; sempre usar `ArrayBlockingQueue` com `CallerRunsPolicy`.
- **Thread names salvam tempo de debugging** — configure `Thread.ofVirtual().name("prefixo-", 0).factory()` em todos os pools e executors.

---

## 14. Próximo Módulo

Este módulo completou o Pilar 5 do Nível 1: você agora entende o Java Memory Model (1.5.1) e como threads funcionam — de plataforma a Virtual Threads (1.5.2). Sabe dimensionar pools, identificar pinning, evitar ThreadLocal com VTs, e migrar serviços I/O-bound para o novo modelo de concorrência do JDK 21.

O **Módulo 1.6.1 — JFR e async-profiler: Introdução** abre o Pilar 6 — Observabilidade. Você aprenderá a usar as duas ferramentas fundamentais de profiling da JVM: Java Flight Recorder (baixo overhead, sempre-ligado, ideal para produção) e async-profiler (CPU/memory/wall-clock profiling com resolução de microssegundos). Os conceitos de concorrência deste módulo se tornam concretos quando você vê, em um flame graph, exatamente quais threads estão bloqueadas em I/O, onde o pinning ocorre, e quanto tempo cada Virtual Thread passa em cada fase de execução.

---

*Fontes canônicas:*

| Fonte | Por que ler |
|---|---|
| JEP 444 — Virtual Threads (GA JDK 21) | Especificação completa com decisões de design |
| JEP 491 — Synchronize Virtual Threads without Pinning (JDK 24) | Corrige o principal problema de migração |
| JEP 453 — Structured Concurrency (preview) | Futuro de concorrência estruturada |
| Ron Pressler — "Virtual Threads: New Foundations for High-Scale Java Applications" (JVMLS 2022) | Explicação do autor do Project Loom |
| Brian Goetz — *Java Concurrency in Practice*, Cap. 8 | Sizing de thread pools, fórmulas, trade-offs |
| Heinz Kabutz — JavaSpecialists Newsletter #290 | Deep-dive de pinning com exemplos práticos |
