# Módulo 4.7.3 — Capstone: Arquitetura de um Sistema de Alta Performance End-to-End

## 1. Objetivos de Aprendizagem

Ao concluir este módulo (e o Nível 4 completo), você será capaz de:

- Desenhar uma arquitetura de alta performance do zero, justificando cada decisão técnica
- Integrar todos os padrões e ferramentas do Nível 4 em um sistema coeso
- Conduzir o ciclo completo: requisitos de performance → SLOs → implementação → validação
- Identificar trade-offs arquiteturais e comunicar decisões para stakeholders
- Liderar uma equipe de performance engineering usando o processo completo

**Pré-requisitos:** Todos os 20 módulos anteriores do Nível 4 (este é o capstone)

---

## 2. O Sistema: Plataforma de Processamento de Pedidos em Tempo Real

### Especificação do Problema

Você é o Staff Engineer responsável pela plataforma de processamento de pedidos de um e-commerce de alto volume:

```
CONTEXTO DO NEGÓCIO:
  - 50 milhões de usuários ativos
  - Pico: Black Friday — 200.000 pedidos/hora (55 pedidos/segundo)
  - Valor médio por pedido: R$ 350
  - SLA contratual: 99.9% disponibilidade, P99 < 500ms para checkout
  - Penalidade por SLA breach: R$ 500k/hora (!) 

PROBLEMAS ATUAIS (sistema legado):
  - Monolito em Java 11, ~8 anos de débito técnico
  - P99 de checkout: 2.3 segundos (SLA: 500ms)
  - Disponibilidade: 99.1% (meta: 99.9%)
  - Black Friday 2024: sistema ficou fora 2h (perda: R$ 1M)
  - Pool de banco de dados esgotado em pico
  - GC pauses de 800ms frequentes
  - Threads bloqueando em I/O síncrono

REQUISITOS DA NOVA PLATAFORMA:
  - P50 checkout: < 50ms
  - P99 checkout: < 500ms
  - P99.9 checkout: < 2000ms
  - Disponibilidade: 99.95% (permitindo 4.3h downtime/ano)
  - Throughput: 500 pedidos/segundo em pico (2.5x headroom)
  - Graceful degradation: funcionar a 30% se dependências falharem
```

---

## 3. Arquitetura: Decisões Técnicas com Justificativas

### 3.1 Visão Geral da Arquitetura

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         PLATAFORMA DE PEDIDOS v2                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌──────────────┐   ┌──────────────────────────────────────────────────┐   │
│  │   Clientes   │   │              API Gateway (Envoy)                  │   │
│  │ (Mobile/Web) │──▶│  Rate Limiting │ Auth │ TLS Termination │ Routing│   │
│  └──────────────┘   └────────────────────┬─────────────────────────────┘   │
│                                           │                                   │
│                         ┌─────────────────┼──────────────────┐               │
│                         │                 │                  │               │
│                    ┌────▼────┐      ┌────▼────┐      ┌─────▼────┐          │
│                    │Checkout │      │Inventory│      │ Payment  │          │
│                    │Service  │      │ Service │      │ Service  │          │
│                    │(Virtual │      │(Virtual │      │ (Virtual │          │
│                    │Threads) │      │Threads) │      │ Threads) │          │
│                    └────┬────┘      └────┬────┘      └─────┬────┘          │
│                         │                │                  │               │
│              ┌──────────┼────────────────┼──────────────────┤               │
│              │          │                │                  │               │
│         ┌────▼───┐ ┌────▼────┐    ┌─────▼────┐    ┌──────▼────┐          │
│         │ Redis  │ │Postgres │    │  Kafka   │    │  External │          │
│         │Cluster │ │ Primary │    │ Cluster  │    │  Payment  │          │
│         │(L2     │ │+ Read   │    │(events)  │    │  Gateway  │          │
│         │ Cache) │ │ Replica │    │          │    │           │          │
│         └────────┘ └─────────┘    └──────────┘    └───────────┘          │
│                                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────────────────────┐  │
│  │Prometheus│  │ Grafana  │  │  Jaeger  │  │  OTel Collector (sidecar)  │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────────────────────┘  │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Decisões Técnicas com Trade-offs

