# Módulo 3.5.2 — VarHandle e Memory Ordering: Acquire/Release Semantics

## 1. Motivação

`synchronized` e `volatile` são corretos mas frequentemente mais restritivos (e lentos) do que necessário. Um contador que só é lido por uma thread mas escrito por múltiplas não precisa de `volatile` completo — precisa apenas de release na escrita e acquire na leitura.

`VarHandle` (JEP 193, JDK 9) expõe os primitivos de memory ordering do modelo Java Memory Model (JMM) diretamente: plain, opaque, acquire, release, volatile. Permite escrever código concurrent correto com o mínimo de overhead de memory barrier.

Este módulo é sobre entender o JMM em profundidade e usar VarHandle para controle preciso de ordering.

---

## 2. Modelo Mental

```
CPU REORDERING: CPUs modernas executam instruções fora de ordem
                para maximizar throughput de pipeline

Thread A (escreve):           Thread B (lê):
  data = 42;    ─── pode ser reordenado ──→  sees data = 0!
  ready = true;                               sees ready = true
  
Se não há barriers: Thread B pode ver ready=true mas data=0 (stale)

MEMORY BARRIERS: instruções que proíbem reordering
  Store-Store: garante que stores anteriores são visíveis antes do próximo store
  Load-Load:   garante que loads anteriores completam antes do próximo load
  Store-Load:  o mais caro: força flush de store buffer antes de qualquer load

Java Memory Model define "happens-before":
  Se A happens-before B: todas as escritas de A são visíveis para B

MODOS DE ACESSO (do mais fraco ao mais forte):
  plain    → sem garantia de ordering (leitura de campo normal)
  opaque   → operação atômica, sem ordering com outras variáveis
  acquire  → leitura: todas as escritas ANTES do release são visíveis
  release  → escrita: "publicação" — garante visibilidade para acquire
  volatile → acquire+release (o mais forte, o que volatile faz)
```

---

## 3. Mecânica Interna

### 3.1 Java Memory Model — Happens-Before

```
Regras de happens-before no JMM:
  1. Program order: dentro de uma thread, A antes de B → A hb B
  2. Monitor: unlock() hb lock() subsequente no mesmo monitor
  3. Volatile: volatile write hb volatile read do mesmo campo (subsequente)
  4. Thread start: Thread.start() hb qualquer ação na nova thread
  5. Thread join: qualquer ação na thread hb Thread.join() retornar
  6. Transitivity: se A hb B e B hb C → A hb C

Acquire/Release:
  release-write: store com semantica de release (como volatile write, mas só store-side)
  acquire-read:  load com semantica de acquire  (como volatile read, mas só load-side)
  
  Se uma release-write de X happens-before uma acquire-read de X:
  → todas as escritas antes do release são visíveis após o acquire
  
  Mais barato que volatile completo:
  volatile = StoreLoad barrier (mais caro)
  release  = StoreStore barrier (mais barato)
  acquire  = LoadLoad barrier (mais barato)
```

### 3.2 VarHandle — API Completa

```java
import java.lang.invoke.*;

// Criação de VarHandle para campo de instância
class MyClass {
    volatile int state;  // campo existente
    int counter;         // campo não-volatile
    Object[] elements;
}

// Obtendo VarHandle
VarHandle stateHandle = MethodHandles.lookup()
    .findVarHandle(MyClass.class, "state", int.class);

VarHandle counterHandle = MethodHandles.lookup()
    .findVarHandle(MyClass.class, "counter", int.class);

// Para array:
VarHandle arrayHandle = MethodHandles.arrayElementVarHandle(int[].class);

// MODOS DE ACESSO:
MyClass obj = new MyClass();

// PLAIN: sem garantia, como acesso normal
int x = (int) stateHandle.get(obj);           // leitura plain
stateHandle.set(obj, 42);                      // escrita plain

// OPAQUE: atômico, sem ordering
int x = (int) stateHandle.getOpaque(obj);
stateHandle.setOpaque(obj, 42);

// ACQUIRE: leitura com acquire barrier
int x = (int) stateHandle.getAcquire(obj);

// RELEASE: escrita com release barrier
stateHandle.setRelease(obj, 42);

// VOLATILE: acquire+release (equivalente a campo volatile)
int x = (int) stateHandle.getVolatile(obj);
stateHandle.setVolatile(obj, 42);

// CAS COM ORDERING:
boolean ok = stateHandle.compareAndSet(obj, expected, newVal);           // volatile
boolean ok = stateHandle.compareAndExchangeAcquire(obj, expected, newVal); // acquire
boolean ok = stateHandle.compareAndExchangeRelease(obj, expected, newVal); // release

// FETCH-AND-OP:
int prev = (int) stateHandle.getAndAdd(obj, 1);          // volatile
int prev = (int) stateHandle.getAndAddAcquire(obj, 1);   // acquire
int prev = (int) stateHandle.getAndAddRelease(obj, 1);   // release
```

