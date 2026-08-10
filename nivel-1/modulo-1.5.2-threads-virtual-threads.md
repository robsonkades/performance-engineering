# Módulo 1.5.2 — Threads, Thread Pools e Virtual Threads

> **Pré-requisitos:** [Módulo 1.5.1 — JMM Foundations], [Módulo 1.2.1 — Mapa da JVM], [Módulo 1.1.3 — Latência, Throughput e Little's Law]
> **Tempo estimado:** 4–5 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas — este módulo tem várias, porque o JDK 24 mudou a regra mais citada da área.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de checkout começou a devolver `503` sob pico sazonal. O primeiro diagnóstico apontou CPU — o alerta era de saturação —, mas o `top` do host mostrava utilização em torno de 40%. Adicionaram réplicas; a taxa de erro caiu proporcionalmente ao número de instâncias e voltou a subir no pico seguinte.

O thread dump resolveu em trinta segundos o que três dias de dashboards não resolveram: a grande maioria das threads estava em `WAITING`, todas no mesmo frame, esperando conexão do pool de banco. O serviço não estava sem CPU. Estava sem **threads disponíveis para esperar**.

Esse é o custo estrutural do modelo *thread-per-request*: cada requisição ocupa uma thread de plataforma durante toda a sua vida, inclusive nos 95% do tempo em que ela não faz nada além de aguardar I/O. Como cada thread custa ~1 MB de stack e uma entidade escalonável no kernel, existe um teto físico para quantas requisições simultâneas o processo aguenta — e esse teto quase nunca coincide com o limite de CPU.

O ponto do módulo: **thread é um recurso caro e finito, e o dimensionamento dele é uma conta, não um palpite**. E, desde o JDK 21, existe uma alternativa que muda a natureza do teto — sem eliminar a necessidade de fazer a conta.

### Por que isso importa

**Tabela 1.5.2-1 — O que degenera sem o modelo**

| Situação | Consequência |
|---|---|
| Pool subdimensionado | Fila cresce, latência sobe pela espera e não pelo serviço; `503` com CPU ociosa |
| Pool superdimensionado | Context switch thrashing, footprint de stacks, e o gargalo apenas se desloca para o recurso a jusante |
| `Executors.newFixedThreadPool` em produção | Fila ilimitada: a memória cresce em silêncio até o `OutOfMemoryError` |
| Migração para virtual threads sem auditar o downstream | O gargalo muda de lugar; o pool de conexões vira o novo teto e a latência não melhora |
| `ThreadLocal` com objeto caro sob virtual threads | Um objeto por thread deixa de ser um custo limitado quando threads passam a ser milhões |
| `jstack` em aplicação com virtual threads | O dump sai quase vazio e a conclusão é a oposta da realidade |

### Sintomas comuns

- Latência p99 alta com utilização de CPU baixa e estável.
- `thread.pool.queue.size` crescendo monotonicamente sob carga e nunca drenando.
- `OutOfMemoryError: unable to create native thread` — que não é falta de heap.
- Throughput que **cai** ao aumentar o tamanho do pool.
- Após migrar para virtual threads, nenhuma melhora — e nenhum evento `jdk.VirtualThreadPinned` no JFR, o que descarta a explicação mais citada.

---

## 2. Fundamentos Conceituais

### As duas coisas que se chamam "thread"

**Thread de plataforma.** Um `java.lang.Thread` mapeado 1:1 para uma thread do kernel (`pthread` no Linux). Tem stack nativa dedicada, fora do heap, dimensionada por `-Xss`. É escalonada pelo kernel, aparece em `ps -T`, e existe independentemente de estar fazendo algo.

**Virtual thread.** Um `java.lang.Thread` gerenciado pela JVM, multiplexado M:N sobre um conjunto pequeno de threads de plataforma chamadas **carrier threads**. Sua stack vive no heap Java, como objetos `StackChunk` sujeitos ao GC. Não é conhecida pelo kernel. Foi finalizada no **JDK 21 (JEP 444)**.

A diferença que importa não é "leve" versus "pesada". É **quem decide quando ela para de executar**:

- A thread de plataforma é despejada pelo kernel, de forma preemptiva, a qualquer momento.
- A virtual thread cede a carrier **cooperativamente**, e apenas em pontos específicos: quando executa uma operação bloqueante que a JVM sabe interceptar — I/O de socket via NIO, `Thread.sleep`, `LockSupport.park`, aquisição de locks de `java.util.concurrent`, e — desde o JDK 24 — entrada em `synchronized` e `Object.wait`.

Dessa assimetria decorre tudo: por que virtual threads resolvem I/O e não resolvem CPU, e por que pinning existe.

### Definições

**Carrier thread.** Thread de plataforma que executa virtual threads. Pertencem a um `ForkJoinPool` dedicado da JVM — **não** o `commonPool()`. Por default há uma carrier por núcleo disponível.

**Mount / unmount.** Associar e desassociar uma virtual thread de uma carrier. No unmount, os frames da stack da VT são copiados para o heap; no mount, de volta para a stack da carrier.

**Continuation.** O mecanismo de baixo nível que permite suspender e retomar uma pilha de execução. Virtual thread é uma continuation com um escalonador em cima.

**Pinning.** Estado em que uma virtual thread bloqueia **sem** conseguir liberar a carrier. A carrier fica ocupada sem fazer trabalho, e a capacidade efetiva do scheduler diminui.

> **Específico de versão (JDK 24+, JEP 491):** até o JDK 23, bloquear dentro de um bloco `synchronized` — ou em `Object.wait()` — causava pinning, porque o monitor era registrado na thread de plataforma e não na virtual thread. **A partir do JDK 24 isso deixou de ser verdade:** os monitores passaram a ser associados à virtual thread, que agora pode desmontar bloqueada dentro de `synchronized`, esperando para entrar em um, ou em `Object.wait()`. No baseline deste curso, **`synchronized` não faz pinning**. Toda a orientação de 2021–2023 do tipo "troque `synchronized` por `ReentrantLock` para evitar pinning" está obsoleta, e a propriedade `jdk.tracePinnedThreads` que a acompanhava foi **removida** no JDK 24 — setá-la é aceito em silêncio e não faz nada.

**As causas residuais de pinning no baseline** são duas, e nenhuma delas se resolve trocando primitiva de lock:

1. **Frames nativos na pilha** — quando há um método nativo ou um downcall FFM entre o ponto de bloqueio e a base da pilha da VT. A JVM não sabe copiar frames nativos para o heap.
2. **Inicializadores de classe** — bloquear dentro de um `<clinit>` em execução.

A ferramenta para detectar é o evento JFR `jdk.VirtualThreadPinned`, e a Seção 5 mostra a armadilha do seu threshold.

### Thread pool: o vocabulário do `ThreadPoolExecutor`

**Tabela 1.5.2-2 — Parâmetros e o que realmente controlam**

| Parâmetro | Controla | Erro comum |
|---|---|---|
| `corePoolSize` | Threads mantidas vivas mesmo ociosas | Confundir com "mínimo garantido de paralelismo" |
| `maximumPoolSize` | Teto de threads | Supor que o pool cresce com a carga — ver Seção 4 |
| `keepAliveTime` | Ociosidade tolerada acima do core | Aplicar ao core sem `allowCoreThreadTimeOut` |
| `workQueue` | Fila entre produtor e workers | Usar ilimitada, e com isso desativar `maximumPoolSize` |
| `RejectedExecutionHandler` | Política quando não há para onde ir | Deixar no default e não tratar a exceção |

**Tabela 1.5.2-3 — Políticas de rejeição**

| Política | Comportamento | Quando faz sentido |
|---|---|---|
| `AbortPolicy` (default) | Lança `RejectedExecutionException` | Quando a falha deve ser explícita e propagada |
| `CallerRunsPolicy` | O produtor executa a task | Backpressure natural: desacelera a origem |
| `DiscardPolicy` | Descarta em silêncio | Telemetria não crítica — e só com métrica do descarte |
| `DiscardOldestPolicy` | Descarta a mais antiga da fila | Tasks com validade temporal (cotações, posições) |

---

## 3. Base Teórica

### Little's Law aplicada a pools

A relação vista no Módulo 1.1.3 dá o dimensionamento diretamente:

```
L = λ × W

L = requisições simultaneamente no sistema (em execução + na fila)
λ = taxa de chegada (req/s)
W = tempo de permanência (latência total, incluindo espera)

Exemplo:  λ = 500 req/s,  W = 100 ms = 0,1 s
          L = 500 × 0,1 = 50 requisições simultâneas
```

Cinquenta é o número de requisições **em voo**, não necessariamente o de threads. Se cada requisição ocupa uma thread durante todo o seu W — que é o modelo thread-per-request — então são 50 threads em média, e o pool precisa disso mais folga para picos.

> **Insight:** a lei se aplica em qualquer camada, e é aí que ela paga. Se o serviço tem `λ = 500 req/s` e cada requisição faz uma query de 40 ms, então o **pool de conexões** precisa de `500 × 0,04 = 20` conexões em média. Dimensionar o pool de threads sem dimensionar o de conexões apenas move a fila de lugar — e a fila que se move para dentro do driver JDBC é muito mais difícil de observar.

### A fórmula de Goetz

Para dimensionar por utilização de CPU em vez de por concorrência:

```
N_threads = N_cpu × U_alvo × (1 + W/C)

N_cpu   = núcleos disponíveis
U_alvo  = utilização de CPU desejada (0,0–1,0)
W       = tempo médio de espera por requisição (I/O, lock, rede)
C       = tempo médio de CPU por requisição

Exemplo: 8 núcleos, U = 0,80, W = 50 ms, C = 5 ms
         N = 8 × 0,80 × (1 + 50/5) = 8 × 0,80 × 11 = 70 threads
```

> **Armadilha:** a fórmula pressupõe que o recurso a jusante aguenta `N_threads` chamadas simultâneas. Se o pool de conexões tem 10 slots, subir o pool de threads para 70 não produz 70 queries em paralelo — produz 10 queries e 60 threads bloqueadas esperando conexão, com todo o custo de memória e escalonamento e nenhum ganho. **A fórmula dá um teto superior, não um alvo.** O alvo é o menor entre o resultado dela e a capacidade real do downstream.

### Amdahl e o teto de paralelismo

```
Speedup(N) = 1 / (S + (1-S)/N)

S = fração serial do trabalho

S = 0,10 e N = 8  →  1 / (0,10 + 0,90/8) ≈ 4,7×
N → ∞             →  1/S = 10×  (teto absoluto)
```

Para trabalho CPU-bound, isso limita o ganho de adicionar threads e é a razão de pools de CPU serem dimensionados por número de núcleos. Para trabalho I/O-bound, a leitura é diferente: o tempo de espera não é "serial" no sentido de Amdahl — é tempo em que **nenhuma** CPU está sendo usada. É exatamente aí que as virtual threads atuam: elas não aumentam o paralelismo de CPU, elas removem o custo de manter uma espera.

### Filas: por que 80% de utilização já dói

Para uma fila M/M/1, o tempo de espera em fila em múltiplos do tempo de serviço é:

```
W_fila / W_serviço = ρ / (1 - ρ)      ρ = utilização

ρ = 0,50  →  1,0×
ρ = 0,70  →  2,3×
ρ = 0,80  →  4,0×
ρ = 0,90  →  9,0×
ρ = 0,95  →  19,0×
```

**Tabela 1.5.2-4 — Utilização e comportamento**

| ρ | Espera em fila | Leitura operacional |
|---|---|---|
| < 0,70 | até ~2,3× | Absorve picos; latência dominada pelo serviço |
| 0,80 | ~4× | Já é a espera que domina a latência |
| 0,90 | ~9× | Qualquer variação de carga degrada a cauda |
| > 0,95 | ~19× e explodindo | Instável: a fila não drena entre picos |

A curva é hiperbólica, não linear — a diferença entre 90% e 95% de utilização é maior que a diferença entre 50% e 90%. Daí a regra de manter headroom de ~30%: não é conservadorismo, é ficar do lado esquerdo da assíntota. Com múltiplos servidores (M/M/c) as constantes melhoram, mas a forma da curva é a mesma.

---

## 4. Funcionamento na JVM

### O custo de uma thread de plataforma

`new Thread(r).start()` desencadeia:

1. `pthread_create` no Linux (`CreateThread` no Windows).
2. Alocação da stack de usuário — **1 MB por default** em Linux x86-64 e aarch64 (`ThreadStackSize = 1024` KB), ajustável por `-Xss`. A memória é reservada virtualmente e materializada por demanda.
3. Alocação de estruturas do kernel, incluindo a stack de kernel (~8–16 KB).
4. Registro da thread como entidade escalonável.

```bash
# Confirme o default da sua plataforma antes de fazer qualquer conta de footprint:
java -XX:+PrintFlagsFinal -version | grep ThreadStackSize
```

**Tabela 1.5.2-5 — Orçamento por thread de plataforma**

| Componente | Ordem de grandeza | Observação |
|---|---|---|
| Stack de usuário (`-Xss`) | 1 MB reservado | Virtual; o RSS cresce com a profundidade real usada |
| Stack de kernel | ~8–16 KB | Não configurável |
| Metadados do kernel | ~2–4 KB | `task_struct` e afins |
| Objeto `Thread` no heap | centenas de bytes | Desprezível frente ao resto |

O número que assusta — 1 MB × N threads — é **espaço de endereçamento reservado**, não RSS. Uma thread que usa 40 KB de pilha ocupa 40 KB de RAM. Ainda assim o teto existe: cada thread é uma entidade escalonável, e alguns milhares delas degradam o escalonador e o footprint de forma perceptível.

### `ThreadPoolExecutor`: a regra que quase ninguém acerta

```java
// Simplificação fiel de ThreadPoolExecutor.execute():
if (workerCount < corePoolSize) {
    addWorker(command, true);            // 1. abaixo do core: cria thread
} else if (workQueue.offer(command)) {
    // 2. core cheio: ENFILEIRA (não cria thread)
    if (workerCount == 0) addWorker(null, false);
} else if (!addWorker(command, false)) {
    // 3. fila REJEITOU: só agora cria thread acima do core
    reject(command);                     // 4. no teto: aplica a política
}
```

> **Armadilha:** o pool **enfileira antes de crescer**. Ele só cria thread acima de `corePoolSize` quando a fila **recusa** a task. Com `new ThreadPoolExecutor(10, 50, ..., new ArrayBlockingQueue<>(100))`, o pool permanece em 10 threads até haver 100 tasks acumuladas — e só então começa a caminhar para 50. Se você dimensionou 50 threads esperando elasticidade sob carga, o que você tem é um pool de 10 com uma fila de 100 na frente, e latência de fila que ninguém explicou. E o caso extremo é o mais comum: **`Executors.newFixedThreadPool(n)` usa `LinkedBlockingQueue` ilimitada**, que nunca recusa — logo `maximumPoolSize` é configuração morta e a fila cresce até o `OutOfMemoryError`. Para elasticidade real, `SynchronousQueue` (que recusa sempre que não há worker livre) com `maximumPoolSize` dimensionado.

### Virtual threads: mount, unmount e o scheduler

Quando uma virtual thread executa uma operação bloqueante interceptável:

```
1. A JVM captura a continuation da VT
2. Os frames da stack são copiados para objetos StackChunk no heap
3. A VT é desmontada (unmount) — a carrier fica livre imediatamente
4. A carrier pega a próxima VT da sua deque e continua trabalhando
5. O evento externo ocorre (epoll, timer, unpark)
6. A VT volta à fila do scheduler
7. Uma carrier qualquer a monta (mount): os frames voltam para a stack
8. A execução continua exatamente do ponto de suspensão
```

```
ForkJoinPool dedicado (scheduler de virtual threads)
┌──────────────────────────────────────────────────────────┐
│  Carrier-0 ──→ VT-4   (executando)                       │
│  Carrier-1 ──→ VT-9   (executando)                       │
│  Carrier-2 ──→ VT-15  (executando)                       │
│  Carrier-3 ──→ ociosa → rouba da deque de outra carrier  │
│                                                           │
│  No heap: StackChunk[VT-1], StackChunk[VT-7], ...        │
│           (milhares de VTs suspensas aguardando I/O —     │
│            custo de heap, custo zero de kernel)           │
└──────────────────────────────────────────────────────────┘
```

O scheduler usa work-stealing: cada carrier tem sua própria deque, e uma carrier ociosa rouba trabalho de outra. Isso evita um ponto único de sincronização.

> **Insight:** o modelo explica de uma vez as duas metades da recomendação. Em trabalho **I/O-bound**, cada bloqueio libera a carrier, e um punhado de carriers atende milhares de requisições em voo — o teto deixa de ser threads e passa a ser heap e recurso a jusante. Em trabalho **CPU-bound**, a VT nunca chega a um ponto de unmount: ela ocupa a carrier de ponta a ponta, e o resultado é idêntico a um pool fixo de N threads, com o custo adicional do agendamento. Virtual threads não criam paralelismo; elas eliminam o custo de esperar.

### Pinning no baseline

```java
// JDK 21–23: isto causava pinning — a VT bloqueava sem liberar a carrier
public synchronized String fetch() throws InterruptedException {
    Thread.sleep(50);
    return "dados";
}

// JDK 24+ (JEP 491): o monitor pertence à virtual thread.
// O mesmo código desmonta normalmente. Nenhuma mudança de código foi necessária.
```

O que **ainda** prende a carrier no JDK 25 é a presença de frames nativos entre o bloqueio e a base da pilha: JNI e downcalls FFM. A JVM não tem como serializar frames nativos para o heap, então a continuation não pode ser capturada.

Quando ocorre pinning e a VT bloqueia, o scheduler tenta **compensar** criando carriers adicionais, até o limite de `jdk.virtualThreadScheduler.maxPoolSize` (default 256). Isso mitiga, mas não resolve: acima desse teto, a concorrência efetiva volta a ser limitada por threads de plataforma — que é exatamente o que se queria evitar. Esse mecanismo de compensação é o que o laboratório da Seção 7 usa para tornar o efeito mensurável.

### O que o C2 faz com locks

**Tabela 1.5.2-6 — Otimizações de lock no baseline**

| Otimização | O que faz | Estado no JDK 25 |
|---|---|---|
| Lock elision | Remove `synchronized` sobre objeto que a escape analysis prova não escapar | Ativa (`-XX:+EliminateLocks`, default `true`) |
| Lock coarsening | Funde blocos `synchronized` adjacentes sobre o mesmo monitor | Ativa |
| Biased locking | Otimizava aquisições repetidas pela mesma thread | **Removida** |

> **Específico de versão:** biased locking foi **deprecado e desabilitado por default no JDK 15 (JEP 374)**, e o código foi **removido no JDK 18 (JDK-8256425)**. A justificativa foi a complexidade de manutenção do caminho de revogação em `synchronizer.cpp` e no mark word, que deixou de compensar em workloads modernos, nos quais múltiplas threads disputam os mesmos monitores e o custo de revogação passou a dominar. Não teve relação com virtual threads — a decisão é anterior a elas. Implicação prática: código single-threaded com muitos locks pode ter tido pequena regressão; código multi-thread típico, neutro ou positivo.

---

## 5. Ferramentas e Instrumentação

### Thread dump: `jcmd`, não `jstack`

> **Armadilha:** **`jstack` não lista virtual threads.** Não é que ele as liste de forma incompleta ou demore: elas simplesmente não aparecem. Em uma aplicação com um milhão de VTs, o `jstack` produz um dump curto contendo as carriers e as threads de plataforma do runtime — e a leitura natural desse dump ("só 20 threads, está tudo tranquilo") é o oposto do que está acontecendo.

```bash
# Correto — inclui virtual threads, agrupadas por escopo:
jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json
jcmd <pid> Thread.dump_to_file -format=text /tmp/threads.txt

# Distribuição de estados a partir do JSON:
jq -r '.threadDump.threadContainers[].threads[]?.state' /tmp/threads.json \
  | sort | uniq -c | sort -rn

# Onde as threads estão paradas (top-frame das bloqueadas):
jq -r '.threadDump.threadContainers[].threads[]?
       | select(.state=="WAITING" or .state=="TIMED_WAITING")
       | .stack[0]' /tmp/threads.json | sort | uniq -c | sort -rn | head
```

Para threads de plataforma, `jstack` continua válido — e o padrão a procurar é o do caso de abertura: centenas de linhas idênticas em `WAITING` no mesmo frame.

### JFR: eventos de virtual thread

```bash
jcmd <pid> JFR.start name=vt settings=profile duration=120s filename=/tmp/vt.jfr
jfr print --events jdk.VirtualThreadPinned /tmp/vt.jfr
```

**Tabela 1.5.2-7 — Eventos relevantes**

| Evento | Significado | Habilitado por default |
|---|---|---|
| `jdk.VirtualThreadStart` / `End` | Ciclo de vida da VT | Não (alto volume) |
| `jdk.VirtualThreadPinned` | VT bloqueou sem liberar a carrier — com stack trace | **Sim**, threshold 20 ms |
| `jdk.VirtualThreadSubmitFailed` | O scheduler recusou o agendamento | Sim |
| `jdk.ThreadPark` | Espera em `j.u.c.` — pools, filas, semáforos | Sim, com threshold |
| `jdk.JavaMonitorEnter` | Bloqueio entrando em `synchronized` | Sim, com threshold |

> **Armadilha:** `jdk.VirtualThreadPinned` tem **threshold de 20 ms**. Pinning mais curto — que, repetido milhões de vezes, é exatamente o que arruína o throughput — **não gera evento nenhum**. Um JFR limpo não é prova de ausência de pinning. Para investigar, baixe o limiar explicitamente:
> ```bash
> jfr configure --input profile.jfc --output vt.jfc jdk.VirtualThreadPinned#threshold=1ms
> java -XX:StartFlightRecording=settings=vt.jfc,filename=/tmp/vt.jfr -jar app.jar
> ```

E a ferramenta que **não** existe mais: `-Djdk.tracePinnedThreads` foi removida no JDK 24 junto com o JEP 491. A propriedade continua sendo aceita na linha de comando sem erro, e não produz absolutamente nada — o pior modo de falha possível para uma ferramenta de diagnóstico, porque a ausência de saída é lida como ausência de problema.

### Métricas de pool

```java
ThreadPoolExecutor pool = (ThreadPoolExecutor) executor;

int active    = pool.getActiveCount();       // executando agora
int queued    = pool.getQueue().size();      // ← a métrica que antecipa o incidente
int poolSize  = pool.getPoolSize();          // threads existentes
int largest   = pool.getLargestPoolSize();   // marca d'água histórica
long done     = pool.getCompletedTaskCount();
```

A métrica que antecipa é `queued`: a fila cresce **antes** de a latência subir, porque a latência de fila é consequência do acúmulo. `active/maximumPoolSize` é a utilização a manter abaixo de 0,7–0,8 pela Tabela 1.5.2-4.

Com `Executors.newVirtualThreadPerTaskExecutor()` não há pool para medir — não existe `getActiveCount()`. Se você precisa saber quantas requisições estão em voo, precisa contar você mesmo (um `LongAdder` incrementado na entrada e decrementado na saída), ou usar o semáforo de limitação de concorrência da Seção 6 como ponto de medição.

### async-profiler: onde as threads passam o tempo

```bash
# Wall-clock: inclui tempo bloqueado — é o modo certo para este diagnóstico
./asprof -e wall -t -d 30 -f wall.html <pid>

# Contenção de lock:
./asprof -e lock -d 30 -f locks.html <pid>
```

O `-t` (`--threads`) separa as stacks por thread. Nas versões 3.x, as stacks de virtual threads são suportadas em todos os modos e aparecem agrupadas sob um nó `<Virtual threads>` — não há uma opção para atribuir cada stack a uma VT individual, e para essa granularidade a ferramenta é o JFR.

Na leitura do flame graph de wall-clock: frames largos em `LockSupport.park` indicam espera em `j.u.c.` (pool, fila, semáforo, conexão); frames largos em `Object.wait` indicam espera por notificação; se a maior parte do tempo de parede está em bloqueio e a CPU está ociosa, o diagnóstico é o do caso de abertura.

---

## 6. Metodologia Prática

### Do sintoma à causa

```
1. CLASSIFICAR
   ├── p99 alto + CPU baixa ................... threads bloqueadas / pool pequeno
   ├── OOM "unable to create native thread" ... threads demais ou ulimit baixo
   ├── CPU alta + throughput baixo ............ context switching / pool grande demais
   ├── Fila crescendo sem drenar .............. λ > capacidade: problema de capacidade
   └── VT sem melhora ......................... o gargalo está a jusante (ver passo 3)

2. COLETAR
   ├── jcmd Thread.dump_to_file -format=json   (jstack NÃO serve com VTs)
   ├── JFR 60–120 s com threshold ajustado
   └── async-profiler -e wall -t

3. LOCALIZAR O TETO REAL
   ├── Quantas requisições em voo? .................... Little: L = λ × W
   ├── Quantas o pool de threads permite? ............. maximumPoolSize
   ├── Quantas o pool de CONEXÕES permite? ............ HikariCP maximumPoolSize
   ├── Quantas o serviço a jusante aceita? ............ rate limit, quota
   └── O menor desses números É o teto. Os outros são decoração.

4. CORRIGIR
   ├── Teto em threads + trabalho I/O-bound ........... virtual threads
   ├── Teto em threads + trabalho CPU-bound ........... pool = núcleos; não há mais o que extrair
   ├── Teto no downstream ............................. dimensionar downstream + backpressure
   └── Fila ilimitada ................................. fila limitada + política de rejeição

5. VALIDAR
   └── p50/p99/p99.9 antes e depois, sob a MESMA carga, com fila e utilização registradas
```

### Qual modelo de threading usar

**Tabela 1.5.2-8 — Matriz de decisão**

| Perfil | Escolha | Justificativa |
|---|---|---|
| I/O-bound (>80% em espera) | `newVirtualThreadPerTaskExecutor()` | O bloqueio deixa de custar uma thread |
| CPU-bound | Pool fixo com `availableProcessors()` | O teto é Amdahl; VT não acrescenta nada |
| Misto | VT para o fluxo de requisição, pool dedicado para o trecho de CPU | Isola o trabalho de CPU do escalonamento das carriers |
| Tasks longas com pouco bloqueio | Threads de plataforma | Sem pontos de unmount, VT vira overhead |
| Trabalho com JNI/FFM bloqueante | Pool de plataforma dedicado | Pinning residual: a carrier ficaria presa |

### Configuração para serviços HTTP

```java
// Spring Boot 3.2+
// application.properties:
//   spring.threads.virtual.enabled=true

// Qualquer framework, manualmente:
ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor();

// Nomear as threads — thread dump sem nome é thread dump inútil:
ThreadFactory factory = Thread.ofVirtual().name("checkout-", 0).factory();
ExecutorService named = Executors.newThreadPerTaskExecutor(factory);
```

E o padrão que **substitui** o tamanho de pool como mecanismo de controle:

```java
// Com virtual threads, o pool deixa de limitar concorrência.
// O limite passa a ser explícito, e no lugar certo: junto do recurso escasso.
private final Semaphore dbLimit = new Semaphore(50);

Object handle(Request req) throws InterruptedException {
    dbLimit.acquire();
    try {
        return query(req);
    } finally {
        dbLimit.release();
    }
}
```

> **Insight:** essa é a mudança conceitual mais importante da migração. Com threads de plataforma, o tamanho do pool acumulava **duas** funções: limitar o uso de memória **e** limitar a concorrência sobre os recursos a jusante. Virtual threads eliminam a primeira preocupação — e, com ela, o mecanismo que acidentalmente cuidava da segunda. Se você remove o pool e não coloca nada no lugar, o resultado previsível é dez mil requisições simultâneas disputando dez conexões de banco. O limite não desapareceu; ele precisa ser declarado explicitamente, e agora fica onde deveria estar desde o começo: ao lado do recurso que ele protege.

---

## 7. Hands-on / Laboratório

### Objetivo

Medir três coisas: o teto imposto por um pool de plataforma sob carga de I/O, o efeito das virtual threads sobre esse teto, e o que o JEP 491 mudou — comparando o **mesmo código** em JDK 21 e JDK 25.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25) — e, para a Parte 3, também o 21
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos físicos
RAM:      mínimo 2 GB disponíveis
Tempo:    ~6 min de execução + 60 min de análise
```

Reaproveite o projeto do laboratório 1.1.1 — `pom.xml` e `Dockerfile` já estão configurados. Para a Parte 3, um segundo Dockerfile:

**Listing 1.5.2-1 — `Dockerfile.jdk21`**

```dockerfile
FROM eclipse-temurin:21-jdk
RUN apt-get update && apt-get install -y --no-install-recommends maven \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /lab
COPY pom.xml .
COPY src ./src
# release=21 para compilar o mesmo fonte no JDK antigo
RUN mvn -q -B -Dmaven.compiler.release=21 clean package
```

### Parte 1 — O teto do pool de plataforma

**Listing 1.5.2-2 — `src/main/java/lab/PoolCeiling.java`**

```java
package lab;

