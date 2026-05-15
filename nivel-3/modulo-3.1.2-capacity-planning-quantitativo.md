# Módulo 3.1.2 — Capacity Planning Quantitativo

> **Pré-requisitos:** 2.1.1 (USL), 2.1.2 (teoria de filas), 3.1.1 (latência de cauda)
> **Tempo estimado:** 4 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 3 — Advanced

## 1. Por que isto importa

Capacity planning ad-hoc — "dobramos as instâncias quando CPU passa de 70%" — gera infraestrutura superdimensionada ou subdimensionada. Um sistema de pagamentos subdimensionado na Black Friday pode custar dezenas de milhões em receita perdida. Um sistema superdimensionado por 5× desperdiça equivalente ao salário de um engenheiro por mês.

Capacity planning quantitativo usa modelos matemáticos (USL, Erlang C, Amdahl) calibrados com dados reais para prever *quando* e *quanto* escalar, com intervalos de confiança honestos.

---

## 2. Modelo Mental

```
Capacity Planning como pipeline:

  Carga futura                Modelo de performance      Recursos necessários
  (forecast de tráfego)  →   (USL/Erlang/Little's Law) → (instâncias, CPU, memória)
         │                            │                            │
         ▼                            ▼                            ▼
  "Tráfego cresce 3×        "Throughput satura em          "Precisamos de 12
  nos próximos 6 meses"      N=8 instâncias               instâncias, não 24"
                             (σ=0.05, κ=0.02)"

Inputs do modelo:
  ├── Dados históricos de produção (Prometheus, GC logs, request logs)
  ├── Benchmark de throughput por instância (JMH / load test)
  ├── Previsão de crescimento de tráfego (analytics, produto)
  └── SLOs de latência (P99 < 100ms)

Output do modelo:
  ├── N instâncias necessárias para SLO em carga pico
  ├── Data de saturação da arquitetura atual
  └── Custo (instâncias × preço/hora × horas/mês)
```

---

## 3. Mecânica Interna

### 3.1 Modelo USL para prever capacidade

O modelo USL (Universal Scalability Law) do Módulo 2.1.1 permite prever throughput máximo para qualquer número de instâncias N a partir de benchmark com poucas configurações:

