# Módulo 1.3.1 — GC Foundations: Generational Hypothesis e Algoritmos Base

> **Pré-requisitos:** [Módulo 1.2.1 — Mapa da JVM], [Módulo 1.2.2 — Class Loading]
> **Tempo estimado:** 3 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de relatórios com SLO de `p99 < 200 ms` apresentava um comportamento intrigante: a latência média era ótima, a CPU estava confortável, e mesmo assim o alerta de SLO disparava algumas vezes por hora — sempre por poucos segundos, sempre sem correlação com pico de tráfego.

A equipe procurou nos lugares habituais: queries, chamadas externas, contenção de lock. Nada. O que ninguém tinha aberto era o GC log, porque "o GC é automático".

O que o log mostrava era uma pausa `Full GC` de mais de dois segundos, em intervalos regulares. Durante ela, **todas** as threads da aplicação estavam paradas — não lentas, paradas. Uma única dessas pausas basta para violar um SLO de p99 de 200 ms em um serviço com tráfego moderado, e ela não aparece em nenhum profiler de CPU, porque não há CPU sendo consumida pela aplicação: há CPU sendo consumida *pelo* GC, enquanto a aplicação não existe.

O ponto do módulo é que esse diagnóstico levou horas e deveria levar minutos. A informação estava no log desde o começo; faltava o vocabulário para lê-la.

### Por que isso importa

**Tabela 1.3.1-1 — O que degenera sem o modelo**

| Situação | Consequência |
|---|---|
| Full GC não monitorado | Violações de SLO periódicas, invisíveis em métricas de CPU e de aplicação |
| Coletor escolhido por default | Heap grande com coletor errado transforma pausas de ms em pausas de dezenas de segundos |
| Alta frequência de minor GC ignorada | Cada pausa é curta, mas o custo agregado consome throughput sem aparecer em nenhum gráfico |
| Promoção prematura | Old gen enche sem que a aplicação retenha nada — e ninguém entende por quê |
| Tuning por tentativa e erro | Flags copiadas de blog produzem melhora aparente sem mecanismo explicável (Módulo 1.1.1, anti-pattern 5) |

O GC é transversal: por mais otimizado que esteja o código, se o coletor entra em modo patológico, toda a performance colapsa. E, ao contrário da maioria dos subsistemas, ele degrada de forma **não linear** — funciona bem até certo ponto de pressão e depois desmorona.

### Sintomas comuns

- Latência p99 com picos periódicos que não correspondem a picos de carga.
- Throughput que cai gradualmente ao longo de horas e se recupera com restart.
- CPU alta sem trabalho de aplicação correspondente.
- Aplicação que "trava" por segundos, sem log de erro e sem thread bloqueada em lock.

---

## 2. Fundamentos Conceituais

### O problema fundamental

A aplicação aloca continuamente. O GC precisa identificar o que não é mais alcançável e recuperar essa memória — de preferência sem parar a aplicação, e sempre mais rápido do que ela suja o heap.

A palavra-chave é **alcançável**, não "não usado". O GC não sabe se você vai usar um objeto de novo; ele sabe se existe algum caminho de referências que chega até ele a partir de uma raiz. Essa é exatamente a mesma pergunta do class unloading do Módulo 1.2.2 — o que muda é o grafo.

### A hipótese geracional

A observação empírica que sustenta todos os coletores modernos:

> **A esmagadora maioria dos objetos morre muito jovem.**

**Figura 1.3.1-1 — Distribuição típica de tempo de vida**

```
  Objetos  │█
  ainda    │█
  vivos    │██
           │███
           │█████
           │█████████
           │████████████████████
           └──────────────────────────── idade (coletas sobrevividas)
             0   1   2   3   4   5   ...

  A grande maioria dos objetos não sobrevive à primeira coleta:
  buffers, DTOs de requisição, iteradores, strings intermediárias.
```

**A consequência de design é a parte que importa.** Se quase tudo morre jovem, então coletar uma região pequena e recente é um negócio excelente: o custo de uma coleta por cópia é proporcional ao que está **vivo**, não ao tamanho da região varrida. Uma região onde 95% morreu custa quase nada para coletar, por maior que ela seja.

> **Insight:** essa assimetria é a chave para entender todo o resto do módulo — inclusive por que aumentar o Young Gen frequentemente **reduz** o custo total de GC em vez de aumentá-lo. Um Eden maior dá mais tempo para os objetos morrerem antes da coleta, e o que morreu não custa nada para coletar. O caso da Seção 8 é exatamente esse fenômeno ao contrário.

A hipótese **falha** em alguns workloads, e reconhecê-los é parte do diagnóstico: caches grandes, pools de objetos, processamento em lote que retém resultados, e qualquer sistema onde a latência de processamento mantém objetos vivos por muitas coletas (Seção 8).

### Os três algoritmos base

**Tabela 1.3.1-2 — Algoritmos fundamentais**

| Algoritmo | Move objetos? | Fragmentação | Custo dominante |
|---|---|---|---|
| **Mark-Sweep** | Não | Sim — memória livre em blocos dispersos | Varrer o heap inteiro |
| **Mark-Compact** | Sim, compacta | Não | Mover objetos e atualizar todas as referências |
| **Copying** | Sim, copia para o outro semi-espaço | Não | Metade do espaço fica reservada |

Nenhum coletor real usa um só: todos combinam algoritmos por região e por geração.

---

## 3. Base Teórica

### Mark-Sweep

```
MARK — a partir dos GC roots, marca tudo que é alcançável:

  root → A → B → C     (marcados)
         A → D          (marcado)
              E         (inalcançável → morto)

SWEEP — varre o heap; o não marcado vira espaço livre:

  antes:  [VIVO][MORTO][VIVO][MORTO][MORTO][VIVO][MORTO][VIVO]
  depois: [VIVO][livre][VIVO][    livre   ][VIVO][livre][VIVO]
```

O custo do mark é proporcional aos objetos **vivos**; o do sweep, ao **tamanho do heap**. O problema é a fragmentação: pode haver memória livre suficiente no total e ainda assim faltar um bloco contíguo para um array grande.

### Mark-Compact

```
após mark:     [VIVO][MORTO][VIVO][MORTO][MORTO][VIVO][MORTO][VIVO]
após compact:  [VIVO][VIVO ][VIVO][VIVO ][         livre        ]
```

Elimina a fragmentação e devolve a alocação por *bump pointer* — incrementar um ponteiro. O preço é alto: mover um objeto exige encontrar e atualizar **todas** as referências que apontam para ele, o que na prática significa parar o mundo. É o algoritmo do old gen no Serial e no Parallel.

### Copying (semi-espaço)

```
From (em uso):  [VIVO][MORTO][VIVO][VIVO][MORTO][VIVO]

  1. identifica os vivos
  2. copia SÓ os vivos para o To, em sequência
  3. troca os papéis de From e To
  4. o From antigo é liberado inteiro, resetando um ponteiro

To (após):      [VIVO][VIVO][VIVO][VIVO][      livre      ]
```

