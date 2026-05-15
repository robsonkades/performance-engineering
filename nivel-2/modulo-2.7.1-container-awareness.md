# Módulo 2.7.1 — Container Awareness: JVM em Kubernetes

## 1. Motivação

Você configura `-Xmx8g` no Deployment. O nó tem 16 GB. O pod tem `resources.limits.memory: 4Gi`. Em 10 minutos, o OOM Killer do kernel mata o processo sem aviso.

A JVM pré-JDK 10 lia os valores de `/proc/meminfo` e `/proc/cpuinfo` — que em um container retornam os valores do **nó host**, não do container. Com JDK 10+ e `UseContainerSupport` (habilitado por padrão no JDK 11+), a JVM lê os cgroups v1/v2 corretamente. Mas ainda há armadilhas sutis de ergonomia que destroem performance.

---

## 2. Modelo Mental

```
Container (Docker/K8s)
┌─────────────────────────────────────────────────────────┐
│  cgroups v2:                                             │
│  /sys/fs/cgroup/memory.max = 4 GB                       │
│  /sys/fs/cgroup/cpu.max = 200000 100000  (= 2 CPUs)     │
│                                                          │
│  JVM (JDK 21, +UseContainerSupport):                    │
│  ├── availableProcessors() = 2  (lê cpu.max)            │
│  ├── Xmx (ergonomics) = 1 GB   (25% de 4 GB)           │
│  ├── GC threads = 2            (proporcional a CPUs)    │
│  ├── ForkJoinPool.commonPool = 1 (nCPU - 1)            │
│  └── JIT compiler threads = 1                           │
│                                                          │
│  Host:                                                   │
│  /proc/meminfo: MemTotal = 64 GB  ← ignorado pelo JVM  │
│  /proc/cpuinfo: 32 cores          ← ignorado pelo JVM  │
└─────────────────────────────────────────────────────────┘
```

**Chave:** com `UseContainerSupport`, a JVM lê os limites do cgroup, não do host. Mas as ergonomias (heap automático = 25% do limite) podem ser inadequadas para seu use case.

---

## 3. Mecânica Interna

### 3.1 UseContainerSupport (JDK 10+, default ON desde JDK 11)

```bash
# Verificar se está ativo:
java -XX:+PrintFlagsFinal -version | grep UseContainerSupport
# UseContainerSupport = true  ← padrão JDK 11+

# Desabilitar (não recomendado):
-XX:-UseContainerSupport
```

**O que UseContainerSupport faz:**
- Lê `memory.limit_in_bytes` (cgroups v1) ou `memory.max` (cgroups v2)
- Lê `cpu.cfs_quota_us` / `cpu.cfs_period_us` (v1) ou `cpu.max` (v2)
- Usa esses valores para todas as ergonomias da JVM

### 3.2 Ergonomias de Heap em Container

```
Por padrão, JVM MaxHeapSize = min(25% de RAM, 256 MB) para RAM pequena
                             = 25% de RAM para RAM > 1 GB

Exemplo com limits.memory: 4Gi:
  MaxHeapSize = 25% × 4 GB = 1 GB

Esse 25% é para deixar espaço para:
  - Metaspace
  - Code Cache
  - Direct Memory (NIO buffers)
  - Stack das threads (N threads × 512 KB)
  - GC overhead
  - Outros espaços nativos

Para um container Java "puro" sem muita memória nativa: 50-70% é seguro
Para container com muitas threads ou buffers NIO: manter 25-40%
```

### 3.3 Flags de Ergonomia de Container

```bash
# Ver o que a JVM detecta do container:
java -XX:+PrintFlagsFinal -XX:+UnlockDiagnosticVMOptions \
     -Xlog:os+container=trace -version 2>&1 | grep -E "Container|cpu|memory"

# Output esperado (exemplos):
# [0.001s][trace][os,container] Memory Limit is: 4294967296  (4 GB)
# [0.001s][trace][os,container] CPU Quota: 200000, Period: 100000, CPUs: 2
# MaxHeapSize = 1073741824  (1 GB)
```