```
DECISÃO 1: Java 21 com Virtual Threads
  ESCOLHA:  Executors.newVirtualThreadPerTaskExecutor() para todo I/O
            (Virtual Threads não requerem flags JVM — habilitados via API)
  MOTIVO:   Checkout é I/O-bound (Redis + Postgres + Payment Gateway)
            Virtual Threads: 500 threads = 500 carrier threads falsos.
            Virtual Threads: 500k concurrent ops com ~50 carrier threads.
  TRADE-OFF: Pinning em libs legadas (Jedis → Lettuce, JDBC → R2DBC)
  ALTERNATIVA DESCARTADA: Reactive (Reactor) — complexidade acidental alta

DECISÃO 2: Multi-layer cache (Caffeine L1 + Redis L2)
  ESCOLHA:  Caffeine (64MB, TTL 30s) + Redis Cluster (TTL 5min)
  MOTIVO:   Catálogo de produtos muda raramente (< 1x/hora)
            L1 hit: ~200μs | L2 hit: ~2ms | DB miss: ~20ms
            Cache hit rate alvo: 90% L1 + 9% L2 + 1% DB
  TRADE-OFF: Invalidação mais complexa (pub/sub no Redis)
  IMPACTO:  Reduz carga do Postgres em ~99% (100k→1k queries/min)

DECISÃO 3: Postgres com Read Replica + Connection Pool via PgBouncer
  ESCOLHA:  1 Primary (writes) + 2 Replicas (reads) + PgBouncer
  MOTIVO:   70% das queries são reads (status de pedido, catálogo)
            PgBouncer: transaction mode (pool de 20 conns → 2000 app threads)
  FÓRMULA HikariCP: L=λW → 200 req/s × 0.02s avg = 4 conn steady state
            Pool sizing: 4 × 2 (safety) = 8 conn primary, 16 conn replicas
  TRADE-OFF: Replication lag (~5ms) aceito para reads não-críticos

DECISÃO 4: Kafka para eventos assíncronos pós-checkout
  ESCOLHA:  Kafka para: notificações, inventory deduction, analytics
  MOTIVO:   Checkout NÃO pode esperar notificação (latência)
            Separar o caminho crítico do processamento downstream
  PADRÃO:   Checkout = transação síncrona + publish assíncrono
  TRADE-OFF: Eventual consistency para inventory (compensação se overselling)

DECISÃO 5: ZGC para latência P99
  ESCOLHA:  ZGC com pausas sub-milisegundo
  MOTIVO:   G1GC com heap de 4GB → pausas de 50-200ms em pico
            ZGC: pausas < 1ms independente do tamanho do heap
  FLAGS:    -XX:+UseZGC -XX:+ZGenerational -Xmx4g -Xms4g
  TRADE-OFF: 10-15% throughput menor que G1GC (aceito para latência)
```

---

## 4. Implementação: Caminho Crítico do Checkout

```java
// CheckoutOrchestrator.java — caminho crítico, 100% não-bloqueante

import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicReference;

@Service
public class CheckoutOrchestrator {

    private final InventoryService inventoryService;
    private final PricingService pricingService;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;
    private final MeterRegistry meterRegistry;

    // Semaphore para limitar concorrência no caminho crítico
    // Previne overload: max 1000 checkouts simultâneos por instância
    private final Semaphore checkoutSemaphore = new Semaphore(1000);

    public CheckoutResult checkout(CheckoutRequest request) {
        // Timer para SLO — budget total de 500ms
        long startNs = System.nanoTime();
        Timer.Sample sample = Timer.start(meterRegistry);

        // Fase 1: Validação (inline, sem I/O — < 1ms)
        validateRequest(request);

        // Controle de concorrência
        if (!checkoutSemaphore.tryAcquire(100, TimeUnit.MILLISECONDS)) {
            meterRegistry.counter("checkout.rejected", "reason", "semaphore").increment();
            throw new ServiceUnavailableException("Sistema temporariamente sobrecarregado");
        }

        try {
            return executeCheckout(request, startNs);
        } finally {
            checkoutSemaphore.release();
            sample.stop(meterRegistry.timer("checkout.duration",
                "result", "completed"));
        }
    }

    private CheckoutResult executeCheckout(CheckoutRequest request, long startNs) {
        // Fase 2: Enriquecimento paralelo (< 50ms target)
        // StructuredTaskScope garante cancelamento e propagação de erro
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

            // Subtask 1: Verificar inventário (cache L1/L2 → DB)
            StructuredTaskScope.Subtask<InventoryStatus> inventoryTask =
                scope.fork(() -> inventoryService.checkAvailability(request.items()));

            // Subtask 2: Calcular preço final (promoções, cupons — geralmente em cache)
            StructuredTaskScope.Subtask<PricingSummary> pricingTask =
                scope.fork(() -> pricingService.calculateTotal(request));

            // Aguardar ambos com timeout de 100ms para a fase de enriquecimento
            scope.joinUntil(Instant.now().plusMillis(100));
            scope.throwIfFailed();

            InventoryStatus inventory = inventoryTask.get();
            PricingSummary pricing = pricingTask.get();

            logLatency("enrichment", startNs);  // ← deve ser < 50ms

            // Fase 3: Reserva de inventário (otimistic locking no Postgres)
            // Budget restante: 500ms total - enriquecimento (50ms) - payment (300ms) = 150ms
            OrderReservation reservation = orderRepository.reserveWithOptimisticLock(
                request, inventory, pricing
            );

            logLatency("reservation", startNs);  // ← deve ser < 200ms total

            // Fase 4: Processamento de pagamento (gateway externo — parte mais lenta)
            // Circuit breaker ativo para isolar falhas do gateway
            PaymentResult payment = paymentGateway.process(
                PaymentRequest.from(reservation, pricing)
            );

            logLatency("payment", startNs);  // ← deve ser < 450ms total

            // Fase 5: Confirmar pedido e publicar eventos assíncronos
            Order order = orderRepository.confirm(reservation, payment);

            // Publish assíncrono — NÃO bloqueia o checkout
            eventPublisher.publishAsync(new OrderCreatedEvent(order));
            eventPublisher.publishAsync(new InventoryDeductedEvent(order.items()));
            eventPublisher.publishAsync(new NotificationEvent(order));

            logLatency("completed", startNs);   // ← deve ser < 500ms total

            return CheckoutResult.success(order);

        } catch (InventoryUnavailableException e) {
            meterRegistry.counter("checkout.failed", "reason", "inventory").increment();
            return CheckoutResult.failure("Item indisponível: " + e.getMessage());
        } catch (PaymentFailedException e) {
            meterRegistry.counter("checkout.failed", "reason", "payment").increment();
            orderRepository.cancelReservation(e.getReservationId());
            return CheckoutResult.failure("Pagamento recusado: " + e.getReason());
        } catch (TimeoutException e) {
            meterRegistry.counter("checkout.failed", "reason", "timeout").increment();
            throw new ServiceUnavailableException("Timeout no processamento");
        } catch (Exception e) {
            meterRegistry.counter("checkout.failed", "reason", "unexpected").increment();
            throw e;
        }
    }

    private void logLatency(String phase, long startNs) {
        long elapsedMs = (System.nanoTime() - startNs) / 1_000_000;
        meterRegistry.gauge("checkout.phase.elapsed_ms",
            Tags.of("phase", phase), elapsedMs);

        // Log estruturado para correlação com traces
        if (elapsedMs > 200) {
            log.warn("checkout phase={} elapsed={}ms — above budget", phase, elapsedMs);
        }
    }

    private void validateRequest(CheckoutRequest request) {
        if (request.items() == null || request.items().isEmpty()) {
            throw new ValidationException("Carrinho vazio");
        }
        if (request.items().size() > 100) {
            throw new ValidationException("Máximo 100 itens por pedido");
        }
        if (request.userId() == null || request.userId().isBlank()) {
            throw new ValidationException("userId obrigatório");
        }
    }
}
```

