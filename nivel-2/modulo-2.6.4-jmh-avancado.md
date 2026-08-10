# Módulo 2.6.4 — JMH Avançado: Blackhole, Forks e Profilers

> **Pré-requisitos:** módulo 1.6.3 (JMH: Microbenchmarks Corretos na JVM), módulo 1.4.2 (Inlining e Escape Analysis), módulo 2.6.2 (async-profiler Avançado — necessário para a integração `-prof async` da Seção 5)
> **Tempo estimado:** 5 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot) · JMH 1.37+. Comandos, atributos de anotação e defaults citados são os da série 1.37+; divergências de versões anteriores de JMH são sinalizadas com `> **Específico de versão:**`.

---

**Objetivos de aprendizagem** — ao final deste módulo, você será capaz de:

- Explicar com precisão o mecanismo pelo qual Dead Code Elimination e constant folding invalidam benchmarks, e por que `Blackhole.consume()` neutraliza o primeiro sem depender da alegação comum de que o método "não pode ser inlineado".
- Configurar `@Fork`, `@Warmup` e `@Measurement` corretamente para resultados publicáveis, citando os defaults reais do JMH — não os presumidos por analogia com outras ferramentas.
- Escolher `BenchmarkMode` e o `Scope` de `@State` apropriados para um cenário de produção dado, justificando a escolha em termos do padrão de acesso real.
- Ler e diagnosticar o output de `-prof gc`, `-prof perfasm`/`-prof xperfasm` e do relatório padrão do JMH, distinguindo ruído estatístico de artefato de medição.
- Reconhecer e corrigir os cinco anti-patterns mais recorrentes de JMH em benchmarks escritos por terceiros — incluindo os que parecem "conservadores" mas não são.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo existem para fechar a aritmética do argumento — Dead Code Elimination — e não são a medição de um incidente específico. A versão completa, com estrutura investigativa (sintoma → hipótese → medição → causa raiz → solução → impacto → lição), está na Seção 8, Caso 8.1.

Uma equipe substitui um algoritmo de compressão e roda um benchmark JMH "rápido" para validar o ganho antes de propor a migração. O resultado: a implementação antiga fica em `10 μs/op`; a nova, em `10 ns/op`. Mil vezes mais rápida. A proposta de migração é aprovada na reunião seguinte, com o número no slide.

O número estava errado por três ordens de grandeza de forma silenciosa: o método `@Benchmark` chamava `newAlgorithm.compress(data)` e descartava o retorno. O JIT, ao perceber que o resultado do cálculo nunca era lido, eliminou o cálculo inteiro — o benchmark media o custo de uma chamada de método que não fazia nada. Depois de corrigir o benchmark para consumir o retorno, o ganho real era **15%**, não 1000×. Ainda uma boa otimização — mas não a que justificava reescrever o pipeline de serialização inteiro, o que era o plano original baseado no número errado.

### Por que isso importa

JMH existe porque benchmarks ingênuos (`System.currentTimeMillis()` em loop) sofrem de pelo menos quatro problemas simultâneos: JIT ainda não compilado (warmup ausente), otimizações do compilador que eliminam o "trabalho" que você queria medir, resolução de clock insuficiente para operações de nanosegundos, e nenhuma forma sistemática de reportar variância. JMH resolve os quatro — mas só quando usado corretamente. Um benchmark JMH mal escrito é **mais perigoso** que um benchmark ingênuo malfeito, porque carrega a credibilidade da ferramenta certa aplicada de forma errada: a equipe confia no número porque "usamos JMH", sem verificar se o JMH estava de fato medindo o que a equipe pensava.

O dano concreto de um benchmark inválido não é o benchmark — é a decisão de engenharia tomada em cima dele, frequentemente cara de reverter (migração de biblioteca, reescrita de hot path, escolha de estrutura de dados que se propaga por dezenas de call sites).

**Tabela 2.6.4-1 — Consequência de cada armadilha de JMH não tratada**

| Armadilha | Sintoma no benchmark | Consequência na decisão de engenharia |
|---|---|---|
| Dead Code Elimination | Score muitas ordens de grandeza abaixo do esperado pela complexidade real da operação | Algoritmo "vencedor" que na prática não executou; decisão tomada sobre dado inexistente |
| Constant folding | Operação aritmética simples mede sub-nanosegundo, igual para todas as variantes | Comparação de estruturas ou algoritmos "empata" porque nenhuma variante calculou nada real |
| `@Fork(1)` usado para número final | Erro reportado menor que a variância real entre JVMs | Regressão real de 5–10% passa despercebida porque o "ruído" mostrado é menor que a diferença |
| `Scope` de `@State` incompatível com o acesso real em produção | Benchmark mede ausência de contenção onde produção tem contenção (ou o oposto) | Estrutura de dados escolhida otimiza para o cenário que não ocorre em produção |
| `@Setup(Level.Invocation)` em operação rápida | Overhead do fixture domina o tempo medido | Operação parece muito mais cara do que é; esforço de otimização mal direcionado |

### Sintomas comuns de benchmark JMH inválido

- Score muito menor do que a complexidade do algoritmo sugere — por vezes menor que 1 ns/op para uma operação que claramente faz trabalho.
- `Error` (a barra `±`) muito maior que o `Score`, indicando instabilidade que o benchmark não isola.
- Resultado que contradiz o comportamento observado em produção sob a mesma carga lógica.
- Score que muda de forma consistente ao reordenar métodos `@Benchmark` dentro da mesma classe (sinal de estado compartilhado indevido ou de otimização cruzada entre métodos).
- Resultado que não se reproduz entre execuções separadas por minutos, sem nenhuma mudança de código.

---

## 2. Fundamentos Conceituais

### Microbenchmarking: o que é e o que não é

Um microbenchmark mede o custo de uma unidade de código pequena — um método, uma expressão, uma estrutura de dados — isolada do resto do sistema, com precisão de nanosegundos a microssegundos. Isso o distingue de um load test (mede o sistema completo sob carga simulada, Módulo 1.8.1) e de um benchmark de aplicação (mede um fluxo de ponta a ponta). Um microbenchmark responde "quanto custa isto, exatamente" — não "o sistema aguenta esta carga".

Essa distinção retoma a diferença entre **observar** e **medir** do Módulo 1.1.1: um flame graph observa onde o tempo é gasto em produção; um microbenchmark JMH mede, com precisão estatística, quanto uma alternativa específica custaria. As duas atividades são complementares e nesta ordem — o profiler aponta o candidato a otimizar (Módulo 1.6.2), o JMH quantifica se a alternativa proposta realmente ajuda.

### Dead Code Elimination, constant folding e loop-invariant code motion: três otimizações, uma ameaça comum

Estas não são falhas do compilador — são otimizações corretas e desejáveis em código de produção, que se tornam armadilhas especificamente no contexto de medição:

- **Dead Code Elimination (DCE):** o compilador remove computação cujo resultado nunca é lido por nenhum caminho observável do programa. Correto em produção (por que calcular algo que ninguém usa?); catastrófico em um benchmark cujo único propósito é medir aquele cálculo.
- **Constant folding:** quando todos os operandos de uma expressão são conhecidos em tempo de compilação (incluindo em tempo de compilação JIT, não só `javac`), o compilador substitui a expressão pelo resultado. Um campo `final` com valor conhecido no momento da compilação C2 é candidato.
- **Loop-invariant code motion:** cálculos dentro de um loop que não dependem da variável de iteração são movidos para fora do loop. Em um benchmark que envolve um loop de "trabalho" mal desenhado, o compilador pode mover a única computação real para fora, e o loop medido passa a não fazer nada.

Os três dependem da mesma condição: **o compilador consegue provar que o resultado não é observável**. A defesa do JMH — retornar o valor do `@Benchmark` ou usar `Blackhole` — ataca exatamente essa condição, tornando o resultado artificialmente observável.

### Blackhole: o que realmente impede a eliminação

A explicação mais repetida sobre `Blackhole.consume(value)` é que o método "está marcado para nunca ser inlineado". Isso é impreciso e vale a pena corrigir, porque é o tipo de meia-verdade que sobrevive por soar plausível.

