# Módulo 1.7.1 — Linux e OS para Engenheiros JVM

> **Pré-requisitos:** [Módulo 1.1.1 — Metodologia], [Módulo 1.2.1 — Mapa da JVM], [Módulo 1.3.2 — Lendo GC Logs]
> **Tempo estimado:** 4–5 horas
> **Pilar:** 7 — Plataforma, OS & Hardware
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot) sobre Linux com cgroups v2. Comportamentos que mudaram por versão de kernel ou de JDK são sinalizados.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de autenticação passou a apresentar pausas de vários segundos, esporádicas, sem correlação com carga. A investigação começou onde investigações de pausa começam: GC logs. As pausas registradas pelo coletor eram normais — dezenas de milissegundos. O JFR não mostrava contenção. O flame graph de CPU era plano.

Depois de duas semanas, alguém comparou o relógio. As pausas de aplicação, medidas pelo cliente, eram muito maiores do que qualquer coisa que a JVM registrasse — e o intervalo entre "a JVM diz que a pausa acabou" e "o cliente recebe resposta" era o tempo que estava faltando. A JVM estava dizendo a verdade: ela não estava pausada por GC. Ela estava esperando o kernel devolver páginas de memória que tinham sido enviadas para swap.

O ponto do módulo: **a JVM é um processo Linux**, e uma parte considerável dos incidentes de latência que chegam como "problema de GC" ou "problema de JVM" acontece em uma camada onde nenhuma ferramenta Java enxerga. Quando isso ocorre, você pode passar semanas analisando o lugar errado com ferramentas excelentes — ou trinta segundos olhando quatro arquivos em `/proc`.

### Por que isso importa

**Tabela 1.7.1-1 — O que degenera sem o modelo**

| Sintoma | Causa no OS | Onde olhar |
|---|---|---|
| Pausa de aplicação muito maior que a pausa registrada pelo GC | Páginas do heap em swap; major page faults durante a coleta | `VmSwap` em `/proc/<pid>/status`; `majflt` em `/proc/<pid>/stat` |
| Processo desaparece sem exceção, sem log, sem shutdown hook | OOM killer (do host ou do cgroup) enviou `SIGKILL` | `dmesg`, `journalctl -k`, eventos do pod |
| Latência errática com CPU aparentemente ociosa | Throttling de CPU por cgroup | `nr_throttled` em `/sys/fs/cgroup/cpu.stat` |
| `SocketException: Too many open files` | Limite de descritores atingido | `Max open files` em `/proc/<pid>/limits` |
| `OutOfMemoryError: unable to create native thread` | Limite de processos/threads, não falta de heap | `Max processes` em `/proc/<pid>/limits` |
| Desempenho diferente entre hosts idênticos | Alocação cruzando nós NUMA | `numastat -p <pid>` |
| Container reiniciando com `-Xmx` "que cabe" | Memória fora do heap não foi orçada | `memory.current` versus `memory.max` |

### Sintomas comuns

- Horas de análise de GC log sem achar a causa — porque a causa não está no GC.
- Processo morto sem rastro: o `SIGKILL` do OOM killer não pode ser interceptado, então não há shutdown hook, não há heap dump, não há última linha de log.
- Um pod que sobe, funciona e reinicia sempre no mesmo horário — o horário do batch.
- Métricas de CPU do container em 40% enquanto a aplicação se comporta como saturada.

---

## 2. Fundamentos Conceituais

### O modelo mental: a JVM é um inquilino

A JVM administra o heap com um cuidado extremo — gerações, regiões, barreiras. Mas ela administra **endereços virtuais**. Quem decide se um endereço virtual tem RAM física por trás, e quando essa RAM pode ser tomada de volta, é o kernel. As duas administrações são independentes, e o desalinhamento entre elas produz a classe de incidente deste módulo.

Três consequências que decorrem imediatamente:

1. O GC pode "pausar" por muito mais tempo do que ele mesmo registra, se as páginas que ele percorre precisarem ser buscadas no disco.
2. Reservar memória (`-Xmx`) não é o mesmo que ocupá-la, e nenhum dos dois é o mesmo que o kernel garanti-la.
3. O kernel pode matar o processo sem negociação, e sem que o processo tenha oportunidade de reagir.

### Definições

**Processo e threads.** A JVM é um processo com um espaço de endereçamento. Cada thread Java corresponde a uma *task* do kernel (criada por `clone` com `CLONE_THREAD`), visível em `/proc/<pid>/task/` e em `ps -T`.

**VMA (Virtual Memory Area).** Região contígua do espaço de endereçamento com atributos uniformes. A JVM cria VMAs por `mmap` para heap, metaspace, code cache e cada stack de thread. Visíveis em `/proc/<pid>/maps` e detalhadas em `smaps`.

**Demand paging.** RAM física é atribuída no primeiro **acesso**, não na reserva. `mmap` reserva endereços; o kernel só materializa a página quando ela é tocada.

**Page fault.** Interrupção ao acessar um endereço virtual sem mapeamento válido em RAM.
- **Minor fault:** a página é atribuída sem tocar o disco — o kernel pega uma página livre, zera e mapeia. Ordem de microssegundo.
- **Major fault:** a página precisa vir do disco — swap ou arquivo mapeado. O custo é o da mídia (ver Tabela 1.7.1-4).

**Swap.** Área de disco para onde o kernel move páginas anônimas sob pressão. Para a JVM é especialmente ruim: o GC percorre o heap de forma que a heurística de páginas "frias" do kernel erra sistematicamente — a página que ninguém tocou há minutos será tocada na próxima marcação.

**OOM killer.** Mecanismo do kernel que escolhe e mata um processo quando a memória se esgota. Envia `SIGKILL`. Existe em duas variedades que se comportam de forma diferente e são constantemente confundidas: o **global**, do host, e o **do cgroup**, disparado quando um grupo excede `memory.max`.

**cgroup v2.** A interface unificada de limitação de recursos. Containers Docker e Kubernetes a usam para CPU (`cpu.max`), memória (`memory.max`), I/O e PIDs.

**THP (Transparent Huge Pages).** Mecanismo do kernel que promove conjuntos de páginas de 4 KB a páginas de 2 MB, reduzindo pressão sobre a TLB. Tem três modos — `always`, `madvise`, `never` — e a diferença entre eles é o centro de uma das discussões mais mal informadas da área (Seção 6).

### Terminologia de `/proc`

**Tabela 1.7.1-2 — Campos que importam, e onde eles realmente ficam**

| Campo | Arquivo | Significado |
|---|---|---|
| `VmRSS` | `/proc/<pid>/status` | RAM física ocupada agora |
| `VmHWM` | `/proc/<pid>/status` | **Pico de RSS** — a marca d'água de memória física |
| `VmPeak` | `/proc/<pid>/status` | **Pico de memória virtual** — inclui tudo que foi reservado |
| `VmSwap` | `/proc/<pid>/status` | Páginas do processo atualmente em swap. Deve ser `0` |
| `Threads` | `/proc/<pid>/status` | Número de tasks |
| `minflt` (campo 10) | `/proc/<pid>/stat` | Minor faults acumulados |
| `majflt` (campo 12) | `/proc/<pid>/stat` | **Major faults acumulados** — cada um custou I/O |
| `Max open files` | `/proc/<pid>/limits` | Limite de descritores |
| `Max processes` | `/proc/<pid>/limits` | Limite de threads/processos |
| `nr_throttled`, `throttled_usec` | `/sys/fs/cgroup/cpu.stat` | Períodos e tempo em que o cgroup foi throttled |

> **Armadilha:** duas confusões custam horas de diagnóstico e aparecem em quase todo runbook copiado. A primeira: **`VmPeak` não é pico de RSS.** Ele é pico de memória *virtual*, e em uma JVM é enorme e irrelevante — o heap inteiro é reservado no startup. O pico de memória física é `VmHWM`. A segunda: **contadores de page fault não existem em `/proc/<pid>/status`.** Eles estão em `/proc/<pid>/stat`, como campos posicionais. Um `grep MajFlt /proc/<pid>/status` não retorna erro: retorna **nada** — e um script que ecoa esse nada imprime uma linha em branco que se lê como "zero major faults, tudo bem".

### O orçamento de memória de uma JVM

`-Xmx` é uma parcela do consumo, não o total:

```
Total ≈ Heap (-Xmx)
      + Metaspace + Compressed Class Space
      + Code Cache (ReservedCodeCacheSize, default 240 MB com tiered)
      + Thread stacks (N_threads × ThreadStackSize, default 1 MB em Linux x86-64/aarch64)
      + Direct/Mapped buffers (MaxDirectMemorySize)
      + Estruturas internas do GC (remembered sets, mark bitmaps, card tables)
      + Buffers de JFR, símbolos, JNI, malloc do runtime
```

**Tabela 1.7.1-3 — Parcelas fora do heap, com o comando que mede cada uma**

| Parcela | Ordem de grandeza típica | Como medir de verdade |
|---|---|---|
| Metaspace | dezenas a algumas centenas de MB | `jcmd <pid> VM.native_memory summary` |
| Code Cache | até 240 MB reservados; ocupação bem menor | `jcmd <pid> Compiler.codecache` |
| Thread stacks | `N × 1 MB` reservado; RSS muito menor | `jcmd <pid> VM.native_memory` e `VmRSS` |
| Direct buffers | do tamanho que a aplicação pedir | `jcmd <pid> VM.native_memory` |
| GC interno | 1–10% do heap, varia por coletor | `-Xlog:gc+heap+exit` |

Note que a lista de reservas é maior que a de residentes: stacks e code cache reservam muito mais do que usam. Por isso a regra "some tudo" superestima, e a regra "só o `-Xmx`" subestima. **O único número confiável é o medido**: NMT ligado com `-XX:NativeMemoryTracking=summary` e `memory.current` do cgroup sob carga real. O restante são pontos de partida para o primeiro deploy.

---

## 3. Base Teórica

### Memória virtual e o custo de cada camada

```
Espaço virtual do processo          Kernel                     Hardware
──────────────────────────          ──────                     ────────
VMA [heap Java]      ─┐
VMA [metaspace]       │      tabelas de página            TLB (cache de
VMA [code cache]      ├───→  PGD → PUD → PMD → PTE  ───→  traduções, algumas
VMA [stack thread 1]  │      (virtual → físico)            milhares de entradas)
VMA [...]            ─┘                                            │
                                                            páginas físicas

Custo de um acesso, por caminho percorrido:
  1. Acerto na TLB ............................ ~1 ns
  2. Falta na TLB, tabelas em cache ........... ~10–30 ns (page walk)
  3. Minor fault (página não mapeada) ......... ~1 µs
  4. Major fault (página em swap) ............. ver Tabela 1.7.1-4
```

