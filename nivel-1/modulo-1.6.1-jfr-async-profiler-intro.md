# Módulo 1.6.1 — JFR e async-profiler: Primeiros Passos

> **Pré-requisitos:** Módulo 1.1.1 (Metodologia), Módulo 1.2.1 (Mapa da JVM), Módulo 1.3.1 (GC Foundations)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

"Nossa aplicação está lenta" é a frase de abertura de praticamente toda investigação de performance. A questão crítica que segue é: **onde** está sendo gasto o tempo? Sem responder isso empiricamente, qualquer otimização é um chute — e chutes erram.

Em 2022, uma equipe de um marketplace recebeu reclamações de lentidão no processamento de imagens de produtos. O desenvolvedor mais experiente fez code review e propôs otimizar o algoritmo de resize — "obviamente o bottleneck". Três dias de trabalho depois: zero melhoria.

Um profiler revelou em 30 segundos o que três dias de análise visual não encontraram: **78% do tempo estava em deserialização JSON** — metadados de produto lidos três vezes por processamento, sem cache. O resize consumia apenas 8%. O código que parecia lento não era o culpado.

### Por que isso importa

Profilers são o único caminho para diagnóstico preciso de performance. Sem eles:

- Otimizações são baseadas em suposições — frequentemente erradas.
- Regressões de performance em produção ficam sem diagnóstico.
- O código mais suspeito raramente é o bottleneck real (Lei de Amdahl: o que parece lento geralmente não é o dominante).

JFR e async-profiler são as duas ferramentas fundamentais da JVM porque cobrem casos complementares: JFR para observabilidade contínua e low-overhead; async-profiler para diagnóstico cirúrgico sem safepoint bias.

### Impacto real em produção

| Sintoma | O que o profiler revela |
|---|---|
| CPU alta sem throughput proporcional | Hotspot de CPU: loop, serialização, regex |
| Latência alta com CPU baixa | Threads bloqueadas: I/O, locks, sleep |
| Memória crescendo sem parar | Hotspot de alocação: objetos temporários |
| Picos esporádicos de latência | GC pause, safepoint, lock contention |
| Degradação gradual ao longo do dia | Memory leak, thread leak, metaspace crescimento |

### Sintomas comuns de falta de profiling

- Equipe gasta semanas otimizando código que não é o bottleneck.
- Incidente de madrugada sem evidências porque JFR não estava ligado.
- Debate de horas sobre "o que pode estar lento" sem dados.
- Regra de 80/20 violada: otimizando os 20% de menor impacto.

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**Profiler:** ferramenta que mede onde uma aplicação gasta tempo e memória. Existem dois mecanismos principais: sampling e instrumentação.

**Sampling profiler:** interrompe a aplicação periodicamente e captura o stack trace atual de cada thread. Estatisticamente estima onde o tempo é gasto. Overhead baixo (~1–3%).

**Instrumentation profiler:** intercepta cada chamada de método e registra entrada, saída, e duração. Preciso para 100% das chamadas, mas overhead alto (10–50%). Altera o comportamento que está sendo medido (Observer Effect).

**JFR (Java Flight Recorder):** framework de eventos embutido na JVM (OpenJDK 11+ gratuito). Usa buffers circulares por thread para registrar eventos do sistema (GC, JIT, locks, I/O, threads) com overhead < 1%.

**async-profiler:** profiler externo baseado em `AsyncGetCallTrace` (JVMTI) e `perf_events` do Linux. Amostras sem safepoint bias. Suporta CPU, alocação, lock, wall-clock, e cache miss profiling.

**Flame graph:** visualização hierárquica de stack traces acumulados. Largura de cada frame = proporção do tempo gasto. Criado por Brendan Gregg (Netflix, 2011).

**Safepoint:** ponto do código onde a JVM pode pausar todas as threads com segurança para GC, deoptimização, etc.

**Safepoint bias:** distorção de profilers que só amostram em safepoints — código entre safepoints (tight loops nativos) fica invisível ou sub-representado.

### Terminologia técnica

| Termo | Significado |
|---|---|
| `TLAB` | Thread-Local Allocation Buffer — área de heap pré-alocada por thread para alocações rápidas |
| `JVMTI` | JVM Tool Interface — API nativa para ferramentas de diagnóstico |
| `AsyncGetCallTrace` | API JVMTI que retorna stack trace em qualquer ponto, sem safepoint |
| `perf_events` | Interface do kernel Linux para contadores de hardware e software |
| `SIGPROF` | Signal Unix enviado periodicamente pelo timer do profiler para interromper threads |
| Rolling buffer | Buffer circular de JFR: quando cheio, descarta eventos mais antigos |
| `jcmd` | Ferramenta de diagnóstico do JDK para comandos em JVM em execução |
| `JMC` | Java Mission Control — GUI para análise de arquivos JFR |
| Wall-clock time | Tempo real decorrido, incluindo I/O, sleep, e locks |
| CPU time | Tempo em que a thread estava ativa no processador |
| Off-CPU time | Wall-clock time − CPU time: tempo bloqueado fora da CPU |

### Classificações importantes

**Por mecanismo de coleta:**

| Tipo | Overhead | Precisão | Uso |
|---|---|---|---|
| Sampling (JFR, async-profiler) | 1–3% | Estatística (p/ bottleneck geral) | Produção e diagnóstico |
| Instrumentation (JVM agents) | 10–50% | Exata (100% das chamadas) | Staging, debugging específico |
| Hardware counters (perf, async-profiler) | < 1% | Estatística (hardware events) | Cache miss, branch prediction |

**Por modo de async-profiler:**

| Modo (`-e`) | O que amostras | Quando usar |
|---|---|---|
| `cpu` | Threads ativas em CPU | Hotspot de CPU, alto consumo |
| `alloc` | Alocações em TLAB + slow path | Pressure de GC, objetos temporários |
| `lock` | Contenção de lock/monitor | Saturação de synchronized, deadlock |
| `wall` | Todas as threads (CPU + bloqueadas) | Latência, I/O, serviços REST |
| `cache-misses` | LLC cache misses (hardware) | Data locality, acessos aleatórios |

---

## 3. Base Teórica

### Teoria de amostragem aplicada a profilers

