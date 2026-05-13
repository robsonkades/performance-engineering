# Módulo 2.3.4 — Allocation Profiling: TLAB, Slow Path e Object Churn

> **Pré-requisitos:** módulos 2.3.1 (G1GC Internals), 1.6.1 (JFR e async-profiler), 2.6.2 será visto depois
> **Tempo estimado:** 5 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um serviço de análise de dados tinha GC overhead de 25% — um quarto do tempo de CPU estava em coleta de lixo. O time tentou tunar o G1 sem sucesso. A taxa de alocação era 1,5 GB/s.

A análise com async-profiler `--alloc` mode revelou:

```
Top allocation sites:
42.3%  org.apache.commons.lang3.StringUtils.join() → String[]
23.1%  com.myapp.DataProcessor.formatRow() → StringBuilder (interno)
15.4%  java.util.stream.Collectors.toList() → ArrayList (realocação)
 8.2%  com.myapp.MetricsCollector.record() → double[]
```

O problema não era o GC em si — era a aplicação criando objetos em velocidade absurda. Cada linha de dados gerava: 1 String[], 3+ Strings, 1 ArrayList, 2 double[]. Para 500.000 linhas/segundo, isso resultava em 1,5 GB/s de alocação.

Após otimizações no código (StringBuilder reutilizado, arrays pré-alocados, streaming em vez de collect), a taxa de alocação caiu para 120 MB/s. GC overhead: 2%.

**A lição:** quando o GC overhead está alto, a solução raramente é tunar o GC — é reduzir a taxa de alocação. Para isso, é necessário saber *onde* os objetos estão sendo alocados.

> 📚 **Fonte primária:** Aleksey Shipilëv — "The TLAB Paper" (não publicado, resumido em múltiplos posts); JEP 331 (Low-Overhead Heap Profiling); async-profiler documentation.

---

## 2. Modelo mental

### 2.1 O caminho de alocação: TLAB vs slow path

```
Thread quer alocar objeto N bytes:
    │
    ▼
Cabe no TLAB da thread?
    │
    ├─YES (>95% dos casos): bump pointer no TLAB
    │    ├── Incrementa ponteiro livre do TLAB em N bytes
    │    └── Retorna endereço (custo: ~2-5 instruções, <1ns)
    │
    └─NO (restante do TLAB < N bytes):
         │
         ├── Objeto pequeno mas TLAB cheio:
         │    ├── Requisita novo TLAB do Eden (via slow path)
         │    └── Aloca no novo TLAB
         │
         └── Objeto maior que threshold (>TLAB size):
              ├── Aloca diretamente no Eden (outside TLAB)
              └── Se não cabe no Eden: dispara Young GC

TLAB = Thread Local Allocation Buffer
     = região privada de Eden para cada thread
     = sem sincronização (por isso é tão rápido)
```

### 2.2 Por que identificar alocação importa

Cada MB/s de alocação desnecessária resulta em:
- Mais Young GC (menor intervalo entre GCs)
- Mais promoção se objetos sobrevivem
- Mais Mixed GC (Old Gen enche mais rápido)
- Mais pressão de cache (novos objetos invalidam cache lines)

**A hierarquia de otimização de GC:**
```
1. Reduzir taxa de alocação (maior impacto)
2. Reduzir taxa de promoção (segundo maior impacto)
3. Tunar parâmetros do GC (menor impacto)
```

---

## 3. Mecânica interna

### 3.1 TLAB: estrutura e tamanho

Cada thread Java tem seu próprio TLAB — um bloco contíguo dentro do Eden:

```
Eden region (G1):
┌─────────────────────────────────────────────┐
│ TLAB Thread-1 │ TLAB Thread-2 │ Free │ ... │
│ [start][top][end] │ ...         │      │     │
└─────────────────────────────────────────────┘

Campos de cada TLAB:
- start: início do TLAB
- top:   próximo endereço livre (bump pointer)
- end:   fim do TLAB (sem include zona de desperdício)
- waste: área entre top e end deixada sem usar no refill
```

