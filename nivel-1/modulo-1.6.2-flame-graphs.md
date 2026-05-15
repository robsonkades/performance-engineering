# Módulo 1.6.2 — Flame Graphs: Leitura e Interpretação

> **Pré-requisitos:** Módulo 1.6.1 (JFR e async-profiler: Primeiros Passos)
> **Tempo estimado:** 3–4 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Você rodou async-profiler por 60 segundos. O resultado: 50.000 linhas de stack traces com contagens. Como encontrar o bottleneck nesse volume de dados?

Antes de flame graphs, performance engineers analisavam dados de profiling em tabelas de métodos ordenadas por tempo. Funciona para bottlenecks simples — o método mais lento no topo. Mas não responde: **por que** esse método é chamado? **Quem** o chama? **Qual** caminho de execução consome mais tempo?

Flame graphs, criados por Brendan Gregg em 2011 enquanto estava na Joyent investigando um problema de CPU no MySQL para um cliente, transformaram dados de profiling em uma visualização onde o bottleneck principal é literalmente o **retângulo mais largo** na imagem. Engineers treinados identificam bottlenecks em segundos em vez de horas — com contexto completo da call stack.

### Por que isso importa

Flame graphs são a **língua universal de performance engineering**. Qualquer ferramenta de profiling moderna pode gerar um, e qualquer engineer de performance pode lê-lo. Saber ler flame graphs bem é a diferença entre:

- Encontrar o bottleneck real vs. otimizar o que parece lento.
- Diagnosticar em minutos vs. debater em horas.
- Detectar regressões introduzidas por um PR específico vs. perceber semanas depois.

### Impacto real em produção

| Situação | Como flame graph resolve |
|---|---|
| CPU alta inexplicável | Frame largo no topo = hotspot exato |
| Latência alta com CPU baixa | Wall-clock flame graph mostra onde o tempo real vai |
| GC frequente | Allocation flame graph mostra o callsite exato |
| Regressão após deploy | Differential flame graph mostra o que mudou |
| Lock contention | Lock flame graph mostra qual lock e quem o chama |

### Sintomas de falta de habilidade em flame graphs

- Equipe analisa tabelas de métodos e perde contexto de quem chama quem.
- Otimização focada em métodos pequenos no topo da tabela (que são chamados por código pesado, não vice-versa).
- Regressões de performance não detectadas porque ninguém compara flame graphs entre versões.
- Tempo gasto em flame graphs de CPU quando o problema é I/O (necessita wall-clock).

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**Flame graph:** representação visual hierárquica de stack traces acumulados. Cada frame na call stack vira um retângulo. A largura é proporcional ao número de amostras em que aquele frame apareceu. Criado por Brendan Gregg (2011).

**Collapsed stack:** formato textual intermediário que representa stack traces agregados. Uma linha por stack trace único, com frames separados por `;` e contagem de amostras ao final.

**Frame (quadro):** retângulo no flame graph que representa um método/função em um nível específico da call stack.

**Hotspot:** método no topo do flame graph (folha) com largura significativa — consome diretamente tempo de CPU sem delegar a filhos.

**Platô (plateau):** frame largo cujos filhos somam menos que ele mesmo — parte do tempo é gasto diretamente no método, não apenas em seus filhos. Sinal de hotspot real.

**Torre (tower):** stack muito profunda com frames estreitos — overhead de abstração (frameworks, reflexão). O tempo real está em algum frame no topo.

**Differential flame graph:** subtração visual de dois flame graphs — mostra em vermelho o que cresceu e em azul o que diminuiu entre as duas versões.

**Off-CPU flame graph:** flame graph de wall-clock de threads bloqueadas (fora da CPU) — mostra onde threads passam tempo em I/O, locks, ou sleep.

### Terminologia técnica

| Termo | Significado |
|---|---|
| Eixo X | Tempo acumulado de amostras (NÃO cronológico) |
| Eixo Y | Profundidade da call stack (frames empilhados) |
| Largura | Proporção de amostras — quanto tempo naquele frame e seus filhos |
| Folha (leaf) | Frame no topo sem filhos — código que realmente executa |
| Raiz (root) | Frame na base — thread entry point |
| Frame colorido | Cor é arbitrária (geralmente por pacote ou aleatória) — não tem semântica de urgência |
| `[unknown]` | Frame sem símbolo disponível (JIT inlined, nativo sem debug info) |
| `[stub]` | Stub interno do HotSpot (arraycopy, write barriers) |
| Collapsed format | `método1;método2;método3 N` onde N = número de amostras |

### Tipos de flame graphs

| Tipo | Evento amostrado | O que revela | Quando usar |
|---|---|---|---|
| **CPU** | Thread ativa em CPU | Hotspot de processamento | CPU alta, throughput baixo |
| **Allocation** | Alocações de objetos | Pressão de GC, objetos temporários | GC frequente, heap crescendo |
| **Wall-clock** | Todas as threads | Tempo real (CPU + I/O + sleep) | Latência alta, diagnóstico geral |
| **Off-CPU** | Threads bloqueadas | I/O, locks, sleep | Latência alta com CPU baixa |
| **Lock** | Eventos de lock/monitor | Contenção de synchronized/Lock | Threads em WAITING frequente |
| **Cache-miss** | LLC cache misses | Localidade de dados, acesso aleatório | CPU alta com throughput inexplicável |

---

## 3. Base Teórica

### Como collapsed stacks se tornam flame graphs

O pipeline de geração é determinístico:

```
1. COLETA: profiler amostras stacks
   a cada 10ms → "onde está a thread?"
   → Thread A: [main → processOrder → readValue → parse]
   → Thread A: [main → processOrder → readValue → parse]
   → Thread A: [main → processOrder → serialize → toJSON]

2. AGREGAÇÃO: contar por stack único
   "main;processOrder;readValue;parse" = 2 amostras
   "main;processOrder;serialize;toJSON" = 1 amostra

3. COLLAPSED FORMAT:
   main;processOrder;readValue;parse 2
   main;processOrder;serialize;toJSON 1

4. RENDERING: para cada linha, empilhar retângulos
   - y = profundidade do frame (posição na pilha)
   - x = acumulado das contagens anteriores (mesmo nível)
   - width = contagem do frame
   - Ordenação: alfabética dentro do mesmo pai (não temporal!)
```

