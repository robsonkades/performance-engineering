# Módulo 1.1.1 — Metodologia de Performance Engineering: O Ciclo Medir-Analisar-Otimizar

> **Pré-requisitos:** nenhum — este é o módulo inicial do curso.
> **Tempo estimado:** 3–4 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo não vêm de um incidente específico: são derivados do modelo de filas da Seção 3 a partir de premissas declaradas, de forma que você possa refazer a aritmética inteira. Casos públicos com citação aparecem na Seção 14.

Um serviço de checkout roda em 6 pods atrás de um load balancer, servindo ~50.000 req/min agregados (833 req/s, ou ~139 req/s por pod). O SLO é `p99 < 200 ms`; a linha de base histórica é 180 ms.

Após um deploy rotineiro, o p99 subiu para 420 ms. A equipe concluiu, sem medir, que "o banco de dados estava lento" — afinal, o serviço fazia queries, e queries são lentas. Um DBA ajustou dois índices e o deploy correspondente subiu. O p99 caiu para 185 ms. O incidente foi fechado.

Três semanas depois o problema retornou, com o mesmo comportamento. Desta vez a equipe gravou um JFR de 2 minutos e olhou os eventos de contenção de monitor. O deploy original havia introduzido um coletor de métricas com um método `synchronized` que copiava e ordenava uma `ArrayList` **que nunca era truncada** — operação O(n log n) — a cada requisição.

O detalhe que explica os dois episódios: a lista zera quando o pod reinicia. O custo do `sort` cresce com o *uptime* do pod, e com ele a utilização do lock:

**Tabela 1.1.1-1 — Degradação em função do uptime do pod** (λ = 139 req/s por pod; p99 previsto pelo modelo M/M/1 da Seção 3, somado aos ~180 ms de latência base do endpoint)

| Uptime | Amostras na lista | Custo do `sort` (ordem de grandeza) | ρ do lock | p99 previsto |
|---|---|---|---|---|
| 1 min | ~8.300 | ~0,7 ms | 0,10 | ~185 ms |
| 4 min | ~33.000 | ~3,5 ms | 0,49 | ~210 ms |
| 7 min | ~58.000 | ~6,3 ms | 0,88 | ~420 ms |
| 9 min | ~75.000 | ~8,3 ms | **> 1** | fila cresce sem limite |

O lock satura quando o `sort` passa de `1 / 139 req/s = 7,2 ms`, o que ocorre por volta dos 8 minutos de uptime. **Os índices do DBA nunca fizeram nada.** O que derrubou o p99 para 185 ms foi o rolling deploy que os acompanhou: ele reiniciou os pods e zerou as listas. A melhora era o relógio voltando a zero, não a correção funcionando.

Observe também por que ninguém detectou um vazamento: 139 req/s × ~24 bytes por elemento é ~3,3 KB/s, ou ~12 MB por hora. O heap nunca deu sinal.

Custo total: quatro dias de engenharia distribuídos em duas investigações, um DBA desnecessariamente envolvido, e mudanças de schema em produção difíceis de reverter.

**Esse padrão — hipótese sem medição, e "validação" por coincidência temporal — é o problema que a metodologia de performance engineering existe para eliminar.**

### Por que isso importa

Performance engineering é uma disciplina de engenharia com método definido. Sem método, investigações de performance degeneram em:

- **Cargo cult tuning:** copiar flags de JVM de posts de blog sem entender o workload.
- **Otimização por opinião:** "acho que o GC é o problema", sem evidência.
- **Whack-a-mole:** resolver um gargalo para revelar outro, sem modelo do sistema inteiro.
- **Falso positivo por coincidência:** a mudança e a melhora aconteceram juntas, logo a mudança causou a melhora.

O método correto teria identificado o lock em 15 minutos, no primeiro incidente.

### Impacto real em produção

**Tabela 1.1.1-2 — Custo típico de cada falha metodológica**

| Falha metodológica | Consequência |
|---|---|
| Sem baseline documentado | Não se sabe se a otimização funcionou; rollback baseado em sentimento |
| Hipótese sem observação | A investigação converge para o componente mais *familiar*, não para o mais *provável* |
| Validação por coincidência temporal | Correções falsas entram no runbook e são repetidas em incidentes futuros |
| Média em vez de percentis | SLOs de latência violados sem que alertas disparem |
| Load test com coordinated omission | Capacidade real **superestimada**; impacto de picos de latência subestimado em ordem de 5–10× |
| Múltiplas variáveis por iteração | Causa raiz não identificada; regressões impossíveis de reverter seletivamente |

### Sintomas comuns de ausência de metodologia

- Incidentes de performance com MTTR > 4 horas.
- Otimizações que "funcionaram" mas ninguém sabe por quê.
- Discussões de tuning baseadas em opiniões divergentes, sem dados que resolvam o debate.
- Benchmarks que "provam" uma coisa em staging e outra em produção.

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**Performance Engineering** é a aplicação sistemática do método científico para entender, medir e melhorar o comportamento temporal de sistemas de software sob carga definida.

**Latência** (tempo de residência, `R`): tempo decorrido entre o início de uma operação e sua conclusão, medido do ponto de vista do cliente. Inclui tempo de processamento, espera em fila, I/O e overhead de rede.

**Throughput** (`λ`): volume de trabalho concluído por unidade de tempo (req/s, transações/s, bytes/s). Relacionado à latência pela Lei de Little (Seção 3).

**SLO (Service Level Objective)**: afirmação quantificada da forma `[métrica] [operador] [valor] sob [contexto de medição]`. É o contrato de performance que orienta toda decisão de otimização.

**Baseline**: medição documentada do estado atual do sistema sob condições controladas e reproduzíveis. Referência obrigatória para qualquer comparação.

**Hot path**: sequência de código executada com alta frequência ou que consome fração dominante do tempo de CPU. A Lei de Amdahl determina quais hot paths valem a pena otimizar.

### Terminologia técnica

**Tabela 1.1.1-3 — Vocabulário mínimo**

| Termo | Significado preciso |
|---|---|
| **p99** | 99º percentil: 99% das requisições são mais rápidas que este valor |
| **Jitter** | Variância na latência; `p99 − p50` é uma métrica de jitter |
| **Saturação** | Ponto em que um recurso está 100% utilizado e requisições começam a enfileirar |
| **Gargalo** | Recurso que mais limita o throughput do sistema naquele instante |
| **Allocation pressure** | Taxa de alocação de objetos que pressiona o GC a coletar com frequência |
| **Safepoint** | Ponto de parada global da JVM para operações de GC ou introspeção |
| **Coordinated omission** | Viés em medições de latência causado por geradores de carga que desaceleram quando o servidor desacelera |

### Conceitos-base: observar vs. medir

Esses dois termos são frequentemente usados como sinônimos. Não são.

**Observar** é coletar dados qualitativos sobre o comportamento do sistema:

- Onde o tempo está sendo gasto? (flame graph)
- Quais recursos estão saturados? (CPU, memória, I/O, locks)
- Que padrão de GC está ocorrendo? (GC log)

Ferramentas de observação: JFR, async-profiler, `jcmd`, GC unified log.

**Medir** é quantificar um fenômeno específico com precisão estatística suficiente para tomar uma decisão de engenharia:

- Qual é a distribuição completa de latência deste endpoint?
- Qual o throughput máximo sustentável antes de saturar?
- Quanto tempo exatamente esta função consome por chamada?

Ferramentas de medição: JMH (microbenchmarks), Gatling/k6 (load tests), HdrHistogram (distribuições).

> **Armadilha:** um flame graph te diz *onde* o tempo está sendo gasto (observação). Ele não te diz *quanto* tempo seria economizado se você otimizasse aquele caminho. Para isso você precisa de um benchmark controlado antes e depois.

### O ciclo de seis fases

**Figura 1.1.1-1 — O ciclo metodológico**

```mermaid
flowchart TD
    A["1. Definir SLO<br/>───────────────<br/>O que é rápido o suficiente?<br/>p99 &lt; 200ms @ 1000 req/s"]
    B["2. Observar<br/>───────────────<br/>Que recursos o sistema consome?<br/>Onde o tempo vai? (JFR, flame graph)"]
    C["3. Formular hipótese<br/>───────────────<br/>Por que está devagar?<br/>Hipótese específica e falsificável"]
    D["4. Medir<br/>───────────────<br/>Quantificar com precisão<br/>p50/p99/p99.9 + throughput"]
    E["5. Otimizar<br/>───────────────<br/>UMA mudança por vez<br/>Documentar o que mudou"]
    F["6. Validar<br/>───────────────<br/>SLO atingido?<br/>Regressão introduzida?"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|"SLO atingido<br/>sem regressão"| G["Encerrar iteração<br/>Documentar baseline final"]
    F -->|"SLO não atingido"| B
    F -->|"Regressão detectada"| E
```

**Por que a ordem importa:**

**Tabela 1.1.1-4 — Consequência de pular cada fase**

| Fase pulada | Consequência concreta |
|---|---|
| SLO não definido | Você não sabe quando parar. Toda otimização vira projeto sem fim. |
| Observação pulada | Hipótese é folclore. Você otimiza o que parece lento, não o que é. |
| Hipótese mal formulada | Medição é aleatória. Você coleta dados sem saber o que procura. |
| Medição imprecisa | Otimização pode não ter feito nada — ou degradado algo que você não mediu. |
| Validação omitida | Você não sabe se funcionou. Regressões entram em produção sem serem detectadas. |

---

