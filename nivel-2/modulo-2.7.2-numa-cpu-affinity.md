# Módulo 2.7.2 — NUMA e CPU Affinity

## 1. Motivação

Servidores modernos com 2+ sockets físicos têm uma propriedade crítica: acessar RAM do socket remoto é 40-80% mais lento que acessar RAM local. Isso é **NUMA** (Non-Uniform Memory Access). Uma JVM com heap de 64 GB rodando em servidor NUMA de 2 sockets pode ter metade de seu heap em memória "remota" — resultando em latência de GC imprevisível e throughput reduzido.

---

## 2. Modelo Mental

```
Servidor NUMA (2 sockets):

  Socket 0 (NUMA node 0)          Socket 1 (NUMA node 1)
  ┌─────────────────────┐          ┌─────────────────────┐
  │  CPU 0-15           │          │  CPU 16-31           │
  │  L3 Cache: 32 MB    │          │  L3 Cache: 32 MB     │
  │  RAM: 64 GB         │◄──QPI/──►│  RAM: 64 GB          │
  │  (local: ~70 ns)    │  UPI     │  (local: ~70 ns)     │
  └─────────────────────┘          └─────────────────────┘
         ▲                                  │
         │ acesso remoto                    │
         │ ~120 ns (70% mais lento!)        │
         └──────────────────────────────────┘

JVM heap sem NUMA awareness:
- Alocação: mmap() → kernel distribui páginas em ambos os nodes
- Thread no socket 0 acessa objeto no socket 1: 120 ns em vez de 70 ns
- GC threads no socket 0 varrem heap no socket 1: remote memory access!
```

---

## 3. Mecânica Interna

### 3.1 Detectar topologia NUMA

```bash
# Verificar se o sistema é NUMA:
numactl --hardware
# output: "available: 2 nodes (0-1)"
# Se "available: 1 node": sistema UMA (sem NUMA) → seção irrelevante

lscpu | grep NUMA
# NUMA node(s): 2
# NUMA node0 CPU(s): 0-15,32-47
# NUMA node1 CPU(s): 16-31,48-63

# Distâncias NUMA (lower = faster):
numactl --hardware | grep distances
# node 0: 10 21
# node 1: 21 10
# → acesso local = 10, acesso remoto = 21 (2.1× mais lento)
```

### 3.2 UseNUMA na JVM

```bash
# Habilitar NUMA awareness na JVM:
-XX:+UseNUMA

# O que faz:
# - Parallel GC: divide heap em regiões por NUMA node, alocações em node local
# - G1GC: distribui regiões entre nodes (limitado)
# - ZGC: suporte completo a NUMA desde JDK 14
# - Shenandoah: suporte desde JDK 15

# Verificar se está ativo:
java -XX:+PrintFlagsFinal -version 2>&1 | grep UseNUMA
```

### 3.3 numactl: controlar alocação de memória

```bash
# Forçar JVM a usar apenas um NUMA node (para apps menores que um node):
numactl --cpubind=0 --membind=0 java -jar app.jar
# → threads só em CPUs 0-15, memória só em RAM node 0

# Política interleaved (round-robin entre nodes):
numactl --interleave=all java -jar app.jar
# → memória distribuída igualmente entre todos nodes
# → elimina "hot node" mas não aproveita localidade

# Ver estatísticas de NUMA de um processo:
numastat -p <pid>
# Mostra quantas páginas em cada node para aquele processo
```

### 3.4 CPU Pinning com taskset

```bash
# Fixar processo em CPUs específicas:
taskset -c 0-15 java -jar app.jar  # só CPUs 0-15 (socket 0)

# Ou durante execução (sem restart):
taskset -p -c 0-15 <pid>

# Para JVM com GC: evite pinning muito restrito
# GC threads precisam de CPUs disponíveis para reduzir pause time
```

### 3.5 NUMA e GC

**G1GC com UseNUMA:**
```
UseNUMA + G1: G1 tenta alocar regiões no node local da thread alocante
Mas as regiões têm tamanho fixo (1-32 MB) e são compartilhadas
→ NUMA awareness parcial, não ideal

Melhor opção para NUMA + G1: usar numactl --membind para conter em 1 node
```

**ZGC com UseNUMA (JDK 21):**
```
ZGC tem suporte completo: cada thread aloca em seu NUMA node local
GC concurrent scanning também respeita localidade
Para heaps que cabem em um NUMA node: ZGC + membind = ideal
Para heaps > 1 NUMA node: ZGC + interleave para distribuição uniforme
```

### 3.6 Transparent Huge Pages (THP)

