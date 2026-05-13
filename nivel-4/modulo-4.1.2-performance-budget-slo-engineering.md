# Módulo 4.1.2 — Performance Budget e SLO Engineering

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Definir SLIs, SLOs e SLAs com precisão técnica e alinhamento de negócio
- Construir um sistema de error budget com queima e alertas automáticos
- Projetar SLOs compostos para sistemas distribuídos com múltiplas dependências
- Implementar dashboards de burn rate compatíveis com a abordagem do Google SRE
- Conduzir revisões de SLO baseadas em dados e ajustar targets com evidências estatísticas

**Pré-requisitos:** Módulos 1.1.1 (metodologia), 1.1.3 (latência/throughput), 4.1.1 (arquitetura para performance)

---

## 2. Fundamentos: SLI, SLO, SLA

### A hierarquia dos indicadores de nível de serviço

```
SLA (Service Level Agreement)
  └── contrato legal/comercial com consequências (multas, créditos)
  
  SLO (Service Level Objective)
    └── target interno, mais restrito que o SLA (safety margin)
    
    SLI (Service Level Indicator)
      └── métrica real medida continuamente
```

**Regra de ouro:** SLO deve ser mais restrito que o SLA em pelo menos 10–20%. Se o SLO for 99,9%, o SLA deve ser 99,5% no máximo. Isso cria um buffer que absorve flutuações antes de violar compromissos contratuais.

### Definição formal de SLI

Um SLI bem definido tem a forma:

```
SLI = (eventos bons) / (eventos totais)
```

Exemplos corretos:
- **Disponibilidade:** requisições com status < 500 / total de requisições
- **Latência:** requisições respondidas em < 200ms / total de requisições  
- **Freshness:** leituras de dados com idade < 30s / total de leituras
- **Durabilidade:** objetos armazenados recuperáveis após 1 ano / total armazenado

Exemplos incorretos (anti-patterns):
- "Uptime do servidor" → métrica de infraestrutura, não de serviço percebido pelo usuário
- "Erro rate < 1%" → framing invertido, não é SLI (seria 1 - SLI)
- "CPU < 80%" → causa, não sintoma

### A armadilha do percentil errado

Para SLIs de latência, a escolha do percentil importa:

| Percentil | Cobre | Boa para |
|-----------|-------|----------|
| P50 | 50% dos usuários | contexto interno, jamais SLO |
| P95 | 95% dos usuários | batch, sistemas internos |
| P99 | 99% dos usuários | APIs de produção |
| P99.9 | 99.9% dos usuários | pagamentos, autenticação |
| P99.99 | 99.99% dos usuários | trading, sistemas críticos |

**Armadilha:** `AVG(latency)` é inútil como SLI. Uma distribuição bimodal (99% das requisições em 50ms, 1% em 5000ms) tem average de ~100ms — número que não revela nenhum problema.

---

## 3. Error Budget: a moeda do SRE

### Cálculo básico

```
Error Budget = 1 - SLO

Para SLO = 99,9%:
  Error Budget = 0,1% de requisições permitidas falhar
  
  Em 30 dias com 1.000 req/s:
  Total de requisições = 1.000 × 86.400 × 30 = 2.592.000.000
  Requisições permitidas falhar = 2.592.000.000 × 0,001 = 2.592.000
```

### Tipos de error budget

