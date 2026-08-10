# Módulo 1.4.2 — Inlining e Escape Analysis: Como a JVM Elimina Alocações e Chamadas

> **Pré-requisitos:** [Módulo 1.4.1 — Como o JIT Funciona]
> **Tempo estimado:** 2–3 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Uma equipe de um serviço de processamento de mensagens leu que "alocação é cara" e decidiu eliminar os objetos intermediários do caminho quente. Introduziu um pool de instâncias reutilizáveis, guardadas em `ThreadLocal`, e reescreveu o código para pegar e devolver objetos em vez de criá-los.

O throughput **caiu**.

A causa: os objetos originais nunca chegavam ao heap. Eram locais, morriam no mesmo método, e o compilador simplesmente não os alocava — decompunha cada um em variáveis e emitia código como se o objeto nunca tivesse sido escrito. Ao guardá-los em um `ThreadLocal`, a equipe tornou obrigatória uma alocação que antes não existia, e ainda acrescentou o custo de gerenciar o pool.

Mas há uma segunda metade nessa história, que é o assunto mais importante do módulo: **o compilador falha nessa otimização com muito mais frequência do que se supõe**, e por motivos que não são óbvios olhando o código. Confiar cegamente nele é tão custoso quanto não confiar. O que separa os dois erros é medir.

### Por que isso importa

**Tabela 1.4.2-1 — Dois erros simétricos**

| Postura | Erro típico | Consequência |
|---|---|---|
| "Alocação é cara, evite objetos" | Pools, reuso manual, código contorcido | Piora o desempenho e a legibilidade; força alocações que não existiriam |
| "O JIT resolve, pode alocar à vontade" | Nenhuma verificação | A otimização falha em silêncio, e a pressão de alocação real fica invisível |
| **Medir** | — | Você sabe qual dos dois casos é o seu |

### Sintomas comuns

- Taxa de alocação em produção muito acima do que o código sugere.
- "Otimização" de reuso de objetos que não melhora ou piora o throughput.
- Um método quente cujo custo não corresponde ao trabalho que ele aparenta fazer.
- Uma mudança pequena — um campo a mais, um `if` a mais — derrubando o desempenho de forma desproporcional.

---

## 2. Fundamentos Conceituais

### Inlining: o multiplicador

```java
int result = add(a, b);
int add(int x, int y) { return x + y; }

// após o inlining:
int result = a + b;
```

Como visto no Módulo 1.4.1, o valor do inlining não é economizar o frame de chamada — é **remover a fronteira** entre caller e callee, de modo que todas as demais otimizações possam atravessá-la. Sem inlining, cada método é uma caixa opaca sobre a qual o compilador não consegue provar nada.

Isso vale em dobro para a escape analysis: se um método que recebe seu objeto não foi embutido, o compilador **não sabe** o que ele faz com o objeto, e precisa assumir o pior.

### Escape analysis: a pergunta que o compilador faz

```java
double distancia(double px, double py) {
    Point p = new Point(px, py);
    return Math.sqrt(p.x * p.x + p.y * p.y);
}
```

A pergunta não é "este objeto é pequeno?" nem "ele morre rápido?". É: **alguém além deste método pode observar este objeto?** Se a resposta é não, o objeto não precisa existir como objeto.

### Os três estados — e o que cada um permite

**Tabela 1.4.2-2 — Estados de escape no C2**

| Estado | Significado | O que o C2 pode fazer |
|---|---|---|
| **NoEscape** | Não sai do método nem da thread | **Scalar replacement** e **lock elision** |
| **ArgEscape** | Passa para um método chamado, mas não sai da thread | **Lock elision** apenas — **não** há scalar replacement |
| **GlobalEscape** | Vai para campo estático, campo de instância, retorno ou outra thread | Nada: alocação no heap e locks reais |

> **Armadilha:** a linha do meio é frequentemente descrita como permitindo "scalar replacement parcial". **Não existe scalar replacement parcial no C2.** Se o objeto é ArgEscape, ele é alocado. O que o estado ArgEscape garante é apenas que o objeto não escapou da *thread*, o que basta para eliminar sincronização — e só.

### O que a JVM **não** faz: alocar na stack

Esta é a confusão mais difundida sobre o assunto, e vale enunciá-la com clareza.

```
Scalar replacement  →  o objeto é DECOMPOSTO
                       cada campo vira uma variável sintética
                       o alocador de registradores decide onde ela vive
                       NÃO EXISTE objeto em lugar nenhum

Stack allocation    →  o objeto INTEIRO, com header e layout,
                       é colocado no frame da pilha
                       ELE EXISTE, só que em outro lugar
```

> **Armadilha:** o HotSpot **não faz stack allocation**. Nunca fez. O que a escape analysis habilita é *scalar replacement*, que é uma coisa diferente: o objeto deixa de existir, em vez de mudar de endereço. A confusão é reforçada pelo fato de que o alocador de registradores pode derramar (*spill*) algumas dessas variáveis para slots da pilha quando faltam registradores — mas isso é alocação de **registrador**, não de objeto, e vale para qualquer variável local. Existe uma **proposta** de stack allocation para o OpenJDK; a existência da proposta é a melhor evidência de que o recurso não está lá.

A distinção não é acadêmica. Ela muda o que você espera ver: com scalar replacement, não há header, não há identidade de objeto, e `gc.alloc.rate.norm` vai a zero. Com stack allocation — se existisse — haveria um objeto, com header, apenas fora do heap.

---

## 3. Base Teórica

### Heurísticas de inlining

**Tabela 1.4.2-3 — Limites de inlining do C2**

| Limite | Default | Flag |
|---|---|---|
| Tamanho para embutir sempre | 35 bytes de bytecode | `-XX:MaxInlineSize` |
| Tamanho para embutir se quente | 325 bytes de bytecode | `-XX:FreqInlineSize` |
| Profundidade máxima de aninhamento | ver abaixo | `-XX:MaxInlineLevel` |

> `[verificar: o default de MaxInlineLevel no JDK 25 — o valor mudou entre releases. Confirme com java -XX:+PrintFlagsFinal -version | grep -i inline antes de raciocinar sobre profundidade.]`

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation -XX:+PrintInlining \
     -cp target/benchmarks.jar lab.EscapeAnalysisDemo
