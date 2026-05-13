# Módulo 3.3.3 — GC Pause Analysis Profunda: Safepoints e TTSP

## 1. Motivação

Você vê no GC log: `Pause Young (Normal) 45ms`. Mas o P99 de latência da sua aplicação é 200ms. Onde estão esses 155ms extras?

A resposta frequente é **Time-To-Safepoint (TTSP)** — o tempo que a JVM espera todas as threads chegarem ao safepoint ANTES de o GC começar. O GC log mostra apenas o tempo DO pause, não o tempo esperando para pausar. Em aplicações com threads em loops longos ou código JNI, o TTSP pode ser maior que o próprio GC.

Este módulo ensina a medir o tempo real de pausa end-to-end, dissecar safepoints, e usar `-Xlog:safepoint` para encontrar os culpados.

---

## 2. Modelo Mental

```
Timeline de uma GC Pause (do ponto de vista da aplicação):

Thread App 1: ────────────────────────|PAUSA|──────────────────
Thread App 2: ─────────────────────────────|PAUSA|────────────
Thread App 3: ────────────────────────────────|PAUSA|─────────
Thread GC:    ──────────────[WAIT SAFEPOINT]──[WORK]──────────
                            ↑                 ↑      ↑
                      GC request          GC start  GC end
                      
                            ←TTSP→←────GC Duration────→
                            ↑
                      o que você NÃO vê no GC log normal
                      
GC log mostra apenas a duração DO work — não o TTSP!
Pausa real percebida pela aplicação = TTSP + GC Duration
```

---

## 3. Mecânica Interna

### 3.1 Como Funcionam os Safepoints

```
Safepoint: estado onde o estado da thread é completamente conhecido
           pela JVM (registradores, stack, referências de heap)

Mecanismo de chegada ao safepoint:
  1. JVM seta flag global: safepoint_requested = true
  2. Threads verificam essa flag em "polling points":
     - Entre bytecodes (no interpreter)
     - Em back-edges de loops (JIT insere poll)
     - Antes de retornar de método JNI
     - Em chamadas de método (call sites)
  3. Quando thread detecta flag → vai para "safe state"
  4. Thread em safepoint: bloqueada, heap não está mudando

Polling point em x86 (gerado pelo JIT):
  test %eax, [safepoint_page_address]
  ; se JVM quer safepoint, protege a página → SIGSEGV
  ; handler de SIGSEGV bloqueia a thread no safepoint

Threads que NÃO precisam de polling:
  - Thread bloqueada em I/O → já está segura
  - Thread em código nativo (JNI) → aguarda retorno
  - Thread em sleep/wait → já está segura
```

### 3.2 Causas de TTSP Alto

```
1. LOOP LONGO SEM SAFEPOINT POLL
   O JIT pode otimizar loops removendo polls (inlining agressivo)
   Loops com contagem: compilado em counted loops → poll removido!
   
   // Este loop pode não ter poll (counted loop otimizado)
   for (int i = 0; i < 1_000_000; i++) {
       soma += array[i];
   }
   
   Fix: -XX:+UseCountedLoopSafepoints (JDK 11+, custo ~1-2% throughput)

2. JNI CALL LONGA
   Thread em código nativo não pode ser forçada ao safepoint
   JVM espera o retorno → TTSP = duração da chamada JNI
   
3. CÓDIGO COM EXCEÇÃO EM LOOP
   try/catch em loop pode criar "uncommon trap" bloated code
   
4. DEOPTIMIZATION STORM
   Muitas deoptimizations simultâneas geram safepoints frequentes
```

### 3.3 Anatomia do Log de Safepoint