**Algoritmo de alocação no TLAB:**
```c
// Pseudocódigo da alocação rápida
Object* allocate(size_t size) {
    Thread* t = current_thread();
    HeapWord* result = t->tlab.top;
    HeapWord* new_top = result + size;
    
    if (new_top <= t->tlab.end) {
        t->tlab.top = new_top;  // bump pointer
        return result;           // alocação bem-sucedida
    }
    
    return allocate_slow(size);  // TLAB cheio ou objeto grande
}
```

**Tamanho do TLAB:**
- Calculado dinamicamente pelo JVM
- Default: proporcional ao tamanho do Eden / número de threads
- Flags: `-XX:TLABSize`, `-XX:MinTLABSize`, `-XX:MaxTLABSize`
- Típico: 1-4 MB por thread

> 💡 **Insight:** TLABs maiores = menos refills (menos slow paths) mas mais fragmentação (cada TLAB deixa espaço desperdiçado no fim). O JVM auto-calibra o tamanho do TLAB baseado no histórico de uso.

### 3.2 Slow path de alocação

Quando o TLAB não tem espaço, a JVM executa o "slow path":

1. **Retire o TLAB atual:** O espaço não usado é marcado como "dead" (preenche com zeros ou dummy object para varredura de heap)
2. **Solicitar novo TLAB do Eden:** Operação que requer sincronização com outras threads (exclusão mútua no ponteiro de topo do Eden)
3. **Alocar no novo TLAB**

O slow path é ~100-1000× mais lento que o fast path (requer sincronização).

**Quando o slow path é frequente:**
- Objetos grandes (maiores que ~0.5% do TLAB size)
- Muitas threads alocando simultaneamente (esgotam Eden rápido)
- Objetos de tamanhos muito variados (TLAB fica cheio com objetos pequenos)

### 3.3 Alocação outside TLAB (large objects)

Objetos maiores que `TLABSize × 0.5` (threshold configurável via `-XX:TLABRefillWasteFraction`) são alocados diretamente no Eden, fora do TLAB:

```
Objeto de 10 MB em TLAB de 2 MB:
→ Aloca diretamente no Eden (sem usar TLAB)
→ Requer sincronização (acesso ao Eden bump pointer)
→ Se Eden não tem 10 MB contíguos: Young GC

Objetos G1 humongous (> 50% da região):
→ Alocação em regiões Humongous (Old Gen)
→ Não passa pelo TLAB
```

### 3.4 Como identificar o tipo de alocação

```bash
# Flags de diagnóstico de TLAB (habilita logging):
java -XX:+TraceTLAB -XX:PrintTLAB \
  -jar app.jar 2>&1 | head -100

# Output:
# TLAB: gc thread: 0x0000...  [id: 12] desired_size: 2048KB...
# TLAB: slow allocs: 3  refills: 1  waste: 0.4%  alloc: 99.6%

# slow allocs: número de alocações que foram pelo slow path
# refills: número de vezes que o TLAB foi trocado
# waste: % desperdiçada no fim dos TLABs antigos
```

---

## 4. Como observar (instrumentação)

### 4.1 async-profiler: allocation profiling

```bash
# Modo alloc: captura onde objetos estão sendo alocados
./profiler.sh -e alloc -d 30 -o flamegraph -f alloc.html <pid>

# Alternativa: incluir alloc no profile junto com CPU
./profiler.sh start -e cpu,alloc <pid>
./profiler.sh stop -o flamegraph -f combined.html <pid>

# Formato de saída alternativo: jfr (pode abrir no JMC)
./profiler.sh -e alloc -d 30 -o jfr -f alloc.jfr <pid>
```

**Interpretando o flamegraph de alocação:**
- Largura das caixas = proporção de bytes alocados (não número de objetos)
- Olhar a "cauda" (topo das caixas) — onde os objetos são criados
- Identificar os tipos mais pesados: `byte[]` e `char[]` indicam Strings

### 4.2 JFR: JVMTI Heap Profiling (JEP 331)

```bash
# JFR com allocation profiling:
jcmd <pid> JFR.start \
  settings=default \
  +jdk.ObjectAllocationInNewTLAB#enabled=true \
  +jdk.ObjectAllocationOutsideTLAB#enabled=true \
  duration=60s \
  filename=alloc.jfr

# No JMC: aba "Memory" → "Allocation" → "By Class"
# Mostra: classe do objeto, tamanho total alocado, stack trace de alocação
```

### 4.3 Analisando JFR programaticamente