```

```
@ 4   lab.Vec2::magnitude (25 bytes)          inline (hot)
@ 12  java.util.HashMap::get (57 bytes)       inline (hot)
@ 45  lab.Regras::avaliar (380 bytes)         too big
```

Um `too big` no caminho quente não custa só a chamada: ele **fecha a fronteira** que a escape analysis precisaria atravessar.

### Devirtualização

Para chamadas virtuais, o C2 usa o perfil de tipos do MDO (Módulo 1.4.1):

```java
// Se o perfil mostra um único tipo concreto neste call site:
double preco = p.price(item);

// o C2 gera, conceitualmente:
if (p.getClass() == StandardPricer.class) {   // guarda
    // chamada direta — e agora pode ser EMBUTIDA
} else {
    // uncommon trap: deoptimiza e reperfila
}
```

**Tabela 1.4.2-4 — Grau de polimorfismo e o que se perde**

| Tipos observados no call site | Tratamento | Inlining possível? |
|---|---|---|
| 1 — monomórfico | Guarda único e chamada direta | Sim |
| 2 — bimórfico | Dois guardas encadeados | Sim, para ambos |
| 3 ou mais — megamórfico | Dispatch por tabela | **Não** |

> **Insight:** a perda ao virar megamórfico não é o custo do dispatch, que é pequeno. É que **sem inlining não há escape analysis** naquele caminho — e é aí que o custo real aparece. Um call site megamórfico não apenas paga a chamada: ele obriga a alocar todos os objetos que atravessariam aquela fronteira.

### Os dois resultados que a escape analysis habilita

**Scalar replacement** — o objeto desaparece:

```java
Point p = new Point(x, y);
return Math.sqrt(p.x * p.x + p.y * p.y);
// vira, no código gerado:
// return Math.sqrt(x * x + y * y);
```

**Lock elision** — a sincronização em objeto que não escapa da thread é removida:

```java
StringBuffer sb = new StringBuffer();   // synchronized internamente
sb.append("olá");
sb.append(" mundo");
return sb.toString();
// sb não escapa → os monitores são eliminados
```

Note que lock elision exige apenas que o objeto não escape da **thread** — por isso vale também para ArgEscape.

### O que impede a escape analysis

O objeto passa a escapar se for retornado, armazenado em campo (de instância ou estático), passado para um método **não embutido**, entregue a outra thread, ou acessado por reflexão.

Mas há uma condição estrutural muito mais limitante, e ela raramente é mencionada:

> **Armadilha:** a análise do C2 é **insensível a fluxo**. Se o objeto escapa em **qualquer** caminho de controle do método, ele é tratado como escapante em **todos** — inclusive nos caminhos onde comprovadamente não escaparia. Uma única linha em um `if` que quase nunca executa desliga a otimização para 100% das execuções.

```java
double processar(double x, double y) {
    Point p = new Point(x, y);
    if (condicaoRaríssima) {
        cache.add(p);            // escapa APENAS aqui
    }
    return p.magnitude();        // 99,9% das execuções passam por aqui
}
// Resultado: p é alocado SEMPRE.
```

> **Medido:** um levantamento sobre o estado da escape analysis no HotSpot reporta que **cerca de 80% dos métodos candidatos** a scalar replacement e lock elision são descartados justamente porque a análise, sendo insensível a fluxo, considera que os objetos escapam. Ver *Current state of JVM Escape Analysis and downstream optimizations* (Jfokus 2020). É a razão de existir o Partial Escape Analysis do Graal (Seção 4).

Este é o ponto central do módulo. A escape analysis é real e valiosa, **e falha na maioria dos casos candidatos**. As duas coisas são verdadeiras ao mesmo tempo, e é por isso que a única postura defensável é medir.

---

## 4. Funcionamento na JVM

### Sea of Nodes

O C2 não trabalha com bytecode sequencial: ele constrói um grafo em que os nós são operações e as arestas são dependências reais de dado e de controle. Operações sem dependência entre si podem ser reordenadas livremente, e nós que não contribuem para nenhum resultado observável simplesmente desaparecem.

**Implicação para o inlining:** embutir um método significa **inserir os nós dele no grafo do caller**. A partir daí não há mais fronteira — propagação de constantes, eliminação de código morto e análise de escape fluem através do que era uma chamada.

### Connection Graph

A escape analysis constrói um grafo próprio, em que os nós são as alocações do método e as arestas registram para onde cada referência pode fluir: campos, retornos, argumentos de chamadas não embutidas.

```
Point p = new Point(x, y); return p.magnitude();

  [alocação de Point] ──campo x──▶ [local]
                      ──campo y──▶ [local]
                      ──usado por──▶ magnitude(), EMBUTIDO
                      ──retornado?──▶ não (retorna double)

  ⇒ NoEscape ⇒ scalar replacement
```

O grafo é construído **depois** do inlining, e essa ordem explica a dependência entre as duas otimizações: se `magnitude()` não tivesse sido embutido, ele apareceria como um destino opaco, e `p` seria ArgEscape — alocado.

### Como o scalar replacement acontece

```
Antes                          Depois
  aloca Point                    x_reg ← x
  grava p.x ← x                  y_reg ← y
  grava p.y ← y                  resultado ← sqrt(x_reg² + y_reg²)
  lê p.x, lê p.y
  sqrt(...)

  O nó de alocação é REMOVIDO do grafo.
  Nenhuma instrução de alocação é emitida.
```

Os "registradores virtuais" resultantes são variáveis como quaisquer outras: o alocador de registradores decide se vivem em registradores da CPU ou em slots do frame. Nenhum objeto é criado em nenhum dos casos.

### Deoptimização de código com objetos eliminados

Há uma sutileza notável. Se o C2 eliminou um objeto e a execução precisa deoptimizar (Módulo 1.4.1), o interpretador espera encontrar um objeto que nunca existiu.

O C2 resolve isso guardando, junto do ponto de deoptimização, a informação de **rematerialização**: quais variáveis correspondem a quais campos de qual objeto. No momento da deoptimização, a JVM **constrói** o objeto no heap a partir desses valores e entrega ao interpretador um estado consistente.

> **Insight:** isso significa que scalar replacement e especulação interagem. Um método com muitos objetos eliminados tem deoptimização mais cara, porque vários objetos precisam ser materializados de uma vez. Não é motivo para evitar a otimização — é motivo para não ignorar deoptimização recorrente, que já era o conselho do Módulo 1.4.1 por outra razão.

### Lock elision e lock coarsening

São otimizações distintas e frequentemente confundidas:

```java
// LOCK ELISION — o objeto não escapa da thread: os monitores somem
StringBuffer sb = new StringBuffer();
sb.append(a);
sb.append(b);

