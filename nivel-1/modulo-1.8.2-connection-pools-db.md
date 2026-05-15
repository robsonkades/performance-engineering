# Módulo 1.8.2 — Connection Pools e Performance de Banco de Dados

> **Pré-requisitos:** módulos 1.1.3 (Little's Law), 1.5.2 (Threads e Virtual Threads), 1.8.1 (Load Testing)
> **Tempo estimado:** 4 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### A maioria dos problemas de performance está na fronteira Java–banco

Em investigações típicas de incidente em serviços Java, os top 3 causas de latência alta são:

1. **Connection pool esgotado:** threads esperando por uma conexão disponível enquanto o pool está cheio, cada uma segurando por mais tempo do que o necessário
2. **N+1 queries:** ORM carregando 1 objeto via query, depois N queries adicionais para relacionamentos lazy
3. **Queries sem índice ou com plano ruim:** full table scan em tabela de 10M linhas quando um índice resolveria com acesso em log(N)

Nenhum desses problemas aparece no código Java em si. Aparecem na **interface** com o banco de dados. O profiler de CPU pode não mostrar nada de errado — o tempo está sendo gasto em I/O de rede aguardando resposta do banco, não em CPU da JVM.

O connection pool é o choke point que define o throughput máximo de qualquer serviço com acesso a banco. Aplicar Little's Law (L = λ × W) a pools revela por que um pool de 10 conexões servindo 200 threads do Tomcat é uma garantia matemática de degradação sob carga moderada.

### Sintomas típicos

- p50 baixo, p99 muito alto (bimodalidade): alguns requests pegam conexão imediatamente, outros esperam na fila do pool
- `hikaricp.connections.pending > 0` em monitoramento
- GC não explica os picos de latência — mas o GC log está limpo
- `pg_stat_activity` mostra conexões em estado `idle in transaction` por muito tempo
- Logs do Hibernate mostram dezenas de queries por request quando deveria ser 1–2

---

## 2. Fundamentos Conceituais

### 2.1 JDBC e o ciclo de vida de uma conexão

JDBC (Java Database Connectivity) é a API de baixo nível que abstrai protocolos de banco específicos. O ciclo sem pool:

```
1. Class.forName("org.postgresql.Driver")         ← registra driver (uma vez)
2. DriverManager.getConnection(url, user, pass)   ← TCP handshake + auth (~5-50ms)
3. conn.prepareStatement(sql)                     ← parse + plan no servidor DB
4. ps.executeQuery()                              ← rede + execução + retorno
5. rs.next() / rs.getString(...)                  ← desserializar protocolo de rede
6. conn.close()                                   ← TCP FIN + limpeza no servidor
```

Custo de `getConnection()` sem pool: **5–50ms** (TCP + TLS + autenticação + negotiation). Com pool, o custo é **< 1ms** (pegar objeto da lista local, sem rede).

### 2.2 Connection pool — o que ele faz

Um connection pool mantém N conexões TCP abertas permanentemente. `getConnection()` retorna uma conexão já estabelecida (O(1) sem rede). `connection.close()` não fecha o socket — retorna a conexão ao pool.

```
Sem pool: cada request → abre conexão (50ms) → query (10ms) → fecha (5ms) = 65ms
Com pool: cada request → pega conexão (<1ms) → query (10ms) → devolve (<1ms) = 12ms
          5× mais rápido, e o custo de abertura é amortizado indefinidamente
```

### 2.3 Transaction isolation levels

Cada nível de isolamento tem custo diferente no banco de dados:

| Nível | Lê dados sujos? | Non-repeatable read? | Phantom read? | Overhead |
|-------|----------------|---------------------|---------------|----------|
| READ UNCOMMITTED | Sim | Sim | Sim | Mínimo |
| READ COMMITTED | Não | Sim | Sim | Baixo (default PG) |
| REPEATABLE READ | Não | Não | Sim (MySQL sim) | Médio |
| SERIALIZABLE | Não | Não | Não | Alto |

O default do PostgreSQL e MySQL é **READ COMMITTED**. Subir para SERIALIZABLE aumenta o overhead de locking e pode causar deadlocks e rollbacks extras. Use o nível mais baixo que sua consistência exige.

### 2.4 Prepared statements vs. simple statements

```
Statement (sem preparo):
  1. Enviar SQL texto para o servidor
  2. Servidor: parse SQL → criar query plan → executar
  Custo: parse + plan em toda execução (5–50ms extra em queries complexas)

PreparedStatement:
  1. Primeira vez: enviar SQL com placeholders → servidor parseia + plana → retorna statement ID
  2. Execuções seguintes: enviar statement ID + parâmetros → servidor executa com plan cacheado
  Custo: apenas execução nas chamadas subsequentes
  
Economia em queries frequentes: 50–90% do custo de parse/plan eliminado
```

### 2.5 N+1 Query Problem

Fenômeno onde 1 query de lista dispara N queries adicionais:

```sql
-- Query 1: busca N orders
SELECT * FROM orders WHERE status = 'PENDING';  -- retorna 100 rows

-- Para cada order: 1 query para buscar customer
SELECT * FROM customers WHERE id = ?;  -- × 100 = 100 queries adicionais

-- Total: 101 queries ao invés de 1 com JOIN
```

Em JPA/Hibernate, ocorre com relacionamentos `@ManyToOne` com `fetch = LAZY` (o default) quando a entidade relacionada é acessada dentro de um loop.

---

## 3. Base Teórica

### 3.1 Little's Law para sizing de pool

```
L = λ × W

L = número de conexões necessárias (pool size)
λ = throughput de operações de banco (queries/s)
W = latência média de cada query (segundos)

Exemplo com carga moderada:
  λ = 200 req/s, cada req faz 1 query de 20ms
  L = 200 × 0.020 = 4 conexões

Exemplo com carga alta e queries lentas:
  λ = 500 req/s, cada req faz 2 queries de 50ms médio
  λ_db = 500 × 2 = 1.000 queries/s
  L = 1.000 × 0.050 = 50 conexões

Fator de segurança (buffer para picos):
  pool_size = L × 1.5 a 2.0

Limitação superior:
  pool_size ≤ db.max_connections / N_instâncias_app
```

### 3.2 Modelo M/M/c — pool como fila com c servidores

O pool de conexões é modelado como sistema M/M/c (chegadas Poisson, serviço exponencial, c = pool size):

```
λ = taxa de chegada de queries (queries/s)
μ = taxa de serviço de cada conexão (1/latência_média)
c = pool size (número de "servidores")
ρ = λ/(c×μ) = utilização por conexão

Para ρ < 1.0: sistema estável (não satura)
Para ρ → 1.0: fila → ∞ (latência de espera explode)

Probabilidade de espera (fórmula Erlang C):
P(espera) = (c×ρ)^c / (c! × (1-ρ)) × P₀

Onde P₀ é a probabilidade de pool vazio.

Tempo médio de espera na fila:
W_fila = P(espera) / (c × μ × (1-ρ))

Exemplo prático (c=10, μ=20 queries/s por conexão, λ=160 queries/s):
  ρ = 160/(10×20) = 0.80  ← 80% de utilização
  W_fila ≈ pequeno (< 2ms) — sistema funciona bem

  Se λ sobe para 180 queries/s: ρ = 0.90
  W_fila ≈ 5–10ms de espera de pool (começa a ser perceptível)

  Se λ = 198 queries/s: ρ = 0.99
  W_fila → dezenas de ms — qualquer pico esgota o pool
```

### 3.3 HikariCP pool sizing — fórmula de Postgres

Pesquisa citada pelo HikariCP (baseada em análise do PostgreSQL):

```
pool_size_ótimo = N_cores_DB × 2 + N_discos_efetivos

Onde:
  N_cores_DB = CPUs físicos do servidor de banco (não virtual)
  N_discos_efetivos = número de discos spindle (1 para SSD, N para RAID de HDs)

Exemplo: servidor DB de 8 cores, 1 NVMe SSD:
  pool_size = 8 × 2 + 1 = 17 conexões por instância de aplicação

Intuição: banco de dados passa tempo em I/O de disco e network,
          não apenas em CPU. Mais conexões que o necessário aumentam
          context switching no servidor DB sem aumentar throughput.
          O "sweet spot" é aproximadamente N_cores × 2.
```

### 3.4 Decomposição de latência total

```
T_total_request = T_pool_wait + T_connection_acquire + T_db_execute + T_network + T_serialization

T_pool_wait:          tempo esperando conexão disponível no pool (idealmente 0)
T_connection_acquire: tempo de pegar conexão da lista (< 1ms com HikariCP)
T_db_execute:         parse + plan + execute no servidor DB (10ms–10s)
T_network:            ida e volta na rede (0.1ms local, 1-5ms cloud, 10ms+ cross-region)
T_serialization:      desserializar resultado JDBC → objetos Java

Diagnóstico por exclusão:
  Apenas T_pool_wait: hikaricp.connections.acquire p99 alto → pool saturado
  Apenas T_db_execute: pg_stat_statements mostra query lenta → índice/plan
  Ambos: pool saturado E queries lentas (problema composto)
```

---

## 4. Funcionamento na JVM

### 4.1 HikariCP — ConcurrentBag internals

O coração do HikariCP é o `ConcurrentBag<PoolEntry>`, uma estrutura lock-free especializada:

```java
// Estrutura interna simplificada do ConcurrentBag:
class ConcurrentBag<T> {
    // Lista global de todos os itens (shared)
    CopyOnWriteArrayList<T> sharedList;
    
    // Lista local por thread chamadora — KEY para performance:
    ThreadLocal<List<Object>> threadList;
    
    // Fila de threads esperando por um item disponível:
    SynchronousQueue<T> handoffQueue;
    
    T borrow(long timeout) {
        // 1. Verificar lista local primeiro (O(1), sem CAS, sem lock):
        List<Object> list = threadList.get();
        for (int i = list.size() - 1; i >= 0; i--) {
            Object entry = list.get(i);
            if (entry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
                return (T) entry;  // ← hit na lista local: ~nanosegundos
            }
        }
        
        // 2. Tentar na lista global com CAS (sem lock global):
        for (T entry : sharedList) {
            if (entry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
                threadList.get().add(entry);  // adicionar à lista local para próxima vez
                return entry;  // ← CAS na lista global: ~microsegundos
            }
        }
        
        // 3. Nenhuma disponível: aguardar com timeout:
        return handoffQueue.poll(timeout, MILLISECONDS);  // ← espera: pool saturado
    }
    
    void requite(T entry) {
        // Muda estado para NOT_IN_USE
        entry.setState(STATE_NOT_IN_USE);
        // Notifica thread esperando via handoffQueue (se houver)
        if (waiters > 0) handoffQueue.offer(entry);
    }
}
```

A lista thread-local é a razão pela qual HikariCP tem overhead de alocação de < 1µs em cenários típicos de thread-per-request: a mesma thread que devolveu a conexão vai pegá-la na próxima vez diretamente da sua lista local, sem nenhum CAS nem lock.

### 4.2 Spring @Transactional — como o proxy funciona

```java
// Quando você escreve:
@Service
public class OrderService {
    @Transactional
    public void processOrder(long id) { ... }
}

// Spring cria (via CGLIB) um proxy em torno do bean:
class OrderService$$SpringCGLIB$$0 extends OrderService {
    @Override
    public void processOrder(long id) {
        // Antes do método:
        TransactionSynchronizationManager.bindResource(dataSource, conn);
        // getConnection() do pool → bind à thread atual
        
        try {
            super.processOrder(id);  // chama o método real
            conn.commit();
        } catch (RuntimeException e) {
            conn.rollback();
            throw e;
        } finally {
            // Após o método:
            TransactionSynchronizationManager.unbindResource(dataSource);
            conn.close();  // retorna ao pool, não fecha o socket!
        }
    }
}
```

Implicação: a conexão é amarrada à thread da requisição **desde o início do método @Transactional até o final**. Qualquer I/O externo (HTTP, gRPC, sleep) dentro do método segura a conexão durante todo esse tempo.

### 4.3 Prepared statement caching no PostgreSQL JDBC Driver

```
PostgreSQL JDBC (pgjdbc) tem cache de prepared statements por conexão:

Comportamento default:
  prepareThreshold = 5  ← após 5 execuções do mesmo SQL, o driver usa server-side prepare
  preparedStatementCacheQueries = 256  ← máximo de statements cacheados por conexão

Fluxo:
  Execuções 1–4: "simple query protocol" (text mode, parse+plan a cada vez)
  Execução 5:    driver envia Parse + Bind ao servidor → statement ID retornado
  Execuções 6+:  driver envia apenas Bind + Execute com o statement ID

Com pool de 20 conexões:
  20 conexões × 256 statements = até 5.120 prepared statements no servidor
  Cada statement consome memória no servidor (~2KB)
  Obs: esses são prepared statements de sessão (extended query protocol), NÃO
  confundir com max_prepared_transactions (que é para two-phase commit, 2PC)

Para queries altamente variáveis (WHERE id IN (?, ?, ...) com N variável):
  Problema: cada variação é um statement diferente → cache miss constante
  Solução: usar UNNEST(?) ou batch com array fixo ou limitar N
```

### 4.4 JDBC Batching — reduzindo round-trips

```java
// Sem batch: N round-trips ao banco
for (Order order : orders) {
    ps.setLong(1, order.getId());
    ps.setString(2, "PROCESSED");
    ps.executeUpdate();  // ← 1 round-trip por order
}
// 1000 orders = 1000 round-trips × 1ms = 1 segundo mínimo (apenas rede)

// Com batch: 1 round-trip por batch
ps = conn.prepareStatement("UPDATE orders SET status=? WHERE id=?");
for (Order order : orders) {
    ps.setString(1, "PROCESSED");
    ps.setLong(2, order.getId());
    ps.addBatch();  // acumula localmente
}
int[] results = ps.executeBatch();  // ← 1 round-trip para N updates
// 1000 orders em 1 batch ≈ 5-10ms vs. 1000ms — 100× mais rápido

// Com Hibernate batch (application.properties):
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

### 4.5 Connection leak detection

```java
// HikariCP detecta leaks via:
// leak-detection-threshold: se uma conexão não for devolvida em X ms, loga warning

// Internamente: ScheduledThreadPoolExecutor verifica conexões "in use" a cada threshold
// Se conn.getElapsedBorrowedTime() > threshold:
//   log.warn("Apparent connection leak detected from {}", conn.getStackTrace())

// O stack trace é capturado no momento do borrow() — custo extra:
// Apenas ativo se threshold > 0 (default = 0 = desabilitado)
// Para produção: threshold = 60000 (60 segundos) — detecta leaks sem alertar em operações normais
```

---

## 5. Ferramentas e Instrumentação

### 5.1 Métricas HikariCP via Micrometer

```yaml
# application.yml (Spring Boot — Micrometer auto-configura HikariCP metrics)
management:
  metrics:
    enable:
      hikaricp: true
```

```
Métricas disponíveis e seus thresholds de alerta:

hikaricp.connections              — total de conexões no pool
hikaricp.connections.active       — em uso agora (alarme se sempre = max)
hikaricp.connections.idle         — disponíveis (alarme se sempre = 0)
hikaricp.connections.pending      — threads esperando por conexão (CRÍTICO se > 0 por > 5s)
hikaricp.connections.timeout      — total acumulado de timeouts (CRÍTICO se > 0)
hikaricp.connections.acquire      — histogram de tempo para adquirir conexão
                                    p99 > 10ms = problema; p99 > 100ms = crítico
hikaricp.connections.usage        — histogram de tempo que a conexão ficou emprestada
                                    cresce gradualmente = possível leak ou query lenta
hikaricp.connections.creation     — tempo para criar nova conexão (TCP + auth)
                                    alto = problema de rede ou DB sobrecarregado
```

### 5.2 pg_stat_statements — queries mais lentas

```sql
-- Habilitar no PostgreSQL:
-- postgresql.conf: shared_preload_libraries = 'pg_stat_statements'
-- Depois: CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Top 20 queries por tempo médio de execução:
SELECT
    left(query, 100) AS query_preview,
    calls,
    round(total_exec_time::numeric / calls, 2) AS avg_ms,
    round(stddev_exec_time::numeric, 2) AS stddev_ms,
    round(max_exec_time::numeric, 2) AS max_ms,
    round(total_exec_time::numeric, 2) AS total_ms
FROM pg_stat_statements
WHERE calls > 100
ORDER BY total_exec_time DESC
LIMIT 20;

-- Queries com alta variância (inconsistentes — suspeito de plan mudando):
SELECT left(query, 100), calls,
       round(avg_exec_time::numeric, 2) AS avg_ms,
       round(stddev_exec_time::numeric, 2) AS stddev_ms,
       round((stddev_exec_time/NULLIF(avg_exec_time, 0) * 100)::numeric, 1) AS cv_percent
FROM pg_stat_statements
WHERE calls > 100 AND stddev_exec_time > avg_exec_time
ORDER BY cv_percent DESC;
-- CV > 100% indica query com plano instável (trocando entre seq scan e index scan)
```

### 5.3 pg_stat_activity — conexões e seu estado

```sql
-- Conexões por estado (running agora vs. idle in transaction vs. idle):
SELECT state, count(*) as count, 
       max(now() - state_change) AS longest_in_state
FROM pg_stat_activity
WHERE datname = current_database()
GROUP BY state
ORDER BY count DESC;

-- Conexões idle in transaction por muito tempo (bug no código):
SELECT pid, usename, application_name, state,
       now() - state_change AS time_in_state,
       left(query, 100) AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND state_change < now() - interval '10 seconds'
ORDER BY time_in_state DESC;
```

### 5.4 EXPLAIN ANALYZE para query plans

```sql
-- Analisar plan de execução com dados reais:
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT o.id, o.status, c.name
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'PENDING'
LIMIT 100;

-- O que buscar:
-- "Seq Scan" em tabela grande com filtro → falta índice
-- "Nested Loop" com inner "Seq Scan" → join sem índice na FK
-- "Rows Removed by Filter: X" alto → estatísticas desatualizadas → ANALYZE
-- "actual rows" muito diferente de "rows" → ANALYZE necessário
-- "Buffers: hit=X miss=Y" → Y alto = I/O de disco (sem cache de buffer pool)
```

### 5.5 Overhead das ferramentas

| Ferramenta | Overhead | Uso recomendado |
|------------|----------|-----------------|
| Micrometer HikariCP metrics | < 0.1% | Monitoramento contínuo em prod |
| pg_stat_statements | ~2% CPU no DB | Contínuo, mas monitorar |
| `EXPLAIN ANALYZE` | Executa a query | Diagnóstico, nunca em hot path |
| `pg_stat_activity` | Zero (view) | Contínuo |
| leak-detection-threshold | ~0.5% (stack capture) | Staging, diagnóstico prod |

---

## 6. Metodologia Prática

### 6.1 Diagnóstico de pool saturado — processo passo a passo

```
1. CONFIRMAR saturação:
   hikaricp.connections.pending > 0 por mais de 5 segundos
   hikaricp.connections.acquire p99 > 10ms
   OU: logs de "Unable to acquire JDBC Connection" / ConnectionTimeoutException

2. MEDIR carga atual:
   λ = req/s atual (do load balancer ou Micrometer)
   W = hikaricp.connections.usage p50 (latência média de uso de conexão)
   L_necessário = λ × W (Little's Law)
   Comparar com pool size atual

3. IDENTIFICAR causa raiz:
   a) L_necessário > pool_size → pool subdimensionado → aumentar pool_size
   b) W cresce com o tempo → query ficando lenta (índice faltando, lock contention)
   c) W muito alto por req específicos → N+1 queries
   d) pg_stat_activity mostra "idle in transaction" → I/O externo dentro de @Transactional

