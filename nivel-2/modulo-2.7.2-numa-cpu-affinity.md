# Módulo 2.7.2 — NUMA e CPU Affinity: Tooling, Tuning e Diagnóstico em Produção

> **Pré-requisitos:** Módulo 1.7.2 (Hardware Awareness: CPU Caches, NUMA e False Sharing — fundamentos de NUMA, `-XX:+UseNUMA`, JEP 345), Módulo 1.7.1 (Linux/OS para JVM — cgroups, CFS, scheduler), Módulo 2.7.1 (Container Awareness — cgroups v2, `ActiveProcessorCount`)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 7 — Plataforma, OS & Hardware
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot), Linux x86-64. Diferenças aarch64 (Graviton/Ampere/Apple Silicon) tratadas na Seção 4.5. Diferenças contra JDK 21 e 17 sinalizadas onde relevante.

### Objetivos de Aprendizagem

Ao final deste módulo você será capaz de:

- Diagnosticar corretamente se um servidor é NUMA e quantificar o custo real de acesso remoto **no seu próprio hardware**, sem depender de números de terceiros.
- Operar `numactl` com as flags corretas — `--cpunodebind` (execução) e `--membind`/`--interleave` (alocação) — sem confundir os dois eixos, que são independentes.
- Ler `numastat` nos seus dois modos (sistêmico e por processo) sem trocar os usos.
- Coletar contadores NUMA válidos via `perf stat` e saber por que alguns nomes de evento "óbvios" não existem.
- Configurar `-XX:+UseNUMA` sabendo exatamente em quais coletores ele faz alguma coisa — e em quais é aceito e ignorado.
- Rodar um laboratório reprodutível que isola o custo de acesso local vs. remoto fixando a CPU de execução.
- Reconhecer que "socket" e "node" NUMA não são sinônimos (AMD EPYC) e que a maior parte dos servidores aarch64 de nuvem não é NUMA.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo não vêm de um incidente específico; são consistentes com o modelo de latência local/remota já estabelecido no Módulo 1.7.2 (fator 2–3×) e servem para você refazer a conta com os números do seu ambiente. Casos com citação real aparecem na Seção 14.

Um serviço de matching de pedidos rodava havia dois anos em servidores de 1 socket (32 núcleos, 128 GB). Numa renovação de frota, a infraestrutura migrou para servidores de 2 sockets (2× 32 núcleos, 2× 128 GB) — mais núcleos por máquina, custo por núcleo menor, decisão correta do ponto de vista de capacidade agregada. Nenhuma flag de JVM mudou no deploy.

O heap era de 96 GB (`-Xmx96g`), G1GC, sem `-XX:+UseNUMA`. No servidor de 1 socket, o heap inteiro vivia na única RAM local possível — não havia "remoto" para onde ir. No servidor de 2 sockets, o alocador do kernel (política padrão, sem binding) distribuiu as páginas do heap conforme a thread que primeiro tocou cada página (**first-touch**, Seção 11) — e threads migram entre núcleos ao longo da vida do processo. O resultado: parte do heap ficou fisicamente no node 0, parte no node 1, sem relação com qual node processava qual requisição depois.

GC pauses de G1 (que precisa varrer o heap inteiro em cada ciclo de marking/evacuation) subiram de p99 ≈ 45 ms para p99 ≈ 95 ms — a mesma ordem de grandeza do fator 2× já visto no Módulo 1.7.2 para acesso remoto. Ninguém tinha mudado uma linha de configuração; a topologia física por baixo é que mudou.

**Tabela 2.7.2-1 — Impacto de NUMA não tratado em produção**

| Sintoma | Causa raiz típica | Camada afetada |
|---|---|---|
| GC pauses dobram após migração para hardware multi-socket, sem mudança de código | Heap alocado sem afinidade; GC threads varrem memória remota | GC (JIT/heap não têm culpa) |
| p99 de latência bimodal (dois "clusters" de valores) sem padrão aparente | Metade das requisições cai em thread/heap local, metade em remoto | Alocação + scheduler |
| Throughput não escala linearmente ao dobrar núcleos num upgrade de socket único → duplo | Banda de memória agregada não escala como núcleos; contenção de interconnect | Hardware (barramento QPI/UPI/Infinity Fabric) |
| `-XX:+UseNUMA` configurado, "não fez diferença" | Coletor em uso (ZGC/Shenandoah/Serial) não implementa a flag — ver Seção 4 | Configuração vs. mecânica real |

### Sintomas comuns de ausência de tratamento NUMA

- Regressão de latência **exclusivamente correlacionada com o hardware do host**, não com deploy de código.
- Escalabilidade sub-linear ao aumentar núcleos em servidor multi-socket (o Módulo 1.7.2 já tratou o "joelho" da curva coincidindo com o limite físico de um node).
- `numastat -p <pid>` mostrando memória do processo distribuída de forma desproporcional entre nodes, sem relação com o padrão de acesso da aplicação.
- Latência de p99 melhorando após um simples restart do processo — sintoma de first-touch aleatório se resolvendo por acaso a cada novo boot, não por correção real.

---

## 2. Fundamentos Conceituais

**NUMA (Non-Uniform Memory Access)**: arquitetura em que cada CPU (ou grupo de CPUs) tem um banco de memória "local" com latência menor, e acesso a memória de outro grupo — "remota" — passa por um interconnect com latência adicional. Introduzida para escalar banda de memória além do que um único controlador consegue sustentar; o preço é que "toda a RAM do servidor" deixa de ter latência uniforme.

**UMA (Uniform Memory Access)**: o caso oposto — qualquer CPU acessa qualquer endereço de memória com a mesma latência. A maioria dos laptops, workstations de núcleo único de socket, e boa parte dos servidores aarch64 de nuvem (Seção 4.5) são UMA.

**Node NUMA**: unidade de agrupamento CPU+memória com latência interna uniforme. **Armadilha central deste módulo:** node **não é sinônimo de socket**. Em servidores Intel Xeon tradicionais, 1 socket físico = 1 node. Em AMD EPYC, um único socket pode ser particionado pelo BIOS em 1, 2 ou 4 nodes lógicos (configuração "NPS" — Nodes Per Socket, Seção 11); um servidor "de 1 socket" pode ser NUMA.

**CPU affinity vs. memory affinity — dois eixos independentes**. Este é o erro conceitual mais comum do tópico:

- **CPU affinity** (`--cpunodebind`, `taskset`): em quais núcleos as threads do processo têm permissão de **executar**.
- **Memory affinity** (`--membind`, `--interleave`, `-XX:+UseNUMA`): de qual node a memória do processo é **alocada**.

Configurar apenas um dos dois não isola nada: um processo com `--membind=0` mas sem restrição de CPU pode ter threads executando no node 1, fazendo **todo** acesso à sua própria memória remoto — o pior cenário possível, pior que não configurar nada.

**Distância NUMA**: número relativo (não uma latência em nanossegundos) que o firmware declara via a tabela ACPI SLIT, reportado por `numactl --hardware`. Por convenção, a distância de um node a ele mesmo é `10`; distâncias maiores indicam custo relativo maior. **O Módulo 1.7.2 já registrou isso**: o valor típico de `21` para acesso remoto em servidores Xeon de 2 sockets é uma razão declarada pelo firmware, não uma medida em ns — útil para mapear topologia, inútil como número absoluto de latência.

**First-touch**: política padrão do kernel Linux para alocação de memória virtual — a página física só é alocada (e vinculada a um node) na primeira escrita, no node onde a thread que fez essa escrita está executando naquele instante. É a razão pela qual "onde a memória mora" depende de **quem a tocou primeiro**, não de quem a aloca com `new` ou `mmap`.

> **Checkpoint:** antes de prosseguir, responda sem olhar a resposta: se uma thread no node 0 faz `mmap()` de um buffer de 1 GB mas nunca escreve nele, e uma thread no node 1 é a primeira a escrever a primeira página desse buffer, em qual node essa página física fica? *(Resposta: node 1 — first-touch, não o node de quem chamou `mmap`.)*

---

## 3. Base Teórica

### Modelo físico

