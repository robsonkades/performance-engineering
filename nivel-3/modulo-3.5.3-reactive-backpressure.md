# Módulo 3.5.3 — Reactive e Backpressure: Project Reactor Internos

## 1. Motivação

Sistemas que consomem de fontes rápidas (Kafka, HTTP/2 com 100K rps, bancos em memória) precisam de um mecanismo para o consumidor sinalizar ao produtor: "devagar, não estou conseguindo acompanhar". Sem isso: OutOfMemoryError (buffer ilimitado) ou dados descartados silenciosamente.

**Backpressure** é o mecanismo de flow control que resolve isso. Project Reactor (base do Spring WebFlux) implementa o protocolo Reactive Streams, onde o subscriber solicita apenas o que consegue processar — eliminando buffers ilimitados e tornando o sistema resiliente a picos.

Este módulo disseca o protocolo Reactive Streams, os operadores internos do Reactor, e como identificar e resolver gargalos de backpressure.

---

## 2. Modelo Mental

```
SEM BACKPRESSURE (push model):
  Producer ────── item item item item item item ──────→ Consumer
                  (100K/s)                             (10K/s → OOM!)
  
COM BACKPRESSURE (demand-driven):
  Producer ←── request(1000) ── Consumer
  Producer ──── 1000 items ───→ Consumer
  Producer ←── request(1000) ── Consumer (quando pronto)
  Producer ──── 1000 items ───→ Consumer
  
  Consumer controla o ritmo — nunca mais do que consegue processar
  
Protocolo Reactive Streams (4 interfaces):
  Publisher<T>:   subscribe(Subscriber<T>) 
  Subscriber<T>:  onSubscribe(Subscription)
                  onNext(T item)
                  onError(Throwable)
                  onComplete()
  Subscription:   request(long n)  ← BACKPRESSURE
                  cancel()
  Processor<T,R>: Publisher<R> + Subscriber<T>
```

---

## 3. Mecânica Interna

### 3.1 Reactive Streams Protocol

```
Sequência de uma subscription correta:

Publisher                     Subscriber
    │                              │
    │←───── subscribe() ───────────│
    │                              │
    │────── onSubscribe(sub) ──────→│
    │                              │── sub.request(32) (pede 32 itens)
    │                              │
    │──────── onNext(item1) ───────→│
    │──────── onNext(item2) ───────→│
    │  ...×32                       │
    │                              │── sub.request(32) (pede mais 32)
    │──────── onNext(item33) ──────→│
    │  ...                         │
    │──────── onComplete() ────────→│ (ou onError se falhou)

Regras críticas do protocolo:
  - Publisher nunca envia mais que sub.request(n) permite
  - onNext, onError, onComplete são mutuamente exclusivos
  - Cancelar: Publisher para de enviar após cancel()
  - Thread safety: chamadas a subscriber são serializadas
```

### 3.2 Flux e Mono Internals

```
Flux = Publisher de 0..N elementos
Mono = Publisher de 0..1 elemento

Assembly vs Subscription time:
  Flux.just(1,2,3)           // assembly time: constrói grafo de operadores
      .map(x -> x * 2)       // não executa ainda!
      .filter(x -> x > 2)
      .subscribe(System.out::println)  // subscription time: inicia execução

Cada operador = nó no pipeline (assembly time):
  Flux.range(1,1000)  →  FluxRange
      .map(x -> x*2)  →  FluxMap(FluxRange)
      .filter(x>2)    →  FluxFilter(FluxMap(FluxRange))
      .subscribe()    →  inicia request(unbounded) ou request(prefetch)
      
Fusão de operadores (operator fusion):
  Reactor tenta fundir operadores adjacentes para evitar filas intermediárias
  ConditionalSubscriber: filter + map podem ser fundidos em zero-overhead
  SYNC fusion: quando operador é síncrono (não envolve I/O)
```

### 3.3 Schedulers e Thread Switching