**Tabela 1.7.1-4 — Custo de um major fault por mídia**

| Mídia | Latência por página | 10.000 páginas |
|---|---|---|
| NVMe | ~50–200 µs | 0,5–2 s |
| SSD SATA | ~100–500 µs | 1–5 s |
| HDD | ~5–10 ms | 50–100 s |
| Rede (swap remoto, EBS lento) | dezenas de ms | minutos |

> **Armadilha:** boa parte do material sobre swap e JVM foi escrita quando swap significava disco rotacional, e repete "10 ms por page fault" como se fosse constante universal. Em NVMe o custo é duas ordens de grandeza menor. Isso **não** torna o swap aceitável — 6.400 major faults durante uma coleta ainda são de 0,3 a 1,3 s acrescentados a uma pausa que deveria ter dezenas de milissegundos, e o efeito sobre a cauda de latência é devastador. Mas se você usar 10 ms para estimar em um host com NVMe, vai calcular uma pausa de um minuto, não encontrá-la, e descartar a hipótese certa.

### Por que swap e GC se dão tão mal

O kernel decide o que enviar para swap por aproximação de LRU: páginas não tocadas recentemente são candidatas. A hipótese por trás disso — quem não foi usado, não será usado — é razoável para a maioria dos processos e **falsa para um heap gerenciado**:

- O GC percorre o grafo de objetos vivos periodicamente, tocando páginas que a aplicação não toca há muito tempo.
- Coletores que compactam **movem** objetos, tocando tanto a origem quanto o destino.
- A página "fria" que o kernel escolheu enviar ao disco é exatamente a que a próxima marcação vai visitar.

O resultado é patológico: o kernel envia páginas do old gen para o swap, o GC as traz de volta na coleta seguinte, e a pressão de memória que causou o swap é agravada pelo próprio ato de trazê-las. Daí `vm.swappiness` baixo ser recomendação clássica para JVM — e daí, também, a recomendação mais forte: **dimensionar para que a pressão não ocorra**, porque `swappiness=1` apenas adia.

### CFS, EEVDF e latência de escalonamento

> **Específico de versão (kernel 6.6+):** o CFS (*Completely Fair Scheduler*), que governou o Linux por quinze anos, foi **substituído pelo EEVDF** (*Earliest Eligible Virtual Deadline First*) no kernel 6.6, de outubro de 2023. Vários dos tunables clássicos (`sched_latency_ns`, `sched_min_granularity_ns`) foram removidos ou ressignificados em favor de `sched_base_slice_ns`. Runbooks que ajustam aqueles sysctls não têm efeito em kernels modernos. O modelo mental de `vruntime` continua útil; os botões, não.

O que permanece verdadeiro nos dois escalonadores, e é o que importa para a JVM:

```
O escalonador divide a CPU entre as tasks RUNNABLE.
Existe um piso de granularidade: fatias muito pequenas seriam
dominadas pelo custo da própria troca de contexto.

Com N tasks runnable em C núcleos:
  cada uma recebe aproximadamente C/N da capacidade;
  o tempo entre execuções cresce proporcionalmente a N.

Custo de uma troca de contexto: ~1–10 µs diretos,
mais o custo indireto — cache e TLB frias na volta,
que costuma ser maior que o direto.
```

A consequência prática já apareceu no Módulo 1.5.2: um pool grande demais não só não ajuda como piora, porque adiciona pressão ao escalonador e reduz a localidade de cache de cada thread. E a consequência menos óbvia: as threads de GC e de compilação JIT competem no mesmo escalonador que as threads de aplicação. Em um host com CPU saturada, a pausa de GC aumenta porque as threads de GC **esperam para rodar**.

### cgroups v2 e throttling de CPU

```
/sys/fs/cgroup/cpu.max  →  "200000 100000"
                             QUOTA  PERIOD  (microssegundos)
                             = 200 ms de CPU a cada 100 ms = 2 vCPUs

Mecânica:
  A cada período de 100 ms, o cgroup recebe 200 ms de crédito.
  Consumiu tudo antes do fim do período? Todas as tasks são
  suspensas até o próximo período começar.
```

O detalhe que torna isso um problema específico de JVM: o crédito é consumido por **soma de todos os núcleos**. Uma pausa STW com 8 threads de GC em um container com quota de 2 vCPUs esgota o crédito do período em 25 ms de tempo de parede — e as threads de GC ficam suspensas até o período virar. Uma pausa que seria de 30 ms passa a ser de 100 ms ou mais, e nada no GC log explica a diferença.

```bash
cat /sys/fs/cgroup/cpu.stat
# usage_usec 123456789
# nr_periods 45678        ← períodos decorridos
# nr_throttled 1234       ← períodos em que houve throttling
# throttled_usec 5678901  ← tempo total suspenso
```

A métrica acionável é a razão `nr_throttled / nr_periods`. Valores acima de alguns por cento indicam que o dimensionamento de CPU está apertado para o padrão de rajada da aplicação — e a JVM é, por natureza, uma aplicação de rajada: GC e JIT chegam em picos.

---

## 4. Funcionamento na JVM

### Como a JVM pega memória do kernel

```
1. Reserva (startup):
   mmap(NULL, <Xmx>, PROT_NONE, MAP_PRIVATE|MAP_ANONYMOUS|MAP_NORESERVE, -1, 0)
   → cria a VMA do heap com o tamanho máximo
   → nenhuma RAM física é atribuída
   → VmPeak sobe; VmRSS não se move

2. Commit (conforme o heap cresce):
   mprotect(..., PROT_READ|PROT_WRITE) na faixa que passa a ser usável
   → ainda sem RAM física: só torna a faixa acessível

3. Primeiro toque (durante a execução):
   a aplicação aloca um objeto em uma página nunca tocada
   → minor page fault → kernel atribui e zera uma página → ~1 µs
   → VmRSS sobe

4. Uncommit (quando o coletor devolve memória):
   a JVM informa ao kernel que a faixa pode ser recuperada
   → VmRSS cai; um acesso futuro àquela faixa gera novo minor fault
```

### `AlwaysPreTouch`: o que ele faz de verdade

```bash
java -Xms8g -Xmx8g -XX:+AlwaysPreTouch -jar app.jar
```

Com essa flag, a JVM escreve em cada página do heap commitado durante a inicialização. O efeito é **antecipar todos os minor faults e a zeragem de páginas para o startup**, de modo que a operação normal não seja interrompida por eles.

> **Armadilha:** a afirmação, muito repetida, de que `AlwaysPreTouch` "elimina major page faults" ou "protege o heap do swap" está errada — e o erro é de camada. Minor fault é atribuição de página, custa ~1 µs, e é isso que a flag antecipa. Major fault é leitura de disco, e uma página pré-tocada pode ser enviada para swap normalmente, cinco minutos depois, se houver pressão de memória. A defesa contra swap é dimensionamento, `vm.swappiness` e, no limite, páginas travadas — não pre-touch.
>
> O ganho real da flag é **previsibilidade**: você troca um custo difuso, distribuído pelo aquecimento e visível como jitter nas primeiras coletas, por um custo concentrado e conhecido no startup. Em serviços de longa duração isso quase sempre compensa. Em funções serverless com startup no caminho crítico, quase sempre não.

O custo do startup é proporcional a `-Xms` e à quantidade de memória a zerar. Duas interações valem registro: com `-Xms` diferente de `-Xmx`, apenas a parte commitada é pré-tocada; e com THP em modo `madvise` mais `-XX:+UseTransparentHugePages`, o pre-touch percorre páginas de 2 MB em vez de 4 KB, o que o torna substancialmente mais rápido (Seção 6).

### O que acontece com o OS durante uma pausa de GC

```
1. Início da parada:
   a JVM sinaliza que as threads devem parar no próximo safepoint.
   Cada thread verifica um poll de safepoint em pontos seguros
   (retorno de método, back-edge de laço). Quando o poll indica
   parada, a thread trapeia e estaciona.

2. Percurso do heap:
   as threads de GC leem o grafo de objetos vivos.
   → páginas residentes: acesso normal, dominado por cache e TLB
   → páginas em swap: MAJOR FAULT — a thread de GC bloqueia
     em I/O de disco no meio da pausa

3. Cópia e compactação:
   objetos sobreviventes são movidos, tocando páginas de origem e destino.
   Se o destino nunca foi tocado: minor fault por página.

4. Retomada:
   duração total = trabalho de GC + faults + tempo esperando CPU
                   (se houver throttling ou contenção no host)
```

> **Insight:** as três parcelas do passo 4 explicam por que o `Total time for which application threads were stopped` do GC log pode ser muito maior que a soma das fases relatadas — e por que a latência observada pelo cliente pode ser maior ainda. Cada uma tem um diagnóstico diferente: faults se veem em `majflt`, espera por CPU se vê em `nr_throttled`, e trabalho de GC se vê no próprio log. Atribuir tudo ao coletor é o erro que o Módulo 1.3.2 combate, e este módulo fornece as outras duas medidas.

> **Específico de versão (JDK 10+, JEP 312):** o mecanismo de parada não é mais uma única página global protegida que todas as threads liam. Com *thread-local handshakes*, cada thread tem seu próprio poll, o que permite parar threads individualmente sem parar todas — usado por várias operações da JVM, inclusive coleta de stack trace. O modelo de "escrever em uma página faz todo mundo parar" descreve o HotSpot até o JDK 9.

### O OOM killer, em duas variedades

```
Badness score (simplificado):
  score ≈ (RSS + swap + tabelas de página) / memória disponível × 1000
          ajustado por oom_score_adj (−1000 a +1000)

  oom_score_adj = −1000 → o processo é isento
```

**Tabela 1.7.1-5 — Os dois OOM killers**

| | OOM global (host) | OOM de cgroup |
|---|---|---|
| Disparo | Memória física do host esgotada | Grupo excedeu `memory.max` |
| Escolha da vítima | Maior badness score do host | Processo dentro do grupo |
| Registro | `dmesg` / `journalctl -k` no host | `memory.events` do cgroup; eventos do orquestrador |
| `oom_score_adj` ajuda? | Sim | Pouco — o grupo estourou de qualquer forma |
| Em Kubernetes | Afeta o nó inteiro | O caso comum: `OOMKilled`, exit code 137 |