> **Insight:** o que impede o JIT de eliminar `value` não é a ausência de inlining — o compilador poderia inlinear `consume()` inteiro e ainda assim não teria como eliminar o cálculo. O motivo real é que a implementação de `Blackhole` grava o valor recebido em campos internos do objeto (com padding para evitar false sharing entre threads de benchmark) e, periodicamente, executa uma checagem de consistência sobre o valor acumulado. Uma escrita em um campo de um objeto que sobrevive ao método é, por definição, um efeito colateral observável: o compilador não pode provar que ela é descartável, então não pode eliminar o cálculo que a alimenta — **inlineado ou não**. Retornar o valor de um `@Benchmark` funciona pelo mesmo princípio: o bytecode gerado pelo JMH para o método `_avgt`/`_thrpt` (o wrapper real que o harness invoca) passa o retorno para um `Blackhole` interno automaticamente.

Essa distinção importa na prática: um leitor que acredita que "Blackhole funciona porque não pode ser inlineado" pode concluir, erroneamente, que qualquer chamada de método não-inlineável (por exemplo, uma chamada virtual megamórfica) protege contra DCE da mesma forma. Não protege — uma chamada virtual não-inlineada que não produz efeito colateral observável ainda pode ter seu retorno descartado silenciosamente se ele não for consumido.

### BenchmarkMode: quatro perguntas diferentes sobre o mesmo código

```java
@BenchmarkMode(Mode.Throughput)     // quantas operações completam por unidade de tempo
@BenchmarkMode(Mode.AverageTime)    // tempo médio por operação
@BenchmarkMode(Mode.SampleTime)     // distribuição de tempos individuais (percentis)
@BenchmarkMode(Mode.SingleShotTime) // tempo de uma única invocação, sem loop de medição
@BenchmarkMode(Mode.All)            // todos os quatro no mesmo run
```

Estes não são quatro formas de expressar o mesmo número — são quatro perguntas estatísticas distintas, e a Seção 3 mostra por que `Throughput` e `AverageTime` podem divergir mesmo medindo exatamente o mesmo código.

**Quando usar cada modo:**

| Modo | Cenário | O que reporta |
|---|---|---|
| `Throughput` | Comparar implementações rápidas (< 1 μs), maximizar volume | ops/unidade de tempo |
| `AverageTime` | Operações de 1 μs a 1 ms (parsing, serialização, alocação) | tempo médio por operação |
| `SampleTime` | Quando a cauda importa (p99, p99.9) — tail latency | distribuição completa de amostras |
| `SingleShotTime` | Cold start, I/O, operações que não devem repetir em loop apertado | tempo de uma execução isolada |

### Scope de @State: o que cada um simula

`@State` declara o ciclo de vida e o compartilhamento dos dados de fixture entre as threads de benchmark:

- `Scope.Benchmark`: uma única instância compartilhada por **todas** as threads da medição. Simula acesso concorrente real a uma estrutura compartilhada.
- `Scope.Thread`: uma instância por thread de benchmark, sem compartilhamento. Simula uso single-threaded ou dados particionados por thread.
- `Scope.Group`: uma instância por grupo de threads, usado com `@Group`/`@GroupThreads` para simular papéis assimétricos (ex.: produtores e consumidores).

A escolha errada aqui não produz um erro de compilação nem um número obviamente absurdo — produz um número plausível que mede o cenário errado. É o anti-pattern mais caro do módulo, tratado em detalhe no Caso 8.2.

> **Checkpoint:** um benchmark usa `Scope.Thread` para comparar `HashMap` (com `synchronized` externo) contra `ConcurrentHashMap`, com 8 threads. Por que esse benchmark não mede o que a equipe pensa que está medindo?
>
> **Resposta:** com `Scope.Thread`, cada uma das 8 threads recebe sua própria instância do mapa — não há concorrência real sobre a mesma estrutura, então o `synchronized` nunca contende e o overhead de coordenação do `ConcurrentHashMap` nunca se paga. O benchmark mede o custo de acesso single-threaded a cada estrutura, multiplicado por 8 threads independentes — não o comportamento sob contenção real, que é exatamente o cenário em que a escolha entre as duas estruturas importa.

---

## 3. Base Teórica

### Por que um fork não basta: dois modelos de ruído distintos

Uma medição JMH tem duas fontes de variância que **não** são a mesma coisa e que exigem mecanismos diferentes para serem controladas:

1. **Ruído intra-fork:** variação entre iterações de measurement dentro da mesma JVM — interferência de GC, scheduling do SO, estado de cache. `@Measurement(iterations = N)` e o cálculo de erro dentro do fork capturam essa fonte.
2. **Ruído inter-fork (variância estrutural do JIT):** cada fork é um processo JVM novo, com sua própria sequência de decisões de compilação. O perfil que o profiling-guided compiler acumula durante o warmup depende de detalhes não controlados pelo benchmark — ordem de chamadas do sistema operacional, layout de código influenciado por ASLR, timing de coleta do GC durante o warmup. Duas JVMs executando o **mesmo** benchmark podem convergir para decisões de inlining ou de tiering ligeiramente diferentes. Uma única JVM, por definição, não pode revelar essa fonte de variância — ela é invisível de dentro do próprio fork.

Só múltiplos forks capturam a segunda fonte. É por isso que aumentar `iterations` dentro de um único fork nunca substitui aumentar `@Fork`: são medidas de ruídos diferentes, e reduzir um não informa nada sobre o outro.

### O intervalo de confiança que o JMH reporta

O output padrão do JMH mostra `Score ± Error`. Esse `Error` é um intervalo de confiança calculado a partir da distribuição t de Student sobre as amostras de todos os forks e iterações — **não** um desvio padrão simples.

> **Específico de versão:** o nível de confiança default do JMH é **99,9%**, não 95%. Isso é visível explicitamente ao rodar com saída detalhada (`-v EXTRA`), onde o JMH imprime o resultado como `Score ±(99.9%) Error`. Um `Error` relativamente largo no output padrão já reflete essa margem conservadora — não é, por si só, sinal de benchmark instável.

Heurística prática (não é uma lei estatística, é um guia operacional): `Error` abaixo de ~5% do `Score` costuma indicar medição estável; acima de ~10%, vale investigar — GC interferindo, benchmark sensível a estado externo, ou forks insuficientes antes de concluir que o número é confiável.

```
Benchmark                 (size)  Mode  Cnt    Score    Error  Units
MyBench.binarySearch          10  avgt    5    0.042 ±  0.003  us/op
                                                │        │
                                                │        └─ Error: IC de 99,9% (t-Student), não 95%
                                                └─ Score: média entre forks/iterações
```

### Throughput vs. AverageTime: por que não são exatamente recíprocos

`Mode.Throughput` mede operações concluídas por unidade de tempo; `Mode.AverageTime` mede o tempo médio de cada operação. Intuitivamente, um parece o inverso do outro — mas isso só é exatamente verdade quando o custo por operação tem variância zero.

`Throughput` é efetivamente uma média harmônica de tempos por operação; `AverageTime` é uma média aritmética. Pela desigualdade entre médias (AM ≥ HM), a média harmônica é sempre menor ou igual à aritmética, e a diferença **cresce com a variância** do custo por operação (consequência da desigualdade de Jensen sobre a convexidade de `1/x`). Para operações com custo estável (baixo `c_v`), a diferença é desprezível. Para operações com custo bimodal (ex.: cache hit vs. miss, ou uma operação com um `Setup(Level.Invocation)` raro mais caro), os dois modos podem divergir de forma perceptível, e nenhum dos dois está "errado" — estão respondendo perguntas diferentes.

> **Insight:** se `Throughput` e `AverageTime` (invertido) divergem de forma perceptível no mesmo benchmark, isso é, por si só, um sinal diagnóstico: a operação medida tem variância de custo relevante — vale rodar `Mode.SampleTime` para ver a distribuição completa antes de reportar um único número.

---

## 4. Funcionamento na JVM

### O pipeline de execução de um trial

```mermaid
flowchart TD
    A["Fork N iniciado<br/>(processo JVM novo)"] --> B["@Setup(Level.Trial)<br/>uma vez, dentro deste fork"]
    B --> C["Warmup iterations<br/>JIT compila e refina perfil"]
    C --> D["@Setup(Level.Iteration)<br/>antes de cada iteração de measurement"]
    D --> E["Measurement iterations<br/>dados entram no resultado"]
    E --> F["@TearDown(Level.Trial)<br/>fim deste fork"]
    F --> G{"Mais forks<br/>configurados?"}
    G -->|"sim"| A
    G -->|"não"| H["Agregação estatística<br/>entre todos os forks"]
```

O detalhe frequentemente simplificado de forma enganosa: **`@Setup(Level.Trial)` executa uma vez por fork, não uma vez para o benchmark inteiro.** Com `@Fork(3)`, o método anotado com `Level.Trial` roda três vezes — uma em cada JVM — não uma única vez global. Isso importa quando o setup tem efeito colateral fora da JVM (escrever um arquivo, abrir uma porta): o código precisa tolerar ser executado múltiplas vezes.

