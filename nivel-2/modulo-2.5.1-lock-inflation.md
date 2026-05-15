# Módulo 2.5.1 — Lock Inflation: Do Thin Lock ao Monitor Pesado

> **Pré-requisitos:** módulos 1.5.1 (JMM Foundations), 1.5.2 (Threads e Virtual Threads)
> **Tempo estimado:** 5 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um serviço de agregação de métricas processava 500.000 eventos/segundo com 32 threads. CPU estava em 80%. A equipe adicionou 64 threads esperando dobrar o throughput. O throughput aumentou apenas 15%, e a CPU subiu para 95%.

O profiling com async-profiler mostrou:

```
50.2%  java.util.concurrent.locks.AbstractQueuedSynchronizer.parkAndCheckInterrupt
22.1%  sun.misc.Unsafe.park
 8.3%  java.lang.Object.wait
```

Mais de 80% do CPU estava em threads bloqueadas em locks! A adição de threads havia aumentado a contenção em locks compartilhados, não o throughput.

A investigação revelou que um `HashMap<String, Counter>` compartilhado entre todas as 64 threads era protegido por um único `synchronized` block. Com 32 threads, o lock passava a maior parte do tempo desbloqueado. Com 64 threads, as threads esperavam em média 2× mais tempo pelo lock.

A solução: dividir o mapa em 64 shards, cada um com seu próprio lock (`ConcurrentHashMap` ou sharding manual). Contenção caiu para quase zero. Throughput: 480.000 eventos/segundo com 64 threads (99% de eficiência vs 15% anterior).

Para entender e resolver problemas de lock, é necessário entender como a JVM implementa locking internamente — do lock mais leve ao mais pesado.

> 📚 **Fonte primária:** David Dice — "Polite Synchronization in the Presence of Biased Locking" (2006); JEP 374 (Deprecate and Disable Biased Locking); OpenJDK source `hotspot/src/share/vm/runtime/synchronizer.cpp`.

---

## 2. Modelo mental

### 2.1 A hierarquia de locks no HotSpot (JDK 21)

O HotSpot implementa múltiplos estados de lock, do mais leve ao mais pesado:

```
Estado 1: Unlocked (sem lock)
  → Mark word: hash code + age bits + 01 (unlocked tag)
  → Custo de aquisição: ~0 (já está desbloqueado)

Estado 2: Thin Lock (lightweight lock) — JDK 21 padrão
  → Mark word: ponteiro para stack frame do thread que tem o lock + 00 (locked tag)
  → Custo de aquisição: CAS atômico no mark word
  → Custo: ~3-8 ciclos de CPU

Estado 3: Inflated (heavyweight monitor)
  → Mark word: ponteiro para ObjectMonitor
  → ObjectMonitor tem wait set, entry list, owner, etc.
  → Custo de aquisição: pode envolver OS kernel (futex/park)
  → Custo: microsegundos a milissegundos se há contenção
```

> 🚧 **Específico de versão:** Biased Locking foi o "Estado 2" em JDK < 15, eliminando o CAS para casos sem contenção. Foi removido no JDK 18 (JEP 374). Em JDK 21, o único "estado leve" é o Thin Lock.

### 2.2 O Mark Word: onde o estado do lock é armazenado

Cada objeto Java tem um cabeçalho de 2 words:

```
Object header (JDK 21, 64-bit sem compressed oops):
┌─────────────────────────────────────────────────────────────────┐
│ Mark Word (64 bits)                                             │
├─────────────────────────────────────────────────────────────────┤
│ Class Pointer (64 bits, ou 32 bits com -XX:+UseCompressedOops)  │
└─────────────────────────────────────────────────────────────────┘

Mark Word layout (JDK 21):
- Bits 0-1: lock state tag
  00 = lightweight locked (thin lock)
  01 = unlocked (tag) ou forwarded (GC)
  10 = heavyweight locked (inflated)
  11 = marked for GC

- Bits 2+: depende do estado
  Se unlocked (01): hash code (31 bits) + age (4 bits) + cms bit (1 bit)
  Se thin locked (00): pointer to stack-allocated lock record (62 bits)
  Se inflated (10): pointer to ObjectMonitor (62 bits)
```

