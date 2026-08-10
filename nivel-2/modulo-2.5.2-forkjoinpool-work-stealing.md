# Módulo 2.5.2 — ForkJoinPool e Work-Stealing

> **Pré-requisitos:** Módulo 1.5.1 — JMM Foundations; Módulo 1.5.2 — Threads, Thread Pools e Virtual Threads; Módulo 2.5.1 — Lock Inflation: Do Thin Lock ao Monitor Pesado
> **Tempo estimado:** 5–6 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas quando existirem.

### Objetivos de aprendizagem

Ao final deste módulo você deve ser capaz de:

- Descrever a estrutura de `WorkQueue` por worker do `ForkJoinPool` — uma deque com índices `top`/`base` — e o padrão de acesso assimétrico entre o dono (LIFO no topo) e um ladrão (aproximadamente FIFO na base).
- Explicar corretamente o algoritmo de work-stealing: varredura pseudoaleatória cíclica sobre **todas** as filas do pool, não uma relação de vizinhança posicional entre threads.
- Diferenciar o mecanismo real de ajuda usado por `join()` — `helpJoin`/`helpComplete` — do nome plausível, porém inexistente, `helpStealer()`.
- Instrumentar e interpretar as métricas nativas do `ForkJoinPool` (`getStealCount`, `getActiveThreadCount`, etc.) como métodos de instância comuns — sem presumir um `ThreadPoolMXBean` que não existe para este tipo.
- Aplicar a garantia de happens-before de `fork()`/`join()` (Javadoc de `ForkJoinTask`) para explicar por que estado mutável compartilhado entre tarefas irmãs continua sendo uma corrida de dados, mesmo dentro do mesmo pool.
- Dimensionar um `ForkJoinPool` para carga CPU-bound, e explicar por que a fórmula de sizing para I/O-bound só é segura quando combinada com `ManagedBlocker` — nunca isoladamente.
- Conectar a mecânica de work-stealing e compensação deste módulo ao scheduler de Virtual Threads, aprofundado no Módulo 2.5.3.
- Escrever um benchmark JMH que isole o efeito de granularidade de tarefa sem mascará-lo atrás de um gargalo de largura de banda de memória.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Uma equipe de precificação de risco processa, todo fim de dia, um recálculo de milhões de posições. O host tem 32 núcleos. A primeira versão usava um `ThreadPoolExecutor` clássico com fila única: sob 32 threads competindo pelo mesmo lock de fila, o throughput mal chegava a 6× o de uma única thread, e o gráfico de CPU mostrava núcleos alternando entre 100% e ocioso — sintoma de serialização em algum ponto de contenção, não de falta de paralelismo real disponível.

A equipe migrou o núcleo do cálculo para `parallelStream()`, que por padrão usa `ForkJoinPool.commonPool()`. O ganho apareceu — mas platô em ~5×, bem abaixo do que 32 núcleos deveriam entregar para uma carga que parecia, ao olhar o código, inteiramente paralelizável. A hipótese inicial foi "deve haver um lock escondido em algum lugar da lambda". Revisão de código não encontrou nenhum. `jstack` mostrava a maioria das threads do pool em `RUNNABLE`, não em `BLOCKED` — descartando contenção de monitor como explicação central.

O diagnóstico que resolveu o caso não veio de adivinhar internals, veio de medir os internals certos: `pool.getStealCount()` antes e depois de uma execução mostrou um número de furtos (steals) muito menor do que o número de tarefas esperado para aquele volume de dados, e um perfil em modo wall-clock (async-profiler) mostrou uma fração relevante do tempo total gasta dentro do próprio mecanismo de fork/join — criação de objetos `ForkJoinTask`, overhead de `push`/`pop` na deque — e não no cálculo de risco em si. A causa raiz era granularidade: a divisão recursiva do lote de dados criava tarefas-folha grandes o suficiente para poucos núcleos absorverem o trabalho antes que o restante esgotasse a fila, e computacionalmente pequenas o bastante, em algumas ramificações, para o overhead de `fork()`/`join()` competir com o trabalho útil. O `ForkJoinPool` não estava com bug; a equipe estava com um modelo mental impreciso de como o roubo de trabalho decide, de fato, quem rouba de quem.

Esse é o assunto deste módulo: o `ForkJoinPool` não é "um `ThreadPoolExecutor` mais rápido" — é uma estrutura de dados e um algoritmo de escalonamento diferentes, desenhados especificamente para o padrão *divide-and-conquer* recursivo, com garantias e armadilhas próprias. Entender a mecânica real — não uma aproximação plausível dela — é a diferença entre extrair 30× de 32 núcleos e platôr em 5× sem saber por quê.

### Por que isso importa

**Tabela 2.5.2-1 — O que degenera sem o modelo correto**

| Situação | Consequência |
|---|---|
| Presumir fila global com lock, como no `ThreadPoolExecutor` | Sizing e diagnóstico erram o alvo — o gargalo real é granularidade de tarefa, não contenção de fila |
| Achar que o roubo é entre "vizinhos" | Explica mal desequilíbrios de carga observados; a distribuição real depende de varredura pseudoaleatória sobre todo o pool |
| Confundir métrica de instância com JMX | Código de instrumentação escrito contra uma API (`ThreadPoolMXBean`) que não existe para `ForkJoinPool`, e não compila |
| Bloquear em I/O dentro do pool sem `ManagedBlocker` | Starvation silenciosa: o pool não sabe que perdeu um worker e não compensa |
| Generalizar `maximumPoolSize` do commonPool (256) para qualquer pool | Sub ou sobre-dimensionamento de pools dedicados, cujo teto real é `MAX_CAP = 32.767` |
| Ignorar a garantia de happens-before de fork/join | Estado mutável compartilhado entre tarefas irmãs parece "quase sempre certo" em teste e produz corrupção silenciosa em produção |
| Medir granularidade com um workload memory-bandwidth-bound | O próprio fenômeno que o lab quer ensinar (ganho de paralelismo) fica mascarado pelo teto de banda de memória, e a conclusão do laboratório é sobre hardware, não sobre `ForkJoinPool` |

### Sintomas comuns

- Speedup que satura bem abaixo do número de núcleos disponíveis, sem contenção de lock visível em thread dump.
- `pool.getStealCount()` desproporcionalmente baixo ou alto frente ao volume de tarefas esperado.
- Resultados de agregação levemente errados de forma intermitente, sem exceção — sintoma clássico de corrida de dados em estado compartilhado entre tarefas `fork()`ed.
- `ForkJoinPool.commonPool()` "engasgando" tarefas de outras partes da aplicação (streams paralelas, `CompletableFuture`) depois que uma chamada bloqueante de I/O foi introduzida em algum lugar do código que também usa o commonPool.
- Erro de compilação ao tentar obter `getPoolSize()`/`getStealCount()` "via JMX" — porque não há um MXBean para isso.

---

## 2. Fundamentos Conceituais

### O problema que o `ForkJoinPool` resolve

Um `ThreadPoolExecutor` tradicional tem **uma fila compartilhada** entre todos os workers, protegida por um lock (ou por uma estrutura concorrente com contenção equivalente sob alta cardinalidade de threads). Cada worker, ao terminar uma tarefa, disputa esse ponto único para buscar a próxima. Sob N threads grande, esse ponto único de disputa é exatamente o tipo de coisa que o Módulo 2.5.1 (Lock Inflation) ensinou a reconhecer: contenção que cresce com o número de threads e passa a dominar o tempo total, mesmo que cada tarefa individual seja rápida.

O `ForkJoinPool` resolve isso eliminando o ponto único: **cada worker tem sua própria deque de tarefas**. Na maior parte do tempo, um worker só acessa a própria deque — sem lock, sem CAS competindo com outra thread. Um worker só toca a deque de outro quando está ocioso e decide **roubar** (steal) uma tarefa de lá. Isso inverte o modelo de contenção: em vez de N threads disputando 1 fila, você tem N filas, e a disputa só acontece pontualmente, entre um dono ocupado e um ladrão ocasional — nunca entre dois donos.

### O padrão que o pool foi desenhado para servir: *divide-and-conquer*

`ForkJoinPool` não é um substituto genérico de `ThreadPoolExecutor`. Ele é otimizado para uma forma específica de trabalho: uma tarefa que **se divide recursivamente** em subtarefas menores até atingir um caso-base barato de resolver sequencialmente, e depois **combina** os resultados subindo a recursão. Esse é o padrão *fork/join* propriamente dito, e dá nome à classe:

```
compute(tarefa grande)
  se pequena o suficiente → resolve sequencialmente (caso-base)
  senão:
      divide em subtarefa_esquerda, subtarefa_direita
      fork(subtarefa_esquerda)         // delega, potencialmente a outro worker
      resultado_direita = compute(subtarefa_direita)   // resolve aqui mesmo
      resultado_esquerda = join(subtarefa_esquerda)    // espera/recupera
      combina resultado_esquerda + resultado_direita
```

Streams paralelas, `Arrays.parallelSort`, e `CompletableFuture` (por padrão) todos usam um `ForkJoinPool` por baixo — geralmente o `commonPool()` — precisamente porque suas cargas de trabalho, internamente, seguem esse padrão de divisão recursiva.

### `WorkQueue`: a deque que cada worker possui

**Tabela 2.5.2-2 — Vocabulário da deque de trabalho**

| Termo | Significado |
|---|---|
| **Deque** (*double-ended queue*) | Estrutura com dois extremos de acesso — aqui, `top` (topo) e `base` (base) — implementada como um array circular por worker |
| **Dono (owner)** | O `ForkJoinWorkerThread` a quem a `WorkQueue` pertence; único que insere (`push`) e remove (`pop`) pelo **topo** |
| **Ladrão (thief)** | Qualquer outro worker (ou o próprio pool, em cenários de ajuda) que remove (`poll`) tarefas pela **base** |
| **Fila de submissão externa** | Uma `WorkQueue` especial usada quando código de fora do pool (ex.: sua thread `main`) chama `pool.submit(...)` ou `pool.invoke(...)` |

O insight central, que o módulo vai aprofundar na Seção 3 e 4: o dono trabalha em regime **LIFO** no topo (a tarefa mais recentemente criada é a próxima a ser executada por ele), enquanto um ladrão retira em regime aproximadamente **FIFO** pela base (a tarefa mais antiga daquela fila). Essa assimetria não é incidental — ela é a peça que faz o algoritmo funcionar bem tanto em localidade de cache (o dono trabalha no que acabou de criar, ainda "quente") quanto em granularidade do que é roubado (tarefas na base tendem a ser as mais antigas e, em uma árvore de divisão balanceada, as maiores — reduzindo a frequência de roubo necessária).

> **Checkpoint:** antes de seguir, confirme que você consegue explicar, sem consultar o texto: (1) por que um `ForkJoinPool` tem menos contenção estrutural que um `ThreadPoolExecutor` sob N grande; (2) por que o dono acessa o topo e o ladrão acessa a base, e não o contrário; (3) o que "divide-and-conquer" tem a ver com a existência da API `fork()`/`join()`, e por que ela não serve bem para uma fila plana de tarefas independentes sem relação de subdivisão.

---

## 3. Base Teórica

### O algoritmo de work-stealing: origem e garantia formal

