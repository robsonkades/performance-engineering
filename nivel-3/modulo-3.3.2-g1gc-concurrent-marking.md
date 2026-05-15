# Módulo 3.3.2 — G1GC: Concurrent Marking Profundo

## 1. Motivação

G1 é o GC padrão desde JDK 9 e o mais usado em produção. Mas a maioria dos engenheiros trata G1 como caixa preta: ajustam `-XX:MaxGCPauseMillis` e torcem para funcionar. Quando não funciona — mixed GC storms, humongous allocation storms, concurrent marking failures — ficam sem diagnóstico.

Este módulo abre a caixa preta. Você vai entender o algoritmo SATB, por que humongous objects são perigosos, como o remembered set (RSet) escala, e o que `GC(123) Pause Young (Mixed)` realmente significa nos logs.

**Problema real:** Serviço processando mensagens Kafka com objetos de 1-2MB por mensagem. G1 em Full GC a cada 30 minutos. Root cause: humongous allocations fragmentando o heap, impedindo concurrent marking de completar antes do próximo ciclo.

---

## 2. Modelo Mental

```
Heap G1 = 2048 regiões de tamanho igual (1-32MB cada)

┌──────────────────────────────────────────────────────────────────┐
│  E  │  E  │  S  │  O  │  O  │  H  │  H  │  H  │  F  │  O  │... │
│Eden │Eden │Surv │Old  │Old  │ Hum │ Hum │ Hum │Free │Old  │    │
└──────────────────────────────────────────────────────────────────┘
                                    ↑
                           Humongous: ≥ 50% region size
                           Ocupa regiões CONTÍGUAS
                           Alocado DIRETAMENTE em Old!

Ciclo G1 Concurrent Marking:
1. Initial Mark (STW, ~1ms)  → piggyback em Young GC
2. Root Region Scan (concurrent) → scan survivor regiões
3. Concurrent Mark (concurrent) → SATB mark todo heap
4. Remark (STW, ~1-5ms)      → finaliza mark
5. Cleanup (STW, ~1ms)       → identifica regiões 100% lixo
6. Mixed GC (múltiplas STW)  → coleta Old + Eden regiões
```

---

## 3. Mecânica Interna

### 3.1 SATB — Snapshot-At-The-Beginning

```
Invariante SATB: qualquer objeto vivo no início do marking
                 permanece vivo até o fim do marking ciclo

Problema sem SATB:
  Thread A: ptr → B → C      (A referencia B, B referencia C)
  Thread A: ptr → C          (A atualiza: agora aponta para C)
  Thread A: B = null         (remove referência de A para B)
  Concurrent Marker: vê A→C (C marcado), B nunca visto → B coletado
  MAS: app ainda tem referência a B → FALSO! Objeto vivo perdido!

Solução SATB:
  Write Barrier: toda vez que um campo é sobrescrito,
                 o VALOR ANTIGO é enfileirado no SATB buffer
  
  Thread A: ptr → B → C
  Thread A: ptr = C           → Write Barrier enfileira B
  Thread A: B = null          → Write Barrier enfileira B novamente (no-op se já enfileirado)
  Concurrent Marker: processa fila SATB → marca B como vivo
  Resultado: B sobrevive ao ciclo (mesmo que seja lixo!)
             B será coletado no PRÓXIMO ciclo
```

**Custo do SATB Write Barrier:** ~1-2ns por store de referência. Pequeno, mas onipresente.

```cpp
// Write barrier G1 (simplificado, gerado pelo JIT)
void g1_write_barrier_pre(oop* field, oop new_value) {
    if (marking_in_progress) {
        oop old_value = *field;
        if (old_value != null && !is_marked(old_value)) {
            satb_buffer.enqueue(old_value);  // preserva invariante
        }
    }
    *field = new_value;
}
```

### 3.2 Remembered Sets (RSet)

