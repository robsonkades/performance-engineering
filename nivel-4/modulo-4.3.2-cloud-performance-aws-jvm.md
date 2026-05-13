# Módulo 4.3.2 — Performance em Cloud: AWS JVM Tuning e Otimização de Custo

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Selecionar instance types AWS para workloads JVM com base em características de memória, CPU e rede
- Configurar JVM flags específicas para ambientes cloud com foco em predictability e custo
- Identificar e eliminar gargalos de performance introduzidos por storage EBS e S3
- Implementar Spot Instances para workloads tolerantes a interrupção com failover gracioso
- Calcular TCO (Total Cost of Ownership) de diferentes estratégias de compute para workloads JVM

**Pré-requisitos:** Módulos 1.7.1 (Linux/OS para JVM), 4.3.1 (Kubernetes performance)

---

## 2. Seleção de Instance Type para JVM

### Famílias de instance types e seus trade-offs

```
Compute-optimized (c-series: c6i, c7g):
  ✓ Alta frequência de clock (3.5GHz+)
  ✓ Ideal para: JIT-heavy, CPU-bound, baixa latência
  ✗ Menos memória por vCPU (2:1 ratio)
  Exemplo: checkout-service, payment-processing

Memory-optimized (r-series: r6i, r7g):
  ✓ Alto ratio memória/vCPU (8:1 ou 16:1)
  ✓ Ideal para: grandes heaps, caches em memória, analytics
  ✗ CPU menos potente para o custo
  Exemplo: trading-engine com heap de 64GB, cache service

General purpose (m-series: m6i, m7g):
  ✓ Balanceado (4:1 memória/vCPU)
  ✓ Ideal para: microserviços padrão, APIs REST
  Exemplo: maioria dos microserviços

Graviton (g-series: c7g, m7g, r7g):
  ✓ 20-40% melhor price-performance que x86
  ✓ ARM Neoverse N1 — excelente para throughput
  ✗ JNI libs precisam ser recompiladas (ARM)
  ✗ Verificar compatibilidade de dependências nativas
  Exemplo: qualquer workload Java puro (sem JNI nativo x86)

Storage-optimized (i-series: i4i):
  ✓ NVMe local de alta velocidade
  ✓ Ideal para: GC logs locais, RocksDB, Kafka
  Exemplo: Kafka brokers, Elasticsearch
```

### Calculadora de instance selection

