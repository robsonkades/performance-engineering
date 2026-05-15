# Módulo 3.6.1 — eBPF e bpftrace para JVM: Profiling Sem Cooperação

## 1. Motivação

Profilers Java tradicionais precisam de cooperação da JVM: JFR precisa que a JVM colete eventos, async-profiler usa JVMTI. Mas e quando a JVM não responde? Quando a latência vem de syscalls, kernel scheduling, ou I/O que a JVM não vê?

**eBPF** (extended Berkeley Packet Filter) é um sandbox no kernel Linux que permite executar programas seguros em resposta a eventos do kernel — sem modificar o kernel, sem restart da aplicação. Com **bpftrace**, você pode:

- Rastrear syscalls feitas pela JVM (`read`, `write`, `futex`)
- Medir latência de I/O no nível do kernel
- Detectar problemas de scheduling (run queue latency)
- Fazer profiling on-CPU sem cooperação da JVM

---

## 2. Modelo Mental

```
Sem eBPF (visão da JVM):               Com eBPF (visão do kernel):
  
  app: faz read()                         kernel: recebe syscall read()
  app: bloqueia...                        kernel: espera disco (10ms)
  app: retorna com dados                  kernel: dados prontos → wake thread
  
  JFR vê: app estava "blocked" por 10ms   eBPF vê: 2ms de scheduler delay!
                                                    7ms de I/O real!
                                                    1ms de memcpy em kernel!
  
  JVM não tem visibilidade de:          eBPF tem visibilidade de:
  - Qual syscall especificamente        - sys_read, sys_write, etc.
  - Run queue delay (scheduler)         - run queue latency
  - Page faults                         - page faults por PID
  - Network stack latency               - TCP retransmits, drops
  - Memory allocation em kernel         - kmalloc, slab allocator

eBPF Architecture:
  Programa eBPF → verifier → JIT kernel → attach em probe
  
  Tipos de probes:
  kprobes:    funções do kernel  (kprobe:sys_read)
  uprobes:    funções de user space (uprobe:/path/to/binary:function)
  tracepoints: pontos estáticos no kernel (tracepoint:syscalls:sys_enter_read)
  perf events: CPU counters (hardware/software events)
```

---

## 3. Mecânica Interna

### 3.1 bpftrace — Sintaxe

```bash
# bpftrace: linguagem de alto nível para eBPF (similar a awk)

# Estrutura:
# probe { action }

# Exemplos básicos:
bpftrace -e 'tracepoint:syscalls:sys_enter_read /pid == 12345/ { @reads++; }'
#              ↑ probe                           ↑ filtro        ↑ ação

# Tipos de probes:
kprobe:function_name          # entrada de função do kernel
kretprobe:function_name       # retorno de função do kernel
tracepoint:cat:event          # tracepoint estático
uprobe:/path/bin:function     # função de user space
uretprobe:/path/bin:function  # retorno de função de user space
software:event                # software perf events
hardware:event                # hardware counters
profile:interval              # sampling por intervalo

# Variáveis builtin:
pid    # PID do processo
tid    # TID da thread
comm   # nome do processo (string)
nsecs  # timestamp em nanosegundos
cpu    # CPU ID
args   # argumentos do probe (struct)
retval # valor de retorno (em kretprobe)
```

### 3.2 Receitas bpftrace para JVM

