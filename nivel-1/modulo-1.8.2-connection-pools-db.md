# Módulo 1.8.2 — Connection Pools e Performance de Banco de Dados

> **Pré-requisitos:** módulos 1.1.3 (Latência, Throughput e Little's Law), 1.5.2 (Threads e Virtual Threads), 1.8.1 (Load Testing)
> **Tempo estimado:** 4 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). HikariCP 5.1.0 / 6.x, PostgreSQL 16, Spring Boot 4.0.x, Hibernate 6.6+. Toda default citada declara a versão a que se refere.
> **Extensão:** `longo` — leia em duas sessões: seções 1–7 e depois 8–14.

---

## 1. Contexto e Motivação

### A fronteira Java–banco é onde o profiler de CPU não olha

Um serviço com acesso a banco tem uma característica que engana ferramentas: quando ele está lento, a CPU costuma estar **ociosa**. As threads não estão computando — estão paradas, esperando. Um flame graph de CPU desse serviço parece saudável, porque o tempo não está sendo gasto em código Java.

Três padrões concentram a maior parte dos incidentes nessa fronteira, e todos os três compartilham a mesma assinatura de "CPU baixa, latência alta":

**Pool de conexões esgotado.** Threads esperando por uma conexão disponível, cada uma segurando a sua por mais tempo do que o necessário. A espera acontece em `LockSupport.park()`, não em entrada de monitor — o que importa para escolher o evento de JFR certo (Seção 5.5).

**N+1 queries.** Uma query de lista dispara N queries adicionais para relacionamentos lazy. O custo não é de CPU nem de banco: é de **round-trips**, e cresce linearmente com o tamanho da lista.

**Query sem índice ou com plano ruim.** Um full table scan onde um índice resolveria em `log(N)`. O sintoma é uma latência de banco que muda de ordem de grandeza sem que o código tenha mudado.

Nenhum dos três aparece no código Java em si. Todos aparecem na interface com o banco.

> **Insight:** o pool de conexões é o ponto onde o throughput máximo de um serviço com banco é decidido, e ele é decidido por uma multiplicação. Pela Lei de Little, o número de conexões simultaneamente em uso é `λ_db × W_db`. Se esse produto ultrapassa o tamanho do pool, forma-se fila — e a partir daí a latência não cresce proporcionalmente à carga, cresce como `1/(1−ρ)`. Um pool de 10 conexões servindo 200 threads de container não é uma configuração arriscada: é uma garantia matemática de degradação assim que `λ_db × W_db > 10`.

### Sintomas típicos

- Histograma de latência **bimodal**: p50 baixo (pegou conexão de imediato) e p99 alto (esperou na fila do pool).
- `hikaricp.connections.pending` fora de zero por períodos sustentados.
- CPU da aplicação baixa enquanto a latência sobe — threads paradas, não computando.
- O `gc.log` está limpo, e ainda assim há picos de latência. Não é GC.
- `pg_stat_activity` mostra conexões em `idle in transaction` por centenas de milissegundos.
- Log do Hibernate exibindo dezenas de queries por requisição onde deveria haver uma ou duas.

---

## 2. Fundamentos Conceituais

### 2.1 O ciclo de vida de uma conexão JDBC

JDBC é a API que abstrai o protocolo de cada banco. Sem pool, cada requisição paga o ciclo completo:

| Passo | O que acontece | Custo típico |
|---|---|---|
| `DriverManager.getConnection(...)` | Handshake TCP, TLS, autenticação, negociação de parâmetros | 5–50 ms, dominado por rede e TLS |
| `conn.prepareStatement(sql)` | Parse e planejamento no servidor (ou local, dependendo do driver e do `prepareThreshold`) | sub-ms a dezenas de ms, conforme a complexidade |
| `ps.executeQuery()` | Round-trip de rede + execução no servidor | depende da query |
| `rs.next()` / `rs.getX(...)` | Desserialização do protocolo de rede | proporcional ao volume trafegado |
| `conn.close()` | FIN do TCP, limpeza de sessão no servidor | poucos ms |

O primeiro passo é o caro, e é o único que o pool elimina. Com pool, `getConnection()` devolve uma conexão já estabelecida: nenhum tráfego de rede, custo abaixo de 1 ms.

> **Específico de versão:** `Class.forName("org.postgresql.Driver")` é **desnecessário desde o JDBC 4.0** (Java 6): o driver se auto-registra via `ServiceLoader`, a partir do `META-INF/services/java.sql.Driver` do próprio jar. A linha ainda aparece em muito material introdutório; ela não quebra nada, mas ensina um passo morto.

### 2.2 O que o pool faz — e o que ele não faz

Um pool mantém N conexões TCP abertas permanentemente. `getConnection()` empresta uma; `connection.close()` **não fecha o socket** — devolve a conexão ao pool. A economia é a amortização indefinida do custo de abertura:

```
Sem pool:  abrir (50 ms) → query (10 ms) → fechar (5 ms)  = 65 ms
Com pool:  emprestar (<1 ms) → query (10 ms) → devolver (<1 ms) = ~12 ms
```

O que o pool **não** faz, e é onde as expectativas costumam quebrar: ele não aumenta a capacidade do banco, não torna queries mais rápidas, e não protege contra código que segura a conexão por mais tempo do que precisa. Ele converte um custo por requisição num custo de inicialização — e, ao fazer isso, cria um recurso finito novo, com fila própria, que passa a ser o gargalo (Seção 3.2).

### 2.3 Níveis de isolamento de transação

| Nível | Dirty read | Non-repeatable read | Phantom read | Custo relativo |
|---|---|---|---|---|
| READ UNCOMMITTED | Sim | Sim | Sim | Mínimo (no PostgreSQL, tratado como READ COMMITTED) |
| READ COMMITTED | Não | Sim | Sim | Baixo — **default no PostgreSQL e no MySQL/InnoDB… não** |
| REPEATABLE READ | Não | Não | Depende do banco | Médio |
| SERIALIZABLE | Não | Não | Não | Alto |

> **Armadilha:** os defaults **não coincidem** entre os dois bancos mais comuns, e essa é uma fonte silenciosa de comportamento divergente entre ambientes. O default do **PostgreSQL é READ COMMITTED**; o do **MySQL/InnoDB é REPEATABLE READ**. Além disso, o InnoDB em REPEATABLE READ evita phantom reads com next-key locking, enquanto o PostgreSQL em REPEATABLE READ (que é snapshot isolation) permite certas anomalias que o SERIALIZABLE dele, via SSI, detecta e aborta. Escrever "o default é READ COMMITTED" sem qualificar o banco é errado em metade dos casos. Confirme com `SHOW transaction_isolation;` (PG) ou `SELECT @@transaction_isolation;` (MySQL).

A regra prática: use o nível mais baixo que a sua consistência exige. Subir para SERIALIZABLE aumenta o custo de detecção de conflito e introduz uma classe nova de falha — transações abortadas que a aplicação precisa saber repetir.

### 2.4 Prepared statements

```
Statement simples:
  Toda execução: enviar texto SQL → parse → planejar → executar
  O parse e o plano são pagos SEMPRE

PreparedStatement:
  Primeira execução: enviar SQL com placeholders → parse + plano → statement ID
  Execuções seguintes: enviar statement ID + parâmetros → executar
  O parse e o plano são amortizados
```

Além do custo, prepared statements são a defesa estrutural contra SQL injection — parâmetros nunca são concatenados no texto da query. Os dois benefícios andam juntos e nenhum dos dois é opcional.

O detalhe que muda o resultado é **onde** o statement é preparado. O `PreparedStatement` do JDBC é uma abstração da API; se o driver realmente usa preparação no servidor depende da configuração dele (Seção 4.3).

### 2.5 O problema N+1

```sql
-- 1 query para a lista:
SELECT * FROM orders WHERE status = 'PENDING';   -- devolve 100 linhas

-- e depois, para cada linha, 1 query para o relacionamento:
SELECT * FROM customers WHERE id = ?;            -- × 100

-- Total: 101 round-trips, onde 1 JOIN resolveria
```

Em JPA/Hibernate, isso ocorre com `@ManyToOne(fetch = LAZY)` — que é o **default recomendado** — quando a entidade relacionada é acessada dentro de um laço. O defeito não está no `LAZY`: está em declarar `LAZY` e depois escrever código que força o carregamento item a item.

> **Insight:** o custo de um N+1 é dominado pelo round-trip, não pelo trabalho do banco. Cada query individual pode levar 0,2 ms de execução e 1,5 ms de rede. É por isso que N+1 costuma piorar quando a aplicação migra para a nuvem ou para outra zona: a execução não muda, o RTT dobra, e a latência dobra junto. E é por isso que ele não aparece no `pg_stat_statements` como "query lenta" — cada query é rápida; o que é lento é fazer 101 delas.

---

## 3. Base Teórica

### 3.1 Little's Law para dimensionamento de pool

```
L = λ × W

L = conexões simultaneamente em uso
λ = throughput de operações de banco (queries/s)
W = tempo que cada operação segura a conexão (segundos)
```

O ponto crítico está em `W`. Ele **não** é a latência da query: é o tempo total em que a conexão fica emprestada, do `getConnection()` ao `close()`. Numa transação, isso inclui tudo o que acontece entre a primeira statement e o commit — inclusive código que não toca o banco.

```
Carga moderada:
  λ = 200 req/s, 1 query de 20 ms por requisição
  L = 200 × 0,020 = 4 conexões

Carga alta com queries lentas:
  λ = 500 req/s, 2 queries de 50 ms por requisição
  λ_db = 1.000 queries/s
  L = 1.000 × 0,050 = 50 conexões

A mesma carga, com uma chamada HTTP de 300 ms dentro da transação:
  W = 0,050 + 0,300 + 0,050 = 0,400 s por requisição
  L = 500 × 0,400 = 200 conexões        ← o I/O externo multiplicou L por 4
```

A última linha é a Seção 7 inteira em uma conta.

### 3.2 O pool como fila M/M/c

O pool é um sistema de filas com `c` servidores, onde cada "servidor" é uma conexão:

```
λ = taxa de chegada de requisições ao pool (req/s)
μ = taxa de serviço de uma conexão = 1 / W (req/s por conexão)
c = tamanho do pool
ρ = λ / (c × μ) = utilização por conexão

Estável apenas se ρ < 1. Se ρ ≥ 1 a fila cresce sem limite.

Probabilidade de esperar (fórmula de Erlang C, com a = λ/μ = c·ρ):

              a^c / (c! · (1 − ρ))
  C(c, a) = ────────────────────────────────────
            Σ(k=0..c−1) a^k/k!  +  a^c/(c!·(1−ρ))

Tempo médio de espera na fila:

  W_fila = C(c, a) / (c·μ − λ)
```

Exemplo trabalhado, com `c = 10` conexões e `W = 50 ms` por operação (logo `μ = 20 op/s` por conexão, capacidade total `c·μ = 200 op/s`):

| λ (op/s) | ρ | a = λ/μ | C(c,a) | W_fila | Comentário |
|---|---|---|---|---|---|
| 100 | 0,50 | 5 | 0,036 | 0,4 ms | irrelevante |
| 160 | 0,80 | 8 | 0,409 | **10 ms** | já é 20% do tempo de serviço |
| 180 | 0,90 | 9 | 0,663 | **33 ms** | dobra a latência percebida |
| 198 | 0,99 | 9,9 | 0,950 | **475 ms** | qualquer pico esgota o pool |

> **Armadilha:** a intuição de que "80% de utilização é confortável" vem de pensar em CPU, onde a métrica é ocupação. Numa fila, 80% de utilização já produz espera de 10 ms sobre um serviço de 50 ms — e o crescimento é hiperbólico, não linear. Entre ρ = 0,90 e ρ = 0,99, a carga sobe 10% e a espera sobe 14×. Não existe "margem de segurança" linear acima de 0,9.

Duas propriedades do M/M/c que orientam decisões práticas:

**Pools maiores são desproporcionalmente melhores na mesma utilização.** Com `ρ = 0,8`, um pool de 10 tem `C ≈ 0,41`; um pool de 40 (com λ quatro vezes maior) tem `C ≈ 0,09`. É o efeito de agregação estatística: uma fila única com muitos servidores absorve rajadas melhor que várias filas pequenas. Isso é um argumento **contra** fragmentar o pool por tipo de operação sem uma razão forte.

**Reduzir `W` vale mais que aumentar `c`.** Como `μ = 1/W`, cortar o tempo de posse da conexão pela metade dobra a capacidade do pool sem abrir uma única conexão nova no banco. É a razão pela qual as correções da Seção 7 (tirar I/O externo da transação, eliminar N+1) superam qualquer ajuste de `maximumPoolSize`.

### 3.3 A fórmula de sizing do PostgreSQL

```
conexões = (núcleos_do_servidor_DB × 2) + discos_efetivos
```

Onde `discos_efetivos` é o número de spindles independentes — 1 para um SSD/NVMe único, N para um RAID de discos rotacionais.

```
Servidor de banco com 8 núcleos físicos e 1 NVMe:
  conexões = 8 × 2 + 1 = 17, somando TODAS as instâncias da aplicação
```

