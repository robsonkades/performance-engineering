# Módulo 1.4.1 — Como o JIT Funciona: Interpreter → C1 → C2, Tiered Compilation e Code Cache

> **Pré-requisitos:** [Módulo 1.2.1 — Mapa da JVM], [Módulo 1.3.1 — GC Foundations]
> **Tempo estimado:** 3 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Uma equipe migrou um serviço para Kubernetes e passou a fazer deploys várias vezes por dia. A cada rollout, os primeiros minutos de cada pod novo apresentavam latência muito acima do SLO — o suficiente para o `readinessProbe` liberar tráfego para uma instância que ainda não conseguia atendê-lo, provocando erros em cascata e, em alguns casos, um ciclo de reinício.

A investigação inicial foi para os lugares habituais: pool de conexões frio, cache vazio, DNS. Todos contribuíam, mas nenhum explicava a magnitude nem a forma da curva — a latência não caía de degrau quando o cache aquecia, caía **gradualmente ao longo de milhares de requisições**.

A causa era o JIT. Nos primeiros minutos, o código do caminho crítico ainda estava sendo interpretado ou executando em compilação intermediária, e o compilador otimizador só entra em ação depois de acumular evidência suficiente sobre o comportamento real do código.

O ponto do módulo: **a performance de uma aplicação Java é uma função do tempo de execução**, e essa função tem forma conhecida. Quem entende o mecanismo consegue prever a curva, medi-la e encurtá-la. Quem não entende chama de "instabilidade" e adiciona réplicas.

### Por que isso importa

**Tabela 1.4.1-1 — O que degenera sem o modelo**

| Situação | Consequência |
|---|---|
| Benchmark sem warmup | Mede o interpretador e conclui que "Java é lento" — o erro mais comum em comparações entre linguagens |
| Deploy sem janela de aquecimento | Tráfego liberado para instância fria; erros e reinícios em cascata |
| Code Cache esgotado | O JIT **para de compilar em silêncio**; a aplicação degrada sem exceção, sem alerta, e não se recupera sem restart |
| Polimorfismo introduzido em caminho quente | Deoptimização e perda permanente de uma otimização especulativa |
| Escalonamento horizontal como resposta | Mais réplicas frias resolvem menos que uma réplica aquecida — e custam mais |

### Sintomas comuns

- Latência alta apenas nos primeiros minutos após deploy ou restart, caindo gradualmente.
- Throughput que degrada ao longo de semanas e volta ao normal com restart.
- Benchmark local que não reproduz o desempenho de produção — em nenhuma das duas direções.
- Uma mudança pequena de código (uma nova implementação de interface) derrubando o throughput de forma desproporcional.

---

## 2. Fundamentos Conceituais

### O problema que o JIT resolve

Compilar antecipadamente exige decidir sem informação: o compilador não sabe quais tipos concretos vão aparecer, quais ramos serão tomados, nem quais métodos serão quentes. Interpretar não exige decidir, mas é lento.

A JVM escolhe um terceiro caminho: **começa interpretando, observa, e compila com base no que observou**. Isso permite otimizações que um compilador estático não pode fazer com segurança — e é por isso que código Java aquecido pode competir com código nativo, apesar da desvantagem inicial.

O preço é que a performance passa a depender do tempo, e o "estado quente" precisa ser conquistado a cada início de processo.

### Os cinco níveis de execução

**Tabela 1.4.1-2 — Níveis de tiered compilation**

| Nível | Executor | Profiling | Velocidade relativa | Papel |
|---|---|---|---|---|
| **0** | Interpretador | Contadores de invocação e de backedge | O mais lento | Ponto de partida de todo método |
| **1** | C1 | **Nenhum** | Rápido — o C1 mais veloz | **Terminal**: método trivial, que não compensa perfilar |
| **2** | C1 | Limitado | Um pouco mais lento que o nível 1 | Ponte usada quando a fila do C2 está longa |
| **3** | C1 | **Completo** (popula o MDO) | **O mais lento dos níveis C1** | Coleta os dados que o C2 vai consumir |
| **4** | C2 | Consome o MDO | O mais rápido | Destino do código genuinamente quente |

> **Insight:** a linha do nível 3 é a que mais surpreende. O código com profiling completo é **mais lento** que o código C1 sem profiling, porque cada ramo e cada chamada atualizam contadores no `MethodData`. Isso não é desperdício: é o preço dos dados que permitem ao C2 fazer apostas. A JVM aceita executar mais devagar por um período para poder executar muito mais rápido depois — e entender esse investimento é entender por que "aquecer" leva tempo.

### O grafo de transições — que não é uma escada

**Figura 1.4.1-1 — Caminhos entre níveis**

```
                      ┌──────────────────┐
                      │   0  interpretador│
                      └──┬────────┬───────┘
          método trivial │        │ caminho comum
                         ▼        ▼
              ┌──────────────┐  ┌────────────────────┐
              │ 1  C1 s/ prof│  │ 3  C1 profiling     │◄────┐
              │  (TERMINAL)  │  │    completo         │     │
              └──────────────┘  └────────┬───────────┘     │
                      ▲                  │                  │
                      │ C2 recusa        │ quente o bastante│
                      │ (trivial)        ▼                  │
                      │         ┌──────────────┐            │
                      └─────────┤  4     C2    │            │
                                └──────┬───────┘            │
                                       │ deoptimização      │
                                       └────────────────────┘

         Quando a fila do C2 está longa:  0 → 2 → 3 → 4
         (nível 2 perfila menos e compila mais rápido, para não travar o startup)
```

> **Armadilha:** é comum ver o pipeline desenhado como uma escada `0→1→2→3→4`, em que todo método sobe degrau por degrau. **Não é assim.** O caminho normal é `0→3→4`. O **nível 1 é um destino final**, não um degrau: métodos triviais — getters, delegações de uma linha — vão para lá e ficam, porque perfilá-los custaria mais do que renderia. Um método no nível 1 não coleta perfil e, portanto, não tem como ser promovido ao nível 4. Confundir isso leva a interpretar errado a saída de `PrintCompilation` no laboratório da Seção 7.

### Por que o JIT vence um compilador estático em alguns casos

- **Devirtualização especulativa:** se um call site só viu `ArrayList` nas últimas dezenas de milhares de execuções, o C2 gera chamada direta com um guarda, eliminando o dispatch virtual.
- **Perfil de ramos:** um `if` que é verdadeiro quase sempre tem o caminho raro movido para fora do fluxo principal, melhorando a densidade do código quente.
- **Inlining guiado por frequência:** o que é chamado muito é embutido; o que é chamado pouco, não. Um compilador estático precisa decidir isso por heurística de tamanho.

Nenhuma dessas informações existe em tempo de compilação estática. Em troca, o JIT precisa **conquistá-las em runtime** — daí o custo de aquecimento.

---

## 3. Base Teórica

### O template interpreter

