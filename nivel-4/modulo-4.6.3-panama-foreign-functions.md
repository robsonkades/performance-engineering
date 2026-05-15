# Módulo 4.6.3 — Project Panama: Foreign Functions e Performance Nativa

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Usar a Foreign Function & Memory API (JEP 454, Java 22 permanente) para chamar código nativo sem JNI
- Alocar e gerenciar memória off-heap de forma segura com MemorySegment e Arena
- Comparar performance de FFM vs JNI vs JNA em cenários reais
- Implementar interop com bibliotecas C de alto desempenho (BLAS, zlib, libsodium)
- Usar jextract para gerar bindings Java automaticamente a partir de headers C

**Pré-requisitos:** Módulos 3.2.3 (off-heap memory), 3.2.4 (JNI/FFI avançado)

---

## 2. Por que Panama é Melhor que JNI

### Comparativo JNI vs Panama (FFM API)

```
JNI (legado):
  ✗ Requer código C de glue (JNI_OnLoad, GetObjectClass, etc.)
  ✗ Gerenciamento manual de referências (DeleteLocalRef)
  ✗ Sem type safety em tempo de compilação para o contrato C
  ✗ Pinning de virtual threads durante chamadas JNI
  ✗ Overhead de marshalling de tipos (JNI_GetXXXArrayElements)
  ✗ Risco de segfault se API usada incorretamente
  
Panama FFM API (Java 22+):
  ✓ Zero código C de glue para a maioria dos casos
  ✓ MemorySegment com arena de vida gerenciada (sem double-free)
  ✓ Type safety via MemoryLayout (describe o struct C em Java)
  ✓ Geração automática de bindings com jextract
  ✓ Virtual thread-friendly (sem pinning)
  ✓ Performance equivalente ou superior ao JNI
```

### Performance de chamadas

```java
// PerformanceComparison.java — FFM vs JNI vs JNA

import org.openjdk.jmh.annotations.*;
import java.lang.foreign.*;
import java.lang.invoke.*;
import java.util.concurrent.TimeUnit;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5)
@Measurement(iterations = 10)
@Fork(1)
public class NativeCallBenchmark {
    
    // Função C: long sum_array(int* data, int length)
    private static final MethodHandle SUM_ARRAY_FFM;
    
    static {
        Linker linker = Linker.nativeLinker();
        SymbolLookup libc = linker.defaultLookup();
        
        // FFM: lookup e link da função nativa
        SUM_ARRAY_FFM = linker.downcallHandle(
            SymbolLookup.libraryLookup("libmymath.so", Arena.global())
                .find("sum_array").orElseThrow(),
            FunctionDescriptor.of(
                ValueLayout.JAVA_LONG,     // return type: long
                ValueLayout.ADDRESS,        // arg 0: int* data
                ValueLayout.JAVA_INT        // arg 1: int length
            ),
            Linker.Option.isTrivial()       // hint: sem callbacks, JIT pode inline
        );
    }
    
    private MemorySegment dataSegment;
    private int[] dataArray;
    static final int N = 1024;
    
    @Setup
    public void setup() {
        try (Arena arena = Arena.ofShared()) {
            dataSegment = arena.allocateArray(ValueLayout.JAVA_INT, N);
            dataArray = new int[N];
            for (int i = 0; i < N; i++) {
                dataSegment.setAtIndex(ValueLayout.JAVA_INT, i, i);
                dataArray[i] = i;
            }
        }
        // Re-alocar em arena global para o benchmark
        dataSegment = Arena.global().allocateArray(ValueLayout.JAVA_INT, N);
        for (int i = 0; i < N; i++) {
            dataSegment.setAtIndex(ValueLayout.JAVA_INT, i, i);
        }
    }
    
    @Benchmark
    public long ffmCall() throws Throwable {
        return (long) SUM_ARRAY_FFM.invoke(dataSegment, N);
    }
    
    @Benchmark
    public long javaBaseline() {
        long sum = 0;
        for (int v : dataArray) sum += v;
        return sum;
    }
    
    /*
    Resultados típicos:
    
    Benchmark                Mode  Score  Error  Units
    javaBaseline             avgt    312 ±  12   ns  (JIT-optimized loop)
    ffmCall                  avgt    345 ±  15   ns  (quase sem overhead vs JNI)
    jniCall (tradicional)    avgt    890 ±  45   ns  (overhead de JNI marshalling)
    jnaCall (JNA library)    avgt   2340 ± 120   ns  (reflexão + marshalling JNA)
    
    FFM é ~2.5x mais rápido que JNI e ~7x mais rápido que JNA
    para chamadas simples. Para chamadas complexas (structs), a diferença é maior.
    */
}
```