> **Fonte primária:** a fórmula vem da wiki do PostgreSQL, [*Number Of Database Connections*](https://wiki.postgresql.org/wiki/Number_Of_Database_Connections), e é reproduzida pela wiki do HikariCP em [*About Pool Sizing*](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing).

> **Armadilha:** a fórmula é anterior à generalização de NVMe e de `effective_io_concurrency` alto, e assume que o banco é limitado por núcleo e por spindle. Trate-a como **teto de sanidade**, não como alvo: ela responde "acima de quanto conexões extras deixam de ajudar e passam a atrapalhar", enquanto Little's Law responde "de quantas eu preciso". Use o menor dos dois, e valide empiricamente. E note que o número é **agregado**: 17 conexões com 5 instâncias da aplicação significa `maximumPoolSize` de 3 ou 4 por instância, não 17.

### 3.4 Decompondo a latência total

```
T_request = T_pool_wait + T_acquire + T_db_execute + T_network + T_deserialize

T_pool_wait    espera por uma conexão livre — idealmente zero
T_acquire      pegar a conexão já livre do pool — < 1 ms no HikariCP
T_db_execute   parse + plano + execução no servidor
T_network      RTT (0,1 ms local; 1–5 ms mesma AZ; 10 ms+ cross-region), × nº de round-trips
T_deserialize  converter o protocolo do banco em objetos Java
```

O diagnóstico é por exclusão, e cada termo tem seu instrumento:

| Termo dominante | Instrumento que aponta | Causa provável |
|---|---|---|
| `T_pool_wait` | `hikaricp.connections.acquire` p99 alto, `pending > 0` | Pool subdimensionado ou `W` inflado |
| `T_db_execute` | `pg_stat_statements` com `mean_exec_time` alto | Falta de índice, plano ruim, estatísticas velhas |
| `T_network` × N | log do Hibernate com muitas queries por requisição | N+1 |
| `T_deserialize` | perfil de CPU com tempo no driver/ORM | `SELECT *` trazendo colunas grandes |

---

## 4. Funcionamento na JVM

### 4.1 HikariCP — o `ConcurrentBag`

O núcleo do HikariCP é o `ConcurrentBag<PoolEntry>`, uma estrutura desenhada para que o caso comum — thread que devolveu uma conexão e vai pedir outra — não pague nenhuma sincronização.

```java
// Estrutura simplificada. O source real está em
// com/zaxxer/hikari/util/ConcurrentBag.java; esta versão omite o tratamento
// de listeners, a lógica de "weak thread locals" e o caminho de fechamento.
class ConcurrentBag<T extends IConcurrentBagEntry> {

    private final CopyOnWriteArrayList<T> sharedList;      // todos os itens
    private final ThreadLocal<List<Object>> threadList;    // cache por thread
    private final SynchronousQueue<T> handoffQueue;        // entrega direta a quem espera
    private final AtomicInteger waiters;

    T borrow(long timeout, TimeUnit unit) throws InterruptedException {
        // 1. Cache local da thread: sem CAS no caso feliz, só um CAS de estado.
        List<Object> list = threadList.get();
        for (int i = list.size() - 1; i >= 0; i--) {
            T entry = extract(list.remove(i));
            if (entry != null && entry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
                return entry;                              // caso comum: nanossegundos
            }
        }

        // 2. Lista compartilhada, com CAS por item.
        int waiting = waiters.incrementAndGet();
        try {
            for (T entry : sharedList) {
                if (entry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
                    if (waiting > 1) listener.addBagItem(waiting - 1); // pede mais conexões
                    return entry;                          // microssegundos
                }
            }

            // 3. Nada livre: espera. AQUI é onde a latência do pool aparece.
            timeout = unit.toNanos(timeout);
            do {
                long start = System.nanoTime();
                T entry = handoffQueue.poll(timeout, NANOSECONDS);
                if (entry == null || entry.compareAndSet(STATE_NOT_IN_USE, STATE_IN_USE)) {
                    return entry;                          // null = timeout
                }
                timeout -= (System.nanoTime() - start);
            } while (timeout > 10_000);
            return null;
        } finally {
            waiters.decrementAndGet();
        }
    }

    void requite(T entry) {
        entry.setState(STATE_NOT_IN_USE);
        // Entrega direta a quem está esperando, sem passar pela lista:
        for (int i = 0; waiters.get() > 0; i++) {
            if (entry.getState() != STATE_NOT_IN_USE || handoffQueue.offer(entry)) return;
            if ((i & 0xff) == 0xff) parkNanos(MICROSECONDS.toNanos(10)); else Thread.yield();
        }
        threadList.get().add(entry);   // ninguém esperando: volta para o cache local
    }
}
```

Dois pontos que importam para diagnóstico:

**O caso feliz não aparece em nenhum profiler.** Um hit no cache local custa um `CAS` e nada mais. Se `hikaricp.connections.acquire` está na casa dos microssegundos, o pool não é o problema, e insistir nele é perder tempo.

**O caso infeliz é `handoffQueue.poll(timeout)`, que é `LockSupport.parkNanos`.** Isso determina qual evento de JFR enxerga a espera — e é onde a maioria das investigações erra. Detalhado na Seção 5.5.

> **Fonte primária:** [`ConcurrentBag.java`](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/util/ConcurrentBag.java). São menos de 400 linhas e vale a leitura completa.

### 4.2 `@Transactional` — quando a conexão é realmente pega

```java
@Service
public class OrderService {
    @Transactional
    public void processOrder(long id) { /* ... */ }
}
```

O Spring cria um proxy em torno do bean (CGLIB por default no Spring Boot). O que o proxy faz é aproximadamente:

```java
public void processOrder(long id) {
    TransactionStatus tx = txManager.getTransaction(definition);
    try {
        super.processOrder(id);
        txManager.commit(tx);          // só aqui a conexão volta ao pool
    } catch (RuntimeException | Error e) {
        txManager.rollback(tx);        // rollback só para unchecked, por default
        throw e;
    }
}
```

> **Armadilha:** o momento em que a conexão é **obtida** não é a entrada no método. Com transações resource-local e Hibernate 6, o modo default é `DELAYED_ACQUISITION_AND_HOLD` (propriedade `hibernate.connection.handling_mode`): a conexão é adquirida na **primeira statement** e mantida até o fim da transação. A diferença é operacionalmente decisiva — uma chamada HTTP feita *antes* da primeira query **não** segura conexão; feita *depois*, segura. Reordenar as operações dentro do método pode reduzir `W` sem mudar a anotação. E não é uma solução robusta: basta alguém inserir uma leitura no começo do método para o comportamento inverter silenciosamente.

Dois comportamentos do proxy que geram bugs recorrentes:

**Rollback só para exceções unchecked.** Por default, `RuntimeException` e `Error` disparam rollback; exceções checadas não. Para incluí-las, `@Transactional(rollbackFor = Exception.class)`.

**Self-invocation não passa pelo proxy.** Chamar `this.metodoTransacional()` de dentro da mesma classe invoca o método diretamente, sem transação nenhuma. Este é o defeito central da Seção 7 e vale a pena guardá-lo agora: **`@Transactional` só existe quando a chamada atravessa a fronteira do bean.**

### 4.3 Cache de prepared statements no driver do PostgreSQL

```
Defaults do pgjdbc (42.x):
  prepareThreshold = 5                  → após 5 execuções do mesmo SQL na mesma
                                          conexão, o driver passa a usar preparação
                                          no servidor (extended query protocol)
  preparedStatementCacheQueries = 256   → statements cacheados por conexão
  preparedStatementCacheSizeMiB = 5     → teto de memória do cache por conexão

Fluxo:
  Execuções 1–4: protocolo simples; parse e plano a cada vez
  Execução 5:    Parse + Bind + Execute; o servidor devolve um statement handle
  Execuções 6+:  Bind + Execute apenas
```

Duas consequências que costumam surpreender:

**O cache é por conexão.** Com um pool de 20, o mesmo SQL precisa ser executado 5 vezes **em cada conexão** antes de ser preparado no servidor. Logo após um restart ou uma reciclagem por `maxLifetime`, todas as conexões voltam ao protocolo simples.

**Statements de sessão não são `max_prepared_transactions`.** Esse parâmetro do PostgreSQL controla **two-phase commit** (`PREPARE TRANSACTION`), coisa completamente diferente. Ajustá-lo não tem efeito algum sobre prepared statements de sessão.

> **Armadilha:** queries com número variável de parâmetros — `WHERE id IN (?, ?, ?)` com N variando — geram um SQL textualmente diferente a cada N. Cada variação ocupa uma entrada do cache e nunca chega ao `prepareThreshold`. O cache satura e a taxa de acerto desaba. A correção no PostgreSQL é `WHERE id = ANY(?)` com um array, que é um único SQL para qualquer N.

### 4.4 JDBC Batching

```java
// Sem batch: um round-trip por linha.
for (Order order : orders) {
    ps.setString(1, "PROCESSED");
    ps.setLong(2, order.getId());
    ps.executeUpdate();                     // ← round-trip
}
// 1.000 linhas × 1 ms de RTT = 1 s só de rede

// Com batch: um round-trip por lote.
try (PreparedStatement ps = conn.prepareStatement(
        "UPDATE orders SET status = ? WHERE id = ?")) {
    for (Order order : orders) {
        ps.setString(1, "PROCESSED");
        ps.setLong(2, order.getId());
        ps.addBatch();                      // acumula localmente
    }
    int[] result = ps.executeBatch();       // ← um round-trip
}
```

Com Hibernate, `addBatch` não é chamado pelo seu código — quem decide agrupar é o dialeto, e **só** se o batching estiver habilitado:

```properties
# Sem esta linha, o Hibernate emite um INSERT/UPDATE por entidade,
# por mais que você chame flush() e clear().
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

> **Armadilha:** `em.flush()` e `em.clear()` num laço controlam a **memória do persistence context**, não o batching. É perfeitamente possível escrever o laço "com flush a cada 50" e continuar emitindo 10.000 round-trips, porque `batch_size` nunca foi configurado. Os dois mecanismos são independentes e ambos são necessários: `batch_size` agrupa os round-trips, `flush/clear` impede que o persistence context cresça sem limite. Verifique com `rewriteBatchedStatements=true` no MySQL — sem ele, o driver do MySQL desfaz o batch no fio.

### 4.5 Detecção de vazamento de conexão

```properties
# Default: 0 (desabilitado). Mínimo aceito: 2000 ms.
spring.datasource.hikari.leak-detection-threshold=60000
```

Quando ativa, o HikariCP agenda uma tarefa por empréstimo; se a conexão não voltar dentro do limiar, emite um `WARN` com o stack trace **capturado no momento do `borrow()`** — que é a informação útil, porque aponta o código que pegou a conexão, não o que a segurava quando o alarme disparou.

O custo é a captura do stack trace a cada empréstimo. Em pools de alta rotatividade isso é mensurável, mas raramente proibitivo; o limiar de 60 s é conservador o bastante para não gerar ruído em operações normais. Deixe ligado em staging sempre, e em produção quando houver suspeita.

---

## 5. Ferramentas e Instrumentação

### 5.1 Métricas do HikariCP via Micrometer

Com `spring-boot-starter-actuator` e um `MeterRegistry` no classpath, as métricas do HikariCP são registradas automaticamente — não há propriedade para "ligar":

```yaml
management:
  endpoints:
    web:
      exposure:
        include: metrics, health, prometheus
```

| Métrica | Tipo | Leitura e limiar de alerta |
|---|---|---|
| `hikaricp.connections` | gauge | Total no pool |
| `hikaricp.connections.active` | gauge | Em uso. Alerta se `active/max > 0,9` sustentado |
| `hikaricp.connections.idle` | gauge | Disponíveis. Sempre 0 é sinal de saturação |
| `hikaricp.connections.pending` | gauge | **Threads esperando. Qualquer valor > 0 por mais de alguns segundos é incidente** |
| `hikaricp.connections.timeout` | counter | Empréstimos que estouraram o `connection-timeout`. Qualquer incremento é crítico |
| `hikaricp.connections.acquire` | timer | Tempo até conseguir a conexão. p99 > 10 ms merece investigação; > 100 ms é crítico |
| `hikaricp.connections.usage` | timer | Tempo com a conexão emprestada — é o `W` da Lei de Little. **Meça daqui, não estime** |
| `hikaricp.connections.creation` | timer | Tempo de abrir conexão nova. Alto = rede ou banco sobrecarregado |

> **Insight:** `hikaricp.connections.usage` é a métrica mais subutilizada do conjunto. Ela é exatamente o `W` que a Seção 3.1 pede, medido em produção em vez de estimado. Com ela e a taxa de requisições, o `L` necessário sai direto — e a comparação com `maximumPoolSize` responde "o pool está certo?" sem nenhuma suposição.

### 5.2 `pg_stat_statements` — quais queries custam

```sql
-- Habilitar (exige restart):
--   postgresql.conf: shared_preload_libraries = 'pg_stat_statements'
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

```sql
-- Top 20 por tempo TOTAL acumulado — o que mais consome o banco,
-- que não é necessariamente o que tem maior tempo médio.
SELECT
    left(query, 100)                                AS query_preview,
    calls,
    round(mean_exec_time::numeric, 2)               AS mean_ms,
    round(stddev_exec_time::numeric, 2)             AS stddev_ms,
    round(max_exec_time::numeric, 2)                AS max_ms,
    round(total_exec_time::numeric, 2)              AS total_ms
FROM pg_stat_statements
WHERE calls > 100
ORDER BY total_exec_time DESC
LIMIT 20;
```

```sql
-- Queries com plano instável: desvio-padrão maior que a média indica
-- que o planejador está alternando entre estratégias (seq scan × index scan).
SELECT
    left(query, 100)                                AS query_preview,
    calls,
    round(mean_exec_time::numeric, 2)               AS mean_ms,
    round(stddev_exec_time::numeric, 2)             AS stddev_ms,
    round((stddev_exec_time / NULLIF(mean_exec_time, 0) * 100)::numeric, 1) AS cv_percent
FROM pg_stat_statements
WHERE calls > 100
  AND stddev_exec_time > mean_exec_time
ORDER BY cv_percent DESC
LIMIT 20;
```

> **Armadilha:** as colunas de tempo são `total_exec_time`, `mean_exec_time`, `min_exec_time`, `max_exec_time` e `stddev_exec_time` (PostgreSQL 13+; antes de 13 os nomes eram `total_time`, `mean_time` etc., sem `_exec`). **Não existe `avg_exec_time`** — escrever esse nome faz a query abortar com `ERROR: column "avg_exec_time" does not exist`. Confira a lista real com `\d pg_stat_statements` antes de copiar qualquer query de blog.

Uma coluna que quase ninguém usa e vale muito para N+1: `calls`. Uma query com `mean_exec_time` de 0,3 ms e `calls` na casa dos milhões por hora não é uma query lenta — é um N+1 disfarçado. Ordenar por `calls DESC` é a maneira mais rápida de encontrá-los do lado do banco.

### 5.3 `pg_stat_activity` — o que as conexões estão fazendo

```sql
-- Distribuição de estados. 'idle in transaction' é o estado que denuncia
-- trabalho não-banco acontecendo dentro de uma transação aberta.
SELECT state,
       count(*)                        AS conexoes,
       max(now() - state_change)       AS mais_antiga_no_estado
FROM pg_stat_activity
WHERE datname = current_database()
GROUP BY state
ORDER BY conexoes DESC;
```

```sql
-- Detalhe das conexões presas em transação aberta sem executar nada:
SELECT pid, usename, application_name,
       now() - state_change            AS tempo_no_estado,
       now() - xact_start              AS idade_da_transacao,
       left(query, 100)                AS ultima_query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND state_change < now() - interval '5 seconds'
ORDER BY tempo_no_estado DESC;
```

> **Insight:** `idle in transaction` significa literalmente "há uma transação aberta e o servidor não está executando nada para ela". Do ponto de vista do banco é o pior estado possível: a conexão está ocupada, o snapshot está retido (bloqueando o `VACUUM` de limpar tuplas mortas mais novas que ele), e nenhum trabalho está sendo feito. Uma aplicação com `idle in transaction` sustentado está simultaneamente esgotando o próprio pool e degradando o banco para todo mundo. Configure `idle_in_transaction_session_timeout` no servidor como rede de segurança.

### 5.4 `EXPLAIN ANALYZE`

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT o.id, o.status, c.name
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'PENDING'
LIMIT 100;
```

O que procurar na saída:

| Sinal | Significado |
|---|---|
| `Seq Scan` em tabela grande com filtro seletivo | Falta índice na coluna do filtro |
| `Nested Loop` com `Seq Scan` no lado interno | Falta índice na FK do join |
| `rows=N` (estimado) muito diferente de `actual rows=M` | Estatísticas desatualizadas → rode `ANALYZE` |
| `Rows Removed by Filter` alto | O índice usado não é seletivo o bastante para esse predicado |
| `Buffers: shared hit=X read=Y` com `Y` alto | Leitura de fora do buffer pool — I/O de disco ou page cache do SO |

> **Armadilha:** os rótulos reais de `BUFFERS` são `shared hit`, `read`, `dirtied` e `written` (mais as variantes `local` e `temp`). **Não existe rótulo `miss`.** Procurar por "miss" na saída devolve nada, e o silêncio se confunde com "não houve I/O". `hit` é o que veio do buffer pool; `read` é o que veio de fora dele.

Outro detalhe que muda a leitura: `EXPLAIN ANALYZE` **executa a query**. Em `UPDATE`, `DELETE` ou `INSERT`, isso significa modificar dados — envolva em `BEGIN; ... ROLLBACK;` se for o caso.

### 5.5 Enxergando a espera de pool no JFR

A espera por uma conexão acontece em `handoffQueue.poll(timeout, NANOSECONDS)`, que internamente é `LockSupport.parkNanos`. Isso determina qual evento a registra:

| Situação | Estado da thread | Evento de JFR |
|---|---|---|
| Entrada em `synchronized` disputada | `BLOCKED` | `jdk.JavaMonitorEnter` |
| `Object.wait()` | `WAITING` | `jdk.JavaMonitorWait` |
| `j.u.c.` em geral — incluindo **espera de pool** | `TIMED_WAITING` | **`jdk.ThreadPark`** |

> **Armadilha:** procurar contenção de pool em `jdk.JavaMonitorEnter` não devolve nada, e a ausência de resultado se lê como "não há contenção". Além disso, os três eventos têm `threshold` de **20 ms** em `default.jfc` e **10 ms** em `profile.jfc`: uma espera de pool de 8 ms — que já é o dobro do tempo de serviço num sistema rápido — é invisível por default. Baixe o limiar antes de investigar:

```bash
jfr configure --input profile.jfc --output pool.jfc \
    jdk.ThreadPark#threshold=1ms \
    jdk.JavaMonitorEnter#threshold=1ms

jcmd <pid> JFR.start name=pool settings=pool.jfc duration=5m filename=pool.jfr
jfr summary pool.jfr | grep -i park
```

### 5.6 Overhead das ferramentas

| Ferramenta | Overhead | Uso recomendado |
|---|---|---|
| Métricas Micrometer do HikariCP | Desprezível (gauges e timers sobre contadores existentes) | Contínuo em produção |
| `pg_stat_statements` | Baixo; a documentação não publica número e ele depende de `pg_stat_statements.max` e da rotatividade de queries | Contínuo, monitorando o tamanho da hash table |
| `pg_stat_activity` | Nulo — é uma view sobre estruturas já mantidas | Contínuo |
| `EXPLAIN ANALYZE` | Executa a query (e adiciona instrumentação de tempo) | Diagnóstico; nunca em caminho quente |
| `leak-detection-threshold` | Captura de stack trace por empréstimo | Staging sempre; produção sob suspeita |
| p6spy | Intercepta toda chamada JDBC | Somente dev/test |
| JFR com `threshold=1ms` | Maior que o default; medir antes de deixar ligado | Janelas de diagnóstico |

---

## 6. Metodologia Prática

### 6.1 Diagnóstico de pool saturado

```
1. CONFIRMAR que é o pool
   hikaricp.connections.pending > 0 por mais de alguns segundos
   OU hikaricp.connections.acquire p99 > 10 ms
   OU SQLTransientConnectionException com "Connection is not available,
      request timed out after ..." nos logs
   Se nada disso ocorre, o problema não é o pool — pare aqui.

2. MEDIR, não estimar
   λ    = requisições/s que tocam o banco (Micrometer ou load balancer)
   W    = hikaricp.connections.usage, percentil 50 E 99
   L    = λ × W
   Compare L com maximumPoolSize e calcule ρ = L / maximumPoolSize

3. CLASSIFICAR a causa
   ρ ≥ 1                        → pool estruturalmente pequeno OU W inflado
   W p99 >> W p50               → uma minoria de operações segura a conexão
                                  por muito tempo (query lenta ou I/O na transação)
   W cresceu no tempo           → degradação de query: índice, estatísticas, volume
   pg_stat_activity com
     'idle in transaction'      → I/O externo dentro de @Transactional
   pg_stat_statements com
     calls altíssimo e mean baixo → N+1

4. CORRIGIR — na ordem de melhor retorno
   a) Reduzir W (tirar I/O da transação, eliminar N+1, indexar)  ← primeiro
   b) Só então aumentar maximumPoolSize, respeitando o teto da Seção 3.3
   c) Ajustar connection-timeout para falhar rápido em vez de acumular

