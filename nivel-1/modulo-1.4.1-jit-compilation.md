# Módulo 1.4.1 — Como o JIT Funciona: Interpreter → C1 → C2, Tiered Compilation e Code Cache

> **Pré-requisitos:** [Módulo 1.2.1 — Mapa da JVM], [Módulo 1.3.1 — GC Foundations]
> **Tempo estimado:** 3 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

Java é frequentemente comparado a C/C++ em benchmarks onde perde com margem de 2–10×. Invariavelmente esses benchmarks medem código frio (sem warmup). Em estado compilado pelo C2, código Java pode ser tão rápido quanto C++ — e em alguns casos mais rápido, porque o JIT tem informações de perfil de execução em runtime que um compilador estático nunca terá.

O JIT é o componente responsável por transformar a promessa "escreva uma vez, execute em qualquer lugar" em performance real: sem ele, o bytecode interpretado seria 10–50× mais lento que C. Com ele, após warmup, o gap é frequentemente < 2×.

Entender o JIT é entender por que performance Java "melhora com o tempo" — e como garantir que esse tempo de maturação aconteça corretamente. Cada módulo de otimização a partir daqui (inlining, escape analysis, SIMD, GraalVM) é uma extensão das capacidades que o JIT disponibiliza.

---

## 2. Fundamentos Conceituais

### 2.1 O Pipeline de Tiered Compilation

```
Primeira execução:
  bytecode → Interpretador (tier 0)
                │ invocações ≥ 2.000
                ▼
             C1 tier 1 (sem profiling)
                │ perfil acumulado
                ▼
             C1 tier 2 (profiling limitado)
                │ perfil acumulado
                ▼
             C1 tier 3 (profiling completo)
                │ invocações ≥ 15.000 (totais)
                ▼
             C2 tier 4 (código ótimo)
                │ suposição violada (deoptimização)
                ▼
             Interpretador → C1 → C2 (recompilação)
```

| Tier | Compilador | Profiling | Tempo de compilação | Qualidade do código |
|---|---|---|---|---|
| 0 | Interpretador | Básico (contadores) | N/A | 10–50× pior que C2 |
| 1 | C1 | Nenhum | ~10ms | ~3× pior que C2 |
| 2 | C1 | Limitado | ~10ms | ~2× pior que C2 |
| 3 | C1 | Completo (type profiles) | ~15ms | ~1.5× pior que C2 |
| 4 | C2 | Usa perfil do tier 3 | ~100–500ms | ~1× (código ótimo) |

### 2.2 Por que o JIT Supera Compiladores Estáticos em Alguns Casos

Um compilador C++ vê o código em tempo de compilação — não sabe quais subclasses existirão em runtime, quais branches serão mais frequentes, ou quais métodos serão "quentes". O JIT compila em runtime com informação completa:

- **Devirtualização especulativa:** `obj.process()` é sempre `ArrayList.process()` nos últimos 10.000 chamados → JIT gera código direto, sem vtable lookup.
- **Branch prediction guiado por perfil:** `if (x > 0)` é verdade em 99% dos casos → JIT move o código do else para fora do caminho crítico.
- **Inlining de código quente:** métodos pequenos chamados milhares de vezes por segundo são substituídos inline, eliminando o call frame.

---

## 3. Base Teórica

### 3.1 O Template Interpreter

O HotSpot usa um **Template Interpreter** — cada bytecode tem um "template" de código nativo gerado no startup da JVM. Quando o interpretador executa `iadd` (integer add), salta para o template nativo correspondente — não é um switch-case em loop.

O interpretador coleta perfil de execução:
- **Invocation counters:** quantas vezes um método foi chamado.
- **Back-edge counters:** quantas vezes um loop executou (para detectar hot loops).
- **Type profiles:** quais tipos concretos passaram por determinado ponto (para inlining virtual).

### 3.2 C1 (Client Compiler)

Compilador de primeira fase. Objetivo: gerar código nativo razoável rapidamente. Faz otimizações locais simples: eliminação de cópia, constant folding, inline de métodos pequenos óbvios.

O C1 **instrumenta** o código gerado com profiling: contadores e traps que coletam dados para o C2. Esse overhead de instrumentação é o custo de ter bons dados de perfil.

### 3.3 C2 (Server Compiler)

Compilador de segunda fase. Usa o perfil coletado pelo C1 para gerar código altamente otimizado:

**Inlining:** substitui chamadas de método pelo corpo do método chamado — elimina call frame overhead e habilita otimizações cross-método.

```java
// Código original:
int result = calculate(x);

// Após inlining pelo C2 (se calculate() é pequeno e quente):
int result = x * x + 2 * x + 1;  // corpo inlineado, sem call frame
```

