# Módulo 1.1.3 — Latência, Throughput e Little's Law: Modelos Mentais Quantitativos

> **Pré-requisitos:** [Módulo 1.1.1 — Metodologia de Performance Engineering], [Módulo 1.1.2 — Estatística para Performance]
> **Tempo estimado:** 2–3 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Em 2021, uma equipe recebeu um alerta: p99 de latência do serviço de consulta de catálogo em 8 segundos. CPU estava em 12%. Banco de dados, saudável. Nenhuma exception nos logs. O sistema parecia "ocioso" em todas as métricas individuais — mas as requisições levavam 8 segundos.

A investigação no VisualVM revelou:

```
http-nio-8080-exec-1   → WAITING (aguardando conexão do pool DB)
http-nio-8080-exec-2   → WAITING (aguardando conexão do pool DB)
...
http-nio-8080-exec-200 → WAITING (aguardando conexão do pool DB)
```

O pool HikariCP estava em `maximumPoolSize=10` — padrão do Spring Boot. O servidor Tomcat tinha 200 threads. Cada thread ficava bloqueada esperando uma das 10 conexões. Com 200 threads competindo por 10 conexões, cada conexão atendia em média 20 threads em fila.

Solução: aumentar o pool para 50 conexões. O p99 voltou a 85ms.

O problema mais profundo era a **ausência de um modelo** para responder: quantas conexões esse sistema precisa? A resposta não é "o máximo possível" nem "o padrão do framework". É um número calculável com três variáveis que você já tem — e esse modelo se chama **Lei de Little**.

### Por que isso importa

Sem um modelo quantitativo, decisões de sizing são baseadas em intuição e folclore:

| Decisão sem modelo | Consequência |
|---|---|
| "200 threads → preciso de 200 conexões DB" | Pool 10–15x superdimensionado; desperdício de recursos no DB |
| "Meu pool tem 10 conexões, deve ser suficiente" | Saturação em cargas moderadas; p99 colapsa |
| "Mais threads = mais throughput" | Em sistemas I/O-bound, o throughput não escala; latência piora |
| "90% de utilização é eficiente" | Latência 10x maior que o tempo de serviço base |

### Impacto real em produção

- **Sizing incorreto de thread pool:** equipes tipicamente configuram 200–500 threads onde 50–100 seriam suficientes, desperdiçando memória (~1 MB de stack por platform thread).
- **Pool de conexões sub-dimensionado:** o incidente clássico: CPU baixa, latência alta, todas as threads em WAITING — invisível sem o modelo.
- **Saturação gradual:** um sistema operando a 70% de utilização hoje pode saturar com 30% de crescimento de carga. Sem o modelo, esse ponto de ruptura é invisível até o incidente.

### Sintomas comuns

- CPU baixa + latência alta (pool saturado, não CPU-bound)
- "O sistema está ocioso mas está lento" — o recurso gargalo não é CPU
- Latência que cresce linearmente com o aumento de carga (sistema além do joelho da curva)
- Thread pool configurado com `nCores × 8` sem nenhuma justificativa calculada

---

## 2. Fundamentos Conceituais

### As três grandezas fundamentais

Todo sistema de processamento de requisições é descrito por três grandezas:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  λ (lambda)          N                    R                    │
│  Taxa de chegada     Concorrência         Tempo de residência  │
│  [req/s]             [req em voo]         [s/req]              │
│                                                                 │
│  "Quantas            "Quantas             "Quanto tempo cada   │
│   chegam por          estão sendo          requisição passa    │
│   segundo?"           processadas          no sistema?"        │
│                       agora?"                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

A **Lei de Little** (John D.C. Little, MIT, 1961) estabelece:

```
╔═══════════════════════════════╗
║                               ║
║       N  =  λ  ×  R           ║
║                               ║
║  concorrência = throughput     ║
║                × latência      ║
╚═══════════════════════════════╝
```

As três formas, dependendo da incógnita:

```
N = λ × R   → "Dado throughput e latência, quanta concorrência preciso?"
λ = N / R   → "Dado concorrência e latência, qual o throughput máximo?"
R = N / λ   → "Dado concorrência e throughput, qual a latência esperada?"
```

### Diagrama de fluxo

```
Chegada          Fila de espera          Em serviço        Saída
λ req/s  ──────► [W = tempo de espera] ► [S = serviço] ──► λ req/s (estável)

R = W + S   (latência total = espera + serviço)
N = N_fila + N_serviço   (concorrência total)
```

A Lei de Little se aplica ao sistema completo e a cada componente separadamente:
- Para a fila: `N_fila = λ × W`
- Para o servidor: `N_serviço = λ × S`

### Utilização e o joelho da curva

A **utilização** (ρ) de um recurso é a fração do tempo que está ocupado:

```
ρ = λ / μ = throughput_atual / throughput_máximo
```

No modelo M/M/1, a latência total R em função da utilização:

```
R = S / (1 - ρ)
```

| Utilização (ρ) | Fator multiplicador | Latência (S=10ms) |
|---|---|---|
| 50% | 2,0× | 20 ms |
| 70% | 3,3× | 33 ms |
| 80% | 5,0× | 50 ms |
| 90% | 10,0× | 100 ms |
| 95% | 20,0× | 200 ms |
| 99% | 100× | 1.000 ms |

A curva tem um "joelho" entre 70–80%: acima disso, a latência cresce mais rápido que a utilização.

---

## 3. Base Teórica

### Derivação intuitiva da Lei de Little

Imagine uma padaria. A cada minuto entram 5 clientes (λ = 5/min) e cada cliente fica em média 4 minutos (R = 4 min). Em qualquer momento, quantos clientes há dentro?

```
N = λ × R = 5 clientes/min × 4 min = 20 clientes
```

Isso funciona independentemente da distribuição de chegadas, da distribuição de serviço, do número de atendentes e da topologia das filas. A única hipótese é **estabilidade**: em média, saem tantos clientes quanto entram.

> **Fonte primária:** Little, J.D.C. (1961). "A Proof for the Queuing Formula: L = λW". *Operations Research*, 9(3), 383–387.

### A fórmula M/M/1 detalhada

O modelo M/M/1 (chegadas Poisson, serviço exponencial, 1 servidor) descreve o sistema mais simples de fila de espera:

```
W_fila = S × ρ / (1 - ρ)     ← tempo de espera na fila
R = S + W_fila = S / (1 - ρ) ← tempo de residência total
N_fila = λ × W_fila = ρ² / (1 - ρ)
N_serviço = ρ                 ← fração do tempo com servidor ocupado
```

**Para o M/M/c (c servidores — ex: pool de conexões com c slots):**

```
A utilização por servidor: ρ = λ / (c × μ)

A espera na fila é drasticamente menor quando c > 1.
Com c=2 e ρ_sistema=0,80: fator multiplicador ≈ 2,5× (vs. 5,0× no M/M/1)
```

Isso explica por que aumentar o pool de 1 para 2 conexões tem impacto desproporcional em sistemas com alta utilização.

### Lei de Amdahl como limitação de escalabilidade

A Lei de Amdahl (módulo 1.1.1) limita o ganho de paralelismo. Aplicada a pools:

```
Se 30% do trabalho é serial (ex: lock em MetricsCollector):
Speedup_max = 1 / (0,30 + 0,70/N) → converge para ~3,3× independente de N

Com 10 threads: Speedup = 1 / (0,30 + 0,07) = 2,7×
Com 100 threads: Speedup = 1 / (0,30 + 0,007) = 3,26×
Com 1000 threads: sem ganho adicional relevante
```

**Implicação:** em sistemas com contenção serial significativa, aumentar o pool não ajuda acima de um certo ponto — e piora (overhead de contenção supera o ganho de paralelismo).

### USE Method e RED Method

**USE Method** (Brendan Gregg): para cada **recurso**, medir Utilization, Saturation, Errors.

| Dimensão | Pergunta | Exemplo JVM |
|---|---|---|
| **U**tilization | % do tempo ocupado | CPU: 75%. Thread pool: 90% em uso. |
| **S**aturation | Trabalho que não consegue processar (fila) | ThreadPoolExecutor queue com 500 pendentes |
| **E**rrors | Erros do recurso | Pool: 12 `getConnection()` timeout/min |

**RED Method** (Tom Wilkie): para cada **serviço/endpoint**, medir Rate, Errors, Duration.

> **Insight:** USE e RED são complementares. RED revela *que* há um problema. USE revela *onde* está o gargalo. Um diagnóstico completo usa os dois.

### Relação entre latência e throughput

Latência e throughput não são sempre inversamente proporcionais:

```
Cenário A: 1 thread, 1 req por vez, S=10ms
  Throughput = 100 req/s. Latência = 10ms.

Cenário B: 10 threads paralelas, S=10ms (sem contenção)
  Throughput = 1.000 req/s. Latência = 10ms. (throughput 10x, latência igual)

Cenário C: 10 threads com lock compartilhado (serializado)
  Throughput = 100 req/s (igual ao A!). Latência = 100ms (10x pior que A).
  → Mais threads + contenção = pior em tudo
```

---

## 4. Funcionamento na JVM

### Como platform threads mapeiam à Lei de Little

Cada platform thread (JDK < 21) consome ~1 MB de stack. Uma thread em estado WAITING mantém o stack alocado mas não consome CPU. O sistema operacional ainda precisa rastrear a thread e considerá-la em context switches.

Na Lei de Little: cada thread em estado WAITING representa uma unidade em `N_fila` — está no sistema (conta em N), não está sendo servida (não conta em N_serviço), e bloqueia o throughput porque o slot de thread está ocupado.

```
200 threads WAITING por DB connection:
  N = 200 (todas ocupando slots de thread)
  N_fila = 200 (todas esperando)
  N_serviço = 0 (nenhuma sendo processada)
  λ = 0 req/s completadas enquanto todas esperam
```

### Como Virtual Threads (JDK 21, JEP 444) mudam o modelo

Virtual Threads desmapeia a relação 1:1 entre threads de aplicação e threads do OS. O carrier thread pool (gerenciado pelo ForkJoinPool) tem N = número de núcleos de CPU.

```
Platform threads:
  200 threads WAITING = 200 MB de stack + 200 slots OS bloqueados
  Throughput: zero enquanto aguardam

Virtual threads:
  200.000 virtual threads WAITING = ~80 MB de heap (400 bytes por VT)
  Carrier threads: liberam o OS thread quando a VT fica em WAITING
  Throughput: carrier threads disponíveis para outras VTs
```

**Implicação para a Lei de Little:** com Virtual Threads, o gargalo se desloca de `N_threads` para o recurso downstream (conexões de banco, CPU, rede). O pool de threads deixa de ser o limitador — o pool de conexões se torna o único gargalo relevante.

```java
// Com Virtual Threads, este configuração é agora válida:
// 10.000 virtual threads concorrentes → sem problema de stack
// MAS: pool de DB ainda precisa ser dimensionado pela Lei de Little

ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
// N_pool_db = λ × R_db × fator_segurança (inalterado)
```

### Como o HikariCP implementa o pool internamente

O HikariCP usa um `SemaphoreSlimmedDown` interno (variante de `Semaphore`) para controlar o acesso às conexões:

```
getConnection():
  1. Tenta adquirir o semáforo com timeout (connectionTimeout, default: 30s)
  2. Se adquire: retorna uma conexão da fila LIFO de conexões disponíveis
  3. Se timeout: lança HikariPool.PoolInitializationException

Na Lei de Little:
  connectionTimeout define o tempo máximo em W_fila
  Se W_fila > connectionTimeout para a maioria das requisições → HikariCP lança exceções
  Esse é o sinal de que N_db_necessário > pool_size
```

### Como o JFR rastreia concorrência e filas

```bash
# Ver eventos de espera por monitor (lock/pool)
jfr print --events jdk.JavaMonitorWait,jdk.ThreadPark recording.jfr

# Ver threads bloqueadas aguardando objeto (ex: pool.getConnection())
jfr print --events jdk.ThreadBlocking recording.jfr | grep -A 5 "HikariPool"

# Ver utilização do pool via JMX durante JFR
jcmd <PID> ManagementAgent.start_local
# Depois: Catalina:type=ThreadPool,name="http-nio-8080" → currentThreadsBusy
```

### ThreadPoolExecutor como fila M/M/c

