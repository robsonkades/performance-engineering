# Módulo 1.7.1 — Linux e OS para Engenheiros JVM

> **Pré-requisitos:** Módulo 1.1.1 (Metodologia), Módulo 1.2.1 (Mapa da JVM)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 7 — Plataforma, OS & Hardware
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

A JVM não roda no vácuo — ela é um processo Linux sujeito a todas as regras, limitações e comportamentos do kernel. Engenheiros Java que tratam o OS como caixa preta cometem erros custosos e difíceis de diagnosticar:

- **Heap gigante + swap ativo** → pausas de GC de minutos (GC toca páginas em swap)
- **OOM Killer** elimina o processo JVM sem um único log Java
- **ulimits inadequados** limitam threads ou file descriptors silenciosamente
- **CPU throttling em containers** causa latências erráticas não correlacionadas com GC
- **Transparent Huge Pages (THP)** introduz picos de latência periódicos invisíveis ao JFR

Em 2021, uma equipe de um banco brasileiro investigou pausas de 8–15 segundos em seu serviço de autenticação. Três semanas analisando GC, JIT e locks — nada encontrado. A solução veio quando um SRE verificou `/proc/<pid>/status` e viu **major page faults** em andamento: páginas do heap estavam sendo swapadas para disco. O `swappiness=60` em servidores com 256 GB de RAM estava fazendo swap de heap Java para liberar espaço para page cache. Uma linha de configuração resolveu o problema.

### Por que isso importa

Entender o OS é a diferença entre:

- Saber que "GC foi lento" vs. saber **por que** o GC foi lento (página em swap, khugepaged, NUMA miss).
- Ver "CPU alta" no container vs. entender CPU throttling por cgroup.
- Receber "serviço caiu sem logs" vs. verificar `dmesg | grep oom` em 30 segundos.

### Impacto real em produção

| Sintoma | Causa de OS | Diagnóstico |
|---|---|---|
| GC pause de minutos (não segundos) | Heap em swap, major page faults | `/proc/<pid>/status` → VmSwap |
| Serviço caiu sem log Java | OOM Killer enviou SIGKILL | `dmesg | grep oom` |
| Latência errática a cada 30s | THP khugepaged fazendo compactação | `perf trace -e 'mm:*huge*'` |
| `SocketException: Too many open files` | ulimit nofile atingido | `/proc/<pid>/limits` |
| Latência alta sem GC, CPU 40% | CPU throttling por cgroup | `/sys/fs/cgroup/cpu.stat` |
| Aplicação lenta só em certos hosts | NUMA: alocações cruzando sockets | `numastat -p <pid>` |

### Sintomas comuns de ignorar o OS

- Horas analisando GC logs sem encontrar a causa (causa é swap ou THP).
- Processo Java morto sem rastro — OOM Killer age antes dos shutdown hooks.
- Número de threads limitado por `nproc` — pool cresce até o limite e rejeita tasks.
- Container com `-Xmx4g` em pod com limit de 4GB → OOM do container (não da JVM).

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**Processo Linux:** toda JVM é um processo Linux com PID, espaço de endereçamento virtual, file descriptors, e threads (lightweight processes compartilhando o mesmo PID de grupo).

**VMA (Virtual Memory Area):** região contígua no espaço de endereçamento virtual de um processo. A JVM cria VMAs para heap, metaspace, code cache, e stacks de threads via `mmap()`.

**Page fault:** interrupção gerada quando o processo acessa um endereço virtual que não está mapeado em RAM física. Minor fault (~1µs): página alocada. Major fault (~10ms–100ms): página precisa ser lida do swap (disco).

**Demand paging:** política do kernel de alocar RAM física apenas quando o processo realmente acessa a memória — não na reserva virtual. `mmap()` reserva endereços, mas não aloca RAM.

**Swap:** espaço em disco usado para armazenar páginas de memória expulsas da RAM. Acesso a página em swap causa major page fault — desastroso para latência de GC.

**OOM Killer:** mecanismo do kernel que mata processos quando a memória física se esgota. Seleciona o processo com maior `oom_score`. Envia SIGKILL — não pode ser interceptado.

**CFS (Completely Fair Scheduler):** scheduler padrão do Linux. Usa red-black tree para garantir que cada processo receba CPU proporcional ao seu peso. Threads JVM são scheduled individualmente.

**cgroup (control group):** mecanismo do kernel para limitar recursos (CPU, memória, I/O) de grupos de processos. Containers Docker/Kubernetes usam cgroups v2.

**THP (Transparent Huge Pages):** funcionalidade do kernel que tenta agrupar páginas de 4KB em huge pages de 2MB para reduzir TLB pressure. O processo `khugepaged` faz a compactação em background — com stalls que afetam latência.

**ulimit:** limite de recursos por processo/usuário definido pelo shell ou systemd. Tipos comuns: `nofile` (file descriptors), `nproc` (threads), `stack` (stack size).

### Terminologia técnica

| Termo | Significado |
|---|---|
| RSS (Resident Set Size) | RAM física atualmente ocupada pelo processo |
| VSZ (Virtual Size) | Espaço de endereçamento virtual total reservado |
| `VmPeak` | RSS máximo histórico (high watermark) |
| `VmSwap` | Páginas do processo atualmente em swap (deve ser 0) |
| `MinFlt` | Contagem de minor page faults acumuladas |
| `MajFlt` | Contagem de major page faults — cada uma custou I/O |
| `swappiness` | Kernel param (0–100): quão agressivamente fazer swap |
| `oom_score` | Pontuação OOM do processo (0–1000): maior = mais provável de ser morto |
| `oom_score_adj` | Ajuste manual do OOM score (-1000 a +1000) |
| `perf_event_paranoid` | Controla acesso a contadores de hardware pelo usuário |
| State D | Thread em uninterruptible sleep esperando I/O — não pode ser killed |
| `throttled_usec` | Tempo acumulado que o processo ficou throttled pelo cgroup |

### Classificações importantes

**Mapeamento de memória JVM:**

| Região | Alocada via | Controlada por |
|---|---|---|
| Java Heap | `mmap(MAP_ANON)` | `-Xms`, `-Xmx` |
| Metaspace | `mmap()` | `-XX:MaxMetaspaceSize` |
| Code Cache | `mmap(PROT_EXEC)` | `-XX:ReservedCodeCacheSize` |
| Thread stacks | `mmap()` por thread | `-Xss`, `ulimit stack` |
| Direct Buffers (NIO) | `malloc()` / `mmap()` | `-XX:MaxDirectMemorySize` |
| JFR buffers | `mmap()` | `-XX:FlightRecorderOptions` |

