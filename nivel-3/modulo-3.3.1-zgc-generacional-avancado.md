# Módulo 3.3.1 — ZGC Generacional Avançado

> **Pré-requisitos:** 2.3.3 (ZGC e Shenandoah), 2.3.1 (G1 internals), 2.3.4 (allocation profiling)
> **Tempo estimado:** 5 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 3 — Advanced

## 1. Por que isto importa

O ZGC não-generacional (JDK 11-20) atingia pauses de < 1ms com heaps de TB. Mas tinha uma limitação: tratar todos os objetos igualmente, varrer toda a heap em cada ciclo. O throughput era inferior ao G1 para workloads de alta taxa de alocação.

**Generational ZGC** (JEP 439, GA no JDK 21) aplica a hipótese geracional ao ZGC: objetos jovens são coletados separadamente e com mais frequência. O resultado é: pauses de < 1ms **E** throughput competitivo com G1. Para sistemas com SLO de P99 < 10ms e alta taxa de alocação, o Generational ZGC é o coletor ideal no JDK 21.

---

## 2. Modelo Mental

```
ZGC Generacional (JDK 21+):

  Heap
  ┌─────────────────────────────────────────────────────┐
  │            OLD Generation (objetos velhos)           │
  │  ┌─────────┐ ┌─────────┐ ┌─────────┐              │
  │  │ Region  │ │ Region  │ │ Region  │  ...          │
  │  │  old    │ │  old    │ │  large  │              │
  │  └─────────┘ └─────────┘ └─────────┘              │
  │  Coletado: Minor GC 10-100× mais raro              │
  │                                                     │
  │            YOUNG Generation (objetos novos)          │
  │  ┌─────────┐ ┌─────────┐ ┌─────────┐              │
  │  │ Region  │ │ Region  │ │ Region  │  ...          │
  │  │  young  │ │  young  │ │  young  │              │
  │  └─────────┘ └─────────┘ └─────────┘              │
  │  Coletado: Minor GC frequente (a cada 50-200ms)    │
  └─────────────────────────────────────────────────────┘

Colored Pointers (revisitado com 2 gerações):
  Bits 0-41:  Endereço virtual (42 bits → 4 TB de heap)
  Bit 42:     Finalizable (objeto está finalizando)
  Bit 43:     Remapped (ponteiro atualizado para nova localização)
  Bit 44:     Marked1 (marcado em ciclo atual)
  Bit 45:     Marked0 (marcado em ciclo anterior)
  Bits 46-63: Não usados

  Com Generational ZGC, bits adicionais rastreiam geração:
  (implementação interna — transparente para o código Java)
```

---

## 3. Mecânica Interna

### 3.1 Concurrent GC sem pauses: como ZGC garante < 1ms

A chave do ZGC é que **nenhum trabalho de GC requer parar todas as threads Java** (exceto por brevíssimos momentos de sincronização):

```
Fases do ZGC (generational minor cycle):

  ┌─────────────────────────────────────────────────────────┐
  │ STW: Pause Mark Start (~0.5ms)                           │
  │   - Iniciar marcação: varrer roots (thread stacks, etc.) │
  │   - Ativar load barriers para novas referências         │
  └─────────────────────────────────────────────────────────┘
           │
           ▼ (concurrent — threads Java rodam normalmente)
  ┌─────────────────────────────────────────────────────────┐
  │ Concurrent: Mark (1-100ms, proporcional a heap young)    │
  │   - GC threads varrem o grafo de referências             │
  │   - Load barriers registram novas referências criadas    │
  │   - Concurrent com threads Java em execução              │
  └─────────────────────────────────────────────────────────┘
           │
           ▼
  ┌─────────────────────────────────────────────────────────┐
  │ STW: Pause Mark End (~0.5ms)                             │
  │   - Finalizar marcação: processar referencias pendentes  │
  └─────────────────────────────────────────────────────────┘
           │
           ▼ (concurrent)
  ┌─────────────────────────────────────────────────────────┐
  │ Concurrent: Relocate (move objetos vivos para nova loc.) │
  │   - Enquanto threads Java rodam, ZGC move objetos        │
  │   - Ponteiros antigos: interceptados por load barrier    │
  │     e atualizados on-the-fly (self-healing pointer)      │
  └─────────────────────────────────────────────────────────┘
```

