# Módulo 3.2.4 — JNI Avançado e Project Panama (FFI)

> **Pré-requisitos:** 3.2.3 (Off-heap memory), 2.2.3 (Safepoints)
> **Tempo estimado:** 4 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 3 — Advanced

## 1. Por que isto importa

JNI (Java Native Interface) é a ponte entre Java e código C/C++/Rust. É também uma das fontes menos compreendidas de degradação de performance: cada transição Java→nativa tem custo de safepoint, validação de parâmetros, e potencialmente pin de Virtual Threads. 

Project Panama (JEP 454, JDK 22 GA) substitui JNI para maioria dos casos com uma API Java pura que gera bindings nativos sem código C — e com performance competitiva. Este módulo cobre quando JNI faz sentido, como medir seu overhead, e como migrar para Panama onde aplicável.

---

## 2. Modelo Mental

```
Transição Java → Nativo (JNI call):

  Java Thread               JNI Bridge               Native Code
  ┌────────────┐           ┌──────────────┐          ┌────────────┐
  │ Java stack  │           │ 1. Safepoint  │          │ C function │
  │ (managed)  │──marshal──►│    check     │──call───►│            │
  │            │           │ 2. Unbox args │          │ (unsafe:   │
  │            │◄──marshal─│ 3. Box result │◄─return──│  no GC     │
  │            │           │ 4. Check exc  │          │  awareness)│
  └────────────┘           └──────────────┘          └────────────┘
  
Overhead por transição JNI:
  ~50-100 ns por chamada (safepoint + frame setup + marshaling)
  Para chamadas de 1-10 ns de trabalho: overhead > trabalho!
  Para chamadas de 1-10 ms de trabalho: overhead negligível

Panama FFM (Foreign Function & Memory API):
  Usa MethodHandle internamente → JIT pode inline a transição!
  Overhead: 5-20 ns (vs 50-100 ns do JNI)
  Sem código C necessário (descriptores gerados em Java)
```

---

## 3. Mecânica Interna

### 3.1 JNI: o que acontece em cada chamada

```java
// Declaração JNI em Java:
class NativeLib {
    static native long computeHash(byte[] data, int len);
    
    static {
        System.loadLibrary("nativelib");  // carrega libnativelib.so
    }
}

// Implementação em C (nativelib.c):
// JNIEXPORT jlong JNICALL Java_NativeLib_computeHash
//   (JNIEnv *env, jclass cls, jbyteArray data, jint len)
```

**Sequência exata de uma chamada JNI:**

1. **Safepoint check:** o thread JNI deve estar num estado válido (não pode estar em safepoint crítico)
2. **Frame push:** o JNI frame é empilhado (register save, frame linkage)
3. **Argument marshaling:** Java types → native types
   - Primitivos: passados diretamente (int→jint: zero custo)
   - Arrays/objetos: requer pin (impede GC mover o objeto durante a chamada nativa) OU criação de cópia
4. **`GetPrimitiveArrayCritical` vs `GetByteArrayElements`:**
   - `Critical`: zero cópia — pina o objeto no heap (GC não pode mover). Restrições: dentro de `Critical`, o código nativo NÃO pode chamar nenhuma outra função JNI. JVM pode suspender GC durante o período.
   - `GetElements`: pode retornar cópia — GC pode rodar, mas há custo de cópia
5. **Execução do código nativo**
6. **`ReleaseXxxArray`:** despin ou liberar cópia
7. **Retorno:** native type → Java type, verificação de exceção pendente
8. **Frame pop**

**Virtual Thread pinning com JNI:** Virtual Threads que entram em código JNI ficam **pinadas** ao carrier thread pelo tempo todo da chamada nativa (Módulo 2.5.3). Com muitas VTs fazendo chamadas JNI simultâneas, todos os carriers podem ficar pinados → starvation.

### 3.2 Overhead de JNI: medindo

```java
// Benchmark JMH para medir overhead puro de JNI (método nativo que não faz nada):
@Benchmark
public void emptyJNICall() {
    NativeLib.emptyNative();  // native void noop() {}
}
// Esperado: 50-100 ns (overhead de framework JNI puro)

// Comparar com chamada Java pura:
@Benchmark
public void emptyJavaCall() {
    empty();  // Java void empty() {}
}
// Esperado: 0-2 ns (inlinado pelo JIT)
```

