# Módulo 3.7.1 — io_uring e Zero-Copy I/O: Kernel Bypass para JVM

## 1. Motivação

O modelo tradicional de I/O em Java (NIO, Netty com epoll/kqueue) faz múltiplas syscalls por operação e copia dados entre kernel space e user space. Para servidores de ultra-alta performance (100K+ conexões, throughputs de 10Gbps), isso se torna o bottleneck.

**io_uring** (Linux 5.1+) é uma interface I/O assíncrona de alto desempenho que elimina a maioria das syscalls via ring buffers compartilhados entre kernel e user space. **Zero-copy** elimina as cópias de dados. Juntos, permitem throughput de I/O próximo ao teórico do hardware.

Este módulo cobre io_uring internals, zero-copy com `sendfile`/`splice`, e como Netty usa io_uring para JVM.

---

## 2. Modelo Mental

```
I/O TRADICIONAL (NIO epoll):
  
  App Java              Kernel
    │                     │
    ├── epoll_wait()  ───→│ (syscall #1 - espera eventos)
    │◄── eventos ─────────┤
    ├── read() ────────→  │ (syscall #2 - lê dados)
    │  [copy: kernel buf → user buf]
    │◄── dados ───────────┤
    ├── process data      │
    ├── write() ───────→  │ (syscall #3 - escreve)
    │  [copy: user buf → kernel buf]
    └────────────────────→│

io_uring:
  ┌──────────────────────────────┐
  │  Submission Queue (SQ)       │  ← app escreve requests aqui
  │  Completion Queue (CQ)       │  ← kernel escreve completions aqui
  │  (shared memory! sem cópia)  │
  └──────────────────────────────┘
  
  App Java                    Kernel
    │                           │
    ├── escreve SQE em SQ ───→  │ (sem syscall! escrita em memória)
    ├── io_uring_enter() ──────→│ (1 syscall para submeter N ops!)
    │◄── processa no background─┤
    ├── lê CQE de CQ ─────────←┤ (sem syscall! leitura de memória)
    
  Resultado: N operações com 1 syscall (ou zero com SQ polling)
```

---

## 3. Mecânica Interna

### 3.1 io_uring Internals

```
Arquitetura:
  1. io_uring_setup(): cria ring buffers compartilhados (mmap)
     - Submission Queue (SQ): app escreve SQEs
     - Completion Queue (CQ): kernel escreve CQEs
     - SQ Array: índices no SQE array
  
  2. SQE (Submission Queue Entry, 64 bytes):
     - opcode: IORING_OP_READ, WRITE, ACCEPT, CONNECT, etc.
     - fd: file descriptor
     - addr: buffer address
     - len: buffer length
     - offset: file offset (para READV, etc.)
     - user_data: cookie para correlacionar com CQE
  
  3. CQE (Completion Queue Entry, 16 bytes):
     - user_data: mesmo cookie do SQE
     - res: resultado (bytes lidos/escritos, ou error code)
     - flags: metadados adicionais
  
  4. io_uring_enter(): submete SQEs e/ou espera por CQEs
     - Com flags IORING_ENTER_SQ_WAKEUP: acorda SQ polling thread
     
  5. SQPOLL mode (avançado):
     - Thread de kernel mantém SQ ativa em spin
     - App escreve SQE → kernel detecta SEM syscall
     - Para workloads de extremo baixo latência (100K+ IOPS)
     - Requer privilégios ou CAP_SYS_NICE
```

### 3.2 Zero-Copy

```
Cópia tradicional (read + write):
  Disco → Kernel buffer (DMA)
  Kernel buffer → User space buffer (CPU copy)
  User space buffer → Kernel socket buffer (CPU copy)
  Kernel socket buffer → NIC (DMA)
  
  Total: 2 CPU copies! (user→kernel, kernel→user)

sendfile(2): zero CPU copy para file→socket
  Disco → Kernel buffer (DMA)
  Kernel buffer → NIC (DMA)
  (sem CPU copy!)
  
  Linux sendfile:
  ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
  
  Limitação: apenas file → socket, sem transformação

splice(2): mais geral que sendfile
  - Qualquer fd com pipes
  - file → pipe → socket
  
io_uring + zero-copy:
  IORING_OP_SEND_ZC (JDK 21+/Netty 4.2):
  - Enfileira send sem copiar: kernel usa buffer do user diretamente
  - App recebe notificação quando kernel terminou com o buffer
  - Elimina cópia user→kernel
```

