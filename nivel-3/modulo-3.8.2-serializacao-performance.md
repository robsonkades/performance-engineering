# Módulo 3.8.2 — Serialização Performance: Protobuf, Kryo e Cap'n Proto

## 1. Motivação

Java Serialization nativa é lenta, verbosa, e insegura (vulnerável a desserialização remota de objetos). Em sistemas de alta performance — Kafka com 1M mensagens/s, gRPC com 100K req/s, caches distribuídos — a escolha do formato de serialização pode ser a diferença entre 50µs e 500µs por operação.

Este módulo avalia os formatos mais relevantes para JVM: **Protocol Buffers** (gRPC, Google padrão), **Kryo** (cache, Spark), **Cap'n Proto** (zero-copy, C++ interop), e **MessagePack/FlatBuffers** — com benchmarks reais e guia de escolha.

---

## 2. Modelo Mental

```
TRADE-OFFS DE SERIALIZAÇÃO:

              Velocidade   Tamanho   Schema   Linguagens   Legibilidade
  JSON        ★★☆☆☆       ★★☆☆☆     ✗        ✓✓✓         ★★★★★
  Java Serial ★☆☆☆☆       ★☆☆☆☆     ✗        Java only    ☆☆☆☆☆
  Kryo        ★★★★☆       ★★★☆☆     ✗        JVM only     ☆☆☆☆☆
  MessagePack ★★★☆☆       ★★★★☆     ✗        ✓✓✓         ★★★☆☆
  Protobuf    ★★★★☆       ★★★★★     ✓        ✓✓✓         ★★☆☆☆
  FlatBuffers ★★★★★       ★★★★☆     ✓        ✓✓✓         ★☆☆☆☆
  Cap'n Proto ★★★★★       ★★★★☆     ✓        ✓✓✓         ★☆☆☆☆
  Avro        ★★★☆☆       ★★★★★     ✓        ✓✓✓         ★★☆☆☆
  
Velocidade: serialização + desserialização
Tamanho: bytes no wire
Schema: validação em compile time
```

---

## 3. Mecânica Interna

### 3.1 Protocol Buffers — Schema Compilation

```protobuf
// order.proto
syntax = "proto3";
option java_package = "com.example.proto";
option java_outer_classname = "OrderProtos";

message Order {
  string order_id = 1;         // field number 1 (tag)
  string tenant_id = 2;
  repeated OrderItem items = 3;
  double total_value = 4;
  OrderStatus status = 5;
  int64 created_at_epoch_ms = 6;
}

message OrderItem {
  string product_id = 1;
  int32 quantity = 2;
  double unit_price = 3;
}

enum OrderStatus {
  PENDING = 0;
  CONFIRMED = 1;
  SHIPPED = 2;
  DELIVERED = 3;
}
```

```bash
# Gerar código Java:
protoc --java_out=src/main/java order.proto

# Maven plugin alternativo:
# <plugin><groupId>com.github.os72</groupId>
#         <artifactId>protoc-jar-maven-plugin</artifactId></plugin>
```

```java
// Uso com Protobuf 3
import com.example.proto.OrderProtos.*;

// Serialização
Order order = Order.newBuilder()
    .setOrderId("ORD-001")
    .setTenantId("acme")
    .addItems(OrderItem.newBuilder()
        .setProductId("PROD-001")
        .setQuantity(2)
        .setUnitPrice(49.99)
        .build())
    .setTotalValue(99.98)
    .setStatus(OrderStatus.CONFIRMED)
    .setCreatedAtEpochMs(System.currentTimeMillis())
    .build();

byte[] bytes = order.toByteArray();  // serializa
// Tamanho: muito compacto (VarInt encoding, no field names)

// Desserialização
Order restored = Order.parseFrom(bytes);

// Codificação Protobuf (wire format):
// field_number << 3 | wire_type
// Int32/Int64: VarInt (1-10 bytes)
// String/bytes: length-delimited (length VarInt + bytes)
// Double: 64 bits fixo
```

### 3.2 Kryo — Serialização Rápida sem Schema