### 3.3 Padrão Publish-Subscribe com Release/Acquire

```java
// Publicação segura de dados entre threads com mínimo overhead

class DataPublisher {
    private int[] data;       // dado a publicar
    private volatile int version = 0;  // ou VarHandle com release/acquire
    
    // Producer: escreve dado, depois publica versão
    void publish(int[] newData) {
        this.data = newData;           // store plain — pode reordenar? NÃO!
        // Precisa de release AQUI para garantir que data seja visto antes de version
        VERSION_HANDLE.setRelease(this, version + 1);  // release write
    }
    
    // Consumer: lê versão, depois lê dado
    int[] consume(int lastSeen) {
        int current = (int) VERSION_HANDLE.getAcquire(this);  // acquire read
        if (current == lastSeen) return null;
        // Após acquire read de version, data é garantidamente visível
        return this.data;  // plain read — seguro após acquire
    }
    
    private static final VarHandle VERSION_HANDLE;
    static {
        try {
            VERSION_HANDLE = MethodHandles.lookup()
                .findVarHandle(DataPublisher.class, "version", int.class);
        } catch (Exception e) { throw new ExceptionInInitializerError(e); }
    }
}
```

### 3.4 Comparação de Barriers em x86

```
x86 é fortemente ordenado (TSO — Total Store Order):
  Reordering que x86 permite:
  ✓ Store depois de Load (Store pode ir antes de Load anterior)
  ✗ Tudo mais: x86 quase nunca reordena loads ou stores do mesmo tipo

Custo das barriers em x86:
  Load-Load:   implícito (x86 não reordena loads) → ZERO custo
  Store-Store: implícito (x86 não reordena stores para same thread) → ZERO custo
  Load-Store:  implícito → ZERO custo
  Store-Load:  CARO! Requer MFENCE ou LOCK prefix → ~20-40 ciclos

Implicação:
  acquire (load + LoadLoad + LoadStore barrier): QUASE GRÁTIS em x86
  release (StoreStore + store): GRÁTIS em x86
  volatile (StoreLoad = full fence): CARO em x86

Portanto: acquire/release em x86 têm overhead mínimo
           volatile tem overhead real por causa do StoreLoad fence

Em ARM (weakly ordered): TODOS os barriers têm custo significativo
                         acquire/release ainda mais importante que em x86
```

---

## 4. Observar

### 4.1 Medir Overhead por Modo de Acesso

```java
// VarHandleOrderingBenchmark.java (para JMH)
import org.openjdk.jmh.annotations.*;
import java.lang.invoke.*;

@BenchmarkMode(Mode.Throughput)
@State(Scope.Benchmark)
public class VarHandleOrderingBenchmark {
    
    int field = 0;
    
    static final VarHandle VH;
    static {
        try {
            VH = MethodHandles.lookup().findVarHandle(
                VarHandleOrderingBenchmark.class, "field", int.class);
        } catch (Exception e) { throw new RuntimeException(e); }
    }
    
    @Benchmark public int plain()    { return (int) VH.get(this); }
    @Benchmark public int opaque()   { return (int) VH.getOpaque(this); }
    @Benchmark public int acquire()  { return (int) VH.getAcquire(this); }
    @Benchmark public int vol()      { return (int) VH.getVolatile(this); }
    
    // Escrita
    @Benchmark public void plainSet()    { VH.set(this, 1); }
    @Benchmark public void releaseSet()  { VH.setRelease(this, 1); }
    @Benchmark public void volSet()      { VH.setVolatile(this, 1); }
}
// Resultado esperado em x86:
// plain ≈ opaque ≈ acquire ≈ release (todos ~1 ciclo)
// volatile leitura: ~1 ciclo (x86 loads já têm acquire semantics)
// volatile escrita: ~20-40 ciclos (StoreLoad fence)
```

---

## 5. Medir

