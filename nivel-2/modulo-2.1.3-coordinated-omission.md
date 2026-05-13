# Módulo 2.1.3 — Coordinated Omission: O Defeito Silencioso nos seus Benchmarks

> **Pré-requisitos:** módulos 1.1.2 (Estatística), 1.1.3 (Little's Law), 2.1.2 (Teoria de Filas)
> **Tempo estimado:** 4 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Em 2015, Gil Tene publicou uma análise que invalidou anos de benchmarks de sistemas de alta frequência. O problema: a maioria dos frameworks de teste de carga reporta latências que **sistematicamente omitem** o custo de eventos lentos.

Um serviço real processava 1.000 req/s. Em produção, o p99 era 850ms. O time rodou um teste de carga com JMeter e obteve p99 = 12ms. A diferença era de **70×** — e o JMeter estava "correto" nos seus cálculos.

O problema não era bug. Era design: o JMeter enviava a próxima requisição somente após receber a resposta da anterior. Quando uma requisição demorava 500ms, as próximas 500 requisições que *deveriam ter chegado naquele segundo* simplesmente não chegaram — foram omitidas por coordenação com o sistema sendo testado.

Esse é o **Coordinated Omission Problem** (Problema de Omissão Coordenada).

Em produção, usuários reais *não* esperam sua resposta antes de chegar. O e-mail de marketing dispara 10.000 usuários simultaneamente. O reboot do cluster faz todos os clientes reconectarem ao mesmo tempo. O cron de meia-noite dispara 500 jobs. O sistema real enfrenta chegadas independentes. O benchmark com loop request-response não.

Qualquer benchmark, load test, ou sistema de medição que usa o padrão "envia → espera resposta → envia próximo" **mede a latência errada** — especificamente, subestima p99, p99.9 e máximos por ordens de grandeza.

> 📚 **Fonte primária:** Gil Tene, "How NOT to Measure Latency" (StrangeLoop 2015) — vídeo disponível em https://www.youtube.com/watch?v=lJ8ydIuPFeU; apresentação "Coordinated Omission" (QCon 2016). HdrHistogram GitHub: https://github.com/HdrHistogram/HdrHistogram

---

## 2. Modelo mental

### 2.1 O padrão closed-loop (bugado)

```
Benchmark closed-loop (request-response):

Thread 1: [req1 100μs]──[req2 100μs]──[req3 500ms  ]──[req4 100μs]──...
          ↑ next arrives only after previous completes

Requests omitidos enquanto req3 processava:
Os ~500 requests que deveriam ter chegado durante os 500ms de req3
NUNCA chegaram. Foram "omitidos por coordenação".

Histograma resultante:
p50=100μs, p99=120μs, MAX=500ms
(parece ótimo — o MAX aparece, mas o p99 é fictício)
```

### 2.2 O modelo correto: open-loop com chegadas independentes

```
Sistema real / open-loop correto:

Thread gerador:  ─────────────────────────────────► (dispara a taxa λ constante)
                  ↓     ↓     ↓     ↓     ↓     ↓

Requisições:   [req1][req2][req3][req4][req5][req6]...
               (chegam a λ req/s, independente de respostas)

Enquanto req3 processa (500ms), req4, req5, req6... chegam e esperam.
Tempo de espera de req4, req5, req6 = inclui 500ms de atraso de req3.

Histograma resultante:
p50=100μs, p99=480ms, MAX=510ms
(reflete o que os usuários reais experimentam)
```

### 2.3 Por que é "coordenação"

O benchmark coordena com o sistema: reduz a taxa de chegada exatamente quando o sistema está lento. Isso não é ingenuidade — é um design que faz sentido para medir *throughput máximo* de um sistema serial, mas é **completamente errado** para medir *latência percebida pelo usuário*.

A ironia: o benchmark mais "justo" superficialmente (espera o sistema responder antes de sobrecarregá-lo) é o que produz resultados mais enganosos para latência.

---

## 3. Mecânica interna

### 3.1 O que é omitido e quanto

Em um sistema com taxa de chegada λ e um evento lento de duração T (onde T >> 1/λ):

**Requests omitidos = λ × T** (aproximado)

**Exemplo:** λ = 1.000 req/s, pausa de GC de 500ms:
- Requests que *deveriam ter chegado* durante a pausa: `1.000 × 0.5 = 500 requests`
- Com closed-loop: esses 500 requests não chegam → não aparecem nas estatísticas
- Com open-loop: esses 500 requests chegam, esperam 500ms na fila, e têm latência medida de 500ms+

Em um sistema com 0.1% de eventos lentos (pausa de 500ms a cada 1.000 requests), a latência real de p99 seria dominada por esses eventos. Com closed-loop, p99 aparece como normal (~100μs).

### 3.2 A matemática da omissão

Seja `L(t)` a latência de um request que chega no tempo `t`. Em closed-loop:

```
t_next_request = t_current + L(t_current)
```

Ou seja, o inter-arrival time real é **a latência do request anterior**, não `1/λ`. Quando um request é lento, ele *aumenta* o inter-arrival time automaticamente.

A taxa de chegada efetiva durante um evento lento:
```
λ_efetivo = 1 / L(t_slow) << λ_desejado
```

O total de requests que chegam durante uma pausa de T segundos:
- Open-loop: `λ × T` requests
- Closed-loop: `1` request (só o que causou a pausa)

### 3.3 Como a correção funciona

**Método 1: Corrigir a latência medida**

Para cada request `i`, a latência *real que o usuário experimentaria* não é apenas o tempo de processamento, mas inclui o tempo que o request passou esperando (caso o sistema estivesse com carga real).

Se o request `i` foi planejado para chegar no tempo `t_planned_i` mas foi enviado no tempo `t_actual_i` (porque o anterior atrasou), a latência corrigida é:

```
latência_corrigida_i = latência_observada_i + (t_actual_i - t_planned_i)
                     = tempo_total_desde_t_planned_até_resposta
```

**Método 2: Open-loop com cronômetro independente**

Usar um timer independente para disparar requests, independentemente de quantos estão em voo:

```java
// Open-loop correto: arrivals em rate λ, independente de respostas
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
long intervalNs = (long)(1e9 / targetRatePerSecond);

scheduler.scheduleAtFixedRate(() -> {
    long plannedArrival = System.nanoTime();
    asyncClient.send(request).thenAccept(response -> {
        long latency = System.nanoTime() - plannedArrival; // inclui tempo de espera
        histogram.recordValue(latency);
    });
}, 0, intervalNs, TimeUnit.NANOSECONDS);
```

**Método 3: HDR Histogram com correção de coordinated omission**

```java
// HdrHistogram tem suporte nativo para CO correction
Histogram histogram = new Histogram(3600000000L, 3);

// Gravar valor com correção automática:
// Se o valor exceder expectedIntervalBetweenValueSamples,
// o histogram preenche os valores "omitidos" que deveriam ter ocorrido
long expectedIntervalNs = (long)(1e9 / targetRatePerSecond);
histogram.recordValueWithExpectedInterval(latencyNs, expectedIntervalNs);

// Agora os percentis refletem a experiência real
System.out.println("p99: " + histogram.getValueAtPercentile(99.0) / 1e6 + "ms");
```

### 3.4 Como HDR Histogram corrige

Quando você registra um valor `v` que é `k × expectedInterval` vezes maior que o intervalo esperado, o HdrHistogram automaticamente insere `k-1` valores adicionais com valores de `expectedInterval`, `2×expectedInterval`, ..., `(k-1)×expectedInterval`.

Isso simula os requests que *deveriam ter chegado e esperado* durante o evento lento.

**Exemplo:**
- Expected interval: 1ms (1.000 req/s)
- Valor medido: 100ms (pausa de 100ms)
- HDR insere 99 valores adicionais: 1ms, 2ms, 3ms, ..., 99ms
- Esses 99 valores representam os 99 requests que chegaram durante a pausa e esperaram de 1ms a 99ms

```java
// Implementação da correção (simplificada do HdrHistogram)
void recordValueWithExpectedInterval(long value, long expectedInterval) {
    recordValue(value);
    long missingValue = value - expectedInterval;
    while (missingValue >= expectedInterval) {
        recordValue(missingValue);
        missingValue -= expectedInterval;
    }
}
```

---

## 4. Como observar (instrumentação)

### 4.1 Detectando coordinated omission no seu setup atual

**Sinal 1: Distribuição de inter-arrival times está correlacionada com latência**

```python
import numpy as np

# Timestamps de quando requests foram ENVIADOS (não respondidos)
sent_times = [...]  # em nanosegundos
latencies = [...]   # em nanosegundos (correspondentes)

# Calcular inter-arrival times reais
inter_arrivals = np.diff(sent_times)

# Em open-loop: inter_arrivals devem ser aproximadamente 1/λ (exponencial)
# Em closed-loop: inter_arrivals ≈ latencies[:-1] (correlação = 1)
correlation = np.corrcoef(inter_arrivals, latencies[:-1])[0, 1]
print(f"Correlação inter-arrival vs latência: {correlation:.3f}")
# Se > 0.8: provavelmente coordinated omission
# Se < 0.2: provavelmente open-loop correto
```

**Sinal 2: Throughput cai quando latência sobe**

Em sistemas reais (open-loop), throughput é constante (definido pelo gerador) e latência sobe. Em closed-loop, throughput cai automaticamente quando latência sobe.

```bash
# Comparar taxa de envio vs taxa de resposta durante pico
# Em closed-loop: ambas caem juntas
# Em open-loop: envio mantém-se, respostas ficam para trás (latência sobe)
```

**Sinal 3: p99 suspeitosamente baixo comparado ao MAX**

```
Razão p99/MAX razoável (open-loop): < 10×
Razão p99/MAX com CO: > 100× (p99 é artificialmente baixo)

Exemplo real de CO:
p50=1ms, p99=3ms, p99.9=5ms, MAX=450ms
→ Razão MAX/p99.9 = 90× → suspeita alta de coordinated omission
```

### 4.2 Ferramentas que corrigem CO nativamente

| Ferramenta | CO correction | Open-loop | Notas |
|------------|--------------|-----------|-------|
| **wrk2** | Sim (HdrHistogram) | Sim | Melhor para HTTP micro-benchmarks |
| **Gatling** | Parcial | Configurável | `pauses(none)` elimina waits |
| **k6** | Não nativo | Sim (arrival-rate) | `constant-arrival-rate` elimina CO |
| **JMeter** | Não | Não (por padrão) | Closed-loop por default |
| **Locust** | Não | Configurável | `wait_time = constant(0)` |
| **JMH** | Sim | Throughput mode | `@BenchmarkMode(Mode.Throughput)` |

```bash
# wrk2: open-loop com HDR histogram e CO correction
# -R: rate em req/s (open-loop)
wrk2 -t4 -c100 -d60s -R1000 --latency http://localhost:8080/api

# k6: open-loop com constant-arrival-rate
# O gerador dispara λ req/s independente de respostas
cat > k6_open.js << 'EOF'
export const options = {
  scenarios: {
    constant_load: {
      executor: 'constant-arrival-rate',
      rate: 1000,
      timeUnit: '1s',
      duration: '60s',
      preAllocatedVUs: 200,
    },
  },
  discardResponseBodies: true,
};
export default function() { http.get('http://localhost:8080/api'); }
EOF
k6 run k6_open.js
```

### 4.3 JMH: coordinated omission em microbenchmarks

```java
// ERRADO: Throughput mode mede ops/s mas latência de AverageTime
// não sofre de CO porque é single-threaded por default
@BenchmarkMode(Mode.AverageTime)  // OK: mede latência sem CO
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@State(Scope.Benchmark)
public class MyBenchmark {
    
    @Benchmark
    public Object measureLatency(Blackhole bh) {
        // Este modo mede o tempo de cada invocação isoladamente
        // Sem CO porque não há "taxa de chegada" — é single-threaded
        return expensiveOperation();
    }
}

// Para simular carga real com múltiplas threads e detectar CO:
@BenchmarkMode(Mode.SampleTime)   // Sample mode: coleta histograma de latências
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Threads(10)
public class ConcurrentBenchmark {
    @Benchmark
    public Object concurrentLatency() {
        return expensiveOperation();
    }
}
```

---

## 5. Como medir corretamente

### 5.1 Protocolo de medição sem coordinated omission

**Passo 1: Escolher taxa de chegada alvo**
Definir λ como a carga que o sistema deve suportar em produção (não a carga máxima que o sistema aguenta).

**Passo 2: Usar gerador open-loop**
Timer independente dispara requests a λ req/s, sem esperar respostas. Número de requests em voo (in-flight) pode crescer.

**Passo 3: Medir latência desde o instante planejado de chegada**
```java
long plannedArrivalNs = scheduledTime;  // quando o request DEVERIA ter chegado
// ... processamento assíncrono ...
long latencyNs = System.nanoTime() - plannedArrivalNs;  // inclui tempo de espera
```

**Passo 4: Usar HDR Histogram para registrar**
```java
Histogram h = new Histogram(TimeUnit.SECONDS.toNanos(10), 3);
// Se usar open-loop puro: recordValue simples é correto
h.recordValue(latencyNs);

// Se usar closed-loop mas quiser corrigir post-hoc:
long expectedIntervalNs = (long)(1e9 / targetRatePerSecond);
h.recordValueWithExpectedInterval(latencyNs, expectedIntervalNs);
```

**Passo 5: Reportar percentis completos**
```java
System.out.printf("p50=%.3fms%n", h.getValueAtPercentile(50.0) / 1e6);
System.out.printf("p90=%.3fms%n", h.getValueAtPercentile(90.0) / 1e6);
System.out.printf("p99=%.3fms%n", h.getValueAtPercentile(99.0) / 1e6);
System.out.printf("p99.9=%.3fms%n", h.getValueAtPercentile(99.9) / 1e6);
System.out.printf("p99.99=%.3fms%n", h.getValueAtPercentile(99.99) / 1e6);
System.out.printf("MAX=%.3fms%n", h.getMaxValue() / 1e6);
```

### 5.2 Saturação controlada: quando closed-loop é aceitável

Closed-loop é aceitável quando:
- Você quer medir **throughput máximo** (não latência)
- Você tem um único usuário sequencial (pipeline de batch)
- Você está testando um sistema onde chega exatamente 1 request por vez por design

Nesses casos, ainda use HDR Histogram para os percentis, mas não aplique CO correction (não é necessária).

### 5.3 Configurando limites de in-flight requests

Em open-loop puro, o número de requests in-flight pode crescer ilimitadamente se o sistema saturar, causando OOM no cliente. Configure um limite sensato:

```java
// Semaphore para limitar requests in-flight
Semaphore inFlightSemaphore = new Semaphore(maxInFlight);

scheduler.scheduleAtFixedRate(() -> {
    if (!inFlightSemaphore.tryAcquire()) {
        // Registrar timeout/rejeição em vez de pular silenciosamente
        histogram.recordValue(timeoutNs);
        return;
    }
    long planned = System.nanoTime();
    asyncClient.send(request).whenComplete((r, e) -> {
        inFlightSemaphore.release();
        histogram.recordValue(System.nanoTime() - planned);
    });
}, 0, intervalNs, TimeUnit.NANOSECONDS);
```

---

## 6. Tuning & decisões

### 6.1 Quando a diferença importa mais

| Cenário | Impacto de CO | Razão |
|---------|--------------|-------|
| Serviço com GC pauses longas | Alto | Pauses causam rajadas de requests esperando |
| API com p99 SLO apertado | Alto | CO subestima p99 dramaticamente |
| Sistema de pagamentos/financeiro | Crítico | Falso senso de segurança nos SLOs |
| Background job batch | Baixo | Latência não é a métrica principal |
| Cache hit-rate benchmark | Negligível | Latência muito consistente, CO mínimo |

### 6.2 Quantificando o erro de CO nos seus dados históricos

Se você tem dados históricos de um sistema em produção (Datadog, Prometheus), compare com benchmarks de load test:

```python
# Se p99_producao >> p99_loadtest, suspeitar de CO
ratio = p99_producao / p99_loadtest

if ratio > 5:
    print(f"ALERTA: p99 produção {ratio:.0f}× maior que load test")
    print("Causa provável: coordinated omission no load test")
elif ratio > 2:
    print("Discrepância significativa — investigar CO e diferenças de ambiente")
else:
    print("Resultados coerentes — load test provavelmente válido")
```

### 6.3 Refazendo benchmarks históricos com correção

Se você tem logs de um load test closed-loop com timestamps de envio e resposta:

```python
import numpy as np

# Dados do log: (sent_ts_ns, completed_ts_ns)
events = [(t_sent, t_completed), ...]

# Taxa de chegada desejada
lambda_target = 1000  # req/s
expected_interval_ns = int(1e9 / lambda_target)

# Latências observadas
latencies = [t_completed - t_sent for t_sent, t_completed in events]

# Corrigir com HDR-style correction
def apply_co_correction(latencies, expected_interval_ns):
    corrected = []
    for lat in latencies:
        corrected.append(lat)
        missing = lat - expected_interval_ns
        while missing >= expected_interval_ns:
            corrected.append(missing)
            missing -= expected_interval_ns
    return sorted(corrected)

corrected = apply_co_correction(latencies, expected_interval_ns)

def percentile(data, p):
    idx = int(len(data) * p / 100)
    return data[min(idx, len(data)-1)]

print(f"ANTES da correção: p99={percentile(sorted(latencies), 99)/1e6:.1f}ms")
print(f"APÓS  a correção:  p99={percentile(corrected, 99)/1e6:.1f}ms")
```

---

## 7. Anti-patterns & armadilhas

### 7.1 "Mas meu sistema usa requisições síncronas em produção também"

Mesmo se o *cliente* em produção espera a resposta antes de enviar o próximo request, isso não elimina o problema — apenas muda a escala. Se você tem 10.000 usuários simultâneos que cada um faz requests sequenciais, do ponto de vista do servidor são chegadas independentes a uma taxa combinada.

O benchmark single-threaded closed-loop simula 1 usuário. Para simular 10.000 usuários, você precisaria de 10.000 threads/coroutines, cada uma com seu próprio closed-loop — e isso equivale a um open-loop do ponto de vista do servidor.

### 7.2 Usar médias para reportar SLOs

Média de latência esconde completamente os eventos de cauda. Um sistema com latência média de 5ms pode ter p99 de 500ms se 1% dos requests são lentos.

**Regra:** nunca assinar um SLO de latência baseado em média. Use sempre p99 ou p99.9.

### 7.3 Ignorar MAX como "outlier"

MAX em um histograma de latência não é ruído — é dado real que representa o pior caso que um usuário experimentou durante o período medido. Descartar o MAX ("foi só um outlier") é especialmente perigoso em sistemas financeiros ou de saúde.

HdrHistogram preserva MAX com precisão. Outros sistemas (Prometheus histograms, StatsD) descartam MAX por design — eles coletam aproximações, não exatos.

### 7.4 Confiar nos relatórios padrão de ferramentas populares

JMeter por padrão: closed-loop + médias na tela principal. Para usar JMeter corretamente:
1. Adicionar `jp@gc - Response Times Over Time` listener
2. Usar o plugin de percentis corretos
3. Configurar `Constant Throughput Timer` para aproximar open-loop

Gatling por padrão: calcula percentis corretos, mas o executor é closed-loop. Para open-loop: usar `pauses(none)` + `constantUsersPerSec` injection.

---

## 8. Casos reais / war stories

### 8.1 O "ótimo" load test que escondia um catástrofe

Um serviço de e-commerce rodava load tests mensais com JMeter configurado com 50 threads em closed-loop, simulando 50 usuários concorrentes. O relatório consistentemente mostrava p99 = 45ms, abaixo do SLO de 100ms.

Em Black Friday, com 8.000 usuários simultâneos, o p99 foi para 4.200ms. O site ficou efetivamente inacessível.

Análise post-mortem: o teste com 50 threads simulava `50 × 1/μ = 50 × 30ms = ~1.667 req/s` (porque cada thread esperava a resposta). Em produção, 8.000 usuários geravam `8.000 × (1 request a cada 2s) = 4.000 req/s`. O sistema nunca foi testado acima de 1.667 req/s — e em 4.000 req/s entrava em colapso.

**Correção:** Substituir JMeter por wrk2 com `-R 4000` e `-c 200` (200 conexões em voo). O test revelou p99 = 380ms já a 4.000 req/s — o problema teria sido detectado antes.

### 8.2 Descobrindo GC pauses invisíveis

Um time reportou que o GC estava "sob controle" — os logs mostravam pauses de G1 de máximo 50ms, e o load test mostrava p99 = 60ms. Parecia coerente.

Com wrk2 em open-loop a 500 req/s (a carga de produção), o p99 foi para 420ms. A explicação: durante uma pausa de 50ms, `500 × 0.05 = 25 requests` chegavam e esperavam. Esses 25 requests tinham latência de `50ms + tempo_de_servico = ~80ms`. O percentil 99 de 500 req/s por 60s = 30.000 amostras: o 1% superior = 300 amostras. Muitas dessas 300 amostras eram os requests que esperaram durante GC pauses.

Com closed-loop, as pauses de GC *reduziam* o número de requests enviados durante a pausa (o thread estava esperando), então os requests lentos eram sempre < 1% do total — nunca apareciam no p99.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Demonstrar quantitativamente o efeito de coordinated omission em um sistema com eventos lentos periódicos, e aplicar a correção.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Dependências: HdrHistogram 2.2.2 (https://github.com/HdrHistogram/HdrHistogram)
Tempo esperado: 60 minutos
```

### 9.3 Servidor com eventos lentos periódicos

```java
// SlowServer.java — simula um servidor com GC pauses periódicas
import com.sun.net.httpserver.*;
import java.io.*;
import java.net.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class SlowServer {
    static AtomicLong requestCount = new AtomicLong();
    
    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/fast", exchange -> {
            long req = requestCount.incrementAndGet();
            
            // Simula "GC pause" a cada 100 requests: dorme 200ms
            if (req % 100 == 0) {
                Thread.sleep(200);
            } else {
                Thread.sleep(2); // serviço normal: 2ms
            }
            
            byte[] resp = "ok".getBytes();
            exchange.sendResponseHeaders(200, resp.length);
            exchange.getResponseBody().write(resp);
            exchange.getResponseBody().close();
        });
        server.setExecutor(Executors.newFixedThreadPool(50));
        server.start();
        System.out.println("Servidor em http://localhost:8080/fast");
    }
}
```

### 9.4 Clientes: closed-loop vs open-loop

```java
// LatencyBenchmark.java
import org.HdrHistogram.*;
import java.net.*;
import java.net.http.*;
import java.time.*;
import java.util.concurrent.*;

