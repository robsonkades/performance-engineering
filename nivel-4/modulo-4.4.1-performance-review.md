# Módulo 4.4.1 — Performance Review: Code Review Focado em Performance

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Conduzir code reviews com foco sistemático em performance sem impedir o fluxo de desenvolvimento
- Identificar os 20 padrões de código Java que mais frequentemente causam regressões de performance
- Criar checklists e automações que tornam a detecção de problemas parte do pipeline CI
- Calibrar o nível de rigor do review conforme criticidade do código (hot path vs cold path)
- Comunicar problemas de performance de forma construtiva e baseada em dados

**Pré-requisitos:** Módulos 1.6.3 (JMH), 2.6.4 (JMH avançado), 4.4.2 (Performance Culture — leia em paralelo)

---

## 2. O Framework: Hot Path vs Cold Path

### Nem todo código merece o mesmo nível de scrutínio

```
Hot Path: código executado > 1000x/segundo em produção
  → Nível máximo de review de performance
  → Benchmarks JMH antes de mesclar
  → Zero alocações desnecessárias
  → Sem boxing, reflection, ou String concatenation em loops

Warm Path: código executado 10-1000x/segundo
  → Review moderado
  → Checar N+1, lazy loading inadequado
  → Sem bloqueio de threads desnecessário

Cold Path: código executado < 10x/segundo ou apenas durante startup
  → Review mínimo de performance
  → Foco em clareza e correctness
  → Performance é secundária
```

**Identificar o path antes de revisar:**

```java
// Como identificar experimentalmente se é hot path
// async-profiler output: se a linha aparece com > 1% de CPU → hot path

// JFR: Event com alto count → quente
// Prometheus: rate() > 100 → quente

// No code review: perguntar ao autor "qual é a frequência esperada desta operação?"
```

---

## 3. Os 20 Anti-Patterns Mais Comuns em Java

### Categoria 1: Alocação e GC

**#1 — String concatenation em loops**

```java
// RUIM: cria N StringBuilder temporários → N objetos GC
String result = "";
for (Item item : items) {
    result += item.getName() + ", ";  // O(N²) em memória!
}

// BOM: StringBuilder pré-alocado
StringBuilder sb = new StringBuilder(items.size() * 20);  // capacidade estimada
for (Item item : items) {
    sb.append(item.getName()).append(", ");
}
String result = sb.toString();

// MELHOR: String.join ou Collectors.joining
String result = items.stream()
    .map(Item::getName)
    .collect(Collectors.joining(", "));
```

**#2 — Autoboxing em hot paths**

```java
// RUIM: boxing de int → Integer em cada iteração
Map<String, Integer> counts = new HashMap<>();
for (String key : keys) {
    counts.merge(key, 1, Integer::sum);  // unbox + add + rebox a cada merge
}

// BOM: usar estrutura especializada para primitivos
// Eclipse Collections ou Trove:
MutableObjectIntMap<String> counts = ObjectIntMaps.mutable.empty();
for (String key : keys) {
    counts.addToValue(key, 1);  // sem boxing!
}

// BETTTER: se possível, evitar o mapa completamente (use array por índice)
int[] countsByCategory = new int[Category.values().length];
for (Item item : items) {
    countsByCategory[item.getCategory().ordinal()]++;
}
```

**#3 — Collectors.toList() criando lista desnecessária**

```java
// RUIM: cria ArrayList intermediário, depois itera novamente
List<String> names = items.stream()
    .map(Item::getName)
    .collect(Collectors.toList());
names.forEach(System.out::println);

// BOM: pipeline contínuo sem materializar intermediário
items.stream()
    .map(Item::getName)
    .forEach(System.out::println);

// Para resultado final que vai ser consumido apenas 1x: evitar List se possível
```

**#4 — Optional.get() sem isPresent() (e Optional em hot paths)**

