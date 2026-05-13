# Módulo 3.2.3 — Off-Heap Memory: DirectByteBuffer, Unsafe e Panama

> **Pré-requisitos:** 2.2.2 (Metaspace e Code Cache), 2.3.4 (allocation profiling), 2.6.3 (heap dump analysis)
> **Tempo estimado:** 5 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 3 — Advanced

## 1. Por que isto importa

GC pauses são causadas por objetos no heap Java. Para sistemas low-latency que não podem tolerar pauses de 10ms+, uma estratégia é remover objetos de vida longa do heap completamente — colocando-os em memória fora do controle do GC (**off-heap**). Netty, Apache Arrow, Chronicle Map, e sistemas de trading de alta frequência usam off-heap extensivamente.

Mas off-heap tem suas próprias armadilhas: memory leaks silenciosos, segfaults, e código ilegível. Este módulo cobre as três formas de acessar off-heap no JDK moderno: `DirectByteBuffer`, `sun.misc.Unsafe`, e a API moderna `MemorySegment` (Project Panama, JEP 454, GA no JDK 22).

---

## 2. Modelo Mental

```
Espaços de memória de um processo Java:

  ┌──────────────────────────────────────────────────────────────┐
  │                    Processo Java (RSS)                        │
  │                                                              │
  │  ┌────────────┐  ┌──────────────┐  ┌────────────────────┐   │
  │  │ Java Heap  │  │  Metaspace   │  │    Code Cache      │   │
  │  │ (Xms-Xmx) │  │ (classes)    │  │ (código JIT)       │   │
  │  │ GC managed │  │ GC managed   │  │ GC managed         │   │
  │  └────────────┘  └──────────────┘  └────────────────────┘   │
  │                                                              │
  │  ┌──────────────────────────────────────────────────────┐   │
  │  │              OFF-HEAP (não gerenciado pelo GC)        │   │
  │  │                                                       │   │
  │  │  DirectByteBuffer  │  Unsafe.allocateMemory()        │   │
  │  │  MemorySegment     │  mmap()/FileChannel.map()       │   │
  │  │                                                       │   │
  │  │  Vantagem: GC não varre → sem GC pressure            │   │
  │  │  Risco: leak silencioso → OOM nativo / crash         │   │
  │  └──────────────────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────────┘

Custo de acesso:
  Java heap: L1/L2/L3/RAM dependendo de localidade
  Off-heap:  sem GC overhead, mas sem otimizações de JIT baseadas em GC
```

---

## 3. Mecânica Interna

### 3.1 DirectByteBuffer: off-heap gerenciado pelo GC via Cleaner

```java
// Alocação:
ByteBuffer direct = ByteBuffer.allocateDirect(1024 * 1024);  // 1 MB off-heap

// Internamente:
// 1. ByteBuffer Java object vive no heap (referência + metadados: ~80 bytes)
// 2. Memória nativa (1 MB) alocada via malloc/mmap
// 3. Cleaner registrado via PhantomReference
//    Quando o objeto Java é GC'd, Cleaner chama Deallocator.run()
//    que executa: unsafe.freeMemory(address)
```

**Armadilha do Cleaner:** a memória nativa só é liberada quando o objeto Java wrapper é GC'd. Se você alocar muitos DirectByteBuffers e o GC não rodar (heap com espaço), a memória nativa acumula até crash nativo.

```java
// PROBLEMA: loop de alocação sem GC intermediário
for (int i = 0; i < 10_000; i++) {
    ByteBuffer buf = ByteBuffer.allocateDirect(1024 * 1024);  // 1 MB
    process(buf);
    // buf fica unreachable mas GC não rodou → 10 GB de nativa acumulados!
}

// SOLUÇÃO 1: chamar GC explicitamente (NÃO recomendado em produção)
System.gc();  // solicita GC, não garante

// SOLUÇÃO 2: reutilizar buffers (pool)
// SOLUÇÃO 3: usar MemorySegment com close() explícito (moderno)
```

**Monitorar memória direta:**

