# Módulo 1.1.2 — Estatística para Performance: Percentis, HdrHistogram e Por que Médias Mentem

> **Pré-requisitos:** [Módulo 1.1.1 — Metodologia de Performance Engineering]
> **Tempo estimado:** 2–3 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Como no Módulo 1.1.1, toda a aritmética abaixo é derivável das premissas declaradas — refaça-a.

Uma fintech monitorava a saúde do seu serviço de processamento de pagamentos com uma única métrica: **tempo médio de resposta**. O dashboard mostrava 87 ms, confortável para o SLO de "< 200 ms". A equipe estava satisfeita.

Numa auditoria de reconciliação mensal, o time financeiro encontrou um padrão de cobranças duplicadas: usuários que, diante de uma tela travada, clicavam de novo. Ao instrumentar o endpoint com um histograma completo, a distribuição real apareceu:

```
  p50:     62 ms    ← o "usuário típico"
  p90:     95 ms
  p99:    340 ms
  p99.9: 28.000 ms  ← 0,1% das transações
  p99.99: 30.000 ms ← timeout do cliente

  Média:    87 ms   ← a única coisa que o dashboard mostrava
```

Com 800.000 transações/dia, `0,1% = 800 transações/dia` levando 28 segundos ou mais — a maioria delas cruzando o timeout de 30 s do cliente. Cada uma é um usuário diante de uma tela travada, e um candidato a cobrança duplicada.

O detalhe que fecha o argumento: **a média de 87 ms estava correta.** Ela simplesmente não era informativa. Repare que a cauda sozinha contribui `0,001 × 28.000 ms = 28 ms` — quase um terço da média —, e ainda assim o número final continua parecendo saudável. A média absorve a catástrofe e devolve tranquilidade.

A causa raiz: um cache de parâmetros com TTL de 30 minutos. Na expiração, threads de usuários diferentes competiam para regenerá-lo — o problema clássico de *cache stampede*. O p99.9 explodia exatamente no instante da expiração e voltava ao normal em seguida. A Seção 8 conta a investigação.

**A métrica errada não apenas deixou de detectar o problema — ela ativamente impediu que ele fosse encontrado, por parecer saudável o tempo todo.**

### Por que isso importa

Escolher a estatística errada é tão prejudicial quanto não medir.

**Tabela 1.1.2-1 — O custo de cada métrica inadequada**

| Métrica inadequada | Problema criado |
|---|---|
| Média de latência no SLO | SLOs violados sem alertas; usuários na cauda invisíveis |
| p99 calculado com `sort()` em produção | O próprio coletor de métricas vira o gargalo (é o caso do Módulo 1.1.1) |
| Máximo como métrica de SLO | Impossível de manter; qualquer anomalia isolada viola |
| Média dos p99 por janela | Matematicamente inválido — o erro é ilimitado nas **duas** direções (Seção 3) |
| Desvio padrão de latência | Assume distribuição normal, que latência nunca é |

### Impacto real em produção

- **Sistemas financeiros:** com 800.000 tx/dia, um p99.9 de 28 s significa 800 transações diárias além do timeout — cada uma um candidato a duplicidade de cobrança e a um ticket de suporte.
- **E-commerce:** p99 de 500 ms a 10.000 req/s significa 100 usuários por segundo com latência 10× acima do esperado. A conexão entre latência de cauda e abandono é bem documentada na literatura de web performance; meça a sua correlação com os seus próprios dados de conversão antes de citar números de terceiros.
- **APIs internas:** um p99.9 ruim se amplifica ao longo da cadeia. Com 3 serviços encadeados, cada um com 1% de requisições lentas, o sistema composto tem ~3% — três vezes mais que qualquer parte isolada (Seção 6).

### Sintomas comuns

- Dashboard mostra sistema "saudável" enquanto usuários reportam lentidão.
- Alertas disparam tarde — o problema já afetou milhares de usuários antes de ser detectado.
- Debates sobre "o sistema está lento?" que não têm resposta porque cada pessoa olha uma métrica diferente.
- "O p99 está OK" enquanto o suporte recebe tickets de timeout.

---

## 2. Fundamentos Conceituais

### Latência não é um número — é uma distribuição

Quando você processa 10.000 requisições, você tem 10.000 valores de latência. Resumi-los em um único número descarta informação. O que você precisa entender é a **forma** da distribuição.

Três sistemas com médias parecidas e formas radicalmente diferentes:

**Figura 1.1.2-1 — Três formas de distribuição**

```
Sistema A — Estreita (operação simples e bem tunada)

  Freq │
       │         ████
       │      █████████
       │   ███████████████
       │ ███████████████████
       └──────────────────────
       0  50  100  150  200 ms
       média=50ms  p50=50ms  p99=62ms

─────────────────────────────────────────────────────

Sistema B — Bimodal (dois caminhos: cache hit e cache miss)

  Freq │
       │  ████                    ████
       │ ██████                 ████████
       │ ██████                 ████████
       │████████              ████████████
       └──────────────────────────────────
       0  20  50  100  300  500  800 ms
       média=96ms  p50=21ms  p99=482ms

─────────────────────────────────────────────────────

Sistema C — Cauda pesada (cache stampede, GC pause ocasional)

  Freq │
       │█████████
       │██████████████
       │████████████████
       │██████████████████                        █
       └──────────────────────────────────────────
       0    60   100                          15.000 ms
       média=90ms  p50=60ms  p99=79ms  p99.9=15.000ms
```

Os sistemas B e C têm média praticamente idêntica — 96 ms e 90 ms — e são experiências completamente diferentes. E o C esconde a assinatura mais reveladora de todas:

> **Insight:** no Sistema C, **a média (90 ms) é maior que o p99 (79 ms)**. Isso não é um erro de cálculo: é a marca registrada de uma cauda pesada. Uma fração ínfima de amostras extremas puxa a média para cima de um percentil alto. Sempre que você vir média > p99 em um dashboard, existe uma cauda que ninguém está olhando — e ela é a história inteira. Você vai reproduzir exatamente esses três perfis no laboratório da Seção 7.

### O que cada percentil significa na prática

Um **percentil pN** responde: "qual é a latência que N% das requisições não ultrapassa?"

**Tabela 1.1.2-2 — Leitura prática de cada percentil**

| Percentil | Leitura prática | Contexto típico |
|---|---|---|
| p50 (mediana) | Metade das requisições foi mais rápida | Experiência do "usuário típico" |
| p90 | 9 em 10 foram mais rápidas | Maioria da base de usuários |
| p99 | 99 em 100 foram mais rápidas | A 10.000 req/s: 100 usuários/segundo afetados |
| p99.9 | 1 em 1.000 foi mais lenta | A 10.000 req/s: 10 usuários/segundo afetados |
| p99.99 | 1 em 10.000 foi mais lenta | Relevante para sistemas financeiros e saúde crítica |
| máx | A requisição mais lenta absoluta | Altamente instável; não use em SLOs |

> **Insight:** o máximo é a métrica mais instável — uma única coleta de lixo longa ou uma retransmissão de TCP o eleva para valores extremos e ele nunca mais volta. p99.9 e p99.99 representam comportamento **sistemático**, não anomalias únicas. É a diferença entre "o sistema tem um problema" e "aconteceu uma coisa uma vez".

### Terminologia crítica

**Histograma:** estrutura que agrupa valores em intervalos (buckets) e conta quantos valores caem em cada um. Permite calcular percentis sem armazenar os valores individuais.

**HdrHistogram:** implementação de histograma com range dinâmico alto (*High Dynamic Range*), inserção O(1), memória constante e suporte a correção de coordinated omission.

**Coordinated omission:** viés em medições onde o gerador de carga deixa de enviar requisições enquanto o servidor está lento, sub-representando a latência de cauda e superestimando a capacidade (Módulo 1.1.1, Seção 5).

**Percentile histogram:** no contexto Prometheus/Micrometer, um histograma com buckets suficientemente densos para calcular percentis com boa precisão via `histogram_quantile`.

---

## 3. Base Teórica

### Como percentis são calculados: o algoritmo exato

O método *nearest rank* para o percentil pN de um conjunto de N valores:

```
1. Ordenar os N valores em ordem crescente: [v₁, v₂, ..., v_N]
2. Índice (base 0): idx = ceil(N × p/100) - 1
3. O percentil é: valores[idx]

Exemplo: 10 medições = [12, 45, 23, 67, 89, 34, 56, 78, 90, 11]
Ordenadas:              [11, 12, 23, 34, 45, 56, 67, 78, 89, 90]

p50: idx = ceil(10 × 0,50) - 1 = 4 → valor = 45
p90: idx = ceil(10 × 0,90) - 1 = 8 → valor = 89
p99: idx = ceil(10 × 0,99) - 1 = 9 → valor = 90
```

Note o p99 com 10 amostras: ele é simplesmente o máximo. Percentil sem volume amostral suficiente não é percentil — é o maior valor com outro nome (Seção 5).

**Por que esta abordagem não serve para produção:**