```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from enum import Enum

class SLIType(Enum):
    AVAILABILITY = "availability"
    LATENCY = "latency"
    THROUGHPUT = "throughput"
    FRESHNESS = "freshness"

@dataclass
class SLO:
    name: str
    sli_type: SLIType
    target: float          # ex: 0.999 para 99,9%
    window_days: int       # janela de medição
    latency_threshold_ms: float = None  # apenas para SLIs de latência

    @property
    def error_budget_ratio(self) -> float:
        return 1.0 - self.target

    def error_budget_minutes(self) -> float:
        return self.error_budget_ratio * self.window_days * 24 * 60

    def error_budget_requests(self, requests_per_second: float) -> float:
        total = requests_per_second * self.window_days * 86400
        return total * self.error_budget_ratio


@dataclass  
class ErrorBudgetStatus:
    slo: SLO
    window_start: datetime
    window_end: datetime
    total_requests: int
    bad_requests: int
    
    @property
    def current_sli(self) -> float:
        if self.total_requests == 0:
            return 1.0
        return 1.0 - (self.bad_requests / self.total_requests)
    
    @property
    def budget_consumed_ratio(self) -> float:
        """Quanto do error budget foi consumido (0.0 a 1.0+)."""
        if self.slo.error_budget_ratio == 0:
            return float('inf') if self.bad_requests > 0 else 0.0
        actual_error_ratio = self.bad_requests / self.total_requests if self.total_requests > 0 else 0
        return actual_error_ratio / self.slo.error_budget_ratio
    
    @property
    def budget_remaining_ratio(self) -> float:
        return max(0.0, 1.0 - self.budget_consumed_ratio)
    
    @property
    def is_in_violation(self) -> bool:
        return self.current_sli < self.slo.target
    
    def burn_rate(self) -> float:
        """Taxa de queima: 1.0 = consumindo exatamente o budget no prazo."""
        elapsed_fraction = (datetime.now() - self.window_start) / (self.window_end - self.window_start)
        if elapsed_fraction == 0:
            return 0.0
        return self.budget_consumed_ratio / elapsed_fraction
    
    def time_to_exhaustion_hours(self) -> float:
        """Horas até o budget ser esgotado no burn rate atual."""
        br = self.burn_rate()
        if br <= 1.0:
            return float('inf')  # não vai esgotar nessa janela
        remaining_budget = self.budget_remaining_ratio
        remaining_window_hours = (self.window_end - datetime.now()).total_seconds() / 3600
        return remaining_budget * remaining_window_hours / (br - 1.0)
    
    def summary(self) -> str:
        br = self.burn_rate()
        tte = self.time_to_exhaustion_hours()
        status = "CRITICAL" if br > 14.4 else "WARNING" if br > 1.0 else "OK"
        lines = [
            f"=== Error Budget: {self.slo.name} ===",
            f"Status: {status}",
            f"SLI atual: {self.current_sli:.5f} (target: {self.slo.target:.5f})",
            f"Budget consumido: {self.budget_consumed_ratio:.1%}",
            f"Burn rate: {br:.2f}x",
        ]
        if tte < float('inf'):
            lines.append(f"Budget esgota em: {tte:.1f} horas")
        return "\n".join(lines)
```

### Burn rate: o conceito crítico

Burn rate mede a velocidade de consumo do error budget em relação à velocidade esperada:

- **Burn rate = 1,0:** Consumindo exatamente no ritmo previsto — vai acabar no fim da janela
- **Burn rate < 1,0:** Sobra budget — pode fazer deploys arriscados
- **Burn rate = 14,4:** Consome o budget de 30 dias em 2 dias (alertas críticos)

```
Burn rate = (taxa de erros atual) / (taxa de erros do SLO)

Exemplo:
  SLO = 99,9% → error budget rate = 0,1%
  Taxa de erros atual = 5%
  Burn rate = 5% / 0,1% = 50x
  
  Em quanto tempo esgota o budget?
  Budget de 30 dias / 50x = 0,6 dias = ~14,4 horas
```

---

## 4. Alertas por Burn Rate: o modelo do Google SRE Book

O modelo clássico de dois alertas complementares evita falsos positivos e falsos negativos:

```yaml
# prometheus-rules.yml

groups:
  - name: slo_burn_rate
    rules:
      # Alerta CRÍTICO: burn rate alto em janela curta
      # Detecta incidentes severos rapidamente
      - alert: SLOBurnRateCritical
        expr: |
          (
            job:sli_error_rate:ratio_rate1h{job="payment-service"} > (14.4 * 0.001)
          ) and (
            job:sli_error_rate:ratio_rate5m{job="payment-service"} > (14.4 * 0.001)
          )
        for: 2m
        labels:
          severity: critical
          page: "true"
        annotations:
          summary: "SLO burn rate CRÍTICO em {{ $labels.job }}"
          description: |
            Burn rate: {{ $value | humanizePercentage }} (threshold: 14.4x)
            Budget de 30 dias será esgotado em ~2 dias.
            Ação imediata requerida.

      # Alerta WARNING: burn rate moderado em janela longa
      # Detecta degradações graduais
      - alert: SLOBurnRateWarning
        expr: |
          (
            job:sli_error_rate:ratio_rate6h{job="payment-service"} > (6 * 0.001)
          ) and (
            job:sli_error_rate:ratio_rate30m{job="payment-service"} > (6 * 0.001)
          )
        for: 15m
        labels:
          severity: warning
          page: "false"
        annotations:
          summary: "SLO burn rate elevado em {{ $labels.job }}"
          description: |
            Burn rate: {{ $value | humanizePercentage }} (threshold: 6x)
            Budget de 30 dias será esgotado em ~5 dias se mantido.
```

**Por que dois alertas (crítico + warning) em vez de um?**

| Problema | Alerta único (6h) | Modelo dual |
|----------|-------------------|-------------|
| Incidente 100% de erro por 5min | Não detecta (6h suaviza) | CRÍTICO em 2min |
| Degradação 5% por 3 dias | Detecta tarde | WARNING detecta em 6h |
| False positive em pico de 1min | Alta chance | Baixa (requer janelas curta+longa) |

### Recording rules para eficiência

```yaml
# recording-rules.yml — pré-calcula as janelas de burn rate

groups:
  - name: sli_recording
    interval: 30s
    rules:
      - record: job:sli_error_rate:ratio_rate5m
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) by (job)
          /
          sum(rate(http_requests_total[5m])) by (job)

      - record: job:sli_error_rate:ratio_rate30m
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[30m])) by (job)
          /
          sum(rate(http_requests_total[30m])) by (job)

      - record: job:sli_error_rate:ratio_rate1h
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[1h])) by (job)
          /
          sum(rate(http_requests_total[1h])) by (job)

      - record: job:sli_error_rate:ratio_rate6h
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[6h])) by (job)
          /
          sum(rate(http_requests_total[6h])) by (job)
```

---

## 5. SLOs Compostos para Sistemas Distribuídos

Quando um serviço depende de N outros serviços, o SLO resultante é o produto dos SLOs individuais:

```
SLO_composto = SLO_A × SLO_B × SLO_C × ... × SLO_N
```

### Exemplo: cadeia de pagamento

```python
from dataclasses import dataclass
from typing import List
import math

@dataclass
class ServiceSLO:
    name: str
    availability: float      # ex: 0.999
    p99_latency_ms: float
    p999_latency_ms: float

def calculate_composite_slo(services: List[ServiceSLO]) -> dict:
    """
    Calcula SLO composto para chamadas em série (cada serviço depende do anterior).
    """
    composite_availability = 1.0
    for svc in services:
        composite_availability *= svc.availability
    
    # Para latência em série: P99 composto ≈ soma dos P99 individuais
    composite_p99 = sum(svc.p99_latency_ms for svc in services)
    composite_p999 = sum(svc.p999_latency_ms for svc in services)
    
    return {
        "composite_availability": composite_availability,
        "nines": -math.log10(1 - composite_availability),
        "composite_p99_ms": composite_p99,
        "composite_p999_ms": composite_p999,
        "services": [
            {
                "name": svc.name,
                "availability": svc.availability,
                "contribution_to_error_budget": (1 - svc.availability) / (1 - composite_availability)
            }
            for svc in services
        ]
    }


# Exemplo: checkout flow
checkout_services = [
    ServiceSLO("api-gateway",      availability=0.9999, p99_latency_ms=5,   p999_latency_ms=15),
    ServiceSLO("auth-service",     availability=0.9995, p99_latency_ms=30,  p999_latency_ms=80),
    ServiceSLO("inventory-service",availability=0.9990, p99_latency_ms=50,  p999_latency_ms=150),
    ServiceSLO("payment-service",  availability=0.9995, p99_latency_ms=200, p999_latency_ms=800),
    ServiceSLO("order-service",    availability=0.9990, p99_latency_ms=40,  p999_latency_ms=120),
]

result = calculate_composite_slo(checkout_services)
print(f"Disponibilidade composta: {result['composite_availability']:.6f}")
print(f"Nines: {result['nines']:.2f}")
print(f"P99 composto: {result['composite_p99_ms']}ms")
print(f"P999 composto: {result['composite_p999_ms']}ms")
print("\nContribuição para o error budget:")
for svc in result['services']:
    print(f"  {svc['name']}: {svc['contribution_to_error_budget']:.1%}")

# Output esperado:
# Disponibilidade composta: 0.996901 (≈ "dois nines e meio")
# P99 composto: 325ms
# P999 composto: 1165ms
# inventory-service e order-service: ~33% cada do error budget
```