// LOCK COARSENING — o objeto escapa, mas as regiões são adjacentes:
synchronized (obj) { op1(); }
synchronized (obj) { op2(); }
// o JIT pode fundir em um único par acquire/release
```

Elision remove o custo; coarsening apenas o amortiza.

### Partial Escape Analysis

O Graal implementa uma variante **sensível a fluxo**: um objeto pode ser considerado não-escapante nos caminhos em que de fato não escapa, e materializado apenas onde escapa.

```java
Point p = new Point(x, y);
if (condicaoRara) {
    cache.add(p);         // Graal materializa p AQUI
    return 0;
}
return p.magnitude();     // e não aloca nada neste caminho
```

> **Específico de versão (JDK 17+):** o compilador Graal **foi removido do JDK** pela **JEP 410**. A JVMCI permaneceu como interface para compiladores construídos externamente, mas `-XX:+UseJVMCICompiler` em um OpenJDK padrão não encontra compilador algum. Para experimentar Partial Escape Analysis é preciso a distribuição **GraalVM**.

É exatamente a limitação da Seção 3 que o Partial EA ataca — e conhecer essa ligação é o que permite entender por que dois compiladores tratam o mesmo código de formas tão diferentes.

---

## 5. Ferramentas e Instrumentação

### Conferindo que as otimizações estão ligadas

```bash
java -XX:+PrintFlagsFinal -version | grep -E "DoEscapeAnalysis|EliminateAllocations|EliminateLocks"
```

As três são default `true`. Desligá-las serve para **comparação em laboratório**, nunca em produção:

```bash
-XX:-DoEscapeAnalysis        # desliga a análise inteira
-XX:-EliminateAllocations    # mantém a análise, desliga o scalar replacement
```

### A medição que responde a pergunta: `-prof gc`

```bash
java -jar target/benchmarks.jar EscapeAnalysisBenchmark -prof gc
```

A métrica decisiva é **`gc.alloc.rate.norm`** — bytes alocados **por operação**. Ela é muito mais informativa que a taxa por segundo, porque não depende do throughput:

```
gc.alloc.rate.norm ≈ 0        → o objeto foi eliminado
gc.alloc.rate.norm ≈ 32 B/op  → o objeto foi alocado (Vec2 = header + 2 doubles)
```

> **Insight:** esse número é binário na prática, e é isso que o torna tão útil. Ou a alocação some, ou ela aparece inteira — não há meio termo, porque não existe scalar replacement parcial. Se você espera zero e vê o tamanho completo do objeto, alguma coisa fez o objeto escapar, e o próximo passo é descobrir o quê com `-XX:+PrintInlining`.

### Quem realmente alocou, em produção

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/alloc.jfr
jfr print --events jdk.ObjectAllocationSample /tmp/alloc.jfr
```

> **Específico de versão (JDK 16+):** use `jdk.ObjectAllocationSample`, habilitado por default. Os eventos `jdk.ObjectAllocationInNewTLAB` e `jdk.ObjectAllocationOutsideTLAB` continuam existindo mas estão **desabilitados por default** (JDK-8257602) — pedi-los devolve vazio, o que é facilmente confundido com "a escape analysis eliminou tudo".

### Por que o objeto escapou

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining -XX:+PrintCompilation ...
```

Não há, em builds de produção, uma saída que diga "este objeto é GlobalEscape porque X" — `-XX:+PrintEscapeAnalysis` exige build de debug. O caminho prático é indireto e funciona bem: confirmar com `-prof gc` que houve alocação, e então usar a árvore de inlining para achar a fronteira que não foi atravessada.

---

## 6. Metodologia Prática

### Medir a alocação de um trecho

```java
// ❌ Não mede nada: sem consumo, o objeto e o cálculo somem inteiros
@Benchmark
public void criarPonto() {
    Vec2 v = new Vec2(1.0, 2.0);
}

// ✅ O resultado é consumido; a alocação pode ou não sobreviver — e é isso que se mede
@Benchmark
public void criarEUsar(Blackhole bh) {
    Vec2 v = new Vec2(1.0, 2.0);
    bh.consume(v.magnitude());
}
```

### Quando o reuso manual compensa — e quando não

**Tabela 1.4.2-5 — Reuso de objetos**

| Situação | Reuso manual compensa? |
|---|---|
| Objeto pequeno, local ao método | **Não** — e provavelmente força uma alocação que não existia |
| Objeto grande (arrays de milhares de elementos) | Frequentemente sim — acima do limite de scalar replacement |
| Inicialização cara (conexões, parsers, buffers de I/O) | Sim — o custo não é a alocação, é a construção |
| Objeto que escapa de qualquer forma | Talvez — mas meça, porque o pool tem custo próprio |

O caso da Seção 1 é a primeira linha: o pool transformou objetos que o compilador eliminava em objetos que ele é obrigado a alocar.

### Quando o inlining não acontece

```
too big                → acima de MaxInlineSize / FreqInlineSize
megamorphic            → 3 ou mais tipos no call site
not inlineable         → método não devirtualizável
inlining too deep      → acima de MaxInlineLevel
```

O que fazer, em ordem de preferência: **extrair do método o código raro** — tratamento de erro, casos de borda, logging — para que o caminho comum caia abaixo do limite; **reduzir o polimorfismo** no call site quente; e só então considerar mexer nas flags, medindo, porque aumentar os limites infla o Code Cache (Módulo 1.4.1).

### Um procedimento de verificação

```
Suspeita de que a escape analysis não está funcionando
│
├── 1. Confirme com -prof gc: gc.alloc.rate.norm é ~0 ou é o tamanho do objeto?
│      ~0 → está funcionando. O problema é outro.
│
├── 2. Compare com -XX:-DoEscapeAnalysis
│      sem diferença → a EA já não estava agindo
│
├── 3. Por que escapou?
│      ├── o objeto é retornado, guardado em campo, ou vai para outra thread?
│      ├── algum caminho RARO faz ele escapar? (análise insensível a fluxo)
│      └── -XX:+PrintInlining: há um "too big" na cadeia?
│
└── 4. Corrija a causa e repita o passo 1 — a mesma medição
```

---

## 7. Hands-on / Laboratório

### Objetivo

Ver a escape analysis funcionando, ver a escape analysis **falhando**, e medir a diferença entre os dois casos.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos
RAM:      mínimo 2 GB disponíveis
Tempo:    ~10 min de execução + 60 min de análise
```