5. VALIDAR sob a MESMA carga
   pending volta a zero, acquire p99 volta ao patamar anterior,
   e nada regrediu no banco (CPU, conexões totais, tempo de queries vizinhas)
```

> **Insight:** a ordem do passo 4 não é arbitrária. Aumentar o pool é a correção que parece funcionar e frequentemente move o gargalo para o banco, onde ele é mais caro e mais difícil de reverter. Reduzir `W` aumenta a capacidade do pool **e** reduz a carga no banco simultaneamente. Só quando `W` já está no mínimo é que faltar conexão é de fato falta de conexão.

### 6.2 Dimensionamento do pool

```
Passo 1 — quanto eu preciso (Little's Law)
  λ_db = req/s × queries_por_requisição
  W    = hikaricp.connections.usage p99 (medido, não estimado)
  L    = λ_db × W

Passo 2 — margem para rajada
  L_alvo = L × 1,5
  (a margem é justificada pelo M/M/c: em ρ = 0,8 a espera já é perceptível,
   então dimensionar para ρ ≈ 0,67 mantém a fila irrelevante)

Passo 3 — teto do servidor de banco
  teto_global    = min( max_connections × 0,8 ,
                        núcleos_DB × 2 + discos )
  teto_instância = teto_global / número_de_instâncias
  (os 20% reservados cobrem conexões administrativas, replicação e monitoramento)

Passo 4 — conciliar
  maximumPoolSize = min(L_alvo, teto_instância)
  Se L_alvo > teto_instância, o pool NÃO é a solução: é preciso reduzir W,
  reduzir λ (cache — Módulo 1.8.3), ou escalar o banco.

Passo 5 — validar empiricamente sob carga de pico
  pending == 0 e acquire p99 < 10 ms  → dimensionado
  idle ≈ maximumPoolSize o tempo todo → superdimensionado; reduza 20% e repita
```

> **Armadilha:** o passo 4 é o que costuma ser pulado. Quando `L_alvo` excede o teto do banco, a resposta correta **não** é aumentar `max_connections` no PostgreSQL — cada conexão custa um processo backend, com memória própria e trabalho de scheduler. O caminho é reduzir a demanda por conexões (Passo 1) ou colocar um pooler externo como o PgBouncer em modo transaction, que multiplexa muitas conexões de aplicação em poucas de servidor.

### 6.3 Diagnóstico de N+1

```
1. Contar queries por endpoint, em ambiente de desenvolvimento:
     logging.level.org.hibernate.SQL=DEBUG
     spring.jpa.properties.hibernate.format_sql=true
   Ou, melhor, com p6spy (Seção 11.4), que dá tempo por query.

2. Fazer UMA requisição e contar.
     1–3 queries  → normal
     N+1 queries com o mesmo texto e parâmetros diferentes → N+1 confirmado

3. Identificar o relacionamento culpado: procure a query repetida
   (WHERE id = ?, WHERE id = ?, ...) e veja de qual entidade ela é.

4. Corrigir — a escolha depende do que você precisa:
     JOIN FETCH     → precisa das entidades gerenciadas e vai modificá-las
     @EntityGraph   → mesmo efeito, declarativo, sem escrever JPQL
     DTO projection → só precisa ler; evita materializar entidades
     @BatchSize     → não dá para evitar o lazy, mas dá para agrupar (N+1 → N/k+1)

5. Escrever um TESTE que trave o número de queries, para não regredir.
   Sem isso, o próximo refactor reintroduz o N+1 silenciosamente.

6. Desligar o log de SQL antes de commitar.
```

> **Insight:** o passo 5 é o que transforma a correção em permanente. Um teste que conta statements — via `SessionFactory.getStatistics().getPrepareStatementCount()` do Hibernate, ou um listener de `DataSource` — falha no momento em que alguém acrescenta um `getX()` lazy dentro de um laço. Sem ele, N+1 é um defeito que sempre volta, porque o código que o introduz parece perfeitamente razoável.

---

## 7. Hands-on / Laboratório

### Objetivo

Reproduzir, medir e corrigir os dois defeitos que saturam qualquer pool bem dimensionado — N+1 e I/O externo dentro de transação — com contagem de queries e tempo de posse de conexão verificados por asserção automatizada, não por inspeção visual.

### Ambiente

| Requisito | Valor |
|---|---|
| SO | Linux x86-64. macOS e WSL2 funcionam |
| JDK | OpenJDK 25 (Temurin 25.0.x) |
| Framework | Spring Boot 4.0.x (ou 3.5.5+) — suporte declarado a Java 25 |
| Banco | PostgreSQL 16 via Docker |
| Ferramentas | Docker 24+ com BuildKit, `psql` ou `docker exec` |
| Hardware mínimo | 2 cores, 4 GB de RAM |
| Tempo de execução | ~10 minutos |

### Previsão analítica — calcule antes de rodar

```
Cenário N+1:
  Lista de 100 pedidos, cada relacionamento lazy = 1 query
  Queries por requisição = 1 + 100 = 101
  Com RTT de ~0,3 ms em rede local Docker: ~30 ms só de round-trip
  Após correção com JOIN: 1 query

Cenário I/O na transação:
  W = leitura (5 ms) + HTTP externo (300 ms) + escrita (5 ms) = 310 ms
  Com pool de 10: capacidade = c/W = 10 / 0,310 ≈ 32 req/s
  Acima disso, ρ ≥ 1 e a fila cresce sem limite.

  Após separar as transações:
  W = 5 ms + 5 ms = 10 ms (o HTTP não segura conexão)
  Capacidade = 10 / 0,010 = 1.000 req/s  → 31× mais, sem abrir uma conexão nova
```

> **Medido:** os valores acima são **derivados** da mecânica do laboratório, não colhidos de uma execução. Os testes da seção "Verificação" transformam cada um deles numa asserção — se a sua execução divergir, o desvio é o dado interessante.

### Setup do banco

`docker-compose.yaml`:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: perf_lab
      POSTGRES_USER: perf
      POSTGRES_PASSWORD: perf
    ports: ["5432:5432"]
    command:
      - postgres
      - -c
      - shared_preload_libraries=pg_stat_statements
      - -c
      - max_connections=100
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U perf -d perf_lab"]
      interval: 2s
      retries: 20
```

`init.sql` — note que a distribuição de `status` é **controlada**, para que o cenário de N+1 tenha exatamente as 100 linhas que a previsão assume:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

CREATE TABLE customers (
    id     BIGSERIAL PRIMARY KEY,
    name   VARCHAR(100) NOT NULL,
    email  VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    id           BIGSERIAL PRIMARY KEY,
    customer_id  BIGINT NOT NULL REFERENCES customers(id),
    status       VARCHAR(20) NOT NULL,
    total_amount NUMERIC(10,2) NOT NULL,
    tracking_code VARCHAR(40),
    created_at   TIMESTAMP NOT NULL DEFAULT NOW()
);

INSERT INTO customers (name, email)
SELECT 'Customer ' || g, 'user' || g || '@example.com'
FROM generate_series(1, 10000) g;

-- 100.000 pedidos SHIPPED (volume, para o índice importar)
INSERT INTO orders (customer_id, status, total_amount)
SELECT (random() * 9999 + 1)::bigint, 'SHIPPED', round((random()*1000)::numeric, 2)
FROM generate_series(1, 100000);

-- EXATAMENTE 100 pedidos PENDING: é o que a previsão analítica assume.
INSERT INTO orders (customer_id, status, total_amount)
SELECT (random() * 9999 + 1)::bigint, 'PENDING', round((random()*1000)::numeric, 2)
FROM generate_series(1, 100);

CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
ANALYZE;
```

```bash
docker compose up -d
docker compose exec db psql -U perf -d perf_lab \
  -c "SELECT status, count(*) FROM orders GROUP BY status;"
# Esperado: PENDING = 100, SHIPPED = 100000. Se não for isso, pare e corrija.
```

### Configuração da aplicação

`src/main/resources/application.yaml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/perf_lab
    username: perf
    password: perf
    hikari:
      maximum-pool-size: 10
      connection-timeout: 3000        # falhar rápido, não acumular
      max-lifetime: 1800000           # 30 min, abaixo de qualquer timeout de rede
      leak-detection-threshold: 5000  # baixo DE PROPÓSITO: o lab provoca vazamento
      register-mbeans: true
  jpa:
    open-in-view: false               # ver armadilha abaixo
    properties:
      hibernate:
        generate_statistics: true     # necessário para contar queries nos testes
        jdbc.batch_size: 50
        order_inserts: true
        order_updates: true

management:
  endpoints:
    web:
      exposure:
        include: metrics, health
```

> **Armadilha:** `spring.jpa.open-in-view` vem **`true`** por default no Spring Boot, e é uma das configurações mais consequentes do framework. Com ele ligado, a `EntityManager` (e a conexão, se já adquirida) fica aberta durante toda a renderização da resposta, incluindo a serialização JSON. Isso infla `W` de forma invisível e faz o lazy loading "funcionar" na camada de apresentação — mascarando N+1 até a produção. Desligue-o, aceite as `LazyInitializationException` que aparecerem, e corrija-as onde elas realmente estão.

### ❌ Defeito 1 — N+1

```java
package com.example.perflab.order;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
@Table(name = "orders")
public class Order {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String status;

    @Column(name = "total_amount")
    private BigDecimal totalAmount;

    @Column(name = "tracking_code")
    private String trackingCode;

    @ManyToOne(fetch = FetchType.LAZY)   // LAZY é o default correto;
    @JoinColumn(name = "customer_id")    // o defeito está em como ele é USADO
    private Customer customer;

    // getters e setters omitidos
}
```

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByStatus(String status);          // sem fetch: dispara N+1
}
```

```java
@Service
public class OrderQueryServiceBad {

    private final OrderRepository orderRepository;

    OrderQueryServiceBad(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Transactional(readOnly = true)
    public List<OrderDto> getPendingOrders() {
        List<Order> orders = orderRepository.findByStatus("PENDING");   // 1 query
        return orders.stream()
                .map(o -> new OrderDto(o.getId(),
                                       o.getCustomer().getName(),       // +1 query por item
                                       o.getTotalAmount()))
                .toList();
        // 100 pedidos → 101 queries
    }
}
```

```java
public record OrderDto(Long id, String customerName, BigDecimal amount) {}
```

### ✅ Correção 1 — três abordagens

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    // (a) JOIN FETCH — use quando precisar das ENTIDADES gerenciadas.
    @Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.status = :status")
    List<Order> findByStatusWithCustomer(@Param("status") String status);

    // (b) @EntityGraph — mesmo efeito, declarativo, sem JPQL.
    @EntityGraph(attributePaths = {"customer"})
    List<Order> findWithCustomerByStatus(String status);

    // (c) DTO projection — use quando for só LEITURA. Não materializa entidades,
    //     não popula o persistence context, não há dirty checking no commit.
    @Query("""
           SELECT new com.example.perflab.order.OrderDto(o.id, c.name, o.totalAmount)
           FROM Order o JOIN o.customer c
           WHERE o.status = :status
           """)
    List<OrderDto> findDtosByStatus(@Param("status") String status);
}
```

```java
@Service
public class OrderQueryServiceGood {

