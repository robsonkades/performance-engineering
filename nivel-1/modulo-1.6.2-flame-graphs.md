# Módulo 1.6.2 — Flame Graphs: Leitura e Interpretação

> **Pré-requisitos:** [Módulo 1.1.1 (Metodologia — Lei de Amdahl, §3)](modulo-1.1.1-metodologia-performance-engineering.md), [Módulo 1.1.2 (Estatística)](modulo-1.1.2-estatistica-para-performance.md), [Módulo 1.6.1 (JFR e async-profiler)](modulo-1.6.1-jfr-async-profiler-intro.md)
> **Tempo estimado:** 3–4 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS · async-profiler 4.x · FlameGraph (scripts de Brendan Gregg)

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Você rodou o async-profiler por 60 segundos e tem dezenas de milhares de stack traces agregados. O perfil textual ordena os métodos por tempo próprio e responde *qual* método consome CPU. Ele não responde as três perguntas seguintes, que são as que decidem o fix:

- **Quem** chama esse método?
- Ele é caro por natureza, ou é barato e chamado de forma absurda?
- Existe **um** caminho quente ou dez caminhos mornos que somam o mesmo?

Uma tabela flat perde a estrutura de chamada, e a estrutura de chamada é onde mora a causa. `HashMap.get` no topo de uma tabela não é acionável: você não vai otimizar `HashMap`. Saber que 40% dele vem de um único laço em `PricingService.apply` é imediatamente acionável.

