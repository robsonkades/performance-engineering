# Módulo 4.7.1 — Performance War Room: Metodologia de Diagnóstico Sistêmico

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Aplicar o framework USE (Utilization, Saturation, Errors) para diagnóstico sistemático de qualquer sistema
- Conduzir uma sessão de diagnóstico de performance em 30 minutos ou menos
- Correlacionar evidências de múltiplas fontes (trace, métricas, GC log, thread dump) para identificar causa raiz
- Distinguir entre gargalos de CPU, memória, I/O e rede usando apenas as ferramentas disponíveis em produção
- Documentar hipóteses e evidências de forma que outros engenheiros possam continuar a investigação

**Pré-requisitos:** Todos os módulos de diagnóstico (JFR, traces, GC, profiling)

---

## 2. O Framework USE: Fundação do Diagnóstico

O método USE (criado por Brendan Gregg) é aplicável a qualquer recurso:

```
Para cada recurso do sistema:
  1. UTILIZATION: qual fração do tempo o recurso está ocupado?
  2. SATURATION: há fila de trabalho esperando pelo recurso?
  3. ERRORS: há erros ou exceções neste recurso?

Recursos a verificar (em ordem de impacto em JVM):
  ┌─────────────────────┬──────────────────────┬─────────────────────┐
  │ Recurso             │ Utilization          │ Saturation          │
  ├─────────────────────┼──────────────────────┼─────────────────────┤
  │ CPU                 │ top/vmstat           │ load average > #CPU │
  │ Memória JVM         │ heap used/max        │ GC overhead %       │
  │ Thread Pool         │ active/max           │ queue depth > 0     │
  │ DB Connection Pool  │ active/max           │ awaiting > 0        │
  │ Network             │ bits/s / capacity    │ retransmits, drops  │
  │ Disk (EBS/SSD)      │ %util iostat         │ await > 1ms         │
  │ GC (pseudorecurso)  │ GC pause / real time │ allocation rate     │
  └─────────────────────┴──────────────────────┴─────────────────────┘
```

---

## 3. O Protocolo de 30 Minutos

### Minutos 0–5: Escopo e triage