### 4.1 Inventory Service com Cache Multi-Layer

```java
// InventoryService.java — integração cache L1 (Caffeine) + L2 (Redis)

@Service
public class InventoryService {

    // L1: Caffeine — dados de inventário em memória local (64 MB)
    private final Cache<String, Integer> localCache = Caffeine.newBuilder()
        .maximumSize(100_000)
        .expireAfterWrite(Duration.ofSeconds(30))
        .recordStats()
        .build();

    private final RedissonClient redisson;
    private final InventoryRepository repository;
    private final MeterRegistry meterRegistry;

    public InventoryStatus checkAvailability(List<OrderItem> items) {
        List<InventoryCheck> checks = items.stream()
            .map(item -> checkSingleItem(item.productId(), item.quantity()))
            .toList();

        boolean allAvailable = checks.stream().allMatch(InventoryCheck::available);
        return new InventoryStatus(allAvailable, checks);
    }

    private InventoryCheck checkSingleItem(String productId, int requestedQty) {
        // Try L1
        Integer l1Stock = localCache.getIfPresent(productId);
        if (l1Stock != null) {
            meterRegistry.counter("inventory.cache.hit", "layer", "L1").increment();
            return new InventoryCheck(productId, requestedQty, l1Stock >= requestedQty, l1Stock);
        }

        // Try L2 (Redis)
        RBucket<Integer> redisBucket = redisson.getBucket("inventory:" + productId);
        Integer l2Stock = redisBucket.get();
        if (l2Stock != null) {
            meterRegistry.counter("inventory.cache.hit", "layer", "L2").increment();
            localCache.put(productId, l2Stock);  // Populate L1
            return new InventoryCheck(productId, requestedQty, l2Stock >= requestedQty, l2Stock);
        }

        // Cache miss — Database
        meterRegistry.counter("inventory.cache.miss").increment();
        int dbStock = repository.getAvailableStock(productId);

        // Populate both caches
        localCache.put(productId, dbStock);
        redisBucket.set(dbStock, Duration.ofMinutes(5));

        return new InventoryCheck(productId, requestedQty, dbStock >= requestedQty, dbStock);
    }

    // Invalidação em cascata quando estoque muda
    @EventListener
    public void onInventoryUpdated(InventoryUpdatedEvent event) {
        String productId = event.productId();

        // Remover de L1 localmente
        localCache.invalidate(productId);

        // Publicar invalidação para todos os pods via Redis pub/sub
        redisson.getTopic("inventory-invalidation").publish(productId);

        // Remover de L2
        redisson.getBucket("inventory:" + productId).delete();
    }

    @PostConstruct
    public void subscribeToInvalidations() {
        // Cada pod escuta invalidações de outros pods
        redisson.getTopic("inventory-invalidation").addListener(String.class,
            (channel, productId) -> localCache.invalidate(productId));
    }
}
```

