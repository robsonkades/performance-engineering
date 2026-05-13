# Módulo 4.3.3 — Database Performance para JVM: Connection Pooling, N+1, Query Optimization

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Dimensionar connection pools com base em Little's Law e perfil de carga real
- Diagnosticar e eliminar o problema N+1 em JPA/Hibernate em escala de produção
- Analisar query plans e índices usando ferramentas do lado JVM (sem acesso direto ao DB)
- Implementar read/write splitting e prepared statement caching corretamente
- Medir e otimizar o overhead de ORM vs JDBC direto para hot paths

**Pré-requisitos:** Módulos 1.8.2 (connection pools básico), 4.1.3 (capacity planning), 4.2.3 (cache)

---

## 2. Connection Pool: A Fundação

### Little's Law aplicada a connection pools

```
L = λ × W

L = tamanho ideal do pool (conexões necessárias)
λ = RPS que acessam o banco
W = tempo médio de query (service time)

Exemplo:
  - 500 RPS acessam o banco
  - Query média: 20ms
  - L = 500 × 0.020 = 10 conexões

Mas precisamos de headroom:
  - L_ideal = L / target_utilization = 10 / 0.7 = 14 conexões

E considerar picos:
  - P99 de query: 150ms
  - L_p99 = 500 × 0.150 = 75 conexões (durante picos!)
```

```java
// HikariCPSizing.java — configuração baseada em dados reais

import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

public class HikariCPOptimized {
    
    /**
     * Calcula e configura pool size baseado em métricas reais.
     * 
     * @param rps               Requisições por segundo que tocam o banco
     * @param avgQueryMs        Tempo médio de query (P50)
     * @param p99QueryMs        Latência P99 de query (para dimensionar picos)
     * @param targetUtilization Fração alvo de utilização do pool (0.0-1.0)
     * @param dbMaxConnections  Limite de conexões do banco de dados
     */
    public static HikariDataSource createPool(
        double rps,
        double avgQueryMs,
        double p99QueryMs,
        double targetUtilization,
        int dbMaxConnections,
        String jdbcUrl,
        String username,
        String password
    ) {
        // Steady-state: Little's Law
        int steadyStatePoolSize = (int) Math.ceil(rps * avgQueryMs / 1000 / targetUtilization);
        
        // Peak: usar P99 para garantir que picos não causem queue buildup
        int peakPoolSize = (int) Math.ceil(rps * p99QueryMs / 1000);
        
        // Maximum pool = o maior dos dois, mas limitado pelo banco
        int recommendedMax = Math.min(
            Math.max(steadyStatePoolSize, peakPoolSize) + 2,  // +2 para overhead
            dbMaxConnections / 2  // nunca mais de 50% do limite do banco
        );
        
        // Mínimo: manter algumas conexões prontas (evita overhead de criação)
        int minIdle = Math.max(2, recommendedMax / 4);
        
        System.out.printf("""
            HikariCP Sizing Analysis:
              RPS tocando DB: %.0f
              Query P50: %.0fms, P99: %.0fms
              Steady-state pool: %d conexões
              Peak pool: %d conexões
              → maximumPoolSize: %d
              → minimumIdle: %d
            %n""", rps, avgQueryMs, p99QueryMs, steadyStatePoolSize, peakPoolSize,
            recommendedMax, minIdle);
        
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(jdbcUrl);
        config.setUsername(username);
        config.setPassword(password);
        
        config.setMaximumPoolSize(recommendedMax);
        config.setMinimumIdle(minIdle);
        
        // Timeout de aquisição de conexão: alinhado com o SLO de latência
        // Se o SLO é P99 < 500ms e queries são 50ms, o pool não deve esperar > 200ms
        config.setConnectionTimeout(200);  // ms — fail fast se pool esgotado
        
        // Keepalive: mantém conexões ativas (evita timeout do banco/firewall)
        config.setKeepaliveTime(30_000);   // 30s
        config.setMaxLifetime(600_000);    // 10min — substitui conexão velha
        config.setIdleTimeout(300_000);    // 5min de idle antes de remover
        
        // Prepared statement cache: reutiliza planos de query
        config.addDataSourceProperty("cachePrepStmts", "true");
        config.addDataSourceProperty("prepStmtCacheSize", "250");
        config.addDataSourceProperty("prepStmtCacheSqlLimit", "2048");
        config.addDataSourceProperty("useServerPrepStmts", "true");  // MySQL/PostgreSQL
        
        // Pool name para métricas
        config.setPoolName("checkout-db-pool");
        
        // Métricas via Micrometer (se disponível)
        // config.setMetricRegistry(meterRegistry);
        
        return new HikariDataSource(config);
    }
    
    // Monitor de pool em tempo real
    public static void monitorPool(HikariDataSource ds) {
        var pool = ds.getHikariPoolMXBean();
        System.out.printf("""
            Pool '%s' status:
              Active: %d / %d (%.0f%% utilization)
              Idle: %d
              Awaiting: %d
            %n""",
            ds.getPoolName(),
            pool.getActiveConnections(), pool.getTotalConnections(),
            100.0 * pool.getActiveConnections() / Math.max(1, pool.getTotalConnections()),
            pool.getIdleConnections(),
            pool.getThreadsAwaitingConnection()
        );
        
        if (pool.getThreadsAwaitingConnection() > 0) {
            System.err.println("ALERTA: Pool esgotado! Threads aguardando conexão.");
        }
    }
}
```