```java
// Analisar allocation events do JFR
import jdk.jfr.consumer.*;
import java.nio.file.*;
import java.util.*;
import java.util.stream.*;

public class AllocationAnalyzer {
    public static void main(String[] args) throws Exception {
        Path jfrPath = Path.of(args[0]);
        
        Map<String, Long> allocationsByClass = new HashMap<>();
        
        try (RecordingFile rf = new RecordingFile(jfrPath)) {
            rf.readAllEvents().stream()
                .filter(e -> e.getEventType().getName().startsWith("jdk.ObjectAllocation"))
                .forEach(e -> {
                    String className = e.getClass("objectClass").getName();
                    long size = e.getLong("allocationSize");
                    allocationsByClass.merge(className, size, Long::sum);
                });
        }
        
        System.out.println("Top 20 allocators by bytes:");
        allocationsByClass.entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .limit(20)
            .forEach(e -> System.out.printf("  %,10d bytes  %s%n",
                e.getValue(), e.getKey()));
    }
}
```

### 4.4 jcmd para snapshot de alocação

```bash
# Histograma de objetos no heap (instantâneo):
jcmd <pid> GC.class_histogram | head -30

# Output:
#  num     #instances    #bytes  class name (module)
#  ---     ----------    ------  -----
#    1:       2345678  93827120  byte[]
#    2:       1234567  19752072  java.lang.String
#    3:        345678  11061696  java.util.HashMap$Node

# Diferença entre dois momentos (para ver o que está sendo alocado):
jcmd <pid> GC.class_histogram > before.txt
sleep 30
jcmd <pid> GC.class_histogram > after.txt
diff before.txt after.txt
```

---

## 5. Como medir corretamente

### 5.1 Taxas de alocação: três maneiras de medir

**Método 1: GC logs (mais simples)**
```python
# Taxa = Eden alocado / intervalo entre GCs
# (do script do módulo 2.3.2)
alloc_rate = eden_size_mb / gc_interval_seconds  # MB/s
```

**Método 2: JFR allocation events (mais preciso)**
```bash
# Gera eventos de alocação com stack trace
# Sampling: amostras a cada 1 MB de alocação por padrão
# Para ajustar: -XX:FlightRecorderOptions=stackdepth=64
```

**Método 3: async-profiler com rate**
```bash
# Amostrar a cada 100 KB de alocação:
./profiler.sh -e alloc --alloc 100k -d 30 -o flamegraph -f alloc.html <pid>
# --alloc N: amostra a cada N bytes alocados
```

### 5.2 Armadilha: alocação vs garbage

JFR e async-profiler medem **alocação** — não "garbage". Um método que aloca muito mas retém todos os objetos não é problema. Um método que aloca moderadamente mas os objetos morrem rápido é irrelevante para o GC.

O que importa para GC overhead é:
1. Objetos que MORREM no Young Gen (causam Young GC work)
2. Objetos que SOBREVIVEM para Old Gen (causam Mixed GC)

Para separar: comparar alocação total com taxa de promoção. Se promoção << alocação, os objetos morrem jovens — o problema é throughput de GC, não promoção.

### 5.3 Identificando object churn

**Object churn** = alta taxa de criação + destruição de objetos de mesma classe.

```bash
# JFR pode identificar churn (objetos criados e GC'd rapidamente):
# Em JMC: aba "Memory" → "Garbage Collection" → filtrar por classe
# Objetos com alto alloc rate + não aparecem no heap dump → churn

# Alternativa: comparar GC.class_histogram antes e depois de um GC Young
# Objetos que desaparecem entre os dois snapshots são o churn
```

---

## 6. Tuning & decisões

### 6.1 Estratégias para reduzir alocação

**Padrão 1: Object pooling**

```java
// PROBLEMA: alocando frequentemente objetos pesados
for (Request req : requests) {
    StringBuilder sb = new StringBuilder(256);  // nova instância por request
    formatResponse(sb, req);
}

// SOLUÇÃO: pool com ThreadLocal
private static final ThreadLocal<StringBuilder> SB_POOL = 
    ThreadLocal.withInitial(() -> new StringBuilder(256));

for (Request req : requests) {
    StringBuilder sb = SB_POOL.get();
    sb.setLength(0);  // reutilizar
    formatResponse(sb, req);
}
```

