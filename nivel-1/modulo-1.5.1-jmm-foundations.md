# Módulo 1.5.1 — JMM Foundations: Happens-Before, Visibilidade, Reordenamento e volatile

> **Pré-requisitos:** [Módulo 1.2.1 — Mapa da JVM], [Módulo 1.4.1 — Como o JIT Funciona]
> **Tempo estimado:** 3–4 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). As regras do JMM vêm da JSR-133 e não mudam por versão; o que muda por versão é como o JIT as implementa, e isso é sinalizado.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de configuração distribuída expunha um `ConfigManager` singleton. O código passava em revisão, tinha teste unitário, e funcionou por dois anos em máquinas de desenvolvimento e em uma frota x86. A empresa migrou parte da frota para instâncias aarch64 por custo. Duas semanas depois começaram a aparecer `NullPointerException` em um campo que o construtor do `ConfigManager` preenchia incondicionalmente — impossível pela leitura do código, e só nas instâncias novas.

A investigação percorreu o caminho habitual: procurou por reflexão, por serialização, por algum caminho que criasse a instância sem passar pelo construtor. Não havia. O código estava certo em qualquer leitura sequencial.

O que havia era um `double-checked locking` sem `volatile`. Uma thread podia observar a referência do singleton já publicada enquanto o construtor ainda não tinha terminado de escrever os campos. Em x86 o padrão é raro o bastante para nunca ter aparecido; em aarch64, cujo modelo de memória permite mais reordenamento, passou a aparecer sob carga.

O ponto do módulo: **programas concorrentes em Java não executam na ordem em que você os escreveu, e isso não é um bug — é a especificação.** O Java Memory Model define exatamente quais valores uma thread pode observar ao ler algo que outra escreveu. Fora do que ele garante, você não tem um programa lento: tem um programa cujo comportamento depende do hardware, do JIT e da sorte.

### Por que isso importa

**Tabela 1.5.1-1 — O que degenera sem o modelo**

| Situação | Consequência |
|---|---|
| Flag de parada sem `volatile` | O JIT eleva a leitura para fora do laço; a thread nunca vê a mudança e roda indefinidamente |
| Publicação de objeto sem happens-before | Outra thread vê a referência antes dos campos; `NullPointerException` em campo que o construtor preenche |
| `counter++` em campo `volatile` | Incrementos se perdem: `volatile` dá visibilidade e ordenamento, não atomicidade de leitura-modificação-escrita |
| Coleção mutável publicada sem barreira | Mapa visível como não-nulo, porém vazio ou parcialmente preenchido |
| `synchronized` em monitores diferentes | Nenhum happens-before entre os blocos; a exclusão mútua é ilusória |
| Testes só em x86 | O TSO mascara reordenamentos que aparecem em aarch64 (Graviton, Ampere, Apple Silicon) |

### Sintomas comuns

- Bug que só reproduz sob carga, em máquina com muitos núcleos, ou depois de o método ficar quente o suficiente para o C2 compilar.
- Comportamento que muda ao adicionar um `System.out.println` no laço — a sincronização interna do `PrintStream` acidentalmente conserta o programa.
- Contadores de métrica com valores impossíveis: menores que o real, ocasionalmente negativos.
- Falha que desaparece ao rodar com `-Xint` e reaparece com o JIT ligado.

---

## 2. Fundamentos Conceituais

### O modelo mental correto

O erro de partida mais comum é imaginar o JMM como um modelo de *caches sendo sincronizados*: "a thread A escreve, o valor vai para a memória principal, a thread B lê de lá". Esse modelo produz previsões erradas, porque em hardware moderno as caches **já são coerentes** — o protocolo MESI garante que não existam duas cópias válidas divergentes da mesma linha.

O modelo correto é outro: o JMM é um contrato sobre **quais reordenamentos são permitidos**. Três agentes reordenam o seu programa, e o JMM fala dos três ao mesmo tempo:

1. **O compilador JIT**, que pode manter um valor em registrador, mover uma leitura para fora de um laço, ou trocar a ordem de duas escritas independentes.
2. **O processador**, que executa fora de ordem e adia escritas em um *store buffer*.
3. **O próprio hardware de memória**, cuja ordem de tornar escritas visíveis varia por arquitetura.

Dentro de uma única thread, os três preservam a ilusão de execução sequencial — é a regra *as-if-serial*. Entre threads, a ilusão não é oferecida de graça. Você a compra declarando ordem com `volatile`, `synchronized`, `final` ou as classes de `java.util.concurrent`.

### Definições

**Java Memory Model (JMM):** a especificação (JSR-133, incorporada ao JLS §17.4 desde o Java 5) que define, para um programa multithreaded, o conjunto de valores que cada leitura pode retornar.

**Data race:** dois acessos ao mesmo campo por threads diferentes, sendo pelo menos um deles escrita, sem relação happens-before entre eles.

**Happens-before (hb):** relação de ordem entre ações. Se A *happens-before* B, todos os efeitos de A são visíveis para B. É a única moeda do JMM: onde não há happens-before, não há garantia.

**Visibilidade:** propriedade de uma escrita ser observável por leituras de outra thread.

**Atomicidade:** propriedade de uma operação não expor estado intermediário.

**Publicação segura:** tornar um objeto visível a outras threads de modo que elas o vejam completamente construído.

> **Armadilha:** "data race" é frequentemente usado como sinônimo de "race condition". Não são a mesma coisa. *Data race* é um conceito do modelo de memória — dois acessos sem happens-before. *Race condition* é um defeito de lógica: o resultado depende do escalonamento, mesmo com toda a sincronização correta. Um programa pode ter uma sem a outra. Verificar-check-then-act em um `ConcurrentHashMap` é uma race condition sem nenhum data race.

### O que o JMM garante para um programa com data race

Aqui é preciso ser preciso, porque o material corrente costuma errar nos dois sentidos.

Java **não tem** comportamento indefinido no sentido de C e C++. Um programa com data race não pode formatar o disco, e o JMM impõe restrições de causalidade que proíbem valores *out-of-thin-air* — você não vai ler um valor que nenhuma thread escreveu.

O que o JMM **não** garante é qual das escritas legais você vai ler, nem quando. Uma leitura em race pode retornar o valor inicial indefinidamente, pode retornar um valor antigo, e — no caso de `long` e `double` não-`volatile` — pode retornar uma combinação de duas escritas, metade de cada (JLS §17.7). Na prática, o HotSpot em 64 bits não divide essas escritas, mas a garantia não existe na especificação e não é seguro depender dela.

### Garantias por primitiva

**Tabela 1.5.1-2 — O que cada primitiva compra**

| Primitiva | Visibilidade | Atomicidade | Exclusão mútua | Ordenamento com outras escritas |
|---|---|---|---|---|
| Campo simples | Não | Só para tipos de até 32 bits | Não | Não |
| Campo simples `long`/`double` | Não | **Não** (JLS §17.7) | Não | Não |
| `volatile` (leitura ou escrita isolada) | Sim | Sim, inclusive `long`/`double` | Não | **Sim** — arrasta escritas anteriores |
| `volatile` em leitura-modificação-escrita (`++`) | Sim | **Não** | Não | Sim, em cada acesso isolado |
| `synchronized` | Sim | Sim, para o bloco | Sim | Sim |
| `AtomicLong.incrementAndGet()` | Sim | Sim | Não | Sim |
| Campo `final` após construtor | Sim | Sim | Não | Sim, para o que o construtor escreveu |
| `VarHandle` modo `acquire`/`release` | Sim | Sim | Não | Sim, mais barato que `volatile` |

---

## 3. Base Teórica

### A relação happens-before

O JMM define happens-before como uma ordem parcial estrita sobre as ações de um programa. Estrita porque deriva da *program order*, que é "vem antes na ordem textual" — uma ação não vem antes de si mesma. As duas propriedades que importam na prática:

- **Transitividade:** se A hb B e B hb C, então A hb C. Esta é a propriedade que faz o modelo ser utilizável, e a que sustenta o "piggyback" da Seção 4.
- **Não-simetria:** A hb B não implica B hb A. Estabelecer happens-before em uma direção não diz nada sobre a outra.

E a propriedade que **não** existe: happens-before **não é uma garantia de tempo**. "A happens-before B" não significa que A aconteça antes de B no relógio de parede. Significa que *se* B acontecer, ele enxerga tudo que A fez. Um `volatile` não faz a outra thread ver a mudança mais rápido — faz ela ver, quando vir.