```java
// RUIM: lança NoSuchElementException se empty
String name = optional.get();

// RUIM em hot path: Optional cria 1 objeto por chamada (GC pressure)
Optional<String> opt = repository.findName(id);
if (opt.isPresent()) { ... }

// BOM em cold path: Optional com orElse
String name = optional.orElse("default");

// BOM em hot path: retornar null e checar (sim, null tem lugar em hot paths)
String name = repository.findNameNullable(id);
if (name != null) { ... }
```

### Categoria 2: Concorrência

**#5 — synchronized desnecessário em método de leitura**

```java
// RUIM: lock exclusivo para operação de leitura pura
public synchronized List<Item> getItems() {
    return Collections.unmodifiableList(items);
}

// BOM: ReadWriteLock permite leituras concorrentes
private final ReadWriteLock rwLock = new ReentrantReadWriteLock();

public List<Item> getItems() {
    rwLock.readLock().lock();
    try {
        return List.copyOf(items);
    } finally {
        rwLock.readLock().unlock();
    }
}
```

**#6 — Criação de threads em hot paths**

```java
// RUIM: cria Thread a cada requisição (custo de ~1ms de SO + JVM)
public void processAsync(Request req) {
    new Thread(() -> process(req)).start();  // 1 nova thread por request!
}

// BOM: thread pool reutilizável
private final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

public void processAsync(Request req) {
    executor.submit(() -> process(req));
}
```

**#7 — BlockingQueue com capacidade unbounded**

```java
// RUIM: fila sem limite → consumidor lento acumula memória indefinidamente
BlockingQueue<Task> queue = new LinkedBlockingQueue<>();  // unbounded!
// Após 1h de pico: 10M tasks em memória → OOM

// BOM: fila com backpressure
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(10_000);  // limita a 10k
// Produtor bloqueia quando cheio → natural backpressure
```

**#8 — ThreadLocal não removido (memory leak)**

```java
// RUIM: ThreadLocal nunca limpo → vaza per-thread por toda a vida do thread pool
private static final ThreadLocal<Context> threadContext = new ThreadLocal<>();

public void handle(Request req) {
    threadContext.set(new Context(req));
    process();
    // ESQUECEU: threadContext.remove() → Context vive para sempre nessa thread
}

// BOM: sempre remover em finally
public void handle(Request req) {
    threadContext.set(new Context(req));
    try {
        process();
    } finally {
        threadContext.remove();  // obrigatório!
    }
}
```

### Categoria 3: I/O e Rede

**#9 — InputStream sem BufferedInputStream**

```java
// RUIM: 1 syscall por byte lido
FileInputStream fis = new FileInputStream(file);
int b;
while ((b = fis.read()) != -1) { process(b); }

// BOM: lê em blocos de 8KB (1 syscall por 8192 bytes)
BufferedInputStream bis = new BufferedInputStream(new FileInputStream(file), 8192);
```

**#10 — HTTP client criado por requisição**

```java
// RUIM: cria novo HttpClient a cada chamada (sem connection pooling!)
public String call(String url) throws Exception {
    HttpClient client = HttpClient.newHttpClient();  // sem pool
    return client.send(request, bodyHandler).body();
}

// BOM: singleton ou bean injetado
private static final HttpClient HTTP_CLIENT = HttpClient.newBuilder()
    .version(HttpClient.Version.HTTP_2)
    .build();

public String call(String url) throws Exception {
    return HTTP_CLIENT.send(request, bodyHandler).body();
}
```

### Categoria 4: Collections e Estruturas de Dados

**#11 — ArrayList.contains() em loop (O(N²))**

```java
// RUIM: O(N²) — contains() é O(N) para cada item
List<String> validIds = Arrays.asList("id1", "id2", ...);  // lista com 1000 elementos
for (Item item : items) {
    if (validIds.contains(item.getId())) { ... }  // percorre lista inteira a cada check
}

// BOM: Set.contains() é O(1)
Set<String> validIds = Set.of("id1", "id2", ...);
for (Item item : items) {
    if (validIds.contains(item.getId())) { ... }
}
```