```python
# aws_instance_selector.py

from dataclasses import dataclass
from typing import List

@dataclass
class InstanceType:
    name: str
    vcpus: int
    memory_gb: float
    network_gbps: float
    on_demand_hourly_usd: float
    graviton: bool = False
    
    @property
    def memory_vcpu_ratio(self) -> float:
        return self.memory_gb / self.vcpus
    
    @property
    def cost_per_gb_ram_hourly(self) -> float:
        return self.on_demand_hourly_usd / self.memory_gb
    
    @property
    def cost_per_vcpu_hourly(self) -> float:
        return self.on_demand_hourly_usd / self.vcpus


@dataclass
class WorkloadProfile:
    heap_required_gb: float
    cpu_cores_required: float
    memory_cpu_bound: str   # "memory", "cpu", ou "balanced"
    requires_native_x86: bool = False   # JNI, native agents que exigem x86


AWS_INSTANCES = [
    InstanceType("c6i.xlarge",   4, 8,   12.5, 0.170),
    InstanceType("c6i.2xlarge",  8, 16,  12.5, 0.340),
    InstanceType("c6i.4xlarge", 16, 32,  12.5, 0.680),
    InstanceType("c7g.xlarge",   4, 8,   12.5, 0.145, graviton=True),
    InstanceType("c7g.2xlarge",  8, 16,  12.5, 0.290, graviton=True),
    InstanceType("m6i.xlarge",   4, 16,  12.5, 0.192),
    InstanceType("m6i.2xlarge",  8, 32,  12.5, 0.384),
    InstanceType("m7g.xlarge",   4, 16,  12.5, 0.163, graviton=True),
    InstanceType("m7g.2xlarge",  8, 32,  12.5, 0.326, graviton=True),
    InstanceType("r6i.xlarge",   4, 32,  12.5, 0.252),
    InstanceType("r6i.2xlarge",  8, 64,  12.5, 0.504),
    InstanceType("r7g.xlarge",   4, 32,  12.5, 0.214, graviton=True),
    InstanceType("r7g.2xlarge",  8, 64,  12.5, 0.428, graviton=True),
]

def recommend_instance(workload: WorkloadProfile, pods_per_node: int = 4) -> List[dict]:
    """Recomenda instances para um workload JVM específico."""
    
    # Memória necessária no nó (pods × heap + OS overhead)
    min_memory = (workload.heap_required_gb * 1.4 * pods_per_node)  # 40% overhead JVM
    min_vcpus = workload.cpu_cores_required * pods_per_node * 1.3   # 30% buffer
    
    candidates = []
    for instance in AWS_INSTANCES:
        if instance.memory_gb < min_memory:
            continue
        if instance.vcpus < min_vcpus:
            continue
        if workload.requires_native_x86 and instance.graviton:
            continue
        
        # Score: menor custo por requisito atendido é melhor
        memory_util = min_memory / instance.memory_gb
        cpu_util = min_vcpus / instance.vcpus
        utilization = (memory_util + cpu_util) / 2
        
        # Penalidade se a instance é muito grande (recursos desperdiçados)
        waste_penalty = 1 + (1 - utilization) * 0.5
        effective_cost = instance.on_demand_hourly_usd * waste_penalty
        
        graviton_note = " (Graviton ARM)" if instance.graviton else ""
        
        candidates.append({
            "instance": instance.name + graviton_note,
            "vcpus": instance.vcpus,
            "memory_gb": instance.memory_gb,
            "on_demand_hourly": instance.on_demand_hourly_usd,
            "monthly_on_demand": instance.on_demand_hourly_usd * 730,
            "memory_utilization": memory_util,
            "cpu_utilization": cpu_util,
            "effective_cost_score": effective_cost,
        })
    
    # Ordena por custo efetivo
    return sorted(candidates, key=lambda x: x["effective_cost_score"])


# Exemplo: serviço com 3GB de heap, 2 cores, 4 pods por nó
workload = WorkloadProfile(
    heap_required_gb=3.0,
    cpu_cores_required=2.0,
    memory_cpu_bound="balanced",
)

recommendations = recommend_instance(workload, pods_per_node=4)
print("=== Recomendações de Instance ===")
print(f"{'Instance':25} {'vCPUs':>6} {'RAM':>8} {'$/hora':>8} {'$/mês':>8} {'Util Mem':>10}")
print("-" * 75)
for r in recommendations[:8]:
    print(f"{r['instance']:25} {r['vcpus']:>6} {r['memory_gb']:>7.0f}G "
          f"${r['on_demand_hourly']:>7.3f} ${r['monthly_on_demand']:>7.0f} "
          f"{r['memory_utilization']:>9.0%}")
```

---

## 3. JVM Flags para Ambientes Cloud

### Otimizações específicas para cloud (AWS/GCP/Azure)

```bash
# Configuração JVM otimizada para containers em cloud

JAVA_OPTS="\
  # Container awareness (obrigatório desde JDK 11)
  -XX:+UseContainerSupport \
  -XX:MaxRAMPercentage=75.0 \
  -XX:InitialRAMPercentage=50.0 \
  
  # GC para cloud (previsibilidade > throughput)
  -XX:+UseZGC \
  -XX:+ZGenerational \
  -XX:MaxGCPauseMillis=10 \
  
  # JIT: warmup mais rápido para Spot Instances
  -XX:+TieredCompilation \
  -XX:CICompilerCount=4 \
  
  # Code cache: cloud tem menos memória que bare-metal tipicamente
  -XX:ReservedCodeCacheSize=256m \
  
  # Startup: CDS para inicialização mais rápida
  -XX:SharedArchiveFile=/app/app.jsa \
  
  # Observabilidade
  -XX:+FlightRecorder \
  -XX:StartFlightRecording=name=continuous,disk=true,maxsize=512m,maxage=1h \
  -XX:FlightRecorderOptions=repository=/var/log/jfr \
  
  # Diagnóstico de OOM (automático)
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/heapdump.hprof \
  -XX:+ExitOnOutOfMemoryError \
  
  # Safepoints (importante para cloud com TS instável)
  -XX:+UseCountedLoopSafepoints \
  -XX:LoopStripMiningIter=1000 \
  
  # NUMA (multi-socket — menos comum em cloud mas existe em bare-metal e r5n)
  # -XX:+UseNUMA \   # Descomente apenas se o nó for multi-socket
"
```

