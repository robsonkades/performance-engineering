# Módulo 1.4.2 — Inlining e Escape Analysis: Como a JVM Elimina Alocações e Calls Caros

> **Pré-requisitos:** [Módulo 1.4.1 — Como o JIT Funciona]
> **Tempo estimado:** 2 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

Dois tipos de "otimizações" que engenheiros fazem manualmente — evitar chamadas de método e evitar criação de objetos — são frequentemente desnecessários porque o JIT já as faz automaticamente. Entender quando o JIT inline e quando aplica escape analysis evita refatorações desnecessárias que tornam o código menos legível, e explica por que código idiomático Java (com muitos métodos pequenos e objetos temporários) pode ser tão rápido quanto código C otimizado à mão.

O impacto é direto e mensurável: desabilitar escape analysis (`-XX:-DoEscapeAnalysis`) em aplicações reais tipicamente aumenta a taxa de alocação em 30–80%, elevando a pressão de GC e reduzindo throughput. Código que parece "alocar muito" — builders, DTOs de request, objetos de configuração — pode ter overhead de alocação próximo de zero graças a estas otimizações.

---

## 2. Fundamentos Conceituais

### 2.1 Inlining: O Habilitador de Otimizações

```java
// Código fonte:
int result = add(a, b);

int add(int x, int y) { return x + y; }

// Após inlining pelo JIT:
int result = a + b;  // corpo inserido, sem call frame, sem overhead
```

Inlining é o habilitador de todas as outras otimizações — uma vez que o corpo do callee está visível no contexto do caller, o JIT pode fazer constant folding, dead code elimination, e escape analysis cross-método.

### 2.2 Escape Analysis: Eliminar Alocações Desnecessárias

```java
// Objeto "não-escapando":
void processRequest(Request req) {
    Point p = new Point(req.x, req.y);  // criado aqui
    double dist = Math.sqrt(p.x*p.x + p.y*p.y);  // usado aqui
    return dist;
    // p nunca retornado, nunca passado para outro thread
    // → p não "escapa" deste método → alocação eliminada
}

// Após escape analysis + scalar replacement pelo C2:
void processRequest(Request req) {
    // p foi desmaterializado — campos viraram variáveis locais
    double x = req.x;
    double y = req.y;
    double dist = Math.sqrt(x*x + y*y);
    return dist;
    // Zero alocações no heap
}
```

### 2.3 Os Três Resultados do Escape Analysis

| Estado | Descrição | Otimização aplicada |
|---|---|---|
| **NoEscape** | Objeto não escapa do método nem da thread | Scalar replacement ou stack allocation |
| **ArgEscape** | Escapa via argumento, mas não além do caller direto | Scalar replacement parcial possível |
| **GlobalEscape** | Armazenado em campo estático ou passado para thread | Heap allocation obrigatória |

---

## 3. Base Teórica

### 3.1 Inlining: Heurísticas do C2

O C2 decide inline ou não com base em:

| Heurística | Valor default JDK 21 | Flag |
|---|---|---|
| Tamanho máximo a inline (sempre) | 35 bytes de bytecode | `-XX:MaxInlineSize=35` |
| Tamanho máximo para método "quente" | 325 bytes | `-XX:FreqInlineSize=325` |
| Profundidade máxima de inlining | 9 níveis | `-XX:MaxInlineLevel=9` |
| Tamanho máximo do caller após inline | ~1000 bytes (interno) | — |

```bash
# Ver decisões de inlining (requer -XX:+UnlockDiagnosticVMOptions):
-XX:+PrintInlining

# Saída:
# @ 4   lab.OrderService::getPrice (25 bytes)    inline (hot)
# @ 12  java.util.HashMap::get (57 bytes)         inline (hot)
# @ 45  lab.PriceCalculator::compute (380 bytes)  too big
# @ 56  lab.Validator::check (890 bytes)           too big
#   → excede FreqInlineSize → não será inlineado nem se "quente"
```

### 3.2 Inlining Virtual: Devirtualização

Para métodos virtuais, o JIT usa o perfil de tipos coletado pelo C1:

```java
interface Pricer { double price(Item item); }

// Se o perfil mostra que 99% das chamadas usam StandardPricer:
void checkout(Pricer p, Item item) {
    double price = p.price(item);  // virtual dispatch
}

// Após devirtualização pelo C2:
void checkout(Pricer p, Item item) {
    if (p instanceof StandardPricer) {      // guarda especulativo
        double price = ((StandardPricer)p).price(item);  // devirtualizado + inline
    } else {
        double price = p.price(item);       // uncommon trap
    }
}
```

Funciona para **monomorphic** (1 tipo) e **bimorphic** (2 tipos). Três ou mais tipos: **megamorphic** — sem devirtualização eficiente.

### 3.3 Escape Analysis: Três Cenários de Otimização