Um sampling profiler com frequência de N amostras/segundo, rodando por T segundos, coleta `N × T` amostras totais. A **precisão estatística** de um frame observado M vezes é:

```
Proporção estimada: p = M / (N × T)
Margem de erro (95% CI): ±1.96 × √(p × (1-p) / (N × T))

Exemplo:
  N = 100 amostras/s, T = 60s → 6000 amostras totais
  Frame visto 600 vezes → p = 10%
  Margem de erro: ±1.96 × √(0.10 × 0.90 / 6000) = ±0.76%

  Frame visto 30 vezes → p = 0.5%
  Margem de erro: ±0.56% (incerteza relativa de 112% — não confiável)
```

**Regra prática:** para confiança em frames com < 1% do tempo, precisas de 10.000+ amostras. Aumente a duração do profiling ou a frequência de sampling.

### Safepoint bias: o problema matemático

Profilers com safepoint bias amostram em momentos não-uniformes — apenas em pontos onde a JVM pode pausar. Isso cria viés sistemático:

```
Código com safepoint bias:

// Loop com muitas iterações entre safepoints:
for (int i = 0; i < 10_000_000; i++) {
    result += heavyMath(i);  // código nativo compilado sem safepoints
}
// Safepoint só ocorre ao final do loop

Profiler com safepoint bias:
  heavyMath() aparece como 0% do tempo
  (nunca é amostrado — está entre safepoints)

async-profiler (sem bias):
  heavyMath() aparece corretamente como 95% do tempo
```

O bias é proporcional ao tempo que o código passa entre safepoints. Código altamente otimizado pelo JIT (poucas chamadas de método, loops nativos) tem o maior viés.

### Observer Effect: profilers alteram o que medem

A Heisenberg do performance engineering: o ato de medir afeta o sistema medido.

```
Overhead de diferentes abordagens:

JFR (settings=default):   < 1%
JFR (settings=profile):   1–2%
async-profiler (cpu):     1–3%
async-profiler (alloc):   3–10% (page faults por TLAB)
YourKit/JProfiler (sampling): 5–20%
YourKit/JProfiler (instrumentation): 20–100%

Regra: se o overhead muda o comportamento (ex: locks menos contendidos
       porque código é mais lento), o perfil não representa a realidade.
       Use ferramentas de baixo overhead para diagnóstico em produção.
```

### Flame graphs: modelo de leitura

```
Lendo um flame graph (orientação padrão: raiz embaixo, folhas no topo):

                    ┌──────────┐
               ┌────┤  json()  ├──────┐   ← folhas = código que consome CPU
               │    └──────────┘      │     (sem filhos = não chama outros métodos)
          ┌────┴──────────────────────┴────┐
          │         readValue()            │   ← frame mais largo = mais tempo aqui
     ┌────┴────────────────────────────────┴────┐
     │              processOrder()              │
┌────┴──────────────────────────────────────────┴────┐
│                   main / run                        │   ← raiz = thread principal
└────────────────────────────────────────────────────┘

Regras de leitura:
  • Largura proporcional ao tempo (amostras)
  • Frames largos no topo = hotspots
  • "Platôs" largos = código que não chama nada = consumidor de CPU real
  • Frames estreitos no topo = passagem rápida; não otimizar
  • Cores são aleatórios (agrupa por package em alguns profilers)
```

---

## 4. Funcionamento na JVM

### JFR: arquitetura interna de eventos

JFR usa buffers thread-local para escrita lock-free de eventos:

```
Thread executa código
│
├── Evento ocorre (ex: jdk.JavaMonitorEnter)
│   │
│   ▼
│   Thread-local buffer (pre-allocated ~256KB no heap nativo)
│   ├── Write path: ~50–100 ns (sem lock, sem heap allocation)
│   └── Buffer cheio → transfere para repositório global
│
├── Repositório global (ring buffer em memória ou disco)
│   └── Quando cheio: descarta eventos mais antigos (rolling)
│
└── JFR.dump() / auto-dump → arquivo .jfr binário
```

**Eventos built-in críticos:**

| Evento | Informação capturada |
|---|---|
| `jdk.ExecutionSample` | Stack trace de sampling de CPU (default: 1/10ms) |
| `jdk.GarbageCollection` | Duração, tipo, causa, recuperado |
| `jdk.G1GarbageCollection` | Fases do G1: Minor, Remark, Cleanup |
| `jdk.JavaMonitorEnter` | Contenção em synchronized: classe, duração |
| `jdk.JavaMonitorWait` | Thread em wait(): classe, notifier, duração |
| `jdk.SocketRead` / `Write` | Host, porta, bytes, duração |
| `jdk.FileRead` / `Write` | Path, bytes, duração |
| `jdk.ThreadSleep` | Duração de Thread.sleep() |
| `jdk.VirtualThreadPinned` | Stack trace de pinning de Virtual Thread |
| `jdk.Compilation` | Método compilado, nível JIT, duração |
| `jdk.ClassLoad` | Classe carregada, initiating loader, duração |
| `jdk.NativeMethodSample` | Stack trace incluindo frames nativos |

### JFR: como o sampling de CPU funciona

O `jdk.ExecutionSample` usa um timer assíncrono (por padrão 10ms) que, a cada tick:

1. Envia sinal às threads em execução.
2. Coleta stack trace via `GetStackTrace` (JVMTI) — requer safepoint local da thread.
3. Registra no buffer thread-local.

**Safepoint bias do JFR:** O GetStackTrace padrão requer que a thread esteja em safepoint. Por isso JFR tem bias — mas menos severo que profilers antigos porque o safepoint é local à thread, não global.

`async-profiler` em modo `-o jfr` pode alimentar arquivos JFR com dados sem bias, combinando o melhor dos dois mundos.

### async-profiler: mecanismo de AsyncGetCallTrace

```
1. async-profiler instala signal handler (SIGPROF) em todas as threads
2. Timer perf_event_open dispara a cada N µs (default 10ms = 100 Hz)
3. Signal SIGPROF interrompe a thread em qualquer ponto do código
4. Signal handler chama AsyncGetCallTrace() — JVMTI especial sem safepoint
5. AsyncGetCallTrace retorna stack trace com frames Java + nativo + JIT
6. Stack trace adicionado a hash map (frame → contagem)
7. Ao final: gerar flame graph HTML, collapsed stacks, ou arquivo JFR

Para allocation profiling:
1. async-profiler usa mprotect() em páginas do TLAB
2. Quando TLAB é preenchido e novo objeto precisa de novo TLAB
   → page fault → kernel notifica async-profiler
3. async-profiler captura stack trace do momento da alocação
4. Sem instrumentação de bytecode — sem bias de instrumentação
```

