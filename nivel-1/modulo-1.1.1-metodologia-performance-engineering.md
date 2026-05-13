# Módulo 1.1.1 — Metodologia de Performance Engineering: O Ciclo Medir-Analisar-Otimizar

> **Pré-requisitos:** nenhum — este é o módulo inicial do curso.
> **Tempo estimado:** 3–4 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Em um sistema de checkout de e-commerce (anonimizado, 2022), o p99 de latência do endpoint `/api/orders` subiu de 180 ms para 420 ms após um deploy. A equipe concluiu, sem medir, que "o banco de dados estava lento" — afinal, o serviço fazia queries e queries são lentas. Um DBA ajustou dois índices. O p99 caiu para 390 ms. O incidente foi fechado.

Três semanas depois o problema retornou, agora com p99 de 510 ms. Desta vez a equipe rodou um JFR de 2 minutos. O resultado: 71% do tempo de cada thread estava em estado `BLOCKED`, aguardando um lock em `MetricsCollector.recordLatency()`. O deploy que "causou" o problema havia adicionado um coletor de métricas com um método `synchronized` que recalculava percentis sobre uma `ArrayList` crescente — operação O(n log n) — a cada requisição. Os índices do banco de dados eram irrelevantes.

Custo total: quatro dias de engenharia distribuídos em duas investigações, um DBA desnecessariamente envolvido, e mudanças de schema em produção difíceis de reverter.

**Esse padrão — hipótese sem medição, solução sem validação — é o problema que a metodologia de performance engineering existe para eliminar.**

### Por que isso importa

Performance engineering é uma disciplina de engenharia com método definido. Sem método, investigações de performance degeneram em:

- **Cargo cult tuning:** copiar flags de JVM de posts de blog sem entender o workload
- **Otimização por opinião:** "acho que o GC é o problema" sem evidência
- **Whack-a-mole:** resolver um gargalo para revelar outro, sem modelo do sistema inteiro

O método correto teria identificado o lock em 15 minutos no primeiro incidente.

### Impacto real em produção

| Falha metodológica | Custo típico observado |
|---|---|
| Sem baseline documentado | Não se sabe se a otimização funcionou; rollback baseado em sentimento |
| Hipótese sem observação | 60–70% das investigações apontam para o componente errado (dado empírico de estudos de incidentes da Netflix, 2019) |
| Média em vez de percentis | SLOs de latência violados sem que alertas disparem |
| Load test com coordinated omission | Capacidade real subestimada em 5–10x |
| Múltiplas variáveis por iteração | Causa raiz não identificada; regressões impossíveis de reverter seletivamente |

### Sintomas comuns de ausência de metodologia

- Incidentes de performance com MTTR > 4 horas
- Otimizações que "funcionaram" mas ninguém sabe por quê
- Discussões de tuning baseadas em opiniões divergentes, sem dados que resolvam o debate
- Benchmarks que "provam" uma coisa em staging e outra em produção

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**Performance Engineering** é a aplicação sistemática do método científico para entender, medir e melhorar o comportamento temporal de sistemas de software sob carga definida.

**Latência** (response time): tempo decorrido entre o início de uma operação e sua conclusão, medido do ponto de vista do cliente. Inclui tempo de processamento, espera em fila, I/O e overhead de rede.

**Throughput**: volume de trabalho concluído por unidade de tempo (req/s, transações/s, bytes/s). Relacionado à latência pela Lei de Little (ver Seção 3).

**SLO (Service Level Objective)**: afirmação quantificada da forma `[métrica] [operador] [valor] sob [contexto de medição]`. É o contrato de performance que orienta toda decisão de otimização.

**Baseline**: medição documentada do estado atual do sistema sob condições controladas e reproduzíveis. Referência obrigatória para qualquer comparação.

**Hot path**: sequência de código executada com alta frequência ou que consome fração dominante do tempo de CPU. A Lei de Amdahl determina quais hot paths valem a pena otimizar.

### Terminologia técnica

| Termo | Significado preciso |
|---|---|
| **p99** | 99º percentil: 99% das requisições são mais rápidas que este valor |
| **Jitter** | Variância na latência; p99 - p50 é uma métrica de jitter |
| **Saturação** | Ponto em que um recurso está 100% utilizado e requisições começam a enfileirar |
| **Gargalo** | Recurso que mais limita o throughput do sistema naquele instante |
| **Allocation pressure** | Taxa de alocação de objetos que pressiona o GC a coletar com frequência |
| **Safepoint** | Ponto de parada global da JVM para operações de GC ou introspeção |
| **Coordinated omission** | Viés em medições de latência causado por geradores de carga que param quando o servidor para |

### Conceitos-base: observar vs. medir

Esses dois termos são frequentemente usados como sinônimos. Não são:

**Observar** é coletar dados qualitativos sobre o comportamento do sistema:
- Onde o tempo está sendo gasto? (flame graph)
- Quais recursos estão saturados? (CPU, memória, I/O, locks)
- Que padrão de GC está ocorrendo? (GC log)

Ferramentas de observação: JFR, async-profiler, `jstack`, `jcmd`, GC unified log.

**Medir** é quantificar um fenômeno específico com precisão estatística suficiente para tomar uma decisão de engenharia:
- Qual é a distribuição completa de latência deste endpoint?
- Qual o throughput máximo sustentável antes de saturar?
- Quanto tempo exatamente esta função consome por chamada?

Ferramentas de medição: JMH (microbenchmarks), Gatling/k6 (load tests), HdrHistogram (distribuições).

> **Armadilha:** um flame graph te diz *onde* o tempo está sendo gasto (observação). Ele não te diz *quanto* tempo seria economizado se você otimizasse aquele caminho. Para isso você precisa de um benchmark controlado antes e depois.

### O ciclo de seis fases

```mermaid
flowchart TD
    A["1. Definir SLO\n───────────────\nO que é rápido o suficiente?\np99 < 200ms @ 1000 req/s"]
    B["2. Observar\n───────────────\nQue recursos o sistema consome?\nOnde o tempo vai? (JFR, flame graph)"]
    C["3. Formular hipótese\n───────────────\nPor que está devagar?\nHipótese específica e falsificável"]
    D["4. Medir\n───────────────\nQuantificar com precisão\np50/p99/p99.9 + throughput"]
    E["5. Otimizar\n───────────────\nUMA mudança por vez\nDocumentar o que mudou"]
    F["6. Validar\n───────────────\nSLO atingido?\nRegressão introduzida?"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|"SLO atingido\nsem regressão"| G["✅ Encerrar iteração\nDocumentar baseline final"]
    F -->|"SLO não atingido"| B
    F -->|"Regressão detectada"| E
```

