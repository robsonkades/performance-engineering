# Módulo 4.2.1 — Distributed Tracing e Performance em Microsserviços

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Projetar uma estratégia de tracing que revela gargalos em sistemas com dezenas de serviços
- Analisar traces distribuídos para identificar fan-out, latência em cauda e problemas de N+1 distribuído
- Implementar spans customizados com atributos semânticos que permitem análise estatística em escala
- Configurar sampling inteligente (tail-based + head-based) para máxima cobertura com custo controlado
- Integrar tracing com métricas e logs para correlação automática em incidentes

**Pré-requisitos:** Módulos 3.6.4 (OpenTelemetry avançado), 4.1.1 (arquitetura), 4.1.2 (SLO engineering)

---

## 2. O Problema do Gargalo Invisível em Microsserviços

### Por que métricas por serviço são insuficientes

Em um sistema monolítico, um flame graph mostra onde o tempo vai. Em microsserviços com 50 serviços interdependentes, cada serviço parece "saudável" (P99 < SLO), mas a latência composta viola o SLO do usuário final.

```
Exemplo: checkout flow com 8 serviços em paralelo/série

[gateway: 5ms] → [auth: 30ms] → [cart: 20ms] → parallel {
    [inventory: 150ms]    ← problema não aparece nas métricas do inventory
    [pricing: 80ms]
    [shipping-rates: 200ms] ← 200ms está dentro do SLO do serviço
} → [payment: 300ms] → [order-db: 50ms]

Latência total para o usuário: 5 + 30 + 20 + 200 (max do paralelo) + 300 + 50 = 605ms
SLO do usuário: P99 < 500ms → VIOLAÇÃO

Mas todos os serviços individualmente reportam P99 dentro do SLO!
```

Distributed tracing é a única ferramenta que revela esse problema porque correlaciona o tempo de TODOS os serviços na mesma requisição.

### Anatomia de um trace

```
TraceId: abc123                    (identificador único da requisição end-to-end)
│
├── Span: gateway (5ms)           RootSpan
│   ├── Span: auth (30ms)         ChildSpan
│   ├── Span: cart (20ms)         ChildSpan
│   └── Span: parallel-fan (200ms) ChildSpan
│       ├── Span: inventory (150ms)
│       ├── Span: pricing (80ms)
│       └── Span: shipping (200ms) ← span mais lento = bottleneck
└── Span: payment (300ms)          ← span mais lento na série
    └── Span: order-db (50ms)
```

Cada span contém:
- `traceId`, `spanId`, `parentSpanId`
- `startTime`, `endTime`, `duration`
- `operationName`, `serviceName`
- `attributes` (metadata estruturado)
- `events` (logs com timestamp dentro do span)
- `status` (OK, ERROR, UNSET)
- `links` (referências a outros traces — ex: mensagens async)

---

## 3. Estratégia de Instrumentação Eficiente

### O modelo de três camadas

```
Camada 1: Auto-instrumentation (GRÁTIS, via agente)
  → HTTP clients/servers, JDBC, Redis, Kafka, gRPC

Camada 2: Framework instrumentation (baixo custo, configuração)
  → Spring Boot actuator, Quarkus telemetry

Camada 3: Manual instrumentation (alto valor, seletivo)
  → Lógica de negócio, algoritmos críticos, decisões que afetam latência
```

### Spans de negócio: o que instrumentar manualmente