O work-stealing como estratégia de escalonamento não nasceu com Java. A formulação clássica é de **Blumofe e Leiserson**, no contexto do escalonador da linguagem Cilk: um algoritmo de work-stealing *randomizado*, em que cada processador ocioso escolhe **uniformemente ao acaso** outro processador e tenta roubar da sua fila. Sob hipóteses razoáveis sobre a estrutura da computação (representável como um grafo de dependências), esse algoritmo tem uma garantia notável: o tempo esperado de execução em `P` processadores é

```
T_P ≤ T_1 / P + O(T_∞)

T_1  = trabalho total (soma do tempo de todas as tarefas, executado sequencialmente)
T_∞  = span/critical path (o caminho mais longo de dependências — o paralelismo máximo teórico)
P    = número de processadores
```

Em prosa: o algoritmo se aproxima do ideal (`T_1/P`) a menos de um termo dominado pelo caminho crítico da computação — e crucialmente, o **número esperado de furtos** (steals) ao longo de toda a execução é `O(P · T_∞)`, não `O(P · T_1)`. Isso é o que torna randomized work-stealing praticamente viável: o custo de comunicação entre processadores (cada furto envolve uma operação atômica competindo com o dono) cresce com o paralelismo do problema, não com o volume total de trabalho.

> **Fonte primária:** Blumofe, R. D., & Leiserson, C. E. (1999). *Scheduling Multithreaded Computations by Work Stealing*. Journal of the ACM, 46(5), 720–748 (versão estendida do artigo original de STOC 1994). É a referência formal para o resultado `T_P ≤ T_1/P + O(T_∞)` citado acima.

O `ForkJoinPool` do JDK implementa a mesma ideia central — furtos aleatorizados, custo amortizado em função do paralelismo real do problema — mas a estrutura de dados que sustenta cada `WorkQueue` não é a fila ingênua do artigo original: é uma variante de deque lock-free array-based, cuja formulação mais citada é a de **Chase e Lev**.

> **Fonte primária:** Chase, D., & Lev, Y. (2005). *Dynamic Circular Work-Stealing Deque*. SPAA '05 — Proceedings of the 17th Annual ACM Symposium on Parallelism in Algorithms and Architectures, 21–28. Descreve o desenho de deque circular, redimensionável e livre de lock, que inspirou a estrutura de `WorkQueue` usada por implementações de work-stealing em runtimes de produção, incluindo a base conceitual do `ForkJoinPool`.

### Por que um lock único não escala: o contraste formal

**Tabela 2.5.2-3 — `ThreadPoolExecutor` vs. `ForkJoinPool`, no ponto de disputa**

| Aspecto | `ThreadPoolExecutor` | `ForkJoinPool` |
|---|---|---|
| Estrutura de fila | Uma fila compartilhada (`BlockingQueue`) entre todos os workers | Uma `WorkQueue` (deque) **por worker**, mais filas de submissão externa |
| Ponto de disputa no caminho comum | Todo `take()`/`poll()` da fila compartilhada — cresce com N | Nenhum: `push`/`pop` do dono no topo não competem com ninguém no caminho comum |
| Ponto de disputa no roubo | N/A (não há "roubo"; há apenas fila compartilhada) | CAS na `base` da deque de **outro** worker — só ocorre quando alguém está ocioso |
| Modelo de carga adequado | Tarefas independentes, sem relação de subdivisão | Tarefas que se dividem recursivamente (fork/join) |
| Comportamento sob desbalanceamento de carga | Fila compartilhada naturalmente absorve desbalanceamento (quem termina primeiro pega a próxima) | Requer o mecanismo de furto para redistribuir — daí a necessidade do algoritmo da Seção 4 |

### Diagrama: a forma real da varredura de furto

O erro mais comum de modelo mental — inclusive em material técnico publicado — é desenhar o furto como uma relação de vizinhança linear ("a thread 3 rouba da thread 2"). A forma real é uma varredura sobre **o array completo** de `WorkQueue`s do pool, com um índice de partida pseudoaleatório por tentativa:

```
Array de WorkQueues do pool (índices, não posições físicas de CPU):
┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐
│ WQ0│ │ WQ1│ │ WQ2│ │ WQ3│ │ WQ4│ │ WQ5│ │ WQ6│ │ WQ7│  ...
└────┘ └────┘ └────┘ └────┘ └────┘ └────┘ └────┘ └────┘
                                       ▲
                    Worker 6 fica ocioso, sorteia um índice de
                    partida (ex.: 2) e uma stride pseudoaleatória,
                    então PERCORRE O ARRAY EM CICLO a partir daí —
                    não "olha para o vizinho": pode acabar roubando
                    de WQ2, depois (se falhar por CAS) de WQ7, depois
                    de WQ0 — em qualquer ordem que a varredura alcance.

     WQ2 ──steal(base)──► Worker 6        (não há relação de posição)
```

Esse diagrama carrega a informação central da Seção 4: a distribuição de furtos não segue proximidade alguma entre índices de worker — ela é determinada por um gerador pseudoaleatório por thread (variante de xorshift, mantida como estado interno de cada worker) que sorteia o ponto de partida da varredura e o incremento de passo a cada rodada, exatamente para **evitar** que múltiplos ladrões ociosos convirjam sobre a mesma vítima ao mesmo tempo — o que aumentaria a contenção de CAS na fila roubada.

**Tabela 2.5.2-4 — Comparação quantitativa: contenção estrutural**

| Cenário | Pontos de disputa simultânea possíveis | Cresce com N? |
|---|---|---|
| `ThreadPoolExecutor`, fila compartilhada, N workers | 1 (a fila) | Sim — todo `take()` compete |
| `ForkJoinPool`, N workers, todos ocupados | 0 no caminho comum | Não |
| `ForkJoinPool`, N workers, k ociosos tentando furtar da mesma vítima | até k (CAS na `base` da vítima) | Sim, mas apenas entre os k ociosos — não entre todos os N |

---

## 4. Funcionamento na JVM

### Estrutura de dados: `WorkQueue`

Internamente (`java.util.concurrent.ForkJoinPool`, classe estática privada `WorkQueue` — detalhe de implementação, não API pública), cada fila é essencialmente:

```
class WorkQueue {
    ForkJoinTask<?>[] array;   // buffer circular, redimensionado sob demanda
    volatile int base;         // índice da base — lido/escrito por ladrões via CAS
    int top;                   // índice do topo — só o dono lê/escreve, sem necessidade de CAS

    // push  (só o dono): escreve em array[top], incrementa top.
    //                     Publicação da nova entrada usa uma barreira de
    //                     memória (release) para que um ladrão que veja
    //                     o novo 'top' também veja o conteúdo do array.
    // pop   (só o dono): decrementa top; se colidir com uma remoção
    //                     concorrente de ladrão no mesmo slot, resolve
    //                     via CAS — mas esse é o caminho raro.
    // poll  (ladrões):   tenta CAS em 'base' para avançar a base e
    //                     reivindicar a entrada — falha e tenta de novo
    //                     (com outra vítima, geralmente) se outra thread
    //                     já reivindicou a mesma posição.
}
```

O ponto de desempenho central: **o caminho do dono nunca precisa de CAS** no caso comum (não há concorrência esperada de outro dono sobre o mesmo topo). O CAS só entra em cena (a) esporadicamente, quando `pop` do dono colide com um `poll` de ladrão no último elemento da fila, e (b) sempre, do lado do ladrão, sobre `base`. Isso mantém o caminho mais percorrido — o dono processando sua própria fila — livre de instruções atômicas caras na maior parte do tempo.

### O algoritmo de varredura, com mais precisão

Quando um worker fica ocioso (sua própria `WorkQueue` está vazia), ele não pergunta "quem está ao lado". Ele:

```
1. Sorteia um índice de partida pseudoaleatório sobre o array de
   WorkQueues do pool (que inclui as filas de todos os workers E
   as filas de submissão externa).
2. Varre o array em um padrão cíclico determinado por um passo
   (stride) também pseudoaleatório, testando cada slot:
     a. Se a fila está vazia ou nula, segue para a próxima no ciclo.
     b. Se não está vazia, tenta um CAS sobre 'base' para roubar a
        tarefa mais antiga daquela fila.
     c. Se o CAS falha (outro ladrão chegou primeiro, ou o dono
        moveu a fila), tenta a próxima fila do ciclo — NÃO insiste
        na mesma vítima imediatamente.
3. Se uma volta completa pelo array não encontrar nada para roubar,
   o worker pode entrar em um estado de espera (parcialmente ativo,
   depois totalmente inativo), sujeito a ser reativado quando nova
   tarefa aparecer em qualquer fila do pool.
```

> **Armadilha:** o resultado prático desse algoritmo é que **qualquer** worker pode roubar de **qualquer** outro, com probabilidade que não depende de posição — só depende de quais filas têm trabalho disponível no momento da varredura. Descrever o furto como "rouba do vizinho" é uma simplificação que erra a causa real de desequilíbrios observados: se você vê furtos concentrados em uma fila específica, a explicação não é topológica, é que aquela fila específica tinha tarefas grandes e as demais estavam secas.

### `fork()` e `join()`: o que acontece de verdade

```
task.fork()
  └─► se a thread chamadora é um ForkJoinWorkerThread: push() na
      WorkQueue local do próprio worker (caminho comum, sem CAS)
  └─► caso contrário (chamada de fora do pool): submissão externa,
      indo para uma fila de submissão dedicada

task.join()
  └─► se a tarefa já está marcada como concluída: retorna o
      resultado imediatamente (caminho mais comum e mais rápido)
  └─► se a tarefa ainda está na WorkQueue local do chamador, sem ter
      sido roubada: o próprio chamador a executa diretamente
      ("unforking") em vez de esperar — evita qualquer espera
  └─► se a tarefa foi roubada e está em execução em outro worker:
      o chamador entra no mecanismo de AJUDA do pool — não bloqueia
      ingenuamente
```

**A correção central desta seção:** o mecanismo de ajuda **não** se chama `helpStealer()` — esse nome, embora plausível, não corresponde a nenhum método do código-fonte atual do `ForkJoinPool`. O mecanismo real, exposto internamente como `helpJoin` (com apoio de `helpComplete` para o padrão específico de `CountedCompleter`, que propaga conclusão pela árvore de tarefas em vez de por retorno de valor), funciona assim: a thread que chamou `join()` e não pode simplesmente reexecutar a tarefa localmente **procura outro trabalho útil do pool para executar enquanto espera** — preferencialmente trabalho que ajude a árvore de tarefas da qual a tarefa aguardada faz parte a progredir mais rápido, mas na ausência disso, qualquer trabalho disponível do pool. Só quando não há nenhum trabalho útil a fazer, e a espera precisa mesmo ocorrer, o pool decide entre deixar a thread parkeada (bloqueada de fato) — potencialmente acionando compensação (Seção 6) para não perder capacidade de paralelismo — ou continuar tentando.

> **Insight:** é esse mecanismo de ajuda, e não alguma mágica de agendamento, que faz `ForkJoinTask.join()` ser seguro contra o tipo de deadlock por exaustão de pool que aconteceria com um `Future.get()` ingênuo em um `ThreadPoolExecutor` de tamanho fixo, onde todas as N threads poderiam ficar esperando umas pelas outras sem que nenhuma esteja livre para desenrolar a dependência. No `ForkJoinPool`, uma thread esperando por `join()` continua **produtiva** — ela executa outras tarefas do pool enquanto aguarda, em vez de simplesmente ocupar um slot de thread sem fazer nada.

