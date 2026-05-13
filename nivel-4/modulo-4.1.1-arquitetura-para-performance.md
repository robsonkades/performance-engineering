# Módulo 4.1.1 — Arquitetura para Performance: Design Orientado a Latência

## 1. Motivação

Um Staff Engineer não otimiza métodos — projeta sistemas onde o pior caso de latência é previsível e controlável desde a primeira linha de código. Otimizações tardias resolvem 20% dos problemas; decisões arquiteturais resolvem 80%.

As escolhas que mais impactam performance — modelo de comunicação (sync vs async), topologia de dados (co-localização vs distribuição), padrão de consistência (strong vs eventual) — são feitas em whiteboard antes que qualquer código seja escrito. E são difíceis de desfazer depois.

Este módulo ensina o framework mental de um Staff Engineer para tomar decisões arquiteturais com consequências de performance previsíveis.

---

## 2. Modelo Mental

```
FRAMEWORK: COST OF LATENCY POR CAMADA

  Operação                  Custo típico       Ordem de magnitude
  ─────────────────────────────────────────────────────────────
  L1 cache hit              0.5ns              1
  Branch misprediction      5ns                10
  L2 cache hit              7ns                14
  L3 cache hit              20ns               40
  Mutex lock/unlock         25ns               50
  Main memory (DRAM)        100ns              200
  System call (syscall)     400ns              800
  Network RTT (datacenter)  500µs              1.000.000
  Network RTT (WAN)         50ms               100.000.000
  HDD seek                  10ms               20.000.000
  SSD read                  100µs              200.000

Implication para arquitetura:
  Uma chamada de rede = 1.000 chamadas de função
  Uma query de banco = 1.000 acessos de memória
  → "Call a service" não é uma decisão trivial

P99 em sistemas distribuídos:
  1 serviço: P99 = P99_local
  10 serviços em série: P99 ≈ 10 × P99_local  (tail amplification!)
  10 serviços em paralelo: P99 = max(P99_1, ..., P99_10)  (tail exacerbation!)
```

---

## 3. Mecânica Interna

### 3.1 A Matemática da Composição de Latência

```python
# Tail latency em sistemas compostos

import numpy as np
from scipy import stats

def simulate_fanout_latency(base_p99_ms: float, n_services: int, n_calls: int = 100_000):
    """
    Simula a latência P99 de um sistema que faz N chamadas seriais/paralelas.
    Assume distribuição log-normal (típica para latências de serviço).
    """
    # Log-normal: P50=base_p99_ms/3, P99=base_p99_ms (aproximação)
    sigma = 1.0  # shape parameter log-normal
    mu = np.log(base_p99_ms / 3)  # P50 ≈ P99/3 para log-normal com sigma=1
    
    # Simula latências individuais
    samples = np.random.lognormal(mu, sigma, (n_calls, n_services))
    
    # Serial: soma de latências
    serial_latency = samples.sum(axis=1)
    
    # Parallel fan-out: máximo das latências (all-must-complete)
    parallel_latency = samples.max(axis=1)
    
    def p(data, percentile):
        return np.percentile(data, percentile)
    
    print(f"\nBase service: P50={base_p99_ms/3:.1f}ms, P99={base_p99_ms:.1f}ms")
    print(f"\n{n_services} services in SERIES:")
    print(f"  P50={p(serial_latency, 50):.1f}ms  P99={p(serial_latency, 99):.1f}ms  P99.9={p(serial_latency, 99.9):.1f}ms")
    print(f"  P99 amplification: {p(serial_latency, 99)/(base_p99_ms):.1f}× vs base P99")
    
    print(f"\n{n_services} services in PARALLEL (fan-out, all-must-complete):")
    print(f"  P50={p(parallel_latency, 50):.1f}ms  P99={p(parallel_latency, 99):.1f}ms  P99.9={p(parallel_latency, 99.9):.1f}ms")
    print(f"  P99 amplification: {p(parallel_latency, 99)/(base_p99_ms):.1f}× vs base P99")

simulate_fanout_latency(base_p99_ms=10, n_services=10)
simulate_fanout_latency(base_p99_ms=10, n_services=50)

# Output esperado:
# 10 services in SERIES:
#   P99 ≈ 40ms  (4× base P99)
# 10 services in PARALLEL:
#   P99 ≈ 30ms  (3× base P99) — pior que 1 serviço, mas melhor que série
```

