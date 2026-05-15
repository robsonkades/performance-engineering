# Módulo 4.5.3 — Trading Systems: Latência Determinística e Kernel Bypass

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Compreender as técnicas de engenharia de latência usadas em sistemas de trading de alta frequência
- Configurar JVM para latência determinística: GC-free paths, pré-alocação e pre-touching
- Implementar comunicação inter-processo de baixa latência via Chronicle Queue e Aeron
- Medir e interpretar histogramas de latência HDR para análise de jitter
- Aplicar técnicas de kernel bypass (DPDK, RDMA) e entender quando valem o custo

**Pré-requisitos:** Módulos 3.5.1 (lock-free), 3.5.2 (VarHandle), 3.3.4 (Epsilon GC)

---

## 2. O Problema da Latência Não-Determinística na JVM

### Fontes de jitter na JVM

```
Fonte                          Impacto típico        Frequência
─────────────────────────────────────────────────────────────────
GC Pause (G1GC)               10ms - 500ms          A cada ~100ms em app ativa
GC Pause (ZGC)                0.1ms - 10ms          A cada ~1s
Safepoint (JIT deopt)         1ms - 50ms            Raro mas impredizível
JIT Compilation               1ms - 100ms           Durante warmup (10-60s)
OS Context Switch             0.01ms - 1ms           Centenas por segundo
NUMA miss (cross-socket)      0.001ms - 0.01ms      Frequente sem pinning
Page fault (memória não tocada) 0.001ms - 0.1ms     Primeiro acesso
Network stack (kernel)        0.005ms - 0.1ms       Por mensagem de rede

Para trading HFT (target P99.99 < 10μs):
  - GC é o inimigo número 1
  - Context switch é o número 2
  - NUMA miss é relevante
```

### Estratégia para latência determinística