### 3.3 Netty + io_uring

```java
// Netty implementa io_uring via netty-transport-native-io_uring
// Suporte completo desde Netty 4.2 (em final-incubation 4.1.x)

// Dependência (pom.xml):
// <dependency>
//   <groupId>io.netty</groupId>
//   <artifactId>netty-transport-native-io_uring</artifactId>
//   <version>4.1.100.Final</version>
//   <classifier>linux-x86_64</classifier>
// </dependency>

// Configuração do servidor com io_uring:
EventLoopGroup bossGroup = new IOUringEventLoopGroup(1);   // accept
EventLoopGroup workerGroup = new IOUringEventLoopGroup();   // I/O

ServerBootstrap bootstrap = new ServerBootstrap();
bootstrap.group(bossGroup, workerGroup)
    .channel(IOUringServerSocketChannel.class)  // ← io_uring channel!
    .childHandler(new ChannelInitializer<IOUringSocketChannel>() {
        @Override
        protected void initChannel(IOUringSocketChannel ch) {
            ch.pipeline()
                .addLast(new HttpServerCodec())
                .addLast(new MyHttpHandler());
        }
    })
    // Configurações io_uring específicas:
    .option(IOUringChannelOption.SO_BACKLOG, 4096)
    .option(IOUringChannelOption.TCP_FASTOPEN, 5);

// Verificar disponibilidade de io_uring em runtime
if (IOUring.isAvailable()) {
    System.out.println("io_uring disponível! Versão kernel: " + 
        IOUring.unavailabilityCause() == null ? "OK" : IOUring.unavailabilityCause());
} else {
    System.out.println("io_uring não disponível: " + IOUring.unavailabilityCause());
    // Fallback: EpollEventLoopGroup
}
```

### 3.4 Java NIO File Channel + transferTo (sendfile)

```java
// transferTo: usa sendfile/splice em sistemas que suportam
import java.nio.channels.*;
import java.io.*;
import java.net.*;

// Servidor de arquivo com zero-copy
public class ZeroCopyFileServer {
    
    static void serveFile(SocketChannel client, Path file) throws IOException {
        try (FileChannel fileChannel = FileChannel.open(file)) {
            long size = fileChannel.size();
            
            // transferTo: zero-copy quando possível (sendfile no Linux)
            // Kernel copia diretamente file → socket sem passar por user space
            long transferred = 0;
            while (transferred < size) {
                transferred += fileChannel.transferTo(
                    transferred,            // offset no arquivo
                    size - transferred,     // bytes restantes
                    client                  // destino: socket
                );
            }
        }
    }
    
    // Comparação: sem zero-copy
    static void serveFileTraditional(SocketChannel client, Path file) throws IOException {
        ByteBuffer buffer = ByteBuffer.allocateDirect(65536);  // Direct buffer (kernel-space)
        try (FileChannel fileChannel = FileChannel.open(file)) {
            while (fileChannel.read(buffer) > 0) {  // copy: disk → kernel → JVM
                buffer.flip();
                client.write(buffer);  // copy: JVM → kernel → NIC
                buffer.clear();
            }
        }
        // 2 CPU copies por chunk!
    }
}
```

---

## 4. Observar

### 4.1 Medir Syscalls com strace

```bash
# Contar syscalls durante operação de I/O
strace -c -p $(pgrep java) -e trace=network 2>&1 | tail -20
# Output: tabela com % tempo, calls, por syscall

# Com io_uring: menos read/write, mais io_uring_enter
# Sem io_uring: muitos epoll_wait + read + write

# Medir com perf stat
perf stat -p $(pgrep java) -e syscalls:sys_enter_read,syscalls:sys_enter_write \
    -- sleep 10
```

### 4.2 io_uring Metrics via /proc

```bash
# io_uring statistics por processo
ls /proc/$(pgrep java)/fdinfo/ | head -5
# Encontrar FDs que são io_uring rings:
for fd in /proc/$(pgrep java)/fdinfo/*; do
    grep -l "sq_" "$fd" 2>/dev/null && echo "$fd is io_uring"
done

# io_uring stats globais
cat /proc/$(pgrep java)/io_uring_workers  # worker threads
```

---

## 5. Medir

### 5.1 ZeroCopyBenchmark

