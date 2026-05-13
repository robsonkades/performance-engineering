# Módulo 3.6.2 — Continuous Profiling: Pyroscope e Parca

## 1. Motivação

Profiling tradicional é reativo: você percebe um problema, conecta um profiler, coleta dados, analisa. Mas o problema pode ser intermitente, reproduzível apenas em produção com carga real, ou cumulativo ao longo de semanas.

**Continuous Profiling** coleta perfis constantemente em produção com overhead baixo (<1%), armazena historicamente, e permite análise retroativa. Quando o P99 piora na terça-feira às 14h, você pergunta: "o que estava quente às 14h de terça?" — e tem a resposta.

**Pyroscope** (agora parte do Grafana) e **Parca** (CNCF) são as principais soluções open-source. Este módulo ensina a instrumentar aplicações Java e usar esses dados para diagnóstico de regressões de performance.

---

## 2. Modelo Mental

```
PROFILING TRADICIONAL:
  problema detectado → conecta profiler → coleta 5 min → desconecta → analisa
  ✗ O problema pode ter passado
  ✗ Profiler intrusivo pode mudar comportamento
  ✗ Sem histórico para comparação

CONTINUOUS PROFILING:
  app ──(amostras contínuas ~10ms)──→ profiler agent → servidor → storage
                                                                     │
  query: "flame graph de ontem 14h-15h"  ←──────────────────────────┘
         "compare semana atual vs semana passada"
         "qual método regrediu com deploy de segunda?"

OVERHEAD TÍPICO:
  CPU profiling: ~1-2% CPU overhead
  Allocation profiling: ~1-5% dependendo da taxa de alocação
  Memory: ~few KB por snapshot comprimido

GRANULARIDADE TEMPORAL:
  amostras: a cada 10-100ms
  agregação: por janela de 15s ou 30s
  retenção: dias a semanas (configurável)
```

---

## 3. Mecânica Interna

### 3.1 Como Funciona o Pyroscope Agent para Java

```
Pyroscope Java SDK:
  1. Usa async-profiler como engine de profiling nativo
  2. async-profiler: AsyncGetCallTrace (sem safepoint bias)
                     Allocation profiling via JVMTI callbacks
                     Lock profiling via JVMTI MonitorContendedEnter
  
  3. Coleta stack traces em intervalos (padrão: 10ms wall time)
  4. Comprime stacks em formato "collapsed" (stackframes separados por ;)
  5. Envia para servidor Pyroscope via HTTP em janelas de 15s
  
  Formato enviado (collapsed stacks):
  com.example.App.main;com.example.Service.process;com.example.DB.query 42
  com.example.App.main;com.example.Service.compute 18
  # número = quantidade de amostras neste stack
  
  Servidor Pyroscope:
  - Armazena em banco de dados time-series (Badger / Phlare)
  - Indexa por: app name, timestamp, profiling type, labels
  - Disponibiliza via UI Grafana ou API para query
```

### 3.2 Parca — Arquitetura CNCF

```
Parca (CNCF, baseado em pprof):
  
  Parca Agent: coleta profiles via eBPF (sem agent na JVM!)
    - CPU: eBPF sampling (não precisa de JVMTI)
    - Funciona para qualquer linguagem (Go, Rust, C, Python, Java)
    - JVM: usa perf-map para resolver símbolos JIT
    
  Parca Server: armazena profiles em formato pprof
    - FrostDB: columnar DB de series temporais para profiles
    - Query: filtros por namespace, pod, container (k8s-native)
    - Comparação: diff entre dois intervalos de tempo
    
  OpenTelemetry Profiles (JEP em progresso):
  - Padrão emergente para profiles no ecossistema OTel
  - Exportador Java para OTLP profiles
```

### 3.3 Labels e Contexto Dinâmico

```java
// Labels permitem correlacionar profiles com contexto de negócio
// "qual tenant está causando CPU alta?"
// "qual endpoint é mais caro?"

// Pyroscope Java SDK:
import io.pyroscope.javaagent.api.*;
import io.pyroscope.labels.api.*;

// Label dinâmica por request:
try (Scope s = LabelsWrapper.of(
    new Labels.Builder()
        .add("tenant", tenantId)
        .add("endpoint", "/api/orders")
        .add("user_tier", "premium")
        .build())) {
    processRequest(request);
    // Todos os samples dentro deste try-with-resources
    // terão as labels tenant, endpoint, user_tier
}

// No Pyroscope UI: filtrar por tenant="acme" para ver apenas
// o flame graph de requests do tenant ACME
```