```
Servidor NUMA de 2 sockets (Intel Xeon, UPI) ou 2 nodes (AMD EPYC, Infinity Fabric):

  Node 0                              Node 1
  ┌───────────────────────┐          ┌───────────────────────┐
  │ CPUs 0-15              │          │ CPUs 16-31             │
  │ Controlador de memória │◄── UPI/──►│ Controlador de memória │
  │ RAM local: ~80-100 ns  │ Infinity  │ RAM local: ~80-100 ns  │
  │                        │  Fabric   │                        │
  └───────────────────────┘          └───────────────────────┘
        │                                    ▲
        │  acesso remoto: ~150-300 ns        │
        │  (fator 2-3×, consistente com      │
        │   o Módulo 1.7.2)                  │
        └────────────────────────────────────┘
```

**Tabela 2.7.2-2 — Matriz de distância NUMA típica (2 nodes, Xeon 2 sockets)**

| De \ Para | Node 0 | Node 1 |
|---|---|---|
| **Node 0** | 10 | 21 |
| **Node 1** | 21 | 10 |

Valores obtidos com `numactl --hardware` no **seu** hardware — a tabela acima é um exemplo típico de servidores Xeon 2-socket, não um valor universal. Em servidores AMD EPYC com NPS4, ou em topologias de 4 sockets, distâncias de segundo salto (ex.: `32`) aparecem entre nodes não adjacentes.

### Por que a diferença não é "pequena"

A relação já estabelecida no Módulo 1.7.2 — DRAM local ≈ 80–100 ns, DRAM remota ≈ 150–300 ns (fator 2–3×) — parece modesta isoladamente. Ela deixa de ser modesta em dois cenários que este módulo aprofunda:

1. **Acesso aleatório dominado por latência** (ponteiros, grafos, hash maps grandes): cada acesso paga o custo total, sem amortização por prefetch. Um heap com metade em memória remota tem, na pior hipótese, metade dos acessos a 2–3× o custo.
2. **GC de heap grande**: marking e evacuation em G1/Parallel varrem o heap inteiro por ciclo. Se o heap está espalhado sem afinidade, o GC — que já é CPU-bound — passa a ser também memória-bound com latência inflada, e essa é a causa mais comum de pauses que dobram sem mudança de carga (Seção 1).

**Banda agregada** é o segundo efeito, distinto de latência: cada node tem seu próprio controlador de memória. Duplicar sockets duplica núcleos **e** duplica a banda de memória teórica — mas só se cada core majoritariamente acessa sua própria RAM. Tráfego cruzado satura o interconnect (UPI/Infinity Fabric), que tem banda bem menor que os controladores locais, criando um teto de escalabilidade que não aparece em nenhum profiler de CPU — só em `perf stat` com contadores de node (Seção 5) ou em benchmarks de banda dedicados.

---

## 4. Funcionamento na JVM

### 4.1 O que `-XX:+UseNUMA` faz de verdade, por coletor

Esta é a informação mais mal compreendida do tópico, e o Módulo 1.7.2 já estabeleceu o fato central: **`-XX:+UseNUMA` só é implementado por Parallel GC e por G1** (desde o **JDK 14, JEP 345 — NUMA-Aware Memory Allocation for G1**, exclusivo de Linux). Este módulo mantém essa base e aprofunda a mecânica de cada um.

**Tabela 2.7.2-3 — `UseNUMA` por coletor (JDK 25)**

| Coletor | `UseNUMA` tem efeito? | Mecanismo |
|---|---|---|
| **Parallel GC** | Sim (implementação original, mais madura) | TLABs alocados no node local da thread que os solicita; young gen dividida por node |
| **G1** | Sim, desde JDK 14 (JEP 345, Linux) | Regiões (1–32 MB) recebem um node "preferencial" no momento da alocação; qualquer thread ainda pode alocar de qualquer região — NUMA-awareness parcial, não particionamento físico como no Parallel |
| **Serial** | Flag aceita, sem efeito (coletor single-thread, sem paralelismo a distribuir) | — |
| **ZGC** | Flag aceita, **não é o mecanismo que rege comportamento NUMA do coletor** — ZGC tem tratamento interno próprio, não exposto por essa flag | [verificar: mecanismo exato e se mudou entre a versão generacional (default desde JDK 23, JEP 474) e o baseline JDK 25] |
| **Shenandoah** | Flag aceita | [verificar: comportamento exato no JDK 25 — não confirmado nesta revisão; não presuma paridade com G1 sem checar `-XX:+PrintFlagsFinal` e as release notes] |

> **Armadilha:** configurar `-XX:+UseNUMA -XX:+UseZGC` na mesma linha de comando não gera erro nem aviso — a JVM aceita a combinação silenciosamente e a flag simplesmente não governa a política de NUMA do ZGC. É a mesma categoria de armadilha do item 25 da Lista de Caça ao Folclore do curso (flag aceita em silêncio ≠ flag fazendo o que você espera). Antes de tunar NUMA em ZGC/Shenandoah, confirme o mecanismo real na documentação do coletor específico, não assuma paridade com G1.

### 4.2 Por que `-XX:+UseNUMA` sozinho não resolve tudo

`UseNUMA` melhora a localidade de **alocação nova**. Ele não resolve:

- **Objetos promovidos** que migram de young para old gen — a região de destino na old gen pode estar em outro node do que a thread que originalmente alocou o objeto.
- **Threads que migram entre núcleos** ao longo da execução (o scheduler do Linux não sabe nada sobre localidade de heap Java) — sem CPU affinity, uma thread "local" no momento da alocação pode estar "remota" minutos depois.
- **GC threads**: mesmo com `UseNUMA`, os GC workers do G1/Parallel são agendados pelo kernel como qualquer outra thread. Sem fixação de CPU, nada garante que a GC thread responsável por varrer uma região fique no mesmo node dessa região.

Por isso a combinação real de produção é **`-XX:+UseNUMA` (para o alocador) + `numactl --cpunodebind`/`taskset` (para impedir que o scheduler espalhe as threads)** — os dois eixos da Seção 2, aplicados juntos.

### 4.3 Alocação sem `UseNUMA`: o caminho padrão

Sem a flag, a JVM faz `mmap()` do heap normalmente, e o kernel aplica first-touch: cada página física do heap é vinculada ao node onde a thread que primeiro a escreveu está executando. Como threads da aplicação migram livremente entre núcleos de ambos os nodes (sem `numactl`/`taskset`), o resultado é heap distribuído de forma **não relacionada ao padrão de acesso posterior** — nem localizado, nem uniformemente intercalado. É o pior dos dois mundos: sem a previsibilidade do interleave e sem a localidade do binding.

### 4.4 GC threads e NUMA: o que o log realmente mostra

O dimensionamento de GC workers acontece na inicialização da JVM — antes de qualquer coleta rodar — e por isso aparece mesmo com `-version` (a JVM inicializa heap e GC workers antes de imprimir a versão e sair):

```bash
java -XX:+UseG1GC -Xlog:gc+init=debug -version 2>&1 | grep -iE "worker|numa"
```

Saída esperada (rótulos e contagem variam por build e hardware — confirme no seu JDK 25 antes de usar em automação, conforme o Protocolo de Veracidade deste curso):

```
[0.003s][debug][gc,init] NUMA Support: Disabled
[0.003s][debug][gc,init] Parallel Workers: 16
[0.003s][debug][gc,init] Concurrent Workers: 4
```

Isso informa **quantas** GC threads existem e se `UseNUMA` está ativo — não **em qual node** cada uma está executando agora. Não existe uma tag de unified logging dedicada a isso; a forma correta de verificar é correlacionar o PID/TID de cada GC thread com a CPU onde está rodando, e essa CPU com o node:

```bash
PID=<pid>
for task in /proc/$PID/task/*; do
    tid=$(basename "$task")
    name=$(cut -d' ' -f2 "$task/stat" | tr -d '()')
    # Campo 39 de /proc/<pid>/task/<tid>/stat = CPU onde a thread rodou por último
    # (man 5 proc; mesmo arquivo, mesma numeração de campos usada para minflt/majflt)
    cpu=$(awk '{print $39}' "$task/stat")
    case "$name" in
        GC\ Thread*|G1\ *) echo "$name (tid=$tid) -> cpu $cpu" ;;
    esac
done
```

Cruze o número da CPU com `numactl --hardware` (que lista quais CPUs pertencem a cada node) para confirmar se as GC threads estão de fato distribuídas conforme esperado, ou concentradas/espalhadas de forma indesejada.

> **Insight:** este é o mesmo princípio do item 27 da Lista de Caça ao Folclore do curso — um comando de diagnóstico plausível (`grep "GC Thread"` num log que nunca imprime essa string) retorna vazio silenciosamente, e o silêncio é lido como "está tudo distribuído corretamente". A correção não é um grep mais esperto; é entender que a informação simplesmente não existe nesse arquivo, e buscar a fonte certa (`/proc/<pid>/task/*/stat`).

