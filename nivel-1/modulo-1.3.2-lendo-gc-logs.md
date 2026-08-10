# Módulo 1.3.2 — Lendo GC Logs: Unified Logging e Interpretação de Pausas

> **Pré-requisitos:** [Módulo 1.3.1 — GC Foundations]
> **Tempo estimado:** 2–3 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de autenticação disparava o alerta de p99 algumas vezes por dia, sempre por poucos segundos. A equipe investigou por semanas: profiler de CPU não mostrava nada, o banco estava saudável, não havia contenção de lock. O incidente era arquivado como "instabilidade da infraestrutura" e reaberto na semana seguinte.

O GC log não estava habilitado. Quando finalmente foi ligado, o diagnóstico levou **quinze minutos**: pausas de vários segundos, com uma causa nomeada no próprio log, em intervalos regulares.

O ponto não é que a equipe era incompetente. É que **eles estavam procurando com as ferramentas erradas por um evento que não deixa rastro nelas**. Durante uma pausa stop-the-world, não há CPU de aplicação sendo consumida, não há thread bloqueada em lock, não há query lenta. Um profiler de CPU vê um buraco; o GC log vê uma linha com tipo, causa, duração e o estado do heap antes e depois.

### Por que isso importa

**Tabela 1.3.2-1 — O que se perde sem o log**

| Sem GC log | Consequência |
|---|---|
| Incidente encerrado | Nenhuma evidência post-mortem: impossível saber se o pico foi GC, lock ou I/O |
| Tuning aplicado | Nenhuma forma de comparar antes e depois — "melhorou" vira opinião (Módulo 1.1.1) |
| Regressão introduzida | Uma mudança de código que dobra a alocação passa sem detecção até o incidente |
| Capacidade planejada | Sem headroom após coleta, o dimensionamento de heap é adivinhação |

O custo de habilitá-lo é de fração de por cento e não exige agente externo. É o melhor retorno por unidade de esforço em toda a observabilidade da JVM — e mesmo assim é rotineiramente deixado de fora.

### Sintomas de que falta o log

- Incidentes de latência recorrentes classificados como "sem causa identificada".
- Discussões de tuning de GC baseadas em opinião, porque não há dado que as resolva.
- Alertas de p99 sem correlação com qualquer métrica de aplicação.
- Ninguém sabe responder "quantos Full GCs aconteceram ontem".

---

## 2. Fundamentos Conceituais

### Anatomia de uma linha

O unified logging (JDK 9+) tem formato fixo: uma sequência de decoradores entre colchetes, seguida da mensagem.

**Figura 1.3.2-1 — Campos de uma linha de GC log**

```
[2026-07-20T10:42:33.456+0000][5.234s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 234M->178M(512M) 12.345ms
 │                             │       │     │    │      │                    │                     │               │
 │                             │       │     │    │      │                    │                     │               └ duração da pausa
 │                             │       │     │    │      │                    │                     └ heap antes→depois(máximo)
 │                             │       │     │    │      │                    └ CAUSA — o campo mais informativo
 │                             │       │     │    │      └ tipo da coleta
 │                             │       │     │    └ GCId: correlaciona todas as linhas deste ciclo
 │                             │       │     └ tag
 │                             │       └ nível
 │                             └ uptime da JVM
 └ timestamp wall-clock
```

> **Insight:** de todos os campos, o mais subutilizado é a **causa** entre parênteses. Ela é a diferença entre "houve uma pausa longa" e um diagnóstico: `G1 Evacuation Failure` aponta para old gen saturado, `Metadata GC Threshold` para Metaspace (Módulo 1.2.2), `GCLocker Initiated GC` para código nativo, `System.gc()` para alguém chamando explicitamente — e `Allocation Failure` é rotina. Quatro investigações completamente diferentes, decididas por uma palavra.

### Decoradores e por que usar os dois relógios

```
time      timestamp wall-clock (ISO-8601) — correlaciona com incidentes e dashboards
uptime    tempo desde o start da JVM     — revela padrões dependentes do tempo de execução
level     info, debug, trace
tags      origem da linha
```

Use `time` **e** `uptime` juntos. O primeiro liga o log ao mundo externo; o segundo revela degradação progressiva e o efeito de restart — exatamente o fenômeno que enganou a investigação do Módulo 1.1.1.

### Hierarquia de tags

```
gc            eventos de alto nível: uma linha por coleta
gc+heap       ocupação por região/geração, antes e depois
gc+phases     fases internas da pausa
gc+age        distribuição de idades nos survivors (promoção prematura)
gc+ref        processamento de Soft/Weak/Phantom/FinalReference
gc+marking    fases da marcação concorrente
gc+task       threads de GC
```

`-Xlog:gc` captura apenas o topo; `-Xlog:gc*` captura o topo e todas as subtags.

### Eventos que você precisa reconhecer

**Tabela 1.3.2-2 — Vocabulário do log**

| No log | Significado | Gravidade |
|---|---|---|
| `Pause Young (Normal)` | Coleta da young | Rotina |
| `Pause Young (Concurrent Start)` | Início do ciclo de marcação do G1 | Rotina — observe a causa |
| `Pause Young (Mixed)` | G1 coletando young + regiões old | Saudável: é o que evita Full GC |
| `Pause Remark` / `Pause Cleanup` | Fases STW curtas da marcação | Rotina |
| `Pause Full` | Coleta completa parando o mundo | **Grave** |
| `G1 Evacuation Failure` | Não havia regiões livres para evacuar | **Crítico** — old gen saturado |
| `To-space Exhausted` | Espaço de destino esgotado na evacuação | Pressão de promoção |
| `G1 Humongous Allocation` | Objeto grande demais para o caminho normal | Atenção — contiguidade |
| `Metadata GC Threshold` | Pressão no Metaspace disparou GC do heap | Suspeite de ClassLoader leak |
| `GCLocker Initiated GC` | GC adiado por seção crítica nativa | Investigue JNI/FFM |
| `System.gc()` | Chamada explícita no código ou em biblioteca | Quase sempre um erro |

---

## 3. Base Teórica

### Configurando o log

```bash
# Produção — o mínimo que toda JVM deveria ter
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m

# Somado a isto, para não ficar cego quanto ao TTSP (Seção 4)
-Xlog:safepoint:file=safepoint.log:time,uptime
```

A rotação (`filecount`, `filesize`) não é opcional: sem ela, o arquivo cresce sem limite e o log de GC vira a causa de um incidente de disco. Cinco arquivos de 20 MB dão um teto de 100 MB e cobrem horas de operação.

