# Módulo 1.6.3 — JMH: Microbenchmarks Corretos na JVM

> **Pré-requisitos:** [Módulo 1.1.2 (Estatística para Performance)](modulo-1.1.2-estatistica-para-performance.md), [Módulo 1.4.1 (JIT Compilation)](modulo-1.4.1-jit-compilation.md), [Módulo 1.4.2 (Inlining e Escape Analysis)](modulo-1.4.2-inlining-escape-analysis.md), [Módulo 1.6.1 (JFR e async-profiler)](modulo-1.6.1-jfr-async-profiler-intro.md), [Módulo 1.6.2 (Flame Graphs)](modulo-1.6.2-flame-graphs.md)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS · JMH 1.37+ · Linux x86-64

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Os dois módulos anteriores responderam **onde** o tempo é gasto. A resposta veio por amostragem, e amostragem tem resolução limitada: um flame graph diz com segurança que um callsite ocupa cerca de 45% do tempo, mas não distingue 45% de 43%. Isso basta para escolher o alvo. Não basta para decidir se a sua otimização funcionou.

É aqui que quase todo mundo comete o mesmo erro: escreve um laço com dois `System.currentTimeMillis()` em volta.

```java
// Parece correto. Está estruturalmente quebrado.
long start = System.currentTimeMillis();
for (int i = 0; i < 1_000_000; i++) {
    result = compute(i);
}
System.out.println("Tempo: " + (System.currentTimeMillis() - start) + "ms");
```

Cinco defeitos independentes, cada um suficiente para invalidar o número:

1. **Dead code elimination.** `result` não é observado depois do laço. O C2 prova que o valor não afeta saída nenhuma e remove a computação — às vezes o laço inteiro.
2. **Constant folding.** Se `compute` for pura e o argumento for constante do ponto de vista do compilador, o resultado é calculado em tempo de compilação.
3. **Sem warm-up.** As primeiras milhares de execuções rodam no interpretador. A média mistura interpretador, C1 e C2 em proporções que dependem do tamanho do laço.
4. **Resolução do relógio.** `currentTimeMillis` tem granularidade de milissegundos (pior ainda no Windows). Para operações de nanossegundos, o instrumento é mais grosso que a coisa medida.
5. **Recompilação durante a medição.** Deoptimização e recompilação acontecem *dentro* da janela cronometrada, e o custo delas entra no resultado.

Repare no que os cinco têm em comum: **nenhum deles produz erro**. O programa compila, roda, imprime um número plausível, e o número está errado. Um benchmark quebrado não falha — ele mente com confiança.

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Uma equipe substitui a biblioteca de serialização e mede a mudança com um laço cronometrado. O resultado indica ganho de uma ordem de grandeza, o PR é aprovado com entusiasmo, e o p99 em produção não se move. O reteste com JMH mostra ganho de alguns por cento. A diferença não estava na biblioteca: o benchmark antigo descartava o resultado da serialização, e o C2 eliminava boa parte do trabalho. O número de "uma ordem de grandeza" era, em boa medida, a medida de um laço vazio.

O JMH (Java Microbenchmark Harness), do próprio OpenJDK, existe porque medir código na JVM exige lutar contra um compilador que foi projetado justamente para eliminar trabalho cujo resultado ninguém observa — e um benchmark é, por construção, código cujo resultado ninguém observa.

### Por que isso importa

| Uso | O que o JMH permite afirmar |
|---|---|
| Validar uma otimização | "A mudança reduziu 18% ± 2%" em vez de "ficou mais rápido" |
| Escolher entre alternativas | Comparação com intervalo de confiança, não com impressão |
| Detectar regressão em CI | Bloquear o merge com evidência quantificada |
| Guiar design | Medir o custo real de uma abstração antes de adotá-la em escala |

### Impacto real em produção

**Tabela 1.6.3-1 — O que muda com e sem medição correta**

| Situação | Sem harness | Com JMH |
|---|---|---|
| "Otimizamos a serialização" | ganho aparente enorme, possivelmente DCE | ganho real com IC, expectativa calibrada |
| Comparação de estruturas | a ordem dos métodos altera o resultado | resultado reproduzível entre execuções |
| PR com regressão | testes unitários passam, ninguém vê | gate no CI barra com número |
| Decisão de arquitetura | "dizem que X é mais rápido" | custo medido no seu hardware e JDK |

### Sintomas de benchmark incorreto

- Resultados variam por múltiplos entre execuções idênticas.
- Números impossíveis: operação com trabalho real medindo frações de nanossegundo.
- A ordem de declaração dos métodos altera os resultados.
- O resultado muda drasticamente ao acrescentar uma linha que apenas *usa* o valor computado.
- Dev e CI discordam por muito mais do que a diferença de hardware explicaria.

---

## 2. Fundamentos Conceituais

### O modelo mental: amostrar × medir

Este módulo e os dois anteriores usam instrumentos que respondem perguntas diferentes, e confundi-las é a origem de metade dos erros de método.

**Tabela 1.6.3-2 — Profiling × benchmarking**

| | Profiling (1.6.1, 1.6.2) | Benchmarking (este módulo) |
|---|---|---|
| Pergunta | onde o tempo é gasto no sistema real | quanto custa **esta** operação isolada |
| Método | amostragem estatística durante execução real | execução repetida e cronometrada de um trecho |
| Entrada | a aplicação, sob carga real | um trecho extraído do contexto |
| Resolução | ordem de grandeza de um frame | fração de nanossegundo, com IC |
| Validade externa | **alta** — é o sistema de verdade | **baixa** — é o trecho fora do sistema |
| Falha típica | escolher o relógio errado | medir outra coisa sem perceber |

A assimetria da última linha é o ponto. O profiler tem validade externa alta e resolução baixa; o microbenchmark tem o inverso. **Um resultado de JMH é uma medida precisa de algo que talvez não seja o seu sistema** — o método inlina diferente quando está sozinho, o cache do processador está quente de um jeito que nunca estaria em produção, e a distribuição dos dados de entrada é a que você escolheu.

> **Insight:** por isso a sequência correta é sempre profiler → Amdahl → JMH, nunca JMH primeiro. O profiler diz onde vale mexer; Amdahl diz quanto o ganho vale; o JMH mede o ganho com precisão. Começar pelo JMH produz otimizações precisamente medidas de código que não importa.

### Definições

**JMH.** Harness do OpenJDK para medição de trechos curtos. Um *annotation processor* gera, em tempo de compilação, o código de medição que cerca o seu método — os laços, o cronômetro, o consumo dos resultados e a coordenação entre threads.

**Dead code elimination (DCE).** Remoção, pelo compilador, de código cujo resultado não é observável. Coberta em [1.4.2](modulo-1.4.2-inlining-escape-analysis.md).

**Constant folding.** Substituição de uma expressão por seu resultado quando os operandos são constantes para o compilador. Um campo `static final` de tipo primitivo é constante; um campo de instância não-final, não.

**Blackhole.** Objeto do JMH que consome um valor de forma que o compilador não consiga provar que ele é descartável — o mecanismo que impede DCE sem introduzir custo relevante.

**Fork.** Execução em uma JVM nova. O JMH forka **por benchmark**: cada método `@Benchmark` roda em sua própria JVM (ou várias, com `@Fork(n)`), começando com perfil de JIT vazio.

**Warm-up.** Fase executada mas **não medida**, cujo objetivo é levar o código ao regime permanente de compilação antes de a medição começar.

**Steady state.** Estado em que a compilação convergiu e as medidas param de derivar. Não é o mesmo que "compilado em C2": deoptimização e recompilação podem tirar o código desse estado no meio da medição.

**`@State`.** Classe que carrega os dados do benchmark, construída fora da janela cronometrada e passada ao método medido — evita que o custo de montar a entrada entre no resultado.

### Terminologia

**Tabela 1.6.3-3 — Termos da saída do JMH**

| Termo | Significado |
|---|---|
| Iteration | uma janela de medição (por padrão, um tempo fixo, não uma contagem) |
| `Cnt` | número de iterations agregadas, somando todos os forks |
| `Score` | valor central da métrica |
| `Error` | **semi-largura do intervalo de confiança de 99,9%** — não é desvio padrão |
| `Units` | `ops/s` (Throughput), `ns/op` ou `µs/op` (AverageTime), percentis (SampleTime) |
| `gc.alloc.rate.norm` | bytes alocados **por operação**, do profiler `gc` |
| `·compiler.time.profiled` | tempo de compilação durante a medição, do profiler `comp` |

### Modos de benchmark

**Tabela 1.6.3-4 — Modos e quando usar**

| Modo | Saída | Melhor para | Cuidado |
|---|---|---|---|
| `Throughput` | ops/s | comparar taxa, operações muito rápidas | esconde a cauda |
| `AverageTime` | tempo/op | latência típica de uma operação | é média — esconde a cauda |
| `SampleTime` | p50/p90/p99/p99.9/máx | **distribuição e cauda** | overhead do relógio entra na amostra |
| `SingleShotTime` | tempo de uma execução | cold start, inicialização, primeira chamada | sem warm-up, alta variância |
| `All` | todos | exploração inicial | demorado |

> **Armadilha:** `Throughput` e `AverageTime` reportam um valor central e **não dizem nada sobre a cauda**. Se a pergunta envolve p99 — e no [Módulo 1.1.2](modulo-1.1.2-estatistica-para-performance.md) ela quase sempre envolve —, o modo é `SampleTime`. Otimizar a média e regredir a cauda é um resultado possível, e os dois primeiros modos não conseguem mostrar isso.

### Níveis de `@Setup` / `@TearDown`

**Tabela 1.6.3-5 — Escopo de preparação**

| Level | Executa | Uso adequado | Risco |
|---|---|---|---|
| `Trial` | uma vez por fork | montar estruturas caras, carregar dados | estado acumula ao longo da medição |
| `Iteration` | a cada iteration | reset entre janelas | não isola invocações individuais |
| `Invocation` | antes de **cada** chamada | último recurso | **o custo do setup entra na medida** |