    private final OrderRepository orderRepository;

    OrderQueryServiceGood(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Transactional(readOnly = true)
    public List<OrderDto> getPendingOrders() {
        return orderRepository.findDtosByStatus("PENDING");   // 1 query
    }
}
```

> **Armadilha:** `JOIN FETCH` combinado com paginação (`Pageable`) faz o Hibernate emitir `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory` e trazer **todas** as linhas para a JVM antes de paginar. Para coleções paginadas, use `@BatchSize` ou duas queries (uma de IDs, outra de dados). Com `@ManyToOne`, como aqui, o problema não ocorre — mas ele aparece assim que alguém troca para `@OneToMany`.

### ❌ Defeito 2 — I/O externo dentro da transação

```java
@Service
public class ShipmentServiceBad {

    private final OrderRepository orderRepository;
    private final ExternalShipmentClient shipmentClient;   // chamada HTTP: ~300 ms

    // A conexão é adquirida na primeira statement (o findById) e mantida até
    // o commit. A chamada HTTP fica INTEIRAMENTE dentro desse intervalo.
    @Transactional
    public void processShipment(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        // ↑ conexão adquirida aqui

        ShipmentResponse response = shipmentClient.createShipment(order);
        // ↑ 300 ms segurando a conexão sem usá-la: 'idle in transaction'

        order.setStatus("SHIPPED");
        order.setTrackingCode(response.trackingCode());
        // ↓ conexão devolvida só no commit
    }
}
// W ≈ 310 ms  →  capacidade = 10 / 0,310 ≈ 32 req/s
```

### ✅ Correção 2 — transações curtas em bean separado

O ponto que mais gera código quebrado nesta correção: **não basta extrair para métodos privados ou protegidos da mesma classe.** `@Transactional` é implementado por proxy; uma chamada `this.metodo()` não atravessa o proxy e a anotação é simplesmente ignorada — sem erro, sem log, sem transação. O mesmo vale para métodos não-`public` com proxy CGLIB.

A correção precisa de **dois beans**:

```java
// Bean 1: apenas as unidades transacionais. Métodos PUBLIC, classe SEPARADA.
@Service
public class ShipmentTxService {

    private final OrderRepository orderRepository;

    ShipmentTxService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Transactional(readOnly = true)
    public OrderSnapshot loadOrder(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        // Devolve um snapshot IMUTÁVEL: fora da transação a entidade estaria
        // desanexada, e qualquer acesso lazy lançaria LazyInitializationException.
        return new OrderSnapshot(order.getId(), order.getCustomer().getName(),
                                 order.getTotalAmount());
    }

    @Transactional
    public void markShipped(Long orderId, String trackingCode) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.setStatus("SHIPPED");
        order.setTrackingCode(trackingCode);
        // dirty checking no commit; sem save() explícito
    }
}
```

```java
// Bean 2: a orquestração. SEM @Transactional — nenhuma conexão aberta aqui.
@Service
public class ShipmentService {

    private final ShipmentTxService tx;                    // proxy injetado
    private final ExternalShipmentClient shipmentClient;

    ShipmentService(ShipmentTxService tx, ExternalShipmentClient shipmentClient) {
        this.tx = tx;
        this.shipmentClient = shipmentClient;
    }

    public void processShipment(Long orderId) {
        OrderSnapshot snapshot = tx.loadOrder(orderId);            // ~5 ms com conexão
        ShipmentResponse response =
                shipmentClient.createShipment(snapshot);           // 300 ms SEM conexão
        tx.markShipped(orderId, response.trackingCode());          // ~5 ms com conexão
    }
}
```

```java
public record OrderSnapshot(Long id, String customerName, BigDecimal amount) {}
```

> **Armadilha:** separar a transação introduz uma janela de inconsistência que o código monolítico não tinha — entre `loadOrder` e `markShipped` o pedido pode ter sido alterado por outra requisição. Isso é um trade-off explícito, não um detalhe: se a operação exige atomicidade sobre a leitura, use travamento otimista (`@Version` na entidade, com retry no conflito) em vez de esticar a transação sobre o I/O. Esticar a transação **nunca** é a resposta certa para consistência, porque o preço é o pool inteiro.

### Verificação — asserções, não inspeção visual

```java
package com.example.perflab;

import org.hibernate.SessionFactory;
import org.hibernate.stat.Statistics;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import jakarta.persistence.EntityManagerFactory;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
class NPlusOneTest {

    @Autowired EntityManagerFactory emf;
    @Autowired OrderQueryServiceBad bad;
    @Autowired OrderQueryServiceGood good;

    private Statistics stats;

    @BeforeEach
    void resetStats() {
        stats = emf.unwrap(SessionFactory.class).getStatistics();
        stats.clear();
    }

    @Test
    void versaoIngenuaEmiteCentoEUmaQueries() {
        var result = bad.getPendingOrders();

        assertThat(result).hasSize(100);
        // 1 query da lista + 1 por relacionamento lazy
        assertThat(stats.getPrepareStatementCount()).isEqualTo(101);
    }

    @Test
    void versaoCorrigidaEmiteUmaQuery() {
        var result = good.getPendingOrders();

        assertThat(result).hasSize(100);
        assertThat(stats.getPrepareStatementCount()).isEqualTo(1);
    }
}
```

```java
@SpringBootTest
class ConnectionHoldTimeTest {

    @Autowired HikariDataSource dataSource;
    @Autowired ShipmentServiceBad bad;
    @Autowired ShipmentService good;

    private long usageP99Millis() {
        // O pool expõe o timer de uso via Micrometer; aqui lemos direto do
        // MeterRegistry para manter o teste independente do Actuator HTTP.
        return (long) meterRegistry.get("hikaricp.connections.usage")
                .timer().max(TimeUnit.MILLISECONDS);
    }

    @Test
    void ioExternoDentroDaTransacaoSeguraAConexao() {
        bad.processShipment(pendingOrderId());
        // O cliente HTTP do lab dorme 300 ms; a conexão fica presa o tempo todo.
        assertThat(usageP99Millis()).isGreaterThan(250);
    }

    @Test
    void transacoesSeparadasLiberamAConexaoDuranteOIo() {
        good.processShipment(pendingOrderId());
        // Duas transações curtas; nenhuma delas cobre o HTTP.
        assertThat(usageP99Millis()).isLessThan(100);
    }
}
```

### Critérios de sucesso — mensuráveis

| # | Critério | Como medir | Esperado |
|---|---|---|---|
| 1 | O N+1 existe na versão ingênua | `Statistics.getPrepareStatementCount()` | exatamente 101 |
| 2 | A correção elimina o N+1 | idem, na versão corrigida | exatamente 1 |
| 3 | O I/O na transação infla o tempo de posse | `hikaricp.connections.usage` máximo | > 250 ms |
| 4 | A separação reduz o tempo de posse | idem, versão corrigida | < 100 ms |
| 5 | O defeito 2 produz `idle in transaction` | `pg_stat_activity` durante a execução | ≥ 1 conexão nesse estado |
| 6 | A correção 2 elimina esse estado | idem | 0 conexões |

```sql
-- Critérios 5 e 6: rode em outra sessão, DURANTE o teste.
SELECT count(*) FROM pg_stat_activity
WHERE datname = 'perf_lab' AND state = 'idle in transaction';
```

### Extensões

1. Troque a injeção de `ShipmentTxService` por métodos `protected` chamados via `this` na mesma classe, rode o teste do critério 4 e explique por que ele passa a **falhar** — e por que o de `idle in transaction` também acusa.
2. Suba `maximum-pool-size` para 30 sem corrigir o defeito 2 e calcule, pelo M/M/c, a nova capacidade. Compare com o ganho da correção. Este é o experimento que mostra por que a ordem do passo 4 da Seção 6.1 importa.
3. Remova `idx_orders_status`, rode `EXPLAIN (ANALYZE, BUFFERS)` na query de listagem e observe `shared hit`/`read` mudarem de patamar.

---

## 8. Casos Reais

> Os dois casos abaixo são **compostos para fins didáticos**, montados a partir de padrões recorrentes em incidentes de saturação de pool. Os números ilustram a mecânica e não correspondem a um sistema específico.

### Caso 1 — Degradação de segunda-feira, causada no domingo

**Sintoma.** Serviço de pagamentos com pool de 10 conexões operando normalmente durante a semana. Toda segunda-feira, no horário de retomada do tráfego, a latência p99 saltava de centenas de milissegundos para dezenas de segundos, por 40 a 60 minutos, e voltava sozinha.

**Hipótese.** A periodicidade semanal exclui causas ligadas a deploy (que aconteciam em dias variados) e aponta para algo que muda no fim de semana. A CPU da aplicação estava baixa e a do banco alta — o que localiza o problema no banco ou na fronteira com ele, não no código Java.

**Medição.**

```sql
-- Durante o pico, ordenado por tempo TOTAL (não médio):
SELECT left(query, 80) AS q, calls,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       round(total_exec_time::numeric, 2) AS total_ms
FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 5;
-- Uma query de auditoria com mean_ms duas ordens de grandeza acima do baseline

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM audit_log WHERE payment_id = 12345;
-- Seq Scan on audit_log ...
-- Buffers: shared hit=1200 read=83800   ← quase tudo vindo de fora do buffer pool
```

E, do lado da aplicação, a conta que fecha o diagnóstico:

```
W (hikaricp.connections.usage p50) passou de ~5 ms para ~620 ms
λ_db ≈ 150 queries/s
L = 150 × 0,620 = 93 conexões necessárias
maximumPoolSize = 10  →  ρ = 9,3  →  sistema instável, fila cresce sem limite
```

**Causa raiz.** Um job de auditoria rodava no domingo e inseria centenas de milhares de linhas em `audit_log`. Sem índice em `payment_id`, a query de segunda-feira fazia varredura completa de uma tabela que crescia semana a semana. A degradação era gradual no banco e **abrupta na aplicação**: enquanto `L` ficou abaixo de 10, nada aconteceu; ao ultrapassar, o pool passou de saudável a instável sem estágio intermediário.

**Solução.**

```sql
CREATE INDEX CONCURRENTLY idx_audit_log_payment_id ON audit_log(payment_id);
ANALYZE audit_log;
```

`CONCURRENTLY` porque a criação normal de índice toma um lock que bloqueia escritas na tabela — inaceitável num sistema em produção. O custo é que a operação é mais lenta e pode falhar, deixando um índice inválido que precisa ser removido e recriado.

Como mitigação imediata, enquanto o índice era construído, o pool foi elevado temporariamente — uma medida que **não** corrige nada, apenas move a fila da aplicação para o banco, e que só se justifica porque a correção real já estava a caminho.

**Lição metodológica.** A não-linearidade da fila esconde a degradação até o último instante. `W` triplicando não produz sintoma nenhum enquanto `L` continuar abaixo de `c`; passar de `L = 9` para `L = 11` derruba o serviço. Por isso o alerta útil não é sobre latência — é sobre **`L/c` calculado continuamente**, que avisa antes de cruzar 1.

---

### Caso 2 — `idle in transaction` num serviço de notificações

**Sintoma.** Microserviço de notificações começou a lançar `SQLTransientConnectionException` com a mensagem *"Connection is not available, request timed out after 3000ms"* sob uma carga que antes atendia com folga. A mudança recente havia sido a adição de envio de push via uma API externa.

**Hipótese.** A mensagem de timeout aponta diretamente para esgotamento do pool. Como a carga não mudou, o suspeito é `W`.

**Medição.**

```sql
SELECT state, count(*), max(now() - state_change) AS max_tempo
FROM pg_stat_activity WHERE datname = current_database() GROUP BY state;
-- 'idle in transaction' com todas as conexões do pool e centenas de ms
```

`idle in transaction` é conclusivo: há transação aberta e o servidor não está executando nada. O tempo é gasto fora do banco, dentro da transação.

```java
// Código responsável:
@Transactional
public void sendNotification(Long userId) {
    Notification n = notificationRepo.findByUserId(userId);
    User user = userRepo.findById(n.getUserId()).orElseThrow();

    fcmClient.send(user.getDeviceToken(), n.getMessage());   // ~200 ms de HTTP
    // ← 'idle in transaction' durante toda esta linha

    n.setStatus("SENT");
}
```

```
W ≈ 210 ms, pool = 10
Capacidade = c/W = 10 / 0,210 ≈ 47 req/s
Com a carga real perto de 30 req/s: ρ ≈ 0,64
Pelo M/M/c com c = 10 e ρ = 0,64, a espera média ainda é pequena —
mas quando o FCM degradava para 800 ms, W ia a 810 ms e a capacidade caía
para ~12 req/s: ρ ≈ 2,5, instável. O pool esgotava em segundos.
```

**Causa raiz.** A transação envolvia a chamada HTTP. O sistema não estava sobrecarregado em regime normal; estava operando com margem pequena o bastante para que qualquer degradação do provedor externo se convertesse em indisponibilidade própria. O acoplamento não era de código, era de **capacidade**.

**Solução.** Separação em duas transações curtas, em bean distinto, com a chamada HTTP fora de ambas — o padrão da Seção 7. E, como defesa de segundo nível, um timeout agressivo no cliente HTTP: sem ele, `W` fica limitado apenas pela paciência do provedor externo.

**Lição metodológica.** `idle in transaction` é o sinal mais específico do catálogo: ele não diz "o banco está lento" nem "há contenção", diz exatamente "existe código não-banco rodando dentro de uma transação". Vale a pena alertar sobre ele diretamente, em vez de esperar chegar como timeout de pool — a distância entre os dois sintomas é a diferença entre um ajuste planejado e um incidente.

---

## 9. Anti-patterns

### 1. Igualar o pool ao número de threads do container

```properties
server.tomcat.threads.max=200
spring.datasource.hikari.maximum-pool-size=200   # "para nenhuma thread esperar"
```

O raciocínio parece prudente e ignora que o banco também tem limite de concorrência útil. 200 conexões por instância, com poucas instâncias, esgotam o `max_connections` default do PostgreSQL (100) — a aplicação nem sobe. E mesmo cabendo, cada conexão é um processo backend com memória própria; acima do ponto ótimo, mais conexões reduzem o throughput do banco por contenção e troca de contexto.

**Correto:** dimensionar por Little's Law com `W` medido, respeitando o teto da Seção 3.3. Threads do container esperando por conexão não é o problema — é o mecanismo de backpressure funcionando.

### 2. `connection-timeout` zero ou muito alto

```properties
# RUIM: espera indefinida. Sob saturação, todas as threads do container
# ficam presas e o health check falha por timeout — o serviço fica indisponível
# em vez de degradado.
spring.datasource.hikari.connection-timeout=0