---

## 3. Mecânica interna

### 3.1 Thin Lock: o caminho feliz

```
Thread T1 executa synchronized(obj):

1. Carrega mark word de obj
2. Verifica tag: é 01 (unlocked)?
   a. Sim: tentar CAS(mark_word, expected=unlocked_bits, new=lock_record_ptr | 00)
      - CAS bem-sucedido: T1 tem o lock (mark word agora aponta para stack de T1)
      - CAS falhou: alguém pegou o lock entre o load e o CAS → tentar inflate
   b. Não: lock está em outro estado → tratar adequadamente

3. Executar código sincronizado

4. Sair do synchronized(obj):
   a. CAS(mark_word, expected=lock_record_ptr | 00, new=unlocked_bits)
      - Bem-sucedido: lock liberado eficientemente
      - Falhou: houve inflate durante a execução → usar heavyweight unlock
```

**Custo do thin lock sem contenção:**
- 1 load + 1 CAS para adquirir = ~3-8 ciclos de CPU
- 1 CAS para liberar = ~3-8 ciclos
- Total: ~10-15 ns

### 3.2 Lock Inflation: quando o thin lock se torna pesado

A inflação ocorre quando:
1. **Contenção:** Thread T2 tenta adquirir um lock que T1 já tem
2. **wait():** Thread chama `obj.wait()` — requer ObjectMonitor
3. **Recursão além do limite:** lock recursivo profundo demais

**Processo de inflação:**

```
T2 falha no CAS (T1 tem o thin lock):

1. T2 aloca um ObjectMonitor do pool de monitors
2. T2 preenche o ObjectMonitor (owner=T1, entry_list=T2, etc.)
3. T2 tenta fazer o CAS no mark word de obj: unlocked_bits → &monitor | 10
   (T2 precisa esperar T1 liberar o thin lock primeiro)
4. T1 libera o lock: vê que mark word mudou (não é mais o thin lock esperado)
   → sabe que houve inflate → notifica o monitor
5. ObjectMonitor está ativo
6. T2 adquire o heavyweight monitor (pode bloquear via futex se necessário)
```

**Custo da inflação:** ~1-2 μs (alocação de ObjectMonitor + CAS múltiplos)

**Após a inflação:** o objeto permanece com heavyweight monitor mesmo sem contenção. **Locks inflados não desinflam automaticamente** — eles ficam pesados para sempre (exceto após Full GC em alguns casos).

### 3.3 ObjectMonitor: a estrutura interna

```
ObjectMonitor {
    void* volatile _object;      // objeto dono deste monitor
    void* volatile _owner;       // thread que detém o lock (ou null)
    intx  volatile _recursions;  // contagem de reentrada
    
    // Threads esperando para adquirir o lock:
    ObjectWaiter* volatile _EntryList;   // espera para entrar no lock
    ObjectWaiter* volatile _cxq;         // recently arrived threads
    
    // Threads em wait():
    ObjectWaiter* volatile _WaitSet;     // threads bloqueadas em wait()
    
    intx _count;    // uso ativo do monitor
    intx _waiters;  // número de threads em wait()
};
```

**Estruturas de espera:**
- `_cxq` (Contention Exchange Queue): threads que falharam no CAS e entraram na fila
- `_EntryList`: threads que estão prontas para tentar adquirir o lock quando for liberado

O algoritmo de seleção de qual thread acorda quando o lock é liberado (via `notify()` ou simples liberação) é complexo e pode não ser FIFO — causa de problemas de fairness.

### 3.4 `ReentrantLock` vs `synchronized`