### 4.5 x86-64 vs aarch64

Esta seção existe porque a topologia NUMA **não é a mesma pergunta** nas duas arquiteturas dominantes de deploy hoje.

**x86-64 multi-socket (Intel Xeon, AMD EPYC)**: é o caso clássico e o foco deste módulo. Duas notas importantes:

- **Intel Xeon**: interconnect QPI (gerações mais antigas) ou UPI (Xeon Scalable, Skylake-SP em diante). Tipicamente 1 socket físico = 1 node NUMA.
- **AMD EPYC**: interconnect Infinity Fabric, tanto entre sockets quanto **entre chiplets (CCDs) dentro do mesmo socket**. O BIOS expõe uma configuração chamada **NPS (Nodes Per Socket)** — NPS1 apresenta o socket inteiro como 1 node; NPS2 e NPS4 particionam o mesmo socket físico em 2 ou 4 nodes lógicos. **Um servidor "de 1 socket" pode, portanto, ser NUMA** se o BIOS estiver configurado com NPS2/NPS4. Sempre rode `numactl --hardware` — nunca infira o número de nodes a partir do número de sockets físicos.

**aarch64 em nuvem (AWS Graviton, Ampere Altra/AmpereOne)**: a esmagadora maioria das instâncias de nuvem baseadas nesses processadores é **single-socket, single-node** — `numactl --hardware` reporta `available: 1 nodes (0)`. Para essas instâncias, **NUMA não é o problema**: qualquer flag ou binding deste módulo é, na melhor das hipóteses, inócuo. Topologias multi-socket aarch64 existem (ex.: certas configurações de servidor Ampere ou clusters HPC baseados em Neoverse), mas são exceção fora do universo de nuvem pública — confirme sempre antes de investir esforço em tuning NUMA num host aarch64.

**Apple Silicon (M-series)**: arquitetura de memória unificada em um único pacote — não há múltiplos nodes NUMA no sentido deste módulo, mesmo em configurações "Ultra" com dois dies interligados (UltraFusion). Relevante apenas para desenvolvimento local; não é um alvo de deploy de servidor.

**Tabela 2.7.2-4 — NUMA por arquitetura de deploy**

| Plataforma | Tipicamente NUMA? | Ferramenta de confirmação |
|---|---|---|
| Xeon 2+ sockets (on-prem, bare metal cloud) | Sim | `numactl --hardware` |
| AMD EPYC (mesmo 1 socket, se NPS2/NPS4) | Depende do BIOS | `numactl --hardware` — não infira pelo nº de sockets |
| AWS Graviton, Ampere Altra (instâncias cloud padrão) | Não, tipicamente | `numactl --hardware` → `available: 1 nodes` |
| Apple Silicon | Não (memória unificada) | N/A — não é alvo de deploy de servidor |

> **Armadilha:** `perf stat -e node-loads,node-load-misses` depende do suporte do PMU (performance monitoring unit) do chip e do driver do kernel para esses contadores genéricos de cache. A disponibilidade varia por SoC em aarch64 — confirme com `perf list | grep node` antes de assumir que o evento existe no seu hardware; a ausência silenciosa (evento não listado ou `<not supported>` no `perf stat`) é diferente de "zero NUMA misses".

---

## 5. Ferramentas e Instrumentação

### 5.1 `numactl` — referência corrigida de flags

**Tabela 2.7.2-5 — `numactl`: forma longa, forma curta, eixo**

| Flag | Forma curta | Eixo | O que faz |
|---|---|---|---|
| `--cpunodebind=<nodes>` | `-N` | **CPU** | Restringe execução às CPUs do(s) node(s) indicado(s) |
| `--physcpubind=<cpus>` | `-C` | **CPU** | Restringe execução a CPUs específicas (não a nodes inteiros) |
| `--membind=<nodes>` | `-m` | **Memória** | Aloca **apenas** do(s) node(s) indicado(s); falha se esgotar |
| `--interleave=<nodes>` | `-i` | **Memória** | Distribui alocação em round-robin entre os nodes indicados |
| `--preferred=<node>` | `-p` | **Memória** | Prefere um node, mas cai para outro se esgotar (aceita só 1 node) |
| `--localalloc` | `-l` | **Memória** | Aloca sempre do node onde a thread aloca (é o comportamento padrão do kernel) |
| `--hardware` | `-H` | Consulta | Mostra nodes, CPUs por node, memória por node, matriz de distâncias |
| `--show` | `-s` | Consulta | Mostra a política NUMA vigente do processo/shell atual |

> **Armadilha corrigida:** **`--cpubind` não existe** em `numactl` — não é uma variante abreviada de nada, é um nome plausível que não está no man page. A flag correta para restringir **execução** por node é `--cpunodebind` (ou `-N`). Confundir os dois é fácil porque `--membind` segue o padrão "verbo+bind" e `--cpunodebind` quebra esse padrão com um substantivo no meio (`cpu`-`node`-`bind`). Se você usar `--cpubind`, `numactl` recusa a linha de comando com erro — falha ruidosa, ao menos, mas já custou tempo de investigação em versões anteriores deste próprio módulo.

```bash
# Confinar processo inteiro a um node — os dois eixos juntos:
numactl --cpunodebind=0 --membind=0 java -jar app.jar
# Threads só executam em CPUs do node 0; memória só vem do node 0.

# Interleave de memória (independente do binding de CPU):
numactl --interleave=all java -jar app.jar
# Memória distribuída round-robin entre todos os nodes; elimina hot node,
# mas cada acesso tem chance de ser remoto proporcional ao nº de nodes.
```

### 5.2 `numastat` — os dois modos, sem confundir

```bash
# MODO 1 — sistêmico, sem -p: contadores de hit/miss do kernel, por node
numastat
#                    node0        node1
# numa_hit         842391       798102     ← alocações servidas do node local
# numa_miss           1204        18932    ← alocações que precisaram vir de outro node
# numa_foreign       18932         1204    ← alocações que "deveriam" ter sido locais mas foram desviadas
# interleave_hit      2048         2048
# local_node        840343       780ão   ← memória alocada por processos rodando naquele node
# other_node          2048        16000

# Ratio por node: numa_miss / (numa_hit + numa_miss) — menor é melhor.
# > 20-30% de miss sustentado é sinal forte de heap sem afinidade.

# MODO 2 — por processo, com -p: distribuição de memória do PROCESSO entre nodes
# (NÃO produz numa_hit/numa_miss — produz um mapa de onde a memória do PID está)
numastat -p <pid>
# Per-node process memory:
#          Node 0      Node 1       Total
#          -------     -------      -----
# Heap      34.20       61.80       96.00  (GB)
# Stack      0.01        0.02        0.03
# Private    0.40        0.35        0.75
```

> **Correção estrutural:** o módulo original desta lição afirmava que `numastat -p <pid>` era a fonte de `numa_hit`/`numa_miss`. É o inverso: `numa_hit`/`numa_miss` vêm do modo **sistêmico** (sem `-p`), agregados por node, refletindo o comportamento do alocador do kernel para **todos** os processos daquele node. O modo `-p` responde uma pergunta diferente e complementar: "para **este** processo especificamente, quanta memória está em cada node **agora**" — é o que expõe o heap desbalanceado do caso da Seção 1.

### 5.3 `perf stat` — eventos NUMA válidos

```bash
# CORRETO — eventos genéricos de cache da família "node", expostos pelo PMU:
perf list | grep node
# node-loads
# node-load-misses
# node-stores
# node-store-misses

perf stat -e node-loads,node-load-misses,node-stores,node-store-misses -p <pid> -- sleep 30
```

> **Correção estrutural:** `numa_miss` **não é um evento de `perf`** — é uma métrica de `numastat`, que lê contadores de gerenciamento de memória do kernel (`/sys/devices/system/node/nodeN/numastat`), uma fonte de dados completamente diferente do PMU de hardware que o `perf` usa. Passar `-e numa_miss` para `perf stat` falha com "event not found" — falha ruidosa, mas o nome é plausível o suficiente para persistir em anotações copiadas de módulo em módulo. Os nomes corretos e reais para o `perf` são os que aparecem em `perf list`: `node-loads`, `node-load-misses`, `node-stores`, `node-store-misses`.

