# Módulo 1.6.1 — JFR e async-profiler: Primeiros Passos

> **Pré-requisitos:** [Módulo 1.1.1 (Metodologia)](modulo-1.1.1-metodologia-performance-engineering.md), [Módulo 1.1.2 (Estatística)](modulo-1.1.2-estatistica-para-performance.md), [Módulo 1.2.1 (Mapa da JVM)](modulo-1.2.1-mapa-da-jvm.md), [Módulo 1.3.1 (GC Foundations)](modulo-1.3.1-gc-foundations.md), [Módulo 1.5.2 (Threads e Virtual Threads)](modulo-1.5.2-threads-virtual-threads.md)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS · async-profiler 4.x · Linux x86-64

---

## 1. Contexto e Motivação

### Qual problema isso resolve

"Nossa aplicação está lenta" é a frase de abertura de praticamente toda investigação de performance. A pergunta que segue é: **onde** está sendo gasto o tempo? Sem responder isso empiricamente, qualquer otimização é um chute — e chutes erram, porque a intuição do desenvolvedor é treinada em *complexidade percebida do código*, não em *fração do tempo consumida*.

Os dois nunca coincidem por acaso. Um algoritmo O(n log n) que você escreveu com esforço e revisou três vezes ocupa espaço desproporcional na sua memória; a chamada de serialização de uma linha, escondida atrás de um `toString()` implícito, não ocupa nenhum. O profiler existe para desfazer exatamente esse viés.

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Uma equipe recebe reclamações de lentidão no processamento de imagens de produtos. O engenheiro mais experiente faz code review e propõe otimizar o algoritmo de resize — "obviamente o gargalo". Dias de trabalho depois, ganho nulo. Um profiler mostra em uma execução de 30 segundos que a fração dominante do tempo estava em desserialização JSON: os metadados de produto eram lidos várias vezes por processamento, sem cache. O resize ocupava uma fatia de um dígito. O código que parecia lento não era o culpado — e não era o culpado justamente porque *parecia*, e por isso já tinha recebido atenção antes.

### Por que isso importa

Profilers são o único caminho para diagnóstico preciso de performance. Sem eles:

- Otimizações são baseadas em suposições, e suposições erram sistematicamente na direção do código que você lembra de ter escrito.
- Regressões em produção ficam sem diagnóstico: quando o incidente passa, a evidência passa junto.
- O esforço se concentra onde o ganho é limitado. Depois que o profiler diz *onde* está o tempo, a [Lei de Amdahl (Módulo 1.1.1, §3)](modulo-1.1.1-metodologia-performance-engineering.md) diz *quanto* vale otimizar aquilo — nessa ordem, nunca na inversa.

JFR e async-profiler são as duas ferramentas fundamentais da JVM porque cobrem casos complementares: JFR para observabilidade contínua, sempre ligada, cobrindo o runtime inteiro; async-profiler para diagnóstico cirúrgico de CPU, alocação e lock, com resolução que o JFR não oferece.

### Impacto real em produção

**Tabela 1.6.1-1 — Sintoma observado × o que o profiler revela**

| Sintoma | O que o profiler revela | Ferramenta de primeira escolha |
|---|---|---|
| CPU alta sem throughput proporcional | Hotspot de CPU: loop, serialização, regex, hashing | async-profiler `-e cpu` |
| Latência alta com CPU baixa | Threads fora da CPU: I/O, park, monitor, sleep | async-profiler `-e wall -t`; JFR eventos de bloqueio |
| Memória crescendo sem parar | Callsite de alocação; objetos retidos | async-profiler `-e alloc`; heap dump |
| Picos esporádicos de latência | Pausa de GC, safepoint longo, contenção pontual | JFR (`jdk.GarbageCollection`, `jdk.SafepointLatency`) |
| Degradação gradual ao longo do dia | Leak de heap, de thread ou de metaspace | JFR contínuo + heap dump comparativo |
| Incidente que já terminou | Qualquer um dos anteriores, retrospectivamente | JFR com rolling buffer — e só ele |

### Sintomas comuns de falta de profiling

- A equipe gasta semanas otimizando código que não é o gargalo, e o SLO não se move.
- Incidente de madrugada sem evidência alguma, porque o JFR não estava ligado.
- Horas de debate sobre "o que pode estar lento", sem dado que decida a discussão.
- Fixes aplicados sem baseline: ninguém consegue provar que a mudança ajudou, e ela nunca é revertida.

---

## 2. Fundamentos Conceituais

### O modelo mental: dois eixos, não uma ferramenta melhor

Antes de qualquer comando, fixe o modelo. Todo profiler responde a uma pergunta de duas coordenadas:

1. **Que relógio ele conta?** *CPU time* (a thread estava executando num core) ou *wall-clock time* (o tempo passou, a thread estando ou não na CPU). São medidas diferentes, e a diferença entre elas — o **off-CPU time** — é onde vive quase toda latência de serviço.
2. **Como ele obtém a amostra?** Interrompendo periodicamente (*sampling*) ou instrumentando cada chamada (*instrumentation*).

Nenhum profiler é "melhor". Um profiler de CPU aplicado a um serviço que espera o banco de dados vai reportar, corretamente, que quase não há trabalho de CPU — e o engenheiro conclui, incorretamente, que "não há gargalo". O erro não foi da ferramenta; foi da escolha do relógio.

### Definições fundamentais

**Profiler.** Ferramenta que atribui consumo de um recurso (tempo de CPU, tempo de parede, bytes alocados, tempo de espera em lock) a posições no código, tipicamente a call stacks.

**Sampling profiler.** Interrompe periodicamente e captura a call stack corrente. Estima a distribuição do recurso estatisticamente. Overhead tipicamente baixo e — mais importante — **proporcional à frequência de amostragem, não ao volume de chamadas do programa**. É por isso que sampling escala para produção: um método chamado um bilhão de vezes custa o mesmo a observar que um chamado mil vezes.

**Instrumentation profiler.** Intercepta entrada e saída de cada método (por bytecode ou por agente nativo) e registra a duração exata. Cobre 100% das chamadas, mas o custo é proporcional ao número de chamadas — e métodos pequenos e muito chamados, que são justamente os que o JIT inlina, ficam desproporcionalmente caros. Além do overhead, a instrumentação **impede o inlining** desses métodos, o que muda o código que está sendo medido.

