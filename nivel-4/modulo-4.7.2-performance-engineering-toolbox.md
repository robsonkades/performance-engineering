# Módulo 4.7.2 — Performance Engineering Toolbox: Montando o Arsenal Completo

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Selecionar a ferramenta certa para cada categoria de problema de performance
- Combinar ferramentas em pipelines de diagnóstico eficazes
- Automatizar coleta e análise com scripts de produção
- Montar um ambiente local de profiling profissional
- Construir um dashboard de alertas cobrindo o ciclo completo (desenvolvimento → produção)

**Pré-requisitos:** Todos os módulos 4.1–4.7.1 (o toolbox é síntese de todo o Nível 4)

---

## 2. O Mapa Completo de Ferramentas

### Taxonomia por camada e objetivo

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PERFORMANCE ENGINEERING TOOLBOX                       │
├──────────────┬──────────────────────────────────────────────────────────┤
│  CAMADA      │  FERRAMENTAS (por objetivo)                               │
├──────────────┼──────────────────────────────────────────────────────────┤
│ OBSERVAÇÃO   │  JFR, async-profiler, JVisualVM, Mission Control         │
│ (O que       │  Prometheus + Grafana, Jaeger/Tempo, OpenTelemetry       │
│  acontece?)  │  jstack, jmap, jcmd                                      │
├──────────────┼──────────────────────────────────────────────────────────┤
│ MEDIÇÃO      │  JMH (microbenchmarks), Gatling/k6 (carga)              │
│ (Quanto      │  HDR Histogram, wrk2, Locust                             │
│  demora?)    │  perf (Linux), VTune (Intel), perfasm                    │
├──────────────┼──────────────────────────────────────────────────────────┤
│ DIAGNÓSTICO  │  GC Easy (análise de logs), GCViewer                    │
│ (Por que     │  Eclipse MAT, HeapHero (heap dumps)                      │
│  é lento?)   │  IntelliJ Async Profiler plugin, YourKit, JProfiler     │
├──────────────┼──────────────────────────────────────────────────────────┤
│ TESTE        │  Gatling (Scala DSL), k6 (JS), Artillery                │
│ (Aguenta     │  Locust (Python), JMeter (XML)                           │
│  a carga?)   │  Chaos Engineering: Chaos Monkey, Toxiproxy             │
├──────────────┼──────────────────────────────────────────────────────────┤
│ ANÁLISE      │  GraalVM Heap Visualizer, JMH Visualizer                │
│ ESTÁTICA     │  SpotBugs + FindSecBugs, PMD, Checkstyle               │
│              │  SonarQube (Performance profile)                         │
├──────────────┼──────────────────────────────────────────────────────────┤
│ AUTOMAÇÃO    │  Scripts Python (este módulo), Ansible playbooks         │
│              │  Prometheus Alertmanager, PagerDuty                      │
│              │  GitHub Actions (performance gates)                      │
└──────────────┴──────────────────────────────────────────────────────────┘
```

---

## 3. Ferramentas de Observação: Uso Avançado

### 3.1 JFR + jcmd: Coleta Cirúrgica em Produção

```java
// JfrProductionCollector.java — coleta targeted sem overhead visível

import jdk.jfr.*;
import jdk.jfr.consumer.*;
import java.io.*;
import java.nio.file.*;
import java.time.*;
import java.util.*;
import java.util.concurrent.*;

public class JfrProductionCollector {

    // Perfis pré-configurados para diferentes problemas
    public enum Profile {
        // Para problemas de latência (overhead: ~1%)
        LATENCY("""
            jdk.GarbageCollection#enabled=true
            jdk.GCHeapSummary#enabled=true
            jdk.SafepointBegin#enabled=true
            jdk.SafepointEnd#enabled=true
            jdk.ThreadPark#enabled=true threshold=10ms
            jdk.JavaMonitorWait#enabled=true threshold=10ms
            jdk.SocketRead#enabled=true threshold=10ms
            jdk.SocketWrite#enabled=true threshold=10ms
            jdk.FileRead#enabled=true threshold=10ms
            """),

        // Para problemas de CPU (overhead: ~2-3%)
        CPU_PROFILING("""
            jdk.CPUSample#enabled=true period=10ms
            jdk.MethodSample#enabled=true period=10ms
            jdk.ThreadCPULoad#enabled=true period=1s
            jdk.CPULoad#enabled=true period=1s
            jdk.GarbageCollection#enabled=true
            """),

        // Para vazamentos de memória (overhead: ~3-5%)
        MEMORY_LEAK("""
            jdk.OldObjectSample#enabled=true cutoff=1h
            jdk.ObjectAllocationInNewTLAB#enabled=true
            jdk.ObjectAllocationOutsideTLAB#enabled=true
            jdk.GCHeapSummary#enabled=true
            jdk.GarbageCollection#enabled=true
            jdk.HeapMetaspace#enabled=true
            """),

        // Para threading/concorrência (overhead: ~1%)
        CONCURRENCY("""
            jdk.JavaMonitorEnter#enabled=true threshold=10ms
            jdk.JavaMonitorWait#enabled=true threshold=10ms
            jdk.ThreadPark#enabled=true threshold=10ms
            jdk.VirtualThreadPinned#enabled=true
            jdk.ThreadSleep#enabled=true threshold=100ms
            jdk.ReservationCommit#enabled=false
            """);

        final String settings;
        Profile(String settings) { this.settings = settings; }
    }