O HotSpot não interpreta com um laço `switch`. No startup, ele **gera** um trecho de código nativo para cada bytecode — o *template* — e a execução salta de template em template. É consideravelmente mais rápido que um interpretador ingênuo, e ainda assim ordens de grandeza mais lento que código compilado.

Durante a interpretação, três tipos de dado são coletados: contadores de invocação (o método está quente?), contadores de backedge (há um laço quente aqui?) e perfis de tipo (quais classes concretas passaram por este ponto?).

### C1: rápido, e às vezes definitivo

O objetivo do C1 é produzir código razoável **depressa**. Ele faz otimizações locais — propagação de constantes, eliminação de subexpressões, inlining de métodos óbvios — e não tenta análises globais caras.

O detalhe que importa é que o C1 opera em três modos, correspondentes aos níveis 1, 2 e 3, que diferem apenas em **quanta instrumentação de profiling ele injeta**. É a mesma engenharia gerando código mais rápido ou mais informativo, conforme o papel que aquele método vai cumprir.

### C2: o compilador otimizador

O C2 consome o perfil e gera o código final. Suas três alavancas principais:

**Inlining** — substituir a chamada pelo corpo do método:

```java
int result = calculate(x);
// vira, se calculate() for pequeno e quente:
int result = x * x + 2 * x + 1;
```

**Escape analysis** — se um objeto não escapa do escopo, seus campos podem virar variáveis, e a alocação desaparece:

```java
Point p = new Point(x, y);
return p.x + p.y;      // o C2 pode não alocar nada
```

**Especulação** — apostar no que o perfil mostrou, com um guarda para o caso contrário. É o que habilita a devirtualização e a maior parte do ganho real.

> **Insight:** o inlining é frequentemente chamado de "a otimização mais importante", e a razão não é o ganho direto de eliminar um frame de chamada — que é modesto. É que o inlining **torna as outras otimizações possíveis**: com caller e callee no mesmo bloco, o C2 consegue propagar constantes entre eles, eliminar código morto que só é morto naquela combinação, e provar que um objeto não escapa. Sem inlining, cada método é uma caixa opaca. O Módulo 1.4.2 desenvolve isso.

### Deoptimização

Quando a aposta falha — aparece um segundo tipo concreto num call site monomórfico, por exemplo —, a execução atinge o guarda e a JVM precisa desfazer a otimização:

```
1. A execução chega ao guarda (uncommon trap)
2. O nmethod compilado é marcado como não-utilizável (not-entrant)
3. O estado da execução é reconstruído em termos de bytecode
4. A execução prossegue no interpretador, a partir do ponto exato
5. O método é reperfilado e recompilado com a informação nova
```

```bash
-Xlog:deoptimization=info:file=deopt.log:time,uptime
jfr print --events jdk.Deoptimization rec.jfr
```

O passo 3 é a parte notável da engenharia: a JVM consegue mapear o estado de um código nativo agressivamente otimizado de volta para o modelo de execução do bytecode. É isso que permite especular sem perder correção.

Deoptimizações isoladas são normais e baratas. Deoptimizações **recorrentes** no mesmo ponto indicam que o perfil não é estável — e aí a especulação é custo puro.

### Code Cache

O código compilado vive em uma região de memória executável, fora do heap (Módulo 1.2.1). Se ela esgota:

```
CodeCache is full. Compiler has been disabled.
```

> **Armadilha:** esse é o modo de falha mais traiçoeiro do JIT. Não há exceção, não há OOM, nenhum health check falha. O que acontece é que **o JIT desliga e não volta**: métodos já compilados continuam rápidos, métodos novos passam a rodar interpretados, e a degradação é parcial, progressiva e permanente até o restart. Uma equipe pode passar semanas atribuindo isso a "carga crescente".

### OSR: compilar um método que já está executando

Um laço com milhões de iterações dentro de um método que ainda não retornou nunca acionaria os contadores de invocação. O **On-Stack Replacement** resolve isso: o JIT compila uma versão cujo ponto de entrada é o **meio** do método, no início do laço, e substitui o frame em execução.

Na saída de `-XX:+PrintCompilation`, OSR aparece com `%` e com o offset do bytecode:

```
1234  123 %     4  lab/MathService::heavyLoop @ 15 (234 bytes)
           ↑          ↑                        ↑
           OSR        nível 4                  entrada no bytecode 15
```

---

## 4. Funcionamento na JVM

### MethodData: onde o perfil vive

Cada método suficientemente executado ganha um `MethodData` (MDO), alocado no **Metaspace** — não no heap.

```
MDO de OrderService::process
  ├── contador de invocações
  ├── contador de backedges
  ├── perfil de tipo no call site @12
  │      ArrayList   (esmagadora maioria)
  │      LinkedList  (raríssimo)
  └── perfil de ramo @28
         tomado: quase sempre / não tomado: raro
```

> **Insight:** o MDO vive no Metaspace, o que o conecta ao Módulo 1.2.1 de um jeito não óbvio: **perfis de método consomem Metaspace**, e uma aplicação com dezenas de milhares de métodos quentes paga por isso fora do `-Xmx`. É uma das parcelas do "JVM interna" no orçamento de memória do container.

É lendo esse objeto que o C2 decide gerar chamada direta para `ArrayList` com um guarda, em vez de dispatch virtual.

### Threads de compilação

A compilação acontece **em background**, em pools separados para C1 e C2, dimensionados a partir do número de processadores disponíveis (`-XX:CICompilerCount`). A fila do C2 é o gargalo durante o startup: quando muitos métodos ficam quentes ao mesmo tempo, eles esperam — e é justamente por isso que existe o nível 2, que perfila menos e libera a fila mais depressa.

```bash
jcmd <PID> Compiler.queue      # o que está compilando e o que está esperando
```

Uma fila do C2 persistentemente longa em regime estacionário — não no startup — é sinal de que algo está forçando recompilação contínua, tipicamente deoptimização recorrente.

### Como o código compilado entra em uso

```
1. O código nativo é gravado no Code Cache
2. O ponto de entrada do método passa a apontar para ele, atomicamente
3. Novas execuções entram no código compilado
4. Execuções já em andamento terminam no código antigo
```

O passo 4 é o motivo de OSR existir: sem ele, uma execução longa nunca se beneficiaria da compilação que aconteceu enquanto ela rodava.

### Code Cache segmentado

Desde o JDK 9, o Code Cache é dividido por natureza do código:

```
non-nmethods   stubs, adaptadores, buffers do runtime
profiled       código C1 com profiling (níveis 2 e 3)
non-profiled   código C1 sem profiling (nível 1) e código C2 (nível 4)
```

A segmentação melhora a localidade no cache de instruções da CPU: o código quente do C2 fica agrupado, sem stubs e código instrumentado intercalados.

> **Armadilha:** cada segmento tem seu próprio limite. `CodeCache is full` pode significar que **um segmento** esgotou enquanto os outros têm espaço de sobra — e nesse caso aumentar `ReservedCodeCacheSize` ajuda apenas indiretamente. Confira a ocupação por segmento antes de escolher o ajuste:

```bash
jcmd <PID> Compiler.codecache
```

### Intrinsics

Alguns métodos não são compilados a partir do seu bytecode: o JIT os reconhece e emite uma implementação própria, escrita à mão para a arquitetura alvo.

**Tabela 1.4.1-3 — Exemplos de intrínsecos**

| Método | O que o JIT emite |
|---|---|
| `System.arraycopy` | Cópia vetorizada, escolhida conforme o tipo e o alinhamento |
| `Math.sqrt`, `Math.min`, `Math.max` | Instrução de máquina correspondente |
| `String.equals`, `String.indexOf`, `String.compareTo` | Comparação vetorizada |
| `Integer.bitCount`, `Long.numberOfTrailingZeros` | Instruções dedicadas da CPU |
| `Object.hashCode` (identidade) | Caminho rápido sem chamada ao runtime |

> **Insight:** o conjunto de intrínsecos disponível **depende da CPU**. A JVM detecta as extensões suportadas no startup e escolhe a melhor variante. Isso significa que o mesmo bytecode tem desempenho diferente em máquinas diferentes por razões que não estão no seu código — e é uma das causas de benchmark que não reproduz entre ambientes (Módulo 1.1.1). `Arrays.sort`, apesar da fama, **não** é intrínseco: é biblioteca Java, compilada como qualquer outro código.

### Safepoint polls no código gerado

O C2 insere verificações de safepoint em pontos estratégicos — retornos de método e backedges de laço. O custo é próximo de zero: uma leitura de memória que quase sempre acerta o cache.

> **Específico de versão (JDK 10+):** o problema clássico de "laços contados sem poll de safepoint" foi resolvido pelo **loop strip mining**, que tornou `UseCountedLoopSafepoints` default `true` e envolve laços contados em um laço externo que atinge um safepoint a cada `LoopStripMiningIter` iterações. Recomendar ligar essa flag hoje é recomendar ligar algo que já está ligado — e o TTSP alto que ela supostamente resolveria tem, no baseline, outras causas (Módulo 1.3.2, Seção 8).

---

## 5. Ferramentas e Instrumentação

### `-XX:+PrintCompilation`

```bash
java -XX:+PrintCompilation -cp target/benchmarks.jar lab.TierObserver
```

```
timestamp  id   atributos  nível  método                          tamanho
   1234    123      s        3     lab/Service::process           (45 bytes)
   1240    124      !        4     lab/Service::validate         (120 bytes)
   1250    125      %        4     lab/Worker::run @ 23           (89 bytes)
   1260    126               1     lab/Order::getId                (5 bytes)
   1305    127   made not entrant  lab/Service::process
```

```
Atributos:
  %   OSR — a entrada é no meio do método
  s   método synchronized
  !   tem tratador de exceção
  b   compilação bloqueante
  n   wrapper nativo
  made not entrant / made zombie   o código foi invalidado (deoptimização)
```

> **Insight:** a linha do `getId` acima, compilada no **nível 1**, é a que confirma o modelo da Seção 2: um getter de 5 bytes vai direto para o C1 sem profiling e **fica lá**. Procurar por ele no nível 4 é procurar algo que nunca vai acontecer. E `made not entrant` é a assinatura de deoptimização — se ela reaparece para o mesmo método, você tem perfil instável.

### JFR

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/jit.jfr

jfr print --events jdk.Compilation /tmp/jit.jfr          # cada compilação
jfr print --events jdk.Deoptimization /tmp/jit.jfr       # cada deoptimização e o motivo
jfr print --events jdk.CodeCacheFull /tmp/jit.jfr        # evento único e definitivo
jfr print --events jdk.CompilerStatistics /tmp/jit.jfr   # agregado
```

`jdk.CodeCacheFull` merece o mesmo tratamento que no Módulo 1.3.2: é um evento que ocorre **uma vez** e cujo efeito é permanente. Se ele está na gravação, o diagnóstico está fechado.

### Log de compilação para análise offline

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation -XX:LogFile=/tmp/jit.log \
     -cp target/benchmarks.jar lab.TierObserver
```

O arquivo resultante é XML e alimenta ferramentas de visualização como o **JITWatch**, que apresenta bytecode, código compilado e a árvore de inlining lado a lado. É a ferramenta certa para responder "por que este método não foi embutido".

### Monitorando o Code Cache

```bash
jcmd <PID> Compiler.codecache
```

Exponha a ocupação por segmento como métrica e alerte antes do esgotamento — porque depois dele não há sinal.

---

## 6. Metodologia Prática

### Quanto tempo leva para aquecer

O caminho para o nível 4 exige acumular invocações. Isso transforma "aquecer" em uma conta:

```
Método executado 1× por requisição, a 100 req/s:
  ~15.000 invocações ÷ 100/s ≈ 150 segundos até o C2

A 1.000 req/s: ~15 segundos.
A 10 req/s:    ~25 minutos.
```

> **Insight:** a consequência operacional é contraintuitiva. **Serviços de baixo tráfego aquecem devagar** — e, se além disso escalam para muitas réplicas pequenas, cada uma recebe uma fração do tráfego e nenhuma chega ao nível 4. Distribuir a mesma carga entre mais instâncias pode piorar a latência por essa razão, e nenhuma métrica de CPU vai mostrar isso.

### Encurtando o aquecimento

**Tabela 1.4.1-4 — Estratégias de warm-up**

| Estratégia | O que ataca | Custo |
|---|---|---|
| Tráfego sintético pós-deploy | Acumula invocações antes de liberar tráfego real | Precisa ser representativo, ou aquece o caminho errado |
| `startupProbe` generoso | Impede que tráfego chegue cedo demais | Aumenta o tempo de rollout |
| CDS / AppCDS | Carregamento e verificação de classes | Não ataca a compilação |
| **AOT cache com perfis (JEP 515)** | **Carregamento, ligação e o próprio profiling** | Exige um treino representativo no build |
| CRaC | Restaura um processo já aquecido | Restrições operacionais significativas |

> **Específico de versão (JDK 25):** a **JEP 515 — Ahead-of-Time Method Profiling** grava, durante uma execução de treino, os perfis de execução dos métodos e os armazena no AOT cache. Quando a aplicação roda com o cache, **o JIT parte com perfil já disponível** em vez de precisar coletá-lo, e o C2 pode compilar métodos quentes muito mais cedo. Combinada com a JEP 483 (classes carregadas e ligadas, JDK 24) e a ergonomia de um comando da JEP 514, é a resposta do baseline para exatamente o problema desta seção — e a única da tabela que ataca a fase de profiling. O Módulo 1.2.2 tem o procedimento completo.

```bash
java -XX:AOTCacheOutput=app.aot -cp app.jar com.app.Main   # treino
java -XX:AOTCache=app.aot -cp app.jar com.app.Main         # uso
```

O treino precisa ser **representativo**: perfis colhidos de um caminho de código que produção não exercita valem pouco, e o cache é invalidado em silêncio por mudança de classpath ou de JDK.