> **Armadilha:** as flags anteriores ao JDK 9 são uma cilada de duas faces. `-XX:+PrintGC`, `-XX:+PrintGCDetails` e `-Xloggc:` sobrevivem como **aliases deprecados** e continuam funcionando. Mas `-XX:+PrintGCDateStamps`, `-XX:+PrintGCTimeStamps`, `-XX:+PrintTenuringDistribution` e `-XX:+PrintGCCause` foram **removidas** — e uma flag removida faz a JVM **recusar a linha de comando e não subir**. Um script de startup herdado que mistura as duas famílias funciona até você atualizar o JDK, e então o serviço simplesmente não inicia. Migre tudo para `-Xlog`.

### O log de cada coletor

**G1 — o formato que você mais vai ler**

```
[5.234s][info][gc         ] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 234M->178M(512M) 12.345ms
[5.234s][info][gc,phases  ] GC(42)   Pre Evacuate Collection Set: 0.1ms
[5.234s][info][gc,phases  ] GC(42)   Merge Heap Roots: 0.2ms
[5.234s][info][gc,phases  ] GC(42)   Evacuate Collection Set: 9.8ms     ← domina (Módulo 1.3.1)
[5.234s][info][gc,phases  ] GC(42)   Post Evacuate Collection Set: 1.9ms
[5.234s][info][gc,heap    ] GC(42)   Eden regions: 45->0(46)
[5.234s][info][gc,heap    ] GC(42)   Survivor regions: 4->5(6)
[5.234s][info][gc,heap    ] GC(42)   Old regions: 78->78
[5.234s][info][gc,heap    ] GC(42)   Humongous regions: 0->0
```

As linhas de `gc,heap` são o que transforma o log em diagnóstico. `Survivor regions: 4->5(6)` diz que os survivors estão a cinco de seis — perto do teto, sinal de promoção prematura iminente (Seção 11).

**ZGC — atenção, o formato mudou**

> **Específico de versão (JDK 24+):** no baseline, o ZGC é **generacional** e o log **não** tem mais a forma de um único `Garbage Collection` com `Pause Mark Start` / `Pause Mark End`. Ele distingue `Minor Collection` de `Major Collection`, e prefixa as fases com **`y:`** (young) e **`o:`** (old). Material que mostra o formato antigo descreve o coletor não-generacional, removido pela JEP 490.

```
[5.123s][info][gc         ] GC(12) Minor Collection (Allocation Rate)
[5.123s][info][gc,phases  ] GC(12) y: Pause Mark Start 0.0xx ms       ← pausas sub-milissegundo
[5.180s][info][gc,phases  ] GC(12) y: Concurrent Mark ...             ← a aplicação roda aqui
[5.181s][info][gc,phases  ] GC(12) y: Pause Mark End 0.0xx ms
[5.190s][info][gc,phases  ] GC(12) y: Concurrent Relocate ...
[5.191s][info][gc         ] GC(12) Minor Collection (Allocation Rate) 234M(46%)->156M(31%) 0.0xx s
```

Uma `Major Collection` traz as fases `y:` seguidas das `o:`, no mesmo `GCId`. **Gere o seu**: o laboratório do Módulo 1.3.1 já produziu um log de ZGC, e compará-lo com o esquema acima é mais instrutivo do que confiar em qualquer transcrição.

**Parallel — o outro extremo**

```
[2.123s][info][gc] GC(5)  Pause Young (Allocation Failure) 128M->45M(512M) 35.234ms
[120.4s][info][gc] GC(28) Pause Full (Ergonomics) 450M->230M(512M) 1234.567ms
```

Poucas linhas, pausas maiores, e um `Pause Full` que é parte normal do funcionamento — não uma anomalia como no G1.

---

## 4. Funcionamento na JVM

### A arquitetura do unified logging

```
código do HotSpot:  log_info(gc)("GC(%d) Pause Young...", id)
     │
     ▼
  conjunto de tags {gc} + nível info
     │
     ▼
  seleção de saída: bate com alguma configuração -Xlog ativa?
     │
     ▼
  escrita no arquivo ou no console
```

> **Armadilha:** essa última escrita é **síncrona por default**. A thread que emite a mensagem — inclusive uma thread de GC, dentro do safepoint — espera a escrita completar. Em disco lento, sistema de arquivos em rede, ou container com I/O throttled, isso **soma latência à pausa** que você está justamente tentando medir. É um caso raro em que o instrumento distorce a medição de forma material.

> **Específico de versão (JDK 17+):** existe modo assíncrono opt-in, `-Xlog:async`, que enfileira as mensagens e as escreve em uma thread dedicada, com buffer dimensionado por `-XX:AsyncLogBufferSize`. Ele foi contribuído ao OpenJDK justamente a partir de um caso de produção em que a escrita síncrona do log inflava a cauda de pausas de GC. O trade-off é explícito: o buffer é **limitado**, e em saturação as mensagens são **descartadas** — você troca latência garantida por completude do log. Para serviços com SLO de cauda apertado, é a troca certa; declare-a conscientemente.

```bash
-Xlog:async -XX:AsyncLogBufferSize=2m \
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```

### GCId: costurando as linhas

Cada ciclo recebe um identificador crescente, e **todas** as linhas daquele ciclo o carregam:

```
GC(42) Pause Young (Normal) ... 12.345ms      ← o evento
GC(42)   Evacuate Collection Set: 9.8ms       ← fase do mesmo ciclo
GC(42)   Eden regions: 45->0(46)              ← heap do mesmo ciclo
GC(43) Pause Young (Normal) ... 10.123ms      ← próximo ciclo
```

É o que permite reconstruir um ciclo em um log de alta frequência, onde as linhas de vários subsistemas se intercalam. O mesmo identificador aparece em JFR, como `gcId` — e é a chave para juntar as duas fontes.

### A pausa reportada não é a pausa sentida

```
t=0      a JVM pede o safepoint
t=2ms    a última thread chega                 ← Time-To-SafePoint
t=2ms    o GC começa
t=14ms   o GC termina, as threads retomam

O log reporta:            12ms
A aplicação sentiu:       14ms
```

```bash
-Xlog:safepoint:file=safepoint.log:time,uptime

# Safepoint "G1CollectForAllocation",
#   Reaching safepoint: 2.345ms,    ← TTSP: NÃO entra na pausa do gc log
#   At safepoint: 12.345ms          ← isto é o que o gc log mostra
```