import java.util.concurrent.*;

public class PoolCeiling {

    static final int TASKS = 1_000;
    static final int IO_MS = 50;

    public static void main(String[] args) throws Exception {
        int poolSize = args.length > 0 ? Integer.parseInt(args[0]) : 50;

        ExecutorService pool = new ThreadPoolExecutor(
                poolSize, poolSize, 60, TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(TASKS),
                new ThreadPoolExecutor.CallerRunsPolicy());

        long t0 = System.nanoTime();
        CountDownLatch latch = new CountDownLatch(TASKS);
        for (int i = 0; i < TASKS; i++) {
            pool.execute(() -> {
                try { Thread.sleep(IO_MS); }
                catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                finally { latch.countDown(); }
            });
        }
        latch.await();
        long ms = (System.nanoTime() - t0) / 1_000_000;
        pool.shutdown();

        long piso = (long) Math.ceil((double) TASKS / poolSize) * IO_MS;
        System.out.printf("plataforma, pool=%d → %,d ms  (piso analítico: %,d ms)%n",
                          poolSize, ms, piso);
    }
}
```

**Listing 1.5.2-3 — `src/main/java/lab/VirtualCeiling.java`**

```java
package lab;

import java.util.concurrent.*;

public class VirtualCeiling {

    public static void main(String[] args) throws Exception {
        int tasks = PoolCeiling.TASKS;
        long t0 = System.nanoTime();

        try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < tasks; i++) {
                exec.submit(() -> {
                    Thread.sleep(PoolCeiling.IO_MS);
                    return null;
                });
            }
        }   // close() aguarda o término de todas as tasks

        long ms = (System.nanoTime() - t0) / 1_000_000;
        System.out.printf("virtual threads, %,d tasks → %,d ms  (piso analítico: %d ms)%n",
                          tasks, ms, PoolCeiling.IO_MS);
    }
}
```

```bash
mvn -q clean package
java -cp target/benchmarks.jar lab.PoolCeiling 50
java -cp target/benchmarks.jar lab.PoolCeiling 200
java -cp target/benchmarks.jar lab.VirtualCeiling
```

> **Medido:** os números são os que **você** vai obter. O piso analítico está impresso ao lado justamente para você conferir a forma, e não decorar valores: com 1.000 tasks de 50 ms e um pool de 50, nenhuma implementação pode terminar antes de `⌈1000/50⌉ × 50 = 1.000 ms`; com 200 threads, antes de 250 ms; com virtual threads, o piso é o próprio I/O — ~50 ms mais o custo de criar e agendar mil VTs. Se a sua medição ficar **abaixo** do piso, o experimento está errado (tasks não executaram, medição no lugar errado); se ficar muito acima, procure o motivo antes de tirar conclusões.

### Parte 2 — Onde o teto reaparece

Repita a Parte 1 com o `VirtualCeiling` modificado para adquirir um `Semaphore` de 10 permissões antes do `sleep`. O tempo total volta a `⌈1000/10⌉ × 50 = 5.000 ms`. É o experimento que demonstra a lição central da migração: as virtual threads removeram o teto de threads e revelaram o teto seguinte, que sempre esteve lá.

### Parte 3 — O que o JEP 491 mudou

**Listing 1.5.2-4 — `src/main/java/lab/PinningDemo.java`**

```java
package lab;

