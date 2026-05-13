# Módulo 3.4.2 — SIMD e Vector API (JEP 338/JEP 426)

## 1. Motivação

CPUs modernas executam múltiplos dados com uma única instrução — SIMD (Single Instruction, Multiple Data). Um registro AVX2 tem 256 bits: pode somar 8 inteiros de 32 bits em paralelo, ou 4 doubles de 64 bits, com o mesmo custo de uma única operação scalar.

O JIT C2 faz auto-vectorization para alguns loops simples. Mas para controle preciso — arrays não-alinhados, tipos específicos, operações complexas — você precisa da **Vector API** (JEP 338, incubating JDK 16+; JEP 426, JDK 19+).

Casos de uso: processamento de imagens, ML inference, codecs de áudio/vídeo, criptografia, análise de séries temporais — qualquer coisa que opera em grandes arrays de números.

---

## 2. Modelo Mental

```
SCALAR:                  SIMD (AVX2, 256 bits):
a[0] + b[0] = c[0]      [a0,a1,a2,a3,a4,a5,a6,a7]
a[1] + b[1] = c[1]    +  [b0,b1,b2,b3,b4,b5,b6,b7]
a[2] + b[2] = c[2]    =  [c0,c1,c2,c3,c4,c5,c6,c7]
...×8 operações          ← UMA instrução vpaddd

Speedup teórico: 8× (ints), 4× (longs/doubles), 16× (shorts), 32× (bytes)
Speedup real: 4-6× (overhead de memória, setup, tail handling)

Vector API Java (JEP 338):
  VectorSpecies<Float> SPECIES = FloatVector.SPECIES_256; // AVX2 = 8 floats
  
  FloatVector va = FloatVector.fromArray(SPECIES, a, i);
  FloatVector vb = FloatVector.fromArray(SPECIES, b, i);
  FloatVector vc = va.add(vb);
  vc.intoArray(c, i);
  // JIT compila para: vmovups + vaddps + vmovups (3 instruções AVX)
```

---

## 3. Mecânica Interna

### 3.1 Como a Vector API se Mapeia para Hardware

```
Species = combinação de tipo + tamanho de vetor
  FloatVector.SPECIES_256  → 256-bit, float → 8 floats por vetor
  IntVector.SPECIES_128    → 128-bit, int   → 4 ints por vetor
  ByteVector.SPECIES_512   → 512-bit, byte  → 64 bytes por vetor (AVX-512)

SPECIES_PREFERRED = melhor para o hardware corrente
  CPU com AVX2 e sem AVX-512 → 256 bits
  CPU com AVX-512 → 512 bits
  
Hierarquia de suporte:
  SSE2:    128 bits → SPECIES_128 (4 floats, 2 doubles, 4 ints)
  AVX:     256 bits → SPECIES_256 (8 floats, 4 doubles, 8 ints)
  AVX2:    256 bits + integer SIMD → SPECIES_256 eficiente para ints
  AVX-512: 512 bits → SPECIES_512 (16 floats, 8 doubles, 16 ints)
  
Fallback: se SIMD não disponível → Vector API executa em scalar
          mesmo código, throughput diferente
```

### 3.2 Operações Fundamentais da Vector API

