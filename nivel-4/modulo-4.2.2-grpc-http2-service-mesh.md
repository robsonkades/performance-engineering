# Módulo 4.2.2 — Performance de Comunicação: gRPC, HTTP/2, Service Mesh

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Quantificar o impacto de overhead de protocolos (JSON/REST vs gRPC/Protobuf) em sistemas de alta carga
- Configurar HTTP/2 corretamente para evitar head-of-line blocking e maximizar multiplexing
- Diagnosticar problemas de performance introduzidos por service meshes (Envoy/Istio/Linkerd)
- Escolher estratégias de compressão e streaming com base no perfil de carga
- Medir e otimizar o overhead de TLS em conexões de alta frequência

**Pré-requisitos:** Módulos 3.7.2 (TCP tuning), 4.2.1 (distributed tracing)

---

## 2. Comparativo de Protocolos: O Custo do Overhead

### Anatomia do overhead por protocolo

```
REST/JSON (HTTP/1.1):
  Headers HTTP: 200–800 bytes (sem compressão)
  Body JSON: payload + overhead de serialização (~3–5x vs binário)
  Conexão: nova por requisição (ou keep-alive com pool)
  Latência de serialização: ~5–50μs por objeto
  
gRPC (HTTP/2 + Protobuf):
  Headers HTTP/2: 10–50 bytes (HPACK comprimido, incrementais)
  Body Protobuf: payload binário compacto
  Conexão: multiplexada (N streams sobre 1 conexão TCP)
  Latência de serialização: ~0.5–5μs por objeto
  
GraphQL (HTTP/1.1 ou HTTP/2):
  Headers: similar ao REST
  Body: JSON verboso (overhead de schema inline)
  Vantagem: redução de round trips (N queries → 1)
  
WebSockets:
  Handshake: HTTP upgrade (uma vez)
  Frames: 2–14 bytes de overhead por mensagem
  Ideal para: notificações push, streams bidirecionais
```

### Benchmark comparativo: REST vs gRPC

```java
// ProtocolBenchmark.java

import org.openjdk.jmh.annotations.*;
import java.util.concurrent.TimeUnit;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Warmup(iterations = 3, time = 5)
@Measurement(iterations = 5, time = 10)
@Fork(1)
public class ProtocolBenchmark {
    
    // Simula overhead de serialização (sem I/O real — mede apenas codec)
    
    @Benchmark
    public byte[] jsonSerialization(JsonState state) {
        // ObjectMapper.writeValueAsBytes — inclui reflexão e string encoding
        return state.mapper.writeValueAsBytes(state.order);
    }
    
    @Benchmark
    public byte[] protobufSerialization(ProtobufState state) {
        // Protobuf gerado — sem reflexão, codegen compilado
        return state.orderProto.toByteArray();
    }
    
    @Benchmark
    public OrderEntity jsonDeserialization(JsonState state) throws Exception {
        return state.mapper.readValue(state.jsonBytes, OrderEntity.class);
    }
    
    @Benchmark
    public OrderProto.Order protobufDeserialization(ProtobufState state) throws Exception {
        return OrderProto.Order.parseFrom(state.protoBytes);
    }
    
    @State(Scope.Thread)
    public static class JsonState {
        com.fasterxml.jackson.databind.ObjectMapper mapper;
        OrderEntity order;
        byte[] jsonBytes;
        
        @Setup
        public void setup() throws Exception {
            mapper = new com.fasterxml.jackson.databind.ObjectMapper();
            order = createSampleOrder();
            jsonBytes = mapper.writeValueAsBytes(order);
            System.out.printf("JSON size: %d bytes%n", jsonBytes.length);
        }
    }
    
    @State(Scope.Thread)
    public static class ProtobufState {
        OrderProto.Order orderProto;
        byte[] protoBytes;
        
        @Setup
        public void setup() {
            orderProto = createSampleProtoOrder();
            protoBytes = orderProto.toByteArray();
            System.out.printf("Protobuf size: %d bytes%n", protoBytes.length);
        }
    }
    
    static OrderEntity createSampleOrder() {
        return new OrderEntity(
            "order-12345",
            "customer-789",
            List.of(
                new OrderItem("prod-001", "Product A", 2, 29.99),
                new OrderItem("prod-002", "Product B", 1, 49.99)
            ),
            "CONFIRMED",
            Instant.now()
        );
    }
}

/*
Resultados típicos (JDK 21, servidor moderno):

Benchmark                           Mode  Cnt      Score    Error  Units
ProtocolBenchmark.jsonSerialization  thrpt   5   890,341 ± 15,234  ops/s
ProtocolBenchmark.protoSerialization thrpt   5  5,234,567 ± 98,432  ops/s  ← ~6x mais rápido
ProtocolBenchmark.jsonDeserialization thrpt  5   445,123 ± 8,765   ops/s
ProtocolBenchmark.protoDeserialization thrpt 5  2,890,456 ± 45,321  ops/s  ← ~6.5x mais rápido

Tamanho do payload (mesmo objeto):
  JSON: 287 bytes
  Protobuf: 82 bytes  ← 3.5x menor

Com payload de 100 objetos:
  JSON: 28,700 bytes
  Protobuf: 7,800 bytes  ← ainda mais compacto em escala
*/
```

