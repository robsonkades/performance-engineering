# Módulo 3.1.1 — Análise de Latência de Cauda

> **Pré-requisitos:** 1.1.2 (estatística básica), 1.1.3 (latência/throughput), 2.1.3 (coordinated omission), 2.8.1 (load testing avançado)
> **Tempo estimado:** 4 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 3 — Advanced

## 1. Por que isto importa

P99 é o novo P50. Em sistemas distribuídos com fan-out (uma request do usuário dispara N chamadas paralelas a serviços downstream), a experiência do usuário é governada pelo **máximo** das N latências individuais — não pela média. Com fan-out de 10 serviços, mesmo que cada serviço tenha P99 = 50ms, a probabilidade de que **ao menos um** exceda 50ms é `1 - (0.99)^10 = 9.6%`. Sua P99 efetiva é, matematicamente, a P90 de cada serviço.

Jeff Dean (Google) documentou esse fenômeno em "Tail at Scale" (2013): em sistemas de centena de serviços, 1% de lentidão num nó downstream (P99 = 99%) afeta 63% das requisições do usuário em fan-out de 100 — pois 1-(0.99)^100 ≈ 63%. Este módulo ensina a medir, modelar e atacar a cauda.

---

## 2. Modelo Mental

```
Distribuição de latência típica de um microsserviço:

  Frequência
    │
    │    ████
    │   ██████
    │  ████████
    │ ██████████
    │████████████░░░░░░░░░░░░█      ← outlier!
    └──────────────────────────────── Latência
    0   10  20  30  40  50  60  100ms  500ms

    P50 = 8ms     (mediana — onde a "massa" está)
    P99 = 45ms    (1% mais lentos)
    P99.9 = 120ms (0.1% mais lentos — 1 em 1.000 requests)
    P99.99 = 480ms (0.01% mais lentos — 1 em 10.000 requests)
    Max = 12.000ms (outlier — GC pause, kernel scheduling, CPU steal)

O "cauda" é a região direita da distribuição.
Médias e P50 são completamente cegos para a cauda.
```

### Composição de latência em fan-out

```
Fan-out de N serviços, cada um com P(L > threshold) = p:
P(ao menos um excede threshold) = 1 - (1-p)^N

Fan-out 10, P99 (p=0.01): 1-(0.99)^10 = 9.6%  → só garante P90
Fan-out 50, P99 (p=0.01): 1-(0.99)^50 = 39.5% → só garante P61
Fan-out 100, P99 (p=0.01): 1-(0.99)^100 = 63%  → só garante P37

Conclusão: em sistemas com fan-out, o SLO de cada serviço deve ser
muito mais agressivo que o SLO de ponta a ponta percebido pelo usuário.
```

---

## 3. Mecânica Interna

### 3.1 HdrHistogram: a estrutura de dados correta

Histogramas baseados em bucket de largura fixa (ex: 0-10ms, 10-20ms) têm resolução insuficiente na cauda. `HdrHistogram` usa buckets de **resolução relativa logarítmica** — resolução de 1 em 1000 em qualquer ordem de grandeza:

```
Internamente, HdrHistogram usa sub-buckets:
  Faixa 1-2:     sub-bucket size = 1 (resolução: 1)
  Faixa 2-4:     sub-bucket size = 2 (resolução: 1)
  Faixa 4-8:     sub-bucket size = 4 (resolução: 1)
  Faixa 1ms-2ms: resolução = 1μs
  Faixa 1s-2s:   resolução = 1ms
  
  Total de contadores (para range 1ns-10s, 3 dígitos significativos):
  ≈ 30.000 buckets × 8 bytes = ~240 KB de memória
  → Fixed size, O(1) para record e query
```