# CORRETO: falhar rápido, dentro do orçamento de latência do endpoint.
spring.datasource.hikari.connection-timeout=3000
```

Falhar rápido é o que permite circuit breaker, retry com backoff e resposta degradada. Uma espera longa converte saturação parcial em indisponibilidade total.

> **Específico de versão:** o default do HikariCP para `connectionTimeout` é **30.000 ms** (5.x e 6.x), e o mínimo aceito é 250 ms. O default é alto demais para a maioria dos endpoints web.

### 3. `SELECT *` em queries de listagem

Trazer 30 colunas quando 3 bastam custa em três lugares: leitura no banco, tráfego de rede e desserialização na JVM. Com colunas grandes (`TEXT`, `JSONB`, `BYTEA`), a diferença é de ordens de grandeza. Em JPA, o equivalente é carregar entidades completas quando uma projeção resolveria.

**Correto:** projeção DTO com as colunas necessárias — que também evita materializar entidades, popular o persistence context e pagar dirty checking no commit.

### 4. Não configurar `max-lifetime` abaixo do timeout da rede

```properties
# RUIM: 0 = sem limite. A conexão fica aberta até algo quebrá-la.
spring.datasource.hikari.max-lifetime=0
```

Firewalls, load balancers e NAT gateways derrubam conexões TCP ociosas silenciosamente. A conexão continua "disponível" no pool e morta no fio; a próxima requisição a recebe e falha.

**Correto:** `max-lifetime` alguns segundos **abaixo** de qualquer timeout de rede ou do banco no caminho. E `keepalive-time` para que o pool sonde conexões ociosas antes de entregá-las.

> **Específico de versão:** no HikariCP 5.x/6.x, `maxLifetime` tem default de **1.800.000 ms (30 min)**; `0` significa infinito. `keepaliveTime` tem default **0 (desabilitado)** e, quando ativado, deve ser menor que `maxLifetime`. Confirme no seu ambiente: o HikariCP loga a configuração efetiva no startup, em nível `DEBUG`.

### 5. Assumir que `flush()` faz batching

```java
// RUIM: parece batching e não é.
@Transactional
public void saveAll(List<Event> events) {
    for (int i = 0; i < events.size(); i++) {
        em.persist(events.get(i));
        if (i > 0 && i % 50 == 0) { em.flush(); em.clear(); }
    }
}
// Sem hibernate.jdbc.batch_size, isto emite N round-trips.
// flush/clear controla MEMÓRIA do persistence context, não agrupa statements.

// CORRETO: os dois mecanismos, que são independentes.
//   application.yaml:
//     spring.jpa.properties.hibernate.jdbc.batch_size: 50
//     spring.jpa.properties.hibernate.order_inserts: true
//   + o mesmo flush/clear acima, para o persistence context não crescer.
```

Verifique que funcionou contando statements com `Statistics.getPrepareStatementCount()`, como no teste da Seção 7 — não pela ausência de lentidão.

> **Armadilha:** com `GenerationType.IDENTITY`, o Hibernate **não consegue** fazer batch de INSERT, porque precisa do ID gerado imediatamente após cada linha. Configurar `batch_size` e continuar vendo N round-trips quase sempre é isto. Use `SEQUENCE` com `allocationSize` para permitir o batching.

### 6. Aumentar o pool como primeira resposta

É a correção que sempre "funciona" no curto prazo e quase nunca é a certa. Ela move o gargalo da aplicação para o banco, onde é mais caro de diagnosticar e mais lento de reverter. Antes de mexer em `maximumPoolSize`, verifique `hikaricp.connections.usage`: se `W` está inflado por I/O externo, N+1 ou query lenta, o pool não é o problema.

---

## 10. Checklist Operacional

**Dimensionamento (antes do deploy)**
- [ ] `W` **medido** com `hikaricp.connections.usage` (p50 e p99), não estimado
- [ ] `L = λ_db × W` calculado, com margem de 1,5×
- [ ] Teto conferido: `min(max_connections × 0,8, núcleos_DB × 2 + discos) / instâncias`
- [ ] `maximumPoolSize = min(L_alvo, teto)` — e, se `L_alvo > teto`, plano para reduzir `W` ou `λ`
- [ ] `connection-timeout` dentro do orçamento de latência do endpoint (nunca 0)
- [ ] `max-lifetime` abaixo do menor timeout de rede/banco no caminho
- [ ] `keepalive-time` configurado e menor que `max-lifetime`
- [ ] `leak-detection-threshold` ativo (60 s em produção; menor em staging)
- [ ] `spring.jpa.open-in-view=false`

**Monitoramento contínuo**
- [ ] Alerta em `hikaricp.connections.pending > 0` sustentado por mais de 5 s
- [ ] Alerta em qualquer incremento de `hikaricp.connections.timeout`
- [ ] Painel de `hikaricp.connections.acquire` p99 (limiar: 10 ms)
- [ ] **Painel de `L/c` calculado** — avisa antes de cruzar 1, ao contrário da latência
- [ ] Alerta em `pg_stat_activity` com `idle in transaction` acima de poucos segundos
- [ ] `idle_in_transaction_session_timeout` configurado no servidor como rede de segurança

**Desenvolvimento (antes de commitar acesso a banco)**
- [ ] Contagem de queries por endpoint verificada (1–3 típico, não N+1)
- [ ] **Teste automatizado travando a contagem de statements** no caminho crítico
- [ ] Nenhum I/O externo (HTTP, gRPC, fila, `sleep`) dentro de `@Transactional`
- [ ] Métodos `@Transactional` são `public` e chamados de **outro** bean — nunca via `this`
- [ ] `hibernate.jdbc.batch_size` configurado para operações em massa, com `SEQUENCE` e não `IDENTITY`
- [ ] `try-with-resources` em todo acesso JDBC manual

**Diagnóstico de incidente**
- [ ] `pending` e `acquire` p99 — é o pool?
- [ ] `usage` p50 vs. p99 — uma minoria segura a conexão por muito tempo?
- [ ] `pg_stat_activity` — há `idle in transaction`? → I/O dentro da transação
- [ ] `pg_stat_statements` ordenado por `total_exec_time` **e** por `calls` (o segundo revela N+1)
- [ ] `EXPLAIN (ANALYZE, BUFFERS)` na suspeita — `Seq Scan`? `read` alto?
- [ ] JFR com `jdk.ThreadPark#threshold=1ms` se a espera for de granularidade fina

---

## 11. Deep Dive

### 11.1 Connection pools e Virtual Threads

O modelo de cache thread-local do `ConcurrentBag` (Seção 4.1) foi desenhado para thread-per-request com platform threads: a mesma thread devolve e reempresta a conexão, e o caso comum não paga sincronização.

Com virtual threads, a premissa se desfaz — mas **não** pelo motivo que costuma ser dado.

> **Armadilha:** circula a explicação de que "`ThreadLocal` numa virtual thread devolve o valor do carrier". Isso é **falso**. Cada virtual thread tem seus próprios `ThreadLocal`s, com a mesma semântica de isolamento das platform threads; o valor não vaza entre virtual threads que compartilham um carrier. O que muda de verdade é a **razão numérica**: com milhões de virtual threads e um pool de 10 conexões, cada virtual thread tem sua própria lista local, e ela está quase sempre vazia. O caminho rápido deixa de ser o caminho comum, e praticamente todo empréstimo cai no CAS sobre a `sharedList` ou na `handoffQueue`. O custo por empréstimo sobe de nanossegundos para microssegundos — mensurável, mas irrelevante diante dos milissegundos de uma query.

O efeito de segunda ordem é mais importante que o primeiro: virtual threads removem o limite de concorrência que o thread pool do container impunha. Um serviço que antes tinha no máximo 200 requisições simultâneas porque tinha 200 threads passa a ter dezenas de milhares — e todas elas chegam ao pool de conexões. O gargalo não muda de tamanho; muda de posição, e a fila que antes se formava no container agora se forma no pool.

> **Específico de versão:** até o JDK 23, blocos `synchronized` fixavam (pinning) a virtual thread ao carrier, e o HikariCP usa `synchronized` internamente — o que gerou a recomendação, muito repetida, de evitar pools JDBC com virtual threads. **O JEP 491 (JDK 24) eliminou o pinning por `synchronized`**: a virtual thread agora desmonta normalmente dentro de um bloco sincronizado. No baseline 25 essa recomendação está obsoleta. Casos residuais de pinning permanecem em chamadas nativas (JNI e downcalls de FFM) e em inicializadores de classe. Monitore com o evento **`jdk.VirtualThreadPinned`** do JFR — a propriedade `-Djdk.tracePinnedThreads` foi **removida no JDK 24** e não faz nada se você a definir.

Duas consequências práticas para dimensionamento com virtual threads:

**O pool passa a ser o único limitador de concorrência.** Isso pode ser desejável — é backpressure explícito e configurável, em vez de acidental. Mas exige que `connection-timeout` esteja certo, porque agora ele é o mecanismo que rejeita excesso de carga.

**A conta de Little não muda.** `L = λ × W` continua determinando quantas conexões você precisa, independentemente de as threads serem virtuais ou não. Virtual threads não tornam o banco mais rápido; elas apenas deixam de esconder a demanda por trás de um pool de threads pequeno.

### 11.2 Read replicas com roteamento por transação

```java
@Configuration
public class DataSourceRoutingConfig {

    @Bean
    @Primary
    public DataSource routingDataSource(
            @Qualifier("primaryDs") DataSource primary,
            @Qualifier("replicaDs") DataSource replica) {

        var routing = new AbstractRoutingDataSource() {
            @Override
            protected Object determineCurrentLookupKey() {
                return TransactionSynchronizationManager.isCurrentTransactionReadOnly()
                        ? "read" : "write";
            }
        };
        routing.setTargetDataSources(Map.of("read", replica, "write", primary));
        routing.setDefaultTargetDataSource(primary);
        return routing;
    }
}
```

```java
@Transactional(readOnly = true)
public List<OrderDto> getOrders() { /* → réplica */ }

@Transactional
public void createOrder(CreateOrderRequest req) { /* → primário */ }
```

Três limitações que precisam estar claras antes de adotar isso:

**A decisão é por transação, não por statement.** Uma transação marcada `readOnly = false` usa o primário inteira, mesmo para leituras.

**Read-your-own-writes quebra.** Escrever no primário e ler imediatamente da réplica pode não enxergar a escrita, porque a replicação é assíncrona. Fluxos com essa dependência precisam ser marcados para ir ao primário, ou tolerar a janela explicitamente.

**Lag de replicação precisa ser monitorado e agir.** Uma réplica muito atrasada serve dados velhos sem sinalizar nada:

```sql
-- No primário: atraso de cada réplica conectada
SELECT client_addr, state, replay_lag FROM pg_stat_replication;

-- Na própria réplica: quão atrás do primário ela está, em tempo
SELECT now() - pg_last_xact_replay_timestamp() AS replication_delay;
```

### 11.3 Isolamento, locking e o custo de cada escolha

```sql
-- PostgreSQL usa MVCC: leitores não bloqueiam escritores e vice-versa.
-- READ COMMITTED (default) tira um snapshot novo a cada statement.

-- REPEATABLE READ: um snapshot para a transação inteira.
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*), sum(total_amount) FROM orders WHERE status = 'PENDING';
SELECT count(*) FROM order_items WHERE order_id IN (...);
COMMIT;
-- As duas queries enxergam exatamente o mesmo estado do banco — que é o ponto
-- quando o relatório precisa ser internamente consistente.

-- SERIALIZABLE: SSI detecta padrões de dependência perigosos e ABORTA.
-- Custo: a aplicação PRECISA saber repetir a transação.
--   ERROR: could not serialize access due to read/write dependencies
--   SQLSTATE 40001
```

```sql
-- Locking pessimista: serializa o acesso à linha até o fim da transação.
SELECT * FROM orders WHERE id = ? FOR UPDATE;
-- Use FOR UPDATE SKIP LOCKED para filas de trabalho:
SELECT * FROM jobs WHERE status='READY' ORDER BY id LIMIT 10 FOR UPDATE SKIP LOCKED;
```

> **Insight:** locking pessimista dentro de uma transação que já é longa é a combinação que produz os piores incidentes — o lock estende o tempo de posse da conexão **e** serializa outras requisições sobre a mesma linha, multiplicando `W` para todo mundo. Travamento otimista com `@Version` evita o lock no banco inteiramente, ao custo de a aplicação tratar `OptimisticLockingFailureException` com retry. Para linhas com contenção alta, otimista quase sempre vence; para linhas com contenção baixíssima e custo de retry alto, pessimista pode ser mais simples.

Sobre `SQLSTATE 40001`: transações abortadas por serialização **devem** ser repetidas, com backoff — não são erro de aplicação, são o mecanismo funcionando. Repetir sem backoff sob contenção alta transforma o retry num amplificador de carga.

### 11.4 p6spy — SQL com tempo em desenvolvimento