```java
// TraceableCheckoutService.java

import io.opentelemetry.api.GlobalOpenTelemetry;
import io.opentelemetry.api.trace.*;
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.context.Scope;
import io.opentelemetry.semconv.trace.attributes.SemanticAttributes;

public class CheckoutService {
    private final Tracer tracer = GlobalOpenTelemetry.getTracer("checkout-service", "1.0.0");

    public OrderResult checkout(CheckoutRequest request) {
        // Span de nível de negócio — não é um span HTTP
        Span span = tracer.spanBuilder("checkout")
            .setAttribute("user.tier", request.getUserTier())
            .setAttribute("cart.item_count", request.getCartSize())
            .setAttribute("cart.total_usd", request.getCartTotal())
            .setAttribute("shipping.method", request.getShippingMethod())
            .startSpan();

        try (Scope scope = span.makeCurrent()) {
            // Fase 1: validação de estoque
            InventoryResult inventory = checkInventory(request, span);
            
            // Fase 2: cálculo de preço
            PricingResult pricing = calculatePricing(request, span);
            
            // Fase 3: pagamento
            PaymentResult payment = processPayment(request, pricing, span);
            
            // Fase 4: criação do pedido
            OrderResult order = createOrder(request, inventory, pricing, payment);
            
            // Atributo de resultado no span raiz
            span.setAttribute("order.id", order.getOrderId());
            span.setAttribute("order.fulfillment_type", order.getFulfillmentType());
            span.setStatus(StatusCode.OK);
            
            return order;
            
        } catch (OutOfStockException e) {
            span.setStatus(StatusCode.ERROR, "out_of_stock");
            span.setAttribute("error.type", "business.out_of_stock");
            span.setAttribute("error.sku", e.getSku());
            // NÃO registrar como erro de SLO — é uma falha de negócio, não de sistema
            throw e;
        } catch (PaymentDeclinedException e) {
            span.setStatus(StatusCode.ERROR, "payment_declined");
            span.setAttribute("error.type", "business.payment_declined");
            span.setAttribute("error.code", e.getDeclineCode());
            throw e;
        } catch (Exception e) {
            span.setStatus(StatusCode.ERROR, e.getMessage());
            span.setAttribute("error.type", "system");
            span.recordException(e);  // stack trace como evento do span
            throw e;
        } finally {
            span.end();
        }
    }
    
    private InventoryResult checkInventory(CheckoutRequest req, Span parentSpan) {
        Span span = tracer.spanBuilder("inventory.check")
            .setAttribute("inventory.sku_count", req.getSkuCount())
            .startSpan();
        
        try (Scope scope = span.makeCurrent()) {
            long start = System.nanoTime();
            InventoryResult result = inventoryClient.check(req.getItems());
            long elapsed = System.nanoTime() - start;
            
            // Evento dentro do span para debugging
            span.addEvent("inventory.response", Attributes.of(
                SemanticAttributes.DB_OPERATION, "check",
                io.opentelemetry.api.common.AttributeKey.longKey("available_count"),
                (long) result.getAvailableItems().size()
            ));
            
            // Atributos de resultado
            span.setAttribute("inventory.available", result.getAllAvailable());
            span.setAttribute("inventory.partial", result.isPartiallyAvailable());
            
            return result;
        } finally {
            span.end();
        }
    }
    
    private PaymentResult processPayment(CheckoutRequest req, PricingResult pricing, Span parentSpan) {
        Span span = tracer.spanBuilder("payment.process")
            .setAttribute("payment.gateway", req.getPaymentMethod().getGateway())
            .setAttribute("payment.amount_usd", pricing.getFinalAmount())
            .setAttribute("payment.method_type", req.getPaymentMethod().getType())
            .startSpan();
        
        try (Scope scope = span.makeCurrent()) {
            // IMPORTANTE: marcar como span de saída financeira
            // Isso permite correlacionar falhas de pagamento com latência de gateway
            span.setAttribute("payment.external_call", true);
            
            long externalStart = System.nanoTime();
            PaymentResult result = paymentGateway.charge(req.getPaymentMethod(), pricing.getFinalAmount());
            long externalMs = (System.nanoTime() - externalStart) / 1_000_000;
            
            // Latência do gateway externo como atributo separado do span total
            span.setAttribute("payment.gateway_latency_ms", externalMs);
            span.setAttribute("payment.gateway_transaction_id", result.getTransactionId());
            span.setAttribute("payment.status", result.getStatus());
            
            return result;
        } finally {
            span.end();
        }
    }
}
```

### Atributos semânticos: a diferença entre trace útil e trace decorativo