### Álgebra de flame graphs: o que a largura significa

```
Se frame A tem largura W(A) e filhos B₁, B₂, ..., Bₙ:

  W(A) = W(B₁) + W(B₂) + ... + W(Bₙ) + W_próprio(A)

  W_próprio(A) = tempo gasto DIRETAMENTE em A (não em filhos)
               = W(A) - Σ W(Bᵢ)

Exemplo:
  processOrder(): largura = 70%
    readValue():    largura = 45%
    serialize():    largura = 20%
  
  W_próprio(processOrder) = 70% - 45% - 20% = 5%
  → processOrder() em si consome 5% — a maior parte passa adiante
  → O hotspot real está em readValue() ou serialize()
```

**Implicação:** um frame largo não é necessariamente o problema — pode apenas ser o caminho por onde o problema passa. Os **filhos largos** são os hotspots reais.

### Lei de Amdahl aplicada a flame graphs

A Lei de Amdahl (módulo 1.1.1) quantifica o impacto de otimizar um frame específico:

```
Speedup = 1 / (1 - p + p/s)

p = fração do tempo no frame a ser otimizado (largura no flame graph)
s = speedup do frame após otimização

Exemplo: readValue() = 45% do tempo (p = 0.45)
  Eliminar completamente (s → ∞): Speedup = 1/(1 - 0.45) = 1.82× (82% mais rápido)
  Reduzir para metade (s = 2):    Speedup = 1/(0.55 + 0.225) = 1.29× (29% mais rápido)
  
Frame de 2% do tempo:
  Eliminar completamente (s → ∞): Speedup = 1/(0.98) = 1.02× (2% mais rápido — irrelevante)
```

**Regra prática:** nunca otimize um frame com < 5% de largura antes de tratar os frames maiores.

### Distribuição de amostras e significância estatística

Com sampling a 100 Hz por 60s:

```
Total de amostras = 100 Hz × 60s = 6.000 por thread

Para um frame com largura W%:
  Amostras observadas: M = W% × 6000
  
  W = 50%  → M = 3000 amostras → Erro padrão: ±0.6%  (confiável)
  W = 10%  → M =  600 amostras → Erro padrão: ±1.2%  (confiável)
  W =  1%  → M =   60 amostras → Erro padrão: ±0.4%  (marginalmente confiável)
  W =  0.1%→ M =    6 amostras → Erro padrão: ±0.1%  (ruído — ignorar)

Regra: frames com < 10 amostras são ruído estatístico.
Aumentar duração ou frequência para frames raros.
```

---

## 4. Funcionamento na JVM

### Padrões visuais específicos de Java

**Padrão 1 — Torre de frameworks:**

```
                    ┌────┐
                    │biz │ ← código de negócio (estreito, difícil de ver)
          ┌─────────┴────┴──────────┐
          │    ProxyInvoker         │
     ┌────┴────────────────────────┴────┐
     │        AopUtils                 │
┌────┴────────────────────────────────┴─┐
│        DispatcherServlet              │
└────────────────────────────────────────┘
```

Call stack profunda (20–50 frames) com código de negócio minúsculo no topo. Indica overhead de AOP, proxy dinâmico (Spring), ou reflexão. Causa: CGLIB proxy, `@Transactional`, `@Async`, interceptors em cadeia.

**Padrão 2 — Platô de biblioteca:**

```
┌─────────────────────────────────────────┐
│   ObjectMapper.writeValueAsString       │ ← platô largo: 60% do CPU
├──────────────────────┬──────────────────┤
│ BeanSerializer       │ MapSerializer    │
└──────────────────────┴──────────────────┘
```

Uma biblioteca dominando o tempo. Verificar: está sendo usado corretamente? Instância compartilhada? Dados desnecessários sendo serializados?

**Padrão 3 — Explosão lateral (mega-polimorfismo):**

```
┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
│A │B │C │D │E │F │G │H │I │J │K │L │ ← muitos filhos estreitos
└──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
         processItem()
```

Muitos filhos estreitos no mesmo pai. Indica polimorfismo megamórfico (JIT não consegue inlinar) ou muitas rotas de código diferentes com tempo similar. Frequente em sistemas de plugins, visitors, ou estratégias.

**Padrão 4 — Pico de GC:**

```
          ┌──────────┐
          │ G1Young  │ ← GC pause aparece como pico
     ┌────┴──────────┴────┐
     │  GarbageCollector  │
┌────┴────────────────────┴────┐
│        [GC thread]           │
└──────────────────────────────┘
```

Em CPU flame graph de GC threads, indica pausas frequentes. Verificar no allocation flame graph qual código gera os objetos que causam o GC.

### Como inlining afeta flame graphs

Quando o JIT C2 inlina um método, ele desaparece como frame separado:

```
Código Java:          Flame graph SEM inlining:     COM inlining do JIT:
                      
processOrder()        ┌──────────────────────┐      ┌────────────────────────────┐
  validate(item)      │ validate()           │      │ processOrder()             │
  compute(item)       ├──────────────────────┤      │ (validate + compute        │
  return result       │ compute()            │      │  "desapareceram")          │
                      ├──────────────────────┤      └────────────────────────────┘
                      │ processOrder()       │
                      └──────────────────────┘

Implicação: frame que some após JDK upgrade pode ter sido inlinado
            (melhoria real) ou pode estar mascarando o hotspot.
            Verificar sempre: throughput/latência, não apenas o flame graph.
```

Para ver frames inlinados no async-profiler 3.0+:
```bash
./asprof -d 60 -e cpu --cstack dwarf -f cpu.html <pid>
# dwarf: usa informação de debug DWARF para desmapear frames inlinados
```

### Safepoint bias: impacto visual em flame graphs JFR

JFR com `jdk.ExecutionSample` tem safepoint bias parcial. O impacto visual:

```
Código com tight loop (compilado sem safepoints):

JFR flame graph:                    async-profiler flame graph:
┌──────────────────────┐            ┌──────────────────────────────────┐
│ processOrder [5%]    │            │ tightLoop() [67%]                │
├──────────────────────┤            ├──────────────────────────────────┤
│ outer code [95%]     │            │ processOrder [22%]               │
└──────────────────────┘            │ outer code [11%]                 │
                                    └──────────────────────────────────┘

JFR subestima tightLoop() porque o timer nunca chega dentro do loop compilado.
async-profiler usa SIGPROF — interrompe em qualquer ponto.
```

Regra: para loops CPU-bound intensivos, confie no async-profiler, não no JFR para CPU profiling.

---

## 5. Ferramentas e Instrumentação

### Gerando os 5 tipos de flame graph com async-profiler

```bash
# ── CPU (threads em execução) ─────────────────────────────────
./asprof -d 60 -f cpu.html <pid>

# ── Allocation (onde objetos são criados) ─────────────────────
./asprof -e alloc -d 60 -f alloc.html <pid>
# Captura: alocações no slow path (TLAB cheio → new TLAB)
# Não captura: alocações rápidas dentro do TLAB (sampling, não exato)

# ── Wall-clock (todas as threads: CPU + I/O + sleep + locks) ──
./asprof -e wall -t -d 60 -f wall.html <pid>
# -t: incluir todas as threads (não só as ativas em CPU)

# ── Off-CPU (apenas threads bloqueadas) ───────────────────────
./asprof -e wall -t --only-blocked -d 60 -f offcpu.html <pid>
# Mostra onde o tempo é gasto fora da CPU

# ── Lock/monitor contention ───────────────────────────────────
./asprof -e lock -d 60 -f lock.html <pid>

# ── Cache misses (requer perf_events) ─────────────────────────
./asprof -e cache-misses -d 60 -f cache.html <pid>

# ── Virtual Threads (async-profiler 3.0+) ─────────────────────
./asprof -e wall -t --vtid -d 60 -f vt-wall.html <pid>
# --vtid: labels por virtual thread ID (não carrier)
```

### Gerando a partir de JFR (sem async-profiler)

```bash
# Converter JFR → collapsed stacks → flame graph SVG:
# 1. Extrair execution samples do JFR:
jfr print --events jdk.ExecutionSample --stack-depth 64 recording.jfr > samples.txt

# 2. Usar JMC FirePlace (GUI moderna para JFR):
# https://github.com/corretto/amazon-corretto-11/releases
# File → Open → recording.jfr → Flame View

# 3. Usar async-profiler para converter JFR diretamente:
java -cp async-profiler.jar one.profiler.FlameGraph \
     --input recording.jfr \
     --output cpu-from-jfr.html
```

### Navegação no flame graph HTML interativo

```
Controles do flame graph HTML (async-profiler):

CLICK em frame    → zoom in: mostra apenas descendentes do frame clicado
                    útil para focar em uma sub-árvore específica
DOUBLE-CLICK      → reset zoom (volta à visão completa)
CTRL+F / busca    → destacar frames que contêm o texto buscado
                    "jackson" → destaca tudo relacionado a Jackson
                    "GC"      → destaca frames de GC
                    "lock"    → destaca frames de lock
                    "io"      → destaca I/O

HOVER em frame    → tooltip: nome completo + % de tempo + número de amostras

Filtros úteis na busca:
  "ObjectMapper"   → serialização Jackson
  "synchronized"   → pontos de lock
  "SocketRead"     → I/O de rede
  "getClass\|reflect" → reflexão
  "GC\|Garbage"    → pausas de GC
  "native"         → código nativo
```

### Differential flame graphs

```bash
# Gerar collapsed stacks (não HTML) para duas versões:
./asprof -d 60 -o collapsed -f before.collapsed <pid_antes>
./asprof -d 60 -o collapsed -f after.collapsed  <pid_depois>

# Gerar differential usando scripts do Brendan Gregg:
# https://github.com/brendangregg/FlameGraph
perl FlameGraph/difffolded.pl before.collapsed after.collapsed > diff.collapsed
perl FlameGraph/flamegraph.pl --title "Before vs After" \
     --colors hot diff.collapsed > diff.svg

# Legenda do differential:
#   Vermelho (warm)  → frame cresceu (ficou mais lento)
#   Azul (cold)      → frame diminuiu (ficou mais rápido)
#   Cinza/neutro     → sem mudança

# IMPORTANTE: normalizar os stacks antes de comparar
# (versões diferentes podem ter números diferentes de amostras)
perl FlameGraph/stackcollapse-normalize.pl before.collapsed before-norm.collapsed
perl FlameGraph/stackcollapse-normalize.pl after.collapsed  after-norm.collapsed
```

### Ferramentas de visualização alternativas

| Ferramenta | Prós | Contras |
|---|---|---|
| async-profiler HTML | Interativo, rápido, sem instalação | Apenas async-profiler |
| JMC FirePlace | Integrado com JFR, GUI rica | Requer JMC instalado |
| Brendan Gregg FlameGraph.pl | Referência, SVG, differential | Requer Perl, sem interatividade |
| Speedscope (web) | Web-based, bonito, múltiplos formatos | Upload de dados |
| Perfetto (Google) | Suporte a Android + Java | Mais complexo |

---

## 6. Metodologia Prática

### Processo de análise de flame graph

```
1. ORIENTAR: identificar o tipo certo de flame graph
   ├── CPU alta → cpu
   ├── Latência alta, CPU normal → wall ou off-cpu
   ├── GC frequente → alloc
   └── Threads bloqueadas → lock

2. IDENTIFICAR o frame mais largo no topo
   ├── Calcular W_próprio (largura - filhos)
   └── Esse é o hotspot primário

3. TRAÇAR o caminho completo
   ├── Quem chama o hotspot? (frames abaixo)
   └── O hotspot é chamado de um único caminho ou múltiplos?

4. AVALIAR impacto (Lei de Amdahl)
   └── Vale otimizar? W(frame) < 5% → provavelmente não vale

5. FORMULAR hipótese
   └── "X% do tempo está em Y(), chamado por Z(), via W()"

6. CONFIRMAR no código
   └── Por que Y() consome tanto tempo?
       É chamado excessivamente? É intrinsecamente caro? Pode ser evitado?

7. IMPLEMENTAR fix e re-profile
   └── Differential flame graph: confirmar que o frame diminuiu
```