```java
// ZeroCopyBenchmark.java
// Compara: traditional copy vs transferTo(sendfile) vs Direct Buffer

import java.nio.*;
import java.nio.channels.*;
import java.nio.file.*;
import java.net.*;
import java.io.*;
import java.util.concurrent.*;

public class ZeroCopyBenchmark {
    
    static final int FILE_SIZE = 100 * 1024 * 1024;  // 100MB test file
    static final int ITERATIONS = 100;
    
    public static void main(String[] args) throws Exception {
        // Criar arquivo de teste
        Path testFile = Files.createTempFile("benchmark", ".dat");
        byte[] data = new byte[FILE_SIZE];
        Files.write(testFile, data);
        testFile.toFile().deleteOnExit();
        
        System.out.printf("Arquivo de teste: %dMB%n", FILE_SIZE / 1024 / 1024);
        System.out.println("Benchmarking I/O patterns...\n");
        
        // Benchmark 1: Traditional heap buffer copy
        long heapMs = benchmarkHeapCopy(testFile);
        System.out.printf("Heap buffer copy:   %,dms (%,d MB/s)%n",
            heapMs, (long)(ITERATIONS * FILE_SIZE / 1024.0 / 1024.0 / (heapMs / 1000.0)));
        
        // Benchmark 2: Direct buffer (reduz uma cópia)
        long directMs = benchmarkDirectCopy(testFile);
        System.out.printf("Direct buffer copy: %,dms (%,d MB/s)%n",
            directMs, (long)(ITERATIONS * FILE_SIZE / 1024.0 / 1024.0 / (directMs / 1000.0)));
        
        // Benchmark 3: transferTo (zero-copy via sendfile)
        long transferMs = benchmarkTransferTo(testFile);
        System.out.printf("transferTo (zero-copy): %,dms (%,d MB/s)%n",
            transferMs, (long)(ITERATIONS * FILE_SIZE / 1024.0 / 1024.0 / (transferMs / 1000.0)));
        
        System.out.printf("%nSpeedup zero-copy vs heap: %.2f×%n", (double)heapMs / transferMs);
    }
    
    static long benchmarkHeapCopy(Path file) throws Exception {
        return measure(() -> {
            try (ServerSocketChannel server = ServerSocketChannel.open();
                 SocketChannel client = SocketChannel.open()) {
                server.bind(null);
                client.connect(server.getLocalAddress());
                SocketChannel conn = server.accept();
                
                try (FileChannel fc = FileChannel.open(file)) {
                    ByteBuffer buf = ByteBuffer.allocate(65536); // heap
                    while (fc.read(buf) > 0) {
                        buf.flip();
                        conn.write(buf);
                        buf.clear();
                    }
                }
                conn.close();
            }
        });
    }
    
    static long benchmarkDirectCopy(Path file) throws Exception {
        return measure(() -> {
            try (ServerSocketChannel server = ServerSocketChannel.open();
                 SocketChannel client = SocketChannel.open()) {
                server.bind(null);
                client.connect(server.getLocalAddress());
                SocketChannel conn = server.accept();
                
                try (FileChannel fc = FileChannel.open(file)) {
                    ByteBuffer buf = ByteBuffer.allocateDirect(65536); // direct
                    while (fc.read(buf) > 0) {
                        buf.flip();
                        conn.write(buf);
                        buf.clear();
                    }
                }
                conn.close();
            }
        });
    }
    
    static long benchmarkTransferTo(Path file) throws Exception {
        return measure(() -> {
            try (ServerSocketChannel server = ServerSocketChannel.open();
                 SocketChannel client = SocketChannel.open()) {
                server.bind(null);
                client.connect(server.getLocalAddress());
                SocketChannel conn = server.accept();
                
                try (FileChannel fc = FileChannel.open(file)) {
                    long size = fc.size();
                    long transferred = 0;
                    while (transferred < size) {
                        transferred += fc.transferTo(transferred, size - transferred, conn);
                    }
                }
                conn.close();
            }
        });
    }
    
    static long measure(IORunnable op) throws Exception {
        // Warm-up
        for (int i = 0; i < 5; i++) op.run();
        
        long start = System.currentTimeMillis();
        for (int i = 0; i < ITERATIONS; i++) op.run();
        return System.currentTimeMillis() - start;
    }
    
    @FunctionalInterface
    interface IORunnable { void run() throws Exception; }
}
```

---

## 6. Tuning

### 6.1 Configurações Netty para io_uring

