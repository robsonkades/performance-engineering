# Módulo 3.6.4 — OpenTelemetry Avançado: Custom Spans e Context Propagation

## 1. Motivação

Instrumentação básica do OTel (adicionar o agente e esperar) captura spans de HTTP, banco de dados e mensageria automaticamente. Mas para diagnóstico de performance real, você precisa de visibilidade granular:

- Quanto tempo dentro do span HTTP leva a validação de schema vs o cálculo de preço vs a query?
- Quando uma thread virtual retoma após suspensão, o trace ainda faz sentido?
- Como propagar contexto através de Kafka, filas assíncronas, ou chamadas JNI?

Este módulo ensina a criar instrumentação customizada eficaz, entender como o context propagation funciona internamente, e como correlacionar traces com métricas de GC e performance.

---

## 2. Modelo Mental

```
TRACE = árvore de spans representando um request end-to-end

  Trace ID: abc123
  ├── span: HTTP GET /api/orders (100ms total)
  │   ├── span: validateSchema (5ms)
  │   ├── span: calculatePricing (45ms)
  │   │   ├── span: DB query orders (20ms)
  │   │   └── span: DB query prices (20ms)  [concurrent!]
  │   └── span: publishEvent (50ms)
  │       └── span: kafka.produce (48ms)

Context Propagation:
  Thread A: [TraceContext: traceId=abc, spanId=xyz] → passa contexto
  Thread B: [TraceContext: traceId=abc, spanId=xyz] → mesmo trace!
  
  Sem propagação explícita: Thread B cria novo trace → span orphan
  
W3C TraceContext (HTTP headers):
  traceparent: 00-abc123-xyz456-01
  ↑ version  ↑ trace_id  ↑ parent_span_id  ↑ flags
```

---

## 3. Mecânica Interna

### 3.1 Como Context Propagation Funciona

```java
// OTel Context usa Context (imutável) armazenado em ContextKey
// Propagado via:
// 1. ThreadLocal (threads de plataforma)
// 2. InheritableThreadLocal (thread → filho)
// 3. Explicitamente via Context.makeCurrent()
// 4. ContextPropagator para serialização (HTTP headers, Kafka headers)

// Internamente, cada span tem:
// - traceId (128 bits, gerado no root span, propagado)
// - spanId  (64 bits, único por span)
// - parentSpanId (spanId do pai)
// - traceFlags (sampling decision)

// InstrumentationScope: identifica o componente que criou o span
// Tracer t = openTelemetry.getTracer("com.example.OrderService", "1.0.0");

// IMPORTANTE: Context é imutável — operações retornam novo Context
Context ctx = Context.current();
Context newCtx = ctx.with(MY_KEY, myValue);  // novo contexto
// ctx não mudou!
```

### 3.2 Virtual Threads e Context Propagation

```java
// Virtual Threads: cada suspensão/retomada pode mudar o thread platform
// OTel com Virtual Threads funciona corretamente SE:
// 1. Usar Context.makeCurrent() (try-with-resources)
// 2. NÃO guardar Thread.currentThread() como identidade de contexto

// CORRETO: contexto via OTel Context
Span span = tracer.spanBuilder("virtual-thread-work").startSpan();
try (Scope scope = span.makeCurrent()) {
    Thread.ofVirtual().start(() -> {
        // Context.current() aqui = contexto do scope pai!
        // OTel propaga via ContextStorage que suporta VT
        Span current = Span.current();  // span correto!
        doWork();
    }).join();
} finally {
    span.end();
}

// ERRADO: salvar ThreadLocal manualmente
ThreadLocal<Span> SPAN_TL = new ThreadLocal<>();
SPAN_TL.set(span);  // thread A
Thread.ofVirtual().start(() -> {
    Span s = SPAN_TL.get();  // null! novo virtual thread
});
```

### 3.3 Propagação por Kafka e Mensageria