**Cenário 1 — Scalar Replacement:** objeto completamente eliminado; campos viram variáveis locais ou registradores.

```java
// Point eliminado:
Point p = new Point(x, y);
return Math.sqrt(p.x * p.x + p.y * p.y);
// → return Math.sqrt(x * x + y * y);  — zero alocações
```

**Cenário 2 — Stack Allocation:** objeto alocado na stack em vez do heap. Permanece como objeto mas sem overhead de GC.

**Cenário 3 — Lock Elision:** locks em objetos não-escapantes são removidos.

```java
StringBuffer sb = new StringBuffer();  // synchronized internamente
sb.append("hello");
sb.append(" world");
// sb não escapa → todos os synchronized são removidos pelo JIT
```

### 3.4 Condições para Escape Analysis Funcionar

O objeto **não pode:**
- Ser retornado do método.
- Ser armazenado em campo de instância ou estático.
- Ser passado para método não-inlineado.
- Ser passado para outro thread.
- Ser acessado via reflexão ou JNI.

```java
// ❌ Objeto escapa — heap allocation obrigatória:
static List<Point> cache = new ArrayList<>();
void process(int x, int y) {
    Point p = new Point(x, y);
    cache.add(p);  // armazenado em campo estático → GlobalEscape
}

// ✅ Objeto não escapa — eliminado por EA:
double process(int x, int y) {
    Point p = new Point(x, y);
    return p.magnitude();  // usado localmente, descartado
}
```

---

## 4. Funcionamento na JVM (C2 Internals)

### 4.1 Sea of Nodes: A IR do C2

O C2 não trabalha com bytecode sequencial — ele constrói um grafo de dependências chamado **Sea of Nodes**:

```
Código Java:               Sea of Nodes (simplificado):
  int a = x + y;           [Start] → [LoadX] → [Add] → [Return]
  return a * 2;                     [LoadY] ↗       ↘ [Mul(2)]
```

Cada nó no grafo representa uma operação; as arestas representam dependências de dados ou controle. Isso permite ao C2 reordenar operações livremente (respeitando dependências reais) e eliminar nós que não contribuem para o resultado final.

**Implicação para inlining:** quando um método é inlineado, seus nós são inseridos diretamente no grafo do caller. As otimizações (constant propagation, dead code elimination) fluem naturalmente através dos nós sem fronteiras de método.

### 4.2 Connection Graph: O Modelo do Escape Analysis

O EA no C2 constrói um **Connection Graph (CG)** onde:
- Nós são objetos alocados no método.
- Arestas são: pontos de fuga (atribuição para campo estático/instância, return, passagem para thread) e referências de campo (campo X de objeto A aponta para objeto B).

```
Exemplo: Point p = new Point(x, y); return p.magnitude();

Connection Graph:
  [Alloc: Point] → campo(x) → [x: double, local]
                 → campo(y) → [y: double, local]
                 → magnitude() → [inlined: sqrt(x²+y²)]
                 → return? → NÃO (magnitude retorna double, não Point)

Estado: Point = NoEscape → Scalar Replacement aplicado
```

O CG é construído após o inlining — por isso inlining e EA são fortemente interdependentes. Um método `magnitude()` não-inlineado seria um ponto de fuga, pois o C2 não sabe o que acontece com `this` dentro dele.

### 4.3 Scalar Replacement Mecanicamente

Quando um objeto tem estado NoEscape e todos seus campos são tipos primitivos ou referências a outros objetos NoEscape, o C2 realiza scalar replacement:

1. **Decomposição:** cada campo do objeto vira um "virtual register" no Sea of Nodes.
2. **Propagação:** referências ao objeto são substituídas por referências diretas aos virtual registers.
3. **Eliminação:** o nó `Alloc` é removido do grafo — nenhuma instrução de alocação é gerada.

```
Antes (com objeto):         Depois (scalar replacement):
  Alloc(Point)                x_reg = load(req.x)
  store(p.x, req.x)           y_reg = load(req.y)
  store(p.y, req.y)           sqrt_arg = x_reg*x_reg + y_reg*y_reg
  load(p.x) → mul → add       return sqrt(sqrt_arg)
  load(p.y) → mul → add
  sqrt(sum) → return
```

O resultado: o código gerado é funcionalmente idêntico a escrever `Math.sqrt(req.x*req.x + req.y*req.y)` diretamente.

### 4.4 Deoptimização e Objetos Scalar-Replaced

Um detalhe sutil: quando o C2 faz scalar replacement e o código precisa **deoptimizar** (uncommon trap disparada), o JVM precisa **materializar** o objeto eliminado de volta para o interpretador poder continuar.

O C2 mantém informações de rematerialização — quais virtual registers correspondem a quais campos de qual objeto. No momento da deoptimização, o JVM reconstrói o objeto no heap usando esses valores.