### Parallelism vs. Threads

```java
// Parallelism = paralelismo-alvo do pool (não é, por si só, um teto rígido de threads)
// Default: Runtime.getRuntime().availableProcessors()
ForkJoinPool pool = new ForkJoinPool(
    parallelism,
    ForkJoinPool.defaultForkJoinWorkerThreadFactory,
    null,                 // UncaughtExceptionHandler
    asyncMode             // true = FIFO local (bom para streams sem relação de join)
);
```

**Tabela 2.5.2-5 — `parallelism` e `asyncMode`, por perfil de carga**

| Parâmetro | CPU-bound (divide-and-conquer clássico) | Streams/event-driven sem `join()` aninhado |
|---|---|---|
| `parallelism` | `nCPU` | `nCPU`, ajustado conforme a Seção 6 |
| `asyncMode` | `false` (LIFO local — bom para localidade de fork/join recursivo) | `true` (FIFO local — evita que a primeira tarefa enviada nunca seja executada em um fluxo de submissões contínuas) |

### O teto real de threads: `maximumPoolSize` e `MAX_CAP`

O `ForkJoinPool.commonPool()` — o pool compartilhado por toda a JVM, usado por padrão por streams paralelas e `CompletableFuture` — permite, **por padrão, até 256 threads extras (spare)** além do `parallelism` configurado, para compensar bloqueios geridos via `ManagedBlocker` (Seção 6) sem perder capacidade de paralelismo efetivo. Esse número, 256, é a configuração default especificamente do **commonPool** (ajustável pela propriedade de sistema `java.util.concurrent.ForkJoinPool.common.maximumSpares`) — **não** é um limite universal de qualquer instância de `ForkJoinPool`.

Para um pool dedicado, criado explicitamente pela aplicação, o teto de threads é controlável desde o Java 9 por um construtor estendido:

```java
public ForkJoinPool(int parallelism,
                     ForkJoinWorkerThreadFactory factory,
                     UncaughtExceptionHandler handler,
                     boolean asyncMode,
                     int corePoolSize,
                     int maximumPoolSize,     // teto de threads deste pool
                     int minimumRunnable,
                     Predicate<? super ForkJoinPool> saturate,
                     long keepAliveTime,
                     TimeUnit unit)
```

> **Armadilha:** generalizar "256" como o teto de qualquer `ForkJoinPool` é o erro mais comum nesta área. O teto **arquitetural** — o valor máximo que `maximumPoolSize` pode assumir em qualquer instância, incluindo o commonPool — é `MAX_CAP = 32.767` (`0x7fff`, uma constante interna do código-fonte de `ForkJoinPool`). 256 é apenas o *default* de spares do commonPool; um pool dedicado, configurado explicitamente com o construtor de 9 parâmetros acima, pode ser dimensionado para qualquer valor até `MAX_CAP` — e o valor certo depende do perfil de bloqueio da sua carga, não de copiar o número do commonPool.

### A garantia de happens-before de `fork()`/`join()`

O Javadoc de `java.util.concurrent.ForkJoinTask`, na seção de efeitos de consistência de memória ("Memory consistency effects"), estabelece uma garantia precisa, e é o ponto de ancoragem deste módulo ao Pilar 5 (JMM, Módulo 1.5.1):

> **Fonte primária (paráfrase do Javadoc de `ForkJoinTask`):** ações realizadas por uma thread **antes** de chamar `fork()` sobre uma tarefa têm relação de *happens-before* com as ações executadas **pela própria tarefa**. E as ações executadas pela tarefa têm relação de *happens-before* com as ações realizadas por qualquer thread **depois** de um `join()` bem-sucedido sobre aquela mesma tarefa (ou um retorno equivalente, como `invoke()`).

Em outras palavras: existem exatamente duas arestas de *happens-before* garantidas — **fork → tarefa** e **tarefa → join** (na mesma tarefa). O que essa garantia **não** diz é qualquer coisa sobre a relação entre duas tarefas **irmãs**, ambas `fork()`ed e executando concorrentemente sem uma delas fazer `join()` da outra antes de acessar o mesmo dado. Não existe aresta de happens-before entre `taskA` e `taskB` só porque as duas foram criadas pelo mesmo `compute()` pai.

> **Insight:** essa é a base formal, e não apenas uma regra de bolso, para o Anti-pattern 5 da Seção 9 (estado mutável compartilhado entre tarefas). Duas tarefas irmãs escrevendo em uma variável `static` compartilhada, sem sincronização própria entre elas, estão em uma corrida de dados no sentido estrito do JMM (Módulo 1.5.1) — o fato de ambas rodarem "dentro do mesmo `ForkJoinPool`" não cria ordenação alguma entre elas. A ordenação que o framework garante é apenas entre quem criou a tarefa e a tarefa, e entre a tarefa e quem a espera via `join()` — nunca entre pares de tarefas que não têm uma relação direta de fork/join entre si.

> **Checkpoint:** antes de seguir, explique por que `left.fork(); rightResult = right.compute(); left.join();` é seguro para combinar `resultado_esquerda` e `resultado_direita` no ponto após o `join()`, mas duas tarefas que incrementam o mesmo campo `static long total` dentro de seus respectivos `compute()`, sem que uma faça `join()` da outra antes do incremento, não têm essa mesma garantia.

---

## 5. Ferramentas e Instrumentação

### `toString()` e o que cada campo significa

```bash
# Estado do ForkJoinPool via toString() — não requer nenhuma ferramenta externa
pool.toString()
# java.util.concurrent.ForkJoinPool@...
# [Running, parallelism = 8, size = 8, active = 3,
#  running = 2, steals = 1547, tasks = 0, submissions = 0]
```

**Tabela 2.5.2-6 — Campos do `toString()` do `ForkJoinPool`**

| Campo | Significado |
|---|---|
| `parallelism` | Paralelismo-alvo configurado |
| `size` | Número de worker threads atualmente existentes (pode diferir de `parallelism` sob compensação) |
| `active` | Threads atualmente executando uma tarefa (não ociosas, não bloqueadas) |
| `running` | Threads não bloqueadas em espera gerida (subconjunto relacionado a `active`) |
| `steals` | Contagem cumulativa de furtos desde a criação do pool |
| `tasks` | Tarefas atualmente enfileiradas nas `WorkQueue`s dos workers |
| `submissions` | Tarefas enfileiradas nas filas de submissão externa, ainda não capturadas por um worker |

### As métricas são métodos de instância — não há `ThreadPoolMXBean` para isto

`ForkJoinPool` **não** expõe suas métricas por meio de um MBean JMX chamado `ThreadPoolMXBean` — essa classe não existe para este propósito no JDK. As métricas citadas abaixo são simplesmente **métodos públicos de instância** da própria classe `ForkJoinPool`, chamáveis diretamente sobre qualquer referência ao pool (o seu próprio, ou `ForkJoinPool.commonPool()`), sem JMX, sem `MBeanServer`, sem registro adicional:

```java
ForkJoinPool pool = ForkJoinPool.commonPool();

System.out.println("Steal count: "        + pool.getStealCount());
System.out.println("Active threads: "     + pool.getActiveThreadCount());
System.out.println("Running threads: "    + pool.getRunningThreadCount());
System.out.println("Queued tasks: "       + pool.getQueuedTaskCount());
System.out.println("Queued submissions: " + pool.getQueuedSubmissionCount());
System.out.println("Pool size: "          + pool.getPoolSize());
System.out.println("Parallelism: "        + pool.getParallelism());
System.out.println("Quiescent: "          + pool.isQuiescent());
```

Se você quiser expor essas métricas via JMX (por exemplo, para um dashboard corporativo que só sabe consumir MBeans), a responsabilidade é sua: escreva um MBean próprio que, internamente, delega para esses métodos de instância. O JDK não fornece um bean pronto para isso.

### JFR: onde procurar

```bash
# jdk.ThreadPark — aparece quando um worker do pool efetivamente
# bloqueia esperando trabalho ou compensação, e não apenas quando
# está executando ativamente na varredura de furto.
# jdk.JavaMonitorWait — relevante apenas se código de aplicação
# dentro de uma tarefa usar wait()/notify() explicitamente; não é
# o caminho normal de espera do próprio ForkJoinPool.
```

> **Armadilha (threshold):** tanto `jdk.ThreadPark` quanto `jdk.JavaMonitorWait` têm `threshold` padrão de 20 ms em `default.jfc` e 10 ms em `profile.jfc`. Contenção de granularidade fina — exatamente o tipo de problema de sizing de tarefa que este módulo discute — fica invisível na configuração padrão. Para diagnosticar sizing de tarefa via JFR, reduza o threshold explicitamente (`jfr configure jdk.ThreadPark#threshold=1ms`) antes de descartar contenção como causa.

### Visualizar work-stealing com async-profiler

```bash
# Modo wall-clock para ver tempo ocioso (idle) de workers, não apenas CPU
./profiler.sh -e wall -t -d 30 -f stealing.html <pid>

# No flame graph, procure a proporção de tempo dentro de:
#   ForkJoinPool.scan / ForkJoinPool.runWorker   (varredura/furto)
#   ForkJoinTask.doExec                           (execução da tarefa em si)
# Uma fração alta do primeiro em relação ao segundo é o sinal de
# granularidade de tarefa pequena demais — mais tempo procurando
# trabalho do que fazendo trabalho.
```

---

## 6. Metodologia Prática

### Receita para CPU-bound

```java
// Pool dedicado com parallelism = nCPU
int parallelism = Runtime.getRuntime().availableProcessors();
ForkJoinPool pool = new ForkJoinPool(parallelism);

class SumTask extends RecursiveTask<Long> {
    final long[] array;
    final int from, to, threshold;

    protected Long compute() {
        if (to - from <= threshold) {
            return sumSequential(array, from, to);  // tarefa-folha
        }
        int mid = (from + to) / 2;
        SumTask left  = new SumTask(array, from, mid, threshold);
        SumTask right = new SumTask(array, mid, to, threshold);
        left.fork();                          // assíncrono
        long rightResult = right.compute();   // síncrono — mais eficiente
        return left.join() + rightResult;
    }
}
```

**Padrão:** `left.fork(); right.compute(); left.join()` — **não** `left.fork(); right.fork(); left.join(); right.join()`. No segundo padrão, a thread atual não executa nada localmente enquanto os dois `join()` aguardam — ela desperdiça a si mesma como recurso computacional, dependendo inteiramente do mecanismo de ajuda (Seção 4) para não ficar ociosa, quando poderia simplesmente executar `right` diretamente.

### Calibrar o threshold — pense em tempo, não em contagem de elementos

```
threshold muito pequeno: overhead de fork/join (alocação de objeto
  ForkJoinTask, push/pop na deque, possível furto) supera o trabalho
  útil da tarefa-folha
threshold muito grande: poucas tarefas-folha são criadas — menos
  que o número de workers — e núcleos ficam ociosos sem nada para
  roubar

O threshold "certo" é uma contagem de elementos que, multiplicada
pelo custo REAL por elemento do seu workload, produz uma tarefa-folha
da ordem de baixos microssegundos a poucos milissegundos de trabalho.
Um workload com custo por elemento maior precisa de MENOS elementos
por folha para atingir a mesma janela de tempo — por isso um número
fixo "10.000" não se transporta entre workloads diferentes.
```

