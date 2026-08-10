# Módulo 2.4.3 — Code Cache: Segmentos, Fragmentação e CodeHeap Tuning

> **Pré-requisitos:** módulos 2.2.2 (Metaspace e Code Cache), 2.4.1 (PrintCompilation e PrintInlining), 2.4.2 (Deoptimização)
> **Tempo estimado:** 4–5 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

## Objetivos de aprendizagem

Ao final deste módulo você será capaz de:

1. Ler `jcmd <pid> Compiler.codecache` **por segmento** e explicar por que um `CodeHeap` pode estar sob pressão severa enquanto o total agregado de Code Cache parece saudável — o erro de diagnóstico mais comum nesta área.
2. Afirmar corretamente a divisão real entre `profiled` e `non-profiled nmethods` (**50%/50% exata** do espaço restante após o `non-nmethods`, não 1/3–2/3) e explicar por que a JVM não pondera essa divisão pelo tamanho médio de método.
3. Diferenciar **fragmentação interna** (arredondamento para o segmento de alocação) de **fragmentação externa** (blocos livres não contíguos) dentro de um `CodeHeap`, e explicar por que o alocador não compacta.
4. Dimensionar `ReservedCodeCacheSize` junto com `NonNMethodCodeHeapSize`, `ProfiledCodeHeapSize` e `NonProfiledCodeHeapSize` de forma **consistente** — a soma das partes deve caber no total, ou a JVM recusa a inicialização.
5. Diagnosticar os dois modos de falha do Code Cache saturado — thrashing sustentado com flushing habilitado, e desabilitação definitiva do compilador sem flushing — e distingui-los do modo de falha específico de fragmentação de longa duração.
6. Reproduzir em laboratório a desativação **ergonômica** de `SegmentedCodeCache` abaixo de um certo tamanho reservado, e corrigi-la explicitamente com `-XX:+SegmentedCodeCache`.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números do `jcmd` abaixo foram construídos para bater exatamente com a aritmética de segmentação da Seção 3 — não são uma captura de incidente real. Casos com citação aparecem no Módulo 2.2.2, Seção 1 (Metaspace) e na Seção 14 deste módulo.

Um serviço de processamento de stream operava estável havia dias, CPU em torno de 45%. Sem mudança de carga, sem deploy, a CPU subiu para 95% e todas as operações ficaram sensivelmente mais lentas. Não havia exceções, não havia crescimento de heap, e o dashboard de "Code Cache usage" — uma métrica agregada, um único número — mostrava 72% de uso: dentro do que a equipe considerava normal.

O diagnóstico correto exigiu olhar **cada segmento** separadamente:

```
jcmd <pid> Compiler.codecache

CodeHeap 'non-profiled nmethods': size=119168Kb used=54732Kb  max_used=54732Kb  free=64436Kb
 bounds [0x00007f1a10000000, 0x00007f1a10358000, 0x00007f1a17420000]
CodeHeap 'profiled nmethods':     size=119168Kb used=118940Kb max_used=118940Kb free=228Kb
 bounds [0x00007f1a17420000, 0x00007f1a17690000, 0x00007f1a1e880000]
CodeHeap 'non-nmethods':          size=7488Kb  used=3102Kb   max_used=3102Kb   free=4386Kb
 bounds [0x00007f1a1e880000, 0x00007f1a1eb90000, 0x00007f1a1f2d0000]
CodeCache: size=245824Kb, used=176774Kb, max_used=176774Kb, free=69050Kb
 total_blobs=8214, nmethods=6890, adapters=411, full_count=0
Compilation: enabled, stopped_count=0, restarted_count=0
```

O total agregado (`176774/245824 ≈ 71,9%`) não sinaliza problema algum. Mas o `profiled nmethods` está em `118940/119168 ≈ 99,8%` — praticamente esgotado — enquanto o `non-profiled nmethods` está a menos da metade da capacidade. O JIT havia parado de promover métodos novos para C1-com-profiling (níveis 2 e 3 — Módulo 1.1.1, Seção 4); o fluxo constante de novos padrões de chamada, típico de um processador de stream com payloads variáveis, ficava preso no interpretador, e a CPU subia porque interpretar custa uma ordem de grandeza a mais que executar código C1.

O ajuste que resolveu — aumentar `ReservedCodeCacheSize` de 240 MB (default) para 512 MB — funcionou, mas por um motivo que a equipe só entendeu depois: como os dois heaps grandes são divididos **50/50 por padrão**, dobrar o total dobra também o teto do `profiled`, mesmo que o `non-profiled` continuasse com folga. Aumentar o total foi a correção certa pelo motivo certo — mas só porque o segmento sob pressão era exatamente o que cresceu proporcionalmente. Se o cenário fosse invertido, a mesma correção teria desperdiçado metade do ganho no segmento que já tinha espaço. A Seção 6 formaliza essa decisão.

> **Fonte primária:** JEP 197 — Segmented Code Cache (a motivação e o design dos três `CodeHeap`s). O comportamento agregado vs. por segmento acima é uma consequência direta e verificável do design do JEP, aprofundada na Seção 3.

### Por que isso importa

**Tabela 2.4.3-1 — O que degenera sem o modelo mental de segmentos independentes**

| Sintoma | Causa subjacente |
|---|---|
| CPU sobe sem aumento de carga; dashboard de "Code Cache" agregado parece saudável | Um `CodeHeap` específico (tipicamente `profiled`) está exaurido enquanto o outro tem folga — a métrica agregada esconde a pressão |
| `ReservedCodeCacheSize` dobrado "resolve" um incidente e não resolve o próximo, idêntico | O aumento ajudou por acaso (o segmento certo cresceu), ou ajudou pela metade (o segmento sob pressão recebeu só a fração 50/50, não o total) |
| Comando manual com `ProfiledCodeHeapSize`/`NonProfiledCodeHeapSize` faz a JVM recusar a inicialização | A soma das partes ultrapassa `ReservedCodeCacheSize` — tratado em detalhe na Seção 6 |
| Um lab ou ambiente de diagnóstico com `ReservedCodeCacheSize` pequeno não mostra os três `CodeHeap`s nomeados | `SegmentedCodeCache` se desliga **ergonomicamente** abaixo de um certo tamanho reservado (confirmado no Módulo 2.2.2 a 8 MB) — a Seção 7 reproduz isso de forma controlada |
| Serviço de longuíssima duração degrada mesmo com Code Cache "não cheio" pelos números agregados | Fragmentação externa: espaço livre agregado suficiente, mas sem bloco contíguo grande o bastante — aprofundado na Seção 3 |

### Sintomas comuns de ausência do modelo

- Dashboards de observabilidade que só expõem `jvm_memory_used_bytes{area="nonheap"}` somado, sem quebra por `id` de `CodeHeap`.
- Runbooks que prescrevem "aumentar `ReservedCodeCacheSize`" como reflexo, sem antes olhar qual dos três segmentos está de fato sob pressão.
- Confusão entre "Code Cache cheio" (evento binário, com mensagem de log) e "um segmento específico sob pressão sustentada" (degradação gradual, sem mensagem).

---

## 2. Fundamentos Conceituais

### Terminologia precisa

**Tabela 2.4.3-2 — Vocabulário deste módulo**

| Termo | Significado preciso |
|---|---|
| `nmethod` | Estrutura que representa um método compilado (C1 ou C2) residente no Code Cache — inclui o código de máquina, mapas de oops, tabela de exceções e metadados de deoptimização |
| `CodeBlob` | Superclasse de tudo que vive no Code Cache: `nmethod`s, mas também stubs de runtime, adaptadores e o interpretador template-based. Todo `nmethod` é um `CodeBlob`; nem todo `CodeBlob` é um `nmethod` |
| `CodeHeap` | Uma das três regiões de memória nativa contígua e independente do Code Cache (Módulo 2.2.2, Seção 3) — cada uma com seu próprio alocador de blocos |
| `in_use` / `not_entrant` / `zombie` | Estados do ciclo de vida de um `nmethod` (Seção 4) — `not_entrant` é o estado que um método assume ao ser deoptimizado (Módulo 2.4.2) |
| **Fragmentação interna** | Espaço desperdiçado **dentro** de um bloco alocado, por arredondamento ao segmento de alocação (Seção 3) |
| **Fragmentação externa** | Espaço livre **agregado suficiente**, mas distribuído em blocos não contíguos, nenhum grande o bastante para a próxima alocação (Seção 3) |
| Sweeper (`NMethodSweeper`) | Mecanismo interno que varre o Code Cache periodicamente, identifica código frio e código `zombie`, e devolve blocos à lista livre |

### O modelo mental correto: três alocadores independentes, não um cofre único

O erro conceitual mais comum — e o que abriu a Seção 1 — é tratar "Code Cache" como um recurso único com um teto único. Ele **não é**. Desde o JEP 197 (JDK 9+), existem **três `CodeHeap`s fisicamente separados**, cada um com seu próprio bloco de memória nativa reservada, seu próprio alocador de blocos livres e seu próprio teto de tamanho. Um programa pode ter o `non-profiled nmethods` praticamente vazio e o `profiled nmethods` completamente exaurido ao mesmo tempo — e, do ponto de vista de qualquer ferramenta que só leia o total consolidado, isso é indistinguível de um sistema saudável com 50% de uso geral.