Em JDK 21, `ReentrantLock` (via AQS - AbstractQueuedSynchronizer) oferece:

```java
ReentrantLock lock = new ReentrantLock();

// Trylock não-bloqueante:
if (lock.tryLock()) {
    try { /* ... */ } finally { lock.unlock(); }
} else {
    // Alternativa se lock não disponível
}

// Trylock com timeout:
if (lock.tryLock(100, TimeUnit.MILLISECONDS)) { ... }

// Espera interruptível:
lock.lockInterruptibly();

// Fairness:
new ReentrantLock(true);  // fair=true: FIFO estrito (mais lento, mais justo)
```

**Custo do AQS (ReentrantLock sem contenção):**
- Similar ao synchronized com thin lock (~10-20 ns)

**Custo do AQS com contenção:**
- Usa `LockSupport.park()` (futex no Linux) — similar ao monitor pesado

**Quando preferir `ReentrantLock` sobre `synchronized`:**
- `tryLock()` não-bloqueante é necessário
- Timeout em aquisição de lock é necessário
- Fairness é necessária (evitar starvation)
- Múltiplas `Condition`s no mesmo lock

**Quando preferir `synchronized`:**
- Simplicidade é importante (menos código)
- Sem necessidade de features avançadas
- Performance equivalente em baixa contenção

---

## 4. Como observar (instrumentação)

### 4.1 Detectando contenção de lock com JFR

```bash
jcmd <pid> JFR.start settings=profile duration=60s filename=locks.jfr

# Eventos relevantes:
# jdk.JavaMonitorWait: thread em Object.wait()
# jdk.JavaMonitorEnter: thread esperando para entrar em synchronized
# jdk.ThreadPark: thread bloqueada em LockSupport.park() (para ReentrantLock)
```

```java
// Analisar eventos de lock via JFR API
try (RecordingFile rf = new RecordingFile(Path.of("locks.jfr"))) {
    Map<String, LongSummaryStatistics> locksByClass = new HashMap<>();
    
    rf.readAllEvents().stream()
        .filter(e -> e.getEventType().getName().equals("jdk.JavaMonitorEnter"))
        .forEach(e -> {
            String lockClass = e.getClass("monitorClass").getName();
            long waitNs = e.getDuration().toNanos();
            locksByClass.computeIfAbsent(lockClass, k -> new LongSummaryStatistics())
                        .accept(waitNs / 1_000_000);  // ms
        });
    
    System.out.println("Top lock contention:");
    locksByClass.entrySet().stream()
        .sorted((a, b) -> Double.compare(
            b.getValue().getSum(), a.getValue().getSum()))
        .limit(10)
        .forEach(e -> System.out.printf("%-50s  total=%dms  max=%.1fms  count=%d%n",
            e.getKey(), (long)e.getValue().getSum(),
            e.getValue().getMax(), e.getValue().getCount()));
}
```

### 4.2 async-profiler: lock profiling

```bash
# Profiling de locks com async-profiler
./profiler.sh -e lock -d 30 -o flamegraph -f locks.html <pid>

# -e lock: amostrar em eventos de contenção de lock (JavaMonitorEnter)
# O flamegraph mostra onde os locks são adquiridos e quanto tempo esperando

# Modo alternativo: usar itimer (wall-clock) para ver threads bloqueadas
./profiler.sh -e wall -d 30 -o flamegraph -f wall.html <pid>
# Threads que passam muito tempo em park/wait aparecem no topo
```

### 4.3 jstack para snapshot de estado de threads

```bash
# Snapshot de estado de todas as threads (ponto no tempo):
jstack <pid> | grep -A 5 "BLOCKED\|waiting on"

# Ou via jcmd:
jcmd <pid> Thread.print | grep -B 3 -A 10 "BLOCKED"

# BLOCKED = esperando para entrar em synchronized
# WAITING = em Object.wait() ou LockSupport.park()
# TIMED_WAITING = com timeout

# Contar threads por estado:
jcmd <pid> Thread.print | grep "java.lang.Thread.State:" | sort | uniq -c
```