Dentro do warmup, a JVM percorre a mesma escada de tiered compilation de qualquer código de produção: interpretação → C1 sem profiling → C1 com profiling → C2 (ou o compilador ativo, se Graal como JIT estiver em uso). O número de iterações de warmup precisa ser suficiente para essa escada estabilizar — um warmup curto mede código ainda em C1, não o steady-state que a produção verá.

### @Fork: os atributos reais

A anotação `@Fork` tem seis atributos. A confusão mais comum é tentar fixar a versão da JVM usando um atributo que não existe:

```java
// INCORRETO — "-jvmVersion" não é um atributo de @Fork
@Fork(-jvmVersion = "25")

// CORRETO — o atributo real chama-se "jvm" e recebe o caminho do binário
@Fork(jvm = "/usr/lib/jvm/temurin-25/bin/java")
```

```java
public @interface Fork {
    int value() default -1;           // nº de forks; -1 = usar o default do runner
    int warmups() default -1;         // forks de warmup descartados (raro; ver Deep Dive)
    String jvm() default "";          // caminho para um binário java alternativo
    String[] jvmArgs() default {};    // substitui os argumentos default da JVM
    String[] jvmArgsPrepend() default {};  // adiciona ANTES dos argumentos default
    String[] jvmArgsAppend() default {};   // adiciona DEPOIS dos argumentos default
}
```

> **Fonte primária:** `org.openjdk.jmh.annotations.Fork` (Javadoc do JMH) documenta os seis atributos acima. `org.openjdk.jmh.runner.options.Defaults` define `MEASUREMENT_FORKS = 5` — o valor efetivamente aplicado quando `@Fork` está ausente ou usa o sentinel `-1`.

Isso corrige uma suposição comum: **o default do JMH quando nenhum `@Fork` é declarado já é 5 forks** — um valor conservador, adequado inclusive para publicação. O uso de `@Fork(1)` é sempre uma escolha explícita de reduzir rigor estatístico em troca de velocidade de iteração durante desenvolvimento; nunca é "o que acontece se você não configurar nada".

O atributo `jvm` é a forma correta de comparar builds ou versões de JDK diferentes no mesmo processo de benchmark, sem depender de rodar o JAR duas vezes manualmente:

```java
@Benchmark
@Fork(jvm = "/opt/jdk-21/bin/java")
public int methodOnJdk21() { return workload(); }
```

Como cada `@Benchmark` só aceita um `@Fork`, comparar duas JDKs para o **mesmo** método normalmente é feito rodando o JAR duas vezes com `-jvm <caminho>` na linha de comando (equivalente por fora do que `jvm=` faz por dentro da anotação), mantendo todo o resto do ambiente idêntico.

### @Param: parametrização combinatória

```java
@State(Scope.Benchmark)
public class MyBenchmark {
    @Param({"10", "100", "1000", "10000"})
    int size;

    List<Integer> list;

    @Setup(Level.Trial)
    public void setup() {
        list = new ArrayList<>(size);
        for (int i = 0; i < size; i++) list.add(i);
    }

    @Benchmark
    public int binarySearch() {
        return Collections.binarySearch(list, size / 2);
    }
}
// JMH executa o benchmark uma vez para cada valor de @Param,
// e reporta uma linha por combinação — não uma média entre elas.
```

Com múltiplos campos `@Param`, o JMH executa o produto cartesiano de todos os valores — um detalhe que faz a matriz de execução crescer rápido: dois parâmetros com 4 valores cada e `@Fork(5)` já são 20 execuções completas de warmup+measurement.

### Dead Code Elimination e constant folding no código gerado

```java
// PROBLEMA: resultado nunca é lido → o JIT pode eliminar a chamada inteira
@Benchmark
public void badBenchmark() {
    Math.sqrt(x);  // retorno descartado
}

// SOLUÇÃO 1: retornar o resultado — o JMH consome via Blackhole interno
@Benchmark
public double goodBenchmark1() {
    return Math.sqrt(x);
}

// SOLUÇÃO 2: Blackhole explícito, necessário para múltiplos resultados
@Benchmark
public void goodBenchmark2(Blackhole bh) {
    bh.consume(Math.sqrt(x));
    bh.consume(Math.log(x));
}
```

```java
// PROBLEMA: x é conhecido em tempo de compilação JIT → constant folding
@State(Scope.Benchmark)
public class FoldingProblem {
    final int x = 42;  // constante — o compilador pode resolver x*x em tempo de compilação

    @Benchmark
    public int bad() {
        return x * x;  // pode virar literal 1764; nada é medido
    }

    int y;

    @Setup(Level.Trial)
    public void setup() { y = 42; }

    @Benchmark
    public int good() {
        return y * y;  // y não é final — o compilador não pode assumir o valor
    }
}
```

> **Checkpoint:** por que `@Setup(Level.Trial)` é o nível correto para `setup()` nos dois exemplos acima, e não `Level.Invocation`?
>
> **Resposta:** nenhum dos dois benchmarks modifica `y` ou `list` durante a medição — são fixtures somente-leitura. `Level.Trial` popula a fixture uma vez por fork e a mantém estável durante todo o warmup e measurement daquele fork, sem custo adicional por operação. `Level.Invocation` recriaria a fixture a cada chamada, e esse custo de recriação — não o `x*x` ou o `binarySearch` — passaria a dominar o tempo medido.

---

## 5. Ferramentas e Instrumentação

### Anatomia da linha de comando

```bash
java -jar benchmarks.jar ".*HashMap.*" \
    -f 3 -wi 5 -i 10 \
    -bm avgt -tu us \
    -rf json -rff results.json
```

| Flag | Significado | Default do JMH quando omitida |
|---|---|---|
| `-f` | número de forks | `Defaults.MEASUREMENT_FORKS` = 5 |
| `-wi` | iterações de warmup | `Defaults.WARMUP_ITERATIONS` = 5 |
| `-i` | iterações de measurement | `Defaults.MEASUREMENT_ITERATIONS` = 5 |
| `-bm` | `BenchmarkMode` (`thrpt`, `avgt`, `sample`, `ss`, `all`) | o(s) modo(s) declarado(s) em `@BenchmarkMode` |
| `-tu` | unidade de tempo de saída | a declarada em `@OutputTimeUnit` |
| `-rf` / `-rff` | formato/arquivo de resultado exportado | nenhum (só stdout) |

### Lendo o output padrão

> Os números a seguir são **ilustrativos** — não foram medidos para este texto. Execute o laboratório da Seção 7 para obter os seus, no seu hardware.

```
Benchmark                 (size)  Mode  Cnt    Score    Error  Units
MyBench.binarySearch          10  avgt    5    0.042 ±  0.003  us/op
MyBench.binarySearch         100  avgt    5    0.089 ±  0.011  us/op
MyBench.binarySearch        1000  avgt    5    0.142 ±  0.009  us/op
MyBench.binarySearch       10000  avgt    5    0.198 ±  0.017  us/op
```

Leitura: `Cnt` é o número de amostras agregadas (iterações × forks) que entraram no cálculo do `Score`/`Error`. Um `Score` que cresce sub-linearmente com `size` (aqui, ~5× o tamanho para ~1,7× o tempo) é consistente com a complexidade logarítmica esperada de busca binária — um exemplo de como o resultado numérico deve ser conferido contra a expectativa analítica antes de aceitá-lo.

### Profilers embutidos — catálogo corrigido

**Tabela 2.6.4-2 — Profilers do JMH (`-prof <nome>`)**

| Profiler | Plataforma | O que mostra | Pré-requisito |
|---|---|---|---|
| `gc` | qualquer | alocação e atividade de GC normalizadas por operação | nenhum |
| `stack` | qualquer | amostragem simples de stack trace (sampler interno do JMH, não substitui async-profiler) | nenhum |
| `perfnorm` | Linux | hardware performance counters normalizados por operação (`cycles/op`, `instructions/op`, `cache-misses/op`) | `perf` do Linux instalado; `perf_event_paranoid` adequado |
| `perfasm` | Linux, macOS | assembly gerado pelo JIT, anotado com frequência de execução por instrução | hsdis para a arquitetura/JDK em uso (ver abaixo) |
| `xperfasm` | **Windows** | equivalente funcional ao `perfasm`, mas coleta as amostras via **ETW/Xperf (Windows Performance Toolkit)** em vez de `perf_events` do Linux | hsdis + Windows Performance Toolkit (WPT) instalado |
| `jfr` | qualquer | grava um arquivo JFR (`.jfr`) durante a execução do benchmark, para análise posterior | nenhum — JFR é embutido no JDK |
| `async` | Linux, macOS (parcial em Windows) | integra o async-profiler ao ciclo de warmup/measurement do JMH — CPU, alocação ou lock | JAR + biblioteca nativa do async-profiler no classpath; **não vem com o JMH** |