> **Armadilha:** `Level.Invocation` é a anotação mais perigosa do JMH. O tempo do setup não é subtraído, e ele quebra o pipeline do processador entre invocações. A própria documentação do JMH desaconselha seu uso salvo quando a operação medida dura muito mais que o setup. Para benchmarks de nanossegundos ele é sempre errado.

---

## 3. Base Teórica

### O que o `Error` do JMH significa

O JMH executa `N` iterations (somadas entre forks), calcula a média e reporta:

```
Error = t(1 − α/2, N−1) × s / √N     com α = 0,001  →  IC de 99,9%

Exemplo com N = 10 iterations:
  Tempos (µs): 42,1  41,8  42,5  42,0  43,1  41,9  42,3  42,7  41,6  42,4
  média = 42,24 µs      desvio padrão s = 0,43 µs
  t(0,9995; 9) ≈ 4,781
  Error = 4,781 × 0,43 / √10 = 0,65 µs

Saída: 42,240 ± 0,650 µs/op   →  1,5% do valor central — utilizável
```

**Regra operacional:** `Error` acima de ~5% do `Score` significa que o benchmark não está pronto para sustentar comparações. Antes de aumentar iterations por reflexo, investigue a causa — variância alta quase sempre tem explicação, e a explicação costuma ser mais interessante que o benchmark:

| Sintoma | Causa provável | Como confirmar |
|---|---|---|
| primeiras iterations muito diferentes das últimas | warm-up insuficiente | `-prof comp` |
| uma iteration isolada muito acima | pausa de GC | `-prof gc`, `-prof pauses` |
| variância alta e uniforme | ruído da máquina, escalonamento, turbo/thermal | rodar isolado, fixar frequência |
| forks discordam entre si | perfil de JIT diferente por fork | aumentar `@Fork` e comparar |

> **Armadilha:** o `Error` não é desvio padrão nem erro padrão — é a semi-largura do IC de 99,9%. Material que trata esse número como "±1σ" subestima a incerteza por um fator de ~4,8 com 10 iterations.

### Comparar dois benchmarks: o erro que quase todo mundo comete

```
A: 42,0 ± 1,0 µs/op        B: 44,0 ± 1,0 µs/op
Os intervalos NÃO se sobrepõem  →  a diferença É significativa.

A: 42,0 ± 5,0 µs/op        B: 44,0 ± 5,0 µs/op
Os intervalos se sobrepõem  →  NADA foi demonstrado, em nenhuma direção.
```

A assimetria entre esses dois casos é o ponto, e ela é ignorada com frequência:

> **Armadilha:** intervalos **não sobrepostos** implicam diferença significativa. Intervalos **sobrepostos não implicam ausência de diferença** — é perfeitamente possível que dois intervalos se sobreponham e a diferença ainda seja estatisticamente significativa, porque o teste correto opera sobre a distribuição da *diferença*, não sobre a interseção dos dois intervalos. A leitura correta de intervalos sobrepostos é **"este experimento não decide"**, e a resposta é mais dados (mais forks, mais iterations) ou um teste formal sobre as amostras pareadas.

Na prática, para decisões de engenharia: sobreposição significa que você ainda não sabe, e tratar "não sei" como "são iguais" é como um gate de CI aprova silenciosamente uma regressão real.

### Significância estatística não é relevância prática

```
A = 42,0 µs/op   B = 44,0 µs/op   diferença = 2,0 µs (4,8%), estatisticamente sólida

Em hot path executado 10⁶ vezes por segundo:  2 µs × 10⁶ = 2 s/s  → decisivo
Em caminho executado 1× por request de 500 ms: 2 µs / 500 ms ≈ 0,0004% → irrelevante
```

A ponte entre a bancada e o sistema é a Lei de Amdahl, com `p` medido pelo profiler ([Módulo 1.6.2, §3](modulo-1.6.2-flame-graphs.md)) e o speedup do trecho medido aqui:

```
Redução de tempo no sistema = 1 − 1/Speedup,   Speedup = 1 / (1 − p + p/s)

p = 0,30 (frame ocupa 30% no flame graph),  s = 1,5 (JMH mediu 1,5× no trecho)
Speedup = 1/(0,70 + 0,20) = 1,11×  →  10% de redução no sistema
```

> **Insight:** o JMH fornece `s`; só o profiler fornece `p`. Um benchmark isolado, por mais preciso que seja, é incapaz de dizer se a otimização importa — ele mede o numerador de uma fração cujo denominador está em outro lugar.

### Tiered compilation: o que o warm-up precisa alcançar

O HotSpot compila em camadas, e a ordem dos níveis não é a que a numeração sugere:

**Tabela 1.6.3-6 — Níveis de compilação do HotSpot**

| Nível | Compilador | Profiling | Papel |
|---|---|---|---|
| 0 | interpretador | contadores | ponto de partida |
| 1 | C1 | **nenhum** | **terminal** — método trivial, não vale profilar |
| 2 | C1 | limitado (contadores) | desvio quando a fila do C2 está longa |
| 3 | C1 | **completo** (contadores + tipo) | caminho normal antes do C2; código mais lento que o nível 1 |
| 4 | C2 | usa o perfil do nível 3 | regime permanente |

```mermaid
flowchart LR
    L0["Nível 0<br/>interpretador"] --> L3["Nível 3<br/>C1 + profiling completo"]
    L3 --> L4["Nível 4<br/>C2"]
    L3 -.->|"método trivial"| L1["Nível 1<br/>C1 sem profiling<br/>(terminal)"]
    L0 -.->|"fila do C2 longa"| L2["Nível 2<br/>C1 + profiling limitado"]
    L2 -.-> L3
    L4 -.->|"uncommon trap"| L0
```

O caminho normal é **0 → 3 → 4**. O nível 3 é intencionalmente mais lento que o nível 1: ele carrega a instrumentação que produz o perfil de tipos de que o C2 depende. Um benchmark medido no nível 3 mede o custo do profiling, não o do código.

**Thresholds no baseline** (conferidos em `compiler_globals.hpp`, tag `jdk-25+36`):

| Flag | Default |
|---|---|
| `Tier3InvocationThreshold` | 200 |
| `Tier3MinInvocationThreshold` | 100 |
| `Tier3CompileThreshold` | 2000 |
| `Tier4InvocationThreshold` | 5000 |
| `Tier4MinInvocationThreshold` | 600 |
| `Tier4CompileThreshold` | 15000 |

```bash
java -XX:+PrintFlagsFinal -version | grep -E 'Tier[34].*Threshold'
```

> **Armadilha:** esses números não são contadores simples de "chamou N vezes, compilou". O gatilho combina invocações e *backedges* e é **escalado pelo comprimento da fila de compilação** — sob carga, a JVM exige mais execuções antes de promover. Por isso a promoção não é determinística entre execuções, e por isso "chamei 20.000 vezes, logo está em C2" é uma inferência inválida.

**A consequência para o warm-up** é que a duração correta não se calcula — se verifica:

```bash
# -prof comp reporta o tempo gasto compilando durante warm-up e durante a medição.
java -jar target/benchmarks.jar -prof comp MeuBenchmark
# Tempo de compilação relevante DURANTE a medição = o warm-up não terminou,
# ou o código está sendo deoptimizado e recompilado dentro da janela medida.
```

> **Insight:** atingir o nível 4 não é o fim do warm-up. Uma *uncommon trap* joga o método de volta ao interpretador para recompilar com o perfil corrigido, e isso pode acontecer no meio da medição — tipicamente quando o benchmark exercita, tarde, um caminho que o perfil inicial não viu. É o que produz a iteration isolada muito mais lenta, frequentemente confundida com pausa de GC. `-prof comp` distingue as duas.

### Resolução e custo do relógio

`System.nanoTime()` tem nome enganoso: a unidade é o nanossegundo, a **resolução efetiva** não. Em Linux x86-64 a chamada é servida pelo vDSO e custa dezenas de nanossegundos, com granularidade da mesma ordem.

Daí decorrem duas regras estruturais do JMH:

1. **O tempo é medido em volta de um laço**, não de uma invocação. O harness executa o método repetidamente por uma janela de tempo e divide — só assim o custo do relógio se dilui.
2. **O modo `SampleTime` é a exceção**, porque ali é preciso cronometrar invocações individuais para montar a distribuição. Por isso o `SampleTime` amostra apenas parte das invocações, e por isso operações de poucos nanossegundos têm sua distribuição distorcida pelo próprio relógio.

> **Armadilha:** para operações abaixo de ~10 ns, nenhum modo mede uma invocação isolada com fidelidade. O instrumento correto é `@OperationsPerInvocation` sobre um laço interno (§11), aceitando que o que se mede é o custo **amortizado**, que não é a mesma coisa que a latência de uma chamada.

---

## 4. Funcionamento na JVM

### O que o annotation processor gera

O `jmh-generator-annprocess` gera, em tempo de compilação, uma classe por benchmark:

```java
// Forma simplificada do stub gerado (modo AverageTime):
public void meuMetodo_avgt_jmhStub(InfraControl control, RawResults results,
                                   MeuBenchmark_jmhState state, Blackhole blackhole) {
    long operations = 0;
    long realTime = 0;
    result_ = 0;
    long startTime = System.nanoTime();
    do {
        blackhole.consume(state.meuMetodo());   // ← seu método
        operations++;
    } while (!control.isDone);                  // término por TEMPO, não por contagem
    results.startTime = startTime;
    results.stopTime  = System.nanoTime();
    results.operations = operations;
}
```

Quatro propriedades do código gerado importam para a leitura do resultado:

- O laço termina por **tempo**, não por contagem — é o que permite ao JMH dar janelas de duração previsível independentemente da velocidade do método.
- Todo valor retornado passa por um `Blackhole`.
- O `@State` é acessado através de um objeto, não de campos estáticos — o que impede constant folding de campos não-finais.
- O laço é minimalista **de propósito**: qualquer coisa a mais nele seria medida junto.