```bash
# JVM flag para limitar memória direta:
-XX:MaxDirectMemorySize=2g  # limitar a 2 GB de off-heap direto

# Quando excede: java.lang.OutOfMemoryError: Direct buffer memory

# Monitorar via JMX:
# java.nio:type=BufferPool,name=direct
# → MemoryUsed (bytes), Count (número de buffers)
```

### 3.2 sun.misc.Unsafe: acesso direto a memória

```java
import sun.misc.Unsafe;
import java.lang.reflect.Field;

// Obter instância (não é pública — requer reflection ou instrumentação)
Unsafe unsafe = null;
try {
    Field f = Unsafe.class.getDeclaredField("theUnsafe");
    f.setAccessible(true);
    unsafe = (Unsafe) f.get(null);
} catch (Exception e) { throw new RuntimeException(e); }

// Alocar memória nativa:
long address = unsafe.allocateMemory(1024 * 1024);  // 1 MB

// Escrever/ler:
unsafe.putLong(address, 0x1234567890ABCDEFL);
long value = unsafe.getLong(address);

// Liberar (OBRIGATÓRIO — sem isso: leak!):
unsafe.freeMemory(address);

// CAS atômico (usado internamente por AtomicLong, VarHandle, etc.):
boolean success = unsafe.compareAndSetLong(object, fieldOffset, expected, newValue);
```

**Aplicações legítimas de Unsafe:**
- `AtomicLong.compareAndSet()` — CAS sem overhead de JNI
- `LongAdder.Striped64.Cell` — `@Contended` padding
- `DirectByteBuffer` — acesso à memória nativa
- `ObjectInputStream` — deserialização sem construtor
- `Cleaner` — liberação de recursos nativos

**Unsafe está sendo descontinuado.** JDK 17 adicionou aviso de deprecation. JDK 21+ restringiu acesso. A alternativa moderna é `VarHandle` (para operações atômicas) e `MemorySegment` (para memória nativa).

### 3.3 MemorySegment: API moderna e segura (JEP 454, JDK 22 GA)

```java
import java.lang.foreign.*;
import java.lang.foreign.MemoryLayout.*;

// ── Alocação off-heap com Arena (escopo de vida explícito) ───────────
try (Arena arena = Arena.ofConfined()) {  // arena com lifetime do try-with-resources
    // Alocar 1 MB de memória nativa
    MemorySegment segment = arena.allocate(1024 * 1024);
    
    // Escrever e ler com tipo-safety:
    segment.set(ValueLayout.JAVA_LONG, 0, 0x1234567890ABCDEFL);
    long value = segment.get(ValueLayout.JAVA_LONG, 0);
    
    // Ao sair do try-with-resources: memória LIBERADA imediatamente!
    // Sem esperar GC. Sem leak possível.
}
// ← memória liberada aqui, deterministically

// ── MemoryLayout: layout estruturado de C structs ──────────────────
StructLayout pointLayout = MemoryLayout.structLayout(
    ValueLayout.JAVA_DOUBLE.withName("x"),
    ValueLayout.JAVA_DOUBLE.withName("y")
);

VarHandle xHandle = pointLayout.varHandle(PathElement.groupElement("x"));
VarHandle yHandle = pointLayout.varHandle(PathElement.groupElement("y"));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment point = arena.allocate(pointLayout);
    xHandle.set(point, 0L, 3.14);
    yHandle.set(point, 0L, 2.71);
    
    System.out.println("x = " + xHandle.get(point, 0L));
    System.out.println("y = " + yHandle.get(point, 0L));
}
```

### 3.4 Arena: controle de lifetime explícito

