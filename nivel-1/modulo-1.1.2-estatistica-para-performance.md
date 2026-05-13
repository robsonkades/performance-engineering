# Módulo 1.1.2 — Estatística para Performance: Percentis, HdrHistogram e Por que Médias Mentem

> **Pré-requisitos:** [Módulo 1.1.1 — Metodologia de Performance Engineering]
> **Tempo estimado:** 2–3 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Em 2018, uma fintech brasileira (anonimizada) monitorava a saúde do seu serviço de processamento de pagamentos com uma única métrica: **tempo médio de resposta**. O dashboard mostrava 87 ms — excelente para o SLO de "< 200 ms". A equipe estava satisfeita.

Numa auditoria de reconciliação mensal, o time financeiro descobriu que aproximadamente 1,2% das transações apresentavam timeout de 30 segundos. Em 800.000 transações/dia, isso equivalia a **9.600 transações por dia em timeout** — cada uma gerando potencialmente uma reclamação, um estorno ou uma operação duplicada pelo usuário tentando de novo.

O tempo médio de 87 ms estava correto. O que ele escondia: o p99.9 estava em 28.000 ms.

```
Distribuição real (descoberta após adicionar percentis ao dashboard):

  p50:     62 ms    ← maioria dos usuários vê isso
  p90:     95 ms
  p99:    340 ms
  p99.9: 28.000 ms  ← 0,1% dos usuários: timeout de 28s
  p99.99: 30.000 ms ← timeout do cliente

  Média:    87 ms   ← o que o dashboard mostrava
```

A causa: um cache com TTL de 30 minutos. Na expiração, threads de diferentes usuários competiam para regenerar o cache — o problema clássico de *cache stampede*. O p99.9 explodiu exatamente no momento da expiração, depois voltava ao normal. A média nunca saiu de 90 ms porque 99,9% das requisições eram rápidas.

**A métrica errada criou invisibilidade para um problema de negócio real.**

### Por que isso importa

Escolher a estatística errada é tão prejudicial quanto não medir. As consequências:

| Métrica inadequada | Problema criado |
|---|---|
| Média de latência no SLO | SLOs violados sem alertas; usuários na cauda invisíveis |
| p99 calculado com `sort()` em produção | O próprio coletor de métricas se torna o gargalo |
| Máximo como métrica de SLO | Impossível de manter; qualquer anomalia isolada viola |
| p99 de percentis agregados (média dos p99) | Número matematicamente incorreto, pode esconder incidentes |

### Impacto real em produção

- **Sistemas financeiros:** um p99.9 de 28s com 800.000 tx/dia = 800 transações/dia em timeout. Cada timeout pode gerar uma duplicidade de cobrança se o usuário tentar novamente.
- **E-commerce:** p99 de 500ms em 10.000 req/s = 10 usuários/segundo com latência 10x acima do esperado. Taxa de abandono de carrinho correlaciona diretamente com p99 > 300ms (Google, 2017).
- **APIs internas:** p99.9 ruim em um serviço se amplifica: com 5 serviços encadeados, cada um com 0,1% de requisições lentas, o sistema composto tem ~0,5% de requisições lentas — 5x mais do que cada parte individual.

### Sintomas comuns

- Dashboard mostra sistema "saudável" enquanto usuários reportam lentidão
- Alertas disparam tarde — problema já afetou milhares de usuários antes de ser detectado
- Debates sobre "o sistema está lento?" que não têm resposta porque todos olham métricas diferentes
- Incidentes onde o "p99 está OK" mas o suporte recebe tickets de timeout

---

## 2. Fundamentos Conceituais

### Latência não é um número — é uma distribuição

Quando você tem 10.000 requisições processadas, você tem 10.000 valores de latência. Resumir esses 10.000 valores em um único número é uma perda de informação. O que você precisa é entender a **forma** da distribuição.

Três sistemas com a mesma média de 100 ms, com formas radicalmente diferentes:

```
Sistema A — Distribuição estreita (operação simples e bem tunada)

  Freq │
  ████ │         ████
  ████ │      █████████
  ████ │   ███████████████
  ████ │ ███████████████████
       └──────────────────────
       0  50  100  150  200 ms
       p50=98ms  p99=115ms

─────────────────────────────────────────────────────

Sistema B — Distribuição bimodal (dois caminhos: cache hit e cache miss)

  Freq │
  ████ │  ████                    ████
  ████ │ ██████                 ████████
  ████ │ ██████                 ████████
  ████ │████████              ████████████
       └──────────────────────────────────
       0  20  50  100  300  500  800  1000 ms
       p50=40ms  p99=850ms

─────────────────────────────────────────────────────

Sistema C — Cauda pesada (cache stampede, GC pause ocasional)

  Freq │
  ████ │█████████
  ████ │██████████████
  ████ │████████████████
  ████ │██████████████████                        █
       └──────────────────────────────────────────
       0    50   100                          28.000 ms
       p50=65ms  p99=340ms  p99.9=28.000ms
```

Os três sistemas têm **média próxima de 100 ms**. Do ponto de vista do usuário, são experiências completamente diferentes.

### O que cada percentil significa na prática

Um **percentil pN** responde: "qual é a latência máxima que N% das requisições experimenta?"

| Percentil | Leitura prática | Contexto típico |
|---|---|---|
| p50 (mediana) | Metade das requisições foi mais rápida | Experiência do "usuário típico" |
| p90 | 9 em 10 foram mais rápidas | Maioria da base de usuários |
| p99 | 99 em 100 foram mais rápidas | Usuários que reclamam (1% em volume alto = muitos) |
| p99.9 | 1 em 1.000 foi mais lenta | 10.000 req/s → 10 usuários/segundo afetados |
| p99.99 | 1 em 10.000 foi mais lenta | Relevante para sistemas financeiros, saúde crítica |
| máx | A requisição mais lenta absoluta | Altamente instável; não use em SLOs |

> **Insight:** o máximo é a métrica mais instável — uma única coleta de lixo longa ou uma falha de rede temporária o eleva para valores extremos. p99.9 e p99.99 são preferidos: representam comportamento sistemático, não anomalias únicas.

### Terminologia crítica

**Histograma:** estrutura que agrupa valores em intervalos (buckets) e conta quantos valores caem em cada intervalo. Permite calcular percentis sem armazenar todos os valores individuais.

**HdrHistogram:** implementação específica de histograma com range dinâmico alto (High Dynamic Range), inserção O(1), memória constante e suporte a correção de coordinated omission.

**Coordinated omission:** viés em medições onde o gerador de carga para de enviar requisições enquanto o servidor está lento, sub-representando a latência experimentada por usuários reais.

**Percentile histogram:** no contexto Prometheus/Micrometer, um histograma com buckets suficientemente densos para calcular percentis com boa precisão via `histogram_quantile`.