### Guia de padrões e suas soluções

| Padrão no flame graph | Diagnóstico | Fix típico |
|---|---|---|
| `ObjectMapper.*` largo | Serialização frequente | Cache, formato binário, menos campos |
| `String.format\|concat` largo | String building em hot path | `StringBuilder`, templates pré-compilados |
| `LoggerFactory.getLogger` em loop | Logger instanciado por iteração | `static final Logger log = ...` |
| `Class.forName\|getDeclaredMethod` | Reflexão em hot path | Cache de `Method`, `VarHandle` |
| `HashMap.put\|get` muito largo | Hashing caro ou colisões | Verificar `hashCode()`, considerar `IdentityHashMap` |
| `new byte[]\|new Object[]` largo | Alocação excessiva | Pool, reutilização, primitivos |
| `GC thread` largo no wall-clock | GC pause longa | Ver allocation flame graph |
| `LockSupport.park` largo | Thread bloqueada em lock | Ver lock flame graph |
| `SocketRead\|FileRead` largo | I/O lento | Async I/O, cache, Virtual Threads |
| `sun.reflect.GeneratedMethod` | Reflexão não-compilada | `setAccessible(true)`, VarHandle |

### Sequência para diagnóstico de latência completo

```
Investigação de serviço com p99 alto:

Passo 1: Wall-clock flame graph (60s de carga representativa)
         → Identificar onde vai o tempo total

Passo 2: CPU flame graph
         → Comparar com wall-clock:
           frames iguais → CPU-bound
           frames diferentes → I/O ou bloqueio

Passo 3: Lock flame graph (se wall-clock mostra LockSupport.park)
         → Identificar o lock específico

Passo 4: Allocation flame graph (se GC visível em wall-clock)
         → Identificar o callsite gerador

Passo 5: Implementar fix no maior hotspot identificado

Passo 6: Differential flame graph (antes vs. depois)
         → Confirmar redução proporcional ao esperado
```

---

## 7. Hands-on / Laboratório

### Setup

```bash
cd lab-1.6.2
mvn clean package -q
# Requisito: async-profiler 3.0+, Perl para FlameGraph.pl (opcional)
```

### Código com 4 bottlenecks intencionais

**Antes de continuar:** tente identificar os problemas apenas pelo código, depois compare com o que o flame graph mostrará.

```java
// FlameGraphTarget.java — 4 bottlenecks para descobrir via profiling
package lab;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.LoggerFactory;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;
import java.util.regex.Pattern;

public class FlameGraphTarget {

    // ❌ BOTTLENECK 1: ObjectMapper instanciado por chamada (não é singleton)
    static String serializeOrder(Map<String, Object> order) throws Exception {
        ObjectMapper mapper = new ObjectMapper(); // cria novo a cada chamada!
        return mapper.writeValueAsString(order);
    }

    // ❌ BOTTLENECK 2: Logger criado dentro de método chamado em loop
    static void logItem(String itemId, double price) {
        var log = LoggerFactory.getLogger(FlameGraphTarget.class); // por chamada!
        log.debug("Processing item {} with price {}", itemId, price);
    }

    // ❌ BOTTLENECK 3: Pattern compilado dentro de loop
    static boolean validateSku(String sku) {
        Pattern pattern = Pattern.compile("^[A-Z]{3}-[0-9]{4}$"); // compila toda vez!
        return pattern.matcher(sku).matches();
    }

    // ❌ BOTTLENECK 4: Concatenação de String em loop com + (cria StringBuilder por +)
    static String buildReport(List<String> items) {
        String report = "";
        for (String item : items) {
            report = report + item + "\n"; // aloca nova String a cada iteração!
        }
        return report;
    }

    // Simulação de carga:
    static Map<String, Object> buildOrder(int id) {
        Map<String, Object> order = new HashMap<>();
        order.put("id", id);
        List<String> items = new ArrayList<>();
        for (int i = 0; i < 20; i++) {
            items.add("SKU-" + String.format("%04d", i));
        }
        order.put("items", items);
        order.put("total", id * 99.99);
        return order;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Aguardando warm-up (5s)...");

        ExecutorService pool = Executors.newFixedThreadPool(10);
        AtomicLong ops = new AtomicLong();

        // Warm-up
        for (int i = 0; i < 1000; i++) {
            final int id = i;
            pool.submit(() -> runPipeline(id, ops));
        }
        Thread.sleep(5000);
        System.out.println("Warm-up completo. Inicie o profiler agora.");

        long start = System.currentTimeMillis();
        while (System.currentTimeMillis() - start < 120_000) {
            for (int i = 0; i < 10; i++) {
                final int id = (int) ops.incrementAndGet();
                pool.submit(() -> runPipeline(id, ops));
            }
            Thread.sleep(5);
        }

        System.out.printf("Total: %,d ops (%.0f ops/s)%n",
            ops.get(), ops.get() / 120.0);
        pool.shutdown();
    }

    static void runPipeline(int id, AtomicLong ops) {
        try {
            Map<String, Object> order = buildOrder(id);

            // Bottleneck 1:
            String json = serializeOrder(order);

            // Bottleneck 2 + 3:
            List<String> skus = (List<String>) order.get("items");
            for (String sku : skus) {
                logItem(sku, id * 1.5);
                validateSku(sku);
            }

            // Bottleneck 4:
            String report = buildReport(skus);

        } catch (Exception e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

### ✅ Código corrigido

```java
// FlameGraphTargetFixed.java — os 4 bottlenecks corrigidos
package lab;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;
import java.util.regex.Pattern;

public class FlameGraphTargetFixed {

    // ✅ FIX 1: ObjectMapper singleton thread-safe
    private static final ObjectMapper MAPPER = new ObjectMapper();

    static String serializeOrder(Map<String, Object> order) throws Exception {
        return MAPPER.writeValueAsString(order);
    }

    // ✅ FIX 2: Logger static final
    private static final Logger log = LoggerFactory.getLogger(FlameGraphTargetFixed.class);

    static void logItem(String itemId, double price) {
        log.debug("Processing item {} with price {}", itemId, price);
    }

