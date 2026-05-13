# Módulo 3.2.1 — Template Interpreter e C2 Sea-of-Nodes

> **Pré-requisitos:** 1.4.1 (JIT compilation), 2.4.1 (PrintCompilation/Inlining), 2.4.2 (deoptimização)
> **Tempo estimado:** 5 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 3 — Advanced

## 1. Por que isto importa

Quando um bug de performance não tem explicação óbvia no código Java, a resposta frequentemente está no comportamento do JIT. Compreender como o C2 transforma bytecode em assembly — através da representação intermediária "sea-of-nodes" — permite diagnosticar por que um método não foi vetorizado, por que uma otimização esperada não ocorreu, ou por que o compilador deoptimizou um método crítico inesperadamente.

Este módulo abre a "caixa preta" do JIT: do template interpreter que executa bytecodes até o C2 que gera assembly otimizado de grau máximo.

---

## 2. Modelo Mental

```
Pipeline de execução HotSpot (tiered compilation):

  Bytecode
     │
     ▼
  ┌─────────────────────────────────────────────────────┐
  │ NÍVEL 0: Template Interpreter                        │
  │ Executa bytecodes um a um via tabela de handlers     │
  │ Coleta: invocation count, backedge count             │
  │ Custo: ~10-100× mais lento que código nativo         │
  └─────────────────────────────────────────────────────┘
     │ invocation > threshold (tier_0_invoke_notify_freq = ~1000)
     ▼
  ┌─────────────────────────────────────────────────────┐
  │ NÍVEL 1-3: C1 Compiler (client)                      │
  │ IR: Control Flow Graph (SSA form)                    │
  │ Otimizações: constant folding, dead code elim        │
  │ Profiling: type profiles, branch profiles inseridos  │
  │ Custo: ~1-3× mais lento que C2                       │
  └─────────────────────────────────────────────────────┘
     │ profiling quente + invocation > threshold
     ▼
  ┌─────────────────────────────────────────────────────┐
  │ NÍVEL 4: C2 Compiler (server)                        │
  │ IR: Sea-of-Nodes (ideal graph)                       │
  │ Otimizações: inlining profundo, escape analysis,     │
  │              scalar replacement, loop transformations │
  │              SIMD vectorization, intrinsics           │
  │ Resultado: código nativo próximo de C++ -O2          │
  └─────────────────────────────────────────────────────┘
```

---

## 3. Mecânica Interna

### 3.1 Template Interpreter: como funciona

O template interpreter é gerado **em runtime** pelo HotSpot durante inicialização da JVM. Para cada opcode JVM (200+ opcodes), um trecho de código assembly é gerado e colocado numa tabela de dispatch.

```
Dispatch table (simplificado):
  opcode[0x60 = iadd]  → assembly: pop rax, pop rbx, add rax,rbx, push rax
  opcode[0xB6 = invokevirtual] → assembly: [vtable lookup + call]
  opcode[0x84 = iinc] → assembly: increment local var in-place

Execução de bytecode:
  1. Carregar próximo byte (pc register)
  2. Usar como índice na dispatch table
  3. Saltar para o handler
  4. Handler executa a operação + vai para próximo bytecode
```

**Por que template interpreter é mais rápido que interpreter "switch":**
Um switch em C requer comparison + branch para cada opcode. O template interpreter usa **computed goto** (endereço direto) — sem comparação. Mas ainda é ~10-50× mais lento que código JIT pois opera em bytecode granular, sem acesso à visão global necessária para otimizações.

**Profiling no interpreter:**
O template interpreter insere contadores em:
- Cada invocação de método (decrementa `invocation_counter`)
- Cada backedge (loop) (decrementa `backedge_counter`)
- Type profile: para invokevirtual/invokeinterface, registra quais tipos concretos foram vistos

Quando `invocation_counter + backedge_counter > threshold`, o método é enviado para compilação.

### 3.2 C2 Sea-of-Nodes: a representação intermediária

