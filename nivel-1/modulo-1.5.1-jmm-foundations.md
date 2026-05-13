# Módulo 1.5.1 — JMM Foundations: Happens-Before, Visibilidade, Reordenamento e volatile

> **Pré-requisitos:** Módulo 1.2.1 (Mapa da JVM), Módulo 1.4.1 (JIT Compilation)
> **Tempo estimado:** 3–4 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Programas concorrentes em Java não se comportam da forma que a ordem do código sugere. Processadores, compiladores JIT e hierarquias de cache reordenam operações para maximizar throughput. Em uma única thread esse comportamento é transparente — o resultado final é sempre correto. Entre threads, sem mecanismos de coordenação explícita, uma thread pode ver escritas de outra em ordem diferente da que aconteceram, ou simplesmente nunca vê-las.

O Java Memory Model (JMM) é o conjunto de regras que define quais valores uma thread pode observar ao ler uma variável escrita por outra thread. Sem entender o JMM, qualquer código concorrente que funciona em desenvolvimento é uma aposta: pode falhar em produção sob carga, em hardware com múltiplos sockets, ou após uma otimização do JIT.

### Por que isso importa

Data races são a categoria de bug mais difícil de diagnosticar em sistemas Java:

- **Não determinísticos**: o bug só aparece em certas condições de scheduling de CPU.
- **Não reproduzíveis**: mudam de comportamento entre JVMs, hardwares e versões do JDK.
- **Invisíveis para testes**: testes unitários em uma JVM de desenvolvimento raramente reproduzem o modelo de memória de hardware real.
- **Silenciosos**: o programa continua rodando com dados corrompidos em vez de lançar uma exceção.

### Impacto real em produção

| Sintoma observado | Causa raiz provável |
|---|---|
| Flag de parada de thread nunca é vista | `boolean stopped` sem `volatile` |
| Singleton com estado parcialmente inicializado | Double-checked locking sem `volatile` |
| Contadores perdendo incrementos sob carga | `volatile int counter++` (não atômico) |
| Cache local exibindo dados antigos | Publicação insegura de objetos mutáveis |
| NullPointerException em campo não-null | Objeto visível antes de construtor terminar |

### Sintomas comuns em produção

- Thread que "deveria ter parado" continua rodando indefinidamente.
- `ConfigManager.getInstance()` retorna objeto com campos `null` mesmo após inicialização.
- Contadores de métricas mostram valores impossíveis (negativos, muito baixos).
- Race condition detectada somente em servidores com 32+ cores ou arquitetura ARM.

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**Java Memory Model (JMM):** especificação formal (JSR-133, JDK 5+) que define o comportamento de programas Java multithreaded. Determina quais escritas de uma thread são visíveis para leituras de outra.

**Data race:** dois acessos concorrentes ao mesmo campo, onde pelo menos um é escrita, sem happens-before entre eles. O resultado é comportamento indefinido pelo JMM.

**Happens-before (hb):** relação de ordem parcial entre ações (leituras, escritas, locks, unlocks). Se A hb B, todo efeito de A é garantidamente visível para B.

**Visibilidade:** propriedade de que uma escrita feita por uma thread será observada por leituras subsequentes de outras threads.

**Atomicidade:** propriedade de que uma operação ocorre indivisível — nenhuma thread pode observar um estado intermediário.

**Reordenamento:** reordenação de instruções feita pelo compilador JIT ou pelo processador, preservando a semântica intra-thread mas potencialmente violando suposições entre threads.

### Terminologia técnica

| Termo | Significado |
|---|---|
| Working memory | Cópia local que cada thread mantém de variáveis (abstração do JMM sobre caches de CPU) |
| Main memory | Memória principal compartilhada (abstração sobre RAM + caches L3 compartilhados) |
| Memory fence | Instrução de CPU que drena buffers e força ordenamento de memória |
| CAS | Compare-And-Swap — operação atômica de hardware usada por classes Atomic* |
| TSO | Total Store Order — modelo de memória do x86, mais forte que ARM/POWER |
| Store buffer | Buffer de CPU que enfileira escritas antes de enviá-las ao cache L1 |

### Classificações importantes

**Garantias do JMM por primitiva:**

| Primitiva | Visibilidade | Atomicidade | Exclusão mútua |
|---|---|---|---|
| `volatile` (leitura/escrita simples) | Sim | Sim (apenas leitura ou escrita) | Não |
| `synchronized` | Sim | Sim | Sim |
| `AtomicInteger.incrementAndGet()` | Sim | Sim (leitura-modificação-escrita) | Não |
| Campo `final` (após construtor) | Sim | Sim | Não |
| Campo sem sincronização | Não garantida | Não | Não |

---

## 3. Base Teórica

### O modelo happens-before

O JMM define happens-before como relação de ordem parcial entre ações de um programa:

> **Definição formal:** Se a ação A happens-before a ação B, então os efeitos de A são garantidamente visíveis para B e são ordenados antes de B.

Happens-before é:
- **Reflexiva:** A hb A.
- **Transitiva:** se A hb B e B hb C, então A hb C.
- **Não simétrica:** A hb B não implica B hb A.

A transitividade é a propriedade mais importante na prática: ela permite construir cadeias de garantias.

### Regras do JMM (JDK 21)