```
-Xlog:safepoint=debug:file=safepoint.log:time,uptime

Formato:
[0.512s] Safepoint "G1CollectForAllocation", Time since last: 1234567 ns, 
         Reaching safepoint: 15234 ns, Cleanup: 234 ns, At safepoint: 45123456 ns

Campos:
  Time since last:     intervalo entre safepoints
  Reaching safepoint:  = TTSP — tempo esperando todas as threads
  Cleanup:             overhead interno da JVM
  At safepoint:        tempo do trabalho real (GC duration, etc.)

Safepoint reasons comuns:
  G1CollectForAllocation     → Young GC
  G1PauseRemark              → G1 Remark (Concurrent Marking)
  G1PauseCleanup             → G1 Cleanup
  CGC_Operation              → Concurrent GC related
  Deoptimize                 → JIT deoptimization
  RevokeBias                 → biased locking revocation
  PrintThreads               → jstack/thread dump!
  FindDeadlocks              → jstack com deadlock check
  HeapDumper                 → jmap -dump / jcmd dump
```

### 3.4 Safepoint Bias em Profilers

```
Profilers baseados em safepoint (JVisualVM, JProfiler antigo):
  - Amostram threads APENAS em safepoints
  - Safepoints ocorrem em locais específicos do código
  - Loops CPU-intensivos SEM safepoint → nunca amostrados!
  - Resultado: profiler mostra método chamador, não o loop quente

async-profiler resolve isso:
  - Usa AsyncGetCallTrace (não precisa de safepoint)
  - Amostras em qualquer ponto de execução
  - Loops quentes corretamente identificados
  
Exemplo de safepoint bias:
  JProfiler mostra: "processData() 80% do tempo"
  async-profiler mostra: "innerLoop() 80% do tempo"
  innerLoop() é chamado por processData() mas nunca tem safepoint poll
  → profiler com safepoint sempre aponta para o chamador
```

---

## 4. Observar

### 4.1 Habilitando Logging Completo

```bash
# Logging completo para diagnóstico de safepoints
-Xlog:safepoint=debug:file=safepoint.log:time,uptime,level,tags
-Xlog:safepoint+cleanup=debug:file=safepoint.log:time,uptime

# GC log com timestamps para correlacionar
-Xlog:gc*:file=gc.log:time,uptime,level,tags

# Para counted loops (JDK 11+)
-XX:+UseCountedLoopSafepoints
-XX:LoopStripMiningIter=1000  # poll a cada 1000 iterações do loop
```

### 4.2 Detectar Threads Causando TTSP Alto

```bash
# JDK 11+: identificar qual thread atrasou o safepoint
-Xlog:safepoint+thread=debug:file=safepoint.log

# Output exemplo:
# [safepoint,thread] Thread "worker-3" took 45ms to reach safepoint
# [safepoint,thread] Thread "worker-3" in state: _thread_in_native
```

### 4.3 jcmd Safepoint Statistics

```bash
# Durante execução
jcmd <pid> VM.info | grep -A5 "Safepoint"

# Diagnóstico de hotspot
jcmd <pid> Compiler.codelist | grep -i "loop"
```

---

## 5. Medir

### 5.1 Analisador de Safepoint Log

