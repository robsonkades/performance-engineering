# Módulo 1.3.1 — GC Foundations: Generational Hypothesis e Algoritmos Base

> **Pré-requisitos:** [Módulo 1.2.1 — Mapa da JVM], [Módulo 1.2.2 — Class Loading]
> **Tempo estimado:** 3 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

O GC é o componente que mais frequentemente causa violações de SLO em aplicações JVM. Pausas de GC interrompem todas as threads da aplicação (stop-the-world), aumentando a latência p99 de forma não determinística. Um Full GC de 2 segundos em um serviço com SLO de p99 < 200 ms é uma violação imediata — e invisível se você não estiver monitorando GC logs.

O impacto é transversal: não importa quão otimizado seja o código da aplicação, se o GC entrar em modo patológico, toda a performance colapsa. Entender como os algoritmos funcionam — não apenas quais flags usar — é o que separa o engenheiro que "tentou várias flags" do que resolve o problema na primeira tentativa. Todos os módulos de GC avançados (Nível 2 e 3) pressupõem este modelo mental.

---

## 2. Fundamentos Conceituais

### 2.1 O Problema Fundamental do GC

A JVM aloca objetos continuamente. Sem GC, o heap esgotaria em segundos. O GC precisa identificar e liberar objetos não mais alcançáveis (mortos) — sem parar a aplicação por completo (ou parando o mínimo possível).

```
Aplicação aloca objetos → Heap cheio?
  Sim → GC: identificar objetos mortos → liberar memória → voltar a alocar
  Não → continuar alocando
```

### 2.2 A Generational Hypothesis

A observação empírica que fundamenta todos os coletores modernos:

> **A maioria dos objetos morre jovem.**

```
Distribuição típica do tempo de vida de objetos em aplicações Java:

  Objetos  │
  vivos    │█
           │█
           │██
           │███
           │████
           │████████
           │████████████████████
           └───────────────────────── Idade (número de GCs sobrevividos)
             0  1  2  3  4  5    100

  ~80–95% dos objetos morrem antes do primeiro GC minor
  (buffers, strings temporárias, DTOs de request, iteradores, etc.)
```

**Por que isso importa para o design do GC:** se a maioria morre jovem, é eficiente coletar a região de objetos jovens com alta frequência (GC minor, rápido) e raramente coletar a região de objetos velhos (GC major, mais lento mas necessário com menos frequência).

### 2.3 Os Três Algoritmos Base

| Algoritmo | Move objetos? | Fragmentação | Custo principal |
|---|---|---|---|
| **Mark-Sweep** | Não | Sim (free list) | I/O de varredura |
| **Mark-Compact** | Sim (compacta) | Não | Mover + atualizar referências |
| **Copying** | Sim (copia para To) | Não | 50% heap desperdiçado |

---

## 3. Base Teórica

### 3.1 Algoritmo Mark-Sweep

```
MARK (marcação):
  Percorre referências a partir dos GC Roots
  (stack de threads, campos estáticos, JNI refs, ClassLoaders)
  Marca como "vivo" tudo que é alcançável

  GC Root → Objeto A → Objeto B → Objeto C  (todos marcados)
             Objeto A → Objeto D             (marcado)
             Objeto E                        (não alcançável → MORTO)

SWEEP (varredura):
  Percorre todo o heap
  Objetos não marcados → memória adicionada à free list

Antes:  [VIVO][MORTO][VIVO][MORTO][MORTO][VIVO][MORTO][VIVO]
Depois: [VIVO][FREE ][VIVO][FREE        ][VIVO][FREE ][VIVO]
```

**Problema:** fragmentação. Memória livre em blocos não-contíguos — alocar um objeto grande pode falhar mesmo com memória total suficiente.

### 3.2 Algoritmo Mark-Compact

Resolve a fragmentação: após marcar, move os objetos vivos para o início do heap.

```
Após Mark:    [VIVO][MORTO][VIVO][MORTO][MORTO][VIVO][MORTO][VIVO]
Após Compact: [VIVO][VIVO ][VIVO][VIVO ][FREE                    ]

Todos os objetos vivos estão contíguos.
Alocação de novo objeto: bump pointer (incremento de ponteiro — O(1)).
```

**Custo:** mover objetos requer atualizar todas as referências apontando para eles. Stop-the-world completo. Usado pelo Serial e Parallel GC no Old Gen.

### 3.3 Algoritmo Copying (Semi-Space)

Divide o heap em dois semi-espaços (From e To). Só um é usado por vez:

```
Semi-espaço From (em uso):
  [VIVO][MORTO][VIVO][VIVO][MORTO][VIVO]

GC Copying:
  1. Marca objetos vivos no From
  2. Copia apenas os vivos para o To (bump pointer no To)
  3. Inverte From e To
  4. From antigo é liberado inteiro (reset do ponteiro — O(1))

Semi-espaço To (após GC):
  [VIVO][VIVO][VIVO][VIVO][FREE              ]
```

