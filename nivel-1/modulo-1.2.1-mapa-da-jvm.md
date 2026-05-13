# Módulo 1.2.1 — Mapa da JVM: Heap, Metaspace, Code Cache, Stacks e Native Memory

> **Pré-requisitos:** [Módulo 1.1.1], [Módulo 1.1.3]
> **Tempo estimado:** 3 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Qual problema isso resolve

Um engenheiro recebeu `OutOfMemoryError: Metaspace` em produção. Tentou resolver aumentando `-Xmx`. Não funcionou — a JVM continuou falhando. O motivo: `-Xmx` controla o heap. O Metaspace é uma região completamente separada, controlada por `-XX:MaxMetaspaceSize`. Sem um mapa mental correto da memória da JVM, flags erradas são aplicadas ao recurso errado.

Esse erro custa horas de investigação — e acontece com frequência porque a maioria dos materiais introdutórios trata "memória da JVM" como sinônimo de "heap Java".

### Por que isso importa

A memória total de um processo JVM é a soma de múltiplas regiões independentes. Ignorar qualquer uma delas leva a configurações incorretas que resultam em:

| Região ignorada | Sintoma em produção |
|---|---|
| Metaspace sem limite | Crescimento gradual até crash; OOM sem previsão |
| Code Cache subdimensionado | JIT desabilitado silenciosamente; degradação de 10–50× |
| Thread stacks com muitas threads | 500 threads × 1 MB = 500 MB de RAM apenas em stacks |
| Direct memory sem limite | `OutOfMemoryError: Direct buffer memory` em aplicações NIO/Netty |
| Container sem margem para non-heap | OOMKilled pelo kubelet sem `OutOfMemoryError` no log Java |

### Impacto real em produção

Em containers Kubernetes, o erro mais comum é: `-Xmx = limite do container`. A JVM usa toda a RAM para o heap, mais Metaspace + Code Cache + stacks adiciona 500 MB–1 GB acima do heap. RSS supera o limite → pod morto pelo kubelet com `OOMKilled` sem nenhuma mensagem de erro Java no log.

### Sintomas comuns de mapa mental incorreto

- Pod reinicia periodicamente sem `OutOfMemoryError` no log Java (OOMKilled pelo kernel)
- `OutOfMemoryError: Metaspace` após horas/dias de operação normal (ClassLoader leak)
- Performance degrada após warm-up, melhora após restart (Code Cache cheio → JIT desabilitado)
- `StackOverflowError` em código com recursão moderada (stack configurada muito pequena)

---

## 2. Fundamentos Conceituais

### O mapa completo da memória de um processo JVM

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PROCESSO JVM (memória total = RSS)              │
│                                                                     │
│  ┌──────────────────────────────┐  ┌──────────────────────────────┐ │
│  │         HEAP                 │  │        METASPACE             │ │
│  │  ┌─────────┐  ┌───────────┐  │  │  Klass structures            │ │
│  │  │  Young  │  │  Old Gen  │  │  │  Method bytecode             │ │
│  │  │  Gen    │  │           │  │  │  Annotations, Constant Pool  │ │
│  │  │ Eden S0 S1│           │  │  │  (memória nativa, não heap)  │ │
│  │  └─────────┘  └───────────┘  │  └──────────────────────────────┘ │
│  │  Objetos Java em runtime      │                                   │
│  │  Controlado por -Xms/-Xmx    │  ┌──────────────────────────────┐ │
│  └──────────────────────────────┘  │       CODE CACHE             │ │
│                                    │  Código nativo (C1, C2, stubs)│ │
│  ┌──────────────────────────────┐  │  -XX:ReservedCodeCacheSize    │ │
│  │    THREAD STACKS             │  └──────────────────────────────┘ │
│  │  Uma stack por thread        │                                   │
│  │  Frames, variáveis locais    │  ┌──────────────────────────────┐ │
│  │  -Xss (default: 512KB–1MB)   │  │    DIRECT/NATIVE MEMORY      │ │
│  └──────────────────────────────┘  │  ByteBuffers diretos         │ │
│                                    │  Mapped files (mmap)         │ │
│  ┌──────────────────────────────┐  │  Netty, NIO, off-heap caches │ │
│  │    JVM INTERNAL (C heap)     │  └──────────────────────────────┘ │
│  │  GC metadata, TLAB structs   │                                   │
│  │  JIT workspace, GC card table│                                   │
│  └──────────────────────────────┘                                   │
└─────────────────────────────────────────────────────────────────────┘
```

Cada região tem:
- Mecanismo de alocação próprio
- Flags de controle independentes
- Tipo específico de `OutOfMemoryError`

### Terminologia: reserved, committed, used

| Termo | Significado | Analogia |
|---|---|---|
| **Reserved** | Endereços virtuais reservados — sem RAM alocada | Terreno com escritura, sem construção |
| **Committed** | Páginas mapeadas e disponíveis (RAM ou swap) | Fundação construída |
| **Used** | Committed com dados ativos | Casa habitada |

```
Heap: reserved=2 GB, committed=512 MB, used=380 MB

- A JVM reservou 2 GB de espaço de endereços virtuais
- Apenas 512 MB têm páginas fisicamente mapeadas
- 380 MB contêm objetos Java ativos
- O GC opera sobre committed (512 MB), não reserved (2 GB)
```

**Relevância em containers:** K8s `memory limit` considera RSS (Resident Set Size), não `reserved`. Uma JVM com `-Xmx=2GB` pode ser morta mesmo com heap used de 200 MB se o RSS total (heap + non-heap) ultrapassar o limite do container.

---

## 3. Base Teórica

### Heap: estrutura e hipótese geracional

O heap é onde vivem os objetos Java criados com `new`. É a única região gerenciada pelo GC.

**Hipótese geracional:** a maioria dos objetos morre jovem (instâncias temporárias criadas e descartadas no mesmo método). Objetos que sobrevivem mais provavelmente viverão mais tempo ainda. Essa hipótese justifica a divisão em Young e Old Generation.

```
Young Generation:
  Eden:   onde todos os novos objetos são alocados (via TLAB)
  S0/S1:  Survivor spaces — objetos que sobreviveram ao primeiro GC minor

Old Generation (Tenured):
  Objetos que sobreviveram a N GC minors (N = MaxTenuringThreshold, default: 15)
  Objetos grandes alocados diretamente aqui (Humongous em G1, quando size > region/2)
