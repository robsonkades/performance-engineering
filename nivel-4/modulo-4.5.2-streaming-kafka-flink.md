# Módulo 4.5.2 — Streaming em Escala: Kafka Streams e Apache Flink Performance

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Dimensionar Kafka Streams para throughput de 1M+ eventos/segundo com latência sub-segundo
- Configurar estado local (RocksDB) e estado distribuído de forma eficiente
- Diagnosticar e resolver backpressure em pipelines de Flink
- Implementar exactly-once semantics sem comprometer performance
- Medir e otimizar checkpointing, watermarking e windowing em sistemas de streaming

**Pré-requisitos:** Módulos 4.1.3 (capacity planning), 4.3.3 (database performance), 4.2.3 (cache)

---

## 2. Kafka Streams: Internals e Performance

### Arquitetura de performance do Kafka Streams

```
Kafka Topic (input)
    │
    ▼
Stream Thread 1 ──── Task 1 (partition 0) ──── RocksDB State Store
Stream Thread 2 ──── Task 2 (partition 1) ──── RocksDB State Store  
Stream Thread N ──── Task N (partition N-1) ── RocksDB State Store
    │
    ▼
Kafka Topic (output)
```

Cada partition → 1 task → processamento single-threaded e ordenado. Paralelismo = número de partitions.

### Configuração para alto throughput

```java
// KafkaStreamsHighThroughput.java

import org.apache.kafka.streams.*;
import org.apache.kafka.streams.kstream.*;
import java.util.*;
import java.time.Duration;

public class OrderProcessingTopology {
    
    public static KafkaStreams build(String bootstrapServers) {
        Properties props = new Properties();
        props.put(StreamsConfig.APPLICATION_ID_CONFIG, "order-processor");
        props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        
        // Performance: número de stream threads (≤ número de partitions)
        props.put(StreamsConfig.NUM_STREAM_THREADS_CONFIG, 
            Runtime.getRuntime().availableProcessors());
        
        // Performance: batch de processamento
        // Não fazer commit a cada mensagem — agrupar em batches
        props.put(StreamsConfig.COMMIT_INTERVAL_MS_CONFIG, 1000);  // commit a cada 1s
        
        // RocksDB: cache para state stores
        // Default: 50MB por estado — aumentar se processando estado grande
        props.put(StreamsConfig.ROCKSDB_CONFIG_SETTER_CLASS_CONFIG, 
            RocksDBPerfConfig.class.getName());
        
        // Producer: otimizações de throughput
        props.put(StreamsConfig.PRODUCER_PREFIX + "batch.size", 65536);      // 64KB
        props.put(StreamsConfig.PRODUCER_PREFIX + "linger.ms", 5);          // agrupa por 5ms
        props.put(StreamsConfig.PRODUCER_PREFIX + "compression.type", "lz4"); // compressão
        props.put(StreamsConfig.PRODUCER_PREFIX + "buffer.memory", 67108864); // 64MB buffer
        
        // Consumer: leitura em batch
        props.put(StreamsConfig.CONSUMER_PREFIX + "fetch.min.bytes", 65536);  // 64KB mínimo por fetch
        props.put(StreamsConfig.CONSUMER_PREFIX + "fetch.max.wait.ms", 100);
        props.put(StreamsConfig.CONSUMER_PREFIX + "max.poll.records", 1000);  // 1000 records por poll
        
        // Exactly-once: custo de ~20% em throughput — usar apenas quando necessário
        // props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
        // At-least-once (default): maior throughput, mensagens duplicadas possíveis
        props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.AT_LEAST_ONCE);
        
        StreamsBuilder builder = new StreamsBuilder();
        
        // Topologia de processamento
        KStream<String, Order> orders = builder.stream(
            "order-events",
            Consumed.with(Serdes.String(), OrderSerde.instance())
        );
        
        // Filtro e transformação (stateless — máximo throughput)
        KStream<String, OrderConfirmation> confirmations = orders
            .filter((key, order) -> order.getAmount() > 0)
            .mapValues(order -> new OrderConfirmation(
                order.getId(),
                order.getCustomerId(),
                "CONFIRMED",
                System.currentTimeMillis()
            ));
        
        // Agregação com estado local (RocksDB)
        KTable<String, CustomerOrderStats> customerStats = orders
            .groupByKey(Grouped.with(Serdes.String(), OrderSerde.instance()))
            .aggregate(
                CustomerOrderStats::new,
                (customerId, order, stats) -> stats.update(order),
                Materialized.<String, CustomerOrderStats, KeyValueStore<Bytes, byte[]>>as("customer-stats-store")
                    .withKeySerde(Serdes.String())
                    .withValueSerde(CustomerOrderStatsSerde.instance())
            );
        
        // Output
        confirmations.to("order-confirmations", 
            Produced.with(Serdes.String(), ConfirmationSerde.instance()));
        
        return new KafkaStreams(builder.build(), props);
    }
}

// Configuração de RocksDB para performance
class RocksDBPerfConfig implements org.apache.kafka.streams.state.RocksDBConfigSetter {
    
    @Override
    public void setConfig(String storeName, Options options, Map<String, Object> configs) {
        // Aumentar block cache (padrão: 8MB por store — muito pequeno)
        BlockBasedTableConfig tableConfig = new BlockBasedTableConfig();
        tableConfig.setBlockCacheSize(64 * 1024 * 1024L);  // 64MB por store
        tableConfig.setBlockSize(16 * 1024);                // blocos de 16KB
        tableConfig.setCacheIndexAndFilterBlocks(true);     // cache de índice em RAM
        options.setTableFormatConfig(tableConfig);
        
        // Write buffer: tamanho do buffer em memória antes de flush para SST
        options.setWriteBufferSize(64 * 1024 * 1024L);  // 64MB
        options.setMaxWriteBufferNumber(3);              // até 3 write buffers
        
        // Compaction: background compression (não bloqueia reads/writes)
        options.setMaxBackgroundJobs(4);
        options.setCompactionStyle(CompactionStyle.LEVEL);
        
        // Bloom filters: reduz false positives em lookups de chaves inexistentes
        tableConfig.setFilterPolicy(new BloomFilter(10));
    }
}
```

