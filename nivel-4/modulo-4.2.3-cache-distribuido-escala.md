# Módulo 4.2.3 — Cache Distribuído: Hazelcast, Redis, Caffeine em Escala

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Projetar uma estratégia de cache em múltiplas camadas (L1 local + L2 distribuído) com coerência
- Calcular hit rate, latência esperada e custo de cache miss para validar investimento em cache
- Implementar invalidação de cache correta sem thundering herd nem stale reads prolongados
- Configurar Caffeine com sizing baseado em dados (frequência de acesso, tamanho dos objetos)
- Diagnosticar problemas de performance de Redis (hotspot de chave, pipeline, cluster routing)

**Pré-requisitos:** Módulos 1.8.3 (caching basics), 4.1.1 (arquitetura para performance)

---

## 2. O Modelo de Decisão: Quando o Cache Ajuda

### A equação fundamental

```
Latência efetiva = P(hit) × latência_cache + P(miss) × latência_origem

Exemplo sem cache:
  Latência DB = 50ms
  Latência efetiva = 50ms

Com cache (hit rate 90%):
  Latência cache = 1ms (local Caffeine)
  Latência efetiva = 0.9 × 1 + 0.1 × 50 = 5.9ms ← 88% de redução

Com cache (hit rate 50%):
  Latência efetiva = 0.5 × 1 + 0.5 × 50 = 25.5ms ← 49% de redução

Com cache (hit rate 10%):
  Latência efetiva = 0.1 × 1 + 0.9 × 50 = 45.1ms ← apenas 10% de redução
```

**Conclusão:** cache só é efetivo com hit rate > 70%. Com hit rate < 50%, o overhead de gerenciamento frequentemente supera o benefício.

### Perfil de dado "cacheable"

Dados bons para cache:
- **Alta frequência de leitura, baixa de escrita:** configurações, catálogos de produtos, preços, permissões
- **Computação custosa mas resultado estável:** recomendações, resultados de analytics, relatórios
- **Tolerância a stale data:** dados que podem ter N segundos de defasagem sem impacto

Dados ruins para cache:
- **Estado de inventário em tempo real** (stock counting para checkout)
- **Saldos financeiros** (precisão absoluta exigida)
- **Dados com cardinalidade muito alta e acesso uniforme** (cada usuário acessa dados únicos → hit rate ≈ 0)

---

## 3. Cache L1 Local: Caffeine

Caffeine é o estado da arte em cache local para JVM — substitui Guava Cache com algoritmo W-TinyLFU que combina frequência e recência.

### Configuração com sizing baseado em dados