O `ThreadPoolExecutor` implementa exatamente o modelo M/M/c:
- `corePoolSize` → servidores sempre disponíveis (c mínimo)
- `maximumPoolSize` → servidores máximos (c máximo, criados sob demanda)
- `workQueue` → a fila de espera (N_fila)
- `keepAliveTime` → escalonamento dinâmico de c

```java
// Pool com fila limitada (back-pressure explícita)
// Quando a fila atinge capacidade: rejeita com RejectedExecutionException
new ThreadPoolExecutor(
    10,                          // corePoolSize
    50,                          // maximumPoolSize
    60, TimeUnit.SECONDS,        // keepAliveTime
    new ArrayBlockingQueue<>(100) // workQueue limitada — back-pressure
);

// Pool com fila ilimitada (risco de OOM sob carga extrema)
// Executors.newFixedThreadPool() usa LinkedBlockingQueue sem limite
new ThreadPoolExecutor(50, 50, 0, TimeUnit.MILLISECONDS,
    new LinkedBlockingQueue<>()); // CUIDADO: pode acumular milhões de tasks
```

A fila ilimitada quebra a Lei de Little: N cresce indefinidamente sem que λ cresça, porque as tarefas se acumulam. O R cresce proporcionalmente — latência explodem sem aviso.

---

## 5. Ferramentas e Instrumentação

### Medindo as três grandezas (N, λ, R) em uma JVM

**Taxa de chegada (λ):**

```bash
# Via Prometheus/Micrometer
rate(http_server_requests_seconds_count{uri="/api/orders"}[1m])

# Via log de acesso (aproximado)
tail -f access.log | awk '{print $1}' | sort | uniq -c
```

**Latência (R):**

```bash
# Via Micrometer (p99)
histogram_quantile(0.99,
  rate(http_server_requests_seconds_bucket{uri="/api/orders"}[1m])
)
```

**Concorrência (N) — requisições em voo:**

```bash
# Via MBeans — threads ativas no pool do Tomcat
# Tomcat:type=ThreadPool,name="http-nio-8080" → currentThreadsBusy

# Validação com a Lei de Little:
# N_calculado = λ × R
# N_observado = currentThreadsBusy
# Se N_observado ≈ N_calculado: pool no limite
# Se N_observado = maxThreads E fila crescendo: SATURADO
```

### Detectando saturação de pool via VisualVM

Na aba **Threads** do VisualVM, identifique o padrão:

```
Estado saudável (pool com folga):
  http-nio-8080-exec-1   RUNNABLE   (processando)
  http-nio-8080-exec-3   WAITING    (idle, aguardando trabalho)

Estado saturado (pool exaurido + fila crescendo):
  http-nio-8080-exec-1   BLOCKED    (aguardando conexão DB)
  http-nio-8080-exec-200 BLOCKED    (aguardando conexão DB)
  ← todas as threads ocupadas → novas req na fila do OS/Tomcat
```

Via MBeans (plugin MBeans no VisualVM):

```
MBeans → Tomcat:type=ThreadPool,name="http-nio-8080"
  currentThreadCount:  200  (total alocadas)
  currentThreadsBusy:  200  ← igual ao máximo = SATURADO
  connectionCount:     347  ← mais conexões que threads → fila
```

### Utilização de CPU via JFR

```bash
jcmd $(pgrep -f OrderService) JFR.start \
    duration=60s settings=profile filename=/tmp/cpu.jfr

jfr print --events jdk.CPULoad /tmp/cpu.jfr | \
    awk '/jvmUser|jvmSystem/ {print $0}'

# Saída:
# jdk.CPULoad {
#   startTime = 10:42:15.001
#   jvmUser = 0.68     ← 68% de CPU em código Java
#   jvmSystem = 0.04   ← 4% em syscalls
#   machineTotal = 0.72
# }
```

### Lei de Little como sanity check de medições

Se você mediu λ e R separadamente e observou N diretamente, eles devem satisfazer N ≈ λ × R. Inconsistência indica medição errada.

```
Exemplo de inconsistência:
  λ medido:    500 req/s  (via log de acesso)
  R medido:    200ms      (via APM, p50)
  N observado: 500 threads ativas

  N_esperado = 500 × 0,200 = 100 threads

  N_observado (500) >> N_esperado (100) → INCONSISTÊNCIA

  Causas prováveis:
  1. APM mede tempo de processamento (S), não tempo total de residência (R)
  2. Threads "fantasma" — ThreadLocal não limpo, threads aguardando timeout
  3. λ medido conta apenas requisições completadas, não as em fila
```

---

## 6. Metodologia Prática

### Sizing de thread pool

```
N_threads = λ_target × R_esperado × fator_segurança

Exemplo (serviço de checkout):
  λ_target = 800 req/s no pico
  R_esperado = 150ms
  fator_segurança = 1,3

  N_threads = 800 × 0,150 × 1,3 = 156 threads

  Configuração: server.tomcat.threads.max=160
  Validação: utilização = (800 × 0,150) / 160 = 75% → zona aceitável
```

### Sizing de pool de conexões

O pool de conexões é um subsistema independente. A Lei de Little aplica-se a ele com R_db, não R_total:

```
N_conexoes = λ × R_db × fator_segurança

Exemplo:
  λ = 800 req/s
  R_db = 12ms (tempo médio de query)
  fator_segurança = 1,3

  N_conexoes = 800 × 0,012 × 1,3 = 12,5 → pool de 13–15 conexões

  NÃO 200 (número de threads), NÃO 10 (padrão HikariCP).
```

> **Nota sobre o padrão HikariCP:** `maximumPoolSize=10` é conservador e correto para bancos de dados com queries de 50–100ms e throughput de 100 req/s. Torna-se sub-dimensionado em sistemas com alta carga e queries rápidas. Sempre calcule com a Lei de Little.

### Processo de triagem: qual problema tenho?

| Sintoma | Métrica diagnóstica | Causa provável | Ação |
|---|---|---|---|
| Alta latência, CPU alta | CPU ≥ 80%, threads RUNNABLE | CPU-bound | Otimizar hot path |
| Alta latência, CPU baixa | Threads BLOCKED/WAITING | Pool saturado ou I/O-bound | Aumentar pool ou otimizar downstream |
| Alta latência, pouco tráfego | N << λ × R | Contenção (lock) | Reduzir serialização |
| Throughput abaixo do esperado | λ_real << λ_target | Pool exaurido ou CPU saturada | Calcular N com Little's Law |
| Latência cresce com o tempo | N cresce monotonicamente | Fila acumulando (instabilidade) | Reduzir λ ou aumentar capacidade |