> **Armadilha:** `-prof xperfasm` **não é** "a versão Linux do perfasm com mais detalhe" — é o inverso: é a variante **Windows**, criada porque `perf_events` não existe nesse sistema operacional. Confundir os dois leva a tentar rodar `xperfasm` em um servidor Linux, onde ele simplesmente falha por falta do Xperf/ETW.

### hsdis: o disassembler que falta por padrão

`perfasm` e `xperfasm` (e a flag `-XX:+PrintAssembly` diretamente na JVM) dependem do **HotSpot Disassembler (hsdis)** — um plugin que traduz o código de máquina gerado pelo JIT em texto assembly legível. Ele não vem embutido no JDK por razões de licenciamento (depende de bibliotecas do binutils/GNU).

O código-fonte do hsdis vive em `src/utils/hsdis` dentro do próprio repositório do OpenJDK — **não** em `AdoptOpenJDK/jitwatch`, um repositório que não contém esse código e cuja referência é um erro de origem incerta que circula em material desatualizado. O caminho correto para consulta e build é:

```
https://github.com/openjdk/jdk/tree/master/src/utils/hsdis
```

O processo de build segue o `README` daquele diretório e depende da toolchain de binutils compatível com a arquitetura e a versão exata do JDK-alvo — construir contra a versão errada produz uma biblioteca que carrega mas produz assembly ilegível ou falha silenciosamente. Depois de construído, o artefato resultante (`hsdis-<arch>.so`/`.dll`/`.dylib`) precisa ser colocado onde a JVM o localiza (tipicamente o diretório de bibliotecas do próprio JDK usado para rodar o benchmark).

> **Armadilha:** hsdis é específico de arquitetura e, em alguma medida, de versão de binutils usada no build. Um binário obtido para uma combinação diferente de SO/arquitetura/JDK pode não carregar, e o `perfasm` falha ao anotar o assembly sem necessariamente abortar o benchmark — o resultado numérico ainda sai, só sem a anotação, o que pode passar despercebido.

### Descobrindo profilers disponíveis no seu ambiente

Antes de assumir que um profiler está disponível, o próprio JMH lista o que consegue detectar no ambiente atual:

```bash
java -jar benchmarks.jar -prof list
```

Isso evita descobrir a ausência de hsdis ou do async-profiler apenas no meio de uma medição de 20 minutos.

---

## 6. Metodologia Prática

### Matriz de decisão

**Tabela 2.6.4-3 — Escolha de configuração por cenário**

| Cenário | `BenchmarkMode` | `Scope` de `@State` | Forks mínimos |
|---|---|---|---|
| Comparar duas implementações de algoritmo puro (sem I/O, sem estado compartilhado) | `AverageTime` ou `Throughput` | `Scope.Thread` | 5 (default) |
| Validar estrutura de dados sob contenção real (produção multi-thread) | `Throughput` com `@Threads(N)` | `Scope.Benchmark` | 5 |
| Investigar tail latency de uma operação (SLO de p99) | `SampleTime` | conforme o padrão real de acesso | 5, medição mais longa |
| Medir cold start / operação não-repetível | `SingleShotTime` | `Scope.Thread` | tipicamente mais forks, menos iterações por fork |
| Comparar builds/JDKs diferentes | o mesmo modo nas duas execuções | igual nas duas execuções | 5, mesmo hardware, mesmas flags exceto a variável testada |

### Templates de configuração

```java
// Benchmarks de precisão sub-microssegundo
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 10, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(value = 5, jvmArgsAppend = {
    "-XX:+UseG1GC",
    "-Xms256m", "-Xmx256m",   // heap fixo: evita expansão/GC durante a medição
    "-XX:+AlwaysPreTouch"     // páginas pré-mapeadas: evita page faults no meio da medição
})
@State(Scope.Benchmark)
public class PreciseBenchmark { /* ... */ }
```

```java
// Benchmarks de latência com percentis
@BenchmarkMode(Mode.SampleTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 5, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 10, timeUnit = TimeUnit.SECONDS)
@Fork(5)
// Mode.SampleTime reporta P50, P90, P95, P99, P99.9, P99.99, P100 no output estendido
public class LatencyBenchmark { /* ... */ }
```

> **Insight:** o heap fixo (`-Xms` = `-Xmx`) evita o mesmo problema descrito no Módulo 1.1.1 (Deep Dive) para benchmarks em geral — expansão de heap envolve commit de memória e zeroing, um custo que contamina justamente as primeiras iterações de warmup se `-Xms` for menor que `-Xmx`.

### Benchmarks em CI: escopo deste módulo

Rodar um subconjunto de benchmarks com saída em JSON (`-rf json -rff results.json`) e comparar contra uma baseline é a base de um gate de regressão de performance — mas o desenho completo desse gate (tolerância estatística, o que falha o build, como versionar a baseline) é tratado no Módulo 2.8.2 (Regression Detection em CI), para não duplicar aqui uma metodologia que pertence a outro pilar.

> **Checkpoint:** um time reduz `@Fork` de 5 para 1 em todos os benchmarks do CI "para acelerar o pipeline". Que classe de regressão esse gate deixa de detectar de forma confiável?
>
> **Resposta:** regressões cuja magnitude é comparável à variância inter-fork (a variância estrutural do JIT descrita na Seção 3) — tipicamente regressões de 3-10%. Com um único fork, o gate não tem como distinguir "o código piorou 5%" de "esta JVM em particular compilou de um jeito ligeiramente diferente". O gate ainda pega regressões grandes (2× ou mais), mas perde precisão exatamente na faixa onde a maioria das regressões reais de produção acontece.

---

## 7. Hands-on / Laboratório

### Objetivo

Reproduzir, com medições no seu próprio hardware, os quatro fenômenos centrais do módulo: Dead Code Elimination, custo de alocação em concatenação de strings, complexidade algorítmica via `@Param`, e constant folding. Ao final você terá números **seus**, não os ilustrativos desta página.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+, JMH 1.37+
CPU:      mínimo 4 núcleos físicos dedicados
RAM:      mínimo 2 GB disponíveis
SO:       Linux x86-64 (referência para -prof perfasm).
          Windows: -prof xperfasm no lugar de perfasm (requer Windows
          Performance Toolkit instalado). macOS/aarch64: perfasm funciona
          com hsdis compatível; números absolutos diferem do x86-64.
Tempo:    ~12–15 min de execução completa (todos os experimentos,
          @Fork(2) conforme configurado no lab) + 30–45 min de análise
```

### Estrutura do projeto (`pom.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>lab.jvm.perf</groupId>
  <artifactId>lab-2.6.4</artifactId>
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

**Listing 2.6.4-1 — `AdvancedJMHLab.java`**

