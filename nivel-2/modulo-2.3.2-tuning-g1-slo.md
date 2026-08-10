# Módulo 2.3.2 — Tuning G1 com Base em SLOs: Metodologia Quantitativa

> **Pré-requisitos:** módulos 2.3.1 (G1GC Internals), 1.1.2 (Estatística para Performance), 1.3.2 (Lendo GC Logs), 2.1.1 (Universal Scalability Law)
> **Tempo estimado:** 5 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Toda flag, default e comando deste módulo se refere ao JDK 25 salvo indicação explícita.
> **Extensão:** `longo` — o lab da Seção 7 e os gabaritos da Seção 12 colocam o módulo acima da faixa `médio`. Leia em duas sessões: seções 1–7 e depois 8–14.

## Objetivos de aprendizagem

Ao final deste módulo, você deve ser capaz de:

- Derivar matematicamente o tamanho máximo do Young Gen, o intervalo entre Young GCs e o IHOP a partir de um SLO de pausa e de taxas medidas de alocação e promoção.
- Escrever (ou depurar) um parser de logs G1 que produza percentis corretos e não confunda Mixed GC com Young GC.
- Explicar por que o modelo de custo por região da Seção 3 é uma simplificação, e o que o G1 realmente faz internamente para prever pausas e escolher regiões (Seção 4 e 11).
- Configurar G1 para três perfis de carga distintos (latência apertada, throughput, misto), justificando cada flag pelo trade-off que ela implica — nunca por "é a recomendação padrão".
- Diagnosticar uma violação de SLO por Mixed GC usando a tabela de decisão da Seção 6 e recalcular os parâmetros correspondentes.
- Instrumentar uma aplicação com métricas JVM/GC corretas via JFR, `jstat` e Micrometer/Actuator.

---

## 1. Contexto e Motivação

A maioria das equipes tuna o G1GC por tentativa e erro: mudar uma flag, rodar em staging, verificar se melhorou, repetir. Esse processo é lento, inconsistente, e frequentemente produz configurações que funcionam para a carga de staging mas falham em produção, porque staging raramente reproduz a taxa de alocação, a taxa de promoção e a distribuição de tamanho de objeto da carga real.

A causa raiz é tuning sem modelo. Sem entender *por que* o G1 se comporta de determinada forma sob uma carga específica, é impossível predizer o efeito de uma mudança de configuração — só é possível observá-lo, depois do fato, em produção.

Este módulo apresenta uma **metodologia quantitativa** de tuning: derivar parâmetros do G1 a partir de características medidas da aplicação (taxa de alocação, taxa de promoção, latência de serviço) e do SLO desejado, usando o modelo de custo de pausa da Seção 3 como ponto de partida — não como verdade absoluta (a Seção 4 mostra onde e por que ele se afasta do que o G1 faz de verdade).

O resultado é uma configuração que pode ser justificada por um cálculo e por uma medição, não por "parecia melhor no dashboard".

### Impacto em produção

| Sintoma | Causa raiz comum | Custo típico |
|---|---|---|
| p99 violando SLO em horário de pico | Young Gen dimensionado para a média, não para o pico de alocação | SLA quebrado, alertas, escalonamento manual |
| Mixed GC esporádico com pausa 3–5× maior que o Young GC | `G1OldCSetRegionThresholdPercent` no default, sem relação com o SLO | Cauda de latência inexplicada até alguém correlacionar logs |
| Full GC ocasional em produção | IHOP alto demais para a taxa de promoção real | Pausa de segundos, timeout em cascata |
| Configuração "copiada" de outro serviço não funciona | Taxa de alocação e perfil de objeto são diferentes; a config foi ajustada para OUTRA carga | Regressão silenciosa, atribuída erroneamente a "bug" |

### Sintomas de que o tuning atual não tem modelo por trás

- Ninguém no time consegue explicar por que `MaxGCPauseMillis` está no valor atual além de "testamos e funcionou".
- A configuração de produção tem flags que ninguém consegue justificar (herdadas de um "cheat sheet" genérico).
- Mudanças de carga (Black Friday, campanha de marketing) exigem re-tuning reativo, sob pressão, em vez de já terem headroom calculado.
- O time não sabe dizer, sem rodar o sistema, qual seria o efeito de dobrar `MaxGCPauseMillis`.