```python
#!/usr/bin/env python3
# safepoint_analyzer.py
# Uso: python3 safepoint_analyzer.py safepoint.log

import re
import sys
from collections import defaultdict
from statistics import mean, median, stdev, quantiles

def parse_safepoint_log(filename):
    events = []
    
    # Padrão do log JDK 11+
    pattern = re.compile(
        r'\[(\d+\.\d+)s\].*Safepoint "(\w+)".*'
        r'Reaching safepoint: (\d+) ns.*'
        r'At safepoint: (\d+) ns'
    )
    
    with open(filename) as f:
        for line in f:
            m = pattern.search(line)
            if m:
                events.append({
                    'time': float(m.group(1)),
                    'reason': m.group(2),
                    'ttsp_ns': int(m.group(3)),
                    'work_ns': int(m.group(4)),
                })
    
    return events

def analyze(events):
    if not events:
        print("Nenhum evento de safepoint encontrado.")
        return
    
    # Agrega por reason
    by_reason = defaultdict(list)
    for ev in events:
        by_reason[ev['reason']].append(ev)
    
    # TTSP global
    all_ttsp = [e['ttsp_ns'] / 1e6 for e in events]  # ms
    all_work = [e['work_ns'] / 1e6 for e in events]
    all_total = [t + w for t, w in zip(all_ttsp, all_work)]
    
    print(f"\n{'='*60}")
    print(f"ANÁLISE DE SAFEPOINTS — {len(events)} eventos")
    print(f"{'='*60}")
    
    print(f"\n{'TTSP (Time-To-Safepoint)':}")
    print(f"  Mediana:  {median(all_ttsp):.2f}ms")
    print(f"  P99:      {quantiles(all_ttsp, n=100)[98]:.2f}ms")
    print(f"  Máximo:   {max(all_ttsp):.2f}ms")
    
    # Identifica TTSP alto (>10ms)
    high_ttsp = [e for e in events if e['ttsp_ns'] > 10_000_000]
    if high_ttsp:
        print(f"\n⚠️  TTSP > 10ms: {len(high_ttsp)} ocorrências")
        reasons = defaultdict(int)
        for e in high_ttsp:
            reasons[e['reason']] += 1
        for r, cnt in sorted(reasons.items(), key=lambda x: -x[1]):
            print(f"  {r}: {cnt}x")
    
    print(f"\n{'Por Reason':}")
    print(f"{'Reason':<35} {'Count':>6} {'TTSP P99':>10} {'Work P99':>10} {'Total P99':>10}")
    print(f"{'-'*75}")
    
    for reason, evs in sorted(by_reason.items(), key=lambda x: -len(x[1])):
        ttsp_ms = [e['ttsp_ns'] / 1e6 for e in evs]
        work_ms = [e['work_ns'] / 1e6 for e in evs]
        total_ms = [t + w for t, w in zip(ttsp_ms, work_ms)]
        
        p99_ttsp = quantiles(ttsp_ms, n=100)[98] if len(ttsp_ms) > 1 else ttsp_ms[0]
        p99_work = quantiles(work_ms, n=100)[98] if len(work_ms) > 1 else work_ms[0]
        p99_total = quantiles(total_ms, n=100)[98] if len(total_ms) > 1 else total_ms[0]
        
        flag = "⚠️ " if p99_ttsp > 5 else "  "
        print(f"{flag}{reason:<33} {len(evs):>6} {p99_ttsp:>9.1f}ms {p99_work:>9.1f}ms {p99_total:>9.1f}ms")

if __name__ == '__main__':
    filename = sys.argv[1] if len(sys.argv) > 1 else 'safepoint.log'
    events = parse_safepoint_log(filename)
    analyze(events)
```

---

## 6. Tuning

### 6.1 Reduzir TTSP em Counted Loops

```bash
# JDK 11+: força poll em counted loops
-XX:+UseCountedLoopSafepoints

# Controla frequência do poll dentro do loop
-XX:LoopStripMiningIter=1000   # default: 0 (desabilitado)
# Com 1000: poll a cada 1000 iterações
# Tradeoff: mais polls = menor TTSP, mas overhead de throughput ~1-2%

# JDK 17+: habilitado por padrão com configuração razoável
```

### 6.2 Reduzir Frequência de Safepoints

```bash
# Biased locking (deprecated JDK 15, removido JDK 21)
# Cada revogação de bias = safepoint!
# JDK 15+: -XX:-UseBiasedLocking (desabilita para evitar safepoints)

# Revogações em massa de bias eram comuns em pools de threads
# Solução moderna: Virtual Threads + ReentrantLock (sem biased locking)
```

### 6.3 Diagnóstico de Thread em JNI

```java
// Identifique chamadas JNI longas com JFR
// Evento: jdk.NativeMethodSample (com -XX:+EnableJVMCI)
// Ou: instrumente com timestamps antes/depois de chamadas JNI críticas

// Wrapper para medir JNI call duration
public class JNITimingWrapper {
    private static final long SLOW_JNI_THRESHOLD_NS = 10_000_000; // 10ms
    
    public static int wrappedNativeCall(int arg) {
        long start = System.nanoTime();
        int result = nativeMethod(arg); // a chamada JNI
        long elapsed = System.nanoTime() - start;
        
        if (elapsed > SLOW_JNI_THRESHOLD_NS) {
            // log ou JFR custom event
            System.err.printf("Slow JNI: %.1fms%n", elapsed / 1e6);
        }
        return result;
    }
    
    private static native int nativeMethod(int arg);
}
```