```
Problema: para coletar uma região Old, preciso saber
          quais outras regiões apontam PARA ela
          (referências inter-região = cross-region references)

Sem RSet: scanner todo o heap para encontrar ponteiros → inviável
Com RSet: cada região mantém conjunto de "quem aponta para mim"

Estrutura RSet (por região de destino):
  Coarse Set:  outras regiões (granularidade de região inteira)
  Fine Set:    cards (512 bytes) dentro dessas regiões
  Sparse Set:  map de PRT (Per Region Table) entries

Card Table: heap dividido em cards de 512 bytes
  Dirty card: card modificado desde último GC
  Post-Write Barrier: suja o card da região origem

Refinement Threads: processam dirty cards → atualizam RSets
  -XX:G1ConcRefinementThreads=N (padrão: paralelo ao app)
```

**RSet Memory Overhead:** pode ser 5-20% do heap para grafos de objetos com muitas referências inter-região.

### 3.3 Humongous Objects

```
Definição: objeto ≥ 50% do tamanho de região G1
Tamanho de região = heap / 2048 (min 1MB, max 32MB)

Alocação de Humongous:
  1. Não vai para Eden → vai DIRETO para Old
  2. Precisa de regiões CONTÍGUAS
  3. Se não há regiões contíguas suficientes → Full GC!

Perigos:
  a) Fragmentação: regiões parcialmente usadas entre humongous
  b) Sem aging: humongous objects pulam Young GC
  c) Triggering Early: humongous allocation pode disparar
     Concurrent Marking antes do G1HeapOccupancyPercent

Humongous Reclamation (JDK 8u60+, JDK 9+):
  - Se objeto humongous tem apenas referências de root
  → pode ser coletado em Young GC (sem esperar Mixed GC)
  Flag: -XX:+G1EagerReclaimHumongousObjects (padrão: true)
```

### 3.4 Mixed GC e Região Selection

```
Mixed GC: coleta Eden + Survivor + OLD regiões selecionadas

Seleção de regiões Old para Mixed GC:
  - Ordena por "garbage fraction" (lixo / tamanho total)
  - Coleta regiões com ≤ G1MixedGCLiveThresholdPercent% de dados vivos
    (skips regiões com > threshold% vivos — muito cheias, custo > benefício)
  - Para quando: lixo restante em old gen < G1HeapWastePercent% do heap
                 ou número de regiões coletadas == G1MixedGCCountTarget

Parâmetros:
  -XX:G1MixedGCCountTarget=8         (max mixed GCs por ciclo)
  -XX:G1MixedGCLiveThresholdPercent=85 (coleta região se <85% vivo)
  -XX:G1HeapWastePercent=5           (para quando 5% do heap é waste)
```

### 3.5 Concurrent Marking Failure → Full GC

```
Cenário de falha:
  1. Old region começa a encher durante concurrent marking
  2. G1 não consegue evacuar regiões suficientemente rápido
  3. Evacuation failure: objeto não cabe em destino
  4. G1 faz "in-place promotion" → objetos ficam onde estão
  5. Marking não consegue acompanhar alocação → Concurrent Marking Failure
  6. Full GC (serial, stop-the-world, pode levar segundos!)

Log indicativo:
  [GC concurrent-mark-reset-for-overflow]  ← SATB overflow
  [GC (Allocation Failure)]
  [Full GC (Allocation Failure)]  ← o pior
```

---

## 4. Observar

### 4.1 GC Log Detalhado

```bash
# Flags de logging G1
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m
-Xlog:gc+heap=debug:file=gc.log
-Xlog:gc+region=trace:file=gc.log   # verboso demais para prod

# Analisar com GCeasy ou gctoolkit
java -jar gceasy.jar < gc.log
```

### 4.2 Anatomia do Log G1

```
# Young GC normal
[0.512s][info][gc] GC(5) Pause Young (Normal) (G1 Evacuation Pause) 
                   512M->256M(1024M) 8.234ms

# Mixed GC
[1.024s][info][gc] GC(12) Pause Young (Mixed) (G1 Evacuation Pause)
                   768M->512M(1024M) 12.456ms

# Concurrent Marking
[1.500s][info][gc] GC(15) Concurrent Mark Cycle
[1.500s][info][gc] GC(15) Pause Mark Start 0.234ms  ← STW
[1.502s][info][gc] GC(15) Concurrent Mark 47.234ms
[1.549s][info][gc] GC(15) Pause Mark End 1.456ms    ← STW
[1.550s][info][gc] GC(15) Concurrent Cleanup 0.123ms ← STW
[1.551s][info][gc] GC(15) Concurrent Clear Claimed Marks 0.045ms

# Humongous allocation
[2.000s][info][gc,humongous] GC(20) Humongous allocation for object 
                              size 2097152B, new region starting at 0x...

# Full GC (alarme vermelho!)
[5.000s][info][gc] GC(50) Pause Full (Allocation Failure) 
                   1024M->512M(1024M) 3456.789ms
```