```java
// publishOn: muda a thread de downstream a partir deste ponto
Flux.range(1, 1000)
    .map(this::cpuWork)             // thread de chamada
    .publishOn(Schedulers.boundedElastic())  // troca thread aqui
    .flatMap(this::ioWork)          // I/O thread pool
    .publishOn(Schedulers.parallel())
    .map(this::finalProcess)        // parallel thread pool
    .subscribe();

// subscribeOn: muda thread de upstream (onde a subscription ocorre)
Flux.range(1, 1000)
    .subscribeOn(Schedulers.boundedElastic())  // toda a source nesta thread
    .subscribe();

// Diferença:
// publishOn: afeta operadores DOWNSTREAM
// subscribeOn: afeta a SOURCE e operadores upstream (sem outros publishOn)

// Schedulers disponíveis:
Schedulers.immediate()         // thread atual (sem troca)
Schedulers.single()            // 1 thread dedicada
Schedulers.parallel()          // N threads (= CPUs) para CPU work
Schedulers.boundedElastic()    // pool elástico para I/O (padrão: 10× CPUs, max 100K tasks)
Schedulers.fromExecutorService(exec)  // executor customizado
```

### 3.4 Estratégias de Backpressure

```java
// Quando downstream é mais lento que upstream:

// 1. BUFFER (perigoso!): acumula tudo — OOM se produtor muito rápido
Flux.interval(Duration.ofMillis(1))  // 1000/s
    .onBackpressureBuffer(1000)       // buffer até 1000, depois: ???
    .delayElements(Duration.ofMillis(10))  // 100/s — ficará para trás!
    .subscribe();

// 2. DROP: descarta novos itens quando cheio
Flux.interval(Duration.ofMillis(1))
    .onBackpressureBuffer(100, dropped -> log.warn("Dropped: {}", dropped))
    .subscribe();

// 3. LATEST: mantém apenas o mais recente
Flux.interval(Duration.ofMillis(1))
    .onBackpressureLatest()   // descarta todos exceto o mais recente quando atrás
    .delayElements(Duration.ofMillis(10))
    .subscribe();

// 4. ERROR: falha se backpressure não for respeitado
Flux.interval(Duration.ofMillis(1))
    .onBackpressureError()  // OverflowException se subscriber não pede rápido o suficiente
    .subscribe();

// 5. REQUEST BASEADO EM CAPACIDADE (correto para maioria dos casos):
// O subscriber pede apenas o que pode processar
Flux.range(1, 1_000_000)
    .subscribe(new BaseSubscriber<Integer>() {
        @Override
        protected void hookOnSubscribe(Subscription subscription) {
            request(32);  // pede 32 inicialmente (prefetch)
        }
        @Override
        protected void hookOnNext(Integer value) {
            process(value);
            request(1);   // pede 1 mais a cada item processado
        }
    });
```

---

## 4. Observar

### 4.1 Reactor Debug Agent (Blockhound + ReactorDebugAgent)

```java
// Adicionar ao startup para detectar blocking calls em reactive
// (blocking em reactive = deadlock potencial)

// Micrometer para métricas de operadores
Flux.range(1, 1000)
    .name("my-flux")                          // nome para métricas
    .metrics()                                 // registra com Micrometer
    .tag("environment", "production")
    .subscribe();

// Métricas registradas automaticamente:
// reactor.flow.duration (histogram)
// reactor.flow.demand (gauge)
// reactor.flow.request.size (histogram)

// Checkpoint para stack traces em produção
Flux.range(1, 100)
    .checkpoint("after-range")
    .map(x -> x / 0)                          // vai falhar
    .checkpoint("after-map")
    .subscribe(v -> {}, e -> log.error("Error", e));
// Stack trace incluirá os checkpoints → fácil de identificar onde falhou
```

### 4.2 Detectar Slow Consumers

```java
// OverflowException indica backpressure não honrado
// Flux que emite mais rápido que subscriber consome sem buffer policy

Flux<Integer> fast = Flux.interval(Duration.ofMillis(1)).map(Long::intValue);
fast
    .doOnRequest(n -> log.debug("Requested: {}", n))
    .doOnNext(n -> log.debug("OnNext: {}", n))
    .doOnDrop(n -> log.warn("Dropped: {}", n))
    .subscribe(/* slow subscriber */);
```

