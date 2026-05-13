# Módulo 2.3.3 — ZGC e Shenandoah: Design Pauseless e Colored Pointers

> **Pré-requisitos:** módulos 2.3.1 (G1GC Internals), 2.2.3 (Safepoints), 1.3.1 (GC Foundations)
> **Tempo estimado:** 6 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Em 2019, a equipe de e-commerce da Alibaba migrou de G1 para ZGC em seus serviços de catálogo. O resultado: p99 de latência caiu de 180ms para 4ms. O throughput permaneceu equivalente. A mudança de configuração foi literalmente trocar `-XX:+UseG1GC` por `-XX:+UseZGC`.

Não foi magia. Foi design deliberado: ZGC e Shenandoah foram criados com uma premissa diferente dos GCs anteriores — em vez de minimizar o trabalho de GC, minimizar o tempo que a aplicação fica parada.

O compromisso: ZGC e Shenandoah usam **mais CPU** e **mais memória** que o G1 (overhead de barreiras e espaço extra), mas entregam pauses de sub-milissegundo independente do tamanho do heap.

Em 2024, com CPUs baratas e memória abundante, essa troca é favorável para a maioria das aplicações com SLOs de latência apertados.

> 📚 **Fonte primária:** Per Liden, Stefan Karlsson — "ZGC: A Scalable Low-Latency Garbage Collector" (JVMLS 2018); Christine Flood, Roman Kennke — "Shenandoah GC: An Open-Source Pauseless GC for OpenJDK" (FOSDEM 2019); JEP 333 (ZGC), JEP 189 (Shenandoah).

---

## 2. Modelo mental

### 2.1 A dicotomia: relocação vs relocação concorrente

**GCs tradicionais (Serial, Parallel, G1):**
- Para mover um objeto, precisa parar a aplicação (para que nenhuma thread leia o endereço antigo enquanto o objeto está sendo movido)
- STW = objetos sendo movidos

**ZGC e Shenandoah:**
- Movem objetos **enquanto a aplicação está rodando**
- Para resolver o problema de "aplicação acessando endereço antigo enquanto objeto está sendo movido", usam barreiras de leitura e/ou ponteiros especiais

```
Problema de relocação concorrente:

Thread App: lê obj.ref → encontra endereço 0x1000 (endereço antigo)
GC Thread:  move obj de 0x1000 → 0x2000
Thread App: usa 0x1000 → memória inválida!

Solução ZGC: Colored Pointers — o ponteiro tem metadados que permitem
             redirecionar a leitura automaticamente

Solução Shenandoah: Brooks Forwarding Pointers — cada objeto tem um
                    ponteiro de encaminhamento para sua nova localização
```

### 2.2 Comparação dos três GCs

```
            G1          ZGC          Shenandoah
Pause p99   10-100ms    < 1ms        < 5ms
Throughput  ~100%       ~85-90%      ~80-90%
Overhead    Baixo       Médio        Médio-Alto
Heap min    qualquer    qualquer     qualquer
Heap max    ilimitado   ilimitado    ilimitado
Melhor para batch/mixed  latência    latência (baixo latência + throughput)
JDK         8+          11+          12+
```

---

## 3. Mecânica interna

### 3.1 ZGC: Colored Pointers (Ponteiros Coloridos)

O ZGC usa os bits **altos não utilizados** de ponteiros de 64 bits para armazenar metadados de GC:

```
Ponteiro JVM de 64 bits:
bit: 63  ...  46 45 44 43 42  ...  0
     ┌─────────┬──┬──┬──┬──┬───────┐
     │ unused  │Fi│Re│M1│M0│address│
     └─────────┴──┴──┴──┴──┴───────┘

Fi = Finalizable (objeto só acessível via finalizador)
Re = Remapped (objeto foi relocado — ponteiro atualizado)
M1 = Marked1 (marcado no ciclo de GC atual)
M0 = Marked0 (marcado no ciclo de GC anterior)

Endereço: 42 bits → suporta até 4 TB de heap (ZGC 21: até 16 TB)
```

**Como funciona a load barrier:**

Toda leitura de referência no código compilado tem uma barreira inserida pelo JIT:

```c
// Pseudocódigo da ZGC load barrier
Object* zgc_load_barrier(Object** field_address) {
    Object* obj = *field_address;  // leitura da referência
    
    // Verificar a "cor" do ponteiro
    if (obj->metadata_bits & BAD_COLOR) {
        // Ponteiro "ruim" — processar (remap, mark, etc.)
        obj = zgc_slow_path(field_address);
    }
    
    return obj;  // retorna ponteiro válido e remapeado
}
```

**O que é "bad color":** depende da fase atual do GC. Em cada fase, o ZGC configura quais bits são "bons" e quais são "ruins". Uma thread que lê um objeto com bits "ruins" entra no slow path e resolve o problema (remapeia o ponteiro, marca o objeto, etc.).

**Fases do ZGC (JDK 21):**

```
1. Pause Mark Start (STW < 1ms):
   - Marca GC roots
   - Configura "boa cor" para marcação

2. Concurrent Mark:
   - Todas as threads marcam objetos concorrentemente
   - Load barrier: marca objetos ao acessá-los

3. Pause Mark End (STW < 1ms):
   - Finaliza marcação
   - Configura "boa cor" para relocação

4. Concurrent Prepare for Relocate:
   - Decide quais páginas/conjuntos de páginas relocar

5. Pause Relocate Start (STW < 1ms):
   - Inicia relocação concorrente

6. Concurrent Relocate:
   - Threads GC movem objetos de páginas selecionadas
   - Load barrier: quando aplicação acessa objeto movido, redireciona automaticamente
   - Forwarding table registra: endereço antigo → endereço novo

7. Concurrent Remap:
   - Atualiza todos os ponteiros que apontam para endereços antigos
   - (pode ser feito no próximo ciclo de marcação)
```

### 3.2 Shenandoah: Brooks Pointers e Barreiras de Leitura/Escrita

O Shenandoah usa uma abordagem diferente: cada objeto tem um **Brooks forwarding pointer** — um campo extra (word) na cabeça do objeto:

```
Objeto na memória (Shenandoah):
┌──────────────┐
│ mark word    │  ← header normal
├──────────────┤
│ forwarding * │  ← extra: aponta para si mesmo normalmente,
│              │    para nova localização após relocação
├──────────────┤
│ class pointer│
├──────────────┤
│ fields...    │
└──────────────┘
```

**Quando o objeto é relocado:**
1. GC copia objeto para nova localização
2. Atualiza o forwarding pointer do objeto antigo para apontar para o novo
3. Threads que leram o endereço antigo seguem o forwarding pointer automaticamente

**Custo:** 1 word extra por objeto = 8 bytes overhead de memória por objeto.

**Barreiras do Shenandoah:**

```
// Read barrier (para todos os objetos acessados):
Object* shenn_read_barrier(Object* obj) {
    return obj->forwarding_pointer;  // sempre dereferencia o forwarding pointer
    // Se não relocado: forwarding_pointer == obj (self-pointer)
    // Se relocado: forwarding_pointer → nova localização
}

// Write barrier (para escritas):
void shenn_write_barrier(Object* obj, int offset, Object* value) {
    obj = shenn_read_barrier(obj);  // resolver localização atual
    value = shenn_read_barrier(value);  // resolver valor sendo escrito
    obj[offset] = value;
}
```

**Custo das barreiras Shenandoah:** significativamente maior que ZGC. Toda leitura e escrita tem overhead. Em benchmarks, Shenandoah tem 10-20% mais overhead de CPU que ZGC.

### 3.3 Fases do Shenandoah GC

```
1. Init Mark (STW ~1-5ms):
   - Scan GC roots
   - Estabelece "snapshot" inicial

2. Concurrent Marking:
   - Marca objetos vivos com SATB (similar ao G1)
   - Barreiras de leitura garantem marcação correta

3. Final Mark (STW ~1-5ms):
   - Finaliza marcação, processa buffers SATB restantes
   - Decide quais regiões (sets) evacuar

4. Concurrent Evacuation:
   - Copia objetos de regiões selecionadas para novas
   - Brooks pointers redirecionam acessos concorrentes

5. Init Update References (STW < 1ms):
   - Handshake para iniciar phase de atualização

6. Concurrent Update References:
   - Atualiza todos os ponteiros para novos endereços

7. Final Update References (STW ~1-5ms):
   - Finaliza atualizações, libera regiões antigas
```