> **Armadilha:** o JMH **não subtrai** nenhum baseline do seu resultado. Existe a crença difundida de que ele mede o overhead do harness e o desconta automaticamente — não mede e não desconta, e as amostras oficiais (`JMHSample_11_Loops`, `JMHSample_34_SafeLooping`) existem justamente para mostrar por que subtrair baseline é inválido: o custo do harness não é aditivo e independente, ele interage com o inlining e com o pipeline do processador. O valor de rodar um método vazio como referência é **diagnóstico** — se ele não medir alguns poucos nanossegundos, o problema está no ambiente —, nunca aritmético.

### Blackhole: dois mecanismos, e o do baseline é o segundo

**Blackhole de biblioteca** (o clássico, usado quando o outro não está disponível). Os campos **não são voláteis** — volatile custaria muito mais que o próprio consumo. O truque é um desvio construído para que o compilador não consiga provar que o valor é descartável, cujo caminho caro quase nunca é tomado:

```java
// Forma da ideia, não o código real:
public void consume(int value) {
    if (value == this.i1 & value == this.i2) {   // condição praticamente nunca verdadeira
        this.i1 = value;                          // ...mas o JIT não consegue provar isso
    }
}
```

**Compiler blackhole** (o do baseline). Desde o JMH 1.34, em JDK 17+, o harness detecta suporte da JVM e passa a usar um *intrinsic* dedicado (`-XX:CompileCommand=blackhole,...`): o compilador reconhece a chamada, mantém o valor vivo e **não gera código nenhum** para consumi-lo. O custo cai praticamente a zero e o efeito colateral sobre o código vizinho some.

O JMH informa qual dos dois está em uso, logo no início da saída:

```
# Blackhole mode: compiler (auto-detected, use -Djmh.blackhole.mode to override)
```

> **Insight:** vale ler essa linha antes de qualquer resultado. Se aparecer `full blackhole` em vez de `compiler`, você está pagando alguns nanossegundos por `consume()` — irrelevante para um método de microssegundos, dominante para um de 2 ns. Material anterior a 2022 descreve apenas o mecanismo antigo, e as conclusões sobre "overhead do Blackhole" que ele tira não valem no baseline.

### As quatro otimizações contra as quais o harness trabalha

**1. Dead code elimination.**
```java
@Benchmark
public void quebrado() { Math.sqrt(valor); }    // resultado descartado → some

@Benchmark
public double correto() { return Math.sqrt(valor); }   // JMH consome o retorno
```

**2. Constant folding.**
```java
@State(Scope.Benchmark)
public class S {
    static final double CONST = 4.0;  // constante para o JIT → dobrada
    double campo = 4.0;               // campo de instância não-final → recalculado
}
```
O que torna um valor "constante" para o C2 não é o literal no código-fonte, e sim a impossibilidade de ele mudar: `static final` primitivo é constante; campo de instância acessado por referência, não.

**3. Loop unrolling.** Um laço dentro do `@Benchmark` é candidato a *unrolling* e a vetorização, e nesse caso o custo por elemento medido não é o custo de uma execução isolada. Isso não é um defeito a corrigir — é o comportamento real do JIT — mas precisa ser declarado ao interpretar o número.

**4. Inlining.** O C2 inlina o método medido dentro do stub gerado. Isso é desejável (é o que acontece em produção), mas significa que **um método medido isoladamente pode ser inlinado de forma diferente de quando está no sistema**, com contexto de tipos diferente. É a principal fonte de divergência entre o ganho medido na bancada e o observado em produção — e é por isso que a §11 trata `@CompilerControl` como instrumento de investigação, não de "correção".

### Fork: por que cada benchmark começa do zero

```mermaid
flowchart TD
    subgraph f0["@Fork(0) — nunca use"]
        A0["JVM do runner"] --> B0["benchmark A"] --> C0["benchmark B"] --> D0["benchmark C"]
        D0 --> E0["perfil de tipos de A e B<br/>contamina a compilação de C"]
    end
    subgraph f3["@Fork(3) — cada benchmark, suas próprias JVMs"]
        A3["benchmark A: JVM 1, JVM 2, JVM 3"]
        B3["benchmark B: JVM 4, JVM 5, JVM 6"]
        C3["benchmark C: JVM 7, JVM 8, JVM 9"]
    end
```

O JMH forka **por benchmark**, não por suíte: cada método `@Benchmark` recebe suas próprias JVMs, e o `Cnt` da saída agrega as iterations de todas elas.

O que se contamina sem fork é concreto, não abstrato: o perfil de tipos de um callsite. Se o benchmark A exercita `List` apenas com `ArrayList`, o callsite fica monomórfico e é inlinado. Se em seguida o benchmark B usa `LinkedList` no mesmo caminho de código, o callsite vira bimórfico, o C2 deoptimiza e recompila — e B paga um custo que só existe porque A rodou antes. Inverter a ordem inverte o resultado.

> **Insight:** múltiplos forks servem a um segundo propósito, além de isolar. Variação **entre** forks captura uma fonte de incerteza que iterations dentro de um fork não capturam: a própria não-determinação da compilação. Dois forks do mesmo código podem convergir para decisões de inlining diferentes. Com `@Fork(1)` você mede um desses caminhos e reporta um IC estreito que subestima a incerteza real.

---

## 5. Ferramentas e Instrumentação

### Projeto

```xml
<properties>
    <jmh.version>1.37</jmh.version>
    <maven.compiler.release>25</maven.compiler.release>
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

<build><plugins>
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.5.1</version>
        <executions><execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
                <finalName>benchmarks</finalName>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>org.openjdk.jmh.Main</mainClass>
                    </transformer>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                </transformers>
            </configuration>
        </execution></executions>
    </plugin>
</plugins></build>
```

> **Armadilha:** o `ServicesResourceTransformer` não é opcional. Sem ele, o shade jar perde os arquivos `META-INF/services` e o JMH não encontra os benchmarks gerados nem os profilers — o sintoma é "No matching benchmarks", com o código correto.

### Anotações

```java
@BenchmarkMode(Mode.AverageTime)             // ver Tabela 1.6.3-4
@OutputTimeUnit(TimeUnit.NANOSECONDS)        // unidade da saída
@Warmup(iterations = 5, time = 2)            // time sem timeUnit = segundos
@Measurement(iterations = 10, time = 2)
@Fork(value = 3, jvmArgs = {"-Xms1g", "-Xmx1g", "-XX:+UseG1GC"})
@State(Scope.Benchmark)                      // Thread | Benchmark | Group
public class MeuBenchmark {

    @Param({"10", "1000", "100000"})         // executa uma vez por valor
    int size;

    List<Integer> dados;

    @Setup(Level.Trial)
    public void setup() {
        dados = IntStream.range(0, size).boxed().collect(Collectors.toList());
    }

    @Benchmark
    public long soma() {                     // retornar já previne DCE
        long s = 0;
        for (int x : dados) s += x;
        return s;
    }
}
```

Sobre `jvmArgs`: fixar `-Xms` igual a `-Xmx` e declarar o coletor não é detalhe. Heap crescendo durante a medição é uma fonte de variância que se manifesta como iterations discrepantes, e o coletor default pode diferir entre a sua máquina e o CI.

> **Armadilha:** `@State(Scope.Benchmark)` compartilha **uma** instância entre todas as threads. Com `@Threads(n) > 1` e estado mutável, você acaba medindo contenção sobre o próprio estado do benchmark. Para estado por thread, `Scope.Thread`; o compartilhamento deve ser uma escolha explícita, não um default herdado.

### Execução

```bash
mvn -q clean package
java -jar target/benchmarks.jar -l                 # listar benchmarks
java -jar target/benchmarks.jar MeuBenchmark       # filtro por regex
java -jar target/benchmarks.jar ".*serialize.*"

# Sobrescrever anotações pela linha de comando:
java -jar target/benchmarks.jar \
     -wi 5 -w 2s \      # warm-up: iterations e tempo
     -i 10  -r 2s \     # medição: iterations e tempo
     -f 3 \             # forks
     -t 4 \             # threads
     -jvmArgs "-Xms1g -Xmx1g" \
     MeuBenchmark

# Saída estruturada para CI:
java -jar target/benchmarks.jar -rf json -rff resultados.json MeuBenchmark
```

### Profilers embutidos

Todos abaixo existem no JMH 1.37 (`org.openjdk.jmh.profile`), e os três primeiros deveriam ser rotina:

**Tabela 1.6.3-7 — Profilers do JMH**

| `-prof` | O que entrega | Quando é indispensável |
|---|---|---|
| `gc` | `gc.alloc.rate.norm` (**bytes/op**), contagem e tempo de GC | **sempre** — é a métrica mais estável do JMH |
| `comp` | tempo de compilação em warm-up e em medição | verificar se o warm-up terminou |
| `safepoints` | quantidade e duração de safepoints na janela | variância inexplicada |
| `pauses` | pausas detectadas acima de um limiar | idem |
| `cl` | atividade de class loading | benchmarks que carregam classes durante a medição |
| `stack` | amostragem simples de stack | primeira aproximação de onde o tempo vai |
| `jfr` | grava um `.jfr` por fork | correlacionar com tudo do [Módulo 1.6.1](modulo-1.6.1-jfr-async-profiler-intro.md) |
| `async` | integra o async-profiler (exige a lib nativa) | flame graph por benchmark |
| `perfnorm` | contadores de hardware **por operação** (Linux) | ciclos/op, instruções/op, cache-misses/op |
| `perfasm` | assembly anotado com ciclos (Linux + hsdis) | quando o "porquê" está no código gerado |
| `perfc2c` | contenção de cache line entre núcleos (Linux) | false sharing ([Módulo 1.7.2](modulo-1.7.2-hardware-awareness.md)) |