---

## 4. Observar

### 4.1 Setup do Pyroscope (Docker Compose)

```yaml
# docker-compose.yml para ambiente de desenvolvimento

version: '3'
services:
  pyroscope:
    image: grafana/pyroscope:latest
    ports:
      - "4040:4040"    # UI
      - "4040:4040"    # API
    command:
      - "server"
      - "--config.file=/etc/pyroscope/config.yaml"
    volumes:
      - ./pyroscope-config.yaml:/etc/pyroscope/config.yaml
      - pyroscope-data:/var/lib/pyroscope

  app:
    image: openjdk:21-jdk
    environment:
      PYROSCOPE_SERVER_ADDRESS: "http://pyroscope:4040"
      PYROSCOPE_APPLICATION_NAME: "my-java-app"
      PYROSCOPE_PROFILING_INTERVAL: "10ms"
    # Adicionar agent ao classpath

volumes:
  pyroscope-data:
```

```yaml
# pyroscope-config.yaml
storage:
  backend: filesystem
  filesystem:
    dir: /var/lib/pyroscope
```

### 4.2 Instrumentação Java com Pyroscope SDK

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.pyroscope</groupId>
    <artifactId>agent</artifactId>
    <version>0.13.0</version>
</dependency>
```

```java
// PyroscopeSetup.java — configuração de startup
import io.pyroscope.javaagent.*;
import io.pyroscope.javaagent.config.*;

public class PyroscopeSetup {
    
    public static void configure() {
        Config config = new Config.Builder()
            .setApplicationName("order-service")
            .setServerAddress(System.getenv().getOrDefault(
                "PYROSCOPE_SERVER_ADDRESS", "http://localhost:4040"))
            .setProfilingInterval(Duration.ofMillis(10))
            // Tipos de profiling habilitados:
            .addProfilingType(EventType.cpu)          // CPU time
            .addProfilingType(EventType.wall)         // wall clock (inclui I/O wait)
            .addProfilingType(EventType.alloc)        // allocation
            .addProfilingType(EventType.lock)         // lock contention
            // Labels estáticas (por instância):
            .setLabels(Map.of(
                "env", System.getenv().getOrDefault("ENVIRONMENT", "local"),
                "region", System.getenv().getOrDefault("AWS_REGION", "unknown"),
                "version", BuildInfo.VERSION
            ))
            .build();
        
        PyroscopeAgent.start(config);
    }
}
```

### 4.3 Integração com Spring Boot

```java
// Interceptor para labels por request
@Component
public class PyroscopeRequestInterceptor implements HandlerInterceptor {
    
    private static final ThreadLocal<Scope> SCOPE = new ThreadLocal<>();
    
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        String tenant = req.getHeader("X-Tenant-Id");
        String path = req.getRequestURI();
        String method = req.getMethod();
        
        Scope scope = LabelsWrapper.of(
            new Labels.Builder()
                .add("tenant", tenant != null ? tenant : "unknown")
                .add("endpoint", method + " " + path)
                .build());
        
        SCOPE.set(scope);
        return true;
    }
    
    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res, 
                                Object handler, Exception ex) {
        Scope scope = SCOPE.get();
        if (scope != null) {
            scope.close();
            SCOPE.remove();
        }
    }
}
```

---

## 5. Medir

### 5.1 ContinuousProfilingLab

```java
// ContinuousProfilingLab.java
// Simula workload com padrões distintos para visualização no Pyroscope
// Requer: Pyroscope rodando em localhost:4040

import io.pyroscope.javaagent.*;
import io.pyroscope.javaagent.config.*;
import io.pyroscope.labels.api.*;
import java.util.*;
import java.util.concurrent.*;

public class ContinuousProfilingLab {
    
    // Serviços simulados com características diferentes
    static class OrderService {
        // CPU-intensivo: processa pedidos com cálculo complexo
        String processOrder(String orderId, List<String> items) {
            double total = 0;
            for (String item : items) {
                // Simula cálculo de preço com regras complexas
                total += calculatePrice(item);
            }
            return String.format("Order %s: $%.2f", orderId, total);
        }
        
