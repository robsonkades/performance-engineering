# Módulo 2.8.1 — Load Testing Avançado

## 1. Motivação

Módulo 2.1.3 explicou coordinated omission (CO). Este módulo fecha o ciclo: como construir load tests que **não** sofrem de CO em ferramentas reais (k6, Gatling, wrk2), como modelar traffic realista com distribuições não-uniformes, e como extrair métricas que sejam honestamente comparáveis com SLOs de produção.

---

## 2. Modelo Mental

```
Closed-loop (com CO):
  Usuário 1: |---req---| |---req---|
  Usuário 2: |---req---|           |---req---|
  Usuário N: |---req---|                     |---req---|
  
  → Quando o servidor fica lento, os usuários ficam esperando
  → A taxa de requests cai automaticamente quando latência aumenta
  → Você mede "como o sistema responde quando não há carga real"

Open-loop (correto):
  Schedule: ─── ─── ─── ─── ─── ─── ─── ─── (taxa constante)
  
  → Requests chegam em taxa constante independente do servidor
  → Quando servidor fica lento, requests se acumulam (fila cresce)
  → Você mede "o que o usuário real experimenta" incluindo queuing delay
```

---

## 3. Mecânica Interna

### 3.1 k6: Open-loop com constant-arrival-rate

```javascript
// script.js — k6 com arrival rate (open-loop)
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    scenarios: {
        api_load: {
            executor: 'constant-arrival-rate',  // open-loop!
            rate: 1000,                         // 1000 requisições por segundo
            timeUnit: '1s',
            duration: '5m',
            preAllocatedVUs: 200,               // VUs pre-alocadas
            maxVUs: 2000,                       // VUs máximas (se necessário)
        },
    },
    thresholds: {
        http_req_duration: [
            'p(95)<200',   // P95 < 200ms
            'p(99)<500',   // P99 < 500ms
        ],
        http_req_failed: ['rate<0.01'],  // taxa de erro < 1%
    },
};

export default function() {
    const response = http.get('http://api.example.com/endpoint', {
        tags: { name: 'get-endpoint' },
    });
    
    check(response, {
        'status 200': (r) => r.status === 200,
        'duration < 100ms': (r) => r.timings.duration < 100,
    });
    // SEM sleep() — open-loop não adiciona sleep artificial
}
```

**Diferença chave:** `constant-arrival-rate` vs `constant-vus`. Com VUs constantes (closed-loop), quando o servidor fica lento, o VU fica esperando a resposta e não manda novos requests — a taxa cai. Com `constant-arrival-rate`, o k6 manda requests em taxa fixa independente da velocidade do servidor.

### 3.2 Gatling: open-loop com inject

```scala
// Gatling open-loop simulation
import io.gatling.core.Predef._
import io.gatling.http.Predef._

class OpenLoopSimulation extends Simulation {
    
    val httpProtocol = http
        .baseUrl("http://api.example.com")
        .acceptHeader("application/json")
    
    val scn = scenario("API Load Test")
        .exec(http("GET endpoint")
            .get("/endpoint")
            .check(status.is(200))
            .check(responseTimeInMillis.lt(500)))
    
    setUp(
        scn.inject(
            // Ramp up: 0 → 1000 req/s em 60 segundos
            rampUsersPerSec(0) to 1000 during (60 seconds),
            // Sustain: 1000 req/s por 5 minutos
            constantUsersPerSec(1000) during (5 minutes),
            // Ramp down
            rampUsersPerSec(1000) to 0 during (30 seconds)
        )
    ).protocols(httpProtocol)
    .assertions(
        global.responseTime.percentile3.lt(200),  // P95 < 200ms (Gatling default: percentile3=P95)
        global.responseTime.percentile4.lt(500),  // P99 < 500ms (Gatling default: percentile4=P99)
        global.failedRequests.percent.lt(1)         // < 1% erros
    )
}
```

### 3.3 wrk2: high-accuracy open-loop para latência

```bash
# wrk2 (fork do wrk com HdrHistogram) — projeta taxa constante de requests
# Download: github.com/giltene/wrk2

# Syntax: wrk2 -t<threads> -c<connections> -d<duration> -R<rate> <url>
wrk2 -t8 -c100 -d300s -R 10000 http://api.example.com/endpoint

# -R 10000 = 10.000 requests por segundo (open-loop rate)
# -c 100 = máx 100 conexões abertas simultâneas
# -t 8 = 8 threads de wrk

# Output (com HdrHistogram):
# Latency Distribution
#  50.000%    1.23ms
#  75.000%    2.45ms
#  90.000%    5.67ms
#  99.000%   45.23ms  ← P99
#  99.900%  234.10ms  ← P99.9
#  99.990%  890.50ms  ← P99.99 — crítico para SLO
```