```bash
java -jar target/benchmarks.jar -prof gc MeuBenchmark
java -jar target/benchmarks.jar -prof comp MeuBenchmark
java -jar target/benchmarks.jar -prof perfnorm MeuBenchmark          # requer perf
java -jar target/benchmarks.jar -prof jfr MeuBenchmark
java -jar target/benchmarks.jar \
     -prof "async:libPath=/opt/async-profiler/lib/libasyncProfiler.so;output=flamegraph;dir=/tmp/flames" \
     MeuBenchmark
```

> **Insight:** `gc.alloc.rate.norm` é o número mais confiável que o JMH produz. Tempo varia com frequência de clock, vizinhos na máquina e temperatura; **bytes por operação é determinístico** — dado o mesmo código e as mesmas entradas, é o mesmo valor em qualquer hardware. Para um gate de CI, é uma métrica muito melhor que latência: não gera falso positivo por ruído de máquina, e alocação é justamente o que muda quando alguém introduz uma regressão sem perceber.

`perfnorm` e `perfasm` exigem `perf` e `kernel.perf_event_paranoid` permissivo; `perfasm` exige ainda a biblioteca `hsdis` disponível para a JVM. As mesmas condições do [Módulo 1.6.1, §5](modulo-1.6.1-jfr-async-profiler-intro.md).

---

## 6. Metodologia Prática

### Do alvo ao número confiável

```mermaid
flowchart TD
    A["0. O profiler já apontou o alvo?<br/>(1.6.2) e Amdahl já disse que vale?"] -->|não| Z["volte ao profiler —<br/>JMH primeiro mede o irrelevante com precisão"]
    A -->|sim| B["1. ISOLAR<br/>o que entra na janela medida e o que vai para @Setup"]
    B --> C["2. ESCREVER<br/>@State, retorno ou Blackhole, @Param"]
    C --> D["3. SANIDADE<br/>método vazio ≈ poucos ns?<br/>dobrar o trabalho dobra o tempo?"]
    D -->|falhou| C
    D --> E["4. ESTABILIDADE<br/>Error < 5%? -prof comp limpo na medição?"]
    E -->|falhou| F["diagnosticar a variância<br/>(warm-up, GC, safepoints, máquina)"]
    F --> E
    E --> G["5. INTERPRETAR<br/>ICs decidem? -prof gc? efeito × p de Amdahl"]
    G --> H["6. VALIDAR NO SISTEMA<br/>o ganho previsto apareceu no p99 real?"]
```

O passo 6 é o que separa medição de teatro. Um ganho de bancada que não aparece no sistema é informação valiosa: significa que `p` estava errado, que o inlining difere entre bancada e produção, ou que a distribuição de entradas do benchmark não é a de produção. Nos três casos, o aprendizado está na divergência.

### Os dois testes de sanidade que não podem ser pulados

```java
// 1. Referência: um método sem trabalho deve custar poucos nanossegundos.
//    NÃO para subtrair do resultado — para detectar ambiente doente.
@Benchmark
public void referencia() { }

// 2. Teste de proporcionalidade: dobrar o trabalho deve ~dobrar o tempo.
//    Se não dobrar, há DCE, folding ou cache em algum lugar.
@Benchmark public double umaVez()  { return Math.sqrt(x); }
@Benchmark public double duasVezes() { return Math.sqrt(x) + Math.sqrt(x + 1); }
```

O segundo teste é o mais poderoso do módulo, porque detecta o modo de falha silenciosa. Um benchmark com DCE parcial parece perfeitamente saudável — resultado plausível, IC estreito, reprodutível — e o teste de proporcionalidade é o único sinal barato de que algo está sendo eliminado.

### Matriz de decisão de modo

| A pergunta é… | Modo | Complemento obrigatório |
|---|---|---|
| "quantas operações por segundo?" | `Throughput` | `-prof gc` |
| "quanto custa uma operação?" | `AverageTime` | `-prof gc` |
| "qual o p99?" | `SampleTime` | `-prof gc`, `-prof pauses` |
| "quanto custa a primeira vez?" | `SingleShotTime` | `@Warmup(iterations = 0)`, muitos forks |
| "não sei ainda" | `All` | rodar uma vez, escolher, refazer |

---

## 7. Hands-on / Laboratório

### Ambiente

| Item | Valor |
|---|---|
| SO / arquitetura | Linux x86-64 (glibc) |
| JDK | OpenJDK 25 (Temurin) — registre `java -version` no relatório |
| JMH | 1.37+ |
| Build | Maven 3.9+ |
| Recursos mínimos | 4 cores **dedicados**, 4 GB RAM |
| Tempo esperado | ~40 min de execução + análise |
| Condições | máquina sem outra carga; idealmente sem turbo variável |

```dockerfile
FROM eclipse-temurin:25-jdk
RUN apt-get update && apt-get install -y --no-install-recommends maven linux-perf \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /lab
# Execute com --cpus=4 e, para -prof perfnorm/perfasm,
# --security-opt seccomp=unconfined --cap-add SYS_ADMIN
```

### O objetivo: fechar o ciclo dos três módulos

O laboratório mede, **com precisão**, os mesmos quatro gargalos que o [Módulo 1.6.2, §7](modulo-1.6.2-flame-graphs.md) localizou por amostragem. O produto final não é uma tabela de números — é a **comparação entre as duas leituras**: onde o flame graph e o JMH concordam, onde discordam, e por quê.

### Benchmark 1 — os quatro gargalos

```java
// src/main/java/lab/BottleneckBenchmark.java
package lab;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.openjdk.jmh.annotations.*;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import java.util.*;
import java.util.concurrent.TimeUnit;
import java.util.regex.Pattern;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 2)
@Fork(value = 3, jvmArgs = {"-Xms1g", "-Xmx1g"})
@State(Scope.Benchmark)
public class BottleneckBenchmark {

    private static final ObjectMapper MAPPER_COMPARTILHADO = new ObjectMapper();
    private static final Logger LOG = LoggerFactory.getLogger(BottleneckBenchmark.class);
    private static final Pattern SKU_COMPILADO = Pattern.compile("^[A-Z]{3}-[0-9]{4}$");

    @Param({"20", "200"})
    int itens;

    Map<String, Object> pedido;
    List<String> skus;

    @Setup(Level.Trial)
    public void setup() {
        Random rng = new Random(42);
        skus = new ArrayList<>(itens);
        for (int i = 0; i < itens; i++) skus.add(String.format("SKU-%04d", rng.nextInt(10_000)));
        pedido = new HashMap<>();
        pedido.put("id", 1);
        pedido.put("items", skus);
        pedido.put("total", 99.99);
    }

    // ── 1. ObjectMapper por chamada × instância compartilhada ──────────
    @Benchmark public String mapperPorChamada() throws Exception {
        return new ObjectMapper().writeValueAsString(pedido);
    }
    @Benchmark public String mapperCompartilhado() throws Exception {
        return MAPPER_COMPARTILHADO.writeValueAsString(pedido);
    }

    // ── 2. Mensagem de log construída antes da chamada × parametrizada ─
    //     O nível de debug está DESLIGADO no logback.xml do lab.
    @Benchmark public void logConcatenado() {
        for (String sku : skus) LOG.debug("processando " + sku + " do pedido " + pedido);
    }
    @Benchmark public void logParametrizado() {
        for (String sku : skus) LOG.debug("processando {} do pedido {}", sku, pedido);
    }
    @Benchmark public void loggerResolvidoPorChamada() {
        for (String sku : skus) {
            LoggerFactory.getLogger(BottleneckBenchmark.class)
                         .debug("processando {} do pedido {}", sku, pedido);
        }
    }

    // ── 3. Pattern compilada por chamada × constante ───────────────────
    @Benchmark public int patternPorChamada() {
        int ok = 0;
        for (String sku : skus) if (Pattern.compile("^[A-Z]{3}-[0-9]{4}$").matcher(sku).matches()) ok++;
        return ok;
    }
    @Benchmark public int patternConstante() {
        int ok = 0;
        for (String sku : skus) if (SKU_COMPILADO.matcher(sku).matches()) ok++;
        return ok;
    }

    // ── 4. Acúmulo com '+' × StringBuilder pré-dimensionado ────────────
    @Benchmark public String concatAcumulativa() {
        String r = "";
        for (String sku : skus) r = r + sku + ";";
        return r;
    }
    @Benchmark public String builderPreDimensionado() {
        StringBuilder sb = new StringBuilder(skus.size() * 10);
        for (String sku : skus) sb.append(sku).append(';');
        return sb.toString();
    }
}
```

### Benchmark 2 — vendo os defeitos acontecerem

```java
// src/main/java/lab/CorrectnessBenchmark.java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(3)
@State(Scope.Benchmark)
public class CorrectnessBenchmark {

    static final double CONSTANTE = 4.0;   // static final primitivo: constante para o JIT
    double campo = 4.0;                    // campo de instância: não é constante

    @Benchmark public void referencia() { }                    // sanidade do ambiente

    @Benchmark public void dce() { Math.sqrt(campo); }         // resultado descartado
    @Benchmark public double folding() { return Math.sqrt(CONSTANTE); }

    @Benchmark public double correto() { return Math.sqrt(campo); }
    @Benchmark public void corretoBlackhole(Blackhole bh) { bh.consume(Math.sqrt(campo)); }

    // Teste de proporcionalidade: 'dobro' deve custar ~2× 'correto'.
    @Benchmark public double dobro() { return Math.sqrt(campo) + Math.sqrt(campo + 1); }
}
```

### Execução

```bash
mvn -q clean package

# Corretude primeiro: se este falhar, nada mais vale.
java -jar target/benchmarks.jar CorrectnessBenchmark -rf json -rff correctness.json

# Os quatro gargalos, com alocação e com verificação de warm-up:
java -jar target/benchmarks.jar BottleneckBenchmark -prof gc  -rf json -rff gargalos.json
java -jar target/benchmarks.jar BottleneckBenchmark -prof comp
```

### O que esperar

