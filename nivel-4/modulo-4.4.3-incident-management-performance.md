# Módulo 4.4.3 — Incident Management: Postmortem e Root Cause de Incidentes de Performance

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Conduzir uma investigação de incidente de performance usando o método dos 5 Porquês adaptado a sistemas distribuídos
- Estruturar um postmortem blameless que gera aprendizados duradouros
- Correlacionar trace, métricas e GC logs para identificar a causa raiz em minutos, não horas
- Definir action items de postmortem com critérios de aceitação mensuráveis
- Construir um runbook de primeiro atendimento para os incidentes de performance mais frequentes

**Pré-requisitos:** Módulos 4.2.1 (tracing), 4.4.1 (performance review), 4.4.2 (culture)

---

## 2. Taxonomia de Incidentes de Performance

### Classificação por causa raiz

Antes de investigar, classifique o incidente para focar o diagnóstico:

```python
from enum import Enum
from dataclasses import dataclass
from typing import List, Optional

class IncidentCategory(Enum):
    GC_PAUSA      = "GC Pause / Memory Pressure"
    THREAD_STARV  = "Thread Starvation / Pool Exhaustion"  
    DB_CONTENTION = "Database Contention / N+1 / Slow Query"
    EXTERNAL_DEP  = "External Dependency Degradation"
    TRAFFIC_SPIKE = "Traffic Spike / Capacity Exceeded"
    CONFIG_CHANGE = "Configuration / Deploy Change"
    DATA_GROWTH   = "Data Volume Growth (without index update)"
    CACHE_FAILURE = "Cache Failure / Stampede"
    NETWORK_IO    = "Network / I/O Saturation"
    UNKNOWN       = "Unknown - requires investigation"

@dataclass
class IncidentSignal:
    metric: str
    observation: str
    suggests: List[IncidentCategory]

DIAGNOSTIC_SIGNALS = [
    IncidentSignal(
        "GC pause duration P99",
        "> 500ms",
        [IncidentCategory.GC_PAUSA]
    ),
    IncidentSignal(
        "Thread pool queue depth",
        "> 0 por > 30 segundos",
        [IncidentCategory.THREAD_STARV, IncidentCategory.DB_CONTENTION]
    ),
    IncidentSignal(
        "DB connection pool awaiting threads",
        "> 0",
        [IncidentCategory.DB_CONTENTION, IncidentCategory.THREAD_STARV]
    ),
    IncidentSignal(
        "Redis/Memcached hit rate",
        "caiu abruptamente",
        [IncidentCategory.CACHE_FAILURE]
    ),
    IncidentSignal(
        "Latência do serviço aumentou mas CPU não",
        "latência alta + CPU normal",
        [IncidentCategory.EXTERNAL_DEP, IncidentCategory.DB_CONTENTION, IncidentCategory.THREAD_STARV]
    ),
    IncidentSignal(
        "Todos os serviços afetados simultaneamente",
        "correlacionado entre serviços",
        [IncidentCategory.TRAFFIC_SPIKE, IncidentCategory.NETWORK_IO]
    ),
    IncidentSignal(
        "Incidente começou exatamente no deploy",
        "correlação temporal com deploy",
        [IncidentCategory.CONFIG_CHANGE]
    ),
    IncidentSignal(
        "Crescimento gradual de latência ao longo de semanas",
        "tendência crescente sem evento específico",
        [IncidentCategory.DATA_GROWTH]
    ),
]


def triage_incident(signals: List[str]) -> List[IncidentCategory]:
    """
    Dado um conjunto de sinais observados, sugere as categorias mais prováveis.
    """
    category_scores = {}
    
    for signal_str in signals:
        for signal in DIAGNOSTIC_SIGNALS:
            if any(keyword in signal_str.lower() for keyword in signal.observation.lower().split()):
                for category in signal.suggests:
                    category_scores[category] = category_scores.get(category, 0) + 1
    
    return sorted(category_scores.keys(), key=lambda c: category_scores[c], reverse=True)
```