> **Armadilha:** ajustar `oom_score_adj` manualmente é um conselho de host bare metal aplicado indevidamente a containers. Em Kubernetes, **o kubelet define `oom_score_adj` a partir da classe de QoS do pod** (Guaranteed, Burstable, BestEffort) — escrever outro valor entra em conflito com o controlador e pode ser revertido. E, mais importante, o caso que realmente derruba pods é o OOM de cgroup, para o qual `oom_score_adj` é praticamente irrelevante: o grupo excedeu o limite e alguém dentro dele vai morrer. A defesa correta em container é orçar a memória fora do heap (Tabela 1.7.1-3), não brigar com o assassino.

A defesa que funciona nos dois casos:

```bash
-XX:+ExitOnOutOfMemoryError      # sai de forma controlada antes de estourar o cgroup
-XX:+HeapDumpOnOutOfMemoryError  # com HeapDumpPath em volume que sobreviva ao pod
```

### Detecção de container: `UseContainerSupport`

> **Específico de versão:** `-XX:+UseContainerSupport` existe e é default **desde o JDK 10** (com backport para o 8u191). Em qualquer JDK moderno, a JVM lê os limites do cgroup em vez dos números do host.

```
A JVM lê no startup:
  /sys/fs/cgroup/memory.max  →  base para MaxRAMPercentage
  /sys/fs/cgroup/cpu.max     →  ActiveProcessorCount

Consequências do ActiveProcessorCount, que costumam passar despercebidas:
  ParallelGCThreads, ConcGCThreads, CICompilerCount,
  ForkJoinPool.commonPool(), scheduler de virtual threads —
  todos dimensionados a partir dele.
```

```bash
# Confira o que a JVM enxergou de dentro do container:
java -XX:+PrintFlagsFinal -version | grep -E "MaxHeapSize|ActiveProcessorCount|ParallelGCThreads"
```

Sem `MaxRAMPercentage` explícito, o default é **25%** do limite do container — conservador, e frequentemente o motivo de um pod de 4 GB rodar com 1 GB de heap e coletar sem parar. Elevar para 60–75% é comum; o número certo sai da Tabela 1.7.1-3 com NMT medido.

### Threads da JVM no escalonador

```bash
ps -T -p <pid> -o spid,comm,pcpu --sort=-pcpu | head -20
```

**Tabela 1.7.1-6 — Threads internas e o que a CPU delas indica**

| Thread | CPU alta significa | Onde investigar |
|---|---|---|
| `GC Thread#N` | Taxa de alocação alta ou heap apertado | GC log (Módulo 1.3.2) |
| `C2 CompilerThread#N` | Recompilação e deoptimização frequentes | `jcmd Compiler.codecache`, `jdk.Deoptimization` |
| `VM Thread` | Operações de VM frequentes (safepoints) | `-Xlog:safepoint` |
| `ForkJoinPool-*-worker` | Carriers de virtual thread ou `commonPool` | Módulo 1.5.2 |
| `Finalizer` | Backlog de finalização | Ver nota abaixo |

> **Específico de versão (JDK 18+, JEP 421):** *finalization* está **deprecada para remoção** e pode ser desligada com `--finalization=disabled`. Uma thread `Finalizer` ocupada hoje é sintoma de código legado, não uma condição normal a ser tolerada: o caminho atual é `Cleaner`, `try-with-resources` e, para memória nativa, `Arena` da FFM API. Vale diagnosticar com `jcmd <pid> GC.finalizer_info` — e tratar como dívida a ser paga, não como parâmetro a ser ajustado.

---

## 5. Ferramentas e Instrumentação

### Hierarquia de comandos

```bash
# ─── CPU ────────────────────────────────────────────────────────
top -H -p <pid>                    # por thread
pidstat -t -p <pid> 1              # por thread, com histórico
mpstat -P ALL 1 5                  # por núcleo, para ver desbalanceamento

# ─── MEMÓRIA ────────────────────────────────────────────────────
grep -E "VmRSS|VmHWM|VmSwap|Threads" /proc/<pid>/status
pmap -x <pid>                      # RSS e swap por mapeamento
free -h

# ─── PAGE FAULTS (em /proc/<pid>/stat, NÃO em status) ───────────
awk '{print "minflt="$10"  majflt="$12}' /proc/<pid>/stat
ps -o min_flt,maj_flt -p <pid>     # forma legível equivalente

# ─── SWAP ───────────────────────────────────────────────────────
vmstat 1 10                        # colunas si/so: swap in/out por segundo
grep VmSwap /proc/<pid>/status

# ─── DESCRITORES E THREADS ──────────────────────────────────────
ls /proc/<pid>/fd | wc -l
grep "Max open files" /proc/<pid>/limits
ls /proc/<pid>/task | wc -l
grep "Max processes"  /proc/<pid>/limits

# ─── CONTAINER (cgroup v2) ──────────────────────────────────────
cat /sys/fs/cgroup/cpu.max         # "QUOTA PERIOD" ou "max PERIOD"
cat /sys/fs/cgroup/cpu.stat        # nr_periods, nr_throttled, throttled_usec
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.events   # oom, oom_kill: contadores do cgroup

# ─── PRESSÃO (PSI, kernel 4.20+) ────────────────────────────────
cat /proc/pressure/memory          # some=... full=...: tempo parado por falta de RAM
cat /proc/pressure/cpu
cat /proc/pressure/io

# ─── OOM KILLER ─────────────────────────────────────────────────
dmesg -T | grep -iE "out of memory|killed process"
journalctl -k --since "-1h" | grep -i oom
```

> **Insight:** o PSI (*Pressure Stall Information*) é a adição mais útil e menos conhecida dessa lista. Ele responde diretamente à pergunta que interessa — "quanto tempo o meu processo passou **parado** esperando memória, CPU ou I/O?" — em vez de exigir que você a infira de utilização. `some` é a fração de tempo em que ao menos uma task ficou parada; `full`, em que todas ficaram. Um `full` de memória diferente de zero é evidência direta de thrashing, e chega antes do OOM killer.

### Script de diagnóstico

**Listing 1.7.1-1 — `jvm-os-diag.sh`**

```bash
#!/usr/bin/env bash
# Uso: ./jvm-os-diag.sh [pid]
set -u
PID="${1:-$(pgrep -f 'java' | head -1)}"
[ -z "${PID:-}" ] && { echo "uso: $0 <pid>"; exit 1; }
[ -d "/proc/$PID" ] || { echo "processo $PID não existe"; exit 1; }

echo "=== Diagnóstico OS para JVM — PID $PID — $(date -Is) ==="

echo "--- Processo ---"
ps -p "$PID" -o pid,ppid,pcpu,pmem,rss,vsz,nlwp,etime,comm --no-headers

echo "--- Memória ---"
grep -E "^(VmRSS|VmHWM|VmPeak|VmSwap|Threads):" "/proc/$PID/status"

echo "--- Page faults (acumulados desde o início) ---"
awk '{printf "  minor=%s  major=%s\n", $10, $12}' "/proc/$PID/stat"

echo "--- Descritores ---"
FD_COUNT=$(ls "/proc/$PID/fd" 2>/dev/null | wc -l)
FD_LIMIT=$(awk '/^Max open files/{print $4}' "/proc/$PID/limits")
echo "  abertos=$FD_COUNT  limite=$FD_LIMIT"
if [[ "$FD_LIMIT" =~ ^[0-9]+$ ]] && (( FD_COUNT > FD_LIMIT * 80 / 100 )); then
    echo "  ALERTA: acima de 80% do limite de descritores"
fi

echo "--- Threads ---"
TH_COUNT=$(ls "/proc/$PID/task" | wc -l)
TH_LIMIT=$(awk '/^Max processes/{print $3}' "/proc/$PID/limits")
echo "  threads=$TH_COUNT  limite=$TH_LIMIT"

echo "--- cgroup v2 ---"
if [ -f /sys/fs/cgroup/cpu.max ]; then
    echo "  cpu.max: $(cat /sys/fs/cgroup/cpu.max)"
    awk '/^nr_periods|^nr_throttled|^throttled_usec/{printf "  %s: %s\n", $1, $2}' \
        /sys/fs/cgroup/cpu.stat
fi
if [ -f /sys/fs/cgroup/memory.max ]; then
    echo "  memory.max:     $(cat /sys/fs/cgroup/memory.max)"
    echo "  memory.current: $(cat /sys/fs/cgroup/memory.current)"
    [ -f /sys/fs/cgroup/memory.events ] && \
        awk '/^oom/{printf "  memory.events %s: %s\n", $1, $2}' /sys/fs/cgroup/memory.events
fi

echo "--- Pressão (PSI) ---"
for r in cpu memory io; do
    [ -f "/proc/pressure/$r" ] && echo "  $r: $(head -1 "/proc/pressure/$r")"
done

echo "--- THP ---"
[ -f /sys/kernel/mm/transparent_hugepage/enabled ] && \
    echo "  enabled: $(cat /sys/kernel/mm/transparent_hugepage/enabled)" && \
    echo "  defrag:  $(cat /sys/kernel/mm/transparent_hugepage/defrag)"
grep -E "^(AnonHugePages|THP_enabled)" "/proc/$PID/status" 2>/dev/null

echo "--- OOM recente ---"
dmesg -T 2>/dev/null | grep -iE "out of memory|killed process" | tail -5 \
    || echo "  (sem permissão para ler dmesg ou nenhum evento)"
```

### Lendo `vmstat`

```bash
vmstat 2 30
```

| Coluna | Significado | Como interpretar com JVM |
|---|---|---|
| `r` | Tasks na fila de execução | Persistentemente acima do número de núcleos: CPU saturada |
| `b` | Tasks em sono ininterrupto | Diferente de zero de forma sustentada: espera por I/O |
| `swpd` | KB em swap | Deve ser 0 para JVM de baixa latência |
| `si` / `so` | KB/s entrando/saindo de swap | **Qualquer valor sustentado é o problema**, independente da magnitude |
| `cs` | Trocas de contexto por segundo | Normalize por núcleo e por requisição antes de julgar |
| `wa` | CPU esperando I/O | Relevante se a aplicação não faz I/O de disco — sugere swap |

> **Armadilha:** limiares absolutos do tipo "`cs` acima de 10 mil por segundo indica contenção" circulam bastante e não significam nada sem contexto. Dez mil trocas por segundo em 64 núcleos atendendo 50 mil requisições é ruído; em 2 núcleos atendendo 100 requisições é patologia. Normalize sempre — por núcleo e por unidade de trabalho — e compare com o **baseline da própria aplicação**, que é a única referência que vale.

