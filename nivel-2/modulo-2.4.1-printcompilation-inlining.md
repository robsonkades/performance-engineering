# Módulo 2.4.1 — PrintCompilation e PrintInlining: Lendo o Output do JIT

> **Pré-requisitos:** módulos 1.4.1 (JIT Compilation), 1.4.2 (Inlining e Escape Analysis)
> **Tempo estimado:** 5 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um time otimizou um método de processamento de JSON e ficou surpreso que o JMH mostrava performance idêntica antes e depois da refatoração. A refatoração havia dividido um método de 200 linhas em 5 métodos de 40 linhas cada.

O diagnóstico com `-XX:+PrintInlining` revelou:

```
@ 42   com.myapp.JsonProcessor::processValue (200 bytes)   inline (hot)
```

Depois da refatoração:
```
@ 42   com.myapp.JsonProcessor::processMainLogic (45 bytes)   inline (hot)
@  8     com.myapp.JsonProcessor::validateInput (38 bytes)    inline (hot)
@  15    com.myapp.JsonProcessor::parseNumber (52 bytes)      inline (hot)
@  31    com.myapp.JsonProcessor::parseString (67 bytes)      !inline (size > MaxInlineSize)
@  45    com.myapp.JsonProcessor::formatOutput (71 bytes)     !inline (size > MaxInlineSize)
```

Dois métodos não estavam sendo inlineados porque excediam o limite padrão de `MaxInlineSize=35` bytes de bytecode. A refatoração que "melhorou a legibilidade" havia quebrado o inlining do JIT, degradando performance.

A solução: anotar os métodos críticos ou ajustar `FreqInlineSize`, ou reorganizar para que os métodos hot ficassem abaixo do threshold.

Sem entender o output do JIT, é impossível saber se o compilador está fazendo as otimizações esperadas — e impossível diagnosticar casos como este.

> 📚 **Fonte primária:** Aleksey Shipilëv — "The Black Magic of (Java) Method Dispatch" (2015, blog.shipilev.net); Cliff Click — "The Sea of Nodes" (PLDI 2004); JVM Flags reference: -XX:+PrintCompilation.

---

## 2. Modelo mental

### 2.1 O pipeline de compilação JIT

```
Bytecode interpretado → profiling de tipos e frequências
         │
         │ (método ficou "hot" — invocações > CompileThreshold)
         ▼
    C1 (Client Compiler) — nível 1-3
    ├── Nível 1: compilação rápida, sem profiling
    ├── Nível 2: compilação com contadores de invocação
    └── Nível 3: compilação com profiling completo de tipos
         │
         │ (método ficou muito hot — profiling completo coletado)
         ▼
    C2 (Server Compiler) — nível 4
    ├── Otimizações agressivas (inlining, escape analysis, etc.)
    ├── Loop unrolling, vectorization
    └── Geração de código nativo otimizado

PrintCompilation mostra: quando e como cada método é compilado
PrintInlining mostra: quais chamadas foram inlineadas (dentro do C2)
```

### 2.2 Decodificando o output de PrintCompilation

```
[timestamp]  [compile_id]  [flags]  [class::method]  ([size] bytes)  [deopt_info]

Exemplo:
  456  312    b   com.myapp.Service::process (145 bytes)
  457  313    b   java.util.HashMap::get (56 bytes)
  458  311    n   java.lang.System::arraycopy (0 bytes)   (intrinsic)
  459  314       com.myapp.Service::oldMethod (80 bytes)  made not entrant
  460  315  %  !  com.myapp.HotLoop::compute @ 42 (200 bytes)
```

**Campos:**
- `timestamp`: milissegundos desde o início da JVM
- `compile_id`: ID sequencial da compilação
- `flags`: ver tabela abaixo
- `class::method`: método compilado
- `@ N`: offset do OSR (on-stack replacement) se aplicável
- `size`: tamanho em bytes de bytecode

**Flags de compilação:**