    public static Path startRecording(Profile profile, Duration duration) throws Exception {
        Path output = Path.of("/tmp/jfr-" + profile.name().toLowerCase() + "-" 
            + Instant.now().getEpochSecond() + ".jfr");

        // Escrever configuração temporária
        Path configFile = Files.createTempFile("jfr-config-", ".jfc");
        Files.writeString(configFile, buildConfig(profile.settings));

        // Iniciar gravação via API programática
        Configuration config = Configuration.create(configFile);
        Recording recording = new Recording(config);
        recording.setDestination(output);
        recording.setDuration(duration);
        recording.start();

        System.out.printf("[JFR] Iniciando perfil %s por %s → %s%n", 
            profile, duration, output);

        // Aguardar conclusão em background
        ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();
        scheduler.schedule(() -> {
            try {
                recording.stop();
                System.out.printf("[JFR] Gravação concluída: %s (%.1f MB)%n", 
                    output, Files.size(output) / 1e6);
            } catch (Exception e) {
                System.err.println("[JFR] Erro ao parar gravação: " + e.getMessage());
            }
            scheduler.shutdown();
        }, duration.toMillis(), TimeUnit.MILLISECONDS);

        return output;
    }

    private static String buildConfig(String events) {
        return """
            <?xml version="1.0" encoding="UTF-8"?>
            <configuration version="2.0">
              <event name="jdk.GarbageCollection">
                <setting name="enabled">true</setting>
                <setting name="threshold">0 ms</setting>
              </event>
            """ + events + "</configuration>";
    }

    // Análise inline de um arquivo JFR
    public static void analyzeLiveRecording(Path jfrFile) throws Exception {
        Map<String, Long> eventCounts = new TreeMap<>();
        List<String> slowEvents = new ArrayList<>();

        try (RecordingFile rf = new RecordingFile(jfrFile)) {
            while (rf.hasMoreEvents()) {
                RecordedEvent event = rf.readEvent();
                String name = event.getEventType().getName();
                eventCounts.merge(name, 1L, Long::sum);

                // Detectar eventos lentos
                if (event.hasField("duration")) {
                    Duration d = event.getDuration("duration");
                    if (d.toMillis() > 100) {
                        slowEvents.add(String.format("%-50s %dms  @%s",
                            name, d.toMillis(), 
                            event.getStartTime().toString().substring(11, 23)));
                    }
                }
            }
        }

        System.out.println("\n=== SUMÁRIO JFR ===");
        System.out.println("\nTop 10 eventos por frequência:");
        eventCounts.entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .limit(10)
            .forEach(e -> System.out.printf("  %-50s %,d%n", e.getKey(), e.getValue()));

        System.out.println("\nEventos lentos (>100ms):");
        slowEvents.stream().limit(20).forEach(e -> System.out.println("  " + e));
    }
}
```

### 3.2 async-profiler: Profiling de CPU sem Safepoint Bias

```bash
#!/bin/bash
# async-profiler-toolkit.sh — automação completa do async-profiler

PROFILER="${ASYNC_PROFILER_HOME:-/opt/async-profiler}/profiler.sh"
OUTPUT_DIR="/tmp/profiler-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$OUTPUT_DIR"

function find_java_pid() {
    local app_name="$1"
    jps -l | grep "$app_name" | awk '{print $1}' | head -1
}

function profile_cpu() {
    local pid="$1"
    local duration="${2:-30}"  # segundos
    local format="${3:-flamegraph}"  # flamegraph, tree, collapsed

    echo "=== CPU Profiling: PID $pid por ${duration}s ==="

    case $format in
        flamegraph)
            "$PROFILER" -d "$duration" -f "$OUTPUT_DIR/cpu-flame.html" \
                --title "CPU Profile" \
                -e cpu \
                "$pid"
            echo "Flame graph: $OUTPUT_DIR/cpu-flame.html"
            ;;
        allocation)
            "$PROFILER" -d "$duration" -f "$OUTPUT_DIR/alloc-flame.html" \
                --title "Allocation Profile" \
                -e alloc \
                "$pid"
            echo "Allocation flame: $OUTPUT_DIR/alloc-flame.html"
            ;;
        wall)
            # Wall-clock: inclui threads bloqueadas (I/O, locks)
            "$PROFILER" -d "$duration" -f "$OUTPUT_DIR/wall-flame.html" \
                --title "Wall-Clock Profile" \
                -e wall \
                "$pid"
            echo "Wall-clock flame: $OUTPUT_DIR/wall-flame.html"
            ;;
    esac
}

function profile_lock_contention() {
    local pid="$1"
    echo "=== Lock Contention: PID $pid ==="

    "$PROFILER" -d 30 -f "$OUTPUT_DIR/locks.html" \
        --title "Lock Contention" \
        -e lock \
        --lock-threshold 1ms \
        "$pid"

    echo "Lock contention: $OUTPUT_DIR/locks.html"
}

function continuous_cpu_overhead() {
    local pid="$1"
    echo "=== Overhead contínuo de CPU ==="

    # Baseline de 10 segundos sem profiler
    local before_cpu
    before_cpu=$(ps -p "$pid" -o %cpu= | tr -d ' ')
    echo "CPU antes do profiler: ${before_cpu}%"

    # Iniciar profiler em background
    "$PROFILER" start -e cpu "$pid" &
    sleep 10

    local during_cpu
    during_cpu=$(ps -p "$pid" -o %cpu= | tr -d ' ')
    echo "CPU durante profiler: ${during_cpu}%"
    echo "Overhead: $(echo "$during_cpu - $before_cpu" | bc)%"

    "$PROFILER" stop "$pid"
}

# Uso:
# PID=$(find_java_pid "MyApp")
# profile_cpu $PID 60 flamegraph
# profile_lock_contention $PID
```

---

## 4. Ferramentas de Medição: Pipeline JMH + Gatling

### 4.1 JMH: Suite de Benchmarks Reutilizável

```java
// BenchmarkSuite.java — framework de benchmarks padronizados para o projeto

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.results.format.ResultFormatType;
import org.openjdk.jmh.runner.Runner;
import org.openjdk.jmh.runner.options.*;
import java.util.concurrent.TimeUnit;
import java.nio.file.*;
import java.time.*;
import java.util.*;