```java
// RUIM: atributos genéricos que não permitem análise
span.setAttribute("data", requestBody.toString());
span.setAttribute("result", "ok");
span.setAttribute("time", elapsedMs);

// BOM: atributos semânticos, baixa cardinalidade, análise estatística
span.setAttribute("http.method", "POST");
span.setAttribute("http.route", "/api/v2/checkout/{orderId}");  // TEMPLATE, não o valor real!
span.setAttribute("http.status_code", 200);
span.setAttribute("db.system", "postgresql");
span.setAttribute("db.name", "orders");
span.setAttribute("db.operation", "INSERT");
span.setAttribute("messaging.system", "kafka");
span.setAttribute("messaging.destination", "order-events");
span.setAttribute("rpc.system", "grpc");
span.setAttribute("rpc.service", "PaymentService");
span.setAttribute("rpc.method", "Charge");

// Atributos de negócio (alta utilidade para análise):
span.setAttribute("user.tier", "premium");          // baixa cardinalidade ✓
span.setAttribute("order.size_bucket", "large");    // bucketed ✓
// span.setAttribute("user.id", userId);            // alta cardinalidade — só em sampling
// span.setAttribute("order.id", orderId);          // alta cardinalidade — usar com cuidado
```

**Regra de cardinalidade:** Atributos com cardinalidade > 10.000 valores distintos (user IDs, order IDs, transaction IDs) devem ser usados com moderação porque explodem índices em backends como Jaeger/Tempo. Use bucketing ou sampling seletivo para esses casos.

---

## 4. Sampling Inteligente

### O problema do sampling ingênuo

**Head-based sampling (probabilístico):**
- Decision na borda da entrada (ex: 1% de todas as requisições)
- Problema: se apenas 0,01% das requisições são erros, amostrar 1% significa que se perde 99% dos traces de erro

**Tail-based sampling (baseado em outcome):**
- Decision após o trace completo ser recebido
- Vantagem: garante capturar 100% dos erros e 100% dos traces lentos
- Custo: precisa armazenar todos os spans em buffer antes de decidir

### Configuração de tail-based sampling no OpenTelemetry Collector

```yaml
# otelcol-config.yml

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  # Tail-based sampling — aguarda o trace completo (timeout: 30s)
  tail_sampling:
    decision_wait: 30s
    num_traces: 50000        # traces em buffer simultâneos
    expected_new_traces_per_sec: 1000
    
    policies:
      # 1. SEMPRE manter traces com erro
      - name: errors-policy
        type: status_code
        status_code:
          status_codes: [ERROR]
      
      # 2. SEMPRE manter traces lentos (P99 > SLO threshold)
      - name: slow-traces-policy
        type: latency
        latency:
          threshold_ms: 500
      
      # 3. SEMPRE manter traces de usuários premium
      - name: premium-users-policy
        type: string_attribute
        string_attribute:
          key: user.tier
          values: [premium, enterprise]
      
      # 4. Sample 10% de traces normais (para baseline estatístico)
      - name: normal-traffic-policy
        type: probabilistic
        probabilistic:
          sampling_percentage: 10
      
      # 5. 100% de traces de pagamento (auditoria)
      - name: payment-spans-policy
        type: span_count
        span_count:
          min_spans: 1
        # Em combinação com filtro de rota de pagamento
      
      # Composição: trace é mantido se QUALQUER política disser "sim"
      - name: composite-policy
        type: composite
        composite:
          max_total_spans_per_second: 5000
          policy_order: [errors-policy, slow-traces-policy, premium-users-policy, normal-traffic-policy]
          composite_sub_policy:
            - name: errors-policy
              type: status_code
              status_code:
                status_codes: [ERROR]
            - name: normal-rate-limiting
              type: rate_limiting
              rate_limiting:
                spans_per_second: 2000

exporters:
  jaeger:
    endpoint: jaeger:14250
    tls:
      insecure: true
  
  # Para SLO correlation
  prometheus:
    endpoint: 0.0.0.0:8889

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling]
      exporters: [jaeger]
```

### Adaptive sampling por serviço crítico

