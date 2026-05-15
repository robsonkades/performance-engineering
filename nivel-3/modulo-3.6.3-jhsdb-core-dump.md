# Módulo 3.6.3 — jhsdb e Core Dump Analysis: hs_err e Serviceability Agent

## 1. Motivação

A JVM travou. Processo morto, sem log de erro, apenas um core dump e um arquivo `hs_err_pid<N>.log` de 500 linhas. O que fazer?

Engenheiros que não conhecem `jhsdb`, `hs_err` e Serviceability Agent ficam paralisados. Este módulo ensina a extrair informações críticas de crashes da JVM: qual thread estava executando, qual era o estado do heap, qual foi a instrução que causou o SIGSEGV, e como distinguir bug do código, bug da JVM, e problema de hardware.

---

## 2. Modelo Mental

```
TIPOS DE CRASH DA JVM:

1. OutOfMemoryError              → heap dump + stack trace (tratável)
2. StackOverflowError            → stack trace apenas (recursão infinita)
3. SIGSEGV / SIGBUS              → hs_err + core dump (crash nativo)
   - JIT bug (raro, mas acontece)
   - JNI code corrompendo memória
   - Bug no GC ou runtime
   - Hardware fault (memória ECC)
4. SIGKILL (OOM killer do Linux)  → nenhum arquivo (kernel matou o processo)
   - Verificar: dmesg | grep "Out of memory"

FERRAMENTAS:
  hs_err_pidN.log:  gerado automaticamente pela JVM em crash nativo
                    contém: thread state, registers, stack, heap summary
  jhsdb:            JDK tool para análise post-mortem (core dump ou processo ao vivo)
  jmap/jstack:      ferramentas clássicas (jhsdb as substitui)
  Serviceability Agent (SA): framework Java que entende a JVM internamente
```

---

## 3. Mecânica Interna

### 3.1 Anatomia do hs_err_pidN.log

```
# hs_err é dividido em seções — aprenda a localizar cada uma:

#
# A fatal error has been detected by the Java Runtime Environment:
#
#  SIGSEGV (0xb) at pc=0x00007f1234567890, pid=12345, tid=12346
#
# JRE version: OpenJDK Runtime Environment (21.0.1+12)
# Java VM: OpenJDK 64-Bit Server VM (21.0.1+12, mixed mode, tiered, ...)
# Problematic frame:
# J 1234 C2 com.example.HotMethod.compute(I)I (42 bytes)
#   @ 0x00007f1234567890 [0x00007f1234560000+0x7890]
#
# ← LEIA ISSO PRIMEIRO: qual frame causou o crash?
# J = JIT compiled Java (C1 ou C2; o tier aparece na mesma linha: "J 1234 C2 ...")
# j = interpretado (bytecode interpreter — não JIT)
# V = JVM internal (bug da JVM!)
# v = stub gerado pela JVM
# C = native code (JNI bug)

# SEÇÃO: Thread State
Current thread (0x00007f...) is JavaThread "worker-3" [_thread_in_Java, ...]
# _thread_in_Java: estava executando Java quando crashou
# _thread_in_vm: estava em código da JVM
# _thread_in_native: estava em código nativo (JNI)

# SEÇÃO: Registers (no momento do crash)
Registers:
RAX=0x00000000 RBX=0x00007f12... RCX=0x00000008 RDX=0x00000000
RSP=0x00007f12... RBP=0x00007f12... RSI=0x00007f12... RDI=0x00007f12...
R8 =... R9 =... R10=... R11=...
RIP=0x00007f1234567890  ← instruction pointer: onde crashou

# SEÇÃO: Thread Stack Trace
Stack Trace (Java frames):
"worker-3" #42 daemon prio=5 os_prio=0 cpu=1234ms ... tid=0x... nid=... runnable
  at com.example.HotMethod.compute(HotMethod.java:42)
  at com.example.WorkerService.run(WorkerService.java:100)
  ...

# SEÇÃO: Heap Summary
Heap:
 garbage-first heap   total 4194304K, used 2097152K [...]
  region size 2048K, 1024 young (2097152K), 2 survivors (4096K)
 Metaspace       used 45678K, ...

# SEÇÃO: JVM Arguments (log completo de flags)
VM Arguments:
jvm_args: -Xmx4g -XX:+UseG1GC -XX:MaxGCPauseMillis=200 ...

# SEÇÃO: OS Information (importantes para diagnóstico)
OS:Ubuntu 22.04.3 LTS
uname:Linux worker-node-3 5.15.0-89-generic #99-Ubuntu SMP Mon Oct 30 20:42:41 UTC 2023
...
rlimit: STACK 8192k, CORE infinity, NPROC 32768, NOFILE 65536, AS infinity, CPU infinity, DATA infinity

# SEÇÃO: Crash Instruction (assembly do ponto de crash)
Instructions: (pc=0x00007f1234567890)
0x00007f1234567870:   48 8b 07            mov    (%rdi),%rax       ← leitura
0x00007f1234567873:   48 85 c0            test   %rax,%rax
0x00007f1234567876:   74 12               je     0x00007f123456788a
0x00007f1234567878:   48 8b 40 10         mov    0x10(%rax),%rax   ← CRASH AQUI
#                                          leitura em offset +0x10 de rax=0x00 = null deref
```

