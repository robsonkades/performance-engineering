# Módulo 3.3.4 — Epsilon GC e Shenandoah: Casos Específicos

## 1. Motivação

G1 e ZGC cobrem a maioria dos casos. Mas existem dois GCs com nichos muito específicos que todo engineer de performance deve conhecer:

**Epsilon GC:** Um "no-op" GC que não coleta nada. Parece inútil — mas é essencial para benchmarking (eliminar variação do GC), para aplicações de curtíssima vida (CLIs, lambdas serverless), e como ferramenta de diagnóstico.

**Shenandoah:** O GC Red Hat com pausas ultra-baixas via **Brooks Pointers** — um nível extra de indireção que permite relocação concorrente. Comparado ao ZGC (colored pointers), Shenandoah tem trade-offs diferentes: menor throughput, mais compatível com heaps modestos, pausas mais consistentes.

---

## 2. Modelo Mental

```
EPSILON GC:
  ┌─────────────────────────────────────────────────────┐
  │  Heap: 0────────────────────────────────────top     │
  │        ← objetos alocados sequencialmente →         │
  │        NUNCA coletados                              │
  │        Quando chega ao fim → OutOfMemoryError       │
  └─────────────────────────────────────────────────────┘
  
  Ideal para: benchmarks, CLIs, funções com vida < heap size

SHENANDOAH:
  ┌─────────────────────────────────────────────────────┐
  │ Objeto original:  [Brooks Ptr | field1 | field2]    │
  │                       │                             │
  │                       ↓ (indireção extra)           │
  │ Nova localização: [Brooks Ptr | field1 | field2]    │
  │                       │ (self-referência após mover)│
  │                       ↓                             │
  └─────────────────────────────────────────────────────┘
  
  Toda leitura: desreferencia Brooks Pointer primeiro
  Relocação: copia objeto + atualiza Brooks Ptr original
  Refs antigas: ainda apontam para original → chegam ao novo via Brooks Ptr
```

---

## 3. Mecânica Interna

### 3.1 Epsilon GC — O GC que Não Coleta

```
Implementação: bump pointer allocator puro
  - TLAB (Thread-Local Allocation Buffer) normal
  - Quando TLAB esgota → aloca novo TLAB de heap contíguo
  - Quando heap esgota → OOM (sem GC attempt)

Por que é útil:

1. BENCHMARKING PRECISO
   Sem GC = sem variação de GC = resultados mais reprodutíveis
   Dimensione heap suficientemente grande para o benchmark não fazer OOM
   Compare resultados "sem GC" para isolar throughput puro de alocação

2. APLICAÇÕES CURTA-VIDA
   CLI tools, AWS Lambda (duração < 1s), batch jobs pequenos
   Custo do GC pode ser maior que o benefício se a app vai morrer logo
   
3. DETECÇÃO DE VAZAMENTOS DE PRESSÃO DE ALOCAÇÃO
   Com Epsilon: OOM rápido → evidência direta de alocação excessiva
   Sem Epsilon: GC esconde o problema até ser tarde demais
   
4. VERIFICAÇÃO DE "HEAP ALLOCATION FREE" CODE
   Certifique que caminho crítico não aloca:
   -XX:+UseEpsilonGC -Xmx64m → OOM imediato se aloca no caminho quente

Flags:
  -XX:+UseEpsilonGC
  -XX:+UnlockExperimentalVMOptions (necessário até JDK 17)
  # JDK 11+ (JEP 318)
  
Epsilon + HeapDump on OOM:
  -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/epsilon-oom.hprof
```

### 3.2 Shenandoah — Brooks Pointers em Profundidade

```
Brooks Pointer: campo EXTRA no cabeçalho de cada objeto
  - Em condições normais: aponta para o próprio objeto (self-ref)
  - Durante relocação: aponta para a NOVA localização
  
Sequência de relocação concorrente:
  1. Concurrent Mark: identifica objetos vivos em regiões escolhidas
  2. Concurrent Evacuation:
     a. Copia objeto para nova região
     b. Atualiza Brooks Pointer do ORIGINAL para apontar para a CÓPIA
     c. Threads da aplicação continuando a ler? → leem via Brooks Ptr → chegam à cópia
  3. Concurrent Update References:
     a. Scan todo o heap atualizando referências para apontar direto para cópias
     b. Após: Brooks Ptrs das cópias viram self-references
  4. Cleanup: libera regiões antigas

Read Barrier (toda desreferência):
  oop actual = object->brooks_ptr;  // pode ser self ou forwarded
  use actual;
  
  Custo: ~1 instrução extra por leitura de campo de objeto
  Impact: 5-15% throughput overhead vs G1
```