**Total de memória JVM em produção:**
```
Total ≈ Xmx + Metaspace + CodeCache + (threads × Xss) + DirectMemory + OS overhead
      ≈ Xmx + 300MB + 240MB + (200 × 512KB) + DirectMem + ~100MB
      ≈ Xmx + ~1.0–1.5 GB (sem contar DirectMemory)
```

---

## 3. Base Teórica

### Modelo de memória virtual do Linux

O Linux usa um modelo de memória virtual de três camadas:

```
Processo                 Kernel                    Hardware
──────────               ──────                    ─────────
Virtual Address          Page Tables               Physical Pages
Space (VAS)              ├── PGD (Page Global Dir) (4KB cada)
├── VMA 1 [heap]         ├── PUD (Page Upper Dir)
├── VMA 2 [stack]        ├── PMD (Page Middle Dir)  TLB (Translation
├── VMA 3 [mmap]    ───→ └── PTE (Page Table Entry) Lookaside Buffer)
└── VMA N [code]              (virtual → físico)    Cache de traduções

Acesso a endereço virtual:
  1. CPU consulta TLB → hit → acessa físico diretamente (~1ns)
  2. TLB miss → kernel consulta page tables (~10ns)
  3. Página não mapeada → page fault → kernel aloca (~1µs minor)
  4. Página em swap → lê do disco → mapeia (~10ms–100ms major)
```

**TLB thrashing:** quando o processo tem working set maior que o número de entradas do TLB (~1500 em x86), cada iteração de GC que percorre o heap causa TLB misses excessivos. Solução: huge pages (2MB) → menos entradas necessárias no TLB.

### CFS e latência de scheduling

O CFS usa `vruntime` (virtual runtime) para decidir qual thread roda:

```
Thread com menor vruntime → executa primeiro

Quando a JVM tem muitas threads:
  N threads de pool + GC threads + JIT threads + signal handlers
  = thread starvation se N_threads >> N_cpus

Latência de scheduling:
  Target latency (default): 6ms por scheduling period
  Dividido por N threads rodáveis:
  10 threads: ~0.6ms de quantum por thread
  200 threads: ~0.03ms de quantum → frequentes context switches

Context switch overhead: 1–10µs (salvar/restaurar registradores, TLB flush parcial)
200 threads em 8 cores: 25 threads/core × 0.03ms = context switch a cada 30µs
```

**Implicação:** pools superdimensionados causam context switch overhead. O CFS não é magia — mais threads que cores significa menos CPU real por thread.

### cgroups e CPU throttling

Em containers (Docker/Kubernetes), CPU é limitada via cgroups:

```
cpu.max = QUOTA PERIOD
          200000 100000  → 200ms por período de 100ms = 2 vCPUs

Funcionamento:
  Cada período de 100ms, o container recebe 200ms de "crédito de CPU"
  Se o container usa mais, o kernel throttle (suspende) os processos
  até o próximo período

Throttling em JVM:
  GC thread precisa de 50ms de CPU de uma vez
  Container tem limite de 2 vCPUs mas GC usa 4 threads
  → GC threads ficam throttled durante GC → pausa fica 2–3× mais longa

Diagnóstico:
  cat /sys/fs/cgroup/cpu.stat
  # throttled_periods: 12345  ← períodos em que o container foi throttled
  # throttled_usec:    456789  ← microssegundos acumulados de throttling
```

### Modelo de page fault e custo de swap em GC

O impacto de swap em GC pode ser calculado:

```
Custo de GC com páginas em swap:
  G1GC Minor com 1GB de young gen
  → GC percorre ~250MB de live data (25% de 1GB)
  → 250MB / 4KB por página = 64.000 páginas
  → Se 10% das páginas em swap: 6.400 major page faults
  → 6.400 × 10ms por fault = 64.000ms = 64 segundos de pausa
  
Medição do impacto:
  grep MajFlt /proc/<pid>/status (antes e depois do GC)
  Diferença × ~10ms = overhead de swap adicionado à pausa
```

---

## 4. Funcionamento na JVM

### Como a JVM aloca memória do OS

No startup, a JVM faz as seguintes chamadas ao kernel:

```
1. -Xms4g -Xmx8g:
   mmap(NULL, 8GB, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANON, -1, 0)
   → Reserva 8GB de espaço virtual (VMA criada)
   → Sem RAM física alocada ainda (demand paging)

2. Demand paging durante operação:
   Primeira alocação de objeto em cada página → minor page fault
   Kernel aloca página física de 4KB → mapeia → ~1µs

3. -XX:+AlwaysPreTouch:
   JVM escreve 0 em cada página do heap durante inicialização
   → Todos os minor page faults acontecem no startup
   → Operação: zero page faults durante operação real
   → Custo: startup ~2× mais lento (proporcional ao Xms)

4. GC e liberação de memória:
   Quando GC libera memória, JVM pode chamar madvise(MADV_FREE)
   → Kernel pode realocar as páginas para outros usos
   → Próximo acesso: nova minor page fault
```

### Como o GC interage com o OS durante uma pausa

Durante uma pausa de GC (ex: G1 Minor GC):

```
1. GC threads iniciam STW (Stop The World):
   → JVM usa mecanismo de safepoint via signal para parar todas as threads
   → Internamente: escrita em polling page → todas as threads detectam e param

2. GC percorre o heap (young gen):
   → Acessa sequencialmente objetos em ~1GB de heap jovem
   → Se páginas estão em RAM: cache hit do processador (~1ns/acesso)
   → Se páginas estão em swap: kernel interrompe a thread GC, lê do disco
     → 10-100ms por página de 4KB → multiplica pelo número de páginas

3. GC escreve survivors no old gen:
   → Write barriers do GC trigger card table updates
   → Card table é um array: card_table[addr >> 9] = dirty
   → Potencialmente: dirty page do card table → flush para RAM

4. GC conclui → threads retomam:
   → Duração total = tempo de GC + tempo de page faults
```

### JVM e o OOM Killer: interação

```
O kernel calcula oom_score assim (simplificado):

oom_score = (rss + swap_used) / total_memory × 1000
            + adjustments (nice, cgroups, oom_score_adj)

Para uma JVM com 8GB de heap em servidor de 16GB:
  oom_score ≈ (8000MB / 16000MB) × 1000 = 500

Com oom_score_adj = -1000:
  oom_score efetivo = max(0, 500 - 1000) = 0 → nunca será morto

Proteção recomendada para JVM:
echo -500 > /proc/<pid>/oom_score_adj  # reduz score em 500 pontos
# (não usar -1000 se houver outros processos críticos no host)

Ordem de inicialização de proteção:
1. Aplicar oom_score_adj assim que o PID for conhecido
2. Configurar -XX:+ExitOnOutOfMemoryError para saída controlada antes do OOM Killer
3. Monitorar dmesg para alertas precoces
```