**Por que wrk2 em vez de wrk:** wrk original tem coordinated omission (closed-loop). wrk2 usa HdrHistogram com `recordValueWithExpectedInterval` — reporta o que o usuário **deveria** ter experimentado, não apenas o que a connection TCP reportou.

### 3.4 Modelagem de traffic realista

```javascript
// k6: múltiplos scenarios com pesos (mix de endpoints)
export const options = {
    scenarios: {
        // 60% leitura
        reads: {
            executor: 'constant-arrival-rate',
            rate: 600,
            timeUnit: '1s',
            duration: '5m',
            preAllocatedVUs: 100,
            maxVUs: 500,
        },
        // 30% escrita
        writes: {
            executor: 'constant-arrival-rate',
            rate: 300,
            timeUnit: '1s',
            duration: '5m',
            preAllocatedVUs: 50,
            maxVUs: 200,
        },
        // 10% operações pesadas
        heavy: {
            executor: 'constant-arrival-rate',
            rate: 100,
            timeUnit: '1s',
            duration: '5m',
            preAllocatedVUs: 20,
            maxVUs: 100,
        },
    },
};
```

### 3.5 Soak Test vs Stress Test vs Spike Test

```
Tipo          Duração    Objetivo
──────────────────────────────────────────────────────
Baseline      5 min      Métricas de referência para comparação
Load          30-60 min  Validar comportamento na carga esperada
Soak          2-8 horas  Detectar leaks de memória, threads, connections
Stress        30 min     Encontrar capacity limit (aumentar até quebrar)
Spike         5 min      Comportamento em pico súbito (2× ou 10× da carga)
Breakpoint    até quebrar Maximum throughput antes de degradação
```

### 3.6 HdrHistogram para análise de latência

```python
#!/usr/bin/env python3
"""Análise de arquivo HdrHistogram gerado por wrk2 ou JMH SampleTime"""
import re
from pathlib import Path

def parse_hdr_histogram(file_path: str) -> dict[str, float]:
    """Lê arquivo de histograma HdrHistogram e extrai percentis"""
    percentiles = {}
    
    with open(file_path) as f:
        for line in f:
            # Formato: #[BaseUnit: 1/1000000.0 (microseconds)]
            # Value    Percentile    TotalCount  1/(1-Percentile)
            if line.startswith('#') or line.strip() == '':
                continue
            
            parts = line.split()
            if len(parts) >= 2:
                try:
                    value_ms = float(parts[0])
                    percentile = float(parts[1])
                    percentiles[percentile] = value_ms
                except ValueError:
                    continue
    
    return percentiles

def analyze_latency(hdr_file: str):
    data = parse_hdr_histogram(hdr_file)
    
    print(f"{'Percentil':<15} {'Latência (ms)':>15}")
    print("-" * 32)
    
    for pct in [0.5, 0.75, 0.9, 0.95, 0.99, 0.999, 0.9999, 1.0]:
        # Encontrar valor mais próximo do percentil pedido
        closest = min(data.keys(), key=lambda k: abs(k - pct))
        value = data[closest]
        print(f"P{pct*100:>6.2f}%          {value:>15.3f}")
    
    # Verificar SLOs
    p99 = data.get(0.99, 0)
    slo_p99 = 200.0  # 200 ms SLO
    print()
    print(f"SLO: P99 < {slo_p99}ms → {'PASSOU' if p99 < slo_p99 else 'FALHOU'} (P99 = {p99:.1f}ms)")

if __name__ == "__main__":
    import sys
    analyze_latency(sys.argv[1])
```

---

## 4. Observar

### Métricas durante load test

```bash
# JVM: GC activity durante load test
jcmd <pid> GC.heap_info
watch -n 1 'jcmd <pid> GC.heap_info'

# Thread count (crescimento anormal = thread leak)
watch -n 5 'jcmd <pid> Thread.count'

# GC log em tempo real (pré-filtrado):
tail -f /var/log/gc.log | grep -E "pause|Pause"

# Prometheus + Grafana: monitorar durante o teste
# Métricas chave:
# - jvm_gc_pause_seconds (P50, P99 por causa)
# - jvm_memory_used_bytes (heap, nonheap)
# - http_server_requests_seconds (P99 de latência de request)
# - jvm_threads_live_threads (crescimento = thread leak)
```