> **Insight:** o copying é o algoritmo que torna a hipótese geracional lucrativa, porque seu custo é proporcional ao que **sobrevive**, e não ao que foi alocado. Coletar um Eden de 1 GB em que 99% morreu custa aproximadamente o mesmo que coletar um Eden de 100 MB em que 99% morreu. É por isso que os survivors e o Eden usam copying, e é por isso que "alocar muito" não é, por si só, um problema — o problema é **sobreviver** muito.

O custo é reservar espaço para a cópia. Nos survivor spaces isso é aceitável, porque eles são pequenos.

### Reference counting — e por que não

Cada objeto guarda um contador; ao chegar a zero, é liberado imediatamente. **O HotSpot não usa isso**, por dois motivos: ciclos de referência (`A→B→A`, ambos com contador 1 e ambos inalcançáveis) nunca chegariam a zero, e manter o contador exige uma escrita a cada atribuição de referência — caro em código concorrente. `WeakReference`, `SoftReference` e `PhantomReference` são complementos ao tracing GC, não contagem de referências.

### Os coletores do HotSpot no baseline 25

**Tabela 1.3.1-3 — Coletores disponíveis no OpenJDK 25**

| Coletor | Young | Old | Perfil de pausa | Status no 25 |
|---|---|---|---|---|
| **Serial** | Copying | Mark-Compact | STW, 1 thread; proporcional ao heap vivo | Disponível; ergonomia o escolhe em máquinas pequenas |
| **Parallel** | Copying paralelo | Mark-Compact paralelo | STW, N threads; Full GC proporcional ao heap | Disponível; melhor throughput bruto em batch |
| **G1** | Copying por regiões | Concurrent marking + Mixed GC | Alvo configurável (`MaxGCPauseMillis`, default **200 ms**) | **Default desde o JDK 9** |
| **ZGC** | Concorrente | Compactação concorrente | **Sub-milissegundo, independente do tamanho do heap** | **Generacional por definição** — JEP 439 (21), default via JEP 474 (23), modo não-generacional **removido** pela JEP 490 (24) |
| **Shenandoah** | Concorrente | Compactação concorrente | Baixo milissegundo, independente do heap | **Generacional product no 25** (JEP 521); experimental no 24 (JEP 404) |
| **Epsilon** | — | — | Nenhuma (não coleta) | Para benchmarking e processos de vida curta |

> **Específico de versão (JDK 25):** duas afirmações muito repetidas em material de 2021–2023 estão obsoletas. **Não existe mais `-XX:+ZGenerational`** — o modo não-generacional foi removido no JDK 24 e `-XX:+UseZGC` já entrega o coletor generacional; a flag antiga não tem função. E **Shenandoah não é mais single-generation**: o modo generacional virou product no 25. Qualquer comparativo de coletores herdado de antes do JDK 23 precisa ser refeito.

> **Armadilha:** a coluna de pausa é a mais mal interpretada da tabela. Pausas sub-milissegundo do ZGC **não** significam que ele é sempre a escolha certa: ele paga esse resultado com barreiras em leitura e escrita (Módulo 1.2.1, §11) e com CPU concorrente que compete com a aplicação. Em um job batch sem SLO de latência, o Parallel entrega mais trabalho por hora. Pausa curta é um requisito, não uma virtude universal.

### O ciclo do Young Gen

```
1. Objetos novos são alocados no Eden, via TLAB
2. Eden enche → coleta da young (stop-the-world)
3. Vivos do Eden e do survivor "From" são copiados para o "To"
4. Quem passou de MaxTenuringThreshold (default 15) é promovido ao Old
5. Eden e o From antigo são liberados de uma vez, resetando ponteiros
6. From e To trocam de papel
```

A duração depende de **quanto sobreviveu**, não de quanto foi alocado — consequência direta do copying.

### O ciclo do Old Gen

Quando o old gen enche, as opções variam por coletor. No G1, o caminho normal é o **Mixed GC**: após a marcação concorrente, o coletor sabe quais regiões old têm mais lixo e coleta as regiões young mais um subconjunto das old mais lucrativas, respeitando o alvo de pausa.

O **Full GC** é o caminho de exceção — coleta tudo, parando o mundo, com custo proporcional ao heap. No G1 ele é um *fallback*, sinal de que algo deu errado antes.

```
No GC log, os três casos:
  Pause Young (Normal)           → coleta da young
  Pause Young (Mixed)            → young + algumas regiões old
  Pause Full                     → fallback; deve ser zero em produção saudável
```

---

## 4. Funcionamento na JVM

### Do TLAB ao GC

```
Thread X executa new Pedido()
  → TLAB da thread X: incrementa o ponteiro de topo (sem sincronização)
  → o TLAB acabou?
       não → devolve a referência
       sim → pede um novo TLAB ao Eden
              → o Eden acabou?
                   não → novo TLAB, devolve a referência
                   sim → dispara a coleta da young
```

O caminho rápido é um incremento de ponteiro — poucos nanossegundos, na ordem de grandeza de um acesso a L1. Como visto no Módulo 1.2.1, **o custo da alocação não está na alocação**: está na coleta futura do que foi alocado, e essa coleta só cobra pelo que sobreviveu.

### Write barrier e card table

Um coletor geracional enfrenta um problema: se um objeto na old referencia um objeto na young, coletar só a young exigiria descobrir essa referência — e varrer a old inteira anularia todo o ganho.

A solução clássica é a **card table**, alimentada por um **write barrier** que o JIT insere em toda escrita de referência:

```
O heap é dividido em cards de 512 bytes; a card table tem um byte por card.

  objetoOld.campo = objetoYoung
    → cardTable[endereço(objetoOld) >> 9] = DIRTY      // 2^9 = 512

Na coleta da young:
    → varre apenas os cards DIRTY da old
    → as referências encontradas entram como raízes adicionais
```

> **Armadilha:** o esquema acima é o do Serial e do Parallel. O **G1**, que é o default, usa um mecanismo bem mais caro: um *pre-barrier* SATB para a marcação concorrente **mais** um *post-barrier* que enfileira cards sujos para processamento parcialmente concorrente. É um dos motivos pelos quais o Parallel ainda ganha do G1 em throughput bruto. O ZGC generacional usa store barriers com a mesma finalidade (Módulo 1.2.1, §11). O mecanismo completo é assunto do Módulo 2.3.1 — aqui o que importa reter é que **escrever uma referência nunca é só escrever uma referência**.

### Safepoints: como o stop-the-world acontece

Para uma coleta STW, todas as threads da aplicação precisam parar em um ponto onde a JVM consegue enumerar as referências com segurança.

```
1. A JVM sinaliza que um safepoint é necessário
2. Cada thread verifica isso nos safepoint polls que o JIT inseriu
   (retornos de método, backedges de loop)
3. Ao chegar em um poll, a thread para e espera
4. Quando a ÚLTIMA thread parou → o GC começa
5. GC termina → todas retomam
```

```
Linha do tempo de uma coleta:
  t=0     JVM pede o safepoint
  t=2ms   a última thread chega  ← Time-To-SafePoint (TTSP)
  t=2ms   o GC começa
  t=18ms  o GC termina, as threads retomam

  O log reporta "16ms" — de t=2 a t=18.
  A aplicação sentiu 18ms.
```