**Tabela 2.4.3-3 — Revisão rápida dos três segmentos (detalhado no Módulo 2.2.2, Seção 3)**

| Segmento | O que armazena | Fração do total (Tiered Compilation ativo, default) |
|---|---|---|
| `non-nmethods` | Stubs de runtime, tabelas de dispatch do interpretador, adaptadores de chamada — código que **não** é `nmethod` | Fixa, não proporcional |
| `profiled nmethods` | C1 **com** profiling — níveis 2 e 3 da tiered compilation | 50% do espaço restante |
| `non-profiled nmethods` | C1 **sem** profiling (nível 1) **e** C2 (nível 4) | 50% do espaço restante |

> **Armadilha:** é comum descrever o `profiled nmethods` como "níveis 1 a 3" e o `non-profiled` como "só C2". Isso está errado de um jeito específico e consequente: o **nível 1** (C1 compilado sem profiling, usado para métodos simples demais para justificar o custo de profiling) vai para o `non-profiled`, junto com o nível 4 (C2). Um método trivial pode pular direto do interpretador para o `non-profiled nmethods` sem nunca passar pelo `profiled`. Esse detalhe importa na Seção 7: um workload dominado por métodos triviais infla o `non-profiled` mais cedo do que a intuição "profiled vem sempre primeiro" sugere.

> **Insight:** a divisão 50/50 não pondera por tamanho médio de método, nem por quantos métodos tipicamente terminam em C2. Ela existe porque, ao longo do ciclo de vida da compilação em camadas, o volume de código **transitório** (profiled, frequentemente recompilado e descartado enquanto o profile amadurece) e o volume de código **estável** (C2, que tende a persistir) competem pelo mesmo espaço de formas diferentes — e o HotSpot resolve isso com uma divisão fixa e simples, não com uma heurística adaptativa. O Módulo 2.2.2, Seção 3, mede exatamente essa divisão via `PrintFlagsFinal` em Temurin 25.0.3: `NonNMethodCodeHeapSize = 7.667.712 bytes`, `ProfiledCodeHeapSize = NonProfiledCodeHeapSize = 122.028.032 bytes` cada — soma exata de `ReservedCodeCacheSize = 251.723.776 bytes`. Este módulo reutiliza esses valores medidos ao longo de todas as seções, para manter os dois módulos consistentes entre si.

### Fragmentação: o conceito que 2.2.2 não cobre em profundidade

O Módulo 2.2.2 estabelece **o que acontece quando o Code Cache enche** (thrashing com flushing, ou desabilitação definitiva do compilador). Este módulo assume esse conhecimento como base e aprofunda uma pergunta diferente: **por que um `CodeHeap` pode falhar em alocar espaço mesmo quando o `free` reportado é maior que o tamanho pedido.** A resposta é fragmentação, e é o assunto central da Seção 3.

---

## 3. Base Teórica

### O alocador de blocos do CodeHeap

Cada `CodeHeap` é um bloco contíguo de memória nativa, dividido internamente em unidades de tamanho fixo chamadas **segmentos de alocação** (`-XX:CodeCacheSegmentSize`). Toda alocação — um `nmethod`, um stub, um adaptador — ocupa um número inteiro de segmentos, nunca uma fração.

`[verificar: valor default exato de CodeCacheSegmentSize no build específico que você está operando — confirme com java -XX:+PrintFlagsFinal -version | grep CodeCacheSegmentSize antes de usar o número em uma decisão de sizing]`. O que importa para o modelo mental não muda com o valor exato: é a mesma lógica de qualquer alocador nativo por blocos (malloc de sistema, slabs de kernel) — e ela produz os dois tipos de fragmentação abaixo.

**Tabela 2.4.3-4 — Fragmentação interna vs. externa**

| | Fragmentação interna | Fragmentação externa |
|---|---|---|
| **Onde mora o desperdício** | Dentro de um bloco alocado, entre o fim do código real e o fim do segmento arredondado | Entre blocos alocados, em lacunas livres não contíguas |
| **Causa** | Alocação sempre arredonda para cima ao segmento de alocação | Blocos de tamanhos variados são liberados em ordem não relacionada ao tamanho, deixando buracos de tamanhos heterogêneos |
| **Visível em `jcmd Compiler.codecache`?** | Não diretamente — soma-se ao `used` | Não diretamente — soma-se ao `free`, mas o comando **não reporta o maior bloco contíguo livre** |
| **Cresce com** | Número de alocações pequenas (muitos métodos triviais) | Ciclos de compilar/deoptimizar/sweep repetidos ao longo do tempo — Seção 4 |
| **Mitigação prática** | Pouca — é o custo fixo do design de alocador em blocos | `ReservedCodeCacheSize` com margem; nas piores fábricas de fragmentação (churn de ClassLoader — Seção 8.2), restart periódico |

**Figura 2.4.3-1 — Por que "espaço livre suficiente" não é a mesma pergunta que "cabe uma alocação"**

```
CodeHeap 'non-profiled nmethods' — bloco de memória nativa contínua

Endereço baixo                                                Endereço alto
┌─────────┬─────────────┬─────────┬───────────────┬─────────┬────────────┐
│ nmethod │    LIVRE    │ nmethod │     LIVRE      │ nmethod │   LIVRE    │
│    A    │  12 segm.   │    B    │    3 segm.     │    C    │  40 segm.  │
│ 40 segm.│             │ 55 segm.│                │ 20 segm.│            │
└─────────┴─────────────┴─────────┴───────────────┴─────────┴────────────┘

Livre agregado:            12 + 3 + 40 = 55 segmentos
Maior bloco contíguo livre: 40 segmentos

Uma alocação de 45 segmentos FALHA — não por falta de espaço agregado
(há 55 segmentos livres), mas porque nenhum bloco individual chega a 45.
`jcmd Compiler.codecache` reporta free=55 segmentos e não distingue este
caso de um único bloco livre de 55 segmentos contíguos.
```

Quando um bloco é liberado (método deoptimizado e depois varrido — Seção 4), o alocador do CodeHeap une blocos livres **adjacentes** sempre que possível, o que mitiga parcialmente a fragmentação — mas não a elimina, porque a união só ocorre entre vizinhos diretos, e a ordem de liberação raramente coloca vizinhos livres lado a lado.

> **Armadilha:** ao contrário do heap gerenciado pelo GC (que tem coletores compactantes — mark-compact, G1, ZGC com relocação), **o CodeHeap não compacta**. A razão é estrutural, não uma limitação de engenharia que "ainda não foi resolvida": um `nmethod` contém endereços absolutos embutidos — call sites com endereço de destino fixo, inline caches, referências a stubs — e threads podem estar **executando esse código agora**, com o *program counter* apontando para dentro dele. Mover o bloco exigiria: (1) parar todas as threads que possam ter esse endereço na pilha ou em um registrador, (2) reescrever cada referência embutida, (3) garantir que nenhuma reentrada aconteça durante a janela. Comparado a mover um objeto Java (que tem um único ponto de referência — o slot que o aponta, atualizável via forwarding pointer), mover código nativo compilado é uma operação de ordem de magnitude mais cara e mais arriscada. O HotSpot escolhe não fazer essa operação; a fragmentação é o custo aceito dessa escolha de design.

### Consequência prática: por que fragmentação piora com o tempo, não com o volume

Um `CodeHeap` que recebe 10.000 alocações e nunca libera nenhuma **não fragmenta** — ele só enche, no sentido comum do termo. Fragmentação exige o padrão **alocar → liberar → alocar de novo, em tamanhos e ordem diferentes**. Isso é exatamente o que os ciclos de deoptimização (Módulo 2.4.2) e de flushing (Seção 4) produzem: um método é compilado, depois invalidado (`not_entrant`), depois varrido e liberado, depois — se ainda for chamado — recompilado, possivelmente em um tamanho diferente (C2 costuma gerar código maior que C1 para o mesmo bytecode-fonte, pela otimização mais agressiva). Sistemas de longuíssima duração (semanas, meses) acumulam mais ciclos desse tipo que sistemas recém-reiniciados — daí a recomendação, revisitada na Seção 9, de tratar `ReservedCodeCacheSize` com margem generosa em serviços que não reiniciam com frequência.

---

## 4. Funcionamento na JVM

### O ciclo de vida de um `nmethod`

**Figura 2.4.3-2 — Estados de um nmethod e o mecanismo que dispara cada transição**

```mermaid
stateDiagram-v2
    [*] --> Interpretado
    Interpretado --> in_use_C1: contadores cruzam limiares de Tier 1-3 (Módulo 1.1.1, Seção 4)
    in_use_C1 --> in_use_C2: método permanece quente; recompilado em Tier 4
    in_use_C1 --> not_entrant: deoptimização — uncommon trap (Módulo 2.4.2)
    in_use_C2 --> not_entrant: deoptimização — uncommon trap (Módulo 2.4.2)
    not_entrant --> in_use_C1: recompilação com profile atualizado
    not_entrant --> zombie: sweeper confirma nenhuma thread com PC dentro do código antigo
    zombie --> [*]: bloco devolvido à lista livre do CodeHeap (Seção 3)
```