---

## 3. HTTP/2: Multiplexing e Head-of-Line Blocking

### O que o HTTP/2 realmente resolve (e não resolve)

**HTTP/1.1 problemas:**
- Cada request precisa de sua própria conexão (ou aguardar na fila da conexão keep-alive)
- Head-of-line blocking no nível de protocolo: requisição lenta bloqueia as demais

**HTTP/2 solução:**
- Multiplexing: N streams concorrentes sobre 1 conexão TCP
- HPACK: compressão de headers incremental (headers repetidos custam ~0 bytes)
- Server push: enviar recursos antes de serem solicitados

**HTTP/2 problema residual:**
- Head-of-line blocking no nível TCP: perda de um pacote bloqueia TODOS os streams
- HTTP/3 (QUIC) resolve isso com UDP + streams independentes por pacote

```java
// Http2ClientConfig.java — configuração correta do HTTP/2 no Java

import java.net.http.*;
import java.net.URI;
import java.time.Duration;
import java.util.*;
import java.util.concurrent.*;

public class OptimizedHttp2Client {
    
    private final HttpClient client;
    
    public OptimizedHttp2Client() {
        this.client = HttpClient.newBuilder()
            // HTTP/2 com fallback para HTTP/1.1
            .version(HttpClient.Version.HTTP_2)
            
            // Pool de conexões: reutiliza a mesma conexão TCP para múltiplos requests
            // Java HttpClient gerencia isso automaticamente com HTTP/2
            
            // Timeout de conexão (não de read/write)
            .connectTimeout(Duration.ofSeconds(5))
            
            // Executor dedicado para não bloquear ForkJoinPool
            .executor(Executors.newVirtualThreadPerTaskExecutor())
            
            .build();
    }
    
    // Multiplexing: envia N requests concorrentemente sobre a mesma conexão
    public <T> List<T> concurrentRequests(
        List<String> urls,
        java.util.function.Function<String, T> responseMapper
    ) throws Exception {
        List<CompletableFuture<T>> futures = urls.stream()
            .map(url -> client
                .sendAsync(
                    HttpRequest.newBuilder(URI.create(url))
                        .GET()
                        .timeout(Duration.ofSeconds(10))
                        .build(),
                    HttpResponse.BodyHandlers.ofString()
                )
                .thenApply(resp -> responseMapper.apply(resp.body()))
            )
            .toList();
        
        return CompletableFuture.allOf(futures.toArray(CompletableFuture[]::new))
            .thenApply(v -> futures.stream()
                .map(CompletableFuture::join)
                .toList()
            )
            .get(30, TimeUnit.SECONDS);
    }
    
    // Diagnóstico: verificar se HTTP/2 está sendo usado
    public void diagnose(String url) throws Exception {
        var response = client.send(
            HttpRequest.newBuilder(URI.create(url)).GET().build(),
            HttpResponse.BodyHandlers.ofString()
        );
        System.out.printf("URL: %s%n", url);
        System.out.printf("HTTP Version: %s%n", response.version());
        System.out.printf("Status: %d%n", response.statusCode());
        System.out.printf("Content-Length: %s%n", 
            response.headers().firstValue("content-length").orElse("unknown"));
    }
}
```

### Configuração do servidor HTTP/2 (Spring Boot)

```yaml
# application.yml — Spring Boot com HTTP/2

server:
  http2:
    enabled: true
  ssl:
    enabled: true         # HTTP/2 requer TLS em browsers (h2), mas não em gRPC
    key-store: classpath:server.p12
    key-store-password: changeit
    key-store-type: PKCS12
  
  # Tuning de conexões HTTP/2
  netty:
    # Número máximo de streams concorrentes por conexão
    # Default do H2: 100 (pode aumentar para APIs internas)
    max-concurrent-streams: 256
    
    # Janela de flow control HTTP/2 (padrão: 65535 bytes = muito pequeno)
    # Para grandes payloads, aumentar:
    initial-window-size: 10485760  # 10MB
```