**Vantagens:** sem fragmentação; alocação por bump pointer (~3 instruções, ~1ns). **Desvantagem:** só usa 50% do heap. Usado nos Survivor Spaces do Young Gen.

### 3.4 Reference Counting (contexto histórico)

Cada objeto mantém um contador de referências. Quando chega a zero, é liberado imediatamente. **Não usado no HotSpot** como algoritmo principal — o problema são ciclos de referência (A→B→A ambos com count=1, mas inacessíveis). Relevante para CPython, Swift ARC. Em Java: `WeakReference`, `SoftReference`, `PhantomReference` são complementos ao tracing GC, não referência counting pura.

### 3.5 Os Coletores do HotSpot (JDK 21)

| Coletor | Algoritmo Young | Algoritmo Old | Pausas | Ideal para |
|---|---|---|---|---|
| **Serial** | Copying | Mark-Compact | STW completo, 1 thread | Heap < 100 MB, single-core, batch |
| **Parallel** | Copying (paralelo) | Mark-Compact (paralelo) | STW, N threads GC | Throughput máximo, batch jobs |
| **G1** | Copying (regions) | Concurrent marking + Mixed GC | Pausas controláveis | Default JDK 9+, heaps 4–32 GB |
| **ZGC** | Concurrent | Concurrent compaction | < 1–2 ms | Heaps grandes, latência crítica |
| **Shenandoah** | Concurrent | Concurrent compaction | < 10 ms | Similar ao ZGC |
| **Epsilon** | Nenhum | Nenhum | Nenhuma | Benchmarking, duração muito curta |

> G1 é o default desde JDK 9. ZGC foi produção-ready no JDK 15. Generational ZGC (JDK 21, JEP 439) está disponível com `-XX:+ZGenerational`; torna-se default no JDK 23+.

### 3.6 O Ciclo do Young Gen (GC Minor)

```
1. Todos os novos objetos são alocados no Eden (via TLAB — ~3ns)
2. Eden enche → GC Minor dispara (stop-the-world)
3. Objetos vivos no Eden + S0 (From) são copiados para S1 (To)
4. Objetos com idade >= MaxTenuringThreshold (default: 15) → Old Gen
5. Eden + S0 são resetados (bump pointer reset — O(1))
6. S0 e S1 trocam de papel
7. Duração típica: 10–50 ms
```

### 3.7 O Ciclo do Old Gen (GC Major / Full GC)

Old Gen enche → GC Major ou Full GC:
- **G1 Mixed GC:** coleta regiões Old com mais lixo, parcialmente concorrente.
- **Full GC:** para tudo, coleta todo o heap. O evento mais custoso — centenas de ms a vários segundos.

```bash
# No GC log, distinguir:
# GC(tipo) Pause Young → GC minor (rápido, frequente)
# GC(tipo) Pause Mixed → G1 coleta algumas regiões Old
# GC(tipo) Pause Full  → Full GC (lento, evitar em produção)
```

---

## 4. Funcionamento na JVM (HotSpot Internals)

### 4.1 TLAB → Eden → GC: O Fluxo de Alocação

No HotSpot, a cadeia de alocação funciona assim:

```
Thread X: new Pedido()
  → TLAB[Thread X]: bump pointer += sizeof(Pedido)  (~1–3ns, sem lock)
  → TLAB esgotado?
      Não: retorna referência
      Sim: solicita novo TLAB do Eden
           → Eden esgotado?
               Não: novo TLAB alocado, retorna referência
               Sim: GC Minor disparado (STW)
```

O TLAB é a razão pela qual alocação Java é tão rápida: a vasta maioria das alocações é um simples incremento de ponteiro, sem sincronização. A pressão de GC não vem da alocação em si, mas da **taxa de descarte** — objetos alocados que morrem rapidamente precisam ser coletados.

### 4.2 Write Barrier e Card Table (Referências Old→Young)

Um problema fundamental do GC geracional: e se um objeto Old Gen referencia um objeto Young Gen? Sem tratamento especial, o GC Minor teria que escanear todo o Old Gen para encontrar essas referências — o que eliminaria o benefício de só coletar o Young Gen.

**Solução: Card Table + Write Barrier.**

```
Heap dividido em cards de 512 bytes:
  [card 0][card 1][card 2][card 3]...[card N]
    OldGen   OldGen  YoungGen  ...

Write Barrier (executada em TODA atribuição de referência):
  oldObject.field = youngObject
  → cardTable[address_of(oldObject) >> 9] = DIRTY

GC Minor:
  → Escaneia apenas cards DIRTY no Old Gen
  → Encontra referências Old→Young sem escanear todo o Old Gen
```