> **Insight:** se o GC log mostra pausas de 12 ms e os clientes relatam 200 ms, você **não** tem um problema de GC — tem um problema de TTSP, e tunar o coletor não vai resolver. Habilitar `-Xlog:safepoint` junto do GC log custa quase nada e é o que permite distinguir os dois casos em segundos. As causas reais de TTSP alto no baseline estão na Seção 8.

### GC log e JFR: o que cada um responde

**Tabela 1.3.2-3 — Complementaridade**

| Aspecto | GC log | JFR |
|---|---|---|
| Formato | Texto, legível sem ferramenta | Binário, exige `jfr`/JMC |
| Persistência | Arquivo em disco, sobrevive ao processo | Gravação com duração ou buffer definidos |
| Custo | Fração de por cento | ~1–2% conforme o perfil |
| Granularidade | Ciclo e fase | Evento, com stack trace |
| Responde | **Quando** e **quanto** | **Quem** — qual código alocou |

A divisão de trabalho é clara: o log diz que houve uma pausa de 800 ms às 14:32 por `Evacuation Failure`; o JFR diz qual caminho de código estava alocando o que encheu o old gen. Use o log continuamente e o JFR sob demanda.

### Sintaxe do `-Xlog`

```
-Xlog:<seletor>:<saída>:<decoradores>:<opções de saída>

Seletores:
  gc          apenas a tag gc
  gc*         gc e todas as subtags
  gc+phases   apenas gc+phases
  gc+heap=debug   uma subtag em nível debug

Níveis: error, warning, info (default), debug, trace
```

```bash
-Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m   # produção
-Xlog:gc*=debug:file=gc-debug.log:time,uptime,level,tags     # diagnóstico
-Xlog:gc::uptime                                             # console, desenvolvimento
```

---

## 5. Ferramentas e Instrumentação

### Análise em linha de comando

Os scripts abaixo usam **apenas awk POSIX** — funcionam em Linux, macOS e BSD sem instalar nada.

**Listing 1.3.2-1 — Distribuição de pausas**

```bash
awk '/Pause/ && match($0, /[0-9]+\.[0-9]+ms/) {
       print substr($0, RSTART, RLENGTH - 2) }' gc.log \
| sort -n \
| awk '{ v[n++] = $1; total += $1 }
       END {
         if (n == 0) { print "nenhuma pausa encontrada"; exit 1 }
         printf "pausas=%d  p50=%.2fms  p99=%.2fms  max=%.2fms  total=%.1fms\n",
                n, v[int(n * 0.50)], v[int(n * 0.99)], v[n-1], total
       }'
```

> **Armadilha:** a forma `match($0, /regex/, array)` — de **três** argumentos — aparece na maioria dos exemplos que circulam e é **extensão do GNU awk**. No awk padrão do macOS e do BSD ela não popula nada, o script imprime zero, e você conclui que o sistema está saudável. Os scripts deste módulo usam `RSTART` e `RLENGTH`, que são POSIX. Se for usar um script de terceiros, teste-o contra um log que você sabe que tem pausas.

**Listing 1.3.2-2 — Contagem por tipo e por causa**

```bash
# Tipos de pausa
awk '/Pause/ { for (i = 1; i <= NF; i++)
                 if ($i == "Pause") { print $i, $(i+1); break } }' gc.log \
  | sort | uniq -c | sort -rn

# Causas (o campo entre parênteses)
grep -oE '\([A-Za-z0-9 ]+\)' gc.log | sort | uniq -c | sort -rn | head
```

**Listing 1.3.2-3 — Headroom após cada coleta**

```bash
awk 'match($0, /[0-9]+M->[0-9]+M\([0-9]+M\)/) {
       s = substr($0, RSTART, RLENGTH)
       sub(/M->.*/, "", s);  antes = s + 0
       t = substr($0, RSTART, RLENGTH)
       sub(/.*->/, "", t); sub(/M\(.*/, "", t);  depois = t + 0
       u = substr($0, RSTART, RLENGTH)
       sub(/.*\(/, "", u); sub(/M\)/, "", u);    maximo = u + 0
       if (maximo > 0)
         printf "depois=%dM  headroom=%dM (%.0f%%)\n",
                depois, maximo - depois, (maximo - depois) * 100 / maximo
     }' gc.log
```

### Ferramentas de análise visual

Existem analisadores que transformam um GC log em gráficos e diagnósticos automáticos — locais (GCViewer) e como serviço web (GCEasy).

> **Armadilha:** um GC log de produção **não é um arquivo neutro**. Ele revela tamanho de heap, padrão de carga ao longo do dia, horários de pico, frequência de deploy e, indiretamente, capacidade instalada. Enviar isso para um serviço web de terceiros é uma decisão de segurança que precisa ser tomada conscientemente, não por conveniência de análise. **Prefira ferramentas locais por default**; se for usar serviço externo, confirme a política da sua organização e considere anonimizar timestamps antes.

### JFR para a fonte da alocação

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/gc.jfr

jfr print --events jdk.GarbageCollection /tmp/gc.jfr       # ciclo, causa, duração
jfr print --events jdk.GCPhasePause /tmp/gc.jfr            # fases
jfr print --events jdk.ObjectAllocationSample /tmp/gc.jfr  # QUEM alocou
```

> **Específico de versão (JDK 16+):** para descobrir os maiores alocadores, use **`jdk.ObjectAllocationSample`**, que é habilitado por default e usa throttling. Os eventos `jdk.ObjectAllocationInNewTLAB` e `jdk.ObjectAllocationOutsideTLAB` ainda existem, mas estão **desabilitados por default** desde o JDK 16 (JDK-8257602): pedi-los em uma gravação `profile` devolve vazio, o que é facilmente confundido com "não há alocação relevante".

---

## 6. Metodologia Prática

### Lendo o sizing do heap no log

```
234M->178M(512M) 12.345ms
 │     │    │
 │     │    └ heap máximo
 │     └ usado DEPOIS da coleta   ← o número que importa
 └ usado antes