---

## 6. Metodologia Prática

### Do sintoma à camada certa

```
1. SEPARAR as camadas antes de investigar
   ├── A JVM registra a pausa? .......... GC/JIT → Módulos 1.3.x e 1.4.x
   ├── A JVM NÃO registra? .............. OS: swap, throttling, escalonamento
   └── O processo morreu sem log? ....... OS: OOM killer (qual dos dois?)

2. COLETAR o mínimo suficiente (dois minutos de trabalho)
   ├── grep -E "VmRSS|VmHWM|VmSwap" /proc/<pid>/status
   ├── awk '{print $10, $12}' /proc/<pid>/stat        (antes e depois)
   ├── cat /sys/fs/cgroup/cpu.stat  e  memory.events
   ├── cat /proc/pressure/{cpu,memory,io}
   └── dmesg -T | grep -i "killed process"

3. CORRELACIONAR no tempo
   ├── delta de majflt durante a pausa longa × duração da pausa
   ├── nr_throttled versus a janela do incidente
   └── pausa do GC log × pausa observada pelo cliente

4. REMEDIAR na camada em que o problema está
   ├── Swap ................ dimensionar; vm.swappiness=1; conferir memory.max
   ├── Throttling .......... ver as quatro opções abaixo
   ├── OOM de cgroup ....... orçar memória fora do heap; ExitOnOutOfMemoryError
   ├── Descritores/threads . LimitNOFILE / LimitNPROC no systemd
   └── THP ................. madvise + UseTransparentHugePages (ver adiante)

5. PERSISTIR
   └── sysctl.d, unidade systemd, values do Helm — nunca só no shell
```

### Throttling: quatro respostas, não uma

Aumentar o limite de CPU é a resposta óbvia e frequentemente a pior. As quatro opções, em ordem de custo:

1. **Dimensionar as threads internas para a quota.** A JVM já usa `ActiveProcessorCount`, mas a ergonomia é generosa: em quota de 2 vCPUs, `ParallelGCThreads` e `CICompilerCount` ainda podem consumir o crédito do período em rajada. Ajustar `-XX:ParallelGCThreads` explicitamente costuma reduzir throttling sem custo nenhum de infraestrutura.
2. **Aumentar o *period*, não a quota.** Um `cpu.max` de `"200000 100000"` e outro de `"400000 200000"` dão a mesma média, mas o segundo tolera rajadas duas vezes maiores sem suspender. Rajada é o padrão natural de GC e JIT.
3. **Aumentar a quota.** Funciona, custa dinheiro e não corrige a causa se a causa for a ergonomia do item 1.
4. **Remover o CPU limit, mantendo requests.** Prática comum em plataformas de latência sensível justamente por causa deste módulo: sem limit não há throttling, e a competição entre pods é mediada por *shares*. Exige um cluster com folga e boa vizinhança — é decisão de plataforma, não de serviço.

### THP: o trade-off que a recomendação universal esconde

> **Armadilha:** "desabilite THP em qualquer servidor com JVM" é a recomendação mais repetida — e mais desatualizada — desta área. Ela nasceu do modo **`always`** com defrag síncrono, em que o kernel tentava compactar memória no caminho da falta de página, produzindo *stalls* de dezenas de milissegundos em momentos imprevisíveis. Esse comportamento é real e é ruim. Mas ele não é "THP": é um dos três modos.

**Tabela 1.7.1-7 — Modos de THP e a JVM**

| Configuração | Comportamento | Adequação |
|---|---|---|
| `enabled=always`, `defrag=always` | O kernel promove tudo e compacta sincronamente | Ruim para latência: é a origem da má fama |
| `enabled=always`, `defrag=defer` ou `madvise` | Promove tudo, compacta em segundo plano | Aceitável; ainda promove memória que não se beneficia |
| `enabled=madvise`, `defrag=madvise` **+ `-XX:+UseTransparentHugePages`** | Só quem pede recebe. A JVM pede para o heap | **A combinação recomendada** para heaps grandes |
| `enabled=never` | Sem huge pages transparentes | Defensável em latência ultrabaixa; abre mão do ganho de TLB |

O ganho de páginas de 2 MB é real: um heap de 8 GB precisa de dois milhões de entradas de TLB com páginas de 4 KB, contra quatro mil com 2 MB. Como a TLB tem alguns milhares de entradas, a diferença aparece na marcação de GC, que é justamente o percurso de memória mais desfavorável que existe. Somado ao `AlwaysPreTouch`, o pre-touch fica mais rápido porque percorre páginas 512 vezes maiores.

```bash
# Host (persistir em /etc/systemd/system/ ou no boot, não só no shell):
echo madvise > /sys/kernel/mm/transparent_hugepage/enabled
echo madvise > /sys/kernel/mm/transparent_hugepage/defrag

# JVM:
java -Xms8g -Xmx8g -XX:+UseTransparentHugePages -XX:+AlwaysPreTouch -jar app.jar

# Confirmar que o heap está efetivamente em huge pages:
grep AnonHugePages /proc/<pid>/status
grep -E "AnonHugePages|Rss" /proc/<pid>/smaps | head -20
```

A decisão continua sendo um trade-off e depende do seu SLO. O que não é defensável é aplicar `never` sem saber qual dos três modos estava configurado, nem medir o efeito.

### Configuração de partida

```bash
# Kernel (persistir em /etc/sysctl.d/99-jvm.conf):
vm.swappiness = 1            # 0 desabilita completamente e pode antecipar o OOM killer
vm.max_map_count = 262144    # heaps grandes e muitos mapeamentos

# Limites (unidade systemd — ulimit no shell não persiste):
# [Service]
# LimitNOFILE=65536
# LimitNPROC=65536

# JVM:
java \
  -Xms4g -Xmx4g \
  -XX:MaxRAMPercentage=75 \
  -XX:+AlwaysPreTouch \
  -XX:+UseTransparentHugePages \
  -XX:+ExitOnOutOfMemoryError \
  -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/dumps/ \
  -XX:NativeMemoryTracking=summary \
  -Xlog:gc*:file=/var/log/gc.log:time,uptime,pid:filecount=5,filesize=50m \
  -jar app.jar
```

Cada linha tem justificativa neste módulo, e nenhuma é universal: `AlwaysPreTouch` penaliza startup, `UseTransparentHugePages` exige o modo `madvise` no host, e `MaxRAMPercentage=75` só é seguro depois de você orçar o que está fora do heap com NMT.

---

## 7. Hands-on / Laboratório

### Objetivo

Observar, com os seus números, três coisas que nenhuma ferramenta Java mostra: o efeito do pre-touch sobre os minor faults, o custo de um major fault sob pressão de memória, e o throttling de CPU em um cgroup.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
SO:       Linux com cgroups v2 (kernel 5.8+ recomendado; verifique com
          `stat -fc %T /sys/fs/cgroup` → deve retornar cgroup2fs).
          WSL2 funciona para as Partes 1 e 2; a Parte 3 exige systemd
          ou cgroups delegados.
CPU:      mínimo 4 núcleos
RAM:      mínimo 4 GB disponíveis
Extras:   stress-ng, sysstat (para pidstat/mpstat)
Tempo:    ~10 min de execução + 60 min de análise
```

Reaproveite o `pom.xml` do laboratório 1.1.1 e crie os arquivos abaixo em `src/main/java/lab/`.

### Parte 1 — Pre-touch e minor faults

**Listing 1.7.1-2 — `src/main/java/lab/HeapToucher.java`**

```java
package lab;

import java.util.Random;

/** Aloca e retém um grafo de objetos, tocando o heap de forma
 *  parecida com uma aplicação real em aquecimento. */
public class HeapToucher {

    public static void main(String[] args) throws Exception {
        int mb = args.length > 0 ? Integer.parseInt(args[0]) : 512;
        System.out.printf("startup até main: %d ms%n",
            java.lang.management.ManagementFactory.getRuntimeMXBean().getUptime());

        byte[][] retido = new byte[mb][];
        Random rnd = new Random(42);
        long t0 = System.nanoTime();
        for (int i = 0; i < mb; i++) {
            retido[i] = new byte[1024 * 1024];
            retido[i][rnd.nextInt(retido[i].length)] = 1;   // garante o toque
        }
        long ms = (System.nanoTime() - t0) / 1_000_000;
        System.out.printf("alocou e tocou %d MB em %d ms%n", mb, ms);

        // Mantém o processo vivo para inspeção de /proc
        System.out.println("pid=" + ProcessHandle.current().pid() + " — Enter para sair");
        System.in.read();
        System.out.println(retido.length);   // impede eliminação
    }
}
```

```bash
mvn -q clean package

# Sem pre-touch:
java -Xms1g -Xmx1g -cp target/benchmarks.jar lab.HeapToucher 512 &
PID=$!; sleep 2
awk '{print "minor="$10"  major="$12}' /proc/$PID/stat

# Com pre-touch (execute em outro terminal, mesmo procedimento):
java -Xms1g -Xmx1g -XX:+AlwaysPreTouch -cp target/benchmarks.jar lab.HeapToucher 512 &
```

> **Medido:** os números são os que **você** vai obter. O que observar: com `AlwaysPreTouch`, o tempo de startup até `main` cresce visivelmente e o contador de **minor** faults já está alto **antes** de qualquer alocação da aplicação; sem a flag, o startup é rápido e os minor faults crescem durante o laço de alocação. Em ambos os casos, `major` deve permanecer **zero** — porque não há pressão de memória, e é exatamente esse o ponto: pre-touch atua sobre minor faults, não sobre major.

### Parte 2 — O custo real de um major fault

```bash
# Terminal 1 — aplicação com heap grande em relação à RAM disponível:
java -Xms2g -Xmx2g -XX:+AlwaysPreTouch -Xlog:gc:file=/tmp/gc.log:time,uptime \
     -cp target/benchmarks.jar lab.HeapToucher 1500 &
PID=$!

# Terminal 2 — antes da pressão:
awk '{print "major="$12}' /proc/$PID/stat
grep VmSwap /proc/$PID/status
cat /proc/pressure/memory

# Terminal 3 — provoca pressão (ajuste o valor à sua RAM livre):
stress-ng --vm 2 --vm-bytes 75% --timeout 60s

# Terminal 2 — durante e depois:
watch -n1 'awk "{print \"major=\"\$12}" /proc/'$PID'/stat; \
           grep VmSwap /proc/'$PID'/status; \
           head -1 /proc/pressure/memory'