```java
import org.HdrHistogram.Histogram;

// Histograma de 1 ns a 10 segundos, 3 dígitos significativos
Histogram histogram = new Histogram(
    1,              // lowest trackable value (nanoseconds)
    10_000_000_000L, // highest trackable value (10s em nanoseconds)
    3               // número de dígitos significativos
);

// Registrar valores
histogram.recordValue(latencyNanos);

// Consultar percentis (sem coordinated omission!)
System.out.println("P50:   " + histogram.getValueAtPercentile(50.0) / 1e6 + "ms");
System.out.println("P99:   " + histogram.getValueAtPercentile(99.0) / 1e6 + "ms");
System.out.println("P99.9: " + histogram.getValueAtPercentile(99.9) / 1e6 + "ms");

// Exportar para análise:
histogram.outputPercentileDistribution(System.out, 1000000.0); // divide por 1ms
```

### 3.2 Causas da cauda: taxonomia

```
Cauda de curta duração (μs a ms):
├── Safepoint GC pause (Stop-the-World): JVM para todas as threads
├── TTSP (Time To Safe Point): thread chegando ao safepoint
├── CPU scheduling jitter: OS preemptou a thread JVM
├── L3 cache miss / NUMA remote access: dados não em cache
└── Lock contention: thread esperando por monitor

Cauda de média duração (ms a 100ms):
├── Full GC pause (G1/Serial/Parallel): para a JVM por 50-500ms
├── JIT compilation burst: compilação de método quente leva >50ms
├── Disk I/O: flush de log, GC log, arquivo de configuração
└── Database contention: connection pool esgotado, lock de row

Cauda de longa duração (100ms+):
├── OOM pressure: GC churn contínuo, alocação lenta
├── Network timeout: retransmissão TCP (default: 200ms-1s)
├── Container CPU throttling: cota de CPU esgotada por 100ms
└── noisy neighbor: outra JVM no mesmo host causa contenção
```

### 3.3 Modelagem estatística da cauda

#### Distribuição log-normal

Latências de software frequentemente seguem distribuição **log-normal**: a maioria das requests é rápida (lognormal bulk), e a cauda é uma mistura de causas raras. Para modelar:

```python
import numpy as np
import scipy.stats as stats

# Ajuste de distribuição log-normal a dados de latência
latencies_ms = [...]  # seus dados

# Ajustar log-normal aos dados
mu, sigma = stats.norm.fit(np.log(latencies_ms))

# Prever percentis
for pct in [50, 90, 95, 99, 99.9, 99.99]:
    predicted = np.exp(stats.norm.ppf(pct/100, mu, sigma))
    print(f"P{pct:>6.2f}: {predicted:.2f}ms")
```

#### Mistura de distribuições (mixture model)

A cauda geralmente não é log-normal pura — é uma **mistura**: 95% dos requests seguem distribuição rápida, 5% entram numa path lenta (GC pause, lock, I/O).

```python
from sklearn.mixture import GaussianMixture
import numpy as np

# Ajustar modelo de mistura de 2 Gaussianas no log-espaço
log_latencies = np.log(latencies_ms).reshape(-1, 1)
gmm = GaussianMixture(n_components=2)
gmm.fit(log_latencies)

# Componente 0: path rápida (bulk)
# Componente 1: path lenta (cauda)
for i, (mean, var, weight) in enumerate(zip(
    gmm.means_.flatten(), 
    gmm.covariances_.flatten(),
    gmm.weights_
)):
    print(f"Componente {i}: μ={np.exp(mean):.1f}ms, peso={weight:.1%}")
```

### 3.4 Técnicas de eliminação de cauda

#### Hedging (request duplication)

```java
// Hedging: dispara segundo request apenas se o primeiro não respondeu em P90
// Custo: ~10% de requests extras (os 10% que excedem P90 disparam o hedge)
CompletableFuture<Response> primary = callService(request);
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);

CompletableFuture<Response> result = new CompletableFuture<>();
primary.thenAccept(result::complete);

// Dispare o hedge APENAS se o primary não respondeu em P90:
scheduler.schedule(() -> {
    if (!result.isDone()) {
        callService(request).thenAccept(result::complete);  // envia agora, condicionalmente
    }
}, p90DelayMs, TimeUnit.MILLISECONDS);
```