---

## 5. Medir

### 5.1 BackpressureLab

```java
// BackpressureLab.java (requer: spring-boot-starter-webflux ou reactor-core)
// Adicionar ao pom.xml:
//   <dependency>
//     <groupId>io.projectreactor</groupId>
//     <artifactId>reactor-core</artifactId>
//     <version>3.6.0</version>
//   </dependency>

import reactor.core.publisher.*;
import reactor.core.scheduler.*;
import java.time.Duration;
import java.util.concurrent.atomic.*;
import java.util.concurrent.*;

public class BackpressureLab {
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Backpressure Lab ===\n");
        
        // Cenário 1: Fast producer, slow consumer sem backpressure
        System.out.println("1. Fast producer sem backpressure (onBackpressureBuffer):");
        demonstrateBuffer().block();
        
        // Cenário 2: Correct backpressure com request(n)
        System.out.println("\n2. Correct backpressure (demand-driven):");
        demonstrateCorrectBackpressure().block();
        
        // Cenário 3: Backpressure em pipeline paralelo
        System.out.println("\n3. Parallel pipeline com backpressure:");
        demonstrateParallelPipeline().block();
    }
    
    static Mono<Void> demonstrateBuffer() {
        AtomicLong produced = new AtomicLong();
        AtomicLong consumed = new AtomicLong();
        AtomicLong dropped = new AtomicLong();
        long start = System.nanoTime();
        
        return Flux.interval(Duration.ofNanos(100))  // ~10M/s
            .doOnNext(n -> produced.incrementAndGet())
            .onBackpressureBuffer(1000, n -> dropped.incrementAndGet(),
                BufferOverflowStrategy.DROP_LATEST)
            .publishOn(Schedulers.single())
            .doOnNext(n -> {
                // Simula slow consumer
                try { Thread.sleep(1); } catch (InterruptedException e) {}
                consumed.incrementAndGet();
            })
            .take(Duration.ofSeconds(5))
            .doOnComplete(() -> {
                double elapsed = (System.nanoTime() - start) / 1e9;
                System.out.printf("  Produzidos: %,d, Consumidos: %,d, Descartados: %,d%n",
                    produced.get(), consumed.get(), dropped.get());
                System.out.printf("  Taxa consumo: %.0f/s%n", consumed.get() / elapsed);
            })
            .then();
    }
    
    static Mono<Void> demonstrateCorrectBackpressure() {
        AtomicLong produced = new AtomicLong();
        AtomicLong consumed = new AtomicLong();
        long start = System.nanoTime();
        
        return Flux.range(0, Integer.MAX_VALUE)
            .doOnRequest(n -> System.out.printf("  Request(%d)%n", n))
            .doOnNext(n -> produced.incrementAndGet())
            .publishOn(Schedulers.single(), 16)  // prefetch=16
            .doOnNext(n -> {
                try { Thread.sleep(1); } catch (InterruptedException e) {}
                consumed.incrementAndGet();
            })
            .take(100)
            .doOnComplete(() -> {
                double elapsed = (System.nanoTime() - start) / 1e9;
                System.out.printf("  Produzidos: %,d, Consumidos: %,d (zero descartados!)%n",
                    produced.get(), consumed.get());
                System.out.printf("  Eficiência: %.1f%%%n",
                    100.0 * consumed.get() / produced.get());
            })
            .then();
    }
    
    static Mono<Void> demonstrateParallelPipeline() {
        AtomicLong processed = new AtomicLong();
        long start = System.nanoTime();
        
        return Flux.range(1, 10_000)
            .parallel(4)                          // 4 rails paralelas
            .runOn(Schedulers.parallel())
            .map(n -> {
                // CPU work simulado
                long sum = 0;
                for (int i = 0; i < 1000; i++) sum += i;
                return n * sum;
            })
            .sequential()                         // merge de volta para 1 stream
            .doOnNext(n -> processed.incrementAndGet())
            .doOnComplete(() -> {
                double elapsed = (System.nanoTime() - start) / 1e9;
                System.out.printf("  Processados: %,d em %.2fs%n", processed.get(), elapsed);
                System.out.printf("  Throughput: %.0f items/s%n", processed.get() / elapsed);
            })
            .then();
    }
}
```