### 3.2 Padrões Arquiteturais e Seus Trade-offs de Performance

```
PATTERN 1: SYNCHRONOUS REQUEST-RESPONSE

  Client ──→ Service A ──→ Service B ──→ DB
                      ←──          ←──
  
  Latência total = sum(cada hop)
  Amplificação de cauda = n_hops × P99_service
  
  BOM para:  operações transacionais, UX crítica, simplicidade
  RUIM para: alta concorrência, latência agregada alta
  
  Otimização: connection pools, circuit breakers, timeout hierarchy

PATTERN 2: ASYNC EVENT-DRIVEN

  Client ──→ Service A ──→ Queue ──→ Service B (async)
        ←── ack(immediate)
  
  Latência percebida = apenas Service A (enqueue)
  Throughput: desacoplado (B processa no seu ritmo)
  
  BOM para:  alta taxa de ingestão, workloads batch, eventual consistency
  RUIM para: operações que precisam de resposta imediata
  
  Otimização: batch size, consumer parallelism, partition strategy

PATTERN 3: READ-THROUGH CACHE

  Client ──→ Cache hit? ──YES──→ return
                  │NO
                  └────→ Service/DB ──→ populate cache ──→ return
  
  Latência hit path: µs (local cache) ou <1ms (Redis)
  Latência miss path: normal (cache miss = DB)
  
  BOM para:  dados frequentemente lidos, tolerância a eventual consistency
  RUIM para: dados altamente voláteis, dados por usuário (baixo hit rate)
  
  Otimização: TTL tuning, cache warming, stampede protection

PATTERN 4: CQRS (Command Query Responsibility Segregation)

  Write: Client ──→ Command Service ──→ Event Store
  Read:  Client ──→ Query Service ──→ Read Model (pre-computed)
  
  Read latência: mínima (pre-materialized views)
  Write latência: event store apenas
  
  BOM para:  alta taxa de leitura, queries complexas, escalabilidade
  RUIM para: sistemas simples, consistência forte necessária
```

### 3.3 Data Locality — O Princípio Mais Ignorado

```
Lei fundamental de performance distribuída:
  Mover dados é caro. Mover computação para os dados é barato.

Padrões de data locality:

1. CO-LOCATION: computação próxima dos dados
   - JVM no mesmo host que o banco (para leituras ultra-rápidas)
   - Sidecar caches (Redis local por pod)
   - In-process caches (Caffeine, EhCache)
   
2. DATA GRAVITY: dados se agregam onde são mais processados
   - Kafka Streams: processa onde o dado está (partições)
   - Flink: stateful processing com state colocalizado
   - Akka Sharding: actor + state no mesmo nó
   
3. ANTI-PATTERN: CHATTINESS
   Serviço A faz 50 chamadas a Serviço B para um único request
   → "N+1 query problem" em microserviços
   → Solução: batch APIs, GraphQL, BFF (Backend for Frontend)

4. COLD PATH vs HOT PATH
   Hot path (P99 crítico): cache, pre-computado, co-localizado
   Cold path (batch, admin): pode ir ao banco, pode ser lento
   
   Design explícito dos dois caminhos!
```

### 3.4 Timeout Hierarchy — Segurança em Sistemas Compostos