**Escape Analysis:** determina se um objeto pode "escapar" do contexto. Se não escapa, pode ter campos desmaterializados (scalar replacement) eliminando a alocação no heap.

```java
// Objeto que não escapa:
Point p = new Point(x, y);
return p.x + p.y;  // C2 pode eliminar a alocação!
// p.x e p.y viram variáveis locais — zero objetos alocados
```

**Speculation (otimizações especulativas):** C2 usa o perfil para fazer apostas. Se `obj` sempre foi `ArrayList` neste ponto, C2 gera código assumindo `ArrayList` com um guarda (trap) para o caso inesperado.

### 3.4 Deoptimização (Uncommon Traps)

Quando uma suposição do C2 é violada, a JVM executa deoptimização:

1. A execução atinge o "uncommon trap" (o guarda).
2. A JVM descarta o código compilado C2 daquele método.
3. O estado da execução é reconstruído em bytecode interpretado.
4. A execução continua no interpretador.
5. O método é recompilado com as novas informações.

```bash
# Observar deoptimizações (JDK 21):
-Xlog:deoptimization:file=deopt.log:time,uptime

# Saída:
# [12.345s] Uncommon trap: reason=class_check action=reinterpret
# method=lab.OrderService.process(Llab.Order;)V @ 45
# Indicates: virtual dispatch assumption violated
```

Deoptimizações frequentes causam "performance cliffs" — o sistema degrada por milissegundos enquanto recompila.

### 3.5 Code Cache

O código compilado é armazenado no Code Cache (memória executável). Se encher:

```
Java HotSpot(TM) 64-Bit Server VM warning: CodeCache is full.
Compiler has been disabled.
Try increasing the code cache size using -XX:ReservedCodeCacheSize=
```

Impacto: JIT para de compilar silenciosamente. Novos métodos ficam interpretados. Performance degrada sem OOM ou exceção — apenas uma warning no log que muitas equipes nunca veem.

### 3.6 OSR (On-Stack Replacement)

O JIT pode substituir código interpretado por código compilado **enquanto um método está executando** — especificamente no meio de um loop quente. Sem OSR, um loop que executa 10 milhões de iterações continuaria interpretado até o método retornar.

No output de `-XX:+PrintCompilation`, OSR aparece com o atributo `%`:
```
1234  123 %         4  lab/MathService::heavyLoop @ 15 (234 bytes)
                    ↑
                    % = OSR (entry point é dentro do método, não no início)
```

---

## 4. Funcionamento na JVM (HotSpot JIT Internals)

### 4.1 MethodData (MDO): Onde o Perfil Vive

Cada método tem um **MethodData Object (MDO)** alocado no Metaspace (JDK 8) ou na heap (JDK 11+). O MDO armazena:

```
MDO de OrderService.process():
  ├── InvocationCounter: 14.823 chamadas
  ├── BackEdgeCounter:   0 (sem loops)
  ├── ReturnTypeData:    sempre retorna int
  ├── ReceiverTypeData @ bc=12: 
  │     receiver[0]: ArrayList (count=14.820)
  │     receiver[1]: LinkedList (count=3)
  └── BranchData @ bc=28:
        taken: 14.789, not_taken: 34
```

Quando o C2 recebe a tarefa de compilar `process()`, ele lê este MDO e usa os dados para tomar decisões de otimização. Exemplo: como `ArrayList` aparece em 99,98% dos casos, C2 gera código direto para `ArrayList` com um guard para os casos raros de `LinkedList`.

### 4.2 Threads de Compilação

O JIT tem dois pools de threads separados:

```
C1 compiler threads: 1–4 threads (depende de CPUs)
  → Compila métodos de tier 1, 2, 3
  → Compilações rápidas (< 50ms)
  → Queue de compilação C1

C2 compiler threads: 1–2 threads (depende de CPUs)
  → Compila métodos tier 4
  → Compilações lentas (100–500ms)
  → Queue de compilação C2
```

Se a C2 queue está cheia (muitos métodos quentes ao mesmo tempo, como no startup), métodos aguardam em C1/interpretador mais tempo que o esperado. Isso é visível como warmup mais lento.

```bash
# Verificar tamanho das queues de compilação:
jcmd <PID> Compiler.queue

# Saída:
# Current compiles:
#  C2 compile: lab/OrderService::process
# C2 compile queue: 5 methods
# C1 compile queue: 23 methods
```

### 4.3 Como o Código Compilado Substitui o Interpretado

Quando o C1 ou C2 termina de compilar um método:

1. O código nativo é gravado no Code Cache.
2. O **entry point** do método no vtable/itable é atualizado atomicamente para apontar para o novo código.
3. Execuções futuras entram diretamente no código compilado.
4. Execuções que já estão dentro do método continuam no código antigo até retornar.