A inovação central do C2 (criado por Cliff Click, 1995) é o **ideal graph** (também chamado sea-of-nodes): uma representação que unifica grafos de controle e de dados num único grafo, eliminando a distinção rígida entre "instrução de dado" e "instrução de controle".

```
Código Java:
  int sum = 0;
  for (int i = 0; i < array.length; i++) {
      sum += array[i];
  }

Representação convencional (Control Flow Graph com SSA):
  Block 0: i₀=0, sum₀=0
  Block 1 (loop): phi(i₀,i₂)=i₁, phi(sum₀,sum₂)=sum₁
    array_check(i₁ < length)
    sum₂ = sum₁ + array[i₁]
    i₂ = i₁ + 1
    goto Block 1 if i₂ < length

Sea-of-Nodes (ideal graph):
  Cada operação é um nó.
  Arestas de DADO: fluxo de valores (o resultado de A alimenta B)
  Arestas de CONTROLE: sequenciamento obrigatório (A deve executar antes de B)
  Arestas de MEMÓRIA: dependência de memória (A lê o que B escreveu)
  
  Sem arestas de controle desnecessárias → nós com apenas dependências de dado
  podem ser movidos livremente (hoisting, sinking, loop invariant code motion).
```

**Por que sea-of-nodes é poderoso:**
Em CFG tradicional, instruções dentro de um basic block são ordenadas rigidamente. No sea-of-nodes, só dependências reais (dado e memória) impõem ordem. O compilador descobre automaticamente onde cada operação pode "flutuar" dentro do gráfico — mais liberdade para scheduling e otimização.

### 3.3 Fases do C2

```
1. Parse:      bytecode → sea-of-nodes (ideal graph)
2. Optimize:   inlining, constant folding, dead code, escape analysis
3. IdealLoop:  loop unrolling, loop peeling, strip mining (para SIMD)
4. CCP (Conditional Constant Propagation): propagação de tipos e valores
5. Matcher:    ideal nodes → machine nodes (instrução específica da CPU)
6. RegAlloc:   alocação de registradores (linear scan)
7. Emit:       geração de código assembly final
```

### 3.4 Inlining no C2: o multiplicador de otimizações

```java
// Código antes do inlining:
int result = compute(a, b);

int compute(int x, int y) {
    return x * x + y * y;
}

// Após inlining (na representação interna):
int result = a * a + b * b;  // equivalente lógico
```

O inlining **não é só sobre eliminar overhead de chamada** (~5 ns). O inlining expõe o corpo do método ao compilador, que agora pode:
- Ver que `a * a` pode usar o valor já calculado se `a` aparecer novamente
- Fazer constant folding se `a` ou `b` são constantes conhecidas
- Aplicar escape analysis ao retorno (evitar alocação no heap)
- Vetorizar se o padrão se repetir num loop

**Threshold de inlining no C2:**
- `MaxInlineSize`: 35 bytes de bytecode (métodos pequenos, sempre inline)
- `FreqInlineSize`: 325 bytes de bytecode (métodos grandes, inline se quentes)
- `MaxInlineLevel`: 9 níveis de inlining aninhado
- `MaxRecursiveInlineLevel`: 1 (recursão: apenas 1 nível)

### 3.5 Escape Analysis no C2

```java
// Análise de escape: onde o objeto "escapa" do método?
Point transform(int x, int y) {
    Point p = new Point(x * 2, y * 2);  // p alocado aqui
    return p;  // p escapa: retornado para o chamador
}

void accumulate(int[] values) {
    Point p = new Point(0, 0);  // p NÃO escapa
    for (int v : values) {
        p.x += v;
        p.y += v * 2;
    }
    return p.x + p.y;
}
```

No segundo caso, o C2 detecta que `p` nunca escapa do método:
1. **Scalar replacement:** `p` é substituído pelos campos `p_x` e `p_y` em registradores
2. **Stack allocation:** (equivalente — os campos ficam em registradores ou stack)
3. **Zero alocações no heap:** `new Point(0, 0)` desaparece!