### 3.3 JNI Critical Sections: zero-copy para arrays

```java
// Para operações em arrays grandes sem custo de cópia:
static native long computeHashCritical(byte[] data, int len);
// Implementação C:
// jlong JNICALL Java_NativeLib_computeHashCritical(JNIEnv *env, jclass cls,
//                                                   jbyteArray data, jint len) {
//     jbyte *ptr = (*env)->GetPrimitiveArrayCritical(env, data, NULL);
//     jlong result = compute_hash(ptr, len);  // usa array direto (sem cópia)
//     (*env)->ReleasePrimitiveArrayCritical(env, data, ptr, JNI_ABORT);
//     return result;
// }

// Limitações de Critical sections:
// - NÃO chamar outras funções JNI dentro do critical
// - NÃO fazer alocações
// - NÃO fazer chamadas bloqueantes
// - Manter a seção CURTA (GC pode ser suspenso durante ela)
```

### 3.4 Project Panama: Foreign Function & Memory API

Panama elimina a necessidade de código C wrapper para a maioria dos casos de JNI:

```java
import java.lang.foreign.*;
import java.lang.invoke.*;

// Sem escrever código C! Apenas descrever a assinatura da função:
public class PanamaExample {
    
    static final FunctionDescriptor STRLEN_DESC = FunctionDescriptor.of(
        ValueLayout.JAVA_LONG,      // return type: size_t
        ValueLayout.ADDRESS         // arg: const char*
    );
    
    static final MethodHandle strlen;
    
    static {
        Linker linker = Linker.nativeLinker();
        SymbolLookup libc = linker.defaultLookup();  // libc já carregada
        MemorySegment strlenSym = libc.find("strlen").orElseThrow();
        strlen = linker.downcallHandle(strlenSym, STRLEN_DESC);
    }
    
    public static long strlen(String s) throws Throwable {
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment cStr = arena.allocateFrom(s);  // Java String → C string (UTF-8 + \0)
            return (long) strlen.invokeExact(cStr);
        }
    }
}

// Usando:
System.out.println(PanamaExample.strlen("hello"));  // → 5
```

**Linker options para performance:**

```java
// Sem safepoint check (CUIDADO: apenas para funções muito rápidas e seguras):
Linker.Option[] options = { Linker.Option.isTrivial() };
// isTrivial(): a chamada é tão curta que não precisa de safepoint check
// Usar somente se: < 1 μs, sem bloqueio, sem callbacks para Java

MethodHandle fastFunc = linker.downcallHandle(symbol, desc, options);
// Com isTrivial: overhead ~5-10 ns (vs 50-100 ns padrão)
```

### 3.5 Upcalls: código nativo chamando Java (Panama)

```java
// C chama Java (callback):
// void c_library_with_callback(callback_fn_t callback, void *user_data);

// Em Panama: criar um stub nativo que chama método Java
MethodHandle callbackHandle = MethodHandles.lookup()
    .findVirtual(MyClass.class, "onEvent", 
                 MethodType.methodType(void.class, long.class, int.class));

// Criar stub C que chama callbackHandle:
MemorySegment callbackStub = linker.upcallStub(
    callbackHandle.bindTo(myInstance),  // bind ao objeto Java
    FunctionDescriptor.ofVoid(ValueLayout.JAVA_LONG, ValueLayout.JAVA_INT),
    arena
);

// Passar callbackStub para a biblioteca C:
nativeLibFunc.invokeExact(callbackStub, MemorySegment.NULL);
```

### 3.6 jextract: geração automática de bindings

```bash
# jextract: ferramenta que lê header C e gera wrappers Java Panama automaticamente
# (incluída no GraalVM, disponível separadamente para OpenJDK)

# Para lidar com sqlite3.h:
jextract \
    --target-package com.example.sqlite \
    --output src/main/java \
    /usr/include/sqlite3.h

# Gera automaticamente:
# - Constants: SQLITE_OK, SQLITE_ERROR, etc.
# - Struct layouts: sqlite3_layout, sqlite3_stmt_layout
# - Function bindings: sqlite3_open(), sqlite3_exec(), etc.

# Uso gerado:
import com.example.sqlite.*;
MemorySegment db = sqlite3_h.sqlite3_open(arena.allocateFrom("mydb.db"));
```

