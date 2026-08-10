# Módulo 1.1.3 — Latência, Throughput e Little's Law: Modelos Mentais Quantitativos

> **Pré-requisitos:** [Módulo 1.1.1 — Metodologia de Performance Engineering], [Módulo 1.1.2 — Estatística para Performance]
> **Tempo estimado:** 2–3 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Toda a aritmética é derivável das premissas declaradas.

Uma equipe recebeu um alerta: p99 do serviço de consulta de catálogo em 8 segundos. CPU em 12%. Banco de dados saudável. Nenhuma exceção nos logs. Todas as métricas individuais diziam que o sistema estava ocioso — e as requisições levavam 8 segundos.

O dump de threads revelou o padrão:

```
http-nio-8080-exec-1    → TIMED_WAITING (aguardando conexão do pool)
http-nio-8080-exec-2    → TIMED_WAITING (aguardando conexão do pool)
...
http-nio-8080-exec-200  → TIMED_WAITING (aguardando conexão do pool)
```

O pool HikariCP estava em `maximumPoolSize=10` — o default. O Tomcat tinha 200 threads. Cada conexão atendia, em média, 20 threads em fila.

A correção imediata foi aumentar o pool. Mas a pergunta que ninguém sabia responder era outra: **quantas conexões esse sistema precisa?** Não é "o máximo possível", nem "o default do framework". É um número calculável a partir de três grandezas que a equipe já media — e o modelo que as conecta se chama **Lei de Little**.

### Por que isso importa

Sem um modelo quantitativo, decisões de sizing são intuição e folclore:

**Tabela 1.1.3-1 — Decisões de sizing sem modelo**

| Raciocínio sem modelo | Consequência |
|---|---|
| "200 threads → preciso de 200 conexões de banco" | Pool 10–15× superdimensionado; conexões ociosas consumindo recursos no banco |
| "Meu pool tem 10 conexões, é o default, deve servir" | Satura em carga moderada; o p99 colapsa sem aviso |
| "Mais threads = mais throughput" | Em sistemas I/O-bound o throughput não escala; em CPU-bound, piora |
| "90% de utilização é eficiente" | Latência total 10× o tempo de serviço (Módulo 1.1.1, Tabela 1.1.1-6) |

### Impacto real em produção

- **Thread pool superdimensionado:** equipes configuram 200–500 threads onde 50–100 bastariam. Cada platform thread reserva ~1 MB de stack (Seção 4) — em container com limite de memória, isso é orçamento gasto sem retorno.
- **Pool de conexões sub-dimensionado:** o incidente clássico acima — CPU baixa, latência alta, threads paradas. Invisível sem o modelo, porque nenhuma métrica de saturação dispara.
- **Saturação gradual:** um sistema a 70% de utilização hoje satura com 30% de crescimento de carga. Sem o modelo, o ponto de ruptura só aparece no incidente.

### Sintomas comuns

- CPU baixa **e** latência alta simultaneamente — a assinatura de gargalo que não é CPU.
- "O sistema está ocioso mas está lento."
- Latência que cresce sem que o throughput cresça junto.
- Thread pool configurado como `nCores × 8` sem nenhuma justificativa calculada.

---

## 2. Fundamentos Conceituais

### As três grandezas fundamentais

Todo sistema que processa requisições é descrito por três grandezas:

**Figura 1.1.3-1 — As três grandezas**

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  λ (lambda)          N                    R                     │
│  Taxa de chegada     Concorrência         Tempo de residência   │
│  [req/s]             [req em voo]         [s/req]               │
│                                                                 │
│  "Quantas chegam     "Quantas estão       "Quanto tempo cada    │
│   por segundo?"       no sistema           requisição passa     │
│                       agora?"              no sistema?"         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

A **Lei de Little** (John D.C. Little, MIT, 1961) estabelece:

```
╔════════════════════════════════╗
║                                ║
║        N  =  λ  ×  R           ║
║                                ║
║   concorrência = throughput    ║
║                  × latência    ║
╚════════════════════════════════╝
```

Esta é a notação usada em todo o curso: `R` é o tempo de residência (a latência total), e decompõe-se em `R = W + S`, onde `W` é a espera em fila e `S` o tempo de serviço.

As três formas, conforme a incógnita:

```
N = λ × R   → "Dado throughput e latência, quanta concorrência preciso?"
λ = N / R   → "Dada concorrência e latência, qual o throughput máximo?"
R = N / λ   → "Dada concorrência e throughput, qual a latência esperada?"
```

A segunda forma é a mais subestimada: ela diz que **um recurso com `N` slots e tempo de serviço `S` tem teto de throughput `N/S`, e nenhuma quantidade de threads a montante muda isso.** É o que o laboratório da Seção 7 demonstra.

### Diagrama de fluxo

```
Chegada          Fila de espera          Em serviço        Saída
λ req/s  ──────► [W = tempo de espera] ► [S = serviço] ──► λ req/s (estável)

R = W + S                (latência total = espera + serviço)
N = N_fila + N_serviço   (concorrência total)
```

A lei se aplica ao sistema inteiro **e a cada componente separadamente** — é o que permite dimensionar thread pool e pool de conexões como subsistemas independentes:

- Para a fila: `N_fila = λ × W`
- Para o servidor: `N_serviço = λ × S`

### Utilização e o joelho da curva

A **utilização** `ρ` de um recurso é a fração do tempo em que ele está ocupado:

```
ρ = λ / μ = throughput_atual / throughput_máximo
```

No modelo M/M/1, a latência total em função da utilização é `R = S / (1 − ρ)`:

**Tabela 1.1.3-2 — Latência total vs. utilização (M/M/1)**

| Utilização `ρ` | `R / S` | Latência com `S` = 10 ms |
|---|---|---|
| 50% | 2,0× | 20 ms |
| 70% | 3,3× | 33 ms |
| 80% | 5,0× | 50 ms |
| 90% | 10,0× | 100 ms |
| 95% | 20,0× | 200 ms |
| 99% | 100× | 1.000 ms |

É a mesma tabela do Módulo 1.1.1 (Tabela 1.1.1-6), coluna de latência total. Lá ela aparece também na forma de espera em fila (`W/S = ρ/(1−ρ)`), que é sempre uma unidade menor — confusão frequente quando duas fontes citam "o multiplicador a 90%" e uma diz 9× e a outra 10×.

A curva tem um "joelho" entre 70% e 80%: acima disso, a latência cresce mais rápido que a utilização, e pequenas variações de carga produzem grandes variações de latência.

---

## 3. Base Teórica

### Derivação intuitiva da Lei de Little

Imagine uma padaria. A cada minuto entram 5 clientes (λ = 5/min) e cada cliente fica em média 4 minutos (R = 4 min). Quantos clientes há dentro em um instante qualquer?

```
N = λ × R = 5 clientes/min × 4 min = 20 clientes
```

O que torna a lei poderosa é o que ela **não** exige: nada sobre a distribuição de chegadas, nada sobre a distribuição do tempo de serviço, nada sobre o número de atendentes ou a topologia das filas. A única hipótese é **estabilidade** — em média, saem tantos clientes quanto entram. É por isso que ela vale igualmente para uma fila de supermercado, um pool de conexões e o heap da JVM (Seção 11).

> **Fonte primária:** Little, J.D.C. (1961). "A Proof for the Queuing Formula: L = λW". *Operations Research*, 9(3), 383–387.

### A fórmula M/M/1

O modelo M/M/1 (chegadas Poisson, tempo de serviço exponencial, 1 servidor) descreve o sistema de fila mais simples:

```
W      = S × ρ / (1 - ρ)     ← espera na fila
R      = S + W = S / (1 - ρ) ← tempo de residência total
N_fila = λ × W = ρ² / (1 - ρ)
N_serviço = ρ                ← fração do tempo com o servidor ocupado
```

Diferentemente da Lei de Little, o M/M/1 **tem** hipóteses fortes sobre as distribuições, e sistemas reais frequentemente as violam (Seção 9, anti-pattern 3). Use-o como modelo de ordem de grandeza e de *forma da curva*, não como previsão numérica para SLO contratual.

### M/M/c: por que múltiplos servidores mudam tudo

Com `c` servidores (um pool de `c` conexões, por exemplo), a utilização por servidor é `ρ = λ / (c × μ)`, e a espera em fila é dada pela fórmula de **Erlang-C**:

```
C(c, ρ) = probabilidade de a requisição precisar esperar
W       = C(c, ρ) × S / (c × (1 - ρ))
R       = S + W
```

O efeito é grande e contraintuitivo:

**Tabela 1.1.3-3 — M/M/1 vs. M/M/c à mesma utilização (Erlang-C exato)**

