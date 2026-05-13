# Módulo 2.2.3 — Safepoints: Anatomia, Bias e Como Minimizar STW Oculto

> **Pré-requisitos:** módulos 1.2.1 (Mapa da JVM), 1.3.1 (GC Foundations), 2.2.1 (Bytecode)
> **Tempo estimado:** 5 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um serviço de trading tinha SLO de p99.9 ≤ 5ms. GC logs mostravam apenas pauses de G1 de máximo 8ms — acima do SLO, mas não dramaticamente. Análise de JFR mostrava p99.9 real de 45ms.

A diferença de 37ms não aparecia nos logs de GC. Onde estava?

```bash
# Output de -XX:+PrintSafepointStatistics (JDK 11 - deprecated; JDK 17+ via -Xlog:safepoint)
# Vmop: operação que requereu safepoint
# Sync: tempo para sincronizar todas as threads (esperar no safepoint)
# Cleanup: tempo de limpeza pós-operação
# Vmop: tempo da operação em si

          vmop              [threads: total initially_running wait_to_block]
41.123: RevokeBias            [  12          2              0   ]  [sync: 0 cleanup: 0 vmop: 1]
47.891: G1Evacuation          [  12          1              0   ]  [sync: 3 cleanup: 1 vmop: 22]
52.456: RevokeBias            [  12          3              0   ]  [sync: 28 cleanup: 0 vmop: 0]  ← 28ms!
```

O `RevokeBias` com 28ms de sync — uma operação de revogação de biased locking — estava causando pauses de stop-the-world invisíveis nos logs de GC. A JVM tinha 3 threads "inicialmente rodando" que demoraram 28ms para chegar ao safepoint.

Por quê 28ms? Uma das threads estava em um loop nativo (JNI) processando dados de mercado. Loops nativos não têm pontos de safepoint embutidos — a thread executa até retornar ao código Java. Durante esse tempo, **todas as outras threads ficam esperando no safepoint**.

Safepoints são o mecanismo de coordenação global da JVM. Cada operação que requer "mundo parado" — GC, deoptimização, revogação de biased locking, heap dump, thread dump — passa por um safepoint. Entender safepoints é essencial para diagnosticar latência inexplicável.

> 📚 **Fonte primária:** Aleksey Shipilëv — "Safepoints: Meaning, Side Effects and Overheads" (2015, blog.shipilev.net); OpenJDK source `hotspot/src/share/vm/runtime/safepoint.cpp`; JEP 312 (Thread-Local Handshakes).

---

## 2. Modelo mental

### 2.1 O que é um safepoint

Um **safepoint** é um ponto no código onde a JVM sabe exatamente o estado de cada thread: quais referências de objeto estão em registradores, quais estão no stack, qual é o PC (program counter). Com esse conhecimento, a JVM pode fazer operações globais com segurança.

```
Thread em execução:
    método A → método B → método C
                           ↑ safepoint aqui (entre instruções)
    A JVM conhece exatamente:
    - Quais objetos estão no stack de A e B
    - Quais estão em registradores salvos em C
    - Quais variáveis locais são referências vs primitivos
    → GC pode examinar/mover objetos com segurança
```

### 2.2 O protocolo de safepoint

```
JVM quer executar operação global (ex: GC):

1. JVM sinaliza: "ir para safepoint" (VM thread)
   ↓
2. Cada thread Java chega ao próximo safepoint e PARA
   Thread em código compilado: polling page → SIGSEGV → salta para handler
   Thread bloqueada (sleep, I/O, synchronized): já está "em safepoint"
   Thread em código nativo: sinalizada; para quando RETORNAR ao Java
   ↓
3. VM thread confirma: todas as threads estão no safepoint (SYNC completo)
   ↓
4. VM thread executa a operação (ex: GC, deoptimização)
   ↓
5. VM thread libera: "safepoint terminou"
   ↓
6. Todas as threads retomam execução
```

**Tempo total de Stop-The-World = Sync time + Operation time + Cleanup time**

O **sync time** é o tempo esperando threads chegarem ao safepoint. Este é o tempo oculto que não aparece nos logs de GC (que reportam apenas o operation time).

### 2.3 Time-to-safepoint (TTSP)

O tempo para uma thread chegar ao safepoint depende do código que está executando:

| Situação da thread | TTSP | Razão |
|-------------------|------|-------|
| Bloqueada (sleep/wait/I/O) | ~0 | Já está em safepoint |
| Em código interpretado | ~uma instrução | Verifica safepoint a cada instrução |
| Em código C1/C2 compilado | ~uma iteração de loop | Polls inseridos em back-edges |
| Em código nativo (JNI) | Até sair do nativo | Sem poll no código nativo |
| Em loop sem back-edge | Depende do JIT | JIT pode omitir polls em loops curtos |

---

## 3. Mecânica interna

### 3.1 O mecanismo de polling

O HotSpot usa uma **polling page** para sinalizar safepoints de forma eficiente:

```c
// Em código compilado (C1/C2), o JIT insere instruções de poll:
// x86_64:
mov rax, [rip + poll_page_addr]  // lê da polling page

// Quando safepoint NÃO está ativo: polling page está mapeada → leitura normal (0 custo)
// Quando safepoint ESTÁ ativo: JVM desmapeia (ou protege) a polling page
//   → a instrução gera page fault (SIGSEGV no Linux)
//   → signal handler da JVM captura o SIGSEGV
//   → a thread vai para o safepoint handler
```

**Custo em estado normal:** uma leitura de memória em cache L1 (~1 ciclo). Praticamente zero.

**Custo quando safepoint é ativado:** page fault → context switch para kernel → JVM signal handler → suspensão da thread. Mas isso ocorre apenas durante safepoints, que são eventos raros.

### 3.2 Onde polls são inseridos

O JIT C2 insere safepoint polls:

1. **Back-edges de loops:** no final de cada iteração de loop (o mais importante)
2. **Retornos de método:** antes de retornar
3. **Opcionalmente:** entre instruções em código muito longo

> ⚠️ **Armadilha crítica — Loops counted:** O JIT **pode omitir** o poll em loops com contador de iterações pequeno conhecido em compile time. Um loop `for (int i = 0; i < 10; i++)` pode não ter poll. Isso raramente importa. Mas loops com contadores grandes (`for (int i = 0; i < N; i++)` onde N é desconhecido) sempre têm poll.

### 3.3 Thread-Local Handshakes (JEP 312, JDK 10+)

Antes do JEP 312, toda operação que precisava de "mundo parado" parava **todas** as threads, mesmo se precisasse apenas de uma.

Com Thread-Local Handshakes, a JVM pode parar **uma única thread** para operações específicas:
- Deoptimização de um único método
- Stack sampling para profilers
- Revogação de biased locking (parcialmente)

```
Antes (pre-JDK 10): Operação em thread 3 → parar threads 1, 2, 3, 4, 5
Depois (JDK 10+):   Operação em thread 3 → parar apenas thread 3
```

Isso reduziu significativamente o impacto de deoptimizações e profiling em sistemas com muitas threads.

### 3.4 Operações que requerem safepoint global

Mesmo com Thread-Local Handshakes, algumas operações ainda requerem parar todas as threads:

| Operação | Por quê requer safepoint global |
|----------|--------------------------------|
| GC (marca/compacta) | Precisa ver todos os root objects de todas as threads |
| Deoptimização em massa | Invalidar compiled code requer consistência global |
| Heap dump | Snapshot consistente requer mundo parado |
| Thread dump (jstack) | Snapshot de todos os stacks |
| Class redefinition (JDWP) | Mudança de bytecode requer consistência |
| RevokeBias (pre-JDK 15) | Revogação global de biased locking |
| Heap inspection | `jmap -histo` |

### 3.5 Safepoint bias em benchmarks

O **safepoint bias** é um problema específico de benchmarking: se o profiler coleta amostras apenas em safepoints, ele vê mais amostras de código que tem mais safepoints — não necessariamente de código que executa mais.

```
Thread executing:
  [hot loop - sem poll - 95% do tempo] [método auxiliar - com poll - 5% do tempo]
                                        ↑
                                Safepoint pode ocorrer aqui
                                Profiler via safepoints só vê este 5%

Resultado: profiler reporta método auxiliar como hot — ERRADO
```

**Solução:** usar async-profiler, que usa `perf_events` do Linux (SIGPROF ou perf_event_open) para amostrar em qualquer ponto — sem safepoint bias.