Flame graphs, criados por Brendan Gregg em 2011 na Joyent durante uma investigação de CPU no MySQL ([brendangregg.com/flamegraphs.html](https://www.brendangregg.com/flamegraphs.html)), resolvem isso preservando a call stack inteira numa única imagem em que o gargalo é, literalmente, o retângulo mais largo.

### Por que isso importa

Flame graph é a língua franca de performance engineering: qualquer profiler moderno gera um, e o formato intermediário (*collapsed stacks*) é interoperável entre ferramentas de linguagens diferentes. Saber lê-los bem é a diferença entre:

- encontrar o gargalo real e otimizar o que parece lento;
- diagnosticar em minutos e debater por horas;
- detectar a regressão do PR de ontem e descobri-la três releases depois.

> **Armadilha:** flame graph é fácil de olhar e difícil de ler. A maioria dos erros de interpretação — largura confundida com custo próprio, eixo X lido como cronologia, frames de infraestrutura descartados como "não é meu código" — produz conclusões confiantes e erradas. Este módulo é sobre esses erros.

### Impacto real em produção

**Tabela 1.6.2-1 — Situação × tipo de flame graph que a resolve**

| Situação | Tipo | O que a imagem mostra |
|---|---|---|
| CPU alta inexplicável | CPU | frame largo no topo = callsite que queima ciclos |
| Latência alta com CPU baixa | wall-clock / off-CPU | onde as threads estão paradas, e esperando o quê |
| GC frequente | alocação | o callsite que gera os bytes |
| Regressão após deploy | differential | o que cresceu entre as duas versões |
| Contenção | lock | qual monitor/lock e quem o adquire |
| Arquitetura desconhecida | wall-clock de um endpoint | a divisão real entre CPU e I/O no caminho da requisição |

### Sintomas de falta de habilidade em flame graphs

- Otimizar métodos que aparecem no topo da tabela flat, sem olhar quem os chama.
- Concluir "não há gargalo" a partir de um perfil de CPU em serviço I/O-bound.
- Não comparar perfis entre versões, e descobrir regressões pelo suporte.
- Tratar diferenças de largura dentro do ruído estatístico como se fossem sinal.

---

## 2. Fundamentos Conceituais

### O modelo mental: um flame graph é um histograma de caminhos

Um flame graph **não** é uma timeline, não é um call tree de execução e não mostra ordem. É um histograma: o profiler coletou `n` amostras, cada amostra é um caminho da raiz até a folha, e caminhos idênticos foram somados. Tudo o que a imagem afirma é *"em que fração das amostras este caminho estava ativo"*.

Dessa definição decorre tudo o que importa:

- **Eixo X não é tempo.** É a soma acumulada de amostras, ordenada alfabeticamente dentro de cada pai, para que a imagem seja estável entre execuções e comparável.
- **Eixo Y é profundidade de pilha**, não hierarquia de importância.
- **Largura de um frame inclui seus filhos.** Um frame largo pode não custar nada por si.
- **Vale a estatística de amostragem.** As regras de contagem mínima do [Módulo 1.6.1, §3](modulo-1.6.1-jfr-async-profiler-intro.md) valem integralmente aqui; a imagem não as suspende.

### Definições fundamentais

**Flame graph.** Representação hierárquica de stack traces agregados; cada frame é um retângulo cuja largura é proporcional ao número de amostras em que ele apareceu, empilhado sobre seu chamador.

**Collapsed stack.** Formato textual intermediário: uma linha por caminho único, frames separados por `;`, contagem ao final. É o formato de interoperabilidade — `metodoA;metodoB;metodoC 47`.

**Largura própria (`W_próprio`).** Fração do tempo gasta **diretamente** num frame: `W(A) − Σ W(filhos de A)`. É o que faz de um frame um hotspot.

**Platô.** Frame largo com `W_próprio` alto — os filhos não explicam sua largura. Hotspot real.

**Torre.** Pilha profunda de frames estreitos, tipicamente de framework. O trabalho útil está em algum frame no topo; a torre é overhead de indireção.

**Differential flame graph.** Comparação visual de dois perfis: o que cresceu aparece numa cor, o que encolheu em outra.

**Off-CPU flame graph.** Perfil restrito às threads que **não** estavam executando — mostra onde o tempo de parede se perde fora da CPU.

**Ícicle graph.** O mesmo gráfico invertido (raiz no topo). Comum em ferramentas de JFR; a leitura é idêntica, só a gravidade muda.

### Terminologia técnica

**Tabela 1.6.2-2 — Elementos do gráfico**

| Termo | Significado |
|---|---|
| Eixo X | amostras acumuladas, ordem **alfabética** por pai — nunca cronológica |
| Eixo Y | profundidade da call stack |
| Largura | proporção de amostras do frame **e de seus descendentes** |
| Folha (leaf) | frame no topo de um caminho — onde a thread estava naquele instante |
| Raiz (root) | base do caminho: `all`, ou o nome da thread quando se usa `-t` |
| `[unknown_Java]` | `AsyncGetCallTrace` não conseguiu caminhar a pilha naquele instante |
| `[stub]` | stub gerado do HotSpot (arraycopy, barreiras de GC) |
| `vtable stub` / `itable stub` | chamada virtual megamórfica não inlinada |
| Collapsed format | `frame1;frame2;frame3 N`, onde `N` = amostras |

### Cor: no async-profiler ela significa alguma coisa

**Tabela 1.6.2-3 — Semântica de cor**

| Ferramenta / paleta | O que a cor codifica |
|---|---|
| async-profiler (HTML default) | **tipo de frame**: Java, código C++ da JVM, nativo de usuário, kernel, inlinado |
| `flamegraph.pl` sem opções | hash do nome da função — sem semântica |
| `flamegraph.pl --colors java\|mem\|io\|hot` | paleta escolhida na linha de comando |
| Modo differential | direção da mudança (cresceu / encolheu) |

> **Armadilha:** a frase "cores em flame graph são arbitrárias" circula muito e é falsa para o async-profiler, que é a ferramenta usada neste curso. Uma faixa larga de cor de JVM significa tempo dentro do runtime, não no seu código — informação de primeira ordem. **Leia a legenda antes de interpretar cor**, porque ela muda entre ferramenta e paleta.

### Tipos de flame graph

**Tabela 1.6.2-4 — Qual gráfico responde qual pergunta**

| Tipo | Evento amostrado | Pergunta que responde | Comando (async-profiler 4.x) |
|---|---|---|---|
| **CPU** | thread executando | onde queimo ciclos? | `asprof -e cpu -f cpu.html <pid>` |
| **Wall-clock** | todas as threads | para onde vai o tempo de parede? | `asprof -e wall -t -f wall.html <pid>` |
| **Off-CPU** | threads fora da CPU | onde as threads esperam? | `-e wall -t -o jfr` + `jfrconv -s sleeping` |
| **Alocação** | callbacks de TLAB | qual callsite gera os bytes? | `asprof -e alloc --alloc 512k -f alloc.html <pid>` |
| **Lock** | contenção de monitor / `j.u.c.` | qual lock, adquirido por quem? | `asprof -e lock --lock 1ms -f lock.html <pid>` |
| **Memória nativa** | `malloc`/`free` (4.x) | quem aloca off-heap? | `asprof -e nativemem -f nat.html <pid>` |
| **Cache miss** | contadores de hardware | onde a localidade quebra? | `asprof -e cache-misses -f cache.html <pid>` |

---

## 3. Base Teórica

### De amostras a retângulos

```mermaid
flowchart TD
    A["1. COLETA<br/>a cada intervalo: 'onde está cada thread?'"] --> B["2. AGREGAÇÃO<br/>caminhos idênticos somados"]
    B --> C["3. COLLAPSED<br/>main;processOrder;readValue;parse 2<br/>main;processOrder;serialize;toJSON 1"]
    C --> D["4. RENDER<br/>y = profundidade · x = acumulado no nível<br/>largura = contagem · ordem alfabética por pai"]
```

A ordenação alfabética é uma escolha de design, não um detalhe: ela garante que dois perfis do mesmo programa produzam imagens comparáveis frame a frame. É também a origem do erro de leitura mais comum — supor que a posição horizontal indica ordem de execução.

### A álgebra da largura

Para um frame `A` com filhos `B₁…Bₙ`:

```
W(A) = Σ W(Bᵢ) + W_próprio(A)

W_próprio(A) = W(A) − Σ W(Bᵢ)   ← o tempo gasto DENTRO de A
```

**Exemplo.** `processOrder()` ocupa 70%; seus filhos `readValue()` (45%) e `serialize()` (20%) somam 65%. Logo `W_próprio(processOrder) = 5%` — o método em si quase não faz nada, apenas orquestra. Otimizar o corpo de `processOrder` tem teto de 5%.

> **Insight:** esta é a distinção que separa quem lê flame graph de quem olha flame graph. **Largura é responsabilidade; `W_próprio` é culpa.** O frame mais largo do gráfico é quase sempre `main` — e `main` nunca é o gargalo. Procure o frame mais largo com `W_próprio` alto: visualmente, um platô com pouca coisa em cima.

### Amdahl aplicado ao frame

```
Speedup = 1 / (1 − p + p/s)

p = largura do frame (fração do tempo)
s = fator de aceleração do próprio frame
```

**Tabela 1.6.2-5 — Ganho por largura de frame (eliminação total, s → ∞)**

| Largura `p` | Speedup | **Redução de tempo** | Vale o esforço? |
|---|---|---|---|
| 60% | 2,50× | 60% | sim, prioridade máxima |
| 45% | 1,82× | 45% | sim |
| 20% | 1,25× | 20% | provavelmente |
| 10% | 1,11× | 10% | depende do gap do SLO |
| 5% | 1,05× | 5% | raramente |
| 2% | 1,02× | 2% | não |

> **Armadilha:** "1,82× de speedup" e "82% mais rápido" são a mesma frase para muita gente, e a segunda é enganosa. 1,82× de speedup é **45% de redução** no tempo. Se o SLO é expresso em latência — e ele é —, converta sempre para redução de tempo antes de prometer qualquer coisa. Esta é a formulação usada no [Módulo 1.1.1, §3](modulo-1.1.1-metodologia-performance-engineering.md).

**Regra operacional:** ataque o maior primeiro. Um frame abaixo de 5% não justifica esforço enquanto houver frames maiores — e mesmo depois, verifique se o ganho fecha o gap do SLO antes de investir.

### Quantas amostras o frame precisa ter

Um flame graph desenha frames de qualquer largura com a mesma nitidez, o que é visualmente honesto e estatisticamente traiçoeiro. Vale a mesma aritmética da [Tabela 1.6.1-5](modulo-1.6.1-jfr-async-profiler-intro.md):

```
SE(p̂) = √( p̂ (1 − p̂) / n )      Erro relativo = SE(p̂) / p̂
```

**Tabela 1.6.2-6 — Confiabilidade por largura (n = 6.000 amostras)**

| Largura | Amostras | SE absoluto | **Erro relativo** | Leitura |
|---|---|---|---|---|
| 50% | 3.000 | 0,65% | **1,3%** | comparável com outro frame |
| 10% | 600 | 0,39% | **3,9%** | comparável |
| 1% | 60 | 0,13% | **13%** | só ordem de grandeza |
| 0,1% | 6 | 0,04% | **41%** | ruído — ignorar |

> **Armadilha:** o erro **absoluto** encolhe conforme o frame fica mais estreito, o que produz a ilusão de precisão crescente. O que decide é o erro **relativo**, que explode. Passe o mouse no frame e leia a contagem de amostras antes de afirmar qualquer coisa sobre ele — e desconfie especialmente de comparações entre dois frames estreitos de larguras próximas: quase sempre é ruído.

---

## 4. Funcionamento na JVM

### Padrões visuais recorrentes

**Padrão 1 — Torre de framework.**

```
                              ┌──────────┐
                              │ create() │   ← negócio: 3%
                       ┌──────┴──────────┴──────┐
                       │  CglibAopProxy.intercept│
                  ┌────┴─────────────────────────┴────┐
                  │      ReflectiveMethodInvocation    │
             ┌────┴────────────────────────────────────┴────┐
             │           TransactionInterceptor             │
        ┌────┴──────────────────────────────────────────────┴────┐
        │                 DispatcherServlet.doDispatch            │
        └─────────────────────────────────────────────────────────┘
```

Pilha profunda com trabalho útil minúsculo no topo. Causas típicas: proxies dinâmicos, cadeias de interceptors, `@Transactional`/`@Async`, reflexão. Antes de culpar o framework, confira a largura: uma torre de 3% é o preço normal da abstração; uma de 35% significa que a cadeia está sendo percorrida vezes demais — geralmente por chamada em laço de um método proxiado, quando uma chamada em lote resolveria.

**Padrão 2 — Platô de biblioteca.**

```
┌───────────────────────────────────────────────┐
│      ObjectMapper.writeValueAsString  (60%)   │  ← platô: W_próprio alto
├──────────────────────┬────────────────────────┤
│  BeanSerializer      │   MapSerializer        │
└──────────────────────┴────────────────────────┘
```

Uma biblioteca dominando. As perguntas, nesta ordem: a instância está sendo reusada, ou construída por chamada? O volume serializado é necessário? O formato é adequado? Trocar de biblioteca é a última hipótese, não a primeira.

**Padrão 3 — Explosão lateral (megamorfismo).**

```
┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
│A │B │C │D │E │F │G │H │I │J │K │L │  ← muitos filhos estreitos
└──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
              processItem()
```

Muitos filhos estreitos sob o mesmo pai, frequentemente acompanhados de `vtable stub`/`itable stub`. O callsite é megamórfico e o JIT não consegue inliná-lo ([Módulo 1.4.2](modulo-1.4.2-inlining-escape-analysis.md)). `asprof -F vtable` exibe o alvo real da chamada como frame extra, o que torna o padrão diagnosticável em vez de apenas visível.

**Padrão 4 — Onde o GC realmente aparece.** Threads de GC não têm frames Java. Num perfil de CPU do async-profiler elas aparecem como frames nativos (e, sem `--cstack`, como blocos sem nome). O custo de GC se manifesta de três formas distintas, e nenhuma delas é uma pilha Java bonita:

- **Wall-clock por thread (`-t`):** janelas em que as threads de aplicação simplesmente somem — é a assinatura da pausa.
- **CPU com stack nativa (`--cstack vm` ou `vmx`):** frames do coletor ganham nome.
- **JFR:** `jdk.GarbageCollection` e `-Xlog:gc*`, correlacionados por timestamp ([Módulo 1.3.2](modulo-1.3.2-lendo-gc-logs.md)).

> **Insight:** o flame graph de alocação é o instrumento certo para custo de GC, não o de CPU. Ele mostra **quem causou**, e a causa está no seu código; o de CPU mostraria, na melhor das hipóteses, **quem pagou** — threads de GC, que você não controla.

### Como o inlining muda o gráfico

Quando o C2 inlina um método, ele deixa de existir como frame separado no código compilado, e o tempo dele passa a ser creditado ao chamador:

```
Sem inlining                  Com inlining do C2
┌────────────────────┐        ┌────────────────────────────┐
│ validate()         │        │ processOrder()             │
├────────────────────┤        │ (validate e compute        │
│ compute()          │        │  foram absorvidos)         │
├────────────────────┤        └────────────────────────────┘
│ processOrder()     │
└────────────────────┘
```

Duas consequências práticas:

1. **Um frame que some após upgrade de JDK não ficou mais rápido.** Ele pode ter sido inlinado. A única verificação válida é throughput e latência, não a topografia do gráfico.
2. **`W_próprio` de um frame inclui tudo o que foi inlinado nele.** Um `processOrder` com `W_próprio` de 40% pode ser meia dúzia de métodos absorvidos, e a leitura ingênua ("o corpo de `processOrder` é o hotspot") manda você olhar o arquivo errado.

> **Armadilha:** `--cstack dwarf` **não** serve para "desfazer o inlining". `--cstack` só controla como caminhar a stack **nativa** (C/C++). Frames Java inlinados já aparecem no gráfico quando o profiler consegue recuperá-los dos metadados do método compilado; o que some é o que o C2 absorveu no código nativo. Para investigar decisões de inlining, os instrumentos são `-XX:+PrintInlining` e o JITWatch ([Módulo 1.4.2](modulo-1.4.2-inlining-escape-analysis.md)).

### Viés de safepoint: o que ainda vale no JDK 25

Este é o ponto do módulo que mais material desatualizado erra, porque a resposta mudou no baseline.

**Tabela 1.6.2-7 — Confiabilidade do perfil de CPU por versão**

| Ambiente | Mecanismo | Viés de safepoint | Como ler |
|---|---|---|---|
| JFR, JDK ≤ 24 | sampler externo suspende a thread e caminha a pilha | **presente**, e máximo no código mais otimizado | subamostra loops fechados; confirme com async-profiler |
| JFR, JDK 25 (`jdk.ExecutionSample`) | [JEP 518](https://openjdk.org/jeps/518): PC+SP enfileirados, stack reconstruída no safepoint **com ajuste de viés** | minimizado por construção | confiável para a maioria dos casos |
| JFR, JDK 25 (`jdk.CPUTimeSample`) | [JEP 509](https://openjdk.org/jeps/509): CPU timer + `SIGPROF` | não se aplica | **experimental, Linux, desligado por default** |
| async-profiler (`cpu`/`ctimer`) | sinal + `AsyncGetCallTrace` | não se aplica | referência independente |

> **Específico de versão:** a recomendação "para loops CPU-bound, não confie no JFR" era correta até o JDK 24 e precisa de qualificador no 25. O que continua valendo, e não depende de versão, é o método: **quando duas ferramentas discordam materialmente sobre a mesma execução, a divergência é o dado** — ela aponta para a limitação de uma das duas, e descobrir qual é parte do diagnóstico.

---

## 5. Ferramentas e Instrumentação

### Gerando cada tipo

```bash
# ── CPU ───────────────────────────────────────────────────────
asprof -e cpu -d 60 -f cpu.html <pid>
# Em container sem perf_events: -e ctimer (sem stacks de kernel)

# ── Wall-clock ────────────────────────────────────────────────
asprof -e wall -t -d 60 -f wall.html <pid>
# -t é praticamente obrigatório: sem separar por thread, o perfil mistura
#    pools que fazem coisas diferentes e a imagem vira média sem sentido.

# ── On-CPU e off-CPU a partir de UMA coleta ───────────────────
asprof -e cpu --wall 100ms -d 60 -o jfr -f prof.jfr <pid>
jfrconv -o flamegraph -s runnable prof.jfr oncpu.html    # threads executando
jfrconv -o flamegraph -s sleeping prof.jfr offcpu.html   # threads fora da CPU
# -s/--state aceita: runnable, sleeping, default (abreviável: -s r)

# ── Alocação ──────────────────────────────────────────────────
asprof -e alloc --alloc 512k -d 60 -f alloc.html <pid>

# ── Lock ──────────────────────────────────────────────────────
asprof -e lock --lock 1ms -d 60 -f lock.html <pid>

# ── Collapsed, para differential e ferramentas externas ───────
asprof -e cpu -d 60 -o collapsed -f cpu.collapsed <pid>
```

> **Armadilha:** não existe uma flag que colete "apenas threads bloqueadas". O modo wall amostra **todas** as threads independentemente do estado, por definição; a separação é feita **na conversão**, com `jfrconv -s`. A única opção de recorte na coleta é `--filter`, que seleciona por **id de thread** (`--filter 120-127,132`), não por estado.

### A partir de um arquivo JFR

Duas trilhas independentes — inspeção em terminal e visualização gráfica:

```bash
# ── Terminal (nenhuma GUI necessária; é o que existe no servidor) ──
jfr summary recording.jfr                      # SEMPRE primeiro: o evento tem contagem > 0?
jfr view hot-methods recording.jfr             # top métodos por amostras
jfr view contention-by-site recording.jfr      # contenção agregada por callsite
jfr print --events jdk.ExecutionSample --stack-depth 64 recording.jfr | less

# ── Flame graph a partir do JFR ────────────────────────────────
jfrconv -o flamegraph recording.jfr cpu.html
# equivalente com o conversor standalone:
java -jar jfr-converter.jar jfr2flame recording.jfr cpu.html

# Opções úteis do jfrconv:
#   -s runnable|sleeping   filtra estado da thread
#   -t                     separa por thread
#   --from/--to            recorta uma janela temporal (isola o pico!)
#   --total                acumula tempo/bytes em vez de contar amostras
#   --lines --bci          mostra número de linha / índice de bytecode
#   --simple --norm        nomes curtos; normaliza lambdas e hidden classes
#   --minwidth PERCENT     descarta frames abaixo do limiar
jfrconv -o flamegraph --from 14:22:10 --to 14:22:40 -t recording.jfr pico.html
```

> **Insight:** `--from/--to` é a opção que transforma flame graph em ferramenta de incidente. Um perfil de 2 horas dilui um pico de 30 segundos até a invisibilidade; recortar a janela do incidente faz o gargalo emergir. É o antídoto para "o flame graph não mostrou nada".

### Ferramentas de visualização

**Tabela 1.6.2-8 — Onde abrir cada coisa**

| Ferramenta | O que é | Prós | Limitações |
|---|---|---|---|
| HTML do async-profiler / `jfrconv` | flame graph interativo autocontido | zoom, busca, tooltip com amostras; um arquivo, sem instalação | sem differential embutido |
| **JMC 9+**, aba **Flame View** | GUI oficial do JFR ([openjdk/jmc](https://github.com/openjdk/jmc)) | integrado a todas as demais análises de JFR | aplicação desktop |
| **fireplace** ([bric3/fireplace](https://github.com/bric3/fireplace)) | componente Swing de flame graph, usado *dentro* do JMC 9 e em plugins de IDE | também roda standalone | não é parte do JDK |
| `flamegraph.pl` (Brendan Gregg) | scripts Perl de referência | **differential**, SVG, várias paletas | requer Perl; SVG menos interativo |
| Speedscope | visualizador web | processa **100% no browser** — nada é enviado a servidor; visões Left-Heavy e Sandwich | sem differential nativo |
| Perfetto | tracing UI do Google | combina traces e perfis | curva de aprendizado |

> **Armadilha:** "JMC FirePlace" não existe como produto. **fireplace** é o componente de renderização; **Flame View** é a aba do JMC que o usa. Confundi-los leva a procurar download onde não há.

### Navegando o HTML

```
CLICK          zoom no frame: mostra só a subárvore dele
DOUBLE-CLICK   reset do zoom
CTRL+F         busca; frames que casam são destacados E a soma
               das larguras casadas é exibida ← é assim que se responde
               "quanto do tempo total é Jackson?" numa única ação
HOVER          tooltip: nome completo, percentual e CONTAGEM DE AMOSTRAS

Buscas que rendem:
  "jackson|databind"   custo total de serialização, espalhado por vários caminhos
  "regex|Pattern"      compilação de regex em hot path
  "reflect|LambdaForm" reflexão (no JDK 25 ela aparece como LambdaForm$DMH)
  "park|Unsafe"        pontos de bloqueio
  "Socket|Epoll"       I/O de rede
  "GC|Barrier"         atividade e barreiras do coletor
```

### Differential flame graphs

```bash
# 1) Coletar collapsed stacks das duas versões, nas MESMAS condições de carga
asprof -e cpu -d 60 -o collapsed -f before.collapsed <pid_antes>
asprof -e cpu -d 60 -o collapsed -f after.collapsed  <pid_depois>

# 2) Comparar. A normalização é a opção -n do próprio difffolded.pl:
#    (https://github.com/brendangregg/FlameGraph)
perl FlameGraph/difffolded.pl -n before.collapsed after.collapsed \
  | perl FlameGraph/flamegraph.pl --title "v2.3 vs v2.4" > diff.svg

# Opções de difffolded.pl:
#   -n   normaliza as contagens (escala o primeiro perfil ao total do segundo)
#   -s   remove endereços hexadecimais, que poluem a comparação

# Leitura do resultado:
#   vermelho → o frame cresceu na segunda versão
#   azul     → o frame encolheu
#   neutro   → sem mudança relevante
```

> **Armadilha:** sem `-n`, dois perfis com totais de amostras diferentes produzem um gráfico inteiramente vermelho ou inteiramente azul, e a conclusão ("tudo piorou") é um artefato aritmético. Como perfis raramente têm exatamente o mesmo total, **`-n` é a regra, não a exceção**.

Duas condições que invalidam qualquer differential, independentemente da normalização: cargas diferentes entre as duas coletas, e estados de warm-up diferentes. Comparar canário recém-subido com instância há horas em produção mede o JIT, não o seu código.

---

## 6. Metodologia Prática

### Processo de análise

```mermaid
flowchart TD
    A["1. ORIENTAR<br/>o tipo de gráfico corresponde ao sintoma?"] --> B["2. LOCALIZAR<br/>frame mais largo com W_próprio alto"]
    B --> C["3. VALIDAR ESTATISTICAMENTE<br/>a contagem de amostras sustenta a afirmação?"]
    C -->|não| D["aumentar duração ou reduzir intervalo"]
    D --> A
    C -->|sim| E["4. TRAÇAR O CAMINHO<br/>quem chama? um caminho ou vários?"]
    E --> F["5. TRIAR POR AMDAHL<br/>a redução de tempo fecha o gap do SLO?"]
    F -->|não| B
    F -->|sim| G["6. EXPLICAR NO CÓDIGO<br/>caro por natureza, ou chamado demais?"]
    G --> H["7. FIX + RE-PROFILE<br/>differential + p50/p99/p99.9"]
```

O passo 3 é o que mais se pula e o que mais custa: agir sobre um frame de 40 amostras significa gastar dias otimizando ruído.

O passo 6 decide o tipo de fix, e a pergunta é binária: **o método é caro, ou é chamado demais?** Se é caro, otimize-o ou substitua-o. Se é barato e chamado um milhão de vezes, o defeito está no chamador — e nenhuma micro-otimização do método salva.

### Guia de padrões

**Tabela 1.6.2-9 — Padrão observado → diagnóstico → fix**

| Padrão no gráfico | Diagnóstico provável | Fix típico |
|---|---|---|
| `ObjectMapper.<init>` visível | mapper construído por chamada (caro: registra módulos, monta caches) | instância `static final`; `ObjectMapper` é thread-safe após configurado |
| `BeanSerializer` / `readValue` largos | volume serializado ou frequência excessiva | reduzir campos, cachear, formato binário |
| `Pattern.compile` no perfil | regex compilada em hot path | `static final Pattern` |
| `StringConcatHelper` / `makeConcatWithConstants` + `Arrays.copyOf` largos | concatenação acumulativa em laço (cópia quadrática) | `StringBuilder` **pré-dimensionado** |
| `LoggerFactory.getLogger` visível | lookup no cache de loggers por chamada | `static final Logger` |
| Serialização de mensagem de log com nível desligado | argumento construído **antes** da chamada | log parametrizado (`log.debug("{}", v)`); `isDebugEnabled()` se o argumento for caro |
| `LambdaForm$DMH` / `Invokers$Holder` largos | reflexão em hot path (é assim que ela aparece no JDK 25) | cachear `Method`/`MethodHandle` em `static final`; `VarHandle` para campos |
| `HashMap.get/put` muito largo | `hashCode()` caro, colisões, boxing de chave, ou resize repetido | cachear hash; conferir distribuição; coleção primitiva; pré-dimensionar |
| `vtable stub` / muitos filhos estreitos | callsite megamórfico | reduzir polimorfismo no hot path; `-F vtable` para ver o alvo |
| `LockSupport.park` largo no wall-clock | espera em `j.u.c.`, pool ou fila — **não** é monitor | perfil de lock; no JFR, `jdk.ThreadPark` |
| `Object.wait` largo | wait/notify — no JFR, `jdk.JavaMonitorWait` | revisar o protocolo de sinalização |
| `SocketRead` / `EPoll.wait` largos | I/O de rede; no JFR, `jdk.SocketRead` | batching, cache, paralelismo, timeouts |
| `[unknown_Java]` em fração alta | AGCT falhando em caminhar a pilha | perfil não confiável; investigar com `-F stats` |

> **Armadilha:** as três linhas de espera acima são o erro clássico de mapeamento. `LockSupport.park` no gráfico corresponde a **`jdk.ThreadPark`** no JFR, não a `JavaMonitorWait` nem a `JavaMonitorEnter`. Espera por conexão de pool cai nessa categoria. Ver a [Tabela 1.6.1-8](modulo-1.6.1-jfr-async-profiler-intro.md), que é a referência canônica do curso.

> **Insight:** `IdentityHashMap` não é fix de `hashCode()` caro — ela muda a semântica de igualdade para identidade de referência, e trocar uma pela outra quebra o código silenciosamente. Use-a quando identidade **for** a semântica desejada, nunca como otimização.

### Sequência para diagnóstico de latência

```
1. Wall-clock por thread (60 s de carga representativa)
   → o mapa geral: onde o tempo de parede está

2. Separar on-CPU e off-CPU a partir da mesma coleta
   → jfrconv -s runnable / -s sleeping
   → se a maior parte é off-CPU, otimizar código Java tem teto baixo

3. Off-CPU dominado por park/wait/socket?
   → perfil de lock e eventos JFR correspondentes (Tabela 1.6.1-8),
     com threshold reduzido — o default esconde espera de granularidade fina

4. GC visível no wall-clock?
   → flame graph de ALOCAÇÃO para achar o callsite gerador
     (o de CPU não responde isso)

5. Fix no maior hotspot, um de cada vez
   → dois fixes simultâneos tornam impossível atribuir o ganho

6. Differential + p50/p99/p99.9 antes e depois
   → o frame encolheu na proporção prevista? nenhum novo apareceu?
```

---

## 7. Hands-on / Laboratório

### Ambiente

| Item | Valor |
|---|---|
| SO / arquitetura | Linux x86-64 (glibc) |
| JDK | OpenJDK 25 (Temurin) — registre `java -version` |
| async-profiler | 4.x (`asprof`, `jfrconv`) |
| FlameGraph | `github.com/brendangregg/FlameGraph` — registre o commit |
| Build | Maven 3.9+; Perl para o differential |
| Recursos mínimos | 4 cores dedicados, 4 GB RAM |
| Tempo esperado | ~35 min (build + 2 execuções de 2 min + análise) |

O `Dockerfile` é o mesmo do [Módulo 1.6.1, §7](modulo-1.6.1-jfr-async-profiler-intro.md), acrescido de `perl` e do clone do FlameGraph:

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends perl git \
 && git clone --depth 1 https://github.com/brendangregg/FlameGraph /opt/FlameGraph \
 && rm -rf /var/lib/apt/lists/*
```

### Aplicação alvo — quatro gargalos

> **Não leia o código antes de perfilar.** Rode, perfile, escreva suas hipóteses e só então compare.

Dois dos gargalos aparecem no perfil de CPU e dois aparecem sobretudo no de **alocação** — a distribuição é intencional: quem coletar só CPU vai encontrar metade do problema e concluir que terminou.

```java
// src/main/java/lab/FlameGraphTarget.java
package lab;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import java.util.*;
import java.util.regex.Pattern;

public class FlameGraphTarget {

    // ❌ 1: ObjectMapper construído a cada chamada.
    static String serializeOrder(Map<String, Object> order) throws Exception {
        ObjectMapper mapper = new ObjectMapper();
        return mapper.writeValueAsString(order);
    }

    // ❌ 2: logger resolvido por chamada E mensagem montada antes da chamada,
    //       com o nível de debug desligado em produção.
    static void logItem(String itemId, double price, Map<String, Object> order) {
        Logger log = LoggerFactory.getLogger(FlameGraphTarget.class);
        log.debug("Processing item " + itemId + " price " + price + " order " + order);
    }

    // ❌ 3: Pattern compilada a cada validação.
    static boolean validateSku(String sku) {
        Pattern pattern = Pattern.compile("^[A-Z]{3}-[0-9]{4}$");
        return pattern.matcher(sku).matches();
    }

    // ❌ 4: concatenação acumulativa em laço.
    static String buildReport(List<String> items) {
        String report = "";
        for (String item : items) {
            report = report + item + ";";
        }
        return report;
    }

    static Map<String, Object> buildOrder(int id, Random rng) {
        Map<String, Object> order = new HashMap<>();
        order.put("id", id);
        List<String> items = new ArrayList<>(200);
        for (int i = 0; i < 200; i++) {
            items.add(String.format("SKU-%04d", rng.nextInt(10_000)));
        }
        order.put("items", items);
        order.put("total", id * 99.99);
        return order;
    }

    @SuppressWarnings("unchecked")
    static long runPipeline(int id, Random rng) throws Exception {
        Map<String, Object> order = buildOrder(id, rng);
        String json = serializeOrder(order);

        List<String> skus = (List<String>) order.get("items");
        long valid = 0;
        for (String sku : skus) {
            logItem(sku, id * 1.5, order);
            if (validateSku(sku)) valid++;
        }
        String report = buildReport(skus);

        // Consome os resultados: sem isso, parte do trabalho vira candidata
        // a dead-code elimination e o perfil mede outra coisa (ver Módulo 1.6.3).
        return valid + json.length() + report.length();
    }

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        Harness.run(Integer.getInteger("lab.threads", 8),
                    Long.getLong("lab.warmupMs", 20_000L),
                    Long.getLong("lab.measureMs", 120_000L),
                    (id, rng) -> runPipeline(id, rng));
    }
}
```

`Harness` é exatamente a classe do [Módulo 1.6.1, §7](modulo-1.6.1-jfr-async-profiler-intro.md): loop fechado com N threads, contagem de **conclusões** e percentis. É o que torna a comparação antes/depois legítima — um driver com `sleep` fixo mediria a si mesmo.

> **Armadilha:** o `logback.xml` do lab deve deixar o nível em `INFO`, para que `log.debug` esteja **desligado**. É exatamente esse o ponto do gargalo 2: o trabalho é feito e descartado.

### Coleta

```bash
#!/usr/bin/env bash
set -euo pipefail
JAR="target/lab.jar"; FG=/opt/FlameGraph

profile() {   # profile <classe> <diretório de saída>
  local cls="$1" out="$2"; mkdir -p "$out"
  java -cp "$JAR" "$cls" & local pid=$!
  trap 'kill $pid 2>/dev/null || true' RETURN
  sleep 24   # 20 s de warm-up do harness + margem

  asprof -e cpu --wall 100ms -d 90 -o jfr -f "$out/prof.jfr" "$pid"
  jfrconv -o flamegraph -s runnable "$out/prof.jfr" "$out/cpu.html"
  jfrconv -o flamegraph -s sleeping "$out/prof.jfr" "$out/offcpu.html"
  jfrconv -o collapsed  -s runnable "$out/prof.jfr" "$out/cpu.collapsed"

  asprof -e alloc --alloc 256k -d 60 -f "$out/alloc.html" "$pid"
  asprof -e alloc --alloc 256k -d 60 -o collapsed -f "$out/alloc.collapsed" "$pid"
  wait "$pid"
}

profile lab.FlameGraphTarget      output/before
profile lab.FlameGraphTargetFixed output/after

# Differential — normalização com -n, obrigatória:
perl "$FG/difffolded.pl" -n output/before/cpu.collapsed output/after/cpu.collapsed \
  | perl "$FG/flamegraph.pl" --title "CPU: antes vs depois" > output/diff-cpu.svg
perl "$FG/difffolded.pl" -n output/before/alloc.collapsed output/after/alloc.collapsed \
  | perl "$FG/flamegraph.pl" --title "Alocação: antes vs depois" > output/diff-alloc.svg
```

> **Armadilha:** cada `asprof` acima é uma sessão distinta e **sequencial**. Só existe uma sessão de profiling por JVM: invocações paralelas contra o mesmo PID falham ([Módulo 1.6.1, §5](modulo-1.6.1-jfr-async-profiler-intro.md)). Repare também que a janela total de profiling (90 s + 60 s + 60 s + folga) cabe dentro dos 120 s de medição mais o warm-up — conferir isso é parte do desenho de qualquer lab.

### O que esperar

> **Medido:** ordem de grandeza esperada, **não** medição realizada. Execute e obtenha os seus números. O que o exercício avalia é o **ranking** e a atribuição correta de cada gargalo ao gráfico certo — isso é estável; os percentuais não são.

- **`cpu.html`:** `ObjectMapper.<init>` e `Pattern.compile` devem dominar; juntos, provavelmente a maior parte do tempo de CPU. `LoggerFactory.getLogger` aparece, mas modesto — é lookup em cache, não construção.
- **`alloc.html`:** a montagem da mensagem de debug descartada e a concatenação de `buildReport` devem dominar os bytes. Procure `StringConcatHelper` e `Arrays.copyOf`.
- **`offcpu.html`:** praticamente vazio. O lab é CPU-bound de propósito — e reconhecer isso, em vez de procurar um gargalo de I/O que não existe, é parte do exercício.
- **A lição central:** os gargalos 2 e 4 são pequenos no perfil de CPU e grandes no de alocação. Quem coletar apenas CPU vai corrigir metade e declarar vitória.

### Versão corrigida

```java
// src/main/java/lab/FlameGraphTargetFixed.java
package lab;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import java.util.*;
import java.util.regex.Pattern;

public class FlameGraphTargetFixed {

    // ✅ 1: mapper único; thread-safe depois de configurado.
    private static final ObjectMapper MAPPER = new ObjectMapper();

    static String serializeOrder(Map<String, Object> order) throws Exception {
        return MAPPER.writeValueAsString(order);
    }

    // ✅ 2: logger em constante E log parametrizado — a mensagem só é montada
    //        se o nível estiver habilitado. É o segundo ponto que importa:
    //        trocar apenas o getLogger deixaria a alocação intacta.
    private static final Logger log = LoggerFactory.getLogger(FlameGraphTargetFixed.class);

    static void logItem(String itemId, double price, Map<String, Object> order) {
        log.debug("Processing item {} price {} order {}", itemId, price, order);
    }

    // ✅ 3: regex compilada uma vez.
    private static final Pattern SKU_PATTERN = Pattern.compile("^[A-Z]{3}-[0-9]{4}$");

    static boolean validateSku(String sku) {
        return SKU_PATTERN.matcher(sku).matches();
    }

    // ✅ 4: buffer único, pré-dimensionado — troca cópia quadrática por linear.
    static String buildReport(List<String> items) {
        StringBuilder sb = new StringBuilder(items.size() * 10);
        for (String item : items) {
            sb.append(item).append(';');
        }
        return sb.toString();
    }

    // buildOrder, runPipeline e main idênticos ao original, apontando para
    // os métodos acima. Mesmo resultado observável, mesmo trabalho útil.
}
```

> **Insight (gargalo 4, e o folclore que ele desfaz):** desde o JDK 9 ([JEP 280](https://openjdk.org/jeps/280)), `a + b` compila para `invokedynamic` resolvido pela `StringConcatFactory` — **não** para `new StringBuilder()`. Concatenação de expressão única é, hoje, tão boa ou melhor que `StringBuilder` manual. O que continua ruim, e é o defeito aqui, é a **acumulação em laço**: cada iteração produz uma String nova copiando toda a anterior, o que dá custo quadrático em bytes copiados. O `StringBuilder` ganha por manter **um** buffer, não por evitar sua própria criação. Por isso o frame que você vai caçar é `StringConcatHelper`/`Arrays.copyOf`, e não `StringBuilder.<init>`.

> **Insight (gargalo 2):** `LoggerFactory.getLogger` **não constrói** um Logger a cada chamada — SLF4J/Logback devolvem a instância cacheada no `LoggerContext`, e os appenders são montados uma vez na inicialização. O custo por chamada é um lookup em mapa concorrente: real, mensurável em laço apertado, mas **de CPU, não de alocação**. A alocação vem do outro erro, o que costuma passar despercebido: montar a mensagem com `+` **antes** de chamar `log.debug`, o que produz a String inteira ainda que o nível esteja desligado. Atribuir a alocação ao `getLogger` é erro de camada, e leva a "corrigir" o sintoma errado.

### Critério de sucesso

1. Identificar os **quatro** gargalos usando `cpu.html` **e** `alloc.html`, sem ter lido o código. Registrar, para cada um: callsite completo, percentual, **contagem de amostras** e em qual dos dois gráficos ele domina.
2. Justificar, pela Tabela 1.6.2-6, quais afirmações a contagem sustenta.
3. Prever, pela Tabela 1.6.2-5, a redução de tempo de cada fix isolado.
4. Aplicar os fixes e reexecutar com a mesma configuração e a mesma máquina.
5. Comparar ops/s **e** p50/p99/p99.9 — throughput sozinho esconde regressão de cauda.
6. Gerar `diff-cpu.svg` e `diff-alloc.svg`, e verificar que os quatro frames aparecem na cor de redução.
7. **Explicar a discrepância** entre a redução prevista e a obtida — sempre há, e é o objetivo do exercício.
8. Confirmar que `offcpu.html` continua vazio: se apareceu espera, você introduziu contenção nova ao "otimizar".

---

## 8. Casos Reais

### Caso 1 — o frame que sumiu (e o throughput que não mudou)

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sistema.** Serviço de pagamentos, migrado de um LTS antigo para um mais recente.

**Situação.** Depois do upgrade, métodos que ocupavam fatia expressiva do perfil de CPU **desapareceram** do flame graph. O time comemorou a "melhoria automática" e fechou o ticket de performance. O throughput, medido depois por outro motivo, estava idêntico.

**Diagnóstico.** O JIT passou a inlinar métodos que antes eram frames separados. O tempo continuava sendo gasto — apenas creditado ao chamador, cujo `W_próprio` cresceu na proporção exata. O hotspot real, um lookup de mapa em laço, agora estava dentro de `processItem`.

**Causa raiz do erro.** Conclusão tirada da topografia do gráfico sem nenhuma métrica de throughput ou latência ao lado.

**Lição metodológica.** "O frame sumiu" e "ficou mais rápido" são afirmações independentes, e só a segunda importa. Flame graph responde **onde**; só throughput e percentis respondem **quanto**. Toda comparação entre versões de JDK precisa das duas medidas — e o `W_próprio` do chamador é o lugar onde o tempo reaparece.

### Caso 2 — o perfil de alocação que o de CPU não mostrava

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sistema.** Serviço de streaming de eventos com taxa alta de mensagens.

**Sintoma.** Perfil de CPU sem hotspot claro; throughput dentro do esperado; e ainda assim coletas young muito frequentes, com p99 degradado.

**Diagnóstico.**

```bash
asprof -e alloc --alloc 256k -d 120 -f alloc.html <pid>
```

Uma fração dominante dos **bytes** vinha da montagem de mensagens de log em `EventProcessor.process`, executado por evento:

```java
void process(Event event) {
    log.debug("Processing event " + event.id() + " payload " + event.payload());
    // ...
}
```

O nível de debug estava desligado em produção. A concatenação, no entanto, é avaliada **antes** da chamada: a String — e a expansão de `payload()` — eram construídas e imediatamente descartadas, a cada evento.

**Fix.** Logging parametrizado, que só formata se o nível estiver habilitado:

```java
log.debug("Processing event {} payload {}", event.id(), event.payload());
```

Para argumentos cujo cálculo é caro por si (e não apenas a formatação), guardar com `if (log.isDebugEnabled())` ou usar a variante com `Supplier`.

**Impacto.** Queda expressiva na taxa de alocação, com redução proporcional na frequência de coletas young e recuperação do p99.

**Lição metodológica.** Duas. **Primeira:** o custo de alocação não aparece no perfil de CPU onde ela ocorre — ele reaparece depois, como pausa, atribuído às threads de GC. Coletar só CPU é estruturalmente cego para essa classe de defeito. **Segunda:** o instinto neste caso é culpar `LoggerFactory.getLogger` chamado em laço, que é o folclore mais difundido sobre logging e performance. Ele custa um lookup em cache — real, mas de CPU. O que destrói o heap é o argumento montado antes da chamada. Atribuir o efeito à camada errada leva a um fix que não move a métrica.

### Caso 3 — differential detecta a regressão do deploy

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sistema.** API de busca, com deploy canário.

**Problema.** Horas após o deploy, o p99 subiu quase uma ordem de grandeza. O diff da release tinha dezenas de commits e nenhum candidato óbvio.

**Diagnóstico.**

```bash
asprof -e cpu -d 60 -o collapsed -f v23.collapsed $PID_CANARY   # versão anterior
asprof -e cpu -d 60 -o collapsed -f v24.collapsed $PID_CURRENT  # versão nova
perl difffolded.pl -n v23.collapsed v24.collapsed | perl flamegraph.pl > diff.svg
```

O differential apontou um único frame crescendo de forma dramática: a construção de query. O commit correspondente havia introduzido, dentro do laço de montagem, uma chamada a `StringBuilder.toString()` a cada iteração — para facilitar um log de diagnóstico —, transformando um acúmulo linear em cópia quadrática.

**Fix.** Revert. O p99 retornou ao patamar anterior.

**Lição metodológica.** Differential converte "algo piorou" em "este frame cresceu" em minutos, sem bisect. Três condições de validade, e nenhuma é opcional: mesma carga nas duas coletas, mesmo estado de warm-up, e normalização (`-n`). Uma instância canário recém-subida comparada a outra com horas de uptime mede o JIT, não o código. É por isso que o par natural do differential é o canário estabilizado — ou, melhor ainda, a mesma instância antes e depois de um rollback controlado.

---

## 9. Anti-patterns

### 1 — Otimizar frames estreitos antes dos largos

```
Perfil:
   [45%] ObjectMapper.readValue    ← gargalo real
   [ 2%] String.toLowerCase        ← "otimizado" primeiro
   [ 1%] HashMap.get               ← também "otimizado"

Eliminar toLowerCase por completo:  1/0,98 = 1,02×  → 2% de redução
Eliminar readValue por completo:    1/0,55 = 1,82×  → 45% de redução
```

O frame de 2% costuma ser escolhido porque o fix é óbvio e cabe num PR pequeno. É trabalho real com retorno nulo — e, pior, consome a janela de atenção que o gargalo verdadeiro teria.

### 2 — Perfil de CPU para problema de I/O

```bash
# ❌ Latência alta, e o perfil de CPU "não mostra nada":
asprof -e cpu -d 60 -f cpu.html <pid>
# Threads bloqueadas não consomem CPU. O gráfico está certo; a pergunta é que
# estava errada — e a conclusão "não há gargalo" é o pior desfecho possível.

# ✅ Wall-clock, separando os dois regimes:
asprof -e wall -t -d 60 -o jfr -f wall.jfr <pid>
jfrconv -o flamegraph -s sleeping wall.jfr offcpu.html
jfrconv -o flamegraph -s runnable wall.jfr oncpu.html
```

Se o off-CPU domina, o teto de ganho de otimizar código Java é pequeno por construção — e insistir nele é o mesmo erro do anti-pattern 1, em escala maior.

### 3 — Ler o eixo X como cronologia

```
❌ "handleGet aparece à esquerda de handlePost, logo executou antes."

✅ A ordem horizontal é ALFABÉTICA dentro de cada pai. "G" antes de "P".
   Nada mais. Essa ordenação existe para que dois perfis do mesmo programa
   sejam comparáveis frame a frame — é o que viabiliza o differential.

   Para análise temporal: JFR com timeline no JMC (cada evento tem timestamp),
   jfrconv --from/--to para recortar uma janela, ou o modo heatmap (4.x).
```

### 4 — Descartar frames de "código da JVM"

```
❌ "[34%] java.lang.Object.wait — é interno, não é meu código."

✅ Frames de infraestrutura SÃO o diagnóstico; o que interessa está logo abaixo.
   Object.wait          → quem chamou wait, e esperando qual condição?
   LockSupport.park     → j.u.c./pool: qual recurso, e por que falta?
   SocketRead           → qual host, qual timeout, quantos bytes?
   Arrays.copyOf        → qual estrutura cresce sem pré-dimensionamento?
   Clique no frame e olhe para baixo. O código de negócio está lá.
```

Corolário: `[unknown_Java]` em fração alta **não** é frame para ignorar — é sinal de que `AsyncGetCallTrace` está falhando e de que o perfil inteiro pode não ser confiável.

### 5 — Differential sem normalização

```bash
# ❌ Perfis com totais diferentes (60 s × 100 Hz vs 30 s × 100 Hz):
perl difffolded.pl v1.collapsed v2.collapsed | perl flamegraph.pl > diff.svg
# Resultado: o gráfico inteiro numa cor só. Não é regressão, é aritmética.

# ✅ -n normaliza, escalando o primeiro perfil ao total do segundo:
perl difffolded.pl -n v1.collapsed v2.collapsed | perl flamegraph.pl > diff.svg
```

Normalização corrige o total, mas não corrige carga diferente nem warm-up diferente — nenhuma flag corrige isso.

### 6 — Perfilar em desenvolvimento e extrapolar para produção

```
❌ O que difere e invalida a extrapolação:

1. Flags: -ea, -XX:TieredStopAtLevel=1 (sem C2), heap pequeno
2. Dataset: coleções pequenas escondem complexidade quadrática
3. Concorrência: sem carga paralela, contenção não se manifesta
4. GC e sizing diferentes: pausas com outro perfil
5. Arquitetura: aarch64 e x86-64 têm custo de barreira diferente
6. Warm-up: perfil de dev frequentemente pega o interpretador

✅ Perfile em staging com flags, dataset, GC e concorrência de produção;
   ou, melhor, em produção mesmo — sampling de baixo overhead existe
   exatamente para tornar isso viável.
```

O item 2 é o mais traiçoeiro: um `buildReport` sobre 20 itens é imperceptível; sobre 20.000, é o gargalo. O gráfico de dev não está errado — ele está respondendo sobre um sistema que não é o seu.

---

## 10. Checklist Operacional

### Antes de coletar

- [ ] Aplicação aquecida por critério observável (throughput estável em janelas sucessivas), e não por `sleep` arbitrário?
- [ ] Carga representativa em volume, mistura de operações e concorrência?
- [ ] Dataset com a ordem de grandeza de produção?
- [ ] Tipo de gráfico correspondente ao sintoma (Tabela 1.6.2-4)?
- [ ] Duração suficiente para o frame de interesse acumular ~100 amostras?
- [ ] Baseline de throughput e p50/p99/p99.9 registrado?
- [ ] Se for comparar versões: mesma máquina, mesma carga, mesmo warm-up?

### Ao ler o gráfico

- [ ] Identificou o frame mais largo **com `W_próprio` alto** — e não apenas o mais largo?
- [ ] Leu a **contagem de amostras**, não só o percentual?
- [ ] Verificou a fração de `[unknown_Java]` antes de confiar no perfil?
- [ ] Usou a busca (CTRL+F) para somar um tema espalhado por vários caminhos?
- [ ] Interpretou as cores conforme a legenda **daquela** ferramenta?
- [ ] Para frames de infraestrutura, olhou quem os chama?
- [ ] Para latência, usou wall-clock/off-CPU, e não apenas CPU?
- [ ] Para GC, coletou o gráfico de **alocação**?
- [ ] Calculou a redução de tempo por Amdahl antes de escrever código?

### Depois do fix

- [ ] Re-profile nas mesmas condições?
- [ ] Differential gerado **com `-n`**?
- [ ] O frame encolheu na proporção prevista?
- [ ] Throughput **e** percentis comparados?
- [ ] Nenhum hotspot novo apareceu?
- [ ] Um fix por vez, para que o ganho seja atribuível?
- [ ] Resultado documentado: métricas e gráficos, antes e depois?

---

## 11. Deep Dive

### Off-CPU: o que aparece e o que significa

```bash
asprof -e wall -t -d 60 -o jfr -f wall.jfr <pid>
jfrconv -o flamegraph -s sleeping wall.jfr offcpu.html
```

| Frame no off-CPU | Significado | Evento JFR correspondente |
|---|---|---|
| `LockSupport.park` | `j.u.c.`, pool de conexões, fila, semáforo | `jdk.ThreadPark` |
| `Object.wait` | wait/notify sobre monitor | `jdk.JavaMonitorWait` |
| entrada em monitor contendido | `synchronized` disputado | `jdk.JavaMonitorEnter` |
| `SocketRead` / `SocketWrite` | I/O de rede | `jdk.SocketRead` / `Write` |
| `EPoll.wait` | event loop **ocioso** — normal, não é problema | — |
| `Thread.sleep` | sleep explícito | `jdk.ThreadSleep` |

> **Armadilha:** um event loop NIO ocioso domina qualquer perfil off-CPU, porque é literalmente uma thread esperando o tempo todo. Isso não é gargalo, é o desenho funcionando. Sem `-t` separando por thread, esse tempo se mistura ao das threads de trabalho e afoga o sinal real.

### eBPF para off-CPU no nível do kernel

> **Preview do Nível 3** — não é pré-requisito de nenhum exercício deste módulo, e o ferramental completo é tratado lá.

Quando o bloqueio está abaixo da JVM (I/O de disco, escalonamento, page fault), a stack Java não explica. A ferramenta de linha para esse caso é o BCC:

```bash
# Requer root e kernel recente. Agrega tempo off-CPU por stack:
offcputime-bpfcc -p <pid> -f 30 > out.stacks
perl FlameGraph/flamegraph.pl --title "Off-CPU (kernel)" --countname us < out.stacks > offcpu-kernel.svg
```

Para a JVM, exige `-XX:+PreserveFramePointer` para que as stacks de usuário sejam caminháveis. Scripts `bpftrace` equivalentes existem, mas a assinatura das funções do escalonador varia entre versões de kernel — motivo pelo qual a ferramenta empacotada é preferível a um script colado de um blog.

### Stacks mistas Java + nativo

```bash
java -XX:+PreserveFramePointer -jar app.jar

asprof -e cpu --cstack fp    -d 60 -f mixed.html <pid>   # frame pointers
asprof -e cpu --cstack dwarf -d 60 -f mixed.html <pid>   # unwind DWARF: mais preciso
asprof -e cpu --cstack vmx   -d 60 -f mixed.html <pid>   # VMStructs (4.x): robusto na JVM
```

Necessário para JNI e para a FFM API: sem stack nativa, um downcall custoso aparece como um frame opaco e o gráfico simplesmente para ali.

### Detecção automática de regressão em CI

```bash
#!/usr/bin/env bash
set -euo pipefail
# Executado após o teste de carga do PR.

java -jar target/app.jar & APP_PID=$!
sleep 60                                   # warm-up; ajuste ao seu serviço
asprof -e cpu -d 120 -o collapsed -f pr.collapsed "$APP_PID"

curl -sfo main.collapsed "$CI_BASELINE_URL/cpu.collapsed"

# Compara proporções normalizadas e falha se algum frame crescer além do limiar.
python3 check-regression.py main.collapsed pr.collapsed \
        --threshold 0.20 --min-samples 100 --runs 3
```

Três decisões de projeto que separam um gate útil de uma fonte de ruído:

- **Comparar proporções, nunca contagens absolutas** — a máquina de CI varia de carga entre execuções.
- **Piso de amostras** (`--min-samples`): frames pequenos flutuam por ruído estatístico, e alertar sobre eles treina o time a ignorar o gate.
- **Repetição** (`--runs`): exigir que a regressão apareça em execuções independentes elimina a maior parte dos falsos positivos.

O limiar precisa ser calibrado contra a variância medida do próprio pipeline. Um gate que dispara toda semana por ruído é desligado em um mês, e aí o custo dele foi maior que o benefício.

### Flame graphs de GraalVM Native Image

```
JVM (JIT)                          Native Image (AOT)
frames Java + JVM                  código nativo; símbolos dependem do build
frames de compilador visíveis      sem JIT
GC do HotSpot                      GC do Substrate VM (outro perfil)
```

```bash
# Build com informação de debug:
native-image -g -H:+PreserveFramePointer -jar app.jar

# Perfilar com perf:
perf record -F 99 -g ./app
perf script | perl FlameGraph/stackcollapse-perf.pl | perl FlameGraph/flamegraph.pl > native.svg

# Ou com o async-profiler em processo não-Java:
asprof -e cpu --cstack dwarf -d 60 -f native.html <pid>
```

> **Armadilha:** `-H:+GenerateDebugInfo` não é sintaxe válida — a opção é numérica (`-H:GenerateDebugInfo=1`), e a forma suportada é `-g`. Sem debug info, o flame graph do binário nativo é uma parede de endereços.

### Flame graph como documentação de arquitetura

```
Wall-clock de um endpoint REST (por thread):

[http-nio-exec-N]
  DispatcherServlet.doDispatch
    OrderController.createOrder            [ 5% — lógica de controle]
      OrderService.process                 [ 3% — regra de negócio]
      OrderRepository.save                 [62% — JDBC]
        SocketRead (PostgreSQL)            [59% — espera do banco]
      EventPublisher.publish               [28% — produtor Kafka]
        SocketWrite (Kafka)                [25% — envio]
    HttpMessageConverter.write             [ 5% — serialização da resposta]
```

A imagem quantifica o que nenhum diagrama de arquitetura quantifica: a fração do tempo de resposta que é I/O. Aqui, a soma de espera de rede é da ordem de 84%, e o código Java processa nos ~16% restantes. A consequência para o planejamento é imediata e verificável por Amdahl: **otimizar o código Java tem teto de ~16%** de redução; o caminho para o SLO passa por reduzir viagens ao banco, paralelizar chamadas independentes ou tornar a publicação assíncrona.

> **Insight:** um wall-clock por endpoint deveria ser artefato de onboarding. Ele mostra o sistema como ele é, não como o diagrama diz que ele é — e a divergência entre os dois é, quase sempre, o próximo incidente.

---

## 12. Exercícios

### Básico

**B1 — Leitura e triagem.** Dado o perfil (n = 8.000 amostras):

```
[60%] handleRequest → doProcess → ObjectMapper.readValue
[20%] handleRequest → doProcess → validationService.validate → Pattern.compile
[12%] handleRequest → serializeResponse → ObjectMapper.writeValueAsString
[ 8%] outros
```

(a) Qual o hotspot primário, e qual a **redução de tempo** máxima ao eliminá-lo? (b) `doProcess` tem largura de ~80%; quanto vale `W_próprio(doProcess)`, e o que isso diz sobre otimizar o corpo dele? (c) Qual a redução máxima ao eliminar `Pattern.compile`? (d) Em que ordem você atacaria os três, e por quê? (e) A contagem de amostras sustenta todas as quatro afirmações acima?

**B2 — Escolha do gráfico.** Para cada sintoma, indique o tipo, o comando e a justificativa:
(a) CPU em 95%, throughput desproporcionalmente baixo; (b) p99 = 800 ms com CPU em 25%; (c) heap crescendo 500 MB/h, GC young a cada 5 s; (d) 300 threads em espera, throughput caiu 70%; (e) após deploy, CPU subiu 40% sem mudança de tráfego; (f) RSS do container crescendo enquanto o heap permanece estável.

**B3 — Padrão de torre.** Um gráfico mostra `DispatcherServlet → HandlerAdapter → AopProxy → CGLIB$OrderService → OrderService.createOrder`, com `createOrder` em 2% e a soma `AopProxy + CGLIB$OrderService` em 35%. (a) Que padrão é esse? (b) O que você investigaria primeiro, e por quê a resposta não é "remover o AOP"? (c) Que informação adicional decidiria entre as hipóteses?

### Intermediário

**I1 — Differential.** O differential entre dois deploys mostra `HikariPool.getConnection` crescendo de 2% para 35%. (a) Qual a causa mais provável? (b) Que dados coletar para confirmar, e **qual evento JFR** corresponde a essa espera? (c) Por que "aumentar `maximumPoolSize`" pode piorar a situação? (d) Que medida decide se o pool está subdimensionado ou se o banco está lento?

**I2 — Perfil de alocação.** Um gráfico de alocação mostra, em ordem: serialização Jackson; `Arrays.copyOf` a partir de crescimento de `ArrayList`; e `String` originada de `StringConcatHelper`. (a) Explique o mecanismo de custo de cada um. (b) Qual o impacto específico em GC — duração ou frequência de pausa? (c) Proponha um fix por item. (d) Por que nenhum dos três apareceria com destaque num perfil de CPU?

### Avançado

**A1 — Análise end-to-end.** Execute o laboratório completo da §7. Documente: (a) amostras observadas por hotspot e em qual gráfico cada um domina; (b) redução prevista por Amdahl para cada fix isolado; (c) redução real medida, com p50/p99/p99.9; (d) a discrepância entre previsto e real, **com explicação**; (e) o que o differential de alocação mostra que o de CPU não mostra.

**A2 — Off-CPU.** Serviço com p99 = 1.200 ms; perfil de CPU sem frame acima de 8%; wall-clock com `LockSupport.park` em 65%. Descreva a investigação completa: comandos em sequência, interpretação de cada resultado, e como distinguir entre (a) contenção de lock, (b) pinning de virtual thread, (c) pool de threads esgotado, (d) I/O bloqueante. Para cada candidato, diga qual evidência o **confirma** e qual o **exclui** — e qual comando de thread dump é apropriado se a aplicação usar virtual threads.

**A3 — Gate de regressão em CI.** Projete a detecção automática via differential: (a) geração do baseline no pipeline de `main`; (b) comparação com o PR; (c) limiar de crescimento e como calibrá-lo; (d) estratégia contra falsos positivos por variância; (e) esboço do comparador em Python, incluindo o tratamento de frames que existem em apenas um dos perfis.

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1.** (a) `ObjectMapper.readValue`, 60%: `1/(1−0,60) = 2,5×`, ou **60% de redução**. (b) `W_próprio(doProcess) = 80 − 60 − 20 = 0%`: `doProcess` é pura orquestração, e otimizar seu corpo tem teto **zero**. É o exemplo canônico de por que largura não é culpa. (c) `1/(1−0,20) = 1,25×`, **20% de redução**. (d) `readValue` primeiro (maior ganho); depois `Pattern.compile`, que costuma ser o fix mais barato do conjunto — regex compilada em campo `static final` é uma linha; `writeValueAsString` por último. Se o fix de `Pattern.compile` for trivial e o de `readValue` exigir mudança de contrato, inverter a ordem de **execução** é legítimo — mas a ordem de **prioridade** analítica continua sendo a de Amdahl. (e) Sim: 60% de 8.000 são 4.800 amostras; até os 8% de "outros" somam 640. Todos com erro relativo baixo. Note que a resposta seria diferente se `Pattern.compile` fossem 20 amostras.

**B2.** (a) CPU (`asprof -e cpu`) — saturação de CPU. (b) Wall-clock com separação on/off-CPU — CPU baixa com latência alta significa tempo fora da CPU por definição. (c) Alocação (`-e alloc`) para o callsite gerador; se o heap **cresce sem recuperar** após a coleta, o problema é retenção e exige heap dump — alocação alta e leak são diagnósticos distintos. (d) Wall-clock/off-CPU para localizar a espera, e lock se ela for park/monitor; mais o evento JFR correspondente com threshold reduzido. (e) Differential CPU entre as duas versões, com `-n`, mesma carga e mesmo warm-up. (f) Nenhum dos anteriores: heap estável com RSS crescendo é off-heap — `-e nativemem` (4.x) e NMT.

**B3.** (a) Torre de framework: proxy dinâmico com trabalho útil mínimo no topo. (b) Não é "remover o AOP" porque 35% numa cadeia de proxy quase nunca significa que o proxy é caro — significa que ele está sendo **atravessado vezes demais**. A investigação começa por *quantas* invocações proxiadas ocorrem por requisição; o padrão típico é uma chamada a um método `@Transactional` dentro de um laço, quando uma chamada em lote resolveria e atravessaria a cadeia uma vez. (c) A contagem de invocações por requisição — via `jdk.MethodTiming` (JEP 520) sobre o método proxiado, ou um contador temporário. Se forem poucas invocações e ainda assim 35%, a hipótese muda para configuração do proxy (CGLIB versus interface) e vale investigar `-XX:+PrintInlining` na cadeia.

**I1.** (a) Threads esperando conexão: ou a demanda subiu, ou as conexões estão sendo seguradas por mais tempo (query mais lenta, transação mais longa, vazamento). (b) HikariCP estaciona a thread com `LockSupport.park` via `ConcurrentBag` — o evento é **`jdk.ThreadPark`**, com a thread em `TIMED_WAITING`. Não é `JavaMonitorEnter` nem `JavaMonitorWait`, e procurar nesses dois produz o falso negativo confortável "não há contenção". Coletar também as métricas do pool (conexões ativas, threads pendentes), `jdk.SocketRead` para a latência do banco, e reduzir o threshold — espera de 4 ms é invisível sob os 20/10 ms default. Timeout de aquisição, quando ocorre, lança `SQLTransientConnectionException`. (c) Porque, se o banco está saturado, mais conexões significam mais concorrência sobre o mesmo recurso: a fila sai da aplicação e entra no servidor de banco, geralmente com latência pior e com menos visibilidade. (d) Comparar **tempo de espera pela conexão** com **tempo de uso da conexão**. Espera dominando indica pool subdimensionado; uso dominando indica que o pool está certo e a query é o problema ([Módulo 1.8.2](modulo-1.8.2-connection-pools-db.md)).

**I2.** (a) Jackson aloca buffers e estruturas intermediárias por operação. `Arrays.copyOf` vem de `ArrayList` crescendo sem capacidade inicial: cada realocação copia e descarta o array anterior, com desperdício crescente. `StringConcatHelper` indica concatenação — em laço, custo quadrático em bytes copiados; note que o frame é esse, e **não** `StringBuilder`, porque desde o JDK 9 `+` passa por `invokedynamic` ([JEP 280](https://openjdk.org/jeps/280)). (b) Taxa de alocação alta afeta principalmente a **frequência** das coletas young, não a duração de cada uma — a duração depende de quanto **sobrevive**. Por isso o sintoma aparece no p99 e não na média: mais pausas, cada uma curta, atingindo mais requisições ([Módulo 1.3.1](modulo-1.3.1-gc-foundations.md)). Objetos grandes são a exceção: podem ir direto para a old generation e aí sim afetar as pausas maiores. (c) Reusar o `ObjectMapper` e reduzir o volume serializado; pré-dimensionar as coleções; um `StringBuilder` com capacidade para o acúmulo. (d) Porque alocar em TLAB é um bump de ponteiro — barato em CPU. O custo é diferido e pago por **outra thread**, em outro momento: as threads de GC. Essa dissociação entre onde o custo é gerado e onde ele é pago é exatamente a razão de o gráfico de alocação existir.

**A1.** Rubrica. Uma boa entrega: nomeia os quatro gargalos com callsite completo; identifica corretamente que dois dominam no gráfico de CPU e dois no de alocação; reporta contagem de amostras e a usa para qualificar as afirmações; prevê a redução por Amdahl **antes** de medir; reporta percentis, não só ops/s; e — o item que separa uma entrega boa de uma excelente — **explica a discrepância** entre previsto e real. As causas esperadas: Amdahl assume o resto constante e o resto muda (removido o primeiro gargalo, o segundo passa a dominar); os fixes interagem (menos alocação significa menos GC, o que beneficia todo o resto, e o ganho pode **superar** a previsão isolada); e o JIT toma decisões diferentes sobre código diferente.

**A2.** Sequência: wall-clock por thread; separar off-CPU com `jfrconv -s sleeping`; identificar sob quais frames o `park` está e, sobretudo, **quem chama**. Discriminação:
- **(a) Contenção de lock** — o `park` está sob `ReentrantLock`/`Semaphore` de negócio; confirma-se com `asprof -e lock` e `jdk.JavaMonitorEnter`/`ThreadPark` mostrando um callsite concentrado. Exclui-se quando a espera se distribui uniformemente sem callsite dominante.
- **(b) Pinning de virtual thread** — confirma-se com `jdk.VirtualThreadPinned`; exclui-se pela ausência dele. Atenção ao contexto de versão: com o [JEP 491 (JDK 24)](https://openjdk.org/jeps/491), `synchronized` **não** causa mais pinning; os casos residuais são downcalls nativos e class initializers. Reproduzir a orientação antiga ("troque `synchronized` por `ReentrantLock`") é folclore no baseline.
- **(c) Pool esgotado** — o `park` está sob `getTask`/`take` da fila ou sob aquisição de recurso; confirma-se comparando fila e threads ativas ao longo do tempo. Exclui-se se as threads do pool estão ocupadas e não à espera de trabalho.
- **(d) I/O bloqueante** — aparece como `SocketRead`/`EPoll`, não como `park`; confirma-se com `jdk.SocketRead` e com a latência medida no lado do servidor remoto.

Thread dump: **`jcmd <pid> Thread.dump_to_file -format=json`**. `jstack` não lista virtual threads e, numa aplicação Loom, produziria a conclusão falsa de que quase não há threads ([Módulo 1.5.2](modulo-1.5.2-threads-virtual-threads.md)).

**A3.** Rubrica. (a) O pipeline de `main` publica `cpu.collapsed` versionado por commit, coletado após warm-up padronizado, sob carga fixa e em runner de classe única. (b) O PR coleta nas mesmas condições e compara. (c) Limiar calibrado contra a **variância medida do próprio pipeline**: colete o baseline consigo mesmo várias vezes, meça o desvio por frame, e ponha o limiar acima disso — um número escolhido no chute produz um gate que ninguém respeita. (d) Contra falsos positivos: piso de amostras por frame, exigência de reprodução em execuções independentes, e agregação por pacote antes de comparar (um frame que se dividiu em dois por refactor não é regressão). (e) O comparador lê as duas linhas de collapsed em dicionários `caminho → contagem`, normaliza pelos totais, e compara proporções. O ponto que costuma ser esquecido: frames presentes em **apenas um** dos perfis. Tratar ausência como zero produz crescimento infinito e alarme falso a cada renomeação de método; o tratamento correto é reportá-los numa categoria separada, "apareceu"/"desapareceu", que exige olho humano.

</details>

---

## 13. Resumo Executivo

- **Flame graph é um histograma de caminhos, não uma timeline.** O eixo X é soma de amostras em ordem alfabética por pai; ler posição horizontal como cronologia é o erro de interpretação mais comum.
- **Largura é responsabilidade; `W_próprio` é culpa.** `W_próprio(A) = W(A) − Σ W(filhos)`. O frame mais largo do gráfico costuma ser `main`, que nunca é o gargalo — procure o platô.
- **Amdahl converte largura em decisão, e a conversão é em redução de tempo.** Um frame de 45% dá 1,82× de speedup, que é **45% de redução** — não "82% mais rápido". Abaixo de 5%, o esforço raramente se justifica.
- **A contagem de amostras autoriza a conclusão, o percentual não.** O erro relativo é o que decide: ~100 amostras dão ~10%; 6 amostras dão 41%, por mais nítida que a barra pareça.
- **CPU é cego para I/O e para lock.** Latência alta com CPU baixa exige wall-clock, e a separação on/off-CPU se faz na conversão (`jfrconv -s runnable|sleeping`) — não existe flag de coleta "só threads bloqueadas".
- **O gráfico de alocação é obrigatório para custo de GC.** O custo de alocar não aparece onde se aloca: reaparece depois, como pausa, atribuído a outra thread. Alocação alta afeta a **frequência** das pausas young, não a duração de cada uma.
- **Frames de infraestrutura são o diagnóstico, não ruído.** `LockSupport.park` → `jdk.ThreadPark` (`j.u.c.`, pools); `Object.wait` → `jdk.JavaMonitorWait`; monitor contendido → `jdk.JavaMonitorEnter`. Confundi-los produz o falso negativo "não há contenção".
- **Um frame que sumiu pode ter sido inlinado.** Topografia de gráfico não é evidência de melhoria; só throughput e percentis são. E `--cstack` é sobre stack nativa — não desfaz inlining de Java.
- **No JDK 25, "o JFR tem safepoint bias" precisa de qualificador.** O [JEP 518](https://openjdk.org/jeps/518) tornou a amostragem cooperativa com ajuste de viés; o [JEP 509](https://openjdk.org/jeps/509) oferece `jdk.CPUTimeSample` (experimental, Linux). O método que não expira: quando duas ferramentas discordam, a divergência é o dado.
- **Differential exige normalização (`difffolded.pl -n`), mesma carga e mesmo warm-up.** Sem `-n`, o gráfico fica de uma cor só, e isso é aritmética, não regressão.
- **Perfil de desenvolvimento não extrapola.** Dataset pequeno esconde custo quadrático; sem concorrência, contenção não existe; sem C2, o código medido não é o código executado.

---

## 14. Próximo Módulo

Com o [Módulo 1.6.1](modulo-1.6.1-jfr-async-profiler-intro.md) você adquiriu os instrumentos; com este, a linguagem em que eles falam. Você sabe escolher o gráfico adequado ao sintoma, separar largura de custo próprio, julgar se uma amostra sustenta uma afirmação, reconhecer os padrões visuais recorrentes na JVM, e comparar duas versões sem produzir artefato.

Falta a outra metade do trabalho. Profiling responde **onde** está o tempo, com resolução estatística — suficiente para escolher o alvo, insuficiente para afirmar que uma mudança de 8% é real. O **[Módulo 1.6.3 — JMH: Microbenchmarks Corretos](modulo-1.6.3-jmh-microbenchmarks.md)** fecha o Pilar 6 com a ferramenta que **mede** com rigor o efeito de uma otimização: o JMH, framework oficial do OpenJDK, e as armadilhas que ele existe para neutralizar — warm-up e recompilação, dead code elimination, constant folding, loop unrolling e efeitos de estado que fazem um benchmark ingênuo medir qualquer coisa menos o que você pretendia. O laboratório volta aos mesmos quatro gargalos deste módulo, agora medidos com precisão em vez de estimados por amostragem — e a comparação entre as duas leituras é, por si, o aprendizado.

### Leitura adicional canônica

| Fonte | Relevância |
|---|---|
| [Brendan Gregg — The Flame Graph, CACM 59(6), jun/2016, pp. 48–57](https://dl.acm.org/doi/10.1145/2909476) | o artigo original: motivação, algoritmo e limites da visualização |
| [brendangregg.com/flamegraphs.html](https://www.brendangregg.com/flamegraphs.html) | galeria com todos os tipos, exemplos reais e a história da criação |
| [github.com/brendangregg/FlameGraph](https://github.com/brendangregg/FlameGraph) | os scripts de referência; leia o `USAGE` de `difffolded.pl` antes de comparar perfis |
| [async-profiler — FlamegraphInterpretation.md](https://github.com/async-profiler/async-profiler/blob/master/docs/FlamegraphInterpretation.md) | semântica de cores e de frames especiais na ferramenta usada aqui |
| [async-profiler — ConverterUsage.md](https://github.com/async-profiler/async-profiler/blob/master/docs/ConverterUsage.md) | `jfrconv`: filtros de estado, recorte temporal, formatos de saída |
| [JEP 518 — JFR Cooperative Sampling](https://openjdk.org/jeps/518) | por que a afirmação sobre viés de safepoint mudou no baseline |
| [JEP 280 — Indify String Concatenation](https://openjdk.org/jeps/280) | por que `+` não gera `StringBuilder` desde o JDK 9 |
| [Aleksey Shipilëv — JVM Anatomy Quarks](https://shipilev.net/jvm/anatomy-quarks/) | os episódios sobre alocação, TLAB e concatenação de String |