```java
// Arena.ofConfined(): thread-confinada, liberação determinista
// Arena.ofShared():   multi-thread, liberação determinista  
// Arena.ofAuto():     GC-gerenciada (como DirectByteBuffer mas explícita)

// Para alocações de vida longa com pooling manual:
class OffHeapPool implements AutoCloseable {
    private final Arena arena = Arena.ofShared();
    private final long blockSize;
    private final Queue<MemorySegment> freeList = new ConcurrentLinkedQueue<>();
    
    OffHeapPool(long blockSize, int initialCapacity) {
        this.blockSize = blockSize;
        for (int i = 0; i < initialCapacity; i++) {
            freeList.add(arena.allocate(blockSize));
        }
    }
    
    MemorySegment acquire() {
        MemorySegment seg = freeList.poll();
        return seg != null ? seg : arena.allocate(blockSize);
    }
    
    void release(MemorySegment seg) {
        freeList.offer(seg);
    }
    
    @Override
    public void close() {
        arena.close();  // libera TODA a memória do pool de uma vez
    }
}
```

### 3.5 mmap e zero-copy I/O

```java
// Mapear arquivo diretamente em memória (sem copiar para heap):
try (FileChannel channel = FileChannel.open(Path.of("bigfile.dat"))) {
    // MappedByteBuffer: memória mapeada (off-heap, gerenciada pelo OS)
    MappedByteBuffer mapped = channel.map(
        FileChannel.MapMode.READ_ONLY, 0, channel.size()
    );
    // Acessar como ByteBuffer — OS carrega páginas on-demand (lazy)
    // Leitura: diretamente do page cache, sem cópia para heap Java
    long value = mapped.getLong(0);
}

// Com MemorySegment (JDK 22+, mais seguro):
try (Arena arena = Arena.ofConfined();
     FileChannel channel = FileChannel.open(Path.of("bigfile.dat"))) {
    MemorySegment mapped = channel.map(
        FileChannel.MapMode.READ_ONLY, 0, channel.size(), arena
    );
    long value = mapped.get(ValueLayout.JAVA_LONG, 0);
}
// ← desmapeia ao sair
```

---

## 4. Como Observar

### Monitorar uso de memória off-heap

```bash
# Via NMT (Native Memory Tracking):
java -XX:NativeMemoryTracking=detail MyApp

# Snapshot em runtime:
jcmd <pid> VM.native_memory detail

# Output relevante:
# -    Internal (reserved=22MB, committed=22MB)
#         - DirectByteBuffer memory (allocated/freed): 12MB
# -    Other (reserved=384MB, committed=384MB)
#         - mmap() regions (memory mapped files)

# Via /proc/<pid>/smaps (Linux):
cat /proc/<pid>/smaps | grep -A 5 "rw-p 00000000 00:00"
# Regiões anônimas privadas = geralmente off-heap Java
```

### Detectar off-heap leaks

```bash
# Monitorar crescimento de RSS vs Heap usado:
# RSS cresce mas Heap estável → off-heap leak!

watch -n 5 'cat /proc/<pid>/status | grep -E "VmRSS|VmPeak"'

# Se RSS cresce 100 MB/hora mas heap estável → investigar:
# 1. DirectByteBuffer count via JMX
# 2. NMT para ver qual categoria cresce
# 3. async-profiler com -e malloc para rastrear allocações nativas
```

### async-profiler: rastrear alocações nativas

```bash
# Rastrear malloc/free (Linux perf events):
./profiler.sh -e malloc -d 60 -f offheap.html <pid>
# Mostra call stacks de alocações nativas, incluindo DirectByteBuffer.allocateDirect()
```

---

## 5. Como Medir Corretamente

### Benchmarking: heap vs off-heap

```java
// JMH: comparar alocação heap vs off-heap
@State(Scope.Benchmark)
public class MemoryBenchmark {
    
    // Off-heap persistente (alocado no @Setup, não no benchmark):
    MemorySegment offHeapBuffer;
    byte[] heapBuffer;
    Arena arena;
    
    @Setup(Level.Trial)
    public void setup() {
        arena = Arena.ofConfined();
        offHeapBuffer = arena.allocate(1024 * 1024);  // 1 MB off-heap
        heapBuffer = new byte[1024 * 1024];           // 1 MB no heap
    }
    
    @TearDown(Level.Trial)
    public void tearDown() {
        arena.close();
    }
    
    @Benchmark
    public long readOffHeap() {
        long sum = 0;
        for (long i = 0; i < 1024 * 1024; i += 8) {
            sum += offHeapBuffer.get(ValueLayout.JAVA_LONG, i);
        }
        return sum;
    }
    
    @Benchmark
    public long readOnHeap() {
        long sum = 0;
        for (int i = 0; i < heapBuffer.length; i += 8) {
            // Simular leitura de long de byte[]:
            sum += ((long)heapBuffer[i] << 56) | ((long)heapBuffer[i+1] << 48);  // etc.
        }
        return sum;
    }
}
// Resultado esperado: off-heap similar a heap para leituras sequenciais
// Off-heap ganha em: ausência de GC pressure quando buffer é de vida longa
```

