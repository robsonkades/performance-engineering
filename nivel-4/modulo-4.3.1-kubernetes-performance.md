# Módulo 4.3.1 — Kubernetes Performance: Resource Quotas, VPA, HPA, Scheduling

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Dimensionar requests e limits de CPU/memória com base em dados de profiling, não estimativas
- Configurar HPA (Horizontal Pod Autoscaler) com métricas customizadas além de CPU
- Implementar VPA (Vertical Pod Autoscaler) para ajuste automático de recursos
- Diagnosticar problemas de scheduling (pending pods, throttling, eviction)
- Aplicar Node Affinity, Taints/Tolerations e Pod Topology para co-localização e isolamento

**Pré-requisitos:** Módulos 1.7.1 (Linux para JVM), 4.1.3 (capacity planning), 4.2.3 (cache distribuído)

---

## 2. O Impacto de Resource Requests e Limits na JVM

### O erro mais comum: limits sem base em dados

```yaml
# ERRADO: valores arbitrários sem profiling
resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "1000m"
```

**Por que é errado:**
1. `cpu: "500m"` (0.5 vCPU) para uma JVM com GC paralelo e JIT em warmup pode causar throttling severo durante os primeiros 2 minutos — exatamente quando o tráfego inicial chega
2. `memory: "1Gi"` sem considerar heap + metaspace + native memory + OS overhead leva a OOMKilled

### Calculando resources baseado em dados reais

```python
# k8s_resource_calculator.py

from dataclasses import dataclass
from typing import Optional

@dataclass
class JVMMemoryProfile:
    heap_max_mb: int             # -Xmx configurado
    heap_used_at_peak_mb: int    # do JFR/heap dump no pico de carga
    metaspace_mb: int            # do jcmd ou JFR
    code_cache_mb: int           # -XX:ReservedCodeCacheSize (default 240MB no Java 11+)
    direct_buffer_mb: int        # Netty, NIO, etc.
    os_overhead_mb: int = 200    # JVM overhead + OS (mínimo 200MB)
    
    @property
    def total_container_memory_mb(self) -> int:
        return (self.heap_max_mb + self.metaspace_mb + self.code_cache_mb +
                self.direct_buffer_mb + self.os_overhead_mb)
    
    @property
    def memory_limit_mb(self) -> int:
        # Limit = 115% do total calculado (buffer para picos e GC overhead)
        return int(self.total_container_memory_mb * 1.15)
    
    @property
    def memory_request_mb(self) -> int:
        # Request = memory usada em carga normal (não no pico)
        normal_heap = int(self.heap_max_mb * 0.6)  # assume 60% do heap em uso normal
        return normal_heap + self.metaspace_mb + self.code_cache_mb + self.direct_buffer_mb + self.os_overhead_mb


@dataclass  
class CPUProfile:
    cpu_cores_at_peak_load: float    # medido com async-profiler ou Prometheus
    cpu_cores_at_warmup: float       # JIT/GC durante warmup (geralmente 2-3x mais)
    gc_cpu_fraction: float           # fração de CPU gasta em GC (do JFR)
    target_utilization: float = 0.7  # manter utilização abaixo de 70%
    
    @property
    def cpu_limit_cores(self) -> float:
        # Limit deve cobrir o warmup (JIT compilação)
        return round(max(self.cpu_cores_at_warmup, self.cpu_cores_at_peak_load) * 1.2, 2)
    
    @property
    def cpu_request_cores(self) -> float:
        # Request = CPU de regime estacionário / utilização target
        return round(self.cpu_cores_at_peak_load / self.target_utilization, 2)


def generate_k8s_resources(
    memory: JVMMemoryProfile,
    cpu: CPUProfile,
    service_name: str
) -> str:
    return f"""
# Configuração de resources calculada para {service_name}
# Baseada em profiling real (não estimativas)

# Memória:
#   Heap máximo configurado: {memory.heap_max_mb}MB
#   Heap usado no pico: {memory.heap_used_at_peak_mb}MB
#   Metaspace: {memory.metaspace_mb}MB
#   Code Cache: {memory.code_cache_mb}MB
#   Direct Buffers: {memory.direct_buffer_mb}MB
#   OS Overhead: {memory.os_overhead_mb}MB
#   Total calculado: {memory.total_container_memory_mb}MB
#   Limit (115% buffer): {memory.memory_limit_mb}MB

# CPU:
#   Pico de carga: {cpu.cpu_cores_at_peak_load} cores
#   Durante warmup (JIT): {cpu.cpu_cores_at_warmup} cores
#   GC overhead: {cpu.gc_cpu_fraction:.1%}

resources:
  requests:
    memory: "{memory.memory_request_mb}Mi"
    cpu: "{int(cpu.cpu_request_cores * 1000)}m"
  limits:
    memory: "{memory.memory_limit_mb}Mi"
    cpu: "{int(cpu.cpu_limit_cores * 1000)}m"

# JVM flags correspondentes:
# -Xms{int(memory.heap_max_mb * 0.6)}m  (inicia com 60% do heap para evitar resize)
# -Xmx{memory.heap_max_mb}m
# -XX:MaxMetaspaceSize={memory.metaspace_mb}m
# -XX:ReservedCodeCacheSize={memory.code_cache_mb}m
# -XX:+UseContainerSupport  (detecta limites do cgroup automaticamente)
"""


# Exemplo: serviço de checkout
memory = JVMMemoryProfile(
    heap_max_mb=2048,
    heap_used_at_peak_mb=1400,
    metaspace_mb=256,
    code_cache_mb=256,
    direct_buffer_mb=128,
)

cpu = CPUProfile(
    cpu_cores_at_peak_load=2.0,
    cpu_cores_at_warmup=4.5,
    gc_cpu_fraction=0.08,  # 8% de CPU em GC
)

print(generate_k8s_resources(memory, cpu, "checkout-service"))
```