// Anotações padrão para toda a suite
@State(Scope.Benchmark)
@BenchmarkMode({Mode.AverageTime, Mode.Throughput})
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 3, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 5, timeUnit = TimeUnit.SECONDS)
@Fork(value = 2, jvmArgsAppend = {
    "-XX:+UseG1GC",
    "-Xms512m", "-Xmx512m",
    "-XX:+AlwaysPreTouch",
    "-XX:+PrintGCDateStamps"
})
public abstract class BenchmarkSuite {

    // Runner configurado para CI e desenvolvimento
    public static void runWithComparison(Class<?>... benchmarkClasses) throws Exception {
        String timestamp = LocalDateTime.now().toString().replace(":", "-").substring(0, 19);
        Path resultsDir = Path.of("benchmark-results");
        Files.createDirectories(resultsDir);
        Path outputFile = resultsDir.resolve("results-" + timestamp + ".json");

        OptionsBuilder opts = new OptionsBuilder()
            .resultFormat(ResultFormatType.JSON)
            .result(outputFile.toString())
            .detectJvmArgs();

        for (Class<?> cls : benchmarkClasses) {
            opts.include(cls.getSimpleName());
        }

        // Rodar benchmarks
        new Runner(opts.build()).run();

        // Comparar com baseline se existir
        compareWithBaseline(resultsDir, outputFile);
    }

    private static void compareWithBaseline(Path dir, Path current) throws Exception {
        // Encontrar o resultado mais antigo como baseline
        Optional<Path> baseline = Files.list(dir)
            .filter(p -> p.toString().endsWith(".json"))
            .filter(p -> !p.equals(current))
            .sorted()
            .findFirst();

        if (baseline.isEmpty()) {
            System.out.println("[BENCHMARK] Primeiro run — salvando como baseline.");
            return;
        }

        System.out.printf("[BENCHMARK] Comparando com baseline: %s%n", baseline.get().getFileName());
        // Aqui integraria com JMH Visualizer ou parsing JSON para delta %
        // (implementação simplificada para ilustração)
        System.out.println("[BENCHMARK] Execute: jmh-compare " + baseline.get() + " " + current);
    }
}

// Exemplo de benchmark que herda a suite padrão
public class SerializationBenchmark extends BenchmarkSuite {

    private static final ObjectMapper JACKSON = new ObjectMapper();
    private static final Gson GSON = new Gson();
    private SampleDto dto;
    private byte[] jsonBytes;

    record SampleDto(String id, String name, int value, List<String> tags) {}

    @Setup
    public void setup() throws Exception {
        dto = new SampleDto("id-123", "test-item", 42, List.of("tag1", "tag2", "tag3"));
        jsonBytes = JACKSON.writeValueAsBytes(dto);
    }

    @Benchmark
    public byte[] jacksonSerialize() throws Exception {
        return JACKSON.writeValueAsBytes(dto);
    }

    @Benchmark
    public byte[] gsonSerialize() {
        return GSON.toJson(dto).getBytes();
    }

    @Benchmark
    public SampleDto jacksonDeserialize() throws Exception {
        return JACKSON.readValue(jsonBytes, SampleDto.class);
    }
}
```

### 4.2 Gatling: Testes de Carga Automatizados

```scala
// LoadTestSuite.scala — Gatling com scenarios reutilizáveis

import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class LoadTestSuite extends Simulation {

  val httpConf = http
    .baseUrl(sys.env.getOrElse("TARGET_URL", "http://localhost:8080"))
    .acceptHeader("application/json")
    .contentTypeHeader("application/json")
    .header("X-Load-Test", "true")
    .shareConnections  // simula conexões realistas

  // Geração de dados para requisições
  val userFeeder = Iterator.continually(Map(
    "userId"  -> s"user-${util.Random.nextInt(10_000)}",
    "amount"  -> util.Random.nextInt(1000).toString
  ))

  // Cenários
  val readHeavy = scenario("Read Heavy (70% reads)")
    .feed(userFeeder)
    .exec(
      http("GET /users/{userId}")
        .get("/users/${userId}")
        .check(status.is(200))
        .check(responseTimeInMillis.lte(200))  // SLO: P99 < 200ms
    )

  val writeHeavy = scenario("Write Heavy (30% writes)")
    .feed(userFeeder)
    .exec(
      http("POST /transactions")
        .post("/transactions")
        .body(StringBody("""{"userId":"${userId}","amount":${amount}}"""))
        .check(status.is(201))
        .check(responseTimeInMillis.lte(500))
    )

  // Padrões de carga pré-definidos
  def steadyLoad(rps: Int, duration: FiniteDuration) =
    constantUsersPerSec(rps) during duration

  def rampLoad(fromRps: Int, toRps: Int, duration: FiniteDuration) =
    rampUsersPerSec(fromRps) to toRps during duration

  def spikeLoad(baseRps: Int, spikeRps: Int) = Seq(
    steadyLoad(baseRps, 2.minutes),
    rampLoad(baseRps, spikeRps, 30.seconds),
    steadyLoad(spikeRps, 1.minute),
    rampLoad(spikeRps, baseRps, 30.seconds),
    steadyLoad(baseRps, 2.minutes)
  )

  setUp(
    readHeavy.inject(rampLoad(10, 200, 2.minutes)),
    writeHeavy.inject(rampLoad(5, 60, 2.minutes))
  )
  .protocols(httpConf)
  .assertions(
    global.responseTime.percentile(99).lte(500),    // P99 < 500ms
    global.responseTime.percentile(50).lte(50),     // P50 < 50ms
    global.successfulRequests.percent.gte(99.9),    // 99.9% success
    global.requestsPerSec.gte(200)                  // throughput mínimo
  )
}
```

---

## 5. Ferramentas de Diagnóstico: Análise de Heap e GC

### 5.1 Análise Automatizada de Heap Dumps

```python
#!/usr/bin/env python3
# heap_analyzer.py — analisa dumps de heap sem abrir MAT manualmente

import subprocess
import re
import sys
from pathlib import Path
from dataclasses import dataclass
from typing import List, Dict