### Monitoramento de Kafka Streams via JMX

```python
# kafka_streams_monitor.py

import json
import subprocess
from typing import Dict

def get_streams_metrics(app_id: str, pod_name: str) -> Dict:
    """
    Busca métricas de Kafka Streams via JMX Prometheus Exporter.
    Requer que o pod tenha o exporter configurado.
    """
    
    key_metrics = {
        # Throughput
        "process_rate": f'kafka_streams_stream_task_metrics_process_rate{{application_id="{app_id}"}}',
        
        # Latência de processamento
        "process_latency_p99": f'kafka_streams_stream_task_metrics_process_latency_p99{{application_id="{app_id}"}}',
        
        # Commit latência (directly related to commit.interval.ms)
        "commit_latency_p99": f'kafka_streams_stream_thread_metrics_commit_latency_p99{{application_id="{app_id}"}}',
        
        # Lag do consumer (backpressure indicator)
        "consumer_lag": f'kafka_consumer_records_lag{{group_id="{app_id}"}}',
        
        # RocksDB stats
        "rocksdb_block_cache_hit_rate": f'kafka_streams_rocksdb_metrics_block_cache_hit_rate{{application_id="{app_id}"}}',
        
        # State store operations
        "state_store_put_rate": f'kafka_streams_rocksdb_metrics_put_rate{{application_id="{app_id}"}}',
        "state_store_get_rate": f'kafka_streams_rocksdb_metrics_get_rate{{application_id="{app_id}"}}',
    }
    
    # Alertas baseados em métricas
    alerts = []
    
    # Consumer lag alto = processamento não acompanha produção (backpressure!)
    lag_query = f'sum(kafka_consumer_records_lag{{group_id="{app_id}"}})'
    # if lag > 100000: "BACKPRESSURE: consumer lag > 100k records"
    
    # Process latency alta = processamento lento
    # if p99 > 1000ms: "SLOW PROCESSING: P99 > 1s"
    
    # Block cache hit rate baixo = muitas leituras em disco
    # if hit_rate < 0.7: "ROCKSDB: Block cache hit rate < 70% — aumentar cache size"
    
    return {
        "metrics": key_metrics,
        "alerts": alerts
    }


def calculate_required_partitions(
    target_throughput_per_sec: int,
    max_processing_time_ms: float,
    current_throughput_per_partition: int
) -> Dict:
    """
    Calcula número ideal de partitions para um topic Kafka Streams.
    """
    # Throughput por partition é limitado pelo tempo de processamento
    # e pelo tamanho do batch
    effective_throughput_per_partition = min(
        current_throughput_per_partition,
        1000 / max_processing_time_ms * 100  # records/sec assumindo batch de 100
    )
    
    required_partitions = target_throughput_per_sec / effective_throughput_per_partition
    # Arredondar para próxima potência de 2 (melhor para rebalancing)
    import math
    recommended = 2 ** math.ceil(math.log2(required_partitions))
    
    return {
        "required_partitions": int(math.ceil(required_partitions)),
        "recommended_partitions": recommended,
        "stream_threads_per_instance": min(recommended, 
            Runtime_getRuntime_availableProcessors()),
        "instances_needed": max(1, int(math.ceil(recommended / 
            Runtime_getRuntime_availableProcessors()))),
    }


Runtime_getRuntime_availableProcessors = lambda: 8  # simulado
```