### Dashboard de load test

```
Métricas visíveis durante teste:
┌──────────────────┬──────────────────┬──────────────────┐
│ RPS atual        │ P99 latência     │ Error rate        │
│ target: 1000/s   │ SLO: < 200ms     │ target: < 0.1%   │
│ actual: 987/s    │ actual: 145ms    │ actual: 0.02%    │
├──────────────────┼──────────────────┼──────────────────┤
│ JVM Heap         │ GC Pauses        │ CPU Usage         │
│ 1.2 GB / 2 GB    │ G1 Young: 20ms   │ JVM: 45%         │
│ (60% usado)      │ G1 Full: 0       │ OS: 55%          │
└──────────────────┴──────────────────┴──────────────────┘
```

---

## 5. Medir

### Encontrar Maximum Throughput (breakpoint)

```python
#!/usr/bin/env python3
"""Script para breakpoint test: aumenta carga até degradação"""
import subprocess
import json
import time

def run_k6_test(rate: int, duration: str = "60s") -> dict:
    """Executa teste k6 com uma taxa específica e retorna métricas"""
    script = f"""
    import http from 'k6/http';
    export const options = {{
        scenarios: {{
            load: {{
                executor: 'constant-arrival-rate',
                rate: {rate},
                timeUnit: '1s',
                duration: '{duration}',
                preAllocatedVUs: {min(rate, 500)},
                maxVUs: {min(rate * 2, 2000)},
            }},
        }},
    }};
    export default function() {{
        http.get('http://localhost:8080/api/test');
    }}
    """
    
    with open('/tmp/breakpoint_test.js', 'w') as f:
        f.write(script)
    
    result = subprocess.run(
        ['k6', 'run', '--out', 'json=/tmp/results.json', '/tmp/breakpoint_test.js'],
        capture_output=True, text=True
    )
    
    # Parse results
    metrics = {}
    with open('/tmp/results.json') as f:
        for line in f:
            data = json.loads(line)
            if data.get('metric') == 'http_req_duration':
                if data.get('type') == 'Point':
                    metrics['p99'] = data.get('data', {}).get('tags', {}).get('percentile_99', 0)
    
    return metrics

def find_breakpoint(start_rate: int = 100, max_rate: int = 10000, 
                    p99_threshold: float = 500.0):
    """Encontra taxa máxima antes do P99 exceder o threshold"""
    print(f"Breakpoint test: buscando máximo com P99 < {p99_threshold}ms")
    print()
    
    rate = start_rate
    last_good_rate = 0
    
    while rate <= max_rate:
        print(f"Testando {rate} req/s...", end=' ', flush=True)
        metrics = run_k6_test(rate, "30s")
        p99 = metrics.get('p99', 999)
        
        print(f"P99 = {p99:.1f}ms", end=' ')
        
        if p99 < p99_threshold:
            print("✓ OK")
            last_good_rate = rate
            rate = int(rate * 1.5)  # aumentar 50%
        else:
            print(f"✗ FALHOU (P99 > {p99_threshold}ms)")
            print(f"\nBreakpoint: {last_good_rate} req/s")
            break
    
    return last_good_rate

if __name__ == "__main__":
    find_breakpoint()
```

---

## 6. Tuning do Load Test

### Aquecimento antes de medir

```javascript
// k6: estágios de warmup antes de load test principal
export const options = {
    stages: [
        { duration: '2m', target: 100 },   // ramp up
        { duration: '2m', target: 500 },   // ramp up
        { duration: '1m', target: 1000 },  // ramp up
        { duration: '5m', target: 1000 },  // ← sustain: métricas aqui
        { duration: '30s', target: 0 },    // ramp down
    ],
};

// Importante: aguardar warmup do JIT antes de medir!
// JVM precisa de 1-5 minutos para JIT compilar os hot paths
// Métricas durante ramp-up não representam steady-state
```

### Configuração de conexão para reduzir noise

```javascript
// Evitar connection establishment overhead distorcendo latência:
export const options = {
    // Reutilizar conexões HTTP:
    httpDebug: false,
    // Certificados:
    insecureSkipTLSVerify: true,  // se usando TLS em teste interno
};

// Para testes de latência precisos: usar keepalive e pool de conexões
// 1 nova conexão por request = overhead de TCP+TLS na latência!
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Closed-loop como substituto para open-loop

```javascript
// ERRADO: simula usuários (closed-loop) quando precisa de taxa fixa
export const options = {
    vus: 100,          // 100 usuários simultâneos
    duration: '5m',
};
// Quando servidor fica lento: os 100 VUs ficam esperando
// → taxa de requests cai automaticamente → CO!