### 3.4 ZGC: Generational ZGC (JDK 21+)

O ZGC original (JDK 11-20) era não-geracional — tratava todos os objetos da mesma forma, sem distinção entre jovens e velhos. Isso era simples mas subótimo: gastava tempo marcando/movendo objetos de longa vida que raramente morrem.

O **Generational ZGC** (JEP 439, JDK 21+, padrão em JDK 23) adiciona gerações ao ZGC:

```bash
# Habilitar Generational ZGC (JDK 21+):
java -XX:+UseZGC -XX:+ZGenerational -jar app.jar

# JDK 23+: padrão (não é necessário -XX:+ZGenerational)
```

**Benefícios do Generational ZGC:**
- Objetos jovens (que morrem rápido) são coletados mais frequentemente em minor GCs
- Objetos velhos são coletados em major GCs menos frequentes
- Throughput aumenta ~15-20% vs ZGC não-geracional (mesma latência de sub-ms)

---

## 4. Como observar (instrumentação)

### 4.1 GC Logs do ZGC

```bash
java -XX:+UseZGC \
     -Xlog:gc*:file=zgc.log:time,uptime,level,tags \
  -jar app.jar

# Log do ZGC é muito mais verboso que G1.
# Eventos importantes:
# [gc] GC(1) Garbage Collection (Allocation Rate) 512M(25%)->256M(12%)
# [gc,phases] GC(1) Pause Mark Start 0.234ms
# [gc,phases] GC(1) Concurrent Mark 234.567ms
# [gc,phases] GC(1) Pause Mark End 0.178ms
# [gc,phases] GC(1) Concurrent Prepare for Relocate 12.345ms
# [gc,phases] GC(1) Pause Relocate Start 0.156ms
# [gc,phases] GC(1) Concurrent Relocate 67.890ms
```

```python
# Análise de logs ZGC
import re

def analyze_zgc_log(path):
    pauses = []
    concurrent_times = {}
    
    pause_pattern = re.compile(r'Pause \w+ \w+\s+(\d+\.\d+)ms')
    concurrent_pattern = re.compile(r'Concurrent (\w+(?:\s+\w+)*)\s+(\d+\.\d+)ms')
    
    with open(path) as f:
        for line in f:
            m = pause_pattern.search(line)
            if m:
                pauses.append(float(m.group(1)))
            m = concurrent_pattern.search(line)
            if m:
                phase = m.group(1)
                duration = float(m.group(2))
                concurrent_times.setdefault(phase, []).append(duration)
    
    print(f"STW Pauses: p50={sorted(pauses)[len(pauses)//2]:.3f}ms | "
          f"p99={sorted(pauses)[int(len(pauses)*0.99)]:.3f}ms | "
          f"max={max(pauses):.3f}ms")
    print(f"\nFases concorrentes (médias):")
    for phase, times in sorted(concurrent_times.items()):
        print(f"  {phase}: avg={sum(times)/len(times):.1f}ms")
```

### 4.2 GC Logs do Shenandoah

```bash
java -XX:+UseShenandoahGC \
     -Xlog:gc*:file=shen.log:time,uptime,level,tags \
  -jar app.jar

# Eventos Shenandoah:
# [gc] Trigger: Learning 1 of 5. Free (3068M) is below initial threshold (3277M)
# [gc] GC(1) Concurrent reset 12.345ms
# [gc] GC(1) Pause Init Mark (process weakrefs) 2.456ms
# [gc] GC(1) Concurrent marking 234.567ms
# [gc] GC(1) Pause Final Mark (process weakrefs) 3.789ms
# [gc] GC(1) Concurrent cleanup 5.678ms
# [gc] GC(1) Concurrent evacuation 45.678ms
# [gc] GC(1) Pause Init Update Refs 0.234ms
# [gc] GC(1) Concurrent update references 89.012ms
# [gc] GC(1) Pause Final Update Refs 1.234ms
```

### 4.3 Monitorando overhead de barreira

