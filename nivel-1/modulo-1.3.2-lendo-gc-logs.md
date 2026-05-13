# Módulo 1.3.2 — Lendo GC Logs: Unified Logging e Interpretação de Pausas

> **Pré-requisitos:** [Módulo 1.3.1 — GC Foundations]
> **Tempo estimado:** 2 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

O GC log é o instrumento de diagnóstico mais direto disponível para a JVM — produzido com overhead praticamente zero (< 0,5%), sem necessidade de agentes externos, e persistente entre instâncias. É a primeira fonte de evidência em qualquer incidente de performance relacionado a GC.

Sem GC logging habilitado em produção, você está diagnosticando cegamente: não há como saber post-mortem se um pico de latência foi causado por um Full GC de 3 segundos ou por lock contention. Com o log, a correlação é imediata.

A habilidade de ler GC logs é pré-requisito para todos os módulos de tuning de GC (2.3.x, 3.3.x): as análises avançadas de G1, ZGC e allocation profiling partem do GC log como fonte de verdade.

---

## 2. Fundamentos Conceituais

### 2.1 Estrutura de uma Linha de Log

O Unified Logging (JDK 9+) usa o formato:

```
[timestamp][uptime][level][tag] Descrição do evento

Exemplo:
[2024-11-15T10:42:33.456+0000][5.234s][info][gc] GC(42) Pause Young (Normal) 234M->178M(512M) 12.3ms
│                              │       │     │    │       │             │       │               │
│                              │       │     │    │       │             │       │               └── Duração STW
│                              │       │     │    │       │             │       └── heap antes→depois(máx)
│                              │       │     │    │       │             └── Tipo de pausa
│                              │       │     │    │       └── GCId (índice desta coleta)
│                              │       │     │    └── Tag: categoria do evento
│                              │       │     └── Nível: info, debug, trace
│                              │       └── Uptime da JVM em segundos
│                              └── Timestamp wall-clock (ISO-8601)
```

### 2.2 Hierarquia de Tags

```
gc           → eventos de alto nível (uma linha por GC)
gc+heap      → heap used/committed before/after
gc+phases    → fases internas (Pre Evacuate, Evacuate, etc.)
gc+ref       → processamento de SoftRef/WeakRef/PhantomRef
gc+age       → distribuição de idades nos Survivor spaces
gc+marking   → fases do concurrent marking (G1, ZGC)
gc+task      → threads de GC worker
gc+region    → status por região (G1)
```

`-Xlog:gc` captura apenas o nível top; `-Xlog:gc*` captura todas as subtags.

### 2.3 Eventos Críticos a Reconhecer

| Evento no log | Significado | Gravidade |
|---|---|---|
| `Pause Young (Normal)` | GC minor normal | Normal |
| `Pause Young (Concurrent Start)` | G1 iniciando marcação concurrent | Normal — monitorar |
| `Pause Young (Mixed)` | G1 coletando regiões Old | Saudável |
| `Pause Full` | Full GC stop-the-world completo | Grave se frequente |
| `G1 Evacuation Failed` | Old Gen cheio durante evacuação | Crítico |
| `Humongous Allocation` | Objeto > 50% de uma região G1 | Atenção |
| `To-space Exhausted` | Survivor Spaces cheios | Pressão de promoção |
| `GCLocker` | GC aguardando seção crítica JNI | Investigar JNI |
| `Metadata GC Threshold` | Metaspace chegando ao limite | ClassLoader leak? |

---

## 3. Base Teórica

### 3.1 Configurando o Unified Logging (JDK 9+)

```bash
# Mínimo para produção (overhead < 0.5%):
-Xlog:gc:file=gc.log:time,uptime,tags

# Completo para diagnóstico (ainda baixo overhead):
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m

# Apenas no console (desenvolvimento):
-Xlog:gc*::time,uptime,tags

# Diferença entre gc e gc*:
# gc    → apenas eventos de alto nível (uma linha por pausa)
# gc*   → todos os subsistemas: gc, gc+heap, gc+phases, gc+ref, gc+age, etc.
```

> Antes do JDK 9, as flags eram `-XX:+PrintGCDetails`, `-XX:+PrintGCDateStamps`, `-Xloggc:file.log`. No JDK 21 ainda funcionam como aliases, mas estão deprecated — preferir o formato unificado.

### 3.2 Anatomia de Logs por Coletor

#### G1GC — Log Completo (`gc*`)