| Flag | Significado |
|------|-------------|
| (vazio) | Nível 4 (C2 completo) |
| `b` | Blocking (compilação síncrona) |
| `n` | Native (método nativo) |
| `s` | Synchronized |
| `!` | Tem exception handler |
| `%` | OSR (On-Stack Replacement — dentro de loop) |
| `*` | Geração de código nativo sem profiling |
| `1`, `2`, `3` | Compilação de nível 1, 2, ou 3 (C1) |

**"made not entrant":** O código compilado foi invalidado. Threads que já entraram no método continuam, mas novas invocações vão para a versão recompilada ou interpretador.

---

## 3. Mecânica interna

### 3.1 Habilitando PrintCompilation

```bash
# JDK 21: usar -Xlog para compilação
java -Xlog:jit+compilation=debug:file=jit.log:time,uptime \
  -jar app.jar

# Equivalente legado (ainda funciona em JDK 21):
java -XX:+PrintCompilation \
  -jar app.jar

# Output completo com nível de compilação:
java -Xlog:jit+compilation=trace:file=jit_trace.log \
  -jar app.jar
```

### 3.2 Habilitando PrintInlining

PrintInlining mostra, para cada método compilado pelo C2, quais chamadas dentro dele foram (ou não) inlineadas:

```bash
# ATENÇÃO: requer habilitar PrintCompilation também
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintInlining \
  -jar app.jar 2>&1 | grep -A 20 "YourClass::yourMethod"
```

**Output de PrintInlining:**

```
316   com.myapp.Calculator::compute (78 bytes)
                  @ 5   java.lang.Math::abs (8 bytes)   inline (hot)
                  @ 15  com.myapp.Utils::normalize (45 bytes)   inline (hot)
                  @ 28  com.myapp.BigHelper::doHeavyWork (156 bytes)   !inline (size > FreqInlineSize)
                  @ 45  com.myapp.Utils::format (28 bytes)   inline (hot)
                  @ 61  java.lang.String::valueOf (5 bytes)   inline (hot)
```

**Razões de non-inline:**

| Razão | Significado | Ação |
|-------|-------------|------|
| `size > MaxInlineSize` | Bytecode > 35 bytes e não hot | Reduzir tamanho ou tornar hot |
| `size > FreqInlineSize` | Bytecode > 325 bytes mesmo sendo hot | Extrair lógica central |
| `not hot` | Método não foi chamado frequentemente | Aguardar warmup ou verificar path |
| `never executed` | Nunca foi invocado até agora | Path frio — OK |
| `callee is too large` | Alias para size > FreqInlineSize | Idem |
| `inlining too deep` | MaxInlineLevel atingido | Raramente é problema |
| `polymorphic call site` | Mais de 2 tipos diferentes no call site | Tornar tipo mais específico |
| `virtual call` | invokevirtual não resolvido | JIT não tem informação de tipo suficiente |
| `not compilable` | Método não pode ser compilado (ex: @DontInline) | Verificar anotações |

### 3.3 Thresholds de inlining

```
Threshold para inlining:
├── MaxInlineSize (default: 35 bytes bytecode)
│   └── Métodos com bytecode ≤ 35 bytes são inlineados mesmo "frios"
│
└── FreqInlineSize (default: 325 bytes bytecode)
    └── Métodos com bytecode ≤ 325 bytes são inlineados se "hot"
        ("hot" = invocado frequentemente no caminho quente)
```

**Por que esses limites?**
- Inlining aumenta o tamanho do método compilado (mais código nativo)
- Métodos compilados muito grandes não cabem em cache L1 de instruções
- Trade-off: inlining melhora performance (sem overhead de call) mas piora cache de instrução

### 3.4 On-Stack Replacement (OSR)

OSR é a compilação de um método *enquanto ele está executando*. Ocorre quando um loop longo é detectado como hot antes de o método retornar:

```bash
# Identificar OSR no log:
grep "%" jit.log  # o símbolo % indica OSR

# Exemplo:
# 789  456 %  com.myapp.BatchProcessor::processAll @ 42 (300 bytes)
# @ 42: offset no bytecode onde o OSR ocorreu (dentro do loop)
```

OSR é menos eficiente que compilação "normal" porque:
1. O JIT não pode eliminar overhead de variáveis que já estavam no stack (antes da compilação)
2. A entrada no OSR precisa reconstruir o frame do método

> 💡 **Insight:** Se você vê muitos OSR (% flag), pode significar que há loops muito longos que não retornam. Dividir loops longos em métodos menores permite compilação normal em vez de OSR.

### 3.5 JFR para eventos de compilação

```bash
# JFR captura eventos de compilação sem overhead de -XX:+PrintCompilation:
jcmd <pid> JFR.start duration=60s filename=jit.jfr settings=profile

# Eventos relevantes:
# jdk.Compilation: cada compilação (duração, ID, método)
# jdk.CompilerInlining: inlining decisions (JDK 17+)
# jdk.CompilerFailure: falhas de compilação
# jdk.Deoptimization: quando código compilado é invalidado
```

```java
// Analisar eventos de compilação via JFR API:
try (RecordingFile rf = new RecordingFile(Path.of("jit.jfr"))) {
    rf.readAllEvents().stream()
        .filter(e -> e.getEventType().getName().equals("jdk.Compilation"))
        .sorted(Comparator.comparingLong(e -> e.getDuration().toMillis()))
        .limit(20)
        .forEach(e -> System.out.printf("%-60s  %dms%n",
            e.getString("method.type.name") + "::" + e.getString("method.name"),
            e.getDuration().toMillis()));
}
```

---

## 4. Como observar (instrumentação)

### 4.1 Filtrando output de PrintCompilation

O output de PrintCompilation é volumoso. Filtrar para sua aplicação:

```bash
# Compilar e executar com PrintCompilation, filtrar por pacote:
java -XX:+PrintCompilation ... 2>&1 | grep "com.myapp"

# Ver apenas compilações de nível 4 (C2):
java -XX:+PrintCompilation ... 2>&1 | grep -v " [123] " | grep "com.myapp"

# Ver deoptimizações (made not entrant):
java -XX:+PrintCompilation ... 2>&1 | grep "not entrant"
java -XX:+PrintCompilation ... 2>&1 | grep "uncommon trap"
```

### 4.2 Verificando inlining de um método específico

```bash
# Verificar se um método específico está sendo inlineado:
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintInlining \
  -jar app.jar 2>&1 | \
  awk '/MyClass::myMethod/{found=1} found{print; if(/^[0-9]/ && !/MyClass::myMethod/) found=0}'
```

### 4.3 JITWatch: visualização gráfica

JITWatch é uma ferramenta gráfica que parseia o output de PrintCompilation e PrintInlining e apresenta de forma interativa:

```bash
# Gerar log para JITWatch:
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintInlining \
     -XX:+LogCompilation \
  -jar app.jar

# O LogCompilation gera um arquivo compilation.log (XML)
# Abrir com JITWatch: https://github.com/AdoptOpenJDK/jitwatch
```

---

## 5. Como medir corretamente

### 5.1 Warmup adequado antes de analisar PrintCompilation

O JIT compila métodos progressivamente. Analisar PrintCompilation antes do warmup mostra apenas compilações de nível 1-3, que são menos otimizadas.

```bash
# Warmup: aguardar até que os métodos críticos estejam em nível 4
# Verificar: grep para sua classe no log, ver quando o "b" desaparece
# (sem "b" = compilação assíncrona = C2 completo)

# JMH garante warmup correto:
@Warmup(iterations = 5, time = 2)  # 10s de warmup
@Measurement(iterations = 10, time = 2)
```

### 5.2 Correlacionando PrintInlining com JMH

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
public class InliningBenchmark {
    