### 4.3 JFR para G1

```java
// Eventos relevantes G1 no JFR
// - jdk.GCHeapSummary
// - jdk.G1HeapRegionTypeChange
// - jdk.OldObjectSample (vazamentos)
// - jdk.GarbageCollection

// Via jcmd
jcmd <pid> JFR.start duration=60s filename=g1.jfr
// Abrir no JDK Mission Control → GC tab → G1 Region Heat Map
```

---

## 5. Medir

### 5.1 Métricas Críticas G1

```bash
# Parsing GC log para métricas
python3 << 'EOF'
import re
import sys
from collections import defaultdict
from statistics import mean, quantiles

gc_pauses = []
mixed_pauses = []
full_gc_count = 0
humongous_count = 0
concurrent_failures = 0

with open('gc.log') as f:
    for line in f:
        # Young/Mixed pauses
        m = re.search(r'Pause Young \((\w+)\).*?(\d+\.\d+)ms', line)
        if m:
            pause_type = m.group(1)
            pause_ms = float(m.group(2))
            gc_pauses.append(pause_ms)
            if pause_type == 'Mixed':
                mixed_pauses.append(pause_ms)
        
        # Full GC
        if 'Pause Full' in line:
            full_gc_count += 1
            m = re.search(r'(\d+\.\d+)ms', line)
            if m:
                gc_pauses.append(float(m.group(1)))
        
        # Humongous
        if 'Humongous allocation' in line:
            humongous_count += 1
        
        # Concurrent failure
        if 'concurrent-mark-reset-for-overflow' in line:
            concurrent_failures += 1

if gc_pauses:
    qs = quantiles(gc_pauses, n=100)
    print(f"Young/Mixed GC pauses: {len(gc_pauses)}")
    print(f"  P50: {qs[49]:.1f}ms  P95: {qs[94]:.1f}ms  P99: {qs[98]:.1f}ms")
    print(f"  Max: {max(gc_pauses):.1f}ms")

print(f"Full GC count: {full_gc_count} {'⚠️ CRITICAL' if full_gc_count > 0 else '✓'}")
print(f"Humongous allocations: {humongous_count} {'⚠️ HIGH' if humongous_count > 100 else '✓'}")
print(f"Concurrent marking failures: {concurrent_failures} {'⚠️' if concurrent_failures > 0 else '✓'}")
EOF
```

### 5.2 Heap Region Utilization via JFR

```java
// G1HeapRegionAnalyzer.java
import jdk.jfr.consumer.*;
import java.nio.file.*;
import java.util.*;

public class G1HeapRegionAnalyzer {
    public static void main(String[] args) throws Exception {
        Map<String, Long> regionCounts = new HashMap<>();
        
        try (RecordingFile rf = new RecordingFile(Path.of("g1.jfr"))) {
            while (rf.hasMoreEvents()) {
                RecordedEvent event = rf.readEvent();
                if (event.getEventType().getName().equals("jdk.G1HeapRegionTypeChange")) {
                    String to = event.getString("to");
                    regionCounts.merge(to, 1L, Long::sum);
                }
            }
        }
        
        System.out.println("Region transitions:");
        regionCounts.entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .forEach(e -> System.out.printf("  %-20s: %,d%n", e.getKey(), e.getValue()));
    }
}
```

---

## 6. Tuning

### 6.1 Tuning Progressivo G1