```java
// GcFreeService.java — serviço sem alocações no hot path

import org.HdrHistogram.Histogram;
import net.openhft.chronicle.queue.*;
import java.nio.ByteBuffer;

public class GcFreeOrderEngine {
    
    // Pré-alocar TUDO que será usado no hot path
    // O hot path não pode alocar → nenhum GC trigger possível
    
    // Pool de objetos reutilizáveis (object pooling)
    private final Order[] orderPool;
    private final int[] poolFreeList;
    private volatile int poolHead = 0;
    
    // Buffer de rede pré-alocado (direct ByteBuffer = fora do heap Java)
    private final ByteBuffer sendBuffer = ByteBuffer.allocateDirect(65536);
    private final ByteBuffer recvBuffer = ByteBuffer.allocateDirect(65536);
    
    // Estruturas de dados sem boxing
    private final long[] pricesBySymbol;   // long array = sem Long boxing
    private final int[] sizesBySymbol;     // int array = sem Integer boxing
    private final boolean[] dirBySymbol;   // boolean array = sem Boolean boxing
    
    // Histograma para medição de latência (com pre-alocação interna)
    private final Histogram latencyHistogram = new Histogram(3_600_000_000L, 3);
    
    // Counters sem boxing
    private long totalOrders = 0;
    private long rejectedOrders = 0;
    
    public GcFreeOrderEngine(int symbolCount, int poolSize) {
        this.orderPool = new Order[poolSize];
        this.poolFreeList = new int[poolSize];
        this.pricesBySymbol = new long[symbolCount];
        this.sizesBySymbol = new int[symbolCount];
        this.dirBySymbol = new boolean[symbolCount];
        
        // Pré-alocar todos os objetos do pool
        for (int i = 0; i < poolSize; i++) {
            orderPool[i] = new Order();
            poolFreeList[i] = i;
        }
        
        // Pre-touch: forçar page faults AGORA, não no hot path
        preTouchAll();
    }
    
    private void preTouchAll() {
        // Escrever em cada página de memória para forçar alocação física agora
        for (int i = 0; i < pricesBySymbol.length; i += 512) {  // 512 longs = 4KB page
            pricesBySymbol[i] = 0;
        }
        for (Order order : orderPool) {
            order.symbolIndex = -1;
            order.price = 0;
            order.size = 0;
        }
        
        // Pre-touch dos ByteBuffers de rede
        for (int i = 0; i < sendBuffer.capacity(); i += 4096) {
            sendBuffer.put(i, (byte) 0);
        }
    }
    
    // Hot path: chamado 100.000+ vezes por segundo
    // ZERO alocações aqui
    public void processOrder(
        int symbolIndex,    // int, não String
        long price,         // long micros, não BigDecimal
        int size,
        boolean isBuy
    ) {
        long startNs = System.nanoTime();
        
        // Pegar objeto do pool (sem new)
        int poolIndex = poolHead & (orderPool.length - 1);
        Order order = orderPool[poolIndex];
        poolHead++;
        
        // Preencher campos (sem alocação)
        order.symbolIndex = symbolIndex;
        order.price = price;
        order.size = size;
        order.isBuy = isBuy;
        order.timestamp = startNs;
        
        // Lógica de matching (sem alocações)
        if (matchOrder(order)) {
            totalOrders++;
            sendOrderConfirmation(order);  // via buffer pré-alocado
        } else {
            rejectedOrders++;
        }
        
        // Retornar ao pool
        poolHead--;
        
        long latencyNs = System.nanoTime() - startNs;
        latencyHistogram.recordValue(latencyNs);
    }
    
    private boolean matchOrder(Order order) {
        long bestPrice = pricesBySymbol[order.symbolIndex];
        // Lógica de matching sem boxing
        return order.isBuy ? order.price >= bestPrice : order.price <= bestPrice;
    }
    
    private void sendOrderConfirmation(Order order) {
        // Escrever no buffer pré-alocado (sem criar novo array)
        sendBuffer.clear();
        sendBuffer.putLong(order.timestamp);
        sendBuffer.putInt(order.symbolIndex);
        sendBuffer.putLong(order.price);
        sendBuffer.putInt(order.size);
        sendBuffer.put(order.isBuy ? (byte) 1 : (byte) 0);
        sendBuffer.flip();
        // channel.write(sendBuffer);  // write sem cópia adicional
    }
    
    public void printLatencyReport() {
        System.out.printf("""
            === Latency Report ===
            Total orders: %,d
            P50:    %,.0f ns  (%.3f ms)
            P99:    %,.0f ns  (%.3f ms)
            P99.9:  %,.0f ns  (%.3f ms)
            P99.99: %,.0f ns  (%.3f ms)
            Max:    %,.0f ns  (%.3f ms)
            %n""",
            totalOrders,
            latencyHistogram.getValueAtPercentile(50.0), latencyHistogram.getValueAtPercentile(50.0) / 1e6,
            latencyHistogram.getValueAtPercentile(99.0), latencyHistogram.getValueAtPercentile(99.0) / 1e6,
            latencyHistogram.getValueAtPercentile(99.9), latencyHistogram.getValueAtPercentile(99.9) / 1e6,
            latencyHistogram.getValueAtPercentile(99.99), latencyHistogram.getValueAtPercentile(99.99) / 1e6,
            (double) latencyHistogram.getMaxValue(), latencyHistogram.getMaxValue() / 1e6
        );
    }
    
    // Classe sem overhead: campos primitivos, sem herança desnecessária
    static final class Order {
        int symbolIndex;
        long price;
        int size;
        boolean isBuy;
        long timestamp;
    }
}
```

---

## 3. Chronicle Queue: IPC de Ultra-Baixa Latência

Chronicle Queue usa memória mapeada (mmap) para comunicação entre processos sem syscalls:

```java
// ChronicleQueueIPC.java

import net.openhft.chronicle.queue.*;
import net.openhft.chronicle.queue.impl.single.*;
import net.openhft.chronicle.wire.*;

public class ChronicleQueueExample {
    
    // Producer (sem syscall, sem cópia de memória — escreve direto no mmap)
    public static void produce(String queuePath) throws Exception {
        try (SingleChronicleQueue queue = SingleChronicleQueueBuilder.binary(queuePath)
                .rollCycle(RollCycles.FAST_HOURLY)  // arquivo por hora
                .build()) {
            
            ExcerptAppender appender = queue.acquireAppender();
            
            for (int i = 0; i < 1_000_000; i++) {
                appender.writeDocument(wire -> {
                    wire.write("orderId").int64(i);
                    wire.write("price").int64(100_000L + i);  // preço em micros
                    wire.write("size").int32(100);
                    wire.write("side").int8(1);  // 1=buy, 0=sell
                });
            }
        }
    }
    
    // Consumer (polling sem bloqueio — busyloop para mínima latência)
    public static void consume(String queuePath) throws Exception {
        try (SingleChronicleQueue queue = SingleChronicleQueueBuilder.binary(queuePath)
                .build()) {
            
            ExcerptTailer tailer = queue.createTailer();
            long processed = 0;
            
            // Busyloop: zero latência de wakeup (custo: 1 core de CPU)
            while (true) {
                if (tailer.readDocument(wire -> {
                    long orderId = wire.read("orderId").int64();
                    long price = wire.read("price").int64();
                    int size = wire.read("size").int32();
                    byte side = wire.read("side").int8();
                    // Processar sem alocações
                })) {
                    processed++;
                }
                // Sem Thread.sleep() ou LockSupport.park() — mantém latência mínima
            }
        }
    }
    
    /*
    Latências típicas da Chronicle Queue:
    - P50:    200ns (write → read, same machine)
    - P99:    800ns
    - P99.9:  2μs
    - P99.99: 10μs (raramente — cache miss ou OS jitter)
    
    vs Kafka (mesmo propósito, mas diferente escala):
    - P50:    3ms
    - P99:    15ms
    - P99.9:  50ms
    
    Chronicle Queue = comunicação intra-host ultra-rápida
    Kafka = comunicação distribuída confiável
    */
}
```

---

## 4. Aeron: Transporte de Alta Performance em Rede

```java
// AeronMessaging.java — transporte UDP de ultra-baixa latência

import io.aeron.*;
import io.aeron.driver.*;
import org.agrona.concurrent.*;

public class AeronExample {
    
    public static void main(String[] args) throws Exception {
        // Configurar media driver (processo separado ou embedded)
        MediaDriver.Context driverCtx = new MediaDriver.Context()
            .threadingMode(ThreadingMode.DEDICATED)   // threads dedicadas
            .dirDeleteOnStart(true);
        
        // Publisher (sender)
        try (MediaDriver driver = MediaDriver.launch(driverCtx);
             Aeron aeron = Aeron.connect()) {
            
            Publication pub = aeron.addPublication("aeron:udp?endpoint=localhost:20121", 1);
            
            // Buffer de mensagem pré-alocado (sem GC no hot path)
            UnsafeBuffer buffer = new UnsafeBuffer(new byte[256]);
            
            long messages = 1_000_000;
            long start = System.nanoTime();
            
            for (int i = 0; i < messages; i++) {
                // Escrever mensagem no buffer (operação de memória, sem syscall)
                buffer.putLong(0, System.nanoTime());  // timestamp
                buffer.putInt(8, i);                   // sequência
                buffer.putLong(12, 100_000L + i);      // preço em micros
                
                // Enviar — tenta sem bloqueio, faz retry em caso de backpressure
                long result;
                do {
                    result = pub.offer(buffer, 0, 20);
                } while (result < 0 && result != Publication.CLOSED);
            }
            
            long durationMs = (System.nanoTime() - start) / 1_000_000;
            System.out.printf("Enviadas %,d mensagens em %dms → %.0f msg/s%n",
                messages, durationMs, messages * 1000.0 / durationMs);
        }
    }
    
    /*
    Latências do Aeron (same-machine UDP):
    - P50:    650ns
    - P99:    2μs
    - P99.9:  5μs
    
    Latências do Aeron (cross-machine, 1Gbps):
    - P50:    65μs (RTT)
    - P99:    120μs
    - P99.9:  300μs
    
    vs Apache Kafka (cross-machine):
    - P50:    3ms
    - P99:    15ms
    
    Para comparação: Nanosecond-precision não é útil em cross-machine!
    Overhead de rede físico (1Gbps, 200 bytes) é já ~1-2μs.
    */
}
```

---

## 5. Configuração JVM para Latência Determinística