### 4.4 Monitorando via JMX

```java
// Detectar deadlocks programaticamente:
ThreadMXBean threadBean = ManagementFactory.getThreadMXBean();
long[] deadlockedThreads = threadBean.findDeadlockedThreads();
if (deadlockedThreads != null) {
    System.out.println("DEADLOCK detectado! Threads: " + 
        Arrays.toString(deadlockedThreads));
}

// Monitorar contenção de locks:
threadBean.setThreadContentionMonitoringEnabled(true);
ThreadInfo[] infos = threadBean.getThreadInfo(
    threadBean.getAllThreadIds(), true, true);
for (ThreadInfo ti : infos) {
    if (ti.getBlockedTime() > 100) {  // >100ms bloqueado
        System.out.printf("Thread %s bloqueada por %dms em %s%n",
            ti.getThreadName(), ti.getBlockedTime(),
            ti.getLockName());
    }
}
```

---

## 5. Como medir corretamente

### 5.1 Distinguindo contenção real de contenção momentânea

Um thread pode ser visto como BLOCKED em um snapshot mas nunca bloquear na prática — basta ter sido amostrado no exato momento em que tentava adquirir um lock. Isso é normal.

**Contenção real** = threads passam tempo significativo esperando por locks.

**Métricas para contenção real:**
- `jdk.JavaMonitorEnter` com duração > 1ms (JFR)
- `ThreadInfo.getBlockedCount()` crescendo continuamente (JMX)
- `async-profiler -e lock` mostrando %alto do tempo em lock waits

### 5.2 Calculando overhead de contenção

```
Overhead de contenção = (tempo_esperando_lock / tempo_total) × 100%

Aceitável: < 5%
Investigar: 5-20%
Problema: > 20%
```

```python
# Do JFR: calcular overhead de contenção total
total_lock_wait_ns = sum(e.duration_ns for e in jdk_JavaMonitorEnter_events)
total_wall_time_ns = recording_duration_ns * thread_count
overhead = total_lock_wait_ns / total_wall_time_ns * 100
print(f"Lock contention overhead: {overhead:.2f}%")
```

---

## 6. Tuning & decisões

### 6.1 Estratégias para reduzir contenção

**Estratégia 1: Sharding (particionamento por chave)**

```java
// ANTES: um lock global
private final Map<String, Counter> counters = new HashMap<>();
private final Object lock = new Object();

synchronized(lock) { counters.get(key).increment(); }

// DEPOIS: sharding por hash da chave
private static final int SHARDS = 64;
private final Map<String, Counter>[] shards = new Map[SHARDS];
private final Object[] locks = new Object[SHARDS];

{
    for (int i = 0; i < SHARDS; i++) {
        shards[i] = new HashMap<>();
        locks[i] = new Object();
    }
}

int shard = Math.abs(key.hashCode()) % SHARDS;
synchronized(locks[shard]) { shards[shard].get(key).increment(); }
```

**Estratégia 2: ConcurrentHashMap e estruturas lock-free**

```java
// ConcurrentHashMap (Java 8+): CAS por bin + synchronized por nó individual
// (não usa segmentos fixos — granularidade proporcional ao tamanho da tabela)
ConcurrentHashMap<String, Long> map = new ConcurrentHashMap<>();
map.compute(key, (k, v) -> v == null ? 1L : v + 1);

// LongAdder: sum sem CAS global (stripes por CPU)
LongAdder counter = new LongAdder();
counter.increment();  // sem lock, sem CAS global

// AtomicLong: CAS sem lock
AtomicLong counter = new AtomicLong();
counter.incrementAndGet();  // CAS loop — pode falhar e retry
```

**Estratégia 3: Separação de readers e writers (ReadWriteLock)**