```java
// CaffeineCacheConfig.java

import com.github.benmanes.caffeine.cache.*;
import com.github.benmanes.caffeine.cache.stats.CacheStats;
import java.time.Duration;
import java.util.concurrent.TimeUnit;

public class CacheSizingCalculator {
    
    /**
     * Calcula o tamanho ideal do cache com base em:
     * - Memória disponível para cache
     * - Tamanho médio dos objetos
     * - Hit rate target
     * - Distribuição de acesso (se Zipfian ou uniforme)
     */
    public static CacheSizing calculate(
        long availableMemoryMB,
        int avgObjectSizeBytes,
        double targetHitRate,
        boolean zipfianDistribution  // true = 20% das chaves = 80% dos acessos
    ) {
        long availableBytes = availableMemoryMB * 1024 * 1024;
        // Overhead do Caffeine por entrada: ~64 bytes (refs, metadata)
        int effectiveBytesPerEntry = avgObjectSizeBytes + 64;
        long maxEntries = availableBytes / effectiveBytesPerEntry;
        
        // Para distribuição Zipfian, hit rate ≈ 0.8 com apenas 20% das chaves mais quentes
        // Para atingir targetHitRate em distribuição uniforme, precisamos de mais entradas
        long recommendedEntries;
        if (zipfianDistribution) {
            // 80% do hit rate vem de 20% das chaves
            recommendedEntries = (long)(maxEntries * 0.3);  // pode ser menor
        } else {
            // Distribuição uniforme: precisa cobrir mais chaves
            recommendedEntries = maxEntries;
        }
        
        return new CacheSizing(
            maxEntries,
            recommendedEntries,
            availableBytes,
            effectiveBytesPerEntry,
            zipfianDistribution ? "Zipfian — menor cache pode atingir alto hit rate" 
                                : "Uniforme — necessita cache maior"
        );
    }
    
    record CacheSizing(
        long maxEntries,
        long recommendedEntries,
        long totalBytes,
        int bytesPerEntry,
        String recommendation
    ) {}
}


public class ProductCacheConfig {
    
    // Hit rate atual: 85% → good
    // Tamanho médio do objeto Product serializado: ~800 bytes
    // JVM heap disponível para cache: 512MB
    private static final long MAX_CACHE_SIZE = 500_000;  // entradas
    
    public Cache<String, Product> productCache() {
        return Caffeine.newBuilder()
            // Tamanho máximo por número de entradas
            .maximumSize(MAX_CACHE_SIZE)
            
            // Alternatively: por peso (se objetos têm tamanhos variáveis)
            // .maximumWeight(512 * 1024 * 1024)  // 512MB
            // .weigher((key, value) -> ((Product) value).estimatedSizeBytes())
            
            // TTL: expire após tempo desde escrita (absolute expiry)
            .expireAfterWrite(Duration.ofMinutes(10))
            
            // TTL alternativo: expire após último acesso (reset a cada read)
            // .expireAfterAccess(Duration.ofMinutes(5))
            
            // Refresh assíncrono: evita thundering herd no expirar
            // (recarrega no background enquanto ainda serve o valor antigo)
            .refreshAfterWrite(Duration.ofMinutes(8))  // 2min antes do expire
            
            // Coleta de estatísticas (só em dev/staging — overhead em prod)
            .recordStats()
            
            // Listener de remoção para logging/métricas
            .removalListener((key, value, cause) -> {
                if (cause.wasEvicted()) {
                    Metrics.counter("cache.evictions", "cause", cause.name()).increment();
                }
            })
            
            .build();
    }
    
    public LoadingCache<String, Product> autoLoadingProductCache(ProductRepository repo) {
        return Caffeine.newBuilder()
            .maximumSize(MAX_CACHE_SIZE)
            .expireAfterWrite(Duration.ofMinutes(10))
            .refreshAfterWrite(Duration.ofMinutes(8))
            .recordStats()
            // Auto-loading: cache.get(key) carrega automaticamente se ausente
            .build(key -> repo.findById(key).orElseThrow());
    }
    
    // Monitor de hit rate em produção
    public void logCacheStats(Cache<?, ?> cache) {
        CacheStats stats = cache.stats();
        System.out.printf("""
            Cache Stats:
              Hit rate: %.2f%%
              Miss rate: %.2f%%
              Eviction count: %d
              Load success avg: %.2fms
              Load failure count: %d
            """,
            stats.hitRate() * 100,
            stats.missRate() * 100,
            stats.evictionCount(),
            stats.averageLoadPenalty() / 1_000_000,  // ns to ms
            stats.loadFailureCount()
        );
        
        if (stats.hitRate() < 0.70) {
            System.out.println("AVISO: Hit rate abaixo de 70% — revisar estratégia de cache");
        }
    }
}
```

---

## 4. Cache L2 Distribuído: Redis

### Conexão e pool otimizado com Lettuce