---

## 5. SLOs e Error Budget

### 5.1 Definição Formal de SLOs

```yaml
# slos.yml — definição formal dos SLOs do sistema

slos:
  checkout_availability:
    description: "Checkout retorna 2xx ou 5xx esperado (não timeout ou crash)"
    sli: |
      rate(http_server_requests_total{endpoint="/checkout", status!~"5..|timeout"}[5m])
      /
      rate(http_server_requests_total{endpoint="/checkout"}[5m])
    target: 0.9995        # 99.95%
    window: 30d
    error_budget_minutes: 21.6   # 30d × 24h × 60min × 0.0005

  checkout_latency_p50:
    description: "P50 de latência do checkout < 50ms"
    sli: |
      histogram_quantile(0.50,
        rate(checkout_duration_bucket{endpoint="/checkout"}[5m])) < 0.050
    target: 0.99
    window: 30d

  checkout_latency_p99:
    description: "P99 de latência do checkout < 500ms"
    sli: |
      histogram_quantile(0.99,
        rate(checkout_duration_bucket{endpoint="/checkout"}[5m])) < 0.500
    target: 0.999
    window: 30d

  checkout_latency_p999:
    description: "P99.9 de latência < 2000ms (worst-case user experience)"
    sli: |
      histogram_quantile(0.999,
        rate(checkout_duration_bucket{endpoint="/checkout"}[5m])) < 2.000
    target: 0.99
    window: 30d

  inventory_cache_effectiveness:
    description: "Cache L1 hit rate >= 85% (indica saúde do cache)"
    sli: |
      rate(inventory_cache_hit_total{layer="L1"}[5m])
      /
      rate(inventory_cache_hit_total[5m])
    target: 0.85
    window: 7d
    # NÃO é SLA-binding — é SLI de saúde interna

error_budget_policy:
  exhaustion_response:
    - at: 50%
      action: "Alertar equipe de engenharia, revisar changes da semana"
    - at: 75%
      action: "Congelar mudanças não-essenciais, incident review semanal"
    - at: 100%
      action: "Freeze completo de features, foco exclusivo em confiabilidade"
  
  burn_rate_alerts:
    critical_1h:   rate: 14.4   # Exaure budget em 2 dias
    warning_6h:    rate: 6.0    # Exaure budget em 5 dias
    low_3d:        rate: 1.0    # Exaure budget exatamente em 30 dias
```

### 5.2 Alertas Prometheus para SLOs

```yaml
# alerts/checkout-slos.yml

groups:
  - name: checkout_slos
    interval: 30s
    rules:

      # Recording rules para eficiência
      - record: checkout:availability:rate5m
        expr: |
          rate(http_server_requests_total{endpoint="/checkout",status!~"5.."}[5m])
          /
          rate(http_server_requests_total{endpoint="/checkout"}[5m])

      - record: checkout:latency_p99:rate5m
        expr: |
          histogram_quantile(0.99,
            rate(checkout_duration_bucket{endpoint="/checkout"}[5m]))

      # Alerta CRÍTICO: burn rate 14.4x (esgota budget em 2 dias)
      - alert: CheckoutSLOCritical
        expr: |
          (
            1 - checkout:availability:rate5m
          ) / (1 - 0.9995) > 14.4
        for: 2m
        labels:
          severity: page
          team: checkout
        annotations:
          summary: "Checkout SLO CRÍTICO — burn rate {{ $value | humanize }}x"
          description: |
            Burn rate {{ $value | humanize }}x excede threshold crítico (14.4x).
            Error budget esgotará em {{ div 48 $value | humanize }} horas.
            Ação imediata necessária.

      # Alerta WARNING: latência P99 elevada
      - alert: CheckoutLatencyP99High
        expr: checkout:latency_p99:rate5m > 0.300
        for: 5m
        labels:
          severity: warning
          team: checkout
        annotations:
          summary: "P99 checkout: {{ $value | humanizeDuration }} (SLO: 500ms)"
          description: |
            P99 atual em {{ $value | humanizeDuration }}.
            Margem restante: {{ sub 0.500 $value | humanizeDuration }}.

      # Alerta INFO: cache hit rate baixo
      - alert: InventoryCacheHitRateLow
        expr: |
          rate(inventory_cache_hit_total{layer="L1"}[5m])
          /
          rate(inventory_cache_hit_total[5m]) < 0.80
        for: 10m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Cache L1 hit rate baixo: {{ $value | humanizePercentage }}"
```