Verificar se escape analysis funcionou:
```bash
# Se o método não aloca: nenhum objeto aparece em alloc profiling
./profiler.sh -e alloc -d 30 -f alloc.html <pid>

# Ou verificar via CompileCommand:
java -XX:+PrintEscapeAnalysis \
     -XX:CompileCommand=compileonly,MyClass::accumulate \
     -XX:+DoEscapeAnalysis \
     MyClass
```

### 3.6 Loop Transformations no C2

```java
// Loop original:
for (int i = 0; i < n; i++) {
    sum += a[i] * b[i];
}

// Após CountedLoop detection:
// C2 verifica que o loop é "counted" (contador inteiro, passo 1, limite constante)
// → candidato a unrolling e vetorização

// Após loop unrolling (fator 4):
for (int i = 0; i < n - 3; i += 4) {
    sum += a[i]   * b[i];
    sum += a[i+1] * b[i+1];
    sum += a[i+2] * b[i+2];
    sum += a[i+3] * b[i+3];
}
// (mais epilogue para i restante)

// Após vetorização (AVX2: 8 ints por instrução):
// VMOVDQU ymm0, [a + i*4]      ; carrega 8 ints de a
// VMOVDQU ymm1, [b + i*4]      ; carrega 8 ints de b
// VPMULLD ymm2, ymm0, ymm1    ; multiplica 8 pares
// VPHADDD ymm3, ymm3, ymm2    ; acumula somas horizontais
```

Assembly verificado via `PrintAssembly` (Módulo 3.4.1).

---

## 4. Como Observar

### PrintCompilation com detalhes de nível

```bash
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintInlining \
     -XX:CompileCommand=print,MyClass::hotMethod \
     MyApp 2>&1 | grep -E "compile|inline"

# Saída esperada:
#    234   45 % 4     MyClass::hotMethod @ 12 (87 bytes)
#                      @ 8   Math::sqrt (6 bytes)   inline (hot)
#                      @ 35  ArrayList::get (5 bytes)   inline (hot)  
#                      @ 52  Helper::compute (42 bytes)   inline (hot)
```

### LogCompilation: log XML completo do C2

```bash
java -XX:+UnlockDiagnosticVMOptions \
     -XX:+LogCompilation \
     -XX:LogFile=/tmp/hotspot.log \
     MyApp

# Processar com JITWatch (ferramenta de visualização):
# https://github.com/AdoptOpenJDK/jitwatch
# JITWatch mostra:
# - Timeline de compilações
# - Bytecode vs assembly side-by-side
# - Decisões de inlining com reasons
# - Deoptimização e reconpilação
```

### Flags de diagnóstico C2

```bash
# Ver se escape analysis está ativo:
java -XX:+PrintFlagsFinal | grep -E "EscapeAnalysis|ScalarReplace"
# DoEscapeAnalysis = true  (default JDK 11+)
# EliminateAllocations = true  (scalar replacement)

# Desabilitar para comparar:
-XX:-DoEscapeAnalysis      # sem escape analysis
-XX:-EliminateAllocations  # sem scalar replacement (mas mantém EA)
```

---

## 5. Como Medir Corretamente

### Medir impacto de inlining

```bash
# Desabilitar inlining completo para isolar overhead de chamada de função:
java -XX:-Inline MyBench  # baseline sem inlining

# Comparar com inlining habilitado:
java MyBench               # normal

# Diferença = custo de não-inlinar os métodos
# Se diferença > 2×: inlining crítico para performance
```

### Medir escape analysis

```java
// JMH com e sem escape analysis:
// -XX:+DoEscapeAnalysis (padrão)
// -XX:-DoEscapeAnalysis (para comparar)
@Fork(value=1, jvmArgsAppend={"-XX:-DoEscapeAnalysis"})
@Benchmark
public long withoutEA() { return allocatingMethod(); }

@Fork(value=1, jvmArgsAppend={"-XX:+DoEscapeAnalysis"})
@Benchmark
public long withEA() { return allocatingMethod(); }
```

