# Módulo 2.3.2 — Tuning G1 com Base em SLOs: Metodologia Quantitativa

> **Pré-requisitos:** módulos 2.3.1 (G1GC Internals), 1.1.2 (Estatística), 2.1.1 (USL)
> **Tempo estimado:** 5 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

A maioria das equipes tuna o G1GC por tentativa e erro: mudar uma flag, rodar em staging, verificar se melhorou, repetir. Esse processo é lento, inconsistente, e frequentemente produz configurações que funcionam para a carga de staging mas falham em produção.

A causa raiz: tuning sem modelo. Sem entender *por que* o G1 se comporta de determinada forma, é impossível predizer o efeito de uma mudança de configuração.

Este módulo apresenta uma **metodologia quantitativa** de tuning: derivar parâmetros do G1 matematicamente a partir das características medidas da aplicação (taxa de alocação, taxa de promoção, latência de serviço) e do SLO desejado.

O resultado: configurações que podem ser justificadas por cálculos, não por "parecia melhor".

> 📚 **Fonte primária:** Kirk Pepperdine — "G1GC Tuning Methodology" (JFokus 2019); Monica Beckwith — "G1: One Garbage Collector To Rule Them All" (Oracle JVM Team); GCViewer e GCEasy para análise de logs.

---

## 2. Modelo mental

### 2.1 O triângulo de trade-offs do G1

O G1 equilibra três variáveis em constante tensão:

```
        Throughput
          (ops/s)
            ▲
            │\
            │ \
            │  \
            │   \
            └────────────► Pause Duration
            │             (latência STW)
            │\
            │ \
         Heap   \
          Size   \
                  Footprint
```

- **Pause duration ↓** requer Young Gen menor (GC mais frequente) → **throughput ↓**
- **Throughput ↑** requer Young Gen maior (GC menos frequente) → **pause ↑**
- **Heap menor** → GC mais frequente → **throughput ↓** e possivelmente **pause ↑**

O SLO de latência define o ponto desejado nesse triângulo. A metodologia determina os parâmetros G1 para atingir esse ponto.

### 2.2 Modelo de tempo de pause do G1

O tempo de pause do Young GC é aproximado por:

```
Pause_Young ≈ T_root_scan + T_merge_remset + T_object_copy + T_other

T_root_scan ≈ 0.5-2ms (relativamente constante)
T_merge_remset ≈ proporcional ao tamanho dos RSets
T_object_copy ≈ live_bytes_in_young / copy_bandwidth
T_other ≈ 0.5-1ms

copy_bandwidth ≈ 1-4 GB/s (depende de CPU e NUMA)
```

O G1 usa internamente um modelo de predição por regressão linear para estimar esses componentes e dimensionar o Young Gen.

---

## 3. Mecânica interna

### 3.1 Medindo os parâmetros de entrada

Antes de qualquer tuning, medir:

**1. Taxa de alocação (`alloc_rate`):**
```bash
# Via GC logs: bytes alocados = Eden usado antes do GC
# alloc_rate = Eden_antes / intervalo_entre_GCs
grep "Eden regions:" gc.log | head -20
# "Eden regions: 150->0(150)" → 150 regiões × tamanho_região = bytes alocados
```

**2. Taxa de promoção (`promo_rate`):**
```bash
# = crescimento da Old Generation entre Young GCs consecutivos
grep "Old regions:" gc.log | awk -F'[:(]' '{print $2}' | head -20
# Calcular: promo_rate = (old_after_GC_N - old_after_GC_{N-1}) × region_size / intervalo
```

**3. Tempo de serviço JIT-compilado:**
```bash
# Via async-profiler: identificar o "piso" de latência sem GC
./profiler.sh -e cpu -d 30 -o flamegraph -f cpu.html <pid>
```