**Custo de hedging:** se P90 = 20ms, então 10% das requests excedem P90 e disparam o hedge — overhead de carga ≈ 10% de requests extras ao backend. Para hedge mais tardio (P99 = 100ms), apenas 1% dispara o hedge, reduzindo o overhead para ~1% extra. Hedge no P95-P99 é o ponto ideal: elimina a cauda extrema com custo baixo (1-5% overhead).

#### Bounding: timeout agressivo + retry

```java
// Timeout no P99 desejado + retry automático
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofMillis(5))
    .build();

// Request com timeout agressivo
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create(url))
    .timeout(Duration.ofMillis(p99SLO))  // ex: 50ms
    .build();

// Retry automático em caso de timeout (max 2 tentativas)
for (int attempt = 0; attempt < 2; attempt++) {
    try {
        return client.send(request, HttpResponse.BodyHandlers.ofString());
    } catch (HttpTimeoutException e) {
        if (attempt == 1) throw e;
        // Retry: potencialmente em instância diferente via load balancer
    }
}
```

#### Load balancing ciente de latência (P2C)

```
Power of Two Choices (P2C):
  Em vez de round-robin: escolhe 2 backends aleatoriamente,
  roteia para o que tem menor latência recente ou menor fila.
  
  Resultado matemático: P2C reduz tail latency de O(log N) para O(log log N)
  onde N = número de requisições concorrentes.
  
  Implementações: Envoy (least_request), HAProxy, Nginx (least_conn)
```

---

## 4. Como Observar

### Coletar distribuição completa em produção

```java
// JFR custom event com HdrHistogram por janela de 1 minuto:
import org.HdrHistogram.*;
import jdk.jfr.*;

@Name("app.LatencyDistribution")
@Label("Latency Distribution (1-minute window)")
@StackTrace(false)
class LatencyDistributionEvent extends Event {
    @Label("P50 (ms)") double p50;
    @Label("P99 (ms)") double p99;
    @Label("P99.9 (ms)") double p999;
    @Label("P99.99 (ms)") double p9999;
    @Label("Max (ms)") double max;
    @Label("Sample Count") long count;
}

// Emitir a cada minuto:
void emitLatencyDistribution(Histogram hist) {
    LatencyDistributionEvent event = new LatencyDistributionEvent();
    event.p50   = hist.getValueAtPercentile(50.0) / 1e6;
    event.p99   = hist.getValueAtPercentile(99.0) / 1e6;
    event.p999  = hist.getValueAtPercentile(99.9) / 1e6;
    event.p9999 = hist.getValueAtPercentile(99.99) / 1e6;
    event.max   = hist.getMaxValue() / 1e6;
    event.count = hist.getTotalCount();
    event.commit();
    hist.reset();
}
```

### Prometheus histogram vs summary

```yaml
# Prometheus: histogram (preferível para percentis de longo prazo)
# Define buckets explícitos para o range esperado
http_request_duration_seconds_bucket{le="0.005"} 24054
http_request_duration_seconds_bucket{le="0.01"}  33444
http_request_duration_seconds_bucket{le="0.025"} 100392
http_request_duration_seconds_bucket{le="0.05"}  129389
http_request_duration_seconds_bucket{le="0.1"}   133988
http_request_duration_seconds_bucket{le="0.25"}  134192
http_request_duration_seconds_bucket{le="0.5"}   134320
http_request_duration_seconds_bucket{le="+Inf"}  134321

# Query PromQL para P99 nos últimos 5 minutos:
histogram_quantile(0.99, 
  rate(http_request_duration_seconds_bucket[5m]))
```

**Limitação:** Prometheus histogram tem precisão limitada pela granularidade dos buckets. Para buckets muito esparsos, o `histogram_quantile` interpola linearmente dentro do bucket — erro pode ser significativo na cauda.

**Solução:** Prometheus Native Histograms (Sparse Buckets) ou exportar HdrHistogram diretamente.

---

## 5. Como Medir Corretamente

### Armadilha: percentis de percentis