| Regra | Definição formal |
|---|---|
| **Program Order** | Dentro de uma thread, toda ação A que antecede B na ordem textual: A hb B |
| **Monitor Unlock** | `unlock(m)` hb qualquer `lock(m)` subsequente no mesmo monitor |
| **Volatile Write** | Escrita volatile em `v` hb qualquer leitura subsequente de `v` |
| **Thread Start** | `t.start()` hb qualquer ação dentro da thread `t` |
| **Thread Join** | Qualquer ação em `t` hb o retorno de `t.join()` |
| **Transitivity** | A hb B ∧ B hb C → A hb C |
| **Static Initializer** | Conclusão de `<clinit>` hb qualquer uso da classe |
| **Final Field** | Escrita de campo `final` no construtor hb qualquer leitura após construção completa |

### Modelo de memória de hardware

O JMM é uma abstração sobre comportamentos reais de hardware. CPUs modernas possuem:

```
CPU 1                        CPU 2
┌──────────────┐            ┌──────────────┐
│  Registers   │            │  Registers   │
├──────────────┤            ├──────────────┤
│  Store Buffer│            │  Load Buffer │
├──────────────┤            ├──────────────┤
│  L1 Cache    │            │  L1 Cache    │
├──────────────┤            ├──────────────┤
│  L2 Cache    │            │  L2 Cache    │
└──────┬───────┘            └──────┬───────┘
       │                           │
       └──────────┬────────────────┘
              L3 Cache (compartilhado)
                   │
              Main Memory (RAM)
```

**Modelo x86 (TSO — Total Store Order):** permite que stores ultrapassem loads de outros endereços. Mais forte que ARM. Um bug de visibilidade que aparece em ARM pode ser invisível em x86.

**Consequência prática:** testes em máquinas x86 de desenvolvimento mascaram data races que aparecem em produção com hardware ARM (AWS Graviton, Apple Silicon em CI).

### Limitações teóricas

- Happens-before garante visibilidade mas **não timing**: não define quando, apenas que a visibilidade eventual é garantida.
- O JMM não proíbe todas as reordenações — apenas as que violam happens-before estabelecido.
- A especificação formal (JSR-133 causality requirements) é notoriamente difícil de entender; a versão pragmática é suficiente para 99% dos casos.

---

## 4. Funcionamento na JVM

### Como a JVM implementa volatile

Uma escrita `volatile` é compilada pelo JIT para incluir uma instrução de **memory fence** (barreira de memória):

```
Java:  volatileField = value;

x86 assembly (HotSpot C2):
  mov [addr], value    ; store
  lock addl $0, (%rsp) ; full memory fence (mfence implícito via locked op)

AArch64 assembly:
  stlr x0, [x1]       ; store-release (barreira de release)
```

A fence garante:
1. O store buffer é drenado — todas as escritas anteriores ficam visíveis para outras CPUs.
2. Nenhuma leitura ou escrita posterior ao volatile pode ser movida para antes dele.

Para leitura volatile:

```
x86:  mov value, [addr]     ; x86 loads têm semântica acquire por padrão
AArch64: ldar x0, [x1]     ; load-acquire
```

### HotSpot internals: como o JIT trata volatile

O C1 e o C2 (compiladores JIT do HotSpot) tratam acessos volatile com semântica de fence:

- **Volatile write:** `StoreStore` + `StoreLoad` fence (o mais caro — impede toda reordenação).
- **Volatile read:** `LoadLoad` + `LoadStore` fence.

No x86, `StoreStore` e `LoadLoad` são no-ops (garantidos pelo TSO). Apenas `StoreLoad` requer instrução real. Por isso volatile é mais barato em x86 que em ARM.

### JIT impact: otimizações que volatile bloqueia

O JIT não pode aplicar as seguintes otimizações em campos volatile:

| Otimização | Por quê é bloqueada |
|---|---|
| **Hoisting de leitura** | Não pode cachear o valor em registrador entre iterações |
| **Dead store elimination** | Não pode eliminar escritas "redundantes" |
| **Reordenamento** | Fences proíbem reordenamento ao redor do acesso |
| **Loop invariant code motion** | A leitura volatile deve ocorrer a cada iteração |

```java
// Sem volatile: JIT pode otimizar para:
//   boolean local = stopped; while (!local) { doWork(); }
// → thread nunca vê a mudança de stopped

// Com volatile: JIT não pode hoist a leitura — cada iteração lê da memória
volatile boolean stopped;
while (!stopped) { doWork(); }
```

### GC impact

O GC não interage diretamente com volatile, mas há relação indireta:

- **Safepoints:** o JIT insere safepoints em loops. Em um loop `while (!stopped)` sem volatile, o JIT pode otimizar o loop de forma que ele não tenha safepoint acessível — o que impede o GC de interromper a thread (STW hang).
- **Card table write barriers:** escritas em campos de objeto (volatile ou não) podem acionar write barriers do GC para rastreamento de referências entre gerações.

### Memory model implications: o que volatile "arrasta"

Um conceito crítico e frequentemente mal-compreendido: uma escrita volatile não garante apenas a visibilidade daquele campo — ela garante a visibilidade de **todas as escritas que a precedem** na mesma thread.

```java
int x = 0;
volatile boolean ready = false;

// Thread 1:
x = 42;          // escrita normal
ready = true;    // escrita volatile → happens-before para leitura de ready

// Thread 2:
if (ready) {     // leitura volatile
    print(x);    // x=42 é GARANTIDO — happens-before transitivo
}
```

Isso é o "piggyback" de happens-before — usar um volatile como âncora para tornar outras escritas visíveis.