```java
// Kafka: contexto deve ser serializado em headers de mensagem
// OTel Kafka instrumentation faz isso automaticamente
// Mas para código customizado:

import io.opentelemetry.context.propagation.*;
import io.opentelemetry.api.*;

// Inject (producer): serializa contexto em message headers
TextMapSetter<ProducerRecord<?, ?>> kafkaSetter = 
    (record, key, value) -> record.headers().add(key, value.getBytes());

W3CTraceContextPropagator propagator = W3CTraceContextPropagator.getInstance();

ProducerRecord<String, String> record = new ProducerRecord<>("orders", key, value);
propagator.inject(Context.current(), record, kafkaSetter);

// Extract (consumer): desserializa contexto dos headers
TextMapGetter<ConsumerRecord<?, ?>> kafkaGetter = new TextMapGetter<>() {
    @Override
    public Iterable<String> keys(ConsumerRecord<?, ?> record) {
        return StreamSupport.stream(record.headers().spliterator(), false)
            .map(Header::key).collect(Collectors.toList());
    }
    @Override
    public String get(ConsumerRecord<?, ?> record, String key) {
        Header header = record.headers().lastHeader(key);
        return header != null ? new String(header.value()) : null;
    }
};

Context extractedContext = propagator.extract(Context.root(), record, kafkaGetter);
try (Scope scope = extractedContext.makeCurrent()) {
    Span span = tracer.spanBuilder("process.order")
        .setSpanKind(SpanKind.CONSUMER)
        .startSpan();
    try (Scope s = span.makeCurrent()) {
        processMessage(record);
    } finally { span.end(); }
}
```

---

## 4. Observar

### 4.1 Instrumentação Customizada Eficiente

```java
// OtelInstrumentation.java — padrões corretos de instrumentação

import io.opentelemetry.api.*;
import io.opentelemetry.api.trace.*;
import io.opentelemetry.api.metrics.*;
import io.opentelemetry.context.*;
import io.opentelemetry.context.propagation.*;

public class OtelInstrumentation {
    
    // Tracer e Meter são thread-safe e reutilizáveis — criar uma vez!
    private static final Tracer tracer = GlobalOpenTelemetry
        .getTracer("com.example.OrderService", "1.0.0");
    
    private static final Meter meter = GlobalOpenTelemetry
        .getMeter("com.example.OrderService");
    
    // Métricas customizadas
    private static final LongCounter ordersProcessed = meter
        .counterBuilder("orders.processed")
        .setDescription("Total orders processed")
        .setUnit("{orders}")
        .build();
    
    private static final LongHistogram orderProcessingTime = meter
        .histogramBuilder("orders.processing.time")
        .setDescription("Order processing duration")
        .setUnit("ms")
        .ofLongs()
        .build();
    
    private static final ObservableGauge<Long> queueDepth = meter
        .gaugeBuilder("orders.queue.depth")
        .setDescription("Current queue depth")
        .ofLongs()
        .buildWithCallback(measurement -> 
            measurement.record(getQueueDepth(), Attributes.empty()));
    
    // Span com atributos semânticos
    public OrderResult processOrder(Order order) {
        Span span = tracer.spanBuilder("order.process")
            .setSpanKind(SpanKind.INTERNAL)
            // Atributos semânticos OTel:
            .setAttribute("order.id", order.getId())
            .setAttribute("order.tenant", order.getTenantId())
            .setAttribute("order.items.count", order.getItems().size())
            .startSpan();
        
        long start = System.currentTimeMillis();
        
        try (Scope scope = span.makeCurrent()) {
            OrderResult result = doProcessOrder(order);
            
            // Adicionar atributos no resultado
            span.setAttribute("order.total_value", result.getTotalValue());
            span.setAttribute("order.status", result.getStatus().name());
            
            // Métricas
            ordersProcessed.add(1,
                Attributes.of(
                    AttributeKey.stringKey("tenant"), order.getTenantId(),
                    AttributeKey.stringKey("status"), result.getStatus().name()
                ));
            
            return result;
            
        } catch (Exception e) {
            // Registrar exceção no span
            span.recordException(e);
            span.setStatus(StatusCode.ERROR, e.getMessage());
            throw e;
        } finally {
            long elapsed = System.currentTimeMillis() - start;
            orderProcessingTime.record(elapsed,
                Attributes.of(AttributeKey.stringKey("tenant"), order.getTenantId()));
            span.end();
        }
    }
    
    // Subspan para operação interna
    private ValidationResult validate(Order order) {
        Span span = tracer.spanBuilder("order.validate")
            .setAttribute("validator.version", "2.0")
            .startSpan();
        try (Scope scope = span.makeCurrent()) {
            return performValidation(order);
        } finally {
            span.end();
        }
    }
    
    // Span para operação async com propagação de contexto
    private CompletableFuture<Void> publishEvent(OrderEvent event) {
        // Captura contexto ANTES de async (enquanto ainda no scope correto)
        Context capturedContext = Context.current();
        
        return CompletableFuture.runAsync(() -> {
            // Restaura contexto na thread async
            try (Scope scope = capturedContext.makeCurrent()) {
                Span span = tracer.spanBuilder("event.publish")
                    .setAttribute("event.type", event.getType())
                    .startSpan();
                try (Scope s = span.makeCurrent()) {
                    kafkaProducer.send(event);
                } finally { span.end(); }
            }
        }, asyncExecutor);
    }
    
    static long getQueueDepth() { return 0L; /* implementação real */ }
    OrderResult doProcessOrder(Order order) { return null; /* impl */ }
    ValidationResult performValidation(Order order) { return null; /* impl */ }
    static Object kafkaProducer = null;
    static Object asyncExecutor = null;
}
```