```java
// Módulo: jdk.incubator.vector (JDK 16-19)
//         java.lang.foreign + Vector estável (JDK 21+, ainda "preview" em alguns builds)

import jdk.incubator.vector.*;

// ESPÉCIE: define tipo + largura do vetor
static final VectorSpecies<Float> FSPECIES = FloatVector.SPECIES_PREFERRED;
static final VectorSpecies<Integer> ISPECIES = IntVector.SPECIES_PREFERRED;

// CARREGAMENTO
FloatVector v = FloatVector.fromArray(FSPECIES, array, offset);
FloatVector vMasked = FloatVector.fromArray(FSPECIES, array, offset, mask, 0);

// OPERAÇÕES ARITMÉTICAS
FloatVector sum = va.add(vb);         // va + vb (elemento a elemento)
FloatVector diff = va.sub(vb);        // va - vb
FloatVector prod = va.mul(vb);        // va * vb
FloatVector quot = va.div(vb);        // va / vb
FloatVector fma = va.fma(vb, vc);     // va * vb + vc (fused multiply-add)

// REDUÇÕES (vetor → escalar)
float total = v.reduceLanes(VectorOperators.ADD);  // soma todos os lanes
float maxVal = v.reduceLanes(VectorOperators.MAX);

// COMPARAÇÕES (retorna máscara)
VectorMask<Float> mask = va.compare(VectorOperators.GT, vb);  // va > vb
FloatVector blended = va.blend(vb, mask);  // va onde mask=false, vb onde mask=true

// ARMAZENAMENTO
v.intoArray(result, offset);
v.intoArray(result, offset, mask, 0);  // apenas lanes onde mask=true

// BROADCAST (constante → vetor)
FloatVector zeros = FloatVector.zero(FSPECIES);
FloatVector ones = FloatVector.broadcast(FSPECIES, 1.0f);

// SHUFFLE / PERMUTATION
var shuffle = VectorShuffle.fromValues(FSPECIES, 3, 2, 1, 0, 7, 6, 5, 4);
FloatVector reversed = v.rearrange(shuffle);
```

### 3.3 Padrão de Loop com Tail Handling

```java
// Padrão correto para processar arrays com Vector API
// Lida com arrays que não são múltiplos do tamanho do vetor

static void addArraysVector(float[] a, float[] b, float[] c) {
    int length = a.length;
    int upperBound = FSPECIES.loopBound(length); // maior múltiplo de LANES <= length
    int i = 0;
    
    // Loop principal: processa LANES elementos por iteração
    for (; i < upperBound; i += FSPECIES.length()) {
        FloatVector va = FloatVector.fromArray(FSPECIES, a, i);
        FloatVector vb = FloatVector.fromArray(FSPECIES, b, i);
        va.add(vb).intoArray(c, i);
    }
    
    // Tail: processa elementos restantes (0 a LANES-1 elementos)
    // Opção 1: scalar loop
    for (; i < length; i++) {
        c[i] = a[i] + b[i];
    }
    
    // Opção 2: masked vector (uma iteração extra com máscara)
    // VectorMask<Float> tailMask = FSPECIES.indexInRange(i, length);
    // FloatVector va = FloatVector.fromArray(FSPECIES, a, i, tailMask, 0);
    // ...
}
```

---

## 4. Observar

### 4.1 Verificar Vetorização com PrintAssembly

```bash
# Confirmar que Vector API gerou instruções SIMD
java --add-modules jdk.incubator.vector \
     -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintAssembly \
     -XX:CompileCommand=print,*VectorLab.addVector \
     VectorLab

# Procure no output:
# vmovups ymm0, [rsi+...]   ; carrega 8 floats (AVX)
# vaddps  ymm0, ymm0, ymm1  ; soma 8 floats
# vmovups [rdi+...], ymm0   ; armazena 8 floats
```

### 4.2 JMH para Medir Speedup Real

```java
@BenchmarkMode(Mode.Throughput)
@State(Scope.Thread)
public class VectorBenchmark {
    
    @Param({"1024", "65536", "1048576"})
    int size;
    
    float[] a, b, c;
    
    @Setup
    public void setup() {
        a = new float[size]; b = new float[size]; c = new float[size];
        Random r = new Random(42);
        for (int i = 0; i < size; i++) { a[i] = r.nextFloat(); b[i] = r.nextFloat(); }
    }
    
    @Benchmark
    public void scalarAdd() {
        for (int i = 0; i < size; i++) c[i] = a[i] + b[i];
    }
    
    @Benchmark
    public void vectorAdd() {
        addArraysVector(a, b, c); // usando Vector API
    }
}
```

---

## 5. Medir