// CORRETO: usar constant-arrival-rate para simular carga real
```

### Anti-pattern 2: Duração insuficiente para detectar leaks

```bash
# ERRADO: teste de 5 minutos não detecta memory leaks que aparecem em 1 hora
# CORRETO: soak test de 2-8 horas para detectar:
# - memory leaks graduais
# - thread leaks
# - connection pool starvation
# - ClassLoader leaks após deploys
```

### Anti-pattern 3: Não monitorar GC durante load test

```bash
# Load test sem GC monitoring = cego para o que mais afeta latência em Java
# SEMPRE monitorar durante load test:
# 1. GC logs com -Xlog:gc*:file=/tmp/gc.log:time:filecount=3,filesize=100m
# 2. Prometheus/Grafana com métricas JVM
# 3. Alert se GC pause > 100ms durante o teste
```

### Anti-pattern 4: Traffic único vs traffic misto

```bash
# ERRADO: só testar o endpoint mais simples
# CORRETO: mix proporcional à produção (ler logs de access para estimar %)
# Um endpoint pesado "escondido" pode degradar todos os outros
# via shared resources (conexões DB, caches, CPU)
```

### Anti-pattern 5: Ignorar coordinated omission nos resultados

```bash
# wrk (original) reporta P99 favorável porque CO suprime requests lentos
# wrk2 reporta P99 "pior" porque inclui queuing delay

# Ao comparar: sempre use a mesma ferramenta
# Ao reportar SLOs: usar ferramenta open-loop (wrk2, k6 com arrival-rate)
```

---

## 8. War Stories

### "SLA de 200ms P99 passou em staging, falhou em produção"

Staging rodava wrk com closed-loop (vus=100). P99 = 150ms. Produção com tráfego real: P99 = 800ms durante pico.

Diagnóstico: staging simulou 100 usuários que esperavam resposta antes de enviar próxima request. Em produção, 500 usuários reais chegavam em taxa constante — quando o servidor ficava lento por GC pause (200ms), os requests se acumulavam na fila, e os próximos 50 requests aguardavam 200ms + tempo de processamento.

Re-execução do staging com `constant-arrival-rate: 500 req/s`: P99 = 750ms. Resultado honesto que corresponde à produção.

### "Soak test revelou thread leak que 6 meses de produção não revelou"

Sistema parecia estável em testes de 1 hora. Soak test de 8 horas: thread count cresceu de 200 para 4000. Análise com jstack revelou threads em "WAITING at ScheduledThreadPoolExecutor.take" — um scheduler interno criava novas threads a cada execução mas não fazia cleanup de threads completadas.

O leak era lento (50 threads/hora) — imperceptível em produção por semanas, mas levaria a OOM em poucos dias de tráfego alto.

---

## 9. Lab Prático

```javascript
// lab-load-test.js — k6 com open-loop e análise de coordinated omission

import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend, Rate, Counter } from 'k6/metrics';

// Métricas customizadas
const slowRequests = new Counter('slow_requests');
const p99Trend = new Trend('p99_candidate');

export const options = {
    scenarios: {
        // Cenário 1: closed-loop (demonstra CO)
        closed_loop: {
            executor: 'constant-vus',
            vus: 50,
            duration: '2m',
            tags: { scenario: 'closed-loop' },
        },
        // Cenário 2: open-loop (correto)
        open_loop: {
            executor: 'constant-arrival-rate',
            rate: 100,
            timeUnit: '1s',
            duration: '2m',
            preAllocatedVUs: 50,
            maxVUs: 200,
            startTime: '2m',  // após closed-loop
            tags: { scenario: 'open-loop' },
        },
    },
    thresholds: {
        'http_req_duration{scenario:open-loop}': ['p(99)<500'],
        'http_req_failed{scenario:open-loop}': ['rate<0.01'],
    },
};

export default function() {
    const url = 'http://localhost:8080/api/variable-latency';
    
    const start = Date.now();
    const response = http.get(url, {
        timeout: '5s',
    });
    const duration = Date.now() - start;
    
    check(response, {
        'status 200': (r) => r.status === 200,
    });
    
    if (duration > 200) {
        slowRequests.add(1);
    }
    
    p99Trend.add(duration);
    
    // Para closed-loop: simula "think time" do usuário
    // Para open-loop: NÃO adicionar sleep — a taxa é controlada pelo executor
    if (__ENV.SCENARIO === 'closed') {
        sleep(0.1);  // 100ms think time
    }
}
```

```java
// Servidor de teste com latência variável (para demonstrar CO):
import com.sun.net.httpserver.*;
import java.net.*;
import java.util.concurrent.*;
import java.util.Random;