## 3. Base Teórica

### Lei de Amdahl: filtro de esforço

A Lei de Amdahl estabelece o ganho máximo teórico ao eliminar completamente uma fração `p` do tempo total:

```
Speedup_max = 1 / (1 - p)
```

**Uso correto: filtro de descarte, não motivação.**

**Tabela 1.1.1-5 — Amdahl como critério de triagem (SLO exige 2×)**

| Hot path identificado | % do tempo total | Ganho máximo teórico | Vale otimizar? |
|---|---|---|---|
| Logging síncrono | 8% | 1,087× | Não — máximo é 8,7% de ganho |
| Serialização JSON | 25% | 1,33× | Não — máximo é 33% de ganho |
| Queries N+1 ao banco | 60% | 2,5× | Sim — pode atingir 2× |
| Lock em `MetricsCollector` | 71% | 3,45× | Sim — potencial de 3×+ |

> **Armadilha:** a Lei de Amdahl assume que a parte não otimizada permanece constante. Em sistemas reais, otimizações deslocam o gargalo: após resolver o lock, o banco de dados (que antes não era gargalo) passa a dominar. **Cada iteração requer nova observação.**

### Lei de Little: throughput, concorrência e latência

A Lei de Little conecta três grandezas de qualquer sistema em fila de espera:

```
N = λ × R
```

Onde:

- `N` = número de requisições em andamento (concorrência)
- `λ` = throughput (req/s)
- `R` = tempo de residência, isto é, a latência total (segundos)

`R` decompõe-se em `R = W + S`, onde `W` é a espera em fila e `S` o tempo de serviço. Esta notação é usada de forma consistente nos módulos 1.1.1 a 1.1.3; o Módulo 1.1.3 deriva a lei formalmente e explora suas três formas.

**Implicação direta para sizing.** Se seu serviço tem latência de 200 ms e você precisa de 500 req/s:

```
N = 500 req/s × 0,200 s = 100 requisições em andamento simultâneas
```

Você precisa de pelo menos 100 threads (ou equivalente em virtual threads) para sustentar esse throughput. Um pool menor cria fila — aumentando `R`, que aumenta o `N` necessário, em espiral.

**Uso diagnóstico:** se `N` aumenta mas `λ` não aumenta, `R` está crescendo — há um gargalo interno.

### Distribuição de latência: por que médias mentem

Considere dois serviços com a mesma latência **média** de 50 ms:

```
Sistema A (distribuição estreita):
  p50:    48 ms
  p90:    51 ms
  p99:    55 ms
  p99.9:  60 ms
  máx:    70 ms

Sistema B (distribuição de cauda pesada):
  p50:    20 ms
  p90:    30 ms
  p99:    200 ms   ← 1% das requisições
  p99.9:  800 ms   ← 0,1%
  máx:    2.000 ms
  média:  ~50 ms   ← idêntica ao Sistema A
```

Em um serviço com 10.000 req/s, o Sistema B penaliza 100 usuários/segundo com latência ≥ 200 ms e 10 usuários/segundo com latência ≥ 800 ms.

**Regra deste curso:** toda medição de latência apresenta p50, p90, p99, p99.9 e máximo. SLOs baseados em média serão sistematicamente violados sem alertas. O Módulo 1.1.2 aprofunda a estatística.

### Relação entre utilização e latência (teoria de filas M/M/1)

Para um recurso com utilização `ρ` (proporção do tempo ocupado) e tempo de serviço `S`:

```
W = (ρ / (1 - ρ)) × S      ← espera em fila
R = W + S = S / (1 - ρ)    ← latência total
```

**Tabela 1.1.1-6 — Custo da utilização (modelo M/M/1)**

| Utilização `ρ` | Espera `W` (múltiplo de S) | Latência total `R` (múltiplo de S) |
|---|---|---|
| 50% | 1,0× | 2,0× |
| 70% | 2,3× | 3,3× |
| 80% | 4,0× | 5,0× |
| 90% | 9,0× | 10,0× |
| 95% | 19,0× | 20,0× |
| 99% | 99,0× | 100× |

As duas colunas respondem perguntas diferentes e são confundidas com frequência: a primeira é quanto o recurso *faz você esperar*; a segunda é quanto tempo a requisição *leva no total*. O Módulo 1.1.3 usa a segunda coluna como referência para as zonas seguras de utilização.

**Implicação operacional:** um servidor de CPU a 90% de utilização não é "10% de folga" — é latência total 10× o tempo de serviço, ou 5× a de um sistema a 50%. SLOs de latência exigem manter utilização de recursos críticos abaixo de 70–75%, não 95%.

> **Insight:** foi exatamente esta tabela que produziu a Tabela 1.1.1-1. Com o `sort` como tempo de serviço `S` do lock e `ρ = λ × S`, a explosão do p99 aos 7 minutos de uptime não é uma observação — é uma previsão. Um modelo que prevê o sintoma antes de você medi-lo é o que distingue diagnóstico de adivinhação.

---

## 4. Funcionamento na JVM

### Como a JVM impacta a medição

A JVM introduz cinco fontes de não-determinismo que tornam medições de performance fundamentalmente diferentes das de C/C++.

**1. Compilação em camadas (tiered compilation)**

```
Código novo → interpretado (tier 0) → C1 (tier 3) → C2 (tier 4)
                                       compilação rápida     compilação otimizada
                                       com profiling         inlining, escape analysis
```

O mesmo código tem performance drasticamente diferente nos primeiros segundos vs. após aquecimento. Medir sem warmup adequado é medir o interpretador.

> **Específico de versão (JDK 17–25, inalterado):** os limiares default do HotSpot em tiered compilation são `-XX:Tier3InvocationThreshold=200`, `-XX:Tier3CompileThreshold=2000` (compilar em C1 com profiling completo) e `-XX:Tier4InvocationThreshold=5000`, `-XX:Tier4CompileThreshold=15000` (compilar em C2). Os valores foram conferidos em `compiler_globals.hpp` do OpenJDK 25 e não mudaram desde o 17. Confirme no seu runtime com `java -XX:+PrintFlagsFinal -version | grep Tier`.

**2. Dead-code elimination pelo JIT**

```java
// O JIT pode eliminar completamente o loop se result não for consumido
for (int i = 0; i < 1_000_000; i++) {
    result += compute(i);
}
// result nunca é lido → loop é eliminado → benchmark mede 0 ns
```

JMH usa `Blackhole.consume()` especificamente para prevenir esta otimização.

**3. Safepoints como artefatos de medição**

A JVM precisa atingir safepoints para GC, deoptimização e outros eventos. Safepoints só podem ocorrer em pontos específicos do código. Se um safepoint é necessário durante uma medição, o tempo de pausa é incluído na medição — mas pertence ao GC, não ao código medido.

**Efeito:** ferramentas que capturam threads apenas em safepoints sub-representam operações longas *entre* safepoints (safepoint bias). Ver a Seção 11 para o mecanismo e as duas soluções disponíveis no baseline.

**4. GC como fonte de interferência**

Uma coleta de lixo durante uma janela de medição infla artificialmente a latência dessa amostra. Sem controle, você pode estar medindo o GC, não a função que está avaliando. Mitigações:

- Use `-Xms` = `-Xmx` em benchmarks (evita heap resizing — ver Seção 11).
- Use heap generoso (≥ 2× a alocação esperada).
- Use `-prof gc` no JMH para ver alocações e collections por benchmark.

**5. TLAB e allocation pressure**

Cada thread tem um Thread-Local Allocation Buffer (TLAB) — região privada do heap para alocações rápidas. No caminho rápido, alocar é incrementar um ponteiro: **ordem de grandeza de poucos nanossegundos**, comparável a um acesso a L1. Quando o TLAB se esgota, a thread pede um novo ao alocador compartilhado (caminho lento), e é esse caminho — não o rápido — que pode disparar sincronização ou GC.

Benchmarks que medem operações com alocação têm performance dependente do tamanho do TLAB e do coletor configurado. `-prof gc` no JMH expõe alocações por operação para detectar este efeito.

### Impacto da compilação JIT em profiling

**Tabela 1.1.1-7 — Ferramenta por fase de execução**

| Fase | Ferramenta adequada |
|---|---|
| Código não aquecido | JFR (captura eventos de compilação) |
| Hot path após warmup | async-profiler (on-CPU ou wall clock); no baseline 25, também JFR CPU-Time Profiling |
| Microbenchmark | JMH (gerencia warmup e isolamento automaticamente) |
| Comparação before/after | JMH com forks separados |

> **Regra prática:** qualquer medição de performance em JVM deve descartar os primeiros 5–10 segundos de execução como warmup antes de começar a coletar dados. O valor exato depende do tamanho do hot path — valide olhando a estabilização entre iterações de warmup do JMH.

### GC como gargalo invisível

O GC roda em threads concorrentes (G1, ZGC, Shenandoah) ou para o mundo (Serial, Parallel). Em ambos os casos, consome CPU que poderia ser usada pelo aplicativo.

Sintoma clássico: CPU alta, throughput oscilante, p99 com picos periódicos. O GC log e o evento JFR `jdk.GarbageCollection` são a primeira ferramenta para isolar essa contribuição. Os Módulos 1.3.1 e 1.3.2 tratam o assunto a fundo.

---

## 5. Ferramentas e Instrumentação

### Ferramentas de primeira linha (OpenJDK 25)

**Tabela 1.1.1-8 — Kit mínimo de observação e medição**