### Configuração para Graviton (ARM64)

```bash
# JVM flags específicas para ARM/Graviton

JAVA_OPTS_GRAVITON="\
  $JAVA_OPTS \
  
  # Graviton tem caches L1/L2 maiores — JIT pode ser mais agressivo
  -XX:InlineSmallCode=2000 \
  
  # ARM não tem TSO como x86 — barriers podem ter custo diferente
  # ZGC e G1GC são bem otimizados para ARM
  -XX:+UseZGC \
  
  # Verificar: async-profiler funciona em ARM com --all-user
  # hsdis precisa de versão ARM para PrintAssembly
"

# Verificar arquitetura no container
java -XshowSettings:all -version 2>&1 | grep arch
```

---

## 4. EBS Performance: Storage para JVM

### O impacto do EBS na JVM

GC logs, heap dumps, JFR recordings — todos dependem de I/O de disco. EBS tem latência de 1–3ms (vs NVMe local < 0.1ms), mas é mais confiável e persistente.

```bash
# Configurações EBS para workloads JVM

# 1. Usar gp3 em vez de gp2 (mesmo custo, mais previsível)
# gp2: burst de IOPS depende de créditos (pode throttle!)
# gp3: baseline garantido de 3000 IOPS, configurável até 16000

# 2. Separar volumes por função:
# /var/log/jfr   → gp3, 3000 IOPS (sequential write only)
# /var/log       → gp3, 3000 IOPS
# /tmp           → instance store NVMe (se disponível) — mais rápido

# 3. JVM flags para minimizar I/O de GC:
# -Xlog:gc*:file=/var/log/jfr/gc.log:time,uptime:filecount=5,filesize=50m
# Rotação automática evita disco cheio

# Verificar performance do EBS em tempo real:
iostat -x 1 | grep -E "Device|nvme|xvd"
# Atenção em: %util > 70% = gargalo de storage
```

```java
// StoragePerformanceTest.java — mede latência de I/O para calibrar configurações

import java.io.*;
import java.nio.*;
import java.nio.channels.*;
import java.nio.file.*;

public class StoragePerformanceTest {
    
    public static void main(String[] args) throws IOException {
        String testPath = args.length > 0 ? args[0] : "/tmp/io-test";
        int fileSizeMB = 100;
        int bufferSizeKB = 256;
        
        System.out.printf("Testando I/O em %s (arquivo de %dMB, buffer de %dKB)%n",
            testPath, fileSizeMB, bufferSizeKB);
        
        // Write sequencial (simula GC log / JFR recording)
        byte[] buffer = new byte[bufferSizeKB * 1024];
        new java.util.Random().nextBytes(buffer);
        
        long start = System.nanoTime();
        try (FileOutputStream fos = new FileOutputStream(testPath + "/write-test")) {
            for (int i = 0; i < fileSizeMB * 1024 / bufferSizeKB; i++) {
                fos.write(buffer);
            }
            fos.getFD().sync();  // força flush para storage (simula durabilidade)
        }
        long writeMs = (System.nanoTime() - start) / 1_000_000;
        
        System.out.printf("Write sequencial: %dMB em %dms → %.1f MB/s%n",
            fileSizeMB, writeMs, (double)fileSizeMB / writeMs * 1000);
        
        // Read sequencial (simula leitura de heap dump)
        start = System.nanoTime();
        try (FileInputStream fis = new FileInputStream(testPath + "/write-test")) {
            while (fis.read(buffer) != -1) {}
        }
        long readMs = (System.nanoTime() - start) / 1_000_000;
        
        System.out.printf("Read sequencial: %dMB em %dms → %.1f MB/s%n",
            fileSizeMB, readMs, (double)fileSizeMB / readMs * 1000);
        
        // Latência de escrita individual (simula flush do GC log)
        int randomWriteCount = 1000;
        start = System.nanoTime();
        try (RandomAccessFile raf = new RandomAccessFile(testPath + "/latency-test", "rw")) {
            for (int i = 0; i < randomWriteCount; i++) {
                raf.write(buffer, 0, 4096);  // 4KB write (GC log entry típica)
                raf.getFD().sync();           // flush
            }
        }
        long randomWriteMs = (System.nanoTime() - start) / 1_000_000;
        
        System.out.printf("Sync writes: %d × 4KB em %dms → %.2fms por write%n",
            randomWriteCount, randomWriteMs, (double)randomWriteMs / randomWriteCount);
        System.out.printf("  Recomendação: GC log em disco com >5ms por sync pode impactar GC pauses%n");
        
        // Cleanup
        Files.deleteIfExists(Path.of(testPath + "/write-test"));
        Files.deleteIfExists(Path.of(testPath + "/latency-test"));
    }
}
```