```bash
# PASSO 1: Baseline — deixe G1 aprender sozinho
-XX:+UseG1GC
-Xms4g -Xmx4g  # heapsize fixo (evita expansion overhead)
-XX:MaxGCPauseMillis=200  # meta de pausa (G1 tenta honrar)

# PASSO 2: Se concurrent marking falha frequentemente
# → Trigger marking mais cedo (padrão: 45% heap ocupado)
-XX:G1HeapOccupancyPercent=35  # começa marking mais cedo

# PASSO 3: Se humongous allocations são problema
# → Aumentar tamanho de região (reduz chance de objeto ser "humongous")
# Padrão: heap/2048. Para heap 4GB → 2MB região
# Se objetos são 1-2MB → 50-100% da região → humongous!
-XX:G1HeapRegionSize=8m  # objetos < 4MB não são humongous

# PASSO 4: Se RSet overhead é alto
# → Ajustar refinement
-XX:G1RSetUpdatingPauseTimePercent=10  # % da pausa Young para update RSet
-XX:G1ConcRefinementThreads=4          # threads de refinement

# PASSO 5: Mixed GC tuning
-XX:G1MixedGCCountTarget=4    # mais GCs mixed por ciclo (mais agressivo)
-XX:G1HeapWastePercent=2      # menos waste tolerado
-XX:G1MixedGCLiveThresholdPercent=65  # coleta regiões com mais lixo

# PASSO 6: Para objetos humongous que são de curta duração
# (JDK 8u60+) — já habilitado por padrão no JDK moderno
-XX:+G1EagerReclaimHumongousObjects
```

### 6.2 Sizing para G1

```
Regra de sizing G1:
  Xmx ≥ live_set × 1.5×  (mínimo para evitar Full GC)
  Xmx ≥ live_set × 2.0×  (confortável)
  Xmx ≥ live_set × 3.0×  (se muitas humongous allocations)

Young Generation:
  Padrão: G1 ajusta dinamicamente entre G1NewSizePercent (5%)
          e G1MaxNewSizePercent (60%)
  Fixar Young se pausas Young são muito longas:
  -XX:G1NewSizePercent=20 -XX:G1MaxNewSizePercent=20

Concurrent Marking Threads:
  Padrão: 1/4 dos GC threads
  -XX:ConcGCThreads=4  # explícito se CPU é limitada
```

---

## 7. Anti-Patterns

### 7.1 Fixar -Xmn com G1

```bash
# ERRADO: -Xmn força tamanho Young fixo — anula adaptive sizing do G1
-XX:+UseG1GC -Xmn2g  # não faça isso

# CERTO: deixe G1 ajustar, ou use percentuais
-XX:G1NewSizePercent=20 -XX:G1MaxNewSizePercent=40
```

### 7.2 -XX:MaxGCPauseMillis muito baixo

```bash
# Definir 20ms quando live set é 10GB é ilusório
# G1 vai ignorar a meta quando não consegue honrá-la
# e vai gerar MAIS pausas menores tentando
-XX:MaxGCPauseMillis=20  # irrealista para heap grande

# Diagnóstico: GC log vai mostrar pausas excedendo a meta
# [info][gc,ergo] GC(42) To-space exhausted
```

### 7.3 Ignorar Humongous no Design da Aplicação

```java
// RUIM: buffer grande por mensagem → humongous allocation
byte[] buffer = new byte[2 * 1024 * 1024]; // 2MB → humongous!

// MELHOR: pool de buffers off-heap ou tamanho menor
// Use BufferPool com ByteBuffer.allocateDirect()
// Ou divida o processamento em chunks menores
```

### 7.4 Usar G1 com Heap < 4GB em throughput-critical

```bash
# Para heaps pequenos (<4GB) com alta taxa de alocação,
# ParallelGC pode ter melhor throughput que G1
# G1 tem overhead de RSet + SATB barrier que não vale a pena
# em heaps onde Full GC é raro de qualquer forma
-XX:+UseParallelGC  # considere para batch jobs com heap pequeno
```

---

## 8. War Stories

### 8.1 O RSet que Comeu o Heap

**Contexto:** Sistema de cache em memória com 16GB de heap. 30% do heap era metadata de RSet. Mixed GCs durando 2-3 segundos.

**Diagnóstico:**
```bash
# Flags para medir overhead de RSet
-XX:+UnlockDiagnosticVMOptions
-XX:+G1SummarizeConcMark
-XX:+G1PrintRegionLivenessInfo  # JDK 8 apenas
```

O grafo de objetos tinha objetos `Node` com referências para múltiplos `Edge`, e edges com back-references para nodes — grafo altamente conectado, cross-region. Cada região tinha RSets enormes.