    @Benchmark
    public int callSmallMethod(MyState state) {
        return state.helper.smallMethod(state.value);  // deve ser inlineado
    }
    
    @Benchmark
    public int callLargeMethod(MyState state) {
        return state.helper.largeMethod(state.value);  // pode não ser inlineado
    }
}
```

```bash
# Rodar JMH com PrintCompilation para ver inlining decisions:
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintInlining \
     -jar benchmarks.jar InliningBenchmark 2>&1 | \
  grep -E "(InliningBenchmark|MyHelper)"
```

### 5.3 Usando `@CompilerControl` para controlar inlining

```java
import jdk.internal.vm.annotation.*;  // JDK 9+

// Forçar inlining:
@ForceInline
public int criticalMethod() { ... }

// Prevenir inlining (para isolar benchmarks):
@DontInline
public int dontInlineThis() { ... }

// JMH também oferece:
import org.openjdk.jmh.annotations.CompilerControl;

@CompilerControl(CompilerControl.Mode.INLINE)
public int forceInline() { ... }

@CompilerControl(CompilerControl.Mode.DONT_INLINE)
public int preventInline() { ... }

@CompilerControl(CompilerControl.Mode.EXCLUDE)
public int noCompile() { ... }  // sempre interpretado
```

---

## 6. Tuning & decisões

### 6.1 Quando ajustar thresholds de inlining

**Caso 1: Método hot não está sendo inlineado por tamanho**

```bash
# Symptom: "size > MaxInlineSize" para método frequentemente chamado
# Diagnóstico: o método tem 40-100 bytes de bytecode (acima de MaxInlineSize=35)

# Solução 1: aumentar MaxInlineSize (afeta todos os métodos):
java -XX:MaxInlineSize=50 ...

# Solução 2: aumentar FreqInlineSize para métodos hot (mais seletivo):
java -XX:FreqInlineSize=500 ...

# Solução 3: usar @ForceInline no método específico
```

> ⚠️ **Armadilha:** Aumentar MaxInlineSize/FreqInlineSize globalmente pode piorar performance ao inlinear métodos que deveriam ficar separados (aumento de code size → cache I-cache misses).

**Caso 2: Inlining não ocorre por polimorfismo**

```bash
# Symptom: "polymorphic call site" ou "virtual call"
# Causa: o JIT viu múltiplos tipos concretos para o mesmo call site

# Diagnóstico:
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintInlining ... 2>&1 | \
  grep "polymorphic"

# Soluções:
# 1. Tornar a classe/método final
final class MyProcessor { ... }

# 2. Reduzir polimorfismo (usar tipo específico no call site)
# Em vez de: List<Processor> processors = ...
# Usar: ArrayList<ConcreteProcessor> processors = ...

# 3. Aceitar bimorphic dispatch (2 tipos — JIT otimiza com inline cache)
```

### 6.2 Forçar compilação antecipada

```bash
# Compilar métodos mais cedo (menor CompileThreshold):
java -XX:CompileThreshold=500 ...    # default: 10000 (server) / 1500 (client)

# Para análise: compilar tudo imediatamente (desabilitado em produção):
java -Xcomp ...    # força compilação antecipada de todos os métodos
                   # WARNING: pode ser mais lento (sem profiling de tipos)
```

### 6.3 Flags úteis de diagnóstico JIT

```bash
# Ver taxa de compilação:
jstat -compiler <pid>
# Output:
# Compiled Failed Invalid   Time   FailedType FailedMethod
#     3421      0       0  42.31          0   

# Ver compilações em andamento:
jcmd <pid> Compiler.queue

# Forçar compilação de método específico:
jcmd <pid> Compiler.directives_add <directives.json>
# directives.json:
# [{ "match": "com/myapp/Service.process(*)", "ForceCompile": true }]
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Medir performance antes do warmup completo