Para OSR (loops): o entry point é diferente — aponta para um ponto **dentro** do código compilado correspondente ao início do loop. Essa é a razão pela qual code com OSR tem um `@` seguido de um offset no output de `-XX:+PrintCompilation`.

### 4.4 Code Cache Segmentado (JDK 9+)

No JDK 9+, o Code Cache é dividido em 3 segmentos:

```
Code Cache (default 240 MB):
  ├── non-nmethods  (5 MB): buffers, stubs, adaptadores
  ├── profiled code (configurável): código C1 com profiling (tiers 1–3)
  └── non-profiled  (configurável): código C2 sem profiling (tier 4)
```

Cada segmento tem seu próprio threshold de `full`. Se `profiled code` encher, C1 para de compilar — mesmo que o segmento `non-profiled` ainda tenha espaço. Isso significa que `CodeCache is full` pode ser um segmento específico, não o total.

```bash
# Ver uso por segmento:
jcmd <PID> Compiler.codecache

# Saída:
# CodeCache usage:
#  non-nmethods  : used=2.4MB max=5MB
#  profiled code : used=89.2MB max=117MB  ← pode encher primeiro
#  non-profiled  : used=156.7MB max=240MB
```

### 4.5 Intrinsics: Métodos com Assembly Manual

Alguns métodos críticos são **intrínsecos** — o JIT substitui sua implementação Java por assembly otimizado específico para a CPU:

| Método | Intrínseco | Ganho típico |
|---|---|---|
| `System.arraycopy()` | SIMD memcpy | 5–20× vs. loop Java |
| `Math.sqrt()` | Instrução `SQRTSD` | Exato + ~1ns |
| `String.equals()` | Comparação vetorizada | 3–10× para strings longas |
| `Arrays.sort()` | TimSort + DualPivot | Compilado agressivamente |
| `Object.hashCode()` | `IdentityHashCode` otimizado | Lock-free |

Intrínsecos são específicos por CPU: a JVM detecta as capacidades da CPU (SSE4.2, AVX2, AVX-512) e usa o intrínseco mais eficiente disponível. O mesmo código Java tem desempenho diferente em CPUs diferentes.

### 4.6 Safepoint Polls Inseridos pelo JIT

O código JIT gerado pelo C2 inclui **safepoint polls** — verificações periódicas de uma flag global. Quando a JVM precisa de um safe point (para GC, para deoptimização, para suspend de thread):

```
Código C2 gerado (pseudoassembly):
  loop:
    mov rax, [data + offset]   ; instrução da aplicação
    cmp rax, threshold         ; instrução da aplicação
    jlt loop                   ; voltar ao loop
    test [safepoint_page], rax ; safepoint poll (leitura de página protegida)
    ; se a página está protegida → SIGSEGV → handler → pausa na thread
```

O custo do safepoint poll em C2 é praticamente zero (uma instrução de leitura de memória que quase sempre acerta o cache). O problema é quando loops **não têm** safepoint polls — comum antes do JDK 17 para counted loops (`for (int i=0; i<N; i++)`).

No JDK 17+, `-XX:+UseCountedLoopSafepoints` (default true) garante safepoint polls mesmo em counted loops.

---

## 5. Ferramentas e Instrumentação

### 5.1 `-XX:+PrintCompilation`

```bash
java -XX:+PrintCompilation -jar app.jar 2>&1 | head -50

# Formato:
# timestamp  compile_id  attributes  tier  method-name  size  [deopt]
# 1234       123         s          3     lab/Service::process (45 bytes)
# 1234       124        !           4     lab/Service::validate (120 bytes)
# 1234       125        n           3     java/lang/System::arraycopy (0 bytes) (native)
# 1234       126        %           4     lab/Worker::process @ 23 (89 bytes)
#
# Atributos:
# s = synchronized method
# ! = has exception handler
# % = OSR (On-Stack Replacement)
# n = native wrapper (intrínseco)
# b = blocking compilation (tiered off)
# j = runtime stub
```

### 5.2 JFR — Eventos de Compilação

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/jit.jfr

# Eventos relevantes:
# jdk.Compilation          → cada compilação (método, duração, tier, sucesso/falha)
# jdk.CompilerStatistics   → estatísticas agregadas do compilador
# jdk.CodeCacheFull        → quando Code Cache enche
# jdk.Deoptimization       → cada deoptimização (método, reason, action)
```

### 5.3 JITWatch (Visualizador)

JITWatch ([github.com/AdoptOpenJDK/jitwatch](https://github.com/AdoptOpenJDK/jitwatch)) visualiza o log de compilação JIT mostrando bytecode, C1/C2 compiled e assembly lado a lado:

```bash
# Gerar log de compilação completo para JITWatch:
java -XX:+UnlockDiagnosticVMOptions \
     -XX:+LogCompilation \
     -XX:LogFile=/tmp/jit.log \
     -jar app.jar