import java.util.concurrent.*;

public class PinningDemo {

    static final int TASKS = 64;
    static final int IO_MS = 50;

    /** Um recurso POR TASK: não há exclusão mútua lógica entre elas.
     *  Qualquer serialização observada vem do runtime, não do lock. */
    static class Resource {
        synchronized String fetch() throws InterruptedException {
            Thread.sleep(IO_MS);        // "I/O" dentro de synchronized
            return "ok";
        }
    }

    public static void main(String[] args) throws Exception {
        Resource[] recursos = new Resource[TASKS];
        for (int i = 0; i < TASKS; i++) recursos[i] = new Resource();

        long t0 = System.nanoTime();
        try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
            for (Resource r : recursos) exec.submit(r::fetch);
        }
        long ms = (System.nanoTime() - t0) / 1_000_000;

        System.out.printf("java %s | %d tasks × %d ms em locks distintos → %,d ms%n",
                          Runtime.version().feature(), TASKS, IO_MS, ms);
    }
}
```

```bash
# Carriers limitadas a 2, e compensação limitada a 2:
# assim o efeito do pinning fica determinístico e mensurável.
FLAGS="-Djdk.virtualThreadScheduler.parallelism=2 \
       -Djdk.virtualThreadScheduler.maxPoolSize=2"