```bash
# RECEITA 1: Syscalls mais frequentes por processo Java
bpftrace -e '
tracepoint:raw_syscalls:sys_enter
/comm == "java"/
{
    @syscalls[args->id] = count();
}
END { print(@syscalls); }'

# RECEITA 2: Latência de read/write (I/O latência kernel-side)
bpftrace -e '
tracepoint:syscalls:sys_enter_read
/pid == $1/  # $1 = PID como argumento
{ @start[tid] = nsecs; }

tracepoint:syscalls:sys_exit_read
/pid == $1 && @start[tid]/
{
    @read_latency_us = hist((nsecs - @start[tid]) / 1000);
    delete(@start[tid]);
}' $(pgrep java | head -1)

# RECEITA 3: Futex contention (locks, synchronized)
bpftrace -e '
tracepoint:syscalls:sys_enter_futex
/pid == $1 && args->op == 0/  # FUTEX_WAIT
{ @futex_wait[tid] = nsecs; }

tracepoint:syscalls:sys_exit_futex
/pid == $1 && @futex_wait[tid]/
{
    @futex_latency_ms = hist((nsecs - @futex_wait[tid]) / 1000000);
    delete(@futex_wait[tid]);
}' $(pgrep java | head -1)

# RECEITA 4: Run queue latency (scheduler delay)
bpftrace -e '
tracepoint:sched:sched_wakeup
/args->pid == $1/               # Java thread é o wakee (sendo acordado)
{ @wakeup[args->pid] = nsecs; }

tracepoint:sched:sched_switch
/args->next_pid == $1/           # Java thread está prestes a rodar
{
    if (@wakeup[args->next_pid]) {
        @runq_lat_us = hist((nsecs - @wakeup[args->next_pid]) / 1000);
        delete(@wakeup[args->next_pid]);
    }
}' $(pgrep java | head -1)
```

### 3.3 uprobes para JVM — Limitações e Workarounds

```bash
# uprobes: attacham em funções de user space (símbolo em ELF)

# JVM: código JIT é gerado dinamicamente → SEM símbolos ELF!
# uprobes NÃO funcionam diretamente em código JIT

# Workaround 1: attachar em CÓDIGO NATIVO do JDK (não JIT)
# JVM tem código nativo em libjvm.so com símbolos
uprobe:/usr/lib/jvm/java-21-openjdk/lib/server/libjvm.so:G1CollectedHeap::collect

# Workaround 2: usar USDT (User Statically Defined Tracepoints)
# JVM tem USDTs em alguns pontos (JDK 18+):
bpftrace -e 'usdt:/usr/lib/jvm/.../libjvm.so:hotspot:gc__begin { printf("GC start\n"); }'

# Listar USDTs disponíveis:
tplist -l /usr/lib/jvm/.../libjvm.so 2>/dev/null | grep hotspot

# Workaround 3: usar async-profiler que já usa AsyncGetCallTrace
# eBPF + async-profiler: profiling sem JVMTI

# Workaround 4: perf-map-agent → mapeia JIT symbols para /tmp/perf-<pid>.map
# Permite perf e bpftrace verem funções JIT com nomes!
# github.com/jvm-profiling-tools/perf-map-agent
java -agentpath:libperfmap.so=unfoldall MainClass
# Agora bpftrace e perf podem ver JIT methods por nome
```

### 3.4 Flame Graphs com eBPF + JVM

```bash
# Passo 1: instalar perf-map-agent
git clone https://github.com/jvm-profiling-tools/perf-map-agent
cd perf-map-agent && cmake . && make

# Passo 2: iniciar JVM com agent
java -XX:+PreserveFramePointer \
     -agentpath:./out/libperfmap.so=unfoldall \
     MyApp

# -XX:+PreserveFramePointer: garante que frame pointers estejam corretos
# Necessário para perf/eBPF capturarem stacks corretamente

# Passo 3: gerar perf map para JIT symbols
# Automaticamente criado em /tmp/perf-<pid>.map

# Passo 4: coletar com perf (usa eBPF internamente)
perf record -F 99 -p $(pgrep java) --call-graph dwarf -g -- sleep 30

# Passo 5: gerar flame graph
perf script | stackcollapse-perf.pl | flamegraph.pl > jvm-flamegraph.svg
# Agora os stacks mostram nomes de métodos JIT!

# Alternativa mais simples: async-profiler com kernel frames
./profiler.sh -e cpu -d 30 -f flamegraph.html --all-user --kernel $(pgrep java)
```