**Fix:**
1. Redesenhado para reduzir referências cruzadas (locality-aware allocation)
2. Aumentado tamanho de região de 4MB para 16MB (menos regiões = menos cross-region refs)
3. `-XX:G1RSetRegionEntries=512` → `2048` (mais entradas fine-grained antes de coarsen)

**Resultado:** RSet overhead caiu de 30% para 8%.

### 8.2 O Humongous que Bloqueou o Black Friday

**Contexto:** E-commerce, objetos de sessão de usuário serializados em 512KB-1.5MB (JSON de carrinho). Região G1 = 1MB. Objetos de 512KB = 50% da região → humongous. 

**Pico de tráfego:** rate de humongous allocation 500/s → fragmentação explosiva → Full GC de 8 segundos em produção durante Black Friday.

**Root cause:** Sessões grandes demais. Serialização JSON inchada.

**Fix emergencial:** `-XX:G1HeapRegionSize=4m` (objetos < 2MB não são humongous).

**Fix definitivo:**
- Protobuf substitui JSON (80% redução de tamanho)
- Sessões particionadas (lazy loading de itens do carrinho)
- Objetos médios: 80-200KB → abaixo do threshold humongous

---

## 9. Lab Prático

```java
// G1GCLab.java
// Compile: javac G1GCLab.java
// Run: java -XX:+UseG1GC -Xmx512m -Xms512m \
//           -Xlog:gc*:file=gc.log:time,uptime,level,tags \
//           -XX:G1HeapRegionSize=1m \
//           G1GCLab

import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class G1GCLab {
    
    // Simula alocação normal de objetos curta duração
    static volatile Object sink;
    
    public static void main(String[] args) throws Exception {
        System.out.println("G1GC Lab — observe gc.log");
        System.out.println("Region size: " + 
            Runtime.getRuntime().maxMemory() / (2048 * 1024 * 1024) + "MB (approx)");
        
        // Fase 1: Normal allocation — Young GC saudável
        System.out.println("\n=== Fase 1: Normal allocation (30s) ===");
        normalAllocation(30_000);
        
        // Fase 2: Humongous allocation storm
        System.out.println("\n=== Fase 2: Humongous allocation (30s) ===");
        humongousAllocation(30_000);
        
        // Fase 3: Promotion pressure — enchendo Old
        System.out.println("\n=== Fase 3: Promotion pressure (30s) ===");
        promotionPressure(30_000);
        
        System.out.println("\nLab completo. Analise gc.log com GCeasy.");
    }
    
    static void normalAllocation(long durationMs) throws InterruptedException {
        long start = System.currentTimeMillis();
        List<byte[]> survivors = new ArrayList<>();
        Random rng = new Random();
        
        while (System.currentTimeMillis() - start < durationMs) {
            // 95% objetos efêmeros
            for (int i = 0; i < 1000; i++) {
                sink = new byte[1024 + rng.nextInt(8192)]; // 1-9KB
            }
            // 5% objetos sobreviventes (promovidos para Old)
            if (rng.nextFloat() < 0.05f) {
                survivors.add(new byte[4096]);
                if (survivors.size() > 1000) {
                    survivors.remove(0); // libera antigos
                }
            }
            Thread.sleep(1);
        }
    }
    
    static void humongousAllocation(long durationMs) throws InterruptedException {
        long start = System.currentTimeMillis();
        List<byte[]> humongous = new ArrayList<>();
        Random rng = new Random();
        
        // G1HeapRegionSize=1m → objetos ≥ 512KB são humongous
        while (System.currentTimeMillis() - start < durationMs) {
            // Mistura normal + humongous
            for (int i = 0; i < 100; i++) {
                sink = new byte[4096]; // normal
            }
            
            // Humongous! 600KB - 900KB
            int humSize = 600_000 + rng.nextInt(300_000);
            humongous.add(new byte[humSize]);
            
            // Libera alguns humongous
            if (humongous.size() > 5) {
                humongous.remove(0);
            }
            
            Thread.sleep(10);
        }
    }
    
    static void promotionPressure(long durationMs) throws InterruptedException {
        long start = System.currentTimeMillis();
        // Lista que retém objetos → forçando promoção para Old
        Deque<byte[]> retainedObjects = new ArrayDeque<>();
        Random rng = new Random();
        
        while (System.currentTimeMillis() - start < durationMs) {
            // Aloca e retém — simula cache sem eviction
            byte[] obj = new byte[8192 + rng.nextInt(32768)]; // 8-40KB
            retainedObjects.addLast(obj);
            
            // Mantém ~50MB retidos
            while (retainedObjects.size() * 20480L > 50 * 1024 * 1024L) {
                retainedObjects.pollFirst();
            }
            
            // Alocações efêmeras concorrentes
            for (int i = 0; i < 200; i++) {
                sink = new byte[512 + rng.nextInt(2048)];
            }
            
            Thread.sleep(5);
        }
    }
}
```