---

## 3. O War Room de Performance: Protocolo de 15 Minutos

### Passos nos primeiros 15 minutos

```
Minuto 0-2: ESCOPO
  Q1: Qual endpoint/serviço específico?
  Q2: Desde quando?
  Q3: Afeta 100% dos usuários ou subconjunto?
  Q4: SLO violado? (P99 > threshold? Error rate > 0.1%?)
  
  Ação: Abrir trace do endpoint mais recente no Jaeger/Tempo
        Abrir dashboard de SLO no Grafana

Minuto 2-5: CORRELAÇÃO TEMPORAL
  Q5: Houve deploy nas últimas 24h?
  Q6: Houve aumento de tráfego?
  Q7: Houve mudança de configuração (feature flags, DB config)?
  Q8: Houve evento externo (promoção, campanha)?
  
  Ferramenta: git log --since="24 hours ago" + deploys no Argo/Spinnaker
              kubectl get events --sort-by='.lastTimestamp'

Minuto 5-10: LOCALIZAÇÃO
  Q9: É latência de um span específico no trace?
  Q10: É GC pause? (verificar GC log / JFR)
  Q11: É thread pool esgotado? (verificar HikariCP/Actuator)
  Q12: É dependência externa lenta?
  
  Ferramenta: trace do P99 → span mais lento
              JFR recording ou async-profiler em tempo real
              /actuator/metrics/hikaricp.connections.pending

Minuto 10-15: MITIGAÇÃO IMEDIATA (se ainda não detectada)
  Opção 1: Rollback do último deploy (se correlacionado)
  Opção 2: Aumentar instâncias (se traffic spike)
  Opção 3: Ativar circuit breaker manualmente (se dependência externa)
  Opção 4: Limpar cache corrompido (se cache stampede)
  Opção 5: Kill -3 (thread dump) para diagnosticar thread starvation
```

### Investigação com JFR em tempo real

```bash
# Capturar JFR em pod em produção SEM reiniciar

# Encontrar o PID do processo Java
kubectl exec -it $POD -- jcmd 1 VM.flags | grep -c FlightRecorder

# Iniciar recording de 60 segundos
kubectl exec -it $POD -- jcmd 1 JFR.start \
  name=incident-$(date +%s) \
  settings=profile \
  duration=60s \
  filename=/tmp/incident.jfr

# Aguardar 60 segundos, depois copiar
kubectl cp $POD:/tmp/incident.jfr ./incident.jfr

# Analisar com JMC ou script
java -jar jfr-analyzer.jar incident.jfr --report summary

# Alternativa: async-profiler sem JFR
kubectl exec -it $POD -- /app/profiler.sh -d 30 -f /tmp/flames.html 1
kubectl cp $POD:/tmp/flames.html ./flames.html
```