docker build -t lab-1.5.2-jdk25 .
docker build -t lab-1.5.2-jdk21 -f Dockerfile.jdk21 .

docker run --rm --cpus=4 lab-1.5.2-jdk21 sh -c \
  "java $FLAGS -cp target/benchmarks.jar lab.PinningDemo"
docker run --rm --cpus=4 lab-1.5.2-jdk25 sh -c \
  "java $FLAGS -cp target/benchmarks.jar lab.PinningDemo"
```

> **Medido:** o piso analítico de cada caso, que é o que torna este laboratório uma prova e não uma ilustração. Como cada task tem seu **próprio** monitor, não existe serialização lógica — as 64 tasks poderiam terminar em ~50 ms. **No JDK 21**, `Thread.sleep` dentro de `synchronized` prende a carrier; com no máximo 2 carriers, o piso é `⌈64/2⌉ × 50 = 1.600 ms`. **No JDK 25**, o JEP 491 permite o unmount e o piso volta a ser ~50 ms, mesmo com 2 carriers. A razão esperada entre as duas execuções é da ordem de **uma a duas ordens de grandeza**, com o *mesmo* código-fonte e sem trocar `synchronized` por `ReentrantLock`.
>
> Note o detalhe de projeto: se todas as tasks compartilhassem **um** `Resource`, as duas versões do JDK levariam `64 × 50 = 3.200 ms`, porque o lock serializaria tudo — e o experimento não mediria pinning coisa nenhuma. Um lab comparativo só prova algo se o resultado prometido respeitar o limite inferior das duas variantes.

### Critério de sucesso

- [ ] `PoolCeiling 50` fica próximo de 1.000 ms e `PoolCeiling 200` de 250 ms — ambos acima do respectivo piso analítico.
- [ ] `VirtualCeiling` termina em menos de 500 ms para 1.000 tasks.
- [ ] Com o semáforo de 10, o tempo das virtual threads volta para a ordem de 5.000 ms, e você sabe explicar por quê sem consultar o texto.
- [ ] `PinningDemo` no JDK 21 fica ao redor de 1.600 ms e no JDK 25 abaixo de 200 ms.
- [ ] Um JFR do `PinningDemo` no JDK 21, com `jdk.VirtualThreadPinned#threshold=1ms`, mostra os eventos; no JDK 25, não mostra.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.** Os números são ilustrativos da forma do problema, não medições colhidas.

### Caso 1 — A migração que mudou o gargalo de lugar