```java
// ERRADO: medir logo após o início
long start = System.nanoTime();
int result = processData(data);  // pode estar interpretado ou em C1
long elapsed = System.nanoTime() - start;

// CORRETO: aguardar compilação C2
for (int i = 0; i < 20_000; i++) processData(data);  // warmup
long start = System.nanoTime();
int result = processData(data);  // agora em C2
long elapsed = System.nanoTime() - start;
```

### 7.2 Assumir que um método pequeno sempre será inlineado

```java
// 35 bytes é o limite de MaxInlineSize
// Métodos com code trivial podem ainda não ser inlineados se:
// 1. O call site não é hot (chamado poucas vezes)
// 2. O método lança exceções (exception handler conta no tamanho)
// 3. O método é virtual com múltiplos implementadores

// Verificar com PrintInlining, não assumir
```

### 7.3 Usar `-XX:+PrintCompilation` em produção contínua

PrintCompilation tem overhead significativo (lock global + I/O por compilação). Use apenas em sessões de diagnóstico. Para monitoramento contínuo, usar JFR com `jdk.Compilation` (overhead < 1%).

### 7.4 Confundir "compiled" com "otimizado"

Um método compilado em nível 1 (C1 sem profiling) é muito diferente de compilado em nível 4 (C2 com todas as otimizações). `PrintCompilation` mostra o nível. Buscar métodos hot em nível < 4 — eles são candidatos a recompilação mais otimizada após mais profiling.

---

## 8. Casos reais / war stories

### 8.1 O método que "sumiu" do JIT

Uma equipe notou que seu método mais crítico aparecia no JFR como consumindo 40% do tempo, mas `PrintCompilation` não mostrava compilação dele. O método estava sendo chamado, mas não compilado.

Diagnóstico: o método tinha uma anotação `@NotNull` de um framework de validação que foi processada por um agente Java, adicionando verificações ao bytecode. O bytecode após o agente tinha 450 bytes — acima de `FreqInlineSize=325` e portanto não inlineável. Mas, mais importante, o método tinha um `try-catch` adicionado pelo agente que o tornava "não otimizável" por algumas otimizações do C2.

```
# PrintInlining mostrava:
@ 42  com.myapp.Service::process (450 bytes)  !inline (size > FreqInlineSize)
```

Solução: mover a validação para o caller (antes do método), mantendo o método principal sem anotações de validação e com bytecode abaixo de 150 bytes.

### 8.2 OSR mascarando bottleneck

Um processamento batch era "rápido no início, lento no meio". O profiling mostrava que a aceleração JIT não ocorria como esperado.

PrintCompilation revelou:
```
1234  789 %  com.myapp.Batch::process @ 156 (500 bytes)   [OSR]
```

O loop principal `while (hasNext())` nunca retornava — era um loop de 500ms. O JIT compilou via OSR, mas o código OSR é menos otimizado. Reestruturar para um loop com máximo de 10.000 iterações que retornava e era reinvocado permitiu compilação normal (mais rápida).

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Observar decisões de inlining do JIT em código real, identificar casos onde inlining não ocorre, e medir o impacto com JMH.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
JMH: 1.37
JITWatch (opcional): https://github.com/AdoptOpenJDK/jitwatch
Tempo esperado: 75 minutos
```

### 9.3 Código para análise

```java
// InliningLab.java
public class InliningLab {
    
    // Método pequeno: 8 bytes bytecode → SEMPRE inlineado
    public static int small(int x) {
        return x * 2;
    }
    
    // Método médio: ~30 bytes bytecode → inlineado se hot
    public static int medium(int x, int y) {
        if (x < 0) x = -x;
        if (y < 0) y = -y;
        return x + y;
    }
    