---

## 3. Base Teórica

### Como percentis são calculados: o algoritmo exato

O método naïve para calcular o percentil pN de N valores:

```
1. Ordenar os N valores: [v₁, v₂, ..., vₙ] em ordem crescente
2. O índice: índice = ceil(N × (p/100)) - 1
3. O percentil é: valores[índice]

Exemplo: 10 medições = [12, 45, 23, 67, 89, 34, 56, 78, 90, 11]
Ordenadas:              [11, 12, 23, 34, 45, 56, 67, 78, 89, 90]

p50: índice = ceil(10 × 0.50) - 1 = 4 → valor = 45
p90: índice = ceil(10 × 0.90) - 1 = 8 → valor = 89
p99: índice = ceil(10 × 0.99) - 1 = 9 → valor = 90
```

**Problema desta abordagem para produção:**

- Requer armazenar **todos** os valores: 10.000 req/s × 3.600 s/h = 36 milhões de valores/hora por endpoint. A ~8 bytes por valor: **288 MB/hora por endpoint**.
- Requer ordenação para consulta: O(n log n) — inviável a cada segundo.
- Não permite combinar janelas de tempo corretamente.

### HdrHistogram: o algoritmo correto

O HdrHistogram (High Dynamic Range Histogram), criado por Gil Tene (Azul Systems), resolve o problema com memória constante e inserção O(1).

**Estrutura de dados:**

```
Dimensão 1 (magnitude): potências de 2
  Bucket 0: valores de 1 até 1
  Bucket 1: valores de 2 até 3
  Bucket 2: valores de 4 até 7
  ...
  Bucket k: valores de 2^k até 2^(k+1) - 1

Dimensão 2 (precisão dentro de cada magnitude): sub-buckets
  Com 3 dígitos significativos: 1.024 sub-buckets por magnitude

Custo de memória (1µs–1h, 3 dígitos): ~368 KB (constante, independente do volume)
Custo naïve para o mesmo período: ~288 MB/hora (linear com o volume)
Redução: 800x, com memória constante
```

**Mapeamento de valor para bucket (O(1)):**

```java
void recordValue(long value) {
    int bucketIndex = getBucketIndex(value);           // bit-shifting: O(1)
    int subBucketIndex = getSubBucketIndex(value, bucketIndex); // O(1)
    counts[bucketIndex][subBucketIndex]++;              // array write: O(1)
    totalCount++;
}
```

### Precisão configurável

| `numberOfSignificantValueDigits` | Erro máximo relativo | Memória (1µs–1h) |
|---|---|---|
| 1 | ±50% | ~40 KB |
| 2 | ±5% | ~185 KB |
| **3** | **±0,5% (padrão)** | **~368 KB** |
| 4 | ±0,05% | ~2,9 MB |
| 5 | ±0,005% | ~23 MB |

**3 dígitos significativos** é o padrão para produção. Para um SLO de p99.9 < 1.000 ms, o erro é ±5 ms — irrelevante para a decisão de engenharia.

### Por que desvio padrão é inútil para latência

O desvio padrão assume distribuição **normal** (gaussiana). Latência de sistemas reais nunca é normal:

- É **assimétrica**: tem piso em zero, sem teto
- É frequentemente **bimodal** (cache hit vs. miss)
- Tem **cauda pesada**: GC pauses, lock contention, TCP retransmits

```
Exemplo: 100 medições — 98 em torno de 50ms, 2 em 5.000ms

  Média:           148ms   ← distorcida pelos outliers
  Desvio padrão:   490ms   ← maior que a maioria dos valores — inútil
  p50:              50ms   ← descreve o caso típico corretamente
  p99:           5.000ms   ← revela o problema real
```

**Regra:** nunca apresente desvio padrão para latência. Substitua por `[p50, p90, p99, p99.9]`.

### Impossibilidade matemática de combinar percentis

O p99 da última hora **não é** a média dos p99 minuto a minuto. Isso é um erro matemático fundamental.

```
Prova por contra-exemplo:
  59 minutos: 3.000 req/min com p99 = 80ms (1 req/min acima de 80ms)
   1 minuto:  3.000 req/min com p99 = 5.000ms (incidente)

  "Média dos p99": (59 × 80 + 5.000) / 60 = 162ms

  p99 real (180.000 amostras combinadas):
    → 180.000 × 0.99 = 178.200 amostras devem estar abaixo do p99
    → 59 × 3.000 = 177.000 amostras normais (quase todos abaixo de 80ms)
    → 3.000 amostras do incidente (a maioria acima de qualquer valor normal)
    → As últimas 1.200 posições incluem amostras do incidente
    → p99 real ≈ 1.000–2.000ms (não 162ms!)

A "média dos p99" de 162ms pode estar errada na direção que mais importa.
```

**Regra:** percentis só podem ser combinados via soma de histogramas originais.

---

## 4. Funcionamento na JVM

### Como o JFR rastreia latência internamente

O Java Flight Recorder usa timestamps de alta resolução (`System.nanoTime()` internamente via `os::elapsed_counter()`) para marcar o início e fim de cada evento. A diferença é a duração registrada.

Para eventos de alta frequência (como `jdk.ObjectAllocation`), o JFR usa **amostragem** — não grava todos os eventos, mas uma fração configurável — para manter o overhead abaixo de 2%. Isso significa que percentis calculados de eventos JFR amostrados têm incerteza adicional para percentis altos.

### Como o JMH usa HdrHistogram

O JMH usa HdrHistogram internamente para coletar e reportar estatísticas de latência. Quando você especifica `@BenchmarkMode(Mode.SampleTime)`, o JMH:

1. Grava cada invocação individual em um HdrHistogram
2. Reporta p50, p90, p95, p99, p99.9, p99.99 ao final
3. Aplica correção de JIT warmup descartando as iterações de `@Warmup`

```java
@BenchmarkMode(Mode.SampleTime)          // mede latência de cada chamada
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 5)  // 5s × throughput = N amostras
public void myBenchmark(Blackhole bh) {
    bh.consume(computeSomething());
}
// JMH reporta automaticamente: p50, p90, p99, p99.9, p99.99
```

### GC como causa direta de cauda pesada

O GC é a principal fonte de cauda pesada em aplicações JVM. O mecanismo:

```
Timeline de uma requisição afetada por GC pause:

  t=0:    requisição chega → thread começa a processar
  t=5ms:  GC stop-the-world é necessário → TODAS as threads pausam
  t=15ms: GC termina (pausa de 10ms) → thread retoma
  t=20ms: processamento completo

  Latência registrada: 20ms (mas trabalho real: 10ms)
  Os 10ms extras são contribuição do GC — invisível sem GC log correlacionado
```

Perfis típicos de cauda causados por GC:

| Coletor | Padrão de cauda |
|---|---|
| G1GC | Picos periódicos de 50–200ms durante evacuação de região |
| Parallel GC | Picos de 200ms–2s em Full GC, previsíveis |
| ZGC | Picos de < 10ms (JDK 21), mas picos de 100ms+ em heap pressure extrema |

**Como identificar:** correlacione os timestamps dos percentis altos no APM com os timestamps das pausas no GC log. Se os picos de p99.9 coincidem com pausas de GC, o GC é o gargalo — não a lógica de aplicação.

### TLAB esgotamento como spike de latência

Quando o TLAB (Thread-Local Allocation Buffer) de uma thread se esgota, a JVM precisa alocar um novo TLAB. Esse processo pode envolver sincronização com o GC e resulta em um pico de latência de 1–5ms para a thread afetada.

Em sistemas com alta taxa de alocação, esse fenômeno aparece no histograma como uma "sombra" no p99–p99.9: o piso do TLAB é atingido periodicamente por threads diferentes, criando uma faixa de latências elevadas que não corresponde a nenhuma lentidão na lógica de aplicação.

```bash
# Detectar via JFR
jfr print --events jdk.OldObjectSample,jdk.ObjectAllocationInNewTLAB \
    recording.jfr | head -40
```

### Safepoint polling e latência

A JVM insere pontos de verificação de safepoint em locais específicos do código. Quando um safepoint global é necessário (ex.: para GC), **todas** as threads precisam atingir um safepoint antes de prosseguir. O tempo que uma thread leva para atingir o safepoint mais próximo é o **time to safepoint** — e adiciona latência a qualquer requisição em voo no momento.

```bash
# Monitorar time to safepoint
-Xlog:safepoint*:file=safepoint.log:time,uptime

# JFR
jfr print --events jdk.SafepointBegin,jdk.SafepointEnd recording.jfr
```

Um time to safepoint alto (> 10ms) é evidência de loops sem pontos de safepoint ou de contagem de ciclos muito longos — frequentemente detectado como "latência inexplicável" que coincide com pausas de GC.

---

## 5. Ferramentas e Instrumentação

### Ferramentas para coletar e visualizar distribuições de latência

| Ferramenta | O que revela | Como usar | Overhead |
|---|---|---|---|
| **JFR + JMC** | Distribuição de GC pauses, I/O, lock contention | `jcmd <PID> JFR.start duration=300s settings=profile` → abrir no JMC | < 2% |
| **JMH (SampleTime)** | Distribuição de latência de métodos em benchmark | `@BenchmarkMode(Mode.SampleTime)` | N/A (ferramenta de teste) |
| **HdrHistogram** | Distribuição de latência de aplicação em produção | `histogram.recordValue(latencyMs)` | O(1) por operação |
| **Micrometer + Prometheus** | Histogramas de latência em produção, consultáveis | `percentileHistogram(true)` no registro | < 1% |
| **async-profiler** | Distribuição de CPU time e wall-clock por método | `./asprof -e wall -d 30 -f profile.html <PID>` | 1–5% |
| **HistogramLogAnalyzer** | Visualização de arquivos de histograma HdrHistogram | `java -jar HistogramLogAnalyzer.jar -i file.log` | N/A |

### JMC: lendo distribuições de GC pause

```bash
jcmd $(pgrep -f MeuServico) JFR.start \
    duration=300s \
    settings=profile \
    filename=/tmp/latency-analysis.jfr
```

No JMC, navegue: `GC → Pause Durations`. Você verá:
- Eixo X: duração da pausa em ms
- Eixo Y: frequência
- Marcadores de percentil: p50, p95, p99

Quando a distribuição tem **cauda pesada** (barra isolada em valores altos), indica GC pathology — Humongous Object allocation no G1, ou evacuação forçada por heap pressure. Uma distribuição estreita com pico único é saudável.

### Expondo percentis via Micrometer / Prometheus

```java
@Configuration
public class MetricsConfig {

    @Bean
    MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
        return registry -> registry.config()
            .meterFilter(new MeterFilter() {
                @Override
                public DistributionStatisticConfig configure(
                        Meter.Id id, DistributionStatisticConfig config) {
                    if (id.getType() == Meter.Type.TIMER) {
                        return DistributionStatisticConfig.builder()
                            .percentileHistogram(true)
                            .percentiles(0.50, 0.90, 0.99, 0.999)
                            .serviceLevelObjectives(
                                Duration.ofMillis(50).toNanos(),
                                Duration.ofMillis(100).toNanos(),
                                Duration.ofMillis(200).toNanos(),
                                Duration.ofMillis(500).toNanos()
                            )
                            .minimumExpectedValue(Duration.ofMillis(1).toNanos())
                            .maximumExpectedValue(Duration.ofSeconds(30).toNanos())
                            .build()
                            .merge(config);
                    }
                    return config;
                }
            });
    }
}
```

Consulta Prometheus/Grafana para p99:

```promql
histogram_quantile(
    0.99,
    sum(rate(http_server_requests_seconds_bucket{
        uri="/api/orders",
        status="200"
    }[5m])) by (le)
)
```

> **Armadilha:** `histogram_quantile` interpola linearmente entre buckets. A precisão depende da densidade de buckets no range de interesse. Com `percentileHistogram(true)` bem configurado, o erro é < 1% para valores dentro do range.

### Lendo histogramas com HistogramLogAnalyzer

```bash
# No código da aplicação — gravar histogramas periodicamente:
try (HistogramLogWriter writer = new HistogramLogWriter(outputStream)) {
    writer.outputIntervalHistogram(histogram);
}

# Analisar com HistogramLogAnalyzer:
java -jar HistogramLogAnalyzer.jar -i histograms.log
```

### Quantas amostras são necessárias para cada percentil?

| Percentil | Amostras mínimas (1 obs. na cauda) | Recomendado para confiança |
|---|---|---|
| p50 | 2 | 30+ |
| p90 | 10 | 100+ |
| p99 | 100 | 1.000+ |
| p99.9 | 1.000 | 10.000+ |
| p99.99 | 10.000 | 100.000+ |

**Implicação:** 500 req/s × 10 segundos = 5.000 amostras — suficiente para p99, insuficiente para p99.9. Para p99.9 confiável, meça por ≥ 20 segundos.

---

## 6. Metodologia Prática

### Qual percentil usar no SLO?

| Tipo de sistema | Percentil recomendado | Raciocínio |
|---|---|---|
| API de e-commerce / UX direta | p99 | 1% dos usuários = reclamações visíveis em alto volume |
| Pagamentos / transações financeiras | p99.9 | Timeouts financeiros têm custo alto (estornos, duplicações) |
| Sistemas de saúde críticos | p99.99 | Erros raros têm consequências graves |
| Serviços batch / background | p90 ou throughput | Latência extrema é menos crítica que throughput sustentado |
| Service-to-service interno | p99 (inter-service) | Erros internos se propagam |

