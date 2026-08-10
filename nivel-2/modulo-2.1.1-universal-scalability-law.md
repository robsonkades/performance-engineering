# Módulo 2.1.1 — Universal Scalability Law: Modelando Escalabilidade com Dados Reais

> **Pré-requisitos:** módulos 1.1.1 (Metodologia), 1.1.2 (Estatística), 1.1.3 (Little's Law)
> **Tempo estimado:** 5 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas quando existirem.

### Objetivos de Aprendizagem

Ao final deste módulo, você será capaz de:

1. **Coletar** dados de throughput sob concorrência (`N`) crescente em regime open-loop, num range válido para ajuste da Universal Scalability Law (USL) — incluindo pontos na região regressiva.
2. **Ajustar** σ e κ a partir desses dados (via regressão polinomial manual ou `scipy.optimize.curve_fit`) e **validar** o ajuste via R² e a checagem de sanidade "máximo previsto ≥ máximo observado" (item 26 da Lista de Caça ao Folclore, Camada 12 do meta-prompt do curso).
3. **Calcular** `N_max` e `X_peak` a partir de σ e κ, e decidir se a ação corretiva de maior impacto é reduzir contenção (σ) ou reduzir coerência (κ).
4. **Diagnosticar**, a partir de um par (σ, κ) medido, se escalonamento horizontal ajuda, ajuda com retorno decrescente, ou ativamente piora o sistema — e traduzir esse diagnóstico numa recomendação de engenharia concreta.

---

## 1. Contexto e Motivação

### O problema de justificar hardware sem um modelo

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo ilustram a mecânica da USL desenvolvida neste módulo; não são medição de um sistema específico.

Um sistema de pagamentos processava 500 transações/segundo com 10 threads. A equipe de plataforma precisava justificar para o board um investimento em hardware para suportar 2.000 TPS durante o Black Friday. A pergunta óbvia: "se dobrarmos os servidores, dobramos o throughput?"

A equipe rodou testes com 20, 40, 80 e 160 threads. Os resultados:

**Tabela 2.1.1-1 — Eficiência de escalonamento observada**

| Threads | TPS medido | TPS esperado (linear) | Eficiência |
|---------|-----------|----------------------|------------|
| 10      | 500       | 500                  | 100%       |
| 20      | 920       | 1.000                | 92%        |
| 40      | 1.580     | 2.000                | 79%        |
| 80      | 2.100     | 4.000                | 52,5%      |
| 160     | 1.900     | 8.000                | 23,75%     |

Com 160 threads, o sistema ficou **mais lento** do que com 80. Dobrar os servidores custaria caro e poderia *degradar* o sistema ainda mais. Sem um modelo preditivo, é impossível saber onde está o pico de capacidade, e por quê o sistema regride além dele.

### Por que isso importa em produção

Toda decisão de escalonamento horizontal é uma aposta. Sem modelo, a aposta é cega:

- **Subescalonamento:** sistema colapsa no pico de carga (Black Friday, lançamento de produto).
- **Superescalonamento:** infraestrutura cara subutilizada — ou pior, ativa e degradando o sistema.
- **Incapacidade de diagnosticar:** throughput estagna e ninguém sabe se o gargalo é serialização, coordenação, I/O ou outra coisa.

**Universal Scalability Law (USL)**, formulada por Neil Gunther em 1993 e sistematizada em seu livro de 2007 (ver Seção 14), resolve isso. Com apenas 5–8 pontos de medição de throughput, ela estima dois coeficientes físicos que descrevem todo o comportamento de escalabilidade do sistema — inclusive onde o throughput atinge pico e quanto regride além dele.

### Sintomas de que você precisa de USL

- Throughput para de crescer antes do previsto, sem causa óbvia.
- Adicionar mais threads/pods/servidores piora a performance.
- A equipe argumenta sobre "basta escalar horizontalmente" sem dados que confirmem.
- Capacity planning baseado em "multiplicar os recursos atuais pelo fator de carga esperado".
- CPU em 40%, memória ok, latência estável — mas throughput estagnado. (Este último é o sintoma mais traiçoeiro: nenhuma métrica de saturação de recurso denuncia o problema, porque o gargalo é *coordenação*, não *capacidade* — ver Seção 4.2 e o Caso 2 da Seção 8.)

---

## 2. Fundamentos Conceituais

### 2.1 Escalabilidade — definição precisa

**Escalabilidade** é a capacidade de um sistema de aumentar seu throughput proporcionalmente ao aumento de recursos (threads, processos, nós). Escalabilidade **linear** significa que dobrar recursos dobra throughput — o ideal teórico que nenhum sistema real atinge.

**Throughput relativo (eficiência de escalabilidade):**
```
E(N) = X(N) / (N × X(1))

E(N) = 1,0: escalabilidade perfeita (linear)
E(N) > 1,0: super-linear (impossível em steady state — indica warm-up de cache)
E(N) < 1,0: sub-linear (sempre ocorre em sistemas reais)
E(N) decrescente com N crescente: regressão — adicionar recursos piora o sistema
```

### 2.2 A hierarquia de modelos de escalabilidade

**Escalabilidade linear (referência):** `X(N) = N × X(1)`. Impossível na prática.

**Lei de Amdahl (1967):** parte do trabalho é serial — não pode ser paralelizada. A fração serial `σ` limita o speedup máximo a `1/σ`, independentemente de quantos recursos você adicione.
```
X_Amdahl(N) = N / (1 + σ(N-1))
Speedup máximo (N → ∞) = 1/σ
```

**Universal Scalability Law (USL, Gunther 1993):** adiciona um segundo fator — **coerência** (custo de coordenação entre unidades paralelas). Com coerência suficiente, adicionar recursos *piora* o throughput (regressão).
```
X_USL(N) = N / (1 + σ(N-1) + κN(N-1))
```

A USL contém Amdahl como caso especial (κ = 0). Amdahl contém escalabilidade linear como caso especial (σ = 0).

> **Insight:** a notação σ/κ usada neste módulo é a do pacote R `usl` em versões ≤ 1.8.x (Seção 5.3). A notação original de Gunther, na fonte primária (Seção 14), é **α** (contenção) e **β** (coerência) — os símbolos diferem, o modelo é idêntico. Se você for ler Gunther diretamente ou usar `usl` ≥ 2.0.0 (que migra para `alpha`/`beta`/`gamma`), mapeie σ→α e κ→β.

### 2.3 Os dois coeficientes físicos

**σ (sigma) — Contenção / Serialização:**
- Representa a fração do trabalho que não pode ser paralelizada.
- Mecanismos: locks exclusivos, filas de banco, seções críticas, I/O serial.
- Efeito: throughput cresce sub-linearmente, mas continua crescendo.
- Analogia: um único caixa de banco que todos devem usar.

**κ (kappa) — Coerência / Crosstalk:**
- Representa o custo de coordenação entre unidades paralelas.
- Mecanismos: invalidação de cache L3 entre cores, protocolos de consenso distribuídos, gossip, sincronização de estado compartilhado.
- Efeito: throughput atinge pico e regride — o sistema fica mais lento com mais recursos.
- Analogia: cada caixa de banco deve verificar com todos os outros antes de qualquer transação.

**Checkpoint 1.** Por que κ multiplica `N(N-1)` e não apenas `N`, como σ?

<details>
<summary>Resposta</summary>

Cada par de unidades (threads, pods, nós) pode precisar coordenar entre si — com `N` unidades, há `N(N-1)` pares ordenados que trocam estado, invalidam cache ou aguardam uns aos outros. É um efeito **por par**, e o número de pares cresce quadraticamente com `N`. A contenção (σ), em contraste, é um custo **por unidade**: cada unidade individualmente gasta uma fração do seu tempo serializada, um efeito que cresce linearmente com `N`. Essa diferença de ordem — linear vs. quadrática — é a razão matemática pela qual só κ produz regressão: um termo `O(N)` no denominador satura o crescimento (Amdahl), mas nunca inverte a curva; um termo `O(N²)` eventualmente domina o numerador `O(N)` e derruba o throughput.

</details>

Não confunda `N(N-1)` — pares **ordenados** (A coordena com B, e B coordena com A, contados separadamente) — com `N(N-1)/2`, pares **não-ordenados**. A USL usa a primeira convenção; o coeficiente κ absorve esse fator de 2 na calibração, então a distinção não muda a mecânica do ajuste, mas explica por que κ tende a ser um número pequeno mesmo quando o custo de coordenação por par é significativo.

### 2.4 O ponto de capacidade máxima

O throughput máximo ocorre em `N_max`, após o qual adicionar recursos degrada o sistema:

```
N_max = sqrt((1 - σ) / κ)

Interpretação:
  σ = 0,05, κ = 0,01  → N_max = sqrt(0,95/0,01)  = 9,7 threads/pods
    Operar com 20 threads: o sistema já está em regressão
    Operar com 10 threads: próximo do ótimo

  σ = 0,05, κ = 0,001 → N_max = sqrt(0,95/0,001) = 30,8 threads/pods
    Reduzir κ por 10× aumenta N_max por ~3,2× (raiz quadrada da redução)
```

---

## 3. Base Teórica

### 3.1 A fórmula USL — derivação intuitiva

Imagine `N` trabalhadores compartilhando um arquivo:

```
Sem coordenação (σ = 0, κ = 0):
  N trabalhadores, cada um 100% produtivo → X(N) = N × X(1) (linear)

Com serialização (σ > 0, κ = 0):
  Fração σ do tempo: trabalhador espera o arquivo exclusivo
  Fração (1-σ) do tempo: trabalho paralelo
  Throughput ≈ X(1) × N × (1-σ) / (1 + σ(N-1))
  = Lei de Amdahl

Com coordenação adicional (κ > 0):
  Cada trabalhador verifica com todos os outros antes de agir
  N trabalhadores → N(N-1) verificações bilaterais
  Custo de verificação cresce como N² → termina dominando para N grande
  Throughput regride quando custo de verificação > ganho de paralelismo
```

### 3.2 A equação completa

$$X(N) = \frac{N}{1 + \sigma(N-1) + \kappa \cdot N \cdot (N-1)}$$

**Casos limite:**
```
κ = 0, σ = 0:  X(N) = N                        (linear perfeito)
κ = 0, σ > 0:  X(N) = N/(1+σ(N-1)) → 1/σ       (Amdahl)
κ > 0:         X(N) → 0 para N → ∞              (regressão garantida)
```

**Ponto de pico:**
```
dX/dN = 0 → N_max = sqrt((1-σ)/κ)
X_peak = X(1) × N_max / (1 + σ(N_max - 1) + κ·N_max·(N_max - 1))
```

**Checkpoint 2.** Se κ = 0, a que a USL se reduz?

<details>
<summary>Resposta</summary>

À Lei de Amdahl: `X(N) = N / (1 + σ(N-1))`, com speedup máximo `1/σ` quando `N → ∞`. Sem o termo `κN(N-1)`, o denominador cresce apenas linearmente com `N`, então o throughput satura assintoticamente — cresce cada vez mais devagar, mas nunca diminui. Regressão exige `κ > 0`.

</details>

**Figura 2.1.1-1 — As três curvas de escalabilidade sobrepostas**

O diagrama abaixo usa σ = 0,05 e κ = 0,008 (os valores do Exercício 1, Seção 12) para tornar as três curvas comparáveis num mesmo eixo. `X_norm(N) = X(N)/X(1)` no eixo vertical; `N` no eixo horizontal. `N_max ≈ 10,9` está marcado.

```
X_norm(N)
  20 |                                                         Linear
     |                                                    _.·'
  18 |                                               _.·''
     |                                          _.·''
  16 |                                     _.·''
     |                                _.·''
  14 |                           _.·''
     |                      _.·''
  12 |                 _.·''
     |            _.·''                                    Amdahl (σ=0,05, κ=0)
  10 |       _.·''                                    ..-----------------
     |   _.·'                                .....----
   8 |·''                            ....----
     |                        ....---·
   6 |                  ...---
     |             ..--·
   4 |        _,--·⋆·-,__                                    USL (σ=0,05, κ=0,008)
     |    _,-··'  N_max  ``--..__
   2 |,-··'      ≈10,9           ``--..._____
     |                                        ``--...________
   0 +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+--> N
     0   2   4   6   8  10  12  14  16  18  20  22  24  26  28  30

Legenda: ⋆ marca X_peak ≈ 4,62 em N_max ≈ 10,9 (ver Exercício 1 para a conta completa)
```

> **Armadilha:** as três curvas partem do mesmo ponto (N=1, X_norm=1) e são visualmente próximas para N pequeno — a diferença só fica óbvia quando você tem pontos além de N≈8. É exatamente por isso que o Anti-pattern 1 (Seção 9) é perigoso: coletar dados só na região onde as três curvas ainda se parecem produz um ajuste que não consegue distinguir Amdahl de USL.

### 3.3 Estimação de σ e κ — regressão polinomial

Dado um conjunto de pares `(N_i, X_i)` medidos, σ e κ são estimados via mínimos quadrados. A técnica clássica de Gunther **lineariza** a equação antes de ajustar.

**Linearização:** definindo `y = N / X_norm(N)`, onde `X_norm = X/X(1)`:

```
y = N/X_norm = 1 + σ(N-1) + κN(N-1)
  = (1-σ) + (σ-κ)N + κN²

Isso é y = a + bN + cN² com:
  a = 1 - σ  → σ = 1 - a
  b = σ - κ  → κ = σ - b = (1-a) - b
  c = κ      (confirmação independente)
```

Como `a`, `b` e `c` são três parâmetros livres ajustados independentemente a dados ruidosos, as duas estimativas de κ (via `c` diretamente, e via `σ - b`) raramente coincidem de forma exata — a diferença entre elas é uma medida honesta da qualidade do ajuste, não um erro de aritmética. Este módulo usa `c` como a estimativa de κ, seguindo a mesma convenção do Exemplo da Seção 3.4.

> **Armadilha:** essa linearização pondera os erros de forma desigual. Como `y = N/X_norm`, um erro relativo constante em `X_norm` produz um erro absoluto em `y` que cresce com `N` — pontos de `N` grande dominam a soma de quadrados de `y` desproporcionalmente. Em datasets com range amplo de N (por exemplo, N de 1 a 160, fator 160×), isso pode produzir `σ` negativo mesmo quando os dados são fisicamente plausíveis, simplesmente porque o ponto de maior N "puxa" o ajuste. A regressão não-linear direta sobre `X_norm` (Seção 5.2, via `scipy.optimize.curve_fit`) não sofre desse viés e é o método preferido em produção; a linearização é ensinada aqui porque é a única viável a mão e ilustra a estrutura do modelo.

**Validação do ajuste:**

```python
residuals = X_norm - usl(N_vals, sigma, kappa)
r_squared = 1 - sum(r**2 for r in residuals) / sum((x - mean(X_norm))**2 for x in X_norm)

# R² < 0.95: ajuste ruim → dados com ruído ou modelo não se aplica
# c < 0: κ inválido → dados insuficientes na região regressiva
# a < 0: σ inválido → dados de warm-up contaminando a medição, ou range de N
#        excessivamente amplo distorcendo a linearização (ver Armadilha acima)
```

### 3.4 Exemplo numérico completo

Dados normalizados (X(1) = 500 TPS):

**Tabela 2.1.1-2 — Dataset de ajuste**

| N  | X_medido | X_norm | y = N/X_norm |
|----|----------|--------|--------------|
| 1  | 500      | 1,000  | 1,000        |
| 2  | 920      | 1,840  | 1,087        |
| 4  | 1.580    | 3,160  | 1,266        |
| 8  | 2.100    | 4,200  | 1,905        |
| 16 | 1.900    | 3,800  | 4,211        |

Regressão quadrática `y = a + bN + cN²` por mínimos quadrados sobre os cinco pontos acima:

```
a ≈ 0,967  → σ = 1 - 0,967 = 0,033
b ≈ 0,032
c ≈ 0,0107 → κ = 0,0107 (usado como estimativa de κ)

N_max = sqrt((1 - 0,033) / 0,0107) = sqrt(90,4) ≈ 9,5 → pico entre 8 e 16 threads
X_peak = X(1) × usl(9,5; 0,033; 0,0107) ≈ 500 × 4,43 ≈ 2.215 TPS
```

> **Insight:** `N_max ≈ 9,5` cai exatamente onde a própria tabela sugere — entre o ponto de N=8 (X_norm=4,2, ainda subindo) e N=16 (X_norm=3,8, já caindo). Essa é a checagem de sanidade do item 26 da Lista de Caça ao Folclore: **o máximo previsto pelo modelo tem de ser compatível com o formato dos dados observados**. Um `N_max` de, digamos, 3 ou 4 contradiria a tabela — ela mostra throughput normalizado ainda subindo de N=4 (3,16) para N=8 (4,2). Um ajuste que produzisse isso estaria simplesmente errado, não importa quão limpa pareça a aritmética.

**Conferindo o ajuste contra os dados originais:**

**Tabela 2.1.1-3 — Ajuste vs. medido**

| N | X_norm medido | X_norm previsto (σ=0,033, κ=0,0107) | Erro |
|---|---|---|---|
| 1 | 1,000 | 1,000 | 0% |
| 2 | 1,840 | 1,897 | +3,1% |
| 4 | 3,160 | 3,259 | +3,1% |
| 8 | 4,200 | 4,371 | +4,1% |
| 16 | 3,800 | 3,938 | +3,6% |

R² ≈ 0,99 sobre esses resíduos — um ajuste de boa qualidade, com erro sistemático pequeno e na mesma direção (o modelo superestima ligeiramente em todos os pontos intermediários), consistente com ruído de medição, não com um modelo mal especificado.

**Com 80 threads:**
```
X_norm(80) = 80 / (1 + 0,033×79 + 0,0107×80×79)
           = 80 / (1 + 2,607 + 67,624)
           = 80 / 71,231 ≈ 1,123

X(80) = 500 × 1,123 ≈ 562 TPS
```

Com 80 threads o sistema entrega **562 TPS** — pior que com apenas 2 threads (920 TPS) e quase idêntico ao baseline de 1 thread (500 TPS), apesar de consumir 80× mais recursos de concorrência. O κ de 0,0107, embora numericamente pequeno, já é suficiente para essa regressão severa porque o termo `κN(N-1)` cresce quadraticamente: em N=80, ele vale 67,6 — mais de 60× o termo de contenção `σ(N-1)` no mesmo ponto (2,6).

### 3.5 Relação com Little's Law

```
Little's Law: L = λ × W (usuários no sistema = throughput × tempo de resposta)
USL: X(N) = throughput sob N unidades de concorrência

Combinação:
  Região linear (N < N_max): X(N) cresce → com mesma fila L, W diminui
  Região de saturação (N = N_max): X é máximo → W é mínimo dado L
  Região regressiva (N > N_max): X(N) decresce → com mesma λ, L cresce (filas crescem)

O colapso de performance ocorre quando N > N_max:
  λ constante, X(N) decrescente → L = λ/X(N) cresce → fila infla → p99 explode
```

> **Insight:** este acoplamento explica por que a regressão de throughput da USL costuma ser **subestimada** em produção quando você olha só para o throughput agregado. Uma queda de 30% no throughput normalizado (a diferença entre operar em `N_max` e em `2×N_max`, ver Exercício 1) pode corresponder a um aumento de p99 muito maior que 30% — porque a fila que se forma além de `N_max` cresce sem limite superior enquanto a taxa de chegada exceder a capacidade, e o p99 é dominado pela cauda dessa fila, não pela média. Ao investigar um incidente, meça throughput **e** p99 juntos: o segundo costuma se mover primeiro e mais dramaticamente.

---

## 4. Funcionamento na JVM

### 4.1 Fontes de σ em aplicações Java

**`synchronized` e `ReentrantLock` em hot paths:**
```java
// Alto σ: lock global compartilhado por todos os threads
private static final Object LOCK = new Object();
private static long counter = 0;

public void increment() {
    synchronized (LOCK) {  // serializa todos os threads
        counter++;          // apenas 1 thread por vez → σ alto
    }
}

// Baixo σ: LongAdder usa cells por thread (N threads, N cells)
private static final LongAdder counter = new LongAdder();
public void increment() {
    counter.increment();  // cada thread tem sua cell → sem serialização
}
```

**Connection pool como gargalo serial:**
```
Pool com 10 conexões servindo 200 threads:
  10 conexões → somente 10 threads executando DB work simultaneamente
  190 threads esperando na fila do pool → σ efetivo ≈ 0,95!

  USL com pool subdimensionado:
    σ ≈ (N_threads − pool_size) / N_threads
    κ ≈ lock_contention_no_pool
```

**Checkpoint 3.** Com 10 conexões e 200 threads, qual σ efetivo?

<details>
<summary>Resposta</summary>

`σ ≈ (200 − 10) / 200 = 0,95`. A fração de threads que fica esperando na fila do pool (190 de 200) é a fração do trabalho que está, na prática, serializada — cada thread adicional além das 10 conexões disponíveis não contribui trabalho paralelo, apenas aumenta a fila. Note a direção: quanto **maior** o déficit entre threads e conexões, **maior** σ; a fórmula errada `pool_size / thread_count` (10/200 = 0,05) inverteria essa relação e sugeriria — incorretamente — que o pool está quase sem contenção.

</details>

**GC Stop-the-World como serialização global:**
```
Durante GC STW: TODAS as threads param (σ = 1 durante a pausa)
  G1 com pausa de 100ms a cada 1s: σ_GC ≈ 0,1 (10% do tempo em STW)

  Impacto no USL:
    σ_efetivo = σ_código + σ_GC
    Se σ_GC = 0,1: mesmo código perfeitamente paralelo → speedup máximo = 10×
```

### 4.2 Fontes de κ em aplicações Java

**False sharing (invalidação de cache line):**
```java
// κ alto: dois contadores na mesma cache line
class BadCounters {
    volatile long a = 0;  // offset 16 (após o header de 12 ou 16 bytes)
    volatile long b = 0;  // offset 24 — mesma cache line de 64 bytes!
}
// Thread 0 escreve a → invalida a linha em todos os cores → Thread 1 precisa recarregar
// Custo de coordenação: proporcional a N(N-1) pares de threads que escrevem
// → contribui para κ
```

Isolar cada campo em sua própria cache line com `@Contended` funciona — mas não como um simples import. `jdk.internal.vm.annotation.Contended` está dentro do módulo `java.base`, e não é exportado ao unnamed module desde a introdução do sistema de módulos (JDK 9). Dois requisitos, ambos necessários:

```java
package com.example.usl;

import jdk.internal.vm.annotation.Contended;

// κ baixo: @Contended isola cada campo em sua cache line
class GoodCounters {
    @Contended volatile long a = 0;
    @Contended volatile long b = 0;
}
```

```bash
# 1) Compilar: expor o pacote interno ao seu módulo (ou ao unnamed module)
javac --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED \
      -d out com/example/usl/GoodCounters.java

# 2) Executar: repetir o --add-exports E desabilitar a restrição de escopo,
#    porque RestrictContended tem default `true` no baseline (JDK 25) — com
#    ele ligado, a JVM ignora silenciosamente @Contended em classes fora de
#    java.base, mesmo com a anotação compilada e presente no bytecode.
java --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED \
     -XX:-RestrictContended \
     -cp out com.example.usl.Main
```

> **Armadilha:** sem os três elementos — `--add-exports` na compilação, `--add-exports` na execução, e `-XX:-RestrictContended` — o código **compila e roda sem nenhum erro ou aviso**, e a anotação é simplesmente ignorada. É o padrão do item 25 da Lista de Caça ao Folclore (flag/anotação aceita em silêncio): você mede, não vê melhora, e conclui — errado — que `@Contended` "não ajudou nesse caso".

**Alternativa portátil, sem depender de API interna:** o padding manual entre os campos, à custa de mais memória e mais verbosidade:

```java
class ManuallyPaddedCounters {
    volatile long a = 0;
    long p1, p2, p3, p4, p5, p6, p7; // 56 bytes de padding entre 'a' e 'b'
    volatile long b = 0;
}
```

O HotSpot pode reordenar campos para compactação; para garantir a separação em builds onde isso importa de verdade, o padrão usado por bibliotecas como o LMAX Disruptor isola os campos em classes separadas por herança (cada nível de herança tem seus próprios campos, dispostos em ordem antes da subclasse) em vez de campos irmãos na mesma classe. `@Contended` com os dois flags acima é mais simples e é o que o próprio JDK usa internamente — inclusive dentro de `LongAdder`, como a Seção 7 mostra.

**Microserviços com estado compartilhado:**
```
N pods consultando Redis para feature flags a cada request:
  N pods × requests/s = N × λ queries ao Redis
  Redis tem throughput fixo de R queries/s

  Cada pod adicionado: aumenta carga no Redis shared state
  Custo de coordenação: cresce com N → contribui para κ

  Fix: cache local com TTL (Caffeine) → κ cai dramaticamente
       USL: κ_antes → κ_depois muito menor → N_max aumenta várias vezes
```

**JIT compilation durante warm-up:**
```
Durante os primeiros 60-120s:
  JIT compilando hot methods → overhead de CPU compartilhado
  Tier 0 → Tier 3/4: recompilações causam "jank" (latência irregular)
  Threads competindo por compilação de métodos → σ e κ artificialmente altos

Protocolo: descartar completamente dados dos primeiros 120s antes de coletar para USL
```

### 4.3 Medindo σ e κ via métricas JVM

```bash
# σ: medir tempo bloqueado em locks
jcmd <pid> Thread.print | grep "BLOCKED" | wc -l
# Se N threads e K estão BLOCKED: σ ≈ K/N

# κ: medir cache misses de L3 (hardware counter via async-profiler)
./asprof -e LLC-load-misses -d 30 <pid>
# Alto LLC-load-miss rate com N threads > 1 → suspeita de false sharing (κ)

# GC STW como σ:
java -Xlog:gc*:file=gc.log:time,uptime -jar app.jar
grep "Pause" gc.log | awk '{sum += $NF} END {print "Total STW:", sum, "ms"}'
# STW total / elapsed time = σ_GC
```

> **Armadilha:** `jcmd <pid> Thread.print` (e `jstack`) **não listam virtual threads** — a contagem de `BLOCKED` acima só é válida quando a carga que você está caracterizando roda em platform threads, como no laboratório da Seção 7 (`Executors.newFixedThreadPool`). Se a aplicação sob medição usa virtual threads, use `jcmd <pid> Thread.dump_to_file -format=json` para obter o dump completo, incluindo as virtuais.

---

## 5. Ferramentas e Instrumentação

### 5.1 Coleta de dados — protocolo correto

```bash
#!/bin/bash
# usl-collect.sh — coleta throughput por nível de concorrência

APP_URL="http://localhost:8080/api/endpoint"
OUTPUT="usl_data.csv"
echo "N,TPS" > "$OUTPUT"

for N in 1 2 4 8 16 32 64; do
    echo "=== Testando N=$N ==="

    # k6 com open-loop (arrival rate) — evita coordinated omission
    RESULT_LINE=$(k6 run \
        --env VUS="$N" \
        --env RATE=$((N * 50)) \
        --env APP_URL="$APP_URL" \
        - << 'EOF'
import http from 'k6/http';
export const options = {
    scenarios: {
        test: {
            executor: 'constant-arrival-rate',
            rate: parseInt(__ENV.RATE),
            timeUnit: '1s',
            duration: '90s',     // 30s warm-up + 60s medição
            preAllocatedVUs: parseInt(__ENV.VUS) * 2,
            maxVUs: parseInt(__ENV.VUS) * 4,
        },
    },
};
export default function() { http.get(__ENV.APP_URL); }
EOF
        2>&1)

    # Extrai http_reqs (total de requisições concluídas) da saída resumida do k6.
    # k6 >= 0.45 imprime "http_reqs......: <total> <taxa>/s" — extraímos o total
    # e dividimos pela janela de medição (60s, após descartar os 30s de warm-up).
    TOTAL_REQS=$(echo "$RESULT_LINE" | grep "http_reqs" | grep -oE '[0-9]+' | head -1)

    # Asserção de sanidade (item 27 da Lista de Caça ao Folclore): aborta em vez
    # de gravar um "0" silencioso se a extração não casar com o formato esperado.
    if [ -z "$TOTAL_REQS" ] || [ "$TOTAL_REQS" -eq 0 ]; then
        echo "ERRO: não foi possível extrair http_reqs da saída do k6 para N=$N" >&2
        echo "$RESULT_LINE" >&2
        exit 1
    fi

    TPS=$(echo "scale=2; $TOTAL_REQS / 60" | bc)
    echo "$N,$TPS" >> "$OUTPUT"
    sleep 10  # cooldown entre testes
done

echo "Dados coletados em $OUTPUT"
```

> **Armadilha:** o formato de saída resumida do k6 mudou entre versões maiores — confira contra a sua versão instalada (`k6 version`) antes de confiar num `grep`/`awk` fixo, e sempre inclua uma asserção de sanidade como a acima. Um `grep` que não casa e devolve vazio é indistinguível, sem essa checagem, de "0 TPS medido" — e um script que segue adiante depois disso produz um dataset silenciosamente corrompido.

### 5.2 Ajuste USL — Python

```python
#!/usr/bin/env python3
# usl_fit.py
# Requer: numpy, scipy, matplotlib (testado com Python 3.12+, scipy 1.13+)

import csv
import numpy as np
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt

def load_data(filename):
    data = []
    with open(filename) as f:
        reader = csv.DictReader(f)
        for row in reader:
            data.append((int(row['N']), float(row['TPS'])))
    return data

def usl(N, sigma, kappa):
    return N / (1 + sigma * (N - 1) + kappa * N * (N - 1))

def fit_usl(data):
    N_vals = np.array([d[0] for d in data], dtype=float)
    X_vals = np.array([d[1] for d in data], dtype=float)
    X_norm = X_vals / X_vals[0]  # normalizar pelo baseline N=1

    # Ajuste não-linear direto sobre X_norm — não sofre do viés de ponderação
    # da linearização manual da Seção 3.3 (ver Armadilha daquela seção).
    popt, pcov = curve_fit(
        usl, N_vals, X_norm,
        p0=[0.1, 0.01],
        bounds=([0, 0], [1, 1])
    )
    sigma, kappa = popt
    std_errors = np.sqrt(np.diag(pcov))

    residuals = X_norm - usl(N_vals, sigma, kappa)
    ss_res = np.sum(residuals ** 2)
    ss_tot = np.sum((X_norm - np.mean(X_norm)) ** 2)
    r_squared = 1 - (ss_res / ss_tot)

    return sigma, kappa, std_errors, r_squared, N_vals, X_vals, X_norm

def report(sigma, kappa, std_errors, r_squared, X_baseline, N_vals, X_norm):
    print(f"\n{'='*50}")
    print("USL FIT RESULTS")
    print(f"{'='*50}")
    print(f"sigma (contenção) = {sigma:.5f} +/- {std_errors[0]:.5f}")
    print(f"kappa (coerência) = {kappa:.6f} +/- {std_errors[1]:.6f}")
    print(f"R^2               = {r_squared:.4f}")

    if r_squared < 0.95:
        print("AVISO: R^2 < 0.95 — ajuste ruim. Verifique qualidade dos dados.")

    if kappa > 0:
        N_max = np.sqrt((1 - sigma) / kappa)
        X_peak = usl(N_max, sigma, kappa) * X_baseline
        print(f"\nN_max          = {N_max:.1f} unidades")
        print(f"X_peak         = {X_peak:,.0f} TPS (throughput máximo)")

        # Gate de sanidade (item 26 da Camada 12): o pico previsto não pode
        # ser menor que o máximo já observado nos dados.
        observed_max = max(usl(n, sigma, kappa) for n in N_vals) * X_baseline
        if X_peak < max(X_norm) * X_baseline:
            print("ERRO DE SANIDADE: X_peak previsto é MENOR que um ponto medido.")
            print("O ajuste é inválido — não use estes coeficientes.")

        if sigma < 0.05 and kappa < 0.005:
            print("\nSistema bem projetado — escala bem")
        elif sigma > 0.1 and kappa > 0.01:
            print("\nAmbos altos: redesign arquitetural necessário")
        elif sigma > 0.1:
            print("\nsigma alto: gargalo de serialização → investigar locks e I/O serial")
        elif kappa > 0.01:
            print("\nkappa alto: gargalo de coordenação → investigar false sharing e estado compartilhado")
    else:
        max_speedup = 1 / sigma if sigma > 0 else float('inf')
        print("\nkappa ~ 0: modelo Amdahl (sem regressão)")
        print(f"Speedup máximo = {max_speedup:.1f}x (limitado por sigma)")

def plot(sigma, kappa, N_vals, X_vals):
    N_range = np.linspace(1, max(N_vals) * 1.5, 300)
    X_fitted = usl(N_range, sigma, kappa) * X_vals[0]
    N_max = np.sqrt((1 - sigma) / kappa) if kappa > 0 else None

    plt.figure(figsize=(10, 6))
    plt.plot(N_vals, X_vals, 'o', markersize=8, label='Medido')
    plt.plot(N_range, X_fitted, '-', label=f'USL (sigma={sigma:.3f}, kappa={kappa:.4f})')
    if N_max:
        plt.axvline(N_max, color='red', linestyle='--', alpha=0.7,
                    label=f'N_max = {N_max:.1f}')
    plt.xlabel('Concorrência N (threads/pods)')
    plt.ylabel('Throughput (TPS)')
    plt.title('Universal Scalability Law — Ajuste')
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig('usl_plot.png', dpi=150)
    print("\nGráfico salvo em usl_plot.png")

if __name__ == '__main__':
    data = load_data('usl_data.csv')
    sigma, kappa, std_errors, r_squared, N_vals, X_vals, X_norm = fit_usl(data)
    report(sigma, kappa, std_errors, r_squared, X_vals[0], N_vals, X_norm)
    plot(sigma, kappa, N_vals, X_vals)
```

### 5.3 Ajuste alternativo — R (para análise estatística)

> **Específico de versão:** o código abaixo usa a nomenclatura `sigma`/`kappa` do pacote CRAN `usl`, válida até a **versão 1.8.x**. A partir da **versão 2.0.0**, o pacote migra a nomenclatura de saída para `alpha`/`beta`/`gamma`, seguindo a notação original de Gunther (ver Insight da Seção 2.2). `[verificar: número exato da versão do CRAN instalada com packageVersion("usl") antes de interpretar a saída]`.

```r
# Instalar: install.packages("usl")
library(usl)
packageVersion("usl")  # confirme qual nomenclatura de saída esperar

data <- data.frame(
  load = c(1, 2, 4, 8, 16, 32),
  throughput = c(500, 920, 1580, 2100, 1900, 1200)
)

model <- usl(throughput ~ load, data)
summary(model)
# Saída (usl <= 1.8.x): sigma, kappa, N_max, R²
# Saída (usl >= 2.0.0): alpha, beta, gamma, N_max, R² — mesma matemática, símbolos diferentes

plot(model, main = "USL Fit")
scalability(model, c(64, 128))  # projetar para N=64 e N=128
```

### 5.4 Overhead das ferramentas

**Tabela 2.1.1-4 — Custo de instrumentação**

| Ferramenta | Overhead | Uso |
|------------|----------|-----|
| k6 (coletor) | Mínimo (máquina separada) | Coleta de dados |
| scipy.optimize | Zero (análise offline) | Ajuste e projeção |
| `perf stat` (coleta CPU) | < 1% | Diagnóstico de σ/κ |
| async-profiler (cache misses) | 1–3% | Diagnóstico de κ |

---

## 6. Metodologia Prática

### 6.1 Protocolo completo de análise USL

```
Fase 1 — Definir o escopo de medição (30 min):
  1. Identificar a "unidade de N": thread, pod, processo, ou conexão?
  2. Identificar a métrica de throughput: TPS, RPS, operações/s
  3. Definir o range de N: de 1 até pelo menos 2× o N_max estimado
  4. Confirmar ambiente controlado: máquina dedicada, CPU pinning se possível

Fase 2 — Coletar dados (2–4 horas):
  Para cada N em {1, 2, 4, 8, 16, 32, 64, ...}:
    1. Iniciar aplicação com N configurado
    2. Warm-up: 60–120s com carga moderada (descartar)
    3. Coleta: 60s de carga open-loop, registrar throughput médio
    4. Cooldown: 10–30s antes do próximo N
  Mínimo 6 pontos de dados, ideal 8–10
  Incluir pontos na região regressiva (além do pico)

Fase 3 — Ajustar e validar (30 min):
  1. Normalizar: X_norm = X(N) / X(1)
  2. Ajustar: curve_fit(usl, N_vals, X_norm)
  3. Verificar R² > 0,95 (qualidade do ajuste)
  4. Verificar σ, κ ≥ 0 (parâmetros físicos válidos)
  5. Verificar sanidade: X_peak previsto ≥ máximo X_norm observado
  6. Plotar: dados medidos vs. curva ajustada

Fase 4 — Interpretar e agir (30 min):
  1. Calcular N_max e X_peak
  2. Diagnosticar por tabela σ/κ (ver Seção 6.2)
  3. Projetar para N_target desejado
  4. Identificar ação de maior impacto (reduzir σ vs. κ)
```

### 6.2 Tabela de diagnóstico por coeficiente

**Tabela 2.1.1-5 — Matriz de decisão**

| σ | κ | Diagnóstico | Ação imediata | Ação estratégica |
|---|---|-------------|---------------|-----------------|
| < 0,05 | < 0,005 | Bem projetado | Continuar escalando | Monitorar κ conforme N cresce |
| > 0,10 | < 0,005 | Serialização dominante | Identificar o lock/I/O serial | Lock striping, lock-free, async I/O |
| < 0,05 | > 0,010 | Coordenação dominante | Reduzir estado compartilhado | Share-nothing, sharding, cache local |
| > 0,10 | > 0,010 | Ambos — sistêmico | Parar escalonamento horizontal | Redesign arquitetural |

**Mapeamento σ → mecanismo Java:**
- `synchronized` em hot path: `σ ≈ lock_hold_time / total_time`
- Connection pool subdimensionado: `σ ≈ (N_threads - pool_size) / N_threads`
- I/O bloqueante em thread único: `σ ≈ io_time / total_time`
- GC STW: `σ_GC ≈ total_pause_ms / elapsed_ms`

**Mapeamento κ → mecanismo Java:**
- False sharing em cache lines: cresce com o número de pares de threads que escrevem em campos vizinhos
- Estado compartilhado em Redis/DB consultado a cada request: cresce com `N × latência_do_recurso_compartilhado`
- Gossip/heartbeat protocols: cresce com o número de pares de nós que trocam estado

**Checkpoint 4.** Com σ = 0,15 e κ = 0,001, qual ação tem maior impacto no throughput, entre reduzir σ e reduzir κ?

<details>
<summary>Resposta</summary>

Reduzir σ. Compare os dois termos do denominador em, digamos, N=20: `σ(N-1) = 0,15×19 = 2,85`, enquanto `κN(N-1) = 0,001×20×19 = 0,38`. O termo de contenção domina por um fator de ~7,5× nessa faixa de N — é ele que está limitando o throughput agora. κ só passaria a dominar em N muito maior (`N_max = sqrt(0,85/0,001) ≈ 29,2`, então o efeito de regressão só fica visualmente forte bem depois de N=20). A regra geral: quando `σ >> κ×N` na faixa de operação atual, ataque σ primeiro — otimizar κ nesse regime produz ganho quase imperceptível.

</details>

---

## 7. Hands-on / Laboratório

### Cenário

Medir, ajustar e interpretar a USL de uma aplicação Java com diferentes graus de contenção e coerência. Comparar três implementações de contador concorrente e verificar que os coeficientes refletem os mecanismos físicos. Ambiente: OpenJDK 25 (Temurin ou equivalente), Linux x86-64, 8+ cores, sem outras cargas competindo por CPU. Tempo esperado de execução completa: ~20 minutos.

### ❌ Implementação com alto σ e κ (synchronized global)

```java
package com.example.usl;

import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

// Implementação 1: lock global — alto σ (serialização) e algum κ (cache invalidation do monitor)
public class ContentiousCounter {
    private static final Object LOCK = new Object();
    private static long counter = 0;

    public static void increment() {
        synchronized (LOCK) {
            // Todos os N threads serializam aqui
            // σ ≈ tempo_em_lock / tempo_total
            // Com N threads: tempo de espera ≈ (N-1) × hold_time → σ cresce com N
            counter++;
        }
    }

    public static long getCount() {
        synchronized (LOCK) { return counter; }
    }
}

// Benchmark de throughput por N:
public class USLBenchmark {
    public static long measureThroughput(int N, int opsPerThread, Runnable op)
            throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(N);
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(N);

        for (int t = 0; t < N; t++) {
            pool.submit(() -> {
                try {
                    start.await();
                    for (int i = 0; i < opsPerThread; i++) op.run();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    done.countDown();
                }
            });
        }

        long startNs = System.nanoTime();
        start.countDown();
        done.await();
        long elapsed = System.nanoTime() - startNs;

        pool.shutdown();
        return (long) ((double) (N * opsPerThread) / (elapsed / 1e9));
    }
}
```

**Ordem de grandeza esperada (synchronized global) — execute o lab para obter os seus números:**
```
N=1:   ordem de 10^8 ops/s
N=2:   já regressivo — bem abaixo de 2× N=1
N=4:   segue caindo
N=8:   caindo mais
N=16:  ordem de grandeza abaixo de N=1, apesar de 16× mais threads

USL fit esperado: σ alto (0,3–0,6), κ alto (0,03–0,15), N_max baixo (1–3)
```

### ✅ Implementação com baixo σ e κ mínimo (LongAdder)

```java
package com.example.usl;

// Implementação 2: LongAdder — baixíssimo σ (cada thread tem sua cell)
//                              e κ mínimo (não há invalidação de linha compartilhada)
public class LowContentionCounter {
    // LongAdder usa, internamente, células @Contended (uma por thread, sob
    // contenção). Isso funciona sem os flags da Seção 4.2 porque a classe
    // vive dentro de java.base — RestrictContended só restringe @Contended
    // fora do bootclasspath, exatamente o caso do seu próprio código.
    private static final LongAdder counter = new LongAdder();

    public static void increment() {
        // Cada thread escreve em sua própria cell (não compartilhada)
        // Sem falsa partilha, sem CAS contention
        counter.increment();
    }

    public static long getCount() {
        return counter.sum();  // varre todas as cells — apenas para leitura
    }
}

// Implementação 3: AtomicLong — baixo σ mas κ moderado (CAS contention)
public class AtomicCounter {
    private static final AtomicLong counter = new AtomicLong(0);

    public static void increment() {
        // CAS: sem lock, mas com retries quando contention alta
        // σ ≈ baixo (não há serialização estrita)
        // κ ≈ moderado (CAS retries crescem com N — custo de coerência)
        counter.incrementAndGet();
    }
}
```

### Script de coleta e análise

```bash
#!/bin/bash
# run_usl_lab.sh
# JDK 25; sem "-server" — irrelevante desde que a JVM de 64 bits só tem o
# compilador "server" (o flag é aceito como no-op, mas não faz nada no baseline).

javac -d out com/example/usl/*.java

echo "=== Testando ContentiousCounter (synchronized) ==="
echo "N,TPS" > contention_data.csv
for N in 1 2 4 8 16 32; do
    # 3 rodadas, pegar mediana
    r1=$(java -Xms512m -Xmx512m -cp out com.example.usl.Main "$N" synchronized 2>/dev/null)
    r2=$(java -Xms512m -Xmx512m -cp out com.example.usl.Main "$N" synchronized 2>/dev/null)
    r3=$(java -Xms512m -Xmx512m -cp out com.example.usl.Main "$N" synchronized 2>/dev/null)
    median=$(printf '%s\n%s\n%s\n' "$r1" "$r2" "$r3" | sort -n | sed -n '2p')
    echo "$N,$median" >> contention_data.csv
    echo "N=$N: $median TPS"
done

echo ""
echo "=== Testando LongAdder ==="
echo "N,TPS" > adder_data.csv
for N in 1 2 4 8 16 32 64; do
    r1=$(java -Xms512m -Xmx512m -cp out com.example.usl.Main "$N" adder 2>/dev/null)
    r2=$(java -Xms512m -Xmx512m -cp out com.example.usl.Main "$N" adder 2>/dev/null)
    r3=$(java -Xms512m -Xmx512m -cp out com.example.usl.Main "$N" adder 2>/dev/null)
    median=$(printf '%s\n%s\n%s\n' "$r1" "$r2" "$r3" | sort -n | sed -n '2p')
    echo "$N,$median" >> adder_data.csv
    echo "N=$N: $median TPS"
done

echo ""
echo "=== Ajustando USL ==="
python3 usl_fit.py contention_data.csv
python3 usl_fit.py adder_data.csv
```

### Análise comparativa esperada

**Critério de sucesso mensurável:** o laboratório é bem-sucedido se (a) `ContentiousCounter` produz `N_max` de uma dígito e R² > 0,90, e (b) `LongAdder` produz σ e κ pelo menos uma ordem de grandeza menores que `ContentiousCounter` no mesmo hardware. Os valores absolutos variam por CPU; a **ordem relativa** entre as três implementações é o que valida o experimento.

**Tabela 2.1.1-6 — Ordem de grandeza esperada por implementação**

| Implementação | σ esperado | κ esperado | N_max esperado | Diagnóstico |
|---------------|-----------|-----------|----------------|-------------|
| `synchronized` global | 0,40–0,60 | 0,05–0,15 | 1–2 | Serialização extrema |
| `AtomicLong` | 0,05–0,15 | 0,001–0,01 | 10–30 | CAS contention moderada |
| `LongAdder` | < 0,02 | < 0,001 | > 100 | Quase linear |

---

## 8. Casos Reais

### Caso 1: Connection pool que piorava com mais conexões

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os coeficientes e a tabela abaixo foram construídos para fechar exatamente com a fórmula da Seção 3 — refaça a conta.

**Problema:** aplicação Spring Boot com HikariCP. A equipe aumentou `maximumPoolSize` de 10 para 50, acreditando que mais conexões significa mais throughput. O p99 piorou visivelmente.

**Sintomas (throughput por tamanho de pool):**

**Tabela 2.1.1-7 — Caso 1: throughput vs. pool size**

| Pool size (N) | TPS |
|---|---|
| 10 | 1.200 |
| 20 | 1.498 |
| 30 | 1.555 ← pico |
| 40 | 1.530 |
| 50 | 1.473 |

**Diagnóstico:**
```
Ajuste USL: σ = 0,08, κ = 0,001
N_max = sqrt(0,92/0,001) = sqrt(920) ≈ 30,3 — consistente com o pico observado em N=30

κ = 0,001 aponta para coordenação não-trivial, mesmo sendo numericamente pequeno
```

**Root cause:** tabela de auditoria com `SELECT ... FOR UPDATE` em hot path. Com mais conexões ativas disputando as mesmas linhas, a probabilidade de conflito e deadlock entre transações cresce com o número de pares de conexões concorrentes — a assinatura clássica de κ. Cada deadlock forçava retry, aumentando a carga total sem aumentar trabalho útil.

**Solução:**
```sql
-- Substituir SELECT FOR UPDATE por optimistic locking com versão:
ALTER TABLE audit_log ADD COLUMN version BIGINT DEFAULT 0;
```
```java
// Java: @Version em JPA → sem FOR UPDATE, sem lock explícito no banco
@Entity
public class AuditEntry {
    @Version
    Long version;  // Hibernate trata optimistic locking
}
```

**Impacto medido (ordem de grandeza esperada para esta classe de fix, não medição real):** a migração para optimistic locking ataca diretamente κ, que cai de 0,001 para ≈0,000023 (≈43× menor) — mantendo σ = 0,08 praticamente inalterado, já que o tempo de trabalho por linha não muda. `N_max` sobe de ≈30 para ≈200 (fator ≈6,6×, consistente com `sqrt(43) ≈ 6,6`). Com pool de 35 conexões, o throughput previsto passa de ≈1.549 TPS (pré-fix) para ≈2.029 TPS (pós-fix) — um ganho de ≈31% no mesmo tamanho de pool, mais a folga para escalar o pool bem além de 35 sem regressão.

> **Armadilha:** note que o ganho de throughput (+31%) é bem mais modesto que o ganho em `N_max` (6,6×). São perguntas diferentes: `N_max` responde "até onde posso escalar sem piorar"; o throughput num pool específico responde "quanto ganho *hoje*, no tamanho atual". Um fix que aumenta N_max dramaticamente mas mantém σ alto ainda deixa throughput limitado pelo teto de Amdahl (`1/σ` — aqui, no máximo 12,5× o throughput de uma única conexão).

---

### Caso 2: USL revelando gargalo invisível no monitoramento

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os coeficientes e a tabela abaixo foram construídos para fechar exatamente com a fórmula da Seção 3.

**Problema:** a equipe adicionou pods ao longo de dois meses, de 8 até 48. CPU permanecia baixa, latência estável nos percentis usuais — mas o throughput total havia praticamente parado de crescer entre 32 e 48 pods.

**Sintomas:**
- Dashboards normais: CPU moderada, p99 dentro do SLO, error rate 0%.
- Throughput total (agregado de todos os pods):

**Tabela 2.1.1-8 — Caso 2: throughput agregado vs. pods**

| Pods (N) | RPS total |
|---|---|
| 8 | 200 |
| 16 | 306 |
| 24 | 354 |
| 32 | 370 ← próximo do pico |
| 40 | 369 |
| 48 | 359 |

**Diagnóstico:**
```
Ajuste USL: σ = 0,03, κ = 0,00079
N_max = sqrt(0,97/0,00079) ≈ 35 pods

Sistema operando em N=48, além de N_max≈35
Throughput com 48 pods (359) já é menor que com 32 (370) — os últimos 16 pods
adicionados não só não ajudaram como pioraram ligeiramente o total
```

**Root cause:** cada pod consultava um serviço central de feature flags a cada request. O throughput por request-a-request no serviço de flags cresce linearmente com o número de pods, mas a fila e a contenção internas do serviço de flags — compartilhado por todos — crescem com o número de pares de pods competindo por ele, a assinatura de κ.

**Solução:**
```java
// Cache local de feature flags com TTL curto (alto hit rate):
private final Cache<String, Boolean> flagCache = Caffeine.newBuilder()
    .maximumSize(1_000)
    .expireAfterWrite(Duration.ofSeconds(5))
    .build();

public boolean isEnabled(String flagKey) {
    return flagCache.get(flagKey, k -> featureFlagClient.check(k));
}
// Cada pod passa a consultar o serviço central só a cada miss de cache,
// não a cada request — a carga de coordenação deixa de escalar com N × RPS.
```

**Impacto (ordem de grandeza esperada para esta classe de fix):** o cache local ataca diretamente κ, que cai de 0,00079 para ≈0,00001 (≈79× menor). `N_max` sobe de ≈35 para ≈311 (fator ≈8,9×, consistente com `sqrt(79) ≈ 8,9`). Em 48 pods, o throughput previsto passa de ≈359 RPS (pré-fix) para ≈619 RPS (pós-fix) — um ganho de ≈72%, e a folga para adicionar pods além de 48 volta a valer a pena.

---

## 9. Anti-patterns

### Anti-pattern 1: Coletar dados apenas no range linear e extrapolar

> **Armadilha:** coletar `N = 1, 2, 4` apenas — todos no range onde as três curvas da Figura 2.1.1-1 ainda são visualmente indistinguíveis — e então ajustar a USL e projetar que o sistema vai escalar bem até `N = 128`.

```
Por quê é ruim:
  Se κ é não-trivial mas não há pontos na região regressiva,
  o ajuste estima κ ≈ 0 (sem dados que contradigam essa hipótese)
  A projeção para N=128 será otimista por ordens de grandeza

  Exemplo: κ_real = 0,005, N_max_real = 14
           Sem pontos além de N=4, o ajuste pode estimar κ ≈ 0
           Projeção para N=128 baseada nesse ajuste: otimista e sem fundamento
           Realidade: X(128) seria pior que X(1)
```

**Correto:** sempre coletar pontos na região regressiva. Ir até pelo menos 2× o `N_max` suspeito.

### Anti-pattern 2: Confundir σ com κ no diagnóstico

```
σ alto → adicionar paralelismo ajuda, MAS com retorno decrescente
         Ainda faz sentido escalar, mas com rendimento menor
         Ação: quebrar o gargalo serial

κ alto → adicionar paralelismo PIORA o sistema
         Escalonamento horizontal é contraproducente
         Ação: eliminar estado compartilhado, não adicionar pods
```

> **Armadilha:** são patologias opostas. Diagnosticar σ como κ leva a "vamos adicionar mais pods" quando na verdade o sistema vai piorar, gerando pânico. Diagnosticar κ como σ leva a "vamos otimizar o código serial" — melhora marginal, enquanto κ continua degradando o sistema por baixo.

### Anti-pattern 3: Usar dados coletados com closed-loop

```
RUIM: coletar dados com um gerador de carga closed-loop clássico (N VUs fixos)
  Quando o sistema fica lento em N alto, os VUs esperam a resposta antes de
  emitir a próxima requisição → a taxa de chegada efetiva cai automaticamente
  junto com o sistema

  Resultado: a curva medida parece Amdahl ou até linear até N alto —
             mas em produção, sob carga real (open-loop, chegada independente
             da resposta), o sistema colapsa exatamente onde o closed-loop
             não mostrou nada de errado
```

**Correto:** usar open-loop (k6 `constant-arrival-rate`, Gatling `constantUsersPerSec`, wrk2). Mede o throughput que o sistema **realmente** sustenta sob uma taxa de chegada fixa, independente de quão devagar ele responde.

**Checkpoint 5.** Por que closed-loop mascara a regressão da USL?

<details>
<summary>Resposta</summary>

A explicação correta **não** é "ele esconde a latência da resposta lenta" — um closed-loop registra corretamente 500 ms se a resposta demorou 500 ms. O que ele esconde são **as requisições que deixaram de ser emitidas** enquanto o gerador esperava a resposta anterior: com `N` VUs fixos contra um sistema de capacidade `μ`, a taxa de chegada efetiva não pode superar `N/W` (onde `W` é a latência média), então, quando o sistema desacelera, a taxa de chegada desacelera **junto**, e o gerador nunca produz a pressão de carga que revelaria `N > N_max`. A assinatura conclusiva de que isso aconteceu é a contagem de amostras: compare quantas requisições foram emitidas com quantas o plano de teste pretendia emitir (`taxa planejada × duração`); um déficit sistemático é a prova, não a forma da curva de latência (item 31 da Lista de Caça ao Folclore).

</details>

### Anti-pattern 4: Negligenciar warm-up JIT

```java
// RUIM: medir throughput desde o primeiro segundo
long start = System.nanoTime();
for (int i = 0; i < N_OPS; i++) operation();  // primeiras ops ainda interpretadas/C1
long elapsed = System.nanoTime() - start;
// Throughput medido inclui execução não otimizada → σ e κ artificialmente altos

// CORRETO: warm-up separado da medição
for (int i = 0; i < WARMUP_OPS; i++) operation();  // descartado

long start2 = System.nanoTime();
for (int i = 0; i < MEASURE_OPS; i++) operation();
// JIT já compilou os hot methods em C2 → medição representativa de produção
```

### Anti-pattern 5: Aplicar USL sem verificar homogeneidade

```
USL assume que todas as N unidades são homogêneas e têm o mesmo custo de
coordenação entre si. Violações comuns:

- Pods em máquinas de diferentes gerações (diferente throughput base)
- Cores NUMA com acesso não-uniforme à memória (κ varia por par de cores)
- Kubernetes pods com CPU throttling em horários diferentes
- JVM com warm-up diferente por instância (algumas mais rápidas que outras)

Sintoma: R² baixo (< 0,90) no ajuste USL
Diagnóstico: plotar dados — se a curva tem múltiplos "degraus", há heterogeneidade
```

**Correto:** segmentar a análise por tier homogêneo, ou usar hardware idêntico e fixar clock de CPU.

---

## 10. Checklist Operacional

**Antes de iniciar a coleta:**
- [ ] Ambiente controlado: máquina dedicada ao benchmark, sem workloads concorrentes
- [ ] CPU governor fixado em "performance" (`cpupower frequency-set -g performance`)
- [ ] JVM com warm-up de ≥ 120s antes de qualquer medição
- [ ] Load generator em máquina separada (não competindo por CPU com a app)
- [ ] Usar open-loop (k6 `constant-arrival-rate`, Gatling, wrk2) — não closed-loop
- [ ] Range de N definido: de 1 até pelo menos 2× o N_max estimado

**Durante a coleta:**
- [ ] Descartar primeiros 60–120s de cada teste (warm-up JVM e SO)
- [ ] Coletar pelo menos 60s de dados estáveis por ponto N
- [ ] 10–30s de cooldown entre testes (deixar memória e conexões estabilizarem)
- [ ] Pelo menos 3 repetições por N (usar mediana, descartar outliers)
- [ ] Registrar CPU, pausas de GC, e utilização do connection pool para diagnóstico paralelo

**Após ajustar o modelo:**
- [ ] Verificar R² > 0,95 (ajuste de qualidade)
- [ ] Verificar σ ≥ 0 e κ ≥ 0 (parâmetros fisicamente válidos)
- [ ] Verificar sanidade: X_peak previsto ≥ máximo observado nos dados
- [ ] Plotar curva USL vs. dados medidos — verificar visualmente
- [ ] Calcular N_max e verificar que há pontos medidos além dele
- [ ] Documentar: σ, κ, N_max, X_peak, R², e interpretação dos coeficientes

**Ao usar USL para capacity planning:**
- [ ] Nunca extrapolar mais de 2× o N máximo medido sem novos dados
- [ ] Reajustar após qualquer mudança arquitetural (σ e κ mudam com a arquitetura)
- [ ] Comparar projeção USL com medição real em staging antes de produção
- [ ] Documentar qual gargalo limita o N_max atual, para priorizar a otimização

---

## 11. Deep Dive (Nível Expert)

### 11.1 USL para sistemas distribuídos com múltiplos recursos

Em sistemas reais, há múltiplos recursos que podem ser o gargalo (app server, DB, cache, rede). A USL captura o comportamento **emergente** da combinação, mas não identifica diretamente qual recurso limita:

```
Análise de múltiplos recursos:
  1. Medir USL do sistema completo → obter σ_total, κ_total
  2. Medir USL da aplicação isolada (mock de DB) → σ_app, κ_app
  3. Medir USL do banco isolado → σ_db, κ_db

  Se σ_total >> σ_app: gargalo está no banco ou na interface app-DB
  Se κ_total >> κ_app + κ_db: gargalo está na coordenação entre app e DB

  Decomposição de σ (recursos em série):
    σ_total ≈ σ_app + σ_db + σ_network + σ_pool
```

> **Armadilha:** essa decomposição de σ é uma aproximação de primeira ordem, válida quando os σ individuais são pequenos e os recursos operam de fato em série (um espera o outro, sem overlap). Ela **não** se generaliza da mesma forma para κ: o custo de coordenação de um recurso composto pode ser maior que a soma dos κ individuais, porque a coordenação pode emergir **entre** camadas (por exemplo: retries no app, causados por timeout no DB, que por sua vez aumentam a carga no DB — um laço de realimentação que nenhum dos dois κ isolados captura). O Exercício 10 desenvolve esse ponto.

### 11.2 Estabilidade numérica do ajuste

```python
# O ajuste USL pode ser instável quando:
# 1. Poucos pontos de dados (< 5)
# 2. Dados apenas no range linear (κ não é observável)
# 3. Ruído excessivo nos dados

from scipy.optimize import curve_fit
import numpy as np

def bootstrap_usl(N_vals, X_norm, n_bootstrap=1000):
    """Estima incerteza via bootstrap resampling"""
    sigmas, kappas = [], []
    for _ in range(n_bootstrap):
        idx = np.random.choice(len(N_vals), len(N_vals), replace=True)
        N_boot, X_boot = N_vals[idx], X_norm[idx]
        try:
            popt, _ = curve_fit(usl, N_boot, X_boot, p0=[0.1, 0.01],
                                bounds=([0, 0], [1, 1]))
            sigmas.append(popt[0])
            kappas.append(popt[1])
        except RuntimeError:
            pass  # ajuste falhou — combinação de resample inválida, ignorada

    return {
        'sigma': (np.percentile(sigmas, 2.5), np.percentile(sigmas, 97.5)),
        'kappa': (np.percentile(kappas, 2.5), np.percentile(kappas, 97.5)),
    }

# Interpretar: IC 95% largo → alta incerteza → coletar mais dados
# IC 95% estreito → ajuste estável → projeções confiáveis
```

### 11.3 USL e Lei de Amdahl na JVM — relação com JIT

```
JIT compilation introduz um σ_JIT que decai com o tempo:

  t=0s:     código interpretado → σ alto (JIT ainda compilando)
  t=30s:    métodos hot compilados em C1 → σ moderado
  t=120s:   métodos hot compilados em C2 → σ mínimo (estado estável)

  Se coletar dados antes de t=120s:
    σ_medido = σ_real + σ_JIT (inflado)
    κ_medido pode ser inflado (mais contenção quando compilação está ativa)

  Protocolo: warm-up mínimo de 120s por ponto de medição
             Verificar via JFR se compilações ainda estão acontecendo
             (evento jdk.Compilation) antes de iniciar a coleta
```

### 11.4 USL aplicada a bancos de dados — N como conexões

```python
# Caso PostgreSQL: N = número de conexões simultâneas
# Cada conexão usa 1 backend process no servidor DB
# κ vem de: shared buffer contention, WAL write contention, lock table

# Dataset ilustrativo (composto), consistente com σ=0,03, κ≈0,00032:
db_data = [
    (1, 100),    # 1 conexão → 100 TPS (baseline)
    (5, 444),
    (10, 770),
    (20, 1182),
    (40, 1499),
    (80, 1484),  # já em leve regressão — N_max ≈ 55
    (160, 1150),
]

# N_max = sqrt(0,97/0,00032) ≈ 55 conexões — entre os pontos de N=40 e N=80,
# exatamente onde a tabela muda de crescendo para caindo
```

**Implicação para sizing:** um pool de 200 conexões contra um banco cujo `N_max` real é ~55 opera a quase **4×** além do ponto ótimo (`200/55 ≈ 3,6×`) — não apenas desperdiçando conexões ociosas, mas ativamente reduzindo o throughput disponível, porque cada conexão além de `N_max` soma à carga de coordenação sem somar trabalho útil proporcional.

> **Fonte primária:** os mecanismos concretos de contenção em PostgreSQL sob muitas conexões (shared buffer locks, lock manager, WAL) estão documentados na seção de arquitetura interna da documentação oficial do PostgreSQL; `[verificar: número exato da seção na versão do PostgreSQL em uso — o texto muda entre major releases]`. A relação σ ≈ 0,01–0,05 / κ ≈ 0,0003–0,0025 → N_max ≈ 20–60 conexões acima é uma faixa ilustrativa consistente com a mecânica da fórmula, não uma medição publicada.

### 11.5 Comparação A/B com USL — validação de otimizações

```python
def compare_implementations(data_before, data_after):
    """
    Compara duas implementações via USL.
    Retorna: melhora de N_max e X_peak.
    """
    def fit(data):
        N_vals = np.array([d[0] for d in data], dtype=float)
        X_vals = np.array([d[1] for d in data], dtype=float)
        X_norm = X_vals / X_vals[0]
        popt, _ = curve_fit(usl, N_vals, X_norm, p0=[0.1, 0.01],
                            bounds=([0, 0], [1, 1]))
        sigma, kappa = popt
        N_max = np.sqrt((1 - sigma) / kappa) if kappa > 0 else float('inf')
        X_peak = usl(N_max, sigma, kappa) * X_vals[0]
        return sigma, kappa, N_max, X_peak

    s_b, k_b, n_b, xp_b = fit(data_before)
    s_a, k_a, n_a, xp_a = fit(data_after)

    print(f"{'Metric':<15} {'Before':>10} {'After':>10} {'Change':>10}")
    print("-" * 47)
    print(f"{'sigma':<15} {s_b:>10.4f} {s_a:>10.4f} {(s_a-s_b)/s_b*100:>+9.1f}%")
    print(f"{'kappa':<15} {k_b:>10.5f} {k_a:>10.5f} {(k_a-k_b)/k_b*100:>+9.1f}%")
    print(f"{'N_max':<15} {n_b:>10.1f} {n_a:>10.1f} {(n_a-n_b)/n_b*100:>+9.1f}%")
    print(f"{'X_peak (TPS)':<15} {xp_b:>10.0f} {xp_a:>10.0f} {(xp_a-xp_b)/xp_b*100:>+9.1f}%")
```

---

## 12. Exercícios

### Básico

**1.** Um sistema tem σ = 0,05 e κ = 0,008. Calcule: (a) N_max, (b) o throughput relativo X_norm(N_max), (c) o throughput relativo X_norm(2 × N_max). Por que operar com 2 × N_max é pior que operar com N_max/2?

**2.** Sistema A tem σ = 0,20, κ = 0. Sistema B tem σ = 0,01, κ = 0,02. Para cada sistema: (a) identifique o gargalo dominante, (b) o que acontece com throughput para N muito grande, (c) que ação de engenharia teria maior impacto?

**3.** Explique em termos concretos de Java por que κ cresce com N², enquanto σ cresce com N. Use um exemplo de false sharing para κ e um exemplo de lock global para σ.

**4.** Um engenheiro argumenta: "CPU está em 40%, não há saturação, podemos adicionar mais carga." Por que esse argumento pode estar errado mesmo se a USL mostrar que N_max já foi atingido?

<details>
<summary><strong>Gabarito — Básico</strong></summary>

**1.** (a) `N_max = sqrt((1-0,05)/0,008) = sqrt(118,75) ≈ 10,9`.

(b) `X_norm(10,9) = 10,9 / (1 + 0,05×9,9 + 0,008×10,9×9,9) = 10,9/(1+0,495+0,863) = 10,9/2,358 ≈ 4,62`.

(c) `X_norm(21,8) = 21,8/(1+0,05×20,8+0,008×21,8×20,8) = 21,8/(1+1,04+3,628) = 21,8/5,668 ≈ 3,85`.

Curiosamente, `X_norm(N_max/2) = X_norm(5,45) ≈ 3,85` também — praticamente idêntico ao valor em `2×N_max`. Isso não é coincidência de arredondamento; é o motivo pelo qual "throughput parecido" não é o critério certo para comparar os dois pontos. A resposta real está em **quantos recursos** cada throughput custa: `N_max/2 ≈ 5,4` unidades entregam ~3,85× o throughput de uma unidade; `2×N_max ≈ 21,8` unidades — **quatro vezes mais recursos** — entregam o mesmo 3,85×. E a direção da derivada é oposta: em `N_max/2`, adicionar mais unidades ainda **ajuda** (você está subindo em direção ao pico); em `2×N_max`, adicionar mais unidades **piora ainda mais** o throughput. Operar em `2×N_max` não é apenas ineficiente — é a pior região possível para tomar a próxima decisão de capacidade.

**2.** Sistema A (σ=0,20, κ=0): gargalo é serialização pura (Amdahl). Para N muito grande, `X(N) → 1/σ = 5×` — o throughput satura em 5× o de uma unidade e nunca piora, só para de crescer. Ação de maior impacto: encontrar e eliminar o código serial (o lock, a seção crítica); não há necessidade de tocar em coordenação, porque κ=0.

Sistema B (σ=0,01, κ=0,02): gargalo é coordenação. `N_max = sqrt(0,99/0,02) ≈ 7,0`. Para N muito grande, `X(N) → 0` — o throughput não apenas para de crescer, ele **desmorona**. Ação de maior impacto: eliminar o estado compartilhado ou o protocolo de coordenação entre unidades; adicionar mais unidades sem esse fix piora ativamente o sistema a partir de N≈7.

A lição: o mesmo throughput "estagnado" em ambos os sistemas pede ações opostas — em A, continuar investindo em paralelismo depois de resolver σ ainda compensa; em B, a prioridade é parar de escalar e atacar κ antes de adicionar qualquer unidade.

**3.** σ é um custo **por unidade**: cada thread, individualmente, gasta uma fração fixa do seu tempo esperando por um recurso serial — um `synchronized` global, por exemplo, onde cada thread adicional soma linearmente ao tempo de espera total, porque cada uma espera apenas pela que está segurando o lock agora. κ é um custo **por par de unidades**: em false sharing, quando a Thread 0 escreve num campo `volatile long a` que compartilha cache line com o campo `b` que a Thread 1 usa, a invalidação de cache que a escrita de 0 provoca afeta 1 — e esse efeito se multiplica para cada par de threads que escrevem em campos vizinhos. Com N threads, há N(N-1) pares ordenados capazes de invalidar a cache line um do outro, daí o termo quadrático.

**4.** CPU baixa mede **capacidade de processamento não utilizada**, não **ausência de contenção**. σ e κ vêm de tempo gasto **esperando** — em lock, em fila de pool, em coordenação distribuída — que é tempo em que a CPU está ociosa (ou fazendo spin/park), não ocupada computando. Um sistema pode estar 100% limitado por USL (N > N_max, throughput em queda) com CPU em 40% precisamente porque o gargalo é sincronização, não capacidade de CPU. "Adicionar mais carga" nesse cenário não vai usar a CPU disponível — vai aumentar a fila e piorar a regressão que a USL já preveria.

</details>

---

### Intermediário

**5.** Dado o seguinte conjunto de dados de throughput, ajuste manualmente a USL via regressão polinomial (sem scipy):

| N | TPS |
|---|-----|
| 1 | 200 |
| 2 | 370 |
| 4 | 620 |
| 8 | 840 |
| 16 | 780 |

Mostre: (a) a tabela com colunas N, X_norm, y=N/X_norm, N², (b) os coeficientes a, b, c da regressão quadrática, (c) σ, κ calculados de a, b, c, (d) N_max calculado.

**6.** Implemente o benchmark Java da Seção 7 para as três implementações (`synchronized`, `AtomicLong`, `LongAdder`) e use o script Python para ajustar a USL. Compare os coeficientes obtidos com os valores esperados da Tabela 2.1.1-6. O que o experimento revela sobre o custo relativo de cada mecanismo de sincronização?

**7.** Um sistema de microserviços tem 24 pods com σ = 0,04, κ = 0,003. O time quer escalar para 48 pods para o Black Friday. Calcule: (a) N_max atual, (b) throughput relativo com 24 pods vs. 48 pods, (c) recomendação com justificativa. Se você precisasse atingir 2× o throughput atual com os mesmos σ e κ, qual seria a estratégia?

**8.** Você ajustou a USL a um conjunto de dados históricos e obteve R² = 0,72. Liste 4 causas possíveis para um R² tão baixo e, para cada uma, descreva como você verificaria a hipótese e como a corrigiria na coleta de dados.

<details>
<summary><strong>Gabarito — Intermediário</strong></summary>

**5.**

(a)

| N | X_norm | y = N/X_norm | N² |
|---|---|---|---|
| 1 | 1,00 | 1,000 | 1 |
| 2 | 1,85 | 1,081 | 4 |
| 4 | 3,10 | 1,290 | 16 |
| 8 | 4,20 | 1,905 | 64 |
| 16 | 3,90 | 4,103 | 256 |

(b) Regressão quadrática sobre esses 5 pontos: `a ≈ 0,953`, `b ≈ 0,044`, `c ≈ 0,0096`.

(c) `σ = 1 - a = 1 - 0,953 = 0,047`. `κ = c = 0,0096` (usando a estimativa via `c`, mais estável que `σ - b` para este dataset).

(d) `N_max = sqrt((1-0,047)/0,0096) = sqrt(99,3) ≈ 10,0`. Isso é consistente com a tabela: o pico observado está em N=8 (840 TPS), com N=16 já em queda (780 TPS) — um pico real em N≈10 é exatamente compatível com esse formato. Conferindo a sanidade: `X_peak ≈ 200 × 4,37 ≈ 874 TPS`, que é ≥ o máximo observado (840) — o ajuste passa no gate do item 26 da Camada 12.

**6.** Resultado qualitativo esperado (os números absolutos dependem do seu hardware): `synchronized` deve produzir o maior σ e κ e o menor N_max por larga margem — cada operação serializa **completamente**, então tanto a fração serial quanto o custo de coordenação do monitor (revogação de bias/contended lock) escalam mal. `AtomicLong` melhora σ (sem bloqueio de thread), mas mantém κ moderado, porque toda thread ainda faz CAS sobre a **mesma** linha de memória — falhas de CAS sob contenção alta são, na prática, uma forma de coerência custosa. `LongAdder` deve zerar quase completamente ambos os coeficientes, porque cada thread escreve numa célula própria e a soma só acontece sob demanda de leitura, rara em comparação às escritas. O experimento revela que a hierarquia de custo de sincronização — lock > CAS > sharding de estado — não é apenas uma questão de latência por operação isolada, é uma questão de **como o custo escala com N**, que é exatamente o que σ e κ capturam e uma medição de latência única (sem variar N) não revela.

**7.** (a) `N_max = sqrt((1-0,04)/0,003) = sqrt(320) ≈ 17,9` — o sistema **já está além do pico** com 24 pods.

(b) `X_norm(24) = 24/(1+0,04×23+0,003×24×23) = 24/(1+0,92+1,656) = 24/3,576 ≈ 6,71`. `X_norm(48) = 48/(1+0,04×47+0,003×48×47) = 48/(1+1,88+6,768) = 48/9,648 ≈ 4,98`. Dobrar os pods **reduz** o throughput relativo de 6,71 para 4,98 — uma queda de ≈26%, com o dobro do custo de infraestrutura.

(c) Recomendação: não escalar para 48. O throughput no pico teórico (`N≈17,9`) é `X_norm(17,9) ≈ 6,93` — apenas ~3% acima do valor já obtido em 24 pods. Isso significa que, com este σ e κ, **não existe** quantidade de pods que entregue ganho relevante: o sistema já está a poucos por cento do seu teto absoluto. A estratégia correta para atingir 2× o throughput atual não pode ser escalonamento horizontal — precisa reduzir σ e/ou κ via mudança arquitetural (eliminar a coordenação/serialização de origem) antes de qualquer decisão de capacidade.

**8.** Quatro causas prováveis, com verificação e correção:

- **Warm-up insuficiente/JIT ainda compilando.** Verificação: comparar timestamps da coleta com eventos `jdk.Compilation` no JFR da mesma janela. Correção: descartar os primeiros 120s de cada ponto de medição (Seção 11.3).
- **Closed-loop mascarando parte da curva.** Verificação: comparar requisições emitidas com requisições planejadas por ponto (item 31 da Camada 12); um déficit sistemático nos pontos de N alto é a assinatura. Correção: recoletar com gerador open-loop.
- **Heterogeneidade entre unidades (Anti-pattern 5).** Verificação: plotar os dados brutos — múltiplos "degraus" em vez de uma curva suave indicam hardware ou estado de warm-up desigual entre unidades. Correção: fixar hardware e clock, ou segmentar a análise por tier homogêneo.
- **Poucos pontos, ou nenhum na região regressiva.** Verificação: contar quantos pontos existem além do N_max estimado por um ajuste preliminar — se zero, κ está sub-restringido. Correção: coletar pelo menos 2–3 pontos além do N_max suspeito antes de reajustar.

</details>

---

### Avançado

**9.** Projete (não precisa implementar do zero) um sistema de capacity planning automatizado em Python que: (a) leia dados de throughput de um CSV, (b) ajuste a USL com estimativa de incerteza via bootstrap (reaproveitando o código da Seção 11.2), (c) calcule IC 95% para σ, κ, N_max e X_peak, (d) projete throughput para um `N_target` fornecido pelo usuário, com IC 95% propagado, (e) gere um relatório com diagnóstico automático baseado na tabela σ/κ da Seção 6.2.

**10.** Um serviço tem dois recursos em série: aplicação (σ_app=0,02, κ_app=0,001) e banco de dados (σ_db=0,08, κ_db=0,003). O sistema inteiro mede σ_total=0,10, κ_total=0,004. Explique matematicamente por que σ_total ≈ σ_app + σ_db, mas κ_total não é simplesmente κ_app + κ_db. O que determina a composição de κ em recursos em série vs. em paralelo?

**11.** Projete um experimento de USL para um sistema Kubernetes com 3 serviços em cadeia (API Gateway → Order Service → Payment Service). O objetivo é identificar qual serviço tem o κ dominante sem modificar o código. Descreva: (a) como variar N de forma controlada em cada serviço independentemente, (b) como separar a contribuição de cada serviço para σ_total e κ_total, (c) como usar os resultados para priorizar otimizações.

<details>
<summary><strong>Gabarito — Avançado</strong></summary>

**9.** Arquitetura em quatro módulos, reaproveitando o que o módulo já construiu: (i) `load_data` da Seção 5.2, sem alteração; (ii) a função `bootstrap_usl` da Seção 11.2 como núcleo estatístico — ela já devolve os percentis 2,5/97,5 de σ e κ; (iii) uma função `project(N_target, sigma_samples, kappa_samples)` que aplica `usl(N_target, sigma, kappa)` a cada par bootstrapado e devolve os percentis da distribuição resultante de `X_norm(N_target)` — propagando a incerteza sem assumir que o erro é simétrico ou gaussiano; (iv) um gerador de relatório que aplica a tabela de diagnóstico da Seção 6.2 usando a **mediana** (não a média) dos σ e κ bootstrapados, e sinaliza explicitamente quando o IC 95% de σ ou κ cruza uma fronteira da tabela (por exemplo, IC de σ = [0,03; 0,12] cruza o limiar 0,10 — o diagnóstico "serialização dominante" não é robusto e deve ser reportado como incerto, não como definitivo). O ponto de design mais importante: nunca reportar N_max e X_peak como números pontuais sem o intervalo — um IC largo é, em si, um resultado ("colete mais dados"), não um detalhe secundário.

**10.** σ mede um custo **por unidade de trabalho**, proporcional ao tempo total: se a aplicação serializa 2% do tempo e o banco serializa 8% do tempo **do mesmo request**, e essas janelas de serialização não se sobrepõem (recursos em série — uma espera a outra terminar), o tempo serial total é aproximadamente a soma das duas janelas, dividido pelo tempo total — daí `σ_total ≈ σ_app + σ_db = 0,10`, batendo com o valor medido.

κ mede um custo **por par de unidades concorrentes**, e "unidade" aqui significa uma instância do recurso que está sendo variado (pods da aplicação, digamos). O κ_app captura como pods da aplicação coordenam entre si; o κ_db captura como *conexões* ao banco coordenam entre si — mas o `N` que varia externamente (pods) não é o mesmo `N` que gera contenção no banco (conexões por pod × pods). Se cada pod abre `k` conexões, a contenção no banco escala com `(kN)(kN-1)`, não com `N(N-1)` — um fator de amplificação de aproximadamente `k²` que nenhum dos dois κ isolados, medidos com suas próprias unidades de N, captura diretamente. Além disso, existe um termo de **interação entre camadas**: se o banco está sob pressão (κ_db alto), o timeout do lado da aplicação pode disparar retries, que aumentam N efetivo na aplicação, que aumenta ainda mais a pressão no banco — um laço de realimentação que produz um κ_total maior que a soma ingênua. Em paralelo (recursos independentes, sem essa cadeia), não há esse acoplamento, e a composição de κ tende a ser dominada pelo maior dos dois, não pela soma.

**11.** (a) Cada serviço tem seu próprio `HorizontalPodAutoscaler` (ou, para o experimento, `kubectl scale` manual) — fixe os outros dois serviços num valor generoso e alto (para que não sejam o gargalo), e varie apenas o serviço sob teste ao longo de uma sequência de valores de N (réplicas), coletando throughput fim-a-fim a cada nível, com carga open-loop constante.

(b) Repita o processo três vezes, uma por serviço, sempre mantendo os outros dois "largos". Cada rodada produz um par (σ_i, κ_i) que reflete a contribuição **daquele** serviço quando ele é o gargalo ativo. Compare os três N_max resultantes: o serviço com o **menor** N_max é o que primeiro entra em regressão conforme o tráfego cresce — esse é o candidato a κ dominante. Para confirmar, uma quarta rodada varia os três serviços **juntos**, na mesma proporção; se o N_max dessa rodada combinada for próximo do menor N_max individual, isso corrobora que aquele serviço é o gargalo do sistema como um todo, não apenas quando isolado.

(c) Priorize a otimização (redesign para reduzir κ: cache local, sharding, eliminar estado compartilhado) no serviço com o κ mais alto e o N_max mais baixo entre os três — otimizar os outros dois primeiro não move a agulha do sistema fim-a-fim, porque o gargalo dominante segue sendo o mesmo até que ele seja resolvido.

</details>

---

## 13. Resumo Executivo

- **USL** é o modelo preditivo de escalabilidade mais útil para engenheiros de performance: com 5–8 pontos de medição de throughput, estima dois coeficientes (σ, κ) que descrevem todo o comportamento de escalabilidade — inclusive onde o throughput atinge pico e quanto regride.
- **σ (contenção)** representa a fração serial do trabalho. Com σ > 0, throughput cresce sub-linearmente, mas ainda cresce. Speedup máximo = 1/σ. Causas em Java: locks, connection pools subdimensionados, GC STW, I/O serial.
- **κ (coerência)** representa o custo de coordenação entre unidades paralelas — cresce quadraticamente com N. Com κ > 0, o throughput atinge pico e **regride**: adicionar mais threads/pods piora o sistema. Causas em Java: false sharing, estado compartilhado consultado a cada request, protocolos de gossip.
- **N_max = sqrt((1-σ)/κ)**: o número de unidades além do qual o throughput declina. Operar além de N_max é desperdiçar infraestrutura e degradar o sistema simultaneamente. Reduzir κ por 10× aumenta N_max por ~3,2× (raiz quadrada da redução).
- **Todo ajuste precisa passar no gate de sanidade "máximo previsto ≥ máximo observado".** Um `N_max` que contradiz a própria tabela de dados (por exemplo, um pico previsto abaixo de um ponto medido em crescimento) indica um ajuste incorreto, não um sistema estranho — refaça a regressão antes de agir sobre ela.
- **A linearização clássica (y = N/X_norm) pondera erros de forma desigual** e pode produzir σ inválido (negativo) em datasets com range de N muito amplo. Prefira ajuste não-linear direto (`scipy.optimize.curve_fit`) quando disponível; a linearização é uma ferramenta pedagógica e de cálculo manual, não o método de produção.
- **Open-loop obrigatório na coleta**: closed-loop mascara a regressão não por esconder a latência da resposta lenta, mas por reduzir a taxa de chegada efetiva junto com o sistema — a assinatura conclusiva é o déficit de amostras emitidas vs. planejadas.
- **Warm-up JIT mínimo de 120s** por ponto de medição: código ainda sendo compilado tem σ e κ artificialmente altos.
- **Pontos na região regressiva são essenciais**: sem dados além de N_max, o ajuste subestima κ → projeções para N alto são otimistas sem fundamento.
- **USL como comparação A/B quantitativa**: medir σ e κ antes e depois de uma otimização é mais informativo que medir latência absoluta, pois revela qual mecanismo físico a otimização atacou — e por quanto o N_max mudou, não apenas o throughput num ponto.

---

## 14. Próximo Módulo

**Módulo 2.1.2 — Teoria de Filas: M/M/1, M/M/c e Aplicações Práticas**

A USL modela o throughput de um sistema sob concorrência crescente. O próximo módulo complementa esse modelo com teoria de filas — modelando a latência e o comprimento de fila sob diferentes cargas, retomando a conexão já esboçada na Seção 3.5.

A progressão é direta:
- USL (2.1.1) responde: "qual o throughput máximo e como ele escala com N?"
- Teoria de Filas (2.1.2) responde: "qual a latência esperada e o tamanho da fila para uma dada carga?"

Combinados, os dois modelos permitem capacity planning completo: dado um SLO de latência (p99 < 200ms) e um throughput alvo (500 RPS), calcular o número mínimo de servidores necessários para atender ambos os requisitos simultaneamente — sem simulação, apenas com álgebra.

No módulo 2.1.2, você aprenderá:
- Modelo M/M/1: chegadas Poisson, serviço exponencial, fila infinita — quando usar e quando ele falha.
- Modelo M/M/c: c servidores paralelos — modelando thread pools e connection pools com precisão.
- Fórmula de Erlang C para calcular P(espera) e W_fila como função de utilização.
- Little's Law como identidade que conecta throughput, latência e concorrência (retomando o Módulo 1.1.3).
- Como combinar USL + M/M/c para capacity planning end-to-end.

### Leitura adicional canônica

- **Neil J. Gunther — *Guerrilla Capacity Planning: A Tactical Approach to Planning for Highly Scalable Applications and Services* (Springer, 2007).** O único tratamento completo publicado da USL, incluindo a derivação formal e a interpretação diagnóstica de α (contenção) e β (coerência) — os símbolos originais que este módulo mapeia para σ e κ (Seção 2.2).
- **N.J. Gunther, "A Simple Capacity Model of Massively Parallel Transaction Systems," CMG Conference, San Diego, 1993.** A derivação original apresentada à Computer Measurement Group, anterior ao livro — a fonte primária da fórmula da Seção 3.2.
- **Pacote R `usl` (CRAN).** Implementação de referência para ajuste via mínimos quadrados não-linear em R; confira a versão instalada com `packageVersion("usl")` antes de interpretar a nomenclatura de saída (Seção 5.3).
- **Documentação do `scipy.optimize.curve_fit`.** A rotina de ajuste não-linear usada na Seção 5.2; vale ler a seção sobre `bounds` e covariância do resultado (`pcov`) para entender de onde vêm os `std_errors` reportados.
- **Módulo 1.1.3 (Little's Law)** deste curso — pré-requisito direto da Seção 3.5 e base do próximo módulo.
- **Módulo 1.8.1 (Load Testing)** deste curso — cobre em profundidade open-loop vs. closed-loop e coordinated omission, o pré-requisito metodológico para qualquer coleta de dados USL confiável (Seção 5.1, Anti-pattern 3).

---

## Changelog da Reescrita

Reescrita completa a partir do relatório de auditoria (veredito: Reescrever, 8 achados 🔴 + 7 achados 🟡/🟢). Principais mudanças, por severidade original:

- 🔴 **Regressão da Seção 3.4 recalculada do zero.** Os coeficientes originais (a=0,914; b=0,021; c=0,065) não correspondiam a uma regressão real sobre a tabela apresentada — usá-los para prever N=8 e N=16 produzia erros de várias centenas por cento. Refeita a regressão via mínimos quadrados: a≈0,967, b≈0,032, c≈0,0107, com tabela de conferência (previsto vs. medido, R²≈0,99) adicionada.
- 🔴 **N_max e X_peak do exemplo central corrigidos.** O valor original (N_max=3,75) contradizia a própria tabela de dados (throughput ainda subindo de N=4 para N=8). Corrigido para N_max≈9,5, X_peak≈2.215 TPS — consistente com o pico visível entre N=8 e N=16 — e adicionado o Insight explicando o gate de sanidade "máximo previsto ≥ máximo observado" (item 26 da Lista de Caça ao Folclore).
- 🔴 **Fórmula geral de σ do connection pool corrigida.** O texto calculava corretamente σ≈0,95 no exemplo numérico, mas generalizava como `σ ≈ pool_size/thread_count` (o complemento errado). Corrigido para `σ ≈ (N_threads − pool_size)/N_threads` em toda ocorrência, e reforçado com o Checkpoint 3.
- 🔴 **`@Contended` corrigido para compilar e funcionar de fato.** Adicionados os dois `--add-exports` (compile-time e runtime) e `-XX:-RestrictContended`, sem os quais a anotação é aceita e ignorada em silêncio. Adicionada alternativa portátil (padding manual) para quem não quiser depender de API interna.
- 🔴 **Casos Reais (Seção 8) e o Deep Dive de PostgreSQL (11.4) reconstruídos com pares (σ,κ) que fecham matematicamente com as tabelas de dados apresentadas.** Os valores originais (σ=0,12/κ=0,008→N_max=34; σ=0,03/κ=0,002→N_max=22 tanto no Caso 2 quanto no PostgreSQL) não produziam os N_max declarados nem eram compatíveis com o formato das tabelas mostradas (crescimento monotônico até N=48 no Caso 2; pico visível entre N=40 e N=80 no PostgreSQL). Os três casos foram reconstruídos para fechar exatamente, com a aritmética completa incluída no texto.
- 🔴 **Três "casos reais" sem citação nem rótulo de composto, rotulados explicitamente.** Introdução da Seção 1 e ambos os Casos da Seção 8 agora carregam o callout `> **Caso composto para fins didáticos, baseado em padrões recorrentes.**`, no mesmo padrão já consolidado nos módulos do Nível 1.
- 🔴 **Callouts padronizados da Camada 9 introduzidos em todo o documento** (`Armadilha`, `Insight`, `Fonte primária`, `Específico de versão`) — o arquivo original tinha zero ocorrências fora do cabeçalho de metadados.
- 🔴 **Subseção "Leitura adicional canônica" adicionada** com a citação formal a Gunther (livro 2007 e paper CMG 1993), o pacote `usl`, `scipy.optimize.curve_fit`, e os módulos 1.1.3 e 1.8.1 do próprio curso.
- 🟡 **Objetivos de Aprendizagem** adicionados logo após o cabeçalho, com quatro verbos mensuráveis (coletar, ajustar, calcular, diagnosticar).
- 🟡 **Cinco checkpoints intercalados** ao longo do texto (após 2.3, 3.2, 4.1, 6.2, e Anti-pattern 3), cada um com resposta em `<details>`, além do gabarito comentado completo para os 11 exercícios (ausente por completo na versão original).
- 🟡 **Diagrama ASCII das três curvas (linear, Amdahl, USL) sobrepostas**, com N_max marcado, adicionado como Figura 2.1.1-1 após a Seção 3.2 — o módulo original não tinha um único diagrama.
- 🟡 **Versão do pacote R `usl` declarada**, com nota sobre a migração de nomenclatura sigma/kappa → alpha/beta/gamma a partir da v2.0.0, e mapeamento σ→α, κ→β adicionado como Insight na Seção 2.2.
- 🟡 **Nota sobre `jcmd`/`jstack` e virtual threads** adicionada à Seção 4.3, alertando que a contagem de `BLOCKED` só é válida para platform threads.
- 🟡 **Script `usl-collect.sh` (Seção 5.1) endurecido** com asserção de sanidade que aborta em vez de gravar silenciosamente um dado vazio como zero, seguindo o item 27 da Lista de Caça ao Folclore.
- 🟢 **Referência a "GIL" como mecanismo de σ removida** (Java/JVM não tem GIL — conceito de outra runtime, irrelevante e potencialmente confuso aqui).
- 🟢 **Bloco de cabeçalho completado** com a linha `> **Baseline:** OpenJDK 25 LTS`, e comandos/flags do laboratório revisados para o baseline (remoção do flag `-server`, sem efeito em JVMs de 64 bits atuais).
- 🟢 **Extensão do módulo ampliada** para dentro da faixa "longo" (9.000–12.000 palavras) declarada na Camada 0, como consequência das correções estruturais acima — não como meta isolada.