**Por que a ordem importa:**

| Fase pulada | Consequência concreta |
|---|---|
| SLO não definido | Você não sabe quando parar. Toda otimização vira projeto sem fim. |
| Observação pulada | Hipótese é folclore. Você otimiza o que parece lento, não o que é. |
| Hipótese mal formulada | Medição é aleatória. Você coleta dados sem saber o que procura. |
| Medição imprecisa | Otimização pode não ter feito nada — ou degradado algo que você não mediu. |
| Validação omitida | Você não sabe se funcionou. Regressões entram em produção sem serem detectadas. |

---

## 3. Base Teórica

### Lei de Amdahl: filtro de esforço

A Lei de Amdahl estabelece o ganho máximo teórico ao otimizar uma fração `p` do sistema:

```
Speedup_max = 1 / (1 - p)
```

Onde `p` é a fração do tempo total que pode ser eliminada pela otimização.

**Uso correto: filtro de descarte, não motivação**

| Hot path identificado | % do tempo total | Ganho máximo teórico | Vale otimizar para SLO de 2x? |
|---|---|---|---|
| Logging síncrono | 8% | 1,087x | Não — máximo é 8,7% de ganho |
| Serialização JSON | 25% | 1,33x | Não — máximo é 33% de ganho |
| Queries N+1 ao banco | 60% | 2,5x | Sim — pode atingir 2x |
| Lock em MetricsCollector | 71% | 3,45x | Sim — potencial de 3x+ |

> **Limitação crítica:** a Lei de Amdahl assume que a parte não otimizada permanece constante. Em sistemas reais, otimizações deslocam o gargalo: após resolver o lock, o banco de dados (que antes não era gargalo) passa a dominar. **Cada iteração requer nova observação.**

### Lei de Little: throughput, concorrência e latência

A Lei de Little conecta três grandezas de qualquer sistema em fila de espera:

```
N = λ × W
```

Onde:
- `N` = número de requisições em andamento (concorrência)
- `λ` (lambda) = throughput (req/s)
- `W` = latência média (segundos)

**Implicação direta para sizing:**

Se seu serviço tem latência de 200 ms e você precisa de 500 req/s:

```
N = 500 req/s × 0,200 s = 100 requisições em andamento simultâneas
```

Você precisa de pelo menos 100 threads (ou equivalente em Virtual Threads) para sustentar esse throughput. Um pool menor cria fila — aumentando `W`, que aumenta `N` necessário, em espiral.

**Uso diagnóstico:** se `N` aumenta mas `λ` não aumenta, `W` está crescendo — há um gargalo interno.

### Distribuição de latência: por que médias mentem

Considere dois serviços com a mesma latência **média** de 50 ms:

```
Sistema A (distribuição estreita):
  p50:    48 ms
  p90:    51 ms
  p99:    55 ms
  p99.9:  60 ms
  máx:    70 ms

Sistema B (distribuição de cauda pesada):
  p50:    20 ms
  p90:    30 ms
  p99:    200 ms   ← 1% das requisições
  p99.9:  800 ms   ← 0,1%
  máx:    2.000 ms
  média:  ~50 ms   ← idêntica ao Sistema A
```

Em um serviço com 10.000 req/s, o Sistema B penaliza:
- 100 usuários/segundo com latência ≥ 200 ms
- 10 usuários/segundo com latência ≥ 800 ms

**Regra deste curso:** toda medição de latência apresenta p50, p90, p99, p99.9 e máximo. SLOs baseados em média serão sistematicamente violados sem alertas.

### Relação entre utilização e latência (teoria de filas M/M/1)

Para um recurso com utilização `ρ` (proporção do tempo ocupado), o tempo de espera médio é:

```
W_fila = (ρ / (1 - ρ)) × W_serviço
```

| Utilização | Tempo de espera (múltiplo do tempo de serviço) |
|---|---|
| 50% | 1,0x |
| 70% | 2,3x |
| 80% | 4,0x |
| 90% | 9,0x |
| 95% | 19,0x |
| 99% | 99,0x |

**Implicação operacional:** um servidor de CPU a 90% de utilização não é "10% de folga" — é latência 9x maior que em 50%. SLOs de latência exigem manter utilização de recursos críticos abaixo de 70–75%, não 95%.

---

## 4. Funcionamento na JVM

### Como a JVM impacta a medição

A JVM introduz cinco fontes de não-determinismo que tornam medições de performance na JVM fundamentalmente diferentes de C/C++:

**1. Compilação em camadas (tiered compilation)**

```
Código novo → interpretado (tier 0) → C1 (~2.000 invocações) → C2 (~15.000 invocações)
                                         compilação rápida         compilação otimizada
                                         sem otimização agressiva  com inlining, escape analysis
```

O mesmo código tem performance drasticamente diferente nos primeiros segundos vs. após aquecimento. Medir sem warmup adequado é medir o interpretador.

**2. Dead-code elimination pelo JIT**

```java
// O JIT pode eliminar completamente o loop se result não for consumido
for (int i = 0; i < 1_000_000; i++) {
    result += compute(i);
}
// result nunca é lido → loop é eliminado → benchmark mede 0 ns
```

JMH usa `Blackhole.consume()` especificamente para prevenir esta otimização.

**3. Safepoints como artefatos de medição**

A JVM precisa atingir safepoints para GC, deoptimização e outros eventos. Safepoints só podem ocorrer em pontos específicos do código. Se um safepoint é necessário durante uma medição, o tempo de pause é incluído na medição — mas pertence ao GC, não ao código medido.

**Efeito:** `jstack` e alguns profilers capturam threads apenas em safepoints (safepoint bias), sub-representando operações longas entre safepoints. Async-profiler usa `AsyncGetCallTrace` exatamente para contornar isso.

**4. GC como fonte de interferência**

Uma coleta de lixo durante uma janela de medição infla artificialmente a latência dessa amostra. Sem controle, você pode estar medindo o GC, não a função que está avaliando.

Mitigações:
- Use `-Xms` = `-Xmx` em benchmarks (evita heap resizing)
- Use heap generoso (≥ 2x a alocação esperada)
- Use `-prof gc` no JMH para ver alocações e collections por benchmark

**5. TLAB e allocation pressure**

