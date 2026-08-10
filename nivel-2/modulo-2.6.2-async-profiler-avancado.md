# Módulo 2.6.2 — async-profiler Avançado

> **Pré-requisitos:** módulos 1.6.1 (JFR e async-profiler), 1.6.2 (Flame Graphs), 2.2.3 (Safepoints), 2.3.4 (Allocation Profiling), 2.5.1 (Lock Inflation)
> **Tempo estimado:** 6 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot) · **async-profiler 3.x+ — este módulo assume a série 3.x como piso e foi testado com a série 4.x (release 4.5 na data de escrita)**. Comandos e nomes de binário citados abaixo são os da série 4.x; divergências pontuais contra a 3.x são sinalizadas com `> **Específico de versão:**`.

## Objetivos de Aprendizagem

Ao final deste módulo, você deve ser capaz de:

1. Explicar corretamente o que o modo `wall` amostra por definição, e o que a flag `-t`/`--threads` realmente faz — sem confundir as duas coisas.
2. Escolher entre os três motores de amostragem de CPU (`cpu`, `itimer`, `ctimer`) com base nas restrições do ambiente (container, kernel, arquitetura).
3. Resolver o bloqueio de `perf_events` em containers escolhendo, com justificativa, entre relaxar capacidades, `--fdtransfer` e `-e ctimer`.
4. Combinar múltiplos eventos numa única sessão de profiling e extrair visões (`on-CPU`, `off-CPU`, alocação, lock) de uma mesma gravação JFR.
5. Gerar e interpretar um differential flame graph pela via nativa do `jfrconv` e pela via clássica (scripts de Brendan Gregg), sabendo quando cada uma se aplica.
6. Situar `AsyncGetCallTrace` e a JEP 435 corretamente na história do profiling em HotSpot — inclusive o status atual da JEP.

---

## 1. Contexto e Motivação

### O incidente que motiva o módulo

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Não é a transcrição de um incidente específico; é a reconstrução de um padrão de erro observado repetidamente em times que adotam profiling avançado sem checar a documentação primária.

Um serviço de liquidação financeira apresentava p99 de 800 ms contra um SLO de 150 ms, com CPU agregada em 22%. A engenheira de plantão sabia, de treinamentos anteriores, que "profiling de CPU não serve quando a CPU está baixa" — e estava certa. Ela também "sabia" que precisava do modo `wall` para ver threads bloqueadas, e que a flag que fazia isso funcionar era `-t`. Rodou:

```bash
asprof -e wall -d 30 -f wall-sem-t.html <pid>
```

— **sem** `-t`, por engano, achando que a flag era só um refinamento visual opcional. O flame graph resultante mostrava, sim, o tempo gasto em `LockSupport.park` dominando o gráfico. A hipótese (contenção de pool de conexões) estava certa desde a primeira coleta. Só que ela não confiou no resultado: como havia internalizado "`-t` é o que faz o wall enxergar threads bloqueadas", e não tinha usado `-t`, concluiu que a coleta "não contava" e a descartou. Passou mais 3 horas testando hipóteses alternativas (GC, deserialização, DNS) antes de, por exaustão, rodar de novo — desta vez com `-t` — e ver exatamente o mesmo resultado, agora separado por thread, confirmando o que a primeira coleta já mostrava.

O tempo perdido não veio de uma ferramenta inadequada. Veio de um modelo mental errado sobre o que uma flag faz, que fez uma evidência correta parecer inválida.

**A definição correta, que este módulo trata como o fato mais importante do seu conteúdo:** o motor `wall` amostra **todas** as threads (running, sleeping, blocked) por padrão — essa é a própria definição do modo wall-clock, não um comportamento condicionado por alguma flag. `-t`/`--threads` separa a saída **por thread** (cada stack termina com um frame que identifica a thread) — recomendado sempre que se perfila múltiplas threads com papéis diferentes, porque sem ele os caminhos de threads distintas se misturam num único agregado. Mas `-t` não muda **quais** threads são amostradas. Isso já era verdade na coleta sem `-t` da história acima; só não era visível por thread.

### Por que isso importa

O módulo 1.6.2 já ensinou a ler flame graphs e listou os modos de coleta do async-profiler em nível introdutório. Este módulo assume essa base e vai para o que muda o resultado de uma investigação real: a mecânica interna de cada motor de amostragem, as três formas de resolver profiling em container (a maioria dos deploys de produção roda em container), a composição de múltiplos eventos numa única sessão, e a genealogia de `AsyncGetCallTrace` — a API cujas limitações moldam tudo o que o async-profiler faz e não faz.

Quem trata "profiling avançado" como sinônimo de "mais flags decoradas" comete o erro da história acima: usa a ferramenta certa, obtém o dado certo, e o descarta por não entender o mecanismo.

### Impacto em produção

**Tabela 2.6.2-1 — Custo de cada lacuna de modelo mental sobre profiling**

| Lacuna | Consequência observável |
|---|---|
| Confundir o que `-t` faz | Evidência correta descartada por "não bater" com o modelo mental; retrabalho de horas |
| Não saber por que `perf_events` falha em container | Abandono do profiling em produção ("não funciona aqui"), diagnóstico às cegas |
| Tratar `itimer`/`ctimer` como "menos corretos" que `cpu` | Rejeitar a única opção viável no ambiente disponível, por medo infundado de viés que essas engines não têm |
| Achar que `AsyncGetCallTrace` é uma API pública estável | Supor garantias de compatibilidade que a própria JVM não oferece — superfície de risco em ferramentas internas construídas sobre ela |
| Diferencial de flame graph sem normalização | "Tudo piorou" ou "tudo melhorou" como artefato aritmético, não como sinal — ver Módulo 1.6.2, §5 |

### Sintomas de ausência do conteúdo deste módulo

- Rodar profiling em container, ele falhar silenciosamente ou com erro de permissão, e a equipe concluir "profiling não é possível aqui" em vez de aplicar uma das três soluções da Seção 5.
- Citar `-Djava.compiler` ou `profiler.sh` em runbooks — nomes que não correspondem ao binário atual.
- Comparar dois perfis "a olho" sem normalizar, e tirar conclusões de regressão que não resistem a `--diff`.
- Achar que o modo `lock` e o modo `wall` competem entre si, quando respondem perguntas diferentes e se combinam.

---

## 2. Fundamentos Conceituais

### Modelo mental: cinco perguntas, cinco motores

async-profiler não é "um profiler com opções" — é um coletor de stack traces (via `AsyncGetCallTrace`, ver Seção 3) acoplado a **motores de amostragem** diferentes, cada um respondendo a uma pergunta distinta sobre onde o tempo (ou a memória, ou a espera) está indo:

**Tabela 2.6.2-2 — Motor de amostragem × pergunta que responde**

| Evento (`-e`) | Pergunta | O que dispara uma amostra |
|---|---|---|
| `cpu` | Onde a thread **consome CPU**? | `perf_event_open`: overflow de um contador de tempo de CPU por thread |
| `itimer` | Idem, sem `perf_events` | `setitimer(ITIMER_PROF)`: sinal periódico ao processo |
| `ctimer` | Idem, sem `perf_events`, com melhor distribuição que `itimer` | `timer_create()`: um timer POSIX por thread |
| `wall` | Onde a thread **está**, esteja rodando ou não? | um coletor interno visita todas as threads a cada intervalo, independentemente do estado |
| `alloc` | Onde objetos são **alocados**? | callback do HotSpot no TLAB (novo TLAB, ou alocação fora de TLAB) |
| `lock` | Onde há **contenção de monitor/lock**? | entrada/saída de `synchronized` e de `j.u.c.locks`, acima de um limiar de espera |
| `nativemem` | Onde há **alocação nativa não liberada**? | interceptação de `malloc`/`calloc`/`realloc`/`free` |
| `<contador de PMU>` | Onde ocorrem eventos de **hardware**? | `perf_event_open` configurado para o contador escolhido (`cache-misses`, `branch-misses`, `cycles`...) |

Note que **quatro linhas diferentes** respondem "onde vai o tempo de CPU" (`cpu`, `itimer`, `ctimer`, e por extensão o `cycles` de PMU) — a escolha entre elas não é sobre o que perguntam, é sobre **o que o ambiente permite responder com precisão** (Seção 3).

### O erro central, formalizado

Generalizando o incidente da Seção 1: existe uma classe inteira de confusão entre **o que um modo amostra** e **como a saída é organizada**. A tabela abaixo separa as duas coisas para os pontos onde a confusão é mais comum.

**Tabela 2.6.2-3 — Escopo de amostragem vs. formatação da saída**

| Flag/modo | Decide **o quê é amostrado** | Decide **como a saída é organizada** |
|---|---|---|
| `-e wall` | Sim — todas as threads, todos os estados | — |
| `-t` / `--threads` | **Não** | Sim — acrescenta um frame de thread ao final de cada stack |
| `--filter <ids>` | Sim — restringe a amostragem, no modo wall, aos ids de thread informados | — |
| `-I`/`-X <regex>` | Não (filtra **depois** de coletado) | Sim — inclui/exclui stacks cujo texto casa com o padrão |
| `-s`/`--state` (no `jfrconv`) | Não (o evento já foi gravado) | Sim — na conversão, separa por estado da thread (`runnable`, `sleeping`) |

> **Armadilha:** não existe uma flag de coleta que produza "somente threads bloqueadas". O modo `wall` amostra **todas** por definição. A separação por estado acontece **na conversão** (`jfrconv -s sleeping`) ou observando visualmente quais threads dominam a saída com `-t`. Se você quer restringir a **coleta em si** a um subconjunto de threads, a ferramenta é `--filter <ids>`, que opera por id numérico de thread, não por nome.