```

**Flags principais:**

| Flag | Significado | Default JDK 21 |
|---|---|---|
| `-Xms` | Tamanho inicial do heap | 1/64 da RAM, mín. 8 MB |
| `-Xmx` | Tamanho máximo do heap | 1/4 da RAM, máx. 256 MB (ergonomia) |
| `-XX:NewRatio` | Razão Old/Young | 2 (Old = 2/3, Young = 1/3) |
| `-XX:SurvivorRatio` | Razão Eden/Survivor | 8 (Eden = 8/10 do Young) |

**`OutOfMemoryError: Java heap space`** — heap cheio, GC não consegue liberar. Causas: leak, heap subdimensionado, allocation pressure excessiva.

### Metaspace: metadados de classes

O Metaspace armazena: estruturas `Klass` (representação interna de `Class`), bytecode de métodos, constant pool, anotações, descritores de campo.

**Não armazena instâncias** — apenas definições de tipos.

**Histórico crítico:**
- **Antes do JDK 8:** era chamado **PermGen**, localizado no heap, com limite fixo de 64–128 MB
- **JDK 8+ (JEP 122):** Metaspace vai para memória nativa — sem limite por padrão, cresce até esgotar a memória do processo

**Flags:**

| Flag | Default JDK 21 |
|---|---|
| `-XX:MetaspaceSize` | ~21 MB (threshold para o primeiro GC de Metaspace) |
| `-XX:MaxMetaspaceSize` | **Sem limite** — crescimento ilimitado sem essa flag |

> **Insight:** ausência de `MaxMetaspaceSize` significa que Metaspace pode crescer até esgotar a memória virtual. Em containers, sempre configure. Valor típico para Spring Boot: 256–512 MB.

**`OutOfMemoryError: Metaspace`** — muitas classes carregadas, nunca descarregadas. Sintoma de ClassLoader leak — comum com hot reload, CGLib, ByteBuddy, JasperReports.

### Code Cache: código nativo compilado

O Code Cache armazena o código nativo gerado pelo JIT (C1 e C2), além de stubs e bridges.

**Estrutura segmentada (JDK 9+, habilitada por padrão):**

```
Non-profiled Code:   código C2 final (sem overhead de profiling)
Profiled Code:       código C1 + código com profiling ativo
Non-nmethod Code:    stubs, adaptadores, compiled-to-native bridges
```

**Flag principal:**

| Flag | Default JDK 21 |
|---|---|
| `-XX:ReservedCodeCacheSize` | 240 MB (tiered compilation ativo) |

**Quando o Code Cache enche:** o JIT para de compilar. Mensagem: `CodeCache is full. Compiler has been disabled.` A aplicação não falha mas degrada severamente — código volta ao modo interpretado. Visível em `-XX:+PrintCompilation` como `not compilable`.

### Thread Stacks

Cada thread tem uma stack dedicada. Cada chamada de método empilha um **frame** com: variáveis locais, operandos, referência ao método e ponteiro de retorno.

**Flag:** `-Xss` (default: 512 KB no Linux 64-bit, 1 MB no Windows).

**Impacto de memória:** 1.000 platform threads × 1 MB = 1 GB apenas em stacks.

**`StackOverflowError`** — recursão excessiva. Raramente resolvido aumentando `-Xss`; normalmente indica bug.

### Direct Memory (Off-Heap)

Memória alocada fora do heap via `ByteBuffer.allocateDirect()`, `FileChannel.map()`, ou APIs nativas (Netty, NIO).

**Não é gerenciada pelo GC diretamente.** Um `Cleaner` registrado na criação libera a memória quando o objeto `ByteBuffer` é coletado. Se o heap não faz GC com frequência, a memória off-heap pode crescer indefinidamente.

**Flag:** `-XX:MaxDirectMemorySize` (default: igual ao `-Xmx`).

**`OutOfMemoryError: Direct buffer memory`** — limite de direct memory atingido.

---

## 4. Funcionamento na JVM

### TLAB: como objetos são realmente alocados

A alocação no Eden não é feita diretamente no heap compartilhado — isso exigiria sincronização entre threads. Em vez disso, cada thread recebe um **Thread-Local Allocation Buffer (TLAB)**: uma fatia privada do Eden onde aloca sem sincronização.

```
Eden (compartilhado):
  ┌──────┬──────┬──────┬──────┬────────────────────────────────────┐
  │TLAB_t1│TLAB_t2│TLAB_t3│TLAB_t4│     espaço livre               │
  └──────┴──────┴──────┴──────┴────────────────────────────────────┘

Alocação de objeto dentro de um TLAB:
  1. Thread verifica: obj_size <= tlab_free_space?
  2. Se sim: ponteiro bump (+= obj_size). Custo: ~2 instruções de máquina (~3ns)
  3. Se não: solicita novo TLAB (sincronização com GC) ou vai para slow path
```

O custo de alocação em TLAB é ~3 ns — essencialmente "grátis". O custo de GC é pago quando o TLAB se esgota ou quando o Eden enche, não a cada alocação individual.

### Layout de objetos no heap

Cada objeto Java no heap tem um **header** de 2 palavras (16 bytes em 64-bit sem Compressed OOPs, 12 bytes com):

```
┌─────────────────────────────────────────────────────┐
│ Mark Word (64 bits)                                  │
│  Estado: unlocked/biased/thin-lock/fat-lock/GC mark  │
│  Hash code, GC age (4 bits), lock bits                │
├─────────────────────────────────────────────────────┤
│ Class Pointer (32 bits com CompressedOOPs, ou 64)    │
│  Ponteiro para a Klass no Metaspace                  │
├─────────────────────────────────────────────────────┤
│ Campos do objeto (variáveis de instância)            │
│  [padding para alinhamento de 8 bytes]               │
└─────────────────────────────────────────────────────┘

Exemplo: String "hello"
  Header: 12 bytes (com Compressed OOPs)
  char[] value: referência de 4 bytes (compressed)
  int hash: 4 bytes
  byte coder: 1 byte + 3 bytes padding
  Total: 24 bytes por objeto String (+ 16 bytes para o char[] interno)
```

### Compressed OOPs e o limite de 32 GB

Em JVMs 64-bit, referências a objetos normalmente teriam 64 bits. O HotSpot usa **Compressed OOPs** (Ordinary Object Pointers): quando o heap está abaixo de 32 GB, referências são armazenadas como valores de 32 bits (com shift implícito de 3 bits para acessar heaps de até 32 GB).

```
-Xmx < 32 GB: CompressedOOPs ativo (default)
  - Referências: 4 bytes em vez de 8 bytes
  - Economia: 30–50% do tamanho do heap em sistemas com muitos objetos
  - Habilitado: -XX:+UseCompressedOops (default)

