# Módulo 2.7.1 — Container Awareness: JVM em Kubernetes

> **Pré-requisitos:** módulos 1.2.1 (Mapa da JVM), 1.3.1 (GC Foundations), 1.5.2 (Threads & Virtual Threads), 1.7.1 (Linux/OS para JVM), 1.7.2 (Hardware Awareness)
> **Tempo estimado:** 4 horas
> **Pilar:** 7 — Plataforma, OS & Hardware
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 (Temurin). Labs assumem Linux x86-64 e Docker, conforme o Ambiente de Laboratório padrão do curso. Divergências relevantes contra JDK 21/17 (LTS anteriores) são sinalizadas explicitamente onde mudam o comportamento.

## Objetivos de Aprendizagem

Ao final deste módulo, você será capaz de:

- Explicar por que a JVM pré-container-aware lê valores errados de memória/CPU e o que `UseContainerSupport` corrige.
- Prever, para um `limits.memory` e `limits.cpu` dados, qual heap e qual `ActiveProcessorCount` a JVM vai ergonomicamente escolher — e onde essa previsão falha.
- Diagnosticar corretamente um `OOMKilled` (heap cheio vs. footprint nativo) e um pico de latência por CPU throttling, usando as ferramentas certas (não as que "parecem" certas).
- Configurar `-Xmx`/`MaxRAMPercentage` e `limits.cpu`/`limits.memory` para um workload real, validando com Native Memory Tracking (NMT) em vez de aplicar uma regra de bolso.
- Rodar os comandos de instrumentação de container contra um JDK 25 real e obter saída não vazia — não apenas copiar o comando.

---

## 1. Contexto e Motivação

Você configura `-Xmx8g` no Deployment. O nó Kubernetes tem 16 GB de RAM física. O pod declara `resources.limits.memory: 4Gi`. Sob carga real, em poucos minutos, o pod morre: `kubectl describe pod` mostra `Last State: Terminated`, `Reason: OOMKilled`, `Exit Code: 137`. Não há `OutOfMemoryError` no log da aplicação, não há heap dump, não há stack trace — porque quem matou o processo não foi a JVM, foi o kernel.

O motivo estrutural: até o JDK 9, a JVM lia `/proc/meminfo` e `/proc/cpuinfo` para decidir ergonomicamente heap e paralelismo. Dentro de um container, esses arquivos de `/proc` **não são namespace-aware** — eles refletem a máquina host inteira, não o cgroup do container. Uma JVM que "acha" que tem 16 GB e 32 cores, mas está presa a um cgroup de 4 GB e 2 CPUs, vai dimensionar heap, GC threads e thread pools para um mundo que não existe, e o kernel vai aplicar o limite real de qualquer forma — só que via `SIGKILL`, não via uma exceção Java que você possa tratar.

Desde o JDK 10, com `UseContainerSupport` ligado por padrão, a JVM lê os limites de cgroup corretamente. Isso elimina a classe de erro grosseira ("heap do tamanho do nó"), mas não elimina o problema: as ergonomias de container (heap = 25% do limite, por exemplo) continuam sendo *genéricas*, e a JVM não sabe, e não pode saber, quanto de memória nativa (metaspace, code cache, threads, buffers diretos) sua aplicação específica vai consumir. O restante deste módulo trata exatamente dessa lacuna: o que a JVM resolve sozinha, o que ela ergonomicamente **chuta**, e o que só medição resolve.

### Impacto em produção

| Sintoma | Causa raiz típica | Impacto de negócio |
|---|---|---|
| `OOMKilled` (exit 137) sem `OutOfMemoryError` no log | RSS do processo (heap + nativo) excede `limits.memory`; o heap em si pode estar longe de cheio | Reinício abrupto, perda de requisições em voo, possível efeito cascata em outros pods do nó |
| Latência p99 com picos periódicos de 100–500 ms sob carga de CPU | CFS quota throttling: a JVM consome a cota de CPU do período e é congelada até o próximo período | SLO de latência violado sem nenhuma mudança visível em GC logs "normais" |
| Pod saudável em staging, `OOMKilled` só em produção | `limits.memory` dimensionado para o heap, sem headroom para metaspace/threads/buffers sob carga real (mais classes carregadas, mais conexões, mais threads) | Incidente que só aparece em escala, difícil de reproduzir em ambiente de teste subdimensionado |
| GC threads "poucos demais" mesmo em nó grande | `ActiveProcessorCount` calculado a partir de `cpu.max` (o limit), não das CPUs físicas do nó | Paralelismo de GC e de `ForkJoinPool.commonPool` artificialmente baixo, throughput reduzido |

### Sintomas comuns de ausência do conceito

- Deployments sem `resources.limits` ("funciona local, então sobe sem limite").
- `-Xmx` fixo copiado de um ambiente para outro com `limits.memory` diferente.
- Confusão entre `requests.cpu` (soft, agendamento) e `limits.cpu` (hard, throttling) ao explicar por que a JVM "só viu 2 CPUs".
- Diagnóstico de OOM que para no heap (`jvm.memory.used{area="heap"}`) sem olhar RSS total do processo.

---

## 2. Fundamentos Conceituais

**Container não é uma VM.** Não há hipervisor, não há kernel próprio: um container é um processo (ou grupo de processos) do kernel host, isolado por duas mecânicas independentes do Linux que é essencial não confundir:

- **Namespaces** controlam **visibilidade** — PID, mount, network, UTS, IPC, user. Um processo em um PID namespace vê apenas os processos do seu próprio namespace via `/proc/<pid>`, mas arquivos *globais* como `/proc/meminfo` e `/proc/cpuinfo` não são virtualizados por namespace nenhum: eles sempre relatam os totais do host.
- **cgroups (control groups)** controlam **limites de recursos** — CPU, memória, I/O. É aqui que `resources.limits` do Kubernetes é implementado.

A confusão entre os dois é a raiz do bug histórico: um processo dentro de um container tem *visibilidade* de PID isolada (não vê processos de outros containers), mas antes do `UseContainerSupport` não tinha *conhecimento* de que seus recursos estavam limitados por cgroup — porque a JVM consultava `/proc`, que não é cgroup-aware.

**Requests vs. limits não são a mesma dimensão de controle:**

| Kubernetes | cgroups (v2) | Natureza | O que acontece ao violar |
|---|---|---|---|
| `requests.cpu` | `cpu.weight` (proporção de disputa) | *Soft* — usado só para agendamento e para dividir CPU ociosa entre pods | Nada de imediato; é uma garantia mínima sob contenção, não um teto |
| `limits.cpu` | `cpu.max` (quota + period) | *Hard* — teto de CPU-tempo por período | CFS throttling: o cgroup é congelado até o próximo período |
| `requests.memory` | usado para agendamento do pod no nó | *Soft* | Nada de imediato |
| `limits.memory` | `memory.max` | *Hard* — teto de RSS | OOM Killer do cgroup mata um processo do próprio cgroup |