### 5.1 VarHandleLab — Demonstração Prática

```java
// VarHandleLab.java
// Demonstra semântica de acquire/release e importância de ordering

import java.lang.invoke.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class VarHandleLab {
    
    // =============================================
    // Caso 1: Publicação segura sem volatile completo
    // =============================================
    static class SafePublication {
        private int[] data;
        private int version;   // INTENCIONALMENTE não-volatile
        
        static final VarHandle VERSION_VH;
        static {
            try {
                VERSION_VH = MethodHandles.lookup()
                    .findVarHandle(SafePublication.class, "version", int.class);
            } catch (Exception e) { throw new RuntimeException(e); }
        }
        
        // Producer: release write na version
        void publish(int[] newData) {
            this.data = newData;
            VERSION_VH.setRelease(this, version + 1);  // barreira aqui
        }
        
        // Consumer: acquire read na version
        int[] tryConsume(int lastVersion) {
            int current = (int) VERSION_VH.getAcquire(this);
            if (current == lastVersion) return null;
            return this.data;  // seguro: acquire garante visibilidade após version
        }
    }
    
    // =============================================
    // Caso 2: Spin lock com release/acquire
    // =============================================
    static class SpinLock {
        private int locked = 0;  // 0 = livre, 1 = adquirido
        
        static final VarHandle LOCKED_VH;
        static {
            try {
                LOCKED_VH = MethodHandles.lookup()
                    .findVarHandle(SpinLock.class, "locked", int.class);
            } catch (Exception e) { throw new RuntimeException(e); }
        }
        
        void lock() {
            while (!LOCKED_VH.compareAndSet(this, 0, 1)) {
                Thread.onSpinWait();
            }
            // compareAndSet já tem acquire semantics → dados após lock() são visíveis
        }
        
        void unlock() {
            LOCKED_VH.setRelease(this, 0);  // release: dados antes do unlock são visíveis
        }
        
        // Uso:
        int criticalCounter = 0;
        void increment() {
            lock();
            try { criticalCounter++; }
            finally { unlock(); }
        }
    }
    
    // =============================================
    // Caso 3: Sequência de publicação (Seqlock-like)
    // =============================================
    static class SeqLockData {
        private long sequence = 0;     // versão — VarHandle com acquire/release
        private long value1 = 0;
        private long value2 = 0;
        
        static final VarHandle SEQ_VH;
        static {
            try {
                SEQ_VH = MethodHandles.lookup()
                    .findVarHandle(SeqLockData.class, "sequence", long.class);
            } catch (Exception e) { throw new RuntimeException(e); }
        }
        
        // Writer: incrementa seq (ímpar = em progresso), escreve, incrementa (par = completo)
        void write(long v1, long v2) {
            long seq = (long) SEQ_VH.getOpaque(this);
            SEQ_VH.setVolatile(this, seq + 1);  // ímpar: sinaliza escrita em progresso
            this.value1 = v1;
            this.value2 = v2;
            SEQ_VH.setVolatile(this, seq + 2);  // par: escrita completa
        }
        
        // Reader: lê seq antes e depois — se inconsistente, retry
        long[] read() {
            while (true) {
                long seq1 = (long) SEQ_VH.getAcquire(this);
                if (seq1 % 2 != 0) { Thread.onSpinWait(); continue; } // escrita em progresso
                long v1 = value1, v2 = value2;
                long seq2 = (long) SEQ_VH.getAcquire(this);
                if (seq1 == seq2) return new long[]{v1, v2};  // consistent read
                // Seq mudou: re-read
            }
        }
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== VarHandle Memory Ordering Lab ===\n");
        
        // Teste 1: Safe publication
        System.out.println("1. Safe Publication:");
        SafePublication pub = new SafePublication();
        CountDownLatch ready = new CountDownLatch(1);
        AtomicInteger consumed = new AtomicInteger(0);
        
        Thread consumer = Thread.ofPlatform().start(() -> {
            try { ready.await(); } catch (InterruptedException e) { return; }
            for (int i = 0; i < 1000; i++) {
                int[] data = pub.tryConsume(0);
                if (data != null) { consumed.incrementAndGet(); break; }
                Thread.onSpinWait();
            }
        });
        
        pub.publish(new int[]{1, 2, 3});
        ready.countDown();
        consumer.join(1000);
        System.out.printf("  Consumed: %d (should be 1)%n%n", consumed.get());
        
        // Teste 2: SpinLock correctness
        System.out.println("2. SpinLock correctness:");
        SpinLock spinLock = new SpinLock();
        int threads = 8;
        Thread[] ts = new Thread[threads];
        for (int i = 0; i < threads; i++) {
            ts[i] = Thread.ofPlatform().start(() -> {
                for (int j = 0; j < 10000; j++) spinLock.increment();
            });
        }
        for (Thread t : ts) t.join();
        System.out.printf("  Expected: %d, Got: %d %s%n%n",
            threads * 10000, spinLock.criticalCounter,
            spinLock.criticalCounter == threads * 10000 ? "✓" : "✗ RACE CONDITION!");
    }
}
```