---

## 6. Tuning & Decisões

### Quando usar off-heap

```
✓ Buffers de rede grandes e de vida longa (Netty direct buffers)
✓ Caches de objetos que não precisam de GC scanning (cache de imagens)
✓ Dados mapeados em arquivo (read-only, random access)
✓ Compartilhamento de memória entre processos Java (/tmp/shmem.dat + mmap)
✓ Objetos com tempo de vida determinístico e previsível

✗ Objetos de curta duração (o overhead de off-heap > benefício)
✗ Dados que precisam de graph traversal do GC (referências para heap)
✗ Ambientes onde JDK < 22 (MemorySegment GA)
✗ Código que não pode usar try-with-resources corretamente
```

### Configurar `MaxDirectMemorySize`

```bash
# Calcular: máximo de DirectByteBuffers que o sistema pode ter simultaneamente
# = max_connections × buffer_size_por_connection

# Exemplo: servidor com 10K conexões, 64 KB por buffer:
# MaxDirectMemorySize = 10_000 × 65_536 = 655 MB → arredondar para 1 GB

-XX:MaxDirectMemorySize=1g

# Monitorar utilização para ajustar:
# Se consistently < 50%: reduzir (libera memória para heap)
# Se constantly > 80%: aumentar ou investigar leak
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Alocar DirectByteBuffer em hot path

```java
// ERRADO: alocar buffer em cada request (como se fosse objeto heap normal)
void handleRequest(Request req) {
    ByteBuffer buf = ByteBuffer.allocateDirect(req.size());  // alocação nativa!
    // ... usar buf ...
    // buf não é explicitamente liberado → espera GC para liberar nativa
}
// Com 10K req/s: 10K alocações nativas/s, GC não acompanha → OOM nativo

// CORRETO: pool de buffers reutilizáveis
ByteBuffer buf = bufferPool.acquire();
try {
    handleRequest(req, buf);
} finally {
    buf.clear();
    bufferPool.release(buf);
}
```

### Anti-pattern 2: Usar Unsafe.allocateMemory sem freeMemory

```java
// ERRADO: malloc sem free
long addr = unsafe.allocateMemory(1024 * 1024);
process(addr);
// ← sem freeMemory → memory leak nativo permanente!

// CORRETO: sempre liberar no finally
long addr = unsafe.allocateMemory(1024 * 1024);
try {
    process(addr);
} finally {
    unsafe.freeMemory(addr);
}

// OU: usar MemorySegment (libera automaticamente no try-with-resources)
```

### Anti-pattern 3: Misturar referências heap com off-heap

```java
// ERRADO: armazenar referências Java em memória off-heap
MemorySegment seg = arena.allocate(8);
seg.set(ValueLayout.JAVA_LONG, 0, objectRef.hashCode());  // apenas primitive OK
// Não é possível armazenar uma referência Java em off-heap de forma segura!
// GC não conhece essa referência e pode mover/coletar o objeto

