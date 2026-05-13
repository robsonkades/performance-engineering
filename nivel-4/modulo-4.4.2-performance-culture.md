# Módulo 4.4.2 — Performance Culture: Construindo uma Disciplina de Performance Engineering

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Diagnosticar o nível de maturidade de performance de uma organização e criar um roadmap de evolução
- Estabelecer SLOs como contrato de confiança entre engenharia e produto
- Implementar o ciclo de performance contínua: baseline → regression → optimization → repeat
- Construir um programa de performance champions que distribui expertise
- Criar ferramentas e automações que tornam a performance o caminho de menor resistência

**Pré-requisitos:** Módulos 4.1.2 (SLO Engineering), 4.4.1 (Performance Review)

---

## 2. Modelo de Maturidade de Performance

### Os cinco níveis

```
Nível 1 — REATIVO
  Sintoma: performance é medida apenas quando usuários reclamam
  Processo: incidente → firefight → hotfix → esquece
  SLO: não existem
  Ferramentas: apenas logs de aplicação
  
Nível 2 — CONSCIENTE
  Sintoma: métricas básicas existem mas não guiam decisões
  Processo: dashboards de CPU/memória, alertas em 95%
  SLO: definidos mas não monitorados continuamente
  Ferramentas: Prometheus, Grafana básico
  
Nível 3 — PROATIVO
  Sintoma: regressões são detectadas antes de chegarem à produção
  Processo: load testing em staging, revisões de SLO mensais
  SLO: monitorados com burn rate, alertas de dois níveis
  Ferramentas: k6, JMH em CI, tracing básico
  
Nível 4 — PREVENTIVO
  Sintoma: performance é considerada em design, não apenas em implementação
  Processo: performance review em PRs, capacity planning trimestral
  SLO: compostos (end-to-end), com error budgets ativos
  Ferramentas: continuous profiling, tail-based tracing, JFR em produção
  
Nível 5 — SISTÊMICO
  Sintoma: performance como vantagem competitiva mensurável
  Processo: chaos engineering de performance, benchmarks públicos
  SLO: derivados de impacto de negócio (churn, conversão)
  Ferramentas: custom observability stack, ML para anomaly detection
```

### Assessment de maturidade