```python
#!/usr/bin/env python3
"""
Capacity planner baseado em USL.
Entrada: benchmark de throughput por número de instâncias.
Saída: N ótimo, data de saturação, custo projetado.
"""
import numpy as np
from scipy.optimize import curve_fit
from scipy.stats import t as t_dist
import matplotlib.pyplot as plt
from datetime import datetime, timedelta

def usl_model(N, sigma, kappa):
    """USL: X(N) = N / (1 + sigma*(N-1) + kappa*N*(N-1))"""
    return N / (1 + sigma * (N - 1) + kappa * N * (N - 1))

def n_max(sigma, kappa):
    """N onde throughput é máximo: N_max = sqrt((1-sigma)/kappa)"""
    if kappa <= 0:
        return float('inf')
    return np.sqrt((1 - sigma) / kappa)

def fit_usl(n_instances: list[int], throughputs: list[float]) -> tuple[float, float, float]:
    """
    Ajusta USL aos dados e retorna (sigma, kappa, R²).
    
    sigma: coeficiente de serialização (contenção)
    kappa: coeficiente de coerência (crosstalk)
    """
    n = np.array(n_instances, dtype=float)
    x = np.array(throughputs, dtype=float)
    
    # Normalizar pelo throughput de 1 instância
    x_normalized = x / x[0]
    
    # Ajuste com bounds físicos: sigma,kappa >= 0
    popt, pcov = curve_fit(
        usl_model, n, x_normalized,
        p0=[0.05, 0.01],
        bounds=([0, 0], [1, 1]),
        maxfev=10000
    )
    
    sigma, kappa = popt
    
    # R² do ajuste
    residuals = x_normalized - usl_model(n, sigma, kappa)
    ss_res = np.sum(residuals**2)
    ss_tot = np.sum((x_normalized - np.mean(x_normalized))**2)
    r2 = 1 - ss_res / ss_tot
    
    return sigma, kappa, r2

class CapacityPlanner:
    
    def __init__(self, 
                 n_instances: list[int],
                 throughputs_per_instance: list[float],
                 slo_p99_ms: float,
                 p99_at_1_instance_ms: float):
        """
        n_instances: lista de contagens de instâncias testadas
        throughputs_per_instance: throughput total (req/s) para cada contagem
        slo_p99_ms: SLO de P99 de latência
        p99_at_1_instance_ms: P99 medido com 1 instância na carga de benchmark
        """
        self.n = np.array(n_instances)
        self.x = np.array(throughputs_per_instance)
        self.slo_p99_ms = slo_p99_ms
        self.p99_baseline = p99_at_1_instance_ms
        
        # Ajustar USL
        self.sigma, self.kappa, self.r2 = fit_usl(n_instances, throughputs_per_instance)
        self.x_per_instance = self.x[0]  # throughput de uma instância
        
        print(f"USL ajustado: σ={self.sigma:.4f}, κ={self.kappa:.6f}, R²={self.r2:.4f}")
        print(f"N_max teórico: {n_max(self.sigma, self.kappa):.1f} instâncias")
        print(f"Classificação: ", end="")
        if self.sigma < 0.02 and self.kappa < 0.001:
            print("Quase linear (ótimo para escala horizontal)")
        elif self.sigma < 0.1 and self.kappa < 0.01:
            print("Boa escalabilidade (alguma contenção)")
        else:
            print("Escalabilidade limitada (considerar refatoração)")
    
    def predict_throughput(self, n: int) -> float:
        """Throughput previsto para n instâncias (req/s)"""
        normalized = usl_model(n, self.sigma, self.kappa)
        return normalized * self.x_per_instance
    
    def instances_for_slo(self, target_rps: float, utilization_cap: float = 0.70) -> int:
        """
        Número mínimo de instâncias para servir target_rps
        mantendo P99 dentro do SLO.
        
        utilization_cap: usar no máximo X% da capacidade (folga para picos)
        """
        for n in range(1, 1000):
            capacity = self.predict_throughput(n) * utilization_cap
            if capacity >= target_rps:
                return n
        return 1000  # sem solução no range
    
    def saturation_date(self, 
                        current_rps: float,
                        current_n: int,
                        growth_rate_monthly: float) -> datetime:
        """
        Data em que a arquitetura atual ficará saturada.
        
        growth_rate_monthly: crescimento mensal de tráfego (ex: 0.10 = 10% ao mês)
        """
        max_capacity = self.predict_throughput(current_n) * 0.70
        
        months = 0
        rps = current_rps
        while rps < max_capacity and months < 36:
            rps *= (1 + growth_rate_monthly)
            months += 1
        
        return datetime.now() + timedelta(days=months * 30)
    
    def cost_analysis(self, 
                      target_rps: float,
                      hourly_cost_per_instance: float) -> dict:
        """Análise de custo por número de instâncias"""
        instances = self.instances_for_slo(target_rps)
        monthly_cost = instances * hourly_cost_per_instance * 24 * 30
        
        return {
            "instances": instances,
            "monthly_cost_usd": monthly_cost,
            "cost_per_million_requests": monthly_cost / (target_rps * 3600 * 24 * 30 / 1_000_000),
        }
    
    def report(self, 
               current_rps: float,
               peak_rps: float,
               growth_monthly: float = 0.10,
               hourly_cost: float = 0.50):
        """Gera relatório completo de capacity planning"""
        
        print(f"\n{'='*60}")
        print(f"RELATÓRIO DE CAPACITY PLANNING")
        print(f"{'='*60}")
        print(f"\nCarga atual: {current_rps:,.0f} req/s")
        print(f"Carga pico prevista: {peak_rps:,.0f} req/s")
        print(f"Crescimento mensal: {growth_monthly:.0%}")
        print(f"SLO P99: {self.slo_p99_ms}ms")
        
        print(f"\n--- Instâncias necessárias ---")
        for rps, label in [(current_rps, "Carga atual"), 
                           (peak_rps, "Carga pico"),
                           (peak_rps * 1.5, "Carga pico × 1.5 (buffer)")]:
            n = self.instances_for_slo(rps)
            cost = n * hourly_cost * 24 * 30
            throughput = self.predict_throughput(n)
            print(f"  {label:<30} {n:>4} instâncias "
                  f"(${cost:,.0f}/mês, {throughput:,.0f} req/s)")
        
        print(f"\n--- Previsão de saturação ---")
        sat_n = self.instances_for_slo(peak_rps)
        sat_date = self.saturation_date(current_rps, sat_n, growth_monthly)
        print(f"  Com {sat_n} instâncias: saturação prevista em {sat_date.strftime('%Y-%m')}")
        
        next_n = sat_n * 2
        sat_date2 = self.saturation_date(current_rps, next_n, growth_monthly)
        print(f"  Com {next_n} instâncias: saturação prevista em {sat_date2.strftime('%Y-%m')}")

# ── Exemplo de uso ───────────────────────────────────────────────────────
if __name__ == "__main__":
    # Dados de benchmark: [N instâncias, throughput total em req/s]
    benchmark_data = [
        (1,  2_500),
        (2,  4_800),
        (4,  9_200),
        (8,  16_000),
        (16, 26_500),
        (32, 38_000),
    ]
    
    n_list = [d[0] for d in benchmark_data]
    x_list = [d[1] for d in benchmark_data]
    
    planner = CapacityPlanner(
        n_instances=n_list,
        throughputs_per_instance=x_list,
        slo_p99_ms=100,
        p99_at_1_instance_ms=25,
    )
    
    planner.report(
        current_rps=8_000,
        peak_rps=20_000,
        growth_monthly=0.08,   # 8% ao mês
        hourly_cost=0.25,      # $0.25/hora por instância (c5.large)
    )
```

