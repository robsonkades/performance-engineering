# Módulo 2.1.2 — Teoria de Filas Aplicada: M/M/1, M/M/c e Erlang C

> **Pré-requisitos:** módulos 1.1.3 (Little's Law), 2.1.1 (Universal Scalability Law)
> **Tempo estimado:** 6 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Nomes de evento JFR, comportamento de `ThreadPoolExecutor` e flags citados se referem ao JDK 25, salvo indicação contrária.

---

**Objetivos de aprendizagem** — ao final deste módulo, você será capaz de:

- Calcular ρ, L, Lq, W e Wq para M/M/1 e M/M/c dados λ, μ e c, incluindo a fórmula de Erlang C passo a passo (não só via código).
- Medir λ, μ e c efetivos de um serviço real via instrumentação de `ThreadPoolExecutor` e eventos JFR corretos (`jdk.JavaMonitorEnter`, `jdk.JavaMonitorWait`, `jdk.ThreadPark`).
- Diagnosticar se uma degradação de p99 vem de saturação (ρ→1) ou de variância do tempo de serviço (c_s alto), usando a aproximação de Kingman.
- Explicar por que `ThreadPoolExecutor` não cresce com a carga da forma que a maioria assume, e o que isso significa para aplicar M/M/c a um pool real.
- Dimensionar um thread pool ou connection pool para um SLO de latência e validar a previsão contra medição real — incluindo percentis, não só a média — dentro de uma tolerância declarada.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo ilustram a mecânica do modelo; não são a medição de um incidente específico. Toda a aritmética é reproduzível a partir das premissas declaradas.

Um time de engenharia passou três sprints tentando reduzir a latência de p99 de um serviço de autenticação. Otimizaram queries SQL, adicionaram índices, reescreveram serializadores. O p99 continuou em 800ms, com pico de 1.000ms sob carga máxima.

A causa real estava nos dados que ninguém havia analisado corretamente:

```
Taxa de chegada (λ): 450 req/s
Servidores (c): 500 threads no pool
Tempo médio de serviço (μ⁻¹): 1,8ms por requisição
Utilização (ρ): 450 × 0,0018 / 500 = 0,00162 → 0,162%
```

Com 0,162% de utilização, o modelo M/M/c prevê latência essencialmente igual ao tempo de serviço (1,8ms) — a fila praticamente nunca se forma. Por que o p99 real era 800ms?

Porque o modelo estava aplicado aos números errados. Não era um pool de 500 threads servindo 450 req/s. Era um **pool de 20 threads efetivas** (as demais estavam bloqueadas em I/O do banco) servindo 450 req/s, com `μ⁻¹` real de 22ms (incluindo o tempo de I/O). Utilização real:

```
ρ = 450 × 0,022 / 20 = 9,9 / 20 = 0,495 → 49,5%
```

Com 49,5% de utilização, o M/M/c prevê latência de fila moderada — mas a **variância** do tempo de serviço era alta (alguns requests faziam joins lentos de 200ms). Alta variância com utilização moderada produz caudas longas, mesmo quando a utilização média parece confortável (Seção 3.4).

Sem teoria de filas, a equipe calibrava parâmetros às cegas. Com o modelo correto — e o parâmetro certo de "c" — identificaram a solução: separar o pool de threads em dois, um para I/O (20 threads, com caching agressivo) e outro para CPU (4 threads). O p99 previsto pelo modelo caiu para a ordem de dezena de milissegundos; a validação em produção (Seção 6.4) confirmou dentro da tolerância declarada.

### Por que isso importa em produção

- **Dimensionamento de pools "no olho"** (threads HTTP, conexões de banco, workers de fila) sistematicamente erra por não distinguir "c nominal" de "c efetivo".
- **SLOs de p99 são decididos por Wq, não por ρ.** Um sistema com ρ = 60% pode ter p99 catastrófico se a variância do serviço for alta — e um sistema com ρ = 85% pode ter p99 aceitável se o serviço for quase determinístico.
- **Capacity planning sem modelo é aposta.** O Módulo 2.1.1 (USL) já mostrou isso para throughput agregado; este módulo faz o mesmo para latência e tamanho de fila — os dois lados da mesma decisão de capacidade.

### Sintomas de que você precisa deste modelo

- p99 alto com CPU/utilização média "razoável" (< 70%).
- Latência que piora de forma súbita e não-linear com pequenos aumentos de carga.
- Dimensionamento de thread pool ou connection pool decidido por tentativa e erro, sem previsão prévia.
- Confusão entre "quantas threads o pool tem" e "quantas threads realmente processam trabalho simultaneamente".

> **Fonte primária:** Kleinrock, L. — *Queueing Systems, Volume 1: Theory* (Wiley, 1975); Gunther, N. — *Analyzing Computer System Performance with Perl::PDQ* (2ª ed., Springer, 2011). Referências completas, com papel didático de cada uma, na Seção 14.

---

## 2. Fundamentos Conceituais

### 2.1 Anatomia de um sistema de filas

```
Chegadas          Fila de espera         Servidores

 req ──►│          │░░░░░░░░│             │▓▓▓▓▓▓│──► saída
 req ──►│          │░░░░░░░░│             │▓▓▓▓▓▓│──► saída
 req ──►│          │░░░░░░░░│             │▓▓▓▓▓▓│──► saída
        │          └────────┘             └──────┘
     processo      (aguardando)           (sendo
     de chegada                           processado)

λ = taxa de chegada (requisições/segundo)
μ = taxa de serviço (requisições/segundo, por servidor)
c = número de servidores paralelos
ρ = utilização = λ / (c × μ)
```

### 2.2 Notação de Kendall

`A/S/c/K/N/D`:

- **A** = distribuição de chegadas (M = Markoviano/Poisson, D = determinístico, G = geral)
- **S** = distribuição de serviço
- **c** = número de servidores
- **K** = capacidade da fila (∞ por padrão)
- **N** = população (∞ por padrão)
- **D** = disciplina de atendimento (FCFS por padrão)

Os modelos mais úteis em prática: **M/M/1**, **M/M/c**, **M/D/1**, e a aproximação geral **G/G/1** (Kingman).

### 2.3 O que "M" significa e por que importa

"M" = Markoviano = processo de Poisson = sem memória = exponencial.

**Processo de Poisson** descreve chegadas aleatórias e independentes: cada chegada não depende das anteriores. É um bom modelo para requisições HTTP de usuários independentes; é ruim para cargas com correlação temporal (batch jobs, retries em cascata, cron disparando N jobs simultaneamente).

**Serviço exponencial** significa que o tempo de serviço não tem memória: saber que um item já está sendo processado há 100ms não diz nada sobre quanto falta. Isso é otimista em sistemas reais (onde serviços pesados tendem a continuar pesados), mas produz resultados tratáveis analiticamente.

> **Armadilha:** modelos M/* são médias de comportamento — eles subestimam caudas quando o serviço real tem distribuição de cauda pesada (lognormal, Pareto). Um banco de dados com queries ocasionalmente lentas viola a premissa exponencial. Isso não invalida o modelo, mas significa que ele será **otimista** para percentis altos, a menos que você use Kingman com o `c_s` medido (Seção 3.4).

### 2.4 Conceitos frequentemente confundidos

**Tempo de serviço (1/μ) vs. tempo de resposta (W).** O tempo de serviço é só o trabalho útil; o tempo de resposta inclui a espera na fila. Medir um sob carga alta contamina a estimativa do outro — é o erro mais comum ao aplicar este modelo (Seção 6.2).

**"c" nominal do pool vs. "c" efetivo.** `maximumPoolSize=500` não significa 500 servidores M/M/c se 480 threads estão bloqueadas em I/O a qualquer instante. O "c" do modelo é quantas unidades de trabalho **avançam de fato** em paralelo — é exatamente o erro do caso da Seção 1.

**Utilização média vs. utilização de pico.** ρ = 40% na média pode esconder picos de 95% em 10% do tempo (Seção 9.1). O modelo aplicado à média subestima sistematicamente a latência de cauda.

### 2.5 Relação com a Universal Scalability Law (Módulo 2.1.1)

O Módulo 2.1.1 modelou como o **throughput** `X(N)` se comporta conforme a concorrência `N` cresce, via os coeficientes σ (contenção) e κ (coerência) — e mostrou que, além de um `N_max`, adicionar recursos **piora** o throughput.

Teoria de filas responde a pergunta complementar: dado uma taxa de chegada λ fixa, **como a latência e o tamanho da fila se comportam** conforme a utilização ρ se aproxima de 1? USL fala de throughput agregado sob concorrência crescente; este módulo fala de latência e comprimento de fila sob carga fixa. Os dois modelos compartilham a mesma identidade de conexão — a Lei de Little, `L = λW` — e a Seção 3.6 mostra como combiná-los para capacity planning completo: dado um SLO de latência **e** um throughput alvo, calcular o `c` mínimo que atende aos dois simultaneamente.

---

## 3. Base Teórica

### 3.1 M/M/1: o modelo fundamental

Um único servidor, chegadas Poisson com taxa λ, serviço exponencial com taxa μ.

**Condição de estabilidade:** `ρ = λ/μ < 1`. Se ρ ≥ 1, a fila cresce sem limite — o sistema é instável.

| Métrica | Fórmula | Significado |
|---------|---------|-------------|
| Utilização | `ρ = λ/μ` | Fração do tempo que o servidor está ocupado |
| Nº médio no sistema | `L = ρ/(1-ρ)` | Incluindo quem está sendo servido |
| Nº médio na fila | `Lq = ρ²/(1-ρ)` | Aguardando, não sendo servido |
| Tempo médio no sistema | `W = 1/(μ-λ)` | Espera + serviço |
| Tempo médio na fila | `Wq = ρ/(μ-λ)` | Só espera |

**A não-linearidade crítica, com o passo intermediário explícito:**

Dividindo `Wq` pelo tempo de serviço `1/μ`:

```
Wq / (1/μ) = [ρ/(μ-λ)] × μ = ρμ/(μ-λ) = ρ/(1-λ/μ) = ρ/(1-ρ)
```

ou seja, `Wq` expresso **em unidades de tempo de serviço** é exatamente `ρ/(1-ρ)`:

```
ρ = 0,5: Wq/(1/μ) = 0,5/0,5 = 1×   serviço
ρ = 0,8: Wq/(1/μ) = 0,8/0,2 = 4×   serviço
ρ = 0,9: Wq/(1/μ) = 0,9/0,1 = 9×   serviço
ρ = 0,95: Wq/(1/μ) = 0,95/0,05 = 19×  serviço
ρ = 0,99: Wq/(1/μ) = 0,99/0,01 = 99×  serviço
```

O tempo de espera **diverge** conforme ρ → 1. Este é o "hockey stick" de utilização: acima de ~70–80%, cada ponto percentual adicional de utilização explode a latência.

```
Latência
de fila
    ▲
    │                              ╱
    │                           ╱
    │                        ╱
    │                    ╱
    │              ╱─────
    │       ╱─────
    └───────────────────────────────► Utilização
        50%      70%     90%  100%
```

> **Checkpoint:** se ρ sobe de 0,8 para 0,9, por qual fator Wq cresce?
>
> **Resposta:** de 4× para 9× o tempo de serviço — mais que dobra para apenas +10 pontos percentuais de utilização. Essa não-linearidade é a razão pela qual "estamos a 90% de utilização, só um pouco além da meta de 80%" é uma frase perigosa.

### 3.2 M/M/c: múltiplos servidores (thread pools)

c servidores idênticos, fila única — o modelo mais realista para thread pools e connection pools, contanto que "c" seja o número **efetivo** de unidades processando em paralelo (Seção 2.4 e Seção 4).

**Utilização por servidor:** `ρ = λ/(c·μ)` (deve ser < 1). **Carga oferecida** (offered load), em Erlangs: `a = λ/μ = c·ρ`.

**Fórmula de Erlang C** (probabilidade de uma chegada ter que esperar na fila):

$$C(c, a) = \frac{\frac{a^c}{c!} \cdot \frac{c}{c-a}}{\sum_{k=0}^{c-1}\frac{a^k}{k!} + \frac{a^c}{c!} \cdot \frac{c}{c-a}}$$

**Tempo médio de espera na fila:**

$$W_q = \frac{C(c, a)}{c \cdot \mu - \lambda}$$

#### 3.2.1 Exemplo manual passo a passo

Antes de qualquer código: `c = 2` threads, `μ = 10` req/s por thread (100ms de serviço), `λ = 16` req/s. Carga oferecida `a = λ/μ = 1,6`. Utilização por servidor `ρ = a/c = 0,8`.

```
Termos a^k/k! para k = 0 até c:
  k=0: a⁰/0! = 1
  k=1: a¹/1! = 1,6
  Soma(k=0..c-1=1) = 1 + 1,6 = 2,6

  k=2 (=c): a²/2! = 2,56/2 = 1,28

Numerador = 1,28 × c/(c-a) = 1,28 × 2/(2-1,6) = 1,28 × 5 = 6,4
Denominador = 2,6 + 6,4 = 9,0

C(2, a=1,6) = 6,4 / 9,0 ≈ 0,7111

Wq = C / (c·μ - λ) = 0,7111 / (2×10 - 16) = 0,7111 / 4 = 0,1778 s ≈ 177,8 ms
```

Compare com o M/M/1 equivalente de mesma ρ = 0,8: `Wq_M/M/1 = ρ/(μ-λ)` — mas aqui μ seria 8 (para ter ρ=0,8 com λ=16 seria μ=20 em 1 servidor; a comparação direta exige mesma ρ e mesmo μ por servidor). Fazendo essa comparação corretamente (M/M/1 com μ=10, λ=8 para ρ=0,8): `Wq = 0,8/(10-8) = 0,4s = 400ms`. Pooling **dois** servidores de mesma capacidade individual reduziu Wq de 400ms para 177,8ms — menos que a metade, não apenas a metade — porque agrupar servidores reduz a chance de que ambos estejam ocupados simultaneamente.

> **Checkpoint:** por que `C(c, ρ)` é sempre ≤ ρ (a utilização de um M/M/1 equivalente)?
>
> **Resposta:** porque pooling de `c` servidores reduz a probabilidade de que **todos** estejam ocupados ao mesmo tempo, comparado a um único servidor com a mesma utilização média. É o mesmo princípio por trás de "por que um caixa único é pior que dividir a mesma fila entre dois caixas com a mesma carga total" — variância de ocupação individual se cancela parcialmente quando agregada.

#### 3.2.2 Implementação de referência

**Python** (usada nas Seções 6 e 8 para automação e capacity planning):

```python
import math

def erlang_c(c, a):
    """
    c: número de servidores
    a: carga oferecida em Erlangs = lambda / mu
    """
    rho = a / c
    if rho >= 1:
        return 1.0  # sistema instável

    numerator = (a ** c) / math.factorial(c) * (c / (c - a))
    denominator = sum((a ** k) / math.factorial(k) for k in range(c)) + numerator
    return numerator / denominator

def mm_c_metrics(lam, mu, c):
    """
    lam: taxa de chegada (req/s)
    mu: taxa de serviço por servidor (req/s)
    c: número de servidores
    Retorna: dict com rho, erlang_c, Wq_ms, W_ms, Lq, L
    """
    rho = lam / (c * mu)
    if rho >= 1:
        raise ValueError(f"Sistema instável: rho={rho:.3f} >= 1")

    a = lam / mu
    C = erlang_c(c, a)
    Wq = C / (c * mu - lam)   # segundos
    W = Wq + 1 / mu
    Lq = lam * Wq             # Little's Law
    L = lam * W

    return {'rho': rho, 'erlang_c': C, 'Wq_ms': Wq * 1000,
            'W_ms': W * 1000, 'Lq': Lq, 'L': L}

# Exemplo: pool de threads para um serviço web
# lambda = 1000 req/s, mu = 50 req/s por thread (20ms de serviço), c = 25 threads
result = mm_c_metrics(lam=1000, mu=50, c=25)
for k, v in result.items():
    print(f"{k}: {v:.3f}")
```

**Java** (porte direto, usado na instrumentação da Seção 5):

```java
/**
 * Port de erlang_c()/mm_c_metrics() (Seção 3.2.2) para Java.
 * Usa recorrência termo-a-termo em vez de math.factorial-equivalente
 * para evitar overflow de long/double em c grande.
 */
final class ErlangC {

    private ErlangC() {}

    static double c(int servers, double offeredLoadErlangs) {
        double rho = offeredLoadErlangs / servers;
        if (rho >= 1.0) {
            return 1.0;
        }
        double term = 1.0;       // a^0 / 0!
        double sumTerms = term;  // acumula k = 0 .. servers-1
        for (int k = 1; k <= servers; k++) {
            term *= offeredLoadErlangs / k;
            if (k < servers) {
                sumTerms += term;
            }
        }
        // ao sair do laço, term == a^servers / servers!
        double numerator = term * (servers / (servers - offeredLoadErlangs));
        return numerator / (sumTerms + numerator);
    }

    /** Wq em segundos. lambda e mu em unidades consistentes (ex.: req/s). */
    static double wq(double lambda, double mu, int servers) {
        double a = lambda / mu;
        if (a / servers >= 1.0) {
            throw new IllegalStateException("Sistema instável: rho >= 1");
        }
        return c(servers, a) / (servers * mu - lambda);
    }
}
```

Verificação: `ErlangC.c(10, 8.0)` deve retornar ≈ `0,409` — este é exatamente o valor conferido no gabarito da Seção 12 e cruzado por um segundo método (recursão de Erlang B) na Seção 11.

### 3.3 M/D/1: serviço determinístico

Quando o tempo de serviço é constante (variância zero) — rendering de frames, transações batch padronizadas:

$$W_q^{M/D/1} = \frac{\rho}{2\mu(1-\rho)} = \frac{1}{2} W_q^{M/M/1}$$

M/D/1 tem exatamente metade do tempo de espera do M/M/1, para a mesma utilização. A variância do serviço é responsável por metade da latência de fila em M/M/1. Reduzir a variabilidade do tempo de serviço (sem mudar a média) corta a latência de fila pela metade. Em sistemas JVM, isso significa:

- Eliminar pausas de GC longas (alta variância injetada no serviço).
- Separar trabalho pesado de trabalho leve em pools distintos.
- Usar circuit breakers para remover timeouts extremos (cauda).

### 3.4 A fórmula de Kingman para G/G/1

Para distribuições arbitrárias, a **aproximação de Kingman** (VUT — Variability-Utilization-Time):

$$W_q \approx \frac{\rho}{1-\rho} \cdot \frac{c_a^2 + c_s^2}{2} \cdot \frac{1}{\mu}$$

Onde `c_a` é o coeficiente de variação das chegadas (desvio padrão / média dos inter-arrival times) e `c_s` é o coeficiente de variação do serviço (desvio padrão / média do tempo de serviço).

**Para M/M/1:** `c_a = c_s = 1` → `Wq = ρ/(1-ρ) × 1/μ` ✓ (confirma a fórmula da Seção 3.1)
**Para M/D/1:** `c_a = 1, c_s = 0` → `Wq = ρ/(1-ρ) × 0,5/μ` ✓ (metade de M/M/1)

> **Nota terminológica:** esta é a fórmula de **Kingman** (G/G/1, 1961), também chamada **VUT**. Não confundir com a fórmula **P-K** (Pollaczek-Khinchine), específica para **M/G/1** (chegadas Poisson, `c_a = 1`), que não carrega o termo `c_a` — ver a derivação completa na Seção 11.1.

### 3.5 A distribuição de Wq — percentis fechados para M/M/1 e M/M/c

Até aqui, todas as fórmulas dão a **média** de Wq. Mas o Módulo 1.1.2 (Estatística) já estabeleceu que médias escondem cauda. Para M/M/c, a distribuição completa do tempo de espera tem forma fechada:

$$P(W_q \le t) = 1 - C(c, \rho)\, e^{-c\mu(1-\rho)t}, \qquad t \ge 0$$

$$P(W_q = 0) = 1 - C(c, \rho)$$

Para M/M/1 (`c=1`, e `C(1,ρ)=ρ`), isso se reduz à forma clássica `P(W_q \le t) = 1 - \rho e^{-\mu(1-\rho)t}`.

Invertendo para obter o percentil `p` (válido para `p ≥ 1 - C(c,ρ)`, isto é, além da massa de probabilidade em zero):

$$t_p = \frac{-\ln\!\left(\dfrac{1-p}{C(c,\rho)}\right)}{c\mu(1-\rho)}$$

**Aplicado ao Experimento 2 do lab (M/M/1, ρ=0,9, μ=50 req/s):** `C(1,0,9)=0,9`, `μ(1-ρ)=5/s=0,005/ms`.

| Percentil | Cálculo | Valor previsto |
|---|---|---|
| p50 | `-ln(0,5/0,9)/0,005` | ≈ 117,6 ms |
| p95 | `-ln(0,05/0,9)/0,005` | ≈ 578,1 ms |
| p99 | `-ln(0,01/0,9)/0,005` | ≈ 900,0 ms |

Compare com a média Wq=180ms (Seção 7.5): o p50 (117,6ms) é **menor** que a média — a distribuição é assimétrica à direita (massa em zero + cauda exponencial), exatamente o padrão que médias escondem.

> **Armadilha:** M/D/1 e distribuições bimodais **não têm** essa CDF fechada elementar. A exponencial é a única das três distribuições de serviço deste módulo com forma fechada simples para `Wq`. Para as outras, o laboratório (Seção 7) mede os percentis empiricamente — o que é, aliás, o que você faria em produção.

### 3.6 Relação com Little's Law e a USL (2.1.1)

```
Little's Law:  L = λ × W        (nº médio no sistema = throughput × tempo de resposta)
USL (2.1.1):   X(N) = throughput sob N unidades de concorrência

Combinação:
  Região linear de USL (N < N_max): X(N) cresce → com mesma fila L, W diminui
  N = N_max: X é máximo → W é mínimo dado L
  Região regressiva de USL (N > N_max): X(N) decresce → com mesma λ, L cresce → fila infla → p99 explode

Capacity planning combinado:
  1. USL responde: qual N (threads/pods) maximiza throughput?
  2. M/M/c responde: dado um c e uma taxa de chegada λ, qual é Wq?
  3. Combine: encontre o menor c (dentro do N_max de USL) que satisfaz o SLO de Wq.
```

O colapso de performance ocorre quando `N > N_max` do USL: λ constante, `X(N)` decrescente → `L = λ/X(N)` cresce → a fila infla — e é exatamente esse crescimento de fila que este módulo modela quantitativamente via `Lq` e `Wq`.

---

## 4. Funcionamento na JVM

### 4.1 O algoritmo real de crescimento do `ThreadPoolExecutor`

A suposição mais comum ao aplicar M/M/c a um pool Java é que "c" pode ser lido diretamente de `maximumPoolSize`, e que o pool cresce conforme a carga aumenta até esse limite. **Isso é falso na maioria das configurações.** O algoritmo real de `ThreadPoolExecutor.execute()` segue 4 passos, nesta ordem:

```mermaid
flowchart TD
    A[Nova task chega] --> B{Threads ativas menor que corePoolSize?}
    B -- Sim --> C[Cria nova core thread]
    B -- Não --> D{Fila aceita a task?}
    D -- Sim --> E[Enfileira. NÃO cria thread]
    D -- Não --> F{Threads ativas menor que maximumPoolSize?}
    F -- Sim --> G[Cria thread extra acima do core]
    F -- Não --> H[RejectedExecutionHandler]
```

O ponto crítico é o passo 2→3: **o pool só cria thread acima do `corePoolSize` quando a fila rejeita a task** — isto é, quando a fila está cheia (`ArrayBlockingQueue` ou `LinkedBlockingQueue` com capacidade limitada) ou quando é uma `SynchronousQueue` (capacidade zero, sempre "rejeita" se não houver consumidor esperando).

Com uma `LinkedBlockingQueue<>()` **sem capacidade declarada** — como a usada no `InstrumentedPool` da Seção 5.1 e no `QueueingLab` da Seção 7 — a fila **nunca rejeita**. O passo 2 sempre tem sucesso. O pool nunca avança para o passo 3. `maximumPoolSize` é configuração morta: o pool opera para sempre em `corePoolSize` threads, não importa quanto a fila cresça.

> **Armadilha (item 22 da lista de folclore do curso):** "`ThreadPoolExecutor` cresce até `maximumPoolSize` conforme a carga aumenta" é falso para a configuração mais comum. Com `Executors.newFixedThreadPool(n)` (fila ilimitada), core = max = n e o comportamento é irrelevante de qualquer forma. Mas com um pool construído manualmente com `core < max` e fila ilimitada, o mesmo problema aparece de forma silenciosa: você configura `maximumPoolSize=50` pensando em elasticidade, e o pool nunca passa de `corePoolSize`. Para elasticidade real, use `SynchronousQueue` (task só é aceita se há thread livre imediatamente) ou uma fila **limitada**, e trate o dimensionamento da fila como parte do modelo — filas maiores atrasam a decisão de crescer, o que se traduz em latência adicional antes que o "c" efetivo aumente.

### 4.2 Consequência para aplicar M/M/c a um pool real

Nos laboratórios deste módulo, `core == max` é usado **de propósito** — o "c" do modelo é fixo e igual ao `corePoolSize`, e não há ambiguidade. Ao aplicar o mesmo raciocínio a um pool de produção:

1. Se `core == max` (comum com `Executors.newFixedThreadPool`): `c = core`, sem surpresas.
2. Se `core < max` com fila ilimitada: **`c` efetivo é `core`**, mesmo que `max` seja maior — a fila absorve tudo antes que o pool cresça.
3. Se `core < max` com fila limitada ou `SynchronousQueue`: `c` varia dinamicamente entre `core` e `max`, e o modelo M/M/c com `c` fixo deixa de se aplicar sem adaptação — trate como um sistema com `c(t)` variável, ou modele o pior caso (`c = core`) e o melhor caso (`c = max`) separadamente.

### 4.3 HikariCP e o "c" de conexões de banco

O HikariCP não usa uma fila de threads — usa uma estrutura própria, o `ConcurrentBag`, para gerenciar o empréstimo de conexões entre threads concorrentes. Quando todas as conexões do pool estão emprestadas, uma thread que pede uma nova conexão bloqueia em `LockSupport.park()` (visível como evento JFR `jdk.ThreadPark`, Seção 5.2) até uma conexão ser devolvida ou o timeout de aquisição expirar — caso em que o HikariCP lança `SQLTransientConnectionException` (não uma classe `PoolInitializationException`, que é exclusiva de falha de inicialização do pool). Para este modelo, "c" é o tamanho do pool de conexões (`maximumPoolSize` do HikariCP é, ao contrário do `ThreadPoolExecutor`, o número real e fixo de conexões — não há distinção core/max no HikariCP).

### 4.4 Nota sobre Virtual Threads

Com virtual threads (JEP 444), o número de threads de plataforma deixa de ser o limite direto de concorrência para trabalho I/O-bound — a JVM pode montar milhões de virtual threads sobre um pool pequeno de carrier threads. Isso desloca o "c" que importa: para um serviço que só espera em I/O, o gargalo de M/M/c passa a ser o recurso downstream (pool de conexões de banco, limite de um serviço externo), não mais o número de threads da aplicação. Este módulo não aprofunda virtual threads — tratadas no Pilar 5 — mas o princípio de identificar o "c" **efetivo** (Seção 2.4) se aplica igualmente: com virtual threads, é ainda mais fácil confundir "threads que existem" com "unidades que processam em paralelo de fato".

---

## 5. Ferramentas e Instrumentação

### 5.1 Instrumentando um `ExecutorService`

```java
// InstrumentedPool.java — coleta de dados de fila + previsão M/M/c
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class InstrumentedPool {
    private final ThreadPoolExecutor executor;
    private final AtomicLong totalRequests = new AtomicLong();
    private final AtomicLong totalServiceNanos = new AtomicLong();
    private final AtomicLong totalQueueNanos = new AtomicLong();

    public InstrumentedPool(int threads) {
        // core == max: elimina a ambiguidade da Seção 4.1 — "c" é fixo por construção.
        executor = new ThreadPoolExecutor(
            threads, threads, 0L, TimeUnit.MILLISECONDS,
            new LinkedBlockingQueue<>()
        );
    }

    public <T> Future<T> submit(Callable<T> task) {
        long queueStart = System.nanoTime();
        totalRequests.incrementAndGet();

        return executor.submit(() -> {
            long serviceStart = System.nanoTime();
            totalQueueNanos.addAndGet(serviceStart - queueStart);
            try {
                return task.call();
            } finally {
                totalServiceNanos.addAndGet(System.nanoTime() - serviceStart);
            }
        });
    }

    public void printMetrics(double elapsedSeconds) {
        long reqs = totalRequests.get();
        double lambda = reqs / elapsedSeconds;
        double avgServiceMs = (totalServiceNanos.get() / (double) reqs) / 1e6;
        double avgQueueMs = (totalQueueNanos.get() / (double) reqs) / 1e6;
        double mu = 1000.0 / avgServiceMs;
        int c = executor.getCorePoolSize();
        double rho = lambda / (c * mu);

        System.out.printf("lambda=%.1f req/s | mu=%.1f req/s/thread | c=%d | rho=%.3f%n",
            lambda, mu, c, rho);
        System.out.printf("Wq(medido)=%.2fms | W(medido)=%.2fms%n",
            avgQueueMs, avgQueueMs + avgServiceMs);

        // Previsão M/M/c via ErlangC.wq (Secao 3.2.2) — importar do mesmo pacote.
        double wqPredictedSec = ErlangC.wq(lambda, mu, c);
        System.out.printf("Wq(M/M/c previsto)=%.2fms%n", wqPredictedSec * 1000);
    }
}
```

`ErlangC` é a classe definida na Seção 3.2.2 — mesmo pacote, sem dependência externa. Este é o gap que o módulo original deixava aberto: `erlangCWq` era chamado sem nunca ser definido.

### 5.2 JFR para medir tempo de fila em thread pools

```bash
jcmd <pid> JFR.start \
  name=queueing \
  settings=profile \
  filename=queueing.jfr \
  duration=60s
```

| Situação | Estado da thread | Evento JFR correto |
|---|---|---|
| Entrada em `synchronized` disputada (contenção de lock) | `BLOCKED` | `jdk.JavaMonitorEnter` |
| `Object.wait()` | `WAITING` | `jdk.JavaMonitorWait` |
| `j.u.c.` em geral — **incluindo espera de thread pool e connection pool** | `TIMED_WAITING` | `jdk.ThreadPark` |

> **Armadilha:** o evento `jdk.MonitorWait` **não existe** em nenhuma versão do JDK. "Contenção em locks" (a espera para entrar num `synchronized`) é `jdk.JavaMonitorEnter`; `Object.wait()` é `jdk.JavaMonitorWait`. A espera por uma thread ou conexão de um pool não é entrada em monitor — é `LockSupport.park()`, e aparece como `jdk.ThreadPark`, com a thread em `TIMED_WAITING`, não `BLOCKED`. Os três eventos têm `threshold` de **20 ms** em `default.jfc` e **10 ms** em `profile.jfc`: contenção de granularidade fina (poucos milissegundos) é invisível sem reduzir o limiar via `jfr configure`.

```java
// Analisar distribuição de tempos de espera em thread pool com JFR
import jdk.jfr.consumer.RecordingFile;
import java.nio.file.Path;

RecordingFile rf = new RecordingFile(Path.of("queueing.jfr"));
rf.readAllEvents().stream()
    .filter(e -> e.getEventType().getName().equals("jdk.ThreadPark"))
    .mapToLong(e -> e.getDuration().toNanos())
    .summaryStatistics();
```

Para granularidade fina (esperas abaixo de 10ms), reduza o limiar antes de gravar:

```bash
jfr configure --input profile.jfc --output queueing-fino.jfc \
    jdk.ThreadPark#threshold=1ms \
    jdk.JavaMonitorEnter#threshold=1ms
jcmd <pid> JFR.start name=queueing settings=queueing-fino.jfc duration=60s filename=queueing.jfr
```

### 5.3 Métricas de sistema operacional e JMX

```bash
# Tamanho da run queue do OS (proxy de over-subscription); vmstat imprime
# duas linhas de cabeçalho, por isso NR>2
vmstat 1 | awk 'NR>2{print "runq:", $1, "blocked:", $2}'

# Threads BLOCKED (aguardando monitor) — jstack/Thread.print NÃO lista
# virtual threads; use jcmd Thread.dump_to_file -format=json se a aplicação as usa.
jcmd <pid> Thread.print | awk '/java.lang.Thread.State: BLOCKED/{count++} END{print "BLOCKED:", count}'

# HikariCP expõe o pool via MXBean JMX (com.zaxxer.hikari:type=Pool (<poolName>)),
# não via flags da JVM — jcmd VM.flags não tem relação com métricas de bibliotecas
# de terceiros. Leitura real:
#   jconsole <pid>  →  MBeans  →  com.zaxxer.hikari  →  Pool (<poolName>)
# ou, se Micrometer estiver configurado (Spring Boot Actuator):
curl -s localhost:8080/actuator/metrics/hikaricp.connections.active
```

---

## 6. Metodologia Prática

### 6.1 Estimando λ (taxa de chegada)

Medir o número de requests em uma janela de tempo estável. Evitar períodos de rampa de carga.

```python
def estimate_lambda(request_timestamps, window_seconds=60):
    """timestamps: lista de unix timestamps dos requests"""
    in_window = [t for t in request_timestamps
                 if t >= max(request_timestamps) - window_seconds]
    return len(in_window) / window_seconds
```

### 6.2 Estimando μ (taxa de serviço) sem contaminação

Média do tempo de serviço de requests **completos**, medida com o servidor **não saturado** (ρ < 0,3, para minimizar o efeito da fila na medição).

> **Armadilha crítica:** medir μ sob carga alta é medir `W` (tempo total no sistema), não `1/μ` (tempo de serviço puro). A fila inflaciona o tempo observado. Sempre medir μ em baixa utilização, ou isoladamente (chamando o componente de serviço fora do caminho de fila).

> **Checkpoint:** por que medir μ com ρ = 0,8 dá um valor inflado (μ aparente menor que o real)?
>
> **Resposta:** porque o tempo observado por requisição já inclui a espera na fila (`W = Wq + 1/μ`), não apenas o serviço (`1/μ`). Com `ρ=0,8`, `Wq` já é 4× o tempo de serviço (Seção 3.1) — a "taxa de serviço" calculada a partir de `W` estaria subestimando μ em várias vezes.

### 6.3 Estimando c (número de servidores efetivos)

Para pools de threads, "c" é o número de threads que conseguem processar simultaneamente — não o tamanho nominal do pool (Seção 2.4 e Seção 4). Se 20 de 100 threads estão sempre bloqueadas em I/O, `c_efetivo = 80`.

```bash
jcmd <pid> Thread.print | grep "java.lang.Thread.State:" | sort | uniq -c
```

### 6.4 Validando o modelo

```python
def validate_model(lambda_measured, mu_measured, c, Wq_measured_ms, W_measured_ms):
    """Compara previsões do modelo com medições reais."""
    result = mm_c_metrics(lambda_measured, mu_measured, c)

    print(f"rho = {result['rho']:.3f}")
    print(f"Wq: previsto={result['Wq_ms']:.2f}ms, medido={Wq_measured_ms:.2f}ms")
    print(f"W:  previsto={result['W_ms']:.2f}ms, medido={W_measured_ms:.2f}ms")

    error_Wq = abs(result['Wq_ms'] - Wq_measured_ms) / Wq_measured_ms
    if error_Wq > 0.3:
        print(f"Erro de {error_Wq:.1%} em Wq — modelo pode não se aplicar.")
        print("Verifique: chegadas não-Poisson? Serviço com alta variância?")
        print("Considere Kingman G/G/1 com c_a e c_s medidos (Secao 3.4).")
```

**Erro < 30% é o limiar prático** para considerar o modelo M/M/c aplicável sem ajuste; acima disso, meça `c_s` (Seção 6.5) e refaça a previsão com Kingman.

### 6.5 Medindo c_s (coeficiente de variação do serviço)

Causas comuns de alta variância (`c_s > 1`) em sistemas JVM: pausas de GC durante o processamento, cache misses intermitentes (L3 ou banco), lock contention esporádica, desotimização de JIT em hot paths.

```python
import numpy as np

service_times_ms = [...]  # amostras reais de tempo de serviço

mean = np.mean(service_times_ms)
std = np.std(service_times_ms)   # populacional; com milhares de amostras a
                                  # diferença para o desvio amostral é desprezível
c_s = std / mean

print(f"média: {mean:.2f}ms, std: {std:.2f}ms, c_s: {c_s:.3f}")
# c_s < 0.5: quase determinístico (M/D/1 ou G/G/1 com c_s baixo)
# c_s ~ 1.0: exponencial (M/M/1 se aplica bem)
# c_s > 1.5: cauda pesada — o modelo subestima drasticamente os percentis altos
```

A Seção 7 mostra a versão Java disso, corrigida para calcular o desvio padrão de verdade a partir das amostras coletadas (não um placeholder).

### 6.6 Dimensionando pools para um SLO

```python
def min_threads_for_slo(lam, mu, W_slo_ms):
    """Encontra o menor c onde W <= W_slo_ms"""
    for c in range(1, 1000):
        try:
            result = mm_c_metrics(lam, mu, c)
            if result['W_ms'] <= W_slo_ms:
                return c, result
        except ValueError:
            continue  # sistema instável para este c
    return None, None

c_min, metrics = min_threads_for_slo(lam=1000, mu=50, W_slo_ms=25)
print(f"Threads mínimas para SLO de 25ms: {c_min}")
print(f"rho resultante: {metrics['rho']:.3f}")
```

> **Insight:** mais threads do que o necessário para o SLO desperdiça recursos; menos threads viola o SLO. O modelo permite calcular o ponto ótimo sem testar empiricamente todos os valores de c.

Para pools de **conexões de banco** especificamente, o HikariCP publica uma fórmula empírica independente deste modelo, útil como sanity check: `pool_size = Tn × (Cm - 1) + 1`, onde `Tn` é o número de threads da aplicação que pedem conexão simultaneamente e `Cm` é quantas conexões cada thread usa por vez tipicamente (quase sempre 1). Ela converge para números pequenos (dezenas, não centenas) para a maioria das cargas OLTP — ver referência completa na Seção 14.

### 6.7 O efeito da redução de variância

**Tabela — fator multiplicativo de Wq relativo ao M/M/1 de mesma ρ**, via Kingman (`(1+c_s²)/2`). Este fator **não depende de ρ** — ele cancela nos dois lados da razão `Wq(c_s) / Wq(c_s=1)` — então a tabela vale para qualquer nível de utilização, contanto que a mesma ρ seja usada nos dois lados da comparação:

| c_s | Fator sobre Wq (M/M/1 = 1,0) | Interpretação |
|-----|----------------------|---------------|
| 0,0 | 0,50× | Determinístico (M/D/1) |
| 0,5 | 0,62× | Baixa variância |
| 1,0 | 1,00× | M/M/1 (referência) |
| 1,5 | 1,62× | Alta variância (GC esporádico) |
| 2,0 | 2,50× | Muito alta (queries bimodais) |
| 3,0 | 5,00× | Cauda pesada severa |

**Estratégias para reduzir c_s em JVM:**
- **ZGC ou Shenandoah generacionais:** eliminam pausas longas de GC (reduzem cauda). No baseline (JDK 25), ZGC é generacional por padrão (JEP 474) e Shenandoah generacional é product (JEP 521).
- **Separação de workloads:** pool dedicado para queries lentas, evitando que uma query lenta bloqueie slots do pool para requests rápidos.
- **Timeouts agressivos:** remover cauda extrema via circuit breaker.
- **Quota de recursos:** `cgroups` para limitar bursts de CPU que introduzem variância.

### 6.8 ρ_máx por perfil de carga

O throughput máximo teórico é `c × μ` (100% de utilização), mas operar com ρ próximo de 1 é latência inaceitável (Seção 3.1). Capacidade **útil**:

| Perfil | ρ_máx recomendado | Justificativa |
|---|---|---|
| Serviços síncronos (APIs, latência importa) | 0,70 | Wq já em ~2,3× o tempo de serviço; margem para picos |
| Processamento assíncrono (filas, latência importa menos) | 0,85 | Aceita Wq maior em troca de utilização de recursos |
| Batch / background | 0,95 | Latência de item individual não é a métrica relevante |

---

## 7. Hands-on / Laboratório

### 7.1 Objetivo

Validar empiricamente as previsões de M/D/1, M/M/1, M/M/c e Kingman, medindo **média e percentis** (p50/p95/p99) — não apenas a média — e identificando quando o modelo exponencial subestima a latência real sob alta variância de serviço.

### 7.2 Ambiente

```
JDK: OpenJDK 25 LTS
OS: Linux x86-64
RAM: 2 GB mínimo
Tempo esperado: 90 minutos
```

### 7.3 Código do sistema sob teste

```java
// QueueingLab.java
import java.util.concurrent.*;
import java.util.*;

public class QueueingLab {

    enum ServiceMode { DETERMINISTIC, EXPONENTIAL, HIGH_VARIANCE }

    static ThreadLocalRandom rng = ThreadLocalRandom.current();

    /** Fator multiplicador do tempo de serviço; o tempo alvo é factor * meanMs. */
    static long targetServiceNanos(ServiceMode mode, double meanMs) {
        double factor = switch (mode) {
            case DETERMINISTIC -> 1.0;
            case EXPONENTIAL -> -Math.log(rng.nextDouble());
            // Bimodal com média EXATAMENTE preservada:
            // 0.9 * (5/9) + 0.1 * 5.0 = 0.5 + 0.5 = 1.0
            // (o código original usava 0.5/5.0, cuja média real era 0.95x — viés
            // sistemático de -5% sobre a média nominal usada para calcular mu e rho)
            case HIGH_VARIANCE -> rng.nextDouble() < 0.9 ? (5.0 / 9.0) : 5.0;
        };
        return (long) (factor * meanMs * 1e6);
    }

    static void sleepNanos(long ns) throws InterruptedException {
        Thread.sleep(ns / 1_000_000, (int) (ns % 1_000_000));
    }

    public static void main(String[] args) throws Exception {
        double lambda = Double.parseDouble(args[0]);   // req/s
        int c = Integer.parseInt(args[1]);              // threads
        double meanServiceMs = Double.parseDouble(args[2]);
        ServiceMode mode = ServiceMode.valueOf(args[3].toUpperCase());
        int durationSecs = 60;

        ThreadPoolExecutor pool = new ThreadPoolExecutor(
            c, c, 0, TimeUnit.SECONDS,
            new LinkedBlockingQueue<>()
        );

        // Amostras individuais (nao so soma/media) -- necessarias para
        // desvio padrao real e percentis (Secao 3.5 / 6.5).
        List<Long> queueMs = Collections.synchronizedList(new ArrayList<>());
        List<Long> serviceMs = Collections.synchronizedList(new ArrayList<>());

        long startTime = System.nanoTime();
        long endTime = startTime + (long) (durationSecs * 1e9);

        // Gerador de carga open-loop (Poisson) -- ver Modulo 2.1.3 para por que
        // isso importa: closed-loop mascararia exatamente a cauda que medimos aqui.
        while (System.nanoTime() < endTime) {
            long arrivalTime = System.nanoTime();
            pool.submit(() -> {
                long serviceStart = System.nanoTime();
                long queueNs = serviceStart - arrivalTime;
                try {
                    long targetNs = targetServiceNanos(mode, meanServiceMs);
                    sleepNanos(targetNs);
                    long serviceNs = System.nanoTime() - serviceStart;
                    queueMs.add(queueNs / 1_000_000);
                    serviceMs.add(serviceNs / 1_000_000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });

            long interArrivalNs = (long) (-Math.log(rng.nextDouble()) / lambda * 1e9);
            sleepNanos(interArrivalNs);
        }

        pool.shutdown();
        pool.awaitTermination(30, TimeUnit.SECONDS);

        double mu = 1000.0 / meanServiceMs;
        double rho = lambda / (c * mu);

        List<Long> sortedQueue = new ArrayList<>(queueMs);
        Collections.sort(sortedQueue);

        double meanQueue = average(queueMs);
        double meanService = average(serviceMs);
        double stdService = stddev(serviceMs, meanService);
        double cs = stdService / meanService;

        System.out.printf("=== Resultados ===%n");
        System.out.printf("Mode: %s | lambda=%.1f | c=%d | mu=%.1f | rho=%.3f%n",
            mode, lambda, c, mu, rho);
        System.out.printf("Completed: %d requests%n", sortedQueue.size());
        System.out.printf("Wq medido: avg=%.2fms p50=%.2fms p95=%.2fms p99=%.2fms%n",
            meanQueue,
            percentile(sortedQueue, 0.50),
            percentile(sortedQueue, 0.95),
            percentile(sortedQueue, 0.99));
        System.out.printf("W  medido: avg=%.2fms%n", meanQueue + meanService);
        System.out.printf("c_s medido (servico): mean=%.3fms std=%.3fms c_s=%.3f%n",
            meanService, stdService, cs);
    }

    static double average(List<Long> xs) {
        if (xs.isEmpty()) return 0.0;
        long sum = 0;
        for (long x : xs) sum += x;
        return (double) sum / xs.size();
    }

    /** Desvio padrao populacional via soma de quadrados das amostras reais. */
    static double stddev(List<Long> xs, double mean) {
        if (xs.isEmpty()) return 0.0;
        double sumSq = 0.0;
        for (long x : xs) {
            double d = x - mean;
            sumSq += d * d;
        }
        return Math.sqrt(sumSq / xs.size());
    }

    /** Percentil por nearest-rank sobre lista ja ordenada. */
    static double percentile(List<Long> sorted, double p) {
        if (sorted.isEmpty()) return 0.0;
        int idx = (int) Math.ceil(p * sorted.size()) - 1;
        idx = Math.max(0, Math.min(sorted.size() - 1, idx));
        return sorted.get(idx);
    }
}
```

O que mudou em relação a uma versão ingênua: (1) o fator de `HIGH_VARIANCE` preserva a média nominal exatamente (`0,9×5/9 + 0,1×5 = 1,0`); (2) `c_s` é calculado a partir de amostras reais via soma de quadrados, não de um placeholder que reusava `getSum()`; (3) percentis p50/p95/p99 são reportados, não só a média.

### 7.4 Experimentos

```bash
javac QueueingLab.java

# Experimento 1: M/D/1 (serviço determinístico), rho=0.9
java QueueingLab 45 1 20.0 DETERMINISTIC

# Experimento 2: M/M/1 (serviço exponencial), mesma rho
java QueueingLab 45 1 20.0 EXPONENTIAL

# Experimento 3: alta variância (media preservada em 20ms), rho=0.9
java QueueingLab 45 1 20.0 HIGH_VARIANCE

# Experimento 4: M/M/5 com mesma carga total por servidor, rho=0.9
java QueueingLab 225 5 20.0 EXPONENTIAL
```

### 7.5 Previsões analíticas (registradas antes da execução)

**Experimento 3 — recalculando o c_s real da distribuição corrigida:** com fatores `5/9` (90%) e `5,0` (10%) sobre uma média de 20ms, `mean_low = 11,11ms`, `mean_high = 100ms`. `E[X²] = 0,9×123,46 + 0,1×10.000 = 1.111,11`; `Var = 1.111,11 - 400 = 711,11`; `std = 26,67ms`; `c_s = 26,67/20 = 1,333 = 4/3`. Kingman: `Wq ≈ 9 × (1+(4/3)²)/2 × 20ms = 9 × 1,3889 × 20 = 250,0ms`.

**Experimento 4 — Erlang C(5, a=4,5):** por soma direta (Seção 3.2, verificado também por recursão de Erlang B na Seção 11.1) `C ≈ 0,7625`; `Wq = 0,7625/(5×50-225) = 0,7625/25 = 30,5ms`. Distribuição fechada (Seção 3.5): `P(Wq=0)=1-C=0,2375`; `c\mu(1-\rho)=25/s=0,025/ms` → `p50≈16,9ms`, `p95≈109,0ms`, `p99≈173,3ms`.

| Experimento | Wq previsto (média) | Percentis previstos | Tolerância |
|---|---|---|---|
| M/D/1, ρ=0,9 | `0,5 × 9 × 20 = 90ms` | sem CDF fechada simples (Seção 3.5) | ±20% |
| M/M/1, ρ=0,9 | `9 × 20 = 180ms` | p50≈117,6ms / p95≈578,1ms / p99≈900,0ms | ±20% (média), ±30% (percentis) |
| HIGH_VARIANCE, c_s=4/3, ρ=0,9 | Kingman: `250,0ms` | sem CDF fechada simples (bimodal) | ordem de grandeza (±40%) |
| M/M/5, ρ=0,9 | Erlang C: `30,5ms` | p50≈16,9ms / p95≈109,0ms / p99≈173,3ms | ±25% (média), ±30% (percentis) |

> **Armadilha:** a tolerância de percentis é mais larga que a da média por uma razão estrutural, não por descuido: em 60s a `λ=45req/s`, há ~2.700 amostras — o p99 depende de apenas ~27 delas. Dobrar a duração do experimento reduz esse ruído; é o mesmo problema de tamanho de amostra na cauda que o Módulo 2.1.3 (Coordinated Omission) trata em profundidade.

Se os Experimentos 1 e 2 ficarem dentro de suas tolerâncias e o Experimento 3 mostrar latência claramente maior que o Experimento 2 (apesar de mesma ρ e mesma média nominal de serviço), você validou empiricamente que variância — não só utilização — determina a cauda.

---

## 8. Casos Reais

### 8.1 O pool de conexões que nunca era suficiente

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um time configurou HikariCP com `maximumPoolSize=50` em um serviço com 20 instâncias, todas apontando para o mesmo PostgreSQL.

Carga: 200 req/s por instância → 4.000 req/s totais no banco. Tempo médio de query: 15ms. Conexões simultâneas necessárias por Little's Law: `L = λ × W = 4.000 × 0,015 = 60` conexões. O banco estava configurado com `max_connections=100`.

Com 20 instâncias × 50 conexões = 1.000 conexões tentando se conectar a um banco de 100. O banco rejeitava 900 tentativas; o HikariCP tentava reconectar, amplificando a carga.

**Cálculo correto, com margem:** `pool_por_instância = (max_connections_banco × 0,8) / num_instâncias = (100 × 0,8) / 20 = 4` conexões por instância — não 50.

Com `maximumPoolSize=4`, o sistema ficou estável: `L=60` conexões simultâneas necessárias cabiam nas `20×4=80` disponíveis, com folga, e o banco não era sobrecarregado.

**Checagem independente via a regra do HikariCP:** com `Tn` (threads pedindo conexão por instância) da ordem de dezenas e `Cm=1` (uma conexão por operação), a fórmula do próprio HikariCP (`pool_size = Tn×(Cm-1)+1`) converge, para a maioria dos workloads OLTP, para um pool pequeno — na mesma ordem de grandeza do resultado via Little's Law acima. As duas contas concordando é o tipo de validação cruzada que dá confiança na correção antes de aplicá-la em produção. Ver a fórmula completa e a fonte na Seção 14.

### 8.2 Modelando o impacto de GC no SLO antes de trocar o coletor

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os coeficientes de variação abaixo são plausíveis para a diferença entre G1 e ZGC, mas ilustram o método — não são medição de um sistema específico.

Antes de migrar de G1 para ZGC em produção, um time usou Kingman para **quantificar o impacto esperado antes de mudar qualquer coisa**:

- **G1:** tempo médio de serviço = 5ms, desvio padrão = 8ms (pausas de GC de até 40ms ocasionais) → `c_s = 1,6`
- **ZGC (generacional, default desde JEP 474):** tempo médio de serviço = 5ms, desvio padrão = 0,5ms (pausas sub-ms) → `c_s = 0,1`

Com ρ = 0,75 e serviço médio de 5ms:

```
G1:  Wq ≈ 3 × (1+1,6²)/2 × 5ms = 3 × 1,78 × 5 = 26,7ms
     (1+1,6²)/2 = (1+2,56)/2 = 1,78

ZGC: Wq ≈ 3 × (1+0,1²)/2 × 5ms = 3 × 0,505 × 5 = 7,6ms
```

O modelo previu uma redução de Wq de ~72% (`(26,7-7,6)/26,7 = 71,5%`), **antes** de qualquer mudança em produção. Este é o tipo de estimativa que justifica ou não o esforço de migração com números, em vez de "ZGC é mais moderno". A validação real exige medir Wq após a migração e comparar com esta previsão usando o protocolo de validação da Seção 6.4 (erro < 30%) — é esse protocolo, não uma afirmação de resultado sem fonte, que decide se a migração de fato entregou o que o modelo previu.

---

## 9. Anti-patterns

### 9.1 "Nossa utilização é 40%, estamos bem"

A utilização média esconde a distribuição temporal. Um sistema com 40% de utilização média pode ter picos de 95% durante 10% do tempo — e é nesses 10% que os SLOs são violados.

**Solução:** analisar utilização no percentil 95 da carga, não na média. Aplicar M/M/1 (ou M/M/c) com ρ baseado no P95 de carga estima a latência de cauda durante picos.

### 9.2 Tamanho de thread pool baseado em "parece bom"

Pools dimensionados por intuição (ou pelo valor padrão do framework) raramente são ótimos. Spring Boot usa por padrão Tomcat com 200 threads — razoável para serviços I/O-bound com tempo de serviço longo, excessivo para serviços CPU-bound rápidos, onde causa overhead de context switching.

**Solução:** aplicar M/M/c com os parâmetros medidos do serviço (Seção 6).

### 9.3 Assumir que `maximumPoolSize` é o "c" do modelo

Consequência direta da Seção 4.1: configurar `core < max` com fila ilimitada e assumir que o pool vai crescer sob carga. Ele não vai. O "c" efetivo é `core`, e a previsão de M/M/c usando `max` será sistematicamente otimista. **Solução:** confirmar `core == max` (pool com "c" fixo, previsível) ou usar fila limitada/`SynchronousQueue` e modelar `c` como variável entre os dois extremos.

### 9.4 Ignorar o efeito de Little's Law na fila cheia

Quando um thread pool tem fila limitada (`ArrayBlockingQueue(1000)`), requests rejeitados quando a fila está cheia não aparecem nas métricas de latência — aparecem como erros. Isso mascara saturação: a latência medida parece boa porque os requests mais lentos foram descartados, não processados.

```bash
# HikariCP: hikaricp.connections.timeout.total crescente indica
# pool saturado e descartando tentativas de conexão
```

### 9.5 Confundir throughput máximo com capacidade útil

O throughput máximo teórico é `c × μ` (100% de utilização); operando com ρ próximo de 1, a latência é inaceitável. A capacidade útil segue a tabela da Seção 6.8.

---

## 10. Checklist Operacional

**Antes de medir os parâmetros:**
- [ ] μ medido com ρ < 0,3, para não contaminar com tempo de espera (Seção 6.2)?
- [ ] c contabiliza apenas threads/servidores livres de bloqueio (não o tamanho nominal do pool, Seção 2.4/6.3)?
- [ ] λ medido em janela estável, sem rampa de carga (Seção 6.1)?
- [ ] Para `ThreadPoolExecutor`: `core == max` confirmado, ou o comportamento de fila-antes-de-crescer (Seção 4.1) foi considerado?

**Ao aplicar o modelo:**
- [ ] `ρ = λ/(cμ) < 1` (sistema estável)?
- [ ] Erro entre Wq previsto e medido < 30%? Se não, meça `c_s` real e refaça com Kingman (Seção 6.5).
- [ ] `c_s` calculado a partir de amostras reais (soma de quadrados ou lista), não assumido igual a 1?
- [ ] Percentis (p50/p95/p99) comparados — não apenas a média (Seção 3.5/7.5)?

**Ao instrumentar com JFR:**
- [ ] Evento correto por tipo de espera: `BLOCKED`→`jdk.JavaMonitorEnter`, `Object.wait()`→`jdk.JavaMonitorWait`, pool/`j.u.c.`→`jdk.ThreadPark` (Seção 5.2)?
- [ ] `threshold` do evento reduzido via `jfr configure` se a contenção esperada for de granularidade fina (< 10-20ms)?

**Ao validar em produção:**
- [ ] Comparação feita contra medição real, com ambiente e tolerância declarados (Seção 6.4)?
- [ ] Decisão de capacidade combina M/M/c (latência) com USL 2.1.1 (throughput agregado), não apenas um dos dois (Seção 3.6)?

---

## 11. Deep Dive

### 11.1 Kingman vs. Pollaczek-Khinchine — e uma segunda forma de calcular Erlang C

A fórmula P-K clássica dá o número médio na fila para **M/G/1** (chegadas Poisson, serviço geral):

$$L_q^{M/G/1} = \frac{\rho^2 (1 + c_s^2)}{2(1-\rho)}$$

Note que ela não tem termo `c_a` — porque M/G/1 já assume chegadas Poisson (`c_a = 1` embutido). Kingman generaliza para **G/G/1** (chegadas quaisquer), reintroduzindo `c_a` explicitamente:

$$W_q^{G/G/1} \approx \frac{\rho}{1-\rho}\cdot\frac{c_a^2+c_s^2}{2}\cdot\frac{1}{\mu}$$

Fazendo `c_a=1` em Kingman e convertendo `Wq` para `Lq` via Little's Law (`Lq = λWq`), as duas fórmulas coincidem — Kingman contém P-K como caso particular, do mesmo modo que USL contém Amdahl como caso particular (Módulo 2.1.1, Seção 2.2).

**Verificação cruzada de Erlang C via recursão de Erlang B.** A fórmula de Erlang C da Seção 3.2 pode ser numericamente instável para `c` grande (potências e fatoriais de `a` crescem rápido). Uma forma alternativa, numericamente estável, usa a recursão de Erlang B:

$$B(0,a) = 1, \qquad B(n,a) = \frac{a \cdot B(n-1,a)}{n + a \cdot B(n-1,a)}$$

$$C(c,a) = \frac{c \cdot B(c,a)}{c - a\,(1 - B(c,a))}$$

Aplicando a `c=10, a=8` (o caso do gabarito da Seção 12): a recursão dá `B(10,8) ≈ 0,12168`, e `C(10,8) = 10×0,12168 / (10 - 8×(1-0,12168)) = 1,2168 / 2,9734 ≈ 0,4092` — o mesmo valor obtido pela soma direta na Seção 3.2, dentro do arredondamento. É esta dupla verificação, e não apenas rodar o código uma vez, que sustenta o gabarito da Seção 12.

### 11.2 Multi-recurso: quando "c" não é a única fila

Em sistemas reais, uma requisição frequentemente atravessa múltiplas filas em série (thread pool da aplicação → pool de conexões de banco → fila do lado do banco). Para recursos em série, os tempos de espera se **somam**: `Wq_total ≈ Wq_app + Wq_db`. Isso significa que dimensionar apenas o pool de threads da aplicação para o SLO, ignorando o pool de conexões, subestima sistematicamente o Wq total — o mesmo tipo de composição discutido para σ na USL (Módulo 2.1.1, Seção 11.1), aplicado agora a filas em vez de contenção.

### 11.3 Por que a distribuição de Wq tem massa em zero

A fórmula `P(W_q=0) = 1-\rho` (M/M/1) ou `1-C(c,\rho)` (M/M/c) reflete que uma fração das chegadas encontra o sistema livre e não espera nada. É por isso que `p50` pode ser **menor** que a média (Seção 3.5): a distribuição de Wq é uma mistura entre "não esperou" (massa discreta em zero) e "esperou algo, com distribuição de cauda exponencial". Médias de distribuições assim são dominadas pela cauda, não pelo caso típico — a mesma lição do Módulo 1.1.2 aplicada aqui a uma fórmula fechada, em vez de a uma amostra empírica.

---

## 12. Exercícios

### Básico

**1. Cálculo:** um serviço tem μ = 100 req/s por thread e λ = 800 req/s. Com c = 10 threads, calcule: (a) ρ, (b) se o sistema é estável, (c) Wq previsto pelo M/M/c (use a fórmula de Erlang C da Seção 3.2 ou o código), (d) quantas threads mínimas para Wq ≤ 5ms.

### Intermediário

**2. Diagnóstico:** um sistema tem ρ = 0,6 mas a latência de p99 é 10× o tempo médio de serviço. Que parâmetro do modelo de Kingman explica isso? Como você identificaria e reduziria o problema?

**3. Por quê:** por que o modelo M/D/1 tem exatamente metade do tempo de fila do M/M/1? Descreva intuitivamente o mecanismo físico que justifica essa diferença.

**4. O que aconteceria se:** você duplica o número de threads de 10 para 20, mantendo λ e μ constantes. Antes de calcular, descreva qualitativamente o que acontece com ρ, Wq e a probabilidade de esperar na fila (Erlang C). Depois confirme calculando.

### Avançado

**5. Projeto:** um time quer definir um SLO de p99 ≤ 50ms para um serviço. Eles sabem que μ = 200 req/s e o tráfego de pico é λ = 3.000 req/s com c_s = 1,5. Use Kingman para estimar o número mínimo de threads necessárias, e explique por que o modelo M/M/c puro seria otimista neste caso.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
- (a) ρ = 800 / (10 × 100) = 0,8
- (b) ρ = 0,8 < 1 → estável
- (c) `a = λ/μ = 8`. Por soma direta (Seção 3.2) ou recursão de Erlang B (Seção 11.1): `C(10, a=8) ≈ 0,409`. `Wq = C/(c·μ-λ) = 0,409/(1000-800) = 0,409/200 = 0,002045s ≈ 2,05ms`.
- (d) Testando c=9: `ρ = 800/900 = 0,889`. `C(9, a=8) ≈ 0,653` (mesma verificação dupla). `Wq = 0,653/(900-800) = 0,00653s ≈ 6,53ms > 5ms` — viola o SLO. Para c=10: `2,05ms ≤ 5ms` — atende. **Mínimo: 10 threads.**

*(Nota: uma versão anterior deste gabarito trazia `C(10,8)≈0,567` e `C(9,8)≈0,74`, incompatíveis com o próprio código de Erlang C do módulo — ver Changelog da Reescrita ao final. Os valores acima foram conferidos por dois métodos independentes.)*

**Q2:**
O parâmetro é `c_s` (coeficiente de variação do serviço). Quando `c_s >> 1`, Kingman prevê `Wq ≈ ρ/(1-ρ) × (1+c_s²)/2 × 1/μ`, que pode superar em muito a previsão do M/M/1 (`c_s=1`). Para identificar: medir o histograma dos tempos de serviço e calcular `std/mean` (Seção 6.5). Para reduzir: separar workloads bimodais em pools distintos, usar circuit breaker para descartar cauda extrema, reduzir pausas de GC (fonte comum de `c_s` alto em JVM — Seção 6.7).

**Q3:**
No M/M/1, quando um item chega e encontra o servidor ocupado, precisa esperar não só o item em serviço, mas o **tempo residual** desse serviço — que por ser exponencial (sem memória) tem, em média, o mesmo valor esperado `1/μ` do serviço completo, e pode ser arbitrariamente longo. No M/D/1, o tempo residual de um item em serviço é no máximo `1/μ` e, em média, `1/(2μ)` (metade do tempo de serviço, porque é determinístico e uniforme ao longo dele). Essa diferença no "tempo de catch-up" é exatamente o fator 2 que separa as duas fórmulas.

**Q4:**
Com c dobrando de 10 para 20, `ρ` cai de 0,8 para 0,4. A probabilidade de esperar (Erlang C) cai de forma desproporcional — muito mais que a proporção 2× de threads, porque a região de operação sai da parte não-linear da curva (Seção 3.1). Calculando: `C(20, a=8)` é pequeno (utilização por servidor de 40%), e `Wq = C/(20×100-800) = C/1200`, ordens de grandeza menor que o `Wq≈2,05ms` de c=10. O sistema sai de saturação moderada para operação folgada.

**Q5:**
Com `c_s = 1,5`, M/M/c puro subestima Wq porque assume `c_s=1` (exponencial), mas a carga real tem variância 125% maior em `c_s²`. Kingman: `Wq_Kingman ≈ Wq_MMc × (1+c_s²)/2 = Wq_MMc × (1+2,25)/2 = Wq_MMc × 1,625`. Para `Wq ≤ 50ms` de fato, é preciso que `Wq_MMc ≤ 50/1,625 ≈ 30,8ms` — encontre o menor c (via `min_threads_for_slo`, Seção 6.6) que satisfaz essa meta mais apertada, não os 50ms nominais. O M/M/c puro, calibrado para 50ms diretamente, entregaria threads insuficientes para o SLO real.

</details>

---

## 13. Resumo Executivo

- **Wq explode não linearmente com ρ:** 4× o tempo de serviço em ρ=0,8, 9× em ρ=0,9, 99× em ρ=0,99. Cada ponto percentual de utilização acima de ~80% custa desproporcionalmente mais em latência.
- **"c" do modelo é o número de unidades que processam em paralelo de fato — não o tamanho nominal do pool.** Threads bloqueadas em I/O não contam; o caso de abertura (ρ real de 49,5%, não 0,162%) é a ilustração direta disso.
- **`ThreadPoolExecutor` enfileira antes de crescer.** Com fila ilimitada, o pool nunca ultrapassa `corePoolSize`, não importa o valor de `maximumPoolSize` — item recorrente de folclore que este módulo corrige explicitamente (Seção 4.1).
- **Erlang C, não uma fórmula ad-hoc, é a probabilidade correta de espera em M/M/c** — e vale a pena verificá-la por dois métodos (soma direta e recursão de Erlang B) antes de publicar qualquer número derivado dela.
- **c_s alto pode multiplicar Wq por 2× a 5× mesmo com ρ moderado** (Kingman, Seção 6.7) — utilização sozinha não prevê a cauda; variância do serviço é o segundo eixo, tão importante quanto o primeiro.
- **A distribuição de Wq tem massa em zero e cauda exponencial** (M/M/1 e M/M/c) — por isso p50 pode ser menor que a média, e por isso médias escondem exatamente o que os SLOs de p99 cobram.
- **Medir μ sob carga alta mede W, não 1/μ.** É o erro metodológico mais comum ao alimentar este modelo com dados reais.
- **USL (2.1.1) e teoria de filas (este módulo) respondem perguntas complementares e se combinam via Little's Law** para capacity planning que atende throughput e latência simultaneamente.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.1.3 — Coordinated Omission

Este módulo modelou **analiticamente** como Wq se comporta dado λ, μ, c — e mostrou, na Seção 7.5, que medir os percentis de cauda exige amostras suficientes (o p99 de 60s de teste depende de ~27 pontos). O próximo módulo trata o outro lado dessa mesma moeda: **o que acontece quando o próprio instrumento de medição de carga esconde a cauda que este módulo ensina a prever.**

A progressão é direta: teoria de filas (2.1.2) prevê Wq sob geração de carga correta (open-loop, como no laboratório da Seção 7 deste módulo). Coordinated Omission (2.1.3) mostra por que geradores de carga **closed-loop** (a maioria dos testes de carga configurados por padrão) sistematicamente subestimam exatamente essa mesma cauda — não porque a mentem, mas porque param de emitir requisições durante os eventos lentos, removendo amostras da cauda em vez de registrá-las erradas.

No Módulo 2.1.3 você aprenderá:
- Por que closed-loop não esconde a latência de uma resposta lenta — esconde as requisições que deixaram de ser emitidas.
- O teto estrutural `W ≤ N/μ` que Little's Law impõe a qualquer gerador closed-loop.
- Como corrigir a medição programaticamente (`recordValueWithExpectedInterval` do HdrHistogram).
- Por que o laboratório open-loop deste módulo (Seção 7) já evitava o problema — e o que mudaria se ele não evitasse.

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Kleinrock, L. — *Queueing Systems, Volume 1: Theory* (Wiley, 1975) | Livro | Referência matemática definitiva; capítulos 2–3 cobrem M/M/1 e M/M/c com rigor completo. |
| Gunther, N. — *Analyzing Computer System Performance with Perl::PDQ* (2ª ed., Springer, 2011) | Livro | Aplicação prática de teoria de filas a sistemas de computação, com derivação de Erlang C e exemplos de código. |
| Baron Schwartz — *The Essential Guide to Queueing Theory* (VividCortex, ebook gratuito) | Ebook | Fundamentos de teoria de filas aplicados a bancos de dados, incluindo a regra prática de dimensionamento por raiz quadrada (staffing rule). Não traz estudo de caso de HikariCP — se você viu essa afirmação em versões anteriores deste módulo, era incorreta (ver Changelog). |
| Martin Kleppmann — *Designing Data-Intensive Applications* (O'Reilly, 2017), Cap. 1 | Livro | Latência, percentis e dimensionamento pela ótica de sistemas distribuídos. |
| Neil J. Gunther — *Guerrilla Capacity Planning* (Springer, 2007) | Livro | Capacity planning quantitativo aplicando USL e teoria de filas em conjunto — a síntese da Seção 3.6 deste módulo, em profundidade. |
| brettwooldridge/HikariCP — Wiki, "About Pool Sizing" (github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) | Documentação | Fonte da fórmula `pool_size = Tn×(Cm-1)+1` usada na Seção 6.6 e no Caso 8.1; mantida pelo autor do projeto. |

---

## Changelog da Reescrita

Lista do que mudou nesta reescrita, por quê, e com qual severidade original (ver relatório de auditoria completo para o detalhamento por linha).

- **🔴 Erro aritmético de 100× no cálculo motivador de abertura.** `450 × 0,0018 / 500` é `0,00162` (0,162%), não `16%`. Corrigido na Seção 1, com a narrativa ajustada para o número correto sem perder o argumento (baixíssima utilização "de fachada" escondendo um "c" efetivo muito menor).
- **🔴 `erlangCWq()` chamado mas nunca definido — código não compilava.** Definida a classe `ErlangC` (Seção 3.2.2), portada termo-a-termo do `erlang_c`/`mm_c_metrics` em Python já existente no módulo, e usada tanto na instrumentação (Seção 5.1) quanto disponível para verificação cruzada (Seção 11.1).
- **🔴 Gabarito de Erlang C (Q1) contradizia o próprio código Python do módulo.** `C(10,8)` estava como `≈0,567`; o valor correto, obtido pelo próprio código do módulo e conferido por recursão de Erlang B, é `≈0,409` (`Wq≈2,05ms`). `C(9,8)` corrigido de `≈0,74` para `≈0,653` (`Wq≈6,53ms`). A resposta final ("mínimo 10 threads") não mudou, mas as contas mostradas agora batem com o código.
- **🔴 Cálculo de `c_s` no lab era um placeholder que não computava desvio padrão real.** `QueueingLab.java` reescrito para coletar amostras individuais de tempo de serviço e calcular `std` via soma de quadrados real (Seção 7.3), em vez de reusar `LongSummaryStatistics.getSum()` sem sentido estatístico.
- **🔴 Distribuição `HIGH_VARIANCE` não preservava a média declarada.** Fatores `0,5×/5,0×` (média real de 0,95× a nominal) trocados por `(5/9)×` e `5,0×`, que preservam a média exatamente (`0,9×5/9 + 0,1×5 = 1,0`) e produzem `c_s = 4/3` de forma limpa (Seção 7.3/7.5).
- **🔴 Evento JFR `jdk.MonitorWait` não existe.** Corrigido para o mapeamento correto: `jdk.JavaMonitorEnter` (contenção `BLOCKED`), `jdk.JavaMonitorWait` (`Object.wait()`), `jdk.ThreadPark` (pools e `j.u.c.` em geral) — Seção 5.2, com o `threshold` de 20ms/10ms (`default.jfc`/`profile.jfc`) explicitado.
- **🔴 Três referências inválidas ou fabricadas.** Baron Schwartz corrigido para o título real (*The Essential Guide to Queueing Theory*), removendo a alegação de estudo de caso com HikariCP que não existe na fonte. `hikari-cp/hikari-cp#issues` (repositório inexistente) trocado por `brettwooldridge/HikariCP` Wiki, "About Pool Sizing" (real, citado na Seção 6.6/8.1/14). Kattenberg/GOTO 2019 (não verificável) removido e substituído por Gunther — *Guerrilla Capacity Planning*, que cobre exatamente a síntese USL+filas da Seção 3.6. URL do callout de Fonte Primária (percona.com, não verificável) removida, substituída por citação direta a Kleinrock e Gunther.
- **🔴 Módulo estruturado no template antigo de 11 seções, com 5 seções inteiras ausentes.** Reestruturado nas 14 seções da Camada 6: adicionadas **Funcionamento na JVM** (Seção 4 — algoritmo real de crescimento do `ThreadPoolExecutor`, ConcurrentBag do HikariCP), **Checklist Operacional** (Seção 10), **Deep Dive** (Seção 11), **Resumo Executivo** (Seção 13) e **Próximo Módulo** com leitura canônica em tabela (Seção 14).
- **🔴 Três casos "reais" sem citação nem rótulo de caso composto**, incluindo uma alegação de "medição real pós-migração: redução de 71%" sem fonte. Os três (abertura, Caso 8.1, Caso 8.2) agora rotulados explicitamente como "caso composto para fins didáticos"; a alegação de medição sem fonte foi removida e reenquadrada como o que o modelo permite prever, não como resultado obtido.
- **🟡 Pré-requisito 2.1.1 (USL) declarado no cabeçalho mas nunca referenciado no corpo.** Vinculado explicitamente na Seção 2.5 e retomado na Seção 3.6, com a síntese de capacity planning combinado.
- **🟡 Lab só reportava a média — nenhum percentil.** Adicionados p50/p95/p99 medidos (Seção 7.3) e previsões teóricas fechadas de percentil para M/M/1 e M/M/5 (Seção 3.5), com tolerância declarada e justificada pelo tamanho de amostra na cauda (Seção 7.5).
- **🟡 Critério de sucesso do Experimento 3 (HIGH_VARIANCE) sem derivação, e não suportado pela própria mecânica do lab.** Recalculado com o `c_s` real da distribuição corrigida: Kingman prevê `250,0ms`, não o `>300ms` anterior.
- **🟡 Tabela de multiplicadores de Kingman rotulada como "ρ=0,8" de forma enganosa** (o fator `(1+c_s²)/2` independe de ρ). Retitulada na Seção 6.7 para deixar isso explícito.
- **🟡 Comando `jcmd <pid> VM.flags | grep HikariPool`** não lê nada relacionado ao HikariCP (`VM.flags` lista flags da JVM, não métricas de bibliotecas). Corrigido na Seção 5.3 para apontar ao MXBean JMX real do HikariCP e, alternativamente, ao endpoint do Micrometer/Actuator — achado adicional durante a reescrita, fora da lista original de auditoria, mas dentro do mesmo padrão de comando-que-roda-mas-não-mede-nada (item 27 da lista de folclore do curso).
- **🟢 Callouts com prefixo de emoji (📚/⚠️/💡)** trocados por callouts em negrito sem prefixo (`Armadilha`, `Insight`, `Fonte primária`, `Checkpoint`), no padrão consolidado a partir dos módulos 1.1.1–1.1.3.
- **🟢 Adicionados objetivos de aprendizagem mensuráveis** (bloco após o cabeçalho) e **5 checkpoints intermediários com resposta**, distribuídos ao longo das Seções 3, 4 e 6, em vez de verificação apenas ao final.