```java
// RedisConfig.java — Lettuce com connection pool configurado corretamente

import io.lettuce.core.*;
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;
import io.lettuce.core.api.async.RedisAsyncCommands;
import io.lettuce.core.support.*;

public class RedisConnectionConfig {
    
    public BoundedAsyncPool<StatefulRedisConnection<String, String>> createPool(
        String redisUri
    ) {
        RedisClient client = RedisClient.create(redisUri);
        
        // Pool de conexões para alta concorrência
        // Regra: pool size ≈ número de threads que acessam Redis concorrentemente
        BoundedPoolConfig poolConfig = BoundedPoolConfig.builder()
            .maxTotal(32)           // máximo de conexões no pool
            .maxIdle(16)            // máximo de conexões ociosas mantidas
            .minIdle(4)             // mínimo sempre aquecido
            .build();
        
        return AsyncConnectionPoolSupport.createBoundedObjectPool(
            () -> client.connectAsync(StringCodec.UTF8, RedisURI.create(redisUri)),
            poolConfig
        );
    }
    
    // Pipeline: envia múltiplos comandos sem aguardar resposta de cada um
    public Map<String, String> mgetWithPipeline(
        StatefulRedisConnection<String, String> conn,
        List<String> keys
    ) {
        RedisAsyncCommands<String, String> async = conn.async();
        
        // Habilitar batching automático
        async.setAutoFlushCommands(false);
        
        Map<String, RedisFuture<String>> futures = new LinkedHashMap<>();
        for (String key : keys) {
            futures.put(key, async.get(key));
        }
        
        // Envia todos os comandos de uma vez (1 round trip para N comandos)
        async.flushCommands();
        async.setAutoFlushCommands(true);
        
        // Aguarda resultados
        Map<String, String> results = new LinkedHashMap<>();
        LettuceFutures.awaitAll(5, TimeUnit.SECONDS, futures.values().toArray(new RedisFuture[0]));
        
        for (Map.Entry<String, RedisFuture<String>> entry : futures.entrySet()) {
            try {
                String value = entry.getValue().get();
                if (value != null) {
                    results.put(entry.getKey(), value);
                }
            } catch (Exception e) {
                // Tratar miss individualmente
            }
        }
        
        return results;
    }
}
```

### Diagnóstico de hotspot de chave no Redis

```python
# redis_hotspot_analyzer.py — identifica chaves mais acessadas

import redis
import time
from collections import Counter

def analyze_redis_hotspots(host: str, port: int, duration_seconds: int = 60):
    """
    Usa MONITOR para capturar comandos em tempo real e identificar hotspots.
    ATENÇÃO: MONITOR reduz throughput do Redis em ~50% — usar apenas em diagnóstico.
    """
    r = redis.Redis(host=host, port=port, decode_responses=True)
    
    key_access_count = Counter()
    command_count = Counter()
    start = time.time()
    
    # Alternativa segura: usar LATENCY HISTORY e INFO COMMANDSTATS
    print("Analisando via INFO COMMANDSTATS (sem impacto em performance)...")
    info_before = r.info('commandstats')
    time.sleep(duration_seconds)
    info_after = r.info('commandstats')
    
    print(f"\n=== Redis Command Stats ({duration_seconds}s) ===")
    for cmd, stats_after in info_after.items():
        stats_before = info_before.get(cmd, {'calls': 0, 'usec': 0})
        calls_delta = stats_after['calls'] - stats_before['calls']
        usec_delta = stats_after['usec'] - stats_before['usec']
        
        if calls_delta > 0:
            avg_latency_us = usec_delta / calls_delta if calls_delta > 0 else 0
            print(f"  {cmd[len('cmdstat_'):].upper():15} {calls_delta:>10,} calls | "
                  f"avg: {avg_latency_us:.1f}μs")
    
    # Verificar chaves com TTL não configurado (memory leak!)
    print("\nVerificando chaves sem TTL (amostra de 1000)...")
    no_ttl_count = 0
    cursor = 0
    total_scanned = 0
    while True:
        cursor, keys = r.scan(cursor, count=100)
        for key in keys[:10]:  # Verifica 10 por batch
            ttl = r.ttl(key)
            if ttl == -1:  # -1 = sem TTL
                no_ttl_count += 1
        total_scanned += len(keys)
        if cursor == 0 or total_scanned >= 1000:
            break
    
    print(f"  Chaves sem TTL (amostra): {no_ttl_count}/{total_scanned} "
          f"({100*no_ttl_count/max(1,total_scanned):.1f}%)")
    
    # Memória e configuração
    mem_info = r.info('memory')
    print(f"\n=== Memória ===")
    print(f"  Usado: {mem_info['used_memory_human']}")
    print(f"  Peak:  {mem_info['used_memory_peak_human']}")
    print(f"  Frag:  {mem_info['mem_fragmentation_ratio']:.2f}x")
    
    if mem_info['mem_fragmentation_ratio'] > 1.5:
        print("  AVISO: Fragmentação alta (> 1.5x) — considerar MEMORY PURGE ou restart")
    
    return key_access_count


def check_redis_cluster_slot_distribution(nodes: list):
    """Verifica se os slots estão bem distribuídos no cluster Redis."""
    print("\n=== Redis Cluster Slot Distribution ===")
    for node_host, node_port in nodes:
        r = redis.Redis(host=node_host, port=node_port, decode_responses=True)
        try:
            info = r.cluster('info')
            slots = r.cluster('myid')
            node_info = r.cluster('nodes')
            print(f"  {node_host}:{node_port} - connected")
        except Exception as e:
            print(f"  {node_host}:{node_port} - ERROR: {e}")


if __name__ == '__main__':
    analyze_redis_hotspots('localhost', 6379, duration_seconds=30)
```