### HotSpot: onde profilers obtêm informação de JIT

O JIT compila métodos Java para código nativo. Profilers precisam "desmapear" endereços de instrução de volta para frames Java:

```
Endereço de CPU 0x7f3a4b... → JIT code cache
                             → JVM mantém mapa de [endereço → método Java + linha]
                             → async-profiler lê este mapa via JVMTI

Sem este mapeamento:
  Frame nativo aparece como "[unknown]" no flame graph
  Indica: código JIT sem debug info (inlining agressivo pode "engolir" frames)

Para ver frames JIT inlineados:
  async-profiler 3.0+ desinline frames com -e cpu --cstack dwarf
```

### JFR vs async-profiler: quando cada um é superior

```
                     JFR              async-profiler
Overhead             < 1%             1–3% (cpu), 3–10% (alloc)
Safepoint bias       Sim (parcial)    Não (AsyncGetCallTrace)
OS suportado         Todos            Linux, macOS
Sempre ligado        Sim (prod safe)  Não recomendado para prod contínuo
GC analysis          Excelente        Básico
Allocation profiling Limitado         Excelente (-e alloc)
Lock profiling       Sim              Sim (-e lock)
Custom events        Sim (API Java)   Não
Output               .jfr (JMC)       HTML flame graph, .jfr, collapsed
Virtual Threads      JEP 425+         async-profiler 3.0+
```

---

## 5. Ferramentas e Instrumentação

### JFR: iniciando gravações

```bash
# Iniciar com a aplicação (mais confiável — garante captura desde o início):
java -XX:StartFlightRecording=duration=60s,filename=app.jfr,settings=profile \
     -jar app.jar

# Rolling buffer permanente (recomendado para produção):
java -XX:StartFlightRecording=maxsize=200m,maxage=2h,settings=default \
     -jar app.jar
# Quando incidente ocorrer: jcmd <pid> JFR.dump filename=incident.jfr

# Anexar a processo em execução via jcmd:
jcmd <pid> JFR.start name=diag settings=profile duration=5m filename=diag.jfr

# Listar gravações ativas:
jcmd <pid> JFR.check

# Dump sem parar (snapshot do ring buffer):
jcmd <pid> JFR.dump name=diag filename=snapshot.jfr

# Parar gravação específica:
jcmd <pid> JFR.stop name=diag
```

**Settings pré-definidos:**
- `default`: overhead < 1%, apenas métricas básicas (GC, threads, CPU aggregate).
- `profile`: overhead ~2%, inclui sampling de CPU (10ms) e allocation sampling.

### JFR: Streaming API para análise em tempo real

```java
// JDK 14+ — análise em tempo real sem salvar arquivo:
import jdk.jfr.consumer.RecordingStream;

try (RecordingStream rs = new RecordingStream()) {
    // Habilitar eventos específicos:
    rs.enable("jdk.CPULoad").withPeriod(Duration.ofSeconds(1));
    rs.enable("jdk.GarbageCollection");
    rs.enable("jdk.JavaMonitorWait").withThreshold(Duration.ofMillis(50));
    rs.enable("jdk.SocketRead").withThreshold(Duration.ofMillis(100));

    // Callbacks de análise:
    rs.onEvent("jdk.JavaMonitorWait", event -> {
        long waitMs = event.getDuration("duration").toMillis();
        String monitor = event.getString("monitorClass.name");
        if (waitMs > 200) {
            System.out.printf("[ALERT] Lock wait longo: %dms em %s%n", waitMs, monitor);
        }
    });

    rs.onEvent("jdk.GarbageCollection", event -> {
        long pauseMs = event.getDuration("duration").toMillis();
        if (pauseMs > 500) {
            System.out.printf("[ALERT] GC pause: %dms (tipo: %s)%n",
                pauseMs, event.getString("cause"));
        }
    });

    rs.startAsync();
    // Aplicação roda aqui; callbacks disparam em tempo real
    Thread.sleep(Duration.ofMinutes(10));
}
```

### JFR: Eventos customizados

```java
// Criar evento de negócio para rastrear operações lentas:
import jdk.jfr.*;

@Label("Order Processing")
@Description("Tracks order processing time")
@Category({"Business", "Orders"})
@StackTrace(false)
public class OrderEvent extends jdk.jfr.Event {
    @Label("Order ID")
    int orderId;

    @Label("Item Count")
    int itemCount;

    @Label("Processing Stage")
    String stage;
}

// Uso no código:
OrderEvent event = new OrderEvent();
event.orderId = orderId;
event.stage = "validation";
event.begin();

try {
    processOrder(orderId);
} finally {
    event.itemCount = getItemCount(orderId);
    event.commit();  // registra apenas se threshold de duração for excedido
}
```

### async-profiler: setup e comandos essenciais

```bash
# Download e instalação (Linux x64):
curl -L https://github.com/async-profiler/async-profiler/releases/download/v3.0/async-profiler-3.0-linux-x64.tar.gz | tar xz
cd async-profiler-3.0-linux-x64

# Permissões necessárias no Linux (aplicar como root uma vez):
echo 1 | sudo tee /proc/sys/kernel/perf_event_paranoid
echo 0 | sudo tee /proc/sys/kernel/kptr_restrict

# Em container: adicionar --cap-add SYS_ADMIN ou --privileged

# ─── COMANDOS PRINCIPAIS ───────────────────────────────────────

# CPU profiling (30s, flame graph HTML):
./asprof -d 30 -f cpu.html <pid>

# Allocation profiling:
./asprof -e alloc -d 30 -f alloc.html <pid>

# Wall-clock profiling (inclui threads bloqueadas em I/O):
./asprof -e wall -t -d 30 -f wall.html <pid>
# -t = inclui todas as threads, não apenas as ativas em CPU

# Lock/monitor contention:
./asprof -e lock -d 30 -f locks.html <pid>

# Output em formato texto (top métodos):
./asprof -d 30 -o flat <pid>

# Output como collapsed stacks (para ferramentas externas):
./asprof -d 30 -o collapsed -f stacks.txt <pid>

# Como agente na startup (sem pid, mais preciso):
java -agentpath:/path/to/libasyncProfiler.so=start,event=cpu,file=cpu.html \
     -jar app.jar

# Virtual Threads (async-profiler 3.0+):
./asprof -e wall --vtid -d 30 -f vt-wall.html <pid>
# --vtid: mostra IDs de Virtual Threads em vez de carriers
```