### 3.3 Shenandoah vs ZGC: Comparação Técnica

```
┌─────────────────────┬──────────────────────┬───────────────────────┐
│ Característica      │ Shenandoah           │ ZGC                   │
├─────────────────────┼──────────────────────┼───────────────────────┤
│ Mecanismo           │ Brooks Pointers       │ Colored Pointers      │
│ Barrier type        │ Read barrier          │ Load barrier          │
│ Barrier cost        │ ~1 instrução/leitura  │ ~1 testq/leitura      │
│ Throughput overhead │ 5-15%                 │ 5-10%                 │
│ Heap mínimo         │ ~100MB funciona bem  │ Melhor com > 4GB      │
│ NUMA awareness      │ Limitado             │ Bom                   │
│ Generacional        │ Em desenvolvimento   │ JDK 21+ (JEP 439)    │
│ Compação            │ Concurrent           │ Concurrent            │
│ Pause target        │ < 10ms               │ < 1ms                 │
│ Disponibilidade     │ JDK 12+ (experimental│ JDK 15+ (production)  │
│                     │ JDK 15+ production)  │                       │
│ Plataformas         │ Linux, Windows, Mac  │ Linux principal        │
│ Origem              │ Red Hat              │ Oracle                │
└─────────────────────┴──────────────────────┴───────────────────────┘

Quando Shenandoah ganha:
  - Heap moderado (1-16GB) com pausas baixas necessárias
  - Windows (ZGC tem suporte limitado no Windows)
  - Aplicações com distribuições uniformes de alocação

Quando ZGC ganha:
  - Heap muito grande (100GB+)
  - Pausas absolutamente mínimas (<1ms)
  - JDK 21+ com Generational ZGC
```

### 3.4 Shenandoah Phases

```
Shenandoah GC Cycle (JDK 17+):
  1. Init Mark (STW, < 1ms)
     → habilita barriers, marca raízes
  2. Concurrent Mark (concurrent)
     → marca todos os objetos vivos
  3. Final Mark (STW, < 1ms)
     → drena SATB queues, seleciona collection set
  4. Concurrent Cleanup (concurrent)
     → limpa regiões 100% lixo (sem relocação)
  5. Concurrent Evacuation (concurrent)
     → copia objetos do collection set para novas regiões
     → Brooks Pointers atualizados
  6. Init Update Refs (STW, < 1ms)
     → garante evacuação completa antes de update refs
  7. Concurrent Update References (concurrent)
     → atualiza todas as referências no heap
  8. Final Update Refs (STW, < 1ms)
     → atualiza referências de raízes
  9. Concurrent Cleanup (concurrent)
     → libera regiões antigas

Resultado: apenas 4 pausas STW minúsculas por ciclo
```

---

## 4. Observar

### 4.1 Epsilon GC Logging

```bash
# Epsilon não tem muito log de GC (afinal, não coleta)
# Mas você pode ver alocação de TLABs:
-XX:+UseEpsilonGC -XX:+UnlockExperimentalVMOptions \
-Xlog:gc:file=epsilon.log:time,uptime \
-Xlog:gc+heap=debug

# Quando OOM:
# [gc,heap] Epsilon Heap: 1024M reserved, 1024M committed, 1024M used
# java.lang.OutOfMemoryError: Java heap space
```

### 4.2 Shenandoah Logging

```bash
-XX:+UseShenandoahGC \
-Xlog:gc:file=shenandoah.log:time,uptime,level,tags \
-Xlog:gc+stats=debug

# Output típico:
# [0.512s] GC(5) Pause Init Mark 0.234ms
# [0.512s] GC(5) Concurrent Mark 15.234ms
# [0.527s] GC(5) Pause Final Mark 0.456ms
# [0.528s] GC(5) Concurrent Evacuation 8.123ms
# [0.536s] GC(5) Pause Init Update Refs 0.123ms
# [0.536s] GC(5) Concurrent Update Refs 5.678ms
# [0.542s] GC(5) Pause Final Update Refs 0.234ms
```

---

## 5. Medir

### 5.1 Epsilon para Benchmark Isolation