### 3.2 Load Barriers: o mecanismo que permite GC concurrent

A mágica do ZGC é a **load barrier**: código inserido pelo JIT em cada leitura de ponteiro de objeto. Quando uma thread Java lê uma referência, a barreira verifica se o ponteiro está atualizado:

```
// Código Java:
Object obj = myArray[i];

// Com ZGC load barrier (gerado pelo JIT C2/GraalVM):
Object raw_ptr = myArray[i];           // leitura bruta
if (raw_ptr.colored_bits != EXPECTED): // verificar bits do ponteiro colorido
    raw_ptr = zgc_barrier_slow(raw_ptr); // atualizar o ponteiro (rare!)
Object obj = raw_ptr;
```

A verificação é uma única instrução de compare em x86 (testq) — overhead de < 1 ns por acesso a referência no caminho rápido (sem GC ativo). No caminho lento (GC ativo + ponteiro não remapped), a barreira atualiza o ponteiro. Este "self-healing" significa que ponteiros antigos se atualizam automaticamente na primeira leitura após relocação.

### 3.3 Generacional: por que o throughput melhora

No ZGC não-generacional, cada ciclo de GC precisava varrer **toda a heap** — incluindo objetos velhos que provavelmente não morreram. Com gerações:

```
Minor GC (coleta Young Generation):
  - Varre apenas os ~10-20% de heap jovem
  - Duração concurrent phase: proporcional ao tamanho young
  - Frequência: a cada 50-200ms (alta alocação) ou mais raro
  
Major GC (coleta Old + Young):
  - Varre toda a heap
  - Muito mais raro que Minor GC
  - Threshold: quando old generation atinge IHOP-like threshold

Throughput improvement:
  - 90% do GC concurrent work é em young generation (pequena)
  - Threads Java têm menos interferência de barreiras durante Major GC
  → Throughput 10-40% melhor que ZGC não-generacional para high-alloc workloads
```

### 3.4 Remembered Sets no ZGC Generacional

Para coleta do Young Generation sem varrer Old, ZGC precisa de **remembered sets** para rastrear referências de Old → Young (como G1):

```
Card Table: bitmap com 1 bit por 512 bytes de heap
  - Write barrier: quando objeto old escreve referência para objeto young:
    card_table[address / 512] = dirty
    
  - Durante Minor GC: processar dirty cards no old generation
    (igual ao G1, mas concurrent!)
```

ZGC usa **store barriers** (write barriers) além das load barriers para manter o remembered set. Overhead adicional em writes de referências.

### 3.5 Flags e configuração

```bash
# Habilitar ZGC Generacional (JDK 21+):
-XX:+UseZGC -XX:+ZGenerational

# JDK 23+: ZGC Generacional é o padrão ao usar -XX:+UseZGC
# (ZGC não-generacional será descontinuado)

# Configuração de heap:
-Xms<size> -Xmx<size>        # heap mínimo e máximo
-XX:ZCollectionInterval=120   # forçar Major GC a cada 120s (0=desabilitado)
-XX:ZAllocationSpikeTolerance=2.0  # tolerance para spikes de alocação (default: 2.0)

# Young generation sizing (automático por padrão):
-XX:ZYoungGCThreads=N        # threads de GC para minor GC
-XX:ZOldGCThreads=N          # threads de GC para major GC

# Diagnóstico:
-Xlog:gc*:file=zgc.log:time,uptime:filecount=5,filesize=50m
```

### 3.6 Interpretar logs do ZGC Generacional

```
[2024-01-15T10:23:45.123][gc,start] GC(42) Garbage Collection (Young)
[2024-01-15T10:23:45.124][gc     ] GC(42) Pause Mark Start    0.234ms
[2024-01-15T10:23:45.156][gc     ] GC(42) Concurrent Mark     32.145ms
[2024-01-15T10:23:45.156][gc     ] GC(42) Pause Mark End      0.189ms
[2024-01-15T10:23:45.180][gc     ] GC(42) Concurrent Relocate 24.023ms
[2024-01-15T10:23:45.180][gc,heap] GC(42) Young heap: 512M→64M
[2024-01-15T10:23:45.180][gc,heap] GC(42) Old heap:   2048M→2048M  (não coletou old)
[2024-01-15T10:23:45.180][gc    ] GC(42) GC time: 1.2% (meta: < 10%)
```