**Padrão 2: Evitar autoboxing em hot paths**

```java
// PROBLEMA: boxar/desboxar em loop hot
Map<String, Long> counters = new HashMap<>();
for (Event event : events) {
    counters.merge(event.type(), 1L, Long::sum);  // aloca Long por merge
}

// SOLUÇÃO: usar coleções primitivas
// com Eclipse Collections ou fastutil:
MutableLongObjectMap<Long> counters = LongObjectMaps.mutable.empty();
// Ou com Java nativo: array indexado se keys são previsíveis
long[] counters = new long[EventType.values().length];
for (Event event : events) {
    counters[event.type().ordinal()]++;
}
```

**Padrão 3: Streaming vs collecting**

```java
// PROBLEMA: coletar para lista só para iterar
List<Result> results = items.stream()
    .map(this::process)
    .collect(Collectors.toList());  // aloca ArrayList + backing array
results.forEach(this::publish);

// SOLUÇÃO: pipe direto (sem coleção intermediária)
items.stream()
    .map(this::process)
    .forEach(this::publish);
// Nenhuma alocação intermediária de lista
```

**Padrão 4: Strings e concatenação**

```java
// PROBLEMA: concatenação em loop
String result = "";
for (String part : parts) {
    result += part;  // aloca novo String + StringBuilder a cada iteração
}

// SOLUÇÃO: StringBuilder pré-dimensionado
int estimatedSize = parts.stream().mapToInt(String::length).sum();
StringBuilder sb = new StringBuilder(estimatedSize);
for (String part : parts) {
    sb.append(part);
}
String result = sb.toString();
```

**Padrão 5: Arrays vs ArrayList para tamanho conhecido**

```java
// Se o tamanho é conhecido: usar array (sem backing array, sem resize)
Result[] results = new Result[items.size()];
for (int i = 0; i < items.size(); i++) {
    results[i] = process(items.get(i));
}

// vs ArrayList que pode realocar backing array 3-4 vezes durante build
List<Result> list = new ArrayList<>(items.size());  // pré-alocar com capacidade!
```

### 6.2 Quando object pooling não vale a pena

Pool de objetos era essencial em Java < 6 quando a alocação era lenta. Hoje, com TLAB, alocação é quase gratuita para objetos pequenos. Pool de objetos tem custos:
- Sincronização ao pegar/devolver do pool
- Limpeza do estado do objeto antes de reutilizar
- Complexidade de código e bugs de "objeto com estado antigo"

**Vale a pena poolear quando:**
- Objetos têm custo de inicialização alto (conexões, sockets, buffers de I/O)
- Objetos são "grandes" (> 1 KB) e alocados com alta frequência
- O pool tem taxa de hit > 90% (caso contrário, a fração de misses cria mais overhead)

**Não vale a pena poolear:**
- Strings, wrappers (Integer, Long, etc.)
- DTOs simples com apenas campos primitivos
- Qualquer objeto alocado < 1.000 vezes/segundo

### 6.3 Flags de TLAB para diagnóstico

```bash
# Ativar logging de TLAB (apenas para diagnóstico, muito verboso):
java -Xlog:tlab=trace:file=tlab.log \
  -jar app.jar

# Métricas importantes no log:
# "refills" alto: TLAB sendo trocado frequentemente (objeto grande ou TLAB muito pequeno)
# "waste" alto: TLAB desperdiçando espaço (muitos objetos medianos que não cabem no final)
# "slow_allocs" alto: muitas alocações fora do TLAB

# Ajustar TLAB size (raramente necessário):
java -XX:TLABSize=4m -XX:MinTLABSize=1m -XX:MaxTLABSize=8m \
  -jar app.jar
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Poolear objetos pequenos de vida curta

```java
// ANTI-PADRÃO: pool de DTOs triviais
// Custo: sincronização + complexidade + bugs
// Benefício: quase zero (TLAB é mais rápido que pool CAS)
Pool<DataPoint> pool = new ConcurrentObjectPool<>(DataPoint::new, 1000);