```
# GC Minor (Pause Young):
[5.234s][info][gc      ] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 234M->178M(512M) 12.345ms
[5.234s][info][gc,phases] GC(42) Pre Evacuate Collection Set: 0.1ms
[5.234s][info][gc,phases] GC(42) Merge Heap Roots: 0.2ms
[5.234s][info][gc,phases] GC(42) Evacuate Collection Set: 9.8ms    ← maior parte do tempo
[5.234s][info][gc,phases] GC(42) Post Evacuate Collection Set: 1.9ms
[5.234s][info][gc,heap  ] GC(42) Eden regions: 45->0(46)
[5.234s][info][gc,heap  ] GC(42) Survivor regions: 4->5(6)
[5.234s][info][gc,heap  ] GC(42) Old regions: 78->78
[5.234s][info][gc,heap  ] GC(42) Humongous regions: 0->0

# G1 Concurrent Start (início do ciclo de marking):
[45.123s][info][gc] GC(89) Pause Young (Concurrent Start) (G1 Humongous Allocation) 410M->398M(512M) 15.1ms
[45.124s][info][gc] GC(89) Concurrent Mark Cycle
[47.891s][info][gc] GC(89) Concurrent Mark Cycle 2767.234ms  ← fase concurrent (app roda durante isso)

# Remark (STW curto para finalizar marcação):
[47.891s][info][gc] GC(92) Pause Remark 398M->398M(512M) 8.234ms

# Mixed GC (Young + algumas regiões Old):
[48.012s][info][gc] GC(93) Pause Young (Mixed) (G1 Evacuation Pause) 398M->287M(512M) 18.7ms
```

#### ZGC — Log (`gc*`)

```
# ZGC: todas as coletas são concurrent; pausas STW são sub-milissegundo
[5.123s][info][gc       ] GC(12) Garbage Collection (Proactive) 234M(46%)->156M(31%)
[5.123s][info][gc,phases] GC(12) Pause Mark Start 0.456ms    ← única pausa STW (muito curta)
[5.234s][info][gc,phases] GC(12) Concurrent Mark 110.234ms   ← app roda
[5.234s][info][gc,phases] GC(12) Pause Mark End 0.234ms      ← segunda pausa curta
[5.234s][info][gc,phases] GC(12) Concurrent Relocate 45.123ms ← compactação concorrente
```

#### Parallel GC — Log (`gc*`)

```
# Parallel GC: Full STW para Young e Old
[2.123s][info][gc] GC(5) Pause Young (Allocation Failure) 128M->45M(512M) 35.234ms
[120.4s][info][gc] GC(28) Pause Full (Ergonomics) 450M->230M(512M) 1234.567ms
```

### 3.3 Calculando Métricas a Partir do Log

```bash
# GC pause p50, p99, max (todos os tipos):
grep "Pause" gc.log | \
    awk '{match($0, /([0-9]+\.[0-9]+)ms$/, arr); print arr[1]}' | \
    sort -n | \
    awk 'BEGIN{n=0} {a[n++]=$1}
         END{printf "Count: %d\np50: %.1fms\np99: %.1fms\nMax: %.1fms\n",
             n, a[int(n*0.50)], a[int(n*0.99)], a[n-1]}'

# Frequência de Full GC:
grep -c "Pause Full" gc.log  # deve ser 0 em produção saudável

# GC overhead total:
grep "Pause" gc.log | \
    awk '{match($0, /([0-9]+\.[0-9]+)ms$/, arr); sum += arr[1]}
         END{printf "Total GC time: %.1fms\n", sum}'

# Headroom após cada GC:
grep "Pause Young" gc.log | \
    awk '{match($0, /([0-9]+)M->([0-9]+)M\(([0-9]+)M\)/, arr);
          headroom = arr[3] - arr[2];
          pct = headroom / arr[3] * 100;
          printf "after=%.0fMB headroom=%.0fMB (%.0f%%)\n", arr[2], headroom, pct}'
```

---

## 4. Funcionamento na JVM (Unified Logging Internals)

### 4.1 A Arquitetura do Unified Logging (JEP 158)

O framework de logging unificado do JDK 9+ (JEP 158) substituiu os múltiplos mecanismos de logging espalhados pelo HotSpot. Internamente:

```
HotSpot C++ code:
  log_info(gc)("GC(%d) Pause Young...", gcid)
    │
    ▼
LogMessage → tag set {gc}
    │
    ▼
LogOutput → filtra por nível e tag
    │
    ▼
AsyncLogWriter (thread separada) → escreve no arquivo/stdout
```

O ponto crítico: **a escrita em disco é assíncrona**. O GC thread não bloqueia esperando o log ser escrito — ele apenas enfileira a mensagem. Isso garante que o overhead de logging no GC seja mínimo (< 1 µs por evento).

### 4.2 GCId: Correlacionando Linhas de Log

Cada ciclo de GC recebe um `GCId` monotonicamente crescente, alocado atomicamente. Todas as linhas de log relacionadas ao mesmo GC compartilham o mesmo `GC(N)`:

```
GC(42) Pause Young (Normal) ... 12.345ms   ← evento principal
GC(42) Eden regions: 45->0(46)             ← mesmo GC(42)
GC(42) Evacuate Collection Set: 9.8ms      ← mesmo GC(42)
GC(43) Pause Young (Normal) ... 10.123ms   ← próximo GC
```