**Métricas chave:**
- `Pause Mark Start`: < 1ms (deve ser sempre < 2ms)
- `Pause Mark End`: < 1ms
- `Concurrent Mark`: proporcional ao heap young vivo
- `GC time`: percentual do tempo total em GC (meta: < 10%)
- Young heap reduction: indica quantidade de garbage coletado

---

## 4. Como Observar

### JFR events específicos do ZGC

```bash
java -XX:+UseZGC -XX:+ZGenerational \
     -XX:StartFlightRecording=filename=zgc.jfr,settings=profile \
     MyApp

# Eventos relevantes:
# jdk.ZGCGarbagelCollection: duração de cada ciclo
# jdk.ZAllocationStall:      threads pausadas por allocation stall (heap cheia)
# jdk.ZPageAllocation:       alocação de nova page de ZGC
```

### ZGC statistics

```bash
# JVM flags para log detalhado:
-Xlog:gc+heap=debug -Xlog:gc+marking=debug

# jcmd em runtime:
jcmd <pid> GC.heap_info

# Detectar allocation stalls (GC não acompanha alocação):
# grep "Allocation Stall" no GC log
# Stalls frequentes = heap muito pequeno ou allocation rate muito alto
```

---

## 5. Como Medir Corretamente

### P99 de pause com ZGC vs G1

```bash
# Coletar pauses ZGC do log:
grep "Pause Mark" zgc.log | awk '{print $NF}' | tr -d 'ms' | sort -n | \
    awk 'BEGIN{c=0} {a[c++]=$1} END{
        print "P50:", a[int(c*0.50)]"ms"
        print "P99:", a[int(c*0.99)]"ms" 
        print "Max:", a[c-1]"ms"
    }'

# Comparar com G1:
grep "GC(" g1.log | grep "Pause" | awk '{print $NF}' > g1_pauses.txt
# Mesma análise de percentis
```

### Allocation rate vs GC capacity

```bash
# Verificar se ZGC acompanha a taxa de alocação:
# allocation_rate < zgc_collection_throughput = OK
# allocation_rate > zgc_collection_throughput = stalls!

# Do log ZGC:
# Alocado antes do GC: Young heap: 512M
# Tempo do ciclo completo: ~56ms
# Allocation rate suportada: 512 MB / 56 ms ≈ 9 GB/s
# Se aplicação aloca > 9 GB/s: stalls vão ocorrer
```

---

## 6. Tuning

### Dimensionar heap para ZGC Generacional

```
Regra para ZGC Generacional:
  Heap mínimo para evitar stalls = alocated_during_GC_cycle × safety_margin
  
  Se application aloca X MB/s e Minor GC demora T ms:
  Young generation size >= X × T / 1000 × 3  (fator 3 de safety)
  
  Exemplo:
  X = 2 GB/s, T = 50ms
  Young size >= 2000 * 0.050 * 3 = 300 MB
  
  Com -Xmx8g: young generation automático ≈ 20% = 1.6 GB → OK
  
  Se young gen muito pequena: frequência de GC alta (mais overhead)
  Se young gen muito grande: ciclos mais longos (mais concurrent work)
```

### ZGC Generacional vs G1: quando escolher

```
Escolher ZGC Generacional quando:
  ✓ SLO: P99 < 5ms (G1 pode ter pauses de 50-200ms)
  ✓ Heap > 4 GB (ZGC escala melhor)
  ✓ JDK 21+ disponível
  ✓ CPU disponível para concurrent GC threads

Manter G1 quando:
  ✓ Throughput > latência (workloads batch)
  ✓ Heap < 4 GB (G1 mais eficiente para heaps pequenos)
  ✓ Aplicação com poucas alocações (ZGC overhead de barriers desnecessário)
  ✓ CPU muito restrito (ZGC usa mais CPU para barreiras e concurrent marking)
```

### Flags de emergência: allocation stalls