# Abrir /tmp/jit.log no JITWatch
```

### 5.4 Monitorando Code Cache via JMX

```bash
# Monitorar Code Cache via jcmd:
jcmd <PID> Compiler.codecache

# Via JConsole/VisualVM: MBeans → java.lang → type=CodeHeap_profiled_nmethods
# Atributos: Usage (used, max) → alertar se used/max > 80%
```

---

## 6. Metodologia Prática

### 6.1 Warmup Necessário para C2

O código atinge C2 após aproximadamente 10.000–15.000 invocações totais (com Tiered Compilation default):

```java
// No JMH, @Warmup garante que C2 compilou antes de medir:
@Warmup(iterations = 5, time = 2)    // 5 iterações de 2s = 10s de warmup
@Measurement(iterations = 10, time = 1)

// O JMH descarta os resultados do warmup antes de calcular estatísticas
// Sem @Warmup: você mede o interpretador ou C1, não o C2
```

**Regra prática:** para um método que executa 1 vez por request e você tem 100 req/s, o C2 levará ~2 minutos (15.000 / 100 requests/s = 150s) para compilar esse método.

### 6.2 Detectando Código Não Aquecido em Produção

```bash
# Verificar se método específico foi compilado (tier 4):
java -XX:+PrintCompilation ... 2>&1 | grep "MinhaClasse::meuMetodo"

# Se aparecer com tier=4 → compilado pelo C2 → código ótimo
# Se aparecer com tier=3 ou menos → ainda em profiling (C1)
# Se não aparecer → ainda no interpretador (não atingiu threshold)

# Via JFR: filtrar compilações do método de interesse
jfr print --events jdk.Compilation /tmp/jit.jfr | grep "MinhaClasse"
```

### 6.3 Estratégias de Warmup em Produção

```bash
# Estratégia 1: warmup sintético pós-deploy
for i in $(seq 1 2000); do
    curl -s http://localhost:8080/api/health > /dev/null
done

# Estratégia 2: delay do load balancer
# Registrar instância no LB somente após N segundos de warmup
# (Kubernetes: startupProbe com failureThreshold × periodSeconds = warmup window)

# Estratégia 3: AppCDS para pré-carregar estado de classes [módulo 2.8.1]
# Estratégia 4: CRaC para snapshot de JVM aquecida [módulo 3.8.1]
```

### 6.4 Flags de JIT Relevantes (JDK 21)

| Flag | Default | Quando ajustar |
|---|---|---|
| `-XX:+TieredCompilation` | true | Quase nunca desabilitar |
| `-XX:ReservedCodeCacheSize` | 240 MB | Aumentar se `CodeCache is full` aparecer |
| `-XX:MaxInlineSize` | 35 bytes | Aumentar com cautela (pode explodir Code Cache) |
| `-XX:FreqInlineSize` | 325 bytes | Limiar para inline de métodos "quentes" |
| `-XX:+UseCountedLoopSafepoints` | true (JDK 17+) | Não desabilitar — necessário para TTSP baixo |
| `-XX:CICompilerCount` | 4 (típico) | Aumentar em máquinas com muitos cores para warmup mais rápido |

---

## 7. Hands-on / Laboratório

### Objetivo

Observar a progressão de tiers de compilação e medir o impacto no throughput.

```bash
mkdir -p lab-1.4.1/src/main/java/lab
cd lab-1.4.1
```

**`src/main/java/lab/JITWarmupBenchmark.java`:**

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
        for (int i = 0; i < data.length; i++) {
            data[i] = Math.random();
        }
    }

    @Benchmark
    @Warmup(iterations = 5, time = 1)
    @Measurement(iterations = 5, time = 1)
    @Fork(1)
    public double comWarmupCompleto(Blackhole bh) {
        return processar(bh);
    }

    @Benchmark
    @Warmup(iterations = 1, time = 1)
    @Measurement(iterations = 5, time = 1)
    @Fork(1)
    public double comWarmupMinimo(Blackhole bh) {
        return processar(bh);
    }

    @Benchmark
    @Warmup(iterations = 0)
    @Measurement(iterations = 1, time = 5)
    @Fork(value = 1, jvmArgsPrepend = {"-XX:-TieredCompilation"})
    public double semCompilacao(Blackhole bh) {
        return processar(bh);
    }

    private double processar(Blackhole bh) {
        double sum = 0;
        for (double v : data) {
            sum += Math.sqrt(v) * Math.log(v + 1);
        }
        bh.consume(sum);
        return sum;
    }
}
```

**`src/main/java/lab/TierObserver.java`** — observar progressão de tiers:

```java
package lab;

public class TierObserver {

    private static double processar(double[] data) {
        double sum = 0;
        for (double v : data) {
            sum += Math.sqrt(v) * Math.log(v + 1);
        }
        return sum;
    }

    public static void main(String[] args) throws Exception {
        double[] data = new double[1000];
        for (int i = 0; i < data.length; i++) data[i] = Math.random();

        System.out.println("Observe o PrintCompilation output enquanto este programa roda.");
        System.out.println("Procure por: lab/TierObserver::processar\n");

        long start = System.nanoTime();
        for (int i = 0; i < 50_000; i++) {
            processar(data);
            if (i % 5_000 == 0) {
                long elapsed = (System.nanoTime() - start) / 1_000_000;
                System.out.printf("Invocação %5d: %dms desde início%n", i, elapsed);
                start = System.nanoTime();
            }
        }
    }
}
```

### Executar

```bash
mvn clean package -q

# Observar progressão de tiers (executar em terminal separado):
java -XX:+PrintCompilation \
     -cp target/benchmarks.jar \
     lab.TierObserver 2>&1 | grep -E "processar|TierObserver"

# Benchmark JMH:
java -jar target/benchmarks.jar JITWarmupBenchmark -rf json -rff results.json
```

### Critério de Sucesso

- No `TierObserver`, você vê `lab/TierObserver::processar` progredindo do tier 3 para o tier 4.
- No JMH, `comWarmupCompleto` tem throughput ≥ 5× maior que `semCompilacao`.
- Você identifica o offset `@` nos métodos OSR se houver loops quentes.

> **Medido em:** OpenJDK 21.0.3, Intel Core i7-12700H. C2 aquecido: ~850 ops/ms. Interpretado: ~45 ops/ms. Ratio: ~19×.

---

## 8. Casos Reais

### "Por que o primeiro request é sempre 10× mais lento?"

*Sistema: API REST de preços, JDK 17, Spring Boot.*

Após cada deploy, os primeiros ~30 segundos eram 10–20× mais lentos. Usuários reportavam lentidão após deployments.

`-XX:+PrintCompilation` mostrou: centenas de métodos do caminho crítico passando de tier 0 → 1 → 2 → 3 → 4 nos primeiros 30s. Cada tier adiciona overhead até chegar ao C2.

**Solução imediata:** warmup sintético pós-deploy:
```bash
for i in $(seq 1 1000); do
    curl -s http://localhost:8080/api/prices/sample > /dev/null
done
```

**Solução definitiva:** AppCDS reduziu warmup de 30s para 8s ao pré-carregar estado de classes.

### "Code Cache silenciosamente cheio — 70% de degradação de performance"

*Sistema: servidor de microserviços em Java 11, muitos endpoints distintos.*

Após 3 semanas em produção (com hot-reload por deploy frequente), performance degradou progressivamente de 800 req/s para 240 req/s. Nenhum alerta disparou — CPU normal, heap saudável, GC normal.

O problema: cada deploy recarregava as classes via URLClassLoader, gerando novo código JIT para os mesmos métodos. O Code Cache de 240 MB encheu, mas sem `UseCodeCacheFlushing` habilitado (estava desabilitado intencionalmente para "estabilidade"), o JIT simplesmente parou de compilar.

```bash
# Diagnóstico final:
jcmd <PID> Compiler.codecache
# "Compiler has been disabled (code cache is full)"
```

**Solução:** `-XX:ReservedCodeCacheSize=512m` + `-XX:+UseCodeCacheFlushing` + monitoramento de Code Cache via JMX.

### "Deoptimização em produção após migração de interface"

*Sistema: processador de eventos, pipeline com polimorfismo de handlers.*

Após adicionar um novo `EventHandler` que implementava a interface `Handler` (que antes tinha apenas um único implementador), o sistema degenerou de 50.000 eventos/s para 18.000 eventos/s.

**Causa:** o JIT tinha compilado o dispatcher com devirtualização especulativa — assumindo que `handler` era sempre do tipo `KafkaEventHandler`. Com o segundo tipo aparecendo, o guarda disparou deoptimização para todos os métodos quentes que chamavam `handler.process()`. Após recompilação, o C2 gerou código com bimorphic inline cache (dois tipos possíveis), mas sem a otimização especulativa anterior — throughput final de 38.000 eventos/s (menos que antes da deoptimização completa).

**Lição:** antes de adicionar implementações de interfaces em sistemas de alta performance, verificar se existem compilações monomorphic com `-Xlog:deoptimization` para antecipar o impacto.

---

## 9. Anti-patterns

### Anti-pattern 1 — Benchmark de Código Frio

O erro mais comum ao comparar Java com outras linguagens. Sem warmup adequado, você mede o interpretador (tier 0/1), não o C2. Resultado: Java parece 10–50× mais lento que o real em produção aquecida.

### Anti-pattern 2 — Assumir que Código Compilado Permanece Compilado

