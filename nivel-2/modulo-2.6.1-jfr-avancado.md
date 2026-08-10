# Módulo 2.6.1 — JFR Avançado: Custom Events, Streaming API e as Novidades do JDK 25

> **Pré-requisitos:** Módulo 1.3.2 (Lendo GC Logs), Módulo 1.6.1 (JFR & async-profiler: Introdução), Módulo 1.6.2 (Flame Graphs), Módulo 1.6.3 (JMH Microbenchmarks)
> **Tempo estimado:** 5 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot), Linux x86-64, salvo indicação contrária. JEP 509 (seção 11) é exclusivo de Linux — sinalizado sempre que aparece.

## Objetivos de aprendizagem

Ao final deste módulo você será capaz de:

- Definir e emitir custom events JFR com overhead desprezível quando desabilitados, e explicar por que esse overhead é desprezível.
- Usar a Streaming API (`RecordingStream`) para observabilidade em tempo real sem gerar arquivo intermediário, e `RecordingFile` para análise offline.
- Ler corretamente os campos de duração de `jdk.GarbageCollection` (`sumOfPauses`, `longestPause`) e evitar o erro mais comum de pipeline JFR: campo inexistente lido silenciosamente como zero.
- Explicar o que o JDK 25 mudou concretamente em JFR — CPU-Time Profiling (JEP 509), Cooperative Sampling (JEP 518) e Method Timing & Tracing (JEP 520) — o que cada um resolve, seu status exato e suas limitações.
- Configurar profiles `.jfc` customizados e explicar por que não existe (nem nunca existiu) um perfil chamado `continuous`.
- Reconhecer os nomes de evento e mapeamentos de contenção incorretos mais recorrentes em material técnico sobre JFR, e verificar qualquer nome contra `jfr metadata` antes de usá-lo em produção.

---

## 1. Contexto e Motivação

> Caso composto para fins didáticos, baseado em padrões recorrentes.

Um time de plataforma de pagamentos investiga picos esporádicos de latência (p99.9 > 4 s, no serviço com p50 de 40 ms) que não aparecem em nenhum log de aplicação — porque nada no código de negócio demora 4 segundos. Os built-in events do JFR (cobertos no Nível 1) mostram *que* há pausas de GC e *que* há contenção de thread, mas não conseguem responder à pergunta que o time realmente tem: "essa requisição específica, que ficou lenta, estava esperando o quê, exatamente, e por quanto tempo?" Essa pergunta exige instrumentação própria — um evento que carregue o `requestId` da aplicação — e um jeito de observar isso continuamente em produção sem acumular arquivos `.jfr` de gigabytes por hora.

É exatamente essa lacuna que os "instrumentos avançados" de JFR — custom events, Streaming API e as extensões de sampling do JDK 25 — fecham. O restante do curso trata JFR como consumidor passivo (você lê o que a JVM já registra). Este módulo trata JFR como uma plataforma que você estende.

| Ausência do conceito | Impacto observável |
|---|---|
| Sem custom events | Correlação entre evento de negócio (ex.: `requestId`, `tenantId`) e evento de JVM (GC, lock) exige stitching manual de logs por timestamp — impreciso e caro |
| Sem Streaming API | Cada investigação exige gravar, copiar e abrir um arquivo `.jfr`; nenhum alerta em tempo real é possível a partir de dados de JFR |
| Sem entender os campos corretos de duração | Pipelines de análise reportam `0.0 ms` de pausa silenciosamente — pior que não ter dado nenhum, porque parece saudável |
| Sem conhecer JEP 509/518/520 | Equipe reproduz sampling assíncrono via sinal (com seu bias e risco de crash conhecidos) quando o próprio JDK 25 já oferece stack walking cooperativo por padrão |

**Sintomas comuns da ausência:** dashboards de "latência por causa" vazios ou com números redondos suspeitos (0.0, todos os buckets iguais); investigação de incidente que depende de correlacionar logs de aplicação com GC log por relógio de parede, com erro de alguns segundos; comando `jcmd JFR.start` com `settings=` apontando para um nome de profile que não existe, falhando silenciosamente ou impedindo a JVM de subir.

---

## 2. Fundamentos Conceituais

**Custom Event** é uma subclasse de `jdk.jfr.Event` definida pela sua aplicação, com o mesmo tratamento de schema, buffer e serialização que os eventos built-in do HotSpot — não é um mecanismo de logging genérico, é um registro **tipado**, com metadados (`@Label`, `@Category`, `@Description`) que aparecem no JMC exatamente como os eventos nativos da JVM.

**Streaming vs. análise offline** são dois modos de consumo, não dois formatos de dado:
- `RecordingStream` conecta-se ao JFR **em execução**, na JVM atual (ou remotamente, via `EventStream.openRepository` para o diretório de repositório de outra JVM), e entrega eventos via callback assim que são commitados — não há arquivo `.jfr` completo em nenhum momento até você explicitamente pedir um dump.
- `RecordingFile` lê um arquivo `.jfr` já fechado, evento por evento, sequencialmente. É post-mortem por definição.

**Threshold, período e stack trace** são as três alavancas que controlam volume e overhead de qualquer evento (built-in ou custom): `threshold` descarta eventos mais curtos que um limiar (só faz sentido para eventos com duração — begin/end); `period` define a cadência de eventos periódicos (amostras, não ocorrências); `stackTrace` decide se cada ocorrência carrega a pilha de chamada — a alavanca de maior impacto em overhead, tratada em detalhe na seção 9.

> **Insight:** "observar" (ler eventos que a JVM já gera) e "instrumentar" (definir o que vira evento) são atividades diferentes que usam a mesma infraestrutura. O Nível 1 deste curso cobriu a primeira. Este módulo cobre a segunda — e a terceira atividade relacionada, "amostrar" (sampling estatístico de CPU/alocação), que ganhou três mudanças concretas no JDK 25 (seção 11).

---

## 3. Base Teórica

```
JFR — pipeline de um evento, do commit ao consumidor:

  Thread da aplicação          Buffers da JVM                 Consumidores
  ┌──────────────────┐       ┌───────────────────────┐      ┌───────────────────┐
  │ event.begin()     │       │ Thread-local buffer    │      │ Chunk finalizado   │
  │ ... trabalho ...  │──────►│ (escrita sem lock,     │─────►│  → arquivo .jfr    │
  │ event.end()       │       │  bump-pointer)          │      │  → RecordingFile   │
  │ event.commit()    │       │        │                │      │                    │
  └──────────────────┘       │        ▼                │      │ Chunk em memória   │
         │                    │ Buffer global           │─────►│  → RecordingStream │
         │ se desabilitado:   │ (flush periódico,       │      │  → callback        │
         └── no-op ───────────┤  ~5-30 ms por chunk)     │      └───────────────────┘
                              └───────────────────────┘
```