```bash
# async-profiler pode mostrar overhead de barreiras:
./profiler.sh -e cpu -d 30 -o flamegraph -f cpu.html <pid>
# Buscar frames como:
# ZBarrierSetAssembler::load_barrier_on_oop_field_preloaded
# ShenandoahBarrierSet::read_barrier
```

---

## 5. Como medir corretamente

### 5.1 Benchmark correto para GCs de baixa latência

O benchmark de GC não pode usar coordinated omission (módulo 2.1.3). Com GCs de sub-ms, o overhead se torna invisível em closed-loop.

```bash
# wrk2: mede latência real com open-loop
wrk2 -t4 -c200 -d120s -R5000 --latency http://localhost:8080/api
# -R5000: 5000 req/s (open-loop)
# Resultado: mostrará que ZGC tem distribuição mais apertada em p99.9
```

### 5.2 Comparação justa: mesmo workload, diferentes GCs

```bash
# Script de comparação
for GC in "-XX:+UseG1GC -XX:MaxGCPauseMillis=50" \
           "-XX:+UseZGC" \
           "-XX:+UseShenandoahGC"; do
  echo "=== $GC ==="
  java $GC -Xmx4g \
       -Xlog:gc:file=gc_${GC// /-}.log \
       -jar app.jar &
  APP_PID=$!
  
  sleep 30  # warmup
  
  wrk2 -t4 -c100 -d60s -R2000 --latency http://localhost:8080/api \
    > results_${GC// /-}.txt
  
  kill $APP_PID
  sleep 5  # cooldown
done
```

### 5.3 Métricas de footprint e overhead de CPU

```bash
# CPU usage durante GC concurrent phases:
pidstat -u 1 -p <pid> 60 | grep -v "^#" | \
  awk '{cpu+=$7; count++} END {print "Avg CPU:", cpu/count "%"}'

# Memory footprint (RSS):
ps -o pid,vsz,rss,comm -p <pid>

# ZGC tem overhead de memória: forwarding tables + coloração de ponteiros
# Tipicamente: 10-15% mais memória que G1 para o mesmo workload
```

---

## 6. Tuning & decisões

### 6.1 Quando escolher cada GC

| Critério | Escolha |
|----------|---------|
| SLO p99 ≤ 10ms | ZGC (Generational, JDK 21+) |
| SLO p99 ≤ 50ms, throughput importante | Shenandoah |
| SLO p99 ≤ 200ms, throughput máximo | G1 |
| Batch (latência não importa) | Parallel GC ou G1 com pause alto |
| Heap < 256 MB | G1 ou Serial |
| Heap > 4 TB | ZGC (suporte a heaps muito grandes) |

### 6.2 Tuning do ZGC

O ZGC tem muito menos parâmetros ajustáveis que o G1 — por design. A maioria das configurações são automáticas.

```bash
# Parâmetros úteis do ZGC:
-XX:ConcGCThreads=N          # threads de GC concorrente (default: auto)
-XX:ZCollectionInterval=N   # intervalo mínimo entre ciclos em segundos (default: 0)
-XX:ZAllocationSpikeTolerance=N  # tolerância a picos de alocação (default: 2.0)

# Para heaps muito grandes (> 1 TB):
-XX:ZFragmentationLimit=N   # % máximo de fragmentação antes de compactar (default: 25)

# Logs detalhados:
-Xlog:gc*:file=zgc_detail.log
```

> 💡 **Insight:** O ZGC auto-calibra seus parâmetros internos baseado na taxa de alocação observada. Em geral, **não é necessário** nem recomendado ajustar parâmetros do ZGC além do heap size e número de threads de GC.

### 6.3 Tuning do Shenandoah

```bash
# Heurística de GC (como Shenandoah decide quando coletar):
-XX:ShenandoahGCHeuristics=adaptive    # default: adapta baseado em alocação
-XX:ShenandoahGCHeuristics=static     # threshold fixo
-XX:ShenandoahGCHeuristics=compact    # agressivo, mais GC, mais throughput sacrificado
-XX:ShenandoahGCHeuristics=aggressive # sempre em concurrent GC (max latência, low throughput)

# Para ajuste fino:
-XX:ShenandoahMinFreeThreshold=10  # % mínimo de espaço livre antes de GC
-XX:ShenandoahInitFreeThreshold=70 # % inicial de threshold
-XX:ShenandoahMaxSATBBufferSize=1024 # buffer SATB (alocação de objetos de curta vida)
```