Recuperado:  234 − 178 = 56 MB
Headroom:    512 − 178 = 334 MB  (65%)
```

O número decisivo é o **usado depois**, não o antes: ele é o piso do heap, e sua tendência ao longo do tempo distingue carga normal de vazamento.

**Tabela 1.3.2-4 — Heurística de headroom** (regra operacional, não medição)

| Headroom após coleta | Leitura |
|---|---|
| Abaixo de ~20% | Heap apertado; coletas frequentes e risco de evacuation failure |
| Entre ~30% e ~60% | Faixa confortável |
| Acima de ~70% de forma sustentada | Provável superdimensionamento — memória parada |

> **Insight:** a tendência do piso vale mais que qualquer valor isolado. Se o "usado depois" sobe consistentemente a cada ciclo completo de coleta, você tem retenção crescente — e nenhum ajuste de flag resolve isso. É o mesmo raciocínio do ClassLoader leak do Módulo 1.2.2, aplicado ao heap.

### Aumentar heap ou consertar código?

```
Coletas frequentes, pausas curtas, headroom baixo
  → pressão de alocação. Descubra QUEM aloca (jdk.ObjectAllocationSample)
     ANTES de aumentar o heap.

Coletas raras, pausas longas, headroom alto após Full GC
  → retenção. Heap dump; aumentar Xmx apenas adia.

Coletas frequentes E pausas longas
  → heap genuinamente pequeno para a carga. Aqui, aumentar faz sentido.
```

### Correlacionando com a latência da aplicação

```bash
# Todas as pausas acima de 100 ms, com o horário wall-clock
awk '/Pause/ && match($0, /[0-9]+\.[0-9]+ms/) {
       d = substr($0, RSTART, RLENGTH - 2) + 0
       if (d > 100) print $0
     }' gc.log
```

O decorador `time` é o que permite cruzar essa saída com o log de acesso da aplicação e com o dashboard de latência. Se os picos de p99 coincidem com essas linhas, o diagnóstico está fechado; se **não** coincidem, você acabou de eliminar o GC como hipótese — o que é igualmente valioso e leva o mesmo tempo.

### Um procedimento de triagem

```
Alerta de latência
│
├── 1. Houve pausa longa no horário?  (script acima, filtrando por duração)
│      não → o GC não é a causa. Investigue em outro lugar.
│      sim → siga.
│
├── 2. Qual a CAUSA entre parênteses?
│      Evacuation Failure   → old gen saturado
│      Metadata GC Threshold→ Metaspace (Módulo 1.2.2)
│      GCLocker             → código nativo
│      System.gc()          → chamada explícita; procure no código e nas libs
│
├── 3. A pausa do log explica a latência observada?
│      não → verifique o TTSP no safepoint log
│
└── 4. Precisa saber QUEM alocou? → JFR, jdk.ObjectAllocationSample
```

---

## 7. Hands-on / Laboratório

### Objetivo

Ler de verdade os logs que você mesmo gerou: classificar eventos, extrair a distribuição de pausas, comparar coletores e identificar promoção prematura.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
CPU:      mínimo 4 núcleos
RAM:      mínimo 2 GB disponíveis
Shell:    qualquer POSIX (os scripts não exigem GNU awk)
Tempo:    ~10 min de execução + 60 min de análise
```

### Insumo: os logs do Módulo 1.3.1

O laboratório do Módulo 1.3.1 já produziu `/tmp/gc-g1.log`, `/tmp/gc-zgc.log` e `/tmp/gc-par.log` com a mesma carga. **Use-os.** Se ainda não os tiver, regenere-os agora — e acrescente `gc+age` e o log de safepoint, que este módulo vai precisar:

```bash
cd lab-1.1.1

java -Xms256m -Xmx512m \
     -Xlog:gc*,gc+age=trace:file=/tmp/gc-g1.log:time,uptime,level,tags \
     -Xlog:safepoint:file=/tmp/safepoint-g1.log:time,uptime \
     -cp target/benchmarks.jar lab.GCPressureDemo

java -Xms256m -Xmx512m -XX:+UseZGC \
     -Xlog:gc*:file=/tmp/gc-zgc.log:time,uptime,level,tags \
     -cp target/benchmarks.jar lab.GCPressureDemo

java -Xms256m -Xmx512m -XX:+UseParallelGC \
     -Xlog:gc*:file=/tmp/gc-par.log:time,uptime,level,tags \
     -cp target/benchmarks.jar lab.GCPressureDemo
```

O demo tem duração própria de dois minutos e encerra sozinho — não é preciso `kill`.

### Tarefa 1 — Classificar os eventos

```bash
for f in /tmp/gc-g1.log /tmp/gc-zgc.log /tmp/gc-par.log; do
  echo "=== $f ==="
  grep -oE '\([A-Za-z0-9 ]+\)' "$f" | sort | uniq -c | sort -rn | head -6
done
```

Quantos tipos de causa aparecem em cada coletor? Por que o Parallel tem um vocabulário menor?

### Tarefa 2 — Distribuição de pausas

Aplique o Listing 1.3.2-1 aos três logs e monte a tabela:

| Coletor | pausas | p50 | p99 | max | total |
|---|---|---|---|---|---|
| G1 | | | | | |
| ZGC | | | | | |
| Parallel | | | | | |

A pergunta que interessa não é qual tem a menor `max`, e sim: **o coletor com a menor `max` teve também o menor `total`?**

### Tarefa 3 — Promoção prematura

```bash
grep "new threshold" /tmp/gc-g1.log | head -20
```

O `new threshold` que o G1 escolhe reflete quanto cabe nos survivors. Se ele estiver consistentemente abaixo do `max threshold`, os survivors estão saturados e objetos estão sendo promovidos antes de morrer (Seção 11).

### Tarefa 4 — TTSP

```bash
awk 'match($0, /Reaching safepoint: [0-9]+\.[0-9]+/) {
       s = substr($0, RSTART, RLENGTH); sub(/.*: /, "", s)
       print s + 0 }' /tmp/safepoint-g1.log \
| sort -n | awk '{ v[n++] = $1 }
                 END { if (n) printf "TTSP  n=%d  p50=%.3fms  max=%.3fms\n",
                                     n, v[int(n*0.5)], v[n-1] }'
```

Compare o TTSP máximo com a maior pausa de GC. Qual dos dois domina a latência que a aplicação sentiu?

### Critério de sucesso

- Você classifica ao menos três causas distintas e explica o que cada uma significa.
- Você produz a tabela da Tarefa 2 e responde à pergunta sobre `max` versus `total`.
- Você determina, com o log de safepoint na mão, se o TTSP é relevante neste workload.
- Você identifica se houve promoção prematura e justifica com o `new threshold`.

> **Medido:** os números da tabela são os que **você** vai obter — não medições pré-colhidas. O resultado esperado é de forma, não de valor: o ZGC deve ter a menor `max` por uma margem grande, e o Parallel provavelmente terá o maior `total` concentrado em poucas pausas longas. Se o seu resultado contradisser isso, investigue: a explicação vai ensinar mais que a confirmação.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### O log que não estava ligado