O ponto central da arquitetura: a escrita local não sincroniza com outras threads (é um append em buffer próprio da thread), e o flush para o buffer global acontece de forma amortizada. Isso é o que torna o overhead de eventos habilitados baixo (dezenas a centenas de nanossegundos, não microssegundos) e o overhead de eventos **desabilitados** essencialmente zero: `commit()` verifica um flag por tipo de evento como primeira instrução e retorna se ele estiver desligado — o branch previsível (desabilitado é o caso comum em produção sem profiling ativo) custa ordem de 1 ciclo de CPU.

| Operação | Custo aproximado | Por quê |
|---|---|---|
| `Event.isEnabled()` (custom) | ~1 ciclo | Leitura de campo volatile já cacheado |
| `new CustomEvent()` | Alocação normal de objeto (~16-64 bytes) | Sem tratamento especial — é um objeto Java comum até `commit()` |
| `commit()` com evento desabilitado | ~1-2 ns | Único branch, sem escrita |
| `commit()` com evento habilitado, sem stack trace | ~50-100 ns | Serialização dos campos no buffer thread-local |
| `commit()` com evento habilitado, com stack trace (20 frames) | ~200-500 ns+ | Unwind da pilha antes de serializar — ver Anti-pattern 2 (seção 9) |

> **Medido:** ordem de grandeza publicada pelos autores do JFR e consistente com a arquitetura de buffer descrita acima — não é o resultado de um benchmark deste curso. Para o overhead exato no seu hardware e sua JVM, execute o lab da seção 7 com e sem o evento habilitado.

---

## 4. Funcionamento na JVM

### 4.1 Ciclo de vida de um custom event

```java
import jdk.jfr.*;

@Name("com.empresa.HttpRequest")           // nome qualificado do evento
@Label("HTTP Request")                     // nome legível para JMC
@Description("Rastreamento de requisição HTTP")
@Category({"Application", "HTTP"})         // hierarquia de categorias
@StackTrace(false)                         // desativar stack trace (overhead)
public class HttpRequestEvent extends jdk.jfr.Event {

    @Label("HTTP Method")
    String method;

    @Label("URL Path")
    @Relational                            // marca o campo como chave para correlação entre eventos
    String path;

    @Label("Status Code")
    int statusCode;

    @Label("Request Size")
    @DataAmount(DataAmount.BYTES)          // hint para JMC formatar como dado
    long requestBytes;
}
```

A JVM instrumenta a subclasse de `Event` no carregamento da classe: os campos declarados viram o schema do evento (visível via `jfr metadata`), e `begin()`/`end()`/`commit()` são interceptados para lidar com timestamp e verificação de habilitação. Isso acontece uma vez, no class loading — não há reflection em cada chamada.

```java
// Padrão correto para eventos de duração, com guarda de habilitação:
if (HttpRequestEvent.isEnabled()) {
    HttpRequestEvent event = new HttpRequestEvent();
    event.begin();
    try {
        result = processRequest(request);
        event.method = request.method();
        event.path = request.path();
        event.statusCode = result.status();
        event.requestBytes = request.bodySize();
    } finally {
        event.end();
        event.commit();   // no-op se JFR estiver desabilitado; ver Base Teórica
    }
}
```

### 4.2 Streaming API (JEP 349, JDK 14+)

```java
import jdk.jfr.consumer.RecordingStream;
import java.time.Duration;

try (RecordingStream rs = new RecordingStream()) {
    rs.enable("jdk.GCPhasePauseLevel3").withThreshold(Duration.ofMillis(10));
    rs.enable("com.empresa.HttpRequest");

    rs.onEvent("jdk.GCPhasePauseLevel3", event -> {
        long pauseMs = event.getDuration().toMillis();   // duração intrínseca begin/end do evento
        if (pauseMs > 100) {
            alerting.fire("GC phase pause: " + pauseMs + "ms");
        }
    });

    rs.onEvent("com.empresa.HttpRequest", event ->
        metrics.histogram("http.duration", event.getLong("requestBytes")));

    rs.startAsync();   // non-blocking — processa em thread própria em background
    // rs.start() bloquearia a thread chamadora até rs.close(): ver Anti-pattern 4
}
```

`jdk.GCPhasePauseLevel3` é o nome real do evento de granularidade fina de sub-fases de pausa do G1 (hierarquia `GCPhasePause` → `GCPhasePauseLevel1` → `GCPhasePauseLevel2` → `GCPhasePauseLevel3`, cada nível decompondo a pausa em sub-fases progressivamente mais específicas, como cópia de objetos ou scan de root set). Note a diferença de acesso à duração: eventos de begin/end simples (como este e como o `com.empresa.HttpRequest` do lab) expõem sua duração via `getDuration()` sem argumento; eventos que carregam *campos* nomeados de duração (como `jdk.GarbageCollection`, a seguir) exigem `getDuration("nomeDoCampo")`.

### 4.3 RecordingFile: análise offline

```java
import jdk.jfr.consumer.RecordingFile;
import jdk.jfr.consumer.RecordedEvent;
import java.nio.file.Path;

try (RecordingFile file = new RecordingFile(Path.of("recording.jfr"))) {
    while (file.hasMoreEvents()) {
        RecordedEvent event = file.readEvent();

        if (event.getEventType().getName().equals("jdk.GarbageCollection")) {
            String cause = event.getString("cause");
            long longestPauseMs = event.getDuration("longestPause").toMillis();
            long sumOfPausesMs  = event.getDuration("sumOfPauses").toMillis();
            System.out.printf("GC [%s] longestPause=%d ms sumOfPauses=%d ms%n",
                cause, longestPauseMs, sumOfPausesMs);
        }
    }
}
```

`jdk.GarbageCollection` **não tem** campo `pause` — os campos reais de duração são `sumOfPauses` (soma de todas as pausas STW daquele ciclo de GC) e `longestPause` (a maior pausa individual). Um coletor que faz múltiplas pausas curtas por ciclo (G1 com múltiplas fases jovens, por exemplo) só se distingue de um coletor que faz uma única pausa longa se você olhar os dois campos — usar apenas um deles (ou um campo inexistente, que falha silenciosamente) esconde exatamente a distinção que a métrica deveria revelar.

> **Checkpoint:** antes de seguir, confira que você consegue responder: por que `RecordingStream` nunca deveria ser usado com `rs.start()` (sem `Async`) na thread principal de uma aplicação? E por que `event.getDuration("pause")` sobre `jdk.GarbageCollection` compila mas lança `NoSuchFieldException` em runtime? Se a segunda resposta não estiver clara, volte à seção 4.3 antes de ir para a seção 5.

---

## 5. Ferramentas e Instrumentação

### Inspeção de eventos disponíveis

```bash
# Listar todos os tipos de eventos disponíveis:
jfr metadata recording.jfr | head -100

# Resumo de eventos no arquivo:
jfr summary recording.jfr

# Imprimir eventos específicos:
jfr print --events jdk.GarbageCollection recording.jfr
jfr print --events jdk.CPULoad --json recording.jfr
```

> **Armadilha:** `jfr metadata` é o único jeito confiável de confirmar que um nome de evento ou campo existe **naquela build específica** do JDK. `RecordingStream.enable("nome.inexistente")` e `Recording.enable("nome.inexistente")` **não lançam exceção** — aceitam a string, não fazem nada, e você só percebe quando a análise não produz dado nenhum. Rode `jfr metadata` antes de escrever qualquer pipeline novo, não depois de ele "não funcionar".