---

## 5. Medir

### 5.1 Correlação Trace + GC Metrics

```java
// CorrelatedObservability.java
// Correlaciona spans de negócio com eventos de GC para diagnóstico

import io.opentelemetry.api.*;
import io.opentelemetry.api.trace.*;
import io.opentelemetry.api.metrics.*;
import java.lang.management.*;
import java.util.*;

public class CorrelatedObservability {
    
    static final Tracer tracer = GlobalOpenTelemetry.getTracer("correlated-observability");
    static final Meter meter = GlobalOpenTelemetry.getMeter("correlated-observability");
    
    // Exportar métricas de GC como OTel metrics
    static void setupGCMetrics() {
        for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
            String gcName = gc.getName().replace(" ", "_").toLowerCase();
            
            // Contador de GC collections
            meter.counterBuilder("jvm.gc.collections")
                .setDescription("Number of GC collections")
                .setUnit("{collections}")
                .buildWithCallback(m -> m.record(
                    gc.getCollectionCount(),
                    Attributes.of(AttributeKey.stringKey("gc.name"), gc.getName())
                ));
            
            // Tempo total de GC
            meter.counterBuilder("jvm.gc.time")
                .setDescription("Total GC time")
                .setUnit("ms")
                .buildWithCallback(m -> m.record(
                    gc.getCollectionTime(),
                    Attributes.of(AttributeKey.stringKey("gc.name"), gc.getName())
                ));
        }
        
        // Heap usage
        MemoryMXBean memory = ManagementFactory.getMemoryMXBean();
        meter.gaugeBuilder("jvm.heap.used")
            .setDescription("Heap memory used")
            .setUnit("bytes")
            .ofLongs()
            .buildWithCallback(m -> m.record(memory.getHeapMemoryUsage().getUsed()));
        
        meter.gaugeBuilder("jvm.heap.committed")
            .setDescription("Heap memory committed")
            .setUnit("bytes")
            .ofLongs()
            .buildWithCallback(m -> m.record(memory.getHeapMemoryUsage().getCommitted()));
    }
    
    // Adicionar GC info a spans de negócio (para correlação)
    static void addGCInfoToSpan(Span span) {
        long totalGC = ManagementFactory.getGarbageCollectorMXBeans()
            .stream().mapToLong(GarbageCollectorMXBean::getCollectionCount).sum();
        long totalGCTime = ManagementFactory.getGarbageCollectorMXBeans()
            .stream().mapToLong(GarbageCollectorMXBean::getCollectionTime).sum();
        
        span.setAttribute("jvm.gc.total_collections", totalGC);
        span.setAttribute("jvm.gc.total_time_ms", totalGCTime);
    }
    
    // Span que detecta GC durante sua execução
    public static <T> T withGCAwareSpan(String name, java.util.function.Supplier<T> operation) {
        long gcBefore = totalGCTime();
        
        Span span = tracer.spanBuilder(name).startSpan();
        try (Scope scope = span.makeCurrent()) {
            T result = operation.get();
            
            long gcDuring = totalGCTime() - gcBefore;
            if (gcDuring > 0) {
                span.setAttribute("jvm.gc.time_during_span_ms", gcDuring);
                span.addEvent("gc-occurred", Attributes.of(
                    AttributeKey.longKey("gc_time_ms"), gcDuring
                ));
            }
            
            return result;
        } finally {
            span.end();
        }
    }
    
    static long totalGCTime() {
        return ManagementFactory.getGarbageCollectorMXBeans()
            .stream().mapToLong(GarbageCollectorMXBean::getCollectionTime).sum();
    }
}
```