### Analisando output no terminal (sem GUI)

```bash
# Top 10 métodos por CPU (output flat):
./asprof -d 60 -o flat <pid> | head -20

# Exemplo de saída:
#  12543ms [cpu] (62.71%) com.example.OrderService.processOrder
#   3412ms [cpu] (17.06%) com.fasterxml.jackson.databind.ObjectMapper.readValue
#    823ms [cpu] ( 4.11%) java.util.HashMap.put
#    ...

# Filtrar por pacote específico:
./asprof -d 60 -o collapsed <pid> | grep "com.example" | sort -t ';' -k2 -rn | head -10

# Contar total de amostras (para avaliar representatividade):
./asprof -d 60 -o collapsed <pid> | awk -F' ' '{sum += $2} END {print "Total:", sum}'
```

### JMC (Java Mission Control): análise de arquivos JFR

```
Abas principais do JMC:

1. Automated Analysis
   → Destaca anomalias automaticamente
   → Primeiro lugar a olhar

2. Method Profiling
   → Flame graph + tabela de métodos
   → Filtra por thread, pacote, threshold

3. Garbage Collection
   → Timeline de GC: tipos, durações, recuperação
   → Heap live data após GC (para detectar leaks)

4. Thread Analysis
   → Timeline por thread: RUNNING, SLEEPING, WAITING
   → Visualiza onde cada thread passa o tempo

5. Allocation Profiling
   → Top tipos de objetos por volume alocado
   → Stack trace de alocação por tipo

6. I/O Analysis
   → Socket e file I/O: duração, bytes, host
   → Identifica chamadas lentas de rede ou disco
```

---

## 6. Metodologia Prática

### Processo de investigação de performance

```
1. DEFINIR o problema
   ├── Qual métrica está ruim? (p99 alto, CPU alta, OOM)
   ├── Desde quando? (correlacionar com deploys/config)
   └── Em qual ambiente? (prod, staging, específico de região)

2. COLETAR dados de profiling
   ├── JFR sempre ativo? → dump o ring buffer
   ├── Sem JFR? → anexar com jcmd JFR.start settings=profile
   └── Para diagnóstico urgente → async-profiler imediatamente

3. IDENTIFICAR o bottleneck
   ├── CPU alta → cpu flame graph (async-profiler -e cpu)
   ├── Latência alta, CPU baixa → wall-clock (async-profiler -e wall)
   ├── GC frequente → alloc flame graph + JFR GC events
   ├── Threads bloqueadas → lock profiling + thread dump
   └── Memory growth → heap dump + alloc profiling

4. FORMULAR hipótese
   └── "X% do tempo está em Y() chamado por Z()"

5. VALIDAR hipótese
   ├── Code review do método identificado
   ├── Reproduzir em ambiente controlado
   └── Medir antes e depois de qualquer mudança

6. APLICAR fix e VERIFICAR
   └── Re-profile com as mesmas condições de carga
       → Confirmar redução proporcional ao que o profiler mostrou
```

### Sequência de ferramentas por sintoma

```
Sintoma: CPU alta
  1. async-profiler -e cpu → identificar hotspot
  2. JFR jdk.ExecutionSample → confirmar com dados de JMC
  3. JFR jdk.Compilation → verificar se JIT não está deoptimizando

Sintoma: Latência alta, CPU normal
  1. async-profiler -e wall → ver onde threads passam o tempo real
  2. JFR jdk.JavaMonitorWait → lock contention
  3. JFR jdk.SocketRead/FileRead → I/O lento
  4. Thread dump → confirmar estados de threads

Sintoma: Memória crescendo
  1. async-profiler -e alloc → hotspot de alocação
  2. JFR GC events → frequência e recuperação
  3. Heap dump (jcmd <pid> GC.heap_dump) → objetos retidos
  4. jmap -histo <pid> → top tipos por instância

Sintoma: Incidente que já passou
  1. JFR ring buffer dump → análise retrospectiva
  2. JFR jdk.GarbageCollection → timeline de GC durante incidente
  3. JFR jdk.CPULoad → correlação com CPU durante incidente
```

### Configuração recomendada para produção

```bash
# Flags JVM para toda aplicação em produção:
java \
  -XX:StartFlightRecording=name=continuous,\
maxsize=200m,\
maxage=2h,\
settings=default,\
disk=true \
  -jar app.jar

# Quando incidente ocorrer:
jcmd <pid> JFR.dump name=continuous filename=/tmp/incident-$(date +%Y%m%d-%H%M%S).jfr

# Aumentar para settings=profile durante investigação ativa:
jcmd <pid> JFR.start name=investigation settings=profile duration=5m filename=/tmp/investigation.jfr
```

---

## 7. Hands-on / Laboratório

### Setup

```bash
# Requisitos:
# - JDK 21+
# - async-profiler 3.0+ (Linux/macOS)
# - JMC 8+ para visualizar JFR
# - mvn 3.9+

cd lab-1.6.1
mvn clean package -q
```

### Aplicação alvo com bottlenecks intencionais