### 3.2 Forecast de tráfego

```python
def forecast_traffic(
    historical_rps: list[tuple[datetime, float]],
    months_ahead: int = 6
) -> list[tuple[datetime, float, float, float]]:
    """
    Prevê tráfego futuro usando regressão linear no log-espaço (crescimento exponencial).
    Retorna: [(data, p50_forecast, p10_forecast, p90_forecast)]
    """
    import numpy as np
    from datetime import timedelta
    
    dates = [(d - historical_rps[0][0]).days for d, _ in historical_rps]
    values = np.log([rps for _, rps in historical_rps])
    
    # Regressão linear no log-espaço = crescimento exponencial
    coeffs = np.polyfit(dates, values, 1)
    daily_growth = np.exp(coeffs[0]) - 1
    
    print(f"Crescimento diário estimado: {daily_growth:.3%}")
    print(f"Crescimento mensal estimado: {(1+daily_growth)**30-1:.1%}")
    
    # Intervalo de confiança (bootstrap)
    residuals = values - np.polyval(coeffs, dates)
    sigma = np.std(residuals)
    
    forecasts = []
    last_date = historical_rps[-1][0]
    
    for m in range(1, months_ahead + 1):
        future_date = last_date + timedelta(days=m * 30)
        future_day = (future_date - historical_rps[0][0]).days
        
        log_forecast = np.polyval(coeffs, future_day)
        p50 = np.exp(log_forecast)
        p10 = np.exp(log_forecast - 1.28 * sigma)  # 10th percentile
        p90 = np.exp(log_forecast + 1.28 * sigma)  # 90th percentile
        
        forecasts.append((future_date, p50, p10, p90))
    
    return forecasts
```

### 3.3 Modelo de custo com elasticidade

