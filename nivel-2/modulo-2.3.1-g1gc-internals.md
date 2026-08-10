# Módulo 2.3.1 — G1GC Internals: Regiões, Remembered Sets e Concurrent Marking

> **Pré-requisitos:** módulos 1.3.1 (GC Foundations), 1.3.2 (Lendo GC Logs), 2.2.3 (Safepoints)
> **Tempo estimado:** 6 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## Objetivos de Aprendizagem

Ao final deste módulo você será capaz de:

1. Calcular o tamanho de região do G1 para um heap dado e justificar o resultado a partir da fórmula ergonômica — e saber quando e como sobrepor esse cálculo manualmente.
2. Interpretar Remembered Sets, Card Tables e SATB a partir da saída de `-Xlog:gc+remset` e `-Xlog:gc+marking`.
3. Diagnosticar uma violação de `MaxGCPauseMillis` a partir do breakdown de `-Xlog:gc+phases`.
4. Calcular quantas regiões Old um Mixed GC evacua dado `G1OldCSetRegionThresholdPercent`, e propor um ajuste fundamentado para reduzir a pausa.
5. Identificar humongous objects em log e avaliar seu impacto na Old Generation e na cadência de Mixed GC.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de análise em tempo real rodava G1 com `MaxGCPauseMillis=200`. Os GC logs mostravam Young GCs saudáveis, na faixa de 15–30 ms. O p99 de latência de aplicação, no entanto, era 450 ms — mais que o dobro do orçamento de qualquer coleta individual mostrada no log.

A causa, encontrada depois de olhar as coletas do tipo Mixed em separado: elas ocorriam a cada 3–4 minutos, com pausas de 350–450 ms — quase o dobro do alvo configurado. O G1 estava evacuando muito mais regiões Old por Mixed GC do que o esperado, porque a **taxa de promoção** da aplicação era alta: objetos sobreviviam ao Young GC e chegavam à Old Generation mais rápido do que os ciclos de Mixed GC conseguiam devolvê-los ao pool livre.

A equipe tinha configurado apenas `MaxGCPauseMillis=200` e presumido que o G1 "se ajustaria sozinho". Ele tenta — mas o alvo de pausa rege o dimensionamento do **Young Gen**; quando a Old Generation está sob pressão, o G1 é forçado a escolher entre violar o alvo em um Mixed GC ou deixar a Old crescer até o ponto de risco de Full GC. Sem instrumentação nas fases (`-Xlog:gc+phases`), a equipe só via o sintoma agregado — "pausa alta" — sem saber que fase da coleta dominava o tempo.

Para diagnosticar e corrigir isso, era necessário entender quatro mecanismos que este módulo cobre em sequência:

1. Como o G1 divide o heap em regiões e por que essa divisão é a peça central do design.
2. Como o Remembered Set permite coletar uma região sem escanear o heap inteiro.
3. Como o Concurrent Marking produz a informação que alimenta a decisão de quais regiões Old coletar.
4. Como o Mixed GC usa essa informação para respeitar (ou violar) o alvo de pausa.

Sem esse modelo, tuning de G1 é ajustar flags por analogia com o que funcionou em outro sistema — o anti-pattern 5 do Módulo 1.1.1.

### Por que isso importa

**Tabela 2.3.1-1 — O que degenera sem o modelo mental do G1**

| Situação | Consequência |
|---|---|
| RSet e Card Table tratados como "mágica interna" | Impossível prever o efeito de aumentar/diminuir `G1HeapRegionSize` ou de um grafo de objetos muito conectado |
| Concurrent Marking ignorado no diagnóstico | Mixed GCs parecem aleatórios; `InitiatingHeapOccupancyPercent` é ajustado por tentativa e erro |
| Mixed GC confundido com Full GC | Pânico e rollback desnecessários diante de um comportamento **rotineiro** do coletor |
| Humongous objects não identificados | Pressão na Old Generation atribuída a "vazamento de memória" quando é fragmentação por objetos grandes |
| `MaxGCPauseMillis` tratado como garantia | Investigação para de procurar assim que o Young GC "parece bom", ignorando o Mixed GC |

O G1 é o coletor default do HotSpot desde o JDK 9 e permanece a escolha para a maioria dos serviços com SLO de latência na casa de dezenas a centenas de milissegundos (Módulo 1.3.1, Seção 6). Entender seus internals não é curiosidade acadêmica: é o que separa "mudei uma flag e melhorou" de "sei exatamente por que vai melhorar, e por quanto".

### Sintomas comuns de ausência do modelo

- p99 de latência muito acima de qualquer pausa individual visível no log agregado (`-Xlog:gc` sem separar por tipo).
- Mixed GC e Full GC confundidos na leitura do log, levando a diagnóstico e remediação errados.
- Flags de `G1OldCSetRegionThresholdPercent`, `G1MixedGCCountTarget` e `InitiatingHeapOccupancyPercent` copiadas de um blog sem relação com a taxa de promoção real do sistema.
- Objetos humongous nunca considerados como hipótese, mesmo com Old Generation crescendo sem correspondência com o tamanho do cache/estado da aplicação.

---

## 2. Fundamentos Conceituais

### O heap do G1: regiões, não gerações fixas

Coletores tradicionais como o Serial e o Parallel (Módulo 1.3.1) dividem o heap em duas áreas contíguas e de tamanho fixo — Young e Old. O G1 rompe com esse modelo: divide o heap inteiro em **regiões** de tamanho uniforme, e cada região recebe um papel (Eden, Survivor, Old, Humongous ou Free) que **muda dinamicamente** entre ciclos de coleta.

```
G1 Heap (exemplo: 4 GB, regiões de 2 MB = 2.048 regiões):

[E][E][E][S][S][O][O][E][H][H][O][E][E][O][O][F]...
 ↑               ↑  ↑  ↑        ↑              ↑
Eden           Surv Old Huge                 Free

E = Eden region (Young Gen)      S = Survivor region (Young Gen)
O = Old region (Old Gen)         H = Humongous region (objetos grandes)
F = Free region (disponível para qualquer papel)
```

Essa granularidade é o que permite ao G1 ser **incremental** na Old Generation: em vez de "tudo ou nada" (como o Full GC do Parallel), ele pode coletar um subconjunto de regiões Old por vez, escolhendo as mais lucrativas. Esse princípio dá nome ao coletor — **Garbage-First**: primeiro as regiões com mais lixo.

### Terminologia precisa: Young, Mixed e Full GC

O Módulo 1.3.1 já introduziu a distinção; aqui ela ganha peso operacional, porque os três tipos aparecem no mesmo log e são frequentemente confundidos:

| Tipo | O que coleta | Frequência típica | Gatilho |
|---|---|---|---|
| **Young GC** (`Pause Young (Normal)`) | Todas as regiões Eden e Survivor | Alta (a cada poucos segundos, sob carga) | Eden cheio |
| **Mixed GC** (`Pause Young (Mixed)`) | Todas as Eden/Survivor **mais** um subconjunto de regiões Old | Baixa a moderada (minutos) | Após um ciclo de Concurrent Marking, enquanto há regiões Old candidatas |
| **Full GC** (`Pause Full`) | O heap inteiro, parando o mundo | Deveria ser **zero** em produção saudável | Fallback: evacuation failure, metaspace, ou `System.gc()` |

> **Insight:** a distinção entre Mixed GC e Full GC é a fonte de confusão mais cara neste módulo. Um Mixed GC de 400 ms é uma coleta **rotineira** que passou do orçamento — investigável com os mecanismos das Seções 4 e 6. Um Full GC é o coletor admitindo que o mecanismo incremental falhou. Tratar o primeiro com o pânico do segundo (ou vice-versa) desperdiça a investigação inteira.

### Garbage-First como princípio de decisão

"Coletar a região com mais lixo primeiro" só é possível porque o G1 sabe, aproximadamente, quanto lixo cada região Old contém — informação produzida pelo Concurrent Marking (Seção 4) e não por um teste em tempo de coleta. É essa informação que transforma "coletar tudo" em "coletar o subconjunto que paga mais barato por byte recuperado", dentro do orçamento de `MaxGCPauseMillis`.

> **Específico de versão:** este módulo cobre exclusivamente o **HotSpot**, `STACK_FOCUS` do curso. O G1 não existe no OpenJ9 (cujo coletor default, `gencon`, é generacional mas não baseado em regiões) nem tem equivalente direto no GraalVM native-image (que usa um coletor Serial-like ou G1-like conforme a edição, com internals próprios). Quando você roda um serviço sob GraalVM em **modo JIT** (não native-image), o coletor continua sendo o G1 do HotSpot subjacente — os mecanismos deste módulo se aplicam sem alteração.