---

## 4. gRPC: Performance e Patterns

### Configuração de canal gRPC otimizado

```java
// GrpcClientConfig.java

import io.grpc.*;
import io.grpc.netty.shaded.io.grpc.netty.NettyChannelBuilder;
import io.grpc.netty.shaded.io.netty.handler.ssl.*;
import java.util.concurrent.TimeUnit;

public class OptimizedGrpcChannel {
    
    public static ManagedChannel create(String host, int port) {
        return NettyChannelBuilder.forAddress(host, port)
            // TLS com ALPN para HTTP/2 negotiation
            .useTransportSecurity()
            
            // Keep-alive: mantém conexão ativa mesmo sem tráfego
            // Evita penalidade de nova conexão TCP + TLS handshake
            .keepAliveTime(30, TimeUnit.SECONDS)
            .keepAliveTimeout(10, TimeUnit.SECONDS)
            .keepAliveWithoutCalls(true)
            
            // Tamanho máximo de mensagem (protege contra ataques e erros)
            .maxInboundMessageSize(64 * 1024 * 1024)  // 64MB
            .maxInboundMetadataSize(8 * 1024)          // 8KB para headers
            
            // Flow control: janela de recepção HTTP/2
            .flowControlWindow(4 * 1024 * 1024)  // 4MB
            
            // Connection pool: múltiplos canais para melhor throughput
            // (cada canal = 1 conexão TCP em gRPC Java)
            .build();
    }
    
    // Pool de canais para alta concorrência
    public static class GrpcChannelPool {
        private final ManagedChannel[] channels;
        private final java.util.concurrent.atomic.AtomicInteger counter = 
            new java.util.concurrent.atomic.AtomicInteger();
        
        public GrpcChannelPool(String host, int port, int poolSize) {
            channels = new ManagedChannel[poolSize];
            for (int i = 0; i < poolSize; i++) {
                channels[i] = create(host, port);
            }
        }
        
        public ManagedChannel next() {
            int idx = Math.abs(counter.getAndIncrement() % channels.length);
            return channels[idx];
        }
    }
}
```

### Streaming bidirecional para alta performance

```java
// BidirectionalStreamingService.java — gRPC streaming para alto throughput

import io.grpc.stub.StreamObserver;

// Proto gerado:
// service OrderService {
//   rpc ProcessOrders(stream OrderRequest) returns (stream OrderResponse);
// }

public class OrderStreamingService extends OrderServiceGrpc.OrderServiceImplBase {
    
    @Override
    public StreamObserver<OrderRequest> processOrders(StreamObserver<OrderResponse> responseObserver) {
        return new StreamObserver<OrderRequest>() {
            private int count = 0;
            
            @Override
            public void onNext(OrderRequest request) {
                count++;
                // Processa e responde imediatamente (não aguarda todos os requests)
                OrderResponse response = processOrder(request);
                responseObserver.onNext(response);
                
                // Backpressure manual: notifica o client a pausar se necessário
                // (gRPC gerencia flow control automaticamente via HTTP/2)
            }
            
            @Override
            public void onError(Throwable t) {
                System.err.printf("Stream error após %d requests: %s%n", count, t.getMessage());
                responseObserver.onError(t);
            }
            
            @Override
            public void onCompleted() {
                System.out.printf("Stream completo: %d orders processados%n", count);
                responseObserver.onCompleted();
            }
        };
    }
}

// Cliente de streaming
public class OrderStreamingClient {
    
    public void streamOrders(OrderServiceGrpc.OrderServiceStub stub, List<Order> orders) {
        CountDownLatch latch = new CountDownLatch(1);
        List<OrderResult> results = new ArrayList<>();
        
        StreamObserver<OrderRequest> requestObserver = stub.processOrders(
            new StreamObserver<OrderResponse>() {
                @Override
                public void onNext(OrderResponse response) {
                    results.add(new OrderResult(response.getOrderId(), response.getStatus()));
                }
                
                @Override
                public void onError(Throwable t) {
                    System.err.println("Erro no streaming: " + t.getMessage());
                    latch.countDown();
                }
                
                @Override
                public void onCompleted() {
                    System.out.printf("Recebidos %d resultados%n", results.size());
                    latch.countDown();
                }
            }
        );
        
        // Envia todos os orders pelo stream (sem aguardar resposta de cada um)
        for (Order order : orders) {
            requestObserver.onNext(OrderRequest.newBuilder()
                .setOrderId(order.getId())
                .setCustomerId(order.getCustomerId())
                .build());
        }
        requestObserver.onCompleted();
        
        latch.await(30, TimeUnit.SECONDS);
    }
}
```