### As regras que produzem happens-before

**Tabela 1.5.1-3 — Regras do JMM (JSR-133 / JLS §17.4.5)**

| Regra | Enunciado |
|---|---|
| Program order | Dentro de uma thread, se A antecede B na ordem do programa, A hb B |
| Monitor lock | `unlock(m)` hb todo `lock(m)` subsequente **no mesmo monitor `m`** |
| Volatile | Escrita em `v` hb toda leitura subsequente de `v` |
| Thread start | `t.start()` hb qualquer ação dentro de `t` |
| Thread join | Toda ação em `t` hb o retorno de `t.join()` |
| Interrupção | `t.interrupt()` hb o ponto em que a interrupção é detectada |
| Inicialização estática | O fim de `<clinit>` hb qualquer uso da classe |
| Campos `final` | Escritas de campos `final` no construtor hb a leitura da referência publicada, se `this` não escapou |
| Transitividade | A hb B ∧ B hb C ⟹ A hb C |

Essas regras não têm número de versão. Estão no JLS desde o Java 5 e valem igualmente no JDK 25. O que evolui entre versões é a implementação — quais instruções o C2 emite em cada arquitetura para cumpri-las.

### O hardware por baixo: store buffer e TSO

Cada núcleo tem um *store buffer*: uma fila entre o núcleo e a cache L1. Uma escrita entra no buffer e o núcleo segue adiante sem esperar. Enquanto ela está lá, os outros núcleos não a enxergam — não porque a cache esteja incoerente, mas porque a escrita **ainda não chegou à cache**.

```
Núcleo 0                          Núcleo 1
┌───────────────┐                 ┌───────────────┐
│  Registradores│                 │  Registradores│
├───────────────┤                 ├───────────────┤
│  Store buffer │ ← escritas      │  Store buffer │
│   [x=1] ...   │   pendentes     │   [y=1] ...   │
├───────────────┤                 ├───────────────┤
│  Cache L1     │ ←── coerente ──→│  Cache L1     │
└───────┬───────┘   (MESI)        └───────┬───────┘
        └────────────┬─────────────────────┘
                Cache L3 compartilhada
                       │
                     DRAM

A barreira (StoreLoad) drena o store buffer local.
Ela não "atualiza a cache dos outros" — a cache já é coerente.
```

Daí decorre o reordenamento que o x86 permite e que costuma ser enunciado ao contrário:

> **Insight:** o x86 implementa **TSO — Total Store Order**. Sob TSO, uma **leitura posterior pode ser reordenada antes de uma escrita anterior** (reordenamento StoreLoad): a escrita fica no store buffer enquanto a leitura, de outro endereço, já completa. As outras três combinações — StoreStore, LoadLoad, LoadStore — são preservadas pelo hardware. É exatamente por isso que, em x86, **só a escrita `volatile` precisa de instrução de barreira**; a leitura `volatile` é um `mov` comum. Enunciar "stores ultrapassam loads" inverte o mecanismo e leva à conclusão errada sobre o custo relativo das duas operações.

O aarch64 tem modelo mais fraco: permite também reordenamentos StoreStore e LoadLoad, e por isso precisa de instruções dedicadas nas duas pontas. A consequência prática é a do caso de abertura — um mesmo binário com data race falha em aarch64 e passa em x86.

### O limite do modelo

A parte formal da JSR-133 que trata de *causality requirements* — as regras que proíbem valores out-of-thin-air — é reconhecidamente difícil e tem problemas conhecidos, discutidos há anos na comunidade de modelos de memória. Para engenharia de produção isso não é obstáculo: se o seu programa não tem data races, ele é **sequencialmente consistente**, e você pode raciocinar sobre ele lendo o código na ordem em que está escrito. Esse é o contrato prático do JMM, e é o que este módulo ensina a obter.

---

## 4. Funcionamento na JVM

### O que o JIT emite para `volatile`

Uma escrita `volatile` precisa de duas coisas: que as escritas anteriores da thread já estejam visíveis, e que nenhum acesso posterior seja movido para antes dela. O HotSpot obtém isso com uma barreira **StoreLoad**, a mais cara das quatro.

```
Java:   this.ready = true;      // campo volatile

x86-64 (C2):
    movl   $1, 0x10(%rsi)       ; a escrita em si
    lock addl $0x0, (%rsp)      ; barreira StoreLoad: operação lock'ada
                                ; sem efeito, usada como barreira completa

aarch64 (C2):
    stlr   w1, [x2]             ; store-release: a escrita carrega a barreira
```

E para a leitura:

```
x86-64:  movl 0x10(%rsi), %eax  ; leitura comum — TSO já dá semântica acquire
aarch64: ldar w0, [x1]          ; load-acquire: barreira explícita necessária
```

> **Insight:** a assimetria é a informação prática mais útil desta seção. Em x86, ler um campo `volatile` custa praticamente o mesmo que ler um campo comum — o que muda é que o JIT fica proibido de manter o valor em registrador. Escrever custa uma operação `lock`-ada, que serializa o pipeline. Em aarch64 os dois lados custam. Um padrão "escreve raramente, lê muito" é quase gratuito em x86 e não é em aarch64 — e é por isso que a Seção 11 discute `getAcquire`/`setRelease` como alternativa.

### As otimizações que `volatile` desliga

**Tabela 1.5.1-4 — O que o JIT deixa de fazer**

| Otimização | Por que é bloqueada | Efeito visível |
|---|---|---|
| Manter o campo em registrador | A leitura precisa observar escritas de outras threads | Cada iteração relê da memória |
| Hoisting para fora do laço | Idem | `while (!stopped)` termina |
| Eliminação de escrita redundante | A escrita tem efeito de ordenamento, não só de valor | Duas escritas seguidas do mesmo valor permanecem |
| Reordenamento ao redor do acesso | A barreira define uma fronteira | Ordem preservada nos dois lados |

```java
// Sem volatile, o C2 pode transformar isto:
while (!stopped) { doWork(); }

// nisto, e a thread nunca mais lê a memória:
boolean local = stopped;
while (!local) { doWork(); }
```

> **Armadilha:** é comum encontrar a afirmação de que um laço `while (!stopped)` sem `volatile` "impede o safepoint do GC" ou que "o `volatile` insere o poll de safepoint". As duas coisas são falsas e confundem camadas diferentes. Visibilidade é assunto do JMM e do JIT; safepoint polling é assunto do mecanismo de parada da JVM. Um laço não contado como esse **sempre** recebe poll de safepoint, e laços contados são cobertos por *loop strip mining* com `UseCountedLoopSafepoints`, default `true` desde o **JDK 10** (Módulo 1.4.1, Seção 5). O bug do laço sem `volatile` é que ele não termina — não que o GC não consiga pará-lo.

### O que a escrita `volatile` arrasta

Este é o mecanismo mais útil do JMM e o menos compreendido: uma escrita `volatile` não publica apenas aquele campo. Ela publica **tudo que a thread escreveu antes dela**.

```java
int x = 0;                        // campo comum
volatile boolean ready = false;   // âncora

// Thread 1                       // Thread 2
x = 42;                           if (ready) {        // leitura volatile
ready = true;   // escrita volatile    print(x);      // garantidamente 42
                                  }
```

A cadeia é: `x = 42` hb `ready = true` (program order) hb `leitura de ready` (regra volatile) hb `print(x)` (program order). Por transitividade, `x = 42` hb `print(x)`.

Isso é o *piggyback*: uma única variável `volatile` serve de âncora para publicar uma estrutura inteira. É a base da publicação segura e do padrão do Disruptor discutido na Seção 11. E tem uma condição que costuma escapar: **a ordem importa nos dois lados**. O escritor precisa escrever os dados *antes* da âncora; o leitor precisa ler a âncora *antes* dos dados.

### Double-checked locking

```java
// Bugado — sem volatile
class Singleton {
    private static Singleton instance;

    public static Singleton getInstance() {
        if (instance == null) {                    // leitura fora do lock
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();    // o problema está aqui
                }
            }
        }
        return instance;
    }
}
```

`new Singleton()` compreende três passos: alocar, executar o construtor, atribuir a referência. Nada obriga o passo 3 a vir depois do passo 2 — a *program order* garante isso apenas do ponto de vista da própria thread. Outra thread, entrando pela primeira verificação (que está **fora** do lock e portanto sem happens-before nenhum), pode ver a referência já atribuída e o objeto ainda em construção.

