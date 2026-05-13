# Módulo 2.6.2 — async-profiler Avançado

## 1. Motivação

O módulo 2.3.4 usou async-profiler em modo `alloc` básico. Mas async-profiler é um canivete suíço: modo `wall` revela onde as threads realmente ficam paradas (não só onde consomem CPU), modo `lock` identifica qual código causa contention de monitor, e modo `perf` combina eventos de hardware (cache misses, branch mispredictions) com stack traces Java.

A diferença entre um profiler básico e async-profiler avançado é a diferença entre "o problema está nesta função" e "o problema acontece especificamente quando o cache L2 erra neste loop interno".

---

## 2. Modelo Mental

```
Modos de sampling do async-profiler:

  cpu       → SIGPROF a cada N Hz: amostras onde a thread CONSOME CPU
               (não captura I/O wait, sleep, park)
  
  wall      → Amostra TODAS as threads (running + blocked) com clock wall
               (revela idle time, I/O waits, lock waits)
  
  alloc     → AsyncGetCallTrace na slow path do TLAB
               (onde estão sendo feitas alocações; 0 overhead no fast path)
  
  lock      → Instrumenta ObjectMonitor.enter/exit
               (quais monitors causam contenção e quem espera)
  
  perf      → perf_event_open() para hardware PMU:
               -e L1-dcache-load-misses (cache misses de L1 dados)
               -e branch-misses (predições errôneas de branch)
               -e LLC-load-misses (cache misses de último nível)
               -e cycles (cycles consumidos — mais preciso que SIGPROF)
```

---

## 3. Mecânica Interna

### 3.1 AsyncGetCallTrace vs SafepointSampling

Profilers tradicionais (VisualVM, JConsole) amostravam apenas em **safepoints** — onde a JVM considerava seguro parar. Isso causa **safepoint bias**: o profiler super-amostrava loops que tinham safepoints e sub-amostrava loops tight (sem safepoints).

async-profiler usa `AsyncGetCallTrace`, uma API não-documentada do HotSpot que captura stack trace em **qualquer ponto** — mesmo no meio de instruções JIT-compiladas. Resultado: zero safepoint bias.

```bash
# Safepoint bias em ação (profiler antigo):
# Loop sem safepoint (tight loop JIT):    aparece 5% no profiler
# Loop com I/O (tem safepoints):          aparece 95% no profiler
# Realidade: inversão completa!

# async-profiler com -e cpu: vê corretamente o tight loop como quente
```

### 3.2 Wall-clock mode: threads bloqueadas também são amostradas

```bash
# -t: amostrar TODAS as threads (default: só running)
./profiler.sh -e wall -t -d 30 -f wall.html <pid>

# Output: threads que passam tempo em:
#   java/lang/Thread.sleep        → intencionalmente dormindo
#   sun/nio/ch/EPollSelectorImpl  → aguardando I/O de socket
#   java/util/concurrent/locks/LockSupport.park → aguardando lock/semáforo
#   ForkJoinPool.scan             → worker FJP sem trabalho (idle)
```

**Caso de uso chave:** se você não sabe por que seu sistema está lento e CPU está baixa, wall-clock revela que as threads estão bloqueadas em lock, I/O, ou sleep.

### 3.3 Lock profiling: identificar monitores quentes

```bash
# Profiling de lock contention:
./profiler.sh -e lock -d 30 -f lock.html <pid>

# Output: quais synchronized blocks / ReentrantLock.lock() causam mais
# thread-time em espera. Mostra:
#   - Stack trace do waiter (quem espera)
#   - Stack trace do lock holder (quem segura)
#   - Tempo médio de espera por lock
```

### 3.4 Perf events (hardware PMU)

```bash
# Requer: perf_event_paranoid ≤ 1
# sudo sysctl -w kernel.perf_event_paranoid=1

# Cache misses de L1:
./profiler.sh -e L1-dcache-load-misses -d 30 -f l1miss.html <pid>

# Branch mispredictions:
./profiler.sh -e branch-misses -d 30 -f branches.html <pid>

# Cycles consumidos (mais preciso que SIGPROF):
./profiler.sh -e cycles -d 30 -f cycles.html <pid>

# Combinar múltiplos eventos (async-profiler 2.x):
./profiler.sh -e cpu,alloc -d 30 -f combined.html <pid>
```

### 3.5 Formatos de output

```bash
# Flamegraph HTML (default): interativo, zoom, search
-f app.html

# JFR format: abre no JMC, permite análise temporal
-f app.jfr -o jfr

# Collapsed stacks (para análise programática):
-f app.txt -o collapsed

# SVG (estático, para reports):
-f app.svg

# Filtrar por thread name:
--filter "http-nio-*"         # só threads do servidor HTTP

# Filtrar por stack frame:
./profiler.sh -e cpu ... | grep "parse" # filtra offline
```