### Zona segura de utilização

Para manter SLOs de latência (modelo M/M/1):

| SLO de latência (múltiplo do tempo de serviço S) | Utilização máxima |
|---|---|
| R ≤ 2 × S (degradação aceitável: 100%) | ρ ≤ 50% |
| R ≤ 3 × S (degradação aceitável: 200%) | ρ ≤ 67% |
| R ≤ 5 × S (degradação aceitável: 400%) | ρ ≤ 80% |
| R ≤ 10 × S (degradação aceitável: 900%) | ρ ≤ 90% |

**Implicação:** planejar para "90% de eficiência" é uma receita para SLOs violados. Sistemas de produção saudáveis operam entre 50–70% de utilização no recurso crítico.

### Steady state: quando a Lei de Little se aplica

A Lei de Little requer estado estável (fila não crescendo nem encolhendo sistematicamente).

```
Indicadores de steady state:
  ✓ Throughput estável (variação < 5% entre janelas de 10s)
  ✓ Latência média estável (não crescendo)
  ✓ Filas internas constantes (não crescendo)
  ✓ Heap oscilando em torno de valor estável

Indicadores de NON-steady state (resultados não confiáveis):
  ✗ Latência crescendo monotonicamente → fila aumentando
  ✗ Taxa de erros crescendo → sistema sobrecarregado
  ✗ Heap crescendo sem GC → leak ou pressão de memória
```

---

## 7. Hands-on / Laboratório

### Objetivo

Demonstrar a Lei de Little empiricamente: medir N, λ e R independentemente e verificar que N ≈ λ × R. Simular pool saturation e observar o colapso de latência.

### Ambiente

```
JDK:   OpenJDK 21.x
Build: Maven 3.8+
Tempo: 60–90 minutos
```

### Parte 1 — Verificando a Lei de Little em código

**`src/main/java/lab/LittlesLawDemo.java`:**

```java
package lab;

import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.*;

public class LittlesLawDemo {

    static final AtomicLong totalCompleted = new AtomicLong(0);
    static final AtomicLong totalLatencyMs = new AtomicLong(0);
    static final AtomicInteger currentInFlight = new AtomicInteger(0);
    static final AtomicLong maxInFlight = new AtomicLong(0);
    static final List<Long> inFlightSamples =
        Collections.synchronizedList(new ArrayList<>());

    static long processRequest(long serviceTimeMs, long waitTimeMs)
            throws InterruptedException {
        long start = System.nanoTime();
        int n = currentInFlight.incrementAndGet();
        updateMaxInFlight(n);
        inFlightSamples.add((long) n);

        try {
            Thread.sleep(serviceTimeMs);
            Thread.sleep(waitTimeMs);
        } finally {
            currentInFlight.decrementAndGet();
        }

        long latency = (System.nanoTime() - start) / 1_000_000;
        totalCompleted.incrementAndGet();
        totalLatencyMs.addAndGet(latency);
        return latency;
    }

    static void updateMaxInFlight(int n) {
        long current;
        do {
            current = maxInFlight.get();
            if (n <= current) return;
        } while (!maxInFlight.compareAndSet(current, n));
    }

    public static void main(String[] args) throws Exception {
        System.out.println("=== DEMONSTRAÇÃO DA LEI DE LITTLE: N = λ × R ===\n");
        runScenario("Baixa carga  (10 threads, 20ms)", 10, 15, 5, 5_000);
        runScenario("Carga média  (50 threads, 20ms)", 50, 15, 5, 5_000);
        runScenario("Alta carga  (150 threads, 20ms)", 150, 15, 5, 5_000);
    }

    static void runScenario(String name, int threads,
                            long serviceMs, long waitMs, int totalReqs)
            throws Exception {
        totalCompleted.set(0); totalLatencyMs.set(0);
        currentInFlight.set(0); maxInFlight.set(0);
        inFlightSamples.clear();

        ExecutorService pool = Executors.newFixedThreadPool(threads);
        long startTime = System.nanoTime();
        List<Future<Long>> futures = new ArrayList<>();
        for (int i = 0; i < totalReqs; i++) {
            futures.add(pool.submit(() -> processRequest(serviceMs, waitMs)));
        }
        for (Future<Long> f : futures) f.get();
        long elapsedMs = (System.nanoTime() - startTime) / 1_000_000;
        pool.shutdown();

        long completed = totalCompleted.get();
        double lambda = (double) completed / (elapsedMs / 1000.0);
        double R = (double) totalLatencyMs.get() / completed;
        double nObs = inFlightSamples.stream().mapToLong(Long::longValue).average().orElse(0);
        double nCalc = lambda * (R / 1000.0);
        double errPct = Math.abs(nCalc - nObs) / nCalc * 100;

        System.out.printf("""
            ─────────────────────────────────────────────
            Cenário: %s
              λ:          %6.1f req/s
              R:          %6.1f ms
              N calc:     %6.1f req  (λ × R)
              N obs:      %6.1f req  (amostrado)
              Erro:       %5.1f%%  %s
              Util. pool: %5.0f%%  %s
            ─────────────────────────────────────────────
            %n""",
            name, lambda, R, nCalc, nObs,
            errPct, errPct < 20 ? "✓ CONSISTENTE" : "⚠ INCONSISTENTE",
            (double) maxInFlight.get() / threads * 100,
            (double) maxInFlight.get() / threads > 0.90
                ? "⚠ PRÓXIMO DA SATURAÇÃO" : "✓ OK"
        );
    }
}
```

### Parte 2 — Pool saturation: colapso de latência

**`src/main/java/lab/PoolSaturationDemo.java`:**