```java
// ProfilingTarget.java — NÃO leia antes de fazer o exercício de diagnóstico
package lab;

import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;

public class ProfilingTarget {

    private static final ObjectMapper mapper = new ObjectMapper();
    private static final Random rng = new Random(42);

    // ❌ BOTTLENECK 1: serialização/deserialização desnecessária em loop quente
    static String processOrder(int orderId) throws Exception {
        Map<String, Object> order = new HashMap<>();
        order.put("id", orderId);
        order.put("items", generateItems());
        order.put("metadata", generateMetadata()); // 50 campos desnecessários!

        String json = mapper.writeValueAsString(order);
        Map<?, ?> parsed = mapper.readValue(json, Map.class); // BOTTLENECK
        return (String) parsed.get("status");
    }

    // ❌ BOTTLENECK 2: lock global desnecessário em hot path
    static final Object globalLock = new Object();
    static long counter = 0;

    static void incrementWithLock() {
        synchronized (globalLock) { // lock global desnecessário → contenção
            counter++;
        }
    }

    private static List<Map<String, Object>> generateItems() {
        List<Map<String, Object>> items = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            Map<String, Object> item = new HashMap<>();
            item.put("id", rng.nextInt(10000));
            item.put("price", rng.nextDouble() * 100);
            item.put("name", "product-" + rng.nextInt(1000));
            items.add(item);
        }
        return items;
    }

    private static Map<String, String> generateMetadata() {
        Map<String, String> meta = new HashMap<>();
        for (int i = 0; i < 50; i++) {
            meta.put("key-" + i, "value-" + rng.nextLong());
        }
        return meta;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Aguarde warm-up (5s) antes de iniciar profiling...");

        ExecutorService pool = Executors.newFixedThreadPool(20);
        AtomicLong ops = new AtomicLong();

        // Warm-up: JIT compila o código antes do profiling
        for (int i = 0; i < 2000; i++) {
            final int id = i;
            pool.submit(() -> {
                try { processOrder(id); } catch (Exception e) { /* ignore */ }
            });
        }
        Thread.sleep(5000);

        System.out.println("Warm-up completo. Inicie o profiler agora.");
        long start = System.currentTimeMillis();

        // Carga sustentada (2 minutos)
        while (System.currentTimeMillis() - start < 120_000) {
            for (int i = 0; i < 20; i++) {
                final int id = (int) ops.incrementAndGet();
                pool.submit(() -> {
                    try {
                        processOrder(id % 10_000);
                        incrementWithLock();
                    } catch (Exception e) { /* ignore */ }
                });
            }
            Thread.sleep(10);
        }

        System.out.printf("Total ops: %,d (%.0f ops/s)%n",
            ops.get(), ops.get() / 120.0);
        pool.shutdown();
    }
}
```

### ❌ Código problemático vs ✅ Código corrigido

```java
// APÓS diagnóstico com profiler, corrija os dois bottlenecks:

// ✅ FIX 1: Eliminar round-trip JSON desnecessário
static String processOrderFixed(int orderId) {
    // Processar direto sem serializar/deserializar:
    List<Map<String, Object>> items = generateItems();
    // status é sempre null neste código — retornar diretamente
    return null;
}

// ✅ FIX 2: Substituir lock global por AtomicLong
static final AtomicLong atomicCounter = new AtomicLong(0);

static void incrementAtomic() {
    atomicCounter.incrementAndGet(); // CAS sem lock global
}
```

### Análise comparativa esperada

```
ANTES do fix (com profiler):
┌──────────────────────────────────────────────────────────┐
│ CPU flame graph:                                         │
│   62% → ObjectMapper.readValue() / writeValueAsString() │
│   17% → HashMap operations (geração de metadata)        │
│    8% → lock contention (globalLock)                     │
│    5% → generateItems()                                  │
│    8% → outros                                          │
│                                                          │
│ Lock flame graph:                                        │
│   100% → incrementWithLock() → globalLock               │
└──────────────────────────────────────────────────────────┘

DEPOIS do fix:
  Throughput: 2–5× maior (eliminamos o bottleneck dominante)
  CPU flame graph: distribuição uniforme, sem hotspot óbvio
  Lock flame graph: sem contenção significativa
```

### Script de execução

```bash
#!/bin/bash
APP_JAR="target/lab.jar"

# Iniciar aplicação com JFR contínuo:
java -XX:StartFlightRecording=maxsize=200m,settings=profile \
     -cp "$APP_JAR" lab.ProfilingTarget &
APP_PID=$!

echo "PID: $APP_PID — aguardando warm-up..."
sleep 8

# Gravação JFR de diagnóstico:
jcmd $APP_PID JFR.start name=lab settings=profile duration=60s filename=lab.jfr

# CPU profiling:
./asprof -d 60 -f cpu-flame.html $APP_PID &

# Lock profiling:
./asprof -e lock -d 60 -f lock-flame.html $APP_PID &

wait
echo "Profiling completo."
echo "→ Abrir cpu-flame.html e lock-flame.html no browser"
echo "→ Abrir lab.jfr no JMC"
```

### Critério de sucesso

- Identificar os dois bottlenecks (JSON round-trip e globalLock) usando apenas os profilers, sem ler o código antes.
- Após aplicar os dois fixes, throughput aumenta ≥ 3× medido por `ops/s` no output.
- Novo flame graph de CPU não mostra `ObjectMapper` com > 10% do tempo.

---

## 8. Casos Reais

### Caso 1 — "O bottleneck invisível"

**Sistema:** serviço de recomendações de um e-commerce. Java 11.

**Sintoma:** p99 de 800ms. Developer responsável tinha certeza: o algoritmo de ranqueamento (O(n log n), n = 10.000 itens) era o culpado. Propôs refatorar para O(n) usando heap.

**Diagnóstico:**
```bash
./asprof -e wall -d 60 <pid> -f wall.html
# Resultado:
# 61% → ObjectMapper.readValue() — parsing JSON da resposta do Redis
# 23% → String.split() — parsing de chaves compostas
#  8% → algoritmo de ranqueamento
#  8% → outros
```

**Root cause:** resposta JSON do Redis incluía campos desnecessários herdados de uma API legada. Leitura de 3× por request sem cache.

**Solução:** remoção de campos desnecessários + troca de JSON para MessagePack (binário compacto). Sem tocar no algoritmo.

**Impacto:** p99 caiu de 800ms para 95ms. O algoritmo "óbvio" consumia 8% — teria salvado no máximo 64ms.

---

### Caso 2 — "JFR como black box recorder"

**Sistema:** fintech. API de transações críticas. Java 17.

**Situação:** pico de latência de 45 segundos às 3h17 da manhã, por 8 minutos. Sem alertas adiantados. Quando a equipe acordou, o problema havia passado.

**Diagnóstico:** JFR estava ativo com rolling buffer de 2h:

```bash
jcmd <pid> JFR.dump name=continuous filename=/tmp/incident.jfr
```