### Eventos JFR críticos por categoria

| Categoria | Eventos-chave |
|---|---|
| GC | `jdk.GarbageCollection` (campos `sumOfPauses`, `longestPause`, `cause` — **não** `pause`), `jdk.GCPhasePauseLevel3` (sub-fases finas de pausa G1) |
| Compilação JIT | `jdk.Compilation`, `jdk.CompilerInlining`, `jdk.Deoptimization` |
| Threads / Contenção | `jdk.JavaMonitorEnter` (bloqueio em `synchronized`; label *Java Monitor Blocked*; campos `monitorClass`, `previousOwner`, `address`), `jdk.JavaMonitorWait` (`Object.wait()`), `jdk.ThreadPark` (`LockSupport.park()`/`j.u.c.` — **inclui espera por conexão em connection pool**), `jdk.ThreadStart` |
| I/O | `jdk.FileWrite`, `jdk.SocketRead`, `jdk.SocketWrite` |
| Memória / Alocação | `jdk.ObjectAllocationInNewTLAB`, `jdk.ObjectAllocationOutsideTLAB` |
| Classes | `jdk.ClassLoad`, `jdk.ClassDefine` |

> **Armadilha:** os três eventos de contenção da linha "Threads / Contenção" têm `threshold` default de **10 ms** em `profile.jfc` e **20 ms** em `default.jfc`. Contenção fina (< 10 ms por ocorrência, mas relevante em agregado sob alto QPS) é invisível até você editar o `.jfc` e baixar o threshold explicitamente — ver seção 6.

### Configuração via profiles `.jfc`

```xml
<!-- custom-profile.jfc — copiado e editado a partir de profile.jfc -->
<configuration version="2.0" label="Custom Profile">
    <event name="jdk.GCPhasePauseLevel3">
        <setting name="enabled">true</setting>
        <setting name="threshold">10 ms</setting>
    </event>

    <event name="jdk.JavaMonitorWait">     <!-- Object.wait() -->
        <setting name="enabled">true</setting>
        <setting name="threshold">10 ms</setting>
    </event>

    <event name="jdk.ThreadPark">          <!-- LockSupport.park(), pools j.u.c. -->
        <setting name="enabled">true</setting>
        <setting name="threshold">10 ms</setting>
    </event>

    <event name="com.empresa.HttpRequest">
        <setting name="enabled">true</setting>
        <setting name="stackTrace">false</setting>
    </event>
</configuration>
```

```bash
# Usar profile customizado ao iniciar:
java -XX:StartFlightRecording=filename=app.jfr,settings=custom-profile.jfc App

# Ou mudar em runtime via jcmd:
jcmd <pid> JFR.configure stackdepth=128
jcmd <pid> JFR.start settings=custom-profile.jfc duration=60s filename=app.jfr
```

---

## 6. Metodologia Prática

### Quando construir um custom event

| Situação | Decisão |
|---|---|
| Precisa correlacionar evento de negócio (`requestId`, `tenantId`) com evento de JVM | Custom event, com `@Relational` no campo de correlação |
| Só precisa saber "quanto tempo" e "quantas vezes" para um método específico, sem tocar código | JEP 520 (Method Timing & Tracing, seção 11) resolve sem instrumentação manual |
| Precisa de dado que já existe como evento built-in (GC, alocação, lock) | Não crie um custom event — leia o built-in via `jfr metadata` primeiro |
| Evento vai disparar > 10³/s | `@StackTrace(false)` obrigatório; considere `threshold` mesmo sendo instant event de negócio |

### Reduzir overhead do JFR em produção

```bash
# ERRADO — "continuous" nao e um settings profile valido, e duration=0 tambem
# nao e um valor aceito para StartFlightRecording. Este comando IMPEDE a JVM
# de subir (testado contra OpenJDK 25.0.3):
#   -XX:StartFlightRecording=settings=continuous,duration=0,maxsize=512m,filename=continuous.jfr
#   -> Error occurred during initialization of VM
#   -> Could not find settings file continuous

# CORRETO — o JDK distribui apenas dois profiles prontos, default.jfc e
# profile.jfc (em $JAVA_HOME/lib/jfr/). "Continuous profiling" não é o nome
# de uma flag: é o resultado de OMITIR duration e limitar retenção por
# tamanho/idade, deixando a gravação rodar indefinidamente com rotação:
java -XX:StartFlightRecording=filename=continuous.jfr,maxsize=512m,maxage=1h,settings=profile.jfc \
     -jar app.jar
```

Para reduzir overhead **além** do que `profile.jfc` já oferece, não existe atalho de flag: copie `profile.jfc`, desative `stackTrace` nos eventos de alta frequência que não precisam de pilha, e suba os `threshold` dos eventos de contenção conforme o SLO tolerar — depois use esse arquivo customizado como `settings=`.

### Repositório circular para produção (dump sob alerta)

```java
Recording recording = new Recording();
recording.setMaxSize(512 * 1024 * 1024);  // 512 MB de buffer circular
recording.setToDisk(false);               // mantido apenas em memória
recording.start();

// Quando um alerta externo dispara (ex.: p99 > SLO por N minutos):
recording.dump(Path.of("incident-" + Instant.now() + ".jfr"));
// Contém os últimos N minutos de dados, quanto couber em 512 MB.
```

### JFR como fonte de sinal para métricas de produção

```java
try (RecordingStream rs = new RecordingStream()) {
    rs.enable("jdk.CPULoad").withPeriod(Duration.ofSeconds(10));
    rs.enable("jdk.GCHeapSummary").withPeriod(Duration.ofSeconds(10));
    rs.enable("jdk.JavaMonitorWait").withThreshold(Duration.ofMillis(10));  // Object.wait()
    rs.enable("jdk.ThreadPark").withThreshold(Duration.ofMillis(10));      // pools j.u.c.

    rs.onEvent("jdk.CPULoad", event ->
        prometheusRegistry.gauge("jvm_cpu_user").set(event.getFloat("jvmUser")));

    rs.onEvent("jdk.GCHeapSummary", event ->
        prometheusRegistry.gauge("jvm_heap_used_bytes").set(event.getLong("heapUsed")));

    rs.onEvent("jdk.ThreadPark", event ->
        prometheusRegistry.histogram("jvm_thread_park_ms").observe(event.getDuration().toMillis()));

    rs.startAsync();
}
```

Note os dois eventos de espera lado a lado, deliberadamente: `jdk.JavaMonitorWait` mede `Object.wait()`; `jdk.ThreadPark` mede espera em qualquer construção `j.u.c.` (semáforos, `CountDownLatch`, e — o caso mais comum em produção — pools de conexão baseados em `LockSupport.park()`, como o `ConcurrentBag` do HikariCP). Tratá-los como intercambiáveis é o erro de mapeamento mais comum em material sobre contenção via JFR — ver seção 8.

### Pipeline de análise: latência de GC por causa