| Sistema | Utilização | `R / S` |
|---|---|---|
| 1 servidor | 80% | **5,00×** |
| 2 servidores | 80% cada | **2,78×** |
| 2 servidores | 40% cada (capacidade dobrada, mesma carga) | **1,19×** |

Duas leituras distintas, frequentemente confundidas:

- **Mesma utilização, mais servidores** (linhas 1 → 2): dividir a mesma carga entre dois servidores igualmente ocupados já reduz a latência quase pela metade, porque a chance de encontrar *todos* ocupados cai.
- **Dobrar a capacidade** (linhas 1 → 3): sai de 5,00×S para 1,19×S — uma melhora de **4,2×** na latência, ao custo de 2× em capacidade. Perto da saturação, o retorno de adicionar capacidade é fortemente super-linear.

> **Armadilha:** os números acima vêm da fórmula fechada de Erlang-C, não de uma aproximação. Ainda assim, eles herdam as hipóteses do M/M/c (chegadas Poisson, serviço exponencial, servidores homogêneos). Para dimensionamento que vai para produção, valide contra medição real; para SLO contratual, meça. A fórmula serve para saber **de que ordem** é o ganho antes de gastar dinheiro — e para saber que a resposta não é "2×".

### Lei de Amdahl aplicada a pools

A Lei de Amdahl (Módulo 1.1.1, Seção 3) limita o ganho de paralelismo:

```
Se 30% do trabalho é serial (ex.: um lock no hot path):
Speedup(N) = 1 / (0,30 + 0,70/N)

Com  10 threads: 1 / (0,30 + 0,070) = 2,70×
Com 100 threads: 1 / (0,30 + 0,007) = 3,26×
Com   ∞ threads: 1 / 0,30           = 3,33×  ← o teto
```

**Implicação:** com contenção serial significativa, aumentar o pool tem retorno decrescente e um teto rígido. A Seção 11 mostra o que a Universal Scalability Law acrescenta: acima de certo ponto, o throughput não apenas para de crescer — ele **cai**.

### USE Method e RED Method

**USE Method** (Brendan Gregg): para cada **recurso**, medir Utilization, Saturation, Errors.

**Tabela 1.1.3-4 — USE aplicado a uma JVM**

| Dimensão | Pergunta | Exemplo |
|---|---|---|
| **U**tilization | % do tempo ocupado | CPU: 75%. Pool: 90% das conexões em uso. |
| **S**aturation | Trabalho que não consegue ser processado (fila) | `ThreadPoolExecutor` com 500 tasks pendentes |
| **E**rrors | Erros do recurso | 12 `SQLTransientConnectionException`/min por timeout de pool |

**RED Method** (Tom Wilkie): para cada **serviço/endpoint**, medir Rate, Errors, Duration.

> **Insight:** USE e RED são complementares, e a diferença é o objeto de análise: RED olha o *serviço* e revela **que** há um problema; USE olha o *recurso* e revela **onde** ele está. O incidente da Seção 1 tinha RED gritando (Duration alta) e nenhuma métrica USE sendo olhada — por isso "o sistema parecia ocioso".

### Latência e throughput não são inversos

```
Cenário A: 1 thread, 1 requisição por vez, S = 10 ms
  Throughput = 100 req/s.  Latência = 10 ms.

Cenário B: 10 threads paralelas, S = 10 ms, sem contenção
  Throughput = 1.000 req/s.  Latência = 10 ms.   ← 10× o throughput, mesma latência

Cenário C: 10 threads disputando um lock que serializa o trabalho
  Throughput = 100 req/s (igual ao A!).  Latência = 100 ms (10× pior que A).
  → mais threads + contenção = pior nas duas dimensões
```

O cenário C é o do Módulo 1.1.1: o lock do `MetricsCollector` limitava throughput *e* inflava latência simultaneamente.

---

## 4. Funcionamento na JVM

### Platform threads e a Lei de Little

Cada platform thread reserva um stack de tamanho fixo — **1 MB por default em Linux x86-64**, no JDK 25 como nos anteriores:

```bash
java -XX:+PrintFlagsFinal -version | grep ThreadStackSize
```

> **Armadilha:** esse 1 MB é espaço de endereçamento **reservado**, não memória física commitada. As páginas são commitadas conforme a thread realmente usa a pilha, então 500 threads reservam ~500 MB de endereçamento virtual mas contribuem com muito menos para o RSS. A distinção é decisiva em container: o limite do cgroup enxerga RSS, mas `ulimit`/overcommit e o próprio `Xss` enxergam a reserva. O Módulo 2.7.1 trata container-awareness.

Na Lei de Little, uma thread parada esperando um recurso é uma unidade em `N_fila`: está no sistema (conta em `N`), não está sendo servida (não conta em `N_serviço`), e ainda assim ocupa um slot de thread.

```
200 threads aguardando conexão de banco:
  N          = 200  (todas ocupando slots de thread)
  N_fila     = 200  (todas esperando)
  N_serviço  = 0    (nenhuma sendo processada)
  λ          = 0 req/s completadas enquanto todas esperam
```

### Virtual threads mudam o gargalo de lugar

Virtual threads (JEP 444, final no JDK 21) desfazem a relação 1:1 entre thread de aplicação e thread do SO. O scheduler é um `ForkJoinPool` cujo paralelismo default é `Runtime.availableProcessors()`.

```
Platform threads:
  200 threads bloqueadas = 200 stacks reservados + 200 threads do SO ocupadas
  Throughput: zero enquanto todas esperam

Virtual threads:
  200.000 virtual threads bloqueadas = stacks no heap, que encolhem quando
  a thread é desmontada; ordens de grandeza abaixo de 1 MB cada
  Carrier threads: liberadas quando a VT bloqueia → disponíveis para outras VTs
```

O footprint de uma virtual thread é dominado pelo *stack chunk* que ela mantém no heap, e esse chunk **varia com a profundidade real da pilha** — de centenas de bytes para uma pilha rasa a alguns KB para uma profunda. Não existe um número fixo: meça o seu com `jcmd <PID> GC.heap_info` antes e depois, ou com NMT.

> **Específico de versão (JDK 24+):** a orientação clássica "troque `synchronized` por `ReentrantLock` para evitar pinning de virtual thread" está **obsoleta**. A JEP 491 (JDK 24) eliminou o pinning por `synchronized`; escolha entre monitor e `j.u.c.locks` pela semântica, não por pinning. Restam casos residuais — frames nativos (JNI e downcalls FFM) e class initializers — observáveis pelo evento JFR `jdk.VirtualThreadPinned`. A propriedade `jdk.tracePinnedThreads` foi **removida** no JDK 24 e defini-la não tem efeito.

**Implicação para a Lei de Little:** com virtual threads, `N` deixa de ser limitado pelo número de threads e passa a ser limitado pelo recurso downstream. O pool de conexões, que antes dividia a culpa com o thread pool, vira o único gargalo relevante — e fica *mais fácil* saturá-lo, porque agora há muito mais requisições capazes de chegar até ele.

```java
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

// O sizing do pool de banco NÃO muda: continua N_db = λ × R_db × fator.
// O que muda é que agora nada a montante o protege da carga real.
```

### Como o HikariCP entrega conexões

O HikariCP não usa um `Semaphore`. Ele usa uma estrutura própria, o **`ConcurrentBag`**, e `getConnection()` percorre três caminhos em ordem crescente de custo:

```
getConnection(timeout = connectionTimeout, default 30s):

  1. Lista thread-local de conexões usadas recentemente por esta thread.
     Sem contenção, sem sincronização — o caminho rápido.

  2. Varredura da lista compartilhada, tentando um CAS de
     NOT_IN_USE → IN_USE em alguma conexão livre.

  3. Enfileira-se como waiter e faz poll com handoff direto (estilo
     SynchronousQueue) pelo tempo restante do timeout.
     A thread fica PARKED aqui — estado TIMED_WAITING.

  Se o timeout expira: lança SQLTransientConnectionException
  ("HikariPool-1 - Connection is not available, request timed out after Nms")
```

> **Armadilha:** `SQLTransientConnectionException` por timeout é diferente de `PoolInitializationException`, que ocorre **na inicialização** do pool quando a primeira conexão não pode ser estabelecida. Confundir as duas manda a investigação para o lado errado: a primeira é um problema de dimensionamento ou de latência downstream; a segunda é conectividade ou credencial.

Mapeando para a Lei de Little: `connectionTimeout` é o **teto de `W`**. Quando `W > connectionTimeout` para uma fração relevante das requisições, o pool começa a lançar exceções — e esse é o sinal inequívoco de que `N_db_necessário > maximumPoolSize`.