        private double calculatePrice(String item) {
            // CPU work intencional
            double price = item.hashCode() % 100 + 10;
            for (int i = 0; i < 1000; i++) {
                price = Math.sqrt(price * price + i);
            }
            return price;
        }
    }
    
    static class InventoryService {
        // Allocation-heavy: cria muitos objetos temporários
        List<String> checkAvailability(List<String> items) {
            List<String> available = new ArrayList<>();
            Map<String, Integer> stock = new HashMap<>();
            
            // Simula query e processamento com muita alocação
            for (String item : items) {
                String[] parts = item.split(":");          // alocação!
                StringBuilder sb = new StringBuilder();    // alocação!
                sb.append(parts[0]).append("-checked");
                stock.put(sb.toString(), (int)(Math.random() * 100));
                if (stock.get(sb.toString()) > 0) {
                    available.add(String.format("IN_STOCK: %s", item));  // alocação!
                }
            }
            return available;
        }
    }
    
    public static void main(String[] args) throws Exception {
        // Inicializar Pyroscope (se disponível)
        tryInitPyroscope();
        
        OrderService orders = new OrderService();
        InventoryService inventory = new InventoryService();
        Random rng = new Random(42);
        
        ExecutorService executor = Executors.newFixedThreadPool(8);
        
        // Simula tráfego de múltiplos tenants
        String[] tenants = {"acme", "globo", "startup", "enterprise"};
        String[] endpoints = {"/api/orders", "/api/inventory", "/api/checkout"};
        
        System.out.println("Continuous Profiling Lab rodando...");
        System.out.println("Abra http://localhost:4040 para ver profiles em tempo real");
        System.out.println("Ctrl+C para parar\n");
        
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
        
        // Varia carga ao longo do tempo para criar padrões interessantes
        scheduler.scheduleAtFixedRate(() -> {
            for (int i = 0; i < 10; i++) {
                final String tenant = tenants[rng.nextInt(tenants.length)];
                final String endpoint = endpoints[rng.nextInt(endpoints.length)];
                
                executor.submit(() -> {
                    // Labels dinâmicas por request
                    try (Scope s = createScope(tenant, endpoint)) {
                        List<String> items = generateItems(rng);
                        
                        switch (endpoint) {
                            case "/api/orders" -> orders.processOrder("ORD-" + rng.nextInt(1000), items);
                            case "/api/inventory" -> inventory.checkAvailability(items);
                            case "/api/checkout" -> {
                                // Combina ambos
                                orders.processOrder("CHK-" + rng.nextInt(1000), items);
                                inventory.checkAvailability(items);
                            }
                        }
                    }
                });
            }
        }, 0, 100, TimeUnit.MILLISECONDS);
        
        // Roda por 5 minutos ou até interrompido
        Thread.sleep(300_000);
        executor.shutdown();
        scheduler.shutdown();
    }
    
    static Scope createScope(String tenant, String endpoint) {
        try {
            return LabelsWrapper.of(
                new Labels.Builder()
                    .add("tenant", tenant)
                    .add("endpoint", endpoint)
                    .build());
        } catch (NoClassDefFoundError e) {
            // Pyroscope não disponível — scope no-op
            return () -> {};
        }
    }
    
    static List<String> generateItems(Random rng) {
        List<String> items = new ArrayList<>();
        for (int i = 0; i < 5 + rng.nextInt(20); i++) {
            items.add("item:" + (char)('A' + rng.nextInt(26)) + rng.nextInt(1000));
        }
        return items;
    }
    
    static void tryInitPyroscope() {
        try {
            Config config = new Config.Builder()
                .setApplicationName("continuous-profiling-lab")
                .setServerAddress("http://localhost:4040")
                .build();
            PyroscopeAgent.start(config);
            System.out.println("Pyroscope agent iniciado!");
        } catch (NoClassDefFoundError e) {
            System.out.println("Pyroscope SDK não encontrado — rodando sem profiling contínuo");
            System.out.println("Adicione pyroscope-agent ao classpath para habilitar");
        }
    }
}
```

---

## 6. Tuning

### 6.1 Configuração de Overhead

```java
// Trade-off: resolução vs overhead
Config config = new Config.Builder()
    // Profiling interval: mais frequente = mais resolução = mais overhead
    .setProfilingInterval(Duration.ofMillis(10))  // 10ms (padrão, ~1% overhead)
    // .setProfilingInterval(Duration.ofMillis(100)) // 100ms (mínimo overhead)
    
    // Upload interval: frequência de envio ao servidor
    .setUploadInterval(Duration.ofSeconds(15))  // (padrão)
    
    // Habilite apenas o necessário:
    .addProfilingType(EventType.cpu)    // sempre útil
    // .addProfilingType(EventType.alloc) // overhead maior, habilite se suspeitar GC
    // .addProfilingType(EventType.lock)  // apenas se debugando contention
    
    .build();