### 5.4 async-profiler e NUMA: o que existe e o que não existe

```bash
# NÃO EXISTE: "-e mem:numa_miss" — mem: é reservado para hardware watchpoints
# de ENDEREÇO específico (ex.: monitorar leituras/escritas num campo exato de
# um objeto, usado em investigação de false sharing), não para eventos NUMA.
# ./profiler.sh -e mem:numa_miss ...   ← inválido, "numa_miss" não é um endereço

# Alternativa real para atribuir NUMA misses a métodos Java: combine
# `perf record` (que sabe fazer sampling de node-load-misses com call stack)
# com o binário async-profiler apenas para o profiling de CPU/alocação
# correlacionado no tempo:
perf record -e node-load-misses -p <pid> -g -- sleep 30
perf report --stdio --sort=overhead,symbol | head -40

# Em paralelo, profile de alocação com async-profiler para saber
# QUAIS métodos alocam mais durante a mesma janela:
./asprof -e alloc -d 30 -f alloc.html <pid>

# Correlação: os métodos no topo do `perf report` (NUMA misses) que também
# aparecem no topo do alloc.html são os candidatos mais fortes a heap
# mal distribuído para aquele padrão de acesso.
```

`mem:<endereço>[:rwx][:tamanho]` no async-profiler configura um **watchpoint de hardware** — a CPU dispara uma interrupção quando aquele endereço específico é lido/escrito, usado para provar false sharing linha-a-linha (tema do Módulo 2.5.4). Não existe, em nenhuma versão do async-profiler, um evento nomeado ou relacionado a "NUMA miss": o profiler não tem acesso aos contadores de NUMA do kernel — só a contadores de PMU de CPU e a hooks da JVM (alocação, locks).

### 5.5 Verificar topologia e binding atual

```bash
# Topologia completa, incluindo a matriz de distâncias:
numactl --hardware | grep -A3 "node distances"
# node distances:
# node   0   1
#   0:  10  21
#   1:  21  10

# CORREÇÃO: sem "-A3", o grep captura só a linha "node distances:" —
# a matriz em si está nas linhas SEGUINTES, e "-A3" (2 nodes: cabeçalho +
# 2 linhas de dados) é o mínimo para capturá-la. Para N nodes, use -A(N+1).

# Ver a policy NUMA vigente do processo:
cat /proc/<pid>/status | grep -i cpus_allowed
numastat -s <pid>            # -s: resumo por processo, formato mais compacto
taskset -p <pid>              # máscara de CPU affinity atual
```

### 5.6 Confirmar `UseNUMA` na JVM em execução

```bash
java -XX:+PrintFlagsFinal -version 2>&1 | grep UseNUMA
# bool UseNUMA = false   {product} {default}     ← default é DESLIGADO

jcmd <pid> VM.flags | grep -i numa
```

> **Específico de versão (JDK 25):** `UseNUMA` continua com default `false` — a JVM não ativa NUMA-awareness automaticamente mesmo em hardware NUMA detectado. Isto é uma escolha deliberada: habilitar por padrão mudaria comportamento de alocação silenciosamente para qualquer usuário rodando em hardware multi-socket, incluindo casos onde `--membind`/`--interleave` explícitos já resolvem o problema de forma mais previsível. Verifique sempre com `PrintFlagsFinal` — não assuma pelo hardware.

---

## 6. Metodologia Prática

### Decisão: uma JVM grande vs. várias JVMs menores vs. interleave

```mermaid
flowchart TD
    A["numactl --hardware:<br/>quantos nodes?"] -->|"1 node"| B["NUMA não é o problema.<br/>Encerre esta investigação."]
    A -->|"2+ nodes"| C["O heap necessário cabe<br/>em 1 node?"]
    C -->|"Sim"| D["numactl --cpunodebind=N --membind=N<br/>+ -XX:+UseNUMA se coletor suportar<br/>(Parallel/G1)<br/>Localidade total"]
    C -->|"Não"| E["Coletor suporta UseNUMA?<br/>(Parallel ou G1)"]
    E -->|"Sim"| F["-XX:+UseNUMA sozinho<br/>(localidade parcial, sem numactl)<br/>OU várias JVMs, uma por node"]
    E -->|"Não (ZGC/Shenandoah/Serial)"| G["numactl --interleave=all<br/>(previsível, sem localidade)<br/>OU várias JVMs, uma por node"]
    F --> H["Várias JVMs por node domina<br/>quando a app tolera múltiplas<br/>instâncias (load balancer na frente)"]
    G --> H
```

**Tabela 2.7.2-6 — Matriz de decisão**

| Cenário | Estratégia | Trade-off |
|---|---|---|
| Heap cabe em 1 node | `--cpunodebind=N --membind=N` | Localidade máxima; desperdiça núcleos/memória dos outros nodes se só 1 JVM rodar |
| Heap > 1 node, coletor suporta `UseNUMA` | `-XX:+UseNUMA`, sem `numactl` restritivo | Localidade parcial; ainda sujeito a threads migrando entre nodes sem CPU affinity |
| Heap > 1 node, coletor **não** suporta `UseNUMA` (ZGC/Shenandoah/Serial) | `--interleave=all` | Sem hot node, sem localidade — todo acesso tem chance de ser remoto proporcional ao nº de nodes |
| App tolera múltiplas instâncias | 1 JVM por node, cada uma com `--cpunodebind=N --membind=N`, load balancer na frente | Máxima localidade possível; custo operacional de gerenciar N processos em vez de 1 |

### Validando que o ajuste funcionou

1. **Antes**: capture `numastat` (sistêmico) e `numastat -p <pid>` como baseline, junto com p50/p99/p99.9 de latência e GC pause times.
2. **Aplique uma mudança por vez** (princípio já estabelecido no Módulo 1.1.1): não combine `UseNUMA` + `interleave` + mudança de heap size no mesmo deploy.
3. **Depois**: repita a coleta sob a mesma carga. O sinal de sucesso é `numa_miss`/`(numa_hit+numa_miss)` caindo e — mais importante — GC pause p99 e latência de aplicação caindo junto. Uma queda no ratio de miss sem queda de latência sugere que NUMA não era o gargalo dominante (Lei de Amdahl, Módulo 1.1.1: NUMA pode ser 15% do problema, não 100%).
4. **Confirme que não criou regressão em outro lugar**: `--membind` restritivo pode causar `OutOfMemoryError` se o heap não couber no node único — monitore alocação falha, não apenas latência.

---

## 7. Hands-on / Laboratório

### Objetivo

Medir, no seu próprio hardware, a razão de custo entre acesso local e acesso remoto, isolando corretamente os dois eixos (CPU e memória) — e evitar o bug de particionamento desigual que invalidaria a comparação paralela.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
SO:       Linux x86-64 com 2+ nodes NUMA (numactl --hardware confirma).
          Em hardware single-node (a maioria dos laptops e instâncias
          cloud aarch64 — Seção 4.5), a razão medida será ~1,0×: isso
          NÃO é uma falha do lab, é o resultado correto para hardware UMA.
          Para números reais de contraste, use um servidor bare-metal
          2-socket ou instância cloud multi-socket (ex.: EC2 metal com
          2+ sockets, ou servidor on-prem Xeon/EPYC de 2 sockets).
CPU:      mínimo 4 núcleos por node
RAM:      mínimo 2 GB disponíveis por node
Tempo:    ~5 min de execução por configuração testada
```

### Previsão analítica antes de rodar

Antes de executar, registre a previsão: com o fator local/remoto de 2–3× estabelecido na Seção 3, o acesso **aleatório** (dominado por latência, sem amortização por prefetch) deveria mostrar tempo total ~2–3× maior no cenário `--membind` remoto vs. local. O acesso **sequencial** (beneficiado por prefetch de hardware e banda agregada) deve mostrar diferença **menor** — se o seu resultado mostrar sequencial pior que aleatório, ou remoto mais rápido que local, há um erro de setup (CPU não fixada, ou outro processo competindo pelo mesmo node) antes de qualquer conclusão sobre o hardware.

### Código do laboratório

**Listing 2.7.2-1 — `NUMALab.java`** (bug de chunking do módulo original corrigido — ver comentário)

```java
import java.util.*;
import java.util.concurrent.*;