---

## 3. Apache Flink: Streaming com Estado Complexo

### Configuração de performance do Flink

```java
// FlinkOrderAnalytics.java — pipeline de analytics com estado gerenciado

import org.apache.flink.streaming.api.*;
import org.apache.flink.streaming.api.environment.StreamExecutionEnvironment;
import org.apache.flink.streaming.api.datastream.*;
import org.apache.flink.streaming.api.windowing.time.Time;
import org.apache.flink.streaming.api.windowing.windows.*;
import org.apache.flink.api.common.state.*;
import org.apache.flink.api.common.functions.*;
import org.apache.flink.configuration.Configuration;

public class OrderAnalyticsPipeline {
    
    public static void main(String[] args) throws Exception {
        // Configurar environment com otimizações
        Configuration config = new Configuration();
        
        // Checkpointing: persistência do estado
        config.setString("execution.checkpointing.interval", "30s");
        config.setString("execution.checkpointing.mode", "AT_LEAST_ONCE");  // vs EXACTLY_ONCE
        config.setString("execution.checkpointing.max-concurrent-checkpoints", "1");
        
        // State backend: RocksDB para estado grande (> memória disponível)
        config.setString("state.backend", "rocksdb");
        config.setString("state.backend.incremental", "true");  // checkpoint incremental
        config.setString("state.checkpoints.dir", "s3://my-bucket/flink-checkpoints");
        
        // Network: buffer de rede para throughput
        config.setString("taskmanager.network.memory.fraction", "0.2");
        config.setString("taskmanager.network.memory.min", "64mb");
        config.setString("taskmanager.network.memory.max", "1gb");
        
        // Managed memory para RocksDB (separado do heap JVM)
        config.setString("taskmanager.memory.managed.fraction", "0.3");  // 30% para estado
        
        StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment(config);
        env.setParallelism(16);  // 16 parallel tasks por operação
        
        // Source: Kafka com at-least-once
        DataStream<Order> orders = env.addSource(
            new FlinkKafkaConsumer<>("order-events", new OrderDeserializer(),
                kafkaConsumerProps())
        ).uid("kafka-source").name("Kafka Source");
        
        // Processamento stateless: filtro e mapeamento (alto throughput)
        DataStream<Order> validOrders = orders
            .filter(order -> order.getAmount() > 0)
            .uid("filter-valid")
            .name("Filter Valid Orders");
        
        // Windowing: agregação por janela de tempo (stateful)
        DataStream<CustomerStats> stats = validOrders
            .keyBy(Order::getCustomerId)
            .window(TumblingEventTimeWindows.of(Time.minutes(1)))
            .aggregate(new OrderAggregator(), new CustomerStatsMapper())
            .uid("customer-stats-window")
            .name("Customer Stats (1min)");
        
        // Estado gerenciado: detecção de fraude com estado por usuário
        DataStream<FraudAlert> alerts = validOrders
            .keyBy(Order::getCustomerId)
            .process(new FraudDetectionFunction())
            .uid("fraud-detection")
            .name("Fraud Detection");
        
        // Sink
        stats.addSink(new FlinkKafkaProducer<>("customer-stats", 
            new CustomerStatsSerializer(), kafkaProducerProps()))
            .uid("stats-sink");
        
        env.execute("Order Analytics Pipeline");
    }
    
    // Função stateful para detecção de fraude
    static class FraudDetectionFunction extends KeyedProcessFunction<String, Order, FraudAlert> {
        
        // Estado Flink: gerenciado e checkpointed automaticamente
        private ValueState<CustomerProfile> profileState;
        private ListState<Order> recentOrdersState;
        
        @Override
        public void open(Configuration parameters) {
            profileState = getRuntimeContext().getState(
                new ValueStateDescriptor<>("customer-profile", CustomerProfile.class)
            );
            
            // TTL automático para limpar estado antigo (evita crescimento infinito)
            StateTtlConfig ttlConfig = StateTtlConfig.newBuilder(org.apache.flink.api.common.time.Time.hours(24))
                .setUpdateType(StateTtlConfig.UpdateType.OnCreateAndWrite)
                .setStateVisibility(StateTtlConfig.StateVisibility.NeverReturnExpired)
                .build();
            
            recentOrdersState = getRuntimeContext().getListState(
                new ListStateDescriptor<Order>("recent-orders", Order.class)
                    // TTL aplicado via StateDescriptor
            );
        }
        
        @Override
        public void processElement(Order order, Context ctx, Collector<FraudAlert> out) throws Exception {
            CustomerProfile profile = profileState.value();
            if (profile == null) {
                profile = new CustomerProfile(order.getCustomerId());
            }
            
            // Verificação de velocidade: muitos orders em curto período
            List<Order> recent = new ArrayList<>();
            for (Order o : recentOrdersState.get()) {
                if (o.getTimestamp() > order.getTimestamp() - 60_000) {  // últimos 60s
                    recent.add(o);
                }
            }
            
            if (recent.size() >= 10) {
                out.collect(new FraudAlert(
                    order.getCustomerId(),
                    "VELOCITY_CHECK_FAILED",
                    recent.size() + " orders em 60 segundos"
                ));
            }
            
            // Atualizar estado
            recent.add(order);
            recentOrdersState.update(recent);
            profile.update(order);
            profileState.update(profile);
        }
    }
}
```