```java
// Timeout hierarchy: cada camada deve ter timeout menor que a exterior

public class TimeoutHierarchy {
    
    // Timeout do usuário/SLA: 2 segundos
    static final Duration USER_TIMEOUT = Duration.ofSeconds(2);
    
    // Service A timeout (deve ser < USER_TIMEOUT com margem):
    static final Duration SERVICE_A_TIMEOUT = Duration.ofMillis(1500);
    
    // Chamada downstream de A para B (deve ser < SERVICE_A_TIMEOUT):
    static final Duration SERVICE_B_TIMEOUT = Duration.ofMillis(800);
    
    // Query de banco (deve ser < SERVICE_B_TIMEOUT):
    static final Duration DB_QUERY_TIMEOUT = Duration.ofMillis(300);
    
    // REGRA: timeout[n] < timeout[n-1] × 0.6
    // (deixa margem para retries e overhead)
    
    // ANTI-PATTERN: todos os timeouts iguais (30 segundos padrão!)
    // Se A, B, C e D tem timeout de 30s em série = 120s possíveis
    // Usuário espera 120s antes de ver erro → péssima UX
}
```

---

## 4. Observar

### 4.1 Mapeamento de Latência em Sistema Existente

```bash
# Ferramentas para mapear a "latency budget" de um sistema:

# 1. Distributed trace analysis (Jaeger/Tempo)
# Exportar traces do P99 e analisar:
# Qual hop consome mais tempo? Qual é o gargalo?

# 2. Service dependency graph com latência
# Exemplo com Prometheus + PromQL:
histogram_quantile(0.99, 
  sum(rate(http_server_duration_seconds_bucket[5m])) by (le, service, upstream))

# 3. Identificar "tail amplifiers" (serviços com alta variância)
histogram_quantile(0.999, ...) / histogram_quantile(0.50, ...)
# Alto ratio P99.9/P50 = alta variância = amplificador de cauda

# 4. Dependency map topológico
# Serviços no "hot path" (todo request passa por eles) vs "cold path"
# Hot path: otimize agressivamente
# Cold path: otimize quando necessário
```

### 4.2 Latency Budget Document

```markdown
# Exemplo: Latency Budget para /api/checkout

## SLO Target
- P50: < 100ms
- P99: < 500ms
- P99.9: < 2000ms

## Budget Allocation

| Serviço/Operação    | Budget P50 | Budget P99 | Atual P50 | Atual P99 | Status |
|---------------------|------------|------------|-----------|-----------|--------|
| Auth validation     | 5ms        | 20ms       | 3ms       | 15ms      | ✓      |
| Product catalog     | 10ms       | 50ms       | 8ms       | 45ms      | ✓      |
| Inventory check     | 15ms       | 80ms       | 12ms      | 120ms     | ⚠️     |
| Price calculation   | 20ms       | 100ms      | 18ms      | 95ms      | ✓      |
| Cart validation     | 10ms       | 50ms       | 9ms       | 48ms      | ✓      |
| Order creation (DB) | 20ms       | 100ms      | 22ms      | 180ms     | ❌     |
| Event publish       | 5ms        | 30ms       | 4ms       | 25ms      | ✓      |
| **Total serial**    | **85ms**   | **430ms**  | **76ms**  | **528ms** | ⚠️     |

## Action Items
1. Inventory check P99: 120ms vs budget 80ms → cache de disponibilidade
2. Order creation P99: 180ms vs budget 100ms → write-ahead log, async confirmation
```

---

## 5. Medir

### 5.1 Latency Budget Calculator