Análise no JMC → aba GC: Full GC com duração de 42 segundos às 3h17. Causa: `Ergonomics` (heap cheio). Heap analysis: 4 GB de objetos vivos, sendo 3.8 GB em um único `List<byte[]>` — resultado de um job batch que processava todos os eventos do dia em memória antes de gravar.

**Solução:** job batch reescrito com processamento em chunks de 10.000 eventos. GC Full desapareceu.

**Lição:** toda aplicação em produção deve ter JFR com rolling buffer de pelo menos 1h. Sem isso, incidentes que passam são indiagnosticáveis.

---

## 9. Anti-patterns

### Anti-pattern 1 — Profiling sem warm-up

```bash
# ❌ Iniciar profiler imediatamente após start da aplicação:
java -jar app.jar &
sleep 2
./asprof -d 30 -f cpu.html $!

# Resultado: 60% do tempo em InterpretedMethodEntry, C1Compiler
# (código sendo compilado pelo JIT durante profiling)
# Isso não representa o comportamento steady-state

# ✅ Correto: aguardar JIT convergir
java -jar app.jar &
APP_PID=$!
# Aguardar warm-up (varia por aplicação: 30s a 5min):
until jcmd $APP_PID Compiler.queue 2>/dev/null | grep -q "0 methods"; do
    sleep 5
done
echo "Warm-up completo"
./asprof -d 60 -f cpu.html $APP_PID
```

---

### Anti-pattern 2 — Usar instrumentação em produção

```bash
# ❌ Instrumentação em produção (overhead 20–100%):
java -javaagent:yourkit.jar=sampling=true \
     -javaagent:jacoco.jar=... \
     -jar app.jar
# Overhead pode mascarar o problema real ou tornar o sistema inutilizável

# ✅ Correto: JFR (sempre ligado, < 1% overhead) + async-profiler
# temporário para diagnóstico específico
java -XX:StartFlightRecording=maxsize=200m,settings=default \
     -jar app.jar
# Para diagnóstico específico: jcmd JFR.start settings=profile duration=5m
```

---

### Anti-pattern 3 — Confiar em p50 para encontrar bottlenecks intermitentes

```java
// ❌ Profiling geral não revela problemas de tail latency:
./asprof -d 60 -e cpu -f cpu.html <pid>
// Problema que ocorre 1% das vezes com 10× overhead → invisível no flame graph

// ✅ Usar JFR com threshold para capturar apenas eventos lentos:
jcmd <pid> JFR.start settings=profile duration=10m filename=slow.jfr
// Ou com threshold explícito:
rs.enable("jdk.SocketRead").withThreshold(Duration.ofMillis(100));
rs.enable("jdk.JavaMonitorWait").withThreshold(Duration.ofMillis(50));
// Somente operações que excedem o threshold são registradas
```

---

### Anti-pattern 4 — Usar jstack em loop para profiling

```bash
# ❌ jstack em loop causa stop-the-world a cada execução:
while true; do
    jstack <pid> >> stacks.txt
    sleep 1
done
# Cada jstack para TODAS as threads da JVM por até centenas de milissegundos
# Em produção, isso causa picos de latência perceptíveis pelos usuários

# ✅ Correto: async-profiler ou JFR — projetados para overhead mínimo
./asprof -e wall -d 60 -f wall.html <pid>
# Zero stop-the-world, sampling assíncrono
```

---

### Anti-pattern 5 — Ignorar o flame graph de alocação

```bash
# Erro comum: só olhar CPU flame graph e ignorar alocação
# Um método pode parecer rápido em CPU mas devastador em GC pressure

# Exemplo: HashMap.put() aparece como 2% de CPU mas é 80% das alocações
# → GC a cada 100ms → pausa de 50ms → p99 alto

# ✅ Sempre coletar tanto CPU quanto alloc:
./asprof -d 60 -f cpu.html <pid>          # onde vai CPU
./asprof -e alloc -d 60 -f alloc.html <pid>   # onde estão as alocações
# Comparar: se alloc revela muito mais que cpu → GC é o bottleneck real
```

---

### Anti-pattern 6 — Não manter JFR sempre ligado em produção

```bash
# ❌ Ativar JFR apenas quando incidente acontece:
# "Vou habilitar agora que está lento..."
# Problema: warmup de JFR, incidente pode passar antes de capturar

# ✅ JFR sempre ligado com rolling buffer:
java -XX:StartFlightRecording=name=continuous,maxsize=200m,maxage=2h,settings=default \
     -jar app.jar
# Custo: < 1% overhead, 200MB de memória/disco
# Benefício: captura retrospectiva de qualquer incidente das últimas 2h
```

---

## 10. Checklist Operacional

### Configuração de produção (antes de ir ao ar)

- [ ] JFR rolling buffer configurado: `StartFlightRecording=maxsize=200m,maxage=2h,settings=default`?
- [ ] `jcmd` disponível no container/servidor para dump manual do JFR?
- [ ] async-profiler instalado e com permissões testadas (`perf_event_paranoid=1`)?
- [ ] JMC ou ferramenta de análise de JFR disponível para o time de ops?
- [ ] Runbook de "como fazer dump de JFR em incidente" documentado?
- [ ] Alertas configurados para CPU > 80%, heap > 85%, thread count > threshold?

### Diagnóstico de performance (durante investigação)

- [ ] Aguardou warm-up do JIT antes de iniciar profiling?
- [ ] Usou carga representativa durante o profiling (não dados sintéticos)?
- [ ] Coletou tanto CPU quanto wall-clock flame graphs?
- [ ] Coletou allocation profile para verificar GC pressure?
- [ ] Verificou duração mínima de profiling para capturar comportamento periódico?
- [ ] Anotou timestamp de início e fim do profiling para correlacionar com métricas?
- [ ] Baseline medido (throughput/latência) antes de qualquer mudança?
- [ ] Re-profile após fix para confirmar melhoria proporcional?
- [ ] Resultado documentado com: before/after metrics + flame graph antes/depois?

---

## 11. Deep Dive — Nível Expert

### Eventos JFR customizados com threshold e stacktrace