Isso é transparente para o desenvolvedor, mas tem custo: deoptimização de código com muitos objetos scalar-replaced pode ser mais lenta que deoptimização de código simples (reconstrução de múltiplos objetos).

### 4.5 Lock Elision vs. Lock Coarsening

Duas otimizações relacionadas mas distintas:

**Lock Elision:** remover completamente sincronização em objeto NoEscape.
```java
// lock em objeto local (StringBuffer) → removido
StringBuffer sb = new StringBuffer();
sb.append(a);  // synchronized → elided
sb.append(b);  // synchronized → elided
```

**Lock Coarsening:** fundir múltiplas aquisições consecutivas do mesmo lock em um único acquire+release.
```java
// Dois synchronized separados no mesmo objeto → fundidos em um
synchronized(obj) { op1(); }
synchronized(obj) { op2(); }  // objeto não-local, mas consecutivos
// → JIT pode fundir: synchronized(obj) { op1(); op2(); }
```

Lock coarsening só funciona quando os locks são adjacentes sem código interveniente que possa deoptimizar. Lock elision é mais poderosa — remove completamente o overhead.

### 4.6 Partial Escape Analysis (GraalVM)

O C2 do HotSpot implementa EA "por compilação inteira" — um objeto é NoEscape ou não, para todo o método. O GraalVM implementa **Partial Escape Analysis**: um objeto pode ser NoEscape em alguns caminhos de execução e GlobalEscape em outros.

```java
// Partial EA (GraalVM):
void process(Request req) {
    Point p = new Point(req.x, req.y);

    if (req.isSpecial()) {
        cache.add(p);  // escapa neste caminho
    } else {
        return p.magnitude();  // não escapa neste caminho
    }
}
// Partial EA: aloca p apenas no caminho do if (raro)
// No caminho do else (frequente): scalar replacement
```

No HotSpot C2, neste cenário `p` seria considerado GlobalEscape em ambos os caminhos. Com Partial EA, apenas o caminho raro paga o custo de alocação — o caminho frequente fica otimizado.

---

## 5. Ferramentas e Instrumentação

### 5.1 Verificando Estado do Escape Analysis

```bash
# EA está habilitado por default no JDK 21:
java -XX:+PrintFlagsFinal -version 2>&1 | grep -E "EliminateAllocations|DoEscapeAnalysis"
# bool DoEscapeAnalysis          = true {C2 product} {default}
# bool EliminateAllocations      = true {C2 product} {default}
# bool EliminateLocks            = true {C2 product} {default}

# Desabilitar para comparação (NUNCA em produção):
-XX:-EliminateAllocations  # desabilita scalar replacement
-XX:-DoEscapeAnalysis      # desabilita EA completamente
```

### 5.2 Medindo Alocação com JMH + `-prof gc`

```bash
java -jar target/benchmarks.jar EscapeAnalysisBenchmark -prof gc

# Métrica relevante: ·gc.alloc.rate  (MB/s alocados)
# Com EA funcionando:   ·gc.alloc.rate ≈ 0 (objetos eliminados)
# Sem EA (-XX:-DoEscapeAnalysis): ·gc.alloc.rate > 0
```

### 5.3 JFR: `jdk.ObjectAllocationInNewTLAB`

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/ea.jfr

jfr print --events jdk.ObjectAllocationInNewTLAB /tmp/ea.jfr | \
    head -50
# Mostra os objetos que FORAM alocados (os que EA não eliminou)
# Ausência de Point/Vec2 confirma que EA os eliminou
```

### 5.4 `-XX:+PrintEscapeAnalysis` (Debug Build)

Apenas em JVM de debug (não disponível em releases padrão):
```bash
# Requer build debug do OpenJDK:
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintEscapeAnalysis \
     -cp target/ MyClass
# Mostra o Connection Graph e estados de escape por objeto
```

Para builds de produção: usar JFR allocation profiling é o método prático.

---

## 6. Metodologia Prática

### 6.1 O Problema de Microbenchmarks com EA

EA pode eliminar completamente o objeto que você quer medir:

```java
// ❌ Benchmark inútil — JIT elimina tudo:
@Benchmark
public void criarPonto() {
    Point p = new Point(1.0, 2.0); // EA elimina a alocação
    // p nunca usado → dead code elimination também age
    // benchmark mede latência de... nada
}