### Diagnóstico de backpressure em Flink

```python
# flink_backpressure_analyzer.py

import requests
from typing import List, Dict

FLINK_REST_URL = "http://flink-jobmanager:8081"

def analyze_backpressure(job_id: str) -> Dict:
    """
    Analisa backpressure no Flink via REST API.
    Backpressure = um operador está processando mais lento que a source produz.
    """
    # Obter vertices (operadores) do job
    vertices_resp = requests.get(f"{FLINK_REST_URL}/jobs/{job_id}/vertices").json()
    
    results = []
    
    for vertex in vertices_resp.get("vertices", []):
        vertex_id = vertex["id"]
        vertex_name = vertex["name"]
        
        # Verificar backpressure deste vertex
        bp_resp = requests.get(
            f"{FLINK_REST_URL}/jobs/{job_id}/vertices/{vertex_id}/backpressure"
        ).json()
        
        bp_level = bp_resp.get("backpressure-level", "ok")
        bp_ratio = bp_resp.get("ratio", 0)
        
        result = {
            "vertex": vertex_name,
            "backpressure_level": bp_level,
            "backpressure_ratio": bp_ratio,
            "subtasks": vertex.get("parallelism", 0),
        }
        
        if bp_level != "ok":
            # Analisar métricas do vertex lento
            metrics_resp = requests.get(
                f"{FLINK_REST_URL}/jobs/{job_id}/vertices/{vertex_id}/metrics",
                params={"get": "numRecordsInPerSecond,numRecordsOutPerSecond,cpuLoad"}
            ).json()
            
            result["metrics"] = {m["id"]: m["value"] for m in metrics_resp}
            result["recommendation"] = diagnose_backpressure(result)
        
        results.append(result)
    
    # Identificar o vertex mais lento (causa raiz do backpressure)
    bottleneck = max(
        [r for r in results if r["backpressure_level"] != "ok"],
        key=lambda r: r["backpressure_ratio"],
        default=None
    )
    
    return {
        "job_id": job_id,
        "has_backpressure": any(r["backpressure_level"] != "ok" for r in results),
        "bottleneck": bottleneck,
        "all_vertices": results,
    }

def diagnose_backpressure(vertex_info: dict) -> str:
    """Diagnostica a causa do backpressure em um vertex."""
    metrics = vertex_info.get("metrics", {})
    
    in_rate = float(metrics.get("numRecordsInPerSecond", 0))
    out_rate = float(metrics.get("numRecordsOutPerSecond", 0))
    cpu_load = float(metrics.get("cpuLoad", 0))
    
    if cpu_load > 0.9:
        return (f"CPU saturada ({cpu_load:.0%}). "
                "Aumentar paralelismo ou otimizar a lógica de processamento.")
    
    if in_rate > 0 and out_rate < in_rate * 0.5:
        return (f"Taxa de saída ({out_rate:.0f}/s) muito menor que entrada ({in_rate:.0f}/s). "
                "Verificar: I/O bloqueante, chamadas externas síncronas, ou estado RocksDB lento.")
    
    return ("Backpressure sem causa clara. "
            "Verificar: checkpointing lento, GC pauses, ou network congestion.")
```