```bash
# async-profiler: sem safepoint bias
./profiler.sh -e cpu -d 30 -f cpu_profile.html <pid>

# jstack/JFR via JVM: COM safepoint bias — menos representativo
```

---

## 4. Como observar (instrumentação)

### 4.1 Logs de safepoint (JDK 21)

```bash
# JDK 17+ (substituiu -XX:+PrintSafepointStatistics):
java -Xlog:safepoint=info:file=safepoint.log:time,uptime \
  -jar app.jar

# Output de exemplo:
# [2.341s][info][safepoint] Safepoint "G1CollectForAllocation", Time since last: 1234560 ns, Reaching safepoint: 234 ns, At safepoint: 15678901 ns, Total: 15913461 ns
# [5.892s][info][safepoint] Safepoint "Deoptimize", Time since last: 3551000 ns, Reaching safepoint: 8934 ns, At safepoint: 456 ns, Total: 9390 ns

# Componentes:
# "Reaching safepoint": tempo de sync (TTSP de threads lentas)
# "At safepoint": tempo da operação
# "Total": impacto total do safepoint
```

```bash
# Ver TODOS os safepoints detalhados:
java -Xlog:safepoint*=trace:file=safepoint_trace.log:time,uptime \
  -jar app.jar
```

### 4.2 JFR para safepoints

```bash
jcmd <pid> JFR.start duration=60s filename=safepoints.jfr settings=profile

# No JMC: aba "JVM Internals" → "VM Operations"
# Eventos: jdk.SafepointBegin, jdk.SafepointStateSynchronization, jdk.SafepointEnd
```

```java
// Análise programática de safepoints via JFR API:
try (RecordingFile rf = new RecordingFile(Path.of("safepoints.jfr"))) {
    Map<String, LongSummaryStatistics> byOperation = new HashMap<>();
    
    rf.readAllEvents().stream()
        .filter(e -> e.getEventType().getName().equals("jdk.SafepointStateSynchronization"))
        .forEach(e -> {
            String op = e.getString("operation");
            long syncNs = e.getLong("totalTimeToReachSafepoint");
            byOperation.computeIfAbsent(op, k -> new LongSummaryStatistics())
                       .accept(syncNs / 1_000_000);  // ms
        });
    
    byOperation.entrySet().stream()
        .sorted((a, b) -> Double.compare(b.getValue().getMax(), a.getValue().getMax()))
        .forEach(e -> System.out.printf("%-30s: max=%dms, avg=%.1fms, count=%d%n",
            e.getKey(), (long)e.getValue().getMax(),
            e.getValue().getAverage(), e.getValue().getCount()));
}
```

### 4.3 Identificando threads lentas para chegar ao safepoint

```bash
# Habilitar log de threads que demoram para chegar ao safepoint:
java -Xlog:safepoint+cleanup=info \
     -Xlog:safepoint+statistics=info \
  -jar app.jar

# JDK 21: identificar thread específica que atrasa o safepoint
java -Xlog:safepoint=debug:file=sp.log \
  -jar app.jar

# Grep por "spin" — threads que estão spinando esperando outras
grep "spinning" sp.log
```

---

## 5. Como medir corretamente

### 5.1 Calculando o impacto real de safepoints

O impacto de um safepoint em p99 depende de:
1. **Frequência**: quantos safepoints por segundo
2. **Duração total**: sync time + operation time
3. **Distribuição**: se ocorrem em rajadas ou uniformemente

```python
# Análise de impacto de safepoints em percentis
import re
import numpy as np

def parse_safepoint_log(log_path):
    """Extrai duração total de safepoints do log -Xlog:safepoint=info"""
    pattern = r'Total: (\d+) ns'
    durations = []
    with open(log_path) as f:
        for line in f:
            m = re.search(pattern, line)
            if m:
                durations.append(int(m.group(1)) / 1e6)  # ms
    return durations

durations = parse_safepoint_log('safepoint.log')
arr = np.array(durations)

print(f"Safepoints: {len(arr)}")
print(f"Total STW: {arr.sum():.1f} ms")
print(f"p50: {np.percentile(arr, 50):.3f} ms")
print(f"p99: {np.percentile(arr, 99):.3f} ms")
print(f"MAX: {arr.max():.3f} ms")
print(f"Safepoints > 10ms: {(arr > 10).sum()}")
print(f"Taxa: {len(arr) / (arr.sum() / 1000):.1f} safepoints/s durante STW")
```