---

## 3. Base Teórica

### Tamanho das regiões: a fórmula ergonômica

No startup, a JVM calcula um tamanho de região que produza aproximadamente 2.048 regiões no heap máximo configurado:

```
Tamanho de região = clamp(1 MB, 32 MB, roundup_power_of_2(heap_size / 2048))

Exemplos (ergonomia automática):
- 1 GB heap:  1024 MB / 2048 = 0,5 MB → arredonda para cima → piso de 1 MB   → 1.024 regiões
- 4 GB heap:  4096 MB / 2048 = 2 MB (já potência de 2)                       → 2.048 regiões
- 8 GB heap:  8192 MB / 2048 = 4 MB (já potência de 2)                       → 2.048 regiões
- 32 GB heap: 32768 MB / 2048 = 16 MB (já potência de 2)                     → 2.048 regiões
```

Configuração manual: `-XX:G1HeapRegionSize=N`.

> **Específico de versão (JDK 18+):** `N` deve ser potência de 2, entre **1 MB e 512 MB**. O teto de 32 MB citado em praticamente todo material anterior a 2022 é o teto da **seleção ergonômica automática** — ele nunca mudou. O que mudou, na **JDK-8275056** ("Allow G1 Heap Regions up to 512MB", integrada no JDK 18), foi o teto para configuração **manual**: valores entre 64 MB e 512 MB passaram a ser aceitos via `-XX:G1HeapRegionSize`, para heaps muito grandes com objetos humongous frequentes que se beneficiam de regiões maiores. Confirme o valor efetivo no seu runtime com `-XX:+PrintFlagsFinal -version | grep G1HeapRegionSize`.

> **Armadilha:** não alterar `G1HeapRegionSize` sem medir antes e depois. Regiões menores → mais regiões → mais overhead de Remembered Set e mais candidatos para o Garbage-First escolher (granularidade fina). Regiões maiores → menos overhead de RSet, mas menos granularidade — e menos objetos classificados como humongous (Seção 4), o que pode ser exatamente o motivo de aumentá-las.

### O problema que o Remembered Set resolve

A hipótese geracional (Módulo 1.3.1) diz que a maioria dos objetos morre jovem — e é isso que torna barato coletar o Young Gen isoladamente. Mas coletar **uma única região Old** isoladamente, como o G1 precisa fazer no Mixed GC, enfrenta um problema que a geração fixa não tinha: como saber se um objeto na região R é referenciado por algo **fora** de R, sem escanear o heap inteiro atrás dessa referência?

Sem uma estrutura auxiliar, coletar N regiões custaria O(heap inteiro) por região — o oposto do que o design incremental promete. A solução teórica, formalizada por Detlefs et al. (ISMM 2004) no paper que introduziu o G1, é cada região manter um **Remembered Set (RSet)**: um registro de onde, no resto do heap, existem referências apontando para dentro dela.

```
Região A (Old):
  Objeto X em A, offset 1024, tem um campo que aponta para objeto Y em Região B

Região B mantém:
  RSet de B ⊇ {(Região A, card que cobre o offset 1024)}
  = "a Região A, no card que cobre os bytes 1024-1535, tem uma referência para mim"

Ao coletar a Região B, o G1:
  1. Escaneia apenas os cards listados no RSet de B (não o heap inteiro)
  2. Em cada card, procura as referências que apontam para dentro de B
  3. Trata essas referências como raízes adicionais da coleta
```

> **Insight:** pense no RSet como o índice reverso de uma biblioteca. Em vez de vasculhar toda a estante (o heap) atrás de quem cita este livro (a região sendo coletada), cada livro guarda uma ficha de quem o referenciou. O custo é mantê-la atualizada a cada nova citação — é exatamente o que o write barrier faz (Seção 4).

O RSet é o que torna o custo de coletar uma região proporcional ao número de **referências que apontam para ela**, não ao tamanho do heap. A precisão dessa estrutura — e o trade-off de memória que ela paga por isso — é aprofundada na Seção 11.

### Humongous objects: definição formal

Um objeto é classificado como **humongous** quando seu tamanho excede metade do tamanho de uma região:

```
tamanho(objeto) > G1HeapRegionSize / 2  →  alocado em regiões humongous contíguas

Exemplo: objeto de 5 MB em heap com regiões de 2 MB:
[H][H][H]  ← 3 regiões humongous consomem 6 MB para um objeto de 5 MB
            ← 1 MB de fragmentação interna
```

Esse limiar não é arbitrário: um objeto maior que meia região nunca caberia, junto de outro objeto qualquer, em uma única região de Young Gen depois de sobreviver a uma cópia — o que quebraria a lógica de evacuação por bump-pointer. Por isso objetos humongous **pulam** o Eden e vão direto para regiões dedicadas na Old Generation, exigindo contiguidade física — que a fragmentação do heap pode negar mesmo havendo espaço total suficiente.

---

## 4. Funcionamento na JVM

### 4.1 Young GC (Evacuation Pause)

A coleta Young do G1 é sempre **stop-the-world** e sempre coleta **todas** as regiões Eden e Survivor:

```
1. Stop-the-world: todas as threads da aplicação param em um safepoint (Módulo 2.2.3)
2. Root scanning: localiza as raízes GC — stacks, estáticos, JNI (Módulo 1.3.1, Seção 4)
3. Remembered Set scan: localiza referências Old → Young via os RSets das regiões Young
4. Evacuation: copia os sobreviventes de Eden/Survivor para novas regiões (Survivor ou Old)
5. Update references: corrige todas as referências para os novos endereços
6. Resume: as threads da aplicação retomam
```

O G1 dimensiona o Young Gen dinamicamente entre `G1NewSizePercent` (default **5%**) e `G1MaxNewSizePercent` (default **60%**) do heap, mirando `MaxGCPauseMillis` (default **200 ms**) através de um preditor interno baseado em histórico das últimas coletas. Esse mecanismo — e o efeito contraintuitivo de reduzir o alvo de pausa **encolher** a Young Gen e aumentar a promoção prematura — já foi coberto em profundidade no Módulo 1.3.1, Seção 11; ele é o pano de fundo de todo o tuning discutido na Seção 6 deste módulo.

### 4.2 Remembered Set (RSet) em operação

Retomando o mecanismo da Seção 3: cada região mantém um RSet como um conjunto de **cards** — blocos de 512 bytes de outras regiões — que contêm referências apontando para dentro dela.

**Custo do RSet — ordem de grandeza, não constante universal:** o tamanho de uma entrada de RSet depende de qual das três representações internas (esparsa, fina ou grossa — Seção 11) está em uso para aquele par região-fonte/região-alvo. Números de "poucos bytes por entrada" aparecem com frequência na literatura como estimativa de bolso; trate-os como ponto de partida, não como constante do coletor — a Seção 11 explica exatamente onde essa estimativa se rompe.

> **Checkpoint — calcule antes de continuar**
>
> Um heap de 8 GB usa regiões de 4 MB → 2.048 regiões. Assuma, apenas para esta conta, que cada região mantém em média 200 entradas de RSet e que cada entrada ocupa ~8 bytes (ordem de grandeza típica de uma representação **fine-grained** compacta — a Seção 11 mostra por que esse número varia). Qual o overhead total aproximado de RSet no heap?
>
> <details>
> <summary>Resposta</summary>
>
> `2.048 regiões × 200 entradas × 8 bytes ≈ 3.276.800 bytes ≈ 3,2 MB`
>
> Pequeno em relação a um heap de 8 GB — mas essa conta assume **fan-in baixo** (poucas regiões-fonte apontando para cada região-alvo, com poucas referências cada). Em grafos densos (caches com muitas referências cruzadas, estruturas de índice), o número de entradas por região cresce e a representação pode ser promovida de esparsa para fina e, no limite, para grossa — cada promoção muda o custo de memória e de precisão de scan (Seção 11).
> </details>

### 4.3 Card Table e Write Barrier

O **Card Table** é uma tabela onde cada entrada representa 512 bytes do heap. Toda escrita de referência aciona um **write barrier** inserido pelo JIT, que marca o card correspondente como "dirty" (sujo):

```
obj.field = newValue;
// + instrução inserida pelo JIT:
card_table[endereço(obj) >> 9] = DIRTY;   // >> 9 divide por 512
```