@dataclass
class HeapObject:
    class_name: str
    instance_count: int
    total_bytes: int
    
    @property
    def avg_bytes(self) -> float:
        return self.total_bytes / self.instance_count if self.instance_count else 0

def capture_heap_dump(pid: int, output_path: str = None) -> Path:
    if output_path is None:
        output_path = f"/tmp/heap-{pid}-$(date +%s).hprof"
    
    print(f"Capturando heap dump do PID {pid}...")
    result = subprocess.run(
        ["jcmd", str(pid), "GC.heap_dump", output_path],
        capture_output=True, text=True
    )
    
    if result.returncode != 0:
        raise RuntimeError(f"jcmd falhou: {result.stderr}")
    
    path = Path(output_path)
    size_mb = path.stat().st_size / 1e6
    print(f"Heap dump: {path} ({size_mb:.1f} MB)")
    return path

def analyze_with_jmap(hprof_path: Path) -> List[HeapObject]:
    """Usa jmap -histo para análise rápida sem carregar o dump inteiro."""
    result = subprocess.run(
        ["jmap", "-histo", str(hprof_path)],
        capture_output=True, text=True
    )
    
    objects = []
    pattern = re.compile(r'\s*\d+:\s+(\d+)\s+(\d+)\s+(.+)')
    
    for line in result.stdout.splitlines():
        m = pattern.match(line)
        if m:
            count, bytes_, name = int(m.group(1)), int(m.group(2)), m.group(3).strip()
            objects.append(HeapObject(name, count, bytes_))
    
    return sorted(objects, key=lambda o: o.total_bytes, reverse=True)

def detect_leak_candidates(objects: List[HeapObject], threshold_mb: float = 10.0) -> List[HeapObject]:
    """Identifica classes que são candidatas a vazamentos de memória."""
    threshold_bytes = threshold_mb * 1e6
    
    suspicious = [
        obj for obj in objects
        if obj.total_bytes > threshold_bytes
        and any(keyword in obj.class_name.lower() for keyword in [
            'cache', 'map', 'list', 'set', 'queue', 'session', 'context',
            'string', 'byte[]', 'char[]', 'object[]'
        ])
    ]
    return suspicious

def print_heap_report(objects: List[HeapObject], top_n: int = 20):
    print(f"\n{'='*70}")
    print(f"{'Rank':<5} {'Instâncias':>12} {'MB Total':>10} {'MB/inst':>8}  Classe")
    print(f"{'='*70}")
    
    for i, obj in enumerate(objects[:top_n], 1):
        print(f"{i:<5} {obj.instance_count:>12,} {obj.total_bytes/1e6:>10.2f} "
              f"{obj.avg_bytes/1024:>8.2f}  {obj.class_name}")
    
    total_mb = sum(o.total_bytes for o in objects) / 1e6
    print(f"\nTotal: {total_mb:.1f} MB em {len(objects)} classes")

def compare_heap_snapshots(before: List[HeapObject], after: List[HeapObject]):
    """Compara dois snapshots para detectar crescimento anômalo."""
    before_map = {o.class_name: o for o in before}
    after_map = {o.class_name: o for o in after}
    
    print(f"\n{'='*70}")
    print("CRESCIMENTO DE HEAP (antes vs depois)")
    print(f"{'='*70}")
    print(f"{'Classe':<50} {'Antes MB':>10} {'Depois MB':>10} {'Delta MB':>10}")
    print(f"{'-'*70}")
    
    deltas = []
    for name, after_obj in after_map.items():
        before_obj = before_map.get(name)
        before_bytes = before_obj.total_bytes if before_obj else 0
        delta = after_obj.total_bytes - before_bytes
        if delta > 1e6:  # Delta > 1MB
            deltas.append((name, before_bytes, after_obj.total_bytes, delta))
    
    for name, before_b, after_b, delta in sorted(deltas, key=lambda x: x[3], reverse=True)[:15]:
        flag = " ⚠️" if delta > 50e6 else ""
        print(f"{name:<50} {before_b/1e6:>10.1f} {after_b/1e6:>10.1f} {delta/1e6:>+10.1f}{flag}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Uso: heap_analyzer.py <hprof-file>")
        sys.exit(1)
    
    hprof = Path(sys.argv[1])
    print(f"Analisando: {hprof}")
    
    objects = analyze_with_jmap(hprof)
    print_heap_report(objects)
    
    leaks = detect_leak_candidates(objects)
    if leaks:
        print(f"\n⚠️  CANDIDATOS A VAZAMENTO (>{10}MB):")
        for obj in leaks[:10]:
            print(f"  {obj.class_name}: {obj.total_bytes/1e6:.1f} MB "
                  f"({obj.instance_count:,} instâncias)")
```

### 5.2 GC Log Analyzer Avançado

```python
#!/usr/bin/env python3
# gc_analyzer.py — análise detalhada de logs GC do G1/ZGC

import re
import sys
import statistics
from pathlib import Path
from dataclasses import dataclass, field
from typing import List, Optional
from datetime import datetime

@dataclass
class GCEvent:
    timestamp: float      # segundos desde início
    type: str             # Young, Mixed, Full, Concurrent
    pause_ms: float       # duração da pausa (STW)
    heap_before_mb: float
    heap_after_mb: float
    heap_capacity_mb: float
    cause: str = ""       # GCLocker, Humongous, etc.

    @property
    def reclaimed_mb(self) -> float:
        return self.heap_before_mb - self.heap_after_mb