> **Insight:** o **TTSP não entra na pausa reportada no GC log**. Se um relatório de incidente mostra pausas de 16 ms e os clientes reclamam de 200 ms, o TTSP é a primeira hipótese — e ele fica alto quando alguma thread está presa em um loop sem poll de safepoint, exatamente o mecanismo do safepoint bias do Módulo 1.1.1, §11. Investigue com `-Xlog:safepoint`.

### GC roots

**Tabela 1.3.1-4 — De onde parte a marcação**

| Raiz | O que é | Exemplo |
|---|---|---|
| Stacks de threads | Locais e parâmetros de todos os frames ativos | `Pedido p = new Pedido()` em método em execução |
| Campos estáticos | Estáticos de classes carregadas | `static Cache INSTANCE` |
| Referências JNI | Mantidas por código nativo | `NewGlobalRef()` |
| ClassLoaders vivos | As classes que eles definiram | Tudo do App ClassLoader (Módulo 1.2.2) |
| Monitores em uso | Objetos servindo de lock | `synchronized (obj)` em execução |

### G1: regiões e Mixed GC

O G1 divide o heap em regiões de tamanho uniforme, calculado no startup para totalizar cerca de 2.048 regiões (entre 1 MB e 32 MB).

```
Heap de 16 GB com regiões de 8 MB = 2.048 regiões:

  [Eden][Eden][Eden][ S ][ S ][Old][Old][ Humongous ][Old][livre]
  [Eden][livre][Old][Old][livre][Old][livre][        ][livre][livre]

  O tipo de cada região é dinâmico e muda entre ciclos.
```

**Mixed GC:** depois da marcação concorrente, o G1 sabe quanto lixo cada região old contém e escolhe as mais lucrativas para coletar junto com as young — mantendo a pausa dentro do alvo. É o que evita que o old gen precise de um Full GC.

**Humongous objects:** objetos maiores que metade de uma região são alocados direto em regiões contíguas do old gen. Não passam pelo Eden, não se beneficiam da coleta frequente, e exigem **contiguidade** — que a fragmentação pode negar (Módulo 1.2.1, §11).

### Marcação concorrente no G1

**Tabela 1.3.1-5 — Fases do ciclo de marcação (nomes como aparecem no log)**

| Fase no log | Pausa? | O que faz |
|---|---|---|
| `Pause Young (Concurrent Start)` | STW curta | Marca as raízes, aproveitando uma coleta da young |
| `Concurrent Mark` | Concorrente | Percorre o grafo de objetos vivos |
| `Pause Remark` | STW curta | Finaliza a marcação, processando o snapshot SATB |
| `Pause Cleanup` | STW curta | Identifica regiões inteiramente vazias, recuperadas de imediato |

> **Específico de versão:** o nome "Initial Mark", comum em material anterior ao JDK 9, **não aparece** no unified logging — a fase correspondente é `Pause Young (Concurrent Start)`. Procurar por "Initial Mark" em um log moderno não retorna nada.

O custo não desaparece: ele é trocado por overhead contínuo de CPU nas threads concorrentes de GC. É um trade-off explícito de latência contra throughput.

---

## 5. Ferramentas e Instrumentação

### Habilitando o GC log

```bash
java \
  -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
  -jar app.jar
```

```
gc*                    todos os subsistemas de GC
file=gc.log            arquivo de saída
filecount/filesize     rotação — sem isso, o log cresce sem limite
time,uptime            wall-clock e tempo desde o start (use os dois)
level,tags             severidade e origem da linha
```

> **Insight:** inclua sempre `uptime` junto de `time`. O wall-clock correlaciona com incidentes e dashboards; o uptime revela padrões que dependem do tempo de execução do processo — degradação progressiva, aquecimento, e o efeito de restart que enganou a investigação do Módulo 1.1.1.

### Lendo uma linha

```
[2026-07-20T10:42:33.456+0000][5.234s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 234M->178M(512M) 12.345ms
                                                  │      │                    │                     │              │
                                                  │      │                    │                     │              └ duração da pausa
                                                  │      │                    │                     └ heap antes→depois(máximo)
                                                  │      │                    └ causa
                                                  │      └ tipo da coleta
                                                  └ número sequencial da coleta
```

O campo mais informativo é a **causa** entre parênteses: `G1 Evacuation Pause` é rotina; `G1 Evacuation Failure`, `Metadata GC Threshold`, `GCLocker Initiated GC` e `System.gc()` cada um aponta para um diagnóstico diferente.

### JFR

```bash
jcmd <PID> JFR.start duration=60s settings=profile filename=/tmp/gc.jfr

jfr print --events jdk.GarbageCollection /tmp/gc.jfr      # tipo, duração, causa
jfr print --events jdk.GCHeapSummary /tmp/gc.jfr          # heap antes/depois
jfr print --events jdk.GCPhasePause /tmp/gc.jfr           # fases individuais
jfr print --events jdk.ObjectAllocationSample /tmp/gc.jfr # quem aloca
```

> **Específico de versão (JDK 16+):** para descobrir os maiores alocadores, use **`jdk.ObjectAllocationSample`**, habilitado por default. Os eventos antigos `jdk.ObjectAllocationInNewTLAB` e `jdk.ObjectAllocationOutsideTLAB` continuam existindo mas estão **desabilitados por default** desde o JDK 16 (JDK-8257602) — pedi-los em uma gravação `profile` retorna vazio.

### Calculando o GC overhead

O indicador mais direto de saúde é a fração do tempo gasta em pausa. O script abaixo usa apenas awk POSIX:

```bash
awk '
  /Pause/ && match($0, /[0-9]+\.[0-9]+ms/) {
    total += substr($0, RSTART, RLENGTH - 2)
    n++
  }
  END {
    if (n == 0) { print "nenhuma pausa encontrada"; exit }
    printf "pausas: %d | total: %.1f ms | media: %.2f ms\n", n, total, total / n
  }
' gc.log
```

> **Armadilha:** a forma `match($0, /regex/, array)` de três argumentos, comum em exemplos na internet, é **extensão do GNU awk**. No awk padrão do macOS e do BSD ela falha silenciosamente e o total sai zero — dando a impressão de um sistema saudável. O script acima usa `RSTART`/`RLENGTH`, que são POSIX.

---

## 6. Metodologia Prática

### Métricas essenciais

**Tabela 1.3.1-6 — O que medir**

| Métrica | Como obter | Referência |
|---|---|---|
| GC overhead | tempo total em pausa ÷ uptime | abaixo de alguns por cento |
| Frequência de Full GC | `grep -c "Pause Full" gc.log` | **zero** em produção saudável |
| Distribuição de pausa | histograma das durações, não a média | p99 dentro do orçamento do SLO |
| Causa predominante | campo entre parênteses no log | rotina vs. patologia |