> **Armadilha:** calibrar o threshold olhando só para a contagem de elementos, sem considerar o custo computacional por elemento, é transportar um número que funcionou em um workload para outro workload onde ele não faz sentido nenhum. O Laboratório da Seção 7 mede isso com JMH, variando o threshold sobre um custo por elemento fixo e conhecido — é assim que se descobre a faixa certa para o *seu* hardware e o *seu* workload, não copiando um valor de outro projeto.

### Receita para I/O-bound — e a resolução da aparente contradição

A fórmula de sizing para carga I/O-bound em um `ForkJoinPool` tem a mesma forma da fórmula de Goetz vista no Módulo 1.5.2:

```
parallelism_efetivo ≈ nCPU × (1 + wait/service)
```

Essa fórmula descreve **quantas threads o pool precisaria manter ativas simultaneamente** para saturar a CPU disponível, dado que uma fração do tempo de cada tarefa é gasta esperando (I/O) em vez de computando. Isoladamente, essa fórmula **não é uma receita para rodar I/O bloqueante dentro de um `ForkJoinPool`** — e apresentá-la ao lado da recomendação de nunca fazer isso sem `ManagedBlocker` parece, à primeira vista, contraditório. Não é: as duas afirmações resolvem o mesmo problema em camadas diferentes.

**O que a fórmula modela** é o tamanho de pool que, *se* o pool conseguir manter esse número de threads efetivamente trabalhando, entregaria a CPU saturada. **O que `ManagedBlocker` faz** é o mecanismo que permite ao pool **de fato alcançar e manter** esse número, avisando-o explicitamente quando uma thread está prestes a bloquear:

```java
ForkJoinPool.managedBlock(new ForkJoinPool.ManagedBlocker() {
    public boolean block() throws InterruptedException {
        result = blockingCall();   // aqui pode bloquear de verdade
        return true;
    }
    public boolean isReleasable() {
        return result != null;     // já completou?
    }
});
```

Sem `ManagedBlocker`, uma tarefa que bloqueia em I/O dentro do pool **não avisa ninguém** — o pool não tem como saber que aquele worker parou de progredir, e não tem sinal para criar ou ativar um substituto. O resultado é que `parallelism_efetivo` cai silenciosamente abaixo do configurado, exatamente o oposto do que a fórmula pressupõe. Com `ManagedBlocker`, o `block()` sinaliza ao pool que aquela thread vai ficar indisponível, e o pool pode compensar — criando ou liberando uma thread extra (até o teto de `maximumPoolSize`, Seção 4) para preservar o paralelismo efetivo que a fórmula está tentando alcançar.

> **Insight:** a fórmula e o `ManagedBlocker` não são duas recomendações concorrentes — são a meta e o mecanismo. A fórmula diz *até onde* dimensionar o pool para o perfil de espera da sua carga; `ManagedBlocker` é o *único* jeito seguro de o pool efetivamente sustentar esse número quando parte do tempo é bloqueio real. Usar a fórmula sem `ManagedBlocker` é dimensionar para um alvo que o pool não tem como atingir; usar `ManagedBlocker` sem pensar na fórmula é ter o mecanismo certo aplicado a um número de threads arbitrário.

Na prática, para pipelines I/O-bound reais, a alternativa mais simples — e geralmente preferível a fazer `ManagedBlocker` cuidadosamente em toda chamada bloqueante — é isolar o I/O em um `ExecutorService` dedicado, fora do `ForkJoinPool`, e usar `CompletableFuture` para compor as duas etapas:

```java
ExecutorService ioPool = Executors.newFixedThreadPool(ioParallelism);  // dimensionado por Little's Law (Módulo 1.5.2)

CompletableFuture<Result> pipeline =
    CompletableFuture.supplyAsync(this::fetchFromDB, ioPool)
        .thenApplyAsync(this::transform, computePool)   // CPU-bound: ForkJoinPool
        .thenApplyAsync(this::writeToCache, ioPool);     // I/O: pool separado
```

**Tabela 2.5.2-7 — Decisão: `ManagedBlocker` vs. pool separado**

| Situação | Recomendação |
|---|---|
| I/O ocasional, dentro de uma tarefa majoritariamente CPU-bound do próprio `ForkJoinPool` | `ManagedBlocker`, aplicado precisamente à chamada bloqueante |
| Pipeline com etapas de I/O e CPU claramente separáveis | Pools distintos, compostos via `CompletableFuture` — mais simples de raciocinar e de dimensionar cada etapa independentemente |
| `parallelStream()`/`CompletableFuture` usando o `commonPool()` com I/O bloqueante no meio | Nunca — isola a etapa de I/O do commonPool; ver Anti-pattern 2 (Seção 9) |

---

## 7. Hands-on / Laboratório

### Objetivo

Medir o efeito da granularidade de tarefa (`threshold`) sobre o throughput de um `ForkJoinPool`, usando um workload **CPU-bound** — e não a soma pura de um array grande, que é limitada pela largura de banda de memória e mascara o próprio fenômeno de work-stealing que o laboratório quer ensinar (uma soma de 50 milhões de `long` satura o barramento de memória bem antes de saturar os núcleos, e o speedup observado reflete o teto de banda, não o comportamento do `ForkJoinPool`). O benchmark é feito com **JMH**, não com `System.nanoTime()` em loop — consistente com o Anti-pattern #4 da Camada 10 do curso.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25)
JMH:      1.37+ (jmh-core, jmh-generator-annprocess)
Build:    Maven 3.9+ com o jmh-maven-plugin, ou o arquétipo oficial
          `mvn archetype:generate -DarchetypeGroupId=org.openjdk.jmh
           -DarchetypeArtifactId=jmh-java-benchmark-archetype`
CPU:      mínimo 4 núcleos físicos (o efeito de granularidade fica
          mais visível com 8+)
RAM:      mínimo 2 GB disponíveis
Tempo:    ~8–12 min de execução do benchmark completo + 20 min de análise
```

### Previsão analítica antes de medir

Antes de rodar, registre o que o experimento **deveria** mostrar, para poder confrontar o resultado contra uma expectativa e não contra "qualquer número parece plausível":

- Com `threshold` muito pequeno (ex.: 1–10 elementos), o tempo médio deve ficar **acima** do tempo sequencial equivalente — o overhead de criar e gerenciar milhares a milhões de objetos `SumTask` deve dominar sobre o trabalho de cada folha.
- Com `threshold` numa faixa intermediária, o tempo deve se aproximar do piso teórico de Amdahl para essa carga: como o trabalho por elemento aqui é artificialmente pesado (função `costlyTransform`, ver Listing 2.5.2-1) e a fração sequencial do algoritmo é mínima, o speedup esperado, em **ordem de grandeza**, deve se aproximar de `nCPU` — diferente do platô por banda de memória que uma soma pura de array produziria.
- Com `threshold` muito grande (próximo do tamanho total do array), poucas tarefas-folha existem — possivelmente menos que `nCPU` — e parte dos núcleos fica sem trabalho para roubar; o tempo deve voltar a subir em relação ao ponto ótimo.

> **Medido:** os números exatos são os que **você** vai obter no seu hardware — rotulados aqui apenas como ordem de grandeza esperada. O que importa validar é a **forma da curva** (alto → baixo → alto conforme o threshold cresce), não um valor absoluto específico.

### Listing 2.5.2-1 — `WorkStealingBenchmark.java`

```java
package lab;

import org.openjdk.jmh.annotations.*;
import java.util.Random;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MILLISECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(2)
public class WorkStealingBenchmark {

    // Array modesto de propósito: o custo por elemento é artificialmente
    // pesado (costlyTransform), então o tempo total é dominado por CPU,
    // não por tráfego de memória — ao contrário de uma soma pura de
    // 50M longs, que satura banda de memória antes de saturar núcleos.
    static final int SIZE = 2_000_000;

    @Param({"10", "100", "1000", "10000", "100000"})
    public int threshold;

    long[] data;
    ForkJoinPool pool;

    @Setup(Level.Trial)
    public void setup() {
        data = new long[SIZE];
        Random rng = new Random(42);
        for (int i = 0; i < SIZE; i++) data[i] = rng.nextInt(1_000) + 1;
        pool = new ForkJoinPool(Runtime.getRuntime().availableProcessors());
    }

    @TearDown(Level.Trial)
    public void teardown() {
        pool.shutdown();
    }

    /** Custo artificial por elemento — CPU-bound de propósito, e não
     *  eliminável por dead-code elimination porque o resultado alimenta
     *  a soma que o benchmark retorna. */
    static long costlyTransform(long v) {
        double x = v;
        for (int i = 0; i < 50; i++) {
            x = Math.sqrt(x * x + 1.0);
        }
        return (long) x;
    }

    class SumTask extends RecursiveTask<Long> {
        final int from, to;

        SumTask(int from, int to) {
            this.from = from;
            this.to = to;
        }

        @Override
        protected Long compute() {
            if (to - from <= threshold) {
                long sum = 0;
                for (int i = from; i < to; i++) sum += costlyTransform(data[i]);
                return sum;
            }
            int mid = (from + to) / 2;
            SumTask left  = new SumTask(from, mid);
            SumTask right = new SumTask(mid, to);
            left.fork();
            long rightResult = right.compute();
            return left.join() + rightResult;
        }
    }

    @Benchmark
    public long parallelSum() {
        return pool.invoke(new SumTask(0, SIZE));
    }

    @Benchmark
    public long sequentialSum() {
        long sum = 0;
        for (int i = 0; i < SIZE; i++) sum += costlyTransform(data[i]);
        return sum;
    }
}
```

```bash
mvn clean package
java -jar target/benchmarks.jar WorkStealingBenchmark -rf json -rff results.json
```

O JMH reporta `parallelSum` e `sequentialSum` lado a lado, para cada valor de `threshold` — nenhuma medição manual de tempo é necessária, e o próprio JMH cuida de warmup, forks e iterações suficientes para reduzir ruído.

### Listing 2.5.2-2 — Verificação de corretude (`CorrectnessCheck.java`)

A verificação de corretude **não** entra dentro do benchmark JMH — misturar `assert` no caminho de medição adicionaria overhead e ruído à métrica. Ela é um programa separado, pequeno, que roda **uma vez** para confirmar que a paralelização produz o mesmo resultado que a versão sequencial, para qualquer `threshold`:

```java
package lab;

import java.util.Random;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;

public class CorrectnessCheck {

    static final int SIZE = 2_000_000;
    static long[] data;

    static long costlyTransform(long v) {
        double x = v;
        for (int i = 0; i < 50; i++) x = Math.sqrt(x * x + 1.0);
        return (long) x;
    }

    static class SumTask extends RecursiveTask<Long> {
        final int from, to, threshold;

        SumTask(int from, int to, int threshold) {
            this.from = from;
            this.to = to;
            this.threshold = threshold;
        }

        protected Long compute() {
            if (to - from <= threshold) {
                long sum = 0;
                for (int i = from; i < to; i++) sum += costlyTransform(data[i]);
                return sum;
            }
            int mid = (from + to) / 2;
            SumTask left = new SumTask(from, mid, threshold);
            SumTask right = new SumTask(mid, to, threshold);
            left.fork();
            long rightResult = right.compute();
            return left.join() + rightResult;
        }
    }