### UseContainerSupport: como a JVM detecta cgroups

Com `-XX:+UseContainerSupport` (default JDK 11+):

```
JVM no startup lê:
  /sys/fs/cgroup/memory.max → MaxRAM (em vez de RAM total do host)
  /sys/fs/cgroup/cpu.max    → ActiveProcessorCount

Exemplo:
  Host: 128GB RAM, 32 cores
  Container limit: memory=8g, cpus=4
  
  Sem UseContainerSupport (JDK < 11):
    -XX:+PrintFlagsFinal → MaxHeapSize = 128GB/4 = 32GB (maior que o container!)
    → JVM aloca além do limit → container OOM → restart imediato
  
  Com UseContainerSupport:
    MaxHeapSize automático = 8GB × 0.25 = 2GB (ou usar -XX:MaxRAMPercentage=75)
    ActiveProcessorCount = 4 (não 32)
    → GC threads = 4 (correto), não 32 (excessivo)

Verificar:
java -XX:+PrintFlagsFinal -version | grep "MaxHeapSize\|ActiveProcessorCount"
```

### Threads JVM no scheduler Linux

```
Cada thread Java → pthread (clone CLONE_THREAD) → lightweight process no kernel
  Thread name visible via: ps -T -p <pid>

Threads críticas da JVM e seus impactos em scheduling:

  GC Thread#0..N:
    Alta prioridade implícita durante STW
    Durante GC: todas as outras threads pausadas → GC tem CPU "livre"
    Problema: se GC usa mais threads que cores, throttling em containers

  C2 CompilerThread:
    Compila métodos em background
    CPU high pode indicar muita recompilação (deoptimização frequente)
    Verificar: jcmd <pid> VM.native_memory | grep "Code Heap"

  ForkJoinPool (Virtual Thread scheduler):
    N workers = N cores por default
    Monitorate com: jcmd <pid> Thread.dump_to_file -format=json

  Finalizer thread:
    Executa finalizers de objetos GC'd
    Se backlogged: jmap -finalizerinfo <pid>
    Problema: finalizers atrasam liberação de recursos nativos (sockets, FDs)
```

---

## 5. Ferramentas e Instrumentação

### Diagnóstico rápido: hierarquia de comandos

```bash
# ─── CPU ──────────────────────────────────────────────────
# Uso por processo:
top -p <pid>          # interativo
pidstat -p <pid> 1    # por segundo, histórico

# Uso por thread:
top -H -p <pid>       # threads como linhas
pidstat -t -p <pid> 1 # threads com CPU time

# CPU do sistema:
mpstat -P ALL 1 5     # por core, 5 amostras

# ─── MEMÓRIA ──────────────────────────────────────────────
# Resumo:
free -h               # RAM total, usada, livre, cache
cat /proc/<pid>/status | grep -E "Vm|Threads"

# Detalhe de mapeamentos:
pmap -x <pid>         # VMAs com RSS e swap por região
cat /proc/<pid>/smaps | grep -E "^[0-9a-f]|Rss:|Swap:"

# Page faults ao vivo:
watch -n1 "grep -E 'MinFlt|MajFlt' /proc/<pid>/status"

# ─── SWAP ─────────────────────────────────────────────────
vmstat 1 10           # si/so = swap in/out por segundo
cat /proc/<pid>/status | grep VmSwap

# ─── I/O ──────────────────────────────────────────────────
iostat -x 1 5         # utilização de disco por device
iotop -p <pid>        # I/O por processo em tempo real

# ─── FILE DESCRIPTORS ──────────────────────────────────────
ls /proc/<pid>/fd | wc -l          # contagem atual
cat /proc/<pid>/limits | grep "open files"  # limite
lsof -p <pid> | grep -c "^java"   # FDs abertos (detalhado)

# ─── THREADS ──────────────────────────────────────────────
ls /proc/<pid>/task | wc -l        # contagem de threads
cat /proc/<pid>/limits | grep nproc  # limite de threads

# ─── CONTAINER ────────────────────────────────────────────
cat /sys/fs/cgroup/cpu.max         # limite de CPU (quota period)
cat /sys/fs/cgroup/cpu.stat        # throttled_periods, throttled_usec
cat /sys/fs/cgroup/memory.max      # limite de memória
cat /sys/fs/cgroup/memory.current  # uso atual

# ─── OOM KILLER ───────────────────────────────────────────
cat /proc/<pid>/oom_score          # score atual (0-1000)
dmesg | grep -i "oom\|killed proc" # histórico de OOM kills
journalctl -k --since "-1h" | grep -i oom  # últimas 1h
```

### Script de diagnóstico JVM completo

```bash
#!/bin/bash
# jvm-os-diag.sh <pid>
PID=${1:-$(pgrep -f "java")}
[ -z "$PID" ] && { echo "Uso: $0 <pid>"; exit 1; }

echo "════════════════════════════════════════"
echo " Diagnóstico OS para JVM — PID $PID"
echo " $(date)"
echo "════════════════════════════════════════"

echo ""
echo "── Processo ─────────────────────────────"
ps -p $PID -o pid,ppid,pcpu,pmem,rss,vsz,comm --no-headers 2>/dev/null \
    || echo "Processo $PID não encontrado"

echo ""
echo "── Memória ──────────────────────────────"
grep -E "VmPeak|VmRSS|VmSwap|Threads" /proc/$PID/status 2>/dev/null

echo ""
echo "── Page Faults ──────────────────────────"
grep -E "MinFlt|MajFlt" /proc/$PID/status 2>/dev/null

echo ""
echo "── File Descriptors ─────────────────────"
FD_COUNT=$(ls /proc/$PID/fd 2>/dev/null | wc -l)
FD_LIMIT=$(awk '/open files/{print $4}' /proc/$PID/limits 2>/dev/null)
echo "  Atual: $FD_COUNT / Limite: $FD_LIMIT"
[ "$FD_COUNT" -gt $((FD_LIMIT * 80 / 100)) ] && echo "  ⚠️  ALERTA: >80% do limite de FDs"

echo ""
echo "── OOM Score ────────────────────────────"
echo "  Score: $(cat /proc/$PID/oom_score 2>/dev/null)"
echo "  Adj:   $(cat /proc/$PID/oom_score_adj 2>/dev/null)"

echo ""
echo "── Container CPU (se aplicável) ─────────"
if [ -f /sys/fs/cgroup/cpu.max ]; then
    CPU_MAX=$(cat /sys/fs/cgroup/cpu.max)
    THROTTLED=$(grep throttled_usec /sys/fs/cgroup/cpu.stat 2>/dev/null | awk '{print $2}')
    echo "  CPU limit: $CPU_MAX"
    echo "  Throttled: ${THROTTLED:-0} µs"
fi

echo ""
echo "── Memória Container ────────────────────"
if [ -f /sys/fs/cgroup/memory.max ]; then
    MEM_MAX=$(cat /sys/fs/cgroup/memory.max)
    MEM_CUR=$(cat /sys/fs/cgroup/memory.current 2>/dev/null)
    echo "  Limit:   $MEM_MAX bytes"
    echo "  Current: $MEM_CUR bytes"
fi

echo ""
echo "── OOM Killer histórico ─────────────────"
dmesg 2>/dev/null | grep -i "kill\|oom" | tail -5 || echo "  (sem permissão ou sem eventos)"
```