Declarar o campo `volatile` conserta: a escrita da referência passa a arrastar tudo que o construtor fez.

```java
private static volatile Singleton instance;
```

Mas a solução preferível é não precisar do padrão:

```java
class Singleton {
    private Singleton() { /* init caro */ }

    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

A classe `Holder` só é inicializada na primeira leitura de `Holder.INSTANCE`, e a JVM garante que a inicialização estática de uma classe acontece uma única vez, com happens-before para todos os usos (regra de `<clinit>`). Você obtém lazy initialization, thread safety e **zero custo de sincronização no caminho quente** — depois da primeira vez, é um acesso a campo estático `final`, que o JIT constant-folda.

### Campos `final` e publicação segura

Campos `final` recebem uma garantia especial e forte: se o construtor terminar sem que `this` tenha escapado, qualquer thread que obtenha a referência do objeto — **mesmo por uma publicação insegura, mesmo sem `volatile`** — enxerga os campos `final` com os valores corretos.

```java
// Publicação segura por construção
final class ImmutablePoint {
    final double x, y;
    ImmutablePoint(double x, double y) { this.x = x; this.y = y; }
}

// Quebrado: this escapa antes de o construtor terminar
class Broken {
    final int value;
    static Broken instance;

    Broken(int v) {
        instance = this;   // outra thread já pode ver o objeto
        this.value = v;    // ...e ler value como 0
    }
}
```

A garantia de `final` é a razão de imutabilidade ser a estratégia de concorrência mais barata que existe: um objeto profundamente imutável pode ser compartilhado entre threads sem nenhuma barreira, para sempre.

### `VarHandle`: os modos de acesso

`volatile` é um interruptor: ou o campo tem semântica sequencialmente consistente em todo acesso, ou não tem nada. `VarHandle` (JDK 9, JEP 193) separa a decisão do ponto de declaração e expõe a escada completa de modos:

**Tabela 1.5.1-5 — Modos de acesso do `VarHandle`**

| Modo | Garante | Custo relativo |
|---|---|---|
| `get` / `set` (plain) | Nada além de atomicidade do acesso | O de um campo comum |
| `getOpaque` / `setOpaque` | Progresso e atomicidade; sem ordenamento com outros acessos | Baixo |
| `getAcquire` | Nenhum acesso posterior sobe acima dele | Baixo em x86, real em aarch64 |
| `setRelease` | Nenhum acesso anterior desce abaixo dele | Baixo em x86, real em aarch64 |
| `getVolatile` / `setVolatile` | Consistência sequencial — idêntico a `volatile` | O mais alto |

```java
class Counter {
    private int value;   // note: NÃO é volatile