---

## 4. Observar

### 4.1 Setup do Ambiente

```bash
# Verificar suporte a eBPF
uname -r  # Linux 5.0+ necessário para a maioria das features
ls /sys/kernel/debug/tracing/  # debugfs deve estar montado

# Instalar bpftrace
sudo apt-get install bpftrace              # Ubuntu 20.04+
sudo dnf install bpftrace                 # Fedora 32+
# ou compilar: github.com/bpftrace/bpftrace

# Verificar instalação
sudo bpftrace -e 'BEGIN { print("bpftrace OK\n"); }'

# Permissões necessárias:
# root ou CAP_BPF + CAP_PERFMON (Linux 5.8+)
sudo -E bpftrace script.bt
```

### 4.2 Script Completo de Diagnóstico JVM

```bash
#!/usr/bin/env bpftrace
// jvm_diagnosis.bt
// Uso: sudo bpftrace jvm_diagnosis.bt -p $(pgrep java)
// Duração: 30 segundos de coleta

BEGIN {
    printf("JVM Diagnosis Started. PID: %d\n", $1);
    printf("Collecting for 30 seconds...\n");
}

// Syscall latência
tracepoint:syscalls:sys_enter_futex /pid == $1/ { @futex_start[tid] = nsecs; }
tracepoint:syscalls:sys_exit_futex /pid == $1 && @futex_start[tid]/ {
    @futex_us = hist((nsecs - @futex_start[tid]) / 1000);
    delete(@futex_start[tid]);
}

tracepoint:syscalls:sys_enter_read /pid == $1/ { @read_start[tid] = nsecs; }
tracepoint:syscalls:sys_exit_read /pid == $1 && @read_start[tid]/ {
    @read_us = hist((nsecs - @read_start[tid]) / 1000);
    delete(@read_start[tid]);
}

// Context switches saindo do processo Java
tracepoint:sched:sched_switch /args->prev_pid == $1/ {
    @ctx_switches_from++;
    @ctx_switch_reason[args->prev_state] = count();
}

// Page faults
software:major-faults:1 /pid == $1/ { @major_faults++; }
software:minor-faults:1 /pid == $1/ { @minor_faults++; }

END {
    printf("\n=== JVM Diagnosis Results ===\n");
    printf("\nFutex (lock) latency (microseconds):\n");
    print(@futex_us);
    printf("\nRead latency (microseconds):\n");
    print(@read_us);
    printf("\nContext switches from Java: %d\n", @ctx_switches_from);
    printf("Minor page faults: %d\n", @minor_faults);
    printf("Major page faults: %d\n", @major_faults);
    
    // Limpa variáveis temporárias
    clear(@futex_start); clear(@read_start);
}
```

---

## 5. Medir

### 5.1 Análise de I/O Latência

```bash
# Comparar I/O latência vista pela JVM vs vista pelo kernel
# JVM (via JFR):
jcmd <pid> JFR.start duration=30s filename=io.jfr
# Analisar: jdk.SocketRead, jdk.FileRead events

# Kernel (via bpftrace):
sudo bpftrace -e '
tracepoint:block:block_rq_issue { @issue[args->dev, args->sector] = nsecs; }
tracepoint:block:block_rq_complete {
    if (@issue[args->dev, args->sector]) {
        @disk_latency_us = hist((nsecs - @issue[args->dev, args->sector]) / 1000);
        delete(@issue[args->dev, args->sector]);
    }
}' 

# Se disk_latency_us > JFR SocketRead:
# → diferença é overhead de kernel buffer, scheduler, etc.
# → candidato para io_uring ou Direct I/O
```

---

## 6. Tuning

### 6.1 Interpretando Resultados de eBPF

