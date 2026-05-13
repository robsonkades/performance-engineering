# Módulo 2.6.1 — JFR Avançado

## 1. Motivação

Os módulos anteriores usaram JFR como receptor passivo de eventos. Mas JFR tem capacidades de produção que vão muito além: **custom events** com zero overhead em produção quando desabilitados, **Streaming API** para alertas em tempo real sem gerar arquivos, e análise programática de repositórios JFR para construir ferramentas de observabilidade customizadas.

Este módulo transforma você de consumidor de JFR em produtor — você define seus próprios eventos e constrói pipelines de análise em cima do framework.

---

## 2. Modelo Mental

```
JFR Architecture:

  Código Java          JVM Internals         Consumidores
  ┌─────────────┐    ┌───────────────────┐   ┌──────────────────┐
  │ @Event      │    │ Built-in Events   │   │ JFR File (.jfr)  │
  │ subclasses  │───►│ GC, JIT, Thread,  │──►│ JMC, jfr CLI     │
  │             │    │ Class Loading...  │   │                  │
  │ event.begin()│   └───────────────────┘   │ Streaming API    │
  │ event.end() │    ┌───────────────────┐   │ → callbacks em   │
  │ event.commit│───►│ Thread-local      │   │   tempo real     │
  └─────────────┘    │ Chunk Buffer      │   │                  │
                     │ (5-30 ms de dados)│   │ RecordingFile    │
                     │  → Global Buffer  │   │ (análise offline)│
                     └───────────────────┘   └──────────────────┘
```

**Design key:** JFR usa buffers circulares por thread. O evento é escrito localmente sem sincronização, depois copiado para o buffer global periodicamente. Se a gravação está desabilitada, o `commit()` é um no-op — overhead ≈ zero.

---

## 3. Mecânica Interna

### 3.1 Custom Events: ciclo de vida

```java
import jdk.jfr.*;

@Name("com.empresa.HttpRequest")           // nome qualificado do evento
@Label("HTTP Request")                     // nome legível para JMC
@Description("Rastreamento de requisição HTTP")
@Category({"Application", "HTTP"})        // hierarquia de categorias
@StackTrace(false)                         // desativar stack trace (overhead)
@Period("1 s")                            // para eventos periódicos
public class HttpRequestEvent extends jdk.jfr.Event {
    
    @Label("HTTP Method")
    String method;
    
    @Label("URL Path")
    @Relational                            // cria link entre eventos relacionados
    String path;
    
    @Label("Status Code")
    int statusCode;
    
    @Label("Duration ms")
    @DataAmount                            // hint para JMC formatar como dado
    long durationMs;
    
    @Label("Request Size")
    @DataAmount(DataAmount.BYTES)
    long requestBytes;
}
```

### 3.2 Usando Custom Events de forma segura

```java
// Padrão correto para eventos de duração:
HttpRequestEvent event = new HttpRequestEvent();
event.begin();  // marca início (lê clock)
try {
    result = processRequest(request);
    event.statusCode = result.status();
    event.method = request.method();
    event.path = request.path();
} finally {
    event.durationMs = // calculado pelo begin/end
    event.end();       // marca fim
    event.commit();    // escreve no buffer (no-op se JFR desabilitado)
}

// Verificação de habilitação para evitar criar o objeto se JFR está off:
if (HttpRequestEvent.isEnabled()) {
    HttpRequestEvent event = new HttpRequestEvent();
    // ...
}
```

**Performance:** `isEnabled()` é uma leitura de campo volatile — ~1 ciclo. `commit()` sem JFR ativo: ~5-10 ns. Com JFR ativo: ~50-200 ns dependendo de stack trace e campos.

### 3.3 Streaming API (JDK 14+)

