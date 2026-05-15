# Módulo 3.4.3 — Escape Analysis Profundo: Scalar Replacement e Stack Allocation

## 1. Motivação

Em Java, toda alocação de objeto vai para o heap — a premissa que a maioria dos livros ensina. Mas o JIT C2 pode alocar objetos na stack ou eliminá-los completamente via **escape analysis** e **scalar replacement**.

Se o JIT provar que um objeto nunca "escapa" do método que o criou (não é passado para outros métodos, não é armazenado em campos, não é retornado), o objeto pode ser:
1. **Alocado na stack** (liberado automaticamente ao retorno) — sem GC pressure
2. **Escalar replacido** (substituído por variáveis locais individuais) — sem alocação!
3. **Eliminado completamente** (se não usado)

Este módulo ensina a escrever código que o JIT consegue otimizar via escape analysis — e a diagnosticar quando ele não consegue.

---

## 2. Modelo Mental

```
ESCAPE ANALYSIS: análise que determina o escopo de vida de um objeto

Tipos de escape:
  1. NoEscape:    objeto não escapa do método → scalar replace
  2. ArgEscape:   passado como argumento, mas o callee não armazena
  3. GlobalEscape: armazenado em campo estático, heap, retornado → heap

Exemplo visual:

  // Objeto NO_ESCAPE → scalar replacement
  public int compute(int x, int y) {
      Point p = new Point(x, y);     // p não escapa!
      return p.x + p.y;              // JIT: substitui por x + y diretamente
  }
  // Após scalar replacement: zero alocações!

  // Objeto GLOBAL_ESCAPE → heap normal
  public Point createPoint(int x, int y) {
      return new Point(x, y);        // retornado = escapa!
      // Alocado na heap
  }

Scalar Replacement transforma:
  Point p = new Point(x, y);
  result = p.x + p.y;
  
  Em:
  int p_x = x;  // "campos" viram variáveis locais
  int p_y = y;
  result = p_x + p_y;
  
  Sem alocação, sem GC, sem pressure no heap.
```

---

## 3. Mecânica Interna

### 3.1 Como o C2 Faz Escape Analysis

```
Fases do Escape Analysis no C2:

1. PARSE: constrói grafo de objetos e seus usos
   - Cada `new` cria um nó ObjectState
   - Cada store/load rastreia fluxo de dados

2. PROPAGAÇÃO: determina escape state para cada alocação
   - Começa como NoEscape
   - Propaga: se armazenado em campo → GlobalEscape
   - Se passado a método não-inlined → ArgEscape
   
3. INLINING COOPERATIVO: EA depende de inlining!
   - Se método callee é inlined, C2 vê o que ele faz com o objeto
   - Se não é inlined (muito grande, megamórfico), presume que escapa
   - MaxInlineSize, MaxRecursiveInlineLevel afetam EA

4. SCALAR REPLACEMENT:
   - Para NoEscape objects: substitui campos por variáveis locais
   - Registra mapeamento para deoptimização (deve reconstruir objeto se necessário)
   
5. ELIMINAÇÃO DE LOCKS:
   - Objeto NoEscape com synchronized: lock removido completamente
   - Lock inflation só acontece se objeto escapa
```

### 3.2 O que Impede Escape Analysis

```java
// 1. REFLEXÃO: JIT não vê acesso via reflexão
Field f = Point.class.getDeclaredField("x");
f.set(point, 42);  // point deve estar no heap

// 2. JNI: código nativo pode guardar referência
nativeMethod(point);  // point escapa para código nativo

// 3. OBJETO MUITO GRANDE:
// EA tem limite de campos que analisa
// Objetos com muitos campos podem não ser scalar-replaced

// 4. ARRAY ESCAPE:
Object[] arr = new Object[10];
arr[i] = point;  // ponto escapa para array (depende de se arr escapa)

// 5. INLINING FALHOU:
// Se o método que usa o objeto não foi inlined,
// C2 não sabe o que o callee faz → assume escape

// 6. VIRTUAL DISPATCH (megamorphic):
interface Sink { void accept(Point p); }
sink.accept(point);  // se sink tem múltiplas implementações → não inlined → escapa

// 7. SYNCHRONIZED EM OBJETO QUE ESCAPA:
// Se objeto é passado para outro thread → definitivamente escapa
```

### 3.3 Lock Elision

```java
// Consequência do EA: locks em objetos NoEscape são removidos

public int computeWithLock(int x, int y) {
    Object lock = new Object();       // lock local
    synchronized(lock) {             // eliminado pelo JIT!
        return x + y;                // lock elision → código sem synchronized
    }
}

// Isso também se aplica a StringBuffer vs StringBuilder:
// StringBuffer é synchronized, mas se local → locks eliminados
// Performance idêntica ao StringBuilder em muitos casos

// MAS: se lock vazou para outro thread → lock REAL ainda necessário
```