- Requer armazenar **todos** os valores. A 10.000 req/s: 36 milhões de valores por hora, por endpoint. Em uma `List<Long>`, cada elemento custa ~24 bytes (o objeto `Long` mais a referência no array) — **~860 MB por hora, por endpoint**.
- Requer ordenação a cada consulta: O(n log n). Foi exatamente esse o gargalo do Módulo 1.1.1.
- Não permite combinar janelas de tempo corretamente.

### HdrHistogram: o algoritmo correto

O HdrHistogram, criado por Gil Tene (Azul Systems), resolve o problema com memória constante e inserção O(1).

**Estrutura de dados — duas dimensões:**

```
Dimensão 1 (magnitude): potências de 2
  Bucket 0: valores de 1 até 1
  Bucket 1: valores de 2 até 3
  Bucket 2: valores de 4 até 7
  ...
  Bucket k: valores de 2^k até 2^(k+1) - 1

Dimensão 2 (precisão dentro da magnitude): sub-buckets de largura constante
  Com 3 dígitos significativos: 2^ceil(log2(10³)) = 1.024 sub-buckets por magnitude
```

A consequência é **precisão relativa constante**: o erro é sempre uma fração fixa do valor, em qualquer ponto do range. É isso que o "HDR" significa (Seção 11).

```java
void recordValue(long value) {
    int bucketIndex    = getBucketIndex(value);                 // bit-shifting: O(1)
    int subBucketIndex = getSubBucketIndex(value, bucketIndex); // O(1)
    counts[bucketIndex][subBucketIndex]++;                      // escrita em array: O(1)
    totalCount++;
}
```

### Precisão configurável

O erro relativo máximo é `10^(1-n)` para `n` dígitos significativos. A memória **não depende do volume de amostras** — depende apenas do range e da precisão, porque o número de sub-buckets por magnitude escala como `2^ceil(log2(10ⁿ))` (1.024 para 3 dígitos, 16.384 para 4).

**Tabela 1.1.2-3 — Precisão vs. memória**

| `numberOfSignificantValueDigits` | Erro relativo máximo | Memória (faixa 1–3.600.000.000) |
|---|---|---|
| 1 | ±10% | ordem de dezenas de KB |
| 2 | ±1% | ordem de dezenas de KB |
| **3** | **±0,1% (padrão)** | **~185 KB** |
| 4 | ±0,01% | ordem de MB |
| 5 | ±0,001% | ordem de dezenas de MB |

> **Fonte primária:** HdrHistogram README (github.com/HdrHistogram/HdrHistogram) — o exemplo oficial é um histograma cobrindo 1 a 3.600.000.000 (1 ns a 1 h) com `numberOfSignificantValueDigits=3`, que garante quantização máxima de 1/1.000 de qualquer valor no range, com footprint fixo de ~185 KB. Os valores para 1, 2, 4 e 5 dígitos seguem a mesma fórmula de erro (`10^(1-n)`), mas a biblioteca não publica footprint exato para esta faixa — **meça o seu** com `Histogram.getEstimatedFootprintInBytes()` no range real antes de decidir.

Comparando com o método ingênuo: ~185 KB constantes contra ~860 MB por hora e crescendo. Três dígitos significativos é o padrão de produção — para um SLO de `p99.9 < 1.000 ms`, o erro é ±1 ms, irrelevante para qualquer decisão de engenharia.

### Por que desvio padrão é inútil para latência

O desvio padrão pressupõe distribuição **normal**. Latência de sistemas reais nunca é normal:

- É **assimétrica**: tem piso em zero e nenhum teto.
- É frequentemente **bimodal** (cache hit vs. miss).
- Tem **cauda pesada**: GC pauses, lock contention, retransmissões de TCP.

```
Exemplo: 100 medições — 98 em torno de 50 ms, 2 em 5.000 ms

  Média:           149 ms   ← distorcida pelos outliers
  Desvio padrão:   ~700 ms  ← maior que 98% dos valores — inútil
  p50:              50 ms   ← descreve o caso típico corretamente
  p99:           5.000 ms   ← revela o problema real
```

O intervalo "média ± 1 desvio" seria `[-551 ms, 849 ms]` — inclui tempo negativo e não contém nem o caso típico nem o caso ruim. **Regra: nunca apresente desvio padrão para latência.** Substitua por `[p50, p90, p99, p99.9]`.

### Impossibilidade matemática de combinar percentis

O p99 da última hora **não é** a média dos p99 minuto a minuto. Não é uma aproximação grosseira: é um número sem relação definida com a resposta correta. O erro não tem sinal nem limite.

**Contra-exemplo 1 — a média dos p99 superestima em 250×**

```
Janela A (1.000 req):  995 a 10 ms  +   5 a 5.000 ms
   idx = ceil(1000 × 0,99) - 1 = 989 → posição 990 → cai na parte rápida
   p99_A = 10 ms

Janela B (1.000 req):  985 a 10 ms  +  15 a 5.000 ms
   idx = 989 → posição 990 → cai na parte lenta
   p99_B = 5.000 ms

   "Média dos p99" = (10 + 5.000) / 2 = 2.505 ms

Combinado (2.000 req): 1.980 a 10 ms + 20 a 5.000 ms
   idx = ceil(2000 × 0,99) - 1 = 1.979 → posição 1.980 → parte rápida
   p99 REAL = 10 ms
```

**Contra-exemplo 2 — a média dos p99 subestima em 54×**

```
59 janelas de 1.000 req:  991 a 10 ms + 9 a 5.000 ms  →  p99 = 10 ms cada
 1 janela de 1.000 req:   todas a 5.000 ms (incidente) →  p99 = 5.000 ms

   "Média dos p99" = (59 × 10 + 5.000) / 60 = 93,2 ms

Combinado (60.000 req): 58.469 rápidas + 1.531 lentas
   idx = ceil(60000 × 0,99) - 1 = 59.399 → posição 59.400 > 58.469 → parte lenta
   p99 REAL = 5.000 ms
```

Os dois casos usam a mesma fórmula, os mesmos dois valores de latência, e erram em direções opostas por duas ordens de grandeza. Não existe fator de correção: a operação simplesmente não está definida.

**Regra:** percentis só podem ser combinados somando os **histogramas originais** (`Histogram.add()`), e extraindo o percentil do resultado. Aritmética sobre percentis prontos é sempre inválida — inclusive médias ponderadas por volume.

---

## 4. Funcionamento na JVM

### Como o JFR registra durações

O Java Flight Recorder marca início e fim de cada evento com um contador monotônico de alta resolução do sistema operacional, e registra a diferença como `duration`.

Para eventos de altíssima frequência — alocação sendo o exemplo canônico — o JFR usa **amostragem com throttling**, não registro exaustivo, para manter o overhead na casa de 1–2%. A consequência estatística importa: percentis calculados sobre eventos amostrados carregam incerteza adicional, e essa incerteza cresce justamente nos percentis altos, onde há menos amostras.

> **Específico de versão (JDK 16+):** o evento `jdk.ObjectAllocationSample` foi introduzido no JDK 16 (JDK-8257602) junto com o mecanismo de *event throttling*, e é o evento de alocação habilitado por default. Os antigos `jdk.ObjectAllocationInNewTLAB` e `jdk.ObjectAllocationOutsideTLAB` continuam existindo, mas estão **desabilitados por default** — pedi-los em uma gravação `profile` sem habilitá-los explicitamente retorna vazio.

```bash
# Amostragem de alocação (habilitada por default)
jfr print --events jdk.ObjectAllocationSample recording.jfr | head -40

# Os eventos detalhados exigem habilitação explícita e custam mais
jfr configure --input "$JAVA_HOME/lib/jfr/profile.jfc" --output alloc.jfc \
    jdk.ObjectAllocationInNewTLAB#enabled=true
```

### Como o JMH mede distribuições de latência

Com `@BenchmarkMode(Mode.SampleTime)`, o JMH cronometra invocações individuais e reporta a distribuição — p50, p90, p95, p99, p99.9, p99.99 — ao final, descartando as iterações de `@Warmup`.

O detalhe de implementação importa quando você for interpretar o resultado: **o JMH não usa HdrHistogram.** Ele mantém uma estrutura própria, `SampleBuffer`, e a decisão de não adotar o HdrHistogram foi explícita do projeto — introduzi-lo apenas para serialização amarraria a evolução de uma estrutura que fica no caminho crítico da medição. O JMH apenas **emite** os dados brutos em um formato compatível com o do HdrHistogram (via `JSONResultFormat`), para que ferramentas externas os consumam.

A implicação prática: o `SampleBuffer` **auto-ajusta a frequência de amostragem**. Para métodos muito rápidos, o JMH não cronometra toda invocação — subamostra, para que o custo do `nanoTime()` não domine a medição. Percentis extremos (p99.99) vindos do `SampleTime` devem ser lidos com essa reserva.

```java
@BenchmarkMode(Mode.SampleTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 5)
public void myBenchmark(Blackhole bh) {
    bh.consume(computeSomething());
}
// JMH reporta p50, p90, p99, p99.9, p99.99
```

### GC como fonte de cauda pesada

O GC é a principal fonte de cauda pesada em aplicações JVM. O mecanismo, quando há pausa:

```
Timeline de uma requisição atingida por uma pausa:

  t=0:    requisição chega → thread começa a processar
  t=5ms:  pausa stop-the-world → TODAS as threads param
  t=15ms: pausa termina → thread retoma
  t=20ms: processamento completo

  Latência registrada: 20 ms (trabalho real: 10 ms)
  Os 10 ms extras pertencem ao GC — invisíveis sem correlacionar com o GC log
```

Mas no baseline 25 essa não é mais a única história, nem a principal para os coletores modernos:

**Tabela 1.1.2-4 — Assinatura de cauda por coletor (JDK 25)**

| Coletor | Status no JDK 25 | Como a cauda aparece |
|---|---|---|
| **Serial** | Disponível; default só em ergonomia de máquina pequena | Full GC stop-the-world; pausa proporcional ao heap vivo |
| **Parallel** | Disponível, orientado a throughput | Pausas de young de dezenas de ms; Full GC de centenas de ms a segundos, proporcional ao heap |
| **G1** | **Default** desde o JDK 9 | Alvo de pausa configurável (`-XX:MaxGCPauseMillis`, default **200 ms**); picos em evacuação e em alocação de *humongous objects* |
| **ZGC** | **Generacional por definição** — JEP 439 (21), default via JEP 474 (23), modo não-generacional **removido** pela JEP 490 (24) | Pausas **sub-milissegundo**, independentes do tamanho do heap. A cauda migra para *allocation stalls* e para a CPU consumida pelas threads concorrentes |
| **Shenandoah** | Generacional **product** no JDK 25 (JEP 521); experimental no 24 (JEP 404) | Pausas de baixo milissegundo, independentes do heap; mesma dinâmica de stalls do ZGC |

> **Específico de versão (JDK 25):** duas afirmações muito repetidas em material de 2021–2023 estão obsoletas no baseline. **"ZGC não é generacional"** — o modo não-generacional foi *removido* no JDK 24 (JEP 490); no 25, ZGC é generacional por definição, e não há flag para voltar atrás. **"Shenandoah é single-gen"** — o modo generacional virou *product* no JDK 25 (JEP 521), após ser experimental no 24 (JEP 404). Qualquer comparativo de coletores herdado de antes do JDK 23 precisa ser refeito.

> **Insight:** com ZGC e Shenandoah, procurar a cauda em "pausas de GC" é procurar no lugar errado. As pausas são sub-milissegundo por construção — o que machuca o p99.9 é (a) *allocation stall*, quando a taxa de alocação supera a de coleta e a thread da aplicação é bloqueada até haver memória, e (b) a CPU que as threads concorrentes de GC tiram da aplicação. São dois fenômenos diferentes, com dois remédios diferentes, e nenhum dos dois aparece como "pause time" no dashboard. Os Módulos 1.3.1 e 2.3.3 tratam disso.

**Como confirmar que o GC é o responsável:** correlacione os *timestamps* dos percentis altos no APM com os das pausas e ciclos no GC log. Se os picos de p99.9 coincidem, o GC é o gargalo — não a lógica de aplicação. Se não coincidem, você acabou de eliminar uma hipótese inteira em cinco minutos.

### TLAB: onde o custo realmente está

Cada thread aloca em um Thread-Local Allocation Buffer (TLAB) — uma fatia privada do Eden. No caminho rápido, alocar é incrementar um ponteiro, sem sincronização.

Quando o TLAB acaba, a thread pede outro. É comum atribuir picos de latência a esse *refill*, e isso está errado por ordens de grandeza: obter um novo TLAB é uma operação de sub-microssegundo — tipicamente um CAS sobre o ponteiro de alocação compartilhado do Eden.

O que produz um pico de milissegundos é o passo **seguinte**, quando o caminho lento não consegue satisfazer o pedido:

- não há espaço no Eden → dispara uma coleta, e a thread espera por ela;
- o objeto é grande demais para um TLAB → alocação direta em região compartilhada (no G1, um *humongous object*, com custo próprio).

A distinção é operacional: se você vê picos no p99 correlacionados com alta taxa de alocação, o alvo da investigação é a **taxa de alocação** e o dimensionamento do young gen — não o tamanho do TLAB.

### Safepoints e time-to-safepoint

Quando um safepoint global é necessário, **todas** as threads precisam chegar a um ponto seguro antes que a operação comece. O tempo que a thread mais lenta leva para chegar lá é o **time to safepoint**, e ele se soma a qualquer requisição em voo.

```bash
# Time to safepoint via unified logging
-Xlog:safepoint*:file=safepoint.log:time,uptime

# Via JFR
jfr print --events jdk.SafepointBegin,jdk.SafepointEnd recording.jfr
```

Um time-to-safepoint alto é evidência de loops longos sem *poll* de safepoint — o mesmo mecanismo que produz o safepoint bias do Módulo 1.1.1, Seção 11. Ele aparece no histograma como latência que coincide com pausas de GC mas **não é** tempo de GC: é o tempo esperando as threads chegarem. O Módulo 2.2.3 aprofunda.

---

## 5. Ferramentas e Instrumentação

**Tabela 1.1.2-5 — Coleta e visualização de distribuições**

| Ferramenta | O que revela | Como usar | Overhead |
|---|---|---|---|
| **JFR + JMC** | Distribuição de pausas de GC, I/O, contenção | `jcmd <PID> JFR.start duration=300s settings=profile` → abrir no JMC | ~2% |
| **JMH (SampleTime)** | Distribuição de latência de métodos em benchmark | `@BenchmarkMode(Mode.SampleTime)` | N/A (ferramenta de teste) |
| **HdrHistogram** | Distribuição de latência de aplicação em produção | `histogram.recordValue(latencia)` | O(1) por operação |
| **Micrometer + Prometheus** | Histogramas de latência consultáveis | `percentileHistogram(true)` no registro | < 1% |
| **async-profiler** | Distribuição de CPU e wall-clock por método | `./asprof -e wall -d 30 -f profile.html <PID>` | 1–5% |
| **HistogramLogAnalyzer** | Visualização de logs de histograma do HdrHistogram | `java -jar HistogramLogAnalyzer.jar -i file.log` | N/A |

### JMC: lendo distribuições de pausa

```bash
jcmd $(pgrep -f MeuServico) JFR.start \
    duration=300s \
    settings=profile \
    filename=/tmp/latency-analysis.jfr
```

No JMC, navegue até `GC → Pause Durations`: eixo X é a duração da pausa, eixo Y a frequência, com marcadores de percentil. Uma distribuição estreita com pico único é saudável. Uma barra isolada em valores altos indica patologia — alocação de humongous objects no G1, ou evacuação forçada por pressão de heap.

### Expondo percentis via Micrometer / Prometheus

```java
@Configuration
public class MetricsConfig {

    @Bean
    MeterRegistryCustomizer<MeterRegistry> latencyDistributionCustomizer() {
        return registry -> registry.config()
            .meterFilter(new MeterFilter() {
                @Override
                public DistributionStatisticConfig configure(
                        Meter.Id id, DistributionStatisticConfig config) {
                    if (id.getType() == Meter.Type.TIMER) {
                        return DistributionStatisticConfig.builder()
                            .percentileHistogram(true)
                            .percentiles(0.50, 0.90, 0.99, 0.999)
                            .serviceLevelObjectives(
                                Duration.ofMillis(50).toNanos(),
                                Duration.ofMillis(100).toNanos(),
                                Duration.ofMillis(200).toNanos(),
                                Duration.ofMillis(500).toNanos()
                            )
                            .minimumExpectedValue(Duration.ofMillis(1).toNanos())
                            .maximumExpectedValue(Duration.ofSeconds(30).toNanos())
                            .build()
                            .merge(config);
                    }
                    return config;
                }
            });
    }
}
```

Consulta para o p99:

```promql
histogram_quantile(
    0.99,
    sum(rate(http_server_requests_seconds_bucket{
        uri="/api/orders",
        status="200"
    }[5m])) by (le)
)
```

> **Armadilha:** `histogram_quantile` interpola **linearmente dentro do bucket** em que o percentil cai. O erro máximo é, portanto, a **largura desse bucket** — e ele não tem nada a ver com a precisão do seu código. Com `percentileHistogram(true)` e um range bem declarado, os buckets são densos o suficiente para manter o erro abaixo de 1%. Com os buckets default, não (Seção 9, anti-pattern 4).

### Quantas amostras são necessárias?

**Tabela 1.1.2-6 — Volume amostral mínimo por percentil**

| Percentil | Amostras para 1 observação na cauda | Recomendado para confiança |
|---|---|---|
| p50 | 2 | 30+ |
| p90 | 10 | 100+ |
| p99 | 100 | 1.000+ |
| p99.9 | 1.000 | 10.000+ |
| p99.99 | 10.000 | 100.000+ |

**Implicação:** 500 req/s × 10 s = 5.000 amostras — suficiente para p99, insuficiente para p99.9. Para um p99.9 confiável nessa taxa, meça por pelo menos 20 segundos. E é por isso que o p99 de uma janela com 200 requisições (Seção 9, anti-pattern 3) não significa nada.

---

## 6. Metodologia Prática

### Qual percentil usar no SLO?