> **Insight:** o `ActiveProcessorCount` que a JVM calcula vem de `limits.cpu` (via `cpu.max`), nunca de `requests.cpu`. Um pod com `requests.cpu: 500m` e `limits.cpu: 4` é dimensionado pela JVM como se tivesse 4 CPUs — mesmo que, sob contenção de nó, ele só tenha garantia real de 0.5.

**cgroups v1 vs. v2 — modelo, não só caminho de arquivo.** Em v1, cada controller (`cpu`, `memory`, `cpuset`...) tem sua própria hierarquia de diretórios independente sob `/sys/fs/cgroup/<controller>/`. Em v2, existe uma **hierarquia unificada única**: todos os controllers relevantes aparecem como arquivos dentro do mesmo caminho de cgroup (ex.: `/sys/fs/cgroup/memory.max`, `/sys/fs/cgroup/cpu.max`, sem subdiretório por controller). Isso não é só cosmético — os nomes dos arquivos e dos campos também mudam (`memory.limit_in_bytes` → `memory.max`; `cpu.cfs_quota_us`/`cpu.cfs_period_us` separados → `cpu.max` como par único `"$QUOTA $PERIOD"`; `throttled_periods` → `nr_throttled`). Comandos escritos para v1 simplesmente não encontram o arquivo em v2, e vice-versa.

> **Checkpoint:** por que `cat /proc/meminfo` dentro de um container Kubernetes mostra a RAM do nó inteiro, e não o `limits.memory` do pod? — Porque `/proc/meminfo` não é um arquivo namespace-aware por cgroup; ele reflete o estado global do kernel host, independentemente de qual namespace de PID o processo que o lê pertence.

---

## 3. Base Teórica

### 3.1 Ergonomia de heap como função do limite detectado

Sem `-Xmx` explícito, o HotSpot calcula o heap máximo como uma fração da memória "vista" (host ou cgroup, dependendo de `UseContainerSupport`):

```
MaxHeapSize ergonômico ≈ MaxRAMPercentage% × memória_detectada     (se memória_detectada for "grande")
MaxHeapSize ergonômico ≈ MinRAMPercentage% × memória_detectada     (se memória_detectada for "pequena")
```

Defaults no baseline (confira no seu build — comando abaixo):

```bash
java -XX:+PrintFlagsFinal -version 2>&1 | grep -E "RAMPercentage"
#   double InitialRAMPercentage   = 1.562500   {product}
#   double MinRAMPercentage       = 50.000000  {product}
#   double MaxRAMPercentage       = 25.000000  {product}
```

`MaxRAMPercentage=25.0` é o caso comum (containers de centenas de MB a dezenas de GB). `MinRAMPercentage=50.0` existe para evitar heaps ridiculamente pequenos quando a memória detectada já é minúscula — o limiar exato de troca entre as duas é uma decisão interna da JVM e não é exposto como flag pública; não assuma um valor de corte específico, meça com `PrintFlagsFinal` no tamanho de container que você realmente usa.

### 3.2 CFS bandwidth: quota, period e throttling

`cpu.max` em cgroups v2 é o par `"$QUOTA $PERIOD"` em microssegundos. `limits.cpu: "2"` no Kubernetes vira `cpu.max = "200000 100000"` — 200 ms de CPU-tempo utilizáveis a cada período de 100 ms, o equivalente a 2 CPUs inteiras em uso contínuo. O mecanismo de enforcement (Completely Fair Scheduler bandwidth control) é *por período*, não é uma taxa suavizada:

```
Período (100 ms, default) ────────────────────────────────────►
│                                                              │
│  0ms          quota (200ms/2CPUs=possível usar 2 threads    │
│  ↓            simultâneas a 100% até esgotar o orçamento)   │
│  ├── thread GC concorrente consumindo CPU ──────┤           │
│  ├── thread compilação JIT consumindo CPU ──────┤           │
│                                          ↑                   │
│                                   quota esgotada aos 60ms    │
│                                   → TODAS as threads do      │
│                                     cgroup congeladas        │
│                                     até o próximo período    │
│                                          │                   │
└──────────────────────────────────────────┴──────► próximo período (throttled_usec += tempo congelado)
```

Se a soma do CPU-tempo consumido por *todas* as threads do cgroup (aplicação + GC + JIT + qualquer coisa no mesmo container) esgota a quota antes do fim do período, o kernel congela o cgroup inteiro até o início do próximo período. Isso não é uma desaceleração proporcional — é uma pausa dura, indistinguível de uma pausa de GC do lado de quem está medindo latência de fora.

### 3.3 Orçamento de memória nativa (RSS) — decomposição, não fórmula fixa

O RSS total do processo Java não é o heap. É a soma de componentes independentes, cada um variável por aplicação:

```
RSS_total  =  Heap (committed, até Xmx)
           +  Metaspace (committed)
           +  Code Cache (committed)
           +  N_threads × ThreadStackSize          (1 MB por thread, default 64-bit)
           +  Direct Memory / buffers NIO (Netty, etc.)
           +  Estruturas auxiliares de GC (card tables, remembered sets: ~1–3% do heap)
           +  Overhead nativo da JVM (~50–100 MB, ordem de grandeza)
```

> **Armadilha:** não existe multiplicador universal do tipo "`limits.memory` deve ser ≥ `Xmx` × 1,5" que funcione para qualquer aplicação. O War Story da Seção 8 mostra um caso real (composto) em que o RSS foi **1,62×** o `Xmx` — acima do que uma regra de 1,5× teria coberto. O número certo de headroom depende de quantas threads, quanto metaspace (classes dinâmicas geradas por proxies/frameworks) e quanto buffer direto (Netty) sua aplicação específica usa. A única forma confiável de descobrir é medir com NMT (Seção 5) sob carga representativa — não aplicar uma constante.

---

## 4. Funcionamento na JVM

### 4.1 `UseContainerSupport` — o que ele muda de verdade

Detecção de container ainda experimental apareceu no JDK 9 (JDK-8146115); a flag `UseContainerSupport` ficou **ligada por padrão desde o JDK 10** e permanece assim em todas as versões subsequentes, incluindo o baseline JDK 25 (também disponível via backport em atualizações do OpenJDK 8, a partir da série 8u191).

```bash
java -XX:+PrintFlagsFinal -version 2>&1 | grep -w "UseContainerSupport"
#   bool UseContainerSupport = true   {product}
```

Com a flag ativa, o runtime:

1. Detecta se está em um cgroup (v1 ou v2) e qual versão.
2. Lê `memory.max` (v2) ou `memory.limit_in_bytes` (v1) em vez de `/proc/meminfo`.
3. Lê `cpu.max` (v2) ou `cpu.cfs_quota_us`/`cpu.cfs_period_us` (v1) em vez de `/proc/cpuinfo`.
4. Usa esses valores para **todas** as ergonomias subsequentes: heap default, `ActiveProcessorCount` interno (não a flag — ver 4.3), número de GC threads, paralelismo do `ForkJoinPool.commonPool`, número de threads de compilação JIT.