```java
// EpsilonBenchmark.java
// Objetivo: medir throughput SEM variação de GC
// Run: java -XX:+UseEpsilonGC -XX:+UnlockExperimentalVMOptions \
//           -Xmx2g -Xms2g EpsilonBenchmark

public class EpsilonBenchmark {
    
    // Teste: throughput de operação CPU-bound
    static long computePrime(long n) {
        if (n < 2) return 0;
        long count = 0;
        for (long i = 2; i <= n; i++) {
            boolean isPrime = true;
            for (long j = 2; j * j <= i; j++) {
                if (i % j == 0) { isPrime = false; break; }
            }
            if (isPrime) count++;
        }
        return count;
    }
    
    public static void main(String[] args) throws Exception {
        // Warm-up
        for (int i = 0; i < 5; i++) computePrime(10000);
        
        // Mede throughput sem GC interference
        long iterations = 100;
        long start = System.nanoTime();
        
        long result = 0;
        for (long i = 0; i < iterations; i++) {
            result += computePrime(10000);
        }
        
        long elapsed = System.nanoTime() - start;
        System.out.printf("Result: %d%n", result);
        System.out.printf("Throughput: %.0f ops/s%n", 
            iterations * 1e9 / elapsed);
        System.out.printf("Avg latency: %.2f ms%n",
            elapsed / 1e6 / iterations);
        
        // Confirmar que rodou com Epsilon
        System.out.println("GC: " + 
            java.lang.management.ManagementFactory
                .getGarbageCollectorMXBeans()
                .stream()
                .map(gc -> gc.getName())
                .reduce("", (a, b) -> a + " " + b));
    }
}
```

### 5.2 Comparar Pause Distributions

```bash
# Script para comparar P99.9 de pauses: G1 vs Shenandoah vs ZGC
compare_gc_pauses() {
    GC=$1
    LOG=$2
    
    grep -E "Pause (Young|Init Mark|Final Mark|Init Update|Final Update|Full)" \
        $LOG | \
    grep -oE '[0-9]+\.[0-9]+ms' | \
    sed 's/ms//' | \
    python3 -c "
import sys
from statistics import quantiles
pauses = [float(l) for l in sys.stdin]
if pauses:
    qs = quantiles(pauses, n=1000)
    print(f'$GC: count={len(pauses)} P50={qs[499]:.2f}ms P99={qs[989]:.2f}ms P99.9={qs[998]:.2f}ms max={max(pauses):.2f}ms')
"
}

compare_gc_pauses "G1" gc-g1.log
compare_gc_pauses "Shenandoah" gc-shenandoah.log
compare_gc_pauses "ZGC" gc-zgc.log
```

---

## 6. Tuning

### 6.1 Epsilon — Sizing para Durabilidade Máxima

```bash
# Para CLI tools ou lambdas:
# Xmx = memória total disponível - overhead JVM (~50MB)
# Xms = Xmx (evita expansion overhead)
-XX:+UseEpsilonGC -XX:+UnlockExperimentalVMOptions \
-Xmx200m -Xms200m

# Para benchmarks: grande o suficiente para não dar OOM
-XX:+UseEpsilonGC -XX:+UnlockExperimentalVMOptions \
-Xmx4g -Xms4g

# Dica: rode o benchmark normalmente primeiro para ver peak heap,
# depois adicione 20% de margem e use esse valor com Epsilon
```

### 6.2 Shenandoah — Configuração de Produção

```bash
# Produção básica
-XX:+UseShenandoahGC \
-Xmx8g -Xms8g \
-XX:ShenandoahGCHeuristics=adaptive  # padrão: adapta ao workload

# Heurísticas disponíveis:
# adaptive: (padrão) reage à taxa de alocação
# static: inicia GC quando heap atinge ShenandoahInitFreeThreshold%
# compact: mais agressivo, menor heap residual, mais CPU
# aggressive: GC contínuo (teste apenas, throughput ruim)

# Para workload com picos de alocação:
-XX:ShenandoahGCHeuristics=adaptive \
-XX:ShenandoahInitFreeThreshold=35 \  # inicia GC com 65% heap cheio
-XX:ShenandoahMinFreeThreshold=10     # emergência com 90% cheio

# Modo "passthrough" (sem evacuação) para diagnóstico:
-XX:ShenandoahGCMode=passive  # GC somente quando necessário (como G1 sem concurrent)
```

---

## 7. Anti-Patterns

### 7.1 Epsilon em Aplicações de Longa Duração

```bash
# NUNCA use Epsilon em serviços de longa duração sem sizing cuidadoso
# E nunca use sem entender que NADA é coletado

# Epsilon só faz sentido quando:
# 1. A app morrerá antes de esgotar o heap, OU
# 2. A app genuinamente não aloca (caminho quente allocation-free)
```

### 7.2 Shenandoah com Heap Muito Pequeno