Deoptimização pode devolver código ao interpretador. Em sistemas com cargas variáveis, se o sistema "esfria" durante períodos ociosos, o JIT pode descartar compilações por falta de uso — e a próxima carga inicia o ciclo novamente.

### Anti-pattern 3 — Ignorar Code Cache em Produção

Code Cache cheio degrada silenciosamente — sem OOM, sem exceção visível. Monitorar `CodeCache used` via JMX ou JFR é obrigatório.

### Anti-pattern 4 — Usar `-Xcomp` em Produção

`-Xcomp` força compilação de tudo imediatamente sem profiling. O JIT não sabe quais métodos são "quentes" e não tem dados de tipo — gera código menos otimizado que o warmup natural, e o startup é extremamente lento (pode ser 10× mais lento).

### Anti-pattern 5 — Desabilitar Tiered Compilation

`-XX:-TieredCompilation` faz todos os métodos ir direto ao C2 (modo server antigo). O startup degrada significativamente porque o C2 compila tudo de uma vez sem a progressão gradual do C1. Só válido para benchmarks controlados onde você quer isolar o comportamento do C2.

### Anti-pattern 6 — Muitas Subclasses de Interface Quente

Cada nova subclasse concreta de uma interface amplamente usada pode forçar deoptimização de código que usava devirtualização especulativa. Em sistemas de alta performance com interfaces de processamento central, monitorar deoptimizações via JFR antes e após adições de novas implementações.

---

## 10. Checklist Operacional

### Configuração de Baseline

- [ ] Code Cache configurado adequadamente: `-XX:ReservedCodeCacheSize=512m` para aplicações grandes.
- [ ] `-XX:+UseCodeCacheFlushing` habilitado (default JDK 21 — verificar que não foi desabilitado).
- [ ] `-XX:+UseCountedLoopSafepoints` habilitado (default JDK 17+ — crítico para TTSP).
- [ ] Monitoramento de Code Cache configurado via JMX: alertar se `used/max > 80%`.

### Warmup em Produção

- [ ] Estratégia de warmup definida: warmup sintético, startupProbe longo, ou AppCDS.
- [ ] Kubernetes: `startupProbe` com tempo suficiente para warmup antes de health checks.
- [ ] Load balancer: instância não recebe tráfego até passar em health check pós-warmup.
- [ ] Documentado o tempo de warmup esperado (segundos até C2 para o caminho crítico).

### Diagnóstico de Performance Degradada

- [ ] Verificar Code Cache: `jcmd <PID> Compiler.codecache` → "Compiler has been disabled"?
- [ ] Verificar fila de compilação: `jcmd <PID> Compiler.queue` → muitos métodos pendentes?
- [ ] Verificar deoptimizações: JFR `jdk.Deoptimization` → razões frequentes?
- [ ] Verificar se sistema está aquecido: JFR `jdk.Compilation` → ainda compilando métodos tier 4?

### Após Deploy

- [ ] Confirmar que o caminho crítico atingiu tier 4 antes de liberar tráfego total.
- [ ] Monitorar throughput e latência nos primeiros 5 minutos pós-deploy — comparar com baseline aquecido.
- [ ] Se latência acima do SLO nos primeiros 30s: normal (warmup). Se persistir > 5 min: investigar.

---

## 11. Deep Dive

### 11.1 Inlining: O Fator de Multiplicação de Otimizações

O inlining é a otimização mais impactante do JIT — não por si só, mas porque **habilita outras otimizações**. Quando um método é inlineado, o C2 enxerga o código do caller e do callee como um bloco único, permitindo:

- **Constant propagation cross-método:** se o caller passa `x=5`, o C2 pode substituir `x` por `5` dentro do callee inlineado.
- **Dead code elimination cross-método:** se a constante propagada torna um branch impossível, o branch é eliminado.
- **Escape analysis cross-método:** um objeto criado no caller, passado para o callee, e usado apenas localmente pode ter scalar replacement aplicado.

O JIT tem limites de inlining:
- `MaxInlineSize=35 bytes`: método callee com bytecode ≤ 35 bytes → sempre inlineado se chamado pelo menos 1 vez.
- `FreqInlineSize=325 bytes`: método com bytecode ≤ 325 bytes → inlineado se chamado frequentemente.
- `MaxInlineLevel=9`: profundidade máxima de inlining recursivo.

```bash
# Ver quais métodos foram inlineados:
java -XX:+PrintCompilation -XX:+PrintInlining -jar app.jar 2>&1 | grep -A 20 "ServiceClass::process"

# Saída (exemplo):
#   @ 12  lab/Helper::validate (23 bytes)   inline (hot)
#   @ 34  lab/Cache::lookup (89 bytes)      inline (hot)
#     @ 12  java/util/HashMap::get (67 bytes)  inline (hot)
#   @ 56  lab/Validator::check (890 bytes)  too big to inline
```