```java
// Kryo: rápido, sem schema, JVM only
// Usado por: Apache Spark, Kafka Streams (custom ser), Hazelcast

// Dependência: com.esotericsoftware:kryo:5.5.0

import com.esotericsoftware.kryo.*;
import com.esotericsoftware.kryo.io.*;

// IMPORTANTE: Kryo NÃO é thread-safe — use ThreadLocal ou pool
ThreadLocal<Kryo> KRYO_TL = ThreadLocal.withInitial(() -> {
    Kryo kryo = new Kryo();
    kryo.setRegistrationRequired(false);  // registra classes automaticamente
    // OU: registrar explicitamente (mais rápido, sem overhead de class name)
    kryo.register(Order.class, 1);
    kryo.register(OrderItem.class, 2);
    kryo.register(java.util.ArrayList.class, 3);
    return kryo;
});

// Serialização
public byte[] serialize(Object obj) {
    Kryo kryo = KRYO_TL.get();
    try (Output output = new Output(256, -1)) {  // initial size, unlimited expansion
        kryo.writeClassAndObject(output, obj);
        return output.toBytes();
    }
}

// Desserialização
public Object deserialize(byte[] bytes) {
    Kryo kryo = KRYO_TL.get();
    try (Input input = new Input(bytes)) {
        return kryo.readClassAndObject(input);
    }
}

// Com buffer pool (para alto throughput)
// Reutilizar Output/Input evita alocação de arrays
```

### 3.3 Cap'n Proto — Zero-Copy Deserialization

```
Cap'n Proto: "Time has no master"
  Filosofia: parse = memcpy
             Ler campo = offset em buffer (sem decode!)
             
  Tradição: Java serializa → bytes → deserializa → objeto
  Cap'n Proto: encode uma vez → buffer → ler campos DIRETAMENTE do buffer
  
  Para JVM: overhead de serialização é muito baixo
  Mas: desserialização é ZERO — apenas offset arithmetic
  Ideal quando: receber mensagem mas usar apenas alguns campos
  
  Limitação Java: acesso via gerado API (não tão idiomático)
  
Comparação:
  Protobuf: parse() = copiar campos para objeto Java = muitas alocações
  Cap'n Proto: parse() = validar header = 1 alocação (o wrapper)
               ler campo = aritmética de offset no buffer
```

### 3.4 Avro — Schema Evolution e Kafka

```java
// Avro: esquema separado da mensagem, evolução de schema gerenciada
// Padrão no ecossistema Kafka + Schema Registry

// Schema (avro IDL ou JSON):
/*
{
  "type": "record",
  "name": "Order",
  "fields": [
    {"name": "order_id", "type": "string"},
    {"name": "tenant_id", "type": "string"},
    {"name": "total_value", "type": "double"},
    {"name": "status", "type": {"type": "enum", "name": "Status",
      "symbols": ["PENDING", "CONFIRMED", "SHIPPED"]}}
  ]
}
*/

// Schema Registry garante compatibilidade entre producer e consumer
// Writer schema → encoded in message (compact ID)
// Reader schema → retrieved from registry for deserialization
// Field additions/removals gerenciados pelo framework

// Confluent Kafka Avro Serializer:
// producer.setValueSerializer(KafkaAvroSerializer.class)
// consumer.setValueDeserializer(KafkaAvroDeserializer.class)
```

---

## 4. Observar

### 4.1 Benchmark de Serialização