4. CORRIGIR:
   Causa a: aumentar maximum-pool-size incrementalmente (monitorar DB max_connections)
   Causa b: EXPLAIN ANALYZE query lenta, adicionar índice, ANALYZE tabela
   Causa c: JOIN FETCH, @BatchSize, ou DTO projection
   Causa d: mover I/O externo para fora de @Transactional

5. VALIDAR:
   Re-medir hikaricp.connections.pending e acquire p99 sob a mesma carga
```

### 6.2 Fluxo de decisão: pool size

```
Passo 1: calcular L via Little's Law
  λ_db = req/s × queries_por_req
  W = latência média de query (segundos)
  L = λ_db × W

Passo 2: verificar limite superior
  max_por_instância = db.max_connections / N_instâncias_app
  L = min(L × 1.5, max_por_instância)  ← buffer de 50% para picos

Passo 3: verificar limite inferior (pesquisa HikariCP)
  L_mínimo = N_cores_DB × 2 + 1
  L = max(L, L_mínimo)

Passo 4: validar empiricamente
  Monitorar hikaricp.connections.pending sob carga de pico
  Se pending > 0: aumentar L em 20% e repetir
  Se idle ≈ L sempre (pool superestimado): reduzir L em 20% e verificar

Passo 5: considerar impacto no servidor DB
  L × N_instâncias = conexões totais no servidor DB
  Deve ser ≤ postgresql.max_connections (default 100) × 0.8
  (reservar 20% para conexões admin e monitoring)