---

## 4. Como Observar

### Detectar JNI hot spots

```bash
# async-profiler com wall-clock: VTs pinadas por JNI aparecem bloqueadas
./profiler.sh -e wall -t -d 30 -f wall.html <pid>
# Procurar frames: jni_lock, JNINativeInterface, java/lang/Thread$VirtualThread:pinned

# JFR: jdk.VirtualThreadPinned eventos com stack trace em JNI
java -XX:StartFlightRecording=filename=jni.jfr -Djdk.tracePinnedThreads=full MyApp
# VT pinadas em JNI aparecem no JFR como duração da pin

# Contar chamadas JNI por método:
-verbose:jni  # MUITO verboso, apenas para debug inicial
```

### Verificar overhead JNI vs Panama

```bash
# JMH com ambas as implementações para comparar:
java -jar benchmarks.jar JNIBench -f 3 -wi 5 -i 10
$GRAALVM_HOME/bin/java -jar benchmarks.jar PanamaBench -f 3 -wi 5 -i 10
```

---

## 5. Como Medir Corretamente

### Batching: amortizar overhead JNI

```java
// RUIM: N chamadas JNI de trabalho pequeno
for (int i = 0; i < 1000; i++) {
    nativeLib.processElement(data[i]);  // 1000 × 50ns overhead = 50μs puro overhead
}

// BOM: 1 chamada JNI de trabalho grande
nativeLib.processBatch(data, 0, 1000);  // 1 × 50ns overhead = negligível
// C loop interno faz o que o Java loop fazia

// Regra: JNI overhead é fixo por chamada.
// Batching é SEMPRE melhor para JNI com muita frequência de chamada.
```

---

## 6. Tuning & Decisões

### JNI vs Panama vs JNA vs Jna

| Abordagem | Performance | Segurança | Esforço | Quando usar |
|---|---|---|---|---|
| JNI (manual) | Máxima | Baixa (unsafe C) | Alto (C + Java) | Performance crítica, controle total |
| Panama FFM | Muito alta | Alta (checked) | Médio (Java puro) | JDK 22+, a maioria dos casos |
| JNA | Moderada | Alta | Baixo | Prototipagem, não-crítico |
| jextract + Panama | Muito alta | Alta | Baixo (gerado) | Bibliotecas com headers C complexos |

### Quando manter JNI vs migrar para Panama

```
Manter JNI:
  ✓ JDK < 22 (Panama não disponível como GA)
  ✓ Código JNI existente estável e sem bugs de performance
  ✓ Uso de JNI Critical sections (sem equivalente exato em Panama ainda)
  ✓ Código misto C/Java muito integrado

Migrar para Panama:
  ✓ JDK 22+ disponível
  ✓ Novos bindings para bibliotecas C
  ✓ Problemas de VT pinning por JNI
  ✓ Complexidade de manutenção do código C wrapper
```

---

## 7. Anti-Patterns

### Anti-pattern 1: JNI calls frequentes com pequeno trabalho

```java
// ERRADO: JNI call por elemento em loop tight
for (byte b : data) {
    result += nativeLib.processByte(b);  // 50ns overhead × N = disaster
}

// CORRETO: uma JNI call para o batch inteiro
result = nativeLib.processBytes(data);
```

### Anti-pattern 2: Não liberar recursos JNI

```c
// ERRADO: sem ReleaseByteArrayElements
jbyte *ptr = (*env)->GetByteArrayElements(env, data, NULL);
compute(ptr);
// ← leak: ptr nunca liberado, array pode estar pinado

// CORRETO:
jbyte *ptr = (*env)->GetByteArrayElements(env, data, &isCopy);
compute(ptr);
(*env)->ReleaseByteArrayElements(env, data, ptr, JNI_ABORT);  // libera sem copiar back
```

### Anti-pattern 3: Usar JNI quando Panama resolve mais simplesmente

```java
// DESNECESSÁRIO com JDK 22+: não precisar escrever código C para chamar libc
// Exemplo: chamar getpid() sem JNI
// ANTES (JNI):
// native int getpid();  + implementação C

// COM Panama:
MethodHandle getpid = Linker.nativeLinker().downcallHandle(
    Linker.nativeLinker().defaultLookup().find("getpid").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.JAVA_INT)
);
int pid = (int) getpid.invokeExact();
```