> **Medido:** o que segue é **ordem de grandeza esperada e relações entre medidas**, não medição realizada. As relações são estáveis entre ambientes; os valores absolutos não são. Execute e obtenha os seus.

**Em `CorrectnessBenchmark`:**

- `referencia` na ordem de um nanossegundo ou menos. Se der muito mais, o ambiente está comprometido e nenhum outro número do lab vale.
- `dce` e `folding` indistinguíveis de `referencia` — é assim que a eliminação se apresenta: como um método rápido, não como um erro.
- `correto` e `corretoBlackhole` próximos entre si e claramente acima dos anteriores; a diferença entre eles é o custo do `Blackhole` (perto de zero se a saída disser `Blackhole mode: compiler`).
- `dobro` na ordem do dobro de `correto`. **Se não for**, algo está sendo eliminado e você acabou de detectar isso com uma linha de código.

**Em `BottleneckBenchmark`:**

- `mapperPorChamada` deve dominar, com margem larga sobre `mapperCompartilhado`, e a diferença **cresce** com `itens=20` → `itens=200`? Não — ela é aproximadamente constante, porque o custo é de construção, não de tamanho. Confirmar isso é parte do exercício.
- `patternPorChamada` × `patternConstante`: a diferença cresce proporcionalmente a `itens`, porque a compilação da regex acontece por item.
- `logConcatenado` × `logParametrizado`: diferença grande em tempo **e**, sobretudo, em `gc.alloc.rate.norm`. Com o nível desligado, a versão parametrizada deve alocar perto de nada.
- `loggerResolvidoPorChamada` × `logParametrizado`: diferença **modesta**, e visível em tempo e não em alocação — porque `getLogger` faz lookup em cache, não constrói Logger.
- `concatAcumulativa` × `builderPreDimensionado`: a diferença cresce **mais rápido que linearmente** com `itens`, porque o acúmulo é quadrático em bytes copiados.

### Critério de sucesso

1. `CorrectnessBenchmark` reproduz os cinco comportamentos acima, incluindo o teste de proporcionalidade.
2. Você registrou, da saída, se o `Blackhole mode` é `compiler` ou `full`, e o que isso implica.
3. Para cada um dos quatro pares, `Error` abaixo de 5% do `Score`, e `-prof comp` sem tempo de compilação relevante na fase de medição.
4. Você determinou, **por sobreposição de intervalos**, quais pares têm diferença demonstrada e quais o experimento não decide.
5. Você reportou `gc.alloc.rate.norm` de cada par e identificou qual dos quatro gargalos é primariamente de alocação e qual é primariamente de CPU.
6. Você comparou `itens=20` com `itens=200` e classificou cada gargalo como custo **constante**, **linear** ou **quadrático** no tamanho da entrada.
7. **O item que fecha os três módulos:** você comparou este resultado com o flame graph do [Módulo 1.6.2](modulo-1.6.2-flame-graphs.md) e explicou as divergências. Elas existem e são esperadas — o benchmark isola cada gargalo, enquanto no lab anterior eles competiam entre si e com o resto da aplicação; e o inlining difere entre os dois contextos.
8. Para o gargalo com maior ganho medido, você aplicou Amdahl com o `p` do flame graph e previu a redução no sistema.

> **Armadilha:** nada aqui autoriza a afirmar "corrigir X deixa a aplicação N vezes mais rápida". O JMH mediu o trecho isolado. A afirmação sobre o sistema exige o `p` do profiler — e o passo 8 existe para tornar esse encadeamento explícito, porque pular direto do número da bancada para a promessa de produção é o erro mais comum de quem acabou de aprender JMH.

---

## 8. Casos Reais

### Caso 1 — o benchmark que provava o impossível

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Situação.** Uma equipe avalia trocar `HashMap` por uma estrutura ordenada e escreve um benchmark comparativo. O resultado indica a estrutura ordenada consistentemente mais rápida na busca — o que contradiz a complexidade das duas.

**O sinal de alerta.** Não foi o número em si: foi a descoberta de que **inverter a ordem de declaração dos métodos invertia o resultado**. Um benchmark cujo resultado depende da ordem não está medindo o código.

**Diagnóstico.** O benchmark rodava com `@Fork(0)`, tudo na mesma JVM. O primeiro método exercitava o callsite de comparação com um único tipo concreto, deixando-o monomórfico e inlinado; o segundo encontrava o callsite já poluído, com o C2 tendo deoptimizado e recompilado. A diferença medida era o custo dessa contaminação.

**Correção.** `@Fork(3)` e `@State` construído em `@Setup(Level.Trial)`. Com isolamento, a ordem esperada pela complexidade se restabeleceu.

**Lição metodológica.** Antes de aceitar um resultado surpreendente, tente quebrá-lo: inverta a ordem, mude o número de forks, rode em outra máquina. Um resultado que contradiz a teoria é quase sempre um defeito de medição — e quando não é, você tem algo publicável. Os dois desfechos justificam o teste; aceitar o número não justifica nenhum.

### Caso 2 — a regressão que os testes não podiam ver

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

**Situação.** Um PR de limpeza substitui um buffer reaproveitado por um buffer alocado a cada chamada, no caminho quente de serialização. Justificativa: "mais limpo, sem estado compartilhado".

**Por que os testes passaram.** Porque a mudança é **funcionalmente correta** — na verdade, mais correta: o buffer compartilhado tinha risco de concorrência. Nenhum teste unitário poderia reprovar isso.

**O que o gate de CI viu.** O benchmark do caminho de serialização acusou aumento em `gc.alloc.rate.norm` de exatamente o tamanho do buffer por operação, e um aumento de tempo bem menor, porém fora dos intervalos de confiança. O gate barrou pela **métrica de alocação**, não pela de tempo.

**A discussão que se seguiu.** A alocação em TLAB é barata, e por isso o custo direto era modesto. O problema estava adiante: naquela taxa de operações, o acréscimo por operação mudava a frequência de coletas young o suficiente para deslocar o p99 — um efeito que o benchmark **não** mede e que só o [Módulo 1.3.1](modulo-1.3.1-gc-foundations.md) explica.

**Desfecho.** Buffer por thread, resolvendo os dois problemas: sem estado compartilhado entre threads e sem alocação por operação.

**Lição metodológica.** Duas. **Primeira:** `gc.alloc.rate.norm` é o melhor sinal de regressão para um gate de CI, porque é determinístico — não gera falso positivo por ruído de máquina, ao contrário do tempo. **Segunda:** o benchmark detectou a causa, não o efeito. O impacto real era de GC, em outra escala de tempo e em outra thread. Um microbenchmark é um detector de mudança de custo, não um simulador do sistema — e confundir as duas coisas leva tanto a ignorar regressões reais quanto a bloquear mudanças inofensivas.

---

## 9. Anti-patterns

### 1 — `@Fork(0)`

```java
@Fork(0)   // tudo na JVM do runner
```

O perfil de tipos de um benchmark contamina a compilação do seguinte, e o resultado passa a depender da ordem. `@Fork(0)` tem exatamente um uso legítimo: rodar sob depurador. Para qualquer medição, `@Fork(2)` no mínimo — e com `@Fork(1)` você ainda perde a variância entre forks, que é uma fonte real de incerteza.

### 2 — Descartar o resultado

```java
// ❌ o valor não é observado → pode ser eliminado
@Benchmark public void quebrado() throws Exception {
    mapper.writeValueAsString(obj);
}

// ✅ retornar (o JMH consome) ou consumir explicitamente
@Benchmark public String correto() throws Exception {
    return mapper.writeValueAsString(obj);
}
@Benchmark public void corretoBH(Blackhole bh) throws Exception {
    bh.consume(mapper.writeValueAsString(obj));
}
```

O caso perigoso não é o total: é o **parcial**, em que parte do trabalho sobrevive e parte é eliminada. O número fica plausível e o teste de proporcionalidade é o que o denuncia.

### 3 — `@Setup(Level.Invocation)` em operação curta

```java
// ❌ o custo do clear() entra na medida
@Setup(Level.Invocation)
public void reset() { lista.clear(); }

// ✅ pré-construir instâncias no Trial e consumi-las em rodízio
@Setup(Level.Trial)
public void setup() {
    copias = new ArrayList[1024];
    for (int i = 0; i < copias.length; i++) copias[i] = new ArrayList<>(original);
}

@Benchmark
public List<Integer> ordena() {
    List<Integer> l = copias[idx++ & 1023];
    Collections.sort(l);
    return l;
}
```

O JMH não subtrai o setup, e `Level.Invocation` ainda interfere no pipeline entre invocações.

### 4 — Comparar coisas diferentes

```java
// ❌ A mede criação + inserção; B mede só inserção
@Benchmark public void a() { new ArrayList<>(1000).add(item); }
@Benchmark public void b() { listaExistente.add(item); }
```

Toda comparação exige que os dois lados tenham exatamente a mesma fronteira. A regra prática: escreva os dois métodos e pergunte "o que está dentro da janela em um e fora no outro?". Se a resposta não for "nada", a comparação não é válida.

### 5 — Subtrair um baseline do resultado

```java
// ❌ "meço o vazio e subtraio do medido"
// tempo_real = medido - referencia
```

O JMH não faz isso e você também não deve. O custo do harness não é aditivo nem independente: ele interage com inlining e com o pipeline, e a subtração pode produzir valores negativos ou artificialmente pequenos. O método vazio serve para **diagnosticar o ambiente**, não para corrigir aritmeticamente o resultado.

### 6 — Concluir a partir de intervalos sobrepostos

```
A: 42,0 ± 5,0     B: 44,0 ± 5,0
❌ "não há diferença entre A e B"
✅ "este experimento não decide; preciso de mais dados ou de um teste formal"
```

O erro tem consequência assimétrica e prática: aceitar "não há diferença" faz um gate de CI aprovar regressões reais que ele apenas não teve resolução para ver.

### 7 — Medir sem verificar o warm-up

```bash
# ❌ confiar que 5 iterations bastaram
# ✅ verificar:
java -jar target/benchmarks.jar -prof comp MeuBenchmark
```