```bash
# JVM flags para trading/HFT em Java

JAVA_OPTS_HFT="\
  # GC: ZGC para pausas < 1ms, ou Epsilon para zero pausas (requer GC-free code)
  -XX:+UseZGC \
  -XX:+ZGenerational \
  -XX:ZCollectionInterval=120 \    # GC a cada 2 min, não por pressão de memória
  
  # Heap: pré-alocar e pre-touch para evitar page faults no hot path
  -Xms16g -Xmx16g \               # heap fixo (sem resize)
  -XX:+AlwaysPreTouch \           # page fault no startup, não no runtime
  
  # JIT: compilar agressivamente no startup, desabilitar recompilação
  -XX:+TieredCompilation \
  -XX:CompileThreshold=100 \      # compilar após 100 invocações (mais agressivo)
  -XX:+OptimizeStringConcat \
  
  # Safepoints: minimizar pausas de safepoint
  -XX:+UseCountedLoopSafepoints \
  -XX:LoopStripMiningIter=1000 \
  
  # Huge pages: reduz TLB misses (requer configuração do OS)
  -XX:+UseLargePages \
  -XX:LargePageSizeInBytes=2m \
  
  # OS: pinning de thread ao CPU (feito externamente, não pela JVM)
  # taskset -c 2,3 java ... (usa apenas cores 2 e 3, isolados do OS)
  
  # JFR: lightweight, sempre ligado
  -XX:StartFlightRecording=name=hft,disk=true,maxsize=256m \
"

# Configuração de OS para latência determinística:
# 1. Isolar CPUs do kernel (GRUB: isolcpus=2,3,4,5)
# 2. Desabilitar turbo boost e frequency scaling
echo "performance" > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
# 3. Desabilitar NUMA balancing
echo 0 > /proc/sys/kernel/numa_balancing
# 4. IRQ affinity: mover interrupts para CPUs não-isoladas
# /etc/irqbalance.conf: IRQBALANCE_BANNED_CPUS=f (CPUs 0-3 isoladas)
```

---

## 6. Medição com HDR Histogram

```java
// HdrLatencyMeasurement.java — medição precisa de latência de cauda

import org.HdrHistogram.*;

public class LatencyProfiler {
    
    private final Histogram histogram;
    private final long[] latencySamples;  // buffer sem allocação para hot path
    private int sampleIndex = 0;
    private static final int BATCH_SIZE = 1000;
    
    public LatencyProfiler() {
        // HDR Histogram: resolve coordinated omission
        // Range: 1ns a 1h, 3 significant digits
        this.histogram = new Histogram(1L, 3_600_000_000_000L, 3);
        this.latencySamples = new long[BATCH_SIZE];
    }
    
    // Hot path: coleta sem alocação
    public void recordSample(long latencyNs) {
        latencySamples[sampleIndex++] = latencyNs;
        if (sampleIndex >= BATCH_SIZE) {
            flushSamples();
        }
    }
    
    // Cold path: flush em batch (pode alocar)
    private void flushSamples() {
        for (int i = 0; i < sampleIndex; i++) {
            histogram.recordValue(latencySamples[i]);
        }
        sampleIndex = 0;
    }
    
    public void printReport(String title) {
        flushSamples();
        System.out.printf("""
            === %s ===
            Count: %,d
            Mean:    %,.0f ns (%.3f ms)
            P50:     %,.0f ns (%.3f ms)
            P99:     %,.0f ns (%.3f ms)
            P99.9:   %,.0f ns (%.3f ms)
            P99.99:  %,.0f ns (%.3f ms)
            P99.999: %,.0f ns (%.3f ms)
            Max:     %,.0f ns (%.3f ms)
            %n""",
            title,
            histogram.getTotalCount(),
            histogram.getMean(), histogram.getMean() / 1e6,
            pct(50), pct(50) / 1e6,
            pct(99), pct(99) / 1e6,
            pct(99.9), pct(99.9) / 1e6,
            pct(99.99), pct(99.99) / 1e6,
            pct(99.999), pct(99.999) / 1e6,
            (double) histogram.getMaxValue(), histogram.getMaxValue() / 1e6
        );
    }
    
    private double pct(double percentile) {
        return histogram.getValueAtPercentile(percentile);
    }
    
    // Salvar para análise offline
    public void saveToFile(String filename) throws Exception {
        flushSamples();
        java.nio.ByteBuffer encodedBuffer = java.nio.ByteBuffer.allocate(1024 * 1024);
        int bytesEncoded = histogram.encodeIntoCompressedByteBuffer(encodedBuffer);
        try (java.io.FileOutputStream fos = new java.io.FileOutputStream(filename)) {
            fos.write(encodedBuffer.array(), 0, bytesEncoded);
        }
    }
}
```