```java
// SerializationBenchmark.java (JMH)
import org.openjdk.jmh.annotations.*;
import com.google.protobuf.*;
import com.esotericsoftware.kryo.*;
import com.fasterxml.jackson.databind.*;

@BenchmarkMode({Mode.Throughput, Mode.AverageTime})
@State(Scope.Thread)
public class SerializationBenchmark {
    
    // POJO representando uma ordem
    public static class OrderPojo {
        public String orderId;
        public String tenantId;
        public double totalValue;
        public List<ItemPojo> items;
        // ... construtores, getters
    }
    
    static final ObjectMapper JSON_MAPPER = new ObjectMapper();
    static final ThreadLocal<Kryo> KRYO = ThreadLocal.withInitial(Kryo::new);
    
    OrderPojo sampleOrder;
    byte[] sampleBytes; // para benchmark de deserialização
    
    @Setup
    public void setup() throws Exception {
        sampleOrder = createSampleOrder();
        sampleBytes = JSON_MAPPER.writeValueAsBytes(sampleOrder);  // para deser benchmark
    }
    
    @Benchmark
    public byte[] jsonSerialize() throws Exception {
        return JSON_MAPPER.writeValueAsBytes(sampleOrder);
    }
    
    @Benchmark
    public OrderPojo jsonDeserialize() throws Exception {
        return JSON_MAPPER.readValue(sampleBytes, OrderPojo.class);
    }
    
    @Benchmark
    public byte[] kryoSerialize() {
        Kryo kryo = KRYO.get();
        try (Output out = new Output(512, -1)) {
            kryo.writeObject(out, sampleOrder);
            return out.toBytes();
        }
    }
    
    @Benchmark
    public byte[] protobufSerialize() {
        return buildProtoOrder().toByteArray();
    }
    
    @Benchmark
    public OrderProtos.Order protobufDeserialize() throws Exception {
        return OrderProtos.Order.parseFrom(sampleBytes);
    }
    
    OrderProtos.Order buildProtoOrder() {
        return OrderProtos.Order.newBuilder()
            .setOrderId(sampleOrder.orderId)
            .setTenantId(sampleOrder.tenantId)
            .setTotalValue(sampleOrder.totalValue)
            .build();
    }
    
    OrderPojo createSampleOrder() {
        OrderPojo o = new OrderPojo();
        o.orderId = "ORD-001234567890";
        o.tenantId = "acme-corp";
        o.totalValue = 1234.56;
        o.items = List.of(/* ... */);
        return o;
    }
}
```

---

## 5. Medir

### 5.1 SerializationLab

```java
// SerializationLab.java
// Compile: javac -cp kryo-5.5.0.jar:protobuf-java-3.25.0.jar SerializationLab.java

import com.esotericsoftware.kryo.*;
import com.esotericsoftware.kryo.io.*;
import com.google.protobuf.*;

import java.io.*;
import java.util.*;

public class SerializationLab {
    
    // POJO
    static class Order implements Serializable {
        String orderId, tenantId;
        double totalValue;
        List<String> productIds;
        
        Order(String id, String tenant, double total, List<String> products) {
            this.orderId = id; this.tenantId = tenant;
            this.totalValue = total; this.productIds = products;
        }
        Order() {}  // para Kryo
    }
    
    static final int ITERATIONS = 100_000;
    static final ThreadLocal<Kryo> KRYO = ThreadLocal.withInitial(() -> {
        Kryo k = new Kryo();
        k.register(Order.class, 10);
        k.register(ArrayList.class, 11);
        k.register(String.class, 12);
        return k;
    });
    
    public static void main(String[] args) throws Exception {
        Order sample = new Order("ORD-001", "acme", 1234.56, 
            Arrays.asList("PROD-001", "PROD-002", "PROD-003"));
        
        System.out.printf("Benchmarking serialization (%,d iterations)%n%n", ITERATIONS);
        
        // 1. Java built-in serialization
        benchmarkJava(sample);
        
        // 2. Kryo
        benchmarkKryo(sample);
        
        // 3. Manual (baseline — simula Protobuf-like)
        benchmarkManual(sample);
        
        System.out.println("\nNota: Protobuf requer .proto + codegen, não demonstrado aqui.");
        System.out.println("Resultado esperado: Kryo ~10× mais rápido que Java serial,");
        System.out.println("                    Protobuf ~5× menor payload que Java serial");
    }
    
    static void benchmarkJava(Order sample) throws Exception {
        // Warm-up
        for (int i = 0; i < 1000; i++) javaRoundTrip(sample);
        
        byte[] bytes = javaSerialize(sample);
        long start = System.nanoTime();
        for (int i = 0; i < ITERATIONS; i++) javaRoundTrip(sample);
        long elapsed = System.nanoTime() - start;
        
        System.out.printf("Java Serialization:%n");
        System.out.printf("  Size: %,d bytes%n", bytes.length);
        System.out.printf("  Throughput: %,d ops/s%n%n", 
            (long)(ITERATIONS * 1e9 / elapsed));
    }
    
    static void benchmarkKryo(Order sample) {
        // Warm-up
        for (int i = 0; i < 1000; i++) kryoRoundTrip(sample);
        
        byte[] bytes = kryoSerialize(sample);
        long start = System.nanoTime();
        for (int i = 0; i < ITERATIONS; i++) kryoRoundTrip(sample);
        long elapsed = System.nanoTime() - start;
        
        System.out.printf("Kryo:%n");
        System.out.printf("  Size: %,d bytes%n", bytes.length);
        System.out.printf("  Throughput: %,d ops/s%n%n",
            (long)(ITERATIONS * 1e9 / elapsed));
    }
    
    static void benchmarkManual(Order sample) throws Exception {
        // Serialização manual simples (similar em speed ao Protobuf)
        byte[] bytes = manualSerialize(sample);
        long start = System.nanoTime();
        for (int i = 0; i < ITERATIONS; i++) {
            byte[] b = manualSerialize(sample);
            manualDeserialize(b);
        }
        long elapsed = System.nanoTime() - start;
        
        System.out.printf("Manual (DataOutput):%n");
        System.out.printf("  Size: %,d bytes%n", bytes.length);
        System.out.printf("  Throughput: %,d ops/s%n",
            (long)(ITERATIONS * 1e9 / elapsed));
    }
    
    // Helpers
    static byte[] javaSerialize(Order o) throws Exception {
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        new ObjectOutputStream(baos).writeObject(o);
        return baos.toByteArray();
    }
    
    static void javaRoundTrip(Order o) throws Exception {
        byte[] bytes = javaSerialize(o);
        new ObjectInputStream(new ByteArrayInputStream(bytes)).readObject();
    }
    
    static byte[] kryoSerialize(Order o) {
        Output out = new Output(256, -1);
        KRYO.get().writeObject(out, o);
        return out.toBytes();
    }
    
    static void kryoRoundTrip(Order o) {
        byte[] bytes = kryoSerialize(o);
        Input in = new Input(bytes);
        KRYO.get().readObject(in, Order.class);
    }
    
    static byte[] manualSerialize(Order o) throws Exception {
        ByteArrayOutputStream baos = new ByteArrayOutputStream(64);
        DataOutputStream dos = new DataOutputStream(baos);
        dos.writeUTF(o.orderId);
        dos.writeUTF(o.tenantId);
        dos.writeDouble(o.totalValue);
        dos.writeInt(o.productIds.size());
        for (String id : o.productIds) dos.writeUTF(id);
        return baos.toByteArray();
    }
    
    static Order manualDeserialize(byte[] bytes) throws Exception {
        DataInputStream dis = new DataInputStream(new ByteArrayInputStream(bytes));
        String orderId = dis.readUTF();
        String tenantId = dis.readUTF();
        double total = dis.readDouble();
        int count = dis.readInt();
        List<String> products = new ArrayList<>(count);
        for (int i = 0; i < count; i++) products.add(dis.readUTF());
        return new Order(orderId, tenantId, total, products);
    }
}
```