```
ERRADO: agregar P99 de múltiplos pods calculando a média dos P99:
  Pod A: P99 = 45ms (10K requests)
  Pod B: P99 = 120ms (1K requests)
  Média: (45+120)/2 = 82.5ms → ERRADO!

O P99 correto do sistema é o P99 de TODOS os requests combinados.
Pod B está estressado — a média oculta isso.

CORRETO: usar histogram mergeInto() para combinar histogramas antes de calcular percentis:
  hist_A.add(hist_B);  // HdrHistogram suporta merge
  combinado.getValueAtPercentile(99.0)  // P99 verdadeiro
```

### Armadilha: janela de tempo muito pequena

```
Para medir P99.9 de forma confiável:
  Precisamos de N amostras onde N × (1-0.999) ≥ 10 amostras na cauda
  N × 0.001 ≥ 10 → N ≥ 10.000

A 1000 req/s: precisamos de ≥ 10 segundos de dados
A 100 req/s: precisamos de ≥ 100 segundos de dados
A 10 req/s: precisamos de ≥ 1000 segundos ≈ 17 minutos!

Janelas de 1 minuto são insuficientes para P99.9 a baixas taxas.
```

### Armadilha: descarte de outliers "errado"

```python
# ERRADO: remover valores > 2σ da média
# Remove exatamente o que você quer medir (a cauda!)

# CORRETO: nunca descartar outliers de latência
# Se um request levou 5 segundos, o usuário esperou 5 segundos
# Remover esse ponto não muda a experiência do usuário
# Mas permite reportar P99 "bom" enquanto 1% dos usuários sofrem

# Se há dados obviamente inválidos (clock skew, erros instrumentação):
# Investigar a causa, não descartar silenciosamente
```

---

## 6. Tuning & Decisões

### Estratégia por fonte de cauda

| Causa identificada | Solução primária | Métrica de validação |
|---|---|---|
| GC pause | ZGC/Shenandoah; reduzir Xmx | `jdk.GCPauseL3` P99 |
| TTSP alto | Reduzir safepoint bias; evitar loops longos sem safepoint | `jdk.SafepointWait` P99 |
| CPU throttling (K8s) | Aumentar cpu.limits | `container_cpu_cfs_throttled_seconds_total` |
| Lock contention | Sharding; striped locks; lock-free | async-profiler lock mode |
| JIT warmup | CDS/AppCDS; tiered compilation | P99 nos primeiros 5 min após deploy |
| Noisy neighbor | CPU pinning; dedicated nodes | `perf stat -e sched:sched_switch` |

### Estabelecer SLOs por percentil

```
SLO típico para API de usuário:
  P50 < 10ms    (mediana — experiência típica)
  P99 < 100ms   (1 em 100 requests)
  P99.9 < 500ms (1 em 1000 — aceitável para casos raros)
  P99.99 < 2s   (1 em 10000 — timeout do usuário)

Error budget mensal para P99 < 100ms:
  30 dias × 86400s/dia × 1000 req/s = 2.592 bilhões de requests
  1% pode exceder 100ms = 25.92 milhões de requests "lentos" permitidos
  = ~8 horas de requests lentos por mês
```

---

## 7. Anti-Patterns

### Anti-pattern 1: SLO apenas em P99

```
P99 garante experiência de 99% dos usuários.
Mas 1% de 1 bilhão de requests/dia = 10 milhões de requests ruins/dia.
Se cada request representa um usuário, 10M usuários/dia com experiência ruim.

Adicionar P99.9 e P99.99 como targets secundários.
Monitorar também o MAX absoluto: um único request de 30s pode ser
um usuário real travado, não apenas uma estatística.
```

### Anti-pattern 2: Optimizing P50 enquanto a cauda piora

```java
// Uma otimização de P50 que piora P99:
// Antes: algoritmo determinístico, P50=20ms, P99=25ms
// Depois: algoritmo probabilístico mais rápido, P50=12ms, P99=200ms

// O P50 melhorou 40%, mas P99 piorou 8×!
// Usuários na cauda (1%) tem experiência 8× pior.

// SEMPRE medir impacto em P99 e P99.9 ao otimizar.
// Usar JMH com @BenchmarkMode(Mode.SampleTime) para ver percentis.
```

