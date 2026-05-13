# Módulo 4.5.1 — Performance de ML Inference em JVM

## 1. Objetivos de Aprendizagem

Ao concluir este módulo, você será capaz de:

- Avaliar trade-offs entre DJL, ONNX Runtime e TorchServe para inferência em JVM
- Otimizar throughput e latência de inference com batching e hardware acceleration
- Configurar thread pools e paralelismo para workloads CPU-bound e GPU-bound
- Medir e otimizar o overhead de preprocessing e postprocessing em Java
- Implementar padrões de degradação graciosa quando modelos estão sobrecarregados

**Pré-requisitos:** Módulos 4.1.1 (arquitetura), 4.2.2 (gRPC), 4.3.1 (Kubernetes)

---

## 2. O Ecossistema de ML Inference na JVM

### Opções disponíveis em 2025

```
DJL (Deep Java Library) — Apache 2.0
  Suporte: PyTorch, MXNet, TensorFlow, ONNX, LLM (via TGI)
  Vantagem: API Java nativa, integração com Spring Boot
  Desvantagem: overhead de JNI para engines nativas
  Ideal para: serviços Java que precisam de inferência embedded

ONNX Runtime Java API
  Suporte: qualquer modelo exportado para ONNX (PyTorch, TensorFlow, SKLearn)
  Vantagem: otimizações de runtime (graph fusion, quantization), multi-hardware
  Desvantagem: requer exportação para ONNX, limitações em modelos dinâmicos
  Ideal para: modelos de classicação/ranking em latência crítica

TorchServe
  Suporte: modelos PyTorch nativos
  Comunicação: REST ou gRPC
  Vantagem: modelo management, batching automático, A/B testing
  Desvantagem: latência de rede adicional (sidecar ou serviço separado)
  Ideal para: modelos grandes, multi-GPU, gerenciamento de versões

Triton Inference Server (NVIDIA)
  Suporte: TensorRT, ONNX, PyTorch, TensorFlow
  Vantagem: GPU optimization, dynamic batching, ensemble models
  Comunicação: gRPC/REST
  Ideal para: cargas GPU-intensive, múltiplos modelos

Tabela de latência de inferência (ResNet-50, imagem 224×224):
  ONNX Runtime CPU (quantized): ~3ms P50
  DJL PyTorch CPU: ~8ms P50
  TorchServe (sidecar): ~12ms P50 (inclui 4ms de rede)
  TorchServe GPU (T4): ~1ms P50
```

---

## 3. DJL: Integração Nativa com JVM

### Setup e configuração de performance