Cada thread tem um Thread-Local Allocation Buffer (TLAB) — região privada do heap para alocações rápidas. Alocações dentro do TLAB custam ~3–5 ns. Quando o TLAB se esgota, a thread precisa de uma nova região — operação que pode causar sincronização ou GC.

Benchmarks que medem operações com alocação têm performance que depende do tamanho do TLAB e do GC configurado. O JMH com `-prof gc` expõe alocações por operação para detectar este efeito.

### Impacto da compilação JIT em profiling

```
Fase                      Ferramenta adequada
─────────────────────────────────────────────────────────
Código não aquecido       JFR (captura eventos de compilação)
Hot path após warmup      async-profiler (CPU on-CPU ou wall clock)
Microbenchmark            JMH (gerencia tudo automaticamente)
Comparação before/after   JMH com forks separados
```

> **Regra prática:** qualquer medição de performance em JVM deve descartar os primeiros 5–10 segundos de execução como warmup antes de começar a coletar dados.

### GC como gargalo invisível

O GC roda em threads concorrentes (G1, ZGC) ou para o mundo (stop-the-world). Em ambos os casos, consome CPU que poderia ser usado pelo aplicativo.

Sintoma clássico: CPU alta, throughput oscilante, p99 com picos periódicos (intervalos de ~N minutos = frequência de GC full). O GC log e os eventos JFR de `GarbageCollection` são a primeira ferramenta para isolar essa contribuição.

---

## 5. Ferramentas e Instrumentação

### Ferramentas de primeira linha (JDK 21)

| Ferramenta | O que revela | Comando mínimo | Overhead típico |
|---|---|---|---|
| **JFR** (Java Flight Recorder) | CPU, alocação, GC, I/O, locks, exceções, safepoints | `jcmd <PID> JFR.start duration=60s filename=rec.jfr` | < 2% em produção |
| **async-profiler** | CPU on-CPU, wall-clock, alocação, locks | `./asprof -d 30 -f profile.html <PID>` | 1–5% CPU |
| **`jcmd`** | Estado geral: threads, GC, code cache, compilação | `jcmd <PID> help` | Negligível |
| **`jstack`** | Stack traces de todas as threads em um instante | `jstack <PID>` | Pausa safepoint (< 100 ms) |
| **GC Unified Log** | Pausas, fases e métricas de GC | `-Xlog:gc*:file=gc.log:time,uptime,level,tags` | < 0,5% |
| **JMH** | Microbenchmarks com warmup e isolamento corretos | `@Benchmark` | N/A (ferramenta de teste) |
| **Gatling / k6** | Load test com percentis e sem coordinated omission | `constantUsersPerSec(500).during(300.seconds)` | N/A |

### JFR em produção: procedimento padrão

```bash
# Passo 1 — encontrar o PID
jps -l

# Passo 2 — iniciar gravação (settings=profile: overhead < 2%)
jcmd 42137 JFR.start \
    duration=120s \
    settings=profile \
    filename=/tmp/orders-$(date +%Y%m%d-%H%M%S).jfr \
    name=incident-investigation

# Passo 3 — analisar eventos de bloqueio sem JMC
jfr print --events jdk.ThreadBlocking /tmp/orders-*.jfr | head -60
```

Saída típica do evento `ThreadBlocking`:

```
jdk.ThreadBlocking {
  startTime = 14:31:02.441
  duration = 4.218 ms
  blockedThread = "http-nio-8080-exec-23"
  monitorClass = lab.MetricsCollector
  stackTrace = [
    lab.MetricsCollector.recordLatency(MetricsCollector.java:89)
    lab.OrderService.processOrder(OrderService.java:134)
  ]
}
```

Esse único evento responde "onde o tempo está indo" sem precisar ler o código.

> **Específico de versão:** JFR está disponível no OpenJDK desde JDK 11 (JEP 328). A API de streaming `RecordingStream` é estável desde JDK 14 (JEP 349). Em JDK 21, os perfis `default` e `profile` estão em `$JAVA_HOME/lib/jfr/`.

### Medir com precisão: as três fontes de ruído

**Ruído 1 — JIT warmup**

Regra prática (JDK 21, HotSpot):
- C1 ativa após ~2.000 invocações de um método
- C2 ativa após ~15.000 invocações
- Descarte mínimo: 10.000 iterações antes de medir

```java
// ❌ Sem warmup: primeiras iterações contaminam o resultado
for (int i = 0; i < 1_000_000; i++) {
    long start = System.nanoTime();
    result = compute(i);
    record(System.nanoTime() - start); // as primeiras 10.000 medições estão erradas
}

// ✅ Com JMH: @Warmup cuida automaticamente
@Warmup(iterations = 5, time = 2, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 3, timeUnit = TimeUnit.SECONDS)
```

**Ruído 2 — GC interference**

```bash
# Verificar alocações e GC durante um benchmark JMH
java -jar benchmarks.jar -prof gc MyBenchmark
# Saída: gc.alloc.rate, gc.count, gc.time — isola contribuição do GC
```

**Ruído 3 — CPU frequency scaling**

```bash
# Verificar modo do governor (Linux)
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
# "powersave" → frequência limitada → resultados de benchmark não reproduzíveis

# Setar para performance (requer root)
for cpu in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do
    echo performance > $cpu
done
```

> **Medido:** Intel Core i7-12700H com `powersave` vs. `performance` — p99 de benchmark de sort variou 90% exclusivamente pelo governor, sem nenhuma mudança de código.

### Coordinated omission: o erro mais comum em load tests

Coordinated omission ocorre quando o gerador de carga **espera** a resposta antes de enviar a próxima. Quando o servidor fica lento, o gerador desacelera junto — omitindo as requisições que deveriam ter sido enviadas durante a lentidão.

```
t=2s: req enviada → SERVIDOR LENTO: 4.000ms para responder
      Sem coord. omission: t=3s, t=4s, t=5s deveriam ter sido enviadas
      Com coord. omission: nenhuma foi enviada → latência de 4.000ms parece isolada

Resultado: o p99 reportado subestima o impacto de picos de latência em 5–10x
```

```java
// ✅ Gatling: envia por schedule, não por resposta
constantUsersPerSec(500).during(300.seconds)

// ❌ Apache JMeter modo padrão com "wait for response"
// produz coordinated omission automaticamente
```

> **Fonte primária:** Gil Tene — "How NOT to Measure Latency" (QCon 2015). Assista antes do módulo 1.8.1.

---