O write barrier é código inserido pelo JIT em **cada escrita de referência** no programa. Tem custo de ~1–3 ns por escrita — imperceptível individualmente, mas em aplicações com alta taxa de escrita pode representar 1–5% do throughput total.

### 4.3 Safe Points: Como o STW Funciona

Para uma coleta stop-the-world, a JVM precisa que **todas as threads da aplicação parem** em um estado seguro (stack frames "limpos" para enumeração de referências). Isso é feito via **safe points**:

1. A JVM sinaliza a necessidade de safe point (seta uma flag global).
2. Cada thread da aplicação verifica esta flag nos "safe point polls" — inseridos pelo JIT em locais estratégicos (retornos de método, voltas de loop).
3. Quando a thread atinge um safe point poll, ela para e fica aguardando.
4. Quando **todas** as threads pararam → GC começa.
5. GC termina → threads retomam.

```
Linha do tempo (GC Minor típico com G1):
  t=0ms:   JVM sinaliza safe point
  t=2ms:   Última thread atinge safe point (Time-to-Safepoint)
  t=2ms:   GC começa — root scanning, cópia de objetos Young
  t=18ms:  GC termina
  t=18ms:  Threads retomam

"Pause Young 16ms" no GC log = tempo de t=2ms a t=18ms
  (Time-to-Safepoint não é contado no "Pause" do log!)
```

O **Time-to-Safepoint** (TTSP) é o tempo que a JVM espera para trazer todas as threads ao safe point. Se uma thread está em um loop sem safe point poll (ex: loop tight sem chamadas de método), o TTSP pode ser alto — e a pausa real vista pela aplicação é maior que a pausa reportada no GC log.

### 4.4 GC Roots: O Que É Rastreado

A marcação parte dos GC Roots — referências que são definitivamente vivas:

| GC Root | Descrição | Exemplo |
|---|---|---|
| Stack de threads | Variáveis locais e parâmetros em todos os frames | `Pedido p = new Pedido()` em método ativo |
| Campos estáticos | Variáveis estáticas de classes carregadas | `static Cache INSTANCE` |
| JNI References | Referências mantidas por código nativo | JNI `NewGlobalRef()` |
| ClassLoader references | Classes carregadas por CLs ativos | Toda classe do App ClassLoader |
| Monitor objects | Objetos usados como locks de `synchronized` | `synchronized(obj)` em uso |

Qualquer objeto não alcançável a partir desses roots é elegível para coleta.

### 4.5 G1GC: Regiões e Mixed GC

O G1 divide o heap em **regiões de tamanho fixo** (1–32 MB, calculado como `heap_size / 2048`):

```
Heap G1 (exemplo: 16 GB, regiões de 8 MB = 2048 regiões):

  [Eden][Eden][Eden][S0  ][S1  ][Old ][Old ][Humongous  ][Old ][Free]
  [Eden][Free][Old ][Old ][Free][Old ][Free][           ][Free][Free]
  ...

  Cada região tem um tipo dinâmico — pode mudar entre GC cycles
```

**Mixed GC:** após o ciclo de concurrent marking, G1 sabe quais regiões Old têm mais lixo. No Mixed GC, ele coleta **todas as regiões Young + algumas regiões Old** (as mais cheias de lixo), mantendo a pausa dentro do `MaxGCPauseMillis`.

**Humongous Objects:** objetos > 50% do tamanho de região (ex: > 4 MB para regiões de 8 MB) são alocados diretamente no Old Gen em regiões contíguas. Não passam pelo Young Gen, não beneficiam da coleta frequente do Minor GC, e podem causar fragmentação de regiões.

### 4.6 Concurrent Marking (G1)

G1 realiza a marcação **concorrentemente** com a aplicação, em múltiplas fases:

```
Fase                    | Concurrent? | Descrição
------------------------|-------------|-------------------------------------------
Initial Mark            | STW (curto) | Marca raízes diretas; piggyback em GC Minor
Root Region Scan        | Concurrent  | Escaneia Survivor regions do Minor GC anterior
Concurrent Mark         | Concurrent  | Marca todos os objetos vivos no Old Gen
Remark                  | STW (curto) | Finaliza a marcação (SATB snapshot)
Cleanup                 | STW (curto) | Identifica regiões completamente vazias
```

O custo é distribuído ao longo do tempo: em vez de um grande STW, a JVM paga um overhead contínuo de ~5–10% de CPU para o concurrent marking.

---

## 5. Ferramentas e Instrumentação

### 5.1 Habilitando GC Logging (JDK 21)

```bash
java \
  -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
  -jar app.jar

# Decodificando os campos:
# gc*           → todos os subsistemas de GC
# file=gc.log   → arquivo de saída (+ rotação com filecount/filesize)
# time          → timestamp wall-clock
# uptime        → tempo desde início da JVM
# level         → INFO, DEBUG, etc.
# tags          → gc, gc+heap, gc+phases, etc.
```