Isso permite reconstruir a sequência exata de eventos mesmo em logs de alta frequência. O GCId é exposto em JFR como `jdk.GarbageCollection.gcId`.

### 4.3 Safe Point vs. Pausa Reportada

A pausa no log representa o tempo **dentro** do safe point — do momento que todas as threads pararam até retomarem. Mas existe um custo adicional não reportado: o **Time-to-Safepoint (TTSP)**, o tempo que a JVM levou para trazer todas as threads ao safe point.

```
Linha do tempo real:
  t=0ms:   JVM sinaliza safe point
  t=2ms:   Última thread para (TTSP = 2ms — NÃO aparece no log)
  t=2ms:   GC começa
  t=14ms:  GC termina
  t=14ms:  Threads retomam

Log reporta: "Pause Young 12ms"
Latência real sentida pela aplicação: 14ms (TTSP + pausa)
```

Para ver o TTSP:

```bash
-Xlog:safepoint:file=safepoint.log:time,uptime,tags

# Saída:
# [5.234s][info][safepoint] Safepoint "G1CollectForAllocation",
#   Time since last: 1234ms,
#   Reaching safepoint: 2.345ms,   ← TTSP
#   Cleanup: 0.123ms,
#   At safepoint: 12.345ms         ← tempo do GC
```

TTSP > 5ms indica threads "resistentes" — loops JIT sem safepoint polls, código JNI crítico longo.

### 4.4 JFR vs. GC Log: Complementaridade

Ambos capturam informações de GC, mas com granularidades diferentes:

| Aspecto | GC Log | JFR |
|---|---|---|
| Formato | Texto estruturado | Binário comprimido |
| Overhead | < 0.5% | < 1% |
| Histórico | Persistente em arquivo | Ring buffer (default 250 MB) |
| Granularidade | Por fase de GC | Por evento + callstack |
| Allocation profiling | Não | Sim (`jdk.ObjectAllocationInNewTLAB`) |
| Correlação com código | Não | Sim (eventos ligados a frames de stack) |
| Melhor para | Diagnóstico de pausas, trending | Root cause analysis, allocation source |

**Uso recomendado:** GC log sempre habilitado em produção; JFR habilitado com low overhead profile para gravação contínua (dump on demand durante incidentes).

### 4.5 Sintaxe Completa do `-Xlog`

```
-Xlog:[what]:[output]:[decorators]:[output-options]

Exemplos:
  -Xlog:gc                          → stdout, decorators default
  -Xlog:gc*:file=gc.log             → arquivo, tags gc e subtags
  -Xlog:gc+heap=debug               → tag gc+heap no nível debug
  -Xlog:gc*:file=gc.log:time,uptime → decoradores específicos
  -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m  → rotação

Seletor de tags:
  gc         → apenas eventos com tag gc
  gc*        → gc e todos os filhos (gc+heap, gc+phases, etc.)
  gc+phases  → apenas gc+phases
  gc,phases  → eventos com AMBAS as tags gc E phases

Níveis: error, warning, info (default), debug, trace
  -Xlog:gc=debug   → nível debug para tag gc
  -Xlog:gc*=trace  → máximo verbosidade (muito barulhento)
```

---

## 5. Ferramentas e Instrumentação

### 5.1 GCEasy — Análise Visual de Logs