Desligar (`-XX:-UseContainerSupport`) faz a JVM voltar a ler `/proc/meminfo`/`/proc/cpuinfo` do host — praticamente nunca é o que você quer em Kubernetes; existe como escape hatch para depuração ou para os raríssimos casos em que o cgroup do container é deliberadamente mais permissivo que o processo deveria assumir.

### 4.2 cgroups v2 completo: desde o JDK 15

Suporte parcial a cgroups v2 existia antes, mas o suporte **completo** foi entregue em JDK-8230305, no JDK 15. Em versões 11–14, um sistema rodando cgroups v2 (padrão em distros e Kubernetes modernos, kernel ≥ 5.8 tipicamente) podia fazer a JVM cair de volta para valores de host em certos cenários. No baseline JDK 25 isso está resolvido; é uma consideração histórica relevante apenas se você ainda opera JDK 11–14 em produção.

### 4.3 `ActiveProcessorCount`: a flag que nunca mostra o que você quer ver

Este é o ponto onde a maioria do material sobre container-awareness erra o comando de diagnóstico. `ActiveProcessorCount` é uma flag `manageable` com default `-1` — o sentinela que significa "detectar automaticamente via a camada de OS". Flags como `MaxHeapSize` e `ParallelGCThreads` são **reescritas** pelas ergonomias durante o boot com o valor já resolvido, e por isso aparecem corretas em `-XX:+PrintFlagsFinal` ou `jcmd <pid> VM.flags -all`. `ActiveProcessorCount` **não é reescrita**: o valor efetivo é calculado internamente por `os::active_processor_count()` a partir do cgroup e usado diretamente pelas ergonomias de GC/thread pool, mas nunca é gravado de volta na flag. Resultado, confirmado empiricamente contra um JDK 25 real:

```bash
java -XX:+PrintFlagsFinal -version 2>&1 | grep -w "ActiveProcessorCount"
#   int ActiveProcessorCount = -1   {product} {manageable}
# ... sempre -1, independentemente de rodar em um container com 1 CPU ou em um host com 64.
```

O valor real só aparece por três caminhos, nenhum deles `PrintFlagsFinal` ou `jcmd VM.flags`:

```bash
# 1. O launcher, direto (Linux, desde o JDK 19):
java -XshowSettings:system -version 2>&1 | grep -i "active processor count"

# 2. De dentro da aplicação:
System.out.println(Runtime.getRuntime().availableProcessors());

# 3. O log de trace de container, que mostra o dado bruto lido do cgroup:
java -Xlog:os+container=trace -version 2>&1 | grep -iE "cpu"
```

> **Armadilha:** `grep "ActiveProcessorCount" <saída de PrintFlagsFinal ou jcmd VM.flags>` é um comando de diagnóstico **estruturalmente incapaz** de responder "quantas CPUs a JVM detectou" — ele sempre vai devolver `-1`. Não é erro de digitação nem de ambiente: é a semântica da flag. Só use essa flag para **forçar** um valor (`-XX:ActiveProcessorCount=N`), nunca para **ler** o que foi detectado.

### 4.4 Diagnóstico de OOM: onde o kernel realmente decide

Quando `memory.current` de um cgroup v2 se aproxima de `memory.max` e não há mais páginas reclamáveis (cache de página) para liberar, o **OOM killer do próprio cgroup** entra em ação — um mecanismo escopado ao cgroup, distinto do OOM killer global do sistema que age sob pressão de memória do nó inteiro. O killer do cgroup seleciona um processo *dentro daquele cgroup* (tipicamente por `oom_score`) e envia `SIGKILL`. O evento fica registrado no próprio cgroup:

```bash
cat /sys/fs/cgroup/memory.events | grep -i oom
# oom 1
# oom_kill 1
```

É esse contador (`oom_kill`), não uma mensagem de aplicação, que confirma que o processo morreu por exceder `memory.max` do próprio pod — distinto de uma eviction por pressão do **nó** (que envolve `oom_score_adj` e a QoS class do pod; ver Seção 11, Deep Dive).

---

## 5. Ferramentas e Instrumentação

Todos os comandos abaixo foram corrigidos para casar com o formato real de saída do JDK 25 (`<tipo> <nome> = <valor> {tags}` para `PrintFlagsFinal`) e com os nomes de arquivo/campo reais de cgroups v2.

**Ver ergonomias de heap resolvidas no boot:**

```bash
java -XX:+PrintFlagsFinal -version 2>&1 | grep -w "MaxHeapSize"
#    size_t MaxHeapSize = 4294967296 {product} {ergonomic}
# $2 = nome da flag, $4 = valor em bytes.
# -w é obrigatório: sem ele, "MaxHeapSize" também casa com "SoftMaxHeapSize"
# (G1) e a extração pega a linha errada.
```

**Flags já em efeito num processo rodando, incluindo as ergonômicas:**

```bash
jcmd <pid> VM.flags -all | grep -iE "maxheapsize|parallelgcthreads|concgcthreads"
# jcmd <pid> VM.flags (SEM -all) só lista o que foi passado explicitamente na
# linha de comando — as flags calculadas por ergonomia ficam de fora.
```

**Trace do que a JVM leu do cgroup:**

```bash
java -Xlog:os+container=trace -version 2>&1 | grep -iE "container|cpu|memory"
# -i é necessário: a saída real usa "Memory Limit is:", "[os,container]" — mistura
# de maiúsculas/minúsculas que um grep case-sensitive não cobre de forma confiável.
```

**Quantas CPUs a JVM realmente está usando (não a flag — ver 4.3):**

```bash
java -XshowSettings:system -version 2>&1 | grep -i "active processor count"
```

**Arquivos de cgroup v2 (hierarquia unificada, sem subdiretório por controller):**

```bash
cat /sys/fs/cgroup/memory.max                 # limite de memória, bytes (ou "max")
cat /sys/fs/cgroup/memory.current             # uso atual, bytes
cat /sys/fs/cgroup/memory.events | grep oom   # oom / oom_kill
cat /sys/fs/cgroup/cpu.max                    # "$QUOTA $PERIOD" em microssegundos
cat /sys/fs/cgroup/cpu.stat | grep -E "nr_periods|nr_throttled|throttled_usec"
# Caminho SEM "/cpu/" — esse subdiretório é de cgroups v1. Em v2, cpu.stat vive
# direto em /sys/fs/cgroup/. Os nomes de campo também mudam: a chave v1 era
# "throttled_periods"; em v2 são "nr_periods", "nr_throttled", "throttled_usec".
```

**Native Memory Tracking — a única forma correta de decompor o RSS:**

```bash
# Startup:
java -XX:NativeMemoryTracking=summary -jar app.jar

# Runtime:
jcmd <pid> VM.native_memory summary
```

**Em Kubernetes:**