### Evitar benchmark que é elide pelo compilador

```java
// O C2 pode eliminar COMPLETAMENTE um loop se:
// - O resultado não é usado (DCE)
// - Todos os valores são conhecidos em compile-time (constant folding)
// - O loop não tem efeitos colaterais observáveis

// Sempre usar Blackhole ou retornar resultado:
@Benchmark
public long sumArray(Blackhole bh) {
    long sum = 0;
    for (int i = 0; i < array.length; i++) sum += array[i];
    bh.consume(sum);
    return sum;  // dupla proteção
}
```

---

## 6. Tuning & Decisões

### Quando ajustar limites de inlining

```bash
# Para métodos de hot path que estão grandes demais para inline:
-XX:MaxInlineSize=50        # aumentar de 35 para 50 bytes
-XX:FreqInlineSize=400      # aumentar de 325 para 400 bytes

# VERIFICAR depois com -XX:+PrintInlining que o método foi inlinado:
# "inline (hot)" = sucesso
# "too big" = ainda não inlinado → aumentar mais ou refatorar

# Inlinar método específico forçado:
-XX:CompileCommand=inline,MyClass::specificMethod
# Ou usando anotação (JDK interno):
@jdk.internal.vm.annotation.ForceInline
```

### Quando desabilitar otimizações para debug

```bash
# Desabilitar todas as otimizações (modo "debug"):
-XX:+TieredCompilation -XX:TieredStopAtLevel=1
# Executa só com C1 nível 1 (nenhuma compilação C2)
# Útil para: isolar se problema é de otimização C2 ou lógica

# Desabilitar só escape analysis:
-XX:-DoEscapeAnalysis

# Desabilitar inlining para método específico:
-XX:CompileCommand=dontinline,MyClass::suspectedMethod
```

### Calibrar compilation thresholds para aplicações específicas

```bash
# Para aplicações com muitos métodos quentes (microservices, frameworks):
-XX:CompileThreshold=1000    # default: 10000 no server
# Compilar mais cedo → JIT quente mais rápido → melhor latência pós-deploy
# Custo: mais tempo de CPU para compilação no início

# Para batch processing (throughput > latência):
-XX:CompileThreshold=15000   # compilar só os mais quentes
# Menos compilação → mais CPU para trabalho útil
```

---

## 7. Anti-Patterns

### Anti-pattern 1: "O JIT vai otimizar"

```java
// ERRADO: código intencionalmente feio assumindo que JIT vai corrigir
String result = "";
for (int i = 0; i < 10000; i++) {
    result += "item" + i;  // O(n²) — JIT não converte concatenação para StringBuilder!
}

// O JIT otimiza:
// ✓ inlining, constant folding, escape analysis, vectorization
// ✗ mudanças algorítmicas (O(n²) → O(n))
// ✗ estruturas de dados incorretas (List → Map quando há lookup por chave)
// ✗ acesso a I/O desnecessário, queries extras ao banco
```

### Anti-pattern 2: Quebrar inlining com hierarquia profunda

```java
// Cada nível de herança adiciona um invokevirtual:
interface A { int compute(); }
abstract class B implements A { /* ... */ }
abstract class C extends B { /* ... */ }
class D extends C {
    public int compute() { return /* ... */ }
}

// Se existem várias implementações de A: JIT vê tipo "não-monomorphic"
// → não pode inlinar → overhead de virtual dispatch em cada chamada
// → overhead de C2 de não conseguir ver o corpo para outras otimizações

// Fix: se profiling mostra sempre o mesmo tipo concreto (monomorphic):
// usar método final ou classe final para dar dica ao JIT
// Ou: checkcast explícito antes do loop quente
```

### Anti-pattern 3: Objetos grandes que quebram scalar replacement