### 6.4 ZGC vs Shenandoah: diferenças práticas

| Aspecto | ZGC | Shenandoah |
|---------|-----|------------|
| Pausas STW | < 1ms típico | 1-5ms típico |
| Overhead CPU | Moderado (~10-15%) | Alto (~15-25%) |
| Overhead memória | Baixo (ponteiros coloridos sem word extra) | Alto (forwarding word por objeto) |
| Heaps muito grandes | Excelente (suporta TB) | Bom |
| Fragmentação | Melhor compactação | Pode ter fragmentação em certos padrões |
| Maturidade (JDK 21) | Production-ready | Production-ready |
| Distribuição | OpenJDK | OpenJDK (Red Hat contribution) |

### 6.5 Overhead de barreira: medindo o real custo

```java
// JMH para medir overhead de barreiras em hot paths
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Thread)
public class BarrierOverheadBenchmark {
    
    Node head;
    
    static class Node {
        Object value;
        Node next;
        Node(Object v, Node n) { this.value = v; this.next = n; }
    }
    
    @Setup
    public void setup() {
        head = null;
        for (int i = 0; i < 1000; i++) {
            head = new Node(i, head);
        }
    }
    
    @Benchmark
    public int traverseLinkedList() {
        // Esta operação gera muitas load barriers com ZGC/Shenandoah
        // (cada leitura de node.next é uma referência load)
        int sum = 0;
        Node cur = head;
        while (cur != null) {
            sum += (int) cur.value;
            cur = cur.next;  // load barrier aqui com ZGC/Shenandoah
        }
        return sum;
    }
}
// Execute com: -XX:+UseZGC, depois -XX:+UseG1GC, compare throughput
// ZGC deve ser ~10-20% mais lento por operação neste benchmark
```

---

## 7. Anti-patterns & armadilhas

### 7.1 "Sub-ms pauses" não significa zero overhead

ZGC tem pauses STW de sub-ms, mas tem **fases concorrentes** que consomem CPU. Durante Concurrent Mark (que pode durar 100-500ms), threads de GC estão rodando em paralelo com a aplicação. Em sistemas com poucos núcleos de CPU (2-4), o GC concorrente pode roubar CPU significativamente.

Em containers com 1-2 CPUs, G1 pode superar ZGC em throughput porque as fases concorrentes do ZGC concorrem com a aplicação por CPU.

### 7.2 ZGC não elimina Full GCs

Em casos extremos (alocação muito rápida, ZGC não consegue coletar antes de heap encher), o ZGC pode ser forçado a fazer um Full GC stop-the-world. O log mostra:

```
[gc] GC(42) Garbage Collection (Allocation Stall)
```

Esse é o sinal de que o ZGC está correndo atrás da taxa de alocação. Solução: aumentar o heap ou reduzir a taxa de alocação.

### 7.3 Shenandoah em heaps muito pequenos

O overhead do forwarding pointer de Shenandoah (8 bytes por objeto) pode ser significativo em workloads com muitos objetos pequenos. Um heap de 256 MB com 10 milhões de objetos gasta 80 MB em forwarding pointers (~30% de overhead de memória).

### 7.4 Esperar comportamento idêntico ao G1

Aplicações que foram tunadass para G1 (ex: com `MaxGCPauseMillis=50` e parâmetros específicos) podem não se comportar da mesma forma com ZGC/Shenandoah. Os dois últimos ignoram maioria das flags do G1. É necessário re-testar e re-validar todo o comportamento.

---

## 8. Casos reais / war stories

### 8.1 ZGC eliminando jitter de trading

Um sistema de market data distribuía quotes para ~1.000 clientes simultaneamente. Com G1, os clientes recebiam quotes com latência de p99.9 = 45ms (GC pauses). Alguns clientes reclamavam de "freezes" periódicos.