```

### 6.3 Checklist de diagnóstico de N+1

```
Para cada endpoint lento com JPA/Hibernate:

1. Habilitar temporariamente:
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.format_sql=true
   logging.level.org.hibernate.SQL=DEBUG
   logging.level.org.hibernate.type.descriptor.sql=TRACE

2. Fazer uma requisição e contar queries no log
   1 query = sem N+1
   N+1 queries = N+1 confirmado

3. Identificar qual relacionamento lazy está causando:
   Procurar queries repetidas com parâmetros diferentes (WHERE id = ?, WHERE id = ?)

4. Aplicar correção (ver seção Hands-on)

5. Desabilitar show-sql (não deixar em produção!)
```

---

## 7. Hands-on / Laboratório

### Cenário

Um serviço de pedidos tem dois problemas de performance que aparecem claramente sob carga de 50 req/s: (1) N+1 queries no endpoint de listagem, e (2) I/O externo dentro de `@Transactional`. Ambos causam pool saturation.

### Setup

```bash
# PostgreSQL via Docker:
docker run -d --name perf-db \
  -e POSTGRES_DB=perf_lab -e POSTGRES_USER=perf -e POSTGRES_PASSWORD=perf \
  -p 5432:5432 postgres:16

docker exec -i perf-db psql -U perf -d perf_lab << 'SQL'
CREATE TABLE customers (id BIGSERIAL PRIMARY KEY, name VARCHAR(100), email VARCHAR(100));
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    status VARCHAR(20),
    total_amount DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT NOW()
);
-- 10k customers, 100k orders
INSERT INTO customers (name, email)
SELECT 'Customer ' || g, 'user' || g || '@example.com'
FROM generate_series(1, 10000) g;