---

## 5. Spot Instances para JVM: Failover Gracioso

Spot Instances custam 60–90% menos que On-Demand, mas podem ser interrompidas com 2 minutos de aviso.

```java
// SpotInterruptionHandler.java — lida com interrupção de Spot com 2min de aviso

import java.net.http.*;
import java.net.URI;
import java.util.concurrent.*;

public class SpotInterruptionHandler {
    
    private static final String IMDS_SPOT_INTERRUPTION = 
        "http://169.254.169.254/latest/meta-data/spot/interruption-action";
    private static final String IMDS_TOKEN_URL = 
        "http://169.254.169.254/latest/api/token";
    
    private final ScheduledExecutorService scheduler = 
        Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r, "spot-monitor");
            t.setDaemon(true);
            return t;
        });
    
    private volatile boolean interruptionDetected = false;
    private final List<Runnable> shutdownHooks = new CopyOnWriteArrayList<>();
    
    public void startMonitoring() {
        // Verifica a cada 5 segundos (AWS atualiza o IMDS com 2min de antecedência)
        scheduler.scheduleAtFixedRate(this::checkSpotInterruption, 0, 5, TimeUnit.SECONDS);
        System.out.println("[SpotMonitor] Monitorando interrupção de Spot Instance");
    }
    
    private void checkSpotInterruption() {
        try {
            HttpClient client = HttpClient.newHttpClient();
            
            // IMDSv2: obter token primeiro
            String token = client.send(
                HttpRequest.newBuilder(URI.create(IMDS_TOKEN_URL))
                    .PUT(HttpRequest.BodyPublishers.noBody())
                    .header("X-aws-ec2-metadata-token-ttl-seconds", "21600")
                    .timeout(java.time.Duration.ofSeconds(1))
                    .build(),
                HttpResponse.BodyHandlers.ofString()
            ).body();
            
            // Verificar interrupção
            var response = client.send(
                HttpRequest.newBuilder(URI.create(IMDS_SPOT_INTERRUPTION))
                    .header("X-aws-ec2-metadata-token", token)
                    .timeout(java.time.Duration.ofSeconds(1))
                    .build(),
                HttpResponse.BodyHandlers.ofString()
            );
            
            if (response.statusCode() == 200 && !interruptionDetected) {
                interruptionDetected = true;
                System.out.println("[SpotMonitor] INTERRUPÇÃO DETECTADA! Iniciando graceful shutdown...");
                initiateGracefulShutdown();
            }
            
        } catch (Exception e) {
            // Timeout ou 404 = sem interrupção pendente. Normal.
        }
    }
    
    public void addShutdownHook(Runnable hook) {
        shutdownHooks.add(hook);
    }
    
    private void initiateGracefulShutdown() {
        Thread shutdownThread = new Thread(() -> {
            // 1. Parar de receber novas requisições (Kubernetes health check falha)
            System.out.println("[SpotMonitor] Marcando pod como not-ready");
            // Implementação: retornar 503 no health check endpoint
            
            // 2. Aguardar requisições em andamento terminarem (máx 90s dos 120s disponíveis)
            System.out.println("[SpotMonitor] Aguardando requisições em andamento (máx 90s)");
            try {
                Thread.sleep(90_000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            
            // 3. Executar hooks de shutdown (flush de cache, commits de transação, etc.)
            for (Runnable hook : shutdownHooks) {
                try {
                    hook.run();
                } catch (Exception e) {
                    System.err.println("[SpotMonitor] Hook de shutdown falhou: " + e.getMessage());
                }
            }
            
            System.out.println("[SpotMonitor] Graceful shutdown completo");
        }, "graceful-shutdown");
        
        shutdownThread.setDaemon(false);  // Mantém JVM viva durante shutdown
        shutdownThread.start();
    }
}
```