```python
#!/usr/bin/env python3
"""Analisa arquivo JFR para distribuicao de pausa por causa de GC.
Requer JDK 25 no PATH (usa `jfr print --json`).
"""
import json
import re
import subprocess
import sys
from collections import defaultdict

_ISO8601 = re.compile(r"PT(?:(?P<h>\d+)H)?(?:(?P<m>\d+)M)?(?:(?P<s>[\d.]+)S)?")

def iso8601_to_ms(value: str) -> float:
    """Converte duracao ISO-8601 (formato emitido por `jfr print --json`,
    ex.: "PT0.015927S") para milissegundos."""
    match = _ISO8601.fullmatch(value)
    if not match or not any(match.groups()):
        raise ValueError(f"formato de duracao inesperado: {value!r}")
    h, m, s = (float(match.group(g) or 0) for g in ("h", "m", "s"))
    return (h * 3600 + m * 60 + s) * 1000.0

def analyze_gc_pauses(jfr_file: str) -> None:
    result = subprocess.run(
        ["jfr", "print", "--events", "jdk.GarbageCollection", "--json", jfr_file],
        capture_output=True, text=True, check=True,
    )
    data = json.loads(result.stdout)
    pauses_by_cause = defaultdict(list)

    for event in data.get("recording", {}).get("events", []):
        if event.get("type") != "jdk.GarbageCollection":
            continue
        values = event.get("values", {})          # campos vivem aninhados em "values"
        cause = values.get("cause", "Unknown")
        longest_pause_raw = values.get("longestPause")   # nao "duration" no nivel raiz
        if longest_pause_raw is None:
            continue
        pauses_by_cause[cause].append(iso8601_to_ms(longest_pause_raw))

    total = sum(len(v) for v in pauses_by_cause.values())
    assert total > 0, (
        "Nenhum jdk.GarbageCollection com 'longestPause' encontrado — confira "
        "se o arquivo tem eventos de GC antes de confiar em qualquer numero abaixo."
    )

    print(f"{'Causa':<30} {'Count':>6} {'P50':>10} {'P95':>10} {'P99':>10} {'Max':>10}")
    print("-" * 78)
    for cause, pauses in sorted(pauses_by_cause.items()):
        sp = sorted(pauses)
        n = len(sp)
        p50, p95, p99 = sp[int(n * 0.50)], sp[min(int(n * 0.95), n - 1)], sp[min(int(n * 0.99), n - 1)]
        print(f"{cause:<30} {n:>6} {p50:>9.1f}ms {p95:>9.1f}ms {p99:>9.1f}ms {sp[-1]:>9.1f}ms")

if __name__ == "__main__":
    analyze_gc_pauses(sys.argv[1] if len(sys.argv) > 1 else "recording.jfr")
```

Dois erros independentes tornavam a versão anterior deste script silenciosamente inútil: (1) o campo lido (`event.get("duration", 0)`) não existe no nível raiz do evento — os valores estão aninhados sob `"values"`; (2) mesmo corrigido o caminho, o valor é uma **string ISO-8601** (`"PT0.015927S"`), não um número de nanossegundos — dividir uma string por `1e6` é erro de tipo, não erro de unidade. A asserção de sanidade no fim (`total > 0`) existe precisamente para que um terceiro erro desse tipo pare o script em vez de imprimir uma tabela vazia como se fosse dado saudável.

> **Insight:** nunca escreva um parser para a saída JSON de `jfr print` sem antes inspecionar um evento bruto (`jfr print --json --events <nome> recording.jfr` e ler as primeiras linhas). A forma exata — campo aninhado ou não, string ISO-8601 ou número — muda entre categorias de evento.

---

## 7. Hands-on / Laboratório

**Ambiente:** OpenJDK 25 (Temurin ou equivalente), qualquer SO com JDK 25 instalado — o lab não usa nenhuma API específica de plataforma. Nenhum hardware especial requerido. Tempo esperado de execução: menos de 15 segundos.

```java
import jdk.jfr.*;
import jdk.jfr.consumer.*;
import java.nio.file.*;
import java.time.*;
import java.util.*;
import java.util.concurrent.*;

/**
 * Lab: JFR Custom Events + Streaming API
 *
 * O codigo nao usa preview features - nao ha motivo para --enable-preview
 * nem para fixar --release 21 (o baseline deste curso e o JDK 25).
 *
 * Compile: javac JFRLab.java
 * Run:     java JFRLab
 */
public class JFRLab {

    // ── Custom Event Definition ───────────────────────────────────────────
    @Name("lab.WorkItem")
    @Label("Work Item Processing")
    @Category({"Lab", "Processing"})
    @StackTrace(false)
    static class WorkItemEvent extends Event {
        @Label("Item ID")
        int itemId;

        @Label("Item Size")
        @DataAmount(DataAmount.BYTES)
        long itemSizeBytes;

        @Label("Success")
        boolean success;
    }

    // ── Simulador de trabalho que emite eventos ───────────────────────────
    static void processItems(int count) {
        Random rng = new Random();
        for (int i = 0; i < count; i++) {
            WorkItemEvent event = new WorkItemEvent();
            event.begin();

            event.itemId = i;
            event.itemSizeBytes = 100 + rng.nextInt(10000);

            try {
                Thread.sleep(rng.nextInt(50));
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

            event.success = rng.nextFloat() > 0.1f;  // 10% falha
            event.end();
            event.commit();
        }
    }

    // ── Streaming: monitoramento em tempo real ────────────────────────────
    static void runWithStreaming() throws Exception {
        System.out.println("=== JFR Streaming: monitoramento em tempo real ===");

        Map<String, Long> stats = new ConcurrentHashMap<>();
        stats.put("total", 0L);
        stats.put("success", 0L);
        stats.put("failed", 0L);
        stats.put("totalBytes", 0L);

        try (RecordingStream rs = new RecordingStream()) {
            rs.enable("lab.WorkItem");
            rs.enable("jdk.GCHeapSummary").withPeriod(Duration.ofSeconds(2));

            rs.onEvent("lab.WorkItem", event -> {
                stats.merge("total", 1L, Long::sum);
                stats.merge(event.getBoolean("success") ? "success" : "failed", 1L, Long::sum);
                stats.merge("totalBytes", event.getLong("itemSizeBytes"), Long::sum);
            });

            rs.onEvent("jdk.GCHeapSummary", event -> {
                long heapUsedMB = event.getLong("heapUsed") / (1024 * 1024);
                System.out.printf("  [JFR] Heap used: %d MB%n", heapUsedMB);
            });

            rs.startAsync();
            processItems(50);
            Thread.sleep(500);   // aguardar flush dos ultimos eventos
        }

        System.out.printf("Total: %d, Sucesso: %d, Falha: %d, Bytes: %,.0f KB%n",
            stats.get("total"), stats.get("success"), stats.get("failed"),
            stats.get("totalBytes") / 1024.0);
    }

    // ── Arquivo JFR: gravar e analisar ────────────────────────────────────
    static void runWithFile() throws Exception {
        System.out.println("\n=== JFR File: gravar e analisar ===");

        Path jfrFile = Path.of("lab-recording.jfr");

        Recording recording = new Recording();
        recording.enable("lab.WorkItem");
        recording.setDestination(jfrFile);
        recording.start();

        processItems(30);

        recording.stop();
        recording.close();

        System.out.println("Arquivo JFR gravado: " + jfrFile.toAbsolutePath());

        List<Duration> durations = new ArrayList<>();
        try (RecordingFile rf = new RecordingFile(jfrFile)) {
            while (rf.hasMoreEvents()) {
                RecordedEvent event = rf.readEvent();
                if (event.getEventType().getName().equals("lab.WorkItem")) {
                    durations.add(event.getDuration());
                }
            }
        }

        durations.sort(Comparator.naturalOrder());
        System.out.printf("Eventos analisados: %d%n", durations.size());
        if (!durations.isEmpty()) {
            int n = durations.size();
            System.out.printf("P50 duration: %d ms%n", durations.get(n / 2).toMillis());
            System.out.printf("P95 duration: %d ms%n", durations.get((int) (n * 0.95)).toMillis());
            System.out.printf("Max duration: %d ms%n", durations.get(n - 1).toMillis());
        }

        Files.deleteIfExists(jfrFile);
    }

    public static void main(String[] args) throws Exception {
        System.out.println("=== JFR Avancado Lab ===\n");
        runWithStreaming();
        runWithFile();
        System.out.println("\nLab concluido.");
    }
}
```