```bash
kubectl exec <pod> -- jcmd 1 VM.flags -all
kubectl exec <pod> -- jcmd 1 VM.native_memory summary
kubectl exec <pod> -- cat /sys/fs/cgroup/memory.current
```

> **Específico de versão:** `-XshowSettings:system` (Linux) foi introduzido no JDK 19 especificamente para expor configuração de recursos relevante a containers, incluindo o processador ativo detectado. Em JDK 17 ou anterior, use `Runtime.availableProcessors()` a partir de código Java para obter o mesmo dado.

---

## 6. Metodologia Prática

A pergunta operacional não é "qual flag copiar", é "que decisão essa flag automatiza, e ela está automatizando certo para o meu caso?"

### 6.1 `-Xmx` fixo vs. `MaxRAMPercentage`

| Critério | `-Xmx`/`-Xms` fixos | `MaxRAMPercentage`/`MinRAMPercentage` |
|---|---|---|
| Mesma imagem roda em pods de tamanhos diferentes | Precisa de uma imagem/config por tamanho | Escala automaticamente com `limits.memory` |
| Previsibilidade de headroom nativo | Alta — você sabe exatamente quanto heap sobra fora do heap | Baixa — 25% de 512Mi ≠ 25% de 8Gi em termos absolutos de headroom necessário para metaspace/threads |
| Ambiente com autoscaling vertical (VPA) mudando limits dinamicamente | Quebra silenciosamente (heap não acompanha) | Acompanha automaticamente |
| Aplicação com footprint nativo bem conhecido e estável | Preferível — dimensione a partir do NMT medido | Aceitável, mas valide headroom real |

Regra prática: **use `MaxRAMPercentage` como ponto de partida em ambientes com múltiplos tamanhos de pod ou autoscaling; refine para `-Xmx`/`-Xms` fixos quando o footprint nativo já foi medido via NMT e você quer o máximo de heap previsível.** Nunca `-Xmx` numericamente igual a `limits.memory` — isso zera o headroom para tudo que não é heap.

### 6.2 Dimensionando `limits.cpu` para evitar throttling em GC

1. Meça `nr_periods` e `nr_throttled` (Seção 5) sob a carga de pico esperada, não em idle.
2. Se `nr_throttled / nr_periods` for uma fração não desprezível (ordem de grandeza: dezenos de %, não zero), o cgroup está sendo congelado com frequência relevante.
3. Antes de trocar de coletor, verifique se o problema é simplesmente `limits.cpu` baixo demais para o paralelismo que a própria JVM está tentando usar (GC threads + JIT + aplicação competindo pela mesma cota pequena).
4. Coletores com fases concorrentes mais incrementais (ZGC generacional, Shenandoah generacional — ambos parte do baseline JDK 25, ver Seção 8) distribuem a demanda de CPU de forma mais uniforme ao longo do tempo, reduzindo a chance de um burst esgotar a cota de uma vez — mas isso é mitigação, não substituto de CPU insuficiente. Se a demanda de CPU sustentada da aplicação já é maior que a cota, throttling volta a acontecer independentemente do coletor.
5. Valide a mudança repetindo a medição de `nr_throttled` sob a mesma carga — não assuma que "trocar o coletor resolveu" sem remedir.

### 6.3 Validação de memória: headroom medido, não regra fixa

1. Rode a aplicação sob carga representativa com `-XX:NativeMemoryTracking=summary`.
2. Colete `jcmd <pid> VM.native_memory summary` no pico de uso (não no boot).
3. Some heap committed + metaspace + code cache + thread + outros — esse é o seu RSS esperado.
4. Defina `limits.memory` com margem sobre esse total medido (não sobre o `Xmx` isoladamente), cobrindo variação razoável de carga (mais conexões, mais classes carregadas dinamicamente).
5. Reexecute a medição depois de qualquer mudança de biblioteca, framework ou padrão de carga — o footprint nativo não é estático.

---

## 7. Hands-on / Laboratório

**Ambiente:** Docker 24+, host Linux x86-64 com ao menos 4 CPUs e 8 GB RAM livres, imagem `eclipse-temurin:25-jre` (baseline do curso). Tempo esperado: ~10 minutos.

**Critério de sucesso:** cada teste abaixo deve produzir saída **não vazia** com o valor esperado. Onde um valor numérico é previsto, ele deve estar dentro da faixa indicada — divergências de arredondamento binário são esperadas, divergência de ordem de grandeza não.

```bash
#!/bin/bash
# container_awareness_lab.sh
# Demonstra o que a JVM detecta corretamente e onde os comandos "óbvios" falham.

IMAGE="eclipse-temurin:25-jre"

echo "=== Container Awareness Lab (JDK 25) ==="
echo ""

# ── Teste 1: ergonomias sem limites de container ─────────────────────────
echo "=== 1. JVM sem limites de container ==="
docker run --rm "$IMAGE" java \
    -XX:+PrintFlagsFinal -version 2>&1 | \
    grep -w -E "MaxHeapSize|ActiveProcessorCount" | \
    awk '{printf "  %-25s = %s\n", $2, $4}'
# Critério: duas linhas não vazias. ActiveProcessorCount = -1 é o valor
# ESPERADO aqui (ver Teste 3 sobre por que essa flag nunca resolve).

echo ""

# ── Teste 2: container com 1 GB de memória ───────────────────────────────
echo "=== 2. Container com --memory=1g ==="
docker run --rm --memory=1g "$IMAGE" java \
    -XX:+PrintFlagsFinal -version 2>&1 | \
    grep -w "MaxHeapSize" | \
    awk '{printf "  MaxHeapSize = %d MB\n", $4/1048576}'
# Esperado: ~250 MB (25% de 1 GB), com pequena variação por arredondamento.
# -w é o que evita casar "SoftMaxHeapSize" e imprimir 0.

echo ""

# ── Teste 3: a armadilha do ActiveProcessorCount ─────────────────────────
echo "=== 3. Container com --cpus=2: flag vs. valor real ==="
echo "-- via PrintFlagsFinal (sempre -1, não é o comando certo):"
docker run --rm --cpus=2 "$IMAGE" java \
    -XX:+PrintFlagsFinal -version 2>&1 | \
    grep -w "ActiveProcessorCount" | \
    awk '{printf "  %s = %s (sentinela; NÃO reflete o cgroup)\n", $2, $4}'
echo "-- via -XshowSettings:system (o comando certo):"
docker run --rm --cpus=2 "$IMAGE" java \
    -XshowSettings:system -version 2>&1 | \
    grep -i "active processor count"
# Critério: a primeira linha mostra -1; a segunda mostra 2.

echo ""

# ── Teste 4: MaxRAMPercentage ─────────────────────────────────────────────
echo "=== 4. MaxRAMPercentage=75 com --memory=2g ==="
docker run --rm --memory=2g "$IMAGE" java \
    -XX:MaxRAMPercentage=75.0 -XX:+PrintFlagsFinal -version 2>&1 | \
    grep -w "MaxHeapSize" | \
    awk '{printf "  MaxHeapSize = %d MB (esperado: ~1500 MB, 75%% de 2 GB)\n", $4/1048576}'

echo ""

# ── Teste 5: NMT summary ───────────────────────────────────────────────────
echo "=== 5. NMT summary em container 1g/1CPU ==="
docker run --rm --memory=1g --cpus=1 "$IMAGE" java \
    -XX:MaxRAMPercentage=70.0 \
    -XX:NativeMemoryTracking=summary \
    -XX:+PrintNMTStatistics \
    -version 2>&1 | grep -A 20 -i "Native Memory Tracking"

echo ""
echo "Lab concluído."
echo ""
echo "Próximos passos:"
echo "  - Repetir com JDK 21/17 e comparar o suporte a cgroups v2 (JDK-8230305, JDK 15+)."
echo "  - Monitorar RSS ao vivo: docker stats <container>"
echo "  - Ver CPU throttling (cgroups v2, sem subdiretório /cpu/):"
echo "      cat /sys/fs/cgroup/cpu.stat | grep -iE 'nr_throttled|throttled_usec'"
```