**JFR (JDK Flight Recorder).** Framework de eventos embutido na JVM, open-source desde o JDK 11 ([JEP 328](https://openjdk.org/jeps/328)) e retroportado ao 8u262. Não é apenas um profiler: é um barramento de eventos do runtime inteiro (GC, JIT, class loading, threads, I/O, safepoints) que *inclui* um sampler de método.

**async-profiler.** Profiler externo que amostra por sinal, capturando a stack via `AsyncGetCallTrace` — uma função exportada da libjvm, sem especificação pública. Cobre CPU, wall-clock, alocação, contenção de lock, memória nativa e contadores de hardware.

**Flame graph.** Visualização hierárquica de stack traces agregados; a largura de cada frame é proporcional às amostras em que ele apareceu. Criado por Brendan Gregg em 2011, na Joyent, durante uma investigação de CPU no MySQL ([brendangregg.com/flamegraphs.html](https://www.brendangregg.com/flamegraphs.html)). Objeto do [Módulo 1.6.2](modulo-1.6.2-flame-graphs.md).

**Safepoint.** Ponto do código em que a JVM pode inspecionar ou modificar o estado de uma thread com segurança, porque o mapa de oops é conhecido ali. Coberto em profundidade no [Módulo 1.2.1](modulo-1.2.1-mapa-da-jvm.md).

**Safepoint bias.** Distorção sistemática de profilers cuja amostra só pode ser tomada em safepoints: código que executa longos trechos entre safepoints é subamostrado, e a distorção não é aleatória — ela concentra o erro exatamente no código mais otimizado pelo JIT, que é o que você mais quer enxergar.

### Diferenciação: três conceitos frequentemente confundidos

| Confusão comum | Distinção correta |
|---|---|
| "Overhead do profiler" = "erro do profiler" | Overhead é custo; viés é erro sistemático. Um profiler de 0,5% de overhead com safepoint bias produz resultado **errado** e barato. Um de 3% sem viés produz resultado **certo** e caro. Latência de diagnóstico e correção do diagnóstico são eixos independentes |
| "CPU profiling" = "profiling" | CPU profiling responde "onde a thread queima ciclos". Em serviço I/O-bound, isso pode ser 5% do tempo de resposta. O resto exige wall-clock ou eventos de bloqueio |
| "O método aparece no topo" = "o método é o gargalo" | Aparecer no topo significa consumir tempo *diretamente*. Pode ser um método barato chamado de forma absurdamente frequente — o defeito está no chamador, não nele |

### Terminologia técnica

**Tabela 1.6.1-2 — Termos usados neste módulo**

| Termo | Significado |
|---|---|
| `TLAB` | Thread-Local Allocation Buffer — fatia do Eden reservada por thread, onde a alocação é um bump de ponteiro sem sincronização ([Módulo 1.3.1](modulo-1.3.1-gc-foundations.md)) |
| `JVMTI` | JVM Tool Interface — API C **especificada** para ferramentas de diagnóstico (ciclo de vida do agente, callbacks de classe e de código compilado) |
| `AsyncGetCallTrace` (AGCT) | Função exportada da libjvm, **não pertencente a JVMTI**, sem especificação pública, segura para chamar de dentro de um signal handler |
| `perf_events` | Interface do kernel Linux para contadores de hardware e software; base do `perf` |
| `SIGPROF` | Sinal Unix usado pelo async-profiler para interromper a thread e coletar a amostra |
| Rolling buffer | Modo de gravação em que os dados mais antigos são descartados ao atingir `maxsize`/`maxage` — o "black box recorder" |
| `jcmd` | Ferramenta de diagnóstico do JDK para enviar comandos a uma JVM em execução |
| `JMC` | JDK Mission Control — GUI de análise de arquivos `.jfr` |
| Wall-clock time | Tempo real decorrido, independentemente do estado da thread |
| CPU time | Tempo em que a thread esteve efetivamente executando num core |
| Off-CPU time | Wall-clock − CPU: tempo em que a thread existia mas não executava |

### Classificações

**Tabela 1.6.1-3 — Mecanismos de coleta**

| Mecanismo | Custo cresce com | Viés característico | Uso adequado |
|---|---|---|---|
| Sampling por safepoint | frequência de amostragem | safepoint bias | histórico; hoje mitigado (§4) |
| Sampling por sinal (AGCT) | frequência de amostragem | perda de amostras em estados não-caminháveis | diagnóstico de CPU em produção |
| Sampling por CPU timer | CPU consumida | nenhum conhecido de safepoint | `jdk.CPUTimeSample`, experimental no 25 |
| Instrumentação de bytecode | número de chamadas | impede inlining; distorce métodos pequenos | staging, tracing dirigido |
| Contadores de hardware | frequência de amostragem | requer `perf_events` | cache miss, branch miss |

**Tabela 1.6.1-4 — Modos do async-profiler (`-e`)**

| Modo | O que amostra | Quando usar |
|---|---|---|
| `cpu` | threads executando em CPU (engine `perf`, com stacks de kernel) | hotspot de CPU |
| `ctimer` | idem, via timers POSIX de CPU por thread; **dispensa `perf_events`**, sem stacks de kernel | container restrito |
| `itimer` | idem, via `setitimer`; menos preciso | fallback final |
| `wall` | todas as threads no intervalo, independentemente do estado | latência, I/O, serviços REST |
| `alloc` | alocações, via callbacks de TLAB | pressão de GC, objetos temporários |
| `lock` | contenção de monitores e de locks `j.u.c.` | saturação de seção crítica |
| `nativemem` | `malloc`/`calloc`/`realloc`/`free` (4.x) | leak off-heap |
| `cache-misses` e outros eventos de `perf` | contadores de hardware | localidade de dados |

---

## 3. Base Teórica

### Amostragem: quantas amostras bastam

Um sampling profiler a `N` amostras por segundo durante `T` segundos coleta `n = N × T` amostras. Se um frame aparece em `M` delas, a estimativa da fração de tempo é `p̂ = M/n`, e o erro padrão dessa proporção é:

```
SE(p̂) = √( p̂ · (1 − p̂) / n )

Intervalo de confiança de 95%:  p̂ ± 1,96 · SE(p̂)
```

O que decide se você pode confiar num frame **não é o erro absoluto — é o erro relativo** `SE/p̂`. Erro absoluto sempre encolhe conforme `p̂` diminui, o que produz a ilusão de precisão crescente em frames cada vez mais raros.

**Tabela 1.6.1-5 — Precisão por largura de frame (n = 6.000 amostras: 100 Hz × 60 s)**

| Largura `p̂` | Amostras `M` | SE absoluto | IC 95% | **Erro relativo** | Leitura |
|---|---|---|---|---|---|
| 50% | 3.000 | 0,65% | ±1,27% | **1,3%** | sólido |
| 10% | 600 | 0,39% | ±0,76% | **3,9%** | sólido |
| 1% | 60 | 0,13% | ±0,25% | **13%** | ordem de grandeza apenas |
| 0,5% | 30 | 0,09% | ±0,18% | **18%** | ordem de grandeza apenas |
| 0,1% | 6 | 0,04% | ±0,08% | **41%** | ruído |

> **Armadilha:** um frame com ±0,08% de erro absoluto parece o dado mais preciso da tela. Ele é o mais impreciso: 41% de incerteza relativa. Sempre leia a **contagem de amostras** no tooltip, não só o percentual.

**Regra operacional:** para tratar um frame como real, exija na ordem de **100 amostras** (≈10% de erro relativo). Para distinguir com segurança dois frames de larguras próximas, exija bem mais. Se o frame de interesse é raro, a resposta é aumentar `n` — profiling mais longo ou intervalo menor (`-i 1ms`) — e não olhar mais fixamente para o mesmo gráfico.

> **Insight:** esta é a mesma aritmética de tamanho de amostra do [Módulo 1.1.2](modulo-1.1.2-estatistica-para-performance.md). Um flame graph é um histograma com esteroides visuais; ele não está isento das regras de amostragem só por ser bonito.

### Safepoint bias: por que o viés é o pior tipo de erro

Amostrar só em safepoints não introduz ruído aleatório — introduz erro **correlacionado com a otimização do código**:

```
for (int i = 0; i < 10_000_000; i++) {
    result += heavyMath(i);      // inlinado; loop counted; strip-mined pelo C2
}
```

O C2 elimina o poll de safepoint do corpo de um counted loop e o reinsere apenas na borda das tiras (loop strip mining). Um profiler que só amostra em safepoints tem probabilidade quase nula de pegar a thread *dentro* do trecho quente, e `heavyMath()` aparece com uma fração ínfima do tempo — enquanto o método que chama o loop, cujo retorno é um safepoint, absorve o crédito.

A gravidade é essa: o viés é **máximo exatamente no código mais otimizado**, que é o código que você foi investigar. Ruído aleatório some com mais amostras; viés sistemático não some nunca — mais amostras só produzem uma estimativa errada mais estreita.

> **Específico de versão:** a afirmação "o JFR tem safepoint bias" vale até o JDK 24. No JDK 25, o [JEP 518](https://openjdk.org/jeps/518) reestruturou a amostragem justamente para minimizá-lo, e o [JEP 509](https://openjdk.org/jeps/509) acrescentou um sampler que não depende de safepoints. Ver §4 antes de repetir a frase.

### Observer Effect

Medir altera o sistema medido, e o modo de alterar importa mais que a magnitude. Um profiler que torna o código 30% mais lento reduz a contenção de locks (as threads chegam menos à seção crítica por segundo) e pode fazer o gargalo que você investiga **desaparecer** do perfil. O erro não é o overhead — é a mudança de regime.

**Tabela 1.6.1-6 — Ordem de grandeza de overhead (indicativa; depende fortemente do workload — meça no seu)**

| Abordagem | Ordem de grandeza | Custo cresce com |
|---|---|---|
| JFR `settings=default` | fração de 1% | taxa de eventos do runtime |
| JFR `settings=profile` | poucos por cento | idem, mais o sampler a 10 ms |
| async-profiler `cpu`/`ctimer` | poucos por cento | frequência de amostragem |
| async-profiler `alloc` | baixo a moderado | **taxa de alocação** (refills de TLAB) |
| Agente de instrumentação (sampling) | moderado | número de métodos instrumentados |
| Agente de instrumentação (tracing) | alto a proibitivo | **número de chamadas** |

> **Medido:** os valores acima são faixas indicativas, não medições. O laboratório da §7 produz os números do *seu* ambiente; o Protocolo de Veracidade proíbe apresentá-los como colhidos.

---

## 4. Funcionamento na JVM

### JFR: arquitetura de eventos

O JFR é um pipeline de três estágios, projetado para que o caminho de escrita do evento nunca tome lock nem aloque no heap Java:

```mermaid
flowchart TD
    A["Thread da aplicação<br/>evento ocorre"] --> B["Buffer thread-local<br/>threadbuffersize = 8 KB (default)"]
    B -->|"buffer cheio"| C["Buffers globais<br/>dimensionados a partir de memorysize"]
    C -->|"disk=true"| D["Chunks no repositório em disco"]
    C -->|"maxsize / maxage atingidos"| E["Descarte dos chunks mais antigos<br/>(rolling buffer)"]
    D --> F["JFR.dump / dumponexit → arquivo .jfr"]
    D --> G["RecordingStream → consumo em tempo real"]
```

O buffer por thread é pequeno de propósito: `threadbuffersize` tem default de **8 KB** (mínimo 4 KB), conforme o [java(1) do JDK 25](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html). A consequência prática aparece em aplicações com taxa de eventos muito alta: o buffer local satura e a transferência para os buffers globais passa a dominar. É esse o sintoma que `-XX:FlightRecorderOptions=threadbuffersize=...,memorysize=...` corrige — e é o único motivo legítimo para mexer nessas flags.

> **Armadilha:** com `disk=false`, tudo vive em memória e o histórico é limitado pelos buffers. Para o papel de black box recorder você quer `disk=true` (default) com `maxage`/`maxsize` explícitos.

### JFR: eventos que importam neste módulo

**Tabela 1.6.1-7 — Eventos built-in e seus defaults no JDK 25** (conferidos em `default.jfc` e `profile.jfc` da tag `jdk-25+36`)

| Evento | O que captura | `default.jfc` | `profile.jfc` |
|---|---|---|---|
| `jdk.ExecutionSample` | stack de thread executando código Java | período **20 ms** | período **10 ms** |
| `jdk.NativeMethodSample` | stack com método nativo no topo | período 20 ms | período 20 ms |
| `jdk.CPUTimeSample` | amostra por **CPU time** (JEP 509) | **desabilitado**, throttle 500/s | **desabilitado**, throttle 10 ms |
| `jdk.ObjectAllocationSample` | tipo alocado + stack, amostrado por taxa | throttle **150/s** | throttle **300/s** |
| `jdk.JavaMonitorEnter` | contenção ao **entrar** em `synchronized` | threshold **20 ms** | threshold **10 ms** |
| `jdk.JavaMonitorWait` | `Object.wait()` | threshold 20 ms | threshold 10 ms |
| `jdk.ThreadPark` | `LockSupport.park` — `j.u.c.`, pools, semáforos | threshold 20 ms | threshold 10 ms |
| `jdk.ThreadSleep` | `Thread.sleep()` | threshold 20 ms | threshold 10 ms |
| `jdk.SocketRead` / `Write`, `jdk.FileRead` / `Write` | I/O bloqueante: host/path, bytes, duração | threshold **1 ms** | threshold 1 ms |
| `jdk.VirtualThreadPinned` | pinning de virtual thread + stack | threshold 20 ms | threshold 20 ms |
| `jdk.SafepointLatency` | latência de safepoint (novo no 25, JEP 518) | habilitado | habilitado |
| `jdk.MethodTiming` / `jdk.MethodTrace` | timing e tracing de métodos (JEP 520) | habilitados, **filtro vazio** | idem |
| `jdk.GarbageCollection`, `jdk.G1GarbageCollection` | duração, causa, fases | habilitados | habilitados |
| `jdk.Compilation` | método compilado, nível, duração | habilitado | habilitado |

> **Armadilha:** `jdk.MethodTiming` e `jdk.MethodTrace` aparecem como `enabled=true` nos dois arquivos de configuração, mas com `filter` **vazio** — ou seja, não emitem nada até você nomear os métodos. Ver "não vem evento nenhum" e concluir que o JEP 520 não funciona é o erro previsível aqui.

### JFR: o mapeamento estado → evento (referência canônica do curso)

Este é o ponto onde mais diagnósticos descarrilam, e o erro é sempre o mesmo: usar `jdk.JavaMonitorWait` como sinônimo de "thread bloqueada".

**Tabela 1.6.1-8 — Onde cada tipo de espera aparece**

| O que o código faz | Estado da thread | Evento JFR | Threshold (default / profile) |
|---|---|---|---|
| Entra em `synchronized` já tomado | `BLOCKED` | **`jdk.JavaMonitorEnter`** | 20 ms / 10 ms |
| `Object.wait()` | `WAITING` / `TIMED_WAITING` | **`jdk.JavaMonitorWait`** | 20 ms / 10 ms |
| `ReentrantLock`, `Semaphore`, `BlockingQueue`, `CountDownLatch`, **pool de conexões** | `WAITING` / `TIMED_WAITING` | **`jdk.ThreadPark`** | 20 ms / 10 ms |
| `Thread.sleep()` | `TIMED_WAITING` | `jdk.ThreadSleep` | 20 ms / 10 ms |
| Lê de socket / arquivo | `RUNNABLE` (!) | `jdk.SocketRead` / `jdk.FileRead` | 1 ms / 1 ms |
| Virtual thread presa ao carrier | — | `jdk.VirtualThreadPinned` | 20 ms / 20 ms |

Três consequências que vale gravar:

1. **Espera em pool de conexões não é contenção de monitor.** HikariCP faz handoff via `ConcurrentBag`, que estaciona a thread com `LockSupport.park`. Procurar isso em `jdk.JavaMonitorEnter` não encontra nada, e a conclusão errada — "não há contenção" — é confortável demais para ser questionada. Ver [Módulo 1.8.2](modulo-1.8.2-connection-pools-db.md).
2. **I/O bloqueante deixa a thread em `RUNNABLE`.** O estado da JVM não distingue "executando" de "esperando o kernel devolver bytes". Um thread dump cheio de `RUNNABLE` em `SocketRead` não é sinal de CPU-bound.
3. **Os thresholds escondem contenção fina.** Com 20 ms (ou 10 ms em `profile`), mil esperas de 3 ms por segundo — três segundos de espera acumulada por segundo de parede — geram **zero eventos**.

```bash
# Tornar visível contenção de granularidade fina (custo: muito mais eventos):
jcmd <pid> JFR.start name=fine settings=profile \
     jdk.JavaMonitorEnter#threshold=1ms \
     jdk.ThreadPark#threshold=1ms \
     jdk.SocketRead#threshold=1ms \
     duration=2m filename=fine.jfr
```

> **Insight:** todo evento de duração no JFR tem threshold, e todo threshold é uma decisão sobre o que você concorda em não ver. O default é escolhido para overhead baixo em produção, não para o seu diagnóstico. Ao concluir "não há contenção", verifique antes se você **podia** tê-la visto.

### JFR: como o sampling de método funciona (e o que mudou no JDK 25)

Esta é a parte que mais material desatualizado descreve errado. Nenhuma das três variantes usa JVMTI.

**Até o JDK 24.** Uma thread interna do JFR (`JfrThreadSampler`) acorda no período configurado, **suspende** uma thread-alvo e tenta caminhar a pilha dela a partir de fora. Duas consequências: a pilha só é caminhável se a thread estiver num estado conhecido — do contrário a amostra é descartada, o que é a origem do **safepoint bias** do JFR — e o stack walking externo sobre estruturas em movimento foi fonte histórica de instabilidade, notadamente com ZGC.

**JDK 25 — [JEP 518](https://openjdk.org/jeps/518), Cooperative Sampling.** A sampler thread continua suspendendo a alvo, mas não tenta mais interpretar a pilha: registra apenas **program counter e stack pointer** num pedido enfileirado numa fila thread-local, marca a thread para parar no próximo safepoint e a retoma imediatamente. No safepoint, o próprio código de handling consome a fila e reconstrói o stack trace **ajustando para o deslocamento até o safepoint**. O resultado é amostragem segura por construção e viés minimizado. O JEP também traz o evento `jdk.SafepointLatency`.

**JDK 25 — [JEP 509](https://openjdk.org/jeps/509), CPU-Time Profiling (experimental, Linux).** Um caminho totalmente diferente: timers de CPU do Linux disparam `SIGPROF` quando a thread consome uma quantidade de **tempo de CPU**, e a amostra vira `jdk.CPUTimeSample`. Duas propriedades que o `jdk.ExecutionSample` não tem: a amostragem é proporcional à CPU efetivamente queimada (uma thread bloqueada não gera amostras) e **frames nativos entram no perfil**.

```mermaid
flowchart LR
    subgraph antes["JDK ≤ 24 — jdk.ExecutionSample"]
        A1[sampler thread] -->|suspende| A2[thread-alvo]
        A2 -->|caminha a pilha de fora| A3["amostra<br/>(descartada se não-caminhável)"]
    end
    subgraph jep518["JDK 25 — JEP 518"]
        B1[sampler thread] -->|"suspende, grava PC+SP"| B2[fila thread-local]
        B2 --> B3[próximo safepoint]
        B3 -->|"reconstrói + ajusta viés"| B4[amostra]
    end
    subgraph jep509["JDK 25 — JEP 509 (experimental, Linux)"]
        C1["CPU timer do kernel"] -->|SIGPROF| C2["handler na própria thread"]
        C2 --> C3["jdk.CPUTimeSample<br/>inclui frames nativos"]
    end
```

```bash
# Habilitar o sampler por CPU-time (desligado por default nos dois .jfc):
java -XX:StartFlightRecording:jdk.CPUTimeSample#enabled=true,filename=cpu.jfr -jar app.jar
```

> **Específico de versão:** `jdk.CPUTimeSample` é **experimental** e **apenas Linux** no JDK 25. Trate como instrumento de investigação, não como configuração padrão de produção.

### async-profiler: mecanismo

```
1. O agente é carregado (asprof injeta via socket de attach, ou -agentpath na linha de comando).
2. Resolve AsyncGetCallTrace na libjvm por dlsym.
   → AGCT é um símbolo EXPORTADO do HotSpot, não faz parte de JVMTI:
     não tem especificação, não tem capability associada, pode mudar sem aviso.
     Sua propriedade útil: é seguro chamá-la de dentro de um signal handler.
3. Registra um signal handler (SIGPROF por default; ajustável com --signal).
4. Arma a fonte de disparo, conforme a engine escolhida:
     perf   → perf_event_open, com stacks de kernel      (-e cpu)
     ctimer → timers POSIX de CPU por thread, sem perf    (-e ctimer)
     itimer → setitimer, granularidade grosseira          (-e itimer)
5. A cada disparo, o handler executa NA PRÓPRIA THREAD interrompida, em qualquer
   ponto do código — não há safepoint envolvido — e chama AGCT.
6. AGCT devolve os frames Java (interpretados, C1, C2, incluindo os inlinados,
   que vêm dos metadados do método compilado) ou um código de erro se a thread
   estiver num estado não-caminhável.
7. Os frames nativos, quando pedidos, vêm por caminho separado: --cstack.
8. A stack é agregada num mapa de contagens; ao final, o output é gerado.
```

> **Armadilha:** AGCT não é infalível. Threads em estados não-caminháveis produzem frames de erro que aparecem no flame graph como `[unknown_Java]`, `[not_walkable_Java]` ou similares. Uma fração pequena é normal; uma fração grande indica que o perfil não é confiável, e é aí que `-F stats` ajuda.

**Onde `--cstack` entra — e onde não entra.** `--cstack` controla **exclusivamente** como caminhar a stack **nativa** (C/C++): `fp` (frame pointers, exige `-XX:+PreserveFramePointer` e compilação nativa com `-fno-omit-frame-pointer`), `dwarf` (unwind info DWARF), `vm`/`vmx` (VMStructs do HotSpot, adicionados na série 4.x) e `no`. Por default, a C stack é coletada em `cpu`, `ctimer`, `wall` e eventos de `perf`; eventos de nível Java como `alloc` e `lock` coletam **só** a stack Java.

> **Armadilha:** `--cstack dwarf` **não** tem relação com inlining de Java. Frames Java inlinados pelo C2 já aparecem no flame graph, porque vêm dos metadados do método compilado. Para investigar decisões de inlining, o instrumento é `-XX:+PrintInlining` / JITWatch ([Módulo 1.4.2](modulo-1.4.2-inlining-escape-analysis.md)) — não uma flag de stack walking nativa.

### async-profiler: alocação

A [documentação oficial](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilingModes.md) é explícita quanto ao mecanismo: *"It relies on HotSpot-specific callbacks to receive two kinds of notifications: when an object is allocated in a newly created TLAB; when an object is allocated on a slow path outside TLAB."*

Ou seja: **dois callbacks internos do HotSpot** — `new_tlab` e `outside_tlab`. Não há instrumentação de bytecode, não há `mprotect`, não há page fault, não há notificação de kernel envolvida.

A consequência para a leitura do perfil é direta e precisa ser dita ao aluno:

- A amostragem é dirigida por **refill de TLAB**, não por objeto. Cada amostra representa aproximadamente um TLAB de bytes, não uma alocação.
- Objetos grandes, que vão pelo slow path fora do TLAB, são capturados individualmente e ficam **super-representados** em contagem de amostras relativa a objetos pequenos.
- Um callsite que aloca muito pouco por chamada, mas é chamado com frequência altíssima, aparece corretamente — porque o que importa é o volume acumulado de bytes, que é o que preenche TLABs.
- `--alloc N` define o intervalo de amostragem em bytes, desacoplando o perfil do tamanho do TLAB.

> **Insight:** o perfil de alocação mede **bytes**, e o perfil de CPU mede **tempo**. Um callsite pode dominar um e ser invisível no outro. É exatamente por isso que os dois são coletados juntos: o custo da alocação raramente aparece onde ela acontece — aparece depois, como pausa de GC, atribuída a uma thread completamente diferente ([Módulo 1.3.1](modulo-1.3.1-gc-foundations.md)).

> **Armadilha:** obter um TLAB novo é operação sub-microssegundo (um bump/CAS no ponteiro do Eden). Se você vê pico de latência de milissegundos, o custo **não** está no refill — está no passo seguinte, quando o Eden acaba e dispara coleta. Atribuir o pico ao TLAB é erro de camada.

### JFR × async-profiler

**Tabela 1.6.1-9 — Comparação no baseline (OpenJDK 25 / async-profiler 4.x)**

| Dimensão | JFR | async-profiler |
|---|---|---|
| Origem | embutido na JVM | agente externo |
| Sistemas | todos os suportados pelo JDK | **Linux e macOS** (sem Windows) |
| Sampler de CPU | `jdk.ExecutionSample` (JEP 518 no 25); `jdk.CPUTimeSample` (JEP 509, experimental, Linux) | AGCT por sinal; engines `perf` / `ctimer` / `itimer` |
| Viés de safepoint | minimizado no 25 (JEP 518); ausente no `CPUTimeSample` | não se aplica (amostra por sinal) |
| Frames nativos | com `jdk.NativeMethodSample`; abrangentes no `CPUTimeSample` | com `--cstack fp\|dwarf\|vm\|vmx` |
| Alocação | `jdk.ObjectAllocationSample`, throttle por **taxa de eventos** (150/s, 300/s) | `-e alloc`, amostragem por **bytes** (`--alloc N`) |
| Lock | `JavaMonitorEnter`/`Wait`/`ThreadPark`, com threshold | `-e lock`, com `--lock TIME` |
| Cobertura do runtime | ampla: GC, JIT, class loading, safepoints, I/O, VT | restrita ao que é amostrado |
| Sempre ligado em produção | sim, é o desenho | não; sessão de diagnóstico |
| Eventos customizados | sim (API Java, `@Threshold`, `@Throttle`, `@Contextual`) | não |
| Análise | JMC, `jfr view/print/summary`, `RecordingStream` | HTML interativo, `collapsed`, `jfr`, `otlp`, `jfrconv` |

> **Insight:** a pergunta "JFR ou async-profiler?" quase sempre está mal colocada. O JFR fica ligado o tempo todo e responde *quando* e *o quê*; o async-profiler é anexado quando você já sabe onde olhar e responde *qual callsite*, com resolução maior. E os dois convergem: `asprof -o jfr` grava no mesmo formato, analisável nas mesmas ferramentas.

---

## 5. Ferramentas e Instrumentação

### JFR: iniciando gravações

```bash
# Rolling buffer permanente — a configuração que toda aplicação em produção deveria ter.
# No JDK 25 a forma documentada usa ':' após o nome da flag; '=' continua aceito.
java -XX:StartFlightRecording:name=continuous,maxsize=512m,maxage=4h,settings=default,disk=true \
     -jar app.jar

# Gravação de duração fixa desde o início (útil em lab e em investigação de startup):
java -XX:StartFlightRecording:duration=60s,filename=app.jfr,settings=profile -jar app.jar

# Anexar a um processo em execução:
jcmd <pid> JFR.start name=diag settings=profile duration=5m filename=diag.jfr

# Snapshot do buffer sem interromper a gravação (é isto que você roda no incidente):
jcmd <pid> JFR.dump name=continuous filename=/tmp/incident-$(date +%Y%m%d-%H%M%S).jfr

jcmd <pid> JFR.check          # gravações ativas
jcmd <pid> JFR.stop name=diag # encerra uma gravação nomeada
```

**Settings pré-definidos.** `default.jfc` tem overhead pensado para produção contínua: sampler a 20 ms, thresholds de bloqueio em 20 ms, alocação a 150/s. `profile.jfc` aperta tudo: sampler a 10 ms, thresholds em 10 ms, alocação a 300/s. Ambos deixam `jdk.CPUTimeSample` **desligado**.

> **Armadilha:** `settings=default` **não serve** para method profiling. Um sampler a 20 ms produz 50 amostras/s por thread ativa; pela Tabela 1.6.1-5, um minuto disso mal sustenta afirmações sobre frames de 10%. Para method profiling, `settings=profile` ou um sampler explicitamente configurado.

### JFR: análise em terminal, sem GUI

Servidor e container raramente têm GUI — que é justamente onde o incidente acontece. O JDK traz a ferramenta `jfr`:

```bash
jfr summary recording.jfr          # quantos eventos de cada tipo — sempre o primeiro comando
jfr metadata recording.jfr         # campos disponíveis por evento

# 'jfr view' (JDK 21+) traz dezenas de visões prontas:
jfr view hot-methods recording.jfr          # top métodos por amostras
jfr view contention-by-site recording.jfr   # contenção por callsite
jfr view gc-pause-tree recording.jfr        # pausas de GC por fase
jfr view socket-io-by-host recording.jfr    # I/O de rede agregado por host
jfr view --help recording.jfr               # lista todas as views

# Eventos crus, quando você precisa dos campos:
jfr print --events jdk.JavaMonitorEnter --stack-depth 32 recording.jfr
jfr print --events jdk.ThreadPark --json recording.jfr | jq '.recording.events[0]'
```

> **Insight:** `jfr summary` antes de qualquer análise. Se o evento que você procura tem contagem zero, o problema é de configuração (threshold, filtro, evento desabilitado) e nenhuma quantidade de análise vai produzi-lo.

### JFR: streaming para análise em tempo real

```java
// JDK 14+ — consumo de eventos sem passar por arquivo.
import jdk.jfr.consumer.RecordingStream;
import java.time.Duration;

try (RecordingStream rs = new RecordingStream()) {
    rs.enable("jdk.CPULoad").withPeriod(Duration.ofSeconds(1));
    rs.enable("jdk.GarbageCollection");

    // Contenção de monitor: JavaMonitorEnter, NÃO JavaMonitorWait.
    rs.enable("jdk.JavaMonitorEnter").withThreshold(Duration.ofMillis(10));
    // Espera em j.u.c. / pool de conexões:
    rs.enable("jdk.ThreadPark").withThreshold(Duration.ofMillis(10));
    rs.enable("jdk.SocketRead").withThreshold(Duration.ofMillis(50));

    rs.onEvent("jdk.JavaMonitorEnter", e -> System.out.printf(
        "[monitor] %d ms bloqueado em %s (dono anterior: %s)%n",
        e.getDuration().toMillis(),
        e.getClass("monitorClass").getName(),
        e.getThread("previousOwner") != null
            ? e.getThread("previousOwner").getJavaName() : "n/d"));

    rs.onEvent("jdk.ThreadPark", e -> System.out.printf(
        "[park] %d ms em %s%n",
        e.getDuration().toMillis(), e.getClass("parkedClass").getName()));

    rs.onEvent("jdk.GarbageCollection", e -> System.out.printf(
        "[gc] pausa de %d ms, causa: %s%n",
        e.getDuration("duration").toMillis(), e.getString("cause")));

    rs.startAsync();
    Thread.sleep(Duration.ofMinutes(10));
}
```

### JFR: eventos customizados

```java
import jdk.jfr.*;

@Label("Order Processing")
@Description("Duração de processamento de pedido, por estágio")
@Category({"Business", "Orders"})
@Threshold("10 ms")   // sem esta anotação, commit() grava SEMPRE que o evento estiver habilitado
@StackTrace(false)    // stack trace é o campo mais caro do evento
public class OrderEvent extends Event {
    @Label("Order ID")        int orderId;
    @Label("Item Count")      int itemCount;
    @Label("Processing Stage") String stage;
}

// Uso:
OrderEvent event = new OrderEvent();
if (event.isEnabled()) {          // evita montar os campos quando o evento está desligado
    event.orderId = orderId;
    event.stage = "validation";
    event.begin();
}
try {
    processOrder(orderId);
} finally {
    if (event.isEnabled()) {
        event.itemCount = getItemCount(orderId);
        event.commit();           // descartado se durou menos que o @Threshold
    }
}
```

> **Insight:** `@Threshold` é o que torna evento de negócio viável em hot path — você paga a construção do evento, não o registro. O JDK 25 acrescenta duas anotações no mesmo espírito: `@Throttle` (limite de taxa, para eventos de altíssima frequência) e `@Contextual` (marca campos que passam a contextualizar outros eventos ocorridos na mesma thread).

### async-profiler: instalação e comandos

```bash
# Série 4.x — a corrente. Ajuste a versão exata ao instalar.
VER=4.5
curl -L "https://github.com/async-profiler/async-profiler/releases/download/v${VER}/async-profiler-${VER}-linux-x64.tar.gz" | tar xz
cd "async-profiler-${VER}-linux-x64"   # contém asprof, jfrconv e lib/libasyncProfiler.so

# Permissões no host Linux para a engine 'perf':
sudo sysctl -w kernel.perf_event_paranoid=1
sudo sysctl -w kernel.kptr_restrict=0
```

**Em container.** O bloqueio primário não é capability, é o **perfil seccomp** do Docker, que barra `perf_event_open`. A documentação lista três alternativas, nesta ordem:

```bash
# 1) Liberar o syscall (SYS_ADMIN pode ser necessário adicionalmente):
docker run --security-opt seccomp=unconfined --cap-add SYS_ADMIN ...

# 2) fdtransfer: um helper privilegiado abre os descritores e os passa ao profiler
asprof --fdtransfer -e cpu -d 60 -f cpu.html <pid>

# 3) Sem privilégio nenhum: engine ctimer (sem stacks de kernel)
asprof -e ctimer -d 60 -f cpu.html <pid>
```

> **Armadilha:** `--privileged` não é a recomendação da documentação e costuma ser inaceitável em produção. `-e ctimer` resolve a maioria dos casos de container sem pedir privilégio algum — a única perda são as stacks de kernel.

**Comandos essenciais:**

```bash
# CPU (30 s, flame graph HTML interativo):
asprof -d 30 -f cpu.html <pid>

# Alocação, com intervalo explícito em bytes:
asprof -e alloc --alloc 512k -d 60 -f alloc.html <pid>

# Wall-clock — em modo por thread, que é como faz sentido ler:
asprof -e wall -t -d 60 -f wall.html <pid>

# Contenção de lock (monitores e j.u.c.), com threshold:
asprof -e lock --lock 1ms -d 60 -f lock.html <pid>

# CPU e wall-clock na MESMA sessão (Linux, 3.0+) — grave em JFR e derive as visões depois:
asprof -e cpu --wall 100ms -d 60 -o jfr -f prof.jfr <pid>
jfrconv -o flamegraph -s runnable prof.jfr oncpu.html    # só threads executando
jfrconv -o flamegraph -s sleeping prof.jfr offcpu.html   # só threads fora da CPU
jfrconv -o flamegraph --lock     prof.jfr lock.html

# Perfil textual no terminal (output default; sem -f vai para stdout):
asprof -d 60 <pid> | head -30

# Collapsed stacks, para differential e ferramentas externas:
asprof -d 60 -o collapsed -f stacks.collapsed <pid>

# Como agente na startup — captura desde a primeira instrução, sem attach:
java -agentpath:/opt/async-profiler/lib/libasyncProfiler.so=start,event=cpu,file=cpu.html \
     -jar app.jar
```

> **Armadilha:** existe **uma** sessão de profiling ativa por JVM. Rodar duas invocações do `asprof` em paralelo contra o mesmo PID não coleta dois perfis — a segunda falha. Para combinar eventos, use uma sessão só (`-e cpu --wall`) e separe na conversão.

### Lendo o output textual

O formato de texto default traz o perfil flat com quatro colunas:

```
--- Execution profile ---
Total samples       : 5983
...
   ns  percent  samples  top
  ---  -------  -------  ---
4012000000   67.05%     4012  com.example.OrderService.processOrder
1021000000   17.06%     1021  com.fasterxml.jackson.databind.ObjectMapper.readValue
 246000000    4.11%      246  java.util.HashMap.put
```

`samples` é a coluna que decide se você pode confiar na linha (Tabela 1.6.1-5); `percent` é a que decide se vale otimizar (Amdahl).

### Análise gráfica de JFR

| Ferramenta | O que é | Onde obter |
|---|---|---|
| **JMC 9+** | GUI oficial de análise de `.jfr`: Automated Analysis, Method Profiling com **Flame View**, GC, Threads, Allocation, I/O | [github.com/openjdk/jmc](https://github.com/openjdk/jmc) |
| **fireplace** | componente Swing de flame graph, usado *dentro* do JMC 9 e em plugins de IDE; também roda standalone | [github.com/bric3/fireplace](https://github.com/bric3/fireplace) |
| **`jfrconv`** | conversor do async-profiler: JFR → flame graph HTML, collapsed, pprof, heatmap, otlp | vem no tarball do async-profiler |

No JMC, a ordem de leitura que economiza tempo: **Automated Analysis** primeiro (ele já aponta anomalias), depois a aba correspondente ao que ele apontou. Ir direto ao Method Profiling é a forma mais comum de passar meia hora olhando o gráfico errado.

---

## 6. Metodologia Prática

### Processo de investigação

```mermaid
flowchart TD
    A["1. DEFINIR<br/>qual métrica violou qual SLO, desde quando"] --> B["2. COLETAR<br/>JFR ligado? dump do rolling buffer.<br/>Senão: JFR.start settings=profile"]
    B --> C{"3. CLASSIFICAR<br/>o sintoma"}
    C -->|"CPU alta"| D["asprof -e cpu"]
    C -->|"latência alta, CPU baixa"| E["asprof -e wall -t<br/>+ eventos de bloqueio do JFR"]
    C -->|"GC frequente"| F["asprof -e alloc<br/>+ jdk.GarbageCollection"]
    C -->|"já passou"| G["dump do rolling buffer<br/>correlacionar por timestamp"]
    D --> H["4. HIPÓTESE<br/>'X% do tempo em Y(), chamado por Z()'"]
    E --> H
    F --> H
    G --> H
    H --> I["5. TRIAGEM POR AMDAHL<br/>o ganho máximo fecha o gap do SLO?"]
    I -->|não| C
    I -->|sim| J["6. FIX + RE-PROFILE<br/>mesmas condições de carga"]
    J --> K["7. VALIDAR<br/>p50/p99/p99.9 antes e depois<br/>+ nenhum gargalo novo"]
```

### Sequência de ferramentas por sintoma

**Sintoma: CPU alta**
1. `asprof -e cpu -d 60 -f cpu.html <pid>` — o hotspot.
2. `jfr view hot-methods` na gravação contínua — confirmação independente.
3. `jdk.Compilation` — descartar tempestade de recompilação/deopt ([Módulo 1.4.1](modulo-1.4.1-jit-compilation.md)).

**Sintoma: latência alta, CPU normal**
1. `asprof -e wall -t -o jfr` e depois `jfrconv -s sleeping` — onde as threads estão paradas.
2. `jfr view contention-by-site` — contenção por callsite.
3. Pela Tabela 1.6.1-8, o evento certo para o que você viu: `JavaMonitorEnter` (monitor), `ThreadPark` (`j.u.c.`/pool), `SocketRead` (rede).
4. Thread dump — **`jcmd <pid> Thread.dump_to_file -format=json dump.json`**, nunca `jstack`, se houver virtual threads.

**Sintoma: memória crescendo**
1. `asprof -e alloc -d 60 -f alloc.html <pid>` — o callsite gerador.
2. `jdk.GarbageCollection` + `-Xlog:gc*` — frequência e, sobretudo, quanto cada coleta recupera ([Módulo 1.3.2](modulo-1.3.2-lendo-gc-logs.md)).
3. `jcmd <pid> GC.heap_dump /tmp/heap.hprof` + MAT — o que está **retido** (alocação alta e leak são problemas diferentes).
4. `jcmd <pid> GC.class_histogram` — visão rápida por tipo.
5. Se o heap está estável e o RSS não, o problema é off-heap: NMT e `-e nativemem`.

**Sintoma: incidente que já terminou**
1. `jcmd <pid> JFR.dump name=continuous filename=...` — e só existe essa opção.
2. Correlacionar por timestamp: `jdk.CPULoad`, `jdk.GarbageCollection`, `jdk.SafepointLatency`, eventos de bloqueio.
3. `jfr summary` para ver se a janela do incidente sobreviveu ao `maxage`.

### Configuração recomendada para produção

```bash
java \
  -XX:StartFlightRecording:name=continuous,maxsize=512m,maxage=4h,settings=default,disk=true \
  -XX:FlightRecorderOptions:repository=/var/log/jfr \
  -jar app.jar
```

**Tabela 1.6.1-10 — Parâmetros e como validar a escolha**

| Parâmetro | O que faz | Como decidir | Como validar |
|---|---|---|---|
| `maxage` | janela retroativa | ≥ tempo entre o incidente e a chegada de um humano (madrugada: 4 h) | `jfr summary` do dump cobre o horário do incidente? |
| `maxsize` | teto de disco | taxa de eventos × `maxage`, com folga | dump não trunca a janela desejada |
| `settings` | verbosidade | `default` contínuo; `profile` só na investigação | overhead medido, não presumido |
| `disk=true` | persiste em chunks | sempre em produção | histórico sobrevive além dos buffers |
| `repository` | onde os chunks vivem | volume com espaço e sem `noexec` | disco não enche |

> **Armadilha:** JFR ligado sem runbook não serve. Se ninguém souber rodar o `JFR.dump` às 3h da manhã — e se o `jcmd` não estiver no container — o rolling buffer é um custo sem benefício. Teste o procedimento fora de incidente.

Durante a investigação ativa, sobe-se a resolução sem derrubar a gravação contínua:

```bash
jcmd <pid> JFR.start name=investigation settings=profile \
     jdk.JavaMonitorEnter#threshold=1ms jdk.ThreadPark#threshold=1ms \
     duration=5m filename=/tmp/investigation.jfr
```

---

## 7. Hands-on / Laboratório

### Ambiente

| Item | Valor |
|---|---|
| SO / arquitetura | Linux x86-64 (glibc) |
| JDK | OpenJDK 25 (Temurin) — registre `java -version` no relatório |
| async-profiler | 4.x (`asprof` e `jfrconv`) |
| Build | Maven 3.9+ |
| Recursos mínimos | 4 cores dedicados, 4 GB RAM |
| Tempo esperado | ~25 min (build + 3 execuções de carga + análise) |
| Kernel | `kernel.perf_event_paranoid=1`; em container, ver §5 |

```dockerfile
# Dockerfile do lab — build: docker build -t lab-161 .
# run: docker run --rm -it --security-opt seccomp=unconfined --cap-add SYS_ADMIN \
#          --cpus=4 -m 4g lab-161
FROM eclipse-temurin:25-jdk
ARG AP_VERSION=4.5
RUN apt-get update && apt-get install -y --no-install-recommends curl maven jq \
 && rm -rf /var/lib/apt/lists/*
RUN curl -sL "https://github.com/async-profiler/async-profiler/releases/download/v${AP_VERSION}/async-profiler-${AP_VERSION}-linux-x64.tar.gz" \
    | tar xz -C /opt && ln -s /opt/async-profiler-${AP_VERSION}-linux-x64 /opt/async-profiler
ENV PATH="/opt/async-profiler/bin:${PATH}"
WORKDIR /lab
```

### Aplicação alvo

> **Não leia o código antes de perfilar.** O objetivo do laboratório é chegar aos gargalos pelo profiler. Rode primeiro, leia depois.

O serviço replica um padrão comum: valida um pedido contra o payload canônico que o sistema legado ainda exige, e mantém um contador global de pedidos processados.

```java
// src/main/java/lab/ProfilingTarget.java
package lab;

import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;

public class ProfilingTarget {

    private static final ObjectMapper MAPPER = new ObjectMapper();

    static long processOrder(int orderId, Random rng) throws Exception {
        Map<String, Object> order = new HashMap<>();
        order.put("id", orderId);
        order.put("items", generateItems(rng));
        order.put("metadata", generateMetadata(rng));
        order.put("status", "PENDING");

        // O contrato legado exige validar o pedido no formato serializado:
        // serializa, reinterpreta e confere o que voltou.
        String json = MAPPER.writeValueAsString(order);
        @SuppressWarnings("unchecked")
        Map<String, Object> parsed = MAPPER.readValue(json, Map.class);

        if (!"PENDING".equals(parsed.get("status"))) {
            throw new IllegalStateException("status corrompido no round-trip");
        }
        @SuppressWarnings("unchecked")
        List<Map<String, Object>> items = (List<Map<String, Object>>) parsed.get("items");
        long checksum = 0;
        for (Map<String, Object> item : items) {
            checksum += ((Number) item.get("id")).longValue();
        }
        return checksum;
    }

    static final Object globalLock = new Object();
    static long processedCount = 0;

    static void recordProcessed() {
        synchronized (globalLock) {   // um lock global para um contador
            processedCount++;
        }
    }

    private static List<Map<String, Object>> generateItems(Random rng) {
        List<Map<String, Object>> items = new ArrayList<>(10);
        for (int i = 0; i < 10; i++) {
            Map<String, Object> item = new HashMap<>();
            item.put("id", rng.nextInt(10_000));
            item.put("price", rng.nextDouble() * 100);
            item.put("name", "product-" + rng.nextInt(1000));
            items.add(item);
        }
        return items;
    }

    private static Map<String, String> generateMetadata(Random rng) {
        Map<String, String> meta = new HashMap<>(64);
        for (int i = 0; i < 50; i++) {
            meta.put("key-" + i, "value-" + rng.nextLong());
        }
        return meta;
    }

    public static void main(String[] args) throws Exception {
        int threads = Integer.getInteger("lab.threads", 16);
        long warmupMs  = Long.getLong("lab.warmupMs", 20_000L);
        long measureMs = Long.getLong("lab.measureMs", 120_000L);

        System.out.println("PID: " + ProcessHandle.current().pid());
        Harness.run(threads, warmupMs, measureMs, (id, rng) -> {
            processOrder(id, rng);
            recordProcessed();
        });
    }
}
```

O harness abaixo é **compartilhado com o [Módulo 1.6.2](modulo-1.6.2-flame-graphs.md)** e existe para evitar o erro mais comum em laboratório de performance: medir a velocidade do gerador de carga em vez da velocidade da aplicação.

```java
// src/main/java/lab/Harness.java
package lab;

import java.util.Random;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public final class Harness {

    @FunctionalInterface public interface Work { void run(int id, Random rng) throws Exception; }

    public static void run(int threads, long warmupMs, long measureMs, Work work) throws Exception {
        // Loop FECHADO: N threads em laço apertado. O throughput é limitado pela
        // aplicação, não por um sleep no gerador — e contamos CONCLUSÕES, não submissões.
        System.out.printf("Warm-up: %d ms com %d threads...%n", warmupMs, threads);
        drive(threads, warmupMs, work, null, new AtomicLong());

        System.out.println("Warm-up completo. INICIE O PROFILER AGORA (janela: "
                + measureMs / 1000 + " s).");
        Thread.sleep(3_000);

        AtomicLong completed = new AtomicLong();
        AtomicLong failures  = new AtomicLong();
        // Histograma simples: buckets logarítmicos em microssegundos.
        AtomicLongArray hist = new AtomicLongArray(64);

        long t0 = System.nanoTime();
        drive(threads, measureMs, work, hist, completed, failures);
        double elapsedS = (System.nanoTime() - t0) / 1e9;

        long n = completed.get();
        System.out.printf("%nConcluídas: %,d em %.1f s → %,.0f ops/s%n", n, elapsedS, n / elapsedS);
        System.out.printf("Falhas: %d%n", failures.get());
        System.out.printf("Latência por operação (µs): p50=%d p90=%d p99=%d p99.9=%d max=%d%n",
                pct(hist, n, 0.50), pct(hist, n, 0.90), pct(hist, n, 0.99),
                pct(hist, n, 0.999), maxBucket(hist));
        System.out.println("(Percentis são do bucket logarítmico — resolução de ~2x. "
                + "Para medição fina, ver Módulo 1.6.3.)");
    }

    private static void drive(int threads, long durationMs, Work work,
                              AtomicLongArray hist, AtomicLong completed) throws Exception {
        drive(threads, durationMs, work, hist, completed, new AtomicLong());
    }

    private static void drive(int threads, long durationMs, Work work, AtomicLongArray hist,
                              AtomicLong completed, AtomicLong failures) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch done = new CountDownLatch(threads);
        long deadline = System.nanoTime() + durationMs * 1_000_000L;
        AtomicInteger ids = new AtomicInteger();

        for (int t = 0; t < threads; t++) {
            pool.submit(() -> {
                Random rng = new Random(Thread.currentThread().threadId());
                try {
                    while (System.nanoTime() < deadline) {
                        long s = System.nanoTime();
                        try {
                            work.run(ids.incrementAndGet(), rng);
                            completed.incrementAndGet();
                        } catch (Exception e) {
                            // Não engolir: contabiliza e reporta a primeira ocorrência.
                            if (failures.getAndIncrement() == 0) e.printStackTrace();
                        }
                        if (hist != null) {
                            long us = (System.nanoTime() - s) / 1000;
                            hist.incrementAndGet(63 - Long.numberOfLeadingZeros(Math.max(us, 1)));
                        }
                    }
                } finally { done.countDown(); }
            });
        }
        done.await();
        pool.shutdownNow();
    }

    private static long pct(AtomicLongArray h, long total, double p) {
        long target = (long) (total * p), acc = 0;
        for (int i = 0; i < h.length(); i++) {
            acc += h.get(i);
            if (acc >= target) return 1L << i;
        }
        return -1;
    }

    private static long maxBucket(AtomicLongArray h) {
        for (int i = h.length() - 1; i >= 0; i--) if (h.get(i) > 0) return 1L << i;
        return -1;
    }
}
```

### Script de execução

```bash
#!/usr/bin/env bash
set -euo pipefail
JAR="target/lab.jar"; OUT="output/before"; mkdir -p "$OUT"

# Gravação contínua desde o início + gravação de diagnóstico anexada depois.
java -XX:StartFlightRecording:name=continuous,maxsize=256m,settings=profile,disk=true \
     -cp "$JAR" lab.ProfilingTarget &
PID=$!
trap 'kill $PID 2>/dev/null || true' EXIT

# Aguarda o marcador de fim de warm-up impresso pelo harness (não um sleep arbitrário):
until jcmd "$PID" JFR.check >/dev/null 2>&1; do sleep 1; done
sleep 24   # 20 s de warm-up + margem; o harness imprime quando começar a janela

jcmd "$PID" JFR.start name=lab settings=profile duration=90s filename="$OUT/lab.jfr"

# UMA sessão de async-profiler, combinando cpu + wall, gravando em JFR.
asprof -e cpu --wall 100ms -d 90 -o jfr -f "$OUT/prof.jfr" "$PID"

# Deriva as visões a partir do mesmo arquivo:
jfrconv -o flamegraph -s runnable "$OUT/prof.jfr" "$OUT/cpu.html"
jfrconv -o flamegraph -s sleeping "$OUT/prof.jfr" "$OUT/offcpu.html"
jfrconv -o collapsed  -s runnable "$OUT/prof.jfr" "$OUT/cpu.collapsed"

# Alocação e lock exigem sessões próprias (eventos distintos):
asprof -e alloc --alloc 512k -d 60 -f "$OUT/alloc.html" "$PID"
asprof -e lock  --lock 1ms   -d 60 -f "$OUT/lock.html"  "$PID"

wait "$PID"
echo "Análise em terminal:"
jfr summary "$OUT/lab.jfr"
jfr view hot-methods "$OUT/lab.jfr"
jfr view contention-by-site "$OUT/lab.jfr"
```

### O que esperar

> **Medido:** o que segue é **ordem de grandeza esperada**, não medição realizada. Execute o lab para obter os seus números; o ranking é mais estável que os percentuais, e é ele que o exercício avalia.

- No `cpu.html`, o caminho de serialização/desserialização do Jackson deve **dominar**, na ordem de metade ou mais das amostras, com `readValue` e `writeValueAsString` divididos entre si; a construção dos mapas de metadata vem em seguida.
- No `lock.html`, praticamente toda a contenção converge para um único callsite (`recordProcessed`), com o monitor de `globalLock`.
- No `alloc.html`, os mapas de metadata e os buffers do Jackson devem dominar os bytes.
- No JFR, `jfr view contention-by-site` deve mostrar o mesmo callsite do `lock.html` — a confirmação cruzada é parte do exercício.

### Correções e nova medição

Cada fix precisa **preservar o comportamento observável** — validar o pedido e contar o processado. Um "fix" que remove o trabalho não mede otimização, mede a ausência dela.

```java
// FIX 1: validar sem round-trip. O contrato legado exigia checar o payload
// canônico; ele continua sendo produzido quando alguém realmente precisa dele,
// mas a validação passa a ler a estrutura em memória.
static long processOrderFixed(int orderId, Random rng) {
    Map<String, Object> order = new HashMap<>();
    order.put("id", orderId);
    List<Map<String, Object>> items = generateItems(rng);
    order.put("items", items);
    order.put("metadata", generateMetadata(rng));
    order.put("status", "PENDING");

    if (!"PENDING".equals(order.get("status"))) {
        throw new IllegalStateException("status corrompido");
    }
    long checksum = 0;
    for (Map<String, Object> item : items) {
        checksum += ((Number) item.get("id")).longValue();
    }
    return checksum;   // mesmo resultado observável, sem o round-trip
}

// FIX 2: o contador não precisa de exclusão mútua — precisa de atomicidade.
static final AtomicLong processedCounter = new AtomicLong();

static void recordProcessedFixed() {
    processedCounter.incrementAndGet();
}
```

### Critério de sucesso

O laboratório está concluído quando você conseguir, **nesta ordem**:

1. Nomear os dois gargalos a partir de `cpu.html` e `lock.html`, sem ter lido o código-fonte.
2. Registrar, para cada um: o callsite completo, o percentual e a **contagem de amostras** — e justificar, pela Tabela 1.6.1-5, se a contagem sustenta a afirmação.
3. Prever, pela Lei de Amdahl, o ganho máximo de cada fix isoladamente e dos dois combinados.
4. Aplicar os fixes e reexecutar com a **mesma configuração** (`lab.threads`, `lab.measureMs`, mesma máquina, mesma temperatura).
5. Comparar ops/s **e** p50/p99/p99.9 — throughput sozinho esconde regressão de cauda.
6. Confirmar no novo `cpu.html` que o Jackson deixou de ser o frame dominante, e no novo `lock.html` que não há contenção concentrada num callsite.
7. **Explicar a discrepância** entre o ganho previsto por Amdahl e o observado. Ela sempre existe; entender por que é o objetivo real do exercício.

> **Armadilha:** ao remover o gargalo dominante, o segundo gargalo aparece e o ganho fica abaixo do previsto — Amdahl assume que o resto permanece constante, e o resto nunca permanece. Esse é o comportamento esperado, não uma falha do método ([Módulo 1.1.1, §3](modulo-1.1.1-metodologia-performance-engineering.md)).

---

## 8. Casos Reais

### Caso 1 — o gargalo que ninguém tinha revisado

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sistema.** Serviço de recomendações de e-commerce, com SLO de p99.

**Sintoma.** p99 na casa das centenas de milissegundos, acima do SLO. O time apontava o algoritmo de ranqueamento — O(n log n) sobre milhares de itens — e havia uma proposta de reescrita para heap.

**Diagnóstico.** Wall-clock profiling, e não CPU, porque o sintoma era latência:

```bash
asprof -e wall -t -d 60 -o jfr -f wall.jfr <pid>
jfrconv -o flamegraph -s sleeping wall.jfr offcpu.html
jfrconv -o flamegraph -s runnable wall.jfr oncpu.html
```

O perfil on-CPU mostrou a desserialização de JSON dominando, com parsing de chaves compostas em segundo lugar. O algoritmo de ranqueamento aparecia com uma fatia de um dígito.

**Causa raiz.** A resposta JSON de um cache carregava campos herdados de uma API legada, e era lida mais de uma vez por request sem memoização.

**Solução.** Redução do payload na origem e substituição do formato por um binário compacto. O algoritmo não foi tocado.

**Lição metodológica.** O algoritmo era o candidato natural porque era o código que o time tinha escrito e revisado. Pela Lei de Amdahl, otimizá-lo até o infinito não fechava o gap do SLO — e essa conta leva trinta segundos, contra dias de reescrita. **Meça primeiro, calcule o teto do ganho, e só então decida onde investir.**

### Caso 2 — JFR como black box recorder

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sistema.** API de transações de uma fintech.

**Situação.** Pico de latência da ordem de dezenas de segundos, de madrugada, por alguns minutos. Sem alerta antecipado; quando o time acordou, o sistema já havia normalizado e não havia nada para investigar — exceto que havia:

```bash
jcmd <pid> JFR.dump name=continuous filename=/tmp/incident.jfr
jfr summary /tmp/incident.jfr        # a janela do incidente sobreviveu ao maxage?
jfr view gc-pause-tree /tmp/incident.jfr
```

**Diagnóstico.** `jdk.GarbageCollection` mostrou um Full GC longo no horário exato, com causa ergonômica (heap esgotado). O padrão de `jdk.ObjectAllocationSample` na janela anterior apontava um job batch que materializava o lote inteiro do dia em memória antes de gravar.

**Solução.** Processamento em chunks. O Full GC desapareceu.

**Lição metodológica.** Duas, e a segunda é a que costuma ser esquecida. **Primeira:** rolling buffer de JFR não é opcional em produção — sem ele, o incidente que passa é indiagnosticável, e a próxima ocorrência será tratada com o mesmo desconhecimento. **Segunda:** `maxage` precisa ser maior que o tempo entre o incidente e a chegada de um humano. Um `maxage=1h` com incidente às 3h e investigação às 8h entrega um arquivo perfeitamente íntegro e completamente inútil.

---

## 9. Anti-patterns

### 1 — Perfilar antes do warm-up

```bash
# ❌ Profiler no primeiro segundo:
java -jar app.jar & sleep 2; asprof -d 30 -f cpu.html $!
# O perfil mostra interpretador e threads do compilador. É o retrato do
# aquecimento, não do regime permanente — e nenhum fix derivado dele se sustenta.
```

O critério de warm-up **não** é "a fila de compilação esvaziou": `jcmd <pid> Compiler.queue` é um instantâneo, esvazia e reenche a cada deoptimização, e não afirma nada sobre convergência.

```bash
# ✅ Critério observável: throughput estável em duas janelas consecutivas,
#    com a taxa de compilações novas em platô.
jcmd <pid> JFR.start name=warm settings=profile duration=60s filename=warm.jfr
jfr summary warm.jfr | grep -i compilation   # comparar entre janelas sucessivas
```

Na prática, aplicações de negócio típicas precisam de dezenas de segundos a alguns minutos. O harness da §7 resolve isso com uma fase de warm-up explícita que imprime quando a janela de medição começa.

### 2 — Instrumentação pesada em produção

```bash
# ❌ Agente de tracing sob carga real:
java -agentpath:/opt/yourkit/bin/linux-x86-64/libyjpagent.so=tracing -jar app.jar
# Custo proporcional ao NÚMERO DE CHAMADAS, e o agente impede o inlining
# dos métodos pequenos — os mesmos que o JIT normalmente elimina do perfil.
# O sistema medido deixa de ser o sistema em produção.

# ✅ Sampling: custo proporcional à frequência de amostragem.
java -XX:StartFlightRecording:name=continuous,maxsize=512m,maxage=4h,settings=default -jar app.jar
# e, para o diagnóstico pontual:
asprof -e cpu -d 60 -f cpu.html <pid>
```

Nota de sintaxe, que confunde com frequência: `-javaagent:` carrega agente **Java** (instrumentação de bytecode); `-agentpath:` carrega agente **nativo** (JVMTI). async-profiler e YourKit usam `-agentpath:`.

### 3 — Confundir os eventos de bloqueio do JFR

```bash
# ❌ Procurar contenção de synchronized no evento de Object.wait():
rs.enable("jdk.JavaMonitorWait");   # isto é wait/notify, não contenção

# ❌ Procurar espera de pool de conexões em evento de monitor:
jfr print --events jdk.JavaMonitorEnter rec.jfr   # HikariCP faz park, não monitor enter

# ✅ Tabela 1.6.1-8: monitor → JavaMonitorEnter; wait() → JavaMonitorWait;
#    j.u.c./pool → ThreadPark; sleep → ThreadSleep; rede → SocketRead.
```

E o corolário que fecha o anti-pattern: **"zero eventos" não é "zero contenção"** enquanto você não tiver conferido o threshold. Com 20 ms de default, mil esperas de 3 ms por segundo são invisíveis.

### 4 — `jstack` em laço como profiler

```bash
# ❌ while true; do jstack <pid> >> stacks.txt; sleep 1; done
```

Dois problemas independentes:

1. Cada `jstack` leva a JVM a um safepoint global e para **todas** as threads enquanto o dump é produzido. Em produção, isso é um gerador de picos de latência.
2. **`jstack` não lista virtual threads.** Em aplicação que usa Loom, o dump é enganosamente vazio: as poucas platform threads carrier aparecem, e as milhares de virtual threads onde o trabalho realmente está, não ([Módulo 1.5.2](modulo-1.5.2-threads-virtual-threads.md)).

```bash
# ✅ Para perfilar: sampling assíncrono, sem stop-the-world.
asprof -e wall -t -d 60 -f wall.html <pid>

# ✅ Para um dump pontual em aplicação com virtual threads:
jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json
jq '[.threadDump.threadContainers[].threads[].stack[0]] | group_by(.) | map({f:.[0], n:length})
    | sort_by(-.n) | .[:10]' /tmp/threads.json
```

### 5 — Ignorar o perfil de alocação

Um método pode ser barato em CPU e devastador em pressão de GC. O custo da alocação **não aparece onde ela acontece**: ele reaparece depois, como pausa, atribuído às threads de GC. Perfil de CPU sozinho é estruturalmente cego para isso.

```bash
# ✅ Sempre os dois, e comparados:
asprof -e cpu   -d 60 -f cpu.html   <pid>
asprof -e alloc --alloc 512k -d 60 -f alloc.html <pid>
# Callsite grande no alloc e pequeno no cpu → o problema é GC, não CPU.
```

### 6 — Não manter JFR ligado em produção

```bash
# ❌ "Vou habilitar agora que está lento" — o incidente termina antes,
#    e o que você captura é o sistema já recuperado.

# ✅ Sempre ligado, com maxage maior que o tempo de resposta humana:
java -XX:StartFlightRecording:name=continuous,maxsize=512m,maxage=4h,settings=default,disk=true \
     -jar app.jar
```

O custo é da ordem de fração de por cento e algumas centenas de megabytes. O benefício é a diferença entre diagnosticar e adivinhar.

---

## 10. Checklist Operacional

### Antes de ir a produção

- [ ] JFR contínuo configurado, com `maxage` **maior que o tempo de resposta humana noturna**?
- [ ] `disk=true` e `repository` apontando para volume com espaço garantido?
- [ ] `jcmd` disponível dentro do container/host onde a JVM roda?
- [ ] Runbook de `JFR.dump` escrito **e testado fora de incidente**?
- [ ] Ferramenta de análise disponível para quem está de plantão (JMC, ou `jfr view` no terminal)?
- [ ] async-profiler instalado e testado com as permissões reais do ambiente (`perf_event_paranoid`, seccomp, ou `ctimer`)?
- [ ] A aplicação usa virtual threads? Se sim, o runbook usa `Thread.dump_to_file -format=json` e não `jstack`?

### Antes de coletar

- [ ] A aplicação está aquecida por critério observável, não por `sleep` arbitrário?
- [ ] A carga é representativa (volume, mistura de operações, concorrência)?
- [ ] O baseline de throughput e p50/p99/p99.9 foi registrado?
- [ ] O relógio certo foi escolhido — CPU para saturação, wall-clock para latência?
- [ ] A duração é longa o bastante para o frame de interesse acumular ~100 amostras?
- [ ] Os thresholds dos eventos de bloqueio permitem ver a granularidade investigada?
- [ ] Timestamp de início e fim anotados, para correlacionar com métricas e logs?

### Ao interpretar

- [ ] A **contagem de amostras** do frame sustenta a afirmação (Tabela 1.6.1-5)?
- [ ] A fração de frames de erro (`[unknown_Java]` e similares) é pequena?
- [ ] O evento consultado corresponde ao tipo de espera observado (Tabela 1.6.1-8)?
- [ ] O perfil de alocação foi coletado, e não só o de CPU?
- [ ] O ganho máximo foi calculado por Amdahl **antes** de escrever qualquer código?

### Ao validar o fix

- [ ] Re-profile nas mesmas condições (mesma máquina, carga e configuração)?
- [ ] Throughput **e** percentis comparados — não só a média?
- [ ] O frame otimizado encolheu na proporção esperada?
- [ ] Nenhum gargalo novo apareceu em outro lugar?
- [ ] Resultado documentado: métricas antes/depois + perfis antes/depois?

---

## 11. Deep Dive

### Eventos customizados com threshold e contexto

```java
@Label("Database Query") @Description("Execução individual de query")
@Category({"Database", "Performance"})
@Threshold("10 ms") @StackTrace(true)
public class QueryEvent extends Event {
    @Label("SQL") String sql;
    @Label("Row Count") int rowCount;
    @Label("Pool Active") int poolActive;
}
```

Com `@Threshold("10 ms")` e `@StackTrace(true)`, cada query lenta chega ao arquivo já com o caminho de código que a originou — algo que nenhum sampler entrega, porque sampler estima distribuição e não captura ocorrência individual. É a diferença entre "queries lentas consomem 12% do tempo" e "esta query, gerada por este código, levou 340 ms às 03:17:22".

> **Específico de versão:** o JDK 25 acrescenta `@Throttle` (limite de taxa para eventos de frequência muito alta) e `@Contextual` (marca campos que contextualizam outros eventos da mesma thread — permite responder "o que mais estava acontecendo durante esta query?"). Ver [What's new for JFR in JDK 25](https://egahlin.github.io/2025/05/31/whats-new-in-jdk-25.html).

### JEP 520 — Method Timing & Tracing

Final no JDK 25, cobre o espaço entre sampling e instrumentação total: você nomeia os métodos que quer medir, e só eles são instrumentados.

```bash
jcmd <pid> JFR.start name=mt settings=profile \
     jdk.MethodTiming#filter=com.example.OrderService::processOrder \
     duration=2m filename=mt.jfr
```

> **Armadilha:** nos dois arquivos de configuração, `jdk.MethodTiming` e `jdk.MethodTrace` aparecem com `enabled=true` mas **`filter` vazio** — não emitem nada até você especificar os métodos. É o oposto do padrão dos outros eventos, e a fonte previsível de "o JEP 520 não funciona".

### Convergindo os dois mundos

```bash
# async-profiler grava em JFR — mesma análise, dados sem viés de safepoint:
asprof -e cpu --wall 100ms -d 60 -o jfr -f prof.jfr <pid>

# --jfrsync sincroniza a sessão do async-profiler com uma gravação JFR,
# produzindo um único arquivo com as amostras e os eventos do runtime:
asprof -e cpu --jfrsync profile -d 60 -f combined.jfr <pid>
```

O arquivo combinado responde perguntas que nenhum dos dois responde sozinho: *o pico de CPU neste callsite coincide com as pausas de GC, ou é independente delas?*

### Stacks mistas Java + nativo

```bash
java -XX:+PreserveFramePointer -jar app.jar
asprof -e cpu --cstack fp   -d 60 -f mixed.html <pid>   # exige frame pointers
asprof -e cpu --cstack dwarf -d 60 -f mixed.html <pid>  # unwind DWARF, mais preciso
asprof -e cpu --cstack vmx   -d 60 -f mixed.html <pid>  # VMStructs (4.x), robusto na JVM
```

Relevante para JNI e para a FFM API ([Módulo 1.2.1](modulo-1.2.1-mapa-da-jvm.md)): sem stack nativa, um downcall custoso aparece como um único frame opaco. No JDK 25, `jdk.CPUTimeSample` cobre parte desse terreno pelo lado do JFR, incluindo frames nativos.

### Frames especiais no flame graph

| Frame | Significado | Ação |
|---|---|---|
| `[unknown_Java]`, `[not_walkable_Java]` | AGCT não conseguiu caminhar a pilha naquele instante | fração pequena é normal; grande invalida o perfil — investigar com `-F stats` |
| `[stub]` | stub gerado do HotSpot (arraycopy, barreiras de GC) | muitos `arraycopy` → cópias excessivas; barreiras → custo do coletor |
| `vtable stub` / `itable stub` | chamada virtual megamórfica não inlinada | `-F vtable` revela o alvo real ([Módulo 1.4.2](modulo-1.4.2-inlining-escape-analysis.md)) |
| frames sem colchetes | código nativo (JVM, JNI, libc) | precisa de `--cstack` para ganhar nomes |

### Continuous profiling

Com centenas de instâncias, profiling manual não escala. O padrão é um agente por JVM enviando perfis a um backend que agrega, versiona e compara.

```mermaid
flowchart LR
    J1[JVM 1] --> A[agente de profiling]
    J2[JVM 2] --> A
    JN[JVM N] --> A
    A --> S[(backend de perfis)]
    S --> V1[flame graph agregado da frota]
    S --> V2["diff entre versões (v1.0 × v1.1)"]
    S --> V3[alerta por crescimento de hotspot]
```

> **Específico de versão:** **Grafana Phlare e Pyroscope se fundiram em março de 2023** sob o nome **Grafana Pyroscope** — Phlare não existe mais como produto separado, e Pyroscope não é um projeto CNCF. As outras opções relevantes são Parca (Polar Signals) e as ofertas comerciais (Datadog, entre outras). O caminho de interoperabilidade que está se consolidando é o **OpenTelemetry Profiles**, para o qual o async-profiler já exporta com `-o otlp`.

---

## 12. Exercícios

### Básico

**B1 — Leitura de perfil.** Dado o perfil textual abaixo, colhido em 60 s:

```
Total samples: 6000
   ns  percent  samples  top
2400000000   40.00%     2400  com.fasterxml.jackson.core.JsonParser.nextToken
2100000000   35.00%     2100  com.fasterxml.jackson.databind.deser.BeanDeserializer.deserialize
 900000000   15.00%      900  sun.nio.ch.SocketDispatcher.read0
  48000000    0.80%       48  com.example.OrderValidator.validate
```

(a) Qual o gargalo? (b) Que ganho máximo a Lei de Amdahl permite esperar ao eliminá-lo? (c) O que a presença de `SocketDispatcher.read0` indica sobre o relógio usado nesta coleta? (d) Você recomendaria otimizar `OrderValidator.validate`? Justifique com dois argumentos independentes.

**B2 — Escolha de instrumento.** Para cada cenário, indique ferramenta, modo e por quê:
(a) CPU em 95%, suspeita de loop; (b) p99 alto com CPU em 30%; (c) heap crescendo, Full GC de hora em hora; (d) incidente de 4 h atrás, aplicação normalizada; (e) loop matemático fechado que você suspeita estar subamostrado; (f) contenção de pool de conexões com esperas de ~4 ms.

**B3 — Configuração de JFR.** Escreva a linha de comando completa para produção com: janela retroativa de 6 h, teto de 1 GB, configuração de baixo overhead, persistência em disco no repositório `/var/log/jfr`, e o evento de contenção de monitor com threshold de 5 ms. Depois escreva o comando de dump a ser executado durante um incidente.

### Intermediário

**I1 — Perfil de alocação.** GC young a cada 2 s com heap de 4 GB. O perfil de alocação mostra `String.format` (via `LogService.log`) dominando, seguido de crescimento de `ArrayList` em `QueryBuilder.build` e de buffers de `writeValueAsBytes`. Explique o mecanismo de custo de cada um, o impacto específico em GC, e proponha um fix por item. Para o primeiro, explique por que ele consome alocação **mesmo quando o nível de log está desabilitado**.

**I2 — Discrepância entre ferramentas.** Você perfila a mesma aplicação por 60 s, num JDK 21, e obtém: JFR reporta `tightLoop()` com 2% do tempo; async-profiler reporta 67%. (a) Explique a discrepância. (b) Que característica de `tightLoop()` a produz? (c) Como confirmar a hipótese? (d) **O que muda nessa resposta se a aplicação rodar em JDK 25?**

### Avançado

**A1 — Evento customizado.** Implemente `CacheEvent` para operações de cache (hit/miss, chave, duração), que (a) só registre acima de 5 ms, (b) inclua stack trace, (c) apareça como "Cache Performance" no JMC, (d) não pague custo quando desabilitado. Mostre a integração num `CacheService` e o comando `jfr` para extrair os eventos e agregá-los por resultado.

**A2 — Investigação de regressão.** Entre v2.3 e v2.4, `JsonSerializer.serialize` saltou de 5% para 23% do tempo de CPU. Descreva o processo completo: como confirmar que é causa e não consequência, que dados coletar além do perfil, como isolar o commit responsável, e quais opções de fix avaliar (com o critério de escolha entre elas).

**A3 — Diagnóstico end-to-end.** Serviço de pagamentos com p99 = 4.200 ms sob carga; CPU em 40%; heap em 60%; centenas de threads reportadas em espera. Há JFR contínuo com 2 h de janela. Descreva o processo completo, com os comandos exatos, e explique como distinguir entre: (a) pool de threads esgotado, (b) contenção de monitor, (c) pausa de GC, (d) I/O lento, (e) pinning de virtual thread. Para cada candidato, diga qual evento JFR o confirma e qual o **exclui**.

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1.** (a) A desserialização do Jackson: `nextToken` e `BeanDeserializer.deserialize` são o mesmo caminho, somando 75%. Tratá-los como dois problemas separados é o erro clássico de ler tabela flat em vez de stack. (b) `1/(1−0,75) = 4×` de speedup, isto é, 75% de redução — teto teórico, atingível apenas com eliminação total. (c) `read0` é I/O bloqueante; ele **não deveria aparecer** num perfil estrito de CPU. Sua presença indica coleta em wall-clock, ou uma engine que credita tempo de syscall. Isso muda a leitura de todas as demais linhas: são frações do tempo de parede, não da CPU. (d) Não, por dois motivos independentes: **Amdahl** — 0,8% limita o ganho a 1,008×, irrelevante; e **estatística** — 48 amostras dão ~14% de erro relativo, então nem sabemos se são 0,8% ou 0,7%.

**B2.** (a) `asprof -e cpu`: saturação de CPU pede o relógio de CPU. (b) `asprof -e wall -t`, e depois separar on/off-CPU com `jfrconv -s runnable|sleeping`; CPU baixa com latência alta significa tempo fora da CPU por definição. (c) `asprof -e alloc` para o callsite gerador, mais heap dump para o que está **retido** — alocação alta e leak são diagnósticos diferentes que exigem instrumentos diferentes. (d) Dump do rolling buffer do JFR; nenhuma outra ferramenta acessa o passado. (e) `asprof -e cpu` (amostragem por sinal, sem dependência de safepoint) — mas no JDK 25 a alternativa dentro do JFR é `jdk.CPUTimeSample` (JEP 509, experimental, Linux). (f) `jdk.ThreadPark` — pool de conexões estaciona a thread com `LockSupport.park` — e, decisivo aqui, **com threshold reduzido**: 4 ms é invisível sob os 20/10 ms default.

**B3.**
```bash
java -XX:StartFlightRecording:name=continuous,maxage=6h,maxsize=1g,settings=default,disk=true,\
jdk.JavaMonitorEnter#threshold=5ms \
     -XX:FlightRecorderOptions:repository=/var/log/jfr \
     -jar app.jar

jcmd <pid> JFR.dump name=continuous filename=/var/log/jfr/incident-$(date +%Y%m%d-%H%M%S).jfr
```
O ponto do exercício é `maxage` versus tempo de resposta humana, e a percepção de que o threshold default teria escondido a contenção que se quer observar.

**I1.** `String.format` interpreta a string de formato e faz boxing dos argumentos em `Object[]` a cada chamada — e, num idioma como `log.debug(String.format(...))`, **o argumento é avaliado antes da chamada**, portanto o custo ocorre mesmo com o nível desabilitado. Fix: logging parametrizado (`log.debug("... {}", v)`), que só formata se o nível estiver ativo, e guarda `isDebugEnabled()` quando a construção do argumento for cara. `ArrayList` crescendo produz `Arrays.copyOf` sucessivos, com a garantia de gerar lixo de tamanho crescente — o array antigo morre a cada realocação; fix: pré-dimensionar. Buffers de serialização são objetos grandes que podem ir direto ao slow path fora do TLAB, e os maiores podem alocar direto na old generation; fix: reusar buffers, ou serializar em stream em vez de materializar o array. Impacto comum em GC: taxa de alocação alta encurta o intervalo entre coletas young; a pressão paga-se em frequência de pausa, não em duração de cada uma — e é por isso que o sintoma aparece no p99 e não na média ([Módulo 1.3.1](modulo-1.3.1-gc-foundations.md)).

**I2.** (a) e (b) Em JDK 21, o sampler do JFR só produz amostra quando a thread está num estado caminhável; um counted loop cujo corpo o C2 compilou sem poll de safepoint quase nunca é observado ali, e o crédito vai para o frame que o envolve. O async-profiler interrompe por `SIGPROF` em qualquer instrução e vê o loop. (c) `-XX:+PrintCompilation` confirma que o método foi compilado a C2; comparar o mesmo workload com `-XX:-UseCountedLoopSafepoints` e com o default mostra a sensibilidade da medida à posição dos safepoints; e o `--ttsp` do async-profiler ajuda a caracterizar o trecho. (d) **Muda substancialmente.** No JDK 25, o JEP 518 fez a amostragem cooperativa reconstruir a stack no safepoint seguinte **ajustando para o viés**, o que reduz muito a discrepância; e o JEP 509 oferece `jdk.CPUTimeSample`, que amostra por CPU consumida e não depende de safepoint. A conclusão "não confie no JFR para CPU" era correta no 21 e precisa de qualificador de versão no 25.

**A1.** Esqueleto e critérios:
```java
@Label("Cache Operation") @Category({"Cache Performance"})
@Threshold("5 ms") @StackTrace(true)
public class CacheEvent extends Event {
    @Label("Key") String key;
    @Label("Hit") boolean hit;
    @Label("Cache Name") String cacheName;
}
```
No `CacheService`, o padrão obrigatório é guardar tudo com `if (event.isEnabled())` — sem isso, você paga a montagem dos campos mesmo com o evento desligado, que é exatamente o custo que o `@Threshold` deveria evitar. Extração: `jfr print --events CacheEvent rec.jfr`, ou `jfr print --json` com agregação por `hit`. Uma boa resposta observa que registrar a chave crua pode vazar dado sensível para o arquivo `.jfr`, e propõe hash ou prefixo.

**A2.** Uma boa resposta cobre: (1) confirmar que o perfil comparado tem a mesma carga, o mesmo hardware e o mesmo estado de warm-up — perfis de máquinas diferentes não são comparáveis; (2) distinguir causa de consequência — `serialize` pode ter crescido porque o payload cresceu, e aí o commit culpado está no modelo de dados, não no serializador; medir o **tamanho do payload** decide isso; (3) normalizar as contagens antes de qualquer comparação, e usar differential flame graph ([Módulo 1.6.2](modulo-1.6.2-flame-graphs.md)); (4) isolar por bisect sobre os commits que tocam o modelo, o serializador ou sua configuração; (5) avaliar os fixes contra o custo: reduzir campos, trocar de formato, cachear, ou pré-computar — a escolha depende de quem consome a saída, não do perfil.

**A3.** Sequência: dump do buffer contínuo; `jfr summary` para confirmar cobertura da janela; `jfr view` nas visões de contenção, GC e I/O. Discriminação por evento:
- **(c) GC** é o primeiro a excluir, porque é o mais barato de verificar: `jdk.GarbageCollection` mostra pausas e causas. Pausas somando muito menos que 4,2 s excluem a hipótese.
- **(b) monitor**: `jdk.JavaMonitorEnter` com stack trace. Ausência **só** é conclusiva depois de conferir o threshold.
- **(a) pool esgotado** e **(d) I/O lento** ambos aparecem em `jdk.ThreadPark` e `jdk.SocketRead`, e é aí que a maioria das investigações erra. A distinção é quantitativa: se o tempo de **espera pela conexão** domina o tempo de **uso** da conexão, o pool é o gargalo; se a query em si é lenta, o pool está corretamente dimensionado e o problema é o banco. Aumentar o pool no segundo caso piora ([Módulo 1.8.2](modulo-1.8.2-connection-pools-db.md)).
- **(e) pinning**: `jdk.VirtualThreadPinned`. Com o [JEP 491 (JDK 24)](https://openjdk.org/jeps/491), `synchronized` **não causa mais pinning**; os casos residuais são downcalls nativos e class initializers. Para o dump, `jcmd <pid> Thread.dump_to_file -format=json` — `jstack` não lista virtual threads e produziria a conclusão falsa de que quase não há threads.

O ponto metodológico do exercício: "centenas de threads em espera" é um sintoma compatível com todos os cinco candidatos. O que decide é o evento certo, com o threshold certo — e saber qual evidência **exclui** cada hipótese, não apenas qual a confirma.

</details>

---

## 13. Resumo Executivo

- **Meça antes de otimizar, calcule antes de codificar.** O profiler diz onde está o tempo; Amdahl diz se vale mexer. Inverter a ordem produz semanas de trabalho com ganho nulo.
- **Escolha o relógio antes da ferramenta.** CPU time responde "onde queimo ciclos"; wall-clock responde "onde o tempo de resposta vai". Aplicar CPU profiling a serviço I/O-bound produz o diagnóstico falso "não há gargalo".
- **O JFR é o barramento de eventos do runtime, não apenas um profiler.** Com rolling buffer e `maxage` maior que o tempo de resposta humana, é a única ferramenta que permite diagnosticar um incidente depois que ele terminou.
- **No JDK 25, "o JFR tem safepoint bias" precisa de qualificador.** O [JEP 518](https://openjdk.org/jeps/518) tornou a amostragem cooperativa com ajuste de viés, e o [JEP 509](https://openjdk.org/jeps/509) acrescentou `jdk.CPUTimeSample` (experimental, Linux), que amostra por CPU consumida e cobre frames nativos.
- **O async-profiler amostra por sinal, via `AsyncGetCallTrace`** — função exportada da libjvm, sem especificação e fora de JVMTI —, o que dispensa safepoint. Alocação vem de callbacks de TLAB: cada amostra é aproximadamente um TLAB de bytes, não um objeto.
- **`--cstack` é sobre stack nativa, não sobre inlining de Java.** Frames Java inlinados já aparecem no perfil; decisões de inlining se investigam com `PrintInlining` e JITWatch.
- **O evento de bloqueio certo decide o diagnóstico:** `synchronized` → `jdk.JavaMonitorEnter`; `Object.wait()` → `jdk.JavaMonitorWait`; `j.u.c.` e pools de conexão → `jdk.ThreadPark`. E "zero eventos" não significa "zero contenção" enquanto o threshold (20 ms default, 10 ms profile) não tiver sido conferido.
- **A contagem de amostras é o que autoriza a conclusão.** Erro relativo, não absoluto: ~100 amostras dão ~10% de incerteza; 6 amostras dão 41%, por mais estreita que a barra de erro pareça.
- **Alocação e CPU são perfis complementares e não substituíveis.** O custo de alocar não aparece onde se aloca — reaparece depois, como pausa de GC, atribuído a outra thread.
- **`jstack` não lista virtual threads.** Em aplicação Loom, use `jcmd <pid> Thread.dump_to_file -format=json`; o dump clássico é enganosamente vazio.
- **Sem baseline não há validação.** Registre throughput e p50/p99/p99.9 antes da mudança, reexecute nas mesmas condições, e explique a diferença entre o ganho previsto e o obtido — essa diferença é o aprendizado.

---

## 14. Próximo Módulo

Este módulo montou o instrumental: o JFR como gravador contínuo do runtime e o async-profiler como instrumento de resolução alta, ambos calibrados contra o comportamento real do OpenJDK 25. Você sabe iniciar uma coleta, escolher o relógio adequado ao sintoma, mapear cada tipo de espera ao evento que a registra, e julgar se uma amostra sustenta uma conclusão.

Falta a linguagem em que esses dados são lidos. O **[Módulo 1.6.2 — Flame Graphs: Leitura e Interpretação](modulo-1.6.2-flame-graphs.md)** trata exclusivamente disso: a álgebra de largura que separa "o tempo passa por aqui" de "o tempo é gasto aqui"; os padrões visuais recorrentes na JVM (torre de frameworks, platô de biblioteca, explosão megamórfica); a diferença de leitura entre perfis de CPU, wall-clock, off-CPU e alocação; e o differential flame graph, que transforma "algo piorou depois do deploy" em "este frame cresceu tanto". O laboratório reaproveita o mesmo harness da §7, para que a comparação entre os dois módulos seja legítima.

Depois dele, o **[Módulo 1.6.3 — JMH: Microbenchmarks Corretos](modulo-1.6.3-jmh-microbenchmarks.md)** fecha o pilar pelo outro lado: encontrado o gargalo, como medir com rigor o efeito de uma mudança.

### Leitura adicional canônica

| Fonte | Relevância |
|---|---|
| [JEP 328 — Flight Recorder](https://openjdk.org/jeps/328) | decisões de design do JFR e o modelo de eventos |
| [JEP 518 — JFR Cooperative Sampling](https://openjdk.org/jeps/518) | como o sampler funciona no baseline e por que o viés diminuiu |
| [JEP 509 — JFR CPU-Time Profiling](https://openjdk.org/jeps/509) | `jdk.CPUTimeSample`, suas garantias e seus limites (experimental, Linux) |
| [JEP 520 — JFR Method Timing & Tracing](https://openjdk.org/jeps/520) | o meio-termo entre sampling e instrumentação total |
| [Erik Gahlin — What's new for JFR in JDK 25](https://egahlin.github.io/2025/05/31/whats-new-in-jdk-25.html) | panorama do autor do subsistema; `@Throttle`, `@Contextual`, views |
| [`default.jfc` / `profile.jfc` no source do OpenJDK](https://github.com/openjdk/jdk/tree/master/src/jdk.jfr/share/conf/jfr) | **a** fonte de verdade sobre thresholds e períodos — confira aqui antes de citar qualquer default |
| [async-profiler — ProfilingModes.md](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilingModes.md) | mecanismo real de cada modo, incluindo os callbacks de TLAB |
| [async-profiler — ProfilerOptions.md](https://github.com/async-profiler/async-profiler/blob/master/docs/ProfilerOptions.md) | lista completa de opções; consulte antes de citar qualquer flag |
| [Nitsan Wakart — Safepoints: Meaning, Side Effects and Overheads](https://psy-lob-saw.blogspot.com/2015/12/safepoints.html) | a referência sobre safepoints e o viés que eles produzem |
| [Brendan Gregg — The Flame Graph, CACM 59(6), jun/2016, pp. 48–57](https://dl.acm.org/doi/10.1145/2909476) | o artigo original da visualização, aprofundado no Módulo 1.6.2 |
| Scott Oaks — *Java Performance*, 2ª ed. (O'Reilly, 2020), cap. 3 | panorama de ferramentas; confira as versões, o livro antecede o baseline |