---

## 6. Tuning

### 6.1 Escolha do Access Mode

```
Regra prática:
  - Contador de stats (só soma, leitura eventual): LongAdder
  - Flag de configuração (write raro, read frequente): volatile (simples e correto)
  - Publicação de dados (write → read handoff): release write + acquire read
  - CAS para estruturas de dados: compareAndSet (volatile por padrão)
  - CAS em loop de baixa contenção: compareAndExchangeAcquire/Release
  
Em x86: a diferença entre acquire/release e volatile é pequena para reads
         A maior diferença é em WRITES: volatile write = StoreLoad fence
         release write = apenas StoreStore fence (implícito em x86, praticamente grátis)
         
Em ARM: acquire/release são muito mais baratos que volatile (LDAR/STLR vs DMB ISH)
```

---

## 7. Anti-Patterns

### 7.1 Usar plain Onde Ordering Importa

```java
// RUIM: race condition
class BrokenFlag {
    boolean ready = false;  // plain — pode ser cacheado em registro da CPU
    int data = 0;
    
    void producer() {
        data = 42;
        ready = true;  // sem barrier! CPU pode reordenar, data pode não ser visível
    }
    
    void consumer() {
        while (!ready) {} // pode nunca ver ready=true (ou ver data=0)
        use(data);        // UNSAFE!
    }
}

// CORRETO:
class CorrectFlag {
    volatile boolean ready = false;  // volatile → happens-before
    int data = 0;
    
    void producer() {
        data = 42;
        ready = true;  // volatile write → data é visível antes de ready=true
    }
    
    void consumer() {
        while (!ready) {}  // volatile read
        use(data);         // SAFE: happens-before garante data=42
    }
}
```

### 7.2 Double-Checked Locking Sem Volatile

```java
// CLÁSSICO BUG: double-checked locking sem volatile (pré-JDK 5)
class BrokenSingleton {
    private static Instance instance;  // sem volatile!
    
    static Instance get() {
        if (instance == null) {           // leitura plain
            synchronized(BrokenSingleton.class) {
                if (instance == null) {
                    instance = new Instance(); // pode ser visto parcialmente construído!
                }
            }
        }
        return instance;
    }
}
// Problema: construção de objeto = múltiplos stores
//           sem volatile, outra thread pode ver instance != null
//           mas o objeto estar parcialmente inicializado

// CORRETO:
class CorrectSingleton {
    private static volatile Instance instance;  // volatile NECESSÁRIO
    // ...
}
```

---

## 8. War Stories

### 8.1 O Queue Que Dava Dados Corrompidos

**Contexto:** Fila customizada de ultra-baixa latência para trading. Produtor escrevia `price`, `quantity`, `timestamp` e setava `available = true`. Consumer lia quando `available = true`.

**Bug:** Ocasionalmente (1 em 1 milhão de operações), consumer lia `price` e `quantity` de tick anterior mas `timestamp` do tick atual.

**Root cause:**
```java
// ERRADO: sem ordering adequado
void produce(long price, long quantity, long ts) {
    this.price = price;
    this.quantity = quantity;
    this.timestamp = ts;
    this.available = true;  // plain write — CPU pode reordenar stores!
    // ARM: stores para price/quantity podem aparecer DEPOIS de available
}
```

**Fix:**
```java
void produce(long price, long quantity, long ts) {
    this.price = price;
    this.quantity = quantity;
    this.timestamp = ts;
    AVAILABLE_VH.setRelease(this, true);  // release: todos stores anteriores visíveis antes deste
}

boolean consume() {
    if (!(boolean) AVAILABLE_VH.getAcquire(this)) return false;
    // acquire: garante que price, quantity, timestamp são visíveis
    use(this.price, this.quantity, this.timestamp);
    return true;
}
```