    // Método grande: ~200 bytes bytecode → provavelmente NÃO inlineado
    public static String large(int x) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 10; i++) {
            sb.append("item").append(i).append("=").append(x * i).append(";");
        }
        return sb.toString();
    }
    
    // Método virtual: depende do tipo concreto para inlining
    public interface Processor { int process(int x); }
    
    public static class FastProcessor implements Processor {
        public int process(int x) { return x * 3; }
    }
    
    public static class SlowProcessor implements Processor {
        public int process(int x) {
            // Simula processamento mais pesado
            int result = x;
            for (int i = 0; i < 10; i++) result += i;
            return result;
        }
    }
    
    public static void main(String[] args) throws Exception {
        // Verificar PIDs para attach do profiler
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Aguardando warmup...");
        Thread.sleep(2000);
        
        // Warmup e exercitar métodos
        int sum = 0;
        for (int i = 0; i < 100_000; i++) {
            sum += small(i);
            sum += medium(i, i + 1);
            sum += large(i).length();
        }
        System.out.println("Warmup done, sum=" + sum);
        Thread.sleep(60_000);  // aguardar análise
    }
}
```

### 9.4 Procedimento

```bash
# Compilar e executar com flags de diagnóstico
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintInlining \
     InliningLab 2> jit_output.txt &

# Aguardar warmup, depois analisar:
grep "InliningLab" jit_output.txt | head -50
grep "small\|medium\|large" jit_output.txt | head -30

# Exercício 1: identificar qual método não é inlineado e por quê
# Exercício 2: aumentar MaxInlineSize e verificar se muda
java -XX:MaxInlineSize=250 -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining \
     InliningLab 2> jit_output_larger.txt