**Sintoma.** Uma API de pagamentos em JDK 17 saturava em pico: fila do Tomcat cheia, `503` para o cliente, p99 na casa dos segundos e CPU do pod em torno de metade da quota. A equipe migrou para JDK 21 e ligou `spring.threads.virtual.enabled=true` — uma linha de configuração.

**O que aconteceu.** A taxa de `503` caiu de imediato: o servidor passou a aceitar todas as conexões, porque deixou de existir um pool de 200 threads como porta de entrada. Mas a p99 melhorou pouco, e a variância piorou.

**Diagnóstico.** O thread dump por `jcmd ... -format=json` mostrou milhares de virtual threads em `TIMED_WAITING`, praticamente todas no mesmo frame: `HikariPool.getConnection`. O JFR confirmou pelo `jdk.ThreadPark` — e, importante, **não** havia eventos `jdk.VirtualThreadPinned`, o que descartou a explicação mais popular antes que alguém gastasse tempo com ela.

**Causa raiz.** O `maximumPoolSize` do HikariCP continuava em 10, o default. Antes, o pool de 200 threads do Tomcat limitava a concorrência a montante e a fila se formava lá, visível nas métricas do servidor. Depois, dez mil requisições simultâneas passaram a disputar dez conexões, e a fila se mudou para dentro do driver — onde nenhum dashboard olhava.

**Correção.** Dimensionar o pool de conexões pela Lei de Little (`λ × W_query`) até o limite que o banco suporta, e — o ponto que a equipe quase pulou — colocar um `Semaphore` explícito a montante para que o excedente falhe rápido em vez de esperar indefinidamente por conexão.

**Lição metodológica.** Migrar para virtual threads **não remove gargalos: remove o gargalo que estava escondendo os outros**. E o gargalo antigo tinha uma vantagem que ninguém valorizava enquanto existia — ele era observável. Antes de migrar, mapeie todos os limites a jusante; depois de migrar, garanta que cada um deles tenha métrica própria.

### Caso 2 — Pinning residual em um driver com JNI

**Sintoma.** Um serviço em JDK 25 usava virtual threads e apresentava throughput muito abaixo do esperado, com CPU das carriers alta e a maior parte do tempo de parede em espera.

**Primeira hipótese, errada.** "É pinning por `synchronized`" — a explicação que circula desde 2022. A equipe chegou a abrir um PR trocando `synchronized` por `ReentrantLock` na camada de acesso a dados.

**O que a evidência mostrou.** O JFR com `jdk.VirtualThreadPinned#threshold=1ms` mostrou eventos de pinning, mas o stack trace não apontava para nenhum bloco `synchronized` da aplicação: apontava para um método nativo de uma biblioteca de criptografia que o driver invocava por JNI durante o handshake da conexão.

**Causa raiz.** Pinning por **frame nativo**, uma das duas causas residuais que o JEP 491 não elimina. Com um frame nativo na pilha, a continuation não pode ser capturada e a VT bloqueia sem desmontar. A troca de `synchronized` por `ReentrantLock`, se tivesse sido feita, não mudaria nada — e teria consumido uma semana e produzido a conclusão errada de que "virtual threads não funcionam aqui".

**Correção.** Isolar as chamadas que passam pelo caminho nativo em um pool de threads de plataforma pequeno e dedicado, mantendo o restante do fluxo em virtual threads.

**Lição metodológica.** No baseline, `jdk.VirtualThreadPinned` sem o threshold ajustado é cego para o caso mais comum, e **o stack trace do evento é a evidência — não a hipótese**. A correção prescrita pela internet de 2022 resolvia um problema que o JDK 24 já tinha resolvido, e teria mascarado o problema real.

---

## 9. Anti-patterns

### 1. Repetir a orientação de pinning pré-JDK 24

```java
// Conselho obsoleto no baseline:
//   "troque synchronized por ReentrantLock para virtual threads não fazerem pinning"
//   "use -Djdk.tracePinnedThreads=full para detectar"
```

No JDK 24+ (JEP 491) `synchronized` não faz pinning, e `jdk.tracePinnedThreads` foi removida — ela é aceita na linha de comando e não faz nada, o que é pior do que falhar. Escolha entre `synchronized` e `java.util.concurrent.locks` pela **semântica** que você precisa: `tryLock`, timeout, fairness, múltiplas condições, lock não-reentrante. Para detectar pinning, evento JFR `jdk.VirtualThreadPinned` com threshold ajustado.

### 2. Fila ilimitada em thread pool

```java
// Errado: LinkedBlockingQueue sem limite. Sob λ > capacidade, a fila
// cresce até o OutOfMemoryError — e maximumPoolSize nunca é atingido.
ExecutorService ruim = Executors.newFixedThreadPool(10);

// Certo: teto explícito e política de rejeição declarada.
ThreadPoolExecutor bom = new ThreadPoolExecutor(
    10, 10, 60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(1_000),
    new ThreadPoolExecutor.CallerRunsPolicy());   // backpressure para o produtor
```

Uma fila ilimitada não é ausência de limite — é a troca de um erro rápido e diagnosticável por um `OutOfMemoryError` tardio, com todas as tasks pendentes perdidas junto.

### 3. `ThreadLocal` com objeto caro sob virtual threads

```java
// Errado quando threads deixam de ser dezenas e passam a ser milhões:
private static final ThreadLocal<Connection> CONN =
        ThreadLocal.withInitial(DriverManager::getConnection);
```

`ThreadLocal` **funciona** com virtual threads — o próprio JDK o usa. O que deixa de funcionar é o **padrão de cachear um recurso caro ou escasso por thread**, que só fazia sentido enquanto o número de threads era limitado pelo pool.

```java
// Certo para recurso escasso: pool explícito, escopo de uso
try (Connection c = dataSource.getConnection()) { ... }

// Certo para contexto imutável de requisição: ScopedValue (JEP 506, final no 25)
private static final ScopedValue<User> CURRENT = ScopedValue.newInstance();
ScopedValue.where(CURRENT, user).run(() -> processar());
```

Note que `ScopedValue` substitui o uso de `ThreadLocal` como **contexto**; ele não substitui o uso como **cache**. Para cache, a resposta é um pool.

### 4. Virtual threads para trabalho de CPU

```java
// Errado: não há ponto de unmount, então não há o que ganhar
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) exec.submit(() -> calculoPesado());
}

// Certo: o teto é o número de núcleos, e isso não muda
ExecutorService cpu = Executors.newFixedThreadPool(
        Runtime.getRuntime().availableProcessors());
```

O resultado da versão errada é idêntico ao de um pool fixo do tamanho do número de carriers, mais o custo de criar um milhão de VTs e agendá-las.

### 5. Criar thread por task sem pool

```java
// Errado com threads de plataforma: pthread_create por task
for (Request req : requests) new Thread(() -> handle(req)).start();

// Certo, opção A: reusar threads de plataforma
ExecutorService pool = Executors.newFixedThreadPool(50);

// Certo, opção B: thread por task é o modelo pretendido das VTs
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Request req : requests) exec.submit(() -> handle(req));
}
```

Com virtual threads, "uma thread por task" deixa de ser anti-pattern e vira o modelo recomendado — a inversão é intencional e é o ponto do JEP 444.

### 6. Deixar as threads sem nome

```java
// Uma virtual thread sem nome tem getName() VAZIO.
// No thread dump ela aparece como: VirtualThread[#38]/runnable
ExecutorService anon = Executors.newVirtualThreadPerTaskExecutor();

// Com nome, o dump identifica o subsistema de imediato:
ThreadFactory f = Thread.ofVirtual().name("checkout-", 0).factory();
ExecutorService nomeado = Executors.newThreadPerTaskExecutor(f);
// → checkout-0, checkout-1, ...
```

Em um dump com dezenas de milhares de VTs, o nome é a diferença entre localizar o subsistema travado em segundos e agrupar stack traces à mão.

---

## 10. Checklist Operacional

### Antes de ir para produção

- [ ] O tamanho do pool veio de Little (`L = λ × W`) ou de Goetz, com o número real de `λ` e `W` medido — e não de um valor herdado?
- [ ] O menor teto do caminho foi identificado (threads, conexões, quota do serviço a jusante) e é **ele** que está dimensionado?
- [ ] A fila é limitada, com política de rejeição escolhida conscientemente?
- [ ] `queueSize` e `activeCount` estão instrumentados com alerta — sabendo que a fila cresce antes de a latência subir?
- [ ] A utilização projetada em pico fica abaixo de 0,8 (Tabela 1.5.2-4)?
- [ ] Se usa virtual threads: existe limite explícito de concorrência (semáforo, pool de conexões) junto de cada recurso escasso?
- [ ] Se usa virtual threads: o pool de conexões foi redimensionado, e tem métrica própria?
- [ ] `ThreadLocal` com objetos caros foi revisado — cache virou pool, contexto virou `ScopedValue`?
- [ ] Bibliotecas com JNI/FFM bloqueante no caminho quente foram identificadas e isoladas em pool de plataforma?
- [ ] As thread factories têm nome descritivo?
- [ ] Os runbooks usam `jcmd Thread.dump_to_file`, e não `jstack`?

### Durante o incidente