> **Insight:** repare que "duração média de pausa" não está na tabela. Pausas de GC são o exemplo canônico de distribuição de cauda pesada do Módulo 1.1.2 — a média é dominada pelas coletas rotineiras e esconde exatamente o Full GC ocasional que quebra o SLO. Meça a distribuição.

### Escolhendo o coletor

```
O SLO de latência é apertado (p99 na casa de poucos ms)?
  → ZGC (generacional por definição no baseline) ou Shenandoah
  → -XX:+UseZGC   /   -XX:+UseShenandoahGC

É batch/ETL, throughput importa mais que latência?
  → Parallel
  → -XX:+UseParallelGC

Caso geral, serviço com SLO na casa de dezenas ou centenas de ms?
  → G1 (default — não precisa de flag)
```

A decisão real quase nunca é "qual é o melhor", e sim **qual restrição domina**. Se o seu SLO é de throughput e você escolheu um coletor de baixa latência, pagou barreiras e CPU concorrente por uma propriedade que não usa.

### Flags de baseline

```bash
java \
  -Xms4g -Xmx4g \                                     # heap fixo (Módulo 1.2.1)
  -XX:MaxGCPauseMillis=200 \                          # alvo, NÃO garantia
  -Xlog:gc*:file=gc.log:time,uptime,tags:filecount=5,filesize=20m \
  -jar app.jar
```

Não há `-XX:+UseG1GC` porque ele é o default, e não há `G1HeapRegionSize` porque a ergonomia calcula um valor adequado — fixá-lo sem medir é tuning por superstição.

### Um procedimento de diagnóstico

```
Suspeita de problema de GC
│
├── 1. Existe Full GC?           grep -c "Pause Full" gc.log
│      → se > 0, essa é a investigação. Vá para a causa.
│
├── 2. Qual o GC overhead?       (script da Seção 5)
│      → alto com pausas curtas = frequência, não duração
│
├── 3. Qual a causa predominante?
│      Evacuation Failure  → old gen saturado
│      Metadata GC Threshold → Metaspace (Módulo 1.2.2)
│      GCLocker            → seção crítica JNI (Seção 11)
│      System.gc()         → alguém está chamando explicitamente
│
├── 4. A pausa reportada bate com a sentida pela aplicação?
│      → se não, investigue TTSP com -Xlog:safepoint
│
└── 5. Só então mude UMA flag e meça de novo (Módulo 1.1.1)
```

---

## 7. Hands-on / Laboratório

### Objetivo

Gerar pressão de GC controlada, ler o log resultante, calcular o overhead e comparar coletores no mesmo workload.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos
RAM:      mínimo 2 GB disponíveis
Tempo:    ~3 min por execução + 60 min de análise
```

Reaproveite o projeto do laboratório 1.1.1 (`pom.xml`, `Dockerfile` e o artefato `target/benchmarks.jar` já existem). Crie o arquivo abaixo em `src/main/java/lab/`.

**Listing 1.3.1-1 — `src/main/java/lab/GCPressureDemo.java`**

```java
package lab;

import java.util.ArrayList;
import java.util.List;

public class GCPressureDemo {

    /**
     * Anel de referências: garante que as alocações de vida curta ESCAPAM.
     * Sem isto, o JIT pode eliminá-las por escape analysis e o laboratório
     * mede um workload que não existe (ver Módulo 1.4.2).
     */
    static final byte[][] ring = new byte[256][];
    static int ringIndex = 0;

    /** Cache simulado: objetos de vida longa, que vão para o old gen. */
    static final List<byte[]> cache = new ArrayList<>();

    public static void main(String[] args) throws Exception {
        long fimEm = System.nanoTime() + 120_000_000_000L;   // 2 minutos
        long inicio = System.nanoTime();
        long proximaAdicao = inicio;
        int ciclos = 0;

        System.out.println("Gerando pressão de GC por 2 minutos.");
        System.out.println("Acompanhe o log em outra janela.\n");

        while (System.nanoTime() < fimEm) {
            // Pressão de young gen: muitos objetos pequenos e efêmeros.
            for (int i = 0; i < 2_000; i++) {
                ring[ringIndex++ & 255] = new byte[1024];
            }
            ciclos++;

            // A cada 10 s, retém 40 MB — pressão de old gen.
            long agora = System.nanoTime();
            if (agora >= proximaAdicao) {
                proximaAdicao = agora + 10_000_000_000L;
                cache.add(new byte[40 * 1024 * 1024]);
                System.out.printf("[%5.1fs] cache: %d objetos (~%d MB)%n",
                    (agora - inicio) / 1e9, cache.size(), cache.size() * 40);

                if (cache.size() >= 6) {
                    cache.clear();
                    System.out.printf("[%5.1fs] cache expirado — 240 MB liberados%n",
                        (agora - inicio) / 1e9);
                }
            }
        }

        System.out.printf("%nFim. %d ciclos de alocação (~%d MB efêmeros).%n",
            ciclos, (long) ciclos * 2_000 * 1024 / (1024 * 1024));
    }
}
```

### Execução

```bash
mvn clean package -q

# G1 (default)
java -Xms256m -Xmx512m \
     -Xlog:gc*:file=/tmp/gc-g1.log:time,uptime,tags \
     -cp target/benchmarks.jar lab.GCPressureDemo

# ZGC — mesmo workload, mesmo heap
java -Xms256m -Xmx512m -XX:+UseZGC \
     -Xlog:gc*:file=/tmp/gc-zgc.log:time,uptime,tags \
     -cp target/benchmarks.jar lab.GCPressureDemo

# Parallel — para ver o outro extremo do trade-off
java -Xms256m -Xmx512m -XX:+UseParallelGC \
     -Xlog:gc*:file=/tmp/gc-par.log:time,uptime,tags \
     -cp target/benchmarks.jar lab.GCPressureDemo
```

Em container:

```bash
docker run --rm --cpus=4 --memory=2g -v "$PWD/out:/out" \
    --entrypoint java lab-1.1.1 \
    -Xms256m -Xmx512m -Xlog:gc*:file=/out/gc-g1.log:time,uptime,tags \
    -cp target/benchmarks.jar lab.GCPressureDemo
```

### Análise

```bash
for f in /tmp/gc-g1.log /tmp/gc-zgc.log /tmp/gc-par.log; do
  echo "=== $f ==="
  echo -n "Full GC: "; grep -c "Pause Full" "$f"
  awk '/Pause/ && match($0, /[0-9]+\.[0-9]+ms/) {
         t += substr($0, RSTART, RLENGTH-2); n++
         d = substr($0, RSTART, RLENGTH-2); if (d > max) max = d
       }
       END { printf "pausas: %d | total: %.1f ms | maior: %.1f ms\n", n, t, max }' "$f"