---

## 6. Tuning

### 6.1 Sampling Strategies

```java
// Sampling: controla quais traces são coletados
// 100% = overhead máximo
// 1% = perde eventos raros mas importante

// Padrão: ParentBased + TraceIdRatioBased
SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
    .setSampler(
        // 10% dos traces, mas sempre coleta se parent foi amostrado
        Sampler.parentBased(Sampler.traceIdRatioBased(0.10))
    )
    .build();

// Para ambientes críticos: tail-based sampling
// Coletar 1% normal, mas 100% de traces com erro ou latência > 1s
// Requer: OpenTelemetry Collector com tail_sampling processor
// Configuração no otel-collector-config.yaml:
// processors:
//   tail_sampling:
//     decision_wait: 10s
//     policies:
//       - name: errors-policy
//         type: status_code
//         status_code: {status_codes: [ERROR]}
//       - name: latency-policy
//         type: latency
//         latency: {threshold_ms: 1000}
//       - name: rate-limiting-policy
//         type: rate_limiting
//         rate_limiting: {spans_per_second: 100}
```

### 6.2 Baggage — Propagação de Dados de Negócio

```java
// Baggage: metadados propagados por todo o trace (não apenas por span)
// Uso: tenant ID, feature flags, correlation IDs de negócio

import io.opentelemetry.api.baggage.*;

// Setar no início do request
Baggage baggage = Baggage.builder()
    .put("tenant.id", tenantId)
    .put("feature.new_pricing", "true")
    .build();

try (Scope scope = baggage.storeInContext(Context.current()).makeCurrent()) {
    // Todo código downstream pode ler:
    String tenant = Baggage.current().getEntryValue("tenant.id");
    // E é propagado via HTTP/Kafka headers automaticamente
}

// ATENÇÃO: Baggage é propagado para sistemas downstream!
// Não coloque dados sensíveis (PII, secrets) em Baggage
```

---

## 7. Anti-Patterns

### 7.1 Criar Tracer em Cada Chamada de Método

```java
// RUIM: overhead de lookup a cada chamada
public void processOrder(Order order) {
    Tracer tracer = GlobalOpenTelemetry.getTracer("com.example");  // lookup todo request!
    Span span = tracer.spanBuilder("process").startSpan();
    // ...
}

// BOM: Tracer como campo estático/final
private static final Tracer TRACER = 
    GlobalOpenTelemetry.getTracer("com.example.service", "1.0.0");

public void processOrder(Order order) {
    Span span = TRACER.spanBuilder("process").startSpan();
    // ...
}
```

### 7.2 Esquecer de Fechar Spans

```java
// RUIM: span nunca termina → trace incompleto + memory leak
try (Scope scope = span.makeCurrent()) {
    processOrder(order);
    span.end();  // E se processOrder lança exception? span.end() não é chamado!
}

// BOM: always em finally
Span span = tracer.spanBuilder("process").startSpan();
try (Scope scope = span.makeCurrent()) {
    processOrder(order);
} catch (Exception e) {
    span.recordException(e);
    span.setStatus(StatusCode.ERROR, e.getMessage());
    throw e;
} finally {
    span.end();  // SEMPRE executado
}
```

### 7.3 Ignorar Context em Código Async