```bash
# THP: kernel agrupa páginas de 4KB em páginas de 2MB automaticamente
# Benefício: menos entradas TLB, menos TLB misses
# Risco: "compaction" do kernel para criar huge pages causa jitter de latência

# Ver configuração atual:
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never

# Para JVM: usar "madvise" (só onde JVM pedir, não globalmente)
echo madvise > /sys/kernel/mm/transparent_hugepage/enabled

# JVM usa THP automaticamente para heap quando disponível:
-XX:+UseTransparentHugePages  # (Linux only, JDK 11+)

# Para K8s: usar GKE/EKS HugePages feature gates para THP por pod
```

---

## 4. Observar

### Detectar NUMA misses em produção

```bash
# perf stat com eventos NUMA:
perf stat -e numa_miss,node-loads,node-stores -p <pid>

# numastat por processo:
numastat -p <pid>
# numa_hit: accesses served from local node (bom!)
# numa_miss: accesses served from remote node (ruim!)

# Ratio numastat: numa_miss / (numa_hit + numa_miss) → menor é melhor
# > 30% de numa_miss = problema significativo
```

### Verificar binding atual

```bash
# Ver affinity atual do processo:
taskset -p <pid>
# "pid 12345's current affinity mask: 0xffffffff" = todos CPUs (sem binding)

# Ver NUMA policy do processo:
cat /proc/<pid>/status | grep Cpus_allowed
```

---

## 5. Medir

### Microbenchmark: local vs remote NUMA access

```bash
# Ferramentas de benchmark NUMA:
# mbw (memory bandwidth benchmark)
mbw 512  # benchmark de bandwidth de 512 MB

# numactl pode forçar acessos locais vs remotos para medir delta:
numactl --membind=0 java -cp bench.jar MemBandwidthBench
numactl --membind=1 java -cp bench.jar MemBandwidthBench  # acessa node remoto
# Diferença = custo real de remote NUMA access no seu hardware
```

### Perfil de memória NUMA com async-profiler

```bash
# Amostrar eventos de memoria NUMA:
./profiler.sh -e mem:numa_miss -d 60 -f numa.html <pid>
# Mostra quais métodos Java geram mais NUMA misses
```

---

## 6. Tuning

### Estratégia para servidor com 2 NUMA nodes

```bash
# Se app cabe em 1 NUMA node (heap < 64 GB em servidor com 64 GB/node):
numactl --cpubind=0 --membind=0 java \
    -Xms60g -Xmx60g \
    -XX:+UseZGC \
    -XX:+UseNUMA \
    -jar app.jar

# Se app precisa de 2 nodes (heap grande):
numactl --interleave=all java \
    -Xms120g -Xmx120g \
    -XX:+UseZGC \
    -XX:+UseNUMA \
    -jar app.jar
# interleave distribui memória igualmente = previsível, mas sem localidade
```

### Multiple JVM instances para NUMA (microservices)

```bash
# Em vez de 1 JVM gigante: 2 JVMs menores, uma por NUMA node
# Instance 0: node 0
numactl --cpubind=0 --membind=0 java -Xmx30g -Dserver.port=8080 -jar app.jar &

# Instance 1: node 1
numactl --cpubind=1 --membind=1 java -Xmx30g -Dserver.port=8081 -jar app.jar &

# Load balancer distribui entre as duas instâncias
# Cada JVM tem localidade NUMA completa!
```

### GC thread pinning por NUMA node

```bash
# Com G1 e UseNUMA: GC threads são alocadas por node
# Verificar:
java -XX:+UseG1GC -XX:+UseNUMA \
     -Xlog:gc+task=info \
     -version 2>&1 | grep "GC Thread"
# Output esperado: threads distribuídas entre nodes
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Heap grande em NUMA sem UseNUMA

```bash
# ERRADO: heap de 128 GB em servidor NUMA sem awareness
java -Xmx128g -jar app.jar
# → metade do heap em RAM remota → 40-70% mais lento para acessar

# CORRETO: sempre habilitado em sistemas NUMA
java -XX:+UseNUMA -Xmx128g -jar app.jar
# E idealmente: numactl --interleave=all ou --membind=<node>
```

### Anti-pattern 2: CPU affinity muito restrito para JVM de alta throughput

```bash
# ERRADO: fixar em 2 CPUs com GC e JIT competindo
taskset -c 0-1 java -Xmx16g -jar app.jar
# GC, JIT compiler, e threads de aplicação disputam 2 CPUs
# → GC pauses longas pois GC threads são throttled