```

### 6.2 Alertas em Continuous Profiling

```yaml
# Grafana alerting rule para regressão de CPU
# (Pyroscope integrado ao Grafana)
apiVersion: 1
groups:
  - name: cpu-regression
    interval: 5m
    rules:
      - alert: CPUProfilingRegression
        expr: |
          (
            sum(rate(pyroscope_cpu_samples_total{
              app="order-service", 
              endpoint="/api/orders"
            }[5m]))
            /
            sum(rate(pyroscope_cpu_samples_total{
              app="order-service",
              endpoint="/api/orders"
            }[5m] offset 1w))
          ) > 1.2  # 20% mais caro que semana passada
        labels:
          severity: warning
        annotations:
          summary: "CPU regression detectada em /api/orders"
          description: "20% mais lento que semana passada. Veja profile."
```

---

## 7. Anti-Patterns

### 7.1 Habilitar Allocation Profiling Sempre

```java
// Allocation profiling tem overhead maior que CPU profiling
// 1-5% overhead dependendo da taxa de alocação
// Para aplicações com alta taxa de alocação → overhead notável

// RUIM: tudo habilitado em produção de alta carga
Config config = new Config.Builder()
    .addProfilingType(EventType.cpu)
    .addProfilingType(EventType.alloc)  // pode causar overhead >5% em alocação intensa!
    .addProfilingType(EventType.lock)
    .addProfilingType(EventType.wall)
    // Tudo ao mesmo tempo!
    .build();

// BOM: CPU sempre, outros sob demanda
// Use feature flags ou variáveis de ambiente para habilitar temporariamente
boolean allocProfiling = Boolean.parseBoolean(
    System.getenv().getOrDefault("ENABLE_ALLOC_PROFILING", "false"));
if (allocProfiling) builder.addProfilingType(EventType.alloc);
```

### 7.2 Ignorar Labels — Profiles sem Contexto

```
Sem labels: flame graph mostra "o que a JVM estava fazendo"
Com labels: flame graph mostra "o que tenant X endpoint Y estava fazendo"

Um flame graph sem labels pode mostrar um método como 30% do CPU total,
mas pode ser 80% para um tenant específico (bug/abuse) e 5% para outros.
Sem labels, você não sabe.

Labels são o diferencial do continuous profiling vs profiling pontual.
Sempre adicione: tenant, endpoint, version, region, env.
```

---

## 8. War Stories

### 8.1 O Deploy que Ninguém Viu

**Contexto:** Degradação gradual de throughput ao longo de 2 semanas. Nada óbvio nos dashboards de infraestrutura.

**Com Continuous Profiling:**
```
Query: "compare CPU profile: semana atual vs 2 semanas atrás"
```

Diff de flamegraph mostrou: método `ProductCatalogService.buildSearchIndex()` passou de 2% para 18% do CPU total.

**Investigação:** Git log mostrou: deploy de 13 dias atrás adicionou reindexação a cada request de busca (bug). A feature foi adicionada de forma incremental, sem teste de performance. O impacto foi gradual conforme o catálogo cresceu.

**Fix:** Caching do índice + reindexação assíncrona. CPU voltou a 2%.

**Sem continuous profiling:** Problema levaria meses para ser diagnosticado (ou nunca seria — atribuído a "crescimento natural").

---

## 9. Lab Prático

**Setup rápido:**
```bash
# Iniciar Pyroscope localmente
docker run -d -p 4040:4040 grafana/pyroscope:latest

# Baixar pyroscope-agent.jar
curl -Lo pyroscope-agent.jar \
  https://github.com/grafana/pyroscope-java/releases/latest/download/pyroscope.jar