> **Insight:** o passo 2 permite que uma thread recém-chegada "roube" uma conexão que um waiter do passo 3 estava prestes a receber. Isso é ótimo para throughput médio e péssimo para a cauda: o waiter azarado volta a esperar com o timeout já reduzido. É um gerador de p99 que nenhuma média revela — exatamente a classe de fenômeno do Módulo 1.1.2.

### Observando filas e esperas com JFR

O evento a usar depende de **como** a thread está esperando:

**Tabela 1.1.3-5 — Qual evento JFR para qual espera**

| Como a thread espera | Estado | Evento JFR |
|---|---|---|
| Entrar em bloco `synchronized` | `BLOCKED` | `jdk.JavaMonitorEnter` |
| `Object.wait()` | `WAITING` | `jdk.JavaMonitorWait` |
| `LockSupport.park()` — `ReentrantLock`, `Semaphore`, `SynchronousQueue`, **pool de conexões** | `WAITING` / `TIMED_WAITING` | `jdk.ThreadPark` |

```bash
# Espera por conexão de pool: o evento é ThreadPark, NÃO JavaMonitorEnter
jfr print --events jdk.ThreadPark recording.jfr | grep -B 5 -A 10 "HikariPool"

# Contenção de monitor de verdade (synchronized)
jfr print --events jdk.JavaMonitorEnter recording.jfr
```

> **Armadilha:** os três eventos têm `threshold = 10 ms` em `profile.jfc` (20 ms em `default.jfc`). Um pool que faz cada requisição esperar 6 ms é invisível — e a 800 req/s isso é meio segundo de espera acumulada por segundo de operação. Baixe o limiar com `jfr configure` quando for caçar contenção (Módulo 1.1.1, Seção 5).

### `ThreadPoolExecutor`: a regra de crescimento que quase ninguém sabe

O `ThreadPoolExecutor` **aproxima-se** de uma fila M/M/c, mas não a implementa — chegadas e serviço reais raramente são Poisson/exponenciais. Mais importante que a analogia é a regra de crescimento, que é contraintuitiva:

```
Ao receber uma task, o TPE decide nesta ordem:

  1. threads < corePoolSize            → cria uma thread nova
  2. senão, tenta ENFILEIRAR a task    → se couber na fila, para por aqui
  3. só se a fila REJEITAR (estiver cheia) e threads < maximumPoolSize
                                        → cria uma thread nova
  4. senão                              → RejectedExecutionHandler
```

O passo 2 vem **antes** do 3. A consequência prática desmonta uma configuração muito comum:

```java
// Intenção: "pool que cresce de 10 até 50 threads sob carga"
// Realidade: fica em 10 threads até haver 100 tasks na fila.
// Sob quase toda carga, maximumPoolSize=50 é configuração morta.
new ThreadPoolExecutor(
    10, 50, 60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(100));

// Se você quer elasticidade real, a fila precisa rejeitar cedo:
new ThreadPoolExecutor(
    10, 50, 60, TimeUnit.SECONDS,
    new SynchronousQueue<>());   // não armazena: entrega ou rejeita
```

E a fila ilimitada:

```java
// Executors.newFixedThreadPool(50) usa LinkedBlockingQueue SEM limite
new ThreadPoolExecutor(50, 50, 0, TimeUnit.MILLISECONDS,
    new LinkedBlockingQueue<>());
```

Com fila ilimitada o passo 3 nunca acontece, e `maximumPoolSize` é irrelevante por construção. Pior: quando `λ_entrada > λ_saída`, `N` cresce indefinidamente.

> **Insight:** é comum dizer que a fila ilimitada "quebra a Lei de Little". Não quebra — o que ela quebra é a premissa de **steady state** (Seção 6). A lei continua valendo e, de fato, é ela que descreve o desastre: com `N` crescendo sem limite e `λ` estável, `R = N/λ` cresce junto, sem teto. A lei não falha; ela prevê.

---

## 5. Ferramentas e Instrumentação

### Medindo `N`, `λ` e `R` em uma JVM

**Taxa de chegada (λ):**

```promql
rate(http_server_requests_seconds_count{uri="/api/orders"}[1m])
```

**Latência (R):**

```promql
histogram_quantile(0.99,
  sum(rate(http_server_requests_seconds_bucket{uri="/api/orders"}[1m])) by (le)
)
```

Note o `sum(...) by (le)` antes do quantil — agregação correta entre instâncias, pela regra do Módulo 1.1.2, Seção 3.

**Concorrência (N) — requisições em voo:** via MBeans do container.

```
# Spring Boot com Tomcat embarcado:
Tomcat:type=ThreadPool,name="http-nio-8080"  → currentThreadsBusy

# Tomcat standalone, o domínio é outro:
Catalina:type=ThreadPool,name="http-nio-8080" → currentThreadsBusy
```

```
# HikariCP expõe o pool diretamente:
com.zaxxer.hikari:type=Pool (HikariPool-1)
  → ActiveConnections, IdleConnections, ThreadsAwaitingConnection
```

`ThreadsAwaitingConnection` é a métrica de **saturação** do USE aplicada ao pool: se ela é consistentemente > 0, `N_db_necessário` excede o `maximumPoolSize`.

### A Lei de Little como *sanity check* de medições

Se você mediu `λ` e `R` independentemente e observou `N` diretamente, os três precisam satisfazer `N ≈ λ × R`. Inconsistência significa que **alguma medição está errada** — e essa é a primeira verificação a fazer diante de qualquer anomalia.

```
Exemplo de inconsistência:
  λ medido:     500 req/s   (contador de requisições)
  R medido:     200 ms      (APM, p50)
  N observado:  500 threads ativas

  N_esperado = 500 × 0,200 = 100 threads
  N_observado (500) >> N_esperado (100)  → INCONSISTENTE

  Causas prováveis:
  1. O APM mede o tempo de processamento (S), não o de residência (R) —
     o tempo na fila do conector não está sendo contado
  2. Threads "fantasma": pools ociosos, threads de outro subsistema
     sendo contadas como threads de requisição
  3. λ conta apenas requisições concluídas, ignorando as em voo
```

A causa 1 é de longe a mais comum, e tem consequência direta: se o seu APM não enxerga o tempo de fila, o seu p99 está subestimado exatamente quando o sistema está pior.

### Utilização de CPU via JFR

```bash
jcmd $(pgrep -f OrderService) JFR.start \
    duration=60s settings=profile filename=/tmp/cpu.jfr

jfr print --events jdk.CPULoad /tmp/cpu.jfr | head -20

# jdk.CPULoad {
#   startTime    = 10:42:15.001
#   jvmUser      = 0.68     ← 68% de CPU em código Java
#   jvmSystem    = 0.04     ← 4% em syscalls
#   machineTotal = 0.72     ← total da máquina
# }
```

A leitura combinada é o que interessa: `machineTotal` baixo com latência alta é a assinatura de gargalo que **não** é CPU — e manda a investigação para pools, I/O e locks.

---

## 6. Metodologia Prática

### Sizing de thread pool

```
N_threads = λ_target × R_esperado × fator_segurança

Exemplo (serviço de checkout):
  λ_target        = 800 req/s no pico
  R_esperado      = 150 ms
  fator_segurança = 1,3

  N_threads = 800 × 0,150 × 1,3 = 156 → configurar 160

  Validação: utilização = (800 × 0,150) / 160 = 75% → zona aceitável
```

### Sizing de pool de conexões

O pool de conexões é um subsistema independente: aplique a lei com `R_db`, **não** com `R_total`.

```
N_conexoes = λ × R_db × fator_segurança

Exemplo:
  λ               = 800 req/s
  R_db            = 12 ms (tempo médio de query)
  fator_segurança = 1,3

  N_conexoes = 800 × 0,012 × 1,3 = 12,5 → pool de 13–15

  NÃO 200 (número de threads). NÃO 10 (o default).
```

> **Nota sobre o default do HikariCP:** `maximumPoolSize=10` é deliberadamente conservador, e a documentação do projeto argumenta que pools pequenos frequentemente superam pools grandes — um banco atende queries mais rápido com menos conexões concorrentes disputando CPU, disco e locks. O ponto não é que 10 seja errado; é que 10 é uma *hipótese sobre o seu workload*. Calcule, e se o número der muito maior que 10, investigue **por que** `R_db` é tão alto antes de simplesmente aumentar o pool.

### Triagem: qual problema eu tenho?

**Tabela 1.1.3-6 — Matriz de diagnóstico**