    public static void main(String[] args) throws Exception {
        data = new long[SIZE];
        Random rng = new Random(42);
        for (int i = 0; i < SIZE; i++) data[i] = rng.nextInt(1_000) + 1;

        long sequential = 0;
        for (long v : data) sequential += costlyTransform(v);

        int[] thresholds = {10, 100, 1_000, 10_000, 100_000};
        try (var closeable = new AutoCloseable() { public void close() {} }) {
            ForkJoinPool pool = new ForkJoinPool(Runtime.getRuntime().availableProcessors());
            for (int threshold : thresholds) {
                long parallel = pool.invoke(new SumTask(0, SIZE, threshold));
                assert parallel == sequential :
                    "Resultado incorreto para threshold=" + threshold
                    + " (esperado " + sequential + ", obtido " + parallel + ")";
                System.out.println("threshold=" + threshold + " OK (steals=" + pool.getStealCount() + ")");
            }
            pool.shutdown();
        }
        System.out.println("Todas as verificações passaram.");
    }
}
```

```bash
javac -d out CorrectnessCheck.java
# -ea é OBRIGATÓRIO: sem ela, a JVM ignora todo 'assert' silenciosamente
# e o programa "passa" mesmo que o resultado esteja errado.
java -ea -cp out lab.CorrectnessCheck
```

> **Armadilha:** assertions Java são **desabilitadas por padrão** em tempo de execução. Um `assert` sem `-ea` na linha de comando não lança `AssertionError` nunca, independentemente do que a condição avalie — o bytecode do `assert` existe, mas o guard que o ativa fica desligado. Um laboratório de corretude que não instrui explicitamente `-ea` na execução está, na prática, sem verificação de corretude nenhuma, embora o código "pareça" ter uma.

### Critério de sucesso

- [ ] `mvn clean package` compila sem erros contra JMH 1.37+.
- [ ] O relatório do JMH mostra `parallelSum` mais lento que `sequentialSum` para `threshold=10`, e mais rápido para thresholds intermediários — confirmando a forma de curva prevista.
- [ ] O ganho de `parallelSum` sobre `sequentialSum`, no melhor threshold medido, fica em uma ordem de grandeza compatível com o número de núcleos do seu hardware — e não travado bem abaixo disso como aconteceria com um workload memory-bound.
- [ ] `CorrectnessCheck` executado com `-ea` imprime "Todas as verificações passaram" para todos os thresholds testados.
- [ ] Executar `CorrectnessCheck` **sem** `-ea` e observar que nenhum erro apareceria mesmo introduzindo deliberadamente um bug de agregação (ex.: trocar `+` por `-` na combinação) — isso demonstra concretamente por que a flag é obrigatória, não apenas recomendada.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.** Os números são ilustrativos da forma do problema, não medições colhidas.

### Caso 1 — Streams paralelas travadas em produção

**Sintoma.** Uma equipe de analytics usava `parallelStream()` extensivamente em código de agregação de relatórios. Em produção, o serviço parou de responder sob determinado tipo de requisição.

**Diagnóstico.** Um thread dump (via `jcmd <pid> Thread.dump_to_file`, não `jstack`, seguindo o Módulo 1.5.2) mostrou as threads `ForkJoinPool.commonPool-worker-N` em `WAITING`, todas no mesmo frame — uma chamada de rede síncrona a um serviço de enriquecimento de dados, feita dentro do `parallelStream()`.

**Causa raiz.** `parallelStream()` usa `ForkJoinPool.commonPool()` por padrão. Como a chamada de rede bloqueava sem passar por `ManagedBlocker`, o pool não tinha como saber que aqueles workers estavam indisponíveis — e, sem esse sinal, não compensou criando threads extras. Com o `parallelism` do commonPool inteiro ocupado em I/O bloqueante não sinalizado, **qualquer outro código da JVM** que dependesse do commonPool (outras streams paralelas, `CompletableFuture` sem executor explícito) entrou em starvation ao mesmo tempo — não apenas o código de analytics.

**Correção.** Isolar a chamada de rede em um `ExecutorService` dedicado, dimensionado por Little's Law (Módulo 1.5.2) sobre a latência real do serviço de enriquecimento, e recompor o pipeline com `CompletableFuture` explícito em vez de `parallelStream()` para essa etapa específica.

**Lição metodológica.** O commonPool é um recurso compartilhado por toda a JVM — bibliotecas de terceiros, o próprio runtime de streams, e qualquer `CompletableFuture` sem executor explícito. Poluir esse pool com I/O bloqueante não sinalizado não é um problema isolado do código que fez isso; é um problema para **todo mundo** que compartilha o processo.

### Caso 2 — Fork/join mais lento que sequencial

**Sintoma.** Uma equipe paralelizou uma rotina de ordenação de listas pequenas (dezenas a centenas de elementos, chamada com alta frequência) usando `ForkJoinPool`. Para listas de 100 elementos, a versão paralela era 3× **mais lenta** que a sequencial.

**Diagnóstico.** `pool.getStealCount()` mostrava um número de furtos desproporcional ao tamanho do problema, e o profiler em modo CPU mostrava tempo relevante dentro da alocação de objetos `ForkJoinTask` e da mecânica de `push`/`pop`, não dentro da comparação/troca de elementos da ordenação em si.

**Causa raiz.** O `threshold` de divisão estava em torno de 2 elementos — cada `fork()` criava uma subtarefa para praticamente nenhum trabalho útil, e o overhead de criar, publicar e potencialmente furtar um objeto `ForkJoinTask` dominava sobre o trabalho real de comparar e trocar dois ou três elementos.

**Correção.** Ajustar o threshold para cerca de 1.000 elementos — abaixo disso, a rotina roda sequencialmente dentro da própria tarefa-folha. Para listas de 1 milhão de elementos, o resultado passou de mais lento que sequencial para um ganho da ordem de 4× em relação à versão inteiramente sequencial.

**Lição metodológica.** Paralelizar sem calibrar o threshold pela Seção 6 deste módulo transforma o overhead de gerenciamento de tarefas — não o trabalho em si — no componente dominante do tempo total. O ganho teórico de mais núcleos só existe quando o trabalho por tarefa-folha supera claramente esse overhead.

### Caso 3 — Agregação com resultado levemente errado, de forma intermitente

**Sintoma.** Um relatório financeiro batch, paralelizado com `ForkJoinPool` para acelerar o cálculo de totais por categoria, apresentava discrepâncias pequenas e intermitentes no total geral — alguns centavos de diferença, não sempre, não reprodutível de forma consistente entre execuções.

**Diagnóstico.** O código original acumulava o total em um campo `static long totalAcumulado`, incrementado dentro do `compute()` de cada tarefa-folha, com a expectativa (nunca verificada explicitamente) de que "está tudo no mesmo pool, então deve estar sincronizado". Revisão do código, à luz da garantia de happens-before da Seção 4, expôs o problema: tarefas-folha irmãs, executando concorrentemente em workers diferentes, incrementavam o mesmo campo sem qualquer sincronização entre si — uma corrida de dados clássica (`total += x` não é atômico), mascarada a maior parte do tempo pela baixa probabilidade de colisão exata entre incrementos concorrentes em um campo `long`.

**Causa raiz.** A garantia de happens-before de `fork()`/`join()` cobre apenas a relação entre quem cria a tarefa e a tarefa, e entre a tarefa e quem a espera — nunca entre duas tarefas irmãs que não têm uma relação direta de `join()` entre si. Sem essa aresta, incrementos concorrentes ao mesmo campo mutável não têm nenhuma ordenação garantida, e o compilador/hardware são livres para produzir qualquer entrelaçamento, incluindo perda de atualização.

**Correção.** Cada `RecursiveTask` passou a **retornar** seu subtotal, combinado explicitamente no `compute()` do pai (`return left.join() + rightResult;`), eliminando o estado compartilhado mutável por completo. A combinação ocorre exatamente no ponto em que a garantia de happens-before do `join()` se aplica.

**Lição metodológica.** "Está no mesmo pool" não é sincronização. A única garantia de ordenação que `ForkJoinPool` oferece entre tarefas é a de `fork()`/`join()` sobre a mesma tarefa — nunca entre tarefas irmãs. Projetar tarefas para **retornar** valores em vez de escrever em estado compartilhado não é estilo, é a forma de permanecer dentro da garantia que o framework realmente oferece.

---

## 9. Anti-patterns

### 1. Bloquear no `ForkJoinPool` sem `ManagedBlocker`

```java
// ERRADO: bloqueia um worker indefinidamente, sem avisar o pool
pool.submit(() -> {
    String response = httpClient.get(url).join();  // bloqueia!
    return process(response);
});
// Sintoma: paralelismo efetivo cai silenciosamente; sob carga
// suficiente, starvation de todo o pool (Caso 1, Seção 8)
```

Fix: `ForkJoinPool.ManagedBlocker`, ou isolar a chamada em um pool dedicado (Seção 6).

### 2. Usar o commonPool para trabalho longo ou bloqueante

```java
// ERRADO: polui o pool compartilhado de toda a JVM
CompletableFuture.supplyAsync(() -> {
    Thread.sleep(30_000);   // trabalho longo/bloqueante!
    return result;
});
// Afeta TODOS que usam o commonPool: streams paralelas, outras CFs,
// qualquer biblioteca de terceiros que dependa dele por padrão
```

Fix: pool dedicado, isolado, sempre que a tarefa não for CPU-bound e curta.

### 3. Fork sem join (fire-and-forget em `RecursiveTask`)

```java
// ERRADO: uma tarefa nunca "join'd" pode ser abandonada silenciosamente
class LeakyTask extends RecursiveTask<Void> {
    protected Void compute() {
        new OtherTask().fork();   // fork sem join correspondente
        return null;
    }
}
```

Fix: sempre dar `join()`, ou usar `RecursiveAction`/`invoke()` quando o resultado não importa mas a conclusão precisa ser garantida antes de seguir.

### 4. Granularidade muito fina

```java
// ERRADO: fork para cada elemento de um array
for (int i = 0; i < array.length; i++) {
    new ProcessElement(array[i]).fork();   // milhões de tarefas!
}
// Overhead de criação/gerenciamento de tarefa supera o trabalho útil
```

Fix: divisão por threshold, calibrada por tempo de trabalho por elemento (Seção 6), validada com JMH (Seção 7) — não copiada de outro workload.

### 5. Compartilhar estado mutável entre tarefas irmãs

```java
// ERRADO: corrida de dados — não há happens-before entre irmãs
class AccumulatorTask extends RecursiveAction {
    static long total = 0;      // compartilhado, sem sincronização

    protected void compute() {
        total += processChunk(); // corrida com qualquer tarefa irmã concorrente
    }
}
```

Fix: `RecursiveTask` que **retorna** o subtotal, combinado explicitamente no `compute()` do pai — dentro da garantia de happens-before de `join()` (Seção 4, Caso 3 da Seção 8).

### 6. Generalizar o `maximumPoolSize` do commonPool como teto universal

```java
// ERRADO: presumir que 256 é "o" limite de qualquer ForkJoinPool
// e dimensionar um pool dedicado copiando esse número sem análise
ForkJoinPool dedicado = new ForkJoinPool(64, factory, null, false,
        0, 256, 0, null, 0L, TimeUnit.MILLISECONDS);  // "porque é o default"