```java
// Objeto pequeno (2 campos): escape analysis → scalar replacement OK
class Point2D { double x, y; }

// Objeto grande (100 campos): escape analysis ainda detecta não-escape
// mas scalar replacement não acontece (muito custoso para o compilador)
class BigRecord { 
    double f1, f2, ..., f100; 
}

// Fix: se está em hot path, decompor em tipos primitivos ou
// usar arrays de primitivos (sem alocação de objeto)
```

---

## 8. War Stories

### "Método de 36 bytes custava 50 ms"

Um serviço de autenticação tinha latência inexplicavelmente alta. O método `validateToken()` tinha 36 bytes de bytecode — 1 byte acima do `MaxInlineSize=35`. O JIT não o inlinava em nenhum call site.

Diagnóstico com `-XX:+PrintInlining`:
```
@ 42  AuthService::validateToken (36 bytes)   too big
```

O método era chamado 10M vezes por segundo. Sem inlining:
- Overhead de chamada virtual: ~5 ns × 10M = 50 ms/s desperdiçados
- JIT não podia ver o corpo para constant folding (token key era constante)
- JIT não podia fazer escape analysis do objeto Token retornado

Fix: `-XX:MaxInlineSize=40` (aumentar threshold por 5 bytes) ou refatorar para extrair a parte crítica em um método de 30 bytes.

Resultado: P99 caiu de 180ms para 45ms.

### "Vectorização falhava por um type-check oculto"

Loop de processamento de imagens devia ser vetorizado pelo C2 (SIMD AVX2). O flamegraph mostrava 60% do tempo em `Arrays.copyOf` dentro do loop — sinal de que algo estava alocando desnecessariamente.

`-XX:+PrintCompilation` revelou:
```
  42  1001 4 ImageProcessor::processRow (156 bytes)
  43  1002 4 ImageProcessor::processRow (156 bytes)  made not entrant
  44  1003 4 ImageProcessor::processRow (156 bytes)  made zombie
```

O método estava sendo compilado, deotimizado e recompilado em loop. Análise com `-XX:+TraceDeoptimization`:
```
Deoptimization REASON: array_check FAILED
  Trap for: bci=87 (type check on byte[])
```

Um `checkcast` para `byte[]` estava falhando esporadicamente (método recebia ocasionalmente `int[]`). Cada falha triggava deoptimização. Sem compilação estável, a vetorização nunca ocorria.

Fix: criar método separado para cada tipo de array, eliminando o cast polimórfico. Loop vetorizado corretamente após fix. Throughput de processamento de imagem: +4×.

---

## 9. Lab Prático

