# Módulo 2.3.4 — Allocation Profiling: TLAB, Slow Path e Object Churn

> **Pré-requisitos:** módulos 2.3.1 (G1GC Internals), 1.6.1 (JFR e async-profiler)
> **Tempo estimado:** 6 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

> **Nota de sequência:** o Módulo 2.6.2 (async-profiler Avançado) aprofunda os modos `wall`, `lock` e `perf`, além de `jfrconv` e sessões combinadas de eventos. Este módulo usa apenas o modo `alloc`, já introduzido no Módulo 1.6.1 — você não precisa adiantar o 2.6.2 para acompanhar o conteúdo abaixo. Onde o 2.6.2 aprofundar algo tocado aqui, o texto aponta explicitamente.

## Objetivos de aprendizagem

Ao final deste módulo, você deve ser capaz de:

- Explicar o caminho de alocação de um objeto Java — fast path (bump pointer no TLAB) e slow path — com o algoritmo exato usado pelo HotSpot, não uma aproximação.
- Distinguir o que `TLABRefillWasteFraction` controla (tolerância a desperdício no refill) do que decide se um objeto é grande demais para caber em qualquer TLAB (`ThreadLocalAllocBuffer::max_size()`).
- Explicar por que `jdk.ObjectAllocationSample` (não `jdk.ObjectAllocationInNewTLAB`/`OutsideTLAB`) é o evento que a JEP 331 entrega ao runtime moderno, e em que os dois mecanismos diferem em overhead e mecanismo de amostragem.
- Coletar e interpretar um perfil de alocação com `asprof -e alloc` e com JFR, incluindo a leitura de um log `-Xlog:gc+tlab=trace` real.
- Diagnosticar se um problema de GC overhead é causado por taxa de alocação (aplicação) ou por sizing de heap/coletor (runtime) — e agir na camada correta.
- Aplicar (e saber quando **não** aplicar) as técnicas de redução de alocação: pooling, streaming vs. collecting, pré-dimensionamento de coleções, evitar boxing evitável.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os nomes de serviço, números de throughput e trechos de código abaixo não correspondem a um incidente específico documentado publicamente — são uma composição verossímil, construída para ilustrar um padrão de diagnóstico real e recorrente. Casos públicos com citação aparecem na Seção 8 apenas quando existir fonte.

Um serviço de processamento de eventos ingere 500.000 linhas/segundo de um pipeline de streaming e as transforma antes de publicar em um tópico downstream. O time observa GC overhead de 25% — um quarto de cada núcleo de CPU vai para coleta de lixo, não para trabalho útil — com G1GC e `-XX:MaxGCPauseMillis=100`. Duas semanas de tuning de G1 (`G1NewSizePercent`, `G1HeapRegionSize`, `InitiatingHeapOccupancyPercent`) não moveram o overhead de forma consistente: cada ajuste trocava frequência de Young GC por duração, sem reduzir o total.

A pergunta certa não era "que parâmetro do G1 resolve isso" — era "quantos bytes por segundo esta aplicação está pedindo ao alocador, e de onde vêm". `asprof -e alloc` por 30 segundos respondeu:

```
Top allocation sites (% de bytes alocados, agregado por tipo no topo do stack):
42,3%  org.apache.commons.lang3.StringUtils.join()        → String[]
23,1%  com.example.pipeline.RowFormatter.format()         → char[]  (StringBuilder interno)
15,4%  java.util.stream.Collectors.toList()                → Object[] (backing array de ArrayList)
 8,2%  com.example.pipeline.MetricsCollector.record()      → double[]
```

Cada linha processada gerava, no mínimo: um `String[]` para os campos separados, três ou mais `String` intermediárias por concatenação em loop, um `ArrayList` com pelo menos uma realocação de backing array, e um `double[]` por chamada de métrica. Com 500.000 linhas/s, a aritmética fecha: mesmo assumindo objetos pequenos (dezenas a poucas centenas de bytes cada), o agregado passa de 1 GB/s sem esforço — e o profile mediu **1,5 GB/s**.

Nenhuma dessas alocações é, isoladamente, cara. O fast path de alocação em TLAB custa poucas instruções (Seção 3). O problema nunca foi o custo *unitário* — foi o **agregado**: 1,5 GB/s de alocação enche o Eden rapidamente, disparando Young GC com muito mais frequência do que qualquer ajuste de `MaxGCPauseMillis` pode compensar, porque o G1 está reagindo a um sintoma, não à causa.

Depois de reescrever os quatro pontos quentes — `StringBuilder` reutilizado por thread em vez de `StringUtils.join()`, formatação sem concatenação em loop, `forEach` direto no lugar de `collect(toList())`, e um `double` acumulado por thread em vez de um `double[]` por chamada —, o profile de alocação seguinte mostrou ~120 MB/s: uma redução de ordem de grandeza. O GC overhead caiu de 25% para ~2%, **sem qualquer mudança nos parâmetros do G1**.

**Tabela 2.3.4-1 — Impacto em produção de negligenciar allocation profiling**

| Sintoma observado | Causa real (frequentemente não investigada) | Custo de investigar na camada errada |
|---|---|---|
| GC overhead > 15% do tempo de CPU | Taxa de alocação da aplicação, não sizing do coletor | Ciclos de tuning de GC sem efeito líquido; problema persiste |
| p99 com "dente de serra" alinhado a Young GC | Eden enchendo rápido por causa de allocation rate alta | Aumentar heap adia o sintoma sem eliminá-lo — só espaça as coletas |
| CPU alta, sem hot method dominante no profile de CPU puro | Trabalho de GC (evacuation, barreiras) não aparece como "seu" código no flame graph de CPU | Investigação para no lugar errado: falta o profile de **alocação**, não de CPU |
| "Tunamos o G1 por semanas e nada mudou de forma consistente" | Trade-off estrutural: menos frequência = pausas mais longas, mais frequência = mais overhead agregado — não há ponto ótimo se a causa raiz é a taxa de entrada | Sensação de estar preso; moral da equipe cai; solução real nunca é tentada |

**Sintomas comuns da ausência deste conceito na caixa de ferramentas de um time:**

- Reflexo de "aumentar o heap" ou "trocar de coletor" a cada incidente de GC, sem antes medir de onde vem a alocação.
- Otimizações de código guiadas por intuição ("essa função parece pesada") em vez de dados de um profile de alocação real.
- Confundir *baixo uso de heap em um instante* com *baixa taxa de alocação* — um heap pequeno pode estar sendo reciclado furiosamente (alta taxa de alocação, baixa retenção), o que a Seção 2 formaliza.

**A lição estrutural deste módulo:** quando o GC overhead está alto, tunar o coletor tem teto — a Lei de Amdahl da Seção 3 do Módulo 1.1.1 se aplica aqui tanto quanto a qualquer outro hot path. Reduzir a taxa de alocação na aplicação costuma ter o maior ganho possível, e para isso você precisa saber, com profile e não com intuição, *onde* os objetos nascem.

> **Fonte primária:** Aleksey Shipilëv — *JVM Anatomy Quark #4: TLAB Allocation* (shipilev.net/jvm/anatomy-quarks/4-tlab-allocation/) e *Quark #5: TLABs and Heap Parsability* (shipilev.net/jvm/anatomy-quarks/5-tlabs-and-heap-parsability/); JEP 331 — Low-Overhead Heap Profiling (openjdk.org/jeps/331); código-fonte do OpenJDK (`src/hotspot/share/gc/shared/threadLocalAllocBuffer.{hpp,cpp}`, `memAllocator.cpp`).

---

## 2. Fundamentos Conceituais

### Definições fundamentais

**TLAB (Thread-Local Allocation Buffer):** um bloco de memória contíguo, extraído do Eden (ou da região Eden ativa, no G1), reservado exclusivamente para uma thread. Enquanto a thread aloca dentro dos limites do seu TLAB, nenhuma outra thread precisa ser coordenada — não há CAS, não há lock. É a técnica que torna a alocação de objetos pequenos, de vida curta, virtualmente gratuita em termos de CPU.

**Allocation rate (taxa de alocação):** volume de memória que a aplicação solicita ao alocador por unidade de tempo (tipicamente MB/s ou GB/s). É uma propriedade do *código*, não do coletor — o coletor só reage a ela.

**Allocation pressure:** o efeito cumulativo da taxa de alocação sobre a frequência de coleta. Pressão alta significa Young GC mais frequente, independentemente de quão eficiente cada coleta individual seja.

**Object churn:** alocação e morte rápida de objetos de uma mesma classe, em alto volume — o padrão típico de DTOs temporários, buffers de parsing, ou coleções intermediárias de um pipeline de streams. Churn alto não é necessariamente ruim (é o caso ideal para a hipótese geracional — ver Módulo 1.3.1), mas em volume suficiente ele **é** a allocation pressure.

**Promoção:** quando um objeto sobrevive a Young GCs suficientes (ou é grande demais para o Young Gen) e é copiado para a Old Generation. Promoção alta é um problema diferente e mais caro que churn alto — aciona Mixed GC (G1) ou coleta de Old Gen, tipicamente mais lenta que Young GC.

### Diferenciação de conceitos frequentemente confundidos

**"Esgotar um TLAB" não é "disparar um Young GC".** Esta é a distinção central deste módulo, e a mais frequentemente confundida em material de performance desatualizado. Quando o TLAB de uma thread se esgota, o **refill** — pedir um novo bloco ao Eden — é uma operação de bookkeeping: um CAS no ponteiro de topo do Eden, opcionalmente um filler object para manter o heap "parsável" (Seção 4), e a atualização de três ponteiros locais (`start`, `top`, `end`). Ordem de grandeza: **sub-microssegundo**. Não é o refill que produz o pico de latência de milissegundos que você vê no p99 — é o passo que pode acontecer *depois*, quando o **Eden inteiro** está cheio e uma Young GC stop-the-world é necessária para liberar espaço. São dois eventos em camadas diferentes: o refill é um evento **por thread**, de custo constante e trivial; a Young GC é um evento **global**, de custo proporcional ao volume de objetos vivos a copiar.

> **Armadilha:** atribuir um pico de p99 a "TLAB refill" é um erro de camada — o mesmo tipo de erro que atribuir a uma falha de cache L1 uma pausa de I/O. Se você vê picos de latência correlacionados com alocação, a causa provável é Young GC (ou, em casos raros, alocação direta de objetos grandes fora do TLAB competindo por espaço no Eden — Seção 4), não o mecanismo de refill em si. Direcione a investigação para a taxa de alocação e o sizing do young gen — não para o tamanho do TLAB.

**"Observar alocação" não é "medir garbage".** JFR e async-profiler no modo `alloc` medem o que é **alocado**, não o que é **descartado**. Um método que aloca 1 GB/s mas cujos objetos morrem no próximo Young GC tem impacto de GC diferente de um método que aloca 100 MB/s mas cujos objetos são promovidos e vivem por minutos. Separar os dois exige comparar a taxa de alocação com a taxa de promoção (visível no GC log, Módulo 1.3.2) — allocation profiling por si só não distingue "nasce e morre rápido" de "nasce e é promovido".