### O problema do CPU throttling na JVM

Quando o container usa mais CPU do que o `limit`, o kernel aplica CFS (Completely Fair Scheduler) throttling — pausas de até 100ms (período CFS padrão).

```bash
# Detectar throttling em produção
kubectl exec -it my-pod -- cat /sys/fs/cgroup/cpu/cpu.stat

# Saída:
# nr_periods 1234       <- número de períodos CFS
# nr_throttled 456      <- quantas vezes foi throttled
# throttled_time 12345  <- nanoseconds throttled

# Taxa de throttling:
# 456 / 1234 = 37% dos períodos → muito alto! Aumentar CPU limit
```

```yaml
# Solução: aumentar período CFS para reduzir impacto de picos curtos
# (permite burst de CPU por 50ms sem throttling)
# Configurável via kubelet --cpu-cfs-quota-period (default: 100ms)
# Ou via ResourceQuota com cpu-cfs-quota annotations no namespace
```

---

## 3. HPA: Autoescaling Além de CPU

### HPA com métricas customizadas (Prometheus Adapter)

```yaml
# hpa-custom-metrics.yml

apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: checkout-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout-service
  
  minReplicas: 3
  maxReplicas: 50
  
  metrics:
    # Métrica 1: RPS por pod (mais precisa que CPU para serviços I/O-bound)
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "500"  # scale out quando RPS médio > 500/pod
    
    # Métrica 2: P99 de latência (protege o SLO)
    - type: Pods
      pods:
        metric:
          name: http_request_duration_p99_ms
        target:
          type: AverageValue
          averageValue: "300"  # scale out quando P99 > 300ms
    
    # Métrica 3: Fila de trabalho (para processadores assíncronos)
    - type: External
      external:
        metric:
          name: kafka_consumer_lag
          selector:
            matchLabels:
              topic: "order-events"
              group: "checkout-processor"
        target:
          type: Value
          value: "10000"  # scale out quando lag > 10k mensagens
  
  behavior:
    scaleUp:
      # Aggressivo no scale-out: responde rapidamente a picos
      stabilizationWindowSeconds: 30
      policies:
        - type: Pods
          value: 4         # adiciona até 4 pods por vez
          periodSeconds: 60
        - type: Percent
          value: 50        # ou até 50% do total, o que for maior
          periodSeconds: 60
      selectPolicy: Max    # usa a política mais agressiva
    
    scaleDown:
      # Conservador no scale-in: evita flapping
      stabilizationWindowSeconds: 300   # 5 minutos estável antes de reduzir
      policies:
        - type: Pods
          value: 1          # remove apenas 1 pod por vez
          periodSeconds: 60
```