### 5.2 Lendo uma Linha de GC Log

```
[2024-11-15T10:42:33.456+0000][5.234s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 234M->178M(512M) 12.345ms

Decodificando:
  GC(42)                    → 43ª coleta desde início (índice 0-based)
  Pause Young (Normal)      → tipo: GC Minor, subtipo Normal
  (G1 Evacuation Pause)     → fase do G1
  234M->178M(512M)          → heap antes→depois(máximo)
  12.345ms                  → duração da pausa STW
```

### 5.3 JFR: Eventos de GC

```bash
# Gravar JFR com eventos de GC
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/gc.jfr

# Eventos relevantes:
# jdk.GarbageCollection        — cada coleta (tipo, duração, cause)
# jdk.GCHeapSummary            — before/after cada GC (used, committed)
# jdk.YoungGarbageCollection   — detalhes específicos do Young GC
# jdk.OldGarbageCollection     — detalhes do Old Gen GC
# jdk.GCPhasePause             — fases individuais do G1
```

### 5.4 VisualVM e JConsole

No VisualVM com plugin Visual GC:
- Aba **Monitor** → painel CPU mostra "GC activity" como linha separada.
- Plugin Visual GC mostra animação em tempo real do Eden, S0, S1, e Old Gen sendo preenchidos e esvaziados.
- Acima de 10% GC activity: preocupante. Acima de 30%: crítico.

---

## 6. Metodologia Prática

### 6.1 Métricas Essenciais de GC

| Métrica | Como calcular | SLO típico |
|---|---|---|
| Throughput de GC | `1 - (tempo_total_GC / tempo_total)` | > 99% (GC usa < 1% do tempo) |
| Frequência de Minor GC | Número de Minor GCs / minuto | < 10/min para serviços REST |
| Duração de pausa p99 | Histograma de durações de pausa | < 100 ms (G1), < 2 ms (ZGC) |
| Frequência de Full GC | Full GCs por hora | 0 em produção saudável |

### 6.2 GC Overhead como Proxy de Saúde

```bash
# Calcular GC overhead a partir do GC log
grep "Pause" gc.log | awk '{
    match($0, /([0-9]+\.[0-9]+)ms/, arr);
    total += arr[1]; count++
}
END {
    print "Total GC time: " total "ms"
    print "GC pauses: " count
    print "Avg pause: " total/count "ms"
}'
```

### 6.3 Escolhendo o Coletor

```
SLO de latência < 10ms p99?
  → ZGC (JDK 15+) ou Shenandoah
  → Configuração: -XX:+UseZGC

Aplicação batch/ETL, throughput > latência?
  → ParallelGC
  → Configuração: -XX:+UseParallelGC

Caso geral (latência < 200ms p99, heap 1–32 GB)?
  → G1 (default)
  → Configuração: -XX:+UseG1GC (ou omitir — é o default)
```

### 6.4 Flags de Baseline (G1, JDK 21)

```bash
java \
  -Xms4g -Xmx4g \                           # Heap fixo — evita resize durante execução
  -XX:+UseG1GC \                             # Explícito (é o default)
  -XX:MaxGCPauseMillis=200 \                # Target de pausa (G1 tenta honrar, não garante)
  -XX:G1HeapRegionSize=16m \               # Tamanho de região (auto se omitido)
  -Xlog:gc*:file=gc.log:time,uptime,tags \ # Logging essencial
  -jar app.jar
```

---

## 7. Hands-on / Laboratório

### Objetivo

Observar GC minor, major e Full GC em logs reais e calcular métricas de saúde.

```bash
mkdir -p lab-1.3.1/src/main/java/lab
cd lab-1.3.1
```

**`src/main/java/lab/GCPressureDemo.java`:**

```java
package lab;

import java.util.*;
import java.util.concurrent.*;

public class GCPressureDemo {

    static volatile List<byte[]> retainedObjects = new ArrayList<>();

    public static void main(String[] args) throws Exception {
        System.out.println("Gerando pressão de GC. Observe gc.log em paralelo.");
        System.out.println("Pressione Ctrl+C para parar.\n");

        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

        // Thread 1: objetos de vida curta (Young Gen pressure)
        scheduler.scheduleAtFixedRate(() -> {
            for (int i = 0; i < 1000; i++) {
                byte[] shortLived = new byte[1024]; // 1 KB, vida curta
            }
        }, 0, 1, TimeUnit.MILLISECONDS);

        // Thread 2: a cada 10s, adiciona 50 MB ao Old Gen (simula cache)
        scheduler.scheduleAtFixedRate(() -> {
            retainedObjects.add(new byte[50 * 1024 * 1024]); // 50 MB
            System.out.printf("[%ds] Old Gen: +50MB. Total retido: %d MB%n",
                System.currentTimeMillis() / 1000 % 1000,
                retainedObjects.size() * 50);

            if (retainedObjects.size() >= 8) {
                retainedObjects.clear();
                System.out.println("Cache expirado — objetos liberados");
            }
        }, 0, 10, TimeUnit.SECONDS);

        Thread.sleep(300_000); // 5 minutos
        scheduler.shutdown();
    }
}
```