| Ferramenta | O que revela | Comando mínimo | Overhead típico |
|---|---|---|---|
| **JFR** (`settings=default`) | CPU, alocação, GC, I/O, exceções, safepoints | `jcmd <PID> JFR.start duration=60s filename=rec.jfr` | ~1% |
| **JFR** (`settings=profile`) | O anterior + amostragem mais densa e eventos de locking | `jcmd <PID> JFR.start settings=profile duration=60s filename=rec.jfr` | ~2% |
| **async-profiler** | CPU on-CPU, wall-clock, alocação, locks | `./asprof -d 30 -f profile.html <PID>` | 1–5% CPU |
| **`jcmd`** | Estado geral: threads, GC, code cache, compilação | `jcmd <PID> help` | Negligível |
| **`jcmd Thread.dump_to_file`** | Dump de threads **incluindo virtual threads** | `jcmd <PID> Thread.dump_to_file -format=json /tmp/td.json` | Pausa curta |
| **GC Unified Log** | Pausas, fases e métricas de GC | `-Xlog:gc*:file=gc.log:time,uptime,level,tags` | < 0,5% |
| **JMH** | Microbenchmarks com warmup e isolamento corretos | `@Benchmark` | N/A (ferramenta de teste) |
| **Gatling / k6** | Load test com percentis e sem coordinated omission | `constantUsersPerSec(500).during(300.seconds)` | N/A |

> **Específico de versão (JDK 25):** `jstack` **não lista virtual threads** — ele enumera apenas platform threads. Em qualquer aplicação que use `Executors.newVirtualThreadPerTaskExecutor()` ou Loom indiretamente (Tomcat, Helidon, Quarkus em modo virtual), o dump correto é `jcmd <PID> Thread.dump_to_file -format=json <arquivo>`, que inclui as virtual threads e agrupa por escopo. Use `jstack` apenas quando souber que a aplicação é 100% platform threads — e mesmo aí, o dump JSON é mais rico.

> **Específico de versão (JDK 25):** o JFR ganhou três capacidades relevantes para este módulo. **JEP 509 — CPU-Time Profiling** (experimental, apenas Linux) usa timers de CPU do kernel em vez de amostragem em safepoint, atacando diretamente o safepoint bias da Seção 11. **JEP 518 — Cooperative Sampling** torna a amostragem de stack mais segura e barata. **JEP 520 — Method Timing & Tracing** permite instrumentar métodos específicos sem agente externo. Por serem novidades do baseline, sinalize o status ao usá-las em produção: JEP 509 é explicitamente experimental.

### JFR em produção: procedimento padrão

```bash
# Passo 1 — encontrar o PID
jps -l

# Passo 2 — iniciar gravação (settings=profile: overhead ~2%)
jcmd 42137 JFR.start \
    duration=120s \
    settings=profile \
    filename=/tmp/orders-$(date +%Y%m%d-%H%M%S).jfr \
    name=incident-investigation

# Passo 3 — analisar contenção de monitor sem abrir o JMC
jfr print --events jdk.JavaMonitorEnter /tmp/orders-*.jfr | head -60
```

O evento correto para "thread bloqueada tentando entrar em um monitor" é **`jdk.JavaMonitorEnter`** (label: *Java Monitor Blocked*). Saída, comentada campo a campo:

```
jdk.JavaMonitorEnter {
  startTime = 14:31:02.441                  // quando a thread começou a esperar
  duration = 47.3 ms                        // quanto tempo ficou bloqueada
  monitorClass = lab.MetricsCollector       // classe do objeto cujo monitor está disputado
  previousOwner = "http-nio-8080-exec-11"   // quem segurava o lock — o outro lado da disputa
  address = 0x00007F2C4C0A1B30              // identidade do monitor (distingue instâncias)
  eventThread = "http-nio-8080-exec-23"     // quem estava esperando
  stackTrace = [
    lab.MetricsCollector.recordLatency(MetricsCollector.java:89)
    lab.OrderService.processOrder(OrderService.java:134)
    ...
  ]
}
```

Os eventos irmãos são `jdk.JavaMonitorWait` (thread em `Object.wait()`, isto é, esperando ser notificada) e `jdk.ThreadPark` (thread em `LockSupport.park()` — o caminho de `ReentrantLock`, `Semaphore` e pools de conexão). Contenção em `j.u.c` **não** aparece em `jdk.JavaMonitorEnter`; aparece em `jdk.ThreadPark`.

> **Armadilha:** em `profile.jfc`, os três eventos têm `threshold = 10 ms` (em `default.jfc`, 20 ms). Contenção abaixo desse limiar é invisível — e milhares de esperas de 3 ms somam mais que dezenas de 50 ms. Se o gargalo é um lock muito disputado mas de seção crítica curta, gere um perfil customizado:
>
> ```bash
> jfr configure --input "$JAVA_HOME/lib/jfr/profile.jfc" --output lock-hunt.jfc \
>     jdk.JavaMonitorEnter#threshold=1ms \
>     jdk.ThreadPark#threshold=1ms
>
> jcmd <PID> JFR.start settings=lock-hunt.jfc duration=60s filename=/tmp/locks.jfr
> ```
>
> Baixar o threshold aumenta o volume de eventos e o overhead. Use janelas curtas.

> **Específico de versão:** o JFR está no OpenJDK desde o JDK 11 (JEP 328). A API de streaming `RecordingStream` é estável desde o JDK 14 (JEP 349). No JDK 25, os perfis `default.jfc` e `profile.jfc` continuam em `$JAVA_HOME/lib/jfr/` e servem de base para `jfr configure`.

### Medir com precisão: as três fontes de ruído

**Ruído 1 — JIT warmup**

Com os limiares default (Seção 4), um método precisa de ~2.000 invocações para chegar ao C1 e ~15.000 para o C2. Descarte no mínimo 10.000 iterações antes de medir.

```java
// ❌ Sem warmup: primeiras iterações contaminam o resultado
for (int i = 0; i < 1_000_000; i++) {
    long start = System.nanoTime();
    result = compute(i);
    record(System.nanoTime() - start); // as primeiras ~10.000 medições estão erradas
}

// ✅ Com JMH: @Warmup cuida automaticamente
@Warmup(iterations = 5, time = 2, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 3, timeUnit = TimeUnit.SECONDS)
```

**Ruído 2 — GC interference**

```bash
# Verificar alocações e GC durante um benchmark JMH
java -jar benchmarks.jar -prof gc MyBenchmark
# Saída: gc.alloc.rate, gc.count, gc.time — isola a contribuição do GC
```

**Ruído 3 — CPU frequency scaling**

```bash
# Verificar modo do governor (Linux)
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
# "powersave" → frequência limitada → resultados de benchmark não reproduzíveis

# Setar para performance (requer root)
for cpu in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do
    echo performance > $cpu
done
```

> **Medido:** o efeito do governor é o resultado que **você** obterá ao rodar o mesmo benchmark JMH duas vezes, alternando `powersave` e `performance`, no mesmo hardware e mesma JVM. Em laptops com escalonamento agressivo, a diferença de p99 costuma ser da ordem de dezenas de por cento, sem nenhuma mudança de código. Rode e registre o seu número — é o primeiro item do seu baseline.

### Coordinated omission: o erro mais comum em load tests

Coordinated omission ocorre quando o gerador de carga **espera** a resposta antes de enviar a próxima. Quando o servidor fica lento, o gerador desacelera junto — omitindo as requisições que deveriam ter sido enviadas durante a lentidão.

```
t=2s: req enviada → SERVIDOR LENTO: 4.000 ms para responder
      Sem coord. omission: t=3s, t=4s, t=5s deveriam ter sido enviadas
      Com coord. omission: nenhuma foi enviada → a lentidão parece um evento isolado

Consequência dupla:
  - o p99 reportado subestima o impacto do pico
  - o throughput reportado sugere uma capacidade que o sistema não tem
```

```java
// ✅ Gatling: envia por schedule, não por resposta
constantUsersPerSec(500).during(300.seconds)

// ❌ Apache JMeter no modo padrão (thread envia a próxima só após receber a resposta)
//    produz coordinated omission automaticamente
```

> **Fonte primária:** Gil Tene — "How NOT to Measure Latency" (QCon London 2015). O Módulo 1.1.2 trata a correção programática com `recordValueWithExpectedInterval`; o Módulo 1.8.1 trata o desenho do load test.

---

## 6. Metodologia Prática

### Anatomia de um SLO de performance

```
[métrica] [operador] [valor] sob [contexto de medição]
```

**Tabela 1.1.1-9 — SLOs bem formados**

| SLO | Métrica | Valor | Contexto |
|---|---|---|---|
| Latência de checkout | p99 end-to-end | < 200 ms | 500 req/s, 30 min, produção |
| Throughput mínimo | req/s sustentado | ≥ 10.000 | 4 núcleos, 16 GB RAM, JDK 25 |
| Pausa de GC | p99.9 stop-the-world | < 10 ms | ZGC, heap 8 GB, alocação < 500 MB/s |
| Startup | tempo até 1ª req OK | < 3 s | cold start, container, 2 vCPUs |

**SLOs inválidos:**

```
❌ "A aplicação deve ser rápida"          → sem métrica, sem valor, sem contexto
❌ "Tempo de resposta médio < 100 ms"     → média esconde cauda
❌ "Melhor que antes"                     → "antes" precisa ser baseline quantificado
```

### Baseline: o artefato central

