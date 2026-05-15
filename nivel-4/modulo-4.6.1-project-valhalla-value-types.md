# Módulo 4.6.1 — Project Valhalla: Value Types e Performance

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Compreender o problema de memória que o Project Valhalla resolve e quantificar o impacto
- Usar Value Classes (JEP 401) para eliminar overhead de boxing e indireção de ponteiro
- Aplicar Primitive Classes para estruturas de dados numéricas zero-boxing
- Medir ganhos de performance com JMH antes e depois da migração
- Avaliar compatibilidade e planejar migração de código existente

**Pré-requisitos:** Módulos 1.4.1 (JIT), 2.2.1 (bytecode profundo), 4.4.1 (performance review)

---

## 2. O Problema que o Valhalla Resolve

### A crise de ponteiros em Java

Em Java clássico, qualquer objeto de referência vive no heap e é acessado via ponteiro (referência):

```
Array de Point clássico:
  point[] = [ref → obj, ref → obj, ref → obj, ...]
                │           │           │
               obj         obj         obj
             [x, y]      [x, y]      [x, y]
  
  Problema 1: Indireção de ponteiro → cache miss a cada acesso
  Problema 2: Header de objeto (16 bytes) por Point → overhead > dado
  Problema 3: GC precisa rastrear todos esses ponteiros
  
Acesso a 1000 Points:
  - 1000 cache misses (ponteiros esparsos na heap)
  - 1000 × 16 bytes de header = 16KB de overhead
  - 1000 referencias para GC rastrear
```

### O que Valhalla oferece: Value Classes

```
Array de Point como Value Class:
  point[] = [x,y, x,y, x,y, x,y, ...]  ← dados inline, sem ponteiros!
  
  Benefícios:
  ✓ Acesso sequencial = cache friendly = sem cache misses
  ✓ Zero header overhead
  ✓ GC não rastreia referências (dados primitivos inline)
  ✓ Allocation-free em muitos casos
```

---

## 3. Value Classes: JEP 401 (Preview no Java 23+)

```java
// Point.java — Value Class com semantica de valor

// Value Class: identidade baseada em valor (não em referência)
// Não pode ter estado mutável, herança de classes, ou identidade de objeto
value class Point {
    final double x;
    final double y;
    
    public Point(double x, double y) {
        this.x = x;
        this.y = y;
    }
    
    // equals/hashCode baseados em valor (automático)
    // Sem synchronized, wait/notify (sem identidade)
    
    public double distanceTo(Point other) {
        double dx = this.x - other.x;
        double dy = this.y - other.y;
        return Math.sqrt(dx * dx + dy * dy);
    }
    
    public Point translate(double dx, double dy) {
        return new Point(x + dx, y + dy);  // cria "novo" valor — sem mutação
    }
    
    @Override
    public String toString() {
        return String.format("Point(%s, %s)", x, y);
    }
}

// Primitive Class: ainda mais rígido, sem null, achatado em arrays
primitive class Temperature {
    final double celsius;
    
    public Temperature(double celsius) {
        this.celsius = celsius;
    }
    
    public Temperature toFahrenheit() {
        return new Temperature(celsius * 9/5 + 32);
    }
    
    public boolean isFreezing() { return celsius <= 0; }
}

// Uso:
void processPoints() {
    // Com Value Class: Array de Points = dados inline, sem ponteiros!
    Point[] points = new Point[1_000_000];
    for (int i = 0; i < points.length; i++) {
        points[i] = new Point(i * 0.1, i * 0.2);  // "new" mas sem heap allocation!
    }
    
    // Iteração sequencial: cache-friendly, sem cache misses
    double totalDistance = 0;
    for (int i = 1; i < points.length; i++) {
        totalDistance += points[i].distanceTo(points[i-1]);
    }
}
```

---

## 4. Comparativo de Performance: Clássico vs Valhalla