### 3.4 CPU Shares vs CPU Quota

```yaml
# Kubernetes: duas formas de limitar CPU
resources:
  requests:
    cpu: "500m"    # 0.5 CPU = cpu.shares (soft limit, não bloqueia)
  limits:
    cpu: "2"       # 2 CPUs = cpu.cfs_quota_us (hard limit, throttle!)
```

**Implicação:** a JVM usa o **limit** (quota) para calcular `availableProcessors()`. Se você colocar `cpu.limits: 2`, a JVM acha que tem 2 CPUs, dimensiona GC threads para 2, ForkJoinPool para 1, etc.

**Armadilha:** CPU throttling não para a JVM abruptamente — ela fica parada até o próximo período de scheduling (100ms). Se uma thread JIT ou GC consome mais que a cota, toda a JVM trava por até 100ms → spike de latência.

### 3.5 cgroups v1 vs v2

```bash
# Detectar qual versão o sistema usa:
stat -f --format="%T" /sys/fs/cgroup
# tmpfs → cgroups v1
# cgroup2fs → cgroups v2

# JDK 15+ tem suporte completo a cgroups v2
# JDK 11-14: v2 sem suporte → JVM lê host values!
# Se usando JDK < 15 em sistema com cgroups v2: deve usar v1 explicitamente
# ou atualizar para JDK 15+
```

### 3.6 Memória Nativa e OOM Killer

```
Total de memória do processo Java (RSS):
  Heap (Xmx)
  + Metaspace (~100-300 MB em apps médios)  
  + Code Cache (~50-250 MB)
  + Thread stacks (N_threads × 1 MB, padrão 64-bit)
  + Direct Buffers (NIO, Netty)
  + GC auxiliary data (Card Tables, RSets: ~1-3% de heap)
  + JVM internals (~50-100 MB overhead fixo)
  
Se RSS > limits.memory → OOM Killer mata o processo!
limits.memory deve ser >= Xmx × 1.5 (regra conservadora)
```

---

## 4. Observar

### Verificar ergonomias detectadas

```bash
# Em running container:
jcmd <pid> VM.flags | grep -E "MaxHeapSize|ActiveProcessorCount|GCThreads"

# Ou na startup com verbose:
java -XX:+PrintFlagsFinal 2>&1 | grep -E "MaxHeapSize|GCThreads|ParallelGCThreads"

# Ver RSS atual do processo Java:
cat /proc/<pid>/status | grep -E "VmRSS|VmPeak"
# ou: ps -o pid,rss,vsz -p <pid>
```

### JVM flags em K8s

```bash
# No container:
kubectl exec <pod> -- jcmd 1 VM.flags
kubectl exec <pod> -- jcmd 1 VM.native_memory summary
```

---

## 5. Medir

### Monitoring de memória nativa

```bash
# NMT (Native Memory Tracking) para ver detalhamento de uso:
# Adicionar na startup: -XX:NativeMemoryTracking=summary
kubectl exec <pod> -- jcmd 1 VM.native_memory summary

# Saída típica:
# Native Memory Tracking:
# Total: reserved=3.5GB, committed=2.1GB
#   Java Heap (reserved=1024MB, committed=1024MB)
#   Metaspace (reserved=384MB, committed=185MB)
#   Code Cache (reserved=240MB, committed=112MB)
#   Thread (reserved=91MB, committed=91MB)  ← N × 512KB
#   GC (reserved=28MB, committed=28MB)
```

### Prometheus metrics para memória JVM em K8s

```java
// Micrometer (Spring Boot Actuator):
// jvm.memory.used{area="heap"}
// jvm.memory.max{area="heap"}
// jvm.memory.used{area="nonheap"}  ← Metaspace + Code Cache!
// process.memory.rss  ← RSS total (precisa de JDK 14+)

// Alerta: se (jvm.memory.used[heap] + jvm.memory.used[nonheap]) > 0.8 × limits.memory
// → risco de OOM Killer
```