### Padrões de invalidação sem thundering herd

```java
// CacheInvalidationPatterns.java

import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicReference;

public class AntiThunderingHerdCache {
    
    private final Cache<String, Product> localCache;
    private final RedisClient redis;
    
    // Padrão 1: Lock por chave — apenas 1 thread recarrega, demais aguardam
    private final ConcurrentHashMap<String, CompletableFuture<Product>> loadingMap = 
        new ConcurrentHashMap<>();
    
    public Product getWithSingleLoading(String key) {
        // Verifica cache local primeiro
        Product cached = localCache.getIfPresent(key);
        if (cached != null) return cached;
        
        // Garante que apenas 1 thread carrega por chave
        CompletableFuture<Product> loading = new CompletableFuture<>();
        CompletableFuture<Product> existing = loadingMap.putIfAbsent(key, loading);
        
        if (existing != null) {
            // Outra thread já está carregando — aguarda
            return existing.join();
        }
        
        try {
            // Verifica Redis antes do DB
            String cached_json = redis.get(key);
            Product product;
            if (cached_json != null) {
                product = deserialize(cached_json);
            } else {
                product = database.findById(key);
                redis.setex(key, 600, serialize(product));
            }
            
            localCache.put(key, product);
            loading.complete(product);
            return product;
            
        } catch (Exception e) {
            loading.completeExceptionally(e);
            throw e;
        } finally {
            loadingMap.remove(key);
        }
    }
    
    // Padrão 2: Stale-while-revalidate — serve stale, recarrega no background
    public Product getWithStaleWhileRevalidate(String key) {
        CacheEntry<Product> entry = localCache.getIfPresent(key);
        
        if (entry == null) {
            // Cache miss completo — carrega sincronamente
            return loadAndCache(key);
        }
        
        if (entry.isExpired()) {
            // Stale: serve o valor antigo enquanto recarrega no background
            executor.submit(() -> {
                try {
                    Product fresh = loadFromSource(key);
                    localCache.put(key, new CacheEntry<>(fresh, Duration.ofMinutes(10)));
                } catch (Exception e) {
                    // Em caso de erro, o stale continua válido por mais tempo
                    entry.extendExpiry(Duration.ofMinutes(2));
                }
            });
        }
        
        return entry.getValue();  // Retorna stale imediatamente
    }
    
    // Padrão 3: Probabilistic early expiration — evita expiração sincronizada
    // em clusters onde N pods têm o mesmo TTL
    public Product getWithProbabilisticExpiry(String key, double beta) {
        CacheEntry<Product> entry = localCache.getIfPresent(key);
        
        if (entry == null) return loadAndCache(key);
        
        // Probabilidade de recarregar aumenta à medida que o TTL diminui
        // beta = 1.0 = padrão; maior beta = recarrega mais cedo
        double remaining = entry.remainingTtlSeconds();
        double total = entry.totalTtlSeconds();
        double xfetch = -Math.log(Math.random()) * beta;
        
        if (xfetch > remaining) {
            // Recarregar proativamente (antes de expirar)
            Product fresh = loadFromSource(key);
            localCache.put(key, new CacheEntry<>(fresh, Duration.ofSeconds((long) total)));
            return fresh;
        }
        
        return entry.getValue();
    }
    
    // Padrão 4: Cache-aside com Write-Through
    public void updateProduct(String key, Product updated) {
        // 1. Atualiza DB primeiro (source of truth)
        database.save(updated);
        
        // 2. Invalida cache local de todos os pods via Redis pub/sub
        redis.publish("cache:invalidate", key);
        
        // 3. Atualiza Redis diretamente
        redis.setex(key, 600, serialize(updated));
        
        // 4. Atualiza cache local deste pod
        localCache.put(key, updated);
    }
    
    // Listener de invalidação distribuída via Redis pub/sub
    public void subscribeToInvalidations() {
        redis.subscribe((channel, message) -> {
            if ("cache:invalidate".equals(channel)) {
                localCache.invalidate(message);
            }
        }, "cache:invalidate");
    }
}
```