@dataclass
class GCAnalysis:
    events: List[GCEvent] = field(default_factory=list)
    
    def add(self, event: GCEvent):
        self.events.append(event)
    
    def pauses(self, gc_type: str = None) -> List[float]:
        evts = self.events if gc_type is None else [e for e in self.events if e.type == gc_type]
        return [e.pause_ms for e in evts]
    
    def throughput_pct(self) -> float:
        """% do tempo fora de pausas GC."""
        if not self.events:
            return 100.0
        total_pause = sum(e.pause_ms for e in self.events)
        total_time = (self.events[-1].timestamp - self.events[0].timestamp) * 1000
        return max(0, (1 - total_pause / total_time) * 100) if total_time > 0 else 100.0
    
    def print_summary(self):
        if not self.events:
            print("Nenhum evento GC encontrado.")
            return
        
        all_pauses = self.pauses()
        print(f"\n{'='*60}")
        print(f"ANÁLISE DE GC LOG")
        print(f"{'='*60}")
        print(f"Total de eventos:    {len(self.events)}")
        print(f"Período:             {self.events[-1].timestamp - self.events[0].timestamp:.0f}s")
        print(f"Throughput GC:       {self.throughput_pct():.2f}%")
        
        print(f"\nPausas (todos os tipos):")
        print(f"  P50:  {statistics.median(all_pauses):.1f} ms")
        print(f"  P95:  {statistics.quantiles(all_pauses, n=20)[-1]:.1f} ms")
        print(f"  P99:  {statistics.quantiles(all_pauses, n=100)[-1]:.1f} ms")
        print(f"  Max:  {max(all_pauses):.1f} ms")
        print(f"  Total: {sum(all_pauses):.0f} ms")
        
        # Por tipo
        types = set(e.type for e in self.events)
        print(f"\nPor tipo:")
        for t in sorted(types):
            ps = self.pauses(t)
            print(f"  {t:<12} count={len(ps):>4}  "
                  f"p50={statistics.median(ps):.1f}ms  "
                  f"max={max(ps):.1f}ms")
        
        # Detectar problemas
        self._detect_issues()
    
    def _detect_issues(self):
        issues = []
        
        max_pause = max(self.pauses())
        if max_pause > 200:
            issues.append(f"⚠️  Pausa máxima {max_pause:.0f}ms — SLO em risco")
        
        full_gcs = [e for e in self.events if e.type == "Full"]
        if full_gcs:
            issues.append(f"🚨 {len(full_gcs)} Full GC(s) detectados — investigar heap sizing")
        
        if self.throughput_pct() < 95:
            issues.append(f"⚠️  Throughput GC {self.throughput_pct():.1f}% — meta é >99%")
        
        # Detectar allocation rate alta (heap grows fast between events)
        if len(self.events) > 10:
            intervals = [
                (self.events[i].timestamp - self.events[i-1].timestamp)
                for i in range(1, len(self.events))
                if self.events[i].type == "Young"
            ]
            if intervals and statistics.median(intervals) < 1.0:
                issues.append(f"⚠️  Intervalos Young GC < 1s — allocation rate muito alta")
        
        if not issues:
            print("\n✅ Nenhum problema crítico detectado.")
        else:
            print(f"\n⚠️  PROBLEMAS DETECTADOS:")
            for issue in issues:
                print(f"  {issue}")

def parse_g1_logs(log_file: Path) -> GCAnalysis:
    """Parser para logs G1GC no formato JDK 17+."""
    analysis = GCAnalysis()
    
    # Pattern para G1 unified logging format
    pattern = re.compile(
        r'\[(\d+\.\d+)s\].*GC\((\d+)\)\s+Pause\s+(\w+)\s+\((\w+)\)'
        r'.*?(\d+)M->(\d+)M\((\d+)M\)\s+(\d+\.\d+)ms'
    )
    
    try:
        with open(log_file) as f:
            for line in f:
                m = pattern.search(line)
                if m:
                    ts, gc_id, pause_type, cause = m.group(1), m.group(2), m.group(3), m.group(4)
                    before, after, capacity, ms = m.group(5), m.group(6), m.group(7), m.group(8)
                    
                    analysis.add(GCEvent(
                        timestamp=float(ts),
                        type=pause_type,
                        pause_ms=float(ms),
                        heap_before_mb=float(before),
                        heap_after_mb=float(after),
                        heap_capacity_mb=float(capacity),
                        cause=cause
                    ))
    except FileNotFoundError:
        print(f"Arquivo não encontrado: {log_file}")
    
    return analysis

if __name__ == "__main__":
    log_path = Path(sys.argv[1]) if len(sys.argv) > 1 else Path("/tmp/gc.log")
    analysis = parse_g1_logs(log_path)
    analysis.print_summary()
```

---

## 6. Pipeline de Diagnóstico Automatizado

### 6.1 Script de Diagnóstico "First Responder"

```python
#!/usr/bin/env python3
# first_responder.py — executa em 60 segundos e gera relatório completo

import subprocess
import json
import time
import sys
import os
from pathlib import Path
from datetime import datetime