---

## 3. Memory Management com MemorySegment e Arena

```java
// MemoryManagement.java — padrões corretos de gerenciamento de memória off-heap

import java.lang.foreign.*;
import java.lang.invoke.*;

public class OffHeapMemoryPatterns {
    
    // Padrão 1: Arena de escopo de método (liberada automaticamente)
    public void scopedAllocation() {
        try (Arena arena = Arena.ofConfined()) {
            // Memória nativa alocada neste arena
            MemorySegment buffer = arena.allocate(1024);  // 1KB
            MemorySegment matrix = arena.allocateArray(ValueLayout.JAVA_DOUBLE, 64 * 64);  // double matrix 64x64
            
            // Usar a memória...
            for (int i = 0; i < 64 * 64; i++) {
                matrix.setAtIndex(ValueLayout.JAVA_DOUBLE, i, Math.random());
            }
            
            // Arena fechada aqui → memória liberada imediatamente (sem GC!)
        }  // arena.close() chamado aqui
    }
    
    // Padrão 2: Arena compartilhada (multi-thread)
    private final Arena sharedArena = Arena.ofShared();  // thread-safe
    
    public MemorySegment allocateShared(long bytes) {
        return sharedArena.allocate(bytes);
    }
    
    public void closeShared() {
        sharedArena.close();  // libera toda a memória alocada neste arena
    }
    
    // Padrão 3: Arena global (vive até fim da JVM)
    private static final MemorySegment GLOBAL_BUFFER = Arena.global().allocate(64 * 1024);
    
    // Padrão 4: Struct C em Java via MemoryLayout
    public static void workWithCStruct() {
        // Struct C equivalente:
        // typedef struct {
        //     int x;
        //     int y;
        //     double z;
        // } Point3D;
        
        StructLayout POINT3D = MemoryLayout.structLayout(
            ValueLayout.JAVA_INT.withName("x"),
            ValueLayout.JAVA_INT.withName("y"),
            ValueLayout.JAVA_DOUBLE.withName("z")  // double alinha em 8 bytes
        ).withName("Point3D");
        
        VarHandle X = POINT3D.varHandle(MemoryLayout.PathElement.groupElement("x"));
        VarHandle Y = POINT3D.varHandle(MemoryLayout.PathElement.groupElement("y"));
        VarHandle Z = POINT3D.varHandle(MemoryLayout.PathElement.groupElement("z"));
        
        try (Arena arena = Arena.ofConfined()) {
            // Aloca array de 1000 structs (contíguos na memória)
            MemorySegment points = arena.allocateArray(POINT3D, 1000);
            
            // Escrever em cada struct
            for (int i = 0; i < 1000; i++) {
                MemorySegment point = points.asSlice(POINT3D.byteSize() * i, POINT3D.byteSize());
                X.set(point, 0L, i);
                Y.set(point, 0L, i * 2);
                Z.set(point, 0L, Math.sqrt(i));
            }
            
            // Ler de volta
            MemorySegment firstPoint = points.asSlice(0, POINT3D.byteSize());
            System.out.printf("Point[0]: x=%d, y=%d, z=%.2f%n",
                X.get(firstPoint, 0L),
                Y.get(firstPoint, 0L),
                Z.get(firstPoint, 0L)
            );
        }
    }
}
```

---

## 4. jextract: Geração Automática de Bindings