GCEasy (https://gceasy.io) aceita upload de GC logs e gera:
- Throughput de GC e histograma de pause times
- Detecção automática de problemas (Full GC frequente, heap sizing incorreto)
- Gráficos de heap occupancy ao longo do tempo
- Comparação antes/depois de tuning

```bash
# Gerar log compatível com GCEasy:
-Xlog:gc*:file=gc-for-analysis.log:time,uptime,level,tags
```

### 5.2 GCViewer (local, open source)

GCViewer é uma alternativa local para análise de logs sem enviar dados para serviços externos. Útil para ambientes com restrições de segurança.

```bash
java -jar gcviewer-1.36.jar gc.log
```

### 5.3 VisualVM com Plugin Visual GC

O plugin **Visual GC** mostra em tempo real: Eden, S0, S1, Old Gen e Metaspace. É a forma mais visual de entender o ciclo generacional durante desenvolvimento.

```
Instalação: VisualVM → Tools → Plugins → Available → Visual GC → Install
```

### 5.4 JFR: Eventos de GC Relevantes

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/gc.jfr

# Eventos GC em JFR:
# jdk.GarbageCollection          → cada coleta (gcId, tipo, causa, duração)
# jdk.GCHeapSummary              → heap before/after cada GC
# jdk.YoungGarbageCollection     → detalhes do Young GC
# jdk.OldGarbageCollection       → detalhes do Old GC
# jdk.GCPhasePause               → fases individuais do G1
# jdk.ObjectAllocationInNewTLAB  → allocation profiling por tipo
```

---

## 6. Metodologia Prática

### 6.1 Duração Real de Pausa vs. Duração no Log

A duração no log é o tempo **dentro** do safe point. A latência real percebida pela requisição inclui TTSP + pausa. Para serviços com p99 SLO sensíveis, sempre verificar também o TTSP via `-Xlog:safepoint`.

### 6.2 Interpretando o Sizing do Heap a Partir do Log

```
GC log: 234M->178M(512M) 12.3ms
            │    │    │
            │    │    └── Heap máximo (Xmx)
            │    └── Heap usado após GC
            └── Heap usado antes do GC

Objetos liberados: 234 - 178 = 56 MB
Headroom após GC: 512 - 178 = 334 MB (65%)

Regra de saúde: headroom após GC > 30–40% do heap.
Headroom < 20%: heap subdimensionado.
Headroom > 70% consistentemente: heap superdimensionado.
```

### 6.3 Quando Aumentar Heap vs. Quando Otimizar Código

```
Sintoma: GC frequente, pausas curtas, headroom < 20%
Diagnóstico: allocation pressure — objetos criados rápido demais
Ação: investigar allocation source (JFR ObjectAllocationInNewTLAB) antes de aumentar heap.

Sintoma: GC infrequente, pausas longas (Full GC), headroom > 50%
Diagnóstico: objetos velhos acumulando (leak ou retenção)
Ação: heap dump analysis (módulo 2.6.3), não aumentar Xmx.

Sintoma: GC frequente E pausas longas
Diagnóstico: heap muito pequeno para a carga
Ação: aumentar Xmx e retestar com mesma carga.
```

### 6.4 Correlacionando GC com Latência de Aplicação

```bash
# Com Prometheus/Grafana: painel que sobrepõe:
# 1. histogram_quantile(0.99, rate(http_server_requests_seconds_bucket[1m]))
# 2. GC pause duration via JFR metric ou GC log parser

# Correlação temporal imediata revela se picos de latência coincidem com GC pauses
```

No GC log, o campo `time` (timestamp wall-clock) permite correlação direta com timestamps de acesso em application logs.

---

## 7. Hands-on / Laboratório

### Objetivo

Praticar leitura de GC logs: identificar eventos críticos, calcular métricas de saúde e correlacionar com comportamento da aplicação.

### Setup

Usar o `GCPressureDemo` do módulo 1.3.1:

```bash
java -cp target/benchmarks.jar \
    -Xms128m -Xmx256m \
    -XX:+UseG1GC \
    -Xlog:gc*:file=/tmp/gc-lab.log:time,uptime,level,tags \
    lab.GCPressureDemo &

APP_PID=$!
sleep 120  # deixar rodar 2 minutos
kill $APP_PID
```

### Análise do Log

```bash
# 1. Contar eventos por tipo
grep -oP "Pause \w+" /tmp/gc-lab.log | sort | uniq -c | sort -rn

# 2. Calcular pause stats (p50, p99, max)
grep "Pause Young" /tmp/gc-lab.log | \
    awk '{match($0, /([0-9]+\.[0-9]+)ms$/, a); print a[1]}' | \
    sort -n > /tmp/young-pauses.txt
COUNT=$(wc -l < /tmp/young-pauses.txt)
P50_LINE=$(echo "scale=0; $COUNT * 50 / 100" | bc)
P99_LINE=$(echo "scale=0; $COUNT * 99 / 100" | bc)
echo "Count: $COUNT"
sed -n "${P50_LINE}p" /tmp/young-pauses.txt | awk '{print "p50: " $1 "ms"}'
sed -n "${P99_LINE}p" /tmp/young-pauses.txt | awk '{print "p99: " $1 "ms"}'
tail -1 /tmp/young-pauses.txt | awk '{print "max: " $1 "ms"}'

# 3. Verificar Full GC
echo "Full GCs: $(grep -c 'Pause Full' /tmp/gc-lab.log)"

# 4. Calcular GC overhead (os últimos 60 segundos de uptime)
UPTIME_MS=120000  # 2 minutos em ms
TOTAL_GC=$(grep "Pause" /tmp/gc-lab.log | \
    awk '{match($0, /([0-9]+\.[0-9]+)ms$/, arr); sum += arr[1]} END{print sum}')
awk "BEGIN{printf \"GC overhead: %.2f%%\n\", $TOTAL_GC / $UPTIME_MS * 100}"
```

### Exercício Guiado

**Tarefa 1 — Identificar o Concurrent Start:**
```bash
grep "Concurrent Start" /tmp/gc-lab.log | head -5
```
O que ocorre imediatamente depois? Use `grep -A 3 "Concurrent Start"`.

**Tarefa 2 — Analisar Survivor Spaces:**
```bash
grep "Survivor regions" /tmp/gc-lab.log | head -20
```
Os Survivor spaces estão enchendo? (indicador: Survivor regions próximo do máximo indicado)

**Tarefa 3 — Comparar G1 vs. ZGC:**
```bash
# Reiniciar com ZGC
java -cp target/benchmarks.jar \
    -Xms128m -Xmx256m \
    -XX:+UseZGC \
    -Xlog:gc*:file=/tmp/gc-lab-zgc.log:time,uptime,level,tags \
    lab.GCPressureDemo &
sleep 120; kill $!

# Comparar máxima pausa entre os dois coletores
echo "=== G1GC ==="
grep "Pause" /tmp/gc-lab.log | \
    awk '{match($0, /([0-9]+\.[0-9]+)ms$/, a); max=(a[1]>max?a[1]:max)} END{print "Max pause: " max "ms"}'
echo "=== ZGC ==="
grep "Pause" /tmp/gc-lab-zgc.log | \
    awk '{match($0, /([0-9]+\.[0-9]+)ms$/, a); max=(a[1]>max?a[1]:max)} END{print "Max pause: " max "ms"}'
```

### Critério de Sucesso

- Você identifica e classifica pelo menos 3 tipos de eventos GC no log.
- Você calcula GC overhead manualmente (total de ms em pausa / uptime total).
- Você observa a diferença de pausa máxima entre G1 e ZGC.
- Você identifica o GCId do ciclo de Concurrent Marking e suas fases.

> **Medido em:** OpenJDK 21.0.3, heap 256 MB. G1: ~12 Minor GCs/min, p99 ~22ms. ZGC: p99 pausa < 1ms. GC overhead G1: ~1.2%.

---

## 8. Casos Reais

### "O p99 explodia uma vez por hora — era o GC log que não estava habilitado"

*Equipe de SRE, serviço de autenticação, JDK 11.*

Alertas de p99 disparando a cada ~60 minutos por ~3 segundos. CPU normal, memória normal — nenhuma pista. Após adicionar `-Xlog:gc*` e analisar com GCEasy, ficou evidente: Full GC de 3s a cada 62 minutos, correlacionado com o ciclo de expiração de um token cache.

Lição: GC logging deveria ser padrão em todo ambiente de produção, não algo habilitado apenas durante incidentes.

### "Pause Young de 200ms em serviço com heap pequeno — era o TTSP"

*Serviço de pagamentos, JDK 17, heap de 512 MB.*

GC logs mostravam `Pause Young 8ms` — normal para o heap. Mas o monitoramento de latência mostrava spikes de 200ms coincidindo com GC events. Aparente contradição.

Diagnóstico: `-Xlog:safepoint` revelou TTSP de 190ms. Uma thread processava arquivos CSV em um loop `while` sem chamadas de método — o JIT gerou código sem safepoint polls no loop.

```java
// Código problemático (simplificado):
while ((line = reader.readLine()) != null) {
    // processamento pesado sem chamadas de método externas
    for (int i = 0; i < line.length(); i++) {  // loop inner sem safepoint poll
        result += process(line.charAt(i));       // inline pelo JIT → sem safepoint
    }
}
```

**Solução:** adicionar chamadas explícitas a métodos não-inlined ou usar `-XX:+UseCountedLoopSafepoints` (JDK 17+) para forçar safepoint polls em loops contados.

### "GC overhead de 30% sem Full GC — allocation pressure invisível"

*API de busca, Spring Boot, JDK 21, heap 4 GB.*

GC overhead de 30% com Minor GCs muito frequentes (80/min). Sem Full GC, sem Evacuation Failure — parecia "apenas muitos objetos jovens morrendo". Time de desenvolvimento descartou como "comportamento normal do GC".

Análise com JFR `ObjectAllocationInNewTLAB` revelou: 70% das alocações eram `byte[]` gerados por serialização/deserialização de JSON (Jackson) — cada request deserializava o payload completo antes de processar.

**Solução:** streaming Jackson (`JsonParser` em modo streaming) reduziu alocações em 65%, GC overhead caiu de 30% para 4%.

---

## 9. Anti-patterns

### Anti-pattern 1 — Não Ter GC Logging em Produção

Sem GC log, você não tem dados para diagnosticar incidentes após o fato. O overhead é < 0,5% — não há justificativa para desabilitá-lo.

```bash
# Mínimo absoluto para qualquer JVM em produção:
-Xlog:gc*:file=gc.log:time,uptime,tags:filecount=5,filesize=20m
```

### Anti-pattern 2 — Analisar Apenas a Duração Média de Pausa

A média mascara eventos raros e graves. Uma Full GC de 2s ocorrendo uma vez por hora não aparece na média (que pode ser 15ms), mas viola qualquer SLO de latência quando ocorre. **Sempre analisar p99, p999, e max.**

### Anti-pattern 3 — Confundir `gc` com `gc*`

```bash
-Xlog:gc    → apenas linha resumo por GC — insuficiente para diagnóstico
-Xlog:gc*   → todas as subtags — necessário para análise de fases e heap regions
```

Em produção, sempre usar `gc*` — o overhead adicional é desprezível.

### Anti-pattern 4 — Ignorar o TTSP

A duração no log não inclui o Time-to-Safepoint. Em sistemas com loops JIT agressivos ou código JNI longo, o TTSP pode ser maior que a pausa do GC. **Sempre habilitar `-Xlog:safepoint` junto com o GC log.**

### Anti-pattern 5 — Aumentar Heap sem Diagnosticar a Causa

GC frequente com pausas curtas geralmente indica allocation pressure, não heap pequeno. Aumentar o heap sem investigar a causa raiz apenas adia o problema — e pode tornar as pausas piores quando o GC finalmente ocorre (heap maior → mais dados para escanear).

---

## 10. Checklist Operacional

### Configuração Mínima em Produção

- [ ] GC logging habilitado com `-Xlog:gc*:file=gc.log:time,uptime,tags:filecount=5,filesize=20m`.
- [ ] Safepoint logging habilitado com `-Xlog:safepoint:file=safepoint.log:time,uptime`.
- [ ] Logs de GC incluídos no pipeline de log aggregation (ELK, Loki, etc.).
- [ ] Rotação configurada para evitar preenchimento de disco (`filecount=5,filesize=20m` = máx 100 MB).

### Alertas de Produção

- [ ] Alerta: `grep -c "Pause Full" gc.log` > 0/hora.
- [ ] Alerta: GC overhead > 5% (calculado por job periódico).
- [ ] Alerta: pausa p99 > 80% do SLO de latência.
- [ ] Alerta: `Metaspace` no log indicando `Metadata GC Threshold` frequente (> 5/hora).

### Diagnóstico de Incidente com GC Log

- [ ] Correlacionar timestamp do alerta com GC log: `grep "timestamp_do_incidente" gc.log`.
- [ ] Verificar tipo de GC no horário do incidente: `Pause Young`, `Pause Full`, `Pause Remark`?
- [ ] Calcular headroom após GC: `heap_max - heap_after_gc`; < 20% indica heap insuficiente.
- [ ] Verificar TTSP via safepoint log no mesmo horário.
- [ ] Se `Pause Full`: verificar cause (`G1 Evacuation Failed`, `Ergonomics`, `GCLocker`, etc.).
- [ ] Se causa desconhecida: fazer JFR dump para correlacionar com eventos da aplicação.

### Após Tuning

- [ ] Gravar GC log por no mínimo 30 minutos com a mesma carga antes e depois da mudança.
- [ ] Comparar: frequência de GC, p99 de pausa, GC overhead, frequência de Full GC.
- [ ] Documentar a mudança e o resultado no runbook do serviço.

---

## 11. Deep Dive

### 11.1 Object Age Distribution (`gc+age`)

O G1 rastreia a distribuição de idades dos objetos nos Survivor spaces:

```bash
-Xlog:gc+age=trace:file=gc.log:time,uptime,tags

# Log adicional mostra:
# GC(42) Desired survivor size 5242880 bytes, new threshold 6 (max threshold 15)
# GC(42) - age   1: 3145728 bytes, 3145728 total   ← objetos que sobreviveram 1 GC
# GC(42) - age   2: 2097152 bytes, 5242880 total   ← sobreviveram 2 GCs
# GC(42) - age   3:  524288 bytes, 5767168 total   ← sobreviveram 3 GCs
# GC(42) - age   6:  131072 bytes, ...             ← new threshold = 6 (abaixo de max=15)
```

`new threshold` é o número de GCs que um objeto deve sobreviver para ser promovido. Se G1 reduz o threshold abaixo do `MaxTenuringThreshold` (15), significa que os Survivor Spaces estão muito cheios e ele está promovendo objetos prematuramente. Isso indica **promoção prematura** — objetos jovens são enviados ao Old Gen antes de morrer, poluindo o Old Gen.

### 11.2 Reference Processing no GC Log

O processamento de `SoftReference`, `WeakReference`, `PhantomReference` e `FinalReference` (objetos com `finalize()`) aparece como fases no log detalhado:

```bash
-Xlog:gc+ref=debug:file=gc.log:time,uptime,tags

# GC(42) SoftReference: 1234 -> 567 (666 cleared)     ← SoftRefs coletadas
# GC(42) WeakReference: 5678 -> 4321 (1357 cleared)   ← WeakRefs coletadas
# GC(42) FinalReference: 45 -> 45 (0 cleared)          ← objetos com finalize() pendentes
# GC(42) PhantomReference: 123 -> 0 (123 cleared)
```

`FinalReference` alto indica muitos objetos com `finalize()` — cada um requer dois ciclos de GC para ser coletado. Se houver `FinalReference` pendentes acumulando, o FinalizerThread não está conseguindo processar rápido o suficiente.

### 11.3 GCLocker: Diagnóstico Detalhado

Quando código JNI usa `GetPrimitiveArrayCritical`, o array está "preso" (pinned) e não pode ser movido:

```bash
-Xlog:gc+jni=debug:file=gc.log

# Log mostra:
# GC(45) Pause Young (GCLocker) ...
# [jni] GCLocker: Waiting for JNI critical section to complete
# [jni] GCLocker: Released JNI critical section, GC can proceed
```

Causa: bibliotecas de I/O nativas (ex: Java NIO direct buffers, BLAS/LAPACK wrappers) que mantêm seções críticas JNI longas. Solução: reduzir duração da seção crítica ou mover operações pesadas para fora do `GetPrimitiveArrayCritical`.

### 11.4 Humongous Objects: Diagnóstico e Impacto

Objetos > 50% do tamanho de região G1 são "humongous":

```bash
-Xlog:gc+heap=debug:file=gc.log

# GC(89) Pause Young (Concurrent Start) (G1 Humongous Allocation)
# GC(89) Humongous regions: 0->4    ← 4 regiões novas de humongous
```

`Concurrent Start` acionado por `G1 Humongous Allocation` significa que a alocação de um objeto humongous forçou o início do ciclo de marking (o objeto foi diretamente ao Old Gen e pode estar acelerando o enchimento).

Para identificar a fonte:
```bash
# JFR: ObjectAllocationOutsideTLAB com tamanho > G1HeapRegionSize/2
jfr print --events jdk.ObjectAllocationOutsideTLAB gc.jfr | \
    awk '$0 ~ /allocationSize/ {print}' | sort -n
```

### 11.5 Comparando Logs JDK 8 vs. JDK 9+

Se você herdar um sistema com JDK 8 e flags antigas:

```bash
# JDK 8 (formato legado):
# 2024-11-15T10:42:33.456+0000: 5.234: [GC (Allocation Failure) [PSYoungGen: 131072K->20480K(153088K)]
#  131072K->20480K(502784K), 0.0345231 secs] [Times: user=0.12 sys=0.01, real=0.03 secs]

# JDK 21 (unified logging):
# [5.234s][info][gc] GC(42) Pause Young (Normal) 234M->178M(512M) 12.345ms
```

A diferença crítica: o log JDK 8 inclui `user/sys/real` separados. `real` é a pausa STW. `user+sys` é o CPU total de GC (pode ser maior em GCs paralelos).

Para migrar scripts de análise de JDK 8 para JDK 9+: substituir parsing de `real=X secs` por parsing de `Xms$` no final da linha.

---

## 12. Exercícios

### Básico

**B1:** Habilite GC logging no `GCPressureDemo` com `-Xlog:gc:stdout:uptime` (uma linha por GC, sem arquivo). Execute por 30 segundos. Conte quantos eventos `Pause Young` vs. `Pause Full` você vê. O que explica a proporção?

**B2:** Execute o mesmo demo com `-Xlog:gc*:stdout:uptime` (todas as subtags). Identifique a linha `Evacuate Collection Set` e compare sua duração com o total da pausa `Pause Young`. Qual é a proporção?

**B3:** A partir de um GC log com linhas no formato `XM->YM(ZM) Tms`, escreva um comando `awk` de uma linha que calcula o headroom percentual `(Z-Y)/Z * 100` para cada GC Minor. Que padrão você observa ao longo do tempo?

### Intermediário

**I1:** Configure `-Xlog:gc*:file=gc.log` e `-Xlog:safepoint:file=safepoint.log` simultaneamente. Correlacione o timestamp de cada `Pause Young` no GC log com o TTSP (Reaching safepoint) no safepoint log. Qual é o TTSP mediano? Há outliers (TTSP > 5ms)?

**I2:** Execute o `GCPressureDemo` com heap de 128 MB e observe quando o G1 emite `Pause Young (Concurrent Start)`. Reduza para 64 MB e observe se a frequência de `Concurrent Start` muda. Explique o mecanismo pelo qual o heap menor causa mais `Concurrent Start` events.

**I3:** Use GCEasy (https://gceasy.io) ou GCViewer para analisar um GC log gerado com 5 minutos de execução. Extraia: (a) throughput de GC, (b) tamanho médio do Young Gen implícito (baseado em `Eden regions` no log), (c) se há evidência de promoção prematura (`new threshold` < `MaxTenuringThreshold`).

### Avançado

**A1:** Implemente um parser de GC log em Java ou Python que:
1. Lê um arquivo de GC log gerado com `-Xlog:gc*`
2. Extrai todas as pausas STW e seus timestamps
3. Calcula p50, p95, p99, p999, max
4. Detecta `Pause Full` e reporta causas distintas
5. Exporta um CSV com colunas: `gcid, type, heap_before_mb, heap_after_mb, heap_max_mb, duration_ms`

Teste com o log gerado pelo `GCPressureDemo`.

**A2:** Configure um serviço Spring Boot com `-Xlog:gc+age=trace` e execute um load test com k6 ou Gatling por 10 minutos. Analise a distribuição de idades no Survivor space: o `new threshold` permanece estável em 15 (saudável) ou cai para valores baixos (promoção prematura)? Se cair, o que mudaria no heap sizing para resolver?

**A3:** Escreva um script shell que monitora um GC log em tempo real (`tail -f`) e envia uma notificação (print para stderr) quando: (a) ocorre um `Pause Full`, (b) ocorre mais de 1 `Pause Young` em menos de 500ms (indica alta frequência), (c) a duração de qualquer pausa excede um threshold configurável. Teste com o `GCPressureDemo`.

---

## 13. Resumo Executivo

- O GC log é o instrumento de diagnóstico primário da JVM: overhead < 0,5%, persistente, e produzido sem necessidade de agentes externos — deve estar habilitado em todo ambiente de produção.
- O Unified Logging (JDK 9+) usa o formato `[timestamp][uptime][level][tag] descrição` com GCId para correlacionar múltiplas linhas do mesmo ciclo de GC.
- `-Xlog:gc*` captura todas as subtags necessárias para diagnóstico; `-Xlog:gc` captura apenas uma linha por coleta — insuficiente para análise de fases.
- A duração reportada no GC log é o tempo **dentro** do safe point; o Time-to-Safepoint (TTSP) — o tempo para trazer threads ao safe point — não está incluído e deve ser monitorado separadamente via `-Xlog:safepoint`.
- Eventos críticos para monitorar: `Pause Full` (deve ser 0/hora em produção saudável), `G1 Evacuation Failed` (Old Gen saturado), e `Humongous Allocation` (fragmentação de regiões).
- O headroom após GC (`heap_max - heap_after_gc`) deve ser > 30% — abaixo de 20% indica heap subdimensionado; acima de 70% consistentemente indica superdimensionamento.
- GC frequente com pausas curtas (< 30ms) raramente é resolvido aumentando o heap — geralmente é allocation pressure, diagnosticado com JFR `ObjectAllocationInNewTLAB`.
- JFR complementa o GC log: o log dá as pausas e fases; JFR dá a fonte de alocação no código da aplicação — use ambos em conjunto para root cause analysis.
- GCEasy e GCViewer são ferramentas que automatizam a análise de logs e são indispensáveis para diagnóstico rápido.
- A distribuição de idades nos Survivor spaces (`-Xlog:gc+age=trace`) revela promoção prematura: se o G1 reduz o `tenuring threshold` abaixo de 15, os Survivor Spaces estão cheios e objetos são promovidos para Old Gen antes de morrer.

---

## 14. Próximo Módulo

**[Módulo 1.4.1 — Como o JIT Funciona: Interpreter → C1 → C2]**

### O que você aprenderá

- Como a JVM compila bytecode em código nativo em tempo de execução: o pipeline Interpreter → C1 (client compiler) → C2 (server compiler).
- Os thresholds de compilação: por que o JIT espera por evidência antes de compilar (profiling guiado por execução).
- O que é inlining de métodos e por que é a otimização JIT mais impactante.
- Como o JIT coleta profile de tipos para otimizações especulativas — e o que acontece quando a suposição falha (deoptimização).
- Como observar compilações JIT em andamento com `-XX:+PrintCompilation` e JFR.

### Evolução de Conhecimento

Nos módulos 1.3.x você aprendeu como o GC afeta a latência da aplicação pela perspectiva da memória (pausas STW, alocação, heap). No 1.4.1, o foco muda para **throughput de CPU**: como o JIT transforma o bytecode Java em código nativo otimizado, e como esse processo afeta o warmup e a performance em regime estacionário.

| Conceito de 1.3.2 | Como evolui em 1.4.1 |
|---|---|
| GC como fonte de latência variável | JIT como fonte de throughput variável durante warmup |
| Safe points para o GC | Safe points para deoptimização JIT (mesmo mecanismo, outra função) |
| Overhead do write barrier no código | Write barrier é gerado pelo JIT — qualidade do JIT importa |
| GC overhead de ~5–10% de CPU | JIT background compilation também usa CPU (perfil similar) |
| Allocation pressure → GC frequente | Allocation pressure → JIT escalar allocation via escape analysis |

---

*Referências: JEP 158 (Unified Logging), JEP 439 (Generational ZGC), Oracle GC Tuning Guide JDK 21, GCEasy.io documentation, OpenJDK source — `gcLogPrecious.cpp`, `safepoint.cpp`.*