### Implicação: o dilema dos SLOs internos

Se o SLO externo do checkout é 99,9% (três nines), mas a cadeia de dependências já consome 99,69%, existe um **déficit estrutural**. Soluções:

1. **Elevar SLOs internos**: cada serviço precisa de quatro nines (~99,99%) para atingir três nines compostos com 5 dependências
2. **Reduzir dependências**: eliminar chamadas síncronas onde possível (async, cache)
3. **Degradação graciosa**: o sistema funciona parcialmente sem inventory-service

```
Para N serviços em série com mesmo SLO individual atingirem SLO_target:
SLO_individual = SLO_target^(1/N)

Para 5 serviços com SLO composto 99,9%:
SLO_individual = 0.999^(1/5) = 0.9998 ≈ 99,98%
```

---

## 6. Performance Budget para Frontend e APIs

### Performance budget para APIs

Define limites por endpoint, não global:

```yaml
# performance-budget.yml
api_budgets:
  - endpoint: "POST /checkout"
    p50_ms: 150
    p95_ms: 500
    p99_ms: 1000
    p999_ms: 3000
    error_rate_max: 0.001
    throughput_min_rps: 100

  - endpoint: "GET /product/{id}"
    p50_ms: 20
    p95_ms: 80
    p99_ms: 200
    p999_ms: 500
    error_rate_max: 0.0001
    throughput_min_rps: 5000

  - endpoint: "GET /search"
    p50_ms: 100
    p95_ms: 300
    p99_ms: 800
    p999_ms: 2000
    error_rate_max: 0.001
    throughput_min_rps: 1000
```

### Validação automática em CI/CD

```python
import json
import sys
from typing import Dict, List

class PerformanceBudgetValidator:
    def __init__(self, budget_file: str):
        with open(budget_file) as f:
            import yaml
            self.budgets = yaml.safe_load(f)['api_budgets']
        self.budget_map = {b['endpoint']: b for b in self.budgets}
    
    def validate(self, metrics: List[Dict]) -> List[str]:
        """
        metrics: lista de dicts com endpoint, p50, p95, p99, p999, error_rate, rps
        Retorna lista de violações (vazia = passou no budget)
        """
        violations = []
        
        for m in metrics:
            endpoint = m['endpoint']
            budget = self.budget_map.get(endpoint)
            if not budget:
                continue
            
            checks = [
                ('p50', m.get('p50_ms', 0), budget.get('p50_ms', float('inf'))),
                ('p95', m.get('p95_ms', 0), budget.get('p95_ms', float('inf'))),
                ('p99', m.get('p99_ms', 0), budget.get('p99_ms', float('inf'))),
                ('p999', m.get('p999_ms', 0), budget.get('p999_ms', float('inf'))),
            ]
            
            for metric_name, actual, limit in checks:
                if actual > limit:
                    pct_over = ((actual - limit) / limit) * 100
                    violations.append(
                        f"BUDGET VIOLATION [{endpoint}] {metric_name}: "
                        f"{actual:.0f}ms > {limit:.0f}ms ({pct_over:.1f}% over budget)"
                    )
            
            if m.get('error_rate', 0) > budget.get('error_rate_max', 1.0):
                violations.append(
                    f"BUDGET VIOLATION [{endpoint}] error_rate: "
                    f"{m['error_rate']:.4f} > {budget['error_rate_max']:.4f}"
                )
        
        return violations


def main():
    validator = PerformanceBudgetValidator('performance-budget.yml')
    
    # Em CI: receber métricas do load test
    with open(sys.argv[1]) as f:
        test_results = json.load(f)
    
    violations = validator.validate(test_results)
    
    if violations:
        print("PERFORMANCE BUDGET FAILED:")
        for v in violations:
            print(f"  ✗ {v}")
        sys.exit(1)
    else:
        print("PERFORMANCE BUDGET PASSED")
        sys.exit(0)
```