Um `nmethod` em `not_entrant` **não é removido imediatamente**. Novas chamadas ao método já não entram nele (o entry point foi redirecionado para o interpretador ou para a versão recompilada), mas threads que já estavam executando aquele código quando a deoptimização ocorreu continuam até retornar naturalmente. Só depois que o sweeper confirma, por varredura das pilhas de todas as threads, que nenhum *program counter* aponta mais para dentro daquele bloco, ele se torna `zombie` — e só um `zombie` pode ser efetivamente devolvido à lista livre do CodeHeap.

> **Insight:** esta é a ponte direta entre o Módulo 2.4.2 (Deoptimização) e este módulo. Cada deoptimização que o Módulo 2.4.2 trata do ponto de vista de "por que o método parou de estar compilado" tem uma segunda-ordem de consequência aqui: o bloco de memória que aquele `nmethod` ocupava fica temporariamente preso em `not_entrant`, depois `zombie`, antes de voltar à lista livre — e quando volta, deixa uma lacuna cujo tamanho raramente combina com a próxima alocação. Um serviço que sofre deoptimizações frequentes (polimorfismo instável, tipos que aparecem e desaparecem) não apenas paga o custo de recompilação descrito no Módulo 2.4.2 — também acelera a fragmentação descrita na Seção 3 deste módulo.

### O sweeper e o flushing sob pressão

O sweeper (`NMethodSweeper`) roda periodicamente, varrendo o Code Cache para: (1) promover `not_entrant` para `zombie` quando seguro, (2) devolver blocos `zombie` à lista livre, e (3) — quando `-XX:+UseCodeCacheFlushing` está ativo (default) e o Code Cache se aproxima da capacidade — identificar proativamente código **frio** (baixa taxa de invocação recente, mesmo que ainda `in_use`) e forçá-lo a `not_entrant` antes que o espaço seja realmente necessário. É esse terceiro comportamento que produz o padrão de thrashing documentado com uma medição real no Módulo 2.2.2, Seção 4: uso oscilando entre ~58% e ~80%, sem nunca estabilizar, porque o mesmo código considerado "frio" volta a ficar quente e é recompilado.

> **Específico de versão (JDK 9+, inalterado até o baseline 25):** a arquitetura de três `CodeHeap`s e o sweeper que opera sobre eles não mudaram estruturalmente desde o JEP 197. O que muda entre releases são ajustes de heurística de "quão frio é frio o suficiente" — não documentados como flags públicas estáveis, e por isso tratados aqui como comportamento observável, não como contrato de API.

### Onde este módulo se conecta ao PrintCompilation (2.4.1)

Ao ler uma linha de `-XX:+PrintCompilation` (Módulo 2.4.1), a coluna de **tier** já informa para qual `CodeHeap` aquele `nmethod` está indo, antes mesmo de rodar `jcmd`:

**Tabela 2.4.3-5 — De tier de compilação a CodeHeap de destino**

| Tier (PrintCompilation) | Compilador | CodeHeap de destino |
|---|---|---|
| 1 | C1, sem profiling | `non-profiled nmethods` |
| 2, 3 | C1, com profiling (parcial/completo) | `profiled nmethods` |
| 4 | C2 | `non-profiled nmethods` |

Um workload cuja saída de `PrintCompilation` mostra predominância de tiers 2 e 3 (típico durante warm-up, ou de aplicações com alta rotatividade de call sites — Módulo 2.4.1, Seção 1) pressiona primariamente o `profiled`. Um workload já estabilizado, com a maioria dos métodos quentes reportando tier 4, pressiona primariamente o `non-profiled`. Esta previsão qualitativa é o que orienta a decisão de rebalanceamento manual da Seção 6.

---

## 5. Ferramentas e Instrumentação

### `jcmd Compiler.codecache`: sempre ler por segmento

O comando já foi apresentado no Módulo 2.2.2; aqui o hábito a fixar é **nunca parar na linha `CodeCache:` consolidada**. Releia a saída da Seção 1: a linha consolidada (`used=176774Kb`, 71,9%) e a linha do `profiled nmethods` (`used=118940Kb` de `119168Kb`, 99,8%) contam histórias completamente diferentes. Todo processo de triagem de incidente de Code Cache neste módulo assume a leitura das três linhas de `CodeHeap`, não apenas do total.

### `jstat -compiler`: a coluna que costuma ser citada errado

```bash
jstat -compiler <pid>
```

```
Compiled Bailout  Invalid   Time   FailedType FailedMethod
    6431        7        2    18.42          1  java.util.regex.Pattern compile
```

- **`Compiled`** — número total de tarefas de compilação concluídas com sucesso desde o início do processo.
- **`Bailout`** — número de compilações que o compilador **abandonou** sem produzir código (método grande demais, construção de bytecode não suportada por aquele tier, ou heurística interna que decidiu não valer a pena). Esta é a coluna correta — **não existe coluna `Failed`** em `jstat -compiler`; é um erro de nomenclatura recorrente em material desatualizado.
- **`Invalid`** — número de compilações invalidadas (a distinção entre `Bailout` e `Invalid` importa: `Bailout` é "nunca chegou a compilar"; `Invalid` é "compilou e depois foi descartada", o efeito de segunda ordem de uma deoptimização — Módulo 2.4.2).
- **`Time`** — tempo cumulativo (segundos) gasto compilando.
- **`FailedType`** / **`FailedMethod`** — tier e identificação (classe + método) da **última** compilação que sofreu bailout. Útil para achar rapidamente qual método está causando bailouts recorrentes, sem precisar vasculhar log de compilação completo.

> **Checkpoint:** um serviço mostra `Bailout` crescendo de forma constante, sempre com o mesmo `FailedMethod`. O que isso indica, e o que **não** indica?
>
> <details>
> <summary>Resposta</summary>
>
> Indica que aquele método específico está sendo submetido à compilação repetidamente e falhando **antes** de produzir código — por exemplo, por exceder um limite de tamanho de bytecode do compilador (`-XX:HugeMethodLimit` para C2, entre outros limites por tier) ou por conter uma construção que aquele tier não sabe compilar. **Não** indica deoptimização (isso apareceria em `Invalid`, não em `Bailout`) e **não** indica, por si só, pressão de Code Cache — um bailout não aloca espaço no `CodeHeap`, porque não chega a produzir um `nmethod`. O método seguirá interpretado indefinidamente para aquele tier, sem consumir Code Cache — mas consumindo CPU do interpretador, que é a pista real a seguir.
> </details>

### `-Xlog:codecache=info` e o detalhe do sweeper

```bash
java -Xlog:codecache=info:file=cc.log:time,uptime -jar app.jar
```

Esta é a mesma tag usada no Módulo 2.2.2 para observar os ciclos de threshold de unloading. Para o detalhe específico de varredura do sweeper (transições `not_entrant` → `zombie` → liberado), confira as subtags disponíveis no seu build antes de usar uma em produção:

```bash
java -Xlog:help 2>&1 | grep -i codecache
```

> **Armadilha:** não assuma o nome de uma subtag de logging por analogia com versões antigas do material do curso. O comando acima é a fonte de verdade para o seu build específico — é mais barato rodá-lo uma vez do que descobrir, no meio de um incidente, que uma tag citada de memória não existe (item 27 da Lista de Caça ao Folclore do curso).

### Eventos JFR (reutilizados e confirmados no Módulo 2.2.2)

**Tabela 2.4.3-6 — Eventos relevantes para segmentação e fragmentação**

| Evento | Tipo | Uso neste módulo |
|---|---|---|
| `jdk.CodeCacheStatistics` | Periódico | Série temporal de uso **por `codeBlobType`** — o equivalente em JFR de ler os três `CodeHeap`s do `jcmd`, mas em coleta contínua de baixo overhead |
| `jdk.CodeCacheFull` | Pontual | Dispara quando **um segmento específico** esgota — o `codeBlobType` do evento diz qual dos três |
| `jdk.CodeCacheConfiguration` | Único, no start | Confirma os tamanhos ergonômicos reais de cada segmento sem depender de `PrintFlagsFinal` — útil para confirmar se `SegmentedCodeCache` foi ligado ou desligado ergonomicamente (Seção 7) |
| `jdk.Compilation` | Pontual, por compilação | Cruza com a Tabela 2.4.3-5 para correlacionar picos de CPU com o tier sendo compilado |

```bash
jcmd <pid> JFR.start settings=profile duration=300s filename=codecache.jfr
jfr print --events jdk.CodeCacheStatistics,jdk.CodeCacheFull,jdk.CodeCacheConfiguration codecache.jfr
```

### Métricas contínuas (Micrometer / Prometheus)

```
jvm_memory_used_bytes{area="nonheap", id="CodeHeap 'profiled nmethods'"}
jvm_memory_used_bytes{area="nonheap", id="CodeHeap 'non-profiled nmethods'"}
jvm_memory_used_bytes{area="nonheap", id="CodeHeap 'non-nmethods'"}
jvm_memory_max_bytes{area="nonheap",  id="CodeHeap 'profiled nmethods'"}
```