| Sintoma | Métrica diagnóstica | Causa provável | Ação |
|---|---|---|---|
| Latência alta, CPU alta | CPU ≥ 80%, threads `RUNNABLE` | CPU-bound | Otimizar hot path (Amdahl primeiro) |
| Latência alta, CPU baixa | Threads em `TIMED_WAITING`, `ThreadsAwaitingConnection` > 0 | Pool saturado ou I/O-bound | Calcular `N` e redimensionar, ou otimizar downstream |
| Latência alta, pouco tráfego | Threads `BLOCKED` em monitor | Contenção de lock | Reduzir a seção serial |
| Throughput abaixo do alvo | `λ_real << λ_target` | Pool exaurido ou CPU saturada | Calcular `N` com a Lei de Little |
| Latência cresce com o tempo | `N` cresce monotonicamente | Fila acumulando (instabilidade) | Reduzir `λ` ou aumentar capacidade |

### Zona segura de utilização

**Tabela 1.1.3-7 — Utilização máxima por tolerância de latência (M/M/1)**

| Degradação aceitável | `R / S` | Utilização máxima |
|---|---|---|
| 100% (dobrar) | ≤ 2× | ρ ≤ 50% |
| 200% | ≤ 3× | ρ ≤ 67% |
| 400% | ≤ 5× | ρ ≤ 80% |
| 900% | ≤ 10× | ρ ≤ 90% |

**Implicação:** planejar para "90% de eficiência" é planejar para violar o SLO. Sistemas de produção saudáveis operam entre 50% e 70% no recurso crítico — e a folga não é desperdício, é o orçamento que absorve variação de carga.

### Steady state: quando a lei se aplica

A Lei de Little exige estado estável — a fila não pode estar crescendo nem encolhendo sistematicamente.

```
Indicadores de steady state:
  ✓ Throughput estável (variação < 5% entre janelas de 10 s)
  ✓ Latência estável (não crescendo monotonicamente)
  ✓ Filas internas constantes
  ✓ Heap oscilando em torno de um valor estável

Indicadores de NÃO-steady state (resultados não confiáveis):
  ✗ Latência crescendo monotonicamente → fila aumentando
  ✗ Taxa de erros crescendo → sistema além da capacidade
  ✗ Heap crescendo sem retorno após GC → leak ou pressão de memória
```

Medir durante o ramp-up de um load test e reportar o resultado como capacidade é o erro mais comum aqui (exercício I3).

---

## 7. Hands-on / Laboratório

### Objetivo

Verificar a Lei de Little empiricamente — medir `N`, `λ` e `R` de forma independente e conferir que `N ≈ λ × R` — e observar o colapso de throughput quando um pool downstream limita a concorrência.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos (os labs usam centenas de threads)
RAM:      mínimo 2 GB disponíveis
Tempo:    ~1 min de execução + 60–90 min de análise
```

Reaproveite o projeto e o `Dockerfile` do laboratório 1.1.1 — a dependência `HdrHistogram` já está lá e é usada na Parte 2, pelas razões do Módulo 1.1.2.

```bash
cd lab-1.1.1
docker build -t lab-1.1.3 .
docker run --rm --cpus=4 --entrypoint java lab-1.1.3 -cp target/benchmarks.jar lab.LittlesLawDemo
```

### Parte 1 — Verificando `N = λ × R`

O ponto delicado é medir `N`. Amostrar a concorrência **na chegada de cada requisição** dá a média vista pelas chegadas, que só coincide com a média temporal sob hipóteses que este lab não satisfaz. A medição correta é amostrar em **intervalos fixos de tempo**, com uma thread independente:

**Listing 1.1.3-1 — `src/main/java/lab/LittlesLawDemo.java`**

```java
package lab;

import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class LittlesLawDemo {

    static final AtomicLong    totalCompleted  = new AtomicLong();
    static final AtomicLong    totalLatencyMs  = new AtomicLong();
    static final AtomicInteger currentInFlight = new AtomicInteger();

    static long processRequest(long serviceMs, long waitMs) throws InterruptedException {
        long start = System.nanoTime();
        currentInFlight.incrementAndGet();
        try {
            Thread.sleep(serviceMs + waitMs);
        } finally {
            currentInFlight.decrementAndGet();
        }
        long latency = (System.nanoTime() - start) / 1_000_000;
        totalCompleted.incrementAndGet();
        totalLatencyMs.addAndGet(latency);
        return latency;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("=== LEI DE LITTLE: N = λ × R ===\n");
        runScenario("Baixa carga (10 threads)",  10,  15, 5, 3_000);
        runScenario("Carga média (50 threads)",  50,  15, 5, 5_000);
        runScenario("Alta carga (150 threads)", 150,  15, 5, 8_000);
    }

    static void runScenario(String name, int threads, long serviceMs,
                            long waitMs, int totalReqs) throws Exception {
        totalCompleted.set(0);
        totalLatencyMs.set(0);
        currentInFlight.set(0);

        // Amostrador temporal: mede N em intervalos FIXOS, não por chegada.
        List<Integer> samples = Collections.synchronizedList(new ArrayList<>());
        ScheduledExecutorService sampler = Executors.newSingleThreadScheduledExecutor();
        sampler.scheduleAtFixedRate(
            () -> samples.add(currentInFlight.get()), 0, 5, TimeUnit.MILLISECONDS);

        ExecutorService pool = Executors.newFixedThreadPool(threads);
        long startTime = System.nanoTime();
        List<Future<Long>> futures = new ArrayList<>(totalReqs);
        for (int i = 0; i < totalReqs; i++) {
            futures.add(pool.submit(() -> processRequest(serviceMs, waitMs)));
        }
        for (Future<Long> f : futures) f.get();
        long elapsedMs = (System.nanoTime() - startTime) / 1_000_000;

        pool.shutdown();
        sampler.shutdownNow();

        long   completed = totalCompleted.get();
        double lambda    = completed / (elapsedMs / 1000.0);
        double R         = (double) totalLatencyMs.get() / completed;
        double nObs      = samples.stream().mapToInt(Integer::intValue).average().orElse(0);
        double nCalc     = lambda * (R / 1000.0);
        double erroPct   = Math.abs(nCalc - nObs) / nCalc * 100;

        System.out.printf("""
            ─────────────────────────────────────────────
            %s
              λ (throughput):   %8.1f req/s
              R (latência):     %8.1f ms
              N calculado:      %8.1f  (λ × R)
              N observado:      %8.1f  (amostrado a cada 5 ms)
              Erro:             %8.1f%%  %s
            %n""",
            name, lambda, R, nCalc, nObs, erroPct,
            erroPct < 15 ? "CONSISTENTE" : "INCONSISTENTE — investigar");
    }
}
```

**O que esperar.** `N calculado` e `N observado` devem convergir para o número de threads do cenário, com erro de poucos por cento. As duas fontes de desvio, ambas instrutivas: o *ramp-up* no início (a fila do executor ainda enchendo, fora de steady state — Seção 6) e a granularidade do `Thread.sleep`, que garante *pelo menos* o tempo pedido, nunca exatamente ele. Se o erro passar de 15%, o cenário provavelmente não atingiu steady state: aumente `totalReqs`.

### Parte 2 — Saturação de pool

**Listing 1.1.3-2 — `src/main/java/lab/PoolSaturationDemo.java`**

```java
package lab;

import org.HdrHistogram.Histogram;

import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;

public class PoolSaturationDemo {

    static Semaphore connectionPool;