### gRPC vs REST: quando usar cada um

| Critério | gRPC | REST/JSON |
|----------|------|-----------|
| Throughput interno | Superior (3–6x) | Adequado |
| Legibilidade humana | Baixa (binário) | Alta |
| Ecosistema de ferramentas | Crescendo | Maduro |
| Streaming bidirecional | Nativo | Workarounds (SSE, WS) |
| Compatibilidade de browsers | Limitada (grpc-web) | Total |
| Contrato de API (Schema) | Protobuf obrigatório | Opcional (OpenAPI) |
| Debugging sem ferramentas | Difícil | Fácil (curl, Postman) |
| **Recomendação** | Comunicação interna entre serviços | APIs públicas e externas |

---

## 5. Service Mesh: Overhead e Otimizações

### O custo do sidecar proxy

Istio/Envoy intercepta todo o tráfego via sidecar, introduzindo latência e consumo de CPU/memória:

```
Request flow sem service mesh:
  Client → Server
  Latência: RTT + processing

Request flow com service mesh (Envoy sidecar):
  Client → Envoy (client) → Envoy (server) → Server
  Latência: RTT + 2× Envoy processing (~0.5–2ms por salto)
  CPU extra: ~5–15% por pod (coleta de telemetria, mTLS, circuit breaking)
  Memória extra: ~80–150MB por pod (Envoy + xDS config)
```

### Diagnóstico de overhead do service mesh

```bash
# Medir latência com e sem sidecar

# Sem sidecar (modo bypass):
kubectl annotate pod my-pod traffic.sidecar.istio.io/excludeOutboundPorts="8080"
ab -n 10000 -c 100 http://service:8080/api/ping

# Com sidecar ativo:
kubectl annotate pod my-pod traffic.sidecar.istio.io/excludeOutboundPorts-
ab -n 10000 -c 100 http://service:8080/api/ping

# Ver métricas do Envoy:
kubectl exec -it my-pod -c istio-proxy -- curl localhost:15000/stats/prometheus | \
  grep -E "downstream_rq_time|upstream_rq_time"

# Verificar CPU do sidecar:
kubectl top pod my-pod --containers
```

### Otimizações específicas para service mesh

```yaml
# istio-optimization.yml

apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: checkout-service
spec:
  host: checkout-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 200
      http:
        http2MaxRequests: 1000      # máximo de requests H2 simultâneos
        maxRequestsPerConnection: 100  # evita conexões muito longas
        h2UpgradePolicy: UPGRADE    # forçar HTTP/2
    
    # Circuit breaker integrado ao Envoy
    outlierDetection:
      consecutiveGatewayErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
    
    # Retry com backoff (cuidado: pode amplificar carga!)
    retryPolicy:
      attempts: 2
      perTryTimeout: 3s
      retryOn: "5xx,connect-failure,retriable-4xx"
```

```yaml
# peer-authentication-mtls.yml — mTLS com impact na CPU

apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    # STRICT: exige mTLS (mais seguro, overhead de ~10% CPU por handshake)
    # PERMISSIVE: aceita plain text (transição, menor overhead)
    mode: STRICT
```

### Quando o service mesh não vale o custo

Para microsserviços com latência < 5ms (ex: cache, lookup rápido), o overhead do Envoy de ~0.5ms representa 10%+ da latência total. Nesse caso, considerar:

1. **eBPF-based mesh (Cilium, Calico eBPF):** processa tráfego no kernel sem sidecar, overhead < 0.1ms
2. **Library-based mesh (linkerd2-proxy via Rust):** menor footprint que Envoy
3. **Sem mesh para serviços internos específicos:** excluir namespaces de alta performance

```yaml
# Excluir namespace do Istio para serviços de ultra-baixa latência
apiVersion: v1
kind: Namespace
metadata:
  name: high-performance
  labels:
    istio-injection: disabled  # sem sidecar neste namespace
```

---

## 6. TLS: Overhead e Otimizações

### O custo real do handshake TLS