**Se não tiver Docker,** simule limites manuais localmente (não substitui a detecção real de cgroup, mas exercita as mesmas ergonomias de percentual/flags):

```bash
java -XX:MaxRAMPercentage=70.0 \
     -XX:ActiveProcessorCount=2 \
     -XX:+PrintFlagsFinal -version 2>&1 | \
     grep -w -E "MaxHeapSize|ActiveProcessorCount" | \
     awk '{printf "  %-25s = %s\n", $2, $4}'
```

Os valores numéricos acima são **ordem de grandeza esperada** — execute o lab no seu ambiente para obter os seus.

---

## 8. Casos Reais

> Ambos os casos abaixo são **casos compostos para fins didáticos, baseados em padrões recorrentes** observados em relatos públicos de operação de JVM em Kubernetes — não são citações de um incidente específico documentado.

### Caso 1 — "Pod matado com OOM mas o heap nunca ficou cheio"

**Sintoma:** microserviço com `-Xmx2g` e `limits.memory: 2Gi` sofrendo `OOMKilled` recorrente sob carga. Dashboards de `jvm.memory.used{area="heap"}` mostravam o heap estabilizado em ~60% do `Xmx` no momento da morte — nenhum sinal de pressão de heap.

**Hipótese inicial (errada):** heap subdimensionado; aumentar `Xmx`.

**Medição:** ativar `-XX:NativeMemoryTracking=summary` e capturar `jcmd <pid> VM.native_memory summary` minutos antes de um dos eventos (via cron + `docker cp`/`kubectl cp` do output para fora do pod antes do kill):

```
Java Heap:     2048 MB (Xmx)
Metaspace:      280 MB (muitas classes dinâmicas geradas pelo framework de DI)
Code Cache:     245 MB (código JIT-compilado acumulado sob carga sustentada)
Thread:         360 MB (360 threads × 1 MB, stack size default 64-bit)
Direct Memory:  380 MB (buffers diretos do Netty)
──────────────────────
Total RSS:    ~3.3 GB   >  2 GB de limits.memory
```

**Causa raiz:** o heap nunca precisou chegar perto de 2 GB para o processo inteiro estourar o `limits.memory` — a soma de componentes nativos (280 + 245 + 360 + 380 + overhead ≈ 1,3 GB) somada a um heap de apenas 60% (~1,2 GB de uso real) já ultrapassava os 2 GB do cgroup. RSS medido / `Xmx` configurado ≈ 3,3 / 2,0 = **1,62×**.

**Lição metodológica:** uma regra de bolso do tipo "`limits.memory` ≥ `Xmx` × 1,5" **não teria evitado este incidente** — 1,5 × 2 GB = 3 GB, ainda abaixo dos 3,3 GB de RSS real. Não existe multiplicador universal; o headroom correto é o que a decomposição via NMT revela para *aquela* aplicação, sob *aquela* carga.

**Fix aplicado:** `limits.memory: 4Gi`, `-XX:MaxRAMPercentage=60` (heap ergonômico ≈ 2,4 GB, com folga real para os ~1,3 GB nativos medidos), e redução do número de conexões Netty concorrentes para conter o crescimento de Direct Memory.

**Impacto:** eliminação dos `OOMKilled` recorrentes sob a mesma carga de produção; RSS pós-fix estabilizado em torno de 3,7 GB, dentro do novo limite com margem.

### Caso 2 — "CPU throttling causando pausas de GC de 200–500 ms"

**Sintoma:** aplicação com `cpu.requests: 0.25` e `cpu.limits: 1` apresentando picos de latência p99 de 200–500 ms sob carga, sem correlação óbvia com os logs de GC unificados (`-Xlog:gc*`), que mostravam pausas de STW normais, bem abaixo desses valores.

**Hipótese inicial:** GC mal configurado; ajustar heap/coletor.

**Medição:** correlacionar os timestamps dos picos de latência com `nr_throttled`/`throttled_usec` de `/sys/fs/cgroup/cpu.stat`, coletados em intervalo curto durante a janela de incidente. O contador de `nr_throttled` crescia exatamente nos mesmos segundos dos picos de p99, com `throttled_usec` acumulando centenas de milissegundos por janela.

**Causa raiz:** durante marcação concorrente do coletor, a soma do CPU-tempo de threads de GC e de threads de aplicação excedia a cota de `cpu.limits: 1` (100 ms úteis por período de 100 ms) antes do fim do período. O cgroup inteiro — GC incluído — era congelado até o próximo período. A pausa observada pelo cliente não aparecia como pausa de GC porque, do ponto de vista do coletor, o trabalho não estava "pausado por design" — o processo inteiro estava congelado pelo kernel, uma camada abaixo do que o GC log é capaz de reportar.

**Fix aplicado:** aumento de `cpu.limits` para `2`, dando headroom real para GC concorrente rodar sem esgotar a cota do período; adoção de ZGC generacional (modo default do coletor desde o JDK 23, JEP 474, e portanto o padrão já no baseline JDK 25) para distribuir o trabalho concorrente de forma mais incremental. A causa raiz continuou sendo CPU insuficiente — a troca de coletor reduziu a *severidade* dos bursts, não eliminou a necessidade da cota maior.

**Impacto:** `nr_throttled` caiu a praticamente zero sob a mesma carga; p99 voltou à faixa esperada pelos logs de GC (dezenas de ms, não centenas).

**Lição metodológica:** GC logs "normais" não descartam CPU throttling como causa de latência — são camadas diferentes (JIT/GC vs. scheduler do kernel), e só a métrica de cgroup (`nr_throttled`) prova ou refuta a hipótese.

---

## 9. Anti-patterns

### Anti-pattern 1 — Deployment sem `resources.limits`

```yaml
resources: {}   # ou bloco ausente
```