```java
// AdaptiveSampler.java — ajusta o sampling rate baseado no error budget disponível

import io.opentelemetry.sdk.trace.samplers.Sampler;
import io.opentelemetry.sdk.trace.samplers.SamplingResult;
import java.util.concurrent.atomic.*;
import java.util.concurrent.*;

public class AdaptiveSampler implements Sampler {
    
    private final AtomicDouble samplingRate = new AtomicDouble(0.1);  // inicia em 10%
    private final AtomicLong errorBudgetConsumedPercent = new AtomicLong(0);
    
    // Se error budget consumido > 80%, aumentar sampling para detectar causa raiz
    private static final double HIGH_BUDGET_CONSUMPTION_THRESHOLD = 80.0;
    private static final double HIGH_SAMPLING_RATE = 1.0;   // 100%
    private static final double NORMAL_SAMPLING_RATE = 0.1; // 10%
    
    public AdaptiveSampler() {
        // Atualiza o sampling rate a cada minuto com base no error budget atual
        ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor(
            r -> new Thread(r, "adaptive-sampler-updater")
        );
        scheduler.scheduleAtFixedRate(this::updateSamplingRate, 0, 60, TimeUnit.SECONDS);
    }
    
    @Override
    public SamplingResult shouldSample(
        io.opentelemetry.context.Context parentContext,
        String traceId,
        String name,
        io.opentelemetry.api.trace.SpanKind spanKind,
        io.opentelemetry.api.common.Attributes attributes,
        java.util.List<io.opentelemetry.sdk.trace.data.LinkData> parentLinks
    ) {
        double rate = samplingRate.get();
        
        // Sempre amostrar spans de erro independente do rate
        // (detectado via attributes ou nome da operação)
        if (name.contains("error") || name.contains("fail")) {
            return SamplingResult.recordAndSample();
        }
        
        // Sampling probabilístico
        if (Math.random() < rate) {
            return SamplingResult.recordAndSample();
        }
        return SamplingResult.drop();
    }
    
    private void updateSamplingRate() {
        long consumed = errorBudgetConsumedPercent.get();
        if (consumed > HIGH_BUDGET_CONSUMPTION_THRESHOLD) {
            double newRate = HIGH_SAMPLING_RATE;
            if (samplingRate.get() != newRate) {
                samplingRate.set(newRate);
                System.out.printf("[AdaptiveSampler] Error budget em %d%%, aumentando sampling para %.0f%%%n",
                    consumed, newRate * 100);
            }
        } else {
            samplingRate.set(NORMAL_SAMPLING_RATE);
        }
    }
    
    public void updateErrorBudget(long consumedPercent) {
        errorBudgetConsumedPercent.set(consumedPercent);
    }
    
    @Override
    public String getDescription() {
        return String.format("AdaptiveSampler{rate=%.2f}", samplingRate.get());
    }
}
```

---

## 5. Análise de Traces: Padrões e Anti-Patterns

### Padrão 1: N+1 Distribuído

O equivalente do N+1 de banco de dados, mas em microsserviços:

```
GET /orders/{customerId}
└── for each order (100 orders):
    └── GET /products/{productId}   ← 100 chamadas síncronas ao product-service!
```

**Como detectar via traces:**

```python
# detect_distributed_n1.py

from collections import defaultdict

def analyze_trace_for_n1(trace: dict, threshold: int = 10) -> list:
    """
    Detecta padrões N+1 em um trace: mesmo operationName chamado N vezes
    com o mesmo parentSpanId.
    """
    # Agrupa spans por parent
    children_by_parent = defaultdict(list)
    for span in trace['spans']:
        parent = span.get('parentSpanId')
        if parent:
            children_by_parent[parent].append(span)
    
    issues = []
    for parent_id, children in children_by_parent.items():
        # Contar chamadas ao mesmo serviço/operação
        op_counts = defaultdict(list)
        for child in children:
            op_name = f"{child.get('serviceName', '')}.{child.get('operationName', '')}"
            op_counts[op_name].append(child)
        
        for op_name, spans in op_counts.items():
            if len(spans) >= threshold:
                total_latency = sum(s['duration'] for s in spans)
                issues.append({
                    "type": "distributed_n1",
                    "operation": op_name,
                    "call_count": len(spans),
                    "total_latency_ms": total_latency / 1000,  # micros to ms
                    "average_call_ms": total_latency / len(spans) / 1000,
                    "parent_span_id": parent_id,
                    "recommendation": f"Usar batch API ou cache local para {op_name}",
                })
    
    return issues


def analyze_trace_for_serial_bottleneck(trace: dict) -> list:
    """
    Identifica spans que contribuem mais de 30% da latência total como bottleneck.
    """
    if not trace['spans']:
        return []
    
    root_span = next(
        (s for s in trace['spans'] if not s.get('parentSpanId')), 
        trace['spans'][0]
    )
    total_duration = root_span['duration']
    
    if total_duration == 0:
        return []
    
    bottlenecks = []
    for span in trace['spans']:
        if span is root_span:
            continue
        pct = span['duration'] / total_duration
        if pct > 0.30:
            bottlenecks.append({
                "type": "serial_bottleneck",
                "span": f"{span.get('serviceName', '')}.{span.get('operationName', '')}",
                "duration_ms": span['duration'] / 1000,
                "pct_of_total": pct,
                "attributes": span.get('attributes', {}),
            })
    
    return sorted(bottlenecks, key=lambda x: x['pct_of_total'], reverse=True)
```