### Configuração do Prometheus Adapter para métricas customizadas

```yaml
# prometheus-adapter-config.yml

rules:
  - seriesQuery: 'http_requests_total{namespace!="",pod!=""}'
    resources:
      overrides:
        namespace: {resource: "namespace"}
        pod: {resource: "pod"}
    name:
      matches: "^(.*)_total$"
      as: "${1}_per_second"
    metricsQuery: 'sum(rate(<<.Series>>{<<.LabelMatchers>>}[2m])) by (<<.GroupBy>>)'
  
  - seriesQuery: 'http_request_duration_seconds_bucket{namespace!="",pod!=""}'
    resources:
      overrides:
        namespace: {resource: "namespace"}
        pod: {resource: "pod"}
    name:
      matches: "^http_request_duration_seconds_bucket$"
      as: "http_request_duration_p99_ms"
    metricsQuery: |
      histogram_quantile(0.99, sum(rate(<<.Series>>{<<.LabelMatchers>>}[2m])) by (le, <<.GroupBy>>)) * 1000
```

---

## 4. VPA: Ajuste Vertical Automático

### Quando usar VPA vs HPA

| Situação | Use HPA | Use VPA |
|----------|---------|---------|
| Serviço stateless com tráfego variável | ✓ | - |
| Serviço com picos imprevisíveis | ✓ | - |
| Recursos mal dimensionados (estimativas) | - | ✓ |
| Serviço stateful (DB, cache) | - | ✓ |
| Startup lento (JVM) — novo pod demora muito | - | ✓ |

```yaml
# vpa-checkout.yml

apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: checkout-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: checkout-service
  
  updatePolicy:
    updateMode: "Off"  # "Off" = apenas recomendações, sem aplicar
    # "Initial" = aplica apenas em pods novos (sem restart)
    # "Recreate" = aplica reiniciando pods (downtime aceitável)
    # "Auto" = aplica quando benéfico (experimental)
  
  resourcePolicy:
    containerPolicies:
      - containerName: checkout-service
        minAllowed:
          cpu: "250m"
          memory: "512Mi"
        maxAllowed:
          cpu: "8"
          memory: "8Gi"
        controlledResources: ["cpu", "memory"]
        controlledValues: RequestsAndLimits
```

```bash
# Ver recomendações do VPA sem aplicar:
kubectl describe vpa checkout-vpa

# Output:
#   Recommendation:
#     Container Recommendations:
#       Container Name: checkout-service
#         Lower Bound:
#           Cpu: 500m
#           Memory: 1Gi
#         Target:
#           Cpu: 1200m        <- VPA recomenda 1.2 cores
#           Memory: 2048Mi    <- VPA recomenda 2GB
#         Upper Bound:
#           Cpu: 3000m
#           Memory: 4Gi
```

---

## 5. Scheduling: Affinidade, Anti-Affinidade e Topologia

### Node Affinity para hardware especializado

```yaml
# Garantir que pods JVM de alta performance rodem em nós com:
# - Processadores de alta frequência (não eficiência)
# - NVMe SSD local (para GC logs)
# - NUMA topology aware

apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  template:
    spec:
      # Prefere nós com alta frequência de CPU
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 80
              preference:
                matchExpressions:
                  - key: node.kubernetes.io/instance-type
                    operator: In
                    values: ["c6i.4xlarge", "c6i.8xlarge"]  # AWS compute-optimized
            - weight: 60
              preference:
                matchExpressions:
                  - key: topology.kubernetes.io/zone
                    operator: In
                    values: ["us-east-1a"]  # Co-localizar com o banco de dados
        
        # Anti-affinidade: distribui pods em diferentes nós (HA + evita noisy neighbor)
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values: ["payment-service"]
              topologyKey: "kubernetes.io/hostname"  # 1 pod por nó
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchExpressions:
                    - key: app
                      operator: In
                      values: ["payment-service"]
                topologyKey: "topology.kubernetes.io/zone"  # distribuir por AZ
      
      # Dedicar nós para serviços críticos (taint + toleration)
      tolerations:
        - key: "workload-type"
          operator: "Equal"
          value: "high-performance"
          effect: "NoSchedule"
```