### O problema do double-checked locking

```java
// ❌ Bugado (sem volatile):
class Singleton {
    private static Singleton instance;

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton(); // problema aqui
                }
            }
        }
        return instance;
    }
}
```

`new Singleton()` envolve 3 operações:
1. Alocar memória.
2. Invocar construtor (inicializar campos).
3. Atribuir referência a `instance`.

O JIT pode reordenar para 1 → 3 → 2. Thread 2 vê `instance != null` (passo 3 ocorreu), mas o construtor ainda não terminou (passo 2 pendente) — acessa objeto parcialmente inicializado.

```java
// ✅ Correto com volatile:
private static volatile Singleton instance;
// volatile na escrita de instance garante que tudo que happened-before
// (incluindo o construtor completo) é visível para quem lê instance != null.

// ✅ Alternativa superior: Initialization-on-demand holder
class Singleton {
    private Singleton() { /* init */ }

    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
        // static initializer tem happens-before por especificação do JMM
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

### Campos final e publicação segura

`final` tem garantia especial no JMM: após o construtor completar **normalmente** (sem `this` escapando), qualquer thread que obtiver a referência para o objeto verá os valores corretos de todos os campos `final` — mesmo sem volatile ou synchronized.

```java
// ✅ Publicação segura via final:
class ImmutablePoint {
    final double x, y;
    ImmutablePoint(double x, double y) {
        this.x = x;  // escrita final
        this.y = y;  // escrita final
    }
    // Garantia: qualquer thread que leia a referência verá x e y corretos.
}

// ❌ Violação: this escapa do construtor
class Broken {
    final int value;
    static Broken instance;

    Broken(int v) {
        instance = this;  // this escapa ANTES de value ser atribuído
        this.value = v;   // pode ser visto como 0 por outras threads!
    }
}
```

---

## 5. Ferramentas e Instrumentação

### Ferramentas para análise de concorrência

| Ferramenta | Tipo | O que detecta | Quando usar |
|---|---|---|---|
| **jcstress** | Stress test | Violações de JMM, data races | Validar código concorrente em múltiplos hardwares |
| **ThreadSanitizer (TSan)** | Instrumentação dinâmica | Data races em tempo de execução | Análise em GraalVM Native Image; experimental em JVM |
| **SpotBugs + JCIP** | Análise estática | Padrões incorretos de sincronização | CI/CD para revisão automática |
| **ErrorProne** | Análise estática em compilação | Usos incorretos de volatile, synchronized | Integrado ao build Maven/Gradle |
| **JFR (Java Flight Recorder)** | Profiling | Contenção de locks, bloqueio de threads | Diagnóstico de performance em produção |
| **IntelliJ Race Condition Detection** | IDE | Padrões suspeitos | Durante desenvolvimento |

### JFR: monitorando contenção de locks

JFR não detecta data races diretamente, mas identifica sincronização excessiva que frequentemente indica design incorreto:

```bash
# Iniciar recording com eventos de monitor:
java -XX:StartFlightRecording=filename=app.jfr,settings=profile MyApp

# Ou via jcmd em processo rodando:
jcmd <pid> JFR.start name=monitor settings=profile filename=/tmp/monitor.jfr
jcmd <pid> JFR.stop name=monitor

# Analisar eventos de contenção:
jfr print --events jdk.JavaMonitorEnter,jdk.JavaMonitorWait /tmp/monitor.jfr
```

Eventos relevantes:

| Evento JFR | Significado |
|---|---|
| `jdk.JavaMonitorEnter` | Thread esperou para entrar em bloco synchronized |
| `jdk.JavaMonitorWait` | Thread chamou `wait()` em monitor |
| `jdk.ThreadSleep` | Thread dormiu (não relacionado a lock) |
| `jdk.JavaMonitorInflate` | Monitor foi inflado para heavyweight lock |

**Limitação:** JFR mostra **contenção** (threads esperando), não data races. Um programa com race condition pode não ter contenção visível no JFR.

### jcstress: testando conformidade com JMM

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.openjdk.jcstress</groupId>
    <artifactId>jcstress-core</artifactId>
    <version>0.16</version>
</dependency>
```

```java
@JCStressTest
@Outcome(id = "0, 0", expect = Expect.ACCEPTABLE, desc = "Ambos não viram a escrita")
@Outcome(id = "1, 1", expect = Expect.ACCEPTABLE, desc = "Ambos viram")
@Outcome(id = "0, 1", expect = Expect.ACCEPTABLE, desc = "T2 viu, T1 não")
@Outcome(id = "1, 0", expect = Expect.FORBIDDEN, desc = "T1 viu mas T2 não — viola happens-before")
@State
public class VolatileTest {
    volatile int x;

    @Actor
    public void actor1(II_Result r) { r.r1 = x; x = 1; }

    @Actor
    public void actor2(II_Result r) { r.r2 = x; x = 1; }
}
```

```bash
# Executar em modo completo (testa em múltiplos hardwares/schedulings):
java -jar jcstress.jar -t VolatileTest
```

**Overhead:** jcstress é exclusivo para testes. Nunca usar em produção.

### SpotBugs: detecção estática de padrões incorretos

```bash
# Integrado ao Maven:
mvn spotbugs:check

# Detectores relevantes para JMM:
# IS2_INCONSISTENT_SYNC — campo acessado com e sem sincronização
# DC_DOUBLECHECK — double-checked locking sem volatile
# VO_VOLATILE_INCREMENT — volatile++ (não atômico)
# LI_LAZY_INIT_STATIC — lazy init insegura
```