---

## 4. Watermarks e Windowing: Performance e Correção

```java
// WatermarkConfiguration.java — trade-off entre latência e completude

import org.apache.flink.api.common.eventtime.*;
import java.time.Duration;

public class WatermarkStrategies {
    
    // Estratégia 1: Latência máxima (para dados bem ordenados)
    // Latência de saída: ~maxOutOfOrderness após último evento
    public static WatermarkStrategy<Order> lowLatency() {
        return WatermarkStrategy
            .<Order>forBoundedOutOfOrderness(Duration.ofSeconds(5))  // 5s de tolerância a atraso
            .withTimestampAssigner((order, recordTimestamp) -> order.getTimestamp())
            .withIdleness(Duration.ofSeconds(30));  // declare idle se sem eventos por 30s
    }
    
    // Estratégia 2: Alta completude (para dados com muito atraso de rede)
    // Latência de saída: ~maxOutOfOrderness maior → mais dados incluídos
    public static WatermarkStrategy<Order> highCompleteness() {
        return WatermarkStrategy
            .<Order>forBoundedOutOfOrderness(Duration.ofMinutes(2))  // 2min de tolerância
            .withTimestampAssigner((order, recordTimestamp) -> order.getTimestamp());
    }
    
    // Estratégia 3: Personalizada baseada em SLO
    // Emite watermark periódico com base no percentil dos timestamps recebidos
    public static WatermarkStrategy<Order> sloAware(Duration maxAllowedLatency) {
        return WatermarkStrategy.forGenerator(ctx -> new PercentileWatermarkGenerator(maxAllowedLatency))
            .withTimestampAssigner((order, ts) -> order.getTimestamp());
    }
    
    static class PercentileWatermarkGenerator implements WatermarkGenerator<Order> {
        private final long maxOutOfOrdernessMs;
        private long maxTimestampSeen = Long.MIN_VALUE;
        
        public PercentileWatermarkGenerator(Duration maxAllowedLatency) {
            this.maxOutOfOrdernessMs = maxAllowedLatency.toMillis();
        }
        
        @Override
        public void onEvent(Order event, long eventTimestamp, WatermarkOutput output) {
            maxTimestampSeen = Math.max(maxTimestampSeen, eventTimestamp);
        }
        
        @Override
        public void onPeriodicEmit(WatermarkOutput output) {
            output.emitWatermark(new Watermark(maxTimestampSeen - maxOutOfOrdernessMs - 1));
        }
    }
}
```