```java
import jdk.jfr.consumer.RecordingStream;

// Análise em tempo real sem arquivo temporário:
try (RecordingStream rs = new RecordingStream()) {
    // Habilitar eventos específicos
    rs.enable("jdk.GCPauseL3").withThreshold(Duration.ofMillis(10));
    rs.enable("jdk.CPULoad").withPeriod(Duration.ofSeconds(1));
    rs.enable("com.empresa.HttpRequest");
    
    // Registrar handlers
    rs.onEvent("jdk.GCPauseL3", event -> {
        double pause = event.getDuration("pause").toMillis();
        if (pause > 100) {
            alerting.fire("GC pause: " + pause + "ms");
        }
    });
    
    rs.onEvent("jdk.CPULoad", event -> {
        double jvmUser = event.getFloat("jvmUser");
        metrics.gauge("cpu.jvm_user", jvmUser);
    });
    
    rs.onEvent("com.empresa.HttpRequest", event -> {
        metrics.histogram("http.duration", event.getLong("durationMs"));
    });
    
    rs.startAsync();  // non-blocking — processa em background
    
    // Ou: rs.start() — blocking, processa até rs.close()
}
```

### 3.4 RecordingFile: análise offline de arquivos .jfr

```java
import jdk.jfr.consumer.RecordingFile;

// Análise programática de arquivo .jfr existente:
try (RecordingFile file = new RecordingFile(Path.of("recording.jfr"))) {
    while (file.hasMoreEvents()) {
        RecordedEvent event = file.readEvent();
        
        String type = event.getEventType().getName();
        Duration duration = event.getDuration();
        
        if (type.equals("jdk.GarbageCollection")) {
            String cause = event.getString("cause");
            long pauseMs = event.getDuration("pause").toMillis();
            System.out.printf("GC [%s] pause=%d ms%n", cause, pauseMs);
        }
    }
}
```

### 3.5 Configuração via Profiles

```xml
<!-- custom-profile.jfc (Java Flight Configuration) -->
<configuration version="2.0" label="Custom Profile">
    <event name="jdk.GCPauseL3">
        <setting name="enabled">true</setting>
        <setting name="threshold">10 ms</setting>
    </event>
    
    <event name="jdk.JavaMonitorWait">
        <setting name="enabled">true</setting>
        <setting name="threshold">100 ms</setting>
    </event>
    
    <event name="com.empresa.HttpRequest">
        <setting name="enabled">true</setting>
        <setting name="stackTrace">false</setting>
    </event>
</configuration>
```

```bash
# Usar profile customizado:
java -XX:StartFlightRecording=filename=app.jfr,settings=custom-profile.jfc App

# Ou mudar em runtime via jcmd:
jcmd <pid> JFR.configure stackdepth=128
jcmd <pid> JFR.start settings=custom-profile.jfc duration=60s filename=app.jfr
```

---

## 4. Observar

### Inspeção de eventos disponíveis

```bash
# Listar todos os tipos de eventos disponíveis:
jfr metadata recording.jfr | head -100

# Resumo de eventos no arquivo:
jfr summary recording.jfr

# Imprimir eventos específicos:
jfr print --events jdk.GarbageCollection recording.jfr
jfr print --events jdk.CPULoad --json recording.jfr | python -m json.tool
```

### Eventos JFR críticos por categoria

| Categoria | Eventos Chave |
|-----------|---------------|
| GC | `jdk.GarbageCollection`, `jdk.GCPauseL3`, `jdk.PromoteObjectOutsidePLAB` |
| Compilação JIT | `jdk.Compilation`, `jdk.CompilerInlining`, `jdk.Deoptimization` |
| Threads | `jdk.ThreadStart`, `jdk.ThreadPark`, `jdk.JavaMonitorWait` |
| I/O | `jdk.FileWrite`, `jdk.SocketRead`, `jdk.SocketWrite` |
| Memória | `jdk.AllocationInNewTLAB`, `jdk.AllocationOutsideTLAB` |
| Classes | `jdk.ClassLoad`, `jdk.ClassDefine` |

---

## 5. Medir

### Pipeline de análise: latência de GC por causa