### 5.1 Casos de Uso com Speedup Mensurável

```java
// VectorAPILab.java
// Compile: javac --add-modules jdk.incubator.vector VectorAPILab.java
// Run: java --add-modules jdk.incubator.vector VectorAPILab

import jdk.incubator.vector.*;
import java.util.Random;

public class VectorAPILab {
    
    static final VectorSpecies<Float> FSPECIES = FloatVector.SPECIES_PREFERRED;
    static final VectorSpecies<Integer> ISPECIES = IntVector.SPECIES_PREFERRED;
    
    // Caso 1: Produto escalar (dot product)
    static float dotProductScalar(float[] a, float[] b) {
        float sum = 0;
        for (int i = 0; i < a.length; i++) sum += a[i] * b[i];
        return sum;
    }
    
    static float dotProductVector(float[] a, float[] b) {
        int bound = FSPECIES.loopBound(a.length);
        FloatVector accumulator = FloatVector.zero(FSPECIES);
        
        int i = 0;
        for (; i < bound; i += FSPECIES.length()) {
            FloatVector va = FloatVector.fromArray(FSPECIES, a, i);
            FloatVector vb = FloatVector.fromArray(FSPECIES, b, i);
            accumulator = va.fma(vb, accumulator);  // FMA: acc += a*b
        }
        
        float sum = accumulator.reduceLanes(VectorOperators.ADD);
        for (; i < a.length; i++) sum += a[i] * b[i];  // tail
        return sum;
    }
    
    // Caso 2: Normalização de array (subtract mean, divide by std)
    static void normalizeScalar(float[] data, float mean, float std) {
        for (int i = 0; i < data.length; i++) {
            data[i] = (data[i] - mean) / std;
        }
    }
    
    static void normalizeVector(float[] data, float mean, float std) {
        FloatVector vmean = FloatVector.broadcast(FSPECIES, mean);
        FloatVector vstd = FloatVector.broadcast(FSPECIES, std);
        int bound = FSPECIES.loopBound(data.length);
        
        int i = 0;
        for (; i < bound; i += FSPECIES.length()) {
            FloatVector v = FloatVector.fromArray(FSPECIES, data, i);
            v.sub(vmean).div(vstd).intoArray(data, i);
        }
        for (; i < data.length; i++) data[i] = (data[i] - mean) / std;
    }
    
    // Caso 3: Contagem condicional (count elements > threshold)
    static int countAboveScalar(float[] data, float threshold) {
        int count = 0;
        for (float v : data) if (v > threshold) count++;
        return count;
    }
    
    static int countAboveVector(float[] data, float threshold) {
        FloatVector vthreshold = FloatVector.broadcast(FSPECIES, threshold);
        int bound = FSPECIES.loopBound(data.length);
        int count = 0;
        
        int i = 0;
        for (; i < bound; i += FSPECIES.length()) {
            FloatVector v = FloatVector.fromArray(FSPECIES, data, i);
            count += v.compare(VectorOperators.GT, vthreshold).trueCount();
        }
        for (; i < data.length; i++) if (data[i] > threshold) count++;
        return count;
    }
    
    static long benchmark(Runnable op, int iterations) {
        // warm-up
        for (int i = 0; i < 100; i++) op.run();
        
        long start = System.nanoTime();
        for (int i = 0; i < iterations; i++) op.run();
        return (System.nanoTime() - start) / iterations;
    }
    
    public static void main(String[] args) {
        System.out.printf("Vector species: %s (%d lanes)%n%n", 
            FSPECIES, FSPECIES.length());
        
        int N = 1_000_000;
        float[] a = new float[N], b = new float[N], data = new float[N];
        Random rng = new Random(42);
        for (int i = 0; i < N; i++) {
            a[i] = rng.nextFloat(); b[i] = rng.nextFloat();
            data[i] = rng.nextFloat() * 100;
        }
        
        // Dot product
        float[] dataCopy = data.clone();
        long scalarNs = benchmark(() -> dotProductScalar(a, b), 1000);
        long vectorNs = benchmark(() -> dotProductVector(a, b), 1000);
        System.out.printf("Dot Product (N=%,d):%n", N);
        System.out.printf("  Scalar: %,d ns/op%n", scalarNs);
        System.out.printf("  Vector: %,d ns/op%n", vectorNs);
        System.out.printf("  Speedup: %.2f×%n%n", (double) scalarNs / vectorNs);
        
        // Count above
        long scalarCnt = benchmark(() -> countAboveScalar(data, 50f), 1000);
        long vectorCnt = benchmark(() -> countAboveVector(data, 50f), 1000);
        System.out.printf("Count Above 50 (N=%,d):%n", N);
        System.out.printf("  Scalar: %,d ns/op%n", scalarCnt);
        System.out.printf("  Vector: %,d ns/op%n", vectorCnt);
        System.out.printf("  Speedup: %.2f×%n", (double) scalarCnt / vectorCnt);
    }
}
```