```python
# jfr_incident_analyzer.py — análise automatizada de JFR de incidente

import subprocess
import json
from pathlib import Path

def analyze_jfr_for_incident(jfr_file: str) -> dict:
    """
    Analisa um JFR de incidente e identifica os problemas mais prováveis.
    Requer JDK 21 com jfr tool.
    """
    
    findings = []
    
    # 1. GC Pauses
    gc_output = subprocess.run([
        "jfr", "print", "--events", "jdk.GCPhasePause",
        "--json", jfr_file
    ], capture_output=True, text=True).stdout
    
    try:
        gc_data = json.loads(gc_output)
        pauses = [e['values']['duration'] for e in gc_data.get('recording', {}).get('events', [])]
        if pauses:
            p99_pause = sorted(pauses)[int(len(pauses) * 0.99)]
            if p99_pause > 100:  # > 100ms é problemático
                findings.append({
                    "category": "GC_PAUSE",
                    "severity": "HIGH" if p99_pause > 500 else "MEDIUM",
                    "detail": f"GC P99 pause: {p99_pause:.0f}ms ({len(pauses)} pausas totais)",
                    "action": "Verificar heap sizing e GC algorithm. Considerar ZGC."
                })
    except:
        pass
    
    # 2. Thread CPU high (hot spots)
    cpu_output = subprocess.run([
        "jfr", "print", "--events", "jdk.ExecutionSample",
        "--json", jfr_file
    ], capture_output=True, text=True).stdout
    
    # Parsing simplificado — em produção usar JMC API
    if "GarbageCollection" in cpu_output:
        findings.append({
            "category": "GC_CPU",
            "severity": "MEDIUM",
            "detail": "GC aparece em CPU samples — GC está consumindo CPU significativamente",
            "action": "Verificar allocation rate com jdk.ObjectAllocationInNewTLAB events"
        })
    
    # 3. Safepoint delays
    sp_output = subprocess.run([
        "jfr", "print", "--events", "jdk.SafepointBegin",
        "--json", jfr_file
    ], capture_output=True, text=True).stdout
    
    if '"timeToSafepoint"' in sp_output:
        # Verificar se há TTSP alto
        findings.append({
            "category": "SAFEPOINT",
            "severity": "INFO",
            "detail": "Verificar manualmente o TTSP máximo nos eventos SafepointBegin",
            "action": "Usar -XX:+UseCountedLoopSafepoints se TTSP > 10ms"
        })
    
    return {
        "findings": findings,
        "severity": max((f["severity"] for f in findings), 
                        key=lambda s: ["INFO", "LOW", "MEDIUM", "HIGH"].index(s),
                        default="INFO"),
        "immediate_actions": [f["action"] for f in findings if f["severity"] in ("HIGH", "MEDIUM")]
    }
```

---

## 4. Os 5 Porquês Adaptado para Performance

O método dos 5 Porquês funciona bem quando as causas são lineares. Em sistemas distribuídos, usamos uma variação em árvore:

```
INCIDENTE: P99 de checkout aumentou de 300ms para 2000ms às 14:00

Por quê #1: A latência do checkout aumentou?
  → O span de "payment.process" passou de 200ms para 1800ms

Por quê #2: O span de payment process ficou lento?
  → O pool de conexões com o banco de dados do payment ficou esgotado

Por quê #3: O pool ficou esgotado?
  → Queries no banco estavam demorando 10x mais que o normal

Por quê #4: As queries ficaram lentas?
  → O índice idx_payment_status foi dropado por um script de manutenção

Por quê #5: O índice foi dropado sem impacto avaliado?
  → O script de manutenção não tinha revisão de DB, apenas revisão de app

CAUSA RAIZ: Processo de revisão não cobre mudanças de schema de banco
ACTION ITEMS:
  1. Restaurar o índice (feito em 5 minutos)
  2. Adicionar database migration review ao checklist de PR
  3. Adicionar alertas de slow query para queries que excedam 5x o baseline
  4. Criar runbook para "pool esgotado" como guia de diagnóstico
```

---

## 5. Estrutura do Postmortem Blameless