```java
// RUIM: contexto perdido em thread async
Span parentSpan = tracer.spanBuilder("parent").startSpan();
try (Scope scope = parentSpan.makeCurrent()) {
    CompletableFuture.runAsync(() -> {
        // Context.current() pode ser Context.root() aqui!
        // (depende do executor e de como threads são criadas)
        Span child = tracer.spanBuilder("child").startSpan();
        // child pode ser um span raiz isolado, não filho do parent!
    });
}

// BOM: propagar contexto explicitamente
Context ctx = Context.current();
CompletableFuture.runAsync(() -> {
    try (Scope scope = ctx.makeCurrent()) {
        Span child = tracer.spanBuilder("child").startSpan();
        // Agora é filho correto do parent
    }
});
```

---

## 8. War Stories

### 8.1 O Trace que Revelou o Gargalo Invisível

**Contexto:** Endpoint de checkout com P99 de 800ms. Todas as queries individuais pareciam rápidas (<50ms). Engenheiros não conseguiam encontrar o gargalo.

**Instrumentação customizada adicionada:**
```java
// Adicionado spans para cada etapa interna:
span("validate.schema")
span("calculate.pricing")  
span("check.inventory")  
span("apply.promotions")  
span("create.order.record")  
span("publish.event")
```

**Trace viewer revelou:**
```
checkout (800ms)
├── validate.schema (5ms)
├── calculate.pricing (12ms)
├── check.inventory (8ms)
├── apply.promotions (760ms!)  ← AQUI!
│   ├── fetch.promotions.for.user (3ms)
│   ├── fetch.promotions.for.cart (2ms)
│   └── [loop: 380 iterations] evaluate.promotion.rule (2ms × 380 = 760ms)
└── create.order.record (5ms)
```

**Root cause:** Para cada item no carrinho × cada promoção ativa = O(n²). Para usuário com 20 itens e 19 promoções ativas → 380 avaliações.

**Fix:** Pre-filter + cache de promoções elegíveis. Checkout: 800ms → 45ms.

---

## 9. Lab Prático

```java
// OtelLab.java — setup básico sem servidor (usando console exporter)
// Adicionar ao pom.xml:
//   opentelemetry-sdk, opentelemetry-exporter-logging

import io.opentelemetry.sdk.*;
import io.opentelemetry.sdk.trace.*;
import io.opentelemetry.sdk.trace.export.*;
import io.opentelemetry.exporter.logging.*;
import io.opentelemetry.api.*;
import io.opentelemetry.api.trace.*;
import io.opentelemetry.context.*;

public class OtelLab {
    
    public static void main(String[] args) throws Exception {
        // Setup com console exporter (para ver spans no stdout)
        SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
            .addSpanProcessor(SimpleSpanProcessor.create(
                LoggingSpanExporter.create()))
            .build();
        
        OpenTelemetrySdk sdk = OpenTelemetrySdk.builder()
            .setTracerProvider(tracerProvider)
            .buildAndRegisterGlobal();
        
        Tracer tracer = sdk.getTracer("otel-lab", "1.0");
        
        // Span raiz
        Span root = tracer.spanBuilder("process-order")
            .setAttribute("order.id", "ORD-001")
            .setAttribute("order.tenant", "acme")
            .startSpan();
        
        try (Scope scope = root.makeCurrent()) {
            Thread.sleep(10);  // simula trabalho
            
            // Subspan: validate
            Span validate = tracer.spanBuilder("validate-schema").startSpan();
            try (Scope s = validate.makeCurrent()) {
                Thread.sleep(5);
            } finally { validate.end(); }
            
            // Subspan: pricing (com erro simulado)
            Span pricing = tracer.spanBuilder("calculate-pricing").startSpan();
            try (Scope s = pricing.makeCurrent()) {
                Thread.sleep(20);
                pricing.setAttribute("pricing.items", 5);
                pricing.setAttribute("pricing.total", 149.99);
            } finally { pricing.end(); }
            
            // Propagação para thread async
            Context ctx = Context.current();
            Thread asyncThread = Thread.ofPlatform().start(() -> {
                try (Scope s = ctx.makeCurrent()) {
                    Span async = tracer.spanBuilder("publish-event")
                        .setAttribute("event.type", "order.created")
                        .startSpan();
                    try (Scope as = async.makeCurrent()) {
                        Thread.sleep(30);
                    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                    finally { async.end(); }
                }
            });
            asyncThread.join();
            
        } catch (Exception e) {
            root.recordException(e);
            root.setStatus(StatusCode.ERROR, e.getMessage());
        } finally {
            root.end();
        }
        
        sdk.shutdown();
        System.out.println("\nVeja os spans acima. Em produção: envie para Jaeger/Tempo.");
    }
}
```