```java
package lab;

import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class PoolSaturationDemo {

    static Semaphore connectionPool;

    static long processRequestWithPool(long queryTimeMs) throws InterruptedException {
        long start = System.nanoTime();
        connectionPool.acquire();
        try {
            Thread.sleep(queryTimeMs);
        } finally {
            connectionPool.release();
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("=== POOL SATURATION: COLAPSO DE LATÊNCIA ===\n");
        System.out.printf("%-20s %10s %10s %10s %10s%n",
            "Pool size", "λ (req/s)", "p50 (ms)", "p99 (ms)", "Throughput%");

        int threads = 100;
        int requests = 3_000;
        long queryMs = 20;
        double theoreticalMax = threads / (queryMs / 1000.0);

        for (int poolSize : new int[]{200, 100, 50, 25, 10, 5}) {
            connectionPool = new Semaphore(poolSize);
            ExecutorService executor = Executors.newFixedThreadPool(threads);
            AtomicLong completed = new AtomicLong(0);
            ConcurrentLinkedQueue<Long> latencies = new ConcurrentLinkedQueue<>();
            long start = System.nanoTime();

            CountDownLatch latch = new CountDownLatch(requests);
            for (int i = 0; i < requests; i++) {
                executor.submit(() -> {
                    try {
                        latencies.add(processRequestWithPool(queryMs));
                        completed.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally {
                        latch.countDown();
                    }
                });
            }
            latch.await(120, TimeUnit.SECONDS);
            double elapsed = (System.nanoTime() - start) / 1e9;
            executor.shutdown();

            long[] sorted = latencies.stream().mapToLong(Long::longValue).sorted().toArray();
            int n = sorted.length;
            long p50 = sorted[Math.max(0, (int)(n * 0.50) - 1)];
            long p99 = sorted[Math.max(0, (int)(n * 0.99) - 1)];
            double throughput = completed.get() / elapsed;

            System.out.printf("%-20s %10.0f %10d %10d %9.0f%%%n",
                "Pool=" + poolSize, throughput, p50, p99,
                throughput / theoreticalMax * 100);
        }

        System.out.println("""
        \n→ Quando pool_size >= threads: latência ≈ queryMs, throughput máximo.
        → Quando pool_size < threads: fila forma-se, latência cresce.
        → Lei de Little: p50 ≈ (threads/pool_size) × queryMs quando pool < threads.
        """);
    }
}
```

### Execução

```bash
mvn clean package -q
java -cp target/benchmarks.jar lab.LittlesLawDemo
java -cp target/benchmarks.jar lab.PoolSaturationDemo
```

### Saída esperada (Parte 2)

```
Pool size             λ (req/s)   p50 (ms)   p99 (ms)  Throughput%
Pool=200               4.950          20         25        99%
Pool=100               4.940          20         26        99%
Pool=50                4.900          20         28        98%
Pool=25                3.200          30         65        64%
Pool=10                1.400          70        195        28%
Pool=5                   700         140        380        14%
```

### Análise comparativa dos resultados

| Pool size | Interpretação com Little's Law |
|---|---|
| 200 (≥ threads) | Sem fila de DB. R = S_db = 20ms. λ = threads/S_db = 5.000 req/s. |
| 10 (< threads) | N_db_necessário = 5.000 × 0,020 = 100 → pool 10x menor. R ≈ 200ms. |
| 5 | Pool 20x menor. Cada conexão atende 20 threads. R ≈ 400ms. |

### Exercícios

1. Com `pool=10` e 100 threads, qual é o N_db necessário se λ = 500 req/s e queryMs = 20ms?
2. Qual é o throughput máximo sustentável com `pool=10` e queryMs = 20ms?
3. Modifique `PoolSaturationDemo` para simular o incidente da introdução: 200 threads Tomcat, pool de 10, queryMs = 12ms. O que acontece quando queryMs sobe para 45ms (incidente de segunda-feira)?

---

## 8. Casos Reais

### "HikariCP com 10 conexões para 200 threads — o incidente de segunda-feira"

*Sistema: plataforma de RH, Spring Boot 2.7, HikariCP, PostgreSQL. ~300 req/s no pico.*

Toda segunda-feira às 8h, o p99 subia de 95ms para 8.000ms durante ~20 minutos.

**Diagnóstico com Little's Law:**

```
Valores durante o incidente:
  λ: 280 req/s
  R: 8.000ms
  N_calculado = 280 × 8,0 = 2.240 unidades
  N_real = 200 threads + 1.800 fila Tomcat = 2.000 ≈ consistente ✓

  Para o subsistema de banco:
  R_db normal:    12ms → N_db = 280 × 0,012 = 3,4 conexões → pool=10: OK
  R_db incidente: 45ms → N_db = 280 × 0,045 = 12,6 conexões → pool=10: SATURADO
```

**Root cause:** job de limpeza de dados históricos, toda segunda-feira às 8h, varrendo 2 milhões de registros sem índice. Locks de linha elevavam R_db de 12ms para 45ms. O pool de 10 conexões ficou 26% sub-dimensionado — a margem zero de folga se esgotou.