### Diagnosticando degradação de JIT

```
Throughput caiu e não volta sem restart
│
├── Code Cache esgotado?         jcmd <PID> Compiler.codecache
│                                 jfr print --events jdk.CodeCacheFull
│      → o evento existe? diagnóstico fechado.
│
├── Deoptimização recorrente?    jfr print --events jdk.Deoptimization
│      → o mesmo método reaparecendo? perfil instável.
│
├── Fila do C2 longa em regime?  jcmd <PID> Compiler.queue
│      → sintoma de recompilação contínua
│
└── Ainda aquecendo?             jdk.Compilation ainda produzindo nível 4?
       → não é degradação: é warm-up mais longo do que se supunha
```

### Flags relevantes

**Tabela 1.4.1-5 — Flags de JIT (defaults do OpenJDK 25)**

| Flag | Default | Quando mexer |
|---|---|---|
| `-XX:+TieredCompilation` | `true` | Praticamente nunca desligar em produção |
| `-XX:ReservedCodeCacheSize` | 240 MB | Se houver `CodeCacheFull`; conferir o segmento antes |
| `-XX:+UseCodeCacheFlushing` | `true` | Confirmar que não foi desligado por alguém |
| `-XX:MaxInlineSize` | 35 bytes | Raramente; aumentar infla o Code Cache |
| `-XX:FreqInlineSize` | 325 bytes | Raramente, e sempre medindo |
| `-XX:CICompilerCount` | derivado das CPUs | Máquinas grandes com startup dominado por compilação |

Confira os valores efetivos no seu runtime, sempre:

```bash
java -XX:+PrintFlagsFinal -version | grep -E "Tiered|CodeCache|Inline|CICompiler"
```

---

## 7. Hands-on / Laboratório

### Objetivo

Ver os níveis de compilação acontecendo, e medir a diferença real entre interpretado, C1 e C2 no mesmo código.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos
RAM:      mínimo 2 GB disponíveis
Tempo:    ~8 min de execução + 60 min de análise
```

Reaproveite o projeto do laboratório 1.1.1 — `pom.xml`, `Dockerfile` e JMH já estão configurados. Crie os arquivos abaixo em `src/main/java/lab/`.

### Parte 1 — Vendo os níveis

**Listing 1.4.1-1 — `src/main/java/lab/TierObserver.java`**

```java
package lab;

public class TierObserver {

    /** Método quente: deve chegar ao nível 4. */
    private static double processar(double[] data) {
        double sum = 0;
        for (double v : data) {
            sum += Math.sqrt(v) * Math.log(v + 1);
        }
        return sum;
    }

    /** Método trivial: deve parar no nível 1 e ficar lá. */
    private static int tamanho(double[] data) {
        return data.length;
    }

    public static void main(String[] args) {
        double[] data = new double[1000];
        for (int i = 0; i < data.length; i++) data[i] = Math.random();

        double acumulado = 0;
        long inicio = System.nanoTime();

        for (int i = 1; i <= 60_000; i++) {
            acumulado += processar(data) / tamanho(data);

            if (i % 10_000 == 0) {
                long ms = (System.nanoTime() - inicio) / 1_000_000;
                System.out.printf("invocação %6d — %5d ms desde o início%n", i, ms);
            }
        }
        System.out.printf("%nacumulado = %.3f%n", acumulado);
    }
}
```

```bash
mvn clean package -q

java -XX:+PrintCompilation -cp target/benchmarks.jar lab.TierObserver \
  2>&1 | grep -E "TierObserver|invocação|acumulado"
```

**O que procurar:**

1. Em qual **nível** cada um dos dois métodos aparece. `processar` deve subir até o 4; `tamanho` deve aparecer no **nível 1 e não sair de lá** — é a confirmação empírica de que o nível 1 é terminal.
2. Se `processar` aparece com `%` (OSR): o laço interno pode ficar quente antes de o método acumular invocações.
3. Os tempos impressos a cada 10.000 invocações: o primeiro bloco deve ser sensivelmente mais lento que os seguintes. Essa é a curva de aquecimento, medida.

### Parte 2 — Quanto vale cada nível

**Listing 1.4.1-2 — `src/main/java/lab/JITWarmupBenchmark.java`**

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;

import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.MILLISECONDS)
@State(Scope.Thread)
public class JITWarmupBenchmark {

    private double[] data;

    @Setup
    public void setup() {
        data = new double[1000];
        for (int i = 0; i < data.length; i++) data[i] = Math.random();
    }

    private double processar() {
        double sum = 0;
        for (double v : data) {
            sum += Math.sqrt(v) * Math.log(v + 1);
        }
        return sum;
    }

    /** Baseline: tiered completo, warmup suficiente para chegar ao C2. */
    @Benchmark
    @Warmup(iterations = 5, time = 2)
    @Measurement(iterations = 5, time = 2)
    @Fork(1)
    public void tieredAquecido(Blackhole bh) { bh.consume(processar()); }

    /** Warmup insuficiente: mede uma mistura de níveis. */
    @Benchmark
    @Warmup(iterations = 1, time = 1)
    @Measurement(iterations = 5, time = 2)
    @Fork(1)
    public void tieredFrio(Blackhole bh) { bh.consume(processar()); }

    /**
     * SEM tiered: tudo vai direto ao C2, pulando o C1.
     * ATENÇÃO: isto NÃO desliga a compilação — só remove os níveis
     * intermediários. O código final ainda é C2.
     */
    @Benchmark
    @Warmup(iterations = 5, time = 2)
    @Measurement(iterations = 5, time = 2)
    @Fork(value = 1, jvmArgsPrepend = {"-XX:-TieredCompilation"})
    public void apenasC2(Blackhole bh) { bh.consume(processar()); }

    /** Interpretado de verdade: -Xint desliga o JIT por completo. */
    @Benchmark
    @Warmup(iterations = 2, time = 2)
    @Measurement(iterations = 3, time = 2)
    @Fork(value = 1, jvmArgsPrepend = {"-Xint"})
    public void interpretado(Blackhole bh) { bh.consume(processar()); }
}
```

```bash
java -jar target/benchmarks.jar JITWarmupBenchmark -rf json -rff /tmp/jit.json
```

> **Armadilha:** `-XX:-TieredCompilation` **não desliga a compilação** — ele remove os níveis intermediários e manda tudo direto ao C2. Um benchmark que chama esse cenário de "sem compilação" mede C2 achando que mede o interpretador, e chega a uma conclusão errada com um número plausível. Para realmente executar sem JIT, é `-Xint`. Os dois cenários existem separadamente acima justamente para tornar a diferença visível.

### Critério de sucesso

Monte a tabela com os seus quatro resultados:

| Cenário | ops/ms | Razão contra `interpretado` |
|---|---|---|
| `interpretado` | | 1× |
| `tieredFrio` | | |
| `apenasC2` | | |
| `tieredAquecido` | | |

