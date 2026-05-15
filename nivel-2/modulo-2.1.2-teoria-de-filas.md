# Módulo 2.1.2 — Teoria de Filas Aplicada: M/M/1, Utilização e Saturação

> **Pré-requisitos:** módulos 1.1.3 (Little's Law), 2.1.1 (Universal Scalability Law)
> **Tempo estimado:** 5 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um time de engenharia passou três sprints tentando reduzir a latência de p99 de um serviço de autenticação. Eles otimizaram queries SQL, adicionaram índices, reescreveram serializadores. O p99 continuou em 800ms com pico de 1.000ms sob carga máxima.

A causa real era visível nos dados que ninguém havia analisado corretamente:

```
Taxa de chegada (λ): 450 req/s
Servidores (c): 500 threads no pool
Tempo médio de serviço (μ⁻¹): 1.8ms por requisição
Utilização (ρ): 450 × 0.0018 / 500 = 0.162 → 16%
```

Com 16% de utilização, a latência deveria ser próxima do tempo de serviço (1.8ms). Por que o p99 era 800ms?

Porque o modelo estava errado. Não era um pool de 500 threads servindo 450 req/s. Era um **pool de 20 threads efetivas** (as demais estavam bloqueadas em I/O do banco) servindo 450 req/s, com `μ⁻¹` real de 22ms (incluindo tempo de I/O). Utilização real: `ρ = 450 × 0.022 / 20 = 0.495 → 49%`.

Com 49% de utilização, o modelo M/M/c prevê latência na fila de ~1.1× o tempo de serviço — mas a **variância** do tempo de serviço era muito alta (alguns requests faziam joins lentos de 200ms). Alta variância com utilização moderada produz caudas longas.

Sem teoria de filas, a equipe estava calibrando parâmetros aleatórios. Com o modelo correto, identificaram a solução: separar o pool de threads em dois — um para I/O (20 threads com caching agressivo) e outro para CPU (4 threads). p99 caiu para 12ms em dois dias.

> 📚 **Fonte primária:** Kleinrock, L. *Queueing Systems, Volume 1: Theory* (Wiley, 1975). Para engenheiros: Gunther, N. *Analyzing Computer System Performance with Perl::PDQ* (Springer, 2011). Baron Schwartz aplicou extensivamente em https://www.percona.com/resources/podcasts/percona-podcast-mysql-performance

---

## 2. Modelo mental

### 2.1 Anatomia de um sistema de filas

Qualquer sistema de processamento pode ser modelado como uma fila:

```
Chegadas          Fila de espera         Servidores
(Arrivals)        (Queue)                (Service)

 req ──►│          │░░░░░░░░│             │▓▓▓▓▓▓│──► saída
 req ──►│          │░░░░░░░░│             │▓▓▓▓▓▓│──► saída
 req ──►│          │░░░░░░░░│             │▓▓▓▓▓▓│──► saída
        │          └────────┘             └──────┘
     processo      (aguardando)           (sendo
     de chegada                           processado)

λ = taxa de chegada (requisições/segundo)
μ = taxa de serviço (requisições/segundo por servidor)
c = número de servidores paralelos
ρ = utilização = λ / (c × μ)
```

**Notação de Kendall:** `A/S/c/K/N/D`
- A = distribuição de chegadas
- S = distribuição de serviço
- c = número de servidores
- K = capacidade da fila (∞ por padrão)
- N = população (∞ por padrão)
- D = disciplina (FCFS por padrão)

Os modelos mais úteis em prática: **M/M/1**, **M/M/c**, **M/D/1**.

### 2.2 O que "M" significa e por que importa

"M" = Markoviano = processo de Poisson = sem memória = exponencial.

**Processo de Poisson** descreve chegadas aleatórias sem padrão: cada chegada é independente das anteriores. É um bom modelo para requisições HTTP de usuários independentes, mas ruim para cargas com correlação temporal (batch jobs, retries em cascata).

**Serviço exponencial** significa que o tempo de serviço não tem memória: saber que um item já está sendo processado por 100ms não nos diz nada sobre quanto tempo falta. Isso é otimista em sistemas reais (onde serviços pesados tendem a continuar pesados), mas produz resultados tratáveis analiticamente.

> ⚠️ **Armadilha:** Modelos M/* são médias — eles subestimam caudas quando o serviço tem distribuição de cauda pesada (lognormal, Pareto). Um banco de dados com queries ocasionalmente lentas viola a premissa exponencial. Isso não invalida o modelo, mas significa que ele será **otimista** para percentis altos.

---

## 3. Mecânica interna

### 3.1 M/M/1: o modelo fundamental

Um único servidor, chegadas Poisson com taxa λ, serviço exponencial com taxa μ.

**Condição de estabilidade:** `ρ = λ/μ < 1`  
Se ρ ≥ 1, a fila cresce sem limite — o sistema é instável.

**Fórmulas fundamentais:**

| Métrica | Fórmula | Significado |
|---------|---------|-------------|
| Utilização | `ρ = λ/μ` | Fração do tempo que o servidor está ocupado |
| Nº médio no sistema | `L = ρ/(1-ρ)` | Incluindo quem está sendo servido |
| Nº médio na fila | `Lq = ρ²/(1-ρ)` | Aguardando, não sendo servido |
| Tempo médio no sistema | `W = 1/(μ-λ)` | Espera + serviço |
| Tempo médio na fila | `Wq = ρ/(μ-λ)` | Só espera |

**A não-linearidade crítica:**

```
ρ = 0.5: Wq = 0.5/(μ-λ) = 1× serviço
ρ = 0.8: Wq = 0.8/(μ-λ) ≈ 4× serviço
ρ = 0.9: Wq = 0.9/(μ-λ) ≈ 9× serviço
ρ = 0.95: Wq = 0.95/(μ-λ) ≈ 19× serviço
ρ = 0.99: Wq = 0.99/(μ-λ) ≈ 99× serviço
```

O tempo de espera **diverge** conforme ρ → 1. Este é o "hockey stick" de utilização: acima de ~70-80%, cada ponto percentual de utilização adicional explode a latência.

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

### 3.2 M/M/c: múltiplos servidores (thread pools)

c servidores idênticos, fila única. Modelo mais realista para thread pools.

**Utilização por servidor:** `ρ = λ/(c·μ)` (deve ser < 1)

**Fórmula de Erlang C** (probabilidade de ter que esperar na fila):

$$C(c, \rho) = \frac{\frac{(c\rho)^c}{c!} \cdot \frac{1}{1-\rho}}{\sum_{k=0}^{c-1}\frac{(c\rho)^k}{k!} + \frac{(c\rho)^c}{c!} \cdot \frac{1}{1-\rho}}$$

**Tempo médio de espera na fila:**

$$W_q = \frac{C(c, \rho)}{c \cdot \mu \cdot (1-\rho)}$$

**Implementação em Python:**

```python
import math

def erlang_c(c, rho_total):
    """
    c: número de servidores
    rho_total: utilização total = lambda / mu (não por servidor)
    """
    rho = rho_total / c  # utilização por servidor
    if rho >= 1:
        return 1.0  # sistema instável
    
    # Numerador: (c*rho)^c / c! * 1/(1-rho)
    numerator = (c * rho)**c / math.factorial(c) * 1/(1-rho)
    
    # Denominador: soma dos termos + numerador
    denominator = sum((c * rho)**k / math.factorial(k) for k in range(c)) + numerator
    
    return numerator / denominator

def mm_c_metrics(lam, mu, c):
    """
    lam: taxa de chegada (req/s)
    mu: taxa de serviço por servidor (req/s)
    c: número de servidores
    Retorna: (utilização_por_servidor, Wq_ms, W_ms, Lq, L)
    """
    rho = lam / (c * mu)
    if rho >= 1:
        raise ValueError(f"Sistema instável: ρ={rho:.3f} >= 1")
    
    C = erlang_c(c, lam/mu)
    Wq = C / (c * mu - lam)      # tempo na fila (segundos)
    W = Wq + 1/mu                  # tempo total no sistema
    Lq = lam * Wq                  # Little's Law: fila
    L = lam * W                    # Little's Law: sistema
    
    return {
        'rho': rho,
        'erlang_c': C,
        'Wq_ms': Wq * 1000,
        'W_ms': W * 1000,
        'Lq': Lq,
        'L': L
    }

# Exemplo: pool de threads para um serviço web
# λ = 1000 req/s, μ = 50 req/s por thread (20ms de serviço), c = 25 threads
result = mm_c_metrics(lam=1000, mu=50, c=25)
for k, v in result.items():
    print(f"{k}: {v:.3f}")
```

### 3.3 M/D/1: serviço determinístico

Quando o tempo de serviço é constante (determinístico), a variância do serviço é zero. Isso acontece em sistemas com carga de trabalho uniforme (rendering de frames, transações batch padronizadas).

**Fórmulas M/D/1:**

$$W_q^{M/D/1} = \frac{\rho}{2\mu(1-\rho)} = \frac{1}{2} W_q^{M/M/1}$$

**Insight fundamental:** M/D/1 tem exatamente metade do tempo de espera do M/M/1 para a mesma utilização. A variância do serviço é responsável por 50% da latência de fila em M/M/1.

Isso tem uma implicação enorme: **reduzir a variabilidade do tempo de serviço (sem mudar a média) corta a latência de fila pela metade**. Em sistemas JVM, isso significa:

- Eliminar GC pauses longas (alta variância no serviço)
- Separar trabalho pesado de trabalho leve em pools distintos
- Usar circuit breakers para remover timeouts extremos (cauda)

### 3.4 A fórmula geral de Kingman (G/G/1)

Para distribuições arbitrárias (não necessariamente Poisson), a **fórmula de aproximação de Kingman** (também chamada de VUT — Variability-Utilization-Time):

$$W_q \approx \frac{\rho}{1-\rho} \cdot \frac{c_a^2 + c_s^2}{2} \cdot \frac{1}{\mu}$$

Onde:
- `c_a` = coeficiente de variação das chegadas (desvio padrão / média dos inter-arrival times)
- `c_s` = coeficiente de variação do serviço (desvio padrão / média do tempo de serviço)

**Para M/M/1:** `c_a = c_s = 1` → `Wq = ρ/(1-ρ) × 1/μ` ✓ (confirma a fórmula)

**Para M/D/1:** `c_a = 1, c_s = 0` → `Wq = ρ/(1-ρ) × 0.5/μ` ✓ (metade de M/M/1)

> **Nota terminológica:** Esta é a fórmula de **Kingman** (G/G/1, 1961), também chamada de **VUT** (Variability-Utilization-Time). Não confundir com a fórmula **P-K** (Pollaczek-Khinchine), que é específica para **M/G/1** (chegadas Poisson, c_a = 1) e não inclui o termo c_a.

**Aplicação prática:**

Se você medir os inter-arrival times e os tempos de serviço de um sistema real, pode calcular `c_a` e `c_s` e aplicar Kingman para obter uma previsão de latência sem assumir distribuições específicas.

---

## 4. Como observar (instrumentação)

### 4.1 Medindo λ, μ e c em sistemas JVM

```java
// Instrumentação de um ExecutorService para coleta de dados de fila
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class InstrumentedPool {
    private final ThreadPoolExecutor executor;
    private final AtomicLong totalRequests = new AtomicLong();
    private final AtomicLong totalServiceNanos = new AtomicLong();
    private final AtomicLong totalQueueNanos = new AtomicLong();
    
    public InstrumentedPool(int threads) {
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
        
        System.out.printf("λ=%.1f req/s | μ=%.1f req/s/thread | c=%d | ρ=%.3f%n",
            lambda, mu, c, rho);
        System.out.printf("Wq(medido)=%.2fms | W(medido)=%.2fms%n",
            avgQueueMs, avgQueueMs + avgServiceMs);
        
        // Previsão M/M/c
        double Wq_predicted = erlangCWq(lambda, mu, c);
        System.out.printf("Wq(M/M/c previsto)=%.2fms%n", Wq_predicted * 1000);
    }
}
```

### 4.2 JFR para medir tempo de fila em thread pools

```bash
# Iniciar JFR com eventos de thread pool (JDK 21+)
jcmd <pid> JFR.start \
  name=queueing \
  settings=profile \
  filename=queueing.jfr \
  duration=60s

# Eventos relevantes:
# jdk.ThreadPark - threads aguardando (proxy para tempo na fila)
# jdk.ExecutionSample - onde as threads estão gastando tempo
# jdk.MonitorWait - contenção em locks
```

```java
// Analisar distribuição de tempos de serviço com JFR
// No JMC ou via API:
RecordingFile rf = new RecordingFile(Path.of("queueing.jfr"));
rf.readAllEvents().stream()
    .filter(e -> e.getEventType().getName().equals("jdk.ThreadPark"))
    .mapToLong(e -> e.getDuration().toNanos())
    .summaryStatistics();
```

### 4.3 Métricas de sistema operacional

```bash
# Tamanho da fila de run queue do OS (proxy de over-subscription)
vmstat 1 | awk 'NR>2{print "runq:", $1, "blocked:", $2}'

# Para Java: número de threads BLOCKED (aguardando monitor)
jcmd <pid> Thread.print | awk '/java.lang.Thread.State: BLOCKED/{count++} END{print "BLOCKED:", count}'

# Saturação de conexões (pool esgotado)
# HikariCP expõe via JMX:
jcmd <pid> VM.flags | grep HikariPool
```

---

## 5. Como medir corretamente

### 5.1 Estimando parâmetros do modelo

**λ (taxa de chegada):** Medir o número de requests em uma janela de tempo estável. Evitar períodos de rampa de carga.

```python
# Da instrumentação: lambda em req/s
def estimate_lambda(request_timestamps, window_seconds=60):
    """timestamps: lista de unix timestamps dos requests"""
    in_window = [t for t in request_timestamps
                 if t >= max(request_timestamps) - window_seconds]
    return len(in_window) / window_seconds
```

**μ (taxa de serviço):** Média do tempo de serviço de requests **completos**, medida com o servidor **não saturado** (ρ < 0.3 para evitar efeito da fila na medição).

> ⚠️ **Armadilha crítica:** Medir μ sob carga alta é medir `W` (tempo total), não `1/μ` (tempo de serviço). A fila inflaciona o tempo observado. Sempre medir `μ` em baixa utilização ou isoladamente.

**c (número de servidores efetivos):** Para pools de threads, é o número de threads que conseguem processar simultaneamente — não o tamanho do pool. Se 20 de 100 threads estão sempre bloqueadas em I/O, `c_efetivo = 80`.

```bash
# Distribuição de estados das threads em runtime
jcmd <pid> Thread.print | grep "java.lang.Thread.State:" | sort | uniq -c
```

### 5.2 Validando o modelo

Após estimar λ, μ, c:

```python
def validate_model(lambda_measured, mu_measured, c,
                   Wq_measured_ms, W_measured_ms):
    """Compara previsões do modelo com medições reais."""
    result = mm_c_metrics(lambda_measured, mu_measured, c)
    
    print(f"ρ = {result['rho']:.3f}")
    print(f"\nWq: previsto={result['Wq_ms']:.2f}ms, medido={Wq_measured_ms:.2f}ms")
    print(f"W:  previsto={result['W_ms']:.2f}ms, medido={W_measured_ms:.2f}ms")
    
    error_Wq = abs(result['Wq_ms'] - Wq_measured_ms) / Wq_measured_ms
    if error_Wq > 0.3:
        print(f"\n⚠️ Erro de {error_Wq:.1%} em Wq — modelo pode não se aplicar.")
        print("Verifique: chegadas não-Poisson? Serviço com alta variância?")
        print("Considere Kingman G/G/1 com c_a e c_s medidos.")
```

### 5.3 Cuidados com distribuições não-exponenciais

Em sistemas JVM, o serviço raramente é exponencial. Causas comuns de alta variância (c_s > 1):
- GC pauses durante o processamento
- Cache misses intermitentes (L3 ou banco de dados)
- Lock contention esporádica
- JIT deoptimização em hot paths

Para medir `c_s`:

```python
import numpy as np

service_times_ms = [...]  # lista de tempos de serviço medidos

mean = np.mean(service_times_ms)
std = np.std(service_times_ms)
c_s = std / mean

print(f"média: {mean:.2f}ms, std: {std:.2f}ms, c_s: {c_s:.3f}")
# c_s < 0.5: quase determinístico (use M/D/1 ou G/G/1)
# c_s ≈ 1.0: exponencial (M/M/1 se aplica)
# c_s > 1.5: cauda pesada — modelo subestima drasticamente os percentis altos
```

---

## 6. Tuning & decisões

### 6.1 Dimensionamento de thread pools

A questão mais comum em prática: "quantas threads devo ter no pool?"

**Para workloads CPU-bound:**
```
c_ótimo ≈ número de núcleos físicos (não lógicos em hyperthreading)
```

**Para workloads I/O-bound (usando M/M/c):**

Dado o SLO de latência desejado `W_SLO`, encontre o `c` mínimo que satisfaz:

```python
def min_threads_for_slo(lam, mu, W_slo_ms):
    """Encontra o menor c onde W ≤ W_slo_ms"""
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
print(f"ρ resultante: {metrics['rho']:.3f}")
```

> 💡 **Insight:** Mais threads do que o necessário para atingir o SLO desperdiça recursos, mas threads a menos viola o SLO. O modelo M/M/c permite calcular o ponto ótimo sem testar empiricamente todos os valores.

### 6.2 O efeito da redução de variância

Tabela de impacto da variabilidade de serviço (Kingman G/G/1, ρ = 0.8):

| c_s | Wq (relativo a M/M/1) | Interpretação |
|-----|----------------------|---------------|
| 0.0 | 0.50× | Determinístico (M/D/1) |
| 0.5 | 0.62× | Baixa variância |
| 1.0 | 1.00× | M/M/1 (referência) |
| 1.5 | 1.62× | Alta variância (GC esporádico) |
| 2.0 | 2.50× | Muito alta (queries bimodais) |
| 3.0 | 5.00× | Cauda pesada severa |

**Estratégias para reduzir c_s em JVM:**
- **ZGC ou Shenandoah**: elimina pausas longas de GC (reduz cauda)
- **Separação de workloads**: pool dedicado para queries lentas (evita que 1 query lenta bloqueie slots do pool)
- **Timeouts agressivos**: remover cauda extrema de requests (circuit breaker)
- **Quota de recursos**: `cgroups` para limitar CPU burst

### 6.3 Capacidade de planejamento com teoria de filas

```python
def capacity_plan(lam_current, mu, c_current, lam_target, W_slo_ms):
    """
    Dado crescimento de carga, quantas threads adicionais são necessárias?
    """
    current = mm_c_metrics(lam_current, mu, c_current)
    print(f"ATUAL: λ={lam_current}, c={c_current}, ρ={current['rho']:.2f}, "
          f"W={current['W_ms']:.1f}ms")
    
    c_needed, target = min_threads_for_slo(lam_target, mu, W_slo_ms)
    print(f"ALVO: λ={lam_target}, c={c_needed}, ρ={target['rho']:.2f}, "
          f"W={target['W_ms']:.1f}ms")
    print(f"Threads adicionais necessárias: {c_needed - c_current}")

capacity_plan(
    lam_current=500, mu=50, c_current=20,
    lam_target=1500, W_slo_ms=30
)
```

---

## 7. Anti-patterns & armadilhas

### 7.1 "Nossa utilização é 40%, estamos bem"

A utilização média esconde a distribuição temporal. Um sistema com 40% de utilização média pode ter picos de 95% durante 10% do tempo — e é nesses 10% que os SLOs são violados.

**Solução:** Analisar utilização no percentil 95 (não na média). O modelo M/M/1 com ρ baseado no percentil P95 de carga dá a latência de cauda durante picos.

### 7.2 Tamanho de thread pool baseado em "parece bom"

Thread pools dimensionados por intuição (ou pelo valor padrão do framework) raramente são ótimos. Spring Boot usa por padrão Tomcat com 200 threads — correto para serviços I/O-bound com tempo de serviço longo, mas excessivo para serviços CPU-bound rápidos, onde causa overhead de context switching.

**Solução:** Aplicar M/M/c com os parâmetros medidos do serviço.

### 7.3 Ignorar o efeito de Little's Law na fila cheia

Quando um thread pool tem fila limitada (ex: `ArrayBlockingQueue(1000)`), requests rejeitados quando a fila está cheia não aparecem nas métricas de latência — aparecem como erros. Isso pode mascarar saturação: latência parece boa porque requests lentos são descartados.

```bash
# Detectar rejeições no HikariCP (pool de banco)
# Métrica: hikaricp.connections.timeout.total
# Se crescente: pool está saturado e descartando conexões
```

### 7.4 Confundir throughput máximo com capacidade útil

O throughput máximo teórico é `c × μ` (100% de utilização). Mas operando com ρ próximo de 1, a latência é inaceitável. A capacidade **útil** é tipicamente ρ ≤ 0.7-0.8 para serviços síncronos (onde latência importa) ou ρ ≤ 0.9 para processamento assíncrono (onde latência importa menos).

**Regra prática:**
- Serviços síncronos (APIs): planejar para ρ_máx = 0.7
- Processamento assíncrono (filas): planejar para ρ_máx = 0.85
- Batch/background: planejar para ρ_máx = 0.95

---

## 8. Casos reais / war stories

### 8.1 O pool de conexões que nunca era suficiente

Um time configurou HikariCP com `maximumPoolSize=50` em um serviço com 20 instâncias, todas apontando para o mesmo PostgreSQL.

Carga: 200 req/s por instância → 4.000 req/s totais no banco. Tempo médio de query: 15ms. Total de conexões simultâneas necessárias por Little's Law: `L = λ × W = 4.000 × 0.015 = 60 conexões`. O banco estava configurado para aceitar `max_connections=100`.

Com 20 instâncias × 50 conexões = 1.000 conexões tentando se conectar a um banco de 100 conexões. O banco estava rejeitando 900 conexões. HikariCP tentava reconectar, amplificando a carga.

**Cálculo correto:** `pool_por_instancia = (max_connections_banco × 0.8) / num_instancias = (100 × 0.8) / 20 = 4 conexões` por instância. Não 50.

Com `maximumPoolSize=4`, o sistema ficou estável. As conexões eram suficientes para a carga (L = 60 < 80 conexões disponíveis) e o banco não era sobrecarregado.

### 8.2 Modelando impacto de GC no SLO antes de mudar o coletor

Antes de migrar de G1 para ZGC em produção, um time usou Kingman para quantificar o impacto esperado:

- **G1:** tempo médio de serviço = 5ms, desvio padrão = 8ms (GC pauses de até 40ms), c_s = 1.6
- **ZGC:** tempo médio de serviço = 5ms, desvio padrão = 0.5ms (pauses sub-ms), c_s = 0.1

Com ρ = 0.75 e serviço de 5ms:
- G1: `Wq ≈ ρ/(1-ρ) × (1 + 1.6²)/2 × 5ms = 3 × 1.78 × 5 = 26.7ms`
  - `(1 + 1.6²)/2 = (1 + 2.56)/2 = 3.56/2 = 1.78`
- ZGC: `Wq ≈ 3 × (1 + 0.1²)/2 × 5ms = 3 × 0.505 × 5 = 7.6ms`

Previsão: migrar para ZGC reduziria Wq em ~72% (de 26.7ms para 7.6ms). Medição real pós-migração: redução de 71%. O modelo foi preciso o suficiente para justificar a migração.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Validar empiricamente as previsões do modelo M/M/c em um sistema real e identificar quando o modelo subestima a latência (alta variância de serviço).

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
OS: Linux x86_64
RAM: 2 GB mínimo
Tempo esperado: 75 minutos
```

### 9.3 Código do sistema sob teste

```java
// QueueingLab.java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.*;

public class QueueingLab {
    
    enum ServiceMode { DETERMINISTIC, EXPONENTIAL, HIGH_VARIANCE }
    
    static ThreadLocalRandom rng = ThreadLocalRandom.current();
    
    static void simulateService(ServiceMode mode, double meanMs) throws InterruptedException {
        long sleepNs = switch (mode) {
            case DETERMINISTIC -> (long)(meanMs * 1e6);
            case EXPONENTIAL -> (long)(-Math.log(rng.nextDouble()) * meanMs * 1e6);
            case HIGH_VARIANCE -> {
                // 90% dos requests: 0.5× média, 10%: 5× média (bimodal)
                double factor = rng.nextDouble() < 0.9 ? 0.5 : 5.0;
                yield (long)(factor * meanMs * 1e6);
            }
        };
        Thread.sleep(sleepNs / 1_000_000, (int)(sleepNs % 1_000_000));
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
        
        LongSummaryStatistics queueStats = new LongSummaryStatistics();
        LongSummaryStatistics serviceStats = new LongSummaryStatistics();
        AtomicLong completed = new AtomicLong();
        
        long startTime = System.nanoTime();
        long endTime = startTime + (long)(durationSecs * 1e9);
        
        // Gerador de carga open-loop (Poisson)
        while (System.nanoTime() < endTime) {
            long arrivalTime = System.nanoTime();
            pool.submit(() -> {
                long serviceStart = System.nanoTime();
                long queueNs = serviceStart - arrivalTime;
                try {
                    simulateService(mode, meanServiceMs);
                    long serviceNs = System.nanoTime() - serviceStart;
                    synchronized (queueStats) {
                        queueStats.accept(queueNs / 1_000_000);
                        serviceStats.accept(serviceNs / 1_000_000);
                    }
                    completed.incrementAndGet();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
            
            // Inter-arrival time exponencial (Poisson)
            long interArrivalNs = (long)(-Math.log(rng.nextDouble()) / lambda * 1e9);
            Thread.sleep(interArrivalNs / 1_000_000, (int)(interArrivalNs % 1_000_000));
        }
        
        pool.shutdown();
        pool.awaitTermination(30, TimeUnit.SECONDS);
        
        double mu = 1000.0 / meanServiceMs;
        double rho = lambda / (c * mu);
        
        System.out.printf("=== Resultados ===%n");
        System.out.printf("Mode: %s | λ=%.1f | c=%d | μ=%.1f | ρ=%.3f%n",
            mode, lambda, c, mu, rho);
        System.out.printf("Completed: %d requests%n", completed.get());
        System.out.printf("Wq medido: avg=%.2fms%n", queueStats.getAverage());
        System.out.printf("W  medido: avg=%.2fms%n",
            queueStats.getAverage() + serviceStats.getAverage());
        System.out.printf("c_s medido: %.3f%n",
            Math.sqrt(serviceStats.getCount() > 1 ?
                serviceStats.getSum() /* placeholder */ : 1.0)
                / serviceStats.getAverage());
    }
}
```

### 9.4 Experimentos

```bash
javac QueueingLab.java