    // ✅ FIX 3: Pattern compilado uma vez como constante
    private static final Pattern SKU_PATTERN = Pattern.compile("^[A-Z]{3}-[0-9]{4}$");

    static boolean validateSku(String sku) {
        return SKU_PATTERN.matcher(sku).matches();
    }

    // ✅ FIX 4: StringBuilder para concatenação em loop
    static String buildReport(List<String> items) {
        StringBuilder sb = new StringBuilder(items.size() * 12);
        for (String item : items) {
            sb.append(item).append('\n');
        }
        return sb.toString();
    }

    // (resto igual ao original — omitido por brevidade)
}
```

### Análise comparativa esperada

```
CPU flame graph ANTES do fix:
┌────────────────────────────────────────────────────────────────┐
│ Hotspot 1 (35%): ObjectMapper.<init> ← serializeOrder         │
│ Hotspot 2 (22%): LoggerFactory.getLogger ← logItem            │
│ Hotspot 3 (18%): Pattern.compile ← validateSku                │
│ Hotspot 4 (12%): String + String → StringBuilder.<init>       │
│ Outros:          13%                                           │
└────────────────────────────────────────────────────────────────┘

Allocation flame graph ANTES:
┌────────────────────────────────────────────────────────────────┐
│ 40%: ObjectMapper (e seus internals)                           │
│ 25%: String[] criados por concatenação                         │
│ 20%: Logger e seus internals                                   │
│ 10%: Pattern e Matcher                                         │
└────────────────────────────────────────────────────────────────┘

DEPOIS dos 4 fixes:
  Throughput:   4–8× maior
  CPU flame graph: distribuição uniforme, sem hotspot > 15%
  Allocation: redução de 70%+ nas alocações
```

### Script de profiling completo

```bash
#!/bin/bash
ASPROF="./async-profiler-3.0/asprof"
JAR="target/lab.jar"

# Iniciar versão BUGADA:
java -cp "$JAR" lab.FlameGraphTarget &
PID=$!
echo "PID: $PID — aguardando warm-up..."
sleep 8

mkdir -p output/before
$ASPROF -d 60 -f output/before/cpu.html $PID
$ASPROF -e alloc -d 60 -f output/before/alloc.html $PID
$ASPROF -d 60 -o collapsed -f output/before/cpu.collapsed $PID

wait $PID 2>/dev/null

# Iniciar versão CORRIGIDA:
java -cp "$JAR" lab.FlameGraphTargetFixed &
PID2=$!
echo "PID: $PID2 — aguardando warm-up..."
sleep 8

mkdir -p output/after
$ASPROF -d 60 -f output/after/cpu.html $PID2
$ASPROF -e alloc -d 60 -f output/after/alloc.html $PID2
$ASPROF -d 60 -o collapsed -f output/after/cpu.collapsed $PID2

# Gerar differential (requer FlameGraph scripts):
if command -v perl &>/dev/null && [ -f FlameGraph/difffolded.pl ]; then
    perl FlameGraph/difffolded.pl output/before/cpu.collapsed output/after/cpu.collapsed \
        | perl FlameGraph/flamegraph.pl --title "Before vs After" > output/diff.svg
    echo "Differential: output/diff.svg"
fi

echo "Abrir output/before/cpu.html e output/after/cpu.html no browser"
```

### Critério de sucesso

- Identificar os 4 bottlenecks em `before/cpu.html` antes de ler o código.
- `after/cpu.html` não mostra `ObjectMapper.<init>`, `LoggerFactory.getLogger`, `Pattern.compile`, ou concatenação de String como frames significativos.
- Throughput (ops/s) da versão corrigida é ≥ 4× maior.
- Differential flame graph `diff.svg` mostra os 4 hotspots em azul.

---

## 8. Casos Reais

### Caso 1 — "O bottleneck desapareceu após JDK upgrade (ou ficou invisível?)"

**Sistema:** serviço de pagamentos. Java 11 → Java 17. Equipe comemorou "melhoria automática".

**Situação:** após upgrade de JDK 11 → 17, flame graphs de CPU mostravam métodos que antes ocupavam 30% sumiram completamente. Throughput não mudou.

**Diagnóstico:** JDK 17 melhorou inlining no C2 JIT — métodos pequenos foram absorvidos pelo caller e desapareceram como frames separados no flame graph. O hotspot (um `HashMap.get()` em loop) agora aparecia como parte de `processItem()`, que ficou mais largo.

**Root cause:** análise apenas do flame graph sem medir throughput/latência. "Frame desapareceu" ≠ "ficou mais rápido".

**Lição:** sempre mede throughput e latência (p50/p99) antes e depois. Flame graphs são guias, não verdade absoluta.

---

### Caso 2 — "Allocation flame graph revela logger como maior alocador"

**Sistema:** serviço de streaming de eventos. Java 17. 40 Full GC collections por hora.

**Sintoma:** CPU flame graph normal, throughput adequado. Mas GC Full a cada 90 minutos.

**Diagnóstico com allocation flame graph:**
```bash
./asprof -e alloc -d 120 -f alloc.html <pid>
```

Resultado: `LoggerFactory.getLogger()` aparecia como 52% de todas as alocações — chamado dentro de `EventProcessor.process()`, executado 10.000 vezes/segundo.

```java
// Código problemático:
void process(Event event) {
    Logger log = LoggerFactory.getLogger(EventProcessor.class); // POR CHAMADA
    log.debug("Processing event {}", event.id());
    // ... processamento
}
```

Cada chamada criava um `Logger`, seus internos, e appenders. Com 10.000 req/s → 10.000 Logger objects/s → GC a cada 90min.

**Fix:** `private static final Logger log = LoggerFactory.getLogger(EventProcessor.class);`

**Impacto:** Full GC desapareceu. Young GC passou de 40/hora para 2/hora.

---

### Caso 3 — "Differential flame graph detecta regressão de deploy"

**Sistema:** API de busca. Regressão de performance detectada em produção 2h após deploy da v2.4.

**Problema:** p99 subiu de 45ms para 380ms. Sem flame graph diferencial, root cause teria exigido bisect manual de commits.

**Diagnóstico:**
```bash
# Profile da v2.3 (instância canário que não foi atualizada):
./asprof -d 60 -o collapsed -f v23.collapsed $PID_CANARY