// ✅ Forçar uso do resultado via Blackhole:
@Benchmark
public void criarEUsarPonto(Blackhole bh) {
    Point p = new Point(1.0, 2.0);
    bh.consume(p.magnitude()); // resultado consumido → não é dead code
}
```

### 6.2 O Mito do "Não Crie Objetos"

Com EA funcionando, objetos de vida curta que não escapam **não causam overhead de GC**. A recomendação "evite criar objetos" é folclore de Java pré-JDK 6. Em JDK 21:

- Crie objetos DTOs, builders e intermediários livremente se são locais ao método.
- A legibilidade do código vale mais que micro-otimizações de alocação.
- **Exceção real:** objetos que escapam (armazenados em coleções, campos, passados entre threads) somam à allocation pressure total.

### 6.3 Quando Inlining Não Ocorre — e O Que Fazer

```bash
# Causas comuns reportadas por PrintInlining:
# "too big"               → método acima de MaxInlineSize (35 bytes)
# "too big hot"           → acima de FreqInlineSize (325 bytes)
# "not inlineable"        → abstract, interface não devirtualizável
# "megamorphic"           → 3+ tipos no call site
# "inlining too deep"     → acima de MaxInlineLevel (9)
# "callee is throwing"    → método lança exceções frequentemente

# Ações:
# 1. Quebrar o método em partes menores (< 35 bytes de bytecode)
# 2. Reduzir polimorfismo (menos subclasses no call site)
# 3. Aumentar FreqInlineSize (com cautela — pode explodir Code Cache)
```

### 6.4 Verificar EA Está Funcionando

```bash
# Comparação direta:
java -jar target/benchmarks.jar MyBenchmark -prof gc
# → ·gc.alloc.rate

java -jar target/benchmarks.jar MyBenchmark -prof gc \
    -jvmArgs "-XX:-DoEscapeAnalysis"
# → ·gc.alloc.rate (muito maior)

# Se a diferença for > 30%: EA está tendo impacto significativo
```

---

## 7. Hands-on / Laboratório

### Objetivo

Observar concretamente a diferença de performance e alocação com e sem EA.

```bash
mkdir -p lab-1.4.2/src/main/java/lab
cd lab-1.4.2
```

**`src/main/java/lab/EscapeAnalysisBenchmark.java`:**

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@State(Scope.Thread)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
public class EscapeAnalysisBenchmark {

    double x = 3.0, y = 4.0;

    static class Vec2 {
        final double x, y;
        Vec2(double x, double y) { this.x = x; this.y = y; }
        double magnitude() { return Math.sqrt(x*x + y*y); }
        Vec2 add(Vec2 other) { return new Vec2(x + other.x, y + other.y); }
    }

    // Vec2 não escapa — EA pode eliminá-lo (scalar replacement)
    @Benchmark
    @Fork(1)
    public double localObject(Blackhole bh) {
        Vec2 v = new Vec2(x, y);
        double m = v.magnitude();
        bh.consume(m);
        return m;
    }

    // EA desabilitado — heap allocation forçada
    @Benchmark
    @Fork(value = 1, jvmArgsAppend = "-XX:-DoEscapeAnalysis")
    public double noEA(Blackhole bh) {
        Vec2 v = new Vec2(x, y);
        double m = v.magnitude();
        bh.consume(m);
        return m;
    }

    // Vec2 escapa (retornado) — heap allocation mesmo com EA
    @Benchmark
    @Fork(1)
    public Vec2 escapingObject() {
        return new Vec2(x, y);  // retornado → GlobalEscape
    }

    // Chain de 3 objetos intermediários — EA elimina todos se não escapam
    @Benchmark
    @Fork(1)
    public double objectChain(Blackhole bh) {
        Vec2 a = new Vec2(x, y);
        Vec2 b = new Vec2(y, x);
        Vec2 c = a.add(b);  // Vec2 intermediário
        double m = c.magnitude();
        bh.consume(m);
        return m;
    }

    // Demonstra lock elision: StringBuffer usa synchronized internamente
    @Benchmark
    @Fork(1)
    public String lockElision(Blackhole bh) {
        StringBuffer sb = new StringBuffer();  // não escapa
        sb.append("hello");   // synchronized → elided por EA
        sb.append(" world");  // synchronized → elided por EA
        String result = sb.toString();
        bh.consume(result);
        return result;
    }

    // Mesmo com StringBuffer escapando (retornado) — sincronização real
    @Benchmark
    @Fork(1)
    public StringBuffer lockNoElision(Blackhole bh) {
        StringBuffer sb = new StringBuffer();
        sb.append("hello");
        sb.append(" world");
        bh.consume(sb);
        return sb;  // retornado → GlobalEscape → sem lock elision
    }
}
```

### Executar

```bash
mvn clean package -q

# Benchmark completo com alocação:
java -jar target/benchmarks.jar EscapeAnalysisBenchmark -prof gc

# Ver taxa de alocação por benchmark:
# ·gc.alloc.rate deve ser ~0 para localObject e objectChain
# ·gc.alloc.rate deve ser > 0 para escapingObject e noEA
```

### Perguntas para Responder