# Rodar qualquer app Java com agent
java -javaagent:pyroscope-agent.jar \
     -Dpyroscope.application.name=my-app \
     -Dpyroscope.server.address=http://localhost:4040 \
     -Dpyroscope.profiler.event=cpu,alloc \
     -jar myapp.jar

# Abrir: http://localhost:4040
```

**Exercícios:**
1. Execute `ContinuousProfilingLab` com Pyroscope rodando — veja flame graphs por tenant
2. Use o diff view: compare flame graph de "acme" vs "startup" — qual é mais caro?
3. Simule uma regressão: aumente o loop em `calculatePrice` e observe mudança no profile
4. Configure um alerta de regressão no Grafana integrado ao Pyroscope

---

## 10. Leitura Canônica

- **Grafana Pyroscope documentation:** grafana.com/docs/pyroscope/
- **Parca (CNCF):** parca.dev/docs
- **BPF Continuous Profiling:** Brendan Gregg, "Profiling for Production" (Linux.conf.au 2022)
- **OpenTelemetry Profiling signal:** github.com/open-telemetry/opentelemetry-specification/blob/main/oteps/profiles/0212-profiling-vision.md
- **Polar Signals (Parca company):** polarsignals.com/blog — artigos técnicos sobre profiling contínuo

---

## 11. Auto-Avaliação

1. Qual a principal vantagem do continuous profiling sobre o profiling pontual (on-demand)?
2. Por que allocation profiling tem mais overhead que CPU profiling?
3. O que são labels dinâmicas no Pyroscope e como elas enriquecem os dados?
4. Como o Parca usa eBPF diferente do Pyroscope no contexto de aplicações Java?
5. O que um "diff flamegraph" mostra e quando ele é mais útil que um flamegraph normal?

<details>
<summary>Gabarito</summary>

1. Continuous profiling permite análise retroativa: você pode responder "o que estava acontecendo sexta-feira às 15h quando o P99 subiu?" sem ter previamente decidido coletar dados naquele momento. Profiling pontual exige antecipar o problema, reproduzi-lo no momento certo e conectar o profiler durante o incidente — difícil para bugs intermitentes ou regressões graduais. Além disso, continuous profiling captura padrões ao longo do tempo (horário de pico, efeito de um deploy específico) que sessões únicas não revelam.

2. Allocation profiling requer instrumentação em cada alocação de objeto. Mesmo com amostragem (não toda alocação é registrada), a taxa de alocação pode ser muito alta — milhões por segundo em sistemas com alta taxa. Cada alocação amostrada requer captura de stack trace (operação cara). CPU profiling usa apenas timer interrupts (ex: SIGPROF) a 100Hz — uma operação por 10ms independente do que a aplicação está fazendo. Para aplicações alocando > 100K objetos/s, allocation profiling pode ser 5-10× mais custoso que CPU profiling.

3. Labels dinâmicas são metadados associados a um escopo de execução (via `LabelsWrapper.of(...)`). Todos os samples de CPU/alocação coletados dentro desse escopo recebem as labels. No servidor, os profiles podem ser filtrados e agrupados por essas labels. Isso permite responder perguntas como "qual tenant está consumindo mais CPU?" ou "qual endpoint tem mais alocação?" — transformando um agregado opaco em dados contextualizados por dimensões de negócio.

4. Parca usa eBPF para sampling direto no kernel — não precisa de agent na JVM. O eBPF captura stacks de CPU independente da linguagem. Para resolver símbolos JIT do Java, Parca lê arquivos de mapa de símbolos gerados por ferramentas como perf-map-agent. Pyroscope usa async-profiler como engine na JVM (JVMTI + AsyncGetCallTrace). A abordagem do Parca é mais universal (funciona para qualquer linguagem no mesmo host) mas depende de resolução de símbolos externa para JIT; Pyroscope tem integração mais nativa com a JVM.

5. Um diff flamegraph (flamegraph diferencial) sobrepõe dois perfis e destaca a diferença: frames mais lentos no perfil atual são mostrados em vermelho, mais rápidos em azul, sem mudança em branco. É mais útil que um flamegraph normal quando você quer identificar REGRESSÕES: "o que ficou mais lento após o deploy de segunda?" ou "o que está diferente entre hoje e a semana passada?". Um flamegraph normal mostra o estado atual mas não o delta — você precisaria comparar dois flamegraphs mentalmente.

</details>