**Tabela 2.3.4-2 — Vocabulário mínimo**

| Termo | Significado preciso |
|---|---|
| **Fast path** | Caminho de alocação via bump-pointer dentro de um TLAB já existente; não requer sincronização |
| **Slow path** | Caminho executado quando o fast path falha: pode envolver refill de TLAB, alocação direta no Eden fora de TLAB, ou disparo de Young GC |
| **Refill** | Ato de descartar (retirar) o TLAB atual e obter um novo bloco do Eden |
| **Waste** | Espaço não utilizado dentro de um TLAB no momento em que ele é retirado |
| **Humongous object** | No G1, objeto maior que 50% do tamanho de uma região — alocado diretamente em regiões dedicadas, nunca via TLAB (Módulo 2.3.1, Seção 4) |
| **Filler / dummy object** | Objeto sintético inserido no espaço não usado de um TLAB retirado, para manter o heap percorrível (Seção 4) |

> **Checkpoint 1.** Sem rolar para trás: em uma frase, por que "o TLAB esgotou" não implica "o GC pausou por milissegundos"?
>
> <details><summary>Resposta</summary>
>
> Porque o refill de um TLAB esgotado é uma operação local à thread — um CAS no ponteiro do Eden e a reinicialização de três ponteiros — de custo sub-microssegundo; o pico de milissegundos, quando existe, vem de um evento diferente e posterior: o Eden como um todo ficar cheio e disparar uma Young GC stop-the-world, cujo custo é proporcional ao volume de objetos vivos a copiar, não ao ato de trocar de TLAB.
> </details>

---

## 3. Base Teórica

### Anatomia de um TLAB

```
Eden (ou região Eden ativa, no G1):
┌──────────────────────────────────────────────────────────┐
│  TLAB thread-1        │  TLAB thread-2      │ ... │ Free  │
│ [start..top....end]   │ [start..top...end]  │     │       │
└──────────────────────────────────────────────────────────┘

Campos mantidos por thread (ThreadLocalAllocBuffer):
  start  — endereço inicial do bloco reservado
  top    — próximo endereço livre (o "bump pointer")
  end    — limite do bloco reservado a esta thread
  desired_size          — tamanho-alvo calculado dinamicamente (Seção 4)
  refill_waste_limit     — quanto de "waste" a thread tolera antes de retirar o TLAB
```

O fast path de alocação é, na prática, três operações:

```
new_top = top + size
if new_top <= end:
    resultado = top
    top = new_top          // bump pointer — sem lock, sem CAS
    return resultado
else:
    goto slow_path
```