-Xmx >= 32 GB: CompressedOOPs desativado automaticamente
  - Referências: 8 bytes
  - Overhead: ~50% mais memória para estruturas com muitas referências
  - Consequência: para heaps de 32 GB, um heap de 31 GB pode ter performance
    melhor que 33 GB por manter CompressedOOPs!
```

> **Armadilha:** `-Xmx=32g` desativa CompressedOOPs. Se o motivo de aumentar para 32 GB era reduzir GC frequency, considere usar `-Xmx=31g` + ZGC, que lida melhor com heaps grandes.

### Card Table e Remembered Sets

O GC precisa saber quando um objeto na Old Generation aponta para um objeto na Young Generation (para não varrer toda a Old gen a cada GC minor). O HotSpot usa uma **Card Table**:

```
Heap dividido em "cards" de 512 bytes cada.
Card Table: array de bytes, 1 byte por card.

Quando uma referência Old → Young é criada (write barrier):
  card_table[address >> 9] = DIRTY

Durante GC minor:
  JVM varre apenas os cards DIRTY da Old gen
  Encontra as referências Old → Young
  Trata como GC roots para o Young gen

Custo do write barrier: ~2–5 ns por escrita de referência
```

O custo do write barrier é o motivo pelo qual código com muitas escritas a objetos de Old gen tem overhead ligeiramente maior.

### Como o JIT usa o Code Cache

O Code Cache é dividido em segmentos para otimizar a gestão de memória e o I-cache do CPU:

```
Compilação de método novo:
  1. Interpretador executa método N vezes
  2. Após threshold (C1: ~2.000 invocações):
     → Compila com C1 (rápido, baixa qualidade) → salva em "Profiled Code"
  3. Após threshold adicional (~15.000 invocações):
     → Compila com C2 (lento, alta qualidade) → salva em "Non-profiled Code"
  4. Código C1 é desalocado do Code Cache

Quando Code Cache enche:
  → JIT pára de aceitar novas compilações
  → Métodos novos rodam interpretados (100× mais lento)
  → Métodos já compilados continuam rápidos (mas novas classes ficam lentas)
```

### Virtual Threads e o modelo de stack

Virtual Threads (JDK 21, JEP 444) têm stacks que crescem sob demanda — começam com ~2 KB usando o "stacklet" model:

```
Platform Thread: 1 stack contínua de 512 KB–1 MB (alocada na criação)
Virtual Thread:  stacklets alocados conforme a profundidade de chamada
                 Início: ~2 KB
                 Máximo: limitado pela heap (stacklets são objetos Java internamente)

Ao bloquear (I/O, sleep):
  Platform Thread: mantém stack na memória + bloqueia o OS thread
  Virtual Thread: stack é "capturada" (serializada como objeto no heap)
                  OS thread (carrier) liberado para outra VT
```

---

## 5. Ferramentas e Instrumentação

### Visão geral de memória via `jcmd`

```bash
# Habilitar NMT ao iniciar a JVM (overhead: ~5% com summary, ~10% com detail)
java -XX:NativeMemoryTracking=summary -jar app.jar

# Visualizar memória por região
jcmd $(pgrep -f MinhaApp) VM.native_memory summary

# Saída:
# Total: reserved=4GB, committed=512MB
#
# Java Heap (reserved=2048MB, committed=512MB)
#
# Class (reserved=1056MB, committed=5MB)    ← Metaspace
#   (classes #8234)
#
# Thread (reserved=135MB, committed=135MB)  ← stacks
#   (thread #131)
#
# Code (reserved=243MB, committed=48MB)     ← Code Cache
#
# GC (reserved=72MB, committed=72MB)        ← GC metadata (card table, etc.)
```

> **Específico de versão:** NMT disponível desde JDK 8u40. Em JDK 21, os tipos incluem `summary` e `detail`. Não habilite `detail` em produção sem medir o impacto.

### Heap e GC via JFR

```bash
jcmd $(pgrep -f MinhaApp) JFR.start duration=60s \
    settings=profile filename=/tmp/mem.jfr

# Heap usage ao longo do tempo
jfr print --events jdk.GCHeapSummary /tmp/mem.jfr | head -40

# GC events com causas
jfr print --events jdk.GarbageCollection /tmp/mem.jfr | grep -A 5 "cause"
```

### Metaspace via jcmd

```bash
jcmd $(pgrep -f MinhaApp) VM.metaspace
# Total metaspace used 85.2 MB, capacity 89.4 MB,
# committed 94.2 MB, reserved 1.1 GB
# Class space used 8.2 MB, capacity 9.2 MB
```

### Code Cache via jcmd e JFR

```bash
# Estado atual do Code Cache
jcmd $(pgrep -f MinhaApp) Compiler.codecache
# CodeCache: size=245760Kb used=48532Kb max_used=51200Kb free=197228Kb

# Detectar Code Cache cheio via logs
# -Xlog:codecache*:file=codecache.log

# Via JFR — eventos de compilação
jfr print --events jdk.Compilation,jdk.CodeCacheFull /tmp/recording.jfr
```

### RSS vs. memória virtual em containers

```bash
# Memória real (RSS) vs. virtual de um processo Java
ps -o pid,rss,vsz,comm -p $(pgrep -f MinhaApp)
# PID    RSS      VSZ    COMMAND
# 1234  524288  4194304  java
# RSS = 512 MB real, VSZ = 4 GB virtual (inclui reserved)

# Em container Kubernetes:
# limit: memory: 1Gi → baseado em RSS
# Se RSS > 1Gi → OOM killed (SIGKILL, não OutOfMemoryError Java)
```

### VisualVM para memória

- Aba **Monitor → Heap**: gráfico em tempo real de heap used/max
- Aba **MBeans → java.lang:type=Memory**: `HeapMemoryUsage` e `NonHeapMemoryUsage`
- Aba **MBeans → java.lang:type=MemoryPool**: cada pool individual (Eden, Old, Metaspace, Code Cache)

---

## 6. Metodologia Prática

### Configuração de memória para containers (JDK 21)

```bash
# Container com 2 GB de RAM — configuração segura
java \
  -Xms512m -Xmx512m \               # Heap: 25% da RAM
  -XX:MaxMetaspaceSize=256m \        # Metaspace: fixo e limitado
  -XX:ReservedCodeCacheSize=128m \   # Code Cache
  -Xss512k \                         # Stack por thread
  -XX:MaxDirectMemorySize=128m \     # Direct memory
  -XX:+UseContainerSupport \         # Leitura de cgroups v2 (default JDK 11+)
  -jar app.jar

# Alternativa com percentagens (JDK 8u191+)
java \
  -XX:InitialRAMPercentage=25.0 \    # -Xms como % da RAM do container
  -XX:MaxRAMPercentage=50.0 \        # -Xmx como % (deixa 50% para non-heap + OS)
  -XX:MaxMetaspaceSize=256m \
  -XX:ReservedCodeCacheSize=128m \
  -jar app.jar