```python
def optimize_scaling_strategy(
    planner: CapacityPlanner,
    peak_rps: float,
    off_peak_rps: float,
    peak_hours_per_day: float,
    spot_discount: float = 0.70,    # Spot instances: 70% desconto
    reserved_discount: float = 0.40, # Reserved: 40% desconto
    hourly_on_demand: float = 0.50
) -> dict:
    """Compara on-demand, reserved e spot para a estratégia de scaling"""
    
    peak_n = planner.instances_for_slo(peak_rps)
    off_peak_n = planner.instances_for_slo(off_peak_rps)
    base_n = off_peak_n  # sempre ligados
    burst_n = peak_n - off_peak_n  # só durante pico
    
    # On-demand: tudo sob demanda
    od_monthly = peak_n * hourly_on_demand * 24 * 30
    
    # Reserved base + on-demand burst:
    reserved_base_monthly = base_n * hourly_on_demand * (1 - reserved_discount) * 24 * 30
    od_burst_monthly = burst_n * hourly_on_demand * peak_hours_per_day * 30
    mixed_monthly = reserved_base_monthly + od_burst_monthly
    
    # Spot burst (interruptível):
    spot_burst_monthly = burst_n * hourly_on_demand * (1 - spot_discount) * peak_hours_per_day * 30
    spot_mixed_monthly = reserved_base_monthly + spot_burst_monthly
    
    print(f"\n--- Estratégia de custo ({peak_n} inst. pico, {off_peak_n} off-peak) ---")
    print(f"On-demand puro:       ${od_monthly:,.0f}/mês")
    print(f"Reserved base + OD:   ${mixed_monthly:,.0f}/mês (economia: ${od_monthly-mixed_monthly:,.0f})")
    print(f"Reserved base + Spot: ${spot_mixed_monthly:,.0f}/mês (economia: ${od_monthly-spot_mixed_monthly:,.0f})")
    
    return {
        "on_demand_monthly": od_monthly,
        "mixed_monthly": mixed_monthly,
        "spot_mixed_monthly": spot_mixed_monthly,
        "savings_mixed": od_monthly - mixed_monthly,
        "savings_spot": od_monthly - spot_mixed_monthly,
    }
```

---

## 4. Como Observar

### Coletar dados de throughput por instância

```bash
# Prometheus: throughput de cada pod
sum(rate(http_requests_total[5m])) by (pod)

# CPU por pod:
rate(container_cpu_usage_seconds_total[5m]) by (pod)

# Para benchmark de scaling: escalar N pods e medir throughput total
# para cada N (usando k6 constant-arrival-rate como load source)
for N in 1 2 4 8 16 32; do
    kubectl scale deployment myapp --replicas=$N
    sleep 60  # aguardar estabilizar
    
    # Coletar throughput nos últimos 30s
    THROUGHPUT=$(kubectl exec prometheus -- \
        promtool query instant \
        'sum(rate(http_requests_total[30s]))' | jq '.data.result[0].value[1]')
    
    echo "$N,$THROUGHPUT" >> scaling_data.csv
done
```

### Monitorar utilização de recursos

```bash
# Dashboard Grafana para capacity planning:
# Panel 1: Throughput atual vs capacidade máxima (USL previsto)
# Panel 2: CPU, memória, conexões DB por instância
# Panel 3: Projeção de tráfego futuro (30/60/90 dias)
# Panel 4: Custo atual vs custo previsto

# Query: % de utilização da capacidade máxima prevista
(sum(rate(http_requests_total[5m])) / $predicted_max_capacity) * 100
```

---

## 5. Como Medir Corretamente

### Armadilha: benchmark em condições não-representativas

```
Benchmarks de scaling devem simular:
  ✓ Mix real de endpoints (não só o mais rápido)
  ✓ Latência real de dependencies (DB, cache)
  ✓ Padrões de GC realistas (mesmo heap size que produção)
  ✓ Warm JIT (após ≥5 min de carga antes de medir)
  
Erros comuns:
  ✗ Benchmark com mock de DB (DB real tem latência e contenção)
  ✗ Benchmark com heap pequeno (GC mais frequente que produção)
  ✗ Benchmark sem warmup (JIT não atingiu steady state)
  ✗ Benchmark de endpoint trivial (não representa carga real)
```

### Armadilha: ignorar variação de carga intra-dia

```python
# Tráfego real tem picos e vales:
# 09:00-11:00: 100% de carga
# 14:00-16:00: 80% de carga
# 02:00-04:00: 20% de carga

# Capacity planning para o PICO, não para a média!
# Se usar a média, você fica subdimensionado nos picos.

# Extrair pico diário dos últimos 30 dias:
# max_over_time(sum(rate(http_requests_total[5m]))[30d:5m])
```

### Armadilha: R² alto não significa modelo válido

```
USL com R²=0.99 pode ainda dar previsão errada se:
  - Benchmark foi feito em hardware diferente de produção
  - Benchmark não incluiu trabalho de GC real
  - Benchmark não incluiu latência real de dependencies

Validar modelo com dados out-of-sample:
  Treinar USL com N=1,2,4,8 → prever N=16 → comparar com N=16 real
  Erro < 10%: modelo confiável
  Erro > 20%: modelo precisa de recalibração
```