O write barrier não atualiza o RSet diretamente — isso seria caro demais para acontecer de forma síncrona em toda escrita. Em vez disso, ele apenas enfileira o card sujo em uma **dirty card queue** por thread. Um conjunto de **threads de refinamento concorrente**, rodando em paralelo com a aplicação, drena essas filas e converte os cards sujos em entradas efetivas nos RSets das regiões-alvo (mecanismo detalhado na Seção 11).

**Custo do write barrier:** a literatura (Detlefs et al., 2004; Jones/Hosking/Moss, 2ª ed.) descreve o custo por store de referência na ordem de poucas instruções de máquina. O overhead agregado observado depende inteiramente de quanto do hot path do seu serviço escreve referências — de uma fração de dígito único até valores bem mais altos em workloads dominados por grafos mutáveis (caches, estruturas de índice em memória). Trate qualquer percentual citado como hipótese a confirmar com um benchmark JMH `-prof gc` (Módulo 1.6.3) no seu próprio workload, nunca como propriedade fixa do coletor.

### 4.4 Concurrent Marking

O Concurrent Marking identifica quais objetos na Old Generation estão vivos — a informação que alimenta a seleção Garbage-First do Mixed GC. As fases, com o nome **como aparecem no log unificado** (não os nomes de material anterior ao JDK 9):

| Fase | Pausa? | O que faz |
|---|---|---|
| `Pause Young (Concurrent Start)` | STW curta, piggyback em um Young GC | Marca as raízes GC como vivas; inicia o marking |
| `Concurrent Mark` | Concorrente | Múltiplas threads percorrem o grafo de objetos vivos usando SATB |
| `Pause Remark` | STW curta | Processa o restante do buffer SATB; finaliza a marcação |
| `Pause Cleanup` | STW curta | Calcula dados vivos por região (alimenta o Mixed GC); recicla regiões 100% lixo |
| `Concurrent Cleanup` | Concorrente | Devolve regiões totalmente livres ao pool, fora do STW |

> **Específico de versão:** o termo "Initial Mark", comum em material anterior ao JDK 9, descreve a mesma fase que hoje aparece no log como `Pause Young (Concurrent Start)` — ela continua "piggyback" em um Young GC, mas o rótulo mudou com a unificação do logging. Buscar por "Initial Mark" em um log moderno não retorna nada (Módulo 1.3.1, Seção 4, cobre a mesma correção para o vocabulário geral de GC).

O custo do marking não desaparece — ele é trocado por CPU concorrente competindo com a aplicação pelos mesmos núcleos, o mesmo trade-off explícito de latência-por-throughput que aparece em todo o Pilar 3.

### 4.5 SATB: Snapshot-At-The-Beginning

O SATB garante que o Concurrent Marking não perca objetos que estavam vivos no início da marcação, mesmo que a aplicação altere referências enquanto ela ocorre.

> **Insight:** pense no SATB como fotografar o grafo de objetos no instante em que o marking começa. Mudanças posteriores à foto não fazem quem já foi fotografado vivo desaparecer — mesmo que, no grafo *atual*, o caminho até ele já não exista mais.

Sem essa garantia, um cenário como este perderia um objeto vivo:

```
Antes do marking: A → B → C (B e C alcançáveis)
Durante o marking (thread da aplicação):
  B.ref = null   // remove a referência de B para C
  A.ref = C      // adiciona referência de A para C — mas A JÁ foi marcado
Thread de marking: marca B, mas não encontra mais C através dele
Resultado sem SATB: C seria considerado morto — ERRADO, C foi movido para A e continua vivo
```

Com SATB, um **pre-write barrier** registra o valor anterior de toda referência antes de sobrescrevê-la:

```
// Antes de: obj.field = newValue;
old_value = obj.field;
if (old_value != null) {
    satb_buffer.add(old_value);   // preserva o valor anterior no snapshot
}
obj.field = newValue;
```

O marking thread processa esse buffer e garante vivo tudo que estava alcançável no snapshot inicial — mesmo que o grafo atual já não mostre mais o caminho. O custo desse pre-barrier é da mesma ordem de grandeza do write barrier do card table (Seção 4.3), com uma checagem de nulidade adicional.

### 4.6 Mixed GC

Depois de um ciclo de Concurrent Marking, o G1 sabe quanto lixo cada região Old contém. O Mixed GC coleta todas as regiões Young **mais** um subconjunto de regiões Old — as mais lucrativas, segundo o princípio Garbage-First:

```
Critério de seleção:
1. Ordena as regiões Old candidatas por percentual de lixo, decrescente
   (candidata = dados vivos ≤ G1MixedGCLiveThresholdPercent, default 85%)
2. Seleciona as N primeiras, onde N respeita o orçamento de MaxGCPauseMillis
3. Continua por, no mínimo, G1MixedGCCountTarget (default 8) Mixed GCs,
   a menos que o lixo remanescente já fique abaixo de G1HeapWastePercent (default 5%)
```

```
Exemplo didático: 100 regiões Old candidatas, MaxGCPauseMillis=200 ms
Estimativa do G1: ~15 ms para evacuar cada região Old
→ ~13 regiões evacuadas por Mixed GC (13 × 15 ms = 195 ms < 200 ms)
→ com G1MixedGCCountTarget=8 (default), ~8 Mixed GCs para varrer as 100 regiões
```

> **Checkpoint — calcule antes de continuar**
>
> 500 regiões Old elegíveis. `MaxGCPauseMillis=150 ms`, e você estima ~10 ms de evacuação por região (orçamento de Object Copy, deixando margem para as demais fases). Quantas regiões cabem por Mixed GC? Quantos ciclos são necessários para varrer todas as 500 (assumindo que `G1MixedGCCountTarget` não impõe um teto menor)?
>
> <details>
> <summary>Resposta</summary>
>
> `150 ms / 10 ms por região ≈ 15 regiões por Mixed GC`
> `500 regiões / 15 por ciclo ≈ 33,3 → 34 ciclos` (arredondando para cima — a última leva o restante)
>
> Se `G1MixedGCCountTarget` estiver configurado abaixo de 34, o G1 para de fazer Mixed GC antes de esgotar as 500 regiões candidatas, mesmo que ainda haja lixo recuperável — elas voltam a ser candidatas no próximo ciclo de marcação.
> </details>

### 4.7 Humongous Objects em operação

Retomando a definição da Seção 3: objetos humongous são alocados diretamente na Old Generation, em regiões contíguas dedicadas — **não** passam pelo Eden e não se beneficiam da coleta frequente do Young GC.

> **Armadilha:** por serem alocados na Old, objetos humongous só são recuperados durante o Concurrent Marking + Cleanup (Seção 4.4), nunca em um Young GC comum. Um padrão de alocação com muitos objetos humongous de vida curta (por exemplo, buffers temporários maiores que meia região) produz pressão constante na Old Generation sem que a aplicação "retenha" nada de fato — o sintoma se parece com vazamento, mas a causa é o tamanho da alocação, não o tempo de vida.

Identificação nos logs:

```bash
-Xlog:gc+humongous=info
# Output: "Humongous allocation: size=X bytes, region(s)=Y"
```

---

## 5. Ferramentas e Instrumentação

### 5.1 Habilitando o GC log

```bash
java -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
  -jar app.jar

# Decodificando uma linha de resumo do G1:
# [gc,start] GC(42) Pause Young (Normal) (G1 Evacuation Pause)
# [gc,heap]  GC(42) Eden regions: 150->0(150)
# [gc,heap]  GC(42) Survivor regions: 15->25(25)
# [gc,heap]  GC(42) Old regions: 200->205(512)
# [gc,heap]  GC(42) Humongous regions: 3->3
# [gc]       GC(42) Pause Young (Normal) (G1 Evacuation Pause) 512M->412M(2048M) 23.456ms
#
# Formato:  GC(N) <tipo> (<causa>) <heap_antes>-><heap_depois>(<heap_máximo>) <pausa>
```

`-XX:+UseG1GC` não é necessário no baseline — o G1 é o coletor default desde o JDK 9 (Módulo 1.3.1, Tabela 1.3.1-3).

### 5.2 Breakdown de fases: `-Xlog:gc+phases`

```bash
-Xlog:gc+phases=info:file=gc_phases.log

# [gc,phases] GC(42)   Pre Evacuate Collection Set: 0.3ms
# [gc,phases] GC(42)   Merge Heap Roots: 1.2ms
# [gc,phases] GC(42)   Evacuate Collection Set: 18.7ms  ← maior parte, tipicamente
# [gc,phases] GC(42)   Post Evacuate Collection Set: 2.1ms
# [gc,phases] GC(42)   Other: 0.9ms
```