---

## 6. Metodologia Prática

### Processo de investigação de problemas de visibilidade

```
1. IDENTIFICAR o sintoma
   ├── Thread que não para → suspeitar de flag sem volatile
   ├── Estado inconsistente → suspeitar de publicação insegura
   ├── NullPointerException em campo não-null → this escapou do construtor
   └── Contador errado → volatile++ ou int++ sem sincronização

2. ISOLAR o campo problemático
   ├── Qual campo é acessado por múltiplas threads?
   ├── Qual thread escreve? Qual lê?
   └── Existe happens-before entre escrita e leitura?

3. CONFIRMAR com ferramentas
   ├── SpotBugs / ErrorProne: análise estática (mais rápido)
   ├── jcstress: reproduzir o race sob stress
   └── JFR: confirmar contenção excessiva (se synchronized)

4. CORRIGIR
   ├── Flag/publicação simples → volatile
   ├── Operação composta (read-modify-write) → AtomicInteger / AtomicReference
   ├── Bloco de operações atômicas → synchronized / ReentrantLock
   └── Objeto imutável → final fields + publicação via volatile ou synchronized

5. VERIFICAR
   └── Rodar jcstress para confirmar ausência de races
```

### Fluxo de decisão: qual primitiva usar

```
Preciso de visibilidade entre threads?
│
├─ Sim
│   ├─ É uma escrita/leitura simples (sem read-modify-write)?
│   │   ├─ Sim, uma thread escreve, outras leem → volatile
│   │   ├─ Sim, mas múltiplas threads escrevem → AtomicReference / synchronized
│   │   └─ Não (ex: increment, CAS) → Atomic* ou synchronized
│   │
│   └─ Preciso de exclusão mútua (seção crítica)?
│       ├─ Sim, bloco curto → synchronized
│       ├─ Sim, com fairness / tryLock → ReentrantLock
│       └─ Sim, leitura frequente / escrita rara → ReadWriteLock
│
└─ Não → sem sincronização (ThreadLocal se necessário)
```

### Estratégia de investigação em produção

1. **Não adicione logs em loop quente** — logs podem mascarar o race (sincronização interna do Logger).
2. **Use JFR** para identificar contenção de monitor antes de assumir race.
3. **Teste com jcstress** em ambiente de CI com hardware variado (incluir ARM se possível).
4. **Revise publicações de objetos:** todo campo que é lido por outra thread precisa de happens-before na escrita.
5. **Use análise estática no CI** para capturar padrões incorretos antes de chegar a produção.

---

## 7. Hands-on / Laboratório

### Setup

```bash
cd lab-1.5.1
mvn clean package -q
```

### Cenário 1: Flag de parada sem volatile (comportamento indefinido)

```java
// ❌ CÓDIGO PROBLEMÁTICO: VisibilityBroken.java
public class VisibilityBroken {
    static boolean stopped = false;  // sem volatile

    public static void main(String[] args) throws Exception {
        Thread worker = new Thread(() -> {
            int count = 0;
            while (!stopped) {  // JIT pode cachear 'stopped' em registrador
                count++;
            }
            System.out.println("Parou após " + count + " iterações");
        });
        worker.start();
        Thread.sleep(100);
        stopped = true;
        worker.join(3000);
        if (worker.isAlive()) {
            System.out.println("TIMEOUT: thread nunca viu stopped=true (JIT cacheou)");
            worker.interrupt();
        }
    }
}
```

```java
// ✅ CÓDIGO CORRIGIDO: VisibilityFixed.java
public class VisibilityFixed {
    static volatile boolean stopped = false;  // volatile garante visibilidade

    public static void main(String[] args) throws Exception {
        Thread worker = new Thread(() -> {
            int count = 0;
            while (!stopped) {  // lê volatile a cada iteração
                count++;
            }
            System.out.println("Parou após " + count + " iterações");
        });
        worker.start();
        Thread.sleep(100);
        stopped = true;
        worker.join(2000);
        System.out.println(worker.isAlive() ? "TIMEOUT (bug)" : "OK — parou corretamente");
    }
}
```

**Por que o broken pode travar:** O C2 JIT, após compilar o loop quente, pode elevar a leitura de `stopped` para antes do loop (hoisting) e cachear em registrador. A thread nunca lê da memória novamente.

### Cenário 2: counter++ com volatile — perda de incrementos

```java
// ❌ PROBLEMÁTICO: volatile não garante atomicidade de read-modify-write
public class VolatileCounterBroken {
    static volatile int counter = 0;

    public static void main(String[] args) throws Exception {
        final int THREADS = 10;
        final int INCREMENTS = 100_000;
        Thread[] threads = new Thread[THREADS];

        for (int i = 0; i < THREADS; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < INCREMENTS; j++) {
                    counter++;  // ← read counter → increment → write counter (3 operações separadas!)
                }
            });
        }
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();

        int expected = THREADS * INCREMENTS;
        System.out.printf("Esperado: %d%n", expected);
        System.out.printf("Obtido:   %d (perdeu %d incrementos)%n",
            counter, expected - counter);
    }
}
```