*Serviço de autenticação, alertas de p99 recorrentes sem causa identificada.*

Semanas de investigação sem resultado. Ao habilitar `-Xlog:gc*`, o padrão apareceu na primeira leitura: pausas `Pause Full` de vários segundos, em intervalos regulares, com causa nomeada no próprio log e correlacionadas ao ciclo de expiração de um cache.

**Lição metodológica.** O custo de habilitar o log é de fração de por cento; o custo de não tê-lo foram semanas de engenharia e vários incidentes fechados sem causa. GC logging não é ferramenta de incidente — é configuração de baseline, ligada antes de precisar.

### A pausa que o log não mostrava

*Serviço de pagamentos em container, heap de 512 MB, G1.*

O GC log mostrava pausas de young de poucos milissegundos — perfeitamente normais para o heap. O monitoramento de latência mostrava picos de centenas de milissegundos **coincidindo com os eventos de GC**. Contradição aparente.

```bash
# Reaching safepoint muito acima de At safepoint
grep "Reaching safepoint" safepoint.log | sort -t: -k2 -rn | head
```

O TTSP dominava. A pausa de GC era curta; o que demorava era **trazer todas as threads ao safepoint**.

> **Específico de versão (JDK 10+):** a explicação clássica para TTSP alto — um loop contado sem safepoint poll — deixou de ser a hipótese principal. O **loop strip mining** (JDK-8186027) tornou `UseCountedLoopSafepoints` default `true` com G1, ZGC e Shenandoah, envolvendo loops contados em um loop externo que atinge um safepoint a cada `LoopStripMiningIter` iterações (default 1000). Recomendar "ligue `-XX:+UseCountedLoopSafepoints`" no baseline é recomendar ligar algo que já está ligado.

As causas que **de fato** produzem TTSP alto hoje:

- **Starvation de CPU no container.** Uma thread só chega ao safepoint se for escalonada. Sob CFS quota apertada, ela pode ficar throttled esperando quantum — e o TTSP passa a medir escalonamento, não código. Esta foi a causa neste caso.
- **Seção crítica nativa longa** (`GetPrimitiveArrayCritical`, downcalls FFM demorados): a thread está fora do controle da JVM.
- **Page fault ou swap:** a thread precisa de memória que não está residente para prosseguir até o poll.
- **Loops com trip count `long`** e operações intrínsecas longas, como cópia de arrays muito grandes, que não têm poll interno.

**Correção:** ajustar o limite de CPU do container para eliminar o throttling. A pausa de GC nunca foi o problema, e qualquer tuning de coletor teria sido tempo perdido.

### Overhead alto sem nenhum Full GC

*API de busca, heap de 4 GB, G1.*

Nenhum `Pause Full`, nenhum `Evacuation Failure` — e mesmo assim uma fração significativa do tempo era gasta em GC, distribuída em coletas de young muito frequentes. O time descartou como "comportamento normal".

A distinção que faltava é a do Módulo 1.3.1: **overhead alto com pausas curtas é problema de frequência, não de duração**. Nenhum alerta baseado em duração dispararia, e ainda assim a aplicação estava parada uma fração relevante do tempo.

O JFR, com `jdk.ObjectAllocationSample`, apontou o caminho de código responsável pela maior parte das alocações: desserialização completa de payloads que só precisavam ser parcialmente lidos.

**Correção:** processamento em streaming, eliminando a materialização do payload inteiro. **Validação:** o mesmo script de overhead, antes e depois, sob a mesma carga — que é a única forma de afirmar que funcionou (Módulo 1.1.1).

---

## 9. Anti-patterns

### Anti-pattern 1 — Não ter GC log em produção

Custa fração de por cento e é a diferença entre diagnóstico e adivinhação. Não há justificativa técnica para desligá-lo — e ligá-lo durante o incidente não recupera o que já passou.

### Anti-pattern 2 — Log sem rotação

`-Xlog:gc*:file=gc.log` sem `filecount`/`filesize` cresce sem limite. O log de diagnóstico vira o incidente.

### Anti-pattern 3 — Olhar a média de pausa

Pausas de GC são o exemplo canônico de cauda pesada do Módulo 1.1.2: a média é dominada pelas coletas rotineiras e esconde exatamente o evento raro que quebra o SLO. Meça p99 e máximo.

### Anti-pattern 4 — Confiar em script com `match()` de três argumentos

É extensão GNU. Fora do Linux, ele não falha: ele imprime **zero**, o que é pior. Teste todo script de análise contra um log em que você sabe que há pausas.

### Anti-pattern 5 — Ignorar o TTSP

O GC log não o inclui. Sem `-Xlog:safepoint`, uma classe inteira de problema de latência fica invisível — e você vai tunar o coletor para consertar algo que não é o coletor.

### Anti-pattern 6 — Enviar log de produção para serviço externo sem avaliar

Um GC log expõe padrão de carga, capacidade e rotina de deploy. A conveniência da análise automática não dispensa a decisão consciente sobre o dado que sai da organização.

### Anti-pattern 7 — Aumentar o heap como primeira resposta

Coletas frequentes com pausas curtas quase sempre são pressão de alocação. Aumentar o heap adia o sintoma e **alonga** a pausa quando ela finalmente vier. Descubra quem aloca primeiro.

---

## 10. Checklist Operacional

### Configuração de baseline

- [ ] `-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m`
- [ ] `-Xlog:safepoint:file=safepoint.log:time,uptime` habilitado junto
- [ ] Decoradores `time` **e** `uptime` presentes
- [ ] Rotação configurada com teto de disco conhecido
- [ ] Nenhuma flag de logging anterior ao JDK 9 sobrevivendo no script de startup
- [ ] `-Xlog:async` avaliado se o SLO de cauda for apertado, com o descarte em saturação aceito conscientemente
- [ ] Logs incluídos na agregação, com retenção suficiente para investigar incidentes de dias atrás

### Alertas

- [ ] Qualquer `Pause Full` em produção
- [ ] GC overhead acima do orçamento definido
- [ ] Pausa p99 acima de uma fração do SLO de latência
- [ ] `Metadata GC Threshold` recorrente
- [ ] Tendência de alta no heap usado **após** a coleta

### Durante um incidente