done
```

### O que esperar

Números absolutos dependem do seu hardware — o que importa é a **forma** do resultado:

- O G1 deve mostrar muitas pausas curtas de young e, dependendo da pressão, alguma pausa `Mixed` ou `Full`.
- O ZGC deve mostrar pausas drasticamente menores, e o custo aparece em outro lugar: CPU consumida pelas threads concorrentes.
- O Parallel deve mostrar as pausas mais longas e, provavelmente, o **menor tempo total de execução dos três** — que é exatamente o trade-off da Tabela 1.3.1-3.

> **Medido:** os números são o que **você** vai obter, não medições pré-colhidas. Anote os seus três resultados lado a lado: eles são o primeiro baseline de GC do curso, e o Módulo 1.3.2 vai usá-los.

### Perguntas para responder

1. Qual é o GC overhead de cada coletor neste workload?
2. Em qual momento (uptime) as pausas maiores acontecem, e o que estava ocorrendo na aplicação?
3. O coletor com as menores pausas foi também o que terminou mais rápido? O que isso diz?
4. Aumente `-Xmx` para 1 GB e repita com o G1. As pausas ficaram mais longas ou mais curtas — e por quê?

A pergunta 4 é a mais importante: ela testa se você internalizou que o custo do copying é proporcional ao que **sobrevive**.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### Full GC periódico causado por expiração de cache

*Sistema: API de relatórios, heap de 16 GB, G1 com configuração default.*

O sintoma: todas as requisições travavam por cerca de dois segundos, em intervalos regulares de trinta minutos.

```bash
grep "Pause Full" gc.log
# GC(891)  Pause Full (G1 Evacuation Failure) 14.2G->7.1G(16G) ~2100ms
# GC(1247) Pause Full (G1 Evacuation Failure) 14.1G->7.0G(16G) ~2090ms
```

`G1 Evacuation Failure` significa que o G1 tentou copiar objetos para regiões livres e **não encontrou espaço**. Sem para onde evacuar, ele recorre ao Full GC — que compacta tudo, parando o mundo.

A periodicidade de trinta minutos apontou a causa antes de qualquer outra análise: um cache com TTL de trinta minutos expirava por inteiro e era regenerado de uma vez, produzindo um pico de alocação sobre um old gen já quase cheio.

> **Insight:** é o mesmo raciocínio do Módulo 1.1.2 — **o período de um sintoma tem mais poder diagnóstico que sua amplitude**. Trinta minutos é um número de configuração, não de física.

**Correção em duas camadas:** aleatorizar o TTL para dispersar a expiração (eliminando o pico sincronizado) e reavaliar o coletor, já que um heap de 16 GB com requisito de latência é território de ZGC.

### Pausas de young dez vezes maiores que o esperado

*Sistema: serviço REST, heap de 1 GB, G1, dependência externa lenta.*

As pausas de young estavam uma ordem de grandeza acima do esperado para um heap desse tamanho. A quebra por fases mostrou onde:

```bash
-Xlog:gc+phases=debug:file=gc-phases.log
# GC(123) Pre Evacuate Collection Set:   ~0,2 ms
# GC(123) Evacuate Collection Set:     ~187   ms   ← domina
# GC(123) Post Evacuate Collection Set:  ~1,1 ms
```

A evacuação domina quando há **muito objeto vivo para copiar** — e o custo do copying é proporcional ao que sobrevive.

**Causa raiz.** As requisições dependiam de uma chamada externa lenta. Cada requisição em voo mantinha seu grafo de objetos vivo durante toda essa espera, e o Eden enchia várias vezes dentro da duração de uma única requisição. Objetos que deveriam morrer no Eden sobreviviam a coletas sucessivas, enchiam os survivors, e acabavam **promovidos prematuramente** para o old gen — que passou a encher sem que a aplicação retivesse nada de fato.

> **Insight:** a Lei de Little explica a magnitude. Por `N = λ × R` (Módulo 1.1.3), quanto maior a latência `R`, maior o número de requisições em voo — e cada uma delas mantém vivo o seu grafo de objetos. **Latência downstream alta se converte diretamente em mais dados vivos na young generation**, e portanto em coletas mais caras. A degradação do GC era sintoma da lentidão externa, não causa.

**Correção:** aumentar a young generation, para que as requisições tenham tempo de terminar antes de a coleta acontecer — objetos que morrem no Eden custam zero. É a hipótese geracional sendo restaurada: ela não estava errada, estava sendo violada pela latência.

**Lição metodológica:** a primeira hipótese da equipe foi "o GC está lento". A hipótese correta era "o GC está caro porque há muito objeto vivo, e há muito objeto vivo porque o downstream está lento". Tunar o GC teria mascarado a causa.

---

## 9. Anti-patterns

### Anti-pattern 1 — Não olhar o GC log

O log tem a resposta antes de qualquer profiler, é barato de habilitar e custa menos de um por cento em produção. Não habilitá-lo é escolher investigar às cegas.

```bash
grep -c "Pause Full" gc.log   # zero é o número esperado em produção saudável
```

### Anti-pattern 2 — Heap grande com coletor errado

Em coletores que compactam parando o mundo, a pausa de Full GC cresce com o tamanho do heap. Um heap de dezenas de GB com Parallel pode produzir pausas de dezenas de segundos. Heaps grandes com requisito de latência exigem ZGC ou Shenandoah, cujas pausas **não dependem do tamanho do heap**.

### Anti-pattern 3 — Olhar só a duração da pausa, nunca a frequência

Pausas curtas e muito frequentes consomem throughput sem violar nenhum limite individual. Cem pausas de 20 ms por minuto são dois segundos por minuto de aplicação parada — mais de 3% do tempo, e nenhuma delas dispara um alerta baseado em duração.

### Anti-pattern 4 — Tratar `MaxGCPauseMillis` como garantia

É um **alvo**. O G1 ajusta o tamanho da young para tentar cumpri-lo, mas não pode honrá-lo diante de humongous allocations, evacuation failure ou old gen saturado.

E há o efeito contraintuitivo: **reduzir `MaxGCPauseMillis` reduz a young generation**, produzindo coletas mais frequentes e possivelmente mais promoção prematura. Para throughput com G1, o ajuste costuma ser *aumentar* o alvo, não diminuir (Seção 11).

### Anti-pattern 5 — Heap variável em produção

```bash
# ❌ -Xms512m -Xmx8g
#    Cada expansão custa commit de memória e zeroing, e o comportamento
#    do GC muda conforme o heap cresce — sua medição de ontem não vale hoje.