### 5.2 Distinguindo tempo de GC de tempo de safepoint

```
Total latência de pausa = GC pause + safepoint overhead

GC pause (reportado nos logs de GC):
  -Xlog:gc → "Pause Young" ou "Pause Full"
  Inclui apenas o operation time do safepoint de GC

Safepoint overhead adicional:
  = sync time (esperar threads chegarem)
  + outros safepoints não-GC (Deoptimize, RevokeBias, etc.)

Para medir o overhead total:
  Usar -Xlog:safepoint=info e somar "Total" de TODOS os safepoints
  Comparar com o que é reportado nos logs de GC
  A diferença é o safepoint overhead oculto
```

---

## 6. Tuning & decisões

### 6.1 Reduzindo time-to-safepoint

**Problema: thread em código nativo lento**

A thread que mais frequentemente atrasa safepoints é aquela em código JNI/nativo. Soluções:
- Minimize o tempo em código nativo sem retornar ao Java
- Se o código nativo é longo, use `VM_LEAF_FUNCTION` ou `JavaThread::*_native` wrappers que sinalizam a JVM (avançado)
- Evite blocking calls longas em JNI; use calls assíncronas com callbacks

**Problema: loops countados otimizados sem poll**

```java
// PROBLEMA: JIT pode omitir poll em loops muito específicos
// Na prática raramente ocorre em código de usuário
// Mais comum em código de runtime

// SOLUÇÃO: adicionar método de checkpoint se suspeitar
while (processNextBatch()) {
    Thread.yield();  // força ponto de safepoint a cada iteração
}
```

**Problema: revogação de biased locking (pre-JDK 15)**

Em JDK < 15, biased locking causava RevokeBias safepoints frequentes em código com locks contentados. Solução: desabilitar biased locking.

```bash
# JDK 11-14: desabilitar biased locking se causar muitos safepoints
java -XX:-UseBiasedLocking -jar app.jar

# JDK 15+: biased locking deprecated (default false)
# JDK 18+: biased locking removido (JEP 374)
# Não é necessário configurar em JDK 21
```

### 6.2 Configurações relevantes para safepoints em JDK 21

| Flag | Default | Efeito |
|------|---------|--------|
| `-XX:GuaranteedSafepointInterval` | 1000ms (JDK < 15), 0 (JDK 15+) | Intervalo mínimo entre safepoints forçados |
| `-XX:+UseThreadLocalHandshakes` | true (JDK 10+) | Thread-local handshakes para deopt |
| `-XX:SafepointTimeoutDelay` | 10000ms | Log thread que demora para chegar ao safepoint |
| `-XX:+SafepointTimeout` | false | Ativar logging de threads lentas |

```bash
# Habilitar log de threads que demoram ao safepoint:
java -XX:+SafepointTimeout \
     -XX:SafepointTimeoutDelay=500 \
  -jar app.jar
# Logará stack trace de threads que demoram mais de 500ms para chegar ao safepoint
```

### 6.3 ZGC e Shenandoah: safepoints minimalistas

GCs de baixa pausa minimizam o tempo de safepoint movendo a maior parte do trabalho para fases concorrentes:

| GC | Safepoints de GC | TTSP típico |
|----|-----------------|------------|
| G1 | Múltiplos por coleta (Young + Mixed) | 1-10ms |
| ZGC | Apenas 2 por ciclo (begin/end de relocação) | < 1ms |
| Shenandoah | Apenas para init-mark e final-mark | < 1ms |

Mesmo com ZGC/Shenandoah, safepoints não-GC (deoptimização, heap dump) ainda ocorrem.

---

## 7. Anti-patterns & armadilhas

### 7.1 Confiar apenas nos logs de GC para medir STW

Os logs de GC reportam o tempo da operação de GC, mas não o sync time (tempo para todas as threads chegarem ao safepoint). Em sistemas com threads JNI lentas, o sync time pode ser a parte dominante do STW total.

```bash
# INCOMPLETO: só mostra operation time
-Xlog:gc

# COMPLETO: mostra sync + operation + cleanup
-Xlog:safepoint=info:file=sp.log
```