**Tabela 1.1.2-7 — Percentil por tipo de sistema**

| Tipo de sistema | Percentil recomendado | Raciocínio |
|---|---|---|
| API de e-commerce / UX direta | p99 | 1% dos usuários gera reclamações visíveis em alto volume |
| Pagamentos / transações financeiras | p99.9 | Timeouts têm custo alto (estornos, duplicações) |
| Sistemas de saúde críticos | p99.99 | Erros raros têm consequências graves |
| Serviços batch / background | p90 ou throughput | Latência extrema é menos crítica que throughput sustentado |
| Service-to-service interno | p99.9 | Erros internos se propagam e se amplificam (abaixo) |

### Amplificação em serviços encadeados

Com serviços em série (A → B → C), a probabilidade de **pelo menos um** ser lento para uma dada requisição é:

```
P(ao menos um lento) = 1 - (1-p_A) × (1-p_B) × (1-p_C)

Com 3 serviços, cada um com 1% de requisições lentas:
P = 1 - (0,99)³ = 1 - 0,9703 ≈ 3%

O sistema composto é lento em ~3% das requisições — o triplo de cada parte.
```

**Implicação:** SLOs internos precisam ser mais restritivos que o externo. Para que um sistema de 3 serviços em série atinja p99, cada serviço precisa de `1 - (1-x)³ = 0,01`, ou seja, `x ≈ 0,33%` — um SLO de **p99.67** em cada um.

### Agregando percentis corretamente

```java
// ❌ ERRADO: aritmética sobre percentis (Seção 3)
double p99_hora = (p99_min1 + p99_min2 + ... + p99_min60) / 60;

// ✅ CORRETO: somar histogramas, depois extrair o percentil
Histogram hourly = new Histogram(TimeUnit.SECONDS.toMicros(60), 3);
for (Histogram minuto : ultimosSessentaMinutos) {
    hourly.add(minuto);   // exige ranges compatíveis
}
double p99 = hourly.getValueAtPercentile(99.0);
```

O mesmo vale no espaço: o p99 de uma frota **não** é a média do p99 de cada instância. Some os histogramas das instâncias. O exercício A2 demonstra por quê.

### Configurando o HdrHistogram

```java
// Serviço HTTP típico (unidade: microssegundos)
Histogram histogram = new Histogram(
    1,                              // lowestDiscernibleValue: 1 µs
    TimeUnit.SECONDS.toMicros(30),  // highestTrackableValue: o timeout do cliente
    3                               // 3 dígitos significativos → ±0,1%
);

// Sistema de baixíssima latência (HFT, telemetria)
Histogram lowLatency = new Histogram(
    100,                                  // 100 µs — abaixo disso não interessa distinguir
    TimeUnit.MILLISECONDS.toMicros(500),  // 500 ms
    3
);
```

A regra para `highestTrackableValue` é o **timeout do cliente**, não a latência esperada — porque é a cauda que você precisa enxergar, e ela vive perto do timeout. Para registro concorrente a partir de várias threads, use `ConcurrentHistogram` (foi a correção aplicada no laboratório do Módulo 1.1.1).

### Correção de coordinated omission

```
Cenário: 1 requisição por segundo; o servidor trava por 5 s em t=3

Sem correção: [50ms, 48ms, 5.000ms, 52ms]
  4 amostras — apenas as que foram efetivamente enviadas

Com correção: [50ms, 48ms, 5.000ms, 4.000ms, 3.000ms, 2.000ms, 1.000ms, 52ms]
  8 amostras — as enviadas + entradas sintéticas para os intervalos perdidos
```

```java
long expectedIntervalMs = 1;  // 1.000 req/s → uma requisição a cada 1 ms

// Em vez de:
histogram.recordValue(latenciaMedida);

// Use (o HdrHistogram insere as entradas sintéticas):
histogram.recordValueWithExpectedInterval(latenciaMedida, expectedIntervalMs);
```

> **Armadilha:** `expectedInterval` precisa refletir a taxa de chegada **pretendida** no momento da medição, não a observada — a observada já está contaminada pela omissão. Em sistemas com carga variável, um intervalo fixo distorce o resultado nos dois sentidos (exercício A3).

### Alertas baseados em percentis

```yaml
groups:
  - name: latency
    rules:
      - alert: HighLatencyP99
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_server_requests_seconds_bucket{
              uri="/api/orders"
            }[5m])) by (le)
          ) > 0.200
        for: 5m
        labels:
          severity: warning

      - alert: CriticalLatencyP999
        expr: |
          histogram_quantile(0.999,
            sum(rate(http_server_requests_seconds_bucket{
              uri="/api/orders"
            }[5m])) by (le)
          ) > 1.0
        for: 2m
        labels:
          severity: critical
```

Note o `sum(...) by (le)` **antes** do `histogram_quantile`: essa é a forma correta de agregar entre instâncias — somam-se os buckets, e só então se extrai o percentil. É a Seção 3 aplicada em PromQL.

---

## 7. Hands-on / Laboratório

### Objetivo

Reproduzir os três perfis de distribuição da Figura 1.1.2-1, observar que médias parecidas escondem caudas radicalmente diferentes, e medir o efeito da correção de coordinated omission.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      2 núcleos são suficientes (o lab é single-thread)
RAM:      mínimo 2 GB disponíveis
Tempo:    < 1 min de execução + 60–90 min de análise
```

Reaproveite o projeto e o `Dockerfile` do laboratório 1.1.1 — a dependência `HdrHistogram` já está no `pom.xml` de lá. Se estiver começando por aqui, copie o `pom.xml` do Módulo 1.1.1, Listing 1.1.1-2.

```bash
cd lab-1.1.1
docker build -t lab-1.1.2 .
docker run --rm --cpus=2 --entrypoint java lab-1.1.2 -cp target/benchmarks.jar lab.LatencySimulator
```

### Parte 1 — Três formas, duas médias iguais

Antes do código correto, o coletor que **não** se deve usar — o mesmo padrão do incidente do Módulo 1.1.1:

**Listing 1.1.2-1 — `src/main/java/lab/NaiveMetricsCollector.java`**

```java
package lab;

import java.util.ArrayList;
import java.util.Collections;

public class NaiveMetricsCollector {
    private final ArrayList<Long> samples = new ArrayList<>();

    public synchronized void record(long valueMs) {
        samples.add(valueMs);           // memória cresce sem limite
    }

    // O(n log n) e sob o mesmo lock do record(): se chamado por requisição, vira gargalo
    public synchronized double getP99() {
        if (samples.isEmpty()) return 0;
        ArrayList<Long> sorted = new ArrayList<>(samples);
        Collections.sort(sorted);
        int idx = Math.max(0, (int) Math.ceil(sorted.size() * 0.99) - 1);
        return sorted.get(idx);
    }
}
```

**Listing 1.1.2-2 — `src/main/java/lab/LatencySimulator.java`**

```java
package lab;

import org.HdrHistogram.Histogram;

import java.util.Random;
import java.util.concurrent.TimeUnit;

/**
 * Três perfis de latência com o MESMO gerador determinístico (seed fixo),
 * de modo que a execução é reproduzível entre máquinas e JDKs.
 */
public class LatencySimulator {

    private static final Random rng = new Random(42);

    /** A: distribuição estreita — N(50, 5). */
    public static long perfilA() {
        return Math.max(1, (long) (50 + rng.nextGaussian() * 5));
    }

    /** B: bimodal — 80% cache hit N(20, 3), 20% cache miss N(400, 50). */
    public static long perfilB() {
        if (rng.nextDouble() < 0.80) {
            return Math.max(1, (long) (20 + rng.nextGaussian() * 3));
        }
        return Math.max(1, (long) (400 + rng.nextGaussian() * 50));
    }

    /**
     * C: cauda pesada — 0,2% das chamadas em ~15 s, agrupadas no fim de cada
     * ciclo de 1.000 (simula stampede periódico de cache).
     * 0,2 (do ciclo) × 0,01 = 0,002 → a fração precisa ficar ENTRE 0,1% e 1%:
     * acima de 1% ela contamina o p99; abaixo de 0,1% some do p99.9.
     */
    public static long perfilC(int callNumber) {
        int cyclePosition = callNumber % 1000;
        if (cyclePosition >= 800 && rng.nextDouble() < 0.01) {
            return Math.max(1, (long) (15_000 + rng.nextGaussian() * 2_000));
        }
        return Math.max(1, (long) (60 + rng.nextGaussian() * 8));
    }

    public static Histogram coletar(String perfil, int amostras) {
        Histogram hist = new Histogram(1, TimeUnit.SECONDS.toMillis(60), 3);
        for (int i = 0; i < amostras; i++) {
            long latencyMs = switch (perfil) {
                case "A" -> perfilA();
                case "B" -> perfilB();
                case "C" -> perfilC(i);
                default  -> throw new IllegalArgumentException(perfil);
            };
            hist.recordValue(latencyMs);
        }
        return hist;
    }