### 3.4 Stack Allocation (vs Scalar Replacement)

```
Scalar Replacement: campos do objeto viram variáveis locais (registradores/stack)
Stack Allocation: o OBJETO como um todo vai para a stack (sem campo a campo)

C2 implementa principalmente Scalar Replacement, não Stack Allocation
Graal tem implementação mais sofisticada de ambos

Diferença prática:
  Scalar Replacement: funciona para objetos pequenos com campos conhecidos em compile time
  Stack Allocation: permite objetos maiores na stack, mas requer análise mais complexa

JDK 21+: Project Valhalla (value types) vai além — tipos primitivos que nunca são referências
```

---

## 4. Observar

### 4.1 Verificar se EA Está Funcionando

```bash
# Opção 1: PrintAssembly — sem instruções de alocação (new)
# Se você vê 'callq allocate_instance' → alocação real
# Se você NÃO vê → EA eliminou

# Opção 2: JIT Compilation Log
-XX:+PrintCompilation
-XX:+UnlockDiagnosticVMOptions
-XX:+PrintEscapeAnalysis  # requer debug build

# Opção 3: JFR — contagem de alocações
# jdk.ObjectAllocationInNewTLAB e jdk.ObjectAllocationOutsideTLAB
# Se contagem de Point = 0 em benchmark → scalar replaced!

# Opção 4: async-profiler --alloc mode
./profiler.sh -e alloc -d 30 -f alloc.html <pid>
# Se Point não aparece no flamegraph de alocação → EA funcionou
```

### 4.2 CompileCommand para Diagnóstico

```bash
# Força print de EA para método específico (debug JDK)
-XX:CompileCommand=PrintEscapeAnalysis,*ClassName.methodName

# Força inlining de método específico (para testar EA)
-XX:CompileCommand=inline,*ClassName.helperMethod

# Desabilita EA para comparação de alocação
-XX:-DoEscapeAnalysis  # força heap allocation de tudo
```

---

## 5. Medir

### 5.1 EscapeAnalysisLab

```java
// EscapeAnalysisLab.java
// Compile: javac EscapeAnalysisLab.java
// Run com GC monitoring:
// java -verbose:gc -XX:+PrintGCDetails \
//      -Xmx256m -Xms256m EscapeAnalysisLab
// Também compare: java -XX:-DoEscapeAnalysis EscapeAnalysisLab

public class EscapeAnalysisLab {
    
    // Classe simples — candidata a scalar replacement
    static class Point {
        final int x, y;
        Point(int x, int y) { this.x = x; this.y = y; }
        int distanceSquared(Point other) {
            int dx = x - other.x, dy = y - other.y;
            return dx*dx + dy*dy;
        }
    }
    
    static volatile int sink; // prevent dead code elimination
    
    // CASO 1: Objeto não escapa → deve ser scalar replaced
    static int computeDistance(int x1, int y1, int x2, int y2) {
        Point p1 = new Point(x1, y1);  // não escapa!
        Point p2 = new Point(x2, y2);  // não escapa!
        return p1.distanceSquared(p2);  // p1.distanceSquared deve ser inlined
    }
    
    // CASO 2: Objeto escapa (retornado) → heap allocation
    static Point createPoint(int x, int y) {
        return new Point(x, y);  // escapa → heap!
    }
    
    // CASO 3: Lock elision
    static int synchronizedCompute(int x, int y) {
        Object lock = new Object();
        synchronized(lock) {  // JIT deve eliminar este lock
            return x * x + y * y;
        }
    }
    
    // CASO 4: Escape via array (array global)
    static Point[] globalArray = new Point[1000];
    static int arrayEscapeIdx = 0;
    
    static int computeAndStore(int x, int y) {
        Point p = new Point(x, y);
        globalArray[arrayEscapeIdx++ % 1000] = p;  // ESCAPA via array global!
        return p.x + p.y;
    }
    
    public static void main(String[] args) throws Exception {
        final int ITERATIONS = 100_000_000;
        
        // Caso 1: sem escape — mede ausência de GC pressure
        System.out.println("=== Caso 1: No-escape (deve ter zero GC) ===");
        long gcBefore = getTotalGCCount();
        long start = System.nanoTime();
        for (int i = 0; i < ITERATIONS; i++) {
            sink = computeDistance(i, i+1, i+2, i+3);
        }
        long elapsed = System.nanoTime() - start;
        long gcAfter = getTotalGCCount();
        System.out.printf("  Tempo: %.2f s%n", elapsed / 1e9);
        System.out.printf("  GCs: %d (esperado: 0 se EA funcionou)%n%n", gcAfter - gcBefore);
        
        // Caso 2: com escape — terá GC
        System.out.println("=== Caso 2: Escape (deve ter GC) ===");
        gcBefore = getTotalGCCount();
        start = System.nanoTime();
        for (int i = 0; i < ITERATIONS / 10; i++) {
            sink = createPoint(i, i+1).x;
        }
        elapsed = System.nanoTime() - start;
        gcAfter = getTotalGCCount();
        System.out.printf("  Tempo: %.2f s (10× menos iterações)%n", elapsed / 1e9);
        System.out.printf("  GCs: %d (esperado: > 0)%n%n", gcAfter - gcBefore);
        
        // Caso 3: lock elision
        System.out.println("=== Caso 3: Lock elision ===");
        start = System.nanoTime();
        for (int i = 0; i < ITERATIONS; i++) {
            sink = synchronizedCompute(i, i+1);
        }
        elapsed = System.nanoTime() - start;
        System.out.printf("  Tempo: %.2f s (deve ser próximo do Caso 1)%n%n", elapsed / 1e9);
    }
    
    static long getTotalGCCount() {
        return java.lang.management.ManagementFactory
            .getGarbageCollectorMXBeans().stream()
            .mapToLong(gc -> gc.getCollectionCount())
            .sum();
    }
}
```