### Amplificação de p99 em serviços encadeados

Em sistemas com múltiplos serviços encadeados (A → B → C), a probabilidade de pelo menos um ser lento para uma requisição é:

```
P(pelo menos um lento) = 1 - (1-p_A) × (1-p_B) × (1-p_C)

Com 3 serviços, cada um com 1% de requisições lentas (p99):
P = 1 - (0.99)³ = 1 - 0.970 ≈ 3%

O sistema composto viola o SLO de latência 3x mais que cada parte individual.
```

**Implicação:** SLOs de serviços internos devem ser mais restritivos que o SLO externo. Se o SLO externo é p99 < 200ms com 3 serviços em série, cada um precisa ter p99.7 < X ms para que o sistema composto atinja p99 < 200ms.

### Agregando percentis corretamente com HdrHistogram

```java
// ❌ ERRADO: aritmética sobre percentis
double p99_hora = (p99_min1 + p99_min2 + ... + p99_min60) / 60;

// ✅ CORRETO: somar histogramas, depois extrair percentil
Histogram hourlyHistogram = new Histogram(
    TimeUnit.SECONDS.toMicros(60), 3
);
for (Histogram minuteHistogram : lastSixtyMinutes) {
    hourlyHistogram.add(minuteHistogram);
}
double p99 = hourlyHistogram.getValueAtPercentile(99.0);
```

### Configurando o HdrHistogram corretamente

```java
// Para serviço HTTP típico:
Histogram histogram = new Histogram(
    1,                                    // 1 microsegundo mínimo
    TimeUnit.SECONDS.toMicros(30),        // 30s máximo (timeout do cliente)
    3                                     // 3 dígitos significativos
);

// Para sistema de baixíssima latência (HFT, telemetria):
Histogram histogram = new Histogram(
    100,                                  // 100 microssegundos mínimo
    TimeUnit.MILLISECONDS.toMicros(500),  // 500ms máximo
    3
);
```

### Correção de coordinated omission

O mecanismo exato:

```
Cenário: 1 req/s, servidor demora 5s em t=3

Sem correção: histograma = [50ms, 48ms, 5.000ms, 52ms]
  (4 amostras — as que foram enviadas)

Com correção: histograma = [50ms, 48ms, 5.000ms, 4.000ms, 3.000ms, 2.000ms, 1.000ms, 52ms]
  (8 amostras — as enviadas + entradas sintéticas para os intervalos perdidos)
```

```java
Histogram histogram = new Histogram(
    TimeUnit.SECONDS.toMicros(60), 3
);
long expectedIntervalMs = 1; // 1 req/ms = 1.000 req/s

// Em vez de:
histogram.recordValue(measuredLatencyMs);

// Use (HdrHistogram insere entradas sintéticas automaticamente):
histogram.recordValueWithExpectedInterval(measuredLatencyMs, expectedIntervalMs);
```

### Configurando alertas baseados em percentis

```yaml
groups:
  - name: latency
    rules:
      - alert: HighLatencyP99
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_server_requests_seconds_bucket{
              uri="/api/orders"
            }[5m])) by (le)
          ) > 0.200
        for: 5m
        labels:
          severity: warning

      - alert: CriticalLatencyP999
        expr: |
          histogram_quantile(0.999,
            sum(rate(http_server_requests_seconds_bucket{
              uri="/api/orders"
            }[5m])) by (le)
          ) > 1.0
        for: 2m
        labels:
          severity: critical
```

---

## 7. Hands-on / Laboratório

### Objetivo

Observar na prática como histogramas de latência se comportam sob diferentes condições, comparar medição com e sem correção de coordinated omission, e implementar um coletor de métricas correto com HdrHistogram.

### Ambiente

```
JDK:   OpenJDK 21.x
Build: Maven 3.8+
Tempo: 60–90 minutos
```

### Setup — estendendo o projeto do módulo 1.1.1

```bash
cd lab-1.1.1
```

Adicionar ao `pom.xml`:

```xml
<dependency>
    <groupId>org.hdrhistogram</groupId>
    <artifactId>HdrHistogram</artifactId>
    <version>2.2.2</version>
</dependency>
```

### Parte 1 — Comparando distribuições diferentes

**Código problemático (versão ingênua com ArrayList + sort):**

```java
package lab;

import java.util.ArrayList;
import java.util.Collections;

public class NaiveMetricsCollector {
    private final ArrayList<Long> samples = new ArrayList<>();

    public synchronized void record(long valueMs) {
        samples.add(valueMs);
    }

    // O(n log n) — se chamado em cada requisição, vira gargalo
    public synchronized double getP99() {
        if (samples.isEmpty()) return 0;
        ArrayList<Long> sorted = new ArrayList<>(samples);
        Collections.sort(sorted);
        return sorted.get((int)(sorted.size() * 0.99));
    }
}
```

**Código correto (HdrHistogram):**

```java
package lab;

import org.HdrHistogram.Histogram;
import java.util.concurrent.TimeUnit;

public class LatencySimulator {

    private static final java.util.Random rng = new java.util.Random(42);

    public static long perfilA() {
        return Math.max(1, (long)(50 + rng.nextGaussian() * 5));
    }

    public static long perfilB() {
        if (rng.nextDouble() < 0.80) {
            return Math.max(1, (long)(20 + rng.nextGaussian() * 3));
        } else {
            return Math.max(1, (long)(400 + rng.nextGaussian() * 50));
        }
    }

    public static long perfilC(int callNumber) {
        int cyclePosition = callNumber % 1000;
        if (cyclePosition >= 800 && rng.nextDouble() < 0.30) {
            return Math.max(1, (long)(15000 + rng.nextGaussian() * 2000));
        }
        return Math.max(1, (long)(60 + rng.nextGaussian() * 8));
    }

    public static Histogram coletarHistograma(String perfil, int amostras) {
        Histogram hist = new Histogram(1, TimeUnit.SECONDS.toMillis(60), 3);
        for (int i = 0; i < amostras; i++) {
            long latencyMs = switch (perfil) {
                case "A" -> perfilA();
                case "B" -> perfilB();
                case "C" -> perfilC(i);
                default -> throw new IllegalArgumentException(perfil);
            };
            hist.recordValue(latencyMs);
        }
        return hist;
    }

    public static void imprimirEstatisticas(String nome, Histogram hist) {
        System.out.printf("""
            ─────────────────────────────────
            Perfil %s (%d amostras)
              Média:   %.1f ms
              p50:     %.1f ms
              p90:     %.1f ms
              p99:     %.1f ms
              p99.9:   %.1f ms
              Máx:     %.1f ms
            ─────────────────────────────────
            %n""",
            nome, hist.getTotalCount(),
            hist.getMean(),
            hist.getValueAtPercentile(50.0),
            hist.getValueAtPercentile(90.0),
            hist.getValueAtPercentile(99.0),
            hist.getValueAtPercentile(99.9),
            (double) hist.getMaxValue()
        );
    }

    public static void main(String[] args) {
        int amostras = 100_000;
        System.out.println("=== COMPARAÇÃO DE DISTRIBUIÇÕES ===\n");

        Histogram histA = coletarHistograma("A", amostras);
        Histogram histB = coletarHistograma("B", amostras);
        Histogram histC = coletarHistograma("C", amostras);

        imprimirEstatisticas("A (estreita)", histA);
        imprimirEstatisticas("B (bimodal)", histB);
        imprimirEstatisticas("C (cauda pesada)", histC);

        System.out.println("Médias próximas, p99.9 completamente diferente:");
        System.out.printf("  A: %.1f ms  B: %.1f ms  C: %.1f ms%n",
            histA.getMean(), histB.getMean(), histC.getMean());
    }
}
```