---

## 6. Tuning

### 6.1 Protobuf com Buffer Reuse

```java
// Reutilizar buffers evita alocação em hot path
// Para Protobuf em alta frequência:

// RUIM: cria ByteArrayOutputStream a cada serialização
byte[] bytes = order.toByteArray();  // aloca array interno + output

// BOM: pre-alocar CodedOutputStream
private final byte[] BUFFER = new byte[64 * 1024];

byte[] serialize(Order order) {
    int size = order.getSerializedSize();
    if (size > BUFFER.length) return order.toByteArray(); // fallback
    
    CodedOutputStream cos = CodedOutputStream.newInstance(BUFFER, 0, size);
    order.writeTo(cos);
    return Arrays.copyOf(BUFFER, size);
    // Ainda aloca para o resultado, mas reutiliza o buffer de trabalho
}

// Para ZERO alocação: escreva diretamente no output stream do socket
void serializeToStream(Order order, OutputStream out) throws IOException {
    order.writeTo(out);  // sem array intermediário
}
```

### 6.2 Kryo com Pool de Objetos

```java
// Pool de Kryo instances para alto throughput concorrente
import com.esotericsoftware.kryo.util.*;

KryoPool kryoPool = new KryoPool.Builder(() -> {
    Kryo kryo = new Kryo();
    kryo.register(Order.class, 10);
    kryo.register(ArrayList.class, 11);
    kryo.setReferences(false);  // desabilita rastreamento de referências (mais rápido)
    kryo.setRegistrationRequired(true);  // mais rápido que reflection
    return kryo;
}).softReferences().build();  // pool com soft references (GC pode limpar)

// Uso thread-safe:
public byte[] serialize(Object obj) {
    Kryo kryo = kryoPool.borrow();
    try {
        Output output = new Output(256, -1);
        kryo.writeClassAndObject(output, obj);
        return output.toBytes();
    } finally {
        kryoPool.release(kryo);
    }
}
```