### 3.2 jhsdb — Substituinte Moderno de jmap/jstack

```bash
# jhsdb disponível desde JDK 9
# Modos:

# 1. CLHSDB (interactive debugger - mais poderoso)
jhsdb clhsdb --pid <pid>          # ao vivo
jhsdb clhsdb --exe /path/to/java --core core.<pid>  # core dump

# Comandos CLHSDB úteis:
clhsdb> where           # stack trace da thread atual
clhsdb> where all       # stack trace de TODAS as threads
clhsdb> threads         # lista todas as threads
clhsdb> thread 42       # seleciona thread específica
clhsdb> inspect <addr>  # inspeciona objeto em endereço de memória
clhsdb> print           # imprime objeto atual
clhsdb> heap            # resumo do heap
clhsdb> scanoops        # scan de OOP (objects) no heap
clhsdb> class MyClass   # encontra classe no heap
clhsdb> quit

# 2. JSTACK mode (thread dump)
jhsdb jstack --pid <pid>
jhsdb jstack --exe java --core core.<pid>

# 3. JMAP mode (heap dump e stats)
jhsdb jmap --pid <pid> --heap       # resumo do heap
jhsdb jmap --pid <pid> --histo      # histograma de objetos
jhsdb jmap --pid <pid> --binaryheap --dumpfile heap.hprof  # heap dump

# 4. JINFO mode (informações da JVM)
jhsdb jinfo --pid <pid>
```

### 3.3 Analisar Core Dump

```bash
# Gerar core dump de processo Java rodando
# Método 1: jcmd (force dump sem matar processo)
jcmd <pid> VM.native_memory summary

# Método 2: gcore (não mata o processo)
sudo gcore -o core <pid>

# Método 3: configurar geração automática em crash
ulimit -c unlimited  # habilita core dump
echo "/tmp/core.%p" | sudo tee /proc/sys/kernel/core_pattern

# Analisar core dump com jhsdb
jhsdb jstack --exe $(which java) --core /tmp/core.<pid>
jhsdb jmap --exe $(which java) --core /tmp/core.<pid> --heap

# Analisar com GDB (para crashes em código nativo)
gdb java /tmp/core.<pid>
(gdb) bt         # backtrace
(gdb) frame 3    # seleciona frame
(gdb) info reg   # registradores
(gdb) x/10wx $rsp # examina stack
```

### 3.4 Diagnóstico de SIGKILL por OOM Killer

```bash
# Quando a JVM é morta pelo OOM Killer do Linux:
# - Sem hs_err (kernel não deu chance de signal handler)
# - Sem stack trace na aplicação
# - Log da aplicação termina abruptamente

# Verificar se foi OOM Killer:
sudo dmesg | grep -i "out of memory"
sudo dmesg | grep -i "oom_kill"
sudo journalctl -k | grep -i "oom"

# Output típico:
# [1234567.890] Out of memory: Kill process 12345 (java) score 890 or sacrifice child
# [1234567.891] Killed process 12345 (java) total-vm:8388608kB, anon-rss:6291456kB
# ↑ O processo estava usando 6GB de RSS!

# Calcular memória Java corretamente:
# Java usa MAIS que Xmx:
# Total = Xmx + Xms_overhead + Metaspace + Direct Memory + Off-heap + JVM overhead
# Regra: container memory limit = Xmx + ~500MB-1GB de overhead
```

---

## 4. Observar

### 4.1 Configurar JVM para Crash Analysis

```bash
# Flags para maximizar informação em crashes
-XX:+CreateCoredumpOnCrash          # gera core dump automaticamente
-XX:ErrorFile=/var/log/java/hs_err_pid%p.log  # onde salvar hs_err
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/java/heap-%p.hprof

# Para diagnóstico de JNI (detecta writes fora de bounds)
-Xcheck:jni                         # habilita verificação de JNI

# Para diagnóstico de memória nativa
-XX:NativeMemoryTracking=detail     # rastreia toda memória nativa

# Para reprodução de crashes intermitentes
-XX:+PrintFlagsFinal                # imprime todas as flags ativas
```