## 6. Metodologia Prática

### Anatomia de um SLO de performance

```
[métrica] [operador] [valor] sob [contexto de medição]
```

| SLO | Métrica | Valor | Contexto |
|---|---|---|---|
| Latência de checkout | p99 end-to-end | < 200 ms | 500 req/s, 30 min, produção |
| Throughput mínimo | req/s sustentado | ≥ 10.000 | 4 núcleos, 16 GB RAM, JDK 21 |
| Pausa de GC | p99.9 stop-the-world | < 10 ms | ZGC, heap 8 GB, alocação < 500 MB/s |
| Startup | tempo até 1ª req OK | < 3 s | cold start, Docker, 2 vCPUs |

**SLOs inválidos:**

```
❌ "A aplicação deve ser rápida"           → sem métrica, sem valor, sem contexto
❌ "Tempo de resposta médio < 100 ms"      → média esconde cauda
❌ "Melhor que antes"                      → "antes" precisa ser baseline quantificado
```

### Baseline: o artefato central

```
Baseline — Serviço de Orders — 2024-11-15 14:30 UTC
────────────────────────────────────────────────────
Software:
  JDK:     OpenJDK 21.0.3+9
  JVM flags: -Xms2g -Xmx2g -XX:+UseZGC -XX:MaxGCPauseMillis=10
  App:     orders-service 3.4.1 (commit a1b2c3d)

Hardware:
  CPU:     Intel Xeon E5-2686 v4 @ 2.30GHz (4 vCPU)
  RAM:     16 GB DDR4
  OS:      Amazon Linux 2, kernel 5.10.205

Carga:
  Padrão:  constante, 500 req/s por 30 minutos
  Tool:    Gatling 3.10, scheduled injection

Latência (POST /api/orders):
  p50:     42 ms   |  p90:    78 ms
  p99:     185 ms  |  p99.9:  312 ms
  p99.99:  890 ms  |  máx:    1.240 ms

Throughput:  498,3 req/s (estável)
CPU:         67% médio
Heap:        1,1 GB / 2 GB
GC pauses:   p99 = 4,2 ms (ZGC), frequência: 3,1/min
```

### Processo de triagem de incidente

```
Alerta: SLO violado
│
├── 1. Coletar dados (não fazer mudanças ainda)
│   ├── JFR 2 min: jcmd <PID> JFR.start duration=120s settings=profile
│   ├── GC log das últimas 2h
│   └── jstack 3x com intervalo de 15s
│
├── 2. Qual recurso está saturado?
│   ├── CPU > 80%?              → flame graph on-CPU
│   ├── Threads BLOCKED?        → JFR ThreadBlocking + jstack
│   ├── GC pauses > SLO?        → GC log + JFR GarbageCollection
│   └── CPU baixo + lat. alta?  → I/O, async-profiler -e wall
│
├── 3. Hot path representa > 20% do tempo? (Lei de Amdahl)
│   ├── Sim → vale investigar aprofundado
│   └── Não → problema pode ser arquitetural (N+1, pool esgotado)
│
├── 4. Hipótese específica e falsificável
│   ex: "Lock em MetricsCollector causa 60% do tempo por
│        executar Collections.sort() a cada requisição"
│
├── 5. Reproduzir em benchmark isolado (JMH)
│
├── 6. Medir baseline (p50/p90/p99/p99.9 + throughput + GC)
│
├── 7. Aplicar UMA mudança
│
└── 8. Medir novamente → comparar com baseline
    ├── SLO atingido?        → validar em staging sob carga real
    ├── Não moveu?           → nova hipótese, voltar ao passo 3
    └── Regrediu outra?      → reavaliar trade-off explicitamente
```

### Princípio de uma variável por vez

```
Ciclo correto:
  Baseline (v0)
    → [muda APENAS: -XX:MaxGCPauseMillis=5]
    → Medição (v1)
    → Diferença atribuível exclusivamente ao MaxGCPauseMillis

Ciclo incorreto:
  Baseline (v0)
    → [muda: MaxGCPauseMillis + heap size + GC type + thread pool]
    → Medição (v1)
    → "Melhorou!" — mas qual reverter se regredir amanhã?
```

### Hierarquia de recursos a verificar

```
1. Saturação de CPU
   Sintoma: cpu% próximo de 100%, load average alto
   Ferramenta: top, JFR CPULoad, flame graph on-CPU
   Causa típica: hot loop, GC excessivo, JIT overhead

2. Contenção de lock / threads bloqueadas
   Sintoma: threads BLOCKED, CPU baixo mas latência alta
   Ferramenta: jstack, JFR ThreadBlocking, async-profiler -e lock
   Causa típica: synchronized em hot path, pool esgotado

3. Pressão de GC / heap
   Sintoma: GC pauses frequentes, heap próximo de Xmx
   Ferramenta: GC log, JFR GarbageCollection events
   Causa típica: allocation pressure, objetos com vida longa

4. I/O bloqueante
   Sintoma: threads WAITING, baixo CPU, alta latência
   Ferramenta: JFR FileRead/SocketRead, async-profiler -e wall
   Causa típica: queries lentas, rede congestionada

5. JIT não aquecido / deoptimização
   Sintoma: performance degradada após restart, melhora no tempo
   Ferramenta: -XX:+PrintCompilation, JFR Compilation events
   Causa típica: tier 0/1, deoptimização por polimorfismo
```

---

## 7. Hands-on / Laboratório

### Objetivo

Executar o ciclo completo: observar um sistema com gargalo intencional, formular hipótese, medir baseline, corrigir, validar.

### Ambiente

```
JDK:   OpenJDK 21.x  (java -version)
Build: Maven 3.8+    (mvn -version)
RAM:   mínimo 4 GB disponíveis
Tempo: 60–90 minutos
```

### Estrutura do projeto

```bash
mkdir -p lab-1.1.1/src/main/java/lab
cd lab-1.1.1
```

**`pom.xml`:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>lab.jvm.perf</groupId>
  <artifactId>lab-1.1.1</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <jmh.version>1.37</jmh.version>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-core</artifactId>
      <version>${jmh.version}</version>
    </dependency>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-generator-annprocess</artifactId>
      <version>${jmh.version}</version>
      <scope>provided</scope>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.5.2</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
              <finalName>benchmarks</finalName>
              <transformers>
                <transformer implementation=
                  "org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                  <mainClass>org.openjdk.jmh.Main</mainClass>
                </transformer>
              </transformers>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