```java
// Netty io_uring tuning
IOUringEventLoopGroup workerGroup = new IOUringEventLoopGroup(
    Runtime.getRuntime().availableProcessors()  // 1 thread por CPU
);

ServerBootstrap bootstrap = new ServerBootstrap()
    .group(bossGroup, workerGroup)
    .channel(IOUringServerSocketChannel.class)
    // Socket options de alta performance
    .childOption(ChannelOption.SO_RCVBUF, 1024 * 1024)     // 1MB receive buffer
    .childOption(ChannelOption.SO_SNDBUF, 1024 * 1024)     // 1MB send buffer
    .childOption(ChannelOption.TCP_NODELAY, true)            // desabilita Nagle
    .childOption(ChannelOption.SO_KEEPALIVE, true)
    // io_uring específico: ringsize (potência de 2)
    // IOUringEventLoopGroup usa queue_depth por padrão
    ;

// Para verificar que io_uring está ativo:
bootstrap.channel(IOUringServerSocketChannel.class);
// Se IOUring.isAvailable() == false → Exception ao criar o channel
// Fallback gracioso:
Class<? extends ServerChannel> channelClass = IOUring.isAvailable() 
    ? IOUringServerSocketChannel.class 
    : EpollServerSocketChannel.class;
```

### 6.2 Buffer Sizing para Alto Throughput

```java
// Para alto throughput: buffers maiores = menos overhead de syscall
// Trade-off: latência vs throughput

// Latência baixa: buffers pequenos (dados enviados rapidamente)
.childOption(ChannelOption.SO_SNDBUF, 4096)    // 4KB
.childOption(ChannelOption.WRITE_BUFFER_WATER_MARK, 
    new WriteBufferWaterMark(8 * 1024, 16 * 1024))

// Alto throughput: buffers grandes (amortiza overhead por byte)
.childOption(ChannelOption.SO_SNDBUF, 4 * 1024 * 1024)  // 4MB
.childOption(ChannelOption.SO_RCVBUF, 4 * 1024 * 1024)  // 4MB
```

---

## 7. Anti-Patterns

### 7.1 Heap ByteBuffer para I/O de Alto Volume

```java
// RUIM: HeapByteBuffer em I/O path → cópia extra (heap → off-heap → kernel)
ByteBuffer buffer = ByteBuffer.allocate(65536);  // heap
channel.read(buffer);   // Java: heap buffer, mas NIO internamente usa off-heap!
                         // = cópia extra: off-heap temp → heap buffer → app

// BOM: DirectByteBuffer → zero cópia entre JVM e kernel
ByteBuffer buffer = ByteBuffer.allocateDirect(65536);  // direct/off-heap
channel.read(buffer);   // dados vão direto para DirectByteBuffer sem cópia extra
```

### 7.2 Usar io_uring sem Verificar Suporte

```java
// io_uring requer Linux 5.1+
// Em kernels mais antigos ou não-Linux: fallback necessário!

// RUIM:
EventLoopGroup group = new IOUringEventLoopGroup();  // NullPointerException em não-Linux!

// BOM: verificar e fallback
EventLoopGroup group;
if (IOUring.isAvailable()) {
    group = new IOUringEventLoopGroup();
    log.info("Using io_uring for I/O");
} else {
    log.warn("io_uring unavailable: {}, falling back to epoll/kqueue",
        IOUring.unavailabilityCause().getMessage());
    group = Epoll.isAvailable() ? new EpollEventLoopGroup() : new NioEventLoopGroup();
}
```

---

## 8. War Stories

### 8.1 10Gbps com Zero-Copy

**Contexto:** Serviço de distribuição de conteúdo (CDN-like) em Java. Servindo arquivos de 1-10GB. Com NIO tradicional: 3.2Gbps saturando CPUs. Hardware era capaz de 10Gbps.

**Diagnóstico:**
```bash
perf stat -p $(pgrep java) -- sleep 10
# Performance counter stats:
#   page-faults: 12,345,678  ← muito alto!
#   LLC-loads-misses: 45%    ← memória sendo copiada frequentemente
```

**Fix: sendfile via transferTo**
```java
// Antes:
ByteBuffer buf = ByteBuffer.allocateDirect(1 << 16);
while (fileChannel.read(buf) > 0) { socketChannel.write(buf.flip()); buf.clear(); }

// Depois:
fileChannel.transferTo(0, fileChannel.size(), socketChannel);
```

**Resultado:**
- CPU: 85% → 15%
- Throughput: 3.2Gbps → 9.7Gbps (limite prático do 10GbE NIC)
- Page faults: 12M/s → 100K/s