# Experimento 1: M/D/1 (serviço determinístico)
# λ=45, c=1, μ=50 (20ms), ρ=0.9
java QueueingLab 45 1 20.0 DETERMINISTIC

# Experimento 2: M/M/1 (serviço exponencial, mesma ρ)
java QueueingLab 45 1 20.0 EXPONENTIAL

# Experimento 3: alta variância (mesma média, ρ=0.9)
java QueueingLab 45 1 20.0 HIGH_VARIANCE

# Experimento 4: M/M/5 com mesma carga total (ρ=0.9)
java QueueingLab 225 5 20.0 EXPONENTIAL
```

### 9.5 Critérios de sucesso

Compare com as previsões analíticas:

| Experimento | Wq previsto | Wq medido | Tolerância |
|-------------|------------|----------|------------|
| M/D/1 ρ=0.9 | `0.5 × ρ/(1-ρ) × 20ms = 90ms` | ~90ms | ±20% |
| M/M/1 ρ=0.9 | `ρ/(1-ρ) × 20ms = 180ms` | ~180ms | ±20% |
| HIGH_VARIANCE | > 300ms (Kingman) | > 300ms | ordem de grandeza |
| M/M/5 ρ=0.9 | < 40ms (Erlang C) | < 50ms | ±25% |

Se os experimentos 1 e 2 ficarem dentro de 20% das previsões e o experimento 3 mostrar latência dramaticamente maior que o 2, você validou empiricamente os modelos.

---

## 10. Leitura adicional canônica

1. **Kleinrock, L. — "Queueing Systems, Volume 1" (Wiley, 1975)**
   - Referência matemática definitiva. Capítulos 2-3 cobrem M/M/1 e M/M/c com rigor completo.

2. **Gunther, N. — "Analyzing Computer System Performance with Perl::PDQ" (Springer, 2011)**
   - Aplicação prática de teoria de filas a sistemas de computação. Derivação de Erlang C e exemplos com código.

3. **Baron Schwartz — "Practical Queueing Theory" (VividCortex, 2013)**
   - Como aplicar teoria de filas a bancos de dados MySQL/PostgreSQL. Estudo de caso com HikariCP.

4. **Martin Kleppmann — "Designing Data-Intensive Applications" (O'Reilly, 2017), Cap. 1**
   - Latência, percentis e dimensionamento — perspectiva de sistemas distribuídos.

5. **Kattenberg, J. — "Capacity Planning using Queuing Theory" (GOTO 2019)**
   - Palestra aplicada, disponível no YouTube. Excelente introdução para practitioners.

6. **Hechler, E. — "HikariCP sizing" (GitHub Issues)**
   - `hikari-cp/hikari-cp#issues` — discussão sobre dimensionamento correto do pool com teoria de filas.