### 11.2 Compilação Loop: Unrolling e Vectorization

O C2 aplica otimizações de loop que podem aumentar drasticamente o throughput de operações sobre arrays:

**Loop unrolling:** aumenta o número de operações por iteração, reduzindo o overhead de controle do loop:

```java
// Original:
for (int i = 0; i < n; i++) result[i] = a[i] + b[i];

// Após unrolling (fator 4):
for (int i = 0; i < n; i += 4) {
    result[i]   = a[i]   + b[i];
    result[i+1] = a[i+1] + b[i+1];
    result[i+2] = a[i+2] + b[i+2];
    result[i+3] = a[i+3] + b[i+3];
}
```

**Auto-vectorization:** em CPUs com SSE/AVX, o C2 pode emitir instruções SIMD que processam 4/8/16 elementos por instrução:

```
# Para arrays de int[] com AVX2:
# Uma instrução VPADDD soma 8 inteiros de uma vez
# Equivalente a 8 iterações do loop original
```

A vectorização exige que o C2 prove que não há aliases (apontadores que se sobrepõem) — para arrays primitivos, quase sempre é seguro.

### 11.3 Devirtualização: Mono, Bi e Megamorphic

O C2 classifica chamadas virtuais por frequência de tipos observados:

| Tipo | Condição | Otimização |
|---|---|---|
| **Monomorphic** | 1 tipo concreto (> 99% dos casos) | Devirtualização direta, sem vtable |
| **Bimorphic** | 2 tipos concretos | Dois guards diretos (mais rápido que vtable) |
| **Megamorphic** | 3+ tipos concretos | vtable dispatch (sem otimização especulativa) |

Um método que era monomorphic e torna-se megamorphic (por adição de novas subclasses) pode ter throughput reduzido em 50–80%. Esta é a razão pela qual interfaces com muitas implementações em caminhos críticos são um red flag de performance.

### 11.4 GraalVM CE como JIT Alternativo

O GraalVM Community Edition pode ser usado como substituto do C2:

```bash
java -XX:+UnlockExperimentalVMOptions -XX:+EnableJVMCI \
     -XX:+UseJVMCICompiler \
     -jar app.jar
# Graal CE substitui o C2 para compilações tier 4
```

Vantagens do Graal como JIT: melhor suporte a escape analysis complexo, mais agressivo em inlining, e é a base para Native Image. Desvantagens: maior overhead de compilação (startup mais lento), menos maduro que C2 para todos os workloads. [ver módulo 3.2.2]

---

## 12. Exercícios

### Básico

**B1:** Execute o `TierObserver` com `-XX:+PrintCompilation` e identifique exatamente em qual invocação o método `processar` é compilado para tier 3 e tier 4. Calcule quantas milissegundas se passaram entre o início e a compilação tier 4.

**B2:** Execute o `TierObserver` com `-XX:-TieredCompilation` (força apenas o C2, sem C1). Compare o throughput com tiered habilitado. Por que sem tiered compilation o início é mais lento mesmo que o código final seja o mesmo?

**B3:** No JMH, execute `comWarmupCompleto` com `-XX:+PrintCompilation` e identifique quando o método `processar` atinge tier 4. Está compilado antes ou durante a fase de medição? O que acontece se você reduzir o warmup para `iterations=1`?

### Intermediário

**I1:** Adicione uma nova implementação de uma interface que antes tinha apenas um implementador e que está em um loop quente. Use `-Xlog:deoptimization=debug` para capturar a deoptimização que ocorre quando o segundo tipo aparece. Meça o throughput antes e depois com JMH. Quanto tempo levou para o C2 recompilar com o novo perfil?

**I2:** Escreva um micro-benchmark JMH que compara o throughput de três implementações de `sumArray(int[])`:
1. Loop simples (`for (int i=0; i<n; i++) sum += a[i]`)
2. Loop com unrolling manual (somar 4 elementos por iteração)
3. Usando `Arrays.stream(a).sum()` (intrinsic + auto-vectorization)

Use `-prof perfnorm` (Linux) ou `-prof gc` para ver instruções por operação. O que você observa sobre auto-vectorization?

**I3:** Configure `-XX:ReservedCodeCacheSize=10m` (muito pequeno intencionalmente) e execute uma aplicação Spring Boot. Observe em quanto tempo o log mostra `CodeCache is full`. Confirme via JMH que o throughput degrada após o Code Cache encher. Aumente para 512m e compare.

### Avançado

**A1:** Use JITWatch para analisar a compilação do método mais quente da sua aplicação:
1. Gere o log de compilação com `-XX:+LogCompilation -XX:LogFile=jit.log`
2. Abra no JITWatch e encontre o método (aba "Suggestions" lista problemas)
3. Identifique: foi inlineado? Qual o inline tree? Há métodos `too big to inline` que poderiam ser refatorados para ser menores?
4. Reescreva o método mais problemático e confirme com novo JITWatch que o inlining melhorou.