```java
// Se reads são muito mais frequentes que writes:
ReadWriteLock rwLock = new ReentrantReadWriteLock();

// Reads concorrentes (sem bloqueio entre si):
rwLock.readLock().lock();
try { return map.get(key); }
finally { rwLock.readLock().unlock(); }

// Writes exclusivos:
rwLock.writeLock().lock();
try { map.put(key, value); }
finally { rwLock.writeLock().unlock(); }

// StampedLock: mais eficiente que ReadWriteLock para reads frequentes
StampedLock sl = new StampedLock();
long stamp = sl.tryOptimisticRead();
int result = readData();  // leitura sem lock
if (!sl.validate(stamp)) {  // verificar se não houve write
    stamp = sl.readLock();
    try { result = readData(); }
    finally { sl.unlockRead(stamp); }
}
```

**Estratégia 4: Thread confinement (eliminar compartilhamento)**

```java
// Em vez de compartilhar o mapa entre threads:
// Cada thread tem seu próprio acumulador local
ThreadLocal<Map<String, Long>> localCounters = 
    ThreadLocal.withInitial(HashMap::new);

// Processar localmente sem lock:
localCounters.get().merge(key, 1L, Long::sum);

// Periodicamente: merge no acumulador global
// (com lock, mas com frequência muito menor)
```

### 6.2 Quando usar cada primitiva de sincronização

| Cenário | Primitiva recomendada |
|---------|----------------------|
| Seção crítica simples, baixa contenção | `synchronized` |
| Precisa de tryLock() | `ReentrantLock` |
| Reads >> Writes, alta concorrência | `StampedLock` |
| Contador concorrente de alta frequência | `LongAdder` |
| Mapa concorrente | `ConcurrentHashMap` |
| Fila de trabalho entre threads | `LinkedBlockingQueue` |
| Publicar único valor imutável | `volatile` field |
| Operação atômica em campo | `AtomicReference` / `VarHandle` |

### 6.3 StampedLock vs ReadWriteLock: quando usar cada um

```java
// StampedLock: melhor performance em reads muito frequentes
// ATENÇÃO: StampedLock NÃO é reentrante (não pode ser adquirido duas vezes pela mesma thread)

// ReadWriteLock: reentrante, mais simples, menor performance em reads muito frequentes

// Regra: se reads > 10× writes → StampedLock
//        se reads > 2× writes → ReadWriteLock
//        se reads ≈ writes → synchronized ou ReentrantLock
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Lock granularidade muito grossa

```java
// ANTI-PADRÃO: método inteiro sincronizado quando apenas parte precisa de lock
public synchronized void processRequest(Request req) {
    // Esta parte não precisa de lock (só lê campos imutáveis):
    validateInput(req);
    transformData(req);
    
    // Esta parte precisa de lock:
    sharedState.update(req.getKey(), req.getValue());
    
    // Esta parte não precisa de lock:
    logProcessing(req);
}

// MELHOR: granularidade fina
public void processRequest(Request req) {
    validateInput(req);
    transformData(req);
    
    synchronized(sharedState) {
        sharedState.update(req.getKey(), req.getValue());
    }
    
    logProcessing(req);
}
```

### 7.2 Locks em coleções ao iterar

```java
// ANTI-PADRÃO: iterar com lock no iterador mas não no acesso interno
synchronized(list) {
    for (Item item : list) {  // ConcurrentModificationException se outro thread modifica
        process(item);
    }
}

// CORRETO: manter o lock durante toda a iteração
synchronized(list) {
    Iterator<Item> it = list.iterator();
    while (it.hasNext()) {
        process(it.next());
    }
}

// OU: usar CopyOnWriteArrayList (safe sem lock externo, mas cara para writes)
```

### 7.3 Deadlock por ordem de aquisição inconsistente

```java
// ANTI-PADRÃO: Thread A adquire lock1 depois lock2
//              Thread B adquire lock2 depois lock1
// → Deadlock garantido se ambas executam simultaneamente