```

256 é o default de **spares do commonPool**, não um teto arquitetural. O teto real de qualquer instância é `MAX_CAP = 32.767`. Dimensione `maximumPoolSize` de um pool dedicado a partir do perfil de bloqueio real da sua carga (Seção 6), não por imitação do commonPool.

### 7. Medir desempenho com `System.nanoTime()` em loop, sem warmup

```java
// ERRADO: sem warmup de JIT, sem isolamento de ruído de GC/SO,
// sem múltiplos forks de JVM — número não confiável para decisão
long t0 = System.nanoTime();
long result = pool.invoke(new SumTask(0, SIZE, threshold));
long elapsed = System.nanoTime() - t0;
System.out.println(elapsed / 1e6 + " ms");
```

Esse é o padrão que o laboratório original deste módulo usava, e é o Anti-pattern #4 da Camada 10 do curso: benchmarking ad-hoc esconde efeitos de tiered compilation (Módulo 2.4.1), dead-code elimination, e ruído de sistema que poucas iterações não conseguem separar de sinal real. Fix: JMH, com `@Warmup`/`@Measurement`/`@Fork` (Seção 7).

---

## 10. Checklist Operacional

### Antes de ir para produção

- [ ] O `threshold` de divisão foi calibrado com JMH sobre o custo real por elemento do seu workload — não copiado de outro projeto ou deste módulo?
- [ ] Nenhuma chamada bloqueante de I/O acontece dentro de tarefas de um `ForkJoinPool` sem passar por `ManagedBlocker` ou estar isolada em um pool dedicado?
- [ ] Se o `commonPool()` é usado (via `parallelStream()`/`CompletableFuture` sem executor explícito): nenhuma etapa bloqueante ou de longa duração roda nele?
- [ ] `maximumPoolSize`, se configurado para um pool dedicado, foi dimensionado a partir do perfil real de bloqueio da carga — e não copiado do default do commonPool (256) nem do teto arquitetural (`MAX_CAP`) sem análise?
- [ ] Toda combinação de resultados entre tarefas usa o valor de retorno de `RecursiveTask` via `join()` — nenhum estado mutável compartilhado é escrito por tarefas irmãs sem uma relação de `join()` entre elas?
- [ ] Toda tarefa criada com `fork()` tem um `join()` correspondente, ou é explicitamente `RecursiveAction` com ciclo de vida garantido por `invoke()`?
- [ ] Métricas (`getStealCount`, `getActiveThreadCount`, etc.) estão instrumentadas como chamadas de método direto — sem depender de um `ThreadPoolMXBean` inexistente?

### Durante o incidente

- [ ] Thread dump coletado com `jcmd <pid> Thread.dump_to_file` e verificado se workers do `ForkJoinPool` estão em `RUNNABLE` (trabalhando/varrendo) ou `WAITING`/`BLOCKED` (parados)?
- [ ] `pool.getStealCount()`, `getActiveThreadCount()` e `getQueuedTaskCount()` comparados com um baseline saudável, antes de suspeitar de granularidade?
- [ ] JFR coletado com o threshold de `jdk.ThreadPark` reduzido, se a suspeita for espera/contenção de granularidade fina?
- [ ] async-profiler em modo **wall** executado, e a proporção entre tempo de varredura (`scan`/`runWorker`) e tempo de execução real (`doExec`) verificada?
- [ ] Se o commonPool está envolvido: confirmado se algum outro subsistema da aplicação (streams, `CompletableFuture` implícito) está competindo pelo mesmo pool?
- [ ] Descartada, especificamente, a hipótese de corrida de dados entre tarefas irmãs sem relação de `join()`, antes de atribuir um resultado incorreto a "bug esporádico"?

---

## 11. Deep Dive

### `ForkJoinPool` e o scheduler de Virtual Threads

O scheduler de Virtual Threads (JEP 444, final desde o JDK 21) **é**, ele mesmo, um `ForkJoinPool` — uma instância dedicada, criada internamente pela JVM, que **nunca** é a mesma referência do `commonPool()`. Duas escolhas de projeto conectam diretamente com a mecânica deste módulo:

**Tabela 2.5.2-8 — O `ForkJoinPool` do scheduler de VTs, à luz deste módulo**

| Mecânica deste módulo | Como se aplica ao scheduler de Virtual Threads |
|---|---|
| Deque por worker (Seção 2/4), varredura pseudoaleatória de furto | As continuations de virtual threads prontas para rodar são distribuídas entre as carrier threads exatamente pelo mesmo algoritmo de work-stealing descrito na Seção 4 — não há mecanismo separado |
| `asyncMode` (Seção 4, Tabela 2.5.2-5) | O scheduler de VTs roda com `asyncMode = true` (FIFO local): não existe relação de `fork()`/`join()` recursivo entre continuations — cada retomada é uma submissão independente, e FIFO evita que uma VT reagendada há muito tempo espere indefinidamente atrás de submissões mais novas |
| Compensação via `ManagedBlocker` (Seção 6) | Quando uma virtual thread **pina** (não consegue desmontar da carrier — ver Módulo 1.5.2 e, em profundidade, Módulo 2.5.3), o runtime aciona **o mesmo protocolo interno de compensação** que `ForkJoinPool.ManagedBlocker` expõe publicamente para pools de aplicação — criando ou ativando carriers extras para preservar o paralelismo efetivo, até o teto configurado por `jdk.virtualThreadScheduler.maxPoolSize` |
| `maximumPoolSize`/`MAX_CAP` (Seção 4) | `jdk.virtualThreadScheduler.maxPoolSize` é, conceitualmente, o mesmo tipo de teto de compensação discutido na Seção 4 — só que aplicado ao scheduler de VTs em vez de a um pool de aplicação, e com seu próprio default (256), não o `MAX_CAP` arquitetural |

> **Insight:** isso não é uma analogia — é o mesmo código de compensação sendo reaproveitado. O JDK não inventou um mecanismo novo para lidar com pinning de virtual threads: ele aplicou, internamente e automaticamente, o protocolo que já existia para permitir que tarefas de um `ForkJoinPool` comum bloqueassem sem destruir o paralelismo do pool. Entender `ManagedBlocker` e compensação neste módulo é, portanto, pré-requisito direto para entender por que um serviço com pinning residual em virtual threads acaba criando threads de plataforma extras "do nada" — assunto aprofundado, com o modelo quantitativo de compensação e o algoritmo de freeze/thaw, no **Módulo 2.5.3 — Virtual Threads Profundo**.

### `helpComplete` e `CountedCompleter`: a forma mais precisa de "ajuda"

A Seção 4 descreveu o mecanismo de ajuda de `join()` em termos gerais (`helpJoin`, que busca trabalho útil do pool enquanto uma tarefa aguardada não está pronta). Existe uma forma mais estruturada desse mecanismo quando o padrão de tarefa não é uma árvore clássica de `RecursiveTask`, mas um `CountedCompleter` — uma variante de `ForkJoinTask` desenhada para propagar conclusão **pela árvore de tarefas**, decrementando um contador em cada nível, em vez de depender de retorno de valor via `join()`. Para esse padrão, o mecanismo de ajuda interno (`helpComplete`) pode direcionar a busca por trabalho especificamente para tarefas **descendentes do mesmo `CountedCompleter`**, priorizando ajudar a árvore específica que está sendo aguardada a progredir, em vez de pegar qualquer trabalho genérico do pool. `CountedCompleter` é mais avançado e menos comum em código de aplicação do que `RecursiveTask`/`RecursiveAction`; vale saber que existe porque explica por que a "ajuda" em `join()` pode, em certos padrões de tarefa, ser mais direcionada do que "qualquer tarefa do pool".

### Ajustando o commonPool sem recompilar

O `commonPool()` é configurável inteiramente por propriedades de sistema, sem precisar de código para trocar a instância:

**Tabela 2.5.2-9 — Propriedades do commonPool**

| Propriedade | Controla | Default |
|---|---|---|
| `java.util.concurrent.ForkJoinPool.common.parallelism` | Paralelismo-alvo do commonPool | `availableProcessors() - 1` (mínimo 1) |
| `java.util.concurrent.ForkJoinPool.common.threadFactory` | Factory de threads do commonPool | `ForkJoinPool.defaultForkJoinWorkerThreadFactory` |
| `java.util.concurrent.ForkJoinPool.common.exceptionHandler` | Handler de exceções não capturadas | `null` |
| `java.util.concurrent.ForkJoinPool.common.maximumSpares` | Teto de threads extras de compensação além do `parallelism` | 256 |

> **Armadilha:** ajustar `common.maximumSpares` para um valor alto "para dar mais margem" sem entender por que a compensação está sendo acionada é o mesmo erro do Anti-pattern 6 — trata o sintoma (compensação saturando) sem investigar a causa (o que está bloqueando sem `ManagedBlocker`, e por quê).

---

## 12. Exercícios

### Básico

**B1.** Explique, em uma frase cada, por que o dono de uma `WorkQueue` acessa o **topo** e um ladrão acessa a **base** — e o que aconteceria com a localidade de cache se fosse o contrário.

**B2.** Um colega descreve o algoritmo de furto como "a thread ociosa rouba da fila da thread vizinha, em ordem". O que está errado nessa descrição, e qual é o mecanismo real?

**B3.** O que há de errado neste trecho, e qual é o sintoma esperado em produção?

```java
CompletableFuture.supplyAsync(() -> {
    Thread.sleep(30_000);
    return heavyComputation();
});
```

### Intermediário

**I1.** Um `pool.toString()` mostra `steals = 12` para uma execução que criou 500.000 tarefas-folha via divisão recursiva balanceada em um pool de 16 threads. Isso é motivo de preocupação? Justifique usando o resultado de Blumofe-Leiserson da Seção 3.

**I2.** Reescreva o código abaixo para eliminar a corrida de dados, preservando o resultado da agregação:

```java
class Aggregator extends RecursiveAction {
    static long total = 0;
    final int from, to;
    Aggregator(int from, int to) { this.from = from; this.to = to; }
    protected void compute() {
        if (to - from <= 1000) {
            for (int i = from; i < to; i++) total += process(i);
        } else {
            int mid = (from + to) / 2;
            var left = new Aggregator(from, mid);
            var right = new Aggregator(mid, to);
            left.fork();
            right.fork();
            left.join();
            right.join();
        }
    }
}
```

**I3.** Um pool dedicado é criado com `new ForkJoinPool(32, factory, null, false, 0, 256, 0, null, 0L, TimeUnit.MILLISECONDS)`, copiando o "256" do commonPool sem análise. Que pergunta da Seção 6 essa escolha pulou, e o que poderia acontecer se o perfil real de bloqueio da carga precisasse de mais de 256 threads de compensação?

### Avançado

**A1.** Usando o Listing 2.5.2-1 como base, projete um segundo `@Benchmark` que meça o efeito de usar `left.fork(); right.fork(); left.join(); right.join();` em vez do padrão `left.fork(); right.compute(); left.join();`. Antes de rodar, registre a previsão analítica: qual dos dois deveria ser mais lento, e por quê, em termos do que a Seção 6 explica sobre desperdiçar a thread atual.

**A2.** Explique por que a garantia de happens-before de `ForkJoinTask` (Seção 4) é suficiente para tornar seguro o padrão `left.fork(); rightResult = right.compute(); return left.join() + rightResult;`, mas **não** seria suficiente, sem nenhuma outra sincronização, para duas tarefas-folha que leem e escrevem posições adjacentes do **mesmo array** compartilhado sem particionamento disjunto.

**A3.** Um serviço usa `ForkJoinPool.commonPool()` via `parallelStream()` para uma etapa de transformação de dados, e mais adiante no mesmo request handler, um `CompletableFuture.supplyAsync()` sem executor explícito para uma chamada de rede. Explique por que essas duas escolhas compartilham o mesmo recurso, o risco concreto disso, e como você comprovaria — sem adivinhar — se esse compartilhamento está causando contenção em produção.

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1:** O dono trabalha no topo porque é onde as tarefas **mais recentemente criadas** ficam — ainda "quentes" em cache de dados/instruções, e processá-las primeiro (LIFO) aproveita essa localidade. Um ladrão pega pela base porque lá estão as tarefas **mais antigas** — em uma árvore de divisão balanceada, tendem a ser as maiores (foram criadas mais cedo na recursão, antes de dividir tanto), o que reduz a frequência necessária de furtos. Se fosse invertido — dono no fundo, ladrão no topo — o dono perderia a localidade de cache (processando sempre a tarefa mais antiga, "fria") e os ladrões roubariam as tarefas mais recentes e pequenas, aumentando a frequência de furto sem necessidade.

**B2:** Está errado presumir relação de vizinhança/ordem. O mecanismo real (Seção 3/4) é uma varredura pseudoaleatória cíclica sobre **todo** o array de `WorkQueue`s do pool — o ladrão sorteia um índice de partida e uma stride, e pode acabar roubando de qualquer fila com trabalho disponível, não necessariamente da "vizinha". A aleatoriedade é intencional: evita que múltiplos ladrões ociosos convirjam sobre a mesma vítima ao mesmo tempo.

**B3:** O `Thread.sleep(30_000)` é um bloqueio de 30 segundos dentro de uma tarefa submetida ao `commonPool()` por padrão (já que `supplyAsync` sem executor explícito usa o commonPool), sem `ManagedBlocker`. Sintoma esperado: aquele worker fica indisponível para qualquer outra tarefa do pool durante os 30 segundos, e — como o commonPool é compartilhado por toda a JVM — qualquer outro código que dependa dele (streams paralelas, outros `CompletableFuture`) perde capacidade de paralelismo proporcionalmente, sem nenhum sinal de erro explícito, apenas degradação de throughput.

**I1:** Não é motivo de preocupação automático — depende do que a Seção 3 prevê. O resultado de Blumofe-Leiserson diz que o número esperado de furtos é `O(P · T_∞)`, onde `T_∞` é o *span* (caminho crítico) da computação, não o número total de tarefas (`T_1`). Uma divisão recursiva balanceada de 500.000 folhas tem um span relativamente pequeno (proporcional a `log(500.000)` níveis de recursão) em comparação ao trabalho total — então um número baixo de furtos (12, distribuídos entre 16 workers) é **consistente** com boa distribuição de carga: significa que cada worker, na maior parte do tempo, encontrou trabalho suficiente na própria fila local sem precisar recorrer a furto. Um número de furtos muito **maior** que `O(P · T_∞)` esperado seria o sinal de alerta — indicaria desbalanceamento de carga real ou threshold pequeno demais gerando contenção excessiva na varredura.

**I2:** O problema é o mesmo do Caso 3 (Seção 8): `total += process(i)` em um campo `static` compartilhado, escrito por tarefas-folha irmãs sem relação de `join()` entre si — corrida de dados, sem garantia de happens-before. Reescrita eliminando o estado compartilhado, retornando o subtotal via `RecursiveTask`:

```java
class Aggregator extends RecursiveTask<Long> {
    final int from, to;
    Aggregator(int from, int to) { this.from = from; this.to = to; }
    protected Long compute() {
        if (to - from <= 1000) {
            long sum = 0;
            for (int i = from; i < to; i++) sum += process(i);
            return sum;
        }
        int mid = (from + to) / 2;
        var left = new Aggregator(from, mid);
        var right = new Aggregator(mid, to);
        left.fork();
        long rightResult = right.compute();
        return left.join() + rightResult;
    }
}
```

A combinação `left.join() + rightResult` ocorre exatamente no ponto em que a garantia de happens-before de `join()` se aplica — eliminando a necessidade de qualquer sincronização adicional.

**I3:** A escolha pulou a pergunta da Seção 6: "qual é o perfil real de bloqueio desta carga, e quantas threads de compensação isso efetivamente demanda?". Copiar "256" do commonPool não responde essa pergunta — apenas reproduz um número que foi calibrado (pelos autores do JDK) para o perfil de uso **genérico** do commonPool, não para esta carga específica. Se o perfil real de bloqueio da carga precisasse de mais de 256 threads de compensação simultâneas, o pool saturaria em 256 (o teto configurado, abaixo do arquitetural `MAX_CAP`), e o comportamento regrediria ao de um pool de tamanho fixo em 256 — com todo o custo de memória de stacks reais, e sem nenhum erro explícito avisando que o teto foi alcançado, apenas throughput mais baixo que o esperado.

**A1:** Previsão: `left.fork(); right.fork(); left.join(); right.join();` deve ser **mais lento** (ou, no mínimo, não mais rápido) que o padrão recomendado. Razão: no padrão com dois `fork()`, a thread atual não executa `right` diretamente — ela depende inteiramente do mecanismo de ajuda (Seção 4) para não ficar ociosa entre os dois `join()`, e paga o overhead de gerenciar duas tarefas assíncronas em vez de uma. No padrão recomendado, a thread atual executa `right.compute()` localmente, sem overhead de fork/join para essa metade — só a metade `left` de fato depende do pool. Ao rodar o benchmark, se o resultado contradisser essa previsão (dois-forks mais rápido), a explicação mais provável é que o custo do `compute()` local de `right` esteja artificialmente mascarado por algum efeito de JIT ou que o `threshold` esteja grande demais para o padrão de dois-forks compensar via furto eficiente — investigue antes de aceitar o número.

**A2:** No padrão `left.fork(); rightResult = right.compute(); return left.join() + rightResult;`, a leitura de `rightResult` e do resultado de `left.join()` ocorre **depois** de ambas as computações terem, de fato, terminado — `right.compute()` roda sequencialmente na própria thread (sem necessidade de happens-before adicional, já que é a mesma thread), e `left.join()` estabelece a aresta de happens-before entre a execução da tarefa `left` (rodando em outra thread, possivelmente) e o ponto após o `join()`. Não há leitura de dado mutável compartilhado sem uma dessas duas relações cobrindo o acesso.

Já para duas tarefas-folha lendo/escrevendo **posições adjacentes do mesmo array compartilhado**, sem particionamento disjunto (ex.: ambas escrevendo em `array[i]` e `array[i+1]` onde os ranges se sobrepõem por erro de cálculo de `mid`), a garantia de happens-before de `fork()`/`join()` não ajuda: ela cobre a relação entre criador/tarefa e tarefa/quem-espera, não entre duas tarefas irmãs escrevendo concorrentemente na mesma estrutura de dados. Se os ranges realmente se sobrepõem, há uma corrida de dados sobre os elementos sobrepostos, independentemente de estarem "dentro do mesmo `ForkJoinPool`" — a correção correta é garantir partição estritamente disjunta (o erro clássico é um cálculo de `mid` incorreto que faz `left` e `right` compartilharem um índice de fronteira).

**A3:** As duas escolhas compartilham o `ForkJoinPool.commonPool()`: `parallelStream()` o usa por padrão, e `CompletableFuture.supplyAsync()` sem executor explícito também usa o commonPool por padrão. O risco concreto (Caso 1, Seção 8): se a chamada de rede do `CompletableFuture` bloquear sem `ManagedBlocker`, ela consome workers do mesmo pool que a etapa de `parallelStream()` depende — sob carga concorrente de múltiplos requests, as duas etapas competem pelo mesmo paralelismo finito, e uma etapa lenta em uma pode degradar a outra sem nenhuma relação de código direta entre elas.

Para comprovar sem adivinhar: instrumentar `ForkJoinPool.commonPool().getActiveThreadCount()` e `getQueuedSubmissionCount()` ao longo do tempo, correlacionando picos com o volume de chamadas de rede; ou, mais diretamente, medir a latência da etapa de `parallelStream()` isoladamente (com a chamada de rede temporariamente desligada ou movida para um pool separado, em um ambiente de teste) e comparar com a latência em produção sob carga real — uma diferença significativa, atribuível ao horário de picos da chamada de rede, é evidência de contenção pelo pool compartilhado.

</details>

---

## 13. Resumo Executivo

- **`ForkJoinPool` resolve o gargalo estrutural do `ThreadPoolExecutor` de fila única** dando a cada worker sua própria `WorkQueue` (deque). O dono acessa o topo (LIFO, sem CAS no caminho comum); um ladrão acessa a base (aproximadamente FIFO) só quando ocioso.
- **O furto é por varredura pseudoaleatória cíclica sobre todas as filas do pool** — não por adjacência ou "vizinhança" entre workers. Essa aleatoriedade evita convergência de múltiplos ladrões sobre a mesma vítima.
- **A garantia formal do algoritmo (Blumofe & Leiserson, 1999) é `T_P ≤ T_1/P + O(T_∞)`**, com número esperado de furtos `O(P · T_∞)` — a base teórica de por que work-stealing randomizado escala bem com baixo overhead de comunicação.
- **O mecanismo de ajuda em `join()` é `helpJoin`/`helpComplete` — não existe `helpStealer()`.** A thread que espera por `join()` procura trabalho útil do pool em vez de bloquear ingenuamente, o que evita o tipo de deadlock por exaustão de pool comum em `ThreadPoolExecutor` de tamanho fixo.
- **As métricas do `ForkJoinPool` (`getStealCount`, `getActiveThreadCount`, etc.) são métodos de instância comuns** — não há `ThreadPoolMXBean` nem qualquer exposição via JMX nativa para este tipo.
- **256 é o default de spares do `commonPool()` (`common.maximumSpares`), não um teto universal.** O teto arquitetural de qualquer `ForkJoinPool` é `MAX_CAP = 32.767`; pools dedicados são dimensionáveis por esse valor via o construtor de 9 parâmetros (Java 9+).
- **A fórmula de sizing I/O-bound e a exigência de `ManagedBlocker` não se contradizem: são meta e mecanismo.** A fórmula diz até quanto dimensionar; `ManagedBlocker` é o único jeito seguro de o pool efetivamente sustentar esse número quando parte do tempo é bloqueio real.
- **A garantia de happens-before de `ForkJoinTask` cobre apenas fork→tarefa e tarefa→join** — nunca entre tarefas irmãs sem relação direta entre si. Estado mutável compartilhado entre tarefas concorrentes continua sendo corrida de dados, mesmo dentro do mesmo pool.
- **O scheduler de Virtual Threads é, ele mesmo, um `ForkJoinPool` dedicado**, com `asyncMode=true` (FIFO) e compensação que reaproveita o protocolo de `ManagedBlocker` — aprofundado no Módulo 2.5.3.
- **Granularidade de tarefa se calibra por tempo de trabalho por elemento, não por contagem fixa** — e só é mensurável de forma confiável com JMH, nunca com `System.nanoTime()` em loop.
- **Um workload memory-bandwidth-bound (soma pura de array grande) mascara o próprio fenômeno de work-stealing.** O laboratório deste módulo usa custo artificial por elemento precisamente para manter a carga CPU-bound e revelar o efeito de granularidade, não o teto de banda de memória do hardware.
- **Assertions Java exigem `-ea` para ter efeito em tempo de execução.** Um laboratório de corretude sem essa flag na instrução de execução não verifica nada, mesmo parecendo verificar.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.5.3

Este módulo estabeleceu a estrutura de dados (`WorkQueue`, deque com topo/base), o algoritmo de furto (varredura pseudoaleatória cíclica), o mecanismo de ajuda em `join()` (`helpJoin`/`helpComplete`), a compensação via `ManagedBlocker`, e a garantia de happens-before de `fork()`/`join()` — e conectou tudo isso, na Seção 11, ao fato de que o scheduler de Virtual Threads **é** um `ForkJoinPool` dedicado.

O **Módulo 2.5.3 — Virtual Threads Profundo** parte exatamente desse ponto: em vez de tratar mount/unmount como uma caixa-preta (como o Módulo 1.5.2 fez, no nível de Foundations), ele abre o algoritmo de *freeze*/*thaw* passo a passo, mostra onde e como o `StackChunk` vive no heap e como cada coletor o trata, e usa o modelo de compensação que este módulo introduziu para explicar quantitativamente por que pinning residual sob alta concorrência pode devolver, silenciosamente, o mesmo custo de memória de threads de plataforma que a migração para virtual threads pretendia eliminar.

### O que você aprenderá

- O algoritmo de freeze passo a passo: por que um frame nativo na pilha interrompe a captura de continuation, e o que acontece com frames C2 não seguros para congelar.
- Um modelo quantitativo de compensação (`carriers_necessárias ≈ p / (1 − f)`) que aplica, numericamente, o mesmo protocolo de `ManagedBlocker` deste módulo ao scheduler de Virtual Threads.
- A diferença precisa entre pinning, starvation e compensação de carriers — três efeitos que parecem iguais no sintoma e exigem diagnósticos diferentes.
- Como instrumentar pinning em produção via `RecordingStream` do JFR, e por que contar sucesso de tarefa nunca é evidência de ausência de pinning.

### Evolução de conhecimento

**Tabela 2.5.2-10 — Do work-stealing genérico ao scheduler de Virtual Threads**

| Conceito em 2.5.2 | Como evolui em 2.5.3 |
|---|---|
| `WorkQueue`, furto por varredura pseudoaleatória | Mesma estrutura, aplicada à distribuição de continuations entre carriers |
| `ManagedBlocker` e compensação | Modelo quantitativo de compensação sob pinning residual, com `maxPoolSize` do scheduler de VTs |
| `asyncMode` (LIFO vs. FIFO) | Por que o scheduler de VTs usa FIFO — não há relação de fork/join entre continuations |
| Happens-before de `fork()`/`join()` | Continuations e o `StackChunk`: o que o GC vê, por coletor |
| Métricas de instância (`getStealCount`, etc.) | Evento JFR `jdk.VirtualThreadPinned` via `RecordingStream`, com o mesmo cuidado de threshold |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Blumofe, R. D., & Leiserson, C. E. (1999). *Scheduling Multithreaded Computations by Work Stealing*. Journal of the ACM, 46(5). | Paper | A garantia formal `T_P ≤ T_1/P + O(T_∞)` citada na Seção 3 — a base teórica do algoritmo que o `ForkJoinPool` implementa. |
| Chase, D., & Lev, Y. (2005). *Dynamic Circular Work-Stealing Deque*. SPAA '05. | Paper | O desenho de deque circular lock-free que fundamenta a estrutura de `WorkQueue` usada pelo `ForkJoinPool`. |
| Doug Lea (2000). *A Java Fork/Join Framework*. ACM Java Grande Conference. | Paper | O desenho original do framework no contexto de Java, pelo próprio autor da implementação em `java.util.concurrent`. |
| [`ForkJoinPool.java` — OpenJDK source](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java) | Código | Fonte primária para `WorkQueue`, o algoritmo de varredura, `helpJoin`/`helpComplete`, e a constante `MAX_CAP` — sem intermediários. |
| Javadoc de `java.util.concurrent.ForkJoinTask` — seção "Memory consistency effects" | Documentação | A garantia formal de happens-before de `fork()`/`join()` usada na Seção 4 e no Caso 3 da Seção 8. |
| Javadoc de `java.util.concurrent.ForkJoinPool.ManagedBlocker` | Documentação | A interface e o protocolo de compensação usados na Seção 6, e reaproveitados pelo scheduler de Virtual Threads (Seção 11). |
| Módulo 1.5.2 — Threads, Thread Pools e Virtual Threads | Módulo do curso | Pré-requisito direto: dimensionamento de pool por Little's Law/Goetz, e o modelo mental de mount/unmount que a Seção 11 deste módulo conecta ao `ForkJoinPool`. |
| Módulo 2.5.1 — Lock Inflation | Módulo do curso | Pré-requisito direto: o contraste de contenção (fila única com lock vs. deque por worker) da Seção 2/3 se apoia no vocabulário de contenção desse módulo. |
| Módulo 2.5.3 — Virtual Threads Profundo | Módulo do curso | Continuação direta: aprofunda freeze/thaw, `StackChunk` e o modelo quantitativo de compensação que a Seção 11 deste módulo introduz conceitualmente. |

---

## Changelog da Reescrita

Lista do que mudou nesta reescrita, por quê, e a severidade original do achado (classificação da Camada 12 do meta-prompt: Bloqueante / Importante / Refinamento).

- **[Bloqueante]** Método interno `helpStealer()` citado na Seção 3.3 original não existe no código-fonte do `ForkJoinPool`. Corrigido para o mecanismo real, `helpJoin`/`helpComplete`, com explicação de que a thread em espera busca trabalho útil do pool em vez de bloquear — reescrito na Seção 4 ("`fork()` e `join()`: o que acontece de verdade").
- **[Bloqueante]** "ForkJoinPool expõe via `ThreadPoolMXBean`" (Seção 4 original) — essa classe/mecanismo não existe para este propósito. Corrigido: as métricas (`getStealCount`, `getActiveThreadCount`, etc.) são métodos de instância comuns, chamáveis diretamente, sem JMX — reescrito na Seção 5 ("As métricas são métodos de instância — não há `ThreadPoolMXBean` para isto").
- **[Bloqueante]** Descrição de work-stealing como "rouba de vizinhas" (Seção 1 e diagrama da Seção 2 originais) — o roubo real é por varredura pseudoaleatória cíclica sobre todas as filas do pool, sem relação de adjacência posicional. Corrigido na Seção 2, com derivação formal na Seção 3 e algoritmo passo a passo na Seção 4, incluindo diagrama redesenhado.
- **[Bloqueante]** `maximumPoolSize` apresentado com "default 256" generalizado para qualquer `ForkJoinPool` (Seção 3.6 original). Corrigido: 256 é o default de spares especificamente do `commonPool()` (propriedade `common.maximumSpares`); o teto arquitetural de qualquer instância é `MAX_CAP = 32.767`, com o construtor de 9 parâmetros (Java 9+) para configurar pools dedicados — Seção 4 e Anti-pattern 6 (Seção 9).
- **[Bloqueante]** Contradição interna entre a fórmula de sizing I/O-bound (Seção 3.2/6 original) e a recomendação de nunca bloquear sem `ManagedBlocker`. Resolvida explicitamente na Seção 6 ("Receita para I/O-bound — e a resolução da aparente contradição"): a fórmula define a meta de paralelismo efetivo; `ManagedBlocker` é o único mecanismo que permite ao pool efetivamente alcançá-la quando há bloqueio real.
- **[Bloqueante]** Ausência total da garantia de happens-before de `fork()`/`join()` (Javadoc de `ForkJoinTask`) — o módulo original não conectava a Seção 5 (Anti-pattern de estado compartilhado) a nenhum fundamento do JMM. Adicionada na Seção 4, com aplicação direta ao Anti-pattern 5 (Seção 9) e um caso dedicado (Caso 3, Seção 8) sobre corrupção silenciosa de agregação por corrida de dados entre tarefas irmãs.
- **[Bloqueante]** Nenhuma conexão entre `ForkJoinPool` e o scheduler de Virtual Threads, apesar de o scheduler ser, ele mesmo, um `ForkJoinPool` dedicado. Adicionado Deep Dive completo na Seção 11, conectando deque/furto, `asyncMode`, compensação via `ManagedBlocker` e o teto de threads ao scheduler de VTs, com referência direta ao Módulo 2.5.3 (que já assumia esse conhecimento como pré-requisito).
- **[Bloqueante]** Lab original usava benchmarking ad-hoc (`System.nanoTime()`, 3 iterações de warmup) sobre uma soma pura de array de 50M `long` — workload memory-bandwidth-bound que mascara o próprio fenômeno de work-stealing que o lab pretendia ensinar. Reescrito integralmente como benchmark JMH (`@State`, `@Fork`, `@Warmup`/`@Measurement`) sobre um workload CPU-bound com custo artificial por elemento (Listing 2.5.2-1, Seção 7).
- **[Bloqueante]** Assertion de corretude do lab original não rodava por padrão — instrução de execução não incluía `-ea`, tornando a verificação de corretude inexistente na prática, embora presente no código. Corrigido: verificação de corretude movida para um programa separado (Listing 2.5.2-2), com `-ea` explícito na instrução de execução e uma nota (Armadilha) explicando por que a flag é obrigatória, não apenas recomendada.
- **[Bloqueante]** Referência "Shipilëv — Arrays.parallelSort: What and How" (Seção 10 original) não localizada no índice do blog do autor — provavelmente inventada por plausibilidade. Removida e substituída por Chase & Lev (2005, SPAA — a base formal da deque de work-stealing) e por Blumofe & Leiserson (1999, JACM — a garantia formal do algoritmo), ambas citações reais e verificáveis.
- **[Importante]** Casos reais (Seção 8 original) sem citação nem rótulo de caso composto. Rotulados explicitamente como "caso composto para fins didáticos, baseado em padrões recorrentes" na abertura da Seção 1 e da Seção 8, seguindo o Protocolo de Veracidade da Camada 8.
- **[Importante]** Template de 11 seções, ~2.460 palavras (24% do piso de densidade), sem Objetivos de Aprendizagem, Checklist Operacional, Deep Dive, Resumo Executivo estruturado nem Próximo Módulo com evolução de conhecimento explícita. Reestruturado para as 14 seções da Camada 6, com Objetivos de Aprendizagem, três Checkpoints intermediários, Checklist Operacional (antes de produção / durante o incidente), Deep Dive, Resumo Executivo e Próximo Módulo — expandindo a densidade para a faixa-alvo de 9.000–12.000 palavras.
- **[Importante]** Callouts ausentes ou não padronizados. Adicionados callouts `Armadilha`, `Insight`, `Medido`, `Fonte primária` e `Checkpoint` ao longo do texto, sem prefixo de emoji, conforme a Camada 9.
- **[Refinamento]** Numeração de tabelas e listagens ausente no original. Adicionada numeração consistente (`Tabela 2.5.2-N`, `Listing 2.5.2-N`) ao longo de todas as seções.
- **[Refinamento]** Anti-patterns (Seção 7 original) sem conexão explícita à garantia de happens-before nem ao teto real de threads. Reescritos (Seção 9) com seis dos cinco originais mantidos e corrigidos, mais dois novos: generalização do `maximumPoolSize` do commonPool (Anti-pattern 6) e benchmarking ad-hoc sem JMH (Anti-pattern 7).