### Topology Spread Constraints para distribuição uniforme

```yaml
# Distribui pods uniformemente entre AZs e nós
topologySpreadConstraints:
  - maxSkew: 1                          # diferença máxima de pods entre zonas
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule    # não agenda se viola a restrição
    labelSelector:
      matchLabels:
        app: checkout-service
  
  - maxSkew: 2
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway   # tenta distribuir mas não bloqueia
    labelSelector:
      matchLabels:
        app: checkout-service
```

---

## 6. Diagnóstico de Problemas de Scheduling

```bash
# Pod em Pending — investigação

# 1. Ver motivo do pending
kubectl describe pod my-pod | grep -A 20 "Events:"

# Mensagens comuns:
# "Insufficient cpu" → requests de CPU maiores que o disponível no nó
# "Insufficient memory" → idem para memória
# "0/10 nodes are available: 10 node(s) had untolerated taint" → falta toleration
# "0/10 nodes are available: 10 node(s) didn't match node affinity" → sem nó matching

# 2. Ver utilização dos nós
kubectl top nodes

# 3. Ver alocação vs capacidade por nó
kubectl describe nodes | grep -A 5 "Allocated resources"

# 4. Simulador de scheduling (sem criar o pod)
kubectl get events --field-selector reason=FailedScheduling

# CPU throttling em um pod específico
kubectl exec -it my-pod -- sh -c "
  nr_throttled=\$(cat /sys/fs/cgroup/cpu/cpu.stat | grep nr_throttled | awk '{print \$2}')
  nr_periods=\$(cat /sys/fs/cgroup/cpu/cpu.stat | grep nr_periods | awk '{print \$2}')
  echo \"Throttle rate: \$(echo \"scale=2; \$nr_throttled / \$nr_periods * 100\" | bc)%\"
"

# Memory OOMKilled — verificar histórico
kubectl get events | grep OOMKilled
kubectl describe pod my-pod | grep -A 5 "Last State"
```