```

> **Medido:** o que observar, com os seus números: `VmSwap` deixa de ser zero, o contador de **major** faults começa a crescer, e a linha `full` de `/proc/pressure/memory` deixa de ser zero. Correlacione com `/tmp/gc.log`: as pausas registradas durante a janela de pressão devem ser visivelmente maiores que as anteriores. Calcule `delta_majflt × latência_da_sua_mídia` (Tabela 1.7.1-4) e compare com o acréscimo observado na pausa — a ordem de grandeza deve bater. Se não bater, você descobriu algo sobre a sua mídia de swap, e essa é a lição.

### Parte 3 — Throttling de CPU

```bash
# Cria um escopo com quota de 0,5 vCPU (cgroups v2, via systemd):
systemd-run --user --scope -p CPUQuota=50% \
    java -Xms512m -Xmx512m -XX:+UseParallelGC \
         -Xlog:gc:file=/tmp/gc-throttled.log:time,uptime \
         -cp target/benchmarks.jar lab.HeapToucher 400

# Em outro terminal, localize o cgroup do processo e observe:
CG=$(awk -F: '{print $3}' /proc/<pid>/cgroup | head -1)
watch -n1 "grep -E 'nr_periods|nr_throttled|throttled_usec' /sys/fs/cgroup$CG/cpu.stat"

# Compare com a execução sem quota:
java -Xms512m -Xmx512m -XX:+UseParallelGC \
     -Xlog:gc:file=/tmp/gc-normal.log:time,uptime \
     -cp target/benchmarks.jar lab.HeapToucher 400
```

> **Medido:** compare as pausas de GC nos dois logs e a razão `nr_throttled / nr_periods` no caso limitado. O efeito a observar é que **as pausas de GC crescem sem que nada tenha mudado no coletor, no heap ou na taxa de alocação** — a diferença inteira está no fato de as threads de GC serem suspensas no meio da coleta. Se `nr_throttled` for zero, aumente a carga (mais MB) ou reduza a quota até o efeito aparecer.

### Critério de sucesso

- [ ] Você consegue mostrar, com números seus, que `AlwaysPreTouch` desloca **minor** faults para o startup e não altera **major** faults.
- [ ] Sob pressão de `stress-ng`, `VmSwap` e o contador de major faults crescem, e o `full` de `/proc/pressure/memory` deixa de ser zero.
- [ ] O acréscimo nas pausas de GC durante a pressão é da mesma ordem de grandeza que `delta_majflt × latência da mídia`.
- [ ] Com `CPUQuota=50%`, `nr_throttled` é diferente de zero e as pausas de GC são maiores que na execução sem quota.
- [ ] Você consegue explicar, para cada um dos três experimentos, por que o GC log sozinho não permitiria chegar ao diagnóstico.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.** Os números são ilustrativos da forma do problema, não medições colhidas.

### Caso 1 — Picos periódicos que o JFR não via

**Sintoma.** Um serviço de cache em bare metal apresentava picos de latência de algumas dezenas de milissegundos, em intervalo regular. GC logs limpos na janela dos picos; JFR sem contenção de lock nem I/O; flame graph de CPU sem hotspot.

**Primeira hipótese, errada.** Atribuíram a um job de manutenção da aplicação, por causa da periodicidade. Desligaram o job. Os picos continuaram, no mesmo intervalo.

**O que a evidência mostrou.** A regularidade era a pista mais forte, e ela apontava para fora do processo. `cat /sys/kernel/mm/transparent_hugepage/enabled` retornou `[always] madvise never`, e `defrag` também estava em `always`. O rastreamento de eventos de kernel relacionados a huge pages mostrou atividade de compactação coincidindo com os picos.

**Causa raiz.** Com `defrag=always`, a compactação de memória para formar huge pages acontecia de forma **síncrona** no caminho da falta de página. A thread que sofria a falta ficava parada enquanto o kernel reorganizava memória física.

**Correção.** Mudança para `madvise` nos dois arquivos e `-XX:+UseTransparentHugePages` na JVM — de modo que o heap continuasse recebendo páginas de 2 MB, com o benefício de TLB, sem que o kernel promovesse memória alheia de forma síncrona.

**Lição metodológica.** Duas. Primeira: **periodicidade regular sem correlação com carga é assinatura de causa externa ao processo** — kernel, hypervisor, vizinho no host. Segunda, e mais cara: a correção fácil seria `never`, e teria funcionado. Também teria abandonado o ganho de TLB em um serviço com heap grande, sem que ninguém medisse o que foi perdido. "Funcionou" e "foi a melhor escolha" não são a mesma coisa.

### Caso 2 — O pod que reiniciava no horário do batch

**Sintoma.** Uma API em Kubernetes reiniciava uma vez por dia, sempre na mesma faixa de horário, sem stack trace e sem última linha de log. A equipe procurava por deadlock e por vazamento de memória há semanas.

**O que a evidência mostrou.** O primeiro comando útil não foi na JVM: `kubectl describe pod` mostrou `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`. O 137 é `128 + 9` — `SIGKILL`. Nenhum log Java existiria, porque `SIGKILL` não permite shutdown hook.

**Causa raiz.** O limite de memória do pod era de 2 GiB e o `-Xmx` estava em 2 g. Durante o job de relatórios, o heap se aproximava do máximo e as parcelas fora do heap — metaspace, code cache, stacks das threads do batch, buffers diretos da serialização — somavam algumas centenas de megabytes. O total do cgroup ultrapassava o limite, e o OOM killer do cgroup matava o processo. A JVM nunca chegou a lançar `OutOfMemoryError`: do ponto de vista dela, havia heap.

**Correção.** Orçar a memória fora do heap com `-XX:NativeMemoryTracking=summary` sob a carga do batch, ajustar `-XX:MaxRAMPercentage` para deixar a folga medida, e adicionar `-XX:+ExitOnOutOfMemoryError` para que uma eventual exaustão de heap produzisse uma saída controlada, com heap dump, antes do `SIGKILL`.

**Lição metodológica.** `-Xmx` igual ao limite do container é a receita mais comum de `OOMKilled`, e a mais difícil de diagnosticar de dentro da JVM — porque, de dentro dela, não há nada errado. Em incidentes de "morreu sem log", a primeira pergunta não é sobre o heap: é qual foi o exit code.

---

## 9. Anti-patterns

### 1. `-Xmx` igual ao limite de memória do container

```yaml
# Errado — nenhuma folga para o que existe fora do heap
resources:
  limits:
    memory: 4Gi
# com -Xmx4g
```

O processo é morto por `SIGKILL` do cgroup assim que a soma de heap, metaspace, code cache, stacks e buffers diretos ultrapassar o limite — sem exceção Java, sem heap dump, sem shutdown hook. A correção é orçar o que está fora do heap (Tabela 1.7.1-3) **com NMT medido sob a sua carga**, e usar `-XX:MaxRAMPercentage` para deixar essa folga.

### 2. Atribuir a `AlwaysPreTouch` uma proteção contra swap

```bash
# Raciocínio errado:
#   "com AlwaysPreTouch não há major page faults durante a operação"
java -Xms8g -Xmx8g -XX:+AlwaysPreTouch -jar app.jar
```

A flag antecipa **minor** faults. Uma página pré-tocada é enviada para swap normalmente se houver pressão de memória, e o major fault subsequente acontece do mesmo jeito. O ganho é previsibilidade — custo concentrado no startup em vez de difuso na operação. Contra swap: dimensionar, `vm.swappiness=1`, e monitorar `VmSwap` e `/proc/pressure/memory`.

### 3. Desabilitar THP por reflexo

```bash
# Aplicado sem verificar o que estava configurado nem medir o efeito:
echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

O problema clássico é `defrag=always` (compactação síncrona), não huge pages em si. A alternativa que preserva o ganho de TLB é `enabled=madvise` + `defrag=madvise` + `-XX:+UseTransparentHugePages` (Tabela 1.7.1-7). `never` continua defensável para latência ultrabaixa — desde que seja uma decisão medida, e não um item copiado de um checklist de 2014.

### 4. `kill -9` como primeiro recurso

```bash
# Errado
kill -9 <pid>
```

`SIGKILL` não pode ser interceptado: sem shutdown hooks, sem flush de conexões, sem heap dump, com o arquivo de JFR truncado. A sequência correta:

```bash
kill -TERM <pid>
for i in $(seq 30); do kill -0 <pid> 2>/dev/null || break; sleep 1; done
kill -0 <pid> 2>/dev/null && kill -9 <pid>

# Kubernetes: terminationGracePeriodSeconds coerente com o tempo real de drenagem
```

### 5. Ignorar os limites de descritores e de processos

```bash
# Sintoma A: java.net.SocketException: Too many open files
grep "Max open files" /proc/<pid>/limits
ls /proc/<pid>/fd | wc -l

# Sintoma B: java.lang.OutOfMemoryError: unable to create native thread
#            (não é falta de heap — é limite de tasks ou de memória nativa)
grep "Max processes" /proc/<pid>/limits
ls /proc/<pid>/task | wc -l
```

Persistir na unidade systemd (`LimitNOFILE`, `LimitNPROC`) — `ulimit` no shell não sobrevive ao próximo start. E note que o segundo `OutOfMemoryError` engana pelo nome: um heap dump não ajuda, porque o problema não está no heap.

### 6. Não alertar sobre OOM kill

```yaml
# A métrica do node_exporter é node_vmstat_oom_kill (collector vmstat,
# lendo o campo oom_kill de /proc/vmstat).
- alert: OOMKillDetected
  expr: increase(node_vmstat_oom_kill[5m]) > 0
  annotations:
    summary: "OOM killer atuou em {{ $labels.instance }}"

# Em Kubernetes, o sinal complementar (OOM de cgroup, que não aparece no acima):
- alert: PodOOMKilled
  expr: increase(kube_pod_container_status_restarts_total[10m]) > 0
        and on(pod) kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} == 1
```

Sem esse alerta, o incidente chega como "o serviço caiu sem motivo" e consome horas de análise de logs de aplicação que, por definição, não contêm nada.

---

## 10. Checklist Operacional

### Antes do deploy