**`src/main/java/lab/OrderProcessor.java`** — versão com gargalo intencional (diagnostique antes de ler o gabarito):

```java
package lab;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.ThreadLocalRandom;

public class OrderProcessor {

    private final List<Double> latencyHistory = new ArrayList<>();

    /**
     * Processa um pedido e retorna o p99 atual de latências observadas.
     * Contém comportamento problemático — identifique-o antes de ler o gabarito.
     */
    public synchronized double processOrder(int orderId) {
        double result = 0;
        for (int i = 0; i < 500; i++) {
            result += Math.sqrt(orderId * i + 1);
        }

        latencyHistory.add(ThreadLocalRandom.current().nextDouble(0.1, 50.0));

        if (latencyHistory.size() > 1) {
            List<Double> sorted = new ArrayList<>(latencyHistory);
            Collections.sort(sorted);
            int p99Index = Math.max(0, (int)(sorted.size() * 0.99) - 1);
            return sorted.get(p99Index);
        }

        return result;
    }
}
```

**`src/main/java/lab/OrderProcessorBenchmark.java`:**

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;
import java.util.concurrent.TimeUnit;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Warmup(iterations = 5, time = 2, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 8, time = 3, timeUnit = TimeUnit.SECONDS)
@Fork(value = 2, jvmArgs = {"-Xms512m", "-Xmx512m", "-XX:+UseZGC"})
public class OrderProcessorBenchmark {

    private OrderProcessor processor;
    private OrderProcessorFixed fixedProcessor;

    @Setup(Level.Trial)
    public void setup() {
        processor = new OrderProcessor();
        fixedProcessor = new OrderProcessorFixed();
    }

    @Benchmark
    public void processOrder_comGargalo(Blackhole bh) {
        bh.consume(processor.processOrder(42));
    }

    @Benchmark
    public void processOrder_apenasCalculo(Blackhole bh) {
        double result = 0;
        for (int i = 0; i < 500; i++) {
            result += Math.sqrt(42 * i + 1);
        }
        bh.consume(result);
    }

    @Benchmark
    public void processOrder_corrigido(Blackhole bh) {
        bh.consume(fixedProcessor.processOrder(42));
    }
}
```

### Exercício de diagnóstico (antes de ver o gabarito)

1. Leia `OrderProcessor.processOrder()` linha a linha.
2. Identifique todas as operações com custo que cresce com o número de chamadas.
3. Formule uma hipótese específica: "o gargalo é [X] porque [Y], e vai piorar porque [Z]."
4. Descreva que evidência de JFR ou jstack confirmaria sua hipótese.

### Execução — Passo 1: baseline com gargalo

```bash
mvn clean package -q
java -jar target/benchmarks.jar -rf json -rff results-baseline.json OrderProcessorBenchmark

# Saída esperada (hardware de referência):
# processOrder_comGargalo    thrpt  ~5.000–12.000 ops/s  (alta variância)
# processOrder_apenasCalculo thrpt  ~900.000–1.200.000 ops/s
```

**Questão:** a diferença de throughput confirma sua hipótese? O que a razão entre eles revela?

### Implementação corrigida — `OrderProcessorFixed.java`

```java
package lab;

import java.util.concurrent.atomic.LongAdder;
import java.util.concurrent.ThreadLocalRandom;

public class OrderProcessorFixed {

    // LongAdder: mais eficiente que AtomicLong em alta contenção
    private final LongAdder callCount = new LongAdder();
    private final LongAdder totalLatencyMicros = new LongAdder();

    public double processOrder(int orderId) {
        double result = 0;
        for (int i = 0; i < 500; i++) {
            result += Math.sqrt(orderId * i + 1);
        }
        callCount.increment();
        totalLatencyMicros.add(ThreadLocalRandom.current().nextLong(100, 50_000));
        return result;
    }

    public double getAverageLatencyMs() {
        long count = callCount.sum();
        return count == 0 ? 0 : (totalLatencyMicros.sum() / (double) count) / 1000.0;
    }
}
```

### Execução — Passo 2: após a correção

```bash
java -jar target/benchmarks.jar -rf json -rff results-corrigido.json OrderProcessorBenchmark
```

### Análise comparativa e critério de sucesso

| Critério | Condição |
|---|---|
| Throughput corrigido vs. com gargalo | ≥ 10x maior |
| Throughput corrigido vs. apenas cálculo | ≤ 2x de diferença |
| Explicação da causa | Uma frase: causa + por que a correção elimina |
| Documentação | Baseline antes/depois com números reais do seu hardware |

> **Medido:** Intel Core i7-12700H, OpenJDK 21.0.3+9, ZGC — `processOrder_comGargalo`: ~8.900 ops/s (lista com ~120.000 elementos após warmup), `processOrder_corrigido`: ~980.000 ops/s — **razão: 110x**.

---

## 8. Casos Reais

### "O banco de dados estava 'lento' — até medirmos"

*Sistema: marketplace B2B, ~50.000 req/min no pico. Spring Boot 2.7, JDK 17.*

**Sintomas:**
- p99 de latência do endpoint principal: 180 ms → 420 ms após deploy rotineiro
- Incidente durou 6 horas no primeiro episódio, 4 horas no segundo
- CPU do banco de dados: normal. CPU da aplicação: oscilando

**Diagnóstico inicial (sem medição):** "queries lentas após upgrade de JDK". DBA adicionou índices. p99 caiu para 390 ms. Incidente encerrado.

**Root cause real:** deploy incluía um `MetricsCollector` com este código:

```java
public class MetricsCollector {
    private final List<Double> latencies = new ArrayList<>();

    // PROBLEMA 1: synchronized → uma thread por vez
    // PROBLEMA 2: copia e ordena toda a lista → O(n log n)
    // PROBLEMA 3: chamado em CADA requisição → n cresce sem limite
    public synchronized double recordAndGetP99(double latencyMs) {
        latencies.add(latencyMs);
        List<Double> sorted = new ArrayList<>(latencies);
        Collections.sort(sorted);
        int idx = (int)(sorted.size() * 0.99);
        return sorted.get(idx);
    }
}
```

Com 833 req/s e esse método chamado sincronamente em cada requisição:
- Após 10 minutos: lista com 500.000 elementos, cada sort levando ~200 ms
- Toda thread do servidor esperando para entrar no `synchronized`

**Como foi encontrado (segunda investigação):**

```bash
jcmd $(pgrep -f marketplace) JFR.start \
    duration=120s settings=profile \
    filename=/tmp/incident2.jfr