- [ ] Thread dump coletado com `jcmd <pid> Thread.dump_to_file -format=json`?
- [ ] Distribuição de estados obtida, e o top-frame das bloqueadas agrupado?
- [ ] JFR coletado — com `jdk.VirtualThreadPinned#threshold` reduzido, se a suspeita for pinning?
- [ ] Confirmado que o pinning, se houver, é por frame nativo ou `<clinit>` — e não presumido como `synchronized`?
- [ ] async-profiler em modo **wall** (não CPU) executado?
- [ ] Verificado se o gargalo real é o recurso a jusante, antes de mexer no pool?
- [ ] Utilização e tamanho de fila comparados com o baseline, e não só a latência?

---

## 11. Deep Dive

### Configurando o scheduler de virtual threads

O scheduler é um `ForkJoinPool` dedicado, distinto do `commonPool()`, ajustável por propriedades de sistema:

**Tabela 1.5.2-9 — Propriedades do scheduler**

| Propriedade | Significado | Default |
|---|---|---|
| `jdk.virtualThreadScheduler.parallelism` | Número de carriers em operação normal | `availableProcessors()` |
| `jdk.virtualThreadScheduler.maxPoolSize` | Teto de carriers, incluindo as criadas para **compensar** bloqueio não-desmontável | 256 |
| `jdk.virtualThreadScheduler.minRunnable` | Mínimo de carriers não bloqueadas que o scheduler tenta manter | ~metade do parallelism |

A que importa em diagnóstico é `maxPoolSize`: é o teto da compensação por pinning. Um serviço com pinning residual e muita concorrência pode acabar com centenas de carriers — threads de plataforma reais, com stacks reais — que é precisamente o custo que a migração pretendia eliminar. O laboratório da Seção 7 reduz esse teto a 2 para tornar o efeito determinístico.

### Structured Concurrency — ainda preview no baseline

> **Específico de versão (JDK 25):** Structured Concurrency está na **quinta preview, JEP 505**. Não é final, e a API foi **redesenhada**: as subclasses `StructuredTaskScope.ShutdownOnFailure` e `ShutdownOnSuccess`, presentes nas previews anteriores e em praticamente todo o material publicado até 2024, **foram removidas**. O escopo agora é aberto por factory estática e a política é escolhida por um `Joiner`. Requer `--enable-preview`.

```java
// JDK 25 — JEP 505. Falha rápido: cancela as demais se qualquer uma falhar.
try (var scope = StructuredTaskScope.open(
                     StructuredTaskScope.Joiner.<Object>allSuccessfulOrThrow())) {

    Subtask<User>  user  = scope.fork(() -> fetchUser(userId));
    Subtask<Order> order = scope.fork(() -> fetchOrder(orderId));
    Subtask<Stock> stock = scope.fork(() -> fetchStock(itemId));

    scope.join();     // propaga a exceção se alguma subtask falhou

    return build(user.get(), order.get(), stock.get());
}
// Garantia estrutural: ao sair do bloco, nenhuma subtask sobreviveu ao escopo.

// Primeira que der certo vence; as outras são canceladas:
try (var scope = StructuredTaskScope.open(
                     StructuredTaskScope.Joiner.<String>anySuccessfulResultOrThrow())) {
    scope.fork(() -> fetchFromPrimary());
    scope.fork(() -> fetchFromReplica());
    return scope.join();
}
```

> **Pós-baseline:** a **sexta preview** saiu no JDK 26 (JEP 525). Continue tratando a API como instável até que uma JEP a marque como final.

O valor não é sintático. `ExecutorService` e `CompletableFuture` permitem que uma task sobreviva ao método que a criou — vazamento de thread, cancelamento que não propaga, exceção que se perde. O escopo estruturado torna o tempo de vida da concorrência igual ao tempo de vida do bloco, que é o mesmo contrato que `try`/`finally` dá para recursos.

### `ScopedValue` — final no JDK 25

> **Específico de versão (JDK 25):** `ScopedValue` foi **finalizado pelo JEP 506**, depois de previews nos JDKs 21 (JEP 429), 22 (464), 23 (481) e 24 (487). Não requer `--enable-preview` no baseline. A única mudança funcional da quarta preview para a versão final foi a remoção do suporte a `null` em `orElse`, que agora exige um valor não-nulo.

```java
private static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();

ScopedValue.where(CURRENT_USER, user).run(() -> {
    processOrder();       // CURRENT_USER.get() disponível em toda a cadeia de chamadas
    sendNotification();
});
// Fora do bloco, CURRENT_USER.get() lança NoSuchElementException
```

As diferenças que importam frente a `ThreadLocal`: o valor é **imutável** dentro do escopo (não existe `set()`), o tempo de vida é o do bloco (não há como esquecer de limpar), a herança por subtasks é explícita e controlada pelo `StructuredTaskScope`, e o custo de memória por thread é muito menor — o que deixa de ser detalhe quando há um milhão de threads.

### O custo de mount/unmount

Cada transição envolve copiar frames entre o heap e a stack da carrier, atualizar ponteiros internos e reagendar no `ForkJoinPool`. O custo cresce com a **profundidade da pilha** no momento da suspensão — uma VT bloqueando com 200 frames ativos copia mais do que uma com 10.

A regra que decide o uso: virtual threads valem a pena quando o tempo bloqueado é muito maior que o custo de transição. Para I/O de rede ou banco, medido em milissegundos, a transição é ruído. Para uma operação que bloqueia por microssegundos em laço apertado, a transição pode dominar — e aí o pool de plataforma é a escolha certa. Meça com JMH em vez de estimar: o número depende de profundidade de pilha, de GC e de arquitetura.

### Stacks de virtual thread e o GC

A stack de uma VT suspensa é um objeto no heap. Isso tem consequências nos dois sentidos:

- **A favor:** stacks são coletadas automaticamente quando a VT termina; não há fragmentação de memória nativa; o dimensionamento é elástico, e uma VT com pilha rasa custa pouco.
- **Contra:** um milhão de VTs suspensas é um milhão de grafos de objetos vivos que o GC precisa percorrer. Com muitas VTs bloqueadas por longos períodos, a pressão sobre o young gen e o custo de marcação aumentam.

Ao migrar, compare os GC logs antes e depois (Módulo 1.3.2): procure aumento na frequência de young GC e no tempo de marcação. Não é motivo para não migrar; é motivo para não presumir que o perfil de GC ficou igual.

### Compatibilidade de bibliotecas: o que ainda importa no baseline

Tabelas de "esta biblioteca é compatível com virtual threads" publicadas entre 2022 e 2024 tratavam quase inteiramente de pinning por `synchronized`. **O JEP 491 tornou a maior parte desse conteúdo obsoleta**, e reproduzi-lo hoje faz o leitor auditar a coisa errada. No JDK 25, as três perguntas que sobrevivem são:

1. A biblioteca faz **I/O bloqueante por JNI ou FFM** no caminho quente? Essa é a causa residual de pinning que permanece.
2. Ela mantém **estado caro em `ThreadLocal`** assumindo um número limitado de threads?
3. Ela tem **pool interno próprio** que continua sendo o teto real, independentemente do modelo de threading da aplicação?

Nenhuma das três se responde por versão numa tabela: respondem-se com um JFR sob carga no seu ambiente.

---

## 12. Exercícios

### Básico

**B1.** Um serviço tem 4 núcleos, quer 80% de utilização de CPU, gasta 80 ms esperando o banco e 8 ms de CPU por requisição. (a) Calcule o pool pela fórmula de Goetz. (b) Com `λ = 100 req/s` e `W = 88 ms`, calcule quantas requisições estão em voo pela Lei de Little. (c) Os dois números divergem — qual você usaria para dimensionar, e o que a diferença entre eles informa?

**B2.** O que há de errado no código abaixo? Há dois problemas independentes.

```java
ExecutorService executor = Executors.newFixedThreadPool(10);
for (int i = 0; i < 1_000_000; i++) {
    executor.submit(() -> processItem(i));
}
```

**B3.** Cite três situações em que virtual threads trazem ganho e duas em que não trazem, justificando cada uma pelo mecanismo de mount/unmount — não por analogia.

### Intermediário

**I1.** Um thread dump mostra 200 threads em `WAITING (parking)` dentro de `HikariPool.getConnection`. Descreva o diagnóstico completo: o que já se sabe, quais três números você coletaria em seguida, e por que aumentar `maximumPoolSize` do HikariCP pode ser a correção errada.

**I2.** Este código funcionava bem com um pool de 200 threads de plataforma e ficou pior após migrar para virtual threads. Identifique os dois problemas e reescreva.

```java
class SessionManager {
    private static final ThreadLocal<Session> SESSION =
        ThreadLocal.withInitial(() -> new Session(createDBConnection()));

    public void handle(Request req) {
        SESSION.get().execute(req.query());
    }
}
```

**I3.** Um `ThreadPoolExecutor(10, 100, 60s, new ArrayBlockingQueue<>(500))` recebe uma rajada de 400 tasks simultâneas, cada uma com 100 ms de I/O. Quantas threads existirão no pool durante a rajada? Quanto tempo leva para drenar? Se o objetivo era usar as 100 threads, qual mudança mínima alcança isso?