// Thread A:
synchronized(account1) { synchronized(account2) { transfer(a1, a2); } }

// Thread B:
synchronized(account2) { synchronized(account1) { transfer(a2, a1); } }

// CORRETO: sempre adquirir na mesma ordem
synchronized(min(account1, account2)) { synchronized(max(account1, account2)) { ... } }
```

### 7.4 Double-checked locking sem volatile

```java
// ANTI-PADRÃO: broken double-checked locking
private static Instance singleton;
public static Instance get() {
    if (singleton == null) {              // verificação 1 (sem lock)
        synchronized(Instance.class) {
            if (singleton == null) {       // verificação 2 (com lock)
                singleton = new Instance();  // PROBLEMA: partial initialization visível
            }
        }
    }
    return singleton;
}

// CORRETO: volatile garante visibilidade da inicialização completa
private static volatile Instance singleton;
// OU: usar o Initialization-on-demand holder idiom (mais limpo):
static class Holder {
    static final Instance INSTANCE = new Instance();
}
public static Instance get() { return Holder.INSTANCE; }
```

---

## 8. Casos reais / war stories

### 8.1 O `HashMap` que travou o serviço

Um framework de cache interno usava um `HashMap` protegido por `synchronized`. Em baixa carga: funcionava bem (thin lock, sem contenção). Em Black Friday com 10× a carga normal: todas as 200 threads da aplicação brigavam pelo mesmo lock.

O profiling mostrava 70% do tempo em lock wait. O throughput do sistema era equivalente a 1 thread sendo útil — as outras 199 esperavam.

Solução imediata: substituir `HashMap` por `ConcurrentHashMap`. Throughput subiu de 5.000 req/s para 45.000 req/s (mesma carga que estava causando timeout antes).

### 8.2 StampedLock eliminando gargalo de leitura

Um cache de configurações era lido 500.000 vezes/segundo (configurações são lidas em cada request) e escrito apenas 1 vez/minuto (quando admin atualiza configuração).

Com `synchronized`: cada leitura era uma thread única — throughput máximo de configurações = 1/latency de leitura. Em um servidor com 16 cores: desperdiçava 15 cores.

Com `StampedLock.tryOptimisticRead()`: reads são completamente sem lock no caminho feliz (99.9998% das vezes). Throughput de leituras: 500.000/s com overhead mínimo. Writes: bloqueavam leituras temporariamente, mas ocorriam tão raramente que o impacto era negligível.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Medir o impacto de diferentes estratégias de sincronização em throughput e latência, usando JMH e JFR.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
JMH: 1.37
Tempo esperado: 90 minutos
```

### 9.3 Benchmark de estratégias de lock

```java
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 2)
@Fork(2)
@Threads(16)
public class LockBenchmark {
    
    private final Object syncLock = new Object();
    private long syncCounter = 0;
    
    private final ReentrantLock reentrantLock = new ReentrantLock();
    private long reentrantCounter = 0;
    
    private final AtomicLong atomicCounter = new AtomicLong();
    
    private final LongAdder adderCounter = new LongAdder();
    
    @Benchmark
    public void synchronizedIncrement() {
        synchronized (syncLock) { syncCounter++; }
    }
    
    @Benchmark
    public void reentrantLockIncrement() {
        reentrantLock.lock();
        try { reentrantCounter++; }
        finally { reentrantLock.unlock(); }
    }
    
    @Benchmark
    public void atomicIncrement() {
        atomicCounter.incrementAndGet();
    }
    
    @Benchmark
    public void longAdderIncrement() {
        adderCounter.increment();
    }
    
    // Simular padrão de acesso real: 95% reads, 5% writes
    private final Map<String, Integer> sharedMap = new HashMap<>();
    private final ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final StampedLock stampedLock = new StampedLock();
    private volatile int volatileValue = 0;
    
    @Setup
    public void setup() {
        for (int i = 0; i < 100; i++) sharedMap.put("key" + i, i);
    }
    
    @Benchmark
    public int rwLockRead() {
        rwLock.readLock().lock();
        try { return sharedMap.getOrDefault("key50", 0); }
        finally { rwLock.readLock().unlock(); }
    }
    
    @Benchmark
    public int stampedLockOptimisticRead() {
        long stamp = stampedLock.tryOptimisticRead();
        int result = volatileValue;  // leitura otimista
        if (!stampedLock.validate(stamp)) {  // verificar consistência
            stamp = stampedLock.readLock();
            try { result = volatileValue; }
            finally { stampedLock.unlockRead(stamp); }
        }
        return result;
    }
    
    @Benchmark
    public int volatileRead() {
        return volatileValue;  // sem lock, sem CAS
    }
}
```