---

## 6. Plano de Capacity Planning

```python
#!/usr/bin/env python3
# capacity_plan.py — modelo de capacity para o sistema de pedidos

import math
from dataclasses import dataclass

@dataclass
class SystemModel:
    # Throughput
    avg_rps: float = 15.0           # pedidos/segundo (base)
    peak_rps: float = 55.0          # pedidos/segundo (Black Friday)
    headroom_factor: float = 2.5    # design para 2.5x o pico

    # Latência (por fase do checkout, em segundos)
    enrichment_ms: float = 50       # Fase 1: cache + preço
    reservation_ms: float = 150     # Fase 2: Postgres write
    payment_ms: float = 250         # Fase 3: gateway externo
    
    @property
    def total_service_time_s(self) -> float:
        return (self.enrichment_ms + self.reservation_ms + self.payment_ms) / 1000

    def pool_sizing(self) -> dict:
        """Calcula tamanho dos pools via Little's Law (L = λW)."""
        target_rps = self.peak_rps * self.headroom_factor  # 137.5 rps

        # Virtual Threads para checkout (sem limite prático — OS threads sim)
        # Mas queremos semaphore para backpressure:
        vt_concurrent = math.ceil(target_rps * self.total_service_time_s)
        vt_with_buffer = math.ceil(vt_concurrent * 1.3)

        # Conexões Postgres (bottleneck: reservation_ms)
        db_concurrent = math.ceil(target_rps * (self.reservation_ms / 1000))
        db_pool_size = math.ceil(db_concurrent * 1.5)  # 50% buffer

        # Conexões Redis (bottleneck: enrichment_ms)
        redis_concurrent = math.ceil(target_rps * (self.enrichment_ms / 1000))
        redis_pool_size = math.ceil(redis_concurrent * 2.0)

        return {
            "target_rps": target_rps,
            "checkout_semaphore": vt_with_buffer,
            "postgres_pool_primary": db_pool_size,
            "postgres_pool_replicas": db_pool_size * 2,  # replicas recebem mais reads
            "redis_connections": redis_pool_size,
            "kafka_partitions": math.ceil(target_rps / 10),  # 10 msg/s por partition
        }

    def kubernetes_resources(self) -> dict:
        """Calcula recursos K8s baseado no modelo."""
        # CPU: ~5ms de CPU por checkout (estimativa)
        cpu_per_checkout_ms = 5
        peak_with_headroom = self.peak_rps * self.headroom_factor
        cpu_cores_needed = (peak_with_headroom * cpu_per_checkout_ms / 1000)
        cpu_per_pod = 2.0  # cores por pod
        pods_for_cpu = math.ceil(cpu_cores_needed / cpu_per_pod)

        # Memória: heap 2GB + overhead 1GB = 3GB por pod
        memory_per_pod_gb = 3

        # Replicação mínima: 3 pods (alta disponibilidade)
        min_pods = max(3, pods_for_cpu)

        return {
            "pod_cpu_request": "1000m",
            "pod_cpu_limit": "2000m",
            "pod_memory_request": f"{memory_per_pod_gb}Gi",
            "pod_memory_limit": f"{memory_per_pod_gb}Gi",
            "min_replicas": min_pods,
            "max_replicas": min_pods * 3,  # HPA pode escalar até 3x
            "hpa_target_rps_per_pod": math.ceil(self.peak_rps / min_pods),
        }

def main():
    model = SystemModel()
    
    print("=" * 60)
    print("CAPACITY PLANNING — PLATAFORMA DE PEDIDOS")
    print("=" * 60)
    
    pools = model.pool_sizing()
    print("\n📦 POOL SIZING (via Little's Law):")
    for key, value in pools.items():
        print(f"  {key:<35} {value}")
    
    k8s = model.kubernetes_resources()
    print("\n☸️  KUBERNETES RESOURCES:")
    for key, value in k8s.items():
        print(f"  {key:<35} {value}")
    
    print(f"\n💡 PREMISSAS:")
    print(f"  Service time total:  {model.total_service_time_s*1000:.0f}ms")
    print(f"  Peak RPS (design):   {model.peak_rps * model.headroom_factor:.0f} rps")
    print(f"  (= {model.peak_rps:.0f} rps pico × {model.headroom_factor}x headroom)")

if __name__ == "__main__":
    main()
```

---

## 7. Plano de Testes de Performance

### 7.1 Test Suite Completa