### 7.2 Profilers baseados em safepoints em código de produção

JVisualVM e o profiler do IntelliJ (com configuração padrão) usam safepoints para coletar stack traces. Além do safepoint bias (resultado errado), cada sample adiciona um safepoint, aumentando a frequência de STW — o profiler está afetando o que está medindo.

**Sempre usar async-profiler em produção** — ele usa `perf_events` sem safepoints.

### 7.3 `Thread.sleep(0)` vs `Thread.yield()` vs safepoint

```java
// Thread.sleep(0): NÃO garante safepoint (comportamento não especificado)
// Thread.yield():  garante checagem de safepoint + permite que outros threads executem
// Thread.onSpinWait(): spin wait hint para CPU (não é safepoint)
```

### 7.4 `-XX:GuaranteedSafepointInterval` em JDK antigo

Em JDK < 15, havia um safepoint forçado a cada 1 segundo (padrão `GuaranteedSafepointInterval=1000`). Em JDK 15+, isso foi removido (agora é 0 — sem forçamento periódico). Aplicações migradas de JDK 8 para JDK 21 podem ver comportamento diferente em safepoints.

---

## 8. Casos reais / war stories

### 8.1 O safepoint invisível que quebrava SLO de trading

O caso descrito na Seção 1. Adicionalmente: após descobrir a causa (thread JNI em loop longo), a solução foi reestruturar o processamento JNI para retornar ao Java a cada 1 ms, em vez de processar batches de 100ms de uma vez.

```java
// ANTES: batch de 100ms no JNI — uma thread blocava safepoints por 100ms
nativeProcessBatch(1_000_000);  // 100ms de JNI

// DEPOIS: mini-batches — retorna ao Java a cada ~1ms
for (int i = 0; i < 1000; i++) {
    nativeProcessMini(1_000);  // ~0.1ms de JNI, retorna ao Java
    // Ponto de safepoint disponível aqui
}
```

TTSP máximo caiu de 28ms para < 1ms. p99.9 do serviço caiu de 45ms para 6ms.

### 8.2 O profiler que mentiu sobre o hot path

Um time estava otimizando um serviço de serialização. O profiler JVisualVM mostrava que 60% do tempo estava em `JsonParser.readValue()`. O time passou duas semanas otimizando o parser Jackson.

Um colega rodou async-profiler:
```
60% → StringBuffer.append()  (loop de concatenação de strings — hot path real)
25% → JsonParser.readValue()
15% → outros
```

O código de concatenação de strings estava em um loop tight sem safepoint poll — o JIT havia otimizado agressivamente, omitindo polls. O profiler baseado em safepoints só via o código que tinha polls (JsonParser) — o loop otimizado era invisível.

Corrigir o loop de concatenação (StringBuilder pré-alocado) reduziu o tempo total em 55%.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Observar e quantificar o impacto de safepoints em latência de aplicação, distinguindo sync time de operation time.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Ferramentas: jcmd, -Xlog:safepoint, async-profiler
Tempo esperado: 75 minutos
```

### 9.3 Aplicação com safepoints variados

```java
// SafepointLab.java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class SafepointLab {
    static volatile boolean stop = false;
    static AtomicLong latencySum = new AtomicLong();
    static AtomicLong latencyCount = new AtomicLong();
    
    // Thread que simula JNI lento (sem safepoint por 50ms)
    static Thread nativeSimulator() {
        return new Thread(() -> {
            while (!stop) {
                // Simula código nativo sem safepoint por 50ms
                long start = System.nanoTime();
                while (System.nanoTime() - start < 50_000_000L) {
                    // Spin sem Thread.yield() — simula loop JNI
                    // Em código real JNI, a JVM não pode inserir polls
                    Math.sqrt(Math.random()); // previne otimização total
                }
            }
        }, "jni-simulator");
    }
    
    // Thread que mede latência de uma operação simples
    static Thread latencyMeasurer() {
        return new Thread(() -> {
            while (!stop) {
                long t0 = System.nanoTime();
                // Operação trivial — qualquer latência > 1ms é STW
                try { Thread.sleep(1); } catch (InterruptedException e) { break; }
                long elapsed = System.nanoTime() - t0;
                latencySum.addAndGet(elapsed);
                latencyCount.incrementAndGet();
            }
        }, "latency-measurer");
    }
    
    public static void main(String[] args) throws Exception {
        boolean withJniSimulator = args.length > 0 && args[0].equals("with-jni");
        
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Modo: " + (withJniSimulator ? "COM JNI lento" : "SEM JNI lento"));
        
        Thread measurer = latencyMeasurer();
        measurer.start();
        
        Thread jni = null;
        if (withJniSimulator) {
            jni = nativeSimulator();
            jni.start();
        }
        
        // Forçar safepoints com heap dumps periódicos
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
        scheduler.scheduleAtFixedRate(() -> {
            try {
                // Operação que requer safepoint global
                java.lang.management.ManagementFactory
                    .getThreadMXBean().getAllThreadIds();
            } catch (Exception e) { /* ok */ }
        }, 1, 1, TimeUnit.SECONDS);
        
        // Rodar por 30 segundos
        Thread.sleep(30_000);
        stop = true;
        scheduler.shutdown();
        if (jni != null) jni.join(1000);
        measurer.join(1000);
        
        long count = latencyCount.get();
        double avgMs = latencySum.get() / (double) count / 1e6;
        System.out.printf("Amostras: %d | Latência avg: %.2fms%n", count, avgMs);
        System.out.printf("(esperado sem STW: ~1.0ms, STW causa aumento)%n");
    }
}
```

### 9.4 Procedimento

```bash
javac SafepointLab.java