### Padrão 2: Fan-out com Cauda Longa

```
Span pai: 400ms
├── Span A: 50ms
├── Span B: 60ms
├── Span C: 400ms ← slow outlier — esse é o gargalo
└── Span D: 45ms

Se A, B, C, D são paralelos, a latência total = max(50, 60, 400, 45) = 400ms
Mas 3 de 4 serviços respondem em < 65ms!
```

**Solução: hedging e deadline propagation:**

```java
// ParallelFanoutWithHedging.java

import java.util.concurrent.*;
import java.util.*;

public class ParallelFanoutWithHedging {
    
    private final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
    
    public <T> List<T> fanoutWithDeadline(
        List<Callable<T>> tasks,
        long deadlineMs,
        long hedgeAfterMs  // inicia segunda tentativa após N ms de espera
    ) throws Exception {
        long deadline = System.currentTimeMillis() + deadlineMs;
        List<CompletableFuture<T>> futures = new ArrayList<>();
        
        for (Callable<T> task : tasks) {
            CompletableFuture<T> future = CompletableFuture.supplyAsync(() -> {
                try {
                    return task.call();
                } catch (Exception e) {
                    throw new CompletionException(e);
                }
            }, executor);
            
            // Hedge: inicia segunda tentativa se a primeira demora demais
            CompletableFuture<T> hedge = future.applyToEither(
                CompletableFuture.supplyAsync(() -> {
                    try {
                        Thread.sleep(hedgeAfterMs);
                        return task.call();  // segunda tentativa
                    } catch (Exception e) {
                        throw new CompletionException(e);
                    }
                }, executor),
                result -> result
            );
            
            // Propagar deadline: cancela se passar do prazo
            long timeoutMs = deadline - System.currentTimeMillis();
            futures.add(hedge.orTimeout(Math.max(1, timeoutMs), TimeUnit.MILLISECONDS));
        }
        
        // Aguarda todos com o mesmo deadline
        List<T> results = new ArrayList<>();
        for (CompletableFuture<T> future : futures) {
            results.add(future.get());
        }
        return results;
    }
}
```

---

## 6. Correlação: Trace + Métrica + Log

A trilogia da observabilidade só é poderosa quando os três sistemas estão correlacionados:

```java
// CorrelatedLogger.java — injeta traceId/spanId em todos os logs

import org.slf4j.MDC;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.SpanContext;

public class CorrelatedLogger {
    
    public static void withTraceContext(Runnable action) {
        SpanContext ctx = Span.current().getSpanContext();
        
        if (ctx.isValid()) {
            MDC.put("traceId", ctx.getTraceId());
            MDC.put("spanId", ctx.getSpanId());
            MDC.put("traceFlags", ctx.getTraceFlags().asHex());
        }
        
        try {
            action.run();
        } finally {
            MDC.remove("traceId");
            MDC.remove("spanId");
            MDC.remove("traceFlags");
        }
    }
}

// Configuração logback.xml para incluir traceId:
// <pattern>%d{ISO8601} %-5level [%X{traceId}] [%X{spanId}] %logger{36} - %msg%n</pattern>
```

**Exemplar do Prometheus:** Liga métricas a traces específicos

```java
// PrometheusExemplar.java

import io.prometheus.client.*;
import io.opentelemetry.api.trace.Span;

public class MetricsWithExemplar {
    
    private static final Histogram checkoutLatency = Histogram.build()
        .name("checkout_latency_seconds")
        .help("Latência do checkout")
        .buckets(0.05, 0.1, 0.2, 0.5, 1.0, 2.0, 5.0)
        .register();
    
    public void recordWithExemplar(double latencySeconds) {
        SpanContext ctx = Span.current().getSpanContext();
        
        if (ctx.isValid()) {
            // Exemplar: link da métrica para o trace específico
            checkoutLatency
                .labels()
                .observeWithExemplar(latencySeconds,
                    "traceID", ctx.getTraceId(),
                    "spanID", ctx.getSpanId()
                );
        } else {
            checkoutLatency.observe(latencySeconds);
        }
    }
}
```