```python
# diagnostics/triage.py — script de triage automatizado

import subprocess
import requests
import time
from datetime import datetime

def quick_triage(service_name: str, pod_name: str, namespace: str = "production") -> dict:
    """
    Executa triage em 60 segundos: coleta sintomas e sugere caminho de investigação.
    """
    timestamp = datetime.now().isoformat()
    evidence = {"timestamp": timestamp, "service": service_name, "symptoms": [], "hypotheses": []}
    
    # 1. SLO violado? Qual métrica? (obtém via Prometheus)
    try:
        p99_query = f'histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{{service="{service_name}"}}[2m]))'
        p99_resp = requests.get(f"http://prometheus:9090/api/v1/query?query={p99_query}").json()
        p99 = float(p99_resp["data"]["result"][0]["value"][1]) if p99_resp["data"]["result"] else 0
        
        error_query = f'rate(http_requests_total{{service="{service_name}", status=~"5.."}}[2m]) / rate(http_requests_total{{service="{service_name}"}}[2m])'
        error_resp = requests.get(f"http://prometheus:9090/api/v1/query?query={error_query}").json()
        error_rate = float(error_resp["data"]["result"][0]["value"][1]) if error_resp["data"]["result"] else 0
        
        evidence["p99_latency_ms"] = p99 * 1000
        evidence["error_rate"] = error_rate
        
        if p99 > 0.5:
            evidence["symptoms"].append(f"P99 latência ALTA: {p99*1000:.0f}ms")
        if error_rate > 0.01:
            evidence["symptoms"].append(f"Error rate ALTA: {error_rate:.1%}")
    except:
        evidence["symptoms"].append("Não foi possível obter métricas do Prometheus")
    
    # 2. CPU e memória no pod
    try:
        top_output = subprocess.run(
            ["kubectl", "top", "pod", pod_name, "-n", namespace, "--no-headers"],
            capture_output=True, text=True
        ).stdout.strip()
        
        if top_output:
            parts = top_output.split()
            cpu_str = parts[1] if len(parts) > 1 else "0m"
            mem_str = parts[2] if len(parts) > 2 else "0Mi"
            cpu_m = int(cpu_str.rstrip("m"))
            mem_mi = int(mem_str.rstrip("Mi"))
            
            evidence["cpu_millicores"] = cpu_m
            evidence["memory_mi"] = mem_mi
            
            if cpu_m > 900:  # > 900m = quase 1 core
                evidence["symptoms"].append(f"CPU ALTA: {cpu_m}m")
                evidence["hypotheses"].append("CPU-bound: verificar JIT, GC overhead, ou loop sem I/O")
    except:
        pass
    
    # 3. Logs recentes — padrões de erro
    try:
        logs = subprocess.run(
            ["kubectl", "logs", pod_name, "-n", namespace, "--tail=50"],
            capture_output=True, text=True
        ).stdout
        
        error_keywords = ["OutOfMemoryError", "TimeoutException", "ConnectionException", 
                         "GC overhead limit exceeded", "Cannot acquire connection"]
        
        for keyword in error_keywords:
            if keyword in logs:
                evidence["symptoms"].append(f"LOG: {keyword} encontrado")
                if keyword == "OutOfMemoryError":
                    evidence["hypotheses"].append("Memory leak: capturar heap dump via jcmd")
                elif "Connection" in keyword:
                    evidence["hypotheses"].append("Connection pool esgotado: verificar HikariCP métricas")
    except:
        pass
    
    # 4. Events recentes no Kubernetes
    try:
        events = subprocess.run(
            ["kubectl", "get", "events", "-n", namespace, 
             "--field-selector", f"involvedObject.name={pod_name}",
             "--sort-by=.lastTimestamp", "--no-headers"],
            capture_output=True, text=True
        ).stdout
        
        if "OOMKilled" in events:
            evidence["symptoms"].append("Kubernetes: OOMKilled detectado")
            evidence["hypotheses"].append("Heap limit muito baixo ou memory leak")
        if "Evicted" in events:
            evidence["symptoms"].append("Kubernetes: Pod evicted por pressão de memória")
    except:
        pass
    
    # 5. Hipóteses baseadas nos sintomas
    if not evidence["hypotheses"]:
        if evidence["symptoms"]:
            evidence["hypotheses"].append("Investigar: sem hipótese clara, capturar JFR de 60s")
        else:
            evidence["hypotheses"].append("Sem sintomas detectados — problema pode ser intermitente")
    
    return evidence


def print_triage(evidence: dict):
    print(f"\n{'='*60}")
    print(f"TRIAGE: {evidence['service']} @ {evidence['timestamp']}")
    print(f"{'='*60}")
    
    print("\n📋 SINTOMAS:")
    for s in evidence.get("symptoms", ["Nenhum sintoma detectado"]):
        print(f"  • {s}")
    
    print("\n💡 HIPÓTESES (ordem de investigação sugerida):")
    for i, h in enumerate(evidence.get("hypotheses", ["Investigar manualmente"]), 1):
        print(f"  {i}. {h}")
    
    print("\n🔧 PRÓXIMOS PASSOS:")
    print("  1. Abrir trace mais recente no Jaeger")
    print("  2. Verificar GC log: kubectl logs | grep -i 'gc\|pause'")
    print("  3. Capturar JFR se P99 alta sem causa óbvia")
    print()
```

### Minutos 5–15: Localização com traces e métricas