### Anti-pattern 3: Ignorar variação temporal da cauda

```
A cauda não é constante ao longo do dia:
  09:00-11:00: tráfego alto, CPU saturada → cauda alta
  02:00-04:00: tráfego baixo, GC mais agressivo → cauda diferente
  Deploy: JIT warmup → cauda temporariamente alta

SLOs calculados apenas na média do dia ocultam problemas em períodos específicos.
Monitorar P99 por hora e por deployment.
```

---

## 8. War Stories

### "P99 de 50ms virava 5s durante deploys"

Um serviço de busca tinha SLO de P99 < 50ms. Atingido consistentemente em steady-state. Mas a cada deploy, por 3-5 minutos, P99 disparava para 5 segundos. Usuários reportavam busca "travada" periodicamente.

Análise: o novo pod iniciava com JIT desabilitado (código interpretado). Os primeiros 50K requests eram servidos 100× mais lento. Com 1000 req/s, 3 minutos = 180K requests ruins.

Fix: implementar AppCDS (Módulo 3.8.1) para pré-compilar classes comuns. Adicionar **readiness probe** que só marca o pod como pronto após 1000 requests de warmup. P99 durante deploy caiu para 80ms (aceitável).

### "P99.9 revelou bug de threading que P99 ocultou"

Sistema de mensagens processava 50K msg/s. P99 = 30ms — excelente. Depois de um mês de produção, suporte começou a receber reclamações de "mensagens que demoram 2 minutos". Bug impossível, segundo o time — P99 estava ótimo.

Investigação com HdrHistogram:
```
P99.9  = 3.400ms  (aceitável)  
P99.99 = 8.200ms  (preocupante)
Max    = 127.400ms (impossível para o código analisado)
```

A 50K msg/s, P99.99 = 1 em 10.000 = 5 mensagens por segundo com >8s. O "max de 127s" indicava problema diferente: thread starvation. Um ThreadPoolExecutor com fila não limitada estava acumulando mensagens quando ocorria pico. Mensagens ficavam na fila por minutos.

Fix: fila limitada com política de rejeição + circuit breaker. Max caiu de 127s para 80ms.

---

## 9. Lab Prático