- [ ] Filtrar pausas no horário do alerta pelo decorador `time`
- [ ] Ler a **causa** entre parênteses antes de qualquer hipótese
- [ ] Conferir se a pausa do log explica a latência observada; se não, ir ao safepoint log
- [ ] Verificar headroom após a coleta
- [ ] Se precisar saber quem alocou, JFR com `jdk.ObjectAllocationSample`

### Após tuning

- [ ] Mesma carga, mesma duração, antes e depois
- [ ] Comparar frequência, p99, máximo, overhead total e contagem de Full GC
- [ ] Uma variável por iteração (Módulo 1.1.1)
- [ ] Resultado e mecanismo registrados no runbook

---

## 11. Deep Dive

### Distribuição de idades e promoção prematura

```bash
-Xlog:gc+age=trace:file=gc.log:time,uptime,tags
```

```
GC(42) Desired survivor size 5242880 bytes, new threshold 6 (max threshold 15)
GC(42) - age 1: 3145728 bytes, 3145728 total
GC(42) - age 2: 2097152 bytes, 5242880 total
GC(42) - age 3:  524288 bytes, 5767168 total
```

O `new threshold` é quantas coletas um objeto precisa sobreviver para ser promovido. O G1 o recalcula a cada ciclo, a partir de quanto cabe nos survivors.

> **Insight:** um `new threshold` bem abaixo do `max threshold` é um dos sinais mais úteis do log inteiro. Ele significa que os survivors não comportam a população sobrevivente, e o G1 está **promovendo objetos que ainda morreriam** — enchendo o old gen com lixo de vida curta. É exatamente o mecanismo do segundo caso do Módulo 1.3.1, e é diagnosticável por uma linha de log antes de qualquer heap dump. A correção costuma ser aumentar a young, não o heap total.

### Processamento de referências

```bash
-Xlog:gc+ref=debug:file=gc.log:time,uptime,tags
```

```
GC(42) SoftReference: 1234 -> 567 (667 cleared)
GC(42) WeakReference: 5678 -> 4321 (1357 cleared)
GC(42) FinalReference: 45 -> 45 (0 cleared)
GC(42) PhantomReference: 123 -> 0 (123 cleared)
```

`FinalReference` acumulando indica objetos com `finalize()` cuja fila não está sendo drenada — e cada um deles precisa de **dois** ciclos de coleta para ser recuperado (Módulo 1.3.1, §11). No baseline, a finalização está deprecada para remoção pela JEP 421 e pode ser desligada com `--finalization=disabled` para confirmar se a aplicação depende dela.

`SoftReference` sendo limpa em massa indica pressão de memória — e, pela heurística do Módulo 1.3.1, a limpeza acontece justamente quando o heap aperta, que é quando o cache seria mais útil.

### Humongous allocation no log

```bash
-Xlog:gc+heap=debug:file=gc.log
```

```
GC(89) Pause Young (Concurrent Start) (G1 Humongous Allocation)
GC(89)   Humongous regions: 0->4
```

Um `Concurrent Start` cuja **causa** é `G1 Humongous Allocation` significa que a alocação de um objeto grande forçou o início do ciclo de marcação. Se isso é frequente, o padrão de alocação está empurrando objetos direto para o old gen, sem passar pela young — e a hipótese geracional não está sendo aproveitada para eles.

### Logs anteriores ao JDK 9

Sistemas herdados ainda produzem o formato antigo:

```
2019-11-15T10:42:33.456+0000: 5.234: [GC (Allocation Failure)
  [PSYoungGen: 131072K->20480K(153088K)] 131072K->20480K(502784K),
  0.0345231 secs] [Times: user=0.12 sys=0.01, real=0.03 secs]
```

A diferença que importa ao migrar scripts: o formato antigo traz `user`, `sys` e `real` separados. **`real` é a pausa**; `user + sys` é o CPU total consumido pelo GC, que em coleta paralela é maior que a pausa. No unified logging, a duração ao final da linha corresponde ao `real`, e o CPU de GC precisa vir de outra fonte — JFR ou métricas do sistema.

---

## 12. Exercícios

### Básico

**B1 — Tipos e causas**

Rode o `GCPressureDemo` com `-Xlog:gc::uptime` (console, uma linha por coleta) por trinta segundos. Quantos tipos de pausa aparecem? Quantas causas distintas? Por que a proporção entre `Pause Young` e `Pause Full` é a que é?

**B2 — Onde vai o tempo da pausa**

Com `-Xlog:gc*`, encontre uma pausa de young e some as durações das linhas `gc,phases` daquele mesmo `GCId`. A soma bate com a duração total reportada? Qual fase domina, e por quê?

**B3 — Headroom**

Escreva um comando que, para cada coleta de young, imprima o headroom percentual. Que tendência você observa ao longo dos dois minutos de execução, e o que ela diz sobre o dimensionamento do heap?

---

### Intermediário

**I1 — TTSP versus pausa**

Com `-Xlog:gc*` e `-Xlog:safepoint` simultâneos, compare a distribuição de `Reaching safepoint` com a das pausas de GC. Qual domina? Se você rodar o mesmo teste com `--cpus=1` no container, o que espera que aconteça com o TTSP — e por quê?

**I2 — Heap menor, mais marcação**

Rode com 512 MB e depois com 256 MB de heap. A frequência de `Pause Young (Concurrent Start)` muda? Explique o mecanismo pelo qual um heap menor produz mais ciclos de marcação concorrente.

**I3 — Promoção prematura**

Com `-Xlog:gc+age=trace`, verifique se o `new threshold` fica estável ou cai. Se cair, qual mudança de configuração você faria — e como confirmaria que funcionou?

---

### Avançado

**A1 — Parser de GC log**

Escreva um parser (linguagem à sua escolha) que leia um log de `-Xlog:gc*` e produza um CSV com `gcid, tipo, causa, heap_antes_mb, heap_depois_mb, heap_max_mb, duracao_ms`, mais um resumo com p50, p95, p99, máximo e contagem de Full GC por causa. Que decisão de projeto o formato do log impõe ao parser?

**A2 — Detectando a regressão antes do incidente**

Projete uma verificação automatizada que rode em CI comparando o GC log de duas versões da aplicação sob a mesma carga, e que **falhe o build** diante de regressão. Que métricas usar, e como evitar falsos positivos causados por variância normal?

**A3 — O custo do próprio log**