Reaproveite o projeto do laboratório 1.1.1 e crie o arquivo abaixo em `src/main/java/lab/`.

**Listing 1.4.2-1 — `src/main/java/lab/EscapeAnalysisBenchmark.java`**

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@State(Scope.Thread)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
public class EscapeAnalysisBenchmark {

    double x = 3.0, y = 4.0;

    /** header (12 B) + dois doubles (16 B) = 28 → 32 bytes alinhados. */
    static final class Vec2 {
        final double x, y;
        Vec2(double x, double y) { this.x = x; this.y = y; }
        double magnitude() { return Math.sqrt(x * x + y * y); }
        Vec2 mais(Vec2 o) { return new Vec2(x + o.x, y + o.y); }
    }

    Vec2 campo;                              // destino de fuga
    final List<Vec2> lista = new ArrayList<>();
    long contador;

    /** NoEscape: o objeto deve desaparecer. */
    @Benchmark @Fork(1)
    public void naoEscapa(Blackhole bh) {
        Vec2 v = new Vec2(x, y);
        bh.consume(v.magnitude());
    }

    /** Mesmo código, análise desligada: o piso de comparação. */
    @Benchmark
    @Fork(value = 1, jvmArgsAppend = "-XX:-DoEscapeAnalysis")
    public void naoEscapaSemEA(Blackhole bh) {
        Vec2 v = new Vec2(x, y);
        bh.consume(v.magnitude());
    }

    /** GlobalEscape explícito: guardado em campo de instância. */
    @Benchmark @Fork(1)
    public void escapaSempre(Blackhole bh) {
        campo = new Vec2(x, y);
        bh.consume(campo.magnitude());
    }

    /**
     * O EXPERIMENTO CENTRAL DO LABORATÓRIO.
     * O objeto escapa em 1 a cada 10.000 execuções. Como a análise do C2
     * é insensível a fluxo, espera-se que ele seja alocado nas 10.000.
     */
    @Benchmark @Fork(1)
    public void escapaEmCaminhoRaro(Blackhole bh) {
        Vec2 v = new Vec2(x, y);
        if ((contador++ & 0x2FFF) == 0) {
            lista.add(v);
            if (lista.size() > 64) lista.clear();
        }
        bh.consume(v.magnitude());
    }

    /** Cadeia de objetos intermediários, todos locais. */
    @Benchmark @Fork(1)
    public void cadeiaDeObjetos(Blackhole bh) {
        Vec2 a = new Vec2(x, y);
        Vec2 b = new Vec2(y, x);
        bh.consume(a.mais(b).magnitude());
    }

    /** Lock elision: StringBuffer é sincronizado, mas não escapa. */
    @Benchmark @Fork(1)
    public void lockElidido(Blackhole bh) {
        StringBuffer sb = new StringBuffer();
        sb.append("olá").append(" mundo");
        bh.consume(sb.toString());
    }

    /** O mesmo StringBuffer, agora escapando: sincronização real. */
    @Benchmark @Fork(1)
    public StringBuffer lockReal() {
        StringBuffer sb = new StringBuffer();
        sb.append("olá").append(" mundo");
        return sb;
    }
}
```

### Execução

```bash
mvn clean package -q
java -jar target/benchmarks.jar EscapeAnalysisBenchmark -prof gc \
     -rf json -rff /tmp/ea.json
```

Em container:

```bash
docker run --rm --cpus=4 --memory=2g -v "$PWD/out:/out" \
    --entrypoint java lab-1.1.1 \
    -jar target/benchmarks.jar EscapeAnalysisBenchmark -prof gc \
    -rf json -rff /out/ea.json