INSERT INTO orders (customer_id, status, total_amount)
SELECT (random() * 9999 + 1)::bigint,
       CASE (random()*2)::int WHEN 0 THEN 'PENDING' WHEN 1 THEN 'PAID' ELSE 'SHIPPED' END,
       round((random() * 1000)::numeric, 2)
FROM generate_series(1, 100000);
SQL
```

### ❌ Código com problema 1: N+1 queries

```java
// Entidades JPA:
@Entity
public class Order {
    @Id @GeneratedValue Long id;
    String status;
    BigDecimal totalAmount;

    @ManyToOne(fetch = FetchType.LAZY)  // ← lazy loading: causa N+1
    @JoinColumn(name = "customer_id")
    Customer customer;
}

@Entity
public class Customer {
    @Id @GeneratedValue Long id;
    String name;
    String email;
}

// Repository:
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByStatus(String status);  // sem JOIN FETCH → N+1
}

// Serviço com N+1:
@Service
public class OrderService {
    public List<OrderDto> getPendingOrders() {
        List<Order> orders = orderRepository.findByStatus("PENDING");
        // Para 100 orders: 1 query para orders + 100 queries para customer (lazy!)
        return orders.stream()
            .map(o -> new OrderDto(o.getId(), o.getCustomer().getName(), o.getTotalAmount()))
            .toList();
    }
}

// DTO:
public record OrderDto(Long id, String customerName, BigDecimal amount) {}
```

**Resultado com N+1 sob carga:**
```
Endpoint /api/orders/pending com 100 orders PENDING:
  Queries por request: 101 (1 lista + 100 lazy loads)
  Latência p50: ~180ms  (101 queries × ~1.5ms cada)
  Latência p99: ~800ms  (pool saturation começa)
  Pool pending: 3-5 threads esperando sob 20 req/s
```

### ✅ Código corrigido (3 abordagens)

```java
// Abordagem 1: JOIN FETCH (melhor para Entities completas)
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.status = :status")
    List<Order> findByStatusWithCustomer(@Param("status") String status);
    // 1 query com JOIN ao invés de N+1 ✓
}

// Abordagem 2: @EntityGraph (mais limpo que JPQL)
public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = {"customer"})
    List<Order> findByStatus(String status);
    // JPA gera JOIN automático ✓
}

// Abordagem 3: DTO projection via JPQL (mais eficiente — sem materializar entidades)
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("""
        SELECT new com.example.OrderDto(o.id, c.name, o.totalAmount)
        FROM Order o JOIN o.customer c
        WHERE o.status = :status
        """)
    List<OrderDto> findPendingOrderDtos(@Param("status") String status);
    // Zero overhead de mapeamento de entidade, 1 query ✓
}

// Serviço corrigido:
@Service
public class OrderService {
    public List<OrderDto> getPendingOrders() {
        // Abordagem 3: 1 query, sem entidades completas, sem lazy loading
        return orderRepository.findPendingOrderDtos("PENDING");
    }
}
```

**Resultado após correção:**
```
Endpoint /api/orders/pending com 100 orders PENDING:
  Queries por request: 1 (JOIN no banco)
  Latência p50: ~8ms   (83% mais rápido)
  Latência p99: ~25ms  (97% mais rápido)
  Pool pending: 0 threads em espera
```

---

### ❌ Código com problema 2: I/O externo dentro de @Transactional

```java
@Service
public class ShipmentService {

    private final OrderRepository orderRepository;
    private final ExternalShipmentClient shipmentClient;  // HTTP call