```python
# diagnostics/trace_analyzer.py — análise automatizada de traces

import requests
from datetime import datetime, timedelta
from typing import List, Dict

JAEGER_URL = "http://jaeger-query:16686"

def find_slow_traces(service: str, min_duration_ms: int = 500, limit: int = 20) -> List[Dict]:
    """Busca traces lentos para análise de causa raiz."""
    end_time = int(datetime.now().timestamp() * 1_000_000)  # microseconds
    start_time = int((datetime.now() - timedelta(minutes=30)).timestamp() * 1_000_000)
    
    resp = requests.get(f"{JAEGER_URL}/api/traces", params={
        "service": service,
        "minDuration": f"{min_duration_ms}ms",
        "start": start_time,
        "end": end_time,
        "limit": limit,
    })
    
    traces = resp.json().get("data", [])
    
    analyzed = []
    for trace in traces:
        spans = trace.get("spans", [])
        
        # Encontrar span raiz
        root_spans = [s for s in spans if not s.get("references")]
        if not root_spans:
            continue
        root = root_spans[0]
        
        # Span mais lento
        slowest_span = max(spans, key=lambda s: s.get("duration", 0))
        
        # Detectar padrões problemáticos
        patterns = []
        
        # N+1: mesmo operationName N vezes com mesmo parent
        from collections import Counter
        op_counts = Counter(s.get("operationName") for s in spans)
        for op, count in op_counts.items():
            if count > 10:
                patterns.append(f"Possível N+1: '{op}' chamado {count}x")
        
        # Span com >50% do tempo total
        root_duration = root.get("duration", 1)
        for span in spans:
            if span is root:
                continue
            pct = span.get("duration", 0) / root_duration
            if pct > 0.5:
                patterns.append(f"BOTTLENECK: '{span.get('operationName')}' = {pct:.0%} do tempo total")
        
        analyzed.append({
            "trace_id": trace.get("traceID"),
            "total_duration_ms": root.get("duration", 0) / 1000,
            "span_count": len(spans),
            "slowest_span": slowest_span.get("operationName"),
            "slowest_span_ms": slowest_span.get("duration", 0) / 1000,
            "patterns": patterns,
        })
    
    return sorted(analyzed, key=lambda x: x["total_duration_ms"], reverse=True)


def analyze_gc_logs(pod_name: str, namespace: str, lines: int = 200) -> Dict:
    """Analisa GC log em busca de pauses problemáticas."""
    import subprocess
    import re
    
    logs = subprocess.run(
        ["kubectl", "logs", pod_name, "-n", namespace, f"--tail={lines}"],
        capture_output=True, text=True
    ).stdout
    
    # Padrões de GC log do JDK 21 (-Xlog:gc*)
    pause_pattern = r"GC\(\d+\).*Pause.*?(\d+\.\d+)ms"
    pauses = [float(m.group(1)) for m in re.finditer(pause_pattern, logs)]
    
    analysis = {
        "total_gc_events": len(pauses),
        "any_high_pause": False,
        "issues": [],
    }
    
    if pauses:
        import statistics
        p99 = sorted(pauses)[int(len(pauses) * 0.99)] if len(pauses) > 10 else max(pauses)
        analysis["p99_pause_ms"] = p99
        analysis["max_pause_ms"] = max(pauses)
        analysis["avg_pause_ms"] = statistics.mean(pauses)
        analysis["any_high_pause"] = p99 > 100
        
        if p99 > 100:
            analysis["issues"].append(f"GC P99 ALTA: {p99:.0f}ms")
        if p99 > 500:
            analysis["issues"].append("GC CRÍTICO: considerar migração para ZGC")
    
    if "GC overhead limit exceeded" in logs:
        analysis["issues"].append("GC OVERHEAD: >98% do tempo em GC → iminente OOM")
    
    if "Humongous" in logs:
        analysis["issues"].append("Humongous allocations detectadas → revisar tamanho de objetos")
    
    return analysis
```

### Minutos 15–25: Diagnóstico profundo

```bash
# Comandos de diagnóstico profundo (executados durante a investigação)

# 1. JFR de 30 segundos (captura enquanto o problema está acontecendo)
kubectl exec -it $POD -- jcmd 1 JFR.start \
  name=incident settings=profile duration=30s filename=/tmp/incident.jfr
sleep 35
kubectl cp $POD:/tmp/incident.jfr ./incident-$(date +%s).jfr

# 2. Thread dump (instantâneo do estado das threads)
kubectl exec -it $POD -- jcmd 1 Thread.print > thread-dump-$(date +%s).txt

# 3. Heap stats (sem heap dump completo — mais rápido)
kubectl exec -it $POD -- jcmd 1 GC.heap_info
kubectl exec -it $POD -- jcmd 1 VM.native_memory summary

# 4. HikariCP connection pool stats via actuator
kubectl exec -it $POD -- curl -s localhost:8080/actuator/metrics/hikaricp.connections.active
kubectl exec -it $POD -- curl -s localhost:8080/actuator/metrics/hikaricp.connections.pending

# 5. Verificar se há CPU throttling (cgroup)
kubectl exec -it $POD -- cat /sys/fs/cgroup/cpu/cpu.stat | \
  awk '/nr_throttled/{t=$2}/nr_periods/{p=$2}END{printf "Throttle rate: %.1f%%\n", t/p*100}'

# 6. Análise de memória nativa (memory leak off-heap)
kubectl exec -it $POD -- jcmd 1 VM.native_memory detail | \
  grep -A 2 "Internal\|Code\|GC\|Thread" | head -40
```

---

## 4. Árvore de Decisão de Diagnóstico