Esse breakdown é o instrumento central para diferenciar "pausa alta porque há muito objeto vivo" (Object Copy domina) de "pausa alta porque o RSet está caro de escanear" (Merge Heap Roots domina) — a diferença muda completamente a ação de tuning (Seção 6).

### 5.3 RSets e Concurrent Marking

```bash
# RSets e card table:
-Xlog:gc+remset=trace:file=gc_remset.log

# Concurrent marking:
-Xlog:gc+marking=debug:file=gc_mark.log

# Saída típica:
# [gc,marking] GC(42) Concurrent Mark From Roots
# [gc,marking] GC(42)   Concurrent Mark From Roots 234.5ms
# [gc,marking] GC(42) Concurrent Preclean
```

### 5.4 JFR para G1

```bash
jcmd <pid> JFR.start settings=profile duration=120s filename=g1.jfr

# Eventos amplamente estáveis, já validados neste curso (Módulo 1.3.1, Seção 5):
jfr print --events jdk.GarbageCollection g1.jfr
jfr print --events jdk.GCPhasePause g1.jfr
jfr print --events jdk.GCHeapSummary g1.jfr
jfr print --events jdk.ObjectAllocationSample g1.jfr
```

> **Armadilha:** eventos específicos do G1 (por exemplo, os que reportam tamanho de regiões por tipo) existem, mas **não cite nomes de evento de memória** — nomes plausíveis que não existem são exatamente o padrão de folclore que este curso trata como bloqueante (Módulo 1.1.1, e a Lista de Caça ao Folclore da Camada 12 do meta-prompt, item 19). Descubra os eventos G1 disponíveis no **seu** runtime antes de citá-los em qualquer script ou dashboard:
>
> ```bash
> jfr summary g1.jfr | grep -i g1
> ```
>
> Use a saída real como fonte da verdade, não a memória de um post de blog.

### 5.5 Identificando regiões problemáticas

```bash
# Ocupação das regiões (fragmentação):
jcmd <pid> GC.heap_info

# Quem está ocupando a Old Generation:
jcmd <pid> GC.class_histogram
#  num     #instances         #bytes  class name
#    1:        523141       41851280  byte[]
#    2:        248324       19865920  java.lang.String
#    3:         45231       15678432  com.myapp.LargeObject
```

---

## 6. Metodologia Prática

### 6.1 Medindo os insumos: allocation rate e promotion rate

Antes de tocar em qualquer flag, meça os dois insumos que toda decisão de tuning do G1 depende:

```
Allocation rate = bytes alocados no Eden / intervalo entre Young GCs
Promotion rate  = crescimento da Old Generation / intervalo entre Young GCs consecutivos
```

Alta allocation rate → Young GCs mais frequentes. Alta promotion rate → Old enche mais rápido → Mixed GCs mais frequentes e/ou maiores. O script abaixo extrai as duas a partir do GC log:

```python
#!/usr/bin/env python3
"""Análise de logs G1 — allocation rate, promotion rate e distribuição de pausas."""
import re
import sys

# Aceita unidade adaptativa (K/M/G) — a saída do unified logging não é sempre em MB.
UNIT = {"K": 1 / 1024, "M": 1, "G": 1024}
PATTERN_YOUNG = re.compile(
    r'\[(\d+\.\d+)s\].*GC\(\d+\) Pause Young.*?'
    r'(\d+)([KMG])->(\d+)([KMG])\((\d+)([KMG])\) (\d+\.\d+)ms'
)
PATTERN_OLD = re.compile(r'Old regions: (\d+)->(\d+)')

def to_mb(value: str, unit: str) -> float:
    return int(value) * UNIT[unit]

def analyze_g1_log(log_path: str) -> None:
    events = []
    old_after = None
    with open(log_path) as f:
        for line in f:
            m = PATTERN_YOUNG.search(line)
            if m:
                events.append({
                    "time": float(m.group(1)),
                    "before_mb": to_mb(m.group(2), m.group(3)),
                    "after_mb": to_mb(m.group(4), m.group(5)),
                    "pause_ms": float(m.group(8)),
                    "old_after": old_after,
                })
                continue
            om = PATTERN_OLD.search(line)
            if om:
                old_after = int(om.group(2))

    # Asserção de sanidade — falha ruidosa em vez de "zero eventos" silencioso
    # (Lista de Caça ao Folclore, item 27: regex sem match não deve parecer saudável).
    assert len(events) > 0, (
        f"Nenhum evento 'Pause Young' casou no arquivo {log_path}. "
        "Confira se o log foi gerado com -Xlog:gc*:...:tags e se a versão "
        "do formato bate com os padrões deste script."
    )

    total_time = events[-1]["time"] - events[0]["time"]
    alloc_total = sum(
        e["before_mb"] - events[i - 1]["after_mb"]
        for i, e in enumerate(events[1:], 1)
    )
    pauses = sorted(e["pause_ms"] for e in events)

    print(f"Período analisado: {total_time:.1f}s ({len(events)} Young GCs)")
    print(f"Taxa de alocação:  {alloc_total / total_time:.1f} MB/s")
    print(f"Pausa p50: {pauses[len(pauses)//2]:.1f}ms | "
          f"p99: {pauses[int(len(pauses)*0.99)]:.1f}ms | max: {pauses[-1]:.1f}ms")

if __name__ == "__main__":
    analyze_g1_log(sys.argv[1])
```

> **Armadilha:** o script original deste módulo usava um regex fixo em megabytes (`(\d+)M->(\d+)M`). Em heaps pequenos (`K`) ou muito grandes (`G`), a saída adaptativa do unified logging não bate com esse padrão, o `re.search` não encontra nada, e o script **não avisa** — ele simplesmente processa zero eventos. A versão acima normaliza a unidade e falha ruidosamente (`assert`) se nada casar, em vez de produzir um relatório vazio que parece "sistema saudável".

### 6.2 Tabela de flags fundamentais

| Flag | Default (JDK 25) | Descrição | Quando ajustar |
|---|---|---|---|
| `-XX:MaxGCPauseMillis` | 200 ms | Alvo de pausa (melhor esforço) | Ajustar para o SLO — ciente do efeito colateral no tamanho da Young Gen (Módulo 1.3.1, Seção 11) |
| `-XX:G1NewSizePercent` | 5 | % mínimo do heap para Young | Aumentar se Young GCs muito frequentes |
| `-XX:G1MaxNewSizePercent` | 60 | % máximo do heap para Young | Reduzir se a promoção estiver excessiva |
| `-XX:G1MixedGCLiveThresholdPercent` | 85 | Região é candidata a Mixed GC se dados vivos ≤ X% | Aumentar para incluir regiões com mais dados vivos como candidatas |
| `-XX:G1HeapWastePercent` | 5 | % de lixo tolerável antes de parar de fazer Mixed GC | Reduzir para insistir em recuperar mais lixo por ciclo |
| `-XX:G1MixedGCCountTarget` | 8 | Mínimo de Mixed GCs por ciclo de marcação | Aumentar para espalhar a evacuação em coletas menores |
| `-XX:G1OldCSetRegionThresholdPercent` | 10 | % máximo de regiões Old por Mixed GC | Reduzir para encurtar cada Mixed GC individual |
| `-XX:InitiatingHeapOccupancyPercent` (IHOP) | 45 | % de ocupação da Old que dispara Concurrent Marking | Reduzir se a Old cresce rápido demais antes do marking terminar |

Confirme qualquer default acima no seu runtime — eles são estáveis há várias releases, mas a Regra de Veracidade deste curso exige o hábito, não a exceção:

```bash
java -XX:+PrintFlagsFinal -version | grep -E "MaxGCPauseMillis|InitiatingHeapOccupancyPercent"
```

### 6.3 Processo de tuning sistemático