---

## 6. Tuning

### 6.1 Prefetch e Request Size

```java
// prefetch: quantos itens um operador pede da fonte quando inicia
// Padrão Reactor: 256 (configurável)
// Muito alto: buffer desperdiçado, memória
// Muito baixo: underutilization, latência maior

// publishOn tem prefetch configurável
Flux.range(1, 1_000_000)
    .publishOn(Schedulers.parallel(), 64)  // prefetch=64 (menor buffer)
    .subscribe();

// flatMap tem maxConcurrency e prefetch
Flux.range(1, 100)
    .flatMap(n -> remoteCall(n),
             16,   // maxConcurrency: máx 16 calls simultâneas
             1)    // prefetch: pede 1 da source por vez
    .subscribe();

// Reactor default system props:
System.setProperty("reactor.bufferSize.small", "256");  // prefetch pequeno
System.setProperty("reactor.bufferSize.large", "65536"); // buffer largo
```

### 6.2 Evitar Blocking em Schedulers.boundedElastic()

```java
// boundedElastic: para I/O blocking (JDBC, file I/O, etc.)
// Nunca use Schedulers.parallel() para operações blocking!

// ERRADO: blocking em parallel scheduler
Flux.range(1, 100)
    .publishOn(Schedulers.parallel())
    .flatMap(n -> Mono.fromCallable(() -> {
        return jdbcTemplate.query(/* blocking! */);  // bloqueia thread parallel!
    }))
    .subscribe();

// CORRETO: blocking em boundedElastic
Flux.range(1, 100)
    .flatMap(n -> Mono.fromCallable(() -> jdbcTemplate.query(/**/))
        .subscribeOn(Schedulers.boundedElastic()))  // cada call em boundedElastic thread
    .subscribe();
```

---

## 7. Anti-Patterns

### 7.1 block() dentro de Reactive Pipeline

```java
// NUNCA chame block() dentro de um pipeline reactive
// → deadlock quando o scheduler tem apenas 1 thread

Flux.range(1, 10)
    .flatMap(n -> {
        // ERRADO: block() dentro de flatMap
        String result = Mono.just(n)
            .subscribeOn(Schedulers.single())
            .map(x -> "item-" + x)
            .block();  // DEADLOCK se rodando no mesmo scheduler!
        return Mono.just(result);
    })
    .subscribe();

// CORRETO: chain assíncrono
Flux.range(1, 10)
    .flatMap(n -> Mono.just(n)
        .map(x -> "item-" + x))
    .subscribe();
```

### 7.2 Ignorar Backpressure com onBackpressureBuffer Ilimitado

```java
// RUIM: buffer ilimitado = OOM disfarçado
Flux.interval(Duration.ofNanos(1))
    .onBackpressureBuffer()  // sem limite! → OOM
    .subscribe(slowConsumer);

// BOM: limite explícito com estratégia de overflow
Flux.interval(Duration.ofNanos(1))
    .onBackpressureBuffer(10_000, BufferOverflowStrategy.DROP_OLDEST)
    .subscribe(slowConsumer);
```

---

## 8. War Stories

### 8.1 O WebFlux que Comeu a Memória

**Contexto:** API REST com Spring WebFlux. Endpoint `/export` retornava dados do banco como CSV — potencialmente milhões de linhas. Em produção, requests de export causavam OOM.

**Diagnóstico:**
```java
// ANTES: coletava tudo em memória
@GetMapping("/export")
Mono<ResponseEntity<List<DataRow>>> export() {
    return repository.findAll()  // Flux<DataRow>
        .collectList()           // coletava TODO para List → OOM!
        .map(list -> ResponseEntity.ok(list));
}
```

**Fix com streaming correto:**
```java
// DEPOIS: streaming com backpressure
@GetMapping(value = "/export", produces = "text/csv")
Flux<String> export() {
    return repository.findAll()  // Flux<DataRow> com backpressure
        .map(row -> row.toCsv())
        // Reactor + Spring WebFlux: backpressure integrado com HTTP/2
        // Consumer (cliente HTTP) controla o ritmo via HTTP flow control
        .limitRate(100);  // máximo 100 itens de prefetch
}
```