```java
import org.HdrHistogram.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

/**
 * Lab: Análise de latência de cauda com HdrHistogram
 *
 * Dependência: org.hdrhistogram:HdrHistogram:2.1.12
 * Compile: javac -cp HdrHistogram.jar TailLatencyLab.java
 * Run:     java  -cp .:HdrHistogram.jar TailLatencyLab
 */
public class TailLatencyLab {
    
    static final int REQUESTS = 1_000_000;
    static final Random RNG = new Random(42);
    
    // Simula latência com cauda realista (mistura de 2 distribuições)
    static long simulateLatencyNs() {
        double r = RNG.nextDouble();
        if (r < 0.90) {
            // 90%: path rápida, log-normal com μ=10ms, σ=3ms
            return (long)(Math.exp(RNG.nextGaussian() * 0.28 + 2.303) * 1_000_000);
        } else if (r < 0.99) {
            // 9%: path média, log-normal com μ=50ms, σ=10ms
            return (long)(Math.exp(RNG.nextGaussian() * 0.18 + 3.912) * 1_000_000);
        } else if (r < 0.999) {
            // 0.9%: path lenta (lock contention, GC), 100-500ms
            return (long)((100 + RNG.nextInt(400)) * 1_000_000L);
        } else {
            // 0.1%: outliers (Full GC, timeout), 500ms-5s
            return (long)((500 + RNG.nextInt(4500)) * 1_000_000L);
        }
    }
    
    // ── Experimento 1: HdrHistogram vs média simples ─────────────────────
    static void compareHistogramVsMean() {
        Histogram hist = new Histogram(1, 10_000_000_000L, 3);
        long sum = 0;
        long max = 0;
        
        for (int i = 0; i < REQUESTS; i++) {
            long latency = simulateLatencyNs();
            hist.recordValue(latency);
            sum += latency;
            max = Math.max(max, latency);
        }
        
        System.out.println("=== Comparação: Média vs Percentis ===");
        System.out.printf("Média:   %8.1f ms  ← oculta a cauda!%n", 
            sum / (double) REQUESTS / 1e6);
        System.out.printf("Máximo:  %8.1f ms%n", max / 1e6);
        System.out.println();
        System.out.println("Percentis HdrHistogram:");
        for (double pct : new double[]{50, 90, 95, 99, 99.9, 99.99, 100}) {
            long val = hist.getValueAtPercentile(pct);
            System.out.printf("  P%6.2f: %8.1f ms%n", pct, val / 1e6);
        }
    }
    
    // ── Experimento 2: Impacto de fan-out na cauda ───────────────────────
    static void fanoutImpact() throws Exception {
        int[] fanouts = {1, 5, 10, 50, 100};
        
        System.out.println("\n=== Fan-out e Latência de Cauda (P99 esperado) ===");
        System.out.printf("%-10s %-15s %-15s%n", 
            "Fan-out", "P99 teórico", "Max simulado");
        System.out.println("-".repeat(42));
        
        // P99 do serviço individual
        Histogram single = new Histogram(1, 10_000_000_000L, 3);
        for (int i = 0; i < 100_000; i++) single.recordValue(simulateLatencyNs());
        double p99single = single.getValueAtPercentile(99.0) / 1e6;
        
        for (int N : fanouts) {
            // Simular fan-out: latência = max de N requests independentes
            Histogram fanoutHist = new Histogram(1, 10_000_000_000L, 3);
            
            for (int req = 0; req < 10_000; req++) {
                long maxLatency = 0;
                for (int fan = 0; fan < N; fan++) {
                    maxLatency = Math.max(maxLatency, simulateLatencyNs());
                }
                fanoutHist.recordValue(maxLatency);
            }
            
            // P(ao menos 1 excede P99) = 1 - (1-0.01)^N
            double theoreticalPct = (1 - Math.pow(0.99, N)) * 100;
            double p99fanout = fanoutHist.getValueAtPercentile(99.0) / 1e6;
            
            System.out.printf("%-10d %-15s %-15.1f ms%n",
                N,
                String.format("%.1f%% requests > %.0fms", theoreticalPct, p99single),
                p99fanout);
        }
    }
    
    // ── Experimento 3: Hedging elimina cauda ─────────────────────────────
    static void hedgingDemo() {
        System.out.println("\n=== Hedging: antes vs depois ===");
        
        int hedgeDelayNs = 50_000_000;  // dispara hedge após 50ms (P90 aprox)
        
        Histogram withoutHedge = new Histogram(1, 10_000_000_000L, 3);
        Histogram withHedge    = new Histogram(1, 10_000_000_000L, 3);
        
        for (int i = 0; i < 100_000; i++) {
            long primary = simulateLatencyNs();
            withoutHedge.recordValue(primary);
            
            // Com hedge: se primary > 50ms, dispara secundário e usa o mais rápido
            if (primary > hedgeDelayNs) {
                long secondary = simulateLatencyNs();
                // Custo: hedgeDelay + min(primary - hedgeDelay, secondary)
                long hedged = hedgeDelayNs + Math.min(primary - hedgeDelayNs, secondary);
                withHedge.recordValue(hedged);
            } else {
                withHedge.recordValue(primary);
            }
        }
        
        System.out.printf("%-12s %-12s %-12s %-12s%n", "Percentil", "Sem Hedge", "Com Hedge", "Melhora");
        for (double pct : new double[]{90, 99, 99.9, 99.99}) {
            double before = withoutHedge.getValueAtPercentile(pct) / 1e6;
            double after  = withHedge.getValueAtPercentile(pct) / 1e6;
            double improvement = (1 - after/before) * 100;
            System.out.printf("P%-11.2f %-12.1f %-12.1f %+.1f%%%n",
                pct, before, after, improvement);
        }
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Tail Latency Analysis Lab ===");
        System.out.printf("Requests simulados: %,d%n%n", REQUESTS);
        
        compareHistogramVsMean();
        fanoutImpact();
        hedgingDemo();
        
        System.out.println("\n✓ Lab concluído.");
        System.out.println("\nExercícios:");
        System.out.println("  1. Ajuste a mistura de distribuições para modelar seu sistema real");
        System.out.println("  2. Implemente hedging com delay variável e meça o tradeoff de carga vs latência");
        System.out.println("  3. Adicione GC pauses simuladas (Thread.sleep aleatório) e observe o impacto na cauda");
    }
}
```