```java
import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;
import java.util.*;
import java.util.concurrent.TimeUnit;

/**
 * Lab: JMH avançado — DCE, Blackhole, @Param, constant folding, alocação.
 *
 * Compile: mvn clean package
 * Run:     java -jar target/benchmarks.jar -f 2 -wi 3 -i 5
 * Assembly (Linux/macOS, requer hsdis): java -jar target/benchmarks.jar
 *          -prof perfasm -f 1 -wi 3 -i 5 mathSqrt_return
 * Assembly (Windows, requer WPT + hsdis): substituir perfasm por xperfasm
 *
 * NOTA: @Fork(2) abaixo é reduzido deliberadamente para acelerar a execução
 * do lab. Para resultados que orientam uma decisão real, use o default do
 * JMH (5 forks) ou @Fork(5) explícito — ver Seção 4 sobre por que o default
 * já é conservador e por que @Fork(1)/@Fork(2) não substitui isso.
 */
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 3, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(value = 2, jvmArgsAppend = {"-Xms128m", "-Xmx128m", "-XX:+AlwaysPreTouch"})
public class AdvancedJMHLab {

    // ── Experimento 1: DCE vs Blackhole ──────────────────────────────────
    double x = Math.PI;

    @Benchmark
    public void mathSqrt_dce() {
        Math.sqrt(x);  // resultado descartado — candidato a DCE
    }

    @Benchmark
    public double mathSqrt_return() {
        return Math.sqrt(x);  // JMH consome o retorno via Blackhole interno
    }

    @Benchmark
    public void mathSqrt_blackhole(Blackhole bh) {
        bh.consume(Math.sqrt(x));
    }

    // ── Experimento 2: @Param — busca binária vs. linear ─────────────────
    @Param({"8", "64", "512", "4096"})
    int listSize;

    List<Integer> sortedList;

    @Setup(Level.Trial)
    public void setupList() {
        sortedList = new ArrayList<>(listSize);
        for (int i = 0; i < listSize; i++) sortedList.add(i * 2);
    }

    @Benchmark
    public int binarySearch() {
        return Collections.binarySearch(sortedList, listSize);
    }

    @Benchmark
    public int linearSearch() {
        int target = listSize;
        for (int i = 0; i < sortedList.size(); i++) {
            if (sortedList.get(i) == target) return i;
        }
        return -1;
    }

    // ── Experimento 3: constant folding ───────────────────────────────────
    final int constantX = 12345;
    int variableX;

    @Setup(Level.Trial)
    public void setupVariable() {
        variableX = 12345;  // mesmo valor, mas não-final
    }

    @Benchmark
    public int multiply_constant() {
        return constantX * constantX;  // candidato a resolução em tempo de compilação
    }

    @Benchmark
    public int multiply_variable() {
        return variableX * variableX;  // não pode ser dobrado — variableX pode mudar
    }

    // ── Experimento 4: alocação em concatenação de strings ────────────────
    String[] words = {"hello", "world", "java", "performance", "benchmark"};

    @Benchmark
    public String concat_plus() {
        String result = "";
        for (String w : words) result += w;  // gera N Strings intermediárias
        return result;
    }

    @Benchmark
    public String concat_builder() {
        StringBuilder sb = new StringBuilder(32);
        for (String w : words) sb.append(w);
        return sb.toString();
    }

    @Benchmark
    public String concat_join() {
        return String.join("", words);
    }
}
```

### Execução

```bash
mvn -q -B clean package

# Todos os experimentos:
java -jar target/benchmarks.jar

# Só o experimento de DCE, com foco em Score:
java -jar target/benchmarks.jar "mathSqrt.*"

# Alocação por operação, para comparar concat_plus vs concat_builder:
java -jar target/benchmarks.jar -prof gc "concat.*"

# Assembly do binarySearch (Linux/macOS, requer hsdis já instalado — ver Seção 5):
java -jar target/benchmarks.jar -prof perfasm binarySearch
```

### Critério de sucesso

1. **DCE:** `mathSqrt_dce` reporta um `Score` pelo menos uma ordem de grandeza menor que `mathSqrt_return` e `mathSqrt_blackhole` — os dois últimos devem ficar próximos entre si (ambos medem o `Math.sqrt` real).
2. **Alocação:** sob `-prof gc`, `concat_plus` reporta `gc.alloc.rate.norm` (bytes alocados por operação) sensivelmente maior que `concat_builder` e `concat_join`, proporcional ao número de `String` intermediárias criadas pelo laço de `+=`.
3. **Complexidade:** `binarySearch` cresce sub-linearmente com `listSize` (comportamento log n); `linearSearch` cresce aproximadamente proporcional a `listSize`. Comparando `listSize=8` com `listSize=4096` (multiplicador 512×), o tempo de `linearSearch` deve crescer muito mais que o de `binarySearch`.
4. **Constant folding:** `multiply_constant` e `multiply_variable` produzem `Score` na mesma ordem de grandeza real de uma multiplicação de inteiros — se `multiply_constant` aparecer artificialmente mais rápido que `multiply_variable` por mais de uma ordem de grandeza, é evidência de que o valor foi dobrado em tempo de compilação.

### Exercícios de extensão

- Repita o experimento de DCE com `@Fork(5)` (o default) e compare a variância do `Error` contra a execução com `@Fork(2)` do lab.
- Rode `-prof perfnorm` (Linux) em `binarySearch` e `linearSearch` e compare `cache-misses/op` entre os dois — busca binária tem padrão de acesso menos previsível para o prefetcher que busca linear.
- Adicione um quinto valor a `@Param` (`"1000000"`) e verifique se a vantagem de `binarySearch` continua crescendo na proporção prevista por `log₂(n)`.

---

## 8. Casos Reais

### Caso 8.1 — "Nosso algoritmo era 1.000× mais rápido" (era Dead Code Elimination)

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sintoma:** um benchmark JMH comparando um novo algoritmo de compressão contra o antigo reportou `10 ns/op` para o novo, contra `10 μs/op` do antigo — uma razão de 1.000×.

**Hipótese inicial da equipe:** o novo algoritmo é genuinamente muito superior; a proposta era migrar todo o pipeline de serialização para usá-lo.

**Medição adicional (antes de aprovar a migração):** ao inspecionar o benchmark, o `@Benchmark` do novo algoritmo tinha assinatura `void compress()` e descartava o `byte[]` retornado por `newAlgorithm.compress(data)`. O do algoritmo antigo retornava o `byte[]`.

**Causa raiz:** Dead Code Elimination. O compilador, ao perceber que o retorno do novo algoritmo nunca era lido por nenhum caminho observável, eliminou a chamada de compressão inteira — o benchmark media essencialmente o overhead de invocação de método, não a compressão.

**Solução:** alterar a assinatura do `@Benchmark` para retornar o `byte[]`:

```java
// "Milagroso" (incorreto) — resultado descartado
@Benchmark
public void compress() {
    newAlgorithm.compress(data);
}

// Corrigido — retorno consumido pelo JMH
@Benchmark
public byte[] compress() {
    return newAlgorithm.compress(data);
}
```

**Impacto medido (ilustrativo, ordem de grandeza esperada ao refazer o experimento):** após a correção, o novo algoritmo mediu ~`8,5 μs/op` contra `10 μs/op` do antigo — uma melhora real de **15%**, não 1.000×.

**Lição metodológica:** um ganho que parece bom demais para ser real, especialmente quando a razão é uma potência redonda alta (1.000×, 1.000.000×), é o primeiro lugar a verificar por DCE — não o último. A verificação leva menos de um minuto: inspecionar se o `@Benchmark` retorna algo ou usa `Blackhole`.

### Caso 8.2 — "O benchmark mostrava um ganho que a produção não confirmava"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Sintoma:** um benchmark JMH comparando `HashMap` sincronizado externamente contra `ConcurrentHashMap` reportou o `ConcurrentHashMap` 20% mais rápido. Em produção, após a migração, a latência do componente **piorou** cerca de 30% sob a carga normal do serviço.

**Hipótese inicial:** o ambiente de produção tem alguma característica (GC, contenção de CPU) que o benchmark não captura.

**Medição adicional:** revisão do código do benchmark mostrou `@State(Scope.Thread)` — cada thread de medição recebia sua própria instância do mapa. Com 8 threads de benchmark, havia 8 mapas independentes, sem nenhuma disputa real pelo mesmo dado.

**Causa raiz:** incompatibilidade entre o padrão de acesso do benchmark e o de produção. Em produção, o mapa é uma estrutura verdadeiramente compartilhada, acessada concorrentemente pelas mesmas threads de processamento de requisição — exatamente o cenário para o qual `ConcurrentHashMap` foi desenhado, mas também o cenário em que seu overhead de coordenação (segmentação interna, CAS em atualizações) só se paga quando há contenção real para amortizar. Sem contenção (o caso do benchmark original), esse overhead é custo puro, e `HashMap` com um lock simples é mais barato por operação.

**Solução:** reescrever o benchmark com `@State(Scope.Benchmark)` (uma instância compartilhada) e `@Threads(8)` (ou o número real de threads concorrentes de produção), refletindo o acesso real:

```java
@State(Scope.Benchmark)   // uma instância compartilhada — contenção real
@Threads(8)
public class CacheContentionBenchmark {
    Map<Integer, String> syncMap = Collections.synchronizedMap(new HashMap<>());
    Map<Integer, String> concurrentMap = new ConcurrentHashMap<>();
    // ...
}
```

**Impacto medido (ilustrativo):** o benchmark corrigido mostrou `HashMap` sincronizado ~15% mais rápido sob baixa contenção (poucas threads) e o `ConcurrentHashMap` ultrapassando a partir de um número maior de threads concorrentes — consistente com o que a produção observou depois da migração.