Com exemplares configurados, no Grafana ao clicar em um ponto de P99 elevado no gráfico, você vai diretamente ao trace que causou aquela latência específica.

---

## 7. Laboratório Prático

### Lab 4.2.1: Análise de Traces Distribuídos

**Setup com Docker Compose:**

```yaml
# docker-compose-tracing.yml

version: '3.8'
services:
  jaeger:
    image: jaegertracing/all-in-one:1.52
    ports:
      - "16686:16686"   # UI
      - "14317:4317"    # gRPC OTLP
      - "14318:4318"    # HTTP OTLP
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
  
  prometheus:
    image: prom/prometheus:v2.48.0
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
  
  grafana:
    image: grafana/grafana:10.2.0
    ports:
      - "3000:3000"
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: "Admin"
```

```java
// TracingDemo.java — simula um sistema com problemas de tracing identificáveis

import io.opentelemetry.api.*;
import io.opentelemetry.api.trace.*;
import io.opentelemetry.context.Scope;
import io.opentelemetry.sdk.*;
import io.opentelemetry.sdk.trace.*;
import io.opentelemetry.exporter.otlp.trace.OtlpGrpcSpanExporter;
import java.util.concurrent.*;
import java.util.*;

public class TracingDemo {
    
    private static Tracer tracer;
    private static Random random = new Random();
    
    public static void main(String[] args) throws Exception {
        // Setup OpenTelemetry SDK
        OtlpGrpcSpanExporter exporter = OtlpGrpcSpanExporter.builder()
            .setEndpoint("http://localhost:14317")
            .build();
        
        SdkTracerProvider provider = SdkTracerProvider.builder()
            .addSpanProcessor(
                io.opentelemetry.sdk.trace.export.BatchSpanProcessor.builder(exporter).build()
            )
            .build();
        
        OpenTelemetrySdk sdk = OpenTelemetrySdk.builder()
            .setTracerProvider(provider)
            .build();
        
        tracer = sdk.getTracer("tracing-demo", "1.0.0");
        
        System.out.println("Gerando traces... Acesse http://localhost:16686");
        System.out.println("Procure por: N+1 distribuído e Fan-out com cauda longa");
        
        // Scenario 1: N+1 distribuído
        for (int i = 0; i < 20; i++) {
            simulateOrderListWithN1();
            Thread.sleep(500);
        }
        
        // Scenario 2: Fan-out com outlier
        for (int i = 0; i < 20; i++) {
            simulateFanoutWithSlowtail();
            Thread.sleep(500);
        }
        
        sdk.shutdown();
    }
    
    static void simulateOrderListWithN1() {
        Span root = tracer.spanBuilder("GET /orders")
            .setAttribute("http.method", "GET")
            .setAttribute("http.route", "/orders")
            .startSpan();
        
        try (Scope s = root.makeCurrent()) {
            // Simula buscar 20 pedidos e depois buscar produto de cada um (N+1!)
            int orderCount = 20;
            root.setAttribute("order.count", orderCount);
            
            // "Busca" dos pedidos
            Span ordersSpan = tracer.spanBuilder("db.query.orders")
                .setAttribute("db.system", "postgresql")
                .setAttribute("db.operation", "SELECT")
                .startSpan();
            try (Scope s2 = ordersSpan.makeCurrent()) {
                Thread.sleep(20);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            } finally {
                ordersSpan.end();
            }
            
            // N+1: uma chamada por pedido ao product-service
            for (int i = 0; i < orderCount; i++) {
                Span productSpan = tracer.spanBuilder("product-service.get")
                    .setAttribute("rpc.system", "http")
                    .setAttribute("rpc.method", "GET /products/{id}")
                    .setAttribute("product.id", "prod-" + i)
                    .startSpan();
                try (Scope s2 = productSpan.makeCurrent()) {
                    Thread.sleep(5 + random.nextInt(10));  // 5-15ms por chamada
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    productSpan.end();
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            root.end();
        }
    }
    
    static void simulateFanoutWithSlowtail() throws InterruptedException {
        Span root = tracer.spanBuilder("POST /checkout")
            .setAttribute("http.method", "POST")
            .setAttribute("http.route", "/checkout")
            .startSpan();
        
        try (Scope s = root.makeCurrent()) {
            ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
            List<Future<?>> futures = new ArrayList<>();
            
            // 4 chamadas paralelas — uma delas é um outlier lento
            String[] services = {"inventory", "pricing", "shipping", "loyalty"};
            int[] baseTimes = {80, 60, 70, 40};
            
            for (int i = 0; i < services.length; i++) {
                final String svc = services[i];
                final int base = baseTimes[i];
                final io.opentelemetry.context.Context ctx = io.opentelemetry.context.Context.current();
                
                futures.add(executor.submit(() -> {
                    Span span = tracer.spanBuilder(svc + ".call")
                        .setParent(ctx)
                        .setAttribute("service.name", svc)
                        .startSpan();
                    try (Scope s2 = span.makeCurrent()) {
                        // Shipping tem 30% de chance de ser 5x mais lento
                        int sleepTime = svc.equals("shipping") && random.nextDouble() < 0.3
                            ? base * 5
                            : base + random.nextInt(30);
                        Thread.sleep(sleepTime);
                        span.setAttribute("response.time_ms", sleepTime);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally {
                        span.end();
                    }
                    return null;
                }));
            }
            
            for (Future<?> f : futures) {
                try {
                    f.get();
                } catch (ExecutionException e) {
                    root.recordException(e);
                }
            }
            
            executor.shutdown();
        } finally {
            root.end();
        }
    }
}
```