### 6.3 Guia de Escolha por Caso de Uso

```
Kafka (inter-service, alta taxa):
  → Avro + Schema Registry (evolução de schema, Confluent ecosystem)
  → Protobuf (Google/gRPC ecosystem, menor tamanho)
  → Evite: JSON (parsing lento), Java Serialization (inseguro)

gRPC (microservices):
  → Protobuf (integrado, gerador de código, streaming)

Cache distribuído (Redis, Hazelcast, Memcached):
  → Kryo (mais rápido, JVM-only, acceptable para caches internos)
  → MessagePack (se múltiplas linguagens acessam o cache)
  → Evite: Java Serialization (versioning hell)

Evento de Analytics / Data Lake:
  → Avro ou Parquet (schema evolution, columnar storage)

RPC interno de alta performance:
  → Cap'n Proto ou FlatBuffers (zero-copy, menor latência)
  → Protobuf (mais adoção, boa performance)
```

---

## 7. Anti-Patterns

### 7.1 Java Serialization em Produção

```java
// NUNCA use Java Serialization nativa para comunicação entre sistemas:
// 1. Vulnerabilidade de desserialização (CVE hall of fame)
// 2. Performance terrível (introspection + ObjectInputStream lento)
// 3. Fragilidade de versioning (serialVersionUID hell)
// 4. Tamanho inflado (class name, field names no wire)

// Se você vê isso em código novo, é red flag:
ObjectOutputStream oos = new ObjectOutputStream(out);
oos.writeObject(myObject);
// ↑ Não em 2024+

// Substituição imediata: Kryo (interno), Protobuf (externo), Jackson (JSON)
```

### 7.2 Kryo sem Registro de Classes

```java
// RUIM: sem registro (usa class name = mais bytes, mais lento)
Kryo kryo = new Kryo();
kryo.setRegistrationRequired(false);  // detecta automaticamente
// Class name "com.example.very.long.package.OrderObject" vai no wire!

// BOM: registrar classes com IDs numéricos
Kryo kryo = new Kryo();
kryo.register(Order.class, 10);        // 1 byte no wire
kryo.register(OrderItem.class, 11);    // vs ~60 bytes de class name
kryo.setRegistrationRequired(true);    // falha explícito se não registrado

// ATENÇÃO: IDs devem ser estáveis entre versões!
// Se mudar a ordem de registro → dados existentes ficam incompatíveis
```

---

## 8. War Stories

### 8.1 Kafka com JSON: CPU Saturada

**Contexto:** Pipeline Kafka de analytics — 500K mensagens/s. CPU dos consumidores: 90%. Latência end-to-end: 800ms. Target: 200ms.

**Profiler:** 65% do CPU em `com.fasterxml.jackson.databind.ObjectMapper.readValue()`

**Migração para Avro:**
```
JSON payload (sample): 1.2KB por mensagem
Avro payload (mesmo dado): 280 bytes por mensagem (4.3× menor)
```

**Resultado:**
- CPU: 90% → 35% (Jackson → Avro deserialization)
- Throughput: 500K/s → 1.8M/s (mesmo hardware)
- Latência E2E: 800ms → 160ms

**Lição:** JSON é conveniente mas caro. Para pipelines de alta taxa, usar formato binário com schema (Avro, Protobuf) é não-negociável.

### 8.2 Kryo com Serialização Incompatível

**Contexto:** Cache distribuído com Hazelcast usando Kryo. Deploy de nova versão → 30% das operações de cache com `ClassCastException`.

**Root cause:** Nova versão adicionou um campo `String category` à classe `Product`. Kryo sem registro explícito incluía a estrutura da classe no formato. Versão antiga deserializando dados escritos pela nova versão falhava.

**Fix:** Versionamento explícito + migration:
```java
// Versão 2: adiciona @FieldSerializer.Bind para compatibilidade
kryo.addDefaultSerializer(Product.class, VersionFieldSerializer.class);
// OU: usar serializer customizado com versionamento
// OU: migrar para Protobuf (schema evolution nativo)
```

**Lição:** Kryo é rápido mas frágil para dados persistidos/distribuídos entre versões. Para dados que sobrevivem além de uma sessão JVM, use formato com schema evolution (Avro, Protobuf).

---

## 9. Lab Prático