```java
// MLInferenceService.java — DJL com otimizações de performance

import ai.djl.*;
import ai.djl.inference.*;
import ai.djl.modality.cv.*;
import ai.djl.modality.cv.transform.*;
import ai.djl.modality.Classifications;
import ai.djl.repository.zoo.*;
import ai.djl.translate.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class ImageClassificationService {
    
    private final Predictor<Image, Classifications> predictor;
    private final ExecutorService inferenceExecutor;
    
    // Métricas de inferência
    private final AtomicLong totalInferences = new AtomicLong();
    private final AtomicLong totalLatencyNs = new AtomicLong();
    
    public ImageClassificationService() throws Exception {
        // Configurar DJL para melhor performance
        System.setProperty("ai.djl.pytorch.num_interop_threads", "1");     // 1 thread para operações interop
        System.setProperty("ai.djl.pytorch.num_threads", 
            String.valueOf(Runtime.getRuntime().availableProcessors() / 2)); // metade das CPUs para OMP
        
        // Carregar modelo (cache automático na primeira execução)
        ZooModel<Image, Classifications> model = ModelZoo.loadModel(
            Criteria.builder()
                .optApplication(Application.CV.IMAGE_CLASSIFICATION)
                .setTypes(Image.class, Classifications.class)
                .optFilter("backbone", "resnet50")
                .optFilter("dataset", "imagenet")
                // Configurar otimizações de engine
                .optOption("mapLocation", "true")  // mmap para carregamento rápido
                .build()
        );
        
        // Predictor NÃO é thread-safe — criar pool de predictors
        this.predictor = model.newPredictor();  // thread-local em uso real
        
        // Thread pool dedicado para inferência (separado do pool de I/O)
        this.inferenceExecutor = Executors.newFixedThreadPool(
            Runtime.getRuntime().availableProcessors() / 2,
            r -> new Thread(r, "inference-worker")
        );
    }
    
    // Pool de predictors para thread safety
    private final ConcurrentLinkedQueue<Predictor<Image, Classifications>> predictorPool = 
        new ConcurrentLinkedQueue<>();
    
    public CompletableFuture<ClassificationResult> classify(byte[] imageBytes) {
        return CompletableFuture.supplyAsync(() -> {
            Predictor<Image, Classifications> pred = predictorPool.poll();
            if (pred == null) {
                try {
                    pred = createNewPredictor();
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            }
            
            try {
                long start = System.nanoTime();
                
                Image image = ImageFactory.getInstance().fromInputStream(
                    new java.io.ByteArrayInputStream(imageBytes)
                );
                
                Classifications classifications = pred.predict(image);
                long latencyNs = System.nanoTime() - start;
                
                totalInferences.incrementAndGet();
                totalLatencyNs.addAndGet(latencyNs);
                
                return new ClassificationResult(
                    classifications.best().getClassName(),
                    classifications.best().getProbability(),
                    latencyNs / 1_000_000  // ms
                );
                
            } catch (Exception e) {
                throw new RuntimeException("Inference failed", e);
            } finally {
                predictorPool.offer(pred);  // devolver ao pool
            }
        }, inferenceExecutor);
    }
    
    // Batching para maior throughput
    public List<ClassificationResult> classifyBatch(List<byte[]> images) throws Exception {
        Predictor<Image, Classifications> pred = predictorPool.poll();
        if (pred == null) pred = createNewPredictor();
        
        try {
            List<Image> imageList = new ArrayList<>();
            for (byte[] bytes : images) {
                imageList.add(ImageFactory.getInstance().fromInputStream(
                    new java.io.ByteArrayInputStream(bytes)
                ));
            }
            
            long start = System.nanoTime();
            List<Classifications> results = pred.batchPredict(imageList);
            long batchLatencyMs = (System.nanoTime() - start) / 1_000_000;
            
            System.out.printf("Batch de %d: %dms total, %.1fms/imagem%n",
                images.size(), batchLatencyMs, (double) batchLatencyMs / images.size());
            
            return IntStream.range(0, results.size())
                .mapToObj(i -> new ClassificationResult(
                    results.get(i).best().getClassName(),
                    results.get(i).best().getProbability(),
                    batchLatencyMs / images.size()
                ))
                .toList();
        } finally {
            predictorPool.offer(pred);
        }
    }
    
    private Predictor<Image, Classifications> createNewPredictor() throws Exception {
        // Cria novo predictor (thread-safe de criação, mas não de uso)
        throw new UnsupportedOperationException("Implementar com modelo compartilhado");
    }
    
    record ClassificationResult(String label, double confidence, long latencyMs) {}
}
```

---

## 4. ONNX Runtime: Máxima Performance para CPU