    // PROBLEMA: @Transactional abre conexão no início e fecha ao final
    // A chamada HTTP de 500ms segura a conexão por todo esse tempo
    @Transactional
    public void processShipment(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();

        // ← conexão aberta desde aqui ↑
        // Chamada HTTP externa: 200–1000ms (latência variável)
        ShipmentResponse response = shipmentClient.createShipment(order);
        // ← conexão ainda presa durante toda a chamada HTTP!

        order.setStatus("SHIPPED");
        order.setTrackingCode(response.trackingCode());
        orderRepository.save(order);
        // ← conexão liberada apenas aqui ↓
    }
}

// Com pool de 10 e 50 req/s:
// Cada conexão fica presa por: ~5ms (DB read) + 500ms (HTTP) + ~5ms (DB write) = 510ms
// Conexões necessárias (Little's Law): 50 × 0.510 = 25.5
// Pool tem 10 → 15.5 requests sempre em fila → pool saturação constante
```

### ✅ Código corrigido: I/O fora de @Transactional

```java
@Service
public class ShipmentService {

    private final OrderRepository orderRepository;
    private final ExternalShipmentClient shipmentClient;

    // SEM @Transactional no método externo: sem conexão aberta aqui
    public void processShipment(Long orderId) {

        // Transação 1: apenas leitura — curta, usa conexão por ~5ms
        Order order = loadOrder(orderId);

        // Sem conexão aberta: chamada HTTP pode demorar 500ms sem impacto no pool
        ShipmentResponse response = shipmentClient.createShipment(order);

        // Transação 2: apenas escrita — curta, usa conexão por ~5ms
        updateOrderStatus(orderId, response.trackingCode());
    }

    @Transactional(readOnly = true)
    protected Order loadOrder(Long orderId) {
        return orderRepository.findById(orderId).orElseThrow();
        // Conexão presa por ~5ms apenas ✓
    }

    @Transactional
    protected void updateOrderStatus(Long orderId, String trackingCode) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.setStatus("SHIPPED");
        order.setTrackingCode(trackingCode);
        // Conexão presa por ~10ms apenas ✓
    }
}

// Com pool de 10 e 50 req/s:
// Conexão presa por: ~5ms (read) + ~10ms (write) = 15ms (de uso real)
// HTTP call (500ms) NÃO segura conexão
// Conexões necessárias: 50 × 0.015 = 0.75 → pool de 3–5 é suficiente
// Pool de 10: completamente adequado, pending = 0 ✓
```

### Análise comparativa

| Aspecto | Sem correção | Após correção |
|---------|-------------|---------------|
| Queries por request (N+1) | 101 | 1 |
| Latência p50 (N+1) | ~180ms | ~8ms |
| Latência p99 (N+1) | ~800ms | ~25ms |
| Conexão presa por request (I/O externo) | ~510ms | ~15ms |
| Throughput máximo com pool=10 (I/O externo) | ~20 req/s | ~667 req/s |
| Pool pending threads a 50 req/s | 15–20 em fila | 0 |

---

## 8. Casos Reais

### Caso 1: Pool de 10 conexões, 200 threads, degradação toda segunda-feira

**Problema:** Serviço de pagamentos com Tomcat 200 threads e HikariCP 10 conexões funcionava bem durante a semana. Toda segunda-feira, às 8h quando a equipe chegava e o uso aumentava, o p99 saltava de 120ms para 12s por 40–60 minutos.

**Sintomas:**
- p99 > 10s apenas às segundas entre 8h–9h
- `hikaricp.connections.pending` chegava a 180 threads esperando
- `hikaricp.connections.timeout` acumulava centenas durante o pico
- CPU da aplicação: normal (threads bloqueadas, não computando)
- CPU do banco: 95% durante o período

**Diagnóstico:**
```sql
-- Executado durante o pico de segunda-feira:
SELECT query, calls, round(mean_exec_time::numeric, 2) avg_ms, max_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC LIMIT 5;

-- Resultado:
-- "SELECT * FROM audit_log WHERE ..."  calls=12 avg=620ms max=4100ms
-- Query incomum: varre audit_log sem índice

-- EXPLAIN ANALYZE:
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM audit_log WHERE payment_id = 12345;
-- "Seq Scan on audit_log (cost=... rows=1000000 ...)"
-- Buffers: read=85000   ← 85k blocos lidos do disco = full table scan!
```

**Root cause:** Job batch de auditoria rodava todo domingo à meia-noite. Inseria ~500K linhas novas na tabela `audit_log`. Sem índice em `payment_id`, queries de segunda-feira de manhã faziam full scan de uma tabela com 5M linhas. Latência de 5ms para 620ms.

Com R_db passando de 5ms para 620ms e λ = 150 req/s:
Conexões necessárias = 150 × 0.620 = **93 conexões**. Pool de 10 = saturação imediata.

**Solução:**
```sql
-- Índice na coluna de busca:
CREATE INDEX CONCURRENTLY idx_audit_log_payment_id ON audit_log(payment_id);
-- ANALYZE para atualizar estatísticas:
ANALYZE audit_log;
```

```properties
# Aumentar pool temporariamente como mitigação imediata:
spring.datasource.hikari.maximum-pool-size=25
# (Cobre picos enquanto índice era criado)
```

**Impacto:** Após índice: latência da query voltou a 3ms. Pool de 10 ficou adequado novamente. Segundas-feiras: p99 = 130ms, zero timeouts. `hikaricp.connections.pending` = 0.

---

### Caso 2: "idle in transaction" esgotando pool em microserviço de notificação

**Problema:** Microserviço de notificações começou a falhar sob carga de 30 req/s após adição de feature de notificação por push via API externa.

**Sintomas:**
- `ConnectionTimeoutException` com mensagem "Unable to acquire JDBC Connection" após 3s de espera
- `pg_stat_activity`: 10 conexões com `state = 'idle in transaction'` por 200–800ms
- Logs: "Apparent connection leak detected" do HikariCP
- Feature nova: envio de push notification via Firebase FCM API

**Diagnóstico:**
```sql
SELECT pid, state, now() - state_change AS duration_in_state, 
       left(query, 80) AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY duration_in_state DESC;

-- Resultado: 10 conexões idle in transaction por 200-700ms
-- last_query: "SELECT * FROM notifications WHERE..."

-- Código suspeito:
@Transactional
public void sendNotification(Long userId) {
    Notification n = notificationRepo.findByUserId(userId);  // abre conexão
    User user = userRepo.findById(n.getUserId());            // usa conexão
    
    fcmClient.send(user.getDeviceToken(), n.getMessage());   // HTTP a Firebase: 200ms
    // ← CONEXÃO PRESA AQUI DURANTE O HTTP CALL!
    
    n.setStatus("SENT");
    notificationRepo.save(n);                                // usa conexão
}
// Total: conexão presa por ~210ms por request
// 10 conexões × (1/0.210) = apenas 47 req/s de capacidade máxima
// Com 30 req/s: pool a 63% — qualquer pico satura
```

**Root cause:** `@Transactional` envolvia uma chamada HTTP a Firebase. A conexão ficava em `idle in transaction` durante os 200ms da chamada HTTP. Com pool de 10 e 30 req/s, as conexões ficavam presas por ~210ms cada, limitando throughput efetivo a 10/0.21 = 47 req/s — muito próximo da carga de 30 req/s. Qualquer lentidão do FCM (às vezes 800ms) esgotava o pool imediatamente.

**Solução:**
```java
@Service
public class NotificationService {

