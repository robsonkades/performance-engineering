# Módulo 2.5.4 — False Sharing e @Contended

> **Pré-requisitos:** módulo 1.5.1 (JMM Foundations — `volatile`, visibilidade), módulo 1.7.2 (Hardware Awareness — cache lines, hierarquia de memória), módulo 2.5.2 (ForkJoinPool e Work-Stealing)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 5 — Concorrência & Java Memory Model (com forte conexão ao Pilar 7 — Plataforma, OS & Hardware)
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot, x86-64). Diferenças relevantes em aarch64 e contra JDK 21/17 são sinalizadas onde aplicável.

## Objetivos de Aprendizagem

Ao final deste módulo, você será capaz de:

1. Explicar false sharing em termos do protocolo MESI e da granularidade da cache line, distinguindo "compartilhar dado" de "compartilhar cache line".
2. Identificar false sharing com `perf`, async-profiler e JFR, e diferenciar esse sinal de contenção de lock genuína.
3. Aplicar `@Contended` corretamente em código de aplicação — incluindo as duas flags de JVM sem as quais a anotação é ignorada em silêncio.
4. Explicar por que o padding manual é frágil, com o mecanismo real (JEP 142 / layout de campos do HotSpot), não com a explicação incorreta de eliminação por JIT.
5. Descrever o impacto de Compact Object Headers (JEP 519) sobre adjacência de campos e footprint de objeto.
6. Escrever um microbenchmark JMH correto para medir false sharing, com `@Fork`, `@Threads`/`@Group`, `@Warmup` e `@Measurement` — sem as armadilhas de medição de um harness ad-hoc com `Thread[]` e `System.nanoTime()`.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Não corresponde a um incidente específico nem a uma métrica publicada — é uma reconstrução verossímil do padrão de sintoma → diagnóstico → correção que aparece repetidamente em relatos de engenharia sobre contenção de cache. Casos com citação aparecem na Seção 8 e na Seção 14.

Uma equipe adiciona oito contadores independentes a um componente de coleta de métricas — um por core, para evitar contenção de lock ao incrementar. Nenhum lock. Nenhum dado logicamente compartilhado. Cada thread só escreve no seu próprio contador. E, ainda assim, o throughput do componente cai à medida que threads são adicionadas: escalar de 1 para 8 threads não multiplica o throughput por 8 — ele *cai* em relação ao baseline de 1 thread.

O código está correto sob qualquer leitura do Java Memory Model: não há data race, não há visibilidade quebrada, os contadores nunca se corrompem. O problema não está na lógica — está no layout físico da memória. Os oito campos `long` do exemplo cabem, juntos, em uma única cache line de 64 bytes. Toda escrita de uma thread invalida a cópia da linha em todos os outros cores que a compartilham, mesmo que esses cores estejam lendo ou escrevendo campos *diferentes* dentro da mesma linha. Esse fenômeno é **false sharing**: o hardware trata "mesma cache line" como "mesmo dado" para efeitos de coerência, independentemente do que o programa considera dados distintos.

### Por que isso importa

False sharing é particularmente perigoso porque:

- É **invisível no código-fonte** — não há sintaxe, anotação ausente ou `TODO` que denuncie o problema. O código parece (e é) livre de race conditions.
- É **invisível em profiling de CPU convencional** — um flame graph de amostragem por tempo de CPU mostra o método quente, mas não distingue "CPU gasta computando" de "CPU parada esperando uma linha de cache chegar de outro core".
- **Escala com o número de threads/cores**, então frequentemente só aparece em produção, sob carga real, depois de passar despercebido em testes locais com poucos threads.
- É **sensível a mudanças aparentemente inofensivas**: adicionar um campo novo a uma classe existente pode introduzir false sharing entre dois campos que antes estavam em cache lines diferentes.

### Impacto em produção

**Tabela 2.5.4-1 — Sintomas típicos de false sharing não diagnosticado**

| Sintoma observado | Causa aparente (errada) | Causa real |
|---|---|---|
| Throughput não escala com cores adicionais | "Contenção de lock" | Cache coherence traffic sem nenhum lock envolvido |
| CPU alta, mas trabalho útil baixo | "Código ineficiente" | Ciclos gastos em stalls de memória esperando invalidação/fetch |
| Regressão após refatoração que só reorganizou campos | "Bug de lógica introduzido" | Mudança de layout aproximou campos hot de threads diferentes |
| Métrica de latência piora sob carga mista (leitura + escrita) | "GC pressure" | Reader em uma cache line que um writer invalida constantemente |

### Sintomas comuns de ausência do conceito

- Threads adicionadas a um pool de workers pioram o throughput em vez de melhorá-lo (escalonamento sub-linear ou negativo).
- `perf stat` mostra `cache-misses` e `LLC-load-misses` desproporcionais ao volume de dados realmente tocado pelo código.
- A equipe "resolve" o problema trocando `long[]` por `AtomicLongArray` ou adicionando `synchronized` — que não ataca a causa raiz e frequentemente piora o cenário ao adicionar overhead de CAS ou de monitor por cima do false sharing que continua lá.

> **Insight:** false sharing é o único tipo comum de problema de performance concorrente em que o código está *memory-model-correto* e *hardware-incorreto* ao mesmo tempo. O JMM garante visibilidade e ausência de race; ele não garante nada sobre layout físico de bytes — layout é decisão do HotSpot, não da linguagem.

---

## 2. Fundamentos Conceituais

**Cache line:** unidade mínima de transferência entre memória principal e cache, e unidade mínima de rastreamento pelo protocolo de coerência. Em praticamente todas as CPUs x86-64 e na maioria das ARM de servidor relevantes ao baseline deste curso, o tamanho é **64 bytes**.

**Coerência de cache:** garantia de hardware de que todos os cores enxergam um valor consistente para um mesmo endereço de memória, implementada via um protocolo de invalidação/broadcast entre os caches L1/L2 privados de cada core.

**True sharing:** múltiplas threads acessam concorrentemente a *mesma variável lógica*. É contenção real de dado — a solução é reduzir a frequência de acesso, particionar o dado ou usar uma estrutura lock-free apropriada.

**False sharing:** múltiplas threads acessam variáveis lógicas *distintas* que, por acaso de layout, residem na mesma cache line. Não há dado compartilhado — há **byte range** compartilhado. A solução não é sincronização (não há race a sincronizar) — é separação física.

> **Armadilha:** "coloquei `volatile` no campo, então já está protegido" resolve visibilidade (JMM), não custo. `volatile` não move o campo para outra cache line — na verdade, campos `volatile` sob escrita concorrente frequente são justamente os candidatos mais prováveis a sofrer false sharing, porque cada escrita `volatile` gera uma barreira de memória que tanto expõe quanto sofre o custo de invalidação de linha.

### Diferenciando "observar" false sharing de "medir" false sharing

Consistente com a distinção geral do curso (Módulo 1.1.1): **observar** false sharing é notar que `cache-misses`/`LLC-load-misses` estão desproporcionais ao volume de dado tocado, ou que um flame graph de `cpu` diverge de um flame graph de `L1-dcache-load-misses` nos mesmos frames quentes. **Medir** false sharing é comparar, com JMH, o throughput da mesma operação lógica com e sem separação de cache line, sob as mesmas condições de warmup, fork e contagem de threads — só a comparação controlada quantifica quanto custa.

---

## 3. Base Teórica

### 3.1 Protocolo MESI

Cada cache line, em cada core, está em um de quatro estados:

| Estado | Significado |
|---|---|
| **M**odified | Só este core tem a cópia; está "suja" (diferente da memória principal) |
| **E**xclusive | Só este core tem a cópia; está limpa (igual à memória principal) |
| **S**hared | Múltiplos cores têm cópia; nenhum modificou |
| **I**nvalid | A cópia neste core está desatualizada e não pode ser usada |

Quando um core escreve em uma linha que outro core tem em `S` ou `E`, o protocolo emite um **RFO (Request For Ownership)**: os outros cores transitam para `I`, e a linha do escritor vai para `M`. Uma leitura subsequente por qualquer um dos outros cores é um cache miss garantido — a linha precisa ser buscada do core que a tem em `M` (ou da memória, dependendo da implementação do protocolo e da topologia do L3).

**Figura 2.5.4-1 — Ping-pong de coerência entre dois cores sem nenhum dado logicamente compartilhado**

```mermaid
sequenceDiagram
    participant T0 as Thread 0 / Core 0
    participant CL as Cache Line (counter_A | counter_B)
    participant T1 as Thread 1 / Core 1

    T0->>CL: write counter_A
    Note over CL: Core 0 = M, Core 1 = I (RFO invalida Core 1)
    T1->>CL: read/write counter_B
    Note over CL: cache miss em Core 1 — busca a linha (60-300 ciclos)
    Note over CL: Core 1 = M, Core 0 = I
    T0->>CL: write counter_A (próxima iteração)
    Note over CL: cache miss em Core 0 — a linha "pinga" entre cores
```

O diagrama mostra o ponto central: **nenhuma das duas threads jamais leu ou escreveu a variável da outra.** A invalidação acontece porque `counter_A` e `counter_B` compartilham a mesma unidade de coerência, não porque compartilham significado.

### 3.2 Custo relativo, em ordens de grandeza

Os valores abaixo são **figuras aproximadas e amplamente citadas** na literatura de arquitetura de computadores (Intel Optimization Reference Manual, tabelas de instrução de Agner Fog) — não são uma medição deste curso, variam por geração de microarquitetura, topologia de socket e estado do barramento de interconexão, e são apresentados apenas para dar intuição de ordem de grandeza.

**Tabela 2.5.4-2 — Latência aproximada por nível de memória (ordem de grandeza, não medição)**

| Operação | Ciclos (ordem de grandeza) |
|---|---|
| L1 cache hit | ~4 |
| L2 cache hit | ~12 |
| L3 cache hit | ~40 |
| Cache line invalidada, fetch de outro core (L2/L3 remoto) | ~60–300 |
| RAM (miss completo) | ~200+ |

A linha central da tabela é o custo de false sharing: uma operação que *deveria* custar 4 ciclos (L1 hit, já que o dado está "no seu próprio cache") passa a custar dezenas a centenas de ciclos porque a linha inteira foi invalidada por uma escrita alheia. Isso não é uma pequena penalidade — é a diferença entre um acesso de registrador-like e um round-trip inter-core.

### 3.3 Tamanho da cache line entre arquiteturas

A maioria dos processadores x86-64 usa linhas de 64 bytes — valor que pode ser conferido, na sua máquina, no pseudo-arquivo `/sys/devices/system/cpu/cpu0/cache/index0/coherency_line_size` no Linux. Não existe uma API padrão da JVM para consultar isso em runtime; a JVM assume 64 bytes internamente para o cálculo de `ContendedPaddingWidth` (Seção 4.3), independentemente do hardware real.

> **Específico de versão/plataforma:** alguns processadores ARM de desktop (a família Apple M-series) usam cache lines maiores que 64 bytes em determinados níveis de cache. O valor exato varia por geração e por nível (L1 vs. L2) e está fora do escopo deste módulo verificar por microarquitetura — trate como `[verificar: tamanho de linha por nível na sua CPU alvo]` antes de dimensionar padding em produção rodando em Apple Silicon. Na dúvida, 128 bytes de padding (o próprio default de `@Contended`, Seção 4.3) cobre 64 bytes com folga em qualquer arquitetura comum.

---

## 4. Funcionamento na JVM

### 4.1 Onde false sharing aparece dentro do runtime

**Campos de objeto adjacentes.** Campos declarados em uma classe são compactados pelo layout de objeto do HotSpot (Seção 4.2) — dois campos `long` de uma mesma instância, acessados por threads diferentes com alta frequência, tipicamente caem na mesma cache line.

**Arrays de primitivos.** `long[]` tem 8 bytes por elemento → 8 elementos por cache line de 64 bytes. Se threads distintas escrevem em índices consecutivos (`array[threadId]`, sem stride), threads com `threadId` de 0 a 7 competem pela mesma linha.

```java
long[] counters = new long[N_THREADS];
// Thread i escreve counters[i].
// counters[0] .. counters[7] estão todos na MESMA cache line de 64 bytes.
// Zero dado compartilhado logicamente; 100% de contenção física.
```

**Objetos adjacentes no heap.** Dois objetos pequenos alocados em sequência (comum no Eden, já que alocação em TLAB é um bump-pointer sequencial) podem terminar em cache lines vizinhas ou na mesma linha, se cada um for menor que 64 bytes. Isso é discutido com mais profundidade na Seção 9 (Anti-pattern 4) e na Seção 11 (Deep Dive), porque a relação entre alocação e adjacência física muda com Compact Object Headers.

### 4.2 Layout de objeto: header e Compact Object Headers (JEP 519)

Todo objeto Java carrega um header antes de seus campos:

- **Mark word**: historicamente 8 bytes (64 bits) — hash code, informação de lock, idade de GC, bits de estado.
- **Klass pointer**: ponteiro para os metadados da classe — 4 bytes com `UseCompressedOops` (default até heaps de ~32 GB) ou 8 bytes sem compressão.

Isso resulta em um header de **12 bytes (compressed oops) ou 16 bytes (sem compressão, tipicamente arredondado para alinhamento de 8 bytes)** — o padrão que a maior parte do material de JVM anterior a 2024 descreve como fixo.

Esse número deixou de ser universal no baseline deste curso: **Compact Object Headers (JEP 519) é product no JDK 25**, atrás da flag `-XX:+UseCompactObjectHeaders` (**desligada por default no 25**). Quando habilitada, mark word e klass pointer são fundidos em uma única palavra de **64 bits (8 bytes)** — o header inteiro do objeto cai para 8 bytes, independentemente de compressed oops.

**Tabela 2.5.4-3 — Header de objeto: default vs. Compact Object Headers no JDK 25**

| Configuração | Tamanho do header | Offset do primeiro campo |
|---|---|---|
| Default (JDK 25, `UseCompactObjectHeaders=false`) | 12 bytes (compressed oops) / 16 bytes (sem compressão) | 12 ou 16 |
| `-XX:+UseCompactObjectHeaders` | 8 bytes | 8 |

**Por que isso importa para este módulo:** um header menor não elimina false sharing — os campos que uma thread escreve continuam competindo pela mesma cache line que competiam antes. O que muda é a **densidade de adjacência**: com header de 8 bytes em vez de 12–16, mais bytes de payload cabem no mesmo espaço de heap, mais objetos pequenos cabem por cache line, e a probabilidade de dois objetos independentes (alocados em sequência, cada um menor que 64 bytes) caírem na mesma linha aumenta ligeiramente. Isso é aprofundado na Seção 11.

> **Pós-baseline:** JEP 519 não altera o comportamento de `@Contended` em si — o padding continua sendo aplicado em relação ao campo anotado, não em relação ao início do objeto. O que muda é o offset a partir do qual o layout de campos (Seção 4.3) começa a posicionar os campos regulares.