    public static void imprimir(String nome, Histogram h) {
        System.out.printf("""
            ─────────────────────────────────────────────
            Perfil %s  (%d amostras)
              Média:   %8.1f ms
              p50:     %8d ms
              p90:     %8d ms
              p99:     %8d ms
              p99.9:   %8d ms
              Máx:     %8d ms
            %n""",
            nome, h.getTotalCount(),
            h.getMean(),
            h.getValueAtPercentile(50.0),
            h.getValueAtPercentile(90.0),
            h.getValueAtPercentile(99.0),
            h.getValueAtPercentile(99.9),
            h.getMaxValue());
    }

    public static void main(String[] args) {
        // 200.000 amostras: com 0,2% de eventos lentos no perfil C, são ~400
        // amostras na cauda — suficiente para um p99.9 estável (Tabela 1.1.2-6).
        int amostras = 200_000;
        System.out.println("=== COMPARAÇÃO DE DISTRIBUIÇÕES ===\n");

        Histogram a = coletar("A", amostras);
        Histogram b = coletar("B", amostras);
        Histogram c = coletar("C", amostras);

        imprimir("A (estreita)",     a);
        imprimir("B (bimodal)",      b);
        imprimir("C (cauda pesada)", c);

        System.out.printf("Médias:  A=%.1f  B=%.1f  C=%.1f%n",
            a.getMean(), b.getMean(), c.getMean());
        System.out.printf("p99.9:   A=%d  B=%d  C=%d%n",
            a.getValueAtPercentile(99.9),
            b.getValueAtPercentile(99.9),
            c.getValueAtPercentile(99.9));
        System.out.printf("%nPerfil C — média (%.1f) MAIOR que o p99 (%d): assinatura de cauda pesada.%n",
            c.getMean(), c.getValueAtPercentile(99.0));
    }
}
```

### Saída esperada — Parte 1

Os valores abaixo são **derivados analiticamente dos parâmetros das distribuições**, não medições pré-colhidas. Como o gerador tem seed fixo, sua execução deve reproduzi-los dentro do erro amostral:

**Tabela 1.1.2-8 — Ordem de grandeza esperada (200.000 amostras)**

| Perfil | Média | p50 | p90 | p99 | p99.9 |
|---|---|---|---|---|---|
| A (estreita) | ~50 ms | ~50 ms | ~56 ms | ~62 ms | ~66 ms |
| B (bimodal) | ~96 ms | ~21 ms | ~400 ms | ~482 ms | ~529 ms |
| C (cauda pesada) | ~90 ms | ~60 ms | ~70 ms | ~79 ms | **~15.000 ms** |

Três leituras que o laboratório existe para produzir:

1. **B e C têm médias quase idênticas** (96 e 90 ms) e p99.9 que diferem por um fator de ~28×. Um dashboard de média não distingue os dois sistemas.
2. **No perfil C, a média (90 ms) é maior que o p99 (79 ms)** — porque 0,2% das amostras em 15 s deslocam a média sem tocar no p99. É a assinatura de cauda pesada da Seção 2.
3. **O p90 do perfil B (400 ms) é 19× o p50 (21 ms)** — em uma distribuição bimodal, o percentil "salta" de um modo para o outro. Nenhum valor intermediário ocorre de fato.

### Parte 2 — Coordinated omission

**Listing 1.1.2-3 — `src/main/java/lab/CoordinatedOmissionDemo.java`**

```java
package lab;

import org.HdrHistogram.Histogram;
import java.util.concurrent.TimeUnit;

public class CoordinatedOmissionDemo {

    public static void main(String[] args) {
        long expectedIntervalMs = 1;   // 1.000 req/s → 1 requisição por ms
        int totalCycles = 10_000;
        int slowCycleIndex = 5_000;

        Histogram semCorrecao = new Histogram(1, TimeUnit.SECONDS.toMillis(10), 3);
        Histogram comCorrecao = new Histogram(1, TimeUnit.SECONDS.toMillis(10), 3);

        for (int i = 0; i < totalCycles; i++) {
            long latencyMs = (i == slowCycleIndex) ? 500 : 1;
            semCorrecao.recordValue(latencyMs);
            comCorrecao.recordValueWithExpectedInterval(latencyMs, expectedIntervalMs);
        }

        System.out.println("=== COORDINATED OMISSION ===");
        System.out.printf("Amostras sem correção: %d%n", semCorrecao.getTotalCount());
        System.out.printf("Amostras com correção: %d%n%n", comCorrecao.getTotalCount());

        System.out.println("┌────────────┬─────────────────┬─────────────────┐");
        System.out.println("│ Percentil  │ Sem correção    │ Com correção    │");
        System.out.println("├────────────┼─────────────────┼─────────────────┤");
        for (double p : new double[]{50, 90, 99, 99.9, 99.99}) {
            System.out.printf("│ p%-9.2f│ %13d ms │ %13d ms │%n",
                p,
                semCorrecao.getValueAtPercentile(p),
                comCorrecao.getValueAtPercentile(p));
        }
        System.out.println("└────────────┴─────────────────┴─────────────────┘");
    }
}
```

**O que esperar e por quê.** Uma única requisição de 500 ms em 10.000 gera, com a correção, 499 entradas sintéticas (500 ms, 499 ms, ..., 2 ms) — o histograma corrigido tem 10.499 amostras. Sem correção, o p99 é 1 ms: a travada de meio segundo é uma amostra entre dez mil e some. Com correção, as ~105 amostras acima do p99 vêm todas da cauda sintética, e o p99 sobe para a ordem de **centenas de milissegundos**. Um único evento de 500 ms muda o p99 em duas ordens de grandeza — e essa diferença é exatamente a latência que os usuários viveram e a sua medição não viu.

### Execução

```bash
mvn clean package -q
java -cp target/benchmarks.jar lab.LatencySimulator
java -cp target/benchmarks.jar lab.CoordinatedOmissionDemo
```

### Exercícios de extensão

1. No `perfilC`, troque `0.01` por `0.10` (6% de amostras lentas). O que acontece com o p99? Explique por que a "assinatura" da leitura 2 desaparece.
2. Combine os três histogramas com `.add()`. Compare o p99 combinado com a média dos três p99 individuais e classifique o erro segundo os contra-exemplos da Seção 3.
3. Mude o `perfilB` para 95% hit (20 ms) e 5% miss (800 ms). Em qual dos dois modos o p99 passa a cair — e por quê?
4. Substitua o `NaiveMetricsCollector` por um `ConcurrentHistogram` e meça ambos com JMH em `Mode.SampleTime`, com 4 threads. Compare as **distribuições** do próprio coletor, não só a média.

---

## 8. Casos Reais

### "Estávamos monitorando a métrica errada há dois anos"

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** É o sistema da Seção 1, contado pelo processo investigativo.

*Sistema: plataforma de pagamentos B2C, ~200.000 transações/dia. Spring Boot, JDK 11 em produção na época.*

**Sintomas**

- Dashboard com médias confortáveis de ~120 ms; SLO de 500 ms nunca violado em dois anos.
- Reconciliação financeira reportando registros duplicados de pagamento.
- Suporte recebendo tickets de "a transação demorou muito" que os dashboards não confirmavam.

**Primeira medição útil.** Adicionar um histograma completo ao endpoint principal — não um novo dashboard, apenas percentis onde antes só havia média:

```
p50:     85 ms
p90:    140 ms
p99:    380 ms
p99.9: 29.400 ms  ← 0,1% de 200.000 tx/dia = ~200 transações/dia
p99.99: 30.000 ms ← timeout do cliente

Padrão temporal: o p99.9 explodia a cada 30 minutos, por 90–120 segundos.
```

**O padrão temporal foi o diagnóstico.** Trinta minutos é um número de configuração, não de física: TTL de cache, job agendado, rotação de token, refresh de pool. Aqui, era o TTL do cache de parâmetros de pagamento.

> **Insight:** o *período* de um sintoma tem mais poder diagnóstico que sua *amplitude*. Antes de investigar por que o p99.9 é alto, descubra se ele é alto o tempo todo ou em rajadas — e, se for em rajadas, qual o intervalo entre elas. Um intervalo regular aponta direto para uma constante de configuração no código.

**Root cause — cache stampede**

```java
public PaymentConfig getConfig() {
    PaymentConfig cached = cache.get("payment-config");
    if (cached == null || cached.isExpired()) {
        // Sem coordenação: TODAS as threads que chegam aqui na expiração
        // fazem a mesma chamada externa
        PaymentConfig fresh = externalApi.fetchConfig();  // ~2 s
        cache.put("payment-config", fresh);
        return fresh;
    }
    return cached;
}
```

No instante da expiração, todas as threads em voo encontram o cache inválido simultaneamente e disparam a mesma chamada de 2 s. Elas não apenas esperam: competem pelo mesmo pool de conexões HTTP, o que serializa as chamadas e transforma 2 s de latência em dezenas de segundos para as últimas da fila.

**Solução — colapsar as requisições concorrentes em uma só**

```java
private final ConcurrentHashMap<String, CompletableFuture<PaymentConfig>> loading
    = new ConcurrentHashMap<>();