# Profile da v2.4 (instância com problema):
./asprof -d 60 -o collapsed -f v24.collapsed $PID_CURRENT

# Differential:
perl difffolded.pl v23.collapsed v24.collapsed | perl flamegraph.pl > diff.svg
```

O differential mostrou em vermelho intenso: `SearchIndex.buildQuery()` cresceu de 3% para 58% do CPU time. Code review do diff da v2.4 revelou: uma mudança que adicionou `StringBuilder.toString()` dentro de um loop de construção de query (convertendo `StringBuilder` eficiente em String a cada iteração para "facilitar debugging").

**Fix:** revert da mudança. p99 voltou a 45ms.

**Lição:** differential flame graphs entre versões em produção (ou canário vs. produção) identificam regressões em minutos.

---

## 9. Anti-patterns

### Anti-pattern 1 — Otimizar frames estreitos antes dos largos

```
❌ Flame graph:
   [45%] ObjectMapper.readValue  ← bottleneck real, ignorado
   [ 2%] String.toLowerCase      ← developer "otimizou" isso primeiro
   [ 1%] HashMap.get             ← também "otimizado"
   
Impacto de otimizar String.toLowerCase completamente:
  Speedup = 1 / (0.98) = 1.02× — ganho de 2% irrelevante

Impacto de eliminar ObjectMapper.readValue:
  Speedup = 1 / (0.55) = 1.82× — ganho de 82%

✅ Sempre atacar o frame mais largo primeiro (Lei de Amdahl)
```

---

### Anti-pattern 2 — Usar CPU flame graph para problema de I/O

```bash
# ❌ Usando CPU flame graph para diagnosticar latência alta:
./asprof -d 60 -f cpu.html <pid>
# Resultado: CPU flame graph mostra pouca actividade
# "Não há bottleneck de CPU" — conclusão errada

# Threads bloqueadas em I/O não aparecem em CPU profiling

# ✅ Correto: wall-clock para latência
./asprof -e wall -t -d 60 -f wall.html <pid>
# Resultado: SocketRead e LockSupport.park ocupando 80% do wall-clock
# → Problema de I/O / lock, não CPU
```

---

### Anti-pattern 3 — Confundir eixo X com tempo cronológico

```
❌ Interpretação errada:
   "handleGetRequest aparece à esquerda, então é executado antes de handlePostRequest"
   
✅ Correto:
   A ordem horizontal é ALFABÉTICA dentro do mesmo nível de chamada
   "G" vem antes de "P" no alfabeto — nada mais
   
   Para análise temporal, use JFR com timeline view no JMC
   (cada evento tem timestamp, não é agregado como flame graph)
```

---

### Anti-pattern 4 — Ignorar frames de JVM internals

```
❌ "Esse frame é internal do JVM, posso ignorar":
   [34%] java.lang.Object.wait ← "é interno, não é meu código"

✅ Frames de JVM internals SÃO o diagnóstico:
   Object.wait → thread aguardando notify → quem chamou wait?
   (frames abaixo no flame graph revelam o código de negócio responsável)
   
   LockSupport.park → thread em lock/semaphore → qual lock?
   Thread.sleep → thread dormindo → é sleep excessivo?
   SocketRead → I/O de rede → qual host, qual timeout?
   
   Clique no frame "interno" para ver quem o chama — esse é o seu código
```

---

### Anti-pattern 5 — Não normalizar collapsed stacks no differential

```bash
# ❌ Differential sem normalização (amostras diferentes):
# v1.collapsed: 6000 amostras (60s × 100Hz)
# v2.collapsed: 3000 amostras (30s × 100Hz)
# → Differential mostrará tudo em vermelho (v2 "cresceu") porque tem menos amostras

# ✅ Normalizar antes de comparar:
perl FlameGraph/stackcollapse-normalize.pl v1.collapsed > v1-norm.collapsed
perl FlameGraph/stackcollapse-normalize.pl v2.collapsed > v2-norm.collapsed
perl FlameGraph/difffolded.pl v1-norm.collapsed v2-norm.collapsed | \
     perl FlameGraph/flamegraph.pl > diff.svg
```

---

### Anti-pattern 6 — Profile em ambiente de desenvolvimento e assumir que representa produção

```
❌ Problemas de profiling em desenvolvimento:

1. JVM flags diferentes: -ea (assertions), -XX:TieredStopAtLevel=1 (sem C2)
2. Dataset menor: bottlenecks de escala não aparecem
3. Hardware diferente: x86 dev vs ARM prod (safepoint bias diferente)
4. Sem carga concorrente: lock contention não se manifesta
5. GC diferente: desenvolvimento pode usar SerialGC ao invés de G1

✅ Correto:
  - Profile em staging com flags idênticas a produção
  - Usar dataset representativo (mesmo tamanho de produção)
  - Simular carga concorrente com Gatling/k6
  - Mesmo GC e heap size que produção
```

---

## 10. Checklist Operacional

### Antes de iniciar profiling

- [ ] Aplicação aquecida (JIT convergiu — `jcmd <pid> Compiler.queue` vazio)?
- [ ] Carga representativa de produção sendo aplicada durante profiling?
- [ ] Dataset similar ao de produção (não dados sintéticos)?
- [ ] Duração de profiling adequada (≥ 2× período do comportamento investigado)?
- [ ] Tipo correto de flame graph selecionado para o sintoma?
- [ ] Baseline de latência/throughput medido ANTES de qualquer mudança?

### Análise do flame graph

- [ ] Identificou o frame mais largo no topo (hotspot primário)?
- [ ] Calculou `W_próprio` do frame suspeito (largura - filhos)?
- [ ] Avaliou impacto com Lei de Amdahl antes de otimizar?
- [ ] Verificou se frames de JVM internals têm código de negócio como chamador?
- [ ] Para latência: usou wall-clock, não apenas CPU?
- [ ] Para GC: coletou allocation flame graph, não apenas CPU?

### Após implementar fix

- [ ] Re-profile com as mesmas condições de carga?
- [ ] Differential flame graph gerado para confirmar redução do frame otimizado?
- [ ] Throughput/latência medidos (p50, p99) antes e depois?
- [ ] Redução proporcional ao esperado pela Lei de Amdahl?
- [ ] Nenhum novo hotspot inesperado surgiu?
- [ ] Resultado documentado: antes/depois com métricas + flame graphs?

---

## 11. Deep Dive — Nível Expert

### Off-CPU flame graphs: onde o tempo vai fora da CPU

CPU flame graphs mostram apenas threads ativas. Em serviços I/O-bound, a maior parte do tempo é off-CPU. Off-CPU flame graphs revelam isso:

```bash
# async-profiler wall-clock com apenas threads bloqueadas:
./asprof -e wall -t --only-blocked -d 60 -f offcpu.html <pid>