- Você localizou `tamanho` no nível 1 e `processar` no nível 4 na Parte 1.
- `tieredAquecido` supera `interpretado` por pelo menos uma ordem de grandeza.
- Você explica por que `apenasC2` e `tieredAquecido` terminam próximos, apesar de caminhos diferentes.

> **Medido:** os números são os que **você** vai obter — não medições pré-colhidas. A relação a observar é de forma: o interpretado deve ficar uma ou duas ordens de grandeza abaixo dos compilados, e os dois cenários que chegam ao C2 devem convergir. Se `tieredFrio` ficar próximo de `tieredAquecido`, seu warmup mínimo já foi suficiente — reduza-o até ver a diferença.

### Exercícios de extensão

1. Rode a Parte 1 com `-XX:-TieredCompilation` e compare em que momento `processar` é compilado. O que mudou no tempo até a primeira compilação, e por quê?
2. Gere um AOT cache com perfis (`-XX:AOTCacheOutput`) a partir da Parte 1 e reexecute com `-XX:AOTCache`. O primeiro bloco de 10.000 invocações ficou mais rápido?
3. Rode com `-XX:ReservedCodeCacheSize=8m` e observe se aparece `CodeCacheFull` no JFR. O que acontece com os tempos impressos depois disso?

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### O primeiro minuto após cada deploy

*API REST, deploys frequentes, Kubernetes.*

Logo após cada rollout, a latência ficava muito acima do SLO por alguns minutos e depois normalizava sozinha. `-XX:+PrintCompilation` mostrou centenas de métodos do caminho crítico progredindo pelos níveis nos primeiros minutos.

O erro operacional que amplificava o problema: o `readinessProbe` respondia em poucos segundos, liberando tráfego para uma instância que ainda estava no início da curva. Sob rollout, várias instâncias frias entravam simultaneamente e o serviço inteiro degradava.

**Correção em duas camadas:** um `startupProbe` dimensionado pela curva de aquecimento medida — não chutada — e tráfego sintético representativo antes de liberar a instância. No baseline, o AOT cache com perfis (JEP 515) ataca a mesma causa de forma mais direta, encurtando a curva em vez de esperá-la.

**Lição metodológica:** "warm-up" não é uma constante do folclore, é uma curva que se mede. O tempo até o nível 4 é derivável da taxa de invocação (Seção 6), e a probe deve ser dimensionada por ele.

### Degradação progressiva ao longo de semanas

*Plataforma com recarga dinâmica de módulos.*

O throughput caía progressivamente ao longo de semanas e voltava ao normal após restart. CPU, heap e GC estavam todos saudáveis — nenhum alerta disparava.

Cada recarga de módulo criava um `ClassLoader` novo (Módulo 1.2.2) e, com ele, **novas versões dos mesmos métodos**, que eram compiladas de novo e ocupavam Code Cache adicional. O código das versões antigas não era liberado na mesma velocidade em que novas eram geradas.

```bash
jcmd <PID> Compiler.codecache
jfr print --events jdk.CodeCacheFull rec.jfr
```

Quando o Code Cache esgotou, o JIT desligou. A partir daí, todo método novo passou a rodar interpretado — e nada disso produziu erro, exceção ou alerta.

> **Insight:** repare que este é o mesmo leak do Módulo 1.2.2 visto por outra janela. Um `ClassLoader` retido não desperdiça apenas Metaspace: ele mantém vivo o **código compilado** de todos os seus métodos. Dois orçamentos distintos, uma única causa — e o sintoma que aparece primeiro depende de qual dos dois é mais apertado na sua configuração.

**Correção:** eliminar a retenção dos loaders, confirmar `UseCodeCacheFlushing` ativo, dimensionar o Code Cache com folga e — o que faltava — **monitorar sua ocupação**, já que o esgotamento não emite sinal próprio.

### Uma implementação a mais derrubou o throughput

*Pipeline de processamento de eventos com handlers polimórficos.*

Um call site no caminho quente havia sido compilado com devirtualização especulativa: o perfil mostrava um único tipo concreto, e o C2 gerou chamada direta com guarda. Ao entrar em produção uma segunda implementação da mesma interface, o guarda passou a falhar, houve deoptimização, e a recompilação produziu código com dois destinos possíveis — correto, porém mais lento que a versão anterior.

**Lição:** o custo não foi da deoptimização em si, que é pontual. Foi a **perda permanente de uma otimização** que dependia de uma propriedade do sistema que deixou de valer. Antes de introduzir implementações em interfaces de caminho crítico, vale verificar com `jdk.Deoptimization` e `-XX:+PrintInlining` se aquele ponto dependia de monomorfismo — e aceitar conscientemente o custo, ou isolar o novo tipo em outro caminho.

---

## 9. Anti-patterns

### Anti-pattern 1 — Benchmark de código frio

Sem aquecimento, você mede o interpretador ou um nível intermediário. É a origem da maioria das comparações entre linguagens que colocam Java em desvantagem enorme, e o motivo pelo qual o JMH existe (Módulo 1.1.1).

### Anti-pattern 2 — Confundir "sem tiered" com "sem compilação"

`-XX:-TieredCompilation` manda tudo direto ao C2. Quem quer medir o interpretador precisa de `-Xint`. É o erro do laboratório desta seção antes da correção — e produz um número plausível com uma conclusão errada.

### Anti-pattern 3 — Ignorar o Code Cache

Esgotamento silencioso, degradação permanente, nenhum alerta. Monitorar a ocupação por segmento é obrigatório, porque depois do esgotamento não há sinal.

### Anti-pattern 4 — `-Xcomp` em produção

Força compilação imediata de tudo, sem perfil. O compilador perde a informação que justifica sua existência, gera código pior que o aquecimento natural produziria, e o startup fica muito mais lento. Serve para experimentos controlados, não para produção.

### Anti-pattern 5 — Procurar métodos triviais no nível 4

Getters e delegações vão para o nível 1 e ficam. Não é falha de aquecimento: é a decisão correta da JVM. Interpretar isso como problema leva a "tuning" para consertar algo que não está quebrado.

### Anti-pattern 6 — Ligar flags que já são default

`UseCountedLoopSafepoints` está ligada desde o JDK 10; `TieredCompilation` e `UseCodeCacheFlushing` também são default. Ligá-las de novo não faz mal, mas cria a sensação de ter agido — e o problema real segue sem diagnóstico. Confira com `PrintFlagsFinal` antes de adicionar qualquer flag.

### Anti-pattern 7 — Escalar horizontalmente um serviço que não aquece

Dividir a mesma carga entre mais réplicas reduz a taxa de invocação por instância e **atrasa** o nível 4 em todas elas. Em serviços de baixo tráfego, menos instâncias mais quentes podem entregar melhor latência que muitas frias.

---

## 10. Checklist Operacional

### Configuração