public PaymentConfig getConfig() {
    PaymentConfig cached = cache.get("payment-config");
    if (cached != null && !cached.isExpired()) return cached;

    // computeIfAbsent é atômico: apenas UMA CompletableFuture é criada,
    // e portanto apenas UMA chamada externa acontece
    CompletableFuture<PaymentConfig> future = loading.computeIfAbsent(
        "payment-config",
        key -> CompletableFuture
            .supplyAsync(() -> externalApi.fetchConfig())
            .whenComplete((result, ex) -> {
                if (result != null) cache.put(key, result);
                loading.remove(key);
            })
    );

    return future.join();   // as demais threads aguardam o MESMO future
}
```

O Módulo 1.8.3 trata estratégias de cache — incluindo *refresh-ahead*, que evita a expiração síncrona por completo.

**Impacto**

- p99.9: 29.400 ms → ~320 ms.
- Registros duplicados: eliminados.
- **Média: inalterada, ~125 ms.** A correção seria completamente invisível na métrica antiga.

**Lição metodológica.** Dois anos de cegueira operacional. Note que o time não estava sendo negligente: tinha dashboard, tinha SLO, tinha alerta. Tinha tudo, exceto a estatística certa — e a estatística errada não é neutra. Ela produz confiança, que é pior que ignorância, porque encerra a investigação antes de começar.

---

## 9. Anti-patterns

### Anti-pattern 1 — Fazer aritmética sobre percentis

```
❌ p99 da hora = (p99_min1 + p99_min2 + ... + p99_min60) / 60
❌ p99 da frota = média do p99 de cada instância
❌ p99 ponderado por volume de cada janela
```

Os três são inválidos, e o erro não tem direção previsível: a Seção 3 constrói um caso onde a média dos p99 superestima em 250× e outro onde subestima em 54×, com os mesmos dois valores de latência. **Combine os histogramas originais com `.add()`.**

### Anti-pattern 2 — Usar o máximo como métrica de SLO

O máximo absoluto é dominado por eventos únicos: uma pausa longa de GC, uma retransmissão de TCP, um safepoint demorado. Ele sobe e nunca volta ao "normal histórico", porque não existe operação que o reduza. Use p99.9 ou p99.99, que descrevem comportamento sistemático.

### Anti-pattern 3 — Percentil sem contexto de volume

"Nosso p99 foi de 500 ms durante o incidente" — mas durante o incidente o throughput caiu de 1.000 req/s para 10 req/s. Com 10 req/s por 20 segundos, são 200 amostras: o p99 é a segunda amostra mais lenta de todas. Pela Tabela 1.1.2-6, isso não é um p99.

```
✅ "Durante o incidente (14:30–14:45): p99 = 500 ms sobre 9.000 amostras"
❌ "p99 = 500 ms durante o incidente"
```

### Anti-pattern 4 — Buckets mal configurados no Prometheus

```
Buckets default do cliente Prometheus (segundos):
  [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]

Para um serviço com latência típica de 200 ms, o p99 cai no bucket (0,25 → 0,5].
A interpolação linear dentro dele tem erro máximo igual à LARGURA do bucket:
250 ms — mais que a própria latência típica do serviço.
```

```java
// ✅ percentileHistogram(true) com o range real do serviço
DistributionStatisticConfig.builder()
    .percentileHistogram(true)
    .minimumExpectedValue(Duration.ofMillis(1).toNanos())
    .maximumExpectedValue(Duration.ofSeconds(30).toNanos())
    .build()
```

### Anti-pattern 5 — Ignorar a forma da distribuição

`p99 = 310 ms` pode ser:

- um sistema bimodal, onde 99% levam 50 ms e 1% leva 310 ms (dois caminhos de código);
- um sistema unimodal, onde a latência cresce gradualmente de 10 ms a 310 ms (fila).

A causa raiz e a solução são completamente diferentes — no primeiro caso você procura o caminho lento, no segundo você procura a fila. Um único número percentual não distingue os dois. Olhe o histograma inteiro.

---

## 10. Checklist Operacional

### Configuração de métricas

- [ ] Histogramas com percentis (p50, p90, p99, p99.9) expostos — não apenas média
- [ ] HdrHistogram ou Micrometer com `percentileHistogram(true)` configurado
- [ ] `highestTrackableValue` ≥ timeout do cliente (com margem)
- [ ] `numberOfSignificantValueDigits = 3` (erro ±0,1%)
- [ ] Footprint real medido com `getEstimatedFootprintInBytes()` no range escolhido
- [ ] Buckets do Prometheus com densidade adequada ao range real de latência
- [ ] `ConcurrentHistogram` (não `Histogram`) onde há registro concorrente

### Alertas

- [ ] SLO de latência usa percentil, não média
- [ ] Alerta com `for:` de pelo menos 5 min (evita disparo por pico único)
- [ ] Existe alerta de p99.9 além do de p99 (cauda separada do típico)
- [ ] Agregação entre instâncias feita com `sum(rate(..._bucket)) by (le)` antes do `histogram_quantile`
- [ ] Alertas testados por injeção artificial de latência

### Coleta e análise

- [ ] Percentis sempre apresentados com o volume amostral do período
- [ ] Volume suficiente para o percentil reportado (Tabela 1.1.2-6)
- [ ] Jitter (`p99 − p50`) monitorado à parte do nível absoluto
- [ ] Padrão **temporal** investigado antes da amplitude (rajada periódica → TTL, GC, job)
- [ ] Percentis agregados por soma de histogramas — nunca por aritmética
- [ ] Média comparada ao p99: se a média for maior, existe cauda não investigada

### Benchmarking

- [ ] JMH em `@BenchmarkMode(Mode.SampleTime)` para distribuição
- [ ] Ciente de que o `SampleBuffer` do JMH subamostra métodos rápidos
- [ ] Coordinated omission considerada no design do load test
- [ ] `recordValueWithExpectedInterval` quando a carga é gerada a taxa fixa

---

## 11. Deep Dive

### Explosão de cardinalidade no Prometheus

`percentileHistogram(true)` combinado com labels dinâmicas multiplica séries de métricas:

```
10 endpoints × 5 status codes × 50 pods = 2.500 combinações
Cada combinação com percentileHistogram ≈ 100 buckets
Total: 250.000 séries — e isso é o caso pequeno
```

Prometheus mantém cada série ativa em memória; a conta acima derruba instâncias modestas em horas.

**Solução:** histogramas completos apenas em labels de baixa cardinalidade. Onde você precisa de percentis por dimensão de alta cardinalidade, mantenha o HdrHistogram **na aplicação** e exponha apenas os percentis já calculados como gauges:

```java
// Percentis pré-calculados: 4 séries por combinação em vez de ~100
meterRegistry.gauge("latency.p99",  tags, histogram.getValueAtPercentile(99.0));
meterRegistry.gauge("latency.p999", tags, histogram.getValueAtPercentile(99.9));
```

O custo dessa escolha é real e precisa ser declarado: gauges de percentil **não são agregáveis entre instâncias** (Seção 3). Você troca a capacidade de agregar pela capacidade de existir.

### Valores acima do `highestTrackableValue`

Se um valor excede `highestTrackableValue` e o auto-resize está desligado, `recordValue` lança `ArrayIndexOutOfBoundsException`. Em um caminho de métricas, isso significa derrubar a requisição por causa da instrumentação — o pior modo de falha possível.

Duas saídas legítimas:

```java
// (a) Clamp explícito — correto quando existe timeout de cliente.
//     Acima do timeout, o valor exato não tem significado de negócio:
//     a requisição já falhou.
h.recordValue(Math.min(valor, h.getHighestTrackableValue()));

// (b) Auto-resize — quando o range genuinamente não é conhecido de antemão.
//     Custa realocação eventual do array de contadores.
Histogram h = new Histogram(3);   // construtor de 1 arg já é auto-resizing
h.setAutoResize(true);
```

Não existe um método `saturatingRecordValue` na API — o clamp é escrito por você. Para sistemas com latência potencialmente ilimitada (fila com backlog crescente), dimensione pelo **timeout do cliente**, não pela latência esperada.

### Remoção de outliers — quando é válida?

Pergunta frequente: "posso remover os outliers antes de calcular os percentis?"

**Em benchmark de laboratório:** apenas quando você consegue explicar **mecanicamente** por que aquele ponto é um artefato — e a explicação precisa ser verificável, não conveniente.

```java
// Válido: separar amostras que coincidem com uma pausa de GC confirmada pelo JFR
if (houvePausaDeGcDurante(inicio, fim)) {
    artefatos.recordValue(valor);      // registrado, mas fora do resultado
} else {
    medicao.recordValue(valor);
}