```java
// ✅ CORRETO: AtomicInteger com CAS garante atomicidade
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicCounterFixed {
    static final AtomicInteger counter = new AtomicInteger(0);

    public static void main(String[] args) throws Exception {
        final int THREADS = 10;
        final int INCREMENTS = 100_000;
        Thread[] threads = new Thread[THREADS];

        for (int i = 0; i < THREADS; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < INCREMENTS; j++) {
                    counter.incrementAndGet();  // CAS atômico
                }
            });
        }
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();

        int expected = THREADS * INCREMENTS;
        System.out.printf("Esperado: %d%n", expected);
        System.out.printf("Obtido:   %d (%s)%n",
            counter.get(), counter.get() == expected ? "CORRETO" : "INCORRETO");
    }
}
```

### Análise comparativa

```
CENÁRIO 1 — Flag de parada:
┌─────────────────────────────────────────────────────┐
│ Variante          │ Comportamento         │ Correto  │
├───────────────────┼───────────────────────┼──────────┤
│ boolean (sem vol) │ Pode travar forever   │ ✗        │
│ volatile boolean  │ Sempre para em < 1s   │ ✓        │
│ AtomicBoolean     │ Sempre para em < 1s   │ ✓        │
└─────────────────────────────────────────────────────┘

CENÁRIO 2 — Contador (10 threads × 100.000 incrementos = 1.000.000):
┌─────────────────────────────────────────────────────┐
│ Variante          │ Resultado típico      │ Correto  │
├───────────────────┼───────────────────────┼──────────┤
│ int[] (sem sync)  │ 600.000–950.000       │ ✗        │
│ volatile int++    │ 700.000–990.000       │ ✗        │
│ AtomicInteger     │ 1.000.000 (sempre)    │ ✓        │
│ synchronized int  │ 1.000.000 (sempre)    │ ✓        │
└─────────────────────────────────────────────────────┘
```

### Executar

```bash
java -cp target/lab.jar lab.VisibilityBroken
java -cp target/lab.jar lab.VisibilityFixed
java -cp target/lab.jar lab.VolatileCounterBroken
java -cp target/lab.jar lab.AtomicCounterFixed
```

### Critério de sucesso

- `VisibilityFixed` termina em menos de 1 segundo após `stopped=true`.
- `AtomicCounterFixed` imprime exatamente 1.000.000.
- `VolatileCounterBroken` imprime valor menor que 1.000.000 (race condition reproduzida).

---

## 8. Casos Reais

### Caso 1 — "O singleton estava sendo inicializado duas vezes em produção"

**Sistema:** serviço de configuração global. Java 8. Monolito Spring Boot com pool de conexões.

**Sintoma:** em horários de pico (startup de múltiplas instâncias simultâneas), métricas mostravam duas instâncias do `ConfigManager` no heap (via heap dump). Conexões do pool estabelecidas com a primeira instância eram perdidas quando a segunda sobrescreve.

**Diagnóstico:** heap dump com MAT (Memory Analyzer Tool) mostrou dois objetos do tipo `ConfigManager` com IDs de conexão diferentes. Code review identificou double-checked locking sem `volatile`.

**Root cause:**

```java
// Código problemático:
private static ConfigManager instance; // sem volatile

public static ConfigManager getInstance() {
    if (instance == null) {
        synchronized (ConfigManager.class) {
            if (instance == null) {
                instance = new ConfigManager(); // reordenamento possível
            }
        }
    }
    return instance;
}
// JIT pode reordenar: atribuir instance ANTES de completar o construtor.
// Thread 2 passa pelo check1 e recebe referência para objeto não inicializado.
```

**Solução:**

```java
private static volatile ConfigManager instance; // volatile resolve
// Alternativa definitiva: Initialization-on-demand holder
```

**Impacto final:** após fix, zero instâncias duplicadas. Testado com jcstress confirmando ausência de race.

---

### Caso 2 — "Métricas perdendo 15–30% dos incrementos sob carga"

**Sistema:** serviço de analytics com contadores de eventos. Java 11. Arquitetura ARM (AWS Graviton2).

**Sintoma:** total de eventos reportado pelas métricas era 15–30% menor que eventos processados (verificado por auditoria de log). O bug não aparecia em ambiente de desenvolvimento (x86 Intel).

**Diagnóstico:** profiling com JFR mostrou zero contenção — sistema parecia rápido. Análise estática com SpotBugs detectou `VO_VOLATILE_INCREMENT` em campo de contador.

**Root cause:**

```java
// Em EventTracker.java:
volatile long eventCount = 0;

public void recordEvent() {
    eventCount++;  // ← read-modify-write não atômico — perda de incrementos
}
```

ARM tem modelo de memória mais fraco que x86. Races que eram mascarados pelo TSO do x86 tornaram-se visíveis em Graviton2.

**Solução:**

```java
import java.util.concurrent.atomic.AtomicLong;
AtomicLong eventCount = new AtomicLong(0);

public void recordEvent() {
    eventCount.incrementAndGet();
}
```

**Impacto final:** contagem voltou a 100% de precisão. Performance similar — CAS em Graviton2 é eficiente.

---

## 9. Anti-patterns

### Anti-pattern 1 — Assumir que código é executado na ordem escrita

```java
// ❌ Assume ordenamento sem happens-before:
boolean initialized = false;
Config config;

// Thread 1:
config = new Config();    // pode ser reordenado APÓS a próxima linha
initialized = true;       // Thread 2 pode ver initialized=true com config=null

// ✅ Correto:
volatile boolean initialized = false;
Config config;  // basta initialized ser volatile: piggyback de happens-before
```