---

## 5. Laboratório Prático

### Lab 4.5.2: Kafka Streams com Monitoramento de Performance

```bash
# Parte 1: Setup de ambiente local com Docker Compose

cat > docker-compose-streaming.yml << 'EOF'
version: '3.8'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    depends_on: [zookeeper]
    ports:
      - "9092:9092"
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_NUM_PARTITIONS: 16
      KAFKA_DEFAULT_REPLICATION_FACTOR: 1

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
EOF

docker-compose -f docker-compose-streaming.yml up -d

# Parte 2: Criar topics
kafka-topics.sh --create --topic order-events \
  --partitions 16 --replication-factor 1 \
  --bootstrap-server localhost:9092

kafka-topics.sh --create --topic order-confirmations \
  --partitions 16 --replication-factor 1 \
  --bootstrap-server localhost:9092

# Parte 3: Gerar carga e monitorar throughput
kafka-producer-perf-test.sh \
  --topic order-events \
  --num-records 1000000 \
  --record-size 512 \
  --throughput 50000 \
  --producer-props bootstrap.servers=localhost:9092 \
  --print-metrics

# Parte 4: Monitorar consumer lag (backpressure indicator)
watch -n 2 "kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe --group order-processor"

# Parte 5: Medir efeito do commit.interval.ms no throughput
for COMMIT_MS in 100 500 1000 5000; do
  echo "Testando commit.interval.ms=$COMMIT_MS..."
  # Rodaria o pipeline com a configuração e mediria throughput
done
```

---

## 6. Erros Comuns e Como Evitá-los

### 1. Estado Flink sem TTL (crescimento infinito)

**Problema:** `ValueState` ou `ListState` sem TTL configurado acumula estado por meses → OOM ou performance degradada no RocksDB.

**Solução:** Sempre configurar `StateTtlConfig` com TTL apropriado para o caso de uso.

### 2. Kafka Streams com exactly-once sem necessidade

**Problema:** `EXACTLY_ONCE_V2` reduz throughput em 20-40% e aumenta latência — mas a aplicação é idempotente por design (chave de deduplicação no banco).

**Solução:** Usar `AT_LEAST_ONCE` com idempotência na lógica de negócio. Reservar exactly-once apenas para casos onde duplicatas são realmente problemáticas.

### 3. Watermark com tolerância muito baixa

**Problema:** `forBoundedOutOfOrderness(Duration.ofSeconds(1))` com rede que introduz delays de até 5s → 40% dos eventos chegam "atrasados" e são descartados.

**Solução:** Medir a distribuição real de atraso de eventos com métricas antes de definir o watermark. O P99 do atraso é o ponto de partida para o maxOutOfOrderness.

### 4. RocksDB sem cache dimensionado

**Problema:** RocksDB com block cache padrão de 50MB (default do Kafka Streams 3.x) para um state store de 10GB → >90% de leituras vão para disco → latência de processamento alta.

**Solução:** `RocksDBConfigSetter` com block cache = ~10-20% do estado esperado.

---

## 7. Conexões com Outros Módulos

- **4.3.3 (Database):** State stores do Flink/Kafka Streams compartilham conceitos com DB storage
- **4.1.2 (SLO):** Watermark tolerance deve ser calibrada com o SLO de latência de processamento
- **3.8.2 (Serialização):** Formato de serialização dos records Kafka impacta diretamente o throughput

---

## 8. Resumo e Próximos Passos

**Conceitos fundamentais:**
- Kafka Streams: paralelismo = número de partitions; thread pool = número de partitions (máximo útil)
- RocksDB dimensionamento correto (block cache, write buffer) é o fator mais crítico para performance de estado
- Flink backpressure é detectado via REST API e indica o operador gargalo
- Watermark tolerance = trade-off entre latência de saída e completude dos dados

**Próximo módulo:** 4.5.3 — Trading Systems: Latência Determinística e Kernel Bypass abordará o caso extremo de sistemas que precisam de latência sub-microssegundo.