```python
# maturity_assessment.py — questionário de diagnóstico

from dataclasses import dataclass
from typing import List, Dict

@dataclass
class MaturityQuestion:
    dimension: str
    question: str
    scores: Dict[str, int]  # resposta → score (0-4)

ASSESSMENT = [
    MaturityQuestion(
        dimension="Medição",
        question="Como você sabe quando o sistema está lento?",
        scores={
            "Usuários reclamam ou abrem tickets": 0,
            "Alertas de CPU/memória disparam": 1,
            "SLO de latência é monitorado com alertas": 2,
            "SLO e error budget com burn rate são monitorados": 3,
            "Projeção antecipada de degradação com ML/tendências": 4,
        }
    ),
    MaturityQuestion(
        dimension="Processo",
        question="O que acontece quando um deploy causa regressão de P99?",
        scores={
            "Descobrimos com usuários reclamando": 0,
            "Alert de erro rate dispara em ~5 minutos": 1,
            "Load test em staging captura antes de produção": 2,
            "Regression gate em CI bloqueia o merge": 3,
            "Canary deployment com rollback automático baseado em SLO": 4,
        }
    ),
    MaturityQuestion(
        dimension="Cultura",
        question="Como a equipe trata performance em code review?",
        scores={
            "Não é considerada explicitamente": 0,
            "Ocasionalmente alguém comenta": 1,
            "Checklist informal existe": 2,
            "Checklist formal com separação hot/cold path": 3,
            "Static analysis automatizado + review humano apenas para arquitetura": 4,
        }
    ),
    MaturityQuestion(
        dimension="Capacidade",
        question="Como você sabe quando precisar adicionar mais capacidade?",
        scores={
            "Quando o sistema fica down": 0,
            "Quando CPU ultrapassa 80%": 1,
            "Monitoramento de headroom com alertas": 2,
            "Capacity planning quantitativo com projeção de 30 dias": 3,
            "Sistema autoescala + capacity review trimestral com USL/Little's Law": 4,
        }
    ),
    MaturityQuestion(
        dimension="Conhecimento",
        question="Quem na equipe sabe diagnosticar um problema de GC pausa alta?",
        scores={
            "Ninguém": 0,
            "1 pessoa (ponto único de falha)": 1,
            "2-3 pessoas (conhecimento concentrado)": 2,
            "Maioria da equipe consegue diagnóstico básico": 3,
            "Todos conseguem diagnóstico + documentação de runbooks": 4,
        }
    ),
]

def assess(responses: List[str]) -> Dict:
    total = 0
    by_dimension = {}
    
    for q, response in zip(ASSESSMENT, responses):
        score = q.scores.get(response, 0)
        total += score
        by_dimension[q.dimension] = {"score": score, "max": 4, "response": response}
    
    max_total = len(ASSESSMENT) * 4
    level = (total * 5) // max_total  # 0-5
    
    weakest = min(by_dimension.items(), key=lambda x: x[1]["score"])
    
    return {
        "total_score": total,
        "max_score": max_total,
        "maturity_level": min(level + 1, 5),
        "by_dimension": by_dimension,
        "weakest_dimension": weakest[0],
        "next_action": get_next_action(weakest[0], weakest[1]["score"]),
    }

def get_next_action(dimension: str, score: int) -> str:
    actions = {
        ("Medição", 0): "Configurar SLO de P99 latência com alerta básico",
        ("Medição", 1): "Implementar error budget e burn rate",
        ("Medição", 2): "Adicionar exemplars para correlação métrica-trace",
        ("Processo", 0): "Criar load test básico para os 3 endpoints críticos",
        ("Processo", 1): "Adicionar regression check em CI com threshold de P99",
        ("Processo", 2): "Implementar canary deployment com rollback automático",
        ("Cultura", 0): "Criar checklist mínimo de performance para PRs",
        ("Cultura", 1): "Treinamento de 2h sobre hot path analysis para a equipe",
        ("Cultura", 2): "Implementar SpotBugs no CI para análise automatizada",
        ("Capacidade", 0): "Implementar alertas de headroom de CPU e thread pool",
        ("Capacidade", 1): "Criar capacity plan básico com projeção de 30 dias",
        ("Capacidade", 2): "Implementar HPA com métricas customizadas (RPS/latência)",
        ("Conhecimento", 0): "Workshop de JFR e GC logging para a equipe",
        ("Conhecimento", 1): "Criar runbooks de diagnóstico para os 5 problemas mais comuns",
        ("Conhecimento", 2): "Programa de performance champions (1 por squad)",
    }
    return actions.get((dimension, score), "Continuar evoluindo — próximo nível requer práticas avançadas")
```

---

## 3. Estabelecendo SLOs como Contrato de Confiança

### O processo de definição colaborativa de SLO

```python
# slo_workshop.py — facilitador de workshop de definição de SLO

"""
Workshop de SLO — agenda para 2 horas

Participantes necessários:
  - Engineering Manager
  - Tech Lead (ou Staff Engineer)
  - Product Manager
  - SRE / Platform Engineer (opcional)

Materiais:
  - Dados históricos de latência dos últimos 90 dias
  - Dados de satisfação do usuário (CSAT, NPS, churn correlacionado)
  - Lista dos 5-10 endpoints/jornadas mais críticas

Agenda:

1. (20min) O que é um SLI? O que medimos hoje?
   - Mostrar dados históricos de latência
   - Discussão: isso reflete o que o usuário sente?

2. (30min) Identificar as jornadas que importam
   - Listar: checkout, login, busca, página de produto...
   - Priorizar por: frequência × criticidade de negócio
   - Resultado: top 3-5 jornadas para ter SLO

3. (30min) Definir targets
   - Para cada jornada: qual latência é "boa" para o usuário?
   - Referência: dados históricos + benchmarks de concorrência
   - Regra: começar conservador (90% → 95% → 99%)
   - Output: SLO draft por jornada

4. (20min) Definir consequências do error budget
   - O que fazemos quando o budget está:
     - > 50% consumido: ok, normal
     - > 80% consumido: priorizar estabilidade sobre features
     - Esgotado: freeze de features, foco em reliability
   - Documentar esse contrato explicitamente

5. (20min) Review e aprovação
   - Validar que o SLO é atingível (olhar histórico)
   - Definir data de primeira revisão (30 dias)
   - Publicar para a organização
"""

def generate_slo_document(
    service: str,
    journeys: list,
    error_budget_policy: dict,
    owner_team: str,
    review_date: str,
) -> str:
    """Gera documento de SLO a partir do workshop."""
    
    journey_table = "\n".join(
        f"| {j['name']} | {j['sli']} | {j['target']} | {j['window']} dias |"
        for j in journeys
    )
    
    return f"""# SLO Document: {service}

**Equipe responsável:** {owner_team}
**Data de criação:** {__import__('datetime').date.today()}
**Próxima revisão:** {review_date}

---

## Jornadas e SLOs

| Jornada | SLI | Target | Janela |
|---------|-----|--------|--------|
{journey_table}

---

## Política de Error Budget

**Budget > 50% disponível:**
{error_budget_policy.get('abundant', 'Operação normal. Deploys e features habilitados.')}

**Budget entre 20-50% disponível:**
{error_budget_policy.get('cautious', 'Priorizar testes e deploys controlados (canary).')}

**Budget < 20% disponível:**
{error_budget_policy.get('restricted', 'Suspender features não-críticas. Foco em estabilidade.')}

**Budget esgotado:**
{error_budget_policy.get('exhausted', 'Freeze de deploys. Postmortem obrigatório. Aprovação de VP para qualquer mudança.')}

---

## Compromissos

- Engineering: monitorar burn rate diariamente, alertar quando > 6x
- Product: respeitar a política de error budget
- Leadership: não pressionar por features quando budget < 20%
- Todos: revisar SLO mensalmente com dados reais

---

*Este documento é revisado mensalmente e atualizado baseado em dados observados.*
"""
```