- [ ] Memória fora do heap **medida** com `-XX:NativeMemoryTracking=summary` sob carga real — e não estimada por regra de bolso?
- [ ] `-Xmx` ou `MaxRAMPercentage` deixa a folga medida dentro de `memory.max`?
- [ ] `-XX:+ExitOnOutOfMemoryError` e `-XX:+HeapDumpOnOutOfMemoryError` com `HeapDumpPath` em volume que sobrevive ao restart?
- [ ] `vm.swappiness ≤ 1` (ou swap desabilitado, como em nós Kubernetes por padrão), persistido em `sysctl.d`?
- [ ] Modo de THP **verificado** (`enabled` e `defrag`) e decisão tomada com base na Tabela 1.7.1-7 — com `-XX:+UseTransparentHugePages` se o modo for `madvise`?
- [ ] `LimitNOFILE` e `LimitNPROC` na unidade systemd, não no shell?
- [ ] `ActiveProcessorCount` conferido de dentro do container, e `ParallelGCThreads` avaliado para a quota?
- [ ] Alertas para `node_vmstat_oom_kill`, `OOMKilled` do pod, `nr_throttled/nr_periods` e `VmSwap`?
- [ ] `/proc/pressure/*` exportado como métrica — é o sinal mais antecipado que existe?
- [ ] `-Xlog:gc*` com rotação configurada, e o horizonte de retenção cobre o intervalo entre incidentes?

### Durante o incidente

- [ ] Exit code verificado **antes** de procurar logs de aplicação (137 = `SIGKILL`)?
- [ ] `dmesg -T | grep -i "killed process"` e `memory.events` do cgroup consultados?
- [ ] `VmSwap` e delta de `majflt` (campo 12 de `/proc/<pid>/stat`) medidos ao redor da pausa?
- [ ] `nr_throttled / nr_periods` comparado com o baseline?
- [ ] `/proc/pressure/{cpu,memory,io}` coletado?
- [ ] Pausa registrada pelo GC log comparada com a pausa observada pelo cliente — e a diferença atribuída a uma camada específica?
- [ ] Contagem de descritores e de threads comparada com os respectivos limites?
- [ ] Estado das threads verificado quanto a `D` (sono ininterrupto = espera de I/O)?

---

## 11. Deep Dive

### Huge pages explícitas

Diferente de THP, as *hugetlb* são reservadas antecipadamente pelo administrador e nunca são enviadas para swap:

```bash
# 1. Reservar — faça CEDO no boot: a reserva falha se a memória já estiver fragmentada
echo 4096 > /proc/sys/vm/nr_hugepages          # 4096 × 2 MB = 8 GB
grep Huge /proc/meminfo                        # confirme HugePages_Total e _Free

# 2. Permitir que o usuário da JVM as use
#    - o processo precisa de memlock suficiente (LimitMEMLOCK no systemd)
#    - para memória compartilhada, vm.hugetlb_shm_group com o GID do usuário

# 3. Usar
java -Xms8g -Xmx8g -XX:+UseLargePages -XX:+AlwaysPreTouch -jar app.jar

# 4. CONFIRMAR — este passo não é opcional
java -Xms8g -Xmx8g -XX:+UseLargePages -Xlog:pagesize -version
grep Huge /proc/meminfo                        # HugePages_Free deve ter caído
```

> **Armadilha:** se as huge pages não puderem ser obtidas, a JVM **não falha**: ela emite um aviso e cai silenciosamente para páginas de 4 KB. Você fica com a flag na linha de comando, a convicção de que ativou, e nenhum dos benefícios. O passo 4 é o que distingue configurar de acreditar ter configurado.

O ganho vem da cobertura de TLB e concentra-se nas fases de marcação do GC, que percorrem muita memória com pouca localidade. A magnitude depende do tamanho do heap, do coletor e do padrão de acesso da aplicação — meça no seu caso, com o mesmo workload, em vez de adotar um percentual publicado.

### NUMA

```
Socket 0 (nó 0)                    Socket 1 (nó 1)
├── N núcleos                      ├── N núcleos
├── DRAM local                     ├── DRAM local
└── L3 própria                     └── L3 própria
         └──────── UPI/Infinity Fabric ────────┘

Latências (ordem de grandeza, servidores modernos):
  DRAM local ......... ~80–100 ns
  DRAM remota ........ ~150–300 ns    → fator ~2–3×
```

> **Armadilha:** aparece com frequência a afirmação de que o acesso local seria de ~10 ns. Isso é latência de **cache L2/L3**, não de DRAM. Nenhum acesso à memória principal custa 10 ns. Usar esse número faz o fator NUMA parecer 4–8× e leva a decisões de tuning desproporcionais ao ganho real. O Módulo 1.7.2 detalha a hierarquia completa.

```bash
numactl --hardware              # nós, núcleos por nó, e a matriz de distâncias
numastat -p <pid>               # numa_hit, numa_miss, local_node, other_node

# Confinar o processo a um nó (se ele couber lá):
numactl --cpunodebind=0 --membind=0 java -jar app.jar

# Ou deixar a JVM distribuir o heap por nó:
java -XX:+UseNUMA -jar app.jar
```

> **Específico de versão:** `-XX:+UseNUMA` **não é um recurso genérico da JVM**. O Parallel GC é NUMA-aware há muitos anos, e o **G1 passou a ser no JDK 14 (JEP 345, apenas Linux)**. Com Serial, ZGC ou Shenandoah, a flag é aceita e **não produz** o particionamento descrito — o ZGC tem tratamento próprio de NUMA, não controlado por ela. Confira o coletor antes de prescrever a flag, e verifique o efeito com `-Xlog:gc+heap+numa` e `numastat` antes e depois.

Vale ainda registrar o limite do que `UseNUMA` compra: ele melhora a localidade de **alocação** (TLABs por nó). Um objeto promovido para a old gen por uma thread de GC de outro nó pode acabar longe da thread que o usa, e nenhuma flag conserta isso. Para latência determinística em processo que cabe em um nó, confinar com `numactl` costuma ser mais efetivo do que distribuir.

### `smaps`: onde a memória realmente está

```bash
# Soma de RSS e swap por tipo de mapeamento:
awk '/^[0-9a-f]/ { nome = ($NF ~ /^\[|\//) ? $NF : "[anon]" }
     /^Rss:/     { rss[nome]  += $2 }
     /^Swap:/    { swap[nome] += $2 }
     END { for (n in rss)
             printf "%-40s RSS=%8.1f MB  Swap=%6.1f MB\n", n, rss[n]/1024, swap[n]/1024 }' \
    /proc/<pid>/smaps | sort -k2 -rn | head -20

# Quanto do heap está em huge pages:
grep -E "^AnonHugePages" /proc/<pid>/smaps | awk '{s+=$2} END {print s/1024 " MB"}'
```

O `smaps` é o instrumento que fecha a lacuna entre "a JVM diz que usa X" e "o cgroup diz que o processo usa Y". Ele mostra, mapeamento por mapeamento, quanto é residente, quanto está em swap e quanto está em huge pages — e é onde se descobre que a diferença estava em buffers diretos, em bibliotecas nativas ou em stacks de threads.

### `perf` para o que está abaixo da JVM

```bash
# Contadores de hardware do processo:
perf stat -p <pid> -- sleep 10
# page-faults, context-switches, cpu-migrations, cache-misses, branch-misses

# Onde o tempo de kernel está sendo gasto:
perf record -g -p <pid> -- sleep 30
perf report --stdio --sort=comm,dso | head -40

# Requer permissão; em container:
#   host: sysctl kernel.perf_event_paranoid=1
#   docker run --cap-add SYS_ADMIN ...
```

Para stacks Java integradas às de kernel é necessário `-XX:+PreserveFramePointer` e um mapa de símbolos — assunto do Módulo 1.6.1, que trata de profiling propriamente dito.

### `strace`: útil, caro, e só em staging

```bash
# Resumo por syscall — comece por aqui:
strace -c -f -p <pid> -- sleep 30

# Syscalls individuais com duração, filtrando as lentas:
strace -T -f -p <pid> -e trace=read,write,openat,futex 2>&1 \
  | awk -F'<' '/</ { d = $NF + 0; if (d > 0.1) print }'
```

O `strace` intercepta cada syscall com `ptrace`, e a sobrecarga é da ordem de uma a duas ordens de grandeza sobre o custo de cada chamada. Em um processo com muitas syscalls, isso muda o comportamento que você quer observar — e pode, por si só, causar timeouts em produção. Use `-c` para o resumo, prefira `perf trace` ou eBPF quando disponíveis, e nunca anexe a um processo produtivo sem plano de saída.

---

## 12. Exercícios

### Básico

**B1.** Um host tem 16 GB de RAM e 8 núcleos. A JVM roda com `-Xms8g -Xmx8g`, `vm.swappiness=60`, THP em `always` com `defrag=always`, e `Max open files` em 1024. Liste os problemas em ordem de risco e escreva a configuração corrigida, justificando cada mudança.

**B2.** Você recebe: "o serviço reiniciou às 03:17, sem log de erro; o arquivo de log termina às 03:16:52". Liste, em ordem, os três primeiros comandos que executaria e o que cada um permite concluir ou descartar.

**B3.** Uma JVM tem `-Xmx6g`, 150 threads, e a aplicação usa buffers diretos. Explique por que a soma "6 GB + metaspace + code cache + 150 × 1 MB + direct" é um mau ponto de partida para o `memory.max` do container, e descreva o procedimento correto para chegar ao número.

### Intermediário

**I1.** Um serviço tem p99 de 45 ms enquanto o GC log mostra pausa máxima de 8 ms. O flame graph de CPU é plano. Descreva a investigação completa das causas de OS possíveis, com os comandos exatos e o que cada resultado permitiria **descartar** — a ordem importa, e uma hipótese descartada vale tanto quanto uma confirmada.

**I2.** Projete o sizing de um serviço Spring Boot com, medido em 30 dias: heap máximo de 2,8 GB, metaspace de 280 MB, 180 threads no pico, 256 MB de buffers diretos e 200 MB de code cache ocupado. Defina `memory.limits`, `memory.requests`, as flags da JVM e os alertas — justificando a folga escolhida.

**I3.** Um container com quota de 2 vCPUs apresenta `nr_throttled/nr_periods` de 0,25 e pausas de GC três vezes maiores que em bare metal com o mesmo heap. Explique o mecanismo e ordene as quatro remediações da Seção 6 por custo e efeito neste caso.

### Avançado

**A1.** Em um servidor de 2 nós NUMA, uma JVM com heap de 100 GB está lenta. `numastat -p <pid>` mostra 60% das páginas no nó 0 e 40% no nó 1, e as threads de GC concentradas no nó 0. Usando latência local de ~90 ns e remota de ~220 ns, estime o custo adicional de uma marcação que percorra 30 GB. Depois discuta por que a estimativa é um **limite superior** e quais efeitos reais a reduzem — e proponha a correção, verificando primeiro se ela se aplica ao coletor em uso.