```python
#!/usr/bin/env python3
"""Analisa arquivo JFR para distribuição de pause por causa de GC"""
import subprocess
import json
from collections import defaultdict
import statistics

def analyze_gc_pauses(jfr_file: str):
    # Usar CLI jfr para exportar como JSON
    result = subprocess.run(
        ["jfr", "print", "--events", "jdk.GarbageCollection", "--json", jfr_file],
        capture_output=True, text=True
    )
    
    data = json.loads(result.stdout)
    pauses_by_cause = defaultdict(list)
    
    for event in data.get("recording", {}).get("events", []):
        if event.get("type") == "jdk.GarbageCollection":
            values = event.get("values", {})
            cause = values.get("cause", "Unknown")
            # Duration em nanosegundos
            duration_ms = event.get("duration", 0) / 1e6
            pauses_by_cause[cause].append(duration_ms)
    
    print(f"{'Causa':<30} {'Count':>6} {'P50':>8} {'P95':>8} {'P99':>8} {'Max':>8}")
    print("-" * 72)
    
    for cause, pauses in sorted(pauses_by_cause.items()):
        sorted_p = sorted(pauses)
        n = len(sorted_p)
        p50 = sorted_p[int(n * 0.50)]
        p95 = sorted_p[int(n * 0.95)]
        p99 = sorted_p[int(n * 0.99)]
        mx  = sorted_p[-1]
        print(f"{cause:<30} {n:>6} {p50:>7.1f}ms {p95:>7.1f}ms {p99:>7.1f}ms {mx:>7.1f}ms")

if __name__ == "__main__":
    import sys
    analyze_gc_pauses(sys.argv[1] if len(sys.argv) > 1 else "recording.jfr")
```

---

## 6. Tuning

### Reduzir overhead do JFR em produção

```bash
# Profile "continuous" tem muito overhead menor que "default" ou "profile":
-XX:StartFlightRecording=settings=continuous,duration=0,\
    maxsize=512m,filename=continuous.jfr

# Desativar stack traces para eventos de alta frequência:
# Editar .jfc e setar stackTrace=false nos eventos hot
```

### Repositório circular para produção (dump on alert)

```java
// Manter JFR rodando sempre, mas só salvar em disk quando alertado:
Recording recording = new Recording();
recording.setMaxSize(512 * 1024 * 1024);  // 512 MB buffer circular
recording.setToDisk(false);               // APENAS em memória!
recording.start();

// Quando alerta dispara (ex: P99 > 500ms):
recording.dump(Path.of("incident-" + Instant.now() + ".jfr"));
// Contém os últimos N minutos de dados (quanto caber em 512 MB)
```

### JFR como replace de APM agents

```java
// Streaming API para exportar métricas em tempo real para Prometheus:
try (RecordingStream rs = new RecordingStream()) {
    rs.enable("jdk.CPULoad").withPeriod(Duration.ofSeconds(10));
    rs.enable("jdk.GCHeapSummary").withPeriod(Duration.ofSeconds(10));
    rs.enable("jdk.JavaMonitorWait").withThreshold(Duration.ofMillis(10));
    
    rs.onEvent("jdk.CPULoad", event -> {
        prometheusRegistry.gauge("jvm_cpu_user").set(event.getFloat("jvmUser"));
    });
    
    rs.onEvent("jdk.GCHeapSummary", event -> {
        prometheusRegistry.gauge("jvm_heap_used_bytes")
            .set(event.getLong("heapUsed"));
    });
    
    rs.startAsync();
}
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Criar evento sem verificar isEnabled()

```java
// INEFICIENTE: cria objeto mesmo quando JFR está off
HttpRequestEvent event = new HttpRequestEvent();
event.begin();
// ...
event.commit();

// EFICIENTE: zero alocação quando JFR está desabilitado
if (HttpRequestEvent.isEnabled()) {
    HttpRequestEvent event = new HttpRequestEvent();
    event.begin();
    // ...
    event.commit();
}
```

### Anti-pattern 2: Gravar stack trace em eventos de alta frequência

```java
// Evento disparado 1M/seg com stack trace de 20 frames:
// 1M × (20 frames × 8 bytes) = 160 MB/seg no buffer JFR!
@StackTrace(true)  // PERIGOSO para eventos frequentes
class HighFrequencyEvent extends Event {}

// Fix: @StackTrace(false) ou threshold alto para limitar volume
```

### Anti-pattern 3: Não usar threshold em eventos de duração

```java
// Sem threshold: registra TODA chamada, mesmo as rápidas (< 1 ms)
rs.enable("jdk.SocketRead");  // registra milhões de eventos pequenos