---

## 3. N+1: Diagnóstico e Eliminação

### O problema N+1 em JPA

```java
// N+1 clássico — cada Order carrega seus Items em query separada
List<Order> orders = em.createQuery("SELECT o FROM Order o WHERE o.customerId = :id", Order.class)
    .setParameter("id", customerId)
    .getResultList();
// ↑ 1 query para carregar os orders

for (Order order : orders) {
    List<OrderItem> items = order.getItems(); // LAZY → 1 query ADICIONAL por order!
    // ↑ N queries extras = N+1 total
}
```

### Detectar N+1 via logging e instrumentação

```java
// QueryCountInterceptor.java — conta queries por requisição via Hibernate interceptor

import org.hibernate.EmptyInterceptor;
import java.util.concurrent.atomic.AtomicInteger;

public class QueryCountInterceptor extends EmptyInterceptor {
    
    private static final ThreadLocal<AtomicInteger> queryCount = 
        ThreadLocal.withInitial(AtomicInteger::new);
    
    public static void resetCount() {
        queryCount.get().set(0);
    }
    
    public static int getCount() {
        return queryCount.get().get();
    }
    
    @Override
    public String onPrepareStatement(String sql) {
        queryCount.get().incrementAndGet();
        return sql;
    }
}

// Uso em testes:
QueryCountInterceptor.resetCount();
List<Order> orders = orderService.findByCustomer(customerId);
int queries = QueryCountInterceptor.getCount();

assertThat(queries)
    .as("N+1 detectado: esperava 1 query, fez %d", queries)
    .isLessThanOrEqualTo(2);  // 1 para orders + 1 para items (fetch join)
```

### Soluções para N+1