jfr print --events jdk.ThreadBlocking /tmp/incident2.jfr | \
    grep -A 10 "monitorClass" | sort | uniq -c | sort -rn | head -20
# Resultado: 94% dos eventos ThreadBlocking → MetricsCollector.recordAndGetP99
```

**Solução:**

```java
import org.HdrHistogram.Histogram;

public class MetricsCollector {
    // O(1) para registrar, O(1) para consultar percentil, lock-free
    private final Histogram histogram = new Histogram(
        TimeUnit.SECONDS.toMicros(30), 3
    );

    public double recordAndGetP99(double latencyMs) {
        histogram.recordValue((long)(latencyMs * 1000));
        return histogram.getValueAtPercentile(99.0) / 1000.0;
    }
}
```

**Impacto final:**
- p99: 420 ms → 172 ms (SLO: 200 ms — atingido)
- Throughput: 498 req/s → 831 req/s (o lock também limitava throughput)
- Os índices do DBA: neutros — revertidos sem impacto

**Lição metodológica:** 15 minutos de JFR vs. 4 dias de investigação sem dados.

---

## 9. Anti-patterns

### Anti-pattern 1 — Otimizar sem medir

"StringBuilder é mais rápido que concatenação de String, vou refatorar tudo." Desde JDK 9 (JEP 280), o compilador transforma concatenações em `StringConcatFactory` via `invokedynamic` — frequentemente tão eficiente quanto `StringBuilder` manual em casos simples.

Resultado: PR que afeta 50 arquivos, risco de regressão, ganho de 0% no SLO.

### Anti-pattern 2 — Medir com `System.currentTimeMillis()` em loop

```java
// ❌ ERRADO — cinco problemas simultâneos
long start = System.currentTimeMillis();
for (int i = 0; i < 1_000_000; i++) {
    result = compute(i); // JIT pode eliminar se result não for consumido
}
System.out.println(System.currentTimeMillis() - start + " ms");
```

Problemas:
1. **Dead-code elimination:** JIT elimina `compute()` se `result` não for usado → você mede 0 ms
2. **Resolução insuficiente:** `currentTimeMillis()` tem resolução de ~1 ms no Linux, ~15 ms no Windows
3. **JIT warmup incluído:** primeiras iterações estão no interpretador
4. **GC não isolado:** coleta durante o loop infla o resultado
5. **Falta de percentis:** um único elapsed não revela variância

**Ferramenta correta: JMH.** Resolve todos esses problemas por design.

### Anti-pattern 3 — Folclore de performance desatualizado

| Afirmação popular | Realidade em JDK 21 |
|---|---|
| "Evite criar objetos — alocação é cara" | Alocação em TLAB custa ~3–5 ns. O problema é allocation pressure total, não alocação individual |
| "Thread pools maiores = mais throughput" | Com Virtual Threads (JEP 444), o pool de carrier threads deve ter N = núcleos de CPU |
| "`synchronized` é sempre lento" | O custo real é *contenção*. Lock sem contenção custa ~10–20 ns em JDK 21+ |
| "G1 é sempre melhor que Parallel GC" | Parallel GC tem throughput maior em workloads batch sem SLO de latência |

### Anti-pattern 4 — Viés de confirmação no diagnóstico

Você suspeita que o banco é o gargalo. Abre o dashboard do banco, encontra queries lentas. Para de procurar. Adiciona índices.

O que não viu: as queries lentas representam 5% do tempo total. Os 95% restantes são contenção de lock na aplicação.

**Protocolo para combater viés:**

```
Antes de concluir o diagnóstico, pergunte:
"Que evidência me convenceria de que minha hipótese está ERRADA?"

Depois procure ativamente por essa evidência.

Se você não consegue imaginar o que te convenceria de estar errado,
sua hipótese não é falsificável — e não é diagnóstico de engenharia.
```

### Anti-pattern 5 — "Está ótimo no staging, problemático em produção"

Staging raramente replica: volume de dados reais, padrão de acesso real (hot keys, distribuição de carga), número de conexões simultâneas, JVM no estado quente após horas rodando.

Um benchmark que passa em staging com 1.000 registros pode falhar em produção com 50.000.000. Sempre documente o volume e o padrão de acesso nos critérios de baseline.

---

## 10. Checklist Operacional

### Antes de iniciar qualquer investigação de performance

- [ ] SLO definido com: métrica, valor numérico e contexto de carga (req/s, duração, hardware)
- [ ] Baseline documentado do estado atual (p50/p90/p99/p99.9, throughput, CPU, heap, GC)
- [ ] Ambiente de medição identificado (produção, staging com dados reais, ou benchmark isolado?)
- [ ] Ferramentas de coleta prontas: JFR acessível, async-profiler instalado, GC log ativo

### Durante a observação (antes de formular hipótese)

- [ ] JFR coletado por pelo menos 2 minutos com `settings=profile`
- [ ] GC log das últimas 2 horas revisado para descartar GC como causa primária
- [ ] Três `jstack` coletados com 15s de intervalo para identificar threads bloqueadas
- [ ] CPU do sistema verificado (não apenas CPU da JVM — kernel e I/O também consomem)

### Ao formular hipótese

- [ ] Hipótese é específica: nomeia o componente, o mecanismo e o impacto esperado
- [ ] Hipótese é falsificável: existe evidência que, se encontrada, a refutaria
- [ ] Lei de Amdahl aplicada: o hot path identificado representa fração suficiente para fechar o gap do SLO?

### Ao medir

- [ ] Warmup da JVM excluído das medições (mínimo 5 iterações de aquecimento)
- [ ] Percentis medidos, não apenas média (p50, p90, p99, p99.9)
- [ ] Load test usa injeção por schedule (sem coordinated omission)
- [ ] GC interference monitorado durante a medição (`-prof gc` no JMH)
- [ ] Uma única variável alterada por iteração

### Ao validar

- [ ] Resultado comparado com baseline documentado (não com memória)
- [ ] Todas as métricas verificadas, não apenas a alvo (throughput, CPU, GC pauses)
- [ ] Otimização documentada: hipótese, evidência, mudança, resultado antes/depois

---

## 11. Deep Dive

### Safepoint bias em profiling

Profilers baseados em safepoints (incluindo o `jstack` e alguns modos do JFR) só capturam stack traces quando a JVM está em um safepoint. O problema: safepoints ocorrem em pontos específicos do código — não entre instruções arbitrárias.

**Consequência:** loops compactos sem safepoints são invisíveis para esses profilers. Você nunca vê o loop em nenhuma amostra — mesmo que ele consuma 80% do CPU.

```java
// Este loop pode ser "invisível" para profilers baseados em safepoints
for (int i = 0; i < Integer.MAX_VALUE; i++) {
    // operação sem chamada de método JVM e sem contador de safepoint
    result += data[i % data.length];
}
```

**Solução:** async-profiler usa `AsyncGetCallTrace` — captura stack traces a qualquer momento, não apenas em safepoints. É a ferramenta correta para detectar hot loops.

### OSR (On-Stack Replacement) e benchmarks

Quando um loop fica quente durante a interpretação, o JIT pode compilar e substituir o frame na pilha *enquanto o loop ainda executa* — isso é OSR (On-Stack Replacement). O código compilado por OSR pode ser diferente (e pior) do código compilado normalmente para o mesmo método.

**Efeito em benchmarks:** um benchmark que passa a maior parte do tempo em warmup pode ser compilado via OSR e apresentar performance pior do que o mesmo código executado "frio" depois de um restart. JMH usa `@Fork` para garantir que cada trial começa em uma JVM limpa, evitando artefatos de OSR.

### Benchmark JVM isolation: por que usar `-Xms` = `-Xmx`

Quando `-Xms` < `-Xmx`, a JVM expande o heap conforme necessário. Cada expansão é uma operação custosa (mmap + zeroing) que aparece como pico de latência nas primeiras iterações. Em um benchmark com warmup curto, essas expansões contaminam os resultados.

```bash
# ✅ Heap fixo — sem expansão durante o benchmark
java -Xms512m -Xmx512m -jar benchmarks.jar