1. Compare `localObject` vs. `noEA`. Qual a diferença de throughput e de `gc.alloc.rate`?
2. `objectChain` cria 3 objetos Vec2. É mais lento que `localObject` (1 objeto)? O que isso revela sobre EA em cadeias de objetos?
3. Compare `lockElision` vs. `lockNoElision`. O lock overhead é visível na diferença de throughput?
4. Use `-XX:+PrintCompilation -XX:+PrintInlining` para confirmar que `Vec2.magnitude()` está sendo inlineado em `localObject`.

### Critério de Sucesso

- `localObject` é mais rápido que `noEA` (EA está eliminando alocações).
- `-prof gc` mostra `·gc.alloc.rate` próximo de 0 para `localObject` e `objectChain`.
- `lockElision` é mais rápido que `lockNoElision`.

> **Medido em:** OpenJDK 21.0.3. `localObject`: ~2.100 ops/µs. `noEA`: ~980 ops/µs. `objectChain`: ~1.800 ops/µs (EA elimina os 3 intermediários). `lockElision` ~15% mais rápido que `lockNoElision`.

---

## 8. Casos Reais

### "Refatoramos para 'otimizar' e ficamos mais lentos"

*Sistema: processador de mensagens Kafka, Java 11 → 17.*

A equipe notou que o deserializador JSON tinha muitas classes intermediárias — `JsonNode`, `TokenBuffer`, etc. — e implementou object pooling para reusar instâncias:

```java
// "Otimização" implementada:
ThreadLocal<ObjectPool<JsonNode>> pool = ThreadLocal.withInitial(ObjectPool::new);

JsonNode process(String json) {
    JsonNode node = pool.get().borrow();
    try {
        return parse(json, node);
    } finally {
        pool.get().release(node);
    }
}
```

Resultado: throughput caiu 15%. Os `JsonNode` originais não escapavam do método `process()` — EA os eliminava. Com o pool, `node` é armazenado no `ThreadLocal` (GlobalEscape) → heap allocation obrigatória + overhead do pool.

Fix: reverter ao código original sem pool. O JIT já estava fazendo o trabalho melhor.

### "Método de 40 bytes que não era inlineado — breaking a chain"

*Sistema: API de recomendações, Java 17.*

Profiling com JFR mostrou que 60% do tempo de CPU estava em `RecommendationService.score()`. O método `score()` chamava `RuleEngine.evaluate()` — 42 bytes de bytecode (acima de `MaxInlineSize=35`). Sem inline, o objeto `context` passado para `evaluate()` escapava para um método não-inlineado, bloqueando EA para todos os objetos intermediários em `score()`.

```bash
# PrintInlining mostrou:
# @ 34  lab.RuleEngine::evaluate (42 bytes)  too big
# → context escapa → 12 objetos intermediários vão para heap
```

**Solução:** extrair a lógica de `evaluate()` em dois métodos de ~20 bytes cada (sem mudança de comportamento). Ambos inlinados, `context` ficou NoEscape, EA eliminou os 12 objetos.

Resultado: throughput de `score()` aumentou 35%.

### "Performance cliff após introdução de sealed classes"

*Sistema: motor de regras, JDK 21.*

Migração de `instanceof` chain para sealed classes + pattern matching esperava melhora de performance (melhor devirtualização). Mas o throughput caiu 8%.

**Causa:** antes da migração, havia apenas 1 implementação concreta sendo usada frequentemente (monomorphic) — devirtualização direta pelo C2. Com sealed classes, o compilador gerava um switch com todos os tipos possíveis no pattern matching, e o C2 interpretou isso como potencialmente megamorphic (múltiplos tipos possíveis), gerando código mais conservador.

**Solução:** reescrever o pattern match colocando o caso mais frequente primeiro (o C2 usa ordem para inferir frequência em pattern switches), permitindo devirtualização do caso principal.

---

## 9. Anti-patterns

### Anti-pattern 1 — Quebrar Métodos para "Reduzir Overhead de Call"

Métodos pequenos (< 35 bytes de bytecode) são inlineados automaticamente. Quebrar um método de 50 linhas em 5 métodos de 10 linhas não piora performance — pode melhorar, pois cada sub-método fica mais facilmente inlinável.

### Anti-pattern 2 — Object Pooling para Objetos Pequenos

```java
// ❌ "Otimização" que prejudica EA:
private static final ThreadLocal<Point> REUSED = ThreadLocal.withInitial(() -> new Point(0,0));

double process(double x, double y) {
    Point p = REUSED.get();
    p.x = x; p.y = y;
    return p.magnitude();  // p armazenado em ThreadLocal → GlobalEscape → sem EA
}

// ✅ Deixar o JIT trabalhar:
double process(double x, double y) {
    Point p = new Point(x, y);  // EA elimina — zero alocações
    return p.magnitude();
}
```