---

## 6. Tuning

### Configuração recomendada para container Kubernetes

```bash
# Exemplo: container com limits.memory: 2Gi

# Opção 1: Percentual do container (melhor para múltiplos tamanhos)
-XX:MaxRAMPercentage=70.0    # 70% de 2GB = ~1.4 GB heap
-XX:InitialRAMPercentage=50.0

# Opção 2: Valor fixo (mais previsível mas menos flexível)
-Xms1g -Xmx1400m

# NUNCA: -Xmx2g com limits.memory: 2Gi
# RSS total > 2GB → OOM Killer!
```

### Configuração de CPU para container

```bash
# Se cpu.limits: 2 (2 CPUs):
# JVM detecta 2 CPUs automaticamente
# Se CPU throttling está causando GC pauses:

# Aumentar cpu limits ou reduzir GC threads:
-XX:ParallelGCThreads=2        # GC threads = 2 (default com 2 CPUs)
-XX:ConcGCThreads=1            # G1 concurrent threads

# Se usando ZGC (muito sensível a CPU throttling):
-XX:ZCollectionInterval=120    # Force GC menos frequente, usando menos CPU média
```

### JVM Deployment template para K8s

```yaml
# deployment.yaml
containers:
- name: app
  image: myapp:latest
  resources:
    requests:
      memory: "1Gi"
      cpu: "500m"
    limits:
      memory: "2Gi"
      cpu: "2"
  env:
  - name: JAVA_OPTS
    value: >-
      -XX:+UseContainerSupport
      -XX:MaxRAMPercentage=70.0
      -XX:InitialRAMPercentage=50.0
      -XX:+UseG1GC
      -XX:+ExitOnOutOfMemoryError
      -XX:+HeapDumpOnOutOfMemoryError
      -XX:HeapDumpPath=/tmp/heapdump.hprof
      -XX:NativeMemoryTracking=summary
      -Xlog:gc*:file=/tmp/gc.log:time,uptime:filecount=5,filesize=20m
```

### ActiveProcessorCount override

```bash
# Caso de uso: JVM sub-dimensionando threads por causa de CPU limits baixos
# (ex: cpu.limits: 1 mas a app precisa de paralelismo)

# CUIDADO: override pode causar CPU throttling! Use com conhecimento.
-XX:ActiveProcessorCount=4   # força JVM a ver 4 CPUs independente do cgroup
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Não configurar limits no Kubernetes

```yaml
# ERRADO: sem limits, JVM usa toda a RAM do nó
resources: {}  # ou sem resources block

# A JVM lê /proc/meminfo (nó host) → ergonomia MaxHeap = 25% × 64 GB = 16 GB
# Container pode usar 16 GB → OOM Killer mata outros pods!

# CORRETO: sempre definir requests e limits
```

### Anti-pattern 2: limits.memory < Xmx

```yaml
# ERRADO: Xmx maior que o limit de memória
env:
- name: JAVA_OPTS
  value: "-Xmx4g"
resources:
  limits:
    memory: "2Gi"

# RSS = 4GB heap + 500MB non-heap > 2GB limit → OOM Killer
```

### Anti-pattern 3: Heap muito grande relativo ao limit

```yaml
# ERRADO: 90% para heap, 10% para tudo mais
-XX:MaxRAMPercentage=90.0
# Metaspace + Code Cache + threads + NIO buffers podem facilmente usar 500 MB
# Em container 2GB: 90% = 1.8 GB heap + 200 MB para o resto → apertado demais
```

### Anti-pattern 4: JDK < 11 em cgroups v2

```bash
# JDK 8 e 10: UseContainerSupport existe mas cgroups v2 não suportado
# JDK 11-14: cgroups v2 parcialmente suportado
# JDK 15+: suporte completo a cgroups v2