```bash
# Se ocorrem allocation stalls: aumentar heap ou reduzir allocation rate
# Diagnóstico rápido:
grep "Allocation Stall" zgc.log | wc -l  # contar stalls
# > 0 = heap sub-dimensionado para a carga

# Opções:
# 1. Aumentar -Xmx
# 2. Aumentar ZAllocationSpikeTolerance (default 2.0)
-XX:ZAllocationSpikeTolerance=3.0  # mais tolerância a picos de alocação

# 3. Usar alocação pró-ativa:
-XX:+ZProactive  # ZGC inicia GC preventivamente antes de ficar cheio
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Usar ZGC não-generacional em JDK 21+

```bash
# EVITAR em JDK 21+:
-XX:+UseZGC  # sem +ZGenerational usa o antigo (non-gen)

# CORRETO: sempre habilitar Generational no JDK 21:
-XX:+UseZGC -XX:+ZGenerational

# JDK 23+: ZGenerational é default quando UseZGC
```

### Anti-pattern 2: Heap fixo muito próximo do live set

```bash
# ERRADO: live set = 6 GB, Xmx = 7 GB
# ZGC precisa de espaço livre para concurrent copying!
# Sem espaço: allocation stalls frequentes

# Regra: Xmx >= live_set × 2.5 para ZGC Generacional
# (G1 pode funcionar com live_set × 1.5)

# CORRETO:
# live set = 6 GB → Xmx >= 15 GB para ZGC sem stalls
```

### Anti-pattern 3: CPU insuficiente para concurrent GC

```bash
# ZGC usa threads concorrentes que competem com threads de aplicação:
# Se CPU está saturada: concurrent marking atrasa → stalls

# Monitorar:
# cpu usage de threads ZGC: jcmd <pid> Thread.dump | grep ZGC
# Se ZGC threads em RUNNABLE mas demorando muito: CPU starvation

# Fix: aumentar cpu.limits em container ou reduzir application threads
```

---

## 8. War Stories

### "ZGC Generacional: de 200ms P99 para 0.8ms"

Serviço de recomendação com heap de 32 GB, G1GC. P99 de latência: 200ms (GC pauses dominavam). Migração para ZGC Generacional (JDK 21):

```
Antes (G1GC):
  Young GC pause P50: 40ms, P99: 180ms
  Mixed GC pause P50: 80ms, P99: 220ms
  Frequency: 1 GC a cada 8 segundos

Depois (ZGC Generacional):
  Pause Mark Start P50: 0.3ms, P99: 0.8ms
  Concurrent concurrent: invisível para aplicação
  Frequency: Minor GC a cada 150ms, Major a cada 30 min