### Parte 2 — Demonstrando coordinated omission

```java
package lab;

import org.HdrHistogram.Histogram;
import java.util.concurrent.TimeUnit;

public class CoordinatedOmissionDemo {

    public static void main(String[] args) {
        long expectedIntervalMs = 1; // 1.000 req/s
        int totalCycles = 10_000;
        int slowCycleIndex = 5_000;

        Histogram semCorrecao = new Histogram(1, TimeUnit.SECONDS.toMillis(10), 3);
        Histogram comCorrecao = new Histogram(1, TimeUnit.SECONDS.toMillis(10), 3);

        for (int i = 0; i < totalCycles; i++) {
            long latencyMs = (i == slowCycleIndex) ? 500 : 1;

            semCorrecao.recordValue(latencyMs);
            comCorrecao.recordValueWithExpectedInterval(latencyMs, expectedIntervalMs);
        }

        System.out.println("=== DEMONSTRAÇÃO DE COORDINATED OMISSION ===");
        System.out.printf("Amostras sem correção: %d%n", semCorrecao.getTotalCount());
        System.out.printf("Amostras com correção: %d%n%n", comCorrecao.getTotalCount());

        System.out.println("┌────────────┬─────────────────┬─────────────────┐");
        System.out.println("│ Percentil  │ Sem correção    │ Com correção    │");
        System.out.println("├────────────┼─────────────────┼─────────────────┤");
        for (double p : new double[]{50, 90, 99, 99.9, 99.99}) {
            System.out.printf("│ p%-9.1f│ %-15.1f │ %-15.1f │%n",
                p,
                (double) semCorrecao.getValueAtPercentile(p),
                (double) comCorrecao.getValueAtPercentile(p));
        }
        System.out.println("└────────────┴─────────────────┴─────────────────┘");
        System.out.println("\n→ A diferença revela o volume de latência 'escondida' pela omissão.");
    }
}
```

### Análise comparativa

| Métrica | NaiveMetricsCollector | HdrHistogram |
|---|---|---|
| Inserção | O(1) amortizado + sync | O(1) puro |
| Consulta de p99 | O(n log n) + sync | O(log n) por buckets preenchidos |
| Memória | Cresce sem limite | ~368 KB (constante) |
| Thread-safety | synchronized (contenção) | Pode ser lock-free com AtomicHistogram |
| Coordinated omission | Não corrige | Corrige com `recordValueWithExpectedInterval` |

### Execução

```bash
mvn clean package -q
java -cp target/benchmarks.jar lab.LatencySimulator
java -cp target/benchmarks.jar lab.CoordinatedOmissionDemo
```

### Saída esperada (Parte 1)

```
Perfil A (estreita):  Média ~50ms  p99 ~62ms   p99.9 ~65ms
Perfil B (bimodal):   Média ~96ms  p99 ~463ms  p99.9 ~490ms
Perfil C (cauda):     Média ~65ms  p99 ~78ms   p99.9 ~15.100ms

→ Médias: 50ms, 96ms, 65ms. p99.9: 65ms, 490ms, 15.100ms — 230x de diferença.
```

### Exercícios de extensão

1. Modifique `perfilC` para stampede a cada 100 chamadas em vez de 1.000. Como isso afeta a média vs. o p99.9?
2. Combine os três histogramas com `.add()`. Compare o p99 combinado com a "média dos p99" individuais.
3. Mude `perfilB` para 95% hit (20ms) e 5% miss (800ms). O p99 fica em qual faixa?

---

## 8. Casos Reais

### "Estávamos monitorando a métrica errada há dois anos"

*Sistema: plataforma de pagamentos B2C, ~200.000 transações/dia. Java 11, Spring Boot 2.6.*

**Sintomas:**
- Dashboard mostrava médias confortáveis de 120 ms; SLO de 500ms nunca violado
- Time de reconciliação reportou registros duplicados de pagamento — usuários clicando duas vezes achando que o primeiro clique não funcionou
- Suporte recebia tickets de "transação demorou muito" mas os dashboards não confirmavam

**Descoberta:** após adicionar histograma completo ao endpoint principal:

```
p50:    85 ms
p90:   140 ms
p99:   380 ms
p99.9: 29.400 ms  ← ~200 transações/dia
p99.99: 30.000 ms ← timeout do cliente

Padrão temporal: p99.9 explodia a cada 30 minutos durante 90–120 segundos.
```

O intervalo de 30 minutos apontou diretamente para o diagnóstico: TTL de 30 minutos no cache de parâmetros de configuração de pagamento.

**Root cause — cache stampede:**

```java
// Código problemático:
public PaymentConfig getConfig() {
    PaymentConfig cached = cache.get("payment-config");
    if (cached == null || cached.isExpired()) {
        // Sem lock — ~150 threads entram aqui simultaneamente na expiração
        PaymentConfig fresh = externalApi.fetchConfig(); // ~2s de latência
        cache.put("payment-config", fresh);
        return fresh;
    }
    return cached;
}
```

Com 150 threads simultâneas no momento da expiração: 150 chamadas à API externa de 2s cada, todas esperando no pool de connections.

**Solução:**

```java
private final ConcurrentHashMap<String, CompletableFuture<PaymentConfig>> loading
    = new ConcurrentHashMap<>();

public PaymentConfig getConfig() {
    PaymentConfig cached = cache.get("payment-config");
    if (cached != null && !cached.isExpired()) return cached;

    // computeIfAbsent é atômico — apenas UMA CompletableFuture criada
    CompletableFuture<PaymentConfig> future = loading.computeIfAbsent(
        "payment-config",
        key -> CompletableFuture
            .supplyAsync(() -> externalApi.fetchConfig())
            .whenComplete((result, ex) -> {
                if (result != null) cache.put(key, result);
                loading.remove(key);
            })
    );

    return future.join(); // outras threads aguardam o mesmo Future
}
```