# Em K8s moderno (kernels > 5.10) com cgroups v2 padrão:
# JDK < 15 lê valores do host!
# SEMPRE usar JDK 21 em containers novos
```

---

## 8. War Stories

### "Pod matado com OOM mas heap nunca ficou cheio"

Um microserviço com `-Xmx2g` e `limits.memory: 2Gi` morria com OOMKilled. Análise de logs de GC mostrava heap em 60%. O OOM Killer matou o processo.

Investigação com NMT (`-XX:NativeMemoryTracking=summary`):
```
Java Heap:    2048 MB (Xmx)
Metaspace:     280 MB (muitas classes dinâmicas geradas pelo framework)
Code Cache:    245 MB (muitos métodos compilados)
Thread:        360 MB (360 threads × 1 MB, padrão 64-bit)
Direct Memory: 380 MB (Netty direct buffers)
Total RSS:    ~3.3 GB > 2 GB limit!
```

Fix: `limits.memory: 4Gi`, `MaxRAMPercentage=60` (heap = 2.4 GB), configurar Netty com menor direct buffer.

### "CPU Throttling causava GC pauses de 500ms"

Aplicação com `cpu.limits: 1` e `cpu.requests: 0.25`. GC logs mostravam pauses de 200-500ms frequentemente. Investigação: a JVM estava usando 1 CPU inteira durante GC concurrent marking — esgotando a cota de CPU do período (100ms). A JVM ficava congelada esperando o próximo período de scheduling.

Fix: aumentar `cpu.limits: 2` e usar ZGC (menos sensível a throttling por ter concurrent GC mais distribuído ao longo do tempo) ou separar a aplicação em containers com CPUs garantidas.

---

## 9. Lab Prático

```bash
#!/bin/bash
# container_awareness_lab.sh
# Demonstra como a JVM detecta limites de container

# Requer: Docker instalado
IMAGE="eclipse-temurin:21-jre"

echo "=== Container Awareness Lab ==="
echo ""

# ── Teste 1: Ver ergonomias sem limites ──────────────────────────────────
echo "=== 1. JVM sem limites de container ==="
docker run --rm $IMAGE java \
    -XX:+PrintFlagsFinal \
    -XX:+UnlockDiagnosticVMOptions \
    -version 2>&1 | grep -E "MaxHeapSize|ActiveProcessorCount" | \
    awk '{printf "  %-30s = %s\n", $1, $NF}'

echo ""

# ── Teste 2: JVM com 1 GB de memória ─────────────────────────────────────
echo "=== 2. Container com --memory=1g ==="
docker run --rm --memory=1g $IMAGE java \
    -XX:+PrintFlagsFinal \
    -version 2>&1 | grep "MaxHeapSize" | \
    awk '{printf "  MaxHeapSize = %d MB\n", $NF / (1024*1024)}'

echo ""

# ── Teste 3: Container com 2 CPUs ─────────────────────────────────────────
echo "=== 3. Container com --cpus=2 ==="
docker run --rm --cpus=2 $IMAGE java \
    -XX:+PrintFlagsFinal \
    -version 2>&1 | grep "ActiveProcessorCount" | \
    awk '{printf "  ActiveProcessorCount = %s\n", $NF}'

echo ""

# ── Teste 4: MaxRAMPercentage ──────────────────────────────────────────────
echo "=== 4. MaxRAMPercentage=75 com --memory=2g ==="
docker run --rm --memory=2g $IMAGE java \
    -XX:MaxRAMPercentage=75.0 \
    -XX:+PrintFlagsFinal \
    -version 2>&1 | grep "MaxHeapSize" | \
    awk '{printf "  MaxHeapSize = %d MB (75%% de 2 GB = ~1.5 GB)\n", $NF / (1024*1024)}'

echo ""