Bug existia apenas em produção (ARM servers) — não reproduzia em dev (x86). Classic portability trap.

---

## 9. Lab Prático

**Exercícios:**
1. Execute `VarHandleLab` e verifique que SpinLock conta corretamente
2. Substitua `setRelease` por `set` (plain) no SpinLock — veja race conditions aparecerem com `-XX:+StressGCM` ou em testes repetidos
3. Benchmark os diferentes access modes com JMH em sua máquina — a diferença é mensurável?
4. Implemente uma fila SPSC (single-producer single-consumer) usando apenas acquire/release, sem volatile completo

---

## 10. Leitura Canônica

- **JEP 193** — Variable Handles (design doc original)
- **JSR-133 Java Memory Model** — especificação em jcp.org/en/jsr/detail?id=133; leitura informal recomendada: Aleksey Shipilev (veja próximo item)
- **Aleksey Shipilev — Java Memory Model Pragmatics** (série de posts, fundamental)
- **Doug Lea — The JSR-133 Cookbook for Compiler Writers** (barreiras em detalhe)
- **Paul McKenney — Is Parallel Programming Hard?** (memory ordering geral, cap. 12)
- **JMH VarHandle samples:** openjdk.org/jeps/193 → references

---

## 11. Auto-Avaliação

1. Qual a diferença entre acquire/release e volatile em termos de memory barriers?
2. Por que double-checked locking sem volatile é broken no JMM?
3. Em x86, qual access mode custa mais: acquire read, release write, ou volatile write?
4. O que o Seqlock resolve que uma simples flag `volatile` não resolve?
5. Por que bugs de memory ordering são mais fáceis de encontrar em ARM que em x86?

<details>
<summary>Gabarito</summary>

1. **Volatile** implica ambos acquire (na leitura) E release (na escrita) barriers, mais um StoreLoad fence (no x86: MFENCE ou LOCK prefix). **Acquire** (apenas leitura): garante que todas as leituras/escritas depois do acquire sejam vistas após qualquer write que ocorreu antes de um release correspondente. **Release** (apenas escrita): garante que todas as leituras/escritas antes do release sejam vistas por qualquer acquire subsequente. Acquire/release são suficientes para handoff producer-consumer; volatile completo é necessário para sincronização total (ex: sem saber quem vai release/acquire primeiro).

2. `instance = new Instance()` envolve múltiplos stores na memória: (a) aloca memória, (b) inicializa campos do objeto, (c) armazena referência em `instance`. Sem `volatile`, a CPU (ou JIT) pode reordenar: store em `instance` pode acontecer ANTES dos stores de inicialização dos campos. Outra thread pode ver `instance != null` (etapa c) mas ler campos com valores padrão (0/null) porque a inicialização (etapa b) ainda não foi commitada à memória. `volatile` garante que todos os stores antes da escrita em `instance` sejam visíveis antes que `instance` se torne não-nulo.

3. Em x86 (TSO model): **acquire read** e **release write** têm custo ~0 (barriers implícitas na arquitetura — loads já têm acquire, stores já têm release). **Volatile write** tem custo real: requer um StoreLoad fence (MFENCE ou instrução com prefixo LOCK) para garantir que stores anteriores são visíveis antes de loads subsequentes — custo de 20-40 ciclos por execução.

4. Uma flag `volatile boolean ready` protege apenas a visibilidade da flag em si. Para dados múltiplos (price + quantity + timestamp), você precisaria que TODOS fossem `volatile` — ou usar lock. Seqlock permite que o writer escreva múltiplos campos sem lock e o reader detecte se houve escrita concorrente (via sequência íapar→par). Readers que detectam inconsistência apenas repetem a leitura — sem lock, sem CAS, sem contenção. Ideal para dados muito mais lidos que escritos.

5. x86 usa TSO (Total Store Order) — um dos modelos mais fortes. A maioria dos reorderings permitidos pelo JMM não ocorre em hardware x86 (a CPU faz ordering implicitamente). Bugs de memory ordering em x86 exigem cenários muito específicos. ARM é weakly ordered — loads e stores podem aparecer out-of-order para outras threads, e o hardware executa os reorderings que o JMM permite. Code que tem race conditions aparentes "funciona" em x86 por acidente (hardware mais forte que o contrato), mas falha em ARM (hardware respeita apenas o contrato mínimo).

</details>