---

## 6. Tuning

### 6.1 Escolha do Species

```java
// SPECIES_PREFERRED: melhor para o hardware atual (recomendado)
VectorSpecies<Float> species = FloatVector.SPECIES_PREFERRED;

// SPECIES_FIXED: portabilidade garantida, pode ser subótimo
VectorSpecies<Float> species128 = FloatVector.SPECIES_128; // SSE2, 4 floats
VectorSpecies<Float> species256 = FloatVector.SPECIES_256; // AVX2, 8 floats
VectorSpecies<Float> species512 = FloatVector.SPECIES_512; // AVX-512, 16 floats

// Para código que deve funcionar em qualquer CPU:
// SPECIES_PREFERRED garante fallback scalar se SIMD não disponível
```

### 6.2 FMA (Fused Multiply-Add)

```java
// FMA = multiply + add em UMA instrução (vfmadd231ps)
// Mais preciso que a*b + c separado (sem arredondamento intermediário)
// ~2× throughput vs mul + add separados

// RUIM: duas instruções
FloatVector result = va.mul(vb).add(vc);

// BOM: uma instrução FMA
FloatVector result = va.fma(vb, vc);  // va * vb + vc
```

### 6.3 Alinhamento de Dados

```java
// Dados alinhados a 32 bytes (AVX2) → load mais eficiente
// Em Java: não controlamos alinhamento de array, mas JVM garante
// alinhamento de objeto na heap → arrays geralmente bem alinhados

// Para off-heap (MemorySegment), use alinhamento explícito:
MemoryLayout layout = MemoryLayout.sequenceLayout(
    count, ValueLayout.JAVA_FLOAT.withByteAlignment(32) // 32-byte aligned
);
```

---

## 7. Anti-Patterns

### 7.1 Usar Vector API para Arrays Pequenos

```java
// Vector API tem overhead de setup
// Para arrays < LANES elementos, scalar é mais rápido
int lanes = FSPECIES.length(); // 8 para AVX2

// RUIM: vetor para 4 elementos quando LANES=8
float[] tiny = new float[4]; // menor que LANES!
// Toda iteração é "tail" — overhead sem benefício

// CERTO: Vector API compensa para N >> LANES
// Regra prática: N > 64 elementos para custo valer a pena
```

### 7.2 Operações que Dependem de Estado Entre Iterações

```java
// Vector API NÃO ajuda quando cada iteração depende da anterior
// RUIM para vetorização (dependência sequencial):
float running = 0;
for (int i = 0; i < n; i++) {
    running = running * decay + data[i];  // depende de running anterior
}

// Pode reestruturar como prefix sum, mas complexidade aumenta muito
// Avalie se o speedup vale a complexidade
```

---

## 8. War Stories

### 8.1 Inferência de ML 4× Mais Rápida

**Contexto:** Sistema de scoring de crédito em Java. Modelo linear com 500 features × 10.000 clientes por lote. Throughput era 2.000 clientes/s — target era 8.000/s.