// CORRETO: armazenar apenas primitivos em off-heap
// Se precisar de referência: manter index/ID e lookup em array heap
Object[] onHeapObjects = new Object[capacity];
MemorySegment offHeapIndex = arena.allocate(capacity * 4L);
// offHeapIndex[i] = int index into onHeapObjects[]
```

---

## 8. War Stories

### "10 GB de off-heap leak num sistema de mensagens"

Sistema de messaging com Netty alocava `PooledDirectByteBuf` para cada mensagem mas nem sempre os liberava explicitamente. Netty usa `ReferenceCount` — cada buffer tem um contador, e quando chega a zero é retornado ao pool ou liberado.

O código tinha um caminho de erro que fazia `throw exception` sem chamar `buf.release()`. Cada mensagem com erro (5% do volume) vazava 64 KB off-heap. A 100K msg/s e 5% de erro: 5.000 × 64 KB = 320 MB/min de leak. Em 30 minutos: 10 GB. Processo matado pelo OOM killer do kernel.

Diagnóstico: `async-profiler -e malloc` mostrou callstack com `PoolChunk.allocate` crescendo continuamente. Fix: `try-finally` em todos os caminhos de processamento de mensagem.

### "Chronicle Map eliminou 8 GB de GC scanning"

Um serviço de cache mantinha 50M entradas em um `ConcurrentHashMap` no heap. Cada entrada: ~200 bytes = 10 GB no heap. G1 GC varria 10 GB a cada Young GC, causando pauses de 150-300ms frequentes.

Migração para Chronicle Map (off-heap, memory-mapped): entradas serializadas em binário e armazenadas em arquivo mapeado em memória. Heap liberado de 10 GB para 500 MB (objetos Java vivos). GC passou a varrer apenas 500 MB. Young GC pauses: 150ms → 8ms. Full GC eliminado completamente.

---

## 9. Lab Prático

```java
import java.lang.foreign.*;
import java.nio.ByteBuffer;
import java.util.concurrent.TimeUnit;

/**
 * Lab: DirectByteBuffer vs MemorySegment vs Heap
 *
 * Compile: javac --enable-preview --release 22 OffHeapLab.java
 * Run:     java  --enable-preview OffHeapLab
 *
 * Para monitorar memória nativa durante execução:
 *   jcmd <pid> VM.native_memory summary
 *   cat /proc/<pid>/status | grep VmRSS
 */
public class OffHeapLab {
    
    static final int SIZE = 64 * 1024 * 1024;  // 64 MB
    static final int ITERATIONS = 10;
    
    // ── Experimento 1: Ciclo de vida de DirectByteBuffer ─────────────────
    static void directByteBufferLifecycle() throws Exception {
        System.out.println("=== DirectByteBuffer: lifecycle ===");
        
        long rss1 = getCurrentRSS();
        System.out.printf("RSS antes: %.0f MB%n", rss1 / 1e6);
        
        // Alocar 10 × 64 MB sem liberar explicitamente
        var buffers = new java.util.ArrayList<ByteBuffer>();
        for (int i = 0; i < 10; i++) {
            buffers.add(ByteBuffer.allocateDirect(SIZE));
            // Escrever algo para forçar o OS a alocar as páginas
            buffers.get(i).putLong(0, i);
        }
        
        long rss2 = getCurrentRSS();
        System.out.printf("RSS após alocar 10×64MB direto: %.0f MB (+%.0f MB)%n",
            rss2 / 1e6, (rss2 - rss1) / 1e6);
        
        // Liberar referências Java e forçar GC:
        buffers.clear();
        System.gc();
        Thread.sleep(1000);  // aguardar Cleaner
        
        long rss3 = getCurrentRSS();
        System.out.printf("RSS após GC: %.0f MB (%.0f MB liberados)%n",
            rss3 / 1e6, (rss2 - rss3) / 1e6);
        System.out.println();
    }
    