    public void sendNotification(Long userId) {
        // Transação 1: apenas leitura — ~5ms de conexão
        NotificationData data = loadNotificationData(userId);

        // Sem @Transactional: HTTP a Firebase não prende conexão
        fcmClient.send(data.deviceToken(), data.message());

        // Transação 2: apenas escrita — ~5ms de conexão
        markAsSent(data.notificationId());
    }

    @Transactional(readOnly = true)
    protected NotificationData loadNotificationData(Long userId) { ... }

    @Transactional
    protected void markAsSent(Long notificationId) { ... }
}
```

**Impacto:** `idle in transaction` desapareceu do `pg_stat_activity`. Conexão presa por ~10ms por request ao invés de ~210ms. Pool de 10 suportava 1000 req/s de throughput de pool (muito além da carga real de 30 req/s). Zero `ConnectionTimeoutException` após o fix.

---

## 9. Anti-patterns

### Anti-pattern 1: pool_size = número de threads do servidor

```java
// RUIM: igualar pool a thread count parece "seguro"
server.tomcat.threads.max=200
spring.datasource.hikari.maximum-pool-size=200

// Por quê é ruim:
// - 200 conexões abertas no DB, quase todas idle na maioria do tempo
// - 200 × 7MB = 1.4GB de memória no servidor DB só para conexões
// - Não necessariamente aumenta throughput — DB tem limite de concorrência real
// - Viola a pesquisa de HikariCP sobre pool size ótimo

// Correto: dimensionar via Little's Law + HikariCP research
// Para 200 threads e queries de 20ms com 100 req/s:
// L = 100 × 0.020 = 2 conexões (com fator 2×: pool de 4-5)
```

### Anti-pattern 2: connection-timeout = 0 ou muito alto

```properties
# RUIM: timeout infinito (0 = sem timeout)
spring.datasource.hikari.connection-timeout=0

# O que acontece quando pool satura:
# Thread fica bloqueada esperando para sempre
# Não tem mecanismo para detectar que o serviço está sobrecarregado
# Usuário fica esperando indefinidamente sem resposta

# RUIM: timeout muito alto (30 segundos)
spring.datasource.hikari.connection-timeout=30000
# Com 200 threads esperando 30s cada: ocupação de thread por 30s
# Servidor parece "travado" — health check pode falhar por timeout

# CORRETO: timeout compatível com SLO do usuário
spring.datasource.hikari.connection-timeout=3000  # 3s
# Se pool demorar mais de 3s para fornecer conexão: falha rápida
# Melhor que timeout do usuário: permite circuit breaker e retry
```

### Anti-pattern 3: SELECT * em queries frequentes

```java
// RUIM: SELECT * retorna todos os campos, mesmo os não usados
@Query("SELECT o FROM Order o WHERE o.status = :status")
List<Order> findByStatus(String status);
// Retorna 30 campos incluindo campos grandes (notes TEXT, metadata JSONB)
// Para 1000 linhas: transfere megabytes desnecessários

// CORRETO: DTO projection com apenas campos necessários
@Query("SELECT new com.example.OrderSummary(o.id, o.status, o.totalAmount) FROM Order o WHERE o.status = :status")
List<OrderSummary> findSummariesByStatus(String status);
// 3 campos ao invés de 30 → 90% menos de dados transferidos
// Para 1000 linhas: kilobytes ao invés de megabytes
```

### Anti-pattern 4: Não configurar max-lifetime (conexões obsoletas)

```properties
# RUIM: sem max-lifetime (default = 30min mas versões antigas = ilimitado)
spring.datasource.hikari.max-lifetime=0  # ilimitado

# O que acontece:
# Firewalls/load balancers/proxies fecham conexões TCP longas (tipicamente após 5-30min)
# Conexão aparece como "available" no pool mas está morta no TCP level
# Próximo request recebe uma conexão morta → erro ao executar query
# HikariCP percebe, descarta, tenta outra → latência extra

# CORRETO: max-lifetime menor que o timeout do firewall/proxy
spring.datasource.hikari.max-lifetime=1800000  # 30 minutos
# Garante que HikariCP descarta e recria conexões antes do timeout de rede
# Usar com keepalive-time para detectar conexões mortas antes de entregar
```

### Anti-pattern 5: Ignorar JDBC batching para operações em massa

```java
// RUIM: inserção um por um (N round-trips)
for (Event event : events) {
    eventRepository.save(event);  // 1 INSERT por chamada = 1 round-trip
}
// 10.000 eventos = 10.000 round-trips = ~10 segundos em rede local

// CORRETO: batch insert via Hibernate
@Repository
public class EventBatchRepository {
    @PersistenceContext EntityManager em;