```java
// OnnxInferenceService.java — ONNX Runtime com quantização e otimizações

import ai.onnxruntime.*;
import java.util.*;
import java.util.concurrent.*;
import java.nio.*;

public class OnnxTextClassifier {
    
    private final OrtSession session;
    private final OrtEnvironment env;
    
    public OnnxTextClassifier(String modelPath) throws OrtException {
        this.env = OrtEnvironment.getEnvironment();
        
        // Configurações de performance do ONNX Runtime
        OrtSession.SessionOptions opts = new OrtSession.SessionOptions();
        
        // Nível de otimização do graph (mais agressivo = mais startup, melhor runtime)
        opts.setOptimizationLevel(OrtSession.SessionOptions.OptLevel.ALL_OPT);
        
        // Número de threads para operações intra-op (dentro de um nó do grafo)
        opts.setIntraOpNumThreads(Runtime.getRuntime().availableProcessors() / 2);
        
        // Threads para operações inter-op (paralelismo entre nós do grafo)
        opts.setInterOpNumThreads(2);
        
        // Provider de execução (CPU otimizado por padrão, CUDA se disponível)
        // opts.addCUDA(0);  // GPU 0 — descomente se tiver GPU
        
        // Habilitar otimizações de memória
        opts.setMemoryPatternOptimization(true);
        
        this.session = env.createSession(modelPath, opts);
        
        System.out.println("ONNX Model loaded. Inputs: " + session.getInputNames());
        System.out.println("ONNX Model loaded. Outputs: " + session.getOutputNames());
    }
    
    public float[] classify(long[] inputIds, long[] attentionMask) throws OrtException {
        // Criar tensors de entrada
        long[] shape = {1, inputIds.length};  // batch=1, sequence_length
        
        try (OnnxTensor inputTensor = OnnxTensor.createTensor(env, 
                 LongBuffer.wrap(inputIds), shape);
             OnnxTensor maskTensor = OnnxTensor.createTensor(env, 
                 LongBuffer.wrap(attentionMask), shape)) {
            
            Map<String, OnnxTensor> inputs = Map.of(
                "input_ids", inputTensor,
                "attention_mask", maskTensor
            );
            
            try (OrtSession.Result result = session.run(inputs)) {
                // Extrair logits da saída
                float[][] logits = (float[][]) result.get(0).getValue();
                return softmax(logits[0]);
            }
        }
    }
    
    // Batch inference para maior throughput
    public float[][] classifyBatch(List<long[]> inputIds, List<long[]> masks) throws OrtException {
        int batchSize = inputIds.size();
        int seqLen = inputIds.get(0).length;
        
        // Criar tensors de batch flat (batchSize × seqLen)
        long[] flatInputIds = new long[batchSize * seqLen];
        long[] flatMasks = new long[batchSize * seqLen];
        
        for (int i = 0; i < batchSize; i++) {
            System.arraycopy(inputIds.get(i), 0, flatInputIds, i * seqLen, seqLen);
            System.arraycopy(masks.get(i), 0, flatMasks, i * seqLen, seqLen);
        }
        
        long[] shape = {batchSize, seqLen};
        
        try (OnnxTensor inputTensor = OnnxTensor.createTensor(env, 
                 LongBuffer.wrap(flatInputIds), shape);
             OnnxTensor maskTensor = OnnxTensor.createTensor(env, 
                 LongBuffer.wrap(flatMasks), shape);
             OrtSession.Result result = session.run(Map.of(
                 "input_ids", inputTensor,
                 "attention_mask", maskTensor))) {
            
            float[][] logits = (float[][]) result.get(0).getValue();
            float[][] probs = new float[batchSize][];
            for (int i = 0; i < batchSize; i++) {
                probs[i] = softmax(logits[i]);
            }
            return probs;
        }
    }
    
    private float[] softmax(float[] logits) {
        float maxLogit = logits[0];
        for (float l : logits) maxLogit = Math.max(maxLogit, l);
        
        float sum = 0;
        float[] exp = new float[logits.length];
        for (int i = 0; i < logits.length; i++) {
            exp[i] = (float) Math.exp(logits[i] - maxLogit);
            sum += exp[i];
        }
        for (int i = 0; i < exp.length; i++) exp[i] /= sum;
        return exp;
    }
}
```

---

## 5. Batching Dinâmico para Máximo Throughput

```java
// DynamicBatcher.java — acumula requests e processa em batch

import java.util.*;
import java.util.concurrent.*;

public class DynamicBatcher<Input, Output> {
    
    private final int maxBatchSize;
    private final long maxWaitMs;  // aguarda no máximo N ms para acumular um batch
    private final java.util.function.Function<List<Input>, List<Output>> batchInference;
    
    private final BlockingQueue<PendingRequest<Input, Output>> queue;
    private final Thread batchProcessor;
    
    public DynamicBatcher(
        int maxBatchSize,
        long maxWaitMs,
        java.util.function.Function<List<Input>, List<Output>> batchInference
    ) {
        this.maxBatchSize = maxBatchSize;
        this.maxWaitMs = maxWaitMs;
        this.batchInference = batchInference;
        this.queue = new ArrayBlockingQueue<>(maxBatchSize * 10);
        
        this.batchProcessor = new Thread(this::processBatches, "batch-processor");
        this.batchProcessor.setDaemon(true);
        this.batchProcessor.start();
    }
    
    public CompletableFuture<Output> infer(Input input) {
        CompletableFuture<Output> future = new CompletableFuture<>();
        
        if (!queue.offer(new PendingRequest<>(input, future))) {
            // Fila cheia — responder imediatamente (backpressure)
            future.completeExceptionally(
                new RejectedExecutionException("Inference queue is full")
            );
        }
        
        return future;
    }
    
    private void processBatches() {
        while (!Thread.currentThread().isInterrupted()) {
            List<PendingRequest<Input, Output>> batch = new ArrayList<>(maxBatchSize);
            
            // Aguarda primeiro item com timeout
            try {
                PendingRequest<Input, Output> first = queue.poll(maxWaitMs, TimeUnit.MILLISECONDS);
                if (first == null) continue;
                batch.add(first);
                
                // Drena o máximo possível sem esperar
                queue.drainTo(batch, maxBatchSize - 1);
                
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
            
            // Processar o batch
            List<Input> inputs = batch.stream().map(r -> r.input).toList();
            
            try {
                List<Output> outputs = batchInference.apply(inputs);
                
                for (int i = 0; i < batch.size(); i++) {
                    batch.get(i).future.complete(outputs.get(i));
                }
                
            } catch (Exception e) {
                // Falha no batch — notifica todos
                for (PendingRequest<Input, Output> req : batch) {
                    req.future.completeExceptionally(e);
                }
            }
        }
    }
    
    record PendingRequest<I, O>(I input, CompletableFuture<O> future) {}
}


// Uso:
public class RecommendationService {
    
    private final DynamicBatcher<UserContext, List<Product>> batcher;
    
    public RecommendationService(OnnxRecommendationModel model) {
        this.batcher = new DynamicBatcher<>(
            32,       // batch até 32 requests
            10,       // aguarda no máximo 10ms para acumular
            contexts -> model.inferBatch(contexts)  // chamada em batch ao modelo
        );
    }
    
    public CompletableFuture<List<Product>> recommend(UserContext ctx) {
        return batcher.infer(ctx);
    }
}
```