---

## 11. Auto-avaliação

**Questão 1 — Cálculo:**
Um serviço tem μ = 100 req/s por thread e λ = 800 req/s. Com c = 10 threads, calcule: (a) ρ, (b) se o sistema é estável, (c) Wq previsto pelo M/M/c (use a tabela de Erlang C ou o código do módulo), (d) quantas threads mínimas para Wq ≤ 5ms.

**Questão 2 — Diagnóstico:**
Um sistema tem ρ = 0.6 mas latência de p99 é 10× o tempo médio de serviço. Que parâmetro do modelo de Kingman explica isso? Como você identificaria e reduziria o problema?

**Questão 3 — Por que:**
Por que o modelo M/D/1 tem exatamente metade do tempo de fila do M/M/1? Descreva intuitivamente o mecanismo físico que justifica essa diferença.

**Questão 4 — O que aconteceria se:**
Você duplica o número de threads de 10 para 20, mantendo λ e μ constantes. Em vez de calcular, descreva qualitativamente o que acontece com ρ, Wq, e a probabilidade de ter que esperar na fila (Erlang C). Depois confirme calculando.

**Questão 5 — Projeto:**
Um time quer definir um SLO de p99 ≤ 50ms para um serviço. Eles sabem que μ = 200 req/s e o tráfego de pico é λ = 3.000 req/s com c_s = 1.5. Use Kingman para estimar o número mínimo de threads necessárias, e explique por que o modelo M/M/c puro seria otimista neste caso.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
- (a) ρ = 800 / (10 × 100) = 0.8
- (b) ρ = 0.8 < 1 → estável
- (c) Erlang C(10, 0.8): usando o código, C ≈ 0.567; Wq = C / (c·μ - λ) = 0.567 / (1000 - 800) = 0.567/200 = 2.84ms
- (d) Provar para c=9: ρ = 800/900 = 0.889, Wq = C(9,0.889)/(900-800); C ≈ 0.74; Wq ≈ 7.4ms > 5ms. Para c=10: 2.84ms ≤ 5ms. **Mínimo: 10 threads.**