```

**Regra de bolso para container de 2 GB:**
```
Heap:          ~800 MB (40%)
Metaspace:     ~256 MB (13%)
Code Cache:    ~128 MB  (6%)
Thread stacks:  ~64 MB  (3%) [128 threads × 512 KB]
Direct mem:    ~128 MB  (6%)
JVM internal:   ~64 MB  (3%)
OS + buffers:  ~560 MB (28%)
─────────────────────────
Total:         ~2.000 MB
```

> **Específico de versão:** `-XX:InitialRAMPercentage` / `-XX:MaxRAMPercentage` disponíveis desde JDK 8u191. `UseContainerSupport` é `true` por default desde JDK 11. Em JDK 8 antes de 8u191, a JVM via toda a RAM do nó, não do container — problema clássico em K8s.

### Processo de diagnóstico de OOM

```
OutOfMemoryError recebido
│
├── Identificar o tipo de OOM (mensagem completa):
│   ├── "Java heap space"          → heap cheio
│   ├── "GC overhead limit"        → GC usando > 98% do tempo
│   ├── "Metaspace"                → muitas classes, provável ClassLoader leak
│   ├── "Direct buffer memory"     → ByteBuffer.allocateDirect excedeu limite
│   ├── "Unable to create thread"  → stacks ou descritores do OS esgotados
│   └── (sem mensagem, OOMKilled)  → RSS total excedeu limite do container
│
├── Coletar diagnóstico:
│   ├── jcmd <PID> VM.native_memory summary
│   ├── jfr print --events jdk.GCHeapSummary rec.jfr
│   └── heap dump: jcmd <PID> GC.heap_dump /tmp/heap.hprof
│
├── Verificar tendência:
│   ├── Heap growing over time? → leak de objetos
│   ├── Metaspace growing? → ClassLoader leak
│   └── Code Cache full? → JIT desabilitado, aumentar limite
│
└── Ação corretiva (ver tabela na Seção 6.2)
```

### Matriz de decisão para OutOfMemoryError

| OOM Message | Região | Flag para investigar | Fix típico |
|---|---|---|---|
| `Java heap space` | Heap | `-Xmx` | Aumentar heap ou corrigir leak |
| `GC overhead limit exceeded` | Heap | `-XX:GCOverheadLimit` | Heap maior ou GC mais eficiente |
| `Metaspace` | Metaspace | `-XX:MaxMetaspaceSize` | ClassLoader leak ou aumentar limite |
| `Direct buffer memory` | Direct | `-XX:MaxDirectMemorySize` | Tunar Netty/NIO ou aumentar limite |
| `Unable to create native thread` | Thread stacks | `-Xss`, OS `ulimit` | Reduzir threads ou reduzir `-Xss` |
| `Map failed` | Memória virtual | `ulimit -v` | Limite de espaço de endereços |
| (sem Java OOM, pod morto) | RSS total | RSS vs. container limit | Recalcular heap como % do total |

### Baseline de memória: como documentar

```
Baseline de memória — OrdemsService — 2024-11-15 14:30 UTC
──────────────────────────────────────────────────────────
JVM Flags:
  -Xms512m -Xmx512m -XX:MaxMetaspaceSize=256m
  -XX:ReservedCodeCacheSize=128m -Xss512k

Estado após 30 minutos de carga (500 req/s):
  Heap used:       380 MB / 512 MB (74%)
  Metaspace used:   85 MB / 256 MB (33%)
  Code Cache used:  62 MB / 128 MB (48%)
  Threads:         160 × 512 KB = 80 MB
  RSS total:       ~650 MB

Container limit: 1 GB → folga de ~350 MB (35%)
```

---

## 7. Hands-on / Laboratório

### Objetivo

Observar as diferentes regiões de memória em uma JVM real, diagnosticar cada tipo de OOM, e calcular a memória total de um processo.

### Ambiente

```
JDK:   OpenJDK 21.x
Build: Maven 3.8+
Tempo: 60–90 minutos
```

### Código do laboratório

**`src/main/java/lab/MemoryDemo.java`:**

```java
package lab;

import java.lang.management.*;
import java.nio.ByteBuffer;
import java.util.*;

public class MemoryDemo {

    public static void main(String[] args) throws Exception {
        MemoryMXBean memBean = ManagementFactory.getMemoryMXBean();
        List<MemoryPoolMXBean> pools = ManagementFactory.getMemoryPoolMXBeans();

        System.out.println("=== REGIÕES DE MEMÓRIA DA JVM ===\n");

        // Heap
        MemoryUsage heap = memBean.getHeapMemoryUsage();
        System.out.printf("HEAP:%n");
        System.out.printf("  Init:      %6d MB%n", heap.getInit() / 1024 / 1024);
        System.out.printf("  Used:      %6d MB%n", heap.getUsed() / 1024 / 1024);
        System.out.printf("  Committed: %6d MB%n", heap.getCommitted() / 1024 / 1024);
        System.out.printf("  Max:       %6d MB%n", heap.getMax() / 1024 / 1024);

        // Non-Heap (Metaspace + Code Cache)
        MemoryUsage nonHeap = memBean.getNonHeapMemoryUsage();
        System.out.printf("%nNON-HEAP (Metaspace + Code Cache + outros):%n");
        System.out.printf("  Used:      %6d MB%n", nonHeap.getUsed() / 1024 / 1024);
        System.out.printf("  Committed: %6d MB%n", nonHeap.getCommitted() / 1024 / 1024);

        // Pools individuais
        System.out.println("\nPOOLS INDIVIDUAIS:");
        for (MemoryPoolMXBean pool : pools) {
            MemoryUsage u = pool.getUsage();
            if (u != null && u.getUsed() > 1024 * 1024) { // > 1 MB
                System.out.printf("  %-40s used=%5d MB  committed=%5d MB%n",
                    pool.getName(),
                    u.getUsed() / 1024 / 1024,
                    u.getCommitted() / 1024 / 1024);
            }
        }

        // Threads
        ThreadMXBean threadBean = ManagementFactory.getThreadMXBean();
        long stackSizeKB = 512; // -Xss padrão assumido
        System.out.printf("%nTHREADS:%n");
        System.out.printf("  Ativas:    %d%n", threadBean.getThreadCount());
        System.out.printf("  Estimativa de stack: ~%d MB (assumindo %dKB/thread)%n",
            threadBean.getThreadCount() * stackSizeKB / 1024, stackSizeKB);

        // Direct memory
        System.out.println("\nDIRECT MEMORY (alocando 64 MB):");
        long heapBefore = memBean.getHeapMemoryUsage().getUsed();
        ByteBuffer direct = ByteBuffer.allocateDirect(64 * 1024 * 1024);
        long heapAfter = memBean.getHeapMemoryUsage().getUsed();
        System.out.printf("  Heap antes: %d MB, depois: %d MB (sem mudança esperada)%n",
            heapBefore / 1024 / 1024, heapAfter / 1024 / 1024);
        System.out.printf("  Direct memory alocada fora do heap Java%n");
        direct = null;
        System.gc();

        // Estimativa de memória total
        long heapMB = heap.getCommitted() / 1024 / 1024;
        long nonHeapMB = nonHeap.getCommitted() / 1024 / 1024;
        long stacksMB = threadBean.getThreadCount() * stackSizeKB / 1024;
        System.out.printf("%n=== ESTIMATIVA DE RSS TOTAL ===%n");
        System.out.printf("  Heap committed:   %d MB%n", heapMB);
        System.out.printf("  Non-heap:         %d MB%n", nonHeapMB);
        System.out.printf("  Thread stacks:    ~%d MB%n", stacksMB);
        System.out.printf("  JVM internal:     ~50 MB (estimado)%n");
        System.out.printf("  ─────────────────────────────%n");
        System.out.printf("  Total estimado:   ~%d MB%n",
            heapMB + nonHeapMB + stacksMB + 50);
    }
}
```

### Execução com NMT

```bash
mvn clean package -q