```
Baseline — Serviço de Orders — 2026-07-20 14:30 UTC
────────────────────────────────────────────────────
Software:
  JDK:       OpenJDK 25.0.1+9 (Temurin)
  JVM flags: -Xms2g -Xmx2g -XX:+UseZGC -XX:MaxGCPauseMillis=10
  App:       orders-service 3.4.1 (commit a1b2c3d)

Hardware:
  CPU:     Intel Xeon E5-2686 v4 @ 2.30GHz (4 vCPU)
  RAM:     16 GB DDR4
  OS:      Amazon Linux 2023, kernel 6.1

Carga:
  Padrão:  constante, 500 req/s por 30 minutos
  Tool:    Gatling 3.11, scheduled injection

Latência (POST /api/orders):
  p50:     42 ms   |  p90:    78 ms
  p99:     185 ms  |  p99.9:  312 ms
  p99.99:  890 ms  |  máx:    1.240 ms

Throughput:  498,3 req/s (estável)
CPU:         67% médio
Heap:        1,1 GB / 2 GB
GC pauses:   p99 = 4,2 ms (ZGC), frequência: 3,1/min
```

Este bloco é um **template**, não um resultado: os números são o que o seu ambiente deve produzir e registrar. Um baseline sem versão de JDK, flags, hardware e padrão de carga não é comparável com nada.

### Processo de triagem de incidente

```
Alerta: SLO violado
│
├── 1. Coletar dados (não fazer mudanças ainda)
│   ├── JFR 2 min: jcmd <PID> JFR.start duration=120s settings=profile
│   ├── GC log das últimas 2h
│   └── 3× jcmd <PID> Thread.dump_to_file -format=json, com 15s de intervalo
│
├── 2. Qual recurso está saturado?
│   ├── CPU > 80%?              → flame graph on-CPU
│   ├── Threads bloqueadas?     → JFR jdk.JavaMonitorEnter (monitor)
│   │                             + jdk.ThreadPark (j.u.c., pools)
│   ├── GC pauses > SLO?        → GC log + JFR jdk.GarbageCollection
│   └── CPU baixo + lat. alta?  → I/O, async-profiler -e wall
│
├── 3. Hot path representa > 20% do tempo? (Lei de Amdahl)
│   ├── Sim → vale investigar aprofundado
│   └── Não → problema pode ser arquitetural (N+1, pool esgotado)
│
├── 4. Hipótese específica e falsificável
│   ex: "O lock em MetricsCollector responde por 60%+ do tempo porque
│        ordena a lista inteira a cada requisição, e o custo cresce
│        com o uptime do pod"
│
├── 5. Reproduzir em benchmark isolado (JMH)
│
├── 6. Medir baseline (p50/p90/p99/p99.9 + throughput + GC)
│
├── 7. Aplicar UMA mudança
│
└── 8. Medir novamente → comparar com baseline
    ├── SLO atingido?        → validar em staging sob carga real
    ├── Não moveu?           → nova hipótese, voltar ao passo 3
    └── Regrediu outra?      → reavaliar trade-off explicitamente
```

> **Armadilha:** o passo 8 tem um modo de falha silencioso — a melhora coincidir com a mudança sem ser causada por ela. Foi o que aconteceu no caso da Seção 1: o rolling deploy zerou o estado acumulado. Antes de creditar uma correção, pergunte o que mais mudou junto com ela. Se um restart faz parte do procedimento de deploy, restart é uma variável.

### Princípio de uma variável por vez

```
Ciclo correto:
  Baseline (v0)
    → [muda APENAS: -XX:MaxGCPauseMillis=5]
    → Medição (v1)
    → Diferença atribuível exclusivamente ao MaxGCPauseMillis

Ciclo incorreto:
  Baseline (v0)
    → [muda: MaxGCPauseMillis + heap size + GC type + thread pool]
    → Medição (v1)
    → "Melhorou!" — mas qual reverter se regredir amanhã?
```

### Hierarquia de recursos a verificar

```
1. Saturação de CPU
   Sintoma: cpu% próximo de 100%, load average alto
   Ferramenta: top, JFR jdk.CPULoad, flame graph on-CPU
   Causa típica: hot loop, GC excessivo, JIT overhead

2. Contenção de lock / threads bloqueadas
   Sintoma: CPU baixo mas latência alta
   Ferramenta: JFR jdk.JavaMonitorEnter (synchronized) e jdk.ThreadPark (j.u.c.),
               jcmd Thread.dump_to_file, async-profiler -e lock
   Causa típica: synchronized em hot path, pool esgotado

3. Pressão de GC / heap
   Sintoma: GC pauses frequentes, heap próximo de Xmx
   Ferramenta: GC log, JFR jdk.GarbageCollection
   Causa típica: allocation pressure, objetos com vida longa

4. I/O bloqueante
   Sintoma: threads em WAITING, baixo CPU, alta latência
   Ferramenta: JFR jdk.FileRead/jdk.SocketRead, async-profiler -e wall
   Causa típica: queries lentas, rede congestionada

5. JIT não aquecido / deoptimização
   Sintoma: performance degradada após restart, melhora com o tempo
   Ferramenta: -Xlog:deoptimization, JFR jdk.Compilation e jdk.Deoptimization
   Causa típica: tier 0/1, deoptimização por polimorfismo
```

---

## 7. Hands-on / Laboratório

### Objetivo

Executar o ciclo completo: observar um sistema com gargalo intencional, formular hipótese, medir baseline, corrigir, validar. Ao final você terá números **do seu hardware**, não deste texto.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos físicos dedicados
RAM:      mínimo 4 GB disponíveis
SO:       Linux x86-64 (referência). macOS/aarch64 funcionam;
          números absolutos diferem, a razão entre variantes não.
Tempo:    ~5 min de execução do benchmark + 60–90 min de análise
```

### Container (`AMBIENTE_LAB = container`)

**Listing 1.1.1-1 — `Dockerfile`**

```dockerfile
FROM eclipse-temurin:25-jdk

RUN apt-get update && apt-get install -y --no-install-recommends \
        maven procps \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /lab
COPY pom.xml .
COPY src ./src
RUN mvn -q -B clean package

ENTRYPOINT ["java", "-jar", "target/benchmarks.jar"]
```

```bash
docker build -t lab-1.1.1 .

# --cpus fixo: sem isso, o resultado varia com a carga do host
docker run --rm --cpus=4 -v "$PWD/out:/out" lab-1.1.1 \
    -rf json -rff /out/results-baseline.json

# Para os labs seguintes que usarem async-profiler/perf dentro do container:
#   docker run --cap-add SYS_ADMIN ...
#   e no host: sysctl kernel.perf_event_paranoid=1
```

### Estrutura do projeto

```bash
mkdir -p lab-1.1.1/src/main/java/lab
cd lab-1.1.1
```

**Listing 1.1.1-2 — `pom.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>lab.jvm.perf</groupId>
  <artifactId>lab-1.1.1</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.release>25</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <jmh.version>1.37</jmh.version>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-core</artifactId>
      <version>${jmh.version}</version>
    </dependency>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-generator-annprocess</artifactId>
      <version>${jmh.version}</version>
      <scope>provided</scope>
    </dependency>
    <dependency>
      <groupId>org.hdrhistogram</groupId>
      <artifactId>HdrHistogram</artifactId>
      <version>2.2.2</version>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.5.2</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
              <finalName>benchmarks</finalName>
              <transformers>
                <transformer implementation=
                  "org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                  <mainClass>org.openjdk.jmh.Main</mainClass>
                </transformer>
              </transformers>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

### As três implementações

Crie os três arquivos **antes** de compilar — o benchmark referencia todos eles.

**Listing 1.1.1-3 — `src/main/java/lab/OrderProcessor.java`** (versão com gargalo; diagnostique antes de ler o gabarito)

```java
package lab;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.ThreadLocalRandom;

/**
 * Coletor de métricas com dois problemas independentes.
 * A janela é de tamanho FIXO de propósito: um benchmark cujo resultado
 * depende da própria duração não é reproduzível (ver Insight na Seção 7).
 */
public class OrderProcessor {

    private final List<Double> latencyHistory;
    private int cursor = 0;

    public OrderProcessor(int windowSize) {
        this.latencyHistory = new ArrayList<>(windowSize);
        for (int i = 0; i < windowSize; i++) {
            latencyHistory.add(0.0);
        }
    }

    public synchronized double processOrder(int orderId) {
        double result = 0;
        for (int i = 0; i < 500; i++) {
            result += Math.sqrt(orderId * i + 1);
        }

        latencyHistory.set(cursor, ThreadLocalRandom.current().nextDouble(0.1, 50.0));
        cursor = (cursor + 1) % latencyHistory.size();

        List<Double> sorted = new ArrayList<>(latencyHistory);
        Collections.sort(sorted);
        int p99Index = Math.max(0, (int) (sorted.size() * 0.99) - 1);
        return result + sorted.get(p99Index);
    }
}
```

**Listing 1.1.1-4 — `src/main/java/lab/OrderProcessorFixed.java`** (a mesma correção usada no caso da Seção 8)

```java
package lab;

import org.HdrHistogram.ConcurrentHistogram;
import org.HdrHistogram.Histogram;

import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;

/**
 * Mesmo contrato de OrderProcessor: registra uma amostra e devolve o p99 atual.
 * Registrar é O(1). Consultar o percentil percorre buckets — custo independente
 * do NÚMERO DE AMOSTRAS, que é o ponto: o gargalo original crescia com n.
 */
public class OrderProcessorFixed {

    private final Histogram histogram =
        new ConcurrentHistogram(TimeUnit.SECONDS.toMicros(30), 3);

    public double processOrder(int orderId) {
        double result = 0;
        for (int i = 0; i < 500; i++) {
            result += Math.sqrt(orderId * i + 1);
        }

        long latencyMicros = ThreadLocalRandom.current().nextLong(100, 50_000);
        histogram.recordValue(latencyMicros);

        return result + histogram.getValueAtPercentile(99.0) / 1000.0;
    }
}
```

