# Módulo 1.7.2 — Hardware Awareness: CPU Caches, NUMA e False Sharing

> **Pré-requisitos:** módulo 1.7.1 (Linux e OS para JVM), 1.5.1 (JMM Foundations)
> **Tempo estimado:** 4 horas
> **Pilar:** 7 — Plataforma, OS & Hardware
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Problema real

Um `AtomicLong.incrementAndGet()` custa 3 ns em um core sem contenção. Se dois threads no mesmo processo atualizam variáveis **diferentes** que residem na mesma cache line de 64 bytes, o custo sobe para 300 ns — **100× mais lento**. O código está correto, não há race condition, não há lock, não há contenção lógica visível. A performance é catastrófica por causa de física: dois núcleos disputam o mesmo bloco de 64 bytes na hierarquia de cache.

Isso não é um bug de concorrência. É um bug de layout de memória.

### Por que isso importa

A JVM oferece uma ilusão de abstração: você escreve `long counter`, não `cache line slot 3 do Core 0`. Mas o hardware não conhece nem respeita essa abstração. A CPU opera em cache lines de 64 bytes. O protocolo MESI invalida linhas inteiras. O prefetcher lê sequências de linhas. O NUMA controller mede latência por socket, não por objeto.

A diferença de latência entre um acesso bem posicionado e um mal posicionado:

| Fonte | Latência típica | Ciclos (4GHz) |
|-------|----------------|----------------|
| Registrador | 0 ns | 0 |
| L1 Cache (32–64 KB, por core) | 1 ns | ~4 |
| L2 Cache (256 KB–1 MB, por core) | 4 ns | ~12 |
| L3 Cache (6–64 MB, compartilhado) | 20–40 ns | ~40–80 |
| RAM (DRAM, acesso local) | 60–100 ns | ~200–300 |
| RAM (DRAM, acesso NUMA remoto) | 150–300 ns | ~500–900 |

Código que opera em dados L1 vs. dados em RAM remoto pode ser **50–100× mais rápido** com o mesmo algoritmo e mesmo número de operações.

### Sintomas comuns de problemas de cache

- Throughput não escala com número de threads — escala até 2–4, depois degrada
- Latência de operação muito acima do custo teórico (3 ns → 300 ns para operações atômicas)
- `perf stat` mostra LLC-load-miss rate > 5–10%
- Flame graph CPU-on mostra tempo em stalls (não em lógica de aplicação)
- Servidor dual-socket com latência inconsistente entre requests (50th vs 99th percentile spread)
- Benchmark com 1 thread: 1B ops/s; com 8 threads: 800M ops/s (linear esperado: 8B ops/s)

### Por que aprender isso

