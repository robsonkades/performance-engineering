# Módulo 2.1.3 — Coordinated Omission: Por Que Seu Load Test Esconde Amostras, Não Valores

> **Pré-requisitos:** módulos 1.1.2 (Estatística para Performance), 1.1.3 (Latência, Throughput e Little's Law), 2.1.2 (Teoria de Filas Aplicada)
> **Tempo estimado:** 5 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

**Objetivos de aprendizagem.** Ao final deste módulo você será capaz de:

1. Diagnosticar coordinated omission em um relatório de load test usando dois critérios conclusivos — a razão MAX/p99 anormalmente alta e a comparação entre requisições emitidas e planejadas (`taxa × duração`) — em vez de "sensação" de que um percentil está baixo demais.
2. Derivar o teto estrutural de throughput de um gerador closed-loop a partir da Lei de Little (`N = λ × R`, Módulo 1.1.3) e explicar por que esse teto cai automaticamente, sem aviso, quando o tempo de resposta cresce.
3. Explicar sem ambiguidade por que o MAX de um histograma de latência é praticamente idêntico com e sem coordinated omission — e por que é exatamente por isso que o MAX sozinho nunca denuncia o problema.
4. Configurar um gerador open-loop (wrk2 `-R`, k6 `constant-arrival-rate`, Gatling com `.disablePauses()`) e decidir corretamente quando aplicar `recordValueWithExpectedInterval` a dados já coletados — e quando isso é um bug, não uma correção.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os números abaixo são o "dado" da história (o que a equipe observou), não uma medição real coletada por este material. O mecanismo completo, com previsão calculada antes da execução, é reproduzido no Laboratório da Seção 7.

Um gateway de pagamentos processa, em produção, cerca de 1.000 requisições por segundo. Uma vez por mês, a equipe roda um script de smoke-test de latência antes do deploy: um laço simples, uma única conexão HTTP, enviar → esperar resposta → registrar o tempo → enviar de novo, por 60 segundos. O relatório do mês em questão: p50 = 2 ms, p99 = 6 ms, SLO de 50 ms "confirmado com folga". O script também imprimia o total de amostras — 41.200 — mas ninguém olhava essa linha, porque não parecia uma métrica de latência.

Três semanas depois, um incidente em produção: p99 real medido pelo APM passou de 300 ms por vários minutos, coincidindo com atividade de GC. Ninguém tinha visto isso no smoke-test.

**Tabela 2.1.3-1 — O que o smoke-test deveria ter mostrado a quem olhasse a contagem**

| Métrica | Valor esperado (1.000 req/s × 60 s) | Valor no relatório | Diferença |
|---|---|---|---|
| Amostras planejadas | 60.000 | — | — |
| Amostras registradas | 60.000 | 41.200 | **18.800 faltando (31%)** |
| p99 relatado | (desconhecido sem os dados reais) | 6 ms | — |

O script não tinha bug de rede nem de I/O. Ele fazia exatamente o que foi escrito para fazer: uma única conexão, sem concorrência, em laço fechado. Quando o servidor demorava — por causa de uma pausa de GC, por exemplo — o laço simplesmente esperava mais antes de enviar a próxima requisição. As 18.800 requisições que **deveriam** ter sido enviadas nesse intervalo, a uma taxa constante de 1.000/s, nunca foram sequer tentadas. Elas não aparecem no histograma com um valor baixo — elas não aparecem, ponto.

Esse é o **Coordinated Omission Problem**, nomeado e popularizado por Gil Tene a partir de 2015. O nome é preciso: o gerador de carga **coordena** seu ritmo de envio com a velocidade de resposta do sistema, em vez de manter uma taxa de chegada independente — exatamente o oposto do que acontece em produção, onde usuários, jobs agendados e outros serviços não esperam a sua permissão para chegar.

### Por que isso importa em produção

- **SLOs assinados sobre dados incompletos.** Um p99 calculado sobre 41.200 amostras quando deveriam existir 60.000 não é "um p99 um pouco impreciso" — é um p99 calculado sobre uma amostra enviesada, porque a omissão não é aleatória: ela se concentra precisamente nos períodos em que o sistema está degradado, que são os períodos que mais interessam a um SLO de cauda.
- **Capacity planning otimista por construção.** Um teste de throughput em closed-loop com pool de conexões pequeno mede o teto desse pool, não a capacidade do sistema — e o Módulo 2.1.1 (USL) já mostrou como isso mascara regressão de escalabilidade.
- **Falso senso de segurança em sistemas financeiros/críticos.** Um p99 subestimado em um sistema de pagamentos, saúde ou negociação não é um erro cosmético: é a diferença entre "estamos dentro do SLO" e "estamos violando contrato" sem que ninguém saiba.

### Sintomas comuns

- Relatório de load test com p99 muito melhor do que o observado em produção sob carga equivalente.
- Ferramenta de load test não reporta (ou ninguém verifica) o total de requisições enviadas versus o planejado.
- Razão entre o valor máximo (MAX) e o p99 do mesmo histograma maior que uma ou duas ordens de grandeza.
- Aumentar o número de threads/conexões do teste "resolve" o problema sem que ninguém saiba explicar por quê — na prática, sem saber que N estava baixo demais para expor a degradação (Seção 3.3).

---

## 2. Fundamentos Conceituais

### Dois modelos de geração de carga

**Closed-loop (laço fechado):** o gerador mantém um número fixo `N` de "trabalhadores" (threads, conexões, virtual users). Cada trabalhador segue o protocolo: enviar requisição → bloquear esperando a resposta → (opcionalmente, dormir um pouco) → enviar a próxima. Em qualquer instante, cada trabalhador tem **no máximo uma** requisição em voo. A próxima emissão está *acoplada* à conclusão da anterior — daí "closed loop": o laço se fecha sobre a própria resposta do sistema sob teste.

**Open-loop (laço aberto):** um agendador independente dispara requisições nos instantes planejados (`t=0, 1/λ, 2/λ, ...`), sem esperar a resposta da requisição anterior. O número de requisições em voo pode crescer livremente — é uma variável observada, não uma constante imposta pelo gerador.

**Coordinated omission** é o nome do problema que aparece especificamente no primeiro modelo: como o próximo envio depende da resposta anterior, um sistema lento faz o próprio gerador desacelerar, silenciosamente, sem erro nem log. O gerador "coordena" com o sistema sob teste em vez de simular chegadas independentes.

> **Armadilha central deste módulo — leia duas vezes.** A frase mais repetida (e mais errada) sobre CO é que ela faz o load test "medir latência menor do que a real" para a resposta lenta em si. **Isso é falso.** Se uma resposta demora 500 ms, qualquer gerador — closed-loop ou open-loop — que enviar aquela requisição e esperar a resposta vai registrar exatamente 500 ms. O valor não é adulterado. O que a coordenação faz é **reduzir o número de requisições que chegam a ser enviadas** durante o período de degradação — porque o laço fechado não tem uma segunda requisição pronta para emitir enquanto espera a primeira. O problema é de **contagem de amostras**, não de **valor de amostra**. Essa distinção é o item 31 da Lista de Caça ao Folclore do curso, e todo o resto deste módulo deriva dela.

### Terminologia que este módulo usa com precisão

| Termo | Definição precisa | Confusão comum |
|---|---|---|
| **Requisição omitida** | Uma requisição que, a uma taxa de chegada `λ` constante, deveria ter sido **emitida** e não foi — porque o gerador estava ocupado esperando a resposta anterior | Confundida com "requisição que recebeu um valor de latência baixo por engano" — não existe tal coisa |
| **Correção de CO** | Reconstrução **pós-hoc, sintética** de amostras que aproximam o que as requisições omitidas teriam registrado, aplicada sobre dados já coletados em closed-loop | Confundida com uma correção "ao vivo" que deveria ser aplicada a qualquer medição, inclusive as já corretas |
| **MAX** | O maior valor único registrado no histograma | Descartado como "outlier"; na verdade é o dado que **menos** sofre com CO (Seção 3.4) |
| **Razão MAX/p99** | O sinal diagnóstico central deste módulo | Frequentemente ignorado em favor de olhar só o p99 isoladamente |

### Observação vs. medição, aplicada aqui

Medir latência não é apenas cronometrar uma resposta — é cronometrar a resposta **de uma requisição que existe**. Coordinated omission não corrompe o cronômetro; ela reduz a população de requisições que chegam a ser cronometradas, e reduz de forma não uniforme, concentrando a perda exatamente nos períodos que um SLO de cauda quer capturar. É o mesmo tipo de viés de amostragem tratado estatisticamente no Módulo 1.1.2 — aqui aplicado a um mecanismo específico e mecânico, não a um erro de instrumentação genérico.

---

## 3. Base Teórica

### 3.1 O acoplamento formal do closed-loop

Seja `L(t)` a latência de uma requisição enviada no instante `t`. Em um gerador closed-loop de um único trabalhador (`N=1`), sem tempo de espera adicional entre requisições:

```
t_próxima_requisição = t_atual + L(t_atual)
```

O intervalo real entre emissões **é** a latência da requisição anterior, não `1/λ`. Quando uma requisição é lenta, ela aumenta o intervalo até a próxima automaticamente — o gerador não decide isso, a estrutura do laço o obriga.

### 3.2 O que exatamente é omitido — amostras, não valores

Considere um evento lento de 500 ms atingindo o sistema (por exemplo, uma pausa STW de GC — Seção 4). Compare o que cada modelo de geração produz:

```
CLOSED-LOOP (N = 1, uma conexão, sem think-time):

  t=0ms     envia req_k ───────────(pausa de 500ms)───────────► responde em t=500ms
            Nenhuma outra requisição foi enviada durante a pausa —
            o laço não tinha uma segunda requisição pronta para emitir,
            porque a primeira ainda não havia retornado.

  Amostra registrada:  req_k = 500 ms   ← CORRETA. É exatamente o que ocorreu.
  Amostras que faltam: nenhuma "vítima" foi criada, porque nenhuma outra
                        requisição chegou a ser tentada nesse intervalo.


OPEN-LOOP (chegadas a λ = 100 req/s, independentes da resposta):

  t=0ms     chega req_k     → entra em serviço, pausa de 500ms
  t=10ms    chega req_k+1   → fila (vai esperar ~490ms)
  t=20ms    chega req_k+2   → fila (vai esperar ~480ms)
  ...
  t=490ms   chega req_k+49  → fila (vai esperar ~10ms)
  t=500ms   req_k responde (500ms) — fila começa a drenar

  Amostras registradas: req_k=500ms, req_k+1≈490ms, req_k+2≈480ms, ...,
                         req_k+49≈10ms   ← 50 amostras, TODAS corretas.
```

O MAX é **500 ms nos dois casos** — é a mesma pausa, medida pela mesma requisição que a disparou, em qualquer um dos dois modelos. A diferença inteira está na **densidade de amostras na cauda**: o closed-loop produziu 1 amostra a partir desse evento; o open-loop produziu 50. Ao calcular um percentil sobre um total de, digamos, 1.000 requisições no período, essas 50 amostras elevadas pesam no p95–p99 do open-loop; a 1 amostra do closed-loop, isolada, pode não pesar nem no p99.9.

> **Insight:** repare que nenhuma das amostras acima tem um valor "errado". `req_k+30`, no open-loop, realmente esperou ~200ms na fila antes de ser atendida — é o que um usuário real, chegando naquele instante, teria experimentado. O closed-loop não gerou essa amostra porque, do ponto de vista dele, esse usuário "não existe" — o laço estava ocupado com `req_k` e não tinha capacidade estrutural para representar uma segunda chegada simultânea.

### 3.3 Derivação formal via Little's Law: o teto estrutural do closed-loop

Esta é a correção normativa exigida pelo item 31 da Lista de Caça ao Folclore do curso, e o motivo de 1.1.3 ser pré-requisito declarado deste módulo.

Um gerador closed-loop com concorrência fixa `N` (número de threads/conexões, cada uma com no máximo uma requisição em voo) mantém, por construção, o número de requisições em voo `L(t) ≈ N` durante praticamente toda a execução — cada trabalhador só fica momentaneamente sem requisição em voo entre receber a resposta e enviar a próxima.

Aplicando a Lei de Little (Módulo 1.1.3: `N = λ × R`, onde `R` é o tempo de residência observado pelo próprio gerador) a este subsistema fechado:

```
N = λ_efetivo × R
⟹ λ_efetivo = N / R
```

Essa identidade vale **em qualquer instante**, inclusive durante um evento lento. Se `R` salta de `R_base` para `R_lento` (`R_lento >> R_base`):

```
λ_efetivo(lento) = N / R_lento  <<  N / R_base = λ_efetivo(base)
```

A taxa efetivamente alcançada **desaba automaticamente e na mesma proporção** em que `R` cresce. Isto não é uma falha de configuração corrigível com um "modo mais agressivo" do gerador — é uma consequência aritmética de manter `L(t) = N` fixo. O gerador é **estruturalmente incapaz** de sustentar uma taxa acima de `N/R` para o `R` vigente naquele instante.

**Corolário — o teto estrutural (item 31 do meta-prompt do curso, `W ≤ N/μ` na notação de filas; aqui, na notação de 1.1.3, `λ_max = N/R`):** para qualquer tempo de resposta `R`, um gerador closed-loop com concorrência `N` nunca sustenta taxa acima de `N/R`. Para testar a uma taxa-alvo `λ_alvo` com tolerância a um `R` de pior caso, é necessário:

```
N ≥ λ_alvo × R_pior_caso_tolerado
```

Se essa desigualdade não for satisfeita, o gerador vai silenciosamente entregar menos do que `λ_alvo` assim que `R` crescer — sem erro, sem timeout, sem log. É exatamente o que aconteceu no caso da Seção 1: `N=1`, e qualquer `R` acima de `1/1.000 = 1ms` já bastava para o gerador cair abaixo dos 1.000 req/s planejados.

> **Checkpoint — calcule antes de continuar**
>
> Um teste planejava 1.000 req/s por 60s (60.000 amostras esperadas) e o histograma do teste fechado registrou 41.200 amostras. O que isso indica, e qual é a próxima checagem a fazer?
>
> <details>
> <summary>Resposta</summary>
>
> 18.800 requisições (31,3%) foram omitidas por coordenação — o gerador não conseguiu sustentar 1.000 req/s durante os períodos em que `R` excedeu `N/1.000` (com `N` igual à concorrência configurada no teste). Isso por si só já é evidência de coordinated omission, **antes mesmo de olhar qualquer percentil**. A próxima checagem: (a) calcular a correlação entre inter-arrival time e latência (Seção 5.1) — se alta, confirma o padrão; (b) repetir o teste com um gerador open-loop (wrk2 `-R 1000` ou k6 `constant-arrival-rate`) e comparar a razão MAX/p99 entre os dois; (c) nunca aceitar o p99 do teste fechado como válido até essa comparação ser feita.
> </details>

### 3.4 Por que o MAX é (quase) invariante — prova por construção

O argumento da Seção 3.2 generaliza: seja `r` a requisição de maior duração `D` observada em uma janela. Se `r` foi enviada e sua resposta foi aguardada — em qualquer modelo de geração —, o valor registrado para `r` é `D`, porque a duração de uma requisição em voo é uma propriedade do **sistema** (servidor + rede), não do agendamento do gerador. A coordenação afeta exclusivamente **quando a próxima** requisição é enviada; ela nunca reescreve o cronômetro da requisição que já está em voo.

Logo: `MAX_closed ≈ MAX_open ≈ D`, para um evento isolado. A única diferença possível é que, em open-loop, outras requisições podem empilhar-se atrás de `r` e, ao serem atendidas em sequência, uma delas pode ultrapassar `D` por uma margem pequena (o tempo de serviço das requisições à sua frente na fila) — nunca por uma ordem de grandeza. É por isso que o Laboratório da Seção 7 espera MAX na **mesma ordem de grandeza** nos dois modos, não bit-a-bit idêntico.

**Consequência prática:** o MAX nunca vai "denunciar" coordinated omission sozinho, porque o MAX está estruturalmente protegido do efeito. O que denuncia é a **razão MAX/p99**: se o p99 está artificialmente baixo (porque as amostras que o alimentariam foram omitidas) enquanto o MAX continua correto, a razão entre os dois dispara. Uma razão saudável raramente passa de uma ordem de grandeza; razões de 20×, 50×, 100× são o sinal.

### 3.5 A correção de HdrHistogram: reconstrução pós-hoc, não medição ao vivo

Quando você só tem dados coletados em closed-loop (por exemplo, logs históricos de um teste antigo), o HdrHistogram oferece uma forma de aproximar o que teria sido registrado se cada evento lento tivesse gerado as amostras "vítimas" que ele omitiu:

```java
// Implementação real do algoritmo (simplificada a partir do HdrHistogram):
void recordValueWithExpectedInterval(long value, long expectedInterval) {
    recordValue(value);
    long missingValue = value - expectedInterval;
    while (missingValue >= expectedInterval) {
        recordValue(missingValue);
        missingValue -= expectedInterval;
    }
}
```

**Exemplo (parâmetros do Laboratório da Seção 7):** intervalo esperado = 10 ms (taxa-alvo de 100 req/s), valor medido = 100 ms (evento lento). O algoritmo registra o próprio 100 ms e insere 9 valores sintéticos: 90, 80, 70, ..., 10 ms — aproximando as 9 requisições que, a 100 req/s, deveriam ter chegado durante aquela janela de 100 ms e nunca foram emitidas.

> **Nota de invariância do MAX sob a correção.** Todo valor sintético inserido é estritamente menor que `value` (o laço decrementa a partir de `value - expectedInterval`). Logo, aplicar a correção **nunca aumenta** o MAX do histograma além do maior valor bruto já coletado — reforçando, por um caminho diferente, o argumento da Seção 3.4: o MAX não é o que a correção existe para consertar.

> **Armadilha:** esta correção assume que as requisições omitidas estariam espaçadas uniformemente por `expectedInterval` — uma aproximação, não uma reconstrução exata da fila real (a Seção 11 aprofunda o limite dessa suposição). E ela só faz sentido **sobre dados já coletados em closed-loop**. Aplicá-la sobre uma amostra que já veio de um gerador open-loop verdadeiro é contar a mesma omissão duas vezes — porque não há omissão para corrigir. Essa confusão é precisamente o bug que o lab original desta seção continha antes desta reescrita (ver Changelog ao final do módulo), e é por isso que o código da Seção 7 usa `recordValue` puro no caminho open-loop e reserva `recordValueWithExpectedInterval` para uma etapa pós-hoc explícita, separada.

---

## 4. Funcionamento na JVM

### 4.1 GC STW como o evento lento canônico

O exemplo mais recorrente de "evento lento que afeta múltiplas requisições simultaneamente" em uma JVM é uma pausa Stop-The-World de GC. O mecanismo que a torna um caso à parte (e não apenas "uma resposta lenta qualquer") é o **safepoint** (Módulo 2.2.3): para que o coletor possa mover objetos e atualizar referências com segurança, **todas** as threads da aplicação precisam parar em um ponto seguro simultaneamente — não apenas a thread que estava processando a requisição que "causou" a alocação.

Isso é o que torna o design do laboratório desta seção (Seção 7) diferente do lab original que ele substitui: uma pausa de GC bloqueia um **recurso compartilhado** (a JVM inteira, durante a pausa), não apenas o caminho de execução de uma requisição isolada. Um servidor de exemplo onde cada requisição "lenta" apenas dorme na própria thread, sem afetar as demais, **não reproduz esse mecanismo** — subestima o efeito de CO porque nunca gera fila real atrás do evento. A Seção 7 corrige isso serializando toda requisição atrás de um lock global, análogo ao efeito de um safepoint.

```
Pausa STW real:                       Sleep isolado por request (ERRADO para este lab):
┌─────────────────────────┐           ┌─────────────────────────┐
│ Thread A: PARADA         │           │ Thread A: sleep(200ms)   │
│ Thread B: PARADA         │           │ Thread B: processa normal│
│ Thread C: PARADA         │           │ Thread C: processa normal│
│ (todas no safepoint)     │           │ (nada além de A é afetado)│
└─────────────────────────┘           └─────────────────────────┘
   Fila real se forma atrás              Nenhuma fila se forma —
   do evento — efeito de CO              o efeito de CO é subestimado
   plenamente observável                 ou inexistente
```

### 4.2 JMH e coordinated omission — a explicação correta

O material antigo deste módulo atribuía a imunidade do modo `AverageTime` do JMH a CO ao fato de ser "single-threaded por default" — isso confunde a causa. A razão correta: **JMH mede o custo de cada invocação diretamente**, sem simular um processo de chegada independente do tempo de resposta. Não existe, no harness de medição do JMH, um "gerador" tentando emitir a uma taxa-alvo enquanto o benchmark responde — cada `@Benchmark` é chamado e seu tempo é cronometrado diretamente, e a próxima invocação começa imediatamente depois. Não há requisição para omitir porque não há modelo de chegada a ser violado.

```java
@BenchmarkMode(Mode.AverageTime)   // mede custo médio por invocação — sem CO,
@OutputTimeUnit(TimeUnit.MICROSECONDS) // porque não há "taxa de chegada" simulada
@State(Scope.Benchmark)
public class MyBenchmark {
    @Benchmark
    public Object measureLatency(Blackhole bh) {
        return expensiveOperation();
    }
}
```

Isso **não** significa que resultados de JMH substituem um teste de latência sob carga real: `@Threads(N)` faz N threads chamarem o método em laço apertado, medindo o throughput/latência sob **saturação** — uma pergunta diferente de "qual a latência a uma taxa de produção específica?", que é exatamente o que a Teoria de Filas (Módulo 2.1.2) e este módulo tratam. Comparar JMH lado a lado com wrk2/k6/Gatling na mesma tabela, como o material antigo fazia, confunde microbenchmark in-process com gerador de carga de rede — dois paradigmas diferentes (Seção 5.2 separa as duas tabelas).

### 4.3 Onde CO se esconde além do load testing

O mesmo princípio — amostras ausentes, não valores errados — aparece fora de ferramentas de load test. Um `Timer` do Micrometer envolvendo uma chamada bloqueante ao HikariCP só registra uma amostra quando a chamada **completa**; se o pool está saturado e a aplicação começa a **rejeitar** requisições upstream (circuit breaker aberto, fila do executor cheia) em vez de deixá-las esperar, essas rejeições não geram amostra de latência nenhuma — o painel de latência do serviço melhora exatamente quando ele está pior, porque parou de tentar servir os casos mais difíceis. É o mesmo mecanismo de omissão, fora do contexto de geração de carga.

---

## 5. Ferramentas e Instrumentação

### 5.1 Detectando CO em dados já coletados

**Sinal 1 — correlação entre inter-arrival time e latência:**

```python
import numpy as np

# Timestamps de quando as requisições foram ENVIADAS (não respondidas)
sent_times = [...]  # nanossegundos
latencies  = [...]  # nanossegundos, correspondentes

inter_arrivals = np.diff(sent_times)

# Open-loop correto: inter-arrivals ~ 1/λ, aproximadamente independentes da latência
# Closed-loop com CO: inter_arrivals ≈ latencies[:-1] (correlação ≈ 1)
correlation = np.corrcoef(inter_arrivals, latencies[:-1])[0, 1]
print(f"Correlação inter-arrival vs. latência: {correlation:.3f}")
# > 0.8: forte indício de coordinated omission
# < 0.2: consistente com open-loop
```

**Sinal 2 — razão MAX/p99 (o sinal central deste módulo, Seção 3.4):**

```
Razão saudável (open-loop bem medido): tipicamente < 10×
Razão suspeita de CO: > 20×, frequentemente > 50×

Exemplo:
p50=1ms, p99=3ms, p99.9=5ms, MAX=450ms → razão MAX/p99 = 150×
→ suspeita muito alta de omissão de amostras na cauda
```

**Sinal 3 — a checagem conclusiva: contagem de amostras planejadas vs. emitidas.** É a única checagem, entre as três, que não depende de suposição sobre a forma da distribuição — só de aritmética:

```python
planejadas = taxa_alvo_req_s * duracao_s
emitidas   = total_de_amostras_no_histograma

deficit_pct = 100 * (1 - emitidas / planejadas)
print(f"Planejadas: {planejadas:.0f}  Emitidas: {emitidas}  Déficit: {deficit_pct:.1f}%")
if deficit_pct > 2:
    print("ALERTA: déficit consistente com coordinated omission no próprio gerador.")
```

Extraindo esses três números das ferramentas mais usadas:

| Ferramenta | Onde ler "emitidas" | Onde ler/calcular "planejadas" |
|---|---|---|
| wrk2 | `Requests/sec` × duração, ou contagem total no sumário | `-R <taxa>` × `-d <duração>` |
| k6 | métrica `http_reqs` no resumo final | `rate` × `duration` do executor `constant-arrival-rate` |
| Gatling | "requests generated" no simulation log / relatório HTML | perfil de injeção configurado (`constantUsersPerSec(x).during(y)`) |
| JMeter | contagem de amostras no listener de resultados | `Threads × Loop Count`, ou o `Constant Throughput Timer` configurado |
| Script custom | contador incrementado a cada envio (Seção 7) | `taxa_alvo × duração` |

### 5.2 Ferramentas de rede vs. microbenchmark — paradigmas distintos

A tabela a seguir cobre geradores de carga de rede, onde "open-loop" e "correção de CO" são conceitos operacionais. JMH (Seção 4.2) mede um paradigma diferente — invocação direta, não chegada simulada — e por isso aparece em tabela separada.

**Tabela 5.2-1 — Geradores de carga de rede**

| Ferramenta | Suporta open-loop? | Correção de CO nativa? | Como configurar corretamente |
|---|---|---|---|
| **wrk2** | Sim — é o motivo de existir | Sim (HdrHistogram embutido) | `-R <taxa>` define chegada independente da resposta |
| **k6** | Sim | Não nativo, mas desnecessário se configurado certo | `executor: 'constant-arrival-rate'` |
| **Gatling** | Sim, com ressalva (ver abaixo) | Parcial | `.disablePauses()` na injeção — **não** `pauses(none)`, que não existe na DSL |
| **JMeter** | Não, por padrão | Não | Closed-loop por padrão; aproximar open-loop exige `Constant Throughput Timer`, e ainda assim com ressalvas |
| **Locust** | Aproximado, com concorrência suficiente | Não | `constant_pacing(interval)` — **não** `wait_time = constant(0)`, que apenas remove o think-time sem desacoplar a emissão da resposta |

**Tabela 5.2-2 — Microbenchmark in-process (paradigma diferente)**

| Ferramenta | O que mede | Relação com CO |
|---|---|---|
| **JMH** (`Mode.Throughput`, `Mode.AverageTime`, `Mode.SampleTime`) | Custo de invocação direta, sob saturação (`@Threads(N)`) | Não aplicável — não há processo de chegada simulado a ser omitido (Seção 4.2) |

### 5.3 Correção do folclore de duas ferramentas

**Gatling — `.disablePauses()`, não `pauses(none)`:**

```scala
import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class OpenLoopCheckSimulation extends Simulation {
  val httpProtocol = http.baseUrl("http://localhost:8080")
  val scn = scenario("FastEndpoint").exec(http("fast").get("/fast"))

  setUp(
    scn.inject(constantUsersPerSec(1000).during(60.seconds))
       .disablePauses()   // remove pausas ENTRE passos do cenário desta injeção
  ).protocols(httpProtocol)
}
```

> **Armadilha:** `.disablePauses()` remove as pausas explícitas do cenário — não transforma a injeção em um agendador de chegadas verdadeiramente independente por requisição individual, como o timer de alta precisão do wrk2. Com `constantUsersPerSec`, Gatling injeta usuários virtuais na taxa configurada e cada um executa seu cenário; sem pausas, cada usuário dispara sua única requisição e conclui. Isso se aproxima bem de open-loop quando o cenário tem um passo por usuário (o caso do teste de latência), mas não é a mesma garantia matemática de "-R" no wrk2 para cenários com múltiplos passos sequenciais por usuário.

**Locust — `constant_pacing()`, não `wait_time = constant(0)`:**

```python
from locust import HttpUser, task, constant_pacing

class FastEndpointUser(HttpUser):
    # constant_pacing(1.0 / 100) fixa o INTERVALO entre disparos em ~10ms,
    # subtraindo o tempo de execução da tarefa. Se a tarefa demorar mais
    # que o intervalo, o próximo disparo é imediato (sem espera negativa) —
    # mas o usuário SEGUINTE, independente, continua no seu próprio ritmo.
    wait_time = constant_pacing(1.0 / 100)

    @task
    def hit_fast_endpoint(self):
        self.client.get("/fast")
```

`wait_time = constant(0)` apenas remove o think-time entre o fim de uma resposta e o início do próximo envio — o usuário ainda espera a resposta terminar antes de enviar de novo (laço fechado "no ritmo máximo", útil para medir throughput de pipeline serial, não latência a uma taxa-alvo). `constant_pacing(interval)` tenta manter o **início** de cada tarefa espaçado por `interval`, subtraindo o tempo de execução — com concorrência suficiente de usuários independentes, isso aproxima chegadas independentes no agregado, do mesmo jeito que 10.000 usuários reais fazendo requisições síncronas aparecem como chegadas agregadas independentes para o servidor (Seção 9, Anti-pattern 1).

---

## 6. Metodologia Prática

### 6.1 Protocolo de medição sem coordinated omission

```
Passo 1 — Definir λ como a carga de PRODUÇÃO (não a carga máxima que o
          sistema aguenta). Testar capacidade máxima é um objetivo
          diferente (Seção 6.2) e usa protocolo diferente.

Passo 2 — Escolher um gerador open-loop (Tabela 5.2-1) e configurar N
          (conexões/VUs pré-alocados) com folga sobre o mínimo exigido
          pela Seção 3.3: N ≥ λ × R_pior_caso_tolerado.

Passo 3 — Medir latência desde o instante PLANEJADO de chegada, não desde
          o instante em que a requisição efetivamente saiu (que já
          incorporaria atraso do próprio cliente):

          long plannedArrivalNs = scheduledTime;
          long latencyNs = System.nanoTime() - plannedArrivalNs;

Passo 4 — Registrar com recordValue() puro. Só usar
          recordValueWithExpectedInterval() se os dados vierem de um
          closed-loop legado que você não pode re-executar (Seção 3.5).

Passo 5 — Reportar sempre com a checagem de sanidade da Seção 5.1
          (planejadas vs. emitidas) ao lado dos percentis — nunca os
          percentis isolados.
```

### 6.2 Quando closed-loop é aceitável

| Cenário | Closed-loop aceitável? | Por quê |
|---|---|---|
| Medir throughput máximo de um pipeline serial (ex.: job batch, 1 registro por vez) | Sim | Não há reivindicação de latência a uma taxa de produção — a pergunta é "qual o teto?", e o teto é exatamente `N/R` (Seção 3.3) |
| Medir latência de um sistema a uma taxa-alvo de produção | Não | É exatamente o cenário que CO distorce |
| Testar corretude/funcionalidade (não performance) | Sim, é irrelevante | Latência não está em questão |
| Estimar capacidade para dimensionar `N` de um pool (Módulo 1.1.3) | Com ressalva | Útil para achar o teto de throughput; **não** para reportar percentis de latência sob esse teto |

Em qualquer um desses casos onde closed-loop é aceitável, continue usando HdrHistogram para os percentis do que foi de fato medido — apenas não aplique nem reivindique correção de CO, porque não há omissão a corrigir quando o objetivo nunca foi simular chegadas independentes.

> **Checkpoint — calcule antes de continuar**
>
> Um pipeline de processamento batch lê um registro por vez de uma fila, processa, e só então lê o próximo — não há conceito de "usuários simultâneos". A equipe mede a latência por registro em closed-loop de thread única e reporta p99 = 40 ms. Isso sofre de coordinated omission?
>
> <details>
> <summary>Resposta</summary>
>
> Não. Coordinated omission é um problema de **representatividade de uma taxa de chegada que você está tentando simular**. Se o sistema real não tem chegadas independentes — cada unidade de trabalho só existe depois que a anterior termina, por design —, então o closed-loop de thread única **é** o modelo correto: `N=1` reflete a concorrência real do sistema, não uma limitação do gerador. A correção de CO faria sentido apenas se esse pipeline processasse itens que, na realidade, também pudessem chegar de forma independente e concorrente (por exemplo, se múltiplos produtores pudessem enfileirar itens tão rápido que a fila crescesse) — nesse caso a pergunta relevante mudaria para "a fila cresce sem limite?", que é uma questão de estabilidade (Módulo 2.1.2), não de CO.
> </details>

### 6.3 Quantificando o erro de CO contra dados históricos de produção

```python
# Se você tem p99 de produção (Datadog/Prometheus) e p99 de um load test
# closed-loop antigo para o mesmo endpoint e taxa aproximada:
ratio = p99_producao / p99_loadtest

if ratio > 5:
    print(f"ALERTA: p99 de produção é {ratio:.0f}x maior que o do load test.")
    print("Causa provável: coordinated omission no load test histórico.")
elif ratio > 2:
    print("Discrepância significativa — investigar CO e diferenças de ambiente.")
else:
    print("Resultados coerentes — load test provavelmente representativo.")
```

### 6.4 Refazendo benchmarks históricos com correção pós-hoc

Útil apenas quando você tem logs de um teste **genuinamente closed-loop** (timestamps de envio e de conclusão) e não pode re-executá-lo com um gerador open-loop:

```python
import numpy as np

# events: [(t_enviado_ns, t_concluido_ns), ...] — de um log de closed-loop legado
events = [(t_sent, t_completed), ...]

lambda_alvo = 1000  # req/s — a taxa que o teste TENTAVA alcançar
expected_interval_ns = int(1e9 / lambda_alvo)

latencias = [t_completed - t_sent for t_sent, t_completed in events]

def apply_co_correction(latencias, expected_interval_ns):
    corrected = []
    for lat in latencias:
        corrected.append(lat)
        missing = lat - expected_interval_ns
        while missing >= expected_interval_ns:
            corrected.append(missing)
            missing -= expected_interval_ns
    return sorted(corrected)

corrected = apply_co_correction(latencias, expected_interval_ns)

def percentile(data, p):
    idx = int(len(data) * p / 100)
    return data[min(idx, len(data) - 1)]

print(f"Bruto (closed-loop):        p99={percentile(sorted(latencias), 99)/1e6:.1f}ms")
print(f"Corrigido (pós-hoc, ~open): p99={percentile(corrected, 99)/1e6:.1f}ms")
# Trate o resultado corrigido como APROXIMAÇÃO (Seção 3.5) — não como
# equivalente a ter rodado o teste em open-loop de verdade.
```

---

## 7. Hands-on / Laboratório

### 7.1 Objetivo

Reproduzir coordinated omission com um evento lento que bloqueia um **recurso compartilhado** (não apenas a própria requisição), medir corretamente com `recordValue` puro em ambos os modos, aplicar a correção pós-hoc apenas onde ela pertence, e verificar a checagem de sanidade planejadas/emitidas/completadas antes de olhar qualquer percentil.

### 7.2 Ambiente

```
JDK:          OpenJDK 25 LTS (Temurin 25 ou equivalente)
Dependências: HdrHistogram (verifique a tag mais recente em
              github.com/HdrHistogram/HdrHistogram — API usada aqui é
              estável desde a série 2.x)
CPU:          mínimo 2 núcleos
RAM:          mínimo 512 MB
Tempo:        ~10 min de execução (duas rodadas de 60s) + 30–40 min de análise
```

### 7.3 Previsão analítica — registrada ANTES do código (gate da Camada 11)

**Parâmetros do experimento:**

```
Taxa-alvo (λ):           100 req/s
Duração:                 60 s  →  planejadas = 6.000 requisições
Serviço rápido:          2 ms  (99,8% das requisições)
Evento lento:            a cada 500ª requisição processada pelo servidor,
                          o servidor SEGURA UM LOCK GLOBAL por 100 ms —
                          toda requisição, rápida ou lenta, precisa
                          adquirir esse mesmo lock antes de ser atendida
                          (simula uma pausa STW: bloqueia capacidade
                          COMPARTILHADA, não só a própria requisição)
Concorrência closed-loop: N = 1 (uma conexão, ritmo-alvo de 10ms com
                          think-time clássico: dormir max(0, intervalo -
                          latência) entre requisições)
```

**Tempo médio de serviço:**
```
E[S] = 0,998 × 2ms + 0,002 × 100ms = 1,996ms + 0,2ms ≈ 2,20 ms
Capacidade do servidor ≈ 1 / E[S] ≈ 455 req/s
ρ = 100 / 455 ≈ 0,22  → sistema estável, sem saturação (Módulo 2.1.2)
```

**Previsão para o closed-loop (N=1):** pela Seção 3.3, o ciclo médio por requisição é `0,998 × 10ms (intervalo-alvo, já que 2ms < 10ms) + 0,002 × 100ms (sem espera adicional, já que 100ms > 10ms) ≈ 10,18ms` → taxa alcançada ≈ **98 req/s**, ligeiramente abaixo do alvo. Em 60s: **≈ 5.880 emitidas/completadas de 6.000 planejadas (~98%)**. Dentro dessas amostras, a fração lenta é a mesma probabilidade de disparo (0,2%) — não há como o laço de `N=1` gerar as requisições "vítimas" que ficariam na fila atrás do lock, porque ele nunca tem uma segunda requisição para emitir enquanto espera a primeira. **p99 esperado: dentro do cluster rápido (~2 ms)**, porque 0,2% é bem menor que o corte de 1% do p99. **MAX esperado: ~100 ms** (o valor bruto do evento, capturado corretamente sempre que o laço estiver com uma requisição em voo durante o disparo). **Razão MAX/p99 esperada: ordem de 50×.**

**Previsão para o open-loop:** chegadas independentes a 100 req/s continuam durante o lock — pela Seção 3.1, `λ × T = 100 × 0,1 = 10` requisições "vítimas" se enfileiram atrás de cada evento, além da que disparou o evento. Fração elevada por ciclo de 500 requisições: `(1 + 10) / 500 = 2,2%` — **acima do corte de 1% do p99**, portanto o p99 cai dentro do cluster elevado. **Emitidas/completadas esperadas: ≈ 6.000 (100% do planejado)**, porque a emissão não depende da velocidade do servidor. **p99 esperado: mesma ordem de grandeza do evento lento** (dezenas de ms, tipicamente bem acima do p99 do closed-loop). **MAX esperado: ~100–130 ms** (o evento em si, mais um pequeno empilhamento de fila real para a última vítima — Seção 3.4). **Razão MAX/p99 esperada: ordem de poucas unidades — não de dezenas.**

**O que a comparação deve demonstrar:** a razão MAX/p99 do closed-loop deve ser uma ordem de grandeza (ou mais) maior que a do open-loop, mesmo com o MAX dos dois na mesma ordem de grandeza — exatamente o sinal diagnóstico da Seção 3.4, e não um p99 "menor" por engano de valor.

> **Medido:** os números acima são a previsão do modelo, rotulada como tal — não uma medição pré-colhida (Protocolo de Veracidade, Camada 8 do meta-prompt do curso). Rode o laboratório e compare a ordem de grandeza; pequenas variações (ruído de agendamento do SO, JIT warmup) são esperadas.

### 7.4 Servidor com recurso compartilhado

```java
package lab.co;

import com.sun.net.httpserver.HttpServer;

import java.net.InetSocketAddress;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.locks.ReentrantLock;

public class SlowServer {

    static final AtomicLong requestCount = new AtomicLong();
    static final ReentrantLock SHARED_RESOURCE = new ReentrantLock();

    static final int  TRIGGER_EVERY = 500; // 1 evento lento a cada 500 requests
    static final long SLOW_HOLD_MS  = 100; // duração do evento (análogo a pausa STW)
    static final long FAST_HOLD_MS  = 2;   // serviço normal

    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/fast", exchange -> {
            long req = requestCount.incrementAndGet();

            // Recurso COMPARTILHADO: toda requisição — rápida ou lenta —
            // serializa aqui. Diferente de um sleep isolado por request,
            // uma requisição lenta bloqueia TODAS as outras que chegarem
            // durante o hold, como uma pausa STW bloqueia a aplicação
            // inteira, não só a alocação que a disparou (Seção 4.1).
            SHARED_RESOURCE.lock();
            try {
                Thread.sleep(req % TRIGGER_EVERY == 0 ? SLOW_HOLD_MS : FAST_HOLD_MS);
            } finally {
                SHARED_RESOURCE.unlock();
            }

            byte[] resp = "ok".getBytes();
            exchange.sendResponseHeaders(200, resp.length);
            exchange.getResponseBody().write(resp);
            exchange.getResponseBody().close();
        });
        // Pool generoso de propósito: a serialização real vem do
        // SHARED_RESOURCE, não da falta de threads do executor — isso é
        // o que corrige o defeito do lab original (Changelog ao final).
        server.setExecutor(Executors.newFixedThreadPool(64));
        server.start();
        System.out.println("Servidor em http://localhost:8080/fast (Ctrl+C para encerrar)");
    }
}
```

### 7.5 Cliente: closed-loop (N=1) vs. open-loop, com checagem de sanidade

```java
package lab.co;

import org.HdrHistogram.Histogram;

import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;

public class LatencyBenchmark {

    static final String URI_TARGET  = "http://localhost:8080/fast";
    static final int    TARGET_RPS  = 100;
    static final int    DURATION_S  = 60;
    static final long   INTERVAL_NS = (long) (1e9 / TARGET_RPS); // 10 ms

    public static void main(String[] args) throws Exception {
        String mode = args.length > 0 ? args[0] : "closed";
        switch (mode) {
            case "closed" -> runClosedLoop();
            case "open"   -> runOpenLoop();
            default       -> throw new IllegalArgumentException("uso: closed | open");
        }
    }

    // ---- CLOSED-LOOP: N=1, ritmo-alvo com think-time clássico ----
    static void runClosedLoop() throws Exception {
        System.out.println("=== CLOSED-LOOP (N=1) ===");
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest req = HttpRequest.newBuilder(URI.create(URI_TARGET)).build();

        Histogram raw = new Histogram(TimeUnit.SECONDS.toNanos(10), 3);
        List<Long> rawLatenciesNs = new ArrayList<>();

        long plannedTotal = (long) TARGET_RPS * DURATION_S;
        long deadline = System.nanoTime() + DURATION_S * 1_000_000_000L;
        long emitted = 0;

        while (System.nanoTime() < deadline) {
            long t0 = System.nanoTime();
            client.send(req, HttpResponse.BodyHandlers.discarding());
            long latencyNs = System.nanoTime() - t0;
            emitted++;

            raw.recordValue(latencyNs);   // recordValue PURO — a amostra já é
                                           // real; nunca recordValueWithExpectedInterval
                                           // no caminho de medição ao vivo.
            rawLatenciesNs.add(latencyNs);

            long sleepNs = INTERVAL_NS - (System.nanoTime() - t0);
            if (sleepNs > 0) {
                TimeUnit.NANOSECONDS.sleep(sleepNs);
            }
            // Se sleepNs <= 0 (resposta mais lenta que o intervalo-alvo), o
            // próximo request sai IMEDIATAMENTE — este é o mecanismo exato
            // da omissão coordenada: o gerador nunca "erra", apenas emite
            // menos do que o planejado enquanto dura o evento lento.
        }

        printSanityCheck(plannedTotal, emitted, raw.getTotalCount());
        printHistogram(raw, "CLOSED-LOOP (bruto, recordValue puro)");

        // Correção pós-hoc (Seção 3.5) — aplicada SOMENTE aqui, sobre dados
        // já coletados em closed-loop. Nunca sobre uma medição open-loop
        // que já é correta: esse era o bug do lab que este substitui.
        Histogram corrected = new Histogram(TimeUnit.SECONDS.toNanos(10), 3);
        for (long v : rawLatenciesNs) {
            corrected.recordValueWithExpectedInterval(v, INTERVAL_NS);
        }
        printHistogram(corrected, "CLOSED-LOOP + correção pós-hoc (aproximação)");
    }

    // ---- OPEN-LOOP: agendador independente, sem acoplamento à resposta ----
    static void runOpenLoop() throws Exception {
        System.out.println("=== OPEN-LOOP ===");
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest req = HttpRequest.newBuilder(URI.create(URI_TARGET)).build();

        Histogram h = new Histogram(TimeUnit.SECONDS.toNanos(10), 3);
        AtomicLong emitted   = new AtomicLong();
        AtomicLong completed = new AtomicLong();
        Semaphore inFlightCap = new Semaphore(500); // teto de segurança (Seção 5 do
                                                     // protocolo — não do servidor)

        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);
        long plannedTotal = (long) TARGET_RPS * DURATION_S;

        ScheduledFuture<?> ticker = scheduler.scheduleAtFixedRate(() -> {
            long planned = System.nanoTime();
            if (!inFlightCap.tryAcquire()) {
                return; // backpressure do CLIENTE — não confundir com omissão do servidor
            }
            emitted.incrementAndGet();
            client.sendAsync(req, HttpResponse.BodyHandlers.discarding())
                  .whenComplete((resp, err) -> {
                      inFlightCap.release();
                      if (err == null) {
                          long latencyNs = System.nanoTime() - planned;
                          h.recordValue(latencyNs); // recordValue PURO — a amostra já é
                                                     // open-loop verdadeira; aplicar
                                                     // recordValueWithExpectedInterval
                                                     // aqui contaria a omissão duas vezes.
                          completed.incrementAndGet();
                      }
                  });
        }, 0, INTERVAL_NS, TimeUnit.NANOSECONDS);

        TimeUnit.SECONDS.sleep(DURATION_S);
        ticker.cancel(false);
        scheduler.shutdown();
        scheduler.awaitTermination(5, TimeUnit.SECONDS);
        TimeUnit.MILLISECONDS.sleep(500); // drenar requisições em voo

        printSanityCheck(plannedTotal, emitted.get(), completed.get());
        printHistogram(h, "OPEN-LOOP (recordValue puro)");
    }

    static void printSanityCheck(long planned, long emitted, long completed) {
        System.out.printf("%nRequisições planejadas (taxa x duração): %d%n", planned);
        System.out.printf("Requisições emitidas:                    %d (%.1f%% do planejado)%n",
            emitted, 100.0 * emitted / planned);
        System.out.printf("Requisições completadas/registradas:     %d%n", completed);
        if (emitted < 0.98 * planned) {
            System.out.println(">>> ALERTA: emitido < planejado por margem relevante — " +
                "sinal de coordinated omission no próprio gerador.");
        }
    }

    static void printHistogram(Histogram h, String label) {
        System.out.printf("%n--- %s (%d amostras) ---%n", label, h.getTotalCount());
        System.out.printf("p50   = %8.3f ms%n", h.getValueAtPercentile(50)   / 1e6);
        System.out.printf("p90   = %8.3f ms%n", h.getValueAtPercentile(90)   / 1e6);
        System.out.printf("p99   = %8.3f ms%n", h.getValueAtPercentile(99)   / 1e6);
        System.out.printf("p99.9 = %8.3f ms%n", h.getValueAtPercentile(99.9) / 1e6);
        System.out.printf("MAX   = %8.3f ms%n", h.getMaxValue() / 1e6);
        System.out.printf("Razão MAX/p99 = %.1fx%n",
            (double) h.getMaxValue() / h.getValueAtPercentile(99));
    }
}
```

### 7.6 Execução

```bash
javac -d out --release 25 $(find src -name '*.java') -cp lib/HdrHistogram.jar

# Terminal 1: sobe o servidor (reinicie entre os dois modos, para
# reiniciar a contagem de requisições e manter o alinhamento do gatilho)
java -cp out lab.co.SlowServer

# Terminal 2, primeira rodada:
java -cp "out:lib/HdrHistogram.jar" lab.co.LatencyBenchmark closed

# Reinicie o servidor (Ctrl+C e suba de novo), depois:
java -cp "out:lib/HdrHistogram.jar" lab.co.LatencyBenchmark open
```

### 7.7 Critérios de sucesso

Compare sua saída com a **ordem de grandeza** prevista na Seção 7.3 — não espere bater dígito a dígito:

| Métrica | Closed-loop (esperado) | Open-loop (esperado) |
|---|---|---|
| Emitidas / planejadas | ~95–99% (déficit real, pequeno mas mensurável) | ~100% |
| p50 | ~2 ms | ~2 ms |
| p99 | ~2–5 ms (dentro do cluster rápido — **ERRADO** para representar a cauda real) | dezenas de ms (dentro do cluster afetado pelo evento — **correto**) |
| MAX | ~100 ms | ~100–130 ms (mesma ordem de grandeza) |
| Razão MAX/p99 | ordem de dezenas (ex.: 30×–60×) | ordem de unidades (ex.: 1×–3×) |

Se a razão MAX/p99 do closed-loop for pelo menos uma ordem de grandeza maior que a do open-loop, você demonstrou o mecanismo: **não porque o closed-loop registrou um valor errado para alguma requisição, mas porque ele nunca gerou as amostras que preencheriam a cauda real.** Confira também a linha "CLOSED-LOOP + correção pós-hoc": seus percentis devem se aproximar (não coincidir exatamente) dos do open-loop verdadeiro — é a aproximação da Seção 3.5 em ação.

### Exercícios de extensão do laboratório

1. Repita o closed-loop com `N=10` (dez conexões, cada uma com seu próprio ritmo-alvo de `10 req/s`). Pela Seção 3.3, o que muda no teto estrutural `N/R`? A razão MAX/p99 deveria melhorar, piorar, ou ficar igual? Calcule antes de rodar.
2. Aumente `SLOW_HOLD_MS` para 500 e reduza `TRIGGER_EVERY` para 2.000, mantendo `λ=100`. Recalcule a previsão da Seção 7.3 para os novos parâmetros antes de executar.

---

## 8. Casos Reais

### Caso 1 — Cinquenta threads, um teto de 1.667 req/s ninguém tinha calculado

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de e-commerce rodava load tests mensais com JMeter configurado com 50 threads em modo "quanto mais rápido, melhor" (sem taxa-alvo explícita, closed-loop puro) — o padrão mais comum de configuração de JMeter encontrado em auditorias de times que nunca leram a documentação do `Constant Throughput Timer`. O relatório mostrava consistentemente p99 = 45 ms, abaixo do SLO de 100 ms, mês após mês.

Na Black Friday, com 8.000 usuários simultâneos reais, o p99 subiu para 4.200 ms.

**Diagnóstico pela Lei de Little (Módulo 1.1.3), não por "o banco ficou lento":**

```
Teto do teste com 50 threads, tempo de serviço médio S=30ms:
  λ_max = N / S = 50 / 0,030s = 1.666,7 req/s

Carga real da Black Friday:
  8.000 usuários × 1 requisição a cada 2s = 8.000 / 2 = 4.000 req/s

O teste NUNCA foi executado acima de 1.667 req/s — 2,4x abaixo da carga
real. Não é que o p99 de 45ms estivesse "errado" para 1.667 req/s; é que
1.667 req/s nunca foi a pergunta que precisava ser respondida.
```

**Solução:** substituir o teste por wrk2 open-loop, `-R 4000` (a taxa real) e `-c 200` (conexões suficientes para sustentar essa taxa mesmo sob degradação parcial, por Little's Law: `N ≥ λ × R_tolerado`). O teste revelou p99 = 380 ms já a 4.000 req/s em ambiente de staging — o problema teria sido detectado semanas antes do evento, não durante ele.

**Lição metodológica:** o defeito aqui nem chegou a ser sobre "valores de latência escondidos" no sentido estrito da Seção 3 — foi sobre nunca ter testado a taxa correta, porque ninguém havia calculado o teto estrutural de `N=50` threads antes de assumir que "50 threads simulam carga suficiente". O mesmo cálculo (`N/S`) que aparece aqui é a mesma fórmula por trás do teto `N/R` da Seção 3.3 — aplicado ao caso particular em que `R ≈ S` (sem fila significativa).

### Caso 2 — Pausas de GC "sob controle" que só apareciam a uma taxa de chegada real

> **Caso composto para fins didáticico, baseado em padrões recorrentes.**

Um time reportou que o GC estava "sob controle": os logs de G1 mostravam pausas de no máximo 50 ms, e o load test (closed-loop, script de uma conexão) mostrava p99 = 60 ms. As duas informações pareciam coerentes entre si.

Rodando o mesmo endpoint com wrk2 em open-loop a 500 req/s — a taxa real de produção —, o p99 subiu para 420 ms.

**A explicação, pela mesma mecânica da Seção 3.2:** durante uma pausa de 50 ms, `500 × 0,05 = 25` requisições chegavam (a 500 req/s) e se enfileiravam atrás da pausa, cada uma esperando entre poucos ms e ~50 ms, mais o próprio tempo de serviço — resultando em latências na faixa de ~50–80 ms para essas 25. Em uma janela de 60 s a 500 req/s (30.000 amostras totais), o 1% superior corresponde a 300 amostras — e boa parte dessas 300 eram exatamente as vítimas das pausas de GC.

Com o script de closed-loop de uma conexão, essas 25 vítimas por pausa **nunca existiram como amostra**: o laço, com uma única requisição em voo, não tinha como gerar 25 chegadas simultâneas atrás de uma pausa — ele só registrava (corretamente) a única requisição que por acaso estava em voo quando a pausa começava. O resto do tempo, o laço seguia tranquilamente a ~2 ms por ciclo, e a proporção de amostras "vítimas" no total ficava abaixo do corte de qualquer percentil relevante.

**Lição metodológica:** os logs de GC não estavam errados — 50 ms de pausa máxima era um dado real e correto. O que faltava era conectar esse dado a uma taxa de chegada real via Little's Law: a 500 req/s, mesmo uma pausa "pequena" de 50 ms arrasta 25 requisições consigo, e só um gerador open-loop revela o efeito agregado. GC logs e load test closed-loop, isoladamente, eram cada um "correto" no que mediam — e juntos davam uma falsa sensação de coerência.

---

## 9. Anti-patterns

### Anti-pattern 1 — "Meu sistema usa requisições síncronas em produção também"

Mesmo se o cliente em produção espera a resposta antes de enviar a próxima requisição, isso não elimina o problema — muda a escala em que ele se aplica. Com 10.000 usuários simultâneos, cada um fazendo requisições sequenciais de forma independente uns dos outros, o **agregado** visto pelo servidor é uma chegada aproximadamente independente a uma taxa combinada — mesmo que cada usuário individualmente seja "closed-loop" na sua própria sessão.

Um benchmark de thread única simula 1 usuário. Para simular 10.000 usuários de verdade, seriam necessárias 10.000 threads/conexões independentes, cada uma com seu próprio laço fechado — o que, do ponto de vista do servidor, já é estatisticamente equivalente a um open-loop (é o mecanismo por trás de `constant_pacing()` do Locust, Seção 5.3).

### Anti-pattern 2 — Usar médias para reportar SLOs

Uma média de latência de 5 ms pode conviver com um p99 de 500 ms se 1% das requisições forem lentas — a média dilui exatamente o que um SLO de cauda precisa capturar. Nunca assine um SLO de latência baseado em média; use p99 ou p99.9, e apenas depois de confirmar que o gerador que os produziu não sofre de CO (Seção 5.1).

### Anti-pattern 3 — Tratar MAX como outlier descartável

MAX não é ruído — é o pior caso real que um usuário experimentou no período medido (Seção 3.4 mostra que ele é justamente o valor mais **protegido** de distorção por CO, entre todas as estatísticas do histograma). Descartar o MAX como "só um outlier" é particularmente perigoso em sistemas financeiros ou de saúde, onde o pior caso é o que aparece em auditoria. HdrHistogram preserva o MAX com precisão total; sistemas de amostragem aproximada (alguns histogramas do Prometheus, StatsD sem HDR) descartam ou aproximam o MAX por design — outro motivo para não confiar cegamente na ferramenta de métricas sem entender seu mecanismo de agregação.

### Anti-pattern 4 — Confiar no relatório padrão de ferramentas populares sem entender o modelo de carga

JMeter, por padrão: closed-loop, sem taxa-alvo explícita, com médias em destaque na tela principal. Para reduzir (não eliminar) o problema em JMeter: adicionar o listener `jp@gc - Response Times Over Time`, usar um plugin de percentis corretos, e configurar `Constant Throughput Timer` tentando aproximar uma taxa-alvo — sabendo que isso ainda não tem a garantia matemática de um timer independente como o do wrk2.

Gatling, por padrão: calcula percentis corretamente (não depende de plugin externo), mas o executor de cada usuário ainda é fundamentalmente um laço por VU. Use `.disablePauses()` (Seção 5.3) e um perfil de injeção baseado em taxa (`constantUsersPerSec`), sabendo das ressalvas já discutidas.

### Anti-pattern 5 — Aplicar `recordValueWithExpectedInterval` como reflexo, "para garantir"

O anti-pattern mais específico deste módulo, e o que motivou a reescrita do laboratório original: aplicar a correção de CO **também** sobre dados que já vêm de um gerador open-loop verdadeiro. Como a correção só insere valores sintéticos quando o valor medido excede o intervalo esperado, aplicá-la sobre uma amostra open-loop onde isso já reflete espera real na fila **conta a mesma omissão duas vezes** — cada requisição que já esperou na fila real ganha, além do seu valor correto, uma série adicional de valores sintéticos menores que ela mesma, inflando artificialmente a contagem total de amostras e distorcendo os percentis na direção oposta (agora superestimando a densidade da cauda). A regra é simples e sem exceção: `recordValueWithExpectedInterval` pertence exclusivamente ao caminho closed-loop, como reconstrução pós-hoc (Seção 3.5); `recordValue` puro é o único caminho correto para qualquer amostra que já veio de chegadas independentes.

---

## 10. Checklist Operacional

**Antes de rodar qualquer load test de latência:**
- [ ] O modelo de geração está definido explicitamente: closed-loop, open-loop, ou semi-aberto (usuários independentes com think-time)?
- [ ] Se closed-loop for aceitável para este teste (Seção 6.2), isso foi decidido conscientemente — não por ser o padrão da ferramenta?
- [ ] `N` (conexões/threads/VUs) satisfaz `N ≥ λ_alvo × R_pior_caso_tolerado` (Seção 3.3)?

**Durante e imediatamente após a coleta:**
- [ ] Requisições planejadas (`taxa × duração`) batem com o total de amostras no histograma (Seção 5.1, Sinal 3)? Déficit acima de ~2% é sinal de investigar.
- [ ] A razão MAX/p99 foi calculada e está dentro de uma ordem de grandeza razoável (Seção 3.4)? Se estiver muito acima (>20×), suspeitar de CO antes de qualquer outra hipótese.
- [ ] O mesmo teste foi rodado em um gerador open-loop (wrk2/k6/Gatling configurado corretamente) para comparação, quando o objetivo é reportar latência a uma taxa-alvo?

**Antes de assinar um SLO ou fechar um incidente com os dados:**
- [ ] O SLO documentado usa dados de um gerador confirmadamente sem CO — não os números originais de um closed-loop não verificado?
- [ ] Se `recordValueWithExpectedInterval` foi usado, foi sobre dados genuinamente closed-loop, e não sobre uma medição open-loop já correta (Anti-pattern 5)?
- [ ] Percentis foram reportados junto com o total de amostras — nunca isolados?

---

## 11. Deep Dive

### 11.1 O limite da suposição de espaçamento uniforme

A correção da Seção 3.5 assume que as requisições omitidas estariam espaçadas uniformemente por `expectedInterval` — uma aproximação de primeira ordem. Em uma fila real (Módulo 2.1.2), o tempo de espera de cada vítima não decai linearmente de forma perfeita: depende da ordem de chegada relativa ao início do evento e do tempo de serviço das requisições à sua frente na fila, que pode ele mesmo ser variável. Para um evento isolado com fila vazia antes dele, a aproximação linear é razoável (é essencialmente o que a Seção 3.2 mostrou de forma exata). Para eventos que se sobrepõem — uma segunda pausa começando antes da fila da primeira ter drenado —, a correção pós-hoc subestima sistematicamente a cauda, porque ela não modela pile-up entre eventos consecutivos. Quando isso importa: sistemas com GC generacional sob pressão de alocação alta, onde pausas jovens podem ocorrer com frequência maior que o tempo de drenagem da fila que geram.

### 11.2 Modelos semi-abertos e o trabalho de Schroeder, Wierman e Harchol-Balter

A dicotomia "aberto vs. fechado" apresentada neste módulo é uma simplificação didática deliberada (Camada 6, Seção 2 do template pedagógico do curso: apresentar a abstração correta antes do detalhe). A literatura de sistemas distingue um terceiro modelo, **semi-aberto** (*partially open*): um número finito de usuários que geram uma sessão de requisições cada, mas onde novos usuários continuam chegando independentemente de quantos já estão ativos — o modelo mais próximo do tráfego web real. B. Schroeder, A. Wierman e M. Harchol-Balter documentam, em "Open Versus Closed: A Cautionary Tale" (NSDI 2006), como a escolha entre os três modelos pode inverter completamente a conclusão de uma avaliação de política de sistema (ex.: qual política de escalonamento é "melhor"). A lição para este módulo: mesmo depois de eliminar CO trocando closed-loop por open-loop, vale perguntar se open-loop puro é o modelo certo para o seu sistema, ou se semi-aberto descreveria melhor o tráfego real.

### 11.3 CO e agregação de percentis entre instâncias

O Módulo 1.1.2 já estabeleceu que percentis não são médias e não podem ser agregados por média entre instâncias (`avg(p99_instância_1, p99_instância_2, ...)` não é o p99 do agregado). Coordinated omission composta com esse erro é particularmente traiçoeira: se apenas uma de N instâncias sofreu uma pausa de GC durante a janela medida, e cada instância roda seu próprio gerador closed-loop de teste, a instância afetada sub-registra desproporcionalmente mais amostras do que as outras — o que significa que ela também **pesa menos** em qualquer agregação naive por contagem, escondendo o problema duas vezes: uma na cauda de cada histograma individual, outra na agregação entre eles.

---

## 12. Exercícios

### Básico

**1.** Um relatório de load test mostra p50=2ms, p99=4ms, MAX=350ms. Calcule a razão MAX/p99. Essa razão, isoladamente, já é suficiente para confirmar coordinated omission? Que segunda checagem você faria antes de concluir?

**2.** Um sistema processa 2.000 req/s. Uma pausa de GC dura 150ms. Pela fórmula da Seção 3.1, quantas requisições seriam omitidas em um teste closed-loop de `N=1` durante essa pausa? Se o mesmo teste fosse rodado em open-loop, o que aconteceria com essas requisições em vez de serem omitidas?

**3. (por quê)** Por que `recordValueWithExpectedInterval` aplicado a dados já corretos de um gerador open-loop verdadeiro piora a qualidade da medição, em vez de ser apenas redundante e inofensivo?

### Intermediário

**4.** Você tem um sistema com p99 real de 500ms, mas um teste closed-loop de `N=1` reporta p99=10ms. **(o que aconteceria se)** Você dobra a taxa de chegada-alvo λ sem mudar nada no sistema nem em `N`. O p99 medido pelo closed-loop vai dobrar, ficar igual, ou mudar de outra forma? Justifique usando a Seção 3.3.

**5.** Um engenheiro conclui, ao ver `N/S = 50/0,010s = 5.000 req/s`, que o sistema "aguenta 5.000 req/s com folga". Que suposição implícita dessa conta pode estar errada, e como a Seção 3.3 (`N ≥ λ × R`) expõe o risco de usá-la para dimensionar um teste de latência?

**6.** Reproduza o Laboratório da Seção 7 com `N=10` no closed-loop (dez conexões, cada uma com ritmo-alvo de 10 req/s). Compare a razão MAX/p99 obtida com a de `N=1`. O aumento de `N` eliminou o efeito de CO ou apenas o atenuou? Explique usando `λ_max = N/R`.

### Avançado

**7.** Projete uma checagem automatizada (pseudocódigo ou script real) que, dado um arquivo de log de load test com timestamps de envio e conclusão por requisição e uma taxa-alvo declarada, classifique o teste como "confiável", "suspeito" ou "inválido" usando os três sinais da Seção 5.1 combinados (correlação inter-arrival/latência, razão MAX/p99, déficit de amostras). Defina os limiares e justifique cada um.

**8.** Você herdou um benchmark JMeter que seu time usa há 3 anos, com p99=50ms relatado e SLO de 100ms. Descreva o processo completo de investigação (que dados extrair, que checagens fazer, em que ordem) para determinar se os dados são confiáveis, e o que fazer em cada resultado possível da investigação.

<details>
<summary>Gabarito comentado</summary>

**Q1:** Razão MAX/p99 = 350/4 = 87,5×. Isoladamente, uma razão alta é um **indício forte**, não uma confirmação — poderia, em teoria, refletir uma distribuição genuinamente bimodal extrema medida corretamente. A segunda checagem obrigatória (Seção 5.1, Sinal 3): comparar requisições planejadas com emitidas. Se houver déficit, é CO confirmado; se as contagens baterem exatamente, reconsiderar (ainda que uma razão de 87× com contagens batendo seja, na prática, extremamente rara em sistemas reais).

**Q2:** Omitidas = λ×T = 2.000 × 0,150 = 300 requisições, pela Seção 3.1 (caso `N=1` e evento isolado). Em open-loop, essas 300 não seriam omitidas — chegariam durante a pausa e se enfileirariam, com latências decrescentes de ~150ms+serviço (a primeira a chegar) até próximo de 0ms+serviço (a última, chegando quase no fim da pausa) — exatamente o padrão da Seção 3.2.

**Q3:** Porque a amostra open-loop já reflete espera real na fila — ela não é "menor do que deveria" nem representa uma omissão a corrigir. Aplicar a correção insere valores sintéticos adicionais menores que o valor real, tratando espera real como se fosse sinal de requisições ausentes. O resultado: contagem total de amostras inflada artificialmente e, pior, a MESMA omissão sendo contabilizada duas vezes se a amostra em si já resultou de uma fila que originalmente se formou por trás de um evento lento — dobrando o peso desse evento na distribuição final.

**Q4:** Pela Seção 3.3, `λ_efetivo = N/R`, com `N=1` fixo. Dobrar `λ_alvo` não muda `N` nem a mecânica que gera `R` — o laço continua no ritmo determinado por `R`, não pelo `λ_alvo` configurado (que só define o intervalo de "pouso" quando a resposta é rápida o bastante). Durante os períodos rápidos, o achieved rate dobra de fato (o intervalo-alvo cai pela metade e a resposta ainda é rápida o bastante para respeitá-lo). Durante os períodos lentos, nada muda: `λ_efetivo` continua travado em `1/R_lento`, porque `N=1` não pode ser violado. Ou seja: o p99 medido pelo closed-loop **não muda proporcionalmente** — ele pode até parecer levemente pior (mais ciclos rápidos por segundo aumentam a chance relativa de o evento lento coincidir com uma amostra dentro da janela), mas o mecanismo de fundo (omissão das vítimas) permanece intacto e sub-representado, dando a falsa impressão de que o sistema "escala bem" ao dobrar a carga.

**Q5:** A suposição implícita é `R ≈ S` — ou seja, que não há fila (tempo de espera `W≈0`). Isso só é válido em utilização baixa. `N ≥ λ×R` (Seção 3.3) é sobre o gerador de TESTE, não sobre o sistema sob teste — mas a mesma identidade de Little's Law se aplica ao sistema: se você tentar operar o sistema perto de `N/S`, `W` cresce (Módulo 2.1.2, joelho da curva de utilização) e `R` deixa de ser `≈S`. "5.000 req/s com folga" ignora que, perto do teto, `R` explode antes de `λ` chegar lá — o teto de throughput e o teto de latência aceitável raramente coincidem no mesmo ponto de operação.

**Q6:** Com `N=10`, o teto estrutural sobe para `λ_max=10/R` — dez vezes maior que com `N=1` para o mesmo `R`. Isso significa que, durante o evento lento, até 10 requisições podem estar em voo simultaneamente, e o laço tem mais chance de gerar algumas das "vítimas" que `N=1` omitia por completo — reduzindo, mas não eliminando, o déficit de amostras (ainda existe um teto: se o evento durar mais que `10 × intervalo`, requisições além da 10ª ainda serão omitidas). A razão MAX/p99 deve melhorar (cair) em relação a `N=1`, mas só se aproxima da do open-loop verdadeiro conforme `N` cresce o suficiente para nunca ser o fator limitante — o que é exatamente o conteúdo do Corolário da Seção 3.3.

**Q7:** Esboço: (1) reconstruir inter-arrival times a partir dos timestamps de envio; calcular correlação com as latências correspondentes — se > 0,8, pontuar como suspeito. (2) Calcular razão MAX/p99 (e MAX/p99.9); se > 20×, pontuar como suspeito; se > 50×, pontuar como inválido. (3) Calcular déficit de amostras contra `taxa_declarada × duração`; déficit > 2% pontua como suspeito, > 10% como inválido. Classificação final: "inválido" se qualquer sinal atingir o limiar de inválido; "suspeito" se pelo menos um sinal atingir o limiar de suspeito sem atingir o de inválido; "confiável" caso nenhum sinal dispare. Justificativa dos limiares: são pontos de corte pragmáticos (não há teste estatístico único e definitivo para CO), calibrados para minimizar falso-negativo — errar para o lado de marcar como "suspeito" um teste que na verdade era confiável é um custo baixo (rever manualmente); aceitar como "confiável" um teste com CO real é o erro caro.

**Q8:** (1) Extrair do log do JMeter os timestamps de envio e resposta por amostra (se o listener usado os registrar) — se não registrar, esse já é o primeiro achado: sem esses dados, o teste é inauditável retroativamente. (2) Verificar a configuração: `Number of Threads` fixo sem `Constant Throughput Timer` é forte indício de closed-loop puro. (3) Calcular a checagem de sanidade da Seção 5.1: requisições planejadas (se houver uma taxa-alvo implícita nos parâmetros do teste) vs. total de amostras. (4) Calcular a razão MAX/p99 do relatório existente. (5) Se qualquer um dos três sinais disparar, rodar o mesmo endpoint com wrk2 ou k6 em open-loop na taxa de produção real e comparar percentis lado a lado. (6) Se confirmado CO: documentar explicitamente que o SLO de 100ms foi validado contra dados que sub-representavam a cauda, revalidar com os dados corrigidos (open-loop), e só então decidir se o SLO permanece sustentável — comunicando à liderança que o "SLO cumprido há 3 anos" pode nunca ter sido genuinamente testado.

</details>

---

## 13. Resumo Executivo

- **Coordinated omission esconde amostras que deveriam ter sido emitidas — nunca reduz o valor registrado de uma resposta lenta.** Se uma resposta demora 500ms, qualquer gerador que a capturar registra 500ms. O que falta são as outras requisições que, a uma taxa de chegada real, deveriam ter chegado durante a espera e nunca foram sequer enviadas.
- **O MAX é, por construção, quase invariante entre closed-loop e open-loop** (Seção 3.4) — é por isso que ele nunca denuncia CO sozinho. O sinal diagnóstico é a **razão MAX/p99**: valores acima de uma ordem de grandeza (20×–100×) são fortemente suspeitos.
- **A checagem conclusiva é a contagem de amostras**: comparar requisições emitidas com requisições planejadas (`taxa × duração`) não depende de nenhuma suposição sobre a forma da distribuição — é aritmética simples e deveria ser impressa em todo relatório de load test.
- **O teto estrutural do closed-loop deriva da Lei de Little**: com concorrência fixa `N`, `λ_max = N/R`. Quando `R` cresce durante um evento lento, `λ_efetivo` cai na mesma proporção, automaticamente e sem aviso — não é uma falha de configuração, é uma consequência aritmética de manter `N` fixo.
- **`recordValueWithExpectedInterval` é uma reconstrução pós-hoc e aproximada**, útil apenas sobre dados já coletados em closed-loop genuíno. Aplicá-la sobre uma medição open-loop já correta conta a mesma omissão duas vezes e distorce os percentis na direção oposta.
- **Ferramentas corrigidas neste módulo:** Gatling usa `.disablePauses()` (não `pauses(none)`, que não existe na DSL); Locust usa `constant_pacing()` para aproximar chegadas independentes (não `wait_time = constant(0)`, que só remove o think-time sem desacoplar a emissão da resposta).
- **JMH não sofre de CO no sentido deste módulo** — ele mede invocação direta, sem simular um processo de chegada independente. A confusão comum ("`AverageTime` é imune por ser single-threaded") erra a causa: a imunidade vem da ausência de um modelo de chegada a violar, não da contagem de threads.
- **10.000 usuários síncronos independentes, do ponto de vista do servidor, são estatisticamente equivalentes a um open-loop agregado** — o problema de CO é sobre a estrutura do gerador de teste, não sobre se o cliente de produção é síncrono ou assíncrono.

---

## 14. Próximo Módulo

Este módulo encerra a trinca de Fundamentos de Performance do Nível 2 (Pilar 1): USL (2.1.1) modelou como o throughput escala com concorrência; Teoria de Filas (2.1.2) modelou latência e comprimento de fila sob carga; Coordinated Omission (2.1.3) garantiu que os dados usados para validar os dois modelos anteriores sejam confiáveis — de nada adianta ajustar USL ou M/M/c sobre um dataset que sub-representa sistematicamente a cauda.

**Módulo 2.2.1 — Bytecode Profundo: Verifier, Constant Pool e JVMS** inicia o Pilar 2 (Arquitetura da JVM) neste nível, aprofundando como o bytecode é verificado e carregado — a camada que fica entre o código-fonte e tudo o que os módulos de GC, JIT e concorrência deste nível assumem como dado.

A conexão prática entre os dois módulos: quando você configurar corretamente um gerador open-loop e rodar contra sua aplicação (Seção 7), boa parte do "aquecimento" observado nos primeiros segundos de qualquer medição de latência é o JIT ainda compilando os hot paths a partir do bytecode verificado — tema que os Módulos 2.2.1 e 2.4.1 (JIT/inlining) aprofundam.

**Leitura adicional canônica:**

1. **Gil Tene — "How NOT to Measure Latency" (Strange Loop 2015)** — https://www.youtube.com/watch?v=lJ8ydIuPFeU. A apresentação original que nomeou e popularizou coordinated omission. ~48 minutos. Leitura obrigatória para qualquer performance engineer.
2. **HdrHistogram — repositório e documentação** — https://github.com/HdrHistogram/HdrHistogram. Implementação de referência do algoritmo de correção discutido na Seção 3.5, com bindings para múltiplas linguagens.
3. **wrk2 — repositório (Gil Tene)** — https://github.com/giltene/wrk2. README e wiki documentam a justificativa técnica do design open-loop com HdrHistogram embutido — a fonte primária para entender por que `-R` existe.
4. **B. Schroeder, A. Wierman, M. Harchol-Balter — "Open Versus Closed: A Cautionary Tale" (NSDI 2006)**. Aprofundamento acadêmico do modelo semi-aberto mencionado na Seção 11.2 — vá além da dicotomia aberto/fechado deste módulo.
5. **Baron Schwartz — "Why Percentiles Don't Work the Way You Think" (2015)** — https://www.solarwinds.com/blog/why-percentiles-dont-work-the-way-you-think (republicado após a aquisição da VividCortex pela SolarWinds). Complementa a discussão de CO com armadilhas de histogramas aproximados.
6. **Martin Thompson — Aeron** — https://github.com/aeron-io/aeron. Sistema de messaging de alta frequência com HdrHistogram e design open-loop incorporados desde a base, não como correção posterior.

---

## Changelog da Reescrita

Esta seção documenta as mudanças em relação à versão anterior deste módulo, para validação humana sem necessidade de diff manual. Severidades conforme a Camada 12 do meta-prompt do curso (🔴 bloqueante, 🟡 importante, 🟢 refinamento).

- 🔴 **Contradição técnica central corrigida.** A versão anterior afirmava que CO "subestima também os máximos por ordens de grandeza" (antiga Seção 1) — falso, e contradizia o resto do próprio documento. Reescrito para: CO não altera o valor registrado de uma resposta lenta; o MAX é praticamente invariante (Seção 3.4, com argumento formal), e o sinal diagnóstico é a razão MAX/p99, não o MAX isolado.
- 🔴 **Little's Law nunca era usada, apesar de pré-requisito declarado.** Adicionada a Seção 3.3, derivando formalmente `λ_max = N/R` a partir de `N = λ×R` com `N` fixo — a correção normativa exigida pelo item 31 da Lista de Caça ao Folclore do curso.
- 🔴 **Bug de dupla contagem no lab de referência.** O servidor original usava `Thread.sleep` isolado por requisição (não bloqueava capacidade compartilhada) e o cliente aplicava `recordValueWithExpectedInterval` sobre amostras já corretas de open-loop assíncrono, fabricando o resultado dramático prometido. Redesenhado: servidor serializa toda requisição atrás de um `ReentrantLock` global (análogo a uma pausa STW real); `recordValue` puro em ambos os caminhos de medição ao vivo; correção pós-hoc isolada em um passo explícito e separado, aplicada somente aos dados closed-loop.
- 🔴 **Ausência total do template de 14 seções da Camada 6.** O módulo usava uma estrutura de 11 seções. Reescrito integralmente na estrutura de 14 seções, incluindo as ausentes por completo: Checklist Operacional, Deep Dive, Resumo Executivo, Próximo Módulo.
- 🔴 **`pauses(none)` do Gatling não existe.** Corrigido para `.disablePauses()`, com exemplo de código e ressalva sobre o que exatamente é desabilitado.
- 🟡 **`wait_time = constant(0)` do Locust não elimina CO.** Corrigido para `constant_pacing()`, com explicação da diferença entre remover think-time e desacoplar emissão da resposta.
- 🟡 **JDK do lab desatualizado.** `OpenJDK 21 LTS` → `OpenJDK 25 LTS`, conforme baseline mandatório do curso.
- 🟡 **Três casos sem citação nem rótulo de composto** (motivação e dois casos reais). Todos explicitamente rotulados como "caso composto para fins didáticos, baseado em padrões recorrentes", com aritmética interna consistente e derivável.
- 🟡 **Referências não verificáveis.** Removida a citação a Gil Tene "Coordinated Omission" (QCon 2016, não localizada) e "Wrking Stiff" (blog post não localizado); substituída por wrk2 (repositório real, Gil Tene) como fonte primária do design open-loop. URL de Baron Schwartz corrigida para solarwinds.com. White paper da Azul removido por não localizável. Adicionada referência a Schroeder/Wierman/Harchol-Balter (NSDI 2006) para aprofundamento de modelos semi-abertos.
- 🟡 **Explicação de JMH atribuía imunidade a CO ao número de threads.** Reescrita para atribuir corretamente à ausência de um processo de chegada simulado (Seção 4.2), e separada em tabela própria da comparação com ferramentas de load-testing de rede (paradigmas distintos).
- 🟡 **Fórmula dimensionalmente quebrada no Caso 1** ("50 × 1/μ = 50 × 30ms"). Corrigida para `N/S = 50/0,030s = 1.666,7 req/s`.
- 🟢 **Ordem de seções invertida.** Anti-patterns (antiga Seção 7) reordenado para depois de Casos Reais, conforme a ordem do template consolidado.
- 🟢 **Callout com prefixo de emoji.** Removido `📚` do callout de fonte primária, conforme padrão sem emoji da Camada 9.
- 🟢 **Objetivos de aprendizagem, checkpoints intermediários e checklist operacional ausentes.** Adicionados: bloco de objetivos mensuráveis após o cabeçalho, três checkpoints com gabarito em `<details>` distribuídos pelo texto (Seções 3.3, 6.2), e checklist operacional completo (Seção 10).
- 🟢 **Volume abaixo da faixa de referência do curso.** A versão anterior tinha ~4.000 palavras, muito abaixo da mediana do curso (~10.200). Esta reescrita expande todas as seções ao volume do template completo.