# Padrões comuns em off-CPU:
#   LockSupport.park → algum tipo de bloqueio (Semaphore, CountDownLatch, BlockingQueue)
#   Object.wait → synchronized wait/notify
#   SocketRead → aguardando resposta de servidor
#   FileRead → I/O de disco
#   Thread.sleep → sleep explícito
#   sun.nio.ch.EPoll.wait → event loop NIO aguardando eventos
```

### eBPF + BPFTrace para off-CPU em nível de kernel

Para casos onde o bottleneck está em chamadas de sistema (não visível no Java stack):

```bash
# Requer: BPFTrace, kernel 4.9+, root

# Off-CPU de processos Java (por PID):
bpftrace -e '
kprobe:finish_task_switch {
    if (@start[prev->pid]) {
        @offcpu[prev->pid, ustack()] = hist(nsecs - @start[prev->pid]);
        delete(@start[prev->pid]);
    }
    @start[task->pid] = nsecs;
}' -p <pid>

# Gerar flame graph de off-CPU do kernel:
# (ver módulo 3.6.1 — eBPF Expert para uso completo)
```

### Flame graphs com stacks mistas Java + nativo

Para código que chama JNI ou bibliotecas nativas:

```bash
# Habilitar frame pointers no JVM para melhor stack:
java -XX:+PreserveFramePointer -jar app.jar

# async-profiler com stacks nativas:
./asprof -d 60 -e cpu --cstack fp -f mixed.html <pid>
# Resultado: flame graph mostra Java frames + C frames

# Para DWARF (mais preciso, mais lento):
./asprof -d 60 -e cpu --cstack dwarf -f mixed-dwarf.html <pid>
```

### Continuous diff: detectar regressões automaticamente em CI

```bash
# Script de CI que compara flame graphs de PR vs main:
#!/bin/bash
# Executado por GitHub Actions após testes de carga

# Profile do PR:
java -jar target/app.jar &
APP_PID=$!
sleep 10  # warm-up
./asprof -d 120 -o collapsed -f pr.collapsed $APP_PID

# Profile do main (gerado no pipeline de main):
curl -o main.collapsed $CI_BASELINE_URL/cpu.collapsed

# Comparar: se algum frame cresceu > 20%, falhar o CI
python3 check-regression.py main.collapsed pr.collapsed --threshold 0.20

# check-regression.py: parse collapsed stacks, comparar proporções,
# reportar frames que cresceram mais que o threshold
```

### Leitura de flame graphs de GraalVM Native Image

Native Image compila Java para código nativo. O flame graph muda radicalmente:

```
JVM (JIT) flame graph:         Native Image flame graph:
  frames Java                    frames C/C++ misturados com Java
  [unknown] onde JIT inlinou     sem [unknown] (tudo está compilado)
  GC frames visíveis             GC do Substrate VM (diferente)
  JIT compiler visible           sem JIT (AOT já compilado)

Para profile de Native Image:
  perf record -g ./myapp
  perf script | FlameGraph/stackcollapse-perf.pl | FlameGraph/flamegraph.pl > native.svg
  
  Ou: async-profiler -e cpu --cstack dwarf ./myapp
  (requer: myapp compilado com -H:+GenerateDebugInfo)
```

### Flame graph como documentação de arquitetura

Além do diagnóstico, flame graphs documentam como o sistema realmente funciona em produção:

```
Flame graph de wall-clock de serviço REST:

[main thread]
  ↓ Tomcat NioEndpoint.run
    ↓ DispatcherServlet.processRequest
      ↓ OrderController.createOrder        [5% do wall-clock — lógica pura]
        ↓ OrderService.process             [3%]
        ↓ OrderRepository.save             [62% — JDBC]
          ↓ SocketRead (PostgreSQL)        [59% — espera do banco]
        ↓ EventPublisher.publish           [28% — Kafka producer]
          ↓ SocketWrite (Kafka)            [25% — envio]
      ↓ HttpMessageConverter.write         [5% — serialização da resposta]