```python
# k8s_resource_analyzer.py — analisa dados do kubectl top e identifica anomalias

import subprocess
import json
from dataclasses import dataclass
from typing import List

@dataclass
class PodResourceAnalysis:
    name: str
    namespace: str
    cpu_request_m: int
    cpu_limit_m: int
    cpu_actual_m: int
    memory_request_mi: int
    memory_limit_mi: int
    memory_actual_mi: int
    
    @property
    def cpu_utilization_vs_request(self) -> float:
        return self.cpu_actual_m / self.cpu_request_m if self.cpu_request_m > 0 else 0
    
    @property
    def memory_utilization_vs_limit(self) -> float:
        return self.memory_actual_mi / self.memory_limit_mi if self.memory_limit_mi > 0 else 0
    
    def issues(self) -> List[str]:
        problems = []
        
        if self.cpu_utilization_vs_request > 0.9:
            problems.append(
                f"CPU THROTTLING RISK: actual {self.cpu_actual_m}m ≈ request {self.cpu_request_m}m "
                f"({self.cpu_utilization_vs_request:.0%})"
            )
        
        if self.cpu_utilization_vs_request < 0.1:
            problems.append(
                f"CPU OVERSIZED: usando apenas {self.cpu_utilization_vs_request:.0%} do request "
                f"— reduce request para liberar scheduling"
            )
        
        if self.memory_utilization_vs_limit > 0.85:
            problems.append(
                f"OOM RISK: memória em {self.memory_utilization_vs_limit:.0%} do limit "
                f"({self.memory_actual_mi}Mi / {self.memory_limit_mi}Mi)"
            )
        
        if self.memory_limit_mi > 0 and self.memory_request_mi > 0:
            if self.memory_limit_mi / self.memory_request_mi > 3:
                problems.append(
                    f"MEMORY LIMIT/REQUEST RATIO alto ({self.memory_limit_mi/self.memory_request_mi:.1f}x) "
                    f"— pod pode ser evicted por pressure de memória"
                )
        
        return problems


def analyze_namespace(namespace: str = "default") -> List[PodResourceAnalysis]:
    """
    Analisa resources de todos os pods em um namespace.
    Requer: kubectl configurado e acesso ao namespace.
    """
    # Obtém métricas reais via kubectl top
    top_output = subprocess.run(
        ["kubectl", "top", "pods", "-n", namespace, "--no-headers"],
        capture_output=True, text=True
    ).stdout
    
    results = []
    for line in top_output.strip().split("\n"):
        if not line:
            continue
        parts = line.split()
        if len(parts) >= 3:
            name = parts[0]
            cpu_actual = int(parts[1].rstrip("m"))
            mem_actual = int(parts[2].rstrip("Mi"))
            
            # Obtém requests/limits via kubectl get pod
            pod_json = subprocess.run(
                ["kubectl", "get", "pod", name, "-n", namespace, "-o", "json"],
                capture_output=True, text=True
            ).stdout
            
            try:
                pod = json.loads(pod_json)
                containers = pod["spec"]["containers"]
                
                cpu_req = sum(
                    parse_cpu(c.get("resources", {}).get("requests", {}).get("cpu", "0"))
                    for c in containers
                )
                cpu_lim = sum(
                    parse_cpu(c.get("resources", {}).get("limits", {}).get("cpu", "0"))
                    for c in containers
                )
                mem_req = sum(
                    parse_memory_mi(c.get("resources", {}).get("requests", {}).get("memory", "0"))
                    for c in containers
                )
                mem_lim = sum(
                    parse_memory_mi(c.get("resources", {}).get("limits", {}).get("memory", "0"))
                    for c in containers
                )
                
                analysis = PodResourceAnalysis(
                    name=name, namespace=namespace,
                    cpu_request_m=cpu_req, cpu_limit_m=cpu_lim, cpu_actual_m=cpu_actual,
                    memory_request_mi=mem_req, memory_limit_mi=mem_lim, memory_actual_mi=mem_actual
                )
                results.append(analysis)
                
                issues = analysis.issues()
                if issues:
                    print(f"\n[{name}]")
                    for issue in issues:
                        print(f"  ⚠️  {issue}")
                        
            except (json.JSONDecodeError, KeyError):
                pass
    
    return results

def parse_cpu(cpu_str: str) -> int:
    if cpu_str.endswith("m"):
        return int(cpu_str[:-1])
    return int(float(cpu_str) * 1000)

def parse_memory_mi(mem_str: str) -> int:
    if mem_str.endswith("Mi"):
        return int(mem_str[:-2])
    if mem_str.endswith("Gi"):
        return int(float(mem_str[:-2]) * 1024)
    if mem_str.endswith("Ki"):
        return int(int(mem_str[:-2]) / 1024)
    return int(mem_str) // (1024 * 1024)

if __name__ == "__main__":
    import sys
    ns = sys.argv[1] if len(sys.argv) > 1 else "default"
    print(f"Analisando pods no namespace '{ns}'...")
    analyze_namespace(ns)
```

---

## 7. Laboratório Prático

### Lab 4.3.1: Dimensionamento e HPA com Métricas Reais