Migração para ZGC (JDK 21, Generational):
- p99.9 caiu para 3ms
- Nenhum cliente reportou freeze nos 6 meses seguintes
- CPU overhead: +8% (aceitável dado o benefício)
- Heap overhead: +15% (precisou aumentar de 8 GB para 9.5 GB)

### 8.2 Shenandoah vs ZGC em container Kubernetes

Uma equipe comparou os dois GCs em pods com 4 CPUs e 8 GB de RAM:

| Métrica | G1 | Shenandoah | ZGC |
|---------|-----|-----------|-----|
| p99 latência | 85ms | 8ms | 3ms |
| p99.9 latência | 180ms | 15ms | 6ms |
| CPU médio | 45% | 65% | 58% |
| RSS memória | 5.2 GB | 6.1 GB | 5.7 GB |
| Throughput req/s | 12.000 | 10.400 | 11.200 |

ZGC venceu em latência e throughput. Shenandoah ficou em segundo. G1 teve o maior throughput em termos de CPU efficiency, mas violava o SLO de p99 ≤ 50ms.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Comparar empiricamente G1, ZGC e Shenandoah em termos de latência e throughput, usando um workload real.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Heap: 2 GB (-Xmx2g)
Ferramenta: wrk2 (https://github.com/giltene/wrk2)
Tempo esperado: 90 minutos
```

### 9.3 Servidor de teste

```java
// GCComparisonServer.java — servidor HTTP com alocação realista
import com.sun.net.httpserver.*;
import java.io.*;
import java.net.*;
import java.util.*;
import java.util.concurrent.*;

public class GCComparisonServer {
    static final Map<String, byte[]> CACHE = new ConcurrentHashMap<>();
    
    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 1000);
        server.createContext("/api", exchange -> {
            // Aloca objetos temporários (morrem rápido)
            List<byte[]> temps = new ArrayList<>();
            for (int i = 0; i < 10; i++) {
                temps.add(new byte[10_000]);  // 100 KB total por request
            }
            
            // Retém alguns objetos no "cache" (vivem mais)
            String key = UUID.randomUUID().toString().substring(0, 8);
            CACHE.put(key, new byte[1_000]);  // 1 KB no cache
            
            // Evict entradas antigas para simular cache com tamanho limitado
            if (CACHE.size() > 5000) {
                Iterator<String> it = CACHE.keySet().iterator();
                if (it.hasNext()) { it.next(); it.remove(); }
            }
            
            // Simular processamento (2ms)
            Thread.sleep(2);
            
            byte[] resp = "ok".getBytes();
            exchange.sendResponseHeaders(200, resp.length);
            exchange.getResponseBody().write(resp);
            exchange.getResponseBody().close();
        });
        server.setExecutor(Executors.newFixedThreadPool(50));
        server.start();
        System.out.println("Server started: http://localhost:8080/api");
    }
}
```

### 9.4 Script de comparação

```bash
#!/bin/bash
# gc_comparison.sh

RESULTS_DIR="gc_results"
mkdir -p "$RESULTS_DIR"

run_test() {
  local GC_FLAGS="$1"
  local GC_NAME="$2"
  
  echo "=== Testando: $GC_NAME ==="
  
  # Iniciar servidor
  java $GC_FLAGS \
       -Xmx2g -Xms2g \
       -Xlog:gc:file="$RESULTS_DIR/gc_${GC_NAME}.log" \
       GCComparisonServer &
  SERVER_PID=$!
  
  sleep 15  # warmup
  
  # Carga: 1000 req/s por 60s
  wrk2 -t4 -c50 -d60s -R1000 --latency \
    http://localhost:8080/api \
    > "$RESULTS_DIR/latency_${GC_NAME}.txt"
  
  kill $SERVER_PID
  wait $SERVER_PID 2>/dev/null
  sleep 5
  
  echo "Resultado para $GC_NAME:"
  grep -E "p99|p999|Latency" "$RESULTS_DIR/latency_${GC_NAME}.txt"
  echo "---"
}

javac GCComparisonServer.java

run_test "-XX:+UseG1GC -XX:MaxGCPauseMillis=50" "g1"
run_test "-XX:+UseZGC -XX:+ZGenerational" "zgc"
run_test "-XX:+UseShenandoahGC" "shenandoah"