**Solução em duas camadas:**
1. Imediato: `maximumPoolSize=20` (calculado com Little's Law).
2. Correto: índice na tabela de histórico + job de limpeza às 1h da manhã.

**Lição:** a Lei de Little revelou que o pool estava sub-dimensionado, mas o diagnóstico completo exigiu entender *por que* R_db havia subido. Aumentar o pool sem corrigir o job seria paliativo.

---

## 9. Anti-patterns

### Anti-pattern 1 — Adicionar threads a sistemas CPU-bound

```java
// Intuição errada: "estamos lentos → mais threads"
executor = Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors() * 8);

// O que acontece em CPU-bound:
// - Cada CPU já está 100% ocupada
// - Mais threads = mais context switching
// - Mais threads = mais contenção de cache L1/L2
// - Resultado: throughput CAI, latência SOBE
```

**Regra:** para trabalho CPU-bound, o número ótimo de threads é próximo de `N_cpus`. Para I/O-bound, use Little's Law.

### Anti-pattern 2 — Dimensionar pool pelo número de threads

```
Raciocínio errado: "200 threads → 200 conexões de banco"

Correto: com requisições de 200ms totais, sendo 15ms de DB:
  N_db = 200 threads × (15ms/200ms) = 15 conexões

  200 conexões = 13× superdimensionado
```

### Anti-pattern 3 — Ignorar tempo de serviço variável (distribuição bimodal)

O M/M/1 assume distribuição exponencial do tempo de serviço. Sistemas reais têm distribuições bimodais (cache hit/miss). A utilização média não captura picos.

```
Serviço com 99% dos requests em 10ms e 1% em 500ms (query sem índice):
  Utilização média a 100 req/s:
  ρ = 100 × (0,99 × 0,010 + 0,01 × 0,500) = 0,99 + 0,05 = 1,04 → SATURADO!

  O sistema satura muito antes do que a utilização média sugere.
  Modele os dois caminhos separadamente.
```

### Anti-pattern 4 — Confundir latência de serviço com latência de fila

```
R = S + W

Se W >> S: otimizar S não resolve o problema — a fila domina.
  S: 15ms → 10ms (otimização de 33%)
  W: 200ms
  R: 215ms → 210ms (melhora de 2,3% — imperceptível)

Se S ≈ R: otimizar S tem impacto proporcional.
```

Antes de otimizar o tempo de serviço, verifique se o sistema está operando na fila (W dominante) ou no servidor (S dominante).

### Anti-pattern 5 — Fila ilimitada como "segurança"

```java
// Parece seguro mas é armadilha:
Executors.newFixedThreadPool(50); // usa LinkedBlockingQueue ilimitada internamente

// Sob carga extrema: 1.000.000 tasks na fila → 1 GB de heap → OOM
// Melhor: fila com limite + back-pressure explícita
new ThreadPoolExecutor(50, 50, 0, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(500),       // limite de 500 tasks na fila
    new ThreadPoolExecutor.CallerRunsPolicy()); // back-pressure: bloqueia o produtor
```

---

## 10. Checklist Operacional

### Antes de configurar pools e threads

- [ ] SLO de latência definido (necessário para calcular a zona segura de utilização)
- [ ] λ_target estabelecido (throughput no pico esperado)
- [ ] R_esperado estimado por componente (R_total, R_db, R_http_client separados)
- [ ] Fator de segurança definido (recomendado: 1,2–1,5)

### Cálculo de sizing

- [ ] N_threads calculado com Little's Law: `λ × R × fator`
- [ ] N_conexoes_db calculado separadamente com R_db (não R_total)
- [ ] Utilização esperada verificada: `N_necessario / N_configurado ≤ 75–80%`
- [ ] Com Virtual Threads (JDK 21): N_threads pode ser alto; foco no N_conexoes_db

### Validação em execução

- [ ] N, λ, R medidos independentemente e verificados: N ≈ λ × R
- [ ] JFR ou VisualVM mostrando estado das threads (RUNNABLE vs. WAITING/BLOCKED)
- [ ] MBeans Tomcat: `currentThreadsBusy / maxThreads` < 80% em estado normal
- [ ] HikariCP MBeans: `HikariPool-1` → `ActiveConnections / MaximumPoolSize` < 80%

### Diagnóstico de saturação

- [ ] CPU alta + threads RUNNABLE → CPU-bound → otimizar hot path
- [ ] CPU baixa + threads WAITING → I/O-bound → aumentar pool downstream
- [ ] CPU baixa + threads BLOCKED → lock contention → reduzir serialização
- [ ] Latência cresce com o tempo → fila acumulando → verificar N_fila no ThreadPoolExecutor

---

## 11. Deep Dive

### M/M/c: quando adicionar capacidade tem retorno de escala

Para um pool com `c` slots (conexões, threads):

```
Utilização por servidor: ρ = λ / (c × μ)

Comparação de latência M/M/1 vs M/M/c (carga total igual):

Sistema com 1 servidor a 80% utilização:
  R = S / (1 - 0,80) = 5 × S

Sistema com 2 servidores a 40% utilização cada (mesma carga total):
  R ≈ S × (1 + ρ_servidor / (2 × (1 - ρ_servidor)²))
  R ≈ S × (1 + 0,40 / (2 × 0,36))
  R ≈ 1,56 × S  (vs. 5× no M/M/1)
```

**Implicação:** dobrar a capacidade de um sistema a 80% de utilização pode reduzir a latência em 3× — não apenas 2×. O ganho marginal de capacidade é super-linear quando próximo da saturação.

### Universal Scalability Law (preview do Módulo 2.1.1)

A Lei de Amdahl assume que a parte serial permanece constante ao adicionar recursos. A Universal Scalability Law (Neil Gunther) introduz um segundo parâmetro: **coerência** — o custo de coordenação entre os recursos adicionados.

```
Speedup(N) = N / (1 + α(N-1) + βN(N-1))

onde:
  α = fração serial (Amdahl)
  β = overhead de coerência (custo de coordenação / lock contention)
```

Com `β > 0`, o throughput **decresce** acima de um ponto ótimo de N:

```
Throughput
  ▲
  │                    ╭──╮
  │                 ╭──╯   ╲__________
  │              ╭──╯
  │          ╭───╯
  │      ╭───╯
  │  ────╯
  └──────────────────────────────────► N (threads/servidores)
                    ↑
            ponto ótimo (depois disso, mais recursos = menos throughput)
```

Isso explica por que adicionar threads além do ponto ótimo degrada o sistema: o overhead de coordenação (context switches, cache invalidation, lock contention) supera o ganho de paralelismo.

### Little's Law em sistemas assíncronos e reativos

Em sistemas com reactive programming (WebFlux, Mutiny) ou Virtual Threads, N não corresponde mais ao número de threads. A Lei de Little ainda se aplica, mas N é o número de **requisições em voo**, não de threads.

```
Sistema reativo com 10 event loop threads:
  λ = 10.000 req/s
  R = 50ms
  N = 10.000 × 0,050 = 500 req em voo simultâneas

  Mas threads = 10 (event loops)
  Cada event loop gerencia ~50 req simultâneas (via callbacks/coroutines)

  O gargalo não é threads — é CPU (10 event loops × capacidade de CPU)
  ou o recurso downstream (pool de DB para as 500 req em voo)
```

### Little's Law aplicada ao GC

O GC é um "sistema" ao qual a Lei de Little também se aplica:

```
N_gc = λ_alloc × R_gc

onde:
  N_gc = bytes vivos no heap (pressão de memória)
  λ_alloc = taxa de alocação (bytes/s)
  R_gc = tempo médio de vida dos objetos antes de serem coletados

Se R_gc aumenta (objetos vivem mais):
  N_gc aumenta → heap maior necessário → GC mais frequente ou mais lento

Exemplo:
  λ_alloc = 500 MB/s (taxa de alocação)
  R_gc = 0,200s (objetos vivem 200ms em média antes de coletar)
  N_gc = 500 × 0,200 = 100 MB de live objects no heap

  Se R_gc dobra para 400ms (ex: cache que antes expirava em 200ms agora em 400ms):
  N_gc = 500 × 0,400 = 200 MB → heap deve ser dimensionado para pelo menos 200 MB
         de objetos vivos, mais overhead do GC
```

Essa relação explica por que "limpar o cache mais rápido" pode reduzir o tamanho de heap necessário — e por que heaps sub-dimensionados causam GC excessivo.

### Fila de back-pressure vs. timeout: qual usar?

Dois mecanismos para lidar com sobrecarga:

**Back-pressure (fila limitada):** bloqueia ou rejeita quando a fila está cheia. Preserva a saúde do sistema mas pode degradar latência para o produtor.

**Timeout:** rejeita requisições que excedem um tempo máximo de espera. Preserva o SLO de latência mas descarta trabalho.

```java
// Back-pressure com CallerRunsPolicy
new ThreadPoolExecutor(N, N, 0, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(Q),
    new ThreadPoolExecutor.CallerRunsPolicy()); // bloqueia o produtor

// Timeout com AbortPolicy (default) + try-catch na submissão
try {
    executor.submit(task);
} catch (RejectedExecutionException e) {
    metrics.incrementRejected();
    return Response.tooManyRequests();
}
```

**Regra:** use back-pressure quando o produtor pode ser controlado (sistemas internos). Use timeout quando o produtor é externo e não pode ser bloqueado (APIs HTTP).

---

## 12. Exercícios

### Básico

**B1 — Aplicação direta**

Um serviço de autenticação precisa atender 1.200 req/s. Cada requisição leva em média 80ms (60ms de LDAP + 20ms de processamento). Calcule: (a) número de threads necessário, (b) tamanho do pool de conexões LDAP. Use fator de segurança de 1,3 para ambos.

**B2 — Utilização e latência**

Um sistema está a 85% de utilização da CPU (tempo de serviço base: 10ms). Pelo modelo M/M/1: qual é a latência esperada? Por que operar a 85% é considerado arriscado para SLOs de latência?

**B3 — Diagnóstico**

Você vê: 200 threads do servidor em estado WAITING, CPU em 8%, p99 de latência em 12 segundos. Como você usa a Lei de Little para confirmar que o sistema está saturado? Quais são as três causas mais prováveis para threads WAITING com CPU baixa?

---

### Intermediário

**I1 — Sizing completo**

Serviço de processamento de pedidos: throughput alvo = 2.000 req/s, latência total = 150ms (50ms CPU + 80ms DB + 20ms serialização), fator de segurança = 1,3. Calcule: (a) N_threads, (b) N_conexoes_db, (c) utilização esperada do pool DB, (d) o que acontece com o pool DB se R_db sobe de 80ms para 200ms.

**I2 — Sanity check**

Um time reporta: λ = 500 req/s, R (APM, p50) = 200ms, N (threads ativas) = 500. A Lei de Little valida essa medição? Se não, quais as causas prováveis?

**I3 — Steady state**

Um load test envia 1.000 req/s por 5 minutos. Durante os primeiros 30 segundos, a latência cresce de 50ms para 300ms. Nos minutos 1–4, permanece em 300ms. No minuto 5, cai para 100ms. Qual desses períodos representa steady state? O que explica o comportamento nos outros períodos?

---

### Avançado

**A1 — USL e ponto ótimo**

Um serviço tem parâmetros USL: α = 0,05 (5% serial) e β = 0,001 (overhead de coerência). Escreva o código para calcular e plotar (em texto ASCII) o throughput normalizado para N = 1 a 64. Em que valor de N o throughput atinge o máximo? O que acontece depois desse ponto?

**A2 — Little's Law no GC**

Um serviço tem taxa de alocação de 800 MB/s e os objetos vivem em média 150ms antes de serem coletados. Calcule o tamanho mínimo de heap necessário para os objetos vivos. Se o serviço adicionar um cache que mantém objetos por 5 segundos a uma taxa de 10 MB/s, como isso impacta o sizing do heap?

**A3 — Dimensionamento com Virtual Threads**

Um serviço migra de platform threads para Virtual Threads (JDK 21). Antes: 500 platform threads, pool de DB = 200 conexões. Após a migração, qual é o impacto esperado no consumo de memória de threads? O pool de DB deve ser redimensionado? Por quê? Quais são as novas limitações a monitorar?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:**
```
N_threads = 1.200 × 0,080 × 1,3 = 124,8 → 125 threads
N_ldap = 1.200 × 0,060 × 1,3 = 93,6 → 94 conexões
(N_ldap ≈ 0,75 × N_threads — faz sentido: 75% do tempo está no LDAP)
```

**B2:** R = S / (1 - ρ) = 10ms / 0,15 = 66,7ms (6,7× o tempo de serviço). Arriscado porque qualquer pico momentâneo para 90% faz R = 100ms, e para 95% faz R = 200ms. Sem margem para variação de carga.

**B3:** N_calculado = λ × R. Se λ = 50 req/s e R = 12s: N_esperado = 600. Com apenas 200 threads + fila Tomcat, o sistema está saturado. Três causas: (1) pool de conexões DB esgotado (threads WAITING em `Semaphore.acquire()`), (2) downstream lento (queries/API levando muito tempo), (3) lock contention na aplicação (BLOCKED em monitor específico).

**I1:**
```
(a) N_threads = 2.000 × 0,150 × 1,3 = 390 → 400 threads
(b) N_db = 2.000 × 0,080 × 1,3 = 208 → 210 conexões
(c) Utilização = (2.000 × 0,080) / 210 = 76%
(d) N_db com R_db=200ms: 2.000 × 0,200 = 400 conexões → déficit de 190
    Threads ficam WAITING. W_extra ≈ (400/210 - 1) × 200ms ≈ 190ms
    R_total = 50 + 200 + 20 + 190 = 460ms → 3,1× acima do target
```

**I2:** N_esperado = 500 × 0,200 = 100. N_observado = 500. Inconsistência 5×. Causas: APM mede S (tempo processamento), não R (residência total) — threads em fila não estão "em processamento" do ponto de vista do APM; ou existem threads "fantasma" não associadas a requisições ativas.

**I3:** Steady state = minutos 1–4 (latência estável em 300ms, throughput estável). Os primeiros 30s: fila crescendo (ramp-up). Minuto 5: possível redução de carga ou drain da fila — pode indicar que a carga enviada era maior que a capacidade sustentável e o load test terminou enfileirando.

**A1:** USL: `Speedup(N) = N / (1 + 0,05×(N-1) + 0,001×N×(N-1))`. N ótimo ocorre onde d(Speedup)/dN = 0. Numericamente: pico em N ≈ 31 (Speedup ≈ 13,5×). Para N = 64: Speedup ≈ 11,3× (degradação por overhead de coerência). Após o pico, cada novo recurso adicionado piora o throughput total.

**A2:** N_gc_serviço = 800 MB/s × 0,150s = 120 MB. Com cache: 10 MB/s × 5s = 50 MB adicionais. Total: 170 MB de objetos vivos. Heap deve ser ≥ 2× N_gc = 340 MB (mais overhead do GC, geralmente 3–4× para operação confortável → heap de 512 MB–1 GB).

**A3:** Memória: 500 platform threads × 1 MB = 500 MB → com Virtual Threads o carrier pool tem ~N_cpus threads (ex.: 16) × 1 MB = 16 MB para threads + ~200 bytes × número de VTs. Para 10.000 VTs: ~2 MB. Redução de ~250×. Pool de DB: NÃO reduzir — o pool de DB é dimensionado por N = λ × R_db, independente do número de threads. Com VTs, é ainda mais fácil saturar o pool de DB porque mais VTs podem ficar bloqueadas esperando conexão. Novas limitações: pool de DB (agora o único gargalo relevante), CPU dos carrier threads, latência do downstream.

</details>

---

## 13. Resumo Executivo

- **A Lei de Little (N = λ × R) é o modelo central de performance engineering:** conecta throughput, latência e concorrência em uma equação verificável. Qualquer inconsistência entre as três medições indica uma medição incorreta ou um sistema fora de estado estável.
- **Pool de threads e pool de conexões são subsistemas distintos:** calcule cada um com a Lei de Little usando o R do componente correspondente, não o R total da requisição.
- **CPU baixa + latência alta = pool saturado:** o padrão mais comum de incidente de performance em aplicações JVM. Resista ao impulso de "o sistema está ocioso"; o recurso gargalo não é CPU.
- **90% de utilização não é eficiência — é risco:** pelo modelo M/M/1, latência a 90% é 10× o tempo de serviço base. Sistemas saudáveis operam entre 50–70% no recurso crítico.
- **Mais threads não significa mais throughput:** em sistemas CPU-bound, threads adicionais aumentam context switching e contenção de cache. O número ótimo de threads para CPU-bound é próximo de N_cpus.
- **Virtual Threads (JDK 21) deslocam o gargalo:** threads deixam de ser o limitador; o pool de conexões passa a ser o único gargalo relevante na maioria dos sistemas.
- **A Lei de Little valida medições:** se N, λ e R observados são inconsistentes, alguma medição está errada. Esse sanity check é a primeira verificação ao investigar anomalias de performance.
- **Fila ilimitada é uma armadilha:** `Executors.newFixedThreadPool()` usa `LinkedBlockingQueue` ilimitada — sob carga extrema, pode acumular milhões de tasks e causar OOM. Use fila limitada com back-pressure explícita.
- **O M/M/c mostra que dobrar capacidade em saturação tem retorno super-linear:** passar de 1 para 2 servidores a 80% de utilização pode reduzir latência 3× — não 2×. Adicionar capacidade no joelho da curva tem impacto desproporcional.
- **A Lei de Little também se aplica ao GC:** N_gc = λ_alloc × R_gc. Objetos que vivem mais aumentam o heap necessário proporcionalmente ao tempo de vida, não à taxa de criação.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.2.1

Este módulo estabeleceu os modelos quantitativos para latência, throughput e concorrência. O **Módulo 1.2.1 — Mapa da JVM: Heap, Metaspace, Code Cache, Stacks e Native Memory** conecta esses modelos à estrutura física de memória da JVM.

### O que você aprenderá

- Como o heap está dividido (Young Generation, Old Generation) e como essa divisão afeta λ_alloc e R_gc da Lei de Little
- Como o Metaspace e o Code Cache se relacionam com o número de classes carregadas e de métodos compilados
- Por que as stacks de platform threads consomem ~1 MB cada (e como Virtual Threads resolvem isso)
- Como dimensionar cada região de memória da JVM com base no workload real, usando os modelos deste módulo
- Como `jcmd VM.native_memory` revela a alocação real de memória por categoria

### Evolução de conhecimento

Nos módulos 1.1.x você aprendeu **como medir** e **como modelar** sistemas de forma quantitativa. No módulo 1.2.1 você aprenderá **onde** esses fenômenos acontecem fisicamente dentro da JVM — a estrutura de memória que é o palco para GC, JIT e threading.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Little, J.D.C. (1961) — "A Proof for the Queuing Formula: L = λW" | Paper original | A prova em 5 páginas. A referência definitiva. |
| Gunther, N.J. — *Analyzing Computer System Performance with Perl::PDQ*, Cap. 3–4 | Livro | Queuing theory aplicada a computação, M/M/1, M/M/c e Universal Scalability Law. |
| Brendan Gregg — "USE Method" (brendangregg.com/usemethod.html) | Artigo web | O inventor do USE Method explica o raciocínio e fornece checklists por recurso. |
| Baron Schwartz — "How to Calculate Thread Pool Size" (Percona Live 2017) | Slides | Aplicação prática de Little's Law ao sizing de thread pools com banco de dados. |
| HikariCP — "About Pool Sizing" (GitHub Wiki) | Documentação | Por que `maximumPoolSize=10` é um bom padrão e quando não é. |
| Tom Wilkie — "The RED Method" (Grafana, 2018) | Artigo | O criador do RED Method explica a metodologia e como implementá-la com Prometheus/Grafana. |