> **Checkpoint:** antes de seguir, responda sem consultar o texto: se você rodar `asprof -e wall -d 30 -f out.html <pid>` **sem** `-t`, as threads bloqueadas em `Object.wait()` aparecem no resultado? A resposta é sim — apenas misturadas com as demais num único agregado, sem frame de thread ao final de cada stack. Se sua resposta foi "não", releia a Tabela 2.6.2-3 antes de continuar.

### Definições fundamentais

**`asprof`.** O executável nativo do async-profiler (série 3.x+) que combina, num único binário, o mecanismo de attach à JVM (antes feito por `jattach` separado) e o controle do agente (`libasyncProfiler.so`). Substitui o script `profiler.sh` das séries anteriores (ver nota de versão abaixo).

**Motor de amostragem (*sampling engine*).** O mecanismo do sistema operacional/JVM que decide **quando** capturar uma amostra: sinal de hardware PMU (`cpu`), sinal de intervalo do processo (`itimer`), timer POSIX por thread (`ctimer`), ou varredura periódica de todas as threads (`wall`).

**`AsyncGetCallTrace` (AGCT).** API interna, não documentada publicamente pela Oracle, que o HotSpot expõe para capturar o stack trace Java de uma thread a partir de um manipulador de sinal — em qualquer ponto da execução, não apenas em safepoints. É o mecanismo subjacente a quase todo profiler moderno de JVM, incluindo o async-profiler. Aprofundado na Seção 3.

**Wall-clock time vs. CPU time.** Tempo de parede é o tempo real decorrido, incluindo espera; tempo de CPU é apenas o tempo em que a thread esteve de fato executando numa CPU. Um profiler de CPU mede a segunda grandeza; um profiler wall-clock mede a primeira — e por isso enxerga I/O wait, sleep e contenção de lock, que um profiler de CPU estrutural e propositalmente não vê.

**Differential flame graph.** Visualização que compara dois perfis (tipicamente antes/depois de uma mudança) e codifica por cor a direção da variação de cada frame.

### Terminologia técnica

**Tabela 2.6.2-4 — Vocabulário deste módulo**

| Termo | Significado preciso |
|---|---|
| `perf_events` | Subsistema do kernel Linux (`perf_event_open(2)`) para contadores de hardware/software |
| `perf_event_paranoid` | `sysctl` que restringe quem pode usar `perf_events` sem privilégio elevado |
| `seccomp` | Filtro de syscalls do kernel; o perfil default do Docker bloqueia `perf_event_open` |
| `CAP_SYS_ADMIN` | Capability Linux ampla que, entre muitas outras coisas, historicamente libera `perf_event_open` sob paranoid restrito |
| `CAP_PERFMON` | Capability introduzida no Linux 5.8 especificamente para monitoramento de performance — recorte estreito de `CAP_SYS_ADMIN` |
| `CAP_SYS_PTRACE` | Capability que autoriza operações de depuração/inspeção entre processos — relevante para o mecanismo de attach, não para `perf_events` |
| `ptrace_scope` (Yama LSM) | Política do kernel que restringe quem pode inspecionar/anexar a outro processo, independente de capabilities |
| `timer_create(2)` | Chamada POSIX para criar temporizadores por thread — base do motor `ctimer` |
| jiffy | Unidade de tempo do kernel Linux (`1/HZ` segundos, tipicamente 4 ms ou 10 ms); limita a resolução de `itimer`/`ctimer` |
| `jfrconv` | Utilitário do async-profiler para converter entre formatos (JFR, HTML, collapsed, pprof, heatmap, OTLP) |

---

## 3. Base Teórica

### 3.1 Por que `AsyncGetCallTrace` existe, e o que ela resolve

Antes de AGCT, os profilers de JVM dependiam de mecanismos que só conseguiam observar o estado de uma thread em **safepoints** — pontos que o HotSpot escolhe onde é seguro parar todas as threads para operações como GC. Um profiler baseado em safepoint (JVisualVM, o profiler default de algumas IDEs, `hprof` histórico) só consegue perguntar "onde você está?" quando a thread já parou por outro motivo — e código muito otimizado, em loops apertados sem chamadas de método, pode passar um tempo longo entre dois safepoints.

O efeito é o **viés de safepoint** (*safepoint bias*): código com safepoints frequentes é super-representado no perfil; código sem eles (tight loops totalmente inlinados e vetorizados) é sub-representado ou invisível — mesmo consumindo a maior parte da CPU real.

```
Ilustração do viés (ordem de grandeza ilustrativa — meça no seu ambiente):

  Método A: loop tight, sem chamadas, poucos safepoints
    CPU real consumida:      70%
    Amostras num profiler
    baseado em safepoint:    ~5%    ← sub-representado

  Método B: loop com chamadas frequentes (logging, coleções), muitos safepoints
    CPU real consumida:      30%
    Amostras num profiler
    baseado em safepoint:    ~95%   ← super-representado

  Um profiler assim aponta o método errado como hotspot.
```

`AsyncGetCallTrace` resolve isso ao ser **assíncrona**: pode ser chamada a partir de um manipulador de sinal Unix, entregue a uma thread em qualquer ponto de sua execução — inclusive no meio de código C2-compilado, sem esperar o próximo safepoint. Os três motores de CPU do async-profiler (`cpu`, `itimer`, `ctimer`) e o modo `wall` usam AGCT (ou o equivalente para varredura ampla) exatamente por isso: **nenhum dos quatro sofre viés de safepoint**, porque nenhum depende de a thread parar num safepoint para ser observada. Essa é a frase de abertura do próprio projeto: *"a low overhead sampling profiler for Java that does not suffer from the safepoint bias problem"*.