**Exercícios:**
1. Adicione um span para operação que propositalmente lança exceção — veja o error na saída
2. Adicione Baggage com tenant ID e leia-o de dentro de um subspan
3. Modifique o exemplo para usar `CompletableFuture` e confirme que o context se propaga

---

## 10. Leitura Canônica

- **OpenTelemetry Specification:** opentelemetry.io/docs/specs/
- **OpenTelemetry Java docs:** opentelemetry.io/docs/languages/java/
- **W3C TraceContext specification:** w3.org/TR/trace-context/
- **Charity Majors — Observability Engineering** (O'Reilly, 2022)
- **Grafana Tempo + Pyroscope correlation:** grafana.com/docs/tempo/latest/metrics-generator/

---

## 11. Auto-Avaliação

1. O que é W3C TraceContext e quais headers HTTP ele define?
2. Por que é necessário capturar `Context.current()` antes de uma operação async?
3. Qual a diferença entre atributos de Span e Baggage em termos de escopo e propagação?
4. O que é tail-based sampling e quando ele tem vantagem sobre head-based sampling?
5. Por que `Tracer` e `Meter` devem ser campos estáticos e não criados a cada chamada?

<details>
<summary>Gabarito</summary>

1. W3C TraceContext é um padrão web para propagação de contexto de trace entre serviços. Define dois headers HTTP: **traceparent** (`00-<traceId>-<parentSpanId>-<flags>`, ex: `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`) que identifica o trace e o span pai, e **tracestate** (pares chave=valor para dados de vendors específicos, como amostragem de fornecedor específico). Todos os sistemas OTel-compatíveis lêem e escrevem esses headers.

2. `Context.current()` retorna o contexto ativo da thread ATUAL no momento da chamada. Em código async, a tarefa será executada em uma thread diferente, que pode ter um contexto diferente (ou nenhum). Capturando o contexto antes de submeter a task, você cria um "snapshot" do contexto da thread chamadora, que pode ser restaurado na thread worker via `capturedContext.makeCurrent()`. Se não fizer isso, `Context.current()` na thread worker pode retornar `Context.root()` (contexto vazio) ou o contexto de outra operação naquela thread.

3. **Atributos de Span**: associados a um span específico, visíveis apenas dentro daquele span no trace viewer. Não são propagados para serviços downstream. Usados para dados de contexto do trabalho específico (duração de query, contagem de itens, valores de negócio). **Baggage**: propagado via HTTP/Kafka headers para TODOS os serviços downstream no trace. Disponível em qualquer ponto do trace (leitura via `Baggage.current().getEntryValue("key")`). Usado para contexto que precisa fluir pelo sistema (tenant ID, correlation ID). Cuidado: Baggage vai para sistemas externos, não coloque dados sensíveis.

4. **Head-based sampling**: decisão de amostrar é tomada no início do trace (no primeiro span). Simples e sem overhead de buffer, mas não pode usar informações do trace completo. Um trace que se torna lento ou falha pode ter sido descartado na decisão de sampling. **Tail-based sampling**: coleta TODOS os traces (ou sample alto), toma a decisão após o trace completar com base em critérios como: tem erro? tem latência > threshold? é de usuário VIP? Muito mais poderoso para capturar traces interessantes, mas requer buffer e processamento no collector.

5. Tracer e Meter lookup envolvem procura em um registry de providers, criação de objetos, validação de nomes e versões. Mesmo sendo rápido (nanosegundos), em código chamado milhões de vezes por segundo é overhead desnecessário. Tracer e Meter são thread-safe e imutáveis por design — podem ser compartilhados entre threads livremente. Como campos estáticos `final`, são inicializados uma vez na carga da classe e reutilizados sem overhead de lookup.

</details>