```markdown
# Postmortem: [Título Descritivo] — [Data]

**Severidade:** P1/P2/P3  
**Duração:** HH:MM - HH:MM (X minutos)  
**SLO Impactado:** checkout-service P99 > 500ms por 23 minutos  
**Error Budget Consumido:** 15% do budget mensal  

---

## Resumo executivo (2-3 frases)
O serviço de checkout ficou degradado por 23 minutos em 2026-05-09 às 14:00
devido ao drop acidental do índice idx_payment_status durante manutenção de banco.
O impacto foi limitação de throughput de pagamentos em 60% e P99 de 2000ms.

---

## Timeline

| Hora  | Evento |
|-------|--------|
| 14:00 | Script de manutenção dropos idx_payment_status |
| 14:03 | P99 do checkout começa a crescer (ainda dentro do SLO) |
| 14:08 | SLO burn rate ultrapassa 14.4x → alerta crítico dispara |
| 14:10 | On-call abre investigação. Abre trace do checkout no Jaeger |
| 14:14 | Identifica span payment.process como bottleneck |
| 14:17 | Identifica pool esgotado via /actuator/metrics/hikaricp |
| 14:19 | Abre pg_stat_statements: query sem índice em pg_stat_activity |
| 14:22 | Identifica idx_payment_status como missing |
| 14:23 | MITIGATION: CREATE INDEX CONCURRENTLY idx_payment_status |
| 14:31 | Índice criado, P99 volta a 280ms |
| 14:35 | SLO dentro do target, incidente encerrado |

**MTTD:** 8 minutos (14:00 → 14:08, quando alerta disparou)  
**MTTM:** 13 minutos (14:10 → 14:23, investigação + ação)  
**Total downtime:** 23 minutos  

---

## Causa Raiz

Script de manutenção de banco (`cleanup-old-indexes.sql`) incluiu
`DROP INDEX IF EXISTS idx_payment_status` incorretamente — esse índice
é necessário para a query `SELECT * FROM payments WHERE status = 'PENDING'`,
executada 800x/segundo.

Sem o índice: Seq Scan em tabela de 50M rows → 1500ms por query.
Com o índice: Index Scan → 2ms por query.

O script não tinha revisão de DBA nem teste em staging com carga real.

---

## Por que não detectamos antes?

- Script de manutenção não passou por code review (era "só uma limpeza")
- Não temos alertas de "índice dropado em tabela crítica"
- Load test em staging usa volume de dados 100x menor → não reproduz o Seq Scan

---

## Action Items

| # | Ação | Responsável | Prazo | Critério de Aceitação |
|---|------|-------------|-------|----------------------|
| 1 | Adicionar validação de índices no review de DB migrations | @joao | 2026-05-16 | PR template inclui checklist de índices |
| 2 | Criar alerta Prometheus: "queries sem índice em tabelas > 1M rows" | @maria | 2026-05-23 | Alerta testado e configurado |
| 3 | Reproduzir volume real de dados em staging para load tests | @time-db | 2026-06-15 | Staging tem 80% do volume de produção |
| 4 | Adicionar runbook "pool de conexões esgotado" | @carlos | 2026-05-14 | Runbook publicado no wiki |

---

## O que foi bem?

- Alertas de SLO detectaram o problema em 8 minutos
- Trace no Jaeger permitiu isolar o componente em 4 minutos
- Correlação rápida de pg_stat_activity com o pool esgotado
- CREATE INDEX CONCURRENTLY não causou lock — apenas 8 minutos para criar

---

## Lições Aprendidas

1. "Scripts de manutenção" não são menos perigosos que features — precisam de review
2. Volume de dados em staging é crítico para reproduzir problemas de índice
3. pg_stat_statements + pg_stat_activity é uma combinação eficaz para diagnóstico de DB

---

*Este postmortem segue o princípio blameless: o objetivo é aprender, não culpar.*
*Revisão: @tech-lead | Aprovado por: @engineering-manager*
```

---

## 6. Runbooks de Primeiro Atendimento