**Exercícios:**
1. Execute `SerializationLab` — qual é o speedup de Kryo vs Java serial?
2. Compare tamanhos: Java serial vs Kryo vs manual
3. Adicione um campo à classe `Order` e tente desserializar dados antigos com Kryo
4. Adicione `protobuf-java` e implemente o mesmo benchmark com Protobuf
5. Meça throughput de 1M mensagens em Kafka local com JSON vs Avro

---

## 10. Leitura Canônica

- **Protocol Buffers developer guide:** protobuf.dev/programming-guides/
- **Kryo documentation:** github.com/EsotericSoftware/kryo
- **Cap'n Proto:** capnproto.org/language.html
- **Avro + Schema Registry:** docs.confluent.io/platform/current/schema-registry/
- **jvm-serializers benchmark:** github.com/eishay/jvm-serializers — referência clássica
- **Aleksey Shipilev — JVM Anatomy Quarks: Object Sizes** — custos de objetos Java

---

## 11. Auto-Avaliação

1. Por que Java Serialization nativa não deve ser usada para comunicação entre serviços?
2. Qual a principal vantagem do Cap'n Proto sobre o Protobuf em termos de performance?
3. Por que Kryo sem registro de classes pode ser problemático em dados distribuídos?
4. Em qual cenário Avro é superior ao Protobuf?
5. O que é "schema evolution" e por que é importante em sistemas de longa duração?

<details>
<summary>Gabarito</summary>

1. Três razões principais: **(a) Segurança**: Java Serialization é uma das vulnerabilidades mais exploradas na história do Java. Desserializar dados de fontes não confiáveis pode executar código arbitrário (gadget chains). **(b) Performance**: ObjectInputStream usa reflexão pesada para reconstruir objetos, verificação de `serialVersionUID`, processamento de metadados de classe no stream — 10-50× mais lento que alternativas binárias. **(c) Fragilidade de versioning**: adição/remoção de campos ou mudança de `serialVersionUID` quebra compatibilidade com dados existentes sem mecanismo de migração natural.

2. Cap'n Proto usa um layout de mensagem que é diretamente endereçável em memória — o processo de "parse" consiste apenas em validar o header e guardar um ponteiro para o buffer. Ler um campo é simplesmente aritmética de offset no buffer, sem copiar dados para objetos Java intermediários. Protobuf requer parse completo: ler todos os campos VarInt, alocar objetos Java para cada mensagem/submensagem, copiar strings. Se você recebe uma mensagem de 10 campos mas usa apenas 2, Cap'n Proto lê apenas esses 2 campos; Protobuf parseia todos os 10.

3. Sem registro explícito, Kryo inclui o nome completo da classe no formato binário (ex: `com.example.Product`). Se você adiciona um campo à classe, a estrutura muda, mas o nome é o mesmo — Kryo pode não detectar a incompatibilidade e desserializar silenciosamente com dados errados nos campos. Além disso, refatoração (renomear classe, mover de pacote) quebra dados existentes. Com registro explícito, o ID numérico identifica a classe, mas a estrutura ainda precisa ser compatível ou versionada manualmente.

4. Avro é superior ao Protobuf quando: **(a) Schema evolution gerenciada por um broker central**: Avro + Confluent Schema Registry permite produtores e consumidores com schemas diferentes coexistir, com políticas de compatibilidade (BACKWARD, FORWARD, FULL) verificadas automaticamente. **(b) Ecossistema Kafka + Hadoop**: Avro é o formato nativo do ecossistema Confluent e integra com Spark, Flink, Hive nativamente. **(c) Schema dinâmico em runtime**: Avro permite trabalhar com schemas desconhecidos em compile time usando `GenericRecord`, útil para ferramentas genéricas de processamento de dados.

5. Schema evolution é a capacidade de modificar o formato de serialização (adicionar, remover, renomear campos, mudar tipos) sem quebrar sistemas que usam versões anteriores do schema. Em sistemas de longa duração (anos), inevitavelmente os modelos de dados mudam. Sem schema evolution: cada mudança requer migração sincronizada de todos os producers e consumers (impossível em microsserviços), ou dados antigos ficam incompatíveis. Com schema evolution (Avro BACKWARD, Protobuf forward-compatibility): producers podem adicionar campos novos e consumers antigos os ignoram; consumers novos podem fornecer defaults para campos ausentes em dados antigos.

</details>