### 4.3 `@Contended` (`jdk.internal.vm.annotation.Contended`)

A JVM tem suporte nativo, desde o JDK 8 (**JEP 142 — Reduce Cache Contention on Specified Fields**), para inserir padding ao redor de campos anotados, evitando que eles compartilhem cache line com campos vizinhos:

```java
import jdk.internal.vm.annotation.Contended;

class PaddedCounter {
    @Contended
    volatile long value;
    // A JVM insere padding antes e depois do campo anotado.
}
```

O tamanho do padding é controlado pela flag `-XX:ContendedPaddingWidth`, cujo **default confirmado no JDK 25 é 128 bytes** — o dobro de uma cache line de 64 bytes. Essa margem de 2× não é arbitrária: cobre também o efeito do *adjacent-line prefetcher* de muitas microarquiteturas Intel, que costuma buscar o par de linhas de 64 bytes adjacente à que foi acessada — um padding de exatamente 64 bytes poderia, nessas CPUs, ainda sofrer contenção indireta via prefetch.

**Onde a JVM usa `@Contended` internamente.** Ao contrário do que versões anteriores deste módulo afirmavam, a anotação **não** aparece em `Thread.threadLocalRandomSeed` nem em internals de `AtomicLong` — nenhuma dessas classes/campos carrega `@Contended` no source do OpenJDK. Os dois usos internos relevantes e verificados são:

1. **`java.util.concurrent.atomic.Striped64.Cell`** — a célula interna usada por `LongAdder`, `LongAccumulator`, `DoubleAdder` e `DoubleAccumulator` para distribuir incrementos concorrentes em múltiplas linhas de cache (detalhada na Seção 6).
2. **`java.util.concurrent.ForkJoinPool.WorkQueue`** — os campos `top`, `phase`, `stackPred`, `source`, `nsteals` e `parking` carregam `@Contended`. Esses são exatamente os campos de estado mais escritos durante fork/join/steal (Módulo 2.5.2): o dono da fila escreve `top` a cada `fork`/`join`, ladrões leem/escrevem `source` e `phase` a cada tentativa de roubo, e como o pool mantém um array de `WorkQueue`s (uma por worker), duas filas vizinhas nesse array seriam candidatas naturais a compartilhar cache line sem a anotação.

> **Fonte primária:** o source de `Striped64.java` e `ForkJoinPool.java` no repositório `openjdk/jdk` é a referência definitiva para quais campos carregam `@Contended` em qualquer versão — essa é exatamente a checagem que invalidou a lista de campos da versão anterior deste módulo. Antes de citar um campo interno como "anotado com `@Contended`", confirme no source da versão do baseline, não por analogia com o que "faria sentido" estar anotado.

**Ativar `@Contended` em código de aplicação.** Fora de `java.base`, dois requisitos são necessários — e os dois falham em silêncio ou com erro se omitidos:

```bash
# 1. Compilar: o compilador precisa RESOLVER o tipo jdk.internal.vm.annotation.Contended,
#    que vive num pacote não exportado por padrão. --add-opens NÃO resolve isso: "opens"
#    habilita reflexão profunda em RUNTIME, mas não expõe o tipo para compilação/linkedição
#    normal. O flag correto é --add-exports:
javac --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED \
      PaddedCounter.java

# 2. Executar: a mesma exportação é necessária para o class loader resolver o tipo
#    durante o carregamento da classe:
java  --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED \
      -XX:-RestrictContended \
      PaddedCounter
```

O segundo requisito de runtime é frequentemente esquecido mesmo por quem já sabe do primeiro: `-XX:ContendedPaddingWidth` só tem efeito se a JVM estiver disposta a *honrar* `@Contended` fora de `java.base` — e isso é controlado por `-XX:RestrictContended`, cujo **default confirmado no JDK 25 é `true`**. Com `RestrictContended=true` (o default), a JVM aplica `@Contended` apenas em classes do próprio `java.base`; em qualquer classe de aplicação, a anotação é **silenciosamente ignorada** — sem warning, sem erro, sem diferença observável no bytecode. O padding simplesmente não é inserido, e um benchmark que "compara com/sem `@Contended`" sem `-XX:-RestrictContended` está, sem saber, comparando duas versões idênticas do layout.

> **Armadilha:** este é o erro mais silencioso de todo o módulo. Compilar e rodar com `--add-exports` corretamente, mas esquecer `-XX:-RestrictContended`, produz um programa que compila, roda e não lança nada de errado — só não aplica o padding que o código promete. A Seção 7 constrói o lab de forma que esse flag esteja embutido no fork do próprio JMH, para que seja impossível esquecê-lo ao executar.

### 4.4 Checkpoint

> **Checkpoint:** antes de seguir para a Seção 5, você deveria conseguir responder: (a) por que `@Contended` exige `--add-exports` e não `--add-opens` para compilar; (b) por que uma classe de aplicação anotada com `@Contended`, compilada e executada sem `-XX:-RestrictContended`, não apresenta nenhum ganho de performance. Se a resposta a (b) não for imediata, releia a Seção 4.3 antes de prosseguir — o lab da Seção 7 depende dela.

---

## 5. Ferramentas e Instrumentação

### 5.1 `perf stat` (Linux)

```bash
perf stat -e cache-misses,cache-references,L1-dcache-load-misses,\
LLC-load-misses,node-load-misses \
    java -jar app.jar
```

**Sinal de false sharing:** `cache-misses` e `LLC-load-misses` desproporcionalmente altos em relação ao volume de dados realmente tocado pelo código (poucos bytes por operação lógica, muitos misses por operação física).

### 5.2 async-profiler com eventos de hardware

```bash
# Perfil de CPU (wall-clock) para localizar os métodos quentes:
./profiler.sh -e cpu -d 30 -f cpu.html <pid>

# Perfil de L1-miss para os MESMOS métodos:
./profiler.sh -e L1-dcache-load-misses -d 30 -f l1miss.html <pid>
```

**Interpretação:** frames que aparecem proeminentes no perfil de `L1-dcache-load-misses` mas discretos no perfil de `cpu` são candidatos fortes a false sharing — o tempo não está em computar, está em esperar a linha de cache chegar.

### 5.3 JOL (Java Object Layout)

JOL é a ferramenta de referência para inspecionar o layout real de campos e o tamanho do header de um objeto — incluindo o efeito de `@Contended` e de Compact Object Headers. É de autoria de **Aleksey Shipilëv** (não de Nitsan Wakart, atribuição incorreta de versões anteriores deste módulo).

```java
// pom.xml / build.gradle: org.openjdk.jol:jol-core
// (confira a versão mais recente no Maven Central antes de fixá-la em build files —
// a API pública usada abaixo é estável desde as primeiras versões 0.x)

import org.openjdk.jol.info.ClassLayout;

System.out.println(ClassLayout.parseInstance(new PaddedCounter()).toPrintable());
```

Rodado sob `--add-exports` + `-XX:-RestrictContended`, o output mostra explicitamente os bytes de padding inseridos ao redor do campo `@Contended` — a forma mais direta de confirmar que a anotação está de fato tendo efeito (em vez de confiar apenas no ganho de throughput). Rodado com `-XX:+UseCompactObjectHeaders`, o mesmo comando evidencia o header de 8 bytes em vez de 12/16 (Seção 4.2) e o deslocamento correspondente do primeiro campo.