// Inválido: "descartar valores acima do p99" — isso remove exatamente
//           o fenômeno que você está tentando medir
```

**Em produção: nunca.** Um p99.9 de 28.000 ms descartado "porque é anomalia" é precisamente o dado que o time financeiro da Seção 1 encontrou dois anos depois, na reconciliação.

### O "HDR": por que range dinâmico importa

Um histograma de buckets uniformes precisa escolher entre range e precisão. Para cobrir 1 ms a 30.000 ms com 100 buckets, cada um teria 300 ms de largura — incapaz de distinguir 50 ms de 340 ms, que é justamente a diferença entre "saudável" e "violando o SLO".

O HdrHistogram usa buckets de largura exponencialmente crescente, o que dá **precisão relativa constante**:

```
Latência     50 ms:  precisão ±0,05 ms   (0,1% de 50)
Latência  5.000 ms:  precisão ±5 ms      (0,1% de 5.000)
Latência 28.000 ms:  precisão ±28 ms     (0,1% de 28.000)
```

Precisão relativa constante, não absoluta. É o que permite um único histograma cobrir latências que variam em ordens de magnitude — o caso normal em qualquer sistema com timeout.

### Composição de latência em sistemas distribuídos

Em tracing distribuído (OpenTelemetry, Jaeger), a latência ponta a ponta é a soma das durações dos spans. O percentil do composto **não** é a soma dos percentis:

```
Se A tem p99 = 100 ms e B tem p99 = 150 ms,
o p99 de A → B NÃO é 250 ms.

- Se as latências forem independentes:
  P(A lento OU B lento) ≈ 1 - 0,99² ≈ 2% → o composto viola em ~2%, não 1%
- Se forem correlacionadas (mesmo host, mesma pausa de GC, mesma partição quente):
  o p99 composto pode ser muito maior, porque os eventos ruins coincidem
```

Ferramentas de tracing calculam o percentil ponta a ponta corretamente porque somam as **durações** de cada trace e só então extraem o percentil — nunca somam percentis. É a mesma regra da Seção 3, aplicada no espaço em vez de no tempo.

---

## 12. Exercícios

### Básico

**B1 — Combinação de percentis**

Um sistema tem 50.000 req/s. Em uma hora você coleta 55 minutos com p99 = 80 ms e 5 minutos com p99 = 2.000 ms (incidente). Um colega calcula a "média dos p99" e reporta "o p99 da hora foi 240 ms". Por que o número é inválido? Em que direção ele erra — e você consegue saber isso sem mais informação?

**B2 — Por que**

Por que o desvio padrão é inadequado para descrever variância de latência? Dê um exemplo numérico concreto onde ele leva a uma conclusão absurda.

**B3 — Configuração do HdrHistogram**

Você precisa medir latência de um serviço de pagamentos (latência normal 10–500 ms, timeout de cliente 30 s, SLO `p99.9 < 1 s`). Escolha `lowestDiscernibleValue`, `highestTrackableValue` e `numberOfSignificantValueDigits`, e justifique cada um. Que classe do HdrHistogram você usaria se várias threads registrarem simultaneamente?

---

### Intermediário

**I1 — Coordinated omission**

Você gera 500 req/s com um load test síncrono de 500 threads e mede p99 = 120 ms. Durante o teste, o servidor sofre uma pausa de 800 ms e fica degradado por 3 segundos. O que acontece com o throughput *medido* nesse intervalo? O p99 reportado reflete o impacto? Como corrigir, e qual `expectedInterval` usar?

**I2 — Diagnóstico por padrão temporal**

Seu serviço (2.000 req/s) apresenta: `p50 = 45 ms | p90 = 82 ms | p99 = 310 ms | p99.9 = 8.500 ms`, com SLO de `p99 < 200 ms`. Que informação você precisa **antes** de investigar? Qual característica dos dados investigaria primeiro, e por quê?

**I3 — Serviços encadeados**

Três serviços em série, cada um com 1% de requisições lentas. Qual a probabilidade de uma requisição ponta a ponta ser lenta? Se o SLO externo é p99, qual SLO cada serviço interno precisa cumprir?

---

### Avançado

**A1 — Cardinalidade**

Com 100 endpoints, 5 status codes e 20 pods, quantas séries o Prometheus cria ao habilitar `percentileHistogram(true)` (assuma ~100 buckets)? Quais as consequências? Proponha uma arquitetura alternativa e **declare o que ela custa**.

**A2 — Composição de histogramas**

Escreva código Java com HdrHistogram que: (a) cria histogramas para 4 instâncias de um serviço; (b) simula latências diferentes, com uma instância degradada; (c) combina os quatro corretamente; (d) demonstra numericamente que o p99 combinado reflete a instância lenta e que a "média dos p99" das quatro estaria errada.

**A3 — Coordinated omission sob carga variável**

Um serviço recebe 200 req/s de dia e 50 req/s à noite. Você quer o p99 dos últimos 30 dias usando `recordValueWithExpectedInterval`. O `expectedInterval` deve ser o mesmo nos dois períodos? Qual a abordagem correta, e por que a alternativa "usar a média das taxas" falha?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** É inválido porque percentis não são combináveis por aritmética — o p99 da hora é o valor na posição 99% das 180 milhões de amostras combinadas, e nada nos p99 parciais determina esse valor. **E não, você não pode saber a direção do erro sem mais informação:** a Seção 3 constrói, com os mesmos dois valores de latência, um caso onde a média dos p99 superestima em 250× e outro onde subestima em 54×. O que decide é a *distribuição interna* de cada janela, que o p99 já descartou. Único caminho correto: somar os histogramas originais com `.add()` e extrair o p99 do resultado.

**B2:** O desvio padrão pressupõe distribuição gaussiana, que latência nunca é (assimétrica, com piso em zero, frequentemente bimodal e com cauda pesada). Exemplo: 1.000 medições, 990 em 50 ms e 10 em 5.000 ms. Média ≈ 99,5 ms; desvio padrão ≈ 493 ms. O intervalo "média ± 1 desvio" é `[−394 ms, 593 ms]`: inclui tempo negativo, não contém o caso típico (50 ms) e não contém o caso ruim (5.000 ms). Já `p50 = 50 ms` e `p99 = 5.000 ms` descrevem a realidade exatamente: 99% normal, 1% cem vezes mais lento.

**B3:** `lowestDiscernibleValue = 1` na unidade escolhida (com a latência normal ≥ 10 ms, medir em milissegundos com discernibilidade de 1 ms é suficiente; em microssegundos, use 1.000). `highestTrackableValue = 30.000 ms` — o **timeout do cliente**, não a latência esperada, porque é a cauda que interessa e ela vive perto do timeout. `numberOfSignificantValueDigits = 3` → erro ±0,1%, ou seja ±1 ms para um SLO de p99.9 < 1.000 ms: irrelevante para a decisão. Com registro concorrente, use **`ConcurrentHistogram`** — `Histogram` não é thread-safe, e `SynchronizedHistogram` reintroduz exatamente o lock que o Módulo 1.1.1 removeu.

**I1:** Com 500 threads síncronas, durante a degradação cada thread fica presa aguardando resposta e **não envia novas requisições** — o throughput medido despenca para perto de zero justamente quando o servidor está pior. O p99 **não** reflete o impacto: as requisições que deveriam ter chegado durante os 3 s nunca existiram, então a cauda que os usuários reais viveriam não aparece no histograma. Correção: `recordValueWithExpectedInterval(latenciaMedida, 2)` — a 500 req/s, o intervalo pretendido é 1 requisição a cada 2 ms. O HdrHistogram insere as entradas sintéticas para cada intervalo de 2 ms coberto pela latência observada.

**I2:** *Informação necessária antes de investigar:* (1) o volume amostral por trás do p99.9 — a 2.000 req/s, uma janela de 5 min dá 600.000 amostras, suficiente (Tabela 1.1.2-6), mas confirme; (2) o **padrão temporal** do p99.9 — ele é constante ou em rajadas? *O que investigar primeiro:* o padrão temporal, porque o período tem mais poder diagnóstico que a amplitude. Intervalo regular de dezenas de minutos → TTL de cache ou job agendado. Intervalo de segundos → GC. Coincidência com deploy → regressão de código. Sem correlação temporal alguma → provavelmente distribuição bimodal estrutural (caminho de código lento), e aí o alvo é o histograma completo, não o eixo do tempo.

**I3:** `P(ao menos um lento) = 1 − (0,99)³ ≈ 2,97%`, ou seja ~3% — o sistema composto se comporta como p97, não p99. Para o composto atingir p99: `1 − (1−x)³ = 0,01` → `x = 1 − 0,99^(1/3) ≈ 0,33%`, isto é, cada serviço interno precisa de um SLO de **p99.67**. Regra prática: SLOs internos são sempre mais restritivos que o externo, e a diferença cresce com o número de saltos.

**A1:** `100 × 5 × 20 × 100 = 10.000.000` séries. Consequências: consumo de memória que derruba o Prometheus em horas, timeout de scraping, e degradação de **toda** a observabilidade — inclusive das métricas que funcionavam. Alternativa: manter o HdrHistogram na aplicação com toda a granularidade e expor apenas percentis pré-calculados como gauges → `100 × 5 × 20 × 4 = 40.000` séries, gerenciável. **O que custa:** gauges de percentil não são agregáveis (Seção 3) — você perde a capacidade de calcular o p99 da frota, ou de qualquer recorte que não tenha sido previsto na hora de instrumentar. Se essa agregação for necessária, o caminho é reduzir a cardinalidade das labels (remover `pod`, agrupar status codes em classes) e manter o histograma real.

**A2:**

```java
package lab;

import org.HdrHistogram.Histogram;
import java.util.Random;
import java.util.concurrent.TimeUnit;