---

## 7. SLO Review: Processo e Frequência

### Revisão mensal de SLOs

A revisão mensal responde às perguntas:

1. **O SLO está sendo cumprido?** (dados, não opinião)
2. **O SLO é apertado demais?** (muitos incidentes, eng focada só em estabilidade)
3. **O SLO é folgado demais?** (budget nunca queima, usuários reclamam de algo que os SLIs não capturam)
4. **O SLI mede o que o usuário sente?**

```python
import statistics
from datetime import datetime, timedelta
from typing import List

def slo_review_report(
    slo_name: str,
    slo_target: float,
    daily_sli_measurements: List[float],  # SLI medido a cada dia
    incident_days: List[int],             # índices dos dias com incidente
    user_satisfaction_score: float,       # CSAT ou NPS correlacionado
) -> str:
    """Gera relatório de revisão mensal de SLO."""
    
    window = len(daily_sli_measurements)
    avg_sli = statistics.mean(daily_sli_measurements)
    min_sli = min(daily_sli_measurements)
    
    # Dias que violaram o SLO
    violation_days = [i for i, v in enumerate(daily_sli_measurements) if v < slo_target]
    
    # Budget consumido
    error_rates = [1 - sli for sli in daily_sli_measurements]
    budget_rate = 1 - slo_target
    avg_consumption = statistics.mean(error_rates) / budget_rate if budget_rate > 0 else 0
    
    # Análise de adequação do target
    recommendation = "MANTER"
    reason = ""
    
    if len(violation_days) == 0 and avg_consumption < 0.1:
        if user_satisfaction_score < 4.0:  # usuários insatisfeitos mesmo sem violações
            recommendation = "REVISAR_SLI"
            reason = "Budget nunca queima mas satisfaction score é baixo — SLI pode não medir a experiência real"
        else:
            recommendation = "CONSIDERAR_RELAXAR"
            reason = f"0 violações em {window} dias, consumo médio {avg_consumption:.1%} — SLO pode ser mais agressivo para features"
    elif len(violation_days) > window * 0.1:  # mais de 10% dos dias
        recommendation = "REVISAR_TARGET"
        reason = f"{len(violation_days)} dias de violação em {window} — SLO pode não ser atingível com a arquitetura atual"
    
    lines = [
        f"# SLO Review: {slo_name}",
        f"Período: {window} dias | Target: {slo_target:.4%}",
        "",
        f"## Métricas do Período",
        f"- SLI médio: {avg_sli:.5f}",
        f"- SLI mínimo: {min_sli:.5f} (dia {daily_sli_measurements.index(min_sli) + 1})",
        f"- Dias em violação: {len(violation_days)}/{window} ({len(violation_days)/window:.1%})",
        f"- Incidentes: {len(incident_days)} dias",
        f"- Consumo médio do budget: {avg_consumption:.1%}",
        f"- User satisfaction: {user_satisfaction_score:.1f}/5",
        "",
        f"## Recomendação: {recommendation}",
        f"Motivo: {reason}" if reason else "",
    ]
    
    return "\n".join(l for l in lines if l is not None)
```

### Processo de ajuste de SLO

Nunca ajuste um SLO sem:

1. **Dados de pelo menos 3 meses** de medição do SLI
2. **Correlação com user satisfaction** (CSAT, NPS, complaint rate, churn)
3. **Revisão dos incidentes**: eram estruturais ou pontuais?
4. **Aprovação dos stakeholders de negócio**: SLO afeta o SLA, que é contrato