# Exercício 3: medir com JMH
# (criar JMH benchmark que chama cada método e comparar performance
#  com e sem inlining forçado via @CompilerControl)
```

### 9.5 Critérios de sucesso

1. Identificar corretamente quais métodos são inlineados e quais não são
2. Identificar a razão de não-inlining (tamanho, polimorfismo, etc.)
3. Demonstrar que aumentar MaxInlineSize muda o comportamento de inlining do `medium()` ou `large()`
4. Medir com JMH a diferença de performance entre método inlineado e não-inlineado

---

## 10. Leitura adicional canônica

1. **Aleksey Shipilëv — "The Black Magic of (Java) Method Dispatch" (2015)**
   - https://shipilev.net/blog/2015/black-magic-method-dispatch/ — Análise profunda de inlining e dispatch.

2. **JITWatch — GitHub**
   - https://github.com/AdoptOpenJDK/jitwatch — Ferramenta essencial para visualizar inlining decisions.

3. **Cliff Click, Michael Paleczny — "A Simple Graph-Based Intermediate Representation" (1995)**
   - Paper do Sea of Nodes IR do C2 — base de todas as otimizações do JIT.

4. **Vladimir Ivanov — "JIT Compilation in OpenJDK" (JPoint 2016)**
   - Apresentação técnica sobre a pipeline de compilação C1/C2.

5. **JEP 410 — Remove the Experimental AOT and JIT Compiler**
   - https://openjdk.org/jeps/410 — Contexto sobre a direção do JIT no OpenJDK.

6. **GraalVM CE como JIT alternativo — docs.graalvm.org**
   - Como usar Graal como compilador JIT em vez de C2 (via JVMCI).

---

## 11. Auto-avaliação

**Questão 1 — Leitura de log:**
O seguinte output de PrintCompilation aparece:
```
1234  567 !  com.app.Service::handle (89 bytes)   made not entrant
1235  568  b  com.app.Service::handle (89 bytes)
```
O que aconteceu? Por que "made not entrant"? O que "b" significa?

**Questão 2 — Diagnóstico:**
PrintInlining mostra `!inline (polymorphic call site)` para um método em seu hot path. Quais são as duas abordagens mais eficazes para resolver isso? Quando cada uma se aplica?

**Questão 3 — Por que:**
Por que o JIT tem limites de tamanho (MaxInlineSize, FreqInlineSize) para inlining, em vez de sempre inlinear todos os métodos hot?

**Questão 4 — O que aconteceria se:**
Você usa `@ForceInline` em um método de 500 bytes de bytecode. O JIT ignora o ForceInline se o método excede FreqInlineSize? O que acontece se você usa `@ForceInline` em um método que lança exceções não verificadas?

**Questão 5 — Projeto:**
Você tem um método crítico `DataTransformer::transform` com 280 bytes de bytecode que não está sendo inlineado (acima de FreqInlineSize=325? não — espera, 280 < 325, então deve ser hot). O PrintInlining mostra `!inline (not hot)`. Isso significa que o método não está sendo chamado frequentemente. Mas o JFR mostra o método consumindo 35% do CPU. Explique essa aparente contradição e descreva sua estratégia de investigação.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
O método `handle` foi recompilado. "Made not entrant" significa que a versão #567 foi invalidada — pode ter ocorrido uma deoptimização (ex: novo tipo foi carregado que contradiz uma suposição do JIT), ou uma nova compilação mais otimizada foi gerada. "b" na compilação #568 significa "blocking" — a compilação foi feita de forma síncrona (o thread esperou pela compilação). Isso é incomum em produção; ocorre quando o JIT está sobrecarregado ou quando compilação imediata é necessária.

**Q2:**
Abordagem 1 — Tornar o call site monomorphic: garantir que apenas um tipo concreto é passado para o método. Usar tipos finais (`final class`), ou refatorar para que o tipo concreto seja visível no call site (ex: armazenar como `ConcreteType` em vez de `Interface`). Aplica-se quando o polimorfismo é "acidental" — na prática só um tipo é usado. Abordagem 2 — Aceitar bimorphic dispatch: o JIT suporta otimização para até 2 tipos (inline cache). Garantir que o call site veja no máximo 2 tipos concretos — o JIT gera código com um teste de tipo e duas chamadas diretas. Aplica-se quando há 2 implementações legítimas (ex: cached vs uncached).

**Q3:**
Inlining tem custos: (1) Aumenta o tamanho do código compilado do método caller — pode não caber no cache de instrução L1 (tipicamente 32 KB). Cache misses de instrução são caros (~10-50 ciclos). (2) O C2 tem tempo de compilação proporcional ao tamanho do método. Inlinar tudo tornaria a compilação impraticável. (3) Algumas otimizações do C2 têm complexidade exponencial com o tamanho do método — limitar tamanho limita complexidade. Os limites (35 bytes e 325 bytes) foram calibrados empiricamente para maximizar throughput geral, não throughput de um método específico.

**Q4:**
`@ForceInline` é uma diretiva para o compilador, mas tem limites. Se o método excede o threshold absoluto de inlining interno do JIT (que pode ser maior que FreqInlineSize), o ForceInline é ignorado e o método não é inlineado. O comportamento exato depende da implementação do JIT — em HotSpot C2, `@ForceInline` aumenta a probabilidade mas não garante. Para `@ForceInline` em método com exception handlers: exception handlers adicionam bytecode extra e são tratados de forma especial pelo C2. Um método com muitos exception paths pode não ser inlineado mesmo com ForceInline.

**Q5:**
Contradição aparente: se o método não está sendo inlineado por "not hot" mas consome 35% de CPU, pode significar: (1) O método em si é compilado mas as chamadas DENTRO dele (a outros métodos) é que não estão sendo inlineadas — o PrintInlining mostra decisões de inlining dentro do compilador do caller, não do próprio método. O método pode estar compilado em nível 4 e ser hot, mas suas chamadas internas ao `transform` a partir de algum outro método de alto nível não são hot o suficiente. (2) O JFR está amostrado antes do warmup completo. (3) O método é chamado de múltiplos call sites, cada um pouco hot — mas o total é 35% de CPU. Investigação: usar `jstat -compiler`, verificar se `transform` está no Code Cache (`jcmd JVM.code_cache`), checar se há compilação em nível 4 (`grep transform jit.log | grep -v " [123] "`), e usar async-profiler para ver QUEM chama `transform` (flamegraph para o CPU).

</details>