**Por que é errado:** compilador JIT e CPU têm liberdade de reordenar escritas independentes. A ordem textual não é garantida entre threads sem happens-before.

---

### Anti-pattern 2 — volatile para operações compostas (read-modify-write)

```java
// ❌ volatile não é suficiente para increment:
volatile int balance = 1000;
balance = balance - 100;
// Equivale a: int tmp = balance; tmp -= 100; balance = tmp;
// Duas threads podem ambas ler 1000 e escrever 900 → perde 100.

// ✅ Correto para decremento atômico:
AtomicInteger balance = new AtomicInteger(1000);
balance.addAndGet(-100);

// ✅ Alternativa para bloco de operações:
synchronized (this) {
    balance -= 100;
    if (balance < 0) throw new InsufficientFundsException();
}
```

---

### Anti-pattern 3 — Publicação insegura de coleções mutáveis

```java
// ❌ Publicação insegura: outra thread pode ver handlers != null mas vazio:
class Server {
    Map<String, Handler> handlers;

    void init() {
        handlers = new HashMap<>();
        handlers.put("GET", new GetHandler());
        handlers.put("POST", new PostHandler());
        // Sem volatile: Thread 2 pode ver handlers != null mas sem entradas!
    }
}

// ✅ Opção 1: volatile garante que mapa completo é visível:
volatile Map<String, Handler> handlers;
void init() {
    Map<String, Handler> tmp = new HashMap<>(); // construir localmente
    tmp.put("GET", new GetHandler());
    tmp.put("POST", new PostHandler());
    handlers = Collections.unmodifiableMap(tmp); // publicar atomicamente
}

// ✅ Opção 2: ConcurrentHashMap se mutação concorrente é necessária:
final Map<String, Handler> handlers = new ConcurrentHashMap<>();
```

---

### Anti-pattern 4 — this escape do construtor

```java
// ❌ this escapa antes do construtor terminar:
class EventListener {
    final String name;
    static final List<EventListener> instances = new CopyOnWriteArrayList<>();

    EventListener(String name) {
        instances.add(this);  // this escapa AQUI
        this.name = name;     // pode ser visto como null por outra thread!
    }
}

// ✅ Correto: factory method garante que construtor termina antes de publicar:
class EventListener {
    final String name;

    private EventListener(String name) {
        this.name = name;  // inicializa primeiro
    }

    static EventListener create(String name) {
        EventListener l = new EventListener(name);
        instances.add(l);  // publica DEPOIS do construtor terminar
        return l;
    }
}
```

---

### Anti-pattern 5 — "synchronized em um campo, não no mesmo monitor"

```java
// ❌ Sincronização em monitores diferentes — sem happens-before entre eles:
class Cache {
    private Map<String, String> data = new HashMap<>();

    public synchronized void put(String k, String v) {
        // synchronized em 'this'
        data.put(k, v);
    }

    public String get(String k) {
        synchronized (data) {  // synchronized em 'data' — monitor DIFERENTE!
            return data.get(k);
        }
    }
}
// Regra: unlock(m) hb lock(m) — apenas no MESMO monitor m.
// Sincronizar em monitores diferentes não estabelece happens-before.

// ✅ Correto: mesmo monitor em todos os acessos:
public synchronized String get(String k) {  // sincroniza em 'this' como put()
    return data.get(k);
}
```

---

## 10. Checklist Operacional

### Revisão de código concorrente

- [ ] Todo campo lido por múltiplas threads tem happens-before entre escrita e leitura?
- [ ] Campos `boolean`/`int`/`long` usados como flags entre threads são `volatile`?
- [ ] Operações read-modify-write (`++`, `+=`, CAS condicional) usam `Atomic*` ou `synchronized`?
- [ ] Objetos publicados entre threads são publicados via `volatile`, `synchronized`, ou têm apenas campos `final`?
- [ ] Nenhum construtor expõe `this` antes de terminar (via listener, registro em coleção estática, etc.)?
- [ ] Double-checked locking usa `volatile` no campo da instância?
- [ ] Blocos `synchronized` usam **o mesmo monitor** para proteção do mesmo dado?
- [ ] Coleções compartilhadas são `ConcurrentHashMap`/`CopyOnWriteArrayList` ou protegidas por lock?
- [ ] SpotBugs / ErrorProne está habilitado no CI e sem supressões nas classes concorrentes?
- [ ] Classes críticas foram testadas com jcstress em hardware ARM?

### Revisão de incidente de concorrência

- [ ] Heap dump coletado para verificar estado de objetos?
- [ ] JFR recording com eventos de monitor coletado?
- [ ] Thread dump coletado em múltiplos momentos para identificar threads travadas?
- [ ] Análise estática executada no código suspeito?
- [ ] Root cause identificado: race condition, deadlock, livelock, starvation?
- [ ] Fix validado com jcstress antes de deploy?

---

## 11. Deep Dive — Nível Expert

### O custo real de volatile em diferentes arquiteturas

```
Custo relativo de acesso a campo:
┌────────────────────────────────────────────────────────┐
│ Operação                  │ x86-64  │ AArch64 (ARM)    │
├───────────────────────────┼─────────┼──────────────────┤
│ Leitura normal            │ 1x      │ 1x               │
│ Escrita normal            │ 1x      │ 1x               │
│ Leitura volatile          │ ~1x     │ ~3–5x (ldar)     │
│ Escrita volatile          │ ~10–20x │ ~5–10x (stlr)    │
│ AtomicInteger.incrementAndGet │ ~15–25x │ ~8–15x      │
│ synchronized (sem conten.)│ ~20–30x │ ~15–25x          │
└────────────────────────────────────────────────────────┘
x86 tem modelo TSO: loads têm semântica acquire por padrão (free).
Apenas stores volatile custam caro (StoreLoad fence).
ARM é mais simétrico: ambos ldar/stlr têm custo explícito.
```