---

## 6. Monitoramento de Performance de Inference

```python
# ml_inference_monitor.py — métricas e alertas para sistemas de ML

from prometheus_client import Histogram, Counter, Gauge, start_http_server
import time

# Métricas específicas para ML inference
inference_latency = Histogram(
    'ml_inference_duration_seconds',
    'Latência de inferência de ML',
    ['model_name', 'model_version', 'batch_size_bucket'],
    buckets=[0.001, 0.005, 0.010, 0.025, 0.050, 0.100, 0.250, 0.500, 1.0, 2.5]
)

inference_batch_size = Histogram(
    'ml_inference_batch_size',
    'Tamanho do batch de inferência',
    ['model_name'],
    buckets=[1, 2, 4, 8, 16, 32, 64, 128]
)

inference_queue_depth = Gauge(
    'ml_inference_queue_depth',
    'Profundidade da fila de inferência',
    ['model_name']
)

model_memory_bytes = Gauge(
    'ml_model_memory_bytes',
    'Memória usada pelo modelo',
    ['model_name']
)

inference_errors = Counter(
    'ml_inference_errors_total',
    'Total de erros de inferência',
    ['model_name', 'error_type']
)

# SLO específico para ML: throughput e latência
INFERENCE_SLO = {
    'image_classifier': {'p99_ms': 50, 'min_throughput_rps': 100},
    'text_classifier': {'p99_ms': 20, 'min_throughput_rps': 500},
    'recommender': {'p99_ms': 100, 'min_throughput_rps': 1000},
}

class MLPerformanceReporter:
    def __init__(self, model_name: str, version: str):
        self.model_name = model_name
        self.version = version
        self.latencies = []
        self.start_time = time.time()
    
    def record_inference(self, latency_ms: float, batch_size: int):
        self.latencies.append(latency_ms)
        
        bucket = "1" if batch_size == 1 else f"{2**(batch_size.bit_length()-1)}"
        inference_latency.labels(
            model_name=self.model_name,
            model_version=self.version,
            batch_size_bucket=bucket
        ).observe(latency_ms / 1000)
        
        inference_batch_size.labels(model_name=self.model_name).observe(batch_size)
    
    def check_slo_compliance(self) -> dict:
        if not self.latencies:
            return {"status": "no_data"}
        
        sorted_latencies = sorted(self.latencies)
        n = len(sorted_latencies)
        p99 = sorted_latencies[int(n * 0.99)]
        
        elapsed = time.time() - self.start_time
        throughput = n / elapsed if elapsed > 0 else 0
        
        slo = INFERENCE_SLO.get(self.model_name, {})
        
        return {
            "p99_ms": p99,
            "throughput_rps": throughput,
            "p99_ok": p99 < slo.get('p99_ms', float('inf')),
            "throughput_ok": throughput >= slo.get('min_throughput_rps', 0),
            "total_inferences": n,
        }
```

---

## 7. Laboratório Prático

### Lab 4.5.1: Comparativo de Performance de Inference