echo "=== Comparação final ==="
for name in g1 zgc shenandoah; do
  echo -n "$name: "
  grep "99.000%" "$RESULTS_DIR/latency_${name}.txt" | head -1
done
```

### 9.5 Critérios de sucesso

1. ZGC deve ter p99 < 5ms
2. Shenandoah deve ter p99 < 10ms
3. G1 deve ter p99 entre 20-80ms (depende do MaxGCPauseMillis)
4. ZGC deve ter throughput ~10-20% menor que G1 em req/s
5. Confirmar nos logs de GC que ZGC tem STW < 1ms

---

## 10. Leitura adicional canônica

1. **JEP 333 — Z Garbage Collector (ZGC)**
   - https://openjdk.org/jeps/333 — Especificação original e design do ZGC.

2. **JEP 439 — Generational ZGC**
   - https://openjdk.org/jeps/439 — Design e motivação do Generational ZGC (JDK 21+).

3. **JEP 189 — Shenandoah: A Low-Pause-Time Garbage Collector**
   - https://openjdk.org/jeps/189 — Especificação do Shenandoah.

4. **Per Liden, Stefan Karlsson — "ZGC: A Scalable Low-Latency GC" (JVMLS 2018)**
   - Apresentação técnica dos autores. Explica colored pointers em detalhe.

5. **Roman Kennke — "Shenandoah GC in Production" (FOSDEM 2022)**
   - Lições aprendidas com Shenandoah em produção.

6. **Aleksey Shipilëv — "ZGC: What's New in JDK 16-21" (blog.shipilev.net)**
   - Evolução do ZGC versão por versão, com benchmarks comparativos.

7. **GC Handbook — https://gchandbook.org**
   - Capítulo 15 (concurrent GC) cobre os algoritmos de marcação e relocação concorrente usados por ZGC e Shenandoah.

---

## 11. Auto-avaliação

**Questão 1 — Mecanismo:**
Explique como o ZGC usa "colored pointers" para mover objetos enquanto a aplicação está rodando. O que acontece quando uma thread da aplicação tenta ler um objeto que está sendo movido?

**Questão 2 — Comparação:**
Um serviço tem os seguintes requisitos: p99 ≤ 5ms, CPU disponível limitada (2 cores), heap de 4 GB, throughput de 5.000 req/s. Qual GC você escolheria e por quê? Que tradeoffs essa escolha implica?

**Questão 3 — Por que:**
Por que o ZGC (não-geracional) pode ter throughput inferior ao G1 para cargas com alta taxa de alocação de objetos de vida curta? Como o Generational ZGC resolve esse problema?

**Questão 4 — O que aconteceria se:**
Você usa ZGC em um serviço com taxa de alocação de 8 GB/s e heap de 4 GB. O que acontece quando a taxa de alocação excede a capacidade de coleta do ZGC? Quais sinais no log indicam esse problema?

**Questão 5 — Projeto:**
Você precisa decidir entre G1 e ZGC para um serviço com: 16 CPUs, 32 GB de heap, 10.000 req/s, SLO de p99 ≤ 20ms e p99.9 ≤ 100ms. Taxa de alocação medida: 2 GB/s. Descreva: (a) qual seria o comportamento esperado do G1 com MaxGCPauseMillis=20ms (calcule Young Gen size e frequência de GC), (b) qual seria o overhead esperado do ZGC (CPU e memória), (c) sua recomendação final com justificativa.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
O ZGC usa bits altos dos ponteiros de 64 bits (que normalmente não são usados porque o espaço de endereços virtual raramente excede 4 TB) como metadados de cor. Quando um objeto está sendo movido, o GC muda a "boa cor" esperada. Quando uma thread da aplicação lê uma referência com cor "ruim" (que indica estado desatualizado), o hardware gera uma trap (ou o código compilado detecta) e entra no slow path da load barrier. A load barrier verifica a forwarding table (que registra old_address → new_address) e atualiza o ponteiro automaticamente. A thread retorna o endereço novo. Do ponto de vista da aplicação, ela nunca viu um endereço inválido — a barreira tratou a relocação de forma transparente.

**Q2:**
Com apenas 2 cores, ZGC é problemático: suas fases concorrentes (Concurrent Mark, Concurrent Relocate) consomem 1+ core continuamente. Com 2 cores, o GC compete diretamente com a aplicação por CPU, podendo reduzir throughput abaixo de 5.000 req/s. Melhor escolha: G1 com MaxGCPauseMillis=20ms. Tradeoffs: (1) G1 não vai garantir p99 ≤ 5ms (mais realista: 15-30ms), então o SLO pode precisar ser revisado; (2) G1 usa menos CPU em steady state; (3) Se o SLO de 5ms for hard requirement, seria necessário ou mais CPUs (para suportar ZGC) ou rearquitetura da aplicação. Alternativa: Shenandoah também seria problemático com 2 cores. Com 2 cores o G1 bem tunadoss é provavelmente a melhor opção.

**Q3:**
O ZGC não-geracional trata todos os objetos de forma igual. Para cada objeto de curta vida (que morreria no primeiro Young GC do G1), o ZGC ainda precisa: (1) marcá-lo no Concurrent Mark, (2) potencialmente mover região durante Relocate. Isso é muito mais trabalho que simplesmente coletar Eden regions (onde objetos de curta vida vivem). O G1 e outros GCs geracionais exploram a hipótese geracional: 90%+ dos objetos morrem jovens → coletar Eden frequentemente elimina a maioria do lixo com pouco trabalho. O Generational ZGC adiciona uma Young Generation ao ZGC. Objetos jovens são coletados em minor GCs concorrentes mais frequentes e baratos, enquanto objetos velhos ficam para major GCs. Isso recupera eficiência de throughput sem sacrificar as garantias de latência do ZGC.

**Q4:**
Quando a taxa de alocação excede a capacidade de coleta, o ZGC entra em "allocation stall" — threads da aplicação são bloqueadas esperando o GC liberar espaço. Os sinais no log: `GC(N) Garbage Collection (Allocation Stall)` (o GC foi disparado por pressão de alocação, não por timer) e possivelmente `GC(N) Garbage Collection (Proactive)` em volumes crescentes. Em casos extremos: `GC(N) Garbage Collection (System.gc())` ou Full GC stop-the-world. A latência observada vai subir abruptamente — os requests ficam bloqueados esperando o GC terminar. Solução: aumentar o heap (dar mais headroom ao ZGC) ou reduzir a taxa de alocação.

**Q5:**
(a) G1 com MaxGCPauseMillis=20ms: copy bandwidth ≈ 3 GB/s (16 CPUs). Young Gen max = 20ms × 3 GB/s / 1000 = 60 MB. Com heap de 32 GB e regiões de 16 MB: 60 MB / 16 MB ≈ 4 regiões de Young. Taxa de alocação 2 GB/s, Young Gen de 60 MB → intervalo = 60 MB / 2000 MB/s = 30ms. GC overhead = 20ms / (30ms + 20ms) = 40% (inaceitável). Para reduzir overhead: aumentar MaxGCPauseMillis para 50ms → Young Gen de 150 MB → intervalo = 75ms → overhead = 50ms/125ms = 40%. Ainda alto. Para 2 GB/s de alocação e SLO de 20ms, G1 provavelmente não consegue atingir o SLO sem sacrificar muito throughput. (b) ZGC overhead: CPU +10-15% = 1.6-2.4 dos 16 cores em GC concorrente; Memória +10-15% = 32 GB × 1.15 ≈ 37 GB de RAM necessária. (c) Recomendação: ZGC (Generational, JDK 21+). Justificativa: a taxa de alocação de 2 GB/s com Young Gen de 60 MB resulta em G1 com 40% de overhead de GC — inaceitável. ZGC concorrente não tem esse problema (não tem Young Gen fixo no sense do G1, especialmente com Generational ZGC). Com 16 CPUs, o overhead de CPU do ZGC é absorvível (1-2 dos 16 cores). O overhead de memória requer um upgrade de RAM de 32 GB para ~38 GB — justificável pelo ganho em SLO. ZGC garantirá p99 < 5ms e p99.9 < 10ms, muito abaixo do SLO requerido.

</details>