---

## 5. Estratégia Multi-Camada (L1 + L2)

```java
// MultiLayerCache.java — L1 (Caffeine) + L2 (Redis) com coerência

public class MultiLayerCacheService {
    
    private final LoadingCache<String, CacheValue> l1;  // Caffeine — JVM local
    private final RedisClient l2;                        // Redis — distribuído
    
    // TTLs diferentes para cada camada
    private static final Duration L1_TTL = Duration.ofSeconds(30);  // curto
    private static final Duration L2_TTL = Duration.ofMinutes(10);  // longo
    
    public <T> T get(String key, Class<T> type, Supplier<T> loader) {
        // 1. Tenta L1 (sub-milissegundo)
        CacheValue l1Value = l1.getIfPresent(key);
        if (l1Value != null && !l1Value.isExpired()) {
            Metrics.counter("cache.l1.hit").increment();
            return type.cast(l1Value.getValue());
        }
        
        // 2. Tenta L2 (1–5ms via Redis)
        String l2Json = l2.get(key);
        if (l2Json != null) {
            T value = deserialize(l2Json, type);
            // Propaga para L1
            l1.put(key, new CacheValue(value, L1_TTL));
            Metrics.counter("cache.l2.hit").increment();
            return value;
        }
        
        // 3. Cache miss total — carrega da origem
        Metrics.counter("cache.miss").increment();
        T value = loader.get();
        
        // Popula ambas as camadas
        String json = serialize(value);
        l2.setex(key, (int) L2_TTL.getSeconds(), json);
        l1.put(key, new CacheValue(value, L1_TTL));
        
        return value;
    }
    
    public void invalidate(String key) {
        // Invalidação local imediata
        l1.invalidate(key);
        
        // Invalidação no Redis
        l2.del(key);
        
        // Notifica todos os outros pods (invalidação distribuída)
        l2.publish("cache:invalidate:l1", key);
    }
    
    // Métricas consolidadas do sistema de cache
    public CacheMetrics getMetrics() {
        CacheStats l1Stats = l1.stats();
        RedisInfo l2Info = l2.info();
        
        return new CacheMetrics(
            l1Stats.hitRate(),
            l2Info.getKeyspaceHitRate(),
            l1Stats.evictionCount(),
            l1Stats.averageLoadPenalty()
        );
    }
}
```

### Dashboard de métricas de cache

```yaml
# cache-dashboard-queries.yml — queries para Grafana

panels:
  - title: "L1 Cache Hit Rate"
    query: "rate(cache_l1_hit_total[5m]) / rate(cache_requests_total[5m])"
    alert_threshold: 0.70
    alert_message: "L1 hit rate abaixo de 70% — verificar sizing ou distribuição de dados"
  
  - title: "L2 Cache Hit Rate"
    query: "rate(cache_l2_hit_total[5m]) / rate(cache_l2_requests_total[5m])"
    alert_threshold: 0.85
  
  - title: "Cache Miss Latency P99"
    query: "histogram_quantile(0.99, cache_miss_duration_seconds_bucket)"
    alert_threshold: 0.100  # 100ms
    alert_message: "Latência de cache miss (origem) alta — verificar banco de dados"
  
  - title: "Redis Memory Fragmentation"
    query: "redis_mem_fragmentation_ratio"
    alert_threshold: 1.5
  
  - title: "Evictions per Second"
    query: "rate(cache_evictions_total[5m])"
    comment: "Evições altas indicam cache muito pequeno ou TTL muito curto"
```