```xml
<dependency>
    <groupId>p6spy</groupId>
    <artifactId>p6spy</artifactId>
    <version>3.9.1</version>
    <scope>test</scope>   <!-- jamais em produção -->
</dependency>
```

```properties
# application-dev.properties
spring.datasource.url=jdbc:p6spy:postgresql://localhost:5432/perf_lab
spring.datasource.driver-class-name=com.p6spy.engine.spy.P6SpyDriver
```

```properties
# spy.properties
appender=com.p6spy.engine.spy.appender.Slf4JLogger
logMessageFormat=com.p6spy.engine.spy.appender.CustomLineFormat
customLogMessageFormat=%(executionTime)ms | %(category) | %(sql)
```

A vantagem sobre `hibernate.SQL=DEBUG` é o tempo por statement e a visibilidade dos **valores** dos parâmetros, em vez de `?`. A desvantagem é que ele intercepta toda chamada JDBC, o que distorce a medição de latência — use-o para **contar e identificar**, não para medir.

### 11.5 Paginação: offset vs. cursor

```java
// Offset-based: simples, e degrada linearmente com a profundidade.
Page<Order> page = orderRepository.findAll(PageRequest.of(pageNumber, 20));
// SELECT ... ORDER BY id LIMIT 20 OFFSET 1000000
// O banco precisa PRODUZIR e DESCARTAR 1.000.000 de linhas antes de devolver 20.
```

```java
// Cursor-based (keyset): custo constante em qualquer profundidade.
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByIdLessThanOrderByIdDesc(Long cursor, Pageable pageable);
}

Long cursor = afterId != null ? afterId : Long.MAX_VALUE;
List<Order> page = orderRepository
        .findByIdLessThanOrderByIdDesc(cursor, Pageable.ofSize(20));
// SELECT ... WHERE id < ? ORDER BY id DESC LIMIT 20
// Busca no índice + varredura de 20 entradas: O(log N) em qualquer página.
```

O que se perde com cursor: não há "ir para a página 47", e a ordenação precisa ser sobre uma chave única e estável (ou uma tupla que o seja — `(created_at, id)`, por exemplo, com índice composto correspondente). O que se ganha: além do desempenho, **estabilidade** — offset pode pular ou repetir linhas quando há inserções concorrentes entre uma página e a seguinte, e cursor não.

> **Armadilha:** `Page<T>` do Spring Data emite uma segunda query `count(*)` para calcular o total de páginas. Numa tabela grande com filtro pouco seletivo, essa contagem pode custar mais que a busca em si. Use `Slice<T>`, que só informa se há próxima página e não conta.

---

## 12. Exercícios

### Básico

**1.** Um serviço recebe 300 req/s. Cada requisição faz 2 queries de 15 ms em média. Calcule: (a) queries por segundo; (b) conexões simultaneamente em uso; (c) o `maximumPoolSize` recomendado com margem de 50%; (d) se o banco tem 4 núcleos e 1 NVMe, e há 6 instâncias da aplicação, esse valor é viável?

**2.** Explique `connection-timeout`, `idle-timeout`, `max-lifetime` e `keepalive-time` no HikariCP: o que cada um faz e qual o modo de falha visível de configurar cada um errado.

**3.** O log do Hibernate mostra 51 queries para uma requisição que busca 50 pedidos. Qual é o problema, como identificar o relacionamento responsável, e por que ele não aparece como "query lenta" no `pg_stat_statements`?

**4.** Por que um PostgreSQL com 4 núcleos e 1 SSD NVMe atinge throughput ótimo com cerca de 9 conexões simultâneas, mesmo que a aplicação tenha 200 threads? O que acontece com 200 conexões?

<details>
<summary><strong>Gabarito — Básico</strong></summary>

**1.** (a) `λ_db = 300 × 2 = 600` queries/s.
(b) `L = 600 × 0,015 = 9` conexões em uso, em média.
(c) `L_alvo = 9 × 1,5 = 13,5 → 14` conexões.
(d) **Não.** O teto do banco pela fórmula da Seção 3.3 é `4 × 2 + 1 = 9` conexões **no total**, somando todas as instâncias — ou seja, 1 a 2 por instância. O `L` calculado sozinho já iguala o teto global.
A leitura correta desse conflito não é "escolher um dos números", é reconhecer que **a demanda excede a capacidade do banco**. Os caminhos são: reduzir `W` (indexação, menos round-trips); reduzir `λ_db` (cache — Módulo 1.8.3); ou escalar o banco (mais núcleos, réplicas de leitura). Aumentar o pool aqui apenas moveria a fila para dentro do banco, onde ela é mais cara. Vale notar que a fórmula é conservadora para NVMe moderno e deve ser tratada como teto de sanidade, não como alvo exato — mas uma folga de ordem de grandeza entre demanda e teto é um sinal que não se ignora.

**2.**

| Parâmetro | O que faz | Default (5.x/6.x) | Erro comum e modo de falha |
|---|---|---|---|
| `connection-timeout` | Quanto esperar por uma conexão livre antes de lançar `SQLTransientConnectionException` | 30.000 ms | `0` = espera infinita: todas as threads presas, health check falha, indisponibilidade total em vez de degradação. Alto demais: mesmo efeito, mais devagar |
| `idle-timeout` | Quanto uma conexão ociosa permanece antes de ser fechada, respeitando `minimumIdle` | 600.000 ms | Baixo demais com `minimumIdle < maximumPoolSize`: churn constante, e o custo de `creation` reaparece no caminho quente |
| `max-lifetime` | Idade máxima de uma conexão antes da reciclagem proativa | 1.800.000 ms | `0` = infinito: firewall/NAT derruba o TCP, o pool entrega conexão morta e a requisição falha com erro que parece aleatório |
| `keepalive-time` | Intervalo de sondagem de conexões ociosas | 0 (desabilitado) | Desabilitado em rede com NAT agressivo: mesma falha do anterior, entre reciclagens |

A regra que amarra os três últimos: `keepalive-time < max-lifetime < menor timeout de rede ou do banco no caminho`.

**3.** É um **N+1**: 1 query para a lista de 50 pedidos + 50 queries para o relacionamento lazy acessado dentro do laço.
Identificação: procure no log a query que se repete com o mesmo texto e parâmetros diferentes (`WHERE id = ?`). A tabela dessa query aponta o relacionamento. Com p6spy, os valores dos parâmetros aparecem, o que confirma imediatamente.
Não aparece como "query lenta" porque **cada query é rápida** — talvez 0,3 ms. O `pg_stat_statements` ordenado por `mean_exec_time` não a mostra. Ela aparece ordenando por **`calls`** (contagem anômala) ou por `total_exec_time` (o acumulado é grande mesmo com média pequena). O custo real é de round-trips, que é latência de rede, não trabalho de banco — e é por isso que o mesmo código piora ao migrar para a nuvem sem nenhuma alteração.

**4.** Porque o throughput de um banco não escala com o número de conexões: escala com o número de operações que ele consegue executar em paralelo, limitado por núcleos (para trabalho de CPU) e por paralelismo de I/O (para acesso a disco). A fórmula `núcleos × 2 + discos = 4×2+1 = 9` estima esse ponto: o fator 2 cobre o tempo em que um backend está esperando I/O e outro pode usar o núcleo.
Acima desse ponto, conexões adicionais não aumentam o trabalho concluído e passam a **custar**: cada backend é um processo com memória própria; a troca de contexto cresce; a contenção em estruturas internas (lock manager, buffer pool) aumenta; e, no PostgreSQL, o custo de tirar snapshot de MVCC cresce com o número de transações ativas. O resultado é uma curva de throughput que sobe, atinge o pico e **desce** — exatamente a forma da USL com `β > 0` (Módulo 1.8.1, Seção 11.2).
As 200 threads da aplicação não precisam de 200 conexões porque não estão todas dentro do banco ao mesmo tempo. Se estivessem, `L = λ × W` diria isso — e a resposta seria reduzir `W`, não abrir 200 conexões.
</details>

---

### Intermediário

**5.** Implemente o endpoint com N+1 do laboratório e corrija-o pelas três abordagens (JOIN FETCH, `@EntityGraph`, DTO projection). Escreva um teste que **falhe** se a contagem de statements regredir. Explique em que situação cada abordagem é preferível.

**6.** Pool de 10 conexões, `W = 50 ms` por operação. Usando M/M/c: (a) calcule `ρ` para `λ = 80 op/s`; (b) o sistema é estável? (c) o que acontece com a espera se `λ` subir para 195 op/s? (d) qual seria a espera se, em vez de subir o pool, você reduzisse `W` para 25 ms mantendo `λ = 195`?

**7.** Usando `pg_stat_statements` e `EXPLAIN (ANALYZE, BUFFERS)`, diagnostique uma query lenta numa tabela de 1M de linhas sem índice na coluna do filtro. Mostre o plano antes e depois do índice, e explique o que muda em `shared hit` e `read`.

**8.** Um serviço processa pedidos em três etapas: leitura no banco (5 ms), chamada à API de pagamento (300 ms), escrita no banco (10 ms). O código atual tem `@Transactional` sobre as três. Calcule: (a) o throughput máximo com pool de 10; (b) o throughput máximo após separar as transações; (c) escreva o código corrigido, explicando por que extrair para métodos privados da mesma classe **não** funciona.

<details>
<summary><strong>Gabarito — Intermediário</strong></summary>

**5.** As implementações estão na Seção 7. O teste que trava a regressão:

```java
@SpringBootTest
class QueryCountRegressionTest {

    @Autowired EntityManagerFactory emf;
    @Autowired OrderQueryServiceGood service;

    @Test
    void listagemDePendentesUsaExatamenteUmaQuery() {
        Statistics stats = emf.unwrap(SessionFactory.class).getStatistics();
        stats.clear();

        service.getPendingOrders();

        assertThat(stats.getPrepareStatementCount())
                .as("regressão de N+1: alguém acessou um relacionamento lazy no laço")
                .isEqualTo(1);
    }
}
```

Quando usar cada abordagem:

| Abordagem | Use quando | Custo |
|---|---|---|
| **JOIN FETCH** | Precisa das entidades **gerenciadas**, vai modificá-las na mesma transação | Materializa entidades; conflita com paginação de coleções |
| **`@EntityGraph`** | Mesmo caso, mas prefere declarativo a JPQL; ou quer reutilizar o grafo em várias queries | Idem |
| **DTO projection** | Só vai **ler**. É o caso mais comum em endpoints de listagem | Nenhum objeto gerenciado: sem dirty checking, sem persistence context, menos alocação. Em troca, não dá para modificar |
| **`@BatchSize`** | Não dá para evitar o lazy (a decisão de carregar é de outra camada) | Reduz N+1 para `N/k + 1`, não elimina |

A regra prática: em endpoint de leitura, projeção DTO por default; `JOIN FETCH`/`@EntityGraph` quando o fluxo escreve.

**6.** `μ = 1/W = 20 op/s` por conexão; capacidade total `c·μ = 200 op/s`.

(a) `ρ = 80 / 200 = 0,40`, com `a = λ/μ = 4`.

(b) **Sim, estável** (`ρ < 1`) e com folga. Erlang C para `c=10, a=4` dá `C ≈ 0,005`, logo `W_fila = C/(cμ−λ) = 0,005/120 ≈ 0,04 ms` — desprezível diante dos 50 ms de serviço.

(c) Com `λ = 195`: `ρ = 0,975`, `a = 9,75`. `C(10; 9,75) ≈ 0,90`, e `W_fila = 0,90/(200−195) = 0,90/5 = 180 ms`. A espera passa a ser **3,6× o tempo de serviço**: a latência total vai de 50 ms para ~230 ms. E a derivada é brutal — a 198 op/s a espera já é ~475 ms.

(d) Com `W = 25 ms`, `μ = 40 op/s` e a capacidade total dobra para `c·μ = 400 op/s`. Com `λ = 195`: `ρ = 0,4875`, `a = 4,875`, `C ≈ 0,012`, `W_fila = 0,012/(400−195) ≈ 0,06 ms` — de novo desprezível. A latência total cai para ~25 ms.

A comparação entre (c) e (d) é o resultado central do exercício: **cortar `W` pela metade fez mais pelo sistema do que qualquer aumento realista do pool**, sem abrir uma conexão nova no banco. Para obter o mesmo efeito por (c), seria preciso subir o pool de 10 para cerca de 20 — dobrando a carga de conexões no servidor de banco para resolver um problema que era da aplicação.

**7.**

```sql
-- 1. Identificar. Ordene por total_exec_time, não por mean_exec_time:
--    uma query de 2 ms chamada 1M de vezes custa mais que uma de 2 s chamada 3.
SELECT left(query, 80) AS q, calls,
       round(mean_exec_time::numeric, 2)  AS mean_ms,
       round(total_exec_time::numeric, 2) AS total_ms
FROM pg_stat_statements
WHERE calls > 100
ORDER BY total_exec_time DESC LIMIT 10;
```

```sql
-- 2. Plano ANTES do índice:
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM audit_log WHERE payment_id = 12345;
/*
 Seq Scan on audit_log  (cost=0.00..21930.00 rows=1 width=64)
                        (actual time=0.021..142.318 rows=3 loops=1)
   Filter: (payment_id = 12345)
   Rows Removed by Filter: 999997        ← leu 1M de linhas para devolver 3
   Buffers: shared hit=1240 read=83810   ← 83.810 blocos de FORA do buffer pool
 Execution Time: 142.4 ms
*/
```

```sql
-- 3. Corrigir:
CREATE INDEX CONCURRENTLY idx_audit_log_payment_id ON audit_log(payment_id);
ANALYZE audit_log;
```

```sql
-- 4. Plano DEPOIS:
/*
 Index Scan using idx_audit_log_payment_id on audit_log
                        (cost=0.42..8.46 rows=3 width=64)
                        (actual time=0.031..0.038 rows=3 loops=1)
   Index Cond: (payment_id = 12345)
   Buffers: shared hit=6                 ← 6 blocos, todos do buffer pool
 Execution Time: 0.06 ms
*/
```

O que mudou nos buffers, que é a leitura mais informativa do exercício: `read` caiu de 83.810 para 0 e `hit` de 1.240 para 6. `shared hit` é o que veio do buffer pool do PostgreSQL; `read` é o que veio de fora dele — page cache do SO ou disco. O `Seq Scan` não era caro por "ler o disco": era caro por **tocar 85 mil blocos**, o que ainda por cima despeja dados úteis do buffer pool e degrada as queries vizinhas. O índice reduz o trabalho de `O(N)` para `O(log N)` **e** para de poluir o cache.

Observe também `Rows Removed by Filter: 999997` — a razão entre linhas descartadas e devolvidas é o indicador mais direto de índice faltando.