```

### O que preencher

A coluna que decide tudo é `gc.alloc.rate.norm`, em **bytes por operação**:

| Benchmark | ops/µs | `gc.alloc.rate.norm` | O objeto foi alocado? |
|---|---|---|---|
| `naoEscapa` | | | |
| `naoEscapaSemEA` | | | |
| `escapaSempre` | | | |
| **`escapaEmCaminhoRaro`** | | | |
| `cadeiaDeObjetos` | | | |
| `lockElidido` | | | |
| `lockReal` | | | |

### As três leituras que o laboratório produz

1. **`naoEscapa` deve mostrar `gc.alloc.rate.norm` próximo de zero**, e `naoEscapaSemEA` deve mostrar os 32 bytes do `Vec2`. É a demonstração de que a otimização existe e do quanto ela vale.

2. **`escapaEmCaminhoRaro` deve alocar praticamente o mesmo que `escapaSempre`** — embora o objeto só escape em uma execução a cada 10.000. Esta é a leitura mais importante do módulo: **um `if` que quase nunca roda desliga a otimização para todas as execuções**, porque a análise é insensível a fluxo. É a limitação da Seção 3, tornada visível.

3. **`cadeiaDeObjetos` cria três objetos e pode alocar zero** — se todos forem embutidos e nenhum escapar. Compare com `naoEscapa`: o número de objetos no código-fonte diz pouco sobre o número de objetos alocados.

> **Medido:** os valores são os que **você** vai obter, não medições pré-colhidas. O que se espera é a **forma**: `gc.alloc.rate.norm` binário — perto de zero ou perto do tamanho completo do objeto —, porque não existe scalar replacement parcial. Se `naoEscapa` alocar, investigue com `-XX:+PrintInlining` antes de concluir qualquer coisa.

### Exercícios de extensão

1. Em `escapaEmCaminhoRaro`, mude a condição para nunca ser verdadeira (`if (false)`). A alocação some? E se o campo `contador` for lido apenas dentro do `if`?
2. Aumente `Vec2` para oito campos `double`. O scalar replacement continua acontecendo? Há um limite prático?
3. Troque `Vec2` por um `double[2]` local. Compare com o resultado de objetos e relacione com `EliminateAllocationArraySizeLimit`.
4. Rode `naoEscapa` com `-XX:-EliminateAllocations` (mantendo `DoEscapeAnalysis`). O que muda, e o que isso diz sobre a diferença entre a análise e a otimização que ela habilita?

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### O pool que criou o problema que pretendia resolver

*Processador de mensagens, objetos intermediários de desserialização.*

A equipe identificou muitos objetos intermediários no caminho quente e implementou um pool guardado em `ThreadLocal`. O throughput caiu.

Os objetos originais eram locais ao método de processamento e estavam sendo eliminados por scalar replacement. Guardá-los em um `ThreadLocal` os tornou **GlobalEscape** — alocação obrigatória — e ainda acrescentou o custo de pegar e devolver do pool.

**Correção:** reverter. E, antes de qualquer otimização de alocação seguinte, medir `gc.alloc.rate.norm` para saber se havia alocação para eliminar.

> **Insight:** o erro não foi o pool em si — pools são a ferramenta certa para objetos grandes ou de construção cara (Tabela 1.4.2-5). O erro foi **otimizar sem medir**, e a medição que faltava custava um comando. É o Módulo 1.1.1 aplicado a alocação.

### A fronteira que não foi atravessada

*Serviço de recomendações, método quente identificado por profiling.*

Um método do caminho crítico chamava outro que estava logo acima do limite de inlining. A saída de `PrintInlining` mostrava um `too big` naquela chamada.

A consequência não era o custo da chamada. Era que o objeto de contexto, passado para o método não embutido, virava **ArgEscape** — e com ele todos os objetos intermediários que dependiam daquela fronteira ser atravessada passaram a ser alocados.

**Correção:** extrair do método chamado o código de casos de borda, deixando o caminho comum abaixo do limite. Ambos passaram a ser embutidos, o contexto voltou a NoEscape, e a alocação caiu.

**Lição metodológica:** um `too big` no caminho quente não custa uma chamada — custa toda a cadeia de otimizações que dependia daquela fronteira. Refatore o caminho comum para caber, em vez de aumentar o limite globalmente.

### O `if` que custou a otimização inteira

*Motor de regras, um caminho de auditoria raramente exercitado.*

Uma versão nova acrescentou um registro de auditoria a um método quente: em uma condição rara, o objeto de contexto era adicionado a uma lista para inspeção posterior. A condição era verdadeira em uma fração desprezível das execuções.

A taxa de alocação subiu de forma desproporcional à frequência da condição, e o throughput caiu.

**Causa:** a análise do C2 é insensível a fluxo. O objeto escapando em um caminho o torna escapante em **todos**, e a alocação passou a acontecer em 100% das execuções por causa de um ramo que quase nunca é tomado.

**Correção:** mover a construção do objeto para dentro do ramo raro, de modo que o caminho comum não crie nada que escape. É a mesma reescrita que o Partial Escape Analysis do Graal faria automaticamente — feita à mão, porque o C2 não a faz.

---

## 9. Anti-patterns

### Anti-pattern 1 — Quebrar métodos "para evitar chamadas"

Métodos pequenos são embutidos. Dividir um método grande em vários pequenos costuma **melhorar** o resultado, porque cada parte fica mais facilmente embutível e o caminho comum encolhe.

### Anti-pattern 2 — Pool de objetos pequenos

Guardar o objeto em um pool o torna escapante e força a alocação que não existiria. Pools servem a objetos grandes ou de construção cara — e mesmo aí, medindo, porque o pool tem custo próprio.

### Anti-pattern 3 — Confiar na escape analysis sem verificar

A análise é insensível a fluxo e descarta a maior parte dos candidatos. "O JIT resolve" é tão pouco verificável quanto "alocação é cara". Um `-prof gc` responde em um comando.

### Anti-pattern 4 — Fazer um objeto escapar em um caminho raro

Uma linha em um ramo improvável desliga a otimização para todas as execuções. Se precisar reter o objeto em um caso excepcional, **construa-o dentro do caso**.

### Anti-pattern 5 — Call sites megamórficos em caminhos críticos

Três ou mais tipos concretos eliminam o inlining, e com ele a escape analysis naquele trecho. O custo aparece longe do call site, no que deixou de ser otimizado.

### Anti-pattern 6 — Capturar objetos em lambdas de caminho quente

```java
// A lambda captura p — o objeto passa a poder escapar com ela
Point p = new Point(x, y);
Supplier<Double> s = () -> p.magnitude();