# Teste 1: sem JNI lento
java -Xlog:safepoint=info:file=sp_normal.log:uptime \
     -Xmx256m \
     SafepointLab

# Teste 2: com JNI lento
java -Xlog:safepoint=info:file=sp_jni.log:uptime \
     -Xmx256m \
     SafepointLab with-jni

# Analisar diferença nos logs:
grep "Reaching safepoint" sp_normal.log | awk -F': ' '{print $NF}' | sort -n | tail -5
grep "Reaching safepoint" sp_jni.log | awk -F': ' '{print $NF}' | sort -n | tail -5
```

### 9.5 Critérios de sucesso

1. No teste sem JNI: sync time máximo < 5ms
2. No teste com JNI: sync time máximo próximo de 50ms (tempo do spin)
3. A latência média do measurer deve ser maior no teste com JNI
4. Identificar corretamente no log qual thread causa o atraso (via -XX:+SafepointTimeout)

---

## 10. Leitura adicional canônica

1. **Aleksey Shipilëv — "Safepoints: Meaning, Side Effects and Overheads" (2015)**
   - https://shipilev.net/blog/2015/safepoints/ — A análise mais completa e rigorosa disponível. Obrigatória.

2. **JEP 312 — Thread-Local Handshakes**
   - https://openjdk.org/jeps/312 — Design e motivação dos handshakes por thread.

3. **JEP 374 — Deprecate and Disable Biased Locking**
   - https://openjdk.org/jeps/374 — Remoção de biased locking e impacto em safepoints.

4. **Gil Tene — "Understanding Pause Times" (QCon 2012)**
   - Distinção entre GC pause e safepoint overhead. Ainda relevante em 2024.

5. **Brendan Gregg — "async-profiler" (GitHub)**
   - https://github.com/async-profiler/async-profiler — Documentação do profiler sem safepoint bias.

6. **OpenJDK — safepoint.cpp**
   - `hotspot/src/share/vm/runtime/safepoint.cpp` — Source do mecanismo de safepoint.

---

## 11. Auto-avaliação

**Questão 1 — Diagnóstico:**
Um sistema tem p99 de 80ms mas os logs de GC mostram pauses máximas de 15ms. Você suspeita de safepoints. Que informação adicional você coleta, e onde no output você encontraria a explicação para os 65ms de diferença?

**Questão 2 — Mecanismo:**
Explique por que uma thread em código JNI pode atrasar todos os outros threads da JVM, mesmo que a JVM queira executar um GC.

**Questão 3 — Por que:**
Por que profilers que usam safepoints têm "safepoint bias"? Em que tipo de código o bias é mais severo? Por que async-profiler não sofre desse problema?

**Questão 4 — O que aconteceria se:**
Um desenvolvedor coloca um `Thread.sleep(100)` dentro de um loop que antes estava spinando (sem safepoint). Como isso afeta: (a) o TTSP dessa thread durante safepoints, (b) o throughput do loop, (c) o impacto em outras threads que estavam esperando por safepoints?

**Questão 5 — Projeto:**
Você tem um serviço com SLO de p99 ≤ 10ms. O sistema usa JNI para processamento de dados em batches de 200ms. Descreva: (a) por que esse design viola o SLO mesmo com GC pausas de 5ms, (b) como você diagnosticaria isso em produção, e (c) como você reestruturaria o código JNI para respeitar o SLO sem sacrificar throughput.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
Coletar: `-Xlog:safepoint=info:file=sp.log`. No output, verificar o campo "Reaching safepoint" (ou "Time since last" / "Total") para cada safepoint. Os 65ms de diferença estão no sync time — o tempo que as threads demoram para chegar ao safepoint antes da operação GC começar. Este tempo é STW real (usuários esperam) mas não aparece nos logs de GC. Também verificar safepoints não-GC (Deoptimize, RevokeBias, etc.) que podem contribuir adicionalmente.

**Q2:**
O protocolo de safepoint exige que TODAS as threads Java estejam em um ponto de safepoint conhecido antes da operação começar (para que a JVM saiba o estado exato de todas as referências). Uma thread em código JNI não tem instrução de poll inserida pelo JIT — o código nativo é opaco para a JVM. A JVM sinaliza à thread JNI que o safepoint foi requisitado, mas precisa ESPERAR que a thread termine o código nativo e retorne ao Java antes de poder registrá-la como "em safepoint". Durante essa espera, todas as outras threads que já chegaram ao safepoint ficam suspensas — aguardando a thread JNI. O sync time inclui esse wait.

**Q3:**
O safepoint bias ocorre porque o profiler baseado em safepoints coleta amostras apenas em momentos onde a JVM pode parar com segurança — que são exatamente os pontos onde há instrução de poll (back-edges de loops, retornos de método). Código que executa muito rápido entre polls (ex: loop compilado tight com poucas iterações, ou código com polls infrequentes) aparece sub-representado. Código com muitos polls aparece sobre-representado. O bias é mais severo em loops otimizados pelo C2 onde os polls são infrequentes ou omitidos. async-profiler usa `perf_events` (signal SIGPROF ou `perf_event_open`) que pode interromper a thread EM QUALQUER PONTO da execução — incluindo dentro de loops sem poll — sem necessidade de safepoint.

**Q4:**
(a) TTSP dessa thread: com `Thread.sleep(100)`, a thread fica bloqueada na syscall de sleep. Threads bloqueadas estão implicitamente em "safepoint" — a JVM as conta como prontas imediatamente. TTSP ≈ 0ms, versus potencialmente muitos ms antes. (b) Throughput do loop: reduzido. O thread agora dorme 100ms por iteração. Se antes fazia 1.000 iterações/segundo, agora faz ~10/segundo (se a operação em si é rápida). (c) Impacto em outras threads: dramaticamente reduzido. O sync time do safepoint agora é próximo de zero para essa thread, permitindo que GC e deoptimizações ocorram sem atrasar as outras.

**Q5:**
(a) O design viola o SLO porque durante o processamento JNI de 200ms, qualquer GC que precise de safepoint global tem sync time de até 200ms — o tempo que a thread JNI leva para retornar ao Java. Esse sync time é adicionado ao p99 de TODAS as outras requisições. Com GC a cada, digamos, 2 segundos, e sync time de 200ms, o p99 de um sistema com 100 req/s inclui múltiplos eventos de 200ms+. (b) Diagnóstico: `-Xlog:safepoint=info` mostraria "Reaching safepoint: ~200000000 ns" (200ms) nos GC safepoints. `-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=50` logaria a stack trace da thread JNI problemática. (c) Reestruturação: dividir o batch de 200ms em mini-batches de ~1ms cada, retornando ao Java entre eles. `for (int i = 0; i < 200; i++) { nativeProcessChunk(chunk_1ms); /* ponto de safepoint aqui */ }`. Throughput total do JNI permanece o mesmo (200ms de trabalho JNI por batch), mas o TTSP máximo cai para ~1ms (tempo de um mini-batch). O p99 agora é dominado pela latência de GC (~5ms) + mini-batch (~1ms) = ~6ms, abaixo do SLO de 10ms.

</details>