    @Transactional
    public void saveAll(List<Event> events) {
        for (int i = 0; i < events.size(); i++) {
            em.persist(events.get(i));
            if (i % 50 == 0 && i > 0) {  // flush a cada 50 para liberar memória
                em.flush();
                em.clear();
            }
        }
    }
}
// 10.000 eventos em batches de 50 = 200 round-trips = ~0.2 segundos
// 50× mais rápido para inserção em massa
```

---

## 10. Checklist Operacional

**Dimensionamento do pool (antes do deploy):**
- [ ] Calcular L = λ × W via Little's Law com dados de staging
- [ ] Verificar `db.max_connections / N_instâncias_app` como teto absoluto
- [ ] Comparar com fórmula HikariCP: `N_cores_DB × 2 + N_discos`
- [ ] Definir `connection-timeout` ≤ SLO do endpoint (não zero, não infinito)
- [ ] Definir `max-lifetime` < timeout de firewall/proxy da rede (tipicamente 25–28 min)
- [ ] Definir `leak-detection-threshold = 60000` para detectar conexões não devolvidas

**Monitoramento contínuo em produção:**
- [ ] Alertar em `hikaricp.connections.pending > 0` por mais de 5 segundos
- [ ] Alertar em `hikaricp.connections.timeout > 0` (qualquer timeout é crítico)
- [ ] Dashboard com `hikaricp.connections.acquire p99` — threshold de alerta: 10ms
- [ ] Dashboard com `hikaricp.connections.active / maximum-pool-size` — alertar se > 90%
- [ ] `pg_stat_activity` com `idle in transaction` — alertar se > 5 conexões por > 30s

**Desenvolvimento (antes de commitar código com DB access):**
- [ ] `spring.jpa.show-sql=true` durante desenvolvimento para contar queries por endpoint
- [ ] Verificar que sem N+1: 1 request → 1–3 queries (com JOINs), não N+1
- [ ] Verificar que I/O externo (HTTP, gRPC, sleep) NÃO está dentro de `@Transactional`
- [ ] Usar `try-with-resources` para todo acesso JDBC manual
- [ ] Habilitar `hibernate.jdbc.batch_size=50` para operações de inserção/atualização em massa

**Diagnóstico de incidente:**
- [ ] Verificar `hikaricp.connections.pending` — é problema de pool?
- [ ] Verificar `pg_stat_activity` — tem `idle in transaction`? → I/O externo em tx
- [ ] Verificar `pg_stat_statements` — tem query com avg_ms muito maior que baseline?
- [ ] `EXPLAIN ANALYZE` na query suspeita — tem `Seq Scan` em tabela grande?
- [ ] Verificar `hikaricp.connections.usage p99` — cresce com o tempo? → leak

---

## 11. Deep Dive (Nível Expert)

### 11.1 ConcurrentBag e a armadilha do Virtual Threads (JDK 21)

Com virtual threads, o modelo thread-local do ConcurrentBag pode não funcionar como esperado:

```
Com platform threads (Tomcat tradicional):
  1 request = 1 platform thread (fixo do início ao fim)
  threadList.get() na borrow() → sempre encontra a conexão devolvida pela mesma thread
  Hit rate da lista local: > 95%

Com virtual threads (carrier pode mudar):
  1 virtual thread pode ser montada em diferentes carrier threads
  threadList.get() retorna a lista do CARRIER atual, não do virtual thread
  Se o VT foi montado em carrier A, devolveu conexão, depois foi montado em carrier B:
    → lista do carrier B não tem a conexão → vai para sharedList (CAS) ou handoffQueue

HikariCP 5.1+ (JDK 21+): adiciona suporte explícito a virtual threads:
  hikari.allowPoolSuspension = true (necessário para VT-aware HikariCP)
  Versão 5.1+ usa ScopedValue ao invés de ThreadLocal para VT
```

### 11.2 Read replicas — roteamento automático com Spring

```java
// Configurar datasource primário (escrita) e réplica (leitura):
@Configuration
public class DataSourceConfig {

    @Bean
    @Primary
    public DataSource routingDataSource(
            @Qualifier("primaryDs") DataSource primary,
            @Qualifier("replicaDs") DataSource replica) {

        Map<Object, Object> targets = new HashMap<>();
        targets.put("write", primary);
        targets.put("read", replica);

        AbstractRoutingDataSource routing = new AbstractRoutingDataSource() {
            @Override
            protected Object determineCurrentLookupKey() {
                // @Transactional(readOnly=true) → usar réplica
                return TransactionSynchronizationManager.isCurrentTransactionReadOnly()
                    ? "read" : "write";
            }
        };
        routing.setTargetDataSources(targets);
        routing.setDefaultTargetDataSource(primary);
        return routing;
    }
}

// Uso automático: @Transactional(readOnly=true) → réplica
@Transactional(readOnly = true)
public List<OrderDto> getOrders() { ... }  // ← vai para a réplica

@Transactional  // readOnly=false (default) → primary
public void createOrder(Order o) { ... }   // ← vai para o primary
```

### 11.3 Transaction isolation e locking — impacto de performance

```sql
-- PostgreSQL: READ COMMITTED (default) usa MVCC
-- Leitores não bloqueiam escritores, escritores não bloqueiam leitores
-- Overhead mínimo

-- REPEATABLE READ: cria snapshot no início da transação
-- Custo: snapshot overhead + potencial conflict detection
-- Pode gerar "ERROR: could not serialize access due to concurrent update" (Serializable)

-- Para operações de contagem ou relatórios que precisam de snapshot:
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT count(*), sum(amount) FROM orders WHERE status = 'PENDING';
COMMIT;
-- Custo: 5–20% a mais em overhead no banco vs READ COMMITTED

-- Para SELECT FOR UPDATE (lock de linha para update subsequente):
SELECT * FROM orders WHERE id = ? FOR UPDATE;
-- Segura lock compartilhado até COMMIT/ROLLBACK
-- Custo: serializa requests para o mesmo registro
-- Alternativa: optimistic locking com @Version em JPA (sem lock no banco)
```

### 11.4 p6spy e interceptação de SQL em desenvolvimento

```xml
<!-- Dependência para interceptação de SQL com timing: -->
<dependency>
    <groupId>p6spy</groupId>
    <artifactId>p6spy</artifactId>
    <version>3.9.1</version>
    <scope>test</scope>  <!-- apenas em test/dev, nunca em produção -->
</dependency>
```

```properties
# application-dev.properties:
spring.datasource.url=jdbc:p6spy:postgresql://localhost:5432/perf_lab
spring.datasource.driver-class-name=com.p6spy.engine.spy.P6SpyDriver

# spy.properties:
appender=com.p6spy.engine.spy.appender.Slf4JLogger
logMessageFormat=com.p6spy.engine.spy.appender.CustomLineFormat
customLogMessageFormat=%(executionTime)ms | %(sql)

# Saída no log:
# 0ms | SELECT p0.id, p0.name, p0.email FROM customers p0 WHERE p0.id=1
# 235ms | SELECT * FROM orders WHERE status='PENDING'  ← query lenta detectada
```

### 11.5 Paginação eficiente — cursor-based vs. offset-based

```java
// RUIM: offset-based (degrada em offset alto)
@GetMapping("/orders")
public Page<OrderDto> getOrders(@RequestParam int page, @RequestParam int size) {
    return orderRepository.findAll(PageRequest.of(page, size));
}
// SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 1000000
// OFFSET 1M: banco VARRE 1M linhas e descarta → O(N) por página deep