**#12 — HashMap com capacidade inicial incorreta**

```java
// RUIM: HashMap começa com capacidade 16, resize a cada 75% → 6 resizes para 1000 itens
Map<String, Item> map = new HashMap<>();
items.forEach(item -> map.put(item.getId(), item));

// BOM: pré-alocar com capacidade conhecida + fator de carga
// Capacidade = N / loadFactor = 1000 / 0.75 ≈ 1334
Map<String, Item> map = new HashMap<>(2048);  // potência de 2 > capacidade necessária
```

**#13 — Stream paralelo em pools aninhados**

```java
// RUIM: parallelStream() usa ForkJoinPool.commonPool()
// Se o código roda dentro de outro ForkJoinPool → starvation
List<Result> results = items.parallelStream()
    .map(this::process)
    .collect(Collectors.toList());

// BOM: usar pool explícito quando em contexto nested
ForkJoinPool pool = new ForkJoinPool(4);
List<Result> results = pool.submit(() ->
    items.parallelStream().map(this::process).collect(Collectors.toList())
).get();
```

### Categoria 5: JVM e ORM

**#14 — Reflection em hot path**

```java
// RUIM: getDeclaredMethod + invoke a cada chamada (100-1000x mais lento que chamada direta)
public Object invoke(Object target, String methodName, Object... args) throws Exception {
    Method method = target.getClass().getDeclaredMethod(methodName, ...);
    return method.invoke(target, args);
}

// BOM: usar MethodHandle (compilável pelo JIT) ou interface funcional
private static final MethodHandle HANDLE = MethodHandles.lookup()
    .findVirtual(MyClass.class, "process", MethodType.methodType(void.class));
// HANDLE.invoke(target, args) → JIT pode inline como chamada direta
```

**#15 — Hibernate N+1 (já coberto em 4.3.3, sempre verificar em reviews)**

```java
// Em code review: verificar se @OneToMany é LAZY e se há JOIN FETCH onde necessário
// Cheklist:
// □ A coleção lazy é acessada em um contexto fora da transação?
// □ Existe loop que acessa propriedade lazy de cada entidade?
// □ O método @Repository tem @EntityGraph ou JOIN FETCH?
```

**#16 — `@Cacheable` sem `condition` ou `unless` em resultados mutáveis**

```java
// RUIM: cacheia sempre, incluindo resultados de listas mutáveis
@Cacheable("orders")
public List<Order> findPendingOrders() { ... }  // lista muda a cada segundo!

// BOM: cachear apenas resultados estáveis
@Cacheable(value = "products", unless = "#result.isEmpty()")
public List<Product> findActiveCatalog() { ... }

// MELHOR: usar cache explícito com TTL curto para dados mutáveis
// (Spring Cache @Cacheable não suporta TTL nativo — usar Caffeine diretamente)
```

### Categoria 6: Serialização e JSON

**#17 — ObjectMapper criado por request**

```java
// RUIM: ObjectMapper é thread-safe APÓS configuração, mas custoso de criar
public String toJson(Object obj) {
    return new ObjectMapper().writeValueAsString(obj);  // ~5ms de overhead de criação
}

// BOM: singleton configurado uma vez
private static final ObjectMapper MAPPER = new ObjectMapper()
    .registerModule(new JavaTimeModule())
    .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

public String toJson(Object obj) throws JsonProcessingException {
    return MAPPER.writeValueAsString(obj);
}
```

**#18 — `toString()` em logging com level desabilitado**

```java
// RUIM: always avaliates toString() even when DEBUG is disabled
log.debug("Processing: " + expensiveObject.toString());  // custo sempre pago

// BOM: avaliação lazy via lambda
log.debug("Processing: {}", expensiveObject);  // SLF4J lazy substitution

// MELHOR: verificar antes de operações muito custosas
if (log.isTraceEnabled()) {
    log.trace("Full state: {}", buildExpensiveDebugString());
}
```