### vmstat: detectar swap em tempo real

```bash
vmstat 2 10
# Colunas críticas:
#
# r  = processos em run queue (> N_cores = saturado)
# b  = processos em uninterruptible sleep (I/O)
# swpd = KB em swap (deve ser 0 para JVM)
# si = KB/s sendo lidos do swap (major page faults)
# so = KB/s sendo escritos para swap
# cs = context switches/s (>10k/s indica thread contention)
# us = % CPU em user space
# sy = % CPU em kernel (>10% com JVM = syscall overhead)
# id = % CPU idle
# wa = % CPU aguardando I/O (>5% com JVM = problema de disco)
```

---

## 6. Metodologia Prática

### Processo de diagnóstico de problema relacionado ao OS

```
1. IDENTIFICAR o sintoma
   ├── Pausas longas de GC → verificar swap (VmSwap, si/so em vmstat)
   ├── Serviço caiu sem log → verificar OOM Killer (dmesg | grep oom)
   ├── Latência errática sem correlação GC → verificar THP, CPU throttling
   ├── SocketException → verificar FD limit (/proc/<pid>/limits)
   └── Threads sendo rejeitadas → verificar nproc limit

2. COLETAR evidências do OS
   ├── /proc/<pid>/status → memória, page faults, threads
   ├── dmesg últimas 2h → OOM, hardware errors
   ├── vmstat 1 60 → swap, context switches, CPU wait
   └── /sys/fs/cgroup/cpu.stat → throttling (se container)

3. CORRELACIONAR com evidências da JVM
   ├── GC logs: timestamp de pausa longa vs. timestamp de major fault
   ├── JFR: eventos de I/O durante GC pause
   └── Thread dump: threads em estado D (uninterruptible I/O)

4. REMEDIAR
   ├── Swap → swappiness=10, AlwaysPreTouch, ajustar Xmx
   ├── THP → echo never > /sys/kernel/mm/transparent_hugepage/enabled
   ├── OOM Killer → oom_score_adj, ExitOnOutOfMemoryError
   ├── FD limit → ulimit, LimitNOFILE em systemd
   └── CPU throttling → aumentar cpu limit no Kubernetes

5. PREVENIR com configuração permanente
   └── Adicionar ao startup script / systemd / Helm values
```

### Configuração de OS recomendada para JVM em produção

```bash
#!/bin/bash
# jvm-os-hardening.sh — aplicar antes de iniciar JVM em produção

# 1. Desabilitar THP (Transparent Huge Pages):
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag

# 2. Swappiness baixo (preferência por manter heap em RAM):
echo 10 > /proc/sys/vm/swappiness
# Para containers com memory limit definido: echo 0

# 3. Aumentar limite de file descriptors do usuário atual:
ulimit -n 65536
ulimit -u 65536   # threads/processes

# 4. Verificar NUMA topology:
numactl --hardware 2>/dev/null | head -10

# 5. Desabilitar NUMA auto-balancing se não gerenciado explicitamente:
echo 0 > /proc/sys/kernel/numa_balancing

echo "OS configurado para JVM em produção."
echo "Configurações que requerem systemd (persistir):"
echo "  LimitNOFILE=65536 em /etc/systemd/system/app.service"
echo "  vm.swappiness=10 em /etc/sysctl.d/99-jvm.conf"
echo "  transparent_hugepage=never em /etc/rc.local"
```

### Flags JVM para integração correta com o OS

```bash
# Configuração completa recomendada para produção:
java \
  -Xms4g -Xmx4g \
  -XX:+AlwaysPreTouch \            # pre-fault heap no startup → sem major faults em operação
  -XX:+UseContainerSupport \       # detectar limits de cgroup (default JDK 11+)
  -XX:MaxRAMPercentage=75 \        # heap = 75% do container memory limit
  -XX:+ExitOnOutOfMemoryError \    # saída controlada antes do OOM Killer
  -XX:+HeapDumpOnOutOfMemoryError \ # dump para análise post-mortem
  -XX:HeapDumpPath=/var/dumps/ \
  -XX:NativeMemoryTracking=summary \ # rastrear memória nativa
  -Xlog:gc*:file=/var/log/gc.log:time,uptime,pid:filecount=5,filesize=50m \
  -jar app.jar
```

---

## 7. Hands-on / Laboratório

### Setup

```bash
# Requisitos: Linux (ou WSL2), JDK 21+, root ou sudo para algumas flags
java -version
uname -r  # kernel 5.4+ para cgroups v2 completo
```

### Exercício 1: Script de monitoramento ao vivo

```bash
#!/bin/bash
# monitor-jvm-os.sh <pid>
PID=$1

echo "Monitorando JVM PID $PID (Ctrl+C para parar)"
echo "Timestamp            | CPU%  | RSS MB | SwapMB | MajFlt  | FDs"
echo "─────────────────────────────────────────────────────────────────"

PREV_MAJFLT=0
while kill -0 $PID 2>/dev/null; do
    CPU=$(ps -p $PID -o pcpu --no-headers 2>/dev/null | tr -d ' ')
    RSS=$(grep VmRSS /proc/$PID/status 2>/dev/null | awk '{printf "%.0f", $2/1024}')
    SWAP=$(grep VmSwap /proc/$PID/status 2>/dev/null | awk '{printf "%.0f", $2/1024}')
    MAJFLT=$(grep MajFlt /proc/$PID/status 2>/dev/null | awk '{print $2}')
    FDS=$(ls /proc/$PID/fd 2>/dev/null | wc -l)
    DELTA_MAJFLT=$((MAJFLT - PREV_MAJFLT))
    PREV_MAJFLT=$MAJFLT

    # Alertas inline
    ALERT=""
    [ "${SWAP:-0}" -gt 0 ] && ALERT="⚠️ SWAP!"
    [ "$DELTA_MAJFLT" -gt 10 ] && ALERT="$ALERT ⚠️ MAJOR FAULTS!"

    printf "%s | %5s | %6s | %6s | %7s | %4s %s\n" \
        "$(date '+%Y-%m-%d %H:%M:%S')" \
        "$CPU" "$RSS" "$SWAP" "$DELTA_MAJFLT" "$FDS" "$ALERT"

    sleep 3
done
echo "Processo $PID encerrou."
```