```java
import org.openjdk.jmh.annotations.*;
import java.util.concurrent.TimeUnit;

/**
 * Lab: Observar impacto de inlining, escape analysis e loop vectorization
 *
 * Compile: mvn clean package -DskipTests
 * Run básico:
 *   java -jar target/benchmarks.jar C2Lab -f 1 -wi 3 -i 5
 *
 * Run com PrintCompilation/Inlining:
 *   java -XX:+PrintCompilation -XX:+UnlockDiagnosticVMOptions \
 *        -XX:+PrintInlining -jar target/benchmarks.jar C2Lab -f 1 -wi 1 -i 1
 *
 * Run sem EA para comparar:
 *   java -jar target/benchmarks.jar C2Lab -f 1 -wi 3 -i 5 \
 *        -jvmArgsAppend "-XX:-DoEscapeAnalysis"
 */
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(value = 2, jvmArgsAppend = {"-Xms256m", "-Xmx256m", "-XX:+AlwaysPreTouch"})
public class C2Lab {
    
    static final int N = 10_000;
    final double[] a = new double[N];
    final double[] b = new double[N];
    
    @Setup
    public void setup() {
        for (int i = 0; i < N; i++) {
            a[i] = Math.random();
            b[i] = Math.random();
        }
    }
    
    // ── Experimento 1: Dot product (candidato a vetorização) ─────────────
    @Benchmark
    public double dotProduct() {
        double sum = 0;
        for (int i = 0; i < N; i++) {
            sum += a[i] * b[i];
        }
        return sum;
        // Espera-se: JIT vetoriza com AVX2 (8 doubles por instrução)
        // Verificar com: -XX:+PrintCompilation | grep "dotProduct"
        //   e -prof perfasm para ver VMOVAPD/VMULPD instructions
    }
    
    // ── Experimento 2: Escape Analysis ───────────────────────────────────
    static class Accumulator {
        double value = 0;
        void add(double v) { value += v; }
        double get() { return value; }
    }
    
    @Benchmark
    public double withEscapeAnalysis() {
        Accumulator acc = new Accumulator();  // não escapa → scalar replacement
        for (int i = 0; i < N; i++) {
            acc.add(a[i] * b[i]);
        }
        return acc.get();
        // Com EA: acc não aloca no heap, seus campos vão para registradores
        // Sem EA (-XX:-DoEscapeAnalysis): acc aloca no heap, GC pressure
    }
    
    // ── Experimento 3: Inlining e megamorphic dispatch ─────────────────
    interface Transformer { double transform(double v); }
    
    static class SquareTransformer implements Transformer {
        public double transform(double v) { return v * v; }
    }
    
    static class AbsTransformer implements Transformer {
        public double transform(double v) { return Math.abs(v); }
    }
    
    final Transformer monomorphic = new SquareTransformer();  // 1 tipo
    
    @Benchmark
    public double monomorphicDispatch() {
        double sum = 0;
        for (int i = 0; i < N; i++) {
            sum += monomorphic.transform(a[i]);  // JIT pode inlinar (1 tipo)
        }
        return sum;
    }
    
    // Simular megamorphic (2+ tipos concretos):
    final Transformer[] mixed = {new SquareTransformer(), new AbsTransformer()};
    
    @Benchmark
    public double megamorphicDispatch() {
        double sum = 0;
        for (int i = 0; i < N; i++) {
            sum += mixed[i % 2].transform(a[i]);  // alternando tipos: megamorphic!
        }
        return sum;
        // Esperado: mais lento que monomorphic (JIT não consegue inlinar facilmente)
    }
    
    // ── Experimento 4: Impacto do MaxInlineSize ──────────────────────────
    // Método com ~40 bytes de bytecode (acima do MaxInlineSize=35 padrão)
    static double borderlineMethod(double x, double y, double z) {
        double r1 = x * y + z;
        double r2 = Math.sqrt(r1 * r1 + y * y);
        double r3 = r2 / (x + 1.0);
        double r4 = r3 * z - r1;
        return r4 + r2;
    }
    
    @Benchmark
    public double callBorderlineMethod() {
        double sum = 0;
        for (int i = 0; i < N; i++) {
            sum += borderlineMethod(a[i], b[i], a[(i+1) % N]);
        }
        return sum;
        // Comparar:
        // default (MaxInlineSize=35): método pode não ser inlinado
        // com -XX:MaxInlineSize=50: método inlinado → constant folding disponível
    }
}
```

**Roteiro de análise:**
1. Execute benchmark básico e compare `dotProduct` com `withEscapeAnalysis` — ambos devem ser rápidos
2. Execute com `-XX:-DoEscapeAnalysis` e compare `withEscapeAnalysis` — deve ficar significativamente mais lento
3. Compare `monomorphicDispatch` vs `megamorphicDispatch` — observe overhead de dispatch polimórfico
4. Execute com `-prof perfasm` no `dotProduct` e procure por instruções VMULPD/VMOVAPD (AVX vetorização)
5. Execute `callBorderlineMethod` com `-XX:MaxInlineSize=35` vs `-XX:MaxInlineSize=50` e observe diferença

---

## 10. Leitura Canônica