> **Insight:** o `id` de cada série já vem quebrado por `CodeHeap` no Micrometer/JMX padrão — o mesmo detalhamento que a Seção 1 pede para nunca pular está disponível de graça em qualquer stack Spring Boot Actuator + Micrometer. O erro não é falta de dado; é o dashboard somar as três séries em uma única linha "Code Cache total" e descartar a granularidade que já veio da fonte.

---

## 6. Metodologia Prática

### Sizing consistente: por que a soma tem que caber

`ReservedCodeCacheSize`, `NonNMethodCodeHeapSize`, `ProfiledCodeHeapSize` e `NonProfiledCodeHeapSize` não são independentes entre si: a JVM valida, na inicialização, que a soma dos três tamanhos de `CodeHeap` cabe dentro do total reservado. Se você configurar os três segmentos manualmente sem também ajustar `ReservedCodeCacheSize`, a validação falha e **o processo não inicia** — antes de qualquer bytecode de aplicação rodar.

**Exemplo de configuração inconsistente (não inicia):**

```bash
# ERRADO: 100m + 200m = 300m de heaps nomeados, mas ReservedCodeCacheSize
# permanece no default (~240,06 MB) porque não foi especificado.
# A soma ultrapassa o total reservado — a JVM recusa a inicialização.
java -XX:ProfiledCodeHeapSize=100m \
     -XX:NonProfiledCodeHeapSize=200m \
     -jar app.jar
```

**Corrigido — soma explícita e consistente:**

```bash
# Cenário: workload majoritariamente C2 (serviço estável, warm-up raro),
# poucos métodos transitando por profiled em regime estacionário.
# non-method (8m) + profiled (80m) + non-profiled (200m) = 288m exatos.
java -XX:+SegmentedCodeCache \
     -XX:ReservedCodeCacheSize=288m \
     -XX:NonNMethodCodeHeapSize=8m \
     -XX:ProfiledCodeHeapSize=80m \
     -XX:NonProfiledCodeHeapSize=200m \
     -jar app.jar
```

`-XX:+SegmentedCodeCache` foi incluído explicitamente por precaução — a Seção 7 demonstra que, abaixo de um certo total reservado, essa flag se desliga por ergonomia; declará-la explicitamente elimina a ambiguidade em qualquer tamanho.

`NonNMethodCodeHeapSize`, `ProfiledCodeHeapSize` e `NonProfiledCodeHeapSize` são flags de produto normais — não exigem `-XX:+UnlockDiagnosticVMOptions` nem `-XX:+UnlockExperimentalVMOptions`. Se você encontrar material que as envolve em `UnlockDiagnosticVMOptions`, trate isso como sinal de desatualização: elas foram introduzidas pelo próprio JEP 197 como flags públicas de tuning.

### Quando rebalancear manualmente 50/50

**Tabela 2.4.3-7 — Matriz de decisão**

| Sintoma observado (via `jcmd`, sustentado sob carga representativa) | Ação |
|---|---|
| `profiled` persistentemente > 85% de uso; `non-profiled` < 40% | Workload com alta rotatividade de call sites ou warm-up constante (deploys frequentes, autoscaling agressivo). Considerar `ProfiledCodeHeapSize` maior que `NonProfiledCodeHeapSize` |
| `non-profiled` persistentemente > 85%; `profiled` < 40% | Workload estável e de longa duração, dominado por código C2 maduro, ou muitos métodos triviais indo direto a tier 1 (Seção 2). Considerar `NonProfiledCodeHeapSize` maior |
| Ambos < 60%, mesmo sob carga de pico | Sizing default (50/50 sobre o total) já é suficiente — não mexer sem motivo (YAGNI aplicado a tuning de JVM) |
| Ambos > 85% simultaneamente | O problema não é desbalanceamento — é capacidade total insuficiente. Aumentar `ReservedCodeCacheSize`, mantendo a divisão 50/50 default |

> **Armadilha:** rebalancear os segmentos manualmente sem primeiro confirmar, com medição sob carga representativa por pelo menos uma janela de warm-up completa, qual segmento está de fato sob pressão é cargo cult tuning — o mesmo anti-padrão descrito no Módulo 1.1.1. A ação correta por default é **não tocar** nos três flags de segmento e mexer apenas em `ReservedCodeCacheSize`; o rebalanceamento manual é uma ferramenta de segunda linha, para quando a Tabela 2.4.3-7 indicar assimetria persistente.

### `UseCodeCacheFlushing`: quando desligar

Mantenha `-XX:+UseCodeCacheFlushing` (default) em produção — é a diferença entre degradação gradual (thrashing, mensurável, reversível ao aumentar capacidade) e desabilitação permanente do compilador (irreversível sem restart). Desligue apenas em ambiente de diagnóstico controlado, quando o objetivo é forçar o cenário de "Code Cache is full. Compiler has been disabled." de forma determinística para fins de teste — exatamente o que o Módulo 2.2.2 fez para produzir a mensagem real citada na Seção 4 deste módulo.

### Code Cache em containers: nota de escopo

`ReservedCodeCacheSize` é memória **reservada** de espaço de endereçamento; o *commit* real de RAM segue o `used` de cada `CodeHeap`, não o `size` total. A mecânica de cgroups, `MaxRAMPercentage` e o risco de `OOMKilled` sem `OutOfMemoryError` da JVM já são tratados em profundidade no Módulo 2.7.1 (Container Awareness) — a única adição específica de Code Cache é usar `jcmd <pid> VM.native_memory summary` (formato demonstrado no Módulo 2.2.2, Seção 5) para confirmar `reserved` vs. `committed` da categoria `Code`, em vez de assumir que `ReservedCodeCacheSize` grande implica RAM comprometida grande.

---

## 7. Hands-on / Laboratório

### Objetivo

Reproduzir, de forma controlada e determinística, três fenômenos deste módulo: (1) a desativação ergonômica de `SegmentedCodeCache` abaixo de um certo `ReservedCodeCacheSize`, e sua correção explícita; (2) a divisão exata 50/50 entre `profiled` e `non-profiled`, verificável por leitura direta; (3) o preenchimento assimétrico dos dois segmentos quando o workload tem muitos métodos moderadamente quentes e poucos métodos muito quentes — reproduzindo o padrão da Seção 1 em miniatura.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    javac + java puros — sem Maven/JMH; este lab observa estado
          de subsistema da JVM, não mede throughput/latência
CPU:      mínimo 2 núcleos
RAM:      mínimo 1 GB disponível
SO:       Linux x86-64 (referência). Em macOS/BSD, o grep -P do script
          de monitoramento não existe (BSD grep sem suporte a PCRE) —
          use GNU grep (`brew install grep`, binário `ggrep`) ou rode
          em container.
Tempo:    ~10-15 min de execução + leitura dos checkpoints
```

### Container (`AMBIENTE_LAB = container`)

```dockerfile
FROM eclipse-temurin:25-jdk