```java
// InferenceBenchmark.java — JMH benchmark de diferentes abordagens

import org.openjdk.jmh.annotations.*;
import java.util.concurrent.TimeUnit;
import java.util.List;

@State(Scope.Benchmark)
@BenchmarkMode({Mode.Throughput, Mode.AverageTime})
@OutputTimeUnit(TimeUnit.MILLISECONDS)
@Warmup(iterations = 3, time = 10)
@Measurement(iterations = 5, time = 15)
@Fork(1)
public class InferenceBenchmark {
    
    private OnnxTextClassifier onnxModel;
    private DynamicBatcher<long[], float[]> batcher;
    
    private long[] sampleInput;
    private long[] sampleMask;
    
    @Setup
    public void setup() throws Exception {
        onnxModel = new OnnxTextClassifier("models/text-classifier.onnx");
        batcher = new DynamicBatcher<>(16, 5, batch -> {
            // batch inference implementation
            return List.of();
        });
        
        // Input de 128 tokens (típico para text classification)
        sampleInput = new long[128];
        sampleMask = new long[128];
        java.util.Arrays.fill(sampleMask, 1L);
    }
    
    @Benchmark
    public float[] singleInference() throws Exception {
        return onnxModel.classify(sampleInput, sampleMask);
    }
    
    @Benchmark
    @Threads(16)  // 16 threads concorrentes
    public float[] concurrentInference() throws Exception {
        return onnxModel.classify(sampleInput, sampleMask);
    }
    
    @Benchmark
    public float[][] batchInference() throws Exception {
        List<long[]> batch = List.of(sampleInput, sampleInput, sampleInput, sampleInput,
                                     sampleInput, sampleInput, sampleInput, sampleInput);
        List<long[]> masks = List.of(sampleMask, sampleMask, sampleMask, sampleMask,
                                     sampleMask, sampleMask, sampleMask, sampleMask);
        return onnxModel.classifyBatch(batch, masks);
    }
    
    /*
    Resultados esperados (CPU, modelo BERT tiny quantizado):
    
    Benchmark                    Thrpt (req/s)  AvgTime
    singleInference              85.3           11.7ms
    concurrentInference          420.1          38.0ms (16 threads, escala bem)
    batchInference (batch=8)     510.8          15.7ms (8 req em 15ms = 63/s/thread)
    
    Conclusão: batching aumenta throughput mas não latência por request
    Para SLO de latência: single inference ou batch pequeno (≤ 4)
    Para SLO de throughput: batch grande (≥ 16) + dynamic batching
    */
}
```

---

## 8. Erros Comuns e Como Evitá-los

### 1. Predictor compartilhado sem sincronização

**Problema:** `Predictor` do DJL não é thread-safe. Compartilhar entre threads causa ConcurrentModificationException ou resultados incorretos.

**Solução:** Pool de Predictors (um por thread), ou ThreadLocal<Predictor>.

### 2. Tensors não fechados (memory leak nativo)

**Problema:** ONNX Runtime usa memória nativa. `OnnxTensor` sem `.close()` → memory leak fora do heap Java.

**Solução:** Sempre usar try-with-resources para OnnxTensor e OrtSession.Result.

### 3. Batch size fixo sem calibração

**Problema:** Batch de 64 foi "escolhido" sem medir — na prática, P99 de latência está 300ms acima do SLO.

**Solução:** Calibrar batch size com JMH: medir P99 latência para batch=1,2,4,8,16,32,64. Escolher o maior que mantém P99 dentro do SLO.

### 4. Modelo em memória sem warm-up

**Problema:** Primeira inference após carregamento demora 10x mais (JIT do ONNX Runtime não aquecido).

**Solução:** Warm-up de 50-100 inferences no `@PostConstruct` antes de aceitar tráfego.

---

## 9. Conexões com Outros Módulos

- **4.3.1 (Kubernetes):** Modelos ML precisam de GPU node selectors e resource limits específicos
- **4.3.2 (Cloud):** GPU instances (p3, g4, g5 no AWS) têm perfil de custo diferente de compute
- **3.4.2 (SIMD/Vector API):** Preprocessing de features pode usar Vector API para aceleração CPU

---

## 10. Resumo e Próximos Passos

**Conceitos fundamentais:**
- ONNX Runtime com quantização INT8 oferece melhor latência/throughput em CPU — escolha default para modelos clássicos
- DJL oferece melhor integração com o ecossistema Java — útil quando a equipe não tem expertise Python em produção
- Dynamic batching é fundamental para maximizar throughput sem comprometer SLO de latência
- Predictors DJL e sessões ONNX são recursos não-GC — thread safety e fechamento explícito são obrigatórios

**Próximo módulo:** 4.5.2 — Streaming em Escala: Kafka Streams e Flink Performance abordará processamento de eventos em alta escala com Java.