### Estratégia de mixed fleet (On-Demand + Spot)

```yaml
# mixed-fleet-deployment.yml — 70% Spot, 30% On-Demand

apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-service
spec:
  replicas: 10
  template:
    spec:
      # Termination grace period ≥ 120s (tempo de aviso Spot)
      terminationGracePeriodSeconds: 120
      
      # Tenta Spot primeiro, fallback para On-Demand
      nodeSelector:
        eks.amazonaws.com/capacity-type: SPOT  # EKS Managed Node Group
      
      # Toleração para nós Spot que podem ter taints
      tolerations:
        - key: "eks.amazonaws.com/capacity-type"
          value: "SPOT"
          effect: "NoSchedule"

---
# Node Group misto no eksctl
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
spec:
  managedNodeGroups:
    - name: mixed-ng
      instanceTypes: ["c6i.2xlarge", "c7g.2xlarge", "m6i.xlarge", "m7g.xlarge"]
      spot: true
      minSize: 3    # mínimo On-Demand implícito
      desiredCapacity: 10
      maxSize: 50
```

---

## 6. Otimização de Custo com Dados

### Calculando ROI de mudanças de instance type

```python
# cost_optimizer.py

from dataclasses import dataclass
from typing import Optional

@dataclass
class ComputeCostAnalysis:
    service: str
    current_instance: str
    current_instance_hourly: float
    current_replicas: int
    
    proposed_instance: str
    proposed_instance_hourly: float
    proposed_replicas: int
    
    hours_per_month: float = 730.0
    
    @property
    def current_monthly_cost(self) -> float:
        return self.current_instance_hourly * self.current_replicas * self.hours_per_month
    
    @property
    def proposed_monthly_cost(self) -> float:
        return self.proposed_instance_hourly * self.proposed_replicas * self.hours_per_month
    
    @property
    def monthly_savings(self) -> float:
        return self.current_monthly_cost - self.proposed_monthly_cost
    
    @property
    def savings_pct(self) -> float:
        return self.monthly_savings / self.current_monthly_cost
    
    def report(self, performance_delta_pct: Optional[float] = None) -> str:
        perf_note = ""
        if performance_delta_pct is not None:
            direction = "melhoria" if performance_delta_pct > 0 else "regressão"
            perf_note = f"\n  Performance: {abs(performance_delta_pct):.1f}% de {direction}"
        
        return f"""
=== Cost Analysis: {self.service} ===
Atual:    {self.current_instance} × {self.current_replicas} = ${self.current_monthly_cost:,.0f}/mês
Proposto: {self.proposed_instance} × {self.proposed_replicas} = ${self.proposed_monthly_cost:,.0f}/mês
Economia: ${self.monthly_savings:,.0f}/mês ({self.savings_pct:.1%}){perf_note}
Economia anual: ${self.monthly_savings * 12:,.0f}
"""


# Exemplo: migração de c6i para c7g (Graviton)
analysis = ComputeCostAnalysis(
    service="checkout-service",
    current_instance="c6i.2xlarge",
    current_instance_hourly=0.340,
    current_replicas=20,
    proposed_instance="c7g.2xlarge",
    proposed_instance_hourly=0.290,
    proposed_replicas=18,  # Graviton é ~10-15% mais eficiente
)
print(analysis.report(performance_delta_pct=5.0))  # 5% de melhoria de throughput

# Output esperado:
# Atual:    c6i.2xlarge × 20 = $4,964/mês
# Proposto: c7g.2xlarge × 18 = $3,814/mês
# Economia: $1,150/mês (23.2%)
# Performance: 5.0% de melhoria
# Economia anual: $13,800
```

---

## 7. Laboratório Prático

### Lab 4.3.2: JVM Performance em EC2 vs Graviton