```java
// Solução 1: JOIN FETCH (mais simples, uma query maior)
List<Order> orders = em.createQuery("""
    SELECT DISTINCT o FROM Order o
    LEFT JOIN FETCH o.items i
    LEFT JOIN FETCH i.product
    WHERE o.customerId = :id
    """, Order.class)
    .setParameter("id", customerId)
    .setHint("org.hibernate.query.hints.HINT_PASS_DISTINCT_THROUGH", false)
    .getResultList();
// Problema: MultipleBagFetchException se tiver múltiplas collections (List)
// Solução: usar Set em vez de List, ou fazer em múltiplos fetches

// Solução 2: @BatchSize (N+1 → ceil(N/batchSize) + 1)
@Entity
public class Order {
    @OneToMany(fetch = FetchType.LAZY)
    @BatchSize(size = 50)  // carrega 50 items por vez
    private List<OrderItem> items;
}
// Resultado: 100 orders → 1 + ceil(100/50) = 3 queries (vs 101)

// Solução 3: @EntityGraph (controle granular por use case)
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    
    @EntityGraph(attributePaths = {"items", "items.product", "customer"})
    List<Order> findByCustomerId(Long customerId);
    
    // Use case diferente: só precisa dos items (sem product)
    @EntityGraph(attributePaths = {"items"})
    List<Order> findByStatus(String status);
}

// Solução 4: Projeção DTO com JPQL (a mais eficiente — evita ORM overhead)
record OrderSummary(Long orderId, String status, Long itemCount, BigDecimal total) {}

List<OrderSummary> summaries = em.createQuery("""
    SELECT new com.example.OrderSummary(
        o.id, o.status, COUNT(i), SUM(i.price * i.quantity)
    )
    FROM Order o LEFT JOIN o.items i
    WHERE o.customerId = :id
    GROUP BY o.id, o.status
    """, OrderSummary.class)
    .setParameter("id", customerId)
    .getResultList();
// 1 query, retorna apenas os campos necessários, zero lazy loading possível
```

### N+1 em nível de microsserviço (DataLoader pattern)

```java
// GraphQL DataLoader — batching de calls entre serviços

import org.dataloader.DataLoader;
import org.dataloader.DataLoaderFactory;
import org.dataloader.BatchLoader;

public class ProductDataLoader {
    
    // Em vez de chamar product-service 1 vez por order:
    // BatchLoader agrupa todos os IDs e faz 1 chamada com múltiplos IDs
    public DataLoader<String, Product> createLoader(ProductServiceClient client) {
        BatchLoader<String, Product> batchLoader = productIds -> {
            // 1 chamada para N product IDs (ex: GET /products?ids=id1,id2,...,idN)
            return client.findByIds(productIds);
        };
        
        return DataLoaderFactory.newDataLoader(batchLoader);
    }
    
    // Uso no resolver GraphQL:
    public CompletableFuture<Product> product(Order order, DataFetchingEnvironment env) {
        DataLoader<String, Product> loader = env.getDataLoader("products");
        return loader.load(order.getProductId());  // agrupa automaticamente
    }
}
```

---

## 4. Análise de Query Plans sem DBA