**4. Sobrevivência ao Young GC (`survival_ratio`):**
```bash
# = (Survivor após GC) / (Eden antes do GC)
grep -E "Survivor regions:|Eden regions:" gc.log | paste - - | \
  awk '{print "survival:", $NF/$(NF-6)}'
```

### 3.2 Script de análise de GC logs

```python
#!/usr/bin/env python3
"""
Análise quantitativa de logs G1GC para derivar parâmetros de tuning.
"""
import re
import sys
import statistics
from dataclasses import dataclass
from typing import List

@dataclass
class GCEvent:
    timestamp: float
    gc_num: int
    gc_type: str  # "Young", "Mixed", "Full"
    heap_before_mb: float
    heap_after_mb: float
    pause_ms: float
    eden_regions_before: int = 0
    eden_regions_after: int = 0
    survivor_regions_before: int = 0
    survivor_regions_after: int = 0
    old_regions_before: int = 0
    old_regions_after: int = 0

def parse_g1_log(path: str, region_size_mb: float = 2.0) -> List[GCEvent]:
    events = []
    
    pause_pattern = re.compile(
        r'\[(\d+\.\d+)s\].*GC\((\d+)\) Pause (Young|Mixed|Full).*?(\d+)M->(\d+)M.*?(\d+\.\d+)ms'
    )
    eden_pattern = re.compile(r'Eden regions: (\d+)->(\d+)\((\d+)\)')
    surv_pattern = re.compile(r'Survivor regions: (\d+)->(\d+)\((\d+)\)')
    old_pattern  = re.compile(r'Old regions: (\d+)->(\d+)\((\d+)\)')
    
    current = None
    with open(path) as f:
        for line in f:
            m = pause_pattern.search(line)
            if m:
                current = GCEvent(
                    timestamp=float(m.group(1)),
                    gc_num=int(m.group(2)),
                    gc_type=m.group(3),
                    heap_before_mb=float(m.group(4)),
                    heap_after_mb=float(m.group(5)),
                    pause_ms=float(m.group(6))
                )
                events.append(current)
                continue
            
            if current:
                em = eden_pattern.search(line)
                if em:
                    current.eden_regions_before = int(em.group(1))
                    current.eden_regions_after  = int(em.group(2))
                sm = surv_pattern.search(line)
                if sm:
                    current.survivor_regions_before = int(sm.group(1))
                    current.survivor_regions_after  = int(sm.group(2))
                om = old_pattern.search(line)
                if om:
                    current.old_regions_before = int(om.group(1))
                    current.old_regions_after  = int(om.group(2))
    
    return events

def analyze(events: List[GCEvent], region_mb: float = 2.0):
    young = [e for e in events if e.gc_type == "Young"]
    mixed = [e for e in events if e.gc_type == "Mixed"]
    full  = [e for e in events if e.gc_type == "Full"]
    
    print(f"=== Análise G1GC: {len(events)} eventos ===\n")
    print(f"Young GCs: {len(young)} | Mixed GCs: {len(mixed)} | Full GCs: {len(full)}")
    
    if len(young) < 2:
        print("Poucos Young GCs para análise")
        return
    
    # Taxas de alocação e promoção
    alloc_rates = []
    promo_rates = []
    for i in range(1, len(young)):
        dt = young[i].timestamp - young[i-1].timestamp
        if dt <= 0: continue
        eden_allocated_mb = young[i].eden_regions_before * region_mb
        alloc_rate = eden_allocated_mb / dt
        alloc_rates.append(alloc_rate)
        
        old_growth_mb = (young[i].old_regions_after - young[i-1].old_regions_after) * region_mb
        promo_rate = old_growth_mb / dt
        promo_rates.append(promo_rate)
    
    print(f"\n--- Taxas ---")
    print(f"Alocação: avg={statistics.mean(alloc_rates):.1f} MB/s, "
          f"p99={sorted(alloc_rates)[int(len(alloc_rates)*0.99)]:.1f} MB/s")
    if promo_rates:
        print(f"Promoção: avg={statistics.mean(promo_rates):.1f} MB/s, "
              f"max={max(promo_rates):.1f} MB/s")
    
    # Pauses Young
    young_pauses = [e.pause_ms for e in young]
    print(f"\n--- Pauses Young GC ---")
    print(f"p50={statistics.median(young_pauses):.1f}ms | "
          f"p99={sorted(young_pauses)[int(len(young_pauses)*0.99)]:.1f}ms | "
          f"max={max(young_pauses):.1f}ms")
    
    # Pauses Mixed
    if mixed:
        mixed_pauses = [e.pause_ms for e in mixed]
        print(f"\n--- Pauses Mixed GC ---")
        print(f"p50={statistics.median(mixed_pauses):.1f}ms | "
              f"p99={sorted(mixed_pauses)[int(len(mixed_pauses)*0.99)]:.1f}ms | "
              f"max={max(mixed_pauses):.1f}ms")
    
    # Intervalo entre GCs Young
    intervals = [young[i].timestamp - young[i-1].timestamp for i in range(1, len(young))]
    print(f"\n--- Intervalo entre Young GCs ---")
    print(f"avg={statistics.mean(intervals):.2f}s | "
          f"min={min(intervals):.2f}s | max={max(intervals):.2f}s")
    
    # Sobrevivência
    survival = [e.survivor_regions_after / max(e.eden_regions_before, 1) for e in young if e.eden_regions_before > 0]
    if survival:
        print(f"\n--- Sobrevivência ao Young GC ---")
        print(f"avg={statistics.mean(survival)*100:.1f}% | max={max(survival)*100:.1f}%")
    
    # Recomendações
    print(f"\n--- Recomendações ---")
    avg_alloc = statistics.mean(alloc_rates) if alloc_rates else 0
    max_promo = max(promo_rates) if promo_rates else 0
    max_pause = max(young_pauses)
    
    if len(full) > 0:
        print("⚠️ Full GCs detectados! Investigar To-space exhausted ou allocation failure")
    if max_pause > 200:
        print(f"⚠️ Young GC p99={sorted(young_pauses)[int(len(young_pauses)*0.99)]:.1f}ms > 200ms. "
              f"Reduzir MaxGCPauseMillis ou investigar RSets grandes")
    if max_promo > avg_alloc * 0.3:
        print(f"⚠️ Alta taxa de promoção ({max_promo:.1f} MB/s). "
              f"Investigar objetos de média duração. Considerar aumentar MaxTenuringThreshold")
    
    return {
        'alloc_rate_mb_s': statistics.mean(alloc_rates) if alloc_rates else 0,
        'promo_rate_mb_s': statistics.mean(promo_rates) if promo_rates else 0,
        'young_p99_ms': sorted(young_pauses)[int(len(young_pauses)*0.99)],
        'gc_interval_s': statistics.mean(intervals),
    }

if __name__ == '__main__':
    events = parse_g1_log(sys.argv[1], float(sys.argv[2]) if len(sys.argv) > 2 else 2.0)
    analyze(events)
```