**Resultado:** Export de 10M linhas rodando com memória constante de 50MB.

---

## 9. Lab Prático

**Exercícios:**
1. Execute `BackpressureLab` e observe taxa de descarte no cenário 1
2. No cenário 2, imprima cada `request(n)` — veja o prefetch em ação
3. Adicione um `doOnBackpressureDrop` no cenário 1 para contar drops
4. Implemente um `BaseSubscriber` customizado que pede apenas 10 itens, processa, depois pede mais 10

---

## 10. Leitura Canônica

- **Reactive Streams specification:** reactive-streams.org (4 interfaces + 26 regras)
- **Project Reactor Reference:** projectreactor.io/docs/core/release/reference/
- **Reactive Manifesto:** reactivemanifesto.org
- **Rossen Stoyanchev — Spring WebFlux internals** (SpringOne talk)
- **Simon Baslé — Reactor internals** (Devoxx 2019, YouTube)
- **Aleksei Zhukov — Backpressure in Reactive Programming** (blog)

---

## 11. Auto-Avaliação

1. O que acontece se um subscriber nunca chama `request(n)`?
2. Qual a diferença entre `publishOn` e `subscribeOn`?
3. Por que `block()` dentro de uma pipeline reactive pode causar deadlock?
4. Quando usar `onBackpressureLatest()` vs `onBackpressureDrop()`?
5. O que é "operator fusion" no Reactor e qual o benefício?

<details>
<summary>Gabarito</summary>

1. De acordo com o protocolo Reactive Streams, um Publisher não pode enviar itens sem que o Subscriber tenha solicitado via `request(n)`. Se o subscriber nunca chama `request()`, o publisher não enviará nenhum item — a subscription ficará aberta mas estagnada. Para Publishers baseados em fontes "hot" (Kafka, websocket), os itens produzidos enquanto não há demand simplesmente não são entregues (podem ser descartados ou bufferiados dependendo da implementação).

2. **publishOn(scheduler)**: a partir do operador onde é aplicado, muda a thread de execução para o scheduler especificado — afeta todos os operadores DOWNSTREAM. A source e operadores upstream continuam na thread original. **subscribeOn(scheduler)**: muda a thread onde a subscription INICIA — afeta a source e operadores upstream, mas operadores após um `publishOn` posterior usam o scheduler do publishOn. Se houver múltiplos `subscribeOn`, apenas o mais próximo da SOURCE (o que aparece primeiro no código) determina onde a source efetivamente executa — pois é o último a interceptar a propagação da subscription upstream.

3. `block()` faz a thread atual esperar que um Mono complete. Se a thread atual é uma das threads do scheduler (ex: `Schedulers.single()` com 1 thread), e o Mono precisa usar essa mesma thread para completar (ex: algum operador com `subscribeOn(Schedulers.single())`), há deadlock: a thread está bloqueada esperando algo que precisa dela para completar. Isso é especialmente comum com schedulers de thread única.

4. **onBackpressureLatest()**: mantém sempre o item mais recente quando o subscriber está atrás. Ideal para dados de telemetria/monitoramento onde o valor mais atual é o relevante (ex: leituras de sensor, preços de ações) — dados velhos têm valor reduzido. **onBackpressureDrop()**: descarta novos itens quando o buffer está cheio — útil quando todos os itens têm igual importância mas é aceitável perder alguns (ex: logs de debug, eventos não-críticos). O drop preserva os items mais antigos (já bufferiados).

5. Operator fusion é uma otimização onde o Reactor detecta operadores adjacentes que podem ser combinados para eliminar filas intermediárias e handoffs entre eles. Por exemplo, `filter()` seguido de `map()` podem ser fundidos em um único passo: em vez de filter enfileirar para map, o resultado de filter alimenta map diretamente no mesmo thread call. O benefício é zero alocação de filas intermediárias, menos overhead de boundary checking, e maior localidade de cache.

</details>
