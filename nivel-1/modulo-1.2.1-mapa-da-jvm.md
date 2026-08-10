# Módulo 1.2.1 — Mapa da JVM: Heap, Metaspace, Code Cache, Stacks e Native Memory

> **Pré-requisitos:** [Módulo 1.1.1 — Metodologia de Performance Engineering], [Módulo 1.1.3 — Latência, Throughput e Little's Law]
> **Tempo estimado:** 3 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um engenheiro recebeu `OutOfMemoryError: Metaspace` em produção e tentou resolver aumentando `-Xmx`. Não funcionou, e não podia funcionar: `-Xmx` controla o heap, enquanto o Metaspace é uma região de memória nativa completamente separada, governada por `-XX:MaxMetaspaceSize`.

O erro parece bobo isoladamente, mas é sistemático — e a razão é que a maioria do material introdutório trata "memória da JVM" como sinônimo de "heap Java". Sem um mapa mental correto, a flag certa é aplicada à região errada, e horas de investigação se perdem antes que alguém questione a premissa.

### Por que isso importa

A memória de um processo JVM é a soma de várias regiões independentes. Cada uma tem mecanismo de alocação próprio, flags próprias e um tipo específico de `OutOfMemoryError`.

**Tabela 1.2.1-1 — O que acontece ao ignorar cada região**

| Região ignorada | Sintoma em produção |
|---|---|
| Metaspace sem limite | Crescimento gradual até crash, sem previsibilidade |
| Code Cache subdimensionado | JIT desabilitado silenciosamente; degradação severa e permanente |
| Thread stacks com muitas threads | 500 threads × 1 MB reservado = 500 MB de espaço de endereçamento |
| Direct memory sem limite | `OutOfMemoryError: Direct buffer memory` em aplicações NIO/Netty |
| Container sem margem para non-heap | `OOMKilled` pelo kernel, **sem nenhuma mensagem Java no log** |

### Impacto real em produção

Em Kubernetes, o erro mais comum é `-Xmx` igual ao limite de memória do container. A JVM dedica toda a RAM ao heap; Metaspace, Code Cache, stacks e memória interna acrescentam centenas de megabytes acima disso; o RSS ultrapassa o limite e o kernel mata o processo com `SIGKILL`.

O detalhe que torna esse modo de falha especialmente caro: **não há `OutOfMemoryError`.** O processo simplesmente desaparece. Quem procura a causa no log da aplicação não encontra nada, porque a JVM nunca soube que estava morrendo.

### Sintomas comuns de mapa mental incorreto

- Pod reinicia periodicamente sem `OutOfMemoryError` no log Java (OOMKilled pelo kernel).
- `OutOfMemoryError: Metaspace` após horas ou dias de operação normal (ClassLoader leak).
- Performance degrada após o warm-up e melhora após restart (Code Cache cheio → JIT desabilitado).
- `StackOverflowError` em recursão moderada (stack configurada pequena demais).

---

## 2. Fundamentos Conceituais

### O mapa completo da memória de um processo JVM

**Figura 1.2.1-1 — As seis regiões**

```
┌──────────────────────────────────────────────────────────────────────┐
│                   PROCESSO JVM  (memória total = RSS)                │
│                                                                      │
│  ┌────────────────────────────────┐  ┌────────────────────────────┐  │
│  │            HEAP                │  │        METASPACE           │  │
│  │  ┌──────────────┬───────────┐  │  │  Estruturas Klass          │  │
│  │  │  Young Gen   │  Old Gen  │  │  │  Bytecode de métodos       │  │
│  │  │ Eden  S0  S1 │           │  │  │  Constant pool, anotações  │  │
│  │  └──────────────┴───────────┘  │  │  (memória NATIVA)          │  │
│  │  Objetos Java em runtime       │  │  -XX:MaxMetaspaceSize      │  │
│  │  -Xms / -Xmx                   │  └────────────────────────────┘  │
│  └────────────────────────────────┘                                  │
│                                      ┌────────────────────────────┐  │
│  ┌────────────────────────────────┐  │       CODE CACHE           │  │
│  │        THREAD STACKS           │  │  Código nativo C1/C2       │  │
│  │  Uma stack por platform thread │  │  Stubs e adaptadores       │  │
│  │  Frames, variáveis locais      │  │  -XX:ReservedCodeCacheSize │  │
│  │  -Xss / -XX:ThreadStackSize    │  └────────────────────────────┘  │
│  └────────────────────────────────┘                                  │
│                                      ┌────────────────────────────┐  │
│  ┌────────────────────────────────┐  │   DIRECT / NATIVE MEMORY   │  │
│  │      JVM INTERNAL (C heap)     │  │  ByteBuffer.allocateDirect │  │
│  │  Metadados de GC, card table   │  │  Arena / MemorySegment     │  │
│  │  Workspace do JIT, símbolos    │  │  mmap, Netty, off-heap     │  │
│  └────────────────────────────────┘  │  -XX:MaxDirectMemorySize   │  │
│                                      └────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

Apenas a primeira região é gerenciada pelo garbage collector. As outras cinco não aparecem em nenhum heap dump, não são liberadas por `System.gc()`, e ainda assim contam integralmente para o limite de memória do seu container.

### Terminologia: reserved, committed, used

**Tabela 1.2.1-2 — Três números que não são a mesma coisa**

| Termo | Significado | Analogia |
|---|---|---|
| **Reserved** | Espaço de endereçamento virtual reservado — sem RAM física | Terreno com escritura, sem construção |
| **Committed** | Páginas mapeadas e disponíveis (RAM ou swap) | Fundação construída |
| **Used** | Committed que contém dados ativos | Casa habitada |

```
Heap: reserved = 2 GB, committed = 512 MB, used = 380 MB

- A JVM reservou 2 GB de endereços virtuais logo no startup
- Apenas 512 MB têm páginas fisicamente mapeadas
- 380 MB contêm objetos Java vivos
- O GC opera sobre committed (512 MB), não sobre reserved (2 GB)
```

> **Insight:** confundir esses três números é a raiz de metade dos diagnósticos errados de memória. O limite do cgroup enxerga **RSS**, que se aproxima do *committed* efetivamente tocado. O `ps` mostra `VSZ`, que inclui o *reserved* e por isso costuma assustar sem motivo. E o dashboard de heap mostra *used*, que pode estar tranquilo enquanto o processo morre. Sempre pergunte qual dos três a métrica que você está olhando reporta.

---

## 3. Base Teórica

### Heap: estrutura e hipótese geracional

O heap é onde vivem os objetos criados com `new`. É a única região gerenciada pelo GC.

**Hipótese geracional:** a maioria dos objetos morre jovem; os que sobrevivem tendem a viver muito mais. Essa observação empírica — não um teorema — justifica dividir o heap em gerações e coletar a jovem com muito mais frequência.

```
Young Generation:
  Eden:   onde novos objetos são alocados (via TLAB — ver Seção 4)
  S0/S1:  survivor spaces, para o que sobreviveu às primeiras coletas

Old Generation:
  Objetos que sobreviveram a N coletas (N = MaxTenuringThreshold, default 15)
  Objetos grandes, alocados diretamente (Humongous no G1 — ver Seção 11)
```

**Tabela 1.2.1-3 — Flags de heap (defaults do OpenJDK 25, x86-64)**

| Flag | Significado | Default |
|---|---|---|
| `-Xms` | Tamanho inicial do heap | 1/64 da RAM (ergonomia de *server-class machine*: ≥ 2 CPUs e ≥ 2 GB) |
| `-Xmx` | Tamanho máximo do heap | 1/4 da RAM — **sem teto absoluto**; em máquinas grandes, dezenas de GB |
| `-XX:NewRatio` | Razão Old/Young | 2 (Old = 2/3, Young = 1/3) — **honrado por Serial e Parallel**. O G1, default desde o JDK 9, dimensiona a young dinamicamente pela meta de pausa e ignora `NewRatio` |
| `-XX:SurvivorRatio` | Razão Eden/Survivor | 8 → Young = Eden + 2 survivors = 10 partes, Eden = 8/10 |
| `-XX:MaxTenuringThreshold` | Coletas antes de promover | 15 |

> **Fonte primária:** Oracle *HotSpot Virtual Machine Garbage Collection Tuning Guide*, seção "Ergonomics" — define as frações 1/64 e 1/4 sem impor teto absoluto ao `-Xmx`. A orientação oficial é aproximar o máximo da RAM disponível sem causar swapping, não um valor fixo.

`OutOfMemoryError: Java heap space` significa heap cheio com o GC incapaz de liberar espaço suficiente. Causas: leak, heap subdimensionado, ou pressão de alocação com objetos de vida longa (a relação `N_gc = λ_alloc × R_gc` do Módulo 1.1.3, Seção 11).

### Metaspace: metadados de classes

O Metaspace armazena estruturas `Klass` (a representação interna de um tipo), bytecode de métodos, constant pool, anotações e descritores de campo. **Não armazena instâncias** — apenas definições.

**Histórico:**

- **Até o JDK 7:** chamava-se PermGen, ficava **dentro do heap**, com limite fixo default na casa de dezenas de MB.
- **JDK 8 (JEP 122):** virou Metaspace, em memória nativa, **sem limite por default** — cresce até esgotar a memória do processo.

**Tabela 1.2.1-4 — Flags de Metaspace (OpenJDK 25)**

| Flag | Default |
|---|---|
| `-XX:MetaspaceSize` | ~21 MB — limiar para a primeira coleta de classes, não um limite |
| `-XX:MaxMetaspaceSize` | **Sem limite** |
| `-XX:CompressedClassSpaceSize` | 1 GB (ver Seção 11) |

> **Insight:** a troca do PermGen pelo Metaspace resolveu um problema e criou outro. O PermGen estourava cedo e de forma previsível, com uma mensagem clara. O Metaspace, sem limite, transforma um bug de ClassLoader em crescimento silencioso que só se manifesta horas ou dias depois — muitas vezes como `OOMKilled` do container, sem `OutOfMemoryError` nenhum. **Configurar `MaxMetaspaceSize` não é sobre limitar memória; é sobre converter uma falha silenciosa em uma falha diagnosticável.**

### Code Cache: código nativo compilado

Guarda o código nativo produzido pelo JIT, mais stubs e adaptadores. Desde o JDK 9 é **segmentado**, por default:

```
Non-profiled Code:  código C2 final, sem instrumentação de profiling
Profiled Code:      código C1 com profiling
Non-nmethod Code:   stubs, adaptadores, pontes para código nativo
```

A segmentação existe para melhorar a localidade no instruction cache do processador: código C2 quente fica agrupado, sem stubs e código de profiling intercalados.

| Flag | Default (OpenJDK 25) |
|---|---|
| `-XX:ReservedCodeCacheSize` | 240 MB (com tiered compilation ativo) |
| `-XX:+UseCodeCacheFlushing` | `true` |

**Quando o Code Cache enche**, o JIT para de compilar e emite `CodeCache is full. Compiler has been disabled.` A aplicação não falha — ela apenas volta ao interpretador para todo código novo. É a pior categoria de falha de performance: silenciosa, permanente e invisível para health checks.

> **Específico de versão (JDK 24–25):** o **AOT cache do Projeto Leyden** introduz um artefato adicional no ciclo de vida do código compilado — classes carregadas e ligadas antecipadamente (JEP 483, JDK 24), configuração simplificada de linha de comando (JEP 514, JDK 25) e profiling de métodos AOT (JEP 515, JDK 25). Ele não é uma região de memória do processo no sentido deste mapa (vive em arquivo), mas altera quanto e quando o Code Cache é preenchido no startup. O Módulo 1.4.1 trata o assunto.

### Thread Stacks

Cada platform thread recebe uma stack dedicada. Cada chamada de método empilha um *frame* com variáveis locais, pilha de operandos e endereço de retorno.

**Flag:** `-Xss` / `-XX:ThreadStackSize`. O default em Linux x86-64 é **1.024 KB (1 MB)** e varia por plataforma:

```bash
java -XX:+PrintFlagsFinal -version | grep ThreadStackSize
```

> **Armadilha:** esse 1 MB é **reservado**, não commitado. As páginas só passam a consumir RAM conforme a thread realmente aprofunda a pilha, e a maioria das threads nunca usa mais que algumas dezenas de KB. Por isso 1.000 threads reservam ~1 GB de endereçamento virtual mas contribuem com muito menos para o RSS. Confundir os dois leva tanto a pânico injustificado (olhando `VSZ`) quanto a subestimativa perigosa (ignorando que a reserva ainda precisa caber no espaço de endereços).

`StackOverflowError` indica recursão excessiva. Raramente se resolve aumentando `-Xss` — normalmente é bug de terminação de recursão.

### Direct Memory e off-heap

Memória alocada fora do heap Java, por três caminhos distintos no baseline 25:

```java
// 1. ByteBuffer direto — o caminho clássico
ByteBuffer buf = ByteBuffer.allocateDirect(64 * 1024 * 1024);

// 2. Memory-mapped file
MappedByteBuffer mapped = channel.map(READ_ONLY, 0, size);

// 3. FFM API — o caminho moderno, com ciclo de vida determinístico
try (Arena arena = Arena.ofConfined()) {
    MemorySegment segment = arena.allocate(64 * 1024 * 1024);
    // ... uso ...
}   // liberação AQUI, no fechamento do Arena — não quando o GC decidir
```

A diferença entre (1) e (3) é a que mais importa para performance. Um `ByteBuffer` direto é liberado por um `Cleaner` que só roda **quando o objeto Java que o referencia é coletado**. Se o heap está folgado e o GC roda pouco, a memória nativa cresce sem que nada no heap indique problema — o clássico "o heap está em 30% e o pod morreu".

> **Específico de versão (JDK 22+):** a **FFM API** (Foreign Function & Memory, JEP 454, final no JDK 22) tornou-se o caminho suportado para off-heap. `Arena` dá liberação determinística e escopo verificado, eliminando tanto a dependência do GC quanto o risco de *use-after-free* que o `Unsafe` permitia. Ela também é a sucessora recomendada do JNI para interoperabilidade nativa. Os Módulos 3.x tratam FFM em profundidade.

**Flag:** `-XX:MaxDirectMemorySize`, cujo default é o valor de `-Xmx`. Estourá-lo produz `OutOfMemoryError: Direct buffer memory`.

---

## 4. Funcionamento na JVM

### TLAB: como objetos são realmente alocados

Alocar diretamente no Eden compartilhado exigiria sincronização entre todas as threads. Em vez disso, cada thread recebe um **Thread-Local Allocation Buffer**: uma fatia privada do Eden onde aloca sem coordenação com ninguém.

```
Eden (compartilhado):
  ┌────────┬────────┬────────┬────────┬──────────────────────────┐
  │ TLAB t1│ TLAB t2│ TLAB t3│ TLAB t4│      espaço livre        │
  └────────┴────────┴────────┴────────┴──────────────────────────┘

Alocação dentro do TLAB (caminho rápido):
  1. obj_size <= espaço livre no TLAB?
  2. Sim → incrementa o ponteiro de topo. Poucas instruções, sem barreira.
  3. Não → caminho lento: pede um novo TLAB ao alocador compartilhado
```

O caminho rápido é da ordem de **poucos nanossegundos** — comparável a um acesso a L1. O custo real da alocação não está aqui; está no GC que eventualmente terá de coletar o que foi alocado, e no caminho lento quando o Eden acaba.

> **Armadilha:** obter um novo TLAB **não** é o que produz picos de latência de milissegundos — é uma operação de sub-microssegundo. O pico vem do passo seguinte, quando o alocador compartilhado não tem espaço e precisa disparar uma coleta, ou quando o objeto é grande demais para caber em um TLAB. Atribuir o custo ao refill manda a investigação para o tamanho do TLAB, quando o alvo correto é a **taxa de alocação** e o dimensionamento da young generation.

### Layout de objetos no heap

Todo objeto Java tem um *header* seguido dos campos. No baseline 25 existem **dois layouts possíveis**, e saber qual está ativo muda a aritmética de footprint.

**Layout clássico (default no JDK 25):**

```
┌────────────────────────────────────────────────────┐
│ Mark Word — 64 bits                                │
│  Estados: unlocked / thin-lock / fat-lock / marked │
│  Hash code, GC age (4 bits), lock bits             │
├────────────────────────────────────────────────────┤
│ Class Pointer — 32 bits (com UseCompressedClass-   │
│ Pointers, default) ou 64 bits                      │
│  Aponta para a Klass no Metaspace                  │
├────────────────────────────────────────────────────┤
│ Campos de instância                                │
│ [padding até múltiplo de 8 bytes]                  │
└────────────────────────────────────────────────────┘

Header total: 12 bytes (96 bits) na configuração default
```

> **Específico de versão (JDK 18+):** o mark word **não tem mais estado *biased***. O biased locking foi desabilitado por default no JDK 15 (JEP 374) e o código foi **removido no JDK 18** (JDK-8256425). Diagramas de mark word com um bit de *biased* circulam amplamente e estão desatualizados há sete releases.

**Compact Object Headers (JEP 519, product no JDK 25):**

```bash
java -XX:+UseCompactObjectHeaders ...
```

O header cai de **96 para 64 bits** — 12 para 8 bytes — comprimindo mark word e ponteiro de classe em uma única palavra, preservando hash code, GC age e bits de locking.

> **Específico de versão (JDK 25):** a JEP 519 é **product** no 25 (foi experimental no 24, via JEP 450), mas **desligada por default**. Ela precisa ser habilitada explicitamente com `-XX:+UseCompactObjectHeaders`. Trate-a como um ajuste consciente de footprint, não como comportamento vigente — e meça antes de adotar, pelo motivo da tabela abaixo.

O ganho **não** é de 4 bytes por objeto. Como todo objeto é alinhado em 8 bytes, economizar 4 bytes de header só produz efeito quando isso faz o objeto atravessar uma fronteira de alinhamento:

**Tabela 1.2.1-5 — Quando os headers compactos economizam de fato**

| Bytes de campos | Clássico (12 + N, alinhado) | Compacto (8 + N, alinhado) | Ganho |
|---|---|---|---|
| 4 | 16 | 16 | **0** |
| 8 | 24 | 16 | **8** |
| 12 | 24 | 24 | **0** |
| 16 | 32 | 24 | **8** |
| 20 | 32 | 32 | **0** |
| 24 | 40 | 32 | **8** |

O padrão alterna: metade das classes economiza 8 bytes, a outra metade não economiza nada — média de ~4 bytes por objeto, mas com variância enorme entre workloads. Um heap dominado por uma classe "sortuda" ganha 25–33%; um dominado por uma classe "azarada" não ganha nada. **É por isso que a JEP precisa ser medida no seu heap, não estimada.**

**Dois exemplos concretos:**

```java
class Point { int x; int y; }       // 8 bytes de campos
// Clássico: 12 + 8 = 20 → 24 bytes
// Compacto:  8 + 8 = 16 → 16 bytes   ← ganho de 33%
```

```java
// java.lang.String desde o JDK 9 (Compact Strings, JEP 254):
//   byte[] value;  byte coder;  int hash;  boolean hashIsZero;
// = 4 (ref) + 4 (int) + 1 + 1 = 10 bytes de campos
// Clássico: 12 + 10 = 22 → 24 bytes
// Compacto:  8 + 10 = 18 → 24 bytes   ← ganho ZERO
```

> **Armadilha:** o campo `value` de `String` é um **`byte[]`**, não `char[]`, desde o JDK 9 (Compact Strings, JEP 254). Strings puramente LATIN-1 usam um byte por caractere; só quando há caractere fora do LATIN-1 o array passa a UTF-16 com dois bytes, sinalizado pelo campo `coder`. Material que ainda diz `char[]` está descrevendo o JDK 8. Para `"hello"`: o `byte[]` ocupa 12 (header) + 4 (length) + 5 (dados) = 21 → **24 bytes**, e o `String` que o referencia ocupa outros 24 — **48 bytes no total** para cinco caracteres.

### Inspecionando o layout de verdade: JOL

Nada acima precisa ser aceito por autoridade. O **JOL (Java Object Layout)** imprime o layout real da JVM em execução:

```java
import org.openjdk.jol.info.ClassLayout;

System.out.println(ClassLayout.parseInstance(new Point(1, 2)).toPrintable());
System.out.println(ClassLayout.parseInstance("hello").toPrintable());
```

Rode duas vezes, com e sem `-XX:+UseCompactObjectHeaders`, e compare. O laboratório da Seção 7 faz exatamente isso — é a maneira de transformar a Tabela 1.2.1-5 em algo que você verificou em vez de algo que leu.

### Compressed OOPs e o limite de 32 GB

Em JVM de 64 bits, referências ocupariam 8 bytes. O HotSpot usa **Compressed OOPs**: com heap abaixo de ~32 GB, referências são armazenadas em 32 bits, com um shift de 3 bits que permite endereçar até 32 GB em unidades de 8 bytes.

```
-Xmx < ~32 GB: Compressed OOPs ativo (default)
  - Referências de 4 bytes em vez de 8
  - Ganho maior em estruturas ricas em ponteiros; modesto em arrays primitivos

-Xmx >= ~32 GB: Compressed OOPs desativado automaticamente
  - Referências voltam a 8 bytes
  - Um heap de 33 GB pode caber MENOS objetos úteis que um de 31 GB
```

> **Armadilha:** cruzar a fronteira dos 32 GB é uma das poucas mudanças de configuração em que **aumentar** um limite piora o resultado. Se o objetivo de subir para 32 GB era reduzir a frequência de GC, avalie `-Xmx=31g` com ZGC antes — o ZGC lida bem com heaps grandes e você mantém as referências comprimidas. O ponto exato da fronteira depende de `ObjectAlignmentInBytes`; confirme com `java -XX:+PrintFlagsFinal -version | grep -i compressedoops`.

### Card table e remembered sets

Numa coleta da young generation, o GC precisa encontrar referências que apontam da old para a young — sem varrer a old inteira. A solução clássica é a **card table**:

```
O heap é dividido em "cards" de 512 bytes.
A card table é um array de bytes, um por card.

Ao gravar uma referência (write barrier):
  card_table[endereco >> 9] = DIRTY        // 2^9 = 512

Na coleta da young:
  varre apenas os cards DIRTY da old generation
  as referências encontradas entram como raízes adicionais
```

> **Insight:** essa é a versão do Serial e do Parallel. O **G1 — coletor default** — usa uma estrutura mais cara: além da card table, mantém **remembered sets por região** e processa os cards sujos através de uma fila, parte em threads concorrentes. O custo do write barrier do G1 é substancialmente maior que o mostrado acima, e é um dos motivos pelos quais o Parallel ainda entrega mais throughput em cargas batch. O mecanismo completo é o assunto do Módulo 2.3.1; aqui basta reter que **escrever uma referência não é uma escrita simples de memória** — tem código do GC embutido.

### Como o JIT usa o Code Cache

```
Compilação de um método:
  1. Interpretador executa o método, contando invocações
  2. Ao cruzar o limiar de C1 (~2.000 invocações) → compila em C1
     com profiling → armazena no segmento "Profiled Code"
  3. Ao cruzar o limiar de C2 (~15.000) → compila em C2
     → armazena no segmento "Non-profiled Code"
  4. O código C1 torna-se not-entrant e é liberado depois pelo sweeper
     (não imediatamente)

Quando o Code Cache enche:
  → o JIT deixa de aceitar novas compilações
  → métodos ainda não compilados passam a rodar interpretados
  → métodos já compilados continuam rápidos
```

O resultado é uma degradação **parcial e progressiva**: código quente antigo continua veloz, código novo fica lento. Isso confunde o diagnóstico, porque o sintoma não é "tudo ficou lento", e sim "algumas rotas ficaram lentas e ninguém mudou nada nelas". Os limiares de tier são os do Módulo 1.1.1, Seção 4.

### Virtual threads e o modelo de stack

Virtual threads (JEP 444, final no JDK 21) não têm stack contígua reservada. Os frames vivem em **stack chunks** no heap Java, que crescem e encolhem conforme a profundidade real da pilha.

```
Platform thread: 1 stack contígua, ~1 MB reservado na criação
Virtual thread:  frames em stack chunks no heap, dimensionados pelo uso

Ao bloquear (I/O, sleep, lock):
  Platform thread: mantém a stack e bloqueia a thread do SO
  Virtual thread:  os frames são COPIADOS para o chunk no heap,
                   e a carrier thread é liberada para outra VT
```

Não existe um custo fixo por virtual thread: uma pilha rasa custa centenas de bytes, uma profunda custa vários KB. A consequência para o mapa de memória é uma **migração de região** — o que era espaço de endereçamento reservado fora do heap passa a ser objeto dentro do heap, e portanto passa a ser trabalho para o GC. O gabarito A3 explora o que isso implica para dimensionamento.

---

## 5. Ferramentas e Instrumentação

### NMT: a visão autoritativa por região

```bash
# Habilitar ao iniciar (a JVM não permite ligar NMT em processo já rodando)
java -XX:NativeMemoryTracking=summary -jar app.jar

jcmd $(pgrep -f MinhaApp) VM.native_memory summary
```

Saída, comentada — o esquema é real, os valores são ilustrativos:

```
Total: reserved=4096MB, committed=968MB

-  Java Heap (reserved=2048MB, committed=512MB)   ← governado por -Xms/-Xmx
-      Class (reserved=1056MB, committed=76MB)    ← Metaspace + class space
                            (classes #8234)          reserved alto é o class
                                                     space de 1 GB (Seção 11)
-     Thread (reserved=135MB, committed=135MB)    ← stacks; 131 threads
                            (thread #131)
-       Code (reserved=247MB, committed=48MB)     ← Code Cache
-         GC (reserved=72MB, committed=72MB)      ← card table, remembered sets
-   Compiler (reserved=6MB, committed=6MB)        ← workspace do JIT
-     Symbol (reserved=22MB, committed=22MB)      ← tabela de símbolos e strings
```

Duas leituras que essa saída torna imediatas e que nenhum dashboard de heap oferece: o `reserved` total (4 GB) é irrelevante para o cgroup, e o `committed` fora do heap (456 MB neste exemplo) é quase igual ao próprio heap committed. **Essa razão é o número que decide o sizing do container.**

> **Específico de versão:** o NMT está disponível desde o JDK 8, com os modos `summary` e `detail`. O overhead é da ordem de alguns por cento em `summary` e mais alto em `detail` — meça no seu workload antes de habilitar `detail` em produção.

### Metaspace, Code Cache e class loaders

```bash
jcmd <PID> VM.metaspace              # uso, capacidade e o class space separado
jcmd <PID> Compiler.codecache        # size / used / max_used / free
jcmd <PID> VM.classloader_stats      # número de class loaders e classes por loader
jcmd <PID> GC.heap_info              # resumo do heap por geração
```

`VM.classloader_stats` é a ferramenta de primeira linha para ClassLoader leak: se a contagem de loaders cresce monotonicamente com o tempo, você encontrou a causa antes de abrir qualquer heap dump.

### Via JFR

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/mem.jfr

jfr print --events jdk.GCHeapSummary /tmp/mem.jfr      # heap ao longo do tempo
jfr print --events jdk.GarbageCollection /tmp/mem.jfr  # coletas e causas
jfr print --events jdk.CodeCacheFull /tmp/mem.jfr      # Code Cache esgotado
jfr print --events jdk.ClassLoad /tmp/mem.jfr          # carregamento de classes
```

`jdk.CodeCacheFull` merece atenção especial: é um evento que aparece **uma vez** e cujo efeito é permanente. Se ele existe na gravação, o diagnóstico de "degradou depois de um tempo" está fechado.

### RSS vs. memória virtual em container

```bash
ps -o pid,rss,vsz,comm -p $(pgrep -f MinhaApp)
# PID    RSS      VSZ    COMMAND
# 1234  524288  4194304  java
#       ↑512MB   ↑4GB — inclui todo o reserved; NÃO é o que o cgroup limita
```

O limite de memória do Kubernetes atua sobre o consumo residente do cgroup. Ultrapassá-lo resulta em `SIGKILL` — sem `OutOfMemoryError`, sem shutdown hook, sem heap dump.

---

## 6. Metodologia Prática

### Configuração de memória para container

```bash
# Container com 2 GB — configuração explícita
java \
  -Xms800m -Xmx800m \                # heap: 40% do limite
  -XX:MaxMetaspaceSize=256m \        # sempre explícito
  -XX:ReservedCodeCacheSize=128m \
  -Xss512k \                         # 512 KB × 128 threads = 64 MB
  -XX:MaxDirectMemorySize=128m \
  -jar app.jar

# Alternativa por percentual — ajusta-se sozinha se o limite mudar
java \
  -XX:InitialRAMPercentage=40.0 \
  -XX:MaxRAMPercentage=40.0 \
  -XX:MaxMetaspaceSize=256m \
  -XX:ReservedCodeCacheSize=128m \
  -jar app.jar
```

**Orçamento correspondente, para o mesmo container de 2 GB:**

```
Heap:           800 MB (40%)
Metaspace:      256 MB (13%)
Code Cache:     128 MB  (6%)
Thread stacks:   64 MB  (3%)   [128 threads × 512 KB]
Direct memory:  128 MB  (6%)
JVM internal:    64 MB  (3%)   [GC metadata, símbolos, workspace do JIT]
Folga / page cache: 560 MB (28%)
──────────────────────────────
Total:        2.000 MB
```

A folga de 28% não é desperdício. Ela absorve o crescimento do RSS durante o warm-up, o page cache do sistema de arquivos e a variação natural do consumo nativo. Um container dimensionado sem folga funciona em teste e morre em produção.

> **Específico de versão:** `-XX:+UseContainerSupport` é **default desde o JDK 10** (JDK-8146115), com backport para 8u191; não é necessário declará-lo. `InitialRAMPercentage` e `MaxRAMPercentage` estão disponíveis desde 8u191. O suporte a **cgroups v2** chegou no JDK 15 — em JDK anteriores rodando sobre um host cgroups v2, a JVM pode não enxergar o limite corretamente.

### Diagnóstico de OOM

```
OutOfMemoryError recebido
│
├── Ler a mensagem COMPLETA — ela identifica a região:
│   ├── "Java heap space"           → heap
│   ├── "GC overhead limit exceeded"→ heap (GC consumindo quase todo o tempo)
│   ├── "Metaspace"                 → Metaspace, quase sempre ClassLoader leak
│   ├── "Direct buffer memory"      → direct memory
│   ├── "Unable to create native thread" → stacks ou limites do SO
│   └── (nenhuma mensagem, processo sumiu) → RSS excedeu o limite do container
│
├── Coletar:
│   ├── jcmd <PID> VM.native_memory summary
│   ├── jcmd <PID> VM.classloader_stats     (se Metaspace)
│   └── jcmd <PID> GC.heap_dump /tmp/heap.hprof   (se heap)
│
├── Verificar TENDÊNCIA, não valor absoluto:
│   ├── heap crescendo entre coletas completas? → leak de objetos
│   ├── contagem de class loaders crescendo?    → ClassLoader leak
│   └── Code Cache saturado?                    → JIT desabilitado
│
└── Só então mexer em flags
```

**Tabela 1.2.1-6 — Matriz de decisão para `OutOfMemoryError`**

| Mensagem | Região | Flag da região | Ação típica |
|---|---|---|---|
| `Java heap space` | Heap | `-Xmx` | Corrigir leak; aumentar heap só depois de descartar leak |
| `GC overhead limit exceeded` | Heap | `-Xmx` | Mesmo diagnóstico — o GC está trabalhando sem liberar |
| `Metaspace` | Metaspace | `-XX:MaxMetaspaceSize` | Investigar ClassLoader leak **antes** de aumentar |
| `Direct buffer memory` | Direct | `-XX:MaxDirectMemorySize` | Ajustar Netty/NIO; migrar para `Arena` se o ciclo de vida for claro |
| `Unable to create native thread` | Stacks / SO | `-Xss`, `ulimit -u` | Reduzir número de threads, ou migrar para virtual threads |
| `Map failed` | Endereçamento | `ulimit -v` | Espaço de endereços virtuais esgotado |
| *(nenhuma — processo morto)* | RSS total | Orçamento completo | Recalcular todas as regiões contra o limite do container |

> **Armadilha:** as duas primeiras linhas apontam para a mesma flag, e é aí que mora o erro mais caro deste módulo. Aumentar `-Xmx` diante de um leak **funciona** — por mais algumas horas. A distinção diagnóstica é a tendência do heap *depois* de uma coleta completa: se o piso sobe a cada ciclo, é leak, e mais heap só compra tempo.

### Baseline de memória

```
Baseline de memória — OrdersService — 2026-07-20 14:30 UTC
──────────────────────────────────────────────────────────
JDK:   OpenJDK 25.0.1+9 (Temurin)
Flags: -Xms800m -Xmx800m -XX:MaxMetaspaceSize=256m
       -XX:ReservedCodeCacheSize=128m -Xss512k

Após 30 min de carga (500 req/s):
  Heap used:        380 MB / 800 MB  (48%)
  Metaspace used:    85 MB / 256 MB  (33%)
  Code Cache used:   62 MB / 128 MB  (48%)
  Threads:          160 × 512 KB     (80 MB reservados)
  RSS total:       ~950 MB

Container limit: 2 GB → folga de ~1 GB
```

Como todo baseline neste curso, é um **template**: os números são o que o seu ambiente deve produzir e registrar, não valores a serem copiados.

---

## 7. Hands-on / Laboratório

### Objetivo

Observar cada região de memória em uma JVM real, e verificar com o JOL — não por autoridade — os dois layouts de header do baseline 25.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      2 núcleos são suficientes
RAM:      mínimo 2 GB disponíveis
Tempo:    ~2 min de execução + 60–90 min de análise
```

Reaproveite o projeto do laboratório 1.1.1, acrescentando o JOL ao `pom.xml`:

```xml
<dependency>
    <groupId>org.openjdk.jol</groupId>
    <artifactId>jol-core</artifactId>
    <version>0.17</version>
</dependency>
```

```bash
cd lab-1.1.1
docker build -t lab-1.2.1 .
docker run --rm --cpus=2 --memory=2g --entrypoint java lab-1.2.1 \
    -XX:NativeMemoryTracking=summary -cp target/benchmarks.jar lab.MemoryDemo
```

O `--memory=2g` importa: sem ele, a JVM enxerga a RAM do host e a ergonomia calcula um heap que não tem relação com o cenário estudado.

### Parte 1 — As regiões de memória

**Listing 1.2.1-1 — `src/main/java/lab/MemoryDemo.java`**

```java
package lab;

import com.sun.management.HotSpotDiagnosticMXBean;

import java.lang.management.*;
import java.nio.ByteBuffer;
import java.util.List;

public class MemoryDemo {

    public static void main(String[] args) {
        MemoryMXBean memBean = ManagementFactory.getMemoryMXBean();
        List<MemoryPoolMXBean> pools = ManagementFactory.getMemoryPoolMXBeans();

        System.out.println("=== REGIÕES DE MEMÓRIA DA JVM ===\n");

        MemoryUsage heap = memBean.getHeapMemoryUsage();
        System.out.println("HEAP:");
        System.out.printf("  Used:      %6d MB%n", heap.getUsed()      >> 20);
        System.out.printf("  Committed: %6d MB%n", heap.getCommitted() >> 20);
        System.out.printf("  Max:       %6d MB%n", heap.getMax()       >> 20);

        MemoryUsage nonHeap = memBean.getNonHeapMemoryUsage();
        System.out.println("\nNON-HEAP (Metaspace + Code Cache + outros):");
        System.out.printf("  Used:      %6d MB%n", nonHeap.getUsed()      >> 20);
        System.out.printf("  Committed: %6d MB%n", nonHeap.getCommitted() >> 20);

        System.out.println("\nPOOLS INDIVIDUAIS:");
        for (MemoryPoolMXBean pool : pools) {
            MemoryUsage u = pool.getUsage();
            if (u != null) {
                System.out.printf("  %-34s used=%5d MB  committed=%5d MB%n",
                    pool.getName(), u.getUsed() >> 20, u.getCommitted() >> 20);
            }
        }

        // Stack size REAL, lido da JVM — não assumido.
        HotSpotDiagnosticMXBean diag = ManagementFactory.getPlatformMXBean(
            HotSpotDiagnosticMXBean.class);
        long stackBytes = Long.parseLong(diag.getVMOption("ThreadStackSize").getValue()) * 1024;
        ThreadMXBean threadBean = ManagementFactory.getThreadMXBean();
        int threads = threadBean.getThreadCount();

        System.out.println("\nTHREADS:");
        System.out.printf("  Ativas:            %d%n", threads);
        System.out.printf("  ThreadStackSize:   %d KB (lido da JVM)%n", stackBytes >> 10);
        System.out.printf("  Stack RESERVADA:   ~%d MB  (committed é bem menor)%n",
            (threads * stackBytes) >> 20);

        System.out.println("\nDIRECT MEMORY — alocando 64 MB:");
        long heapBefore = memBean.getHeapMemoryUsage().getUsed();
        ByteBuffer direct = ByteBuffer.allocateDirect(64 << 20);
        long heapAfter = memBean.getHeapMemoryUsage().getUsed();
        System.out.printf("  Heap antes: %d MB → depois: %d MB%n",
            heapBefore >> 20, heapAfter >> 20);
        System.out.println("  Os 64 MB NÃO aparecem no heap — são memória nativa.");
        System.out.println("  Confirme com: jcmd <PID> VM.native_memory summary");
        direct.put(0, (byte) 1);   // impede que o JIT elimine a alocação
    }
}
```

### Parte 2 — Layout de objetos com JOL

**Listing 1.2.1-2 — `src/main/java/lab/LayoutDemo.java`**

```java
package lab;

import org.openjdk.jol.info.ClassLayout;
import org.openjdk.jol.vm.VM;

public class LayoutDemo {

    static class Point { int x; int y; }          // 8 bytes de campos
    static class Holder { long a; Object ref; }   // 8 + 4 = 12 bytes de campos

    public static void main(String[] args) {
        System.out.println(VM.current().details());

        System.out.println(ClassLayout.parseInstance(new Point()).toPrintable());
        System.out.println(ClassLayout.parseInstance(new Holder()).toPrintable());
        System.out.println(ClassLayout.parseInstance("hello").toPrintable());
        System.out.println(ClassLayout.parseInstance("hello".getBytes()).toPrintable());
    }
}
```

```bash
# Layout default (header clássico de 12 bytes)
java -cp target/benchmarks.jar lab.LayoutDemo

# Layout compacto (JEP 519 — product no 25, desligado por default)
java -XX:+UseCompactObjectHeaders -cp target/benchmarks.jar lab.LayoutDemo
```

**O que procurar na saída.** O JOL imprime o offset de cada campo e o tamanho total da instância. Compare as duas execuções e confronte com a Tabela 1.2.1-5:

- `Point` (8 bytes de campos): deve cair de **24 para 16 bytes** — ganho de 33%.
- `Holder` (12 bytes de campos): deve permanecer em **24 bytes** nas duas execuções — o alinhamento absorve os 4 bytes economizados.
- `"hello"`: o `String` permanece em 24 bytes; o `byte[]` interno permanece em 24. **Ganho zero**, e note que o array é `byte[]`, não `char[]`.

> **Insight:** o resultado mais valioso deste laboratório é o `Holder` — o caso em que a otimização anunciada como "25% menos header" entrega exatamente nada. Isso não desmente a JEP 519; mostra que footprint é governado por alinhamento, e que a única estimativa confiável é a medida no seu próprio conjunto de classes. É o mesmo princípio do Módulo 1.1.1: sem baseline, "melhorou" é opinião.

### Exercícios de extensão

1. Rode `MemoryDemo` com `-XX:NativeMemoryTracking=summary` e compare o `Thread committed` do NMT com a estimativa de stack **reservada** impressa pelo programa. Por que os números são tão diferentes, e qual deles o cgroup enxerga?
2. Aloque 1 milhão de `String` curtas em uma lista. Qual região cresce e em quanto? Confira contra a aritmética de 48 bytes por string da Seção 4.
3. Rode com `-XX:MaxMetaspaceSize=32m` e um loop que gera classes dinamicamente (por exemplo, proxies via `java.lang.reflect.Proxy`). Que mensagem de OOM aparece, e após quantas classes?
4. Configure `-Xmx=32g` (sem alocar de fato) e verifique com `java -XX:+PrintFlagsFinal -version -Xmx32g | grep -i compressedoops` se as referências comprimidas foram desativadas. Repita com `-Xmx=31g`.
5. Acrescente ao `LayoutDemo` uma classe com 16 bytes de campos e preveja o resultado pela Tabela 1.2.1-5 **antes** de rodar.

### Critério de sucesso

- Você identifica, na saída do `VM.native_memory`, qual linha corresponde a cada tipo de `OutOfMemoryError`.
- Você calcula o RSS esperado de um processo dado um conjunto de flags, e explica por que o `VSZ` é maior.
- Você explica, com a saída do JOL na mão, por que os headers compactos ajudam `Point` e não ajudam `Holder`.

---

## 8. Casos Reais

### "O Metaspace comeu o pod"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

*Sistema: microserviço de geração de relatórios, Spring Boot, JDK 17 em produção na época, Kubernetes com limite de 4 GB por pod.*

O pod reiniciava a cada poucas horas, sempre com `OOMKilled` e nenhum `OutOfMemoryError` no log. A equipe aumentou `-Xmx` de 1 GB para 2 GB — o intervalo entre reinícios diminuiu.

**Por que a primeira ação piorou o quadro.** Aumentar o heap não tocou na região que estava crescendo, e ainda tirou 1 GB do orçamento disponível para as demais. É o anti-pattern 1 da Seção 9 em estado puro: a flag certa para a região errada.

**A medição:**

```bash
jcmd 1 VM.native_memory summary

# Java Heap:  committed = 2048 MB   ← -Xmx recém-aumentado
# Class:      committed = 1800 MB   ← crescendo continuamente
# Thread:     committed =  512 MB   ← 1.024 threads × 512 KB
# Code:       committed =  243 MB
#                        ─────────
# Total committed ≈ 4,6 GB → acima do limite de 4 GB → OOMKilled
```

Uma única execução do `VM.native_memory` respondeu o que dias de ajuste de `-Xmx` não responderam: a região que crescia era `Class`, isto é, o Metaspace.

**Confirmação do ClassLoader leak:**

```bash
jcmd 1 VM.classloader_stats | wc -l     # contagem crescendo a cada relatório
jfr print --events jdk.ClassLoad /tmp/rec.jfr | grep -c "definingClassLoader"
```

**Root cause.** O serviço usava uma biblioteca de relatórios que compilava cada template para bytecode em runtime, sob um `ClassLoader` novo por template. Um cache estático de templates mantinha referência a cada loader, e um `ClassLoader` vivo mantém vivas todas as classes que definiu — logo, todo o Metaspace correspondente. Sem `MaxMetaspaceSize`, o crescimento não tinha teto: o limite efetivo era o do container.

**Correção, em três camadas:**

1. Cache de templates com limite e política de evicção — a correção real, que ataca a causa.
2. `-XX:MaxMetaspaceSize=512m` — **não** para limitar memória, mas para converter um `OOMKilled` silencioso em um `OutOfMemoryError: Metaspace` com stack trace e heap dump. Falha diagnosticável em vez de falha muda.
3. Alerta sobre `jvm_memory_used_bytes{area="nonheap"}`, que ninguém monitorava porque o dashboard só tinha heap.

**Lição metodológica.** As três camadas ilustram uma hierarquia que vale para qualquer incidente de memória: corrigir a causa, **tornar a falha diagnosticável**, e instrumentar para a próxima vez. A camada 2 é a que quase sempre falta — e é a diferença entre um incidente que leva horas e um que leva minutos.

---

## 9. Anti-patterns

### Anti-pattern 1 — Tratar `-Xmx` como o botão de memória

```
❌ OOM: Metaspace              → aumentar -Xmx → nenhum efeito
❌ OOM: Direct buffer memory   → aumentar -Xmx → nenhum efeito
❌ OOM: Unable to create thread→ aumentar -Xmx → PIORA (menos espaço para stacks)
```

O último caso merece destaque: aumentar o heap **reduz** a memória disponível para as demais regiões. Em container, mexer em `-Xmx` sem refazer o orçamento inteiro é mudar duas variáveis de uma vez.

### Anti-pattern 2 — `-Xmx` igual ao limite do container

```
Limite: 2 GB.  -Xmx = 2 GB.

RSS real = 2 GB (heap) + 256 MB (Metaspace) + 128 MB (Code Cache)
         + 64 MB (stacks) + 64 MB (JVM interna) ≈ 2,5 GB → OOMKilled

Correto: orçar TODAS as regiões e deixar folga (Seção 6).
```

### Anti-pattern 3 — Produção sem `MaxMetaspaceSize`

Sem limite, o Metaspace cresce até o container morrer — e morre sem mensagem Java. Com limite, você recebe `OutOfMemoryError: Metaspace`, stack trace e heap dump. **O objetivo da flag é diagnóstico, não contenção.**

### Anti-pattern 4 — Cruzar a fronteira dos 32 GB sem saber

```
-Xmx = 33 GB desativa Compressed OOPs. Cada referência dobra de 4 para 8 bytes.

Numa aplicação rica em ponteiros, o heap de 33 GB pode armazenar MENOS
objetos úteis que o de 31 GB. Aumentar o limite piorou o resultado.

Antes de cruzar: avalie -Xmx=31g com ZGC.
```

### Anti-pattern 5 — Stacks grandes multiplicadas por muitas threads

```
-Xss=8m (usado para acomodar recursão profunda) × 500 threads
  = 4 GB de espaço de endereçamento só em stacks

Para servidores web, 256–512 KB costuma bastar.
Recursão profunda: refatore para iterativo — aumentar -Xss trata o sintoma.
```

### Anti-pattern 6 — Estimar footprint em vez de medir

Assumir "o header tem 12 bytes" ou "headers compactos economizam 25%" produz orçamentos errados nas duas direções, como a Tabela 1.2.1-5 mostra. O layout real depende do JDK, das flags e do alinhamento dos seus campos. O JOL leva dois minutos e responde de forma definitiva — para as suas classes, na sua JVM.

---

## 10. Checklist Operacional

### Antes do deploy

- [ ] Orçamento completo somado: heap + Metaspace + Code Cache + stacks + direct + interna ≤ 75% do limite do container
- [ ] `-Xms = -Xmx` (heap fixo, sem expansão em runtime)
- [ ] `-XX:MaxMetaspaceSize` explícito — pelo diagnóstico, não pela contenção
- [ ] `-XX:ReservedCodeCacheSize` conferido (240 MB default costuma bastar)
- [ ] `-Xss` × número esperado de threads dentro do orçamento
- [ ] `-XX:MaxDirectMemorySize` definido se a aplicação usa NIO, Netty ou FFM
- [ ] Container executado com limite de memória explícito, para que a ergonomia da JVM enxergue o valor correto

### Em Kubernetes

- [ ] `-Xmx` ou `MaxRAMPercentage` deixando espaço para todas as regiões non-heap
- [ ] cgroups v2 suportado pelo JDK em uso (JDK 15+)
- [ ] Alerta sobre `jvm_memory_used_bytes{area="nonheap"}`, não só heap
- [ ] Reinícios de pod correlacionados com `OOMKilled` vs. `OutOfMemoryError` — são diagnósticos diferentes

### Diagnóstico de OOM

- [ ] Mensagem completa lida (identifica a região)
- [ ] `VM.native_memory summary` coletado — NMT precisa ter sido habilitado no start
- [ ] `-XX:+HeapDumpOnOutOfMemoryError` configurado preventivamente
- [ ] Tendência avaliada, não valor instantâneo: o piso sobe após coleta completa?
- [ ] Para Metaspace: contagem de class loaders ao longo do tempo

### Performance de JIT

- [ ] Code Cache abaixo de 80% de `ReservedCodeCacheSize`
- [ ] Ausência de `jdk.CodeCacheFull` no JFR e de `CodeCache is full` no log
- [ ] Warm-up concluído antes de qualquer medição de performance

---

## 11. Deep Dive

### Humongous objects no G1

O G1 divide o heap em regiões de tamanho uniforme, calculado no startup entre 1 MB e 32 MB para totalizar cerca de 2.048 regiões. Objetos maiores que **metade de uma região** são **humongous** e recebem tratamento especial: alocação em regiões contíguas dedicadas, fora do TLAB.

```java
// Com regiões de 4 MB:
byte[] buffer = new byte[2 * 1024 * 1024];   // 2 MB > 50% de 4 MB → humongous
```

O problema é a **contiguidade**. Um array de 10 MB precisa de três regiões adjacentes livres; quando a fragmentação impede isso, o G1 recorre a coletas mais agressivas para compactar, ultrapassando a meta de `MaxGCPauseMillis`. O sintoma é característico: pausas que violam a meta sem que a taxa de alocação total tenha mudado.

**Mitigações, em ordem de preferência:** reutilizar buffers via pool, em vez de alocar e descartar; aumentar `-XX:G1HeapRegionSize` para elevar o limiar; ou migrar para ZGC, que classifica páginas em small/medium/large e não sofre do problema de contiguidade da mesma forma.

### Compressed class space

O Metaspace se divide em duas partes com regras distintas:

```
Metaspace = Compressed Class Space + Non-class Metaspace

Class space:     estruturas Klass — limitado a 1 GB por default
                 (-XX:CompressedClassSpaceSize), porque os ponteiros
                 de classe são comprimidos em 32 bits
Non-class space: bytecode, constant pool, anotações — sem esse teto
```

```bash
jcmd <PID> VM.metaspace | grep -i "class space"
```

Aplicações que geram muitos proxies podem esgotar o **class space** enquanto o Metaspace total ainda parece confortável. O `OutOfMemoryError` resultante menciona `Compressed class space`, e aumentar `MaxMetaspaceSize` não resolve — a flag correta é `CompressedClassSpaceSize`.

### Memory-mapped files e RSS

```java
MappedByteBuffer buf = channel.map(READ_ONLY, 0, 2_000_000_000L);
// RSS logo após o map: ~0 — nenhuma página foi lida ainda
// Conforme as páginas são tocadas: RSS cresce até 2 GB
// Não conta em -Xmx. Conta integralmente no cgroup.
```

Essa é uma das fontes de crescimento de RSS mais difíceis de diagnosticar, porque o heap permanece impecável enquanto o pod morre. Aplicações que usam mmap para cache — Lucene, Kafka — precisam orçar essa memória explicitamente. Páginas de arquivo mapeado são recuperáveis sob pressão, o que ajuda, mas não impede o OOM killer em cgroup apertado.

### ZGC: colored pointers, load barriers e store barriers

O ZGC codifica estado de GC em bits não usados dos próprios ponteiros — os **colored pointers**. Isso permite que a maior parte do trabalho aconteça concorrentemente com a aplicação, ao custo de barreiras nos acessos:

- **Load barrier:** em toda leitura de referência, verifica a cor do ponteiro; se estiver obsoleto, atualiza-o para o novo endereço do objeto realocado e o marca como vivo. É o que torna a realocação concorrente segura.
- **Store barrier:** acrescentado pelo **ZGC generacional**, mantém o remembered set de ponteiros da old para a young — a informação sem a qual não é possível coletar a young sozinha.

As barreiras são organizadas em caminhos de custo crescente: um fast path inline, um medium path compilado pelo JIT e um slow path em C++, de modo que o caso comum não sai do código gerado.

> **Específico de versão (JDK 25):** o ZGC é **generacional por definição** no baseline. O modo não-generacional foi **removido no JDK 24** (JEP 490), após ter sido o default desde o 23 (JEP 474). Descrições de ZGC com apenas load barriers, ou com um mapa de bits de quatro cores e multi-mapping, descrevem o coletor **anterior** ao JDK 21 e não se aplicam aqui.

E uma correção que importa para expectativas: o ZGC **não elimina** as pausas stop-the-world — ele as torna curtas e, sobretudo, **independentes do tamanho do heap**. Há pausas breves no início e fim de marcação e no início da realocação. O que desaparece é a proporcionalidade entre pausa e heap, não a pausa.

### Startup: por que o RSS cresce depois do start

```
t=0:      a JVM RESERVA endereços (reserved ≈ -Xmx, RSS ainda baixo)
t≈dezenas de ms:  classes do bootstrap carregadas → Metaspace começa a crescer
t≈centenas de ms: classes da aplicação → Metaspace e heap crescem
t≈segundos:       JIT compila os caminhos quentes → Code Cache cresce
t≈minutos:        RSS estabiliza
```

A implicação operacional é direta: um `readinessProbe` que passa aos 3 segundos libera tráfego para um processo cujo RSS ainda vai crescer por minutos, e cujo código ainda está sendo compilado. Dimensionar o limite de memória pelo RSS observado no primeiro minuto subestima o valor de regime.

---

## 12. Exercícios

### Básico

**B1 — OOMKilled sem OutOfMemoryError**

Um container com `memory limit: 2Gi` reinicia com `OOMKilled`. A JVM tem `-Xmx=2g`. O log Java não mostra nenhum `OutOfMemoryError`. Explique por que não há mensagem Java e forneça uma configuração correta.

**B2 — Região, flag e causa**

Para cada `OutOfMemoryError`, identifique (a) a região, (b) a flag que a controla, (c) a causa mais provável: `Metaspace`; `Direct buffer memory`; `Unable to create new native thread`.

**B3 — Orçamento de memória**

Uma aplicação tem `-Xmx=512m`, `-XX:MaxMetaspaceSize=256m`, `-XX:ReservedCodeCacheSize=128m` e 200 threads com `-Xss=512k`. Estime o RSS máximo. Cabe em `1Gi`? E em `1.5Gi`? Justifique a folga que você deixaria.

---

### Intermediário

**I1 — Compressed OOPs**

Um arquiteto propõe subir o heap de 28 GB para 33 GB para reduzir a frequência de GC. Que efeito colateral isso tem? Estime o impacto em uma aplicação com 100 milhões de objetos, cada um com 5 referências. Que alternativa você proporia?

**I2 — ClassLoader leak**

O Metaspace de um servidor cresce 50 MB por hora com tráfego constante; após 8 horas, `OutOfMemoryError: Metaspace`. Descreva (a) o mecanismo do leak, (b) como confirmá-lo com `jcmd` e JFR, (c) por que configurar `MaxMetaspaceSize` **menor** ajuda o diagnóstico.

**I3 — Alocação e Little's Law**

Um serviço processa 10.000 req/s, cada requisição criando ~500 objetos de 64 bytes. Calcule (a) a taxa de alocação em MB/s; (b) usando `N_gc = λ_alloc × R_gc` (Módulo 1.1.3, Seção 11), com objetos vivendo 10 ms em média, o live set; (c) o tamanho de young generation necessário para que o Eden não esgote mais de uma vez por segundo.

---

### Avançado

**A1 — Humongous allocation**

Um serviço de processamento de imagens tem pausas de 200 ms a cada 30 segundos, apesar de `-XX:MaxGCPauseMillis=50` no G1. O flame graph não mostra hot path óbvio. Descreva (a) como confirmar a hipótese de humongous allocations com JFR e unified logging, (b) o mecanismo pelo qual elas produzem pausas acima da meta, (c) duas correções que não envolvem trocar de coletor.

**A2 — Code Cache saturado**

Um serviço tem performance normal nos primeiros minutos após restart, depois degrada ~40% e estabiliza nesse patamar. Como confirmar que é Code Cache? Que evidência é conclusiva? Quais opções de correção, em ordem de preferência — e por que essa ordem?

**A3 — Memória com virtual threads**

Um serviço migra de 500 platform threads (`-Xss=512k`) para virtual threads. Responda: (a) o consumo de stack muda de quantidade ou de **lugar**? (b) o que a seção `Thread` do `VM.native_memory` vai mostrar? (c) que região passa a absorver esse custo, e que consequência isso tem para o GC? (d) qual recurso se torna o novo gargalo de dimensionamento?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** `-Xmx=2g` reserva todo o limite do container para o heap. Metaspace (~150–250 MB), Code Cache (~100–240 MB), stacks e memória interna da JVM somam algumas centenas de MB **acima** disso, e o RSS ultrapassa 2 GiB. Não há mensagem Java porque a JVM nunca chega a detectar falta de memória: quem mata o processo é o **kernel**, via `SIGKILL` do cgroup, ao ver o RSS acima do limite. Um `SIGKILL` não pode ser tratado — sem shutdown hook, sem heap dump, sem log. Configuração correta: orçar todas as regiões, por exemplo `-Xmx=800m -XX:MaxMetaspaceSize=256m -XX:ReservedCodeCacheSize=128m -Xss512k`, deixando ~25% de folga.

**B2:** (a) **Metaspace** → `-XX:MaxMetaspaceSize` → ClassLoader leak, ou geração dinâmica de classes sem limite. (b) **Direct memory** → `-XX:MaxDirectMemorySize` → `ByteBuffer` diretos não liberados; como o `Cleaner` só roda quando o objeto Java é coletado, um heap folgado (pouco GC) piora o quadro. Migrar para `Arena` da FFM dá liberação determinística. (c) **Stacks / limites do SO** → `-Xss` e `ulimit -u` → threads demais; a memória pode estar disponível e ainda assim o `ulimit` de processos do SO ser o limite atingido — verifique os dois.

**B3:** Heap 512 + Metaspace 256 + Code Cache 128 + stacks (200 × 512 KB = 100) + interna ~50 = **~1.046 MB** no pior caso. Em `1Gi` (1.024 MB): **não cabe** — ultrapassa por ~22 MB, e sem nenhuma folga. Em `1.5Gi` (1.536 MB): cabe, com ~490 MB de folga (32%). Eu escolheria `1.5Gi`: a folga absorve o crescimento de RSS durante o warm-up, page cache e a variação do consumo nativo. Note que os 100 MB de stacks são **reservados** — o committed real será bem menor —, mas orçar pelo reservado é a escolha conservadora correta para o limite do container.

**I1:** Acima de ~32 GB o HotSpot desativa Compressed OOPs e as referências passam de 4 para 8 bytes. Impacto: 100.000.000 × 5 × 4 bytes adicionais = **2 GB** de overhead puro. O heap de 33 GB carrega ~2 GB a mais de ponteiros que o de 28 GB carregaria — parte substancial do aumento de 5 GB é consumida pelo próprio custo de desligar a compressão, e a densidade de objetos por GB piora. Alternativas: `-Xmx=31g` mantendo a compressão, preferencialmente com ZGC (que lida bem com heaps grandes e cujas pausas independem do tamanho do heap); ou, se 33 GB forem realmente necessários, aceitar o custo conscientemente e medir. Confirme a fronteira exata no seu ambiente com `-XX:+PrintFlagsFinal`, já que ela depende de `ObjectAlignmentInBytes`.

**I2:** (a) Um `ClassLoader` mantém referência forte a todas as classes que definiu, e cada classe referencia seu loader. O Metaspace de um loader só é liberado quando o **loader inteiro** se torna inalcançável. Basta uma referência viva — um cache estático, um `ThreadLocal` não limpo, um listener registrado — para reter todas as classes daquele loader indefinidamente. (b) `jcmd <PID> VM.classloader_stats` em intervalos, procurando **crescimento monotônico** na contagem de loaders; e `jfr print --events jdk.ClassLoad` para identificar quais loaders estão definindo classes e a que taxa. Complementar: heap dump no Eclipse MAT, buscando o caminho de GC roots até um loader que deveria estar morto. (c) Porque troca uma falha **muda** por uma falha **diagnosticável**. Sem a flag, o crescimento vai até o container morrer por `OOMKilled` — sem stack trace, sem heap dump, sem indicação de região. Com `MaxMetaspaceSize` ajustado abaixo do orçamento disponível, você recebe `OutOfMemoryError: Metaspace`, com `-XX:+HeapDumpOnOutOfMemoryError` produzindo o dump exatamente no momento útil. O objetivo não é limitar memória — é fazer o sistema falhar onde você consegue enxergar.

**I3:** (a) 10.000 × 500 × 64 B = 320.000.000 B/s = **320 MB/s**. (b) `N_gc = 320 MB/s × 0,010 s = 3,2 MB` de live set — minúsculo, o que confirma que a hipótese geracional vale plenamente aqui: quase tudo morre no Eden. (c) Para que o Eden não esgote mais de uma vez por segundo, ele precisa comportar a alocação de um segundo inteiro: **≥ 320 MB**. Na prática dimensione a young para 2–3× isso (640–960 MB) para absorver picos de carga. O contraste entre (b) e (c) é o ponto do exercício: o **live set** é ínfimo (3,2 MB), mas a **vazão** exige centenas de MB de Eden. Dimensionar a young pelo live set — erro comum — produziria coletas dezenas de vezes por segundo.

**A1:** (a) `-Xlog:gc+heap=debug` e `-Xlog:gc+humongous=debug` mostram alocações humongous e regiões envolvidas; no JFR, correlacione `jdk.GarbageCollection` (pausas acima da meta) com `jdk.G1HeapRegionTypeChange` (regiões mudando para humongous) e `jdk.ObjectAllocationSample` (quais sítios alocam arrays grandes). O padrão a procurar: pausas longas coincidindo com transições de região, sem aumento da taxa de alocação total. (b) Objetos humongous exigem **regiões contíguas livres**. Com o heap fragmentado, o G1 não encontra a sequência necessária e recorre a coletas mais agressivas — no limite, um full GC — para compactar e abrir espaço contíguo. Essa coleta não respeita `MaxGCPauseMillis`, que é uma meta para o ciclo normal de evacuação, não uma garantia. (c) Correção 1: **pool de buffers reutilizados**, eliminando a alocação repetida de arrays grandes — ataca a causa. Correção 2: `-XX:G1HeapRegionSize=16m`, que eleva o limiar de humongous para 8 MB e retira as alocações da categoria. A ordem importa: a primeira reduz a pressão, a segunda apenas reclassifica o problema.

**A2:** *Confirmação:* o evento JFR **`jdk.CodeCacheFull` é conclusivo** — ele é emitido uma única vez, e sua simples presença fecha o diagnóstico. Corroborar com `jcmd <PID> Compiler.codecache` (`used` próximo de `size`, e `max_used` no teto) e com `-Xlog:codecache*`, procurando `CodeCache is full. Compiler has been disabled.`. O padrão temporal também é característico: degradação que aparece **depois** do warm-up, estabiliza em um patamar e **não se recupera sem restart** — porque o JIT não volta a ser habilitado sozinho depois de desligado por esgotamento. *Opções, em ordem:* (1) Verificar se `-XX:+UseCodeCacheFlushing` está ativo (é default `true`) — se foi desligado, religar é a correção mais barata. (2) Aumentar `-XX:ReservedCodeCacheSize` (por exemplo para 512m): simples, de baixo risco, e o custo é apenas espaço de endereçamento reservado. (3) Investigar **por que** o cache enche — geração excessiva de classes, inlining agressivo demais, ou um framework produzindo muitos proxies. Esta ordem vai do mais barato e reversível ao mais caro: os dois primeiros passos são de configuração e podem ser aplicados no mesmo dia; o terceiro é investigação que só se justifica se os anteriores não bastarem, ou se o cache voltar a encher.

**A3:** (a) O consumo **muda de lugar, não apenas de quantidade**. Platform threads reservam ~1 MB de espaço de endereçamento **fora do heap**, na criação. Virtual threads guardam frames em stack chunks **dentro do heap Java**, dimensionados pela profundidade real da pilha. Não existe custo fixo por VT: pilha rasa custa centenas de bytes, pilha profunda custa vários KB. (b) A seção `Thread` do NMT vai mostrar **muito menos** memória, porque passa a contar apenas as carrier threads — tipicamente `availableProcessors()` delas. Os 250 MB de stacks anteriores simplesmente desaparecem daquela linha. (c) O heap absorve o custo, e a consequência é que **a memória de stack passa a ser trabalho para o GC**: os stack chunks são objetos, sofrem coleta e promoção, e um workload com muitas VTs de pilha profunda aumenta tanto o live set quanto a taxa de alocação. Trocar 250 MB de stack nativa por heap não é neutro — é converter memória que o GC ignorava em memória que ele precisa rastrear, e o heap deve ser reavaliado, não apenas reduzido. (d) O novo gargalo é o **recurso downstream**, tipicamente o pool de conexões de banco: pela Lei de Little (`N_db = λ × R_db`, Módulo 1.1.3), seu dimensionamento **não depende** de como as threads são implementadas — mas o thread pool deixou de funcionar como limitador acidental da carga que chega até ele, então ficou mais fácil saturá-lo.

</details>

---

## 13. Resumo Executivo

- **A memória de um processo JVM tem seis regiões independentes:** heap, Metaspace, Code Cache, thread stacks, direct/native memory e memória interna da JVM. Cada uma com suas flags, seus limites e seu tipo de `OutOfMemoryError`. Apenas a primeira é gerenciada pelo GC.
- **`-Xmx` igual ao limite do container é o erro mais caro em Kubernetes:** as regiões non-heap somam centenas de MB acima do heap, o RSS ultrapassa o limite e o **kernel** mata o processo. Sem `OutOfMemoryError`, sem shutdown hook, sem heap dump — porque a JVM nunca soube que estava morrendo.
- **Reserved, committed e used são três números diferentes:** o cgroup enxerga o residente, o `ps` mostra o reservado, o dashboard mostra o usado. Metade dos diagnósticos errados de memória nasce de comparar o número errado com o limite errado.
- **`MaxMetaspaceSize` é uma flag de diagnóstico, não de contenção:** sem ela, um ClassLoader leak mata o container em silêncio; com ela, você recebe um `OutOfMemoryError` nomeado, com stack trace e heap dump.
- **Existem dois layouts de header no baseline 25:** o clássico de 12 bytes (default) e o compacto de 8 bytes da **JEP 519** (product no 25, mas **desligado por default**). O ganho não é uniforme — o alinhamento de 8 bytes faz metade das classes economizarem 8 bytes e a outra metade, nada. Meça com JOL; não estime.
- **`String.value` é `byte[]` desde o JDK 9** (Compact Strings, JEP 254), e o mark word não tem estado *biased* desde o JDK 18 (JDK-8256425). Diagramas de layout de objeto que circulam por aí frequentemente descrevem o JDK 8.
- **Alocar em TLAB custa poucos nanossegundos; o custo é o GC posterior.** Refill de TLAB é sub-microssegundo — os picos de milissegundos vêm da coleta que o caminho lento dispara, não do refill. "Não crie objetos" quase nunca é a resposta; gerenciar taxa de alocação e tempo de vida, quase sempre.
- **Compressed OOPs reduz cada referência de 8 para 4 bytes abaixo de ~32 GB:** cruzar essa fronteira é uma das poucas mudanças em que aumentar um limite piora o resultado. Avalie 31 GB com ZGC antes de ir para 33 GB.
- **Code Cache cheio desabilita o JIT em silêncio e sem retorno:** nenhuma exceção, nenhum health check falhando — apenas código novo rodando interpretado, para sempre, até o restart. O evento `jdk.CodeCacheFull` no JFR é a evidência conclusiva.
- **Virtual threads movem a memória de stack para dentro do heap:** o que era endereçamento reservado que o GC ignorava vira objeto que o GC precisa rastrear. A redução é real, mas o heap precisa ser reavaliado, não apenas reduzido.
- **Este mapa é o palco de todo o resto do curso:** GC (1.3.x), JIT (1.4.x) e threading (1.5.x) operam sobre essas regiões. Sem o mapa, cada um deles vira magia.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.2.2

Este módulo mapeou **onde** cada tipo de informação vive. O **Módulo 1.2.2 — Class Loading: Delegação Hierárquica e Bootstrap/Platform/App ClassLoaders** explica **como** o Metaspace é populado — e, portanto, por que ele cresce, quando encolhe e como os leaks da Seção 8 acontecem mecanicamente.

### O que você aprenderá

- A hierarquia Bootstrap → Platform → Application → custom, e o modelo de delegação pai-primeiro.
- Por que class loaders customizados criam isolamento de tipos — e por que a mesma classe carregada por dois loaders são tipos **diferentes** para a JVM.
- O mecanismo exato do ClassLoader leak: quais referências mantêm um loader vivo, e por que uma única delas basta.
- Diagnóstico com `jdk.ClassLoad`, `jdk.ClassLoaderStatistics` e `jcmd VM.classloader_stats`.
- Como frameworks de hot reload gerenciam loaders para evitar o problema — e onde ainda falham.

### Evolução de conhecimento

No 1.2.1 você aprendeu **o que** cada região armazena e **como** dimensioná-la. No 1.2.2 você aprenderá o mecanismo dinâmico que popula a região mais traiçoeira delas — a que cresce sem alarme e mata o processo sem mensagem.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| JEP 122 — "Remove the Permanent Generation" | JEP | A decisão de criar o Metaspace: o problema do PermGen e o que se ganhou e perdeu na troca. |
| JEP 519 — "Compact Object Headers" | JEP | O layout de 8 bytes do baseline 25, a motivação e os resultados medidos pelos autores. Leia a seção "Motivation" antes de decidir habilitar. |
| JEP 450 — "Compact Object Headers (Experimental)" | JEP | O estágio experimental no JDK 24, com o detalhamento técnico de como os campos foram comprimidos. |
| Aleksey Shipilëv — "JVM Anatomy Quarks: Compressed References" e "Object Header" | Blog | Como as referências comprimidas funcionam, a fronteira dos 32 GB e o impacto real no layout — com metodologia reproduzível. |
| JOL (Java Object Layout) — repositório e samples do OpenJDK | Código | A ferramenta da Seção 7. Os samples cobrem alinhamento, field packing e headers. |
| Monica Beckwith — *JVM Performance Engineering* (2024) | Livro | G1 e coletores modernos por quem trabalhou neles; capítulos sobre regiões, humongous objects e ergonomia. |
| OpenJDK — documentação de Native Memory Tracking | Docs | Referência para interpretar cada categoria da saída do `VM.native_memory`. |