```scala
// CheckoutLoadTest.scala — suite completa de testes de carga

import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class CheckoutLoadTest extends Simulation {

  val httpConf = http
    .baseUrl(sys.env.getOrElse("CHECKOUT_URL", "http://localhost:8080"))
    .acceptHeader("application/json")
    .contentTypeHeader("application/json")

  val checkoutFeeder = Iterator.continually(Map(
    "userId"    -> f"user-${util.Random.nextInt(50_000_000)}%08d",
    "productId" -> f"prod-${util.Random.nextInt(100_000)}%06d",
    "quantity"  -> (util.Random.nextInt(5) + 1).toString,
    "paymentToken" -> s"tok_test_${util.Random.alphanumeric.take(20).mkString}"
  ))

  val checkoutScenario = scenario("Checkout Flow")
    .feed(checkoutFeeder)
    .exec(
      http("POST /checkout")
        .post("/checkout")
        .body(StringBody("""{
          "userId": "${userId}",
          "items": [{"productId": "${productId}", "quantity": ${quantity}}],
          "paymentToken": "${paymentToken}"
        }"""))
        .check(status.in(200, 201, 409))          // 409 = inventory unavailable (OK)
        .check(responseTimeInMillis.saveAs("rt"))
    )
    .exec { session =>
      val rt = session("rt").as[Int]
      if (rt > 500) println(s"⚠️  Checkout lento: ${rt}ms")
      session
    }

  // Cenário 1: Carga normal (15 rps)
  val normalLoad = setUp(
    checkoutScenario.inject(constantUsersPerSec(15) during 10.minutes)
  ).protocols(httpConf).assertions(
    global.responseTime.percentile(99).lte(300),    // SLO com margem
    global.responseTime.percentile(50).lte(30),
    global.successfulRequests.percent.gte(99.99)
  )

  // Cenário 2: Pico Black Friday (55 rps)
  val peakLoad = setUp(
    checkoutScenario.inject(
      rampUsersPerSec(15) to 55 during 5.minutes,
      constantUsersPerSec(55) during 30.minutes,
      rampUsersPerSec(55) to 15 during 5.minutes
    )
  ).protocols(httpConf).assertions(
    global.responseTime.percentile(99).lte(500),    // SLO exato
    global.responseTime.percentile(50).lte(50),
    global.successfulRequests.percent.gte(99.9)
  )

  // Cenário 3: Pico com headroom (137 rps — 2.5x Black Friday)
  val capacityTest = setUp(
    checkoutScenario.inject(
      rampUsersPerSec(55) to 137 during 10.minutes,
      constantUsersPerSec(137) during 10.minutes
    )
  ).protocols(httpConf).assertions(
    global.responseTime.percentile(99).lte(2000),  // P99.9 SLO em pico extremo
    global.successfulRequests.percent.gte(99.5)    // pode degradar levemente
  )

  // Cenário 4: Spike súbito (simula bot attack ou promoção viral)
  val spikeTest = setUp(
    checkoutScenario.inject(
      constantUsersPerSec(15) during 2.minutes,
      rampUsersPerSec(15) to 500 during 30.seconds,  // spike em 30s!
      constantUsersPerSec(500) during 1.minute,
      rampUsersPerSec(500) to 15 during 2.minutes
    )
  ).protocols(httpConf).assertions(
    global.responseTime.percentile(99).lte(2000),
    global.successfulRequests.percent.gte(95.0)    // pode rejeitar com 429
  )
}
```

---

## 8. Runbook de Operação

```markdown
# Runbook: Plataforma de Pedidos v2

## SLOs e Limites de Alerta

| Métrica         | Verde        | Amarelo       | Vermelho        |
|-----------------|--------------|---------------|-----------------|
| Disponibilidade | > 99.95%     | 99.9 – 99.95% | < 99.9%         |
| P99 latência    | < 300ms      | 300 – 500ms   | > 500ms         |
| Error rate      | < 0.01%      | 0.01 – 0.1%   | > 0.1%          |
| Cache L1 hit    | > 85%        | 70 – 85%      | < 70%           |
| DB pool usado   | < 60%        | 60 – 80%      | > 80%           |

## Diagnóstico Rápido por Sintoma

### Latência alta (P99 > 500ms)

```bash
# 1. Verificar fase mais lenta via traces
curl http://jaeger:16686/api/traces?service=checkout-service&limit=20&minDuration=500ms

# 2. Verificar DB pool
curl http://localhost:8080/actuator/metrics/hikaricp.connections.active

# 3. Verificar cache hit rate
curl http://prometheus:9090/api/v1/query?query=rate(inventory_cache_hit_total[5m])

# 4. Verificar GC pauses
jcmd <PID> GC.heap_info
jfr start duration=60s filename=/tmp/incident.jfr settings=profile pid=<PID>
```

### Disponibilidade baixa (errors > 0.1%)

```bash
# 1. Verificar logs de erro
kubectl logs -l app=checkout-service --since=5m | grep "ERROR\|Exception" | sort | uniq -c | sort -rn | head -20

# 2. Verificar payment gateway
curl http://localhost:8080/actuator/health/paymentGateway