---

## 7. Quando NÃO Usar Técnicas de Trading

Esta seção é tão importante quanto as técnicas em si:

```
Técnica                     Custo                    Vale quando
─────────────────────────────────────────────────────────────────────
Epsilon GC                  Zero tolerância a OOM    GC-free code provado
                            Restart manual           SLA de latência P99.99 < 1ms

Object pooling              Complexidade de código   Alocações > 10M/s no hot path
                            Risk de pool starvation

Chronicle Queue             Acoplamento por arquivo  IPC intra-host, < 5μs necessário
                            Sem rede

Aeron                       Operações complexas      < 100μs P99 network necessário
                            Sem persistência         Volume > 1M msg/s

Busy-wait loop              1 core de CPU ocupado    Latência < 10μs necessária
                            Maior consumo de energia

CPU isolation (isolcpus)    Reduz paralelismo OS     SLA de jitter P99.99 < 100μs
                            Configuração kernel

Huge pages                  Configuração de OS       Heap > 4GB, profiling mostrou
                            Nem sempre melhora       TLB miss como bottleneck

Para 99% das aplicações:
  ZGC + boas práticas de alocação + HPA bem configurado
  é suficiente para SLOs de P99 < 100ms.
  
Técnicas de HFT são para:
  - Market makers, hedge funds (P99.99 < 10μs)
  - Sistemas de matching de ordens de exchanges
  - Grid trading em alta frequência
```

---

## 8. Erros Comuns

### 1. Latência em ns sem correção de coordinated omission

**Problema:** Medir latência com `System.nanoTime()` sem considerar que requisições enfileiradas esperam sem ser medidas.

**Solução:** HdrHistogram com `recordValueWithExpectedInterval()` para corrigir omissão coordenada.

### 2. GC-free code que ainda aloca em edge cases

**Problema:** Exception handling em hot path → criação de StackTrace → GC pressure.

**Solução:** Pré-criar e reutilizar Exceptions para casos esperados. Evitar `try/catch` no hot path.

### 3. Epsilon GC sem heap monitoring

**Problema:** `+UseEpsilonGC` → heap enche → `OutOfMemoryError` silencioso em produção.

**Solução:** Epsilon apenas em código 100% GC-free verificado com JFR. Monitorar heap via `/actuator/metrics/jvm.memory.used` com alerta em 70%.

---

## 9. Conexões com Outros Módulos

- **3.5.1 (Lock-Free):** CAS e estruturas lock-free são fundamentais para hot paths de trading
- **3.5.2 (VarHandle):** Ordering de memória preciso é crítico em código concurrent de trading
- **3.3.4 (Epsilon/Shenandoah):** Epsilon é o GC para código GC-free; Shenandoah para pausas mínimas
- **1.7.2 (Hardware Awareness):** NUMA, cache lines e prefetching — todos críticos para HFT

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Latência determinística exige eliminar as fontes de jitter: GC, safepoints, context switches, page faults
- Object pooling + pré-alocação + pre-touching são as três práticas fundamentais de GC-free Java
- Chronicle Queue (intra-host, mmap) e Aeron (rede, UDP) são os dois transportes de ultra-baixa latência
- HDR Histogram corrige coordinated omission — métrica obrigatória para análise de latência de cauda
- Técnicas de HFT têm custo de complexidade alto — aplicar apenas quando P99.99 < 1ms é requisito real

**Próximo módulo:** 4.6.1 — Project Valhalla: Value Types e Performance introduzirá as mudanças mais importantes do Java moderno para eliminação de overhead de boxing e memória.