**Listing 1.1.1-5 — `src/main/java/lab/OrderProcessorBenchmark.java`**

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;

import java.util.concurrent.TimeUnit;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Warmup(iterations = 3, time = 2, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 5, time = 3, timeUnit = TimeUnit.SECONDS)
@Fork(value = 2, jvmArgs = {"-Xms1g", "-Xmx1g"})
@Threads(4)   // sem isto, o custo do lock NÃO é exercitado
public class OrderProcessorBenchmark {

    @Param({"1000", "50000"})
    public int windowSize;

    private OrderProcessor processor;
    private OrderProcessorFixed fixedProcessor;

    @Setup(Level.Iteration)
    public void setup() {
        processor = new OrderProcessor(windowSize);
        fixedProcessor = new OrderProcessorFixed();
    }

    @Benchmark
    public void comGargalo(Blackhole bh) {
        bh.consume(processor.processOrder(42));
    }

    @Benchmark
    public void apenasCalculo(Blackhole bh) {
        double result = 0;
        for (int i = 0; i < 500; i++) {
            result += Math.sqrt(42 * i + 1);
        }
        bh.consume(result);
    }

    @Benchmark
    public void corrigido(Blackhole bh) {
        bh.consume(fixedProcessor.processOrder(42));
    }
}
```

> **Insight:** a versão original deste laboratório usava uma lista que crescia sem limite dentro do próprio benchmark. O resultado então dependia de quanto tempo o benchmark rodou — mais iterações, lista maior, throughput menor. Um número que muda quando você muda a duração da medição não é uma medição: é um artefato. Aqui a janela é fixa e o `@Param` deixa você observar o crescimento O(n log n) de propósito, comparando 1.000 com 50.000. O crescimento **ilimitado** é o comportamento de produção da Seção 1 e é demonstrado separadamente no exercício de extensão 3.

### Exercício de diagnóstico (antes de rodar)

1. Leia `OrderProcessor.processOrder()` linha a linha.
2. Identifique as operações cujo custo cresce com `windowSize` e as que não crescem.
3. Formule uma hipótese específica: *"o gargalo é [X] porque [Y], e piora com [Z]"*.
4. Preveja: qual será a razão de throughput entre `windowSize=1000` e `windowSize=50000`? (Dica: `n log n`.)
5. Descreva que evidência de JFR confirmaria sua hipótese — e qual evento exatamente.

### Execução

```bash
mvn clean package -q

java -jar target/benchmarks.jar -rf json -rff results.json OrderProcessorBenchmark

# Com o profiler de alocação, para separar custo de CPU de custo de GC:
java -jar target/benchmarks.jar -prof gc OrderProcessorBenchmark
```

Tempo aproximado: 3 benchmarks × 2 valores de `windowSize` × 2 forks × 21 s ≈ 4–5 minutos, mais startup.

### Critério de sucesso

**Tabela 1.1.1-10 — Rubrica do laboratório**

| Critério | Condição |
|---|---|
| Throughput `corrigido` vs. `comGargalo` (`windowSize=50000`) | ≥ 100× maior |
| Throughput `corrigido` vs. `apenasCalculo` | mesma ordem de grandeza (≤ 5× de diferença) |
| Escala do gargalo | `comGargalo@1000` vs. `comGargalo@50000` reflete `n log n`, não `n` |
| Explicação da causa | Uma frase: causa + por que a correção elimina |
| Documentação | Baseline antes/depois com os números do **seu** hardware e a saída de `-prof gc` |

> **Medido:** os números acima são o resultado que **você** obterá ao executar o lab no `AMBIENTE_LAB` declarado — não medições pré-colhidas. Ordem de grandeza esperada em 4 núcleos: `apenasCalculo` na casa de centenas de milhares de ops/s; `comGargalo@50000` na casa de centenas de ops/s. A razão importa; o valor absoluto é do seu hardware. Anote-os: eles são o primeiro baseline do curso.

### Exercícios de extensão

1. Rode com `-prof gc`. Quanto da diferença é alocação (a cópia `new ArrayList<>(...)`) e quanto é CPU do `sort`?
2. Remova `@Threads(4)` (volta a 1 thread). O que acontece com `comGargalo` — e o que isso prova sobre a diferença entre custo de lock e custo de algoritmo?
3. Reintroduza o crescimento ilimitado em uma cópia de `OrderProcessor` e execute-a fora do JMH, em um `main` que imprime o throughput a cada 10 segundos. Compare a curva com a Tabela 1.1.1-1.

---

## 8. Casos Reais

### "O banco de dados estava 'lento' — até medirmos"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** É o mesmo sistema da Seção 1, agora contado pelo processo investigativo. Toda a aritmética é derivável do modelo da Seção 3.

*Sistema: marketplace B2B, 6 pods, ~50.000 req/min agregados (~139 req/s por pod). Spring Boot, OpenJDK 21 em produção na época.*

**Sintomas**

- p99 do endpoint principal: 180 ms → 420 ms, começando algumas horas após um deploy rotineiro.
- CPU do banco de dados: normal. CPU da aplicação: moderada e oscilante — nada perto da saturação.
- Nenhum erro nos logs. Nenhum crescimento de heap relevante.

**Primeira investigação (sem medição).** Hipótese: "queries lentas". Um DBA adicionou dois índices; o deploy correspondente subiu; o p99 caiu para 185 ms. Incidente encerrado — e a "correção" foi registrada no runbook.

**Segunda investigação (com medição).** O sintoma voltou. Desta vez, coleta antes de qualquer mudança:

```bash
jcmd $(pgrep -f marketplace) JFR.start \
    duration=120s settings=profile \
    filename=/tmp/incident2.jfr

# Onde as threads estão bloqueadas, e por quanto tempo
jfr summary /tmp/incident2.jfr | grep -i monitor
jfr print --events jdk.JavaMonitorEnter /tmp/incident2.jfr | head -80
```

`jfr summary` dá a contagem por tipo de evento; `jfr print` mostra `monitorClass`, `previousOwner` e o stack trace. A leitura foi imediata: a esmagadora maioria dos eventos `jdk.JavaMonitorEnter` apontava para a mesma `monitorClass` — `MetricsCollector` — com o mesmo stack trace.

> **Armadilha:** o instinto aqui é somar as durações dos eventos e chamar isso de "tempo perdido em lock". Não é: as esperas de threads distintas se sobrepõem no tempo. O que a soma dá é *thread-tempo* bloqueado, não *wall-clock* perdido. Para o segundo, correlacione com a janela da gravação e o número de threads.

**Root cause.** O deploy incluía:

```java
public class MetricsCollector {
    private final List<Double> latencies = new ArrayList<>();

    // PROBLEMA 1: synchronized → uma thread por vez em todo o hot path
    // PROBLEMA 2: copia e ordena a lista inteira → O(n log n)
    // PROBLEMA 3: a lista nunca é truncada → n cresce com o uptime do pod
    public synchronized double recordAndGetP99(double latencyMs) {
        latencies.add(latencyMs);
        List<Double> sorted = new ArrayList<>(latencies);
        Collections.sort(sorted);
        int idx = (int) (sorted.size() * 0.99);
        return sorted.get(idx);
    }
}
```

Os três problemas se compõem. O terceiro transforma um custo constante em um custo crescente; o primeiro transforma um custo crescente em um **teto de throughput**. Com `λ = 139 req/s` por pod, o lock satura quando o `sort` ultrapassa `1/139 = 7,2 ms` — o que a Tabela 1.1.1-1 situa perto dos 8 minutos de uptime.

**Por que a primeira "correção" pareceu funcionar.** O deploy dos índices reiniciou os pods. Listas zeradas, `sort` barato, `ρ` do lock perto de zero, p99 de volta a 185 ms. A melhora foi real e a explicação estava errada — o pior par possível, porque entra no runbook e é repetido.

O teste que teria desfeito o engano em minutos: **correlacionar o p99 de cada pod com o uptime daquele pod.** Se a latência é função do uptime e não do horário, o estado acumulado é a causa e nenhum índice de banco explica.

**Solução**

```java
import org.HdrHistogram.ConcurrentHistogram;
import org.HdrHistogram.Histogram;

public class MetricsCollector {
    // Registrar é O(1); consultar percentil é independente do número de amostras.
    // Memória constante — a lista que crescia sem limite deixa de existir.
    private final Histogram histogram =
        new ConcurrentHistogram(TimeUnit.SECONDS.toMicros(30), 3);