**Lição metodológica:** `Scope` de `@State` não é um detalhe de configuração — é a decisão que determina **qual pergunta** o benchmark está respondendo. Um benchmark tecnicamente correto (sem DCE, com Blackhole, com forks suficientes) ainda pode medir o cenário errado se o `Scope` não espelhar o padrão de acesso real.

---

## 9. Anti-patterns

### Anti-pattern 1 — `@Setup(Level.Invocation)` em operação de alta frequência

```java
// INCORRETO: executa ANTES DE CADA chamada do benchmark
// Com 1M ops/s, isso é 1M execuções de setup por segundo
@Setup(Level.Invocation)
public void setupData() {
    data = new byte[1024];
}

// CORRETO: setup no nível Trial ou Iteration, conforme o fixture precise
// ser renovado
@Setup(Level.Iteration)
public void setupData() {
    data = new byte[1024];
}
```

### Anti-pattern 2 — `Scope` incompatível com o padrão de acesso real

```java
// Scope.Benchmark = uma instância compartilhada entre todas as threads
// Scope.Thread    = uma instância por thread, sem compartilhamento

// ERRADO para medir uma estrutura sob contenção real de produção:
@State(Scope.Thread)  // cada thread tem seu próprio mapa — contenção zero
public class MisleadingBenchmark {
    Map<Integer, String> cache = new ConcurrentHashMap<>();
}
```

Ver Caso 8.2 para o custo concreto desse erro.

### Anti-pattern 3 — Heap insuficiente causando GC durante a medição

```java
// GC durante a medição = picos de latência que poluem o resultado
@Fork(jvmArgsAppend = {"-Xms2g", "-Xmx2g", "-XX:+AlwaysPreTouch"})
// Xms = Xmx: heap não expande durante o benchmark
// AlwaysPreTouch: páginas já mapeadas na inicialização, sem page faults
```

(mesmo mecanismo de custo de expansão de heap descrito no Módulo 1.1.1, Seção 11 — aqui o benchmark, não um serviço em produção, é quem paga o preço)

### Anti-pattern 4 — Confiar em `@Fork(1)` para números finais

```java
// O default do JMH sem @Fork já é 5 (Defaults.MEASUREMENT_FORKS) — conservador.
// O anti-pattern real não é "esquecer" de configurar forks: é configurar
// @Fork(1) explicitamente para acelerar iteração local e nunca revisar
// antes de publicar o número.

@Fork(1)  // aceitável durante desenvolvimento ativo do benchmark
// ...
@Fork(5)  // ou omitir a anotação — obrigatório antes de comparar/publicar
```

Um único fork não expõe a variância estrutural entre JVMs descrita na Seção 3 — o `Error` reportado subestima o ruído real, e uma regressão de 5-10% pode passar despercebida.

### Anti-pattern 5 — Comparar builds de JDK diferentes sem fixar a versão corretamente

```java
// JDKs diferentes podem ter JIT, GC padrão e intrinsics diferentes.
// Comparações válidas exigem o MESMO JDK + mesmas flags, exceto a variável testada.

// INCORRETO: atributo inexistente
@Fork(-jvmVersion = "25")

// CORRETO: apontar explicitamente para o binário da JVM desejada
@Fork(jvm = "/opt/jdk-25/bin/java")
```

---

## 10. Checklist Operacional

### Antes de escrever o benchmark

- [ ] A pergunta que o benchmark responde está definida ("quanto custa X" — não "o sistema aguenta Y")
- [ ] O padrão de acesso real (single-thread, contenção, tamanho de dados) foi identificado antes de escolher `Scope`
- [ ] Confirmado que JMH é a ferramenta certa e não um load test ou profiler (Módulo 1.1.1, Seção 2)

### Ao configurar `@State`/`@Setup`

- [ ] Nível de `@Setup` escolhido conforme o fixture é (ou não) modificado durante a medição
- [ ] `Scope` escolhido espelha o compartilhamento real entre threads em produção
- [ ] Nenhum campo `final` alimenta diretamente um cálculo que o benchmark pretende medir (risco de constant folding)

### Ao configurar `@Fork`/`@Warmup`/`@Measurement`

- [ ] `@Fork` explícito ou default (5) mantido — nunca `@Fork(1)` fora de desenvolvimento ativo
- [ ] Warmup suficiente para a escada de tiered compilation estabilizar (mínimo 5 iterações como ponto de partida)
- [ ] Heap fixo (`-Xms` = `-Xmx`) e `AlwaysPreTouch` quando o benchmark é sensível a GC
- [ ] Ao comparar JDKs/builds, usado `jvm=` (ou `-jvm` na CLI) — nunca um atributo inexistente

### Ao rodar

- [ ] Todo `@Benchmark` retorna valor ou usa `Blackhole` — nenhum resultado descartado
- [ ] Ambiente isolado: CPU governor em performance, sem outros processos competindo por núcleos
- [ ] Profilers necessários (`perfasm`/`xperfasm`, `async`) confirmados disponíveis via `-prof list` antes da execução longa

### Ao interpretar o resultado

- [ ] `Score` conferido contra a expectativa analítica de complexidade/custo — não aceito só porque "saiu um número"
- [ ] `Error` (IC 99,9%) revisado; investigado se acima de ~10% do `Score`
- [ ] Resultado comparado, quando possível, com comportamento observado em produção sob carga equivalente

### Antes de publicar/comparar

- [ ] Mesma JDK, mesmas flags (exceto a variável testada), mesmo hardware entre baseline e comparação
- [ ] `@Fork` ≥ 5 (ou justificativa explícita do contrário) para o número que embasa a decisão
- [ ] Resultado revisado por outra pessoa que confira o código do benchmark, não só o número final

---

## 11. Deep Dive

### O que `Blackhole` faz internamente, além do exposto na Seção 2

Além das escritas em campos internos, a implementação de `Blackhole` inclui uma checagem periódica de consistência sobre o estado acumulado — um mecanismo que cria uma dependência de dados aparente entre chamadas sucessivas, dificultando ainda mais qualquer forma de otimização especulativa que o JIT pudesse tentar sobre a sequência de `consume()`. O detalhe exato dessa checagem varia entre versões do JMH; o que se mantém estável entre versões é o princípio da Seção 2: o mecanismo depende de efeito colateral observável, não de bloqueio de inlining.

### `@CompilerControl`: controlando inlining de métodos auxiliares

Benchmarks que usam um método auxiliar (por exemplo, um gerador de índice aleatório chamado dentro de cada `@Benchmark`) podem sofrer um viés sutil: se o JIT decidir inlinear esse auxiliar de forma diferente entre duas variantes do benchmark, a comparação deixa de ser justa. `org.openjdk.jmh.annotations.CompilerControl` permite forçar a decisão:

```java
@CompilerControl(CompilerControl.Mode.DONT_INLINE)
private int helperIndex() {
    return ThreadLocalRandom.current().nextInt(size);
}
```

Modos disponíveis: `INLINE`, `DONT_INLINE`, `FORCE_INLINE`, `EXCLUDE` (o último impede a compilação do método pelo JIT, mantendo-o sempre interpretado — útil para isolar o custo do interpretador em comparações específicas). Esse controle é uma ferramenta cirúrgica: usá-lo em todo método auxiliar por padrão introduz mais viés do que resolve — reserve para quando houver suspeita concreta de inlining assimétrico entre variantes comparadas.

### OSR e o loop de medição do JMH (referência cruzada)

O Módulo 1.1.1 (Deep Dive, Seção 11) trata On-Stack Replacement e por que loops de medição muito longos dentro de um único método podem ficar presos em código compilado por OSR, potencialmente mais lento que a compilação normal do mesmo método. O JMH mitiga isso estruturalmente: o loop de medição gerado pelo harness é dimensionado e o `@Fork` garante que cada trial comece em uma JVM limpa — mas a mitigação não é absoluta para benchmarks com laços internos muito longos dentro do próprio código medido (não do harness).

### Por que `warmups` (forks de warmup descartados) existe e quando usar

O atributo `warmups` de `@Fork` cria forks inteiros que são executados e **descartados** antes dos forks que efetivamente contam para o resultado. É diferente de `@Warmup` (iterações de warmup dentro de cada fork mantido). O caso de uso é raro: ambientes onde o **primeiro** fork de uma sequência sofre efeitos de sistema (cache de disco frio, JIT de outras JVMs competindo por recursos do host) que forks subsequentes não sofrem. Para a maioria dos benchmarks, `warmups` permanece no default (nenhum) — configurá-lo sem uma razão específica só aumenta o tempo total de execução.

### Perfasm/xperfasm: o que procurar no assembly anotado