```bash
# Shenandoah precisa de espaço para evacuação concorrente
# Regra: Xmx ≥ live_set × 2.5× (semelhante ao ZGC)
# Com heap muito pequeno → degenerated GC (STW full) frequente

# Log de degenerated GC:
# [gc] Degenerated GC: 512M->256M(1024M) 234.567ms
# ↑ Isso é um "full GC fallback" — o que Shenandoah quer evitar
```

### 7.3 Ignorar Throughput Overhead do Shenandoah

```
Shenandoah tem overhead de throughput vs G1:
  - Read barrier em toda desreferência de campo
  - Concurrent GC usa CPUs que poderiam ser da aplicação
  
Para workloads CPU-bound sem requisito de baixa latência:
  G1 ou ParallelGC podem ser melhores escolhas
  
Shenandoah brilha em: latência P99.9 crítica, heap médio, 
                       mix de I/O e CPU (GC roda durante I/O wait)
```

---

## 8. War Stories

### 8.1 Epsilon Revelou Alocação Oculta

**Contexto:** Time de HFT (High-Frequency Trading) afirmava que o caminho quente era "allocation-free". Latência P99.9 ainda estava em 5ms — suspeita de GC.

**Experimento:**
```bash
-XX:+UseEpsilonGC -XX:+UnlockExperimentalVMOptions -Xmx512m
# OOM após 2 horas de load test
```

**Com Epsilon + heap dump no OOM:**
```bash
-XX:+HeapDumpOnOutOfMemoryError
# Eclipse MAT: 85% do heap era String[] — autoboxing de preços
```

**Root cause:** `Map<String, Double>` para preços de ativos. `String` keys + `Double` autoboxing gerando objetos a cada tick de preço. 10.000 ticks/segundo → 20.000 objetos/segundo.

**Fix:** `HashMap<Long, long[]>` com encoding compacto. Epsilon verificou: zero OOM após 8 horas.

### 8.2 Shenandoah no Lugar Certo

**Contexto:** API de recomendações com SLA P99 < 50ms. Com G1: P99 = 120ms (Mixed GC pauses). Heap = 8GB.

**Migração para Shenandoah:**
```bash
# Antes (G1):
-XX:+UseG1GC -Xmx8g -XX:MaxGCPauseMillis=50
# P99: 120ms, P99.9: 450ms

# Depois (Shenandoah):
-XX:+UseShenandoahGC -Xmx12g -Xms12g
# P99: 28ms, P99.9: 65ms
# Throughput: -8% (esperado pelo overhead de read barriers)
```

Aumentou heap de 8 → 12GB para compensar overhead de evacuação concorrente. Throughput caiu 8% — aceitável para o ganho de latência.

---

## 9. Lab Prático

```java
// GCComparisonLab.java
// Run 3 vezes com diferentes GCs e compare latências:
// java -XX:+UseG1GC -Xmx512m -Xlog:gc:file=gc-g1.log:time GCComparisonLab
// java -XX:+UseShenandoahGC -Xmx512m -Xlog:gc:file=gc-shenandoah.log:time GCComparisonLab
// java -XX:+UseZGC -XX:+ZGenerational -Xmx512m -Xlog:gc:file=gc-zgc.log:time GCComparisonLab
// java -XX:+UseEpsilonGC -XX:+UnlockExperimentalVMOptions -Xmx2g GCComparisonLab

import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class GCComparisonLab {
    
    static final AtomicLong pauseViolations = new AtomicLong();
    static final long SLA_MS = 50;
    static volatile Object sink;
    
    public static void main(String[] args) throws Exception {
        String gcName = java.lang.management.ManagementFactory
            .getGarbageCollectorMXBeans().stream()
            .map(gc -> gc.getName())
            .findFirst().orElse("unknown");
        
        System.out.printf("Testando com GC: %s%n", gcName);
        
        // Simula workload real: mix de alocação + retenção
        List<byte[]> retainedObjects = Collections.synchronizedList(new ArrayList<>());
        Random rng = new Random(42);
        
        // Thread de alocação intensiva
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(4);
        
        // Worker: aloca objetos de vida curta
        scheduler.scheduleAtFixedRate(() -> {
            for (int i = 0; i < 500; i++) {
                sink = new byte[512 + rng.nextInt(4096)];
            }
        }, 0, 1, TimeUnit.MILLISECONDS);
        
        // Worker: retém alguns objetos (simula cache)
        scheduler.scheduleAtFixedRate(() -> {
            retainedObjects.add(new byte[8192 + rng.nextInt(32768)]);
            if (retainedObjects.size() > 2000) {
                retainedObjects.remove(0);
            }
        }, 0, 5, TimeUnit.MILLISECONDS);
        
        // Latency sampler: mede pausa percebida
        long[] latencyBuckets = new long[1001];
        ScheduledFuture<?> sampler = scheduler.scheduleAtFixedRate(() -> {
            long start = System.nanoTime();
            // Simula "processamento de request"
            for (int i = 0; i < 100; i++) {
                sink = new byte[256];
            }
            long elapsed = (System.nanoTime() - start) / 1_000_000;
            int bucket = (int) Math.min(elapsed, 1000);
            latencyBuckets[bucket]++;
            
            if (elapsed > SLA_MS) pauseViolations.incrementAndGet();
        }, 0, 10, TimeUnit.MILLISECONDS);
        
        // Roda por 30 segundos
        Thread.sleep(30_000);
        scheduler.shutdown();
        
        // Relatório
        long total = Arrays.stream(latencyBuckets).sum();
        long cumulative = 0;
        System.out.printf("%nResultados (%s):%n", gcName);
        System.out.printf("  Total amostras: %,d%n", total);
        
        for (int i = 0; i <= 1000; i++) {
            cumulative += latencyBuckets[i];
            double pct = 100.0 * cumulative / total;
            if (Math.abs(pct - 50) < 0.1 || Math.abs(pct - 95) < 0.1 ||
                Math.abs(pct - 99) < 0.1 || Math.abs(pct - 99.9) < 0.05) {
                System.out.printf("  P%.1f: %dms%n", pct, i);
            }
        }
        System.out.printf("  SLA violations (>%dms): %,d (%.2f%%)%n",
            SLA_MS, pauseViolations.get(), 100.0 * pauseViolations.get() / total);
    }
}
```