```python
#!/usr/bin/env python3
# latency_budget.py
# Calcula e valida latency budgets para sistemas compostos

from dataclasses import dataclass, field
from typing import List, Optional
import math

@dataclass
class ServiceCall:
    name: str
    p50_ms: float
    p99_ms: float
    p999_ms: float
    is_parallel_group: bool = False  # True se em paralelo com outros
    
    @property
    def variability_ratio(self) -> float:
        return self.p999_ms / self.p50_ms if self.p50_ms > 0 else 0

@dataclass 
class LatencyBudget:
    name: str
    slo_p50_ms: float
    slo_p99_ms: float
    slo_p999_ms: float
    services: List[ServiceCall] = field(default_factory=list)
    
    def add_service(self, service: ServiceCall):
        self.services.append(service)
    
    def analyze(self):
        print(f"\n{'='*60}")
        print(f"Latency Budget Analysis: {self.name}")
        print(f"{'='*60}")
        print(f"SLO: P50={self.slo_p50_ms}ms, P99={self.slo_p99_ms}ms, P99.9={self.slo_p999_ms}ms\n")
        
        # Agrupa por paralelo/serial
        # Simplificação: trata todos como serial para análise conservadora
        total_p50 = sum(s.p50_ms for s in self.services)
        total_p99 = sum(s.p99_ms for s in self.services)
        total_p999 = sum(s.p999_ms for s in self.services)
        
        print(f"{'Service':<25} {'P50':>8} {'P99':>8} {'P99.9':>8} {'VarRatio':>10} {'Status':>8}")
        print(f"{'-'*70}")
        
        for s in self.services:
            status = "✓" if s.p99_ms <= (self.slo_p99_ms / len(self.services) * 1.5) else "⚠️"
            print(f"{s.name:<25} {s.p50_ms:>7.1f}ms {s.p99_ms:>7.1f}ms {s.p999_ms:>7.1f}ms "
                  f"{s.variability_ratio:>9.1f}× {status:>8}")
        
        print(f"{'-'*70}")
        print(f"{'Total (serial est.)':<25} {total_p50:>7.1f}ms {total_p99:>7.1f}ms {total_p999:>7.1f}ms")
        
        print(f"\nSLO Compliance:")
        print(f"  P50:  {total_p50:.1f}ms vs {self.slo_p50_ms}ms → {'✓ OK' if total_p50 <= self.slo_p50_ms else '❌ VIOLATION'}")
        print(f"  P99:  {total_p99:.1f}ms vs {self.slo_p99_ms}ms → {'✓ OK' if total_p99 <= self.slo_p99_ms else '❌ VIOLATION'}")
        print(f"  P99.9:{total_p999:.1f}ms vs {self.slo_p999_ms}ms → {'✓ OK' if total_p999 <= self.slo_p999_ms else '❌ VIOLATION'}")
        
        # Identifica high-variability services
        high_var = [s for s in self.services if s.variability_ratio > 5]
        if high_var:
            print(f"\n⚠️  High-variability services (P99.9/P50 > 5×) — tail amplifiers:")
            for s in high_var:
                print(f"  {s.name}: {s.variability_ratio:.1f}× → candidate for hedging or caching")
        
        # Budget recommendations
        print(f"\nBudget recommendations per service (P99 budget / N services):")
        budget_each = self.slo_p99_ms / len(self.services)
        for s in self.services:
            if s.p99_ms > budget_each * 1.5:
                headroom = s.p99_ms - budget_each
                print(f"  {s.name}: needs {headroom:.0f}ms reduction (current {s.p99_ms:.0f}ms, budget {budget_each:.0f}ms)")

# Exemplo de uso:
budget = LatencyBudget("API Checkout", slo_p50_ms=100, slo_p99_ms=500, slo_p999_ms=2000)
budget.add_service(ServiceCall("auth-validation",    p50_ms=3,   p99_ms=15,  p999_ms=50))
budget.add_service(ServiceCall("product-catalog",    p50_ms=8,   p99_ms=45,  p999_ms=200))
budget.add_service(ServiceCall("inventory-check",    p50_ms=12,  p99_ms=120, p999_ms=800))
budget.add_service(ServiceCall("price-calculation",  p50_ms=18,  p99_ms=95,  p999_ms=300))
budget.add_service(ServiceCall("order-creation-db",  p50_ms=22,  p99_ms=180, p999_ms=900))
budget.add_service(ServiceCall("event-publish",      p50_ms=4,   p99_ms=25,  p999_ms=100))

budget.analyze()
```