public class LatencyBenchmark {
    
    static final String URL = "http://localhost:8080/fast";
    static final int TARGET_RPS = 500;
    static final int DURATION_SECS = 30;
    
    public static void main(String[] args) throws Exception {
        String mode = args.length > 0 ? args[0] : "closed";
        
        if (mode.equals("closed")) {
            runClosedLoop();
        } else {
            runOpenLoop();
        }
    }
    
    static void runClosedLoop() throws Exception {
        System.out.println("=== CLOSED-LOOP (coordinated omission) ===");
        HttpClient client = HttpClient.newHttpClient();
        Histogram h = new Histogram(TimeUnit.SECONDS.toNanos(10), 3);
        
        long start = System.nanoTime();
        long end = start + (long)(DURATION_SECS * 1e9);
        int count = 0;
        
        while (System.nanoTime() < end) {
            long t0 = System.nanoTime();
            client.send(HttpRequest.newBuilder(URI.create(URL)).build(),
                        HttpResponse.BodyHandlers.discarding());
            h.recordValue(System.nanoTime() - t0);
            count++;
        }
        
        printHistogram(h, count, "CLOSED-LOOP");
    }
    
    static void runOpenLoop() throws Exception {
        System.out.println("=== OPEN-LOOP (correto) ===");
        HttpClient client = HttpClient.newHttpClient();
        Histogram h = new Histogram(TimeUnit.SECONDS.toNanos(10), 3);
        long expectedInterval = (long)(1e9 / TARGET_RPS);
        
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);
        CountDownLatch done = new CountDownLatch(1);
        