### 3.3 Derivando configurações G1 a partir de métricas

**Dado:** SLO de p99 pause ≤ T_slo_ms, taxa de alocação A MB/s, cópia de throughput C MB/s (tipicamente 2-4 GB/s)

**Tamanho máximo do Young Gen:**
```
max_young_size_mb = T_slo_ms / 1000 × C × 1024
# (T_slo em segundos × cópia em MB/s)
# Exemplo: 50ms × 3000 MB/s = 150 MB de Young Gen

Em regiões (region_size=2MB): max_young_regions = 150 / 2 = 75 regiões
→ G1MaxNewSizePercent = 75 / total_regions × 100
```

**Intervalo mínimo entre GCs (throughput target):**
```
gc_interval = max_young_size_mb / A
# Exemplo: 150 MB / 300 MB/s = 0.5s entre Young GCs
# GC overhead = pause_ms / (gc_interval × 1000 + pause_ms) × 100
# = 50ms / (500ms + 50ms) × 100 = 9.1% overhead de GC
```

**Quando disparar Concurrent Marking (IHOP):**
```
# Marking deve completar antes de Old estar completamente cheia
# Tempo de marking ≈ live_data_in_old / marking_bandwidth
# marking_bandwidth ≈ 1 GB/s (típico)

# Margem necessária = promo_rate × marking_time
# Exemplo: 50 MB/s × 3s = 150 MB de margem

# IHOP = 1 - (margem + mixed_gc_headroom) / old_size
# Conservador: IHOP = 45% (padrão)
# Ajustar para baixo se promoção é alta
```

