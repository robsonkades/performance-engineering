# Módulo 1.8.1 — Load Testing: Fundamentos e Armadilhas

> **Pré-requisitos:** módulos 1.1.2 (Estatística para Performance), 1.1.3 (Latência, Throughput e Little's Law), 1.3.2 (Lendo GC Logs), 1.6.3 (JMH)
> **Tempo estimado:** 4 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Toda flag, default e comando deste módulo se refere ao JDK 25 salvo indicação explícita.
> **Extensão:** `longo` — o projeto executável da Seção 7 e os gabaritos da Seção 12 colocam o módulo acima da faixa `médio`. Leia em duas sessões: seções 1–7 e depois 8–14.

---

## 1. Contexto e Motivação

### O problema que os testes de carga deveriam resolver — e frequentemente não resolvem

> **Caso composto para fins didáticos**, baseado em padrões recorrentes de incidentes pós-lançamento. Os números abaixo ilustram a mecânica; não são medição de um sistema específico.

Um sistema passa em todos os testes de carga. QA aprova. O deploy vai para produção. No dia do lançamento, com a carga real, o serviço apresenta p99 na casa dos segundos e usuários veem timeouts.

O motivo não é um bug. É a maneira como o teste foi executado: N virtual users em modo padrão (closed-loop). Cada virtual user envia uma requisição, espera a resposta e envia a próxima. Quando o servidor fica mais lento, os virtual users naturalmente diminuem a taxa de envio — "ajudando" o servidor sem que ninguém perceba.

O teste mede "latência quando o sistema consegue responder", não "latência quando usuários chegam independentemente". Em produção, 500 req/s chegam a 500 req/s mesmo que o servidor esteja demorando 3 segundos por requisição. Isso forma filas. As filas crescem. O p99 cresce junto, sem teto.

Este problema tem um nome: **coordinated omission**, popularizado por Gil Tene (CTO da Azul Systems, autor do HdrHistogram) na talk *How NOT to Measure Latency*.

> **Fonte primária:** Gil Tene, *How NOT to Measure Latency* — [InfoQ / QCon SF 2015](https://www.infoq.com/presentations/latency-pitfalls/) e [slides em PDF](https://videog.infoq.com/downloads/pdfdownloads/presentations/QConSF2015-GilTene-HowNOTtomeasureLatency.pdf). É a referência canônica do termo; a talk foi apresentada em várias edições entre 2013 e 2015.

### O que exatamente a coordinated omission esconde

Este é o ponto que quase todo material sobre o tema erra, e vale fixá-lo antes de qualquer outra coisa.

**Closed-loop não esconde a latência da resposta lenta.** Se o servidor demorou 500 ms para responder uma requisição, o virtual user registra 500 ms — em qualquer gerador, em qualquer modo. Essa amostra está no histograma.

**Closed-loop esconde as requisições que deixaram de existir.** Enquanto o virtual user estava travado naqueles 500 ms, ele não enviou as ~50 requisições que um usuário real, ou uma fila de usuários reais, teria enviado no mesmo intervalo. Essas requisições, se tivessem sido enviadas, teriam encontrado uma fila e experimentado latências entre 500 ms e o tempo de serviço nominal. Elas não aparecem no histograma porque nunca foram emitidas.

O resultado não é uma cauda subestimada — é uma cauda com **menos amostras do que deveria ter**, o que empurra qualquer percentil calculado para baixo. A Seção 3.3 deriva isso com números conferíveis.

> **Insight:** existe um teto estrutural que decorre disso. Em closed-loop com N virtual users, a latência média reportada não pode passar de `N / throughput_do_servidor` — é a Lei de Little aplicada ao gerador. Com 4 VUs contra um servidor que faz 20 req/s, a latência reportada satura em 200 ms **por construção**, mesmo que a carga real de produção produzisse 30 segundos. O laboratório da Seção 7 mede exatamente esse teto.

### Por que isso importa

Load testing é a única forma de validar SLOs antes de chegar à produção. Feito incorretamente, dá falsa confiança — pior do que não testar, porque substitui a dúvida por uma certeza errada. Feito corretamente, é a última linha de defesa antes de um incidente.

### Sintomas de que seus load tests estão errados

- O throughput reportado é numericamente igual a `VUs / latência_média` em toda execução — sinal de que o gerador, não o servidor, está definindo a taxa.
- O throughput não cai durante períodos de latência alta.
- A aplicação nunca forma fila durante o teste, mesmo com a carga nominal acima da capacidade estimada.
- Aumentar o número de VUs aumenta a latência proporcionalmente, mas não muda o throughput.
- Soak test de 30 minutos "passou", mas produção degrada em 3 horas.
- Resultados não são reproduzíveis entre execuções.

---

## 2. Fundamentos Conceituais

### 2.1 SLI, SLO, SLA — a base do que você está medindo

**SLI (Service Level Indicator)** é a métrica que você mede: latência p99, taxa de erros, throughput. **SLO (Service Level Objective)** é a meta interna que você define sobre o SLI — "p99 < 200 ms, error rate < 0,1%" — e é o que o load test valida. **SLA (Service Level Agreement)** é o compromisso contratual com clientes, cuja violação tem consequência financeira; por isso o SLO precisa ser mais conservador que o SLA, com margem para o tempo de reação da equipe.

```
SLA (contratual, externo): p99 < 500ms
  ↓ buffer de segurança (margem para detectar e reagir)
SLO (meta interna):        p99 < 200ms   ← é isto que o load test valida
  ↓ medido por
SLI (métrica real):        p99 = 147ms   ← o que seus instrumentos reportam
```

Um SLO só é utilizável se declarar três coisas: a métrica, o limiar e a **janela de avaliação**. "p99 < 200 ms" sem janela é ambíguo — p99 sobre 1 minuto e p99 sobre 30 dias são metas radicalmente diferentes de dificuldade.

### 2.2 Tipos de teste de carga

As durações abaixo são pontos de partida usuais, não normas: o que fixa a duração é o fenômeno que você quer observar. Um soak test precisa durar mais do que o ciclo mais lento do sistema (rotação de log, expiração de cache, reconexão de pool); um stress test precisa durar o suficiente para a fila estabilizar em cada patamar.

| Tipo | Duração de partida | Objetivo | O que detecta |
|---|---|---|---|
| **Smoke test** | 5 min | Verificar que funciona com 1 VU | Erros de configuração, falha de startup |
| **Load test** | 30 min – 2 h | Validar SLOs sob carga esperada | Bottlenecks, limites de pool |
| **Stress test** | 20–60 min | Encontrar o ponto de ruptura | Capacidade máxima, modo de falha |
| **Soak test** | 4–24 h | Estabilidade temporal | Memory leaks, resource leaks |
| **Spike test** | 5–15 min | Pico súbito e recuperação | Elasticidade, timeout handling |
| **Capacity test** | 2–4 h | Modelar custo × throughput | Dimensionamento de infraestrutura |

### 2.3 Closed-loop vs. open-loop

**Closed-loop (virtual users):** cada virtual user termina uma requisição antes de enviar a próxima. A taxa efetiva é `N_VU / latência_de_ciclo`, e a latência de ciclo depende do servidor. Quando o servidor fica lento, a taxa cai automaticamente. É o modelo correto para representar um número **fixo** de agentes acoplados — por exemplo, N workers consumindo uma fila interna.

**Open-loop (arrival rate):** requisições chegam a uma taxa fixa, independente do estado do servidor. É o modelo correto para representar usuários externos, que não sabem nem se importam com o estado do seu backend. Quando o servidor fica lento, as requisições se acumulam — exatamente o que acontece em produção.

```
Servidor com capacidade μ = 20 req/s (2 workers × 100 ms de serviço)

Closed-loop, 4 VUs:
  Throughput = 20 req/s (limitado pelo servidor)
  Latência   = L/λ = 4/20 = 200 ms          ← função do nº de VUs, não da carga real
  Aumentar para 8 VUs: throughput continua 20 req/s, latência vira 400 ms

Open-loop, 24 req/s (20% acima da capacidade):
  Chegam 24/s, saem 20/s → backlog cresce 4 requisições por segundo
  Em t segundos: backlog = 4t, latência ≈ 4t/20 = 0,2·t segundos
  Em t = 120 s: latência ≈ 24 s                ← sem teto; cresce enquanto durar o teste
```

> **Armadilha:** em closed-loop, aumentar o número de VUs para "gerar mais carga" não gera mais carga depois que o servidor satura — gera mais latência reportada. O throughput fica preso em μ. Se o seu relatório mostra throughput constante e latência proporcional aos VUs, você mediu o gerador, não o serviço.

### 2.4 Coordinated omission

Fenômeno em que o gerador de carga "coordena" com o servidor, reduzindo involuntariamente a pressão quando o servidor fica lento.

É **coordenado** porque gerador e servidor colaboram, sem intenção, para manter o sistema parecendo saudável: o servidor demora, o gerador espera, o servidor recebe menos carga. É **omissão** porque as requisições que teriam sido emitidas durante a espera — e apenas elas — desaparecem do conjunto de amostras.

A correção canônica, implementada no HdrHistogram e no wrk2, é reconstruir as amostras ausentes a partir do intervalo esperado entre requisições (Seção 11.1).

---

## 3. Base Teórica

### 3.1 Little's Law aplicada a load testing

`L = λ × W` relaciona o número de requisições em progresso (`L`), o throughput (`λ`) e a latência (`W`). Em load testing ela é usada em três direções distintas:

**Dimensionar o gerador.** Para sustentar 100 req/s com latência média de 200 ms, é preciso ter pelo menos `100 × 0,2 = 20` requisições em voo simultaneamente. Se a latência subir para 500 ms sob carga, sobem para 50. O gerador precisa de VUs suficientes para acomodar o pior caso, ou ele passa a ser o gargalo.

**Explicar o teto do closed-loop.** Com N VUs fixos, `L = N` por construção. Logo `W = N / λ`, e como λ satura em μ (a capacidade do servidor), `W` satura em `N/μ`. Essa é a fórmula do teto estrutural mencionado na Seção 1.

**Diagnosticar em runtime.** Se as três grandezas são observáveis em produção e `L` medido é muito maior que `λ × W` calculado, há requisições paradas em algum lugar que a métrica de latência não está contando (Seção 11.5).

```
Alvo: 100 req/s com latência média de 200 ms
  Requisições em voo = 100 × 0,200 = 20

Se a latência sobe para 500 ms na mesma taxa de chegada:
  Requisições em voo = 100 × 0,500 = 50
  Gerador precisa de maxVUs ≥ 50, ou passa a throttlar sozinho
  (em k6, o sintoma é a métrica dropped_iterations > 0)
```

> **Armadilha:** `dropped_iterations > 0` em k6, ou `maxVUs` atingido em qualquer gerador, invalida o teste em open-loop. Significa que o gerador deixou de emitir requisições no horário planejado — ou seja, reintroduziu coordinated omission por baixo do executor open-loop.

### 3.2 Modelo M/M/1 — o joelho da curva de latência

Modelando o servidor como uma fila M/M/1 (chegadas Poisson, tempo de serviço exponencial, 1 servidor):

```
μ = taxa de serviço (req/s)          ρ = λ/μ = utilização
λ = taxa de chegada (req/s)          1/μ = tempo de serviço

Tempo total no sistema (serviço + espera):
  W_total = 1 / (μ × (1 − ρ))

Tempo de espera em fila (só a fila):
  W_fila  = W_total − 1/μ = ρ / (μ × (1 − ρ))
```

Com `μ = 500 req/s`, o tempo de serviço é `1/500 = 2 ms`:

| λ (req/s) | ρ | W_total | W_fila | Comentário |
|---|---|---|---|---|
| 400 | 0,80 | 10 ms | 8 ms | fila já é 4× o serviço |
| 450 | 0,90 | 20 ms | 18 ms | dobra com 12,5% mais carga |
| 490 | 0,98 | 100 ms | 98 ms | 10× a latência de ρ=0,80 |
| 499 | 0,998 | 1000 ms | 998 ms | colapso |

Este é o "joelho" da curva de latência: abaixo de ~70–80% de utilização a fila é pequena e a latência é dominada pelo serviço; acima de 90% a fila domina e a latência diverge. O objetivo do capacity test é encontrar esse ponto de inflexão, não o ponto onde o sistema quebra.

> **Insight:** o M/M/1 assume variabilidade exponencial no tempo de serviço. Um serviço com tempo de serviço quase determinístico (M/D/1) tem exatamente **metade** da espera em fila para a mesma utilização. A forma da curva é a mesma; o que muda é a altura. Por isso um sistema com queries uniformes tolera utilização mais alta que um com queries de custo variável — e por isso datasets não representativos (Seção 9) mentem mesmo quando o throughput está certo.

### 3.3 Derivando o efeito da coordinated omission

O erro comum é tentar demonstrar a CO com uma mistura estática de latências ("99% em 10 ms, 1% em 1000 ms"). Isso não demonstra nada: a p99 dessa mistura é a mesma em qualquer modelo de loop, porque a mistura já está dada. O que a CO altera é **quantas amostras existem**.

Cenário conferível, com aritmética fechada:

```
Serviço: 10 ms de latência nominal
Falha periódica: a cada 10 s, o servidor congela por 1000 ms
Taxa planejada (open-loop): 100 req/s → intervalo esperado de 10 ms
Duração do teste: 100 s → 10 congelamentos, 10.000 requisições planejadas
```

**Medição ingênua (closed-loop, 1 VU).** Durante cada congelamento o VU emite **uma** requisição e fica travado nela por 1000 ms. Nos 90 s restantes, emite uma a cada 10 ms.

```
Amostras: 9.000 × 10 ms  +  10 × 1000 ms  =  9.010 amostras
p50  = 10 ms
p99  = amostra nº ceil(0,99 × 9.010) = 8.920  →  10 ms
p99.9 = amostra nº 9.001                      →  1000 ms
max   = 1000 ms
```

**Medição corrigida (open-loop, ou closed-loop com correção de CO).** Cada congelamento consome a janela de 100 requisições planejadas. A primeira espera 1000 ms; a segunda, que chegaria 10 ms depois, espera 990 ms; e assim por diante até a centésima, que espera 10 ms.

```
Amostras: 9.000 × 10 ms  +  10 × {1000, 990, 980, …, 20, 10} ms  =  10.000 amostras
p50  = 10 ms
p99  = amostra nº 9.900. Cada rampa TERMINA em 10 ms, então essas dez amostras
       se somam às 9.000 nominais: 9.010 amostras valem 10 ms e ocupam as
       posições 1–9.010. As 990 amostras acima de 10 ms ocupam 9.011–10.000.
       A posição 9.900 é a 890ª dessas 990; como há 10 cópias de cada valor
       distinto, ela cai no 89º valor de {20, 30, …, 1000}  →  900 ms
p99.9 = amostra nº 9.990 → 980ª das 990 → 98º valor distinto  →  990 ms
max   = 1000 ms
```

| Percentil | Ingênua (closed-loop, 1 VU) | Corrigida | Razão |
|---|---|---|---|
| p50 | 10 ms | 10 ms | 1× |
| p99 | 10 ms | 900 ms | **90×** |
| p99.9 | 1000 ms | 990 ms | ~1× |
| max | 1000 ms | 1000 ms | 1× |
| nº de amostras | 9.010 | 10.000 | — |

Três leituras a extrair da tabela:

1. **O max não denuncia o problema.** Ele é idêntico nos dois casos. Quem confia em "o pior caso está sob controle" não detecta CO.
2. **O dano se concentra no meio da cauda.** p50 e p99.9 quase coincidem; a p99 erra por 90×. É exatamente a região onde a maioria dos SLOs é definida.
3. **A assinatura da CO é a contagem de amostras.** 9.010 contra 10.000 planejadas. Todo relatório de load test em open-loop deveria exibir `requisições emitidas / requisições planejadas`; qualquer déficit é omissão.

> **Armadilha:** o gráfico de latência ao longo do tempo também engana. Nos dois casos ele mostra dez picos de 1000 ms. A diferença — nove picos com 100 amostras cada contra dez picos com 1 amostra cada — não é visível numa série temporal com resolução de segundos.

### 3.4 HdrHistogram — precisão sem perder a cauda

Um histograma de buckets lineares força uma escolha ruim: resolução fina o bastante para distinguir 5 ms de 15 ms exige tantos buckets que a faixa até 30 s fica inviável. O HdrHistogram resolve isso com buckets **log-lineares**: sub-buckets de resolução constante dentro de faixas que dobram de tamanho, o que garante um número fixo de dígitos significativos em toda a faixa dinâmica.

```
Configuração típica de latência:
  lowestDiscernibleValue    = 1 µs
  highestTrackableValue     = 60 s
  numberOfSignificantValueDigits = 3

Garantia: erro relativo ≤ 0,1% em qualquer valor da faixa.
  Um valor de 5 ms é distinguido de 5,005 ms
  Um valor de 20 s é distinguido de 20,02 s

Custo:
  recordValue(v)              → O(1): cálculo do índice + incremento de contador
  getValueAtPercentile(p)     → O(nº de buckets), independente do nº de amostras
  footprint                   → função de (lowest, highest, digits), NÃO do nº de
                                amostras. Confira o seu com getEstimatedFootprintInBytes()
```

Sobre thread-safety, o ponto onde a maioria dos usos erra:

| Classe | Thread-safe? | Uso |
|---|---|---|
| `Histogram` | **Não** | Uso confinado a uma thread, ou já protegido externamente |
| `AtomicHistogram` | Sim | Múltiplos escritores; leitura pode ver estado inconsistente |
| `ConcurrentHistogram` | Sim | Múltiplos escritores, leitura consistente via `Recorder` |
| `Recorder` | Sim | Muitos escritores, um leitor, com troca atômica de intervalo |
| `SingleWriterRecorder` | Sim (1 escritor) | Um escritor, um leitor — o mais barato dos seguros |

> **Armadilha:** `Histogram` é a classe que aparece em todo exemplo introdutório e **não é thread-safe**. Usá-la a partir de várias threads de um gerador de carga produz contadores corrompidos silenciosamente — sem exceção, sem log, apenas percentis errados. Use `Recorder` ou `SingleWriterRecorder` e obtenha o `Histogram` por `getIntervalHistogram()`.

---

## 4. Funcionamento na JVM

### 4.1 Como os geradores implementam virtual users

O modelo de concorrência do gerador determina quantos VUs cabem numa máquina — e, portanto, se você consegue ou não sustentar open-loop quando a latência do alvo cresce.

| Gerador | Unidade de VU | Custo por VU | Consequência prática |
|---|---|---|---|
| **JMeter** (5.x) | 1 platform thread da JVM | Stack de ~1 MB (default de `-Xss` em x86-64) + estado do sampler | Algumas centenas a ~1–2 mil VUs por JVM antes de o próprio JMeter virar o gargalo |
| **Gatling** (3.12+) | Mensagem numa fila MPSC processada por um `Executor`, sobre Netty | Poucos KB de estado de cenário | Dezenas de milhares de VUs por processo |
| **k6** (0.4x+) | 1 goroutine **com um runtime JS próprio** (goja) | **1–5 MB por VU** em scripts simples; dezenas de MB com upload ou módulos grandes | Milhares de VUs por máquina, com RAM como limite dominante |
| **wrk2** | Conexão em event loop epoll, opcionalmente com script Lua | Poucos KB | Dezenas de milhares de conexões; sem lógica de cenário |

> **Específico de versão:** o Gatling usava Akka para o despacho de VUs até a série 3.11. O **Gatling 3.12 removeu a dependência do Akka**, substituindo-a por um `Executor` e uma fila MPSC — material anterior a 2024 que descreve "um actor Akka por VU" está desatualizado. ([What's new in Gatling 3.12](https://docs.gatling.io/release-notes/gatling/whats-new/3.12/))

> **Armadilha:** o VU do k6 é frequentemente descrito como "uma goroutine, ~2 KB". A goroutine custa isso; o **VU** não, porque carrega um interpretador JavaScript inteiro. A documentação oficial declara **1–5 MB por VU** em testes simples. Dimensionar o gerador pelo custo da goroutine erra por três ordens de grandeza — e o sintoma é o gerador entrar em swap justamente quando a latência do alvo sobe e o número de VUs em voo explode. ([Grafana k6 — Running large tests](https://grafana.com/docs/k6/latest/testing-guides/running-large-tests/))

### 4.2 Compilação JIT durante o load test

A JVM sob teste passa por compilação enquanto o teste roda, e isso invalida medições coletadas nas primeiras iterações. A escada de compilação no HotSpot com tiered compilation (o default) é:

| Tier | O que executa | Profiling |
|---|---|---|
| **0** | Interpreter (template-based) | Contadores de invocação e de backedge |
| **3** | Código C1 **com profiling completo** | Sim — é daqui que sai o perfil que o C2 consome |
| **2** | Código C1 com profiling limitado | Parcial (usado quando as filas do C2 estão cheias) |
| **1** | Código C1 **sem profiling** | Não (métodos triviais, que nunca irão ao C2) |
| **4** | Código C2, plenamente otimizado | Não |

O caminho típico de um método quente é `0 → 3 → 4`. Um método trivial pode ir direto para `1`. Sob pressão nas filas de compilação, o HotSpot usa `2` como estágio intermediário.

> **Armadilha:** a numeração dos tiers **não** é uma ordem de qualidade crescente. Tier 1 é código C1 final, sem profiling; Tier 3 é código C1 instrumentado, que é mais lento que o Tier 1 justamente porque coleta perfil. Descrever "Tier 1" como "interpretado" é o erro mais comum de material introdutório sobre JIT — o interpreter é o Tier 0. Detalhes no Módulo 1.4.1.

O que isso significa para o teste:

```
Fase inicial do teste (duração depende da taxa de chamadas, não do relógio):
  Métodos ainda no Tier 0/3 → latência alta e com variância alta
  Compilações do Tier 4 acontecendo em background → competem por CPU
  Deoptimizações (uncommon traps) → picos isolados de latência

Steady state:
  Hot path compilado no Tier 4, code cache estável, sem novas compilações
```

Não existe um "aqueça por 2 minutos" universal: o que governa é o número de invocações contra `Tier3InvocationThreshold` e `Tier4InvocationThreshold`, ou seja, a **taxa** de requisições. Aqueça por métrica, não por relógio:

```bash
# Considere aquecido quando a taxa de compilação estabilizar perto de zero:
jcmd <pid> Compiler.codelist | wc -l    # execute a cada 15 s; pare quando parar de crescer

# Ou instrumente: o evento JFR jdk.Compilation deixa de aparecer com frequência
```

Na prática, uma fase de warm-up com **ramp-up gradual até a carga alvo**, seguida de descarte explícito das métricas dessa fase, resolve o caso comum. O importante é que o descarte seja explícito no relatório — e não que a média global inclua um período que não representa nada.

### 4.3 O pool de conexões como primeiro gargalo

Sob carga crescente, o recurso que satura primeiro em serviços com banco costuma não ser CPU nem heap, mas o pool de conexões. A mecânica completa é o assunto do Módulo 1.8.2; aqui interessa apenas a **assinatura observável no load test**:

- p50 baixo e p99 alto, com o histograma claramente **bimodal**: um modo corresponde a requisições que pegaram conexão imediatamente, o outro a requisições que esperaram na fila do pool.
- A métrica `hikaricp.connections.pending` sai de zero e não volta.
- CPU da aplicação baixa enquanto a latência sobe — as threads estão paradas, não computando.

Por Little's Law, o número de conexões necessárias é `λ_db × W_db`. Quando esse produto ultrapassa o `maximumPoolSize`, a espera pelo pool passa a dominar a latência total.

> Aprofundado no **Módulo 1.8.2**, incluindo o modelo M/M/c da fila do pool, o `ConcurrentBag` do HikariCP e o procedimento de dimensionamento. Nada nesta seção é pré-requisito do laboratório da Seção 7.

### 4.4 Pausas de GC durante o load test

Cada pausa stop-the-world do coletor aparece como um degrau na latência de todas as requisições em voo naquele instante. Isso é observável, mas a tentação de publicar uma tabela de "quanto dura cada tipo de pausa" deve ser resistida: as durações dependem do coletor, do tamanho e da ocupação das gerações, da taxa de alocação e do hardware. Números fixos são folclore.

O que se pode afirmar com segurança no baseline JDK 25:

- O coletor default é o **G1**, cuja meta de pausa é `-XX:MaxGCPauseMillis`, com **default 200 ms**. O G1 dimensiona o young gen dinamicamente para tentar cumprir essa meta; ele não a garante.
- O ZGC (generacional por definição desde o JDK 24, quando o modo não-generacional foi removido pelo JEP 490) tem pausas que não escalam com o tamanho do heap, tipicamente sub-milissegundo, ao custo de mais trabalho concorrente e maior consumo de CPU.
- Um **Full GC** no G1 é um evento de emergência, não parte do ciclo normal. A presença de qualquer Full GC num load test é, por si só, um achado.

Confira os defaults do seu ambiente em vez de acreditar em qualquer tabela, incluindo esta:

```bash
java -XX:+PrintFlagsFinal -version | grep -E "MaxGCPauseMillis|UseG1GC|UseZGC|G1HeapRegionSize"
```

O procedimento correto é correlacionar, não estimar:

```bash
# Ligue o log unificado com timestamps que casem com o relógio do gerador de carga:
-Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags:filecount=5,filesize=50m

# Depois do teste, cruze os timestamps de pausa com a série de latência do gerador.
# Se cada degrau de latência coincide com uma pausa, a causa é GC.
# Se não coincide, procure em outro lugar — pool, rede, dependência externa.
```

> **Insight:** nem todo tempo de parada da JVM é GC. `safepoint` no `-Xlog` acima existe porque operações como revogação de bias (histórico), deoptimização em massa, `Thread.getStackTrace` em muitas threads e dumps de heap também param todas as threads. Atribuir ao GC um degrau causado por outro safepoint é o erro de camada mais comum na leitura de um load test. Módulo 1.3.2 cobre a leitura do log.

---

## 5. Ferramentas e Instrumentação

### 5.1 Comparação de geradores

| Ferramenta | Modelo de VU | Script | Open-loop nativo | Melhor para |
|---|---|---|---|---|
| **Gatling** 3.12+ | Fila MPSC + Netty | Scala / Java / Kotlin DSL | Sim — `constantUsersPerSec`, `rampUsersPerSec` | CI/CD, relatórios, cenários complexos |
| **k6** 0.4x+ | Goroutine + runtime JS | JavaScript (ES6+) | Sim — `constant-arrival-rate`, `ramping-arrival-rate` | Scripting flexível, thresholds como gate de CI |
| **JMeter** 5.x | Platform thread | GUI + XML | Não por default — exige *Precise Throughput Timer* ou *Throughput Shaping Timer* | JDBC, JMS, protocolos legados |
| **wrk2** | epoll + Lua opcional | Lua | Sim, com correção de CO embutida | HTTP simples, medição de referência da cauda |
| **Locust** 2.x | gevent greenlet | Python | Não por default | Prototipagem, extensão em Python |

> **Regra prática:** se o alvo é um serviço exposto a usuários externos, você precisa de open-loop. Use Gatling, k6 com `constant-arrival-rate` ou wrk2. Closed-loop é adequado quando o cliente real é de fato um conjunto fixo de agentes acoplados — workers consumindo uma fila, por exemplo.

### 5.2 HdrHistogram — uso correto em Java

```java
import org.HdrHistogram.Histogram;
import org.HdrHistogram.SingleWriterRecorder;

import java.util.concurrent.TimeUnit;

// Um escritor (a thread que faz as requisições), um leitor (a thread de relatório).
// Faixa: 1 µs até 60 s, 3 dígitos significativos.
private static final long MAX_TRACKABLE_NS = TimeUnit.SECONDS.toNanos(60);
private final SingleWriterRecorder recorder =
        new SingleWriterRecorder(MAX_TRACKABLE_NS, 3);

// Na thread de escrita, a cada requisição:
long startNs = System.nanoTime();
doRequest();
recorder.recordValue(System.nanoTime() - startNs);

// Na thread de relatório, a cada intervalo:
Histogram interval = recorder.getIntervalHistogram();  // troca atômica; não bloqueia o escritor
System.out.printf(
        "count=%d  p50=%.2f ms  p99=%.2f ms  p99.9=%.2f ms  max=%.2f ms  mean=%.2f ms%n",
        interval.getTotalCount(),
        interval.getValueAtPercentile(50)   / 1e6,
        interval.getValueAtPercentile(99)   / 1e6,
        interval.getValueAtPercentile(99.9) / 1e6,
        interval.getMaxValue()              / 1e6,
        interval.getMean()                  / 1e6);
```

Três detalhes que decidem se o número sai certo:

**O teto precisa cobrir a pior latência possível.** `SingleWriterRecorder(3_600_000_000L, 3)` parece "1 hora" mas são **3,6 segundos** em nanossegundos — 1 hora seria `3_600_000_000_000L`. Valores acima do teto lançam `ArrayIndexOutOfBoundsException` em `recordValue`, e é exatamente sob carga alta que eles aparecem. Dimensione o teto acima do timeout do cliente.

**`getTotalCount()` é uma métrica de primeira classe.** Compare-a com o número de requisições que o plano deveria ter emitido no intervalo. Divergência é coordinated omission (Seção 3.3).

**A média nunca vai sozinha.** `getMean()` existe e é útil para calcular throughput por Little's Law, não para descrever a experiência do usuário.

### 5.3 Instrumentação da JVM sob teste

```bash
# Flags de startup da aplicação sob teste (JDK 25):
java \
  -Xms4g -Xmx4g \
  -XX:+AlwaysPreTouch \
  -XX:NativeMemoryTracking=summary \
  -XX:StartFlightRecording=name=loadtest,settings=profile,filename=loadtest.jfr,dumponexit=true \
  -Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags:filecount=5,filesize=50m \
  -jar app.jar
```

| Flag | Por que está aqui |
|---|---|
| `-Xms` = `-Xmx` | Elimina redimensionamento do heap como variável do experimento |
| `-XX:+AlwaysPreTouch` | Toca todas as páginas no startup; move o custo de page fault para fora da janela de medição. Aumenta o tempo de startup proporcionalmente ao heap |
| `-XX:NativeMemoryTracking=summary` | **Obrigatório no startup** para que `jcmd VM.native_memory` funcione depois. Sem ela, o comando responde "Native memory tracking is not enabled". Overhead declarado de 5–10% |
| `-XX:StartFlightRecording=...` | Inicia o JFR junto com a aplicação, cobrindo também o warm-up |

> **Específico de versão:** a flag `-XX:+FlightRecorder` **não existe mais**. Foi deprecada no JDK 13 ([JDK-8225312](https://bugs.openjdk.org/browse/JDK-8225312)), tornada obsoleta no 14 e expirada no 15. No JDK 25 ela faz a JVM abortar com `Unrecognized VM option 'FlightRecorder'`. O JFR está sempre disponível; use `-XX:StartFlightRecording` ou `jcmd JFR.start`.

Comandos durante o teste, cada um com o seu propósito:

```bash
# JFR sob demanda (se não foi iniciado no startup):
jcmd <pid> JFR.start name=loadtest settings=profile duration=30m filename=loadtest.jfr

# Memória nativa — exige a flag de startup acima. Confirme que a saída NÃO é vazia:
jcmd <pid> VM.native_memory summary

# Thread dump que INCLUI virtual threads (jstack clássico não as lista):
jcmd <pid> Thread.dump_to_file -format=json threads.json

# Histograma de objetos vivos — para investigar crescimento de heap em soak test:
jcmd <pid> GC.class_histogram

# Métricas de pool e executor, via Actuator (Spring Boot):
curl -s localhost:8080/actuator/metrics/hikaricp.connections.pending
curl -s localhost:8080/actuator/metrics/executor.active
```

> **Armadilha:** um comando de diagnóstico que retorna vazio se parece com "está tudo bem". `jcmd VM.native_memory` sem a flag de startup, um `grep` por um campo que não existe naquele arquivo, uma métrica com nome ligeiramente errado — todos falham em silêncio. Rode cada comando de coleta contra um processo real **antes** de colocá-lo no runbook e confirme que produz saída não-vazia.

### 5.4 Correlação de métricas

O valor de um load test está na correlação temporal entre a visão do cliente e a visão do servidor. Sincronize os relógios (NTP) e alinhe as séries:

```
Do lado do cliente (k6 / Gatling):
  http_req_duration p50/p99/p99.9   ← latência como o usuário vê
  http_req_failed rate              ← erros do ponto de vista do cliente
  vus / vus_max                     ← VUs em voo; se bate no teto, o gerador saturou
  dropped_iterations                ← requisições que o gerador NÃO emitiu (crítico)

Do lado do servidor (Micrometer / Actuator):
  http_server_requests_seconds      ← latência como o servidor vê (exclui rede e fila TCP)
  hikaricp_connections_pending      ← fila do pool
  jvm_gc_pause_seconds              ← pausas do coletor
  jvm_memory_used_bytes{area="heap"}← tendência de heap (soak test)

Leitura cruzada:
  cliente alto + servidor baixo       → fila fora da aplicação (accept queue, rede, LB)
  cliente alto + servidor alto        → a aplicação é o gargalo; siga para pool/GC/CPU
  dropped_iterations > 0              → o teste é inválido; aumente maxVUs e repita
  vus == vus_max                      → idem
```

> **Insight:** a diferença entre `http_req_duration` (cliente) e `http_server_requests_seconds` (servidor) é o tempo que a requisição passou **fora** do código da aplicação: fila de accept do TCP, threads do container ocupadas, rede. Quando essa diferença cresce enquanto a métrica do servidor fica plana, o gargalo já não está no seu código — está na frente dele. É o sintoma que o laboratório da Seção 7 produz de propósito.

---

## 6. Metodologia Prática

### 6.1 Estrutura de um plano de teste

```
Fase 1 — Smoke test (5 min)
  Carga: 1 VU
  Objetivo: o sistema sobe, responde e os asserts do script passam
  Critério: zero erros; se o smoke falha, nada depois faz sentido

Fase 2 — Warm-up (até estabilizar, não por relógio)
  Carga: ramp-up de 0 até ~20% da carga alvo
  Objetivo: compilação JIT concluída, caches e pools populados
  Critério: taxa de compilação estabilizada; métricas DESCARTADAS

Fase 3 — Load test / baseline (30 min)
  Carga: a carga esperada em produção, em OPEN-LOOP
  Critério: p99 < SLO, error rate < limiar, dropped_iterations == 0

Fase 4 — Stress test (20 min)
  Carga: rampa de 100% até 300% da carga esperada
  Objetivo: localizar o joelho da curva e observar o MODO de falha
  Critério: registrar a carga onde o SLO passa a ser violado

Fase 5 — Soak test (4 h ou mais)
  Carga: ~70% da capacidade máxima sustentável achada na fase 4
  Critério: p99 na hora 4 não mais que 20% acima do da hora 1;
            heap após GC completo sem tendência de crescimento
```

> **Armadilha:** as fases 3 e 4 medem coisas diferentes e não se substituem. O load test responde "atendo o SLO na carga que espero?". O stress test responde "quando eu falhar, falho como?" — degradando graciosamente ou colapsando. Um sistema pode passar na fase 3 e, na fase 4, revelar que a 110% da carga o modo de falha é indisponibilidade total.

### 6.2 Encontrando a capacidade máxima sustentável

```
1. Estabelecer o SLO e a janela de avaliação antes de começar.
2. Começar em ~50% da capacidade estimada, em open-loop.
3. Medir 5 minutos em regime (depois do warm-up); registrar p50/p99/p99.9/max,
   error rate, dropped_iterations e o recurso mais carregado.
4. Se o SLO é atendido e dropped_iterations == 0: subir a carga em 20% e repetir.
5. Se o SLO é violado: recuar 10% e refinar por bisseção até a resolução desejada.
6. Parar quando a diferença entre "passa" e "falha" for menor que a variância entre
   execuções repetidas na mesma carga. Abaixo disso o número é ruído.

Documentar, sempre em conjunto:
  - carga máxima sustentável (req/s) e o SLO que ela atende
  - p50, p90, p99, p99.9 e max nessa carga
  - qual recurso satura primeiro (o capacity limiter) e com que evidência
  - a versão exata do artefato, do JDK e das flags
```

O último item é o que transforma o teste em baseline. Sem ele, a próxima execução não é comparável e o valor histórico é zero.

### 6.3 Detectando coordinated omission no resultado

Em ordem de força da evidência:

**1. Déficit de amostras (conclusivo).** Em open-loop, compare requisições emitidas com requisições planejadas (`rate × duração`). Qualquer déficit, ou `dropped_iterations > 0`, significa que o gerador omitiu carga. É a única checagem que prova a CO em vez de sugeri-la.

**2. Latência proporcional ao número de VUs (quase conclusivo).** Rode o mesmo teste com N e 2N VUs em closed-loop. Se o throughput não muda e a latência média dobra, você está medindo `N/μ` — o teto estrutural da Seção 3.1 — e não o servidor.

**3. Throughput constante durante picos de latência (indício).** Se o servidor degradou e a taxa de chegada não caiu, ou o gerador é open-loop de verdade, ou a série está agregada grosso demais para mostrar a queda.

**4. Distribuição estreita (indício fraco).** Uma razão p99/p50 baixa é *compatível* com CO, mas também com um sistema saudável operando bem abaixo da saturação, com tempo de serviço pouco variável. Não use isso como prova.

> **Armadilha:** a regra "p99 deve ser 3–10× o p50" circula como se fosse universal. Não é. Ela vale para sistemas **próximos da saturação e com mistura variável de payloads**. Um serviço em memória, ocioso e com trabalho uniforme legitimamente tem p99/p50 < 2. Usar a razão como prova de CO produz falsos positivos exatamente nos sistemas mais bem construídos.

---

## 7. Hands-on / Laboratório

### Objetivo

Demonstrar, com números que você pode prever antes de rodar, que o closed-loop tem um **teto de latência estrutural** e que apenas o open-loop revela o comportamento do sistema acima da capacidade.

O laboratório é construído para que o resultado seja verificável por aritmética: a capacidade do serviço é fixada por construção, e a latência esperada em cada cenário é calculada antes da execução.

### Ambiente

| Requisito | Valor |
|---|---|
| SO | Linux x86-64 (glibc). macOS e WSL2 funcionam; ajuste os limites de FD |
| JDK | OpenJDK 25 (Temurin 25.0.x ou equivalente) |
| Framework | Spring Boot 4.0.x (ou 3.5.5+) — as duas linhas declaram suporte de primeira classe a Java 25 |
| Ferramentas | Docker 24+ com BuildKit, k6 0.49+, `jq` |
| Hardware mínimo | 4 cores, 8 GB de RAM |
| Tempo de execução | ~15 minutos, incluindo o build |

Confirme as versões antes de começar — o resultado depende delas:

```bash
java -version        # esperado: openjdk version "25"
k6 version           # esperado: k6 v0.49 ou superior
docker --version     # esperado: 24+ (BuildKit habilitado por default)
jq --version
```

> **Armadilha:** este laboratório roda o gerador de carga **no mesmo host** que a aplicação — exatamente o que a Seção 9 classifica como anti-pattern 3. A violação é deliberada e aceitável aqui por um motivo específico: o gargalo não está sendo *medido*, está sendo *imposto* por construção (2 threads × 100 ms). O que se verifica são razões entre cenários, e a distorção do loopback afeta os dois igualmente. Numa medição de capacidade real ela não seria aceitável: o gerador competiria por CPU com o alvo justamente no regime saturado, e a latência de rede de ~0,05 ms do loopback substituiria a de 1–5 ms de uma rede real. Se a sua máquina tiver 8 cores ou mais, isole os dois com `docker run --cpuset-cpus=0,1` e `taskset -c 2-7 k6 run …`.

### O serviço sob teste

A capacidade é fixada de propósito: **2 threads de processamento × 100 ms de serviço determinístico = 20 req/s**. Nada mais no serviço consome tempo relevante.

`pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>loadtest-lab</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <!-- Spring Boot 4.0.x declara suporte de primeira classe a Java 25.
         A linha 3.5.5+ também serve; linhas anteriores (3.4 e abaixo) têm
         suporte declarado só até Java 23 e não são uma base confiável
         para o AMBIENTE_LAB deste curso. -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.0.0</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>25</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

`src/main/resources/application.yaml`:

```yaml
server:
  port: 8080
  tomcat:
    threads:
      max: 2          # capacidade fixada: 2 workers
      min-spare: 2
    accept-count: 5000  # backlog grande o bastante para a fila ser OBSERVÁVEL,
                        # em vez de virar "connection refused" (ver nota abaixo)
    max-connections: 8000

spring:
  threads:
    virtual:
      enabled: false  # platform threads: é o teto de 2 workers que queremos medir

management:
  endpoints:
    web:
      exposure:
        include: metrics, health
```

`src/main/java/com/example/loadtestlab/LoadTestLabApplication.java`:

```java
package com.example.loadtestlab;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;
import java.util.UUID;
import java.util.concurrent.atomic.AtomicLong;

@SpringBootApplication
public class LoadTestLabApplication {

    public static void main(String[] args) {
        SpringApplication.run(LoadTestLabApplication.class, args);
    }

    @RestController
    @RequestMapping("/api")
    static class OrderController {

        private static final long SERVICE_TIME_MS = 100;
        private final AtomicLong served = new AtomicLong();

        // 201 CREATED explícito: o script k6 verifica exatamente este status.
        @PostMapping("/orders")
        @ResponseStatus(HttpStatus.CREATED)
        Map<String, Object> createOrder(@RequestBody Map<String, Object> body)
                throws InterruptedException {

            // Tempo de serviço determinístico. Não é uma simulação realista de
            // um serviço; é um relógio, para que a capacidade seja conhecida:
            // 2 threads / 100 ms = 20 req/s exatos.
            Thread.sleep(SERVICE_TIME_MS);

            return Map.of(
                    "orderId", UUID.randomUUID().toString(),
                    "status", "CREATED",
                    "servedTotal", served.incrementAndGet());
        }
    }
}
```

> **Insight:** `accept-count: 5000` é deliberadamente irrealista. Com o default do Tomcat (100), a fila estoura e o cliente recebe `connection refused` em vez de latência alta — que é, aliás, o modo de falha real da maioria dos serviços em produção, e o motivo pelo qual muita gente nunca chega a **ver** a fila crescer. Aqui o backlog é grande para que a fila seja mensurável. Repita o experimento depois com `accept-count: 100` e observe o modo de falha mudar de "lento" para "recusado" sem que nada no seu código mude.

`Dockerfile`:

```dockerfile
# Imagem de build com Maven já instalado e versionado: sem `apt-get` em tempo
# de build, sem dependência do wrapper `mvnw`, sem fallback silencioso.
# Um `||` que mascara a falha da primeira branch é a mesma classe de defeito
# que um `grep` sem resultado: o build "passa" por um caminho que você não
# escolheu e não controla.
FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /src/target/loadtest-lab-1.0.0.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", \
  "-Xms1g", "-Xmx1g", \
  "-XX:+AlwaysPreTouch", \
  "-XX:NativeMemoryTracking=summary", \
  "-XX:StartFlightRecording=name=lab,settings=profile,filename=/app/lab.jfr,dumponexit=true", \
  "-Xlog:gc*,safepoint:file=/app/gc.log:time,uptime,level,tags", \
  "-jar", "app.jar"]
```

```bash
docker build -t loadtest-lab .
docker run -d --name loadtest-lab --cpus=2 -p 8080:8080 loadtest-lab

# Smoke test antes de qualquer medição:
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" \
  -X POST localhost:8080/api/orders \
  -H 'Content-Type: application/json' -d '{"productId":42}'
# Esperado: 201 e ~0,10 s. Se não for isso, pare e corrija antes de seguir.
```

### Previsão analítica — calcule antes de rodar

Este passo não é opcional. Um laboratório comparativo cujo resultado não foi previsto analiticamente não valida nada: ele apenas produz números que você vai aceitar.

```
Capacidade do serviço:
  μ = threads / tempo_de_serviço = 2 / 0,100 s = 20 req/s

Cenário A — closed-loop, N VUs:
  O servidor satura em 20 req/s, logo λ = μ = 20 req/s
  Por Little's Law, L = N (por construção do closed-loop), então:
      W = L / λ = N / 20 segundos
  N =  4 VUs → W = 200 ms
  N =  8 VUs → W = 400 ms
  N = 16 VUs → W = 800 ms
  Throughput reportado: 20 req/s em TODOS os casos.

Cenário B — open-loop, λ = 24 req/s (20% acima da capacidade), 120 s:
  Backlog(t) = (λ − μ) · t = 4·t requisições
  W(t)       = Backlog(t) / μ = 4t / 20 = 0,2·t segundos
  t =  30 s → W ≈  6 s
  t =  60 s → W ≈ 12 s
  t = 120 s → W ≈ 24 s
  Latência média sobre a execução ≈ 12 s; p99 ≈ 0,99 × 24 ≈ 23,8 s
  Requisições em voo ao final = 24 × 24 ≈ 576  → maxVUs precisa ser ≥ ~800
```

> **Medido:** os valores acima são **derivados**, não colhidos. São o que a mecânica do experimento obriga a acontecer, com tolerância de ±15% para overhead de rede, agendamento do SO e jitter do gerador. Se a sua execução divergir muito disso, o desvio é a informação interessante — investigue o ambiente antes de concluir qualquer coisa sobre closed-loop e open-loop.

### Cenário A — closed-loop

`k6-closed-loop.js`:

```javascript
import http from 'k6/http';
import { check } from 'k6';

// Rode três vezes, variando VUS: 4, 8, 16.
// A previsão é que o throughput NÃO mude e a latência escale linearmente.
const VUS = Number(__ENV.VUS || 4);

export const options = {
    scenarios: {
        closed: {
            executor: 'constant-vus',
            vus: VUS,
            duration: '90s',
            gracefulStop: '30s',
        },
    },
    // Descarta os primeiros 30 s (warm-up do JIT) da avaliação do threshold:
    thresholds: {
        'http_req_failed': ['rate<0.01'],
    },
};

export default function () {
    const res = http.post(
        'http://localhost:8080/api/orders',
        JSON.stringify({ productId: 42, quantity: 1 }),
        { headers: { 'Content-Type': 'application/json' }, timeout: '120s' }
    );
    check(res, { 'status 201': (r) => r.status === 201 });
}
```

```bash
for n in 4 8 16; do
  echo "=== closed-loop com $n VUs ==="
  VUS=$n k6 run --summary-trend-stats="avg,p(50),p(99),max" k6-closed-loop.js \
    | grep -E "http_reqs|http_req_duration|iterations"
done
```

### Cenário B — open-loop

`k6-open-loop.js`:

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
    scenarios: {
        open: {
            executor: 'constant-arrival-rate',
            rate: 24,               // 24 req/s: 20% acima da capacidade de 20 req/s
            timeUnit: '1s',
            duration: '120s',
            preAllocatedVUs: 200,
            maxVUs: 900,            // Little's Law: 24 req/s × 24 s ≈ 576 em voo no fim
            gracefulStop: '60s',
        },
    },
    thresholds: {
        // O teste DEVE falhar aqui. A falha é o resultado esperado.
        'http_req_duration': ['p(99)<500'],
        // Se este falhar, o gerador omitiu carga e a execução é inválida:
        'dropped_iterations': ['count==0'],
    },
};

export default function () {
    const res = http.post(
        'http://localhost:8080/api/orders',
        JSON.stringify({ productId: 42, quantity: 1 }),
        { headers: { 'Content-Type': 'application/json' }, timeout: '120s' }
    );
    check(res, { 'status 201': (r) => r.status === 201 });
}
```

```bash
# O resumo do k6 agrega a execução inteira e NÃO expõe a série temporal.
# O critério 3 depende da inclinação da latência no tempo, então exporte os pontos:
k6 run --out json=open-loop.json \
       --summary-trend-stats="avg,p(50),p(99),p(99.9),max" \
       k6-open-loop.js
```

```bash
# Extrai (t_relativo_em_segundos, latência) e ajusta uma reta por mínimos
# quadrados. A previsão analítica é inclinação de 0,2 s/s — ou seja, 200 ms
# de latência a mais por segundo decorrido de teste.
# O jq converte o timestamp ISO-8601 em epoch, para o awk não ter de parsear data.
jq -r 'select(.type=="Point" and .metric=="http_req_duration")
       | [(.data.time | fromdateiso8601), .data.value] | @tsv' open-loop.json \
| sort -n \
| awk -F'\t' '
    NR==1 { t0 = $1 }
    { x = $1 - t0; y = $2/1000;          # x em segundos, y em segundos
      n++; sx += x; sy += y; sxx += x*x; sxy += x*y }
    END {
      slope = (n*sxy - sx*sy) / (n*sxx - sx*sx);
      printf "amostras=%d  inclinacao=%.3f s/s  (previsto: 0.200)\n", n, slope
    }'
```

> **Armadilha:** `fromdateiso8601` falha se o timestamp do k6 vier com precisão de nanossegundos em alguma versão. Rode o primeiro `jq` isoladamente e confirme que ele imprime duas colunas numéricas **antes** de encadear o `awk` — um pipeline que aborta no meio devolve zero amostras, e "inclinação 0,000" se parece com "o sistema está estável".

### Critérios de sucesso — mensuráveis

O laboratório está correto se **todos** os quatro se verificarem:

| # | Critério | Como medir | Tolerância |
|---|---|---|---|
| 1 | O throughput em closed-loop é ~20 req/s **independentemente** do número de VUs | `http_reqs` ÷ duração, nas três execuções de A | 20 ± 3 req/s em todas |
| 2 | A latência em closed-loop escala linearmente com os VUs, seguindo `N/μ` | `http_req_duration` avg em A | 200 / 400 / 800 ms ± 15% |
| 3 | Em open-loop a latência cresce ao longo do tempo a ~0,2 s por segundo de teste | regressão linear sobre `open-loop.json` (pipeline `jq`+`awk` acima) | inclinação 0,2 ± 0,05 s/s, com `amostras` ≈ 2.880 |
| 4 | `p99_open / p99_closed(4 VUs)` ≥ 50× | ~23.800 ms ÷ ~200 ms | ≥ 50 |

E o teste é **inválido** — repita com `maxVUs` maior — se `dropped_iterations > 0` ou se `vus` atingiu `maxVUs` durante a execução B.

### O que este laboratório prova

O critério 2 é o resultado central. A latência do cenário A é uma função do **gerador** (`N/μ`), não do serviço. Com 4 VUs o relatório diz "p99 de 200 ms, dentro do SLO de 500 ms"; com 16 VUs, o mesmo serviço, sem nenhuma alteração, "viola o SLO". Nem uma leitura nem a outra descreve o serviço.

O cenário B descreve. A 24 req/s — uma carga que nenhuma configuração de closed-loop conseguiria caracterizar, porque em closed-loop a taxa nunca passa de 20 — o sistema não tem regime estacionário: a fila cresce enquanto durar a carga. Essa é a informação que decide capacidade, e ela é estruturalmente invisível no cenário A.

### Extensões

1. Repita B com `rate: 18` (10% **abaixo** da capacidade) e observe a latência estabilizar em vez de divergir. O contraste entre ρ < 1 e ρ > 1 é o joelho da Seção 3.2 medido na prática.
2. Repita B com `accept-count: 100` no `application.yaml` e observe o modo de falha mudar de latência alta para erros de conexão.
3. Ligue `spring.threads.virtual.enabled=true` e explique, pela Seção 4.1, por que a capacidade deixa de ser 20 req/s — e o que passa a ser o gargalo.

---

## 8. Casos Reais

> Os dois casos abaixo são **compostos para fins didáticos**, montados a partir de padrões recorrentes em postmortems públicos de incidentes de capacidade. Os números ilustram a mecânica e não correspondem a um sistema específico. Para casos com métricas auditáveis, veja as fontes na Seção 14.

### Caso 1 — O teste que aprovou um sistema que não existia

**Sintoma.** Serviço de e-commerce falha no pico sazonal com p99 na casa das dezenas de segundos e taxa de erro de dois dígitos. O load test pré-lançamento, executado com o Thread Group padrão do JMeter e 500 VUs, tinha reportado p99 de 180 ms e zero erros.

**Hipótese.** O relatório do teste indicava throughput "sustentado" idêntico em todas as execuções e latência que crescia proporcionalmente ao número de VUs configurado. Isso é a assinatura do teto `N/μ`.

**Medição.** Repetição do teste em open-loop, com a mesma taxa nominal que o teste original *reportava* ter sustentado:

```
Fase 1 — reproduzir a leitura original (closed-loop, 500 VUs):
  throughput ≈ constante, latência ≈ 500/throughput  → confirma o teto estrutural

Fase 2 — mesma taxa em open-loop:
  dropped_iterations > 0 na primeira tentativa → maxVUs insuficiente, execução descartada
  Repetido com maxVUs adequado: fila cresce monotonicamente, error rate sobe
  quando o timeout do cliente é atingido
```

**Causa raiz.** Duas, encadeadas. A capacidade real do serviço era muito inferior à taxa que o teste dizia sustentar, porque em closed-loop o throughput reportado **é** a capacidade — o teste nunca tinha aplicado pressão acima dela. E o pool de conexões estava dimensionado para a latência de banco observada em baixa carga, não para a latência sob contenção.

**Solução.** Migração dos testes para open-loop com `dropped_iterations` como gate de validade; dimensionamento do pool por Little's Law com a latência de banco medida **sob carga**, não em repouso; alerta de p99 recalibrado a partir do SLO em vez de um valor redondo.

**Lição metodológica.** Um throughput reportado por um teste closed-loop não é uma medida de capacidade — é a capacidade que o teste conseguiu extrair, que é a mesma coisa apenas quando o servidor está saturado. Antes de acreditar num número de capacidade, verifique se a carga foi **imposta** ou **negociada**.

---

### Caso 2 — Leak encontrado pelo soak test, não pelo load test

**Sintoma.** Feature nova passa em load test de 30 minutos com folga. No soak test de 4 horas, incluído no pipeline por política recente, o heap cresce monotonicamente e a JVM termina em `OutOfMemoryError`.

**Hipótese.** Crescimento de heap linear no tempo, com latência estável até o ponto em que o GC passa a dominar, é a assinatura de retenção não intencional — não de sizing de heap.

**Medição.**

```bash
# 1. Confirmar que o crescimento é de objetos VIVOS, e não ocupação transitória:
#    o que importa é a ocupação DEPOIS da coleta, não a instantânea.
#    A linha de pausa do log unificado traz "antes->depois(total)":
#      [12.345s][info][gc] GC(7) Pause Young (Normal) ... 512M->128M(1024M) 15.2ms
#    O campo "depois" é o que precisa ser plotado ao longo do tempo:
grep -oE "GC\([0-9]+\) Pause [^0-9]*[0-9]+[MG]->[0-9]+[MG]\([0-9]+[MG]\)" gc.log \
  | grep -oE "\->[0-9]+[MG]" | tr -d '>-' | tail -40
#    Confirme que a saída NÃO é vazia antes de tirar qualquer conclusão.
#    Alternativa mais robusta que depender do formato da linha de pausa:
#      -Xlog:gc+heap=info  →  emite "Heap after GC invocations=N" com a ocupação

# 2. Identificar o tipo que cresce (NÃO use VM.native_memory para isto:
#    NMT reporta arenas nativas da JVM, nunca instâncias de objetos Java):
jcmd <pid> GC.class_histogram | head -20

# 3. Confirmar a cadeia de retenção com um heap dump analisado no Eclipse MAT:
jcmd <pid> GC.heap_dump /tmp/heap.hprof
#    No MAT: Dominator Tree → quem mantém as instâncias vivas
```

**Causa raiz.** Um `HashMap` estático usado como cache, sem limite de tamanho e sem expiração, indexado por uma chave de alta cardinalidade. Cada requisição com chave inédita acrescentava uma entrada permanente. Em 30 minutos o crescimento era invisível dentro da folga do heap; em 4 horas, não.

**Solução.** Substituição por um cache com limite explícito e política de expiração, e um alerta sobre a ocupação do heap **após coleta completa** — a única série que distingue leak de uso normal.

**Lição metodológica.** Load test e soak test detectam classes disjuntas de defeito. Nenhuma duração de load test encontra um leak cuja taxa de crescimento é baixa em relação à folga do heap; a única variável que o expõe é o tempo. E o instrumento importa: `VM.native_memory` responde sobre memória nativa da JVM, `GC.class_histogram` e heap dump respondem sobre objetos Java. Trocar um pelo outro produz uma investigação que não pode concluir nada.

---

## 9. Anti-patterns

### 1. Closed-loop para caracterizar um serviço com clientes externos

O throughput reportado é a capacidade do servidor, e a latência reportada é `N/μ` — nenhum dos dois responde "o que acontece quando a carga real chega". Detecta-se rodando o mesmo teste com N e 2N VUs: se o throughput não muda e a latência dobra, o gerador está no comando.

**Correto:** open-loop (`constant-arrival-rate` no k6, `constantUsersPerSec` no Gatling, wrk2), com `dropped_iterations == 0` como condição de validade.

### 2. Medir sem descartar o warm-up — ou descartar por relógio

```javascript
// RUIM: mede desde o primeiro request; a média global inclui o período interpretado
k6 run --vus 100 --duration 5m script.js

// RUIM TAMBÉM: "2 minutos de warm-up" é uma regra de relógio para um fenômeno
// que depende da TAXA de invocações. Em carga baixa, 2 minutos podem não bastar.

// CORRETO: fase de warm-up separada, com métricas descartadas por tag, e
// verificação explícita de que a compilação estabilizou antes de medir.
```

### 3. Gerador de carga no mesmo host que a aplicação

O gerador compete por CPU e memória com o alvo, e o loopback tem latência e comportamento de congestionamento diferentes de uma rede real. O efeito não é um viés constante que se possa descontar: ele aparece exatamente quando o alvo satura, que é o regime que interessa medir.

**Correto:** gerador em máquina separada, na topologia mais próxima possível da real. Se isso for impossível, declare a limitação no relatório em vez de fingir que o número é comparável.

### 4. Reportar média

```java
// RUIM:
double avg = responseTimes.stream().mapToLong(Long::longValue).average().orElse(0);
System.out.println("Latência média: " + avg + " ms");

// 9.999 requisições de 10 ms + 1 de 10.000 ms → média de 11 ms.
// "Média de 11 ms" descreve zero usuários: ninguém experimentou 11 ms.

// CORRETO: p50, p90, p99, p99.9, max, e a CONTAGEM de amostras.
// A média serve para um único propósito legítimo aqui: alimentar Little's Law.
```

### 5. Dataset não representativo

Testar com um punhado de IDs contra um banco de milhões de registros mede o cache do banco, não o banco. Além do viés óbvio de hit rate, há um efeito de segunda ordem: um dataset uniforme reduz a variância do tempo de serviço, e pela Seção 3.2 isso reduz a fila prevista para a mesma utilização. O teste fica otimista duas vezes.

**Correto:** cardinalidade e distribuição de acesso próximas das de produção, incluindo a proporção entre dados quentes e frios.

### 6. Tratar um único resultado como medida

Uma execução produz um número; a diferença entre duas execuções na mesma carga produz a **resolução** do seu experimento. Sem ela, não há como saber se uma variação de 8% entre releases é regressão ou ruído.

**Correto:** no mínimo três execuções na carga de baseline, com a dispersão registrada junto com a mediana. Módulo 1.1.2 cobre o tratamento estatístico.

---

## 10. Checklist Operacional

**Antes do load test**
- [ ] SLO documentado com métrica, limiar e janela de avaliação
- [ ] Gerador de carga em máquina separada da aplicação
- [ ] Dataset com cardinalidade e distribuição representativas
- [ ] Modo open-loop configurado (`constant-arrival-rate` / `constantUsersPerSec` / wrk2)
- [ ] `maxVUs` dimensionado por Little's Law para o **pior** caso de latência previsto
- [ ] Previsão analítica do resultado esperado feita e registrada
- [ ] Flags da JVM: heap fixo, `AlwaysPreTouch`, `-Xlog:gc*,safepoint`, `StartFlightRecording`, `NativeMemoryTracking`
- [ ] Relógios do gerador e do alvo sincronizados (NTP)
- [ ] Versão do artefato, do JDK e das flags registradas junto com o plano

**Durante o load test**
- [ ] Smoke test passou antes de qualquer medição
- [ ] Métricas da fase de warm-up marcadas para descarte
- [ ] `dropped_iterations` e `vus` vs. `maxVUs` monitorados em tempo real
- [ ] Heap após coleta completa acompanhado (soak test)
- [ ] Pool de conexões e executores acompanhados
- [ ] Carga exata em que o SLO passa a ser violado registrada

**Após o load test**
- [ ] `dropped_iterations == 0` e `vus < maxVUs` — se não, execução descartada
- [ ] Requisições emitidas conferidas contra requisições planejadas
- [ ] Percentis p50/p90/p99/p99.9/max **e a contagem de amostras** publicados juntos
- [ ] Degraus de latência correlacionados com timestamps de pausa no `gc.log`
- [ ] Recurso limitante identificado, com a evidência que o sustenta
- [ ] Dispersão entre execuções repetidas registrada
- [ ] JFR, `gc.log` e saída bruta arquivados como baseline versionado

---

## 11. Deep Dive

### 11.1 Correção de coordinated omission no HdrHistogram e no wrk2

A API do HdrHistogram implementa a reconstrução derivada na Seção 3.3:

```java
// Sem correção: registra uma amostra por resposta recebida.
histogram.recordValue(latencyNs);

// Com correção: registra a amostra E as amostras que teriam ocorrido
// nos intervalos planejados que passaram durante a espera.
histogram.recordValueWithExpectedInterval(latencyNs, expectedIntervalNs);
```

O método preenche o histograma com amostras adicionais em `latencyNs - expectedIntervalNs`, `latencyNs - 2×expectedIntervalNs`, e assim por diante, enquanto o valor for positivo. Para `latencyNs = 1000 ms` e `expectedIntervalNs = 10 ms`, ele acrescenta 99 amostras decrescentes — exatamente a rampa `{990, 980, …, 10}` da Seção 3.3.

Duas condições para que isso seja correto, e ambas são frequentemente violadas:

**O intervalo esperado precisa ser real.** Ele vem do plano de teste (`1/taxa`), não da latência observada. Passar a média medida como intervalo esperado gera uma correção circular que não corrige nada.

**A correção não substitui o open-loop.** Ela reconstrói estatisticamente o que teria acontecido *se* a fila tivesse se formado com a taxa planejada — assumindo tempo de serviço estável. Ela não captura efeitos não lineares reais da saturação: thrashing de GC, timeouts em cascata, esgotamento de pool. Por isso o wrk2, que implementa a correção, continua sendo um gerador de taxa constante: a correção é uma rede de segurança para a medição, não uma licença para voltar ao closed-loop.

> **Fonte primária:** [HdrHistogram — `recordValueWithExpectedInterval`](https://github.com/HdrHistogram/HdrHistogram) e [wrk2](https://github.com/giltene/wrk2), ambos de Gil Tene.

### 11.2 Universal Scalability Law para capacity planning

A USL de Neil Gunther modela o throughput relativo em função da concorrência, com dois termos de penalidade:

```
C(N) = N / (1 + α(N − 1) + βN(N − 1))

N = nível de concorrência (threads, workers, VUs)
α = coeficiente de contenção   (serialização: locks, seções críticas, recurso único)
β = coeficiente de coerência   (comunicação ponto-a-ponto: invalidação de cache, sincronização)
```

Os dois termos têm comportamentos qualitativamente distintos:

- Com `α > 0` e `β = 0`, o throughput cresce e satura assintoticamente em `1/α`. É a Lei de Amdahl.
- Com `β > 0`, o throughput atinge um **máximo** e depois **decresce** — mais concorrência produz menos trabalho. O pico está em:

```
N* = sqrt( (1 − α) / β )
```

> **Armadilha:** a forma `N* = sqrt(1/β)`, que circula em vários textos, é a aproximação para `α = 0` — justamente o caso que não interessa, já que sistemas reais têm contenção. Com `α = 0,05` e `β = 0,0005`, a fórmula correta dá `N* ≈ 43,6` e a aproximação dá `N* ≈ 44,7`; com `α = 0,3`, a diferença já é de 16%.

Para ajustar aos seus dados, meça o throughput em `N = 1, 2, 4, 8, 16, 32`, normalize por `C(1)` e ajuste `α` e `β` por mínimos quadrados. A leitura do resultado é diagnóstica: `α` alto aponta para um recurso serializado (lock, conexão única, seção crítica); `β` alto aponta para comunicação entre workers (invalidação de cache line, coordenação distribuída, coerência de estado replicado).

> **Fonte primária:** Neil J. Gunther, *Guerrilla Capacity Planning* (Springer, 2007), capítulos 4–6.

### 11.3 Quando o p99 não é o SLO certo

Um SLO de p99 significa que 1% das requisições fica fora do limiar. Isso soa aceitável até você compor por sessão:

```
Usuário que faz 10 requisições numa sessão:
  P(nenhuma lenta)         = 0,99¹⁰ ≈ 90,4%
  P(pelo menos uma lenta)  ≈ 9,6%

Usuário que faz 50 requisições (SPA com muitas chamadas):
  P(pelo menos uma lenta)  = 1 − 0,99⁵⁰ ≈ 39,5%
```

Quase 40% das sessões contêm ao menos uma requisição fora do SLO, embora o SLO de p99 esteja formalmente cumprido. Se a unidade de experiência que importa é a sessão e não a requisição, o SLO precisa ser definido sobre o p99 **de sessões**, o que na prática exige medir o p99.9 ou p99.99 por requisição.

> **Armadilha:** o cálculo clássico de error budget — "99,9% de disponibilidade = 8,76 h de indisponibilidade por ano" — é sobre **disponibilidade**, não sobre latência. Os dois orçamentos são separados: um conta tempo indisponível, o outro conta fração de requisições fora do limiar. Um serviço pode ter 100% de disponibilidade e queimar todo o budget de latência. Misturar os dois numa mesma métrica é o erro que faz "o SLO está verde" conviver com "os usuários estão reclamando".

### 11.4 Testar com tráfego de produção

Três técnicas, em ordem crescente de risco:

**Traffic shadowing.** Duplicar o tráfego real para um ambiente paralelo, descartando as respostas. Não afeta usuários e usa a distribuição real de entradas — o que resolve o problema do dataset não representativo (Anti-pattern 5).

```nginx
location / {
    proxy_pass http://production;
    mirror /mirror;
    mirror_request_body on;
}
location /mirror {
    internal;
    proxy_pass http://staging;
}
```

O cuidado essencial é o **efeito colateral**: se o serviço espelhado escreve em banco, envia e-mail ou chama um gateway de pagamento, o shadowing precisa de isolamento total das dependências com estado. Shadowing sem esse isolamento é um incidente aguardando a hora.

**Canary com análise automática.** Direcionar uma fração crescente do tráfego real para a versão nova, comparando SLIs entre as coortes e revertendo automaticamente ao primeiro sinal de divergência estatisticamente significativa. O tempo mínimo em cada estágio é o necessário para acumular amostras suficientes no percentil de interesse: validar um p99 com confiança razoável exige da ordem de 10³ requisições **na coorte canário**, o que a 1% do tráfego pode levar bem mais tempo do que a intuição sugere.

**Replay de tráfego capturado.** Ferramentas como GoReplay capturam e reemitem tráfego real:

```bash
gor --input-raw :8080 --output-http "http://staging:8080|50%"
```

O replay preserva a distribuição de entradas, mas não preserva a **taxa de chegada sob degradação**: se o staging fica lento, o replay tende a acompanhar. É replay em closed-loop, com todas as limitações da Seção 2.3.

### 11.5 Little's Law como sonda em runtime

```java
// L, λ e W são todos observáveis em produção. A inconsistência entre eles
// aponta requisições paradas em algum lugar que a métrica de latência não conta.
long inFlight   = activeRequestsGauge.get();          // L observado
double rate     = requestRateMeter.getOneMinuteRate();// λ (req/s)
double latencyS = latencyTimer.getSnapshot().getMean() / 1_000.0; // W (s)

double expectedInFlight = rate * latencyS;            // L = λ × W

if (expectedInFlight > 0 && inFlight > expectedInFlight * 1.5) {
    log.warn("Requisições em voo além do previsto: observado={} esperado={:.1f}",
             inFlight, expectedInFlight);
    // Interpretação: existem requisições contadas como "em voo" cuja espera
    // NÃO está sendo capturada pelo timer de latência. Candidatos usuais:
    // espera por conexão de pool antes do trecho instrumentado, fila de
    // executor, ou requisições que ainda não completaram e por isso ainda
    // não entraram no timer (viés de censura à direita).
}
```

> **Insight:** a última hipótese merece atenção. Um timer de latência só registra requisições **concluídas**. Durante uma degradação, as requisições mais lentas ainda estão em voo e não entraram na estatística — o mesmo mecanismo da coordinated omission, agora na instrumentação do servidor em vez do gerador. É por isso que `inFlight` é uma métrica de saúde melhor que a latência média durante um incidente em curso: ela enxerga o que ainda não terminou.

---

## 12. Exercícios

### Básico

**1.** Uma aplicação tem throughput de 50 req/s e latência média de 200 ms. (a) Quantas requisições estão em voo, em média? (b) Se você configurar um teste closed-loop com 5 VUs contra este serviço, qual será o throughput gerado, supondo que a latência se mantenha em 200 ms? (c) O que esse valor diz sobre a capacidade do servidor?

**2.** Explique a diferença entre SLI, SLO e SLA, com um exemplo concreto de cada um para uma API REST de e-commerce. Por que o SLO deve ser mais conservador que o SLA?

**3.** Um load test reporta: p50 = 45 ms, p75 = 48 ms, p99 = 51 ms, max = 300 ms, 12.000 requisições em 120 segundos, com `rate` configurado em 100 req/s. Há evidência de coordinated omission? Qual das quatro checagens da Seção 6.3 é decisiva aqui, e por quê?

**4.** Cite três classes de defeito que um soak test de 8 horas encontra e que um load test de 30 minutos não encontra. Para cada uma, diga qual métrica denuncia o problema.

<details>
<summary><strong>Gabarito — Básico</strong></summary>

**1.** (a) `L = λ × W = 50 × 0,2 = 10` requisições em voo.
(b) Em closed-loop com 5 VUs, `L = 5` por construção. Se a latência permanecer em 200 ms, `λ = L/W = 5/0,2 = 25 req/s`.
(c) **Nada.** 25 req/s é o que 5 VUs conseguem extrair, não o que o servidor consegue entregar — o servidor já demonstrou fazer 50 req/s. Um teste closed-loop só mede a capacidade quando os VUs são numerosos o bastante para saturar o servidor; abaixo disso, mede o gerador. Este é o teto `N/μ` da Seção 3.1, visto pelo outro lado.

**2.** SLI é a métrica medida: `p99 da latência de POST /orders na janela de 5 minutos`. SLO é a meta interna sobre ela: `p99 < 200 ms em 99,9% das janelas de 5 minutos do mês`. SLA é o compromisso contratual: `p99 < 500 ms, sob pena de crédito de 10% da fatura mensal`.
O SLO é mais conservador porque precisa haver **espaço entre detectar e violar**: quando o SLO é queimado, a equipe ainda tem margem para reagir antes que o SLA seja atingido. Um SLO igual ao SLA significa que todo alerta já é uma violação contratual.

**3.** Há evidência, e ela é conclusiva: 12.000 requisições em 120 s dão 100 req/s exatos — mas isso é o que o plano *pedia*. O dado decisivo é a **contagem de amostras contra as planejadas** (checagem 1 da Seção 6.3): `100 × 120 = 12.000` planejadas, 12.000 emitidas, déficit zero. Portanto **não** há coordinated omission neste resultado.
A distribuição estreita (`p99/p50 = 1,13`) é a checagem 4, a mais fraca, e aqui produziria um falso positivo: ela é explicada pelo serviço estar operando bem abaixo da saturação, com tempo de serviço uniforme. O `max` de 300 ms, seis vezes o p99, é o comportamento normal de um outlier isolado (uma pausa de GC, por exemplo), não sinal de omissão.
A lição é que só a checagem 1 prova; as outras sugerem.

**4.** Três exemplos, com a métrica que denuncia cada um:
- **Memory leak** — ocupação do heap **após coleta completa** com tendência de crescimento monotônico. A ocupação instantânea não serve: ela oscila com o ciclo do GC.
- **Leak de recurso não-heap** (file descriptors, conexões, threads) — contagem de FDs abertos (`/proc/<pid>/fd`), `hikaricp.connections`, `jvm.threads.live` crescendo sem retorno ao baseline.
- **Degradação dependente de acúmulo de dados** — crescimento de tabela sem expiração, índice fragmentado, cache que ultrapassa o working set. Denuncia-se pela latência p99 do backend crescendo com throughput constante, e é o caso que exige o soak test mais longo, porque a taxa de acúmulo é a variável.
Um quarto exemplo comum: **fragmentação de heap** com coletores não compactantes, que só se manifesta depois de muitos ciclos.
</details>

---

### Intermediário

**5.** Escreva um plano k6 completo, com quatro cenários encadeados (smoke, warm-up, load, stress), para um serviço com SLO de p99 < 300 ms a 200 req/s. Os thresholds devem falhar o teste no CI quando o SLO for violado — **e** quando a execução for inválida. Justifique o valor de `maxVUs` escolhido.

**6.** Um servidor tem `μ = 1000 req/s`. Usando M/M/1, calcule `W_total` e `W_fila` para λ = 500, 700, 900 e 950 req/s. A partir de qual utilização a espera em fila ultrapassa o tempo de serviço? O que muda nessa resposta se o tempo de serviço for determinístico (M/D/1) em vez de exponencial?

**7.** Escreva um script bash que: (a) sobe a aplicação do laboratório com JFR e log de GC; (b) executa um teste de 30 minutos com k6 em open-loop; (c) ao final, extrai do `gc.log` o número total de pausas e o tempo acumulado de stop-the-world; (d) falha com código de saída não-zero se `dropped_iterations > 0` na saída do k6.

**8.** Um serviço processa 100 req/s e cada requisição faz uma query de 30 ms ao banco. O pool tem `maximum-pool-size=5`. (a) Quantas conexões são necessárias por Little's Law? (b) O pool é gargalo? (c) Se a latência do banco subir para 80 ms sob carga, o que muda? (d) Qual seria a assinatura desse problema no histograma de latência do load test?

<details>
<summary><strong>Gabarito — Intermediário</strong></summary>

**5.**

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
    scenarios: {
        smoke:  { executor: 'constant-vus', vus: 1, duration: '1m',
                  startTime: '0s',  tags: { phase: 'smoke' } },
        warmup: { executor: 'ramping-arrival-rate', startRate: 10, timeUnit: '1s',
                  stages: [{ duration: '3m', target: 40 }],
                  preAllocatedVUs: 50, maxVUs: 200,
                  startTime: '1m',  tags: { phase: 'warmup' } },
        load:   { executor: 'constant-arrival-rate', rate: 200, timeUnit: '1s',
                  duration: '30m', preAllocatedVUs: 200, maxVUs: 1200,
                  startTime: '4m',  tags: { phase: 'load' } },
        stress: { executor: 'ramping-arrival-rate', startRate: 200, timeUnit: '1s',
                  stages: [{ duration: '5m', target: 400 },
                           { duration: '5m', target: 600 },
                           { duration: '2m', target: 200 }],
                  preAllocatedVUs: 600, maxVUs: 4000,
                  startTime: '34m', tags: { phase: 'stress' } },
    },
    thresholds: {
        // Gate de SLO — só a fase de load é avaliada:
        'http_req_duration{phase:load}': ['p(99)<300'],
        'http_req_failed{phase:load}':   ['rate<0.001'],
        // Gate de VALIDADE — vale para o teste inteiro:
        'dropped_iterations': ['count==0'],
    },
};

export default function () {
    const res = http.get('http://target:8080/api/resource', { timeout: '60s' });
    check(res, { 'ok': (r) => r.status === 200 });
}
```

Justificativa do `maxVUs` da fase `load`: pela Lei de Little, `VUs = λ × W_pior`. Com `λ = 200 req/s` e assumindo que a pior latência tolerável antes do timeout seja ~6× o SLO (1,8 s), chega-se a `200 × 1,8 = 360`. O valor 1200 dá folga de mais de 3× para picos transitórios — folga barata, porque VUs pré-alocados ociosos custam memória e não CPU. O ponto crítico é que **`maxVUs` subdimensionado reintroduz coordinated omission**, e é por isso que o threshold `dropped_iterations` existe: ele transforma esse erro numa falha visível em vez de num relatório otimista.

Note que o threshold de validade não é filtrado por fase, de propósito: uma omissão na fase de stress também invalida a conclusão sobre o ponto de ruptura.

**6.** Tempo de serviço `1/μ = 1 ms`. `W_total = 1/(μ(1−ρ))`, `W_fila = W_total − 1/μ`.

| λ | ρ | W_total (M/M/1) | W_fila (M/M/1) | W_fila (M/D/1) |
|---|---|---|---|---|
| 500 | 0,50 | 2,00 ms | 1,00 ms | 0,50 ms |
| 700 | 0,70 | 3,33 ms | 2,33 ms | 1,17 ms |
| 900 | 0,90 | 10,00 ms | 9,00 ms | 4,50 ms |
| 950 | 0,95 | 20,00 ms | 19,00 ms | 9,50 ms |

A espera em fila iguala o tempo de serviço exatamente em `ρ = 0,5` no M/M/1 — a partir de metade da capacidade, a fila já domina o crescimento da latência.
No M/D/1, a espera é **metade** da do M/M/1 para a mesma utilização (`W_fila = ρ/(2μ(1−ρ))`), e o cruzamento se dá em `ρ ≈ 0,667`. A leitura prática: a variabilidade do tempo de serviço, não apenas a utilização, determina o quanto de capacidade você precisa deixar ociosa. Reduzir a variância das queries tem o mesmo efeito que comprar mais capacidade.

**7.**

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_LOG=gc.log
JFR=loadtest.jfr
K6_OUT=$(mktemp)

# (a) sobe a aplicação
java -Xms2g -Xmx2g -XX:+AlwaysPreTouch \
     -XX:StartFlightRecording=name=lt,settings=profile,filename="$JFR",dumponexit=true \
     -Xlog:gc*,safepoint:file="$APP_LOG":time,uptime,level,tags \
     -jar app.jar &
APP_PID=$!
trap 'kill "$APP_PID" 2>/dev/null || true' EXIT

# espera o serviço responder, em vez de dormir um valor arbitrário
until curl -sf localhost:8080/actuator/health >/dev/null; do sleep 1; done

# (b) executa o teste
k6 run --duration 30m k6-open-loop.js | tee "$K6_OUT"

# (c) extrai pausas do log unificado. Uma linha real do JDK 25 é:
#   [2026-07-26T10:00:00.123+0000][info][gc] GC(12) Pause Young (Normal) \
#     (G1 Evacuation Pause) 512M->128M(1024M) 12.345ms
# Observe o "512M->128M(1024M)" entre o rótulo e a duração: qualquer regex que
# assuma só letras e parênteses entre "Pause" e o número NÃO casa, retorna vazio,
# e o total sai como 0.0 — que se lê como "não houve pausa nenhuma".
# A duração é sempre o ÚLTIMO campo da linha, e é isso que se ancora:
PAUSES=$(grep -cE "Pause (Young|Full|Remark|Cleanup)" "$APP_LOG" || true)
TOTAL_MS=$(awk '/Pause (Young|Full|Remark|Cleanup)/ {
                    if (match($0, /[0-9]+\.[0-9]+ms$/))
                        s += substr($0, RSTART, RLENGTH - 2)
                }
                END { printf "%.1f", s + 0 }' "$APP_LOG")
echo "Pausas de GC: ${PAUSES}"
echo "Tempo total de STW: ${TOTAL_MS} ms"

# Asserção de sanidade do próprio script: se houve pausas mas o total é zero,
# a extração quebrou. Falhar aqui é infinitamente melhor que reportar 0.0 ms.
if [ "${PAUSES}" -gt 0 ] && [ "${TOTAL_MS}" = "0.0" ]; then
    echo "ERRO: ${PAUSES} pausas encontradas mas duração total zero —" \
         "a extração não casou com o formato do log" >&2
    exit 2
fi

# (d) invalida a execução se o gerador omitiu carga
if grep -qE "dropped_iterations[^0-9]+[1-9]" "$K6_OUT"; then
    echo "ERRO: dropped_iterations > 0 — execução inválida (CO reintroduzida)" >&2
    exit 1
fi
```

Três detalhes separam este script de um que apenas parece funcionar.

**A extração é ancorada no fim da linha.** A duração é sempre o último campo; o rótulo entre `Pause` e o número contém `512M->128M(1024M)`, com dígitos, `>` e `-`. Uma regex que assuma "só letras e parênteses" ali não casa com nada — e o sintoma não é um erro, é um `0.0`.

**O script se autoverifica.** Se `PAUSES > 0` e `TOTAL_MS == 0.0`, a extração quebrou e o script sai com código 2. Sem essa asserção, um relatório de "zero tempo de STW" seria indistinguível de um sistema saudável. Toda coleta que alimenta uma decisão precisa de uma invariante que detecte a própria falha.

**O `until curl` substitui um `sleep` arbitrário.** Esperar por uma condição observável é reprodutível; esperar por um número de segundos é uma aposta sobre a máquina de quem roda.

Rode o script contra um `gc.log` real e confirme que os números não são zero antes de confiar nele — a Seção 5.3 existe exatamente por causa desse modo de falha.

**8.** (a) `λ_db × W_db = 100 × 0,030 = 3` conexões em uso, em média.
(b) Não, em média: 3 < 5. Mas "em média" é insuficiente — com chegadas Poisson, a probabilidade de haver mais de 5 requisições simultâneas em um pool de 5 servidores com `ρ = 3/5 = 0,6` é significativa, e cada ocorrência é uma espera. O pool não é gargalo estrutural, mas contribui para a cauda.
(c) Com `W_db = 80 ms`: `100 × 0,080 = 8` conexões necessárias contra 5 disponíveis. `ρ = 8/5 = 1,6 > 1`: o sistema é **instável**. A fila do pool cresce sem limite e a latência diverge até o `connection-timeout` começar a rejeitar. Este é o mecanismo pelo qual uma degradação moderada do banco (30 → 80 ms, menos de 3×) produz uma indisponibilidade total da aplicação — a não-linearidade está na fila, não no banco.
(d) Histograma **bimodal**: um modo em ~30 ms (requisições que pegaram conexão de imediato) e outro deslocado pela espera do pool. No caso (c), o segundo modo cresce ao longo do teste e engole o primeiro. A assinatura complementar é `hikaricp.connections.pending > 0` com CPU da aplicação baixa. Detalhado no Módulo 1.8.2.
</details>

---

### Avançado

**9.** Implemente um wrapper de HdrHistogram que faça correção de coordinated omission automaticamente, a partir de uma taxa planejada. A API deve ser `record(long startNs, long endNs)`, e o wrapper deve derivar o intervalo esperado da taxa configurada. Escreva um teste que reproduza o cenário da Seção 3.3 (10 congelamentos de 1000 ms em 100 s, a 100 req/s) e verifique que o p99 corrigido fica em torno de 900 ms, enquanto o não corrigido fica em 10 ms.

**10.** Ajuste a USL ao conjunto abaixo. Estime `α` e `β`, determine se o sistema é limitado por contenção ou por coerência, e calcule o throughput máximo teórico e o `N*` em que ele ocorre — usando a fórmula correta da Seção 11.2.

| Threads | Throughput (req/s) |
|---|---|
| 1 | 100 |
| 2 | 190 |
| 4 | 340 |
| 8 | 520 |
| 16 | 600 |
| 32 | 550 |

**11.** Projete um sistema de progressive delivery para um microserviço, usando os conceitos deste módulo. Defina: (a) os estágios de canário; (b) os SLIs comparados em cada estágio e o teste estatístico usado; (c) os critérios automáticos de rollback; (d) o tempo mínimo em cada estágio, justificado pelo número de amostras necessário para avaliar o percentil do SLO com confiança — e não por um valor redondo.

<details>
<summary><strong>Gabarito — Avançado</strong></summary>

**9.**

```java
import org.HdrHistogram.Histogram;
import org.HdrHistogram.SingleWriterRecorder;

/**
 * Registra latências corrigindo coordinated omission a partir da taxa PLANEJADA.
 * O intervalo esperado vem do plano de teste, nunca da latência observada —
 * derivá-lo do que foi medido produz uma correção circular que não corrige nada.
 */
public final class CoAwareRecorder {

    private final SingleWriterRecorder corrected;
    private final SingleWriterRecorder raw;
    private final long expectedIntervalNs;

    public CoAwareRecorder(double plannedRatePerSecond, long maxTrackableNs) {
        if (plannedRatePerSecond <= 0) {
            throw new IllegalArgumentException("taxa planejada deve ser > 0");
        }
        this.expectedIntervalNs = (long) (1_000_000_000L / plannedRatePerSecond);
        this.corrected = new SingleWriterRecorder(maxTrackableNs, 3);
        this.raw       = new SingleWriterRecorder(maxTrackableNs, 3);
    }

    public void record(long startNs, long endNs) {
        long latencyNs = endNs - startNs;
        raw.recordValue(latencyNs);
        corrected.recordValueWithExpectedInterval(latencyNs, expectedIntervalNs);
    }

    public Histogram correctedHistogram() { return corrected.getIntervalHistogram(); }
    public Histogram rawHistogram()       { return raw.getIntervalHistogram(); }
}
```

```java
import org.HdrHistogram.Histogram;
import org.junit.jupiter.api.Test;

import java.util.concurrent.TimeUnit;

import static org.assertj.core.api.Assertions.assertThat;

class CoAwareRecorderTest {

    private static final long MS = 1_000_000L;

    @Test
    void correcaoRevelaACaudaQueOClosedLoopOmite() {
        var rec = new CoAwareRecorder(100.0, TimeUnit.SECONDS.toNanos(60));

        long t = 0;
        // 100 s de teste: a cada 10 s, um congelamento de 1000 ms.
        for (int segundo = 0; segundo < 100; segundo++) {
            if (segundo % 10 == 9) {
                rec.record(t, t + 1000 * MS);   // a requisição que pegou o freeze
                t += 1000 * MS;
            } else {
                for (int i = 0; i < 100; i++) { // 100 req/s a 10 ms cada
                    rec.record(t, t + 10 * MS);
                    t += 10 * MS;
                }
            }
        }

        Histogram raw = rec.rawHistogram();
        Histogram corrected = rec.correctedHistogram();

        // Sem correção: a p99 não enxerga o congelamento.
        assertThat(raw.getValueAtPercentile(99) / MS).isEqualTo(10);
        // Com correção: a p99 reflete a fila que teria se formado.
        assertThat(corrected.getValueAtPercentile(99) / MS).isBetween(850L, 950L);
        // O max é idêntico nos dois — é por isso que ele não denuncia CO.
        assertThat(corrected.getMaxValue()).isEqualTo(raw.getMaxValue());
        // E a assinatura conclusiva: contagem de amostras.
        assertThat(corrected.getTotalCount()).isGreaterThan(raw.getTotalCount());
    }
}
```

A asserção sobre o `max` é a mais didática do teste: ela demonstra que a métrica em que a maioria confia para "verificar a cauda" é exatamente a que não muda.

**10.** Normalizando por `C(1) = 100`, os pontos `(N, C)` são `(1, 1)`, `(2, 1,9)`, `(4, 3,4)`, `(8, 5,2)`, `(16, 6,0)`, `(32, 5,5)`.

**Diagnóstico qualitativo, antes de qualquer ajuste.** O throughput **decresce** entre 16 e 32 threads. Nenhum valor de `α` produz isso: o termo de contenção sozinho satura assintoticamente em `1/α` e nunca reverte — é a Lei de Amdahl. A reversão exige `β > 0`. Logo o sistema é limitado por **coerência**, e a conclusão não depende da qualidade do ajuste numérico.

**Ajuste.** Mínimos quadrados sobre os seis pontos dá `α ≈ 0,06` e `β ≈ 0,003`. Confira contra os dados antes de usar:

| N | C medido | C(N) do modelo | erro |
|---|---|---|---|
| 1 | 1,00 | 1,00 | 0% |
| 2 | 1,90 | 1,88 | −1,1% |
| 4 | 3,40 | 3,29 | −3,2% |
| 8 | 5,20 | 5,04 | −3,1% |
| 16 | 6,00 | 6,11 | +1,8% |
| 32 | 5,50 | 5,48 | −0,4% |

**Pico, com a fórmula correta da Seção 11.2:**

```
N*  = sqrt((1 − α)/β) = sqrt(0,94 / 0,003) = sqrt(313,3) ≈ 17,7 threads
C(17,7) = 17,7 / (1 + 0,06×16,7 + 0,003×17,7×16,7)
        = 17,7 / (1 + 1,002 + 0,887) = 17,7 / 2,889 ≈ 6,13
Throughput máximo ≈ 6,13 × 100 ≈ 613 req/s, em ~18 threads
```

> **Armadilha:** antes de aceitar qualquer ajuste, aplique a verificação de sanidade que o item 26 da Camada 12 existe para cobrir — **o máximo previsto pelo modelo tem de ser maior ou igual ao máximo já observado nos dados**. Um ajuste que devolvesse, digamos, `α ≈ 0,05` e `β ≈ 0,005` erraria `C(32)` em 22% e preveria um pico de 550 req/s, quando o próprio dataset exibe 600 req/s em N = 16. Um máximo teórico abaixo de um ponto medido é impossível por construção, e é a checagem mais barata de todas: um olhar na coluna de dados.

Com a fórmula aproximada `sqrt(1/β)` o resultado seria 18,3 — próximo aqui porque `α` é pequeno, e progressivamente pior à medida que `α` cresce.

**Consequência operacional.** Rodar com 32 threads entrega menos throughput que rodar com 18, consumindo quase o dobro de recursos. Como `β` alto aponta para comunicação entre workers, a investigação vai para false sharing, estrutura compartilhada com invalidação de cache line, ou coordenação — nunca para "adicionar mais threads". Módulo 1.7.2 cobre false sharing concreto.

**11.** Esboço de projeto.

**(a) Estágios.** 1% → 5% → 25% → 50% → 100%, com o critério de promoção sendo estatístico, não temporal. O primeiro estágio é deliberadamente pequeno o bastante para que uma falha total do canário fique dentro do error budget do mês.

**(b) SLIs e teste.** Comparar canário e baseline **na mesma janela** (nunca contra um histórico, que carrega variação de carga e de horário): taxa de erro, p50, p99 e latência de dependências. Para latência, comparar quantis com intervalo de confiança por bootstrap sobre os histogramas HdrHistogram das duas coortes — os percentis não são comparáveis por teste t, porque não são médias e a distribuição é fortemente assimétrica. Para taxa de erro, teste de proporções com correção para comparações múltiplas.

**(c) Rollback automático.** Dispara se qualquer uma ocorrer: taxa de erro do canário significativamente acima do baseline; p99 do canário acima do SLO **ou** significativamente acima do baseline; qualquer sinal de saturação de recurso presente só no canário (pool `pending`, heap após coleta completa em crescimento, fila de executor). O rollback deve ser mais barato que a investigação — na dúvida, reverte.

**(d) Tempo mínimo por estágio.** Derivado do número de amostras, não de um relógio. Para estimar um p99 com erro relativo aceitável, a regra prática é ter ao menos ~100 amostras **acima** do percentil, ou seja, da ordem de 10⁴ requisições na coorte. A 1% de um tráfego de 500 req/s, o canário recebe 5 req/s: `10.000 / 5 = 2.000 s ≈ 33 minutos`. A 5%, cerca de 7 minutos; a 25%, cerca de 80 segundos. O estágio de 1% é, portanto, o mais longo — o oposto da intuição de "começar rápido e ir com calma no fim", e a razão pela qual muitos pipelines de canário promovem com dados insuficientes exatamente no estágio em que a promoção é mais arriscada.

Complemento pelo M/M/1: além do tempo para acumular amostras, é preciso esperar a fila **estabilizar** após a mudança de fração de tráfego. O tempo de acomodação cresce com `1/(1−ρ)`; num sistema a 80% de utilização, medir imediatamente após redirecionar tráfego captura o transiente, não o regime.
</details>

---

## 13. Resumo Executivo

- **Coordinated omission não esconde a latência da resposta lenta — esconde as requisições que deixaram de ser emitidas durante ela.** A assinatura conclusiva é a contagem de amostras: compare requisições emitidas com requisições planejadas. Um déficit é omissão; tudo o mais é indício.
- **Closed-loop tem um teto de latência estrutural igual a `N/μ`.** Com N virtual users contra um servidor de capacidade μ, a latência reportada não pode ultrapassar esse valor, e o throughput reportado satura em μ. Nenhum dos dois números descreve o serviço sob carga real.
- **Open-loop acima da capacidade não tem regime estacionário.** Com `λ > μ`, a fila cresce a `(λ−μ)` por segundo e a latência a `(λ−μ)/μ` segundos por segundo de teste. É a única configuração capaz de caracterizar o comportamento do sistema acima da capacidade — precisamente o cenário de um incidente.
- **M/M/1 dá o joelho da curva: `W_total = 1/(μ(1−ρ))` e `W_fila = W_total − 1/μ`.** A espera em fila iguala o tempo de serviço já em ρ = 0,5, e diverge acima de 0,9. Com tempo de serviço determinístico (M/D/1) a espera cai pela metade — a variância do tempo de serviço é uma alavanca de capacidade tão real quanto o hardware.
- **HdrHistogram preserva a cauda com erro relativo fixo, mas `Histogram` não é thread-safe.** Use `Recorder` ou `SingleWriterRecorder` para coleta concorrente, dimensione `highestTrackableValue` acima do timeout do cliente, e publique sempre a contagem de amostras junto com os percentis.
- **A numeração dos tiers do JIT não é ordem de qualidade.** Tier 0 é o interpreter, Tier 3 é C1 com profiling completo, Tier 1 é C1 sem profiling e Tier 4 é C2. O warm-up depende da taxa de invocações, não do relógio: aqueça por métrica de compilação estabilizada.
- **`-XX:+FlightRecorder` não existe desde o JDK 15** (deprecada no 13, obsoleta no 14, expirada no 15) e faz a JVM abortar no baseline 25. Use `-XX:StartFlightRecording` ou `jcmd JFR.start`. `jcmd VM.native_memory` exige `-XX:NativeMemoryTracking` no startup e nunca reporta instâncias de objetos Java — para isso, `GC.class_histogram` ou heap dump.
- **Pausa de GC e pausa de safepoint não são a mesma coisa.** Registre `-Xlog:gc*,safepoint` e correlacione por timestamp em vez de estimar durações: números fixos de duração de pausa são folclore, porque dependem de coletor, sizing, taxa de alocação e hardware.
- **`p99/p50 > 3` é indício fraco, não prova.** A razão é baixa tanto em testes com coordinated omission quanto em sistemas saudáveis longe da saturação. Use a contagem de amostras e o teste de proporcionalidade N vs. 2N, que são conclusivos.
- **Todo laboratório comparativo precisa de previsão analítica antes da execução.** Se o resultado prometido viola o limite inferior que a mecânica do experimento impõe, o experimento está errado — e a única forma de descobrir isso é ter calculado o limite antes.

---

## 14. Próximo Módulo

**Módulo 1.8.2 — Connection Pools e Performance de Banco de Dados**

O laboratório deste módulo produziu uma fila de propósito, limitando o número de workers do container. Em serviços reais, o recurso que forma fila primeiro raramente é o thread pool do container: é o pool de conexões de banco. O próximo módulo mergulha nessa fronteira.

A progressão é direta:

- Load testing (1.8.1) **encontra** o gargalo: histograma bimodal, `pending` fora de zero, CPU baixa com latência alta.
- Connection pools & DB (1.8.2) **explica e resolve**: o modelo M/M/c da fila do pool, o `ConcurrentBag` do HikariCP, dimensionamento por Little's Law, e os dois erros de código que saturam qualquer pool bem dimensionado — N+1 queries e I/O externo dentro de transação.

Você aprenderá o modelo M/M/c aplicado ao pool (a generalização natural do M/M/1 da Seção 3.2), a mecânica interna do HikariCP, por que `@Transactional` em torno de uma chamada HTTP limita o throughput a `pool_size / latência_da_chamada`, e como diagnosticar tudo isso com `pg_stat_statements`, `pg_stat_activity` e as métricas do Micrometer.

### Leitura adicional canônica

- **Gil Tene — [*How NOT to Measure Latency*](https://www.infoq.com/presentations/latency-pitfalls/)** ([slides](https://videog.infoq.com/downloads/pdfdownloads/presentations/QConSF2015-GilTene-HowNOTtomeasureLatency.pdf)). A fonte do conceito de coordinated omission e da crítica ao uso de médias em latência. Assista antes de escrever o próximo plano de teste.
- **[HdrHistogram](https://github.com/HdrHistogram/HdrHistogram)** — o README e o JavaDoc de `Recorder` e `recordValueWithExpectedInterval`. É a implementação de referência da correção de CO, e o código é curto o bastante para ser lido.
- **[wrk2](https://github.com/giltene/wrk2)** — gerador de taxa constante com correção de CO embutida. Útil como medição de referência independente do seu gerador principal.
- **[Grafana k6 — Running large tests](https://grafana.com/docs/k6/latest/testing-guides/running-large-tests/)** e **[Arrival-rate executors](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/)**. A documentação do custo real por VU e da diferença entre os executores; base para dimensionar o gerador.
- **[Gatling — What's new in 3.12](https://docs.gatling.io/release-notes/gatling/whats-new/3.12/)** — inclui a remoção do Akka, relevante para qualquer material anterior a 2024 sobre a arquitetura do Gatling.
- **Neil J. Gunther — *Guerrilla Capacity Planning* (Springer, 2007)**. Derivação e ajuste da Universal Scalability Law, incluindo a interpretação diagnóstica de `α` e `β`.
- **Brendan Gregg — *Systems Performance*, 2ª ed. (Addison-Wesley, 2020)**, capítulo 12 (Benchmarking). A taxonomia de erros de benchmark e o "anti-método" — leitura de cabeceira antes de publicar qualquer número.
- **[JDK-8225312](https://bugs.openjdk.org/browse/JDK-8225312)** — a deprecação de `-XX:FlightRecorder`, como exemplo de por que conferir o status de uma flag contra o bug tracker é mais confiável que contra tutoriais.

---

## Changelog do módulo

Reescrita completa aplicando os 31 achados da auditoria de 2026-07-26 (`MODO = Auditar`, `JDK_BASELINE = 25`).

| # | Mudança | Por quê | Sev. original |
|---|---|---|---|
| 1 | Removida a flag `-XX:+FlightRecorder`; substituída por `-XX:StartFlightRecording`. Acrescentada `-XX:NativeMemoryTracking=summary` como pré-condição declarada de `jcmd VM.native_memory` | A flag expirou no JDK 15 e faz a JVM abortar no baseline. O comando de NMT sem a flag responde "not enabled" — falha silenciosa | 🔴 |
| 2 | §4.2 reescrita com os tiers corretos (0 = interpreter, 3 = C1 com profiling, 1 = C1 sem profiling, 4 = C2), com tabela e armadilha explícita | O texto anterior chamava o interpreter de "Tier 1" — erro de camada | 🔴 |
| 3 | §4.1 refeita: custo de VU do k6 corrigido para 1–5 MB (doc oficial), Gatling atualizado para 3.12 (sem Akka), tabela com versões declaradas | Erro de ~3 ordens de grandeza que invalidava o dimensionamento do gerador | 🔴 / 🟡 |
| 4 | §3.2 refeita: `W_total` e `W_fila` separados, tabela com quatro utilizações, nota sobre M/D/1 | O texto anterior calculava o total, rotulava como fila e somava o serviço de novo | 🔴 |
| 5 | §3.3 substituída por uma derivação conferível (10 congelamentos, 100 s, tabela de percentis com 90× de diferença na p99) | A "prova" anterior chegava ao mesmo p99 nos dois modelos e não provava nada | 🔴 |
| 6 | §4.4 substituída: sem números de duração de pausa; procedimento de correlação com `-Xlog:gc*,safepoint`, defaults conferíveis via `PrintFlagsFinal`, distinção GC × safepoint | Durações inventadas apresentadas como cronograma factual | 🔴 |
| 7 | §7 reconstruída do zero: serviço de capacidade fixada (2 threads × 100 ms = 20 req/s), projeto Maven completo, `application.yaml`, `Dockerfile`, dois scripts k6, **previsão analítica antes da execução** e quatro critérios de sucesso mensuráveis | A comparação anterior era aritmeticamente impossível (p99 de 58 ms com 2% de respostas de 520 ms) e o lab não era executável nem verificável | 🔴 |
| 8 | Casos de §1 e §8 rotulados como compostos; §8 reestruturada em sintoma → hipótese → medição → causa raiz → solução → lição; `VM.native_memory` trocado por `GC.class_histogram` + heap dump | Protocolo de Veracidade (Camada 8, regra 3) e comando que não produz a saída prometida | 🔴 / 🟡 |
| 9 | §1 reescrita com a explicação correta do que a CO esconde, e o teto estrutural `N/μ` introduzido já aqui | O módulo inteiro dependia de uma noção de CO que estava na camada errada | 🔴 |
| 10 | §3.4 corrigida: tabela de thread-safety do HdrHistogram, footprint descrito parametricamente, `getEstimatedFootprintInBytes()` | `Histogram` não é thread-safe; o "185 KB" não tinha fonte nem parâmetros | 🟡 |
| 11 | §5.2 reescrita: teto de 60 s em vez de 3,6 s mal rotulado, `getTotalCount()` promovido a métrica de primeira classe | `3_600_000_000L` ns são 3,6 s, e valores acima do teto lançam exceção sob carga | 🟡 |
| 12 | §4.3 reduzida à assinatura observável, com a mecânica remetida ao 1.8.2 e marcada como referência futura não-substantiva | Fórmula sem sentido dimensional + dependência de módulo posterior (espiral) | 🟡 |
| 13 | Callouts da Camada 9 aplicados ao módulo inteiro (`Armadilha`, `Insight`, `Medido`, `Fonte primária`, `Específico de versão`) | Ausência total de callouts | 🟡 |
| 14 | Baseline declarado no cabeçalho; toda flag com default e versão; comando `PrintFlagsFinal` incluído | Camada 8, regra 5 | 🟡 |
| 15 | Gabaritos acrescentados em `<details>` para os 11 exercícios, com a conta desenvolvida nos numéricos | Camada 6, §12 | 🟡 |
| 16 | §14 ganhou "Leitura adicional canônica" com 8 fontes primárias e URLs estáveis | O módulo não citava nenhuma fonte | 🟡 |
| 17 | §11.2: `N* = sqrt((1−α)/β)`, com comparação numérica contra a aproximação incorreta | A forma `sqrt(1/β)` só vale para α = 0 | 🟡 |
| 18 | §11.3: separação explícita entre error budget de disponibilidade e de latência | Os dois estavam misturados na mesma métrica | 🟢 |
| 19 | Pré-requisitos ajustados (acrescentado 1.3.2) | O texto dependia de leitura de GC log não declarada | 🟡 |
| 20 | §6.3 reordenada por força da evidência; regra "p99/p50 > 3" rebaixada a indício fraco, com qualificador | Regra universal sem qualificador produzia falso positivo em sistemas saudáveis | 🟢 |
| 21 | §9 acrescido do anti-pattern 6 (execução única tratada como medida); §6.2 acrescida do critério de parada por variância | Ausência de tratamento de reprodutibilidade | 🟢 |
| 22 | §11 renomeada para "Deep Dive"; blocos de pseudo-texto convertidos em prosa e tabelas; linguagem declarada em todas as cercas | Camada 9 e Anexo A | 🟢 |

### Segunda rodada — achados da auditoria da própria reescrita

A reescrita acima foi submetida ao mesmo protocolo da Camada 12. Nove achados novos, todos nos passes 3 e 5; a espinha conceitual (seções 2–4) passou sem achados. Correções aplicadas:

| # | Mudança | Por quê | Sev. original |
|---|---|---|---|
| 23 | §8, Caso 2: substituído `grep -E "Pause Full\|Pause Young.*Concurrent End"` por extração da ocupação pós-coleta ancorada no formato real (`512M->128M(1024M)`), com alternativa via `-Xlog:gc+heap=info` | **Item 27.** `Concurrent End` não existe no log unificado; o `grep` retornava vazio e a ausência de saída se lia como "não houve coleta completa" | 🔴 |
| 24 | §12, gabarito 7: regex de duração substituída por `awk` ancorado no fim da linha, mais **asserção de sanidade** que aborta se há pausas mas o total é zero | **Item 27, no gabarito que ensina a evitá-lo.** O padrão `Pause [A-Za-z ()]+ [0-9]+\.[0-9]+ms` não casa porque `512M->128M(1024M)` fica no meio; `TOTAL_MS` saía `0.0` | 🔴 |
| 25 | §12, gabarito 10: ajuste da USL refeito para `α ≈ 0,06`, `β ≈ 0,003` (erro ≤ 3,2% em todos os pontos), `N* ≈ 17,7`, `C_max ≈ 613 req/s`; acrescentada tabela de resíduos e a verificação "máximo previsto ≥ máximo observado" | **Item 26.** O ajuste anterior errava `C(32)` em 22% e previa pico de 550 req/s com 600 req/s já medidos em N=16 — impossível por construção | 🔴 |
| 26 | §7: Spring Boot 3.4.1 → 4.0.0 (com 3.5.5+ como alternativa), ambas com suporte declarado a Java 25 | A linha 3.4 declara suporte só até Java 23; contradizia o `AMBIENTE_LAB` | 🟡 |
| 27 | §7, `Dockerfile`: imagem `maven:3.9-eclipse-temurin-25` com `dependency:go-offline`, sem `apt-get` em build e sem fallback `\|\|` | O `./mvnw` não era copiado para a imagem: a primeira branch falhava sempre e o `\|\|` mascarava isso, deixando o build dependente de `apt-get` sem versão fixada | 🟡 |
| 28 | §7: acrescentados `--out json=open-loop.json` e pipeline `jq`+`awk` de regressão linear; critério 3 agora tem instrumento e contagem esperada de amostras | O critério central do lab não era mensurável com os comandos fornecidos — o resumo do k6 não expõe série temporal | 🟡 |
| 29 | §7, bloco "Ambiente": callout declarando a violação deliberada do anti-pattern 3 (gerador no mesmo host), por que ela é tolerável aqui, e como isolar com `--cpuset-cpus`/`taskset` | O lab contrariava a regra do próprio módulo sem declarar a limitação, que é o que o anti-pattern 3 exige quando ela é inevitável | 🟡 |
| 30 | §3.3: corte de percentil corrigido de 9.001 para 9.010, com a contagem explícita das 990 amostras acima de 10 ms | A rampa termina em 10 ms e essas amostras se fundem com as nominais; o resultado (900 ms) não mudava, mas o passo intermediário não fechava | 🟢 |
| 31 | Cabeçalho: extensão reclassificada como `longo`, com sugestão de leitura em duas partes | Camada 0 e Camada 11: o projeto do lab e os gabaritos passaram da faixa `médio` | 🟢 |