Meça o impacto do GC logging na latência da aplicação: compare sem log, com `-Xlog:gc*` síncrono, e com `-Xlog:async`. Que métrica revela a diferença, e por que a média não serve? Que efeito colateral do modo assíncrono precisa ser verificado antes de adotá-lo em produção?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** Com a carga do `GCPressureDemo` em heap pequeno, o esperado é uma grande maioria de `Pause Young (Normal)`, alguns `Pause Young (Concurrent Start)` e `Pause Remark`/`Pause Cleanup` do ciclo de marcação, possivelmente algum `Pause Young (Mixed)`, e poucos ou nenhum `Pause Full`. As causas mais comuns serão `G1 Evacuation Pause` e, no `Concurrent Start`, `G1 Humongous Allocation` ou o gatilho de ocupação. *Por que a proporção é essa:* a hipótese geracional (Módulo 1.3.1) — a esmagadora maioria dos objetos morre no Eden, então a coleta da young é frequente e barata, enquanto o old gen só precisa de atenção esporádica. Um `Pause Full` frequente inverteria essa proporção e seria, por si só, o diagnóstico.

**B2:** Some `Pre Evacuate`, `Merge Heap Roots`, `Evacuate` e `Post Evacuate` do mesmo `GCId`. A soma fica **próxima, mas geralmente um pouco abaixo** da duração total, porque nem todo o trabalho da pausa está decomposto em fases nomeadas no nível `info` — há custos de entrada e saída do safepoint e trabalho não instrumentado nesse nível. A fase dominante é **`Evacuate Collection Set`**, porque é onde os objetos vivos são efetivamente copiados, e o custo do copying é proporcional ao **volume vivo** (Módulo 1.3.1). Se no seu log outra fase dominar — `Merge Heap Roots`, por exemplo —, isso já é um achado: sugere muitas referências entre regiões, típico de old gen grande e fragmentado.

**B3:** Use o Listing 1.3.2-3. *Tendência esperada:* o headroom oscila em serra — cai enquanto o cache do demo acumula, e salta quando ele é limpo. O que diagnosticar não é o valor instantâneo e sim o **piso**: se o headroom mínimo de cada ciclo fosse caindo progressivamente, haveria retenção crescente. No demo ele se recupera integralmente a cada limpeza, o que é o comportamento saudável — memória que sobe e desce sem tendência de alta. Sobre o dimensionamento: se o headroom mínimo ficar abaixo de ~20%, o heap está apertado para essa carga.

**I1:** Nesta carga, executada sem restrição de CPU, o esperado é que as **pausas de GC dominem** e o TTSP fique em frações de milissegundo, já que o loop strip mining garante polls frequentes. *Com `--cpus=1`:* o TTSP deve **subir de forma marcante**. O motivo é que uma thread só chega ao safepoint se for escalonada para executar — com quota de CPU apertada e várias threads (aplicação mais threads de GC) competindo, uma thread pode ficar throttled pelo CFS antes de alcançar o próximo poll. O TTSP passa então a medir **escalonamento**, não código, e nenhuma flag de GC melhora isso. É exatamente a causa do segundo caso da Seção 8, e o motivo pelo qual TTSP alto em container deve levar à conta de CPU antes do coletor.

**I2:** A frequência de `Concurrent Start` **aumenta** com heap menor. O mecanismo: o G1 inicia o ciclo de marcação quando a ocupação do heap cruza um limiar (`InitiatingHeapOccupancyPercent`, ajustado adaptativamente). Com um heap menor, a mesma taxa de alocação e a mesma quantidade de dados promovidos cruzam esse limiar **muito mais vezes por unidade de tempo**. Consequência prática: mais ciclos de marcação significa mais CPU gasta concorrentemente e mais pausas de `Remark`/`Cleanup`, mesmo que cada pausa individual continue curta — outra vez, o custo aparece na **frequência**, não na duração.

**I3:** Se o `new threshold` cai consistentemente abaixo do `max threshold` (15 por default), os survivors não comportam a população sobrevivente e o G1 promove antecipadamente. *Mudança:* aumentar a young generation, dando aos objetos mais tempo para morrer antes da coleta — via `-XX:G1NewSizePercent`/`-XX:G1MaxNewSizePercent`, ou indiretamente **aumentando `MaxGCPauseMillis`**, já que um alvo maior faz o G1 escolher uma young maior (Módulo 1.3.1, §11). Note que a intervenção intuitiva — reduzir o alvo de pausa — piora o quadro. *Como confirmar:* rodar a mesma carga e verificar três coisas juntas: o `new threshold` voltando ao máximo, a ocupação do old gen crescendo mais devagar, e o overhead total **não** tendo aumentado. Só as três juntas caracterizam melhora; a primeira isolada pode ser obtida às custas de coletas muito mais frequentes.

**A1:** O parser precisa de duas passagens conceituais, e essa é a decisão de projeto que o formato impõe: as informações de um ciclo estão **espalhadas em várias linhas**, unidas apenas pelo `GCId`, e não necessariamente contíguas, porque linhas de subsistemas diferentes se intercalam. Portanto o parser deve **agregar por `GC(N)`** em um mapa e emitir a linha do CSV quando o ciclo estiver completo — não processar linha a linha. Detalhes que costumam quebrar implementações ingênuas: a duração aparece em formatos diferentes conforme o coletor (`12.345ms` no G1, segundos no resumo do ZGC); o ZGC generacional usa `Minor`/`Major Collection` em vez de `Pause Young`; e nem toda linha com `GC(N)` traz duração. Para o resumo, ordene as durações e calcule os percentis por índice, agrupando os Full GC por causa — a contagem por causa é mais acionável que o total.

**A2:** *Métricas:* GC overhead total, p99 de pausa, contagem de Full GC, e taxa de alocação por requisição — esta última é a mais sensível a regressão de código e a menos sensível a ruído de ambiente. *Evitando falsos positivos:* (i) comparar **distribuições**, não execuções únicas — rode N vezes cada versão e compare medianas de p99, porque uma execução isolada tem variância alta demais; (ii) fixar tudo o que puder — mesma carga, mesmo heap, mesmas flags, mesmo hardware, `-Xms` = `-Xmx`; (iii) **descartar o período de warm-up**, já que JIT e crescimento de estruturas internas poluem o início; (iv) usar limiares **relativos com margem** (por exemplo, falhar se o p99 piorar mais que uma fração acordada) em vez de absolutos, que quebram a cada mudança de runner; (v) exigir que a regressão apareça em **mais de uma métrica** antes de falhar o build, o que reduz drasticamente o alarme falso. E registrar o baseline junto do artefato, para que a comparação seja sempre contra a versão anterior conhecida, não contra um número fixo no script.