---

## 4. O Ciclo de Performance Contínua

```
    ┌─────────────────────────────────────────┐
    │                                         │
    ▼                                         │
BASELINE (medir estado atual)                 │
  - JFR em produção por 1 semana              │
  - P50/P95/P99 por endpoint                  │
  - CPU e GC overhead                         │
  - Profiling de alocações                    │
    │                                         │
    ▼                                         │
DETECT (detectar regressões)                  │
  - Regression gate em CI (JMH comparison)    │
  - SLO burn rate alert (Prometheus)          │
  - Canary analysis (antes de 100% rollout)   │
    │                                         │
    ▼                                         │
DIAGNOSE (quando regressão é detectada)       │
  - Correlacionar trace + métrica + GC log    │
  - Identificar commit que causou (git bisect)│
  - Isolar componente via profiling           │
    │                                         │
    ▼                                         │
OPTIMIZE (corrigir)                           │
  - Mudança mínima com máximo impacto         │
  - Benchmark JMH antes/depois                │
  - Load test em staging                      │
  - Deploy com monitoramento aumentado        │
    │                                         │
    └─────────────────────────────────────────┘
         (repetir a cada sprint/trimestre)
```

### Implementando o ciclo automatizado

```yaml
# performance-pipeline.yml — pipeline CI/CD que implementa o ciclo

stages:
  - lint
  - test
  - performance-baseline     # nova stage
  - staging-load-test        # nova stage
  - canary-deploy            # nova stage
  - production
  - performance-postcheck    # nova stage

performance-baseline:
  stage: performance-baseline
  script:
    # 1. Rodar JMH benchmarks e comparar com baseline salvo
    - mvn test -Dtest="*Benchmark*" -Djmh.fork=1 -Djmh.rf=json -Djmh.rff=results.json
    
    # 2. Comparar com baseline do main branch
    - |
      python3 << 'EOF'
      import json, sys
      
      with open('results.json') as f:
          current = {r['benchmark']: r['primaryMetric']['score'] for r in json.load(f)}
      
      # Download baseline from artifact storage
      import urllib.request
      baseline_url = "https://ci.company.com/artifacts/main/jmh-baseline.json"
      try:
          with urllib.request.urlopen(baseline_url) as resp:
              baseline = {r['benchmark']: r['primaryMetric']['score'] for r in json.load(resp)}
      except:
          baseline = {}  # Sem baseline ainda — primeira run
      
      regressions = []
      for name, score in current.items():
          if name in baseline:
              base_score = baseline[name]
              change_pct = (score - base_score) / base_score * 100
              if change_pct < -10:  # regressão > 10%
                  regressions.append(f"{name}: {change_pct:.1f}% (era {base_score:.0f}, agora {score:.0f})")
      
      if regressions:
          print("❌ REGRESSION DETECTED:")
          for r in regressions:
              print(f"  {r}")
          sys.exit(1)
      else:
          print("✅ No performance regressions detected")
      EOF
  
  artifacts:
    paths:
      - results.json
    expire_in: 30 days

staging-load-test:
  stage: staging-load-test
  script:
    - k6 run --out influxdb=http://influxdb:8086/k6 load-test.js
    - python3 scripts/check_slo_compliance.py --results k6-results.json --slo-target 0.999

canary-analysis:
  stage: canary-deploy
  script:
    # Analisa métricas do canary vs baseline por 10 minutos
    - kubectl set image deployment/checkout-service app=$NEW_IMAGE --record
    - python3 scripts/canary_analysis.py --duration 10m --threshold 5%
```