Quando relaxar um SLO é correto:
- SLI nunca violou em 3+ meses e o arquiteto afirma que o sistema não consegue atingir melhor
- Error budget sempre sobrando bloqueou features importantes
- Análise mostra que usuários não percebem diferença no nível atual

Quando apertar um SLO é correto:
- Usuários reclamam mas o SLO não captura os problemas
- Concorrência oferece melhor experiência naquele aspecto
- O sistema já sustenta consistentemente melhor que o target

---

## 8. Laboratório Prático

### Lab 4.1.2: Sistema completo de SLO Engineering

**Pré-requisitos:**
- Python 3.10+
- Prometheus + Grafana (Docker Compose)
- Java 21

```java
// SLOSimulator.java — simula um serviço com comportamento realista

import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.net.InetSocketAddress;
import java.util.Random;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class SLOSimulator {
    
    static final AtomicLong totalRequests = new AtomicLong();
    static final AtomicLong errorRequests = new AtomicLong();
    static final AtomicLong[] latencyBuckets = new AtomicLong[10]; // 0-50, 50-100, 100-200, 200-500, 500-1000, 1000-2000, 2000-5000, 5000+
    
    // Estado do simulador
    static volatile double errorRate = 0.001;       // 0,1% normal
    static volatile int baseLatencyMs = 50;          // 50ms normal
    static volatile boolean degraded = false;
    
    static {
        for (int i = 0; i < latencyBuckets.length; i++) {
            latencyBuckets[i] = new AtomicLong();
        }
    }
    
    public static void main(String[] args) throws IOException {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 100);
        
        // Endpoint principal simulado
        server.createContext("/api/checkout", exchange -> {
            totalRequests.incrementAndGet();
            
            Random random = new Random();
            long start = System.currentTimeMillis();
            
            try {
                // Simula latência base com jitter
                int latency = baseLatencyMs + (int)(random.nextGaussian() * baseLatencyMs * 0.3);
                if (degraded) {
                    latency = latency * 5;  // 5x mais lento quando degradado
                }
                latency = Math.max(1, latency);
                Thread.sleep(latency);
                
                // Simula erro
                boolean isError = random.nextDouble() < errorRate;
                if (isError) {
                    errorRequests.incrementAndGet();
                }
                
                int status = isError ? 500 : 200;
                String response = isError ? "Internal Error" : "OK";
                
                exchange.sendResponseHeaders(status, response.length());
                exchange.getResponseBody().write(response.getBytes());
                exchange.getResponseBody().close();
                
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            } finally {
                long elapsed = System.currentTimeMillis() - start;
                recordLatency(elapsed);
            }
        });
        
        // Endpoint de métricas Prometheus
        server.createContext("/metrics", exchange -> {
            long total = totalRequests.get();
            long errors = errorRequests.get();
            double sli = total > 0 ? 1.0 - (double) errors / total : 1.0;
            
            String metrics = String.format("""
                # HELP app_requests_total Total de requisições
                # TYPE app_requests_total counter
                app_requests_total{status="ok"} %d
                app_requests_total{status="error"} %d
                
                # HELP app_sli_current SLI atual
                # TYPE app_sli_current gauge
                app_sli_current %.6f
                
                # HELP app_degraded Estado de degradação
                # TYPE app_degraded gauge
                app_degraded %d
                """,
                total - errors, errors, sli, degraded ? 1 : 0
            );
            
            exchange.sendResponseHeaders(200, metrics.length());
            exchange.getResponseBody().write(metrics.getBytes());
            exchange.getResponseBody().close();
        });
        
        // Endpoint de controle para simular incidentes
        server.createContext("/control", exchange -> {
            String query = exchange.getRequestURI().getQuery();
            if (query != null) {
                if (query.contains("degrade=true")) {
                    degraded = true;
                    errorRate = 0.05;  // 5% de erros
                    System.out.println(">>> INCIDENTE SIMULADO: serviço degradado");
                } else if (query.contains("degrade=false")) {
                    degraded = false;
                    errorRate = 0.001;
                    System.out.println(">>> RECUPERAÇÃO: serviço normal");
                }
            }
            String response = "OK";
            exchange.sendResponseHeaders(200, response.length());
            exchange.getResponseBody().write(response.getBytes());
            exchange.getResponseBody().close();
        });
        
        server.start();
        System.out.println("SLO Simulator rodando em :8080");
        System.out.println("  POST /api/checkout — endpoint simulado");
        System.out.println("  GET  /metrics      — métricas Prometheus");
        System.out.println("  GET  /control?degrade=true  — simula incidente");
        System.out.println("  GET  /control?degrade=false — recupera serviço");
    }
    
    static void recordLatency(long ms) {
        int bucket;
        if (ms < 50)        bucket = 0;
        else if (ms < 100)  bucket = 1;
        else if (ms < 200)  bucket = 2;
        else if (ms < 500)  bucket = 3;
        else if (ms < 1000) bucket = 4;
        else if (ms < 2000) bucket = 5;
        else if (ms < 5000) bucket = 6;
        else                bucket = 7;
        latencyBuckets[bucket].incrementAndGet();
    }
}
```