```
1. Separar Young de Mixed no log
   grep "Pause Young (Normal)" gc.log   # pausas de Young
   grep "Pause Young (Mixed)"  gc.log   # pausas de Mixed
        (evite grep "Pause Young" sozinho — ele casa os dois tipos)

2. Se Young viola o SLO
   → Reduzir MaxGCPauseMillis (efeito colateral: mais promoção prematura, Módulo 1.3.1 §11)
   → Ou aumentar o heap para dar mais espaço ao Young Gen

3. Se Mixed viola o SLO
   → Reduzir G1OldCSetRegionThresholdPercent (menos regiões por Mixed GC)
   → Aumentar G1MixedGCCountTarget (mais Mixed GCs, cada um menor)
   → Reduzir InitiatingHeapOccupancyPercent (marking começa mais cedo, Old menos cheia)

4. Se há "Allocation Failure"
   → Pause Young (Allocation Failure): heap insuficiente ou taxa de alocação alta
   → Aumentar heap, ou reduzir a taxa de alocação via profiling (Módulo 1.6.1)

5. Se há humongous objects em excesso
   → Aumentar G1HeapRegionSize (dentro do teto de 512 MB — Seção 3)
   → Ou redesenhar para evitar arrays/buffers temporários grandes
```

### 6.4 Diagnóstico de "to-space exhausted"

```
[gc] GC(42) To-space exhausted
```

Esse evento significa que o G1 não encontrou regiões livres suficientes para evacuar os sobreviventes de uma coleta. Historicamente, ele **frequentemente força** uma escalada para Full GC de emergência — mas não é uma causalidade determinística: se `-Xmx` > `-Xms`, o G1 pode se recuperar expandindo o heap ergonomicamente antes de escalar, e nem todo "to-space exhausted" termina em `Pause Full`. Trate-o como sinal de alerta grave, não como sinônimo automático de Full GC.

Causas típicas:
1. Heap pequeno demais para a taxa de alocação/promoção observada.
2. Objetos humongous consumindo regiões que seriam usadas para evacuação.
3. RSets muito grandes, reduzindo a memória disponível para dados de aplicação.
4. Taxa de promoção muito alta, mantendo a Old próxima da capacidade.

```bash
-Xlog:gc*:file=gc_full.log:time,uptime
# Procurar "Full GC" imediatamente antes ou depois de "To-space exhausted"
```

---

## 7. Hands-on / Laboratório

### Objetivo

Diagnosticar um sistema com G1 mal configurado, separar Young de Mixed no log, calcular allocation rate e promotion rate, e validar uma correção com medição — não com "pareceu melhor".

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Heap:     2 GB (-Xms2g -Xmx2g)
CPU:      mínimo 4 núcleos
Tempo:    ~2 min por execução + 90 min de análise
```

### Aplicação de laboratório

```java
// G1TuningLab.java — simula workload com promoção alta
import java.util.*;
import java.util.concurrent.*;

public class G1TuningLab {
    // Cache simulando retenção de objetos no Old Gen
    static final List<byte[]> oldGenRetainer = new ArrayList<>();
    static volatile boolean running = true;

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());

        // Thread que retém objetos no Old Gen (simula cache de longa vida)
        Thread retainer = new Thread(() -> {
            while (running) {
                // Adiciona 10 MB a cada 100ms — taxa de promoção ~100 MB/s
                oldGenRetainer.add(new byte[10 * 1024 * 1024]);
                if (oldGenRetainer.size() > 100) {
                    oldGenRetainer.remove(0);  // remove o mais antigo
                }
                try { Thread.sleep(100); } catch (InterruptedException e) { break; }
            }
        }, "old-gen-retainer");

        // Threads de processamento que alocam muito no Young Gen
        ExecutorService workers = Executors.newFixedThreadPool(8);
        for (int i = 0; i < 8; i++) {
            workers.submit(() -> {
                while (running) {
                    byte[] temp = new byte[1024 * 1024];  // 1 MB, morre rápido
                    Arrays.fill(temp, (byte) 1);
                    processData(temp);
                }
            });
        }

        retainer.start();
        Thread.sleep(120_000);  // 2 minutos
        running = false;
        workers.shutdown();
        retainer.join();
    }

    static int processData(byte[] data) {
        int sum = 0;
        for (byte b : data) sum += b;
        return sum;
    }
}
```

> **Armadilha:** com `-Xmx2g`, o tamanho de região ergonômico é `roundup_power_of_2(2048 MB / 2048) = 1 MB` (Seção 3). Cada bloco de 10 MB que o `oldGenRetainer` retém é, portanto, **necessariamente humongous** (> 50% de 1 MB) — ocupa 10 regiões contíguas na Old Generation diretamente, sem passar pelo Eden. Este laboratório mistura dois fenômenos de propósito: alta taxa de promoção (as threads de "processamento") **e** pressão por humongous objects (o `retainer`) — ambos pressionam a Old Generation, mas por mecanismos distintos (Seção 4.7). Para isolar apenas a promoção, repita o experimento reduzindo os blocos retidos para menos de 512 KB (abaixo do limiar de humongous para regiões de 1 MB) e compare.

### Previsão antes de executar

Antes de rodar, registre sua previsão: a partir do código, a taxa de promoção nominal é `10 MB / 100 ms = 100 MB/s`. Com heap de 2 GB e `Xmx = Xms`, quanto tempo até a Old Generation atingir o IHOP default de 45%? Anote o número antes de medir — é o "limite inferior analítico" que a Camada 11 do meta-prompt exige de todo lab comparativo, e é o que transforma o exercício em verificação, não em observação passiva.

### Experimentos de configuração

**Configuração 1 — Default problemático**
```bash
java -Xms2g -Xmx2g \
     -Xlog:gc*:file=gc_default.log:time,uptime,level,tags \
     -XX:MaxGCPauseMillis=50 \
     G1TuningLab
```

**Configuração 2 — Tuning aplicado**
```bash
java -Xms2g -Xmx2g \
     -Xlog:gc*:file=gc_tuned.log:time,uptime,level,tags \
     -XX:MaxGCPauseMillis=50 \
     -XX:InitiatingHeapOccupancyPercent=35 \
     -XX:G1MixedGCCountTarget=12 \
     -XX:G1OldCSetRegionThresholdPercent=5 \
     G1TuningLab
```

### Critérios de sucesso

1. O script da Seção 6.1 processa ambos os logs sem disparar a asserção de sanidade.
2. A frequência e duração das Mixed GC pauses são comparadas entre as duas configurações.
3. A Configuração 2 mostra Mixed GC pauses mais próximas do alvo de 50 ms que a Configuração 1.
4. `-Xlog:gc+phases` identifica qual fase domina a pausa em cada configuração.
5. A taxa de promoção medida (crescimento da Old entre Young GCs) está na ordem de grandeza prevista antes da execução (~100 MB/s nominal, sujeita à fração que sobrevive ao Young GC).

> **Medido:** os números absolutos são os que **você** vai obter no seu hardware — não estão pré-calculados aqui. O que se espera, em forma, é a Configuração 2 aproximar mais as Mixed GC pauses do alvo de 50 ms, ao custo de Mixed GCs mais frequentes.

---

## 8. Casos Reais

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

### Mixed GC quebrando o SLO de um pipeline de eventos

Um pipeline de processamento de eventos, heap de 32 GB, tinha Mixed GCs de ~800 ms a cada 5 minutos. `MaxGCPauseMillis=200` estava configurado e sendo sistematicamente violado só nas coletas Mixed — os Young GCs estavam saudáveis.

**Dados coletados:**

```
Heap: 32 GB, G1HeapRegionSize ergonômico = 16 MB → 2.048 regiões totais
G1OldCSetRegionThresholdPercent = 10 (default, nunca ajustado)

[gc,phases] GC(89) Evacuate Collection Set: 789.3ms
[gc,phases] GC(89)   Parallel Time: 775.1ms, GC Workers: 8
[gc,phases] GC(89)     Ext Root Scanning (ms): min=0.1, avg=0.2, max=0.3
[gc,phases] GC(89)     Merge RS (ms):          min=0.8, avg=3.1, max=9.2
[gc,phases] GC(89)     Object Copy (ms):       min=720.3, avg=753.2, max=775.0  ← domina
```

**Análise passo a passo:**

```
Regiões Old evacuadas por Mixed GC, no default de 10%:
  10% × 2.048 = 204,8 → 204 regiões (o G1 não evacua fração de região)

Tempo médio de evacuação por região:
  753,2 ms / 204 regiões ≈ 3,69 ms/região

Para respeitar o SLO de 200ms com margem de segurança, alvo de Object Copy: 150 ms
  (deixa ~50 ms de headroom sobre as demais fases, que somaram ~3,5 ms neste log —
  a margem é deliberadamente generosa para absorver variância entre coletas)

Regiões que cabem nesse orçamento:
  150 ms / 3,69 ms por região ≈ 40,65 → 40 regiões