    static long processRequestWithPool(long queryMs) throws InterruptedException {
        long start = System.nanoTime();
        connectionPool.acquire();
        try {
            Thread.sleep(queryMs);
        } finally {
            connectionPool.release();
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) throws Exception {
        int  threads   = 100;
        int  requests  = 3_000;
        long queryMs   = 20;

        // Teto SEM restrição de pool: limitado apenas pelas threads.
        double tetoSemPool = threads / (queryMs / 1000.0);   // 5.000 req/s

        System.out.println("=== SATURAÇÃO DE POOL ===");
        System.out.printf("%d threads, S = %d ms → teto sem restrição de pool: %.0f req/s%n%n",
            threads, queryMs, tetoSemPool);
        System.out.printf("%-10s %12s %10s %10s %10s%n",
            "Pool", "λ (req/s)", "p50 (ms)", "p99 (ms)", "% do teto");

        for (int poolSize : new int[]{200, 100, 50, 25, 10, 5}) {
            connectionPool = new Semaphore(poolSize);   // não-justo por default
            ExecutorService executor = Executors.newFixedThreadPool(threads);
            Histogram latencias = new Histogram(1, 60_000, 3);
            AtomicLong completed = new AtomicLong();
            CountDownLatch latch = new CountDownLatch(requests);

            long start = System.nanoTime();
            for (int i = 0; i < requests; i++) {
                executor.submit(() -> {
                    try {
                        long l = processRequestWithPool(queryMs);
                        synchronized (latencias) { latencias.recordValue(Math.max(1, l)); }
                        completed.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally {
                        latch.countDown();
                    }
                });
            }
            if (!latch.await(180, TimeUnit.SECONDS)) {
                throw new IllegalStateException("timeout — resultados não confiáveis");
            }
            double elapsed = (System.nanoTime() - start) / 1e9;
            executor.shutdownNow();

            double throughput = completed.get() / elapsed;
            System.out.printf("%-10s %12.0f %10d %10d %9.0f%%%n",
                "pool=" + poolSize, throughput,
                latencias.getValueAtPercentile(50.0),
                latencias.getValueAtPercentile(99.0),
                throughput / tetoSemPool * 100);
        }
    }
}
```

### Saída esperada — Parte 2

Os valores abaixo são **previstos pelo modelo**, não medições pré-colhidas. A concorrência efetiva é `min(threads, pool)`; portanto `λ = min(threads, pool) / S` e `R ≈ (threads / min(threads, pool)) × S`.

**Tabela 1.1.3-8 — Previsão do modelo (100 threads, S = 20 ms)**

| Pool | Concorrência efetiva | λ prevista | p50 previsto | % do teto |
|---|---|---|---|---|
| 200 | 100 (limitado pelas threads) | ~5.000 req/s | ~20 ms | 100% |
| 100 | 100 (limite exato) | ~5.000 req/s | ~20 ms | 100% |
| 50 | 50 | ~2.500 req/s | ~40 ms | 50% |
| 25 | 25 | ~1.250 req/s | ~80 ms | 25% |
| 10 | 10 | ~500 req/s | ~200 ms | 10% |
| 5 | 5 | ~250 req/s | ~400 ms | 5% |

Três leituras que o laboratório produz:

1. **Acima de `pool = threads`, aumentar o pool não faz nada.** As linhas de 200 e 100 são idênticas: o gargalo mudou de lugar. Adicionar conexões a um pool que já não é o gargalo é gasto puro — no banco, inclusive.
2. **Abaixo disso, `% do teto` = `pool / threads`, exatamente.** É `λ = N/R` com `N = pool`: o pool, e não as threads, determina o throughput. Nenhuma quantidade de threads a montante muda esse número.
3. **`p50` cresce na proporção inversa do pool** — de 20 ms para 400 ms, um fator de 20×, com o mesmo `queryMs` de 20 ms. Todo o excedente é `W`, espera pura em fila. É o anti-pattern 4 da Seção 9 em forma mensurável.

> **Insight:** compare o `p99` com o `p50` em cada linha. O `Semaphore` é **não-justo** por default: não há garantia de ordem de aquisição, então uma thread pode ser ultrapassada repetidamente. Essa injustiça não aparece em nenhuma média — ela vive inteiramente na cauda, e é o mesmo mecanismo do "roubo" de conexões do `ConcurrentBag` descrito na Seção 4. Troque por `new Semaphore(poolSize, true)` e compare as duas distribuições: o p99 cai e o throughput também, porque justiça custa handoffs.

### Exercícios de extensão

1. Com `pool = 10` e 100 threads, qual é o `N_db` necessário para sustentar λ = 500 req/s com `queryMs = 20 ms`? O pool atual comporta?
2. Qual é o throughput máximo sustentável com `pool = 10` e `queryMs = 20 ms`, independentemente do número de threads? Derive pela Lei de Little antes de rodar.
3. Modifique `PoolSaturationDemo` para 200 threads e `pool = 10`, e varie `queryMs` de 12 ms a 45 ms. Em que valor de `queryMs` o pool passa a ser o gargalo para λ = 280 req/s? Calcule antes de medir.
4. Troque o `Semaphore` por `new Semaphore(poolSize, true)` e compare p50 e p99 com os da execução original. Explique a direção de cada mudança.

---

## 8. Casos Reais

### "Dez conexões para duzentas threads — o incidente de segunda-feira"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

*Sistema: plataforma de RH, Spring Boot, HikariCP, PostgreSQL. ~300 req/s no pico, 200 threads Tomcat, `maximumPoolSize=10`.*

Toda segunda-feira às 8h, o p99 subia de 95 ms para ~8.000 ms por cerca de 20 minutos. Nos outros dias, nada.

**Diagnóstico com a Lei de Little.** A primeira coisa a fazer não foi olhar o banco — foi conferir se as três grandezas fechavam:

```
Durante o incidente:
  λ = 280 req/s
  R = 8,0 s
  N_calculado = 280 × 8,0 = 2.240 requisições em voo

  N_real = 200 threads Tomcat + ~2.000 na fila de aceitação ≈ 2.200
  → consistente. O sistema está em fila, não travado.
```

A consistência já elimina hipóteses: não é deadlock (o throughput continua), não é perda de requisições. É fila. A pergunta vira: fila **de quê**?

```
Subsistema de banco:
  R_db normal    = 12 ms → N_db = 280 × 0,012 =  3,4 conexões → pool=10 folgado
  R_db incidente = 45 ms → N_db = 280 × 0,045 = 12,6 conexões → pool=10 SATURADO
```

O pool passou a precisar de ~13 conexões e tinha 10. O sinal correspondente estava no MBean o tempo todo: `ThreadsAwaitingConnection` saindo de 0 para dezenas, e `SQLTransientConnectionException` aparecendo nos logs — a saturação do USE (Seção 3) que ninguém monitorava.

> **Insight:** repare no tamanho do gatilho. `R_db` subiu de 12 ms para 45 ms — 3,75×, nada catastrófico isoladamente — e o p99 do serviço foi de 95 ms para 8 s, ~84×. É o joelho da curva da Tabela 1.1.3-2: perto da saturação, uma degradação modesta no tempo de serviço vira uma explosão na latência total. Sistemas dimensionados sem folga não degradam suavemente; eles caem de um penhasco.

**Root cause.** Um job de limpeza de dados históricos rodava toda segunda às 8h, varrendo milhões de registros sem índice adequado. Os locks de linha elevavam `R_db` para todas as outras queries.

**Solução em duas camadas:**

1. **Imediato:** `maximumPoolSize=20`, calculado com folga sobre o `N_db` do pior caso.
2. **Correto:** índice na tabela de histórico e reagendamento do job para a madrugada.

**Lição metodológica.** A Lei de Little revelou *que* o pool estava sub-dimensionado, mas o diagnóstico completo exigiu descobrir **por que `R_db` havia subido**. Aumentar o pool sem corrigir o job teria funcionado — e teria escondido, atrás de mais conexões, um job que continuaria degradando o banco toda segunda-feira. É o mesmo padrão do Módulo 1.1.1: a correção que funciona pelo motivo errado é a mais cara de todas, porque encerra a investigação.

---

## 9. Anti-patterns

### Anti-pattern 1 — Adicionar threads a sistemas CPU-bound

```java
// Intuição errada: "estamos lentos → mais threads"
executor = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors() * 8);
```

Em trabalho CPU-bound, cada núcleo já está ocupado. Threads adicionais só acrescentam context switching, pressão sobre os caches L1/L2 (cada troca de contexto invalida o working set) e disputa por largura de banda de memória. Throughput cai, latência sobe.

**Regra:** para CPU-bound, o ótimo é próximo de `N_cpus`. Para I/O-bound, use a Lei de Little.

### Anti-pattern 2 — Dimensionar o pool de conexões pelo número de threads

```
Raciocínio errado: "200 threads → 200 conexões"

Correto: se a requisição leva 200 ms no total, dos quais 15 ms são de banco,
apenas 7,5% do tempo uma thread está usando conexão:

  N_db = 200 × (15 / 200) = 15 conexões

  200 conexões seriam 13× superdimensionado — e conexões ociosas não são
  gratuitas: consomem memória e processos/backends no servidor de banco.
```

### Anti-pattern 3 — Ignorar tempo de serviço variável

O M/M/1 pressupõe tempo de serviço exponencial. Sistemas reais são frequentemente bimodais (cache hit/miss, query com e sem índice), e aí a utilização calculada sobre a **média** engana:

```
Serviço com 99% das requisições em 10 ms e 1% em 500 ms:

  E[S] = 0,99 × 0,010 + 0,01 × 0,500 = 0,0099 + 0,005 = 0,0149 s

  A 100 req/s:  ρ = 100 × 0,0149 = 1,49  → JÁ SATURADO

