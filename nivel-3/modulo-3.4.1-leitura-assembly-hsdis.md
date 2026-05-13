# Módulo 3.4.1 — Leitura de Assembly: hsdis e PrintAssembly

## 1. Motivação

Você otimizou um método Java. JMH diz que melhorou 20%. Mas você quer saber *por quê* melhorou — se foi vectorização, eliminação de branch, loop unrolling, ou pura redução de instruções. A única forma de saber com certeza é ler o assembly gerado pelo JIT.

Além disso: benchmarks que parecem medir X podem estar medindo Y (constant folding, dead code elimination). Ler o assembly desmascara o que o JIT realmente compilou — e o que ele otimizou para fora de existência.

Este módulo ensina a instalar o `hsdis`, usar `-XX:+PrintAssembly`, e ler as instruções x86 mais comuns nos hot loops Java.

---

## 2. Modelo Mental

```
Pipeline de execução Java:
  .java → .class (bytecode) → [JIT C2] → código nativo x86-64

PrintAssembly captura o último estágio:
  
  Java:     for (int i = 0; i < n; i++) sum += a[i];
              ↓ C2 compila com SIMD + unrolling
  Assembly: vmovdqu ymm0, [rsi+rax*4]   ; carrega 8 ints com AVX2
            vpaddd  ymm1, ymm1, ymm0    ; soma vetorial
            add     rax, 8              ; incrementa índice (unrolled ×8)
            cmp     rax, rcx            ; compara com limite
            jl      loop_start          ; branch se < n
  
Hsdis: biblioteca disassembler que o JVM usa para converter
       código nativo em mnemonics legíveis (Intel syntax)
```

---

## 3. Mecânica Interna

### 3.1 Instalando hsdis

```bash
# hsdis = HotSpot Disassembler plugin
# Sem ele: JVM imprime endereços hex sem mnemonics

# OPÇÃO 1: Build manualmente (mais flexível)
# Requer: capstone ou binutils
git clone https://github.com/openjdk/jdk.git
cd jdk/src/utils/hsdis
make BINUTILS=binutils-2.38  # baixe binutils separadamente

# OPÇÃO 2: Download pré-compilado (mais fácil)
# https://chriswhocodes.com/hsdis/ — builds para Linux/Windows/Mac

# OPÇÃO 3: Via package manager (Linux)
sudo apt-get install libhsdis0-fcml  # Ubuntu 22.04+
# ou
sudo dnf install java-21-openjdk-devel  # Fedora inclui hsdis

# Instalação:
# Linux: copie hsdis-amd64.so para $JAVA_HOME/lib/server/
# Mac:   copie hsdis-amd64.dylib para $JAVA_HOME/lib/server/
# Windows: copie hsdis-amd64.dll para $JAVA_HOME/bin/ ou lib/

# Verificação:
java -XX:+PrintAssembly -version 2>&1 | head -5
# Se hsdis instalado: verá assembly
# Se não: "PrintAssembly is enabled; turning on DebugNonSafepoints"
#         mas sem código legível
```

### 3.2 Flags de Impressão

```bash
# Imprimir assembly de TODOS os métodos (muito verboso!)
-XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly

# Filtrar por método específico
-XX:+UnlockDiagnosticVMOptions \
-XX:+PrintAssembly \
-XX:CompileCommand=print,*ClassName.methodName

# Ou via CompileCommandFile
echo "print *HotMethod.compute" > compile_commands.txt
-XX:CompileCommandFile=compile_commands.txt

# Desabilitar inlining para ver métodos individuais
-XX:CompileCommand=dontinline,*HotMethod.compute

# Forçar compilação imediata (sem tiered)
-XX:-TieredCompilation -XX:CompileThreshold=1

# Ver o Ideal Graph (IR intermediário do C2)
-XX:+PrintIdeal  # requer debug build do JDK

# Imprimir only compilations C2 (não C1)
-XX:+TieredCompilation -XX:+PrintCompilation \
-XX:CompileCommand=print,*ClassName.method
```

### 3.3 Anatomia do Output de PrintAssembly