### Categoria 7: Patterns Arquiteturais

**#19 — Chamadas síncronas em sequência onde paralelas são possíveis**

```java
// RUIM: execução serial de operações independentes
ProductDetails product = productService.get(productId);     // 100ms
InventoryStatus inventory = inventoryService.get(productId); // 80ms
PricingInfo pricing = pricingService.get(productId);         // 60ms
// Total: 240ms

// BOM: execução paralela com CompletableFuture
CompletableFuture<ProductDetails> productFuture = CompletableFuture.supplyAsync(
    () -> productService.get(productId));
CompletableFuture<InventoryStatus> inventoryFuture = CompletableFuture.supplyAsync(
    () -> inventoryService.get(productId));
CompletableFuture<PricingInfo> pricingFuture = CompletableFuture.supplyAsync(
    () -> pricingService.get(productId));

var product = productFuture.get();
var inventory = inventoryFuture.get();
var pricing = pricingFuture.get();
// Total: max(100, 80, 60) = 100ms
```

**#20 — Polling ativo em vez de event-driven**

```java
// RUIM: polling a cada 100ms consome CPU e adiciona latência artificial
@Scheduled(fixedDelay = 100)
public void checkForNewOrders() {
    List<Order> newOrders = orderRepository.findByStatus("NEW");
    // Desperdiça CPU quando não há pedidos; adiciona 100ms de latência
}

// BOM: event-driven via Kafka ou MQ
@KafkaListener(topics = "order-created")
public void onOrderCreated(OrderCreatedEvent event) {
    // Processado imediatamente com latência de ms, zero CPU quando ocioso
}
```

---

## 4. Checklist de Code Review para Performance

```markdown
# Performance Review Checklist

## Sempre verificar
- [ ] Qual é a frequência esperada de execução? (hot/warm/cold path)
- [ ] Há chamadas síncronas que poderiam ser paralelas?
- [ ] Há criação de objetos desnecessários em loops?
- [ ] Conexões, streams e readers estão sendo fechados com try-with-resources?

## Para código de banco de dados
- [ ] Há risco de N+1? (loop + acesso a lazy collection)
- [ ] Queries usam índices? (verificar WHERE e JOIN columns)
- [ ] Connection pool é adequado para a carga esperada?
- [ ] Transações têm escopo mínimo necessário?
- [ ] @Transactional não envolve chamadas HTTP externas?

## Para código de concorrência
- [ ] ThreadLocals têm remove() no finally?
- [ ] Coleções compartilhadas são thread-safe?
- [ ] Há locks desnecessários em operações read-only?
- [ ] Threads são de pool reutilizado, não criadas por request?

## Para hot paths (> 1000 RPS)
- [ ] Não há autoboxing (int → Integer)?
- [ ] Não há String concatenation em loop?
- [ ] Não há reflection sem MethodHandle?
- [ ] Não há criação de ObjectMapper, HttpClient, DateFormat por chamada?
- [ ] Há benchmark JMH se for mudança de algoritmo?

## Para integração/API
- [ ] Cliente HTTP é singleton com connection pool?
- [ ] Há timeout configurado em toda chamada externa?
- [ ] Cache com TTL está em lugar de chamada repetitiva?
- [ ] Serialização usa biblioteca otimizada (Protobuf/Kryo vs Java Serializable)?
```

---

## 5. Automação: Static Analysis para Performance

```xml
<!-- pom.xml — ferramentas de análise estática focadas em performance -->

<plugin>
  <groupId>com.h3xstream.findsecbugs</groupId>
  <artifactId>findsecbugs-plugin</artifactId>
</plugin>

<!-- SpotBugs com plugins de performance -->
<plugin>
  <groupId>com.github.spotbugs</groupId>
  <artifactId>spotbugs-maven-plugin</artifactId>
  <configuration>
    <includeFilterFile>spotbugs-performance-filter.xml</includeFilterFile>
  </configuration>
</plugin>
```