---

## 7. Anti-Patterns

### 7.1 Thread Dumps em Produção sem Considerar Safepoints

```bash
# jstack força um safepoint → pausa todas as threads!
# Em aplicações com TTSP alto, um jstack pode causar pausa de segundos

# RUIM: jstack em loop para diagnóstico
while true; do jstack <pid> >> threads.log; sleep 1; done

# MELHOR: async-profiler wall mode (sem safepoint)
./profiler.sh -e wall -d 10 -f threads.html <pid>

# OU: JFR thread dump event (overhead controlado)
jcmd <pid> JFR.start duration=10s settings=profile filename=profile.jfr
```

### 7.2 Ignorar Safepoint Bias em Análise de Profiler

```
Sintoma: profiler diz que método A é o gargalo,
         mas otimizar A não melhora latência

Causa: A é apenas o ponto de safepoint mais próximo do loop quente B
       B não tem safepoints → nunca amostrado

Diagnóstico: comparar flamegraph de profiler com safepoint
             vs flamegraph do async-profiler
```

---

## 8. War Stories

### 8.1 O jstack que Derrubou a Produção

**Contexto:** Engenheiro tentando diagnosticar lentidão em produção. Rodou `jstack <pid>` em loop a cada 2 segundos por 5 minutos.

**O que aconteceu:** Cada `jstack` é um safepoint `PrintThreads`. A aplicação tinha threads em loops de processamento (counted loops, sem `UseCountedLoopSafepoints`). TTSP = 800ms por `jstack`. Com `jstack` a cada 2 segundos, a aplicação estava em safepoint 40% do tempo.

**Resultado:** Sistema que já estava lento ficou ainda mais lento. Alertas de SLA dispararam. Diagnóstico piorou o problema.

**Lição:** Use async-profiler ou JFR para diagnóstico não-invasivo. Nunca faça `jstack` em loop em produção sem entender o TTSP.

### 8.2 O Counted Loop de 3 Segundos

**Contexto:** Serviço de relatórios com P99 de 3 segundos inexplicáveis. GC logs mostravam pausas < 50ms. Nenhuma I/O aparente.

**Diagnóstico:**
```bash
-Xlog:safepoint=debug
# Output:
# Reaching safepoint: 2987654321 ns  ← 2.9 SEGUNDOS de TTSP!
# Reason: G1CollectForAllocation
```

**Root cause:** Thread de relatório fazia:
```java
for (long i = 0; i < reportData.size(); i++) {
    aggregator.process(reportData.get(i));
}
```
Loop de `long` com > 10M iterações. JIT compilou como counted loop sem poll. Quando GC foi solicitado, JVM esperou o loop terminar.

**Fix:**
```bash
-XX:+UseCountedLoopSafepoints -XX:LoopStripMiningIter=1000
```
P99 caiu de 3 segundos para 60ms.

---

## 9. Lab Prático