```python
# runbook_generator.py — gera runbooks baseados em padrões de incidente

RUNBOOKS = {
    "high_gc_pause": {
        "title": "GC Pause Alta (> 200ms P99)",
        "indicators": ["jvm_gc_pause_seconds P99 > 0.2", "Latência correlacionada com GC pauses"],
        "immediate_actions": [
            "1. Verificar se é GC específico: `jcmd <pid> GC.heap_info`",
            "2. Verificar heap utilization: se > 90%, escalar memória imediatamente",
            "3. Capturar JFR: `jcmd <pid> JFR.start duration=60s filename=/tmp/gc.jfr`",
            "4. Verificar allocation rate: se > 1GB/s, investigar alocações",
        ],
        "diagnostic_commands": [
            "kubectl exec -it $POD -- jcmd 1 VM.flags | grep -E 'Xmx|GC'",
            "kubectl exec -it $POD -- jcmd 1 GC.heap_info",
            "kubectl top pod $POD --containers",
        ],
        "escalation_criteria": "Se GC P99 > 1s por mais de 5 minutos",
        "resolution_options": [
            "Aumentar heap (-Xmx): se heap usado > 80% e GC frequente",
            "Mudar para ZGC: se G1GC com pauses > 500ms",
            "Investigar memory leak: se heap cresce sem parar",
        ]
    },
    
    "connection_pool_exhausted": {
        "title": "Pool de Conexões Esgotado",
        "indicators": [
            "hikaricp_connections_pending > 0",
            "SQLTimeoutException nos logs",
            "Latência de queries explode mas CPU do banco está ok"
        ],
        "immediate_actions": [
            "1. Verificar pending threads: GET /actuator/metrics/hikaricp.connections.pending",
            "2. Thread dump para identificar threads bloqueadas: `kill -3 <pid>`",
            "3. Verificar queries lentas no banco: SELECT * FROM pg_stat_activity WHERE wait_event IS NOT NULL",
            "4. Verificar se pool size é adequado para a carga atual",
        ],
        "diagnostic_commands": [
            "kubectl exec -it $POD -- curl -s localhost:8080/actuator/metrics/hikaricp.connections.active",
            "kubectl exec -it $POD -- curl -s localhost:8080/actuator/metrics/hikaricp.connections.pending",
            "kubectl exec -it $POD -- jcmd 1 Thread.print | grep -A 5 'waiting'",
        ],
        "resolution_options": [
            "Aumentar pool size: se queries estão normais mas volume aumentou",
            "Investigar queries lentas: se pool esgotado porque queries demoraram",
            "Adicionar réplica de leitura: se carga de SELECT está dominante",
            "Verificar N+1: se número de queries é anormalmente alto",
        ]
    },
    
    "external_dependency_slow": {
        "title": "Dependência Externa Lenta",
        "indicators": [
            "Span de chamada externa no trace é o mais lento",
            "Timeout errors aumentando",
            "Status page do provider mostra incidente"
        ],
        "immediate_actions": [
            "1. Confirmar que é o provider e não a rede: verificar status page",
            "2. Ativar circuit breaker manualmente se disponível",
            "3. Verificar se há fallback implementado",
            "4. Aumentar timeout para evitar avalanche de timeouts simultâneos",
        ],
        "resolution_options": [
            "Ativar circuit breaker: isola o serviço com falha",
            "Aumentar timeout + retry: se o provider está lento mas funcional",
            "Failover para provider alternativo: se disponível",
            "Servir dados stale do cache: se aceitável para o caso de uso",
        ]
    }
}

def generate_runbook_page(incident_category: str) -> str:
    """Gera página de runbook formatada para wiki."""
    runbook = RUNBOOKS.get(incident_category)
    if not runbook:
        return f"Runbook não encontrado para: {incident_category}"
    
    indicators_list = "\n".join(f"  - {i}" for i in runbook["indicators"])
    actions_list = "\n".join(f"  {a}" for a in runbook["immediate_actions"])
    commands_list = "\n".join(f"  ```\n  {c}\n  ```" for c in runbook["diagnostic_commands"])
    options_list = "\n".join(f"  - {o}" for o in runbook["resolution_options"])
    
    return f"""
# Runbook: {runbook['title']}

## Indicadores
{indicators_list}

## Ações Imediatas (primeiros 5 minutos)
{actions_list}

## Comandos de Diagnóstico
{commands_list}

## Critério de Escalação
{runbook.get('escalation_criteria', 'Se não resolvido em 15 minutos')}

## Opções de Resolução
{options_list}

---
*Última atualização: {__import__('datetime').date.today()}*
"""

if __name__ == "__main__":
    print(generate_runbook_page("connection_pool_exhausted"))
```

---

## 7. Métricas de Eficácia do Incident Management