---

## 8. War Stories

### "JNI em Virtual Threads causava starvation de carriers"

Serviço migrado para Virtual Threads (Módulo 2.5.3) tinha throughput pior do que antes. Diagnóstico: 80% das VTs estavam "pinadas" — todas em código JNI de uma biblioteca de compressão nativa.

Com 8 carriers e 1000 VTs tentando comprimir dados, todos os 8 carriers estavam pinados em código JNI ao mesmo tempo. As 992 VTs restantes não podiam executar. Throughput efetivo: pior que plataform threads.

Fix: substituir biblioteca JNI por implementação Panama (JEP 454). Todas as chamadas via Panama não pinам VTs — ao contrário de JNI. Adicionalmente, `isTrivial()` foi usado para as operações mais curtas para eliminar o overhead do safepoint check. Throughput com 1000 VTs superou 8 platform threads.

### "Panama eliminou 30% de latência em gateway de pagamentos"

Um gateway processava payloads de pagamento via biblioteca C de validação criptográfica. Implementação original: JNI com 2 chamadas por transação (validate + sign). Cada chamada JNI: ~120ns de overhead.

Migração para Panama:
- `FunctionDescriptor` para validate() e sign()
- `Linker.Option.isTrivial()` para validate() (< 500ns de trabalho)
- Batching de sign() operações similares

Resultado: overhead de transição caiu de 240ns para 40ns por transação. A 500K transações/segundo: economizou 100μs por segundo de overhead puro → P99 caiu de 45ms para 32ms.

---

## 9. Lab Prático