### 3.4 Tabela de decisão por padrão observado

| Padrão observado | Diagnóstico | Ação |
|-----------------|-------------|------|
| Young GC p99 > SLO, Mixed GC OK | Young Gen grande demais | Reduzir `MaxGCPauseMillis` |
| Mixed GC p99 > SLO, Young OK | Muitas regiões Old por Mixed | Reduzir `G1OldCSetRegionThresholdPercent` |
| Frequência de Mixed GC alta | Old enchendo rápido | Aumentar heap ou reduzir promoção |
| Full GC ocasional | To-space exhausted ou alloc failure | Aumentar heap, reduzir IHOP |
| GC overhead > 10% | Alocação alta, GC frequente | Reduzir taxa de alocação (profiling) |
| Long concurrent marking | Muito dado vivo | Aumentar heap, reduzir IHOP |

---

## 4. Como observar (instrumentação)

### 4.1 Dashboard de GC em tempo real

```bash
# jstat atualizado a cada segundo — métricas G1 ao vivo
jstat -gcnewcapacity <pid> 1000 | \
  awk 'NR>1 {printf "Eden: %dMB/%dMB | Surv: %dMB\n", $6/1024, $7/1024, $9/1024}'

# GC overhead em tempo real:
jstat -gc <pid> 1000 | \
  awk 'NR>1 {
    ygc=$13; ygct=$14; fgc=$15; fgct=$16; gct=$17
    printf "YoungGCs: %d (%.2fs) | FullGCs: %d (%.2fs) | Total: %.2fs\n",
    ygc, ygct, fgc, fgct, gct
  }'
```

### 4.2 Métricas para Prometheus/Grafana

```java
// Exportar métricas G1 via Micrometer (Spring Boot Actuator)
// application.properties:
management.metrics.jvm.enabled=true
management.endpoint.metrics.enabled=true

// Métricas geradas automaticamente:
// jvm_gc_pause_seconds_count{action="end of minor GC"}
// jvm_gc_pause_seconds_sum{action="end of minor GC"}
// jvm_gc_live_data_size_bytes
// jvm_gc_max_data_size_bytes
// jvm_gc_memory_allocated_bytes_total
// jvm_gc_memory_promoted_bytes_total  ← taxa de promoção!
```

### 4.3 JFR continuous profiling

```bash
# JFR com threshold baixo para capturar GC events:
java -XX:StartFlightRecording=\
  name=continuous,\
  dumponexit=true,\
  filename=app.jfr,\
  settings=profile,\
  maxage=1h,\
  maxsize=500m \
  -jar app.jar
```

---

## 5. Como medir corretamente

### 5.1 Separando GC pause de overhead de aplicação

A latência de p99 da aplicação inclui:
- Processamento normal do request
- GC pause (STW que interrompe o request)
- Safepoint overhead (sync time — ver módulo 2.2.3)
- Scheduling do OS (context switch, wake-up de thread)

Para isolar o overhead de GC:

```python
# Correlacionar timestamps de GC events com latências de request
def correlate_gc_latency(request_log, gc_log):
    """
    Identifica requests que foram interrompidos por GC pauses.
    """
    gc_events = parse_gc_events(gc_log)  # lista de (start_ts, end_ts, pause_ms)
    
    requests = parse_request_log(request_log)  # lista de (start_ts, end_ts, latency_ms)
    
    gc_affected = []
    for req in requests:
        for gc_start, gc_end, gc_pause in gc_events:
            # Request foi interrompido se GC ocorreu durante o processamento
            if gc_start <= req.end_ts and gc_end >= req.start_ts:
                gc_affected.append((req, gc_pause))
                break
    
    return gc_affected
```

### 5.2 Teste de carga controlado para calibração

```bash
# Protocolo de calibração de GC:
# 1. Carga baixa (10% da carga máxima): medir baseline sem contention
# 2. Carga médio (50%): medir taxa de alocação e promoção estáveis
# 3. Carga alta (90%): medir comportamento sob pressão
# 4. Carga de pico (120%): verificar comportamento de overload

for load_percent in 10 50 90 120; do
  echo "=== Carga: $load_percent% ==="
  # Cada fase: 5min warmup + 10min medição
  k6 run --vus $(($TARGET_VUS * $load_percent / 100)) \
         --duration 15m \
         k6_script.js &
  K6_PID=$!
  
  sleep 300  # aguardar warmup
  jstat -gc $(pgrep java) 5000 120  # coletar 10 minutos de métricas GC
  
  wait $K6_PID
done
```

---

## 6. Tuning & decisões

### 6.1 Configuração base por tipo de workload

**Workload 1: APIs síncronas com SLO de latência apertado (p99 ≤ 50ms)**
```bash
java -XX:+UseG1GC \
     -Xms4g -Xmx4g \
     -XX:MaxGCPauseMillis=30 \
     -XX:G1NewSizePercent=10 \
     -XX:G1MaxNewSizePercent=40 \
     -XX:InitiatingHeapOccupancyPercent=40 \
     -XX:G1MixedGCCountTarget=16 \
     -XX:G1OldCSetRegionThresholdPercent=5 \
     -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m \
  -jar api-service.jar
```

**Workload 2: Processamento batch com throughput máximo (pauses > 200ms OK)**
```bash
java -XX:+UseG1GC \
     -Xms8g -Xmx8g \
     -XX:MaxGCPauseMillis=500 \
     -XX:G1NewSizePercent=20 \
     -XX:G1MaxNewSizePercent=70 \
     -XX:InitiatingHeapOccupancyPercent=60 \
     -XX:G1MixedGCCountTarget=4 \
     -Xlog:gc:file=gc.log \
  -jar batch-processor.jar
```

**Workload 3: Mixed (API + cache + background jobs)**
```bash
java -XX:+UseG1GC \
     -Xms6g -Xmx6g \
     -XX:MaxGCPauseMillis=100 \
     -XX:G1NewSizePercent=15 \
     -XX:G1MaxNewSizePercent=50 \
     -XX:InitiatingHeapOccupancyPercent=45 \
     -XX:G1MixedGCCountTarget=10 \
     -XX:G1HeapWastePercent=10 \
     -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m \
  -jar mixed-service.jar
```

### 6.2 MaxTenuringThreshold: controle de promoção

O `MaxTenuringThreshold` controla após quantos Young GCs um objeto é promovido para Old:

```bash
# Default: 15 (objeto sobrevive a 15 Young GCs antes de ser promovido)
# Aumentar: mantém objetos de média duração no Young Gen (mais Young GC trabalho)
# Reduzir: promove objetos mais rápido para Old (menos trabalho no Young GC, mais no Mixed)

# Para sistemas com caches de média duração (segundos a minutos):
-XX:MaxTenuringThreshold=5
```

> ⚠️ **Armadilha:** O G1 pode reduzir `MaxTenuringThreshold` dinamicamente se os Survivor spaces estiverem cheios (`TargetSurvivorRatio` = 50% por padrão). Se Survivors enchem antes de atingir o threshold, objetos são promovidos prematuramente.