```python
# decision_tree.py — guia interativo de diagnóstico

def diagnose_performance_issue():
    """
    Árvore de decisão interativa para diagnóstico de performance.
    """
    print("=== Performance Diagnostics Decision Tree ===\n")
    
    # Passo 1: P99 ou erro rate?
    symptom = input("Qual é o sintoma principal? (latency/errors/throughput): ").strip().lower()
    
    if symptom == "latency":
        diagnose_latency()
    elif symptom == "errors":
        diagnose_errors()
    elif symptom == "throughput":
        diagnose_throughput()
    else:
        print("Descreva o sintoma mais especificamente e reinicie o diagnóstico")

def diagnose_latency():
    print("\n[LATÊNCIA ALTA]")
    
    # Passo 2: Toda requisição ou subconjunto?
    all_requests = input("Afeta TODAS as requisições ou apenas algumas? (all/some): ").lower()
    
    if all_requests == "all":
        print("\nHipóteses (todas as requisições):")
        print("  1. GC pause → verificar GC log, JFR")
        print("  2. CPU saturada → verificar kubectl top pods")
        print("  3. Thread pool esgotado → verificar /actuator/metrics/hikaricp")
        print("  4. Dependência externa lenta → verificar trace no Jaeger")
        
        has_gc_spikes = input("\nHá spikes correlacionados com GC? (y/n): ").lower()
        if has_gc_spikes == "y":
            print("\nDIAGNÓSTICO: GC Pause")
            print("AÇÃO: capturar JFR, verificar allocation rate e heap sizing")
            print("COMANDO: jcmd 1 JFR.start duration=60s settings=profile filename=/tmp/gc.jfr")
        else:
            cpu_high = input("CPU está alta (> 80%)? (y/n): ").lower()
            if cpu_high == "y":
                print("\nDIAGNÓSTICO: CPU-bound")
                print("AÇÃO: async-profiler para identificar hot methods")
                print("COMANDO: profiler.sh -d 30 -f /tmp/cpu.html 1")
            else:
                print("\nHIPÓTESE: Thread pool ou dependência externa")
                print("AÇÃO: verificar traces no Jaeger + HikariCP pending")
    
    elif all_requests == "some":
        print("\nHipóteses (subconjunto de requisições):")
        print("  1. Queries pesadas específicas → verificar slow query log")
        print("  2. Dados de usuários específicos (hotspot) → verificar traços")
        print("  3. Cache miss para dados específicos → verificar hit rate")
        
        pattern = input("O padrão é por endpoint específico? (y/n): ").lower()
        if pattern == "y":
            print("\nDIAGNÓSTICO: Problema de endpoint específico")
            print("AÇÃO: Filtrar traces por endpoint no Jaeger e analisar span mais lento")
            print("QUERY: {http.route='/api/checkout'} | latency > 500ms")

def diagnose_errors():
    print("\n[ERRORS ALTOS]")
    error_type = input("Qual tipo de erro predominante? (5xx/timeout/connection): ").lower()
    
    if error_type == "5xx":
        print("\nHipóteses:")
        print("  1. Exception na aplicação → verificar logs")
        print("  2. OOM → verificar heap e eventos de Kubernetes")
        print("  3. Dependência indisponível → verificar circuit breaker")
    elif error_type == "timeout":
        print("\nHipóteses:")
        print("  1. Thread pool esgotado (timeout ao adquirir conexão)")
        print("  2. Query de DB muito lenta")
        print("  3. Dependência externa lenta")
    elif error_type == "connection":
        print("\nHipóteses:")
        print("  1. Connection pool esgotado")
        print("  2. DB max_connections atingido")
        print("  3. Firewall/network issue")

def diagnose_throughput():
    print("\n[THROUGHPUT BAIXO]")
    print("Hipóteses:")
    print("  1. Thread pool muito pequeno (não há workers suficientes)")
    print("  2. Bottleneck em dependência (Kafka, DB) limitando processamento")
    print("  3. Backpressure de downstream travando upstream")
    print("  4. Instâncias insuficientes (capacity issue)")
    
    print("\nPrimeiro: verificar se é capacidade ou eficiência")
    print("  Capacidade: adicionar instâncias resolve temporariamente")
    print("  Eficiência: não resolve com mais instâncias → otimizar código/queries")
```

---

## 5. Documentação de Investigação em Tempo Real