**Impacto:**
- p99.9: 29.400 ms → 320 ms
- Registros duplicados: eliminados
- Dashboard de média: inalterado em ~125 ms — **o fix seria completamente invisível na métrica antiga**

**Lição:** dois anos de cegueira operacional. A métrica errada não apenas não detectou o problema — ativamente impediu que ele fosse encontrado, por aparentar que tudo estava bem.

---

## 9. Anti-patterns

### Anti-pattern 1 — Calcular a "média dos percentis"

```
❌ p99 da última hora = (p99_min1 + p99_min2 + ... + p99_min60) / 60

Cenário onde falha:
  59 minutos: p99 = 50ms
   1 minuto:  p99 = 5.000ms (incidente)

  Média dos p99 = (59 × 50 + 5.000) / 60 = 132ms

  p99 real das amostras combinadas: depende da distribuição completa — pode
  ser muito maior ou muito menor que 132ms. O único caminho correto é
  somar os histogramas originais.
```

**Regra:** nunca faça aritmética sobre percentis. Combine os histogramas originais.

### Anti-pattern 2 — Usar o máximo como métrica de SLO

O máximo absoluto é altamente instável:
- Uma única GC pause longa eleva o máximo e nunca volta ao "normal histórico"
- Uma falha de rede TCP retransmitida sobe o máximo durante 1 minuto
- Em 10.000 req/s por 1 hora, qualquer evento raro elevará o máximo

Use p99.9 ou p99.99 para comportamento sistematicamente ruim sem ser dominado por anomalias únicas.

### Anti-pattern 3 — Percentil sem contexto de volume

"Nosso p99 foi de 500ms durante o incidente" — mas durante o incidente, o throughput caiu de 1.000 req/s para 10 req/s. Com 10 req/s, o p99 é o décimo usuário em 100, que pode ser atípico.

```
✅ "Durante o incidente (14:30–14:45):
    p99 = 500ms, baseado em 9.000 amostras (10 req/s × 15 min × 60s)"

❌ "p99 = 500ms durante o incidente"
```

### Anti-pattern 4 — Histograma com buckets mal configurados no Prometheus

```java
// ❌ Buckets padrão do Prometheus:
// [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10] segundos
// Para um serviço com latência típica de 200ms, apenas 4 buckets são relevantes:
// 0.1s, 0.25s, 0.5s, 1s — interpolação linear entre eles introduz erro de até 75ms

// ✅ Use percentileHistogram(true) no Micrometer com range correto:
DistributionStatisticConfig.builder()
    .percentileHistogram(true)
    .minimumExpectedValue(Duration.ofMillis(1).toNanos())
    .maximumExpectedValue(Duration.ofSeconds(30).toNanos())
    .build()
```

### Anti-pattern 5 — Ignorar a forma da distribuição

p99 = 310ms pode ser:
- Um sistema onde 99% das requisições levam 50ms e 1% leva 310ms (bimodal)
- Um sistema onde a distribuição é gradual de 10ms a 310ms (unimodal com cauda)

A causa raiz e a solução são completamente diferentes. Sempre olhe a distribuição completa, não apenas os pontos percentuais isolados.

---

## 10. Checklist Operacional

### Configuração de métricas

- [ ] Histogramas com percentis (p50, p90, p99, p99.9) estão expostos — não apenas média
- [ ] HdrHistogram ou Micrometer com `percentileHistogram(true)` configurado
- [ ] `highestTrackableValue` ≥ timeout do cliente (com margem de 2x)
- [ ] `numberOfSignificantValueDigits = 3` (padrão — erro < 0,5%)
- [ ] Buckets do Prometheus configurados com densidade adequada para o range real de latência

### Alertas

- [ ] SLO de latência usa percentil (p99 ou p99.9), não média
- [ ] Alerta baseado em percentil configurado com `for: 5m` mínimo (evita alertas de pico único)
- [ ] Existe alerta para p99.9 além do alerta de p99 (comportamento de cauda separado do típico)
- [ ] Alertas testados: injeção artificial de latência confirma que o alerta dispara corretamente

### Coleta e análise

- [ ] Percentis apresentados com volume amostral (quantas req no período)
- [ ] Jitter (p99 - p50) monitorado separadamente do nível absoluto de latência
- [ ] Padrão temporal investigado antes de diagnosticar (latência periódica → clock TTL, GC, batch job)
- [ ] Percentis agregados por soma de histogramas — nunca por média de percentis

### Benchmarking

- [ ] JMH usando `@BenchmarkMode(Mode.SampleTime)` para distribuição de latência
- [ ] Número de amostras suficiente para o percentil de interesse (p99 → 1.000+)
- [ ] Coordinated omission considerada no design do load test
- [ ] `recordValueWithExpectedInterval` em vez de `recordValue` quando aplicável

---

## 11. Deep Dive

### Histogram cardinality explosion no Prometheus

Quando você habilita `percentileHistogram(true)` com muitas labels dinâmicas, você pode criar cardinalidade explosiva:

```
# 10 endpoints × 5 status codes × 50 pods = 2.500 séries
# Cada série com percentileHistogram = ~100 buckets
# Total: 250.000 séries de métricas

# Isso causa problemas graves de memória no Prometheus
# (típico: OOM após algumas horas de coleta)
```

**Solução:** use labels de baixa cardinalidade para histogramas. Se precisar de percentis por usuário ou por sessão, use HdrHistogram na aplicação e exponha apenas percentis pré-calculados como gauges — não histogramas completos.

```java
// ✅ Apenas percentis pré-calculados por endpoint (baixa cardinalidade)
// Atualize a cada intervalo de snapshot
meterRegistry.gauge("latency.p99", tags, histogram.getValueAtPercentile(99.0));
meterRegistry.gauge("latency.p999", tags, histogram.getValueAtPercentile(99.9));
```

### Percentile precision loss além do highestTrackableValue

Se um valor excede `highestTrackableValue`, o HdrHistogram lança `ArrayIndexOutOfBoundsException` por padrão, ou satura no último bucket se você usar `saturatingRecordValue`:

```java
// ✅ Configurar com margem acima do timeout real
Histogram h = new Histogram(1, TimeUnit.SECONDS.toMicros(60), 3); // 60s

// ✅ Usar saturação em vez de exceção para timeouts inesperados
// (values acima do max são registrados no bucket máximo)
h.recordValueWithExpectedInterval(Math.min(value, h.getHighestTrackableValue()), interval);
```

Para sistemas com comportamento de latência ilimitado (ex.: fila com backlog crescente), configure `highestTrackableValue` com base no **timeout do cliente**, não na latência esperada.