```java
// Evento de alta granularidade: captura apenas operações lentas
import jdk.jfr.*;

@Label("Database Query")
@Description("Tracks individual DB query execution")
@Threshold("10 ms")  // só registra se durar > 10ms
@StackTrace(true)    // inclui stack trace no evento
@Category({"Database", "Performance"})
public class QueryEvent extends jdk.jfr.Event {
    @Label("SQL") String sql;
    @Label("Row Count") int rowCount;
    @Label("Connection Pool Size") int poolSize;
}

// Uso:
QueryEvent event = new QueryEvent();
event.sql = sql;
event.begin();
try {
    result = executeQuery(sql);
    event.rowCount = result.size();
} finally {
    event.poolSize = pool.getActiveConnections();
    event.commit();  // descarta se durou < 10ms (threshold)
}

// Analisar no JMC: eventos QueryEvent com duração > 10ms + stack trace
// → sabe exatamente qual código gerou queries lentas
```

### async-profiler: converter para JFR para análise no JMC

```bash
# async-profiler pode gerar arquivo JFR (sem safepoint bias) para análise no JMC:
./asprof -d 60 -o jfr -f cpu-nobiased.jfr <pid>

# Combinar: usar async-profiler para CPU sampling + JFR para eventos JVM:
# Os dois podem rodar simultaneamente — analisar no JMC os eventos JVM
# e o arquivo JFR do async-profiler para CPU sem bias
```

### JVMTI: como profilers se conectam à JVM

JVMTI (JVM Tool Interface) é a API C que profilers usam:

```c
// Simplificação do que async-profiler faz internamente:

// 1. Registrar como agente:
JNIEXPORT jint JNICALL Agent_OnAttach(JavaVM *vm, char *options, void *reserved) {
    jvmtiEnv *jvmti;
    vm->GetEnv((void **)&jvmti, JVMTI_VERSION_1_2);

    // 2. Habilitar AsyncGetCallTrace:
    jvmtiCapabilities caps;
    jvmti->GetPotentialCapabilities(&caps);
    jvmti->AddCapabilities(&caps);

    // 3. Instalar signal handler:
    struct sigaction sa;
    sa.sa_sigaction = sigprof_handler;
    sigaction(SIGPROF, &sa, nullptr);

    // 4. Iniciar timer com perf_event_open:
    start_timer(interval_ms);
    return JNI_OK;
}

// 5. No handler: capturar stack sem safepoint:
void sigprof_handler(int sig, siginfo_t *info, void *context) {
    ASGCT_CallFrame frames[MAX_FRAMES];
    ASGCT_CallTrace trace = {env, 0, frames};
    AsyncGetCallTrace(&trace, MAX_FRAMES, context->uc_mcontext);
    // Registrar frames no hash map de contagens
}
```

### Profiling de código nativo com JNI/Panama

Quando o bottleneck está em código nativo (JNI, FFM), async-profiler pode incluir frames nativos:

```bash
# Habilitar frames de C/C++ nativo:
./asprof -d 60 -e cpu --cstack fp -f cpu-native.html <pid>
# --cstack fp: capturar call stack nativa via frame pointers
# Requer: compilar código nativo com -fno-omit-frame-pointer

# Resultado: flame graph misto Java + C/C++
# Identificar qual função nativa está consumindo tempo
```

### Continuous Profiling: produções de escala

Para sistemas com centenas de instâncias, profiling manual é inviável. Continuous Profiling automatiza a coleta:

```
Arquitetura de continuous profiling:

JVM instance 1 ──→ async-profiler agente ──→ Parca/Pyroscope/Grafana Phlare
JVM instance 2 ──→ async-profiler agente ──→ (servidor central de profiling)
JVM instance N ──→ async-profiler agente ──↗

Funcionalidades:
  - Flame graphs agregados de múltiplas instâncias
  - Comparação before/after deploy
  - Diff flame graphs: "o que mudou entre v1.0 e v1.1?"
  - Alertas em aumento de hotspot específico
```

```bash
# Pyroscope (open-source, CNCF):
java -javaagent:pyroscope.jar \
     -Dpyroscope.server.address=http://pyroscope:4040 \
     -Dpyroscope.application.name=my-service \
     -Dpyroscope.profiling.interval=10ms \
     -jar app.jar
```

### async-profiler: interpretar frames [unknown] e [inlined]

```
Situações especiais no flame graph:

[unknown] frames:
  → Código JIT compilado sem mapas de debug disponíveis
  → Ocorre em código inlineado agressivamente pelo C2
  → Solução: -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining
  → async-profiler 3.0+: --cstack dwarf para desmapear inlining

[j] prefixo:
  → Método Java interpretado (não JIT-compilado)
  → Indica código que está sendo compilado ou de cold path

[stub] frames:
  → Stubs do HotSpot (ex: arraycopy, write barriers de GC)
  → Muitos stubs de arraycopy → excesso de cópias de array

native frames (sem []):
  → Código C/C++ nativo (JVM, JNI, system calls)
```

---

## 12. Exercícios

### Básico

**B1 — Leitura de flame graph:**
Dado um flame graph com a seguinte estrutura (em texto):

```
[40%] handleRequest → processOrder → ObjectMapper.readValue → JsonParser.parse
[35%] handleRequest → processOrder → ObjectMapper.readValue → JsonDeserializer
[15%] handleRequest → queryDatabase → PreparedStatement.execute → SocketRead
[10%] outros
```

Responda: (a) Qual é o bottleneck principal? (b) Onde você focaria a otimização? (c) O que o frame `SocketRead` indica sobre o tipo de bottleneck?

*Resposta esperada:* (a) `ObjectMapper.readValue` com 75% do tempo total. (b) Reduzir serialização: cache, formato binário, ou eliminar round-trip desnecessário. (c) `SocketRead` indica I/O bloqueante (latência de rede/banco) — os 15% representam wall-clock time esperando resposta.

---

**B2 — Escolha de ferramenta:**
Para cada cenário, indique a melhor ferramenta e modo:

a) CPU está em 95%, latência está alta, suspeita de loop infinito.
b) Latência p99 está alta mas CPU está em 30%.
c) Heap crescendo gradualmente, GC Full a cada hora.
d) Incidente de 4h atrás, aplicação voltou ao normal.
e) Tight loop matemático que pode ter safepoint bias.

*Respostas:* a) `async-profiler -e cpu` — CPU alta; b) `async-profiler -e wall` — latência sem CPU; c) `async-profiler -e alloc` + heap dump; d) JFR ring buffer dump (se estiver ativo); e) `async-profiler -e cpu` — sem safepoint bias, vs JFR que teria bias.