# CORRETO: deixar CPUs suficientes para GC e JIT
# Regra: nCPU >= GC_threads + JIT_threads + app_threads_ativas
```

### Anti-pattern 3: Ignorar THP compaction jitter

```bash
# THP=always: kernel faz compaction para criar huge pages → jitter de 1-10ms
# Para sistemas com SLA de latência P99 < 5ms: THP jitter é inaceitável!

# Verificar:
dmesg | grep "huge pages"  # compaction events

# Fix: THP=madvise (só onde JVM explicitamente pede)
# ou: THP=never e usar explicitamente large pages via -XX:+UseLargePages
```

### Anti-pattern 4: numastat não monitorado

```bash
# ERRADO: não monitorar NUMA miss rate em produção
# É possível ter 60% de NUMA misses sem perceber (latência alta mas não óbvio)

# CORRETO: incluir numastat na telemetria
# Script que exporta para Prometheus:
while true; do
    numastat -p <pid> | awk '/numa_miss/{print "numa_miss_total " $2}' | \
        curl -X POST http://pushgateway/metrics/job/jvm --data-binary @-
    sleep 60
done
```

---

## 8. War Stories

### "GC do G1 demorava 3× mais no servidor de produção"

Um sistema com G1GC e heap de 128 GB em servidor NUMA de 2 sockets. GC pauses de 400ms em produção vs 140ms em staging (1 socket). Diagnóstico via `numastat`:

```
numastat -p <pid>
Per-node process memory:
         Node 0      Node 1
         -------     -------
Huge     0.00 MB     0.00 MB
Heap     34.2 GB     93.8 GB  ← 73% do heap em node REMOTO!
Stack    0.0 MB      0.0 MB
```

O processo havia sido iniciado no node 1 mas sem binding, e o allocator do kernel distribuiu heap desproporcionalmente. GC threads no node 0 acessavam 93 GB remotamente durante cada GC.

Fix: `numactl --interleave=all` distribuiu igualmente → 64 GB em cada node → GC pauses caíram para 180ms (ainda maior que 1-socket, mas aceitável).

### "Migrar para instâncias por NUMA node reduziu latência P99 em 45%"

Um serviço de busca rodava como JVM única com heap de 120 GB em servidor com 2 × 64 GB. Com `numactl --interleave`, P99 de busca era 180ms.

Migração para 2 instâncias menores (60 GB cada, uma por NUMA node) com load balancer:
- P99 caiu para 98ms (45% de redução)
- Throughput aumentou 35%
- Custo: apenas ajustar configuração e load balancer — zero mudança de código

---

## 9. Lab Prático

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

/**
 * Lab: NUMA awareness - demonstração de localidade de memória
 *
 * Em sistemas NUMA (2+ sockets), executar com diferentes configurações:
 * 1. java NUMALab                              (sem binding)
 * 2. numactl --membind=0 java NUMALab          (somente node 0)
 * 3. numactl --interleave=all java NUMALab     (interleaved)
 *
 * Em sistemas UMA (1 socket): resultados devem ser similares
 */
public class NUMALab {
    
    static final int N_THREADS = Runtime.getRuntime().availableProcessors();
    static final int ARRAY_SIZE = 64 * 1024 * 1024;  // 64M longs = 512 MB
    static final long[] DATA = new long[ARRAY_SIZE];
    
    static {
        // Inicializar com padrão de acesso sequencial (pré-faults de página)
        Arrays.fill(DATA, 42L);
    }
    
    // ── Acesso sequencial: amigável a cache e TLB ─────────────────────────
    static long sequentialAccess() {
        long sum = 0;
        for (long v : DATA) sum += v;
        return sum;
    }
    
    // ── Acesso aleatório: stressante para NUMA ────────────────────────────
    static long randomAccess(Random rng) {
        long sum = 0;
        int reads = 10_000_000;
        for (int i = 0; i < reads; i++) {
            sum += DATA[rng.nextInt(ARRAY_SIZE)];
        }
        return sum;
    }
    
    // ── Acesso paralelo: divide o array entre threads ─────────────────────
    static long parallelAccess() throws Exception {
        int chunkSize = ARRAY_SIZE / N_THREADS;
        var futures = new java.util.ArrayList<Future<Long>>();
        var pool = ForkJoinPool.commonPool();
        
        for (int t = 0; t < N_THREADS; t++) {
            final int start = t * chunkSize;
            final int end = start + chunkSize;
            futures.add(pool.submit(() -> {
                long sum = 0;
                for (int i = start; i < end; i++) sum += DATA[i];
                return sum;
            }));
        }
        
        long total = 0;
        for (var f : futures) total += f.get();
        return total;
    }
    
    static long benchmark(String name, Callable<Long> task, int iterations) throws Exception {
        // Warmup
        for (int i = 0; i < 3; i++) task.call();
        
        long best = Long.MAX_VALUE;
        for (int i = 0; i < iterations; i++) {
            long t0 = System.nanoTime();
            task.call();
            long elapsed = System.nanoTime() - t0;
            best = Math.min(best, elapsed);
        }
        
        System.out.printf("%-25s: %8.1f ms  (%,.0f MB/s)%n",
            name, best / 1e6, 
            ARRAY_SIZE * 8.0 / best * 1e9 / (1024 * 1024));
        return best;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== NUMA Lab ===");
        System.out.println("CPUs: " + N_THREADS);
        System.out.println("Array: " + (ARRAY_SIZE * 8 / (1024 * 1024)) + " MB");
        
        // Detectar configuração NUMA via numactl (se disponível)
        try {
            Process p = Runtime.getRuntime().exec("numactl --show");
            String output = new String(p.getInputStream().readAllBytes());
            System.out.println("\nNUMA config:\n" + output);
        } catch (Exception e) {
            System.out.println("\n(numactl não disponível ou Windows)");
        }
        
        System.out.println();
        
        Random rng = new Random(42);
        
        // Benchmarks
        benchmark("Sequential read", () -> sequentialAccess(), 5);
        benchmark("Random read (10M)", () -> randomAccess(rng), 5);
        benchmark("Parallel read (" + N_THREADS + "t)", () -> parallelAccess(), 5);
        
        System.out.println();
        System.out.println("Execute em sistemas NUMA com diferentes políticas:");
        System.out.println("  java NUMALab                      (padrão)");
        System.out.println("  numactl --membind=0 java NUMALab   (local)");
        System.out.println("  numactl --interleave=all java NUMALab (interleaved)");
        System.out.println();
        System.out.println("Métricas NUMA após execução:");
        System.out.println("  numastat -p <pid>");
        System.out.println("  perf stat -e numa_miss -p <pid>");
    }
}
```