class FirstResponder:
    """Coleta 10 snapshots críticos em 60 segundos."""

    def __init__(self, pid: int):
        self.pid = pid
        self.report_dir = Path(f"/tmp/incident-{pid}-{int(time.time())}")
        self.report_dir.mkdir(parents=True)
        self.findings = []

    def run(self):
        print(f"🔍 First Responder iniciado para PID {self.pid}")
        print(f"📁 Relatório em: {self.report_dir}")
        print()

        steps = [
            (self._collect_jvm_flags,      "Flags JVM"),
            (self._thread_dump,            "Thread dump"),
            (self._heap_histogram,         "Heap histograma"),
            (self._gc_status,              "Status GC"),
            (self._connection_pool_status, "Connection pools"),
            (self._cpu_breakdown,          "CPU breakdown"),
            (self._fd_count,               "File descriptors"),
            (self._jfr_quick,              "JFR (30s)"),
        ]

        for fn, name in steps:
            print(f"  ▶ {name}...", end="", flush=True)
            try:
                result = fn()
                print(f" ✓")
                if result:
                    self.findings.append(f"### {name}\n{result}\n")
            except Exception as e:
                print(f" ✗ ({e})")

        self._write_report()
        print(f"\n✅ Relatório completo: {self.report_dir}/report.md")

    def _run_jcmd(self, *args) -> str:
        result = subprocess.run(
            ["jcmd", str(self.pid)] + list(args),
            capture_output=True, text=True, timeout=30
        )
        return result.stdout

    def _collect_jvm_flags(self) -> str:
        output = self._run_jcmd("VM.flags")
        flags_file = self.report_dir / "jvm-flags.txt"
        flags_file.write_text(output)

        # Extrair flags relevantes
        important = []
        for flag in ["-XX:MaxHeapSize", "-XX:+UseG1GC", "-XX:+UseZGC",
                     "-XX:MaxGCPauseMillis", "-Xss", "-XX:+UseContainerSupport"]:
            if flag.replace("-XX:", "").replace("+", "").replace("-", "") in output:
                important.append(flag)

        return f"Flags em: {flags_file}\nDestaques: {', '.join(important) or 'nenhum crítico'}"

    def _thread_dump(self) -> str:
        output = self._run_jcmd("Thread.print")
        dump_file = self.report_dir / "threads.txt"
        dump_file.write_text(output)

        # Análise rápida
        total = output.count('"')
        blocked = output.count("BLOCKED")
        waiting = output.count("WAITING")

        finding = f"Threads: total={total//2}, BLOCKED={blocked}, WAITING={waiting}"
        if blocked > 5:
            finding += f"\n⚠️  {blocked} threads BLOQUEADAS — possível deadlock ou contenção de lock"
        return finding

    def _heap_histogram(self) -> str:
        output = self._run_jcmd("GC.heap_info")
        histo = self._run_jcmd("GC.class_histogram", "-all")[:3000]  # top classes
        histo_file = self.report_dir / "heap-histo.txt"
        histo_file.write_text(histo)

        # Detectar heap alto
        import re
        m = re.search(r'used\s+(\d+)M,\s+capacity\s+(\d+)M', output)
        if m:
            used, capacity = int(m.group(1)), int(m.group(2))
            pct = used / capacity * 100
            msg = f"Heap: {used}MB/{capacity}MB ({pct:.0f}%)"
            if pct > 80:
                msg += f"\n🚨 Heap em {pct:.0f}% — risco de OOM"
            return msg
        return f"Info salva em: {histo_file}"

    def _gc_status(self) -> str:
        output = self._run_jcmd("GC.heap_info")
        gc_file = self.report_dir / "gc-stats.txt"
        gc_file.write_text(output)
        return f"GC stats em: {gc_file}"

    def _connection_pool_status(self) -> str:
        # Tenta acessar actuator/metrics do Spring Boot
        try:
            result = subprocess.run(
                ["curl", "-s", "http://localhost:8080/actuator/metrics/hikaricp.connections.active"],
                capture_output=True, text=True, timeout=5
            )
            data = json.loads(result.stdout)
            active = data['measurements'][0]['value']
            return f"HikariCP active connections: {active}"
        except Exception:
            return "Actuator não disponível (normal se não for Spring Boot)"

    def _cpu_breakdown(self) -> str:
        # top para JVM threads
        result = subprocess.run(
            ["top", "-H", "-b", "-n1", "-p", str(self.pid)],
            capture_output=True, text=True, timeout=10
        )
        cpu_file = self.report_dir / "cpu-threads.txt"
        cpu_file.write_text(result.stdout)

        # Encontrar threads com CPU alta
        high_cpu = []
        for line in result.stdout.splitlines()[7:]:
            parts = line.split()
            if len(parts) > 8:
                try:
                    cpu_pct = float(parts[8])
                    if cpu_pct > 10:
                        high_cpu.append(f"TID {parts[0]}: {cpu_pct}%")
                except ValueError:
                    pass

        return "\n".join(high_cpu[:5]) if high_cpu else "CPU distribuída normalmente"

    def _fd_count(self) -> str:
        try:
            fd_dir = Path(f"/proc/{self.pid}/fd")
            count = len(list(fd_dir.iterdir()))
            msg = f"File descriptors abertos: {count}"
            if count > 1000:
                msg += f"\n⚠️  {count} FDs abertos — possível FD leak"
            return msg
        except PermissionError:
            return "Sem permissão para /proc (rodar como root ou mesmo usuário)"

    def _jfr_quick(self) -> str:
        jfr_file = self.report_dir / "quick.jfr"
        self._run_jcmd("JFR.start", "duration=30s",
                       f"filename={jfr_file}",
                       "settings=profile", "name=incident")
        return f"JFR de 30s iniciado → {jfr_file}"

    def _write_report(self):
        report = f"""# Incident Report — PID {self.pid}
**Data:** {datetime.now().isoformat()}
**Diretório:** {self.report_dir}

## Findings

{''.join(self.findings)}

## Próximos Passos
1. Analisar `threads.txt` para threads BLOCKED (possível deadlock)
2. Analisar `heap-histo.txt` para classes dominando heap
3. Quando JFR terminar (30s), analisar com: `jfr print --events GC,SafepointBegin {self.report_dir}/quick.jfr`
4. Abrir `{self.report_dir}/quick.jfr` no JDK Mission Control para flame graph
"""
        (self.report_dir / "report.md").write_text(report)

if __name__ == "__main__":
    if len(sys.argv) < 2:
        # Auto-detect: pegar o Java mais pesado
        result = subprocess.run(["jps", "-l"], capture_output=True, text=True)
        print("Processos Java disponíveis:")
        print(result.stdout)
        print("Uso: first_responder.py <pid>")
        sys.exit(1)

    FirstResponder(int(sys.argv[1])).run()