        scheduler.scheduleAtFixedRate(() -> {
            long planned = System.nanoTime();
            client.sendAsync(
                HttpRequest.newBuilder(URI.create(URL)).build(),
                HttpResponse.BodyHandlers.discarding()
            ).thenAccept(r -> {
                long latency = System.nanoTime() - planned;
                synchronized (h) {
                    h.recordValueWithExpectedInterval(latency, expectedInterval);
                }
            });
        }, 0, expectedInterval, TimeUnit.NANOSECONDS);
        
        Thread.sleep(DURATION_SECS * 1000);
        scheduler.shutdown();
        
        printHistogram(h, h.getTotalCount(), "OPEN-LOOP + CO-CORRECTION");
    }
    
    static void printHistogram(Histogram h, long count, String label) {
        System.out.printf("%n--- %s ---%n", label);
        System.out.printf("Total requests: %d%n", count);
        System.out.printf("p50  = %.3f ms%n", h.getValueAtPercentile(50) / 1e6);
        System.out.printf("p90  = %.3f ms%n", h.getValueAtPercentile(90) / 1e6);
        System.out.printf("p99  = %.3f ms%n", h.getValueAtPercentile(99) / 1e6);
        System.out.printf("p99.9= %.3f ms%n", h.getValueAtPercentile(99.9) / 1e6);
        System.out.printf("MAX  = %.3f ms%n", h.getMaxValue() / 1e6);
        System.out.printf("Razão MAX/p99 = %.1fx%n",
            (double)h.getMaxValue() / h.getValueAtPercentile(99));
    }
}
```

### 9.5 Critérios de sucesso

Compile e execute ambos os modos. Os resultados esperados com o servidor de exemplo:

| Métrica | Closed-Loop | Open-Loop + Correção |
|---------|------------|---------------------|
| p50 | ~2ms | ~2ms |
| p99 | ~5ms (ERRADO) | ~200ms (CORRETO) |
| MAX | ~200ms | ~200ms |
| Razão MAX/p99 | >40× | <2× |

Se a razão MAX/p99 no closed-loop for > 20×, você demonstrou o efeito de coordinated omission. Se o open-loop mostrar p99 próximo do MAX (~200ms), você demonstrou a correção.

---

## 10. Leitura adicional canônica

1. **Gil Tene — "How NOT to Measure Latency" (StrangeLoop 2015)**
   - A apresentação original. ~40 minutos. Obrigatória para qualquer performance engineer.

2. **HdrHistogram — GitHub e documentação**
   - https://github.com/HdrHistogram/HdrHistogram — código, bindings para múltiplas linguagens, documentação do algoritmo de CO correction.

3. **Gil Tene — "Wrking Stiff" (blog post, 2016)**
   - Justificativa técnica completa do wrk2. Como open-loop e HDR histogram se combinam.

4. **Baron Schwartz — "Why Percentiles Don't Work the Way You Think" (2015)**
   - https://www.percona.com — complementa o CO discussion com armadilhas de histogramas aproximados.

5. **Azul Systems — "Java Benchmarking" white paper**
   - Coordinated omission em contexto de benchmarking JVM com JMH.

6. **Martin Thompson — "Aeron" e "Agrona"**
   - Sistemas de messaging de alta frequência que usam HDR histogram e open-loop por design.

---

## 11. Auto-avaliação

**Questão 1 — Diagnóstico:**
Um relatório de load test mostra p50=2ms, p99=4ms, MAX=350ms. A razão MAX/p99 é 87×. Que conclusão você tira? Como confirmaria?

**Questão 2 — Cálculo:**
Um sistema processa 2.000 req/s. Uma pausa de GC dura 150ms. Quantos requests são "omitidos" em um teste closed-loop durante essa pausa? Qual seria a latência desses requests em um teste open-loop correto?

**Questão 3 — Por que:**
Por que usar `recordValueWithExpectedInterval` em vez de `recordValue` simples corrige o problema de coordinated omission? Descreva o que acontece internamente no HdrHistogram.

**Questão 4 — O que aconteceria se:**
Você tem um sistema com p99 real de 500ms mas roda um closed-loop test e obtém p99=10ms. O que acontece com os resultados se você dobrar a taxa de chegada λ sem mudar nada no sistema? O p99 medido pelo closed-loop vai dobrar, ficar igual, ou mudar de outra forma?

**Questão 5 — Projeto:**
Você herdou um benchmark JMeter que seu time usa há 3 anos. O relatório mostra p99=50ms e vocês têm SLO de 100ms. Como você determinaria se os dados são confiáveis ou sofrem de coordinated omission? Descreva o processo de investigação e, se confirmado CO, como você refaria o benchmark corretamente.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
Forte indicação de coordinated omission. Em um sistema saudável medido corretamente, MAX/p99 raramente excede 10×. Razão de 87× indica que o p99 está sendo artificialmente suprimido — os eventos lentos (que causaram o MAX de 350ms) não estão aparecendo no p99 porque o gerador de carga reduziu a taxa de chegada durante esses eventos. Para confirmar: calcular a correlação entre inter-arrival times e latências (Q1 da seção 4.1) — se > 0.8, é CO. Alternativamente, rodar o mesmo teste com wrk2 em open-loop e comparar os percentis.

**Q2:**
Omitidos = λ × T = 2.000 × 0.150 = 300 requests. Em um teste open-loop correto, esses 300 requests chegariam durante a pausa e esperariam: o primeiro esperaria ~0ms (chegou logo antes da pausa), o último esperaria ~150ms (chegou logo antes de a pausa terminar). Latências vão de ~serviço (2ms) até ~150ms + serviço. A mediana desses requests omitidos tem latência de ~75ms — valores que nunca aparecem no histograma closed-loop.

**Q3:**
`recordValueWithExpectedInterval(v, e)` insere no histograma não apenas o valor `v` medido, mas também todos os valores `v-e, v-2e, ..., e` que *deveriam ter sido medidos* por requests que chegaram durante o evento lento. Esses valores fictícios representam os requests omitidos que esperaram durações decrescentes durante o evento. O resultado é um histograma que inclui a distribuição completa de latências que os usuários reais teriam experimentado, incluindo os que ficaram na fila.

**Q4:**
O p99 medido pelo closed-loop vai aumentar, mas não dobrar de forma proporcional. Com λ dobrado, cada thread fecha o loop mais rapidamente (envia mais requests por unidade de tempo), mas ainda coordena com o sistema. O efeito de CO permanece — possivelmente pior. Em um open-loop, dobrar λ com o sistema já próximo de saturação causaria explosão de latência (teoria de filas). O closed-loop vai "autolimitar" mais agressivamente, dando a falsa impressão de que o sistema escala melhor do que realmente escala.

**Q5:**
1. **Investigar o relatório atual:** Calcular razão MAX/p99. Se > 20×, suspeitar de CO. 2. **Verificar configuração JMeter:** Checar se usa `Timer` ou `Synchronizing Timer` — esses causam closed-loop. Checar se `Number of Threads` é fixo com loop. 3. **Correlação empírica:** Extrair log de timestamps de envio e recebimento, calcular correlação inter-arrival vs latência. 4. **Teste de comparação:** Rodar o mesmo endpoint com wrk2 ou k6 em open-loop à mesma taxa de chegada. Comparar percentis. 5. **Refazer corretamente:** Usar k6 com `constant-arrival-rate`, medir tempo desde o disparo (não desde o envio real), usar HDR histogram para percentis. Documentar que o SLO de 100ms agora precisa ser revalidado com os dados corretos.

</details>