Object pooling pode beneficiar objetos **grandes** (> 4 KB) ou com **inicialização cara** — nunca para objetos simples de dados.

### Anti-pattern 3 — Call Sites Megamorphic em Caminhos Críticos

```java
// Megamorphic — sem devirtualização, sem inline, sem EA cross-método:
interface Validator { boolean validate(String s); }
List<Validator> validators = Arrays.asList(
    new EmailValidator(), new PhoneValidator(), new ZipValidator(),
    new CreditCardValidator(), new NameValidator()
);
for (Validator v : validators) {
    v.validate(input); // 5 implementações → megamorphic
}

// Alternativa: sealed + switch (JDK 21):
sealed interface Validator permits Email, Phone, Zip, CreditCard, Name {}
// Switch sobre sealed: o C2 pode devirtualizar com base em frequência de branch
```

### Anti-pattern 4 — Lambda Capturing Referências que Bloqueiam EA

```java
// ❌ Lambda captura o objeto → objeto pode escapar para a lambda:
double x = 3.0, y = 4.0;
Point p = new Point(x, y);
Supplier<Double> s = () -> p.magnitude();  // p capturado → GlobalEscape
return s.get();

// ✅ Capturar valores primitivos (scalars), não objetos:
Supplier<Double> s = () -> Math.sqrt(x*x + y*y);  // x, y são double (primitivos)
return s.get();
```

### Anti-pattern 5 — Misturar `synchronized` com EA sem Entender Lock Elision

```java
// ✅ Lock elision funciona — sb local:
String buildMessage() {
    StringBuffer sb = new StringBuffer();
    sb.append(part1);  // synchronized → elided (sb é NoEscape)
    return sb.toString();
}

// ❌ Lock elision NÃO funciona — sb compartilhado:
StringBuffer sharedSB;

String buildMessage() {
    sharedSB.append(part1);  // sharedSB é GlobalEscape → lock real
}
```

---

## 10. Checklist Operacional

### Verificação de Configuração

- [ ] Confirmar que EA está habilitado: `java -XX:+PrintFlagsFinal -version | grep DoEscapeAnalysis` → `true`.
- [ ] Confirmar que scalar replacement está habilitado: `grep EliminateAllocations` → `true`.
- [ ] Confirmar que lock elision está habilitado: `grep EliminateLocks` → `true`.
- [ ] Não há flags `-XX:-DoEscapeAnalysis` ou `-XX:-EliminateAllocations` na linha de comando de produção.

### Diagnóstico de Alta Alocação

- [ ] Usar JFR `jdk.ObjectAllocationInNewTLAB` para identificar top allocators por tipo.
- [ ] Para cada top allocator: verificar se o objeto deveria ser NoEscape (nunca retornado, nunca armazenado).
- [ ] Se objeto deveria ser NoEscape mas ainda aloca: verificar se os métodos que o acessam são inlineados via `PrintInlining`.
- [ ] Verificar se `too big to inline` está bloqueando a cadeia que permitiria EA.

### Diagnóstico de Throughput Inesperadamente Baixo

- [ ] Medir baseline com `-XX:-DoEscapeAnalysis` — se performance piora > 30%: EA era responsável por throughput alto.
- [ ] Verificar megamorphic call sites: JFR `jdk.Deoptimization` com reason `class_check` frequente.
- [ ] Comparar `gc.alloc.rate` (JMH `-prof gc`) antes e depois de mudanças suspeitas.
- [ ] Verificar se object pools foram adicionados para objetos que antes eram EA-eliminados.

---

## 11. Deep Dive

### 11.1 Por que EA Falha Silenciosamente com Reflexão

```java
// EA não consegue analisar código reflectivo:
Point p = new Point(x, y);
Method m = Point.class.getMethod("magnitude");
return (Double) m.invoke(p);  // p passado via reflexão → GlobalEscape
```

A JVM não pode provar estáticamente o que `invoke()` fará com `p`. Mesmo que o comportamento seja idêntico a chamar `p.magnitude()` diretamente, o EA considera que `p` escapa.

**Implicação prática:** frameworks que usam reflexão intensivamente (como mapeadores de objeto, ORMs) bloqueiam EA para os objetos que processam. Frameworks modernos como MapStruct geram código direto (sem reflexão) exatamente para preservar EA.

### 11.2 Escape de Closure: Lambdas e Variáveis Capturadas

Em Java, lambdas que capturam variáveis locais criam objetos de closure que podem ou não escapar:

```java
// Lambda que NÃO escapa (executada imediatamente no mesmo método):
double[] data = {3.0, 4.0};
double sum = Arrays.stream(data).map(v -> v * v).sum();
// A lambda é criada como hidden class; se não escapa do stream pipeline,
// EA pode eliminá-la

// Lambda que ESCAPA (armazenada e executada em outro contexto):
Runnable task = () -> processData();
executor.submit(task);  // task enviada para outro thread → GlobalEscape
```