### Avançado

**A1.** Implemente um benchmark JMH comparando `ThreadPoolExecutor` de 50 threads, `newVirtualThreadPerTaskExecutor()`, e virtual threads com `parallelism=2, maxPoolSize=2`, para 500 tasks de 20 ms de I/O simulado. **Antes de executar**, calcule o piso analítico de cada configuração e escreva-o no cabeçalho do benchmark. Depois execute e explique qualquer divergência entre o piso e o medido.

**A2.** Implemente, com `StructuredTaskScope` do JDK 25 (JEP 505, preview), um serviço que busca preço (API externa, ~50 ms), estoque (banco, ~30 ms) e avaliações (cache, ~5 ms) em paralelo, completando em ~50 ms e não em ~85 ms, cancelando as demais se qualquer uma falhar e com timeout total de 200 ms. Explique por que a mesma coisa feita com três `CompletableFuture` não oferece a mesma garantia de cancelamento.

**A3.** Um serviço em JDK 25 com virtual threads não melhorou após a migração. O JFR, com threshold padrão, não mostra `jdk.VirtualThreadPinned`; o async-profiler em modo wall mostra a maior parte do tempo dentro de um método de uma biblioteca de cliente Redis. Descreva o processo completo de diagnóstico: como confirmar ou descartar pinning de forma conclusiva, quais duas causas residuais investigar, como distinguir pinning de simples espera por recurso a jusante, e o que fazer se a biblioteca não puder ser trocada.

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1:** (a) Goetz: `N = 4 × 0,80 × (1 + 80/8) = 4 × 0,80 × 11 = 35,2` → 35 threads. (b) Little: `L = 100 × 0,088 = 8,8` requisições em voo. (c) **Use o de Little, 8,8 — arredondado para cima com folga, algo entre 12 e 15.** A divergência é informativa e é o ponto da questão: Goetz responde "quantas threads eu poderia manter ocupadas até saturar 80% da CPU" — é um **teto**, dado o hardware. Little responde "quantas eu preciso, dada a carga real". Como a carga atual exige apenas ~9, dimensionar 35 apenas reserva memória e adiciona pressão no escalonador sem servir nenhuma requisição a mais. O número de Goetz vira relevante se `λ` crescer: ele diz até onde dá para ir antes de o gargalo virar CPU. Dimensionar por Goetz ignorando Little é o erro mais comum na aplicação da fórmula.

**B2:** (1) `Executors.newFixedThreadPool` usa `LinkedBlockingQueue` **ilimitada**: com um milhão de tasks submetidas mais rápido do que 10 threads conseguem processar, a fila cresce até o `OutOfMemoryError`. Correção: `ThreadPoolExecutor` com `ArrayBlockingQueue` limitada e `CallerRunsPolicy`, que faz o produtor desacelerar. (2) `i` não é efetivamente final, então capturá-la na lambda é **erro de compilação**. Correção: `final int item = i;` dentro do laço. O segundo problema é trivial e o primeiro é o que derruba produção — mas note que o erro de compilação impede que o outro seja descoberto em teste.

**B3:** *Ganham:* (i) serviço HTTP que chama outros serviços — cada chamada bloqueia em socket NIO, ponto de unmount, a carrier vai atender outra requisição; (ii) fan-out para muitas fontes com agregação — a concorrência desejada excede em muito o número de núcleos, e manter isso em threads de plataforma custaria gigabytes de stack; (iii) consumo de fila com processamento leve e I/O dominante — mesma mecânica. *Não ganham:* (i) trabalho puramente de CPU — não existe ponto de unmount, a VT ocupa a carrier de ponta a ponta e o resultado é idêntico a um pool de N núcleos com overhead adicional de agendamento; (ii) trabalho que bloqueia em frame nativo (JNI/FFM) — a continuation não pode ser capturada, a carrier fica presa, e o scheduler ainda paga a compensação criando threads de plataforma extras. O critério em todos os casos é o mesmo: **existe ponto de unmount, e o tempo bloqueado é muito maior que o custo da transição?**

**I1:** *O que já se sabe:* o gargalo não é CPU nem o pool de threads da aplicação — é o pool de conexões, e as 200 threads estão pagando memória e escalonamento para esperar. *Três números a coletar:* (1) `HikariCP activeConnections` versus `maximumPoolSize` — o pool está realmente saturado ou as conexões estão sendo retidas por vazamento?; (2) a **duração real das queries** (`W_query`), que alimenta `L = λ × W`; (3) o `connectionTimeout` e a taxa de `SQLTransientConnectionException`, que dizem se as requisições estão falhando ou apenas esperando. *Por que aumentar pode ser errado:* três razões. Se as conexões estão sendo retidas por vazamento (falta de `try-with-resources`) ou por query lenta, aumentar o pool adia o sintoma e piora o problema. Se o banco é o gargalo real, mais conexões apenas transferem a fila para dentro dele, onde a contenção de lock e o custo de contexto por conexão são maiores — o throughput agregado pode **cair**. E se o banco tem `max_connections` global compartilhado com outros serviços, você resolve o seu incidente causando o de outro. A sequência correta é: medir `W_query`, aplicar Little, comparar com a capacidade declarada do banco, e só então dimensionar — tratando o resultado como um teto que precisa ser defendido por backpressure a montante.

**I2:** *Problema 1 — recurso escasso em `ThreadLocal`.* Com um pool de 200, existiam no máximo 200 `Session` e 200 conexões. Com virtual threads criadas por requisição, cada VT recebe a sua: dez mil requisições simultâneas tentam abrir dez mil conexões, e o banco recusa muito antes disso. *Problema 2 — vazamento.* Não há `remove()` nem fechamento: com threads de pool as `Session` eram reaproveitadas (mascarando o vazamento); com VTs efêmeras, cada uma abandona uma conexão não fechada. *Reescrita:*

```java
class SessionManager {
    private final DataSource ds;   // HikariCP dimensionado por Little

    public void handle(Request req) {
        try (Connection c = ds.getConnection();
             Session s = new Session(c)) {
            s.execute(req.query());
        }
    }
}
```

O recurso escasso volta para um pool explícito e o tempo de vida passa a ser o do bloco. Se houvesse necessidade de propagar **contexto** (usuário, trace id) pela cadeia de chamadas, aí sim `ScopedValue` — mas contexto e cache de recurso são problemas diferentes, e é justamente confundi-los que produz este bug.

**I3:** *Quantas threads:* **10**. As 400 tasks chegam, 10 vão para as threads do core e as outras 390 cabem na fila de 500 — que **aceita**. Como a fila nunca recusa, o pool nunca cresce acima do core, e `maximumPoolSize = 100` é configuração morta durante toda a rajada. *Tempo para drenar:* `⌈400/10⌉ × 100 ms = 4.000 ms` — quarenta vezes o tempo de uma task, com 90 threads disponíveis e nunca criadas. *Mudança mínima:* reduzir a fila para forçar a recusa. Com `ArrayBlockingQueue<>(10)`, as primeiras 10 tasks vão para as core threads, 10 enfileiram e a 21ª faz a fila recusar — o pool então cresce até 100, e o tempo cai para `⌈400/100⌉ × 100 = 400 ms`. Alternativa mais direta: `SynchronousQueue`, que recusa sempre que não há worker livre, fazendo o pool crescer imediatamente até o teto. A lição é a da Seção 4: **em um `ThreadPoolExecutor`, o tamanho da fila é o que controla o crescimento do pool** — não a carga.

**A1:** *Pisos analíticos:* (i) pool de 50 → `⌈500/50⌉ × 20 = 200 ms`; (ii) VT com defaults → ~20 ms, o próprio I/O, mais o custo de criar e agendar 500 VTs; (iii) VT com `parallelism=2, maxPoolSize=2` → também ~20 ms, **desde que haja pontos de unmount**, porque duas carriers bastam para gerenciar 500 VTs bloqueadas — este é o resultado que surpreende e é o objetivo do exercício. *Divergências esperadas e suas causas:* (i) medir acima de 200 ms no caso do pool é normal — há custo de fila e de escalonamento; (ii) o caso VT com defaults pode ficar em 30–60 ms por causa da criação das VTs, e esse delta é justamente o custo que a Seção 11 discute; (iii) se o caso `parallelism=2` ficar próximo de 5.000 ms (`⌈500/2⌉ × 20`), você acidentalmente introduziu um bloqueio **não desmontável** — provavelmente `synchronized` com frame nativo, ou um lock compartilhado entre as tasks — e o benchmark está medindo pinning em vez de agendamento. *O ponto do exercício é calcular antes:* um resultado abaixo do piso significa que o benchmark não fez o trabalho (dead-code elimination, tasks não aguardadas); acima, que existe um custo não modelado. Sem o piso escrito antes, qualquer número parece plausível.