  O caminho lento é 1% das requisições e responde por 34% da utilização
  (0,005 / 0,0149). O sistema satura muito antes do que a latência
  "típica" de 10 ms sugere.
```

**Regra:** com distribuição bimodal, modele os dois caminhos separadamente e some as utilizações. A média de uma distribuição bimodal não descreve nenhum dos dois regimes — é a lição do Módulo 1.1.2 aplicada a capacity planning.

### Anti-pattern 4 — Confundir latência de serviço com latência de fila

```
R = S + W

Se W >> S, otimizar S não resolve — a fila domina:
  S: 15 ms → 10 ms  (otimização de 33% no código)
  W: 200 ms         (inalterada)
  R: 215 ms → 210 ms  (melhora de 2,3% — imperceptível)

Se S ≈ R, otimizar S tem impacto quase proporcional.
```

Antes de otimizar código, descubra se o sistema está esperando (W dominante) ou trabalhando (S dominante). São investigações completamente diferentes, e a Parte 2 do laboratório mostra o primeiro caso em números.

### Anti-pattern 5 — Fila ilimitada como "segurança"

```java
// Parece seguro, é armadilha:
Executors.newFixedThreadPool(50);  // LinkedBlockingQueue SEM limite

// Sob carga além da capacidade, a fila cresce sem teto:
// memória consumida, e cada task aguarda cada vez mais (R = N/λ).
// Você não evitou a falha — trocou "rejeitar rápido" por "falhar devagar,
// com timeout no cliente e OOM no servidor".
```

```java
// Melhor: fila limitada + política de rejeição explícita
new ThreadPoolExecutor(50, 50, 0, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(500),
    new ThreadPoolExecutor.CallerRunsPolicy());
```

> **Armadilha:** `CallerRunsPolicy` **não bloqueia** o produtor — ela executa a task na própria thread chamadora. O efeito é throttling (enquanto o produtor executa a task, não submete outra), mas com três consequências que precisam ser aceitas conscientemente: a thread chamadora fica indisponível para o trabalho dela; a ordem de execução das tasks deixa de ser garantida; e se o chamador for um event loop ou uma thread de I/O, você acabou de bloquear o motor da aplicação. Em servidor HTTP com produtor externo, prefira rejeitar com `429` a fazer a thread de request executar trabalho de background.

---

## 10. Checklist Operacional

### Antes de configurar pools e threads

- [ ] SLO de latência definido (necessário para calcular a zona segura de utilização)
- [ ] `λ_target` estabelecido (throughput no pico esperado, não no médio)
- [ ] `R` estimado **por componente** (`R_total`, `R_db`, `R_http_client` separados)
- [ ] Fator de segurança definido (1,2–1,5)

### Cálculo de sizing

- [ ] `N_threads` calculado com `λ × R × fator`
- [ ] `N_conexoes_db` calculado separadamente com `R_db`, não com `R_total`
- [ ] Utilização esperada verificada: `N_necessário / N_configurado ≤ 75–80%`
- [ ] Regra de crescimento do `ThreadPoolExecutor` conferida — a fila enche antes de o pool crescer
- [ ] Com virtual threads: `N_threads` deixa de ser o limite; o foco vai todo para o pool downstream

### Validação em execução

- [ ] `N`, `λ` e `R` medidos independentemente e conferidos: `N ≈ λ × R`
- [ ] Steady state confirmado antes de reportar qualquer número
- [ ] Estado das threads verificado com `jcmd <PID> Thread.dump_to_file -format=json`
- [ ] MBeans do conector: `currentThreadsBusy / maxThreads` < 80% em operação normal
- [ ] MBeans do HikariCP: `ThreadsAwaitingConnection` consistentemente em 0
- [ ] `SQLTransientConnectionException` monitorada como métrica de saturação, não só como erro

### Diagnóstico de saturação

- [ ] CPU alta + threads `RUNNABLE` → CPU-bound → otimizar hot path
- [ ] CPU baixa + threads `TIMED_WAITING` em park → pool ou downstream → `jdk.ThreadPark`
- [ ] CPU baixa + threads `BLOCKED` → contenção de monitor → `jdk.JavaMonitorEnter`
- [ ] Threshold dos eventos JFR de locking reduzido, se a contenção for de granularidade fina
- [ ] Latência crescendo com o tempo → fila acumulando → verificar profundidade da `workQueue`

---

## 11. Deep Dive

### Universal Scalability Law (preview do Módulo 2.1.1)

A Lei de Amdahl assume que a parte serial permanece constante ao adicionar recursos. A **Universal Scalability Law** (Neil Gunther) acrescenta um segundo termo: **coerência**, o custo de coordenação *entre* os recursos adicionados.

```
Speedup(N) = N / (1 + α(N-1) + βN(N-1))

  α = fração serial          (Amdahl)
  β = overhead de coerência  (coordenação, invalidação de cache, lock contention)
```

A diferença qualitativa: com `β > 0`, o termo `βN(N−1)` cresce com o **quadrado** de N, e acaba dominando. O throughput não estabiliza — ele **decresce**:

```
Speedup
  ▲
  │                    ╭──╮
  │                 ╭──╯   ╲__________
  │              ╭──╯
  │          ╭───╯
  │      ╭───╯
  │  ────╯
  └──────────────────────────────────► N (threads / servidores)
                    ↑
            N* — depois disso, mais recursos = menos throughput
```

O ponto ótimo tem forma fechada:

```
N* = √((1 - α) / β)
```

Com `α = 0,05` e `β = 0,001`: `N* = √(0,95/0,001) ≈ 30,8`, ou seja 30–31 recursos, com speedup de ~9,0×. Além disso, adicionar recursos piora o sistema — em N = 64 o speedup cai para ~7,8×. O exercício A1 constrói a curva.

É este mecanismo que explica o resultado prático mais frustrante de capacity planning: dobrar o número de nós de um sistema já grande pode reduzir o throughput total.

### Little's Law aplicada ao GC

A lei não é sobre requisições — é sobre qualquer sistema estável com entrada e saída. O heap é um deles:

```
N_gc = λ_alloc × R_gc

  N_gc     = bytes vivos no heap (live set)
  λ_alloc  = taxa de alocação (bytes/s)
  R_gc     = tempo médio de vida dos objetos

Exemplo:
  λ_alloc = 500 MB/s
  R_gc    = 0,200 s  (objetos vivem 200 ms em média)
  N_gc    = 500 × 0,200 = 100 MB de live set

Se um cache passa a reter objetos por 400 ms em vez de 200 ms:
  N_gc = 500 × 0,400 = 200 MB — o live set DOBRA sem que uma
  única linha de código passe a alocar mais.
```

A consequência é a que engenheiros costumam achar contraintuitiva: **o tamanho de heap necessário é governado pelo tempo de vida dos objetos, não pela taxa de criação.** Um sistema que aloca 2 GB/s de objetos que morrem em 10 ms tem live set de 20 MB e é trivial para qualquer coletor generacional. Um que aloca 50 MB/s de objetos que vivem 10 s tem live set de 500 MB e é muito mais caro — porque a hipótese geracional deixa de valer e os objetos precisam ser promovidos e rastreados.

Praticamente: quando o heap não cabe, olhe primeiro para `R_gc` (quem está segurando referências), não para `λ_alloc`.

### Little's Law em sistemas assíncronos e reativos

Em programação reativa (WebFlux, Mutiny) ou com virtual threads, `N` deixa de corresponder ao número de threads. A lei continua valendo — mas `N` é o número de **requisições em voo**, e essa é a única definição que sempre funcionou.

```
Sistema reativo com 10 event loop threads:
  λ = 10.000 req/s
  R = 50 ms
  N = 10.000 × 0,050 = 500 requisições em voo

  Threads: 10. Requisições em voo: 500.
  Cada event loop gerencia ~50 requisições via callbacks.