### VarHandle: o que é e quando usar

Introduzido no JDK 9 (JEP 193), `VarHandle` é uma API de baixo nível que dá acesso a diferentes modos de acesso a campos, sem fixar o modo em tempo de declaração:

```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

class Counter {
    int value;  // campo int simples (não volatile!)

    private static final VarHandle VALUE;
    static {
        try {
            VALUE = MethodHandles.lookup()
                .findVarHandle(Counter.class, "value", int.class);
        } catch (NoSuchFieldException | IllegalAccessException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    // Leitura com semântica plain (sem fence):
    int getPlain() { return (int) VALUE.get(this); }

    // Leitura com semântica acquire (load-acquire — mais barato que volatile em x86):
    int getAcquire() { return (int) VALUE.getAcquire(this); }

    // Escrita com semântica release (store-release — mais barato que volatile em x86):
    void setRelease(int v) { VALUE.setRelease(this, v); }

    // CAS com semântica volatile completa:
    boolean casVolatile(int expected, int newVal) {
        return VALUE.compareAndSet(this, expected, newVal);
    }
}
```

**Quando usar VarHandle em vez de volatile:**
- Quando o campo é lido com muito mais frequência que escrito (usar `getAcquire` / `setRelease` é mais eficiente que `volatile` em ARM).
- Em estruturas de dados lock-free avançadas onde se precisa de diferentes modos de acesso ao mesmo campo.
- Em frameworks de alto desempenho (Netty, Disruptor, Aeron) para minimizar overhead de fences.

### Weak-CAS vs Strong-CAS

```java
// Strong CAS (compareAndSet): garante que retorna false apenas se o valor mudou.
// Pode falhar spuriously em algumas arquiteturas, mas a API abstrai isso.
boolean ok = VALUE.compareAndSet(obj, expected, newVal);

// Weak CAS (weakCompareAndSet): pode falhar spuriously mesmo se valor == expected.
// Mais eficiente em ARM (evita reserva de cache line).
// Usado em loops de retry onde falha spurious é aceitável:
int prev;
do {
    prev = (int) VALUE.getAcquire(obj);
} while (!VALUE.weakCompareAndSetRelease(obj, prev, prev + 1));
```

### O modelo de memória C++ vs Java

O JMM foi influenciado pelo modelo de memória C++11. Correspondência de modos:

| Java | C++ |
|---|---|
| `VALUE.get(this)` (plain) | `value.load(memory_order_relaxed)` |
| `VALUE.getAcquire(this)` | `value.load(memory_order_acquire)` |
| `VALUE.setRelease(this, v)` | `value.store(v, memory_order_release)` |
| Campo volatile (leitura/escrita) | `memory_order_seq_cst` |
| `compareAndSet` | `compare_exchange_strong(memory_order_seq_cst)` |

### Safepoints e loops sem volatile

```java
// Este loop pode impedir safepoints do GC em JVMs sem tiered compilation:
boolean stopped = false;  // sem volatile

void run() {
    while (!stopped) {  // JIT pode compilar sem safepoint poll se o loop for muito quente
        // processamento sem chamada de método
    }
}

// Com volatile: a instrução de fence impede que o JIT elimine o safepoint poll.
// Alternativa: chamar Thread.onSpinWait() em loops de spin — hint de safepoint:
while (!stopped) {
    Thread.onSpinWait();  // JDK 9+: informa JVM que é spin loop, insere safepoint
}
```

### Disruptor: como evitar volatile com ring buffer

O LMAX Disruptor, biblioteca de alta performance para filas entre threads, usa `setRelease` / `getAcquire` (via VarHandle) em vez de `volatile` para sequências do ring buffer:

- Produtor escreve dados com stores normais (sem fence).
- Apenas o update da sequência usa `setRelease` — um único fence para publicar todos os dados do slot.
- Consumidor lê a sequência com `getAcquire` — um único fence garante que todos os dados do slot são visíveis.

Resultado: throughput de dezenas de milhões de mensagens/segundo com latência de microssegundos — sem locks, com fences mínimas.

---

## 12. Exercícios

### Básico

**B1 — Identificar o problema:**
O código abaixo tem um bug de JMM. Identifique o bug e corrija-o:

```java
class SharedState {
    int data;
    boolean ready;

    void producer() {
        data = 42;
        ready = true;
    }

    void consumer() {
        while (!ready) {}
        System.out.println(data); // pode imprimir 0?
    }
}
```

*Resposta esperada:* `ready` deve ser `volatile`. Sem volatile, Thread consumidora pode nunca ver `ready=true`, ou ver `ready=true` com `data=0` por reordenamento.

---

**B2 — Escolher a primitiva correta:**
Para cada cenário, indique a primitiva correta: `volatile`, `AtomicInteger`, `synchronized`, ou `final`:

a) Flag de shutdown de thread (uma thread escreve, uma lê).
b) Contador de requisições (múltiplas threads incrementam).
c) Objeto imutável publicado uma única vez após inicialização.
d) Sequência de operações: verificar saldo, debitar, verificar novamente.