```

---

## 7. Ferramentas de Análise Estática em CI

### 7.1 SpotBugs + PMD + Custom Rules Pipeline

```xml
<!-- pom.xml — configuração completa de análise estática de performance -->
<build>
  <plugins>

    <!-- SpotBugs com regras de performance -->
    <plugin>
      <groupId>com.github.spotbugs</groupId>
      <artifactId>spotbugs-maven-plugin</artifactId>
      <version>4.8.3.0</version>
      <configuration>
        <effort>Max</effort>
        <threshold>Medium</threshold>
        <includeFilterFile>spotbugs-performance-filter.xml</includeFilterFile>
        <excludeFilterFile>spotbugs-exclude.xml</excludeFilterFile>
        <plugins>
          <!-- Find Security Bugs inclui regras de performance de segurança -->
          <plugin>
            <groupId>com.h3xstream.findsecbugs</groupId>
            <artifactId>findsecbugs-plugin</artifactId>
            <version>1.12.0</version>
          </plugin>
        </plugins>
      </configuration>
      <executions>
        <execution>
          <phase>verify</phase>
          <goals><goal>check</goal></goals>
        </execution>
      </executions>
    </plugin>

    <!-- PMD com rulesets de performance -->
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-pmd-plugin</artifactId>
      <version>3.21.2</version>
      <configuration>
        <rulesets>
          <ruleset>category/java/performance.xml</ruleset>
          <ruleset>category/java/bestpractices.xml</ruleset>
          <ruleset>${project.basedir}/pmd-custom-performance.xml</ruleset>
        </rulesets>
        <failOnViolation>true</failOnViolation>
        <minimumTokens>80</minimumTokens>
        <printFailingErrors>true</printFailingErrors>
      </configuration>
      <executions>
        <execution>
          <phase>verify</phase>
          <goals><goal>check</goal></goals>
        </execution>
      </executions>
    </plugin>

  </plugins>
</build>
```

```xml
<!-- spotbugs-performance-filter.xml — regras de performance a enforçar -->
<FindBugsFilter>

  <!-- Detectar boxing desnecessário em loops -->
  <Match>
    <Bug pattern="BX_BOXING_IMMEDIATELY_UNBOXED,
                  BX_BOXING_IMMEDIATELY_UNBOXED_TO_PERFORM_COERCION,
                  BX_UNBOXING_IMMEDIATELY_REBOXED"/>
    <Priority value="2"/>
  </Match>

  <!-- String concatenation em loop -->
  <Match>
    <Bug pattern="SBSC_USE_STRINGBUFFER_CONCATENATION"/>
    <Priority value="2"/>
  </Match>

  <!-- equals com Object em vez de tipo específico -->
  <Match>
    <Bug pattern="EC_UNRELATED_TYPES"/>
    <Priority value="2"/>
  </Match>

  <!-- Map.get() seguido de put() quando containsKey() é usado -->
  <Match>
    <Bug pattern="WMI_WRONG_MAP_ITERATOR"/>
    <Priority value="2"/>
  </Match>

  <!-- Collection.size() == 0 em vez de isEmpty() -->
  <Match>
    <Bug pattern="UC_USELESS_CONDITION,UC_USELESS_OBJECT"/>
  </Match>

</FindBugsFilter>
```

---

## 8. Dashboard de Ferramentas: Monitoramento Contínuo

### 8.1 Stack de Observabilidade Local (Docker Compose)

```yaml
# docker-compose-observability.yml — stack completa local

version: '3.8'

services:
  prometheus:
    image: prom/prometheus:v2.48.0
    ports: ["9090:9090"]
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-lifecycle'

  grafana:
    image: grafana/grafana:10.2.0
    ports: ["3000:3000"]
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_INSTALL_PLUGINS=grafana-piechart-panel
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./grafana/datasources:/etc/grafana/provisioning/datasources

  jaeger:
    image: jaegertracing/all-in-one:1.52
    ports:
      - "16686:16686"  # UI
      # Não expõe 4317/4318 externamente — o otel-collector recebe OTLP e encaminha ao Jaeger
    environment:
      - COLLECTOR_OTLP_ENABLED=true
      - SPAN_STORAGE_TYPE=memory
      - MEMORY_MAX_TRACES=100000

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.90.0
    ports:
      - "4317:4317"   # OTLP gRPC input (único ponto de entrada externo)
      - "4318:4318"   # OTLP HTTP input
      - "8888:8888"   # metrics
    volumes:
      - ./otel-collector.yml:/etc/otelcol-contrib/config.yaml
    depends_on: [prometheus, jaeger]

  redis:
    image: redis:7.2-alpine
    ports: ["6379:6379"]
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru

  postgres:
    image: postgres:16-alpine
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: perf_lab
      POSTGRES_USER: lab
      POSTGRES_PASSWORD: lab123
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  prometheus_data:
  grafana_data:
  postgres_data:
```

```yaml
# prometheus.yml — scrape configs para JVM apps