```asm
# Output típico de -XX:+PrintAssembly para um método simples

Compiled method (c2) 1234 1! java.lang.Math::max (11 bytes)
 # {method} {0x00007f...} 'max' '(II)I' in 'java/lang/Math'
 # parms:  rsi:rsi   = int  (arg0)
 #         rdx:rdx   = int  (arg1)
 # [sp+0x20]  (sp of caller)

[Entry Point]
  # code omitted (method entry, argument check)

[Verified Entry Point]
  # 0x00007f1234560: mov    %eax,-0x14000(%rsp)    ; stack overflow check
  0x00007f1234564: push   %rbp
  0x00007f1234565: sub    $0x10,%rsp

[Constants]
  # Inline cache check, etc.

[Code]
  0x00007f1234580: cmp    %edx,%esi              ; compare arg0 vs arg1
  0x00007f1234582: jl     0x00007f1234588         ; if arg0 < arg1, jump
  0x00007f1234584: mov    %esi,%eax              ; eax = arg0
  0x00007f1234586: add    $0x10,%rsp
  0x00007f123458a: pop    %rbp
  0x00007f123458b: ret                           ; return eax
  0x00007f1234588: mov    %edx,%eax              ; eax = arg1
  0x00007f123458a: add    $0x10,%rsp
  0x00007f123458e: pop    %rbp
  0x00007f123458f: ret
```

### 3.4 Instruções x86 Essenciais para Leitura

```asm
# ARITMÉTICA E MOVIMENTO
mov   dst, src    ; copia src → dst
lea   dst, [...]  ; load effective address (sem acesso à memória)
add   dst, src    ; dst += src
sub   dst, src    ; dst -= src
imul  dst, src    ; dst *= src (inteiro com sinal)
xor   dst, dst    ; dst = 0 (idioma eficiente para zerar registro)

# COMPARAÇÃO E BRANCH
cmp   a, b        ; seta flags: a - b (não altera registradores)
test  a, b        ; seta flags: a & b (não altera registradores)
je    label       ; jump if equal (ZF=1)
jne   label       ; jump if not equal (ZF=0)
jl    label       ; jump if less (signed)
jb    label       ; jump if below (unsigned)
jg    label       ; jump if greater (signed)

# ACESSO À MEMÓRIA (x86: [base + index*scale + disp])
mov   eax, [rsi+rax*4]     ; carrega int de array (base=rsi, idx=rax, scale=4)
mov   [rsp-8], rax         ; armazena na stack
movzx eax, BYTE PTR [rsi]  ; carrega byte com zero-extension

# SIMD / VETORIZAÇÃO
# SSE2 (128 bits = 4 floats ou 2 doubles)
movdqu  xmm0, [rsi]        ; carrega 16 bytes não-alinhado
paddd   xmm0, xmm1         ; soma 4 ints em paralelo
addps   xmm0, xmm1         ; soma 4 floats em paralelo
movdqu  [rdi], xmm0        ; armazena 16 bytes

# AVX2 (256 bits = 8 floats ou 4 doubles)
vmovdqu ymm0, [rsi]        ; carrega 32 bytes
vpaddd  ymm0, ymm0, ymm1   ; soma 8 ints em paralelo
vaddps  ymm0, ymm0, ymm1   ; soma 8 floats em paralelo

# SAFEPOINT POLL (sempre presente em código JIT)
test   %eax, [polling_page] ; JVM usa este access para STW safepoints
```

---

## 4. Observar

### 4.1 Perfasm no JMH

```java
// A forma mais prática de ver assembly de código quente
// Integrado ao JMH via perfasm profiler

@Benchmark
public int sumArray(MyState state) {
    int sum = 0;
    for (int i = 0; i < state.array.length; i++) {
        sum += state.array[i];
    }
    return sum;
}

// Run com:
// java -jar benchmarks.jar -prof perfasm \
//      -jvmArgs="-XX:+UnlockDiagnosticVMOptions"
// 
// Output: assembly das instruções mais quentes (hottest)
// com contagem de hits por instrução
```

### 4.2 Procurar por Sinais de Otimização

