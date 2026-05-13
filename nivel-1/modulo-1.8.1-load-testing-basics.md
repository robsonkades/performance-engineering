# Módulo 1.8.1 — Load Testing: Fundamentos e Armadilhas

> **Pré-requisitos:** módulos 1.1.2 (Estatística para Performance), 1.1.3 (Little's Law), 1.6.3 (JMH)
> **Tempo estimado:** 4 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### O problema que os testes de carga deveriam resolver — e frequentemente não resolvem

Um sistema passou em todos os testes de carga. QA aprovou. O deploy foi para produção. No dia do lançamento, com 5× a carga dos testes, o serviço apresentou p99 de 15 segundos. Usuários viam timeouts. O CEO queria explicações.

O motivo não era um bug. Era a maneira como o teste foi executado: 500 virtual users em JMeter, modo padrão (closed-loop). Cada virtual user enviava uma requisição, esperava a resposta, e enviava a próxima. Quando o servidor ficou mais lento, os virtual users naturalmente diminuíram a taxa de envio — "ajudando" o servidor sem que ninguém percebesse.

O teste media "latência quando o sistema consegue responder", não "latência quando usuários chegam independentemente". Em produção, 500 req/s chegam a 500 req/s mesmo que o servidor esteja demorando 3 segundos por requisição. Isso forma filas. As filas crescem. O p99 vai para 15 segundos.

Este problema tem um nome: **coordinated omission**, documentado e nomeado por Gil Tene (CTO Azul Systems, criador do HdrHistogram) em 2014.

### Por que isso importa

Load testing é a única forma de validar SLOs (Service Level Objectives) antes de chegar à produção. Feito incorretamente, dá falsa confiança — pior do que não testar. Feito corretamente, é a última linha de defesa antes de um incidente de produção.

### Sintomas de que seus load tests estão errados

- p50 e p99 diferem por menos de 5× (em sistemas reais, a cauda é longa)
- Throughput "perfeito" com qualquer número de VUs, independentemente da latência do servidor
- Aplicação nunca forma fila durante o teste, mesmo sob carga alta
- Soak test de 30 minutos "passou", mas produção degrada em 3 horas
- Resultados de load test não são reproduzíveis entre execuções

---

## 2. Fundamentos Conceituais

### 2.1 SLO, SLA, SLI — a base do que você está medindo

**SLI (Service Level Indicator):** métrica que você mede. Exemplos: latência de p99, taxa de erros, throughput.

**SLO (Service Level Objective):** meta interna que você define para o SLI. Exemplo: "p99 < 200ms, error rate < 0.1%". É o que você valida no load test.

**SLA (Service Level Agreement):** compromisso contratual com clientes baseado nos SLOs. Violação de SLA tem consequências (penalidades, créditos). SLOs devem ser mais conservadores que SLAs.

```
Hierarquia:
SLA (contratual, externo): p99 < 500ms
  ↓ buffer de segurança
SLO (meta interna):        p99 < 200ms   ← valide isso no load test
  ↓ medido por
SLI (métrica real):        p99 = 147ms   ← o que seus instrumentos reportam
```

### 2.2 Tipos de teste de carga

| Tipo | Duração típica | Objetivo | O que detecta |
|------|---------------|----------|---------------|
| **Smoke test** | 5 min | Verificar que funciona com 1 VU | Erros básicos, startup |
| **Load test** | 30 min – 2 h | Validar SLOs sob carga esperada | Bottlenecks, limites de pool |
| **Stress test** | 20–60 min | Encontrar ponto de ruptura | Capacidade máxima, fail mode |
| **Soak test** | 4–24 h | Estabilidade temporal | Memory leaks, resource leaks |
| **Spike test** | 5–15 min | Pico súbito e recuperação | Elasticidade, timeout handling |
| **Capacity test** | 2–4 h | Modelar custo × throughput | Dimensionamento de infra |

### 2.3 Closed-loop vs. Open-loop

**Closed-loop (virtual users):** cada virtual user termina uma requisição antes de enviar a próxima. A taxa efetiva de requisições é `min(N_VU, throughput_máximo_do_server)`. Quando o servidor fica lento, a taxa cai automaticamente.

**Open-loop (arrival rate):** requisições chegam a uma taxa fixa, independente do estado do servidor. É o modelo correto para representar usuários reais. Quando o servidor fica lento, requisições se acumulam em fila — exatamente o que acontece em produção.

```
Closed-loop com 100 VUs (servidor lento = 500ms/req):
  Taxa = 100 VUs / 0.5s = 200 req/s  ← taxa CAI quando servidor fica lento

Open-loop com 400 req/s (servidor lento = 500ms/req):
  Fila cresce: 400 req/s chegam, ~200 req/s são processadas
  Fila em t=10s: (400-200) × 10 = 2000 requisições esperando
  p99 inclui tempo de fila: → latência explode
```

### 2.4 Coordinated Omission

Fenômeno onde o gerador de carga "coordena" com o servidor, reduzindo involuntariamente a pressão quando o servidor fica lento. O resultado é que testes medem "latência quando não há fila", não "latência com carga real".

É coordenado porque o gerador e o servidor inadvertidamente colaboram para manter o sistema parecer saudável. É omissão porque os intervalos longos (a latência alta do servidor) são omitidos do histograma — ao invés de ser registrado como "latência de 2s", o VU simplesmente "não enviou outra requisição ainda".

---

## 3. Base Teórica

### 3.1 Little's Law aplicada a load testing

A Lei de Little (L = λ × W) permite calcular o número de virtual users necessários para um dado throughput e latência:

```
L = λ × W

L = número de requisições em progresso (VUs ativos)
λ = throughput (req/s)
W = latência média (em segundos)

Exemplo:
  Alvo: 100 req/s com latência média de 200ms
  VUs necessários = 100 × 0.200 = 20 VUs simultâneos

  Se latência sobe para 500ms com mesma carga:
  VUs em progresso = 100 × 0.500 = 50 VUs simultâneos

Implicação para closed-loop:
  Com 20 VUs fixos em closed-loop:
    Se latência sobe para 500ms: cada VU faz 1/0.5 = 2 req/s
    Taxa real = 20 × 2 = 40 req/s ← servidor ALIVIADO automaticamente
  
  Com open-loop a 100 req/s:
    Se latência sobe para 500ms: 50 VUs em progresso
    Gerador precisa de maxVUs ≥ 50 para manter a taxa
    Caso contrário: throttling no gerador, não no servidor
```

### 3.2 Modelo M/M/1 — capacidade do servidor

Modelando o servidor como uma fila M/M/1 (chegadas Poisson, tempo de serviço exponencial, 1 servidor):

```
μ = throughput máximo do servidor (req/s)
λ = taxa de chegada (req/s)
ρ = λ/μ = utilização (0.0 a 1.0)

Tempo médio de espera na fila:
  W_fila = ρ / (μ × (1 - ρ))

Tempo médio total (serviço + fila):
  W_total = 1/μ + ρ / (μ × (1 - ρ)) = 1 / (μ × (1 - ρ))

Exemplo:
  μ = 500 req/s (capacidade do servidor)
  λ = 400 req/s → ρ = 0.80

  W_total = 1 / (500 × (1 - 0.80)) = 1 / 100 = 10ms de fila
  W_total = serviço + fila = 2ms + 10ms = 12ms

  λ = 490 req/s → ρ = 0.98
  W_total = 1 / (500 × 0.02) = 100ms de fila  ← 10× mais com apenas 22.5% mais carga

  λ = 499 req/s → ρ = 0.998
  W_total = 1 / (500 × 0.002) = 1000ms de fila  ← colapso
```

Este é o "hockey stick" de latência: abaixo de ~70–80% de utilização, a fila é pequena. Acima de 90%, a latência explode. O load test deve encontrar este ponto de inflexão.

### 3.3 Prova matemática da coordinated omission

```
Cenário: servidor com latência normal = 10ms, latência degradada = 1000ms (1% dos requests)

Medição correta (open-loop):
  99% dos requests: 10ms
  1% dos requests: 1000ms
  p99 ≈ 1000ms  ← inclui o request lento

Medição com coordinated omission (closed-loop com 1 VU):
  VU envia request → 10ms → envia próximo
  VU envia request → 1000ms → espera → envia próximo
  Durante o 1000ms, o VU enviou apenas 1 request (ao invés de ~100)
  O histograma tem 1 sample de 1000ms e 99 samples de 10ms
  p99 = 10ms ← o sample de 1000ms ficou em p100!
  
  Com N requests totais = 10.000:
    10.000 × (99/100) = 9.900 requests de 10ms (duração do VU: 99s)
    10.000 × (1/100)  = 100 requests de 1000ms (duração do VU: 100s)
    Total de amostras: 10.000
    p99 = percentil 99 de {10ms × 9.900, 1000ms × 100}
    p99 ≈ 10ms → o threshold de 990 está dentro das 9.900 amostras de 10ms
    
  Conclusão: p99 parece 10ms, mas 1% dos USUÁRIOS esperam 1000ms
```

### 3.4 HdrHistogram — precisão estatística

HdrHistogram resolve o problema de precisão em histogramas de latência:

```
Histograma de bucket fixo (linear):
  Buckets: 0-100ms, 100-200ms, ...
  Resolução: 100ms — não consegue distinguir 5ms de 95ms (ambos no bucket 0-100ms)

HdrHistogram (logarítmico):
  Valores 1–1.000.000 µs com 3 dígitos significativos
  Resolução: 1µs para valores < 1000µs, 1ms para valores < 1s, etc.
  Memória: ~185KB para toda a faixa (independente do número de amostras)

Implementação:
  - Array de buckets log-linear (sub-buckets dentro de faixas logarítmicas)
  - add(value): O(1) — apenas increment de bucket
  - getValueAtPercentile(p): O(log N) — percorre buckets até acumular p%
  - Thread-safe com Writer-Reader via CAS
```

---

## 4. Funcionamento na JVM

### 4.1 Como os load testers implementam virtual users

**JMeter (thread-per-VU):**
```
Cada virtual user = 1 Java thread
100 VUs = 100 threads no JVM do JMeter
Overhead: ~1MB de stack por thread × 100 = 100MB só de stacks
Limite prático: ~500-1000 VUs antes de thrashing do JMeter
```

**Gatling (actor-per-VU via Akka + Netty):**
```
Cada virtual user = 1 Akka actor (não uma thread!)
Centenas de VUs compartilham um pool de Netty event loop threads
10.000 VUs podem usar apenas 8 threads de I/O
Overhead: <<1KB por actor (apenas estado do cenário)
Pode gerar carga massiva de um único laptop
```

**k6 (coroutine-per-VU via Go):**
```
Cada virtual user = 1 goroutine Go
Goroutines são M:N threads (multiplexadas em OS threads)
Overhead: ~4KB por goroutine inicial (cresce sob demanda)
1 CPU core pode sustentar centenas de VUs concorrentes
```

### 4.2 Impacto do JIT no load test

O JVM da aplicação sendo testada passa por compilação JIT durante o início do load test. Isso invalida medições coletadas nas primeiras iterações:

```
Fases de compilação durante load test (sem warm-up):
  t=0s–10s:  Tier 1 (C1) — interpretado + profiling
             Latência alta (~2× overhead de interpretação)
  t=10s–60s: Tier 4 (C2) compilando hot methods
             Latência decrescente e inconsistente
  t=60s+:    Código quente totalmente compilado
             Steady state — medições válidas

Erro comum: coletar métricas desde t=0 e reportar média global
  A média inclui o período de warm-up → subestima performance real
  E inclui o período de JIT thrashing → pode inflar latência

Correto: ignorar os primeiros 2-3 minutos, medir apenas steady state
  Gatling: rampUsersPerSec(1).to(target).during(120.seconds) antes de medir
  k6: usar `stages` com warm-up stage, ou `startVUs` menor
```

### 4.3 Connection pooling sob load

Quando a carga sobe, os connection pools se tornam o primeiro gargalo:

```
HikariCP com maximumPoolSize=10, carga = 200 req/s, latência DB = 20ms:
  Conexões simultâneas necessárias = 200 × 0.020 = 4 conexões (Little's Law)
  4 < 10 → pool não é gargalo ✓

Se carga sobe para 800 req/s:
  Conexões simultâneas necessárias = 800 × 0.020 = 16 conexões
  16 > 10 → pool SATURADO → requests ficam em fila no pool
  Cada request espera: (16 - 10) / 10 = 0.6 conexões esperando em média
  Tempo médio de fila de pool = muito variável, depende de distribuição

Sintoma no load test:
  p50 baixo (requests que pegam conexão rapidamente)
  p99 alto (requests que ficam na fila do pool)
  Curva bimodal no histograma de latência
```

### 4.4 GC pauses durante load test

Cada GC pause introduz uma spike de latência. Em load test, o padrão:

```
Load test timeline com G1GC:
  t=0s–30s:  heap crescendo, Minor GC frequente (~100ms de pausa cada)
  t=30s–60s: heap estabiliza, Young GC a cada ~2s (~50ms de pausa)
  t=60s+:    steady state, padrão regular de GC
  
  Se heap sizing errado (-Xmx muito pequeno para a carga):
  t=120s: heap cheio → Full GC → 2-5 segundos de STW → p99 explode
  
Detectar no load test:
  Picos regulares de latência a cada ~30-60s → GC Young Collection
  Pico esporádico de 2-5s → Full GC (emergência — sizing errado)
  Correlacionar com GC log: -Xlog:gc*:file=gc.log:time,uptime
```

---

## 5. Ferramentas e Instrumentação

### 5.1 Comparação de ferramentas

| Ferramenta | Modelo VU | Linguagem script | Protocolo | Open-loop? | Melhor para |
|------------|----------|-----------------|-----------|-----------|-------------|
| **Gatling** | Actor | Scala/Java DSL | HTTP, WS | Sim (nativo) | CI/CD, REST, relatórios |
| **k6** | Goroutine | JavaScript | HTTP, gRPC, WS | Sim (arrival-rate) | Scripting flexível, threshold |
| **JMeter** | Thread | GUI + XML | HTTP, JDBC, JMS | Não (default) | Legado, JDBC, não-devs |
| **wrk2** | Coroutine | Lua (opcional) | HTTP simples | Sim | Benchmarks rápidos, CLI |
| **Locust** | Coroutine | Python | HTTP | Não (default) | Prototipagem, extensível |
| **Artillery** | Async/event | YAML + JS | HTTP, WS | Sim | Serverless, simplicidade |

> **Regra prática:** Se precisar de open-loop (e você precisa), use Gatling, k6 com `constant-arrival-rate`, ou wrk2. Evite JMeter sem Throughput Shaping Timer.

### 5.2 HdrHistogram — uso correto em Java

```java
import org.HdrHistogram.Histogram;
import org.HdrHistogram.SingleWriterRecorder;

// Para coleta single-writer (uma thread registra, outra lê):
SingleWriterRecorder recorder = new SingleWriterRecorder(3600000000L, 3);
// max 1h em nanosegundos, 3 dígitos significativos

// Em cada request (thread única de escrita):
long startNs = System.nanoTime();
doRequest();
recorder.recordValue(System.nanoTime() - startNs);

// Para ler métricas (thread de relatório):
Histogram snapshot = recorder.getIntervalHistogram();
System.out.printf("p50:  %.2f ms%n", snapshot.getValueAtPercentile(50) / 1e6);
System.out.printf("p99:  %.2f ms%n", snapshot.getValueAtPercentile(99) / 1e6);
System.out.printf("p99.9: %.2f ms%n", snapshot.getValueAtPercentile(99.9) / 1e6);
System.out.printf("max:  %.2f ms%n", snapshot.getMaxValue() / 1e6);
System.out.printf("mean: %.2f ms%n", snapshot.getMean() / 1e6);
// NUNCA reportar apenas mean — é estatisticamente enganoso para latência
```

### 5.3 Instrumentação da JVM durante load test

```bash
# Flags para load test completo:
java \
  -Xms4g -Xmx4g \
  -XX:+AlwaysPreTouch \
  -XX:+FlightRecorder \
  -Xlog:gc*:file=gc.log:time,uptime:filecount=3,filesize=50m \
  -jar app.jar

# Iniciar JFR na duração do teste:
jcmd <pid> JFR.start \
  name=loadtest \
  settings=profile \
  duration=30m \
  filename=loadtest.jfr

# Monitorar thread pool via JMX em tempo real:
jcmd <pid> VM.native_memory detail

# Dump de thread pool stats (se Actuator habilitado no Spring):
# GET /actuator/metrics/executor.pool.size
# GET /actuator/metrics/hikaricp.connections.active
```

### 5.4 Correlação de métricas — timeline

```
Ferramenta de correlação: Grafana + Prometheus (ou Graphite)

Métricas da aplicação via Micrometer (Spring Boot):
  http_server_requests_seconds{quantile="0.99"}  ← latência p99
  hikaricp_connections_active                     ← pool utilization
  jvm_gc_pause_seconds_sum                        ← GC impact
  jvm_memory_used_bytes                           ← heap trend

Métricas do load test via k6/Gatling:
  http_req_duration_p99    ← do ponto de vista do cliente
  http_req_failed_rate     ← error rate do cliente
  vus_active               ← VUs simultâneos

Correlacionar:
  Se http_req_duration_p99 sobe em t=X:
    hikaricp_connections_active == pool_max? → pool saturado
    jvm_gc_pause_seconds_sum spike em t=X?   → GC pause
    vus_active muito acima do esperado?      → servidor acumulando
```

---

## 6. Metodologia Prática

### 6.1 Estrutura de um plano de teste completo

```
Fase 1 — Smoke test (5 min):
  Propósito: verificar que o sistema inicia e responde
  Carga: 1 VU, poucos requests
  Critério: zero erros, latência < 10× SLO

Fase 2 — Warm-up JIT (2–3 min):
  Propósito: deixar o JIT compilar código hot antes de medir
  Carga: ramp-up gradual de 0 para 20% da carga alvo
  Critério: não medir — apenas aquecer

Fase 3 — Load test / Baseline (30 min):
  Propósito: validar SLOs sob carga esperada
  Carga: carga esperada em produção (open-loop, arrival rate)
  Critério: p99 < SLO, error rate < 0.1%

Fase 4 — Stress test (20 min):
  Propósito: encontrar ponto de ruptura
  Carga: ramp-up de 100% para 300% da carga esperada
  Critério: identificar a carga onde p99 > SLO ou errors > 1%

Fase 5 — Soak test (4+ horas):
  Propósito: detectar degradação temporal
  Carga: 70% da carga máxima sustentável (encontrada na fase 4)
  Critério: p99 não deve crescer >20% entre hora 1 e hora 4
```

### 6.2 Como encontrar a capacidade máxima sustentável

```
Algoritmo de capacity testing:

1. Começar com carga = 50% da estimativa de capacidade
2. Medir p99 e error rate por 5 minutos
3. Se p99 < SLO e errors < 0.1%: aumentar carga em 20%
4. Se p99 > SLO OU errors > 0.1%: reduzir carga em 10%
5. Repetir até encontrar a carga máxima onde p99 ≤ SLO

Documentar:
  - Carga máxima sustentável (req/s)
  - p50, p90, p99, max nessa carga
  - Utilização de CPU, heap, pool de conexões
  - Qual recurso satura primeiro (capacity limiter)
```

### 6.3 Detecção de coordinated omission no resultado

```
Sinais de alerta no histograma de resultados:

1. Distribuição muito estreita:
   p50=50ms, p75=52ms, p99=58ms, max=95ms
   ← Suspeitoso: p99 apenas 16% acima do p50
   Normal: p99 deveria ser 3-10× o p50

2. Max está próximo do p99:
   p99=58ms, max=95ms  ← apenas 63% acima
   Normal com open-loop: max pode ser 10-100× o p99

3. Throughput perfeito durante picos de latência:
   Durante o período em que o servidor ficou lento,
   o throughput deveria ter DIMINUÍDO (requests acumulando)
   Se throughput manteve constante: estava em closed-loop e
   o servidor estava aliviando carga automaticamente
```

---

## 7. Hands-on / Laboratório

### Cenário

Um serviço de processamento de pedidos deve suportar 100 req/s com p99 < 500ms. Vamos implementar dois planos de teste — um incorreto (closed-loop) e um correto (open-loop) — e comparar os resultados com a mesma aplicação.

### Aplicação alvo

```java
package com.example.loadtest;

import org.springframework.web.bind.annotation.*;
import java.util.*;
import java.util.concurrent.ThreadLocalRandom;

@RestController
@RequestMapping("/api")
public class OrderController {

    @PostMapping("/orders")
    public Map<String, Object> createOrder(@RequestBody Map<String, Object> body)
            throws InterruptedException {

        // Latência realista: base 20ms ± 15ms
        int base = 20 + ThreadLocalRandom.current().nextInt(15);
        Thread.sleep(base);

        // 2% dos requests têm latência alta (slow query simulada)
        if (ThreadLocalRandom.current().nextInt(50) == 0) {
            Thread.sleep(500);
        }

        return Map.of(
            "orderId", UUID.randomUUID().toString(),
            "status", "CREATED"
        );
    }
}
```

### ❌ Plano de teste incorreto (JMeter closed-loop)

```xml
<!-- jmeter-closed-loop.jmx — Thread Group padrão (ERRADO) -->
<ThreadGroup>
    <numThreads>100</numThreads>   <!-- 100 VUs fixos -->
    <rampTime>10</rampTime>        <!-- ramp-up em 10s -->
    <loops>-1</loops>              <!-- loop infinito -->
    <!-- PROBLEMA: cada VU faz request → espera resposta → próximo request -->
    <!-- Quando servidor fica lento, VUs ficam esperando → taxa de req cai -->
    <!-- Isso é CLOSED-LOOP: pressão diminui automaticamente quando servidor fica lento -->
</ThreadGroup>

<!--
Resultado esperado deste plano (ENGANOSO):
  p50:  35ms   ← parece ótimo
  p99:  58ms   ← parece excelente (apenas 66% acima do p50)
  max:  612ms  ← o 2% com 500ms aparece "raramente"
  Throughput: ~2.700 req/s  ← absurdamente alto (100 VUs / 37ms = 2.700 req/s)
  
Conclusão enganosa: "Sistema suporta 2700 req/s com p99 de 58ms"
Realidade: com 100 req/s reais em open-loop, o p99 seria muito maior
           porque as 2% de slow requests (500ms) criam fila
-->
```

### ✅ Plano de teste correto (k6 open-loop)

```javascript
// k6-open-loop.js — Constant Arrival Rate (CORRETO)
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend, Counter } from 'k6/metrics';

const latencyTrend = new Trend('custom_latency_ms', true);
const slowRequests = new Counter('slow_requests');

export const options = {
    scenarios: {
        // Fase 1: warm-up JIT (não medir)
        warmup: {
            executor: 'constant-arrival-rate',
            rate: 20,          // 20 req/s durante warm-up
            timeUnit: '1s',
            duration: '2m',    // 2 minutos de warm-up
            preAllocatedVUs: 50,
            maxVUs: 100,
            tags: { phase: 'warmup' },
        },
        // Fase 2: load test real
        load: {
            executor: 'constant-arrival-rate',
            rate: 100,         // 100 req/s — open-loop!
            timeUnit: '1s',
            duration: '5m',
            startTime: '2m',   // começa após warm-up
            preAllocatedVUs: 200,  // Little's Law: 100 × 0.5s = 50, com margem
            maxVUs: 500,           // headroom para slow requests
            tags: { phase: 'load' },
        },
        // Fase 3: stress test
        stress: {
            executor: 'ramping-arrival-rate',
            startRate: 100,
            timeUnit: '1s',
            stages: [
                { duration: '2m', target: 200 },  // ramp para 200 req/s
                { duration: '2m', target: 300 },  // ramp para 300 req/s
                { duration: '1m', target: 100 },  // recovery
            ],
            startTime: '7m',
            preAllocatedVUs: 500,
            maxVUs: 1000,
            tags: { phase: 'stress' },
        },
    },

    // Thresholds — falham o teste se violados
    thresholds: {
        'http_req_duration{phase:load}': [
            'p(50)<100',    // p50 < 100ms na fase de load
            'p(99)<500',    // p99 < 500ms na fase de load
        ],
        'http_req_failed{phase:load}': ['rate<0.01'],  // <1% errors
    },
};

export default function () {
    const startMs = Date.now();

    const res = http.post(
        'http://localhost:8080/api/orders',
        JSON.stringify({ productId: 42, quantity: 1 }),
        { headers: { 'Content-Type': 'application/json' } }
    );

    const durationMs = Date.now() - startMs;
    latencyTrend.add(durationMs);

    if (durationMs > 200) slowRequests.add(1);

    check(res, {
        'status 201': (r) => r.status === 201,
        'has orderId': (r) => JSON.parse(r.body).orderId !== undefined,
        'latency < 500ms': (r) => r.timings.duration < 500,
    });
}
```

```bash
# Executar e salvar resultados:
k6 run --out json=results.json k6-open-loop.js

# Analisar histograma completo (requer k6 com output HDR):
k6 run --out influxdb=http://localhost:8086/k6 k6-open-loop.js
```

### Análise comparativa

| Métrica | Closed-loop (JMeter) | Open-loop (k6) | Realidade esperada |
|---------|---------------------|----------------|-------------------|
| Throughput efetivo | ~2.700 req/s | 100 req/s exatos | 100 req/s |
| p50 | ~35ms | ~35ms | ~35ms |
| p99 | ~58ms (**ENGANOSO**) | ~520ms (**REAL**) | ~500–600ms |
| max | ~612ms | ~1.200ms | ~800–1.500ms |
| Taxa de erro | 0% (server não sobrecarregou) | ~1.8% | Depende do SLO |
| Conclusão | "Sistema aguenta 2700 req/s" | "Sistema FALHA no SLO de 500ms com 100 req/s" | Sistema precisa de otimização |

O resultado correto (open-loop) revela que o p99 de ~520ms **falha no SLO de 500ms** mesmo a apenas 100 req/s — porque as 2% de slow requests de 500ms criam fila quando chegam em burst. O teste incorreto jamais detectaria isso.

---

## 8. Casos Reais

### Caso 1: O incidente do Black Friday previsto — mas ignorado

**Problema:** Serviço de e-commerce falhou no Black Friday com p99 de 15 segundos. 400K usuários impactados.

**Sintomas antes do incidente:**
- QA reportou load test "aprovado" com JMeter 500 VUs — p99 = 180ms, zero erros
- Engenharia de infra projetou 500 req/s de pico com base nos testes
- Alertas de produção configurados para p99 > 1000ms (threshold muito alto)

**Diagnóstico pós-incidente:**
```bash
# Replayando o teste com open-loop (Gatling) após o incidente:
constantUsersPerSec(500).during(5.minutes)

# Resultado:
# p50:  180ms
# p99:  12.400ms  ← colapso total
# p99.9: timeout (30s)
# Error rate: 23%  ← DB connection pool esgotado

# Análise:
# - 500 req/s reais formavam fila (servidor processava ~200 req/s)
# - Fila no connection pool do HikariCP (maximumPoolSize=10)
# - Cada request esperava conexão + processamento
# - Timeout de 30s atingido por ~23% dos requests
```

**Root cause:** HikariCP com `maximumPoolSize=10`. Com 500 req/s e latência de DB de 50ms:
Conexões necessárias = 500 × 0.050 = 25 conexões. Pool tinha apenas 10. 15 conexões de déficit → fila crescia ~15 req/s → em 60 segundos: 900 requests esperando → timeout.

**Solução:**
- `maximumPoolSize` aumentado de 10 para 30
- Pool corretamente dimensionado com Little's Law antes de qualquer deploy
- Testes migrados para Gatling open-loop
- Threshold de alerta reduzido para p99 > 300ms

**Impacto:** Re-teste com Gatling + pool ajustado: p99 = 210ms a 500 req/s. Próximo Black Friday: zero incidentes.

---

### Caso 2: Memory leak detectado em soak test — 3 horas antes do deploy

**Problema:** Novo feature de personalização de recomendações deveria ir para produção. Soak test de 4 horas foi incluído no processo de CI por política nova.

**Sintomas durante o soak test:**
- Hora 0–1: p99 = 85ms, heap usage = 1.2GB — estável
- Hora 1–2: p99 = 88ms, heap usage = 2.1GB — crescendo
- Hora 2–3: p99 = 140ms, heap usage = 3.4GB — GC aumentando
- Hora 3–3.5: p99 = 800ms, heap usage = 3.9GB — GC thrashing
- Hora 3.5: OOM — JVM crashed

**Diagnóstico:**
```bash
# JFR capturou heap allocation por tipo:
jfr summary loadtest.jfr | grep "HeapSummary"
# Heap cresceu de 1.2GB para 3.9GB em 3.5 horas

# Analisar objetos no heap:
jcmd <pid> VM.native_memory summary
# Mostrou: 1.2M instâncias de RecommendationCache.Entry

# Código problemático encontrado:
static Map<String, List<Product>> recommendationCache = new HashMap<>();
// Cache sem limite, sem TTL, nunca evictado
// Cada usuário único adicionava uma entrada
// Com 100 req/s × 3600s = 360.000 entries/hora
```

**Root cause:** Cache estático (`static HashMap`) sem tamanho máximo nem TTL. Cada request com userId único criava uma entrada permanente. Em 3.5 horas com 100 req/s e userIds únicos (UUID v4 gerado no load test): 1.26M entradas, cada uma com List<Product> de ~3KB = **3.78GB de heap**.

**Solução:**
```java
// Antes (sem limite):
static Map<String, List<Product>> cache = new HashMap<>();

// Depois (Caffeine com limite e TTL):
static Cache<String, List<Product>> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterAccess(10, TimeUnit.MINUTES)
    .build();
```

**Impacto:** Soak test após fix: heap estabilizou em 1.4GB após 1 hora e manteve-se estável por 4 horas. Feature deployada com confiança.

---

## 9. Anti-patterns

### Anti-pattern 1: Closed-loop sem compensação

```
RUIM: JMeter Thread Group padrão para qualquer teste que pretende
      medir performance de sistema real

Por quê é ruim:
  - Quando servidor fica lento, VUs ficam ocupados esperando
  - Taxa real de requests diminui automaticamente
  - Servidor nunca fica sobrecarregado durante o teste
  - Resultado: falsa confiança no sistema

COMO DETECTAR no resultado:
  - p50 × 1000ms ≈ req/s × VUs (se coincide exatamente: closed-loop)
  - Distribuição de latência muito estreita (p99/p50 < 3)
  - Throughput não cai durante períodos de latência alta

CORRETO: usar Gatling, k6 com constant-arrival-rate, ou wrk2
```

### Anti-pattern 2: Não fazer warm-up JIT antes de medir

```java
// RUIM: medir latência desde o primeiro request
k6 run --vus 100 --duration 5m script.js
// Primeiros 2-3 minutos incluem interpretação + JIT compilation
// Latência artificialmente alta no início → média global inflada

// CORRETO: warm-up explícito antes de medir
// k6: stages com warm-up não incluído nos thresholds
// Gatling: rampUsersPerSec(...).to(target).during(2.minutes)
//          antes de constantUsersPerSec(target).during(medir)
```

### Anti-pattern 3: Load generator no mesmo host que a aplicação

```
RUIM: java -jar app.jar &  →  k6 run test.js  (mesma máquina)

Problemas:
  - Load generator compete com a aplicação por CPU
  - Latência medida inclui overhead do gerador
  - Memória disponível para a aplicação reduzida
  - Rede é loopback (0.1ms) vs. rede real (1-5ms) — latência artificialmente baixa
  - Não representa a topologia de produção

CORRETO: load generator em máquina separada, preferencialmente na mesma região
         que os clientes reais; usar rede real entre gerador e aplicação
```

### Anti-pattern 4: Medir média em vez de percentis

```java
// RUIM: reportar latência média
long totalTime = 0;
for (long t : responseTimes) totalTime += t;
double avg = totalTime / responseTimes.size();
System.out.println("Latência média: " + avg + "ms");

// Por quê é ruim:
// 9.999 requests de 10ms + 1 request de 10.000ms
// Média = (9999×10 + 10000) / 10000 = 11ms
// "Latência média de 11ms" — parece ótimo
// Mas 0.01% dos usuários esperaram 10 segundos

// CORRETO: reportar sempre p50, p90, p99, p99.9, max
// Cada percentil representa uma fração real de usuários
// 1% com p99 ruim = 1 em cada 100 requests = 1.000 usuários/hora se 100K req/h
```

### Anti-pattern 5: Dataset não representativo

```
RUIM: testar com 100 IDs de produto fixos contra banco com 10M de produtos

Problemas:
  - 100 produtos ficam em cache de BD depois de poucos requests
  - Índice para esses 100 IDs sempre aquecido no buffer pool
  - Latência medida não reflete a latência real com produto aleatório

CORRETO: usar dataset que simula a distribuição real de produção
  - Dados com a mesma cardinalidade que produção
  - IDs gerados aleatoriamente ou retirados de sample de produção
  - Considerar hot vs. cold data (pareto: 20% dos produtos = 80% dos acessos)
```

---

## 10. Checklist Operacional

**Antes do load test:**
- [ ] Load generator em máquina separada da aplicação
- [ ] Dataset de teste com tamanho e distribuição representativos de produção
- [ ] SLOs documentados: p99 < X ms, error rate < Y%
- [ ] JVM flags de load test configuradas (`-XX:+AlwaysPreTouch`, heap fixo, GC logs, JFR)
- [ ] Ferramentas de monitoramento ativas: Prometheus + Grafana ou equivalente
- [ ] Usar open-loop: Gatling `constantUsersPerSec`, k6 `constant-arrival-rate`, wrk2
- [ ] Plano com fases: smoke → warm-up → load → stress → soak

**Durante o load test:**
- [ ] Não coletar métricas durante warm-up JIT (primeiros 2–3 min)
- [ ] Monitorar heap usage — crescimento constante = memory leak
- [ ] Monitorar thread pool e connection pool utilization
- [ ] Correlacionar picos de latência com GC log timestamps
- [ ] Registrar a carga exata quando p99 excede o SLO

**Após o load test:**
- [ ] Verificar distribuição de latência: p99/p50 > 3× (se não, suspeitar de CO)
- [ ] Verificar se max é > 10× o p99 (presença de outliers — normal em open-loop)
- [ ] Documentar: throughput máximo sustentável, recurso limitante, percentis em cada fase
- [ ] Comparar GC pause frequency com latência p99 — são correlacionados?
- [ ] Se soak test: checar heap usage em t=1h vs. t=4h — crescimento contínuo = leak
- [ ] Arquivar JFR e resultados para comparação histórica (baseline)

---

## 11. Deep Dive (Nível Expert)

### 11.1 Coordinated Omission Correction — algoritmo do wrk2

Gil Tene implementou em wrk2 uma técnica de correção de CO que funciona retroativamente:

```
Algoritmo de CO correction:

Para cada request enviado em t_esperado mas cujo envio real aconteceu em t_real:
  t_atraso = t_real - t_esperado  ← o servidor estava atrasando o VU anterior

Para cada t no range [t_esperado, t_real] com step = 1/taxa:
  recorder.recordValueWithExpectedInterval(latência, intervalo_esperado)

O HdrHistogram preenche o histograma com amostras fantasmas:
  Se um request demorou 1000ms quando deveria demorar 10ms,
  o histograma recebe 100 samples de 1000ms (uma por intervalo esperado que passou)

Resultado: o histograma reflete a latência que um observador externo experimentaria,
           não a latência condicional "dado que o servidor estava livre para responder"
```

### 11.2 Universal Scalability Law para capacity planning

A USL modela throughput em função de concorrência, capturando dois efeitos negativos:

```
C(N) = N / (1 + α(N-1) + βN(N-1))

N = número de threads/usuários/workers
α = contention penalty (serialização, locks)
β = coherency penalty (cache invalidation, broadcast)

Para load testing: C(N) é o throughput em N VUs como fração do throughput em 1 VU

Implicações:
  Se α > 0 e β = 0: throughput cresce mas desacelera (Amdahl's Law)
  Se β > 0: throughput pode decrescer após pico — máximo em N* = sqrt(1/β) workers

Fitting USL aos seus dados:
  Medir throughput para N = 1, 2, 4, 8, 16, 32 threads
  Fit α e β via least squares
  Prever: qual o throughput máximo? Em quantos workers?
  Identificar: α alto = contention (locks, DB); β alto = coherency (caches, broadcast)
```

### 11.3 Percentile hell — quando p99 não é suficiente

```
Para SLOs baseados em p99:
  1% dos requests > SLO threshold

Com 1M req/h:
  1% = 10.000 requests/hora com latência acima do SLO
  = 166 requests/minuto impactados
  = para usuários individuais: 1 de cada 100 pageviews tem timeout

Para usuários que fazem 10 requests por sessão:
  P(pelo menos 1 request lento) = 1 - (0.99)^10 ≈ 9.6%
  10% dos usuários têm pelo menos 1 request lento por sessão

Para SLO real de "sessão saudável":
  Precisaria de p99.9 ou p99.99, não apenas p99
  
Frameworks como SRE da Google usam "error budget":
  99.9% de uptime = 8.7 horas de downtime por ano
  Mas downtime "conta" por impacto percebido, não apenas erro técnico
```

### 11.4 Load test em produção — técnicas de shadow testing

```bash
# Técnica 1: Traffic shadowing com NGINX
# Duplicar tráfego real para ambiente de staging:
location / {
    proxy_pass http://production;
    mirror /mirror;
    mirror_request_body on;
}
location /mirror {
    internal;
    proxy_pass http://staging;  # staging recebe cópia do tráfego real
}

# Técnica 2: Canary load test
# Enviar % crescente de tráfego real para nova versão:
# 1% → 5% → 10% → 25% → 50% → 100%
# Monitorar p99 e error rate em cada estágio

# Técnica 3: Divert test (GoReplay)
gor --input-raw :8080 --output-http "http://staging:8080|50%"
# Captura e reenvia 50% do tráfego real para staging
```

### 11.5 Little's Law como ferramenta de diagnóstico em runtime

```java
// Calcular se Little's Law está "equilibrada" (sistema saudável) ou não:
long activeRequests = threadPool.getActiveCount();  // L
double requestRate = metrics.getRequestRate();       // λ (req/s)
double avgLatency = metrics.getAvgLatency();         // W (segundos)

double expectedActive = requestRate * avgLatency;   // L = λ × W

if (activeRequests > expectedActive * 1.5) {
    // Sistema está acumulando mais requests do que o esperado
    // Possíveis causas: pool saturado, GC pausing, bloqueio
    log.warn("Little's Law violation: active={}, expected={}", 
             activeRequests, expectedActive);
}

// Exemplo:
// 100 req/s, latência média = 50ms → expected active = 5
// Se activeRequests = 50 → 10× mais do que esperado
// → requests estão esperando em fila (pool, DB, lock)
```

---

## 12. Exercícios

### Básico

**1.** Uma aplicação tem throughput médio de 50 req/s e latência média de 200ms. Usando Little's Law, calcule quantos virtual users são necessários em open-loop para representar corretamente esta carga. Se você usasse closed-loop com apenas 5 VUs, que carga real de req/s geraria?

**2.** Explique a diferença entre SLI, SLO e SLA. Dê um exemplo concreto de cada um para um serviço de API REST de e-commerce.

**3.** Você recebe os seguintes resultados de um load test: p50=45ms, p75=48ms, p99=51ms, max=300ms. O que esses números indicam sobre a qualidade do teste? O resultado é confiável?

**4.** Liste 3 tipos de bugs que um soak test de 8 horas detecta que um load test de 30 minutos não detecta.

---

### Intermediário

**5.** Configure um plano de teste k6 completo com 4 fases (smoke, warm-up, load, stress) para um serviço REST com SLO: p99 < 300ms a 200 req/s. Inclua thresholds que falham o teste automaticamente no CI quando os SLOs são violados.

**6.** Um servidor tem throughput máximo de 1000 req/s. Usando o modelo M/M/1, calcule a latência de fila esperada para cargas de 500, 700, 900 e 950 req/s. Quando a latência de fila excede 10ms? Qual é a utilização nesse ponto?

**7.** Escreva um script bash que: (a) inicia uma aplicação Spring Boot com flags de JFR e GC logging, (b) executa um soak test de 30 minutos com k6, (c) ao final, analisa o GC log e reporta o número total de GC pauses e o tempo total de STW.

**8.** Uma aplicação tem `spring.datasource.hikari.maximum-pool-size=5`. Você planeja um load test a 100 req/s. A latência média do banco é 30ms. O pool é um gargalo? Prove matematicamente com Little's Law.

---

### Avançado

**9.** Implemente uma versão simplificada de coordinated omission correction em Java usando HdrHistogram. O método `recordWithExpectedInterval(long valueNs, long expectedIntervalNs)` já existe na API — escreva um wrapper que automaticamente detecta atrasos entre requests planejados e reais, e usa este método para preencher o histograma corretamente.

**10.** Aplique a Universal Scalability Law ao seguinte conjunto de dados de throughput medido:

| Threads | Throughput (req/s) |
|---------|-------------------|
| 1 | 100 |
| 2 | 190 |
| 4 | 340 |
| 8 | 520 |
| 16 | 600 |
| 32 | 550 |

Estime os parâmetros α e β. O sistema está limitado por contention ou coherency? Qual o throughput máximo teórico e em quantos threads ele ocorre?

**11.** Projete um sistema de progressive delivery para uma nova versão de microserviço usando os conceitos de load testing. Defina: (a) as fases de canary (1%, 5%, 25%, 100%), (b) os SLIs medidos em cada fase, (c) os critérios automáticos de rollback, (d) o tempo mínimo em cada fase (usando o modelo M/M/1 para justificar o tempo necessário para estabilizar).

---

## 13. Resumo Executivo

- **Coordinated omission** é o erro mais comum em load testing: closed-loop (JMeter padrão, VUs esperando resposta) mede latência quando o servidor não está sobrecarregado, não latência sob carga real. Sempre usar **open-loop** (Gatling `constantUsersPerSec`, k6 `constant-arrival-rate`, wrk2).
- **Little's Law (L = λ × W)** é a ferramenta fundamental: define quantos VUs são necessários para uma dada taxa e latência, e explica por que a fila cresce exponencialmente perto da capacidade máxima (M/M/1: utilização > 90% → latência explode).
- **HdrHistogram** é o padrão correto para medir latência: buckets log-linear com 3 dígitos significativos, thread-safe, captura toda a distribuição sem perda de cauda. Nunca reportar apenas média — ela esconde outliers que afetam 1% dos usuários.
- **Warm-up JIT obrigatório:** os primeiros 2–3 minutos de um load test medem interpretação e compilação, não performance de steady state. Incluir fase de ramp-up não medida antes de coletar dados.
- **Soak test detecta o que load test não detecta:** memory leaks, resource leaks (FDs, conexões), degradação de índices, caches sem TTL crescendo indefinidamente. Mínimo 4 horas de soak para qualquer feature significativa.
- **Tipos de teste têm objetivos diferentes:** smoke (funciona?), load (atende SLO?), stress (ponto de ruptura?), soak (estável no tempo?), spike (recupera de pico?). Plano de teste completo inclui todas as fases.
- **Pool sizing via Little's Law:** conexões necessárias = req/s × latência_db. Pool subdimensionado é o primeiro gargalo em carga — detectável por bimodalidade no histograma (p50 baixo, p99 alto).
- **Load generator em máquina separada** é não-negociável: gerador no mesmo host compete por CPU/memória, usa loopback (sem latência real de rede), e invalida todo o resultado.
- **GC pauses são visíveis no load test:** picos de latência regulares (a cada 30–60s) correlacionam com Young GC; picos de 2–5s indicam Full GC — ambos devem ser correlacionados com GC logs e apontam para sizing de heap inadequado.
- **p99/p50 < 3× é sinal de alerta** de coordinated omission ou dataset não representativo. Distribuição real de latência tem cauda longa: p99 deve ser 3–10× o p50 em sistemas saudáveis sob carga real.

---

## 14. Próximo Módulo

**Módulo 1.8.2 — Connection Pools e Database Performance**

Load testing revela que o banco de dados é frequentemente o primeiro recurso a saturar. O próximo módulo mergulha nos internals de connection pools (HikariCP) e na interação JVM–banco de dados.

A progressão é direta:
- Load testing (1.8.1) **encontra** o gargalo: p99 alto com p50 baixo, pool utilization próxima de 100%
- Connection pools & DB (1.8.2) **resolve** o gargalo: sizing correto, prepared statements, query timeouts, circuit breakers

Você aprenderá:
- Little's Law aplicada ao dimensionamento preciso de connection pools
- HikariCP internals: ConcurrentBag, como conexões são emprestadas e devolvidas
- Como prepared statements afetam o plano de execução no banco
- Statement timeouts vs. transaction timeouts vs. socket timeouts — qual configura qual
- Circuit breaker pattern para evitar cascade failure quando o banco fica lento
- Como correlacionar slow queries (pg_stat_statements, MySQL slow query log) com latência de aplicação medida no load test