DataPoint dp = pool.borrow();
dp.set(timestamp, value);
process(dp);
pool.return(dp);  // fácil de esquecer → memory leak
```

### 7.2 String.intern() como "otimização"

```java
// PROBLEMA: intern() parece uma boa ideia para strings repetidas
// mas coloca strings no String Pool (off-heap em JDK 7+, in-heap em JDK 8+)
// que não é coletado eficientemente
String key = userInput.intern();

// MELHOR: usar HashMap<String, String> como cache manual se necessário
// ou simplesmente não internar (deixar a JVM fazer JIT de equals()
```

### 7.3 Finalizers e WeakReferences criando alocação extra

Objetos com `finalize()` sobreescrito são promovidos para uma fila de finalização antes de serem coletados, aumentando sua vida e o custo de coleta. Em JDK 18+, `finalize()` está deprecated.

```java
// EVITAR: finalize() cria overhead de GC
@Override
protected void finalize() { cleanup(); }

// USAR: try-with-resources ou Cleaner
private final Cleaner.Cleanable cleanable;
MyClass() {
    cleanable = Cleaner.create().register(this, () -> cleanup());
}
```

### 7.4 Streams gerando mais garbage do que o esperado

Nem todo uso de Stream é gratuito:

```java
// Cada operação encadeada cria um objeto de stream intermediário:
long count = list.stream()           // Stream alocado
    .filter(x -> x > 0)             // StatelessOp alocado
    .mapToInt(Integer::intValue)     // IntStream alocado
    .filter(x -> x < 100)           // IntStream$1 alocado
    .count();

// O JIT geralmente pode eliminar essas alocações (scalar replacement)
// mas em código interpretado ou não-compilado, podem ser reais
// Para loops hot com streams: verificar se JIT está eliminando
```

---

## 8. Casos reais / war stories

### 8.1 O serviço com alocação em JSON

Um API gateway deserializava/reserializava JSON para cada request. O async-profiler revelou:

```
Top allocators (% bytes):
35% com.fasterxml.jackson.core.util.TextBuffer → char[]
28% com.fasterxml.jackson.databind.node.ObjectNode → HashMap$Node
18% java.lang.String → char[]/byte[]
12% com.fasterxml.jackson.core.io.SegmentedStringWriter → byte[]
```

Taxa de alocação: 800 MB/s. 93% era da deserialização/serialização de JSON.

Solução: usar serialização binária (Protobuf) para comunicação interna, mantendo JSON apenas nas bordas do sistema. Taxa de alocação caiu para 80 MB/s. GC overhead: 18% → 2%.

### 8.2 O loop de logging que destruía performance

Um serviço de monitoramento logava métricas a 10.000/segundo:

```java
log.info("Metric: " + metricName + " = " + value + " at " + timestamp);
```

Cada chamada criava: 3 String concatenações + 1 String final + boxing de `value` (double → Double) + boxing de `timestamp` (long → Long) = ~6 alocações por log.

Total: 60.000 alocações/segundo = 60 MB/s de alocação só de logs.

Solução:
```java
// Lazy evaluation: string só é construída se DEBUG está ativo
log.info("Metric: {} = {} at {}", metricName, value, timestamp);
// SLF4J parametrizado: sem alocação quando nível não está ativo
// Quando ativo: alocação controlada pelo framework
```

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Identificar os principais sites de alocação de uma aplicação usando async-profiler e JFR, e aplicar otimizações que reduzam a taxa de alocação em > 50%.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
async-profiler 3.0+
Tempo esperado: 90 minutos
```

### 9.3 Aplicação para otimizar

```java
// AllocationLab.java — tem vários anti-padrões de alocação
import java.util.*;
import java.util.stream.*;

public class AllocationLab {
    
    record DataPoint(String name, double value, long timestamp) {}
    
    static List<DataPoint> generateData(int n) {
        List<DataPoint> data = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            // Anti-padrão 1: String concatenation em loop
            String name = "metric_" + i % 100 + "_" + (i % 10);
            data.add(new DataPoint(name, Math.random(), System.currentTimeMillis()));
        }
        return data;
    }
    
    static Map<String, Double> aggregateByName(List<DataPoint> data) {
        // Anti-padrão 2: collect para lista antes de agrupar
        return data.stream()
            .collect(Collectors.groupingBy(
                DataPoint::name,
                Collectors.averagingDouble(DataPoint::value)
            ));
    }
    
    static String formatReport(Map<String, Double> aggregated) {
        // Anti-padrão 3: String concatenação no loop
        String report = "Report:\n";
        for (Map.Entry<String, Double> entry : aggregated.entrySet()) {
            report += entry.getKey() + ": " + String.format("%.4f", entry.getValue()) + "\n";
        }
        return report;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        
        int iterations = 0;
        long startMs = System.currentTimeMillis();
        
        while (true) {
            List<DataPoint> data = generateData(10_000);
            Map<String, Double> aggregated = aggregateByName(data);
            String report = formatReport(aggregated);
            iterations++;
            
            if (iterations % 100 == 0) {
                System.out.println("Iterations: " + iterations +
                    " in " + (System.currentTimeMillis() - startMs) + "ms");
            }
        }
    }
}
```