### Executar

```bash
mvn clean package -q

java -cp target/benchmarks.jar \
    -Xms256m -Xmx512m \
    -XX:+UseG1GC \
    -Xlog:gc*:file=/tmp/gc-demo.log:time,uptime,tags \
    lab.GCPressureDemo &

# Em outra janela, observar o log em tempo real:
tail -f /tmp/gc-demo.log | grep -E "Pause|Full|GC\("
```

### Perguntas para Responder

1. Quantos GC Minors por minuto você observa?
2. Algum Full GC ocorreu? Em que momento (uptime)?
3. Qual é a duração de pausa p50 e p99 dos Minor GCs?
4. Mude para ZGC (`-XX:+UseZGC`) e compare as pausas.

### Critério de Sucesso

- Você identifica no log linhas de Pause Young vs. Pause Full.
- Você calcula o GC overhead dos primeiros 60 segundos.
- Você observa a diferença de pausa entre G1 e ZGC no mesmo workload.

> **Medido em:** OpenJDK 21.0.3, 512 MB heap, G1GC. Minor GC: ~8–15/min, pausa ~8–25ms. Full GC: após 8ª adição (~80s), pausa ~180ms. Com ZGC: mesma carga, pausa máxima ~2ms.

---

## 8. Casos Reais

### "O servidor 'trava' por 2 segundos a cada 30 minutos"

*Sistema: API de relatórios, Spring Boot, JDK 11, G1GC padrão, heap de 16 GB.*

Incidente periódico com sintoma: todas as requisições travavam por ~2s exatamente a cada 30 minutos.

```bash
grep "Pause Full" gc.log
# [10:00:02] GC(891) Pause Full (G1 Evacuation Failed) 14.2G->7.1G(16G) 2145ms
# [10:30:02] GC(1247) Pause Full (G1 Evacuation Failed) 14.1G->7.0G(16G) 2089ms
```

`G1 Evacuation Failed` significa que G1 tentou evacuar objetos Young para o Old Gen, mas o Old Gen estava cheio demais. Como fallback, G1 fez um Full GC.

A periodicidade de 30 minutos vinha de um cache com TTL de 30 minutos que expirava e era regenerado completamente, criando um pico de alocação.

**Solução:** migrar para ZGC + TTL randomizado entre 25–35 minutos (evitou thundering herd de expiração).

### "Minor GC de 200ms em serviço com heap pequeno"

*Sistema: serviço REST, heap de 1 GB, muitos objetos retidos no Young Gen por threads lentas.*

Minor GCs tipicamente duram 10–30ms para heaps de 1 GB. Este serviço tinha pausas de 150–250ms — 10× mais lento que o esperado.

```bash
-Xlog:gc+phases=debug:file=gc-phases.log

# Log mostrou:
# GC(123) Pre Evacuate Collection Set: 0.2ms
# GC(123) Evacuate Collection Set: 187.3ms  ← lento
# GC(123) Post Evacuate Collection Set: 1.1ms
```

A fase de evacuação lenta revelou que muitos objetos "jovens" tinham referências para objetos Old Gen — o card table scan estava varrendo uma porção grande do Old Gen.

**Causa raiz:** threads de processamento lento (latência de 500ms em chamadas externas) mantinham objetos Young vivos por tempo suficiente para o Young Gen encher 3–4 vezes antes de morrer — resultado: Survivor spaces cheios, promoção prematura massiva, Old Gen fragmentado.

**Solução:** aumentar o Young Gen (`-XX:NewSize=512m -XX:MaxNewSize=512m`) para acomodar mais objetos antes do GC.

---

## 9. Anti-patterns

### Anti-pattern 1 — Ignorar Full GC

Um Full GC ocasional pode não parecer problema se a latência média está boa. Mas um Full GC de 2 segundos em um sistema com p99 SLO de 200ms é uma violação imediata. **Sempre verificar frequência de Full GC no GC log.**

```bash
grep -c "Pause Full" gc.log  # deve ser 0 em produção saudável
```

### Anti-pattern 2 — Heap muito grande sem ZGC

Com G1 e heap de 64 GB, um Full GC pode durar 30–60 segundos. Grandes heaps (> 16 GB) exigem coletores concorrentes (ZGC/Shenandoah) para manter pausas curtas.