```python
def calculate_incident_metrics(incidents: list) -> dict:
    """
    incidents: lista de dicts com:
      - started_at, detected_at, mitigated_at, resolved_at
      - category, slo_violation_minutes, error_budget_consumed_pct
    """
    from datetime import datetime
    
    if not incidents:
        return {}
    
    mttd_minutes = []
    mttm_minutes = []
    mttr_minutes = []
    budget_consumed = []
    
    for incident in incidents:
        started = datetime.fromisoformat(incident["started_at"])
        detected = datetime.fromisoformat(incident["detected_at"])
        mitigated = datetime.fromisoformat(incident["mitigated_at"])
        resolved = datetime.fromisoformat(incident["resolved_at"])
        
        mttd_minutes.append((detected - started).total_seconds() / 60)
        mttm_minutes.append((mitigated - detected).total_seconds() / 60)
        mttr_minutes.append((resolved - started).total_seconds() / 60)
        budget_consumed.append(incident.get("error_budget_consumed_pct", 0))
    
    import statistics
    
    return {
        "mttd_p50": statistics.median(mttd_minutes),
        "mttd_p95": sorted(mttd_minutes)[int(len(mttd_minutes) * 0.95)],
        "mttm_p50": statistics.median(mttm_minutes),
        "mttm_p95": sorted(mttm_minutes)[int(len(mttm_minutes) * 0.95)],
        "mttr_p50": statistics.median(mttr_minutes),
        "total_error_budget_consumed": sum(budget_consumed),
        "incidents_per_month": len(incidents) / max(1, len(incidents) / 30),  # aproximado
        "targets": {
            "mttd": 5,    # < 5 minutos
            "mttm": 15,   # < 15 minutos para mitigação
            "mttr": 60,   # < 1 hora para resolução completa
        }
    }
```

---

## 8. Erros Comuns em Incident Management de Performance

### 1. Corrigir sintoma sem investigar causa raiz

**Problema:** Reiniciar o pod "resolve" o incidente de GC alta. O incidente volta em 6 horas.

**Solução:** Toda resolução de incidente deve incluir o POR QUÊ foi necessário o restart — não encerrar o incidente até ter a hipótese de causa raiz.

### 2. Postmortem sem action items mensuráveis

**Problema:** Action item: "Melhorar monitoramento". Ninguém sabe o que fazer.

**Solução:** Todo action item deve ter: Responsável nomeado + Prazo específico + Critério de Aceitação mensurável.

### 3. Focar em quem ao invés de por quê

**Problema:** "O Fulano rodou o script sem revisar." Blame → Fulano fica com medo de agir → próximos incidentes acontecem sem que ninguém reporte.

**Solução:** Postmortem blameless: o sistema permitiu que o script fosse rodado sem revisão. O problema é o processo, não a pessoa.

### 4. Não compartilhar learnings com a organização

**Problema:** Postmortem fica no ticket fechado que ninguém lê.

**Solução:** Resumo de 3 bullets do postmortem em: all-hands mensal, canal de engineering no Slack, wiki com categorias indexadas.

---

## 9. Conexões com Outros Módulos

- **4.2.1 (Distributed Tracing):** Ferramenta principal de diagnóstico durante incidentes
- **4.1.2 (SLO Engineering):** Error budget consumption é a métrica central de impacto
- **4.4.2 (Performance Culture):** Postmortems são a forma mais eficaz de construir cultura
- **3.6.3 (jhsdb/core dumps):** Para incidentes de crash JVM

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Primeiros 15 minutos: escopo → correlação temporal → localização → mitigação. Seguir o protocolo evita perder tempo em direções erradas
- Os 5 Porquês em árvore revela causa raiz sistêmica vs sintoma imediato
- Postmortem blameless + action items mensuráveis é o que transforma incidentes em melhorias permanentes
- Runbooks reduzem MTTM de 30+ minutos para < 10 minutos para categorias conhecidas
- MTTD < 5min, MTTM < 15min, MTTR < 60min são os targets de maturidade

**Próximo módulo:** 4.5.1 — Performance de ML Inference em JVM aprofundará o crescente caso de uso de inferência de modelos de machine learning em sistemas Java.