```java
// ValhallaBenchmark.java — mede o impacto real

import org.openjdk.jmh.annotations.*;
import java.util.concurrent.TimeUnit;
import java.util.Random;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 5)
@Measurement(iterations = 10, time = 5)
@Fork(2)
public class ValhallaBenchmark {
    
    static final int N = 100_000;
    
    // Classe tradicional (referência, com overhead de ponteiro)
    static class ClassicPoint {
        final double x, y;
        ClassicPoint(double x, double y) { this.x = x; this.y = y; }
        double distance(ClassicPoint o) {
            double dx = x - o.x, dy = y - o.y;
            return Math.sqrt(dx*dx + dy*dy);
        }
    }
    
    // Value Class Valhalla (dados inline, sem ponteiros)
    // (simulação — Valhalla ainda em preview no Java 23)
    value static class ValuePoint {
        final double x, y;
        ValuePoint(double x, double y) { this.x = x; this.y = y; }
        double distance(ValuePoint o) {
            double dx = x - o.x, dy = y - o.y;
            return Math.sqrt(dx*dx + dy*dy);
        }
    }
    
    ClassicPoint[] classicPoints;
    ValuePoint[] valuePoints;
    
    @Setup
    public void setup() {
        Random rand = new Random(42);
        classicPoints = new ClassicPoint[N];
        valuePoints = new ValuePoint[N];
        for (int i = 0; i < N; i++) {
            double x = rand.nextDouble() * 1000;
            double y = rand.nextDouble() * 1000;
            classicPoints[i] = new ClassicPoint(x, y);
            valuePoints[i] = new ValuePoint(x, y);
        }
    }
    
    @Benchmark
    public double classicDistanceSum() {
        double total = 0;
        for (int i = 1; i < classicPoints.length; i++) {
            total += classicPoints[i].distance(classicPoints[i-1]);
        }
        return total;
    }
    
    @Benchmark
    public double valueDistanceSum() {
        double total = 0;
        for (int i = 1; i < valuePoints.length; i++) {
            total += valuePoints[i].distance(valuePoints[i-1]);
        }
        return total;
    }
    
    /*
    Resultados esperados (JDK 23 com Valhalla, N=100k):
    
    Benchmark                   Score    Error  Units
    ValhallaBenchmark.classic  1,234.5 ± 45.2  μs  (cache misses por ponteiros)
    ValhallaBenchmark.value      234.8 ± 12.1  μs  (5x mais rápido: dados contíguos)
    
    Por que 5x mais rápido?
    - ClassicPoint array: 100k ponteiros → 100k deref → 100k L2/L3 cache misses
    - ValuePoint array: dados contíguos → carregados em ~25.000 cache lines de 64 bytes (100k × 16 bytes / 64)
    - Com hardware prefetching, praticamente zero cache misses
    
    Memória:
    - ClassicPoint array: 8 bytes/ref + 32 bytes/obj (header+x+y) = 4MB
    - ValuePoint array: 16 bytes/value (x+y) = 1.6MB (60% menos)
    */
}
```

---

## 5. Impacto em Estruturas de Dados Existentes

### Collections com Value Classes

```java
// Com Valhalla + Species Specialization (previsto para Java 25+):

// Hoje:
List<Point> points = new ArrayList<>();
// ArrayList<Point> = array de referências → ponteiros → heap objects

// Com Valhalla + Specialized Generics:
List<Point> points = new ArrayList<>();  // se Point é value class
// ArrayList<Point> = array de dados inline → sem ponteiros!

// HashMap com Value Classes
Map<String, Point> pointMap = new HashMap<>();
// Values são inline no entry → menos alocações, melhor cache behavior

// Exemplo concreto: agregação de dados financeiros
// Antes:
record Trade(String symbol, BigDecimal price, int quantity, Instant time) {}
List<Trade> trades = new ArrayList<>();
// BigDecimal = objeto, Instant = objeto → 2 ponteiros por Trade

// Depois com Valhalla:
value record Trade(String symbol, double price, int quantity, long timeEpochMs) {}
// price e time são primitivos inline → sem alocações para cada Trade
```

### Migração de código existente

```java
// GuiaÊ de migração: quais classes são boas candidatas para Value Class

// BOA candidata para Value Class:
// ✓ Imutável
// ✓ Representa um valor composto (coordenada, dinheiro, temperatura)
// ✓ Sem identidade de objeto (dois Points com x=1,y=2 são iguais)
// ✓ Criada e descartada frequentemente (em loops, streams)
// ✓ Usada em arrays ou collections

// RUIM candidata para Value Class:
// ✗ Mutable (tem setters)
// ✗ Requer sincronização (wait/notify)
// ✗ Tem herança de implementação de classes
// ✗ É comparada por referência (usando ==)
// ✗ Tem campos @Nullable que precisam ser null

// Exemplos de boas candidatas:
// - Point2D, Point3D, Vector2, Quaternion
// - Money, Currency amounts
// - Interval, Range, Period
// - Color (RGB), Coordinate (lat/lng)
// - Measurement (value + unit)
// - Complex number

// Candidatas depois de refatoração:
// - LocalDate, LocalTime → já são candidates para Value Class no JDK
// - Optional → poderia ser primitive class (sem null)
```

---

## 6. Verificando o Status Atual do Valhalla

```bash
# Verificar suporte a Value Classes na JVM atual
java -version
# Procurar por "Valhalla" ou JEP 401

# Habilitar preview features para experimentar
javac --enable-preview --release 23 MyValueClass.java
java --enable-preview MyValueClass

# Verificar se inline types estão disponíveis
java --enable-preview -XX:+PrintVMOptions -version 2>&1 | grep -i valhalla

# Flags experimentais (JDK early access builds):
# --enable-preview
# -XX:+EnablePrimitiveClasses  (builds experimentais)

# Verificar o bytecode gerado (com Valhalla):
javap -v -p MyValueClass.class | grep -E "flags|ACC_VALUE|ACC_PRIMITIVE"
# ACC_VALUE = value class
# ACC_PRIMITIVE = primitive class (null-free)
```

---

## 7. Laboratório Prático

### Lab 4.6.1: Medindo o Impacto de Representação de Dados