Sem `limits.memory`, a JVM (via `UseContainerSupport`) usa a memória cgroup **do que estiver configurado** — que, sem `limits`, tende a ser efetivamente a memória do nó. Ergonomia de heap = 25% da RAM do nó inteiro. Um nó de 64 GB produz heap ergonômico de 16 GB, e nada impede o pod de consumir memória suficiente para afetar outros pods do mesmo nó. **Correto:** sempre declarar `requests` e `limits`.

### Anti-pattern 2 — `limits.memory` menor que o footprint real, não só que o `Xmx`

```yaml
env:
  - name: JAVA_OPTS
    value: "-Xmx4g"
resources:
  limits:
    memory: "4Gi"   # igual ao Xmx — headroom zero para o resto
```

Mesmo quando `limits.memory` "bate" com o `Xmx`, não sobra nada para metaspace, code cache, threads e buffers diretos — que, pelo Caso 1 da Seção 8, somaram sozinhos mais de 1 GB. **Correto:** dimensionar `limits.memory` pelo RSS medido via NMT (Seção 6.3), não pelo `Xmx` isolado, e nunca por um multiplicador fixo assumido sem medição.

### Anti-pattern 3 — `MaxRAMPercentage` alto demais "para aproveitar toda a memória"

```yaml
-XX:MaxRAMPercentage=90.0
```

Sobra ~10% do `limits.memory` para metaspace + code cache + threads + buffers — que no Caso 1 já ultrapassavam 1 GB sozinhos. Em um container de 2 GB, 90% de heap deixa ~200 MB para tudo o mais: qualquer aplicação não trivial estoura isso. **Correto:** validar headroom medido antes de escolher o percentual; 60–70% é um ponto de partida razoável para revalidar, não um valor final.

### Anti-pattern 4 — JDK antigo em cgroups v2 sem verificar suporte

Kernels e distribuições Kubernetes modernas usam cgroups v2 por padrão. Suporte **completo** só chegou no JDK 15 (JDK-8230305); em JDK 11–14 há risco de degradação parcial em cenários específicos de v2. **Correto:** confirmar a versão do JDK em produção contra a versão de cgroups do cluster antes de assumir que `UseContainerSupport` está lendo os valores certos — não assumir "JDK 11+, então está tudo bem".

### Anti-pattern 5 — Diagnosticar `ActiveProcessorCount` com o comando errado

```bash
jcmd <pid> VM.flags | grep ActiveProcessorCount     # sem -all, e a flag nunca reflete o cgroup de qualquer forma
```

Como visto na Seção 4.3, essa flag específica nunca é reescrita com o valor detectado — o comando "roda", "não dá erro" e devolve `-1`, que um operador apressado pode interpretar como "override não configurado, tudo bem" quando na verdade é simplesmente a resposta errada para a pergunta certa. **Correto:** `java -XshowSettings:system` ou `Runtime.availableProcessors()`.

---

## 10. Checklist Operacional

**Antes de configurar um Deployment novo:**
- [ ] `resources.requests` e `resources.limits` declarados para CPU e memória (nunca omitidos).
- [ ] `-Xmx`/`MaxRAMPercentage` escolhido com base no critério da Seção 6.1, não copiado de outro serviço.
- [ ] Se `-Xmx` fixo: já existe medição de NMT que sustente o valor de `limits.memory`?

**Durante a observação de um incidente de OOM:**
- [ ] Confirmado `oom_kill` em `memory.events` do cgroup — ou é eviction por pressão de nó (ver Seção 11)?
- [ ] `jvm.memory.used{area="heap"}` estava próximo do `Xmx` no momento do kill, ou bem abaixo (aponta para footprint nativo)?
- [ ] NMT summary coletado próximo ao momento do incidente (não só no boot)?

**Ao medir CPU throttling:**
- [ ] `nr_periods` e `nr_throttled` coletados do caminho correto de cgroups v2 (`/sys/fs/cgroup/cpu.stat`, sem subdiretório `/cpu/`).
- [ ] Janela de medição correlacionada por timestamp com os picos de latência observados no lado do cliente.
- [ ] Descartado que o problema é simplesmente `limits.cpu` insuficiente para o paralelismo que a própria JVM está tentando usar.

**Ao validar qualquer ajuste:**
- [ ] Métrica que motivou a mudança (RSS, `nr_throttled`, p99) remedida sob a mesma carga, não assumida como resolvida.
- [ ] Nenhuma regressão introduzida em outra dimensão (ex.: heap maior reduzindo headroom nativo de volta ao ponto de partida).

---

## 11. Deep Dive

**OOM do cgroup vs. OOM do nó — duas decisões diferentes, dois mecanismos diferentes.** O killer de cgroup (Seção 4.4) age quando *aquele* cgroup específico excede seu próprio `memory.max`, independentemente do estado do resto do nó — é determinístico e local ao pod. Existe uma segunda camada, o OOM killer **global** do kernel, que age quando o **nó inteiro** está sob pressão de memória (por exemplo, muitos pods `BestEffort` competindo por memória não reservada). Nesse cenário, o Kubernetes influencia a escolha de vítima via `oom_score_adj`, atribuído por QoS class do pod: `Guaranteed` (requests == limits em CPU e memória) recebe `oom_score_adj = -997` (praticamente protegido); `BestEffort` (sem requests/limits) recebe `1000` (primeiro candidato); `Burstable` recebe um valor entre 2 e 999, calculado proporcionalmente ao quanto o uso de memória excede o `requests` declarado. Um pod pode nunca ter estourado seu próprio `limits.memory` e ainda assim ser morto — porque a decisão, nesse caso, não foi do cgroup dele, foi do OOM killer do nó julgando o conjunto de todos os pods. Diferenciar os dois é o primeiro passo de qualquer post-mortem de `OOMKilled`: `memory.events`/`oom_kill` do próprio cgroup aponta para o primeiro cenário; ausência desse contador com o pod ainda assim morto aponta para o segundo.

**Conexão com Virtual Threads (módulo 2.5.3):** CFS throttling congela o cgroup inteiro, carrier threads incluídas. Uma virtual thread pinada (JNI/downcalls nativos, ou class initializers — os casos residuais pós-JEP 491) durante uma janela de throttling amplifica o efeito: o carrier fica indisponível tanto para a virtual thread pinada quanto para qualquer outra que dependesse dele, dentro da mesma janela de congelamento do kernel. Isso não é um mecanismo novo — é o throttling da Seção 3.2 combinado com a mecânica de pinning já coberta no módulo 2.5.3; vale a pena revisitar aquele módulo com essa lente ao investigar latência em aplicações Loom-heavy sob `limits.cpu` apertado.

---

## 12. Exercícios

**Básico**

1. Um pod tem `limits.memory: 3Gi` e nenhum `-Xmx` explícito. Sem rodar nada, qual é a estimativa ergonômica de `MaxHeapSize`, assumindo os defaults do baseline? Que comando confirma o valor real no seu build?

