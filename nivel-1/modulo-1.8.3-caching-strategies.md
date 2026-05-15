# Módulo 1.8.3 — Estratégias de Cache: Caffeine, Redis e Near-Cache

> **Pré-requisitos:** módulos 1.1.3 (Little's Law), 1.8.2 (Connection Pools e DB)
> **Tempo estimado:** 4 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

### Cache como multiplicador de throughput

Um serviço de catálogo de produtos tinha p99 de 450ms, causado inteiramente por queries ao PostgreSQL. O banco estava corretamente indexado, as queries eram ótimas — não havia nada a otimizar na camada de banco. O problema: **70% das requisições eram para os mesmos 200 produtos mais populares**, e cada requisição fazia um round-trip de 40ms ao banco.

Com um cache in-process (Caffeine) de 1.000 entradas e TTL de 5 minutos, os resultados após 30 minutos de warm-up:

- p99 caiu de 450ms para 8ms para os 70% de cache hits
- Banco viu sua carga cair de 2.000 queries/s para 600 queries/s (70% de redução)
- CPU do banco caiu 65%
- Custo de infra do banco: possível downsize de instância

Nenhuma mudança de código de lógica de negócio. Nenhuma mudança de índice. Apenas uma camada de cache bem dimensionada.

### Por que cache mal implementado é mais perigoso que sem cache

Cache introduz estado duplicado. Dois sistemas — cache e banco — passam a ter versões do mesmo dado. Manter esses sistemas coerentes é o problema que é "uma das duas coisas difíceis em ciência da computação" (Phil Karlton: naming things e cache invalidation).

Os modos de falha de cache são especialmente insidiosos:

- **Cache stampede:** todos os clientes batem no banco simultaneamente quando uma chave popular expira — pode derrubar o banco com 50–100× a carga normal
- **Stale data:** usuário vê dado desatualizado, pensa que o sistema está errado, abre ticket de suporte
- **Silent memory leak:** cache sem limite de tamanho cresce gradualmente até OOM
- **Inconsistência multi-instância:** 5 instâncias têm 5 versões diferentes do mesmo dado no L1

### Sintomas de cache mal configurado

- GC pause frequency alta → cache grande demais gerando pressão no Old Gen
- Bimodalidade no histograma de latência: p50=2ms, p99=450ms → hit vs. miss sem tratamento de miss
- Redis `keyspace_misses` crescente → TTL muito curto ou dataset maior que o esperado
- `hikaricp.connections.pending` aparece em horários específicos → cache stampede em expirações sincronizadas
- Logs de "cache.load failed" frequentes → loader sem tratamento de erro cacheando falhas

---

## 2. Fundamentos Conceituais

### 2.1 Terminologia fundamental

**Cache hit:** requisição encontra o dado no cache. Custo = latência do cache (sub-ms para in-process, 1–5ms para Redis).

**Cache miss:** dado não está no cache. Custo = latência do cache (verificação) + latência da fonte (banco, API) + latência de escrita no cache.

**Hit rate:** `hits / (hits + misses)`. A métrica mais importante de cache. Abaixo de 80%: questionável se o cache compensa. Acima de 95%: excelente.

**Cold cache:** cache vazio ou recém-iniciado. Todos os requests são misses. O sistema precisa de **warm-up** para atingir hit rate estável.

**Working set:** conjunto de chaves que são acessadas ativamente em um dado período de tempo. Se o cache comporta o working set inteiro, hit rate ≈ 100%. Se o cache é menor que o working set, hit rate é determinado pela distribuição de acessos.

### 2.2 Padrões de acesso a cache

**Cache-aside (lazy loading):** aplicação verifica o cache. Se miss: busca da fonte, armazena no cache, retorna. Se hit: retorna do cache. Aplicação controla explicitamente o que cachear.

**Read-through:** cache intercepta leituras automaticamente. Se miss: cache busca da fonte, armazena, retorna. Aplicação nunca toca a fonte diretamente. Implementado por Caffeine `LoadingCache`.

**Write-through:** escrita sempre vai ao cache E à fonte simultaneamente. Cache sempre está atualizado. Custo: latência de escrita inclui sempre a fonte.

**Write-behind (write-back):** escrita vai ao cache imediatamente; a persistência na fonte é assíncrona e atrasada. Latência de escrita baixa, mas risco de perda de dados se o processo morrer antes do flush.

**Refresh-ahead:** cache renova entradas populares antes de expirar, em background. Nunca há miss para dados quentes.

### 2.3 Políticas de eviction

**LRU (Least Recently Used):** remove o item acessado há mais tempo. Simples, mas vulnerável a cache pollution: um scan de todos os produtos (acesso único a muitas chaves) expulsa dados quentes.

**LFU (Least Frequently Used):** remove o item acessado com menor frequência. Mais preciso, mas acumulação histórica pode manter dados que eram populares no passado mas não são mais.

**Window TinyLFU (Caffeine):** híbrido que combina frequência com recência via CountMinSketch probabilístico. Resistente a scan pollution, adaptativo a mudanças de popularidade. Estado da arte para caches in-process em 2024.

**TTL (Time-to-Live):** expiração por tempo, independente de frequência de acesso. Garante freshness mas causa stampedes se TTL sincronizado entre muitas chaves.

### 2.4 Invalidação de cache — os 3 modos

```
1. TTL: dado expira automaticamente após tempo definido
   Pro: simples, zero código de invalidação
   Con: janela de inconsistência = TTL; stampede em expirações simultâneas

2. Explicit invalidation: código de escrita invalida/atualiza o cache
   Pro: consistência imediata após escrita
   Con: coupling entre código de leitura e escrita; erros de invalidação causam stale

3. Event-based: evento (Kafka, Redis pub-sub) notifica instâncias para invalidar
   Pro: consistência eventual rápida (< 1s) sem coupling direto
   Con: complexidade operacional; falha de evento = inconsistência
```

---

## 3. Base Teórica

### 3.1 Modelo de latência efetiva com cache

```
T_efetivo = h × T_cache + (1-h) × (T_cache + T_fonte)

Onde:
  h = hit rate (0.0 a 1.0)
  T_cache = latência de verificação do cache
  T_fonte = latência de busca na fonte (banco, API)

Simplificando (T_cache << T_fonte):
  T_efetivo ≈ h × T_cache + (1-h) × T_fonte

Exemplo:
  T_cache = 0.1ms (Caffeine in-process)
  T_fonte = 50ms (PostgreSQL query)
  
  h = 0.50: T_efetivo = 0.5×0.1 + 0.5×50 = 25ms     ← modesto
  h = 0.80: T_efetivo = 0.8×0.1 + 0.2×50 = 10.1ms   ← bom
  h = 0.95: T_efetivo = 0.95×0.1 + 0.05×50 = 2.6ms  ← excelente
  h = 0.99: T_efetivo = 0.99×0.1 + 0.01×50 = 0.6ms  ← quase igual ao cache

Throughput ganho com cache (baseado em T_efetivo):
  Sem cache: 1/50ms = 20 req/s por thread
  Com h=0.95: 1/2.6ms = 385 req/s por thread → 19× mais
```

### 3.2 Lei de Zipf e distribuição de acessos

Em sistemas reais, a distribuição de acessos segue aproximadamente a Lei de Zipf: a k-ésima chave mais popular é acessada com frequência proporcional a 1/k.

```
Consequência prática (distribuição de Pareto):
  Top 20% das chaves = ~80% dos acessos (regra 80/20)
  Top 10% das chaves = ~65% dos acessos
  Top 1%  das chaves = ~35% dos acessos

Implicação para sizing de cache:
  Total de produtos: 1.000.000
  Para h=0.80: cache com apenas 200.000 (20%) das chaves
  Para h=0.65: cache com apenas 100.000 (10%) das chaves
  Para h=0.35: cache com apenas 10.000 (1%) das chaves!

  Na prática: small cache, big hit rate — desde que as chaves certas estejam cacheadas
  TinyLFU do Caffeine é projetado exatamente para identificar e manter as chaves quentes
```

### 3.3 Custo de miss vs. hit — análise de valor

```
Custo de adicionar cache a um endpoint:
  + Memória extra: maximumSize × tamanho_médio_do_objeto
  + Complexidade: invalidação, TTL, warm-up
  + Risco: stale data, stampede, inconsistência multi-instância
  
  - Latência por request: T_fonte × miss_rate
  - Carga no banco: λ × miss_rate queries/s (ao invés de λ)
  - Throughput do serviço: aumenta em 1/miss_rate
  
  Breakeven: cache vale a pena quando:
    (hit_rate × T_fonte) > (memória × custo_memória + complexidade_operacional)
    
  Na prática: h > 0.70 com T_fonte > 10ms → cache quase sempre compensa
              h < 0.30 com T_fonte < 5ms  → cache provavelmente não compensa
```

### 3.4 Probabilistic Early Expiration (PER) — fórmula matemática

Para evitar stampede sem locking, a técnica PER inicia o refresh antes da expiração:

```
P(refresh agora) = exp(-β × (T_expiration - T_now) / T_load_time)

Onde:
  β = parâmetro de "agressividade" do early refresh (tipicamente 1.0)
  T_expiration = timestamp de expiração da entrada
  T_now = timestamp atual
  T_load_time = tempo médio de recarga da fonte

Comportamento:
  Quando T_now << T_expiration: P ≈ 0 (muito antes de expirar → não refresha)
  Quando T_now ≈ T_expiration: P cresce exponencialmente → alta chance de refresh early
  Quando T_load_time alto: começa a refreshar mais cedo

Exemplo:
  TTL=60s, T_load=2s, β=1.0, faltam 3s para expirar:
  P = exp(-1.0 × 3 / 2) = exp(-1.5) ≈ 0.22 = 22% de chance de refresh
  
  Com 100 requests simultâneos neste momento:
  Em média 22 deles disparam refresh — mas apenas o PRIMEIRO atualiza o cache
  Os outros 21 chegam ao cache já atualizado → zero stampede
```

---

## 4. Funcionamento na JVM

### 4.1 Spring @Cacheable — mecanismo AOP

```java
// Quando você escreve:
@Service
public class ProductService {
    @Cacheable(value = "products", key = "#id")
    public ProductDto findById(Long id) {
        return repository.findById(id).map(mapper::toDto).orElseThrow();
    }
}

// Spring gera (via CGLIB) um proxy que intercepta a chamada:
class ProductService$$SpringCGLIB$$0 extends ProductService {
    @Override
    public ProductDto findById(Long id) {
        // 1. Calcular a cache key: "products::1" (SpEL: "#id")
        Object cacheKey = SimpleKeyGenerator.generateKey(id);
        
        // 2. Verificar no cache:
        Cache cache = cacheManager.getCache("products");
        Cache.ValueWrapper cached = cache.get(cacheKey);
        
        // 3. Cache hit: retorna sem chamar o método real
        if (cached != null) return (ProductDto) cached.get();
        
        // 4. Cache miss: chama o método real
        ProductDto result = super.findById(id);
        
        // 5. Armazena no cache e retorna
        cache.put(cacheKey, result);
        return result;
    }
}

// IMPLICAÇÃO CRÍTICA: @Cacheable não funciona em chamadas internas!
// this.findById(id) dentro da mesma classe → bypassa o proxy → sem cache
// Deve ser chamado de fora da classe ou via self-injection (@Autowired)
```

### 4.2 GC impact de caches grandes

Objetos no cache Caffeine são objetos Java normais no heap. Para caches grandes, o impacto no GC é significativo:

```
Cache com 100.000 objetos de 1KB = 100MB no heap

Impacto no G1GC:
  - 100MB de objetos long-lived no Old Gen
  - Cada Mixed GC precisa varrer e marcar esses 100MB
  - Mixed GC mais longa (mais objetos para marcar)
  - Se cache cresce continuamente: Old Gen satura → Full GC

Monitorar via JFR:
  jcmd <pid> JFR.start name=cache_gc settings=default duration=10m
  
  Buscar em JMC: "Heap Summary" — Old Gen growing?
  Ou: -Xlog:gc* | grep "Old:" para ver Old Gen após cada GC

Threshold crítico: se Old Gen cresce > 10MB/min consistentemente → cache ou leak

Mitigação:
  1. Reduzir maximumSize
  2. Reduzir TTL (objetos expiram mais rápido, liberando Old Gen)
  3. Usar off-heap (ver Deep Dive)
```

### 4.3 Caffeine AsyncLoadingCache — pattern assíncrono

```java
// LoadingCache (síncrono): bloqueia a thread chamadora durante o miss
LoadingCache<Long, ProductDto> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .build(id -> repository.findById(id).map(mapper::toDto).orElseThrow());

// Problema: durante miss, a thread fica bloqueada até o DB responder
// Com Virtual Threads isso é aceitável, mas com platform threads prende o thread

// AsyncLoadingCache (assíncrono): retorna CompletableFuture imediatamente
AsyncLoadingCache<Long, ProductDto> asyncCache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .buildAsync(id -> CompletableFuture.supplyAsync(
        () -> repository.findById(id).map(mapper::toDto).orElseThrow(),
        dbExecutor  // pool dedicado para I/O de banco
    ));

// Uso:
CompletableFuture<ProductDto> future = asyncCache.get(productId);
// Thread não é bloqueada — pode processar outros requests enquanto aguarda o DB

// Refreshing: Caffeine pode renovar a entrada em background sem bloquear:
Caffeine.newBuilder()
    .refreshAfterWrite(Duration.ofMinutes(4))  // renova após 4min (antes do TTL de 5min)
    .expireAfterWrite(Duration.ofMinutes(5))
    .buildAsync(this::loadFromDb);
// refreshAfterWrite: quando chave é acessada após 4min, retorna valor atual (não bloqueando)
// E dispara refresh assíncrono. Nunca há miss para chaves quentes!
```

### 4.4 Redis e serialização Java

```java
// Spring Data Redis usa Jackson2JsonRedisSerializer por default:
@Configuration
public class RedisConfig {
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        
        // JSON serialization (human-readable, interoperável):
        Jackson2JsonRedisSerializer<Object> serializer = 
            new Jackson2JsonRedisSerializer<>(Object.class);
        template.setValueSerializer(serializer);
        template.setHashValueSerializer(serializer);
        
        // Key serialization (String puro):
        template.setKeySerializer(new StringRedisSerializer());
        return template;
    }
}

// Custo de serialização para cache:
// Jackson (JSON): ~0.5–2ms para objetos complexos, legível, interoperável
// Kryo: ~0.05–0.2ms, binário, mais rápido mas não interoperável com não-Java
// JDK Serialization: lento e frágil — EVITAR em Redis

// Para Redis com Spring Cache + Jackson:
// @Bean CacheManager com RedisCacheConfiguration usando Jackson serializer
```

### 4.5 SoftReference e WeakReference — cache "gratuito" do GC

```java
// SoftReference: GC coleta apenas quando heap está sob pressão
// Útil para caches que cedem memória sob pressão (mas sem controle de tamanho)
Map<Long, SoftReference<ProductDto>> softCache = new ConcurrentHashMap<>();

ProductDto product = Optional.ofNullable(softCache.get(id))
    .map(SoftReference::get)
    .orElseGet(() -> {
        ProductDto fresh = repository.load(id);
        softCache.put(id, new SoftReference<>(fresh));
        return fresh;
    });

// PROBLEMA: SoftReferences não têm eviction por tamanho, TTL, ou LFU
// O GC decide quando coletar — imprevisível para performance
// NUNCA usar SoftReference como substituto de cache real (Caffeine)
// Use apenas como "second chance" ou para caches de menor criticidade
```

---

## 5. Ferramentas e Instrumentação

### 5.1 Caffeine statistics — métricas completas

```java
Cache<Long, ProductDto> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .recordStats()  // OBRIGATÓRIO para métricas
    .build();

// Registrar no Micrometer para exposição em Prometheus/Grafana:
CaffeineCacheMetrics.monitor(meterRegistry, cache, "products");

// Métricas expostas:
// cache.gets{cache="products",result="hit"}    ← total de hits
// cache.gets{cache="products",result="miss"}   ← total de misses
// cache.size{cache="products"}                 ← tamanho atual
// cache.evictions{cache="products"}            ← total de evictions
// cache.loads{cache="products",result="success"} ← loads bem-sucedidos
// cache.load.duration{cache="products"}        ← tempo médio de load (miss penalty)

// Leitura direta para debugging:
CacheStats stats = cache.stats();
double hitRate = stats.hitRate();         // ex: 0.87 = 87%
double missRate = stats.missRate();       // ex: 0.13 = 13%
long evictions = stats.evictionCount();  // evictions desde criação
double avgLoadMs = stats.averageLoadPenalty() / 1_000_000.0; // ms

System.out.printf("Products cache: hit=%.1f%%, miss=%.1f%%, evictions=%d, avgLoad=%.2fms%n",
    hitRate * 100, missRate * 100, evictions, avgLoadMs);
```

### 5.2 Redis — monitoramento de saúde

```bash
# Informações de performance:
redis-cli info stats | grep -E "keyspace_hits|keyspace_misses|evicted_keys|expired_keys"
# keyspace_hits: 8.500.000
# keyspace_misses: 950.000
# hit_rate = 8.5M / (8.5M + 0.95M) = 89.9%  ← aceitável, mas pode melhorar

# Memória:
redis-cli info memory | grep -E "used_memory_human|maxmemory_human|mem_fragmentation_ratio"
# used_memory_human: 2.50G
# maxmemory_human: 4.00G  ← 62.5% utilizado — ok
# mem_fragmentation_ratio: 1.12  ← < 1.5: saudável (> 1.5: fragmentação alta)

# Latência percentis:
redis-cli --latency-history -i 5  # mede a cada 5 segundos

# Comandos mais lentos recentes:
redis-cli slowlog get 10   # top 10 comandos mais lentos
redis-cli slowlog reset    # resetar log

# Keyspace (distribuição de chaves):
redis-cli info keyspace
# db0:keys=1847293,expires=1843102,avg_ttl=287650ms

# Monitorar em tempo real (CUIDADO: alto overhead em produção):
redis-cli monitor  # mostra todos os comandos — usar apenas em dev/debug curto
```

### 5.3 Spring Boot Actuator — cache metrics automáticos

```yaml
# application.yml:
management:
  endpoints:
    web:
      exposure:
        include: caches, metrics, health
  metrics:
    cache:
      caffeine:
        enabled: true
```

```bash
# Endpoint de cache:
curl http://localhost:8080/actuator/caches
# {"cacheManagers":{"caffeineCacheManager":{"caches":{"products":{"target":"com.github.benmanes.caffeine..."}}}}}

# Métricas específicas:
curl "http://localhost:8080/actuator/metrics/cache.gets?tag=cache:products&tag=result:hit"
# {"name":"cache.gets","measurements":[{"statistic":"COUNT","value":84712.0}]}
```

### 5.4 Overhead das ferramentas

| Ferramenta | Overhead | Recomendação |
|------------|----------|-------------|
| `cache.recordStats()` | ~3–5% CPU (Caffeine) | Produção com monitoramento ativo |
| Micrometer CaffeineCacheMetrics | < 1% | Produção — padrão |
| Redis `INFO stats` | Zero (read-only) | Monitoramento contínuo |
| Redis `SLOWLOG GET` | Zero (buffer circular) | Diagnóstico periódico |
| Redis `MONITOR` | 30–50% overhead no Redis | APENAS dev/debug curto |

---

## 6. Metodologia Prática

### 6.1 Decisão de caching — fluxo

```
1. IDENTIFICAR endpoint candidato:
   hit rate projetado > 70%?  ← via análise de log de acesso por chave
   latência de miss (fonte) > 10ms?
   Se SIM para ambos → cache vale a pena

2. ESCOLHER camada:
   Dados consistentes entre instâncias necessários?
   └─ Sim → Redis (L2) obrigatório
   └─ Não → Caffeine (L1) suficiente
   
   Dados < 100MB e instância única ou consistência eventual ok?
   └─ Caffeine sozinho
   
   Dados > 100MB ou múltiplas instâncias com consistência:
   └─ Near-cache: Caffeine L1 (30s TTL) + Redis L2 (5min TTL)

3. DEFINIR TTL:
   Quanto tempo o negócio tolera ver dado desatualizado?
   Con que frequência o dado muda?
   TTL = min(tolerância_negócio, 10× frequência_de_mudança)

4. DIMENSIONAR:
   Identificar working set (top N chaves = 80% dos acessos)
   maximumSize ≥ working set size
   Mas ≤ 20–30% do heap disponível

5. IMPLEMENTAR com safe defaults:
   - maximumSize definido (NUNCA ilimitado)
   - TTL definido (NUNCA infinito sem invalidação explícita)
   - recordStats() ativo
   - Cachear DTOs imutáveis, não entidades JPA

6. VALIDAR:
   hit rate ≥ meta após 15min de warm-up
   GC Old Gen não cresce com cache ativo
   p99 com hit ≈ T_cache, p99 sem hit ≈ T_fonte (bimodalidade esperada e controlada)
```

### 6.2 Prevenção de cache stampede — processo

```
Para cada cache com TTL e carga > 10 req/s na chave mais popular:

1. Adicionar jitter ao TTL:
   TTL_real = TTL_base + random(0, TTL_base × 0.2)
   Ex: TTL=300s → TTL_real ∈ [300, 360]s

2. Implementar singleflight (para miss < 1s):
   Map<Key, CompletableFuture<V>> inFlight = new ConcurrentHashMap<>();
   
   V getOrLoad(Key key) {
     CompletableFuture<V> future = inFlight.computeIfAbsent(key,
       k -> CompletableFuture.supplyAsync(() -> loadFromSource(k))
              .whenComplete((v, ex) -> inFlight.remove(k)));
     return future.join();  // múltiplos misses → compartilham 1 CompletableFuture
   }

3. Para dados críticos com TTL longo: refreshAfterWrite no Caffeine
   (renova em background sem miss observável)

4. Para Redis com muitas chaves expiram juntas (deploy flush):
   Não usar flushall — invalidar incrementalmente
   Script de invalidação com SCAN: 
     redis-cli --scan --pattern "products:*" | xargs redis-cli del
     (processa N chaves por vez, não todas de uma vez)
```

---

## 7. Hands-on / Laboratório

### Cenário

Um serviço de e-commerce tem um endpoint `/api/products/{id}` que busca produtos do banco. Os dados mostram que 1.000 produtos são responsáveis por 85% das requisições. A latência do banco é de 45ms. O requisito de negócio é: dados podem ficar desatualizados por no máximo 5 minutos.

### ❌ Código com problema 1: cache sem limite e com entidade JPA

```java
package com.example.cache;

import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.Cache;

@Service
public class ProductServiceBad {

    // PROBLEMA 1: sem maximumSize → OOM eventual
    private final Cache<Long, Product> productCache = Caffeine.newBuilder()
        .build();  // sem tamanho máximo!

    // PROBLEMA 2: sem TTL → dado nunca expira
    // PROBLEMA 3: sem recordStats() → sem visibilidade

    private final ProductRepository repository;

    public Product getProduct(Long id) {
        return productCache.get(id, repository::findById);
        // PROBLEMA 4: cacheia entidade JPA — objeto mutável!
        // Se alguém chamar product.setPrice(newPrice), o cache fica corrompido
    }

    public void updateProduct(Long id, BigDecimal newPrice) {
        Product p = repository.findById(id);
        p.setPrice(newPrice);
        repository.save(p);
        // PROBLEMA 5: sem invalidação do cache!
        // Cache continua retornando preço antigo até OOM
    }
}

// Resultado após 24h em produção com 500k produtos diferentes acessados:
// Heap: 4GB preenchido com entidades JPA
// GC: Full GC a cada 10 minutos, 5-8s de STW
// Preços errados sendo retornados por tempo indeterminado
```

### ❌ Código com problema 2: cache stampede não prevenido

```java
@Service
public class PriceServiceBad {

    // Cache com TTL fixo sem jitter:
    private final Cache<Long, PriceDto> priceCache = Caffeine.newBuilder()
        .maximumSize(5_000)
        .expireAfterWrite(Duration.ofSeconds(60))  // TTL FIXO — todos expiram juntos!
        .build();

    public PriceDto getPrice(Long productId) {
        return priceCache.get(productId, id -> {
            // Sem proteção: 1000 threads podem executar isto simultaneamente
            return priceRepository.findCurrentPrice(id)
                .map(PriceDto::from)
                .orElseThrow();
        });
        // Se 5000 chaves expiram ao mesmo tempo (deploy = flushAll):
        // 5000 × concorrência = potencialmente 50.000 queries ao banco em <1s
    }
}
```

### ✅ Código corrigido — cache completo e seguro

```java
package com.example.cache;

import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.LoadingCache;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.binder.cache.CaffeineCacheMetrics;

@Service
public class ProductServiceGood {

    // Cache de DTOs imutáveis (não entidades JPA):
    private final LoadingCache<Long, ProductDto> productCache;

    public ProductServiceGood(ProductRepository repository,
                               MeterRegistry meterRegistry) {

        // Correto: maximumSize + expireAfterWrite + TTL jitter + recordStats
        this.productCache = Caffeine.newBuilder()
            .maximumSize(5_000)                          // limite explícito
            // TTL com jitter embutido via expiry personalizado:
            .expireAfter(new Expiry<Long, ProductDto>() {
                final Duration base = Duration.ofMinutes(5);
                final int jitterMs = 60_000;  // ±60s de jitter

                @Override
                public long expireAfterCreate(Long key, ProductDto value, long currentTime) {
                    long jitter = ThreadLocalRandom.current().nextLong(jitterMs * 2) - jitterMs;
                    return TimeUnit.MILLISECONDS.toNanos(base.toMillis() + jitter);
                }
                @Override
                public long expireAfterUpdate(Long key, ProductDto value, long currentTime, long currentDuration) {
                    return currentDuration; // mantém expiração original em updates
                }
                @Override
                public long expireAfterRead(Long key, ProductDto value, long currentTime, long currentDuration) {
                    return currentDuration;
                }
            })
            .refreshAfterWrite(Duration.ofMinutes(4))    // renova em background antes de expirar
            .recordStats()                                // métricas obrigatórias
            .build(id -> repository.findById(id)
                .map(ProductDto::from)
                .orElseThrow(() -> new ProductNotFoundException(id)));
        //          ↑ DTO imutável — não a entidade JPA

        // Registrar métricas no Micrometer:
        CaffeineCacheMetrics.monitor(meterRegistry, productCache, "products");
    }

    public ProductDto getProduct(Long id) {
        return productCache.get(id);
        // refreshAfterWrite: se passou de 4min, retorna valor atual E refresha em background
        // Nunca há miss observável para chaves quentes → sem stampede
    }

    public void updateProduct(Long id, UpdateProductRequest req) {
        // 1. Atualizar no banco:
        Product entity = repository.findById(id).orElseThrow();
        entity.setPrice(req.price());
        entity.setName(req.name());
        repository.save(entity);

        // 2. Invalidar cache explicitamente após escrita:
        productCache.invalidate(id);
        // Próxima leitura buscará do banco (cache miss controlado)
        // Alternativa: productCache.put(id, ProductDto.from(entity)) → atualiza sem miss
    }
}

// ProductDto — imutável (record Java 16+):
public record ProductDto(Long id, String name, BigDecimal price, String category) {
    public static ProductDto from(Product entity) {
        return new ProductDto(entity.getId(), entity.getName(),
                              entity.getPrice(), entity.getCategory());
    }
}
```

### ✅ Near-cache (Caffeine L1 + Redis L2) para cenários multi-instância

```java
@Service
public class NearCacheProductService {

    // L1: Caffeine in-process (30s TTL) — zero latência de rede
    private final Cache<Long, ProductDto> localCache = Caffeine.newBuilder()
        .maximumSize(2_000)
        .expireAfterWrite(Duration.ofSeconds(30))
        .recordStats()
        .build();

    // L2: Redis (5min TTL) — compartilhado entre instâncias
    private final RedisTemplate<String, ProductDto> redisTemplate;
    private final ProductRepository repository;
    private static final Duration REDIS_TTL = Duration.ofMinutes(5);

    public ProductDto getProduct(Long id) {
        // 1. Tentar L1:
        ProductDto dto = localCache.getIfPresent(id);
        if (dto != null) return dto;  // L1 hit: sub-ms

        // 2. Tentar L2 (Redis):
        String redisKey = "product:" + id;
        dto = redisTemplate.opsForValue().get(redisKey);
        if (dto != null) {
            localCache.put(id, dto);  // promover ao L1
            return dto;              // L2 hit: 1-3ms
        }

        // 3. Buscar no banco (DB):
        dto = repository.findById(id)
            .map(ProductDto::from)
            .orElseThrow();

        // Armazenar em ambas as camadas:
        redisTemplate.opsForValue().set(redisKey, dto, REDIS_TTL);
        localCache.put(id, dto);

        return dto;  // DB hit: 40-50ms
    }

    public void updateProduct(Long id, UpdateProductRequest req) {
        // ... salva no banco ...

        // Invalidar AMBAS as camadas:
        localCache.invalidate(id);
        redisTemplate.delete("product:" + id);

        // Para invalidar L1 das OUTRAS instâncias: Redis pub-sub
        redisTemplate.convertAndSend("cache:invalidation", "product:" + id);
        // Cada instância subscreve o canal e invalida localmente
    }
}

// Subscriber para invalidação cross-instância:
// (@RedisMessageMapping não existe em Spring Data Redis — usar MessageListener)
@Component
public class CacheInvalidationListener implements MessageListener {
    private final Cache<Long, ProductDto> localCache;

    public CacheInvalidationListener(Cache<Long, ProductDto> localCache) {
        this.localCache = localCache;
    }

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String msg = new String(message.getBody());
        if (msg.startsWith("product:")) {
            Long id = Long.parseLong(msg.substring("product:".length()));
            localCache.invalidate(id);
        }
    }
}
// Registrar no RedisMessageListenerContainer:
// container.addMessageListener(listener, new PatternTopic("cache:invalidation"));
```

### Análise comparativa

| Aspecto | Sem cache | Caffeine simples (❌) | Caffeine correto (✅) | Near-cache (✅) |
|---------|-----------|----------------------|----------------------|----------------|
| Latência p50 | 45ms | <1ms (mas OOM) | <1ms | <1ms (L1) |
| Hit rate | 0% | ~85% (mas sem limite) | ~85% | ~97% (L1+L2) |
| GC impact | Mínimo | Severo (OOM) | Leve (bounded) | Leve |
| Consistência multi-instância | Perfeita | N/A (problema) | Eventual (TTL) | Eventual (<30s) |
| Correção de stale data | N/A | Nunca (sem TTL) | Em 4–6min | Em 0–5min (pub-sub) |
| Segurança para produção | Sim | Não | Sim | Sim |

---

## 8. Casos Reais

### Caso 1: Cache stampede no Black Friday — banco derrubado por TTL sincronizado

**Problema:** E-commerce com 50.000 produtos no cache Redis com TTL=3600s. Um deploy às 22h do dia anterior ao Black Friday executou `FLUSHALL` no Redis (procedimento padrão do pipeline de deploy para garantir cache limpo). Às 22h01, 50.000 chaves precisaram ser recarregadas simultaneamente.

**Sintomas:**
- CPU do banco: de 15% para 98% em 30 segundos
- `hikaricp.connections.pending`: 180 threads esperando (pool de 20)
- `ConnectionTimeoutException` em cascata: error rate de 0% para 47%
- p99 de 180ms para 30s (timeout dos requests)
- Duração do incidente: 4 minutos (até o cache esquentar novamente)

**Diagnóstico:**
```bash
# Redis logo após o deploy:
redis-cli info stats | grep keyspace
# keyspace_hits: 0
# keyspace_misses: 847.293  ← 847k misses em 30 segundos!

# PostgreSQL durante o pico:
SELECT count(*) FROM pg_stat_activity WHERE state = 'active';
# 847 conexões ativas simultâneas (pool estava saturado com fila de 180)
```

**Root cause:** `FLUSHALL` no Redis causou cold cache simultâneo em todas as instâncias. Com 50.000 produtos e 100 req/s, cada produto era solicitado aproximadamente 2 vezes por segundo. 50.000 produtos × 2 req/s = 100.000 queries ao banco em 1 segundo — 5.000× a capacidade normal do banco.

**Solução:**
```python
# Script de deploy: ao invés de FLUSHALL, usar expiração gradual com SCAN
import redis
r = redis.Redis()
cursor = 0
batch_size = 100

while True:
    cursor, keys = r.scan(cursor, match="products:*", count=batch_size)
    if keys:
        # Redefine TTL com jitter: distribui expiração ao longo de 1 hora
        for key in keys:
            jitter = random.randint(0, 3600)
            r.expire(key, 3600 + jitter)
    if cursor == 0:
        break  # scan completo
```

```java
// Na aplicação: TTL jitter para prevenir expirações sincronizadas
private Duration computeTtl() {
    long base = 3600;
    long jitter = ThreadLocalRandom.current().nextLong(600);  // ±10min
    return Duration.ofSeconds(base + jitter);
}
```

**Impacto:** Após implementação: próximo deploy não causou nenhum pico. Hit rate durante deploy: caiu de 95% para 87% gradualmente ao longo de 10 minutos (distribuído), nunca para 0%.

---

### Caso 2: Near-cache causando inconsistência crítica de preço

**Problema:** Sistema de e-commerce usou near-cache (Caffeine L1 5min TTL + Redis L2 30min TTL) para catálogo de produtos. Durante promoção relâmpago de 10 minutos, preços foram atualizados no banco e no Redis, mas as 8 instâncias da aplicação continuaram servindo preços antigos do L1 por até 5 minutos.

**Sintomas:**
- Clientes vendo preços diferentes dependendo de qual instância respondia
- Compras sendo processadas com preços incorretos (3 clientes compraram com preço alto em promoção)
- Suporte recebendo reclamações: "o preço mudou entre o produto e o checkout"
- Cache hit rate: 98% (funcionando perfeitamente — mas com dados errados)

**Diagnóstico:**
```bash
# Redis mostrava o preço CORRETO (atualizado):
redis-cli get "product:12345"
# {"id":12345,"price":89.90,"name":"Produto X"}  ← preço correto: R$89.90

# Mas a aplicação retornava o preço antigo do L1:
# curl http://app-instance-3/api/products/12345
# {"id":12345,"price":149.90,...}  ← preço L1 desatualizado: R$149.90

# L1 TTL restante: configurado para 5min
# O Redis foi atualizado, mas o L1 não foi invalidado
```

**Root cause:** O serviço de atualização de preços atualizava apenas o banco e o Redis. Não havia mecanismo de invalidação do L1 em cada instância. As 8 instâncias continuaram servindo o L1 por até o TTL de 5 minutos após a atualização do Redis.

**Solução:**
```java
// Invalidação cross-instância via Redis pub-sub:
@Service
public class PriceUpdateService {

    private final RedisTemplate<String, String> redisTemplate;
    private final Cache<Long, ProductDto> localCache;

    @Transactional
    public void updatePrice(Long productId, BigDecimal newPrice) {
        // 1. Banco
        productRepository.updatePrice(productId, newPrice);
        
        // 2. Redis (L2)
        String key = "product:" + productId;
        ProductDto updated = buildUpdatedDto(productId, newPrice);
        redisTemplate.opsForValue().set(key, updated, Duration.ofMinutes(30));
        
        // 3. Invalidar L1 em TODAS as instâncias via pub-sub
        redisTemplate.convertAndSend("product:invalidation", productId.toString());
        // Cada instância recebe e invalida seu L1 imediatamente
    }
}

@Component
class ProductCacheInvalidationSubscriber implements MessageListener {
    @Autowired Cache<Long, ProductDto> localCache;

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String productIdStr = new String(message.getBody());
        localCache.invalidate(Long.valueOf(productIdStr));
        // L1 invalidado em < 1ms após receber o pub-sub
    }
}
// Registrar: container.addMessageListener(subscriber, new PatternTopic("product:invalidation"));
```

**Impacto:** Após implementação: atualização de preço propagada para todas as instâncias em < 50ms (latência do Redis pub-sub). Zero incidentes de inconsistência de preço em produção nos 6 meses seguintes.

---

## 9. Anti-patterns

### Anti-pattern 1: Cachear entidade JPA mutável

```java
// RUIM: entidade JPA é mutável — referência compartilhada no cache
Cache<Long, Product> cache = Caffeine.newBuilder().maximumSize(1000).build();

Product p = cache.get(id, productRepo::findById);
p.setDiscount(0.20);  // MODIFICA O OBJETO NO CACHE!
productRepo.save(p);  // salva no banco
// Próxima leitura do cache retorna produto com desconto = 0.20
// Mesmo antes de o banco ser commitado!

// CORRETO: cachear DTOs imutáveis (records ou classes imutáveis)
Cache<Long, ProductDto> cache = Caffeine.newBuilder().maximumSize(1000).build();
ProductDto dto = cache.get(id, k -> ProductDto.from(productRepo.findById(k)));
// ProductDto é um record — imutável por definição
// Nenhuma mutação é possível — cache sempre consistente com a última escrita
```

### Anti-pattern 2: Cache sem limite (maximumSize ausente)

```java
// RUIM: nenhum controle de tamanho
Cache<String, byte[]> responseCache = Caffeine.newBuilder().build();
// Cada URL cacheada com response de 10KB
// 100.000 URLs únicas = 1GB de heap → OOM garantido

// CORRETO: limite baseado em memória disponível
Cache<String, byte[]> responseCache = Caffeine.newBuilder()
    .maximumWeight(200 * 1024 * 1024)  // 200MB
    .weigher((url, bytes) -> bytes.length)
    .expireAfterWrite(Duration.ofMinutes(10))
    .build();
```

### Anti-pattern 3: @Cacheable em chamada interna (self-invocation)

```java
@Service
public class ProductService {
    @Cacheable(value = "products", key = "#id")
    public ProductDto getProduct(Long id) { ... }  // cache funciona quando chamado de fora

    public List<ProductDto> getBatch(List<Long> ids) {
        return ids.stream()
            .map(this::getProduct)  // ← this.getProduct() BYPASSA o proxy AOP!
            .toList();              // Cache nunca é verificado para chamadas internas
    }
}

// CORRETO: injetar self-reference ou extrair para serviço separado
@Service
public class ProductService {
    @Autowired
    private ProductService self;  // injeção do proxy, não de this

    public List<ProductDto> getBatch(List<Long> ids) {
        return ids.stream()
            .map(self::getProduct)  // ← usa o proxy → cache funciona
            .toList();
    }
}
```

### Anti-pattern 4: TTL sem jitter em caches populados em lote

```java
// RUIM: populating cache via batch com TTL fixo
// Startup: 10.000 produtos pré-carregados com TTL=3600s exatamente
for (Product p : allProducts) {
    cache.put(p.getId(), ProductDto.from(p),
              Duration.ofSeconds(3600));  // todos expiram ao mesmo tempo!
}
// 1 hora depois: 10.000 cache misses simultâneos → banco sobrecarregado

// CORRETO: adicionar jitter no pre-loading
for (Product p : allProducts) {
    long ttlSeconds = 3600 + ThreadLocalRandom.current().nextLong(600);
    cache.put(p.getId(), ProductDto.from(p), Duration.ofSeconds(ttlSeconds));
}
// Expirações distribuídas ao longo de 10 minutos → sem stampede
```

### Anti-pattern 5: Cache de resultado de operação não-idempotente

```java
// RUIM: cachear resultado que tem side effects
@Cacheable(value = "orderCreation", key = "#request.idempotencyKey")
public Order createOrder(CreateOrderRequest request) {
    // Criação de pedido NO banco — side effect!
    // Se a chave não está em cache: cria um novo pedido (ok)
    // Se chave está em cache: retorna pedido cacheado SEM criar no banco
    // Problema: e se o pedido foi deletado do banco depois?
    //           cache diz "foi criado", banco não tem mais o pedido
    return orderRepository.save(new Order(request));
}

// CORRETO: cachear apenas operações de leitura pura
// Para idempotency de criação: usar tabela de idempotency_keys no banco
// com resultado cacheado localmente por um tempo curto (<1min) apenas
@Cacheable(value = "idempotencyCheck", key = "#key")
public boolean isAlreadyProcessed(String key) {
    return idempotencyRepository.exists(key);
    // Isso é uma READ — ok para cachear
}
```

---

## 10. Checklist Operacional

**Antes de implementar o cache:**
- [ ] Hit rate projetado > 70%? (analisar logs de acesso por chave)
- [ ] Latência da fonte > 10ms? (se não, overhead de cache pode não compensar)
- [ ] `maximumSize` ou `maximumWeight` definido? (NUNCA cache sem limite)
- [ ] TTL definido (e não zero nem infinito)?
- [ ] Cachear DTOs imutáveis ou records, não entidades JPA?
- [ ] `recordStats()` ativo para monitoramento?
- [ ] Estratégia de invalidação definida para quando o dado muda?
- [ ] TTL com jitter para evitar expirações sincronizadas?

**Monitoramento em produção:**
- [ ] Alerta em hit rate < 80% (cache pode estar superdimensionado ou subdimensionado)
- [ ] Alerta em eviction rate alta (maximumSize muito pequeno para o working set)
- [ ] Dashboard GC Old Gen — não deve crescer com cache ativo
- [ ] Dashboard `cache.load.duration` — latência de miss deve ser estável
- [ ] Redis: `keyspace_misses / (hits + misses)` — alerta se > 20%

**Para near-cache (L1 + L2):**
- [ ] Mecanismo de invalidação cross-instância implementado (pub-sub)?
- [ ] L1 TTL < L2 TTL (L1 é layer de velocidade, não de storage)?
- [ ] Teste de consistência: atualizar dado e verificar que todas as instâncias veem o novo valor em ≤ TTL_L1?
- [ ] Fallback: se Redis cair, L1 continua funcionando? Se L1 não tem a chave, Redis está disponível?

**Diagnóstico de incidente:**
- [ ] GC Old Gen crescendo → cache grande demais → reduzir maximumSize
- [ ] Pico de latência periódico → cache stampede → adicionar jitter e singleflight
- [ ] Inconsistência de dados entre instâncias → invalidação cross-instância faltando
- [ ] Hit rate caindo ao longo do tempo → working set cresceu → aumentar maximumSize

---

## 11. Deep Dive (Nível Expert)

### 11.1 TinyLFU / Window TinyLFU — internals

Caffeine usa Window TinyLFU (W-TinyLFU), uma implementação de "A Highly Efficient Cache Admission Policy":

```
Estrutura do cache dividida em 3 segmentos:
  Window Cache (1% do total): novos itens entram aqui primeiro (política LRU)
  Protected LRU (80% do total): itens promovidos de Probationary
  Probationary SLRU (20% do total): candidatos a eviction

Fluxo de admissão:
  Novo item → Window Cache
  Window Cache cheio → candidato sai para Probationary
  
  Admissão em Probationary: depende do TinyLFU sketch
  TinyLFU compara freq(candidato_saindo_window) vs freq(candidato_saindo_probationary)
  Se freq(novo) > freq(vítima): admite em Probationary; caso contrário: descarta

  Promoção: item em Probationary acessado → vai para Protected LRU

CountMinSketch para estimar frequência:
  4 arrays de 2^k contadores, cada um com hash diferente
  increment(key): hash4(key) → incrementa posição em cada array
  frequency(key): min(array1[h1], array2[h2], array3[h3], array4[h4])
  
  Decay (aging): a cada N operações, todos os contadores são divididos por 2
    → evita que itens históricos dominem indefinidamente
    → N ≈ 10 × maximumSize (resetar quando amostras = 10× o tamanho do cache)

Vantagem sobre LRU puro:
  LRU: scan de 1M produtos distintos expulsa todos os produtos quentes
  W-TinyLFU: scan tem frequência histórica baixa → TinyLFU o rejeita
             produtos quentes (freq alta) sobrevivem ao scan
```

### 11.2 Off-heap caching — beyond JVM heap

Para caches muito grandes (> 1GB) onde a pressão de GC é inaceitável:

```java
// Opção 1: Ehcache com tier off-heap:
<cache alias="bigCache">
    <heap unit="entries">10000</heap>   <!-- 10k entradas no heap (L1) -->
    <offheap unit="MB">2048</offheap>   <!-- 2GB off-heap (L2, sem GC) -->
</cache>

// Off-heap: memória fora do Java heap (via sun.misc.Unsafe)
// GC não varre esta memória → zero GC pressure para entradas off-heap
// Custo: serialização para mover entre heap e off-heap (~0.1–0.5ms)

// Opção 2: Chronicle Map (open-source):
ChronicleMap<Long, ProductDto> offHeapMap = ChronicleMap
    .of(Long.class, ProductDto.class)
    .entries(1_000_000)    // 1 milhão de entradas
    .averageValueSize(1024)  // 1KB por entrada → ~1GB off-heap
    .create();
// Persistível em disco (memory-mapped file), zero GC, acesso direto

// Quando usar off-heap:
// Heap disponível < 20% do cache necessário
// GC pauses > 100ms causadas pelo cache
// Cache > 2GB
// Alternativa: usar Redis (out-of-process = zero GC impact)
```

### 11.3 Negative caching — cachear ausências

```java
// Problema: endpoint busca usuário por email
// Se email não existe: DB retorna null, aplicação não cacheia
// Atacante pode fazer 10.000 req/s com emails diferentes → DB sobrecarregado

// Negative caching: cachear a AUSÊNCIA do dado
private static final Optional<UserDto> ABSENT = Optional.empty();

private final Cache<String, Optional<UserDto>> userByEmailCache = Caffeine.newBuilder()
    .maximumSize(100_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .build();

public Optional<UserDto> findByEmail(String email) {
    return userByEmailCache.get(email, key -> {
        User user = userRepository.findByEmail(key);
        return user != null ? Optional.of(UserDto.from(user)) : ABSENT;
        // Cacheia Optional.empty() para emails não encontrados
        // Próxima consulta ao mesmo email → cache hit → sem DB query
    });
}

// Configurações importantes para negative cache:
// TTL curto (1-5 minutos): ausências mudam (usuário se cadastra)
// maximumSize separado: emails inexistentes podem ser muitos (não misturar com cache principal)
```

### 11.4 Redis Cluster e consistent hashing

```
Redis Cluster usa consistent hashing com 16.384 hash slots:
  hash_slot = CRC16(key) % 16384

  Com 3 nós:
    Nó 1: slots 0–5460
    Nó 2: slots 5461–10922
    Nó 3: slots 10923–16383

  Para chave "product:12345":
    CRC16("product:12345") % 16384 = 7.891 → Nó 2

  Multi-key operations (MGET, MSET) em Redis Cluster:
    Requerem que todas as chaves estejam no mesmo slot
    → Hash tags: {product}:12345 e {product}:67890 → mesmo slot (hash apenas de "product")
    → Use hash tags para chaves que precisam de operações atômicas multi-key

  Client-side routing: cliente conecta em qualquer nó
    Se chave está em outro nó: servidor retorna MOVED → cliente redireciona
    Latência extra para MOVED: 2 round-trips ao invés de 1
    Solução: cliente caching do cluster topology → primeiro request ao nó certo
```

### 11.5 Cache warming — estratégias de pré-aquecimento

```java
// Problema: após restart ou deploy, cache está frio
// Primeiros minutos: 100% de cache miss → banco sobrecarregado

// Estratégia 1: Preload síncrono no startup (simples mas lento)
@PostConstruct
public void warmUpCache() {
    List<Long> popularIds = analyticsService.getTopNProductIds(1_000);
    popularIds.forEach(id -> productCache.get(id));  // força load
    log.info("Cache warmed with {} products", popularIds.size());
}
// Problema: aumenta tempo de startup; pode ser lento para 1000 itens

// Estratégia 2: Preload assíncrono com throttling
@EventListener(ApplicationReadyEvent.class)
public void warmUpCacheAsync() {
    List<Long> popularIds = analyticsService.getTopNProductIds(5_000);
    ExecutorService warmupPool = Executors.newFixedThreadPool(4);
    
    warmupPool.submit(() -> {
        for (int i = 0; i < popularIds.size(); i++) {
            productCache.get(popularIds.get(i));
            if (i % 100 == 0) {
                Thread.sleep(10);  // throttle: 100 loads por 10ms = 10K loads/s
            }
        }
        log.info("Async cache warm-up complete");
    });
}
// Startup imediato; warmup em background; throttled para não sobrecarregar DB

// Estratégia 3: Redis persistente como warm-up source
// Redis com AOF/RDB: sobrevive a restart da aplicação
// Após restart: L1 (Caffeine) está frio, mas L2 (Redis) ainda tem dados
// First miss do L1 → hit no Redis → L1 aquece organicamente em minutos
// Melhor de todos: zero impacto no DB, L1 aquece gradualmente
```

---

## 12. Exercícios

### Básico

**1.** Usando a fórmula `T_efetivo = h × T_cache + (1-h) × T_fonte`, calcule a latência efetiva para `T_cache=0.5ms, T_fonte=80ms` com hit rates de: 50%, 80%, 95%, 99%. Em qual hit rate o benefício de subir de 95% para 99% começa a ser marginal?

**2.** Explique a diferença entre cache-aside, read-through e write-through com um exemplo de cada. Para qual padrão de acesso (leitura-intensiva, escrita-intensiva, leitura + escrita balanceadas) cada um é mais adequado?

**3.** Um engenheiro configurou `Caffeine.newBuilder().maximumSize(1_000_000).expireAfterWrite(Duration.ofDays(1)).build()` para um cache de sessões de usuário. Com sessões de ~2KB cada, quantos MB de heap este cache pode consumir no máximo? Qual o risco para o GC?

**4.** O que é cache stampede? Por que TTL jitter previne mas não elimina completamente o problema? O que o singleflight pattern adiciona que o jitter não garante?

---

### Intermediário

**5.** Implemente um `ProductCacheService` com Caffeine que: (a) armazena `ProductDto` imutáveis (records), (b) TTL de 5 minutos com jitter de ±30s, (c) maximumSize de 10.000, (d) recordStats() com exposição via Micrometer, (e) invalidação explícita ao atualizar produto. Mostre o teste unitário que verifica que a invalidação funciona corretamente.

**6.** Implemente a verificação de hit rate por categoria de produto usando Micrometer com tags. Para `findByCategory("electronics")`, o hit rate deve ser medido separadamente de `findByCategory("clothing")`. Mostre como criar um dashboard simples com os dois hit rates.

**7.** Dado um Redis com `keyspace_hits=5.000.000` e `keyspace_misses=2.500.000`, calcule o hit rate. Se o TTL atual é 300s e a query ao banco leva 30ms, use a fórmula de latência efetiva para calcular: (a) latência atual, (b) latência se hit rate subir para 90% com TTL=600s, (c) trade-off de consistência entre as duas opções.

**8.** Identifique todos os problemas de cache no seguinte código e corrija-os:
```java
@Service
public class UserService {
    private Map<Long, User> cache = new HashMap<>();  // (não thread-safe)

    @Cacheable("users")
    public User getUser(Long id) {
        return userRepo.findById(id);  // retorna entidade JPA
    }

    public void updateUser(Long id, UserUpdate update) {
        User u = userRepo.findById(id);
        u.setEmail(update.email());
        userRepo.save(u);
        // sem invalidação do cache
    }
}
```

---

### Avançado

**9.** Implemente o padrão singleflight completo para prevenção de cache stampede usando `ConcurrentHashMap<Key, CompletableFuture<V>>`. O método `getOrLoad(Key key, Function<Key,V> loader)` deve: (a) retornar do cache se hit, (b) se miss, verificar se já há um load em progresso para a mesma chave e compartilhar o resultado, (c) se não há load em progresso, iniciar um, armazenar o future no mapa, e remover após completar. Escreva um teste que lança 100 threads simultâneas para a mesma chave e verifica que o loader é chamado exatamente 1 vez.

**10.** Projete um sistema de near-cache (Caffeine L1 + Redis L2) com invalidação cross-instância via Redis pub-sub para 8 instâncias de uma aplicação Spring Boot. O sistema deve: (a) propagação de invalidação em < 100ms para todas as instâncias, (b) fallback gracioso se Redis ficar indisponível (L1 continua funcionando, aceita eventual consistency), (c) métricas separadas para L1 hit rate, L2 hit rate e DB hit rate. Mostre a implementação completa incluindo o subscriber de invalidação.

**11.** Analise o impacto de um cache de 2GB (Caffeine in-process) em uma JVM com `-Xmx4g` usando G1GC. Com base no que você sabe sobre G1GC: (a) Qual é a probabilidade de Mixed GC mais frequentes? (b) Como o `regionSize` afeta o scanning dos objetos no cache? (c) Que configurações de G1GC você ajustaria? (d) A partir de que tamanho de cache você consideraria migrar para Redis ou off-heap?

---

## 13. Resumo Executivo

- **Cache é o multiplicador de throughput de maior impacto**: hit rate de 85% com fonte de 50ms → latência efetiva de ~8ms — 6× mais rápido, com 85% menos carga no banco. Nenhuma outra otimização oferece essa relação de custo-benefício tão frequentemente.
- **T_efetivo = h × T_cache + (1-h) × T_fonte**: a fórmula fundamental de cache. Hit rate de 95% reduz latência efetiva para 5% da latência da fonte. Hit rate abaixo de 70% com fonte rápida (< 10ms) raramente compensa a complexidade.
- **Distribuição de Zipf**: 10–20% das chaves mais populares respondem por 60–80% dos acessos. Um cache bem dimensionado não precisa armazenar tudo — apenas o working set quente. TinyLFU do Caffeine identifica e mantém exatamente essas chaves quentes.
- **Cache stampede** ocorre quando TTLs sincronizados causam expiração simultânea de chaves populares. Prevenção: TTL jitter (distribuir expirações), singleflight (compartilhar loads simultâneos), refreshAfterWrite (renovação em background antes de expirar).
- **Cachear DTOs imutáveis, nunca entidades JPA**: entidade mutável no cache é alterada por qualquer código que tenha a referência, corrompendo o cache silenciosamente. Records Java (imutáveis por definição) são a solução ideal.
- **maximumSize ou maximumWeight são obrigatórios**: cache sem limite cresce até OOM. A regra: cache ≤ 20–30% do heap disponível. Para caches maiores: Redis (out-of-process) ou off-heap.
- **GC impact de caches grandes**: objetos long-lived em Old Gen aumentam Mixed GC frequency e duration. Monitor: Old Gen não deve crescer com cache estável. Se cresce: maximumSize muito alto ou TTL muito longo.
- **Near-cache (L1 + L2)** combina velocidade de Caffeine (sub-ms) com consistência de Redis (compartilhado entre instâncias). Requer mecanismo de invalidação cross-instância (pub-sub) para dados que mudam e têm consistência crítica.
- **recordStats() e métricas Micrometer** são não-negociáveis em produção. Hit rate, eviction count, e load duration são as 3 métricas que explicam 90% dos problemas de cache em produção.
- **Invalidação é "a coisa difícil"**: write-through (consistência imediata mas acoplamento), TTL (eventual consistency automática mas janela de stale), event-based (consistência rápida mas complexidade operacional). Escolher com base no SLO de consistência do negócio — não na preferência técnica.

---

## 14. Próximo Módulo

**Este módulo conclui o Nível 1 — Foundations.**

Com os módulos 1.1 a 1.8, você construiu a base completa de Performance Engineering para JVM:

- **Fundamentos** (1.1): estatística para performance, Little's Law, métricas corretas
- **JVM Internals** (1.2–1.4): JIT, GC algorithms, heap sizing
- **Concorrência** (1.5): JMM, threads, virtual threads
- **Profiling** (1.6–1.6.3): JFR, async-profiler, flame graphs, JMH
- **Plataforma** (1.7): Linux OS, hardware awareness (cache lines, NUMA)
- **Produção** (1.8): load testing, connection pools, caching

**O Nível 2 — Intermediate** aprofunda cada um desses pilares em contextos reais:

- GC tuning avançado (G1, ZGC, Shenandoah) com configuração para cargas específicas
- Diagnóstico de memory leaks complexos em produção
- Reactive programming e performance assíncrona
- Distributed tracing e observability para sistemas distribuídos
- Database query optimization avançada (query plans, particionamento, sharding)
- Microservices performance patterns (circuit breakers, bulkheads, backpressure)

O pré-requisito implícito do Nível 2 é fluência nos conceitos do Nível 1: você deve ser capaz de usar JFR, interpretar flame graphs, dimensionar pools via Little's Law, e raciocinar sobre GC pauses antes de prosseguir.