```asm
# VECTORIZAÇÃO: bom sinal!
vmovdqu, vpaddd, vaddps  → AVX2 SIMD
movdqu, paddd, addps     → SSE2 SIMD

# LOOP UNROLLING: bom sinal!
; Se você escreve 1 iteração mas vê 4 adds antes do branch:
vpaddd ymm0, ymm0, [rsi]          ; iteração 1
vpaddd ymm0, ymm0, [rsi+32]       ; iteração 2 (unrolled)
vpaddd ymm0, ymm0, [rsi+64]       ; iteração 3 (unrolled)
vpaddd ymm0, ymm0, [rsi+96]       ; iteração 4 (unrolled)
add    rsi, 128
cmp    rsi, rdx
jl     loop_start

# CONSTANT FOLDING: método devolveu constante
; Java: return 2 + 2; → JIT compilou para:
mov eax, 4   ; ← computou em tempo de compilação!
ret

# NULL CHECK ELIMINADO: bom sinal
; Se não há cmp/test antes de acessar campo → JIT provou não-nulo

# NULL CHECK PRESENTE: custo extra
cmp    QWORD PTR [rsi], 0     ; null check
je     deopt_stub             ; jump para deoptimização
mov    eax, [rsi+16]          ; acessa campo (offset 16)
```

---

## 5. Medir

### 5.1 Detectar Ausência de Vetorização

```java
// AssemblyReadingLab.java — métodos para inspecionar
public class AssemblyReadingLab {
    
    // Deve vetorizar (pode usar AVX2)
    public static int sumScalar(int[] arr) {
        int sum = 0;
        for (int x : arr) sum += x;
        return sum;
    }
    
    // NÃO vetoriza (dependência de dados: cada iteração usa resultado anterior)
    public static int sumWithDependency(int[] arr) {
        int sum = 0;
        for (int x : arr) {
            sum = sum * 31 + x;  // dependência: usa sum da iteração anterior
        }
        return sum;
    }
    
    // Deve vetorizar (arrays independentes)
    public static void addArrays(float[] a, float[] b, float[] c) {
        for (int i = 0; i < a.length; i++) {
            c[i] = a[i] + b[i];
        }
    }
    
    // NÃO vetoriza sem alias analysis (a e c podem ser o mesmo array)
    // C2 PODE vetorizar com alias analysis; Graal é melhor aqui
    public static void conditionalAdd(int[] a, int[] b, int[] c) {
        for (int i = 0; i < a.length; i++) {
            c[i] = (a[i] > 0) ? a[i] + b[i] : b[i];
        }
    }
}
```

```bash
# Compilar e rodar com PrintAssembly
javac AssemblyReadingLab.java
java -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintAssembly \
     -XX:CompileCommand=print,*AssemblyReadingLab.sumScalar \
     -XX:CompileCommand=print,*AssemblyReadingLab.sumWithDependency \
     -XX:-TieredCompilation \
     -XX:CompileThreshold=1 \
     AssemblyReadingLab

# grep para confirmar vetorização
# vmovdqu ou vpaddd → vetorizado com AVX2
# movdqu ou paddd   → vetorizado com SSE2
# add eax, [rsi+...]→ scalar (sem vetorização)
```

---

## 6. Tuning

### 6.1 Forçar/Verificar Vetorização

```bash
# Verificar se CPU suporta AVX2
-XX:+PrintFlagsFinal | grep UseAVX
# UseAVX = 2 → AVX2 habilitado
# UseAVX = 1 → apenas AVX (128 bits)
# UseAVX = 0 → apenas SSE2

# Forçar máxima vetorização
-XX:+UseSuperWord        # habilita auto-vectorization (padrão: true)
-XX:LoopMaxUnroll=16     # permite mais loop unrolling

# Desabilitar para comparação
-XX:-UseSuperWord        # força scalar

# Ver quais loops foram vetorizados
-XX:+TraceLoopOpts       # muito verboso, debug builds
```

### 6.2 Hints para o JIT Vetorizar

```java
// RUIM: condição dentro do loop previne vetorização
for (int i = 0; i < n; i++) {
    if (a[i] > threshold) sum += a[i]; // branch no loop
}

// MELHOR: separa o loop condicional (compiler pode vetorizar cada parte)
for (int i = 0; i < n; i++) {
    sum += (a[i] > threshold) ? a[i] : 0;  // branchless (cmov)
}

// MELHOR AINDA: Vector API (JDK 16+, JEP 338) para controle explícito
// (ver módulo 3.4.2)

// DICA: tipos menores em arrays podem prevenir vetorização
// byte[] ou short[] às vezes não vetorizam tão bem quanto int[]
// Converta para int[] se performance é crítica
```