---

## 6. Tuning

### 6.1 Hedging — Redução de Cauda com Duplicação

```java
// Hedging: envia request duplicado após timeout parcial
// Se o primeiro demora mais que threshold, envia segundo
// Usa o que responder primeiro, cancela o outro

public class HedgedClient {
    
    private final HttpClient httpClient;
    private final Duration hedgeAfter;
    
    public HedgedClient(Duration hedgeAfter) {
        this.httpClient = HttpClient.newHttpClient();
        this.hedgeAfter = hedgeAfter;
    }
    
    public <T> CompletableFuture<T> hedgedGet(URI uri, Class<T> responseType) {
        // Primeiro request
        CompletableFuture<T> first = sendRequest(uri, responseType);
        
        // Agenda hedge após threshold
        CompletableFuture<T> hedged = first.completeOnTimeout(null, 
            hedgeAfter.toMillis(), TimeUnit.MILLISECONDS)
            .thenCompose(result -> {
                if (result != null) return CompletableFuture.completedFuture(result);
                // Primeiro não respondeu → hedge
                return CompletableFuture.anyOf(first, sendRequest(uri, responseType))
                    .thenApply(r -> (T) r);
            });
        
        return hedged;
    }
    
    private <T> CompletableFuture<T> sendRequest(URI uri, Class<T> type) {
        return httpClient.sendAsync(
            HttpRequest.newBuilder(uri).build(),
            HttpResponse.BodyHandlers.ofString()
        ).thenApply(response -> parseResponse(response.body(), type));
    }
    
    private <T> T parseResponse(String body, Class<T> type) { return null; }
    
    // Efeito do hedging:
    // Sem hedging: P99 = 200ms (serviços lentos)
    // Com hedging após 50ms: P99 = 55ms (apenas 5ms overhead sobre 50ms threshold)
    // Custo: ~1% de requests duplicados (os que excedem 50ms)
}
```

### 6.2 Circuit Breaker e Bulkhead

```java
// Circuit Breaker: proteção contra cascade failures
// Bulkhead: isolamento de recursos por funcionalidade

// Resilience4j configuration (Spring Boot)
@Configuration
public class ResilienceConfig {
    
    @Bean
    public CircuitBreakerConfig inventoryCircuitBreaker() {
        return CircuitBreakerConfig.custom()
            .failureRateThreshold(50)           // abre se >50% de falhas
            .waitDurationInOpenState(Duration.ofSeconds(10))
            .slidingWindowSize(10)              // avalia últimas 10 chamadas
            .slowCallRateThreshold(80)          // considera "falha" se >80% de slow calls
            .slowCallDurationThreshold(Duration.ofMillis(200))  // slow = >200ms
            .permittedNumberOfCallsInHalfOpenState(3)
            .build();
    }
    
    @Bean
    public BulkheadConfig inventoryBulkhead() {
        return BulkheadConfig.custom()
            .maxConcurrentCalls(20)            // máx 20 chamadas simultâneas ao inventory
            .maxWaitDuration(Duration.ofMillis(100))  // espera até 100ms por slot
            .build();
        // Se inventory estiver lento, apenas 20 threads ficam presas
        // Resto do sistema continua funcionando
    }
}
```

---

## 7. Anti-Patterns

### 7.1 Optimistic Architecture — "Vai funcionar rápido"

```
Anti-pattern: assumir que serviços downstream serão rápidos
  "O banco responde em 5ms normalmente"
  → Sem considerar P99, carga, GC pauses do serviço downstream
  
Consequência: sistema funciona em staging (baixa carga)
              falha em produção (alta carga, tail latency explode)

Correto: design para o P99 do worst case, não para o happy path
  Perguntas a fazer em design:
  - Qual o P99 do serviço X sob 2× carga esperada?
  - O que acontece se o serviço X demora 10× mais?
  - Qual o comportamento com 0% de taxa de sucesso?
```