/**
 * Servidor com latência variável: P50=10ms, P95=100ms, P99=500ms
 * Demonstra como CO oculta tail latency no closed-loop
 */
public class VariableLatencyServer {
    
    static final Random RNG = new Random();
    
    static int simulateLatencyMs() {
        double r = RNG.nextDouble();
        if (r < 0.50) return 10;       // P50: 10ms
        if (r < 0.80) return 30;       // P50-P80: 30ms
        if (r < 0.95) return 100;      // P80-P95: 100ms
        if (r < 0.99) return 500;      // P95-P99: 500ms
        return 2000;                   // P99+: 2000ms (tail!)
    }
    
    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        
        ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
        
        server.createContext("/api/variable-latency", exchange -> {
            int delay = simulateLatencyMs();
            Thread.sleep(delay);
            
            byte[] body = ("OK:" + delay + "ms").getBytes();
            exchange.sendResponseHeaders(200, body.length);
            exchange.getResponseBody().write(body);
            exchange.getResponseBody().close();
        });
        
        server.setExecutor(executor);
        server.start();
        
        System.out.println("Servidor em http://localhost:8080");
        System.out.println("Latência: P50=10ms, P95=100ms, P99=500ms, P99.9=2000ms");
        System.out.println();
        System.out.println("Executar load test:");
        System.out.println("  k6 run lab-load-test.js");
        System.out.println("  wrk2 -t4 -c50 -d120s -R100 http://localhost:8080/api/variable-latency");
    }
}
```

---

## 10. Leitura Canônica

- **Gil Tene** — "How NOT to Measure Latency" — talk definitivo sobre CO (YouTube)
- **wrk2 GitHub** (github.com/giltene/wrk2) — implementação de referência de open-loop
- **k6 Docs** — "Executors" — detalhes de constant-arrival-rate vs constant-vus
- **Gatling Docs** — "Injection Profile" — DSL de injeção de carga
- **HdrHistogram** — "A better histogram" (hdrhistogram.org) — teoria e implementação

---

## 11. Auto-Avaliação

1. Explique coordinated omission em uma frase. Como `constant-arrival-rate` do k6 evita o problema?
2. Qual é a diferença entre soak test e stress test?
3. Por que você deve aguardar o JIT warmup antes de coletar métricas de latência?
4. O que o `-R` flag no wrk2 controla e por que ele é diferente do wrk original?
5. Como detectar um thread leak durante um load test sem usar profiler?

<details>
<summary>Gabarito</summary>

1. CO: um teste de carga reduz automaticamente a taxa de requests quando o servidor fica lento (os usuários virtuais esperam pela resposta), escondendo queuing delay e sub-reportando latência. `constant-arrival-rate` dispara requests em taxa fixa independente de respostas anteriores — mesmo que o servidor esteja lento, novos requests chegam conforme agendado, acumulando na fila e revelando a latência real incluindo espera em fila.

2. Soak test: carga sustentada por horas (2-8h) em nível de produção para detectar degradação gradual (memory leaks, thread leaks, connection pool exhaustion). Stress test: aumenta carga além da capacidade esperada para encontrar o ponto de falha e comportamento sob overload. Soak = resistência a longo prazo; Stress = limite máximo de capacidade.

3. JIT leva 1-5 minutos para identificar métodos quentes e compilá-los para código nativo otimizado. Durante o warmup, o código roda em modo interpretado (10-100× mais lento) ou com compilação básica C1. Métricas coletadas durante esse período mostram latência artificialmente alta que não representa o steady-state de produção.

4. `-R` em wrk2 define a taxa alvo de requests por segundo (open-loop). wrk2 usa um timer de alta precisão (HdrHistogram) para disparar requests no horário agendado, independente de respostas. wrk original usa um loop fechado onde cada conexão espera a resposta antes de enviar o próximo request — o que causa coordinated omission.

5. Monitorar thread count ao longo do tempo via `jcmd <pid> Thread.count` ou Prometheus `jvm_threads_live_threads`. Se o número cresce consistentemente durante o teste (ex: +10 threads por minuto) sem estabilizar, é um thread leak. Também: `jcmd <pid> VM.native_memory summary` mostrará Thread memory crescendo. Um thread dump (`jcmd <pid> Thread.dump_to_file`) revelar muitas threads em WAITING em algum pool específico.

</details>