# ✅ -Xms4g -Xmx4g
```

### Anti-pattern 6 — Tunar o GC para consertar um problema que não é de GC

O caso 2 da Seção 8 é o exemplo: o GC estava caro porque o downstream estava lento. Antes de tocar em qualquer flag, confirme que a causa é o coletor — e não algo a montante que está produzindo objetos vivos demais.

---

## 10. Checklist Operacional

### Configuração

- [ ] Heap fixo: `-Xms` = `-Xmx`
- [ ] GC log habilitado **com rotação** (`filecount`/`filesize`) e com `time` **e** `uptime`
- [ ] Coletor escolhido a partir do requisito dominante (latência vs. throughput), não por default
- [ ] `MaxGCPauseMillis` derivado do SLO, com a consciência de que é alvo e não garantia
- [ ] Nenhuma flag de tuning copiada sem um mecanismo que a justifique

### Monitoramento

- [ ] Alerta para qualquer `Pause Full` em produção
- [ ] GC overhead calculado e monitorado, não apenas a duração das pausas
- [ ] Distribuição de pausas (p99), não a média
- [ ] GC logs retidos tempo suficiente para correlacionar com incidentes
- [ ] Métricas por coletor expostas via JMX ou Micrometer

### Diagnóstico

- [ ] Contar Full GCs e identificar a **causa** de cada um
- [ ] Calcular o GC overhead com awk POSIX (Seção 5)
- [ ] Conferir se a pausa reportada bate com a sentida pela aplicação; se não, investigar TTSP com `-Xlog:safepoint`
- [ ] Procurar humongous allocations: `grep -i humongous gc.log`
- [ ] Verificar `Metadata GC Threshold` como causa — se aparecer, o problema é Metaspace (Módulo 1.2.2)
- [ ] Antes de tunar: confirmar que o problema é do GC e não algo a montante gerando objetos vivos demais

---

## 11. Deep Dive

### Promotion failure e evacuation failure

Dois nomes para variações do mesmo problema de fundo — o old gen não tem espaço:

- **Promotion failure** (Serial, Parallel): objetos promovidos da young não cabem na old. Dispara Full GC.
- **Evacuation failure** (G1): não há regiões livres para receber os objetos evacuados. O G1 recorre ao Full GC como fallback.

Em ambos, aumentar o heap é paliativo. A pergunta é **por que a old encheu**: leak, cache sem limite, ou promoção prematura como no caso 2 da Seção 8.

### SoftReference e a heurística de limpeza

`SoftReference` só é limpa sob pressão de memória, segundo uma política baseada em tempo desde o último acesso forte:

```
Uma soft reference é limpa quando fica sem acesso por mais de
    (MB livres no heap) × SoftRefLRUPolicyMSPerMB   milissegundos

-XX:SoftRefLRUPolicyMSPerMB tem default 1000.
Com 500 MB livres: ~500.000 ms, ou cerca de 500 segundos de sobrevida.
```

> **Armadilha:** a consequência é que caches baseados em `SoftReference` são **mais agressivos justamente quando o heap está apertado** — que é quando o cache seria mais útil. Pior, a limpeza tende a acontecer em bloco, produzindo uma avalanche de misses no momento de maior pressão. Para caches de produção, prefira limites explícitos de tamanho (Caffeine e similares) a `SoftReference`.

### Finalização

Um objeto com `finalize()` sobrescrito não é coletado quando morre: entra em uma fila, o `FinalizerThread` executa o método, e só na coleta **seguinte** a memória é recuperada. Isso dobra o tempo de vida do objeto e cria uma fila que pode crescer sem controle.

> **Específico de versão (JDK 18+):** a **JEP 421** depreciou a finalização **para remoção** e adicionou `--finalization=disabled`, que permite desligá-la e verificar se a aplicação depende dela. `Object.finalize()` já estava depreciado desde o JDK 9. Use `java.lang.ref.Cleaner`, `try-with-resources` ou `Arena` da FFM (Módulo 1.2.1) para liberação determinística.

### String deduplication no G1

O G1 pode detectar `String`s com conteúdo idêntico e fazê-las compartilhar o mesmo array interno.

```bash
java -XX:+UseStringDeduplication -Xlog:stringdedup*=debug -jar app.jar