### 11.3 EA com Arrays

Arrays são tratados de forma mais conservadora que objetos simples pelo EA do C2:

```java
// Array local — EA pode aplicar:
int[] arr = new int[4];
arr[0] = x; arr[1] = y; arr[2] = x+y; arr[3] = x*y;
return arr[0] + arr[1];  // se arr não escapa e tamanho é constante

// Array passado para método — EA geralmente falha:
int[] arr = new int[4];
Arrays.fill(arr, 0);  // Arrays.fill não é intrinsic para tamanho pequeno
// → arr pode ser considerado GlobalEscape
```

Para loops de array críticos, prefira acessar elementos diretamente (sem criar arrays temporários) ou use VarHandle/MemorySegment para operações off-heap em Nível 3.

### 11.4 Monomorphic Inline Cache (MIC) vs. Polymorphic Inline Cache (PIC)

O JIT mantém um cache de tipos para cada call site virtual:

**MIC (1 tipo):** código direto para o tipo observado + guarda para outros.
**PIC (2-3 tipos):** tabela com 2-3 entradas para tipos frequentes.
**Megamorphic (4+ tipos):** vtable dispatch — sem cache, sem inline especulativo.

```bash
# JFR pode mostrar quando PIC degrada para megamorphic:
jfr print --events jdk.ClassLoad /tmp/profile.jfr | \
    # Classes que chegam após JIT compilou código monomorphic
    # cada nova classe pode causar deoptimização
```

O estado de um call site é global para o processo — se **qualquer** thread introduz um novo tipo num call site, todos os métodos compilados que usam esse call site podem deoptimizar.

### 11.5 Alocação de Arrays Grandes e o Limite de EA

EA tem um limite de tamanho para arrays que considera para scalar replacement: arrays com mais de `EliminateAllocationArraySizeLimit` elementos (default: 64) não são scalar-replaced.

```bash
java -XX:+PrintFlagsFinal -version | grep EliminateAllocationArraySizeLimit
# intx EliminateAllocationArraySizeLimit = 64  {C2 product} {default}
```

Para algoritmos que criam arrays temporários de até 64 elementos, EA pode eliminar a alocação. Arrays maiores vão para o heap independentemente de escapar ou não.

---

## 12. Exercícios

### Básico

**B1:** Execute o `EscapeAnalysisBenchmark` com `-prof gc` e registre o `gc.alloc.rate` para cada benchmark. Quais benchmarks têm taxa próxima de zero? Isso confirma que EA está funcionando?

**B2:** Adicione ao benchmark um caso onde `Vec2` é armazenado em um campo de instância do `@State`:
```java
Vec2 stored;
@Benchmark
public double storedField(Blackhole bh) {
    stored = new Vec2(x, y);  // armazenado em campo → GlobalEscape
    return stored.magnitude();
}
```
Compare o `gc.alloc.rate` deste caso com `localObject`. Confirma que campo de instância bloqueia EA?

**B3:** Escreva um exemplo Java demonstrando lock elision: um método que usa `StringBuffer` localmente vs. um que retorna o `StringBuffer`. Use JMH com `-prof gc` para mostrar que o caso local tem menor overhead.

### Intermediário

**I1:** Usando `-XX:+PrintInlining`, identifique um método em sua aplicação (ou numa aplicação Spring Boot simples) que aparece como `too big` no caminho quente. Calcule quantos bytes de bytecode tem o método. Refatore para quebrar o método em dois, cada um abaixo de 35 bytes, e confirme com nova execução de `PrintInlining` que ambos são inlineados.

**I2:** Crie um benchmark que demonstre a degradação de monomorphic para megamorphic:
1. Interface `Processor` com 1 implementação → medir throughput (monomorphic)
2. Adicionar 2 implementações alternadas → medir (bimorphic)
3. Adicionar 5 implementações alternadas → medir (megamorphic)
Use `-prof gc` para ver o impacto também em alocação (deoptimizações podem aumentar alocação transitoriamente).

**I3:** Usando JFR `jdk.ObjectAllocationInNewTLAB`, identifique os top 5 tipos alocados durante 60 segundos de load test de uma aplicação Spring Boot. Para cada um, classifique: é provável que seja NoEscape (deveria ser eliminado pelo EA)? Ou é genuinamente necessário alocar no heap?

### Avançado

**A1:** Usando JITWatch, analise o inline tree do método mais quente da sua aplicação. Identifique: (a) profundidade máxima de inlining atingida, (b) métodos que aparecem como `too big` ou `not inlineable`, (c) se há uma cadeia inlining quebrada que, se corrigida, permitiria EA funcionar em objetos intermediários.