`Duration.toMillis()` retorna `long`; `%.1f` sobre um `long` lança `IllegalFormatConversionException` em runtime (a versão anterior deste lab compilava e falhava exatamente aí). O formato correto para um `long` é `%d`.

**Critério de sucesso mensurável:**
- `runWithStreaming()` imprime `Total: 50` ao final (todos os itens de `processItems(50)` foram contabilizados via streaming antes do `Thread.sleep(500)` de dreno).
- `runWithFile()` imprime `Eventos analisados: 30`.
- P50/P95/Max ficam entre 0 e 49 ms (limite imposto por `rng.nextInt(50)` no simulador) — se algum valor exceder 49, há um erro de leitura de duração a investigar.
- Nenhuma exceção é lançada; o processo termina com exit code 0.

---

## 8. Casos Reais

> Caso composto para fins didáticos, baseado em padrões recorrentes.

**Sintoma:** um sistema de pagamentos apresentava latência esporádica de 4-5 segundos em um subconjunto pequeno de requisições, sem padrão visível em logs de aplicação — nenhuma query lenta, nenhum timeout de rede reportado.

**Hipótese inicial:** contenção de lock explícito no código de negócio (`synchronized` mal posicionado).

**Medição:** um `Recording` contínuo de 512 MB em buffer circular (padrão da seção 6) foi mantido ativo, com `jdk.ThreadPark`, `jdk.JavaMonitorEnter` e `jdk.GarbageCollection` habilitados com threshold de 10 ms. Na ocorrência seguinte, o time disparou `recording.dump()` a partir de um alerta de p99 e analisou o arquivo com `RecordingFile`.

**Causa raiz:** o arquivo mostrava um evento `jdk.ThreadPark` de 4.8 segundos na thread da requisição afetada — não `jdk.JavaMonitorEnter` (não havia `synchronized` envolvido) — com o `park` originado dentro do `ConcurrentBag.borrow()` do pool de conexões (espera por conexão disponível via `LockSupport.parkNanos()`). O `jdk.ThreadPark` sobrepunha-se, no tempo, a um `jdk.GarbageCollection` cujo `longestPause` também estava anormalmente alto para o perfil normal do serviço. A leitura correta: a pausa de GC atrasou o retorno de conexões ao pool por threads que as seguravam, esgotando temporariamente o pool; a thread afetada ficou parqueada esperando uma conexão liberar — não bloqueada em monitor.

**Solução:** redimensionamento do pool com margem para o pior caso de pausa de GC observado, e alerta separado correlacionando `jdk.ThreadPark` (p99 > SLO) com `jdk.GarbageCollection.longestPause` no mesmo intervalo.

**Impacto medido:** eliminação dos picos de 4-5 s; p99.9 do serviço voltou a ficar dentro do SLO declarado.

**Lição metodológica:** o erro de diagnóstico mais caro nesse tipo de investigação não é técnico, é de **mapeamento de evento**: tratar toda espera de thread como `JavaMonitorEnter`/`JavaMonitorWait` esconde a causa real quando a espera é, na verdade, `ThreadPark` — o canal usado por praticamente todo pool `j.u.c.` moderno (HikariCP incluso). Sem saber que os três eventos existem e mapeiam para mecanismos de bloqueio distintos, a investigação teria continuado procurando um `synchronized` que não existia.

> Caso composto para fins didáticos, baseado em padrões recorrentes.

Uma equipe operava um serviço com JFR sempre ativo em produção (recording contínuo, conforme a seção 6), com overhead medido em torno de 0,1% de CPU havia meses. Durante um incidente, um engenheiro habilitou stack trace em um evento de I/O de alta frequência para diagnosticar mais rápido. O overhead de CPU atribuível ao JFR subiu para a faixa de um dígito percentual alto o suficiente para violar o SLO de latência — o diagnóstico do primeiro incidente criou um segundo. **Lição:** nunca habilitar stack trace em eventos de alta frequência sem antes medir o volume esperado (`jfr summary` do período recente já dá a taxa de eventos/segundo); preferir subir o `threshold` a ligar `stackTrace` quando a frequência é desconhecida.

---

## 9. Anti-patterns

**1 — Criar o objeto de evento sem checar `isEnabled()`**

```java
// INEFICIENTE: aloca o objeto mesmo com JFR desligado
HttpRequestEvent event = new HttpRequestEvent();
event.begin();
event.commit();

// EFICIENTE: zero alocação quando o evento está desabilitado
if (HttpRequestEvent.isEnabled()) {
    HttpRequestEvent event = new HttpRequestEvent();
    event.begin();
    event.commit();
}
```

**2 — Stack trace em evento de alta frequência**

```java
// Evento disparado 1M/s com stack trace de 20 frames satura o buffer
@StackTrace(true)   // perigoso acima de ~10^4 eventos/s
class HighFrequencyEvent extends Event {}
// Correção: @StackTrace(false), ou threshold alto para limitar volume
```

**3 — Sem threshold em evento de duração de alta frequência**

```java
rs.enable("jdk.SocketRead");                                   // registra tudo, até leituras de microssegundos
rs.enable("jdk.SocketRead").withThreshold(Duration.ofMillis(10)); // só o que interessa para a investigação
```

**4 — `RecordingStream` bloqueante na thread principal**

```java
recordingStream.start();       // ERRADO: nunca retorna nesta thread
recordingStream.startAsync();  // CORRETO: processa em background
```

**5 — Confiar de memória em nome de evento/campo sem checar `jfr metadata`**

```bash
# Nomes plausiveis, porem inexistentes, ja apareceram em material tecnico real:
#   jdk.GCPauseL3           -> correto: jdk.GCPhasePauseLevel3
#   jdk.AllocationInNewTLAB -> correto: jdk.ObjectAllocationInNewTLAB
#   campo "pause" em jdk.GarbageCollection -> correto: sumOfPauses / longestPause
# `enable()` de um nome inexistente NAO lanca excecao - so nao produz dado.
jfr metadata recording.jfr | grep -A 20 "jdk.GarbageCollection"
```