```

O P99 de latência da API caiu de 200ms para 8ms (o restante era processamento real). Throughput: +15% (menos tempo em GC overhead).

### "Allocation stalls por heap sizing errado"

Migração de G1 para ZGC Generacional feita sem ajustar o heap. Antes: `-Xmx16g`. Após migração, allocation stalls frequentes degradavam latência de forma imprevisível.

Diagnóstico: live set = 8 GB, Xmx = 16 GB (2× — adequado para G1, insuficiente para ZGC). ZGC Generacional precisa de mais espaço livre para concurrent copying.

Fix: `-Xmx32g` (4× live set). Allocation stalls eliminados. Alternativa: reduzir allocation rate pela aplicação (Módulo 2.3.4).

---

## 9. Lab Prático

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

/**
 * Lab: ZGC Generacional - observar comportamento com alta alocação
 *
 * Executar com G1GC e comparar com ZGC Generacional:
 *
 * G1GC:
 *   java -XX:+UseG1GC -Xms4g -Xmx4g -XX:+AlwaysPreTouch \
 *        -Xlog:gc*:file=g1.log:time:filecount=3,filesize=50m \
 *        ZGCGenerationalLab
 *
 * ZGC Generacional:
 *   java -XX:+UseZGC -XX:+ZGenerational -Xms4g -Xmx8g \
 *        -Xlog:gc*:file=zgc.log:time:filecount=3,filesize=50m \
 *        ZGCGenerationalLab
 *
 * Analisar pauses:
 *   grep "Pause" g1.log | awk '{print $NF}' | tr -d ms | sort -n | tail -20
 *   grep "Pause" zgc.log | awk '{print $NF}' | tr -d ms | sort -n | tail -20
 */
public class ZGCGenerationalLab {
    
    static final int N_THREADS = Runtime.getRuntime().availableProcessors();
    static final AtomicLong totalAllocated = new AtomicLong();
    static final AtomicLong maxLatency = new AtomicLong();
    static volatile boolean running = true;
    
    // Simula carga com alta taxa de alocação e objetos de vida variada
    static class WorkerThread implements Runnable {
        final List<byte[]> longLived = new ArrayList<>();
        final Random rng = new Random();
        
        @Override
        public void run() {
            while (running) {
                long start = System.nanoTime();
                
                // 90%: alocação de curta duração (young generation)
                for (int i = 0; i < 100; i++) {
                    byte[] shortLived = new byte[1024 + rng.nextInt(4096)];
                    // Usar os bytes para evitar DCE
                    shortLived[0] = (byte) i;
                    totalAllocated.addAndGet(shortLived.length);
                }
                
                // 10%: manter referência (promoção para old generation)
                if (rng.nextInt(10) == 0) {
                    byte[] promoted = new byte[64 * 1024];  // 64 KB sobrevive
                    longLived.add(promoted);
                    totalAllocated.addAndGet(promoted.length);
                    
                    // Limpar 50% dos antigos para simular turnover
                    if (longLived.size() > 100) {
                        longLived.subList(0, 50).clear();
                    }
                }
                
                // Medir latência desta iteração (inclui stalls de GC)
                long latency = System.nanoTime() - start;
                maxLatency.accumulateAndGet(latency, Math::max);
            }
        }
    }
    
    // Monitor de latência: mede impacto de pauses de GC
    static class LatencyMonitor implements Runnable {
        final long intervalNs = 1_000_000;  // 1ms
        
        @Override
        public void run() {
            long lastTime = System.nanoTime();
            long iterations = 0;
            long totalPause = 0;
            long maxPause = 0;
            
            while (running) {
                long now = System.nanoTime();
                long elapsed = now - lastTime;
                long expected = intervalNs;
                long pause = Math.max(0, elapsed - expected);
                
                if (pause > 5_000_000) {  // > 5ms: provável GC pause
                    System.out.printf("  [GC Pause detected] %.1f ms%n", pause / 1e6);
                }
                
                totalPause += pause;
                maxPause = Math.max(maxPause, pause);
                iterations++;
                lastTime = now;
                
                if (iterations % 5000 == 0) {
                    double allocGB = totalAllocated.get() / 1e9;
                    System.out.printf("  Alloc: %.1f GB | Max pause: %.1f ms | "
                        + "Avg pause: %.2f ms%n",
                        allocGB, maxPause / 1e6, (totalPause / 1e6) / iterations);
                    maxPause = 0;
                    totalPause = 0;
                    iterations = 0;
                }
                
                try { Thread.sleep(0, (int) intervalNs); }
                catch (InterruptedException e) { break; }
            }
        }
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== ZGC Generacional Lab ===");
        System.out.println("GC: " + java.lang.management.ManagementFactory
            .getGarbageCollectorMXBeans().stream()
            .map(java.lang.management.GarbageCollectorMXBean::getName)
            .reduce("", (a, b) -> a + " " + b).trim());
        System.out.printf("Threads: %d | Runtime: 60 segundos%n", N_THREADS);
        System.out.println();
        System.out.println("Monitorando pauses de GC (> 5ms)...");
        System.out.println();
        
        Runtime.getRuntime().addShutdownHook(new Thread(() -> running = false));
        
        // Iniciar monitor de latência
        Thread monitor = new Thread(new LatencyMonitor(), "latency-monitor");
        monitor.setDaemon(true);
        monitor.start();
        
        // Iniciar workers
        List<Thread> workers = new ArrayList<>();
        for (int i = 0; i < N_THREADS; i++) {
            Thread t = new Thread(new WorkerThread(), "worker-" + i);
            workers.add(t);
            t.start();
        }
        
        // Rodar por 60 segundos
        Thread.sleep(60_000);
        running = false;
        
        for (Thread t : workers) t.join(5000);
        
        System.out.printf("%n=== Resultado ===%n");
        System.out.printf("Total alocado: %.2f GB%n", totalAllocated.get() / 1e9);
        System.out.printf("Allocation rate: %.2f GB/s%n", 
            totalAllocated.get() / 1e9 / 60.0);
        System.out.printf("Max latência observada: %.1f ms%n", 
            maxLatency.get() / 1e6);
        
        System.out.println("\nAnalisar os logs GC para distribuição completa de pauses.");
    }
}
```