**Implementação com Vector API:**
```java
// Dot product de feature vector × weight vector
// Com FMA: ~4× speedup em CPU com AVX2
float score = dotProductVector(features, weights);
```

**Resultado medido:**
- Scalar: 450ms por lote de 10.000 clientes
- Vector API (AVX2): 112ms por lote
- Speedup: 4.0×
- Novo throughput: 8.900 clientes/s ✓

**Lição:** FMA + AVX2 para dot product dá exatamente o speedup teórico (8 lanes / 2 para FMA overhead) em vetores grandes.

---

## 9. Lab Prático

**Exercícios após rodar `VectorAPILab`:**

1. Verifique o species em sua máquina — é 256 bits (AVX2) ou 512 bits (AVX-512)?
2. Meça o speedup do dot product — está próximo de `LANES/2`?
3. Adicione um caso de normalização e compare scalar vs vetor
4. Use `-XX:+PrintAssembly` para confirmar geração de instruções `vfmadd231ps`
5. Teste com arrays de 100 vs 1.000.000 elementos — onde o crossover acontece?

---

## 10. Leitura Canônica

- **JEP 338** — Vector API (Incubator), JDK 16
- **JEP 426** — Vector API (Fifth Incubator), JDK 19
- **Sandhya Viswanathan (Intel)** — "Explicit SIMD in Java with the Vector API" (talks.jvm.dev)
- **Paul Sandoz — Vector API internals** (JVM Language Summit talks)
- **Intel Intrinsics Guide** — referência para instruções AVX/AVX2/AVX-512

---

## 11. Auto-Avaliação

1. Qual a diferença entre `SPECIES_256` e `SPECIES_PREFERRED` em termos de portabilidade?
2. Por que FMA (`va.fma(vb, vc)`) é preferível a `va.mul(vb).add(vc)`?
3. O que é "tail handling" e por que é necessário?
4. Para quais tamanhos de array o Vector API traz benefício mensurável?
5. Como você verifica que o JIT gerou instruções AVX2 para código com Vector API?

<details>
<summary>Gabarito</summary>

1. `SPECIES_256` sempre usa 256 bits, independente da CPU. Em CPUs com AVX-512, deixa 256 bits inutilizados. Em CPUs sem AVX2, pode causar fallback scalar ineficiente. `SPECIES_PREFERRED` seleciona automaticamente o melhor tamanho para a CPU em execução — AVX-512 em CPUs modernas, SSE2 em mais antigas. Para bibliotecas portáveis, `SPECIES_PREFERRED` é a escolha certa.

2. FMA compila para uma única instrução `vfmadd231ps` (no AVX2/AVX-512) que executa multiplicação e adição sem arredondamento intermediário. É mais preciso numericamente (um único arredondamento em vez de dois) e ~2× mais throughput por instrução que duas instruções separadas (`vmulps` + `vaddps`).

3. Arrays de tamanho N nem sempre são múltiplos do número de lanes (LANES = 8 para float com AVX2). O "tail" são os últimos `N % LANES` elementos que não preenchem um vetor inteiro. Tail handling processa esses elementos separadamente (com loop scalar ou com máscara), garantindo correção para qualquer tamanho de array.

4. Regra prática: N > 64 elementos para arrays de float/int (8 lanes × 8 iterações de warm-up). Para operações mais pesadas (como FMA com multiplos vetores), o crossover é menor. Arrays < 16 elementos raramente se beneficiam do overhead de setup do Vector API.

5. Use `-XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly -XX:CompileCommand=print,*MyClass.myMethod` e procure no output por instruções com prefixo `v` e registradores `ymm` (AVX2, 256 bits) ou `zmm` (AVX-512, 512 bits): `vmovups`, `vaddps`, `vfmadd231ps`. A presença de `ymm0`-`ymm15` confirma AVX2.

</details>