```bash
# Futex latency alta (>1ms):
# → synchronized contention ou ReentrantLock contention
# → correlacionar com async-profiler lock mode
./profiler.sh -e lock -d 30 -f locks.html <pid>

# Run queue latency alta (>5ms):
# → CPU saturada ou CPU affinity problema
# → verificar: top, mpstat, ou taskset para pinning

# Major page faults:
# → heap sendo swapped out! → aumentar Xmx ou reduzir sistema
# → verificar: free -h, vmstat

# Context switches excessivos:
# → threads bloqueando em I/O ou locks frequentemente
# → considerar: aumentar pool size ou redesenho com virtual threads
```

---

## 7. Anti-Patterns

### 7.1 bpftrace em Produção sem Filtro de PID

```bash
# RUIM: rastreia TODOS os processos → overhead alto
bpftrace -e 'tracepoint:syscalls:sys_enter_read { @reads++; }'

# BOM: filtra apenas o PID alvo
bpftrace -e 'tracepoint:syscalls:sys_enter_read /pid == $1/ { @reads++; }' <pid>

# Overhead do eBPF: geralmente < 1% mesmo sem filtro
# Mas histograms e maps crescem → usar filtros para minimizar
```

### 7.2 Confundir Kernel Time com JVM Time

```bash
# bpftrace vê tempo no kernel — inclui overhead de kernel, não apenas JVM
# Ex: SocketRead de 5ms no JFR pode ser:
#   1ms: JVM → kernel (syscall overhead)
#   2ms: TCP stack (retransmit? congestion?)
#   1ms: scheduler (run queue wait)
#   1ms: memcpy de kernel para JVM heap

# Para isolar cada componente, combine:
# - JFR: visão da JVM
# - bpftrace: syscall e scheduler latency
# - netstat/ss: TCP state
# - perf stat: hardware counters
```

---

## 8. War Stories

### 8.1 O Scheduler que Causava P99 de 50ms

**Contexto:** Serviço crítico com P99 de 50ms. JFR não mostrava GC, locks, ou I/O com essa latência. JVM parecia saudável.

**bpftrace revelou:**
```bash
sudo bpftrace -e '
tracepoint:sched:sched_wakeup /args->pid == <pid_java>/ {
    @wakeup[args->pid] = nsecs;
}
tracepoint:sched:sched_switch /args->next_pid == <pid_java>/ {
    if (@wakeup[args->next_pid]) {
        @runq = hist((nsecs - @wakeup[args->next_pid]) / 1000000);
        delete(@wakeup[args->next_pid]);
    }
}'
# @runq:
# [0, 1)  → 98% das vezes
# [1, 2)  → 1%
# [32, 64) → 0.5%
# [48, 64) → 0.3% ← 50ms run queue latency!
```

**Root cause:** 3 Java microserviços no mesmo host físico + batch job de CPU intensivo. O batch job saturava CPUs, causando run queue latency de 48-64ms para o serviço crítico.

**Fix:** CPU affinity — batch job em cores isolados com `taskset`, serviço crítico em cores dedicados.

---

## 9. Lab Prático

```bash
# Setup (requer Linux com bpftrace instalado)

# 1. Instalar dependências
sudo apt-get install bpftrace linux-tools-common linux-perf

# 2. Iniciar aplicação Java de teste
java -XX:+PreserveFramePointer -Xmx512m SimpleServer &
JAVA_PID=$!

# 3. Rastrear syscalls por 10 segundos
sudo timeout 10 bpftrace -e '
tracepoint:raw_syscalls:sys_enter /pid == '"$JAVA_PID"'/ {
    @[ksym(args->id)] = count();
}
END { print(@); }'

# 4. Latência de futex (locks)
sudo timeout 30 bpftrace -e '
tracepoint:syscalls:sys_enter_futex /pid == '"$JAVA_PID"'/ {
    @start[tid] = nsecs;
}
tracepoint:syscalls:sys_exit_futex /pid == '"$JAVA_PID"' && @start[tid]/ {
    @lat_us = hist((nsecs - @start[tid]) / 1000);
    delete(@start[tid]);
}
END { print(@lat_us); }'

# 5. (Opcional) perf-map-agent para JIT symbol resolution
# Baixe de: github.com/jvm-profiling-tools/perf-map-agent
java -agentpath:./libperfmap.so $JAVA_PID
perf record -F 99 -p $JAVA_PID --call-graph fp -g -- sleep 10
perf script | /path/to/stackcollapse-perf.pl | /path/to/flamegraph.pl > flamegraph.svg
```