### Anti-pattern 3 — Ignorar a Frequência de Minor GC

Minor GCs frequentes (> 100/min) indicam alta pressão de alocação — possível "allocation pressure" mesmo que cada pausa seja curta. O custo agregado importa: 100 pausas × 20ms = 2s/min em overhead de GC.

### Anti-pattern 4 — Confiar apenas em `-XX:MaxGCPauseMillis`

`MaxGCPauseMillis` é um *target*, não uma garantia. G1 tenta honrá-lo ajustando o tamanho do Young Gen, mas pode falhar com Humongous allocations, promotion failures ou heap muito cheio.

### Anti-pattern 5 — Heap não Fixo em Produção

```bash
# ❌ Heap variável: -Xms1g -Xmx8g
# JVM começa com 1 GB e expande conforme necessário
# Cada expansão tem custo: alocação de OS, inicialização de páginas

# ✅ Heap fixo: -Xms4g -Xmx4g
# Elimina overhead de resize; JVM reserva tudo no início
# Garante que OOM ocorre de forma previsível (não após long-running degradation)
```

---

## 10. Checklist Operacional

### Configuração de Baseline

- [ ] Heap fixo configurado: `-Xms` = `-Xmx` (elimina resize em produção).
- [ ] GC logging habilitado com rotação: `-Xlog:gc*:file=gc.log:time,uptime,tags:filecount=5,filesize=20m`.
- [ ] Coletor adequado selecionado para o SLO de latência (G1 para geral, ZGC para < 10ms p99).
- [ ] `-XX:MaxGCPauseMillis` configurado (G1): valor baseado em SLO, não no default de 200ms.

### Monitoramento em Produção

- [ ] Alertas configurados para: Full GC count > 0/hora, GC overhead > 5%, pausa p99 > SLO.
- [ ] Métricas expostas via JMX ou JFR: `java.lang:type=GarbageCollector` (count, time por collector).
- [ ] GC logs retidos por pelo menos 48 horas para correlação com incidentes.
- [ ] Prometheus GC metrics: `jvm_gc_pause_seconds_*` se usando micrometer.

### Diagnóstico de Problema de GC

- [ ] Verificar frequência de Full GC: `grep -c "Pause Full" gc.log`.
- [ ] Calcular GC overhead: total de ms em pausas / uptime total.
- [ ] Identificar cause do GC: `G1 Evacuation Failed`, `GCLocker`, `Metadata GC Threshold`, etc.
- [ ] Verificar se Humongous allocations estão ocorrendo: `grep "Humongous" gc.log`.
- [ ] Verificar Time-to-Safepoint: `-Xlog:safepoint=info` se pausas inexplicavelmente longas.

### Antes de Adicionar Flags de Tuning

- [ ] Confirmar que o problema é realmente de GC (não CPU, I/O, ou lock contention).
- [ ] Entender a distribuição de objetos: usar JFR `jdk.ObjectAllocationInNewTLAB` para top allocators.
- [ ] Medir baseline com GC logging antes e depois de cada mudança (nunca múltiplas flags de uma vez).
- [ ] Testar com workload representativo de produção (não apenas testes unitários).

---

## 11. Deep Dive

### 11.1 Promotion Failure vs. Evacuation Failure

Dois erros distintos, com causas e soluções diferentes:

**Promotion Failure (Parallel GC / Serial GC):**
- Ocorre quando objetos promovidos do Young Gen não cabem no Old Gen.
- Causa Full GC imediato.
- Diagnóstico: `[GC (Promotion Failed)` no log.

**Evacuation Failure (G1GC):**
- Ocorre quando G1 não consegue evacuar (copiar) objetos de regiões Young/Old para outras regiões.
- Causa: Old Gen muito cheio, sem regiões livres para receber evacuados.
- G1 cai para Full GC como fallback.
- Diagnóstico: `Pause Full (G1 Evacuation Failed)`.

Diferença crítica: Evacuation Failure é mais tolerável inicialmente (G1 tem mais fallbacks), mas indica o mesmo problema fundamental: Old Gen saturado.

### 11.2 Soft References e o GC

`SoftReference` só é coletada quando a JVM está sob pressão de memória. Caches implementados com `SoftReference` têm comportamento não-determinístico de GC:

```java
// Cache com SoftReference — comportamento suspeito
Map<String, SoftReference<ExpensiveObject>> cache = new HashMap<>();

// SoftReferences são mantidas até quase-OOM
// Quando o GC as coleta, pode levar a uma "avalanche" de coletas
// em situações de pressão de memória — piorando o problema
```

O HotSpot usa a heurística: `SoftReference` sobrevive `(clock - timestamp) <= heap_free_ratio * 1000ms` por MB livre no heap. Com heap 50% livre, uma SoftRef sobrevive ~500s após sua última referenciação forte.