```java
// QueryPlanAnalyzer.java — captura EXPLAIN ANALYZE do lado da aplicação

import javax.sql.DataSource;
import java.sql.*;
import java.util.*;

public class QueryPlanAnalyzer {
    
    private final DataSource dataSource;
    
    public QueryAnalysis analyzeQuery(String sql, Object... params) throws SQLException {
        try (Connection conn = dataSource.getConnection();
             PreparedStatement explainPs = conn.prepareStatement("EXPLAIN ANALYZE " + sql)) {
            
            for (int i = 0; i < params.length; i++) {
                explainPs.setObject(i + 1, params[i]);
            }
            
            List<String> planLines = new ArrayList<>();
            try (ResultSet rs = explainPs.executeQuery()) {
                while (rs.next()) {
                    planLines.add(rs.getString(1));
                }
            }
            
            return parsePlan(planLines);
        }
    }
    
    private QueryAnalysis parsePlan(List<String> planLines) {
        QueryAnalysis analysis = new QueryAnalysis();
        
        for (String line : planLines) {
            // Detectar Seq Scan (ausência de índice)
            if (line.contains("Seq Scan")) {
                String table = extractTableName(line);
                analysis.addIssue("SEQ_SCAN", 
                    "Full table scan em " + table + " — considerar índice");
            }
            
            // Detectar loops altos (N+1 no nível do banco)
            if (line.contains("loops=")) {
                int loops = extractNumber(line, "loops=");
                if (loops > 100) {
                    analysis.addIssue("HIGH_LOOPS",
                        "Nested loop com " + loops + " iterações — problema de N+1 no banco");
                }
            }
            
            // Extrair custo estimado vs real
            if (line.contains("cost=") && line.contains("actual time=")) {
                double estCost = extractDouble(line, "cost=");
                double actualMs = extractDouble(line, "actual time=");
                
                if (actualMs > estCost * 10) {
                    analysis.addIssue("STATS_OUTDATED",
                        String.format("Custo estimado %.1f mas tempo real %.1fms (%.0fx) — ANALYZE pendente",
                            estCost, actualMs, actualMs / estCost));
                }
            }
            
            // Detectar hash joins pesados (possível falta de índice em JOIN)
            if (line.contains("Hash Join") && line.contains("rows=")) {
                int rows = extractNumber(line, "rows=");
                if (rows > 10_000) {
                    analysis.addIssue("HEAVY_HASH_JOIN",
                        "Hash Join de " + rows + " linhas — verificar índice na coluna de join");
                }
            }
        }
        
        analysis.setPlanText(String.join("\n", planLines));
        return analysis;
    }
    
    private String extractTableName(String line) {
        // "Seq Scan on orders  (cost=..."  → "orders"
        var matcher = java.util.regex.Pattern.compile("Seq Scan on (\\w+)").matcher(line);
        return matcher.find() ? matcher.group(1) : "unknown";
    }
    
    private int extractNumber(String line, String prefix) {
        var matcher = java.util.regex.Pattern.compile(prefix + "(\\d+)").matcher(line);
        return matcher.find() ? Integer.parseInt(matcher.group(1)) : 0;
    }
    
    private double extractDouble(String line, String prefix) {
        var matcher = java.util.regex.Pattern.compile(prefix + "([\\d.]+)").matcher(line);
        return matcher.find() ? Double.parseDouble(matcher.group(1)) : 0;
    }
    
    public record QueryAnalysis(
        List<String> issues,
        Map<String, String> issueDetails,
        String planText
    ) {
        public QueryAnalysis() {
            this(new ArrayList<>(), new LinkedHashMap<>(), "");
        }
        
        public void addIssue(String type, String detail) {
            issues.add(type);
            issueDetails.put(type, detail);
        }
        
        public void setPlanText(String text) {}
        
        public boolean hasIssues() { return !issues.isEmpty(); }
    }
}
```

### Monitoramento de slow queries via Micrometer

```java
// SlowQueryInterceptor.java — detecta queries lentas no lado JVM

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import io.micrometer.core.instrument.*;

@Aspect
public class SlowQueryMonitor {
    
    private final MeterRegistry registry;
    private final Timer queryTimer;
    private final Counter slowQueryCounter;
    
    private static final long SLOW_QUERY_THRESHOLD_MS = 100;
    
    public SlowQueryMonitor(MeterRegistry registry) {
        this.registry = registry;
        this.queryTimer = Timer.builder("db.query.duration")
            .description("Database query duration")
            .register(registry);
        this.slowQueryCounter = Counter.builder("db.query.slow")
            .description("Number of slow queries")
            .register(registry);
    }
    
    @Around("@annotation(org.springframework.data.jpa.repository.Query)")
    public Object monitorQuery(ProceedingJoinPoint pjp) throws Throwable {
        String queryName = pjp.getSignature().toShortString();
        
        Timer.Sample sample = Timer.start(registry);
        long startNs = System.nanoTime();
        
        try {
            return pjp.proceed();
        } finally {
            long elapsedMs = (System.nanoTime() - startNs) / 1_000_000;
            sample.stop(Timer.builder("db.query.duration")
                .tag("query", queryName)
                .register(registry));
            
            if (elapsedMs > SLOW_QUERY_THRESHOLD_MS) {
                slowQueryCounter.increment();
                // Log com contexto de trace (para correlacionar com Jaeger)
                var span = io.opentelemetry.api.trace.Span.current();
                span.setAttribute("db.slow_query_ms", elapsedMs);
                span.setAttribute("db.query_name", queryName);
                
                if (elapsedMs > 1000) {
                    span.setStatus(io.opentelemetry.api.trace.StatusCode.ERROR, "very_slow_query");
                }
            }
        }
    }
}
```