---

## 6. Laboratório Prático

### Lab 4.2.3: Multi-Layer Cache com Análise de Performance

```java
// CachePerformanceLab.java

import com.github.benmanes.caffeine.cache.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.*;

public class CachePerformanceLab {
    
    record CacheResult(String value, String source, long latencyNs) {}
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Cache Performance Lab ===\n");
        
        // Simula: L1 = Caffeine, L2 = Redis (simulado com delay)
        Cache<String, String> l1Cache = Caffeine.newBuilder()
            .maximumSize(1_000)
            .expireAfterWrite(Duration.ofSeconds(30))
            .recordStats()
            .build();
        
        AtomicLong l1Hits = new AtomicLong();
        AtomicLong l2Hits = new AtomicLong();
        AtomicLong cacheMisses = new AtomicLong();
        
        // Simula Redis com ~2ms de latência
        Map<String, String> fakeRedis = new ConcurrentHashMap<>();
        
        // Simula DB com ~50ms de latência e geração de dados
        java.util.function.Function<String, String> dbLoader = key -> {
            try {
                Thread.sleep(50);  // simula latência de DB
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            return "value-for-" + key;
        };
        
        // Função de lookup multi-layer
        java.util.function.Function<String, CacheResult> lookup = key -> {
            long start = System.nanoTime();
            
            // L1
            String l1Val = l1Cache.getIfPresent(key);
            if (l1Val != null) {
                l1Hits.incrementAndGet();
                return new CacheResult(l1Val, "L1", System.nanoTime() - start);
            }
            
            // L2 (simula 2ms de latência de rede)
            try { Thread.sleep(2); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            String l2Val = fakeRedis.get(key);
            if (l2Val != null) {
                l2Hits.incrementAndGet();
                l1Cache.put(key, l2Val);  // popula L1
                return new CacheResult(l2Val, "L2", System.nanoTime() - start);
            }
            
            // DB miss
            cacheMisses.incrementAndGet();
            String dbVal = dbLoader.apply(key);
            fakeRedis.put(key, dbVal);
            l1Cache.put(key, dbVal);
            return new CacheResult(dbVal, "DB", System.nanoTime() - start);
        };
        
        // Gera carga com distribuição Zipfian (realista)
        int totalRequests = 10_000;
        int uniqueKeys = 500;  // 10k requests para 500 chaves únicas → alta repetição
        Random rand = new Random(42);
        
        // Distribuição Zipfian: chave i tem peso 1/i
        double[] weights = new double[uniqueKeys];
        double totalWeight = 0;
        for (int i = 0; i < uniqueKeys; i++) {
            weights[i] = 1.0 / (i + 1);
            totalWeight += weights[i];
        }
        
        System.out.println("Executando " + totalRequests + " requests com " + uniqueKeys + " chaves únicas (Zipfian)...\n");
        
        long totalLatencyNs = 0;
        Map<String, Long> sourceLatencies = new HashMap<>();
        Map<String, Long> sourceCounts = new HashMap<>();
        
        for (int i = 0; i < totalRequests; i++) {
            // Seleciona chave com distribuição Zipfian
            double r = rand.nextDouble() * totalWeight;
            int keyIdx = 0;
            double cumulative = 0;
            for (int k = 0; k < uniqueKeys; k++) {
                cumulative += weights[k];
                if (r <= cumulative) {
                    keyIdx = k;
                    break;
                }
            }
            
            CacheResult result = lookup.apply("product-" + keyIdx);
            totalLatencyNs += result.latencyNs();
            sourceLatencies.merge(result.source(), result.latencyNs(), Long::sum);
            sourceCounts.merge(result.source(), 1L, Long::sum);
        }
        
        // Relatório
        long total = l1Hits.get() + l2Hits.get() + cacheMisses.get();
        System.out.println("=== Resultados ===");
        System.out.printf("Total requests: %,d%n", total);
        System.out.printf("L1 hits: %,d (%.1f%%)%n", l1Hits.get(), 100.0 * l1Hits.get() / total);
        System.out.printf("L2 hits: %,d (%.1f%%)%n", l2Hits.get(), 100.0 * l2Hits.get() / total);
        System.out.printf("DB misses: %,d (%.1f%%)%n", cacheMisses.get(), 100.0 * cacheMisses.get() / total);
        System.out.printf("Latência média geral: %.2f ms%n", totalLatencyNs / (double) total / 1_000_000);
        
        System.out.println("\n=== Latência média por fonte ===");
        for (String source : List.of("L1", "L2", "DB")) {
            Long count = sourceCounts.get(source);
            Long latency = sourceLatencies.get(source);
            if (count != null && count > 0) {
                System.out.printf("  %s: %.2f ms (n=%,d)%n", source, latency / (double) count / 1_000_000, count);
            }
        }
        
        CacheStats stats = l1Cache.stats();
        System.out.printf("%nCaffeine stats:%n  Hit rate: %.2f%%%n  Evictions: %d%n",
            stats.hitRate() * 100, stats.evictionCount());
    }
}
```