Compilação acontecendo dentro da janela de medição significa que ou o warm-up não terminou, ou o código está sendo deoptimizado no meio da medida. Nos dois casos, o número mede transição, não regime permanente.

### 8 — Benchmarcar sem ter perfilado

```
❌ "vou benchmarcar esta função para ver se vale otimizar"
✅ profiler diz ONDE (p) → Amdahl diz SE VALE → JMH diz QUANTO (s)
```

Sem `p`, o resultado do JMH não se converte em previsão sobre o sistema. Medir com precisão o irrelevante é o desperdício mais bem documentado que existe.

---

## 10. Checklist Operacional

### Antes de escrever

- [ ] O profiler já identificou este trecho como relevante, e Amdahl já disse que o ganho fecha o gap?
- [ ] A fronteira do que é medido está definida — o que fica no `@Setup` e o que fica na janela?
- [ ] Se for comparação, os dois lados têm exatamente a mesma fronteira?
- [ ] As entradas representam a distribuição de produção, ou a divergência está declarada?

### Configuração

- [ ] `@Fork(≥ 2)` — nunca `@Fork(0)`?
- [ ] `@Warmup` e `@Measurement` com iterations e tempo explícitos?
- [ ] `jvmArgs` com `-Xms` = `-Xmx` e coletor declarado?
- [ ] Modo adequado à pergunta — `SampleTime` se a pergunta envolve cauda?
- [ ] `@State` com escopo correto, e campos que não devem ser dobrados **não** são `static final`?
- [ ] Resultado retornado ou consumido por `Blackhole`?

### Validação (antes de acreditar em qualquer número)

- [ ] O método de referência custa poucos nanossegundos?
- [ ] O teste de proporcionalidade passa (dobrar o trabalho ~dobra o tempo)?
- [ ] `Error` abaixo de 5% do `Score`?
- [ ] `-prof comp` sem compilação relevante na fase de medição?
- [ ] `-prof gc` executado, e `gc.alloc.rate.norm` registrado?
- [ ] A linha `Blackhole mode` da saída foi lida?
- [ ] Para comparações: os intervalos **decidem**, ou o experimento é inconclusivo?

### Do número à decisão

- [ ] O efeito foi convertido em impacto no sistema via Amdahl, com `p` do profiler?
- [ ] A mudança foi validada **no sistema real**, e não só na bancada?
- [ ] A divergência entre o previsto e o observado foi explicada?

### CI

- [ ] O gate usa `gc.alloc.rate.norm` além de tempo?
- [ ] O limiar foi calibrado contra a variância medida do próprio pipeline?
- [ ] `-rf json` armazenado por commit para série histórica?
- [ ] O baseline é atualizado deliberadamente após otimização intencional?

---

## 11. Deep Dive

### `@CompilerControl`: instrumento de investigação

```java
@CompilerControl(CompilerControl.Mode.DONT_INLINE)
private int semInline() { return x + 1; }

@CompilerControl(CompilerControl.Mode.INLINE)
private int comInline() { return x + 1; }

@CompilerControl(CompilerControl.Mode.EXCLUDE)   // nunca compila: fica interpretado
private int interpretado() { return x + 1; }
```

Serve para responder perguntas específicas — "quanto custa a chamada em si?", "o ganho vem do inlining ou do algoritmo?" —, não para "corrigir" o benchmark. Proibir o inlining torna o número mais estável e **menos representativo**: em produção o método seria inlinado. Use para entender, reporte com o default.

### `@OperationsPerInvocation` para operações muito curtas

```java
@Benchmark
@OperationsPerInvocation(1024)
public void muitoRapido(Blackhole bh) {
    for (int i = 0; i < 1024; i++) bh.consume(op(i));
}
```

O JMH divide o tempo por 1024. Isso reduz o peso relativo do harness, mas troca a pergunta: passa a medir o custo **amortizado sob um laço que o JIT pode desenrolar e vetorizar**, não a latência de uma chamada. Declare essa mudança ao reportar — as duas grandezas podem diferir por muito.

### `SampleTime` e a cauda

```java
@BenchmarkMode(Mode.SampleTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Measurement(iterations = 10, time = 5)   // mais tempo: eventos de cauda são raros
```

```
Benchmark        p0.50   p0.90   p0.99  p0.999   p1.00
serializa         4,3     6,1    45,2    280     1200   µs/op
                                  ↑              ↑
                        provável GC young   provável pausa maior
```

Confirme a atribuição com `-prof gc` e `-prof pauses` em vez de presumir: nem toda cauda é GC — safepoint longo, escalonamento do SO e frequência de CPU produzem assinaturas parecidas. É a mesma disciplina de percentis do [Módulo 1.1.2](modulo-1.1.2-estatistica-para-performance.md).

### `perfnorm`: quando o "porquê" está no hardware

```bash
java -jar target/benchmarks.jar -prof perfnorm MeuBenchmark
# cycles/op, instructions/op, IPC, branch-misses/op, L1-dcache-load-misses/op ...
```

Dois benchmarks com o mesmo tempo e `instructions/op` muito diferentes contam histórias diferentes: o de mais instruções e melhor IPC está limitado por trabalho; o de menos instruções e IPC pior está limitado por memória ou por branches mal previstos. É o instrumento que conecta o número ao [Módulo 1.7.2](modulo-1.7.2-hardware-awareness.md).

`-prof perfc2c` (Linux) detecta contenção de cache line entre núcleos — o instrumento direto para false sharing, aprofundado no Nível 2.

### `perfasm`: ler o código gerado

```bash
java -jar target/benchmarks.jar -prof perfasm MeuBenchmark.metodo
```

Requer `perf` e `hsdis` disponível para a JVM. O `perfasm` já configura as flags de diagnóstico necessárias — passar `-XX:+PrintAssembly` manualmente por cima só produz saída volumosa e ilegível.

O que procurar: registradores `ymm`/`zmm` indicam vetorização; a ausência de uma instrução `call` para o método auxiliar confirma inlining; e a ausência de código para o `consume()` confirma que o compiler blackhole está ativo.

### Gate de regressão em CI

```bash
java -jar target/benchmarks.jar -wi 5 -i 10 -f 3 -rf json -rff pr.json BenchmarksCriticos
python3 compara.py --baseline baseline.json --atual pr.json \
        --metric-time-threshold 0.10 \
        --metric-alloc-threshold 0.02 \
        --min-samples 3
```

Quatro decisões que separam um gate útil de uma fonte de ruído:

1. **Dois limiares, não um.** Tempo tolera bem mais que alocação, porque tempo varia com a máquina e alocação não.
2. **Limiar calibrado empiricamente.** Compare o baseline consigo mesmo várias vezes, meça a variância real do pipeline, e ponha o limiar acima dela.
3. **Runner dedicado.** Benchmark em runner compartilhado mede os vizinhos.
4. **Regra explícita para benchmarks novos ou removidos.** Tratar ausência como zero produz alarme a cada renomeação.

> **Insight:** um gate que dispara por ruído é desligado em semanas, e aí o custo dele foi maior que o benefício. Um gate calibrado sobre alocação, com limiar apertado, dispara raramente e quase sempre com razão — é o melhor ponto de partida.

### Onde o JMH não alcança

Vale saber o que está fora do escopo antes de tentar: multi-thread com estado compartilhado exige `@Group`/`@GroupThreads` e continua difícil de interpretar; correção de concorrência não é assunto de benchmark, e sim do **jcstress**; e efeitos que só emergem em escala — pressão de GC ao longo de horas, fragmentação, comportamento sob carga variável — são, por definição, invisíveis a um harness de trechos curtos. Para isso, load testing ([Módulo 1.8.1](modulo-1.8.1-load-testing-basics.md)) e observação em produção.

---

## 12. Exercícios

### Básico

**B1 — Diagnosticar.** Para cada trecho, aponte o defeito, explique o mecanismo e corrija:

```java
// a)
@Benchmark
public void a() { int r = calculoCaro(dados); }

// b)
@State(Scope.Benchmark)
public class S { static final double E = 2.71828; }
@Benchmark
public double b() { return Math.log(S.E); }

// c)
@Fork(0)
@Benchmark
public int c() { return mapa.get(chave); }

// d)
@Setup(Level.Invocation)
public void d() { lista = new ArrayList<>(originalDeUmMilhao); }
@Benchmark
public int e() { return lista.get(0); }
```

**B2 — Interpretar.** Dada a saída:

```
Benchmark          Mode  Cnt   Score    Error  Units
Servico.metodoA    avgt   30  142,3  ±  87,4  µs/op
Servico.metodoB    avgt   30   48,2  ±   0,9  µs/op
Servico.metodoC    avgt   30   48,9  ±   1,1  µs/op
Servico.metodoD    avgt   30   50,1  ±   1,4  µs/op
```

(a) Qual resultado não sustenta conclusão, e por quê? (b) `metodoB` e `metodoC` são diferentes? (c) E `metodoB` e `metodoD`? (d) O que `Cnt = 30` informa sobre a configuração? (e) Qual o **primeiro** comando que você rodaria para investigar `metodoA` — e por que esse, e não mais iterations?

**B3 — Configurar.** Escreva as anotações completas para um benchmark que: mede serialização JSON; varia o tamanho da entrada em 1, 10 e 100 objetos; precisa responder sobre **p99**; deve rodar com heap fixo de 2 GB e G1; e precisa reportar bytes alocados por operação. Indique também o comando de execução.

### Intermediário

**I1 — Construção de String.** Implemente um benchmark comparando `String.format`, concatenação com `+` em laço, `StringBuilder` sem capacidade inicial e `StringBuilder` pré-dimensionado, com `@Param` para 5, 50 e 500 elementos. Execute com `-prof gc`. Responda: (a) como cada abordagem escala com o número de elementos, e por quê; (b) o que o `+` gera como bytecode no JDK 25, e por que o frame que aparece no profiler **não** é `StringBuilder.<init>`; (c) em qual cenário a concatenação com `+` é a melhor escolha.