---

## 10. Leitura Canônica

- **JEP 318** — Epsilon: A No-Op Garbage Collector
- **JEP 189** — Shenandoah GC (Red Hat proposal)
- **Aleksey Shipilev — Shenandoah GC** (série de blog posts detalhados)
- **Aleksey Shipilev — ε: The No-Op Garbage Collector** (blog)
- **OpenJDK Shenandoah Wiki:** wiki.openjdk.org/display/shenandoah
- Comparação empírica: redhat.com/en/blog/shenandoah-gc-rhel

---

## 11. Auto-Avaliação

1. Por que Epsilon GC é útil para benchmarking mesmo sendo um GC "inútil"?
2. O que é um Brooks Pointer e onde ele reside em relação ao objeto?
3. Por que Shenandoah tem overhead de throughput maior que ZGC?
4. Em qual cenário você escolheria Shenandoah sobre ZGC?
5. O que é um "Degenerated GC" no Shenandoah e o que o causa?

<details>
<summary>Gabarito</summary>

1. Epsilon elimina variação de GC dos resultados. Com G1/ZGC, pausas de GC adicionam variância ao benchmark — diferentes runs podem ter mais ou menos GC durante a medição. Com Epsilon, o heap só cresce linearmente. Você obtém medidas mais estáveis e reprodutíveis de throughput e latência da lógica de negócio, isolada do GC.

2. Um Brooks Pointer é um campo extra no cabeçalho de cada objeto (antes do campo `mark word` normal). Em condições normais, aponta para o próprio objeto (self-referência). Durante evacuação concorrente, o Shenandoah copia o objeto para uma nova localização e atualiza o Brooks Pointer do original para apontar para a cópia. Threads que ainda têm referências para o original chegam à cópia via Brooks Pointer.

3. Shenandoah usa um read barrier (custo por leitura de campo de objeto), enquanto ZGC usa colored pointers com load barrier (custo por desreferência de ponteiro). O read barrier do Shenandoah executa uma instrução extra por acesso a campo — mais frequente que a desreferência de ponteiro do ZGC. Além disso, o modelo de Brooks Pointer implica memória adicional por objeto (8 bytes por objeto).

4. Shenandoah > ZGC quando: (a) heap moderado (1-16GB) onde ZGC tem menos vantagem de scaling; (b) Windows (ZGC tem suporte limitado no Windows); (c) JDK < 21 onde ZGC Generacional não está disponível; (d) ambientes Red Hat/Fedora onde Shenandoah está mais testado/suportado.

5. Degenerated GC é o fallback STW (stop-the-world) do Shenandoah quando o concurrent GC não consegue completar a tempo — o heap está enchendo mais rápido do que o GC pode evacuar concorrentemente. Causas: heap muito pequeno (< live_set × 2.5×), taxa de alocação muito alta para os recursos de CPU disponíveis, ou pause de Init Mark/Final Mark demorando mais do esperado. Aparece no log como "Degenerated GC" e é análogo a um Full GC do G1.

</details>