### 3.6 Differential Flamegraph

Comparar dois profiles para identificar regressões:

```bash
# Baseline:
./profiler.sh -e cpu -d 30 -f baseline.txt -o collapsed app-v1.pid

# Nova versão:
./profiler.sh -e cpu -d 30 -f new.txt -o collapsed app-v2.pid

# Diff (usando script do Brendan Gregg):
./difffolded.pl baseline.txt new.txt | ./flamegraph.pl > diff.svg
# Verde = melhorou, Vermelho = piorou
```

---

## 4. Observar

### Leitura de flamegraph

```
Largura do frame = tempo total gasto naquela função
Altura = profundidade da pilha (mais alto = mais específico)
Cor = geralmente aleatória (semântica no differential)

Flamegraph de CPU:
- Frames largos no topo = código que consome CPU diretamente
- Frames largos no meio = código que chama muitas funções caras
- Frames JVM (amarelos): interpreter, C1/C2 compiler, GC
- Frames nativos (verdes): código C/C++ da JVM ou bibliotecas

Flamegraph de Alloc:
- Frames largos = onde objetos são criados
- Buscar por: ArrayList.grow, StringBuilder.append, String.format
```

### Diferenciando CPU vs Wall

```
CPU flamegraph largo, Wall flamegraph estreito → problema de CPU real
CPU flamegraph estreito, Wall flamegraph largo → problema de I/O ou lock
Ambos largos na mesma parte → problema confirmado em ambas dimensões
```

---

## 5. Medir

### Script de profiling padronizado

```bash
#!/bin/bash
# profile_app.sh - Profile completo em 4 dimensões
PID=$1
DURATION=${2:-60}
PREFIX=${3:-"profile-$(date +%Y%m%d-%H%M%S)"}

echo "Profiling PID=$PID por ${DURATION}s..."

# 1. CPU (onde está consumindo CPU)
./profiler.sh -e cpu -d $DURATION -f "${PREFIX}-cpu.html" $PID &
CPU_PID=$!

# 2. Wall (onde está gastando tempo total)
./profiler.sh -e wall -t -d $DURATION -f "${PREFIX}-wall.html" $PID &
WALL_PID=$!

# 3. Alloc (onde está alocando objetos)
./profiler.sh -e alloc -d $DURATION -f "${PREFIX}-alloc.html" $PID &
ALLOC_PID=$!

# 4. Lock (onde está esperando por monitores)
./profiler.sh -e lock -d $DURATION -f "${PREFIX}-lock.html" $PID &
LOCK_PID=$!

wait $CPU_PID $WALL_PID $ALLOC_PID $LOCK_PID

echo "Profiles gerados:"
ls -lh ${PREFIX}-*.html
```

---

## 6. Tuning do Profiler

### Frequência de sampling

```bash
# Default: 100 Hz (1 sample por 10ms)
# Alta frequência: mais preciso, mais overhead
-i 1ms    # 1000 Hz — overhead ~1-2%, muito mais resolução
-i 100ms  # 10 Hz   — overhead <0.1%, menos resolução

# Para detecção de hotspot: 100 Hz é suficiente
# Para análise de microbenchmark: 1ms (1000 Hz)
```

### Thread filtering

```bash
# Focar só em threads de trabalho (excluir GC, JIT):
--filter "thread-pool-*,http-*,worker-*"

# Excluir threads do profiler mesmo:
--filter "!Async-profiler-*"
```

### Profiling em container Docker

```bash
# Problema: perf_event_open() pode ser bloqueado por seccomp
# Solução: usar --cap-add=SYS_PTRACE e --security-opt seccomp=unconfined
docker run --cap-add=SYS_PTRACE \
    --security-opt seccomp=unconfined \
    -v /path/to/async-profiler:/profiler \
    myapp

# Ou usar modo itimer (sem perf_event):
./profiler.sh -e itimer -d 30 -f profile.html <pid>
# itimer = SIGPROF-based, funciona sem permissões especiais mas tem safepoint bias
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Apenas profiling de CPU

```bash
# ERRADO: só -e cpu quando sistema está lento com CPU baixa
./profiler.sh -e cpu -d 30 ...
# Resultado: flamegraph vazio ou mostrando apenas idle

# CORRETO: sempre começar com wall para identificar ONDE o tempo vai
./profiler.sh -e wall -t -d 30 ...
```

### Anti-pattern 2: Profiling por tempo muito curto

```bash
# ERRADO: 5 segundos pode não capturar padrões intermitentes
./profiler.sh -e cpu -d 5 ...