  O gargalo não é thread — é CPU dos event loops, ou o recurso
  downstream que precisa atender as 500 requisições em voo.
```

Essa é a razão pela qual migrar para reativo ou para virtual threads **não** aumenta a capacidade por si só: o modelo remove o custo de manter `N` alto, mas não muda `N = λ × R`. Se o pool de banco comportava 15 conexões antes, comporta 15 depois — e agora recebe muito mais pressão.

### Back-pressure vs. timeout

Dois mecanismos para sobrecarga, com escolhas diferentes sobre quem paga:

**Back-pressure (fila limitada):** propaga a lentidão para o produtor. Preserva a saúde do sistema, degrada a latência de quem produz. Exige que o produtor *possa* ser desacelerado.

**Timeout:** descarta requisições que excederam um tempo de espera. Preserva o SLO de latência de quem sobra, ao custo de trabalho jogado fora.

```java
// Timeout + rejeição explícita: o produtor externo recebe uma resposta rápida
try {
    executor.submit(task);
} catch (RejectedExecutionException e) {
    metrics.incrementRejected();
    return Response.status(429).build();   // Too Many Requests
}
```

**Regra:** back-pressure quando o produtor é interno e controlável (pipeline, consumer de fila). Timeout com rejeição quando o produtor é externo e não pode ser bloqueado (API HTTP). Rejeitar rápido é quase sempre melhor que aceitar e falhar devagar — um `429` em 2 ms preserva a capacidade do sistema; uma requisição que espera 30 s e dá timeout consumiu recursos e não entregou nada.

---

## 12. Exercícios

### Básico

**B1 — Aplicação direta**

Um serviço de autenticação precisa atender 1.200 req/s. Cada requisição leva em média 80 ms (60 ms de LDAP + 20 ms de processamento). Com fator de segurança 1,3, calcule (a) o número de threads e (b) o tamanho do pool de conexões LDAP. Explique por que os dois números são diferentes.

**B2 — Utilização e latência**

Um sistema opera a 85% de utilização, com tempo de serviço base de 10 ms. Pelo M/M/1, qual a latência total esperada? Por que operar a 85% é arriscado para um SLO de latência, mesmo que o número atual pareça aceitável?

**B3 — Diagnóstico**

Você observa: 200 threads em `TIMED_WAITING`, CPU em 8%, p99 de 12 segundos. Como usar a Lei de Little para confirmar que o sistema está em fila e não travado? Cite três causas prováveis e, para cada uma, o evento JFR que a confirmaria.

---

### Intermediário

**I1 — Sizing completo**

Serviço de pedidos: λ_target = 2.000 req/s, R = 150 ms (50 ms CPU + 80 ms DB + 20 ms serialização), fator 1,3. Calcule (a) `N_threads`, (b) `N_conexoes_db`, (c) a utilização esperada do pool de DB, (d) o que acontece se `R_db` subir de 80 ms para 200 ms.

**I2 — Sanity check**

Um time reporta λ = 500 req/s, R = 200 ms (p50 do APM) e N = 500 threads ativas. A Lei de Little valida essa medição? Se não, quais as causas prováveis — e qual delas é a mais comum?

**I3 — Steady state**

Um load test envia 1.000 req/s por 5 minutos. Nos primeiros 30 s a latência cresce de 50 ms para 300 ms; dos minutos 1 a 4 fica em 300 ms; no minuto 5 cai para 100 ms. Qual período é steady state? O que explica os outros dois? Qual número você reportaria como capacidade do sistema?

---

### Avançado

**A1 — USL e ponto ótimo**

Com `α = 0,05` e `β = 0,001`, escreva o código que calcula e plota em ASCII o speedup para N = 1 a 64. Em que N o speedup é máximo, e qual é esse valor? Derive `N*` analiticamente e confira contra o resultado numérico. O que acontece depois desse ponto, e por quê?

**A2 — Little's Law no GC**

Um serviço aloca 800 MB/s e seus objetos vivem em média 150 ms. Calcule o live set. Se for adicionado um cache que retém objetos por 5 segundos a uma taxa de 10 MB/s, como isso muda o dimensionamento do heap? Compare a contribuição das duas fontes e comente o resultado.

**A3 — Dimensionamento com virtual threads**

Um serviço migra de platform threads para virtual threads. Antes: 500 platform threads, pool de DB com 200 conexões. Qual o impacto esperado na memória de threads? O pool de DB deve ser redimensionado — para cima, para baixo, ou mantido? Por quê? Quais novas limitações passam a merecer monitoramento no baseline JDK 25?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** `N_threads = 1.200 × 0,080 × 1,3 = 124,8 → 125 threads`. `N_ldap = 1.200 × 0,060 × 1,3 = 93,6 → 94 conexões`. Os números diferem porque cada subsistema tem o seu `R`: a thread fica ocupada os 80 ms inteiros, mas a conexão LDAP só é usada durante 60 ms. A razão `94/125 = 0,75` é exatamente a fração do tempo que a requisição passa no LDAP — dimensionar o pool LDAP com `R_total` daria 125 conexões, 33% de excesso.

**B2:** `R = S / (1 − ρ) = 10 / 0,15 = 66,7 ms`, ou 6,7× o tempo de serviço. O risco não é o valor atual — é a **derivada**. A 85% você está no lado íngreme da curva: um pico que leve a utilização a 90% faz `R = 100 ms`; a 95%, `R = 200 ms`. Um aumento de 10% na carga produz um aumento de 200% na latência. Não há margem para variação normal de tráfego, e o sistema deixa de degradar suavemente.

**B3:** `N_calculado = λ × R`. Se λ = 50 req/s e R = 12 s, então `N_esperado = 600` requisições em voo. Com 200 threads mais a fila do conector, o número fecha — o sistema está **em fila**, não travado (se estivesse travado, λ seria ~0 e a lei não fecharia). Três causas e suas evidências: (1) **pool de conexões esgotado** → `jdk.ThreadPark` com stack em `HikariPool.getConnection`, mais `ThreadsAwaitingConnection > 0` no MBean; (2) **downstream lento** → `jdk.SocketRead` com durações altas, ou os spans do tracing distribuído; (3) **contenção de lock** → `jdk.JavaMonitorEnter` concentrado em uma `monitorClass`. Note que (1) e (3) produzem estados de thread diferentes — `TIMED_WAITING` vs. `BLOCKED` —, o que já separa as hipóteses antes de qualquer JFR.

**I1:**
```
(a) N_threads = 2.000 × 0,150 × 1,3 = 390 → 400 threads
(b) N_db      = 2.000 × 0,080 × 1,3 = 208 → 210 conexões
(c) Utilização do pool = (2.000 × 0,080) / 210 = 76%  → limite da zona aceitável
(d) Com R_db = 200 ms: N_db necessário = 2.000 × 0,200 = 400 conexões.
    Com 210 configuradas, o pool vira o gargalo: λ_max = 210 / 0,200 = 1.050 req/s,
    contra os 2.000 req/s oferecidos. O sistema NÃO fica 2× mais lento — ele
    passa a rejeitar ou enfileirar quase metade da carga, e R cresce sem teto
    enquanto a fila acumula. É a diferença entre degradação e saturação.
```
Observe que (c) já era um alerta: 76% deixa quase nenhuma folga para variação de `R_db`, exatamente o cenário do caso da Seção 8.

**I2:** `N_esperado = 500 × 0,200 = 100`. `N_observado = 500` — inconsistência de 5×. A causa mais comum, de longe, é a **primeira**: o APM instrumenta o tempo de processamento (`S`), começando a contar quando a requisição chega ao handler, e não conta o tempo que ela passou na fila de aceitação do conector. O APM está medindo `S`, a Lei de Little quer `R = W + S`. Outras causas: threads "fantasma" sendo contadas (pools de background, threads ociosas do conector contadas como ativas); ou λ contando apenas requisições concluídas. A consequência prática é séria: se o seu APM não vê `W`, o seu p99 é sistematicamente otimista, e o erro é maior justamente quando o sistema está pior.

**I3:** **Steady state = minutos 1 a 4** (latência estável em 300 ms). Primeiros 30 s: *ramp-up* — a fila está enchendo, `N` cresce, `R` cresce junto; qualquer número medido aqui subestima a latência de regime. Minuto 5: a carga terminou e a fila está drenando, com `λ` de saída maior que `λ` de entrada — o oposto. **Capacidade a reportar:** nem 50 ms nem 100 ms, e nem sequer "1.000 req/s a 300 ms" sem qualificação. O fato de a latência ter estabilizado em 300 ms, e não nos 50 ms iniciais, indica que 1.000 req/s está **acima** do ponto confortável: o sistema absorveu a carga formando uma fila permanente. Reporte "1.000 req/s sustentáveis com R = 300 ms em steady state" e, se o SLO for menor que isso, a capacidade real está abaixo de 1.000 req/s.

**A1:**

```java
public class UslCurve {
    static double speedup(int n, double alpha, double beta) {
        return n / (1 + alpha * (n - 1) + beta * n * (n - 1));
    }