- [ ] `ReservedCodeCacheSize` dimensionado, com ocupação **por segmento** conhecida
- [ ] `UseCodeCacheFlushing` confirmado ativo (é default — verifique que ninguém desligou)
- [ ] Nenhuma flag adicionada sem conferir o default em `PrintFlagsFinal`
- [ ] Curva de aquecimento **medida** para o caminho crítico, não estimada
- [ ] AOT cache avaliado, com treino representativo e validação de que está sendo usado

### Deploy

- [ ] `startupProbe` dimensionado pela curva de aquecimento medida
- [ ] Tráfego só liberado após a instância estar aquecida
- [ ] Rollout que evita muitas instâncias frias simultâneas
- [ ] Latência dos primeiros minutos comparada com o baseline aquecido, não com o SLO

### Monitoramento

- [ ] Ocupação do Code Cache exposta, com alerta antes do esgotamento
- [ ] `jdk.CodeCacheFull` tratado como incidente, não como aviso
- [ ] `jdk.Deoptimization` acompanhado — deoptimização recorrente no mesmo método é sinal
- [ ] Fila do C2 observada em regime estacionário, não só no startup

### Diagnóstico de degradação

- [ ] Code Cache esgotado? É a primeira hipótese quando não há recuperação sem restart
- [ ] Deoptimização recorrente? Perfil instável
- [ ] Ainda compilando nível 4 em regime? Então é aquecimento, não degradação
- [ ] O sintoma correlaciona com deploy, com recarga de classes, ou com o relógio?

---

## 11. Deep Dive

### Inlining: o multiplicador

O ganho direto de eliminar um frame de chamada é modesto. O ganho real é que, com caller e callee no mesmo bloco, o C2 pode:

- **Propagar constantes através da fronteira do método** — se o caller sempre passa um literal, o callee é especializado para ele.
- **Eliminar código que só é morto naquela combinação** — ramos que a constante propagada torna impossíveis.
- **Provar que um objeto não escapa**, habilitando escalar replacement (Módulo 1.4.2).

Os limites são configuráveis:

```
MaxInlineSize     35 bytes    embutido mesmo se chamado poucas vezes
FreqInlineSize   325 bytes    embutido se for quente
MaxInlineLevel               profundidade máxima de inlining aninhado
```

> `[verificar: o default de MaxInlineLevel no JDK 25 — o valor mudou entre releases. Confirme com java -XX:+PrintFlagsFinal -version | grep MaxInlineLevel antes de raciocinar sobre profundidade de inlining.]`

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation -XX:+PrintInlining \
     -cp target/benchmarks.jar lab.TierObserver 2>&1 | grep -A 15 "processar"