2. Por que `grep "ActiveProcessorCount"` na saída de `-XX:+PrintFlagsFinal` nunca é o comando certo para descobrir quantas CPUs a JVM detectou de um container, mesmo com `jcmd VM.flags -all`?

**Intermediário**

3. Um serviço tem `-Xmx3g` e `limits.memory: 3Gi`, e sofre `OOMKilled` com o heap reportando uso de 70%. Descreva o processo de investigação, na ordem, até a causa raiz — que ferramenta usar em cada passo e o que cada uma pode e não pode revelar.

4. Por que uma regra do tipo "`limits.memory` ≥ `Xmx` × 1,5" não é uma correção confiável, mesmo quando parece funcionar em um caso específico? O que teria que ser verdade sobre a aplicação para essa regra "por acaso" dar certo?

**Avançado**

5. Um pod está com `cpu.requests: 0.25`, `cpu.limits: 1`, QoS class `Burstable`. Ele nunca excede seu próprio `limits.memory`, mas é morto por `OOMKilled` mesmo assim, sem `oom_kill` incrementado em `memory.events` do seu cgroup. O que aconteceu, e que evidência no nó (fora do pod) confirmaria a hipótese?

6. O que aconteceria com a latência p99 de uma aplicação que usa virtual threads pesadamente, com uma dependência via JNI que ocasionalmente pina o carrier, rodando sob `limits.cpu` apertado o suficiente para gerar throttling frequente? Explique a interação entre as duas camadas, não apenas cada uma isoladamente.

<details>
<summary>Gabarito</summary>

1. `MaxRAMPercentage` default é 25%, então a estimativa é ~768 MB (25% de 3 GiB). Confirme com `java -XX:+PrintFlagsFinal -version 2>&1 | grep -w MaxHeapSize`, lendo o campo `$4` (valor em bytes) da linha, não `$1`/`$NF`.

2. Porque `ActiveProcessorCount` é uma flag `manageable` com sentinela default `-1` que **nunca é reescrita** com o valor resolvido pelas ergonomias — ao contrário de `MaxHeapSize`/`ParallelGCThreads`, que são atualizadas no boot. O valor real (calculado internamente via `os::active_processor_count()`) só aparece em `-XshowSettings:system` (Linux, JDK 19+) ou via `Runtime.availableProcessors()` em código Java. `-all` no `jcmd VM.flags` ajuda para outras flags ergonômicas, mas não para essa.

3. Ordem: (a) checar `jvm.memory.used{area="heap"}` no momento do incidente — 70% de heap cheio não explica sozinho um OOM de processo; (b) ativar/coletar `-XX:NativeMemoryTracking=summary` via `jcmd <pid> VM.native_memory summary` para decompor o RSS em heap + metaspace + code cache + thread + direct memory; (c) somar os componentes e comparar contra `limits.memory`; (d) se a soma já excede o limite mesmo com heap parcialmente ocioso, a causa raiz é footprint nativo, não heap — ajustar `limits.memory` ou reduzir o componente nativo dominante (threads, buffers diretos, classes dinâmicas geradas), não simplesmente reduzir `Xmx` achando que "libera espaço" (o heap não era o problema).

4. Porque o footprint nativo (metaspace, code cache, N threads × 1 MB, buffers diretos) é uma função da aplicação — framework usado, número de conexões, geração dinâmica de proxies — não do `Xmx`. Uma aplicação com poucas threads e pouco buffer direto pode caber folgadamente em 1,2×; outra, como no Caso 1 da Seção 8, precisa de 1,62× ou mais. A regra "por acaso" funciona apenas para aplicações cujo footprint nativo, medido, seja proporcionalmente parecido ao caso em que a regra foi observada — o que não é garantido e não é verificável sem medir.

5. O pod provavelmente foi vítima do OOM killer **do nó** (não do cgroup): sob pressão de memória do nó inteiro, o kernel escolhe uma vítima global usando `oom_score_adj`, e um pod `Burstable` recebe um score entre 2–999 (proporcional a quanto excede seu `requests.memory`) — bem mais vulnerável que um `Guaranteed` (`-997`). A ausência de `oom_kill` no `memory.events` do próprio cgroup do pod é exatamente o que se espera nesse cenário, porque a decisão não veio do enforcement de `memory.max` daquele cgroup. Evidência confirmatória: `dmesg`/logs do kernel do **nó** mostrando invocação do OOM killer global (não do cgroup) próximo do horário do evento, e métricas de memória do nó (não do pod) em pressão naquele momento.

6. As duas camadas se compõem: durante uma janela de CFS throttling, o cgroup inteiro — incluindo todas as carrier threads — fica congelado pelo kernel. Se, na mesma janela ou logo antes dela, uma virtual thread estava pinada ao seu carrier (por uma chamada JNI em andamento), essa carrier thread já estava indisponível para outras virtual threads por razão de pinning; o throttling soma uma segunda causa de indisponibilidade por cima da primeira, mas agora afetando **todas** as carrier threads do processo, não só a pinada. O efeito observável em p99 é pior do que a soma ingênua dos dois problemas relatados separadamente: a janela de indisponibilidade efetiva do pool de carriers é a união (não a interseção) dos períodos de pinning e dos períodos de throttling. Mitigação: aumentar `limits.cpu` para reduzir a frequência/duração das janelas de throttling, e isolar/monitorar a chamada JNI via o evento JFR `jdk.VirtualThreadPinned` para saber se ela é reduzível.

</details>

---

## 13. Resumo Executivo

- `UseContainerSupport`, ligado por padrão desde o JDK 10, faz a JVM ler limites de cgroup (`memory.max`, `cpu.max`) em vez de `/proc/meminfo`/`/proc/cpuinfo` do host — mas isso resolve apenas a *fonte* do dado, não o *dimensionamento* correto para sua aplicação.
- Ergonomia de heap sem `-Xmx` explícito usa `MaxRAMPercentage` (default 25%) ou `MinRAMPercentage` (default 50%, para memórias detectadas pequenas) sobre o limite de cgroup detectado — nunca sobre a RAM do host quando `UseContainerSupport` está ativo.
- `ActiveProcessorCount` como **flag** nunca reflete o valor detectado (fica em `-1`, sempre) — o comando correto para ver o valor real é `java -XshowSettings:system` (JDK 19+, Linux) ou `Runtime.availableProcessors()` em código.
- `jcmd <pid> VM.flags` sem `-all` só mostra o que foi passado explicitamente na linha de comando; use `-all` para ver flags resolvidas por ergonomia — exceto `ActiveProcessorCount`, que nem `-all` revela.
- cgroups v2 usa hierarquia unificada: sem subdiretório por controller (`/sys/fs/cgroup/cpu.stat`, não `/sys/fs/cgroup/cpu/cpu.stat`), e os nomes de campo mudaram (`nr_periods`, `nr_throttled`, `throttled_usec`, não `throttled_periods`).
- `requests.cpu` é soft (agendamento); `limits.cpu` é hard e vira `cpu.max` — a JVM dimensiona `ActiveProcessorCount` a partir do `limits`, não do `requests`.
- RSS total do processo Java = heap + metaspace + code cache + (N threads × 1 MB) + buffers diretos + estruturas de GC + overhead nativo — não existe multiplicador fixo confiável sobre `Xmx` para prever esse total; meça com NMT (`-XX:NativeMemoryTracking=summary` + `jcmd VM.native_memory summary`) sob carga real.
- Um `OOMKilled` pode vir do OOM killer do próprio cgroup (`memory.events`/`oom_kill` incrementado) ou do OOM killer global do nó, influenciado por `oom_score_adj` e QoS class (`Guaranteed`/`Burstable`/`BestEffort`) — são mecanismos e evidências diferentes.
- CFS quota throttling congela o cgroup inteiro (aplicação, GC, JIT) até o próximo período quando a cota é esgotada; picos de latência causados por throttling não aparecem nos GC logs unificados como pausas de GC, porque a camada responsável é o scheduler do kernel, não o coletor.