# ── Teste 5: NMT Summary ──────────────────────────────────────────────────
echo "=== 5. NMT Summary em container 1g/1CPU ==="
docker run --rm --memory=1g --cpus=1 $IMAGE java \
    -XX:MaxRAMPercentage=70.0 \
    -XX:NativeMemoryTracking=summary \
    -XX:+PrintNMTStatistics \
    -version 2>&1 | grep -A 20 "Native Memory Tracking"

echo ""
echo "✓ Lab concluído."
echo ""
echo "Próximos passos:"
echo "  - Testar com JDK < 15 para ver diferença em cgroups v2"
echo "  - Monitorar RSS com: docker stats <container>"
echo "  - Ver CPU throttling: cat /sys/fs/cgroup/cpu/cpu.stat | grep throttled"
```

**Se não tiver Docker,** execute localmente com argumentos manuais:

```bash
# Simular comportamento de container com limites manuais:
java -XX:MaxRAMPercentage=70.0 \
     -XX:ActiveProcessorCount=2 \
     -XX:+PrintFlagsFinal \
     -version 2>&1 | grep -E "MaxHeapSize|ActiveProcessorCount"
```

---

## 10. Leitura Canônica

- **JDK-8146115** — UseContainerSupport — JDK 10 (inicial), default ON no JDK 11
- **JDK-8230305** — cgroups v2 full support — JDK 15
- **Kubernetes docs** — "Resource Management for Pods and Containers"
- **Red Hat** — "Java inside Docker" series — análise detalhada de ergonomias por JDK version
- **`java -XshowSettings:all`** — veja todas as configurações que a JVM detectou

---

## 11. Auto-Avaliação

1. O que `UseContainerSupport` muda no comportamento da JVM?
2. Por que `-Xmx2g` com `limits.memory: 2Gi` causa OOMKilled?
3. Qual é a diferença entre `MaxRAMPercentage` e `-Xmx` para containers?
4. Como CPU throttling pode causar GC pause spikes de 200-500ms?
5. Por que você deve usar JDK 15+ em Kubernetes moderno?

<details>
<summary>Gabarito</summary>

1. `UseContainerSupport` faz a JVM ler os limites de cgroup (memória e CPU) em vez de `/proc/meminfo` e `/proc/cpuinfo` do host. Sem isso, a JVM vê toda a memória do nó host (ex: 64 GB) e configura heap e threads para o nó, não para o container.

2. RSS total do processo Java = heap (2 GB) + Metaspace (~200-300 MB) + Code Cache (~100-200 MB) + threads (~50-200 MB) + buffers NIO + JVM internals. Isso facilmente totaliza 2.8-3.5 GB. Com `limits.memory: 2Gi`, qualquer acesso que force o RSS além de 2 GB resulta em OOM Killer.

3. `MaxRAMPercentage` é relativo ao limite de memória do container e é flexível — se você mudar o limite do container, o heap ajusta automaticamente. `-Xmx` é absoluto — se o container tem 4 GB mas você escreveu `-Xmx2g`, a JVM usa 2 GB independente do container. `MaxRAMPercentage` é preferível em ambientes dinâmicos onde o mesmo Dockerfile roda em múltiplos tamanhos de container.

4. CPU throttling: o kernel Linux limita cada container a uma cota de CPU por período (default: 100ms). Se a JVM usa mais CPU do que a cota permite (ex: GC consume 2 CPUs mas limite é 1 CPU), o kernel congela o processo até o início do próximo período. Congelamentos de 100ms = GC pause spike de 100-500ms, mesmo que o GC em si seja rápido.

5. Kernels modernos (5.10+) e Kubernetes moderno usam cgroups v2 por padrão. JDK < 15 não tem suporte completo a cgroups v2 — nesses casos, a JVM volta a ler valores do host (`/proc/meminfo`, `/proc/cpuinfo`), ignorando completamente os limites do container. JDK 15+ implementa suporte completo a cgroups v2.

</details>