// Com threshold: registra apenas o que interessa
rs.enable("jdk.SocketRead").withThreshold(Duration.ofMillis(10));
```

### Anti-pattern 4: Usar RecordingStream bloqueante no thread principal

```java
// ERRADO: bloqueia a thread que chamar start()
recordingStream.start();  // nunca retorna!

// CORRETO: sempre usar startAsync() ou thread separada
recordingStream.startAsync();
// ou: new Thread(recordingStream::start, "jfr-consumer").start();
```

---

## 8. War Stories

### "JFR revelou o bug que 3 semanas de logs não conseguiram"

Um sistema de pagamentos tinha latência esporádica de 5+ segundos sem nenhum padrão visível nos logs. JFR com Recording contínuo (512 MB circular) foi habilitado. Na próxima ocorrência, o dump foi coletado.

Análise revelou: `jdk.JavaMonitorWait` de 4.8 segundos em `DatabasePool.getConnection()` — exatamente durante um pico de GC. O GC pause havia liberado memória de um thread que segurava conexão de banco, mas o monitor não era sinalizado corretamente. Sem JFR, os logs só mostravam "request timeout" sem contexto.

### "Overhead de JFR em produção era zero — até habilitar stack traces"

Uma startup rodava JFR continuamente em produção (modo continuous) sem problemas por 6 meses. Durante um incidente, um engenheiro habilitou eventos de I/O com stack trace para diagnosticar. O overhead do JFR subiu de 0.1% para 8% de CPU — quebrou o SLA de latência e criou um segundo incidente.

Lição: nunca habilitar stack traces em eventos de alta frequência em produção sem primeiro medir o volume. Usar threshold alto (≥ 100 ms) quando stack trace for necessário.

---

## 9. Lab Prático

```java
import jdk.jfr.*;
import jdk.jfr.consumer.*;
import java.io.IOException;
import java.nio.file.*;
import java.time.*;
import java.util.*;
import java.util.concurrent.*;