---

**B3 — Configuração de JFR:**
Escreva o comando completo para iniciar JFR em produção com: rolling buffer de 4h, máximo de 500MB, settings de profile, e exportar automaticamente para `/var/log/jfr/app.jfr` a cada hora.

---

### Intermediário

**I1 — Diagnóstico de alocação:**
O JFR mostra que GC Minor ocorre a cada 2 segundos com heap de 4GB. O flame graph de alocação mostra:

```
45% → String.format() ← LogService.log()
30% → ArrayList() ← QueryBuilder.build()
15% → byte[] ← ObjectMapper.writeValueAsBytes()
```

Identifique os três problemas, explique o impacto de cada um em GC, e proponha fixes.

---

**I2 — Comparação JFR vs async-profiler:**
Você profile a mesma aplicação por 60 segundos com JFR e async-profiler. Os resultados mostram:

- JFR: método `tightLoop()` = 2% do CPU time.
- async-profiler: método `tightLoop()` = 67% do CPU time.

Explique a discrepância. O que caracteriza `tightLoop()` para causar essa diferença? Como você confirma a hipótese?

*Resposta esperada:* `tightLoop()` é um loop sem safepoints (provavelmente compilado para código nativo pelo C2 sem backward branch safepoints). JFR nunca o amostra porque o timer sempre chega no início ou fim do loop, nunca dentro. async-profiler usa SIGPROF que interrompe em qualquer ponto. Confirmar: `-XX:+PrintCompilation` mostrará `tightLoop()` compilado; `javap -c` mostrará ausência de safepoint polls no bytecode.

---

### Avançado

**A1 — Evento JFR customizado:**
Implemente um evento JFR `CacheEvent` para rastrear operações de cache (hit/miss, chave, tempo de resposta). O evento deve: (a) ser registrado apenas para operações > 5ms, (b) incluir stack trace, (c) ser visível como "Cache Performance" no JMC. Demonstre com código de integração em um `CacheService`.

---

**A2 — Análise de continuous profiling:**
Você tem um diff de flame graph entre v2.3 e v2.4 de seu serviço. Em v2.4, `JsonSerializer.serialize()` aumentou de 5% para 23% do CPU time. Descreva o processo completo de investigação: quais commits mudaram, como confirmar que é a causa, e quais opções de fix você avaliaria.

---

**A3 — Diagnóstico end-to-end:**
Um serviço de pagamentos tem p99 = 4.200ms sob carga. CPU = 40%, heap = 60%, thread dump mostra 480 threads em WAITING. Você tem JFR com rolling buffer de 2h. Descreva o processo completo de diagnóstico com os comandos exatos que executaria, interpretação dos resultados esperados, e como você distinguiria entre os candidatos: (a) thread pool esgotado, (b) lock contention, (c) GC pause, (d) I/O lento.

---

## 13. Resumo Executivo

- **Meça antes de otimizar** — o bottleneck raramente está onde parece; profilers revelam em minutos o que análise visual não encontra em dias.
- **JFR é a ferramenta de observabilidade contínua** — overhead < 1%, sempre ligado, captura GC, locks, I/O, threads; com rolling buffer é o "black box recorder" da JVM.
- **async-profiler é a ferramenta de diagnóstico cirúrgico** — sem safepoint bias, 1–3% de overhead, CPU/alloc/wall/lock; ideal para diagnóstico específico.
- **Safepoint bias é real e perigoso** — profilers tradicionais (JVisualVM, VisualVM) subestimam código em tight loops; use async-profiler para código intensivo de CPU.
- **CPU profiling ≠ wall-clock profiling** — CPU mostra onde a thread processa; wall-clock mostra onde o tempo real vai (inclui I/O, locks, sleep); use wall-clock para serviços REST.
- **JFR rolling buffer é obrigatório em produção** — incidentes que passam ficam sem diagnóstico sem ele; 200MB, 2h de histórico, < 1% overhead.
- **Flame graphs são fáceis de ler** — largura = tempo; frames largos no topo sem filhos = hotspot real; frames estreitos = ignorar.
- **Alocação é tão importante quanto CPU** — excesso de alocação causa GC pressure e p99 alto mesmo com CPU aparentemente razoável.
- **Observer Effect existe** — instrumentação pesada altera o comportamento que você quer medir; prefira sampling de baixo overhead.
- **Sempre medir antes e depois** — sem baseline, não é possível confirmar que o fix funcionou; re-profile com as mesmas condições.

---

## 14. Próximo Módulo

Este módulo introduziu as duas ferramentas fundamentais de profiling da JVM: JFR para observabilidade contínua e async-profiler para diagnóstico sem safepoint bias. Você aprendeu a iniciar profiling, interpretar flame graphs, e diagnosticar os três tipos principais de problema: CPU, memória, e latência por bloqueio.

O **Módulo 1.6.2 — Flame Graphs: Leitura e Interpretação Avançada** aprofunda exclusivamente o skill de ler e interpretar flame graphs. Você aprenderá a identificar padrões específicos: "platôs" (código que não chama nada — hotspot real), "torres" (call stacks profundas — overhead de abstração), "tijolos" (código de infraestrutura inerte), e off-CPU flame graphs (onde threads passam o tempo fora da CPU). Com JFR e async-profiler como instrumentos e flame graphs como linguagem, você terá o kit completo para diagnosticar qualquer problema de performance na JVM.

---

*Fontes canônicas:*

| Fonte | Por que ler |
|---|---|
| JEP 328 — Java Flight Recorder | Especificação e decisões de design do JFR |
| Brendan Gregg — "The Flame Graph" (USENIX LISA 2016) | Paper e talk definitivos sobre flame graphs |
| async-profiler — ProfilingModes.md (GitHub) | Documentação completa dos modos de profiling |
| Scott Oaks — *Java Performance* (O'Reilly 2020), Cap. 3 | Profiling tools: JFR, JMC, async-profiler na prática |
| Nitsan Wakart — "Safepoints: Meaning, Side Effects and Overheads" (blog) | A referência sobre safepoint bias |
| Pyroscope / Grafana Phlare docs | Continuous profiling em escala |