    private static final VarHandle VALUE;
    static {
        try {
            VALUE = MethodHandles.lookup()
                .findVarHandle(Counter.class, "value", int.class);
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    int getAcquire()            { return (int) VALUE.getAcquire(this); }
    void setRelease(int v)      { VALUE.setRelease(this, v); }
    boolean cas(int exp, int nv){ return VALUE.compareAndSet(this, exp, nv); }
}
```

O par `setRelease`/`getAcquire` é suficiente para publicação segura — que é o caso de uso do `volatile` em 90% do código real. O que ele **não** dá é ordem total entre acessos a variáveis diferentes, que é o que o modo `volatile` acrescenta e o que o padrão store-buffering do exercício A2 exercita.

---

## 5. Ferramentas e Instrumentação

Concorrência tem uma assimetria cruel: o bug é probabilístico, mas a corretude é decidível. Testar mais não ajuda muito; verificar ajuda. As três ferramentas abaixo cobrem, nesta ordem, a maior parte do valor.

### Análise estática: a primeira linha

**Tabela 1.5.1-6 — Detectores relevantes**

| Ferramenta | Detectores de JMM | Onde rodar |
|---|---|---|
| SpotBugs (`spotbugs-maven-plugin`) | `IS2_INCONSISTENT_SYNC`, `DC_DOUBLECHECK`, `VO_VOLATILE_INCREMENT`, `LI_LAZY_INIT_STATIC`, `ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD` | CI, falhando o build |
| Error Prone | `GuardedBy`, `DoubleCheckedLocking`, `NonAtomicVolatileUpdate`, `ThreadPriorityCheck` | Compilação |

```bash
mvn com.github.spotbugs:spotbugs-maven-plugin:check
```

Os quatro detectores do SpotBugs listados cobrem exatamente os anti-patterns 1, 2 e 5 da Seção 9. É o melhor retorno por esforço de todo o módulo: custa uma linha no `pom.xml` e pega a classe de defeito mais cara de diagnosticar em produção.

### jcstress: verificação por stress

O **jcstress** é o harness que a própria equipe do OpenJDK usa para validar o JMM. Ele executa dois ou mais atores em paralelo, milhões de vezes, com o cuidado de forçar os intercalamentos raros, e classifica cada resultado observado.

O projeto se gera por archetype — a dependência `jcstress-core` sozinha compila mas não executa nada, porque o harness vive no uber-jar:

```bash
mvn archetype:generate \
  -DinteractiveMode=false \
  -DarchetypeGroupId=org.openjdk.jcstress \
  -DarchetypeArtifactId=jcstress-java-test-archetype \
  -DarchetypeVersion=0.16 \
  -DgroupId=lab -DartifactId=jcstress-1.5.1 -Dversion=1.0
```

**Listing 1.5.1-1 — `src/main/java/lab/Publication.java`**

```java
package lab;

import org.openjdk.jcstress.annotations.*;
import org.openjdk.jcstress.infra.results.I_Result;

import static org.openjdk.jcstress.annotations.Expect.*;

@JCStressTest
@Outcome(id = "-1", expect = ACCEPTABLE, desc = "guard ainda não visto — legal")
@Outcome(id = "42", expect = ACCEPTABLE, desc = "publicação correta")
@Outcome(id = "0",  expect = FORBIDDEN,
         desc = "guard visto mas x não — violaria happens-before")
@State
public class Publication {

    int x;                 // campo comum, publicado por piggyback
    volatile int guard;    // âncora

    @Actor
    public void writer() {
        x = 42;
        guard = 1;         // escrita volatile arrasta x = 42
    }

    @Actor
    public void reader(I_Result r) {
        r.r1 = (guard == 1) ? x : -1;
    }
}
```

```bash
mvn -q clean verify
java -jar target/jcstress.jar -t Publication
```

O ponto do teste é o outcome `0`: ele significaria que o leitor viu `guard == 1` e ainda assim leu `x == 0`. É a violação exata da cadeia de happens-before da Seção 4. Se você remover o `volatile` de `guard` e rodar de novo em uma máquina aarch64, o jcstress reporta esse outcome como observado — e o teste falha, que é o resultado didático desejado.

> **Armadilha:** um teste jcstress só vale se os `@Outcome` estiverem corretos. É fácil marcar como `FORBIDDEN` um resultado que na verdade é legal — e aí o teste falha em código correto, e a reação natural é relaxar o teste. Antes de escrever os outcomes, enumere no papel os intercalamentos possíveis. Para o padrão store-buffering do exercício A2, por exemplo, o resultado proibido com `volatile` é `(0,0)` — não `(1,0)`, que é perfeitamente alcançável.

### JFR: o que ele mostra e o que não mostra

O JFR **não detecta data races**. Ele mostra contenção — threads esperando — que é um problema diferente e às vezes correlacionado.

```bash
java -XX:StartFlightRecording=settings=profile,filename=app.jfr -jar app.jar
jfr print --events jdk.JavaMonitorEnter,jdk.JavaMonitorWait app.jfr
```

**Tabela 1.5.1-7 — Estado da thread → evento JFR**

| Situação | Estado | Evento |
|---|---|---|
| Bloqueada entrando em `synchronized` | `BLOCKED` | `jdk.JavaMonitorEnter` |
| Em `Object.wait()` | `WAITING` | `jdk.JavaMonitorWait` |
| Em `LockSupport.park()` — `j.u.c.`, pools, filas | `WAITING`/`TIMED_WAITING` | `jdk.ThreadPark` |
| Monitor promovido a heavyweight | — | `jdk.JavaMonitorInflate` |

> **Armadilha:** os três primeiros eventos têm `threshold` de **20 ms** em `default.jfc` e **10 ms** em `profile.jfc`. Contenção de granularidade fina — o caso mais comum em código bem escrito — é **invisível** nas configurações padrão. Para investigar, baixe o limiar explicitamente: `jfr configure jdk.JavaMonitorEnter#threshold=1ms`. E note que um programa com data race pode não ter contenção alguma: o JFR de um serviço quebrado por falta de `volatile` parece perfeitamente saudável.

### ThreadSanitizer: status real

Existe um esforço de integrar o ThreadSanitizer ao HotSpot para detectar data races em código Java e JNI (JDK-8208520, com JEP em rascunho). Ele **não está disponível em nenhuma distribuição do JDK 25**: exige compilar o OpenJDK a partir da branch `tsan` com `--use-tsan` e executar com `-XX:+TSan`. Vale conhecer como direção do ecossistema, não como ferramenta de trabalho hoje.

---

## 6. Metodologia Prática

### Do sintoma ao diagnóstico

```
1. CLASSIFICAR o sintoma
   ├── Thread que não termina .................. flag sem volatile
   ├── Campo não-nulo lido como null ........... publicação insegura / this escapou
   ├── Contador que perde incrementos .......... read-modify-write sem atomicidade
   ├── Coleção vista incompleta ................ publicação sem barreira
   └── Só falha em aarch64 ..................... reordenamento mascarado pelo TSO

2. ISOLAR o campo
   ├── Quem escreve? Quem lê?
   ├── Existe happens-before entre a escrita e a leitura?
   └── Qual regra da Tabela 1.5.1-3 o estabeleceria?

3. VERIFICAR (em ordem de custo crescente)
   ├── SpotBugs / Error Prone .................. segundos, no CI
   ├── Revisão da cadeia de happens-before ..... minutos, no papel
   └── jcstress ................................ horas, e prova o ponto

4. CORRIGIR pelo tipo de acesso
   ├── Publicação única, leitura frequente ..... volatile (ou setRelease/getAcquire)
   ├── Read-modify-write ....................... Atomic* / LongAdder
   ├── Invariante entre múltiplos campos ....... synchronized / ReentrantLock
   └── Objeto imutável ......................... campos final, sem this escapando

5. VALIDAR
   └── jcstress no padrão corrigido, em x86 E em aarch64
```

### Escolhendo a primitiva

**Tabela 1.5.1-8 — Matriz de decisão**

| Situação | Primitiva | Por quê |
|---|---|---|
| Flag booleana, uma escreve, várias leem | `volatile boolean` | Visibilidade sem custo de lock |
| Publicar objeto construído localmente | `volatile` na referência | Piggyback arrasta a construção |
| Contador, contenção baixa | `AtomicLong` | CAS único, valor exato imediato |
| Contador, contenção alta | `LongAdder` | Distribui em células; `sum()` reconcilia |
| Invariante entre dois ou mais campos | `synchronized` | Atomicidade do bloco, não do campo |
| Leitura muito mais frequente que escrita, latência crítica | `VarHandle` acquire/release | Evita a barreira StoreLoad |
| Dado que nunca muda após construção | `final` | Publicação segura de graça |

> **Insight:** a pergunta que resolve a maior parte dos casos não é "qual primitiva é mais rápida", e sim **"qual é a unidade de atomicidade que o meu invariante exige?"**. Se o invariante é "estes dois campos são consistentes entre si", nenhuma quantidade de `volatile` resolve — `volatile` protege campos individualmente, e o invariante vive entre eles. Esse é o erro do anti-pattern 2 da Seção 9, e é o erro que aparece disfarçado em código que "usa concorrência corretamente" porque todo campo compartilhado está marcado.

### Investigação em produção

1. **Não instrumente o laço quente com log.** A sincronização interna do appender introduz happens-before acidental e o sintoma desaparece — você perde a reprodução e conclui que consertou.
2. **Colete o thread dump certo.** Em aplicações com virtual threads, `jstack` não as lista; use `jcmd <pid> Thread.dump_to_file -format=json` (Módulo 1.5.2).
3. **Rode o CI em aarch64.** Se a frota tem instâncias Graviton ou desenvolvedores em Apple Silicon, um job de CI naquela arquitetura é a defesa mais barata contra a classe inteira de bugs deste módulo.
4. **Trate `volatile` ausente como defeito de segurança, não de estilo.** O custo de adicionar é uma barreira; o custo de omitir é um incidente não reproduzível.

---

## 7. Hands-on / Laboratório

### Objetivo

Reproduzir os dois modos de falha centrais — visibilidade e atomicidade — com os seus números, e observar o momento exato em que o JIT muda o comportamento do programa.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos físicos
RAM:      mínimo 2 GB disponíveis
SO:       Linux x86-64 (referência). Em aarch64 os efeitos são MAIS
          frequentes — se tiver acesso, rode nos dois.
Tempo:    ~4 min de execução + 45 min de análise
```

Reaproveite o projeto do laboratório 1.1.1 — `pom.xml`, `Dockerfile` e JMH já estão configurados. Crie os arquivos abaixo em `src/main/java/lab/`.

### Parte 1 — Visibilidade: o laço que não termina

**Listing 1.5.1-2 — `src/main/java/lab/VisibilityBroken.java`**

```java
package lab;

public class VisibilityBroken {

    static boolean stopped = false;          // sem volatile

    public static void main(String[] args) throws Exception {
        Thread worker = new Thread(() -> {
            long count = 0;
            while (!stopped) { count++; }
            System.out.printf("worker terminou após %,d iterações%n", count);
        });
        worker.setDaemon(true);              // não segura a JVM se travar
        worker.start();

        Thread.sleep(1000);                  // tempo para o C2 compilar o laço
        stopped = true;
        worker.join(5000);

        System.out.println(worker.isAlive()
            ? "TRAVOU — o worker não viu stopped=true"
            : "terminou (o efeito nem sempre reproduz; ver nota)");
    }
}
```

**Listing 1.5.1-3 — `src/main/java/lab/VisibilityFixed.java`**

Idêntico, com uma única mudança:

```java
    static volatile boolean stopped = false;
```

```bash
mvn -q clean package

java -cp target/benchmarks.jar lab.VisibilityBroken
java -cp target/benchmarks.jar lab.VisibilityFixed

# Para ver a causa, e não apenas o efeito:
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation \
     -cp target/benchmarks.jar lab.VisibilityBroken 2>&1 | grep -i visibility
```

> **Medido:** os números são os que **você** vai obter. A relação a observar é qualitativa e tem uma ressalva honesta: `VisibilityBroken` **provavelmente** trava, mas não é garantido — o JMM permite que a thread veja a mudança, apenas não obriga. Se não travar na sua máquina, aumente o `sleep` para dar mais tempo ao C2, ou rode com `-XX:-TieredCompilation` para forçar C2 direto. `VisibilityFixed` termina sempre, em qualquer máquina, imediatamente. Essa assimetria — um lado "quase sempre", o outro "sempre" — é a lição do laboratório.

### Parte 2 — Atomicidade: o contador que perde incrementos

**Listing 1.5.1-4 — `src/main/java/lab/CounterRace.java`**

```java
package lab;

import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.LongAdder;

public class CounterRace {

    static final int THREADS = 8;
    static final int INCREMENTS = 200_000;
    static final long EXPECTED = (long) THREADS * INCREMENTS;

    static long plain;
    static volatile long vol;
    static final AtomicLong atomic = new AtomicLong();
    static final LongAdder adder = new LongAdder();

    public static void main(String[] args) throws Exception {
        run("long simples",    () -> plain++);
        run("volatile long",   () -> vol++);
        run("AtomicLong",      atomic::incrementAndGet);
        run("LongAdder",       adder::increment);

        System.out.printf("%nesperado em todos os casos: %,d%n", EXPECTED);
    }

    static void run(String nome, Runnable increment) throws Exception {
        Thread[] ts = new Thread[THREADS];
        long t0 = System.nanoTime();
        for (int i = 0; i < THREADS; i++) {
            ts[i] = new Thread(() -> {
                for (int j = 0; j < INCREMENTS; j++) increment.run();
            });
        }
        for (Thread t : ts) t.start();
        for (Thread t : ts) t.join();
        long ms = (System.nanoTime() - t0) / 1_000_000;

        long got = switch (nome) {
            case "long simples"  -> plain;
            case "volatile long" -> vol;
            case "AtomicLong"    -> atomic.get();
            default              -> adder.sum();
        };
        System.out.printf("%-15s → %,12d  (perdeu %,10d)  %4d ms%n",
                          nome, got, EXPECTED - got, ms);
    }
}
```

```bash
java -cp target/benchmarks.jar lab.CounterRace
```

> **Medido:** execute e registre os seus números. O padrão a observar, em ordem de grandeza: `long simples` e `volatile long` **ambos perdem** incrementos, e frequentemente o `volatile` perde *mais*, porque a barreira torna a janela entre leitura e escrita mais visível entre núcleos — resultado contraintuitivo que é a razão de ser do laboratório. `AtomicLong` e `LongAdder` acertam sempre. Em tempo, sob esta contenção, `LongAdder` tende a superar `AtomicLong`, e ambos tendem a ser mais lentos que o `long` simples — que está errado, e por isso é rápido.

### Critério de sucesso

Você concluiu o laboratório quando conseguir responder, com os seus números na mão:

- [ ] `VisibilityFixed` termina em toda execução; `VisibilityBroken` trava em pelo menos uma de cinco execuções (ou você explica por que não travou na sua configuração).
- [ ] `long simples` e `volatile long` perdem incrementos; a diferença entre eles não é de corretude, e você sabe dizer por quê.
- [ ] `AtomicLong` e `LongAdder` produzem exatamente `EXPECTED` em todas as execuções.
- [ ] O `Publication` do jcstress (Seção 5) passa com `volatile` no `guard`.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.** Os números são ilustrativos da forma do problema, não medições colhidas.

### Caso 1 — O cache que servia mapas vazios

**Sintoma.** Um serviço de roteamento de requisições passou a devolver `404` para rotas válidas, de forma intermitente, apenas nos primeiros segundos após cada deploy. Depois de alguns segundos, estabilizava sozinho e não voltava a ocorrer até o próximo rollout.

**Primeira hipótese, errada.** A equipe atribuiu ao *readiness probe* liberando tráfego cedo demais e aumentou o `initialDelaySeconds`. A frequência caiu, o que reforçou a hipótese — e o problema continuou aparecendo em rollouts sob carga.

**O que a evidência mostrou.** O SpotBugs, habilitado no CI por outro motivo, apontou `IS2_INCONSISTENT_SYNC` em uma classe `RouteTable`. O campo `Map<String, Route> routes` era escrito por um método `reload()` chamado na inicialização e lido pelas threads de request, sem nenhuma sincronização.

**Causa raiz.** O `reload()` fazia `routes = new HashMap<>()` e em seguida populava o mapa. Sem happens-before entre essa construção e a leitura pelas threads de request, uma thread podia enxergar a referência não-nula do mapa com parte — ou nenhuma — das entradas. Aumentar o delay do probe apenas reduziu a janela.

**Correção.** Construir localmente e publicar de uma vez, com a referência `volatile`:

```java
private volatile Map<String, Route> routes = Map.of();

void reload(List<Route> novas) {
    Map<String, Route> tmp = new HashMap<>();
    for (Route r : novas) tmp.put(r.path(), r);
    routes = Map.copyOf(tmp);      // única escrita, publica tudo
}
```

**Lição metodológica.** O sintoma sugeria uma causa temporal ("cedo demais") e havia uma correção temporal que *melhorava a métrica*. Toda vez que a mitigação reduz a frequência sem eliminar o caso, vale suspeitar de que ela apenas encolheu a janela de uma corrida — e não fechou.

### Caso 2 — Métricas que só mentiam em Graviton

**Sintoma.** Depois de migrar parte da frota para instâncias aarch64 por custo, o total de eventos reportado pelo serviço de analytics passou a divergir da auditoria de log — subcontando de forma consistente, e apenas nas instâncias novas.

**O que a evidência mostrou.** O JFR não mostrava contenção relevante: nenhum `jdk.JavaMonitorEnter` acima do limiar. O sistema parecia saudável e rápido. A análise estática apontou `VO_VOLATILE_INCREMENT` em `EventTracker.eventCount`.

**Causa raiz.** O campo era `volatile long` e o código fazia `eventCount++`. `volatile` dá visibilidade e ordenamento, não atomicidade de leitura-modificação-escrita — o incremento continua sendo três operações. Em x86 o padrão também perdia incrementos, apenas em taxa baixa o bastante para caber na margem de tolerância do relatório; o modelo de memória mais fraco do aarch64 aumentou a taxa até ficar visível.

**Correção.** `LongAdder`, por ser um contador de escrita intensa e leitura rara:

```java
private final LongAdder eventCount = new LongAdder();
void recordEvent() { eventCount.increment(); }
long total()       { return eventCount.sum(); }
```

**Lição metodológica.** Duas, e ambas caras. Primeira: **o JFR estar limpo não é evidência de ausência de bug de concorrência** — ele mede contenção, e um data race não gera contenção. Segunda: a migração de arquitetura não *causou* o defeito; ela **revelou** um defeito que já estava em produção havia anos. Toda mudança de plataforma é, na prática, uma auditoria involuntária do modelo de memória da sua base de código.

---

## 9. Anti-patterns

### 1. Assumir que a ordem textual vale entre threads

```java
// Errado
Config config;
boolean initialized = false;

// Thread 1                    // Thread 2
config = new Config();         if (initialized) {
initialized = true;                config.get("k");   // pode ser null
                               }
```

Sem happens-before, o compilador e a CPU podem tornar as duas escritas visíveis em qualquer ordem. A correção é marcar **a âncora** como `volatile` — não o campo de dados:

```java
Config config;                     // continua simples
volatile boolean initialized;      // a âncora publica config por piggyback
```

E respeitar a ordem nos dois lados: escrever `config` antes de `initialized`, ler `initialized` antes de `config`.

### 2. `volatile` em operação composta

```java
// Errado: volatile não torna a operação atômica
volatile int balance = 1000;
balance -= 100;     // leitura, subtração, escrita — três passos

// Errado também, e mais insidioso: o invariante vive ENTRE os campos
volatile int available;
volatile int inUse;
// não existe instante em que os dois sejam lidos consistentemente

// Certo para um contador único
AtomicInteger balance = new AtomicInteger(1000);
balance.addAndGet(-100);

// Certo quando o invariante abrange mais de um campo
synchronized (this) {
    if (balance < valor) throw new InsufficientFundsException();
    balance -= valor;
}
```

### 3. Publicar coleção mutável sem barreira

```java
// Errado
Map<String, Handler> handlers;
void init() {
    handlers = new HashMap<>();
    handlers.put("GET", new GetHandler());   // outra thread pode ver o mapa vazio
}

// Certo — construir local, publicar uma vez
volatile Map<String, Handler> handlers = Map.of();
void init() {
    Map<String, Handler> tmp = new HashMap<>();
    tmp.put("GET", new GetHandler());
    handlers = Map.copyOf(tmp);
}

// Certo quando há mutação concorrente de verdade
final Map<String, Handler> handlers = new ConcurrentHashMap<>();
```

### 4. Deixar `this` escapar do construtor

```java
// Errado — o registro publica o objeto antes de ele existir por completo
class EventListener {
    final String name;
    EventListener(String name) {
        Registry.register(this);   // this escapa aqui
        this.name = name;          // outra thread pode ler null
    }
}

// Certo — factory publica depois de construir
class EventListener {
    final String name;
    private EventListener(String name) { this.name = name; }

    static EventListener create(String name) {
        EventListener l = new EventListener(name);
        Registry.register(l);
        return l;
    }
}
```

A forma disfarçada mais comum: iniciar uma thread dentro do construtor. `new Thread(this).start()` publica `this` antes de a subclasse ter executado o próprio construtor.

### 5. Sincronizar em monitores diferentes

```java
// Errado — nenhum happens-before entre os dois métodos
class Cache {
    private final Map<String, String> data = new HashMap<>();

    public synchronized void put(String k, String v) {   // monitor: this
        data.put(k, v);
    }

    public String get(String k) {
        synchronized (data) {                            // monitor: data
            return data.get(k);
        }
    }
}
```

A regra é `unlock(m)` hb `lock(m)` **para o mesmo `m`**. Monitores diferentes não se comunicam. O código acima tem toda a aparência de estar sincronizado e não tem nenhuma das garantias — o pior tipo de defeito, porque sobrevive à revisão. O SpotBugs pega este caso com `IS2_INCONSISTENT_SYNC`.

### 6. Confiar em `sleep` como sincronização

```java
worker.start();
Thread.sleep(100);      // "tempo suficiente para inicializar"
usar(worker.resultado);
```

`Thread.sleep` não estabelece happens-before com nada. O código acima está errado mesmo que o sleep seja de uma hora — ele apenas torna a falha rara o bastante para passar em teste e aparecer em produção. Use `join()`, um `CountDownLatch`, ou um `Future`.

---

## 10. Checklist Operacional

### Revisão de código concorrente

- [ ] Todo campo escrito por uma thread e lido por outra tem happens-before estabelecido por uma das regras da Tabela 1.5.1-3?
- [ ] Flags de controle entre threads são `volatile`?
- [ ] Operações de leitura-modificação-escrita (`++`, `+=`, check-then-act) usam `Atomic*`, `LongAdder` ou lock?
- [ ] Invariantes que abrangem mais de um campo estão sob **um único** lock, e não sob campos `volatile` individuais?
- [ ] Objetos publicados entre threads o são via `volatile`, `synchronized`, `Atomic*`, ou têm apenas campos `final`?
- [ ] Nenhum construtor deixa `this` escapar — inclusive por `new Thread(this)` ou registro em coleção estática?
- [ ] Double-checked locking, se existir, tem o campo `volatile`? (Ou foi substituído por holder estático?)
- [ ] Blocos `synchronized` que protegem o mesmo dado usam o mesmo monitor?
- [ ] `long`/`double` compartilhados sem `volatile` foram revisados quanto à atomicidade (JLS §17.7)?
- [ ] SpotBugs e Error Prone estão no CI, falhando o build, sem supressões nas classes concorrentes?

### Investigação de incidente

- [ ] O sintoma é visibilidade (nunca vê), atomicidade (perde atualizações) ou ordenamento (vê pela metade)?
- [ ] A mitigação testada apenas reduziu a frequência? Se sim, suspeite de janela de corrida encolhida, não fechada.
- [ ] Thread dump coletado com `jcmd Thread.dump_to_file -format=json` (necessário se houver virtual threads)?
- [ ] JFR coletado — e você lembrou que ele mostra **contenção**, não races, e que o `threshold` padrão esconde eventos curtos?
- [ ] A análise estática foi rodada sobre o código suspeito antes de qualquer hipótese elaborada?
- [ ] O padrão suspeito foi reduzido a um teste jcstress?
- [ ] A correção foi validada em x86 **e** em aarch64?

---

## 11. Deep Dive

### O custo relativo das primitivas, medido por você

Tabelas de "quantas vezes mais caro" circulam bastante e envelhecem mal: os números dependem de microarquitetura, de contenção, de o campo estar em cache e da versão do JIT. Em vez de reproduzir uma, o caminho honesto é medir a sua:

**Listing 1.5.1-5 — esqueleto de benchmark**

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Benchmark)
public class AccessModeBenchmark {

    int plain;
    volatile int vol;
    final AtomicInteger atomic = new AtomicInteger();
    static final VarHandle VH;   // sobre 'plain', ver Seção 4

    @Benchmark public int  readPlain()    { return plain; }
    @Benchmark public int  readVolatile() { return vol; }
    @Benchmark public int  readAcquire()  { return (int) VH.getAcquire(this); }
    @Benchmark public void writePlain()   { plain = 1; }
    @Benchmark public void writeVolatile(){ vol = 1; }
    @Benchmark public void writeRelease() { VH.setRelease(this, 1); }
    @Benchmark public int  cas()          { return atomic.incrementAndGet(); }
}
```

```bash
java -jar target/benchmarks.jar AccessModeBenchmark -prof perfasm
```

O que a **forma** do resultado deve mostrar, e que vale em qualquer máquina:

- Em x86, `readVolatile` fica próximo de `readPlain`; `writeVolatile` fica bem acima de `writePlain`, e `-prof perfasm` mostra o `lock addl` responsável.
- Em aarch64, a assimetria diminui: `ldar` e `stlr` custam nos dois lados.
- `writeRelease` deve ficar entre `writePlain` e `writeVolatile` — é o argumento inteiro a favor de `VarHandle`.

### `Thread.onSpinWait()`: o que ele é e o que não é

```java
while (!flag) {
    Thread.onSpinWait();
}
```

`Thread.onSpinWait` (JDK 9, JEP 285) é um intrínseco que emite uma instrução de hint ao processador — `pause` em x86, `isb` em aarch64. Ela sinaliza que o núcleo está em espera ocupada, permitindo reduzir consumo de energia, liberar recursos para o outro hyperthread e evitar a penalidade de *memory order violation* ao sair do laço.

E é só isso. `onSpinWait` **não** insere safepoint, **não** cede a CPU ao escalonador e, crucialmente, **não substitui `volatile`**: o laço acima só termina se `flag` for `volatile` (ou lido por um `VarHandle` com pelo menos modo opaque). O hint melhora o comportamento de um spin correto; não conserta um spin incorreto.

### Correspondência com o modelo de memória de C++11

O JMM e o modelo de C++11 foram desenvolvidos com influência mútua, e os modos do `VarHandle` mapeiam quase diretamente. A tabela é útil quando você lê material de outra comunidade — a literatura de lock-free é majoritariamente escrita em C++.

**Tabela 1.5.1-9 — Java ↔ C++11**

| Java | C++11 |
|---|---|
| `VH.get` / `VH.set` (plain) | (sem equivalente exato — mais fraco que `relaxed`) |
| `VH.getOpaque` / `setOpaque` | `memory_order_relaxed` |
| `VH.getAcquire` | `memory_order_acquire` |
| `VH.setRelease` | `memory_order_release` |
| Campo `volatile`, `getVolatile`/`setVolatile` | `memory_order_seq_cst` |
| `VH.compareAndSet` | `compare_exchange_strong(seq_cst)` |
| `VH.weakCompareAndSetPlain` | `compare_exchange_weak(relaxed)` |

A diferença conceitual que não aparece na tabela: em C++ um data race é comportamento indefinido; em Java, não. Isso torna certas técnicas legais em Java que seriam ilegais em C++ — e é a razão de o modo *plain* do Java não ter equivalente: ele é mais fraco que `relaxed` e ainda assim seguro.

### CAS forte e CAS fraco

```java
// Forte: só retorna false se o valor realmente não era o esperado
boolean ok = VH.compareAndSet(obj, esperado, novo);

// Fraco: pode falhar espuriamente mesmo com o valor correto.
// Mais barato em aarch64 (LL/SC não precisa reiniciar a reserva).
// Só faz sentido dentro de laço de retry:
int prev;
do {
    prev = (int) VH.getAcquire(obj);
} while (!VH.weakCompareAndSetRelease(obj, prev, prev + 1));
```

Em x86 os dois compilam para `cmpxchg` e a diferença é nula. Em aarch64, o CAS fraco mapeia melhor para o par `ldxr`/`stxr` e evita reiniciar a reserva de linha de cache. Usar o fraco fora de um laço de retry é um bug.

### O padrão do Disruptor

O LMAX Disruptor é o exemplo canônico de aplicar tudo isto ao mesmo tempo. Ele passa mensagens entre threads por um ring buffer, e a publicação de cada slot funciona assim:

1. O produtor escreve os campos do slot com escritas **comuns** — nenhuma barreira, nenhum custo.
2. Ao terminar, publica a sequência com um único **`setRelease`**.
3. O consumidor lê a sequência com **`getAcquire`** e, se avançou, lê os campos do slot com leituras comuns.

Uma barreira por mensagem, em vez de uma por campo — piggyback da Seção 4 aplicado com disciplina. O ganho não vem de "não usar locks": vem de reduzir o número de pontos de ordenamento ao mínimo que o invariante exige. É o mesmo raciocínio que a Seção 6 pede na escolha da primitiva, levado ao limite.

---

## 12. Exercícios

### Básico

**B1.** No código abaixo, `consumer()` pode imprimir `0`? Pode não terminar nunca? Justifique cada resposta pela regra do JMM que falta, e corrija com a menor mudança possível.

```java
class SharedState {
    int data;
    boolean ready;

    void producer() { data = 42; ready = true; }
    void consumer() { while (!ready) {} System.out.println(data); }
}
```

**B2.** Para cada cenário, escolha a primitiva e justifique em uma frase: (a) flag de shutdown, uma escreve e várias leem; (b) contador de requisições com oito threads escrevendo continuamente; (c) objeto de configuração imutável publicado uma vez; (d) débito em saldo que precisa verificar se há fundos antes de subtrair.

**B3.** Por que `Thread.sleep(100)` entre iniciar uma thread e ler o resultado dela não é sincronização? Qual regra da Tabela 1.5.1-3 você usaria no lugar?

### Intermediário

**I1.** Explique por que o double-checked locking sem `volatile` falha, identificando **qual** das três operações de `new Singleton()` pode ser observada fora de ordem e **por que a primeira verificação estar fora do lock** é essencial para o bug existir. Depois reescreva com o padrão de holder estático e explique por que ele não precisa de `volatile` nem de lock.

**I2.** Construa a cadeia completa de happens-before para o trecho abaixo, nomeando a regra usada em cada elo, e conclua se a leitura de `result` é segura.

```java
int result = 0;
volatile boolean done = false;

// Thread 1                       // Thread 2
result = compute();               while (!done) { Thread.onSpinWait(); }
done = true;                      System.out.println(result);
```

**I3.** Um colega propõe substituir `volatile boolean flag` por `AtomicBoolean flag` "para ficar mais seguro". O que muda em termos de garantias do JMM? Em que situação a troca seria justificada?

### Avançado

**A1.** Implemente o contador do Listing 1.5.1-5 usando `VarHandle` com `getAcquire` e `weakCompareAndSetRelease`, e compare o throughput com `AtomicInteger.incrementAndGet()` e `LongAdder` em 1, 4 e 8 threads via JMH. Explique a forma das três curvas — em particular, por que a ordem entre elas se inverte conforme a contenção aumenta.

**A2.** Escreva o teste jcstress do padrão *store buffering* abaixo, primeiro com os campos simples e depois com os dois `volatile`. Enumere os quatro outcomes, marque corretamente qual é `FORBIDDEN` em cada versão e explique por que o resultado `(0,0)` é observável em x86 apesar de o TSO ser um modelo "forte".

```
int x, y;                        // versão 1: simples; versão 2: volatile
Ator 1: x = 1; r1 = y;
Ator 2: y = 1; r2 = x;
```

**A3.** A classe abaixo é acessada concorrentemente por `get()`, `put()` e `evict()`. Identifique **todos** os defeitos de concorrência, classifique cada um (visibilidade, atomicidade, invariante entre campos ou race condition de lógica), e proponha a correção de menor custo para cada um — justificando por que não basta marcar tudo como `volatile`.

```java
class LocalCache {
    private Map<String, byte[]> cache = new HashMap<>();
    private int hitCount = 0;
    private int missCount = 0;
    private long lastEviction = 0;

    public byte[] get(String key) {
        byte[] v = cache.get(key);
        if (v != null) hitCount++; else missCount++;
        return v;
    }
    public void put(String k, byte[] v) { cache.put(k, v); }
    public void evict() {
        cache.clear();
        lastEviction = System.currentTimeMillis();
    }
}
```

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1:** Sim para as duas perguntas, e são falhas independentes. *Não terminar:* `ready` não é `volatile`, então o C2 pode manter a leitura em registrador e o laço nunca reler a memória — falta a regra **volatile**. *Imprimir 0:* mesmo que `ready` seja eventualmente visto, sem happens-before entre `data = 42` e a leitura de `data` não há garantia sobre a ordem — as duas escritas podem ficar visíveis em qualquer ordem. A menor correção conserta as duas: marcar **apenas `ready`** como `volatile`. `data` continua sendo campo simples e é publicado por piggyback, porque `data = 42` precede `ready = true` na program order da mesma thread. Marcar `data` também funcionaria, mas é custo desnecessário — e, se você marcar só `data` e não `ready`, não conserta nada.

**B2:** (a) `volatile boolean` — precisa de visibilidade, não de atomicidade composta. (b) `LongAdder` — contenção alta com leitura rara é exatamente o caso de uso; `AtomicLong` funcionaria, mas oito threads em CAS sobre a mesma linha de cache degradam. (c) Campos `final` no objeto; a publicação da referência não precisa nem de `volatile` se todos os campos forem `final` e `this` não escapar — embora publicar via `volatile` seja mais defensivo se a classe evoluir. (d) `synchronized` (ou `ReentrantLock`): o invariante "não ficar negativo" abrange a verificação **e** a subtração, e nenhuma operação atômica de campo único cobre isso — `AtomicInteger` só resolveria com um laço de `compareAndSet`, que é a mesma exclusão mútua escrita à mão.

**B3:** Porque nenhuma regra da Tabela 1.5.1-3 menciona `sleep`. Happens-before não é uma relação temporal, e passar tempo não cria ordem — o JIT continua autorizado a manter valores em registrador e o hardware a adiar escritas. O sleep apenas torna a falha improvável o bastante para escapar dos testes. No lugar: `join()` (regra thread join), um `CountDownLatch.await()`, ou `Future.get()` — todos estabelecem happens-before de verdade.

**I1:** A operação observada fora de ordem é a **atribuição da referência a `instance`**, que pode se tornar visível antes de as escritas do construtor se tornarem visíveis. A primeira verificação estar fora do lock é essencial porque é ela que permite a uma segunda thread ler `instance` **sem adquirir o monitor** — e portanto sem estabelecer `unlock(m)` hb `lock(m)` com a thread que construiu. Se todas as leituras fossem feitas dentro do bloco `synchronized`, a regra do monitor garantiria a visibilidade completa e o padrão seria correto (embora sem o ganho de desempenho que motiva o DCL). Marcar `instance` como `volatile` conserta porque a leitura volatile passa a ter happens-before com a escrita volatile, arrastando o construtor junto. *O holder estático:* `Holder.INSTANCE` só é inicializado quando `Holder` é usada pela primeira vez, e a JVM garante que `<clinit>` roda uma única vez, com happens-before para todos os usos — a exclusão mútua é feita pelo mecanismo de inicialização de classes, dentro da JVM, e depois da primeira vez o acesso é a um campo estático `final` que o JIT constant-folda. Você obtém lazy, thread-safe e custo zero no caminho quente.

**I2:** A cadeia tem quatro elos: (1) `result = compute()` hb `done = true` por **program order** (mesma thread); (2) `done = true` hb a leitura de `done` que retorna `true`, por **regra volatile**; (3) essa leitura hb `println(result)` por **program order**; (4) por **transitividade**, `result = compute()` hb `println(result)`. A leitura é segura e imprime o valor computado. Detalhe importante: o `onSpinWait` é irrelevante para a corretude — ele é um hint de desempenho. O que faz o laço terminar é `done` ser `volatile`; sem isso, nem o `onSpinWait` nem qualquer outra coisa impede o hoisting.

**I3:** Em termos de garantias do JMM, **nada muda** para leitura e escrita simples: `AtomicBoolean.get()`/`set()` têm exatamente a semântica de leitura e escrita `volatile` — internamente é um campo `volatile int`. A troca custa uma indireção de objeto e um pouco de footprint sem comprar garantia nenhuma. Ela se justifica quando você precisa de **operações compostas atômicas** sobre a flag: `compareAndSet` (fazer algo uma única vez, vencendo a corrida com outras threads) ou `getAndSet` (ler e trocar em um passo). Se o código só faz `flag = true` e `if (flag)`, `volatile boolean` é a escolha correta e o `AtomicBoolean` é cerimônia.

**A1:** Estrutura: três benchmarks JMH com `@Threads({1,4,8})`, mesma operação lógica de incremento. *A forma esperada:* com **1 thread**, `AtomicInteger` tende a vencer — é uma única operação `lock`-ada, sem indireção, e o `LongAdder` paga o custo de checar se precisa de células. Com **4 e 8 threads**, a ordem se inverte: o `AtomicInteger` coloca todas as threads em CAS sobre a **mesma linha de cache**, e cada falha de CAS exige recarregar a linha do outro núcleo — o custo cresce mais que linearmente com a contenção. O `LongAdder` distribui as escritas em células separadas (com padding para evitar false sharing, tema do Módulo 1.7.2) e escala quase linearmente, pagando na hora do `sum()`. A versão com `VarHandle` e `weakCompareAndSetRelease` deve ficar próxima do `AtomicInteger` — porque é essencialmente a mesma coisa — com vantagem mensurável em aarch64, onde o CAS fraco e o modo release evitam barreiras que a versão `volatile` impõe. *A conclusão que interessa:* a escolha da primitiva depende da contenção esperada, não de uma ordem fixa de "mais rápido".

**A2:** Os quatro outcomes são `(0,0)`, `(0,1)`, `(1,0)` e `(1,1)`. *Com campos simples:* todos os quatro são `ACCEPTABLE`, e `(0,0)` deve ser marcado `ACCEPTABLE_INTERESTING` — é o resultado que revela o reordenamento. *Com os dois campos `volatile`:* `(0,0)` passa a ser `FORBIDDEN`, e os outros três continuam aceitáveis. *Por que `(0,0)` é observável em x86:* porque é exatamente o reordenamento **StoreLoad**, o único que o TSO permite. Cada thread coloca sua escrita no store buffer e segue para a leitura da outra variável, que ainda não foi escrita — as duas leem `0`. Nenhuma escrita "sumiu": as duas estão pendentes nos buffers. Isso mostra que "TSO é forte" significa "forte comparado ao aarch64", não "sequencialmente consistente". A escrita `volatile` em x86 emite a operação `lock`-ada justamente para drenar o store buffer e proibir esse caso, e é essa instrução que você paga. *Erro comum:* marcar `(1,0)` como proibido. Ele é trivialmente alcançável — basta o Ator 2 executar inteiro antes do Ator 1.

**A3:** São quatro defeitos de três naturezas distintas. **(i) `HashMap` sob mutação concorrente** — o mais grave, e não é só visibilidade: `put()` e `clear()` concorrentes podem corromper a estrutura interna (em versões antigas, laço infinito no resize; em qualquer versão, entradas perdidas). *Correção:* `ConcurrentHashMap`, e o campo deve ser `final`. **(ii) `hitCount++`/`missCount++`** — atomicidade: leitura-modificação-escrita sem sincronização perde incrementos. *Correção:* `LongAdder`, que é o caso de uso exato (escrita intensa, leitura rara). Marcar como `volatile` **não** resolve — é o anti-pattern 2. **(iii) `lastEviction`** — visibilidade pura: `long` escrito por uma thread e lido por outra, sem barreira, e ainda por cima sem garantia de atomicidade da escrita de 64 bits (JLS §17.7). *Correção:* `volatile long` basta, porque a escrita é isolada e não participa de invariante. **(iv) `get()` como um todo** — race condition de lógica, não data race: entre `cache.get()` retornar não-nulo e o incremento de `hitCount`, um `evict()` pode ter limpado o mapa, e a métrica passa a contar um hit em algo que já não existe. Isso é inerente e **não deve** ser corrigido com lock: torná-lo atômico exigiria serializar todo `get()`, matando o desempenho para tornar exata uma métrica aproximada. *A resposta central da questão:* marcar tudo como `volatile` falharia em (i) — porque `volatile` protege a **referência**, não o conteúdo do objeto apontado — e em (ii), porque `volatile` não dá atomicidade de RMW. Cada defeito exige a primitiva do seu tipo, e reconhecer o tipo é o trabalho.

</details>

---

## 13. Resumo Executivo

- **O JMM é um contrato sobre reordenamentos, não sobre caches.** As caches já são coerentes; o que precisa ser comprado é ordem — do JIT, do processador e do store buffer.
- **Happens-before é a única moeda.** Onde não existe uma das regras da Tabela 1.5.1-3 ligando uma escrita a uma leitura, não existe garantia — e nenhuma quantidade de código defensivo compensa.
- **Happens-before não é tempo.** "A hb B" significa que, se B acontecer, ele enxerga A. `volatile` não torna a mudança visível *mais rápido*; torna-a visível.
- **Uma escrita `volatile` publica tudo que veio antes dela na mesma thread.** É o piggyback, e é o que torna uma única variável âncora suficiente para publicar uma estrutura inteira — desde que a ordem seja respeitada nos dois lados.
- **`volatile` dá visibilidade e ordenamento, não atomicidade de leitura-modificação-escrita.** `counter++` em campo `volatile` perde incrementos, e frequentemente perde mais que o campo simples.
- **Se o invariante vive entre dois campos, nenhum `volatile` o protege.** A pergunta certa é qual é a unidade de atomicidade que o invariante exige, e a resposta define a primitiva.
- **Sob TSO (x86), o reordenamento permitido é StoreLoad: uma leitura posterior passa à frente de uma escrita anterior.** Por isso, em x86, a leitura `volatile` é praticamente gratuita e a escrita não é. Em aarch64 os dois lados custam.
- **Campos `final` publicam com segurança de graça**, mesmo por publicação insegura — desde que `this` não escape do construtor.
- **Double-checked locking exige `volatile`; o holder estático não exige nada.** A inicialização de classe já fornece a garantia, com custo zero no caminho quente.
- **`Thread.onSpinWait` é um hint de microarquitetura** (`pause`/`isb`). Não insere safepoint, não cede CPU e não substitui `volatile`.
- **Análise estática pega a maior parte dos casos por alguns segundos de CI.** `IS2_INCONSISTENT_SYNC`, `DC_DOUBLECHECK` e `VO_VOLATILE_INCREMENT` cobrem três dos seis anti-patterns deste módulo.
- **O JFR mede contenção, não races.** Um serviço quebrado por falta de `volatile` aparece perfeitamente saudável no JFR — e os eventos de monitor ainda têm threshold de 20 ms por padrão.
- **Migrar de x86 para aarch64 é uma auditoria involuntária do seu modelo de memória.** Os bugs não são criados pela migração; são revelados por ela.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.5.2

Este módulo tratou de **o que acontece quando duas threads tocam o mesmo dado**. O **Módulo 1.5.2 — Threads, Thread Pools e Virtual Threads** trata das threads em si: quanto custam, como são escalonadas, como dimensionar um pool com base em medida em vez de palpite, e o que muda quando a JVM passa a gerenciar a thread em vez do kernel.

### O que você aprenderá

- O custo real de uma thread de plataforma, e por que ele impõe um teto arquitetural ao modelo thread-per-request.
- Como o `ThreadPoolExecutor` decide criar uma thread — e por que ele quase nunca cresce como as pessoas esperam.
- A mecânica de mount/unmount das virtual threads, e por que o JEP 491 (JDK 24) mudou o conselho de migração que ainda circula.
- Dimensionamento de pool pela Lei de Little e pela fórmula de Goetz, com validação.
- Diagnóstico na era das virtual threads: por que `jstack` não as lista.

### Evolução de conhecimento

**Tabela 1.5.1-10 — Do dado para a thread**

| Conceito em 1.5.1 | Como evolui em 1.5.2 |
|---|---|
| `synchronized` e a regra do monitor | O mesmo monitor sob virtual threads, e o que o JEP 491 mudou na implementação |
| Publicação segura entre threads | Publicação entre tasks de um pool, e o problema do `ThreadLocal` reutilizado |
| `volatile` como âncora | `ScopedValue` (JEP 506, final no 25) como contexto imutável por escopo |
| Data race e visibilidade | Contenção e saturação — problemas de throughput, não de corretude |
| jcstress para verificar | JMH e thread dumps para dimensionar |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| [JSR-133 / JLS §17.4 — Memory Model](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4) | Especificação | A definição normativa de happens-before e das regras da Tabela 1.5.1-3. Denso, mas é a fonte. |
| [Aleksey Shipilëv — "Java Memory Model Pragmatics" (transcript, 2014)](https://shipilev.net/blog/2014/jmm-pragmatics/) | Blog | A melhor explicação prática existente, do ponto de vista de quem implementa. Cobre benignidade de races, piggyback e os modos de acesso. |
| [Aleksey Shipilëv — "Close Encounters of The Java Memory Model Kind" (2016)](https://shipilev.net/blog/2016/close-encounters-of-jmm-kind/) | Blog | Os casos de borda: publicação segura de verdade, `final` fields, e por que "funciona na minha máquina" não é evidência. |
| [JEP 193 — Variable Handles](https://openjdk.org/jeps/193) | JEP | A especificação dos modos de acesso da Tabela 1.5.1-5, com a justificativa de cada um. |
| [jcstress — OpenJDK](https://github.com/openjdk/jcstress) | Ferramenta | O harness e, mais valioso, os [samples](https://github.com/openjdk/jcstress/tree/master/jcstress-samples) — dezenas de padrões de concorrência com os outcomes corretos já enumerados. |
| Brian Goetz et al. — *Java Concurrency in Practice*, cap. 3 e 16 | Livro | A ponte entre a especificação e o código de aplicação. As APIs estão datadas (pré-Loom); os conceitos de publicação e confinamento, não. |
| [Doug Lea — "The JSR-133 Cookbook for Compiler Writers"](https://gee.cs.oswego.edu/dl/jmm/cookbook.html) | Referência | As quatro barreiras (LoadLoad, StoreStore, LoadStore, StoreLoad) e o que cada arquitetura exige. Explica a assimetria de custo da Seção 4. |