---

## 14. Próximo Módulo

O Módulo 2.7.2 — **NUMA & CPU Affinity** — continua o Pilar 7 aprofundando exatamente o próximo nível de granularidade: uma vez que o `limits.cpu` do cgroup já está corretamente dimensionado (este módulo), a pergunta seguinte é *em quais* CPUs físicas essas threads efetivamente rodam, e o que acontece quando o scheduler as move entre nós NUMA distintos — custo de acesso a memória remota, cache locality, e como `cpuset` (também um controller de cgroup, não coberto em profundidade aqui) e `isolcpus` interagem com os mesmos threads de GC e JIT discutidos na Seção 4 deste módulo. A base de CFS bandwidth e cgroups construída aqui é pré-requisito direto: throttling (Seção 3.2) e afinidade de CPU são mecanismos independentes do kernel que competem pela mesma superfície de configuração (`resources.limits.cpu`).

### Leitura adicional canônica

- **JDK-8146115** — detecção de container em Docker, introduzida experimentalmente no JDK 9.
- **JDK-8230305** — suporte completo a cgroups v2, entregue no JDK 15.
- **JEP 474** — ZGC generacional como default desde o JDK 23 (relevante para o Caso 2 da Seção 8).
- **JEP 521** — Shenandoah generacional, product no JDK 25.
- **JEP 491** — fim do pinning de virtual thread por `synchronized`, JDK 24 (relevante para o Deep Dive, Seção 11).
- **Kubernetes docs — "Resource Management for Pods and Containers"** e **"Node-pressure Eviction"** — mecânica de `requests`/`limits`, QoS classes e `oom_score_adj`.
- **`man 5 proc`** e a documentação do kernel sobre `cgroup-v2` (`Documentation/admin-guide/cgroup-v2.rst`) — referência primária para os nomes de campo de `cpu.stat` e `memory.events` usados na Seção 5.
- `java -X` e `java -XshowSettings:system` — documentação embutida do próprio launcher para o seu build específico.

---

## Changelog da Reescrita

Reescrita completa (`MODO = Reescrever`, Camada 12) a partir do relatório de auditoria `2.7.1.md`, que classificou o módulo original como `Reescrever` por defeitos de verificação de execução (item 27 da Lista de Caça ao Folclore) e de estrutura/veracidade (Camada 12). Mudanças aplicadas:

- **🔴 Lab, Testes 1/2/4:** `awk` usava `$1`/`$NF`, incompatíveis com o formato real `<tipo> <nome> = <valor> {tags}` de `-XX:+PrintFlagsFinal`. Corrigido para `$2`/`$4` em todos os comandos do módulo (Seções 5 e 7), e adicionado `grep -w` para evitar que `MaxHeapSize` casasse com `SoftMaxHeapSize` (bug que produzia "MaxHeapSize = 0 MB" no teste original).
- **🔴 `grep "ActiveProcessorCount"` (usado 3× no original):** nunca mostra o valor detectado — a flag é `manageable` com sentinela `-1` que não é reescrita pelas ergonomias. Substituído por `java -XshowSettings:system` (JDK 19+) em todas as ocorrências, com explicação explícita do porquê em uma seção dedicada (4.3) e demonstração lado a lado no lab (Teste 3).
- **🔴 `jcmd <pid> VM.flags` sem `-all`:** corrigido para `jcmd <pid> VM.flags -all` em todas as ocorrências, com nota de que essa correção não se aplica a `ActiveProcessorCount` (achado acima).
- **🔴 `grep -E "Container|cpu|memory"` case-sensitive:** adicionado `-i` em todas as ocorrências (a saída real de `-Xlog:os+container=trace` mistura maiúsculas/minúsculas).
- **🔴 `/sys/fs/cgroup/cpu/cpu.stat`:** caminho de cgroups v1 usado num módulo que afirma (corretamente) que Kubernetes moderno usa v2. Corrigido para `/sys/fs/cgroup/cpu.stat` (sem subdiretório de controller) em todas as ocorrências, e os nomes de campo atualizados de `throttled_periods` (v1) para `nr_periods`/`nr_throttled`/`throttled_usec` (v2).
- **🔴 Regra "`limits.memory` ≥ `Xmx` × 1,5":** removida. O próprio War Story do módulo original tinha RSS = 1,62× o `Xmx`, o que a regra de 1,5× não cobriria — ela foi refutada pelos seus próprios dados. Substituída pela decomposição de RSS via NMT (Seção 3.3, 6.3) como único método confiável, sem multiplicador fixo.
- **🟡 Inconsistência de thread stack size:** "512 KB" (Seção de ergonomia de heap) corrigido para "1 MB" (valor default correto em 64-bit), consistente com o NMT do próprio War Story, que já usava 1 MB corretamente.
- **🟡 Casos reais sem citação:** os dois War Stories (OOM sem heap cheio; CPU throttling) rotulados explicitamente como "caso composto para fins didáticos, baseado em padrões recorrentes", conforme Protocolo de Veracidade (Camada 8).
- **🟢 Estrutura:** módulo migrado do template de 11 seções para as 14 seções obrigatórias da Camada 6 (cabeçalho com pré-requisitos/tempo/pilar/nível/baseline, objetivos de aprendizagem, Fundamentos Conceituais e Base Teórica separados do antigo "Modelo Mental" único, Checklist Operacional e Deep Dive novos, Resumo Executivo e Próximo Módulo com link concreto ao Módulo 2.7.2). Callouts padronizados sem emoji (`Armadilha`, `Insight`, `Específico de versão`). Checkpoints intermediários adicionados nas Seções 2 e (implicitamente cobertos pelos) Exercícios da Seção 12.
- **🟢 Atualização de baseline:** imagem do lab trocada de `eclipse-temurin:21-jre` para `eclipse-temurin:25-jre`, consistente com `JDK_BASELINE = 25`; menções a ZGC/Shenandoah atualizadas para refletir generational-by-default (JEP 474) e Shenandoah generacional product (JEP 521) no JDK 25.