---

## 7. Anti-Patterns

### 7.1 Confiar em Otimizações sem Verificar

```java
// Você assume que o JIT vai vetorizar:
public int dotProduct(int[] a, int[] b) {
    int sum = 0;
    for (int i = 0; i < a.length; i++) {
        sum += a[i] * b[i];
    }
    return sum;
}
// Mas se a.length != b.length → JIT pode não vetorizar por falta de range proof
// Verifique o assembly!
```

### 7.2 Ler Assembly de Código Frio

```bash
# PrintAssembly imprime TODOS os métodos compilados
# Métodos compilados em tier 1/2 (C1) têm assembly diferente de tier 4 (C2)
# 
# SEMPRE verifique qual tier foi compilado:
# "Compiled method (c1)" → C1, não final
# "Compiled method (c2)" → C2, otimizado final
# 
# Para garantir C2: warm up suficiente OU use JMH
```

### 7.3 Esquecer do Overhead do Safepoint Poll

```asm
; Safepoint poll está SEMPRE presente no código C2
; Não é overhead eliminável, mas entenda onde está

test   %eax, [0x00007f1234000]   ; safepoint poll
; Esse acesso à memória protegida causa SIGSEGV quando JVM quer safepoint
; Custo normal: ~1 ciclo (cache hit)
; Custo quando safepoint ativo: pausa da thread
```

---

## 8. War Stories

### 8.1 O Loop que Nunca Foi Vetorizado

**Contexto:** Processamento de imagens em Java. Desenvolvedor esperava AVX2 (8 pixels por operação). JMH mostrava throughput ~4× menor que o esperado.

**PrintAssembly revelou:**
```asm
; Loop SCALAR — sem vmovdqu, sem vpaddd
loop:
  movsx  eax, BYTE [rsi+rcx]    ; carrega 1 byte (signed!)
  add    eax, edx
  mov    [rdi+rcx], ax
  inc    rcx
  cmp    rcx, r8
  jl     loop
```

**Root cause:** Array era `byte[]`, operação era `a[i] + offset` onde `offset` era `int`. Java promove `byte` para `int` antes da aritmética. C2 não conseguiu provar que o resultado cabia de volta em `byte` sem overflow → não vetorizou.

**Fix:**
```java
// Antes: byte[] com int aritmética
byte result = (byte)(pixels[i] + offset);  // cast inibiu vetorização

// Depois: converte para int[], processa, converte de volta
// OU: usa Vector API com ByteVector
```

**Resultado:** Vetorização ativada, throughput 3.8× melhor.

### 8.2 O Benchmark que Media Nada

**Contexto:** Benchmark JMH de 50ns que "comprovava" que uma nova implementação era 10× mais rápida.

**PrintAssembly revelou:**
```asm
; O "método" completo após constant folding:
mov    eax, 42          ; constante calculada em compile time!
ret
```

O JIT tinha calculado o resultado em tempo de compilação porque os dados eram constantes no benchmark. O método "executava" em 50ns porque só retornava uma constante — não media o algoritmo.

**Fix:** Usar `@Param` do JMH para dados que variam, e `Blackhole.consume()` para evitar dead code elimination.

---

## 9. Lab Prático