**Roteiro:**
1. Execute com G1GC e ZGC Generacional (ver flags acima)
2. Compare os logs de GC: frequência e duração das pauses
3. Compare o "Max latência observada" entre os dois
4. Experimente com heaps diferentes: `-Xmx4g` (tight) vs `-Xmx8g` (folga)
5. Observe allocation stalls com heap tight + ZGC

---

## 10. Leitura Canônica

- **JEP 439** — Generational ZGC — spec e rationale
- **Per Lidén & Stefan Karlsson** — "ZGC: A Scalable Low-Latency Garbage Collector" (JVM Language Summit 2018)
- **OpenJDK src/hotspot/share/gc/z/** — código-fonte do ZGC
- **Stefan Karlsson blog posts** — análise de performance ZGC generacional com benchmarks

---

## 11. Auto-Avaliação

1. O que é uma "load barrier" no ZGC e por que ela permite que o GC mova objetos enquanto threads Java executam?
2. Por que o ZGC Generacional tem melhor throughput que o ZGC não-generacional para workloads com alta taxa de alocação?
3. O que é um "allocation stall" no ZGC e como diagnosticá-lo?
4. Por que o ZGC precisa de mais memória livre (headroom) que o G1 para operar sem stalls?
5. Em que cenário você preferiria G1 sobre ZGC Generacional, mesmo no JDK 21?

<details>
<summary>Gabarito</summary>

1. A load barrier é código inserido pelo JIT em cada leitura de ponteiro de objeto. Quando o código Java faz `obj = array[i]`, a barreira verifica os bits coloridos do ponteiro: se o ponteiro não foi remapped (objeto foi movido pelo GC), a barreira invoca o "slow path" que atualiza o ponteiro para o novo endereço. No caminho rápido (sem GC ativo ou objeto já remapped), é uma única instrução de test (~1 ns). Isso permite "self-healing": threads Java automaticamente atualizam ponteiros stale na primeira leitura após realocação, sem precisar de pause para atualizar todos os ponteiros.

2. No ZGC não-generacional, cada ciclo de GC varre toda a heap — incluindo objetos velhos que raramente morrem. Com gerações, os Minor GCs coletam apenas a young generation (pequena fração do heap), terminando em menos tempo e com menos interferência às threads Java. Como 90% dos objetos morrem jovens, a maior parte do garbage é coletada por Minor GCs rápidos. Major GCs (toda a heap) ficam muito mais raros. Menos tempo gasto em concurrent marking → menos carga de CPU das barreiras e GC threads → mais throughput para a aplicação.

3. Um allocation stall ocorre quando uma thread Java tenta alocar um objeto mas não há região disponível na young generation — o ZGC ainda está processando o ciclo anterior e a heap está cheia. A thread fica em espera até o GC liberar espaço. Sintoma: latência esporádica alta, piores que as pauses normais do ZGC. Diagnóstico: `grep "Allocation Stall" zgc.log`. Causas: heap muito pequeno, allocation rate muito alta, ou `ZAllocationSpikeTolerance` baixo.

4. O ZGC opera copiando objetos vivos de regiões "from" para regiões "to" enquanto as threads Java continuam executando. Para isso, precisa haver regiões "to" livres para receber os objetos enquanto o concurrent relocate ocorre. Se o heap está quase cheio (live set ≈ Xmx), não há espaço para regiões "to" → stalls. G1 usa compactação in-place para parte do trabalho e tem menor necessidade de "headroom". Regra prática: ZGC precisa de Xmx ≥ live_set × 2.5-3×, vs G1 que funciona com Xmx ≥ live_set × 1.5×.

5. Preferir G1 sobre ZGC Generacional (mesmo JDK 21) quando: (a) throughput é mais crítico que latência — G1 tem overhead menor de barreiras para aplicações com pouca alocação; (b) heap é pequeno (< 4 GB) — ZGC tem overhead fixo de colored pointers e concurrent threads que não se justifica em heaps pequenos; (c) CPU é muito restrita — ZGC usa mais CPU para concurrent marking e barreiras; (d) aplicação tem pouquíssimas alocações — o overhead das load barriers de ZGC não tem retorno se não há pressure de GC.

</details>