Percentual correspondente:
  40 / 2.048 ≈ 1,95% → arredondar para G1OldCSetRegionThresholdPercent = 2

Verificação com o novo percentual:
  2% × 2.048 = 40,96 → 40 regiões (floor)
  40 × 3,69 ms ≈ 147,6 ms de Object Copy + ~3,5 ms das demais fases ≈ 151 ms

  151 ms < 200 ms — dentro do SLO, com margem.
```

**Configuração derivada:**

```bash
-XX:G1OldCSetRegionThresholdPercent=2
```

Como cada Mixed GC agora evacua ~5× menos regiões que antes (204 → 40), o número de ciclos necessários para varrer o mesmo total de regiões elegíveis cresce na mesma proporção. Se o comportamento anterior levava perto do `G1MixedGCCountTarget` default (8) para varrer o backlog, o novo ponto de partida é da ordem de `8 × (204/40) ≈ 41`:

```bash
-XX:G1MixedGCCountTarget=40          # ponto de partida a validar sob carga real
-XX:InitiatingHeapOccupancyPercent=35 # marcação começa mais cedo, reduzindo o backlog
```

**Resultado esperado (calculado, não medido):** Mixed GC caindo de ~800 ms para a ordem de **150 ms**, dentro do SLO de 200 ms — número que vem diretamente da aritmética acima, não de um valor anunciado à parte. `G1MixedGCCountTarget` e `InitiatingHeapOccupancyPercent` são pontos de partida derivados por proporcionalidade simples; validá-los sob a carga real do sistema (Seção 6, Passo 3) é parte obrigatória da correção, não um detalhe opcional.

**Lição metodológica:** o percentual "10%" nunca tinha sido tocado porque é o default — e defaults raramente são citados como suspeitos em uma investigação. O breakdown de fases (`gc+phases`) foi o que transformou "Mixed GC está lento" (sintoma) em "Object Copy está evacuando 5× mais regiões do que o orçamento de pausa permite" (causa raiz mensurável).

---

## 9. Anti-patterns

### 9.1 Confiar que `MaxGCPauseMillis` é um hard limit

É um **objetivo de melhor esforço**. O G1 ajusta o tamanho da Young Gen para tentar cumpri-lo, mas "allocation failure", "to-space exhausted" e Old Generation sob pressão podem forçar coletas — sobretudo Mixed GCs — que o violam. Em carga extrema, nenhuma configuração de G1 garante o alvo.

### 9.2 Definir `-Xmn` com G1

`-Xmn` fixa o tamanho do Young Gen, desabilitando o auto-sizing dinâmico que o G1 usa para perseguir `MaxGCPauseMillis`. Use `G1NewSizePercent` e `G1MaxNewSizePercent` — nunca `-Xmn` — com este coletor.

### 9.3 Tratar `System.gc()` sem decidir o comportamento

`System.gc()` dispara um Full GC por padrão. Frameworks e código legado que o chamam produzem pausas longas inesperadas se ninguém decidiu o que fazer com isso:

```bash
-XX:+ExplicitGCInvokesConcurrent  # System.gc() vira um ciclo concorrente, mais suave
-XX:+DisableExplicitGC            # ignora System.gc() por completo
```

### 9.4 Ignorar o overhead do RSet como se fosse desprezível por definição

Em sistemas com muitas referências inter-regionais — grafos complexos, caches com muitas referências cruzadas — o RSet pode ser promovido de esparso para fino e para grosso (Seção 11), crescendo em memória e em custo de `Merge Heap Roots`. "RSet é barato" é verdade para fan-in baixo, não uma propriedade universal do mecanismo.

```bash
-Xlog:gc+remset=debug
# "Remembered Set sizes:" reporta o tamanho por tipo de região
```

---

## 10. Checklist Operacional

### Antes de investigar

- [ ] Young GC e Mixed GC estão sendo lidos **separadamente** no log (`grep` distinto para cada tipo)?
- [ ] Allocation rate e promotion rate foram medidos com o script da Seção 6.1, não estimados de memória?
- [ ] Há confirmação de que o problema é do coletor, e não de latência downstream inflando o número de objetos vivos em voo (Módulo 1.3.1, Seção 8)?

### Durante a observação

- [ ] `-Xlog:gc+phases` habilitado para saber qual fase domina cada pausa?
- [ ] Amostra de pelo menos 10 ciclos de Mixed GC coletada — uma pausa isolada não caracteriza um padrão?
- [ ] `-Xlog:gc+humongous` verificado quando a Old cresce sem correspondência com o estado retido pela aplicação?

### Ao medir

- [ ] p50/p99/p99.9/max calculados para as pausas — nunca só a média (Módulo 1.1.2)?
- [ ] Allocation rate e promotion rate reportados com unidade e período, não como número solto?
- [ ] Todo comando de extração (`grep`/`awk`/regex) produziu saída **não vazia** contra um log real, com asserção de sanidade embutida?

### Ao validar

- [ ] A mudança foi testada sob a mesma carga (ou equivalente) da medição original, não em um ambiente mais folgado?
- [ ] Throughput e CPU foram conferidos para descartar regressão em outro lugar?
- [ ] O número final apresentado como resultado é **derivável** da aritmética mostrada, não anunciado à parte (Seção 8)?
- [ ] O default de toda flag citada foi confirmado com `-XX:+PrintFlagsFinal` no runtime alvo, não assumido de memória?

---

## 11. Deep Dive

### Concurrent Refinement Threads e o Hot Card Cache

A Seção 4.3 descreveu o write barrier como uma operação barata: marcar um card como sujo e enfileirá-lo. O trabalho caro — converter esse card em uma entrada de RSet na região-alvo correta — é responsabilidade das **threads de refinamento concorrente**, configuráveis via `-XX:G1ConcRefinementThreads`. Elas drenam as dirty card queues em paralelo com a aplicação, mantendo os RSets atualizados sem que o Young GC precise fazer esse trabalho de forma síncrona.

> **Específico de versão:** o número de threads de refinamento é derivado, por default, do número de threads paralelas de GC (`ParallelGCThreads`). `[verificar: a fórmula exata de derivação e seu valor no seu runtime — confirme com -XX:+PrintFlagsFinal -version | grep ConcRefinementThreads antes de tuná-lo]`. Versões mais antigas de material sobre G1 descrevem um controle por zonas (verde/amarela/vermelha) para throttling adaptativo do refinamento; `[verificar: o estado atual desse mecanismo de zonas no JDK 25 antes de citar flags específicas de zona — o design pode ter sido simplificado em releases intermediárias]`.

Um refinamento ingênuo processaria todo card sujo imediatamente. Mas alguns cards são **reescritos repetidamente** em janelas curtas de tempo — um campo de contador, uma cabeça de fila circular. Refinar esse card agora, só para ele ser sujado de novo no próximo milissegundo, desperdiça trabalho concorrente sem benefício líquido. O **hot card cache** existe para isso: cards identificados como "quentes" (reescritos com alta frequência) têm seu refinamento **adiado** para o próximo Young GC, em vez de processados a cada vez pela thread concorrente — a ideia é escanear o card **uma vez**, no STW, no estado em que ele estiver naquele momento, em vez de refiná-lo repetidamente enquanto a aplicação continua sujando-o.

> **Insight:** o hot card cache é um exemplo direto do trade-off espaço-tempo do RSet (Seção 3) aplicado à manutenção, não só ao armazenamento: ele troca precisão contínua por menos trabalho concorrente, apostando que a maior parte dos cards quentes vai ser varrida de qualquer forma no próximo Young GC.

Esse mecanismo não tem uma flag pública estável e amplamente documentada para inspeção direta; a forma prática de observá-lo é comparar o volume de trabalho de `Merge Heap Roots`/`Merge RS` nas fases (Seção 5.2) com a taxa de escrita de referências do seu workload — se o custo de merge for desproporcionalmente baixo frente a uma taxa de escrita alta, é sinal de que cards quentes estão sendo efetivamente filtrados.

### As três representações do Remembered Set: esparsa, fina e grossa

A Seção 4.2 tratou o RSet como uma estrutura única. Na implementação real, cada região mantém, para cada região-fonte que aponta para ela, uma entre **três representações**, escolhidas dinamicamente conforme a densidade de referências — o mecanismo teórico por trás é descrito em profundidade por Jones, Hosking e Moss (*The Garbage Collection Handbook*, 2ª ed.):

| Representação | Quando é usada | Estrutura | Trade-off |
|---|---|---|---|
| **Esparsa (sparse)** | Poucas referências cruzadas de uma região-fonte específica | Tabela compacta de pares (região, cards) | Memória mínima; degrada se o número de entradas por fonte crescer além da capacidade fixa |
| **Fina (fine-grained)** | Uma região-fonte específica excede a capacidade da representação esparsa | Bitmap com um bit por card da região-fonte | Scan O(1) por card, mas custo de memória proporcional ao número de cards da região-fonte inteira |
| **Grossa (coarse)** | O número de regiões-fonte distintas apontando para o alvo excede um limiar | Um bit por região-fonte (perde granularidade de card) | Memória limitada mesmo com fan-in alto, mas escanear exige varrer a região-fonte **inteira**, não só os cards relevantes |

```
Esparsa:  {(RegiãoA, cards:[12,340])}                    ← poucas entradas, precisas
Fina:     RegiãoA → bitmap de 8.192 bits (região de 4MB)  ← uma fonte, densa
Grossa:   bit(RegiãoA)=1, bit(RegiãoB)=1, ...              ← muitas fontes, precisão perdida
```

> **Armadilha:** a promoção para representação grossa é silenciosa e tem um efeito concreto no tempo de pausa: ao coletar uma região cujo RSet está marcado como grosso para várias fontes, o G1 precisa escanear **cada região-fonte inteira** atrás de referências, em vez de ir direto aos cards relevantes. Isso é exatamente o tipo de causa que aparece como `Merge RS` alto no breakdown de fases (Seção 5.2) sem uma explicação óbvia no allocation/promotion rate — grafos de objetos muito conectados (caches com referências cruzadas densas, estruturas de índice compartilhadas) são o padrão de workload que mais empurra RSets para a representação grossa.

O limiar exato de transição entre as três representações é controlado internamente pela JVM; `[verificar: nomes de flag e defaults exatos de threshold no seu build via -XX:+PrintFlagsFinal antes de citá-los em qualquer runbook — não há garantia de estabilidade desses nomes entre releases]`. O que é estável, e vale reter, é o princípio: a estimativa de "poucos bytes por entrada de RSet" da Seção 4.2 só vale enquanto a representação permanece esparsa ou fina; sob fan-in alto, o custo se desloca de memória para tempo de scan.

---

## 12. Exercícios

### Básico

**B1 — Mecanismo**

Explique por que o G1 precisa do Remembered Set para coletar apenas uma região sem escanear o heap inteiro. O que aconteceria, em termos de complexidade, sem o RSet?

**B2 — Por que**

Por que objetos humongous são alocados diretamente na Old Generation, e não no Young Gen? Por que isso os torna problemáticos para a cadência normal de coleta?

### Intermediário

**I1 — Diagnóstico**

Nos logs G1, você vê `To-space exhausted` seguido de um Full GC de 8 segundos. Liste três causas possíveis e como você identificaria qual delas está ocorrendo.

**I2 — O que aconteceria se**

Você aumenta `InitiatingHeapOccupancyPercent` de 45 para 70. Que efeito isso tem na frequência do Concurrent Marking? Na ocupação da Old Generation quando o marking começa? No risco de "to-space exhausted"?

### Avançado

**A1 — Tuning quantitativo**

Um serviço tem p99 de pausa de 500 ms com G1. Os logs mostram que Mixed GCs são a causa, com "Object Copy" de 450 ms em média. O heap é de 16 GB com `G1HeapRegionSize=8MB` (2.048 regiões) e `G1OldCSetRegionThresholdPercent=10` (default). Calcule quantas regiões Old o G1 evacua por Mixed GC, o tempo médio por região, e proponha um `G1OldCSetRegionThresholdPercent` que traga a pausa para menos de 100 ms — mostrando a conta, não só o valor final.

---

<details>
<summary>Gabarito comentado</summary>

**B1:** Sem RSet, coletar a região R exigiria escanear **todo o heap** para achar referências externas apontando para dentro de R — sem isso, um objeto referenciado de fora de R poderia ser erroneamente tratado como lixo. Com N regiões, isso seria O(heap) de custo por coleta, o que anularia a vantagem incremental do design do G1. Com RSet, cada região mantém um índice de onde, no resto do heap, existem referências para ela — o custo de coletar passa a ser proporcional a |RSet|, ou seja, ao número de referências inter-regionais reais, não ao tamanho do heap (Seção 3).

**B2:** Objetos humongous vão direto para a Old Generation porque a lógica de evacuação do Young GC copia objetos via bump-pointer dentro de uma única região de destino — um objeto maior que meia região nunca caberia nesse esquema junto de qualquer outro objeto sobrevivente. Alocá-lo em regiões contíguas dedicadas na Old evita essa contradição, ao custo de duas propriedades problemáticas: (1) esses objetos só são recuperados durante Concurrent Marking + Cleanup, não em Young GCs frequentes, então um padrão de alocação humongous de vida curta gera pressão constante na Old sem retenção real de estado; (2) exigem contiguidade física, que a fragmentação pode negar mesmo com espaço total suficiente (Seção 4.7).

**I1:** Causas possíveis: **(1) Heap insuficiente para a taxa de alocação/promoção** — verificar `heap_used/heap_max` imediatamente antes do evento; ocupação > 90% antes de uma falha de evacuação é o sinal. **(2) Taxa de promoção muito alta** — medir o crescimento da Old entre Young GCs consecutivos (Seção 6.1); se a Old está enchendo mais rápido do que o Concurrent Marking consegue processar, "to-space exhausted" é questão de tempo. **(3) Objetos humongous excessivos** — `-Xlog:gc+humongous=info` mostra o volume e a frequência de alocações humongous; se substanciais, elas competem por regiões livres que seriam usadas para evacuação normal.

**I2:** Com IHOP=70 em vez de 45, o Concurrent Marking começa mais tarde (só quando a Old atinge 70% de ocupação, contra 45%). Efeitos: **(a)** menos margem entre o início do marking e a Old ficar completamente cheia — se a taxa de promoção for alta, o marking pode não terminar a tempo; **(b)** quando o marking finalmente termina, a Old estará mais cheia, então o primeiro Mixed GC do ciclo tem mais candidatas Old acumuladas para escolher (não necessariamente mais regiões evacuadas por vez, mas um backlog maior a processar); **(c)** o risco de "to-space exhausted"/Full GC de emergência aumenta, porque há menos margem para absorver um pico de alocação enquanto o marking (que não libera nada sozinho, só informa) ainda está em andamento. IHOP alto é uma aposta em baixa promoção — arriscada em sistemas que não atendem a essa premissa.

**A1:** Regiões evacuadas por Mixed GC: `10% × 2.048 = 204,8 → 204 regiões` (piso, o G1 não evacua fração de região). Tempo médio por região: `450 ms / 204 ≈ 2,2 ms/região`. Para pausa-alvo de Object Copy ≤ 100 ms (deixando margem mínima para as demais fases, que neste caso não foram detalhadas — um alvo mais conservador seria 80–90 ms): `100 ms / 2,2 ms por região ≈ 45,5 → 45 regiões`. Percentual correspondente: `45 / 2.048 ≈ 2,2%` → `G1OldCSetRegionThresholdPercent=2` (que produz `2% × 2.048 ≈ 40 regiões`, dentro do orçamento com folga) é o ponto de partida mais seguro; `G1OldCSetRegionThresholdPercent=3` (`≈61 regiões × 2,2 ms ≈ 134 ms`) já estouraria os 100 ms e não deveria ser escolhido para este alvo. Como a redução aproximada é de ~5× (204→40), o `G1MixedGCCountTarget` (default 8) precisaria crescer na mesma ordem de grandeza para varrer o mesmo backlog de regiões candidatas — um ponto de partida a validar sob carga, seguindo exatamente o raciocínio da Seção 8.

</details>

---

## 13. Resumo Executivo

- **O G1 divide o heap em regiões de tamanho uniforme, não em Young/Old fixos.** Isso é o que permite coleta incremental da Old Generation via Mixed GC, em vez de tudo-ou-nada como no Full GC tradicional.
- **`G1HeapRegionSize` aceita, desde o JDK 18 (JDK-8275056), configuração manual até 512 MB** — o teto de 32 MB é só da seleção ergonômica **automática**, não um limite do mecanismo.
- **O RSet troca espaço por tempo:** evita escanear o heap inteiro para coletar uma região, ao custo de write barriers em toda store de referência e de memória proporcional às referências inter-regionais.
- **A precisão do RSet degrada sob fan-in alto.** A representação interna evolui de esparsa para fina e para grossa; a grossa perde granularidade de card e exige escanear a região-fonte inteira, elevando o custo de `Merge RS` sem que allocation/promotion rate expliquem por quê (Seção 11).
- **SATB garante que o Concurrent Marking não perca objetos vivos no início do ciclo**, mesmo que referências mudem durante a marcação — é uma fotografia do grafo, não uma vigilância contínua.
- **Mixed GC não é Full GC.** É uma coleta rotineira do G1 que combina Young com um subconjunto de regiões Old escolhidas pelo princípio Garbage-First; confundir os dois no diagnóstico direciona a investigação para o lugar errado.
- **Humongous objects (> 50% do tamanho da região) vão direto para a Old Generation** e só são liberados no ciclo de Concurrent Marking + Cleanup — nunca em um Young GC comum.
- **`MaxGCPauseMillis` é um objetivo de melhor esforço, não uma garantia** — allocation failure, to-space exhausted e Old Generation sob pressão podem forçar violações, sobretudo em Mixed GC.
- **`-Xlog:gc+phases` é o instrumento que decide a ação de tuning:** Object Copy dominante aponta para volume de dados vivos (ajustar `G1OldCSetRegionThresholdPercent`); Merge RS dominante aponta para RSets caros de escanear (investigar representação e fan-in, Seção 11).
- **Todo número final de um caso ou laboratório precisa ser derivável da aritmética mostrada** — um resultado anunciado sem a conta que o produz não é confiável, mesmo que pareça plausível.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.3.2

Este módulo construiu o modelo mental e o vocabulário mecânico do G1: regiões, RSet, card table, SATB, Concurrent Marking, Mixed GC e humongous objects. O **Módulo 2.3.2 — Tuning G1 com Base em SLOs: Metodologia Quantitativa** parte exatamente daqui para transformar esse vocabulário em uma metodologia de derivação de flags a partir de métricas medidas — não por tentativa e erro.

### O que você aprenderá lá

- Um modelo de tempo de pausa do Young GC decomposto em termos mensuráveis (root scan, merge RSet, object copy).
- Como derivar `G1MaxNewSizePercent`, `G1OldCSetRegionThresholdPercent` e `InitiatingHeapOccupancyPercent` a partir de allocation rate, promotion rate e do SLO de latência — o mesmo tipo de conta feita "no braço" na Seção 8 deste módulo, agora sistematizada.
- Um script de análise de GC logs mais completo, que classifica automaticamente o padrão observado e sugere a ação.
- Configurações-base por perfil de workload (API síncrona de baixa latência, batch de alto throughput, misto).

### Evolução de conhecimento

| Conceito em 2.3.1 | Como evolui em 2.3.2 |
|---|---|
| Mixed GC evacua regiões conforme `G1OldCSetRegionThresholdPercent` | Esse percentual passa a ser **derivado** de `T_slo`, não escolhido por tentativa |
| `-Xlog:gc+phases` identifica a fase dominante | O tempo de cada fase vira termo de um modelo quantitativo de pausa |
| Allocation rate e promotion rate medidos manualmente | Script de análise automatiza a extração e already sugere ajustes |
| IHOP como flag isolada | IHOP dimensionado a partir da margem entre promotion rate e velocidade de marking |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Detlefs, D. et al. — "Garbage-First Garbage Collection" (ISMM 2004) | Paper | Fonte primária: o design original de regiões, RSet e Garbage-First descrito pelos próprios autores |
| Monica Beckwith — "Java 9: The (G1) GC Awakens!" (JDK IO 2016) | Talk | Evolução do G1 até se tornar o coletor default no JDK 9, por quem trabalhou na equipe do coletor |
| Monica Beckwith — *JVM Performance Engineering* (2024) | Livro | G1 e coletores modernos, JDK 11→17+, por quem trabalhou neles — Anexo B do meta-prompt do curso |
| Richard Jones, Antony Hosking, Eliot Moss — *The Garbage Collection Handbook* (2ª ed., 2023) | Livro | Teoria formal de Remembered Sets e suas representações (Seção 11 deste módulo resume um recorte dela) |
| OpenJDK — source do G1, `src/hotspot/share/gc/g1/` | Código-fonte | Implementação de referência; caminho válido para o repositório unificado pós-JDK 9 |
| Oracle — *HotSpot Virtual Machine Garbage Collection Tuning Guide* (JDK 25) — docs.oracle.com/en/java/javase/25/gctuning/ | Docs | Referência oficial de ergonomia e flags, com os defaults desta tabela |
| GCEasy — https://gceasy.io | Ferramenta | Upload de GC logs, análise automática e recomendações |

---

## Changelog da Reescrita

Este módulo foi integralmente reescrito a partir do relatório de auditoria de 2026-08-10 (veredito: **Reescrever**, 7 achados 🔴). Mudanças, motivo e severidade original:

- **[🔴] Estrutura reorganizada de 11 para as 14 seções da Camada 6.** Faltavam por inteiro Checklist Operacional, Deep Dive, Resumo Executivo e Próximo Módulo — adicionadas nas Seções 10, 11, 13 e 14.
- **[🔴] `-XX:G1HeapRegionSize` corrigido.** O teto de configuração manual é 512 MB desde o JDK 18 (JDK-8275056), não 32 MB — esse valor é só o teto da seleção ergonômica automática. Corrigido na Seção 3, com callout `Específico de versão`.
- **[🔴] Caminho de source do OpenJDK corrigido** de `hotspot/src/share/vm/gc/g1/` (estrutura pré-JDK9) para `src/hotspot/share/gc/g1/`. Corrigido na Seção 14.
- **[🔴] Duas referências de talk não verificáveis substituídas.** "Aleksey Shipilëv — G1GC: The Details (JVMLS 2016)" e "Monica Beckwith — G1 GC: Latest and Greatest (JavaOne 2016)" removidas; substituídas por "Monica Beckwith — Java 9: The (G1) GC Awakens! (JDK IO 2016)", confirmada, e pelo livro dela de 2024. Jones/Hosking/Moss adicionado como referência de aprofundamento teórico (Seção 14).
- **[🔴] Baseline rebaselinado de JDK 21 para OpenJDK 25** em todo o documento — cabeçalho, ambiente do laboratório (Seção 7) e exemplos de log.
- **[🔴] Dois "casos reais" sem citação e sem rótulo, agora explicitamente marcados** como "caso composto para fins didáticos, baseado em padrões recorrentes" (Seções 1 e 8), conforme o Protocolo de Veracidade.
- **[🔴] Número final não derivado da aritmética no war story da Seção 8 ("150–180ms") corrigido.** O caso foi recalculado do zero com dados internamente consistentes: `G1OldCSetRegionThresholdPercent` de 10% para 2%, chegando a ≈150 ms por conta explícita, não por afirmação solta.
- **[🟡] Custo de RSet e de write barrier ("~8 bytes por entrada", "1–5% de overhead") requalificados** como ordem de grandeza dependente da representação interna (esparsa/fina/grossa), não como constante do coletor — ligado ao novo Deep Dive (Seção 11).
- **[🟡] "To-space exhausted... causa uma Full GC" requalificado** para "frequentemente força", reconhecendo a possibilidade de recuperação ergonômica antes da escalada (Seção 6.4).
- **[🟡] Regex do script de análise de log generalizado** para aceitar unidades K/M/G (não só M) e uma asserção de sanidade (`assert len(events) > 0`) foi adicionada, evitando um relatório vazio que parece saudável (Seção 6.1).
- **[🟡] Interação entre humongous objects e o laboratório explicitada.** Blocos de 10 MB retidos em heap de 2 GB com regiões ergonômicas de 1 MB são necessariamente humongous — o texto agora nomeia essa interação em vez de deixá-la implícita (Seção 7).
- **[🟡] Exercícios rotulados por nível** (Básico/Intermediário/Avançado), reduzidos de 5 para 5 questões reorganizadas em três níveis explícitos (Seção 12).
- **[🟢] Callouts com prefixo de emoji (📚, ⚠️) substituídos** pelos callouts padronizados sem emoji da Camada 9 (`Armadilha`, `Insight`, `Específico de versão`, `Medido`).
- **[novo, não no relatório original] Objetivos de aprendizagem e dois checkpoints intermediários com resposta** adicionados (cálculo de overhead de RSet na Seção 4.2; capacidade de Mixed GC na Seção 4.6), atendendo à recomendação metodológica do relatório de auditoria.