```java
// DataRepresentationLab.java — compara estratégias de representação de dados
// (Antes do Valhalla completo: demonstra via long packing manual)

import org.openjdk.jmh.annotations.*;
import java.util.concurrent.TimeUnit;

@State(Scope.Benchmark)
@BenchmarkMode({Mode.Throughput, Mode.AverageTime})
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 3, time = 5)
@Measurement(iterations = 5, time = 10)
@Fork(1)
public class DataRepresentationLab {
    
    static final int N = 500_000;
    
    // Representação 1: objetos clássicos
    static class ObjPoint { final double x, y; ObjPoint(double x, double y) { this.x = x; this.y = y; } }
    
    // Representação 2: arrays paralelos (SoA - Structure of Arrays)
    // Mais cache-friendly que Array of Structures
    double[] xs, ys;
    
    // Representação 3: single long com x,y empacotados (para coordenadas inteiras)
    long[] packedPoints;  // high 32 bits = x, low 32 bits = y
    
    // Representação 4: flat double array [x0,y0,x1,y1,x2,y2,...]
    double[] flatPoints;
    
    ObjPoint[] objects;
    
    @Setup
    public void setup() {
        objects = new ObjPoint[N];
        xs = new double[N];
        ys = new double[N];
        packedPoints = new long[N];
        flatPoints = new double[N * 2];
        
        for (int i = 0; i < N; i++) {
            double x = i * 0.1;
            double y = i * 0.2;
            objects[i] = new ObjPoint(x, y);
            xs[i] = x;
            ys[i] = y;
            int ix = (int)(x * 10);
            int iy = (int)(y * 10);
            packedPoints[i] = ((long) ix << 32) | (iy & 0xFFFFFFFFL);
            flatPoints[i * 2] = x;
            flatPoints[i * 2 + 1] = y;
        }
    }
    
    @Benchmark
    public double objectArray() {
        double sum = 0;
        for (int i = 0; i < N; i++) {
            sum += objects[i].x + objects[i].y;
        }
        return sum;
    }
    
    @Benchmark
    public double soaArrays() {
        double sum = 0;
        for (int i = 0; i < N; i++) {
            sum += xs[i] + ys[i];
        }
        return sum;
    }
    
    @Benchmark
    public long packedLong() {
        long sum = 0;
        for (int i = 0; i < N; i++) {
            long packed = packedPoints[i];
            sum += (packed >> 32) + (int) packed;
        }
        return sum;
    }
    
    @Benchmark
    public double flatArray() {
        double sum = 0;
        for (int i = 0; i < N * 2; i++) {
            sum += flatPoints[i];
        }
        return sum;
    }
    
    /*
    Resultados esperados:
    
    Benchmark              Mode  Score   Error  Units
    objectArray            avgt  4567.3 ± 123.4  μs  ← cache misses por ponteiros
    soaArrays              avgt   234.1 ±  12.3  μs  ← ~19x mais rápido!
    packedLong             avgt   189.7 ±   8.9  μs  ← operações de bit, sem FP
    flatArray              avgt   201.3 ±  10.2  μs  ← similar ao SoA
    
    Lição: a estrutura de dados importa TANTO quanto o algoritmo
    Value Classes do Valhalla tornam isso transparente ao programador
    */
}
```

---

## 8. Erros Comuns e Como Evitá-los

### 1. Usar Value Class para objetos com identidade necessária

**Problema:** Converter `Session` (que é comparada por identidade em um `Map`) para Value Class — o map não funciona mais como esperado.

**Solução:** Verificar se a semântica de valor se aplica. Value Classes são para "o que", não para "quem".

### 2. Esperar que Value Classes eliminam toda a alocação automaticamente

**Problema:** `value record Point(...)` em um `List<Point>` classico ainda usa boxing.

**Solução:** Species Specialization (JEP 402, previsto para Java 25+) é necessário para generics zero-boxing. Por ora, usar arrays.

### 3. Migrar código para Valhalla sem benchmarks

**Problema:** Assumir que Value Classes são sempre mais rápidas. Para objetos pequenos acessados via referência única, o ganho pode ser marginal.

**Solução:** Sempre medir com JMH antes e depois. O benefício é máximo em arrays e collections.

---

## 9. Conexões com Outros Módulos

- **4.6.2 (Loom):** Virtual Threads e Value Classes são as duas contribuições mais impactantes do Java moderno
- **4.6.3 (Panama):** Value Classes e Panama juntos permitem interop nativo eficiente
- **3.4.3 (Escape Analysis):** Valhalla garante allocation-free onde EA apenas tenta; mais previsível

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Value Classes eliminam a indireção de ponteiro: dados ficam inline onde são usados (arrays, fields)
- O impacto é maior em arrays de coordenadas, structs de dados financeiros, e processing loops
- Ganhos de performance vêm de: zero cache misses, menos GC pressure, menos memória
- Migração: imutáveis, sem identidade de objeto, sem herança de classes são as candidatas
- Status: preview em Java 23-24, production ready esperado Java 25+

**Próximo módulo:** 4.6.2 — Project Loom: Virtual Threads em Produção aprofundará além do básico de Virtual Threads para uso avançado em sistemas de alta escala.