    public double recordAndGetP99(double latencyMs) {
        histogram.recordValue((long) (latencyMs * 1000));
        return histogram.getValueAtPercentile(99.0) / 1000.0;
    }
}
```

**Impacto**

- p99: 420 ms → ~180 ms, e — o que mais importa — **estável em função do uptime**. A Tabela 1.1.1-1 deixa de existir como fenômeno.
- O teto de throughput por pod imposto pelo lock desaparece: `ρ` do monitor deixa de crescer.
- Os índices do DBA: neutros. Revertidos sem impacto, e a entrada correspondente foi removida do runbook.

**Lições metodológicas**

1. Duas horas de JFR valeram mais que quatro dias de investigação sem dados.
2. Uma correção só está validada quando você sabe explicar o mecanismo — não quando o gráfico melhorou.
3. Se um restart faz parte do deploy, restart é uma variável do experimento.

---

## 9. Anti-patterns

### Anti-pattern 1 — Otimizar sem medir

"`StringBuilder` é mais rápido que concatenação de `String`, vou refatorar tudo." Desde o JDK 9 (JEP 280), o compilador traduz concatenação em `invokedynamic` para a `StringConcatFactory`, que gera em runtime um handle frequentemente tão eficiente quanto o `StringBuilder` escrito à mão em casos simples. A refatoração continua valendo em **acúmulo incremental dentro de loops**, onde a concatenação cria um objeto por iteração — mas isso é uma condição, não uma regra geral.

Resultado da regra geral: PR que afeta 50 arquivos, risco de regressão, ganho de 0% no SLO.

### Anti-pattern 2 — Medir com `System.currentTimeMillis()` em loop

```java
// ❌ ERRADO — cinco problemas simultâneos
long start = System.currentTimeMillis();
for (int i = 0; i < 1_000_000; i++) {
    result = compute(i); // JIT pode eliminar se result não for consumido
}
System.out.println(System.currentTimeMillis() - start + " ms");
```

1. **Dead-code elimination:** o JIT elimina `compute()` se `result` não for usado → você mede 0 ms.
2. **Relógio errado:** `currentTimeMillis()` mede tempo de parede e está sujeito a ajustes de relógio; para durações, use `System.nanoTime()` — e mesmo ele tem os limites da Seção 11.
3. **JIT warmup incluído:** as primeiras iterações estão no interpretador.
4. **GC não isolado:** uma coleta durante o loop infla o resultado.
5. **Falta de percentis:** um único elapsed não revela variância.

**Ferramenta correta: JMH.** Resolve todos esses problemas por design.

### Anti-pattern 3 — Folclore de performance desatualizado

**Tabela 1.1.1-11 — Folclore vs. baseline JDK 25**

| Afirmação popular | Realidade no JDK 25 |
|---|---|
| "Evite criar objetos — alocação é cara" | Alocação no caminho rápido do TLAB é um incremento de ponteiro, ordem de poucos nanossegundos. O problema é a *pressão de alocação agregada*, não a alocação individual |
| "Thread pools maiores = mais throughput" | Para trabalho CPU-bound, o ótimo é próximo de `N_cpus`. Com virtual threads (JEP 444, final no 21), o pool de carrier threads tem, por default, paralelismo igual a `availableProcessors()` |
| "`synchronized` é sempre lento" | O custo dominante é *contenção*. Um lock sem disputa é resolvido no caminho rápido, ordem de dezenas de nanossegundos |
| "`synchronized` faz pinning de virtual thread — troque por `ReentrantLock`" | **Obsoleto desde o JDK 24 (JEP 491):** `synchronized` não faz mais pinning. Escolha pela semântica, não por pinning. Casos residuais (JNI/downcalls nativos, class initializers) são observáveis via evento JFR `jdk.VirtualThreadPinned` — a propriedade `jdk.tracePinnedThreads` foi removida no 24 |
| "G1 é sempre melhor que Parallel GC" | Parallel GC entrega throughput maior em workloads batch sem SLO de latência. A escolha é do Módulo 1.3.1 |
| "Use `jstack` para inspecionar threads" | `jstack` **não lista virtual threads**. Use `jcmd <PID> Thread.dump_to_file -format=json` |

### Anti-pattern 4 — Viés de confirmação no diagnóstico

Você suspeita que o banco é o gargalo. Abre o dashboard do banco, encontra queries lentas. Para de procurar. Adiciona índices.

O que não viu: as queries lentas representam 5% do tempo total. Os 95% restantes são contenção de lock na aplicação.

**Protocolo para combater o viés:**

```
Antes de concluir o diagnóstico, pergunte:
"Que evidência me convenceria de que minha hipótese está ERRADA?"

Depois procure ativamente por essa evidência.

Se você não consegue imaginar o que te convenceria de estar errado,
sua hipótese não é falsificável — e não é diagnóstico de engenharia.
```

### Anti-pattern 5 — Confundir correlação temporal com causalidade

A mudança subiu, o gráfico melhorou, logo a mudança funcionou. É o erro que fechou o primeiro incidente da Seção 8 com a explicação errada. Deploys carregam efeitos colaterais — restart de processo, invalidação de cache, reset de conexões, rotação de pods — e qualquer um deles pode ser o agente real da melhora.

**Teste mínimo:** antes de creditar a correção, enumere tudo o que mudou junto e pergunte se cada item, sozinho, explicaria o resultado observado.

### Anti-pattern 6 — "Está ótimo no staging, problemático em produção"

Staging raramente replica: volume de dados reais, padrão de acesso real (hot keys, distribuição de carga), número de conexões simultâneas, JVM no estado quente após horas rodando — e, como visto na Seção 1, o *uptime* dos processos.

Um benchmark que passa em staging com 1.000 registros pode falhar em produção com 50.000.000. Sempre documente volume, padrão de acesso e tempo de execução nos critérios de baseline.

---

## 10. Checklist Operacional

### Antes de iniciar qualquer investigação de performance

- [ ] SLO definido com: métrica, valor numérico e contexto de carga (req/s, duração, hardware)
- [ ] Baseline documentado do estado atual (p50/p90/p99/p99.9, throughput, CPU, heap, GC)
- [ ] Ambiente de medição identificado (produção, staging com dados reais, ou benchmark isolado?)
- [ ] Ferramentas de coleta prontas: JFR acessível, async-profiler instalado, GC log ativo
- [ ] Versão do JDK e flags efetivas registradas (`java -XX:+PrintFlagsFinal -version`)

### Durante a observação (antes de formular hipótese)

- [ ] JFR coletado por pelo menos 2 minutos com `settings=profile`
- [ ] Threshold de eventos de locking conferido — contenção abaixo de 10 ms é invisível no perfil padrão
- [ ] GC log das últimas 2 horas revisado para descartar GC como causa primária
- [ ] Três dumps de thread (`jcmd Thread.dump_to_file -format=json`) com 15 s de intervalo
- [ ] CPU do sistema verificado (não apenas CPU da JVM — kernel e I/O também consomem)
- [ ] Uptime dos processos anotado, se o sintoma for intermitente ou progressivo

### Ao formular hipótese

- [ ] Hipótese é específica: nomeia o componente, o mecanismo e o impacto esperado
- [ ] Hipótese é falsificável: existe evidência que, se encontrada, a refutaria
- [ ] Lei de Amdahl aplicada: o hot path identificado representa fração suficiente para fechar o gap do SLO?

### Ao medir

- [ ] Warmup da JVM excluído das medições (mínimo 5 iterações de aquecimento)
- [ ] Percentis medidos, não apenas média (p50, p90, p99, p99.9)
- [ ] Load test usa injeção por schedule (sem coordinated omission)
- [ ] GC interference monitorado durante a medição (`-prof gc` no JMH)
- [ ] Uma única variável alterada por iteração
- [ ] Governor de CPU em `performance` e recursos do container fixados (`--cpus`)

### Ao validar

- [ ] Resultado comparado com baseline documentado (não com memória)
- [ ] Todas as métricas verificadas, não apenas a alvo (throughput, CPU, GC pauses)
- [ ] Mecanismo da melhora explicado, não apenas observado
- [ ] Efeitos colaterais do deploy enumerados e descartados como causa alternativa
- [ ] Otimização documentada: hipótese, evidência, mudança, resultado antes/depois

---

## 11. Deep Dive

### Safepoint bias em profiling

Profilers baseados em safepoints só capturam stack traces quando a JVM está em um safepoint. O problema: safepoints ocorrem em pontos específicos do código — não entre instruções arbitrárias.

**Consequência:** loops compactos sem polls de safepoint são sub-representados. Você quase nunca vê o loop nas amostras — mesmo que ele consuma a maior parte do CPU.

```java
// Este loop pode ser sub-representado por profilers baseados em safepoint
for (int i = 0; i < Integer.MAX_VALUE; i++) {
    // sem chamada de método e sem poll de safepoint no corpo compilado
    result += data[i % data.length];
}
```

O mecanismo: o JIT insere polls de safepoint em backedges de loop e em retornos de método, mas os **omite em counted loops** — loops com contador `int` e limites conhecidos — justamente porque sabe que terminam. O Módulo 2.2.3 trata safepoints em profundidade.

Há duas soluções no baseline 25:

- **async-profiler**, que usa `AsyncGetCallTrace` para amostrar em qualquer ponto, fora de safepoint. É a ferramenta madura e a escolha default para caçar hot loops.
- **JFR CPU-Time Profiling (JEP 509)**, que troca a amostragem por timer de CPU do kernel, atacando o mesmo viés dentro do JDK.

> **Específico de versão (JDK 25):** JEP 509 é **experimental** e disponível **apenas no Linux**; exige `-XX:+UnlockExperimentalVMOptions` e a habilitação do evento `jdk.CPUTimeSample`. Não é substituto do async-profiler em produção ainda — é a direção para onde o JDK está indo. JEP 518 (Cooperative Sampling) reduz o custo e o risco da amostragem de stack no mesmo release.

### OSR (On-Stack Replacement) e benchmarks

Quando um loop fica quente durante a interpretação, o JIT pode compilá-lo e substituir o frame na pilha *enquanto o loop ainda executa* — isso é OSR. O código compilado por OSR pode ser diferente (e pior) do compilado normalmente para o mesmo método, porque o compilador entra com menos liberdade sobre o estado já materializado na pilha.

**Efeito em benchmarks:** um benchmark cujo trabalho está todo dentro de um loop grande pode ficar preso em código OSR e apresentar performance pior que o mesmo código executado após um restart. JMH usa `@Fork` para garantir que cada trial começa em uma JVM limpa, e estrutura o loop de medição para favorecer compilação normal.

### Benchmark JVM isolation: por que usar `-Xms` = `-Xmx`

Quando `-Xms` < `-Xmx`, a JVM expande o heap conforme necessário. Cada expansão envolve commit de memória e zeroing — custo que aparece como pico de latência nas primeiras iterações. Em um benchmark com warmup curto, essas expansões contaminam os resultados.

```bash
# ✅ Heap fixo — sem expansão durante o benchmark
java -Xms1g -Xmx1g -jar benchmarks.jar