### 9.4 Procedimento

```bash
# Compilar e iniciar
javac AllocationLab.java
java -Xmx512m AllocationLab &
PID=$!

# Perfil de alocação por 30 segundos
./profiler.sh -e alloc -d 30 -o flamegraph -f alloc_before.html $PID

# Parar
kill $PID
```

Identificar os 3 principais sites de alocação no flamegraph. Depois, implementar as otimizações:
1. Pré-alocar StringBuilder e reutilizar
2. Usar `new DataPoint[]` em vez de ArrayList quando tamanho é conhecido
3. Usar `Collectors.toUnmodifiableMap()` com computação direta em vez de averaging

```bash
# Re-perfilar após otimizações
java -Xmx512m AllocationLabOptimized &
PID=$!
./profiler.sh -e alloc -d 30 -o flamegraph -f alloc_after.html $PID
kill $PID
```

### 9.5 Critérios de sucesso

1. Identificar corretamente os 3 maiores sites de alocação antes das otimizações
2. As otimizações devem reduzir a taxa de alocação total em > 50%
3. O flamegraph pós-otimização deve mostrar distribuição diferente dos sites de alocação
4. O número de iterações/segundo deve aumentar em > 30%

---

## 10. Leitura adicional canônica

1. **JEP 331 — Low-Overhead Heap Profiling**
   - https://openjdk.org/jeps/331 — API de profiling de heap para JVM agents.

2. **Aleksey Shipilëv — "Java Objects Inside Out" (blog.shipilev.net, 2016)**
   - Layout de objetos em memória, TLABs, e custo de alocação.

3. **async-profiler README — "Allocation Profiling"**
   - https://github.com/async-profiler/async-profiler/blob/master/docs/AllocationsPage.md

4. **Martin Thompson — "Object Layout and Performance" (QCon 2012)**
   - Como a localidade de cache relaciona com alocação e layout de objetos.

5. **Richard Warburton, Raoul-Gabriel Urma — "Modern Java in Action" (Manning, 2019)**
   - Capítulo sobre streams e quando evitá-los em hot paths.

6. **Nitsan Wakart — "The TLAB" (psy-lob-saw.blogspot.com)**
   - Série de posts sobre TLAB com benchmarks e análise de código fonte.

---

## 11. Auto-avaliação

**Questão 1 — Mecanismo:**
Explique por que a alocação de objetos via TLAB é quase gratuita em termos de CPU. O que acontece quando o TLAB está cheio e precisa ser trocado?

**Questão 2 — Diagnóstico:**
O async-profiler alloc mode mostra que `byte[]` representa 70% da alocação total. Quais são as causas mais comuns de alocação massiva de `byte[]` em aplicações Java? Como você investigaria qual código específico é responsável?

**Questão 3 — Por que:**
Por que `list.stream().filter(...).collect(Collectors.toList())` pode gerar mais garbage que um loop `for` equivalente? Em quais condições o JIT elimina esse garbage?

**Questão 4 — O que aconteceria se:**
Você tem uma aplicação com taxa de alocação de 2 GB/s e TLAB de 2 MB por thread com 100 threads. Quantas trocas de TLAB por segundo ocorrem em média por thread? Se o slow path leva 1μs, qual é o overhead total de troca de TLAB?