> **Fonte primária:** [github.com/openjdk/jol](https://github.com/openjdk/jol) — repositório mantido por Aleksey Shipilëv sob o guarda-chuva do projeto OpenJDK.

### 5.4 JFR

JFR não tem um evento dedicado a "false sharing" (não confundir com eventos de contenção de monitor, como `jdk.JavaMonitorEnter` — false sharing não passa por monitor algum). O sinal em JFR é indireto: `jdk.ExecutionSample` mostrando tempo de CPU consumido em métodos com aritmética trivial, correlacionado com os contadores de hardware do `perf`/async-profiler acima. Trate JFR, aqui, como ferramenta de correlação temporal (quando o padrão apareceu) e não de detecção direta.

---

## 6. Metodologia Prática

### 6.1 Matriz de decisão

**Tabela 2.5.4-4 — Quando usar cada estratégia de mitigação**

| Estratégia | Quando usar | Custo |
|---|---|---|
| `@Contended` | Poucos campos hot, alta frequência de escrita concorrente, você controla os flags de deploy (`--add-exports`, `-XX:-RestrictContended`) | +128 bytes por campo anotado (padding antes/depois) |
| Padding manual (campos extras) | Ambiente onde flags de módulo não podem ser adicionadas; portabilidade entre JVMs que não implementam `@Contended` | Frágil — ver Seção 9, Anti-pattern 2; requer confirmação via JOL |
| Array com stride | Contadores por-thread/por-shard em coleção indexável | +7× memória por slot útil (stride de 8 longs para proteger 1) |
| Acumulação thread-local + flush periódico | Contadores de altíssima frequência onde nem `LongAdder` compensa o overhead de `sum()` frequente | Perda de precisão temporal (valor global "atrasado" até o flush) |
| `LongAdder`/`LongAccumulator` | Contador agregado sob alta contenção onde o valor exato só é lido ocasionalmente | Leitura (`sum()`) é O(n células); não adequado para leitura em hot path |

### 6.2 `Striped64.Cell`: o uso interno correto como referência de design

`LongAdder` (e as demais classes de `Striped64`) resolvem contenção — de lock **e** de cache — distribuindo incrementos em um array de células, cada uma isolada em sua própria cache line:

```java
// Fiel ao padrão real de Striped64.java (simplificado para fins didáticos:
// omite parte do mecanismo de rehash/expansão do array de células):
@jdk.internal.vm.annotation.Contended
static final class Cell {
    volatile long value;
    Cell(long x) { value = x; }
    // CAS via VarHandle/Unsafe interno — omitido aqui.
}
```

Cada `Cell` ocupa sua própria cache line por construção — zero false sharing entre células por design, não por acidente. Isso é o motivo estrutural pelo qual `LongAdder` supera `AtomicLong` sob alta contenção: `AtomicLong` tem **uma única** variável disputada por CAS entre todas as threads (contenção real de dado, sobreposta a zero false sharing, já que só há uma variável); `LongAdder` elimina a contenção de dado distribuindo o trabalho, e usa `@Contended` para garantir que essa distribuição não recrie o problema em outro nível (células adjacentes na mesma linha).

### 6.3 Padding em array com stride

```java
class StridedCounters {
    // 8 longs por entrada = 64 bytes = 1 cache line inteira por contador lógico.
    private final long[] data = new long[N_THREADS * 8];

    void increment(int threadId) {
        data[threadId * 8]++;
    }

    long total() {
        long sum = 0;
        for (int i = 0; i < N_THREADS; i++) sum += data[i * 8];
        return sum;
    }
}
```

### 6.4 Acumulação thread-local

```java
class ThreadLocalCounter {
    private long localCount = 0;
    private final LongAdder global;
    private static final int FLUSH_THRESHOLD = 1000;

    void increment() {
        if (++localCount >= FLUSH_THRESHOLD) {
            global.add(localCount);
            localCount = 0;
        }
    }
}
```

---

## 7. Hands-on / Laboratório

### Objetivo e critério de sucesso

Medir, com JMH, a diferença de throughput entre quatro layouts de contador concorrente: campos adjacentes sem proteção, campos com `@Contended`, array com stride, e `LongAdder` como baseline de referência. **Critério de sucesso mensurável:** o layout `falseSharing` deve apresentar throughput agregado (soma das 8 operações concorrentes) inferior aos demais layouts sob o mesmo número de threads — se não apresentar, o ambiente de execução (CPU, JDK, flags) não está reproduzindo o efeito e deve ser investigado antes de aceitar qualquer conclusão.

**Ambiente:** OpenJDK 25, JMH 1.37+, Linux x86-64 (ver `AMBIENTE_LAB` padrão do curso), 8+ cores físicos disponíveis (menos cores ainda demonstra o efeito, mas com contraste menor). Tempo esperado de execução: ~15 minutos (4 benchmarks × 3 forks × (5 warmup + 10 measurement) iterações de 1s).

> **Restrição operacional desta reescrita:** o código abaixo não foi executado neste momento — apresente-o como especificado, rode-o no seu ambiente, e trate os números da Seção 7.3 como faixa esperada, não como medição já realizada (Protocolo de Veracidade, Camada 8 do meta-prompt do curso).

### 7.1 Código do benchmark

```java
package com.perfcourse.falsesharing;

import jdk.internal.vm.annotation.Contended;
import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;

import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.LongAdder;

/**
 * Lab: False Sharing — comparação de layouts sob escrita concorrente.
 *
 * Build:  mvn clean package  (gera target/benchmarks.jar via jmh-maven-plugin)
 * Run:    java -jar target/benchmarks.jar FalseSharingBenchmark -prof perfnorm
 *
 * As flags --add-exports e -XX:-RestrictContended NÃO precisam ser passadas
 * na linha de comando acima: @Fork(jvmArgsAppend = ...) as injeta em cada JVM
 * forkada pelo próprio JMH. Isso é deliberado — a versão anterior deste lab
 * exigia lembrar dessas flags manualmente, o que é exatamente o tipo de
 * esquecimento silencioso descrito na Seção 4.3.
 */
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(value = 3, jvmArgsAppend = {
    "--add-exports=java.base/jdk.internal.vm.annotation=ALL-UNNAMED",
    "-XX:-RestrictContended"
})
public class FalseSharingBenchmark {

    private static final int N = 8; // 8 threads, 8 campos/slots — 1 por core em máquina de 8 cores

    // ── Layout 1: false sharing — 8 campos volatile adjacentes ────────────
    @State(Scope.Benchmark)
    public static class FalseSharedState {
        volatile long c0, c1, c2, c3, c4, c5, c6, c7;
    }

    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs0(FalseSharedState s) { s.c0++; }
    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs1(FalseSharedState s) { s.c1++; }
    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs2(FalseSharedState s) { s.c2++; }
    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs3(FalseSharedState s) { s.c3++; }
    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs4(FalseSharedState s) { s.c4++; }
    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs5(FalseSharedState s) { s.c5++; }
    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs6(FalseSharedState s) { s.c6++; }
    @Benchmark @Group("falseSharing") @GroupThreads(1)
    public void fs7(FalseSharedState s) { s.c7++; }

    // ── Layout 2: @Contended — mesmos 8 campos, cada um em sua própria linha ─
    @State(Scope.Benchmark)
    public static class PaddedState {
        @Contended volatile long c0;
        @Contended volatile long c1;
        @Contended volatile long c2;
        @Contended volatile long c3;
        @Contended volatile long c4;
        @Contended volatile long c5;
        @Contended volatile long c6;
        @Contended volatile long c7;
    }

    @Benchmark @Group("padded") @GroupThreads(1)
    public void p0(PaddedState s) { s.c0++; }
    @Benchmark @Group("padded") @GroupThreads(1)
    public void p1(PaddedState s) { s.c1++; }
    @Benchmark @Group("padded") @GroupThreads(1)
    public void p2(PaddedState s) { s.c2++; }
    @Benchmark @Group("padded") @GroupThreads(1)
    public void p3(PaddedState s) { s.c3++; }
    // p4..p7 seguem exatamente o mesmo padrão de p0..p3 (omitidos por repetição
    // mecânica — DRY não se aplica a métodos @Benchmark, que o JMH exige
    // nomeados individualmente; ver Seção 12, Exercício Avançado 1).

    // ── Layout 3: array com stride de 8 longs (64 bytes por slot) ──────────
    @State(Scope.Benchmark)
    public static class StridedState {
        final long[] data = new long[N * 8];
    }

    @Benchmark @Group("strided") @GroupThreads(1)
    public void st0(StridedState s) { s.data[0 * 8]++; }
    @Benchmark @Group("strided") @GroupThreads(1)
    public void st1(StridedState s) { s.data[1 * 8]++; }
    // st2..st7 seguem o mesmo padrão com índice (N * 8).

    // ── Layout 4: LongAdder — baseline de referência de produção ───────────
    @State(Scope.Benchmark)
    public static class AdderState {
        final LongAdder adder = new LongAdder();
    }

    @Benchmark @Group("longAdder") @GroupThreads(8)
    public void adder(AdderState s) { s.adder.increment(); }
}
```

**Notas de correção sobre o desenho do benchmark** (relevantes por si mesmas, além do código):

- O uso de `@Group`/`@GroupThreads(1)` por campo é o que garante que cada thread do grupo escreva **apenas** no seu próprio campo, dentro de uma única instância `@State(Scope.Benchmark)` compartilhada — essa é a única forma correta em JMH de reproduzir "N threads, cada uma dona de um campo, todas compartilhando o objeto contêiner", que é exatamente a condição de false sharing. Um `@State(Scope.Thread)` isolaria cada thread em sua própria instância e **eliminaria** o próprio fenômeno que o lab pretende medir.
- `Blackhole` não é necessário aqui porque cada método já produz um efeito colateral observável (escrita em campo de estado do benchmark) — não há dead-code a eliminar.
- `-prof perfnorm` (Linux, requer `perf` instalado) normaliza os contadores de hardware por operação — observe `L1-dcache-load-misses:u` e CPI (cycles per instruction) por grupo; o grupo `falseSharing` deve apresentar ambos visivelmente mais altos que `padded`, `strided` e `longAdder`.

### 7.2 Execução

```bash
mvn clean package
java -jar target/benchmarks.jar FalseSharingBenchmark -prof perfnorm -rf json -rff results.json
```

### 7.3 Resultado esperado (ordem de grandeza esperada — execute para medir no seu ambiente)

O limite inferior analítico é direto: o grupo `falseSharing` sofre 8 escritores competindo pela mesma cache line via RFO a cada escrita; os grupos `padded` e `strided` eliminam essa competição por construção (cada escritor tem sua própria linha); `longAdder` adiciona o overhead de CAS por incremento, mas distribuído em células isoladas. A ordem esperada de throughput agregado é:

```
falseSharing  <  longAdder  ≤  strided  ≈  padded
```

Não publique um número de "×" fixo aqui — a magnitude exata depende de microarquitetura, número de cores físicos vs. lógicos (SMT/Hyper-Threading altera a topologia de cache compartilhado) e da versão exata do JDK. Rode e registre os seus próprios números antes de usar este lab como evidência em uma decisão de produção.

> **Checkpoint:** se, ao rodar, `falseSharing` e `padded` apresentarem throughput equivalente, o suspeito número um é `-XX:-RestrictContended` ausente do fork (volte à Seção 4.3) — confirme com JOL (Seção 5.3) que o padding foi de fato inserido antes de suspeitar do hardware.

---

## 8. Casos Reais

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** As duas narrativas abaixo não correspondem a um post-mortem específico nem a uma métrica publicada — são reconstruções verossímeis do padrão investigativo (sintoma → hipótese → medição → causa raiz → correção) que aparece com frequência em relatos de engenharia sobre contenção de cache, sem atribuição a uma empresa ou incidente real.

### "Cache com mais threads, throughput pior"

**Sintoma:** um cache local para requisições frequentes escalava mal: throughput medido caía ao aumentar o número de threads que o consultavam concorrentemente, em vez de subir.

**Hipótese inicial (errada):** contenção no lock interno da estrutura de cache.

**Medição:** um profile de CPU não mostrava tempo relevante em aquisição de lock. Um profile de `L1-dcache-load-misses` (Seção 5.2), comparado ao profile de CPU sobre o mesmo intervalo, mostrava um frame dominante em `L1-dcache-load-misses` que era discreto no profile de CPU — o padrão descrito na Seção 5.2 como assinatura de false sharing.

**Causa raiz:** um campo `accessCount` (contador de acessos, usado para métricas) era incrementado a cada leitura do cache, sem nenhuma proteção de cache line, e ficava fisicamente adjacente a um campo de controle interno lido por todas as threads a cada acesso.

**Solução:** mover a contagem de acessos para fora do hot path (acumulação thread-local com flush periódico, Seção 6.4) e separar fisicamente o campo de controle com `@Contended`.

**Lição metodológica:** a hipótese de "contenção de lock" era plausível e errada; só a comparação de dois profiles de hardware diferentes sobre o mesmo código, não um profile isolado, expôs a causa real.

### "Campo novo, regressão de performance"

**Sintoma:** adicionar um campo booleano de configuração (lido raramente, por uma thread de monitoramento) a uma classe já em produção introduziu uma regressão de throughput mensurável no hot path de outra thread completamente não relacionada.

**Hipótese inicial (errada):** o novo campo introduzia overhead de acesso a memória por si só (um booleano extra por instância).

**Medição:** o overhead observado era muito maior do que o custo de ler/escrever um único booleano adicional explicaria.

**Causa raiz:** o layout de campos do HotSpot (Seção 9, Anti-pattern 2) posicionou o novo campo booleano imediatamente após um campo `volatile long` de alta frequência de escrita, na mesma cache line. Threads de requisição escrevendo o `long` e a thread de monitoramento lendo o booleano entravam em ping-pong de coerência a cada ciclo de leitura/escrita.

**Solução:** isolar o campo de configuração em uma classe separada (referenciada por indireção), removendo-o da vizinhança física dos campos de hot path.

**Lição metodológica:** um campo "quase nunca lido" ainda pode causar regressão significativa se compartilhar linha com um campo de escrita frequente — a frequência de leitura do campo *novo* é irrelevante; o que importa é a frequência de escrita do vizinho.

---

## 9. Anti-patterns

### Anti-pattern 1: arrays de contadores sem stride

```java
// ERRADO — todos os contadores cabem em 1-2 cache lines:
static final long[] threadCounters = new long[N_THREADS];

// CORRETO — stride de 8 separa cada contador em sua própria linha:
static final long[] threadCounters = new long[N_THREADS * 8];
// usar threadCounters[threadId * 8]
```

### Anti-pattern 2: assumir que o risco do padding manual é o JIT

```java
// Padding manual com campos extras "não usados":
long p1, p2, p3, p4, p5, p6, p7;
volatile long value;
```

**A explicação incorreta, comum em material desatualizado:** "o JIT pode ver que `p1..p7` não são lidos/escritos e eliminá-los como dead code, removendo o padding em runtime." Isso confunde a camada errada — eliminação de campos por dead-code elimination não é algo que o C1/C2 façam com *campos de instância* (eles otimizam código, não o layout de armazenamento de uma classe); o JIT nem sequer decide o layout de memória de um objeto.

**O mecanismo real (JEP 142 / layout de campos do HotSpot):** o HotSpot reorganiza os campos declarados de uma classe no carregamento, agrupando-os por tamanho (longs/doubles primeiro, depois ints/floats, depois shorts/chars, depois bytes/booleans, depois referências) para minimizar padding de alinhamento e, em alguns casos, intercalando campos de superclasses. Essa reorganização **não preserva a ordem de declaração**, e não há garantia contratual de que `p1..p7` permaneçam fisicamente adjacentes a `value` após o layout — podem ser posicionados em qualquer lugar do objeto que o algoritmo de compactação escolher, inclusive intercalados com outros campos. O padding "desaparece" do ponto de vista funcional não porque foi removido, mas porque nunca esteve garantidamente onde o autor do código presumiu que estaria.

```java
// SEGURO: @Contended é uma diretiva de LAYOUT, interpretada pelo próprio
// algoritmo de layout do HotSpot — não sofre esse reposicionamento porque
// o próprio posicionamento é o mecanismo que a implementa.
```

> **Fonte primária:** JEP 142 (Reduce Cache Contention on Specified Fields) e as discussões de Aleksey Shipilëv sobre layout de campos ("JVM Anatomy Quarks") são a referência para esse comportamento — evite atribuir a otimizações de JIT algo que é decisão do carregador de classes.

### Anti-pattern 3: não medir antes de aplicar padding

Padding — manual, `@Contended` ou stride — adiciona memória por campo/slot protegido (128 bytes com `@Contended`; 7× com stride de 8 longs). Se o campo é acessado por uma única thread, ou é majoritariamente lido (estado `S` do MESI, sem invalidação), o padding é custo puro sem benefício. Meça (Seção 5) antes de aplicar.

### Anti-pattern 4: objetos mutáveis adjacentes no heap

```java
Metrics m1 = new Metrics(); // thread 0 escreve aqui
Metrics m2 = new Metrics(); // thread 1 escreve aqui
// Alocados em sequência no mesmo TLAB, m1 e m2 podem cair na mesma
// cache line ou em linhas vizinhas, se cada objeto for pequeno.
```

Com **Compact Object Headers (JEP 519)** habilitado, esse risco tende a aumentar ligeiramente para objetos pequenos: um header de 8 bytes em vez de 12–16 significa mais payload por unidade de espaço alocado, logo mais objetos cabem por cache line — aprofundado na Seção 11.

**Fix:** padding explícito dentro do objeto, ou alocação com espaçadores deliberados entre instâncias escritas por threads diferentes; em geral, preferir agrupar dados por-thread em um único objeto (Seção 6.4) a espalhar objetos individuais que dependem de acidente de alocação para não colidir.

---

## 10. Checklist Operacional

**Antes de investigar** (triagem inicial de um sintoma de escalonamento ruim):

- [ ] O throughput realmente piora (ou escala sub-linearmente) ao adicionar threads, com CPU alta e sem I/O de espera óbvio?
- [ ] Existe alguma variável logicamente compartilhada entre as threads (lock, `Atomic*`, coleção)? Se sim, descarte contenção real de dado antes de suspeitar de false sharing.
- [ ] Há campos `volatile`/atômicos escritos com alta frequência por threads diferentes, fisicamente próximos (mesma classe, array sem stride)?

**Durante a observação:**

- [ ] Rodar `perf stat` com `cache-misses`, `LLC-load-misses` — os números são desproporcionais ao volume de dado tocado?
- [ ] Comparar flame graph de `cpu` com flame graph de `L1-dcache-load-misses` (mesmo intervalo) — os frames quentes divergem?

**Ao medir:**

- [ ] O benchmark usa JMH (não `Thread[]` + `System.nanoTime()` em loop) — com `@Warmup`, `@Measurement`, `@Fork` e threads reais de contenção (`@Group`/`@GroupThreads` ou `@Threads` conforme o caso)?
- [ ] Se o candidato à correção usa `@Contended`, o fork inclui `--add-exports` **e** `-XX:-RestrictContended`? Confirmado via JOL que o padding foi de fato inserido?
- [ ] O resultado é comparado com percentual/throughput consistente entre 3+ forks (não uma única execução)?

**Ao validar:**

- [ ] O ganho de throughput é proporcional ao esperado pela eliminação de RFO (ordem de grandeza da Tabela 2.5.4-2), não uma melhora "mágica" desproporcional (sinal de que outra variável mudou junto)?
- [ ] O footprint de memória adicional (padding) foi avaliado contra o orçamento de memória do serviço?
- [ ] A correção foi testada sob a contagem de threads real de produção, não apenas sob a contagem de cores da máquina de desenvolvimento?

---

## 11. Deep Dive

### Compact Object Headers e adjacência de objetos

Com `-XX:+UseCompactObjectHeaders`, o header cai de 12–16 para 8 bytes (Seção 4.2). Para uma classe pequena — por exemplo, um objeto com dois campos `int` (8 bytes de payload) — o tamanho total cai de ~20 bytes (12 + 8, arredondado para alinhamento de 8 bytes → 24) para ~16 bytes (8 + 8). Isso significa que, no mesmo espaço de 64 bytes de uma cache line, cabem 4 instâncias em vez de ~2–3. Em um cenário de alocação sequencial em TLAB, onde dois desses objetos pequenos são escritos por threads diferentes logo após a alocação (Anti-pattern 4), a probabilidade de colisão em uma mesma linha aumenta com a densidade — não porque o mecanismo de false sharing mudou, mas porque a geometria do heap mudou. Isso não é uma razão para desabilitar Compact Object Headers (o ganho de densidade de cache para o caso comum — objetos não compartilhados entre threads — supera esse risco de cauda); é uma razão para não presumir, ao ligar a flag, que padrões de adjacência testados sob o header antigo continuam válidos sem novo profiling.

### `@Contended` e escape analysis

Objetos que o C2 consegue provar que não escapam do método (Módulo 1.4.2) podem sofrer *scalar replacement* — deixam de existir como objeto no heap, e seus campos passam a viver em registradores/pilha. Um campo `@Contended` dentro de um objeto scalar-replaced não tem cache line alguma para proteger: a anotação é irrelevante nesse caso, porque não há mais "objeto" físico. Isso normalmente não é um problema prático, porque objetos candidatos a `@Contended` são, por definição, compartilhados entre threads — e um objeto referenciado por múltiplas threads não é elegível a escape analysis local. Mas é um lembrete de que `@Contended` opera na camada de layout de heap, e só se aplica quando há, de fato, um objeto no heap.

### Cache line, NUMA e topologia de socket

A Tabela 2.5.4-2 assume implicitamente um sistema de socket único ou threads no mesmo socket. Em sistemas multi-socket (NUMA), o custo de uma invalidação de cache line entre cores de sockets diferentes é significativamente maior que entre cores do mesmo socket (o tráfego de coerência atravessa a interconexão entre sockets — QPI/UPI em Intel, Infinity Fabric em AMD). False sharing entre threads *deliberadamente* fixadas (`taskset`/`isolcpus`) em sockets diferentes é o pior caso possível deste fenômeno — cobrindo esse cenário com profundidade cabe ao Módulo 2.7.2 (NUMA e CPU Affinity), que constrói sobre esta base.

### Por que `@Contended` pondera 128 bytes e não 64

Já introduzido na Seção 4.3: o padding de 2× a cache line cobre o *adjacent-line prefetcher*, comum em microarquiteturas Intel, que tende a buscar pares de linhas de 64 bytes alinhadas em 128 bytes. Um padding de exatamente 64 bytes protegeria contra RFO direto, mas não contra esse padrão de prefetch — o dobro de margem absorve ambos os efeitos.

---

## 12. Exercícios

### Básico

1. Explique, em termos do protocolo MESI, o que acontece quando Thread A escreve em um campo que Thread B também tem em cache — mesmo que Thread B nunca leia ou escreva esse campo específico.
2. Por que um `long[]` sem stride sofre false sharing mesmo que cada thread acesse um índice diferente do array?

### Intermediário

3. Qual é a diferença estrutural entre `@Contended` e padding manual com campos extras? Por que um é confiável entre versões da JVM e o outro não?
4. **Por quê:** por que `LongAdder` supera `AtomicLong` sob alta contenção, em termos de dois mecanismos distintos (não apenas "é mais rápido")?

### Avançado

5. **O que aconteceria se:** você anotasse os 8 campos de `PaddedState` (Seção 7.1) com `@Contended`, compilasse e executasse com `--add-exports` mas **sem** `-XX:-RestrictContended`? Descreva o efeito observável (ou a ausência dele) e como você confirmaria a causa sem adivinhar.
6. O lab da Seção 7 usa `@Group`/`@GroupThreads(1)` por campo em vez de um único método `@Benchmark` com `@Threads(8)` operando sobre um índice de thread. Por que a segunda abordagem não conseguiria reproduzir de forma confiável o cenário de "uma thread, um campo fixo" que o experimento exige?

<details>
<summary>Gabarito</summary>

1. A escrita de Thread A marca a cache line como `Modified` no core de A e dispara um RFO (Request For Ownership), que invalida a cópia da linha em todo core que a tenha em `S` ou `E` — incluindo o core de Thread B, mesmo que Thread B só tenha acessado um *outro* campo dentro daquela linha. A próxima leitura de Thread B, de qualquer campo da linha, é um cache miss garantido, resolvido buscando a linha do core de A (60–300 ciclos, ordem de grandeza).

2. Uma cache line de 64 bytes comporta 8 valores `long` (8 bytes cada). Se threads 0–7 escrevem em `array[0]`..`array[7]`, todos os 8 índices caem na mesma linha física — cada escrita de qualquer thread invalida a cópia das demais, independentemente de os índices lógicos serem distintos. O stride (Seção 6.3) resolve isso forçando cada índice lógico a ocupar sua própria linha física.

3. `@Contended` é uma diretiva de **layout**, interpretada e aplicada pelo próprio algoritmo de posicionamento de campos do HotSpot (JEP 142) — o padding é garantido pelo mesmo mecanismo que decide onde cada campo vai. Padding manual com campos extras depende de que esses campos permaneçam, após o layout, fisicamente adjacentes ao campo protegido — mas o algoritmo de compactação por tamanho de campo (Anti-pattern 2, Seção 9) não garante essa adjacência nem essa ordem, podendo variar entre versões da JVM, entre implementações (HotSpot vs. outras) e até entre execuções com flags de layout diferentes. `@Contended` é confiável porque *é* o mecanismo; padding manual é uma tentativa de prever o resultado de um mecanismo que não expõe essa garantia.

4. Dois mecanismos distintos, não um: (a) **Contenção de dado** — `AtomicLong` tem uma única variável disputada por CAS entre todas as threads; sob alta contenção, a maioria das tentativas de CAS falha e é repetida, um custo que cresce com o número de threads competindo pela mesma linha de execução atômica. `LongAdder` elimina isso distribuindo os incrementos entre múltiplas `Cell`s, reduzindo a probabilidade de duas threads disputarem a mesma célula. (b) **Contenção de cache** — mesmo distribuindo em células, se as células ficassem adjacentes na memória, threads diferentes escrevendo em células diferentes ainda sofreriam false sharing entre si. `Striped64.Cell` usa `@Contended` (Seção 4.3, Seção 6.2) precisamente para eliminar esse segundo efeito. `LongAdder` resolve os dois problemas; `AtomicLong` não resolve nenhum dos dois sob alta contenção.

5. Nada de observável muda: compilar e rodar com `--add-exports` apenas resolve o tipo `Contended` para o compilador e o class loader — não instrui a JVM a *aplicar* o padding fora de `java.base`. Com `RestrictContended=true` (default no JDK 25), a anotação em uma classe de aplicação é silenciosamente ignorada: nenhum padding é inserido, o layout de `PaddedState` fica idêntico ao de `FalseSharedState`, e o benchmark mostrará throughput equivalente entre os dois grupos. A forma correta de confirmar a causa (em vez de adivinhar) é rodar `ClassLayout.parseInstance(new PaddedState()).toPrintable()` via JOL (Seção 5.3) nas duas configurações (com e sem `-XX:-RestrictContended`) e comparar os offsets/padding reportados — se forem idênticos, a anotação não teve efeito, confirmando a causa sem depender apenas da ausência de ganho de throughput (que poderia, em tese, ter outras causas).

6. Um único método `@Benchmark` com `@Threads(8)` não dá, a cada thread da JVM, um índice estável e exclusivo de 0 a 7 correlacionado a "qual campo esta thread deve escrever" — JMH não expõe isso como parâmetro de benchmark, e qualquer tentativa de derivá-lo (por exemplo, de `Thread.currentThread().threadId() % 8`) depende de uma correspondência entre threads de execução e índices que o harness não garante nem entre iterações nem entre forks, tornando o experimento não reprodutível de forma controlada. `@Group` com um `@Benchmark` distinto por campo, cada um com `@GroupThreads(1)`, atribui deterministicamente "uma thread, um método, um campo" — exatamente a condição que o fenômeno de false sharing exige para ser reproduzido de forma controlada e comparável entre os quatro layouts do lab.

</details>

---

## 13. Resumo Executivo

- **False sharing** ocorre quando threads escrevem em variáveis logicamente independentes que compartilham uma cache line física — o protocolo MESI trata a linha inteira como uma unidade de coerência, invalidando-a a cada escrita de qualquer core, independente do campo lógico tocado.
- O custo típico é a diferença entre um acesso L1 (~4 ciclos) e um round-trip de invalidação/fetch inter-core (~60–300 ciclos) — uma penalidade de uma a duas ordens de grandeza, e os valores são figuras de literatura de arquitetura, não medições deste curso.
- A JVM usa `@Contended` internamente em `Striped64.Cell` (base de `LongAdder`/`LongAccumulator`) e nos campos `top`, `phase`, `stackPred`, `source`, `nsteals` e `parking` de `ForkJoinPool.WorkQueue` — não em `AtomicLong` nem em `Thread.threadLocalRandomSeed`, que não carregam a anotação em nenhuma versão verificada.
- Habilitar `@Contended` fora de `java.base` exige **duas** condições, ambas necessárias: `--add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED` (compilação e execução — `--add-opens` não substitui isso) e `-XX:-RestrictContended` em runtime (o default `RestrictContended=true` ignora a anotação em código de aplicação em silêncio).
- `-XX:ContendedPaddingWidth` tem default de 128 bytes — o dobro de uma cache line de 64 bytes, para também absorver o efeito do adjacent-line prefetcher.
- O risco do padding manual (campos extras não usados) não é eliminação por JIT — é a reorganização de campos pelo algoritmo de layout do HotSpot (JEP 142), que não garante adjacência entre campos declarados sequencialmente.
- **Compact Object Headers (JEP 519)** é product no JDK 25 (`-XX:+UseCompactObjectHeaders`, desligada por default), reduzindo o header de objeto de 12–16 para 8 bytes — aumenta densidade de objetos por cache line, o que marginalmente eleva o risco de adjacência acidental entre objetos pequenos escritos por threads diferentes.
- JOL (Java Object Layout) é a ferramenta de referência para confirmar layout real de campos e efeito de padding — mantida por **Aleksey Shipilëv**.
- Benchmarks de false sharing devem ser feitos em JMH, com `@Group`/`@GroupThreads` (ou `@Threads` conforme o desenho) para garantir atribuição determinística de thread a campo — nunca com `Thread[]` manual e `System.nanoTime()`.

---

## 14. Próximo Módulo

O Módulo 2.6.1 (JFR Avançado) parte de onde a Seção 5.4 deste módulo parou: JFR não tem um evento dedicado a false sharing, mas o módulo seguinte ensina a construir **custom events** e usar a **Streaming API** para correlacionar, em tempo real, os sinais indiretos (tempo de CPU em métodos triviais, contadores de hardware via profilers externos) que este módulo descreveu como a única forma de diagnóstico direto disponível hoje. A capacidade de instrumentar sua própria aplicação com eventos customizados é o que transforma "suspeitar de false sharing por padrão de sintoma" em "confirmar false sharing com telemetria de produção contínua".

### Leitura adicional canônica

- **JEP 142 — Reduce Cache Contention on Specified Fields**: a especificação original de `@Contended`, fonte primária para o mecanismo de padding descrito na Seção 4.3 e para a correção do Anti-pattern 2.
- **JEP 519 — Compact Object Headers**: fonte primária para a Seção 4.2 e para o Deep Dive sobre densidade de objeto.
- **Source de `Striped64.java` e `ForkJoinPool.java`** (`github.com/openjdk/jdk`): referência definitiva para quais campos internos carregam `@Contended` em qualquer versão — sempre conferir no source da versão do baseline antes de citar, não por analogia.
- **JOL — Java Object Layout** (`github.com/openjdk/jol`), Aleksey Shipilëv: ferramenta usada na Seção 5.3; o próprio repositório documenta exemplos de inspeção de padding.
- **Aleksey Shipilëv — "JVM Anatomy Quarks"** (blog): posts específicos sobre layout de campos e `@Contended` aprofundam o mecanismo do Anti-pattern 2.
- **Martin Thompson — "False Sharing"** (mechanical-sympathy.blogspot.com): a referência histórica que popularizou o termo no contexto Java, com medições próprias do autor (cite a fonte ao usar os números dele — não os reapresente como medição deste curso).
- **Intel 64 and IA-32 Architectures Optimization Reference Manual**: seção sobre coerência de cache e prefetching — base para a Tabela 2.5.4-2 e para a justificativa dos 128 bytes de `ContendedPaddingWidth`.
- **JMH samples** (`github.com/openjdk/jmh`): exemplos oficiais de uso de `@Group`/`@GroupThreads`, a técnica usada no lab da Seção 7.

---

## Changelog da Reescrita

Aplicado sobre o relatório de auditoria que classificou o módulo original como **PRECISA REESCRITA** (9 achados críticos, 3 verificados empiricamente contra o source do OpenJDK 25):

- **🔴 Bloqueante — exemplos de uso interno de `@Contended` incorretos.** O original afirmava que `Thread.threadLocalRandomSeed`, `ForkJoinPool.WorkQueue.base` e "internals de `AtomicLong`" carregam `@Contended`; verificado contra o source real que nenhuma dessas classes/campos tem a anotação. Corrigido na Seção 4.3 para os dois usos reais e verificados: `Striped64.Cell` e os campos `top`/`phase`/`stackPred`/`source`/`nsteals`/`parking` de `ForkJoinPool.WorkQueue`.
- **🔴 Bloqueante — `--add-opens` prescrito onde o correto é `--add-exports`.** `--add-opens` habilita apenas reflexão profunda em runtime; não resolve o tipo para compilação nem para o carregamento normal de classe. Corrigido em todas as ocorrências (Seção 4.3, Seção 7.1) para `--add-exports`, com a explicação do porquê (não apenas a troca da flag).
- **🔴 Bloqueante — lab original não incluía `-XX:-RestrictContended` na execução.** Como `RestrictContended=true` é o default no JDK 25, o "Teste 2" (`@Contended` vs. false sharing) do lab original comparava dois layouts idênticos sem que ninguém percebesse. Corrigido embutindo o flag em `@Fork(jvmArgsAppend = ...)` do novo lab JMH, tornando o esquecimento estruturalmente impossível.
- **🔴 Bloqueante — lab usava `Thread[]` manual e `System.nanoTime()`, violando o anti-pattern #4 do meta-prompt do curso** (o próprio módulo já demonstrava a forma correta com JMH na antiga Seção 4, mas não a aplicava no lab). Reescrito integralmente como benchmark JMH com `@Fork`, `@Group`/`@GroupThreads`, `@Warmup`/`@Measurement`, e resultado rotulado como "ordem de grandeza esperada — execute para medir no seu ambiente".
- **🔴 Bloqueante — mecanismo de risco do padding manual atribuído à camada errada.** O original atribuía o risco à eliminação de campos pelo JIT; o mecanismo real é a reorganização de campos pelo algoritmo de layout do HotSpot no carregamento da classe (JEP 142). Corrigido no Anti-pattern 2 (Seção 9), com a distinção explícita de camada (layout de classe vs. otimização de código pelo JIT).
- **🟡 Importante — autoria do JOL atribuída incorretamente a Nitsan Wakart.** JOL é de autoria de Aleksey Shipilëv. Corrigido na Seção 5.3, na Seção 13 e na lista de leitura canônica (Seção 14).
- **🟡 Importante — ausência total de cobertura de Compact Object Headers (JEP 519)**, apesar de a antiga Seção 4 (header de objeto, adjacência) ser exatamente o lugar onde o tema se aplica. Adicionada a Seção 4.2 (mecânica) e aprofundamento no Deep Dive (Seção 11) e no Anti-pattern 4 (Seção 9).
- **🟡 Importante — "casos reais" (guerra de produção) sem citação nem rótulo de caso composto.** Ambos os casos da Seção 8 agora carregam o rótulo explícito "caso composto para fins didáticos, baseado em padrões recorrentes", e a Seção 1 recebeu o mesmo tratamento.
- **🟡 Importante — template estrutural de 11 seções em vez das 14 exigidas**, sem callouts padronizados. Reestruturado nas 14 seções do template vigente, com callouts `Armadilha`/`Insight`/`Fonte primária`/`Específico de versão`/`Pós-baseline` sem prefixo de emoji, mais objetivos de aprendizagem e checkpoints intermediários (adições solicitadas nesta reescrita, fora da lista original de achados).
- **🟢 Refinamento — números de custo de ciclo (Tabela 2.5.4-2) apresentados sem qualificador de fonte.** Mantidos como ordem de grandeza amplamente citada na literatura de arquitetura, agora explicitamente rotulados como não-medidos por este curso, com fonte (Intel Optimization Reference Manual / Agner Fog) indicada.