**A2.** Escreva o playbook completo de preparação de um servidor bare metal (32 núcleos, 256 GB de RAM, NVMe) para uma JVM com SLO de p99 abaixo de 20 ms. Cubra: THP, huge pages explícitas, swappiness, limites, NUMA, isolamento de CPU e flags da JVM. Para **cada** item, declare: a justificativa, o comando de verificação de que surtiu efeito, e em que condição você tomaria a decisão oposta.

**A3.** Escreva um script que, dado um PID, decida entre quatro diagnósticos — pressão de memória, throttling de CPU, exaustão de descritores e saturação de I/O — e emita a evidência que sustenta a conclusão. Cada leitura deve ser validada quanto a não retornar vazio, e o script deve distinguir "métrica saudável" de "métrica não coletada".

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1:** Em ordem de risco. **(1) `-Xmx8g` em 16 GB é o problema mais grave**, porque não deixa espaço para as parcelas fora do heap **nem** para o page cache do sistema; sob carga, o kernel começa a fazer swap do heap, e o Módulo mostra por que isso é patológico para um coletor. Reduza para 8–10 GB de total de processo (heap na casa de 6–8 GB) ou aumente a RAM. **(2) `swappiness=60`** é o default do kernel e é agressivo demais aqui: coloque em 1 — não em 0, que desabilita completamente e pode antecipar o OOM killer em vez de degradar. **(3) THP `always`+`defrag=always`** é a configuração que causa stalls síncronos de compactação: mude para `madvise`/`madvise` e adicione `-XX:+UseTransparentHugePages`, preservando o ganho de TLB (a alternativa `never` é defensável, mas perde o ganho e deve ser medida). **(4) `Max open files` em 1024** é baixo para qualquer serviço de rede: 65536 na unidade systemd via `LimitNOFILE`. **Acrescente ainda** `-XX:+AlwaysPreTouch` (previsibilidade), `-XX:+ExitOnOutOfMemoryError` e `-XX:+HeapDumpOnOutOfMemoryError`, e ligue NMT para medir o que hoje é estimativa.

**B2:** (1) **Exit code**, antes de qualquer coisa: `systemctl status <serviço>` ou `kubectl describe pod`. Um 137 (`128+9`) indica `SIGKILL` e reorienta toda a investigação — explica de imediato por que não há log, porque `SIGKILL` não permite shutdown hook. Um 1 ou 143 apontaria para outro caminho. (2) **`dmesg -T | grep -iE "out of memory|killed process"`** e, em container, `memory.events` do cgroup: distingue o OOM global do OOM de cgroup, que têm correções diferentes (Tabela 1.7.1-5). (3) **`journalctl -k --since "03:00" --until "03:30"`**: contextualiza com o resto do kernel — pode revelar erro de hardware, reset de disco, oom de outro processo no mesmo host. Só depois desses três é que faz sentido abrir logs de aplicação. A ordem é o ponto do exercício: os três primeiros comandos são todos fora da JVM.

**B3:** Porque a soma mistura **reserva** com **residência**. Os 150 MB de stacks são espaço de endereçamento reservado (1 MB por thread), e o RSS real costuma ser uma fração pequena disso, já que a maioria das threads não usa pilha profunda. O code cache reserva 240 MB por default e tipicamente ocupa muito menos. Somar tudo superestima e leva a pedir memória que não será usada — o que em Kubernetes custa dinheiro e piora o binpacking. Somar só o `-Xmx` subestima e produz `OOMKilled`. **Procedimento correto:** (i) ligar `-XX:NativeMemoryTracking=summary` e rodar a carga real, incluindo os picos (batch, relatórios); (ii) coletar `jcmd <pid> VM.native_memory summary` no pico e anotar *committed*, não *reserved*; (iii) comparar com `memory.current` do cgroup no mesmo instante, que é o número que o kernel usa para decidir matar; (iv) definir `memory.max` com 20–30% de folga sobre o pico observado; (v) derivar `MaxRAMPercentage` desse limite. A folga cobre variação de carga e crescimento de metaspace por deploy — não é margem arbitrária, é a variância medida.

**I1:** A investigação é uma sequência de descartes, e cada passo deve **eliminar** uma camada. (1) **Swap:** `grep VmSwap /proc/<pid>/status` e delta de `majflt` (`awk '{print $12}' /proc/<pid>/stat`) ao redor dos picos. Zero nos dois descarta swap definitivamente — e é o descarte mais barato. (2) **Throttling:** `nr_throttled/nr_periods` em `cpu.stat`. Zero descarta throttling; valor alto explica a diferença e a correção está na Seção 6. (3) **Pressão sistêmica:** `/proc/pressure/{cpu,memory,io}` — o campo `full` diferente de zero indica que *todas* as tasks ficaram paradas, o que aponta para o host e não para a aplicação. (4) **THP:** verificar `enabled` e `defrag`; se `always`/`always`, a periodicidade dos picos é a evidência a procurar (Caso 1). (5) **Time to safepoint:** `-Xlog:safepoint` — a pausa pode estar no *tempo até parar*, não na coleta, e nesse caso o GC log realmente não a mostra. (6) **Vizinhança:** `mpstat -P ALL` e `%steal` diferente de zero indicam contenção no hypervisor — nada que você faça no processo resolve. *O ponto do exercício:* a p99 de 45 ms com pausa máxima de 8 ms significa que ~37 ms estão em algum lugar que o GC log não cobre, e o trabalho é eliminar candidatos até sobrar um. Uma hipótese descartada com evidência vale tanto quanto uma confirmada, porque impede que se volte a ela.

**I2:** *Soma dos picos medidos:* 2,8 (heap) + 0,28 (metaspace) + 0,2 (code cache ocupado) + 0,256 (direct) ≈ 3,54 GB, mais stacks e estruturas internas do GC. As 180 threads reservam 180 MB mas residem bem menos — conte com algo entre 40 e 80 MB de RSS. Estruturas internas do G1 ficam em torno de alguns por cento do heap. *Total realista:* ~3,8–4,0 GB. **`limits.memory: 5Gi`** (folga de ~25% sobre o pico) e **`requests.memory: 4Gi`** — requests próximo do consumo real para não desperdiçar binpacking, limits com a folga. *Flags:* `-XX:MaxRAMPercentage=60` (3 GB de heap em 5 GiB, com margem sobre os 2,8 GB observados), `-XX:MaxMetaspaceSize=384m` (teto explícito impede que um vazamento de classloader consuma tudo em silêncio), `-XX:MaxDirectMemorySize=384m`, `-XX:+AlwaysPreTouch`, `-XX:+ExitOnOutOfMemoryError`, `-XX:+HeapDumpOnOutOfMemoryError` com path em volume persistente, `-XX:NativeMemoryTracking=summary`. *Alertas:* `memory.current/memory.max > 0,85`; qualquer `OOMKilled`; `VmSwap > 0`; `nr_throttled/nr_periods > 0,05`; metaspace acima de 80% do teto; e `/proc/pressure/memory` com `full` diferente de zero. *A justificativa da folga:* 25% cobre a variância medida em 30 dias mais o crescimento de metaspace entre deploys — se você tem os dados de 30 dias, use o p99 do consumo e não o máximo, e declare isso.

**I3:** *Mecanismo:* com quota de 2 vCPUs, o cgroup recebe 200 ms de crédito por período de 100 ms. Uma pausa STW com várias threads de GC consome esse crédito em tempo de parede muito menor — com 8 threads de GC, os 200 ms se esgotam em 25 ms. As threads são então **suspensas até o próximo período**, e a pausa que teria 30 ms passa a durar mais de 100 ms. O GC log registra o tempo total e não tem como atribuí-lo à suspensão; do ponto de vista do coletor, o trabalho simplesmente demorou. Um `nr_throttled/nr_periods` de 0,25 significa que um em cada quatro períodos termina com o cgroup suspenso. *Ordenação das remediações:* **(1) Dimensionar `ParallelGCThreads` para a quota** — custo zero, efeito grande e imediato neste caso: menos threads de GC consumindo crédito em paralelo reduzem a chance de esgotá-lo dentro de um período, e a coleta com 2 threads em 2 vCPUs termina mais cedo em tempo de parede do que com 8 threads throttled. Confira antes o que `ActiveProcessorCount` reportou. **(2) Aumentar o período mantendo a proporção** (`400000 200000`) — custo zero de infraestrutura, tolera o dobro de rajada com a mesma média; a objeção é que a suspensão, quando ocorrer, será mais longa. **(3) Aumentar a quota** — funciona, custa dinheiro, e se a causa era a ergonomia do item 1 você paga por um problema que não existia. **(4) Remover o CPU limit** — o efeito mais completo, mas é decisão de plataforma e exige cluster com folga. *A lição:* a resposta reflexa (aumentar a quota) é a terceira da lista.

**A1:** *Estimativa:* dos 30 GB percorridos, 40% estão no nó remoto = 12 GB. Em linhas de cache de 64 bytes, são 12 GB / 64 B ≈ 2 × 10⁸ acessos remotos. A diferença por acesso é 220 − 90 = 130 ns, o que dá ≈ 26 s. *Por que isso é um limite superior — e a parte mais importante da resposta:* a conta pressupõe que **todo** acesso vai à DRAM e que **nenhum** deles se sobrepõe. Nenhuma das duas premissas vale. (i) Boa parte dos acessos é servida por L1/L2/L3, sem chegar à memória. (ii) CPUs modernas têm *memory-level parallelism*: dezenas de faltas de cache ficam pendentes simultaneamente, de modo que as latências se sobrepõem em vez de somar. (iii) O prefetcher acerta bem em percursos com alguma regularidade. (iv) As threads de GC rodam em paralelo, e os 26 s se dividiriam entre elas. O número real costuma ficar uma ordem de grandeza abaixo — o valor da conta é estabelecer que o efeito é **significativo**, não prever a duração. *Correção, com a verificação primeiro:* antes de qualquer flag, confira o **coletor**. `-XX:+UseNUMA` é implementado por Parallel GC e por G1 (JEP 345, JDK 14, só Linux); com ZGC ou Shenandoah a flag é aceita e não faz o que se espera. Se for G1 ou Parallel, `-XX:+UseNUMA` melhora a localidade de alocação; valide com `numastat` antes e depois e com `-Xlog:gc+heap+numa`. Se o processo couber em um nó — o que 100 GB de heap em um servidor de 2 nós pode permitir — confinar com `numactl --cpunodebind --membind` dá latência mais determinística do que distribuir. E registre o limite: nem `UseNUMA` nem `numactl` impedem que a promoção para a old gen afaste um objeto da thread que o consome.