Este último item é a manifestação prática dos itens 19 e 20 da Lista de Caça ao Folclore (Camada 12 do meta-prompt deste curso): nomes de evento inventados por soarem plausíveis, e contenção de pool mapeada para o evento errado.

---

## 10. Checklist Operacional

**Antes de investigar**
- [ ] Confirmou, via `jfr summary` do período mais recente, quais eventos e com que taxa já estão disponíveis, antes de propor um custom event novo?
- [ ] Verificou se o `.jfc` ativo em produção já cobre `jdk.JavaMonitorEnter`, `jdk.JavaMonitorWait` e `jdk.ThreadPark` com threshold adequado ao SLO?

**Durante a observação**
- [ ] Rodou `jfr metadata` para confirmar que todo nome de evento/campo usado no código de análise existe de verdade nesta build?
- [ ] Usou `isEnabled()` antes de instanciar qualquer custom event em hot path?
- [ ] Evitou `stackTrace=true` em qualquer evento estimado acima de 10³ ocorrências/segundo?

**Ao medir**
- [ ] Ao ler campos de duração via `RecordingFile`/`jfr print --json`, confirmou o caminho exato (aninhado ou não) e o tipo (número vs. string ISO-8601) inspecionando um evento bruto primeiro?
- [ ] Todo script de extração tem uma asserção de sanidade que aborta quando a contagem de eventos extraídos é zero?
- [ ] Toda espera de thread foi mapeada para o evento certo — `synchronized` bloqueado → `JavaMonitorEnter`; `Object.wait()` → `JavaMonitorWait`; pool/`j.u.c.` → `ThreadPark`?

**Ao validar**
- [ ] Mediu o overhead do custom event/streaming adicionado (CPU, alocação) antes e depois de habilitá-lo em produção?
- [ ] Se usou `settings=` customizado, confirmou que o nome do arquivo `.jfc` existe e que a JVM realmente subiu (checar `jcmd JFR.check`)?

---

## 11. Deep Dive — o que o JDK 25 mudou de verdade em JFR

Três JEPs do JDK 25 alteram diretamente a mecânica de sampling e instrumentação do JFR. Nenhum deles substitui o que as seções anteriores cobriram — eles resolvem limitações específicas do sampling estatístico (CPU e stack) que nem custom events nem Streaming API endereçam.

| JEP | Nome | Status no JDK 25 | Plataforma | O que resolve |
|---|---|---|---|---|
| 509 | JFR CPU-Time Profiling | Experimental | Linux apenas | Sampling por tempo de CPU realmente consumido por thread, em vez de wall-clock |
| 518 | JFR Cooperative Sampling | Entregue (não-experimental) | Todas as suportadas pela JVM | Stack walking cooperativo em vez de unwind assíncrono via sinal — reduz bias e risco de crash |
| 520 | JFR Method Timing & Tracing | Entregue (não-experimental) | Todas | Tracing/timing de métodos específicos via instrumentação de bytecode, sem tocar código-fonte |

### 11.1 JEP 509 — CPU-Time Profiling (experimental, Linux)

O sampling de execução clássico do JFR (`jdk.ExecutionSample`) dispara em intervalos de **wall-clock** fixos para o conjunto de threads em execução. Sob contenção de CPU real (host compartilhado, cgroups com CFS quota estrangulando — cross-ref Pilar 7), esse método mede "quanto tempo de relógio passou", não "quanto tempo de CPU a thread realmente consumiu" — duas grandezas que divergem exatamente na situação em que você mais precisa de precisão: threads competindo por CPU escassa.

JEP 509 introduz um temporizador **por thread**, baseado em tempo de CPU consumido (mecanismo POSIX de temporizador ligado a `CLOCK_THREAD_CPUTIME_ID`, entregando um sinal no estilo `SIGPROF` quando a thread atinge um quantum configurado de CPU — não de relógio). Uma thread parqueada ou bloqueada não consome esse orçamento e não é amostrada por ele; uma thread que está de fato queimando CPU é amostrada proporcionalmente ao que consome. O resultado é um profile de CPU que reflete consumo real, não presença no scheduler.

`[verificar: nome exato do evento emitido e das flags de habilitação — a mecânica descrita acima é a documentada pelo JEP; detalhes de API devem ser conferidos em `jfr metadata` da build específica antes de uso em produção]`.

> **Específico de versão:** experimental e exclusivo de Linux no JDK 25 — não use como única fonte de verdade para uma decisão crítica sem validar contra um segundo método (ex.: async-profiler em modo `cpu`, coberto no Módulo 2.6.2).

### 11.2 JEP 518 — Cooperative Sampling (entregue, JDK 25)

O sampling de stack tradicional — usado por JFR e por ferramentas como async-profiler quando fazem unwind ao estilo `AsyncGetCallTrace` — interrompe a thread **assincronamente** via signal handler e faz o unwind da pilha a partir desse contexto interrompido. Se a thread for pega no meio de uma mutação da própria pilha (durante uma desotimização, uma barreira de GC, construção de frame), o unwind pode produzir uma amostra corrompida (descartada) ou, no pior caso, corromper o processo — o problema de segurança de unwind assíncrono é bem documentado na literatura de profiling de JVMs.

JEP 518 torna o sampling **cooperativo**: em vez de forçar o unwind de fora, a JVM pede para a própria thread alvo caminhar sua pilha, em um ponto que ela mesma controla (conceitualmente próximo de como um safepoint funciona, sem exigir necessariamente um safepoint completo de todas as threads) — a thread faz o próprio stack walk quando alcança um ponto seguro para isso, e o resultado é então lido pelo consumidor do profiling. Isso elimina o risco de unwind sobre pilha inconsistente e reduz o viés de "só foi amostrado quem já estava num safepoint" que afeta o sampling clássico baseado em safepoint bias.

Não é um evento novo — é uma melhoria interna da máquina de sampling que já sustenta `jdk.ExecutionSample` e eventos relacionados. O efeito prático: menos amostras rejeitadas/corrompidas em flame graphs construídos a partir de recordings JFR, e menor risco de crash ao manter profiling contínuo em produção.

### 11.3 JEP 520 — Method Timing & Tracing (entregue, JDK 25)

Antes deste JEP, responder "quantas vezes este método foi chamado, com que distribuição de latência" exigia um custom event manual em cada call site, um agente de bytecode de terceiros (Byteman, BTrace), ou um profiling completo — nenhuma opção nativa do JFR permitia mirar um método específico por padrão de nome, sob demanda, sem alterar código-fonte.

JEP 520 adiciona instrumentação de bytecode, dirigida por configuração JFR (via `.jfc` ou `jcmd JFR.configure`), que insere probes de entrada/saída em métodos selecionados por padrão de classe/método, emitindo duas famílias de eventos: `jdk.MethodTrace` (evento por invocação — entrada, saída, duração) e `jdk.MethodTiming` (estatísticas agregadas de timing por método). `[verificar: chaves exatas de configuração e sintaxe de filtro — conferir contra `jfr metadata` e a documentação da build antes de uso]`.