```bash
# Iniciar JVM alvo e monitor:
java -Xms512m -Xmx512m -XX:+AlwaysPreTouch -jar app.jar &
APP_PID=$!
./monitor-jvm-os.sh $APP_PID
```

### Exercício 2: Demonstrar impacto do AlwaysPreTouch

```bash
#!/bin/bash
# Comparar startup sem vs com AlwaysPreTouch:

echo "=== SEM AlwaysPreTouch ==="
time java -Xms2g -Xmx2g \
     -cp target/app.jar \
     com.example.StartupBenchmark
# Observar: startup rápido, mas major faults durante operação

echo ""
echo "=== COM AlwaysPreTouch ==="
time java -Xms2g -Xmx2g -XX:+AlwaysPreTouch \
     -cp target/app.jar \
     com.example.StartupBenchmark
# Observar: startup mais lento, mas zero major faults durante operação

# Comparar major faults durante carga:
# cat /proc/<pid>/status | grep MajFlt  (antes)
# ... aplicar carga ...
# cat /proc/<pid>/status | grep MajFlt  (depois) → deve ser 0 com AlwaysPreTouch
```

### Exercício 3: Demonstrar esgotamento de file descriptors

```java
// FDExhaustionDemo.java — demonstra o que acontece quando FDs se esgotam
package lab;

import java.net.*;
import java.util.*;

public class FDExhaustionDemo {
    public static void main(String[] args) throws Exception {
        List<ServerSocket> sockets = new ArrayList<>();
        System.out.println("FD limit: " +
            new java.io.File("/proc/self/fd").list().length);

        try {
            for (int i = 0; i < 10_000; i++) {
                sockets.add(new ServerSocket(0));  // porta aleatória
                if (i % 100 == 0) {
                    int fds = new java.io.File("/proc/self/fd").list().length;
                    System.out.printf("ServerSockets: %d, FDs usados: ~%d%n", i, fds);
                }
            }
        } catch (SocketException e) {
            System.out.println("\nErro após " + sockets.size() + " sockets:");
            System.out.println(e.getMessage());
            System.out.println("\nFDs em uso: " +
                new java.io.File("/proc/self/fd").list().length);
        } finally {
            // Fechar tudo:
            for (ServerSocket s : sockets) { try { s.close(); } catch (Exception ignored) {} }
        }
    }
}
```

```bash
# Executar com limite normal:
java -cp target/lab.jar lab.FDExhaustionDemo

# Executar com limite baixo para forçar erro:
(ulimit -n 128; java -cp target/lab.jar lab.FDExhaustionDemo)
# Deve lançar: java.net.SocketException: Too many open files
```

### Exercício 4: Detectar THP e CPU throttling

```bash
# Verificar status do THP:
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never  → 'always' está ativo (problema para JVM)
# always madvise [never]  → OK para produção

# Se THP está ativo, desabilitar e verificar impacto em latência:
sudo sh -c 'echo never > /sys/kernel/mm/transparent_hugepage/enabled'
sudo sh -c 'echo never > /sys/kernel/mm/transparent_hugepage/defrag'

# Verificar CPU throttling em container (se aplicável):
cat /sys/fs/cgroup/cpu.stat
# throttled_periods → quantos períodos foram throttled
# throttled_usec    → tempo total throttled

# Simular container throttling com cgexec (requer cgroups v1 ou cgcreate):
cgcreate -g cpu:/jvm-test
echo "50000 100000" > /sys/fs/cgroup/cpu/jvm-test/cpu.cfs_quota_us
# = 0.5 vCPU
cgexec -g cpu:/jvm-test java -jar app.jar &
# Observar latência maior e throttled_usec crescendo
```

### Critério de sucesso

- Monitor mostra `VmSwap=0` e `DELTA_MAJFLT=0` durante operação normal com `AlwaysPreTouch`.
- Com pressão de memória (`stress-ng`), `VmSwap` sobe e `DELTA_MAJFLT` aumenta.
- `FDExhaustionDemo` com `ulimit -n 128` lança `SocketException: Too many open files` antes de 200 sockets.
- THP status corretamente verificado e alterado.

---

## 8. Casos Reais

### Caso 1 — "THP causando picos de 50ms sem GC"

**Sistema:** serviço de cache de dados. Java 17. Servidor bare metal.

**Sintoma:** picos de latência de 40–60ms exatamente a cada ~30 segundos. GC logs mostravam zero GC durante os picos. JFR não mostrava locks ou I/O.

**Diagnóstico:**
```bash
# Instalar perf e rastrear eventos de huge pages:
sudo perf trace -e 'mm:*huge*' -p <pid> 2>&1 | head -20
# Saída: mm:khugepaged_scan_pmd: ... ← consolidação acontecendo
# Timestamp correlacionado exatamente com os picos de latência

# Confirmar:
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never  ← THP ativo globalmente
```

**Root cause:** `khugepaged` tentava consolidar páginas do heap Java de 4KB em huge pages de 2MB a cada ciclo. Durante a consolidação, acessos à memória naquela região bloqueavam brevemente. Heap Java de 8GB → múltiplas consolidações simultâneas → pico de 50ms.

**Solução:**
```bash
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```

Picos desapareceram completamente. p99 caiu de 78ms para 12ms.

---

### Caso 2 — "OOM Killer silencioso: serviço caía todo dia às 3h"

**Sistema:** API de relatórios. Java 11. Kubernetes.

**Sintoma:** serviço reiniciava todo dia às 3h da manhã sem stack trace, sem log de erro Java. Equipe de desenvolvimento não encontrava nada nos logs.

**Diagnóstico:**
```bash
# Verificar logs do kernel (não logs da aplicação):
kubectl exec -n prod report-api-pod -- dmesg 2>/dev/null | grep -i oom
# Nada (dmesg não disponível no container)

# Verificar eventos do pod Kubernetes:
kubectl describe pod report-api-pod -n prod | grep -A5 "Events:"
# Events:
#   OOMKilled: container report-api exceeded memory limit

# Verificar resource limits:
kubectl get pod report-api -o yaml | grep -A10 resources:
# limits:
#   memory: 2Gi  ← limite do container
# -Xmx configurado: 2g ← igual ao limite! (sem margem)
```