Ao ler a saída de `perfasm`/`xperfasm`, três padrões concentram a maior parte do valor diagnóstico: instruções com registradores `xmm`/`ymm` (vetorização automática — SIMD), instruções `call` inesperadas dentro de um hot loop que deveria estar totalmente inlineado, e instruções de CAS (`lock cmpxchg` em x86-64) revelando sincronização implícita (monitor, `AtomicX`) que o código-fonte não deixa óbvia. A anotação de frequência ao lado de cada instrução aponta exatamente onde o tempo é gasto dentro do método compilado — granularidade que nenhum profiler de amostragem de stack oferece.

---

## 12. Exercícios

### Básico

**B1 — Dead Code Elimination**

O que é Dead Code Elimination no contexto de JMH, e por que retornar o valor de um `@Benchmark` já é suficiente para evitá-la, sem precisar de `Blackhole` explícito?

**B2 — Throughput vs. SampleTime**

Qual é a diferença fundamental entre `Mode.Throughput` e `Mode.SampleTime`? Em qual cenário `SampleTime` é estritamente necessário e `Throughput` não seria suficiente?

### Intermediário

**I1 — Forks vs. iterações**

Por que aumentar `@Measurement(iterations = ...)` dentro de um único fork não substitui aumentar `@Fork`? Que tipo de variância cada um captura?

**I2 — O que aconteceria se**

O que aconteceria com o resultado de um benchmark de `ConcurrentHashMap` vs. `HashMap` sincronizado se você trocasse `@State(Scope.Benchmark)` por `@State(Scope.Thread)`, mantendo tudo o mais igual? A conclusão sobre qual estrutura é "melhor" mudaria? Por quê?

### Avançado

**A1 — perfasm vs. xperfasm**

Qual é a diferença de plataforma entre `-prof perfasm` e `-prof xperfasm`? Ambos dependem de qual componente comum, e por que esse componente não vem embutido no JDK?

**A2 — Por que**

Por que `Mode.Throughput` e o inverso de `Mode.AverageTime` podem divergir para o mesmo código medido, mesmo sem nenhum bug no benchmark? Que propriedade estatística da operação medida determina o tamanho dessa divergência?

**A3 — Benchmark completo com `@Fork(jvm=...)`**

Escreva a assinatura de um `@Benchmark` (não precisa implementar a lógica de negócio) que compare o mesmo método rodando em dois binários de JDK diferentes (por exemplo, JDK 21 e JDK 25), usando corretamente o atributo real de `@Fork` para isso. Explique por que essa comparação exige manter todas as outras variáveis (flags de GC, heap, hardware) idênticas entre as duas execuções.

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** DCE ocorre quando o JIT prova que o resultado de um cálculo nunca é lido por nenhum caminho observável do programa e, por isso, remove o cálculo inteiro. Retornar o valor de um `@Benchmark` é suficiente porque o JMH gera, por trás da anotação, um wrapper que passa esse retorno para um `Blackhole` interno automaticamente — o mesmo mecanismo de efeito colateral observável que o `Blackhole` explícito usa. `Blackhole` manual só é necessário quando o benchmark produz múltiplos resultados intermediários que o `@Benchmark` sozinho, com um único `return`, não consegue expor.

**B2:** `Throughput` mede quantas operações completam por unidade de tempo — uma média harmônica de custo por operação. `SampleTime` registra o tempo de cada invocação individualmente, permitindo reconstruir a distribuição completa e calcular percentis (P50, P99, P99.9). `SampleTime` é necessário sempre que a decisão de engenharia depende da cauda — por exemplo, validar um SLO de p99 — porque `Throughput`, sendo uma média, não revela se 1% das operações é 100× mais lenta que as demais.

**I1:** Iterações dentro do mesmo fork capturam ruído intra-fork (interferência de GC, scheduling do SO, estado de cache) — tudo o que pode variar sem trocar de processo JVM. `@Fork` cria uma JVM inteiramente nova a cada execução, capturando a variância estrutural das decisões de compilação do JIT (perfil acumulado durante o warmup, influenciado por fatores não controlados como ASLR e timing de GC). Mais iterações refinam a estimativa do primeiro tipo de ruído; não dizem nada sobre o segundo. Só múltiplos forks revelam se o resultado é um artefato de uma JVM específica.

**I2:** Sim, a conclusão mudaria. Com `Scope.Thread`, cada thread de benchmark recebe sua própria instância da estrutura — não há contenção real, e o overhead de coordenação do `ConcurrentHashMap` (segmentação interna, CAS) nunca se paga porque nunca há disputa para amortizar. Nesse cenário, `HashMap` sincronizado tende a aparecer mais rápido (menos overhead por operação isolada). Com `Scope.Benchmark`, a mesma instância é compartilhada por todas as threads, criando contenção real — o cenário em que `ConcurrentHashMap` foi desenhado para vencer. A "melhor" estrutura, nesse caso, depende inteiramente do `Scope`, o que é precisamente o ponto do Caso 8.2: o `Scope` decide qual pergunta está sendo respondida, não apenas como ela é respondida.

**A1:** `perfasm` roda em Linux e macOS e coleta as amostras que orientam a anotação de frequência via `perf_events` (Linux) ou mecanismo equivalente; `xperfasm` é a variante **Windows**, que coleta essas amostras via ETW/Xperf (Windows Performance Toolkit), já que `perf_events` não existe nesse sistema operacional. Ambos dependem do **hsdis** (HotSpot Disassembler) para traduzir o código de máquina do JIT em texto assembly legível — hsdis não vem embutido no JDK por depender de bibliotecas do binutils/GNU sujeitas a licenciamento diferente do OpenJDK.

**A2:** `Throughput` corresponde, na prática, a uma média harmônica dos tempos por operação; `AverageTime` corresponde a uma média aritmética. Pela desigualdade AM-HM (consequência da convexidade de `1/x`, formalizada pela desigualdade de Jensen), a média harmônica é sempre menor ou igual à aritmética, e a diferença entre as duas cresce com a **variância** do custo por operação. Para uma operação com custo estável, a diferença é desprezível; para uma operação com custo bimodal (ex.: cache hit vs. miss), os dois modos podem divergir de forma perceptível — nenhum dos dois está errado, mas reportar apenas um deles esconde a variância que `SampleTime` revelaria.

**A3:**

```java
@Benchmark
@Fork(value = 5, jvm = "/opt/jdk-21/bin/java",
      jvmArgsAppend = {"-Xms1g", "-Xmx1g", "-XX:+UseG1GC"})
public int serializeOnJdk21(MyState state) {
    return state.serializer.serialize(state.payload).length;
}
```

Para comparar de fato, o mesmo método (ou um par de métodos idênticos exceto pelo `jvm=`) precisa rodar com exatamente as mesmas flags de heap e coletor, no mesmo hardware, na mesma janela de tempo — qualquer diferença adicional (heap de tamanho diferente, coletor diferente, máquina diferente) se torna uma variável confundida com a diferença de JDK, e a comparação deixa de isolar o que se pretendia medir: o efeito da versão da JVM, e nada mais.

</details>

---

## 13. Resumo Executivo

- **Dead Code Elimination é a ameaça central de qualquer microbenchmark**, e a defesa (retornar o valor, ou `Blackhole.consume()`) funciona por criar um efeito colateral de memória observável — não por "impedir inlining", uma explicação popular e imprecisa.
- **O default do JMH sem `@Fork` já é 5 forks** (`Defaults.MEASUREMENT_FORKS`), um valor conservador. O anti-pattern real não é "esquecer" de configurar — é fixar `@Fork(1)` para acelerar iteração e esquecer de reverter antes de publicar um número.
- **`@Fork` não tem atributo `jvmVersion`.** Para fixar ou comparar versões de JVM, o atributo correto é `jvm`, que recebe o caminho de um binário `java` alternativo.
- **Forks e iterações capturam ruídos diferentes:** iterações dentro de um fork medem variância de ambiente (GC, scheduling); múltiplos forks medem variância estrutural do JIT, invisível de dentro de uma única JVM. Um não substitui o outro.
- **O `Error` do JMH é um intervalo de confiança de 99,9%**, não 95% — o output padrão já é conservador por default.
- **`-prof xperfasm` é o profiler Windows**, análogo ao `perfasm` (Linux/macOS), coletando via ETW/Xperf em vez de `perf_events`. Ambos dependem de **hsdis**, cujo código-fonte correto está em `src/utils/hsdis` no repositório `openjdk/jdk` — não em `AdoptOpenJDK/jitwatch`.
- **`Scope` de `@State` decide qual pergunta o benchmark responde, não apenas a precisão da resposta.** Um benchmark tecnicamente impecável ainda pode medir o cenário errado se o `Scope` não espelhar o padrão de acesso real de produção (Caso 8.2).
- **`Throughput` e `AverageTime` não são estritamente recíprocos** quando há variância no custo por operação — a divergência é uma pista diagnóstica, não um erro do benchmark.
- **Todo número "bom demais" (1000×, 1.000.000×) merece verificação de DCE antes de qualquer outra hipótese** — é o primeiro lugar a olhar, não o último.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.7.1 — Container Awareness: JVM em Kubernetes