Otimizações de algoritmo (O(log n) vs. O(n)) e de paralelismo (Amdahl's Law) têm teto definido pelo hardware. Código cache-friendly pode superar algoritmos "melhores" em coleções reais. False sharing é invisível ao profiler de CPU convencional (aparece como tempo "gasto" na instrução, não como latência do hardware). NUMA é ignorado por padrão na JVM e pode destruir a linearidade de escala esperada.

---

## 2. Fundamentos Conceituais

### Cache line

Unidade mínima de transferência entre todos os níveis da hierarquia de memória. **64 bytes** em toda arquitetura x86-64 e ARM moderna (desde ~2000). Toda operação de leitura ou escrita carrega ou invalida 64 bytes, mesmo que você acesse apenas 1 byte. Nunca se acessa um byte individual na hierarquia de cache — sempre uma cache line completa.

### MESI Protocol

Protocolo de coerência de cache. Cada cache line em cada core tem um estado:

- **M (Modified):** o core tem a única cópia válida, e ela foi modificada. Memória principal está desatualizada.
- **E (Exclusive):** o core tem a única cópia válida e é idêntica à memória principal.
- **S (Shared):** múltiplos cores têm cópia desta cache line. Todos concordam com o valor.
- **I (Invalid):** a cópia local está obsoleta e deve ser descartada antes de qualquer uso.

Transição crítica para false sharing: qualquer **escrita** força a linha para **M** no core que escreveu e para **I** em **todos os outros cores que têm a linha**. Mesmo que estejam escrevendo em bytes diferentes dentro da linha.

### False sharing

Fenômeno onde dois ou mais threads **modificam variáveis logicamente independentes** que residem na **mesma cache line física**. O MESI protocol invalida a linha inteira, forçando cada thread a recarregá-la antes de cada escrita. O custo efetivo de cada operação sobe de L1 (1 ns) para L3 ou RAM (40–100 ns).

Falso: porque não há conflito de dados.
Sharing: porque os threads compartilham, involuntariamente, a cache line.

### True sharing

Contraste com false sharing: múltiplos threads acessam **a mesma variável**. True sharing também sofre invalidação de cache line, mas é semanticamente necessário — há contenção real sobre um dado compartilhado.

### NUMA (Non-Uniform Memory Access)

Arquitetura de memória em servidores multi-socket onde cada processador (socket) tem acesso **rápido** à sua memória local e acesso **lento** (via interconexão QPI/UPI) à memória de outros sockets. O termo "não-uniforme" refere-se à latência: depende de onde o dado está fisicamente, não apenas do que está sendo lido.

### Prefetcher

Hardware que antecipa acesso à memória. Detecta padrões sequenciais e stride (ex: `array[i]`, `array[i+4]`, ...) e carrega as próximas cache lines antes que a CPU as solicite. Acesso aleatório (pointer chasing) anula o prefetcher. Acesso sequencial a arrays primitivos aproveita o prefetcher ao máximo.

### Cache-friendly vs. cache-hostile

- **Cache-friendly:** acesso sequencial, objetos pequenos, arrays primitivos, structs compactas.
- **Cache-hostile:** pointer chasing (linked lists, trees), boxing, arrays de objetos com ponteiros espalhados no heap, objetos grandes que ultrapassam L1/L2.

---

## 3. Base Teórica

### 3.1 Modelo de latência efetiva de memória

O tempo médio de acesso a memória é modelado por uma série de caches hierárquicas:

```
T_efetivo = h₁·t₁ + (1-h₁)·h₂·t₂ + (1-h₁)(1-h₂)·h₃·t₃ + (1-h₁)(1-h₂)(1-h₃)·t_RAM

Onde:
  hₙ = hit rate do nível n (0.0 a 1.0)
  tₙ = latência do nível n

Valores típicos de servidores modernos:
  h₁ ≈ 0.85–0.95  t₁ = 1 ns
  h₂ ≈ 0.90–0.95  t₂ = 4 ns
  h₃ ≈ 0.90–0.99  t₃ = 30 ns
  t_RAM = 80 ns
```

**Exemplo prático — acesso a array de 1M longs:**

Se o array cabe em L3 (8 MB):

```
T_efetivo ≈ 0.90 × 1ns + 0.09 × 4ns + 0.009 × 30ns + 0.001 × 80ns
           ≈ 0.90 + 0.36 + 0.27 + 0.08
           ≈ 1.61 ns/acesso
```

Se o array não cabe em L3 (working set > LLC):

```
T_efetivo ≈ 0.90 × 1ns + 0.09 × 4ns + 0.01 × 30ns + 0.09 × 80ns  ← h₃ cai para 0.90
           ≈ 0.90 + 0.36 + 0.30 + 7.20
           ≈ 8.76 ns/acesso  ← 5× mais lento
```

A queda de hit rate no nível mais caro da hierarquia domina o resultado. Esta é a razão pela qual working set size é uma das métricas mais importantes em performance engineering.

### 3.2 Throughput degradation com false sharing

Com N threads modificando variáveis distintas na mesma cache line:

```
Throughput_false_sharing ≈ Throughput_single_thread / N × overhead_MESI

Onde overhead_MESI inclui:
  - Invalidação da cache line em todos os outros cores
  - Round-trip via L3 ou RAM para obter a linha atual
  - Write-back da linha modificada antes de ceder

Custo por operação com false sharing: 100–300 ns (vs. 1–3 ns sem)
Degradação com 8 threads: até 800× vs. expectativa linear
```

**Cálculo de custo de invalidação:**

- Cache line ping-pong entre dois cores via L3: ~40 ns round-trip
- Via RAM (LLC miss): ~80–100 ns round-trip
- Frequência típica de incremento de contador: 1 operação por 3 ns
- Com false sharing, frequência efetiva: 1 operação por 100–300 ns
- Degradação: 33–100×

### 3.3 Análise de stride e prefetcher

O hardware prefetcher é ativado por padrões regulares:

```
Stride regular (detectado e prefetchado):
  Acesso: base + 0×8, base + 1×8, base + 2×8, ... → stride = 8 bytes

Acesso a long[] sequencialmente:
  for (int i = 0; i < array.length; i++) sum += array[i];
  
  Cada cache line carrega 8 longs. Prefetcher carrega next line antes de necessária.
  Custo amortizado: próximo de L1 latência mesmo para array maior que L1.

Acesso aleatório (não prefetchado):
  long[] arr = ...; int[] indices = shuffle(range(N));
  for (int i : indices) sum += arr[i]; 
  
  Cada acesso → cache miss potencial → RAM latency
  Para N > LLC size: custo = N × t_RAM (sem amortização)
```

**Relação stride × cache line:**

```
Cache line = 64 bytes
Para long[] (8 bytes por elemento): 8 elementos por cache line

Stride ótimo para coluna em matriz:
  int[][] matrix = new int[M][N];  // Row-major layout em Java
  
  Acesso por linha: matrix[i][j], matrix[i][j+1], ...  → stride = 4 bytes  ✓ prefetched
  Acesso por coluna: matrix[0][j], matrix[1][j], ...   → stride = N×4 bytes → L3/RAM miss
  
  Para N=1000: stride = 4000 bytes = 62,5 cache lines por acesso de coluna
```

### 3.4 NUMA: topologia e bandwidth

Em servidores dual-socket Intel Xeon (típico em produção):

```
Latência de acesso local:  ~80 ns (RAM no mesmo socket)
Latência de acesso remoto: ~150–300 ns (RAM no outro socket via UPI)
Fator NUMA: 2–3,5×

Se 50% dos acessos de memória de um thread são remotos:
  T_médio = 0.50 × 80ns + 0.50 × 250ns = 165 ns
  vs. T_local = 80 ns → 2× mais lento

Bandwidth: cada socket tem seu canal de memória
  Acesso local: até 200 GB/s (DDR5 quad-channel)
  Acesso remoto: limitado pela bandwidth da UPI (~80 GB/s total)
```

---

## 4. Funcionamento na JVM

### 4.1 Layout de objetos no heap (HotSpot)

O HotSpot aloca objetos com um cabeçalho fixo seguido de campos ordenados por tamanho decrescente (com `-XX:+CompactFields`, ativo por padrão):

```
Objeto Java — layout típico com CompressedOops ativo:

┌──────────────────────────────────────────────────┐
│ Mark word (8 bytes)                               │
│   bits: [hashcode | age | lock state | flags]    │
├──────────────────────────────────────────────────┤
│ Class pointer (4 bytes — comprimido)              │
│   klass pointer → metaspace                      │
├──────────────────────────────────────────────────┤
│ Padding para alinhamento (0–4 bytes)              │
├──────────────────────────────────────────────────┤
│ Campos (ordem: longs/doubles, ints, shorts,       │
│         bytes/booleans, references)               │
└──────────────────────────────────────────────────┘

Exemplo:
class Counter {
    volatile long value;  // offset 12 (após header de 12 bytes)
    int id;               // offset 20
    boolean active;       // offset 24
    // 7 bytes padding para alinhar próximo objeto a 8 bytes
}
Total: 32 bytes
```

**Inspecionar com JOL:**

```bash
# Java Object Layout — ferramenta essencial para hardware awareness
java -jar jol-cli.jar internals Counter

# Saída mostra:
# - offset de cada campo
# - bytes de padding adicionados
# - tamanho total do objeto
# - alignment gaps
```

### 4.2 Como false sharing acontece em objetos Java

```
class EventProcessor {
    volatile long eventsProcessed;  // offset 12 (header=12 bytes)
    volatile long errorsCount;       // offset 20
}

Cache line 1 (bytes 0–63):
 [  mark_word(8)  ][  klass(4)  ][pad(4)][  eventsProcessed(8)  ][  errorsCount(8)  ][24 livres]
 
Thread A escreve em eventsProcessed → invalida a cache line INTEIRA em Thread B's L1/L2
Thread B escreve em errorsCount    → invalida a cache line INTEIRA em Thread A's L1/L2
Ambas as threads leem/escrevem a mesma linha → MESI ping-pong constante
```

### 4.3 @Contended — mecanismo JVM

A anotação `jdk.internal.vm.annotation.@Contended` instrui o JVM a adicionar **128 bytes de padding** ao redor do campo anotado:

```
class PaddedCounter {
    @Contended volatile long value;
}

Layout real no heap:
[header: 12 bytes][pad_before: 128 bytes][value: 8 bytes][pad_after: 128 bytes]
Total: ~276 bytes por objeto

Cada instância ocupa 4–5 cache lines — mas nenhuma linha é compartilhada com outros campos hot.
```

128 bytes (em vez de 64) para cobrir CPUs que têm L1 cache lines de 128 bytes com interleaving hardware (Intel Sandy Bridge e posterior).

### 4.4 JIT e otimizações de acesso a memória

O C2 compiler aplica otimizações que interagem com a hierarquia de cache:

**Escape Analysis e Scalar Replacement:**
```
// Se o JIT detecta que um objeto não escapa do método:
Point p = new Point(x, y);   // objeto no heap
double dist = Math.sqrt(p.x*p.x + p.y*p.y);

// C2 pode eliminar a alocação e trabalhar com p.x, p.y em registradores
// → zero cache pressure para objetos locais que não escapam
```

**Eliminação de leitura redundante:**
```java
// Se field não for volatile, JIT pode cachear em registrador:
int sum = 0;
for (int i = 0; i < arr.length; i++) {
    sum += arr[i];  // JIT pode manter sum em registrador, não em memória
}
// Sem acesso à memória para sum durante o loop — totalmente em registrador

// Com volatile: CADA += é um acesso à memória com barreira
volatile int sum = 0;  // força cache flush/reload em cada operação
```

### 4.5 GC e localidade de memória

GCs copiadores (G1, ZGC, Shenandoah) movem objetos:

```
Eden allocation: objetos criados em sequência ficam adjacentes → boa localidade
                 Young gen collection compacta → mantém localidade

Old Gen promotion: objetos sobreviventes copiados para old gen
                   Podem ser copiados longe de objetos correlacionados → perda de localidade

Impacto NUMA com GC:
- Thread alocou objeto em NUMA node 0 (TLAB no node 0)
- GC thread (pode estar no node 1) move o objeto para old gen
- Objeto agora está no node 1
- Thread original (no node 0) acessa o objeto → NUMA remote access
- -XX:+UseNUMA não impede degradação de localidade após GC
```

### 4.6 Arrays no heap — contiguidade garantida

```java
// Array primitivo: 100% contíguo em memória
long[] arr = new long[1000];
// Layout: [header][length][val0][val1]...[val999]
// 1000 × 8 bytes = 8000 bytes = 125 cache lines
// Acesso sequencial: prefetcher antecipa cada próxima linha ✓

// Array de objetos: apenas referências são contíguas
Long[] arr = new Long[1000];  
// Layout: [header][length][ref0][ref1]...[ref999]
//          refs apontam para 1000 objetos Long ESPALHADOS no heap
// Cada acesso a arr[i].longValue() pode ser cache miss ✗
```

---

## 5. Ferramentas e Instrumentação

### 5.1 JOL — Java Object Layout

```bash
# Adicionar dependência:
<dependency>
    <groupId>org.openjdk.jol</groupId>
    <artifactId>jol-core</artifactId>
    <version>0.17</version>
</dependency>

# Inspecionar layout em código:
System.out.println(ClassLayout.parseClass(EventProcessor.class).toPrintable());
System.out.println(ClassLayout.parseInstance(new EventProcessor()).toPrintable());

# Ver offset de campos para calcular se estão na mesma cache line:
# offset < 64 e offset + size > 0 → na primeira cache line (bytes 0–63)
# offset >= 64 → na segunda cache line (bytes 64–127)
```

### 5.2 async-profiler — hardware counters

```bash
# Cache miss profiling (requer perf_events do kernel):
./asprof -e cache-misses -d 30 -f cache-misses.html <pid>

# LLC (Last Level Cache) load misses — o mais importante:
./asprof -e LLC-load-misses -d 30 -f llc-misses.html <pid>

# LLC store misses:
./asprof -e LLC-store-misses -d 30 -f llc-store-misses.html <pid>

# L1 data cache misses:
./asprof -e L1-dcache-load-misses -d 30 -f l1-misses.html <pid>

# Branch mispredictions:
./asprof -e branch-misses -d 30 -f branch-misses.html <pid>
```

### 5.3 perf stat — contadores globais

```bash
# Contadores de cache para o processo JVM:
perf stat -e cache-references,cache-misses,LLC-loads,LLC-load-misses \
          -e L1-dcache-loads,L1-dcache-load-misses \
          -e branch-instructions,branch-misses \
          -p <pid> sleep 10

# Saída esperada (aplicação saudável):
#  cache-misses: < 1% de cache-references
#  LLC-load-misses: < 5% de LLC-loads
#  branch-misses: < 1% de branch-instructions

# Saída indicando problema:
#  LLC-load-misses: 20%+ → problema de working set ou false sharing
```

### 5.4 numactl — topologia e controle NUMA

```bash
# Ver topologia NUMA do sistema:
numactl --hardware
# Saída:
# available: 2 nodes (0-1)
# node 0 cpus: 0-11
# node 0 size: 64432 MB
# node 1 cpus: 12-23
# node 1 size: 64508 MB
# node distances:
#   node  0   1
#     0:  10  21   ← distância 1.0 local, 2.1× remoto

# Stats NUMA por processo:
numastat -p <pid>
# Mostra: numa_hit, numa_miss, local_node, other_node
# Problema se other_node > 10% de total

# Rodar JVM restrito a 1 NUMA node:
numactl --membind=0 --cpunodebind=0 java -jar app.jar

# JVM NUMA-aware (distribui heap):
java -XX:+UseNUMA -jar app.jar
```

### 5.5 Overhead das ferramentas

| Ferramenta | Overhead em produção | Uso recomendado |
|------------|---------------------|-----------------|
| JOL (análise estática) | Zero | Desenvolvimento |
| `perf stat -p <pid>` | < 0,5% CPU | Diagnóstico pontual |
| async-profiler cache-misses | 1–3% CPU | Diagnóstico pontual |
| numastat | Zero (lê /proc) | Monitoramento contínuo |

---

## 6. Metodologia Prática

### 6.1 Diagnóstico de false sharing — processo passo a passo

```
1. SUSPEITAR: throughput com N threads < throughput com 1 thread × N
   └─ Calcular eficiência: (throughput_N / throughput_1) / N
      Se eficiência < 0.5: investigar false sharing ou lock contention

2. CONFIRMAR VIA HARDWARE COUNTERS:
   perf stat -e LLC-load-misses -p <pid> sleep 5
   └─ LLC miss rate > 5-10%: fortemente sugestivo

3. LOCALIZAR VIA PROFILER DE CACHE:
   ./asprof -e LLC-load-misses -d 30 -f misses.html <pid>
   └─ Abrir flamegraph: stacks que dominam == suspeitos de false sharing

4. CONFIRMAR VIA JOL:
   ClassLayout.parseClass(SuspectedClass.class).toPrintable()
   └─ Verificar se campos hot estão no mesmo range de 64 bytes

5. CORRIGIR com @Contended ou LongAdder

6. VALIDAR via JMH antes/depois:
   @Group("before") e @Group("after") com GroupThreads(N)
```

### 6.2 Diagnóstico de problema NUMA

```
1. VERIFICAR topologia: numactl --hardware
   └─ Há múltiplos nodes? Se não, NUMA não é problema.

2. MEDIR distribuição de memória: numastat -p <pid>
   └─ other_node > 10%: memória sendo alocada no node errado

3. VERIFICAR binding do processo: taskset -p <pid>
   └─ Processo pode rodar em qualquer core? → pode migrar entre nodes

4. DECIDIR estratégia:
   a) UseNUMA: JVM aloca TLABs por NUMA node — melhor para workloads onde
      objetos são criados e consumidos pela mesma thread
   b) numactl --membind=0 --cpunodebind=0: forçar node único —
      melhor quando o processo cabe em um node e você quer latência determinística

5. VALIDAR: numastat -p <pid> antes e depois
```

### 6.3 Fluxo de decisão para @Contended

```
Campo é escrito por múltiplos threads?
├── Não → @Contended desnecessário (leitura não causa invalidação)
└── Sim → Objeto é alocado frequentemente (em hot path)?
           ├── Sim → NÃO use @Contended (padding 128 bytes aumenta pressão de GC)
           │         → Use LongAdder, ConcurrentHashMap.compute, ou re-arquitetar
           └── Não → Campo está na mesma cache line que outros campos hot?
                      ├── Não → @Contended desnecessário
                      └── Sim → APLICAR @Contended (ou padding manual)
                                Não esquecer: -XX:-RestrictContended para código de usuário
```

---

## 7. Hands-on / Laboratório

### Cenário

Um serviço de processamento de eventos usa uma classe de estatísticas global com múltiplos contadores. Cada worker thread incrementa o contador de sua partição. O sistema tem 8 partições, 8 threads, 8 contadores. O throughput não escala além de 2–3 threads.

### ❌ Código com problema (false sharing)

```java
package com.example.cache;

// Todos os 8 contadores na mesma (ou poucas) cache lines
public class EventStats {
    // Sem @Contended: header(12) + 8 longs × 8 bytes = 76 bytes
    // Cabe em 2 cache lines — mas os primeiros 6 estão na MESMA linha!
    public volatile long p0count = 0;  // offset 12
    public volatile long p1count = 0;  // offset 20
    public volatile long p2count = 0;  // offset 28
    public volatile long p3count = 0;  // offset 36
    public volatile long p4count = 0;  // offset 44
    public volatile long p5count = 0;  // offset 52
    public volatile long p6count = 0;  // offset 60 — ainda na linha 0 (0–63)!
    public volatile long p7count = 0;  // offset 68 — linha 1 (64–127)
    // p0-p6 compartilham a cache line 0 → 7 threads em falso conflito constante
}

// Worker thread (simplificado):
public class PartitionWorker implements Runnable {
    private final EventStats stats;
    private final int partition;
    private volatile boolean running = true;

    public PartitionWorker(EventStats stats, int partition) {
        this.stats = stats;
        this.partition = partition;
    }

    @Override
    public void run() {
        // Simula processamento de eventos
        while (running) {
            processEvent();
            incrementCounter();
        }
    }

    private void processEvent() {
        // trabalho real aqui (omitido)
    }

    private void incrementCounter() {
        switch (partition) {
            case 0 -> stats.p0count++;
            case 1 -> stats.p1count++;
            // ... etc.
        }
    }
}
```

**Benchmark JMH do código ruim:**

```java
@BenchmarkMode(Mode.Throughput)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 2)
@Fork(value = 3, jvmArgs = {"-Xms128m", "-Xmx128m"})
@State(Scope.Group)
public class EventStatsBenchmark {

    EventStats stats = new EventStats();

    @Benchmark @Group("concurrent") @GroupThreads(1) public void t0() { stats.p0count++; }
    @Benchmark @Group("concurrent") @GroupThreads(1) public void t1() { stats.p1count++; }
    @Benchmark @Group("concurrent") @GroupThreads(1) public void t2() { stats.p2count++; }
    @Benchmark @Group("concurrent") @GroupThreads(1) public void t3() { stats.p3count++; }
    @Benchmark @Group("concurrent") @GroupThreads(1) public void t4() { stats.p4count++; }
    @Benchmark @Group("concurrent") @GroupThreads(1) public void t5() { stats.p5count++; }
    @Benchmark @Group("concurrent") @GroupThreads(1) public void t6() { stats.p6count++; }
    @Benchmark @Group("concurrent") @GroupThreads(1) public void t7() { stats.p7count++; }
}
```

**Resultado esperado (com false sharing):**

```
EventStatsBenchmark.concurrent   thrpt   30   42.851 ± 3.2  ops/µs
# ~42M ops/s total, ~5M ops/s por thread — muito abaixo do esperado
```

### ✅ Código corrigido

```java
package com.example.cache;

import jdk.internal.vm.annotation.Contended;

// Opção A: @Contended em cada campo
public class EventStatsContended {
    @Contended public volatile long p0count = 0;
    @Contended public volatile long p1count = 0;
    @Contended public volatile long p2count = 0;
    @Contended public volatile long p3count = 0;
    @Contended public volatile long p4count = 0;
    @Contended public volatile long p5count = 0;
    @Contended public volatile long p6count = 0;
    @Contended public volatile long p7count = 0;
    // Cada campo isolado em sua própria cache line (128 bytes de padding)
    // Tamanho total: 8 × (12 header + 128 pad + 8 value + 128 pad) ≈ 2 KB
    // Trade-off: mais memória, zero falso conflito
}

// Opção B: LongAdder (solução idiomática — usa @Contended internamente)
public class EventStatsAdder {
    private final LongAdder[] counters = new LongAdder[8];

    public EventStatsAdder() {
        for (int i = 0; i < 8; i++) {
            counters[i] = new LongAdder();
        }
    }

    public void increment(int partition) {
        counters[partition].increment();
    }

    public long getCount(int partition) {
        return counters[partition].sum();
    }
    // LongAdder usa Cell[] com @Contended — zero false sharing garantido
}

// Opção C: padding manual explícito (para código sem acesso a @Contended interno)
public class EventStatsManualPad {
    // Cada PaddedCounter ocupa ≥ 128 bytes → cache lines separadas
    static class PaddedCounter {
        long p0, p1, p2, p3, p4, p5, p6, p7; // 64 bytes antes
        volatile long value = 0;               // 8 bytes
        long q0, q1, q2, q3, q4, q5, q6, q7; // 64 bytes depois
        // Total: 136 bytes → > 2 cache lines → isolamento garantido
    }

    private final PaddedCounter[] counters = new PaddedCounter[8];

    public EventStatsManualPad() {
        for (int i = 0; i < 8; i++) counters[i] = new PaddedCounter();
    }

    public void increment(int p) { counters[p].value++; }
    public long getCount(int p) { return counters[p].value; }
}
```

**Resultado esperado após correção:**

```
EventStatsBenchmark (before): 42.851 ± 3.2 ops/µs  (false sharing)
EventStatsBenchmark (@Contended): 489.3 ± 8.7 ops/µs  (11,4× mais rápido)
EventStatsBenchmark (LongAdder): 712.4 ± 12.1 ops/µs  (16,6× mais rápido, pois 
                                                         LongAdder é lock-free e sem volatile write global)
```

### Análise comparativa

| Aspecto | Sem padding | @Contended | LongAdder |
|---------|------------|------------|-----------|
| Throughput (8 threads) | ~42M ops/µs | ~489M ops/µs | ~712M ops/µs |
| Memória por objeto | ~76 bytes | ~2 KB | ~400 bytes |
| Complexidade de uso | Nenhuma | Requer flag JVM | API simples |
| Escala com threads | Não escala | Escala linear | Escala linear |
| Contagem exata | Sim | Sim | Aproximada (sum()) |

---

## 8. Casos Reais

### Caso 1: Regressão de 4× em sistema de métricas de alta frequência

**Problema:** Após refatoração de uma classe de métricas em um sistema de trading, o throughput de processamento de eventos caiu de 2M eventos/s para 480K eventos/s.

**Sintomas:**
- CPU usage aumentou de 40% para 95% para o mesmo volume de dados
- `perf stat` mostrou LLC-load-miss rate de 22% (baseline era 2%)
- Profiler CPU-on mostrou tempo concentrado em operações de incremento de contador (que deveriam ser triviais)
- Escalar de 4 para 8 threads piorou o throughput ao invés de melhorar

**Diagnóstico:**
```bash
# LLC misses via perf:
perf stat -e LLC-load-misses,LLC-loads -p <jvm_pid> sleep 5
# LLC-load-misses: 892M  (22% miss rate)  ← anormal

# JOL para identificar layout:
java -cp jol-core.jar org.openjdk.jol.Main internals com.trade.Metrics
# Saída mostrou 6 contadores hot no offset 12–60 — mesma cache line
```

**Root cause:**
Refatoração adicionou um `errorRateCounter` e `retryCounter` ao lado dos contadores existentes de `eventsProcessed` e `eventsDropped`. A classe resultante tinha 6 contadores volatiles em 60 bytes — todos na mesma cache line. Com 6 worker threads escrevendo contadores distintos, o MESI protocol provocava invalidação constante.

**Solução:**
```java
// Antes (causando false sharing):
volatile long eventsProcessed;
volatile long eventsDropped;
volatile long errorRateCounter;   // adicionado na refatoração
volatile long retryCounter;        // adicionado na refatoração

// Depois (@Contended em campos hot):
@Contended volatile long eventsProcessed;
@Contended volatile long eventsDropped;
@Contended volatile long errorRateCounter;
@Contended volatile long retryCounter;
// Flag adicionada: -XX:-RestrictContended
```

**Impacto:** Throughput voltou a 1.95M eventos/s (97% da baseline original). LLC miss rate voltou a 1.8%.

---

### Caso 2: Escala não-linear em servidor dual-socket

**Problema:** Um serviço de search indexing tinha performance linear até 12 threads e depois começou a degradar. Com 24 threads, throughput era 30% menor que com 16.

**Sintomas:**
- `numastat -p <pid>` mostrou: `numa_hit=48M, numa_miss=31M` — 39% de NUMA misses
- Latência do percentil 99th 3× maior que 50th (indicando bimodalidade — algumas ops muito mais lentas)
- `numactl --hardware` confirmou 2 NUMA nodes (cores 0–11 no node 0, 12–23 no node 1)

**Diagnóstico:**
```bash
numastat -p $(pgrep -f java)
# per-node stats mostraram heap quase todo no Node 0
# mas threads do Node 1 (cores 12–23) acessavam tudo via UPI
```

**Root cause:**
A JVM alocava todo o heap no NUMA node onde o processo foi iniciado (node 0). Com `-XX:+UseNUMA` desativado (default), todas as threads — incluindo as 12 threads rodando nos cores 12–23 do node 1 — acessavam memória no node 0 com latência remota (~250ns vs ~80ns local).

**Solução:**
```bash
# Solução 1: EnableNUMA para distribuir o heap:
java -XX:+UseNUMA -jar service.jar

# Solução 2 (se processo cabe em 1 node): bind ao node 0 apenas:
numactl --membind=0 --cpunodebind=0-11 java -jar service.jar
```

**Impacto:** Com `-XX:+UseNUMA` e scaling para 24 threads: throughput de 24 threads ficou 92% da expectativa linear (vs. 60% antes). `numastat` depois: `numa_hit=71M, numa_miss=8M` (11% NUMA miss rate, vs. 39% antes).

---

## 9. Anti-patterns

### Anti-pattern 1: Assumir que `volatile` é barato

```java
// RUIM: volatile em campo de leitura/escrita frequente por N threads
class Config {
    volatile long requestCount = 0;  // escrito por cada request thread
    volatile double avgLatency = 0;  // calculado a cada request
    volatile int activeConnections = 0;
}

// Por quê é ruim:
// - volatile garante que cada leitura vai à memória (sem cache de registrador)
// - volatile escrita força memory fence + cache line flush para todos os cores
// - 3 campos volatiles na mesma linha → false sharing triple
// - Overhead não é apenas MESI mas também barreira de memória em cada acesso

// BOM: separar campos hot em estruturas dedicadas ou usar LongAdder
class Config {
    @Contended volatile long requestCount = 0;
    @Contended volatile double avgLatency = 0;
    @Contended volatile int activeConnections = 0;
}
```

### Anti-pattern 2: Arrays de objetos onde arrays primitivos seriam suficientes

```java
// RUIM: array de Long boxed — pointer chasing em cada acesso
Long[] prices = new Long[1_000_000];
double sum = 0;
for (Long p : prices) sum += p;  // 1M objetos espalhados no heap, cada um um cache miss

// BOM: array primitivo — contíguo, prefetchado, sem boxing overhead
long[] prices = new long[1_000_000];
double sum = 0;
for (long p : prices) sum += p;  // prefetcher lê 8 elementos por cache line fetch
// ~5–10× mais rápido para arrays grandes
```

### Anti-pattern 3: Adicionar contadores ao lado de dados hot sem medir

```java
// PERIGOSO: campo de métricas adicionado ao lado de dados de estado
class ConnectionPool {
    // Estado core — atualizado por threads de aplicação:
    volatile int available;  // offset 12
    volatile int inUse;      // offset 16

    // Métrica adicionada por "conveniência":
    volatile long totalBorrows;  // offset 20 → MESMA cache line que available/inUse!
    // Cada empréstimo de conexão agora invalida os campos de estado
}

// CORRETO: separar métricas de estado operacional
class ConnectionPool {
    @Contended volatile int available;
    @Contended volatile int inUse;
    @Contended volatile long totalBorrows;  // isolado
}
// OU: mover totalBorrows para um objeto de métricas separado
```

### Anti-pattern 4: Usar `-XX:+UseNUMA` em VMs sem NUMA real

```bash
# RUIM em ambiente de VM plana (single socket emulado):
java -XX:+UseNUMA -jar app.jar

# Por quê é ruim:
# - Fragmenta o TLAB por "NUMA node" mesmo sem nodes reais
# - Pode causar alocação menos eficiente sem benefício de localidade
# - Overhead de manutenção de TLABs por node sem redução de latência

# Verificar antes de usar:
numactl --hardware
# Se mostrar apenas "1 node": -XX:+UseNUMA é neutro na melhor hipótese,
# prejudicial na pior.
```

### Anti-pattern 5: Confundir false sharing com lock contention

```
False sharing:                         Lock contention:
- Nenhum synchronized/lock             - Lock explícito (synchronized/ReentrantLock)
- Código "funciona corretamente"        - Código correto mas serializado
- perf: alto LLC-load-miss rate         - perf: alto context-switch rate
- profiler: tempo na instrução de inc   - profiler: Thread.park / monitorenter
- Solução: padding/separação física     - Solução: reduzir escopo do lock / lock-free
```

---

## 10. Checklist Operacional

**Antes de adicionar campos a classes compartilhadas entre threads:**
- [ ] Inspecionar layout com JOL antes de commitar
- [ ] Verificar se novos campos ficam na mesma cache line que campos hot existentes
- [ ] Campos escritos por múltiplas threads → candidatos a `@Contended` ou separação em objeto próprio
- [ ] Preferir `LongAdder` sobre `AtomicLong` para contadores com alta contenção
- [ ] Considerar arrays primitivos em vez de boxed para coleções hot

**Ao suspeitar de false sharing:**
- [ ] Medir throughput com 1 thread vs. N threads — escala linear esperada?
- [ ] `perf stat -e LLC-load-misses -p <pid>` — miss rate > 5%?
- [ ] async-profiler com `-e LLC-load-misses` para localizar call stack
- [ ] JOL na classe suspeita — campos hot no mesmo range de 64 bytes?
- [ ] Validar hipótese com JMH (@Group com GroupThreads antes/depois)

**Para sistemas com NUMA (multi-socket):**
- [ ] `numactl --hardware` — quantos nodes reais existem?
- [ ] `numastat -p <pid>` — other_node < 10% de total?
- [ ] Avaliar `-XX:+UseNUMA` para workloads onde objetos são criados e consumidos pela mesma thread
- [ ] Para workloads que cabem em 1 node: avaliar `numactl --membind=0 --cpunodebind=0-N`
- [ ] Após mudança NUMA: re-medir `numastat` para confirmar melhora

**Para layout de dados em hot paths:**
- [ ] Arrays primitivos em vez de arrays de objetos onde possível
- [ ] Structs de arrays (SoA) em vez de arrays de structs (AoS) para acessos vetorizados
- [ ] Objetos < 64 bytes para caber em uma cache line (use JOL para verificar)
- [ ] Prefira iteração sequencial sobre aleatória em coleções grandes

---

## 11. Deep Dive (Nível Expert)

### 11.1 Hardware Prefetcher — comportamento detalhado

O prefetcher de L2 no Intel Core detecta dois padrões:

**Stride prefetcher:** detecta acesso A, A+S, A+2S (stride S constante) e pré-carrega A+3S, A+4S antes da solicitação. Funciona para strides de 1 a 2048 bytes.

**Stream prefetcher:** detecta sequência de acessos crescentes e pré-carrega as próximas N cache lines. Funciona melhor para streams de dados puros (leitura sequencial).

```java
// Stride de 64 bytes (1 cache line) — detectado e prefetchado:
for (int i = 0; i < N; i++) sum += arr[i];  // stride = 8 bytes (long)

// Stride de 512 bytes — detectado mas menos eficiente:
for (int i = 0; i < N; i += 64) sum += arr[i];  // stride = 512 bytes

// Stride aleatório — não detectado:
for (int i : randomPermutation) sum += arr[i];  // cada acesso → potencial miss

// Dica para performance: structs de arrays (SoA) em vez de arrays de structs (AoS):
// AoS: [{x,y,z}, {x,y,z}, ...]  → para acessar apenas x: stride = sizeof(struct)
// SoA: {x[]}, {y[]}, {z[]}      → para acessar apenas x: stride = 4 bytes ✓
```

### 11.2 Branch Prediction e branch misprediction

Mispredição de branch custa 15–20 ciclos (flush do pipeline especulativo):

```java
// Branch difícil de prever (50% de acerto):
if (value % 2 == 0) doEven(); else doOdd();  // se value aleatório: ~50% misprediction

// Branch fácil (95%+ de acerto na mesma direção):
if (count < threshold) continue;  // quase sempre true → praticamente sem custo

// Técnica: remover branches com aritmética:
// Ruim (branch por elemento):
for (int i = 0; i < N; i++) {
    if (arr[i] > 0) sum += arr[i];  // branch aleatório
}

// Melhor (branchless via bitwise):
for (int i = 0; i < N; i++) {
    sum += arr[i] & ~(arr[i] >> 31);  // sem branch: se positivo (~0 = -1 = all-ones), inclui; se negativo (~(-1) = 0), zero
}
// Diferença: 2-5× mais rápido para arrays com distribuição aleatória de sinais
```

### 11.3 Write Combining Buffer e Non-Temporal Stores

Para escrita de grandes blocos de memória que **não serão relidos em breve**:

```java
// JVM não expõe non-temporal stores diretamente
// Mas: Unsafe.setMemory / copyMemory pode usar instruções MOVNT na JIT para fills grandes

// Via Vector API (JDK 17+ incubator, 21+ preview):
var species = FloatVector.SPECIES_PREFERRED;
for (int i = 0; i < arr.length; i += species.length()) {
    FloatVector v = FloatVector.fromArray(species, src, i);
    v.intoArray(dst, i);  // JIT pode usar MOVAPS/VMOVAPS dependendo de alignment
}
// Vetorização: SIMD processa 4-16 floats por instrução → 4-16× bandwidth
```

### 11.4 Intel PEBS — Precise Event Based Sampling

Para atribuição precisa de LLC misses a linhas de código (em vez de stacks aproximados):

```bash
# PEBS (Precise Event Based Sampling) — disponível no Linux com perf:
perf record -e cpu/event=0xd1,umask=0x20,name=MEM_LOAD_RETIRED.L3_MISS/p \
            --call-graph dwarf -p <pid> sleep 10
perf report --stdio

# Mostra linha de código Java (via debug symbols) onde o L3 miss ocorreu
# Mais preciso que async-profiler para atribuição de cache misses

# Tradução: async-profiler usa async-proft signal; PEBS usa hardware interrupt
# PEBS: ±1 instrução de precisão; signal-based: ±100-1000 instruções
```

### 11.5 Struct-of-Arrays vs. Array-of-Structs para vectorização

```java
// AoS — típico Java OOP (ruim para SIMD):
class Particle { float x, y, z, mass; }
Particle[] particles = new Particle[N];

// Para calcular soma de x: acessa particles[0].x, particles[1].x, ...
// stride = sizeof(Particle) = 16 bytes → 4 floats por cache line (16 bytes)
// mas apenas 1 float útil por linha para x → 75% de bandwidth desperdiçado

// SoA — melhor para SIMD e prefetcher:
float[] xs = new float[N];
float[] ys = new float[N];
float[] zs = new float[N];
float[] masses = new float[N];

// Para calcular soma de x: acessa xs[0], xs[1], ... → stride = 4 bytes
// 16 floats por cache line, todos úteis
// Vector API pode somar 8–16 floats por instrução AVX-512
```

### 11.6 Cache Line Aliasing — efeito em arrays grandes

Fenômeno em caches N-way set-associative: se dois arrays têm tamanho múltiplo de stride × N_sets, elementos em índices `i` e `j` (com `j = i + stride`) mapeiam para o **mesmo cache set** e competem por espaço:

```
Exemplo com L1 de 32KB, 8-way, 64 sets:
  Cache set index = (address / 64) % 64

  Se dois arrays de 4KB cada:
  array1 = new long[512];  // 4096 bytes
  array2 = new long[512];  // 4096 bytes = array1 + 4096
  
  array1[i] e array2[i] mapeiam para o mesmo set → evict um quando acessa o outro
  → Dobro de misses esperado mesmo que o total caiba no L1

  Mitigação: adicionar pequeno offset entre arrays:
  long[] padding = new long[1];  // 8 bytes de distância → endereços diferem por 8
  // ou alocar com separação de 4096+algo bytes
```

---

## 12. Exercícios

### Básico

**1.** Uma classe tem os seguintes campos:
```java
class Counters {
    volatile long writes = 0;
    volatile long reads = 0;
    volatile long errors = 0;
    int bufferSize = 1024;
}
```
Use JOL para inspecionar o layout. Quantas cache lines esses campos ocupam? Há risco de false sharing entre `writes` e `reads` se atualizado por threads diferentes?

**2.** Qual é a diferença entre `AtomicLong` e `LongAdder` em termos de cache behavior? Para qual cenário cada um é mais adequado?

**3.** Explique por que um `ArrayList<Long>` tem pior cache performance que um `long[]` mesmo que ambos contenham os mesmos 1000 valores.

**4.** O que significa `numastat -p <pid>` mostrar `numa_miss = 40%`? Que ação você tomaria?

---

### Intermediário

**5.** Implemente um benchmark JMH que demonstra a diferença de throughput entre:
- 8 threads incrementando `long[]` sem padding (false sharing)
- 8 threads incrementando `long[]` com padding de 7 longs entre cada elemento
- 8 threads incrementando um `LongAdder[]` (um por thread)

Execute com `@Fork(3)` e `@GroupThreads(1)`. Reporte o speedup.

**6.** Use JOL para identificar o offset exato de um campo e escreva uma prova de que dois campos específicos em uma classe estão na mesma cache line.

**7.** Uma aplicação tem um `ConcurrentHashMap<String, AtomicLong>` que é acessado frequentemente. Identifique os possíveis problemas de cache nessa estrutura e proponha uma alternativa com menos contenção.

**8.** Dado o seguinte trecho de código, explique por que a versão "por coluna" é mais lenta que a versão "por linha" em Java, mesmo com o mesmo número de operações:
```java
// Por linha:
for (int i = 0; i < M; i++)
    for (int j = 0; j < N; j++)
        sum += matrix[i][j];

// Por coluna:
for (int j = 0; j < N; j++)
    for (int i = 0; i < M; i++)
        sum += matrix[i][j];
```

---

### Avançado

**9.** Projete uma classe `PartitionedCounter` para uso em um sistema com 64 partições e 64 threads. Os requisitos são: (a) throughput máximo de incremento, (b) capacidade de ler a soma total com no máximo 5% de overhead no throughput de escrita, (c) objetos de longa duração (não são criados em hot path). Justifique o uso ou não de `@Contended`, `LongAdder`, e se você escolheria SoA ou AoS.

**10.** Em um servidor NUMA de 2 nodes (24 cores cada), um serviço de 32 threads tem 8 threads que produzem objetos e 24 threads que consomem. As threads produtoras e consumidoras podem estar em diferentes NUMA nodes. Explique como `UseNUMA` se comporta neste cenário e se ele ajuda ou prejudica. Proponha uma arquitetura de alocação de memória que minimize NUMA misses.

**11.** Usando `perf stat` e `async-profiler`, crie um script de diagnóstico automatizado que detecta false sharing em uma aplicação JVM em produção, calcula um "false sharing score" (métrica composta de LLC miss rate e throughput degradation com N threads), e gera um relatório com os top-5 call stacks responsáveis pelo problema.

---

## 13. Resumo Executivo

- **Cache line = 64 bytes** é a unidade mínima de transferência em toda a hierarquia de memória x86-64 e ARM. Toda operação afeta 64 bytes, não apenas o byte que você leu ou escreveu.
- **False sharing** ocorre quando threads distintos escrevem variáveis *diferentes* na mesma cache line. O protocolo MESI invalida a linha inteira em todos os outros cores, forçando 100–300 ns por operação ao invés de 1–3 ns — degradação de 100× sem bug de concorrência visível.
- **Latência de memória varia em 100×:** L1 = 1 ns, L2 = 4 ns, L3 = 30 ns, RAM = 80 ns, NUMA remoto = 150–300 ns. Working set que excede LLC cai diretamente para RAM, aumentando latência 5–10×.
- **`@Contended`** adiciona 128 bytes de padding ao redor do campo e resolve false sharing para objetos de longa duração. Requer `-XX:-RestrictContended`. Para contadores com alta contenção, `LongAdder` é a solução idiomática — usa `@Contended` internamente nas suas `Cell[]`.
- **Arrays primitivos** são 5–10× mais cache-friendly que arrays de objetos boxing, pois são contíguos em memória e permitem hardware prefetch. `long[]` vs `Long[]` não é apenas boxing overhead — é a diferença entre cache-friendly e pointer-chasing.
- **NUMA** penaliza 2–3× acessos de memória remota em servidores dual-socket. `-XX:+UseNUMA` faz a JVM alocar TLABs por NUMA node, beneficiando workloads onde objetos são criados e consumidos pela mesma thread.
- **JOL** (Java Object Layout) é a ferramenta essencial para verificar layout de objetos antes de commitar código que adiciona campos a classes compartilhadas entre threads.
- **Diagnóstico de false sharing:** throughput não escala com threads + LLC miss rate > 5% (`perf stat`) + JOL mostra campos hot na mesma cache line. Confirmar com JMH `@Group` antes/depois de adicionar padding.
- **Prefetcher** é ativado por stride regular. Acesso sequencial a arrays primitivos aproveita ao máximo; pointer chasing e índices aleatórios anulam o prefetcher e forçam RAM latency para cada acesso.
- **Hardware awareness não substitui algoritmos** mas determina o desempenho real de algoritmos equivalentes. `O(n)` cache-friendly pode superar `O(n log n)` cache-hostile para N real de produção.

---

## 14. Próximo Módulo

**Módulo 1.8.1 — Load Testing Basics: JMeter e k6**

Este módulo encerra o pilar de Hardware & OS. O próximo pilar (8 — Testes de Carga e Validação) parte do que você aprendeu aqui e aplica em medição sistêmica do sistema completo.

A conexão direta:
- Hardware awareness ensinou a medir latência de operações individuais (ns) e cache behavior de estruturas de dados
- Load testing vai medir o sistema como um todo: throughput (RPS), latência (percentis P50/P95/P99), e comportamento sob carga sustentada
- False sharing e NUMA afetam o throughput máximo alcançável — load testing é a forma de verificar se você atingiu esse teto ou se há outros gargalos

No módulo 1.8.1, você aprenderá:
- Diferença entre load testing, stress testing, soak testing, spike testing
- JMeter para cenários HTTP tradicionais com think time e ramp-up
- k6 para scripting moderno baseado em JavaScript com métricas customizadas
- Little's Law aplicada à interpretação de resultados de load test
- Como correlacionar resultados de load test com métricas de JVM (GC pause, thread pool saturation, cache miss rate)