### 6.3 G1AdaptiveIHOP: IHOP adaptativo (JDK 9+)

```bash
# Default em JDK 9+: adaptativo (ajusta IHOP baseado em marking history)
-XX:+G1UseAdaptiveIHOP  # (default true)
-XX:G1AdaptiveIHOPNumInitialSamples=3  # amostras antes de adaptar

# Se o adaptativo não funciona bem: desabilitar e setar manualmente
-XX:-G1UseAdaptiveIHOP
-XX:InitiatingHeapOccupancyPercent=35
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Usar `-Xms` ≠ `-Xmx` com G1

Quando `-Xms < -Xmx`, o G1 pode shrink e expand o heap dinamicamente. Isso consome CPU e causa pauses adicionais de commit/decommit de memória. Em produção, sempre usar `-Xms = -Xmx` para evitar essa variabilidade.

### 7.2 Heap muito pequeno para a taxa de alocação

```
Se: alloc_rate × GC_interval > max_young_size
→ GC interval é forçado a ser menor que o desejado
→ GCs Young mais frequentes → mais overhead de GC → menos throughput

Regra: heap_size ≥ alloc_rate × (2 × target_GC_interval)
Exemplo: 500 MB/s × 2 × 1s = 1 GB mínimo de heap para 1s entre GCs
```

### 7.3 Ignorar o GC overhead percentual

Um sistema com GC overhead de 30% perde 30% de CPU para coleta de lixo. Isso reduz throughput e pode criar instabilidade (menos CPU para processar → fila de requests cresce → mais objetos em memória → mais GC → loop de feedback positivo).

Target: GC overhead < 5% em operação normal.

---

## 8. Casos reais / war stories

### 8.1 Tuning baseado em métricas salva SLO em produção

Um time tinha SLO de p99 ≤ 100ms. Em produção, 2% dos requests violavam esse SLO durante horário de pico.

**Análise quantitativa:**

```
Dados coletados:
- Alocação: 800 MB/s (pico)
- Promoção: 120 MB/s (pico)
- Young GC p99: 45ms (OK, respeitando MaxGCPauseMillis=50)
- Mixed GC p99: 180ms (PROBLEMA — violando SLO de 100ms)
- Intervalo entre Mixed GCs: 8 segundos
- Heap: 8 GB, regions: 4 MB, total: 2048 regiões
```

**Cálculo:**
```
Mixed GC pause = G1OldCSetRegionThresholdPercent × total_regions × copy_time_per_region
180ms = 10% × 2048 × copy_time
copy_time = 180ms / 204.8 ≈ 0.88ms por região

Para pause ≤ 80ms (margem abaixo de 100ms):
max_regions = 80ms / 0.88ms = 90 regiões
max_percent = 90 / 2048 = 4.4% → G1OldCSetRegionThresholdPercent=4

Com menos regiões por Mixed GC, precisamos de mais Mixed GCs:
old_regions_total ≈ promo_rate × marking_cycle_time / region_size
= 120 MB/s × 15s / 4 MB = 450 regiões por ciclo de marking
G1MixedGCCountTarget ≈ 450 / 90 = 5 Mixed GCs por ciclo
```

**Configuração derivada:**
```bash
-XX:G1OldCSetRegionThresholdPercent=4
-XX:G1MixedGCCountTarget=5
-XX:InitiatingHeapOccupancyPercent=35
```

**Resultado:** Mixed GC p99 caiu para 78ms. 0% de violação de SLO.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Derivar configurações G1 matematicamente a partir de logs coletados, validar as previsões com testes, e iterar.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Heap: 4 GB
Tempo esperado: 120 minutos
```

### 9.3 Procedimento