---

## 5. Read/Write Splitting

```java
// DataSourceRouter.java — roteia reads para réplicas, writes para master

import org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource;

public class ReadWriteDataSourceRouter extends AbstractRoutingDataSource {
    
    public enum DataSourceType {
        READ, WRITE
    }
    
    private static final ThreadLocal<DataSourceType> contextHolder = 
        new ThreadLocal<>();
    
    public static void setRead() { contextHolder.set(DataSourceType.READ); }
    public static void setWrite() { contextHolder.set(DataSourceType.WRITE); }
    public static void clear() { contextHolder.remove(); }
    
    @Override
    protected Object determineCurrentLookupKey() {
        return contextHolder.get();
    }
}

// Aspecto para aplicar automaticamente com base em @Transactional
@Aspect
@Order(Ordered.HIGHEST_PRECEDENCE)
public class DataSourceRoutingAspect {
    
    @Around("@annotation(transactional)")
    public Object routeDataSource(
        ProceedingJoinPoint pjp, 
        org.springframework.transaction.annotation.Transactional transactional
    ) throws Throwable {
        try {
            if (transactional.readOnly()) {
                ReadWriteDataSourceRouter.setRead();
            } else {
                ReadWriteDataSourceRouter.setWrite();
            }
            return pjp.proceed();
        } finally {
            ReadWriteDataSourceRouter.clear();
        }
    }
}

// Uso nos services:
@Service
public class OrderService {
    
    @Transactional(readOnly = true)  // → vai para réplica
    public List<Order> findByCustomer(Long customerId) {
        return orderRepository.findByCustomerId(customerId);
    }
    
    @Transactional  // → vai para master
    public Order createOrder(CreateOrderRequest request) {
        return orderRepository.save(new Order(request));
    }
}
```

---

## 6. ORM vs JDBC Direto: Quando Cada Um Vale

```java
// OrmVsJdbcBenchmark.java — mede o custo real do ORM vs JDBC em hot paths

import org.openjdk.jmh.annotations.*;
import java.util.concurrent.TimeUnit;
import java.sql.*;
import java.util.List;

@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@Warmup(iterations = 3, time = 5)
@Measurement(iterations = 5, time = 10)
@Fork(1)
public class OrmVsJdbcBenchmark {
    
    private EntityManager em;
    private DataSource dataSource;
    
    @Benchmark
    public List<OrderSummary> jpaQuery() {
        return em.createQuery("""
            SELECT new OrderSummary(o.id, o.status, COUNT(i), SUM(i.price))
            FROM Order o JOIN o.items i
            WHERE o.status = 'PENDING'
            GROUP BY o.id, o.status
            """, OrderSummary.class)
            .setMaxResults(100)
            .getResultList();
    }
    
    @Benchmark
    public List<OrderSummary> jdbcQuery() throws SQLException {
        List<OrderSummary> results = new ArrayList<>();
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement("""
                SELECT o.id, o.status, COUNT(i.id), COALESCE(SUM(i.price), 0)
                FROM orders o LEFT JOIN order_items i ON i.order_id = o.id
                WHERE o.status = 'PENDING'
                GROUP BY o.id, o.status
                LIMIT 100
                """)) {
            
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    results.add(new OrderSummary(
                        rs.getLong(1), rs.getString(2),
                        rs.getLong(3), rs.getBigDecimal(4)
                    ));
                }
            }
        }
        return results;
    }
    
    /*
    Resultados típicos (JDK 21, PostgreSQL 15):
    
    Benchmark                     Mode  Cnt   Score  Error  Units
    OrmVsJdbcBenchmark.jpaQuery  thrpt   5   892.3 ± 15.2  ops/s
    OrmVsJdbcBenchmark.jdbcQuery thrpt   5  1234.5 ± 22.8  ops/s  ← ~38% mais rápido
    
    Overhead JPA/Hibernate:
    - Parsing JPQL para SQL: ~0.5ms (amortizado com cache de query)
    - First-level cache check: ~0.1ms
    - Entity lifecycle management: ~0.3ms por entidade
    - Total overhead: ~1-3ms por query (JDBC vai direto)
    
    Conclusão:
    - Para APIs de alta frequência (> 500 RPS): considerar JDBC/JOOQ para hot paths
    - Para lógica de negócio complexa: JPA é mais produtivo
    - Usar DTO projections JPA reduz o overhead de ORM em 50-70%
    */
}
```