# CORRETO: mínimo 60s para workloads com variação; 300s para padrões raros
./profiler.sh -e cpu -d 300 ...
```

### Anti-pattern 3: Profiling sem carga real

```bash
# ERRADO: profiling em JVM idle ou com traffic sintético muito simples
# Resultado: flamegraph mostra overhead do próprio benchmark, não o app

# CORRETO: aplicar carga realista antes e durante profiling
# Uso com k6/wrk rodando ao mesmo tempo:
wrk -t8 -c100 -d300s http://localhost:8080/api &
./profiler.sh -e cpu -d 300 -f prod-profile.html <pid>
```

### Anti-pattern 4: Ignorar frames de infraestrutura

```bash
# Flamegraph com 70% de tempo em Spring/Hibernate/Netty
# → pode ser normal! Compare com versão boa do mesmo sistema

# Flamegraph de um sistema saudável é a baseline
# Diferenças da baseline = onde investigar
```

---

## 8. War Stories

### "alloc profiling revelou um bug de 6 meses"

Uma API REST alocava 4 GB de objetos por segundo — inesperado para uma API simples. CPU estava em 30%, mas GC pausava 200ms a cada 2 segundos. Profiling com `-e alloc` revelou:

```
95% das alocações em: com.fasterxml.jackson.databind.ObjectMapper.writeValueAsString
  ← StringWriter (8KB buffer inicial sempre realocado)
  ← CharBuffer (16KB para cada serialização)
  ← ObjectMapper criado por requisição (não era singleton!)
```

`ObjectMapper` não era thread-safe e havia sido colocado como instância local para "evitar problemas de concorrência". Cada request criava um novo ObjectMapper — um objeto pesado que aloca internamente buffers grandes.

Fix: usar `ObjectMapper` como singleton configurado com `copy()` por request se necessário. Alocações caíram de 4 GB/s para 50 MB/s. GC pauses eliminadas.

### "wall-clock mode encontrou o gargalo em 10 minutos"

Um sistema de processamento de eventos tinha throughput 10× menor que o esperado. CPU em 15%, I/O em 5%, memória OK. O engenheiro passou 2 semanas otimizando algoritmos sem resultado.

Wall-clock profile mostrou 83% das threads em `java.util.concurrent.locks.ReentrantReadWriteLock$WriteLock.lock()`. Uma cache de configurações atualizava com write lock a cada evento — bloqueando todos os readers (event processors) por 50ms durante a atualização.

Fix: cache imutável com CAS swap (copy-on-write). Throughput subiu 8×. Tempo de diagnóstico com async-profiler wall: 10 minutos. Sem o profiler: semanas.

---

## 9. Lab Prático

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.locks.*;
import java.util.stream.*;

/**
 * Lab: Aplicação com hotspots visíveis em diferentes modos de profiling
 *
 * Compile: javac AsyncProfilerLab.java
 * Run:     java AsyncProfilerLab &
 *          # Depois: ./profiler.sh -e cpu  -d 30 -f cpu.html  <pid>
 *          #         ./profiler.sh -e wall -d 30 -f wall.html <pid>
 *          #         ./profiler.sh -e alloc -d 30 -f alloc.html <pid>
 *          #         ./profiler.sh -e lock -d 30 -f lock.html <pid>
 */
public class AsyncProfilerLab {
    
    static final int N_THREADS = 8;
    static final Object SHARED_MONITOR = new Object();
    static volatile boolean running = true;
    
    // ── Hotspot 1: CPU — computação pesada ───────────────────────────────
    static double cpuHotspot() {
        double result = 0;
        for (int i = 1; i <= 100_000; i++) {
            result += Math.sqrt(i) * Math.log(i);
        }
        return result;
    }
    
    // ── Hotspot 2: Alloc — criação de objetos desnecessária ──────────────
    static String allocHotspot(int id) {
        List<String> parts = new ArrayList<>();
        for (int i = 0; i < 100; i++) {
            parts.add("item-" + id + "-" + i);  // String concatenation em loop!
        }
        return String.join(",", parts);  // String.format seria pior ainda
    }
    
    // ── Hotspot 3: Lock — contention em monitor compartilhado ────────────
    static long lockHotspot(long value) {
        synchronized (SHARED_MONITOR) {
            // Lock desnecessariamente granular
            try { Thread.sleep(1); } catch (InterruptedException e) {}
            return value * 2;
        }
    }
    
    // ── Hotspot 4: I/O Wait — simula I/O bloqueante ──────────────────────
    static void ioHotspot() throws Exception {
        Thread.sleep(5);  // simula I/O — visível em wall, não em cpu
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== async-profiler Lab ===");
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Iniciando threads de carga...");
        System.out.println("Use async-profiler nos modos: cpu, wall, alloc, lock");
        System.out.println("Pressione Ctrl+C para parar.\n");
        
        // Registra shutdown hook para encerrar limpo
        Runtime.getRuntime().addShutdownHook(new Thread(() -> running = false));
        
        // Workers com mix de hotspots
        List<Thread> threads = new ArrayList<>();
        for (int t = 0; t < N_THREADS; t++) {
            final int threadId = t;
            Thread worker = new Thread(() -> {
                long counter = 0;
                while (running) {
                    try {
                        switch (threadId % 4) {
                            case 0 -> cpuHotspot();
                            case 1 -> allocHotspot(threadId);
                            case 2 -> lockHotspot(counter++);
                            case 3 -> ioHotspot();
                        }
                    } catch (Exception e) {
                        Thread.currentThread().interrupt();
                    }
                }
            }, "worker-" + t);
            threads.add(worker);
            worker.start();
        }
        
        System.out.println("Threads ativas: " + threads.size());
        System.out.println("Hotspots por thread:");
        System.out.println("  worker-0: CPU (Math.sqrt/log loop)");
        System.out.println("  worker-1: Alloc (ArrayList + String concat)");
        System.out.println("  worker-2: Lock (synchronized com sleep)");
        System.out.println("  worker-3: I/O Wait (Thread.sleep)");
        System.out.println("\nExpectativas por modo:");
        System.out.println("  cpu  → worker-0 dominante");
        System.out.println("  alloc → worker-1 dominante");
        System.out.println("  lock → worker-2 dominante");
        System.out.println("  wall → worker-2 e worker-3 (blocked time)");
        
        for (Thread t : threads) t.join();
    }
}
```