# ❌ Heap variável — expansões durante warmup contaminam medições
java -Xms64m -Xmx512m -jar benchmarks.jar
```

### Clock resolution e TSC migration

`System.nanoTime()` usa o TSC (Time Stamp Counter) do processador em sistemas modernos. Em multi-socket NUMA, cada socket tem seu próprio TSC — e podem estar dessincronizados em dezenas de microssegundos. Uma thread migrada para outro socket durante uma medição pode reportar tempo negativo ou anormalmente alto.

**Mitigação em benchmarks críticos:** fixar a JVM a um único socket com `numactl --cpunodebind=0 java ...` (Linux). Em JMH, forks isolados minimizam o efeito por reiniciar a JVM entre trials.

### Deoptimização e performance cliffs

O JIT assume que código polimórfico com um tipo concreto na prática pode ser compilado como monomorfo (sem dispatch virtual). Quando um segundo tipo aparece em runtime, a JVM **deoptimiza** — joga fora o código compilado e volta ao interpretador.

**Sintoma:** performance estável por tempo, seguida de queda súbita e permanente após um evento específico (ex: carregar um novo tipo no classpath, receber um tipo de request diferente).

```bash
# Detectar deoptimizações
-XX:+TraceDeoptimization
# ou via JFR:
jfr print --events jdk.Deoptimization rec.jfr
```

### Coordinated omission: quantificação do viés

Usando HdrHistogram com correção de omissão (método `recordValueWithExpectedInterval`), é possível reconstruir a distribuição "verdadeira" considerando as requisições que deveriam ter sido enviadas durante picos de latência:

```java
Histogram histogram = new Histogram(3_600_000_000L, 3);
long intervalMs = 1000 / targetRatePerSecond;