> **Fonte primária:** [async-profiler README](https://github.com/async-profiler/async-profiler) e o post original de Nitsan Wakart, ["Why (Most) Sampling Java Profilers Are Fricking Broken"](http://psy-lob-saw.blogspot.com/2016/02/why-most-sampling-java-profilers-are.html), citado no próprio README do projeto como motivação fundadora.

> **Armadilha comum, e a distinção que este módulo exige:** viés de safepoint **não** é o que diferencia `itimer` de `ctimer`, nem `cpu` de `ctimer`. Os três evitam viés de safepoint igualmente, por construção — todos capturam via AGCT a partir de um sinal, não a partir de um safepoint. O que os diferencia (Tabela 2.6.2-5) é **de onde vem o sinal** e **quão justamente ele é distribuído entre threads**, o que é um problema de precisão/fairness, não de viés de safepoint. Tratar as duas coisas como sinônimos é um erro de camada — atribuir a uma característica (fairness de distribuição de sinal) o nome de outra (viés de amostragem por safepoint).

### 3.2 Os três motores de CPU, comparados

**Tabela 2.6.2-5 — `cpu` vs. `itimer` vs. `ctimer`**

| Atributo | `cpu` (perf_events) | `itimer` | `ctimer` |
|---|---|---|---|
| Mecanismo do kernel | `perf_event_open`, um descritor por thread | `setitimer(ITIMER_PROF)`, um por processo | `timer_create()`, um timer por thread |
| Stack trace de kernel | Sim | Não | Não |
| Resolução | Alta (nanossegundos de CPU) | Limitada por jiffy (~4–10 ms) | Limitada por jiffy (~4–10 ms) |
| Distribuição justa entre threads | Sim — o sinal é entregue exatamente à thread cujo contador estourou | Não — um único sinal por processo, distribuição desigual entre threads ativas | Melhor que `itimer` — timer por thread, mas ainda sujeito à resolução do jiffy |
| Funciona sob seccomp/paranoid restrito | Não, por padrão | Sim | Sim |
| Consome file descriptors | Sim (um por thread) | Não | Não |
| Funciona em macOS | Não | Sim (com limitações) | Não (específico de Linux) |
| Fallback automático | Se `perf_events` não estiver disponível, o async-profiler cai para `ctimer` automaticamente | — | — |

> **Fonte primária:** [`docs/CpuSamplingEngines.md`](https://github.com/async-profiler/async-profiler/blob/master/docs/CpuSamplingEngines.md) do repositório oficial.

A implicação prática: em ambiente sem restrição (host Linux, processo com acesso a `perf_events`), use `-e cpu` — é o único que devolve stacks de kernel e tem a maior resolução. Em container com seccomp default, ou quando o objetivo é apenas o stack Java/JIT sem frames de kernel, `-e ctimer` é equivalente em precisão de atribuição Java e não exige nenhuma capability adicional. `itimer` fica reservado a plataformas onde `ctimer` não está disponível (notavelmente macOS).

### 3.3 O modo `wall`, formalizado

O modo `wall` não é "`cpu` com mais threads". É um motor **estruturalmente diferente**: em vez de esperar um sinal de hardware/timer que só chega a uma thread em execução, um coletor interno do async-profiler visita periodicamente a lista de threads Java conhecidas pela JVM e obtém uma amostra de cada uma, **independentemente do estado dela** (rodando, dormindo, bloqueada em I/O, esperando um lock). É por isso que o texto oficial do modo é direto: *"`-e wall` tells async-profiler to sample all threads equally every given period of time regardless of thread status: Running, Sleeping or Blocked."*

Isso explica, em mecanismo, por que a flag `-t` é ortogonal à cobertura: `-t` (`--threads`, "Profile threads separately. Each stack trace will end with a frame that denotes a single thread") apenas acrescenta um frame identificador de thread ao final de cada stack já coletada — uma operação de **rotulagem da saída**, não de seleção de quem é amostrado.

> **Fonte primária:** [`docs/ProfilingModes.md`](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilingModes.md) (seção *Wall-clock profiling*) e [`docs/ProfilerOptions.md`](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilerOptions.md) (entrada `-t --threads`), ambos do repositório oficial `async-profiler/async-profiler`, consultados na preparação deste módulo.

**Por que usar `-t` mesmo assim, quase sempre.** Sem separação por thread, um perfil de uma aplicação com pools de papéis distintos (HTTP workers, consumidores de fila, scheduler) agrega tudo num único conjunto de stacks. O resultado ainda é correto — todas as threads foram amostradas —, mas a leitura fica embaçada: você vê "60% do tempo em `park`" sem saber se é o pool de HTTP ociosa (normal) ou o pool de processamento faminto (o problema). `-t` não muda a cobertura; muda se você consegue **atribuir** o que já foi coletado à thread certa.

### 3.4 A genealogia de AGCT e a JEP 435

`AsyncGetCallTrace` tem três décadas de uso informal e zero garantia de API pública. Ela não é exportada em nenhum header do JDK, retorna apenas informação de frames Java (sem indicar se um frame compilado está inlinado, sem nível de compilação, sem frames C/C++ fora do topo da pilha), e não pode ser usada com segurança fora de um manipulador de sinal para implementar amostragem no estilo do JFR.

Para endereçar essas lacunas, a **JEP 435 — "Asynchronous Stack Trace VM API"** propôs, em 2022, uma **API nova**, `AsyncGetStackTrace` (ASGST), para **substituir** — não "padronizar" — o uso informal de AGCT: um contrato explícito, com cabeçalho público (`profile.h`), suporte a chamada tanto assíncrona (de um manipulador de sinal) quanto síncrona (de uma thread separada, o uso recomendado pela própria proposta), informação de nível de compilação e de frames inlinados, e frames nativos em qualquer posição da pilha — não apenas no topo.

> **Específico de versão:** o status atual da JEP 435, conferido em `openjdk.org/jeps/435`, é **Closed / Withdrawn** — a proposta foi retirada e não faz parte do JDK 25 nem de nenhuma versão lançada. Ela é citada aqui apenas como **contexto histórico**: explica por que o ecossistema de profilers (incluindo o async-profiler) segue dependendo de uma API interna e não documentada, e por que qualquer atualização futura de JDK pode, em tese, alterar o comportamento de AGCT sem aviso formal — algo que uma API pública como a proposta pela JEP evitaria. Se uma proposta sucessora for retomada em versão posterior ao baseline deste curso, ela será tratada como `> **Pós-baseline:**` no módulo que a cobrir.

> **Insight:** a motivação da JEP 435 é, ela própria, um retrato preciso das limitações que este módulo pede para você ter em mente ao interpretar qualquer saída do async-profiler: frames `[unknown_Java]` quando AGCT falha em caminhar a pilha, ausência de indicação de nível de compilação por frame, e a impossibilidade de recuperar frames nativos que precedem os frames Java na pilha (só os que a **sucedem**). Nenhuma dessas limitações é um bug do async-profiler — são limitações da API sobre a qual ele é construído.

### 3.5 Quanto tempo perfilar: a mesma aritmética de sempre

A confiabilidade estatística de um flame graph não muda por causa do motor de amostragem — é a mesma matemática de erro relativo do Módulo 1.6.2, Tabela 1.6.2-6, aplicada aqui com um lembrete: **motores diferentes produzem contagens de amostra diferentes para a mesma duração**, porque a taxa de amostragem efetiva depende do mecanismo.

**Tabela 2.6.2-6 — Ordem de grandeza de amostras por 60 s (ilustrativa — meça no seu ambiente)**

| Motor | Intervalo default | Amostras esperadas em 60 s, 1 thread ativa a 100% CPU |
|---|---|---|
| `cpu` | 10 ms (100 Hz) | ~6.000 |
| `ctimer`/`itimer` | limitado por jiffy (≥ 4 ms) | ~6.000–15.000, dependendo do `HZ` do kernel |
| `wall` | 10 ms (default, configurável via `-i`) | ~6.000 **por thread visitada**, inclusive as ociosas |

> **Medido:** os valores acima são a ordem de grandeza que **você** deve observar ao rodar o lab da Seção 7 — não uma medição pré-coletada. Rode `jfr summary` ou inspecione a contagem de amostras no HTML gerado antes de tirar qualquer conclusão sobre um frame estreito; a mesma regra do Módulo 1.6.2 (erro relativo explode abaixo de ~1% de largura) vale integralmente aqui.

---

## 4. Funcionamento na JVM

### 4.1 O que muda entre `profiler.sh` e `asprof`

> **Específico de versão:** até a série 2.x, a distribuição do async-profiler consistia em um script shell (`profiler.sh`) que orquestrava separadamente o utilitário de attach (`jattach`) e a biblioteca nativa do agente (`libasyncProfiler.so`). A partir da série **3.0**, o projeto passou a distribuir um **binário nativo único**, `asprof`, que incorpora a lógica de attach diretamente — não há mais duas peças para versionar e sincronizar. Runbooks, scripts e documentação que ainda citam `profiler.sh` estão descrevendo uma distribuição anterior à 3.0; a sintaxe de eventos e flags do `asprof` é, para o conjunto coberto neste módulo, compatível com o script antigo, mas o nome do executável e alguns detalhes de empacotamento mudaram. Este módulo usa `asprof` exclusivamente, consistente com o baseline declarado no cabeçalho.

### 4.2 Como o motor `wall` de fato visita threads que não estão executando

Um motor baseado em sinal de hardware ou de timer só pode notificar uma thread que está, naquele instante, escalada numa CPU — é assim que `cpu`, `itimer` e `ctimer` funcionam, e é exatamente por isso que nenhum deles vê threads bloqueadas ou dormindo: o sinal simplesmente nunca é entregue a uma thread que não está rodando.

O modo `wall` resolve isso invertendo a abordagem: em vez de esperar um sinal chegar a uma thread ativa, um coletor dedicado do async-profiler acorda a cada intervalo configurado e **itera sobre a lista de threads Java que a JVM mantém internamente**, obtendo uma amostra de cada uma através do mecanismo de captura de stack independentemente do estado de execução daquela thread. Uma thread em `Thread.sleep()`, bloqueada em `synchronized`, ou parqueada num `LockSupport.park()` continua tendo um estado de pilha observável — ela só não está, naquele instante, ocupando uma CPU — e é exatamente esse estado que o coletor de `wall` obtém.

Essa diferença de mecanismo — sinal reativo vs. varredura proativa — é a causa raiz de tudo o que a Tabela 2.6.2-3 formaliza: como o wall não depende de um evento de hardware/timer específico da thread, não há noção de "amostrar só as threads rodando" dentro dele; a cobertura total é inerente ao desenho, não uma opção.

### 4.3 Mapeamento evento → estado da thread → equivalente em JFR

Aprofundando a Tabela 1.6.1-8 (já apresentada no Módulo 1.6.1) para o contexto específico do async-profiler:

**Tabela 2.6.2-7 — De onde vem cada tipo de espera visível no `wall`**

| Estado observado no `wall` | Causa em código | Evento JFR equivalente | Aparece em `-e lock`? |
|---|---|---|---|
| `java.lang.Thread.sleep` | `Thread.sleep()` explícito | `jdk.ThreadSleep` | Não |
| `sun.nio.ch.EPollSelectorImpl.wait` | I/O de socket assíncrono/NIO | `jdk.SocketRead`/`jdk.SocketWrite` (quando aplicável) | Não |
| `java.lang.Object.wait` | `wait()`/`notify()` | `jdk.JavaMonitorWait` | Não |
| entrada em `synchronized` | monitor Java contendido | `jdk.JavaMonitorEnter` | **Sim** |
| `java.util.concurrent.locks.LockSupport.park` | `ReentrantLock`, `Semaphore`, pools (`HikariCP`, etc.) | `jdk.ThreadPark` | **Sim** |
| `ForkJoinPool.awaitWork`/`.scan` | worker do FJP sem trabalho disponível | sem evento JFR dedicado — visível como idle no `wall` | Não |

> **Insight:** o modo `lock` do async-profiler, quando usado com saída JFR, gera tanto `jdk.JavaMonitorEnter` quanto `jdk.ThreadPark` sob a mesma categoria de evento (`lock`) — ou seja, ele **já cobre** contenção de `synchronized` e de `j.u.c.locks` na mesma coleta, sem precisar de duas sessões separadas. Isso é mais amplo do que a leitura ingênua de "`lock` = só `synchronized`" sugere, e evita o erro do item 20 da Lista de Caça ao Folclore do curso (atribuir contenção de pool de conexão a `JavaMonitorEnter` quando na verdade é `ThreadPark`).

### 4.4 Por que `perf_events` esbarra em containers, mecanicamente

Três camadas independentes podem bloquear `perf_event_open()` dentro de um container Docker:

1. **`seccomp`.** O perfil default do Docker restringe a lista de syscalls permitidas, e `perf_event_open` não está nela. Isso não é uma política deliberada contra profiling — é uma redução de superfície de ataque genérica que incidentalmente bloqueia o subsistema de performance.
2. **`kernel.perf_event_paranoid`.** Mesmo fora de um container, este `sysctl` do **host** controla o que um processo sem privilégio pode observar via `perf_events`; em modo restrito (valor ≥ 2, nos termos usados pela própria documentação de troubleshooting do projeto), o acesso é negado independentemente de capability.
3. **Capabilities do processo.** Ainda que as duas anteriores sejam contornadas, `perf_event_open` para eventos que exigem visibilidade de kernel (stacks de kernel, alguns contadores) espera a capability `CAP_SYS_ADMIN` — ou, em kernels 5.8+, a capability mais estreita `CAP_PERFMON`, criada especificamente para não exigir a superfície ampla de `CAP_SYS_ADMIN` só para medir performance.

Isso é ortogonal ao mecanismo de **attach** do `asprof` ao processo Java alvo, que passa pelo protocolo de dynamic attach do HotSpot (um socket Unix em `/tmp/.java_pid<PID>`, não uma chamada de `perf_event_open`). Em ambientes com `ptrace_scope` restrito (política do Yama LSM do kernel Linux, que limita quem pode inspecionar/depurar outro processo — sem relação com `perf_events`), operações de attach entre processos com UID diferente ou fora de uma relação de ancestralidade direta podem exigir a capability `CAP_SYS_PTRACE` mesmo quando o alvo do profiling é apenas o modo `wall` ou `ctimer`, que não tocam `perf_events` de forma alguma.

> **Armadilha:** é comum encontrar instruções que recomendam `--cap-add=SYS_PTRACE` como solução para "perf_events bloqueado em container". As duas coisas são mecanismos independentes: `SYS_PTRACE` (ou a política de `ptrace_scope` do host) governa se o `asprof` consegue **anexar-se** ao processo Java; `SYS_ADMIN`/`CAP_PERFMON` governa se, uma vez anexado, ele consegue **abrir descritores de `perf_event`**. Conceder só `SYS_PTRACE` resolve um problema de attach que talvez nem exista no seu ambiente, e não resolve o bloqueio de `perf_events` — daí a falsa conclusão de "testei a capability recomendada e continua sem funcionar".

---

## 5. Ferramentas e Instrumentação

### 5.1 Sessão básica com `asprof`

```bash
# Descobrir o PID
jps -l

# Perfil de CPU por 30s, saída em flame graph HTML
asprof -e cpu -d 30 -f cpu.html <pid>

# Sessão manual (start/stop separados) — útil para janelas alinhadas com um teste de carga
asprof start -e cpu -f cpu.jfr <pid>
# ... exercitar a carga ...
asprof stop <pid>
```

> **Específico de versão (JDK, não do profiler):** para melhor atribuição de frames inlinados e código sem safepoints explícitos, inicie a JVM alvo com `-XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints` quando o agente não for carregado desde o boot (`-agentpath`). Sem essas flags, o profiler ainda funciona; ele apenas perde parte da granularidade de atribuição em métodos pequenos e inlinados.

### 5.2 Wall-clock, corrigido

```bash
# Amostra TODAS as threads (running, sleeping, blocked) — é a definição do modo.
# -t separa a saída por thread; recomendado sempre que há múltiplos papéis de thread.
asprof -e wall -t -i 10ms -d 30 -f wall.html <pid>

# Restringir a COLETA (não a formatação) a um subconjunto de threads por id:
asprof -e wall -t --filter 120-127,132 -d 30 -f wall-subset.html <pid>

# Filtrar a SAÍDA por nome de thread depois de coletada, via padrão de texto
# (funciona porque -t acrescenta o nome da thread como frame final):
asprof -e wall -t -d 30 -o collapsed -f wall.collapsed <pid>
grep '^http-nio' wall.collapsed | sort | uniq -c
```

### 5.3 Combinando eventos numa única sessão

```bash
# CPU + alocação + lock na mesma gravação JFR — cada evento com seu próprio limiar:
asprof -e cpu --alloc 2m --lock 10ms -f profile.jfr -d 60 <pid>

# CPU e Wall-clock a partir de UMA coleta, separando depois com jfrconv:
asprof -e cpu --wall 100ms -d 60 -o jfr -f prof.jfr <pid>
jfrconv --cpu  prof.jfr oncpu.html
jfrconv --wall prof.jfr wall.html
```

> **Fonte primária:** [`docs/ProfilingModes.md`](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilingModes.md), seção *Multiple events* — o formato JFR é o único que suporta múltiplos tipos de evento simultaneamente numa mesma gravação; HTML/collapsed exigem uma sessão por evento (ou uma conversão filtrada, como acima).

### 5.4 Lock e native lock

```bash
# Contenção de monitor Java e de j.u.c.locks (ambos, na mesma coleta):
asprof -e lock --lock 1ms -t -d 60 -f lock.html <pid>

# Contenção de locks NATIVOS (pthread mutex/rwlock) — 4.3+, útil quando o
# gargalo está em código JNI/nativo, não em monitores Java:
asprof --nativelock 5ms -t -f natlock.html <pid>
```

### 5.5 Profiling em container: as três alternativas reais

**Alternativa 1 — Relaxar capacidades e seccomp.**

```bash
docker run \
  --security-opt seccomp=unconfined \
  --cap-add SYS_ADMIN \
  myapp
```

Resolve o bloqueio de `perf_event_open` para o motor `cpu`. Se o `asprof` for executado de **fora** do container (do host, mirando o PID no namespace do host) e o attach falhar por política de `ptrace_scope`, a capability relevante para **esse** problema separado é `CAP_SYS_PTRACE` (ou executar como usuário privilegiado no host) — não `SYS_ADMIN`. Em muitos ambientes de produção, desabilitar seccomp por completo é inaceitável; trate esta alternativa como a mais simples operacionalmente e a mais cara em superfície de segurança.

**Alternativa 2 — `--fdtransfer`: delegar a abertura do descritor.**

```bash
# No host (ou em qualquer processo com acesso a perf_events):
asprof --fdtransfer &

# Dentro do container, sem NENHUMA capability adicional:
asprof -e cpu -d 30 -f cpu.html <pid-no-namespace-do-container>
```

Um processo `fdtransfer` roda com privilégio suficiente para chamar `perf_event_open` e, em vez de usar o descritor ele mesmo, o repassa para o processo alvo — sem privilégio — através de um socket Unix, usando passagem de descritor de arquivo (`SCM_RIGHTS`). O container nunca precisa de `SYS_ADMIN`, `CAP_PERFMON` nem de seccomp relaxado: o kernel só vê o processo privilegiado abrindo o `perf_event`, e o descritor chega ao alvo já aberto.

> **Fonte primária:** [`docs/ProfilerOptions.md`](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilerOptions.md), entrada `--fdtransfer`: *"Run a background process that provides access to perf_events to an unprivileged process. `--fdtransfer` is useful for profiling a process in a container (which lacks access to perf_events) from the host."*

**Alternativa 3 — `-e ctimer`: não depender de `perf_events`.**

```bash
asprof -e ctimer -d 30 -f cpu.html <pid>
```

Disponível desde a série 3.0. Usa `timer_create()` (Linux, `CLOCK_THREAD_CPUTIME_ID` por thread) em vez de `perf_event_open` — contorna `seccomp` e `perf_event_paranoid` por completo, porque nunca chama a syscall restrita. O custo: sem stacks de kernel, e resolução limitada ao tamanho do jiffy (tipicamente 4–10 ms de intervalo mínimo). Para a esmagadora maioria dos diagnósticos de hot path em código de aplicação (não em código de kernel), essa é a opção operacionalmente mais simples — zero mudança de configuração de container.

> **Fonte primária:** [`docs/Troubleshooting.md`](https://github.com/async-profiler/async-profiler/blob/master/docs/Troubleshooting.md), seção *Perf events unavailable*: *"If changing the configuration is not possible, you may fall back to `-e ctimer` profiling mode. It is similar to `cpu` mode, but does not require perf_events support. As a drawback, there will be no kernel stack traces."* async-profiler também faz esse fallback **automaticamente** quando pede `-e cpu` e detecta que `perf_events` não está disponível.

**Tabela 2.6.2-8 — Escolhendo entre as três alternativas**

| Critério | Relaxar capacidades | `--fdtransfer` | `-e ctimer` |
|---|---|---|---|
| Exige mudar a configuração do container | Sim | Não | Não |
| Exige processo privilegiado externo | Não | Sim (o helper) | Não |
| Preserva stacks de kernel | Sim | Sim | Não |
| Superfície de segurança adicional | Alta (seccomp relaxado) | Baixa (helper isolado) | Nenhuma |
| Complexidade operacional | Baixa | Média (orquestrar o helper) | Baixa |

### 5.6 Formatos de saída

```bash
-f app.html                 # flame graph HTML interativo (default para .html)
-f app.jfr -o jfr           # formato JFR — único que suporta múltiplos eventos e abre no JMC
-f app.collapsed -o collapsed  # stacks colapsados — interoperável com FlameGraph.pl e jfrconv --diff
-f app.svg                  # requer conversão externa; async-profiler nativo gera HTML/JFR/collapsed/pprof/heatmap/otlp
```

> **Armadilha:** o `-o` do `asprof` (o que gravar ao término da sessão) e o `-o`/`--output` do `jfrconv` (formato de saída da conversão) são namespaces de opções diferentes, ainda que o caractere seja o mesmo. Ao converter um `.jfr` já gravado, use `jfrconv`, não `asprof`.

---

## 6. Metodologia Prática

### 6.1 Árvore de decisão: qual motor usar

```mermaid
flowchart TD
    A["CPU da aplicação está alta?"] -->|"Sim"| B["asprof -e cpu (ou ctimer/itimer\nse perf_events indisponível)"]
    A -->|"Não, ou incerto"| C["asprof -e wall -t\n(cobertura total, sempre)"]
    C --> D{"Off-CPU domina?\n(jfrconv -s sleeping)"}
    D -->|"Sim, em park/wait"| E["asprof -e lock\n+ tabela 2.6.2-7 para mapear ao código"]
    D -->|"Sim, em I/O de socket"| F["revisar I/O: batching, pool,\ntimeouts — Módulo 1.8.2"]
    D -->|"Não, CPU domina\nno mesmo perfil"| B
    B --> G["GC visível no wall\nou pausas no log?"]
    G -->|"Sim"| H["asprof -e alloc\n(Módulo 2.3.4 para o mecanismo TLAB)"]
    G -->|"Não"| I["hotspot é o próprio\ncódigo de aplicação — flame graph de cpu já aponta"]
```

### 6.2 Diferencial de flame graph: nativo vs. clássico

O Módulo 1.6.2 ensinou o processo clássico com os scripts Perl de Brendan Gregg (`difffolded.pl` + `flamegraph.pl`), que continua válido e é a base universal do formato *collapsed*. A partir da série **4.4**, o próprio `jfrconv` do async-profiler oferece diferencial nativo, sem dependência de Perl:

```bash
# Coleta — mesmas condições de carga nas duas versões (pré-requisito inegociável):
asprof -e cpu -d 60 -o collapsed -f before.collapsed <pid_v1>
asprof -e cpu -d 60 -o collapsed -f after.collapsed  <pid_v2>

# Diferencial nativo (asprof/jfrconv 4.4+):
jfrconv --diff before.collapsed after.collapsed diff.html
```

**Tabela 2.6.2-9 — Semântica de cor no differential flame graph**

| Cor | Significado |
|---|---|
| Vermelho | Frame com **mais** amostras na versão nova em relação à baseline — regressão candidata |
| Azul | Frame com **menos** amostras — melhora candidata |
| Amarelo | Frame **novo**, ausente na baseline |
| Intensidade da cor | Proporcional ao tamanho do delta |

> **Fonte primária:** [`docs/ConverterUsage.md`](https://github.com/async-profiler/async-profiler/blob/master/docs/ConverterUsage.md), seção *Differential Flame Graph*, e [CHANGELOG.md](https://github.com/async-profiler/async-profiler/blob/master/CHANGELOG.md) — recurso adicionado na versão 4.4.

Esta é a mesma convenção de direção (vermelho = cresceu, azul = encolheu) usada pelos scripts clássicos do Módulo 1.6.2 — não é uma paleta nova para decorar; é a mesma semântica, com um passo a menos de ferramental externo.

> **Armadilha, herdada do Módulo 1.6.2 e válida aqui sem alteração:** sem normalização (o `-n` do `difffolded.pl`, ou a normalização implícita do `jfrconv --diff`), dois perfis com totais de amostra diferentes produzem um gráfico inteiramente numa cor — artefato aritmético, não sinal. E nenhum diferencial sobrevive a cargas ou estados de warm-up diferentes entre as duas coletas.

### 6.3 Matriz de decisão para triagem de incidente

**Tabela 2.6.2-10 — Sintoma → motor → o que procurar**

| Sintoma | Primeiro motor | O que procurar |
|---|---|---|
| CPU alta, causa desconhecida | `cpu` (ou `ctimer` em container) | frame largo com `W_próprio` alto (Módulo 1.6.2, §3) |
| Latência alta, CPU baixa | `wall -t` | `park`/`wait`/I/O dominando; separar on/off-CPU com `jfrconv -s` |
| GC frequente | `alloc` | callsite que gera os bytes (Módulo 2.3.4) |
| Suspeita de contenção de lock | `lock -t` | `synchronized` (`JavaMonitorEnter`) vs. `j.u.c.` (`ThreadPark`) — Tabela 2.6.2-7 |
| Suspeita de contenção nativa/JNI | `--nativelock` | mutex pthread específico |
| Regressão entre deploys | `cpu` em ambos + `jfrconv --diff` | frames vermelhos com delta relevante, não ruído (Tabela 1.6.2-6) |
| Startup lento | `wall -t`, janela curta | `-e wall` é o modo recomendado pela própria documentação oficial para medir tempo de start-up |

### 6.4 Validação de que o ajuste funcionou

Um profile "antes/depois" só é evidência válida se:

1. A carga aplicada nas duas coletas é a mesma (mesmo gerador, mesma intensidade, mesma duração).
2. Ambas as JVMs estão igualmente aquecidas (mesmo tempo de warm-up antes de iniciar a coleta).
3. A contagem de amostras em cada frame comparado sustenta a afirmação (Tabela 2.6.2-6 e Módulo 1.6.2, Tabela 1.6.2-6).
4. A métrica de negócio (throughput, p50/p99/p99.9) confirma a direção que o flame graph sugere — flame graph mostra **onde**, não **quanto** (Módulo 1.6.2, Caso 1).

---

## 7. Hands-on / Laboratório

### Ambiente

| Item | Valor |
|---|---|
| SO / arquitetura | Linux x86-64 (referência); container Linux para exercitar a Seção 5.5 |
| JDK | OpenJDK 25 (Temurin ou equivalente) |
| async-profiler | 4.x (`asprof`, `jfrconv`) — baixar o release Linux x64/arm64 da página de releases oficial |
| Build | `javac`/`java` diretos (sem dependências externas) |
| Recursos mínimos | 4 núcleos dedicados, 2 GB RAM |
| Tempo esperado | ~10 min de execução + 45–60 min de análise |

### `Dockerfile` (`AMBIENTE_LAB = container`)

```dockerfile
FROM eclipse-temurin:25-jdk

ARG ASPROF_VERSION=4.5
RUN apt-get update && apt-get install -y --no-install-recommends curl ca-certificates procps \
 && curl -fsSL -o /tmp/asprof.tar.gz \
      "https://github.com/async-profiler/async-profiler/releases/download/v${ASPROF_VERSION}/async-profiler-${ASPROF_VERSION}-linux-x64.tar.gz" \
 && tar -xzf /tmp/asprof.tar.gz -C /opt \
 && ln -s /opt/async-profiler-${ASPROF_VERSION}-linux-x64/bin/asprof /usr/local/bin/asprof \
 && ln -s /opt/async-profiler-${ASPROF_VERSION}-linux-x64/bin/jfrconv /usr/local/bin/jfrconv \
 && rm -rf /tmp/asprof.tar.gz /var/lib/apt/lists/*

WORKDIR /lab
COPY AsyncProfilerLab.java .
RUN javac AsyncProfilerLab.java

ENTRYPOINT ["java", "AsyncProfilerLab"]
```

```bash
docker build -t lab-2.6.2 .

# Alternativa 1 (Seção 5.5) — capacidades relaxadas:
docker run --rm -it --cpus=4 \
  --security-opt seccomp=unconfined --cap-add SYS_ADMIN \
  lab-2.6.2

# Alternativa 3 (sem capability alguma) — dentro do container:
#   asprof -e ctimer -d 30 -f cpu.html <pid>
```

### Aplicação alvo — quatro hotspots, um por thread

```java
// AsyncProfilerLab.java
import java.util.*;
import java.util.concurrent.locks.LockSupport;

/**
 * Lab: quatro hotspots isolados por papel de thread, para observar cada
 * motor de amostragem apontando um vencedor diferente.
 *
 * Compile: javac AsyncProfilerLab.java
 * Run:     java AsyncProfilerLab &
 * Depois, cada um em sua janela (ou sequencialmente — só existe UMA sessão
 * de profiling ativa por JVM):
 *   asprof -e cpu   -d 30 -f cpu.html   <pid>
 *   asprof -e wall -t -d 30 -f wall.html <pid>
 *   asprof -e alloc -d 30 -f alloc.html <pid>
 *   asprof -e lock  -d 30 -f lock.html  <pid>
 */
public class AsyncProfilerLab {

    static final int N_THREADS = 8;
    static final Object SHARED_MONITOR = new Object();
    static volatile boolean running = true;

    // Hotspot 1 (worker-0): CPU — computação pura, sem alocação, sem I/O.
    static double cpuHotspot() {
        double result = 0;
        for (int i = 1; i <= 200_000; i++) {
            result += Math.sqrt(i) * Math.log(i);
        }
        return result;
    }

    // Hotspot 2 (worker-1): alocação — cresce um ArrayList sem capacidade
    // inicial e junta Strings, gerando churn de objetos de curta duração.
    static String allocHotspot(int id) {
        List<String> parts = new ArrayList<>();
        for (int i = 0; i < 200; i++) {
            parts.add("item-" + id + "-" + i);
        }
        return String.join(",", parts);
    }

    // Hotspot 3 (worker-2): lock — synchronized com seção crítica artificialmente
    // longa, para gerar contenção visível em -e lock.
    static long lockHotspot(long value) {
        synchronized (SHARED_MONITOR) {
            LockSupport.parkNanos(1_000_000); // 1ms segurando o monitor
            return value * 2;
        }
    }

    // Hotspot 4 (worker-3): off-CPU puro — sem lock, sem CPU, só espera.
    // Visível em wall; invisível em cpu/ctimer/itimer; invisível em lock
    // (não é um monitor — é sleep simples).
    static void ioHotspot() throws InterruptedException {
        Thread.sleep(5);
    }

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("worker-0=CPU  worker-1=Alloc  worker-2=Lock  worker-3=I/O-wait");
        Runtime.getRuntime().addShutdownHook(new Thread(() -> running = false));

        List<Thread> threads = new ArrayList<>();
        for (int t = 0; t < N_THREADS; t++) {
            final int role = t % 4;
            Thread worker = new Thread(() -> {
                long counter = 0;
                while (running) {
                    try {
                        switch (role) {
                            case 0 -> cpuHotspot();
                            case 1 -> allocHotspot(role);
                            case 2 -> lockHotspot(counter++);
                            case 3 -> ioHotspot();
                        }
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                }
            }, "worker-" + t + "-role" + role);
            threads.add(worker);
            worker.start();
        }
        for (Thread t : threads) t.join();
    }
}
```

### Roteiro do laboratório

1. **Predição antes de medir.** Para cada um dos quatro modos (`cpu`, `wall -t`, `alloc`, `lock`), escreva qual `worker-N` você espera que domine o gráfico, e por quê. Use a Tabela 2.6.2-2 para justificar.
2. **Coleta.** Rode cada sessão por 30 s (sequencialmente — apenas uma sessão de profiling por JVM). Para o `wall`, rode **uma vez com `-t` e uma vez sem**, e compare os dois HTMLs.
3. **Verificação do erro central deste módulo.** No HTML gerado sem `-t`, confirme: os quatro hotspots ainda aparecem no agregado (a cobertura é a mesma). No HTML gerado com `-t`, confirme: os mesmos quatro hotspots aparecem, agora cada um sob seu próprio frame de thread ao final da stack. **Se o agregado sem `-t` estiver faltando algum dos quatro workers, releia a Seção 4.2 — não deveria faltar.**
4. **Diferencial.** Modifique `lockHotspot` para segurar o monitor por 5 ms em vez de 1 ms, recompile, e gere um novo perfil de `lock`. Rode `jfrconv --diff` entre o antes e o depois e confirme que o frame de `lockHotspot` aparece em vermelho.
5. **Container (opcional, requer Docker).** Repita a coleta de `cpu` dentro do container usando as três alternativas da Seção 5.5, e registre qual delas funcionou sem alteração de configuração do host.

### Critério de sucesso

**Tabela 2.6.2-11 — Rubrica do laboratório**

| Critério | Condição |
|---|---|
| Motor `cpu` | `worker-0` (role CPU) domina; `worker-3` (I/O) ausente ou irrelevante |
| Motor `wall`, sem `-t` | Todos os quatro papéis presentes no agregado — inclusive `worker-3` |
| Motor `wall`, com `-t` | Mesma cobertura, agora atribuível a cada `worker-N` individualmente |
| Motor `alloc` | `worker-1` (role Alloc) domina os bytes |
| Motor `lock` | `worker-2` (role Lock) domina o tempo de espera |
| Diferencial | Frame de `lockHotspot` em vermelho após aumentar o tempo de posse do monitor |
| Predição vs. resultado | Divergências explicadas, não descartadas |

> **Medido:** ordem de grandeza esperada — não resultado pré-coletado. O que a rubrica avalia é o **ranking** (qual worker domina qual gráfico) e a correção do modelo mental sobre `-t`; os percentuais exatos dependem do seu hardware.

---

## 8. Casos Reais

### Caso 1 — a diferença entre "não vejo nada" e "não separei por thread"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sistema.** Gateway de API com um pool de threads HTTP e um pool de workers assíncronos para chamadas a um serviço de terceiros.

**Sintoma.** p99 subindo lentamente ao longo do dia, sem correlação óbvia com deploy. CPU estável e baixa.

**Diagnóstico.** A primeira coleta foi `asprof -e wall -d 60 -f wall.html <pid>`, sem `-t`. O flame graph mostrava um bloco grande em `LockSupport.park`, mas misturado — impossível saber se vinha do pool HTTP (ocioso por natureza, esperando novas conexões) ou do pool de workers (que não deveria ficar ocioso sob a carga observada). A equipe quase descartou a coleta como "inconclusiva".

Refeita com `-t`, a mesma amostragem — nenhum dado novo, apenas reorganizado — mostrou que o `park` estava concentrado nas threads `worker-*`, não nas `http-nio-*`. Causa raiz: um `Semaphore` limitando concorrência para o serviço de terceiros, dimensionado para o tráfego de meses atrás, agora subdimensionado.

**Lição metodológica.** A informação já estava na primeira coleta. `-t` não a criou; só a tornou legível por thread. Confundir "dado ausente" com "dado não separado" custou uma segunda rodada de coleta que não era necessária — só era necessário reprocessar o que já existia com `jfrconv -t` ou reler a saída original filtrando por padrão de nome de thread.

### Caso 2 — `ctimer` como saída, não como concessão

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sistema.** Serviço rodando em cluster Kubernetes multi-tenant, com `seccomp` padrão e sem permissão da plataforma para alterar `PodSecurityPolicy`/`SecurityContext` de workloads em produção.

**Sintoma.** Necessidade recorrente de profiling de CPU para investigar regressões, sem caminho para obter `--cap-add SYS_ADMIN` aprovado pela equipe de plataforma em prazo útil.

**Diagnóstico e decisão.** Em vez de escalar um pedido de exceção de segurança a cada incidente, o time adotou `-e ctimer` como padrão de profiling de CPU nesse cluster. A perda (ausência de stacks de kernel) era irrelevante para o tipo de investigação feita — hot paths de código de aplicação e de bibliotecas, não de syscalls do kernel. A resolução de 10 ms (jiffy do kernel do cluster) também não comprometeu a granularidade necessária para identificar os hotspots que motivavam as investigações.

**Lição metodológica.** A hierarquia "`cpu` é sempre melhor, `ctimer`/`itimer` são fallback inferior" é válida **apenas** quando stacks de kernel ou resolução sub-jiffy importam para a pergunta em questão. Quando não importam, adotar `ctimer` como primeira escolha — não como último recurso — remove uma dependência inteira (aprovação de mudança de postura de segurança) do processo de diagnóstico.

---

## 9. Anti-patterns

### Anti-pattern 1 — Tratar `-t` como pré-condição para ver threads bloqueadas

```bash
# Modelo mental ERRADO: "sem -t, o wall não vê threads bloqueadas"
asprof -e wall -d 30 -f wall.html <pid>
# ERRADO concluir que este comando "não conta" threads paradas.
# Ele conta — só não separa por thread. Ver Seção 3.3 e 4.2.
```

Corrigido pela Seção 3.3 deste módulo — o achado bloqueante original desta reescrita.

### Anti-pattern 2 — Só profiling de CPU quando o sistema está lento com CPU baixa

```bash
# ERRADO: única lente é cpu, quando o sintoma já indica que a CPU não é o gargalo
asprof -e cpu -d 30 -f cpu.html <pid>
# Resultado: flame graph vazio ou dominado por idle — não há hotspot de CPU
# porque o problema não é de CPU.

# CORRETO: partir de wall quando a causa é desconhecida
asprof -e wall -t -d 30 -f wall.html <pid>
```

### Anti-pattern 3 — Presumir a capability errada para o problema de container errado

```bash
# ERRADO: tratar SYS_PTRACE como solução universal para "profiling não funciona em container"
docker run --cap-add=SYS_PTRACE myapp    # resolve attach, não resolve perf_event_open

# CORRETO: diagnosticar qual dos dois mecanismos está falhando (Seção 4.4)
# antes de conceder qualquer capability.
```

### Anti-pattern 4 — Differential sem normalização

```bash
# ERRADO
perl difffolded.pl before.collapsed after.collapsed | perl flamegraph.pl > diff.svg
# Sem -n, totais de amostra diferentes tingem o gráfico inteiro de uma cor.

# CORRETO
perl difffolded.pl -n before.collapsed after.collapsed | perl flamegraph.pl > diff.svg
# ou, na via nativa (4.4+): jfrconv --diff já normaliza internamente.
```

### Anti-pattern 5 — Profiling de curta duração ou sem carga representativa

```bash
# ERRADO: 5 segundos, ou sem carga real aplicada
asprof -e cpu -d 5 -f x.html <pid>

# CORRETO: duração compatível com a variação do workload (mínimo ~60s para a
# maioria dos casos; janelas maiores para padrões intermitentes), com carga
# realista aplicada durante a coleta inteira.
```

### Anti-pattern 6 — Ignorar a contagem de amostras de um frame estreito

Um frame de 0,3% de largura num perfil com poucos milhares de amostras carrega erro relativo alto (Módulo 1.6.2, Tabela 1.6.2-6). Tratá-lo como sinal — "otimizei o frame de 0,3% e o throughput não mudou, o profiler está errado" — inverte a causa: o profiler nunca prometeu precisão naquela faixa; a rubrica sempre foi ler a contagem de amostras antes de agir.

---

## 10. Checklist Operacional

**Antes de perfilar**

- [ ] O sintoma foi caracterizado (CPU alta? CPU baixa com latência alta? GC frequente? contenção suspeita?) — isso decide o motor de partida (Seção 6.1).
- [ ] A versão do `asprof` foi conferida (`asprof -v`) e é 3.x+.
- [ ] Se o alvo está em container: qual das três alternativas da Seção 5.5 será usada, e por quê.
- [ ] Existe carga representativa disponível para durar toda a janela de coleta.

**Durante a coleta**

- [ ] Apenas uma sessão de profiling ativa por JVM (sessões concorrentes falham).
- [ ] `-t` habilitado sempre que há mais de um papel de thread na aplicação.
- [ ] Duração mínima de ~60 s, maior se o padrão suspeito for intermitente.
- [ ] Para comparação antes/depois: mesma carga, mesmo tempo de warm-up nas duas coletas.

**Ao analisar**

- [ ] A contagem de amostras do frame relevante foi conferida antes de qualquer afirmação quantitativa.
- [ ] O estado da thread foi mapeado ao evento JFR correto (Tabela 2.6.2-7), não assumido por nome.
- [ ] Se o resultado "não bateu" com a expectativa, a primeira hipótese é revisar o modelo mental sobre a flag usada — não descartar a coleta (Seção 1).

**Ao validar uma correção**

- [ ] Diferencial gerado com normalização (`-n` ou `jfrconv --diff`).
- [ ] Métrica de negócio (throughput, p50/p99/p99.9) conferida ao lado do flame graph — o gráfico mostra onde, não quanto.
- [ ] Nenhum frame novo apareceu em amarelo/vermelho como efeito colateral não previsto da mudança.

---

## 11. Deep Dive

### 11.1 O que a JEP 435 revela sobre o futuro do profiling em HotSpot

Embora retirada, a JEP 435 deixou um mapa preciso das lacunas que qualquer sucessora terá que fechar: uma API pública com cabeçalho estável (`profile.h`), uso seguro fora de manipulador de sinal (o modo síncrono, chamável de uma thread dedicada — o padrão de implementação do JFR moderno), informação de nível de compilação por frame, e frames nativos em qualquer posição da pilha. A motivação oficial da proposta cita o próprio async-profiler como um dos consumidores que mais se beneficiaria de uma API assim — o que situa este módulo, involuntariamente, como um interessado direto no desfecho dessa discussão. Caso uma proposta sucessora avance em versão posterior ao JDK 25, ela deve ser tratada, num módulo futuro, com o callout `> **Pós-baseline:**`.

### 11.2 Latência por método com `--trace` (Method Tracing)

Além dos motores de amostragem cobertos na Seção 3, versões recentes da série 4.x adicionam instrumentação **dirigida por método** para latência de chamadas individuais:

```bash
# Rastreia todas as chamadas a um método específico com latência ≥ 50ms:
asprof --trace com.empresa.PaymentService.charge:50ms -f trace.jfr -d 120 <pid>
```

Isso não é amostragem estatística — é instrumentação do método (via redefinição de bytecode), então tem overhead proporcional ao número de vezes que o método é chamado, não ao tempo total de execução. Use para métodos de fronteira (entrada de um caso de uso, chamada a um serviço externo) onde a pergunta é "quais invocações específicas foram lentas", não "onde o tempo agregado vai".

> **Específico de versão:** funcionalidade de rastreamento de latência por método consolidada ao longo da série 4.x (`--trace`, limiar por método). Ao atribuir uma sessão de profiling em produção a esta técnica, confira `asprof -v` contra o CHANGELOG do release instalado — a granularidade de opções (`--ratelimit` por categoria, por exemplo) mudou entre versões menores dentro da própria série 4.x.

### 11.3 `nativemem`: vazamento fora do heap Java

```bash
asprof --nativemem 1m --nofree -f natmem.jfr -d 300 <pid>
jfrconv --total --nativemem --leak natmem.jfr leak.html
```

Intercepta `malloc`/`calloc`/`realloc`/`free` e casa alocações com suas liberações; o que sobra ao final da janela (descontando os últimos ~10% da janela, para não penalizar alocações recentes que ainda não tiveram chance de ser liberadas) é a superfície candidata a vazamento nativo — relevante para JNI, bibliotecas nativas carregadas via FFM/JNI, e buffers diretos geridos fora do controle do GC.

### 11.4 Multiplexação de contadores de PMU

Hardware real tem um número finito de registradores de contagem de performance (tipicamente 4–8 de propósito geral por core, dependendo da microarquitetura). Pedir mais eventos de hardware simultâneos do que registradores disponíveis força o kernel a fazer *time-multiplexing* — alternar quais contadores estão fisicamente ativos — e a extrapolar o valor total a partir da fração do tempo em que cada um esteve realmente contando. O async-profiler aplica essa correção de escala automaticamente, mas o efeito prático é: quanto mais eventos de PMU você combina numa sessão (`cache-misses`, `branch-misses`, `cycles` simultâneos, por exemplo), maior a variância de cada estimativa individual. Para investigação de cache/branch misses de alta confiança, prefira sessões com um único evento de hardware por vez.

### 11.5 Profiling contínuo

```bash
# Grava um novo arquivo JFR a cada hora, rotacionando por timestamp:
asprof --loop 1h -e cpu -f "/var/log/profiles/app-%t.jfr" <pid>
```

`--loop` habilita profiling contínuo de baixo overhead — o padrão operacional por trás de ferramentas como Pyroscope, Datadog Continuous Profiler e Parca (Pilar 6, cross-ref Módulo 1.6.1). O ponto de atenção: o padrão de nome do arquivo **precisa** incluir `%t` (timestamp) ou `%n` (sequência); sem isso, cada iteração sobrescreve a anterior e o histórico se perde silenciosamente.

---

## 12. Exercícios

**Básico**

1. Sem consultar o texto: o que exatamente `-t`/`--threads` faz no async-profiler? O que ele **não** faz?
2. Liste os três motores de amostragem de CPU do async-profiler e uma razão para escolher cada um.
3. Que evento JFR corresponde a uma thread esperando um `ReentrantLock`? E a uma esperando um `synchronized`?

**Intermediário**

4. **Por que**: por que nenhum dos motores de amostragem do async-profiler (`cpu`, `itimer`, `ctimer`, `wall`) sofre viés de safepoint, ainda que sejam mecanicamente diferentes entre si?
5. Você está investigando uma aplicação em container com `seccomp` padrão e sem permissão para alterar a configuração de segurança do pod. Quais das três alternativas da Seção 5.5 estão disponíveis para você, e qual você escolheria primeiro? Justifique.
6. Um flame graph diferencial, gerado sem `-n`/normalização, aparece inteiramente vermelho. O que isso realmente prova sobre a mudança de código entre as duas versões?

**Avançado**

7. **O que aconteceria se**: um profiler hipotético tentasse implementar o modo `wall` usando apenas `perf_event_open` com um contador por thread (a técnica do modo `cpu`), sem o coletor de varredura descrito na Seção 4.2? Ele conseguiria ver threads bloqueadas em `Object.wait()`? Justifique a partir do mecanismo de entrega de sinal.
8. A JEP 435 propôs `AsyncGetStackTrace` para substituir o uso informal de `AsyncGetCallTrace`. Cite duas limitações concretas de AGCT que a proposta endereçava, e explique por que a retirada da JEP não torna essas limitações menos reais hoje.
9. Projete uma sessão de profiling única (um comando `asprof`) capaz de responder simultaneamente "onde a CPU é consumida" e "onde há contenção de lock", produzindo um único arquivo para análise posterior. Que formato de saída é obrigatório, e por quê?

<details>
<summary>Gabarito</summary>

1. `-t` acrescenta, ao final de cada stack trace coletada, um frame que identifica a thread de origem — permitindo separar a saída por thread. Ele **não** decide quais threads são amostradas; isso é decidido pelo motor de amostragem escolhido (`-e`). No modo `wall`, todas as threads já são amostradas com ou sem `-t`.

2. `cpu` (perf_events): quando há acesso irrestrito a `perf_events` e se quer a maior resolução e stacks de kernel. `itimer`: quando `perf_events` e `ctimer` não estão disponíveis (notavelmente macOS). `ctimer`: em Linux sem acesso a `perf_events` (container com seccomp, `perf_event_paranoid` restrito), como alternativa mais justa que `itimer` na distribuição de sinal entre threads, ao custo de não ter stacks de kernel.

3. `ReentrantLock` (e demais `j.u.c.locks`, e pools como HikariCP): `jdk.ThreadPark`. `synchronized`: `jdk.JavaMonitorEnter`.

4. Porque nenhum dos quatro depende de a thread atingir um safepoint para ser observada. Os três motores de CPU capturam via um sinal (de hardware, de `setitimer`, ou de `timer_create`) entregue diretamente à thread, processado por `AsyncGetCallTrace` a partir do manipulador de sinal — em qualquer ponto da execução. O modo `wall` nem usa sinal: visita ativamente cada thread da lista da JVM a cada intervalo. Nenhum dos dois mecanismos passa pela lógica de safepoint do HotSpot, que é exatamente o que causa viés em profilers mais antigos.

5. Disponíveis: `--fdtransfer` (se houver algum processo/host com acesso a `perf_events` que possa rodar o helper) e `-e ctimer` (não exige nenhuma mudança de configuração do container). Indisponível, por hipótese do enunciado: relaxar capacidades/seccomp. Escolha razoável: `-e ctimer` primeiro, por não depender de nenhum processo externo nem de coordenação com outra equipe — e por ser suficiente para a maioria dos diagnósticos de hot path em código de aplicação, que não dependem de stacks de kernel.

6. Isoladamente, quase nada sobre o código — prova que os dois perfis têm totais de amostra diferentes (por exemplo, durações de coleta diferentes, ou cargas de intensidades diferentes), o que tinge o gráfico inteiro numa única cor por artefato aritmético. Sem normalização, a cor deixa de refletir mudança relativa por frame e passa a refletir a diferença global de escala entre as duas coletas.

7. Não conseguiria. Um contador de `perf_event_open` por thread só gera uma interrupção/sinal quando aquele contador (por exemplo, ciclos de CPU consumidos) atinge o limiar configurado — e uma thread em `Object.wait()` não está consumindo ciclos de CPU, logo o contador dela nunca estoura, e o sinal nunca é entregue. É exatamente o motivo pelo qual o `wall` usa um mecanismo estruturalmente diferente (varredura ativa da lista de threads, Seção 4.2) em vez de reaproveitar a infraestrutura de sinal do modo `cpu`.

8. Duas limitações citáveis: (a) AGCT é uma API interna não exportada em nenhum header público, sem garantia formal de estabilidade entre versões do HotSpot; (b) AGCT não informa se um frame compilado está inlinado nem seu nível de compilação (C1/C2), e não recupera frames nativos que precedem frames Java na pilha. A retirada da JEP não torna essas limitações menos reais porque elas são propriedades da API atualmente em uso (AGCT) — a JEP apenas propunha substituí-la; sem uma sucessora aprovada, o ecossistema de profilers, incluindo o async-profiler, continua dependendo exatamente da mesma API interna com as mesmas lacunas.

9. `asprof -e cpu --lock 10ms -o jfr -f profile.jfr -d 60 <pid>` (ou equivalentemente combinando com `-e cpu,lock`). O formato de saída obrigatório é **JFR** — é o único formato do async-profiler que suporta múltiplos tipos de evento numa mesma gravação; HTML e collapsed exigem uma sessão (ou uma conversão filtrada) por evento.

</details>

---

## 13. Resumo Executivo

- O modo `wall` amostra **todas** as threads (running, sleeping, blocked) por definição — essa é a própria definição do modo, não um efeito de alguma flag.
- `-t`/`--threads` separa a saída **por thread**, acrescentando um frame de thread ao final de cada stack; não altera quais threads são amostradas.
- Os três motores de CPU (`cpu`, `itimer`, `ctimer`) evitam viés de safepoint igualmente, por construção — a diferença entre eles é sobre disponibilidade de ambiente, stacks de kernel e distribuição de sinal entre threads, não sobre viés de safepoint.
- `asprof` é o binário nativo atual (série 3.x+); `profiler.sh` descreve a distribuição de séries anteriores à 3.0.
- Profiling em container tem três soluções reais e independentes: relaxar capacidades/seccomp (`SYS_ADMIN`/`CAP_PERFMON` para `perf_events`; `SYS_PTRACE` é um mecanismo separado, relacionado ao attach, não a `perf_events`), `--fdtransfer` (delega a abertura do descritor a um processo privilegiado), e `-e ctimer` (não usa `perf_events`, sem stacks de kernel).
- O modo `lock` do async-profiler cobre tanto contenção de `synchronized` (`jdk.JavaMonitorEnter`) quanto de `j.u.c.locks` (`jdk.ThreadPark`) na mesma categoria de evento.
- A JEP 435 ("Asynchronous Stack Trace VM API") propôs `AsyncGetStackTrace` como API nova para **substituir** o uso informal de `AsyncGetCallTrace`; seu status atual é **Closed/Withdrawn** — é contexto histórico, não uma API disponível no baseline.
- Differential flame graphs exigem normalização para produzir sinal, seja pela via clássica (`difffolded.pl -n`) ou pela nativa (`jfrconv --diff`, 4.4+); a semântica de cor é a mesma nas duas: vermelho cresceu, azul encolheu, amarelo é frame novo.
- Toda afirmação quantitativa sobre um frame exige conferir a contagem de amostras antes — a mesma disciplina estatística do Módulo 1.6.2 se aplica integralmente aqui.

---

## 14. Próximo Módulo

O Módulo 2.6.3 (Heap Dump Analysis) muda o eixo de observação: em vez de amostras temporais de onde o tempo/memória vão, ele trabalha com um **snapshot completo** do heap — todo objeto vivo, todo caminho de retenção, num único ponto no tempo. Onde este módulo respondeu "onde o código aloca" (via `-e alloc`), o 2.6.3 responde "o que está sendo retido, e por quê" — a pergunta que o profiling de alocação sozinho não resolve quando o problema não é taxa de alocação, mas retenção indevida (um `Map` que cresce sem limite, um listener nunca removido). As duas técnicas — profiling de alocação e análise de heap dump — resolvem metades complementares do mesmo tipo de incidente de memória.

### Leitura adicional canônica

- **async-profiler — repositório oficial** ([github.com/async-profiler/async-profiler](https://github.com/async-profiler/async-profiler)): fonte primária para toda sintaxe de comando citada neste módulo; `docs/ProfilingModes.md`, `docs/ProfilerOptions.md`, `docs/ProfilingInContainer.md`, `docs/Troubleshooting.md`, `docs/CpuSamplingEngines.md` e `docs/ConverterUsage.md` foram consultados diretamente na preparação deste texto.
- **JEP 435 — "Asynchronous Stack Trace VM API"** ([openjdk.org/jeps/435](https://openjdk.org/jeps/435)): proposta retirada (Closed/Withdrawn); leitura de contexto histórico sobre as limitações de `AsyncGetCallTrace`.
- **Nitsan Wakart — "Why (Most) Sampling Java Profilers Are Fricking Broken"**: a análise original do viés de safepoint que motivou o desenho do async-profiler.
- **Brendan Gregg — Flame Graphs** ([brendangregg.com/flamegraphs.html](https://www.brendangregg.com/flamegraphs.html)): origem da técnica de visualização e dos scripts `FlameGraph` usados no differential clássico (Módulo 1.6.2).
- **Módulo 1.6.1** (JFR e async-profiler) e **Módulo 1.6.2** (Flame Graphs): pré-requisitos diretos; este módulo assume e estende o vocabulário e as tabelas de mapeamento evento→estado ali construídas.

---

## Changelog da Reescrita

Este módulo foi integralmente reescrito a partir de uma versão auditada com veredito **PRECISA REESCRITA**. Mudanças aplicadas, motivo, e severidade do achado original:

- **[Bloqueante]** Corrigida a afirmação de que `-t` no modo `wall` é o que faz o async-profiler amostrar todas as threads. O modo `wall` amostra todas as threads (running, sleeping, blocked) **por definição**, independentemente de `-t`; `-t` apenas separa a saída por thread. Este era o erro no próprio mecanismo central que o módulo deveria ensinar — tratado como critério de aceite desta reescrita (Seções 2, 3.3, 4.2, e reforçado no laboratório da Seção 7).
- **[Bloqueante]** Declarada explicitamente, no cabeçalho, a versão-piso do async-profiler (3.x+, testado com 4.5). A versão original não declarava nenhuma versão, violando o padrão mínimo de qualidade da Camada 8 do meta-prompt.
- **[Bloqueante]** Substituídas as 23 ocorrências de `profiler.sh` por `asprof`, com uma nota de versão explicando a transição (Seção 4.1) em vez de apenas trocar o nome silenciosamente.
- **[Bloqueante]** Reescrita a seção de containers: adicionadas as três alternativas reais (relaxar capacidades, `--fdtransfer`, `-e ctimer`) e corrigida a capability atribuída — o texto original recomendava `SYS_PTRACE` para o problema de `perf_event_open`, quando a capability correta, segundo a documentação oficial, é `SYS_ADMIN` (ou `CAP_PERFMON` em kernels 5.8+); `SYS_PTRACE` foi mantida no texto, mas reposicionada corretamente como relacionada ao mecanismo de *attach*, não a `perf_events` (Seção 4.4 e 5.5).
- **[Bloqueante]** Corrigida a referência à JEP 435: título correto ("Asynchronous Stack Trace VM API"), natureza correta da proposta (API nova, `AsyncGetStackTrace`, para **substituir** o uso informal de `AsyncGetCallTrace` — não para "padronizar" AGCT), e status explícito conferido em `openjdk.org/jeps/435`: **Closed/Withdrawn**. Tratada como contexto histórico (Seção 3.4 e 11.1), não como funcionalidade disponível.
- **[Importante]** Todo percentual de overhead ou de viés de safepoint foi rotulado como "ordem de grandeza ilustrativa — meça no seu ambiente" (Seções 3.1, 3.5, laboratório), ou removido quando não sustentável por uma fonte primária.
- **[Importante]** Resolvida a contradição interna sobre semântica de cor em flame graphs. A versão original afirmava, na mesma seção, que a cor é "geralmente aleatória" e, mais adiante, que verde/vermelho indicam melhora/piora no differential. A versão corrigida adota a semântica documentada oficialmente para o differential nativo do `jfrconv` (vermelho = cresceu, azul = encolheu, amarelo = frame novo — Seção 6.2), consistente com a convenção já estabelecida no Módulo 1.6.2 para o differential clássico.
- **[Importante]** Os dois War Stories foram rotulados como "caso composto para fins didáticos, baseado em padrões recorrentes" (Seção 8), conforme o Protocolo de Veracidade da Camada 8.
- **[Importante]** Corrigida a descrição de `--filter` (Seção 5.2, Tabela 2.6.2-3): o texto original o descrevia como filtro por padrão de nome de thread (`--filter "http-nio-*"`); a documentação oficial define `--filter` como filtro por **id numérico** de thread no modo wall. Filtragem por nome, quando necessária, é feita com `-I`/`-X` sobre o texto já coletado.
- **[Refinamento]** Reestruturado para as 14 seções da Camada 6 (o original tinha 11), com Checklist Operacional, Deep Dive, objetivos de aprendizagem, checkpoints intermediários e callouts padronizados sem emoji adicionados. Densidade expandida de 2.337 para o alvo de 9.000–12.000 palavras da Camada 0, com conteúdo novo verificado contra a documentação oficial (motor `ctimer`, native lock profiling, `nativemem`, differential nativo via `jfrconv --diff`, mapeamento evento→estado de thread, multiplexação de contadores de PMU) — não preenchimento.