**I2 — Consertar.** O benchmark abaixo reporta `Error` acima de 30%. Liste **todas** as causas e reescreva:

```java
@BenchmarkMode(Mode.Throughput)
@Warmup(iterations = 1)
@Measurement(iterations = 3)
@Fork(0)
@State(Scope.Benchmark)
public class Quebrado {
    List<String> itens;

    @Setup(Level.Invocation)
    public void setup() {
        itens = new ArrayList<>();
        for (int i = 0; i < 100_000; i++) itens.add("item-" + i);
    }

    @Benchmark
    public void ordena() { Collections.sort(itens); }
}
```

**I3 — Da bancada ao sistema.** Um flame graph atribui 22% do tempo de CPU a um método. O JMH mede que a nova implementação é 3,0× mais rápida que a atual, com intervalos que não se sobrepõem. (a) Calcule a redução esperada no tempo do sistema. (b) Após o deploy, o p99 caiu 4%. Liste três explicações possíveis para a divergência e, para cada uma, como você a testaria.

### Avançado

**A1 — Ciclo completo.** Execute o laboratório da §7 na íntegra e produza um relatório com: (a) tabela dos quatro pares com `Score`, `Error`, `gc.alloc.rate.norm` e classificação do custo (constante/linear/quadrático em `itens`); (b) para cada par, se os intervalos decidem; (c) a comparação com o flame graph do [Módulo 1.6.2](modulo-1.6.2-flame-graphs.md), com as divergências explicadas; (d) a previsão de Amdahl para o gargalo dominante; (e) a linha `Blackhole mode` observada e sua implicação.

**A2 — Cauda.** Implemente um benchmark `SampleTime` de `HashMap.computeIfAbsent` com `@Threads(4)`, e depois com `@Threads(1)`. Analise: (a) a razão p99/p50 em cada caso; (b) o que muda entre 1 e 4 threads e por quê; (c) quanto da cauda é GC — confirmando com `-prof gc` e `-prof pauses`, não presumindo; (d) por que `AverageTime` não conseguiria mostrar nada disso.

**A3 — Gate de CI.** Projete o pipeline completo de detecção de regressão. Cubra: (a) quais benchmarks entram e qual o critério de seleção; (b) geração e versionamento do baseline; (c) os dois limiares e como calibrá-los empiricamente; (d) tratamento de benchmarks novos e removidos; (e) por que `gc.alloc.rate.norm` é melhor sinal que tempo num runner compartilhado; (f) o que fazer quando o gate dispara — incluindo o caso em que a regressão é aceitável.

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1.** (a) DCE: `r` não é observado; o C2 pode eliminar `calculoCaro`. Corrigir com `return calculoCaro(dados);`. (b) Constant folding: `S.E` é `static final` de tipo primitivo, portanto constante para o JIT, e `Math.log` de uma constante é dobrado em tempo de compilação. Corrigir tornando o campo de instância não-final. (c) `@Fork(0)`: o perfil de tipos de outros benchmarks contamina este, e o resultado passa a depender da ordem de execução. Corrigir com `@Fork(3)`. (d) `Level.Invocation` construindo um milhão de elementos antes de cada invocação, para medir um `get(0)` que custa nanossegundos: **você está medindo a construção da lista**, e o JMH não subtrai isso. Corrigir movendo para `Level.Trial` — e note que, neste caso, o setup é milhões de vezes mais caro que a operação, o que faz o resultado ser praticamente só o setup.

**B2.** (a) `metodoA`: `Error` é 61% do `Score`. Não sustenta conclusão nenhuma. (b) `B` e `C`: os intervalos são [47,3; 49,1] e [47,8; 50,0] — **sobrepõem**, logo o experimento não decide. Cuidado com a formulação: isso não significa que sejam iguais. (c) `B` e `D`: [47,3; 49,1] e [48,7; 51,5] também sobrepõem. Um erro comum aqui é concluir que D é mais lento porque o `Score` é maior — não foi demonstrado. (d) `Cnt = 30` são as iterations de medição agregadas entre forks: consistente com `@Fork(3)` × `@Measurement(iterations = 10)`. (e) **`-prof comp`** — porque a hipótese mais provável para variância dessa magnitude é warm-up incompleto ou deoptimização dentro da janela medida, e esse profiler responde em uma execução. Aumentar iterations é a resposta errada: se a causa é recompilação, mais iterations estreitam o intervalo em torno de um valor que continua sendo média de dois regimes diferentes. Diagnosticar antes de acumular dados.

**B3.**
```java
@BenchmarkMode(Mode.SampleTime)              // a pergunta é sobre p99
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 5)      // cauda é rara: janelas maiores
@Fork(value = 3, jvmArgs = {"-Xms2g", "-Xmx2g", "-XX:+UseG1GC"})
@State(Scope.Benchmark)
public class SerializacaoBenchmark {
    @Param({"1", "10", "100"}) int objetos;
    // @Setup(Level.Trial) monta a entrada
    @Benchmark public String serializa() throws Exception { return MAPPER.writeValueAsString(dados); }
}
```
```bash
java -jar target/benchmarks.jar SerializacaoBenchmark -prof gc -rf json -rff r.json
```
O ponto avaliado é reconhecer que "p99" obriga `SampleTime` e que bytes/op vem de `-prof gc`, não de anotação.