---

## 6. Tuning

### 6.1 Maximizar EA com Código Java

```java
// DICA 1: Métodos pequenos são inlined → EA pode ver tudo
// Prefira métodos específicos a métodos genéricos gigantes

// DICA 2: Final/private ajudam inlining
final class ImmutablePoint {  // final class → JIT sabe exato tipo
    final int x, y;          // campos final → JIT confia que não mudam
    // ...
}

// DICA 3: Evite passar objetos candidatos a coleções/variáveis externas
public void process(Data data) {
    // RUIM: result pode escapar via lista externa
    Result result = new Result();
    externalList.add(result);
    
    // BOM: result fica local
    Result result = computeResult(data);
    return result.value;  // primitivo, não o objeto
}

// DICA 4: Records Java (JDK 16+) são ótimos candidatos para EA
record Point(int x, int y) {}  // imutável, final, JIT entende facilmente
```

### 6.2 Flags de EA

```bash
# Habilitar EA (padrão: ligado)
-XX:+DoEscapeAnalysis      # (padrão: true)
-XX:+EliminateLocks        # lock elision (padrão: true)
-XX:+EliminateAllocations  # scalar replacement (padrão: true)

# Ajustar limites
-XX:EliminateAllocationArraySizeLimit=64  # arrays até 64 elementos → EA
-XX:MaxBCEAEstimateSize=150              # limite de tamanho do objeto para EA

# Debug (requer debug JDK)
-XX:+PrintEscapeAnalysis
-XX:+PrintEliminateAllocations
```

---

## 7. Anti-Patterns

### 7.1 Objetos Wrapper Desnecessários em Loops Quentes

```java
// RUIM: cria Pair em cada iteração
for (int i = 0; i < n; i++) {
    Pair<Integer, Integer> minMax = findMinMax(data, i);
    process(minMax.first, minMax.second);
}
// SE findMinMax escapa o Pair (ex: armazena em campo) → GC pressure

// MELHOR: retornar primitivos ou usar array pequeno local
int[] result = new int[2]; // array local (pode ser EA'd se não escapa)
for (int i = 0; i < n; i++) {
    findMinMax(data, i, result);  // preenche result in-place
    process(result[0], result[1]);
}
```

### 7.2 Optional no Caminho Quente

```java
// Optional SEMPRE cria um objeto heap (se não for empty())
// RUIM em loop quente:
for (Data d : largeDataset) {
    Optional<Result> opt = process(d);
    if (opt.isPresent()) consume(opt.get());
}
// Optional não pode ser EA'd na maioria dos casos (retornado do método)

// MELHOR: nullable direto ou sentinel value
for (Data d : largeDataset) {
    Result result = processNullable(d);
    if (result != null) consume(result);
}
```

---

## 8. War Stories

### 8.1 StringBuffer Mais Rápido que StringBuilder (porque EA)

**Contexto:** Code review. Desenvolvedor junior substituiu `StringBuffer` por `StringBuilder` em método utilitário, esperando melhora. JMH mostrou: 0% de diferença.

**Explicação:** O método criava o StringBuffer localmente e retornava o resultado como `String`. StringBuffer é synchronized, mas como a instância não escapava para outros threads, todos os locks foram eliminados por EA. Performance idêntica ao StringBuilder.

**Lição:** EA + lock elision pode tornar código synchronized igualmente rápido ao não-synchronized, em contextos locais. Isso não significa que synchronized é grátis — apenas que EA é inteligente o suficiente para detectar desnecessidade.

### 8.2 Record Java Eliminou 40% das Alocações