**A2:** O playbook deve ter, para cada item, três colunas: decisão, verificação e condição de reversão. Um esqueleto do que se espera. **THP:** `madvise`/`madvise` + `-XX:+UseTransparentHugePages`; verificar com `grep AnonHugePages /proc/<pid>/status` diferente de zero; reverteria para `never` se o histograma de latência mostrasse stalls correlacionados com atividade de compactação. **Huge pages explícitas:** reservar cedo no boot, `LimitMEMLOCK` adequado; verificar com `-Xlog:pagesize` e queda em `HugePages_Free`; **não** usar se o host tem outros processos com necessidade variável de memória, porque a reserva é inflexível. **Swappiness:** 1; verificar `VmSwap` permanentemente zero e `/proc/pressure/memory` com `full` zerado; se o `full` subir, o problema é dimensionamento e nenhum ajuste de swappiness resolve. **Limites:** `LimitNOFILE=65536`, `LimitNPROC=65536`; verificar em `/proc/<pid>/limits` — não em `ulimit -a` do seu shell, que é outro processo. **NUMA:** medir com `numactl --hardware` e `numastat`; se o processo couber em um nó, confinar; senão, `UseNUMA` **se** o coletor o suportar. **Isolamento de CPU:** `isolcpus`/`nohz_full` para as threads críticas apenas se o SLO justificar; verificar com `mpstat -P ALL`; reverteria se o isolamento reduzisse a CPU disponível para GC e JIT a ponto de aumentar as pausas — trade-off real e frequentemente subestimado. **JVM:** `AlwaysPreTouch` (reverteria se o tempo de startup entrasse no SLO), `ExitOnOutOfMemoryError`, `HeapDumpOnOutOfMemoryError`, NMT, `-Xlog:gc*` com rotação. *O critério de avaliação do exercício é a terceira coluna:* um playbook sem condição de reversão é uma lista de crenças.

**A3:** Estrutura esperada, e o requisito que diferencia uma resposta boa de uma superficial é o tratamento de leitura vazia. Para cada diagnóstico: **(i) Pressão de memória** — ler `VmSwap` de `status`, `majflt` (campo 12 de `stat`) em duas amostras separadas por alguns segundos, e `full` de `/proc/pressure/memory`; concluir "pressão" se o delta de `majflt` for consistentemente positivo ou `VmSwap` for diferente de zero. **(ii) Throttling** — `nr_throttled` e `nr_periods` de `cpu.stat` em duas amostras; concluir pela razão dos deltas, não pelos acumulados desde o boot, que diluem qualquer episódio recente. **(iii) Descritores** — contagem de `/proc/<pid>/fd` contra `Max open files` de `limits`, tratando `unlimited` explicitamente antes de qualquer aritmética. **(iv) I/O** — `b` do `vmstat` e `some` de `/proc/pressure/io`. *O requisito central:* cada leitura deve ser validada. Um `grep` que não casa retorna vazio, e imprimir vazio produz uma linha que se lê como "zero, tudo bem". O script deve emitir três estados distintos — `OK`, `ALERTA` e `NÃO COLETADO` — e o terceiro precisa ser tão visível quanto o segundo. É exatamente o modo de falha que motivou o item 27 da Lista de Caça ao Folclore: um `grep MajFlt /proc/<pid>/status` não dá erro, não retorna nada, e o diagnóstico conclui que não há major faults. Um script de diagnóstico que não distingue "medi e está bom" de "não consegui medir" é pior que nenhum, porque produz falsa confiança no momento em que ela custa mais caro.

</details>

---

## 13. Resumo Executivo

- **A JVM administra endereços virtuais; o kernel administra RAM física.** O desalinhamento entre as duas administrações produz a maior parte dos incidentes que chegam rotulados como "problema de GC".
- **Contadores de page fault estão em `/proc/<pid>/stat`** (campos 10 e 12), **não** em `status`. E **`VmPeak` é pico de memória virtual** — o pico de RSS é `VmHWM`. Um `grep` pelo campo errado retorna vazio, e vazio se lê como zero.
- **`AlwaysPreTouch` antecipa minor faults, não protege de swap.** O ganho é previsibilidade — custo concentrado no startup em vez de difuso na operação. Contra swap: dimensionamento e `vm.swappiness`.
- **Swap e GC coletor são incompatíveis por construção:** a heurística de página fria do kernel erra sistematicamente contra um coletor que percorre o heap periodicamente.
- **O custo de um major fault é o da mídia:** ~50–200 µs em NVMe, ~5–10 ms em HDD. Usar o número da era do disco rotacional para estimar em NVMe leva a descartar a hipótese certa.
- **Existem dois OOM killers com correções diferentes.** O global responde a `oom_score_adj`; o de cgroup — que é o caso do `OOMKilled` em Kubernetes — não. E em Kubernetes o kubelet já define `oom_score_adj` pela classe de QoS.
- **`-Xmx` é uma parcela do consumo.** Metaspace, code cache, stacks, buffers diretos e estruturas do GC ficam fora dele, e o único número confiável é o medido com NMT sob a sua carga.
- **Throttling de cgroup infla pausas de GC sem deixar rastro no GC log.** A métrica é `nr_throttled / nr_periods`, e aumentar a quota é a terceira melhor resposta — antes dela vêm dimensionar `ParallelGCThreads` e ampliar o período.
- **"Desabilite THP" é conselho datado.** O problema é `defrag=always` com compactação síncrona; a combinação recomendada para heaps grandes é `madvise` + `-XX:+UseTransparentHugePages`, e `never` precisa ser uma decisão medida.
- **`-XX:+UseNUMA` só é implementado por Parallel GC e G1** (JEP 345, JDK 14, Linux). Com ZGC ou Shenandoah, a flag é aceita e não faz o que se espera.
- **DRAM local custa ~80–100 ns e remota ~150–300 ns** — fator de 2 a 3×. Os ~10 ns que às vezes se citam são latência de cache, não de memória.
- **O CFS foi substituído pelo EEVDF no kernel 6.6.** O modelo de `vruntime` continua útil; os sysctls de latência, não.
- **PSI (`/proc/pressure/*`) é o sinal mais antecipado disponível** e o menos usado: mede diretamente o tempo parado por falta de memória, CPU ou I/O.
- **Em incidente de "morreu sem log", a primeira pergunta é o exit code.** 137 significa `SIGKILL`, e nenhum log de aplicação vai existir — por definição.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.7.2

Este módulo tratou da camada do kernel: memória virtual, escalonamento, cgroups, OOM killer, páginas. O **Módulo 1.7.2 — Hardware Awareness: CPU Caches, NUMA e False Sharing** desce mais um degrau, para onde não há mais software entre você e o silício.

A conexão é direta: aqui você viu que uma página de 2 MB reduz a pressão sobre a TLB; lá você verá o que é a TLB, o que é uma linha de cache de 64 bytes, e por que dois campos vizinhos em um objeto Java podem custar cem vezes mais caro do que campos distantes — sem que haja bug, lock ou contenção lógica.

### O que você aprenderá

- A hierarquia de memória com números: L1, L2, L3, DRAM local e remota — e por que a coluna de ciclos precisa ser calculada, não copiada.
- Linha de cache, protocolo MESI e false sharing: o custo de compartilhar 64 bytes involuntariamente.
- Layout de objeto no HotSpot de verdade — inclusive o header compacto de 8 bytes do JEP 519, product no JDK 25.
- `@Contended`, `LongAdder` e padding manual: quando cada um se aplica e o que custam.
- Por que raciocinar sobre endereços absolutos em Java é uma armadilha — o GC move os objetos.

### Evolução de conhecimento

**Tabela 1.7.1-8 — Do kernel ao silício**

| Conceito em 1.7.1 | Como evolui em 1.7.2 |
|---|---|
| Huge pages reduzem pressão de TLB | O que é a TLB, quantas entradas tem, e como medir os misses |
| Latência NUMA local × remota | A hierarquia completa, do registrador à memória remota |
| Página de 4 KB como unidade do kernel | Linha de cache de 64 bytes como unidade do hardware |
| Threads competindo por CPU | Núcleos competindo pela mesma linha de cache |
| `perf stat` para page faults | `perf stat` para cache misses e branch misses |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Brendan Gregg — *Systems Performance* (2ª ed., 2020) | Livro | A referência da área. O método USE, a análise de memória virtual e o capítulo de containers cobrem quase tudo deste módulo com mais profundidade. |
| [Brendan Gregg — Linux Performance (perf, eBPF, ferramentas)](https://www.brendangregg.com/linuxperf.html) | Site | Receitas práticas e o mapa de qual ferramenta observa qual subsistema. |
| [`man 5 proc`](https://www.man7.org/linux/man-pages/man5/proc.5.html) — e as páginas `proc_pid_status(5)` e `proc_pid_stat(5)` | Manual | A fonte normativa de cada campo. É o que impede o erro de procurar `majflt` no arquivo errado. |
| [Kernel docs — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) | Documentação | Semântica exata de `cpu.max`, `memory.max`, `memory.events` e das chaves de `cpu.stat`. |
| [Kernel docs — PSI (Pressure Stall Information)](https://docs.kernel.org/accounting/psi.html) | Documentação | O sinal mais antecipado de saturação, e como interpretar `some` versus `full`. |
| [Aleksey Shipilëv — *JVM Anatomy Quark #2: Transparent Huge Pages*](https://shipilev.net/jvm/anatomy-quarks/2-transparent-huge-pages/) | Blog | A análise que sustenta a Tabela 1.7.1-7, com medições e a distinção entre os modos. |
| [Stefan Johansson — "Large pages and Java"](https://kstefanj.github.io/2021/05/19/large-pages-and-java.html) | Blog | THP e hugetlb do ponto de vista de quem trabalha no GC do HotSpot, com as flags e como confirmar que surtiram efeito. |
| [JEP 345 — NUMA-Aware Memory Allocation for G1](https://openjdk.org/jeps/345) | JEP | O escopo real do `-XX:+UseNUMA`: quais coletores, qual plataforma, e o que ele de fato faz. |
| [Kernel docs — EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html) | Documentação | O escalonador que substituiu o CFS no 6.6, e o que aconteceu com os tunables clássicos. |