### 4.2 hs_err Quick Analysis Script

```python
#!/usr/bin/env python3
# analyze_hs_err.py
# Uso: python3 analyze_hs_err.py hs_err_pid12345.log

import sys
import re
from pathlib import Path

def analyze_hs_err(filename):
    content = Path(filename).read_text(errors='replace')
    
    print(f"=== hs_err Analysis: {filename} ===\n")
    
    # Tipo de signal
    signal_m = re.search(r'#  (\w+) \(0x[\da-f]+\) at pc=(0x[\da-f]+)', content)
    if signal_m:
        print(f"Signal: {signal_m.group(1)}")
        print(f"PC: {signal_m.group(2)}")
    
    # Problematic frame
    frame_m = re.search(r'# Problematic frame:\n# (\S+.*)', content)
    if frame_m:
        frame = frame_m.group(1)
        print(f"\nProblematic frame: {frame}")
        
        if frame.startswith('J'):
            print("  → JIT compiled Java code (C2 or C1)")
            print("  → Possível: JIT bug, null deref em código JIT")
        elif frame.startswith('V'):
            print("  → JVM internal code — POSSÍVEL BUG DA JVM!")
            print("  → Reportar ao OpenJDK se reprodutível")
        elif frame.startswith('C'):
            print("  → Native/JNI code")
            print("  → Verificar: JNI code, native libraries")
    
    # Thread state
    state_m = re.search(r'_thread_in_(\w+)', content)
    if state_m:
        state = state_m.group(1)
        print(f"\nThread state: _thread_in_{state}")
        if state == 'native':
            print("  → Thread em código nativo quando crashou (JNI provável)")
        elif state == 'Java':
            print("  → Thread em código Java/JIT quando crashou")
        elif state == 'vm':
            print("  → Thread em código interno da JVM")
    
    # VM version
    ver_m = re.search(r'JRE version: (.+)', content)
    if ver_m:
        print(f"\nJVM Version: {ver_m.group(1)}")
    
    # JVM flags (resumo)
    flags_m = re.search(r'jvm_args: (.+)', content)
    if flags_m:
        flags = flags_m.group(1)
        print(f"\nJVM Args (resumo): {flags[:200]}...")
    
    # Heap state
    heap_m = re.search(r'Heap:\n(.*?)(?=\n[A-Z])', content, re.DOTALL)
    if heap_m:
        print(f"\nHeap state:\n{heap_m.group(1)[:300]}")
    
    # OOM indicator
    if 'OutOfMemoryError' in content:
        print("\n⚠️  OutOfMemoryError mencionado no hs_err!")
    
    if 'oom_kill' in content.lower() or 'killed' in content.lower():
        print("\n⚠️  Possível OOM Kill do Linux!")
    
    # Stack trace da thread problemática
    stack_m = re.search(r'Stack Trace.*?(?=\n\n)', content, re.DOTALL)
    if stack_m:
        print(f"\nStack trace:\n{stack_m.group(0)[:500]}")

if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("Uso: python3 analyze_hs_err.py hs_err_pid12345.log")
        sys.exit(1)
    analyze_hs_err(sys.argv[1])
```

---

## 5. Medir

### 5.1 Simular Crash para Prática

```java
// CrashSimulator.java — para praticar análise de hs_err
// NÃO execute em produção! Apenas em ambiente isolado.

public class CrashSimulator {
    
    public static void main(String[] args) throws Exception {
        System.out.println("Escolha o tipo de crash:");
        System.out.println("1. StackOverflowError (tratável)");
        System.out.println("2. OutOfMemoryError (tratável)");
        System.out.println("3. Crash via JNI/Unsafe (gera hs_err)");
        
        String choice = args.length > 0 ? args[0] : "1";
        
        switch (choice) {
            case "1" -> simulateStackOverflow();
            case "2" -> simulateOOM();
            case "3" -> simulateNativeCrash();
            default -> System.out.println("Opção inválida");
        }
    }
    
    static void simulateStackOverflow() {
        System.out.println("Simulando StackOverflowError...");
        simulateStackOverflow(); // recursão infinita
    }
    
    static void simulateOOM() {
        System.out.println("Simulando OutOfMemoryError...");
        // Run com: java -Xmx64m -XX:+HeapDumpOnOutOfMemoryError CrashSimulator 2
        java.util.List<byte[]> list = new java.util.ArrayList<>();
        while (true) {
            list.add(new byte[1024 * 1024]); // 1MB por vez
        }
    }
    
    @SuppressWarnings("restricted")
    static void simulateNativeCrash() throws Exception {
        System.out.println("Simulando crash nativo via sun.misc.Unsafe...");
        System.out.println("AVISO: Este método vai crashar a JVM!");
        System.out.println("Verifique hs_err_pid<N>.log após o crash.");
        
        // Aguarda confirmação
        System.out.println("Pressione Enter para continuar...");
        System.in.read();
        
        // Desreferencia endereço de memória inválido via Unsafe
        // GERA: SIGSEGV + hs_err_pidN.log
        sun.misc.Unsafe unsafe = getUnsafe();
        unsafe.getInt(0x1);  // read at address 0x1 → SIGSEGV
    }
    
    static sun.misc.Unsafe getUnsafe() throws Exception {
        java.lang.reflect.Field f = sun.misc.Unsafe.class.getDeclaredField("theUnsafe");
        f.setAccessible(true);
        return (sun.misc.Unsafe) f.get(null);
    }
}
```