### Outlier removal — quando é válido?

Uma pergunta frequente: "posso remover os outliers antes de calcular os percentis?"

**Resposta:** apenas em benchmarks de laboratório onde você pode explicar **mecanisticamente** por que o outlier é um artefato — por exemplo:

```java
// Válido: descartar primeira medição após GC confirmada pelo JFR
// Inválido: descartar "os valores acima do p99" — isso elimina exatamente
//           o que você precisa medir

// Padrão correto: separar coleta de artefatos conhecidos
if (wasGcPauseDuringMeasurement()) {
    warmupHistogram.recordValue(value); // conta mas não entra no resultado
} else {
    measurementHistogram.recordValue(value);
}
```

Em sistemas de produção, **nunca remova outliers do histograma de SLO**. Um p99.9 de 28.000ms removido "porque é anomalia" é exatamente o dado que o time financeiro encontrou 2 anos depois na reconciliação.

### O "HDR" em HdrHistogram: por que range dinâmico importa

O problema com histogramas de range fixo: se você tem latência normal de 50ms mas ocasionalmente 30.000ms (timeout), um histograma com 100 buckets de largura igual teria buckets de 300ms cada — incapaz de distinguir 50ms de 350ms.

O HdrHistogram usa buckets de largura crescente exponencialmente — precisão relativa constante em todo o range:

```
Latência 50ms:  precisão de ±0,25ms (0,5% de 50ms)
Latência 5.000ms: precisão de ±25ms (0,5% de 5.000ms)
Latência 28.000ms: precisão de ±140ms (0,5% de 28.000ms)
```

Isso é "high dynamic range": precisão relativa constante, não absoluta. Relevante para sistemas onde a latência pode variar em ordens de magnitude (1ms a 30.000ms).

### Distributed latency composition

Em sistemas distribuídos com tracing (OpenTelemetry, Jaeger), a latência de uma operação de ponta-a-ponta é a **soma** das latências de cada span. O percentil do sistema composto não é simplesmente aditivo:

```
Se serviço A tem p99 = 100ms e serviço B tem p99 = 150ms,
o p99 de A → B não é 250ms.

O p99 do sistema composto depende da correlação entre as latências de A e B:
- Se independentes: P(A > 100ms OU B > 150ms) ≈ 2% → p98 composto
- Se correlacionados (mesmo usuário, mesmo GC, mesmo hot partition):
  o p99 composto pode ser muito maior
```

Ferramentas de distributed tracing como Jaeger calculam o percentil end-to-end corretamente porque somam as durações dos spans individuais — não os percentis separados.

---

## 12. Exercícios

### Básico

**B1 — Compreensão**

Um sistema tem 50.000 req/s. Em uma hora, você coleta: 55 minutos com p99 = 80ms e 5 minutos com p99 = 2.000ms (incidente). Um colega calcula a "média dos p99" e reporta "p99 da hora foi 240ms". Por que esse número é matematicamente incorreto? Como você calcularia o p99 correto?

**B2 — Por que**

Por que o desvio padrão é inadequado para descrever variância de latência? Dê um exemplo numérico concreto onde o desvio padrão leva a uma conclusão errada.

**B3 — HdrHistogram básico**

Você precisa medir latência de um serviço de pagamentos (latência normal: 10ms–500ms, timeout: 30s, SLO p99.9 < 1s). Quais valores usar para `lowestDiscernibleValue`, `highestTrackableValue` e `numberOfSignificantValueDigits`? Justifique cada escolha.

---

### Intermediário

**I1 — Coordinated omission**

Você tem 500 req/s. Um load test síncrono com 500 threads mede p99 = 120ms. O servidor tem um GC pause de 800ms por 3 segundos (1.500 requisições ficaram na fila). O que acontece com o throughput medido durante o pico? O p99 reportaria corretamente o impacto? Como corrigir?

**I2 — Diagnóstico por padrão temporal**

Seu serviço tem (2.000 req/s):
```
p50: 45ms  |  p90: 82ms  |  p99: 310ms  |  p99.9: 8.500ms
```
O SLO é "p99 < 200ms". Que informação adicional você precisaria antes de investigar? Qual padrão temporal investigaria primeiro e por quê?

**I3 — Serviços encadeados**

Um sistema tem 3 serviços em série, cada um com p99 = 99% (1% de requisições lentas). Qual é a probabilidade de uma requisição end-to-end ser lenta? Se o SLO externo é p99, qual deve ser o SLO de cada serviço interno para que o sistema composto atinja p99 com 3 serviços?

---

### Avançado

**A1 — Cardinality explosion**

Você tem 100 endpoints, 5 status codes e 20 pods. Ao habilitar `percentileHistogram(true)` com todas essas labels, quantas séries de métricas o Prometheus cria (assumindo ~100 buckets por histograma)? Quais são as consequências? Proponha uma arquitetura alternativa que preserve a precisão dos percentis sem a explosão de cardinalidade.

**A2 — Composição de histogramas**

Escreva código Java usando HdrHistogram para: (a) criar histogramas para 4 instâncias de serviço rodando em paralelo; (b) simular latências diferentes por instância (uma instância mais lenta); (c) combinar os 4 histogramas corretamente; (d) demonstrar que o p99 combinado reflete o comportamento da instância lenta, e que a "média dos p99" das 4 instâncias estaria incorreta.

**A3 — Correção de coordinated omission avançada**

Um serviço recebe carga variável: 200 req/s durante o dia e 50 req/s à noite. Você quer calcular o p99 de latência dos últimos 30 dias usando HdrHistogram com `recordValueWithExpectedInterval`. O `expectedInterval` deve ser o mesmo durante o dia e à noite? Qual seria a abordagem correta para sistemas com carga variável?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** A "média dos p99" é incorreta porque percentis não são combináveis por aritmética. O p99 de uma hora é o valor da posição 99% de todas as 180M amostras combinadas. Com 50.000 req/s × 55 min: 165M amostras com p99 = 80ms, e 50.000 × 5 min = 15M amostras do incidente. O p99 real está na posição 178,2M — que pode estar dentro das 15M amostras do incidente. Você só pode calcular corretamente somando os histogramas originais com `.add()`.

**B2:** Desvio padrão assume distribuição gaussiana, que latência nunca é. Exemplo: 1.000 medições — 990 em 50ms e 10 em 5.000ms. Média = 99,5ms; desvio padrão ≈ 486ms (maior que a maioria dos valores). O desvio padrão "diz" que valores típicos estão em [-386ms, 585ms] — absurdo. p50 = 50ms e p99 = 5.000ms descrevem corretamente: 99% normal, 1% 100x mais lento.