# 3. Circuit breaker status
curl http://localhost:8080/actuator/circuitbreakers
```

### Throughput degradado

```bash
# 1. Verificar CFS throttling (CPU throttle no K8s)
kubectl top pods -l app=checkout-service
kubectl describe pod <pod-name> | grep -A5 Limits

# 2. Verificar thread pool saturation
jcmd <PID> Thread.print | grep -c "BLOCKED\|WAITING"

# 3. Verificar queue depth no Kafka (downstream)
kafka-consumer-groups.sh --describe --group checkout-events --bootstrap-server kafka:9092
```

## Procedimento de Rollback

1. **Identificar a versão estável** anterior: `kubectl rollout history deployment/checkout-service`
2. **Rollback**: `kubectl rollout undo deployment/checkout-service --to-revision=<N>`
3. **Verificar**: aguardar 2 minutos e validar SLOs no Grafana
4. **Comunicar**: postar no canal #incidents com RCA preliminar

## Escalação

| Severidade | Critério                   | Responsável           | SLA Resposta |
|------------|----------------------------|-----------------------|--------------|
| P1         | SLO availability < 99.9%  | On-call + Manager     | 15 min       |
| P2         | P99 > 500ms por > 5min    | On-call               | 30 min       |
| P3         | Cache hit rate < 70%       | Equipe de Platform    | 2 horas      |
```

---

## 9. Avaliação de Performance: Antes vs Depois

```
SISTEMA LEGADO (antes)          →   PLATAFORMA v2 (depois)
────────────────────────────────────────────────────────────────
P50 checkout:    800ms          →   28ms         (-96%)
P99 checkout:    2300ms         →   320ms        (-86%)
P99.9 checkout:  8000ms+        →   890ms        (-89%)
Disponibilidade: 99.1%          →   99.97%       (+0.87pp)
Throughput max:  ~30 rps        →   500+ rps     (+16x)
GC pauses max:   800ms          →   < 1ms        (-99.8%)
DB connections:  200 (esgotado) →   24 (pool)    (-88%)
Cache hit rate:  ~0%            →   94% (L1+L2)  (+94pp)
Custo mensal:    100% baseline  →   ~70%         (-30%)
────────────────────────────────────────────────────────────────

IMPACTO NO NEGÓCIO:
  - SLA penalty evitada: R$ 0 (vs R$ 1M em 2024)
  - Conversão melhorada: +2.1% (cada 100ms = ~1% conversão)
  - Receita incremental estimada: R$ 4.2M/ano
  - Confiança do time: de "medo de deploys" para "deploy a qualquer hora"
```

---

## 10. Laboratório Final: Capstone Completo

### Lab 4.7.3: Implementar e Validar o Sistema End-to-End

```bash
#!/bin/bash
# capstone-lab.sh — guia de implementação do capstone completo

echo "=== Lab Capstone 4.7.3: Plataforma de Pedidos ==="
echo ""
echo "ETAPAS DO LAB (estimativa: 4-6 horas):"
echo ""
echo "1. SETUP (30min)"
echo "   □ Clonar template: git clone <url>/checkout-platform-template"
echo "   □ Iniciar stack: docker-compose up -d (Postgres, Redis, Kafka, OTel)"
echo "   □ Verificar health: curl http://localhost:8080/actuator/health"
echo ""
echo "2. BASELINE (30min)"
echo "   □ Executar load test baseline: gatling -s CheckoutLoadTest -sn normalLoad"
echo "   □ Documentar P50/P99/throughput atual"
echo "   □ Capturar JFR: jcmd <PID> JFR.start duration=60s filename=baseline.jfr"
echo ""
echo "3. IMPLEMENTAÇÃO (2-3h)"
echo "   □ Implementar CheckoutOrchestrator com StructuredTaskScope"
echo "   □ Implementar InventoryService com cache L1/L2"
echo "   □ Configurar ZGC: -XX:+UseZGC -XX:+ZGenerational -Xmx4g"
echo "   □ Configurar Virtual Threads: Executors.newVirtualThreadPerTaskExecutor()"
echo "   □ Adicionar métricas Micrometer em cada fase"
echo "   □ Configurar alertas Prometheus (SLO burn rate)"
echo ""
echo "4. VALIDAÇÃO (1-2h)"
echo "   □ Load test normal: verificar P99 < 300ms"
echo "   □ Load test pico: verificar P99 < 500ms"
echo "   □ Verificar cache hit rate > 85% via Grafana"
echo "   □ Confirmar GC pauses < 5ms via JFR"
echo "   □ Confirmar zero BLOCKED threads via thread dump"
echo ""
echo "5. DOCUMENTAÇÃO (30min)"
echo "   □ Atualizar ADR com decisões técnicas"
echo "   □ Preencher tabela de performance: antes vs depois"
echo "   □ Gerar relatório de SLO compliance"
echo ""
echo "CRITÉRIOS DE APROVAÇÃO:"
echo "  ✓ P99 checkout < 500ms sob 55 rps"
echo "  ✓ Cache L1 hit rate > 85%"
echo "  ✓ GC pauses < 5ms (ZGC)"
echo "  ✓ Zero threads BLOCKED em steady state"
echo "  ✓ SLO burn rate alert funcionando"
echo "  ✓ Relatório de antes vs depois documentado"
```