```bash
# Executar e analisar:
java -XX:ErrorFile=./hs_err_pid%p.log \
     -XX:+CreateCoredumpOnCrash \
     CrashSimulator 3

# Analisar o hs_err gerado:
python3 analyze_hs_err.py hs_err_pid*.log

# Thread dump via jhsdb (se core dump foi gerado):
jhsdb jstack --exe $(which java) --core core.*
```

---

## 6. Tuning

### 6.1 Configurar Produção para Crash Analysis

```bash
# /etc/systemd/system/java-app.service
[Unit]
Description=Java Application

[Service]
ExecStart=/usr/bin/java \
  -Xmx4g -Xms4g \
  -XX:+UseG1GC \
  # CRASH ANALYSIS:
  -XX:ErrorFile=/var/log/myapp/hs_err_pid%p.log \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/myapp/ \
  -XX:+CreateCoredumpOnCrash \
  -XX:NativeMemoryTracking=summary \
  # PARA OOM KILLER: impedir swap (melhor matar do que swap lento)
  -XX:+AlwaysPreTouch \
  -jar /app/myapp.jar

# Habilitar core dumps no systemd:
LimitCORE=infinity

Restart=on-failure
RestartSec=5
```

---

## 7. Anti-Patterns

### 7.1 Deletar hs_err Sem Analisar

```bash
# Em muitas operações: limpeza automática de logs deleta hs_err
# hs_err é o artefato mais valioso de um crash — preserve-o!

# Adicionar ao logrotate.d: NÃO rotacionar hs_err
# /etc/logrotate.d/java-app:
/var/log/myapp/*.log {
    rotate 7
    daily
    compress
    notifempty
}
# hs_err_pid*.log → NÃO incluir no logrotate
# Manter indefinidamente ou mover para cold storage

# Script de coleta em crash:
# Fazer upload do hs_err + heap dump para S3 antes de reiniciar
```

### 7.2 Confundir OOM Killer com OutOfMemoryError Java

```bash
# São coisas diferentes!

# OutOfMemoryError Java:
# - Lançado pela JVM dentro do processo
# - Stack trace visível
# - Heap dump gerado se -XX:+HeapDumpOnOutOfMemoryError
# - Processo pode continuar ou terminar com exit code não-zero
# - Visível no log da aplicação

# OOM Killer do Linux:
# - Kernel Linux mata o processo (SIGKILL)
# - NENHUM signal handler é chamado
# - Sem hs_err, sem heap dump, sem log da aplicação
# - Processo simplesmente desaparece
# - Evidência: dmesg, /var/log/kern.log, journalctl -k

# Para distinguir:
# 1. Checar dmesg: "Killed process <pid> (java)"
# 2. Exit code: SIGKILL = exit code 137 (128 + 9)
# 3. systemd: systemctl status java-app → "signal: killed"
```

---

## 8. War Stories

### 8.1 O Bug que Não Era da Aplicação

**Contexto:** JVM crashando aleatoriamente (1-2 vezes por semana) com SIGSEGV. Stack trace diferente a cada crash — impossível identificar padrão.

**hs_err analysis:**
```
# Problematic frame:
# V  [libjvm.so+0x1234567]  G1CollectedHeap::collect+0x234
# ↑ V = JVM internal code!

# Signal
SIGSEGV em endereços de memória variáveis
```

**Investigação:**
```bash
# Verificar erros de hardware
mcelog --daemon --client  # machine check exceptions
sudo edac-util -s 4       # EDAC (memory error detection)
# Output: "1 Uncorrectable Error" na semana anterior
```