# Executar com NMT habilitado
java -cp target/benchmarks.jar \
    -Xms128m -Xmx256m \
    -XX:MaxMetaspaceSize=128m \
    -XX:NativeMemoryTracking=summary \
    -XX:ReservedCodeCacheSize=64m \
    lab.MemoryDemo
```

### Exercícios de extensão

1. Execute e anote os valores de cada região. Qual é o RSS total estimado?
2. Modifique o programa para alocar 1 milhão de `String` curtas em uma lista. Qual região aumenta? Em quanto?
3. Adicione `-XX:MaxMetaspaceSize=32m` e use um loop com `URLClassLoader` para carregar classes dinamicamente. O que acontece? Que mensagem de OOM aparece?
4. Configure `-Xmx=32g` (sem realmente alocar). Verifique com `-XX:+PrintFlagsFinal | grep CompressedOops` se os Compressed OOPs foram desativados.

### Critério de sucesso

- Você consegue identificar no output do `VM.native_memory` qual região corresponde a cada tipo de OOM
- Você consegue calcular a memória total esperada de um processo dado um conjunto de flags JVM
- Você entende por que `-Xmx=container_limit` é incorreto e consegue calcular o valor correto

> **Medido:** OpenJDK 21.0.3, Ubuntu 22.04. MemoryDemo sem alocações adicionais: heap used ~15 MB, Metaspace ~35 MB, Code Cache ~8 MB, threads ~10 MB (~20 threads do sistema). RSS total: ~120 MB.

---

## 8. Casos Reais

### "A JVM está consumindo 8 GB em um pod de 4 GB"

*Sistema: microserviço de relatórios, Spring Boot 3, JDK 17, Kubernetes.*

O pod reiniciava periodicamente. A equipe aumentou `-Xmx` de 1 GB para 2 GB. O pod passou a ser morto mais devagar, mas ainda morria.

```bash
# Análise via jcmd antes do crash (coletado via kubectl exec):
jcmd 1 VM.native_memory summary

# Resultado:
# Java Heap:     committed=2048MB  ← -Xmx configurado
# Class (Meta):  committed=1800MB  ← PROBLEMA: crescendo sem limite
# Thread:        committed=512MB   ← 1.024 threads × 512KB
# Code Cache:    committed=243MB
# Total committed: ~4.6 GB → RSS > 4 GB → OOMKilled
```

**Root cause:** o serviço usava JasperReports, que compilava templates para classes Java em runtime. Cada relatório gerado criava um novo `ClassLoader` com as classes compiladas. O `ClassLoader` antigo nunca era liberado porque uma referência estática no cache de templates o mantinha vivo.

**Diagnóstico do ClassLoader leak:**

```bash
# Verificar número de ClassLoaders carregados
jcmd <PID> VM.classloader_stats

# Contar com jfr
jfr print --events jdk.ClassLoad /tmp/recording.jfr | \
    grep "classLoader" | sort | uniq -c | sort -rn | head -20
```

**Fix:**
1. Limite de cache de templates no JasperReports (máximo 100 templates, evict LRU)
2. `-XX:MaxMetaspaceSize=512m` — força falha com OOM de Metaspace explícito quando o leak ocorre, em vez de crescimento ilimitado até crashar o pod
3. Monitoramento de `jvm_memory_used_bytes{area="nonheap"}` no Prometheus com alerta quando Metaspace ultrapassa 400 MB

**Resultado:** pod estável. Metaspace mantido em ~90 MB com cache gerenciado.

---

## 9. Anti-patterns

### Anti-pattern 1 — Usar `-Xmx` para resolver qualquer OOM

```
❌ OOM: Metaspace → aumentar -Xmx → sem efeito
❌ OOM: Direct buffer memory → aumentar -Xmx → sem efeito
❌ OOM: Unable to create thread → aumentar -Xmx → sem efeito

✅ Cada OOM requer a flag correta para a região correta.
```

### Anti-pattern 2 — `-Xmx` igual ao limite do container

```
Container limit: 1 GB
-Xmx: 1 GB → heap ocupa tudo

RSS real = 1 GB (heap) + 256 MB (Metaspace) + 128 MB (Code Cache)
         + 100 MB (stacks) + 64 MB (JVM) = ~1,55 GB → OOMKilled

Configuração correta:
  -Xmx=512m (50% do limite)
  -XX:MaxMetaspaceSize=256m
  -XX:ReservedCodeCacheSize=128m
  Deixar ~60 MB para stacks e JVM internal
```

### Anti-pattern 3 — Sem `MaxMetaspaceSize` em produção

Sem limite, Metaspace cresce até esgotar a memória virtual. Em ambientes com ClassLoader leaks ou geração dinâmica de classes (CGLib, ByteBuddy), isso leva ao crash gradual — depois de horas ou dias de operação, de forma imprevisível.

### Anti-pattern 4 — `-Xmx=32g` sem considerar Compressed OOPs

```
-Xmx=32g desativa CompressedOOPs automaticamente.
Objetos em um heap de 33 GB ocupam ~50% mais memória que em 31 GB
(referências: 8 bytes em vez de 4 bytes por field).