---

## 7. Laboratório Prático

### Lab 4.3.3: Diagnóstico de N+1 e Pool Sizing

```java
// DatabasePerformanceLab.java

import javax.sql.DataSource;
import com.zaxxer.hikari.*;
import java.sql.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class DatabasePerformanceLab {
    
    public static void main(String[] args) throws Exception {
        // 1. Criar banco H2 em memória com dados de teste
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1");
        config.setMaximumPoolSize(10);
        config.setMinimumIdle(2);
        config.setConnectionTimeout(200);
        config.setPoolName("lab-pool");
        
        HikariDataSource ds = new HikariDataSource(config);
        
        // Setup do schema
        try (Connection conn = ds.getConnection();
             Statement stmt = conn.createStatement()) {
            stmt.execute("CREATE TABLE orders (id BIGINT PRIMARY KEY, customer_id BIGINT, status VARCHAR(20))");
            stmt.execute("CREATE TABLE order_items (id BIGINT PRIMARY KEY, order_id BIGINT, product_id BIGINT, price DECIMAL)");
            stmt.execute("CREATE INDEX idx_order_customer ON orders(customer_id)");
            
            // Inserir 1000 orders com 5 items cada
            for (int i = 1; i <= 1000; i++) {
                stmt.execute("INSERT INTO orders VALUES (" + i + ", " + (i % 100) + ", 'PENDING')");
                for (int j = 1; j <= 5; j++) {
                    int itemId = (i - 1) * 5 + j;
                    stmt.execute("INSERT INTO order_items VALUES (" + itemId + ", " + i + ", " + j + ", 9.99)");
                }
            }
        }
        
        // Cenário 1: N+1 simulado (sem join)
        System.out.println("=== Cenário 1: N+1 sem JOIN ===");
        AtomicInteger queryCount = new AtomicInteger();
        long start = System.currentTimeMillis();
        
        try (Connection conn = ds.getConnection();
             PreparedStatement ordersPs = conn.prepareStatement(
                 "SELECT id FROM orders WHERE customer_id = ?")) {
            ordersPs.setLong(1, 1L);
            List<Long> orderIds = new ArrayList<>();
            try (ResultSet rs = ordersPs.executeQuery()) {
                while (rs.next()) orderIds.add(rs.getLong(1));
                queryCount.incrementAndGet();
            }
            
            // N+1: 1 query por order
            for (Long orderId : orderIds) {
                try (PreparedStatement itemsPs = conn.prepareStatement(
                     "SELECT COUNT(*) FROM order_items WHERE order_id = ?")) {
                    itemsPs.setLong(1, orderId);
                    try (ResultSet rs = itemsPs.executeQuery()) {
                        rs.next();
                        queryCount.incrementAndGet();
                    }
                }
            }
        }
        System.out.printf("Queries executadas: %d, Tempo: %dms%n",
            queryCount.get(), System.currentTimeMillis() - start);
        
        // Cenário 2: Com JOIN (1 query)
        System.out.println("\n=== Cenário 2: Com JOIN ===");
        queryCount.set(0);
        start = System.currentTimeMillis();
        
        try (Connection conn = ds.getConnection();
             PreparedStatement ps = conn.prepareStatement("""
                SELECT o.id, COUNT(i.id) as item_count
                FROM orders o LEFT JOIN order_items i ON i.order_id = o.id
                WHERE o.customer_id = ?
                GROUP BY o.id
                """)) {
            ps.setLong(1, 1L);
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {} // consome o resultado
                queryCount.incrementAndGet();
            }
        }
        System.out.printf("Queries executadas: %d, Tempo: %dms%n",
            queryCount.get(), System.currentTimeMillis() - start);
        
        // Cenário 3: Pool esgotamento sob carga
        System.out.println("\n=== Cenário 3: Pool Sizing sob Carga ===");
        ExecutorService executor = Executors.newFixedThreadPool(50);
        AtomicLong timeoutCount = new AtomicLong();
        AtomicLong successCount = new AtomicLong();
        
        List<Future<?>> futures = new ArrayList<>();
        for (int i = 0; i < 200; i++) {
            futures.add(executor.submit(() -> {
                try (Connection conn = ds.getConnection()) {
                    Thread.sleep(50);  // simula query de 50ms
                    successCount.incrementAndGet();
                } catch (SQLTimeoutException e) {
                    timeoutCount.incrementAndGet();
                } catch (Exception e) {
                    if (e.getMessage().contains("Connection is not available")) {
                        timeoutCount.incrementAndGet();
                    }
                }
            }));
        }
        
        for (Future<?> f : futures) {
            try { f.get(); } catch (Exception e) {}
        }
        executor.shutdown();
        
        System.out.printf("200 requests com pool=10: %d sucesso, %d timeout%n",
            successCount.get(), timeoutCount.get());
        System.out.printf("Pool metrics: %d/%d ativo, %d aguardando%n",
            ds.getHikariPoolMXBean().getActiveConnections(),
            ds.getHikariPoolMXBean().getTotalConnections(),
            ds.getHikariPoolMXBean().getThreadsAwaitingConnection());
        
        ds.close();
    }
}
```