**Root cause:** job batch de relatórios rodava às 3h e usava 1.8GB de heap + 400MB de Metaspace + Code Cache + thread stacks = ~2.6GB total. Container tinha limit de 2GB. OOM Killer do cgroup matava o processo via SIGKILL — sem chance de shutdown hook, sem log Java.

**Solução:**
```bash
# Ajustar Kubernetes:
resources:
  limits:
    memory: 4Gi  # headroom adequado
  requests:
    memory: 3Gi

# Flags JVM:
-XX:MaxRAMPercentage=60  # heap = 60% de 4GB = 2.4GB
-XX:+ExitOnOutOfMemoryError  # saída controlada se JVM esgotar heap
```

**Resultado:** zero reinicializações desde então. Alertas em Prometheus para uso de memória > 80% do limit.

---

## 9. Anti-patterns

### Anti-pattern 1 — `-Xmx` igual ao limite de memória do container

```yaml
# ❌ Sem headroom para memória fora do heap:
resources:
  limits:
    memory: 4Gi
# -Xmx4g → heap usa todo o limit
# Metaspace (~300MB) + CodeCache (~240MB) + stacks (200 × 512KB = 100MB) + ...
# Total: ~4.6GB > 4GB limit → OOM Killer mata o container

# ✅ Correto: headroom de 25-30%
resources:
  limits:
    memory: 4Gi
# -XX:MaxRAMPercentage=75 → heap = 3GB
# Headroom: 1GB para Metaspace + CodeCache + stacks + DirectMemory
```

---

### Anti-pattern 2 — Não configurar AlwaysPreTouch em produção

```bash
# ❌ Sem AlwaysPreTouch: major page faults durante operação
java -Xms8g -Xmx8g -jar app.jar
# Startup rápido: apenas reserva espaço virtual
# Primeiro GC: 8GB de pages precisam ser fault-in durante a coleta
# → GC "simples" dura 10-30 segundos na primeira execução

# ✅ Correto: pagar o custo no startup, não durante operação
java -Xms8g -Xmx8g -XX:+AlwaysPreTouch -jar app.jar
# Startup mais lento (~30s extra para 8GB)
# Operação: zero major page faults de GC
```

---

### Anti-pattern 3 — THP habilitado em servidor JVM

```bash
# ❌ Default de muitas distribuições: THP=always
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never

# Impacto: picos de latência periódicos causados por khugepaged
# Difícil de diagnosticar: não aparece em GC logs, JFR, ou thread dumps

# ✅ Correto: desabilitar THP em todos os servidores com JVM
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
# Persistir via /etc/rc.local ou systemd unit
```

---

### Anti-pattern 4 — `kill -9` como primeiro recurso

```bash
# ❌ Matar com SIGKILL antes de tentar SIGTERM:
kill -9 <pid>
# SIGKILL não pode ser interceptado → sem shutdown hooks
# → Conexões de banco não fechadas
# → Transações não confirmadas (ou não revertidas)
# → JFR não exportado (arquivo truncado)
# → Sem heap dump (HeapDumpOnOutOfMemoryError não executa)

# ✅ Correto: SIGTERM primeiro, aguardar, depois SIGKILL se necessário
kill -TERM <pid>          # JVM executa shutdown hooks
sleep 30                   # aguardar encerramento gracioso
kill -0 $pid 2>/dev/null && kill -9 <pid>  # força se ainda vivo

# Em Kubernetes:
# terminationGracePeriodSeconds: 60  # aguarda 60s antes de SIGKILL
```

---

### Anti-pattern 5 — Ignorar `ulimit nproc` para pools de threads

```bash
# ❌ ulimit nproc muito baixo: pool rejeita criação de threads
# ulimit -u 1024 (default em algumas distribuições)
# ThreadPoolExecutor com 200 threads + GC threads + JIT threads + ...
# = 250+ threads → execede nproc → java.lang.OutOfMemoryError: unable to create native thread

# Sintoma: OOME sem heap dump, mensagem "unable to create native thread"
# Diagnóstico:
cat /proc/<pid>/limits | grep "max user processes"
ls /proc/<pid>/task | wc -l   # threads atuais

# ✅ Correto: configurar nproc adequadamente
# /etc/security/limits.conf:
# appuser soft nproc 65536
# appuser hard nproc 65536

# Em systemd:
# [Service]
# LimitNPROC=65536
```

---

### Anti-pattern 6 — Não monitorar OOM Killer em produção

```bash
# ❌ Sem alerta para OOM Killer: serviço "cai sem motivo"
# Equipe analisa logs Java por horas sem encontrar nada

# ✅ Monitorar dmesg para OOM events:
# Prometheus + node_exporter expõe OOM kills:
# node_memory_oom_kill_total → incrementa com cada OOM kill

# Alerta Prometheus:
# alert: OOMKillDetected
#   expr: increase(node_memory_oom_kill_total[5m]) > 0
#   annotations:
#     description: "OOM Killer ativado no host {{ $labels.instance }}"

# Verificação manual:
journalctl -k --since "-1h" | grep -i "oom\|killed process"
```

---

## 10. Checklist Operacional

### Antes de fazer deploy em produção

- [ ] THP desabilitado no host: `cat /sys/kernel/mm/transparent_hugepage/enabled` mostra `[never]`?
- [ ] `swappiness ≤ 10` configurado (`cat /proc/sys/vm/swappiness`)?
- [ ] `ulimit nofile ≥ 65536` para o usuário da aplicação?
- [ ] `ulimit nproc ≥ 65536` para o usuário da aplicação?
- [ ] `-XX:+AlwaysPreTouch` na linha de comando da JVM?
- [ ] `-XX:+ExitOnOutOfMemoryError` configurado?
- [ ] `-XX:+HeapDumpOnOutOfMemoryError` com path válido (`/var/dumps/`)?
- [ ] `-Xmx` deixa ≥ 25% de headroom dentro do memory limit do container?
- [ ] `-XX:+UseContainerSupport` ativo (default JDK 11+)?
- [ ] `oom_score_adj` configurado (ex: `-500`) para reduzir chance de OOM kill?
- [ ] Alerta configurado para OOM Killer (`node_memory_oom_kill_total`)?

### Durante incidente