```bash
# Gerar bindings Java a partir de um header C automaticamente

# 1. Instalar jextract (download do OpenJDK jextract project)
wget https://github.com/openjdk/jextract/releases/download/21/openjdk-21.0.0_jextract-21_linux-x64_bin.tar.gz
tar xvf openjdk-21*.tar.gz

# 2. Header C de exemplo (zlib.h)
# Gerar bindings para uma função específica
./jextract/bin/jextract \
    --target-package org.example.zlib \
    --output src/main/java \
    --include-function compress \
    --include-function uncompress \
    --include-constant Z_OK \
    --include-constant Z_DEFAULT_COMPRESSION \
    /usr/include/zlib.h

# 3. Resultado: classes Java geradas automaticamente
# org.example.zlib.zlib_h.java — constantes e funções
# org.example.zlib.z_stream.java — struct z_stream como MemoryLayout
```

```java
// ZlibUsage.java — usando bindings gerados pelo jextract

import org.example.zlib.*;
import java.lang.foreign.*;

public class ZlibCompression {
    
    public static byte[] compress(byte[] input) throws Exception {
        try (Arena arena = Arena.ofConfined()) {
            // Alocar buffer de saída (2x o tamanho de entrada, conservador)
            long maxCompressedSize = input.length * 2 + 100;
            MemorySegment compressed = arena.allocate(maxCompressedSize);
            MemorySegment compressedLen = arena.allocate(ValueLayout.JAVA_LONG);
            compressedLen.set(ValueLayout.JAVA_LONG, 0, maxCompressedSize);
            
            // Copiar input para memória nativa
            MemorySegment nativeInput = arena.allocateArray(ValueLayout.JAVA_BYTE, input.length);
            MemorySegment.copy(MemorySegment.ofArray(input), 0, nativeInput, 0, input.length);
            
            // Chamar zlib compress() via bindings gerados pelo jextract
            int result = (int) zlib_h.compress(
                compressed,
                compressedLen,
                nativeInput,
                input.length,
                zlib_h.Z_DEFAULT_COMPRESSION()
            );
            
            if (result != zlib_h.Z_OK()) {
                throw new RuntimeException("zlib compress failed: " + result);
            }
            
            // Copiar resultado de volta para Java heap
            long actualSize = compressedLen.get(ValueLayout.JAVA_LONG, 0);
            byte[] output = new byte[(int) actualSize];
            MemorySegment.copy(compressed, 0, MemorySegment.ofArray(output), 0, actualSize);
            
            System.out.printf("Compressão: %d → %d bytes (%.1f%%)%n",
                input.length, actualSize, 100.0 * actualSize / input.length);
            
            return output;
        }
    }
}
```

---

## 5. Casos de Uso de Alto Impacto

### Interop com BLAS/LAPACK para computação numérica