- **Cliff Click & Michael Paleczny** — "A Simple Graph-Based Intermediate Representation" (1995) — paper original do sea-of-nodes
- **OpenJDK src/hotspot/share/opto/** — código-fonte do C2 (opto = "optimizing compiler")
  - `compile.cpp` — pipeline geral do C2
  - `escape.cpp` — escape analysis
  - `loopTransform.cpp` — transformações de loop
- **Vladimir Kozlov** — "JIT Compilation: C2 Compiler" (YouTube, JVMLS) — talk do autor do C2
- **Aleksey Shipilëv** — "JVM Anatomy Quarks: Escape Analysis" — análise detalhada com benchmarks
- **JITWatch** — ferramenta para visualizar LogCompilation XML (bytecode vs assembly)

---

## 11. Auto-Avaliação

1. Qual é a diferença fundamental entre CFG (Control Flow Graph) e sea-of-nodes? Qual vantagem o sea-of-nodes oferece para otimização?
2. Por que inlining é mais importante para performance do que simplesmente eliminar o overhead de chamada de função?
3. Um método Java de 40 bytes de bytecode está sendo chamado 10 milhões de vezes por segundo. O que você esperaria que acontecesse com o `MaxInlineSize=35` padrão?
4. O que é "megamorphic dispatch" e por que ele prejudica a performance mais do que "bimorphic dispatch"?
5. Descreva o processo pelo qual o C2 elimina uma alocação de objeto usando escape analysis e scalar replacement.

<details>
<summary>Gabarito</summary>

1. CFG organiza o código em basic blocks onde as instruções dentro de um bloco são rigidamente ordenadas. As instruções só podem ser movidas entre blocos seguindo as regras de dominância. No sea-of-nodes, apenas dependências reais (de dado e memória) impõem ordem — instruções sem dependências entre si podem "flutuar" livremente no grafo, dando ao compilador máxima liberdade para scheduling, hoisting (mover invariantes de loop para fora), sinking, e combinar análises de controle com análises de dado num único grafo.

2. Inlining é um "multiplicador de otimizações": ao copiar o corpo do método para o call site, o compilador passa a ter visibilidade de mais código simultaneamente. Com essa visibilidade, pode fazer: constant folding (se argumentos são constantes), common subexpression elimination entre o chamador e o chamado, escape analysis do retorno (evitar alocação), loop vectorization através do boundary do método, e propagação de tipos mais precisa. Sem inlining, o compilador trata o método como uma "caixa preta" e perde todas essas oportunidades.

3. Com `MaxInlineSize=35`, um método de 40 bytes não será inlinado nos call sites. O JIT ainda o compilará para código nativo no C2, mas cada chamada incorrerá em: overhead de despacho virtual se for invokevirtual (~5 ns), proibição de otimizações cross-boundary. Com 10M chamadas/segundo, isso pode custar 50 ms/segundo em overhead puro, mais a perda de constant folding e outras otimizações. A solução é `-XX:MaxInlineSize=45` ou refatorar para extrair o hot path em método ≤35 bytes.

4. Monomorphic dispatch: um call site viu sempre o mesmo tipo concreto → JIT pode inlinar diretamente (guarded inline com 1 verificação de tipo). Bimorphic: 2 tipos concretos → JIT pode fazer inline de ambos (if/else com 2 guards). Megamorphic: 3+ tipos concretos → JIT não pode manter cache de tipo, usa vtable dispatch real sem inlining. O JIT "desiste" de inlinar após ver 3+ tipos distintos num call site, pois o overhead de verificar N tipos supera o benefício. Megamorphic dispatch é 3-5× mais caro que monomorphic e impede vetorização do loop.

5. O processo: (1) Parse — o C2 constrói o ideal graph, marcando o objeto como "novo" (AllocationNode). (2) Escape analysis — analisa todos os usos do objeto: se nenhum uso "escapa" (nem é retornado, nem passado a método não-inlinado, nem armazenado em campo não-local, nem sincronizado), o objeto é marcado como "NoEscape". (3) Scalar replacement — cada campo do objeto é transformado num valor escalar (uma variável/registro independente). O AllocationNode é removido do grafo. (4) Register allocation — os escalares são alocados em registradores. Resultado: `new Point(x, y)` com dois campos `x` e `y` de tipo `double` vira dois registradores `xmm0` e `xmm1` — zero bytes alocados no heap.

</details>