### 11.3 Finalização e GC

Objetos com `finalize()` sobreescrito exigem tratamento especial:
1. Quando o objeto morre, não é coletado imediatamente.
2. É colocado na **Finalizer queue** (fila de finalização).
3. O FinalizerThread executa `finalize()` assincronamente.
4. Apenas no GC **seguinte** o objeto é efetivamente coletado.

Isso dobra o custo de vida do objeto e cria uma fila que pode crescer sem controle. **`finalize()` está depreciado no JDK 9 e pode ser removido em versões futuras.** Use `java.lang.ref.Cleaner` ou try-with-resources para limpeza determinística.

### 11.4 String Deduplication no G1

G1 tem uma feature opt-in que detecta Strings com o mesmo conteúdo e as faz compartilhar o mesmo array `char[]`:

```bash
java -XX:+UseG1GC -XX:+UseStringDeduplication \
     -XX:+PrintStringDeduplicationStatistics \
     -jar app.jar
```

Para aplicações que processam muitas Strings similares (ex: microserviços que recebem JSONs com campos repetitivos), pode reduzir uso de heap em 10–30%. O custo é um scan adicional durante o GC concurrent.

### 11.5 Adaptive Sizing: Como G1 Ajusta o Young Gen

G1 ajusta dinamicamente o tamanho do Young Gen entre `G1NewSizePercent` (default: 5%) e `G1MaxNewSizePercent` (default: 60%) do heap. O objetivo: atingir `MaxGCPauseMillis`.

```
Ciclo adaptativo do G1:
  Pausa > MaxGCPauseMillis → reduz Young Gen (menos objetos para evacuar)
  Pausa < MaxGCPauseMillis → aumenta Young Gen (menos GCs, maior throughput)
```

Isso significa que `MaxGCPauseMillis=50` pode resultar em **Young Gen menor** e **GCs mais frequentes** — o oposto do que parece intuitivo. Para maximizar throughput com G1, aumentar `MaxGCPauseMillis` (não diminuir).

### 11.6 GCLocker: Interação com JNI

Quando código JNI "prende" (pins) um array Java via `GetPrimitiveArrayCritical`, o GC não pode mover aquele objeto. Se um GC precisa ocorrer enquanto o array está pinned:

```
JNI: GetPrimitiveArrayCritical(array)  ← array pinned
  Outro thread tenta alocar → TLAB cheio → Eden cheio
  GC precisa ocorrer
  → GC esperará pelo final da seção crítica JNI
  → GC log: Pause Young (GCLocker)
```

Seções JNI críticas longas podem atrasar GCs e acumular pressão de alocação. Diagnóstico: `grep "GCLocker" gc.log`.

---

## 12. Exercícios

### Básico

**B1:** Execute o `GCPressureDemo` com `-Xmx512m -XX:+UseG1GC` e `-Xlog:gc:stdout:uptime`. Conte quantos GC Minor (Pause Young) ocorrem nos primeiros 60 segundos. Calcule a frequência por minuto.

**B2:** Modifique o `GCPressureDemo` para adicionar objetos de 200 MB em vez de 50 MB, e reduza o heap para `-Xmx512m`. O que acontece? Identifique no log se ocorre um Pause Full e qual é a cause reportada.

**B3:** Execute a mesma carga com três coletores diferentes:
```bash
java -XX:+UseSerialGC ...
java -XX:+UseParallelGC ...
java -XX:+UseG1GC ...
```
Registre a pausa máxima observada em cada caso. O que explica as diferenças?

### Intermediário

**I1:** Usando `-Xlog:gc+phases=debug`, identifique qual fase do G1 Minor GC (Pre-Evacuate, Evacuate, Post-Evacuate) domina o tempo de pausa na sua execução. Por que essa fase específica é dominante?

**I2:** Configure `-XX:MaxGCPauseMillis=50` para o G1 e execute o `GCPressureDemo`. Compare:
- Frequência de GC com `MaxGCPauseMillis=50` vs. `MaxGCPauseMillis=500`
- Pausa p99 em cada caso
Explique o trade-off que você observou.

**I3:** Simule um ClassLoader leak (do módulo 1.2.2) e observe como ele afeta o GC: crie 20 ClassLoaders com 100 classes cada, sem fechar. Habilite `-Xlog:gc*:file=gc-cl-leak.log`. Você observa algum `Metadata GC Threshold` como cause de GC? Por quê?

### Avançado

**A1:** Implemente um micro-benchmark JMH que mede a latência de alocação em três cenários:
1. Objetos de 100 bytes (cabe no TLAB facilmente)
2. Objetos de 500 KB (TLAB típico é 1 MB, mas pode causar flush)
3. Objetos de 5 MB (Humongous Object — vai direto para Old Gen)