*Respostas:* a) `volatile boolean`, b) `AtomicInteger`, c) `final` + publicação via `volatile` ou construtor, d) `synchronized`.

---

### Intermediário

**I1 — Double-checked locking:**
Explique por que o seguinte código é inseguro e reescreva usando o padrão Initialization-on-demand holder:

```java
class Registry {
    private static Registry instance;
    private final Map<String, Object> data = new HashMap<>();

    public static Registry getInstance() {
        if (instance == null) {
            synchronized (Registry.class) {
                if (instance == null) {
                    instance = new Registry();
                }
            }
        }
        return instance;
    }
}
```

---

**I2 — Trace de happens-before:**
Dado o seguinte código, construa a cadeia de happens-before e determine se a leitura de `result` em Thread 2 é segura:

```java
int result = 0;
volatile boolean done = false;

// Thread 1:
result = computeExpensiveValue();
done = true;

// Thread 2:
while (!done) {}
System.out.println(result);
```

Justifique usando as regras formais do JMM.

---

### Avançado

**A1 — VarHandle e modos de acesso:**
Reimplemente um contador thread-safe usando `VarHandle` com os modos de acesso `getAcquire` e `weakCompareAndSetRelease`. Compare o throughput com `AtomicInteger.incrementAndGet()` usando JMH em 8 threads.

---

**A2 — Teste com jcstress:**
Escreva um teste jcstress para verificar que o seguinte padrão produtor-consumidor é correto:

```java
int x;
volatile int guard;

// Actor 1: x = 42; guard = 1;
// Actor 2: if (guard == 1) assert x == 42;
```

Defina os outcomes aceitáveis e execute em hardware ARM se disponível. Explique por que o outcome `(guard=1, x=0)` deve ser FORBIDDEN.

---

**A3 — Diagnóstico:**
Um sistema de cache tem o seguinte código. Identifique todos os problemas de JMM, explique o impacto de cada um, e proponha o fix mais eficiente:

```java
class LocalCache {
    private Map<String, byte[]> cache = new HashMap<>();
    private int hitCount = 0;
    private int missCount = 0;
    private long lastEviction = 0;

    public byte[] get(String key) {
        byte[] value = cache.get(key);
        if (value != null) hitCount++;
        else missCount++;
        return value;
    }

    public void put(String key, byte[] value) {
        cache.put(key, value);
    }

    public void evict() {
        cache.clear();
        lastEviction = System.currentTimeMillis();
    }
}
// Múltiplas threads chamam get(), put(), e evict() concorrentemente.
```

---

## 13. Resumo Executivo

- **O JMM define visibilidade, não timing:** happens-before garante que escritas de A são vistas por B — mas não quando isso acontece.
- **Reordenamento é invisível intra-thread e perigoso inter-thread:** compilador JIT e CPU reordenam operações; sem happens-before, outra thread pode ver uma ordem diferente.
- **volatile garante visibilidade e ordenamento, não atomicidade:** suficiente para flags e publicações simples; insuficiente para read-modify-write.
- **`counter++` com volatile é um data race:** a operação composta não é atômica — use `AtomicInteger.incrementAndGet()`.
- **Happens-before é transitivo e tem "piggyback":** um volatile pode fazer "arrastar" a visibilidade de outras escritas anteriores na mesma thread.
- **double-checked locking requer volatile:** sem ele, o JIT pode publicar a referência antes do construtor terminar.
- **Campos final garantem publicação segura de imutáveis:** desde que `this` não escape do construtor.
- **x86 mascara bugs que aparecem em ARM:** testes em x86 não são suficientes — use jcstress em ARM (Graviton, Apple Silicon).
- **SpotBugs e ErrorProne detectam padrões incorretos estaticamente:** adicione ao CI como primeira linha de defesa.
- **VarHandle permite modos de acesso refinados:** para casos onde volatile é overhead excessivo (frameworks de ultra-baixa latência).

---

## 14. Próximo Módulo

Este módulo estabeleceu os fundamentos do Java Memory Model: happens-before, volatile, final, e os perigos do reordenamento. Com esses conceitos, você pode raciocinar sobre visibilidade entre threads e identificar data races em código existente.

O **Módulo 1.5.2 — Threads, Virtual Threads e ThreadPools** expande esse conhecimento para o ciclo de vida completo de threads em Java: como threads são criadas, gerenciadas em pools, e como as Virtual Threads (Project Loom, JDK 21) mudam o modelo de concorrência. Você aprenderá quando criar threads próprias versus usar `ExecutorService`, como configurar `ForkJoinPool`, e as diferenças de comportamento das Virtual Threads em relação às threads de plataforma — incluindo as implicações para os mecanismos de sincronização que vimos neste módulo.

---

*Fontes canônicas:*

| Fonte | Por que ler |
|---|---|
| JSR-133 — Java Memory Model Specification | A especificação formal. Denso, mas definitivo. |
| Brian Goetz — *Java Concurrency in Practice*, Cap. 3 | Explicação mais didática do JMM para praticantes. |
| Aleksey Shipilëv — "The Java Memory Model Pragmatics" (JVMLS 2013) | Casos práticos e armadilhas com foco em JIT/hardware. |
| jcstress — OpenJDK Concurrency Stress Tests | Para testar conformidade JMM em múltiplos hardwares. |
| JEP 193 — Variable Handles | Especificação de VarHandle e modos de acesso. |