**8.** (a) `W = 5 + 300 + 10 = 315 ms` (a conexão fica presa durante o HTTP). Capacidade `= c/W = 10/0,315 ≈ 31,7 req/s`. Acima disso, `ρ ≥ 1` e a fila cresce sem limite.

(b) `W = 5 + 10 = 15 ms` (o HTTP não segura conexão). Capacidade `= 10/0,015 ≈ 667 req/s` — **21× mais**, sem abrir nenhuma conexão nova.

(c) O código corrigido exige **dois beans**:

```java
@Service
public class PaymentTxService {                    // bean 1: unidades transacionais
    private final OrderRepository repo;
    PaymentTxService(OrderRepository repo) { this.repo = repo; }

    @Transactional(readOnly = true)
    public OrderSnapshot load(Long id) {
        Order o = repo.findById(id).orElseThrow();
        return new OrderSnapshot(o.getId(), o.getCustomer().getName(), o.getTotalAmount());
    }

    @Transactional
    public void confirm(Long id, String paymentRef) {
        Order o = repo.findById(id).orElseThrow();
        o.setStatus("PAID");
        o.setPaymentRef(paymentRef);
    }
}

@Service
public class PaymentService {                      // bean 2: orquestração, SEM @Transactional
    private final PaymentTxService tx;
    private final PaymentGateway gateway;
    PaymentService(PaymentTxService tx, PaymentGateway gateway) {
        this.tx = tx; this.gateway = gateway;
    }

    public void process(Long orderId) {
        OrderSnapshot snap = tx.load(orderId);              // ~5 ms com conexão
        PaymentResult r = gateway.charge(snap);             // 300 ms SEM conexão
        tx.confirm(orderId, r.reference());                 // ~10 ms com conexão
    }
}
```

**Por que métodos privados (ou protegidos) da mesma classe não funcionam.** `@Transactional` é implementado por um proxy que envolve o bean. Quando o Spring injeta `PaymentService` em outro componente, entrega o **proxy**; toda chamada externa passa por ele, que abre e fecha a transação. Mas uma chamada `this.load(orderId)` de dentro da classe invoca o método **diretamente na instância real**, sem passar pelo proxy. A anotação é ignorada — sem erro, sem log, sem aviso.

Com proxy CGLIB (default do Spring Boot), o proxy é uma subclasse e só consegue interceptar métodos `public` e `protected` **quando a chamada vem de fora**; a documentação do Spring recomenda `@Transactional` apenas em métodos `public`. Métodos `private` são invisíveis ao proxy em qualquer caso.

O sintoma é traiçoeiro: o código *parece* funcionar, porque as operações de banco acontecem — só que cada uma em sua própria transação implícita (auto-commit), sem atomicidade, e o `hikaricp.connections.usage` mostra tempos curtos, dando a impressão de que a correção deu certo. O que denuncia é um teste sobre rollback: force uma exceção depois da escrita e verifique que o dado **não** foi persistido. Sem proxy, ele foi.

Alternativas quando extrair um bean não é prático: injetar a si mesmo (`@Autowired @Lazy PaymentService self;` e chamar `self.load(...)`), o que funciona mas é confuso; ou usar `TransactionTemplate` programaticamente, que é explícito e não depende de proxy nenhum.
</details>

---

### Avançado

**9.** Implemente um `AbstractRoutingDataSource` que roteie `@Transactional(readOnly = true)` para uma réplica e escrita para o primário. Acrescente um health check que remova a réplica do roteamento automaticamente quando `replay_lag` ultrapassar 5 segundos, e a recoloque quando normalizar. Trate o caso de a réplica ficar indisponível durante uma transação já iniciada.

**10.** Projete um monitor de pool que, a cada 30 segundos, calcule: (a) utilização `active/max`; (b) o `L` necessário por Little's Law com as métricas correntes; (c) uma recomendação de ajuste; (d) um alerta quando o pool for inadequado para a carga observada. Use `hikaricp.connections.usage` como fonte de `W` e justifique por que estimar `W` a partir da latência do endpoint daria um número errado.

**11.** Uma aplicação usa `SERIALIZABLE` para um relatório de consistência. Identifique dois cenários concretos em que isso gera `SQLSTATE 40001` no PostgreSQL, implemente retry com backoff exponencial e jitter, e explique por que retry sem jitter piora o problema sob contenção alta.

<details>
<summary><strong>Gabarito — Avançado</strong></summary>

**9.**

```java
@Configuration
public class ReplicaRoutingConfig {

    static final String WRITE = "write";
    static final String READ  = "read";

    @Bean
    public ReplicaHealthState replicaHealth() { return new ReplicaHealthState(); }

    @Bean
    @Primary
    public DataSource routingDataSource(@Qualifier("primaryDs") DataSource primary,
                                        @Qualifier("replicaDs") DataSource replica,
                                        ReplicaHealthState health) {
        var routing = new AbstractRoutingDataSource() {
            @Override
            protected Object determineCurrentLookupKey() {
                boolean readOnly =
                        TransactionSynchronizationManager.isCurrentTransactionReadOnly();
                // A decisão é tomada UMA vez, na aquisição da conexão da transação.
                // Se a réplica cair no meio de uma transação já iniciada, este
                // método não é reconsultado — ver nota abaixo.
                return (readOnly && health.isHealthy()) ? READ : WRITE;
            }
        };
        routing.setTargetDataSources(Map.of(WRITE, primary, READ, replica));
        routing.setDefaultTargetDataSource(primary);
        return routing;
    }
}

public class ReplicaHealthState {
    private final AtomicBoolean healthy = new AtomicBoolean(true);
    public boolean isHealthy()        { return healthy.get(); }
    public void set(boolean value)    { healthy.set(value); }
}

@Component
public class ReplicaLagMonitor {

    private static final Duration MAX_LAG = Duration.ofSeconds(5);

    private final JdbcTemplate replicaJdbc;      // aponta DIRETO na réplica
    private final ReplicaHealthState health;
    private final Logger log = LoggerFactory.getLogger(ReplicaLagMonitor.class);

    @Scheduled(fixedDelay = 5_000)
    public void check() {
        try {
            // Consultado NA réplica: mede o atraso do ponto de vista de quem lê.
            Double lagSeconds = replicaJdbc.queryForObject(
                    "SELECT COALESCE(EXTRACT(EPOCH FROM " +
                    "  (now() - pg_last_xact_replay_timestamp())), 0)", Double.class);

            boolean ok = lagSeconds != null && lagSeconds <= MAX_LAG.toSeconds();
            if (health.isHealthy() != ok) {
                log.warn("Réplica {}: lag={}s", ok ? "reabilitada" : "removida", lagSeconds);
            }
            health.set(ok);
        } catch (DataAccessException e) {
            // Réplica inacessível: fail-safe para o primário, preservando a causa.
            if (health.isHealthy()) {
                log.warn("Réplica inacessível; roteando leituras para o primário", e);
            }
            health.set(false);
        }
    }
}
```

**O caso da réplica caindo com transação em andamento** merece tratamento explícito, e é onde a maioria das implementações falha. `determineCurrentLookupKey()` é consultado apenas quando a conexão da transação é adquirida; depois disso a transação está presa à réplica escolhida. Se a réplica cair no meio, a transação falha — e isso é o **comportamento correto**: trocar de datasource no meio de uma transação daria um snapshot inconsistente. O tratamento certo é no chamador: capturar a falha e repetir a operação inteira, que na segunda tentativa já verá `health = false` e irá ao primário. Uma consequência disso é que operações roteadas para réplica precisam ser idempotentes — o que é natural, já que são somente leitura.

Duas armadilhas adicionais: se a réplica estiver *tão* atrasada que `pg_last_xact_replay_timestamp()` devolva `NULL` (nenhuma transação aplicada ainda), o `COALESCE` acima trata como lag zero, que é otimista demais — em produção, trate `NULL` como não saudável. E o monitor precisa de um datasource dedicado à réplica, fora do roteamento, ou ele se consulta através do próprio mecanismo que está avaliando.

**10.**

```java
@Component
public class PoolAdvisor {

    private static final Logger log = LoggerFactory.getLogger(PoolAdvisor.class);

    private final MeterRegistry registry;
    private final HikariDataSource dataSource;

    PoolAdvisor(MeterRegistry registry, HikariDataSource dataSource) {
        this.registry = registry;
        this.dataSource = dataSource;
    }

    @Scheduled(fixedDelay = 30_000)
    public void advise() {
        int max = dataSource.getHikariPoolMXBean().getTotalConnections();
        int active = dataSource.getHikariPoolMXBean().getActiveConnections();
        int pending = dataSource.getHikariPoolMXBean().getThreadsAwaitingConnection();

        // (a) utilização
        double utilization = max == 0 ? 0 : (double) active / max;

        // (b) L = λ × W, ambos MEDIDOS no pool
        Timer usage = registry.find("hikaricp.connections.usage").timer();
        if (usage == null || usage.count() == 0) return;

        double wSeconds = usage.mean(TimeUnit.SECONDS);      // W, do próprio pool
        double lambda   = usage.count() / 30.0;              // empréstimos/s na janela
        double lNeeded  = lambda * wSeconds;
        double rho      = max == 0 ? 0 : lNeeded / max;

        // (c) recomendação
        String advice;
        if (pending > 0 || rho > 0.8) {
            advice = "AUMENTAR para >= %d (respeitando o teto do banco), OU reduzir W"
                     .formatted((int) Math.ceil(lNeeded * 1.5));
        } else if (rho < 0.2 && max > 4) {
            advice = "REDUZIR para ~%d: conexões ociosas custam memória no banco"
                     .formatted(Math.max(4, (int) Math.ceil(lNeeded * 1.5)));
        } else {
            advice = "ADEQUADO";
        }

        // (d) alerta
        if (pending > 0) {
            log.warn("Pool saturado: pending={} util={} L_necessario={} rho={} → {}",
                     pending, "%.2f".formatted(utilization),
                     "%.1f".formatted(lNeeded), "%.2f".formatted(rho), advice);
        } else {
            log.debug("Pool: util={} L={} rho={} → {}",
                      "%.2f".formatted(utilization),
                      "%.1f".formatted(lNeeded), "%.2f".formatted(rho), advice);
        }

        registry.gauge("pool.advisor.l_needed", lNeeded);
        registry.gauge("pool.advisor.rho", rho);
    }
}
```

**Por que estimar `W` a partir da latência do endpoint dá um número errado**, em duas direções que nem se cancelam:

*Superestima*, porque a latência do endpoint inclui tudo o que não é banco — desserialização do request, validação, serialização da resposta, chamadas a outros serviços, tempo na fila do container. Usar 80 ms de latência de endpoint como `W` quando a conexão fica presa 12 ms leva a um pool 6× maior que o necessário.

*Subestima*, quando há mais de uma operação de banco por requisição: `L` depende de `λ_db × W_operação`, e derivar de `λ_endpoint × W_endpoint` mistura as duas taxas.

E, principalmente, ela **não enxerga o defeito que mais importa**. Se há I/O externo dentro da transação, a latência do endpoint e o tempo de posse da conexão sobem juntos, e a partir da latência é impossível distinguir "o banco está lento" de "a conexão está sendo segurada durante um HTTP". `hikaricp.connections.usage` mede exatamente o intervalo entre `borrow()` e `requite()` — que é a definição de `W` na fórmula. É a única fonte que não exige suposição.

Refinamento que vale a pena: usar o percentil 99 de `usage` em vez da média para dimensionar. A média subestima a demanda de pico, e é justamente o pico que forma fila.

**11.** Dois cenários concretos de `SQLSTATE 40001` (`could not serialize access due to read/write dependencies among transactions`) no PostgreSQL com SSI:

**Cenário 1 — write skew.** Duas transações leem o mesmo conjunto de linhas para verificar uma invariante e cada uma escreve uma linha diferente. Exemplo: regra "pelo menos um administrador ativo por organização". T1 lê a lista de admins, vê dois, e desativa o admin A. T2 lê a mesma lista, vê dois, e desativa o admin B. Nenhuma escreve o que a outra leu, então nada em READ COMMITTED as impede — e o resultado viola a invariante. Sob SERIALIZABLE, o SSI detecta a dependência rw entre elas e aborta uma.

**Cenário 2 — relatório concorrente com escrita.** Uma transação de relatório varre `orders WHERE status='PENDING'` para somar valores, enquanto outra insere um pedido `PENDING` e lê o total agregado. Forma-se um ciclo de dependências rw que nenhuma ordem serial reproduz; o SSI aborta uma das duas. É o caso mais comum em prática, e nota-se que a transação abortada pode ser a **leitora** — o relatório —, o que surpreende quem espera que "só escritas conflitam".

```java
@Component
public class SerializableRetry {

    private static final Logger log = LoggerFactory.getLogger(SerializableRetry.class);
    private static final String SERIALIZATION_FAILURE = "40001";
    private static final String DEADLOCK_DETECTED     = "40P01";

    private final TransactionTemplate template;

    SerializableRetry(PlatformTransactionManager txManager) {
        this.template = new TransactionTemplate(txManager);
        this.template.setIsolationLevel(TransactionDefinition.ISOLATION_SERIALIZABLE);
    }

    public <T> T executeWithRetry(TransactionCallback<T> work, int maxAttempts) {
        long baseDelayMs = 20;
        RuntimeException last = null;

        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return template.execute(work);
            } catch (RuntimeException e) {
                if (!isRetryable(e)) throw e;    // não engolir o que não é conflito
                last = e;

                // Backoff exponencial com FULL JITTER: o atraso é sorteado no
                // intervalo [0, base·2^n), não fixado em base·2^n.
                long cap = baseDelayMs * (1L << Math.min(attempt - 1, 8));
                long delay = ThreadLocalRandom.current().nextLong(cap + 1);
                log.debug("Conflito de serialização (tentativa {}/{}), aguardando {} ms",
                          attempt, maxAttempts, delay);
                try {
                    Thread.sleep(delay);
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();
                    throw new IllegalStateException("interrompido durante retry", ie);
                }
            }
        }
        throw new IllegalStateException(
                "conflito de serialização persistente após " + maxAttempts + " tentativas",
                last);
    }

    private boolean isRetryable(Throwable t) {
        for (Throwable c = t; c != null; c = c.getCause()) {
            if (c instanceof SQLException sql) {
                String state = sql.getSQLState();
                if (SERIALIZATION_FAILURE.equals(state) || DEADLOCK_DETECTED.equals(state)) {
                    return true;
                }
            }
        }
        return false;
    }
}
```