**A2:** Ver a Seção 11 para a API. O timeout total entra como `Joiner` com deadline ou por `scope.join()` com limite de tempo, dependendo da forma disponível na preview em uso — verifique contra o JavaDoc da sua build, porque a API está em preview e mudou entre revisões. *Por que `CompletableFuture` não dá a mesma garantia:* três motivos. (1) `CompletableFuture.cancel()` **não interrompe** a thread que executa a task — ele apenas completa o future excepcionalmente; a computação continua consumindo o recurso a jusante até terminar sozinha. (2) Não existe relação estrutural entre o escopo léxico e o tempo de vida das tasks: se o método retornar por exceção antes do `join`, as tasks continuam rodando, órfãs, sem ninguém para observar o resultado nem o erro. (3) A propagação de exceção é por composição manual (`exceptionally`, `handle`), fácil de esquecer, e uma exceção não tratada em um estágio pode desaparecer em silêncio. O `StructuredTaskScope` resolve os três por construção: o `close()` do try-with-resources **espera e cancela**, o escopo léxico delimita o tempo de vida, e o `Joiner` define a política de erro de forma explícita.

**A3:** *Passo 1 — descartar o falso negativo.* O threshold padrão de 20 ms de `jdk.VirtualThreadPinned` esconde exatamente o caso patológico: pinning curto e altíssima frequência. Refazer a coleta com `jfr configure jdk.VirtualThreadPinned#threshold=1ms` antes de qualquer conclusão. *Passo 2 — ler o stack trace, não presumir a causa.* Se houver eventos, o stack trace do evento diz onde. No JDK 25 as causas possíveis são duas: frame nativo (JNI/FFM) entre o bloqueio e a base da pilha, ou bloqueio dentro de `<clinit>`. `synchronized` **não** é candidato — e essa é a diferença entre este gabarito e o conselho que ainda circula. *Passo 3 — distinguir pinning de espera legítima.* São observacionalmente parecidos e a distinção é decisiva. Pinning: as **carriers** ficam ocupadas, o número de carriers cresce em direção a `maxPoolSize` (visível no thread dump como threads `ForkJoinPool` numerosas), e há eventos `VirtualThreadPinned`. Espera por recurso: as carriers ficam **ociosas**, as VTs acumulam em `jdk.ThreadPark` no frame do pool de conexões, e não há evento de pinning nenhum. O segundo caso é o do Caso 1 da Seção 8 e se resolve dimensionando o downstream, não mexendo em threading. *Passo 4 — mitigar sem trocar a biblioteca.* Isolar as chamadas que passam pelo caminho nativo em um `ExecutorService` de plataforma pequeno e dedicado, mantendo o resto do fluxo em VTs; dimensionar esse pool por Little sobre a latência daquelas chamadas; e, se a compensação estiver criando carriers demais, limitar `jdk.virtualThreadScheduler.maxPoolSize` para tornar o custo visível e limitado em vez de silencioso. Trocar a biblioteca por uma sem código nativo continua sendo a correção definitiva — mas agora por uma razão verificada, e não pela razão errada.

</details>

---

## 13. Resumo Executivo

- **Uma thread de plataforma custa cerca de 1 MB de stack reservada** (`ThreadStackSize = 1024` KB em Linux x86-64 e aarch64) mais uma entidade escalonável no kernel. O RSS acompanha o uso real da pilha, mas o teto de threads é uma restrição arquitetural concreta.
- **Virtual threads não criam paralelismo; elas eliminam o custo de esperar.** A VT cede a carrier cooperativamente em pontos de bloqueio conhecidos — por isso resolvem I/O e não resolvem CPU.
- **No JDK 24+ (JEP 491), `synchronized` não faz mais pinning.** A orientação de trocar por `ReentrantLock` está obsoleta, e `-Djdk.tracePinnedThreads` foi **removida**: é aceita na linha de comando e não faz nada.
- **As causas residuais de pinning são frames nativos (JNI/FFM) e class initializers.** Detecção pelo evento JFR `jdk.VirtualThreadPinned` — cujo threshold padrão de **20 ms esconde justamente o caso patológico**.
- **`jstack` não lista virtual threads.** O dump sai curto e a leitura natural é o oposto da realidade. Use `jcmd <pid> Thread.dump_to_file -format=json`.
- **O `ThreadPoolExecutor` enfileira antes de crescer.** Ele só cria thread acima do core quando a fila **recusa** — com fila ilimitada, `maximumPoolSize` é configuração morta e `Executors.newFixedThreadPool` cresce a fila até o `OutOfMemoryError`.
- **Dimensione com Little (`L = λ × W`) e trate a fórmula de Goetz como teto de CPU, não como alvo.** O alvo é o menor entre os dois e a capacidade real do recurso a jusante.
- **A curva de fila é hiperbólica:** em 80% de utilização a espera já é ~4× o tempo de serviço; em 90%, ~9×. Headroom de 30% não é folga, é ficar do lado esquerdo da assíntota.
- **Migrar para virtual threads remove o gargalo que escondia os outros.** O pool de threads também limitava a concorrência a jusante — ao removê-lo, esse limite precisa ser declarado explicitamente, ao lado do recurso que ele protege.
- **`ThreadLocal` não é anti-pattern com VTs; cachear recurso caro por thread é.** `ScopedValue` (JEP 506, **final no 25**) substitui o uso como contexto; para cache, a resposta é um pool.
- **Structured Concurrency continua preview no baseline (JEP 505, quinta rodada)**, com API redesenhada em torno de `StructuredTaskScope.open(Joiner...)` — `ShutdownOnFailure` e `ShutdownOnSuccess` foram removidas.
- **Biased locking foi desabilitado no JDK 15 (JEP 374) e removido no 18** (JDK-8256425), por custo de manutenção do caminho de revogação — decisão anterior às virtual threads e sem relação com elas.
- **Um lab comparativo só prova algo se respeitar o limite inferior analítico das duas variantes.** Calcule o piso antes de medir; um resultado abaixo dele significa que o experimento está errado.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.6.1

Este módulo fechou o Pilar 5 do Nível 1. Você sabe raciocinar sobre visibilidade entre threads (1.5.1) e sobre o custo, o escalonamento e o dimensionamento das threads em si (1.5.2). Em vários pontos a resposta foi "colete um JFR" ou "rode o async-profiler em modo wall" — sem explicar como essas ferramentas funcionam nem como ler o que produzem.

O **Módulo 1.6.1 — JFR e async-profiler: Introdução** abre o Pilar 6 e paga essa dívida.

### O que você aprenderá

- Como o JFR funciona por dentro: buffers, eventos, thresholds — e por que o threshold padrão escondeu o pinning deste módulo.
- Overhead real de profiling contínuo, e como medi-lo em vez de aceitar o número do marketing.
- async-profiler: amostragem por `perf_events`, safepoint bias, e por que wall-clock e CPU respondem perguntas diferentes.
- Como ler um flame graph — inclusive o que ele **não** consegue mostrar.
- Custom events de JFR para instrumentar as métricas de pool e de concorrência deste módulo.

### Evolução de conhecimento

**Tabela 1.5.2-10 — Da concorrência à observabilidade**

| Conceito em 1.5.2 | Como evolui em 1.6.1 |
|---|---|
| `jdk.VirtualThreadPinned` e seu threshold | O modelo de eventos do JFR e como calibrar uma configuração |
| async-profiler `-e wall -t` | On-CPU × off-CPU, e por que a escolha do modo determina a resposta |
| Thread dump por `jcmd` | Amostragem contínua em vez de instantâneo pontual |
| Métricas de pool via JMX | Custom events de JFR correlacionados com a linha do tempo |
| "Colete 60 s de JFR" | Quanto custa coletar, e como provar que a coleta não distorceu a medida |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444) | JEP | A especificação final (JDK 21), com as decisões de projeto e os limites declarados pelos autores. |
| [JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491) | JEP | O que mudou no JDK 24 e por quê — inclusive a remoção de `jdk.tracePinnedThreads`. Leitura obrigatória antes de aplicar qualquer conselho de pinning anterior a 2025. |
| [JEP 506 — Scoped Values](https://openjdk.org/jeps/506) | JEP | Final no JDK 25. A alternativa a `ThreadLocal` para contexto, com o histórico das cinco previews. |
| [JEP 505 — Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505) | JEP | A API atual e a justificativa do redesenho em torno de `open()` e `Joiner`. |
| [Ron Pressler — "Virtual Threads: New Foundations for High-Scale Java Applications"](https://www.infoq.com/articles/java-virtual-threads/) | Artigo | O modelo mental do autor do Loom: por que thread-per-request é o modelo certo e o que precisava mudar no runtime para viabilizá-lo. |
| [Oracle — *Virtual Threads* (Core Libraries Guide, JDK 25)](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html) | Documentação | A referência operacional atualizada: escalonador, propriedades de sistema, diagnóstico e armadilhas de migração. |
| Brian Goetz et al. — *Java Concurrency in Practice*, cap. 8 | Livro | Dimensionamento de pool, políticas de saturação e o raciocínio por trás da fórmula da Seção 3. As APIs são pré-Loom; o método de dimensionar, não. |
| [OpenJDK — `Continuation.java`, `VirtualThread.java`](https://github.com/openjdk/jdk/tree/master/src/java.base/share/classes/jdk/internal/vm) | Código | Para quem quiser ver mount/unmount e a captura de continuation na fonte, sem intermediários. |