- [ ] Verificou `dmesg | grep oom` antes de analisar logs Java?
- [ ] Verificou `VmSwap` em `/proc/<pid>/status`?
- [ ] Verificou `throttled_usec` em `/sys/fs/cgroup/cpu.stat`?
- [ ] Verificou estado das threads (`D` = uninterruptible I/O)?
- [ ] Coletou `vmstat 1 60` para ver si/so (swap) e cs (context switches)?
- [ ] Verificou `MajFlt` antes e depois de uma pausa longa de GC?
- [ ] Verificou FD count vs limit antes de investigar SocketException?

---

## 11. Deep Dive — Nível Expert

### Huge Pages explícitas (não THP): benefício sem penalidade

THP é problemático, mas huge pages explícitas (2MB ou 1GB) podem beneficiar JVMs com heaps grandes ao reduzir TLB pressure:

```bash
# Configurar huge pages explícitas (não THP):
# 1. Alocar huge pages:
echo 2048 > /proc/sys/vm/nr_hugepages  # 2048 × 2MB = 4GB

# 2. Verificar disponibilidade:
grep Huge /proc/meminfo
# HugePages_Total: 2048
# HugePages_Free:  2048

# 3. Habilitar na JVM (use -Xms = -Xmx para funcionar):
java -Xms8g -Xmx8g \
     -XX:+UseLargePages \
     -XX:LargePageSizeInBytes=2m \
     -XX:+AlwaysPreTouch \
     -jar app.jar

# Benefício: TLB coverage de heap aumenta de 4KB/entry para 2MB/entry
# 8GB de heap: sem huge pages = 2M TLB entries; com = 4096 entries
# Resultado: menos TLB misses durante GC → GC até 15% mais rápido

# Alternativa: 1GB huge pages (requer boot param):
# hugepagesz=1G hugepages=8  → 8GB de huge pages de 1GB
```

### NUMA topology e JVM

Servidores modernos de datacenter têm múltiplos sockets NUMA (Non-Uniform Memory Access):

```
Socket 0 (NUMA node 0)     Socket 1 (NUMA node 1)
├── 16 cores                ├── 16 cores
├── 128GB RAM local         ├── 128GB RAM local
└── L3 Cache (32MB)         └── L3 Cache (32MB)
         │                           │
         └─────── QPI/UPI ───────────┘
                  ~80ns latência

Acesso local:  ~10ns (RAM do mesmo socket)
Acesso remoto: ~40-80ns (RAM do outro socket) = 4-8× mais lento

JVM sem NUMA awareness:
  Heap alocado em qualquer node → GC threads do node 0 acessam
  objetos no node 1 → 4-8× mais latência de memória

JVM com NUMA:
  -XX:+UseNUMA → JVM particiona o heap por NUMA node
  GC thread do node X prefere acessar heap do node X
```

```bash
# Verificar NUMA topology:
numactl --hardware

# Rodar JVM no node específico:
numactl --cpunodebind=0 --membind=0 java -jar app.jar

# JVM NUMA-aware:
java -XX:+UseNUMA -XX:+UseG1GC -jar app.jar

# Verificar distribuição de memória NUMA do processo:
numastat -p <pid>
# Mostra quanto heap está em cada NUMA node
```

### `/proc/<pid>/smaps`: análise detalhada de mapeamentos de memória

```bash
# smaps mostra cada VMA com detalhe:
cat /proc/<pid>/smaps | grep -A15 "heap"

# Saída típica:
# 7f3a00000000-7f3c00000000 rw-p 00000000 00:00 0  [anon]  ← heap Java (2GB)
# Size:            2097152 kB   ← tamanho virtual reservado
# Rss:             1843200 kB   ← em RAM física
# Pss:             1843200 kB   ← proporcional (sem compartilhamento)
# Shared_Clean:          0 kB
# Shared_Dirty:          0 kB
# Private_Clean:         0 kB
# Private_Dirty:   1843200 kB   ← páginas sujas (modificadas)
# Referenced:      1843200 kB
# Anonymous:       1843200 kB
# Swap:                  0 kB   ← deve ser 0!
# KernelPageSize:       4 kB    ← tamanho de página do kernel
# MMUPageSize:          4 kB    ← tamanho de página do MMU
# Huge:                  0 kB   ← se > 0: huge pages em uso

# Script para resumir por tipo de mapeamento:
awk '/^[0-9a-f]/{name=$NF} /^Rss:/{rss[$name]+=$2} \
     /^Swap:/{swap[$name]+=$2} END {
     for (n in rss) printf "%s: RSS=%dMB Swap=%dMB\n", n, rss[n]/1024, swap[n]/1024
}' /proc/<pid>/smaps | sort -t= -k2 -rn | head -20
```

### `perf` para análise de syscalls e hardware events

```bash
# Syscall summary (quais syscalls consome mais tempo):
sudo perf stat -e 'syscalls:sys_enter_*' -p <pid> sleep 10
# Output: contagem de cada tipo de syscall durante 10s

# Hardware performance counters:
sudo perf stat -p <pid> sleep 5
# cache-misses, cache-references, branch-misses, page-faults
# Muitos page-faults → pressão de memória/swap
# Alto cache-miss rate → poor data locality

# Flame graph de kernel (incluindo syscalls):
sudo perf record -g -p <pid> sleep 30
sudo perf script | FlameGraph/stackcollapse-perf.pl | FlameGraph/flamegraph.pl > kernel.svg
# Mostra tempo em syscalls e kernel code integrado com Java stack
```

### `strace` seletivo para diagnosticar syscalls lentas

```bash
# ATENÇÃO: strace tem overhead muito alto (~10× mais lento) — usar apenas em staging
# Rastrear apenas syscalls lentas (> 100ms):
sudo strace -T -p <pid> -e trace=read,write,connect,accept 2>&1 \
    | awk '/[0-9]+\.[0-9]+$/ {time=$NF; gsub(/<|>/,"",time); if(time>0.1) print}' \
    | head -20

# Resumo de todas as syscalls com tempo total:
sudo strace -c -p <pid> sleep 30
# Output: % time, seconds, calls, errors, syscall name
```

---

## 12. Exercícios

### Básico

**B1 — Diagnóstico de configuração:**
Dado este environment:
```
Servidor: 16GB RAM, 8 cores
JVM flags: -Xms8g -Xmx8g
swappiness: 60
THP: always
ulimit nofile: 1024
```
Identifique todos os problemas e escreva a configuração correta de OS e JVM flags.

*Resposta esperada:* (1) `-Xmx8g` em 16GB sem headroom para OS → swap provável; reduzir para 12GB. (2) `swappiness=60` → swap agressivo; mudar para 10. (3) THP=always → picos de latência; mudar para never. (4) `nofile=1024` → baixo para aplicação de alta conexão; mudar para 65536. (5) Adicionar `-XX:+AlwaysPreTouch`, `-XX:+ExitOnOutOfMemoryError`.