**Fase 1: Coletar baseline (30 minutos)**
```bash
java -XX:+UseG1GC -Xms4g -Xmx4g \
     -XX:MaxGCPauseMillis=200 \
     -Xlog:gc*:file=gc_baseline.log:time,uptime,level,tags \
     -jar G1TuningLab.jar  # do módulo 2.3.1
```

**Fase 2: Analisar**
```bash
python3 analyze_gc.py gc_baseline.log 2.0  # region_size=2MB para 4GB heap
```

**Fase 3: Derivar configurações**
Usando os valores medidos, calcular:
1. Max Young Gen size para pause target
2. G1OldCSetRegionThresholdPercent para Mixed GC pause target
3. InitiatingHeapOccupancyPercent baseado na taxa de promoção

**Fase 4: Validar**
```bash
java -XX:+UseG1GC -Xms4g -Xmx4g \
     -XX:MaxGCPauseMillis=50 \
     -XX:G1OldCSetRegionThresholdPercent=<calculado> \
     -XX:InitiatingHeapOccupancyPercent=<calculado> \
     -Xlog:gc*:file=gc_tuned.log:time,uptime,level,tags \
     -jar G1TuningLab.jar
```

### 9.4 Critérios de sucesso

1. Script de análise calcula taxa de alocação e promoção corretamente
2. Configurações derivadas reduzem Mixed GC p99 em > 30%
3. Young GC p99 respeita o MaxGCPauseMillis configurado
4. GC overhead < 10% do tempo total

---

## 10. Leitura adicional canônica

1. **Kirk Pepperdine — "G1GC Tuning" (JFokus 2019, YouTube)**
   - Metodologia de tuning baseada em dados. Excelente apresentação prática.

2. **Monica Beckwith — "G1GC: One Collector to Rule" (Oracle Blog)**
   - Visão geral das evoluções do G1 de JDK 8 a JDK 21.

3. **GCEasy — https://gceasy.io**
   - Upload de GC logs, análise automática, recomendações. Ferramenta gratuita para análise inicial.

4. **GCViewer — https://github.com/chewiebug/GCViewer**
   - Ferramenta desktop para visualização de GC logs com métricas calculadas.

5. **Alexey Ragozin — "G1 GC Cheat Sheet" (blogs.sap.com)**
   - Tabela de referência de flags G1 com descrições concisas.

---

## 11. Auto-avaliação

**Questão 1 — Cálculo:**
Uma aplicação tem taxa de alocação de 400 MB/s e o SLO é p99 ≤ 30ms. Assumindo copy bandwidth de 3 GB/s e overhead fixo de 5ms por GC, qual é o tamanho máximo de Young Gen em MB que respeita o SLO? Em regiões de 4 MB?

**Questão 2 — Diagnóstico:**
Os logs mostram Young GC p99=25ms (OK) mas Mixed GC p99=280ms (violação de SLO de 200ms). O heap é de 16 GB com regiões de 8 MB. G1OldCSetRegionThresholdPercent=10 (padrão). Calcule: (a) quantas regiões Old são coletadas por Mixed GC, (b) o tempo por região, (c) quantas regiões deveriam ser coletadas para respeitar o SLO.

**Questão 3 — Por que:**
Por que usar `-Xms` menor que `-Xmx` pode aumentar a latência de p99 do G1, mesmo que o uso médio de heap esteja baixo?

**Questão 4 — O que aconteceria se:**
Você reduz `MaxGCPauseMillis` de 200ms para 20ms. Que efeito isso tem em: (a) tamanho do Young Gen, (b) frequência dos Young GCs, (c) overhead percentual de GC, (d) throughput da aplicação?