```java
import java.lang.foreign.*;
import java.lang.invoke.*;
import java.util.concurrent.TimeUnit;

/**
 * Lab: Project Panama - chamar funções de libc sem código C
 *
 * Compile: javac --enable-preview --release 22 PanamaLab.java
 * Run:     java  --enable-preview PanamaLab
 *
 * Requer: Linux (ou macOS com adjustments para libc path)
 */
public class PanamaLab {
    
    static final Linker LINKER = Linker.nativeLinker();
    static final SymbolLookup LIBC = LINKER.defaultLookup();
    
    // ── Binding 1: strlen ───────────────────────────────────────────────
    static final MethodHandle STRLEN = LINKER.downcallHandle(
        LIBC.find("strlen").orElseThrow(),
        FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS)
    );
    
    static long strlen(String s) throws Throwable {
        try (Arena arena = Arena.ofConfined()) {
            return (long) STRLEN.invokeExact(arena.allocateFrom(s));
        }
    }
    
    // ── Binding 2: memcpy (zero-copy performance benchmark) ─────────────
    static final MethodHandle MEMCPY = LINKER.downcallHandle(
        LIBC.find("memcpy").orElseThrow(),
        FunctionDescriptor.of(
            ValueLayout.ADDRESS,   // return: dest
            ValueLayout.ADDRESS,   // arg1: dest
            ValueLayout.ADDRESS,   // arg2: src
            ValueLayout.JAVA_LONG  // arg3: n (size_t)
        )
    );
    
    // ── Binding 3: clock_gettime para latência de nanosegundos ──────────
    // struct timespec { time_t tv_sec; long tv_nsec; }
    static final StructLayout TIMESPEC = MemoryLayout.structLayout(
        ValueLayout.JAVA_LONG.withName("tv_sec"),
        ValueLayout.JAVA_LONG.withName("tv_nsec")
    );
    
    static final MethodHandle CLOCK_GETTIME = LINKER.downcallHandle(
        LIBC.find("clock_gettime").orElseThrow(),
        FunctionDescriptor.of(
            ValueLayout.JAVA_INT,  // return: int (0=success)
            ValueLayout.JAVA_INT,  // arg1: clockid_t
            ValueLayout.ADDRESS    // arg2: struct timespec*
        )
    );
    
    static final int CLOCK_MONOTONIC = 1;
    static final VarHandle TV_SEC  = TIMESPEC.varHandle(MemoryLayout.PathElement.groupElement("tv_sec"));
    static final VarHandle TV_NSEC = TIMESPEC.varHandle(MemoryLayout.PathElement.groupElement("tv_nsec"));
    
    static long nanoTime() throws Throwable {
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment ts = arena.allocate(TIMESPEC);
            CLOCK_GETTIME.invokeExact(CLOCK_MONOTONIC, ts);
            long sec  = (long) TV_SEC.get(ts, 0L);
            long nsec = (long) TV_NSEC.get(ts, 0L);
            return sec * 1_000_000_000L + nsec;
        }
    }
    
    // ── Experimento 1: strlen básico ─────────────────────────────────────
    static void testStrlen() throws Throwable {
        System.out.println("=== strlen via Panama ===");
        String[] tests = {"", "hello", "hello world", "x".repeat(1000)};
        for (String s : tests) {
            long len = strlen(s);
            System.out.printf("strlen(\"%s\"...) = %d (Java: %d)%n",
                s.substring(0, Math.min(s.length(), 20)), len, s.length());
        }
        System.out.println();
    }
    
    // ── Experimento 2: Performance Panama vs System.nanoTime ─────────────
    static void benchmarkNanoTime() throws Throwable {
        System.out.println("=== clock_gettime vs System.nanoTime (overhead) ===");
        
        int WARMUP = 10_000;
        int MEASURE = 100_000;
        
        // Warmup
        for (int i = 0; i < WARMUP; i++) {
            nanoTime();
            System.nanoTime();
        }
        
        // Medir Panama clock_gettime
        long t0 = System.nanoTime();
        for (int i = 0; i < MEASURE; i++) nanoTime();
        long panamaTime = System.nanoTime() - t0;
        
        // Medir Java System.nanoTime
        t0 = System.nanoTime();
        for (int i = 0; i < MEASURE; i++) System.nanoTime();
        long javaTime = System.nanoTime() - t0;
        
        System.out.printf("Panama clock_gettime: %.1f ns/call%n",
            (double) panamaTime / MEASURE);
        System.out.printf("Java System.nanoTime: %.1f ns/call%n",
            (double) javaTime / MEASURE);
        System.out.println("(System.nanoTime() usa VDSO — muito mais rápido)");
        System.out.println();
    }
    
    // ── Experimento 3: memcpy off-heap vs System.arraycopy ──────────────
    static void benchmarkMemcpy() throws Throwable {
        System.out.println("=== memcpy (off-heap) vs arraycopy (on-heap) ===");
        
        int SIZE = 1024 * 1024;  // 1 MB
        int REPS = 100;
        
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment src = arena.allocate(SIZE);
            MemorySegment dst = arena.allocate(SIZE);
            byte[] srcArr = new byte[SIZE];
            byte[] dstArr = new byte[SIZE];
            
            // Warmup
            for (int i = 0; i < 10; i++) {
                MEMCPY.invokeExact(dst, src, (long) SIZE);
                System.arraycopy(srcArr, 0, dstArr, 0, SIZE);
            }
            
            // Medir memcpy off-heap
            long t0 = System.nanoTime();
            for (int i = 0; i < REPS; i++) {
                MEMCPY.invokeExact(dst, src, (long) SIZE);
            }
            long memcpyTime = System.nanoTime() - t0;
            
            // Medir arraycopy on-heap
            t0 = System.nanoTime();
            for (int i = 0; i < REPS; i++) {
                System.arraycopy(srcArr, 0, dstArr, 0, SIZE);
            }
            long arraycopyTime = System.nanoTime() - t0;
            
            double memcpyBW = SIZE * (double) REPS / memcpyTime * 1e9 / 1e9;
            double arraycopyBW = SIZE * (double) REPS / arraycopyTime * 1e9 / 1e9;
            
            System.out.printf("memcpy (off-heap):        %.1f GB/s%n", memcpyBW);
            System.out.printf("arraycopy (on-heap):      %.1f GB/s%n", arraycopyBW);
        }
        System.out.println();
    }
    
    public static void main(String[] args) throws Throwable {
        System.out.println("=== Project Panama Lab ===");
        System.out.println("JVM: " + System.getProperty("java.version"));
        System.out.println();
        
        testStrlen();
        benchmarkNanoTime();
        benchmarkMemcpy();
        
        System.out.println("✓ Lab concluído.");
        System.out.println("\nPróximos passos:");
        System.out.println("  - Usar jextract para gerar bindings de sqlite3.h");
        System.out.println("  - Medir overhead com Linker.Option.isTrivial()");
        System.out.println("  - Implementar upcall (C chamando Java callback)");
    }
}
```