**Análise esperada do gc.log:**
```
Fase 1: Young GCs frequentes, curtos (<50ms), sem Mixed GC inicial
Fase 2: "Humongous allocation" entries, possível trigger precoce de Concurrent Mark
Fase 3: Mixed GCs aparecem, possível Allocation Failure se heap insuficiente
```

**Exercícios:**
1. Execute com `-XX:G1HeapRegionSize=4m` — humongous some na Fase 2?
2. Reduza `-Xmx` para 256m — Full GC aparece na Fase 3?
3. Adicione `-XX:G1HeapOccupancyPercent=25` — Concurrent Marking dispara mais cedo?

---

## 10. Leitura Canônica

- **Monica Beckwith — G1GC: The Details** (InfoQ, 2016)
- **JEP 248** — Make G1 the Default GC (raciocínio do design)
- **JEP 307** — Parallel Full GC for G1 (JDK 10)
- **OpenJDK source:** `src/hotspot/share/gc/g1/`
  - `g1CollectedHeap.cpp` — ciclo principal
  - `g1SATBMarkQueue.cpp` — implementação SATB
  - `heapRegion.cpp` — gerenciamento de regiões
- **GCeasy.io** — análise visual de GC logs

---

## 11. Auto-Avaliação

1. O que o SATB Write Barrier enfileira — o valor antigo ou o novo? Por quê?
2. Um objeto de 600KB em heap com região G1 de 1MB é humongous?
3. Qual flag controla quando G1 inicia o Concurrent Marking Cycle?
4. Por que um grafo de objetos altamente conectado pressiona os RSets?
5. `GC(42) Pause Young (Mixed)` — o que isso indica sobre o estado do heap?
6. Por que Full GC em G1 é muito pior que em ParallelGC?

<details>
<summary>Gabarito</summary>

1. **Valor antigo.** SATB precisa preservar o snapshot do início do marking. Se o antigo não fosse guardado, objetos referenciados antes do marking começar poderiam se tornar invisíveis para o marker (se a referência antiga fosse sobrescrita antes de ser marcada).

2. **Sim, é humongous.** 600KB ≥ 50% de 1MB. Será alocado diretamente em Old, em regiões contíguas. Solução: aumentar região para 2MB+ ou reduzir o objeto.

3. `-XX:G1HeapOccupancyPercent=N` (padrão: 45). Quando old gen ultrapassa N% do heap total, G1 inicia Concurrent Marking Cycle.

4. Cross-region references = entradas nos RSets. Um objeto em região A com 100 referências para objetos em 100 regiões diferentes cria 100 entradas RSets. Com grafo altamente conectado, cada região pode ter RSets com milhares de entradas, consumindo memória e aumentando tempo de scan durante GC.

5. Indica que G1 completou um Concurrent Marking Cycle e está em fase Mixed: coletando Eden + Survivor regiões (Young) MAIS algumas regiões Old selecionadas (as mais "lixosas"). É comportamento normal e saudável — G1 está limpando Old generation incrementalmente.

6. G1 Full GC (antes JDK 10) era serial (single-threaded), podendo levar 10-100× mais tempo que o GC normal. Desde JDK 10 (JEP 307), G1 Full GC é paralelo, mas ainda é muito mais lento que Young/Mixed GC porque processa todo o heap. O design do G1 é para evitar Full GC — quando ocorre, indica falha de configuração ou design.

</details>