```bash
# Comparativo c6i.2xlarge (x86) vs c7g.2xlarge (ARM/Graviton)

# 1. Setup em ambas as instances
sudo yum install -y java-21-amazon-corretto

# 2. Verificar frequência de CPU
lscpu | grep "CPU MHz\|Model name"

# 3. Rodar JMH benchmark em ambas
java -jar benchmarks.jar -f 3 -wi 5 -i 10 \
    -rff results-$(uname -m).csv \
    -rf csv \
    org.benchmark.*

# 4. Comparar resultados
python3 -c "
import csv
x86_results = list(csv.DictReader(open('results-x86_64.csv')))
arm_results = list(csv.DictReader(open('results-aarch64.csv')))

for x, a in zip(x86_results, arm_results):
    if x['Benchmark'] == a['Benchmark']:
        x_score = float(x['Score'])
        a_score = float(a['Score'])
        diff = (a_score - x_score) / x_score * 100
        print(f\"{x['Benchmark'][-40:]}: {diff:+.1f}% (Graviton vs x86)\")
"

# 5. Medir GC behavior em cada arquitetura
java -Xmx2g -XX:+UseZGC -XX:+ZGenerational \
     -Xlog:gc*:file=gc-$(uname -m).log:time,uptime \
     -jar load-generator.jar

# 6. Comparar GC pauses
python3 -c "
import re
for arch in ['x86_64', 'aarch64']:
    with open(f'gc-{arch}.log') as f:
        pauses = [float(m.group(1)) for m in 
                  (re.search(r'Pause.*?(\d+\.\d+)ms', line) for line in f)
                  if m]
    if pauses:
        import statistics
        print(f'{arch}: P99={sorted(pauses)[int(len(pauses)*0.99)]:.1f}ms, '
              f'P50={statistics.median(pauses):.1f}ms, n={len(pauses)}')
"
```

---

## 8. Erros Comuns e Como Evitá-los

### 1. Migrar para Graviton sem testar dependências nativas

**Problema:** `UnsatisfiedLinkError` em produção porque uma lib JNI foi compilada para x86.

**Solução:** Inventariar TODAS as dependências nativas antes da migração. Comum ofensores: async-profiler (tem ARM build), hsdis, alguns JDBC drivers, JNI de SIMD personalizado.

### 2. Subestimar o custo de EBS throughput

**Problema:** Aplicação com muita escrita (GC logs verbosos, JFR contínuo, heap dumps automáticos) esgota o throughput de gp2 e entra em throttling.

**Solução:** Migrar para gp3 (throughput configurável), desabilitar GC logging verboso em produção, ou redirecionar JFR para S3 assincronamente.

### 3. Spot Instance sem termination handler

**Problema:** Pod Spot é terminado no meio de uma transação financeira sem flush de estado.

**Solução:** Sempre implementar SIGTERM handler com graceful shutdown de pelo menos 90s. Testar com `aws ec2 describe-spot-instance-requests` e `kill -SIGTERM` manual.

### 4. Usar Reserved Instances sem baseline de consumo

**Problema:** Comprar RI de 1 ano para 50 instâncias, mas workload é sazonal (Black Friday tem 200 instâncias, off-season tem 20).

**Solução:** Reserved Instances apenas para o baseline estável. Variação sazonal = On-Demand ou Spot.

### 5. Não configurar `MaxRAMPercentage` em containers

**Problema:** JVM calcula heap como 25% do limite do container (default), mas containers memory-optimized com 64GB têm heap de 16GB quando a aplicação precisaria de 48GB.

**Solução:** `-XX:MaxRAMPercentage=75.0` para usar 75% do limit do container para heap.

---

## 9. Conexões com Outros Módulos

- **4.3.1 (Kubernetes):** Instance type determina os limits máximos configuráveis nos pods
- **4.3.3 (Database):** RDS instance selection segue lógica similar à de compute
- **4.4.2 (Performance Culture):** Custo como métrica de eficiência de performance (performance por dólar)
- **3.8.1 (Startup):** CDS/CRaC são especialmente valiosos para Spot Instances com restarts frequentes

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Instance type impacta diretamente a performance JVM: frequência de clock (JIT), ratio memória/CPU (heap), rede (gRPC)
- Graviton oferece 20–40% melhor price-performance para Java puro — verificar dependências nativas antes de migrar
- `-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0` são obrigatórios para JVM em cloud containers
- Spot Instances requerem SIGTERM handler com graceful shutdown ≥ 90s e verificação de interrupção via IMDS
- Dimensionamento baseado em dados (profiling real) vs estimativa pode reduzir custo em 30–50% enquanto melhora performance

**Próximo módulo:** 4.3.3 — Database Performance para JVM: Connection Pooling, N+1, Query Optimization abordará como problemas de banco de dados são a causa raiz mais comum de regressões de performance em microserviços.