/**
 * Lab: custo de acesso local vs. remoto em NUMA.
 *
 * Execução (a comparação exige numactl controlando OS DOIS eixos —
 * CPU e memória — para isolar de fato local de remoto):
 *
 *   1) Baseline local:
 *      numactl --cpunodebind=0 --membind=0 java NUMALab
 *
 *   2) Memória forçada remota, CPU mantida no mesmo node:
 *      numactl --cpunodebind=0 --membind=1 java NUMALab
 *
 * Sem fixar --cpunodebind nos dois casos, o scheduler pode mover as
 * threads entre nodes durante a medição, e você deixa de medir "local
 * vs. remoto" para medir "onde o scheduler decidiu colocar a thread
 * hoje" — não reproduzível.
 */
public class NUMALab {

    static final int N_THREADS = Runtime.getRuntime().availableProcessors();
    static final int ARRAY_SIZE = 64 * 1024 * 1024;  // 64M longs = 512 MB
    static final long[] DATA = new long[ARRAY_SIZE];

    static {
        Arrays.fill(DATA, 42L); // força o first-touch de todas as páginas AQUI,
                                 // na thread main, sob a política numactl vigente
    }

    static long sequentialAccess() {
        long sum = 0;
        for (long v : DATA) sum += v;
        return sum;
    }

    static long randomAccess(Random rng) {
        long sum = 0;
        int reads = 10_000_000;
        for (int i = 0; i < reads; i++) {
            sum += DATA[rng.nextInt(ARRAY_SIZE)];
        }
        return sum;
    }