### 9.4 Critérios de sucesso

1. `LongAdder` deve superar `AtomicLong` em >2× com 16 threads
2. `AtomicLong` deve superar `synchronized` com 16 threads
3. `stampedLockOptimisticRead` deve superar `rwLockRead` em reads
4. `volatileRead` deve ser o mais rápido para reads (sem sincronização)
5. JFR durante o benchmark deve mostrar contenção mínima em LongAdder/volatile vs alta em synchronized

---

## 10. Leitura adicional canônica

1. **Doug Lea — "The java.util.concurrent Synchronizer Framework" (CONCUR 2004)**
   - Paper original do AQS (AbstractQueuedSynchronizer) — base de ReentrantLock.

2. **David Dice — "Biased Locking in HotSpot" (Oracle Blog, 2006)**
   - Explicação técnica de biased locking (relevante para entender a herança histórica).

3. **Aleksey Shipilëv — "Synchronized is Not Evil" (blog.shipilev.net)**
   - Análise quantitativa de quando synchronized é suficiente.

4. **JEP 374 — Deprecate and Disable Biased Locking**
   - https://openjdk.org/jeps/374 — Por que biased locking foi removido.

5. **Brian Goetz — "Java Concurrency in Practice" (Addison-Wesley, 2006)**
   - Capítulos 11-14 cobrem lock design, contenção e performance.

6. **Nitsan Wakart — "Lock vs Lock-Free Performance" (psy-lob-saw.blogspot.com)**
   - Benchmarks comparativos de primitivas de sincronização.

---

## 11. Auto-avaliação

**Questão 1 — Mecanismo:**
Descreva o processo de "lock inflation" — o que acontece no mark word de um objeto quando um thin lock é inflado para um heavyweight monitor? Por que a inflação é irreversível?

**Questão 2 — Diagnóstico:**
Um JFR mostra 40% do tempo de CPU em `jdk.JavaMonitorEnter` para a classe `java.util.HashMap`. Qual é o problema? Quais são as 3 possíveis soluções em ordem de invasividade?

**Questão 3 — Por que:**
Por que `LongAdder` é mais eficiente que `AtomicLong.incrementAndGet()` em alta contenção? Descreva a estrutura interna do LongAdder.

**Questão 4 — O que aconteceria se:**
Você remove todos os `synchronized` de uma classe que era thread-safe, sem adicionar nenhuma outra sincronização. Em JDK 21, os campos ainda são lidos e escritos corretamente? Por que não?