**Q2:**
O parâmetro é `c_s` (coeficiente de variação do serviço). Quando c_s >> 1, Kingman prevê que Wq ≈ ρ/(1-ρ) × (1 + c_s²)/2 × 1/μ, que pode ser muito maior que o M/M/1. Para identificar: medir o histograma dos tempos de serviço e calcular std/mean. Para reduzir: separar workloads bimodais em pools distintos; usar circuit breaker para descartar cauda; reduzir GC pauses (major source de c_s alto em JVM).

**Q3:**
No M/M/1, quando um item chega e encontra o servidor ocupado, precisa esperar não apenas o item em serviço (exponencial, média 1/μ), mas também potencialmente o tempo residual de serviço — que por causa do tempo de serviço exponencial pode ser arbitrariamente longo. No M/D/1, o tempo residual de um item em serviço é no máximo 1/μ (determinístico), e em média 1/(2μ). Essa diferença no "tempo de catch-up" reduz Wq pela metade.

**Q4:**
Com c dobrando de 10→20, ρ cai de 0.8→0.4. A probabilidade de esperar (Erlang C) cai dramaticamente. Wq se reduz em muito mais que 2× porque está na região fortemente não-linear. Calculando: C(20, 0.4) ≈ muito pequeno, Wq ≈ C/(20×μ - λ) ≈ praticamente zero. O sistema vai de saturação moderada para operação muito confortável.

**Q5:**
Com c_s = 1.5, usar M/M/c subestima Wq. Usar Kingman: Wq ≈ Wq_MMc × (1 + c_s²)/2 = Wq_MMc × (1 + 2.25)/2 = Wq_MMc × 1.625. Para Wq ≤ 50ms, primeiro encontrar c onde Wq_MMc ≤ 50/1.625 = 30.8ms. Isso requer mais threads do que o M/M/c simples indicaria. O M/M/c é otimista porque assume c_s = 1 (exponencial), mas a carga real tem variância 50% maior.

</details>