---

**B2 — Identificar causa de "serviço caiu sem log":**
Você recebe o ticket: "O serviço Java reiniciou às 03:17 sem nenhum log de erro. O arquivo de log termina abruptamente às 03:16:52." Liste em ordem os 3 primeiros comandos que você executaria e o que cada um revela.

*Resposta esperada:* (1) `dmesg | grep -i "oom\|killed"` → OOM Killer logs. (2) `journalctl -k --since "03:00" --until "03:30"` → kernel messages with timestamps. (3) `kubectl describe pod <name>` ou `systemctl status <service>` → exit code (137 = SIGKILL = OOM).

---

**B3 — Calcular headroom necessário:**
Uma JVM tem: `-Xmx6g`, Metaspace de 400MB, Code Cache de 240MB, 150 threads com `-Xss=512k`, DirectMemory de 512MB. Qual o tamanho mínimo de container memory limit? Qual valor de `-XX:MaxRAMPercentage` com esse limit?

*Resposta esperada:* Total = 6GB + 0.4GB + 0.24GB + (150 × 0.5MB = 75MB) + 0.5GB + ~100MB OS overhead ≈ 7.4GB. Container limit mínimo com 25% headroom: ~10GB. MaxRAMPercentage: 6GB/10GB = 60%.

---

### Intermediário

**I1 — Diagnóstico de THP:**
Um serviço tem p99 = 45ms mas GC logs mostram pausas máximas de 8ms. O flame graph de CPU mostra distribuição uniforme sem hotspot. Descreva o processo de investigação para confirmar ou descartar THP como causa, incluindo os comandos exatos e o que cada um revela.

---

**I2 — Container sizing:**
Você tem um serviço Spring Boot com as seguintes características observadas em produção por 30 dias:
- Heap máximo usado: 2.8GB
- Metaspace máximo: 280MB
- Threads no pico: 180 (stack 512KB cada)
- DirectMemory: 256MB
- Code Cache: 200MB

Projete o sizing completo: (a) limite de memória do container Kubernetes, (b) requests de memória, (c) flags JVM, (d) alertas de memória.

---

### Avançado

**A1 — NUMA investigation:**
Em um servidor com 2 sockets NUMA (32 cores + 256GB por socket), uma JVM com 100GB de heap está lenta. `numastat -p <pid>` mostra 60% das páginas no node 0 e 40% no node 1, mas todas as GC threads estão no node 0. Calcule o impacto em latência de GC (acesso local ~10ns, remoto ~60ns, working set de 30GB durante Minor GC). Proponha a solução e os flags necessários.

---

**A2 — OS tuning completo:**
Você recebeu um novo servidor bare metal (32 cores, 256GB RAM, SSD NVMe) para hospedar uma JVM crítica com SLO de p99 < 20ms. Escreva o playbook completo de configuração de OS, incluindo: THP, huge pages, swappiness, ulimits, NUMA, CPU affinity, e qualquer outra configuração relevante. Justifique cada escolha com base nos conceitos deste módulo.

---

## 13. Resumo Executivo

- **JVM é um processo Linux** — sujeito a scheduler CFS, demand paging, OOM Killer, cgroup limits, ulimits, e todos os mecanismos do kernel.
- **Heap em swap = GC lento** — cada major page fault durante GC custa 10–100ms; com milhares de páginas swapadas, uma pausa de 200ms vira 30 minutos.
- **`-XX:+AlwaysPreTouch` é obrigatório em produção** — paga o custo de page faults no startup; garante zero major faults durante operação.
- **THP causa picos de latência invisíveis** — `khugepaged` compacta memória periodicamente com stalls de dezenas de ms; desabilitar sempre em servidores JVM.
- **OOM Killer mata sem log Java** — SIGKILL não pode ser interceptado; verificar `dmesg` antes de analisar logs de aplicação em crash sem rastro.
- **`-Xmx` ≠ memória total da JVM** — Metaspace + CodeCache + stacks + DirectMemory adicionam 0.5–2GB além do heap; configurar container limit com 25–30% de headroom.
- **UseContainerSupport detecta cgroup limits** — sem ele, JVM em container de 4GB com host de 128GB pode tentar alocar 32GB de heap.
- **CPU throttling em containers causa latência errática** — GC threads throttled → pausa de GC 2–3× maior; monitorar `throttled_usec` em `/sys/fs/cgroup/cpu.stat`.
- **ulimits limitam threads e file descriptors silenciosamente** — `nofile=1024` com centenas de conexões = `SocketException`; `nproc=1024` com pool grande = OOME "unable to create native thread".
- **NUMA topology importa para heaps grandes** — acesso a memória remota é 4–8× mais lento; `-XX:+UseNUMA` particiona o heap por NUMA node.

---

## 14. Próximo Módulo

Este módulo cobriu a camada de OS que sustenta a JVM: gerenciamento de memória virtual, scheduler CFS, cgroups, OOM Killer, THP, ulimits, e NUMA. Você agora sabe diagnosticar causas de problema que são invisíveis para JFR, flame graphs, e GC logs — porque acontecem no kernel, não no código Java.

O **Módulo 1.7.2 — Hardware Awareness para JVM Engineers** sobe um nível na hierarquia de abstração — não mais o kernel, mas o silício. Você aprenderá como a hierarquia de cache (L1/L2/L3/RAM), cache line size (64 bytes), NUMA topology, e branch prediction afetam o desempenho de código Java de formas que o JIT não pode compensar. Conceitos como false sharing (dois campos em uma cache line compartilhada causando invalidações desnecessárias) e data locality (acessar arrays sequencialmente vs. linked lists aleatórias) transformam como você escreve código de alta performance — e como você lê um flame graph de cache-misses gerado pelo async-profiler.

---

*Fontes canônicas:*

| Fonte | Por que ler |
|---|---|
| Brendan Gregg — *Systems Performance* (2ª ed., 2020) | O livro definitivo sobre performance de sistemas Linux |
| Brendan Gregg — linux perf examples (brendangregg.com) | Receitas práticas de diagnóstico com perf |
| Mel Gorman — *Understanding the Linux Virtual Memory Manager* | Teoria completa de gerenciamento de memória Linux |
| Red Hat — "Best Practices for Java Memory in Containers" | Guia prático de sizing para containers JVM |
| `man 5 proc` | Documentação completa do /proc filesystem |
| Kernel docs — cgroups v2 | Especificação de resource management em containers |