**Contexto:** Processador de eventos que usava `class EventKey { String tenant; String type; long timestamp; }` como chave de mapa. Profiler mostrava EventKey como top allocator.

**Investigação:** EventKey era criado em cada evento para lookup no HashMap, depois descartado. O objeto "escapava" para o HashMap.lookup() mas não era armazenado — ArgEscape.

**Fix 1:** Memoizar: reutilizar EventKey com reset de campos. Complexidade alta.

**Fix 2:** Usar record e tentar EA:
```java
record EventKey(String tenant, String type, long timestamp) {}
```
Mudança simples → JIT conseguiu provar escape pattern melhor com record final imutável.

**Resultado:** 40% redução de alocações de EventKey, sem mudança de lógica.

---

## 9. Lab Prático

**Experimentos com EscapeAnalysisLab:**

1. **Comparar com EA desabilitado:**
   ```bash
   java EscapeAnalysisLab
   java -XX:-DoEscapeAnalysis EscapeAnalysisLab
   # Caso 1 deve ficar muito mais lento + ter GCs
   ```

2. **Medir com async-profiler:**
   ```bash
   ./profiler.sh -e alloc -d 30 -f alloc.html <pid>
   # Point deve aparecer muito menos no Caso 1 vs Caso 2
   ```

3. **PrintAssembly do Caso 1:**
   ```bash
   java -XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly \
        -XX:CompileCommand=print,*EscapeAnalysisLab.computeDistance \
        EscapeAnalysisLab
   # Não deve aparecer 'call allocate_instance' — zero alocações
   ```

4. **Adicionar um campo que escapa:**
   ```java
   // Modifique computeDistance para armazenar p1 em campo estático
   // Veja o impacto no tempo e GC count
   ```

---

## 10. Leitura Canônica

- **Aleksey Shipilev — JVM Anatomy Quarks: Escape Analysis** (shipilev.net)
- **OpenJDK source:** `src/hotspot/share/opto/escape.cpp`
- **Jong-Deok Choi et al. — Escape Analysis for Java** (OOPSLA 1999) — paper original; ver também Blanchet, "Escape Analysis for Object-Oriented Languages" (OOPSLA 1999)
- **JEP 401/402** — Project Valhalla value types (evolução de EA)
- **JVM Internals** — Nikita Salnikov-Tarnovski (blog: plumbr.io)

---

## 11. Auto-Avaliação

1. Qual a diferença entre NoEscape, ArgEscape e GlobalEscape?
2. Por que inlining é prerequisito para escape analysis efetivo?
3. O que é scalar replacement e como difere de stack allocation?
4. Por que um `Optional<T>` retornado de método geralmente não é EA-otimizado?
5. Como você verifica que EA funcionou para um objeto específico, sem acessar o assembly?

<details>
<summary>Gabarito</summary>

1. **NoEscape**: objeto não sai do método — nem armazenado em campos externos, nem retornado, nem passado a métodos não-inlined. Candidato a scalar replacement. **ArgEscape**: passado como argumento para outro método, mas o callee não armazena a referência permanentemente (ex: apenas lê campos). Pode otimizar locks, mas geralmente vai para heap. **GlobalEscape**: armazenado em campo estático, campo de objeto que escapa, ou retornado de método. Deve estar no heap.

2. Para fazer EA de um objeto que é passado a um método, o compilador precisa VER o código do método receptor. Se o método não é inlined, C2 não sabe o que ele faz com o objeto — presume que pode armazená-lo, então classifica como ArgEscape ou GlobalEscape. Com inlining, o código receptor está visível → C2 pode provar que não armazena a referência → NoEscape possível.

3. **Scalar Replacement**: o objeto é "desmontado" — cada campo vira uma variável local separada (potencialmente em registrador). O objeto como entidade unificada nunca existe na memória. É o que C2 realmente faz. **Stack Allocation**: o objeto como um todo é alocado na stack frame do método, ao invés da heap. É conceitualmente mais simples mas requer análise diferente. C2 implementa principalmente scalar replacement; stack allocation pura está mais no Graal.

4. `Optional<T>` é retornado de método (`return Optional.of(value)`) → é GlobalEscape. O JIT não pode scalar-replace um objeto que escapa do método, pois o chamador pode passar esse Optional para outros métodos. Mesmo que o chamador descarte o Optional rapidamente, o JIT analisa por método — e ao ver o retorno, assume que o objeto pode ter vida longa.

5. Via JFR com alocação profiling: `jdk.ObjectAllocationInNewTLAB`. Se o tipo específico não aparecer nas amostras durante a execução do método, EA funcionou. Alternativamente, use `async-profiler -e alloc` e filtre por tipo. Outro indicador: comparar contagem de GC com e sem `-XX:-DoEscapeAnalysis` — se EA funcionar para objetos em loop quente, terá significativamente menos GCs.

</details>