---

## 11. Síntese do Nível 4: Staff Engineer de Performance

### Competências Desenvolvidas

```
NÍVEL 4 — STAFF ENGINEER: COMPETÊNCIAS ADQUIRIDAS
══════════════════════════════════════════════════════

1. ESTRATÉGIA E PROCESSO (Módulos 4.1, 4.4)
   ✓ Definir SLIs/SLOs/SLAs com base em dados de negócio
   ✓ Gerenciar error budget como recurso de risco
   ✓ Capacity planning quantitativo (Little's Law, USL)
   ✓ Conduzir performance reviews (20 anti-patterns)
   ✓ Criar cultura de performance (5 níveis de maturidade)
   ✓ Gerenciar incidentes (war room 15-min protocol)

2. SISTEMAS DISTRIBUÍDOS (Módulos 4.2, 4.3)
   ✓ Distributed tracing com tail-based sampling
   ✓ gRPC/HTTP2 vs REST: quando e como usar cada um
   ✓ Cache multi-layer com invalidação pub/sub
   ✓ Kubernetes: resource sizing, HPA, VPA, topology
   ✓ Cloud (AWS): instance selection, Spot, TCO
   ✓ Database: pool sizing, N+1, read/write splitting

5. TECNOLOGIAS EMERGENTES (Módulos 4.5, 4.6)
   ✓ ML inference na JVM: DJL, ONNX, dynamic batching
   ✓ Streaming: Kafka Streams + Flink backpressure
   ✓ Trading systems: GC-free paths, Chronicle Queue, Aeron
   ✓ Project Valhalla: Value Classes, inline types
   ✓ Project Loom: Virtual Threads, pinning, StructuredTaskScope
   ✓ Project Panama: FFM API, jextract, BLAS interop

6. DIAGNÓSTICO AVANÇADO (Módulos 4.7)
   ✓ Framework USE (Utilization, Saturation, Errors)
   ✓ War room 30-min protocol com decision tree
   ✓ Arsenal completo: async-profiler, JFR, Gatling, heap_analyzer
   ✓ Pipeline automatizado: first_responder.py, gc_analyzer.py
   ✓ Análise estática: SpotBugs + PMD em CI

══════════════════════════════════════════════════════
PRÓXIMA FRONTEIRA: Staff+ / Principal Engineer
  - Influência em decisões de produto via dados de perf
  - Definição de padrões de plataforma para múltiplos times
  - Mentoria de engineers em performance (o ciclo recomeça)
══════════════════════════════════════════════════════
```

### Mapa do Curso Completo (90 Módulos)

```
Nível 1 (25 módulos): Fundamentos Sólidos
  └── JVM, GC, JIT, Bytecode, Profiling básico, JMH

Nível 2 (25 módulos): Engenheiro Sênior
  └── Concorrência avançada, I/O assíncrono, Frameworks (Spring, Quarkus)
  └── Estruturas de dados, Algoritmos de cache, Database avançado

Nível 3 (19 módulos): Tech Lead
  └── Arquiteturas reativas, CQRS/Event Sourcing, Mensageria
  └── Observabilidade, Performance testing, Deployment strategies

Nível 4 (21 módulos): Staff Engineer ← CONCLUÍDO ✓
  └── SLOs, Capacity Planning, Distributed systems
  └── Kubernetes, Cloud, Database pools
  └── Performance culture, Incident management
  └── ML, Streaming, Trading, Valhalla, Loom, Panama
  └── War Room, Toolbox, Capstone

══════════════════════════════════════════════════════
  Curso concluído: 90/90 módulos ✓
══════════════════════════════════════════════════════
```

---

## 12. Conclusão do Nível 4 e do Curso

Este capstone demonstrou a integração de todos os conceitos do Nível 4 em um sistema real:

- **SLOs quantitativos** guiaram cada decisão de design (500ms P99 → ZGC, cache, Virtual Threads)
- **Capacity planning via Little's Law** dimensionou pools sem tentativa e erro
- **Cache multi-layer** eliminou 94% da carga do banco de dados
- **Virtual Threads** removeram o bloqueio de threads sem rewrite reativo
- **Alertas de burn rate** antecipam problemas antes do impacto ao usuário
- **Toolbox integrado** permite diagnóstico em minutos, não horas

A jornada de 90 módulos construiu a base necessária para atuar como Staff Engineer de Performance: não apenas resolver problemas, mas **prevenir**, **modelar**, **ensinar** e **influenciar** a cultura de performance de uma organização inteira.