// Capturar primitivos não cria essa dependência
Supplier<Double> s = () -> Math.sqrt(x * x + y * y);
```

### Anti-pattern 7 — Esperar que reflexão preserve a otimização

Um objeto passado a `Method.invoke()` escapa, independentemente do que o método faça. O compilador não tem como provar o contrário.

---

## 10. Checklist Operacional

### Verificação

- [ ] `DoEscapeAnalysis`, `EliminateAllocations` e `EliminateLocks` confirmados como `true` em produção
- [ ] Nenhuma flag desligando essas otimizações herdada de script antigo
- [ ] Para cada caminho quente relevante: `gc.alloc.rate.norm` conhecido, não suposto

### Ao investigar alta taxa de alocação

- [ ] `jdk.ObjectAllocationSample` para identificar os tipos mais alocados
- [ ] Para cada um: o objeto **deveria** ser local? é retornado, guardado, ou vai para outra thread?
- [ ] Algum caminho **raro** faz ele escapar? (a causa mais fácil de não enxergar)
- [ ] `-XX:+PrintInlining`: há `too big` ou `megamorphic` na cadeia?
- [ ] Comparação com `-XX:-DoEscapeAnalysis` para quantificar o que a análise está de fato entregando

### Antes de "otimizar" alocação

- [ ] A alocação foi **medida**, não inferida do código
- [ ] O objeto é grande ou de construção cara? Se não, o reuso manual provavelmente piora
- [ ] Existe baseline anterior à mudança, com a mesma carga
- [ ] Após a mudança, a **mesma** métrica foi medida de novo

---

## 11. Deep Dive

### Reflexão e handles

```java
Point p = new Point(x, y);
Method m = Point.class.getMethod("magnitude");
return (Double) m.invoke(p);      // p escapa
```

O compilador não consegue provar o que `invoke` faz com `p`. Mesmo sendo semanticamente idêntico à chamada direta, o objeto é tratado como escapante — e há ainda a alocação dos objetos internos da própria API de reflexão.

`MethodHandle` com `Lookup` constante tem chance melhor: quando o handle é uma constante que o JIT consegue resolver, a chamada pode ser embutida e a fronteira desaparece. É a diferença entre frameworks que geram código e frameworks que refletem em runtime — e o motivo de vários geradores de mapeamento existirem.

### Lambdas e captura

Uma lambda que captura variáveis cria um objeto para carregá-las. Se a lambda não escapa do método, esse objeto é candidato à eliminação como qualquer outro; se ela é armazenada ou enviada a outra thread, tudo o que ela capturou escapa junto.

Capturar **primitivos** é seguro: o valor é copiado, e não há referência a manter viva.

### Arrays

Arrays também podem ser eliminados, com uma restrição adicional de tamanho:

```bash
java -XX:+PrintFlagsFinal -version | grep EliminateAllocationArraySizeLimit
# default: 64 elementos
```

Acima desse limite, o array é alocado mesmo sem escapar. Abaixo dele, valem as mesmas regras dos objetos — inclusive a insensibilidade a fluxo. Passar o array para um método não embutido o torna **ArgEscape**, o que impede o scalar replacement (mas ainda permite lock elision, que não se aplica a arrays).

### Caches de tipo em call sites

O estado de um call site é uma propriedade **do processo**, não da thread. Se qualquer thread introduz um tipo novo naquele ponto, o código compilado que dependia do perfil anterior é invalidado para todos.

É o que torna o polimorfismo em caminhos críticos uma decisão arquitetural e não local: adicionar uma implementação em um módulo pode degradar um caminho quente em outro, sem que nada no código do segundo tenha mudado.

### Por que o Partial EA importa

Recapitulando a Seção 3 com o que a Seção 4 acrescentou: o C2 descarta a maior parte dos candidatos porque decide uma única vez por objeto, para o método inteiro. O Graal decide **por caminho**, materializando o objeto apenas onde ele realmente escapa.

Isso não significa que o Graal seja sempre melhor — ele paga mais tempo de compilação, e o C2 é mais maduro em muitos outros aspectos. Significa que, para código com ramos raros que retêm objetos, os dois compiladores produzem resultados qualitativamente diferentes, e a diferença é previsível a partir da forma do código.

---

## 12. Exercícios

### Básico

**B1 — A otimização existe**

Complete a tabela da Seção 7 para `naoEscapa` e `naoEscapaSemEA`. Qual a diferença em `gc.alloc.rate.norm` e em throughput? O que o valor de 32 bytes por operação confirma sobre o `Vec2`?

**B2 — A otimização falha**

Compare `escapaEmCaminhoRaro` com `naoEscapa` e com `escapaSempre`. Com que frequência o objeto escapa? Com que frequência ele é alocado? Explique a diferença.

**B3 — Contando objetos**

`cadeiaDeObjetos` cria três `Vec2` no código-fonte. Quantos aparecem em `gc.alloc.rate.norm`? O que isso diz sobre contar alocações lendo o código?

---

### Intermediário

**I1 — Recuperando o inlining**

Com `-XX:+PrintInlining`, encontre um `too big` em um caminho quente. Calcule o tamanho do método em bytecode, refatore extraindo o caminho raro, e confirme que passou a ser embutido. A alocação mudou junto?

**I2 — O custo do polimorfismo sobre a alocação**

Construa um benchmark com uma interface e um, dois e cinco implementadores em um call site quente, onde o método chamado recebe um objeto local. Meça throughput **e** `gc.alloc.rate.norm` nos três casos. Por que a alocação muda, se o código que aloca não mudou?

**I3 — Alocação em produção**

Com `jdk.ObjectAllocationSample`, identifique os tipos mais alocados de uma aplicação sob carga. Para os três primeiros, classifique: deveria ser local? escapa por qual motivo? é candidato a correção ou é alocação legítima?

---

### Avançado

**A1 — Reescrevendo à mão o que o Partial EA faria**

Pegue o `escapaEmCaminhoRaro` e reescreva-o de modo que o caminho comum não crie nada que escape. Meça antes e depois. Explique por que a reescrita funciona no C2 e por que o Graal não precisaria dela.

**A2 — Os limites do scalar replacement**

Determine experimentalmente até que ponto o scalar replacement se sustenta: aumente o número de campos do objeto, aninhe objetos dentro de objetos, e depois use arrays de tamanhos crescentes. Onde estão as fronteiras, e quais são configuráveis?

**A3 — Reflexão, handles e código gerado**

Compare três implementações da mesma operação: chamada direta, `Method.invoke`, e `MethodHandle` com lookup constante. Meça throughput e `gc.alloc.rate.norm`. Qual delas preserva o comportamento da chamada direta, e o que explica o resultado?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** `naoEscapa` deve mostrar `gc.alloc.rate.norm` próximo de **zero** e throughput sensivelmente maior; `naoEscapaSemEA` deve mostrar cerca de **32 bytes por operação**. Os 32 bytes confirmam a aritmética do Módulo 1.2.1: header de 12 bytes mais dois `double` de 8 = 28, alinhado para 32. *O que a comparação prova:* a diferença entre os dois não é o custo de alocar — é o custo de **existir**. Com a análise ligada, não há objeto: os campos viram variáveis, e o código gerado é equivalente a ter escrito `Math.sqrt(x*x + y*y)` diretamente. Note que a diferença de throughput costuma ser maior do que o custo de uma alocação em TLAB sugeriria (Módulo 1.2.1), porque a eliminação do objeto também remove leituras de campo e abre caminho para outras otimizações.

**B2:** O objeto escapa em **1 execução a cada 8.192** (a máscara `0x2FFF` cobre 8.192 valores) e é alocado em **todas**. `escapaEmCaminhoRaro` deve mostrar `gc.alloc.rate.norm` praticamente idêntico ao de `escapaSempre`. *Explicação:* a escape analysis do C2 é **insensível a fluxo** — ela não decide por caminho de execução, decide por objeto, uma vez, para o método inteiro. Basta existir **um** caminho em que o objeto escapa para que ele seja classificado como escapante em todos, inclusive nos 99,99% em que comprovadamente não escaparia. É a limitação que descarta cerca de 80% dos candidatos no HotSpot, e é a razão de o Graal implementar Partial Escape Analysis. A consequência prática é forte: uma linha de auditoria, log ou cache em um ramo raro pode custar a otimização inteira de um método quente.

**B3:** Provavelmente **zero**, se todos os métodos envolvidos foram embutidos. Os três `Vec2` — os dois construídos diretamente e o intermediário devolvido por `mais()` — são todos locais e nenhum escapa, então todos podem ser decompostos. *O que isso diz:* **contar alocações lendo o código-fonte não funciona**, nos dois sentidos. Aqui, três `new` viram zero alocações; no `escapaEmCaminhoRaro`, um `new` que "quase nunca" escapa vira uma alocação a cada execução. A única forma de saber é medir `gc.alloc.rate.norm` — e é por isso que este número, e não a leitura do código, é o que deve guiar qualquer decisão sobre alocação.

**I1:** Localize na saída de `-XX:+PrintInlining` uma linha `too big` em método do caminho quente. O tamanho em bytecode aparece na própria linha. *Refatoração:* extraia do método o que é raro — validação de casos de borda, tratamento de erro, logging — mantendo no corpo apenas o caminho comum, de modo que ele caia abaixo de `FreqInlineSize` (ou de `MaxInlineSize`, se o método não for quente o bastante). *A alocação mudou junto?* Frequentemente **sim**, e essa é a parte interessante: ao atravessar a fronteira, objetos que eram ArgEscape (porque eram passados ao método não embutido) podem voltar a ser NoEscape. O ganho, portanto, não é o da chamada eliminada — é o da cadeia de otimizações reaberta. Confirme os dois efeitos separadamente: `PrintInlining` para o inlining, `-prof gc` para a alocação.

**I2:** Com um implementador, o call site é monomórfico: o C2 devirtualiza, embute o alvo, e o objeto local passado a ele pode permanecer NoEscape — `gc.alloc.rate.norm` próximo de zero. Com dois, ainda há inlining de ambos os ramos, e o resultado costuma ser parecido. Com cinco, o call site vira **megamórfico**: o C2 emite dispatch por tabela e **não embute nada**. *Por que a alocação muda se o código que aloca não mudou:* porque sem inlining o método chamado é uma caixa opaca, e o objeto passado a ele vira **ArgEscape** — o que impede scalar replacement. A alocação reaparece não porque o código de alocação mudou, mas porque a fronteira que a análise precisava atravessar deixou de ser atravessável. É a demonstração mais direta de que inlining e escape analysis são a mesma investigação.

**I3:** Use `jfr print --events jdk.ObjectAllocationSample` e agregue por `objectClass`, somando `weight` — o evento é amostrado com throttling, então o peso é estimativa de bytes. *Classificação para os três primeiros:* (a) **deveria ser local?** — se o tipo é um DTO intermediário, um wrapper ou um builder, provavelmente sim; se é entidade de domínio guardada em cache, não; (b) **escapa por quê?** — verifique retorno, armazenamento em campo, envio a outra thread, e especialmente **ramos raros** que retêm o objeto; (c) **é corrigível?** — arrays de I/O e buffers acima de 64 elementos não são candidatos a scalar replacement independentemente do escape, e a correção ali é reuso ou streaming, não escape analysis. O erro comum neste exercício é assumir que todo tipo no topo da lista é um problema: alocação legítima de objetos que genuinamente precisam existir é o caso normal, e o alvo são os que **deveriam** ter sido eliminados e não foram.

**A1:** A reescrita move a construção para dentro do ramo raro:

```java
public void semEscapeNoCaminhoComum(Blackhole bh) {
    double m = Math.sqrt(x * x + y * y);       // o caminho comum não cria nada
    if ((contador++ & 0x2FFF) == 0) {
        Vec2 v = new Vec2(x, y);                // criado SÓ onde precisa escapar
        lista.add(v);
        if (lista.size() > 64) lista.clear();
    }
    bh.consume(m);
}
```

*Por que funciona no C2:* não existe mais um único objeto que escapa em algum caminho — existe um objeto criado exclusivamente no caminho em que ele escapa. A análise, ainda insensível a fluxo, não tem o que descartar no caminho comum, porque ali não há alocação alguma. *Por que o Graal não precisaria:* o Partial Escape Analysis decide **por caminho** — ele materializaria o objeto apenas no ramo raro e o manteria decomposto no comum, produzindo automaticamente o efeito que aqui foi obtido reescrevendo o código. A lição prática: quando o C2 é o compilador, a forma do código precisa refletir a estrutura de escape que você quer, porque o compilador não a infere por caminho.

**A2:** *Campos:* aumentar o número de campos primitivos costuma manter o scalar replacement por um bom tempo — cada campo vira uma variável, e o limite prático é a pressão de registradores, que faz o alocador derramar para a pilha sem que o objeto reapareça. *Aninhamento:* objetos dentro de objetos podem ser eliminados em cadeia, **desde que todos sejam NoEscape** e todos os construtores e acessos tenham sido embutidos — é aqui que `MaxInlineLevel` passa a importar, porque um nível de aninhamento a mais pode estourar a profundidade e reabrir uma fronteira. *Arrays:* a fronteira é explícita e configurável — `EliminateAllocationArraySizeLimit`, default 64 elementos. Acima disso o array é alocado mesmo sem escapar. *Fronteiras configuráveis:* `EliminateAllocationArraySizeLimit`, `MaxInlineSize`, `FreqInlineSize` e `MaxInlineLevel`. Todas mexíveis, todas com efeito colateral no Code Cache (Módulo 1.4.1) — e nenhuma que deva ser alterada sem antes esgotar a reescrita do código.

**A3:** *Resultado esperado:* a chamada direta é a referência, com alocação eliminada. `Method.invoke` é a pior das três em ambas as métricas: o objeto passa a escapar — o compilador não consegue provar o que `invoke` faz com ele — e há alocação adicional dos objetos internos da API (array de argumentos, boxing dos parâmetros e do retorno). `MethodHandle` com lookup **constante** tende a recuperar boa parte do comportamento da chamada direta: quando o handle é uma constante que o JIT consegue resolver em tempo de compilação, a chamada é embutida como qualquer outra, e a fronteira desaparece. *O que explica:* a diferença não é "reflexão é lenta" — é que reflexão é **opaca** para o compilador, enquanto um `MethodHandle` constante é transparente. Se o handle vier de um campo não-final ou for escolhido em runtime, a vantagem some, e o resultado se aproxima do `invoke`. É por isso que bibliotecas que geram código em tempo de build superam as duas: elas não pedem ao compilador que prove nada.

</details>

---

## 13. Resumo Executivo

- **Inlining é a porta de entrada da escape analysis.** Um método não embutido é uma caixa opaca, e o objeto que atravessa essa fronteira precisa ser alocado. `too big` no caminho quente não custa uma chamada — custa a cadeia inteira de otimizações.
- **A JVM não aloca objetos na stack.** O HotSpot faz **scalar replacement**: o objeto é decomposto em variáveis e deixa de existir. Não é o mesmo que movê-lo para outra região de memória, e essa distinção muda o que você espera medir.
- **A análise é insensível a fluxo, e isso é a limitação central:** se o objeto escapa em **um** caminho, é tratado como escapante em **todos**. Cerca de 80% dos métodos candidatos são descartados por essa razão. Um `if` raro desliga a otimização para 100% das execuções.
- **ArgEscape não permite scalar replacement** — apenas lock elision, porque o objeto não escapou da thread. Não existe "scalar replacement parcial" no C2.
- **`gc.alloc.rate.norm` é a métrica que responde à pergunta.** Ela é praticamente binária: ou a alocação some, ou aparece inteira. Se você espera zero e vê o tamanho do objeto, algo o fez escapar.
- **Reuso manual de objetos pequenos costuma piorar:** guardar o objeto em um pool o torna escapante e força a alocação que não existiria. Pools servem a objetos grandes ou de construção cara.
- **Megamórfico custa pela otimização perdida, não pelo dispatch:** três ou mais tipos eliminam o inlining, e sem inlining não há escape analysis naquele trecho.
- **Reflexão é opaca, não apenas lenta.** Um objeto passado a `Method.invoke` escapa porque o compilador não consegue provar o contrário. `MethodHandle` constante é transparente e pode preservar o comportamento.
- **Arrays têm um limite explícito:** acima de `EliminateAllocationArraySizeLimit` (64 por default) não há scalar replacement, escape ou não.
- **O Partial Escape Analysis do Graal existe exatamente para a limitação de fluxo** — decide por caminho em vez de por método. O Graal **saiu do JDK** com a JEP 410 (JDK 17); usá-lo exige a distribuição GraalVM.
- **Os dois erros são simétricos:** "alocação é cara, evite objetos" e "o JIT resolve, pode alocar à vontade" são igualmente não verificados. A postura defensável é medir — e a medição custa um comando.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.5.1

Os módulos 1.4.x trataram do JIT otimizando código sequencial: embutindo, especulando, eliminando. Todas essas otimizações **reordenam e removem operações**. O **Módulo 1.5.1 — JMM Foundations: Happens-Before, Visibilidade e `volatile`** responde à pergunta que isso levanta: com múltiplas threads, o que o compilador ainda tem permissão de fazer?

### O que você aprenderá

- O Java Memory Model como contrato: o que uma thread tem garantia de enxergar do que outra escreveu.
- A relação *happens-before* e as construções que a estabelecem.
- `volatile`: o que garante, o que não garante, e o que custa.
- Data races — por que são um problema de **especificação**, não apenas de temporização.
- Por que a escape analysis pressupõe confinamento à thread, e o que acontece quando esse pressuposto cai.

### Evolução de conhecimento

**Tabela 1.4.2-6 — Do código sequencial ao concorrente**

| Conceito em 1.4.2 | Como evolui em 1.5.1 |
|---|---|
| Lock elision remove `synchronized` | O que `synchronized` garante quando **não** pode ser removido |
| O C2 reordena livremente no Sea of Nodes | O JMM define os limites dessa liberdade com mais de uma thread |
| NoEscape pressupõe confinamento à thread | Publicação segura: como um objeto atravessa a fronteira corretamente |
| Especulação e deoptimização | Race condition como a "surpresa" que o JMM formaliza e proíbe |
| `gc.alloc.rate.norm` para verificar o compilador | jcstress para verificar concorrência |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Aleksey Shipilëv — *JVM Anatomy Quark #18: Scalar Replacement* | Blog | O mecanismo exato do scalar replacement, com metodologia reproduzível — e a distinção contra stack allocation. |
| Aleksey Shipilëv — *JVM Anatomy Quark #19: Lock Elision* e *#1: Lock Coarsening and Loops* | Blog | As duas otimizações de lock da Seção 4, medidas em vez de afirmadas. |
| Aleksey Shipilëv — *JVM Anatomy Quark #16: Megamorphic Virtual Calls* | Blog | O custo real do polimorfismo em call site quente. |
| Lukas Stadler, Thomas Würthinger, Hanspeter Mössenböck — "Partial Escape Analysis and Scalar Replacement for Java" (CGO 2014) | Paper | A análise sensível a fluxo que o C2 não faz, pelos autores da implementação do Graal. |
| Charlie Gracie — "Current state of JVM Escape Analysis and downstream optimizations" (Jfokus 2020) | Talk | A fonte do dado de que a maior parte dos candidatos é descartada, e por quê. |
| JEP 410 — "Remove the Experimental AOT and JIT Compiler" | JEP | Por que experimentar Partial EA hoje exige a distribuição GraalVM. |
| OpenJDK source — `escape.cpp`, `c2_globals.hpp` | Código | A implementação do Connection Graph e os defaults que governam os limites da Seção 3. |