```java
// SafepointLab.java
// Run com:
// java -Xlog:safepoint=debug:file=safepoint.log:time,uptime \
//      -Xlog:gc:file=gc.log:time,uptime \
//      -Xmx256m SafepointLab

public class SafepointLab {
    static volatile long blackhole;
    
    public static void main(String[] args) throws Exception {
        System.out.println("Safepoint Lab");
        System.out.println("Observe safepoint.log para TTSP");
        
        // Thread com counted loop longo (causa TTSP alto)
        Thread longLoopThread = Thread.ofPlatform().name("long-loop").start(() -> {
            while (true) {
                // Loop longo sem safepoint poll natural
                long sum = 0;
                for (long i = 0; i < 100_000_000L; i++) {
                    sum += i;
                }
                blackhole = sum;
            }
        });
        
        // Thread causando alocações (dispara GC → safepoint)
        Thread allocThread = Thread.ofPlatform().name("allocator").start(() -> {
            while (true) {
                try {
                    // Aloca para pressionar GC
                    byte[] arr = new byte[1024 * 1024]; // 1MB
                    blackhole = arr.length;
                    Thread.sleep(50);
                } catch (InterruptedException e) {
                    break;
                }
            }
        });
        
        // Mede latência percebida pela aplicação
        Thread latencyMonitor = Thread.ofPlatform().name("latency-monitor").start(() -> {
            long[] histogram = new long[1001]; // 0-1000ms buckets
            
            while (true) {
                long start = System.nanoTime();
                try { Thread.sleep(1); } catch (InterruptedException e) { break; }
                long elapsed = (System.nanoTime() - start) / 1_000_000; // ms
                
                int bucket = (int) Math.min(elapsed, 1000);
                histogram[bucket]++;
                
                // Report a cada 10 segundos
                long total = 0;
                for (long c : histogram) total += c;
                if (total % 5000 == 0 && total > 0) {
                    long cumulative = 0;
                    for (int i = 0; i <= 1000; i++) {
                        cumulative += histogram[i];
                        if (i == 10 || i == 50 || i == 100 || i == 500 || i == 1000) {
                            System.out.printf("Latency P%.1f: %dms%n",
                                100.0 * cumulative / total, i);
                        }
                    }
                }
            }
        });
        
        Thread.sleep(60_000); // 60 segundos
        System.out.println("\nLab completo. Analise safepoint.log");
        System.exit(0);
    }
}
```

**Experimentos:**
1. **Sem flag:** Observe TTSP alto (>100ms) correlacionado com Young GC
2. **Com `-XX:+UseCountedLoopSafepoints`:** TTSP deve cair drasticamente
3. Correlacione timestamps do `safepoint.log` com `gc.log`

---

## 10. Leitura Canônica

- **Alexey Ragozin — Safepoints: Meaning, Side Effects and Overheads** (blog.ragozin.info)
- **Gil Tene — Understanding Java GC** (foco em TTSP, QCon talk)
- **OpenJDK:** `src/hotspot/share/runtime/safepoint.cpp`
- **JEP 312** — Thread-Local Handshakes (JDK 10, reduz escopo de safepoints)
- **-Xlog:safepoint** documentation: JDK Logging System

---

## 11. Auto-Avaliação

1. Por que o GC log mostra "Pause 10ms" mas a aplicação experimenta 500ms de latência?
2. O que é um "counted loop" e por que ele pode não ter safepoint polls?
3. Por que `jstack` pode piorar um sistema já com problemas de latência?
4. Qual a diferença entre Thread-Local Handshakes (JEP 312) e safepoints globais?
5. Como async-profiler evita o safepoint bias dos profilers tradicionais?

<details>
<summary>Gabarito</summary>

1. O GC log mostra apenas a duração do trabalho DO GC. Antes disso, há o TTSP — tempo esperando todas as threads chegarem ao safepoint. Se uma thread está em um counted loop sem poll, o TTSP pode ser centenas de milissegundos. A pausa percebida = TTSP + GC Duration.

2. Um "counted loop" é um loop com limite de iterações conhecido em tempo de compilação (tipicamente `for (int i = 0; i < N; i++)`). O JIT pode otimizar esses loops removendo safepoint polls, assumindo que loops curtos terminam rapidamente. Com N grande (milhões de iterações), a thread fica "presa" sem ponto de safepoint por muito tempo.

3. `jstack` implementa o safepoint reason `PrintThreads` — força safepoint global, pausando todas as threads. Em sistemas com TTSP alto (threads em loops longos, JNI), cada `jstack` pode causar pausa de segundos. Em loop, isso agrava o problema que está sendo diagnosticado.

4. Thread-Local Handshakes (JEP 312) permite que a JVM execute operações em uma thread específica sem parar TODAS as threads. Por exemplo, deoptimizar apenas a thread A sem forçar B, C, D a um safepoint. Safepoints globais ainda existem para operações que precisam de consistência global (GC, heap dump), mas muitas operações foram convertidas para handshakes.

5. async-profiler usa `AsyncGetCallTrace`, uma API JVM que permite obter o stack trace de uma thread em qualquer ponto — não apenas em safepoints. Implementado via signal SIGPROF enviado para threads, que interrompe a thread imediatamente para capturar o stack, independente de haver um safepoint poll naquele ponto de código.

</details>