```python
# slo_dashboard.py — dashboard terminal em tempo real

import time
import requests
from datetime import datetime

SLO_TARGET = 0.999
ERROR_BUDGET = 1 - SLO_TARGET
WINDOW_REQUESTS = 1_000_000  # janela de 1M requisições para simplificar

def fetch_metrics(url: str) -> dict:
    try:
        resp = requests.get(url, timeout=2)
        metrics = {}
        for line in resp.text.split('\n'):
            if line.startswith('#'):
                continue
            if '{' in line:
                name_part, value = line.rsplit(' ', 1)
                name = name_part.split('{')[0]
                label_str = name_part[len(name):]
                labels = {}
                for pair in label_str.strip('{}').split(','):
                    if '=' in pair:
                        k, v = pair.split('=', 1)
                        labels[k] = v.strip('"')
                metrics.setdefault(name, {})[str(labels)] = float(value)
        return metrics
    except Exception:
        return {}

def calculate_burn_rate(ok: float, error: float) -> dict:
    total = ok + error
    if total == 0:
        return {"sli": 1.0, "burn_rate": 0.0, "consumed": 0.0}
    
    sli = ok / total
    error_ratio = error / total
    burn_rate = error_ratio / ERROR_BUDGET if ERROR_BUDGET > 0 else 0
    consumed = error / (total * ERROR_BUDGET) if ERROR_BUDGET > 0 else 0
    
    return {
        "sli": sli,
        "error_ratio": error_ratio,
        "burn_rate": burn_rate,
        "budget_consumed": min(consumed, 1.0),
        "total": total,
    }

def status_emoji(burn_rate: float) -> str:
    if burn_rate > 14.4:
        return "CRITICO"
    elif burn_rate > 6.0:
        return "ALERTA "
    elif burn_rate > 1.0:
        return "ATENÇÃO"
    else:
        return "OK     "

def main():
    print("=== SLO Dashboard ===")
    print(f"SLO Target: {SLO_TARGET:.3%} | Error Budget: {ERROR_BUDGET:.3%}")
    print()
    
    while True:
        metrics = fetch_metrics("http://localhost:8080/metrics")
        
        ok_by_status = metrics.get('app_requests_total', {})
        ok_count = 0.0
        error_count = 0.0
        
        for labels_str, value in ok_by_status.items():
            if 'status="ok"' in labels_str or "status='ok'" in labels_str:
                ok_count = value
            elif 'status="error"' in labels_str or "status='error'" in labels_str:
                error_count = value
        
        stats = calculate_burn_rate(ok_count, error_count)
        status = status_emoji(stats['burn_rate'])
        
        now = datetime.now().strftime('%H:%M:%S')
        bar_width = 40
        consumed_bars = int(stats['budget_consumed'] * bar_width)
        bar = '█' * consumed_bars + '░' * (bar_width - consumed_bars)
        
        print(f"\r[{now}] {status} | "
              f"SLI: {stats['sli']:.5f} | "
              f"Burn: {stats['burn_rate']:6.2f}x | "
              f"Budget [{bar}] {stats['budget_consumed']:.1%}",
              end='', flush=True)
        
        if stats['burn_rate'] > 14.4:
            hours_to_exhaust = (1 - stats['budget_consumed']) / max(stats['burn_rate'] - 1, 0.001)
            print(f"\n  !! Budget esgota em {hours_to_exhaust:.1f}h !!", end='')
        
        time.sleep(2)

if __name__ == '__main__':
    main()
```