**Root cause:** Memória RAM com erro de hardware (ECC não corrigível). O GC, ao mover objetos, ocasionalmente escrevia ou lia de páginas com erro de hardware → SIGSEGV aleatório em código da JVM.

**Fix:** Substituição do módulo de RAM. Zero crashes depois.

**Lição:** Crashes com `V` no frame e padrão aleatório → suspeite de hardware antes de código.

---

## 9. Lab Prático

**Exercícios:**
1. Execute `CrashSimulator 1` (StackOverflow) e analise a stack trace
2. Execute `CrashSimulator 2` com `-Xmx64m -XX:+HeapDumpOnOutOfMemoryError` e analise o heap dump com Eclipse MAT
3. Execute `CrashSimulator 3` e analise o hs_err gerado com `analyze_hs_err.py`
4. Use `jhsdb jstack --pid <pid>` em uma JVM ao vivo — note a diferença vs `jstack`
5. Use `jhsdb jmap --pid <pid> --heap` — interprete o output de heap summary

---

## 10. Leitura Canônica

- **OpenJDK Serviceability Guide:** wiki.openjdk.org/display/HotSpot/Serviceability+in+HotSpot
- **Troubleshooting Guide for Java SE 21:** docs.oracle.com/en/java/javase/21/troubleshoot/
- **hs_err file format documentation:** Troubleshooting Guide, capítulo "Crash"
- **Brendan Gregg — Systems Performance** — capítulo sobre OOM analysis
- **jhsdb documentation:** docs.oracle.com/en/java/javase/21/docs/specs/man/jhsdb.html

---

## 11. Auto-Avaliação

1. O que significa um frame com `V` no hs_err e o que você deve suspeitar?
2. Por que um OOM Kill do Linux não gera hs_err?
3. Qual a diferença entre `jstack` e `jhsdb jstack` e quando cada um é necessário?
4. Como você calcula a memória total esperada de uma JVM com `-Xmx4g`?
5. O que os registradores RAX e RIP no hs_err revelam sobre o crash?

<details>
<summary>Gabarito</summary>

1. `V` indica código interno da JVM (libjvm.so ou equivalente) — não código Java compilado pelo JIT, nem código JNI. Quando o crash ocorre em código JVM interno, as suspeitas são: (a) bug no runtime da JVM (verifique se há bug report no OpenJDK), (b) erro de hardware (especialmente se crashes são aleatórios e sem padrão de stack), (c) corrupção de heap por código nativo (JNI que escreve fora dos bounds e corrompe estruturas internas da JVM).

2. OOM Kill é um SIGKILL enviado pelo kernel Linux. SIGKILL não pode ser interceptado, bloqueado ou ignorado por nenhum processo — é a única forma garantida de matar um processo. O signal handler da JVM (que gera hs_err) é registrado para SIGSEGV, SIGBUS, SIGFPE — sinais que indicam erros do processo e permitem handler. SIGKILL não permite handler, então o processo é terminado imediatamente pelo kernel sem oportunidade de escrever hs_err ou heap dump.

3. `jstack <pid>`: usa a API Java (JVMTI/Attach API) para solicitar um thread dump da JVM em execução — a JVM coopera gerando e retornando os dados. Funciona apenas com JVM rodando normalmente. `jhsdb jstack`: usa o Serviceability Agent (SA), que entende as estruturas internas da JVM em baixo nível — pode analisar processos em estados problemáticos (deadlocados, com memory corruption) onde a JVM não consegue responder via API normal. Também funciona com core dumps (processo já morto).

4. Memória total da JVM ≈ Xmx (heap Java) + Metaspace (padrão: ilimitado, tipicamente 200-500MB) + Direct Memory (padrão: Xmx) + Code Cache (JIT compiled code, tipicamente 100-300MB) + JVM overhead (threads, struct internas, ~50-100MB). Para `-Xmx4g`: total pode ser 4g + 0.5g + 0.5g + 0.3g + 0.1g ≈ 5.4-6GB. Containers devem ter memory limit ≥ 6GB para `-Xmx4g`. Use `-XX:NativeMemoryTracking=summary` para ver o detalhamento real.

5. **RIP** (Register Instruction Pointer = PC): endereço da instrução que estava executando no momento do crash. Você pode cruzar esse endereço com o output de `Instructions: (pc=...)` no hs_err para ver a instrução exata, e com o Problematic Frame para saber qual método Java foi compilado para esse endereço. **RAX**: registrador de uso geral — frequentemente contém o receiver object ou valor de retorno de chamada anterior. Se RAX=0x0 e o crash foi `mov [RAX+offset]`, confirma null pointer dereference. Se RAX contém endereço inválido, pode indicar objeto corrompido ou bug de use-after-free.

</details>