```bash
# 1. Deploy de aplicação de teste com recursos intencionalmente mal dimensionados
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jvm-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jvm-lab
  template:
    metadata:
      labels:
        app: jvm-lab
    spec:
      containers:
      - name: app
        image: amazoncorretto:21
        args: ["-jar", "/app/slo-simulator.jar"]  # do módulo 4.1.2
        resources:
          requests:
            memory: "256Mi"  # intencionalmente baixo
            cpu: "100m"      # intencionalmente baixo
          limits:
            memory: "512Mi"
            cpu: "200m"
        env:
        - name: JAVA_OPTS
          value: "-Xms256m -Xmx384m -XX:+UseContainerSupport"
EOF

# 2. Gerar carga e observar throttling
kubectl run load-gen --image=busybox --rm -it -- \
  sh -c "while true; do wget -qO- http://jvm-lab/api/checkout; done"

# 3. Monitorar throttling em tempo real
watch -n 2 "kubectl exec jvm-lab -- cat /sys/fs/cgroup/cpu/cpu.stat"

# 4. Configurar VPA em modo recomendação apenas
kubectl apply -f vpa-jvm-lab.yml

# 5. Aguardar 10 minutos de carga e ver recomendações
kubectl describe vpa jvm-lab-vpa

# 6. Aplicar HPA com métricas de RPS
kubectl autoscale deployment jvm-lab --cpu-percent=70 --min=2 --max=10

# 7. Aumentar carga e observar scale-out
kubectl run load-gen-2 --image=busybox --rm -it -- \
  sh -c "for i in \$(seq 1 1000); do wget -qO- http://jvm-lab/api/checkout & done; wait"

kubectl get hpa jvm-lab --watch
```

---

## 8. Erros Comuns e Como Evitá-los

### 1. Pod sem resources definidos (BestEffort QoS)

**Problema:** Pod sem nenhum `requests` nem `limits` tem QoS class "BestEffort" — é o primeiro a ser evicted quando o nó tem pressão de memória, mesmo que ainda tenha memória disponível.

Nota: definir apenas `limits` sem `requests` explícitos NÃO resulta em BestEffort — o Kubernetes copia automaticamente os `limits` para `requests`, resultando em QoS "Guaranteed". BestEffort só ocorre quando NENHUM resource é definido (nem requests nem limits).

**Solução:** Sempre definir `requests`. Para QoS "Guaranteed" (o mais seguro), definir `requests == limits`.

### 2. Não configurar `-XX:+UseContainerSupport`

**Problema:** JVM calcula heap baseado na RAM física do nó (ex: 64GB) em vez dos limites do cgroup (ex: 2GB). O heap vai de 64GB × 25% = 16GB — causa OOMKilled imediato.

**Solução:** `-XX:+UseContainerSupport` (padrão desde JDK 11). Verificar: `java -XX:+PrintFlagsFinal -version | grep Container`.

### 3. HPA reagindo a CPU de GC

**Problema:** GC Full collection usa 100% de CPU por 2 segundos → HPA interpreta como sobrecarga → adiciona pods → GC termina → pods desnecessários por 5 minutos de stabilization window.

**Solução:** Usar RPS ou latência como métrica de HPA em vez de CPU. Ou aumentar `stabilizationWindowSeconds` para scale-up.

### 4. Pod Disruption Budget ausente

**Problema:** Durante rolling update com minReplicas=1, todos os pods antigos são terminados antes dos novos ficarem Ready → downtime.

**Solução:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout-pdb
spec:
  minAvailable: 2    # pelo menos 2 pods sempre disponíveis durante disrupção
  selector:
    matchLabels:
      app: checkout-service
```

---

## 9. Conexões com Outros Módulos

- **4.1.3 (Capacity Planning):** Projeta o número de réplicas necessário, que o HPA gerencia dinamicamente
- **4.2.3 (Cache):** Cache warming pós-startup afeta o tempo até Ready e influencia o minReadySeconds do Deployment
- **4.3.2 (Cloud Performance):** Escolha do instance type define os limits máximos de resources disponíveis
- **4.4.2 (Performance Culture):** Resources mal dimensionados são descobertos em revisões de performance

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Resources devem ser dimensionados via profiling real (JFR, async-profiler), não por estimativa
- `-XX:+UseContainerSupport` é obrigatório para JVM em containers desde JDK 11
- HPA baseado em métricas customizadas (RPS, latência, fila) é mais eficaz do que CPU para serviços JVM
- CPU throttling (CFS) é um gargalo invisível que pode causar P99 elevado sem aparente sobrecarga
- Pod Disruption Budget e Topology Spread são fundamentais para disponibilidade em operações de manutenção

**Próximo módulo:** 4.3.2 — Performance em Cloud: AWS JVM Tuning e Otimização de Custo abordará como as escolhas de infraestrutura cloud afetam diretamente a performance e o custo-benefício de sistemas JVM.