---

## 5. Programa de Performance Champions

### O papel do Performance Champion

Cada squad deve ter um Performance Champion — não é cargo, é responsabilidade rotativa:

```
Responsabilidades do Champion (1-2h/semana):
  ✓ Revisar PRs com perspectiva de performance
  ✓ Participar de revisões mensais de SLO
  ✓ Atualizar runbooks de diagnóstico
  ✓ Compartilhar learnings no canal de performance
  ✗ Não é responsável por todo o trabalho de performance da squad
  ✗ Não é o único que pode diagnosticar problemas

Rotação recomendada: a cada 6 meses
Benefícios:
  - Dissemina conhecimento
  - Evita dependência de uma pessoa
  - Todos ficam com a perspectiva de performance
```

### Estrutura de onboarding do champion

```markdown
# Performance Champion Onboarding (4 semanas)

## Semana 1: Ferramentas
- [ ] Configurar async-profiler no ambiente de dev
- [ ] Acesso ao Grafana com dashboards de SLO
- [ ] Acesso ao Jaeger/Tempo para trace analysis
- [ ] Rodar JFR no serviço da squad por 1 hora e ler o relatório

## Semana 2: Processo
- [ ] Participar de 1 code review com foco de performance com o champion anterior
- [ ] Ler todos os postmortems de performance dos últimos 6 meses
- [ ] Executar o load test da squad e entender os resultados
- [ ] Revisar os SLOs atuais e validar que fazem sentido

## Semana 3: Diagnóstico
- [ ] Shadow: acompanhar 1 diagnóstico de performance real (ou simulado)
- [ ] Executar: diagnosticar 1 problema de performance (pré-identificado)
- [ ] Documentar: atualizar 1 runbook com aprendizados

## Semana 4: Autonomia
- [ ] Conduzir a revisão mensal de SLO de forma independente
- [ ] Fazer 1 code review de performance de forma independente
- [ ] Apresentar 1 finding de performance para a squad (5 minutos)
```

---

## 6. Tornando Performance o Caminho de Menor Resistência

### Padrão: templates de PR que incluem performance

```markdown
<!-- .github/pull_request_template.md -->

## Descrição
<!-- O que esta mudança faz? -->

## Performance Impact
<!-- OBRIGATÓRIO para mudanças em hot paths -->

**Este código é executado em hot path?** (> 1000x/segundo)
- [ ] Sim → preencher abaixo
- [ ] Não → justificar por que não é hot path

**Se hot path:**
- Impacto esperado em alocações: ___
- Impacto esperado em latência P99: ___
- Benchmark JMH incluído: [ ] Sim [ ] Não (justificar)

**SLOs afetados:**
- [ ] Sem impacto em SLOs
- [ ] Impacto positivo esperado em ___
- [ ] Impacto incerto — monitorar após deploy
```

### Padrão: dashboards de performance pré-configurados

```yaml
# grafana-provisioning/dashboards/performance-overview.json
# Dashboard padrão que toda squad herda automaticamente

panels:
  - title: "SLO Status"
    type: "stat"
    query: "slo_compliance_rate{service='$service'}"
    thresholds:
      - value: 0.999
        color: "green"
      - value: 0.990
        color: "yellow"
      - value: 0
        color: "red"
  
  - title: "P99 Latency (últimas 24h)"
    type: "timeseries"
    queries:
      - "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{service='$service'}[5m]))"
    thresholds:
      - value: "slo_p99_target"
        color: "red"
  
  - title: "Error Budget Burn Rate"
    type: "gauge"
    query: "error_budget_burn_rate{service='$service'}"
    min: 0
    max: 15
    thresholds:
      - value: 1
        color: "green"
      - value: 6
        color: "yellow"
      - value: 14.4
        color: "red"
```

---

## 7. Métricas de Cultura de Performance

Como saber se a cultura está funcionando:

```python
# culture_metrics.py — métricas para avaliar a saúde da cultura de performance

def calculate_culture_metrics(data: dict) -> dict:
    """
    data contém:
      - incidents_with_performance_root_cause: incidentes de performance no mês
      - total_incidents: total de incidentes no mês
      - mean_time_to_detect_performance_regression_hours: MTTD de regressões
      - mean_time_to_mitigate_hours: MTTM
      - performance_prs_reviewed_pct: % de PRs com review de performance
      - slo_compliance_days: dias com SLO cumprido no mês
      - total_days: dias no mês
      - jmh_coverage_pct: % de hot paths com benchmark JMH
    """
    
    metrics = {}
    
    # 1. Taxa de incidentes de performance (meta: < 10%)
    perf_incident_rate = (
        data['incidents_with_performance_root_cause'] / 
        max(data['total_incidents'], 1)
    )
    metrics['performance_incident_rate'] = {
        'value': perf_incident_rate,
        'target': 0.10,
        'status': 'green' if perf_incident_rate < 0.10 else 'yellow' if perf_incident_rate < 0.20 else 'red'
    }
    
    # 2. MTTD de regressões (meta: < 1 hora)
    metrics['mttd_hours'] = {
        'value': data['mean_time_to_detect_performance_regression_hours'],
        'target': 1.0,
        'status': 'green' if data['mean_time_to_detect_performance_regression_hours'] < 1 else 'red'
    }
    
    # 3. Cobertura de reviews de performance (meta: > 80% dos PRs)
    metrics['pr_review_coverage'] = {
        'value': data['performance_prs_reviewed_pct'],
        'target': 0.80,
        'status': 'green' if data['performance_prs_reviewed_pct'] > 0.80 else 'yellow'
    }
    
    # 4. SLO compliance (meta: > 99.9%)
    slo_compliance = data['slo_compliance_days'] / data['total_days']
    metrics['slo_compliance'] = {
        'value': slo_compliance,
        'target': 0.999,
        'status': 'green' if slo_compliance >= 0.999 else 'red'
    }
    
    # 5. Cobertura de benchmarks JMH (meta: > 70% dos hot paths)
    metrics['jmh_coverage'] = {
        'value': data['jmh_coverage_pct'],
        'target': 0.70,
        'status': 'green' if data['jmh_coverage_pct'] > 0.70 else 'yellow'
    }
    
    # Score geral de maturidade de cultura (0-100)
    green_count = sum(1 for m in metrics.values() if m['status'] == 'green')
    culture_score = green_count / len(metrics) * 100
    
    return {
        'metrics': metrics,
        'culture_score': culture_score,
        'summary': f"Cultura de performance: {culture_score:.0f}/100 ({'boa' if culture_score >= 70 else 'em desenvolvimento'})"
    }
```

---

## 8. Erros Comuns na Construção de Cultura

### 1. Performance como gatekeeping em vez de enablement

**Problema:** Time de performance bloqueia deploys com justificativas técnicas longas sem soluções práticas. Engenharia passa a ver performance como obstáculo.

**Solução:** Cada blocker de performance deve vir acompanhado de uma sugestão concreta de correção. O papel do expert é habilitar, não bloquear.

### 2. SLOs como punição em vez de ferramenta

**Problema:** Manager usa violações de SLO para avaliar negativamente engenheiros. Times começam a inflar SLOs para garantir cumprimento fácil.

**Solução:** SLOs são sobre o usuário, não sobre o engenheiro. Violações são oportunidades de aprendizado, não de punição.

### 3. Otimização sem medição (culto de performance)

**Problema:** Time está convicto de que X é um gargalo e passa 2 semanas otimizando — sem medir antes ou depois.

**Solução:** Regra inviolável: medir antes, medir depois. Qualquer mudança de performance deve ter benchmark antes/depois.

### 4. Cultura concentrada em uma pessoa

**Problema:** Apenas o Staff Engineer entende performance. Quando sai: todo o conhecimento vai junto.

**Solução:** Programa de champions + documentação de runbooks + revisões de postmortem abertas para a equipe.

---

## 9. Conexões com Outros Módulos

- **4.1.2 (SLO Engineering):** SLOs são o backbone da cultura de performance
- **4.4.1 (Performance Review):** Processo de review é uma prática cultural
- **4.4.3 (Incident Management):** Postmortems alimentam a cultura com aprendizados

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Maturidade de performance tem 5 níveis — identificar onde a organização está antes de prescever soluções
- SLOs são contratos de confiança entre engenharia e produto — definidos em conjunto, revisados com dados
- O ciclo contínuo baseline → detect → diagnose → optimize previne acúmulo de débito de performance
- Champions distribuem conhecimento e evitam dependência de um único especialista
- Cultura boa é medida em: MTTD de regressões, taxa de incidentes de performance, cobertura de reviews

**Próximo módulo:** 4.4.3 — Incident Management: Postmortem e Root Cause de Incidentes de Performance cobrirá como conduzir investigações eficazes e extrair aprendizados duradouros de incidentes.