```
TLS 1.2 handshake completo (full):
  2 RTTs + crypto operations
  CPU: RSA-2048 = ~1ms por handshake no servidor
  
TLS 1.3 handshake:
  1 RTT (com 0-RTT para reconexão: 0 RTTs!)
  CPU: ~0.3ms por handshake (ECDHE mais eficiente)
  
Com session resumption (TLS 1.2) ou session tickets (TLS 1.3):
  Elimina a troca de chaves (só 1 RTT)
  
Com HTTP/2 keep-alive:
  Handshake ocorre UMA vez por conexão — amortizado sobre N requests
  1000 requests via 1 conexão keepalive = 1 handshake / 1000 requests
```

```java
// TLSBenchmark.java — mede impacto do TLS

import javax.net.ssl.*;
import java.net.*;
import java.io.*;
import java.security.*;

public class TLSConnectionAnalysis {
    
    public static void measureHandshakeLatency(String host, int port, int iterations) throws Exception {
        SSLContext ctx = SSLContext.getInstance("TLSv1.3");
        ctx.init(null, null, null);
        SSLSocketFactory factory = ctx.getSocketFactory();
        
        long totalHandshakeNs = 0;
        long totalRequestNs = 0;
        
        for (int i = 0; i < iterations; i++) {
            long start = System.nanoTime();
            
            try (SSLSocket socket = (SSLSocket) factory.createSocket(host, port)) {
                socket.setEnabledProtocols(new String[]{"TLSv1.3"});
                
                // Força new handshake (sem session resumption)
                socket.startHandshake();
                long handshakeEnd = System.nanoTime();
                totalHandshakeNs += handshakeEnd - start;
                
                // Simula uma requisição HTTP/1.1 simples
                PrintWriter out = new PrintWriter(socket.getOutputStream());
                out.println("GET / HTTP/1.1");
                out.println("Host: " + host);
                out.println("Connection: close");
                out.println();
                out.flush();
                
                // Descarta resposta
                socket.getInputStream().transferTo(OutputStream.nullOutputStream());
                totalRequestNs += System.nanoTime() - handshakeEnd;
            }
        }
        
        System.out.printf("=== TLS Analysis (%d iterations) ===%n", iterations);
        System.out.printf("Handshake médio: %.2f ms%n", totalHandshakeNs / iterations / 1_000_000.0);
        System.out.printf("Request médio (após handshake): %.2f ms%n", totalRequestNs / iterations / 1_000_000.0);
        System.out.printf("Overhead TLS handshake: %.1f%% da latência total%n",
            100.0 * totalHandshakeNs / (totalHandshakeNs + totalRequestNs));
    }
    
    public static void demonstrateSessionResumption() {
        // TLS 1.3 com session tickets — handshake subsequente mais rápido
        System.out.println("""
            Configuração recomendada para alta performance:
            
            Servidor (Netty):
              sslContextBuilder
                .protocols("TLSv1.3")
                .ciphers(List.of(
                    "TLS_AES_128_GCM_SHA256",    // mais rápido
                    "TLS_AES_256_GCM_SHA384"
                ))
                .sessionCacheSize(10_000)
                .sessionTimeout(300);  // 5 minutos de session cache
            
            Cliente:
              # Reutilizar SSLContext entre conexões (não criar novo por request!)
              # Java HttpClient gerencia isso automaticamente
            """);
    }
}
```

---

## 7. Laboratório Prático

### Lab 4.2.2: Comparativo de Protocolos com Métricas

```bash
# Parte 1: gRPC vs REST benchmark com ghz e ab

# Instalar ghz (benchmark para gRPC):
# https://ghz.sh/docs/install

# Benchmark REST
ab -n 100000 -c 100 -k \
   -H "Content-Type: application/json" \
   -p order.json \
   http://localhost:8080/api/orders

# Benchmark gRPC
ghz --call orders.v1.OrderService/CreateOrder \
    --data '{"customerId": "cust-1", "items": []}' \
    --concurrency 100 \
    --total 100000 \
    --format summary \
    localhost:9090

# Parte 2: HTTP/2 multiplexing vs HTTP/1.1

# Criar 100 requests paralelos HTTP/1.1 (10 conexões, 10 req/conn)
h2load -n 10000 -c 100 -m 1 http://localhost:8080/api/ping

# Criar 100 requests paralelos HTTP/2 (1 conexão, 100 streams)
h2load -n 10000 -c 1 -m 100 https://localhost:8443/api/ping

# Comparar: HTTP/2 com 1 conexão deve ter latência similar ao H1.1 com 100
```