---

## 6. Tuning & Decisões

### Planejamento de capacity em 3 horizontes

```
Horizonte 1: 30 dias (operacional)
  - Automatizado por autoscaler (HPA no K8s)
  - Reagir a picos em < 5 minutos
  - Baseado em métricas de CPU/memória/request queue

Horizonte 2: 90 dias (tático)
  - Decisão de instance type (upgrade de c5.large para c5.2xlarge?)
  - Reservas de instância
  - Baseado em modelo USL com dados reais

Horizonte 3: 1 ano (estratégico)
  - Decisão de arquitetura (monolito vs microsserviços)
  - Data de necessidade de refatoração por limitações de USL
  - Budget anual de infraestrutura
```

### Quando o modelo USL diz para parar de escalar horizontalmente

```
Se κ > 0.01 (coerência alta):
  N_max ≈ 10-30 instâncias
  Scaling além disso: throughput cai
  Causa: shared state com lock ou comunicação O(N²) entre instâncias

Ação necessária:
  1. Identificar shared state (DB lock, cache compartilhado, session affinity)
  2. Eliminar ou particionar o estado compartilhado
  3. Refatorar para reduzir κ antes de continuar escalando
  
Exemplo: κ=0.02 → N_max=7 instâncias
  Identificado: todas as instâncias consultam tabela de configuração global
  Fix: cache local de configuração (read-through, TTL 60s)
  Novo κ=0.001 → N_max=31 instâncias
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Escalar por CPU threshold fixo

```
"Escalar quando CPU > 70%" ignora:
  - Sistemas com CPU baixa mas I/O saturado (banco, rede)
  - Sistemas com CPU alta mas throughput ainda crescente
  - GC pressure que aumenta CPU artificialmente durante compactação

Melhor: escalar por request queue depth ou P99 de latência
  → Representa diretamente o impacto no usuário
```

### Anti-pattern 2: Não modelar o dependency gargalo

```
Você tem 20 pods da API. Cada pod tem 20 conexões ao banco.
400 conexões simultâneas ao DB. Max do DB: 300 conexões.

O gargalo não é a API — é o banco!
Adicionar mais pods piora a situação (mais conexões tentando entrar).

Capacity planning deve incluir TODAS as dependencies:
  - DB: max_connections, QPS, latência
  - Cache: hit rate, bandwidth
  - Message queue: producer rate vs consumer rate
  - Downstream APIs: seus próprios limites
```

### Anti-pattern 3: Ignorar o custo de cold start em autoscaling

```
HPA escala pods em resposta a carga. Mas:
  - Pod leva 30-60s para iniciar (JVM startup)
  - JIT leva 2-5 minutos para warming
  
Durante esse período, os pods "prontos" mas frios servem
requests mais lentamente → P99 dispara durante scaling events.

Fix:
  - Usar CDS/AppCDS para reduzir warmup (Módulo 3.8.1)
  - Pre-warm pool de pods (manter N+extra além do necessário)
  - Usar KEDA com scale-up preditivo baseado em padrão de carga histórico
```

---

## 8. War Stories

### "Provisionamos 5× mais instâncias que necessário"

Time de e-commerce provisionou 100 pods para Black Friday baseado em "a produção tem 20 pods e queremos 5× de margem". Custo: $50K/dia em AWS.

Com modelo USL (κ=0.003, σ=0.04):
```python
planner.instances_for_slo(peak_rps=50_000)
# → 28 instâncias (70% utilization cap)
```

A análise mostrou que a aplicação escalava quase linearmente. Com 28 instâncias e autoscaling até 40, o sistema teria suportado o pico com P99 < SLO. Custo real necessário: ~$14K/dia. Sobreprovisionamento custou $36K extras por dia.

### "Saturação prevista 4 meses antes do evento"

Time de análise de dados viu throughput crescendo 12% ao mês. Com modelo USL (κ=0.015, N_max≈26), a saturação estava prevista para a semana do relatório anual da empresa — evento imprevisível mas padrão histórico.

O modelo previu a saturação para Novembro, o evento era em Dezembro. O time refatorou a comunicação entre instâncias (eliminar broadcast de estado, cache read-through), reduzindo κ para 0.003 e N_max para >100.

O refactoring levou 6 semanas — tempo que existia apenas porque o modelo detectou o problema com 4 meses de antecedência, não 4 semanas.

---

## 9. Lab Prático

```python
#!/usr/bin/env python3
"""
Lab: Capacity Planning com dados sintéticos de scaling benchmark
Simula um sistema com escalabilidade limitada por κ (contenção de coerência)

Requer: pip install numpy scipy matplotlib
Run:    python capacity_planning_lab.py
"""
import numpy as np
from scipy.optimize import curve_fit
import sys