### 7.2 Cascading Timeouts Identicos

```
Anti-pattern: todos os serviços com timeout de 30 segundos
  A ──30s──→ B ──30s──→ C ──30s──→ DB

  Se DB fica lento: A espera 90s antes de falhar
  Usuário vê "pensando..." por 90 segundos → abandona

Correto: timeout hierarchy
  A ──1.5s──→ B ──800ms──→ C ──300ms──→ DB
  Usuário vê resposta de erro em 1.5s no pior caso
```

### 7.3 Chatty Interfaces (N+1 em Microserviços)

```java
// RUIM: N+1 requests para carregar carrinho
List<String> productIds = cart.getProductIds(); // ["P1", "P2", "P3"...]
List<Product> products = new ArrayList<>();
for (String id : productIds) {
    products.add(productService.getProduct(id)); // N chamadas HTTP!
}

// BOM: batch API
List<Product> products = productService.getProducts(cart.getProductIds()); // 1 chamada
```

---

## 8. War Stories

### 8.1 O Sistema que Melhorou 10× Sem Mudar Código

**Contexto:** E-commerce com P99 de 3 segundos. Engenheiros passaram meses otimizando queries individuais, JVM tuning, caches. Melhorias marginais.

**Análise arquitetural (Staff Engineer chegou):**

```
Fluxo atual:
  API ──→ Auth ──→ Catalog ──→ Inventory ──→ Pricing ──→ Recommendations ──→ Response
         serial         serial       serial       serial           serial
         
Timing:  80ms    120ms    200ms    150ms    300ms  ← total: ~850ms

Inventário e Recomendações não dependem um do outro!
Auth não precisa terminar antes de Catalog começar (apenas precisa de userId)
```

**Refactoring arquitetural:**
```
API ──→ Auth ──→ (Catalog + Inventory + Pricing) [paralelo] ──→ Recommendations ──→ Response
                 ────────────── max(120ms, 200ms, 150ms) = 200ms ──────────────
Total: 80ms + 200ms + 300ms = 580ms  
```

**Com cache de Recommendations (resultado não muda a cada request):**
```
Total: 80ms + 200ms + 5ms = 285ms
```

**Resultado:** 850ms → 285ms (3× melhora) sem mudar código de negócio. Apenas paralelização + cache.

### 8.2 O Serviço de Inventário que Derrubava o Checkout

**Contexto:** Black Friday. Serviço de inventory sob carga ficava lento (P99: 2s). Checkout dependia do inventory → checkout P99: 4s (com overhead). Conversão de vendas caiu 40%.

**Root cause arquitetural:** Checkout bloqueava em inventory para cada item do carrinho (N+1 pattern + sem circuit breaker).

**Fix arquitetural imediato (sem redesign completo):**
1. Circuit breaker no inventory client (abre após 30% de slowcalls > 500ms)
2. Fallback: retorna "em estoque" com flag `availability_uncertain=true`
3. Frontend: mostra aviso "disponibilidade sujeita a confirmação" quando flag ativo
4. Post-purchase: verifica inventário real de forma assíncrona

**Resultado:** Inventory lento → checkout continua com latência normal. 3% de pedidos com item indisponível (cancelados pós-compra), mas 97% de conversão mantida.

---

## 9. Lab Prático

```bash
# Exercício 1: Mapeie a latency budget de um sistema que você conhece
# Preencha o template:
# - Quais são os 5-10 serviços/operações no hot path?
# - Qual é o P99 atual de cada um?
# - Qual deveria ser o budget de cada um dado o SLO total?
# - Quais estão acima do budget?

# Exercício 2: Identifique oportunidades de paralelização
# Liste operações no hot path que são independentes entre si
# Calcule o ganho teórico se paralelizadas

# Exercício 3: Run latency_budget.py com dados do seu sistema
python3 latency_budget.py

# Exercício 4: Design um plano de mitigação para o serviço com mais variância
# (maior ratio P99.9/P50)
# Opções: cache, hedging, circuit breaker, redesign
```