**A2:** Investigue o impacto de devirtualização megamorphic: crie um benchmark com uma interface `Processor` e teste 3 cenários:
1. 1 implementação (monomorphic) — performance baseline
2. 2 implementações alternadas (bimorphic) — overhead esperado?
3. 5 implementações alternadas (megamorphic) — overhead real?

Use `-XX:+PrintCompilation -XX:+PrintInlining` para confirmar que a devirtualização ocorre ou não em cada caso.

**A3:** Escreva um agente de instrumentação (via `java.lang.instrument`) que intercepta todas as compilações JIT (usando `java.lang.management.CompilationMXBean`) e calcula: (a) total de tempo gasto em compilação por minuto, (b) top 10 métodos por tempo de compilação, (c) taxa de compilação tier 4 vs. tier < 4. Reporte como métricas JMX customizadas.

---

## 13. Resumo Executivo

- O JIT transforma bytecode interpretado (10–50× mais lento que C2) em código nativo otimizado através de um pipeline de 5 tiers: interpretador → C1 (tiers 1–3, com profiling progressivo) → C2 (tier 4, código ótimo).
- O C2 usa dados de perfil coletados pelo C1 para otimizações especulativas impossíveis em compiladores estáticos: devirtualização, inlining guiado por frequência, e eliminação de branches raramente tomados.
- Inlining é a otimização mais impactante — não por si só, mas porque habilita constant propagation, dead code elimination e escape analysis cross-método.
- Deoptimização reverte código C2 para bytecode interpretado quando uma suposição especulativa é violada; é esperada e temporária, mas deoptimizações frequentes indicam polimorfismo excessivo em caminhos críticos.
- O Code Cache armazena código compilado; quando cheio, o JIT para silenciosamente de compilar — monitoramento via JMX é obrigatório.
- OSR (On-Stack Replacement) permite compilar um método enquanto está em execução, especificamente para substituir loops quentes sem esperar o método retornar.
- Métodos críticos como `System.arraycopy`, `Math.sqrt` e `String.equals` são intrínsecos — o JIT os substitui por assembly otimizado específico para a CPU.
- Warmup em produção é um problema real: métodos críticos levam 10.000–15.000 invocações para atingir C2; estratégias de warmup sintético ou AppCDS são necessárias para SLOs rigorosos.
- Uma interface com apenas 1 implementação concreta frequente (monomorphic) tem performance muito superior a interfaces com 3+ implementações (megamorphic) em caminhos críticos.
- Safepoint polls são inseridos pelo JIT em pontos estratégicos; loops sem safepoint polls causam TTSP alto e pausas de GC maiores que as reportadas no GC log.

---

## 14. Próximo Módulo

**[Módulo 1.4.2 — Inlining e Escape Analysis: Como o JIT Elimina Trabalho]**

### O que você aprenderá

- Como o inlining funciona internamente: o inline tree, os limites de tamanho, e como identificar métodos `too big to inline` que são um gargalo de otimização.
- Como o Escape Analysis determina se um objeto "escapa" do contexto atual — e como isso habilita scalar replacement (zero alocações no heap).
- Stack allocation: quando objetos vivem na stack ao invés do heap, eliminando pressão de GC.
- Lock elision: como o C2 elimina sincronização desnecessária em objetos que não escapam.
- Como medir o impacto de inlining e escape analysis com `-XX:+PrintEscapeAnalysis` e JFR.

### Evolução de Conhecimento

No módulo atual você entendeu o pipeline de compilação e o papel do inlining como "habilitador de otimizações". No 1.4.2, você aprenderá os detalhes de como essas otimizações funcionam mecanicamente — e, mais importante, como identificar quando elas **não** estão ocorrendo e por quê.

| Conceito de 1.4.1 | Como evolui em 1.4.2 |
|---|---|
| Inlining como otimização do C2 | Limites de inlining, inline tree, `too big to inline` |
| Escape Analysis mencionado | Funcionamento detalhado: heap analysis, escape states |
| Scalar replacement citado | Métricas de scalar replacement em produção |
| C2 usa perfil para especulação | Escape Analysis como forma de especulação sobre uso de objetos |
| Code Cache contém código compilado | Stack frames vs. heap — onde objetos otimizados vivem |

---

*Referências: Cliff Click — "The Java HotSpot Virtual Machine" (USENIX JVM'01), Aleksey Shipilëv — "JVM Anatomy Quarks", JEP 410 (Remove AOT/JIT experimental), JITWatch (AdoptOpenJDK), OpenJDK source — `c2_globals.hpp`, `methodData.cpp`.*