---

## 8. Erros Comuns e Como Evitá-los

### 1. Connection pool muito grande (pool bloat)

**Problema:** Pool de 200 conexões para um PostgreSQL com `max_connections=100`. O banco rejeita metade das conexões.

**Solução:** `maximumPoolSize ≤ max_connections / número_de_aplicações`. Para PostgreSQL de produção, usar PgBouncer como pooler do lado do banco.

### 2. `@Transactional` em operações não-banco

**Problema:** `@Transactional` em um método que faz HTTP call externo — a transação (e a conexão do pool) fica aberta durante o tempo de espera da chamada HTTP (potencialmente segundos).

**Solução:** Mover a transação para o menor escopo possível. Fazer chamadas HTTP FORA da transação.

### 3. Hibernate `open-session-in-view`

**Problema:** `spring.jpa.open-in-view=true` (padrão!) mantém a sessão Hibernate aberta durante toda a requisição HTTP — incluindo serialização JSON, que pode triggar lazy loads.

**Solução:** `spring.jpa.open-in-view=false` + DTO projections explícitas.

### 4. Ignorar prepared statement caching em PostgreSQL

**Problema:** Cada query cria um novo prepared statement no PostgreSQL, causando parsing e planning repetidos.

**Solução:** `prepareThreshold=5` (padrão Postgres JDBC) — after 5 executions, prepara server-side. Verificar com `pg_stat_statements`.

---

## 9. Conexões com Outros Módulos

- **1.8.2 (Connection Pools Básico):** Fundação deste módulo
- **4.2.3 (Cache Distribuído):** Cache elimina hits ao banco, reduzindo pressão no pool
- **4.4.3 (Incident Management):** Pool esgotamento e N+1 são causas frequentes de incidentes
- **4.2.1 (Distributed Tracing):** Spans de DB permitem identificar N+1 nos traces

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Pool size via Little's Law: L = λW / utilização — não por regra de bolso
- N+1 tem três formas: ORM lazy loading, loop de queries em código, e nested loops no banco — cada uma com solução diferente
- EXPLAIN ANALYZE do lado da aplicação revela planos ruins sem acesso DBA
- Read/Write splitting aumenta throughput de leitura sem escalar o master
- ORM projections DTO reduzem overhead em 50-70% vs entidades completas — usar em hot paths

**Próximo módulo:** 4.4.1 — Performance Review: Code Review Focado em Performance abordará como incorporar análise de performance no processo de revisão de código.