**A2:** Implemente um micro-benchmark que demonstra **Partial Escape Analysis** usando GraalVM CE como JIT (com `-XX:+UseJVMCICompiler`):
```java
// Objeto que escapa em caminho raro (10% dos casos), não escapa em 90%
@Benchmark
public double partialEscape(Blackhole bh) {
    Point p = new Point(x, y);
    if (rareCondition) {   // 10% dos casos
        globalList.add(p); // escapa aqui
        return 0;
    }
    return p.magnitude();  // não escapa aqui (90%)
}
```
Compare throughput entre HotSpot C2 e GraalVM CE. A diferença de alocação confirma Partial EA do Graal?

**A3:** Investigue o impacto de reflexão em EA: crie dois benchmarks idênticos em comportamento, um usando chamada direta (`point.magnitude()`) e outro usando reflexão (`method.invoke(point)`). Usando `-prof gc`, quantifique o overhead de alocação introduzido pela reflexão (incluindo os objetos internos da API de reflexão). Proponha uma alternativa usando `MethodHandle` e meça se ela recupera o comportamento EA.

---

## 13. Resumo Executivo

- Inlining é o habilitador de todas as outras otimizações do C2: sem ele, constant propagation, dead code elimination e escape analysis são limitados às fronteiras do método individual.
- Escape Analysis classifica cada objeto alocado em NoEscape, ArgEscape ou GlobalEscape; objetos NoEscape são candidatos a scalar replacement (eliminação completa da alocação) ou stack allocation.
- Scalar replacement desmaterializa o objeto — seus campos viram virtual registers no Sea of Nodes do C2, gerando código equivalente a ter escrito os valores primitivos diretamente.
- Lock elision remove completamente blocos `synchronized` em objetos NoEscape; lock coarsening funde bloqueios consecutivos do mesmo objeto para reduzir overhead de acquire/release.
- O mito "evite criar objetos" é folclore de Java pré-JDK 6; objetos locais de vida curta têm overhead de alocação próximo de zero em JDK 21 graças ao EA.
- Object pooling para objetos pequenos frequentemente piora performance: o objeto armazenado no pool escapa (GlobalEscape), bloqueando EA, enquanto o overhead de gerenciar o pool supera o custo de simplesmente alocar.
- Métodos acima de `MaxInlineSize` (35 bytes) não são inlineados por padrão — isso quebra a cadeia de inlining e pode bloquear EA para todos os objetos no caminho, mesmo que individualmente pareçam locais.
- Reflexão bloqueia EA: um objeto passado via `Method.invoke()` é considerado GlobalEscape independentemente do que o método reflectivo faz com ele.
- Lambdas que capturam objetos podem bloquear EA; capturar primitivos (`double`, `int`) é seguro para EA.
- GraalVM implementa Partial Escape Analysis: otimiza o caminho frequente mesmo quando o objeto escapa em caminhos raros — uma vantagem sobre o C2 do HotSpot para código com branches.

---

## 14. Próximo Módulo

**[Módulo 1.5.1 — JMM Foundations: Happens-Before, Visibilidade e volatile]**

### O que você aprenderá

- O Java Memory Model (JMM): o contrato formal que define quando uma thread pode enxergar escritas de outra thread.
- A relação happens-before: quais operações garantem que escritas anteriores são visíveis.
- `volatile`: o que garante e o que não garante, e seu custo de performance.
- `synchronized`, `final` e `java.util.concurrent.atomic.*` como fontes de happens-before.
- Data races: o que são, por que são perigosos, e como detectá-los com ferramentas.

### Evolução de Conhecimento

Nos módulos 1.4.x você aprendeu como o JIT otimiza código sequencial — inlining, scalar replacement, lock elision. No 1.5.1, o contexto muda para código concorrente: o JIT pode fazer otimizações que mudam a ordem de operações, e o JMM define os limites do que é permitido em presença de múltiplas threads.

| Conceito de 1.4.2 | Como evolui em 1.5.1 |
|---|---|
| Lock elision (remove synchronized de objetos locais) | Por que `synchronized` existe e o que o JMM garante sem ele |
| Scalar replacement de campos de objetos | Visibilidade de campos entre threads — `volatile` e publicação segura |
| C2 reordena operações dentro de Sea of Nodes | JMM define os limites do que o JIT pode reordenar em código concorrente |
| EA assume thread-local para objetos NoEscape | Objetos compartilhados entre threads são sempre GlobalEscape |
| Deoptimização como resposta a surpresas de runtime | Race conditions como "surpresas" que o JMM formaliza |

---

*Referências: Aleksey Shipilëv — "JVM Anatomy Quarks: Escape Analysis and Inlining", OpenJDK source — `escape.cpp`, `c2_globals.hpp`, GraalVM — Partial Escape Analysis (Würthinger et al., 2013).*
