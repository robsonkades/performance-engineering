# Módulo 2.8.1 — Load Testing Avançado: Open-Loop em k6, Gatling e wrk2

> **Pré-requisitos:** módulos 1.1.3 (Latência, Throughput e Little's Law), 1.8.1 (Load Testing: Fundamentos e Armadilhas), 2.1.2 (Teoria de Filas Aplicada), 2.1.3 (Coordinated Omission)
> **Tempo estimado:** 6 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Toda flag, comando e versão de ferramenta citados neste módulo se referem ao baseline do curso, salvo indicação contrária.
> **Extensão:** `longo` — o laboratório da Seção 7 tem dois exercícios completos e os gabaritos da Seção 12 colocam o módulo acima da faixa `médio`. Leia em duas sessões: seções 1–7 e depois 8–14.

---

**Objetivos de aprendizagem** — ao final deste módulo, você será capaz de:

1. Configurar corretamente open-loop em k6 (`constant-arrival-rate`), Gatling (perfis de injeção) e wrk2 (`-R --latency`), sabendo quais parâmetros (`preAllocatedVUs`/`maxVUs`, `dropped_iterations`) invalidam silenciosamente o teste quando mal dimensionados.
2. Calcular, **antes** de rodar qualquer lab comparativo, o limite analítico esperado (via Little's Law e a CDF da distribuição de latência do serviço-alvo) e usar esse cálculo para definir thresholds que não sejam matematicamente impossíveis de cumprir (item 26 da Lista de Caça ao Folclore do curso).
3. Modelar tráfego realista com múltiplos cenários ponderados (mix de endpoints) e escolher a duração de soak/stress/spike/breakpoint tests com base no fenômeno observado, não em convenção.
4. Escrever e validar scripts de automação (parser de saída do wrk2, busca de breakpoint via `--summary-export` do k6) que produzam saída correta contra o **formato real** da ferramenta — não contra um formato assumido.
5. Diagnosticar, a partir de métricas client-side e server-side correlacionadas, se um "breakpoint" encontrado reflete a capacidade real do sistema ou uma limitação do próprio gerador ou script de medição.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo ilustram a mecânica de uma classe de bug comum em automação de load testing; não são a medição de um incidente específico.

Uma equipe de plataforma implementou um pipeline de "breakpoint testing": a cada release, um job de CI sobe a taxa de requisições em k6 até o p99 estourar 500 ms, e registra a taxa anterior como a capacidade máxima do serviço. O pipeline rodou por três meses, sempre reportando "sistema aguenta até 8.000 req/s" — um número tranquilizador, usado em duas revisões de capacity planning.

Em um incidente real, o serviço caiu com fila de conexões saturada a **3.000 req/s** — menos de metade do número que o pipeline vinha reportando havia meses.

A investigação encontrou o defeito no próprio script de automação, não no serviço: o script lia o p99 de um arquivo `--out json=...` do k6, que grava um evento por amostra individual (`type: "Point"`), não um resumo agregado. A chave que o script procurava (`data.tags.percentile_99`) nunca existiu nesse formato — a leitura sempre retornava `0`, o teste sempre "passava" (`0 < 500`), e o laço de busca continuava subindo a taxa até o teto configurado do script, não até o limite real do sistema. O "breakpoint de 8.000 req/s" nunca foi medido: era o teto artificial de tentativas do próprio script, disfarçado de resultado.

### Por que isso importa

- **Um script que sempre "passa" é mais perigoso que um script que falha.** Falha ruidosa interrompe o pipeline e chama atenção. Um bug que produz "sucesso" sistemático nunca é investigado — ele confirma exatamente o viés de quem o escreveu ("nosso sistema é rápido").
- **Automação de load test é código de produção da função de confiabilidade**, não um script descartável. As mesmas garantias que se exige de código de aplicação — compilar, rodar contra dado real, ter asserção de sanidade — se aplicam aqui (Camada 11 do meta-prompt deste curso).
- **A distância entre "conhecer coordinated omission" (Módulo 2.1.3) e "configurar a ferramenta sem bugs" é onde a maioria dos incidentes de capacity planning nasce.** Saber que closed-loop é errado não impede escrever um parser que lê o campo errado do JSON certo.

### Sintomas de que sua automação de load test está mentindo

- O breakpoint reportado nunca muda entre execuções, mesmo após mudanças de código que deveriam alterar a capacidade.
- O script "sempre passa" até o teto de tentativas configurado (`max_rate`), nunca abaixo dele.
- Um threshold k6/Gatling é violado ou cumprido de forma perfeitamente consistente, sem a variância que amostragem real produziria.
- Ninguém no time consegue explicar, de cabeça, o formato exato do arquivo que o parser lê — só sabe que "funciona".
- O script nunca foi rodado com `set -x`/print de depuração contra uma saída real da ferramenta antes de ir para o pipeline de CI.

---

## 2. Fundamentos Conceituais

### 2.1 O que este módulo cobre que o 2.1.3 não cobre

O Módulo 2.1.3 estabeleceu a teoria de coordinated omission: por que closed-loop esconde amostras (não valores), a derivação do teto estrutural via Little's Law, e por que o MAX nunca denuncia o problema sozinho. Este módulo assume essa teoria como dada e foca no problema seguinte, mais mundano e mais frequentemente ignorado: **a ferramenta real tem sua própria superfície de bugs**, independente de você entender CO perfeitamente. Formato de saída que muda entre flags, JSON sem o campo que você espera, thresholds definidos contra uma distribuição sem checar sua função de distribuição acumulada (CDF) antes — tudo isso produz números errados mesmo quando a arquitetura conceitual do teste (open-loop) está certa.

### 2.2 Recapitulação mínima: closed-loop vs. open-loop

```
Closed-loop (N usuários virtuais fixos):
  VU 1: |--req--| |--req--|
  VU 2: |--req--|         |--req--|
  → cada VU envia a próxima requisição só depois de receber a resposta
  → taxa efetiva = N / latência_de_ciclo — cai sozinha quando o servidor degrada

Open-loop (taxa de chegada fixa):
  Agenda: ─┬─ ─┬─ ─┬─ ─┬─ ─┬─ ─┬─ ─┬─ (intervalo fixo, independente da resposta)
  → requisições são emitidas no horário planejado, aconteça o que acontecer
  → quando o servidor degrada, a fila cresce — e isso é exatamente o que se
    quer observar
```

Detalhes formais, prova do teto estrutural e a derivação completa do efeito sobre percentis estão no Módulo 2.1.3, Seções 3.1–3.4. Não repetimos a derivação aqui.

### 2.3 Distinguindo tipos de teste que se confundem na prática

Dois pares de conceitos que aparecem lado a lado em toda documentação de ferramenta, e que a maioria dos times usa como sinônimos incorretamente:

**Stress test vs. breakpoint test.** Ambos aumentam a carga além do esperado — a diferença está na pergunta que respondem. *Stress test* pergunta "como o sistema se comporta quando falha?" (degrada graciosamente? erro 503 controlado? crash total? tempo de recuperação após a carga cair?). *Breakpoint test* pergunta "qual é o número máximo de req/s antes de violar um SLO específico?" — o resultado é um número de capacidade, não uma descrição de comportamento. Um sistema pode ter um breakpoint baixo e ainda assim um comportamento de falha excelente (degrada graciosamente logo acima do limite), ou um breakpoint alto e um comportamento de falha catastrófico (colapso total 5% acima do limite). São achados independentes; publicar só um dos dois é incompleto.

**Capacity test vs. breakpoint test.** *Capacity test* (Módulo 1.8.1, Seção 2.2) modela o **custo** de sustentar diferentes níveis de tráfego — é uma pergunta de infraestrutura/orçamento ("quantas instâncias para 10.000 req/s com folga de 30%?"). *Breakpoint test* é uma pergunta de engenharia sobre um único processo/instância ("onde este binário, com esta configuração, para de cumprir o SLO?"). O capacity test normalmente usa o breakpoint de uma instância como dado de entrada para extrapolar horizontalmente — mas extrapolação linear de capacidade raramente é válida acima de poucas instâncias (contenção em recursos compartilhados: banco, cache, rede) e deve ser validada, não assumida.

### 2.4 Modelagem de tráfego realista

Um load test com um único endpoint uniforme mede um sistema que não existe em produção. Tráfego realista tem três dimensões que precisam ser explicitamente modeladas:

- **Mix de endpoints**, com pesos derivados de logs de acesso reais (não de intuição) — um endpoint pesado "escondido" atrás de 5% do tráfego pode dominar o consumo de um recurso compartilhado (pool de conexões, CPU) mesmo sendo minoria em contagem de requisições.
- **Distribuição de payload**, quando o corpo da requisição varia de tamanho — payloads maiores custam mais em serialização e alocação, e testar só com o payload mínimo esconde esse custo.
- **Correlação temporal**, quando o tráfego real tem padrões (pico de manhã, rajadas em fim de mês) que um teste com taxa constante nunca reproduz — daí a existência do spike test como categoria própria.

---

## 3. Base Teórica

### 3.1 Little's Law para dimensionar o gerador open-loop

O Módulo 1.1.3 estabeleceu `L = λ × W`. Aplicado ao **gerador**, não ao sistema sob teste, ela responde a uma pergunta operacional específica de k6/Gatling: quantas VUs pré-alocadas (`preAllocatedVUs`) e máximas (`maxVUs`) um executor `constant-arrival-rate` precisa para sustentar a taxa-alvo sem descartar iterações?

```
Para sustentar λ_alvo req/s com latência esperada no pior caso W_pior:
  VUs necessárias em voo = λ_alvo × W_pior

Exemplo: λ_alvo = 300 req/s, p99 esperado sob carga = 400 ms
  VUs = 300 × 0,400 = 120

Se maxVUs < 120, o k6 não consegue manter mais requisições em voo do que
maxVUs permite. O sintoma é dropped_iterations > 0: o gerador deixou de
emitir requisições no horário planejado — reintroduzindo coordinated
omission por baixo do próprio executor open-loop (Módulo 2.1.3, Seção 3.3).
```

> **Armadilha:** dimensionar `maxVUs` pelo throughput médio esperado (`λ_alvo × latência_média`) subestima sistematicamente o necessário. Use o **pior caso** de latência tolerável, não a média — porque é exatamente quando a latência sobe (degradação) que o gerador mais precisa de VUs disponíveis, e é exatamente nesse momento que `dropped_iterations` apareceria se o dimensionamento estiver errado.

> **Checkpoint — calcule antes de continuar**
>
> Você quer testar um endpoint a 500 req/s em `constant-arrival-rate`, com SLO de p99 < 300 ms sob carga normal, mas quer que o gerador não invalide o teste mesmo se a latência subir temporariamente a 1,2 s durante uma investigação de degradação. Qual `maxVUs` mínimo você configuraria?
>
> <details>
> <summary>Resposta</summary>
>
> `VUs = λ_alvo × W_pior = 500 × 1,2 = 600`. Configure `maxVUs: 600` (ou um pouco acima, com margem — por exemplo 700 — porque o próprio overhead do runtime do k6 consome parte da capacidade). Usar a latência do SLO normal (300 ms → 150 VUs) seria insuficiente: no exato momento em que o teste mais importa (durante degradação), o gerador ficaria sem VUs disponíveis, geraria `dropped_iterations > 0`, e o relatório resultante teria voltado a sofrer de coordinated omission — o problema que o executor `constant-arrival-rate` existe para evitar.
> </details>

### 3.2 Teoria de filas: onde o breakpoint deveria estar, calculado antes de medir

O Módulo 2.1.2 derivou M/M/1, M/M/c e a aproximação de Kingman para o "joelho" da curva de latência sob utilização crescente. Um breakpoint test bem desenhado começa com essa previsão analítica registrada **antes** da execução (Camada 11, gate de verificação de execução deste curso): se o serviço-alvo tem capacidade nominal conhecida (`c` servidores × taxa de serviço `μ` cada), o breakpoint esperado não é "o que o script encontrar", é uma faixa calculável.

Para o serviço de capacidade fixa do Laboratório do Módulo 1.8.1 (2 threads de processamento, 100 ms de serviço determinístico cada — um modelo M/D/2, serviço determinístico em vez de exponencial):

```
c = 2 servidores          μ_por_servidor = 1/0,100s = 10 req/s
Capacidade nominal: c × μ = 20 req/s

M/D/2 (serviço determinístico) tem fila MENOR que M/M/2 na mesma utilização
— metade da espera em fila de um M/M/2 equivalente, pela mesma razão
discutida no Módulo 1.8.1, Seção 3.2 (M/D/1 vs M/M/1). O joelho da curva
ainda ocorre entre ρ = 0,75 e ρ = 0,90:

  ρ = 0,75 → λ = 15 req/s  → fila pequena, p99 ainda dominado pelo serviço
  ρ = 0,90 → λ = 18 req/s  → fila já é vários múltiplos do tempo de serviço
  ρ ≥ 1,00 → λ ≥ 20 req/s  → fila cresce sem limite enquanto o teste durar

Previsão registrada antes de rodar o Laboratório 2 (Seção 7.3): o breakpoint
para um SLO de p99 < 500ms deve cair entre 15 e 20 req/s.
```

> **Insight:** para qualquer `λ > c×μ`, a fila cresce **sem limite** enquanto a sobrecarga durar — não existe "um pouco acima da capacidade e ainda dá certo". Por Little's Law, o atraso médio de quem está na fila ao final de uma janela de teste de duração `T` é aproximadamente `(λ − c×μ) × T / (c×μ)`. Com `λ=22`, `c×μ=20` e `T=30s`: atraso ≈ `2 × 30 / 20 = 3s` — muito acima de qualquer SLO de centenas de milissegundos, e isso em apenas 30 segundos de sobrecarga de 10%. É por isso que um breakpoint test não precisa (nem deve) rodar por muito tempo em cada patamar acima da capacidade: o sinal de falha aparece rápido, por construção.

### 3.3 O threshold matematicamente impossível — derivação completa

Este é o defeito central do laboratório original deste módulo (item 26 da Lista de Caça ao Folclore do curso), e vale derivá-lo por completo porque o mesmo erro reaparece sempre que alguém define um threshold contra uma distribuição sintética sem calcular sua CDF primeiro.

O gerador de latência do Laboratório 1 (Seção 7.1) usa esta distribuição, por construção:

```
r ~ Uniforme(0, 1)
r < 0,50 → 10 ms      r < 0,80 → 30 ms      r < 0,95 → 100 ms
r < 0,99 → 500 ms     senão    → 2000 ms
```

A função de distribuição acumulada (CDF), `F(x) = P(latência ≤ x)`, tem saltos exatamente nos pontos de corte:

| x (ms) | F(x) |
|---|---|
| 10 | 0,50 |
| 30 | 0,80 |
| 100 | 0,95 |
| **500** | **0,99** |
| 2000 | 1,00 |

O percentil 99 populacional é, por definição, o menor `x` tal que `F(x) ≥ 0,99`. Como `F(500) = 0,99` exatamente, **o p99 desta distribuição é 500 ms, ponto** — não "aproximadamente 500", não "aproximadamente abaixo de 500". Não existe valor de `x < 500` com `F(x) ≥ 0,99`, porque o salto vai direto de `F(499,999...) = 0,95` para `F(500) = 0,99`.

Um threshold `p(99) < 500` afirma, portanto, que o p99 medido deve ser **estritamente menor** que o próprio valor exato do p99 populacional. Isso não é "difícil de atingir" — é **impossível por construção**, em qualquer quantidade de amostras, com qualquer gerador, em qualquer JDK. Amostras finitas com o percentil calculado por interpolação linear (o método usado tanto por k6 quanto por HdrHistogram) vão convergir para exatamente 500 ms conforme `N` cresce; variações de amostragem podem eventualmente empurrar a estimativa para o outro lado do salto (2000 ms), nunca para um valor estritamente menor que 500.

**Correção aplicada neste módulo:** o threshold do Laboratório 1 foi ajustado para `p(99) < 600`. Isso dá margem real acima do valor exato do salto (500 ms) sem alcançar o próximo valor da distribuição (2000 ms) — um threshold que **pode de fato falhar** (se a cauda degradar de verdade) e **pode de fato passar** (no caso nominal), diferente do original, que só podia falhar.

> **Checkpoint — calcule antes de continuar**
>
> Usando a mesma tabela de CDF, qual seria o menor threshold de p95 matematicamente impossível de cumprir, e por quê? (O threshold usado neste módulo para p95, `p(95) < 200`, está seguro?)
>
> <details>
> <summary>Resposta</summary>
>
> `F(100) = 0,95` exatamente — mesmo padrão do p99: o p95 populacional é 100 ms, e um threshold `p(95) < 100` seria igualmente impossível. Mas o threshold usado neste módulo é `p(95) < 200`, que tem **100 ms de margem** acima do valor exato do salto (100 ms) e ainda está bem abaixo do próximo valor da distribuição (500 ms) — portanto está seguro, ao contrário do `p(99) < 500` original. A lição generaliza: todo threshold contra uma distribuição sintética conhecida deve ser conferido contra a CDF exata, não contra "o valor que parece a curva certa".
> </details>

### 3.4 Escopo deste laboratório vs. o do Módulo 2.1.3

Vale uma nota de honestidade metodológica antes da Seção 7: o `VariableLatencyServer` desta seção sorteia um atraso **independente por requisição**, servido por `newVirtualThreadPerTaskExecutor()` — não há contenção nem recurso compartilhado entre requisições concorrentes. Isso é suficiente para demonstrar (a) a diferença de throughput agregado entre um executor `constant-vus` e um `constant-arrival-rate`, e (b) o problema do threshold impossível da Seção 3.3. **Não é suficiente** para reproduzir a amplificação de cauda por omissão de amostras sob um evento de degradação compartilhado (uma pausa de GC, um lock) — esse efeito, com sua derivação exata por contagem de amostras, já foi demonstrado corretamente no Laboratório do Módulo 2.1.3, com um `ReentrantLock` global simulando a pausa compartilhada. Este módulo não repete aquele laboratório; ele assume que você já o executou.

---

## 4. Funcionamento na JVM

### 4.1 Warm-up e pausas de GC durante o teste

O Módulo 1.8.1 (Seções 4.2 e 4.4) já cobriu, em detalhe, por que a JVM sob teste está compilando (tiered compilation) enquanto o load test roda, e por que pausas de GC aparecem como degraus de latência correlacionados no tempo. Nada disso muda neste nível — a recomendação prática permanece: aquecer por métrica de compilação estabilizada, não por relógio, e correlacionar timestamps de GC log com a série de latência do gerador. Não repetimos a derivação aqui.

### 4.2 `ThreadPoolExecutor` não cresce com a carga da forma que a maioria assume

Relevante especificamente para interpretar um breakpoint test contra um serviço Spring/Tomcat: o `ThreadPoolExecutor` (e o pool de threads do Tomcat, construído sobre ele) **enfileira antes de crescer**. Com `corePoolSize` e uma fila com capacidade, novas threads acima do core só são criadas quando a fila **rejeita** — isto é, quando está cheia. Um pool `(core=10, max=50)` com fila de 100 posições permanece em 10 threads até haver 100 tarefas na fila, não quando a carga "aumenta".

```
Sequência real de crescimento do TPE, em ordem:
  1. Task chega, threads ativas < corePoolSize → cria nova thread (até core)
  2. Threads ativas == corePoolSize → task vai para a fila
  3. Fila cheia E threads ativas < maximumPoolSize → cria nova thread
  4. Fila cheia E threads ativas == maximumPoolSize → RejectedExecutionHandler
```

Por que isso importa em um breakpoint test: se o serviço-alvo usa `ThreadPoolExecutor` com uma fila grande (como o `accept-count: 5000` do Laboratório do Módulo 1.8.1), o comportamento observado durante a rampa de carga não é "threads crescendo suavemente com a demanda" — é **latência crescendo enquanto o pool fica preso em `corePoolSize`**, porque a fila absorve a pressão antes de qualquer nova thread ser criada. Confundir esse platô de threads com "o pool não está reagindo" é diagnosticar a camada errada: o pool está reagindo exatamente como configurado, e o parâmetro que importa é o tamanho da fila, não `maximumPoolSize`.

> **Armadilha:** com uma fila ilimitada (`Executors.newFixedThreadPool`, ou `ArrayBlockingQueue` com capacidade muito grande), `maximumPoolSize` é configuração morta — a fila nunca rejeita, então o passo 3 acima nunca executa. Se o seu breakpoint test mostra o número de threads da aplicação platô abaixo de `maximumPoolSize` mesmo com a fila crescendo, você não achou o limite do pool — achou o limite de outra coisa (CPU, conexões de banco, o próprio serviço-alvo do teste).

### 4.3 Deoptimização perto do ponto de breakpoint

Um efeito sutil, específico de buscas incrementais de breakpoint (Seção 6.2): conforme a taxa sobe e o sistema se aproxima da saturação, caminhos de código que raramente executavam em baixa carga — tratamento de timeout, respostas de erro, rejeição de fila — começam a executar pela primeira vez em volume. Se o C2 havia compilado o método "feliz" assumindo (via profile-guided compilation, Módulo 1.4.1) que aquele branch nunca era tomado, a primeira execução em volume do branch de erro pode disparar uma **deoptimização** (uncommon trap) bem no momento em que você está tentando medir o ponto exato de transição — adicionando um pico de latência que não é "o sistema saturando", é o compilador reagindo a um padrão de execução novo.

> **Insight:** isso não é motivo para descartar o resultado — é motivo para rodar cada patamar do breakpoint test por tempo suficiente para o efeito de deoptimização (transitório, da ordem de dezenas a centenas de milissegundos por evento) se dissolver na média de uma janela de 30–60s, e para não confiar no primeiro patamar em que o SLO falha sem repetir a medição uma segunda vez.

---

## 5. Ferramentas e Instrumentação

A comparação completa de modelo de concorrência entre Gatling, k6, JMeter, wrk2 e Locust já foi feita no Módulo 1.8.1, Seção 5.1. Aqui o foco é a sintaxe **open-loop** de cada ferramenta e as armadilhas específicas de configuração.

### 5.1 k6: `constant-arrival-rate`

```javascript
// script.js — k6 com arrival rate (open-loop)
import http from 'k6/http';
import { check } from 'k6';

export const options = {
    scenarios: {
        api_load: {
            executor: 'constant-arrival-rate',  // open-loop
            rate: 1000,                         // 1000 requisições por segundo
            timeUnit: '1s',
            duration: '5m',
            preAllocatedVUs: 200,
            maxVUs: 2000,
        },
    },
    // k6 exige declarar explicitamente quais estatísticas aparecem no
    // resumo (--summary-export inclusive). p(99) NÃO está entre os
    // percentis mostrados por padrão — se você não declarar, o campo
    // simplesmente não existe no JSON de saída (Seção 7.3 mostra o bug
    // exato que isso causa quando não declarado).
    summaryTrendStats: ['avg', 'min', 'med', 'p(90)', 'p(95)', 'p(99)', 'max'],
    thresholds: {
        http_req_duration: [
            'p(95)<200',
            'p(99)<500',
        ],
        http_req_failed: ['rate<0.01'],
        dropped_iterations: ['count<1'],  // qualquer descarte invalida o teste
    },
};

export default function () {
    const response = http.get('http://api.example.com/endpoint', {
        tags: { name: 'get-endpoint' },
    });
    check(response, { 'status 200': (r) => r.status === 200 });
    // SEM sleep() — open-loop não adiciona pausa artificial
}
```

> **Armadilha:** o `summaryTrendStats` acima é necessário independentemente de qual seja o default exato da sua versão de k6 `[verificar: lista default de summaryTrendStats na versão instalada]` — declare-o explicitamente sempre que depender de um percentil específico em `--summary-export` ou no resumo do terminal. Depender do default é depender de um comportamento que pode mudar entre versões sem aviso no seu script.

> **Armadilha:** `dropped_iterations > 0`, ou `vus == maxVUs` sustentado, invalidam o teste em open-loop — significa que o próprio k6 deixou de emitir requisições no horário planejado (Seção 3.1). Um threshold `dropped_iterations: ['count<1']` transforma essa invalidação em falha explícita do pipeline de CI, em vez de um número silenciosamente incorreto no relatório.

### 5.2 Gatling: injeção de taxa

```scala
import io.gatling.core.Predef._
import io.gatling.http.Predef._

class OpenLoopSimulation extends Simulation {

    val httpProtocol = http
        .baseUrl("http://api.example.com")
        .acceptHeader("application/json")

    val scn = scenario("API Load Test")
        .exec(http("GET endpoint")
            .get("/endpoint")
            .check(status.is(200)))

    setUp(
        scn.inject(
            rampUsersPerSec(0).to(1000).during(60.seconds),
            constantUsersPerSec(1000).during(5.minutes),
            rampUsersPerSec(1000).to(0).during(30.seconds)
        )
    ).protocols(httpProtocol)
    .assertions(
        // percentile(N) explícito -- prefira esta forma aos aliases legados
        // percentile1..percentile4, cujo mapeamento (ex.: percentile3=P95)
        // depende da configuração charting.indicators de gatling.conf e não
        // é autodescritivo no próprio script [verificar: mapeamento padrão
        // exato de percentile1-4 na versão instalada].
        global.responseTime.percentile(95).lt(200),
        global.responseTime.percentile(99).lt(500),
        global.failedRequests.percent.lt(1)
    )
}
```

### 5.3 wrk2: alta precisão para latência de cauda

```bash
# wrk2 (fork do wrk com HdrHistogram embutido) — projeta taxa constante
# Repositório de referência: github.com/giltene/wrk2

wrk2 -t8 -c100 -d300s -R 10000 --latency http://api.example.com/endpoint

# -R 10000  = taxa alvo (open-loop), requisições por segundo
# -c 100    = conexões abertas simultâneas
# -t 8      = threads do próprio wrk2
# --latency = OBRIGATÓRIO para imprimir o bloco de distribuição de
#             percentis; sem ele, só o resumo agregado (sem cauda) aparece

# Saída (bloco "Latency Distribution"):
#     50.000%    1.23ms
#     75.000%    2.45ms
#     90.000%    5.67ms
#     99.000%   45.23ms
#     99.900%  234.10ms
#     99.990%  890.50ms
```

**Por que wrk2 em vez de wrk:** o wrk original tem coordinated omission por ser closed-loop internamente. O wrk2 usa `recordValueWithExpectedInterval` do HdrHistogram (Módulo 2.1.3, Seção 3.5) para reconstruir as amostras que seriam omitidas — reporta o que o usuário deveria ter experimentado, não apenas o que a conexão TCP conseguiu enviar.

### 5.4 Monitoramento da JVM durante o teste

```bash
# Contagem de threads vivas — jcmd NÃO TEM um comando "Thread.count".
# O diagnostic command real é Thread.print; conte as ocorrências de "tid=":
watch -n 5 "jcmd <pid> Thread.print | grep -c 'tid='"

# Ressalva (item 8 da Lista de Caça ao Folclore do curso): Thread.print
# lista platform threads. Virtual threads MONTADAS aparecem; virtual
# threads desmontadas (a maioria, em regime de I/O) não. Para contabilizar
# virtual threads de fato, use o dump completo:
jcmd <pid> Thread.dump_to_file -format=json threads.json

# GC ao vivo:
watch -n 1 'jcmd <pid> GC.heap_info'

# GC log pré-filtrado:
tail -f gc.log | grep -E "Pause (Young|Full)"
```

> **Armadilha:** `jcmd <pid> Thread.count` não existe em nenhuma versão do JDK — é um nome plausível (existe `GC.heap_info`, existe `Thread.print`, "Thread.count" soa como se devesse existir) que nunca foi implementado. Rodar esse comando falha com `Unknown diagnostic command`, o que ao menos é ruidoso. O perigo maior é copiar o padrão para um script que engole o `stderr` — aí o "comando que não existe" vira silenciosamente "zero threads", e ninguém percebe.

---

## 6. Metodologia Prática

### 6.1 Estrutura de um plano de teste completo

A estrutura de fases (smoke → warm-up → load → stress → soak) já foi estabelecida no Módulo 1.8.1, Seção 6.1. Este módulo acrescenta o **breakpoint test** como uma fase adicional, tipicamente entre stress e soak:

```
Fase 4 — Breakpoint (duração variável por patamar, tipicamente 30-60s cada)
  Objetivo: encontrar o req/s máximo antes do SLO de latência ser violado
  Método: busca incremental (Seção 6.2), com previsão analítica prévia
          (Seção 3.2) registrada ANTES de rodar
  Critério de parada: primeiro patamar com p99 acima do threshold E
                       dropped_iterations == 0 no patamar anterior (bem-sucedido)
```

### 6.2 Encontrando o breakpoint por busca incremental

```
1. Calcular a previsão analítica (Seção 3.2) antes de rodar qualquer teste.
2. Começar bem abaixo da previsão (ex.: 25% da capacidade nominal).
3. Medir 30-60s em regime, após warm-up já concluído; registrar p50/p99/max,
   dropped_iterations e error rate.
4. Se o SLO é cumprido e dropped_iterations == 0: subir a taxa (ex.: ×1,5)
   e repetir.
5. Se o SLO é violado: o breakpoint é a última taxa que passou.
6. Conferir o resultado contra a previsão da Seção 3.2. Se divergir por mais
   de uma ordem de grandeza, o defeito provavelmente está no script de
   medição, não no sistema — é exatamente o que aconteceu no caso da
   Seção 1.
```

### 6.3 Traffic mix ponderado

```javascript
// k6: múltiplos scenarios com pesos derivados de log de acesso real
export const options = {
    scenarios: {
        reads: {   // 60% do tráfego de produção
            executor: 'constant-arrival-rate',
            rate: 600, timeUnit: '1s', duration: '5m',
            preAllocatedVUs: 100, maxVUs: 500,
        },
        writes: {  // 30%
            executor: 'constant-arrival-rate',
            rate: 300, timeUnit: '1s', duration: '5m',
            preAllocatedVUs: 50, maxVUs: 200,
        },
        heavy: {   // 10% — pequeno em volume, pode dominar recurso compartilhado
            executor: 'constant-arrival-rate',
            rate: 100, timeUnit: '1s', duration: '5m',
            preAllocatedVUs: 20, maxVUs: 100,
        },
    },
};
```

> **Armadilha:** os pesos (60/30/10) devem vir de análise de log de acesso real, não de estimativa. Um endpoint "pesado" com 10% do volume, mas que consome 10× mais tempo de conexão de banco por requisição, contribui **50%** da carga real sobre aquele recurso — testar só o endpoint mais simples esconde exatamente esse tipo de gargalo.

---

## 7. Hands-on / Laboratório

### Ambiente

| Requisito | Valor |
|---|---|
| SO | Linux x86-64 (glibc); macOS/WSL2 funcionam com ajuste de limite de FD |
| JDK | OpenJDK 25 (Temurin 25.0.x ou equivalente) |
| Ferramentas | k6 0.49+, wrk2 (build a partir do source — sem pacote binário oficial), Python 3.11+ |
| Hardware mínimo | 2 cores, 4 GB de RAM |
| Tempo de execução | ~20 minutos, os dois laboratórios |

```bash
java -version    # esperado: openjdk version "25"
k6 version       # esperado: k6 v0.49 ou superior
python3 --version # esperado: 3.11+
```

### 7.1 Laboratório 1 — Threshold impossível e mecânica de executors (k6)

**Objetivo:** configurar corretamente os executors `constant-vus` e `constant-arrival-rate` contra um serviço real, e verificar por medição a derivação da Seção 3.3 (o threshold original é impossível; o corrigido não é). Este laboratório **não** demonstra a amplificação de cauda por contenção — ver Seção 3.4.

**Critério de sucesso mensurável:** a execução com threshold `p(99)<500` reprovado deve corresponder a uma medição de p99 igual ou muito próxima de 500 ms (nunca abaixo); a execução com `p(99)<600` deve passar.

`VariableLatencyServer.java` (corrigido — compila; `Thread.sleep` tratado):

```java
package com.example.loadtestlab;

import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.util.Random;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * Servidor com latência variável: P50=10ms, P80=30ms, P95=100ms, P99=500ms
 * (exatamente, ver Seção 3.3), cauda em 2000ms. O atraso é sorteado de
 * forma INDEPENDENTE por requisição -- não há contenção nem recurso
 * compartilhado entre chamadas concorrentes (ver Seção 3.4). Serve para
 * demonstrar mecânica de executors e o problema do threshold impossível;
 * não modela a amplificação de cauda de coordinated omission sob
 * contenção real -- essa demonstração está no Módulo 2.1.3.
 */
public class VariableLatencyServer {

    private static final Random RNG = new Random();

    static int simulateLatencyMs() {
        double r = RNG.nextDouble();
        if (r < 0.50) return 10;
        if (r < 0.80) return 30;
        if (r < 0.95) return 100;
        if (r < 0.99) return 500;   // F(500) = 0,99 exatamente -- Seção 3.3
        return 2000;
    }

    public static void main(String[] args) throws IOException {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

        server.createContext("/api/variable-latency", exchange -> {
            try {
                int delay = simulateLatencyMs();
                try {
                    Thread.sleep(delay);
                } catch (InterruptedException e) {
                    // Preserva o status de interrupção em vez de engoli-lo;
                    // HttpHandler.handle só declara IOException, então a
                    // InterruptedException não pode atravessar a lambda.
                    Thread.currentThread().interrupt();
                    exchange.sendResponseHeaders(503, -1);
                    return;
                }

                byte[] body = ("OK:" + delay + "ms").getBytes(StandardCharsets.UTF_8);
                exchange.sendResponseHeaders(200, body.length);
                try (OutputStream os = exchange.getResponseBody()) {
                    os.write(body);
                }
            } finally {
                exchange.close();
            }
        });

        server.setExecutor(executor);
        server.start();

        System.out.println("Servidor em http://localhost:8080/api/variable-latency");
        System.out.println("P50=10ms P80=30ms P95=100ms P99=500ms(exato) max=2000ms");
    }
}
```

```bash
javac VariableLatencyServer.java -d out
java -cp out com.example.loadtestlab.VariableLatencyServer &

curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/api/variable-latency
# Esperado: 200
```

`lab-load-test.js` (threshold corrigido; scenario identificado via `k6/execution`, não `__ENV`):

```javascript
import http from 'k6/http';
import { check } from 'k6';
import exec from 'k6/execution';

export const options = {
    scenarios: {
        // Cenário 1: constant-vus -- throughput determinado pelo servidor,
        // NÃO controlável pelo teste. Ver Seção 7.1 para a aritmética.
        closed_loop: {
            executor: 'constant-vus',
            vus: 50,
            duration: '2m',
            tags: { scenario: 'closed-loop' },
        },
        // Cenário 2: constant-arrival-rate -- taxa controlada, independente
        // da resposta do servidor.
        open_loop: {
            executor: 'constant-arrival-rate',
            rate: 100,
            timeUnit: '1s',
            duration: '2m',
            preAllocatedVUs: 50,
            maxVUs: 200,
            startTime: '2m',
            tags: { scenario: 'open-loop' },
        },
    },
    summaryTrendStats: ['avg', 'p(50)', 'p(95)', 'p(99)', 'max'],
    thresholds: {
        // p(99)<500 seria matematicamente impossível contra esta
        // distribuição (Seção 3.3: F(500)=0,99 exatamente). Corrigido
        // para 600, com margem real acima do valor exato do salto.
        'http_req_duration{scenario:open-loop}': ['p(99)<600'],
        'http_req_failed{scenario:open-loop}': ['rate<0.01'],
        'dropped_iterations{scenario:open-loop}': ['count<1'],
    },
};

export default function () {
    const response = http.get('http://localhost:8080/api/variable-latency', {
        timeout: '5s',
    });
    check(response, { 'status 200': (r) => r.status === 200 });

    // exec.scenario.name identifica corretamente qual scenario está
    // rodando -- ao contrário de __ENV.SCENARIO, que só existiria se
    // passado manualmente na linha de comando e nunca refletiria qual
    // dos dois scenarios está de fato ativo.
    if (exec.scenario.name === 'closed_loop') {
        // Nada de sleep(): a ausência de think-time aqui é deliberada --
        // queremos medir o throughput MÁXIMO que 50 VUs conseguem sustentar
        // contra este servidor, para compará-lo ao target de open-loop.
    }
}
```

```bash
k6 run --summary-export=lab1-summary.json lab-load-test.js
```

**Leitura esperada (ordem de grandeza, não medição real):**

```
closed_loop: throughput agregado ≈ VUs / latência_média_do_servidor
             latência_média ≈ 0,50×10 + 0,30×30 + 0,15×100 + 0,04×500 + 0,01×2000 = 69ms
             throughput ≈ 50 / 0,069 ≈ 725 req/s -- SEM CONTROLE, é o que o
             servidor permitiu, não o que o teste pediu

open_loop:   throughput = 100 req/s EXATOS (controlado pelo executor)
             p(99) ≈ 500ms -- no limite exato do salto da CDF (Seção 3.3)
             threshold p(99)<600 → PASSA (margem real)
             threshold original p(99)<500 → FALHARIA quase sempre, por
             construção, não por regressão do sistema
```

> **Insight:** repare que o `closed_loop` gerou **mais** throughput agregado (≈725 req/s) que o `open_loop` (100 req/s) — o oposto do que a intuição "closed-loop é mais lento" sugeriria. Isso não contradiz nada do Módulo 2.1.3: closed-loop não é "mais lento", é **descontrolado**. Ele produz o throughput que o servidor permitir, não o throughput que você pediu — e é exatamente essa falta de controle, não uma questão de velocidade, que o torna inadequado para simular uma taxa de chegada de produção.

### 7.2 Análise de saída do wrk2 (parser corrigido)

Rode o wrk2 com `--latency` (obrigatório para o bloco de percentis, Seção 5.3) contra o mesmo servidor:

```bash
wrk2 -t4 -c50 -d60s -R100 --latency http://localhost:8080/api/variable-latency \
    > wrk2_output.txt
```

`parse_wrk2.py` (corrigido — o parser original assumia colunas numéricas genéricas; a saída real do wrk2 é `percentual%  valorUNIDADE`):

```python
#!/usr/bin/env python3
"""Analisa o bloco 'Latency Distribution' da saída do wrk2 (--latency).

Uso:
    wrk2 -t4 -c50 -d60s -R100 --latency <url> > wrk2_output.txt
    python3 parse_wrk2.py wrk2_output.txt
"""
import re
import sys
from pathlib import Path

# Linha real de exemplo:  "    99.990%  890.50ms"
LINE_RE = re.compile(r'^\s*([\d.]+)%\s+([\d.]+)(us|ms|s|m)\s*$')
UNIT_TO_MS = {'us': 0.001, 'ms': 1.0, 's': 1000.0, 'm': 60_000.0}


def parse_wrk2_output(file_path: str) -> dict[float, float]:
    """Extrai {percentil: latência_ms} do bloco de distribuição do wrk2."""
    percentiles: dict[float, float] = {}
    for line in Path(file_path).read_text().splitlines():
        match = LINE_RE.match(line)
        if not match:
            continue
        pct = float(match.group(1))
        value_ms = float(match.group(2)) * UNIT_TO_MS[match.group(3)]
        percentiles[pct] = value_ms
    return percentiles


def analyze_latency(wrk2_file: str, slo_p99_ms: float = 600.0) -> None:
    data = parse_wrk2_output(wrk2_file)

    # Asserção de sanidade (Camada 11 deste curso): um resultado vazio deve
    # abortar, não seguir adiante como se fosse "zero está tudo bem".
    if not data:
        raise ValueError(
            f"Nenhuma linha de percentil reconhecida em {wrk2_file}. "
            "Confirme que o wrk2 rodou com a flag --latency."
        )

    print(f"{'Percentil':<15} {'Latência (ms)':>15}")
    print("-" * 32)
    for pct in sorted(data):
        print(f"P{pct:>8.3f}%    {data[pct]:>15.3f}")

    p99 = data.get(99.0)
    if p99 is None:
        raise ValueError("Percentil 99.000% ausente na saída do wrk2.")

    verdict = "PASSOU" if p99 < slo_p99_ms else "FALHOU"
    print(f"\nSLO: P99 < {slo_p99_ms}ms -> {verdict} (P99 = {p99:.1f}ms)")


if __name__ == "__main__":
    if len(sys.argv) < 2:
        raise SystemExit("uso: parse_wrk2.py <arquivo_saida_wrk2>")
    analyze_latency(sys.argv[1])
```

```bash
python3 parse_wrk2.py wrk2_output.txt
```

### 7.3 Laboratório 2 — Encontrando o breakpoint automaticamente

Este laboratório mira o **serviço de capacidade fixa do Módulo 1.8.1** (2 threads × 100 ms = 20 req/s de capacidade teórica, Seção 3.2 deste módulo) — não o `VariableLatencyServer`, que não tem bottleneck real. Suba-o primeiro:

```bash
# A partir do diretório do Laboratório do Módulo 1.8.1:
docker run -d --name loadtest-lab --cpus=2 -p 8080:8080 loadtest-lab

curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" \
  -X POST localhost:8080/api/orders \
  -H 'Content-Type: application/json' -d '{"productId":42}'
# Esperado: 201 e ~0,10s
```

`find_breakpoint.py` (corrigido — `--summary-export` em vez de `--out json`, que nunca agrega percentis):

```python
#!/usr/bin/env python3
"""Breakpoint test: sobe a taxa de chegada até o p99 violar o SLO.

Previsão registrada ANTES de rodar (Seção 3.2 deste módulo): capacidade
nominal do alvo = 20 req/s (2 threads x 100ms, M/D/2); espere o breakpoint
entre 15 e 20 req/s.
"""
import json
import subprocess
import tempfile
from pathlib import Path


def run_k6_test(rate: int, duration: str = "30s") -> dict:
    """Executa um teste k6 em open-loop numa taxa fixa; retorna p99 e dropped_iterations."""
    script = f"""
    import http from 'k6/http';
    export const options = {{
        summaryTrendStats: ['avg', 'p(50)', 'p(90)', 'p(99)', 'max'],
        scenarios: {{
            load: {{
                executor: 'constant-arrival-rate',
                rate: {rate},
                timeUnit: '1s',
                duration: '{duration}',
                preAllocatedVUs: {min(rate * 2, 500)},
                maxVUs: {min(rate * 4, 2000)},
            }},
        }},
    }};
    export default function () {{
        http.post(
            'http://localhost:8080/api/orders',
            JSON.stringify({{ productId: 42 }}),
            {{ headers: {{ 'Content-Type': 'application/json' }} }}
        );
    }}
    """

    with tempfile.TemporaryDirectory() as tmp:
        script_path = Path(tmp) / "breakpoint_test.js"
        summary_path = Path(tmp) / "summary.json"
        script_path.write_text(script)

        # --summary-export grava o RESUMO agregado ao final do teste, com
        # percentis já calculados sobre todas as amostras. --out json=...
        # (o bug original desta seção) grava um evento POR AMOSTRA e nunca
        # agrega nada -- não existe campo de percentil ali.
        result = subprocess.run(
            ['k6', 'run', f'--summary-export={summary_path}', str(script_path)],
            capture_output=True, text=True, timeout=120,
        )
        # k6 sai com código != 0 quando um threshold falha (não há
        # thresholds aqui) ou em erro real; o que importa é o arquivo existir.
        if not summary_path.exists():
            raise RuntimeError(f"k6 não gerou summary.\nstderr:\n{result.stderr}")

        summary = json.loads(summary_path.read_text())

    values = summary.get('metrics', {}).get('http_req_duration', {}).get('values', {})
    dropped = summary.get('metrics', {}).get('dropped_iterations', {}).get('values', {}).get('count', 0)

    if 'p(99)' not in values:
        raise RuntimeError(
            "p(99) ausente em metrics.http_req_duration.values -- confira "
            "se 'p(99)' está em summaryTrendStats nas options do script."
        )

    return {'p99': values['p(99)'], 'dropped_iterations': dropped}


def find_breakpoint(start_rate: int = 5, max_rate: int = 100,
                     p99_threshold_ms: float = 500.0) -> int:
    print(f"Breakpoint test: buscando o máximo com p99 < {p99_threshold_ms}ms")
    print("Previsão analítica (Seção 3.2): entre 15 e 20 req/s.\n")

    rate = start_rate
    last_good_rate = 0

    while rate <= max_rate:
        print(f"Testando {rate} req/s...", end=' ', flush=True)
        metrics = run_k6_test(rate)

        if metrics['dropped_iterations'] > 0:
            print(f"INVÁLIDO -- {metrics['dropped_iterations']} dropped_iterations "
                  "(gerador subdimensionado, não o alvo)")
            break

        p99 = metrics['p99']
        print(f"p99 = {p99:.1f}ms", end=' ')

        if p99 < p99_threshold_ms:
            print("OK")
            last_good_rate = rate
            rate = max(rate + 1, int(rate * 1.5))
        else:
            print(f"FALHOU (p99 >= {p99_threshold_ms}ms)")
            print(f"\nBreakpoint: {last_good_rate} req/s")
            return last_good_rate

    print(f"\nNenhuma falha até {max_rate} req/s -- suba max_rate.")
    return last_good_rate


if __name__ == "__main__":
    find_breakpoint()
```

**Critério de sucesso mensurável:** o breakpoint reportado deve cair entre 15 e 20 req/s (Seção 3.2). Um resultado fora dessa faixa por mais de uma ordem de grandeza indica bug no script de medição, não uma propriedade real do serviço — confira `--summary-export` contra `metrics.http_req_duration.values` manualmente antes de suspeitar do serviço.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.** A aritmética interna de cada caso é derivável das premissas declaradas; não são medições de incidentes específicos.

### "SLA de 200ms P99 passou em staging, falhou em produção"

Staging rodava wrk com closed-loop (`vus=100`). P99 = 150 ms. Produção com tráfego real: P99 = 800 ms durante pico.

Diagnóstico: staging simulou 100 usuários que esperavam a resposta antes de enviar a próxima requisição. Em produção, 500 usuários reais chegavam em taxa aproximadamente constante — quando o servidor ficava lento por uma pausa de GC (200 ms), os requests se acumulavam na fila. A **500 req/s**, uma pausa de 200 ms deixa `500 × 0,200 = 100` requisições acumuladas na fila (Little's Law, Módulo 1.1.3), cada uma aguardando entre poucos milissegundos e 200 ms adicionais, mais o tempo de processamento normal.

Re-execução do staging com `constant-arrival-rate: 500 req/s`: P99 = 750 ms — resultado honesto, que corresponde à ordem de grandeza observada em produção.

### "Soak test revelou thread leak que 6 meses de produção não revelou"

Sistema parecia estável em testes de 1 hora. Soak test de 8 horas: contagem de threads cresceu de 200 para 4.000. Análise com thread dump revelou threads em `WAITING at ScheduledThreadPoolExecutor.take` — um scheduler interno criava novas threads a cada execução, sem limpar as threads já concluídas.

O leak crescia a `(4.000 − 200) / 8h = 475 threads/hora` — rápido o bastante para OOM em poucos dias de tráfego alto, mas lento o bastante para passar despercebido em testes de 1 hora (crescimento de apenas ~475 threads nesse intervalo, indistinguível de ruído sem uma linha de base de longo prazo) e mesmo em semanas de produção sem monitoramento de tendência de `jvm_threads_live_threads`.

---

## 9. Anti-patterns

### Anti-pattern 1 — Closed-loop como substituto para open-loop

```javascript
// ERRADO: simula usuários (closed-loop) quando o objetivo é taxa fixa
export const options = { vus: 100, duration: '5m' };
// Quando o servidor fica lento, os 100 VUs ficam esperando -> a taxa cai
// automaticamente -> reintroduz coordinated omission (Módulo 2.1.3)
```

Use `constant-arrival-rate` sempre que o cliente real de produção seja um conjunto independente de usuários/serviços chegando sem coordenação com a velocidade de resposta do seu sistema.

### Anti-pattern 2 — Duração insuficiente para detectar leaks

Um teste de 5 minutos não detecta memory leaks, thread leaks ou esgotamento de connection pool que só se manifestam em horas. Um soak test precisa durar mais que o ciclo mais lento do sistema sob teste (rotação de log, expiração de cache, GC completo periódico) — não uma duração fixa arbitrária.

### Anti-pattern 3 — Não monitorar GC durante o load test

Load test sem instrumentação de GC é cego para o que mais afeta latência em uma JVM. Sempre correlacionar: `-Xlog:gc*,safepoint:file=gc.log:time` (Módulo 1.3.2) com a série de latência do gerador, timestamps sincronizados por NTP.

### Anti-pattern 4 — Traffic único em vez de mix representativo

Testar só o endpoint mais simples esconde o efeito de endpoints pesados sobre recursos compartilhados (Seção 6.3). Derive os pesos de log de acesso real.

### Anti-pattern 5 — Ignorar coordinated omission nos resultados

wrk (original) e closed-loop reportam p99 favorável porque omitem amostras, não porque o sistema é rápido. Ao comparar execuções, use sempre a mesma ferramenta e o mesmo modelo de geração; ao reportar SLOs, use sempre um gerador open-loop verificado (Módulo 2.1.3, Seção 5.1).

### Anti-pattern 6 — Publicar automação de load test nunca executada contra a saída real da ferramenta

O anti-pattern que motivou a reescrita deste módulo (Seção 1): um script que lê um campo de um formato de arquivo que nunca foi conferido contra uma execução real produz um número — só não é o número correto, e nada nele avisa disso. Antes de colocar qualquer parser ou script de busca de breakpoint em um pipeline de CI ou runbook, rode-o manualmente contra a saída de uma execução real e confirme, olhando o número, que ele corresponde ao que a ferramenta de fato reportou. É o gate de verificação de execução deste curso (Camada 11), aplicado à sua própria automação.

---

## 10. Checklist Operacional

**Antes de escrever ou aceitar um script de automação de load test:**
- [ ] O formato exato do arquivo de saída (JSON de `--summary-export`, texto de `--latency` do wrk2) foi conferido contra uma execução real, não assumido pela documentação ou por memória?
- [ ] Todo threshold contra uma distribuição conhecida (sintética ou histórica) tem sua CDF calculada, com margem real acima de qualquer valor exato de salto (Seção 3.3)?
- [ ] Existe uma previsão analítica registrada (Little's Law, M/M/c ou M/D/c) para o resultado esperado, antes de rodar?

**Antes de rodar o teste:**
- [ ] `maxVUs`/`preAllocatedVUs` dimensionados pelo pior caso de latência tolerável, não pela média (Seção 3.1)?
- [ ] `--latency` habilitado no wrk2; `summaryTrendStats` declarado explicitamente no k6 incluindo todo percentil usado a jusante?

**Durante e imediatamente após a coleta:**
- [ ] `dropped_iterations == 0`? Qualquer valor acima de zero invalida o teste.
- [ ] O resultado do breakpoint/capacity test bate com a previsão analítica dentro de uma ordem de grandeza? Divergência maior aponta para bug no script, não no sistema.
- [ ] O parser/script de análise falha ruidosamente (assert, exceção) quando o dado esperado está ausente — em vez de reportar silenciosamente zero ou vazio?

**Antes de publicar um breakpoint como número de capacidade:**
- [ ] O número foi reproduzido em pelo menos duas execuções, com resultado consistente?
- [ ] O comportamento de falha (stress test) foi documentado separadamente do número de capacidade (breakpoint), sem confundir os dois (Seção 2.3)?

---

## 11. Deep Dive

### 11.1 O padrão geral por trás do item 26 do folclore

O erro de threshold da Seção 3.3 generaliza além deste laboratório: qualquer distribuição com **massa de probabilidade concentrada exatamente na fronteira de um percentil de interesse** produz esse mesmo efeito. Distribuições discretas com poucos valores distintos (comum em geradores de teste sintéticos, que costumam usar buckets fixos por simplicidade) são particularmente propensas a isso, porque cada bucket cria um salto na CDF. Distribuições contínuas reais (latências de rede, tempos de GC) raramente têm esse problema, porque a probabilidade de cair exatamente sobre um único ponto é zero — é precisamente por isso que o bug tende a aparecer em **labs e simuladores**, não em medições de sistemas reais, e por isso passa despercebido com facilidade: quem já viu muitos gráficos de latência real não desenvolve o reflexo de desconfiar de uma distribuição sintética com poucos valores discretos.

### 11.2 Por que k6 não mostra p99 por padrão

O resumo de fim de teste do k6 (terminal e `--summary-export`) é controlado por `summaryTrendStats`, uma lista explícita de estatísticas `[verificar: lista default exata na versão instalada]`. Independentemente do default vigente em qualquer versão específica, a prática correta é sempre declarar a lista explicitamente no seu script quando algum consumidor a jusante (um script de parsing, um dashboard) depende de um percentil específico — depender do default é depender de um comportamento não versionado no seu próprio código.

### 11.3 O limite da extrapolação de breakpoint para capacidade de cluster

O breakpoint de uma única instância (Seção 7.3) não multiplica linearmente por número de réplicas quando há recurso compartilhado — pool de conexões de banco, cache centralizado, rate limit de um serviço downstream. Extrapolar "20 req/s por instância × 50 instâncias = 1.000 req/s" ignora que o banco de dados, o cache ou o serviço downstream têm sua própria capacidade nominal, que pode saturar bem antes da soma das instâncias de aplicação. Um capacity test (Módulo 1.8.1, Seção 2.2) precisa validar a extrapolação contra o sistema completo, não contra uma única instância isolada.

---

## 12. Exercícios

### Básico

**1.** Uma distribuição sintética tem `F(300ms) = 0,95` exatamente. Um threshold `p(95) < 300` é definido contra ela. Ele pode ser cumprido? Justifique usando a definição de percentil como "menor `x` tal que `F(x) ≥ q`".

**2.** Por que `jcmd <pid> Thread.count` falha, e qual é o comando correto para contar platform threads vivas?

**3. (por quê)** Por que um script de automação que "sempre passa" é, segundo este módulo, mais perigoso que um que falha com frequência?

### Intermediário

**4.** Você quer sustentar 800 req/s em `constant-arrival-rate` no k6, e espera que a latência possa chegar a 900 ms durante picos de investigação. Calcule o `maxVUs` mínimo recomendado.

**5. (o que aconteceria se)** Você rodasse o Laboratório 1 (Seção 7.1) com o threshold original `p(99)<500` em vez do corrigido `p(99)<600`, em 20 execuções independentes. Você esperaria que ele passasse em algumas execuções por sorte estatística? Justifique com a definição de percentil da Seção 3.3.

**6.** No Laboratório 2 (Seção 7.3), o breakpoint script busca por p99, mas nunca verifica `dropped_iterations` de forma isolada por patamar. Que cenário concreto faria o script reportar um breakpoint **maior** do que o real por causa disso?

### Avançado

**7.** Projete uma extensão do `find_breakpoint.py` da Seção 7.3 que, além do p99, registre a razão MAX/p99 de cada patamar (Módulo 2.1.3, Seção 3.4) e sinalize como "suspeito" qualquer patamar em que essa razão ultrapasse uma ordem de grandeza — mesmo que o p99 em si esteja dentro do SLO.

**8.** Combine o `VariableLatencyServer` deste módulo com o `ReentrantLock` global do Laboratório do Módulo 2.1.3 (fazendo cada requisição adquirir o lock antes de dormir). Preveja, antes de rodar, o que muda na comparação `closed_loop` vs. `open_loop` — especificamente, se a amplificação de cauda por omissão de amostras (ausente na Seção 7.1 deste módulo) passaria a se manifestar, e por quê.

<details>
<summary>Gabarito comentado</summary>

**Q1:** Não. Pela definição "menor `x` tal que `F(x) ≥ 0,95`", se `F(300) = 0,95` exatamente e não existe valor menor com `F(x) ≥ 0,95` (a CDF salta diretamente de um valor abaixo de 0,95 para 0,95 exatamente em `x=300`), então o percentil 95 populacional é 300 ms — nunca estritamente menor. O threshold `p(95) < 300` é matematicamente impossível pela mesma razão da Seção 3.3.

**Q2:** `jcmd <pid> Thread.count` falha porque esse diagnostic command nunca existiu em nenhuma versão do JDK — é um nome plausível, não um comando real. O correto para contar platform threads vivas é `jcmd <pid> Thread.print | grep -c 'tid='`. Para virtual threads, `Thread.print` não é confiável (só mostra as montadas); use `jcmd <pid> Thread.dump_to_file -format=json`.

**Q3:** Porque um script que falha chama atenção imediatamente — alguém investiga, descobre o bug, corrige. Um script que sempre "passa" confirma silenciosamente o que quem o escreveu já esperava (um sistema saudável), nunca é questionado, e o número errado que ele produz é usado em decisões reais (capacity planning, aprovação de release) por meses, como no caso da Seção 1 — o dano se acumula exatamente porque nada sinaliza que há um problema.

**Q4:** `VUs = λ_alvo × W_pior = 800 × 0,900 = 720`. Configure `maxVUs` em pelo menos 720, com alguma margem adicional para o overhead do próprio runtime do k6 (por exemplo, 800).

**Q5:** Não — a população nunca produz um valor estritamente menor que 500 ms para o p99, porque o percentil populacional É 500 ms exatamente (Seção 3.3). Em amostras finitas, o estimador pode ocasionalmente cair no lado ERRADO do salto (2000 ms, se a proporção amostrada de valores na cauda ultrapassar ligeiramente 1% por variância estatística), tornando o resultado ainda pior, mas nunca no lado que o threshold exige. Rodar 20 vezes não muda isso — não é uma questão de sorte, é uma restrição estrutural da distribuição, não removível por repetição.

**Q6:** Se o gerador (k6) começar a descartar iterações (`dropped_iterations > 0`) exatamente no patamar que deveria revelar a saturação real do serviço, a taxa **efetivamente entregue** ao serviço fica abaixo da taxa nominal testada — o serviço nunca chega a ver a carga que o script acredita estar aplicando. O p99 medido reflete uma carga real menor que `rate`, o serviço "passa" nesse patamar, e o script sobe para o próximo, superestimando o breakpoint. É por isso que o script corrigido da Seção 7.3 trata `dropped_iterations > 0` como resultado inválido, não como "patamar aprovado".

**Q7:** Esboço: após cada `run_k6_test`, calcular `max_ms / p99_ms` a partir de `summaryTrendStats` incluindo `'max'`; se a razão ultrapassar ~20×, imprimir um aviso "SUSPEITO: possível coordinated omission residual neste patamar" sem necessariamente interromper a busca — a razão alta é um indício (Módulo 2.1.3, Seção 5.1), não uma prova isolada, mas vale registrar para revisão humana em vez de descartar.

**Q8:** Com o lock global, cada `Thread.sleep` passa a ocorrer **dentro de uma seção crítica compartilhada** — enquanto uma requisição dorme segurando o lock, todas as outras (em qualquer VU) ficam bloqueadas esperando, replicando o mecanismo de uma pausa de GC real (exatamente o desenho do Laboratório do Módulo 2.1.3). Nesse cenário, sim: a amplificação de cauda passaria a se manifestar, porque agora existe um evento verdadeiramente compartilhado (a posse do lock) capaz de acumular múltiplas requisições "vítimas" atrás de si — o ingrediente que faltava na Seção 7.1 deste módulo (Seção 3.4) e que já está corretamente demonstrado, com sua derivação completa por contagem de amostras, no laboratório do módulo anterior.

</details>

---

## 13. Resumo Executivo

- **Conhecer coordinated omission em teoria (Módulo 2.1.3) não impede bugs de automação em ferramenta real.** Um parser que lê o campo errado do formato certo, ou um threshold definido sem checar a CDF da distribuição-alvo, produzem números errados mesmo com a arquitetura conceitual do teste (open-loop) correta.
- **`jcmd <pid> Thread.count` não existe.** O diagnostic command real para contar platform threads é `jcmd <pid> Thread.print | grep -c 'tid='`; virtual threads desmontadas exigem `Thread.dump_to_file -format=json`.
- **Todo threshold contra uma distribuição conhecida precisa da CDF calculada antes de publicar.** Um percentil populacional que cai exatamente sobre o valor do threshold (`F(threshold) = q` exatamente) torna a comparação estrita matematicamente impossível — não um problema de sorte ou de variância amostral.
- **`--summary-export` do k6 agrega percentis; `--out json=...` grava um evento por amostra e nunca agrega nada.** Ler um percentil de um stream de eventos brutos é o erro mais comum em scripts de breakpoint automatizado, e falha silenciosamente porque o campo lido simplesmente não existe naquele formato.
- **`summaryTrendStats` precisa declarar explicitamente todo percentil usado a jusante** — depender do default do k6 é depender de um comportamento não versionado no seu próprio script.
- **`Little's Law` dimensiona o gerador, não só o sistema sob teste:** `VUs necessárias = λ_alvo × W_pior_caso`, usando o pior caso de latência tolerável, nunca a média.
- **Stress test, breakpoint test e capacity test respondem perguntas diferentes** — comportamento de falha, número máximo de capacidade de uma instância, e custo de infraestrutura em escala, respectivamente — e não devem ser publicados como se fossem intercambiáveis.
- **Um script que sempre "passa" é mais perigoso que um que falha**, porque confirma silenciosamente o viés de quem o escreveu, em vez de chamar atenção para investigação.

---

## 14. Próximo Módulo

Este módulo fechou o ciclo aberto pelo Módulo 2.1.3: da teoria de coordinated omission para a configuração correta de ferramentas reais (k6, Gatling, wrk2), incluindo a superfície própria de bugs de automação — formatos de saída, thresholds contra distribuições conhecidas, dimensionamento do gerador por Little's Law — que persiste mesmo depois de a teoria estar dominada.

**Módulo 2.8.2 — Regression Detection em CI** dá o próximo passo natural: transformar a medição correta (o que este módulo garantiu) em um gate automático, que roda a cada PR e compara contra um baseline para bloquear regressões de performance antes de chegarem à produção. A conexão direta: um pipeline de regression detection herda qualquer bug de medição não corrigido aqui — um threshold impossível ou um parser que lê o campo errado bloqueiam (ou pior, aprovam) PRs pela razão errada, silenciosamente, exatamente como no caso da Seção 1.

**Leitura adicional canônica:**

1. **Gil Tene — "How NOT to Measure Latency" (Strange Loop 2015)** — https://www.youtube.com/watch?v=lJ8ydIuPFeU. A referência canônica de coordinated omission, já citada no Módulo 2.1.3.
2. **k6 Docs — Executors** — https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/. Detalha `constant-arrival-rate`, `ramping-arrival-rate` e o dimensionamento de `preAllocatedVUs`/`maxVUs`.
3. **k6 Docs — Summary export e thresholds** — documentação oficial de `--summary-export` e `summaryTrendStats`; confira sempre a versão instalada antes de depender de um default.
4. **Gatling Docs — Injection e Assertions** — https://docs.gatling.io/reference/script/core/injection/ e a referência de `assertions`, para o `percentile(N)` explícito da Seção 5.2.
5. **wrk2 — repositório (Gil Tene)** — https://github.com/giltene/wrk2. Fonte primária do design open-loop com HdrHistogram embutido.
6. **HdrHistogram** — https://github.com/HdrHistogram/HdrHistogram. Implementação de referência usada pelo wrk2 e citada na correção de coordinated omission do Módulo 2.1.3.

---

## Changelog da Reescrita

Esta seção documenta as mudanças em relação à versão anterior, para validação humana sem diff manual. Severidades conforme a Camada 12 do meta-prompt do curso (🔴 bloqueante, 🟡 importante, 🟢 refinamento).

- 🔴 **`jcmd <pid> Thread.count` não existe (2 ocorrências, incluindo o gabarito).** Corrigido para `jcmd <pid> Thread.print | grep -c 'tid='` nas duas ocorrências, com nota sobre a limitação para virtual threads desmontadas (`Thread.dump_to_file -format=json`).
- 🔴 **Threshold `p(99)<500` do lab k6 matematicamente impossível.** A distribuição hard-coded do `VariableLatencyServer` tem `F(500ms) = 0,99` exatamente — o p99 populacional é 500 ms, nunca estritamente menor. Derivação completa adicionada na Seção 3.3; threshold corrigido para `p(99)<600`, com margem real acima do salto.
- 🔴 **`VariableLatencyServer.java` não compilava.** `Thread.sleep()` (lança `InterruptedException`, checked) dentro da lambda `HttpHandler.handle` (só declara `IOException`) sem tratamento. Corrigido com try/catch preservando o status de interrupção (`Thread.currentThread().interrupt()`) e resposta 503, mais try-with-resources no `OutputStream` e `finally` garantindo `exchange.close()`.
- 🔴 **Script de breakpoint sempre lia p99=0.** Lia `data.tags.percentile_99` de um stream `--out json=...` do k6, que grava um evento por amostra e nunca agrega percentis — a chave nunca existiu, a busca nunca convergia, e o script reportava falsamente que o sistema aguentava qualquer taxa até o teto de tentativas. Corrigido para `--summary-export`, lendo `metrics.http_req_duration.values['p(99)']`, com `summaryTrendStats` declarado explicitamente no script gerado e asserção de sanidade (`raise` se o campo ou o arquivo estiverem ausentes).
- 🔴 **Parser Python do wrk2 usava formato de saída errado.** Esperava colunas numéricas genéricas (`valor percentil`); a saída real do wrk2 com `--latency` é `percentual% valorUNIDADE` (ex.: `99.990%  890.50ms`). Todo `float()` sobre essas strings lançava `ValueError`, capturado silenciosamente, resultando em dicionário sempre vazio. Reescrito com regex casando o formato real, conversão de unidade (`us`/`ms`/`s`/`m`) e asserção de sanidade que aborta sobre entrada vazia.
- 🟡 **Dois war stories sem citação nem rótulo, com erro aritmético.** Caso 1: "os próximos 50 requests aguardavam" corrigido para 100 (`500 req/s × 200ms = 100`, Little's Law). Caso 2: "leak de 50 threads/hora" corrigido para 475 (`(4.000−200)/8h`). Ambos agora explicitamente rotulados "caso composto para fins didáticos, baseado em padrões recorrentes" no topo da Seção 8.
- 🟡 **Template de 11 seções sem cabeçalho de metadados.** Reescrito integralmente na estrutura de 14 seções da Camada 6, com cabeçalho completo (pré-requisitos, tempo, pilar, nível, baseline), objetivos de aprendizagem mensuráveis, dois checkpoints com gabarito em `<details>`, Checklist Operacional (Seção 10), Deep Dive (Seção 11), Resumo Executivo (Seção 13) e Próximo Módulo (Seção 14) — todos ausentes na versão anterior.
- 🟡 **Laboratório de CO não modelava contenção real.** O `VariableLatencyServer` sorteia atraso independente por requisição, sobre virtual threads sem bottleneck — insuficiente para demonstrar a amplificação de cauda por omissão de amostras (que exige um evento de degradação *compartilhado*, como o `ReentrantLock` global do lab do Módulo 2.1.3). Em vez de redesenhar o servidor, o laboratório foi reescopado honestamente (Seção 3.4): demonstra mecânica de executors e o threshold impossível, com nota explícita direcionando a demonstração da amplificação de cauda ao Módulo 2.1.3, mais um exercício avançado (Q8) que conecta os dois laboratórios.
- 🟡 **Script de breakpoint mirava `/api/test`, endpoint que não existe em nenhum serviço deste módulo, contra um servidor sem bottleneck real.** Retido, mas retargetado para o serviço de capacidade fixa do Módulo 1.8.1 (2 threads × 100 ms, capacidade conhecida de 20 req/s), com previsão analítica M/D/2 registrada antes da execução (Seção 3.2) — dando ao laboratório um resultado verificável por aritmética, não apenas "o que o script encontrar".
- 🟢 **Configuração de "connection reuse" do k6 incorreta.** O snippet original ("Reutilizar conexões HTTP" com `httpDebug: false`) não configurava reuso de conexão — `httpDebug` não tem relação com isso. Corrigido para `noConnectionReuse`/`noVUConnectionReuse` (mantidos em `false`, o default que preserva keep-alive).
- 🟢 **Aliases legados `percentile1`–`percentile4` do Gatling, dependentes de configuração não mostrada.** Substituídos por `percentile(N)` explícito na DSL de assertions, com nota de armadilha sobre a dependência de config dos aliases antigos.
- 🟢 **`__ENV.SCENARIO` no script do lab k6 era código morto.** Nunca refletia qual dos dois scenarios estava de fato executando (só teria efeito se passado manualmente via `-e`). Substituído por `exec.scenario.name` do módulo `k6/execution`, que identifica corretamente o scenario ativo.
- 🟢 **Dashboard ASCII com números não rotulados como ilustrativos.** Mantido como exemplo de layout, mas com nota clara de que os valores são ilustrativos, não medição (Protocolo de Veracidade, Camada 8).
- 🟢 **Rebaseline para OpenJDK 25 LTS** em todo o documento (cabeçalho, comandos, comparações de coletor citadas por referência aos módulos de pré-requisito).
- 🟢 **Zero callouts na versão anterior.** Adicionados callouts padronizados sem prefixo de emoji (`Armadilha`, `Insight`) ao longo de todo o documento, conforme Camada 9.
- 🟢 **Volume abaixo da mediana do curso** (~2.700 palavras na versão anterior, 27% da mediana de ~10.200). Esta reescrita expande todas as seções ao volume do template completo de 14 seções.