# Confirme o default no SEU runtime:
java -XX:+PrintFlagsFinal -version | grep -i UseStringDeduplication
```

> **Específico de versão:** `-XX:+PrintStringDeduplicationStatistics` foi **removida** na migração para unified logging — as estatísticas hoje saem por `-Xlog:stringdedup*`. `[verificar: o default de UseStringDeduplication no JDK 25 — a documentação Oracle indica desabilitado, mas há publicações recentes afirmando que passou a ser habilitado por default com G1. Confirme com PrintFlagsFinal no seu runtime antes de assumir qualquer um dos dois.]`

O ganho depende inteiramente do workload: aplicações que processam muitos documentos com campos repetidos ganham bastante; aplicações com strings majoritariamente únicas não ganham nada e ainda pagam o trabalho extra durante a marcação.

### Adaptive sizing: como o G1 ajusta a young

O G1 dimensiona a young dinamicamente entre `G1NewSizePercent` (default 5%) e `G1MaxNewSizePercent` (default 60%) do heap, mirando `MaxGCPauseMillis`:

```
pausa acima do alvo  → REDUZ a young (menos para evacuar por coleta)
pausa abaixo do alvo → AUMENTA a young (menos coletas, mais throughput)
```

> **Insight:** daí o efeito contraintuitivo mais importante do tuning de G1. Definir `MaxGCPauseMillis=50` não torna o sistema mais rápido — ele encolhe a young, aumenta a frequência de coletas e reduz o tempo que os objetos têm para morrer no Eden, o que pode **aumentar a promoção prematura** e piorar o comportamento do old gen. Para throughput, aumente o alvo.

### GCLocker e código nativo

Quando código nativo prende um array via `GetPrimitiveArrayCritical`, o GC não pode mover aquele objeto. Se uma coleta for necessária nesse intervalo, ela **espera** o fim da seção crítica:

```bash
grep -i gclocker gc.log
```

Seções críticas longas atrasam coletas e acumulam pressão de alocação, produzindo pausas maiores quando o GC finalmente roda. É mais um argumento para a FFM API sobre JNI (Módulo 1.2.1, §3).

---

## 12. Exercícios

### Básico

**B1 — Contando e medindo**

Execute o `GCPressureDemo` com G1 e `-Xmx512m`. Quantas pausas de young ocorreram? Qual o GC overhead do período? Use o script da Seção 5.

**B2 — Provocando o Full GC**

Modifique o cache do lab para reter blocos maiores (por exemplo 150 MB) mantendo `-Xmx512m`. Um `Pause Full` aparece? Qual é a **causa** reportada entre parênteses, e o que ela significa?

**B3 — Três coletores**

Rode a mesma carga com Serial, Parallel e G1. Registre a maior pausa e o tempo total de execução de cada um. Qual teve as menores pausas? Qual terminou mais rápido? Por que não é o mesmo?

---

### Intermediário

**I1 — Qual fase domina**

Com `-Xlog:gc+phases=debug`, descubra qual fase da coleta de young consome mais tempo na sua execução. Por que essa fase domina, e o que aconteceria com ela se você dobrasse o Eden?

**I2 — O trade-off do alvo de pausa**

Rode com `-XX:MaxGCPauseMillis=50` e depois com `500`. Compare frequência de coletas, pausa p99 e tempo total. O resultado bate com sua intuição inicial? Explique com o mecanismo da Seção 11.

**I3 — Metaspace no GC log**

Reproduza o `LeakSimulator` do Módulo 1.2.2 com `-Xlog:gc*` habilitado e `-XX:MaxMetaspaceSize=64m`. Alguma coleta aparece com causa `Metadata GC Threshold`? Por que o GC do **heap** é acionado por pressão no **Metaspace**?

---

### Avançado

**A1 — Custo de alocação por tamanho**

Escreva um benchmark JMH comparando alocação de objetos de 100 bytes, de 500 KB e de 5 MB (humongous com regiões pequenas). Use `-prof gc`. Reporte ns/op e taxa de alocação, e explique as diferenças pelo caminho de alocação de cada faixa.

**A2 — Quem aloca**

Com `jdk.ObjectAllocationSample`, identifique os maiores alocadores de uma aplicação sob carga por 60 segundos. Para os três primeiros, proponha uma redução — e diga como você **validaria** que ela funcionou.

**A3 — O custo do write barrier**

Meça o overhead do write barrier comparando um benchmark com muitas escritas de referência sob G1 e sob Epsilon. Que cuidados o benchmark precisa ter para que a comparação seja honesta, e por que Epsilon impõe uma restrição severa ao desenho do teste?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** O procedimento é `grep -c "Pause Young" gc.log` para a contagem e o script awk da Seção 5 para o total. O **GC overhead** é `tempo total em pausa ÷ uptime` — extraia o uptime da última linha do log, já que ele está no prefixo de cada entrada (é por isso que a Seção 5 insiste em incluir `uptime` no formato). Valores absolutos variam com o hardware; o que se espera nesta carga é overhead baixo, na casa de poucos por cento, com dezenas a centenas de pausas curtas. Se o seu overhead passar de dez por cento, a carga sintética está mais agressiva que o hardware suporta — reduza o laço interno.

**B2:** Com blocos de 150 MB em um heap de 512 MB, o cache sozinho ocupa a maior parte do heap depois de três adições, e a evacuação passa a não encontrar regiões livres. A causa esperada é **`G1 Evacuation Failure`** — o G1 tentou copiar objetos para regiões livres, não encontrou espaço, e recorreu ao Full GC como fallback. Pode aparecer também `Allocation Failure` ou, em heaps muito apertados, blocos de 150 MB podem ser tratados como **humongous** (se maiores que metade da região, o que depende do `G1HeapRegionSize` calculado), exigindo regiões contíguas — o que agrava o problema. A leitura correta não é "o Full GC é o problema": é que o Full GC é o **sintoma** de um old gen que não tem para onde crescer.

**B3:** *Menores pausas:* G1, por coletar incrementalmente por regiões e respeitar um alvo. *Termina mais rápido:* provavelmente Parallel. Não é o mesmo coletor porque **latência e throughput são objetivos em conflito**. O Parallel usa todas as threads disponíveis para coletar de uma vez, sem trabalho concorrente, sem barreiras caras e sem o overhead de gerenciar regiões — o que maximiza trabalho útil por unidade de tempo, ao custo de parar o mundo por mais tempo de cada vez. O G1 e o ZGC distribuem esse mesmo custo ao longo da execução, em fatias menores, e pagam por isso com barreiras e CPU concorrente. O Serial fica atrás dos dois em heap multi-core, porque coleta com uma thread só. A conclusão prática é a da Tabela 1.3.1-3: pausa curta não é uma virtude absoluta, é um requisito que se compra com throughput.

**I1:** A fase dominante é a **evacuação** (`Evacuate Collection Set`), porque é onde os objetos vivos são efetivamente copiados — e o custo do copying é proporcional ao **volume de dados vivos**, não ao tamanho da região. *Se você dobrasse o Eden:* cada coleta ficaria mais espaçada, dando mais tempo para os objetos morrerem antes dela. Como a fração que sobrevive tende a cair, o volume vivo por coleta pode **não** dobrar — pode até diminuir. O resultado típico é menos coletas, cada uma com pausa semelhante ou menor, e overhead total menor. Esse é o motivo pelo qual "aumentar o Young Gen" é uma das poucas intervenções de GC que melhora latência e throughput ao mesmo tempo, quando há memória disponível para isso.

**I2:** Com `MaxGCPauseMillis=50`, o G1 **encolhe** a young para conseguir evacuar menos por coleta: o resultado é coletas mais frequentes, pausa individual menor, e overhead total possivelmente **maior**. Com `500`, a young cresce, as coletas ficam mais raras e cada pausa é mais longa, mas o overhead total tende a cair. O resultado contraria a intuição de que "menor alvo de pausa = sistema mais rápido" — ele só significa "pausas menores", que é outra coisa. E há um efeito de segunda ordem que importa mais: com a young encolhida, os objetos têm menos tempo para morrer no Eden, o que **aumenta a promoção prematura** e pressiona o old gen, podendo levar a Mixed GCs mais frequentes ou a evacuation failure. É o mecanismo do caso 2 da Seção 8, provocado por configuração em vez de por latência externa.

**I3:** Sim, deve aparecer `Metadata GC Threshold` como causa. O motivo é que **o Metaspace não é coletado isoladamente**: a única maneira de liberar metadados é descarregar classes, e descarregar classes exige provar que os ClassLoaders correspondentes estão inalcançáveis — o que só se sabe percorrendo o grafo de objetos do **heap** (Módulo 1.2.2). Por isso, quando o Metaspace cruza seu limiar, a JVM dispara uma coleta do heap com essa causa, na esperança de tornar loaders inalcançáveis e recuperar Metaspace. No cenário do `LeakSimulator` com a lista estática retendo instâncias, essas coletas **não recuperam nada** — e o sintoma é uma sequência de GCs com causa `Metadata GC Threshold` que não reduzem o Metaspace. Esse padrão, isolado, já é o diagnóstico de ClassLoader leak.

**A1:** Estrutura: três `@Benchmark` alocando `byte[100]`, `byte[500*1024]` e `byte[5*1024*1024]`, cada um consumindo o resultado com `Blackhole` (sem isso, a escape analysis elimina a alocação — a mesma armadilha do lab desta seção). Rode com `-prof gc` e reporte `gc.alloc.rate` e `gc.alloc.rate.norm` junto do ns/op. *Diferenças esperadas e por quê:* (i) 100 bytes cabe folgadamente no TLAB — o custo é um incremento de ponteiro, e o ns/op fica na ordem de poucos nanossegundos; (ii) 500 KB provavelmente excede o espaço restante no TLAB e, dependendo do tamanho do TLAB, pode ir pelo caminho lento a cada alocação, com sincronização no Eden compartilhado; (iii) 5 MB, com regiões pequenas, é **humongous**: vai direto para regiões contíguas do old gen, não passa pelo Eden, não se beneficia da coleta de young e pode disparar coletas por falta de contiguidade. O ns/op cresce entre as faixas, mas o dado mais informativo é o `gc.alloc.rate.norm`, que mostra bytes alocados por operação e confirma que você está medindo o que pensa estar medindo.

**A2:** Use `jfr print --events jdk.ObjectAllocationSample` e agregue por `objectClass`, somando `weight` — o evento é amostrado com throttling, então o peso é a estimativa de bytes, não a contagem bruta. *Estratégias típicas por tipo:* arrays de `byte`/`char` dominando geralmente apontam para buffers de I/O ou serialização, onde a correção é reutilização via pool ou streaming em vez de materialização; muitas `String` intermediárias sugerem concatenação em laço ou formatação desnecessária; muitos objetos de wrapper (`Integer`, `Long`) indicam boxing em caminho quente, resolvível com coleções primitivas. *Como validar* — que é o ponto do exercício: estabeleça o baseline com `gc.alloc.rate` (JMH) ou com a taxa de alocação do JFR **antes** da mudança, aplique **uma** alteração, e compare a mesma métrica depois, verificando também que a latência não regrediu em outro lugar (Módulo 1.1.1). Reduzir alocação sem medir a taxa antes e depois é otimização por fé.

**A3:** O desenho: um benchmark que preenche uma estrutura com referências a objetos (muitas escritas de referência, que é o que aciona o write barrier), rodado sob `-XX:+UseG1GC` e sob `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC`. *Cuidados para a comparação ser honesta:* (i) as escritas precisam ser de **referência**, não de primitivo — barriers só existem para referências; (ii) o resultado precisa ser consumido, senão a escrita é eliminada; (iii) o heap deve ser idêntico e fixo nas duas execuções; (iv) o G1 vai executar coletas durante a medição e o Epsilon não, então o tempo do G1 inclui trabalho de GC que **não** é write barrier — para isolar o barrier, é preciso descontar o tempo de pausa (via `-prof gc` ou GC log) do total, ou dimensionar o teste para caber sem coleta alguma. *A restrição severa do Epsilon:* ele **não coleta**. Quando o heap acaba, a JVM encerra com `OutOfMemoryError`. Isso limita o benchmark ao volume total que cabe no heap, o que impede medições longas e obriga a calibrar iterações e tamanho de heap com cuidado. É também por isso que a comparação G1 vs. Epsilon dá um **limite superior** do custo do barrier, e não uma medida limpa: você está comparando "com barriers e com GC" contra "sem barriers e sem GC".

</details>

---

## 13. Resumo Executivo

- **A hipótese geracional é uma observação empírica, não um teorema:** a maioria dos objetos morre jovem, e é isso que torna barato coletar uma região recente com frequência. Ela **falha** em caches, pools e sistemas com latência downstream alta — reconhecer a falha é parte do diagnóstico.
- **O custo do copying é proporcional ao que sobrevive, não ao que foi alocado.** Coletar um Eden grande com 99% de mortalidade custa quase o mesmo que coletar um pequeno. "Alocar muito" não é o problema; **sobreviver muito** é.
- **Os três algoritmos base:** mark-sweep (não move, fragmenta), mark-compact (compacta, caro por mover), copying (sem fragmentação, reserva espaço). Todo coletor real combina os três por região e geração.
- **No baseline 25, ZGC é generacional por definição** — `-XX:+ZGenerational` não existe mais (JEP 490, JDK 24) — e **Shenandoah generacional é product** (JEP 521). Comparativos anteriores ao JDK 23 precisam ser refeitos.
- **Pausa curta é um requisito, não uma virtude universal:** ZGC e Shenandoah compram pausas sub-milissegundo com barreiras e CPU concorrente. Em batch sem SLO de latência, o Parallel entrega mais trabalho por hora.
- **Escrever uma referência nunca é só escrever uma referência:** o write barrier mantém a card table, e o do G1 (SATB pre-barrier mais post-barrier com fila) é substancialmente mais caro que o esquema clássico.
- **O Time-To-SafePoint não entra na pausa reportada no log.** Se o log diz 16 ms e o cliente sente 200 ms, investigue TTSP com `-Xlog:safepoint` antes de tunar o coletor.
- **`MaxGCPauseMillis` é alvo, não garantia — e reduzi-lo pode piorar tudo:** ele encolhe a young, aumenta a frequência de coletas e reduz o tempo que os objetos têm para morrer no Eden, elevando a promoção prematura.
- **Full GC deve ser zero em produção saudável.** `G1 Evacuation Failure` significa old gen sem espaço para receber evacuados; aumentar o heap é paliativo, a pergunta é por que a old encheu.
- **A causa entre parênteses no log é o campo mais informativo:** `Evacuation Failure`, `Metadata GC Threshold`, `GCLocker` e `System.gc()` levam a quatro investigações completamente diferentes.
- **Latência downstream se converte em custo de GC:** por `N = λ × R`, mais requisições em voo significa mais objetos vivos na young. GC caro é frequentemente sintoma de lentidão em outro lugar — tunar o coletor mascara a causa.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.3.2

Este módulo construiu o vocabulário: minor, mixed e full; evacuação; promoção; marcação concorrente; as causas. O **Módulo 1.3.2 — Lendo GC Logs: Unified Logging e Interpretação de Pausas** transforma esse vocabulário em prática de leitura, campo a campo.

### O que você aprenderá

- O formato completo do unified logging e o significado de cada campo, tag e nível.
- Como correlacionar eventos do GC log com a latência observada pela aplicação.
- A assinatura em log de cada modo de falha: evacuation failure, humongous allocation, pressão de Metaspace, GCLocker, promoção prematura.
- Análise automatizada — o que ferramentas de análise de log entregam e onde elas erram.
- `-Xlog:gc+phases` para descobrir qual fase domina uma pausa.

### Evolução de conhecimento

**Tabela 1.3.1-7 — Do mecanismo à leitura**

| Conceito em 1.3.1 | Como evolui em 1.3.2 |
|---|---|
| Minor / Mixed / Full GC | Identificar qual ocorreu, quando e por quê, direto no log |
| `G1 Evacuation Failure` | A sequência de eventos que leva até ela, visível no log |
| Fases de marcação concorrente | Leitura de fases individuais com `gc+phases=debug` |
| GC overhead como métrica | Cálculo automatizado, alertas e correlação com incidentes |
| Humongous objects | Reconhecer a assinatura de log e ligá-la a picos de pausa |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Oracle — *HotSpot Virtual Machine Garbage Collection Tuning Guide* (JDK 25) | Docs | Referência oficial de ergonomia, algoritmos e flags de todos os coletores da Tabela 1.3.1-3. |
| JEP 439 — "Generational ZGC" | JEP | Por que a geração foi adicionada ao ZGC e o que ela mudou nas barreiras. |
| JEP 490 — "ZGC: Remove the Non-Generational Mode" | JEP | A remoção que torna obsoleta boa parte do material de ZGC anterior ao JDK 24. |
| JEP 521 — "Generational Shenandoah" | JEP | O status do Shenandoah no baseline 25. |
| Richard Jones, Antony Hosking, Eliot Moss — *The Garbage Collection Handbook* (2ª ed., 2023) | Livro | A referência teórica dos três algoritmos base, com o rigor que este módulo resume. |
| Aleksey Shipilëv — *JVM Anatomy Quarks* #3 (GC Design and Pauses), #4 (TLAB Allocation), #13 (Intergenerational Barriers) | Blog | Exatamente os três mecanismos das Seções 3 e 4, com metodologia reproduzível. |
| Charlie Hunt & Binu John — *Java Performance*, capítulos de GC | Livro | A hipótese geracional com dados empíricos de aplicações reais. |
| Monica Beckwith — *JVM Performance Engineering* (2024) | Livro | G1 e coletores modernos por quem trabalhou neles. |