**B3:** `lowestDiscernibleValue = 1` (1ms — valores abaixo são arredondados, latência normal ≥ 10ms então OK). `highestTrackableValue = 30.000` (30s = timeout do cliente + margem). `numberOfSignificantValueDigits = 3` (±0,5% → ±5ms para p99.9 < 1.000ms — irrelevante para a decisão).

**I1:** Durante o GC pause de 800ms, as 500 threads esperam respostas das requisições correntes. Nenhuma nova req é enviada → throughput medido cai para ~0. Isso é coordinated omission: as 1.500 requisições que "deveriam ter chegado" durante 3s não foram enviadas nem registradas. Correção: `recordValueWithExpectedInterval(measuredLatency, 2ms)` (500 req/s = 1 req/2ms) adicionaria entradas sintéticas para cada 2ms de intervalo perdido.

**I2:** Informação adicional necessária: padrão temporal dos percentis — o p99.9 de 8.500ms é constante ou ocorre em rajadas periódicas? Investigar primeiro: correlacionar timestamps dos eventos p99.9 > 1.000ms com GC pauses (GC log), TTL de cache (rajadas com intervalo regular), e jobs agendados (@Scheduled, Quartz).

**I3:** P(pelo menos um lento) = 1 - (0,99)³ ≈ 3%. O sistema composto tem ~3% de requisições lentas (p97, não p99). Para que o sistema composto atinja p99 com 3 serviços: cada serviço precisa de ~p99.67 (0,33% de requisições lentas), pois 1 - (1 - 0.0033)³ ≈ 1%.

**A1:** 100 × 5 × 20 × 100 = 10.000.000 séries. Consequências: OOM no Prometheus em horas, scraping timeout, degradação de toda a observabilidade. Arquitetura alternativa: manter HdrHistogram na aplicação com todas as labels, expor apenas percentis pré-calculados como gauges (p50, p90, p99, p99.9) — 100 × 5 × 20 × 4 = 40.000 séries, gerenciável.

**A3:** Não — o `expectedInterval` deve refletir a taxa de chegada **no momento da medição**. Durante o dia (200 req/s): `expectedInterval = 5ms` (1/200 × 1000). À noite (50 req/s): `expectedInterval = 20ms`. Usar intervalo fixo subestima a latência durante o dia (muitas requisições que "deveriam ter chegado" em 5ms são tratadas como se fossem em 20ms). Abordagem correta: calcular `expectedInterval = 1000 / currentRatePerSecond` dinamicamente, ou manter dois histogramas separados (dia/noite) e combiná-los via `.add()` ao final.

</details>

---

## 13. Resumo Executivo

- **Latência é uma distribuição, não um número:** a média esconde comportamento de cauda que afeta diretamente usuários reais. p50, p90, p99 e p99.9 são o mínimo obrigatório.
- **A métrica errada cria cegueira:** dois anos de SLO "cumprido" enquanto 9.600 transações/dia sofriam timeout. O problema foi invisível até adicionar percentis ao dashboard.
- **HdrHistogram resolve o problema de escalabilidade:** O(1) para inserção, memória constante (~368 KB para 1µs–1h), combinável e com suporte a correção de coordinated omission — versus O(n log n) e memória ilimitada do método naïve.
- **Percentis não são combináveis por aritmética:** o p99 da última hora não é a média dos p99 de cada minuto. Combine histogramas originais com `.add()` — nunca faça aritmética sobre os percentis resultantes.
- **Desvio padrão é incorreto para latência:** assume distribuição gaussiana, que latência nunca é. Remova do seu dashboard e substitua por percentis.
- **Coordinated omission subestima latência real:** load tests síncronos param de enviar durante lentidão, escondendo o impacto na cauda. Use `recordValueWithExpectedInterval` para corrigir, ou geradores de carga com injeção por schedule.
- **GC é a principal fonte de cauda pesada na JVM:** correlacione timestamps de percentis altos com pausas no GC log antes de procurar a causa em lógica de aplicação.
- **Padrão temporal identifica a causa:** p99.9 que explode a cada 30 minutos → TTL de cache. A cada hora → job agendado. Correlato com deploy → regressão de código. O padrão tem mais poder diagnóstico que o valor absoluto.
- **Serviços encadeados amplificam latência ruim:** com 3 serviços cada um com p99, o sistema composto viola o SLO em ~3% das requisições. SLOs internos devem ser mais restritivos que o SLO externo.
- **Cardinality explosion no Prometheus:** `percentileHistogram(true)` com labels de alta cardinalidade cria milhões de séries e derruba o Prometheus. Use percentis pré-calculados como gauges para alta cardinalidade.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.1.3

Este módulo aprofundou como **medir** latência corretamente. O **Módulo 1.1.3 — Latência, Throughput e Little's Law: Modelos Mentais Quantitativos** completa a base analítica com os modelos que relacionam essas grandezas entre si.

### O que você aprenderá

- A Lei de Little derivada rigorosamente: N = λ × W e as três formas de usá-la em diagnóstico
- Por que o throughput máximo de um sistema não aumenta linearmente com a concorrência — e como a Universal Scalability Law modela isso
- Como calcular o número correto de threads, conexões e workers para um dado SLO
- O modelo M/M/1 aplicado: quando utilização de 80% já cria degradação perceptível de latência
- Coordinated omission revisitada com o modelo matemático completo de filas

### Evolução de conhecimento

No módulo 1.1.2 você aprendeu **como** medir latência corretamente e **por que** certas ferramentas (HdrHistogram) são necessárias. No 1.1.3 você aprenderá **como modelar** o sistema quantitativamente — para prever o que acontece com a latência antes de a carga chegar, e para dimensionar recursos antes que o problema ocorra em produção.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Gil Tene — "How NOT to Measure Latency" (QCon 2015, 40 min) | Vídeo | Criador do HdrHistogram demonstra coordinated omission com dados reais. Assista antes de qualquer trabalho com load testing. |
| HdrHistogram — GitHub + JavaDoc | Código + docs | Algoritmo completo, API, `recordValueWithExpectedInterval`. Seção "Histogram Correction for Coordinated Omission". |
| Brendan Gregg — *Systems Performance* 2ª ed., Cap. 2.9 | Livro | Percentis, distribuições, erros comuns de estatística em análise de performance de sistemas. |
| Prometheus — Histograms and summaries | Documentação oficial | Diferença entre histograma e summary, `histogram_quantile`, configuração de buckets. |
| Micrometer — Histograms and percentiles | Documentação oficial | `percentileHistogram`, `serviceLevelObjectives`, `percentiles` no Spring Boot / Quarkus. |
| Heinrich Hartmann — "Statistics for Engineers" (Velocity 2015, 40 min) | Vídeo | Estatística aplicada a sistemas de produção: quando usar cada métrica, distribuições na prática. |