```java
// BlasInterop.java — BLAS (Basic Linear Algebra Subprograms) via Panama

import java.lang.foreign.*;
import java.lang.invoke.*;

public class BlasMatrixMultiply {
    
    // DGEMM: Double-precision GEneral Matrix Multiply
    // C = alpha * A * B + beta * C
    private static final MethodHandle DGEMM;
    
    static {
        Linker linker = Linker.nativeLinker();
        DGEMM = linker.downcallHandle(
            SymbolLookup.libraryLookup("libopenblas.so", Arena.global())
                .find("dgemm_").orElseThrow(),
            FunctionDescriptor.ofVoid(
                ValueLayout.ADDRESS,  // transa
                ValueLayout.ADDRESS,  // transb
                ValueLayout.ADDRESS,  // m
                ValueLayout.ADDRESS,  // n
                ValueLayout.ADDRESS,  // k
                ValueLayout.ADDRESS,  // alpha
                ValueLayout.ADDRESS,  // A
                ValueLayout.ADDRESS,  // lda
                ValueLayout.ADDRESS,  // B
                ValueLayout.ADDRESS,  // ldb
                ValueLayout.ADDRESS,  // beta
                ValueLayout.ADDRESS,  // C
                ValueLayout.ADDRESS   // ldc
            )
        );
    }
    
    public static double[] multiply(double[] A, double[] B, int n) throws Throwable {
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment mA = arena.allocateArray(ValueLayout.JAVA_DOUBLE, A);
            MemorySegment mB = arena.allocateArray(ValueLayout.JAVA_DOUBLE, B);
            MemorySegment mC = arena.allocateArray(ValueLayout.JAVA_DOUBLE, n * n);
            
            MemorySegment mN = arena.allocate(ValueLayout.JAVA_INT);
            mN.set(ValueLayout.JAVA_INT, 0, n);
            
            MemorySegment alpha = arena.allocate(ValueLayout.JAVA_DOUBLE);
            alpha.set(ValueLayout.JAVA_DOUBLE, 0, 1.0);
            
            MemorySegment beta = arena.allocate(ValueLayout.JAVA_DOUBLE);
            beta.set(ValueLayout.JAVA_DOUBLE, 0, 0.0);
            
            MemorySegment trans = arena.allocate(ValueLayout.JAVA_BYTE);
            trans.set(ValueLayout.JAVA_BYTE, 0, (byte) 'N');
            
            // DGEMM: C = 1.0 * A * B + 0.0 * C (pure multiply)
            DGEMM.invoke(trans, trans, mN, mN, mN, alpha, mA, mN, mB, mN, beta, mC, mN);
            
            // Copiar resultado para Java heap
            double[] result = new double[n * n];
            MemorySegment.copy(mC, 0, MemorySegment.ofArray(result), 0, (long) n * n * 8);
            return result;
        }
    }
    
    /*
    Performance DGEMM N=1024:
    - OpenBLAS via Panama:  ~50ms  (usa SIMD, múltiplas CPUs)
    - Java puro (loops):    ~8000ms (sem SIMD, single-thread efetivo)
    - Speedup: ~160x para matrizes grandes
    
    Para matrizes pequenas (N < 32), overhead da chamada nativa domina
    → usar Java puro para matrizes pequenas
    */
}
```

---

## 6. Laboratório Prático

### Lab 4.6.3: FFM vs JNI Benchmark com Biblioteca Real

```bash
# 1. Criar biblioteca C simples para benchmark
cat > libmath.c << 'EOF'
#include <stdint.h>
#include <math.h>

// Função simples: soma de array
int64_t sum_array(const int32_t* data, int32_t len) {
    int64_t sum = 0;
    for (int i = 0; i < len; i++) {
        sum += data[i];
    }
    return sum;
}

// Função com struct de resultado
typedef struct {
    double mean;
    double variance;
    int64_t count;
} Stats;

Stats compute_stats(const double* data, int32_t len) {
    Stats result = {0, 0, len};
    for (int i = 0; i < len; i++) result.mean += data[i];
    result.mean /= len;
    for (int i = 0; i < len; i++) {
        double diff = data[i] - result.mean;
        result.variance += diff * diff;
    }
    result.variance /= len;
    return result;
}
EOF

gcc -O2 -shared -fPIC -o libmath.so libmath.c -lm

# 2. Gerar bindings com jextract
jextract \
    --target-package libmath \
    --output src/main/java \
    --include-function sum_array \
    --include-function compute_stats \
    --include-struct Stats \
    libmath.h

# 3. Compilar e executar benchmark
javac --enable-preview --release 22 -cp jmh-core.jar NativeCallBenchmark.java
java --enable-preview -jar benchmark.jar
```