Este módulo assumiu, na Seção 6 e no laboratório da Seção 7, um ambiente de execução com CPU dedicada e sem competição por recursos — a premissa mínima para que qualquer resultado de JMH seja confiável. O Módulo 2.7.1 trata exatamente do que acontece quando essa premissa falha: um benchmark (ou qualquer workload sensível a latência) rodando dentro de um container Kubernetes sem `--cpus` fixo ou sem `resources.limits.cpu` adequado sofre CFS throttling — pausas impostas pelo scheduler do kernel que nada têm a ver com JIT, GC ou o código medido, mas que produzem exatamente o tipo de variância inter-execução que a Seção 3 deste módulo atribuiu à estrutura do JIT.

No Módulo 2.7.1 você aprenderá:
- Como a JVM lê (ou não) os limites de cgroups v1/v2, e por que `UseContainerSupport` (default desde o JDK 11) não elimina todas as armadilhas de ergonomia.
- O mecanismo exato de CFS quota throttling e como ele se manifesta em threads de GC e de compilação JIT.
- Como dimensionar `-XX:MaxRAMPercentage` e `-XX:ActiveProcessorCount` corretamente para o limite real do container.
- Por que rodar o laboratório deste módulo (Seção 7) dentro de um container sem `--cpus` fixo produziria resultados não reproduzíveis — o mesmo princípio de isolamento de ambiente, aplicado à infraestrutura em vez de à JVM.

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| JMH — código-fonte e Javadoc (`github.com/openjdk/jmh`) | Código / documentação | Fonte primária para todo atributo de anotação citado neste módulo (`@Fork`, `Blackhole`, `@CompilerControl`) e para `org.openjdk.jmh.runner.options.Defaults`. |
| JMH Samples (`openjdk/jmh`, módulo `jmh-samples`) | Código | `JMHSample_08_DeadCode`, `JMHSample_09_Blackholes`, `JMHSample_12_Forking` — exemplos oficiais cobrindo exatamente as armadilhas deste módulo. |
| OpenJDK — `src/utils/hsdis` (`github.com/openjdk/jdk`) | Código / documentação | Fonte e instruções de build do HotSpot Disassembler, pré-requisito de `perfasm`/`xperfasm`/`-XX:+PrintAssembly`. |
| Brendan Gregg — "perf Examples" (brendangregg.com/perf.html) | Documentação | Contexto de uso do `perf` do Linux, base de `-prof perfnorm` e da coleta que alimenta `perfasm`. |
| Aleksey Shipilëv — blog pessoal (shipilev.net), série *JVM Anatomy Quarks* | Blog | Autor de referência em benchmarking JVM e um dos mantenedores históricos do JMH; a série trata custo real de alocação, locks e armadilhas de medição com metodologia reproduzível. |
| Módulo 1.1.1 (Metodologia de Performance Engineering), Seção 11 | Módulo do curso | Deep dive de OSR e do custo de expansão de heap (`-Xms` vs `-Xmx`), referenciado nas Seções 6 e 11 deste módulo. |

---

## Changelog da Reescrita

Lista do que mudou nesta reescrita, por quê, e com qual severidade original (ver relatório de auditoria em `reviews/2.6.4.md` para o detalhamento).

- **🔴 `@Fork(-jvmVersion=...)` citado como forma de fixar versão de JVM — atributo inexistente.** `@Fork` não tem `jvmVersion`. Corrigido em toda a Seção 4, Anti-pattern 5 e Exercício A3 para o atributo real, `jvm`, que recebe o caminho de um binário `java` alternativo.
- **🔴 `-prof xperfasm` descrito como "Linux perf + asm (mais detalhado que perfasm)" — inversão de plataforma.** É o profiler **Windows**, que coleta via ETW/Xperf (Windows Performance Toolkit) em vez de `perf_events` do Linux. Corrigido na Seção 5 (tabela de profilers) e sinalizado explicitamente com callout de Armadilha.
- **🔴 Default de forks descrito como "possivelmente `@Fork(1)` dependendo da versão".** O valor real é `Defaults.MEASUREMENT_FORKS = 5`. Corrigido na Seção 4, com citação de fonte primária (Javadoc de `Fork` e da classe `Defaults`), e o Anti-pattern 4 foi reformulado: o problema real não é "esquecer" de configurar (o default já é conservador) — é fixar `@Fork(1)` explicitamente e nunca reverter.
- **🔴 Erro aritmético no War Story 1: título prometia "1000× mais rápido" mas os números (10 μs vs. 0,001 ns) implicavam 10.000.000×.** Números reconstruídos para fechar exatamente em 1.000× (10 μs/op vs. 10 ns/op), preservando o ponto pedagógico e a conclusão original ("15% mais rápido" após a correção). Movido para a Seção 8 (Caso 8.1) com estrutura investigativa completa.
- **🔴 War Stories 1 e 2 sem citação nem rótulo de caso composto.** Ambos rotulados explicitamente como "caso composto para fins didáticos, baseado em padrões recorrentes" e reestruturados no formato sintoma → hipótese → medição → causa raiz → solução → impacto medido (rotulado como ilustrativo) → lição metodológica.
- **🔴 URL do hsdis apontando para `AdoptOpenJDK/jitwatch` — repositório que não contém esse código.** Corrigido para o local real, `src/utils/hsdis` no repositório `openjdk/jdk`, com descrição do processo de build sem inventar comandos específicos não verificados.
- **🔴 Duas citações não verificáveis** (Shipilëv, "JMH: State of the Art Microbenchmarking"; Wakart, "JMH — Death by 1000 Cuts") **removidas** da leitura canônica. Substituídas por fontes verificáveis e estáveis: o próprio repositório/Javadoc do JMH, os `jmh-samples` oficiais, o diretório `hsdis` do OpenJDK, e uma referência genérica ao blog de Shipilëv (sem título de talk/evento específico não conferível).
- **🔴 Módulo estruturado no template antigo de 11 seções, sem cabeçalho de metadados nem callouts padronizados.** Reestruturado nas 14 seções da Camada 6, com cabeçalho completo (pré-requisitos, tempo estimado, pilar, nível, baseline), bloco de objetivos de aprendizagem, e as seções antes ausentes: Fundamentos Conceituais, Base Teórica, Checklist Operacional, Deep Dive e Próximo Módulo com leitura canônica em tabela.
- **🟡 Lab sem versão de JDK, hardware ou critério de sucesso mensurável.** Adicionados: ambiente completo (JDK, build, CPU/RAM mínimos, SO, tempo esperado), e quatro critérios de sucesso mensuráveis e verificáveis a partir do próprio código do lab (Seção 7).
- **🟡 Explicação de `Blackhole` atribuindo o efeito a "não poder ser inlineado".** Corrigida para o mecanismo real — efeito colateral de escrita observável, independente da decisão de inlining — com callout de Insight na Seção 2 e reforço na Seção 11 (Deep Dive).
- **🟢 Achado adicional (fora da lista original de auditoria): `Error` do JMH descrito implicitamente como IC de 95%.** O valor real, documentado no próprio output verboso do JMH (`±(99.9%)`), é 99,9%. Corrigido na Seção 3, com a heurística prática de leitura (Error < 5%/> 10% do Score) mantida, mas explicitamente rotulada como guia operacional, não como definição estatística.
- **🟢 Callouts sem padronização e sem o formato consolidado do curso.** Introduzidos `Armadilha`, `Insight`, `Fonte primária`, `Específico de versão` e `Checkpoint`, todos em negrito sem prefixo de emoji, no padrão dos módulos 1.1.1–1.1.3 e 2.1.2.
- **🟢 Adicionados objetivos de aprendizagem mensuráveis** (bloco após o cabeçalho) **e três checkpoints intermediários com resposta**, distribuídos nas Seções 2, 4 e 6, em vez de verificação apenas ao final do módulo.