**Roteiro do Lab:**
1. Inicie `AsyncProfilerLab` em background
2. Execute cada modo de profiling por 30 segundos
3. Compare os flamegraphs — cada um deve mostrar um hotspot diferente dominante
4. Tente adicionar um 5º worker com um hotspot de false sharing (módulo 2.5.4) e veja como aparece no perf mode

---

## 10. Leitura Canônica

- **async-profiler GitHub** (github.com/async-profiler/async-profiler) — documentação oficial e changelogs
- **Brendan Gregg** — "Flame Graphs" (brendangregg.com/flamegraphs.html) — inventor da técnica, exemplos extensos
- **Nitsan Wakart** — série de posts sobre AsyncGetCallTrace e safepoint bias
- **JEP 435** — Async Profiling API (proposta de padronizar AsyncGetCallTrace)

---

## 11. Auto-Avaliação

1. O que é safepoint bias e por que async-profiler não sofre dele?
2. Quando você usaria `-e wall` em vez de `-e cpu`?
3. Como o modo `lock` difere do modo `wall` para detectar contention?
4. Por que profiling de curta duração (< 30s) pode ser enganoso?
5. O que um flamegraph de alocação "largo em ArrayList.grow" indica?

<details>
<summary>Gabarito</summary>

1. Safepoint bias: profilers baseados em safepoints só amostram quando a JVM está num safepoint. Loops tight sem safepoints aparecem sub-representados; código com safepoints frequentes aparece super-representado. async-profiler usa `AsyncGetCallTrace` que captura em qualquer ponto da execução, eliminando esse viés.

2. Use `-e wall` quando a CPU está baixa mas o sistema está lento — indica que as threads estão bloqueadas (I/O, locks, sleep) em vez de consumindo CPU. Wall amostras threads em qualquer estado; cpu amostras apenas threads em execução.

3. Modo `lock` instrumenta especificamente a entrada/saída de monitores Java (synchronized e ReentrantLock) e mede tempo de espera. Modo `wall` mostra onde as threads passam tempo (incluindo lock waits) mas sem separar qual lock específico. Lock mode dá detalhes mais granulares sobre *qual* monitor é o gargalo.

4. Workloads têm variação temporal: picos de GC, JIT warmup, padrões periódicos de carga. 30s pode capturar apenas um estado transitório. Problemas intermitentes (ex: GC pause a cada 5 minutos) precisam de sessões longas para aparecer com frequência estatisticamente significativa.

5. `ArrayList.grow` aparece quando listas são criadas sem capacidade inicial suficiente e precisam realocar o array interno múltiplas vezes à medida que crescem. Indica: (a) listas criadas com `new ArrayList()` sendo preenchidas com muitos elementos — usar `new ArrayList<>(estimatedSize)` eliminaria as realocações; ou (b) muitas listas sendo criadas e descartadas rapidamente.

</details>