# ❌ Heap variável — expansões durante warmup contaminam medições
java -Xms64m -Xmx1g -jar benchmarks.jar
```

### Clock resolution e TSC

`System.nanoTime()` usa o TSC (Time Stamp Counter) do processador em sistemas modernos. Em hardware antigo ou multi-socket sem TSC invariante, sockets diferentes podiam ficar dessincronizados, e uma thread migrada durante uma medição reportava deltas absurdos. Em CPUs contemporâneas com `constant_tsc`/`nonstop_tsc` o problema é raro — mas confirme antes de confiar em medições de sub-microssegundo:

```bash
grep -o 'constant_tsc\|nonstop_tsc' /proc/cpuinfo | sort -u
```

**Mitigação em benchmarks críticos:** fixar a JVM a um único socket com `numactl --cpunodebind=0 java ...` (Linux). O Módulo 2.7.2 trata NUMA e afinidade de CPU.

### Deoptimização e performance cliffs

O JIT especula: um call site que só viu um tipo concreto é compilado como monomórfico, sem dispatch virtual. Quando um segundo tipo aparece em runtime, a especulação falha e a JVM **deoptimiza** — descarta o código compilado e volta ao interpretador, até recompilar com a nova informação de perfil.

**Sintoma:** performance estável por tempo, seguida de queda súbita após um evento específico (carregar um novo tipo, receber um formato de request diferente, ativar uma feature flag).

```bash
# Unified logging (produção, sem flags de debug)
-Xlog:deoptimization=info:file=deopt.log:time,uptime

# Via JFR — o caminho preferido, porque correlaciona com o resto da gravação
jfr print --events jdk.Deoptimization rec.jfr
```

> **Armadilha:** `-XX:+TraceDeoptimization` é uma flag **diagnóstica**: sozinha, a JVM recusa a linha de comando. Exige `-XX:+UnlockDiagnosticVMOptions -XX:+TraceDeoptimization`, e o volume de saída é alto demais para produção. Prefira `-Xlog:deoptimization` ou o evento JFR. O Módulo 2.4.2 trata deoptimização em profundidade.

### Coordinated omission: quantificação do viés

Usando HdrHistogram com correção de omissão (`recordValueWithExpectedInterval`), é possível reconstruir a distribuição considerando as requisições que *deveriam* ter sido enviadas durante picos de latência:

```java
Histogram histogram = new Histogram(3_600_000_000L, 3);
long expectedIntervalNs = 1_000_000_000L / targetRatePerSecond;

histogram.recordValueWithExpectedInterval(
    actualLatencyNs,
    expectedIntervalNs
);
```

A diferença entre o histograma corrigido e o não-corrigido revela exatamente quanto o p99 estava sendo subestimado. O Módulo 1.1.2 tem o laboratório completo desta correção.

---

## 12. Exercícios

### Básico

**B1 — Compreensão de SLO**

Um time define o SLO do serviço de checkout como "tempo médio de resposta < 150 ms". Nos dashboards, a média mostra 95 ms. No entanto, clientes reportam timeouts frequentes de 30 segundos. Como isso é possível? O que está errado com o SLO?

**B2 — Lei de Amdahl**

Um flame graph mostra 12% do tempo de CPU em serialização JSON. Qual é o ganho máximo teórico ao eliminar completamente essa fração? E o ganho real ao trocar Jackson por uma biblioteca 10× mais rápida? Se o SLO exige throughput 2× maior, faz sentido priorizar essa otimização?

**B3 — Princípio de uma variável**

Um colega argumenta: "Eu sei que o problema é a combinação de heap pequeno + GC lento + pool de threads insuficiente. Por que não mudar os três juntos para resolver mais rápido?" Explique por que essa abordagem é problemática em um contexto de incidente de produção.

---

### Intermediário

**I1 — Coordinated omission**

Você configura um load test com JMeter no modo padrão (cada thread aguarda a resposta antes de enviar a próxima). Quando o servidor satura e as respostas passam de 500 ms para 2.000 ms, o que acontece com o throughput *medido* pelo JMeter? Por que essa medição é enganosa em **duas** direções ao mesmo tempo?

**I2 — Diagnóstico**

Você recebe um alerta: p99 subiu de 95 ms para 380 ms após um deploy das 15h. Descreva exatamente os primeiros quatro passos que você executaria, incluindo os comandos específicos. Não mencione nenhuma mudança de código nessa fase.

**I3 — Lei de Little**

Um serviço tem latência média de 150 ms e precisa sustentar 1.000 req/s. Quantas requisições simultâneas o serviço precisa processar? Se o thread pool tem 100 threads, o que acontece com a latência à medida que a carga aumenta?

---

### Avançado

**A1 — Safepoint bias**

Você investiga um serviço com CPU a 95%, mas o flame graph não mostra nenhuma função dominante. Como isso é possível? Descreva o mecanismo técnico e cite as duas ferramentas disponíveis no baseline 25 para contorná-lo, com a limitação de cada uma.

**A2 — Deoptimização**

Um serviço de processamento de pagamentos tem performance estável durante a semana, mas toda segunda-feira de manhã o p99 sobe de 45 ms para 180 ms por ~30 minutos e depois se recupera. Você suspeita de deoptimização. Que evidência no JFR confirmaria a hipótese? Que outra hipótese, igualmente compatível com o sintoma, você precisa descartar antes? Que mudança arquitetural poderia prevenir o problema?

**A3 — Benchmark completo**

Escreva um benchmark JMH que compara duas implementações de cache (`HashMap` com `synchronized` vs. `ConcurrentHashMap`). O benchmark deve: (a) usar `@Fork` para isolamento; (b) medir throughput com 4 threads concorrentes; (c) reportar alocação via `-prof gc`; (d) incluir um `@Setup` que pré-popula o cache com 10.000 entradas, no nível correto de fixture. Justifique a escolha do `Level` do `@Setup`.

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** A média esconde comportamento de cauda. Um sistema pode ter p50 de 40 ms e p99.9 de 30.000 ms com média em 95 ms, se uma pequena fração das requisições aguardar lock ou conexão esgotada. Com 1.000 req/s, 0,1% são 1 usuário por segundo em timeout — invisível na média, muito visível no suporte. O SLO correto usa percentis: `p99 < 150 ms` **e** `p99.9 < 1 s`, ambos com contexto de carga.

**B2:** Ganho máximo (eliminação completa) = `1 / (1 − 0,12) = 1,136×` (+13,6%). Ganho real com uma biblioteca 10× mais rápida = `1 / (0,88 + 0,12/10) = 1,122×` (+12,2%) — praticamente o mesmo, o que ilustra o ponto: quando a fração é pequena, *quão* melhor a alternativa é quase não importa. Para um SLO de 2× (+100%), ambos são insuficientes. O gargalo dominante está em outro componente; não priorize.

**B3:** Sem isolamento de variáveis: (1) não se sabe qual mudança causou a melhora — impossível fazer rollback seletivo quando uma delas causar problema depois; (2) as mudanças podem se cancelar parcialmente, escondendo que uma delas piorou o sistema; (3) se as três juntas resolvem 50%, você pode ter mascarado a causa raiz em vez de corrigi-la; (4) em incidente, cada mudança é um risco adicional em produção — três riscos simultâneos sem ganho de informação.

**I1:** Com JMeter síncrono, quando o servidor leva 2.000 ms por requisição, cada thread envia 0,5 req/s. As requisições que *deveriam* ter sido enviadas durante a lentidão nunca existem. As duas direções do engano: (a) **latência subestimada** — os picos aparecem como eventos isolados, não como uma fila inteira de usuários esperando, e o p99 fica artificialmente baixo; (b) **capacidade superestimada** — o gerador reduz a carga oferecida exatamente quando o servidor não dá conta, então o sistema nunca é empurrado ao ponto de ruptura e o teste "prova" uma capacidade que não existe. Correção: injeção por schedule (Gatling `constantUsersPerSec`, k6 com `constant-arrival-rate`) e `recordValueWithExpectedInterval` no histograma.

**I2:** (1) Não fazer mudanças; congelar o estado. (2) JFR: `jcmd $(pgrep -f OrderService) JFR.start duration=120s settings=profile filename=/tmp/incident.jfr`. (3) Três dumps de thread com 15 s de intervalo: `jcmd <PID> Thread.dump_to_file -format=json /tmp/td-1.json` (formato JSON porque `jstack` não lista virtual threads). (4) Revisar o GC log das últimas 2 h e anotar o uptime de cada instância, para separar "mudou às 15h" de "degrada com o tempo de execução".

**I3:** `N = λ × R = 1.000 × 0,150 = 150` requisições simultâneas. Com pool de 100 threads, ao atingir 100 em voo as requisições adicionais enfileiram. A fila aumenta `R`, que pela Lei de Little aumenta o `N` necessário — espiral crescente, até o pool rejeitar requisições ou a latência estabilizar em um patamar alto determinado pelo tamanho da fila. O Módulo 1.1.3 formaliza o cálculo e o fator de segurança.

**A1:** Safepoint bias. Profilers que amostram em safepoint só enxergam a thread nos pontos onde o JIT inseriu polls — backedges de loop e retornos de método —, e o JIT **omite** o poll em counted loops (contador `int`, limite conhecido). Um hot loop desse tipo pode consumir 80% do CPU e aparecer em quase nenhuma amostra; o tempo é atribuído ao próximo ponto amostrável, distorcendo o flame graph. Ferramentas: (a) **async-profiler** com `AsyncGetCallTrace`, que amostra fora de safepoint — madura, mas depende de `perf_events` no Linux para o modo CPU e precisa de `perf_event_paranoid` adequado; (b) **JFR CPU-Time Profiling (JEP 509)**, que usa timers de CPU do kernel — mas é **experimental** no JDK 25 e só existe no Linux.

**A2:** *Evidência no JFR:* eventos `jdk.Deoptimization` concentrados na janela de degradação, com `reason` do tipo `class_check`/`unstable_if` e o `compileId` de um método do hot path; em seguida, eventos `jdk.Compilation` recompilando o mesmo método. Correlacione com `jdk.ClassLoad` — o gatilho típico é um tipo novo aparecendo no call site. *Hipótese concorrente a descartar primeiro:* **warmup**. Segunda de manhã é exatamente quando o tráfego volta após o fim de semana; se as instâncias foram recicladas ou escaladas para zero, o p99 alto por 30 minutos é JIT frio, não deoptimização — e o sintoma é idêntico. Distinga pelo uptime das instâncias e pela presença de execução em tier 0/3 no início da janela. Uma terceira hipótese: um job semanal disputando recursos. *Mudança arquitetural:* estabilizar a forma dos call sites (evitar que um tipo raro só apareça segunda-feira, por exemplo aquecendo o caminho no startup); e, no baseline 25, reduzir a janela de código frio com o AOT cache do Projeto Leyden (JEPs 483/514/515), tratado no Módulo 1.4.1.

**A3:**

```java
@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Warmup(iterations = 5, time = 2, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 3, timeUnit = TimeUnit.SECONDS)
@Fork(value = 2, jvmArgs = {"-Xms1g", "-Xmx1g"})
@Threads(4)
public class CacheBenchmark {