/**
 * Lab: JFR Custom Events + Streaming API
 *
 * Compile: javac --enable-preview --release 21 JFRLab.java
 * Run:     java  --enable-preview JFRLab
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
            
            // Simula trabalho variável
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
        
        CountDownLatch done = new CountDownLatch(1);
        
        try (RecordingStream rs = new RecordingStream()) {
            rs.enable("lab.WorkItem");
            rs.enable("jdk.GCHeapSummary").withPeriod(Duration.ofSeconds(2));
            
            rs.onEvent("lab.WorkItem", event -> {
                stats.merge("total", 1L, Long::sum);
                if (event.getBoolean("success")) {
                    stats.merge("success", 1L, Long::sum);
                } else {
                    stats.merge("failed", 1L, Long::sum);
                }
                stats.merge("totalBytes", event.getLong("itemSizeBytes"), Long::sum);
            });
            
            rs.onEvent("jdk.GCHeapSummary", event -> {
                long heapUsedMB = event.getLong("heapUsed") / (1024 * 1024);
                System.out.printf("  [JFR] Heap used: %d MB%n", heapUsedMB);
            });
            
            rs.startAsync();
            
            // Processar itens com JFR streaming ativo
            processItems(50);
            
            // Aguardar flush dos eventos
            Thread.sleep(500);
        }
        
        System.out.printf("Total: %d, Sucesso: %d, Falha: %d, Bytes: %,.0f KB%n",
            stats.get("total"), stats.get("success"), stats.get("failed"),
            stats.get("totalBytes") / 1024.0);
    }
    
    // ── Arquivo JFR: gravar e analisar ────────────────────────────────────
    static void runWithFile() throws Exception {
        System.out.println("\n=== JFR File: gravar e analisar ===");
        
        Path jfrFile = Path.of("lab-recording.jfr");
        
        // Gravar
        jdk.jfr.Recording recording = new jdk.jfr.Recording();
        recording.enable("lab.WorkItem");
        recording.setDestination(jfrFile);
        recording.start();
        
        processItems(30);
        
        recording.stop();
        recording.close();
        
        System.out.println("Arquivo JFR gravado: " + jfrFile.toAbsolutePath());
        
        // Analisar
        List<Duration> durations = new ArrayList<>();
        int totalEvents = 0;
        
        try (RecordingFile rf = new RecordingFile(jfrFile)) {
            while (rf.hasMoreEvents()) {
                RecordedEvent event = rf.readEvent();
                if (event.getEventType().getName().equals("lab.WorkItem")) {
                    durations.add(event.getDuration());
                    totalEvents++;
                }
            }
        }
        
        durations.sort(Comparator.naturalOrder());
        System.out.printf("Eventos analisados: %d%n", totalEvents);
        if (!durations.isEmpty()) {
            int n = durations.size();
            System.out.printf("P50 duration: %.1f ms%n", 
                durations.get(n / 2).toMillis());
            System.out.printf("P95 duration: %.1f ms%n", 
                durations.get((int)(n * 0.95)).toMillis());
            System.out.printf("Max duration: %.1f ms%n", 
                durations.get(n - 1).toMillis());
        }
        
        // Cleanup
        Files.deleteIfExists(jfrFile);
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== JFR Avançado Lab ===\n");
        
        runWithStreaming();
        runWithFile();
        
        System.out.println("\n✓ Lab concluído.");
        System.out.println("\nPróximos passos:");
        System.out.println("  - Adicionar threshold: rs.enable(\"lab.WorkItem\").withThreshold(Duration.ofMillis(20))");
        System.out.println("  - Visualizar no JMC: java -XX:StartFlightRecording=filename=out.jfr JFRLab");
        System.out.println("  - Exportar para Prometheus com RecordingStream + Micrometer");
    }
}
```

---

## 10. Leitura Canônica

- **JEP 328** — Flight Recorder (JDK 11) — spec original do JFR open-source
- **JEP 349** — JFR Event Streaming (JDK 14) — Streaming API spec
- **OpenJDK: src/hotspot/share/jfr/** — implementação C++ do buffer ring e event system
- **Marcus Hirt** — "Mission Control: Flight Recorder Analysis" — demos práticos com JMC

---

## 11. Auto-Avaliação

1. Por que `event.commit()` tem overhead quase zero quando JFR está desabilitado?
2. Qual é a diferença entre `RecordingStream` e `RecordingFile`?
3. Por que você deve usar `isEnabled()` antes de criar um evento customizado?
4. O que acontece com dados antigos quando o buffer circular de 512 MB está cheio?
5. Quais são os riscos de habilitar stack trace em eventos de alta frequência?

<details>
<summary>Gabarito</summary>

1. Quando JFR está desabilitado, a JVM seta um flag por tipo de evento. `commit()` verifica esse flag como primeira instrução — se false, retorna imediatamente sem nenhuma escrita. É otimizado como branch prediction-friendly: o estado "desabilitado" é o caso normal em produção sem JFR.

2. `RecordingStream` conecta ao JFR em tempo real na JVM atual e processa eventos via callbacks — sem arquivo, em memória. `RecordingFile` lê um arquivo `.jfr` já gravado offline, permitindo análise após o fato. O primeiro é para monitoramento em tempo real; o segundo é para investigação post-mortem.

3. `isEnabled()` custa ~1 ciclo (leitura volatile). Criar o objeto Event (mesmo que depois não seja commitado) tem overhead de alocação ~50-100 bytes. Em eventos de alta frequência (milhões/seg), isso pode gerar pressão de GC significativa desnecessariamente.

4. Os dados mais antigos são sobrescritos (buffer circular). O tamanho do buffer determina o "histórico" disponível para dump. Um dump de 512 MB contém os últimos N minutos de dados dependendo da taxa de geração de eventos.

5. Stack trace = capturar e serializar N frames por evento. Para eventos de 1M/seg com stack de 20 frames, isso é 160 MB/seg de dados. O overhead de CPU para serializar os frames pode subir de 0.1% para 5-10% — degradando latência em produção. Além disso, o buffer enche rapidamente, causando perda de eventos ou overhead de I/O se configured to disk.

</details>