```xml
<!-- spotbugs-performance-filter.xml — regras de performance -->
<FindBugsFilter>
  <Match>
    <!-- Detecta string concatenation em loops -->
    <Bug pattern="SBSC_USE_STRINGBUFFER_CONCATENATION"/>
  </Match>
  <Match>
    <!-- Detecta Boxing/Unboxing desnecessário -->
    <Bug pattern="BX_BOXING_IMMEDIATELY_UNBOXED_TO_PERFORM_COERCION"/>
  </Match>
  <Match>
    <!-- HashMap sem capacidade inicial quando tamanho é conhecido -->
    <Bug pattern="DM_STRING_CTOR"/>
  </Match>
  <Match>
    <!-- Método sincronizado sem necessidade -->
    <Bug pattern="UG_SYNC_SET_UNSYNC_GET"/>
  </Match>
</FindBugsFilter>
```

```yaml
# .github/workflows/performance-check.yml — CI que inclui análise de performance

name: Performance Check

on:
  pull_request:
    branches: [main]

jobs:
  performance-analysis:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run SpotBugs Performance Analysis
        run: mvn spotbugs:check
      
      - name: Run JMH Benchmarks (se existirem)
        run: |
          if find . -name "*Benchmark*.java" | head -1; then
            mvn test -Dtest="*Benchmark*" -Djmh.fork=1 -Djmh.iterations=3
          fi
      
      - name: Check for N+1 patterns (grep)
        run: |
          # Detecta loops com acesso a .get() em entidades JPA (heurística simples)
          if grep -rn "for.*{" --include="*.java" -A 5 | grep -q "\.get[A-Z].*()"; then
            echo "WARNING: Possible N+1 pattern detected. Review manually."
          fi
      
      - name: Verify performance budget
        run: python3 scripts/check_performance_budget.py --results target/jmh-results.csv
```

---

## 6. Comunicação de Problemas de Performance

### Como escrever um comentário de review eficaz

**Ruim:**
```
"Isso vai ser lento"
"Não está otimizado"
"Performance issue aqui"
```

**Bom:**
```
[PERFORMANCE - Hot Path]
Esse método é chamado ~2000x/seg (verificar em Grafana: endpoint /checkout).
A criação de new ObjectMapper() aqui custa ~3ms e aloca ~50KB.
Em 2000 RPS: +6s de CPU/seg apenas nesta linha, e ~100MB de GC pressure.

Sugestão: extrair para static final field:
  private static final ObjectMapper MAPPER = new ObjectMapper()
    .registerModule(new JavaTimeModule());

Posso adicionar um JMH benchmark para quantificar se quiserem dados precisos.
```

### Escalonamento de severidade em reviews

```
BLOCKER (deve ser corrigido antes do merge):
  - N+1 em endpoint com SLO de P99 < 200ms
  - ThreadLocal sem remove() em código que usa thread pool
  - Conexão HTTP ou DB criada por request sem pool

MAJOR (deve ser corrigido neste sprint):
  - String concatenation em loop que processa > 1000 itens
  - Chamadas síncronas seriais que poderiam ser paralelas (redução > 50ms)
  - Cache não configurado para dado acessado > 100x/minuto

MINOR (corrigir quando conveniente):
  - ArrayList.contains() em loop com < 100 itens
  - HashMap sem capacidade inicial quando tamanho é conhecido
  - Logging com toString() sem verificação de level

SUGGESTION (opcional, melhoria futura):
  - Otimização que requer refactor significativo
  - Trade-off (clareza vs performance) sem impacto em SLO
```

---

## 7. Laboratório Prático

### Lab 4.4.1: Auditoria de Performance em Código Real