Para heaps acima de 30 GB, considere:
  -Xmx=31g (mantém CompressedOOPs) + ZGC (lida bem com heaps grandes)
  vs.
  -Xmx=32g (perde CompressedOOPs) sem compensação
```

### Anti-pattern 5 — Thread pool com stacks desnecessariamente grandes

```
-Xss=8m (comum em stacks de recursão profunda) + 500 threads:
  500 × 8 MB = 4 GB apenas em stacks → OOM antes mesmo de alocar objetos

Para a maioria dos servidores web:
  -Xss=256k ou -Xss=512k é suficiente
  Recursão profunda → refatorar para iterativo ou usar Virtual Threads
```

---

## 10. Checklist Operacional

### Antes de fazer deploy

- [ ] RSS total estimado calculado: heap + Metaspace + Code Cache + stacks + direct + JVM ≤ 80% do container limit
- [ ] `-Xms = -Xmx` configurados (heap fixo, sem expansão em runtime)
- [ ] `-XX:MaxMetaspaceSize` configurado explicitamente (sem crescimento ilimitado)
- [ ] `-XX:ReservedCodeCacheSize` configurado (default de 240 MB é geralmente suficiente)
- [ ] `-Xss` calculado pelo número de threads: N_threads × Xss ≤ 5% do container limit
- [ ] `-XX:MaxDirectMemorySize` configurado se a aplicação usa NIO, Netty, ou buffers off-heap

### Em container Kubernetes

- [ ] `-XX:+UseContainerSupport` ativo (default desde JDK 11 — verificar em JDK 8)
- [ ] `-Xmx ≤ 50% do container memory limit` (deixa espaço para non-heap)
- [ ] Alternativa: `-XX:MaxRAMPercentage=50.0` (mais seguro, ajusta automaticamente)
- [ ] Alerta Prometheus configurado: `jvm_memory_used_bytes{area="nonheap"}` > 80% de MaxMetaspaceSize

### Diagnóstico de OOM

- [ ] Mensagem completa do OOM identificada (tipo de região)
- [ ] `jcmd <PID> VM.native_memory summary` coletado antes do crash (ou com `-XX:+HeapDumpOnOutOfMemoryError` configurado)
- [ ] Tendência verificada: cada região está crescendo ou estável?
- [ ] Heap dump analisado para `Java heap space`: usar Eclipse MAT ou `jmap`

### Performance de JIT

- [ ] Code Cache usage < 80% de `ReservedCodeCacheSize`
- [ ] Log de JIT sem mensagens `CodeCache is full`
- [ ] Warm-up de JIT completo antes de medir performance em benchmark

---

## 11. Deep Dive

### Humongous Objects no G1GC

No G1GC, o heap é dividido em regiões de tamanho fixo (default: 1–32 MB, calculado pelo G1). Objetos maiores que 50% de uma região são considerados **Humongous** e alocados em regiões contíguas dedicadas.

**Problema:** Humongous allocations ocorrem fora do TLAB, requerem sincronização global, e podem triggerar GC prematuro:

```java
// Exemplo de Humongous allocation (com region size de 4 MB)
byte[] buffer = new byte[2 * 1024 * 1024]; // 2 MB > 50% de 4 MB → Humongous

// Sintoma: picos de latência correlacionados com alocações de arrays grandes
// Diagnóstico:
jfr print --events jdk.GCHeapSummary,jdk.G1HeapRegionInformation rec.jfr
```

**Mitigações:**
1. Aumentar região G1: `-XX:G1HeapRegionSize=16m` (aceita objetos de até 8 MB sem ser Humongous)
2. Reuse de buffers: pool de `ByteBuffer` pré-alocados em vez de alocar/descartar
3. Migrar para ZGC: ZGC não tem conceito de Humongous (objetos grandes são tratados uniformemente)

### Compressed Class Space

O Metaspace é dividido internamente em duas partes:

```
Metaspace = Class Space + Non-class Space

Class Space:     ponteiros de classe (Klass*) — limitado a 1 GB (Compressed Class Pointer)
Non-class Space: bytecode, constant pool, anotações — crescimento menos restrito
```

O `Class Space` tem limite de 1 GB para que ponteiros de classe caibam em 32 bits (Compressed Class Pointers). Em aplicações com muitas classes (frameworks que geram muitos proxies), o Class Space pode esgotar antes do Non-class Space.

```bash
# Verificar separadamente
jcmd <PID> VM.metaspace
# Class space used 890 MB, capacity 920 MB → próximo do limite de 1 GB!
```

### Memory Mapped Files e RSS

`FileChannel.map()` cria um mapeamento de arquivo em memória. O arquivo inteiro não é carregado imediatamente — páginas são carregadas conforme são acessadas (page fault).

```java
// Mapeamento de arquivo de 2 GB
MappedByteBuffer buf = channel.map(FileChannel.MapMode.READ_ONLY, 0, 2_000_000_000);
// RSS inicial: ~0 MB (nenhuma página carregada)
// Após acessar todas as páginas: RSS += 2 GB
// Não conta em -Xmx, mas conta no RSS do pod!
```

Essa é uma fonte de crescimento de RSS frequentemente esquecida em aplicações que usam memory-mapped files para cache de dados (Lucene, Kafka).

### ZGC e Load Barriers

O ZGC (Z Garbage Collector) usa **colored pointers** — os 42 bits superiores do endereço de 64 bits carregam metadados de GC:

```
Ponteiro ZGC (64 bits):
  [bits 63-46: zeros] [bit 45: Finalizable] [bit 44: Remapped]
  [bit 43: Marked1] [bit 42: Marked0] [bits 41-0: endereço real]
```

Para ler um objeto, o ZGC insere um **load barrier** que verifica se o ponteiro está "colorido" e o realoca se necessário. Isso elimina stop-the-world pauses (o GC acontece concorrentemente com as threads de aplicação).

**Custo:** load barriers adicionam ~1–5 ns por acesso a referência de objeto. Em hot loops com muitas leituras de objeto, isso pode ser perceptível — especialmente em JDK 21 onde o ZGC generacional tem barreiras adicionais.

### JVM startup e alocação inicial de memória

Quando a JVM inicia, as regiões são reservadas mas não committed:

```
Startup timeline:
  t=0ms:  JVM reserva endereços (reserved = -Xmx, mas RSS ≈ 0)
  t=5ms:  Classes do bootstrap (java.lang.*) carregadas → Metaspace começa a crescer
  t=50ms: Application classes carregadas → Metaspace ~30-60 MB
  t=200ms: Primeiro GC minor (Eden cheio de objetos de init) → Eden committed
  t=500ms: Spring context load → heap e Metaspace crescem rapidamente
  t=2-5s:  Warm-up completo, heap e Metaspace se estabilizam