    // ── Experimento 2: MemorySegment com Arena (determinista) ────────────
    static void memorySegmentDeterministic() throws Exception {
        System.out.println("=== MemorySegment + Arena: liberação determinista ===");
        
        long rss1 = getCurrentRSS();
        System.out.printf("RSS antes: %.0f MB%n", rss1 / 1e6);
        
        // Bloco com Arena: memória liberada exatamente ao sair
        try (Arena arena = Arena.ofConfined()) {
            var segments = new java.util.ArrayList<MemorySegment>();
            for (int i = 0; i < 10; i++) {
                MemorySegment seg = arena.allocate(SIZE);
                seg.set(ValueLayout.JAVA_LONG, 0, i);
                segments.add(seg);
            }
            
            long rss2 = getCurrentRSS();
            System.out.printf("RSS com Arena ativa: %.0f MB (+%.0f MB)%n",
                rss2 / 1e6, (rss2 - rss1) / 1e6);
        }  // ← Arena fechada: memória liberada AQUI, deterministicamente
        
        long rss3 = getCurrentRSS();
        System.out.printf("RSS após arena.close(): %.0f MB (-%.0f MB)%n",
            rss3 / 1e6, (getCurrentRSS() - rss3 + getCurrentRSS() - rss1) / 1e6);
        // Nota: a liberação é imediata, sem esperar GC
        System.out.println();
    }
    