---

## 10. Leitura Canônica

- **JEP 454** — Foreign Function & Memory API (JDK 22 GA) — spec completa com exemplos
- **jextract tool** — (github.com/openjdk/jextract) — geração automática de bindings
- **OpenJDK Panama Project** — (openjdk.org/projects/panama) — roadmap e demos
- **JNI Tips** (Android Developer docs) — guia prático de JNI mesmo fora de Android
- **"Java Native Interface: Programmer's Guide"** (Gordon, 1998) — ainda relevante para JNI fundamentals

---

## 11. Auto-Avaliação

1. Qual é o overhead típico por chamada JNI e por que chamadas JNI frequentes de trabalho pequeno são problemáticas?
2. Como JNI Critical Sections evitam cópia de arrays, e quais são as restrições de uso?
3. O que é `Linker.Option.isTrivial()` no Panama e quando é seguro usá-lo?
4. Por que Virtual Threads são "pinadas" durante chamadas JNI e como o Panama resolve esse problema?
5. Qual é a diferença entre downcall e upcall no Panama?

<details>
<summary>Gabarito</summary>

1. Overhead típico: 50-100 ns por chamada JNI, incluindo: safepoint check, setup do frame JNI, marshaling de argumentos Java → C, unmarshal do retorno, verificação de exceção. Para trabalho de 1-10 ns (ex: incrementar um contador), o overhead de 50-100 ns supera o trabalho útil em 5-10×. A solução é batching: uma chamada JNI que executa N operações internamente, amortizando o overhead fixo.

2. `GetPrimitiveArrayCritical` retorna um ponteiro direto para a memória interna do array Java, sem criar uma cópia — o array é "pinado" (GC não pode movê-lo durante este período). Restrições: dentro de uma seção crítica, NÃO pode: chamar outras funções JNI, fazer alocações Java, executar código que possa bloquear indefinidamente. A seção deve ser mínima (o GC pode ser suspenso durante ela). `ReleasePrimitiveArrayCritical` com `JNI_ABORT` libera o pin sem copiar modificações de volta para o array.

3. `isTrivial()` informa ao linker que a função nativa é "trivial": executa em menos de ~1 μs, não bloqueia, não chama nenhuma função Java de volta. Com essa opção, o linker gera código de transição sem safepoint check, reduzindo overhead de ~50 ns para ~5-10 ns. É seguro usar somente quando todas as condições se aplicam: a função é genuinamente rápida, sem bloqueio, sem callbacks. Usar incorretamente pode atrasar safepoints da JVM por tempo arbitrário.

4. Virtual Threads são "desmontadas" (unmounted) do carrier thread quando bloqueiam em operações Java (I/O, locks Java). Mas durante código JNI, o carrier thread está ocupado em código nativo — a JVM não pode "salvar" o estado da VT e liberar o carrier, pois o código C pode ter ponteiros para a stack da JVM. Portanto, a VT fica "pinada" — o carrier permanece bloqueado enquanto o código JNI executa. Com Panama, per JEP 454, **todas** as chamadas de função nativa via Foreign Function & Memory API evitam o pinning de VTs — não apenas as marcadas com `isTrivial()`. O `isTrivial()` serve apenas para remover o overhead do safepoint check (~50 ns → ~5-10 ns); a ausência de pinning é uma propriedade de toda chamada Panama, independente de opções.

5. **Downcall**: Java chama código nativo — `Linker.downcallHandle()` cria um `MethodHandle` que, quando invocado, faz a transição para código C. É o equivalente Panama de `native` method em JNI. **Upcall**: código nativo chama código Java — `Linker.upcallStub()` cria um `MemorySegment` que pode ser passado para uma biblioteca C como ponteiro de função (callback). Quando a biblioteca C chama esse ponteiro, a JVM faz a transição de volta para Java e invoca o `MethodHandle` correspondente. É o equivalente Panama de implementar uma interface callback que é chamada por código C.

</details>