    private Map<Integer, String> syncMap;
    private Map<Integer, String> concurrentMap;

    @Setup(Level.Trial)          // ver justificativa abaixo
    public void setup() {
        syncMap = Collections.synchronizedMap(new HashMap<>());
        concurrentMap = new ConcurrentHashMap<>();
        for (int i = 0; i < 10_000; i++) {
            syncMap.put(i, "value-" + i);
            concurrentMap.put(i, "value-" + i);
        }
    }

    @Benchmark
    public String synchronizedHashMap() {
        return syncMap.get(ThreadLocalRandom.current().nextInt(10_000));
    }

    @Benchmark
    public String concurrentHashMap() {
        return concurrentMap.get(ThreadLocalRandom.current().nextInt(10_000));
    }
}
```

Execução: `java -jar target/benchmarks.jar -prof gc CacheBenchmark`.

*Justificativa do `Level`:* `Level.Trial` é o correto **porque este benchmark é read-only** — nenhuma iteração altera o estado, então não há nada a restaurar entre iterações, e pagar o custo de repopular 10.000 entradas a cada iteração só adicionaria ruído. Se o benchmark incluísse `put`, o mapa cresceria durante a medição e o resultado passaria a depender da duração da iteração (o erro corrigido no laboratório da Seção 7): aí `Level.Iteration` seria obrigatório. `Level.Invocation` está errado nos dois casos — o custo do fixture entraria na medição de cada operação.

*Leitura esperada do resultado:* com 4 threads e acesso concorrente, a diferença mede **contenção**, não a estrutura de dados em si. Repita com `@Threads(1)` para separar as duas contribuições — sem disputa, a diferença deve encolher drasticamente, o que é exatamente o ponto do Anti-pattern 3.

</details>

---

## 13. Resumo Executivo

- **Performance engineering é método científico:** SLO → observar → hipótese → medir → otimizar (uma variável) → validar. Pular qualquer fase multiplica o custo de investigação.
- **Observe antes de formular hipótese:** dois minutos de JFR identificam o gargalo real. Sem dados, hipóteses são folclore — e as investigações duram dias em vez de horas.
- **Validar é explicar o mecanismo, não ver o gráfico melhorar:** uma correção creditada por coincidência temporal entra no runbook e é repetida. Enumere tudo o que mudou junto — inclusive o restart embutido no deploy.
- **SLOs precisam de percentis:** a média de latência esconde o comportamento de cauda que afeta os clientes reais. p99 e p99.9 são obrigatórios.
- **Lei de Amdahl como filtro:** antes de otimizar qualquer componente, calcule o ganho máximo teórico. Se não fecha o gap do SLO, o esforço é desperdício — o gargalo real está em outro lugar.
- **Lei de Little para sizing:** `N = λ × R`. Um pool insuficiente com latência crescente entra em espiral. Projete para a concorrência necessária, não para o throughput alvo isolado.
- **Uma variável por vez:** a única forma de atribuir causalidade, fazer rollback seletivo e entender interações entre mudanças.
- **Baseline documentado é obrigatório:** sem referência quantificada — JDK, flags, hardware, carga —, "melhorou" é opinião, não dado de engenharia.
- **A JVM tem artefatos de medição próprios:** warmup de JIT, safepoint bias, dead-code elimination e GC como ruído. JMH e async-profiler existem porque `System.currentTimeMillis()` em loop não mede nada útil.
- **Coordinated omission engana em duas direções:** subestima a latência de cauda e superestima a capacidade. Use geradores que injetam por schedule (Gatling, k6 com taxa de chegada constante), não por resposta.
- **Utilização de 90% não é "10% de folga":** pela teoria de filas M/M/1, a latência total a 90% é 10× o tempo de serviço — 5× a de um sistema a 50%. SLOs de latência exigem recursos abaixo de 70–75%.
- **Um resultado que muda com a duração da medição não é uma medição:** é estado acumulado se disfarçando de performance. Vale para o benchmark da Seção 7 e para o incidente da Seção 1.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.1.2

Este módulo estabeleceu que toda medição de latência deve usar percentis — p50, p90, p99, p99.9 — e que médias são insuficientes para SLOs. O **Módulo 1.1.2 — Estatística para Performance: Percentis, HdrHistogram e Por que Médias Mentem** aprofunda exatamente essa base estatística, e explica por que o `ConcurrentHistogram` usado na correção da Seção 8 resolve o problema que a `ArrayList` criou.

### O que você aprenderá

- Como percentis são calculados e quais suas limitações (amostragem vs. população).
- Por que ordenar uma lista para calcular o p99 é O(n log n) e como o HdrHistogram torna o custo independente do número de amostras.
- Como detectar e corrigir coordinated omission programaticamente com `recordValueWithExpectedInterval`.
- Distribuições bimodais: como identificar que o sistema tem dois regimes de performance distintos (ex.: cache hit vs. cache miss).
- Por que percentis não podem ser combinados por aritmética, e qual é a operação correta.

### Evolução de conhecimento

No Módulo 1.1.1 você aprendeu **que** percentis importam e **quando** aplicar o método. No 1.1.2 você aprenderá **como** calculá-los corretamente sob diferentes condições e **por que** certas ferramentas produzem respostas matematicamente corretas mas computacionalmente inadequadas para produção — o defeito exato do caso da Seção 8.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Brendan Gregg — *Systems Performance* (2ª ed., 2020), Cap. 2 | Livro | Metodologia USE, workload characterization, investigação de produção. Capítulo 2 é leitura obrigatória. |
| Gil Tene — "How NOT to Measure Latency" (QCon London 2015) | Vídeo | Demonstra coordinated omission com dados reais. Assista antes do Módulo 1.8.1. |
| Aleksey Shipilëv — "Benchmarking: You're Doing It Wrong" (JVMLS) e a série *JVM Anatomy Quarks* | Slides + posts | Dead-code elimination, custo real de alocação e de locks, safepoint bias — todos com metodologia reproduzível. |
| JEP 509 — JFR CPU-Time Profiling | JEP | A resposta do próprio JDK ao safepoint bias. Leia o "Motivation" para entender o problema pela ótica dos autores do runtime. |
| Neil Gunther — Universal Scalability Law | Artigo | Modelo matemático de por que sistemas não escalam linearmente. Aprofundado no Módulo 2.1.1. |
| HdrHistogram — README + JavaDoc (GitHub) | Documentação | A biblioteca correta para percentis precisos com correção de coordinated omission. |
| OpenJDK JMH Samples — GitHub | Código | `JMHSample_08_DeadCode`, `JMHSample_12_Forking`, `JMHSample_22_FalseSharing`. |
| Google SRE Book — Cap. 4: Service Level Objectives | Online (gratuito) | Como o Google define SLIs, SLOs e SLAs em escala. |