    static long parallelAccess() throws Exception {
        var futures = new ArrayList<Future<Long>>();
        var pool = ForkJoinPool.commonPool();
        int chunkSize = ARRAY_SIZE / N_THREADS;

        for (int t = 0; t < N_THREADS; t++) {
            final int start = t * chunkSize;
            // CORREÇÃO DO BUG DE CHUNKING: divisão inteira descarta o resto
            // quando N_THREADS não divide ARRAY_SIZE exatamente. A última
            // thread precisa ir até ARRAY_SIZE, não até start+chunkSize —
            // caso contrário, até (N_THREADS - 1) elementos finais nunca
            // são somados, e o benchmark relata throughput inflado porque
            // fez MENOS trabalho do que anuncia.
            final int end = (t == N_THREADS - 1) ? ARRAY_SIZE : start + chunkSize;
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
        for (int i = 0; i < 3; i++) task.call(); // warmup

        long best = Long.MAX_VALUE;
        for (int i = 0; i < iterations; i++) {
            long t0 = System.nanoTime();
            task.call();
            long elapsed = System.nanoTime() - t0;
            best = Math.min(best, elapsed);
        }

        System.out.printf("%-25s: %8.1f ms%n", name, best / 1e6);
        return best;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("=== NUMA Lab ===");
        System.out.println("CPUs visíveis: " + N_THREADS);
        System.out.println("Array: " + (ARRAY_SIZE * 8L / (1024 * 1024)) + " MB");

        try {
            Process p = Runtime.getRuntime().exec(new String[]{"numactl", "--show"});
            System.out.println("\nPolicy NUMA vigente:\n" +
                new String(p.getInputStream().readAllBytes()));
        } catch (Exception e) {
            System.out.println("\n(numactl indisponível neste ambiente — hardware " +
                "provavelmente UMA/single-node; ratio esperado ~1,0x)");
        }

        Random rng = new Random(42);
        System.out.println();
        benchmark("Sequential read", NUMALab::sequentialAccess, 5);
        benchmark("Random read (10M)", () -> randomAccess(rng), 5);
        benchmark("Parallel read (" + N_THREADS + "t)", NUMALab::parallelAccess, 5);
    }
}
```

### Execução e critério de sucesso

```bash
javac NUMALab.java

echo "=== Local (CPU e memória no node 0) ==="
numactl --cpunodebind=0 --membind=0 java NUMALab

echo "=== Remoto forçado (CPU no node 0, memória no node 1) ==="
numactl --cpunodebind=0 --membind=1 java NUMALab
```

**Tabela 2.7.2-7 — Rubrica do laboratório**

| Critério | Condição |
|---|---|
| Razão remoto/local em `Random read` | Ordem de grandeza 2–3× (consistente com o Módulo 1.7.2) em hardware NUMA real |
| Razão remoto/local em `Sequential read` | Menor que a de `Random read` — prefetch amortiza parte do custo |
| `Parallel read` soma total | Idêntica (dentro de arredondamento) à soma de `Sequential read` — confirma que o bug de chunking foi corrigido; se divergir, N_THREADS não divide ARRAY_SIZE e o bug voltou |
| Hardware single-node | Todas as razões ≈ 1,0× — resultado correto, não falha do lab |

> **Medido:** os números acima são o resultado que **você** obterá ao rodar este lab no seu hardware — não uma medição pré-colhida. Registre-os como o primeiro baseline NUMA do seu ambiente.

---

## 8. Casos Reais

### "Upgrade de hardware que piorou o p99" (caso da Seção 1, pelo processo investigativo)

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

*Sistema: serviço de matching, G1GC, heap 96 GB, migração de host 1-socket para host 2-socket sem mudança de deploy de aplicação.*

**Sintomas**: p99 de GC pause dobrou (≈45 ms → ≈95 ms) na semana da migração de hardware. Nenhum deploy de código na janela.

**Investigação**: `numactl --hardware` no novo host confirmou 2 nodes (o host antigo tinha 1 — não havia o que investigar ali). `numastat` sistêmico mostrou `numa_miss` representando ~35% de `numa_hit + numa_miss` nos primeiros minutos após cada restart, caindo lentamente ao longo de horas (o heap "se acomodando" por first-touch aleatório conforme threads migravam). `numastat -p <pid>` confirmou heap fisicamente próximo de 50/50 entre os dois nodes, sem relação com o padrão de tráfego.

**Causa raiz**: `-Xmx96g` sem `-XX:+UseNUMA` e sem `numactl`. O heap inteiro cabia em um único node (128 GB por node), mas nada impedia o first-touch de espalhá-lo pelos dois.

**Fix**: como o heap cabia em 1 node, a estratégia de maior localidade da Tabela 2.7.2-6 se aplicava diretamente: `numactl --cpunodebind=0 --membind=0 java -Xmx96g -XX:+UseG1GC -XX:+UseNUMA -jar app.jar`. GC pause p99 voltou à faixa de 45–50 ms.

**Lição metodológica**: uma regressão correlacionada 100% com uma mudança de **hardware**, sem mudança de código, deve disparar `numactl --hardware` como primeiro passo — antes de qualquer investigação de GC tuning ou de código de aplicação.

### "Banda de memória não escalou com o dobro de núcleos"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

*Sistema: pipeline de processamento em lote, CPU-bound, paralelizado com `ForkJoinPool` dimensionado para `availableProcessors()`.*

**Sintomas**: ao migrar de um host de 16 núcleos (1 socket) para um host de 32 núcleos (2 sockets), o throughput do pipeline cresceu ~1,4× — não os ~2× esperados de dobrar núcleos.

**Investigação**: CPU em ambos os hosts próxima de 100% durante o processamento — não era contenção de lock nem I/O. `perf stat -e node-loads,node-load-misses,node-stores,node-store-misses -p <pid> -- sleep 30` no host de 32 núcleos mostrou `node-load-misses` correspondendo a uma fração alta dos `node-loads` totais — indício de tráfego cruzado saturando o interconnect, consistente com o padrão de acesso do pipeline (threads em ambos os nodes lendo de uma estrutura compartilhada alocada sem afinidade).

**Causa raiz**: a estrutura de entrada era um único array grande, alocado (first-touch) inteiramente pela thread principal antes de o `ForkJoinPool` distribuir o trabalho — metade das worker threads, rodando no node "errado", lia esse array inteiramente de forma remota, e o volume de tráfego cruzado se aproximava do limite de banda do interconnect antes de o limite de CPU ser atingido.

**Fix**: reestruturação para que cada worker aloque (e, portanto, faça first-touch) sua própria partição de dados, seguida de `numactl --interleave=all` como rede de segurança para o que não pôde ser particionado por design. Throughput passou a escalar próximo de 1,8× com o dobro de núcleos — não os 2× teóricos (overhead de coordenação e o próprio custo residual de interleave respondem pela diferença), mas uma correção substancial.

**Lição metodológica**: throughput sub-linear com CPU saturada, sem contenção de lock visível, é o sintoma que aponta para banda de interconnect — um teto que só aparece em contadores de node do `perf`, nunca em um flame graph de CPU.

---

## 9. Anti-Patterns

### Anti-pattern 1 — Confundir `--cpubind` com `--cpunodebind`

```bash
# ERRADO — flag inexistente, numactl recusa a linha de comando
numactl --cpubind=0 --membind=0 java -jar app.jar

# CORRETO
numactl --cpunodebind=0 --membind=0 java -jar app.jar
```

Ao menos essa falha é ruidosa (o comando não executa). O risco maior é copiar o padrão errado para um script que trata a falha de forma frouxa (`|| true`, por exemplo) — nesse caso, a JVM sobe **sem** nenhum binding, e a ausência de isolamento passa despercebida.

### Anti-pattern 2 — Assumir que `-XX:+UseNUMA` funciona com qualquer coletor

```bash
# Ilusão de correção: flag aceita, coletor não implementa a política
java -XX:+UseZGC -XX:+UseNUMA -Xmx64g -jar app.jar
```

Sem erro, sem aviso — e sem o comportamento esperado. Confirme sempre a Tabela 2.7.2-3 antes de atribuir (ou descartar) uma melhora a essa flag.

### Anti-pattern 3 — Heap grande em NUMA sem nenhum tratamento

```bash
# Heap de 128 GB em servidor de 2 nodes, sem UseNUMA nem numactl
java -Xmx128g -jar app.jar
# First-touch distribui páginas sem relação com o padrão de acesso —
# nem localizado, nem uniformemente intercalado.
```

### Anti-pattern 4 — CPU affinity restritiva demais

```bash
# Fixar em 2 CPUs com GC, JIT e aplicação disputando as mesmas 2
taskset -c 0-1 java -Xmx16g -jar app.jar
# GC threads competem com threads de aplicação pelas mesmas 2 CPUs
# → pauses de GC mais longas, não mais curtas
```

Regra prática: `nCPU disponíveis >= threads de GC + threads de JIT + threads de aplicação ativas simultaneamente`. `--cpunodebind` restringe a um **node inteiro** (várias dezenas de CPUs, tipicamente); `taskset -c`/`--physcpubind` para um punhado de CPUs específicas é apropriado só para cenários de isolamento fino (ex.: `isolcpus` dedicado a uma thread crítica), não para a JVM inteira.

### Anti-pattern 5 — Inferir número de nodes pelo número de sockets

```bash
# ERRADO em AMD EPYC com NPS2/NPS4: "é 1 socket, não precisa de numactl"
# CORRETO: sempre confirme
numactl --hardware | head -1
# available: 4 nodes (0-3)   ← 1 socket físico, 4 nodes lógicos (NPS4)
```

### Anti-pattern 6 — `numastat` não monitorado continuamente

Um heap pode começar bem distribuído (por sorte de first-touch, ou por binding correto) e se degradar ao longo de dias, conforme GC promove objetos e threads migram. Sem `numastat` (sistêmico, para o ratio hit/miss) exportado para a telemetria, um `numa_miss` crescente fica invisível até virar regressão de latência visível.

---

## 10. Checklist Operacional

### Antes de iniciar qualquer investigação com suspeita de NUMA

- [ ] `numactl --hardware` executado — confirma número de nodes, **não** de sockets
- [ ] Matriz de distâncias capturada (`numactl --hardware | grep -A(N+1) "node distances"`)
- [ ] Coletor de GC em uso identificado, e sua compatibilidade com `UseNUMA` confirmada na Tabela 2.7.2-3
- [ ] `java -XX:+PrintFlagsFinal -version | grep UseNUMA` rodado no ambiente-alvo — não assumido

### Durante a observação

- [ ] `numastat` (sistêmico, sem `-p`) coletado — ratio `numa_miss/(numa_hit+numa_miss)` calculado
- [ ] `numastat -p <pid>` coletado — distribuição de heap do processo entre nodes
- [ ] `perf stat -e node-loads,node-load-misses,node-stores,node-store-misses -p <pid>` rodado, não `-e numa_miss` (evento inexistente)
- [ ] Regressão correlacionada com mudança de **hardware**, não só de código ou carga

### Ao medir

- [ ] CPU affinity fixada (`--cpunodebind` ou `taskset`) **antes** de medir qualquer coisa relacionada a memory affinity — os dois eixos juntos, nunca um sozinho
- [ ] Comparação local vs. remoto isola apenas a variável de memória, com CPU mantida constante
- [ ] Previsão analítica (ordem de grandeza esperada) registrada antes de rodar o lab comparativo
- [ ] Resultado da soma/checksum entre execuções paralelas e sequenciais conferido (detecta bug de chunking)

### Ao validar

- [ ] Ratio de `numa_miss` caiu **e** a métrica de negócio (latência, GC pause) melhorou junto — não apenas uma das duas
- [ ] Nenhuma regressão de `OutOfMemoryError` introduzida por `--membind` restritivo demais para o heap configurado
- [ ] Mudança documentada como variável única, com baseline antes/depois

---

## 11. Deep Dive

### First-touch e NUMA balancing automático do kernel

O kernel Linux tem, desde a série 3.8, um mecanismo chamado **automatic NUMA balancing** (`kernel.numa_balancing`, ligado por padrão na maioria das distribuições) que tenta migrar páginas de memória para o node onde estão sendo mais acessadas, mesmo depois do first-touch inicial. Isso soa como uma correção automática do problema deste módulo — na prática, para heaps Java grandes, o custo de migração de página (que envolve TLB shootdown e cópia física) pode competir com o próprio GC por CPU, e o algoritmo de balanceamento não tem visibilidade sobre o padrão de acesso *lógico* do heap Java (que região é jovem, qual é old gen estável). Em cargas de GC intensivo, é comum **desabilitar** o NUMA balancing automático (`sysctl kernel.numa_balancing=0`) e confiar em binding explícito via `numactl`/`UseNUMA`, que é determinístico. Ambas as abordagens têm defensores; a decisão exige medir as duas no seu workload — não existe default universalmente correto aqui.

### AMD EPYC: NPS e o impacto em `numactl --hardware`

Já mencionado na Seção 4.5, mas vale o detalhe operacional: mudar a configuração de NPS é uma alteração de **BIOS**, não de sistema operacional ou JVM — exige reboot e geralmente acesso ao console de gerenciamento (iDRAC/iLO/BMC) ou, em cloud, a escolha de um tipo de instância específico. NPS1 maximiza o tamanho de cada node (mais memória por node, menos nodes) e é a escolha default mais segura para workloads que não fazem tuning NUMA explícito; NPS4 maximiza banda agregada por node à custa de mais nodes menores, e só compensa quando a aplicação (ou a JVM, via `UseNUMA`) realmente explora a localidade resultante.

### G1 e alocação de região: o que "NUMA-aware" significa na prática

O JEP 345 não faz o G1 particionar fisicamente o heap por node como o Parallel GC faz com a young gen. O que ele faz: ao criar uma nova região (1–32 MB, conforme `-XX:G1HeapRegionSize`), o alocador consulta o node da thread que está pedindo a região e tenta satisfazer a alocação com páginas físicas desse node. Isso é NUMA-awareness **na alocação**, não um particionamento estático do heap — uma região "do node 0" continua acessível (e pode ser escrita) por qualquer thread, incluindo GC workers em outro node durante marking/evacuation. A vantagem sobre não ter NUMA-awareness nenhuma é real, mas parcial: reduz a fração de heap mal colocada na primeira alocação, sem eliminar acessos remotos durante o ciclo de vida do objeto (promoção, GC concorrente).

### THP e NUMA: uma interação, não dois problemas separados

O Módulo 1.7.2 trata Transparent Huge Pages em profundidade; a interação específica com NUMA é que a formação de uma huge page de 2 MB exige 2 MB **contíguos no mesmo node** — em heap distribuído entre nodes, o kernel pode não conseguir formar huge pages com a mesma taxa de sucesso que num heap confinado a um node, reduzindo o benefício de THP justamente onde ele mais ajudaria (heaps grandes). Isso é outro argumento a favor de `--membind`/`UseNUMA` bem configurados: eles não só reduzem latência de acesso, como aumentam a taxa de sucesso de THP.

### cgroups v2 e NUMA: o que o Módulo 2.7.1 não cobre

`cpuset` (via cgroups v2, `cpuset.cpus` e `cpuset.mems`) é o mecanismo que Kubernetes usa, com a política `static` do `CPU Manager` e `Memory Manager`, para dar a um pod acesso exclusivo a um conjunto de CPUs **e** memória de um node específico — o equivalente, em container, do `numactl --cpunodebind --membind` deste módulo. Sem essas políticas explicitamente habilitadas no kubelet, um pod num nó Kubernetes multi-socket está sujeito exatamente ao mesmo first-touch não controlado descrito na Seção 4.3, agora com a complexidade adicional de múltiplos pods competindo pelo mesmo host. Esse tema — `CPU Manager`/`Memory Manager` do kubelet — é aprofundamento do Módulo 2.7.1, citado aqui pela sobreposição direta com NUMA.

---

## 12. Exercícios

### Básico

**B1.** Um colega configura `-XX:+UseNUMA -XX:+UseZGC` e conclui, após não ver melhora, que "NUMA não é o problema neste servidor". Que informação falta antes de aceitar essa conclusão?

**B2.** Explique, em uma frase, por que `numactl --membind=0` sem `--cpunodebind=0` não isola nada.

**B3.** Um servidor reporta `available: 1 nodes (0)` em `numactl --hardware`. Que fração deste módulo se aplica a ele?

### Intermediário

**I1.** Você tem um servidor AMD EPYC configurado com NPS4 e quer confirmar quantos nodes existem e quantas CPUs cada um tem. Escreva o comando exato e explique por que "contar sockets físicos" não seria suficiente.

**I2.** Um `perf stat -e numa_miss -p <pid>` falha com "event not found". Explique o erro conceitual por trás do comando e escreva a versão corrigida.

**I3.** Descreva um cenário em que `numastat` (sistêmico) mostra ratio de `numa_miss` baixo, mas a aplicação ainda sofre de latência NUMA. (Dica: o que o ratio sistêmico agrega, e o que ele pode estar escondendo sobre um processo específico?)

### Avançado

**A1.** Projete um experimento com `perf stat` que distinga "problema de latência NUMA" (acesso remoto individual lento) de "problema de banda de interconnect saturado" (muitos acessos remotos simultâneos competindo pelo mesmo link) — dois problemas com sintoma inicial parecido (throughput sub-linear ao escalar núcleos), mas causas e correções diferentes.

**A2.** O laboratório da Seção 7 mede local vs. remoto fixando `--cpunodebind=0` nos dois casos e variando só `--membind`. Por que essa é a comparação correta, e o que estaria errado numa comparação que usasse `numactl --membind=0` vs. `numactl --membind=1` **sem** fixar `--cpunodebind`?

**A3.** Você herda um serviço com `-XX:+UseNUMA -XX:+UseParallelGC -Xmx200g` num host de 2 nodes de 128 GB cada. Que problema estrutural existe aqui independentemente de qualquer flag de tuning, e qual das estratégias da Tabela 2.7.2-6 se aplica?

---

<details>
<summary>Gabarito</summary>

**B1.** Falta confirmar, na Tabela 2.7.2-3, se ZGC implementa a política de `UseNUMA` da mesma forma que Parallel/G1. Como o texto deste módulo marca esse ponto como não confirmado ([verificar]) e o Módulo 1.7.2 já registra que "o ZGC tem tratamento próprio de NUMA, não controlado por [UseNUMA]", a ausência de melhora pode simplesmente refletir que a flag não governa o comportamento do coletor — não que NUMA seja irrelevante no hardware. A conclusão do colega é prematura.

**B2.** Porque `--membind` controla só o eixo de memória; sem `--cpunodebind`, o scheduler do Linux pode (e frequentemente vai) executar threads da JVM em CPUs de qualquer node, inclusive nodes diferentes do node de memória — nesse caso, **todo** acesso à memória própria do processo se torna remoto, o pior cenário possível.

**B3.** Praticamente nenhuma, no sentido de ação a tomar: com 1 node, não há "remoto" para onde a memória possa ir, e todo o ferramental (`numactl`, `UseNUMA`) fica sem o que fazer. O valor do módulo nesse hardware é diagnóstico — confirmar que NUMA não é a causa de um sintoma de latência antes de investigar outras hipóteses — não de tuning.

**I1.** `numactl --hardware` (ou `-H`), lendo a primeira linha (`available: N nodes (...)`) e as linhas `node X cpus:`. Contar sockets físicos não basta porque o BIOS em NPS2/NPS4 particiona **um único socket físico** em 2 ou 4 nodes lógicos — o número de nodes reportado pelo SO pode ser maior que o número de sockets no rack.

**I2.** O erro conceitual: `numa_miss` é uma métrica de contabilidade do kernel exposta por `numastat` (lida de `/sys/devices/system/node/nodeN/numastat`), não um evento de hardware do PMU que o `perf` sabe programar — são duas fontes de dados diferentes com nomes coincidentemente parecidos. Comando corrigido: `perf stat -e node-loads,node-load-misses,node-stores,node-store-misses -p <pid> -- sleep 30`.

**I3.** O ratio sistêmico de `numastat` agrega **todos os processos** rodando naquele node — um host com múltiplos serviços pode ter ratio agregado baixo enquanto um processo específico (o seu) tem heap fortemente desbalanceado. É exatamente por isso que a Seção 5.2 distingue os dois modos: o diagnóstico por processo precisa de `numastat -p <pid>`, nunca só do sistêmico.

**A1.** Latência individual: medir `perf stat -e node-loads,node-load-misses -p <pid>` sob carga **baixa** (poucas threads, para minimizar contenção de interconnect) e observar se o tempo por acesso remoto já é alto isoladamente — se sim, é latência pura. Banda saturada: repetir a mesma medição sob carga **alta** (todas as threads ativas) e comparar a taxa de crescimento de `node-load-misses` com a taxa de crescimento de throughput — se o throughput para de escalar bem antes da CPU saturar, mas o volume de tráfego cruzado (misses) continua crescendo linearmente com o número de threads, o teto é de banda do interconnect, não de latência por acesso. A distinção prática: latência afeta cada acesso igualmente independentemente da carga; saturação de banda só aparece quando há tráfego suficiente competindo pelo mesmo link.

**A2.** É a comparação correta porque mantém a CPU de execução constante (node 0 nos dois casos) e varia **apenas** a localização física da memória — isolando exatamente a variável que o lab quer medir (Seção 6, princípio de uma variável por vez). Numa comparação `--membind=0` vs. `--membind=1` sem `--cpunodebind` fixo, o scheduler pode colocar as threads em qualquer CPU em cada execução — o resultado passaria a misturar "efeito de onde a memória está" com "efeito de onde o scheduler decidiu rodar a thread hoje", tornando a diferença observada não atribuível a uma única causa. É o mesmo bug de rigor experimental que o item 26 da Lista de Caça ao Folclore do curso descreve para outro domínio: um lab que roda e produz números, mas não os números que a pergunta original exigia.

**A3.** Problema estrutural: `-Xmx200g` excede a capacidade de um único node (128 GB) — o heap **não pode** caber inteiramente em node algum, independentemente de qualquer flag. `-XX:+UseNUMA` com Parallel GC ajuda a localidade de alocação nova, mas não elimina o fato de que o heap está estruturalmente espalhado entre os dois nodes. Da Tabela 2.7.2-6, o cenário correto é "heap > 1 node, coletor suporta UseNUMA": manter `-XX:+UseNUMA` sem `numactl --membind` restritivo (que causaria falha de alocação, já que nenhum node sozinho comporta 200 GB), ou — se a aplicação tolerar — dividir em duas instâncias de ~100 GB, uma por node, com `--cpunodebind=N --membind=N` em cada, atingindo localidade total em vez de parcial.

</details>

---

## 13. Resumo Executivo

- **CPU affinity e memory affinity são eixos independentes.** `--membind` sem `--cpunodebind` (ou vice-versa) não isola nada — configure sempre os dois juntos quando o objetivo é localidade real.
- **A flag correta é `--cpunodebind` (ou `-N`), nunca `--cpubind`** — esse nome não existe em `numactl`.
- **`numastat` tem dois modos que respondem perguntas diferentes**: sem `-p`, contadores sistêmicos de hit/miss por node; com `-p <pid>`, distribuição de memória de um processo específico entre nodes. Não são intercambiáveis.
- **`numa_miss` não é um evento de `perf`.** Os eventos válidos são `node-loads`, `node-load-misses`, `node-stores`, `node-store-misses`.
- **`-XX:+UseNUMA` só é implementado por Parallel GC e G1** (este último desde o JDK 14, JEP 345, Linux). Em ZGC, Shenandoah e Serial, a flag é aceita e não governa o comportamento NUMA do coletor — confirme sempre antes de atribuir (ou descartar) efeito a ela.
- **Node não é sinônimo de socket.** AMD EPYC pode particionar um único socket físico em 2 ou 4 nodes lógicos (NPS2/NPS4) — sempre confirme com `numactl --hardware`, nunca infira pelo hardware físico.
- **A maioria dos servidores aarch64 de nuvem (Graviton, Ampere) é single-node.** NUMA tuning é irrelevante nesse hardware; confirme antes de investir esforço.
- **First-touch, não `new`/`mmap`, decide onde a página física mora** — a primeira escrita, e a CPU de quem a fez, determinam o node.
- **Um lab comparativo de NUMA só é válido se isolar uma variável por vez.** Fixar CPU e variar só memória (ou vice-versa) é o desenho correto; variar os dois ao mesmo tempo produz números que não respondem à pergunta original.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.8.1

Este módulo estabeleceu que a topologia física do hardware impõe tetos de latência e de banda que nenhuma otimização de código resolve sozinha — e que esses tetos só se revelam sob carga sustentada e sob medição correta (o "joelho" na curva de escalabilidade que o Módulo 1.7.2 já correlacionou com o limite de um node NUMA). O **Módulo 2.8.1 — Load Testing Avançado** é onde esse teto deixa de ser um número de `perf stat` isolado e passa a aparecer como um fenômeno observável na curva de latência vs. throughput de um sistema completo.

### O que você aprenderá

- Como desenhar um load test que efetivamente empurra o sistema até revelar tetos de hardware, sem os artefatos de coordinated omission já vistos no Módulo 1.1.1.
- Como distinguir, na curva de throughput, um teto de CPU de um teto de banda de memória/interconnect.
- Metodologia de capacity planning que incorpora a topologia física do hardware-alvo, não apenas contagem de núcleos.

### Evolução de conhecimento

Neste módulo você aprendeu a **medir e corrigir** localidade de memória em um processo isolado. No 2.8.1 você aprenderá a **projetar experimentos de carga** que expõem esses mesmos limites em um sistema sob tráfego realista — a ponte entre o microbenchmark de hardware deste módulo e a validação de capacidade em produção.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| `numactl(8)` e `numastat(8)` — man pages | Documentação | Referência definitiva de flags; a fonte que resolve definitivamente a confusão `--cpubind`/`--cpunodebind` |
| [JEP 345 — NUMA-Aware Memory Allocation for G1](https://openjdk.org/jeps/345) | JEP | Escopo exato do que `UseNUMA` faz no G1: coletor, plataforma (Linux) e versão (JDK 14) |
| Linux kernel — `Documentation/admin-guide/mm/numa_memory_policy.rst` | Documentação | First-touch, políticas de alocação (`default`, `bind`, `interleave`, `preferred`) na fonte primária do kernel |
| `perf-stat(1)` e `perf list` | Documentação | Lista autoritativa de eventos disponíveis no seu hardware — a forma correta de nunca mais inventar um nome de evento |
| Brendan Gregg — *Systems Performance* (2ª ed.), Cap. 6 (CPUs), seção NUMA | Livro | Metodologia de diagnóstico de topologia física aplicada a sistemas de produção |
| AMD — "NPS" / EPYC Tuning Guides (documentação do fabricante) | Whitepaper | Detalhe de como NPS particiona um socket físico em múltiplos nodes lógicos |
| Módulo 1.7.2 — Hardware Awareness | Módulo do curso | Fundamentos de NUMA, latência local/remota e a introdução de `UseNUMA`/JEP 345 que este módulo aprofunda |
| Módulo 2.7.1 — Container Awareness | Módulo do curso | `cpuset`/`CPU Manager` do Kubernetes como equivalente, em container, do binding deste módulo |

---

## Changelog da Reescrita

Reescrita completa (`MODO = Reescrever`, Camada 12) a partir do relatório de auditoria em `reviews/2.7.2.md`. Lista do que mudou, por quê, e severidade original:

1. **🔴 `numactl --cpubind` → `--cpunodebind`, corrigido em todas as ocorrências** (Seções 5.1, 6, 7, 9). A flag `--cpubind` não existe em `numactl`; era o erro central do módulo, repetido 3× no original.
2. **🔴 Seção "Observar"/`numastat` reescrita** (5.2): `numa_hit`/`numa_miss` vêm do modo sistêmico (sem `-p`), não de `numastat -p <pid>`, que mostra distribuição de memória por processo. O original se contradizia entre suas próprias seções 4 e 8.
3. **🔴 `perf stat -e numa_miss` → `node-loads`, `node-load-misses`, `node-stores`, `node-store-misses`** (Seção 5.3), os eventos genéricos reais expostos por `perf list`.
4. **🔴 Removido `./profiler.sh -e mem:numa_miss`** (Seção 5.4): evento inexistente no async-profiler; `mem:` é reservado para hardware watchpoints de endereço (false sharing). Substituído por metodologia real combinando `perf record -e node-load-misses` com profiling de alocação do async-profiler para correlação.
5. **🟡 `grep distances` → `grep -A3 "node distances"`** (Seção 5.5): sem `-A`, o comando original capturava só o cabeçalho, não a matriz mostrada no próprio exemplo do módulo.
6. **🔴 Comando de log de GC threads corrigido** (Seção 4.4): o original usava `-Xlog:gc+task=info` com `-version` e buscava uma string ("GC Thread" em contexto de tarefa) que não é produzida dessa forma. Substituído por `-Xlog:gc+init=debug` (que de fato imprime na inicialização, mesmo com `-version`) para contagem de workers, e por leitura de `/proc/<pid>/task/*/stat` (campo 39, documentado em `man 5 proc`) para localização real de cada GC thread por CPU/node — informação que nenhum log de GC expõe diretamente.
7. **🔴 Lab de bandwidth corrigido** (Seção 7): o original comparava `--membind=0` vs. `--membind=1` sem fixar `--cpunodebind`, não isolando de fato acesso local de remoto (o scheduler podia mover threads livremente). Corrigido para `--cpunodebind=0 --membind=0` vs. `--cpunodebind=0 --membind=1`, isolando a variável de memória com CPU constante.
8. **🔴 Datas contraditórias de NUMA em ZGC/Shenandoah resolvidas por consistência com o Módulo 1.7.2** (Seção 4.1): o módulo-irmão já estabelece que `UseNUMA` só é implementado por Parallel e G1, e que ZGC tem tratamento próprio não controlado por essa flag. Mecanismo interno exato marcado `[verificar]` por falta de fonte confirmável nesta revisão (sem acesso a busca).
9. **🟡 JEP 345 confirmado como sendo sobre G1** (não ZGC), mantendo consistência interna do documento — o original já citava isso corretamente na seção de leitura canônica, mas a seção 3.2 induzia à leitura errada ao associar a data (JDK 14) a uma afirmação sobre ZGC.
10. **🟢 Casos reais rotulados** "caso composto para fins didáticos, baseado em padrões recorrentes" (Seções 1 e 8), conforme Protocolo de Veracidade — o original os narrava como incidentes reais com métricas precisas, sem citação nem rótulo.
11. **🔴 Bug de chunking corrigido no lab** (Seção 7, `NUMALab.parallelAccess`): divisão inteira `ARRAY_SIZE / N_THREADS` descartava até `N_THREADS - 1` elementos finais quando a divisão não era exata. Corrigido fazendo a última thread cobrir até `ARRAY_SIZE`.
12. **🟡 Seção x86-64 vs aarch64 adicionada** (4.5), ausente no original: nuance de node ≠ socket em AMD EPYC (NPS), predominância de single-node em Graviton/Ampere, memória unificada em Apple Silicon, e disponibilidade variável de eventos `perf` de node em aarch64.
13. **🟢 Estrutura reorganizada para o template de 14 seções** da Camada 6 (o original tinha 11 seções, sem cabeçalho de metadados), com cabeçalho completo (pré-requisitos, tempo, pilar, nível, baseline), objetivos de aprendizagem, checkpoints inline, Checklist Operacional, Deep Dive, Exercícios em três níveis com gabarito, Resumo Executivo e Próximo Módulo.
14. **🟢 Documento inteiro rebaselinado para OpenJDK 25**, com qualificadores de versão e marcadores `[verificar]` explícitos onde a fonte não pôde ser confirmada nesta sessão (sem acesso a WebSearch/WebFetch, por restrição operacional da tarefa).