def usl_model(N, sigma, kappa):
    return N / (1 + sigma * (N - 1) + kappa * N * (N - 1))

def simulate_scaling_benchmark(
    sigma: float, kappa: float,
    noise_pct: float = 0.03
) -> list[tuple[int, float]]:
    """Simula benchmark de scaling com ruído realista"""
    data = []
    x1 = 1000  # throughput baseline de 1 instância
    for N in [1, 2, 4, 8, 16, 32, 64]:
        x = x1 * usl_model(N, sigma, kappa)
        x *= (1 + np.random.normal(0, noise_pct))  # ruído de medição
        data.append((N, max(x, 10)))
    return data

def main():
    np.random.seed(42)
    
    print("=== Capacity Planning Lab ===\n")
    
    # Cenário 1: Sistema bem escalável (κ baixo)
    print("Cenário 1: API REST stateless (σ=0.03, κ=0.001)")
    data1 = simulate_scaling_benchmark(sigma=0.03, kappa=0.001)
    analyze_scenario(data1, current_rps=8000, peak_rps=25000, 
                     label="API REST")
    
    print()
    
    # Cenário 2: Sistema com broadcast de estado (κ alto)
    print("Cenário 2: Cluster com gossip protocol (σ=0.02, κ=0.015)")
    data2 = simulate_scaling_benchmark(sigma=0.02, kappa=0.015)
    analyze_scenario(data2, current_rps=8000, peak_rps=25000,
                     label="Cluster gossip")
    
    print()
    
    # Cenário 3: Sistema com lock global (σ alto)
    print("Cenário 3: Serviço com lock global (σ=0.15, κ=0.001)")
    data3 = simulate_scaling_benchmark(sigma=0.15, kappa=0.001)
    analyze_scenario(data3, current_rps=8000, peak_rps=25000,
                     label="Lock global")

def analyze_scenario(data, current_rps, peak_rps, label):
    n = np.array([d[0] for d in data], dtype=float)
    x = np.array([d[1] for d in data], dtype=float)
    x_normalized = x / x[0]
    
    popt, _ = curve_fit(usl_model, n, x_normalized, p0=[0.05, 0.01],
                         bounds=([0,0], [1,1]))
    sigma, kappa = popt
    
    r2 = 1 - np.sum((x_normalized - usl_model(n, sigma, kappa))**2) / \
             np.sum((x_normalized - np.mean(x_normalized))**2)
    
    n_max = np.sqrt((1-sigma)/kappa) if kappa > 0 else float('inf')
    
    print(f"  σ={sigma:.4f}, κ={kappa:.5f}, R²={r2:.4f}")
    print(f"  N_max teórico: {n_max:.1f}")
    
    # Quantas instâncias para pico?
    x1 = x[0]  # throughput de 1 instância
    
    for rps_target, label_target in [(current_rps, "carga atual"), (peak_rps, "carga pico")]:
        for n_test in range(1, 200):
            predicted = x1 * usl_model(n_test, sigma, kappa) * 0.70
            if predicted >= rps_target:
                print(f"  Para {rps_target:,} req/s ({label_target}): {n_test} instâncias")
                break
        else:
            print(f"  Para {rps_target:,} req/s ({label_target}): IMPOSSÍVEL com este σ/κ!")
    
    print()
    print("  N | Throughput | vs Linear | Eficiência")
    print("  " + "-"*40)
    for n_test in [1, 2, 4, 8, 16, 32]:
        predicted = x1 * usl_model(n_test, sigma, kappa)
        linear = x1 * n_test
        efficiency = predicted / linear * 100
        print(f"  {n_test:2d} | {predicted:9,.0f} | {predicted/linear:9.2f}× | {efficiency:.1f}%")