**Por que retry sem jitter piora o problema.** As transações que conflitam foram, por definição, concorrentes — começaram aproximadamente ao mesmo tempo. Se todas repetirem após exatamente o mesmo atraso, elas voltam a colidir no mesmo instante, e o backoff exponencial apenas espaça as colisões sem dessincronizá-las. Sob contenção alta, isso produz ondas: N transações colidem, todas esperam 20 ms, todas repetem juntas, N−1 colidem de novo, esperam 40 ms, e assim por diante. O sistema oscila entre inatividade e picos de conflito, e a taxa de conclusão despenca.

O jitter quebra a sincronia. Com *full jitter* — sortear em `[0, cap)` em vez de esperar `cap` — as tentativas se distribuem no intervalo e a probabilidade de colisão cai com o número de participantes, em vez de permanecer constante. É o mesmo raciocínio do jitter de TTL em caches (Módulo 1.8.3): o inimigo não é o atraso, é a **sincronia**.

Dois complementos importantes: transações sob SERIALIZABLE devem ser as mais curtas possíveis, porque a janela de conflito é proporcional à duração; e é preciso um teto de tentativas com falha explícita, porque retry infinito converte contenção em consumo indefinido de conexões — que é o problema deste módulo, chegando por outro caminho.
</details>

---

## 13. Resumo Executivo

- **`L = λ × W` decide o tamanho do pool, e `W` é o tempo de posse da conexão — não a latência da query.** `W` inclui tudo o que acontece entre a primeira statement e o commit, inclusive código que não toca o banco. Meça-o com `hikaricp.connections.usage`; estimá-lo pela latência do endpoint erra em ambas as direções e esconde justamente o defeito que mais importa.
- **A fila do pool é M/M/c, e a espera cresce hiperbolicamente.** Com `c = 10` e serviço de 50 ms, a espera é 0,4 ms em ρ = 0,5, 10 ms em ρ = 0,8, 33 ms em ρ = 0,9 e 475 ms em ρ = 0,99. Não existe margem linear acima de 0,9 — entre ρ = 0,90 e ρ = 0,99 a carga sobe 10% e a espera 14×.
- **Reduzir `W` vale mais que aumentar `c`.** Como `μ = 1/W`, cortar o tempo de posse pela metade dobra a capacidade do pool sem abrir uma conexão nova no banco. Aumentar o pool é a correção que parece funcionar e move o gargalo para o banco, onde é mais caro reverter.
- **`@Transactional` só existe quando a chamada atravessa a fronteira do bean.** Chamar `this.metodo()` na mesma classe ignora o proxy silenciosamente: sem erro, sem log, sem transação. Extrair para métodos privados ou protegidos da mesma classe **não** corrige o problema de I/O na transação — é preciso um bean separado com métodos `public`, ou `TransactionTemplate`.
- **`idle in transaction` é o sinal mais específico do catálogo.** Ele diz exatamente "há código não-banco rodando dentro de uma transação aberta". Uma chamada HTTP de 300 ms dentro de `@Transactional` limita o throughput a `pool_size / 0,3` e ainda retém o snapshot, atrasando o `VACUUM` para todo o banco.
- **N+1 não aparece como query lenta.** Cada query é rápida; o que custa é fazer 101 delas, e o custo é de round-trip, não de trabalho do banco. Encontre-o ordenando `pg_stat_statements` por `calls`, corrija com `JOIN FETCH`/`@EntityGraph`/projeção DTO, e **trave a contagem de statements num teste** — sem isso, o próximo refactor o reintroduz.
- **A espera de pool é `LockSupport.park`, logo `jdk.ThreadPark` — não `jdk.JavaMonitorEnter`.** E os eventos têm limiar default de 20 ms (`default.jfc`) ou 10 ms (`profile.jfc`): contenção de granularidade fina é invisível sem `jfr configure`.
- **Os defaults de isolamento divergem entre bancos:** READ COMMITTED no PostgreSQL, REPEATABLE READ no MySQL/InnoDB. Sob SERIALIZABLE, `SQLSTATE 40001` não é erro de aplicação — é o mecanismo funcionando, e exige retry com backoff **e jitter**; sem jitter, as transações que colidiram voltam a colidir sincronizadas.
- **`flush()`/`clear()` não fazem batching.** Eles controlam a memória do persistence context. Sem `hibernate.jdbc.batch_size` o Hibernate emite um round-trip por entidade — e com `GenerationType.IDENTITY` ele não consegue agrupar INSERTs de jeito nenhum, porque precisa do ID a cada linha. Use `SEQUENCE` com `allocationSize`.
- **Virtual threads não mudam a conta de Little, mudam a posição do gargalo.** No baseline 25 o JEP 491 (JDK 24) eliminou o pinning por `synchronized`, tornando obsoleta a recomendação de evitar pools JDBC com virtual threads. O efeito real é outro: sem o limite implícito do thread pool do container, toda a concorrência chega ao pool de conexões, que passa a ser o único mecanismo de backpressure — e por isso o `connection-timeout` precisa estar certo.

---

## 14. Próximo Módulo

**Módulo 1.8.3 — Estratégias de Cache: Caffeine, Redis e Near-Cache**

Este módulo atacou o lado do `W` na fórmula `L = λ × W`: transações curtas, menos round-trips, índices adequados. Sobra o outro fator.

A progressão é direta:

- Connection pools & DB (1.8.2) reduz **`W`**, o tempo de posse por operação: mais capacidade com as mesmas conexões.
- Caching (1.8.3) reduz **`λ_db`**, o número de operações que chegam ao banco: com 80% de acerto no cache, o banco recebe um quinto da carga original.

Os dois se multiplicam. Um serviço que corta `W` pela metade e `λ_db` a um quinto precisa de um décimo das conexões — e é assim que se sai de "precisamos escalar o banco" para "o pool de 5 está sobrando".

No 1.8.3 você aprenderá as três camadas de cache num sistema JVM (L1 em heap com Caffeine, L2 distribuído com Redis, e near-cache combinando as duas); os padrões de acesso e quando cada um se aplica; a matemática da latência efetiva e do dimensionamento por working set; o Window TinyLFU do Caffeine e por que ele resiste a scan pollution onde o LRU falha; e o conjunto de modos de falha que fazem um cache mal implementado ser pior que nenhum cache — stampede, stale data, vazamento silencioso e inconsistência entre instâncias.

### Leitura adicional canônica

- **[HikariCP — About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)** e **[PostgreSQL Wiki — Number Of Database Connections](https://wiki.postgresql.org/wiki/Number_Of_Database_Connections)**. As duas fontes originais da fórmula de sizing, com a justificativa que raramente é reproduzida junto com o número.
- **[`ConcurrentBag.java`](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/util/ConcurrentBag.java)** — menos de 400 linhas, e a leitura mais rápida disponível sobre o custo real de emprestar uma conexão.
- **[PostgreSQL — `pg_stat_statements`](https://www.postgresql.org/docs/current/pgstatstatements.html)** e **[Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)**. Fonte primária dos nomes de coluna e dos rótulos de `BUFFERS` — confira aqui antes de copiar query de blog.
- **[PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)**. A seção sobre Serializable Snapshot Isolation explica por que a transação abortada pode ser a leitora.
- **[JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)** (JDK 24). O documento que torna obsoleta boa parte do material de 2023–2024 sobre virtual threads e pools JDBC.
- **[Hibernate ORM User Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html)**, seções sobre *Fetching*, *Batching* e `connection.handling_mode`. É onde os defaults que este módulo cita estão declarados.
- **Vlad Mihalcea — *High-Performance Java Persistence*, 2ª ed.** Tratamento sistemático de N+1, batching, geração de identificadores e travamento otimista, com medições.
- **Markus Winand — [*Use The Index, Luke*](https://use-the-index-luke.com/)**. Índices e planos de execução a partir de primeiros princípios, agnóstico de banco. O capítulo sobre paginação é a referência para a Seção 11.5.

---

## Changelog do módulo

Reescrita completa aplicando os 26 achados da auditoria de 2026-07-26 (`MODO = Auditar`, `JDK_BASELINE = 25`).

| # | Mudança | Por quê | Sev. original |
|---|---|---|---|
| 1 | §11.1 reescrita do zero: a explicação de "`ThreadLocal` pertence ao carrier" foi substituída pela mecânica real (razão numérica entre virtual threads e conexões), com armadilha explícita desmentindo a versão anterior | A afirmação era **falsa** em toda versão — `ThreadLocal` numa virtual thread é por virtual thread | 🔴 |
| 2 | Removidas as afirmações sobre `ScopedValue` no HikariCP 5.1+ e sobre `allowPoolSuspension` ser "necessário para VT" | Conferido contra o CHANGES do 5.1.0: nenhuma menção a virtual threads. `allowPoolSuspension` é suspensão via JMX. Itens 23 e 25 | 🔴 |
| 3 | Acrescentado callout `> **Específico de versão:**` com o **JEP 491 (JDK 24)** eliminando o pinning por `synchronized`, e `jdk.VirtualThreadPinned` no lugar de `-Djdk.tracePinnedThreads` (removida no 24) | Camada 10, anti-patterns 8 e 11; folclore itens 1 e 2 | 🔴 |
| 4 | §5.2: `avg_exec_time` → `mean_exec_time` nas três ocorrências, mais armadilha listando os nomes reais e a nota de que antes do PG 13 eram `total_time`/`mean_time` | A coluna não existe; a query abortava com `ERROR: column "avg_exec_time" does not exist`. Itens 23/27 | 🔴 |
| 5 | §3.2 refeita: fórmula de Erlang C completa e tabela recalculada (ρ=0,8 → 10 ms; 0,9 → 33 ms; 0,99 → 475 ms), mais as duas propriedades operacionais do M/M/c | Os exemplos anteriores erravam por 5–10× e não haviam sido calculados com a fórmula declarada logo acima. Item 26 | 🔴 |
| 6 | §7 e §8 (Caso 2): o "código corrigido" passou a usar **dois beans** com métodos `public`; acrescentada explicação de por que `protected` + `this` não funciona, e teste de rollback como forma de detectar | O código anterior chamava `@Transactional` via self-invocation: o proxy era ignorado e nenhuma transação era aberta | 🔴 |
| 7 | §7 reconstruída: `docker-compose.yaml`, `init.sql` com **exatamente 100 linhas PENDING**, `application.yaml` completo, entidades, três correções de N+1, dois beans transacionais, **previsão analítica prévia**, testes com `Statistics.getPrepareStatementCount()` e seis critérios de sucesso mensuráveis | Lab irreprodutível e internamente inconsistente: o dataset gerava ~25 mil linhas `PENDING` enquanto o texto assumia 100 | 🔴 |
| 8 | Removidos os blocos "Resultado com N+1 sob carga" e "Resultado após correção"; substituídos por previsão analítica rotulada e por asserções automatizadas | Tabelas de medição fabricadas apresentadas como resultado colhido (e com "83% mais rápido" onde eram 95,5%) | 🔴 / 🟡 |
| 9 | §8 rotulada como casos compostos e reestruturada em sintoma → hipótese → medição → causa raiz → solução → lição metodológica | Protocolo de Veracidade, Camada 8, regra 3 | 🔴 |
| 10 | §5.4: `Buffers: hit/miss` → `shared hit`/`read`, com armadilha explicando que `miss` não existe na saída | Item 27: procurar por "miss" devolve nada e o silêncio se lê como "sem I/O" | 🟡 |
| 11 | §2.1: `Class.forName` removido do ciclo, mantido como nota histórica com a versão (JDBC 4.0 / Java 6) | Ensinava um passo morto como parte do fluxo | 🟡 |
| 12 | §4.2: corrigida a mecânica de aquisição da conexão (`DELAYED_ACQUISITION_AND_HOLD`), com a consequência prática de reordenar operações — e por que isso não é solução robusta | O texto dizia que a conexão era presa na entrada do método; o detalhe decide se um HTTP call antes da primeira query segura conexão | 🟡 |
| 13 | Removido o "7 MB por conexão"; substituído por descrição qualitativa do custo (processo backend + `work_mem` por operação) | Folclore repetido sem fonte | 🟡 |
| 14 | §3.3: acrescentadas as duas fontes primárias (wiki do PostgreSQL e do HikariCP) e a armadilha de tratar a fórmula como alvo em vez de teto, com a nota de que o número é agregado entre instâncias | Camada 8, regra 6 | 🟡 |
| 15 | §4.4 e §9 (anti-pattern 5) refeitos: `hibernate.jdbc.batch_size` no mesmo bloco do `flush/clear`, com a distinção explícita entre os dois mecanismos e a armadilha de `GenerationType.IDENTITY` impedir batching | O código "correto" anterior não configurava `batch_size` e portanto não fazia batching nenhum | 🟡 |
| 16 | §1: o ranking de causas foi convertido em descrição de padrões, sem alegação de frequência | Ranking empírico apresentado como fato, sem fonte | 🟡 |
| 17 | Gabaritos acrescentados em `<details>` para os 11 exercícios, com a conta desenvolvida nos numéricos e código completo nos de implementação | Camada 6, §12 | 🟡 |
| 18 | Callouts da Camada 9 aplicados ao módulo inteiro | Ausência total de callouts | 🟡 |
| 19 | Baseline declarado no cabeçalho; toda default do HikariCP com versão (`connectionTimeout` 30 s, `maxLifetime` 30 min, `keepaliveTime` 0, `leakDetectionThreshold` 0/mín. 2 s) | Camada 8, regra 5 | 🟡 |
| 20 | §14 ganhou "Leitura adicional canônica" com 8 fontes primárias e URLs estáveis | O módulo não citava nenhuma fonte | 🟡 |
| 21 | Notação `R_db` do Caso 1 uniformizada em `W`; `keepaliveTime` definido onde é citado | Consistência de símbolos | 🟢 |
| 22 | §9 (anti-pattern 4) reescrito com defaults versionados e a regra `keepalive < maxLifetime < menor timeout de rede` | "Versões antigas = ilimitado" era vago | 🟢 |
| 23 | Blocos de pseudo-texto convertidos em prosa e tabelas; linguagem declarada em todas as cercas | Camada 9 e Anexo A | 🟢 |
| 24 | §6.1, §6.3, §11.2 e §11.5 **preservados** em substância, com acréscimos: ordem de correção justificada, teste de contagem de statements, limitações de read replica, `Slice` vs. `Page` | Eram o melhor material do módulo original | — |

Acréscimos que não vieram de achado, incluídos por lacuna detectada durante a reescrita: a divergência de defaults de isolamento entre PostgreSQL e MySQL (§2.3); o mapeamento estado→evento de JFR com os limiares de 10/20 ms (§5.5); a armadilha de `spring.jpa.open-in-view` (§7); a de `JOIN FETCH` com paginação (§7); e o anti-pattern 6 (aumentar o pool como primeira resposta).