    public static void main(String[] args) {
        double alpha = 0.05, beta = 0.001;
        double nStar = Math.sqrt((1 - alpha) / beta);
        System.out.printf("N* analítico = sqrt((1-α)/β) = %.2f%n%n", nStar);

        double max = 0; int argmax = 1;
        for (int n = 1; n <= 64; n++) {
            double s = speedup(n, alpha, beta);
            if (s > max) { max = s; argmax = n; }
            System.out.printf("N=%2d  %5.2f  %s%n",
                n, s, "#".repeat((int) Math.round(s * 4)));
        }
        System.out.printf("%nMáximo numérico: N=%d, speedup=%.2f×%n", argmax, max);
        System.out.printf("Em N=64: speedup=%.2f× (perda de %.0f%% em relação ao pico)%n",
            speedup(64, alpha, beta), (1 - speedup(64, alpha, beta) / max) * 100);
    }
}
```

*Resultado:* `N* = √(0,95/0,001) ≈ 30,82`, e o máximo numérico ocorre em **N = 30–31 com speedup ≈ 9,04×** (a curva é praticamente plana entre 30 e 31, como esperado de um máximo). Em N = 64 o speedup cai para **~7,82×**, uma perda de ~13% em relação ao pico — apesar de ter o dobro dos recursos do ponto ótimo. *Por que:* o termo de coerência `βN(N−1)` cresce quadraticamente, enquanto o ganho de paralelismo cresce linearmente. A partir de `N*`, cada recurso novo adiciona mais custo de coordenação do que capacidade de trabalho. Concretamente, na JVM: mais threads disputando as mesmas cache lines, mais invalidação de cache coerente entre núcleos, mais contenção nas estruturas compartilhadas.

**A2:**
```
Serviço:  N_gc = 800 MB/s × 0,150 s = 120 MB de live set
Cache:    N_gc =  10 MB/s × 5,0 s   =  50 MB de live set
Total:                                170 MB
```
O ponto interessante está na comparação: o **serviço aloca 80× mais** que o cache (800 vs. 10 MB/s) e contribui com apenas **2,4× mais** live set (120 vs. 50 MB). O cache, com uma taxa de alocação desprezível, responde por 29% do live set — porque `R_gc` dele é 33× maior. É a demonstração direta do princípio da Seção 11: **o live set é governado pelo tempo de vida, não pela taxa de criação.** Consequência para o heap: 170 MB de live set exige heap consideravelmente maior — a regra prática é 2–4× o live set para operação confortável em coletor generacional (headroom para a young gen, fragmentação e a folga que evita GC constante), o que aponta para 512 MB–1 GB. E há um efeito qualitativo além do tamanho: objetos com 5 s de vida sobrevivem a vários ciclos de young collection e são promovidos, violando a hipótese geracional e tornando-os caros de rastrear. Os Módulos 1.3.1 e 2.3.4 tratam disso.

**A3:** *Memória:* 500 platform threads reservam ~500 MB de stack (1 MB cada), embora o RSS efetivo seja bem menor porque as páginas só são commitadas quando tocadas. Com virtual threads, restam ~`availableProcessors()` carrier threads (por exemplo 16 → ~16 MB reservados), mais os stack chunks das VTs no heap — que variam com a profundidade da pilha e são ordens de grandeza menores que 1 MB cada. A redução é grande, mas **não é um número fixo**: meça com NMT ou `GC.heap_info`. *Pool de DB:* **manter em 200, e não reduzir** — o pool é dimensionado por `N_db = λ × R_db`, que não depende de como as threads são implementadas. O erro perigoso é o oposto: como agora nada limita quantas requisições chegam ao pool, ficou **mais fácil saturá-lo**. As virtual threads removeram o limitador acidental que o thread pool exercia. *O que monitorar no baseline 25:* (1) `ThreadsAwaitingConnection` do HikariCP, agora o gargalo real e sem proteção a montante; (2) CPU dos carrier threads — o `ForkJoinPool` do scheduler tem paralelismo `availableProcessors()` por default; (3) pinning residual via o evento JFR `jdk.VirtualThreadPinned` — lembrando que a JEP 491 (JDK 24) eliminou o pinning por `synchronized`, então o que resta são frames nativos (JNI, downcalls FFM) e class initializers; a propriedade `jdk.tracePinnedThreads` foi removida no 24 e não serve mais; (4) profundidade da fila do scheduler, que é onde a saturação aparece quando o gargalo é CPU e não I/O.

</details>

---

## 13. Resumo Executivo

- **`N = λ × R` é o modelo central de performance engineering:** conecta concorrência, throughput e latência em uma equação verificável. Sua única hipótese é o steady state — e nenhuma sobre distribuições.
- **A lei é primeiro um *sanity check*, depois uma fórmula de sizing:** se `N`, `λ` e `R` medidos não fecham, alguma medição está errada. A causa mais comum é o APM medir `S` (processamento) enquanto a lei pede `R` (residência) — o que torna o p99 otimista justamente sob carga.
- **Thread pool e pool de conexões são subsistemas distintos:** calcule cada um com o `R` do componente correspondente. Usar `R_total` para o pool de banco superdimensiona na proporção do tempo que a requisição *não* passa no banco.
- **CPU baixa + latência alta = fila, não ociosidade:** o padrão de incidente mais comum em aplicações JVM. O recurso gargalo não é CPU, e nenhuma métrica de CPU vai apontá-lo.
- **Acima de `pool = threads`, aumentar o pool não faz nada; abaixo, o throughput é exatamente `pool/threads` do teto.** O gargalo tem um lugar, e adicionar capacidade em qualquer outro é gasto puro.
- **90% de utilização não é eficiência — é o penhasco:** a latência total é 10× o tempo de serviço, e a derivada é tal que +10% de carga vira +200% de latência. Sistemas saudáveis operam entre 50% e 70% no recurso crítico.
- **Perto da saturação, o retorno de capacidade é super-linear:** dobrar a capacidade de um sistema a 80% de utilização leva a latência de 5,0×S para 1,19×S — uma melhora de 4,2×, não de 2× (Erlang-C).
- **Mais threads não significa mais throughput:** em CPU-bound, threads extras só adicionam context switching e contenção de cache. E pela USL, acima de `N* = √((1−α)/β)` o throughput total **cai**.
- **O `ThreadPoolExecutor` enfileira antes de crescer:** com fila limitada em 100, um pool `(10, 50)` fica em 10 threads até haver 100 tasks esperando. `maximumPoolSize` é, na prática, configuração morta na maioria das configurações vistas em produção.
- **Fila ilimitada não quebra a Lei de Little — quebra o steady state.** A lei continua valendo e prevê o desastre: `N` cresce sem limite, e `R = N/λ` cresce junto. Você trocou "rejeitar rápido" por "falhar devagar".
- **Virtual threads deslocam o gargalo, não o eliminam:** `N = λ × R` não muda. O pool de conexões continua com o mesmo tamanho correto — e fica mais fácil de saturar, porque o thread pool não o protege mais.
- **A lei também vale para o GC:** `N_gc = λ_alloc × R_gc`. O live set é governado pelo **tempo de vida** dos objetos, não pela taxa de alocação. Quando o heap não cabe, procure quem segura referências antes de procurar quem aloca.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.2.1

Os módulos 1.1.x estabeleceram como **medir** e como **modelar** performance quantitativamente. O **Módulo 1.2.1 — Mapa da JVM: Heap, Metaspace, Code Cache, Stacks e Native Memory** muda o objeto de estudo: em vez de modelos, a estrutura física onde tudo isso acontece.

### O que você aprenderá

- Como o heap se divide (young e old generation) e como essa divisão se relaciona com `λ_alloc` e `R_gc` da Seção 11.
- Como Metaspace e Code Cache crescem com o número de classes carregadas e de métodos compilados — e por que eles ficam fora do `-Xmx`.
- Por que a stack de uma platform thread reserva ~1 MB, o que "reservar" significa em termos de páginas do SO, e como as virtual threads mudam a conta.
- Como dimensionar cada região de memória com base no workload real, em vez de copiar flags.
- Como `jcmd <PID> VM.native_memory` revela a alocação real por categoria — e por que a soma quase nunca bate com o que você esperava.

### Evolução de conhecimento

Nos módulos 1.1.x você aprendeu a **medir** e a **modelar**. No 1.2.1 você aprenderá **onde** esses fenômenos acontecem fisicamente dentro da JVM — o palco em que GC, JIT e threading operam, e o vocabulário necessário para os pilares 3 a 5.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Little, J.D.C. (1961) — "A Proof for the Queuing Formula: L = λW" | Paper original | A prova em cinco páginas. A referência definitiva, e mais legível do que se espera. |
| Gunther, N.J. — *Analyzing Computer System Performance with Perl::PDQ*, Cap. 3–4 | Livro | Queueing theory aplicada a computação: M/M/1, M/M/c, Erlang-C e a Universal Scalability Law pelo autor dela. |
| Brendan Gregg — "The USE Method" (brendangregg.com/usemethod.html) | Artigo | O autor do método explica o raciocínio e fornece checklists prontos por tipo de recurso. |
| HikariCP — "About Pool Sizing" (GitHub Wiki) | Documentação | O argumento de por que pools pequenos frequentemente superam pools grandes — leia antes de aumentar o seu. |
| Brian Goetz et al. — *Java Concurrency in Practice*, Cap. 8 | Livro | Sizing e configuração de `ThreadPoolExecutor`, incluindo a regra de crescimento da Seção 4. APIs datadas; qualifique com o estado pós-Loom. |
| Tom Wilkie — "The RED Method" (Grafana) | Artigo | O autor do RED explica a metodologia e como implementá-la com Prometheus/Grafana. |
| JEP 444 (Virtual Threads) e JEP 491 (Synchronize Virtual Threads without Pinning) | JEPs | O modelo de execução das virtual threads e, na 491, por que o conselho sobre `synchronized` mudou no JDK 24. |