**Questão 5 — Projeto:**
Um contador de métricas global é atualizado por 128 threads a 100.000 vezes/segundo cada. O counter é lido por um thread de reporting a cada segundo. Cada atualização incrementa um de 50 buckets diferentes (identificados por um enum). Projete a estrutura de dados e a estratégia de sincronização, justificando: (a) como você armazena os 50 buckets, (b) como you sincroniza updates, (c) como o reader lê os dados, (d) qual é o overhead esperado de sincronização.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
Processo: (1) Thread T2 tenta CAS no mark word de obj enquanto T1 tem o thin lock (mark word tem ponteiro para lock record de T1). O CAS falha. (2) T2 aloca um ObjectMonitor do pool (estrutura heavier). (3) T2 preenche o ObjectMonitor: owner=T1, T2 entra na entry list. (4) T2 tenta substituir o mark word de obj pelo ponteiro para o ObjectMonitor com tag 10. Para isso, T2 precisa esperar T1 liberar o thin lock (para que o mark word volte a 01 unlocked momentaneamente). (5) Quando T1 libera (CAS do thin lock falha porque alguém modificou o mark word — o monitor foi alocado), T1 percebe o inflate e notifica o monitor. (6) O mark word de obj agora é `&ObjectMonitor | 10`. A inflação é irreversível porque: uma vez que um ObjectMonitor existe para o objeto, desinflá-lo exigiria garantir que nenhuma thread está usando o monitor — uma operação cara que exigiria STW. Foi decidido que o custo de desinflação não vale o benefício.

**Q2:**
Problema: `HashMap` não é thread-safe, e está sendo protegido por `synchronized` em um lock muito contestado. Ou pior: `HashMap` está sendo acessado sem sincronização (race condition). Soluções por invasividade: (1) Mais simples: substituir por `ConcurrentHashMap` — sem mudança de interface, lock por segmento interno, eficiente para acessos concorrentes. (2) Sharding manual: criar N `HashMap`s particionados por hash da chave, cada um com seu próprio lock. Reduz contenção por fator de N. (3) Eliminar compartilhamento: reestruturar para que cada thread tenha seu próprio HashMap local, com merge periódico no estado global.

**Q3:**
`AtomicLong.incrementAndGet()` usa uma instrução `LOCK XADD` (ou CAS loop em arquiteturas sem CAS fetch-and-add). Em alta contenção, múltiplas threads competem pela mesma cache line que contém o `long` — causando invalidações de cache constantes (protocolo MESI/MESIF). Cada thread precisa esperar a cache line ser invalidada e re-adquirida antes de poder fazer seu CAS. `LongAdder` usa uma estrutura de "cells" (stripes): cada thread escreve em uma cell diferente (alocada com `@Contended` para evitar false sharing), sem competir com outras threads. A leitura (sum()) agrega todas as cells. Em alta contenção: zero cache line bouncing entre threads, throughput próximo de linear com número de threads.

**Q4:**
Não, os campos NÃO são lidos e escritos corretamente. O Java Memory Model garante que sem sincronização, operações de memória podem ser reordenadas pelo compilador, JIT, ou CPU. Uma thread pode ver valores "obsoletos" de campos escritos por outra thread. Campos `long` e `double` não são atomicamente escritos em algumas arquiteturas (word tearing). O JMM exige que explicitamente haja happens-before entre a escrita e a leitura (via synchronize, volatile, ou java.util.concurrent). Sem sincronização, o comportamento é "data race" — undefined por especificação, e pode causar resultados incorretos, invisíveis bugs, ou crashes raros.

**Q5:**
(a) Armazenamento: `LongAdder[] buckets = new LongAdder[50];` — um LongAdder por bucket. LongAdder é projetado para alta contenção de contadores. (b) Sincronização de updates: nenhuma sincronização explícita — `buckets[enumValue.ordinal()].increment()` é thread-safe sem lock. LongAdder lida internamente com contenção usando cells. Com 128 threads × 100.000 ops/s = 12.8M ops/s, o LongAdder elimina a maioria das cache line bounces. (c) Leitura: `long[] snapshot = new long[50]; for (int i=0; i<50; i++) snapshot[i] = buckets[i].sum();` — sem lock. A leitura não é um snapshot atômico global (atualizações podem ocorrer durante a leitura), mas para métricas de monitoramento isso é aceitável. (d) Overhead esperado: praticamente zero de sincronização. LongAdder tem overhead O(1) amortizado por update, sem locks, sem CAS global. O único overhead é a adição atômica em uma cell por thread.

</details>