---

## 7. Erros Comuns e Como Evitá-los

### 1. Cache sem TTL (memory leak silencioso)

**Problema:** `cache.put(key, value)` sem TTL em um cache sem limite de tamanho. Ao longo do tempo, a memória cresce indefinidamente.

**Solução:** Sempre definir `maximumSize` OU `expireAfterWrite` (de preferência ambos). Monitorar `evictionCount` — zero evictions em cache de longa duração é suspeito.

### 2. Thundering herd ao reiniciar o serviço

**Problema:** 10 pods reiniciam após deploy. Todos com caches frios simultaneamente, causando spike de 10x no DB.

**Solução:** Cache warming programático na inicialização (`@PostConstruct`), ou pré-aquecer via Redis antes de desligar pods.

### 3. Cachear erros e exceções

**Problema:** `cache.get(key)` lança exceção quando o DB está fora. Cache armazena o null/exceção. Por 10 minutos, todas as requests falham mesmo após o DB se recuperar.

**Solução:** Nunca cachear resultados de exceção. Em caso de erro, deixar o cache sem entrada (próxima request tenta novamente).

### 4. Alta cardinalidade em chaves de cache

**Problema:** Chave = `"user:" + userId + ":orders:" + orderId` — cardinalidade de bilhões. Redis usa memória indefinidamente.

**Solução:** Definir TTLs curtos para chaves de alta cardinalidade. Usar SCAN periódico para verificar crescimento do keyspace.

### 5. Serialização lenta no caminho crítico

**Problema:** `ObjectOutputStream` (Java serialization) para serializar objetos no Redis — 10–100x mais lento que JSON, que é 3–5x mais lento que Protobuf/Kryo.

**Solução:** Para cache distribuído de alta frequência, usar Kryo (módulo 3.8.2) ou MessagePack. Cachear o JSON pré-serializado quando o objeto é gerado.

---

## 8. Conexões com Outros Módulos

- **1.8.3 (Caching Basics):** Fundação dos padrões cache-aside, write-through, write-behind
- **3.8.2 (Serialização):** Escolha de codec de serialização para valores no Redis
- **4.1.1 (Arquitetura):** Localidade de dados — cache é fundamental para reduzir latência de rede
- **4.3.3 (Database Performance):** Cache elimina as queries N+1 antes de chegar ao banco
- **4.4.3 (Incident Management):** Cache stampede é causa comum de incidentes de performance

---

## 9. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Cache só vale com hit rate > 70% — medir sempre antes de declarar sucesso
- Arquitetura L1 (Caffeine, sub-ms) + L2 (Redis, 1–5ms) maximiza hit rate e controla custo de rede
- Thundering herd é o maior risco de operação de cache — mitigar com single-loading, stale-while-revalidate ou probabilistic early expiration
- Invalidação distribuída via Redis pub/sub mantém coerência entre pods
- Monitorar: hit rate por camada, latência de miss, evictions, fragmentação de memória Redis

**Próximo módulo:** 4.3.1 — Kubernetes Performance detalhará como resource quotas, HPA/VPA e scheduling decisions impactam a performance observada nos módulos anteriores.