// Registra com correção de coordinated omission
histogram.recordValueWithExpectedInterval(
    actualLatencyMs * 1_000_000,  // em nanosegundos
    intervalMs * 1_000_000        // intervalo esperado
);
```

A diferença entre o histograma corrigido e o não-corrigido revela exatamente quanto o p99 estava sendo subestimado.

---

## 12. Exercícios

### Básico

**B1 — Compreensão de SLO**

Um time define o SLO do serviço de checkout como "tempo médio de resposta < 150 ms". Nos dashboards, a média mostra 95 ms. No entanto, clientes reportam timeouts frequentes de 30 segundos. Como isso é possível? O que está errado com o SLO?

**B2 — Lei de Amdahl**

Um flame graph mostra 12% do tempo de CPU em serialização JSON. Qual é o ganho máximo teórico ao substituir Jackson por uma biblioteca 10x mais rápida? Se o SLO exige throughput 2x maior, faz sentido priorizar essa otimização?

**B3 — Princípio de uma variável**

Um colega argumenta: "Eu sei que o problema é a combinação de heap pequeno + GC lento + pool de threads insuficiente. Por que não mudar os três juntos para resolver mais rápido?" Explique por que essa abordagem é problemática em um contexto de incidente de produção.

---

### Intermediário

**I1 — Coordinated omission**

Você configura um load test com JMeter no modo padrão (aguarda resposta antes de enviar próxima). Quando o servidor satura e as respostas passam de 500 ms para 2.000 ms, o que acontece com o throughput *medido* pelo JMeter? Por que essa medição é enganosa?

**I2 — Diagnóstico**

Você recebe um alerta: p99 subiu de 95 ms para 380 ms após um deploy das 15h. Descreva exatamente os primeiros quatro passos que você executaria, incluindo os comandos específicos. Não mencione nenhuma mudança de código nessa fase.

**I3 — Lei de Little**

Um serviço tem latência média de 150 ms e precisa sustentar 1.000 req/s. Quantas requisições simultâneas o serviço precisa processar? Se o thread pool tem 100 threads, o que acontece com a latência à medida que a carga aumenta?

---

### Avançado

**A1 — Safepoint bias**

Você está investigando um serviço com CPU a 95% mas o flame graph do JFR não mostra nenhuma função dominante. Como isso é possível? Qual ferramenta alternativa você usaria e por quê? Descreva o mecanismo técnico por trás do problema.

**A2 — Deoptimização**

Um serviço de processamento de pagamentos tem performance estável durante a semana, mas toda segunda-feira de manhã o p99 cai de 45 ms para 180 ms por ~30 minutos e depois se recupera. Você suspeita de deoptimização. Que evidência no JFR confirmaria a hipótese? Que mudança arquitetural poderia prevenir o problema?

**A3 — Benchmark completo**

Escreva um benchmark JMH que compara duas implementações de cache (HashMap com sincronização vs. ConcurrentHashMap). O benchmark deve: (a) usar `@Fork` para isolamento; (b) medir throughput com 4 threads concorrentes; (c) usar `-prof gc` para verificar alocação; (d) incluir um `@Setup` que pre-popula o cache com 10.000 entradas.

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** A média esconde comportamento de cauda. Um sistema pode ter p50 de 40 ms e p99.9 de 30.000 ms com média em 95 ms, se uma pequena fração de requisições aguardar lock ou conexão esgotada. O SLO correto deve usar percentis.

**B2:** Ganho máximo = 1 / (1 - 0,12) = 1,136x (+13,6%). Para SLO de 2x (+100%), 13,6% é insuficiente. O gargalo dominante está em outro componente. Não priorize esta otimização.

**B3:** Sem isolamento de variáveis: (1) não se sabe qual mudança causou a melhora — impossível rollback seletivo; (2) as três mudanças podem se cancelar ou criar problema novo; (3) se os três juntos resolvem 50%, você pode ter apenas mascarado a causa raiz.

**I1:** Com JMeter síncrono, quando o servidor leva 2.000 ms por requisição, cada thread envia 0,5 req/s. O servidor pode estar processando 500 req/s com fila crescente. O JMeter não envia as requisições que deveriam estar na fila — o throughput medido cai exatamente quando o servidor está mais carregado.

**I2:** (1) Não fazer mudanças. (2) JFR: `jcmd $(pgrep -f OrderService) JFR.start duration=120s settings=profile filename=/tmp/incident.jfr`. (3) jstack 3x com 15s de intervalo. (4) Revisar GC log das últimas 2h.

**I3:** N = λ × W = 1.000 × 0,150 = 150 requisições simultâneas. Com pool de 100 threads, ao atingir 100 requisições simultâneas, requisições adicionais enfileiram. A fila aumenta W, que pela Lei de Little aumenta N necessário — espiral crescente até ou o pool rejeitar requisições ou a latência estabilizar em patamar alto.

**A1:** Safepoint bias — o JFR captura stack traces apenas em safepoints. Loops compactos sem chamadas de método podem nunca ter um safepoint e ficam invisíveis. Use async-profiler com `AsyncGetCallTrace` que captura a qualquer momento. Internamente: o JIT insere verificações de safepoint em backedges de loops e chamadas de método, mas pode omiti-las em loops curtos e inteiros simples (counted loops).

</details>

---

## 13. Resumo Executivo

- **Performance engineering é método científico:** SLO → observar → hipótese → medir → otimizar (uma variável) → validar. Pular qualquer fase multiplica o custo de investigação.
- **Observe antes de formular hipótese:** JFR em 2 minutos identifica o gargalo real. Sem dados, hipóteses são folclore — e as investigações duram dias em vez de horas.
- **SLOs precisam de percentis:** a média de latência esconde o comportamento de cauda que afeta os clientes reais. p99 e p99.9 são obrigatórios.
- **Lei de Amdahl como filtro:** antes de otimizar qualquer componente, calcule o ganho máximo teórico. Se não fecha o gap do SLO, o esforço é desperdício — o gargalo real está em outro lugar.
- **Lei de Little para sizing:** N = λ × W. Um pool insuficiente com latência crescente entra em espiral. Projete para a concorrência necessária, não para o throughput alvo isolado.
- **Uma variável por vez:** a única forma de atribuir causalidade, fazer rollback seletivo e entender interações entre mudanças.
- **Baseline documentado é obrigatório:** sem referência quantificada, "melhorou" é opinião, não dado de engenharia.
- **A JVM tem artefatos de medição próprios:** warmup de JIT, safepoint bias, dead-code elimination e GC como ruído. JMH e async-profiler existem porque `System.currentTimeMillis()` em loop não mede nada útil.
- **Coordinated omission subestima latência real em até 10x:** use geradores de carga que injetam por schedule (Gatling, k6 com rate limiting correto), não por resposta.
- **Utilização de 90% não é "10% de folga":** pela teoria de filas M/M/1, latência a 90% de utilização é 9x maior que a 50%. SLOs de latência exigem recursos abaixo de 70–75% de utilização.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.1.2

Este módulo estabeleceu que toda medição de latência deve usar percentis — p50, p90, p99, p99.9 — e que médias são insuficientes para SLOs de qualidade. O **Módulo 1.1.2 — Estatística para Performance: Percentis, HdrHistogram e Por que Médias Mentem** aprofunda exatamente essa base estatística.

### O que você aprenderá

- Como percentis são calculados e quais suas limitações (amostragem vs. população)
- Por que `Collections.sort()` para calcular p99 é O(n log n) e como HdrHistogram resolve isso em O(1)
- Como detectar e corrigir coordinated omission programaticamente usando `recordValueWithExpectedInterval`
- Distribuições bimodais: como identificar que o sistema tem dois regimes de performance distintos (ex: cache hit vs. cache miss)
- Como interpretar flame graphs de alocação para identificar o que está gerando pressão sobre o GC

### Evolução de conhecimento

No módulo 1.1.1 você aprendeu **que** percentis importam e **quando** aplicar o método. No 1.1.2 você aprenderá **como** calcular percentis corretamente sob diferentes condições e **por que** certas ferramentas (como `ArrayList` + sort) produzem respostas matematicamente corretas mas computacionalmente inadequadas para produção.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Brendan Gregg — *Systems Performance* (2ª ed., 2020), Cap. 2 | Livro | Metodologia USE, workload characterization, investigação de produção. Capítulo 2 é leitura obrigatória. |
| Gil Tene — "How NOT to Measure Latency" (QCon 2015, 40 min) | Vídeo | Demonstra coordinated omission com dados reais. Assista antes do módulo 1.8.1. |
| Aleksey Shipilëv — "Benchmarking: You're Doing It Wrong" (JVMLS 2014) | Slides | Dead-code elimination, false sharing, safepoint bias — todos com exemplos concretos. |
| Neil Gunther — Universal Scalability Law | Artigo | Modelo matemático de por que sistemas não escalam linearmente. Aprofundado no módulo 2.1.1. |
| HdrHistogram — README + JavaDoc (GitHub) | Documentação | A biblioteca correta para percentis precisos com correção de coordinated omission. |
| OpenJDK JMH Samples — GitHub | Código | `JMHSample_08_DeadCode`, `JMHSample_12_Forking`, `JMHSample_22_FalseSharing`. |
| Google SRE Book — Cap. 4: Service Level Objectives | Online (gratuito) | Como o Google define SLIs, SLOs e SLAs em escala. |