**Questão 5 — Projeto:**
Dado um serviço com SLO de p99 ≤ 50ms, taxa de alocação de 600 MB/s, taxa de promoção de 80 MB/s, heap de 8 GB, e regiões de 4 MB: (a) Calcule o IHOP ideal assumindo marking bandwidth de 1 GB/s e tempo de marking de 10s; (b) calcule G1OldCSetRegionThresholdPercent para Mixed GC pauses < 40ms (copy bandwidth 2 GB/s); (c) calcule G1MixedGCCountTarget assumindo um ciclo de marking a cada 60s.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
max_young_size_mb = (T_slo - overhead_fixo) × copy_bandwidth / 1000
= (30ms - 5ms) × 3000 MB/s / 1000 = 25 × 3 = 75 MB
Em regiões de 4 MB: 75 / 4 ≈ 18 regiões de Young Gen máximo.
GC overhead = 30ms / (400 MB/s / 75 MB × 1000ms + 30ms) = 30 / (5333 + 30) ≈ 0.56% (muito bom)
Note: o intervalo entre GCs = 75 MB / 400 MB/s = 0.19s = 190ms → GCs a cada ~190ms.

**Q2:**
(a) Regiões Old por Mixed GC = G1OldCSetRegionThresholdPercent × total_regions
total_regions = 16 GB / 8 MB = 2048 regiões
10% × 2048 = 204 regiões Old por Mixed GC
(b) Tempo por região = (280ms - overhead_fixo) / 204 ≈ 275ms / 204 ≈ 1.35ms por região
(c) Para 200ms SLO: max_regions = 200ms / 1.35ms ≈ 148 regiões
max_percent = 148 / 2048 ≈ 7.2% → G1OldCSetRegionThresholdPercent=7

**Q3:**
Quando o heap precisa crescer (de Xms para Xmx), a JVM faz commit de mais memória do OS — operação que pode levar dezenas a centenas de milliseconds e requer um GC para verificar a necessidade de expansion. Esse overhead é STW adicional e imprevisível, afetando p99. Além disso, durante a fase de expansão, GCs podem ocorrer com um heap temporariamente fragmentado. Usar Xms=Xmx elimina completamente esse comportamento — o heap tem tamanho fixo desde o início.

**Q4:**
(a) Young Gen menor: o G1 usa predição de tempo para garantir que a coleta respeite 20ms. Com copy bandwidth de, digamos, 2 GB/s e overhead fixo de 3ms, max_young = (20-3) × 2000 MB/s / 1000 = 34 MB. (b) Frequência maior: se alocação=400 MB/s, intervalo = 34 MB / 400 MB/s = 85ms → ~12 GCs/min vs ~3 GCs/min com 200ms. (c) Overhead GC = 20ms / (85ms + 20ms) = 19% (alto! vs ~3% com 200ms). (d) Throughput cai ~19% — a aplicação gasta mais tempo em STW de GC do que processando requests.

**Q5:**
(a) IHOP: promoção em 10s de marking = 80 MB/s × 10s = 800 MB de Old crescimento durante marking. Com heap de 8 GB: 800 MB / 8000 MB = 10% de margem. Old max usada = heap × IHOP + 800 MB. Para não encher: IHOP ≤ 1 - (800 + headroom) / 8000. Com headroom de 500 MB: IHOP ≤ (8000 - 800 - 500) / 8000 = 83.75%. Mas conservadoramente usar 40% para dar mais margem. (b) Old Copy bandwidth = 2 GB/s = 2000 MB/s. Tempo por região de 4 MB = 4 MB / 2000 MB/s = 2ms. Para Mixed pause < 40ms: max_regions = 40ms / 2ms = 20 regiões. total_regions = 8 GB / 4 MB = 2048. Percent = 20 / 2048 = 0.97% → arredondar para G1OldCSetRegionThresholdPercent=1. (c) Old growth por ciclo = promo_rate × cycle_time = 80 MB/s × 60s = 4800 MB. Em regiões: 4800 MB / 4 MB = 1200 regiões de Old por ciclo. G1MixedGCCountTarget = 1200 / 20 = 60. (Se 60 parece alto, verificar se o heap suporta: cada Mixed GC a cada ~1s → OK para 60s de ciclo).

</details>