if __name__ == "__main__":
    main()
```

**Experimentos:**
1. Execute e compare os 3 cenários — observe como κ alto destrói a escalabilidade
2. Para o Cenário 2 (gossip), calcule quando a arquitetura satura com crescimento de 10%/mês
3. Simule o refactoring: reduza κ de 0.015 para 0.002 e recalcule o N necessário para peak_rps

---

## 10. Leitura Canônica

- **Neil Gunther** — "Guerrilla Capacity Planning" — livro texto do USL
- **Brendan Gregg** — "Systems Performance" Cap. 2 (Metodologia) — framework USE e RED
- **Baron Schwartz** — "Forecasting Capacity" (Percona) — aplicação prática com dados MySQL
- **USENIX ATC** — papers de capacity planning de Google, Facebook, Netflix — estado da arte
- **AWS Well-Architected Framework** — pillar de Performance Efficiency — perspectiva de Cloud

---

## 11. Auto-Avaliação

1. O que κ (kappa) representa no modelo USL e qual é o tipo de problema de sistema que gera κ alto?
2. Por que fazer capacity planning para a carga média é errado? Que métrica deve ser usada?
3. Você mede N=1: 1000 req/s; N=8: 6000 req/s. O que esse dado já sugere sobre σ e κ antes de ajustar o modelo?
4. O que acontece ao throughput de um sistema com κ=0.02 quando você passa de N=16 para N=32 instâncias?
5. Seu time de produto prevê crescimento de 20% ao mês. Você tem hoje 50% de utilização da capacidade máxima. Em quantos meses você satura?

<details>
<summary>Gabarito</summary>

1. κ (kappa) é o coeficiente de coerência — representa o custo de manter consistência entre N instâncias. Sistemas com κ alto têm algum mecanismo que exige comunicação entre todas as instâncias: broadcast de estado (gossip), invalidação de cache distribuído, eleição de líder, locks globais, sessions não-particionadas. κ cresce com o número de pares de instâncias que se comunicam (O(N²)).

2. Capacity planning para a média faz o sistema ficar subdimensionado durante os picos (onde os SLOs importam). A carga a ser usada é o **pico esperado com margem de segurança** — tipicamente o P95 ou P99 da distribuição de carga intra-dia nos últimos 30 dias, mais um buffer de 30-50% para variações imprevisíveis.

3. Se N=1 → 1000 req/s e N=8 → 6000 req/s, a eficiência de scaling é 6000/(8×1000) = 75%. O speedup linear seria 8.0, mas temos 6.0 — 25% de overhead. Isso sugere σ significativo (serialização) mas κ provavelmente baixo (se fosse alto, a queda seria mais acentuada). σ ≈ (N - X_normalized)/X_normalized onde X_normalized = 6.0 → σ ≈ (8-6)/6/(8-1) ≈ 0.05 aproximado.

4. N_max com κ=0.02: N_max = sqrt((1-σ)/κ) ≈ sqrt(0.98/0.02) ≈ 7. Isso significa que o throughput máximo ocorre em ~7 instâncias. Passar de 16 para 32 instâncias resulta em throughput **menor** — o overhead de coerência supera o ganho de adicionar workers. O sistema entra em "super-escalonamento reverso". Adicionar mais instâncias piora o throughput!

5. Você tem 50% de utilização = pode crescer 2× antes de saturar. Com crescimento de 20%/mês: (1.20)^n = 2.0 → n = log(2)/log(1.20) = 0.693/0.182 ≈ 3.8 meses. Em aproximadamente 4 meses você atinge a saturação. Na prática, com safety margin de 70% de utilização máxima (provisione antes de atingir 70%), o gatilho é em 70% do máximo — não 100%: (1.20)^n = 70%/50% = 1.40 → n = log(1.40)/log(1.20) = 0.336/0.182 ≈ 1.85 meses (~2 meses). Com a margem de segurança, a janela para agir é muito menor — praticamente imediata.

</details>