// CORRETO: cursor-based (O(log N) independente do offset)
@GetMapping("/orders")
public List<OrderDto> getOrders(@RequestParam(required=false) Long afterId,
                                  @RequestParam int size) {
    Long cursor = afterId != null ? afterId : Long.MAX_VALUE;
    return orderRepository.findByIdLessThanOrderByIdDesc(cursor, Pageable.ofSize(size));
}
// SELECT * FROM orders WHERE id < :cursor ORDER BY id DESC LIMIT 20
// Usa índice em id (clustered/primary) → O(log N) sempre ✓
```

---

## 12. Exercícios

### Básico

**1.** Um serviço recebe 300 req/s. Cada request faz 2 queries ao banco com latência média de 15ms cada. Usando Little's Law, calcule: (a) o número de queries/s, (b) o número de conexões simultâneas necessárias, (c) o pool size recomendado com buffer de 50%.

**2.** Quais as diferenças entre `connection-timeout`, `idle-timeout`, e `max-lifetime` no HikariCP? Para que serve cada um e qual é o risco de configurar cada um errado?

**3.** O log do Hibernate mostra 51 queries para um request que deveria buscar 50 orders. Qual é o problema? Como identificar qual relacionamento está causando isso?

**4.** Explique por que um banco PostgreSQL com 4 cores e 1 SSD NVMe tem throughput ótimo com apenas ~9 conexões simultâneas, mesmo que você tenha 200 threads na aplicação.

---

### Intermediário

**5.** Implemente um Spring Boot endpoint que demonstra N+1 queries com JPA, e corrija-o usando as 3 abordagens: (a) JOIN FETCH via JPQL, (b) `@EntityGraph`, (c) DTO projection. Compare o número de queries e a latência com JMH ou p6spy.

**6.** Dado o seguinte cenário: pool_size=10, 80 req/s, cada request faz 1 query de 50ms. Calcule usando o modelo M/M/c: (a) a utilização ρ, (b) se o sistema está estável, (c) o que acontece com a latência se a carga sobe para 195 req/s (ρ → 0.975).

**7.** Usando `pg_stat_statements` e `EXPLAIN ANALYZE`, diagnostique uma query lenta em uma tabela com 1M de linhas sem índice na coluna de busca. Mostre o plano antes e depois de adicionar o índice.

**8.** Um serviço processa pedidos em 3 etapas: (1) leitura do DB (5ms), (2) chamada a API de pagamento (300ms), (3) escrita no DB (10ms). O código atual tem `@Transactional` cobrindo as 3 etapas. Calcule: (a) throughput máximo com pool=10, (b) throughput máximo após separar as transações. Mostre o código corrigido.

---

### Avançado

**9.** Implemente um `AbstractRoutingDataSource` que roteia queries `@Transactional(readOnly=true)` para uma réplica PostgreSQL e escrita para o primário. Implemente também um health check que remove a réplica do pool de roteamento automaticamente se `pg_stat_replication.replay_lag > 5 seconds` (lag de replicação alto).

**10.** Projete um sistema de monitoramento de pool que, a cada 30 segundos, calcula: (a) utilização atual do pool (active/max), (b) throughput necessário via Little's Law com as métricas atuais, (c) recomendação automática de aumento/diminuição do pool size, e (d) alerta se o pool size atual é inadequado para a carga observada. Mostre a implementação com Micrometer.

**11.** Uma aplicação usa `REPEATABLE READ` para um relatório de consistência. Identifique 2 cenários onde isso pode causar deadlocks com `SERIALIZABLE` no PostgreSQL. Implemente retry com backoff exponencial para lidar com `PSQLException: ERROR: could not serialize access due to concurrent update`.

---

## 13. Resumo Executivo

- **Little's Law (L = λ × W)** é a ferramenta principal para sizing de pool: conexões necessárias = queries/s × latência_média_de_query. Pool subdimensionado é a causa #1 de degradação de latência em serviços Java com banco de dados.
- **HikariCP ConcurrentBag** usa lista thread-local para aquisição de conexão em O(1) sem lock. A mesma thread que devolveu uma conexão vai encontrá-la instantaneamente na próxima chamada — padrão ideal para thread-per-request.
- **`idle in transaction`** é o sinal mais importante de I/O externo dentro de `@Transactional`. Uma chamada HTTP de 500ms dentro de uma transação segura a conexão do pool por 500ms — limitando throughput efetivo a `pool_size / latência_IO`.
- **N+1 queries** são detectáveis com `spring.jpa.show-sql=true` e corrigíveis com `JOIN FETCH`, `@EntityGraph` ou DTO projection. A diferença de 101 queries para 1 query é tipicamente 10–100× de latência.
- **Pool size ótimo não é "máximo":** pesquisa HikariCP recomenda `N_cores_DB × 2 + N_discos`. Conexões excessivas aumentam contention no servidor DB sem aumentar throughput — e consomem ~7MB de RAM no PostgreSQL por conexão.
- **connection-timeout não pode ser zero:** sem timeout, threads ficam bloqueadas indefinidamente quando o pool satura. Definir ≤ SLO do endpoint para fail-fast e permitir que circuit breakers funcionem.
- **max-lifetime evita conexões mortas:** firewalls/proxies fecham conexões TCP longas. `max-lifetime < timeout_do_firewall` garante que HikariCP recicla conexões antes de recebê-las já mortas.
- **JDBC Batching** elimina N round-trips para operações em massa. 10.000 inserts individuais (10s) vs. batches de 50 (200ms) — 50× mais rápido sem mudança de lógica, apenas de configuração Hibernate (`jdbc.batch_size=50`).
- **pg_stat_statements + EXPLAIN ANALYZE** são o par de diagnóstico para queries lentas: o primeiro identifica QUAIS queries são lentas, o segundo mostra POR QUÊ (falta de índice, plan ruim, estatísticas desatualizadas).
- **Transações curtas = mais throughput:** conexão presa por 5ms (apenas DB work) vs. 500ms (DB + HTTP) representa 100× diferença em throughput de pool. A regra: transação deve conter apenas operações de banco — nunca I/O externo, sleep, ou computação pesada.

---

## 14. Próximo Módulo

**Módulo 1.8.3 — Caching Strategies: Camadas, Invalidação e Armadilhas**

Connection pools e queries eficientes reduzem a latência de acesso ao banco. O próximo passo na pirâmide de performance é evitar o banco inteiramente para dados que mudam raramente — via caching.

A progressão é direta:
- Este módulo (1.8.2) mostrou que latência de DB é o denominador em Little's Law: reduzir W reduz L (conexões necessárias) e aumenta throughput
- Caching (1.8.3) reduz **λ_db** (queries que chegam ao banco): se 80% das leituras são cache hits, o banco recebe apenas 20% da carga original

No módulo 1.8.3, você aprenderá:
- As 3 camadas de cache em sistemas JVM: L1 heap local (Caffeine), L2 distribuído (Redis/Memcached), CDN para recursos estáticos
- Cache aside vs. read-through vs. write-through vs. write-behind — quando usar cada padrão
- Cache invalidation: o problema que é "uma das duas coisas difíceis em CS" — com técnicas concretas
- Armadilhas: thundering herd (cache stampede), cache stampede prevention via probabilistic early expiration, negative caching
- Como medir hit rate, latência de miss, e o custo real do cache miss vs. DB query
- `@Cacheable` do Spring com Caffeine: configuração, `maximumSize`, `expireAfterWrite`, e os casos onde annotations escondem complexidade perigosa