```

A saída mostra a árvore de inlining com o motivo de cada decisão — `inline (hot)`, `too big`, `not compilable`. Um `too big to inline` em um método do caminho crítico é um alvo concreto de refatoração: quebrar o método pode habilitar toda a cadeia de otimizações acima.

### Desenrolamento e vetorização de laços

O C2 desenrola laços para reduzir o custo de controle e, quando consegue provar que os acessos não se sobrepõem, emite instruções SIMD que processam vários elementos por instrução.

```java
for (int i = 0; i < n; i++) result[i] = a[i] + b[i];
```

Para arrays de primitivos, a prova de não-sobreposição é geralmente possível, e a diferença de throughput pode ser grande. Para código com indireções, referências ou condicionais no corpo do laço, frequentemente não é — e o desempenho fica muito abaixo do que a aritmética sugeriria. O Módulo 1.7.2 trata a parte de hardware.

### Mono, bi e megamórfico

**Tabela 1.4.1-6 — Grau de polimorfismo de um call site**

| Grau | Tipos observados | O que o C2 faz |
|---|---|---|
| Monomórfico | 1 | Chamada direta com guarda — permite inlining do alvo |
| Bimórfico | 2 | Dois guardas encadeados — ainda evita o dispatch por tabela |
| Megamórfico | 3 ou mais | Dispatch por tabela, sem especulação — e **sem inlining** |

> **Insight:** a perda ao passar de monomórfico a megamórfico não é o custo do dispatch em si, que é pequeno. É que o dispatch **impede o inlining**, e sem inlining desaparecem a propagação de constantes, a eliminação de código morto e a escape analysis naquele caminho. Uma única implementação a mais em uma interface de caminho quente pode desligar uma cadeia inteira de otimizações — o que explica a desproporção entre a mudança e o impacto no caso da Seção 8.

### JVMCI e Graal

> **Específico de versão (JDK 17+):** a **JEP 410 removeu do JDK** tanto o compilador AOT experimental (`jaotc`) quanto o **compilador Graal como JIT** (módulo `jdk.internal.vm.compiler`). Em um OpenJDK 25 padrão, `-XX:+UseJVMCICompiler` **não tem um compilador Graal para usar**. O que permaneceu foi a **JVMCI** — a interface que permite plugar um compilador escrito em Java construído externamente. Para usar Graal como JIT hoje, o caminho é a distribuição **GraalVM**, que traz o compilador. O Nível 3 trata do assunto.

O interesse do Graal como JIT continua real — análise de escape mais agressiva e inlining mais ousado —, mas ele deixou de ser algo que se liga com uma flag no JDK padrão.

### Como o perfil se relaciona com o AOT cache

A JEP 515 fecha um ciclo conceitual deste módulo. O custo de aquecimento existe porque o perfil precisa ser conquistado em runtime, a cada início de processo. Gravar esse perfil em uma execução de treino e reidratá-lo no startup ataca a causa, não o sintoma.

A limitação é a mesma de qualquer decisão baseada em perfil: **o treino precisa parecer com produção**. Perfis colhidos de um caminho que produção não exercita levam o C2 a especular na direção errada — e uma aposta errada custa deoptimização, que é pior que não ter apostado.

---

## 12. Exercícios

### Básico

**B1 — Localizando os níveis**

Rode o `TierObserver` com `-XX:+PrintCompilation`. Em que nível cada um dos dois métodos aparece? Por que `tamanho` nunca chega ao nível 4, e por que isso está correto?

**B2 — A curva de aquecimento**

Usando os tempos que o `TierObserver` imprime a cada 10.000 invocações, descreva a curva. Em que ponto ela estabiliza, e como esse número se relaciona com a conta da Seção 6?

**B3 — Quatro cenários**

Complete a tabela do critério de sucesso da Seção 7. Por que `apenasC2` e `tieredAquecido` terminam próximos, se seguem caminhos diferentes? E o que a distância até `interpretado` diz sobre benchmarks sem warmup?

---

### Intermediário

**I1 — Provocando deoptimização**

Escreva um benchmark com uma interface de uma única implementação em laço quente, e introduza uma segunda implementação depois de N iterações. Capture a deoptimização com `-Xlog:deoptimization` ou `jdk.Deoptimization`. O throughput volta ao nível anterior após a recompilação? Justifique.

**I2 — Esgotando o Code Cache**

Rode uma aplicação com `-XX:ReservedCodeCacheSize` muito pequeno. Em quanto tempo aparece o esgotamento? Qual **segmento** encheu primeiro? O throughput se recupera sozinho depois?

**I3 — Inlining recusado**

Com `-XX:+PrintInlining`, encontre um método do caminho quente recusado por `too big`. Refatore-o para ficar abaixo do limite e confirme com nova execução que passou a ser embutido. O throughput mudou de forma mensurável?

---

### Avançado

**A1 — O valor do perfil**

Compare três configurações do mesmo serviço: sem AOT cache, com AOT cache sem perfis, e com AOT cache incluindo perfis de método. Meça o tempo até a latência estabilizar. Que parcela do aquecimento é atribuível a class loading e que parcela é atribuível a profiling?

**A2 — Custo do polimorfismo**

Construa um benchmark com uma interface e um, dois e cinco implementadores alternados em um call site quente. Meça o throughput dos três casos e confirme com `-XX:+PrintInlining` o que acontece com o inlining em cada um. O que explica o formato da degradação?

**A3 — Observabilidade de JIT em produção**

Projete uma coleta contínua que permita responder, para qualquer instância em produção: está aquecida? o Code Cache está saudável? há deoptimização recorrente? Especifique as fontes, o custo de cada uma e como você evitaria que a própria coleta afetasse a medição.

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** `processar` deve aparecer no **nível 3** e depois no **nível 4** (possivelmente com `%` de OSR, se o laço interno esquentar antes de o método acumular invocações). `tamanho` deve aparecer no **nível 1** e permanecer lá. *Por que está correto:* o nível 1 é C1 sem profiling, destinado a métodos triviais cuja execução é tão barata que instrumentá-los custaria mais do que a otimização renderia. Um método no nível 1 **não coleta perfil**, e sem perfil não há como o C2 especular sobre ele — logo, não há promoção ao nível 4. Isso não é uma falha de aquecimento: é a JVM não gastando esforço onde não há retorno. Procurar um getter no nível 4 é o Anti-pattern 5.

**B2:** O primeiro bloco de 10.000 invocações deve ser sensivelmente mais lento que os seguintes, com os blocos posteriores convergindo para um patamar estável. *Relação com a Seção 6:* a estabilização deve ocorrer na região de aproximadamente 10.000–15.000 invocações acumuladas, que é a ordem de grandeza necessária para o método atravessar o nível 3 e ser promovido ao 4. Note que o benchmark faz 60.000 invocações justamente para que a maior parte da execução aconteça **depois** da estabilização — se ele parasse em 10.000, a média seria dominada pelo aquecimento, que é exatamente o erro do Anti-pattern 1.

**B3:** *Por que `apenasC2` e `tieredAquecido` convergem:* ambos terminam executando código gerado pelo C2. A diferença entre eles é o **caminho** até lá, não o destino. Com tiered, o método passa pelo C1 com profiling, o que dá ao C2 dados melhores e produz código potencialmente superior; sem tiered, o método fica interpretado por mais tempo e o C2 compila com perfil colhido apenas pelo interpretador. Em regime estacionário os dois ficam próximos; a diferença aparece no **tempo até chegar lá**, e é por isso que desligar tiered piora o startup sem melhorar o regime — o Anti-pattern correspondente. *O que a distância até `interpretado` diz:* que um benchmark sem warmup pode subestimar o desempenho real em uma ou duas ordens de grandeza. Qualquer comparação entre linguagens que não declare o aquecimento está medindo outra coisa.

**I1:** A deoptimização aparece com razão do tipo verificação de classe, e o `PrintCompilation` mostra `made not entrant` para o método afetado. *O throughput volta ao nível anterior?* **Não.** Após a recompilação, o call site passou de monomórfico a bimórfico: o C2 gera dois guardas em vez de chamada direta única. O código continua correto e ainda evita o dispatch por tabela, mas **perdeu** a especulação que permitia inlining pleno do alvo único. O custo real não é a deoptimização — que é pontual e barata — e sim a perda permanente de uma otimização que dependia de uma propriedade do sistema que deixou de ser verdadeira. É exatamente o terceiro caso da Seção 8, e o motivo pelo qual introduzir implementações em interfaces de caminho crítico merece verificação prévia.

**I2:** O tempo até o esgotamento depende do tamanho escolhido e da quantidade de código quente; com poucos MB, costuma ocorrer ainda durante o startup de uma aplicação de porte médio. *Qual segmento:* tipicamente o **profiled**, porque durante o aquecimento há muito código C1 instrumentado (níveis 2 e 3) sendo gerado antes de o C2 produzir as versões finais. Esse é o ponto do exercício: `CodeCache is full` pode significar que um segmento esgotou enquanto os outros têm espaço, e aumentar `ReservedCodeCacheSize` só ajuda porque aumenta os segmentos proporcionalmente. *Recupera sozinho?* **Não.** Com `UseCodeCacheFlushing` o JVM pode liberar métodos frios e retomar parcialmente, mas o comportamento não volta ao normal de forma confiável — na prática, exige restart. É o que torna esse modo de falha tão caro: silencioso, permanente e sem alerta próprio.

**I3:** Procure na saída de `-XX:+PrintInlining` por linhas com `too big` no caminho quente. A refatoração típica é extrair do método o código raro — tratamento de erro, casos de borda, logging — de modo que o corpo do caminho comum caia abaixo de `FreqInlineSize`. *Se o throughput mudou:* frequentemente sim, e por mais do que o custo do frame de chamada — porque o inlining habilita a cadeia de otimizações da Seção 11. Mas **meça**: se aquele call site não era quente o bastante, ou se o método extraído passa a ser chamado nos dois caminhos, o ganho pode ser nulo. E confirme que a mudança realmente produziu inlining, comparando a saída antes e depois — refatorar sem verificar é otimização por fé (Módulo 1.1.1).

**A1:** Meça o **tempo até a latência estabilizar** nas três configurações, com carga idêntica, repetindo cada uma várias vezes e comparando medianas (a variância de startup é alta). *A decomposição pedida:* a diferença entre "sem cache" e "cache sem perfis" isola o custo de **class loading e linking** — o que a JEP 483 ataca. A diferença entre "cache sem perfis" e "cache com perfis" isola o custo de **profiling** — o que a JEP 515 ataca. A soma das duas é o que se chama genericamente de "warm-up", e separá-las é o que permite saber qual das duas dominava no seu caso, em vez de aplicar as duas às cegas. *Ressalva importante:* nenhuma das duas elimina a **compilação** em si — o C2 ainda precisa rodar. O que muda é que ele pode começar mais cedo e com informação melhor.

**A2:** Estrutura: uma interface, um call site em laço quente, e três execuções — um implementador, dois alternados, cinco alternados. *Resultado esperado:* a degradação **não é linear**. De um para dois há uma perda modesta: o C2 ainda gera guardas diretos e pode manter algum inlining. De dois para três há um salto desproporcional, porque o call site vira megamórfico, o C2 passa a emitir dispatch por tabela e — o ponto central — **o inlining desaparece**. De três para cinco a perda adicional é pequena, porque o dano já foi feito. *O que explica o formato:* o custo dominante nunca foi o dispatch, e sim a cadeia de otimizações que o inlining habilitava e que o dispatch por tabela impede. Confirme com `-XX:+PrintInlining`, procurando o alvo desaparecer da árvore de inlining entre o caso bimórfico e o megamórfico.

**A3:** *Fontes e custos:* (i) **JFR contínuo** com perfil de baixo overhead, coletando `jdk.Compilation`, `jdk.Deoptimization` e `jdk.CodeCacheFull` — custo na casa de um por cento, e é a fonte primária; (ii) **MBeans** de `CompilationMXBean` e dos pools de Code Cache, expostos como métricas — custo desprezível, ideal para alerta contínuo; (iii) `jcmd Compiler.codecache` e `Compiler.queue` sob demanda, para investigação pontual. *Como responder cada pergunta:* "está aquecida?" — taxa de eventos `jdk.Compilation` de nível 4 tendendo a zero, combinada com uptime; "Code Cache saudável?" — ocupação **por segmento** abaixo de um limiar, mais ausência de `jdk.CodeCacheFull`; "deoptimização recorrente?" — contagem de `jdk.Deoptimization` agrupada por método, procurando repetição no mesmo alvo. *Como não afetar a medição:* não use `-XX:+PrintCompilation` nem `LogCompilation` em produção — o volume de I/O é alto e, como visto no Módulo 1.3.2, escrita de log síncrona pode distorcer justamente a latência que se quer medir. Prefira JFR com perfil calibrado e coleta sob demanda, e valide o custo comparando a cauda de latência com e sem a coleta ativa.

</details>

---

## 13. Resumo Executivo

- **A performance de uma aplicação Java é função do tempo de execução.** O JIT começa interpretando, observa, e compila com base no observado — o que permite otimizações impossíveis para um compilador estático, ao custo de precisar conquistar essa informação a cada início de processo.
- **O pipeline de tiers não é uma escada.** O caminho comum é `0→3→4`; o **nível 1 é terminal**, destino de métodos triviais que não compensa perfilar. Um método no nível 1 não coleta perfil e nunca será promovido ao 4 — e isso está correto.
- **O nível 3 é o C1 mais lento, não o mais rápido**, porque carrega a instrumentação de profiling completa. É um investimento: executa-se mais devagar por um período para poder executar muito mais rápido depois.
- **Inlining é o multiplicador.** O ganho de eliminar o frame é modesto; o que importa é que ele habilita propagação de constantes, eliminação de código morto e escape analysis através da fronteira do método.
- **Megamórfico não custa pelo dispatch — custa por desligar o inlining.** Uma implementação a mais em uma interface de caminho quente pode derrubar uma cadeia inteira de otimizações, o que explica impactos desproporcionais à mudança.
- **Code Cache esgotado é o modo de falha mais traiçoeiro do JIT:** sem exceção, sem alerta, sem recuperação. Métodos já compilados seguem rápidos, métodos novos rodam interpretados, e a degradação é permanente até o restart.
- **`-XX:-TieredCompilation` não desliga a compilação** — manda tudo direto ao C2. Para medir o interpretador é `-Xint`. Confundir os dois produz um número plausível e uma conclusão errada.
- **O tempo de aquecimento é uma conta, não um chute:** invocações necessárias divididas pela taxa de invocação. Serviços de baixo tráfego aquecem devagar, e espalhá-los em muitas réplicas pequenas atrasa o aquecimento de todas.
- **No baseline, a JEP 515 ataca o profiling diretamente:** o AOT cache pode carregar perfis de método de uma execução de treino, permitindo ao C2 partir com informação em vez de coletá-la. É a única estratégia de warm-up que ataca essa fase — as demais atacam class loading.
- **O Graal como JIT saiu do JDK** com a JEP 410 (JDK 17). A JVMCI permanece como interface; usar Graal hoje exige a distribuição GraalVM.
- **Confira o default antes de adicionar qualquer flag.** `UseCountedLoopSafepoints`, `TieredCompilation` e `UseCodeCacheFlushing` já são default — ligá-las de novo cria a sensação de ter agido enquanto o problema real segue sem diagnóstico.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.4.2

Este módulo mostrou **quando** e **como** o código é compilado, e apresentou o inlining como o multiplicador das demais otimizações. O **Módulo 1.4.2 — Inlining e Escape Analysis: Como o JIT Elimina Trabalho** abre essa caixa: o que exatamente o C2 consegue provar sobre o seu código, e o que o impede de provar.

### O que você aprenderá

- A árvore de inlining: como lê-la, e o que fazer com um `too big to inline` no caminho crítico.
- Escape analysis de verdade — os estados de escape e por que ela é bem mais limitada do que a fama sugere.
- Scalar replacement: quando a alocação simplesmente não acontece, e como confirmar que não aconteceu.
- Lock elision e por que sincronização em objeto local pode custar zero.
- Como medir tudo isso, em vez de supor.

### Evolução de conhecimento

**Tabela 1.4.1-7 — Do pipeline às otimizações**

| Conceito em 1.4.1 | Como evolui em 1.4.2 |
|---|---|
| Inlining como multiplicador | Limites, árvore de inlining, e como recuperar um caso perdido |
| Escape analysis citada | Estados de escape, e as condições que a inviabilizam |
| Especulação a partir do MDO | Escape analysis como outra forma de raciocínio sobre uso |
| Alocação em TLAB (Módulo 1.2.1) | Alocação que **não acontece** — e como provar isso com JMH |
| Megamórfico desliga o inlining | O que exatamente se perde quando o inlining não ocorre |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Michael Paleczny, Christopher Vick, Cliff Click — "The Java HotSpot Server Compiler" (USENIX JVM'01) | Paper | O desenho original do C2, pelos autores. Explica as escolhas que ainda governam o compilador. |
| JEP 515 — "Ahead-of-Time Method Profiling" | JEP | Como perfis de método passam a ser reidratados do AOT cache, atacando a fase de profiling do warm-up. |
| JEP 483 — "Ahead-of-Time Class Loading & Linking" | JEP | A outra metade do warm-up, e o motivo de separar as duas parcelas ao medir. |
| JEP 410 — "Remove the Experimental AOT and JIT Compiler" | JEP | Por que `-XX:+UseJVMCICompiler` não encontra um Graal no JDK padrão desde o 17. |
| Aleksey Shipilëv — *JVM Anatomy Quarks* #15 (Just-In-Time Constants), #16 (Megamorphic Virtual Calls), #29 (Uncommon Traps) | Blog | Exatamente os três mecanismos centrais deste módulo, com metodologia reproduzível. |
| Chris Newland — JITWatch (repositório e wiki) | Ferramenta | Como ler o log de `LogCompilation`: árvore de inlining, bytecode e assembly lado a lado. |
| OpenJDK source — `compilationPolicy.cpp`, `methodData.hpp`, `c2_globals.hpp` | Código | A política de transição entre níveis, a estrutura do MDO e os defaults do C2. |