> **Medido:** Shipilëv (*JVM Anatomy Quark #4*) mediu o custo de desabilitar TLABs inteiramente (`-XX:-UseTLAB`, forçando toda alocação a competir pelo bump-pointer compartilhado do Eden): a degradação de throughput foi de **~10× com uma única thread** e **~20× com duas threads** alocando concorrentemente. O experimento isola exatamente o que o fast path do TLAB compra: eliminar a sincronização por alocação. Reproduza você mesmo no lab da Seção 7.

### O limite de desperdício no refill: o que `TLABRefillWasteFraction` de fato controla

Quando o fast path falha (o objeto não cabe no espaço restante do TLAB), a JVM não decide automaticamente "descartar o TLAB e pegar um novo". Ela primeiro pergunta: *vale a pena jogar fora o espaço que sobrou?* Essa pergunta é respondida comparando o espaço livre restante (`tlab.free()`) contra um limite de tolerância, `refill_waste_limit`:

```cpp
// hotspot/share/gc/shared/memAllocator.cpp — mem_allocate_inside_tlab_slow()
if (tlab.free() > tlab.refill_waste_limit()) {
    tlab.record_slow_allocation(word_size);
    return nullptr;          // NÃO retira o TLAB — aloca fora dele desta vez
}
// caso contrário: retira o TLAB (insere filler, Seção 4) e tenta um novo refill
```

O valor inicial desse limite é calculado assim (`threadLocalAllocBuffer.cpp`, verbatim):

```cpp
size_t ThreadLocalAllocBuffer::initial_refill_waste_limit() {
  assert(TLABRefillWasteFraction != 0, "inv");
  return desired_size() / TLABRefillWasteFraction;
}
```

Ou seja: **`TLABRefillWasteFraction` rege quanto espaço não utilizado a JVM tolera perder ao decidir descartar um TLAB e pegar outro** — quanto *maior* a fração, *menor* a tolerância a desperdício (o limite é uma divisão). Isto **não tem relação** com o limiar de "objeto grande demais para caber em qualquer TLAB". Esse segundo limiar é um valor completamente diferente: `ThreadLocalAllocBuffer::max_size()`, derivado do tamanho do heap/região disponível para TLABs (`Universe::heap()->tlab_capacity()`), não de `TLABRefillWasteFraction`. Um objeto maior que `max_size()` **nunca** tenta o caminho de TLAB — vai direto para `mem_allocate_outside_tlab()`, independentemente de qualquer configuração de waste.

> **Armadilha:** confundir `TLABRefillWasteFraction` com "o tamanho a partir do qual um objeto é alocado fora do TLAB" é o erro mais comum em material de tuning de TLAB — inclusive na versão anterior deste módulo. A flag rege uma decisão de **custo-benefício no momento do refill** (vale a pena descartar o que sobrou?), não um **limiar de tamanho de objeto**. Se você quer mudar o limiar de tamanho, a alavanca correta não existe como flag de produto para a maioria dos coletores (ver Seção 5) — `max_size()` é derivado, não configurável diretamente, exceto no Epsilon GC (`-XX:EpsilonMaxTLABSize`, específico daquele coletor).

Quando a JVM decide *não* retirar o TLAB (porque o espaço livre é maior que o limite tolerado), o objeto é alocado diretamente fora do TLAB — e, segundo o comentário do próprio header do HotSpot, o limite de tolerância é então **relaxado** para a próxima vez, via `TLABWasteIncrement`:

> Comentário original em `threadLocalAllocBuffer.hpp`: *"If too many slow allocations (outside TLAB) happen, we increase `_refill_waste_limit`. This reduces outside-TLAB allocations at the expense of wasting more memory, i.e., the TLAB is discarded sooner."*

O mecanismo é adaptativo nos dois sentidos: começa conservador (não desperdiçar memória) e afrouxa a tolerância se isso estiver produzindo alocações fora do TLAB com frequência demais — trocando um pouco de footprint por menos tráfego no caminho lento.

**Tabela 2.3.4-3 — Defaults reais de flags de TLAB, OpenJDK 25**

> Conferidos com `java -XX:+PrintFlagsFinal -version` em OpenJDK 25.0.3 (Temurin), G1GC default, heap default deste host — reproduza no seu ambiente antes de confiar nos números absolutos; a relação entre flags é o que importa.

| Flag | Default | O que controla |
|---|---|---|
| `UseTLAB` | `true` | Liga/desliga o mecanismo de TLAB inteiro |
| `ResizeTLAB` | `true` | Permite que `desired_size` seja recalculado adaptativamente (ver `resize()`, Seção 11) |
| `TLABSize` | `0` (auto) | Tamanho inicial fixo, se diferente de zero; `0` delega ao cálculo adaptativo |
| `MinTLABSize` | `2048` (bytes) | Piso do tamanho de um TLAB |
| `TLABRefillWasteFraction` | `64` | Divisor de `desired_size` para o limite de tolerância a waste no refill |
| `TLABWasteIncrement` | `4` | Incremento percentual do limite de waste após uma alocação fora do TLAB |
| `TLABWasteTargetPercent` | `1` | Alvo de % do heap tolerado como waste agregado; usado para calcular quantos refills por ciclo (Seção 11) |
| `TLABAllocationWeight` | `35` | Peso da média móvel exponencial usada para estimar a fração de alocação de cada thread |
| `ZeroTLAB` | `false` | Se `true`, zera a memória do TLAB inteiro no momento do refill (custo adicional; diagnóstico) |

Não existe um `-XX:MaxTLABSize` de propósito geral: o único produto que expõe um "max size" de TLAB diretamente por flag é o Epsilon GC (`-XX:EpsilonMaxTLABSize`, `{experimental}`), porque o Epsilon não tem regiões nem Eden tradicional para derivar o limite automaticamente. Para G1, Parallel, Serial, ZGC e Shenandoah, o tamanho máximo de TLAB é **derivado** da capacidade de alocação do coletor, não configurado diretamente.

---

## 4. Funcionamento na JVM

### O fluxo completo de alocação

```mermaid
flowchart TD
    A["Thread pede N bytes"] --> B{"Cabe entre top e end<br/>do TLAB atual?"}
    B -->|"sim — fast path"| C["top += N (bump pointer)<br/>~poucas instruções, sub-ns"]
    B -->|"não — slow path"| D{"N > max_size()<br/>(grande demais para<br/>qualquer TLAB)?"}
    D -->|"sim"| E["mem_allocate_outside_tlab()<br/>aloca direto no Eden/região humongous<br/>(G1: > 50% da região → humongous, Módulo 2.3.1)"]
    D -->|"não"| F{"free() do TLAB atual ><br/>refill_waste_limit?"}
    F -->|"sim — não vale descartar"| G["Aloca fora do TLAB desta vez<br/>record_slow_allocation()<br/>relaxa refill_waste_limit (+TLABWasteIncrement)"]
    F -->|"não — desperdício aceitável"| H["Retira o TLAB atual:<br/>insere filler object (heap parsability)<br/>pede novo bloco ao Eden (CAS)"]
    H --> I{"Eden tem espaço<br/>para um novo TLAB?"}
    I -->|"sim"| J["Novo TLAB alocado<br/>desired_size recalculado (resize)<br/>aloca no novo TLAB"]
    I -->|"não"| K["Young GC (stop-the-world)<br/>ESTE é o evento de custo em ms —<br/>não o refill em si"]
    E --> L{"Eden/região tem espaço?"}
    L -->|"não"| K
```

Este diagrama substitui o antigo "objeto maior que TLABSize × 0.5 usa TLABRefillWasteFraction como threshold": não existe essa relação. Dois julgamentos independentes acontecem no slow path — "este objeto é grande demais para qualquer TLAB?" (via `max_size()`) e "vale a pena descartar o TLAB atual?" (via `refill_waste_limit`, derivado de `TLABRefillWasteFraction`). Apenas o segundo depende da flag.

### Heap parsability: por que um TLAB retirado precisa de um filler

Coletores de lixo (e ferramentas como `jhsdb`, heap dumps, verificação de heap) frequentemente precisam **percorrer o heap linearmente** — tratá-lo como uma sequência contígua de objetos, do início ao topo alocado, sem metadados externos. Isso só funciona se cada palavra de memória dentro da região alocada pertencer a algum objeto válido. TLABs quebram essa invariante: o espaço entre `top` e `end` de um TLAB ainda não usado não é um objeto — é só espaço reservado.

A solução, descrita por Shipilëv em *Quark #5: TLABs and Heap Parsability*, é inserir um **filler object** (também chamado dummy object) no espaço não utilizado no momento em que um TLAB é retirado — tipicamente um `int[]` (array de tamanho variável, então serve para preencher qualquer quantidade de bytes restante) que nenhuma referência da aplicação aponta. Esse filler faz o heap parecer contíguo e percorrível para qualquer ferramenta que varra a partir do início, ao custo de nunca ser realmente "vivo" — em heap dumps de coletores minimalistas (o experimento de Shipilëv usa Epsilon, que nunca coleta), esses fillers podem dominar o dump em volume, sem representar vazamento algum: são artefato de implementação, não dado da aplicação.

> **Insight:** se você já viu um heap dump com um volume enorme de `int[]` sem nenhuma referência de entrada (GC root) apontando para eles, a primeira hipótese não deveria ser "vazamento" — deveria ser "fillers de TLAB retirados". Ferramentes de heap dump (Módulo 2.6.3) normalmente já filtram isso, mas vale saber que o artefato existe e por quê.

### JEP 331 e a linhagem correta dos eventos de alocação

Este é o ponto onde material desatualizado mais erra, e vale a reconstrução completa.

**O que a JEP 331 entrega, literalmente:** a JEP 331 (*Low-Overhead Heap Profiling*, entregue no **JDK 11**) não introduz um evento de JFR. Ela introduz uma **extensão da JVMTI** — a interface nativa de ferramentas da JVM — com três peças novas: o método `SetHeapSamplingInterval()` (define o intervalo médio, em bytes alocados, entre amostras), o callback `JVMTI_EVENT_SAMPLED_OBJECT_ALLOC` (entrega thread, referência ao objeto, classe e tamanho da alocação amostrada) e a capability `can_generate_sampled_object_alloc_events`. O mecanismo reaproveita a própria infraestrutura de TLAB: ao ativar o sampling, a JVM ajusta o ponteiro `end` do TLAB para forçar a entrada no slow path exatamente nos pontos de amostragem — o que permite amostrar uniformemente tanto alocações dentro quanto fora de TLAB, sem instrumentar cada alocação individualmente. O ponto central da JEP, no próprio motivo declarado: uma API de amostragem estatisticamente sólida e de overhead baixo o suficiente para rodar **continuamente em produção**, ao contrário do que os eventos de alocação mais antigos permitiam.

**O evento que expõe isso ao JFR: `jdk.ObjectAllocationSample`**, adicionado no **JDK 16** (JDK-8257602, *"Introduce JFR Event Throttling and new jdk.ObjectAllocationSample event"*, colaboração Datadog/Oracle). Este evento é construído sobre o mecanismo de amostragem que a JEP 331 tornou possível, e adiciona uma segunda peça essencial: um **throttle adaptativo** — um limite de taxa de eventos por segundo, configurável no formato `N/unidade` (ex.: `150/s`, `2/ms`), que a JFR respeita independentemente da pressão de alocação real. Isso resolve o problema que os eventos antigos tinham: sob alocação pesada, eles geravam volume de dados proporcional à taxa de alocação, tornando o arquivo `.jfr` grande e o overhead alto exatamente quando você mais precisava do profile.

Campos reais do evento (conferidos via `jfr metadata` no baseline, JDK 25.0.3):

```
jdk.ObjectAllocationSample
  startTime     — timestamp do evento
  eventThread   — thread que alocou
  stackTrace    — pilha de chamadas até o ponto de alocação
  objectClass   — classe do objeto amostrado
  weight        — peso relativo da amostra (bytes); agregado sobre muitas
                  amostras, reconstrói estatisticamente a pressão de alocação
                  por classe/thread/stack trace SEM registrar cada alocação
```

Note que o campo é **`weight`**, não `allocationSize` — um detalhe que importa se você for consumir o evento programaticamente (Seção 5).

**Os eventos "legados": `jdk.ObjectAllocationInNewTLAB` e `jdk.ObjectAllocationOutsideTLAB`.** Estes eventos existem desde antes da JEP 331/JDK 16 e não são o que ela entrega — são um mecanismo mais antigo, que dispara **a cada** alocação que aciona um refill de TLAB ou **a cada** alocação fora de TLAB, sem amostragem nem throttle. Overhead proporcional à taxa de alocação real, sem teto. Por isso, desde a introdução de `jdk.ObjectAllocationSample`, esses dois eventos vêm **desabilitados por padrão** em `profile.jfc` — habilitá-los devolve zero eventos por padrão, o que é facilmente confundido com "não há alocação para ver" (o Módulo 1.4.2, Seção 5, documenta a mesma armadilha do lado da escape analysis: pedir esses eventos e receber uma gravação vazia não significa que o JIT eliminou toda alocação).

**Tabela 2.3.4-4 — Os três eventos, lado a lado**

| Evento | Desde | Mecanismo | Overhead | Habilitado por default |
|---|---|---|---|---|
| `jdk.ObjectAllocationInNewTLAB` | pré-JDK 11 | Um evento por refill de TLAB | Proporcional à frequência de refill | **Não** (profile.jfc e default.jfc) |
| `jdk.ObjectAllocationOutsideTLAB` | pré-JDK 11 | Um evento por alocação fora de TLAB | Proporcional à taxa de alocação de objetos grandes | **Não** (profile.jfc e default.jfc) |
| `jdk.ObjectAllocationSample` | **JDK 16** (JDK-8257602), habilitado pela infraestrutura JVMTI da **JEP 331** (JDK 11) | Amostragem adaptativa via ajuste do ponteiro `end` do TLAB | Constante — limitado pelo throttle, independente da taxa de alocação real | **Sim** — `150/s` em `default.jfc`, `300/s` em `profile.jfc` (conferido no arquivo `.jfc` do baseline) |

> **Específico de versão (JDK 25, herdado desde o JDK 16):** para qualquer investigação de alocação via JFR neste baseline, `jdk.ObjectAllocationSample` é o evento correto por padrão. Os eventos legados só valem a pena habilitar explicitamente quando você precisa do `tlabSize` exato por evento (campo que `InNewTLAB` tem e `ObjectAllocationSample` não) — um caso raro, tipicamente de debugging do próprio subsistema de TLAB, não de profiling de aplicação.

> **Checkpoint 2.** Um colega diz: "habilitei `jdk.ObjectAllocationInNewTLAB` no JFR e a gravação veio vazia — a JVM não está alocando nada". O que você responde?
>
> <details><summary>Resposta</summary>
>
> Que a hipótese está invertida: `jdk.ObjectAllocationInNewTLAB` vem **desabilitado por default** desde que `jdk.ObjectAllocationSample` foi introduzido (JDK 16, JDK-8257602) — uma gravação vazia dele é o comportamento esperado quando ele não foi explicitamente habilitado na configuração, não evidência de ausência de alocação. Para ver alocação real, use `jdk.ObjectAllocationSample`, habilitado por default (150/s em `default.jfc`, 300/s em `profile.jfc`).
> </details>

### Diferenças entre coletores

TLABs são um mecanismo do alocador, não do coletor — existem com G1, Parallel, Serial, ZGC e Shenandoah (todos exceto Epsilon, que os torna opcionais via `-XX:+UseTLAB`, e que os precisa justamente porque não há coleta para "limpar depois"). A diferença entre coletores está em **de onde** o TLAB é retirado:

- **G1:** cada TLAB é extraído de uma região Eden ativa (Módulo 2.3.1). Quando uma região Eden enche, o G1 pode passar a alocar da próxima região Eden livre sem precisar de uma Young GC imediata — há mais de uma região Eden disponível ao mesmo tempo.
- **Parallel/Serial:** o Eden é um único espaço contíguo; TLABs são fatias desse espaço único. Esgotar o Eden inteiro implica Young GC imediatamente — não há "próxima região" para onde migrar.
- **ZGC/Shenandoah:** também usam TLABs (o mecanismo de bump-pointer é ortogonal a concurrent vs. stop-the-world), mas a granularidade de região e os load/store barriers desses coletores são tratados nos Módulos 2.3.3 e 1.3.1.

> **Pós-baseline:** nenhuma mudança relevante ao mecanismo de TLAB é esperada nos coletores do baseline 25; se você estiver lendo isto após o JDK 26, confira o `CHANGES` do release antes de assumir que o algoritmo descrito aqui não mudou.

---

## 5. Ferramentas e Instrumentação

### `-Xlog`: o tag set correto é `gc+tlab`, não `tlab`

A geração anterior deste módulo (e boa parte do material legado na internet) prescreve `-XX:+TraceTLAB -XX:+PrintTLAB`. Essas flags **não existem** no baseline — tentar usá-las derruba a JVM na inicialização:

```
$ java -XX:+TraceTLAB -version
Unrecognized VM option 'TraceTLAB'
Error: Could not create the Java Virtual Machine.
```

(Saída real, OpenJDK 25.0.3 Temurin — reproduza com qualquer build do baseline.) O logging unificado (`-Xlog`, desde o JDK 9, item 13 da Lista de Caça ao Folclore do curso) substituiu essas flags. Mas há um detalhe que passa despercebido mesmo em material corrigido: **`tlab` sozinho não é um tag set válido**:

```
$ java -Xlog:tlab=trace -version
[0.002s][warning][logging] No tag set matches selection: tlab.
Did you mean any of the following? tlab* gc+tlab
```

(Saída real — a própria JVM sugere a correção.) O tag correto é a combinação `gc,tlab` (escrita na linha de comando como `gc+tlab`), ou o wildcard `tlab*`. Use:

```bash
java -Xlog:gc+tlab=trace:file=tlab.log:time,uptime -jar app.jar
```

Saída real (capturada rodando um programa que aloca `byte[64]` em loop, comentada linha a linha):

```
[0.011s][trace][gc,tlab] ThreadLocalAllocBuffer::compute_size(2) returns 125831
   ↑ resultado do cálculo de desired_size em palavras — ver Seção 11 para a fórmula

[0.011s][trace][gc,tlab] TLAB: fill thread: 0x0000...  [id: 25496]
    desired_size: 983KB slow allocs: 0  refill waste: 15728B
    alloc: 1.00000  4096KB refills: 1 waste  0.0%  gc: 0B  slow: 0B
   ↑ desired_size:  tamanho-alvo calculado para esta thread neste ciclo
   ↑ slow allocs:   quantas alocações desta thread foram pelo slow path até agora
   ↑ refill waste:  bytes desperdiçados acumulados em refills anteriores
   ↑ refills:       quantos TLABs esta thread já consumiu
   ↑ waste %:       fração do total alocado que foi desperdício de refill
```

> **Armadilha:** o nível `trace` é extremamente verboso — uma linha por refill e por chamada a `compute_size`, por thread. Em produção, prefira `-Xlog:gc+tlab=debug` (mais silencioso) ou, melhor ainda, capture uma janela curta com `trace` apenas durante uma investigação ativa, nunca como configuração permanente.

### async-profiler: modo `alloc`

O Módulo 1.6.1 já estabeleceu o binário `asprof` (async-profiler 4.x no baseline) e citou a documentação oficial sobre o mecanismo de alocação — vale repetir aqui porque é o ponto técnico central deste módulo: *"It relies on HotSpot-specific callbacks to receive two kinds of notifications: when an object is allocated in a newly created TLAB; when an object is allocated on a slow path outside TLAB"* (async-profiler, `docs/ProfilingModes.md`). Ou seja: o modo `alloc` do async-profiler usa o mecanismo **mais antigo** (notificação por refill/outside-TLAB), não o `jdk.ObjectAllocationSample` da JEP 331 — os dois caminhos coexistem no baseline, com propósitos e overheads diferentes. Isso explica por que `asprof -e alloc` tem overhead "baixo a moderado, dominado pela taxa de refill de TLAB" (Módulo 1.6.1, Tabela 1.6.1-8), e não o overhead quase-zero do throttle fixo do JFR.

```bash
# Perfil de alocação por 30s, flame graph HTML
asprof -e alloc -d 30 -f alloc.html <pid>

# Amostragem por intervalo de bytes: 1 amostra a cada 512 KB alocados (padrão sensato)
asprof -e alloc --alloc 512k -d 30 -f alloc.html <pid>

# Combinar CPU e alocação na mesma sessão (uma sessão só por JVM — Módulo 1.6.1)
asprof -e cpu,alloc -d 30 -f combined.html <pid>

# Saída em JFR — permite abrir no JMC ou reprocessar com jfrconv
asprof -e alloc -d 30 -o jfr -f alloc.jfr <pid>
```

> **Específico de versão:** antes do JDK 11, intervalos de `--alloc` menores que o tamanho do TLAB podiam não funcionar como esperado, porque a notificação de alocação dependia inteiramente dos pontos de refill (documentação do async-profiler). No baseline 25 isso não é uma preocupação — mas se você suporta JDK 8/11 legado, valide o intervalo efetivo.

**Interpretando o flame graph de alocação:** a largura de cada caixa representa proporção de **bytes** alocados (não contagem de objetos) sob aquele stack trace; o topo de cada pilha é a classe do objeto alocado. `byte[]`/`char[]` no topo geralmente indicam `String`s (compact strings, JEP 254, guardam o conteúdo nesses arrays).

### JFR: coletando e lendo `jdk.ObjectAllocationSample`

```bash
# No startup — mais simples e portável que anexar via jcmd
java -XX:StartFlightRecording=settings=profile,filename=alloc.jfr,duration=60s -jar app.jar

# Em um processo já rodando (equivalente)
jcmd <pid> JFR.start settings=profile duration=60s filename=alloc.jfr

# Ler os eventos de amostragem de alocação
jfr print --events jdk.ObjectAllocationSample alloc.jfr | head -40
```

Saída real, capturada de um processo de demonstração alocando `String`s pequenas e `byte[]` ocasionais maiores:

```
jdk.ObjectAllocationSample {
  startTime = 12:13:32.191 (2026-08-10)
  objectClass = byte[] (classLoader = bootstrap)
  weight = 17.2 MB
  eventThread = "main" (javaThreadId = 3)
  stackTrace = [
    TlabAllocDemo.main(String[]) line: 17
  ]
}
```

Note o campo `weight` — não `allocationSize`. Esse detalhe importa se você processar eventos programaticamente:

```java
// Analisador de alocação — corrigido para os campos reais de cada evento.
// A versão anterior deste módulo lia "allocationSize" indiscriminadamente
// para qualquer evento com prefixo "jdk.ObjectAllocation" — jdk.ObjectAllocationSample
// não tem esse campo; o campo correto ali é "weight". Ler o campo errado
// lança java.lang.IllegalArgumentException em runtime, não um valor zero silencioso.
import jdk.jfr.consumer.*;
import java.nio.file.*;
import java.util.*;

public class AllocationAnalyzer {
    public static void main(String[] args) throws Exception {
        Path jfrPath = Path.of(args[0]);
        Map<String, Long> byClass = new HashMap<>();

        try (RecordingFile rf = new RecordingFile(jfrPath)) {
            while (rf.hasMoreEvents()) {
                RecordedEvent e = rf.readEvent();
                String type = e.getEventType().getName();
                long bytes;
                if (type.equals("jdk.ObjectAllocationSample")) {
                    bytes = e.getLong("weight");
                } else if (type.equals("jdk.ObjectAllocationInNewTLAB")
                        || type.equals("jdk.ObjectAllocationOutsideTLAB")) {
                    bytes = e.getLong("allocationSize");
                } else {
                    continue;
                }
                String className = e.getClass("objectClass").getName();
                byClass.merge(className, bytes, Long::sum);
            }
        }

        byClass.entrySet().stream()
            .sorted(Map.Entry.<String, Long>comparingByValue().reversed())
            .limit(20)
            .forEach(e -> System.out.printf("  %,10d bytes  %s%n", e.getValue(), e.getKey()));
    }
}
```

### Ajustando o throttle para investigações específicas

Assim como o Módulo 1.1.1 gera um `.jfc` customizado para reduzir o `threshold` de eventos de lock, o mesmo padrão vale para elevar o throttle de alocação durante uma investigação:

```bash
jfr configure --input "$JAVA_HOME/lib/jfr/profile.jfc" --output alloc-hunt.jfc \
    jdk.ObjectAllocationSample#throttle=2000/s

java -XX:StartFlightRecording=settings=alloc-hunt.jfc,filename=alloc.jfr,duration=30s -jar app.jar
```

(Sintaxe e comportamento conferidos localmente: com o throttle elevado de 300/s — default de `profile.jfc` — para `2000/s`, o número de amostras em uma janela de 3 segundos subiu de ~450 esperadas para 6.046 capturadas, confirmando que o override é respeitado.) Throttle mais alto custa mais overhead — use apenas durante a investigação, nunca como configuração permanente.

### `jcmd GC.class_histogram`: snapshot, não taxa

```bash
jcmd <pid> GC.class_histogram | head -20
#  num     #instances    #bytes  class name (module)
#  ---     ----------    ------  -----
#    1:       2345678  93827120  byte[]
#    2:       1234567  19752072  java.lang.String
```

Isso mostra o que está **retido no heap agora** — não a taxa de alocação. Um histograma antes/depois de um intervalo aproxima o que sobreviveu, não tudo que foi alocado (objetos que já morreram e foram coletados não aparecem em nenhum dos dois snapshots). Use para investigar retenção/vazamento (Módulo 2.6.3), não allocation rate.

**Tabela 2.3.4-5 — Ferramenta por pergunta**

| Pergunta | Ferramenta | Granularidade |
|---|---|---|
| "De onde vêm os bytes alocados, por linha de código?" | `asprof -e alloc` | Stack trace completo, agregado por peso |
| "Qual a taxa de alocação sustentada, com overhead mínimo, em produção contínua?" | JFR `jdk.ObjectAllocationSample` | Amostrado, throttle fixo, sempre ligado |
| "Quanto exatamente esta thread desperdiçou em refills de TLAB?" | `-Xlog:gc+tlab=trace` | Por thread, por refill — janela curta |
| "O que está retido no heap agora?" | `jcmd GC.class_histogram` | Snapshot pontual, não taxa |
| "Qual a relação entre Eden alocado e intervalo entre GCs?" | GC log (Módulo 1.3.2) | Agregado, correlacionável com allocation rate |

---

## 6. Metodologia Prática

### Triagem: GC overhead alto — coletor ou aplicação?

```
GC overhead > 10-15% do tempo de CPU
│
├── 1. GC log: qual a taxa de alocação? (Eden alocado / intervalo entre Young GCs)
│      Módulo 1.3.2 tem o script de extração.
│
├── 2. Essa taxa é alta para o workload? (não há número universal — compare
│      com um baseline documentado do MESMO serviço, Módulo 1.1.1)
│
├── 3. asprof -e alloc por 30-60s em produção (overhead baixo, seguro)
│      → onde estão concentrados os bytes?
│
├── 4. Os sites identificados são código de aplicação evitável
│      (concatenação em loop, collect() descartável, boxing evitável)?
│      ├── SIM → otimizar o código (Seção 9); reperfilar; SÓ DEPOIS
│      │         considerar tuning de coletor se o overhead residual
│      │         ainda violar o SLO.
│      └── NÃO (alocação é inerente ao trabalho, ex.: deserializar
│                payloads grandes por natureza) → tuning de coletor
│                (heap sizing, escolha de coletor — Módulos 2.3.1-2.3.3)
│                é a alavanca certa.
│
└── 5. Nunca tune TLAB (Seção 6.1) esperando resolver overhead agregado —
       ver por quê abaixo.
```

### Por que ajustar flags de TLAB quase nunca é a resposta

As flags de TLAB (Tabela 2.3.4-3) controlam **como o desperdício é distribuído entre refills** — não quanto, no total, a aplicação aloca. Mesmo no pior caso de tuning de TLAB malfeito, o footprint em jogo é o `TLABWasteTargetPercent` do heap (default: 1%) — irrelevante frente a uma aplicação alocando GB/s de objetos evitáveis. Tocar essas flags é justificável em casos raros e específicos:

**Tabela 2.3.4-6 — Quando tocar flags de TLAB é (raramente) justificado**

| Sintoma específico | Flag candidata | Efeito esperado | Validação |
|---|---|---|---|
| Alocação de objetos de tamanho **fixo e grande** (próximo ao `desired_size` do TLAB), com `slow allocs` alto no log de trace | `TLABWasteTargetPercent` (aumentar) | TLABs maiores, menos refills para esse padrão específico | `-Xlog:gc+tlab=trace` antes/depois: `refills` deve cair |
| Milhares de threads de vida curta, cada uma pagando o custo de alocar/descartar um TLAB só para poucas alocações | `TLABMinSize`/arquitetura (repensar o pooling de threads, não a flag) | — | Geralmente é um problema de **design de concorrência**, não de TLAB |
| Diagnóstico de um bug suspeito no próprio subsistema de alocação (raro) | `ZeroTLAB=true` (diagnóstico, custo alto) | Detecta uso de memória não inicializada | Nunca em produção contínua |

Na esmagadora maioria dos casos de GC overhead alto, a ação correta é a Seção 9 (reduzir alocação no código), não esta tabela.

### Object pooling: quando vale a pena

Pool de objetos era uma técnica essencial quando a alocação era comparativamente cara (JVMs anteriores ao TLAB amplamente adotado). Hoje, o fast path do TLAB é próximo de gratuito para objetos pequenos e de vida curta — pooling desses objetos troca um custo desprezível (bump pointer) por um custo real (sincronização de acesso ao pool, limpeza de estado, risco de "estado antigo" vazando entre usos).

**Tabela 2.3.4-7 — Matriz de decisão para pooling**

| Condição | Pool vale a pena? |
|---|---|
| Objeto pequeno (< 200 bytes), vida curta, sem custo de inicialização | Não — TLAB já é mais barato que qualquer pool |
| Objeto caro de construir (conexão, socket, buffer de I/O nativo) | Sim — o custo evitado não é de alocação, é de inicialização |
| Objeto grande (> 1 KB) alocado em alta frequência sustentada, sem estado externo caro | Avaliar caso a caso — meça antes e depois com `asprof -e alloc`, não assuma |
| Taxa de hit do pool esperada < 90% | Não — a fração de miss paga o custo do pool sem colher o benefício |

> **Checkpoint 3.** Um `DataPoint(String name, double value, long timestamp)` — um record simples, sem custo de inicialização — está sendo pooleado com `ConcurrentLinkedQueue<DataPoint>`. Provavelmente ajuda ou atrapalha?
>
> <details><summary>Resposta</summary>
>
> Provavelmente atrapalha. Um record pequeno sem custo de inicialização é exatamente o caso em que o fast path do TLAB já é mais barato que qualquer operação de pool (que envolve, no mínimo, uma operação atômica na fila concorrente para pegar/devolver o objeto — mais caro que um bump pointer). O pool aqui troca uma alocação quase-gratuita por sincronização real, sem nenhum ganho compensatório, e ainda introduz risco de estado residual entre reusos.
> </details>

---

## 7. Hands-on / Laboratório

### Objetivo

Observar, com `asprof -e alloc`, os principais sites de alocação de uma aplicação com anti-patterns intencionais; aplicar as correções da Seção 9; medir a redução de allocation rate e o ganho de throughput.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
asprof:   async-profiler 4.x (baseline do curso — Módulo 1.6.1)
CPU:      mínimo 2 núcleos
RAM:      mínimo 1 GB disponível para a JVM do lab
SO:       Linux x86-64 (referência); macOS/aarch64 funcionam,
          números absolutos diferem, a razão entre variantes não.
Tempo:    ~45-60 minutos (compilação + 4 perfis de 30s + análise)
```

### Container (`AMBIENTE_LAB = container`)

```dockerfile
FROM eclipse-temurin:25-jdk

ARG ASPROF_VERSION=4.0
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && curl -L "https://github.com/async-profiler/async-profiler/releases/download/v${ASPROF_VERSION}/async-profiler-${ASPROF_VERSION}-linux-x64.tar.gz" \
       | tar xz -C /opt \
    && mv /opt/async-profiler-${ASPROF_VERSION}-linux-x64 /opt/async-profiler \
    && rm -rf /var/lib/apt/lists/*

ENV PATH="/opt/async-profiler:${PATH}"
WORKDIR /lab
COPY *.java ./
RUN javac *.java

ENTRYPOINT ["/bin/bash"]
```

```bash
docker build -t lab-2.3.4 .
docker run --rm -it --cap-add SYS_ADMIN lab-2.3.4
# no host, se necessário: sysctl kernel.perf_event_paranoid=1
```

### Código do laboratório

**Listing 2.3.4-1 — `AllocationLab.java`** (com anti-patterns intencionais — diagnostique antes de olhar `AllocationLabOptimized`)

```java
import java.util.*;
import java.util.stream.*;

public class AllocationLab {

    record DataPoint(String name, double value, long timestamp) {}

    static List<DataPoint> generateData(int n) {
        List<DataPoint> data = new ArrayList<>(); // sem capacidade pré-dimensionada
        for (int i = 0; i < n; i++) {
            // Anti-padrão 1: concatenação em loop — uma nova String por iteração
            String name = "metric_" + (i % 100) + "_" + (i % 10);
            data.add(new DataPoint(name, Math.random(), System.currentTimeMillis()));
        }
        return data;
    }

    static Map<String, Double> aggregateByName(List<DataPoint> data) {
        // Anti-padrão 2: groupingBy + averagingDouble aloca um Map de listas
        // intermediárias antes de colapsar para médias
        return data.stream()
            .collect(Collectors.groupingBy(
                DataPoint::name,
                Collectors.averagingDouble(DataPoint::value)));
    }

    static String formatReport(Map<String, Double> aggregated) {
        // Anti-padrão 3: concatenação de String acumulada em loop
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
            if (iterations % 50 == 0) {
                System.out.println("Iterations: " + iterations
                    + " in " + (System.currentTimeMillis() - startMs) + "ms"
                    + " (report length=" + report.length() + ")");
            }
        }
    }
}
```

**Listing 2.3.4-2 — `AllocationLabOptimized.java`** (aplica as três correções — a versão anterior deste lab referenciava este arquivo sem defini-lo)

```java
import java.util.*;

public class AllocationLabOptimized {

    record DataPoint(String name, double value, long timestamp) {}

    // Correção 1: nomes de métrica finitos (1.000 combinações) — cache em vez de
    // reconcatenar a cada iteração. Elimina a alocação de String por linha.
    private static final String[] NAME_CACHE = new String[1_000];
    static {
        for (int i = 0; i < 1_000; i++) {
            NAME_CACHE[i] = "metric_" + (i % 100) + "_" + (i % 10);
        }
    }

    static List<DataPoint> generateData(int n) {
        // Correção 2: capacidade pré-dimensionada — sem realocação de backing array
        List<DataPoint> data = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            data.add(new DataPoint(NAME_CACHE[i % 1_000], Math.random(), System.currentTimeMillis()));
        }
        return data;
    }

    static Map<String, double[]> aggregateByName(List<DataPoint> data) {
        // Correção 3: acumular soma+contagem em um double[2] por chave, sem
        // Map<String, List<Double>> intermediário do groupingBy/averagingDouble
        Map<String, double[]> acc = new HashMap<>(128);
        for (DataPoint dp : data) {
            double[] slot = acc.computeIfAbsent(dp.name(), k -> new double[2]);
            slot[0] += dp.value();
            slot[1] += 1;
        }
        return acc;
    }

    static String formatReport(Map<String, double[]> aggregated) {
        // Correção 4: StringBuilder pré-dimensionado, sem += em loop
        StringBuilder sb = new StringBuilder(aggregated.size() * 32 + 16);
        sb.append("Report:\n");
        for (Map.Entry<String, double[]> entry : aggregated.entrySet()) {
            double avg = entry.getValue()[0] / entry.getValue()[1];
            sb.append(entry.getKey()).append(": ").append(String.format("%.4f", avg)).append('\n');
        }
        return sb.toString();
    }

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        int iterations = 0;
        long startMs = System.currentTimeMillis();

        while (true) {
            List<DataPoint> data = generateData(10_000);
            Map<String, double[]> aggregated = aggregateByName(data);
            String report = formatReport(aggregated);
            iterations++;
            if (iterations % 50 == 0) {
                System.out.println("Iterations: " + iterations
                    + " in " + (System.currentTimeMillis() - startMs) + "ms"
                    + " (report length=" + report.length() + ")");
            }
        }
    }
}
```

### Exercício de diagnóstico (antes de rodar)

1. Leia `AllocationLab.java` linha a linha e liste todas as alocações por iteração de `generateData`/`aggregateByName`/`formatReport`.
2. Preveja qual das três funções domina o total de bytes alocados por iteração — justifique com o tamanho relativo dos objetos envolvidos, não só a contagem.
3. Descreva que evidência de `asprof -e alloc` confirmaria ou refutaria sua previsão.

### Execução

```bash
javac AllocationLab.java AllocationLabOptimized.java

java AllocationLab &
PID=$!
asprof -e alloc -d 30 -f alloc-before.html $PID
kill $PID

java AllocationLabOptimized &
PID=$!
asprof -e alloc -d 30 -f alloc-after.html $PID
kill $PID
```

### Critério de sucesso

**Tabela 2.3.4-8 — Rubrica do laboratório**

| Critério | Condição |
|---|---|
| Identificação correta dos sites de alocação dominantes em `AllocationLab` | As três funções aparecem no flame graph com proporção compatível com a análise da Seção 7.4 |
| Redução de allocation rate (`asprof -e alloc`, bytes/segundo agregados) | ≥ 60% de redução em `AllocationLabOptimized` |
| Aumento de throughput (iterações/segundo, ambos com `-Xmx256m`) | ≥ 25% de aumento |
| Explicação da causa | Uma frase por correção: qual alocação ela elimina e por quê |

> **Medido:** os números acima são a ordem de grandeza que **você** deve obter ao rodar este lab no seu ambiente — não uma medição pré-colhida. A redução exata de allocation rate depende de quão desbalanceados estão os três anti-patterns no seu hardware; registre os seus números como o primeiro baseline deste módulo.

### Exercícios de extensão

1. Rode `AllocationLab` com `-Xlog:gc+tlab=trace:file=tlab-before.log` por 10 segundos e conte quantas linhas de `refills` aparecem. Repita com `AllocationLabOptimized`. A diferença é proporcional à redução de allocation rate?
2. Habilite `jdk.ObjectAllocationInNewTLAB`/`OutsideTLAB` explicitamente (via `.jfc` customizado) em uma gravação curta e compare o volume de eventos com uma gravação de mesma duração usando apenas `jdk.ObjectAllocationSample` padrão. Quantas vezes maior é o arquivo `.jfr` do primeiro?

---

## 8. Casos Reais

### "O gateway que serializava o dobro do necessário"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um API gateway deserializava o payload de entrada, enriquecia alguns campos, e reserializava para repassar ao serviço downstream — a cada requisição. `asprof -e alloc` por 30 segundos, sob carga representativa de produção, mostrou:

```
Top allocators (% de bytes):
35%  com.fasterxml.jackson.core.util.TextBuffer          → char[]
28%  com.fasterxml.jackson.databind.node.ObjectNode       → HashMap$Node
18%  java.lang.String                                     → char[]/byte[]
12%  com.fasterxml.jackson.core.io.SegmentedStringWriter   → byte[]
```

Taxa de alocação agregada: ~800 MB/s, com 93% atribuível ao ciclo completo de deserialização/reserialização de JSON. A causa raiz não era um bug — era arquitetural: o gateway não precisava do payload como uma árvore de objetos Java navegável (`ObjectNode`) para o que fazia (adicionar três campos e repassar); precisava apenas localizar e inserir alguns campos.

**Solução:** para o caminho interno (gateway → serviço downstream, ambos sob controle da mesma equipe), substituir JSON por um formato binário (Protobuf) eliminou o ciclo completo de parse-para-árvore/serialize-de-árvore. Nas bordas do sistema — onde clientes externos ainda enviam JSON — a deserialização permaneceu, mas sem o passo intermediário de reserialização. Allocation rate caiu para a faixa de 80 MB/s (redução de ordem de grandeza); GC overhead, de ~18% para ~2%.

**Lição metodológica:** o profile de alocação não apenas localizou a classe culpada (`ObjectNode`) — revelou que o *padrão de uso* da biblioteca (árvore genérica navegável, quando uma transformação pontual bastaria) era a causa, não a biblioteca em si. Trocar de biblioteca JSON teria dado um ganho menor; mudar a necessidade de ter uma árvore genérica deu o ganho real.

### "O log parametrizado que ainda alocava"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** A aritmética abaixo é derivada com premissas explícitas — reproduza com JOL/`asprof` para conferir contra o seu hardware; não é uma medição publicada.

Um serviço registrava uma métrica por evento processado, a 10.000 eventos/segundo:

```java
log.info("Metric: " + metricName + " = " + value + " at " + timestamp);
// value: double, timestamp: long
```

A hipótese inicial da equipe — replicando um erro comum em material de performance desatualizado — foi que essa linha "faz boxing de `value` e `timestamp`". **Isso está errado**: desde o JDK 9 (JEP 280), toda a expressão de concatenação é compilada em **um único** `invokedynamic` para `StringConcatFactory`, cujo `MethodHandle` gerado tem overloads para tipos primitivos — não há boxing de `double`/`long` aqui, com ou sem `invokedynamic` (mesmo o `StringBuilder` manual pré-JDK 9 tem `append(double)`/`append(long)`). O custo real por chamada é mais modesto: um objeto `String` final mais o `byte[]` que guarda seu conteúdo (compact strings, JEP 254) — na ordem de **2 objetos por chamada**, não os "~6" que a intuição de boxing sugeriria.

Estimando com premissas explícitas: nome de métrica + valor formatado + timestamp produzem uma string final de ~70-80 caracteres; com compact strings (conteúdo Latin-1, 1 byte/char), o `byte[]` de conteúdo tem ~70-80 bytes, mais ~16 bytes de header de array; o objeto `String` em si soma tipicamente ~24 bytes (com compressed oops, default no baseline — Módulo 1.2.1). Total aproximado por chamada: **~110-120 bytes**. A 10.000 chamadas/s: **~1,1-1,2 MB/s** — muito abaixo de qualquer número que justificasse, isoladamente, uma investigação de GC.

O time trocou para logging parametrizado mesmo assim:

```java
log.info("Metric: {} = {} at {}", metricName, value, timestamp);
```

**O detalhe que a equipe só percebeu depois:** essa chamada usa a assinatura `info(String, Object...)`. Passar `value` (double) e `timestamp` (long) para um parâmetro `Object...` **força boxing** — Java precisa converter os primitivos para `Double`/`Long` para caber no array de `Object`, e essa conversão acontece **incondicionalmente**, antes mesmo de `info()` decidir se o nível está habilitado. A alocação evitada pela troca não foi a de boxing (que passou a existir, e não existia antes) — foi a de eventuais formatações mais caras que o `MessageFormatter` do SLF4J faria apenas quando o nível estiver de fato ativo (relevante quando os argumentos são objetos complexos com `toString()` caro, não quando são um `String` e dois primitivos simples).

**Lição metodológica:** "usar logging parametrizado" não é uma correção universal de alocação — é uma correção para o custo de **formatar strings quando o nível está desabilitado**. Quando os argumentos já são baratos de concatenar e o nível costuma estar habilitado (como em `INFO` de produção), a troca pode não render nada, ou até regredir ligeiramente por causa do boxing de varargs. A ação que teria dado sinal real aqui era medir a allocation rate antes de mudar qualquer coisa — 1,1 MB/s não justificava a investigação para começo de conversa; o tempo de engenharia foi gasto em uma correção para um problema que a própria medição, se tivesse sido feita primeiro, mostraria não valer a pena perseguir.

---

## 9. Anti-patterns

### Anti-pattern 1 — Poolear objetos pequenos e baratos

```java
// Custo: sincronização da fila do pool + risco de estado residual
// Benefício: negativo — o fast path do TLAB já é mais barato que qualquer pool
Pool<DataPoint> pool = new ConcurrentObjectPool<>(DataPoint::new, 1000);
DataPoint dp = pool.borrow();
dp.set(timestamp, value);
process(dp);
pool.giveBack(dp);  // fácil de esquecer → vazamento de slots do pool
```

Ver Tabela 2.3.4-7 para a matriz de decisão completa.

### Anti-pattern 2 — Tratar TLAB refill como fonte de picos de latência (folclore, item 21 da lista do curso)

Diagnóstico incorreto recorrente: "o p99 tem picos correlacionados com alocação alta, logo é o refill de TLAB que está caro". O refill é sub-microssegundo (Seção 3); um pico de milissegundos correlacionado com alocação alta é, com folga, mais provável de ser uma **Young GC** disparada pelo Eden ficando cheio — evento de camada diferente e custo muito maior. Confirme com o GC log (Módulo 1.3.2): se os picos de p99 se alinham com entradas de `Pause Young` no log unificado, a causa é a coleta, não o refill. Investir em "otimizar TLAB" quando a causa é a taxa de alocação alimentando Young GCs frequentes não move a métrica.

### Anti-pattern 3 — `String.intern()` como cache implícito

```java
// intern() adiciona ao String Pool — desde o JDK 7 (JDK-6962931), o pool vive
// no heap regular (Young/Old), não mais na PermGen. Isso significa que ele
// PARTICIPA da coleta normal — mas ainda assim cresce sem limite se você
// internar strings de alta cardinalidade (ex.: IDs de usuário, não valores fixos).
String key = userInput.intern();
```

Antes do JDK 7, o String Pool vivia na PermGen, e o risco associado era `OutOfMemoryError: PermGen space` sob alta cardinalidade — o motivo histórico do medo de `intern()`. Desde o JDK 7, o risco mudou de natureza (pressão no heap regular, não mais um espaço de tamanho fixo separado), mas não desapareceu: internar strings de alta cardinalidade ainda infla o pool sem necessidade. Prefira um `Map<String, String>` de cache explícito, com política de eviction sob seu controle, quando o objetivo é deduplicar.

### Anti-pattern 4 — Confiar cegamente em escape analysis para eliminar alocação

```java
long count = list.stream()
    .filter(x -> x > 0)
    .mapToInt(Integer::intValue)
    .filter(x -> x < 100)
    .count();
```

Cada estágio do pipeline aloca um objeto de stream. O compilador **pode** eliminar essas alocações via scalar replacement quando a escape analysis do C2 confirma que os objetos intermediários não escapam do método — mas essa análise **falha na maioria dos casos candidatos** em código real: é sensível a inlining (um call site não embutido fecha a fronteira da análise), a deoptimização, e à forma exata do código (Módulo 1.4.2, item 18 da Lista de Caça ao Folclore do curso). "O JIT deve estar eliminando isso" não é uma hipótese verificada — é uma torcida. Confirme com `asprof -e alloc` ou JMH `-prof gc` (Módulo 1.6.3) antes de assumir que um pipeline de streams em hot path é "gratuito".

### Anti-pattern 5 — `finalize()` para cleanup

```java
// finalize() está deprecada para remoção desde o JDK 18 (JEP 421).
// Objetos com finalize() sobrescrito são movidos para uma fila de
// finalização antes de poderem ser coletados — vida útil estendida,
// e portanto maior custo de coleta, mesmo quando o objeto já é lixo lógico.
@Override
protected void finalize() { cleanup(); }
```

Use `java.lang.ref.Cleaner`, try-with-resources, ou (para memória nativa) `Arena`/`MemorySegment` da FFM API (Módulo 2.2.2 e Pilar 2) — nenhum desses estende a vida do objeto gerenciado.

---

## 10. Checklist Operacional

### Antes de investigar GC overhead alto

- [ ] GC log das últimas horas revisado: qual a taxa de alocação (Eden alocado / intervalo entre Young GCs)?
- [ ] Baseline documentado de allocation rate para este serviço, sob carga comparável (Módulo 1.1.1)
- [ ] `asprof` disponível e testado no ambiente-alvo, com permissão de `perf_event_paranoid` adequada se em container

### Durante a coleta de um perfil de alocação

- [ ] `asprof -e alloc` rodado por pelo menos 30 segundos, sob carga representativa
- [ ] Se usando JFR: confirmado que `jdk.ObjectAllocationSample` está habilitado (é o default em `default.jfc`/`profile.jfc`) — não confundir com os eventos legados desabilitados
- [ ] `-Xlog:gc+tlab=trace` (não `tlab=trace`, que falha) usado apenas em janela curta, nunca como configuração permanente

### Ao interpretar o resultado

- [ ] Distinguido: alocação de objetos que morrem jovens (churn) vs. alocação que promove (comparar com taxa de promoção do GC log)
- [ ] Verificado se um pico de latência correlacionado com alocação é, de fato, uma Young GC no GC log — não atribuído a "TLAB" sem essa confirmação
- [ ] Sites de alocação identificados mapeados para código de aplicação evitável vs. trabalho inerente ao workload

### Antes de aplicar uma correção

- [ ] Hipótese específica: "a alocação em [X] responde por [Y]% do total porque [Z]"
- [ ] Correção proposta reperfilada depois de aplicada — não assumida como bem-sucedida só porque o código "parece melhor"
- [ ] Se a correção envolve pooling: confirmado contra a Tabela 2.3.4-7 que o objeto tem custo de inicialização real, não é pequeno e barato

---

## 11. Deep Dive

### A fórmula completa de `resize()`

A Seção 3 mostrou o cálculo do limite de waste. O tamanho-alvo (`desired_size`) do próprio TLAB também é recalculado adaptativamente, quando `ResizeTLAB=true` (default). Do código-fonte (`threadLocalAllocBuffer.cpp`, resumido):

```cpp
void ThreadLocalAllocBuffer::resize() {
  size_t capacity_in_words = Universe::heap()->tlab_capacity() / HeapWordSize;
  float alloc_fraction = _allocation_fraction.average();  // EMA por thread
  size_t alloc = (size_t)(alloc_fraction * capacity_in_words);
  size_t new_size = alloc / _target_num_refills;
  new_size = clamp(new_size, min_size(), max_size());
  set_desired_size(align_object_size(new_size));
  set_refill_waste_limit(initial_refill_waste_limit());
}
```

Onde `_target_num_refills = 100 / (2 * TLABWasteTargetPercent)` — com o default `TLABWasteTargetPercent=1`, isso dá **50 refills-alvo** por ciclo de ajuste. `alloc_fraction` é uma média móvel exponencial (peso controlado por `TLABAllocationWeight`, default `35`) da fração da capacidade total de TLABs que **esta thread especificamente** historicamente consome — threads que alocam mais recebem TLABs maiores, proporcionalmente, sem qualquer coordenação explícita entre threads. O resultado é um sistema que se auto-calibra: threads alocando pouco recebem TLABs pequenos (menos desperdício se ficarem ociosas); threads alocando muito recebem TLABs maiores (menos refills, menos overhead agregado).

### FFM API: alocação que o allocation profiling não vê

A partir do Pilar 2 (FFM API, Projeto Panama, JEP 454, final no JDK 22): memória alocada via `Arena.allocate()`/`MemorySegment` é **nativa**, fora do heap gerenciado — não passa por TLAB, não aparece em `asprof -e alloc` nem em `jdk.ObjectAllocationSample`. Se seu serviço usa FFM para buffers off-heap (comum em I/O de alta performance, Pilar 7), um crescimento de footprint nativo não vai aparecer em nenhuma das ferramentas deste módulo — a ferramenta correta é NMT (Native Memory Tracking, `-XX:NativeMemoryTracking=summary`, Módulo 2.7.1). É outra instância do princípio "distinguir camadas" (Camada 7 deste curso): allocation profiling de heap é cego a alocação nativa por construção, não por limitação de configuração.

### Compact Object Headers e o tamanho do objeto médio

O JDK 25 entrega os **Compact Object Headers** como *product feature* (JEP 519 — Projeto Lilliput), desligados por padrão (`-XX:+UseCompactObjectHeaders` para habilitar). Com a flag ligada, o header de objeto cai de 96–128 bits para **64 bits**. Isso não muda o mecanismo de TLAB — mas muda a **aritmética de allocation rate**: em um workload dominado por objetos pequenos (o caso típico de object churn alto, Seção 2), reduzir o header em ~8 bytes por objeto pode reduzir a allocation rate agregada em uma fração não desprezível, sem tocar uma linha de código de aplicação. Vale medir com `-XX:+UseCompactObjectHeaders` em um workload de object churn alto antes de assumir que só refatoração de código resolve.

> **Específico de versão (JDK 25):** Compact Object Headers é **product**, mas **não é o default**. Habilitar exige a flag explícita, e vale validar compatibilidade com qualquer código que dependa do layout de header antigo (ex.: bibliotecas de serialização de baixo nível, JNI que lê o header diretamente — raro, mas existe).

---

## 12. Exercícios

### Básico

**B1 — Mecanismo do fast path**

Explique, em termos do algoritmo (não de analogia), por que a alocação via TLAB não precisa de lock nem de CAS no caso comum. O que exatamente é comparado e atualizado no fast path?

**B2 — Diferenciação de camada**

Um colega diz: "o TLAB estourou, por isso a requisição demorou 40ms a mais". Aponte o erro de camada nessa frase e reformule a hipótese corretamente.

**B3 — TLABRefillWasteFraction**

Em uma frase: o que `TLABRefillWasteFraction` controla, e o que ele **não** controla?

---

### Intermediário

**I1 — Eventos de JFR**

Você habilita `jdk.ObjectAllocationInNewTLAB` explicitamente e grava por 60 segundos em produção sob carga real. Comparado a usar apenas `jdk.ObjectAllocationSample` (default), o que você espera que aconteça com (a) o tamanho do arquivo `.jfr` e (b) o overhead de CPU da gravação? Por quê?

**I2 — Por quê**

Por que um objeto maior que `ThreadLocalAllocBuffer::max_size()` nunca passa pelo caminho de refill de TLAB, independentemente de qualquer configuração de `TLABRefillWasteFraction`?

**I3 — O que aconteceria se**

Se você rodasse uma aplicação com `-XX:-UseTLAB` (desabilitando TLABs inteiramente) em um servidor com 32 threads alocando concorrentemente, o que aconteceria com o throughput de alocação, e por quê, em termos do mecanismo exposto na Seção 3?

---

### Avançado

**A1 — Diagnóstico completo**

Um serviço tem GC overhead de 20% e p99 com picos periódicos. `asprof -e alloc` mostra 70% dos bytes alocados como `byte[]`. Descreva: (a) as três causas mais prováveis de alocação massiva de `byte[]` em uma aplicação Spring Boot típica; (b) como você distinguiria qual delas é a responsável, usando apenas as ferramentas deste módulo; (c) que evidência confirmaria que o pico de p99 é causado por Young GC alimentada por essa alocação, e não por outra causa concorrente (ex.: um job batch competindo por CPU no mesmo horário).

**A2 — Refatoração e validação**

Um pipeline processa 100.000 eventos/segundo. `asprof -e alloc` mostra `HashMap$Node` como 40% do total — cada evento cria um `HashMap` temporário de ~5 entradas para metadados, usado apenas durante o processamento daquele evento. Proponha duas estratégias de redução de alocação, compare os trade-offs, e descreva exatamente que medição (antes/depois, com qual ferramenta) validaria que a estratégia escolhida funcionou — não apenas "parece mais rápido".

---

<details>
<summary>Gabarito comentado</summary>

**B1:** O fast path compara `top + size` contra `end` (ambos ponteiros locais à thread, não compartilhados) e, se couber, atualiza `top` para `top + size`. Como `top` e `end` pertencem exclusivamente a esta thread — nenhuma outra thread os lê ou escreve —, não há necessidade de lock nem de operação atômica: é uma leitura, uma soma e uma escrita em memória privada da thread, tipicamente 2-5 instruções de máquina.

**B2:** O erro é atribuir a um evento sub-microssegundo (o refill) um custo de dezenas de milissegundos. O refill em si não pausa a aplicação por 40ms. A reformulação correta: "o Eden encheu e disparou uma Young GC, que pausou a aplicação por ~40ms" — dois eventos distintos, e o segundo (não o refill) é o candidato real ao custo observado. Confirme comparando o timestamp do pico com o GC log.

**B3:** Controla quanto espaço não utilizado (`waste`) a JVM tolera perder ao decidir descartar o TLAB atual e obter um novo, no momento de um refill (`initial_refill_waste_limit = desired_size / TLABRefillWasteFraction`). Não controla o limiar de tamanho a partir do qual um objeto é "grande demais para qualquer TLAB" — esse limiar é `ThreadLocalAllocBuffer::max_size()`, derivado da capacidade de alocação do heap/coletor, independente dessa flag.

**I1:** (a) O arquivo cresce proporcionalmente à taxa de alocação real, sem teto — um evento por refill e um evento por alocação fora de TLAB, sem amostragem nem throttle; sob carga real isso pode ser ordens de magnitude maior que a gravação com `jdk.ObjectAllocationSample` (que tem throttle fixo, ex. 300/s em `profile.jfc`, independentemente da taxa de alocação real). (b) O overhead de CPU também sobe de forma proporcional à taxa de alocação, ao contrário do custo aproximadamente constante do evento amostrado — porque cada refill/alocação-fora-de-TLAB individual gera trabalho de registro de evento, sem limite superior.

**I2:** Porque a decisão de "grande demais para TLAB" acontece **antes** de qualquer lógica de refill ser considerada — é um teste de tamanho contra um limite fixo (`max_size()`) que direciona a alocação direto para `mem_allocate_outside_tlab()`. `TLABRefillWasteFraction` só entra em jogo *depois* que a JVM já decidiu que o objeto poderia, em princípio, caber em algum TLAB — ele nunca é consultado para objetos que falham nesse primeiro teste de tamanho.

**I3:** O throughput de alocação despencaria — a ordem de grandeza medida por Shipilëv (*JVM Anatomy Quark #4*) é ~10× de degradação com uma thread e ~20× com duas, e o efeito piora com mais threads concorrentes. O mecanismo: sem TLAB, toda alocação de todas as 32 threads compete pelo único bump-pointer compartilhado do Eden, exigindo uma operação atômica (CAS, com possível retry sob contenção) por alocação individual — o custo que o TLAB existe para eliminar completamente no caso comum.

**A1:** (a) Três causas típicas: (i) serialização/deserialização (Jackson, Protobuf) — cada campo de texto vira `byte[]`/`char[]` intermediário; (ii) buffers de I/O (leitura de `InputStream`, `BufferedReader`) — implementações internas alocam `byte[]` para buffering; (iii) compressão/hashing de payloads (ex.: cálculo de checksum ou GZIP por requisição). (b) Com apenas as ferramentas deste módulo: o stack trace completo no flame graph de `asprof -e alloc` já aponta o pacote/classe responsável (`com.fasterxml.jackson.*` vs. `java.io.*` vs. uma classe de utilitário própria) — não é necessário adivinhar, a pilha de chamadas está no próprio evento. (c) Correlacionar os timestamps dos picos de p99 com entradas `Pause Young` no GC log (Módulo 1.3.2); se os picos coincidem consistentemente com essas entradas E não com, por exemplo, o horário fixo de um cron job, a causa é a Young GC alimentada pela alocação de `byte[]` — descartando a hipótese concorrente do job batch, que produziria picos correlacionados com um horário fixo, não com o volume de alocação.

**A2:** Estratégia 1 — usar um record ou classe fixa com os 5 campos nomeados em vez de `HashMap<String,Object>`, se os campos são conhecidos em tempo de compilação: elimina `HashMap$Node` inteiramente (uma alocação por evento em vez de até 5+1). Trade-off: perde flexibilidade se os metadados variam por tipo de evento. Estratégia 2 — passar os metadados como parâmetros de método ao longo do pipeline em vez de agregá-los em um objeto: zero alocação de container, mas assinaturas de método mais longas e menor composabilidade se o pipeline tiver muitos estágios. Validação: reperfilar com `asprof -e alloc` nas mesmas condições de carga e confirmar que `HashMap$Node` (ou o que o substituiu) caiu proporcionalmente na distribuição de bytes — e medir o throughput (eventos/segundo) antes/depois sob a mesma carga, não apenas a ausência do site de alocação no flame graph, porque uma redução de alocação sem ganho de throughput mensurável sugere que a alocação não era, de fato, o gargalo dominante.

</details>

---

## 13. Resumo Executivo

- **TLAB refill e Young GC são eventos de camadas diferentes.** Refill é sub-microssegundo, local à thread, sem stop-the-world. Um pico de p99 de milissegundos correlacionado com alocação é, com folga, mais provável de ser Young GC — confirme no GC log antes de atribuir a TLAB.
- **`TLABRefillWasteFraction` controla tolerância a desperdício no refill** (`initial_refill_waste_limit = desired_size / TLABRefillWasteFraction`), não o limiar de "objeto grande demais para TLAB" — esse é `ThreadLocalAllocBuffer::max_size()`, derivado da capacidade do heap, não configurável via essa flag.
- **`jdk.ObjectAllocationSample` (JDK 16, JDK-8257602) é o evento que a infraestrutura da JEP 331 (JDK 11) entrega ao JFR** — amostrado, com throttle adaptativo (150/s em `default.jfc`, 300/s em `profile.jfc`), habilitado por default. Os eventos `jdk.ObjectAllocationInNewTLAB`/`OutsideTLAB` são o mecanismo mais antigo, sem throttle, desabilitados por default desde então.
- **`-Xlog:tlab=trace` não é um tag set válido** — o correto é `-Xlog:gc+tlab=trace` (ou `tlab*=trace`). As antigas `-XX:+TraceTLAB`/`-XX:+PrintTLAB` não existem em nenhum JDK moderno.
- **Allocation profiling mede o que é alocado, não o que vira garbage.** Separe churn (nasce e morre jovem — geralmente inofensivo em volume moderado) de promoção (sobrevive e vai para Old Gen — mais caro) comparando com a taxa de promoção do GC log.
- **Reduzir a taxa de alocação da aplicação tem, tipicamente, maior impacto no GC overhead do que qualquer ajuste de parâmetros do coletor.** Tunar TLAB especificamente quase nunca é a alavanca certa — o footprint em jogo (`TLABWasteTargetPercent`, default 1% do heap) é irrelevante frente a alocação evitável em código.
- **Escape analysis falha na maioria dos casos candidatos em código real** (Módulo 1.4.2) — não assuma que o JIT eliminou uma alocação de pipeline de streams; meça com `asprof -e alloc` ou JMH `-prof gc`.
- **Pooling de objetos pequenos e baratos geralmente piora, não melhora, a performance** — o fast path do TLAB já é mais barato que qualquer sincronização de pool. Pooling vale a pena para objetos com custo real de inicialização (conexões, buffers nativos), não para DTOs.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.4.1

Este módulo tratou a alocação como um problema observável e mensurável — onde os objetos nascem, e a que custo agregado. O **Módulo 2.4.1 — `-XX:+PrintCompilation` e Inlining** volta para a pergunta que ficou em aberto na Seção 9 deste módulo: *quando* o compilador consegue, de fato, eliminar uma alocação via scalar replacement, e quando ele desiste. A Seção 4 deste módulo mostrou o mecanismo de alocação assumindo que ela *acontece*; o 2.4.1 mostra as condições sob as quais o C2 decide que ela **não precisa** acontecer — e por que essa decisão depende inteiramente de inlining bem-sucedido.

### O que você aprenderá

- Como ler a saída de `-XX:+PrintCompilation` para saber se um método foi compilado, em qual tier, e se sofreu deoptimização.
- As heurísticas de inlining do C2 (`MaxInlineSize`, `FreqInlineSize`) e por que um método "too big" no caminho quente fecha a porta para escape analysis.
- Como usar `-XX:+PrintInlining` para ver, método a método, por que uma chamada específica não foi embutida.

### Evolução de conhecimento

Neste módulo você aprendeu **onde medir** e **como interpretar** allocation profiling — a superfície observável do problema. No 2.4.1 você vai ao nível abaixo: **por que** o compilador decide alocar ou não alocar, o que fecha essa decisão, e como verificar isso diretamente na saída do compilador, não por inferência a partir do comportamento observado em runtime.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Aleksey Shipilëv — *JVM Anatomy Quark #4: TLAB Allocation* (shipilev.net/jvm/anatomy-quarks/4-tlab-allocation/) | Post técnico | Fonte primária do fast path, do custo medido de desabilitar TLABs, e do mecanismo de bump-pointer. Base da Seção 3. |
| Aleksey Shipilëv — *JVM Anatomy Quark #5: TLABs and Heap Parsability* (shipilev.net/jvm/anatomy-quarks/5-tlabs-and-heap-parsability/) | Post técnico | Explica por que TLABs retirados precisam de filler objects — a peça que a Seção 4 usa para justificar heap parsability. |
| JEP 331 — Low-Overhead Heap Profiling (openjdk.org/jeps/331) | JEP | A extensão JVMTI real que a Seção 4 descreve — leia o "Motivation" para entender o problema pela ótica de quem a projetou. |
| JDK-8257602 (Java Bug System) — *Introduce JFR Event Throttling and new jdk.ObjectAllocationSample event* | Issue/changelog | A entrega concreta ao JFR, no JDK 16, com o throttle adaptativo. |
| Código-fonte OpenJDK — `src/hotspot/share/gc/shared/threadLocalAllocBuffer.{hpp,cpp}`, `memAllocator.cpp` (github.com/openjdk/jdk) | Source | Fonte primária absoluta para a mecânica exata de refill, waste limit e resize — todas as fórmulas da Seção 11 vêm daqui. |
| async-profiler — `docs/ProfilingModes.md` (github.com/async-profiler/async-profiler) | Documentação | Confirma o mecanismo de notificação TLAB-based do modo `alloc`, distinto do `jdk.ObjectAllocationSample`. |
| Raoul-Gabriel Urma, Mario Fusco, Alan Mycroft — *Modern Java in Action* (Manning, 2018) | Livro | Capítulo sobre streams — quando um pipeline de `Stream` vale a pena e quando um loop imperativo aloca menos, relevante ao Anti-pattern 4. |
| Módulo 1.4.2 deste curso — Inlining e Escape Analysis | Módulo do curso | Aprofunda por que a escape analysis falha na maioria dos casos candidatos — pré-requisito conceitual do Anti-pattern 4 daqui. |
| Módulo 2.3.1 deste curso — G1GC Internals | Módulo do curso | Mecânica de regiões Eden e humongous objects, referenciada na Seção 4 e na Tabela 2.3.4-4. |

---

## Changelog da Reescrita

Reescrita completa (`MODO = Reescrever`, Camada 12) a partir do veredito de auditoria "PRECISA REESCRITA" (12 achados, densidade 23% do piso do curso). Mudanças aplicadas, com a severidade original entre parênteses:

- **Estrutura:** migrado do template de 11 seções para as 14 seções da Camada 6 (🟡 Importante — não bloqueante isoladamente, mas correlacionado com a rasidão geral do módulo). Adicionados objetivos de aprendizagem, três checkpoints intermediários com resposta em `<details>`, e esta seção de changelog.
- **Mecânica de `TLABRefillWasteFraction` corrigida (🔴 Bloqueante).** A flag rege `initial_refill_waste_limit = desired_size / TLABRefillWasteFraction` — a tolerância a desperdício no momento de decidir se um TLAB é retirado — não o limiar de "objeto grande demais para TLAB" (que é `ThreadLocalAllocBuffer::max_size()`, derivado da capacidade do heap, sem flag de produto genérica para configurá-lo fora do Epsilon GC). Verificado contra o código-fonte do OpenJDK (`threadLocalAllocBuffer.cpp`, `memAllocator.cpp`).
- **Atribuição da JEP 331 corrigida (🔴 Bloqueante).** A JEP 331 (JDK 11) entrega uma extensão JVMTI (`SetHeapSamplingInterval`, `JVMTI_EVENT_SAMPLED_OBJECT_ALLOC`), não um evento de JFR diretamente. O evento que a expõe ao JFR é `jdk.ObjectAllocationSample`, adicionado no **JDK 16** (JDK-8257602), com throttle adaptativo (150/s em `default.jfc`, 300/s em `profile.jfc` — confirmado lendo os arquivos `.jfc` reais do baseline). Os eventos `jdk.ObjectAllocationInNewTLAB`/`OutsideTLAB` são o mecanismo mais antigo, sem throttle, e vêm **desabilitados por default** desde essa mudança — confirmado empiricamente com uma gravação real (0 eventos legados vs. 1.504 amostras de `jdk.ObjectAllocationSample` sob `settings=profile`, mesma carga).
- **`-XX:+TraceTLAB`/`-XX:+PrintTLAB` removidas — e a correção original (`-Xlog:tlab=trace`) também corrigida (🔴 Bloqueante, com achado adicional).** As duas flags não existem em nenhum JDK moderno (a JVM recusa subir — verificado). Mas `-Xlog:tlab=trace` **também falha** ("No tag set matches selection: tlab") — o tag set correto, verificado rodando contra o baseline real, é `-Xlog:gc+tlab=trace` (ou `tlab*=trace`). Esta correção vai além do que a auditoria original havia identificado — é um achado da verificação de execução deste ciclo de reescrita (Camada 11, gate bloqueante), não do relatório de auditoria.
- **Fonte primária "não publicada" substituída (🔴 Bloqueante).** "The TLAB Paper" (não citável) foi substituída por Aleksey Shipilëv — *JVM Anatomy Quark #4: TLAB Allocation* e *Quark #5: TLABs and Heap Parsability*, ambas com URL real conferida e conteúdo lido diretamente para esta reescrita (incluindo o dado medido de degradação 10×/20× ao desabilitar TLABs, citado com atribuição).
- **Autoria de "Modern Java in Action" corrigida (🟡 Importante).** Os autores corretos são Raoul-Gabriel Urma, Mario Fusco e Alan Mycroft (Manning) — conferido na página oficial da editora. A atribuição anterior a "Richard Warburton" foi removida.
- **Link do async-profiler corrigido (🟡 Importante)** para `docs/ProfilingModes.md`, e o texto da Seção 5 passou a citar o mecanismo de notificação TLAB-based descrito ali textualmente, com a mesma citação já usada corretamente no Módulo 1.6.1 (consistência inter-módulos).
- **Três casos sem citação rotulados (🔴 Bloqueante)** como "caso composto para fins didáticos, baseado em padrões recorrentes" — o da Seção 1 (pipeline de streaming), e os dois da Seção 8 (gateway JSON, logging parametrizado).
- **Cálculo de conversão do caso de logging refeito com premissas explícitas (🟡 Importante).** A versão original assumia boxing de `double`/`long` na concatenação com `+` — isso nunca acontece, com ou sem `invokedynamic` (JEP 280). O caso foi reescrito para mostrar a aritmética correta (~2 objetos por chamada, ~110-120 bytes, ~1,1-1,2 MB/s com premissas declaradas) e para revelar o efeito colateral real e pouco discutido: `Logger.info(String, Object...)` **força boxing** dos primitivos passados como varargs, incondicionalmente — o oposto do que a "correção" ingênua presume.
- **Pré-requisito indevido removido (🟡 Importante).** "2.6.2 será visto depois" foi retirado da lista de pré-requisitos (que deve listar apenas dependências reais, respeitando a espiral do curso) e movido para uma nota de sequência separada, deixando explícito que o 2.6.2 aprofunda, mas não é necessário para acompanhar este módulo.
- **Pontos corretos preservados e reforçados:** TLAB refill como evento sub-microssegundo que não causa picos de latência de milissegundos (item 21 da Lista de Caça ao Folclore) agora é o argumento central da Seção 2, com um Anti-pattern dedicado (9.2) e uma pergunta de exercício (B2/I3); a limitação de escape analysis por inlining, deoptimização e forma do código (item 18) ganhou um Anti-pattern dedicado (9.4) com referência cruzada explícita ao Módulo 1.4.2.
- **Densidade expandida** de ~3.900 para a faixa-alvo do curso (9.000-12.000 palavras), com conteúdo técnico verificado contra o código-fonte do OpenJDK e execução real no baseline (JDK 25.0.3 Temurin) — não preenchimento: cada tabela e trecho novo carrega uma fórmula, um default de flag conferido, ou uma distinção conceitual que faltava.
- **Baseline atualizado de JDK 21 para OpenJDK 25 LTS** em todo o documento, com todos os defaults de flag na Tabela 2.3.4-3 conferidos via `java -XX:+PrintFlagsFinal -version` contra uma instalação real do baseline, não inferidos por plausibilidade.
- **Diagrama de decisão convertido para Mermaid** (Seção 4), substituindo a árvore ASCII original e corrigindo, no mesmo diagrama, a relação errada entre `TLABRefillWasteFraction` e o limiar de tamanho.