O custo é proporcional à frequência de chamada dos métodos instrumentados: cada invocação casada paga o entry/exit instrumentado mais a emissão do evento. É uma ferramenta de **triagem pontual e de curta duração** — o equivalente nativo de "coloque um cronômetro neste método específico por 60 segundos, sem redeploy" — não uma configuração para deixar ligada de forma ampla e permanente em produção. Aplicar esse recurso a um método de alta frequência sem escopo estreito é a mesma classe de erro do Anti-pattern 2 (seção 9): instrumentação correta, alcance errado.

> **Insight:** os três JEPs endereçam o mesmo problema de fundo por ângulos diferentes: 509 corrige *o que* é medido (CPU real vs. relógio); 518 corrige *como* a amostra é coletada (cooperativo vs. assíncrono); 520 corrige *o quê* pode ser medido sem instrumentação manual (qualquer método, por padrão de nome). Nenhum substitui async-profiler ou custom events — eles reduzem o custo e o risco de fazer, com ferramentas nativas do JDK, o que antes exigia um agente externo ou um evento escrito à mão.

---

## 12. Exercícios

**Básico**

1. Por que `event.commit()` tem overhead quase zero quando o evento está desabilitado?
2. Qual é a diferença fundamental entre `RecordingStream` e `RecordingFile` — em que momento da investigação cada um se aplica?

**Intermediário**

3. Um pipeline lê `event.get("duration", 0)` no nível raiz de cada evento `jdk.GarbageCollection` exportado via `jfr print --json`, divide por `1e6` e sempre obtém `0.0 ms`. Aponte os dois erros independentes.
4. Por que `-XX:StartFlightRecording=settings=continuous,duration=0,...` impede a JVM de subir? O que você deveria escrever para obter profiling contínuo de fato?
5. Uma thread esperando por uma conexão em um pool estilo HikariCP aparece em qual evento — `jdk.JavaMonitorEnter`, `jdk.JavaMonitorWait` ou `jdk.ThreadPark`? Justifique pelo mecanismo, não pelo nome.

**Avançado**

6. O que aconteceria com a acurácia de um profile coletado com JEP 509 (CPU-Time Profiling) em um host com CPU quota de cgroups fortemente estrangulada (CFS throttling)? A técnica ajuda ou tem uma limitação nesse cenário específico?
7. O que exatamente muda, em termos de *onde* o stack walk acontece, entre o sampling assíncrono clássico e o Cooperative Sampling (JEP 518)? Por que essa mudança reduz tanto bias quanto risco de crash ao mesmo tempo?
8. Você precisa usar Method Timing & Tracing (JEP 520) para medir a latência de um único método suspeito, em produção, por 60 segundos. Que cuidado de escopo evita que isso vire um segundo incidente de overhead?

<details>
<summary>Gabarito</summary>

1. `commit()` verifica, como primeira instrução, um flag por tipo de evento mantido pela JVM. Se o evento está desabilitado, o método retorna imediatamente sem nenhuma escrita — um único branch previsível pelo processador, já que "desabilitado" é o estado comum em produção sem profiling ativo.

2. `RecordingStream` conecta-se ao JFR em execução na JVM atual e entrega eventos via callback à medida que ocorrem — não há arquivo `.jfr` completo em nenhum momento. Serve para monitoramento em tempo real e alertas. `RecordingFile` lê um arquivo `.jfr` já fechado, sequencialmente — serve para investigação post-mortem, depois que o incidente já aconteceu e um dump foi coletado.

3. Primeiro erro: o campo não está no nível raiz do evento — está aninhado sob a chave `"values"`. Segundo erro, independente do primeiro: mesmo corrigido o caminho, o campo de duração vem como string ISO-8601 (ex.: `"PT0.015927S"`), não como número de nanossegundos — dividir a string por `1e6` é erro de tipo. Os dois precisam ser corrigidos juntos; corrigir só um ainda produz `0.0` ou uma exceção.

4. `continuous` não é um settings profile que o JDK distribui (só existem `default.jfc` e `profile.jfc`), e `duration=0` não é um valor de duração aceito — a combinação impede a inicialização da JVM. Profiling contínuo de fato se obtém omitindo `duration` inteiramente (a gravação roda indefinidamente) e limitando retenção com `maxsize`/`maxage`, opcionalmente com um `.jfc` customizado para overhead reduzido.

5. `jdk.ThreadPark`. Pools de conexão modernos (HikariCP incluso) implementam a espera por um recurso disponível via `LockSupport.park()`/`parkNanos()`, não via `synchronized` (que geraria `JavaMonitorEnter`, estado `BLOCKED`) nem via `Object.wait()` (que geraria `JavaMonitorWait`). O estado da thread parqueada é `TIMED_WAITING`, consistente com `ThreadPark`.

6. CPU-Time Profiling mede tempo de CPU **efetivamente executado** pela thread — sob CFS throttling, o tempo em que a thread está pronta mas impedida de rodar pela quota não conta como tempo de CPU consumido, então o profile continua correto sobre o que ele mede (onde a CPU *disponível* foi gasta). A limitação é outra: throttling em si não aparece nesse profile — ele não é uma ferramenta para diagnosticar throttling, é complementar a métricas de cgroups (`nr_throttled`, `throttled_usec`) cobertas no Pilar 7.

7. No sampling assíncrono clássico, o stack walk acontece **fora** da thread alvo, dentro de um signal handler, sobre o estado exato em que a thread foi interrompida — que pode ser um estado intermediário inconsistente (pilha em mutação). No Cooperative Sampling, o stack walk acontece **dentro** da própria thread alvo, em um ponto que ela mesma alcança quando está segura para isso — eliminando a possibilidade de caminhar uma pilha inconsistente (reduz risco de crash) e deixando de descartar/enviesar amostras de threads que nunca estavam num estado seguro no instante exato da interrupção assíncrona (reduz bias).

8. Restringir o filtro de método ao nome de classe e assinatura exatos do método suspeito (não um padrão amplo que casa com uma família de métodos), manter a janela de tempo curta (os 60 segundos do enunciado, não deixar ligado), e confirmar antes — via `jfr summary` ou conhecimento da taxa de chamada — que aquele método específico não é chamado em volume alto o suficiente para o overhead de entry/exit instrumentado se tornar visível no SLO. É o mesmo raciocínio do Anti-pattern 2: a ferramenta certa aplicada sem escopo vira o próprio incidente.

</details>

---

## 13. Resumo Executivo