> **Fonte primária:** Oracle, *HotSpot Virtual Machine Garbage Collection Tuning Guide* — [docs.oracle.com/en/java/javase/25/gctuning/](https://docs.oracle.com/en/java/javase/25/gctuning/). É a referência canônica de defaults e semântica de flag para o baseline deste curso; toda flag citada neste módulo foi conferida contra ela e contra `-XX:+PrintFlagsFinal`. Complementar: Monica Beckwith, *JVM Performance Engineering* (2024), para o histórico de evolução do G1 e o raciocínio por trás de cada heurística — ver Seção 14.

---

## 2. Fundamentos Conceituais

### 2.1 O triângulo de trade-offs do G1

O G1 equilibra três variáveis em tensão constante: **duração de pausa**, **throughput** e **footprint de heap**. Não existe configuração que otimize as três simultaneamente — toda flag prescrita neste módulo move o sistema num ponto desse espaço, nunca elimina o trade-off.

```mermaid
graph LR
    P["Pause Duration<br/>(MaxGCPauseMillis menor)"]
    T["Throughput<br/>(ops/s, overhead de GC menor)"]
    F["Heap Size / Footprint<br/>(memória residente)"]

    P -- "Young Gen menor →<br/>GC mais frequente" --> T
    T -- "Young Gen maior →<br/>pausas mais raras, porém maiores" --> P
    F -- "heap menor →<br/>GC mais frequente e marking mais frequente" --> P
    F -- "heap menor →<br/>menos trabalho de cópia por pausa, mas overhead sobe" --> T
    P -- "heap maior absorve picos<br/>de alocação sem apertar a pausa" --> F
```

Ler o diagrama por arestas, não por nós: cada seta é uma implicação mecânica, não uma preferência. Reduzir a pausa aperta o Young Gen, o que aumenta a frequência de GC e — se o heap não tiver folga — empurra o sistema para IHOP mais cedo, aumentando também a frequência de marking concorrente. O SLO de latência define o ponto desejado nesse espaço; a metodologia das Seções 3 e 6 calcula os parâmetros G1 que colocam o sistema nesse ponto, dado o hardware e a carga medidos.

### 2.2 O que este módulo assume que você já sabe

Este módulo não reintroduz a mecânica interna do G1 (regiões, remembered sets, SATB, concurrent marking) — isso é o Módulo 2.3.1. Aqui, essa mecânica é tratada como dada, e o foco é: dado que o G1 funciona assim, como derivo os parâmetros certos para o MEU SLO?

Duas distinções que valem fixar antes de prosseguir:

**Medir não é o mesmo que observar.** Observar é ler um número (`jstat`, um dashboard). Medir, no sentido deste módulo, é coletar esse número sob uma carga controlada e repetível, com hipótese prévia sobre o que ele deveria mostrar — a diferença entre "o p99 está em 80ms" e "o p99 deveria estar abaixo de 80ms segundo o modelo da Seção 3; está em 95ms; a diferença aponta para X".

**Pausa da aplicação não é pausa de GC.** A latência de p99 observada pelo cliente inclui GC pause, mas também safepoint overhead de outras causas (deoptimização em massa, `Thread.getStackTrace`), scheduling do SO e a própria variação do tempo de serviço. Atribuir toda a cauda ao GC sem correlacionar timestamps é o erro de camada mais comum neste tipo de investigação (Seção 6.4).

---

## 3. Base Teórica

### 3.1 Modelo simplificado de tempo de pause do G1

O tempo de pause de um Young GC pode ser decomposto, para fins de derivação de parâmetros, em quatro componentes:

```
Pause_Young ≈ T_root_scan + T_merge_remset + T_object_copy + T_other

T_root_scan     ≈ 0,5–2 ms (relativamente constante; escala com nº de threads e stacks)
T_merge_remset  ≈ proporcional ao tamanho dos Remembered Sets das regiões no CSet
T_object_copy   ≈ live_bytes_in_young / copy_bandwidth
T_other         ≈ 0,5–1 ms (bookkeeping, sincronização de threads de GC)

copy_bandwidth  ≈ 1–4 GB/s — ordem de grandeza esperada; depende de CPU, largura
                  de banda de memória e NUMA. Meça no seu hardware (Seção 5).
```

> **Insight:** este modelo trata `T_root_scan` e `T_other` como constantes e concentra toda a variabilidade em `T_object_copy`. Essa é uma simplificação deliberada — suficiente para derivar um PONTO DE PARTIDA, mas não é como o G1 realmente prevê pausas. A Seção 4 mostra o modelo real (regressão sobre histórico, não uma fórmula fechada) e por que a previsão do G1 costuma ser mais precisa do que este modelo simplificado, exatamente porque ele se recalibra a cada GC.

### 3.2 Derivando o tamanho máximo do Young Gen

**Dado:** SLO de p99 de pausa ≤ `T_slo` ms, taxa de alocação `A` MB/s, overhead fixo `T_fixo` ms (root scan + other), copy bandwidth `C` MB/s.

```
max_young_size_mb = (T_slo − T_fixo) / 1000 × C

Exemplo: T_slo = 30 ms, T_fixo = 5 ms, C = 3.000 MB/s (3 GB/s)
max_young_size_mb = (30 − 5) / 1000 × 3.000 = 0,025 × 3.000 = 75 MB

Em regiões (region_size = 4 MB): max_young_regions = 75 / 4 ≈ 18 regiões
→ G1MaxNewSizePercent = max_young_regions / total_regions × 100
```

**Intervalo entre Young GCs (throughput):**

```
gc_interval_s = max_young_size_mb / A

Exemplo: 75 MB / 400 MB/s = 0,1875 s = 187,5 ms entre Young GCs

GC overhead (%) = pause_ms / (gc_interval_ms + pause_ms) × 100
                = 30 / (187,5 + 30) × 100 ≈ 13,8%
```

> **Checkpoint:** se você dobrar `copy_bandwidth` (hardware com mais banda de memória) mantendo `T_slo` e `T_fixo` fixos, `max_young_size_mb` dobra. Isso significa que o overhead de GC também cai pela metade?
>
> <details><summary>Resposta</summary>
>
> Não necessariamente na mesma proporção. `gc_interval` também dobra (mais Young Gen para a mesma taxa de alocação), então o overhead percentual — que depende da RAZÃO entre pausa e intervalo — melhora, mas não de forma linear com o bandwidth, porque `T_fixo` não muda. Quanto maior a fração de `T_slo` ocupada por `T_fixo`, menor o ganho relativo de dobrar o bandwidth. É a mesma razão pela qual, na Q4 da Seção 12, reduzir `MaxGCPauseMillis` de 200 para 20 ms aumenta a frequência de GC em ~11× mas o overhead percentual sobe só ~2 pontos — o termo fixo domina em pausas pequenas.
> </details>

### 3.3 Quando disparar o Concurrent Marking (IHOP)

O marking concorrente precisa terminar antes de a Old Gen encher, ou o G1 é forçado a um Full GC.

```
Tempo de marking ≈ live_data_in_old / marking_bandwidth
marking_bandwidth ≈ 1 GB/s (ordem de grandeza; meça no seu ambiente)

Margem necessária = promo_rate × marking_time
Exemplo: 80 MB/s × 10 s = 800 MB de crescimento de Old DURANTE o marking

IHOP_teórico_máximo = 1 − (margem + headroom_de_segurança) / heap_size_mb

O headroom de segurança cobre variância de promo_rate que a média não captura
(picos, não só o valor esperado) e o próprio custo dos Mixed GCs que virão
depois do marking.
```

> **Armadilha:** `IHOP_teórico_máximo` é um TETO, não uma recomendação. Ele assume que `promo_rate` e `marking_time` observados vão se repetir exatamente — na prática, ambos variam com a carga. Usar o teto calculado como valor de produção elimina toda a margem de segurança contra um pico de promoção não amostrado. A Seção 6.3 e o gabarito da Q5 (Seção 12) desenvolvem esse trade-off com números.

### 3.4 Custo de um Mixed GC — modelo simplificado

```
Mixed GC pause ≈ regions_no_CSet × copy_time_per_region

regions_no_CSet ≤ G1OldCSetRegionThresholdPercent% × total_regions
copy_time_per_region ≈ region_size_mb / copy_bandwidth_mb_s
```

Este modelo assume que toda região Old custa o mesmo por byte copiado — **assunção falsa**, como a Seção 4.2 mostra, mas útil como primeira aproximação para dimensionar `G1OldCSetRegionThresholdPercent` a partir de um SLO de Mixed GC.

### 3.5 Tabela de decisão por padrão observado

| Padrão observado | Diagnóstico | Ação | Trade-off da ação |
|---|---|---|---|
| Young GC p99 > SLO, Mixed GC OK | Young Gen grande demais para o SLO | Reduzir `MaxGCPauseMillis` | Mais Young GCs por minuto; overhead percentual sobe (Seção 3.2) |
| Mixed GC p99 > SLO, Young OK | Regiões Old demais por Mixed GC | Reduzir `G1OldCSetRegionThresholdPercent` | Cada Mixed GC limpa menos; são necessários mais ciclos para a mesma quantidade de garbage (`G1MixedGCCountTarget` sobe) |
| Frequência de Mixed GC alta | Old enchendo rápido (promo_rate alto) | Aumentar heap ou investigar promoção prematura | Heap maior custa memória residente; investigar promoção custa tempo de engenharia |
| Full GC ocasional | Marking não terminou antes de Old encher | Reduzir IHOP, aumentar heap | IHOP menor = marking concorrente mais frequente = mais CPU consumida em background |
| GC overhead > 10% em regime normal | Alocação alta relativa ao heap disponível | Reduzir taxa de alocação (profiling de alocação, Módulo 2.3.4) ou aumentar heap | Profiling e refatoração custam tempo; heap maior custa memória |
| Marking concorrente demorado | Muito dado vivo na Old | Aumentar heap, reduzir IHOP | Mesmos trade-offs acima |

---

## 4. Funcionamento na JVM

### 4.1 Como o G1 realmente prevê o tempo de pause

O modelo da Seção 3 é uma fórmula fechada com constantes fixas. O G1 real não funciona assim: ele mantém, para cada componente de custo (root scan, merge de remembered sets, cópia de objeto, etc.), uma sequência histórica truncada (`TruncatedSeq`, nas fontes do HotSpot) das últimas N medições reais, e prediz o próximo valor combinando média móvel e desvio padrão dessa sequência — não uma constante assumida a priori.

Isso tem duas consequências práticas que o modelo simplificado não captura:

1. **O G1 se recalibra a cada GC.** Se o hardware, a carga ou o padrão de objetos mudam, a previsão se ajusta em poucas coletas — o modelo da Seção 3 não se ajusta sozinho a nada; ele precisa ser recalculado manualmente quando a carga muda.
2. **A previsão inclui uma margem de confiança**, não apenas a média — o G1 tende a ser conservador quando a variância histórica é alta, reduzindo o Young Gen mais do que a média sozinha sugeriria. É por isso que, na prática, o Young Gen calculado pela Seção 3.2 costuma ser um limite superior otimista: o G1 real, sob a mesma carga, tende a operar com um Young Gen ligeiramente menor para manter margem de segurança.

### 4.2 Como o G1 escolhe regiões no Mixed GC

O modelo da Seção 3.4 assume custo uniforme por região Old. O G1 real não escolhe regiões arbitrariamente nem por ordem de idade: ele ordena as regiões candidatas por **eficiência** — bytes de garbage recuperável dividido pelo custo previsto de coletar aquela região — e prioriza as mais densas em garbage primeiro. Esse mecanismo (implementado em torno do que as fontes do HotSpot chamam de conjunto de candidatos do collection set) é o motivo de o Mixed GC ser eficaz: regiões quase totalmente mortas custam a mesma cópia de RSet que regiões meio vivas, mas liberam muito mais memória por milissegundo de pausa.

Duas implicações diretas para o tuning:

- `G1OldCSetRegionThresholdPercent` não define QUAIS regiões entram no CSet — define um TETO no número de regiões Old adicionadas por Mixed GC, para limitar o pior caso de pausa. As regiões escolhidas dentro desse teto são as mais densas em garbage disponíveis no momento.
- `G1HeapWastePercent` existe porque, à medida que o ciclo de Mixed GC avança, as regiões remanescentes ficam progressivamente menos densas em garbage. Em algum ponto, o custo de coletar a próxima região passa a não valer o ganho — `G1HeapWastePercent` é o limiar (percentual do heap em garbage total) abaixo do qual o G1 aceita parar de coletar e esperar o próximo ciclo de marking, mesmo com regiões Old ainda parcialmente ocupadas por garbage.

> **Insight:** isso explica por que aumentar `G1MixedGCCountTarget` além de um certo ponto tem retorno decrescente — os ciclos adicionais estariam coletando regiões cada vez menos densas, até esbarrar em `G1HeapWastePercent` e parar sozinhos. Um `G1MixedGCCountTarget` muito alto não necessariamente executa; ele só define o teto de tentativas.

### 4.3 Sizing de regiões — o cálculo que sustenta todo o resto do módulo

Todo cálculo de "regiões" nas Seções 3, 6 e 12 depende do tamanho de região do heap, que o G1 calcula automaticamente (a menos que `-XX:G1HeapRegionSize` seja explicitado):

```
region_size = heap_size / 2048, arredondado para a potência de 2 mais
              próxima dentro do intervalo [1 MB, 32 MB]

Exemplos:
  heap = 4 GB (4.096 MB)  → 4.096 / 2.048 = 2 MB   → region_size = 2 MB
  heap = 8 GB (8.192 MB)  → 8.192 / 2.048 = 4 MB   → region_size = 4 MB
  heap = 16 GB (16.384 MB)→ 16.384 / 2.048 = 8 MB  → region_size = 8 MB
```

> **Armadilha:** o cálculo usa **GB binário** (1 GB = 1.024 MB), porque `-Xmx8g` aloca 8×1.024 = 8.192 MiB, não 8.000 MB. Misturar as duas convenções no meio de uma derivação — usar 8.000 MB numa conta e 8.192 MB (via `total_regions = heap/region_size`) em outra — produz números que não fecham entre si. Este módulo usa GB binário em toda derivação; confira o seu com o comando da Seção 5.1.

### Checkpoint

> **Checkpoint:** por que a seleção de regiões por eficiência (Seção 4.2) faz o modelo simplificado da Seção 3.4 ser, tipicamente, PESSIMISTA (superestimar a pausa real) em vez de otimista?
>
> <details><summary>Resposta</summary>
>
> Porque o modelo assume `copy_time_per_region` constante, mas a cópia de uma região com 90% de garbage move muito menos byte vivo do que uma com 40% de garbage, para o mesmo custo fixo de varredura de RSet. Como o G1 real prioriza as regiões mais densas em garbage, o conjunto de regiões efetivamente escolhido tende a ter, em média, menos bytes vivos por região do que a média do heap todo — logo a pausa real tende a ficar abaixo da estimativa do modelo uniforme, não acima. Isso não invalida usar o modelo simplificado para um PONTO DE PARTIDA conservador; só explica por que a validação (Seção 6) frequentemente mostra a pausa real melhor do que a prevista.
> </details>

---

## 5. Ferramentas e Instrumentação

### 5.1 Confirmando defaults e region size no seu ambiente

Antes de aplicar qualquer flag deste módulo, confira os defaults reais — nunca assuma a partir de um texto (incluindo este):

```bash
java -XX:+PrintFlagsFinal -version | grep -E \
  "MaxGCPauseMillis|G1NewSizePercent|G1MaxNewSizePercent|InitiatingHeapOccupancyPercent|G1MixedGCCountTarget|G1OldCSetRegionThresholdPercent|G1HeapWastePercent|MaxTenuringThreshold|G1UseAdaptiveIHOP|G1HeapRegionSize"

# Region size efetiva escolhida para o seu -Xmx (0 = calculado automaticamente):
java -Xmx4g -XX:+PrintFlagsFinal -version | grep G1HeapRegionSize
```

### 5.2 Tabela de referência — flags, defaults e trade-offs

Toda flag prescrita neste módulo aparece aqui com o trade-off que ela implica. As Seções 6 e 7 remetem a esta tabela em vez de repeti-la.

| Flag | Default (JDK 25) | O que controla | Trade-off |
|---|---|---|---|
| `-XX:+UseG1GC` | Coletor default desde o JDK 9 (JEP 248) | Seleciona o G1 | Redundante no baseline; documenta a intenção explicitamente |
| `-XX:MaxGCPauseMillis` | 200 | Meta (não garantia) de pausa; usada pelo `G1Policy` para dimensionar o Young Gen | Menor → Young Gen menor → GCs mais frequentes, overhead percentual tende a subir; maior → pausas mais raras, porém potencialmente maiores quando ocorrem |
| `-XX:G1NewSizePercent` | 5 | Piso do Young Gen (% do heap) | Piso baixo permite ao G1 encolher agressivamente sob picos de promoção (mais Young GCs); piso alto tira flexibilidade do G1 para reagir ao SLO |
| `-XX:G1MaxNewSizePercent` | 60 | Teto do Young Gen | Teto baixo protege o orçamento de pausa e a Old Gen; teto alto favorece throughput às custas de pausas de pico maiores |
| `-XX:InitiatingHeapOccupancyPercent` | 45 | Ocupação do heap (whole heap) que dispara marking concorrente | Menor → marking mais cedo, mais CPU concorrente, menos risco de Full GC; maior → menos overhead concorrente, mais risco de a Old encher antes do marking terminar |
| `-XX:G1MixedGCCountTarget` | 8 | Nº de Mixed GCs para espalhar a limpeza da Old após um ciclo de marking | Baixo concentra a limpeza (pausas maiores, ciclo termina rápido); alto espalha em pausas menores, mas o heap fica mais tempo com garbage acumulado |
| `-XX:G1OldCSetRegionThresholdPercent` | 10 | Teto de % do heap em regiões Old por Mixed GC | Baixo limita a duração de cada Mixed GC, exige mais ciclos; alto limpa mais rápido, arrisca estourar o orçamento de pausa |
| `-XX:G1HeapWastePercent` | 5 | % do heap em garbage "aceitável" abaixo do qual o G1 para o ciclo de Mixed GC | Baixo força coletar regiões com pouco garbage (mais pausas por menos ganho); alto permite parar cedo, deixando mais memória não reclamada até o próximo marking |
| `-XX:MaxTenuringThreshold` | 15 (teto de hardware: 4 bits no mark word) | Nº de Young GCs que um objeto sobrevive no Survivor antes de ser promovido | Baixo promove cedo — menos cópia repetida no Young GC, mais pressão de promoção; alto mantém objetos de vida média no Young Gen — mais cópia, menos promoção prematura |
| `-XX:+G1UseAdaptiveIHOP` | true | IHOP dinâmico baseado no histórico de marking | Adaptativo reage sem intervenção manual, mas os primeiros ciclos (antes de `G1AdaptiveIHOPNumInitialSamples` amostras) usam o IHOP estático como fallback; desabilitar dá controle total, exige recalibração manual a cada mudança de padrão de alocação |
| `-Xms` / `-Xmx` | — | Tamanho inicial/máximo do heap | Iguais eliminam resize dinâmico (menos variabilidade de pausa) ao custo de reservar toda a memória desde o boot; diferentes economizam memória em baixa carga ao custo de pausas de commit/decommit imprevisíveis (Seção 9.1) |

### 5.3 Medindo os parâmetros de entrada — uma primeira aproximação

Estes one-liners dão uma leitura rápida, mas são frágeis (dependem da ordem exata das linhas do log) — use-os para uma checagem de sanidade, não como fonte de dados para a derivação final (isso é o script da Seção 5.4):

```bash
# Alocação aproximada: regiões de Eden ocupadas antes de cada Young GC
grep "Eden regions:" gc.log | head -20
# "Eden regions: 150->0(150)" → 150 regiões × region_size = bytes alocados
# desde o Young GC anterior

# Promoção aproximada: crescimento de Old entre Young GCs consecutivos
grep "Old regions:" gc.log | head -20
```

> **Armadilha:** o formato de "Old regions:" no log unificado do G1 é `Old regions: 50->55` — **sem** um terceiro número entre parênteses, diferente de Eden e Survivor (`150->0(150)`), que têm um "alvo" e por isso mostram três números. Um regex ou parser que exija `Old regions: (\d+)->(\d+)\((\d+)\)` simplesmente não casa contra o log real: retorna vazio, e o `promo_rate` calculado a partir disso fica silenciosamente em zero — sem erro, sem exceção. É exatamente o modo de falha que o script da Seção 5.4 se protege contra.

### 5.4 Script de análise de logs G1

```python
#!/usr/bin/env python3
"""
Análise quantitativa de logs G1GC para derivar parâmetros de tuning.

Requer logs gerados com, no mínimo:
    -Xlog:gc*:file=gc.log:time,uptime,level,tags

Uso:
    python3 analyze_gc.py gc.log [region_size_mb]
"""
import math
import re
import statistics
import sys
from dataclasses import dataclass
from typing import List, Optional


@dataclass
class GCEvent:
    timestamp: float
    gc_num: int
    gc_type: str  # "Young", "Mixed", "Full"
    heap_before_mb: float
    heap_after_mb: float
    pause_ms: float
    eden_regions_before: int = 0
    eden_regions_after: int = 0
    survivor_regions_before: int = 0
    survivor_regions_after: int = 0
    old_regions_before: int = 0
    old_regions_after: int = 0


# O texto entre "Pause" e a transição de heap varia: "Young (Normal) (...)",
# "Young (Mixed) (...)", "Full (System.gc()) ...". Todo Mixed GC do G1 é
# logado como "Pause Young (Mixed) ...", NUNCA como "Pause Mixed" isolado.
# Uma regex que procure Young|Mixed|Full logo após "Pause " classifica
# 100% dos Mixed GCs como Young, silenciosamente — sem erro, sem exceção,
# só um "promo/mixed" que nunca aparece no relatório final.
PAUSE_PATTERN = re.compile(
    r'\[(\d+\.\d+)s\].*?GC\((\d+)\)\s+Pause\s+(?P<label>.*?)'
    r'(?P<before>\d+)M->(?P<after>\d+)M\(\d+M\)\s+(?P<pause>\d+\.\d+)ms'
)
EDEN_PATTERN = re.compile(r'Eden regions: (\d+)->(\d+)\((\d+)\)')
SURV_PATTERN = re.compile(r'Survivor regions: (\d+)->(\d+)\((\d+)\)')
# "Old regions:" não tem o terceiro campo entre parênteses que Eden/Survivor
# têm (Old não tem um "alvo" fixo do mesmo jeito). O grupo é opcional; sem
# o "?" a regex não casa contra o formato real e promo_rate fica em zero
# em toda a amostra, sem nenhum sinal visível de que algo quebrou.
OLD_PATTERN = re.compile(r'Old regions: (\d+)->(\d+)(?:\((\d+)\))?')


def classify_gc_type(label: str) -> str:
    if 'Full' in label:
        return 'Full'
    if 'Mixed' in label:
        return 'Mixed'
    return 'Young'


def percentile(sorted_data: List[float], p: float) -> float:
    """
    Percentil pelo método "nearest rank" — correto para qualquer N.

    `sorted(data)[int(len(data) * 0.99)]` é o erro mais comum em scripts de
    análise de latência: para N < 100, int(N * 0,99) sempre arredonda para
    N - 1, o ÚLTIMO índice. A função devolve o MÁXIMO, não o p99, sempre
    que a amostra tem menos de 100 pontos — e uma coleta de 30 minutos
    frequentemente produz bem menos que 100 Young GCs. Mesmo em N >= 100
    o truncamento por `int()` em vez de arredondamento por rank introduz
    um viés sistemático de meio índice; o método abaixo evita os dois problemas.
    """
    if not sorted_data:
        raise ValueError("dataset vazio")
    n = len(sorted_data)
    rank = math.ceil((p / 100) * n)
    idx = min(max(rank - 1, 0), n - 1)
    return sorted_data[idx]


def parse_g1_log(path: str) -> List[GCEvent]:
    events: List[GCEvent] = []
    current: Optional[GCEvent] = None

    with open(path) as f:
        for line in f:
            m = PAUSE_PATTERN.search(line)
            if m:
                current = GCEvent(
                    timestamp=float(m.group(1)),
                    gc_num=int(m.group(2)),
                    gc_type=classify_gc_type(m.group('label')),
                    heap_before_mb=float(m.group('before')),
                    heap_after_mb=float(m.group('after')),
                    pause_ms=float(m.group('pause')),
                )
                events.append(current)
                continue

            if current is None:
                continue

            em = EDEN_PATTERN.search(line)
            if em:
                current.eden_regions_before = int(em.group(1))
                current.eden_regions_after = int(em.group(2))
            sm = SURV_PATTERN.search(line)
            if sm:
                current.survivor_regions_before = int(sm.group(1))
                current.survivor_regions_after = int(sm.group(2))
            om = OLD_PATTERN.search(line)
            if om:
                current.old_regions_before = int(om.group(1))
                current.old_regions_after = int(om.group(2))

    return events


def analyze(events: List[GCEvent], region_mb: float = 2.0) -> dict:
    young = [e for e in events if e.gc_type == "Young"]
    mixed = [e for e in events if e.gc_type == "Mixed"]
    full = [e for e in events if e.gc_type == "Full"]

    print(f"=== Análise G1GC: {len(events)} eventos ===\n")
    print(f"Young GCs: {len(young)} | Mixed GCs: {len(mixed)} | Full GCs: {len(full)}")

    # Asserção de sanidade: log longo sem NENHUM Mixed GC é sinal de regex
    # desalinhada com o formato real, não de "o sistema não faz Mixed GC".
    if len(events) > 20 and len(mixed) == 0:
        print("ALERTA: nenhum Mixed GC em mais de 20 eventos. Confira "
              "manualmente com: grep 'Pause Young (Mixed)' <log> | head")

    if len(young) < 2:
        print("Poucos Young GCs para análise")
        return {}

    alloc_rates = []
    promo_rates = []
    for i in range(1, len(young)):
        dt = young[i].timestamp - young[i - 1].timestamp
        if dt <= 0:
            continue
        eden_allocated_mb = young[i].eden_regions_before * region_mb
        alloc_rates.append(eden_allocated_mb / dt)

        old_growth_mb = (young[i].old_regions_after - young[i - 1].old_regions_after) * region_mb
        promo_rates.append(old_growth_mb / dt)

    print("\n--- Taxas ---")
    print(f"Alocação: avg={statistics.mean(alloc_rates):.1f} MB/s, "
          f"p99={percentile(sorted(alloc_rates), 99):.1f} MB/s")
    if promo_rates:
        avg_promo = statistics.mean(promo_rates)
        print(f"Promoção: avg={avg_promo:.1f} MB/s, max={max(promo_rates):.1f} MB/s")
        if avg_promo == 0.0:
            print("ALERTA: promo_rate = 0 em toda a amostra — comum quando o "
                  "regex de 'Old regions:' não casa com o log real. Confira: "
                  "grep 'Old regions' <log> | head, antes de usar este número "
                  "em qualquer derivação de IHOP.")

    young_pauses = sorted(e.pause_ms for e in young)
    print("\n--- Pauses Young GC ---")
    print(f"p50={percentile(young_pauses, 50):.1f}ms | "
          f"p99={percentile(young_pauses, 99):.1f}ms | "
          f"max={max(young_pauses):.1f}ms | n={len(young_pauses)}")

    if mixed:
        mixed_pauses = sorted(e.pause_ms for e in mixed)
        print("\n--- Pauses Mixed GC ---")
        print(f"p50={percentile(mixed_pauses, 50):.1f}ms | "
              f"p99={percentile(mixed_pauses, 99):.1f}ms | "
              f"max={max(mixed_pauses):.1f}ms | n={len(mixed_pauses)}")

    intervals = [young[i].timestamp - young[i - 1].timestamp for i in range(1, len(young))]
    print("\n--- Intervalo entre Young GCs ---")
    print(f"avg={statistics.mean(intervals):.2f}s | "
          f"min={min(intervals):.2f}s | max={max(intervals):.2f}s")

    survival = [e.survivor_regions_after / max(e.eden_regions_before, 1)
                for e in young if e.eden_regions_before > 0]
    if survival:
        print("\n--- Sobrevivência ao Young GC ---")
        print(f"avg={statistics.mean(survival) * 100:.1f}% | max={max(survival) * 100:.1f}%")

    print("\n--- Recomendações ---")
    avg_alloc = statistics.mean(alloc_rates) if alloc_rates else 0
    max_promo = max(promo_rates) if promo_rates else 0
    max_pause = max(young_pauses)

    if full:
        print("Full GCs detectados — investigar to-space exhausted ou allocation "
              "failure antes de qualquer tuning de latência (Full GC domina o SLO)")
    if max_pause > 200:
        print(f"Young GC p99={percentile(young_pauses, 99):.1f}ms > 200ms. "
              f"Reduzir MaxGCPauseMillis ou investigar RSets grandes")
    if avg_alloc > 0 and max_promo > avg_alloc * 0.3:
        print(f"Alta taxa de promoção ({max_promo:.1f} MB/s) relativa à alocação. "
              f"Investigar objetos de média duração; considerar reduzir MaxTenuringThreshold")

    return {
        'alloc_rate_mb_s': avg_alloc,
        'promo_rate_mb_s': statistics.mean(promo_rates) if promo_rates else 0,
        'young_p99_ms': percentile(young_pauses, 99),
        'gc_interval_s': statistics.mean(intervals),
    }


if __name__ == '__main__':
    if len(sys.argv) < 2:
        print(f"Uso: {sys.argv[0]} <gc.log> [region_size_mb]", file=sys.stderr)
        sys.exit(1)
    region_size = float(sys.argv[2]) if len(sys.argv) > 2 else 2.0
    parsed = parse_g1_log(sys.argv[1])
    analyze(parsed, region_size)
```

> **Armadilha:** rode este script contra um `gc.log` real antes de confiar em qualquer número dele. Se `Promoção: avg=0.0 MB/s` aparecer mesmo com o ALERTA silencioso (versões anteriores deste script, sem a asserção), a causa quase sempre é uma regex que não casa com o formato exato do seu log — e formatos variam ligeiramente entre tags de log habilitadas. A defesa correta é a asserção embutida, não a confiança na primeira execução.

### 5.5 Dashboard de GC em tempo real

```bash
# jstat atualizado a cada segundo — métricas G1 ao vivo
jstat -gcnewcapacity <pid> 1000 | \
  awk 'NR>1 {printf "Eden: %dMB/%dMB | Surv: %dMB\n", $6/1024, $7/1024, $9/1024}'

# GC overhead em tempo real:
jstat -gc <pid> 1000 | \
  awk 'NR>1 {
    ygc=$13; ygct=$14; fgc=$15; fgct=$16; gct=$17
    printf "YoungGCs: %d (%.2fs) | FullGCs: %d (%.2fs) | Total: %.2fs\n",
    ygc, ygct, fgc, fgct, gct
  }'
```

### 5.6 Métricas para Prometheus/Grafana via Micrometer

```yaml
# application.yaml — Spring Boot Actuator + Micrometer.
# Os binders de JVM (JvmGcMetrics, JvmMemoryMetrics, JvmThreadMetrics) são
# autoconfigurados quando actuator + micrometer-core estão no classpath —
# não existe uma propriedade "management.metrics.jvm.enabled" que precise
# ser ligada para ativá-los. A propriedade REAL, management.metrics.enable.*,
# serve para DESABILITAR seletivamente famílias de métricas por prefixo;
# setá-la para true é redundante com o default, mas documenta a intenção.
management:
  metrics:
    enable:
      jvm: true
  endpoint:
    metrics:
      enabled: true
```

```
# Métricas geradas automaticamente pelo binder JvmGcMetrics:
jvm_gc_pause_seconds_count{action="end of minor GC"}
jvm_gc_pause_seconds_sum{action="end of minor GC"}
jvm_gc_live_data_size_bytes
jvm_gc_max_data_size_bytes
jvm_gc_memory_allocated_bytes_total
jvm_gc_memory_promoted_bytes_total   ← taxa de promoção, direto do Micrometer
```

> **Específico de versão:** `management.metrics.jvm.enabled` nunca existiu como propriedade do Spring Boot — é um nome plausível, mas inventado. O padrão real de "ligar/desligar por prefixo" é `management.metrics.enable.<prefixo>`, documentado na referência do Spring Boot Actuator. Setar uma propriedade inexistente não gera erro (o Boot ignora chaves não reconhecidas em `@ConfigurationProperties` frouxamente tipadas); o sintoma é simplesmente "não fez nada", que é fácil de confundir com "já estava habilitado por default" — que, neste caso, é verdade, mas por outro motivo.

### 5.7 JFR contínuo

```bash
java -XX:StartFlightRecording=\
  name=continuous,\
  dumponexit=true,\
  filename=app.jfr,\
  settings=profile,\
  maxage=1h,\
  maxsize=500m \
  -jar app.jar
```

### 5.8 Profiling do "piso" de latência sem GC

```bash
# async-profiler 3.x+: o wrapper ./profiler.sh foi substituído pelo
# executável nativo `asprof`, que já embute a lógica de attach (antes
# feita via jattach separado). O comando abaixo assume asprof no PATH
# e a biblioteca nativa do async-profiler acessível — confira o layout
# de instalação da sua versão exata antes de rodar em produção.
asprof -e cpu -d 30 -o flamegraph -f cpu.html <pid>
```

> **Específico de versão:** `./profiler.sh` era o ponto de entrada do async-profiler até a série 2.x. A partir da 3.0, o projeto passou a distribuir `asprof` como binário único. Scripts e runbooks escritos contra versões anteriores a 3.0 falham com "arquivo não encontrado" — um erro ruidoso, ao menos, e não um comando que roda e produz saída errada.

---

## 6. Metodologia Prática

### 6.1 Passo 1 — medir os parâmetros de entrada

Antes de qualquer cálculo, colete sob carga representativa (nunca sintética/idle) por pelo menos 30 minutos:

1. **Taxa de alocação** (`alloc_rate`) e **taxa de promoção** (`promo_rate`) — via o script da Seção 5.4.
2. **Sobrevivência ao Young GC** (`survival_ratio`) — mesmo script, seção "Sobrevivência".
3. **"Piso" de latência sem GC** — via `asprof` (Seção 5.8), para separar o custo de processamento normal do custo de GC na latência total (Seção 6.4).

### 6.2 Passo 2 — derivar configurações (Seção 3) e aplicar

Usando os valores medidos e as fórmulas da Seção 3:

1. `max_young_size_mb` e `G1MaxNewSizePercent` a partir do SLO de Young GC.
2. `G1OldCSetRegionThresholdPercent` a partir do SLO de Mixed GC (Seção 3.4).
3. `InitiatingHeapOccupancyPercent` a partir da taxa de promoção e do tempo de marking observado (Seção 3.3), com margem de segurança explícita — nunca o teto teórico.

### 6.3 Configuração base por tipo de workload

Cada bloco abaixo remete à tabela da Seção 5.2 para o trade-off genérico de cada flag; o comentário ao lado da flag explica a escolha ESPECÍFICA deste perfil de carga.

**Workload 1 — APIs síncronas com SLO de latência apertado (p99 ≤ 50ms):**

```bash
java -XX:+UseG1GC \
     -Xms4g -Xmx4g \
     -XX:MaxGCPauseMillis=30 \
     -XX:G1NewSizePercent=10 \
     -XX:G1MaxNewSizePercent=40 \
     -XX:InitiatingHeapOccupancyPercent=40 \
     -XX:G1MixedGCCountTarget=16 \
     -XX:G1OldCSetRegionThresholdPercent=5 \
     -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m \
  -jar api-service.jar
```

| Flag | Por que este valor, para ESTE workload |
|---|---|
| `MaxGCPauseMillis=30` | SLO de p99 ≤ 50 ms exige margem para latência de processamento + rede; 30 ms deixa ~20 ms de folga |
| `G1MaxNewSizePercent=40` | Teto mais baixo que o default (60) para não deixar o Young Gen crescer além do que o SLO de 30 ms permite, mesmo sob rajada de alocação |
| `InitiatingHeapOccupancyPercent=40` | Levemente abaixo do default (45): marking começa mais cedo, trocando CPU concorrente por menor risco de Full GC — aceitável quando o SLO de latência pesa mais que o custo de CPU de background |
| `G1MixedGCCountTarget=16` | Mais alto que o default (8): espalha a limpeza da Old em mais pausas menores, coerente com o SLO apertado |
| `G1OldCSetRegionThresholdPercent=5` | Metade do default: cada Mixed GC visita menos regiões, mantendo a pausa dentro do orçamento — ao custo de mais ciclos para limpar a mesma Old Gen |

**Workload 2 — Processamento batch com throughput máximo (pauses > 200ms OK):**

```bash
java -XX:+UseG1GC \
     -Xms8g -Xmx8g \
     -XX:MaxGCPauseMillis=500 \
     -XX:G1NewSizePercent=20 \
     -XX:G1MaxNewSizePercent=70 \
     -XX:InitiatingHeapOccupancyPercent=60 \
     -XX:G1MixedGCCountTarget=4 \
     -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m \
  -jar batch-processor.jar
```

| Flag | Por que este valor, para ESTE workload |
|---|---|
| `MaxGCPauseMillis=500` | Sem SLO de latência de request; a meta é maximizar throughput, tolerando pausas maiores e mais raras |
| `G1MaxNewSizePercent=70` | Teto alto: Young Gen grande reduz a FREQUÊNCIA de GC, que é o que mais custa throughput num job batch |
| `InitiatingHeapOccupancyPercent=60` | Acima do default: atrasa o marking concorrente, reduzindo o CPU gasto em background — aceitável porque não há SLO de latência protegendo contra o risco maior de Full GC |
| `G1MixedGCCountTarget=4` | Mais baixo que o default: concentra a limpeza da Old em menos ciclos, cada um mais longo — coerente com tolerar pausas maiores |

> **Armadilha corrigida:** a tag de logging deste workload precisa ser `-Xlog:gc*` (com o asterisco), não `-Xlog:gc`. Sem o `*`, o log unificado emite apenas a linha-resumo de cada pausa (`Pause Young ... 120M->65M(512M) 8.234ms`), sem as linhas `Eden regions:`, `Survivor regions:` e `Old regions:` que o script da Seção 5.4 precisa para calcular `alloc_rate`, `promo_rate` e `survival_ratio`. O sintoma não é um erro — é o script rodando normalmente e reportando `Promoção: avg=0.0 MB/s` por um motivo totalmente diferente do bug de regex da Seção 5.4: aqui, o dado nunca foi escrito no log.

**Workload 3 — Misto (API + cache + background jobs):**

```bash
java -XX:+UseG1GC \
     -Xms6g -Xmx6g \
     -XX:MaxGCPauseMillis=100 \
     -XX:G1NewSizePercent=15 \
     -XX:G1MaxNewSizePercent=50 \
     -XX:InitiatingHeapOccupancyPercent=45 \
     -XX:G1MixedGCCountTarget=10 \
     -XX:G1HeapWastePercent=10 \
     -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m \
  -jar mixed-service.jar
```

| Flag | Por que este valor, para ESTE workload |
|---|---|
| `MaxGCPauseMillis=100` | Meio-termo entre os dois perfis anteriores — SLO de API existe, mas é mais tolerante que o Workload 1 |
| `InitiatingHeapOccupancyPercent=45` | Default do JDK — sem justificativa para desviar sem medição adicional; ponto de partida neutro |
| `G1HeapWastePercent=10` | Acima do default (5): tolera parar o ciclo de Mixed GC mais cedo, evitando gastar pausas adicionais em regiões pouco densas — trade-off aceitável quando há background jobs competindo por CPU com o marking concorrente |

### 6.4 Isolando a pausa de GC do overhead total de aplicação

A latência de p99 observada pelo cliente inclui: processamento normal, GC pause, safepoint overhead de outras causas e scheduling do SO. Atribuir toda a cauda ao GC sem correlacionar timestamps é o erro mais comum nesta investigação.

```python
def correlate_gc_latency(request_log, gc_log):
    """
    Identifica requests que se sobrepuseram a pausas de GC.
    gc_events: lista de (start_ts, end_ts, pause_ms), extraída do parser da Seção 5.4.
    requests: lista de (start_ts, end_ts, latency_ms) do log de acesso.
    """
    gc_events = parse_gc_events(gc_log)
    requests = parse_request_log(request_log)

    gc_affected = []
    for req in requests:
        for gc_start, gc_end, gc_pause in gc_events:
            if gc_start <= req.end_ts and gc_end >= req.start_ts:
                gc_affected.append((req, gc_pause))
                break
    return gc_affected
```

> **Insight:** requests marcados como `gc_affected` por essa função e cuja latência total ainda assim exceda em muito a pausa de GC associada indicam que o GC não é a causa dominante — o excedente está em processamento, I/O externo ou fila de thread pool. Correlação temporal separa a camada certa; suposição não.

### 6.5 Protocolo de calibração sob carga controlada

```bash
# 1. Carga baixa (10% do alvo): baseline sem contenção
# 2. Carga média (50%): alloc_rate e promo_rate em regime estável
# 3. Carga alta (90%): comportamento sob pressão
# 4. Carga de pico (120%): comportamento de overload

for load_percent in 10 50 90 120; do
  echo "=== Carga: $load_percent% ==="
  k6 run --vus $(($TARGET_VUS * $load_percent / 100)) \
         --duration 15m \
         k6_script.js &
  K6_PID=$!

  sleep 300  # aguardar warm-up (idealmente, por métrica de compilação — Módulo 1.8.1 §4.2)

  APP_PID=$(pgrep -f api-service.jar)  # PID explícito: evita ambiguidade com múltiplas JVMs no host
  jstat -gc "$APP_PID" 5000 120        # 10 minutos de métricas GC

  wait $K6_PID
done
```

---

## 7. Hands-on / Laboratório

### Objetivo

Derivar configurações G1 matematicamente a partir de logs coletados, validar as previsões com testes, e iterar.

### Ambiente

| Requisito | Valor |
|---|---|
| SO | Linux x86-64 (glibc) |
| JDK | OpenJDK 25 (Temurin 25.0.x ou equivalente) |
| Ferramentas | `async-profiler` 3.x+ (`asprof`), Python 3.10+, o `G1TuningLab.jar` do Módulo 2.3.1 |
| Hardware mínimo | 4 cores, 8 GB de RAM |
| Tempo esperado | ~120 minutos |

```bash
java -version         # esperado: openjdk version "25"
asprof --version       # esperado: async-profiler 3.x
python3 --version     # esperado: 3.10+
```

### Fase 1 — Coletar baseline (30 minutos)

```bash
java -XX:+UseG1GC -Xms4g -Xmx4g \
     -XX:MaxGCPauseMillis=200 \
     -Xlog:gc*:file=gc_baseline.log:time,uptime,level,tags \
     -jar G1TuningLab.jar  # do módulo 2.3.1
```

### Fase 2 — Analisar

```bash
# region_size = 2 MB para heap de 4 GB (4.096 MB / 2.048 = 2 MB — Seção 4.3)
python3 analyze_gc.py gc_baseline.log 2.0
```

Confira a saída antes de prosseguir: `Young GCs` e `Mixed GCs` devem ser ambos > 0 para uma coleta de 30 minutos sob carga; se `Mixed GCs = 0`, revise o ALERTA que o próprio script imprime (Seção 5.4) antes de continuar.

### Fase 3 — Prever, depois derivar

Antes de calcular as flags, registre por escrito a previsão de cada uma usando as fórmulas da Seção 3 e os números da Fase 2 — isto é o que permite comparar previsão com resultado na Fase 4, em vez de só observar "melhorou".

1. `max_young_size_mb` e `G1MaxNewSizePercent`, para `MaxGCPauseMillis=50` (Seção 3.2).
2. `G1OldCSetRegionThresholdPercent`, para o SLO de Mixed GC que você definir.
3. `InitiatingHeapOccupancyPercent`, com margem de segurança explícita sobre a taxa de promoção medida (Seção 3.3, e o gabarito da Q5 sobre por que o teto teórico não é a escolha de produção).

### Fase 4 — Validar

```bash
java -XX:+UseG1GC -Xms4g -Xmx4g \
     -XX:MaxGCPauseMillis=50 \
     -XX:G1OldCSetRegionThresholdPercent=<calculado> \
     -XX:InitiatingHeapOccupancyPercent=<calculado> \
     -Xlog:gc*:file=gc_tuned.log:time,uptime,level,tags \
     -jar G1TuningLab.jar

python3 analyze_gc.py gc_tuned.log 2.0
```

Compare os `p99` de Young e Mixed GC de `gc_tuned.log` contra a previsão escrita na Fase 3 — não contra `gc_baseline.log` diretamente, que responde uma pergunta diferente ("melhorou?", não "a previsão bateu?").

### Critérios de sucesso

1. O script de análise roda sem os ALERTAs de sanidade (Mixed GC detectado, promo_rate > 0) em ambos os logs.
2. A previsão da Fase 3 e o resultado medido na Fase 4 diferem em menos de ~20% (o modelo simplificado da Seção 3 não é exato — Seção 4 explica por quê).
3. Mixed GC p99 medido reduz em relação ao baseline.
4. Young GC p99 respeita `MaxGCPauseMillis=50` na maioria das amostras (o G1 trata isso como meta, não garantia).
5. GC overhead total (`(Σ pause) / tempo_total × 100`) permanece abaixo de 10%.

---

## 8. Casos Reais

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo ilustram a mecânica de diagnóstico; não são medição de um sistema específico.

### 8.1 Mixed GC violando SLO enquanto o Young GC está saudável

**Sintoma.** SLO de p99 ≤ 100 ms. Em produção, 2% dos requests violavam esse SLO durante o horário de pico — mas apenas durante janelas específicas, não o tempo todo.

**Hipótese inicial (descartada).** A primeira suspeita foi "heap pequeno demais"; aumentar o heap não mudou o padrão, apenas adiou a janela de violação.

**Medição.** Correlacionando os timestamps de violação de SLO com o log de GC (Seção 6.4), todas as violações coincidiam com eventos `Pause Young (Mixed)` — nenhuma com `Pause Young (Normal)`.

```
Dados coletados (script da Seção 5.4):
- Alocação: 800 MB/s (pico)
- Promoção: 120 MB/s (pico)
- Young GC p99: 45 ms (dentro do MaxGCPauseMillis=50 configurado)
- Mixed GC p99: 180 ms (violando o SLO de 100 ms)
- Intervalo entre Mixed GCs: 8 segundos
- Heap: 8 GB (8.192 MB), region_size: 4 MB, total_regions: 2.048
```

**Causa raiz e cálculo.** Aplicando o modelo simplificado da Seção 3.4:

```
Mixed GC pause ≈ G1OldCSetRegionThresholdPercent × total_regions × copy_time_por_região
180 ms = 10% × 2.048 × copy_time
copy_time = 180 / 204,8 ≈ 0,879 ms por região

Para pause ≤ 80 ms (margem abaixo do SLO de 100 ms):
max_regions = 80 / 0,879 ≈ 91 regiões
max_percent = 91 / 2.048 ≈ 4,44% → arredondar para baixo: G1OldCSetRegionThresholdPercent=4
regions_reais_no_teto = 4% × 2.048 ≈ 81 regiões (arredondamento conservador,
                          abaixo das 91 calculadas, para não estourar o SLO)

Com menos regiões por Mixed GC, mais ciclos são necessários para a mesma limpeza:
old_regions_por_ciclo ≈ promo_rate × marking_cycle_time / region_size
                     = 120 MB/s × 15 s / 4 MB = 450 regiões por ciclo de marking
G1MixedGCCountTarget = ⌈450 / 81⌉ = 6
```

**Configuração derivada:**

```bash
-XX:G1OldCSetRegionThresholdPercent=4
-XX:G1MixedGCCountTarget=6
-XX:InitiatingHeapOccupancyPercent=35
```

**Resultado.** Mixed GC p99 caiu para ~78 ms, dentro da margem de 80 ms planejada. Violação de SLO parou de ocorrer durante o pico observado.

**Lição metodológica.** "Heap pequeno" e "Mixed GC mal dimensionado" produzem o mesmo sintoma superficial (p99 alto no pico), mas correlação temporal com o TIPO de evento de GC (Young vs. Mixed) — não apenas a presença de GC — foi o que separou as duas hipóteses. Aumentar o heap sem essa correlação teria adiado o sintoma sem corrigir a causa.

---

## 9. Anti-patterns

### 9.1 Usar `-Xms` ≠ `-Xmx` com G1

Quando `-Xms < -Xmx`, o G1 pode expandir e encolher o heap dinamicamente. O commit de novas páginas de memória do heap ocorre tipicamente ao final de um ciclo de GC já em andamento — estendendo aquela pausa em vez de gerar uma pausa isolada — mas o resultado prático é o mesmo: variabilidade adicional e imprevisível na duração da pausa, justamente na fase em que o heap ainda está se ajustando ao padrão de carga real. Em produção, usar `-Xms = -Xmx` elimina essa fonte de variação (trade-off: reserva-se toda a memória desde o boot, mesmo em carga baixa).

### 9.2 Heap muito pequeno para a taxa de alocação

```
Se: alloc_rate × gc_interval_desejado > max_young_size
→ o intervalo real fica menor que o desejado
→ Young GCs mais frequentes → mais overhead de GC → menos throughput

Regra prática: heap_size ≥ alloc_rate × (2 × gc_interval_alvo)
Exemplo: 500 MB/s × 2 × 1 s = 1 GB mínimo de heap para 1 s entre GCs
```

### 9.3 Ignorar o GC overhead percentual

Um sistema com GC overhead de 30% perde 30% de CPU para coleta de lixo. Isso reduz throughput e pode criar um loop de feedback positivo: menos CPU disponível → fila de requests cresce → mais objetos em memória simultaneamente → mais pressão de GC → menos CPU disponível. Target prático: overhead de GC < 5% em operação normal, medido, não assumido.

### 9.4 Tratar o modelo da Seção 3 como como o G1 realmente decide

O modelo de custo linear por região (Seção 3.4) é um ponto de partida para dimensionar `G1OldCSetRegionThresholdPercent`, não uma descrição fiel do algoritmo. A Seção 4.2 mostra que o G1 seleciona regiões por eficiência (garbage recuperável / custo), não por ordem arbitrária com custo uniforme. Publicar ou repassar o modelo simplificado como "é assim que o G1 escolhe regiões" é folclore por omissão — tecnicamente incompleto ao ponto de enganar quem tenta prever o comportamento do coletor a partir dele sem ler a Seção 4.

### 9.5 Copiar configuração de outro serviço sem medir a carga própria

Duas aplicações com o mesmo SLO de latência podem exigir configurações G1 completamente diferentes se `alloc_rate`, `promo_rate` ou o tamanho médio de objeto forem diferentes. Uma configuração "que funcionou" noutro serviço é, no melhor caso, um ponto de partida para medição — nunca uma substituição da metodologia das Seções 3 e 6.

---

## 10. Checklist Operacional

**Antes de começar a tunar:**

- [ ] SLO declarado com métrica, limiar e janela de avaliação (não apenas "p99 baixo")
- [ ] Baseline coletado sob carga representativa por ≥ 30 minutos, com `-Xlog:gc*` (com o asterisco)
- [ ] Defaults atuais confirmados via `-XX:+PrintFlagsFinal -version` (Seção 5.1) — nunca assumidos de memória ou de um texto
- [ ] Versões de JDK e de `asprof` confirmadas (comandos e binários mudam entre versões major)

**Durante a coleta de métricas:**

- [ ] `alloc_rate`, `promo_rate` e `survival_ratio` medidos sob ao menos três níveis de carga (baixa/média/alta)
- [ ] Saída do script da Seção 5.4 validada: `Mixed GCs > 0` (se a carga gera promoção) e `promo_rate > 0`, sem os ALERTAs de sanidade
- [ ] Percentis calculados com o método de rank correto (Seção 5.4) — nunca `sorted(data)[int(n*0.99)]` sem tratar N pequeno

**Ao derivar configurações:**

- [ ] Cada flag alterada tem uma medição de origem rastreável (não "copiado de outro serviço")
- [ ] Trade-off de cada flag documentado antes de aplicar (Seção 5.2)
- [ ] `region_size` do heap confirmado (`heap_binário / 2.048`, arredondado a potência de 2 entre 1–32 MB) antes de qualquer cálculo em "regiões"
- [ ] IHOP calculado com margem de segurança explícita, nunca o teto teórico (Seção 3.3 e Q5)

**Ao validar:**

- [ ] Previsão registrada por escrito ANTES da execução de validação (Fase 3 do lab)
- [ ] Configuração testada sob carga equivalente ao baseline, não idle
- [ ] Mixed GC e Young GC avaliados separadamente — melhorar um não é evidência de ter melhorado o outro
- [ ] GC overhead percentual recalculado a partir dos dados novos, não assumido
- [ ] Nenhuma regressão em outra métrica (footprint de heap, CPU total, latência de outra rota) checada explicitamente

---

## 11. Deep Dive

### 11.1 O preditor real do G1 — TruncatedSeq, não uma fórmula fechada

Internamente, o `G1Policy` do HotSpot mantém, para cada componente relevante de custo de pausa (varredura de raízes, merge de remembered sets, cópia de objeto, etc.), uma sequência histórica truncada das últimas N medições reais — as fontes do próprio OpenJDK chamam essa estrutura de `TruncatedSeq`. A cada Young GC, o G1 prevê o próximo valor de cada componente combinando a média móvel dessa sequência com seu desvio padrão, e usa essas previsões para dimensionar o próximo Young Gen dentro dos limites de `G1NewSizePercent`/`G1MaxNewSizePercent`, de forma a tentar respeitar `MaxGCPauseMillis`.

A consequência prática já apontada na Seção 4.1 vale repetir aqui com mais peso: o modelo da Seção 3 é estático (constantes fixadas por você); o modelo real do G1 é dinâmico e se recalibra a cada coleta. Isso significa que, depois de aplicar a configuração derivada no lab, o comportamento do G1 tende a divergir do previsto pela fórmula à medida que a carga muda ao longo do dia — não porque a fórmula estava "errada", mas porque ela captura um instantâneo, e o G1 real persegue um alvo móvel.

### 11.2 Por que `G1MixedGCCountTarget` muito alto pode nunca se realizar

Como discutido na Seção 4.2, `G1HeapWastePercent` cria um piso de garbage abaixo do qual o G1 para de fazer Mixed GC no ciclo atual. Se um cálculo (como no gabarito da Q5, Seção 12) sugerir um `G1MixedGCCountTarget` muito acima do default (8), vale checar se as regiões remanescentes depois de alguns ciclos ainda teriam densidade de garbage suficiente para valer a pena coletar — ou se o `G1HeapWastePercent` configurado faria o G1 parar bem antes de atingir o número de ciclos "planejado" no papel. Um `G1MixedGCCountTarget` alto não é uma promessa de que tantos ciclos vão ocorrer; é apenas um teto de tentativas.

### 11.3 NUMA e copy bandwidth

O `copy_bandwidth` usado nas Seções 3.1 e 3.4 (1–4 GB/s, ordem de grandeza) não é uma constante de hardware isolada — em máquinas multi-socket, threads de GC copiando objetos para memória de um nó NUMA remoto pagam uma penalidade de latência de acesso que reduz o bandwidth efetivo, de forma não uniforme entre execuções. Este módulo trata `copy_bandwidth` como uma medição local; o comportamento NUMA-aware do G1 e como medir a penalidade cross-node é aprofundado no Módulo 2.7.2 e não é pré-requisito para o lab deste módulo.

---

## 12. Exercícios

### Básico

**Questão 1 — Cálculo:**
Uma aplicação tem taxa de alocação de 400 MB/s e o SLO é p99 ≤ 30 ms. Assumindo copy bandwidth de 3 GB/s e overhead fixo de 5 ms por GC, qual é o tamanho máximo de Young Gen em MB que respeita o SLO? Em regiões de 4 MB?

**Questão 2 — Diagnóstico:**
Os logs mostram Young GC p99 = 25 ms (OK) mas Mixed GC p99 = 280 ms (violação de SLO de 200 ms). O heap é de 16 GB com regiões de 8 MB. `G1OldCSetRegionThresholdPercent=10` (padrão). Assumindo o mesmo overhead fixo de 5 ms usado na Questão 1, calcule: (a) quantas regiões Old são coletadas por Mixed GC, (b) o tempo por região, (c) quantas regiões deveriam ser coletadas para respeitar o SLO.

### Intermediário

**Questão 3 — Por que:**
Por que usar `-Xms` menor que `-Xmx` pode aumentar a latência de p99 do G1, mesmo que o uso médio de heap esteja baixo?

**Questão 4 — O que aconteceria se:**
Você reduz `MaxGCPauseMillis` de 200 ms para 20 ms, com copy bandwidth de 2 GB/s, overhead fixo de 3 ms e taxa de alocação de 400 MB/s. Que efeito isso tem em: (a) tamanho do Young Gen, (b) frequência dos Young GCs, (c) overhead percentual de GC, (d) throughput da aplicação?

### Avançado

**Questão 5 — Projeto:**
Dado um serviço com SLO de p99 ≤ 50 ms, taxa de alocação de 600 MB/s, taxa de promoção de 80 MB/s, heap de 8 GB (binário: 8.192 MB), e regiões de 4 MB: (a) calcule o IHOP a partir de um tempo de marking de 10 s e marking bandwidth de 1 GB/s, e discuta por que o valor calculado não deve ser usado diretamente em produção; (b) calcule `G1OldCSetRegionThresholdPercent` para Mixed GC pauses < 40 ms (copy bandwidth 2 GB/s); (c) calcule `G1MixedGCCountTarget` assumindo um ciclo de marking a cada 60 s, e avalie se o valor obtido é operacionalmente razoável.

<details>
<summary>Gabarito comentado</summary>

**Q1.**
```
max_young_size_mb = (T_slo − overhead_fixo) × copy_bandwidth / 1000
                   = (30 − 5) × 3.000 / 1.000 = 25 × 3 = 75 MB
Em regiões de 4 MB: 75 / 4 ≈ 18 regiões de Young Gen máximo.
Intervalo entre GCs = 75 MB / 400 MB/s = 0,1875 s = 187,5 ms.
GC overhead = 30 / (187,5 + 30) × 100 = 30 / 217,5 ≈ 13,8%.
```

**Q2.**
Assumindo overhead fixo de 5 ms (mesmo valor da Q1, para consistência):
```
(a) total_regions = 16.384 MB / 8 MB = 2.048 regiões
    10% × 2.048 ≈ 205 regiões Old por Mixed GC
(b) tempo por região = (280 − 5) / 205 = 275 / 205 ≈ 1,34 ms por região
(c) Para SLO de 200 ms: max_regions = (200 − 5) / 1,34 ≈ 145 regiões
    max_percent = 145 / 2.048 ≈ 7,08% → arredondar para baixo:
    G1OldCSetRegionThresholdPercent = 7
```

**Q3.**
O commit de páginas de memória do heap ao expandir de `Xms` para `Xmx` ocorre tipicamente ao final de um ciclo de GC já em andamento (Seção 9.1), estendendo aquela pausa em vez de criar uma pausa isolada — mas o efeito sobre o p99 é o mesmo: variabilidade adicional e imprevisível, concentrada justamente nos momentos em que o heap está se ajustando à carga real, que tendem a coincidir com picos de alocação. Usar `Xms = Xmx` elimina essa fonte de variação desde o boot, ao custo de reservar toda a memória do heap mesmo sob carga baixa.

**Q4.**
Assumindo copy bandwidth = 2.000 MB/s, overhead fixo = 3 ms, alocação = 400 MB/s (os mesmos valores em ambos os cenários, para isolar o efeito de `MaxGCPauseMillis`):

```
A 200 ms:
  max_young = (200 − 3) / 1.000 × 2.000 = 394 MB
  interval  = 394 / 400 = 0,985 s = 985 ms
  ciclo     = 985 + 200 = 1.185 ms  →  GCs/min = 60.000 / 1.185 ≈ 50,6
  overhead  = 200 / 1.185 × 100 ≈ 16,9%

A 20 ms:
  max_young = (20 − 3) / 1.000 × 2.000 = 34 MB
  interval  = 34 / 400 = 0,085 s = 85 ms
  ciclo     = 85 + 20 = 105 ms  →  GCs/min = 60.000 / 105 ≈ 571,4
  overhead  = 20 / 105 × 100 ≈ 19,0%
```

(a) Young Gen cai de 394 MB para 34 MB — redução de ~11,6×.
(b) Frequência sobe de ~51 para ~571 GCs/minuto — aumento de ~11,3×, aproximadamente proporcional à redução do Young Gen (esperado, já que `interval = max_young / alloc_rate` com `alloc_rate` fixo).
(c) Overhead percentual sobe de ~16,9% para ~19,0% — um aumento de apenas ~2,1 pontos percentuais, MUITO menor que a variação de frequência do item (b).
(d) Throughput cai proporcionalmente a `(1 − overhead)`: `(1 − 0,190) / (1 − 0,169) ≈ 0,974`, ou seja, uma queda de throughput de apenas ~2,6% — não os ~19% que uma leitura ingênua do overhead absoluto (20 ms) sugeriria.

> **Insight:** o resultado contraintuitivo aqui é o cerne da questão: reduzir o pause target em 10× multiplica a FREQUÊNCIA de GC por ~11×, mas o overhead PERCENTUAL — e portanto o throughput — muda pouco, porque tanto a pausa quanto o intervalo encolhem quase na mesma proporção quando `overhead_fixo` é pequeno relativo a `T_slo`. Frequência de GC e impacto no throughput não são a mesma coisa, e confundi-las leva a superestimar dramaticamente o custo de um SLO de latência apertado.

**Q5.**
Heap binário: 8 GB = 8.192 MB. `total_regions = 8.192 / 4 = 2.048` (usado consistentemente em (a), (b) e (c) — ver Seção 4.3 sobre a armadilha de misturar GB decimal e binário).

**(a) IHOP.** Promoção durante os 10 s de marking: `80 MB/s × 10 s = 800 MB`. Como fração do heap: `800 / 8.192 ≈ 9,77%`. Somando um headroom de segurança de 500 MB (cobrindo variância de promoção e o custo dos Mixed GCs subsequentes): reserva total = 1.300 MB, fração = `1.300 / 8.192 ≈ 15,87%`. O teto teórico é `IHOP ≤ 100% − 15,87% ≈ 84,1%`.

Esse teto **não deve ser usado diretamente em produção**: ele assume que `promo_rate` e o tempo de marking observados são exatamente os que vão se repetir, sem margem para picos não amostrados — exatamente a Armadilha da Seção 3.3. Uma escolha prática, na linha do que a Seção 6.3 recomenda como ponto de partida conservador, fica bem abaixo do teto — por exemplo, 40–45% — trocando capacidade utilizável de Old Gen (o marking começa mais cedo, mais vezes) por robustez contra variância de promoção que a média de 80 MB/s não captura.

**(b) `G1OldCSetRegionThresholdPercent`.** Copy bandwidth = 2.000 MB/s. Tempo por região de 4 MB = `4 / 2.000 = 2 ms`. Para Mixed pause < 40 ms: `max_regions = 40 / 2 = 20` regiões. `percent = 20 / 2.048 ≈ 0,98%` → arredondar para `G1OldCSetRegionThresholdPercent = 1` (1% de 2.048 = 20,48, que a JVM trunca para 20 regiões — coincide exatamente com o alvo).

**(c) `G1MixedGCCountTarget`.** Crescimento de Old por ciclo de marking: `80 MB/s × 60 s = 4.800 MB`, ou `4.800 / 4 = 1.200 regiões`. Com 20 regiões por Mixed GC (item b): `G1MixedGCCountTarget = 1.200 / 20 = 60`.

Esse valor é muito acima do default (8) e merece a checagem de razoabilidade da Seção 11.2 antes de ser aplicado: 60 Mixed GCs de ~40 ms cada consomem apenas `60 × 40 ms = 2,4 s` de STW dentro da janela de 60 s do ciclo — numericamente viável — mas o pressuposto de que todas as 1.200 regiões continuam tendo densidade de garbage suficiente para valer a coleta ao longo de 60 ciclos é otimista (Seção 4.2: regiões tendem a ficar menos densas à medida que o ciclo avança, e `G1HeapWastePercent` pode interromper o ciclo antes do alvo). Na prática, esse resultado é um sinal para reconsiderar os parâmetros de entrada — por exemplo, aumentar `G1OldCSetRegionThresholdPercent` (aceitando pausas mais perto do limite de 40 ms para coletar mais por ciclo) — em vez de aplicar `G1MixedGCCountTarget=60` como resposta final.

</details>

---

## 13. Resumo Executivo

- O G1 equilibra pausa, throughput e footprint em tensão constante (Seção 2.1); toda flag deste módulo move o sistema nesse espaço, nunca elimina o trade-off.
- O tamanho máximo de Young Gen, o intervalo entre GCs e o IHOP podem ser derivados de um SLO e de taxas medidas de alocação/promoção (Seção 3) — mas o modelo é uma simplificação linear; o G1 real usa um preditor adaptativo (`TruncatedSeq`) que se recalibra a cada coleta (Seção 4.1, 11.1).
- O G1 seleciona regiões no Mixed GC por eficiência (garbage recuperável / custo), não por ordem arbitrária com custo uniforme — `G1OldCSetRegionThresholdPercent` é um teto de regiões por ciclo, não uma escolha de quais regiões (Seção 4.2).
- Region size é sempre `heap_binário / 2.048`, arredondado a potência de 2 entre 1–32 MB. Misturar GB decimal e binário na mesma derivação produz contas que não fecham (Seção 4.3).
- `sorted(data)[int(len(data)*0.99)]` não é p99 — para N < 100 sempre devolve o máximo. Use o método de rank (`math.ceil(p/100 * n)`) e valide a saída de qualquer script de análise contra asserções de sanidade antes de confiar nos números (Seção 5.4).
- Todo Mixed GC do G1 é logado como `Pause Young (Mixed) ...`, nunca como `Pause Mixed` isolado; um parser que procure o tipo logo após "Pause " classifica 100% dos Mixed GCs como Young, silenciosamente (Seção 5.4).
- `-Xlog:gc*` (com asterisco) é necessário para obter as linhas de região (`Eden regions:`, `Old regions:`) que qualquer análise quantitativa de alocação/promoção exige; `-Xlog:gc` sozinho só produz a linha-resumo (Seção 6.3).
- IHOP calculado como teto teórico não tem margem para variância de promoção não amostrada; a escolha de produção fica deliberadamente abaixo do teto (Seção 3.3, Q5).
- Reduzir `MaxGCPauseMillis` drasticamente multiplica a frequência de GC muito mais do que multiplica o overhead percentual ou reduz o throughput — os dois efeitos não são proporcionais entre si (Q4).
- Nenhuma configuração G1 "que funcionou noutro serviço" substitui medir `alloc_rate`, `promo_rate` e tamanho médio de objeto do SEU serviço (Seção 9.5).

---

## 14. Próximo Módulo

**Módulo 2.3.3 — ZGC e Shenandoah**

Este módulo tunou o G1 para reduzir pausas dentro do que a arquitetura do coletor permite: pausas STW proporcionais ao trabalho de cópia e ao tamanho do collection set. Para SLOs de latência que exigem pausas na casa de baixo milissegundo independentemente do tamanho do heap, a resposta não é "tunar mais o G1" — é trocar de coletor.

O Módulo 2.3.3 cobre ZGC (generacional por definição desde o JDK 24, JEP 490 removeu o modo não-generacional) e Shenandoah (generacional, product desde o JDK 25 via JEP 521): como cada um evita a fase de cópia STW que domina o modelo de pausa deste módulo, o custo que cada um paga em troca (barreiras de leitura/escrita, CPU concorrente), e como decidir entre G1 bem tunado e um coletor de pausa baixa para um workload específico.

### Leitura adicional canônica

- **Oracle — [HotSpot Virtual Machine Garbage Collection Tuning Guide, JDK 25](https://docs.oracle.com/en/java/javase/25/gctuning/)**. Referência canônica de defaults e semântica de flag para o baseline deste curso; toda flag deste módulo foi conferida contra ela.
- **[JEP 248 — Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)**. Contexto histórico de por que o G1 é o coletor default desde o JDK 9.
- **Monica Beckwith — *JVM Performance Engineering* (2024)**. Visão de quem trabalhou na implementação do G1; cobre a evolução das heurísticas de sizing e marking citadas na Seção 4.
- **Richard Jones, Antony Hosking, Eliot Moss — *The Garbage Collection Handbook*, 2ª ed. (2023)**. Fundamentação teórica de mark-compact/copying generacional por trás do modelo da Seção 3.
- **Source do OpenJDK — `src/hotspot/share/gc/g1/`** (github.com/openjdk/jdk), em particular `g1Policy.cpp`, `g1Analytics.cpp` e `g1CollectionSetChooser.cpp`, para quem quer verificar diretamente as afirmações da Seção 11 sobre o preditor real e a seleção de regiões por eficiência.
- **[GCEasy](https://gceasy.io)** e **[GCViewer](https://github.com/chewiebug/GCViewer)** — ferramentas de upload/visualização de GC logs, úteis para validar cruzado os números que o script da Seção 5.4 produz.

---

## Changelog da Reescrita

Reescrita completa do módulo aplicando o relatório de auditoria (`MODO = Auditar`, veredito `PRECISA REESCRITA`, `JDK_BASELINE = 25`).

- **Baseline do lab corrigido de "OpenJDK 21 LTS" para OpenJDK 25 LTS**, e todo o documento (comandos, flags, comentários) rebaselinado para o JDK 25. *(Severidade original: bloqueante.)*
- **Bug de percentil corrigido no script Python** (Seção 5.4): `sorted(data)[int(len(data)*0.99)]` sempre devolvia o máximo, não o p99, para amostras com menos de 100 pontos. Substituído por uma função `percentile()` com o método de rank correto (`math.ceil`), documentando o bug no próprio docstring. *(Severidade original: bloqueante.)*
- **Bug adicional encontrado durante a reescrita, fora da lista original do relatório: todo Mixed GC do G1 é logado como `Pause Young (Mixed) ...`, nunca como `Pause Mixed` isolado.** A regex original (`Pause (Young|Mixed|Full)`) classificava 100% dos Mixed GCs como Young, silenciosamente — o que quebrava exatamente a métrica central do módulo (Mixed GC p99) usada no war story e na Q2. Corrigido capturando o rótulo completo e classificando por substring (`classify_gc_type`). *(Encontrado nesta reescrita; tratado como bloqueante pelo mesmo critério da Camada 12 — espinha conceitual do módulo dependia deste dado.)*
- **Segundo bug adicional encontrado: a regex de `Old regions:` exigia um terceiro grupo entre parênteses que o formato real do log unificado do G1 não tem** (`Old regions: 50->55`, sem `(N)`, diferente de Eden/Survivor). Isso zerava `promo_rate` em toda amostra, silenciosamente. Corrigido tornando o terceiro grupo opcional, com um alerta de sanidade embutido no script quando `promo_rate` médio sai zero. *(Encontrado nesta reescrita; bloqueante pelo mesmo motivo do item anterior.)*
- **Propriedade Spring Boot inexistente corrigida**: `management.metrics.jvm.enabled=true` não existe; substituída por `management.metrics.enable.jvm=true`, com nota explicando que os binders de JVM já são autoconfigurados por padrão e a propriedade real serve para desabilitar seletivamente, não para "ligar". *(Severidade original: bloqueante.)*
- **Comando de async-profiler atualizado**: `./profiler.sh` (removido na série 3.0) substituído por `asprof`, com callout de versão explicando a mudança. *(Severidade original: bloqueante.)*
- **Tag de logging do Workload 2 corrigida**: `-Xlog:gc:file=gc.log` → `-Xlog:gc*:file=gc.log:...`, com uma Armadilha explicando que, sem o asterisco, as linhas de região (`Eden regions:`, `Old regions:`) não são emitidas e o script de análise reporta `promo_rate = 0` por um motivo diferente do bug de regex. *(Severidade original: bloqueante — quebrava o parser do próprio módulo silenciosamente.)*
- **War story rotulado** como "caso composto para fins didáticos, baseado em padrões recorrentes", e restruturado no formato sintoma → hipótese (descartada) → medição → causa raiz → cálculo → solução → resultado → lição metodológica; a aritmética interna do caso foi corrigida para fechar (arredondamento de `G1OldCSetRegionThresholdPercent` de 90 para 81 regiões reais, refletido no cálculo subsequente de `G1MixedGCCountTarget`). *(Severidade original: bloqueante — Protocolo de Veracidade, Camada 8.)*
- **Leitura adicional canônica de fonte primária ausente, corrigida**: adicionado `docs.oracle.com/en/java/javase/25/gctuning/` como leitura obrigatória, além de JEP 248, o livro de Beckwith (já na Anexo B do curso) e ponteiros diretos ao source do HotSpot (`g1Policy.cpp`, `g1Analytics.cpp`, `g1CollectionSetChooser.cpp`) para as afirmações da nova Seção 11 (Deep Dive). A citação original a uma talk específica de Kirk Pepperdine (evento e ano) foi removida por não ser verificável com confiança suficiente para o Protocolo de Veracidade — risco de repetir o padrão do item 24 da Lista de Caça ao Folclore (evento/ano de conferência inventado). *(Severidade original: bloqueante.)*
- **Gabarito Q4 recalculado**: os números originais (12 GCs/min vs. 3 GCs/min; overhead de 19% vs. 3%; throughput caindo ~19%) não fechavam com a própria fórmula do módulo. Refeito com constantes explícitas e consistentes (copy bandwidth 2.000 MB/s, overhead fixo 3 ms, alocação 400 MB/s): frequência sobe ~11,3× (de ~51 para ~571 GCs/min), mas overhead percentual sobe apenas de ~16,9% para ~19,0%, e throughput cai ~2,6% — um resultado qualitativamente diferente do original, com o insight explícito de que frequência de GC e impacto no throughput não são proporcionais. *(Severidade original: bloqueante.)*
- **Inconsistência de unidade GB resolvida na Q5**: o cálculo de IHOP usava "8.000 MB" para um heap de 8 GB enquanto o resto do módulo (inclusive a própria Q5-b) usava 8.192 MB (binário) para chegar a 2.048 regiões. Padronizado em GB binário em todo o documento, com a regra explícita na nova Seção 4.3. O item (a) foi também reformulado para não recomendar o teto teórico calculado (84%) como valor de produção, e sim para explicar por que a escolha real fica abaixo dele. *(Severidade original: bloqueante.)*
- **Diagrama ASCII do "triângulo" substituído por um diagrama Mermaid** (Seção 2.1) com três nós e arestas rotuladas pelo efeito mecânico de cada tensão — o ASCII original não renderizava um triângulo e não carregava informação que o texto ao lado já não desse. *(Severidade original: bloqueante — diagrama decorativo/quebrado, Camada 10, item 10.)*
- **Toda flag prescrita passou a vir com trade-off explícito**: nova tabela mestre na Seção 5.2 (uma linha por flag, com trade-off), referenciada — em vez de duplicada — pelas tabelas específicas de cada Workload na Seção 6.3, que explicam por que aquele valor específico foi escolhido para aquele perfil de carga. *(Importante — Camada 10, item 2.)*
- **Estrutura remontada para as 14 seções da Camada 6.** As quatro seções ausentes (Checklist Operacional, Deep Dive, Resumo Executivo, Próximo Módulo) foram escritas do zero; o conteúdo original foi redistribuído: "Modelo mental" → Fundamentos Conceituais + Base Teórica; "Mecânica interna" → Base Teórica + Funcionamento na JVM + Ferramentas; "Como observar"/"Como medir" → Ferramentas e Instrumentação + Metodologia Prática; "Tuning & decisões" → Metodologia Prática. *(Severidade original: bloqueante — 4/14 seções obrigatórias ausentes sem justificativa de N/A.)*
- **Objetivos de aprendizagem adicionados** no cabeçalho, e **três checkpoints intermediários com resposta** inseridos nas Seções 3, 4 e implícito no fluxo da Seção 6, distintos dos exercícios finais da Seção 12. *(Refinamento pedagógico solicitado.)*
- **Nova Seção 11 (Deep Dive)** cobrindo o preditor real do G1 (`TruncatedSeq`, recalibração por coleta), a seleção de regiões por eficiência no Mixed GC, e a nuance de `G1HeapWastePercent` limitando `G1MixedGCCountTarget` na prática — nenhum desses pontos é pré-requisito para o lab da Seção 7. *(Estrutural — seção antes ausente.)*
- **Callouts padronizados sem emoji** em todo o documento (`> **Armadilha:**`, `> **Insight:**`, `> **Fonte primária:**`, `> **Específico de versão:**`), substituindo os emojis usados no original (⚠️, 📚) inclusive dentro das mensagens de `print()` do script Python. *(Refinamento — Camada 9.)*
- **Pré-requisito adicionado**: Módulo 1.3.2 (Lendo GC Logs), porque o módulo depende diretamente de leitura e parsing de log G1 desde a Seção 3 e isso não estava declarado. *(Refinamento — Camada 7, item 3, espiral de pré-requisitos.)*