    // ── Experimento 3: Performance read/write ────────────────────────────
    static void performanceBenchmark() throws Exception {
        System.out.println("=== Performance: Heap vs DirectByteBuffer vs MemorySegment ===");
        
        byte[] heapBuf = new byte[SIZE];
        ByteBuffer directBuf = ByteBuffer.allocateDirect(SIZE);
        
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment segment = arena.allocate(SIZE);
            
            // Warmup
            for (int i = 0; i < 3; i++) {
                benchmarkHeap(heapBuf);
                benchmarkDirect(directBuf);
                benchmarkSegment(segment);
            }
            
            // Medir
            long heapTime = benchmarkHeap(heapBuf);
            long directTime = benchmarkDirect(directBuf);
            long segmentTime = benchmarkSegment(segment);
            
            System.out.printf("Heap array (byte[]):       %8.1f ms%n", heapTime / 1e6);
            System.out.printf("DirectByteBuffer:          %8.1f ms%n", directTime / 1e6);
            System.out.printf("MemorySegment (Arena):     %8.1f ms%n", segmentTime / 1e6);
            System.out.printf("%n");
            System.out.printf("Throughput Heap:     %.1f GB/s%n", 
                SIZE / (double) heapTime * 1e9 / 1e9);
            System.out.printf("Throughput Direct:   %.1f GB/s%n",
                SIZE / (double) directTime * 1e9 / 1e9);
            System.out.printf("Throughput Segment:  %.1f GB/s%n",
                SIZE / (double) segmentTime * 1e9 / 1e9);
        }
    }
    
    static long benchmarkHeap(byte[] buf) {
        long t0 = System.nanoTime();
        long sum = 0;
        for (int i = 0; i < buf.length; i++) { buf[i] = (byte)i; sum += buf[i]; }
        return System.nanoTime() - t0;
    }
    
    static long benchmarkDirect(ByteBuffer buf) {
        buf.clear();
        long t0 = System.nanoTime();
        long sum = 0;
        for (int i = 0; i < buf.capacity(); i++) { buf.put(i, (byte)i); sum += buf.get(i); }
        return System.nanoTime() - t0;
    }
    
    static long benchmarkSegment(MemorySegment seg) {
        long t0 = System.nanoTime();
        long sum = 0;
        for (long i = 0; i < SIZE; i++) {
            seg.set(ValueLayout.JAVA_BYTE, i, (byte)i);
            sum += seg.get(ValueLayout.JAVA_BYTE, i);
        }
        return System.nanoTime() - t0;
    }
    
    static long getCurrentRSS() {
        try {
            String content = new String(
                java.nio.file.Files.readAllBytes(
                    java.nio.file.Path.of("/proc/self/status")));
            for (String line : content.split("\n")) {
                if (line.startsWith("VmRSS:")) {
                    return Long.parseLong(line.split("\\s+")[1]) * 1024;
                }
            }
        } catch (Exception e) { /* Windows ou permissão */ }
        return 0;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Off-Heap Memory Lab ===");
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println();
        
        directByteBufferLifecycle();
        memorySegmentDeterministic();
        performanceBenchmark();
        
        System.out.println("✓ Lab concluído.");
        System.out.println("\nPróximos passos:");
        System.out.println("  - Monitorar com: jcmd <pid> VM.native_memory summary");
        System.out.println("  - Rastrear alocações nativas: ./profiler.sh -e malloc -d 30 <pid>");
        System.out.println("  - Testar pool de MemorySegments reutilizáveis");
    }
}
```

---

## 10. Leitura Canônica

- **JEP 454** — Foreign Function & Memory API (Java 22 GA) — spec completa
- **JEP 370/383/393/412** — Incubating versions do Foreign Memory API — histórico de evolução
- **Netty ByteBuf documentation** — implementação de pool off-heap em produção
- **Chronicle Map** — exemplo open-source de off-heap map (github.com/OpenHFT/Chronicle-Map)
- **Panama Project** (openjdk.java.net/projects/panama) — roadmap e demos

---

## 11. Auto-Avaliação

1. Por que `ByteBuffer.allocateDirect()` pode causar `OutOfMemoryError: Direct buffer memory` mesmo com heap Java com espaço disponível?
2. O que é o Cleaner e como ele é usado internamente pelo `DirectByteBuffer`?
3. Qual é a vantagem de `Arena.ofConfined()` sobre `DirectByteBuffer` para gerenciamento de lifetime de memória off-heap?
4. Por que não é possível armazenar referências Java (ponteiros para objetos no heap) em memória off-heap de forma segura?
5. Em que cenário off-heap é claramente superior a on-heap? Em que cenário é inferior?

<details>
<summary>Gabarito</summary>

1. `ByteBuffer.allocateDirect()` aloca memória nativa (fora do heap Java) via `malloc`/`mmap`. O limite de memória direta é controlado por `-XX:MaxDirectMemorySize` (default: igual a `-Xmx`). Se muitos DirectByteBuffers são alocados e os wrappers Java não foram coletados pelo GC (heap ainda tem espaço → GC não pressiona), a memória nativa acumula até exceder `MaxDirectMemorySize`, lançando OOM mesmo com heap disponível.

2. O Cleaner é um mecanismo de `PhantomReference`: quando o objeto wrapper `DirectByteBuffer` se torna phantom-reachable (após o GC marcar o objeto como morto mas antes de finalizá-lo), uma thread de limpeza (`java.lang.ref.Cleaner`) executa o `Deallocator.run()` registrado, que chama `unsafe.freeMemory(address)` para liberar a memória nativa correspondente. Esse mecanismo garante que a memória nativa seja liberada eventualmente, mas apenas após um ciclo de GC que colete o wrapper.

3. `Arena.ofConfined()` libera toda a memória gerenciada por ela imediatamente quando `arena.close()` é chamado (através de `try-with-resources`), de forma determinista e sem esperar o GC. O `DirectByteBuffer` depende do Cleaner que só roda após um GC coletar o wrapper Java — que pode demorar indefinidamente se o heap tem espaço. O `Arena` também garante que nenhuma referência a segmentos alocados por ele pode ser usada após `close()` (lança exceção se tentar), prevenindo use-after-free.

4. O GC do Java mantém um mapa de todas as referências no heap para rastrear quais objetos estão vivos e pode mover objetos durante compactação (G1, ZGC, Shenandoah). Se uma referência Java é armazenada em memória off-heap, o GC não a vê, então: (a) o GC pode coletar o objeto mesmo que haja essa referência "escondida" (use-after-free); (b) se o GC mover o objeto durante compactação, o endereço na memória off-heap se torna inválido (dangling pointer). Por isso, off-heap deve conter apenas dados primitivos; referências a objetos Java devem ser mantidas em estruturas no heap.

5. Off-heap é claramente superior para: buffers de longa vida que causam GC pressure significativa (caches grandes, buffers de rede persistentes), dados que podem ser compartilhados entre processos via mmap, acesso a arquivos grandes de forma lazy (mmap). Off-heap é inferior para: objetos de curta duração onde o overhead de alocação nativa supera o custo do GC jovem; código onde TLAB bump-pointer allocation (heap) é O(1) e extremamente rápido vs syscall de malloc (off-heap); objetos que precisam de referências cruzadas com objetos heap (a mistura é complexa e propensa a bugs).

</details>