**I1.** (a) `String.format` interpreta a string de formato e faz boxing dos argumentos a cada chamada: custo alto e aproximadamente constante por invocação. Concatenação com `+` **em laço acumulativo** é quadrática em bytes copiados, porque cada iteração produz uma String nova copiando toda a anterior — é a única das quatro que degrada de forma super-linear. `StringBuilder` sem capacidade inicial é linear com realocações periódicas (cada uma copiando o buffer); pré-dimensionado é linear sem realocação. Em `gc.alloc.rate.norm` a ordem reproduz a mesma hierarquia. (b) Desde o JDK 9 ([JEP 280](https://openjdk.org/jeps/280)), `+` compila para `invokedynamic` resolvido pela `StringConcatFactory` — **não** para `new StringBuilder()`. O frame que aparece no profiler é `StringConcatHelper`/`makeConcatWithConstants`, com `Arrays.copyOf` embaixo. Procurar `StringBuilder.<init>` num flame graph do JDK 25 é caçar um frame que não existe. (c) Numa **expressão única** (`"a" + x + "b"`), o `+` é a melhor escolha: o indy gera código pelo menos tão bom quanto o `StringBuilder` manual e é mais legível. A regra do folclore ("sempre `StringBuilder`") só vale para **acúmulo em laço**.

**I2.** Cinco causas independentes: (1) `@Fork(0)` — contaminação e dependência de ordem; (2) `@Warmup(iterations = 1)` — insuficiente para chegar ao regime permanente; (3) `@Measurement(iterations = 3)` — três pontos não sustentam um IC; (4) `@Setup(Level.Invocation)` construindo 100.000 elementos antes de cada invocação — **é o custo dominante da medida**, e ele não é subtraído; (5) o mais sutil: `Collections.sort` **ordena a lista no lugar**, então a partir da segunda invocação ele ordena uma lista já ordenada, que é o melhor caso do TimSort. Sem o `Level.Invocation`, o benchmark mediria "ordenar o que já está ordenado". As duas últimas causas estão em tensão direta — e é isso que torna este benchmark instrutivo: o autor original usou `Level.Invocation` **porque** precisava de dados não ordenados, e ao fazê-lo passou a medir a construção. A saída é pré-construir cópias no `Trial` e consumi-las em rodízio:
```java
@BenchmarkMode(Mode.AverageTime) @OutputTimeUnit(TimeUnit.MILLISECONDS)
@Warmup(iterations = 5, time = 2) @Measurement(iterations = 10, time = 2)
@Fork(value = 3, jvmArgs = {"-Xms2g", "-Xmx2g"}) @State(Scope.Thread)
public class Consertado {
    private List<String>[] copias; private int idx;
    @Setup(Level.Trial) public void setup() {
        List<String> base = new ArrayList<>();
        Random rng = new Random(42);
        for (int i = 0; i < 100_000; i++) base.add("item-" + rng.nextInt(1_000_000));
        copias = new List[64];
        for (int i = 0; i < copias.length; i++) copias[i] = new ArrayList<>(base);
    }
    @Benchmark public List<String> ordena() {
        List<String> l = copias[idx++ & 63];
        Collections.sort(l);
        return l;                      // retornado: sem DCE
    }
}
```
Restrição residual, que uma boa resposta declara: a partir da segunda passada pelo rodízio as cópias já estão ordenadas. Se o alvo é o pior caso, é preciso reembaralhar — e aí o custo do embaralhamento volta ao problema original. A saída honesta é medir explicitamente "ordenar dados já ordenados" ou "ordenar dados aleatórios", declarando qual dos dois, em vez de fingir que se mede o caso médio.

**I3.** (a) `Speedup = 1/(1 − 0,22 + 0,22/3,0) = 1/(0,78 + 0,0733) = 1,17×` → **~15% de redução** esperada. (b) Três explicações e seus testes: **(i) `p` estava errado** — o flame graph era de CPU e o sistema é dominado por espera off-CPU, então 22% do CPU não são 22% do tempo de resposta; testar com wall-clock e comparar on/off-CPU ([Módulo 1.6.2](modulo-1.6.2-flame-graphs.md)). **(ii) O inlining difere** — isolado na bancada o método é inlinado num callsite monomórfico; em produção o callsite é megamórfico e o ganho não se materializa; testar com `-prof perfasm` na bancada e procurar `vtable stub` no perfil de produção. **(iii) A distribuição de entradas difere** — o benchmark usou dados uniformes e produção tem skew, e o ganho de 3× só vale para parte do espaço de entrada; testar reexecutando o JMH com `@Param` cobrindo a distribuição real. Uma quarta possibilidade que vale mencionar: o gargalo se deslocou — removido este, outro passou a dominar, e 4% é o quanto o novo gargalo permitiu.

**A1.** Rubrica. Uma entrega completa: reporta os quatro pares com `Score`, `Error` e `gc.alloc.rate.norm`; classifica corretamente `mapperPorChamada` como custo **constante** em `itens` (é construção, não volume), `patternPorChamada` e `logConcatenado` como **lineares**, e `concatAcumulativa` como **quadrática** — e demonstra isso com a comparação entre `itens=20` e `itens=200`, não por afirmação; identifica `logConcatenado` como primariamente de **alocação** e `mapperPorChamada`/`patternPorChamada` como primariamente de **CPU**; observa que `loggerResolvidoPorChamada` tem efeito modesto e **não** aparece em alocação, corrigindo o folclore de que `getLogger` constrói um Logger por chamada; aplica sobreposição de intervalos par a par em vez de comparar apenas os `Score`; e, na parte (c), explica as divergências contra o flame graph pelas três causas estruturais — isolamento (na bancada cada gargalo roda sozinho; no lab anterior competiam entre si), inlining diferente entre os dois contextos, e resolução (o flame graph não distingue 18% de 22%). Reportar concordância perfeita entre as duas leituras é sinal de que a comparação não foi feita de verdade.

**A2.** (a) e (b) Com 1 thread a razão p99/p50 é modesta e a cauda vem de GC e de safepoints. Com 4 threads sobre um `HashMap` **compartilhado** entram dois efeitos novos: `HashMap` não é thread-safe, então o benchmark ou usa instâncias por thread (`Scope.Thread`) ou está medindo comportamento incorreto — o exercício obriga a decidir isso explicitamente. Com estado por thread, a cauda cresce por contenção de recursos do processador (caches compartilhados, largura de banda de memória) e por escalonamento, não por lock. Se o `computeIfAbsent` disparar resize, aparece um pico isolado e grande. (c) A atribuição da cauda tem que ser **confirmada**: `-prof gc` mostra se houve coleta na janela, `-prof pauses` mostra pausas fora do GC, e `-prof safepoints` distingue safepoint longo de escalonamento do SO. Presumir "cauda = GC" é o erro que o exercício testa. (d) `AverageTime` colapsa tudo num valor central: um p99 de 45 µs sobre um p50 de 4 µs move a média em fração pequena, e a informação que interessa — que uma requisição em cem custa dez vezes mais — desaparece por construção.

**A3.** Rubrica. (a) Entram poucos benchmarks, cobrindo caminhos que o profiler identificou como quentes em produção; suíte grande demais torna o gate lento e ele acaba sendo pulado. (b) Baseline gerado no pipeline de `main`, versionado por commit, nas mesmas condições do PR. (c) Dois limiares, calibrados executando o baseline contra si mesmo várias vezes e medindo a variância real: tempo tolera folga bem maior que alocação. (d) Benchmark novo entra sem comparação e passa a ser baseline; removido não é regressão; renomeado precisa ser tratado como par novo/removido e não como crescimento infinito. (e) `gc.alloc.rate.norm` é **determinístico** dado o mesmo código e as mesmas entradas — não depende de frequência de clock, de vizinhos no runner nem de temperatura. Num runner compartilhado, o tempo produz falso positivo com regularidade e a alocação não. (f) Quando dispara: primeiro reproduzir localmente (metade dos disparos é ruído do runner); confirmada a regressão, decidir explicitamente entre corrigir, aceitar com justificativa registrada e baseline atualizado, ou reverter. O caminho que corrói o gate é aceitar em silêncio — em poucos meses o baseline acumula regressões aceitas e ninguém confia mais nele.

</details>

---

## 13. Resumo Executivo

- **Um benchmark quebrado não falha — ele mente com confiança.** DCE, constant folding, warm-up insuficiente e resolução de relógio produzem números plausíveis e errados, sem nenhuma mensagem de erro.
- **Profiler e benchmark respondem perguntas diferentes.** O profiler tem validade externa alta e resolução baixa; o microbenchmark, o inverso. A ordem é sempre profiler → Amdahl → JMH: começar pelo JMH mede com precisão o que não importa.
- **O `Error` do JMH é a semi-largura do IC de 99,9%** — não é desvio padrão. Acima de ~5% do `Score`, diagnostique a causa (`-prof comp`, `-prof gc`) antes de acumular iterations.
- **Intervalos sobrepostos não provam igualdade.** Não sobrepostos ⇒ diferença significativa; sobrepostos ⇒ **o experimento não decide**. Tratar "não sei" como "são iguais" é como um gate de CI aprova regressão real.
- **O JMH não subtrai baseline, e você também não deve.** O custo do harness não é aditivo nem independente. O método vazio serve para diagnosticar o ambiente, nunca para corrigir o resultado.
- **O caminho de compilação é 0 → 3 → 4**, não 0 → 1 → 2 → 3 → 4: o nível 3 é C1 **com** profiling completo e é mais lento que o nível 1, que é terminal para métodos triviais. Os thresholds são escalados pela fila de compilação, então promoção não é determinística.
- **Atingir C2 não encerra o warm-up.** Uma *uncommon trap* pode recompilar dentro da janela medida; `-prof comp` é o que distingue isso de pausa de GC.
- **No baseline, o `Blackhole` é um intrinsic do compilador** (JMH 1.34+ em JDK 17+), com custo praticamente nulo. A linha `Blackhole mode` na saída diz qual mecanismo está ativo — material anterior a 2022 descreve só o antigo.
- **O JMH forka por benchmark**, e múltiplos forks capturam a não-determinação da própria compilação — uma fonte de incerteza que iterations dentro de um fork não capturam.
- **`gc.alloc.rate.norm` é o número mais confiável do JMH.** Bytes por operação é determinístico dado o mesmo código; tempo não é. Para gate de CI, é o melhor sinal disponível.
- **O teste de proporcionalidade é o detector mais barato de DCE:** dobrar o trabalho deve dobrar o tempo. Se não dobrar, algo está sendo eliminado — e nenhum outro sintoma teria aparecido.
- **`SampleTime` é o único modo que mostra a cauda.** `Throughput` e `AverageTime` reportam valor central e não veem regressão de p99.
- **O número da bancada não é uma promessa sobre o sistema.** A conversão exige o `p` do profiler, e a divergência entre o previsto e o observado é informação — geralmente sobre inlining, sobre a distribuição de entradas, ou sobre o gargalo ter se deslocado.

---

## 14. Próximo Módulo

Este módulo fecha o **Pilar 6**. O ciclo está completo e é encadeado, não paralelo: o [Módulo 1.6.1](modulo-1.6.1-jfr-async-profiler-intro.md) deu os instrumentos de observação — JFR como gravador contínuo do runtime, async-profiler como sonda de alta resolução; o [Módulo 1.6.2](modulo-1.6.2-flame-graphs.md) deu a linguagem em que esses dados se leem, e o critério para separar sinal de ruído; este deu o instrumento de precisão para quantificar uma mudança, junto com a disciplina estatística que impede que o número diga mais do que os dados sustentam.

O que os três têm em comum é a exigência de saber **de onde vem cada número** — que relógio o produziu, quantas amostras o sustentam, e o que a medição não consegue enxergar. Essa é a competência que o Nível 1 pretende instalar, e ela vale mais do que qualquer ferramenta específica.

O **[Módulo 1.7.1 — Linux e OS para JVM Engineers](modulo-1.7.1-linux-os-para-jvm.md)** abre o Pilar 7 e desce uma camada. Até aqui, o sistema operacional apareceu como caixa-preta: `SocketRead` no flame graph, uma pausa que `-prof pauses` acusou, variância que a máquina impôs ao benchmark. Você aprenderá o que existe atrás disso — o escalonador CFS e o throttling por quota em contêiner, memória virtual e page cache, o OOM killer, e como as syscalls de I/O determinam o teto de throughput da aplicação. É o módulo que transforma "o benchmark tem variância alta" e "o flame graph mostra `SocketRead`" de observações em diagnósticos.

### Leitura adicional canônica

| Fonte | Relevância |
|---|---|
| [OpenJDK JMH — `jmh-samples`](https://github.com/openjdk/jmh/tree/master/jmh-samples/src/main/java/org/openjdk/jmh/samples) | **a** referência: 38 amostras comentadas, cada uma sobre uma armadilha específica. `JMHSample_08_DeadCode`, `_10_ConstantFold`, `_11_Loops`, `_34_SafeLooping` cobrem tudo da §4 |
| [Aleksey Shipilëv — Nanotrusting the Nanotime](https://shipilev.net/blog/2014/nanotrusting-nanotime/) | por que medir tempo curto na JVM é difícil, pelo autor do JMH. É post de blog (mai/2014), tradução de uma palestra — cite assim |
| [Aleksey Shipilëv — Java Benchmarking as easy as two timestamps (JVMLS, jul/2014)](https://shipilev.net/talks/jvmls-July2014-benchmarking.pdf) | o desenho do JMH e as decisões por trás dele |
| [Aleksey Shipilëv — JVM Anatomy Quarks](https://shipilev.net/jvm/anatomy-quarks/) | episódios curtos sobre TLAB, concatenação de String, escape analysis — cada um é um microbenchmark bem-feito, com o raciocínio à mostra |
| [Nitsan Wakart — JMH Resources](http://psy-lob-saw.blogspot.com/p/jmh-related-posts.html) | índice de posts sobre armadilhas de JMH e casos de borda |
| [`compiler_globals.hpp` no source do OpenJDK](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/compiler/compiler_globals.hpp) | os thresholds de tiered compilation na fonte — confira aqui antes de citar qualquer um |
| [JEP 280 — Indify String Concatenation](https://openjdk.org/jeps/280) | por que `+` não gera `StringBuilder` desde o JDK 9 |
| [OpenJDK jcstress](https://github.com/openjdk/jcstress) | o harness irmão, para **correção** de concorrência — o que o JMH explicitamente não faz |