---

## 10. Leitura Canônica

- **Jeff Dean & Luiz Barroso** — "The Tail at Scale" (CACM 2013) — paper que definiu o campo
- **Gil Tene** — HdrHistogram documentation (hdrhistogram.org) — teoria e uso prático
- **Brendan Gregg** — "Latency Percentiles" blog posts — visualização e interpretação
- **Heinrich Hartmann** — "Statistics for Engineers" — série de posts sobre análise estatística de latência em sistemas reais
- **Tyler McMullen** — "Controlling Tail Latency" (Fastly talk) — técnicas práticas de produção

---

## 11. Auto-Avaliação

1. Por que a média é uma métrica inadequada para SLOs de latência? Construa um contraexemplo.
2. Um serviço tem P99 = 50ms. Você cria uma requisição que faz fan-out em 20 serviços idênticos independentes. Qual é a probabilidade de que a requisição do usuário exceda 50ms?
3. Explique o que é coordinated omission e como `HdrHistogram.recordValueWithExpectedInterval()` o resolve.
4. Você tem P99.9 = 2s. O que isso significa em termos de número absoluto de usuários afetados se seu sistema processa 100K req/s? E em um dia inteiro?
5. O que aconteceria ao P99 de um serviço se você implementar hedging com delay no P50? E ao custo de backend?

<details>
<summary>Gabarito</summary>

1. Contraexemplo: 99 requests em 1ms + 1 request em 10.000ms. Média = ~101ms. P99 = 1ms (99% são rápidos). P99.9 = ~10.000ms. A média de 101ms não representa nem os 99% de usuários rápidos (1ms) nem o 1% lento (10.000ms). É um valor que nenhum usuário experimenta.

2. P(ao menos 1 excede 50ms) = 1 - (1-0.01)^20 = 1 - 0.99^20 = 1 - 0.818 = 18.2%. Sua requisição de usuário excede o SLO de cada serviço individual em 18% das vezes — apesar de cada serviço ter P99=50ms. Você está efetivamente garantindo apenas P82 ao usuário final.

3. Coordinated omission: em testes de carga closed-loop, quando o servidor fica lento o gerador de carga fica esperando a resposta anterior antes de enviar o próximo request. Isso faz a taxa de requests cair automaticamente quando há latência alta, escondendo o queuing delay que um usuário real experimentaria. `recordValueWithExpectedInterval(actualValue, expectedInterval)`: se um request demorou 500ms mas era esperado em 10ms (intervalo entre requests), o método injeta 49 amostras extras de 500ms no histograma, simulando os 49 requests que "ficaram esperando" nesse tempo. Isso produz um histograma que representa o que o usuário experimenta, não o que o servidor reporta.

4. P99.9 = 2s significa que 0.1% dos requests levam >2s. A 100K req/s: 100.000 × 0.001 = 100 requests por segundo com latência >2s. Em 24 horas: 100K × 86.400 × 0.001 = 8.640.000 requests ruins por dia. Se cada request é um usuário diferente, 8.64 milhões de usuários por dia com experiência de 2+ segundos.

5. Hedging com delay no P50: significa disparar requisição secundária quando a primária não respondeu em P50. Como P50 é o ponto mediano, 50% das requisições dispararão o hedge — dobrando a carga no backend. O P99 seria reduzido drasticamente (requests lentos têm chance de ser servidos pela instância secundária rápida). Trade-off: 2× carga total no backend para reduzir tail latency. Para eliminar apenas a cauda extrema (P99+), é melhor usar delay no P95-P99 — afeta apenas 1-5% das requisições, com custo muito menor ao backend.

</details>
