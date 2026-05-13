# Módulo 4.1.3 — Capacity Planning em Escala

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Construir modelos de capacity planning baseados em séries temporais e análise de tendências
- Aplicar a Little's Law e USL para estimar limites de saturação antes que ocorram
- Projetar demanda futura com sazonalidade, crescimento e eventos planejados
- Calcular headroom necessário para cumprir SLOs sob variabilidade estatística
- Automatizar alertas de capacidade com antecedência de semanas a meses

**Pré-requisitos:** Módulos 1.1.3 (Little's Law), 2.1.1 (USL), 4.1.2 (SLO Engineering)

---

## 2. A Anatomia do Capacity Planning

### O que o capacity planning não é

Capacity planning não é:
- "Adicionar mais servidores quando a CPU chegar a 80%"
- "Comprar 2x o que temos hoje"
- "Esperar o sistema cair para descobrir os limites"

### O framework DATA-DRIVEN

```
1. MEASURE — o que o sistema consome agora?
2. MODEL   — qual é a relação entre carga e recursos?
3. PROJECT — qual será a demanda futura?
4. PLAN    — quanto de recurso precisamos e quando?
5. VALIDATE — o modelo previu corretamente?
```

### Os três horizontes de planejamento

| Horizonte | Prazo | Ação | Método |
|-----------|-------|------|--------|
| Tático | 1–4 semanas | Ajustar instâncias existentes | Tendência linear + sazonalidade |
| Operacional | 1–3 meses | Provisionar novas capacidades | Regressão + USL |
| Estratégico | 6–18 meses | Redesenho arquitetural | Análise de tendência + projeção de negócio |

---

## 3. Coleta e Modelagem de Métricas de Capacidade

### O conjunto mínimo de métricas

Para cada serviço, coletar:

```python
from dataclasses import dataclass
from typing import List, Optional
import statistics

@dataclass
class CapacityMetric:
    """Snapshot de métricas de capacidade em um instante."""
    timestamp: float            # Unix timestamp
    rps: float                  # requisições por segundo (throughput)
    p99_latency_ms: float       # latência P99
    p999_latency_ms: float      # latência P999
    cpu_utilization: float      # 0.0 a 1.0
    memory_utilization: float   # 0.0 a 1.0
    thread_pool_utilization: float  # 0.0 a 1.0
    gc_pause_ms_p99: float      # impacto do GC
    active_connections: int
    queue_depth: int            # tamanho da fila (se aplicável)
    error_rate: float           # 0.0 a 1.0


@dataclass
class ServiceCapacityProfile:
    """Perfil de capacidade derivado de N amostras históricas."""
    service_name: str
    samples: List[CapacityMetric]
    
    def saturation_point_rps(self) -> Optional[float]:
        """
        Estima o RPS onde o sistema começa a saturar.
        Saturação = P99 latência aumenta > 2x em relação ao baseline.
        """
        if len(self.samples) < 10:
            return None
        
        sorted_samples = sorted(self.samples, key=lambda s: s.rps)
        baseline_latency = statistics.median(
            s.p99_latency_ms for s in sorted_samples[:len(sorted_samples)//4]
        )
        
        for sample in sorted_samples:
            if sample.p99_latency_ms > baseline_latency * 2:
                return sample.rps
        
        return None  # Nunca atingiu saturação no dataset
    
    def utilization_at_rps(self, target_rps: float) -> dict:
        """Interpola utilização de recursos no RPS alvo."""
        sorted_samples = sorted(self.samples, key=lambda s: s.rps)
        
        # Encontra os dois pontos mais próximos
        lower = None
        upper = None
        for s in sorted_samples:
            if s.rps <= target_rps:
                lower = s
            elif upper is None:
                upper = s
        
        if lower is None and upper is not None:
            return {"cpu": upper.cpu_utilization, "memory": upper.memory_utilization}
        if upper is None and lower is not None:
            # Extrapolação linear simples (perigosa além do range de dados)
            return {"cpu": lower.cpu_utilization, "memory": lower.memory_utilization}
        
        # Interpolação linear
        ratio = (target_rps - lower.rps) / (upper.rps - lower.rps)
        return {
            "cpu": lower.cpu_utilization + ratio * (upper.cpu_utilization - lower.cpu_utilization),
            "memory": lower.memory_utilization + ratio * (upper.memory_utilization - lower.memory_utilization),
            "p99_ms": lower.p99_latency_ms + ratio * (upper.p99_latency_ms - lower.p99_latency_ms),
        }
```

### Modelagem com Little's Law

A Little's Law (`L = λW`) é a base do capacity planning:

```
L = número médio de requisições em processamento (concorrência)
λ = taxa de chegada (RPS)
W = tempo médio de processamento (latência)

L = λ × W
→ Para 1000 RPS com P50 de 100ms: L = 1000 × 0.1 = 100 requisições concorrentes
```

```python
def littles_law_analysis(
    rps: float,
    latency_p50_ms: float,
    latency_p99_ms: float,
    thread_pool_size: int,
    queue_capacity: int,
) -> dict:
    """
    Analisa um sistema via Little's Law e determina o ponto de saturação.
    """
    # Concorrência no estado estacionário
    concurrent_p50 = rps * (latency_p50_ms / 1000)
    concurrent_p99 = rps * (latency_p99_ms / 1000)
    
    # Capacidade do sistema = thread pool + fila
    total_capacity = thread_pool_size + queue_capacity
    
    # Utilização do thread pool
    thread_utilization = concurrent_p99 / thread_pool_size
    
    # RPS máximo antes de saturar a fila (usando P99 como service time)
    max_rps_before_queue_full = thread_pool_size / (latency_p99_ms / 1000)
    
    # RPS máximo antes de rejeitar requisições (fila cheia)
    max_rps_before_rejection = total_capacity / (latency_p99_ms / 1000)
    
    return {
        "concurrent_requests_p50": concurrent_p50,
        "concurrent_requests_p99": concurrent_p99,
        "thread_pool_utilization": thread_utilization,
        "thread_pool_size": thread_pool_size,
        "max_rps_before_queue_saturates": max_rps_before_queue_full,
        "max_rps_before_rejection": max_rps_before_rejection,
        "headroom_rps": max_rps_before_queue_full - rps,
        "headroom_pct": (max_rps_before_queue_full - rps) / max_rps_before_queue_full,
        "safe_to_handle": thread_utilization < 0.7,  # regra: usar no máximo 70% do pool
    }


# Exemplo: serviço de checkout
result = littles_law_analysis(
    rps=500,
    latency_p50_ms=80,
    latency_p99_ms=350,
    thread_pool_size=200,
    queue_capacity=1000,
)
print(f"Utilização do thread pool: {result['thread_pool_utilization']:.1%}")
print(f"Headroom até saturar fila: {result['headroom_rps']:.0f} RPS ({result['headroom_pct']:.1%})")
print(f"Seguro: {result['safe_to_handle']}")

# Output esperado com esses números:
# Concorrência P99: 500 × 0.35 = 175 requests
# Utilização pool: 175/200 = 87.5% — PERIGOSO (> 70%)
# Headroom: 200/0.35 - 500 = 71 RPS antes de fila saturar
```

---

## 4. Modelagem de Tendências e Sazonalidade

### Decomposição de séries temporais

```python
import math
from datetime import datetime, timedelta
from typing import Callable

def decompose_time_series(
    timestamps: list,
    values: list,
    period_hours: int = 168,  # 1 semana por padrão
) -> dict:
    """
    Decomposição simples: valor = tendência + sazonalidade + ruído.
    Usa média móvel para tendência e média por posição para sazonalidade.
    """
    n = len(values)
    window = period_hours  # pontos na janela sazonal
    
    # Tendência via média móvel centralizada
    trend = []
    half = window // 2
    for i in range(n):
        start = max(0, i - half)
        end = min(n, i + half + 1)
        trend.append(sum(values[start:end]) / (end - start))
    
    # Componente sazonal: média dos resíduos por posição no período
    seasonal_by_position = {}
    for i, (t, v) in enumerate(zip(timestamps, values)):
        pos = i % period_hours
        seasonal_by_position.setdefault(pos, []).append(v - trend[i])
    
    seasonal_avg = {
        pos: sum(vs) / len(vs)
        for pos, vs in seasonal_by_position.items()
    }
    
    seasonal = [seasonal_avg.get(i % period_hours, 0) for i in range(n)]
    residuals = [v - t - s for v, t, s in zip(values, trend, seasonal)]
    
    return {
        "trend": trend,
        "seasonal": seasonal,
        "residuals": residuals,
        "seasonal_by_position": seasonal_avg,
        "residual_std": math.sqrt(sum(r**2 for r in residuals) / n),
    }


def forecast_demand(
    historical_rps: list,    # N semanas de RPS por hora
    weeks_ahead: int = 8,    # horizonte de previsão
    growth_rate_weekly: float = 0.02,  # crescimento semanal (2%)
    confidence_factor: float = 1.5,    # multiplicador para P99 de demanda
) -> list:
    """
    Projeta demanda futura aplicando tendência de crescimento + sazonalidade.
    confidence_factor = 1.5 significa: provisionar para 1.5x o valor previsto.
    """
    if not historical_rps:
        return []
    
    hours_history = len(historical_rps)
    period_hours = 168  # 1 semana
    
    # Calcula sazonalidade média por hora da semana
    seasonal = {}
    for i, rps in enumerate(historical_rps):
        pos = i % period_hours
        seasonal.setdefault(pos, []).append(rps)
    seasonal_avg = {pos: sum(vs)/len(vs) for pos, vs in seasonal.items()}
    
    # Baseline = média da última semana
    last_week = historical_rps[-period_hours:] if len(historical_rps) >= period_hours else historical_rps
    baseline = sum(last_week) / len(last_week)
    
    # Projeta
    projection = []
    for h in range(weeks_ahead * period_hours):
        week_num = h // period_hours
        pos = h % period_hours
        
        # Aplica crescimento semanal composto
        growth_factor = (1 + growth_rate_weekly) ** week_num
        seasonal_factor = seasonal_avg.get(pos, baseline) / baseline if baseline > 0 else 1.0
        
        projected_rps = baseline * growth_factor * seasonal_factor
        provisioned_rps = projected_rps * confidence_factor
        
        projection.append({
            "hour": h,
            "week": week_num + 1,
            "weekday_hour": pos,
            "projected_rps": projected_rps,
            "provisioned_rps": provisioned_rps,
            "growth_factor": growth_factor,
        })
    
    return projection
```

### Modelagem de eventos especiais

Eventos como Black Friday, lançamentos e campanhas devem ser modelados explicitamente:

```python
@dataclass
class SpecialEvent:
    name: str
    start_timestamp: float
    duration_hours: int
    multiplier: float        # ex: 5.0 para 5x o tráfego normal
    ramp_up_hours: int = 2   # tempo para atingir o pico
    ramp_down_hours: int = 4

def apply_special_events(
    base_projection: list,
    events: list,
    base_timestamp: float,
) -> list:
    """Aplica multiplicadores de eventos especiais na projeção base."""
    result = []
    for point in base_projection:
        hour_timestamp = base_timestamp + point['hour'] * 3600
        multiplier = 1.0
        
        for event in events:
            event_elapsed = hour_timestamp - event.start_timestamp
            if event_elapsed < 0:
                continue
            if event_elapsed > event.duration_hours * 3600:
                continue
            
            # Ramp up
            if event_elapsed < event.ramp_up_hours * 3600:
                ramp = event_elapsed / (event.ramp_up_hours * 3600)
                event_multiplier = 1.0 + (event.multiplier - 1.0) * ramp
            # Ramp down
            elif event_elapsed > (event.duration_hours - event.ramp_down_hours) * 3600:
                remaining = (event.duration_hours * 3600 - event_elapsed)
                ramp = remaining / (event.ramp_down_hours * 3600)
                event_multiplier = 1.0 + (event.multiplier - 1.0) * ramp
            else:
                event_multiplier = event.multiplier
            
            multiplier = max(multiplier, event_multiplier)
        
        result.append({
            **point,
            "projected_rps": point["projected_rps"] * multiplier,
            "provisioned_rps": point["provisioned_rps"] * multiplier,
            "event_multiplier": multiplier,
        })
    
    return result
```

---

## 5. Cálculo de Headroom Baseado em SLO

O headroom não é uma regra de bolso ("deixa 30% livre") — é derivado do SLO e da variabilidade do sistema:

```python
import math

def calculate_required_headroom(
    slo_latency_p99_ms: float,     # target de latência P99 do SLO
    measured_latency_p99_ms: float, # P99 atual no RPS de pico
    measured_rps_peak: float,       # RPS de pico medido
    latency_growth_model: str = "linear",  # "linear" ou "exponential"
    saturation_rps: float = None,   # RPS onde o sistema satura (da USL/medição)
) -> dict:
    """
    Calcula o headroom necessário para manter o SLO de latência.
    
    Modelo linear: latência cresce proporcionalmente ao RPS
    Modelo exponencial: latência cresce exponencialmente próximo à saturação
    """
    if latency_growth_model == "linear" and saturation_rps is None:
        # Headroom linear: calcular o RPS onde a latência atingiria o target
        # latency(rps) ≈ baseline + slope * rps
        # Assumindo que latência sobe linearmente: target_rps = measured_rps * (slo_target / measured)
        safe_rps = measured_rps_peak * (slo_latency_p99_ms / measured_latency_p99_ms)
        headroom_rps = safe_rps - measured_rps_peak
        headroom_pct = headroom_rps / safe_rps
        
    elif latency_growth_model == "exponential" and saturation_rps is not None:
        # Próximo à saturação, a latência cresce como 1/(1 - utilization)
        # utilization = rps / saturation_rps
        # latency ≈ baseline / (1 - utilization)
        current_utilization = measured_rps_peak / saturation_rps
        baseline_latency = measured_latency_p99_ms * (1 - current_utilization)
        
        # Qual utilização permite a latência target?
        safe_utilization = 1 - (baseline_latency / slo_latency_p99_ms)
        safe_rps = safe_utilization * saturation_rps
        headroom_rps = safe_rps - measured_rps_peak
        headroom_pct = headroom_rps / safe_rps
    else:
        # Fallback: headroom estático de 40%
        safe_rps = measured_rps_peak / 0.6
        headroom_rps = safe_rps - measured_rps_peak
        headroom_pct = 0.4
    
    # Ajuste estatístico: adicionar 2 desvios padrão para cobrir variabilidade
    # (assume coeficiente de variação de 20% no tráfego)
    cv = 0.20
    statistical_buffer = measured_rps_peak * cv * 2
    final_safe_rps = safe_rps - statistical_buffer
    
    return {
        "current_peak_rps": measured_rps_peak,
        "safe_max_rps": safe_rps,
        "headroom_rps": headroom_rps,
        "headroom_pct": headroom_pct,
        "recommended_provisioning_rps": final_safe_rps,
        "utilization_recommendation": f"Manter pico abaixo de {final_safe_rps:.0f} RPS",
        "requires_scaling": measured_rps_peak > final_safe_rps * 0.9,
    }


# Exemplo: serviço de busca
headroom = calculate_required_headroom(
    slo_latency_p99_ms=500,         # SLO: P99 < 500ms
    measured_latency_p99_ms=380,     # Atual: P99 = 380ms no pico
    measured_rps_peak=1200,          # Pico atual: 1200 RPS
    latency_growth_model="exponential",
    saturation_rps=1800,             # Satura a 1800 RPS (medido em load test)
)

print(f"RPS seguro máximo: {headroom['safe_max_rps']:.0f}")
print(f"Headroom disponível: {headroom['headroom_rps']:.0f} RPS ({headroom['headroom_pct']:.1%})")
print(f"Requer scaling agora: {headroom['requires_scaling']}")
```

---

## 6. USL para Capacity Planning de Sistemas Concorrentes

A Universal Scalability Law permite projetar throughput com base em poucos pontos de medição:

```python
def usl_capacity_planning(
    measured_points: list,   # list of (concurrency, throughput) tuples
    target_throughput: float,
    max_concurrency: int = 256,
) -> dict:
    """
    Ajusta os parâmetros USL e projeta a concorrência necessária para target_throughput.
    
    USL: X(N) = N / (1 + σ(N-1) + κN(N-1))
    σ = contenção (serialization)
    κ = coerência (crosstalk)
    """
    from scipy.optimize import curve_fit
    import numpy as np
    
    def usl_model(N, sigma, kappa):
        return N / (1 + sigma * (N - 1) + kappa * N * (N - 1))
    
    N_vals = [p[0] for p in measured_points]
    X_vals = [p[1] for p in measured_points]
    
    # Normalizar: throughput relativo ao throughput com 1 unidade de concorrência
    X_1 = X_vals[0] if N_vals[0] == 1 else None
    if X_1:
        X_norm = [x / X_1 for x in X_vals]
    else:
        X_norm = X_vals
    
    # Ajuste da curva
    try:
        popt, _ = curve_fit(usl_model, N_vals, X_norm, p0=[0.01, 0.001], 
                            bounds=([0, 0], [1, 0.1]))
        sigma, kappa = popt
    except Exception:
        sigma, kappa = 0.1, 0.001  # defaults conservadores
    
    # Throughput máximo da USL
    N_max_usl = max(1, int(math.sqrt((1 - sigma) / kappa))) if kappa > 0 else max_concurrency
    X_max = usl_model(N_max_usl, sigma, kappa) * (X_1 or 1)
    
    # Projetar throughput para cada nível de concorrência
    projections = []
    for n in range(1, min(max_concurrency, N_max_usl * 2) + 1):
        x = usl_model(n, sigma, kappa) * (X_1 or 1)
        projections.append((n, x))
    
    # Encontrar concorrência necessária para target_throughput
    required_concurrency = None
    for n, x in projections:
        if x >= target_throughput:
            required_concurrency = n
            break
    
    return {
        "sigma": sigma,              # contenção (0 = perfeito, 1 = serializado)
        "kappa": kappa,              # coerência (crosstalk entre workers)
        "n_max": N_max_usl,          # concorrência ótima
        "throughput_max": X_max,     # throughput máximo atingível
        "target_throughput": target_throughput,
        "required_concurrency": required_concurrency,
        "achievable": required_concurrency is not None,
        "projections": projections[:20],  # primeiros 20 pontos
    }
```

---

## 7. Automação: Alertas de Capacidade Antecipados

```python
from datetime import datetime, timedelta
import statistics

class CapacityAlertSystem:
    def __init__(self, alert_lead_time_days: int = 30):
        self.lead_time_days = alert_lead_time_days
        self.alerts = []
    
    def analyze(
        self,
        service: str,
        daily_peak_rps_history: list,   # últimos 90 dias de pico diário
        safe_max_rps: float,            # calculado via headroom
        planned_events: list = None,    # SpecialEvent objects
    ) -> list:
        """
        Projeta se o serviço vai ultrapassar a capacidade nas próximas N semanas.
        Retorna lista de alertas com severity e prazo.
        """
        if len(daily_peak_rps_history) < 14:
            return [{"severity": "info", "message": "Dados insuficientes (< 14 dias)"}]
        
        # Tendência linear dos últimos 30 dias
        recent = daily_peak_rps_history[-30:]
        n = len(recent)
        x_vals = list(range(n))
        x_mean = sum(x_vals) / n
        y_mean = sum(recent) / n
        
        numerator = sum((x - x_mean) * (y - y_mean) for x, y in zip(x_vals, recent))
        denominator = sum((x - x_mean) ** 2 for x in x_vals)
        
        if denominator == 0:
            slope = 0
        else:
            slope = numerator / denominator  # RPS por dia de crescimento
        
        alerts = []
        
        # Projetar para os próximos 90 dias
        current_peak = daily_peak_rps_history[-1]
        for days_ahead in range(1, 91):
            projected_peak = current_peak + slope * days_ahead
            
            # Verificar headroom
            if projected_peak >= safe_max_rps:
                days_until_breach = days_ahead
                date_of_breach = datetime.now() + timedelta(days=days_until_breach)
                
                severity = "critical" if days_until_breach <= 14 else \
                           "warning" if days_until_breach <= 30 else "info"
                
                alerts.append({
                    "severity": severity,
                    "service": service,
                    "days_until_breach": days_until_breach,
                    "breach_date": date_of_breach.strftime("%Y-%m-%d"),
                    "projected_rps": projected_peak,
                    "safe_max_rps": safe_max_rps,
                    "daily_growth_rps": slope,
                    "action": self._recommend_action(severity, slope, safe_max_rps - current_peak),
                })
                break  # primeiro breach encontrado é suficiente
        
        if not alerts:
            # Sem breach projetado em 90 dias
            alerts.append({
                "severity": "ok",
                "service": service,
                "message": f"Sem breach projetado em 90 dias. "
                           f"Headroom: {(safe_max_rps - current_peak):.0f} RPS. "
                           f"Taxa de crescimento: {slope:.1f} RPS/dia.",
                "current_utilization": current_peak / safe_max_rps,
            })
        
        return alerts
    
    def _recommend_action(self, severity: str, growth_rps_per_day: float, headroom: float) -> str:
        days_of_buffer = headroom / growth_rps_per_day if growth_rps_per_day > 0 else float('inf')
        
        if severity == "critical":
            return "AÇÃO IMEDIATA: provisionar capacidade adicional ou implementar rate limiting"
        elif severity == "warning":
            return f"Iniciar processo de procurement/provisioning. " \
                   f"Com crescimento atual, capacidade esgota em ~{days_of_buffer:.0f} dias"
        else:
            return f"Monitorar tendência. Revisar no próximo ciclo de capacity planning"


# Uso
alert_system = CapacityAlertSystem(alert_lead_time_days=30)

# Simula 90 dias de histórico com crescimento de 10 RPS/dia
import random
history = [500 + i * 10 + random.gauss(0, 20) for i in range(90)]

alerts = alert_system.analyze(
    service="checkout-service",
    daily_peak_rps_history=history,
    safe_max_rps=1400,  # máximo seguro calculado
)

for alert in alerts:
    print(f"[{alert['severity'].upper()}] {alert.get('service', '')}")
    if 'breach_date' in alert:
        print(f"  Breach projetado em: {alert['breach_date']} ({alert['days_until_breach']} dias)")
        print(f"  Ação: {alert['action']}")
    else:
        print(f"  {alert.get('message', '')}")
```

---

## 8. Laboratório Prático

### Lab 4.1.3: Capacity Planning End-to-End

```java
// CapacityStressTest.java — gera dados de load test para o modelo USL

import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.net.http.*;
import java.net.URI;
import java.time.Duration;
import java.util.*;

public class CapacityStressTest {
    
    static final String TARGET_URL = "http://localhost:8080/api/checkout";
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Capacity Stress Test ===");
        System.out.println("concurrency,throughput_rps,p50_ms,p95_ms,p99_ms,errors");
        
        int[] concurrencyLevels = {1, 2, 4, 8, 16, 32, 64, 128, 256};
        int testDurationSeconds = 30;
        
        HttpClient client = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(5))
            .build();
        
        for (int concurrency : concurrencyLevels) {
            var result = runLoadLevel(client, concurrency, testDurationSeconds);
            System.out.printf("%d,%.1f,%.0f,%.0f,%.0f,%d%n",
                concurrency,
                result.get("throughput_rps"),
                result.get("p50_ms"),
                result.get("p95_ms"),
                result.get("p99_ms"),
                result.get("errors").longValue()
            );
            Thread.sleep(5000);  // cooldown entre níveis
        }
    }
    
    static Map<String, Double> runLoadLevel(
        HttpClient client,
        int concurrency,
        int durationSeconds
    ) throws Exception {
        List<Long> latencies = Collections.synchronizedList(new ArrayList<>());
        AtomicLong requestCount = new AtomicLong();
        AtomicLong errorCount = new AtomicLong();
        AtomicBoolean running = new AtomicBoolean(true);
        
        ExecutorService executor = Executors.newFixedThreadPool(concurrency);
        long startTime = System.currentTimeMillis();
        
        for (int i = 0; i < concurrency; i++) {
            executor.submit(() -> {
                while (running.get()) {
                    long reqStart = System.currentTimeMillis();
                    try {
                        HttpRequest req = HttpRequest.newBuilder()
                            .uri(URI.create(TARGET_URL))
                            .POST(HttpRequest.BodyPublishers.noBody())
                            .timeout(Duration.ofSeconds(5))
                            .build();
                        
                        var resp = client.send(req, HttpResponse.BodyHandlers.discarding());
                        long latency = System.currentTimeMillis() - reqStart;
                        latencies.add(latency);
                        requestCount.incrementAndGet();
                        
                        if (resp.statusCode() >= 500) {
                            errorCount.incrementAndGet();
                        }
                    } catch (Exception e) {
                        errorCount.incrementAndGet();
                        latencies.add(System.currentTimeMillis() - reqStart);
                    }
                }
            });
        }
        
        Thread.sleep(durationSeconds * 1000L);
        running.set(false);
        executor.shutdown();
        executor.awaitTermination(10, TimeUnit.SECONDS);
        
        double elapsedSec = (System.currentTimeMillis() - startTime) / 1000.0;
        
        Collections.sort(latencies);
        int n = latencies.size();
        
        return Map.of(
            "throughput_rps", n / elapsedSec,
            "p50_ms", (double) latencies.get((int)(n * 0.50)),
            "p95_ms", (double) latencies.get((int)(n * 0.95)),
            "p99_ms", (double) latencies.get((int)(n * 0.99)),
            "errors", (double) errorCount.get()
        );
    }
}
```

```python
# capacity_model.py — ajusta USL aos dados do stress test e projeta

import csv
import math
import sys
from typing import List, Tuple

def parse_stress_results(filename: str) -> List[Tuple[int, float]]:
    """Lê CSV do CapacityStressTest e retorna (concurrency, throughput) pairs."""
    points = []
    with open(filename) as f:
        reader = csv.DictReader(f)
        for row in reader:
            concurrency = int(row['concurrency'])
            throughput = float(row['throughput_rps'])
            points.append((concurrency, throughput))
    return points

def fit_usl(points: List[Tuple[int, float]]) -> Tuple[float, float]:
    """Ajuste mínimos quadrados para USL: X(N) = N / (1 + σ(N-1) + κN(N-1))."""
    # Normalizar pelo throughput em N=1
    X_1 = next((x for n, x in points if n == 1), points[0][1])
    
    # Gradiente descendente simples para ajustar sigma e kappa
    sigma, kappa = 0.01, 0.0001
    lr = 1e-6
    
    for _ in range(10000):
        grad_sigma, grad_kappa = 0.0, 0.0
        total_loss = 0.0
        
        for N, X_obs in points:
            X_pred = N / (1 + sigma * (N-1) + kappa * N * (N-1))
            X_norm = X_obs / X_1
            error = X_pred - X_norm
            total_loss += error ** 2
            
            denom = (1 + sigma * (N-1) + kappa * N * (N-1)) ** 2
            grad_sigma -= 2 * error * N * (N-1) / denom
            grad_kappa -= 2 * error * N * N * (N-1) / denom
        
        sigma = max(0, sigma - lr * grad_sigma)
        kappa = max(0, kappa - lr * grad_kappa)
    
    return sigma, kappa

def report(filename: str, safe_utilization: float = 0.7):
    points = parse_stress_results(filename)
    sigma, kappa = fit_usl(points)
    
    X_1 = next((x for n, x in points if n == 1), points[0][1])
    N_opt = max(1, int(math.sqrt((1 - sigma) / kappa))) if kappa > 0 else 999
    X_max = N_opt / (1 + sigma * (N_opt-1) + kappa * N_opt * (N_opt-1)) * X_1
    
    print(f"\n=== USL Capacity Report ===")
    print(f"σ (contenção):  {sigma:.4f}")
    print(f"κ (coerência):  {kappa:.6f}")
    print(f"N ótimo:        {N_opt} workers")
    print(f"Throughput max: {X_max:.0f} RPS (teórico)")
    print(f"Throughput safe ({safe_utilization:.0%}): {X_max * safe_utilization:.0f} RPS")
    print(f"\nCurva projetada:")
    print(f"{'N':>6} | {'RPS previsto':>14} | {'RPS observado':>14}")
    print("-" * 40)
    
    observed = {n: x for n, x in points}
    for N in [1, 2, 4, 8, 16, 32, 64, 128, 256, N_opt]:
        if N > N_opt * 2:
            break
        pred = N / (1 + sigma * (N-1) + kappa * N * (N-1)) * X_1
        obs = observed.get(N, None)
        obs_str = f"{obs:>14.0f}" if obs else f"{'(não medido)':>14}"
        print(f"{N:>6} | {pred:>14.0f} | {obs_str}")

if __name__ == '__main__':
    report(sys.argv[1] if len(sys.argv) > 1 else "stress_results.csv")
```

**Executar o laboratório:**

```bash
# 1. Iniciar o SLOSimulator do módulo anterior
java SLOSimulator

# 2. Rodar o stress test (salva CSV no stdout)
javac CapacityStressTest.java
java CapacityStressTest > stress_results.csv

# 3. Analisar com o modelo USL
python capacity_model.py stress_results.csv

# 4. Rodar o sistema de alertas com dados sintéticos
python -c "
from capacity_planning import CapacityAlertSystem
import random
history = [500 + i*8 + random.gauss(0, 15) for i in range(90)]
system = CapacityAlertSystem()
alerts = system.analyze('test-service', history, safe_max_rps=1200)
for a in alerts:
    print(a)
"
```

---

## 9. Erros Comuns e Como Evitá-los

### 1. Usar CPU como único indicador de capacidade

**Problema:** CPU a 40% mas P99 de latência já violando o SLO porque o gargalo é o thread pool de banco de dados.

**Solução:** Medir todos os recursos: CPU, memória, thread pools, connection pools, filas. Capacity planning deve cobrir o recurso mais limitante, não o mais visível.

### 2. Ignorar cold start e variabilidade de JVM

**Problema:** Load test roda por 2 minutos e mostra sistema saudável. Em produção, após um deploy rolling, metade dos pods está com JIT frio.

**Solução:** Load tests devem ter warmup de pelo menos 5 minutos (JIT precisa de ~10k invocações por método). Medir estado estacionário, não o transiente.

### 3. Extrapolação linear fora do range observado

**Problema:** Sistema aguenta 1000 RPS com P99 de 200ms. "Vamos suportar 2000 RPS com P99 de 400ms." Errado: a curva não é linear perto da saturação.

**Solução:** Medir pelo menos 5 pontos de carga diferentes. Ajustar o modelo USL. Jamais extrapolar além de 120% do máximo medido sem dados.

### 4. Não incluir overhead de observabilidade

**Problema:** Capacity planning calculado sem JFR, Prometheus scraping, trace sampling. Em produção, o overhead de observabilidade consome 5–15% de CPU.

**Solução:** Sempre fazer load test com a mesma configuração de observabilidade da produção.

### 5. Confundir headroom com capacidade disponível

**Problema:** "Temos 30% de headroom de CPU, estamos seguros." Mas com P99 a 80% do SLO target, qualquer pico vai violar.

**Solução:** Headroom deve ser calculado a partir dos SLOs de latência e disponibilidade, não de utilização de CPU.

---

## 10. Conexões com Outros Módulos

- **1.1.3 (Little's Law):** Base matemática deste módulo
- **2.1.1 (USL):** Modelo de escalabilidade aplicado ao capacity planning
- **4.1.2 (SLO Engineering):** SLOs definem os limites que o capacity planning deve preservar
- **4.3.1 (Kubernetes Performance):** HPA e VPA automatizam ações derivadas do capacity plan
- **4.3.2 (Cloud Performance):** Custos e provisionamento cloud dependem diretamente deste modelo

---

## 11. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Capacity planning = medir → modelar → projetar → planejar → validar
- Little's Law quantifica o recurso de concorrência necessário a qualquer throughput
- USL captura os limites de escalabilidade e permite projetar throughput máximo com poucos pontos
- Headroom deve ser derivado de SLOs de latência, não de porcentagem arbitrária de utilização
- Alertas de capacidade antecipados (30+ dias) permitem resposta ordenada sem urgência

**Habilidades adquiridas:**
- Coletar o conjunto correto de métricas para capacity planning
- Decompor séries temporais em tendência + sazonalidade + eventos especiais
- Ajustar o modelo USL a dados reais de load test
- Automatizar alertas de breach de capacidade com horizonte de 30–90 dias

**Próximo módulo:** 4.2.1 — Distributed Tracing e Performance em Microsserviços aprofundará como rastrear gargalos de latência em sistemas com dezenas de serviços interdependentes.