Insight arquitetural: 87% do tempo de requisição é I/O (banco + Kafka)
→ O código Java processa em 13% do tempo
→ Optimizar o código Java tem impacto máximo de 13% no p99
→ Reduzir latência de I/O tem impacto de até 87%
```

---

## 12. Exercícios

### Básico

**B1 — Leitura de flame graph:**
Dado o seguinte flame graph (representado em texto):

```
[60%] handleRequest → doProcess → ObjectMapper.readValue
[20%] handleRequest → doProcess → validationService.validate → Pattern.compile
[12%] handleRequest → serializeResponse → ObjectMapper.writeValueAsString
[ 8%] outros
```

Responda:
- a) Qual o hotspot primário? Calcule seu impacto máximo pela Lei de Amdahl.
- b) `doProcess` tem largura total de ~80%. Quanto é `W_próprio(doProcess)`?
- c) Se você eliminar `Pattern.compile` do hot path, qual o speedup máximo?
- d) Em que ordem você atacaria os 3 hotspots? Justifique.

---

**B2 — Escolha de tipo de flame graph:**
Para cada sintoma, indique o tipo de flame graph mais adequado e justifique:

a) CPU em 95%, throughput proporcionalmente baixo.
b) p99 = 800ms, CPU em 25%.
c) Heap crescendo 500MB/hora, GC Minor a cada 5 segundos.
d) 300 threads em `WAITING`, throughput caiu 70%.
e) Após deploy, CPU aumentou 40% sem mudança de tráfego.

---

**B3 — Interpretação de padrão:**
Um flame graph mostra `DispatcherServlet → HandlerAdapter → AopProxy → CGLIB$OrderService → OrderService.createOrder` com `OrderService.createOrder` ocupando apenas 2% do total. O `AopProxy` + `CGLIB$OrderService` somam 35%. O que isso indica e o que você investigaria?

---

### Intermediário

**I1 — Differential flame graph:**
Você tem dois arquivos `before.collapsed` e `after.collapsed` de um serviço antes e depois de um deploy. O differential mostra `HikariPool.getConnection` em vermelho (cresceu de 2% para 35%). Qual é a causa mais provável? Quais dados adicionais você coletaria para confirmar? Qual seria o fix?

*Resposta esperada:* Pool de conexões esgotado após deploy (provavelmente aumento de tráfego ou leak de conexões). Coletar: métricas do HikariCP (`pool.ActiveConnections`, `pool.PendingAcquires`), JFR com `jdk.JavaMonitorWait`, thread dump. Fix: aumentar `maximumPoolSize` ou investigar leak com `leakDetectionThreshold`.

---

**I2 — Allocation flame graph:**
Um allocation flame graph mostra:

```
[40%] com.fasterxml.jackson...ObjectMapper$_serializerProvider → BeanSerializer
[30%] java.util.ArrayList → Arrays.copyOf (grow)
[20%] java.lang.String (de StringBuilder.toString)
[10%] outros
```

Explique o que cada padrão indica, qual o impacto em GC, e proponha um fix para cada um.

---

### Avançado

**A1 — Análise end-to-end:**
Implemente o código com os 4 bottlenecks do laboratório, gere CPU + allocation flame graphs, identifique-os sem ler o código-fonte primeiro, implemente os fixes, e produza um differential flame graph. Documente: (a) amostras observadas por hotspot, (b) speedup previsto pela Lei de Amdahl para cada fix, (c) speedup real medido, (d) discrepância entre previsto e real.

---

**A2 — Off-CPU análise:**
Um serviço tem p99 = 1.200ms. CPU flame graph mostra distribuição uniforme sem hotspot claro (nenhum frame > 8%). Wall-clock flame graph mostra `LockSupport.park` em 65% do tempo. Descreva o processo completo de investigação: quais comandos executar em sequência, como interpretar cada resultado, e como determinar se o problema é (a) lock contention, (b) Virtual Thread pinning, (c) thread pool esgotado, ou (d) I/O bloqueante.

---

**A3 — Regressão em CI:**
Projete um sistema de detecção automática de regressão de performance via differential flame graphs no CI. Inclua: (a) como gerar baseline de CPU collapsed stacks no pipeline de `main`, (b) como comparar com o PR atual, (c) qual threshold de crescimento de frame aciona falha no CI, (d) como evitar falsos positivos por variação estatística, (e) como implementar o script de comparação em Python.

---

## 13. Resumo Executivo

- **Flame graph = bottleneck em segundos** — largura proporcional ao tempo; o frame mais largo no topo é o hotspot; sem flame graph, o bottleneck é suposição.
- **Eixo X não é cronológico** — é tempo acumulado de amostras, ordenado alfabeticamente; para análise temporal, use JFR timeline no JMC.
- **`W_próprio` revela o hotspot real** — um frame largo com filhos igualmente largos pode não ser o problema; o frame sem filhos que consome diretamente é o culpado.
- **Lei de Amdahl antes de otimizar** — frame de 2% nunca vale mais de 2% de ganho; sempre atacar o maior primeiro.
- **CPU ≠ wall-clock** — CPU flame graph é cego para I/O e locks; use wall-clock para latência em serviços REST; off-CPU para investigar bloqueios.
- **Allocation flame graph é obrigatório para GC** — CPU pode parecer normal enquanto GC destrói p99; allocation revela o callsite gerador.
- **Differential flame graph detecta regressões** — compare before/after de deploy em minutos; normalize amostras antes de comparar.
- **Frames de JVM internals são diagnóstico** — `LockSupport.park`, `SocketRead`, `Object.wait` revelam onde o tempo real vai; sempre ver quem os chama.
- **Profile em produção (ou staging realista)** — desenvolvimento mascara bottlenecks de escala, ARM vs x86, e carga concorrente.
- **Documente com flame graphs** — um flame graph de wall-clock revela a arquitetura real de um serviço melhor que qualquer diagrama desenhado à mão.

---

## 14. Próximo Módulo

Este módulo completou as duas habilidades fundamentais de observabilidade do Pilar 6: usar JFR e async-profiler (1.6.1) e ler e interpretar flame graphs (1.6.2). Você agora tem o kit diagnóstico para encontrar qualquer bottleneck de CPU, memória, I/O, ou lock em uma JVM.

O **Módulo 1.6.3 — JMH: Microbenchmarks Corretos** fecha o Pilar 6 com a ferramenta que faz o outro lado do trabalho: não apenas encontrar o bottleneck, mas **medir com precisão** o impacto de uma otimização. JMH (Java Microbenchmark Harness) é o framework oficial do OpenJDK para benchmarks de baixo nível — ele elimina os erros clássicos de benchmarks caseiros: efeito de JIT warm-up, dead code elimination, constant folding, e loop unrolling que o compilador faz para tornar benchmarks naïve enganosamente rápidos. Você aprenderá a escrever benchmarks que medem o que você pensa que estão medindo.

---

*Fontes canônicas:*

| Fonte | Por que ler |
|---|---|
| Brendan Gregg — "The Flame Graph" (CACM, 2016) | Paper definitivo; teoria completa de flame graphs |
| Brendan Gregg — blog brendangregg.com/flamegraphs.html | Galeria de todos os tipos, exemplos reais |
| Brendan Gregg — *BPF Performance Tools* (2019), Cap. 2 | Flame graphs para kernels Linux modernos |
| async-profiler — README e docs no GitHub | Comandos completos, opções avançadas |
| Speedscope — speedscope.app | Visualizador web alternativo com múltiplos formatos |