Use `-prof gc` no JMH para ver o GC overhead de cada benchmark. Reporte as diferenças em ns/op e em GC overhead.

**A2:** Usando JFR com o evento `jdk.ObjectAllocationInNewTLAB` e `jdk.ObjectAllocationOutsideTLAB`, identifique os top 5 tipos de objetos por bytes alocados em uma aplicação Spring Boot durante um load test de 60 segundos. Para cada tipo, proponha uma estratégia de redução de alocação.

**A3:** Investigue o impacto do write barrier em sua aplicação: compile o mesmo código com `-XX:+UseG1GC` (write barriers ativos) e com `-XX:+UseEpsilonGC` (sem write barriers, sem GC). Use JMH para medir a diferença de throughput em um benchmark que faz muitas escritas de referências (ex: preencher um `ArrayList` com objetos). O overhead do write barrier é quanto percent?

---

## 13. Resumo Executivo

- A Generational Hypothesis — a maioria dos objetos morre jovem — é a base empírica que permite GCs modernos serem eficientes: coletando com alta frequência apenas a região jovem (Young Gen), onde há muito lixo, e raramente a região velha (Old Gen).
- Os três algoritmos base são Mark-Sweep (fragmenta, não move), Mark-Compact (compacta, lento por mover), e Copying (sem fragmentação, usa 50% do espaço); cada GC moderno combina esses algoritmos por região/geração.
- O ciclo Young Gen (GC Minor) envolve TLAB → Eden → Survivors; quando Eden esgota, STW copia objetos vivos para o Survivor seguinte ou promove para Old Gen.
- O write barrier é inserido pelo JIT em cada escrita de referência para manter o Card Table atualizado, permitindo que o GC Minor não precise escanear o Old Gen inteiro.
- Safe points são mecanismo pelo qual todas as threads param em estado seguro para STW; o Time-to-Safepoint (TTSP) não aparece na pausa reportada no GC log, mas contribui para a latência real.
- G1 divide o heap em regiões de tamanho fixo e realiza Concurrent Marking paralelamente à aplicação, pagando ~5–10% de overhead de CPU em troca de pausas menores e mais previsíveis.
- `G1 Evacuation Failed` indica Old Gen sem espaço para receber evacuados — causa Full GC como fallback; o evento mais custoso, que deve ser zero em produção saudável.
- Humongous Objects (> 50% do tamanho de região G1) são alocados direto no Old Gen, não beneficiam do GC Minor, e causam fragmentação de regiões.
- ZGC realiza marcação e compactação **completamente concorrentes**, atingindo pausas < 2ms independentemente do tamanho do heap — ao custo de ~10–15% de overhead de CPU e memória adicional para load barriers.
- O diagnóstico de problemas de GC começa sempre pelo GC log: frequência de Full GC, GC overhead total, e a cause de cada coleta são os três indicadores primários.

---

## 14. Próximo Módulo

**[Módulo 1.3.2 — Lendo GC Logs: Unified Logging e Interpretação de Pausas]**

### O que você aprenderá

- O formato completo do Unified Logging do JDK 9+ e como decodificar cada campo.
- Como correlacionar eventos no GC log com métricas de latência da aplicação.
- Como identificar os padrões de log associados a cada modo de falha: Evacuation Failed, Humongous allocations, Metaspace GC, GCLocker, promoção prematura.
- Scripts e ferramentas para análise automatizada de GC logs (GCEasy, GCViewer, `grok`).
- Como usar `-Xlog:gc+phases` para diagnosticar qual fase de GC está sendo lenta.

### Evolução de Conhecimento

No módulo atual você aprendeu os algoritmos e mecanismos internos do GC. No 1.3.2, o foco é na **observabilidade**: como ler os sinais que o GC emite e traduzir em diagnósticos acionáveis. Os conceitos de Minor GC, Mixed GC, Full GC, Evacuation Failed aprendidos aqui serão o vocabulário necessário para interpretar os logs.

| Conceito de 1.3.1 | Como evolui em 1.3.2 |
|---|---|
| Minor GC / Major GC / Full GC | Identificar no log exatamente qual ocorreu e quando |
| `G1 Evacuation Failed` | Diagnóstico da cause no log + sequência de eventos que levou a ela |
| Concurrent Marking phases | Leitura de fases individuais com `-Xlog:gc+phases=debug` |
| GC overhead como métrica | Cálculo automatizado a partir do log + alertas |
| Humongous Objects | Identificar no log alocações Humongous e correlacionar com pressão de GC |

---

*Referências: Oracle GC Tuning Guide JDK 21, JEP 439 (Generational ZGC), Aleksey Shipilëv — "Garbage Collection in Java" (JVMLS 2016), OpenJDK source — `g1CollectedHeap.cpp`, `cardTableBarrierSet.cpp`.*