---

## 10. Leitura Canônica

- **`numactl` man page** — opções de binding e topologia
- **Linux NUMA documentation** — `Documentation/admin-guide/mm/numa_memory_policy.rst`
- **Intel NUMA Topology** — white papers sobre QPI/UPI latência entre sockets
- **"Systems Performance"** (Brendan Gregg) — Cap. 6: CPUs, seção sobre NUMA
- **JEP 345** — NUMA-aware memory allocation for G1 — detalhes de implementação

---

## 11. Auto-Avaliação

1. O que é NUMA e por que acesso à RAM de um socket remoto é mais lento?
2. O que `-XX:+UseNUMA` faz especificamente para o G1GC?
3. Qual é a diferença entre `--membind` e `--interleave` no numactl?
4. Por que Transparent Huge Pages pode causar jitter de latência?
5. Quando seria preferível rodar 2 instâncias JVM menores em vez de 1 grande em servidor NUMA?

<details>
<summary>Gabarito</summary>

1. NUMA: em servidores multi-socket, cada socket tem sua própria RAM diretamente conectada ("local"). Acessar RAM do outro socket requer trafegar pelo interconect (QPI/UPI), que tem latência adicional de 40-80%. Em termos de ciclos: RAM local ~70 ns, RAM remota ~120 ns.

2. Com `UseNUMA`, G1GC tenta alocar regiões no NUMA node da thread que está alocando. Uma thread rodando no socket 0 aloca no heap na RAM do node 0, mantendo localidade. Sem `UseNUMA`, o allocator do kernel pode colocar páginas em qualquer node, quebrando localidade.

3. `--membind=0`: toda memória alocada vem APENAS do node 0. Zero memória remota. Se o node 0 não tiver memória suficiente, a alocação falha. `--interleave=all`: a memória é distribuída em round-robin entre todos os nodes. Elimina "hot spots" num node específico, mas não maximiza localidade — cada acesso tem 50% de chance de ser remoto em sistema de 2 nodes.

4. THP "always" permite que o kernel faça "memory compaction" para criar huge pages de 2 MB a partir de páginas de 4 KB. Essa compaction move páginas na memória física, causa TLB flushes e pode pausar o processo por 1-10 ms. Para sistemas com SLA de latência P99 < 5 ms, esse jitter é inaceitável.

5. Preferir 2 instâncias quando: o heap de cada instância cabe dentro de um único NUMA node; a aplicação não tem estado que precise ser compartilhado entre instâncias; e a redução de NUMA misses compensa a complexidade de ter 2 processos. O resultado são 2 JVMs com acesso totalmente local à memória, cada uma rodando nos CPUs e RAM de seu próprio socket — máxima localidade NUMA.

</details>