---

## 8. Erros Comuns e Como Evitá-los

### 1. Span names com alta cardinalidade

**Problema:** `span.name = "GET /users/" + userId` cria milhões de operação distintas, inviabiliza agregações e causa OOM em backends.

**Solução:** Sempre usar templates: `"GET /users/{id}"`. Usar atributos para valores específicos.

### 2. Não propagar contexto em código assíncrono

**Problema:** `CompletableFuture.supplyAsync(() -> callService())` — o contexto do span pai se perde na thread pool.

**Solução:** Capturar `Context.current()` antes e restaurar: `try (Scope s = savedContext.makeCurrent())`.

### 3. Sampling sem garantia de cobertura de erros

**Problema:** 1% de sampling significa que 99% dos traces de erro são descartados. O incidente não fica visível nos traces.

**Solução:** Tail-based sampling com política explícita de 100% para status ERROR.

### 4. Tracing como substituto de métricas

**Problema:** Usar traces para calcular P99 de latência. Traces são samples; métricas são agregações completas.

**Solução:** Métricas para dashboards/alertas, traces para diagnóstico de causa raiz. Correlacionar via exemplars.

---

## 9. Conexões com Outros Módulos

- **3.6.4 (OpenTelemetry avançado):** Fundação do conteúdo deste módulo
- **4.1.1 (Arquitetura):** Fan-out, hedging e timeout propagation são padrões arquiteturais correlacionados
- **4.1.2 (SLO Engineering):** Exemplars ligam métricas de SLO a traces específicos
- **4.2.2 (gRPC/HTTP2):** Propagação de contexto em protocolos de comunicação
- **4.4.3 (Incident Management):** Traces são o principal instrumento de diagnóstico em incidentes

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Traces revelam gargalos invisíveis em sistemas distribuídos que métricas por serviço não capturam
- Instrumentar três camadas: auto, framework, e spans de negócio seletivos com atributos semânticos de baixa cardinalidade
- Tail-based sampling garante 100% de cobertura de erros e traces lentos sem custo proporcional ao tráfego
- Correlacionar traces com métricas (exemplars) e logs (MDC com traceId) para diagnóstico eficiente
- Anti-patterns principais: N+1 distribuído, fan-out com cauda longa, context propagation quebrado em async

**Próximo módulo:** 4.2.2 — Performance de Comunicação: gRPC, HTTP/2, Service Mesh detalhará o impacto de escolhas de protocolo e infraestrutura de rede na latência observada nos traces.