```java
// PrintAssemblyLab.java
// Compile: javac PrintAssemblyLab.java
// Run:
// java -XX:+UnlockDiagnosticVMOptions \
//      -XX:+PrintAssembly \
//      -XX:CompileCommand=print,*PrintAssemblyLab.* \
//      -XX:-TieredCompilation \
//      -XX:CompileThreshold=10 \
//      PrintAssemblyLab 2>&1 | grep -A 50 "Compiled method.*sumInts"

public class PrintAssemblyLab {
    
    static volatile int result;
    
    // Alvo 1: deve vetorizar com AVX2
    public static int sumInts(int[] arr) {
        int sum = 0;
        for (int x : arr) sum += x;
        return sum;
    }
    
    // Alvo 2: não deve vetorizar (dependência de dados)
    public static int hashCode(int[] arr) {
        int h = 1;
        for (int x : arr) h = 31 * h + x;
        return h;
    }
    
    // Alvo 3: deve usar cmov (branchless)
    public static int max(int a, int b) {
        return a > b ? a : b;
    }
    
    public static void main(String[] args) {
        int[] data = new int[1024];
        for (int i = 0; i < data.length; i++) data[i] = i;
        
        // Warm-up para trigger C2 compilation
        for (int i = 0; i < 50; i++) {
            result = sumInts(data);
            result += hashCode(data);
            result += max(i, i + 1);
        }
        
        System.out.println("Compilação completa. Verifique assembly acima.");
        System.out.println("Procure por:");
        System.out.println("  sumInts:  vmovdqu/vpaddd (AVX2) ou movdqu/paddd (SSE2)");
        System.out.println("  hashCode: mov/imul scalar (sem vetorização)");
        System.out.println("  max:      cmp + cmovl (branchless)");
    }
}
```

**Exercícios:**
1. Identifique as instruções SIMD no assembly de `sumInts`
2. Confirme que `hashCode` é scalar (sem instruções SIMD)
3. Veja o `cmovl` (conditional move) gerado para `max` — sem branch!
4. Adicione um `if` dentro do loop de `sumInts` e veja o assembly mudar

---

## 10. Leitura Canônica

- **Aleksey Shipilev — JVM Anatomy Quarks: Safepoints** + Assembly-related posts
- **Nitsan Wakart — Java Performance** (blog: psy-lob-saw.blogspot.com)
- **Intel Intrinsics Guide:** intel.com/content/www/us/en/docs/intrinsics-guide — referência SIMD
- **x86 Instruction Reference:** felixcloutier.com/x86/
- **JMH perfasm profiler docs:** openjdk.org/projects/code-tools/jmh/
- **Chris Newland — JITWatch** — visualizador de JIT compilations com assembly

---

## 11. Auto-Avaliação

1. O que é `hsdis` e por que é necessário para `-XX:+PrintAssembly`?
2. Como você distingue código vetorizado (AVX2) de código scalar no assembly?
3. Qual instrução x86 indica um safepoint poll no código JIT?
4. Por que `cmp` seguido de `cmovl` é melhor que `cmp` seguido de `jl` em loops quentes?
5. Como o perfasm profiler do JMH ajuda a identificar as instruções mais custosas?

<details>
<summary>Gabarito</summary>

1. `hsdis` (HotSpot Disassembler) é uma biblioteca nativa plugável que a JVM usa para converter bytes de código nativo em mnemonics de assembly legíveis. Sem ela, `-XX:+PrintAssembly` imprime apenas endereços hexadecimais. O JVM não inclui um disassembler por padrão (dependência de licença), então o plugin deve ser instalado separadamente.

2. Código vetorizado usa registradores `ymm` (AVX2, 256 bits) ou `xmm` (SSE2, 128 bits) e instruções com prefixo `v` (AVX) como `vmovdqu`, `vpaddd`, `vaddps`. Código scalar usa registradores `eax`, `ecx`, etc. e operações em um único elemento por vez como `add eax, [rsi+rax*4]`.

3. `test %eax, [endereço_de_página_protegida]` — acesso a uma página de memória que a JVM pode proteger quando quer um safepoint. O handler de SIGSEGV/segfault bloqueia a thread no safepoint. No output de PrintAssembly aparece como um `test` para um endereço específico.

4. `cmovl` (conditional move) é uma instrução sem branch — atualiza o registrador condicionalmente sem alterar o fluxo de controle. CPUs modernas executam `cmovl` em 1 ciclo. `jl` (jump if less) é um branch condicional que pode causar misprediction no branch predictor — custo de 5-15 ciclos por misprediction. Em loops com padrão imprevisível (como `max(random1, random2)`), `cmovl` é significativamente mais rápido.

5. O perfasm profiler integra o output de `perf stat` (Linux) com o assembly do JIT, mostrando contagem de samples por instrução. As instruções com mais samples são as mais custosas (mais tempo de CPU gasto). Isso permite identificar exatamente qual instrução no loop é o gargalo — se é o acesso à memória, o cálculo SIMD, ou o branch.

</details>