- Custom events JFR (`extends Event`) têm overhead ≈0 quando desabilitados porque `commit()` checa um flag por tipo de evento como primeira instrução; usar `isEnabled()` antes de instanciar evita até a alocação do objeto em hot paths.
- `RecordingStream` processa eventos em tempo real via callback sem gerar arquivo; `RecordingFile` lê um `.jfr` já gravado para análise offline — servem a momentos diferentes da investigação, não são intercambiáveis.
- O evento de sub-fases finas de pausa G1 chama-se `jdk.GCPhasePauseLevel3` (não `GCPauseL3`); os campos de duração de `jdk.GarbageCollection` são `sumOfPauses` e `longestPause` — não existe campo `pause`.
- Os eventos corretos de alocação de TLAB são `jdk.ObjectAllocationInNewTLAB` e `jdk.ObjectAllocationOutsideTLAB`.
- Contenção tem três canais distintos e não intercambiáveis: `synchronized` bloqueado → `jdk.JavaMonitorEnter`; `Object.wait()` → `jdk.JavaMonitorWait`; espera em `j.u.c.`/pools de conexão (via `LockSupport.park()`) → `jdk.ThreadPark`. Os três têm threshold default de 10 ms em `profile.jfc` (20 ms em `default.jfc`).
- Não existe settings profile chamado `continuous` no JDK — apenas `default.jfc` e `profile.jfc`. Profiling contínuo de produção se obtém omitindo `duration` e limitando retenção por `maxsize`/`maxage`, ou autorando um `.jfc` próprio de overhead reduzido.
- JDK 25 trouxe três avanços concretos em JFR: CPU-Time Profiling (JEP 509, experimental, Linux) mede tempo de CPU real por thread via temporizador POSIX em vez de wall-clock; Cooperative Sampling (JEP 518, entregue) troca unwind assíncrono via sinal por stack walking feito pela própria thread, reduzindo bias e risco de crash; Method Timing & Tracing (JEP 520, entregue) instrumenta bytecode para traçar/medir métodos específicos sob demanda, com custo alto se aplicado amplamente.
- Todo nome de evento ou campo deve ser conferido contra `jfr metadata` antes de entrar em código de produção — `enable()` de um nome inexistente falha silenciosamente, sem exceção.

---

## 14. Próximo Módulo

O Módulo 2.6.2 — **Async-Profiler Avançado** — muda de ferramenta, não de objetivo: onde este módulo instrumentou a própria aplicação e explorou o sampling nativo do JFR (incluindo as mudanças do JDK 25 na seção 11), o próximo cobre `async-profiler`, que usa `perf_events` do Linux para amostrar CPU, alocação e locks com uma superfície de coleta diferente — incluindo frames nativos que o JFR sozinho não expõe. A comparação entre o sampling cooperativo do JEP 518 (interno ao JFR) e o modelo de coleta do async-profiler (`ctimer`, `fdtransfer` em container) é retomada explicitamente lá, junto com o modo `cpu` do async-profiler como segunda fonte de verdade para validar um profile de CPU-Time Profiling (JEP 509) antes de agir sobre ele.

### Leitura adicional canônica

- **JEP 328** — Flight Recorder (JDK 11) — especificação original do JFR open-source.
- **JEP 349** — JFR Event Streaming (JDK 14) — especificação da Streaming API.
- **JEP 509** — JFR CPU-Time Profiling (JDK 25, experimental) — fonte primária para a mecânica descrita na seção 11.1.
- **JEP 518** — JFR Cooperative Sampling (JDK 25) — fonte primária para a seção 11.2.
- **JEP 520** — JFR Method Timing and Tracing (JDK 25) — fonte primária para a seção 11.3.
- **OpenJDK source, `src/hotspot/share/jfr/`** — implementação C++ do buffer ring e do event system, para quem quiser ir além do modelo mental desta seção.
- **Marcus Hirt** — material de JDK Mission Control sobre análise de Flight Recorder — leitura complementar para quem for usar JMC em vez de `jfr` CLI no dia a dia.

---

## Changelog da Reescrita

Correções aplicadas nesta reescrita, com a severidade do achado original (relatório de auditoria, `reviews/2.6.1.md`):

- **Bloqueante — tema central ausente.** O módulo não mencionava JEP 509, 518 ou 520 — o pilar/nível/módulo exato para cobri-los. Adicionada a seção 11 (Deep Dive) dedicada aos três, com tabela comparativa, mecanismo, status exato e limitações de cada um, mais referências cruzadas nas seções 1, 6 e 14.
- **Bloqueante — nome de evento inventado.** `jdk.GCPauseL3` substituído por `jdk.GCPhasePauseLevel3` em todas as ocorrências (tabela de eventos, exemplo de Streaming API, `.jfc` de exemplo).
- **Bloqueante — campo inexistente.** `jdk.GarbageCollection.getDuration("pause")` substituído por `sumOfPauses`/`longestPause` no exemplo de `RecordingFile` e no pipeline Python; explicitada a distinção entre `getDuration()` (eventos begin/end simples) e `getDuration("campo")` (campos nomeados de duração).
- **Bloqueante — nomes de evento de alocação errados.** `jdk.AllocationInNewTLAB`/`OutsideTLAB` corrigidos para `jdk.ObjectAllocationInNewTLAB`/`OutsideTLAB` na tabela de eventos.
- **Bloqueante — comando de tuning que impede o boot da JVM.** `settings=continuous,duration=0` removido; substituído por explicação de que não existe profile "continuous" (só `default.jfc`/`profile.jfc`) e pelo padrão correto (`duration` omitido + `maxsize`/`maxage`, ou `.jfc` próprio).
- **Bloqueante — pipeline Python sempre retornava 0.0 ms.** Corrigido o caminho do campo (aninhado em `values`) e o tipo (string ISO-8601, com parser dedicado `iso8601_to_ms`), mais uma asserção de sanidade que aborta se nenhum evento for extraído.
- **Bloqueante — lab não compilava e lançava exceção.** Removida a instrução `--enable-preview --release 21` (o código não usa preview features); corrigidos os três `printf` com `%.1f` sobre valores `long` de `Duration.toMillis()` para `%d`.
- **Bloqueante/Importante — tabela de eventos incompleta e mapeamento errado.** Adicionado `jdk.JavaMonitorEnter` (ausente); corrigido o mapeamento de espera por connection pool de `jdk.JavaMonitorWait` para `jdk.ThreadPark`, com explicação do mecanismo (`LockSupport.park()` vs. `synchronized`/`Object.wait()`) e reforço no caso real da seção 8.
- **Importante — casos reais sem citação.** Os dois "war stories" do módulo original foram rotulados explicitamente como "caso composto para fins didáticos, baseado em padrões recorrentes", e o primeiro foi reescrito seguindo a estrutura sintoma → hipótese → medição → causa raiz → solução → impacto medido → lição metodológica.
- **Estrutural — template de 11 seções.** Migração completa para as 14 seções da Camada 6: cabeçalho com pré-requisitos/tempo/pilar/nível/baseline, objetivos de aprendizagem, checkpoints intermediários, Ferramentas e Instrumentação e Metodologia Prática separadas (antes fundidas), Checklist Operacional, Deep Dive dedicado ao tema ausente, Resumo Executivo e Próximo Módulo com leitura canônica.
- **Refinamento — callouts.** Adotados os callouts padronizados sem emoji (`Armadilha`, `Insight`, `Medido`, `Específico de versão`, `Checkpoint`) no lugar de texto corrido sem marcação.