RUN apt-get update && apt-get install -y --no-install-recommends procps \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /lab
COPY src ./src
RUN javac -d out src/*.java

ENTRYPOINT ["java", "-cp", "out"]
```

```bash
docker build -t lab-2.4.3 .
```

### Previsão analítica (registrada antes de executar — Gate da Camada 11)

O driver do lab cria duas populações de métodos, cada uma implementando uma interface comum `Work`, invocadas via referência de interface (nunca via reflection no caminho quente — a reflection é usada só uma vez, na instanciação):

- **400 classes "warm"** (`W000`–`W399`), cada uma chamada ~3.000 vezes em round-robin. 3.000 está acima de `Tier3CompileThreshold = 2000` (Módulo 1.1.1, Seção 4) — a expectativa é que a maioria compile em C1-com-profiling, indo para `profiled nmethods`.
- **10 classes "hot"** (`H00`–`H09`), cada uma chamada ~200.000 vezes em loop apertado — bem acima de `Tier4CompileThreshold = 15.000` — a expectativa é que estas atinjam C2, indo para `non-profiled nmethods`.

**Previsão mecânica (independente de constantes de tier exatas, decorre só da estrutura do experimento):** ao final da Fase 1 (só as 400 classes "warm" executadas), o `non-profiled nmethods` deve estar em uso próximo de zero — nenhuma classe "hot" rodou ainda —, enquanto o `profiled nmethods` já deve ter uso mensurável. Esta previsão **não depende** dos valores exatos dos limiares de tier (que a política adaptativa do HotSpot pondera também por taxa de invocação, não só contagem absoluta — trate os limiares como ordem de grandeza, não como portas exatas); depende apenas de que as classes "hot" ainda não foram chamadas nenhuma vez. Rode o Checkpoint 1 abaixo antes de prosseguir, para confirmar essa previsão contra o seu ambiente antes de tirar qualquer conclusão da Fase 2.

### Estrutura do projeto

```bash
mkdir -p lab-2.4.3/src
cd lab-2.4.3/src
```

**Listing 2.4.3-1 — `Work.java`**

```java
public interface Work {
    long run(int x);
}
```

**Listing 2.4.3-2 — gerador das 400 classes "warm" e 10 classes "hot"**

```bash
for i in $(seq -w 0 399); do
cat > W$i.java <<EOF
public class W$i implements Work {
    public long run(int x) {
        return (long) x * $i + ($i % 7) - (x ^ $i);
    }
}
EOF
done

for i in $(seq -w 0 9); do
cat > H$i.java <<EOF
public class H$i implements Work {
    public long run(int x) {
        long acc = x;
        for (int k = 0; k < 8; k++) {
            acc = (acc * 31 + k) ^ $i;
        }
        return acc;
    }
}
EOF
done
```

**Listing 2.4.3-3 — `Driver.java`**

```java
import java.util.ArrayList;
import java.util.List;

public class Driver {
    public static void main(String[] args) throws Exception {
        List<Work> warm = new ArrayList<>();
        for (int i = 0; i < 400; i++) {
            String name = String.format("W%03d", i);
            warm.add((Work) Class.forName(name).getDeclaredConstructor().newInstance());
        }
        List<Work> hot = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            String name = String.format("H%02d", i);
            hot.add((Work) Class.forName(name).getDeclaredConstructor().newInstance());
        }

        long sink = 0;
        System.out.println("PID=" + ProcessHandle.current().pid());

        // Fase 1 — 400 métodos "warm", ~3.000 invocações cada, round-robin.
        for (int round = 0; round < 3000; round++) {
            for (Work w : warm) {
                sink += w.run(round);
            }
        }
        System.out.println("FASE 1 concluida (sink=" + sink + ") "
            + "-- rode jcmd $PID Compiler.codecache AGORA. Aguardando 20s.");
        Thread.sleep(20_000);

        // Fase 2 — 10 métodos "hot", ~200.000 invocações cada, loop apertado.
        for (Work w : hot) {
            for (int round = 0; round < 200_000; round++) {
                sink += w.run(round);
            }
        }
        System.out.println("FASE 2 concluida (sink=" + sink + ") "
            + "-- rode jcmd $PID Compiler.codecache de novo. Aguardando 20s.");
        Thread.sleep(20_000);
    }
}
```

```bash
javac -d out *.java
```

### Execução — Parte A: reproduzir a desativação ergonômica

```bash
java -XX:ReservedCodeCacheSize=24m -cp out Driver &
PID=$!
sleep 2
jcmd $PID Compiler.codecache
wait $PID
```

**Resultado esperado:** apenas a linha consolidada `CodeCache: size=... used=... free=...`, **sem** as três linhas nomeadas de `CodeHeap`. Isto reproduz, em 24 MB, o mesmo comportamento que o Módulo 2.2.2 documentou em 8 MB: `SegmentedCodeCache` desliga ergonomicamente bem abaixo do teto usado para decidir o default (~240 MB).

### Execução — Parte B: corrigir com `-XX:+SegmentedCodeCache`

```bash
java -XX:+SegmentedCodeCache -XX:ReservedCodeCacheSize=24m -cp out Driver &
PID=$!
sleep 2
jcmd $PID Compiler.codecache
```

**Resultado esperado:** as três linhas nomeadas de `CodeHeap` reaparecem. Confirme a divisão 50/50 entre `profiled` e `non-profiled` comparando os campos `size=` das duas linhas — devem ser **idênticos**, independentemente do total escolhido.

### Execução — Parte C: assimetria de uso entre segmentos

Com o mesmo processo da Parte B ainda rodando, aguarde a mensagem `FASE 1 concluida` no console e rode imediatamente:

```bash
jcmd $PID Compiler.codecache
```

Confirme a previsão: `non-profiled nmethods` com `used` próximo de zero; `profiled nmethods` com `used` mensuravelmente maior que zero. Aguarde a mensagem `FASE 2 concluida` e rode o comando de novo — registre como os dois segmentos evoluíram, sem assumir de antemão qual dos dois vai dominar em termos absolutos ao final (isso depende de quantos, dentre os 400 métodos "warm", de fato atingiram C2 também — uma pergunta em aberto que o próprio lab responde, não uma resposta prometida por este texto).

### Script de monitoramento contínuo (opcional, para a série temporal completa)

**Listing 2.4.3-4 — `monitor_codecache.sh`** — corrige um bug de âncora presente em versões anteriores deste material: `grep "profiled nmethods"` casa **tanto** com `'profiled nmethods'` quanto com `'non-profiled nmethods'` (a segunda contém a primeira como substring), corrompendo a coluna correspondente no CSV. A correção ancora no apóstrofo de abertura.

```bash
#!/bin/bash
# monitor_codecache.sh <pid>
PID=$1
[ -z "$PID" ] && { echo "Uso: $0 <pid>"; exit 1; }

echo "timestamp,profiled_used_kb,profiled_size_kb,nonprofiled_used_kb,nonprofiled_size_kb,nonmethod_used_kb,free_total_kb"

while kill -0 "$PID" 2>/dev/null; do
  TS=$(date +%s)
  OUT=$(jcmd "$PID" Compiler.codecache 2>/dev/null)

  # Âncora no apóstrofo: "'profiled" não casa com "'non-profiled".
  PROF_USED=$(echo "$OUT"   | grep "'profiled nmethods'"     | grep -oP 'used=\K\d+')
  PROF_SIZE=$(echo "$OUT"   | grep "'profiled nmethods'"     | grep -oP 'size=\K\d+')
  NOPROF_USED=$(echo "$OUT" | grep "'non-profiled nmethods'" | grep -oP 'used=\K\d+')
  NOPROF_SIZE=$(echo "$OUT" | grep "'non-profiled nmethods'" | grep -oP 'size=\K\d+')
  NONM_USED=$(echo "$OUT"   | grep "'non-nmethods'"          | grep -oP 'used=\K\d+')
  FREE=$(echo "$OUT"        | grep "^CodeCache:"             | grep -oP 'free=\K\d+')

  echo "$TS,$PROF_USED,$PROF_SIZE,$NOPROF_USED,$NOPROF_SIZE,$NONM_USED,$FREE"
  sleep 2
done
```

```bash
java -XX:+SegmentedCodeCache -XX:ReservedCodeCacheSize=24m -cp out Driver &
./monitor_codecache.sh $! | tee codecache_data.csv
```

### Critério de sucesso

**Tabela 2.4.3-8 — Rubrica do laboratório**

| Critério | Condição |
|---|---|
| Parte A | `jcmd` mostra apenas a linha `CodeCache:` consolidada, sem `CodeHeap`s nomeados |
| Parte B | As três linhas de `CodeHeap` aparecem; `size=` de `profiled` e `non-profiled` são **idênticos** |
| Parte C — checkpoint da Fase 1 | `non-profiled nmethods` com `used` ≈ 0; `profiled nmethods` com `used` > 0 |
| Parte C — checkpoint da Fase 2 | Ambos os segmentos com `used` > 0; direção da assimetria final registrada e explicada (não just observada) |
| Documentação | CSV do `monitor_codecache.sh` anexado, com os números do **seu** ambiente |

> **Medido:** os números de tamanho de segmento (`size=`) na Parte B são o resultado que **você** obterá ao rodar o lab no `AMBIENTE_LAB` declarado, e devem satisfazer a igualdade exata `profiled = non-profiled` por construção do JEP 197 — não é uma média nem uma tendência, é uma restrição de design verificável a cada execução. Os valores de `used` na Parte C são ordem de grandeza esperada, não medição pré-colhida: dependem do seu hardware e da velocidade dos compiler threads disponíveis.

### Exercício de extensão

Repita a Parte C com `ReservedCodeCacheSize=12m` (metade do valor usado). O total de código gerado pelas 410 classes é o mesmo — o que muda é a capacidade disponível. Você espera ver sinais de flushing (`-Xlog:codecache=info`) antes do fim da Fase 2? Justifique com a Tabela 2.4.3-7 antes de rodar, depois confirme.

---

## 8. Casos Reais

### 8.1 — O batch que degradava toda madrugada

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de processamento batch rodava quase ocioso durante o dia e, à meia-noite, iniciava um processamento pesado. Nos primeiros 20-30 minutos após a virada, a performance era consistentemente pior que a esperada — depois melhorava progressivamente, estabilizando pelo resto da execução.

O mecanismo, confirmado com `-Xlog:codecache=info` e o evento `jdk.CodeCacheStatistics`: durante o período ocioso, o sweeper (Seção 4) identificava código compilado como "frio" (baixíssima taxa de invocação) e o levava a `not_entrant`, liberando espaço que ninguém estava disputando. Quando o batch começava, uma fração relevante dos métodos do hot path do processamento precisava ser **recompilada do zero**, todos ao mesmo tempo, sob alta demanda simultânea de compiler threads — o efeito é análogo a um cold start parcial, disparado por ociosidade, não por restart.

**Solução:** um "warmup sintético" agendado minutos antes do início do batch, exercitando os mesmos métodos do hot path com volume suficiente para mantê-los quentes o bastante para o sweeper não os candidatar a flushing. O batch passou a iniciar já com o código crítico compilado.

**Lição metodológica:** o sweeper não distingue "frio porque não é mais necessário" de "frio porque ainda não é a hora certa" — ele reage apenas à taxa de invocação recente. Sistemas com picos de carga previsíveis e vales de ociosidade longos entre eles são candidatos naturais a esse padrão, e a mitigação é sempre do lado da aplicação (manter o código quente), não uma flag de JVM.

### 8.2 — O marketplace de plugins e a fragmentação silenciosa

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um gateway de API carregava extensões de cliente sob demanda, cada uma isolada em seu próprio `ClassLoader` — o padrão correto de isolamento multi-tenant (Módulo 2.2.2, Seção 4). Extensões inativas por um período eram descarregadas, liberando corretamente o Metaspace correspondente. Do ponto de vista de Metaspace, o sistema estava saudável havia meses.

O que ninguém observava por segmento: cada extensão, enquanto ativa, compilava dezenas de métodos, uma fração deles chegando a C2 (`non-profiled nmethods`) quando a extensão processava tráfego sustentado. Ao ser descarregada, o `ClassLoader` unloading invalidava esses `nmethod`s (`not_entrant` → eventualmente `zombie` → liberado), mas em tamanhos e posições que não coincidiam com as próximas extensões carregadas. Ao longo de centenas de ciclos de carga/descarga por semana, o `non-profiled nmethods` acumulou fragmentação externa: espaço livre agregado saudável, mas sem blocos contíguos grandes o suficiente para os métodos maiores que uma nova extensão popular tentava compilar.

O sintoma: períodos de thrashing sustentado (CPU elevada, sem erro) coincidindo com o carregamento de extensões específicas — não com o volume total de tráfego. O log de diagnóstico confirmou a causa exata, com a mesma mensagem verificada no Módulo 2.2.2:

```
Compilation: disabled (not enough contiguous free space left), stopped_count=0, restarted_count=0
```

"Not enough contiguous **free space**" — não "not enough free space". A distinção é exatamente a da Seção 3: espaço agregado não é a mesma pergunta que espaço contíguo.

**Solução:** aumento de `ReservedCodeCacheSize` com margem generosa (mitigação imediata) combinado com reinícios programados (rolling restart) a cada poucos dias para o serviço específico deste padrão de churn — um caso em que a fragmentação, e não o volume de código vivo, era a força motriz, e por isso a correção estrutural (reduzir churn de ClassLoader) tinha retorno menor que aceitar o restart periódico como parte da operação normal.

---

## 9. Anti-patterns

### Anti-pattern 1 — Monitorar apenas o total agregado de Code Cache

O anti-padrão central deste módulo, já ilustrado na Seção 1: um dashboard com uma única série "Code Cache usage" pode reportar 70% saudável enquanto um segmento específico está a 99%. A correção é estrutural — cada série de monitoramento contínuo deve existir **por `CodeHeap`** (Seção 5), não como soma.

### Anti-pattern 2 — Configurar segmentos manualmente sem ajustar o total

Repetido da Seção 6 porque é o erro mais comum ao tentar personalizar a divisão 50/50: somar `ProfiledCodeHeapSize` + `NonProfiledCodeHeapSize` + `NonNMethodCodeHeapSize` sem alterar `ReservedCodeCacheSize` na mesma proporção. O resultado é a JVM recusando a inicialização — um modo de falha ruidoso (a aplicação simplesmente não sobe), mas que já causou incidentes de deploy quando testado pela primeira vez direto em produção.

### Anti-pattern 3 — Confiar em `ReservedCodeCacheSize` pequeno para "economizar memória" sem `-XX:+SegmentedCodeCache`

Reduzir `ReservedCodeCacheSize` em ambientes com restrição de memória (containers pequenos) é uma decisão legítima — mas fazê-lo sem saber que, abaixo de um certo teto, `SegmentedCodeCache` desliga ergonomicamente muda o comportamento observável do sistema (perde-se a granularidade de monitoramento da Seção 5, mesmo que a capacidade total continue adequada para a carga). Se a intenção é manter os três segmentos visíveis independentemente do tamanho reservado, declare `-XX:+SegmentedCodeCache` explicitamente — não dependa do default ergonômico.

### Anti-pattern 4 — Tratar restart como solução para fragmentação recorrente

Um restart limpa a fragmentação (o `CodeHeap` reinicia vazio), mas também descarta todo o warm-up acumulado — o serviço volta a pagar o custo de interpretação e recompilação que o Módulo 1.1.1, Seção 4, descreve. Restart periódico é uma mitigação operacional aceitável para o padrão específico de churn de ClassLoader da Seção 8.2 — mas é uma decisão a ser tomada explicitamente, com o trade-off nomeado, não um reflexo aplicado a qualquer sintoma de Code Cache.

### Anti-pattern 5 — Folclore corrigido

**Tabela 2.4.3-9 — Folclore vs. baseline JDK 25**

| Afirmação comum | Realidade verificada |
|---|---|
| "A divisão entre profiled e non-profiled é 1/3 para profiled e 2/3 para non-profiled" | **50%/50% exata** do espaço restante após o `non-nmethods` — medido no Módulo 2.2.2 via `PrintFlagsFinal` |
| "`profiled nmethods` contém os níveis 1, 2 e 3" | O nível 1 (C1 sem profiling) vai para `non-profiled`, junto com o nível 4 (C2) — `profiled` contém apenas os níveis 2 e 3 |
| "`-XX:CodeCacheMinimumFreeSpace` controla quando o flushing agressivo começa" | Essa flag **não existe**. O nome real é `-XX:CodeCacheMinimumUseSpace`, e é uma flag `develop`-only — indisponível em builds de produção (confirmado no Módulo 2.2.2) |
| "`NonProfiledCodeHeapSize`/`ProfiledCodeHeapSize` são flags diagnósticas, exigem `-XX:+UnlockDiagnosticVMOptions`" | São flags de produto normais, introduzidas pelo próprio JEP 197 |
| "`jstat -compiler` reporta uma coluna `Failed`" | A coluna real é **`Bailout`** — `Failed` não existe nessa ferramenta |
| "O CodeHeap fragmenta, mas eventualmente a JVM compacta em segundo plano" | Nunca. Compactação exigiria reescrever endereços absolutos embutidos em código potencialmente em execução — o HotSpot não implementa isso para o Code Cache (Seção 3) |

---

## 10. Checklist Operacional

### Antes de investigar um sintoma de "Code Cache"

- [ ] Rodar `jcmd <pid> Compiler.codecache` e ler as **três** linhas de `CodeHeap` — nunca só a linha consolidada
- [ ] Confirmar se `SegmentedCodeCache` está ativo (as três linhas nomeadas aparecem) ou se degradou para um único heap ergonomicamente (Seção 7)
- [ ] Registrar `jstat -compiler <pid>` — `Compiled`, `Bailout`, `Invalid` — como parte do baseline do incidente

### Durante a observação

- [ ] Amostrar `Compiler.codecache` em pelo menos 3 pontos no tempo, com 30-60s de intervalo, para distinguir esgotamento estável de thrashing oscilante
- [ ] Verificar `Compilation: enabled` vs. `disabled` — é a linha mais direta de todas
- [ ] Cruzar com `-XX:+PrintCompilation` (Módulo 2.4.1) ou `jdk.Compilation` (JFR) para saber qual tier está sendo compilado no momento da pressão
- [ ] Cruzar com eventos de deoptimização (Módulo 2.4.2) se o segmento sob pressão for `non-profiled` — deoptimizações frequentes de código C2 realimentam fragmentação

### Ao dimensionar

- [ ] Medir qual segmento especificamente está sob pressão antes de decidir entre aumentar `ReservedCodeCacheSize` (mantém 50/50) ou rebalancear manualmente (Tabela 2.4.3-7)
- [ ] Se configurar `ProfiledCodeHeapSize`/`NonProfiledCodeHeapSize`/`NonNMethodCodeHeapSize` manualmente, conferir que a soma cabe em `ReservedCodeCacheSize` **antes** de aplicar em produção
- [ ] Declarar `-XX:+SegmentedCodeCache` explicitamente se o `ReservedCodeCacheSize` escolhido for pequeno e a visibilidade por segmento importar

### Ao validar uma correção

- [ ] Confirmar que o segmento antes sob pressão estabilizou abaixo de ~80% sob a mesma carga que causou o incidente
- [ ] Confirmar que `Compilation:` permanece `enabled` ao longo de uma janela de carga sustentada, não só no instante da checagem
- [ ] Se a correção foi um restart, registrar explicitamente que é mitigação de fragmentação, não eliminação da causa (Anti-pattern 4)

---

## 11. Deep Dive

### Por que a fragmentação do Code Cache é estruturalmente diferente da do heap

O heap gerenciado pelo GC resolve fragmentação com compactação porque cada referência a um objeto passa por uma indireção que o coletor pode atualizar — um único slot de referência, ou um forwarding pointer temporário durante a coleta. O Code Cache não tem essa indireção uniforme: um `nmethod` contém múltiplos endereços absolutos embutidos diretamente no código de máquina (call sites para outros `nmethod`s, ponteiros para stubs de runtime, inline caches que apontam para implementações concretas). Reescrever todos esses pontos exigiria uma varredura completa do próprio código nativo — não apenas de uma tabela de referências — e coordenação com qualquer thread que tenha o antigo endereço ainda no *program counter* ou em um registrador. O custo de engenharia e o risco de introduzir um bug de correção (um endereço não reescrito corretamente corrompe execução, não apenas desperdiça memória) tornam essa troca desfavorável frente a simplesmente provisionar memória com margem.

### Interação com AOT / CDS (Projeto Leyden)

O AOT cache do Projeto Leyden (JEPs 483, 514, 515 — Pilar 8 do curso) ataca um problema adjacente: o custo de popular Metaspace e Code Cache do zero a cada start. Ele não elimina a segmentação nem a fragmentação tratadas aqui — o código pré-compilado carregado via AOT ainda ocupa espaço nos mesmos três `CodeHeap`s, sujeito às mesmas regras de alocação e sweep. O ganho do AOT cache é reduzir o **tempo até o código estar disponível**, não mudar a mecânica de onde ele mora depois de disponível.

### GraalVM como JIT alternativo

Quando o GraalVM roda como compilador JIT substituindo o C2 do HotSpot (`-XX:+UseJVMCICompiler`), o código gerado pelo Graal ainda é depositado nos mesmos `CodeHeap`s segmentados do HotSpot — a arquitetura de Code Cache é do runtime (HotSpot), não do compilador. Já o `native-image` do GraalVM, como estabelecido no Módulo 2.2.2, opera sob um modelo de execução completamente diferente (compilação ahead-of-time, sem JIT em runtime por default) — os conceitos deste módulo simplesmente não se aplicam a uma imagem nativa.

---

## 12. Exercícios

### Básico

**B1 — Leitura de segmentos**

`jcmd Compiler.codecache` mostra `profiled nmethods` a 96% de uso e `non-profiled nmethods` a 20%. Um colega sugere aumentar `ReservedCodeCacheSize` de 240m para 480m. Isso resolve o problema? Explique com base na divisão 50/50.

**B2 — jstat -compiler**

Que diferença prática existe entre um método aparecer na coluna `Bailout` e um método aparecer na coluna `Invalid` de `jstat -compiler`?

### Intermediário

**I1 — Sizing consistente**

Você quer configurar `NonNMethodCodeHeapSize=8m`, `ProfiledCodeHeapSize=60m` e `NonProfiledCodeHeapSize=150m`. Qual o valor mínimo de `ReservedCodeCacheSize` necessário para a JVM aceitar essa configuração? Que flag adicional você declararia explicitamente, e por quê?

**I2 — Fragmentação vs. esgotamento**

Um serviço reporta, via `jcmd`, `non-profiled nmethods` com `free=40000Kb`. Uma tentativa de compilar um método C2 de 35.000 bytes falha mesmo assim, com a mensagem "not enough contiguous free space left". Como isso é possível, e que evidência adicional (não disponível no `jcmd` padrão) explicaria exatamente por quê?

### Avançado

**A1 — Por que não compactar**

Explique, em termos do mecanismo de execução de um `nmethod`, por que compactar o Code Cache é uma operação qualitativamente mais arriscada do que compactar o heap gerenciado pelo GC. Que dado embutido em um `nmethod` torna essa operação particularmente perigosa se malfeita?

**A2 — Projeto**

Você herda um sistema de regras de negócio que compila expressões de clientes em bytecode dinamicamente (padrão de motor de regras), com centenas de expressões distintas processadas por dia e alta rotatividade — expressões antigas raramente reutilizadas. Descreva: (a) qual dos três `CodeHeap`s você esperaria ver sob pressão primeiro, e por quê; (b) uma estratégia de mitigação que ataque a causa, não apenas o sintoma; (c) como você validaria que a estratégia funcionou, usando pelo menos duas ferramentas da Seção 5.

<details>
<summary>Gabarito comentado</summary>

**B1:** Parcialmente, e por acaso. Dobrar `ReservedCodeCacheSize` para 480m dobra também o teto do `profiled` (de ~119 MB para ~238 MB, mantendo a divisão 50/50) — que era exatamente o segmento sob pressão, então o incidente imediato se resolve. Mas o `non-profiled`, que já tinha folga, também dobra de tamanho sem necessidade — desperdiçando espaço de endereçamento reservado (não necessariamente RAM committed, mas ainda uma decisão de sizing pouco refinada). Se o padrão de assimetria persistir, a Tabela 2.4.3-7 indica rebalancear manualmente com `ProfiledCodeHeapSize` maior que `NonProfiledCodeHeapSize`, dentro de um total menor que 480m — mais eficiente que dobrar tudo.

**B2:** `Bailout` conta compilações que **nunca chegaram a produzir código** — o compilador desistiu antes (método grande demais, construção não suportada naquele tier). `Invalid` conta compilações que **produziram código e depois foram descartadas** — o efeito visível, em `jstat`, de uma deoptimização (Módulo 2.4.2). Um método com `Bailout` alto nunca ocupou espaço no Code Cache; um método com `Invalid` alto ocupou, foi liberado, e provavelmente foi recompilado — contribuindo para a fragmentação da Seção 3.

**I1:** Mínimo: `8 + 60 + 150 = 218m`. Na prática, configure com uma pequena margem (ex.: 224m) para absorver arredondamentos de segmento (Seção 3) — usar exatamente o mínimo teórico é frágil a qualquer diferença de arredondamento entre plataformas. Declare `-XX:+SegmentedCodeCache` explicitamente: com um total relativamente pequeno, sem essa declaração explícita, há risco de a configuração cair na zona ergonômica onde a segmentação se desliga (Seção 7) — mas como os três tamanhos de heap foram especificados individualmente, a segmentação deve permanecer ativa; declarar a flag remove qualquer ambiguidade e documenta a intenção para quem ler a configuração depois.

**I2:** É exatamente o cenário da Figura 2.4.3-1: os 40.000 KB livres estão distribuídos em blocos menores que 35.000 bytes cada, nenhum deles individualmente suficiente. `jcmd Compiler.codecache` reporta apenas o `free` agregado, não o maior bloco contíguo — não há um contador público padrão para essa métrica. A evidência mais direta viria da mensagem de log completa em `-Xlog:codecache=info` no momento da falha ("not enough contiguous free space left", confirmada no Módulo 2.2.2) combinada com o histórico de `full_count` do `jcmd` (incrementos recorrentes indicam esgotamentos anteriores, cada um seguido de fragmentação residual).

**A1:** Um `nmethod` contém endereços absolutos embutidos diretamente no código de máquina — call sites, inline caches, referências a stubs de runtime — e não passa por uma indireção uniforme (como o slot de referência de um objeto Java, que o GC atualiza via forwarding pointer). Além disso, threads podem estar **executando** aquele código agora mesmo, com o *program counter* apontando para dentro do bloco. Compactar exigiria: parar toda thread que possa ter esse endereço vivo, reescrever cada referência embutida corretamente, e garantir que nenhuma reentrada aconteça durante a janela — qualquer erro nessa reescrita corrompe a execução, não apenas desperdiça memória. É esse último ponto — corrupção de execução, não só custo de engenharia — que torna compactar código nativo qualitativamente mais arriscado que compactar um heap de objetos.

**A2:** (a) `non-profiled nmethods` — expressões compiladas que se tornam quentes o suficiente durante seu breve uso tendem a passar por C1 rapidamente e, com alta rotatividade, muitas delas terminam em código de nível 1 (trivial, direto ao `non-profiled` — Seção 2) e ocasionalmente C2, enquanto o padrão de "usar pouco e descartar" gera exatamente o ciclo alocar→invalidar→realocar que fragmenta (Seção 3), análogo ao caso 8.2. (b) Cache de expressões já compiladas por conteúdo (hash da expressão → classe já carregada), evitando recompilar a mesma lógica repetidamente — ataca a causa (geração redundante), não o sintoma (Code Cache cheio). (c) Validar com `jcmd Compiler.codecache` comparando `full_count` antes/depois sob a mesma carga (deve parar de incrementar), e com o evento JFR `jdk.CodeCacheStatistics` coletado continuamente por pelo menos um dia de operação, confirmando que o `used` de `non-profiled nmethods` estabiliza em vez de crescer com thrashing.

</details>

---

## 13. Resumo Executivo

- **O Code Cache não é um recurso único — são três `CodeHeap`s independentes** desde o JEP 197 (JDK 9+), cada um com seu próprio teto. Uma métrica agregada pode esconder um segmento individual exaurido.
- **A divisão entre `profiled` e `non-profiled` é 50%/50% exata** do espaço restante após o `non-nmethods` — não 1/3–2/3. Confirmado por medição no Módulo 2.2.2 e reutilizado neste módulo para consistência.
- **`profiled` contém os níveis 2 e 3; `non-profiled` contém os níveis 1 e 4.** Um método trivial pode ir direto ao `non-profiled` sem nunca passar pelo `profiled`.
- **Fragmentação interna** (arredondamento ao segmento de alocação) e **fragmentação externa** (blocos livres não contíguos) são fenômenos distintos; a segunda é invisível para `jcmd Compiler.codecache`, que só reporta `free` agregado, nunca o maior bloco contíguo.
- **O CodeHeap não compacta**, porque `nmethod`s contêm endereços absolutos embutidos e podem estar em execução — mover o código exigiria reescrever referências sob risco de corromper execução, não apenas mover bytes.
- **`ReservedCodeCacheSize` e os três flags de segmento (`NonNMethodCodeHeapSize`, `ProfiledCodeHeapSize`, `NonProfiledCodeHeapSize`) precisam somar corretamente** — configurá-los sem ajustar o total faz a JVM recusar a inicialização.
- **`SegmentedCodeCache` desliga ergonomicamente abaixo de um certo `ReservedCodeCacheSize`.** Declare a flag explicitamente sempre que a visibilidade por segmento importar em um ambiente com Code Cache reduzido.
- **`jstat -compiler` reporta `Bailout`, não `Failed`** — e `Bailout` (nunca compilou) é semanticamente diferente de `Invalid` (compilou e foi descartado por deoptimização).
- **Fragmentação piora com ciclos de alocar/liberar, não com volume bruto.** Serviços de longuíssima duração com alta rotatividade de código (deoptimização frequente, churn de ClassLoader) acumulam mais fragmentação que serviços recém-reiniciados — a mitigação prática é margem de capacidade e, em casos extremos, restart programado.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.5.1

Este módulo encerra o Pilar 4 (JIT Compilation & Otimizações) no Nível 2, completando o arco que começou em 2.4.1 (lendo a saída do compilador), passou por 2.4.2 (por que e quando o código compilado é descartado) e terminou aqui (onde esse código vive fisicamente e o que acontece quando o espaço acaba). O **Módulo 2.5.1 — Lock Inflation: Do Thin Lock ao Monitor Pesado** inicia o Pilar 5 (Concorrência & Java Memory Model) no Nível 2, aprofundando o que o Módulo 1.5.1 (JMM Foundations) e 1.5.2 (Threads e Virtual Threads) estabeleceram no Nível 1.

### O que você aprenderá

- Como um monitor Java evolui de thin lock a monitor inflado sob contenção, e o custo de cada transição.
- Por que a mesma seção crítica pode ter latência de dezenas de nanossegundos sem disputa e ordens de magnitude mais sob contenção real.
- Como diagnosticar inflação de lock com os eventos JFR `jdk.JavaMonitorEnter`/`jdk.JavaMonitorInflate`, retomando a metodologia de instrumentação já usada nos Módulos 1.1.1 e 2.4.x.

### Evolução de conhecimento

Nos módulos 2.4.x você aprendeu a ler e dimensionar os subsistemas de compilação e armazenamento de código do runtime. No 2.5.1 o foco muda para concorrência — mas a disciplina de "medir por instrumento correto, nunca por métrica agregada" atravessa a virada de pilar sem alteração.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| JEP 197 — Segmented Code Cache | JEP | Fonte primária para a motivação e o design dos três `CodeHeap`s — todo o modelo mental da Seção 2 deriva diretamente dela |
| OpenJDK source — `src/hotspot/share/code/codeCache.cpp` e `codeHeap.cpp` | Código-fonte | Implementação real do alocador de blocos e da lógica de sweep/flushing descrita nas Seções 3 e 4, para quem quer ir além do comportamento observável |
| Módulo 2.2.2 — Metaspace e Code Cache | Módulo do curso | Pré-requisito direto: sizing básico, os dois modos de falha do Code Cache cheio, e todos os valores medidos reutilizados neste módulo |
| Módulo 2.4.1 — PrintCompilation e PrintInlining | Módulo do curso | A leitura de tier por linha de compilação que a Tabela 2.4.3-5 conecta diretamente ao CodeHeap de destino |
| Módulo 2.4.2 — Deoptimização | Módulo do curso | O mecanismo de `not_entrant` que alimenta o ciclo de fragmentação descrito na Seção 4 |
| Charlie Hunt & Binu John — *Java Performance* | Livro | Metodologia geral de tuning HotSpot, incluindo Code Cache, com o contexto histórico anterior ao JEP 197 |

---

## Changelog da Reescrita

Reescrita completa do módulo (`MODO = Reescrever`, Camada 12), a partir do relatório de auditoria consolidado. Achados corrigidos, por severidade original:

**Bloqueantes corrigidos:**

- **Proporção profiled/non-profiled corrigida de "1/3–2/3" para 50%/50% exata**, com os valores medidos reutilizados diretamente do Módulo 2.2.2 (`NonNMethodCodeHeapSize = 7.667.712 bytes`, `ProfiledCodeHeapSize = NonProfiledCodeHeapSize = 122.028.032 bytes` cada), garantindo consistência entre os dois módulos.
- **Comando de exemplo com sizing manual corrigido**: a versão original somava `NonProfiledCodeHeapSize=200m + ProfiledCodeHeapSize=100m = 300m` sem ajustar `ReservedCodeCacheSize` (default ~240m) — a JVM recusaria a inicialização. Substituído por um exemplo com soma explícita e consistente (Seção 6).
- **Lab corrigido para incluir `-XX:+SegmentedCodeCache` explicitamente** onde o `ReservedCodeCacheSize` é pequeno (abaixo do teto ergonômico que ativa a segmentação por default), evitando que o script de monitoramento produza CSV vazio por ausência das linhas de `CodeHeap` nomeadas. A Seção 7 agora demonstra o comportamento ergonômico (Parte A) antes de corrigi-lo (Parte B), como exercício deliberado.
- **Referência inexistente "Aleksey Shipilëv — JVM Anatomy Quarks: Code Cache" removida.** Não substituída por outra citação de blog não verificável no momento desta reescrita (a referência a Nitsan Wakart / psy-lob-saw também foi removida pelo mesmo motivo — não verificável sem acesso a busca). A lista de leitura adicional (Seção 14) foi reduzida a fontes primárias e módulos internos já verificados.
- **Coluna de `jstat -compiler` corrigida de "Failed" para "Bailout"**, com a distinção semântica correta entre `Bailout` (nunca compilou) e `Invalid` (compilou e foi descartado) explicitada na Seção 5 e cobrada no Exercício B2.
- **Caminho de source corrigido** de `hotspot/src/share/vm/code/codeHeap.cpp` (estrutura pré-JDK 9) para `src/hotspot/share/code/codeHeap.cpp` (estrutura atual, pós-JEP 201).

**Achados adicionais, encontrados durante a reescrita por consistência cruzada com o Módulo 2.2.2 (já auditado), além do escopo original do relatório:**

- **Descrição dos segmentos corrigida**: a versão original descrevia `profiled nmethods` como contendo os níveis 1–3; o correto é níveis 2–3, com o nível 1 (C1 sem profiling) indo para `non-profiled` junto com o nível 4 (C2) — corrigido na Seção 2 e refletido na Tabela 2.4.3-5.
- **Flag inventada `-XX:CodeCacheMinimumFreeSpace` removida.** O nome real é `-XX:CodeCacheMinimumUseSpace`, e é uma flag `develop`-only, indisponível em builds de produção — já documentado assim no Módulo 2.2.2; este módulo agora reflete o mesmo fato (Tabela 2.4.3-9).
- **`-XX:+UnlockDiagnosticVMOptions` removido do exemplo de configuração manual de segmentos.** `NonNMethodCodeHeapSize`, `ProfiledCodeHeapSize` e `NonProfiledCodeHeapSize` são flags de produto normais introduzidas pelo JEP 197, não flags diagnósticas.
- **Bug de âncora no script de monitoramento corrigido.** `grep "profiled nmethods"` casava tanto com a linha `profiled` quanto com `non-profiled` (substring), corrompendo a coluna correspondente do CSV. Corrigido ancorando no apóstrofo de abertura (`grep "'profiled nmethods'"`).

**Estruturais:**

- Módulo reestruturado das 11 seções originais para o **template de 14 seções** da Camada 6, com objetivos de aprendizagem, checkpoints, Checklist Operacional, Deep Dive, Resumo Executivo e Próximo Módulo adicionados.
- Ordem de seções corrigida: Hands-on/Laboratório agora precede Casos Reais e Anti-patterns, conforme o template.
- Os três casos sem citação (o incidente introdutório da Seção 1, e os dois casos da Seção 8) foram explicitamente rotulados como **"caso composto para fins didáticos, baseado em padrões recorrentes"**. O caso 8.2 (originalmente sobre templates Groovy) foi reformulado como um cenário de marketplace de plugins para evitar sobreposição direta com o caso introdutório já existente no Módulo 2.2.2 (que também usa um gerador de relatórios Groovy), e para ilustrar fragmentação especificamente — o ângulo que diferencia este módulo do 2.2.2, que cobre apenas esgotamento simples.
- Callouts padronizados sem prefixo de emoji, conforme Camada 9.
- Rebaselinado para OpenJDK 25 LTS em todo o documento (ambiente de laboratório, exemplos de comando, referências de versão).