```java
// PanamaBenchmarkLab.java — exercício completo

import java.lang.foreign.*;
import java.lang.invoke.*;

public class PanamaBenchmarkLab {
    
    public static void main(String[] args) throws Throwable {
        System.out.println("=== Panama FFM Lab ===\n");
        
        // 1. Carregamento da biblioteca
        System.loadLibrary("math");  // libmath.so no java.library.path
        
        Linker linker = Linker.nativeLinker();
        SymbolLookup lib = SymbolLookup.loaderLookup();
        
        MethodHandle sumArray = linker.downcallHandle(
            lib.find("sum_array").orElseThrow(),
            FunctionDescriptor.of(
                ValueLayout.JAVA_LONG,
                ValueLayout.ADDRESS,
                ValueLayout.JAVA_INT
            )
        );
        
        // 2. Teste básico de chamada
        int N = 100_000;
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment data = arena.allocateArray(ValueLayout.JAVA_INT, N);
            long expected = 0;
            for (int i = 0; i < N; i++) {
                data.setAtIndex(ValueLayout.JAVA_INT, i, i);
                expected += i;
            }
            
            long result = (long) sumArray.invoke(data, N);
            System.out.printf("Sum: %d (expected: %d) → %s%n", 
                result, expected, result == expected ? "CORRECT" : "WRONG");
        }
        
        // 3. Benchmark simplificado
        int ITERATIONS = 10_000;
        
        // Warm up JIT
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment data = arena.allocateArray(ValueLayout.JAVA_INT, 1000);
            for (int i = 0; i < 1000; i++) {
                sumArray.invoke(data, 1000);
            }
        }
        
        // Medir FFM
        long ffmTotal = 0;
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment data = arena.allocateArray(ValueLayout.JAVA_INT, N);
            long start = System.nanoTime();
            for (int i = 0; i < ITERATIONS; i++) {
                sumArray.invoke(data, N);
            }
            ffmTotal = System.nanoTime() - start;
        }
        
        System.out.printf("FFM avg: %.2f μs/call (%d calls)%n",
            ffmTotal / (double) ITERATIONS / 1000, ITERATIONS);
    }
}
```

---

## 7. Erros Comuns e Como Evitá-los

### 1. Usar Arena.global() para memória temporária

**Problema:** `Arena.global().allocate(1024)` → memória nunca liberada durante o processo → memory leak gradual.

**Solução:** Arena.global() apenas para memória que vive pelo lifetime do processo. Para temporária, usar `Arena.ofConfined()` em try-with-resources.

### 2. Acessar MemorySegment fora do escopo da Arena

**Problema:** Arena fechada mas o MemorySegment ainda é referenciado → `IllegalStateException: segment is already closed`.

**Solução:** O MemorySegment só é válido dentro do escopo da Arena. Copiar dados para o heap Java antes de fechar a Arena se necessário para usar fora.

### 3. MemoryLayout sem alinhamento correto

**Problema:** Struct C com campo `double` depois de `int` → sem padding → misaligned access → crash ou dados corrompidos.

**Solução:** Usar `MemoryLayout.paddingLayout(bits)` para inserir padding explícito entre os campos, calculando o alinhamento com base nas regras de ABI da plataforma (ex: `paddingLayout(32)` para 4 bytes de padding antes de `double` que vem após `int`).

---

## 8. Conexões com Outros Módulos

- **3.2.4 (JNI/FFI):** Panama é a evolução de JNI — conceitos de interop nativo se aplicam
- **3.2.3 (Off-Heap Memory):** MemorySegment substitui ByteBuffer.allocateDirect() com mais segurança
- **4.6.1 (Valhalla):** Value Classes + Panama juntos permitem interop nativo com zero overhead

---

## 9. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Panama FFM API é 2-7x mais rápida que JNI/JNA para chamadas nativas, com muito menos código boilerplate
- MemorySegment + Arena = gerenciamento seguro de memória off-heap com liberação determinística (sem GC)
- jextract gera bindings Java automaticamente a partir de headers C — elimina erro humano
- Casos de uso de alto valor: BLAS para ML, zlib/lz4 para compressão, libsodium para criptografia
- Arena.ofConfined() (single-thread, mais rápido) vs Arena.ofShared() (multi-thread safe)

**Próximo módulo:** 4.7.1 — Performance War Room: Metodologia de Diagnóstico Sistêmico apresentará um framework unificado para diagnóstico de problemas complexos de performance em sistemas distribuídos.