**Executar o laboratório:**

```bash
# Terminal 1: compilar e iniciar o simulador
javac SLOSimulator.java
java SLOSimulator

# Terminal 2: gerar carga
while true; do curl -s http://localhost:8080/api/checkout > /dev/null; done

# Terminal 3: dashboard em tempo real
python slo_dashboard.py

# Terminal 4: simular incidente
curl "http://localhost:8080/control?degrade=true"
# Observar burn rate disparar no dashboard
# Após 30 segundos, recuperar:
curl "http://localhost:8080/control?degrade=false"
```

---

## 9. Erros Comuns e Como Evitá-los

### 1. SLO sem medição do lado do usuário

**Problema:** Medir disponibilidade via health check interno que nunca falha enquanto CDN retorna 503 para usuários.

**Solução:** Usar synthetic monitoring (Blackbox Exporter, k6 com check externo) E métricas de RUM (Real User Monitoring).

### 2. SLO de latência sem excluir outliers de infraestrutura

**Problema:** Um deploy de 2 minutos faz o P99 de latência disparar, mas não é uma degradação real do serviço.

**Solução:** Excluir janelas de manutenção planejada do cálculo. Em Prometheus: marcar com labels e filtrar nas queries.

### 3. Error budget como escudo contra features

**Problema:** Times usam "o SLO está em risco" como desculpa para não fazer deploys, mesmo quando o budget está 90% disponível.

**Solução:** O error budget deve ser uma conversa de dados: "temos X% do budget disponível neste mês. A feature Y tem risco Z de consumir W%. Vamos em frente ou esperamos?"

### 4. SLO sem alinhamento com produto e negócio

**Problema:** Time de engenharia define SLOs sem consultar produto. O SLO está sendo cumprido, mas o product manager diz que os usuários reclamam.

**Solução:** SLIs devem corresponder a jornadas de usuário reais. Envolver produto na definição de "o que é uma requisição boa".

### 5. Não diferenciar tipos de requisição no SLI

**Problema:** Um endpoint de health check com SLA de 100ms polui o P99 geral, mascarando problemas em endpoints críticos.

**Solução:** SLIs por endpoint ou categoria (crítico, importante, background). Usar labels Prometheus para filtrar.

---

## 10. Conexões com Outros Módulos

- **4.1.1 (Arquitetura para Performance):** O latency budget do 4.1.1 alimenta os SLO targets definidos aqui
- **4.1.3 (Capacity Planning):** SLO determina o headroom de capacidade necessário
- **4.4.2 (Performance Culture):** SLOs são a espinha dorsal da cultura de performance
- **4.4.3 (Incident Management):** Error budget queimado dispara o processo de postmortem
- **2.8.2 (Regression Detection CI):** Validação de performance budget em CI/CD

---

## 11. Resumo e Próximos Passos

**Conceitos fundamentais:**
- SLI = (eventos bons) / (total de eventos) — sempre uma fração
- SLO = target interno; SLA = contrato externo com SLO como safety margin
- Error budget = 1 - SLO — quantifica o risco aceitável
- Burn rate = velocidade de consumo do budget; alerta em 14,4x (2 dias) e 6x (5 dias)
- SLO composto = produto dos SLOs individuais — cadeias de serviços degradam exponencialmente

**Habilidades adquiridas:**
- Calcular SLO compostos para microserviços em série
- Configurar alertas por burn rate no Prometheus com duas janelas complementares
- Validar performance budgets em pipelines CI/CD
- Conduzir revisões mensais de SLO baseadas em dados

**Próximo módulo:** 4.1.3 — Capacity Planning em Escala cobrirá como usar SLOs e dados históricos para projetar capacidade de infraestrutura com antecedência suficiente para evitar incidentes por saturação.