RSS cresce ao longo dos primeiros minutos — não no momento exato do start.
Monitoring de RSS nos primeiros 60s pode mostrar crescimento "normal" de init.
```

---

## 12. Exercícios

### Básico

**B1 — Diagnóstico de OOM**

Um container Kubernetes com `memory limit: 2Gi` reinicia com `OOMKilled`. A JVM tem `-Xmx=2g` configurado. O log Java não mostra nenhum `OutOfMemoryError`. Explique o que aconteceu e forneça a configuração correta.

**B2 — Regiões de memória**

Para cada `OutOfMemoryError` abaixo, identifique: (a) qual região foi afetada, (b) qual flag controla essa região, (c) a causa mais provável:
- `OutOfMemoryError: Metaspace`
- `OutOfMemoryError: Direct buffer memory`
- `OutOfMemoryError: Unable to create new native thread`

**B3 — Cálculo de RSS**

Uma aplicação tem: `-Xmx=512m`, `-XX:MaxMetaspaceSize=256m`, `-XX:ReservedCodeCacheSize=128m`, 200 threads com `-Xss=512k`. Estime o RSS máximo esperado. O container pode ter `memory limit: 1Gi`? E `1.5Gi`?

---

### Intermediário

**I1 — Compressed OOPs**

Um arquiteto propõe aumentar o heap de 28 GB para 33 GB para reduzir GC frequency. Que efeito colateral importante isso tem? Calcule aproximadamente o impacto no tamanho do heap em uma aplicação com 100 milhões de objetos, cada um com 5 referências internas.

**I2 — ClassLoader leak**

Você monitora Metaspace de um servidor de aplicação e observa que cresce 50 MB por hora, mesmo com tráfego constante. Após 8 horas, `OutOfMemoryError: Metaspace`. Descreva: (a) mecanismo do ClassLoader leak, (b) como diagnosticar com JFR e jcmd, (c) como configurar para que o OOM apareça mais cedo e seja mais fácil de diagnosticar.

**I3 — TLAB e allocation pressure**

Um serviço processa 10.000 req/s, cada requisição criando em média 500 objetos de 64 bytes. Calcule: (a) taxa de alocação em MB/s, (b) usando Little's Law para GC (módulo 1.1.3), se os objetos vivem em média 10ms, qual o tamanho necessário do Young Generation para que ele não esgote mais de 1x por segundo?

---

### Avançado

**A1 — Humongous allocation**

Um serviço de processamento de imagens tem GC pauses de 200ms a cada 30 segundos, apesar de usar G1GC com `-XX:MaxGCPauseMillis=50`. O flame graph não mostra nenhum hot path óbvio. Você suspeita de Humongous allocations. Descreva: (a) como confirmar a hipótese com JFR, (b) o mecanismo pelo qual Humongous allocations causam pauses no G1GC, (c) duas estratégias de fix sem mudar o GC.

**A2 — Code Cache saturation**

Um serviço tem performance normal durante os primeiros 5 minutos após restart, depois degrada em ~40% e estabiliza. Você suspeita de Code Cache cheio. Como confirmar a hipótese? Quais métricas verificar? Se confirmado, quais são as opções (em ordem de preferência) para resolver?

**A3 — Memória em Virtual Threads**

Um serviço migra de 500 platform threads para Virtual Threads (JDK 21). Antes: `-Xss=512k` × 500 = 250 MB de stacks. Após a migração: (a) o consumo de stack muda? Como? (b) o `VM.native_memory summary` vai mostrar Thread section com menos memória? (c) qual novo recurso se torna o gargalo de memória e como dimensioná-lo?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** `-Xmx=2g` aloca 2 GB para o heap. Metaspace (~256 MB) + Code Cache (~128–240 MB) + stacks (~100 MB) + JVM internal (~64 MB) adicionam ~550–660 MB. RSS total ≈ 2,6–2,7 GB > 2 GB → OOMKilled pelo kernel. Fix: `-Xmx=1g` (50% do limite) + `-XX:MaxMetaspaceSize=256m` + `-XX:ReservedCodeCacheSize=128m`.

**B2:** (a) Metaspace → `-XX:MaxMetaspaceSize` → ClassLoader leak ou muitas classes geradas dinamicamente. (b) Direct buffer → `-XX:MaxDirectMemorySize` → ByteBuffer.allocateDirect() não sendo liberado (heap não faz GC, Cleaners não executam). (c) Unable to create thread → `-Xss` e `ulimit -u` → muitas threads criadas (stacks esgotam memória virtual ou OS limit de processos).

**B3:** Heap committed ≤ 512 MB + Metaspace ≤ 256 MB + Code Cache ≤ 128 MB + stacks = 200 × 0,5 MB = 100 MB + JVM ~50 MB = ~1.046 MB total. Container 1Gi = 1.024 MB: insuficiente (ultrapassa por ~22 MB). Container 1.5Gi = 1.536 MB: suficiente, com ~490 MB de folga para OS e variação.

**I1:** Heaps acima de 32 GB desativam CompressedOOPs. Cada referência: 4 bytes → 8 bytes. 100 milhões de objetos × 5 referências × 4 bytes extras = 2 GB adicionais de overhead. O heap de 33 GB efetivamente armazenará menos objetos úteis que 28 GB com CompressedOOPs. Considere 31 GB + ZGC em vez de 33 GB.

**I2:** (a) ClassLoader leak: cada ClassLoader mantém referência a todas as suas classes no Metaspace. Se o ClassLoader não é coletado (ex: referência estática), as classes ficam no Metaspace indefinidamente. (b) `jcmd <PID> VM.classloader_stats` — número de ClassLoaders crescendo. JFR: `jfr print --events jdk.ClassLoad` filtrando por ClassLoader name. (c) `-XX:MaxMetaspaceSize=256m` faz o OOM ocorrer após ~5 horas em vez de 8, mais previsível para detectar e testar.

**I3:** (a) Taxa de alocação = 10.000 × 500 × 64 bytes = 320 MB/s. (b) N_young = λ_alloc × R_vida = 320 MB/s × 0,010s = 3,2 MB de objetos vivos simultaneamente. Para não esgotar mais de 1x/segundo: Young Gen deve ser ≥ 320 MB × 1s = 320 MB. Na prática, configure Young Gen para ~2–3× esse valor (640–960 MB) para absorver variação de carga.

**A1:** (a) JFR: `jfr print --events jdk.G1HeapRegionInformation,jdk.GarbageCollection rec.jfr` — verificar regiões marcadas como HUMONGOUS correlacionadas com pausas. Também: `-Xlog:gc+humongous*`. (b) Humongous allocations requerem regiões contíguas livres. Quando o G1 não tem regiões contíguas suficientes, triggera evacuação (mixed GC ou full GC) para compactar — causando pauses maiores que `-XX:MaxGCPauseMillis`. (c) Fix 1: `-XX:G1HeapRegionSize=16m` (aumenta o threshold de Humongous para 8 MB). Fix 2: pool de ByteBuffer reutilizados em vez de alocar/descartar a cada imagem.

**A2:** Confirmar: (a) `-Xlog:codecache*:file=cc.log` — verificar `CodeCache is full` ou `% full` crescendo. (b) `jcmd <PID> Compiler.codecache` — `used` próximo de `size`. (c) JFR: `jfr print --events jdk.CodeCacheFull`. Opções em ordem: 1) `-XX:ReservedCodeCacheSize=512m` (mais simples, sem risco). 2) `-XX:+UseCodeCacheFlushing` (default true em JDK 21 — verifica se já está habilitado). 3) Investigar por que o cache está cheio (muitas compilações JIT, possível classe com geração excessiva de código).

**A3:** (a) Com Virtual Threads, a stack não é contínua de 512 KB — começa com ~2 KB e cresce sob demanda. 500 VTs × 2 KB inicial = ~1 MB (vs. 250 MB com platform threads). (b) Sim — `VM.native_memory` Thread section vai mostrar muito menos `committed` para carrier threads (8–16 threads × 512 KB = 4–8 MB). Mas VT stacks vivem no heap Java (como objetos), então o heap pode precisar ser ligeiramente maior. (c) O novo gargalo é o pool de conexões de banco de dados. Com VTs, é fácil ter 10.000 VTs simultâneas — todas tentando pegar conexão do banco. `N_db = λ × R_db` (Lei de Little do módulo 1.1.3) — o pool de DB deve ser dimensionado pelo workload real, não pelo número de threads.

</details>

---

## 13. Resumo Executivo

- **A memória de um processo JVM tem seis regiões independentes:** heap, Metaspace, Code Cache, thread stacks, direct memory e JVM internal. Cada uma tem suas próprias flags, limites e tipos de OOM. Configurar apenas `-Xmx` é insuficiente.
- **`-Xmx = container limit` é o erro mais comum em K8s:** non-heap (Metaspace + Code Cache + stacks) adiciona 500 MB–1 GB acima do heap. RSS total ultrapassa o limite → OOMKilled sem mensagem Java no log. Use `-Xmx ≤ 50% do container limit`.
- **Metaspace sem limite é risco de crash:** sem `-XX:MaxMetaspaceSize`, o Metaspace cresce até esgotar a memória virtual — pode levar horas ou dias. Sempre configure em produção.
- **TLAB torna alocação de objetos quase gratuita (~3 ns):** o custo de performance é pago no GC, não na alocação individual. Otimizar "não crie objetos" raramente é a resposta certa — otimize a taxa de alocação total e o tempo de vida dos objetos.
- **Compressed OOPs reduz heap em 30–50% para heaps abaixo de 32 GB:** heaps ≥ 32 GB desativam automaticamente esse recurso, aumentando o tamanho de cada referência de 4 para 8 bytes. `-Xmx=31g` pode ser mais eficiente que `-Xmx=33g`.
- **Code Cache cheio desabilita o JIT silenciosamente:** a aplicação não lança exceção — simplesmente para de compilar novos métodos. Performance degrada 10–100× para código novo. Monitor o Code Cache usage e configure com folga.
- **Virtual Threads deslocam o problema de stacks para o pool de DB:** 500 platform threads × 512 KB = 250 MB de stacks → 500 VTs ≈ 1 MB. O ganho é real, mas o pool de conexões de banco torna-se o novo gargalo — dimensione-o com a Lei de Little.
- **ClassLoader leaks são a causa mais comum de `OOM: Metaspace`:** CGLib, ByteBuddy, JasperReports e hot reload de frameworks criam ClassLoaders que nunca são liberados. Detecte com `jcmd VM.classloader_stats` e JFR.
- **Humongous allocations causam pauses inesperados no G1GC:** arrays maiores que 50% do tamanho da região G1 são alocados em regiões dedicadas, fora do TLAB. Pools de ByteBuffer e aumento de region size resolvem o problema.
- **O modelo de memória da JVM é o palco de todo o resto:** GC (módulo 1.3.x), JIT (módulo 1.4.x), e threading (módulo 1.5.x) só fazem sentido sobre esse mapa. Internalize esta estrutura primeiro.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.2.2

Este módulo mapeou onde cada tipo de informação vive na memória da JVM. O **Módulo 1.2.2 — Class Loading: Delegação Hierárquica e Bootstrap/Platform/App ClassLoaders** aprofunda especificamente como o Metaspace é populado — o mecanismo de carregamento de classes que determina quando e por que o Metaspace cresce.

### O que você aprenderá

- A hierarquia de ClassLoaders: Bootstrap → Platform → Application → Custom
- O modelo de delegação pai → filho e por que ClassLoaders customizados podem criar isolamento de classes
- Como ClassLoader leaks ocorrem: quais referências mantêm um ClassLoader vivo
- Diagnóstico de leaks com JFR (`jdk.ClassLoad`, `jdk.ClassLoaderStatistics`) e com `jcmd VM.classloader_stats`
- Hot reload em aplicações JVM: como frameworks como Spring DevTools e JRebel gerenciam ClassLoaders para evitar leaks

### Evolução de conhecimento

No módulo 1.2.1 você aprendeu **o que** cada região de memória armazena e **como** dimensioná-las. No módulo 1.2.2 você aprenderá **como** o Metaspace é populado dinamicamente durante a execução — o mecanismo que determina quando ele cresce, quando encolhe (GC de classes), e como leaks ocorrem.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| JEP 122 — "Remove the Permanent Generation" | JEP | A decisão de criar o Metaspace. Explica o problema com PermGen e os objetivos do Metaspace. |
| Aleksey Shipilëv — "JVM Anatomy Quarks: Compressed References" | Blog | Como Compressed OOPs funciona, o limite de 32 GB, impacto no layout de objetos. |
| OpenJDK — NMT (Native Memory Tracking) documentation | Docs | Referência completa para interpretar output do `VM.native_memory`. |
| Nitsan Wakart — "JVM Memory Model" | Blog | Análise prática de como a JVM organiza memória off-heap e direct memory. |
| Monica Beckwith — "G1GC in JDK 17+" (JavaOne 2023) | Vídeo | Humongous objects, region sizing, como o G1 decide entre Minor/Mixed/Full GC. |