**Lição:** Para file serving, `transferTo` é sempre melhor que read+write. Sem exceções.

---

## 9. Lab Prático

**Setup:**
```bash
# Verificar suporte io_uring no kernel
uname -r  # deve ser >= 5.1 para io_uring básico, >= 5.6 para IORING_OP_PROVIDE_BUFFERS
ls /sys/kernel/debug/tracing/events/io_uring/  # io_uring tracepoints

# Instalar Netty com io_uring
# Adicionar ao pom.xml a dependência netty-transport-native-io_uring
```

**Exercícios:**
1. Execute `ZeroCopyBenchmark` — qual o speedup de `transferTo` vs heap buffer?
2. Use `strace -c` para contar syscalls com cada approach — veja a diferença
3. Configure Netty com io_uring e compare throughput com NIO padrão via wrk
4. Use bpftrace para monitorar `io_uring_enter` syscalls durante o benchmark

---

## 10. Leitura Canônica

- **Jens Axboe — Efficient IO with io_uring** (kernel.dk/io_uring.pdf — paper original)
- **Lord of the io_uring** (unixism.net — série de tutoriais excelente)
- **Netty io_uring documentation:** netty.io/wiki/native-transports.html
- **Linux man page: io_uring(7)** — referência completa
- **Brendan Gregg — Linux Performance Analysis in 60 seconds** — tools relevantes

---

## 11. Auto-Avaliação

1. Quais são as duas principais vantagens de io_uring sobre epoll + read/write?
2. Por que `ByteBuffer.allocateDirect()` é preferível a `allocate()` para I/O de alto volume?
3. O que `FileChannel.transferTo()` faz internamente em Linux e por que é zero-copy?
4. Qual a diferença entre SQPOLL mode e o modo padrão do io_uring?
5. Em quais sistemas operacionais io_uring está disponível?

<details>
<summary>Gabarito</summary>

1. **(a) Menos syscalls**: com epoll clássico, cada operação requer múltiplas syscalls (epoll_wait, read, write). io_uring permite submeter múltiplas operações com uma única chamada a `io_uring_enter()`, ou zero syscalls em SQPOLL mode. **(b) Sem cópia de descriptores**: epoll retorna file descriptors e você precisa fazer syscalls separadas para cada operação. io_uring usa Submission Queue Entries (SQEs) escritas diretamente pelo user space em memória compartilhada, sem syscall de envio individual.

2. `ByteBuffer.allocate()` cria um buffer na heap Java (gerenciada pelo GC). Quando NIO faz I/O com esse buffer, o JDK internamente aloca um buffer temporário off-heap (direto), copia os dados heap→off-heap, e faz a syscall. Isso é uma cópia extra por operação. `allocateDirect()` cria o buffer diretamente em memória fora da heap Java (via `malloc` ou `mmap`), sem o GC. A syscall de I/O pode usar esse buffer diretamente sem cópia intermediária.

3. `FileChannel.transferTo()` usa a syscall `sendfile(2)` no Linux quando o destino é um SocketChannel. `sendfile` instrui o kernel a copiar dados de um file descriptor (arquivo) para outro (socket) sem passar pelo user space. O kernel usa DMA (Direct Memory Access) para transferir do storage para o buffer de kernel, e depois para a NIC, sem envolver a CPU para copiar bytes. A CPU não toca nos dados — daí "zero-copy" (zero CPU copy, ainda há cópias DMA).

4. **Modo padrão**: a aplicação escreve SQEs no submission queue e chama `io_uring_enter()` para notificar o kernel. Uma syscall submete múltiplos requests. **SQPOLL mode**: uma thread de kernel é criada que fica em spin loop monitorando o submission queue. A aplicação escreve SQEs diretamente — o kernel detecta a mudança sem syscall (polling via memória compartilhada). Latência mínima (sem overhead de syscall), mas consome uma CPU dedicada. Requer privilégios elevados. Ideal para situações onde a aplicação gera continuamente muitos requests de I/O.

5. io_uring é específico do kernel Linux, disponível a partir da versão 5.1 (APIs básicas). Não está disponível no macOS, Windows, ou BSDs. Para portabilidade, é necessário fallback: kqueue (macOS/BSD) ou IOCP (Windows) para plataformas não-Linux. Netty abstrai isso: `IOUringEventLoopGroup` apenas em Linux, com fallback para `EpollEventLoopGroup` (Linux) ou `KQueueEventLoopGroup` (macOS) ou `NioEventLoopGroup` (universal).

</details>