global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alerts/*.yml"

scrape_configs:
  - job_name: 'jvm-app'
    static_configs:
      - targets: ['host.docker.internal:8080']
    metrics_path: '/actuator/prometheus'
    scrape_interval: 5s

  - job_name: 'jvm-app-jmx'
    static_configs:
      - targets: ['host.docker.internal:9404']

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']
```

---

## 9. Laboratório Prático

### Lab 4.7.2: Montando o Arsenal em 30 Minutos

```bash
#!/bin/bash
# setup-toolbox.sh — configura o ambiente completo de performance engineering

set -euo pipefail

echo "=== Performance Engineering Toolbox Setup ==="

# 1. async-profiler
install_async_profiler() {
    local version="3.0"
    local url="https://github.com/async-profiler/async-profiler/releases/download/v${version}"
    local platform=$(uname -s | tr '[:upper:]' '[:lower:]')

    echo "▶ Instalando async-profiler v${version}..."
    mkdir -p /opt/async-profiler
    curl -sL "${url}/async-profiler-${version}-${platform}-x64.tar.gz" | \
        tar -xz -C /opt/async-profiler --strip-components=1
    echo "  ✓ async-profiler em /opt/async-profiler/profiler.sh"
}

# 2. JMH archetype para novos projetos de benchmark
create_jmh_project() {
    echo "▶ Criando projeto JMH..."
    mvn archetype:generate \
        -DinteractiveMode=false \
        -DarchetypeGroupId=org.openjdk.jmh \
        -DarchetypeArtifactId=jmh-java-benchmark-archetype \
        -DarchetypeVersion=1.37 \
        -DgroupId=com.empresa.perf \
        -DartifactId=performance-benchmarks \
        -Dversion=1.0-SNAPSHOT
    echo "  ✓ Projeto JMH em ./performance-benchmarks"
}

# 3. Verificar JDK tools disponíveis
check_jdk_tools() {
    echo "▶ Verificando JDK tools..."
    local tools=("jcmd" "jstack" "jmap" "jfr" "jps" "javap" "jstat")
    for tool in "${tools[@]}"; do
        if command -v "$tool" &>/dev/null; then
            echo "  ✓ $tool: $(which $tool)"
        else
            echo "  ✗ $tool: NÃO ENCONTRADO — verifique JAVA_HOME/bin no PATH"
        fi
    done
}

# 4. Iniciar stack de observabilidade
start_observability() {
    echo "▶ Iniciando stack de observabilidade (Docker)..."
    if command -v docker-compose &>/dev/null; then
        docker-compose -f docker-compose-observability.yml up -d
        echo "  ✓ Prometheus: http://localhost:9090"
        echo "  ✓ Grafana:    http://localhost:3000 (admin/admin)"
        echo "  ✓ Jaeger:     http://localhost:16686"
    else
        echo "  ✗ docker-compose não encontrado — instale Docker Desktop"
    fi
}

# 5. Criar alias úteis
setup_aliases() {
    echo "▶ Configurando aliases..."
    cat >> ~/.bashrc << 'ALIASES'

# Performance Engineering Aliases
alias jfr-start='jcmd $(jps -l | grep -v jps | head -1 | cut -d" " -f1) JFR.start duration=60s filename=/tmp/recording.jfr settings=profile'
alias jfr-dump='jcmd $(jps -l | grep -v jps | head -1 | cut -d" " -f1) JFR.dump filename=/tmp/recording-$(date +%s).jfr'
alias thread-dump='jcmd $(jps -l | grep -v jps | head -1 | cut -d" " -f1) Thread.print'
alias heap-histo='jcmd $(jps -l | grep -v jps | head -1 | cut -d" " -f1) GC.class_histogram | head -30'
alias gc-info='jcmd $(jps -l | grep -v jps | head -1 | cut -d" " -f1) GC.heap_info'
alias vm-flags='jcmd $(jps -l | grep -v jps | head -1 | cut -d" " -f1) VM.flags'
alias profiler='sudo /opt/async-profiler/profiler.sh'

ALIASES
    echo "  ✓ Aliases adicionados ao ~/.bashrc"
}

# Executar tudo
install_async_profiler
check_jdk_tools
start_observability
setup_aliases

echo ""
echo "=== Arsenal pronto! ==="
echo "Próximo passo: source ~/.bashrc"
```

---

## 10. Erros Comuns e Como Evitá-los

### 1. Escolher a ferramenta errada para o problema

| Problema | Ferramenta Errada | Ferramenta Certa |
|---|---|---|
| CPU alta em produção | JProfiler (overhead 10-15%) | async-profiler (overhead 1-3%) |
| Latência P99 alta | JMH (não representa carga real) | Gatling + HdrHistogram |
| Memory leak lento | Heap dump único | Comparação de dois dumps com intervalo |
| Lock contention | Thread dump único | async-profiler -e lock por 30s |
| GC tuning | Tentar flags aleatórias | Ler GC logs primeiro com gc_analyzer.py |

### 2. Profiling com safepoint bias

**Problema:** JFR e ferramentas baseadas em safepoints perdem amostras em métodos que nunca entram em safepoint.

**Solução:** Usar async-profiler em modo `-e cpu` — ele usa `AsyncGetCallTrace` e `perf_events`, contornando safepoints.

### 3. Benchmarks sem aquecimento suficiente

**Problema:** JMH com `-wi 1` mostra performance de código não compilado — resultados enganosos.

**Solução:** Mínimo de 5 iterações de warmup por 3-5 segundos cada. Para benchmarks sensíveis, 10 iterações de 10s.

### 4. Load test sem steady state

**Problema:** Gatling subindo de 0 para carga máxima em 10 segundos — não representa produção.

**Solução:** Sempre incluir ramp-up gradual (2-5 minutos) + steady state (10+ minutos) antes de medir.

---

## 11. Conexões com Outros Módulos

- **4.7.1 (War Room):** As ferramentas deste módulo são o arsenal usado no war room
- **4.4.1 (Performance Review):** SpotBugs e PMD automatizam o checklist de code review
- **4.1.2 (SLO):** Gatling assertions mapeiam diretamente para SLOs definidos
- **4.2.1 (Tracing):** Jaeger + OTel Collector são o backbone da observabilidade distribuída

---

## 12. Resumo e Próximos Passos

**Ferramentas essenciais por cenário:**

| Cenário | Ferramenta Principal | Complemento |
|---|---|---|
| CPU alta | async-profiler -e cpu | JFR CPU sampling |
| Latência alta | JFR (latency profile) | Thread dump (BLOCKED?) |
| OOM / Heap alto | jmap -histo + MAT | heap_analyzer.py |
| GC excessivo | gc_analyzer.py | GCViewer |
| Lock contention | async-profiler -e lock | jstack (deadlock?) |
| Load test | Gatling + assertions | k6 (alternativa JS) |
| Benchmark micro | JMH (5 warmup + 10 measure) | perfasm para assembly |
| Incident rápido | first_responder.py | War room 4.7.1 |

**Próximo módulo:** 4.7.3 — Capstone: Arquitetura de um sistema de alta performance end-to-end, integrando todos os conceitos do Nível 4.