```markdown
# Template de War Room Log

**Incidente:** [ID/título]  
**Início:** HH:MM  
**Investigador principal:** @nome  
**Assistentes:** @nome2, @nome3  

---

## Timeline de investigação

| HH:MM | Observação | Hipótese | Ação |
|-------|-----------|---------|------|
| 14:08 | SLO burn rate 14.4x | GC ou DB lento | Abrir trace no Jaeger |
| 14:12 | Trace: span payment.process 1800ms | Payment DB lento | Verificar HikariCP metrics |
| 14:15 | HikariCP: 10 pending threads | Pool esgotado | Verificar queries lentas no DB |
| 14:18 | pg_stat_activity: query sem índice | Índice faltando | Criar índice |
| 14:23 | CREATE INDEX CONCURRENTLY rodando | — | Aguardar |
| 14:31 | P99 voltou a 280ms | Confirmado: índice | Fechar mitigação |

## Causa raiz
[Uma frase descrevendo a causa raiz técnica]

## Mitigação aplicada
[O que foi feito para resolver imediatamente]

## Action items de prevenção
- [ ] Ação 1 — @responsável — prazo
- [ ] Ação 2 — @responsável — prazo
```

---

## 6. Laboratório Prático

### Lab 4.7.1: Simulação de War Room

```bash
# Ambiente de simulação: sistema com problema injetado

# 1. Deploy do sistema de simulação
kubectl apply -f - << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: perf-mystery
spec:
  replicas: 2
  selector:
    matchLabels:
      app: perf-mystery
  template:
    metadata:
      labels:
        app: perf-mystery
    spec:
      containers:
      - name: app
        image: openjdk:21-jdk
        # Sistema com PROBLEMA INJETADO — descubra qual é!
        args: ["-jar", "/app/mystery-service.jar"]
        env:
        - name: PROBLEM_TYPE
          value: "THREAD_POOL_SATURATION"  # pode ser GC_PRESSURE, N_PLUS_1, etc.
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
EOF

# 2. Gerar carga
kubectl run load-gen --image=busybox --rm -it -- \
  sh -c "while true; do wget -qO- http://perf-mystery/api/process; done"

# 3. Usar o script de triage para investigar
python3 diagnostics/triage.py perf-mystery

# 4. Executar a árvore de decisão
python3 diagnostics/decision_tree.py

# 5. Documentar no template de war room
```

---

## 7. Erros Comuns no Diagnóstico

### 1. Investigar sem reproduzir primeiro

**Problema:** Passando horas analisando logs históricos enquanto o problema ainda está acontecendo.

**Solução:** Primeiro capturar evidências ENQUANTO o problema ocorre (JFR, traces, thread dump). Analisar depois.

### 2. Confundir sintoma com causa raiz

**Problema:** "O problema é que o P99 está em 2000ms." Esse é o sintoma, não a causa.

**Solução:** Continuar perguntando "por quê" até chegar em algo acionável: um índice faltando, um pool muito pequeno, um leak de memória.

### 3. Mudar muitas coisas ao mesmo tempo

**Problema:** "Aumentamos o pool de conexões E adicionamos mais instâncias E reiniciamos os pods — funcionou!"

**Solução:** Mudar uma coisa por vez. Cada mudança deve ter um critério de sucesso medido antes de fazer a próxima.

### 4. Não documentar durante a investigação

**Problema:** Após resolver, ninguém se lembra exatamente o que foi feito e por quê.

**Solução:** Atualizar o war room log a cada descoberta. 3 minutos de documentação agora economiza 3 horas de investigação do próximo incidente.

---

## 8. Conexões com Outros Módulos

- **4.4.3 (Incident Management):** War room é a execução; postmortem é a análise posterior
- **4.2.1 (Distributed Tracing):** Traces são a ferramenta #1 em qualquer war room de performance
- **4.7.2 (Performance Toolbox):** Inventário das ferramentas usadas neste framework

---

## 9. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Framework USE: para cada recurso, medir Utilization, Saturation, Errors — elimina investigação aleatória
- Protocolo de 30 minutos: escopo (0-5min) → localização (5-15min) → diagnóstico profundo (15-25min) → mitigação (25-30min)
- Árvore de decisão: começa pelo sintoma, não pela solução preferida
- Documentar em tempo real no war room log — evidências se perdem rapidamente
- Mudar uma coisa por vez com critério de sucesso medido

**Próximo módulo:** 4.7.2 — Performance Engineering Toolbox: o inventário completo das ferramentas de um Staff Engineer de performance.