---

## 10. Leitura Canônica

- **Brendan Gregg — BPF Performance Tools** (livro O'Reilly, 2019)
- **bpftrace reference guide:** github.com/bpftrace/bpftrace/blob/master/docs/reference_guide.md
- **Liz Rice — Learning eBPF** (O'Reilly 2023)
- **BCC tools:** github.com/iovisor/bcc — coleção de ferramentas eBPF prontas
- **perf-map-agent:** github.com/jvm-profiling-tools/perf-map-agent
- **JVM USDTs:** wiki.openjdk.org/display/HotSpot/DTrace+Probes

---

## 11. Auto-Avaliação

1. Por que uprobes não funcionam diretamente em código JIT gerado pela JVM?
2. O que é run queue latency e por que o JFR não a reporta?
3. Qual a diferença entre kprobes, tracepoints e uprobes em bpftrace?
4. Como perf-map-agent resolve o problema de símbolos JIT para ferramentas eBPF/perf?
5. Por que `-XX:+PreserveFramePointer` é necessário para flame graphs com eBPF/perf?

<details>
<summary>Gabarito</summary>

1. uprobes funcionam patcheando bytes em posições de memória de um binário ELF com símbolos estáticos. Código JIT é gerado em memória em tempo de execução, em endereços dinâmicos sem símbolos no ELF da JVM. O kernel não sabe que esse código existe como "função" com nome. É como tentar attachar em um método que ainda não existe quando o programa começa.

2. Run queue latency é o tempo que uma thread passa esperando para ser escalonada pela CPU após ser acordada (wakeup) — a thread está "runnable" mas todas as CPUs estão ocupadas com outras threads. JFR mede eventos dentro do contexto da JVM: quando a thread está rodando, o JFR consegue registrar. Mas durante o tempo de run queue, a thread está do ponto de vista do kernel "pronta", e do ponto de vista da JVM simplesmente "não está rodando ainda" — um intervalo invisível para o JFR.

3. **kprobes**: attacham dinamicamente no início/fim de qualquer função do kernel — muito flexíveis mas com overhead maior (patching dinâmico). **tracepoints**: pontos instrumentados estaticamente no código do kernel — mais estáveis entre versões, menor overhead. **uprobes**: attacham em funções de processos user space via ELF symbols — úteis para bibliotecas e binários nativos. Tracepoints são preferidos quando disponíveis por serem mais estáveis.

4. perf-map-agent é um agente JVMTI que se registra na JVM e recebe notificações de compilação JIT. Para cada método compilado, escreve uma entrada em `/tmp/perf-<pid>.map` com o endereço de memória, tamanho, e nome do método Java. Quando perf ou bpftrace coletam stacks, consultam esse arquivo para converter endereços de memória em nomes de métodos legíveis.

5. `PreserveFramePointer` instrui o JIT a preservar o registrador `rbp` como frame pointer (em vez de usá-lo como registrador de uso geral, o que aumenta throughput mas destrói a cadeia de frame pointers). Para fazer stack unwinding (reconstruir a call stack), ferramentas como perf e eBPF precisam seguir a cadeia de frame pointers: `rsp → rbp → caller rbp → caller-caller rbp → ...`. Sem `-XX:+PreserveFramePointer`, stacks JIT ficam truncados ou incorretos em flame graphs.

</details>