```java
// ProtocolComparisonServer.java — servidor que suporta REST e gRPC simultaneamente

import org.springframework.boot.*;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;
import net.devh.boot.grpc.server.service.GrpcService;

@SpringBootApplication
public class ProtocolComparisonServer {
    public static void main(String[] args) {
        SpringApplication.run(ProtocolComparisonServer.class, args);
    }
}

@RestController
@RequestMapping("/api")
class RestOrderController {
    
    @PostMapping("/orders")
    public ResponseEntity<OrderResponse> createOrder(@RequestBody OrderRequest request) {
        // Mesma lógica de negócio do endpoint gRPC
        OrderResponse response = processOrder(request);
        return ResponseEntity.ok(response);
    }
    
    @GetMapping("/ping")
    public String ping() {
        return "pong";
    }
}

@GrpcService
class GrpcOrderService extends OrderServiceGrpc.OrderServiceImplBase {
    
    @Override
    public void createOrder(
        OrderProto.OrderRequest request,
        StreamObserver<OrderProto.OrderResponse> responseObserver
    ) {
        // Mesma lógica de negócio do endpoint REST
        OrderProto.OrderResponse response = processOrderProto(request);
        responseObserver.onNext(response);
        responseObserver.onCompleted();
    }
}
```

---

## 8. Erros Comuns e Como Evitá-los

### 1. HTTP/2 sem TLS em produção (H2C sem segurança)

**Problema:** HTTP/2 cleartext (h2c) para microserviços internos — sem mTLS, o tráfego entre pods não é autenticado nem criptografado.

**Solução:** Usar mTLS via service mesh (Istio/Linkerd) ou TLS gerenciado por cert-manager. O custo de CPU do mTLS é insignificante comparado ao risco.

### 2. gRPC timeout não propagado

**Problema:** Cliente define timeout de 5s, mas o serviço downstream não recebe esse deadline — continua processando após o cliente desistir, desperdiçando recursos.

**Solução:** gRPC propaga deadlines automaticamente via `Context`. Verificar `Context.current().getDeadline()` antes de operações caras.

### 3. Pool de canais gRPC com tamanho errado

**Problema:** Um único `ManagedChannel` gRPC = uma conexão TCP. Com 1000 RPS e P99 de 50ms, a concorrência máxima é 50 streams — geralmente suficiente. Mas alguns proxies limitam a 100 streams por conexão.

**Solução:** Monitorar `grpc.client.attempt.started` vs `grpc.client.attempt.sent_total`. Se houver queuing, aumentar pool de canais.

### 4. Compressão sempre ligada sem verificar payload

**Problema:** gRPC com compressão gzip para payloads de 100 bytes — custo de CPU sem ganho (dados pequenos não comprimem bem).

**Solução:** Compressão só vale para payloads > ~1KB. Para payloads menores, desabilitar: `CallOptions.DEFAULT.withCompression("identity")`.

### 5. Service mesh habilitado em jobs batch

**Problema:** Job batch que processa 1M registros tem todo o tráfego interceptado pelo sidecar Envoy, adicionando 0.5ms por operação = +500s de latência desnecessária.

**Solução:** Desabilitar sidecar em namespaces de jobs batch ou usar anotação `sidecar.istio.io/inject: "false"`.

---

## 9. Conexões com Outros Módulos

- **3.7.2 (TCP Tuning):** TCP_NODELAY, keepalive e buffer tuning fundamentais para HTTP/2 e gRPC
- **3.8.2 (Serialização):** Protobuf é o codec do gRPC — detalhes de wire format naquele módulo
- **4.2.1 (Distributed Tracing):** Propagação de contexto em gRPC via interceptors
- **4.3.1 (Kubernetes):** Service mesh é gerenciado no nível do cluster K8s

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- gRPC + Protobuf é 3–6x mais rápido que REST + JSON para comunicação interna — custo: menor legibilidade
- HTTP/2 multiplexing elimina o head-of-line blocking do protocolo mas não do TCP (resolvido pelo HTTP/3/QUIC)
- Service mesh adiciona 0.5–2ms por salto e 5–15% de CPU — imperceptível em serviços lentos, crítico em serviços sub-ms
- TLS 1.3 com session resumption amortiza o custo do handshake a quase zero com HTTP/2 keepalive
- Escolha de protocolo deve ser baseada em trade-offs medidos, não dogma

**Próximo módulo:** 4.2.3 — Cache Distribuído: Hazelcast, Redis, Caffeine em Escala aprofundará como eliminar chamadas de rede completamente para dados frequentemente acessados.