---

## 10. Leitura Canônica

- **Peter Bailis et al. — "Quantifying Eventual Consistency"** (VLDB 2012)
- **Jeff Dean & Luiz André Barroso — "The Tail at Scale"** (CACM 2013) — **leitura obrigatória**
- **Martin Fowler — "Patterns of Enterprise Application Architecture"** — fundamentos de padrões
- **Brendan Burns — "Designing Distributed Systems"** — padrões para sistemas distribuídos
- **Sam Newman — "Building Microservices"** — Chapter on Performance
- **Google SRE Book — Chapter 3: Embracing Risk** — SLO engineering

---

## 11. Auto-Avaliação

1. Por que P99 de um sistema com 10 serviços em série é muito pior que P99 de 1 serviço?
2. O que é "data gravity" e como ela orienta decisões de arquitetura?
3. Por que timeouts idênticos em camadas aninhadas são perigosos?
4. O que é hedging e em qual scenario ele melhora P99 sem aumentar carga média?
5. Como circuit breaker e bulkhead diferem em seu mecanismo de proteção?

<details>
<summary>Gabarito</summary>

1. P99 de sistema em série ≈ soma dos P99 individuais. Se cada serviço tem P99=50ms, 10 em série têm P99≈500ms — mesmo que a maioria das chamadas individuais seja muito mais rápida. O "worst case" de cada serviço se combina: num request que é P99 do sistema, cada serviço pode estar (em média) num percentil médio alto, e ocasionalmente um ou dois deles estão no P99 individual. A soma de distribuições de cauda pesada amplifica a cauda.

2. Data gravity: dados "puxam" processamento para perto de si. Serviços que precisam de grandes volumes de dados preferem processar próximos ao storage (co-localização). Em arquitetura, data gravity orienta: onde fica o compute (próximo ao dado, não o contrário); qual tecnologia usar (Kafka Streams processa co-localizado com partições; Flink tem state colocalizado com processamento); como particionar (dados de um tenant no mesmo shard para evitar cross-shard queries).

3. Com timeouts iguais em camadas aninhadas (ex: todos com 30s), o tempo máximo de espera do usuário é N × 30s (onde N = número de camadas). Uma falha lenta no serviço mais interno propaga por toda a hierarquia antes de qualquer camada exterior fazer timeout. Além disso, recursos ficam presos esperando em cada camada, amplificando o impacto de uma falha. Timeout hierarchy garante que a camada mais próxima do usuário sempre faça timeout primeiro, limitando a experiência ruim.

4. Hedging: após enviar o request original e esperar um threshold (ex: P90 esperado), envia um segundo request idêntico em paralelo. O resultado do que responder primeiro é usado, o outro é cancelado. Melhora P99 porque requests que normalmente seriam P99 (lentos) recebem uma "segunda chance" — o segundo request pode ir para um servidor diferente ou ser processado em momento diferente, frequentemente completando mais rápido. A carga extra é mínima: apenas os ~10% de requests mais lentos geram um segundo request, então a carga adicional é ≤10% em steady state.

5. **Circuit Breaker**: monitora a taxa de falhas/slowness de um serviço downstream. Quando a taxa ultrapassa threshold, "abre o circuito" — chamadas subsequentes falham imediatamente (fast fail) sem tentar contatar o serviço lento. Protege contra cascade failures: se B está lento, A falha rápido em vez de bloquear threads esperando. **Bulkhead**: limita o número de chamadas simultâneas a um serviço. Se o serviço B fica lento, no máximo N threads ficam presas esperando — o resto do sistema continua funcionando normalmente. O bulkhead previne que um serviço lento consuma todos os recursos do sistema.

</details>