```java
// CodeToReview.java — código com múltiplos problemas de performance
// Sua tarefa: identificar TODOS os problemas antes de ver as respostas

import java.util.*;
import java.util.stream.*;
import com.fasterxml.jackson.databind.ObjectMapper;

public class OrderProcessor {
    
    private List<String> processedOrderIds = new ArrayList<>();
    
    public synchronized String processOrders(List<Order> orders) throws Exception {
        String result = "";  // (1)
        
        for (Order order : orders) {
            if (!processedOrderIds.contains(order.getId())) {  // (2)
                ObjectMapper mapper = new ObjectMapper();  // (3)
                String json = mapper.writeValueAsString(order);
                
                new Thread(() -> {  // (4)
                    try {
                        httpClient.post("/audit", json);
                    } catch (Exception e) {
                        log.debug("Audit failed for: " + order.getId());  // (5)
                    }
                }).start();
                
                processedOrderIds.add(order.getId());
                result += order.getId() + ",";  // (6)
            }
        }
        
        return result;
    }
    
    public List<String> getProcessedIds() {
        return processedOrderIds;  // (7)
    }
}

/*
RESPOSTAS — não olhe antes de tentar!

(1) String result = "" + result += ... → O(N²) em string concatenation → usar StringBuilder
(2) processedOrderIds.contains() → ArrayList.contains() é O(N) → usar HashSet
(3) new ObjectMapper() em loop → custo de inicialização por order → singleton
(4) new Thread() por order → sem pool → usar ExecutorService
(5) "Audit failed for: " + order.getId() → string concatenation sempre avaliada → usar SLF4J {}
(6) result += → concatenação em loop (já coberto em #1)
(7) return processedOrderIds → retorna referência mutável de campo → expõe estado interno

PROBLEMAS ADICIONAIS:
- synchronized em método → lock de escrita mesmo para operações de leitura potencial
- processedOrderIds não thread-safe mesmo com synchronized (getProcessedIds() não é sincronizado)
- Sem limite na processedOrderIds → memory leak em serviço de longa duração
*/
```

---

## 8. Erros Comuns no Processo de Review

### 1. Otimização prematura em cold paths

**Problema:** Gastar 2 horas discutindo micro-otimizações em código de startup que roda 1x.

**Solução:** Classificar path ANTES de comentar. Se é cold path, deixar passar e focar em correctness.

### 2. Comentários de performance sem dados

**Problema:** "Isso é lento" sem medir ou estimar o impacto.

**Solução:** Sempre incluir: frequência de execução, custo estimado por chamada, impacto total. Oferecer benchmark JMH quando incerto.

### 3. Bloquear PRs por concerns que não afetam SLO

**Problema:** PR bloqueado porque "ArrayList.contains() é O(N)" em uma lista de 10 elementos acessada 5x/min.

**Solução:** Usar severidade. Sugestão de melhoria ≠ blocker. Calcular se o impacto é mensurável.

---

## 9. Conexões com Outros Módulos

- **1.6.3 / 2.6.4 (JMH):** Ferramenta para quantificar problemas encontrados em reviews
- **4.4.2 (Performance Culture):** Review de performance é parte da cultura
- **4.4.3 (Incident Management):** Muitos incidentes têm origem em padrões que um review teria capturado

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Classificar hot/warm/cold path ANTES de aplicar qualquer checklist de performance
- Os 20 anti-patterns mais frequentes abrangem: alocação (boxing, concatenação), concorrência (ThreadLocal, threads por request), I/O (HTTP client por request, sem buffering), e ORM (N+1, transações largas)
- Comentários eficazes incluem: frequência de execução, custo estimado, impacto em SLO, sugestão concreta, oferta de benchmark
- Automação via SpotBugs e CI captura padrões mecânicos — review humano foca em trade-offs arquiteturais

**Próximo módulo:** 4.4.2 — Performance Culture: Construindo uma Disciplina de Performance Engineering abordará como institucionalizar práticas de performance em equipes e organizações.