**Questão 5 — Projeto:**
Um pipeline de processamento de dados processa 100.000 events/segundo. O async-profiler mostra que `HashMap$Node` é o maior alocador (40% do total). Analisando o código, você descobre que cada event gera um HashMap temporário com ~5 entries para armazenar metadados, usado apenas durante o processamento de um único event. Proponha 3 estratégias para reduzir essa alocação, analise os trade-offs de cada uma, e indique qual você recomendaria.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
O TLAB é uma região privada por thread — sem sincronização. A alocação é apenas: (1) verificar se top + size ≤ end, (2) incrementar o ponteiro top. Isso é 2-5 instruções assembly — equivalente a ~1ns. Quando o TLAB está cheio: a thread entra no slow path, que requer: (1) zerar o espaço restante do TLAB antigo (para que o GC possa escanear o heap linearmente); (2) adquirir lock ou usar CAS atômico para alocar novo bloco no Eden; (3) atualizar os ponteiros do TLAB. Esse processo leva ~100-1000ns — 100-1000× mais lento que o fast path.

**Q2:**
Causas comuns de alocação de `byte[]`: (1) Serialização/deserialização (Jackson, Protobuf, Avro) — cada campo string cria byte[]; (2) I/O buffers (leitura de InputStream, escrita em OutputStream) — BufferedInputStream aloca byte[] interno; (3) String.getBytes() — cria byte[] para cada conversão; (4) Logging com SLF4J parametrizado — o MessageFormatter cria byte[] temporários; (5) Frameworks web (Netty, Tomcat) — buffers de request/response. Para investigar: o flamegraph do async-profiler com `--alloc` mostra o stack trace exato. Filtrar por `byte[]` nas classes mostradas. Tipicamente: `com.fasterxml.jackson.*` → Jackson; `io.netty.*` → Netty buffers.

**Q3:**
`stream().filter().collect()` gera objetos intermediários: o próprio Stream object, StatelessOp para filter, um ReferencePipeline, e o Collector com seu supplier (ArrayList). Na prática, o JIT (C2 com escape analysis) pode eliminar essas alocações por scalar replacement — se os objetos não escapam da análise local. A condição para eliminação: o método é suficientemente pequeno para ser inlineado pelo JIT, e os objetos de stream não escamam para fora do escopo do inline. Em código interpretado ou em métodos muito grandes (acima do limite de inline), as alocações são reais. Use JMH com -prof gc para verificar se há alocações residuais.

**Q4:**
Taxa de alocação total = 2 GB/s. Alocação por thread = 2 GB/s / 100 threads = 20 MB/s por thread. Tamanho do TLAB = 2 MB. Trocas de TLAB por segundo por thread = 20 MB/s / 2 MB = 10 trocas/s. Total de trocas = 10 × 100 = 1.000 trocas/s. Overhead de troca = 1.000 × 1μs = 1ms/s = 0.1% do tempo. Esse overhead é negligível. A alocação via TLAB é eficiente mesmo a 2 GB/s porque as trocas são infrequentes em relação ao número de alocações (cada troca "compra" 2 MB de capacidade de alocação rápida).

**Q5:**
Estratégia 1: HashMap pré-alocado por ThreadLocal. Criar um HashMap<String, Object>(8) por thread, limpar antes de reutilizar. Trade-off: código mais complexo, risco de "estado antigo" se a limpeza for esquecida, não funciona com paralelismo. Recomendado quando o HashMap tem estrutura muito fixa. Estratégia 2: Usar uma classe de dados simples (record ou classe com campos nomeados). Se os metadados são sempre os mesmos 5 campos com nomes conhecidos, usar um record `Metadata(String a, String b, ...)` em vez de HashMap genérico. Trade-off: menos flexível se os metadados variam, mas alocação muito menor (apenas o record, sem HashMap$Node × 5). Recomendado se os campos são conhecidos em compile time. Estratégia 3: Passar os metadados como parâmetros em vez de coletar em objeto. Se o processamento é pipeline (event → processStep1 → processStep2), passar metadados como parâmetros extras em vez de criar HashMap. Trade-off: assinaturas de métodos ficam mais longas, menos composável. Funciona bem para pipelines lineares simples. **Recomendação:** Estratégia 2 (record) se os 5 campos são fixos. É a mais segura, sem riscos de reutilização de estado, e reduz a alocação de HashMap$Node×5 para zero (o record é um único objeto com 5 campos).

</details>