public class HistogramCompositionDemo {

    static Histogram simular(long medianaMs, long caudaMs, double fracaoCauda,
                             int amostras, long seed) {
        Histogram h = new Histogram(1, TimeUnit.SECONDS.toMillis(60), 3);
        Random rng = new Random(seed);
        for (int i = 0; i < amostras; i++) {
            boolean lenta = rng.nextDouble() < fracaoCauda;
            long v = lenta
                ? Math.max(1, (long) (caudaMs  + rng.nextGaussian() * caudaMs  * 0.1))
                : Math.max(1, (long) (medianaMs + rng.nextGaussian() * medianaMs * 0.1));
            h.recordValue(v);
        }
        return h;
    }

    public static void main(String[] args) {
        int amostras = 100_000;

        // Três instâncias saudáveis e uma degradada (cauda 20× mais frequente).
        Histogram[] instancias = {
            simular(50, 400, 0.005, amostras, 1),
            simular(50, 400, 0.005, amostras, 2),
            simular(50, 400, 0.005, amostras, 3),
            simular(50, 400, 0.100, amostras, 4)   // ← degradada
        };

        double somaDosP99 = 0;
        for (int i = 0; i < instancias.length; i++) {
            long p99 = instancias[i].getValueAtPercentile(99.0);
            somaDosP99 += p99;
            System.out.printf("Instância %d: p99 = %5d ms%n", i + 1, p99);
        }
        double mediaDosP99 = somaDosP99 / instancias.length;

        // ✅ Combinação correta: somar os histogramas, depois extrair o percentil.
        Histogram frota = new Histogram(1, TimeUnit.SECONDS.toMillis(60), 3);
        for (Histogram h : instancias) {
            frota.add(h);
        }
        long p99Real = frota.getValueAtPercentile(99.0);

        System.out.printf("%n\"Média dos p99\": %8.1f ms   ← INVÁLIDO%n", mediaDosP99);
        System.out.printf("p99 real (%d amostras): %5d ms%n",
            frota.getTotalCount(), p99Real);
        System.out.printf("Erro relativo: %.1f%%%n",
            Math.abs(mediaDosP99 - p99Real) / p99Real * 100);
    }
}
```

*Leitura esperada* (valores analíticos a partir dos parâmetros; confirme com a sua execução): as três instâncias saudáveis têm 0,5% de cauda, abaixo de 1% — o p99 de cada uma cai no **modo rápido**, em torno de `50 + 2,58 × 5 ≈ 63 ms`. A instância degradada tem 10% de cauda, então seu p99 cai no **modo lento**, em torno de `400 + 1,28 × 40 ≈ 451 ms`. A "média dos p99" fica em `(63×3 + 451)/4 ≈ 160 ms`. Já no histograma combinado, a frota tem `(0,005×3 + 0,10)/4 ≈ 2,9%` de amostras lentas — acima de 1% —, e portanto o **p99 real cai no modo lento, ~416 ms**.

A média dos p99 subestima o real por um fator de ~2,6, e o faz exatamente na direção que esconde o incidente: dilui a instância ruim nas boas, que é o oposto do que um SLO precisa fazer. Troque a instância degradada por uma *melhor* que as demais e o erro inverte de sinal — os dois contra-exemplos da Seção 3, agora no espaço em vez de no tempo.

**A3:** Não — o `expectedInterval` precisa refletir a taxa de chegada **pretendida no momento de cada medição**. De dia (200 req/s): `expectedInterval = 5 ms`. À noite (50 req/s): `20 ms`. Um intervalo fixo distorce nas duas direções: usar 20 ms o dia inteiro trata como um único evento a lentidão que deveria gerar quatro entradas sintéticas (subestima a cauda diurna); usar 5 ms à noite fabrica entradas que jamais teriam sido enviadas (superestima a cauda noturna). *Por que a média das taxas falha:* `expectedInterval` não é um parâmetro estatístico do período, é o intervalo real entre chegadas pretendidas — uma média de 125 req/s não descreve nenhum dos dois regimes e erra em ambos. *Abordagem correta:* calcular `expectedInterval = 1.000 / taxaAtualPorSegundo` dinamicamente na janela de coleta; ou manter histogramas separados por regime, cada um com seu intervalo, e combiná-los com `.add()` no final — que é a única operação de agregação válida (Seção 3).

</details>

---

## 13. Resumo Executivo

- **Latência é uma distribuição, não um número:** a média esconde a cauda que afeta usuários reais. p50, p90, p99 e p99.9 são o mínimo obrigatório.
- **Se a média for maior que o p99, existe uma cauda que ninguém está olhando.** É a assinatura de distribuição de cauda pesada, e o único caso em que a média carrega informação — a de que ela própria é inútil.
- **A métrica errada não é neutra:** ela produz confiança. Dois anos de SLO "cumprido" enquanto ~200 transações/dia estouravam o timeout do cliente; o problema só apareceu quando alguém trocou média por percentis.
- **HdrHistogram resolve a escalabilidade:** inserção O(1), memória constante (~185 KB para a faixa 1 ns–1 h a 3 dígitos), combinável e com correção de coordinated omission — contra O(n log n) e memória ilimitada do método ingênuo.
- **Percentis não são combináveis por aritmética, e o erro é ilimitado nos dois sentidos:** com os mesmos dados, a "média dos p99" pode superestimar em 250× ou subestimar em 54×. Some os histogramas originais com `.add()`.
- **Desvio padrão é incorreto para latência:** pressupõe distribuição gaussiana. Remova do dashboard; substitua por percentis.
- **Coordinated omission engana duas vezes:** subestima a cauda e superestima a capacidade. Corrija com `recordValueWithExpectedInterval` ou use geradores com injeção por schedule.
- **Nos coletores modernos, a cauda não vem mais de "pausas de GC":** ZGC e Shenandoah (ambos generacionais no baseline 25) têm pausas sub-milissegundo. O que machuca o p99.9 é *allocation stall* e a CPU tomada pelas threads concorrentes — dois fenômenos com dois remédios.
- **O padrão temporal diagnostica melhor que a amplitude:** p99.9 explodindo a cada 30 min → TTL de cache. A cada hora → job agendado. Correlato com deploy → regressão. O período aponta para uma constante no código.
- **Percentil sem volume amostral não é percentil:** um p99 sobre 200 amostras é a segunda amostra mais lenta. Sempre reporte o número de amostras junto.
- **Serviços encadeados amplificam:** três serviços com 1% de lentidão cada produzem ~3% no composto. SLOs internos precisam ser mais restritivos que o externo — p99.67 cada, para um p99 ponta a ponta.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.1.3

Este módulo tratou de **medir** latência corretamente. O **Módulo 1.1.3 — Latência, Throughput e Little's Law: Modelos Mentais Quantitativos** fecha a base analítica com os modelos que relacionam latência, throughput e concorrência entre si — e que permitem **prever** o comportamento antes de medi-lo, como já foi feito na Tabela 1.1.1-1 do módulo anterior.

### O que você aprenderá

- A Lei de Little (`N = λ × R`) derivada rigorosamente, e suas três formas de uso em diagnóstico.
- Por que o throughput máximo não cresce linearmente com a concorrência — e como a Universal Scalability Law modela o ponto em que adicionar recursos piora o sistema.
- Como calcular o número correto de threads, conexões e workers para um dado SLO, em vez de copiar o default do framework.
- O modelo M/M/1 aplicado: por que 80% de utilização já degrada a latência de forma perceptível.
- Como usar a Lei de Little como *sanity check* — se `N`, `λ` e `R` medidos não fecham, alguma medição está errada.

### Evolução de conhecimento

No 1.1.2 você aprendeu **como** medir latência corretamente e **por que** certas ferramentas são necessárias. No 1.1.3 você aprenderá a **modelar** o sistema quantitativamente — a prever a latência antes de a carga chegar, e a dimensionar recursos antes de o incidente acontecer.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Gil Tene — "How NOT to Measure Latency" (QCon London 2015) | Vídeo | O criador do HdrHistogram demonstra coordinated omission com dados reais. Assista antes de qualquer trabalho com load testing. |
| HdrHistogram — README + JavaDoc (GitHub) | Código + docs | Algoritmo completo, API, e a seção "Histogram Correction for Coordinated Omission". Fonte do footprint de ~185 KB citado na Seção 3. |
| Brendan Gregg — *Systems Performance* (2ª ed., 2020), Cap. 2 | Livro | Percentis, distribuições e erros comuns de estatística em análise de performance de sistemas. |
| Prometheus — "Histograms and summaries" | Documentação oficial | Diferença entre histogram e summary, comportamento do `histogram_quantile`, configuração de buckets. |
| Micrometer — "Histograms and percentiles" | Documentação oficial | `percentileHistogram`, `serviceLevelObjectives` e `percentiles` no Spring Boot / Quarkus — e por que os três significam coisas diferentes. |
| Heinrich Hartmann — "Statistics for Engineers" (Velocity 2015) | Vídeo / artigo | Estatística aplicada a sistemas de produção: qual métrica usar em cada situação, e por que agregar percentis é o erro mais comum de todos. |