**A3:** *Métrica que revela:* a **cauda da latência da aplicação** — p99.9 e máximo —, nunca a média. O custo do logging síncrono não é um overhead distribuído: ele é um bloqueio ocasional na thread que emite a linha, e quando essa thread está dentro do safepoint, ele **estende a pausa**. Na média isso desaparece; na cauda, aparece inteiro. Meça com carga constante e histograma (Módulo 1.1.2), comparando as três configurações. Um agravante a incluir no desenho: rode também com o log em disco lento ou em volume de rede, que é onde o efeito é maior e onde muitos containers de fato escrevem. *Efeito colateral do modo assíncrono a verificar antes de produção:* o buffer é **limitado**, e em saturação as mensagens são **descartadas silenciosamente**. Você precisa confirmar que não está perdendo linhas — o que comprometeria justamente a análise post-mortem que motivou habilitar o log. Dimensione `-XX:AsyncLogBufferSize` para o pico de eventos e valide comparando a contagem de coletas do log com a contagem vinda do JFR ou do MBean de GC.

</details>

---

## 13. Resumo Executivo

- **O GC log é a maior relação custo-benefício da observabilidade da JVM:** fração de por cento de overhead, sem agente, persistente. Habilitá-lo durante o incidente não recupera o que já passou — é configuração de baseline.
- **A causa entre parênteses é o campo mais informativo da linha.** `Evacuation Failure`, `Metadata GC Threshold`, `GCLocker` e `System.gc()` levam a quatro investigações completamente diferentes.
- **O unified logging é síncrono por default.** A thread que emite a linha — inclusive uma thread de GC dentro do safepoint — espera a escrita. Em disco lento ou I/O throttled, o instrumento **soma latência à pausa que ele mede**. `-Xlog:async` (JDK 17+) resolve, ao custo de descartar mensagens em saturação.
- **A pausa reportada não inclui o Time-To-SafePoint.** Se o log diz 12 ms e o cliente sente 200 ms, o problema não é o coletor. `-Xlog:safepoint` custa quase nada e separa os dois casos.
- **No baseline, TTSP alto raramente é loop sem safepoint poll:** o loop strip mining tornou `UseCountedLoopSafepoints` default desde o JDK 10. As causas atuais são starvation de CPU em container, seções críticas nativas, page faults e trip counts `long`.
- **O log do ZGC mudou:** o coletor é generacional, o log traz `Minor`/`Major Collection` e prefixa fases com `y:` e `o:`. Exemplos com `Pause Mark Start`/`Pause Mark End` isolados descrevem o coletor removido no JDK 24.
- **Scripts com `match()` de três argumentos são extensão GNU** e falham em silêncio fora do Linux, imprimindo zero — a pior forma de erro em uma ferramenta de diagnóstico. Use `RSTART`/`RLENGTH`.
- **As flags de logging anteriores ao JDK 9 são uma cilada mista:** algumas sobrevivem como aliases deprecados, outras foram removidas — e uma flag removida impede a JVM de subir.
- **O número que importa no par `antes->depois` é o depois**, e mais do que ele, sua **tendência**: um piso que sobe a cada ciclo completo é retenção, e nenhuma flag conserta isso.
- **`new threshold` abaixo do `max threshold` é promoção prematura**, diagnosticável por uma linha de `gc+age` antes de qualquer heap dump. A correção costuma ser aumentar a young — e a intervenção intuitiva, reduzir o alvo de pausa, piora.
- **Um GC log de produção não é um arquivo neutro:** revela carga, capacidade e rotina de deploy. Enviá-lo a um serviço externo é decisão de segurança, não de conveniência.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.4.1

Os módulos 1.3.x trataram da memória: como o coletor recupera espaço e como ler os sinais que ele emite. O **Módulo 1.4.1 — Como o JIT Funciona: Interpreter → C1 → C2** muda o eixo para a **CPU**: como o bytecode vira código nativo e por que a mesma aplicação tem desempenhos diferentes no primeiro e no milésimo segundo.

### O que você aprenderá

- O pipeline de compilação em camadas e por que a JVM espera evidência antes de compilar.
- Os limiares de tier e o que significa "aquecido" em termos mensuráveis.
- Inlining: a otimização que habilita quase todas as outras.
- Otimização especulativa e deoptimização — o que acontece quando a aposta do compilador falha.
- Como observar compilação em andamento, e o efeito do AOT cache do Leyden (Módulo 1.2.2) sobre o warm-up.

### Evolução de conhecimento

**Tabela 1.3.2-5 — Da memória para a CPU**

| Conceito em 1.3.2 | Como evolui em 1.4.1 |
|---|---|
| GC como fonte de latência variável | JIT como fonte de throughput variável durante o warm-up |
| Safepoints para parar o mundo | Os mesmos safepoints, usados para deoptimização |
| Write barrier no log e no custo | O write barrier é **gerado pelo JIT** — a qualidade da compilação importa |
| Pressão de alocação diagnosticada | Escape analysis: alocações que o JIT elimina antes de existirem |
| Overhead concorrente de GC | Compilação em background também consome CPU |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| JEP 158 — "Unified JVM Logging" | JEP | A especificação da sintaxe `-Xlog`, tags, níveis e decoradores usados neste módulo. |
| JDK-8229517 — "Support for optional asynchronous/buffered logging" | Bug/RFE | A motivação e o desenho do `-Xlog:async`, incluindo o caso de produção que originou a contribuição. |
| JDK-8186027 — "C2: loop strip mining" | Bug/RFE | Por que `UseCountedLoopSafepoints` passou a ser default e o que isso mudou no diagnóstico de TTSP. |
| Oracle — *HotSpot Virtual Machine Garbage Collection Tuning Guide* (JDK 25) | Docs | Referência oficial para cada tipo de pausa e cada causa reportada no log. |
| JEP 490 — "ZGC: Remove the Non-Generational Mode" | JEP | O que mudou no formato de log do ZGC e por que exemplos antigos não batem. |
| OpenJDK source — `logAsyncWriter.cpp`, `logFileOutput.cpp`, `safepoint.cpp` | Código | A implementação do logging assíncrono, da escrita em arquivo e do mecanismo de safepoint por trás do TTSP. |
| Aleksey Shipilëv — *JVM Anatomy Quark #22: Safepoint Polls* | Blog | O mecanismo de poll de safepoint que determina o TTSP, com metodologia reproduzível. |
