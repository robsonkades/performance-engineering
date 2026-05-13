# Módulo 2.6.3 — Heap Dump Analysis

## 1. Motivação

`OutOfMemoryError` às 3h da manhã. Você tem um arquivo `.hprof` de 8 GB. Por onde começa? Heap dump analysis é a técnica definitiva para diagnosticar memory leaks, entender retenção de objetos e encontrar exatamente qual código está segurando memória que deveria ser liberada.

---

## 2. Modelo Mental

```
Grafo de retenção de objetos (simplified):

  GC Root (ClassLoader, Thread stacks, static fields)
      │
      ├── ClassLoader → Classes → Instances → ...
      │
      ├── Thread-1.stack → LocalVar → ArrayList
      │                                   └── Object[] → [Obj1, Obj2, ...]
      │
      └── static HashMap → Entry[] → Entry → key=string, value=BigObject
                                                              └── retém 50 MB!

"Retained heap" de um objeto = memória que seria liberada se o objeto fosse removido
= o objeto + TUDO que só ele referencia transitivamente

"Shallow heap" de um objeto = tamanho do objeto em si (sem referências)
```

**Dominator tree:** se todo caminho de GC root para objeto X passa por objeto Y, então Y **domina** X. O dominator tree agrupa objetos por quem os retém, revelando a estrutura real de retenção.

---

## 3. Mecânica Interna

### 3.1 Gerando Heap Dumps

```bash
# Método 1: OOM automático
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/path/to/dump.hprof

# Método 2: On demand via jcmd (JVM não para!)
jcmd <pid> GC.heap_dump /path/to/dump.hprof

# Método 3: jmap (legado, requer safepoint = JVM para brevemente)
jmap -dump:format=b,file=dump.hprof <pid>

# Método 4: jmap com live objects only (triggera GC completo antes)
jmap -dump:live,format=b,file=dump.hprof <pid>
# "live" remove objetos mortos — mostra apenas o que está realmente retido
```

**Atenção:** `jcmd GC.heap_dump` é o método preferido em produção pois evita safepoint total. `jmap` para a JVM brevemente.

### 3.2 Formato HPROF

```
HPROF é um formato binário de heap snapshot:
- Header: "JAVA PROFILE 1.0.2\n"
- Registros: cada objeto com:
  - Serial number
  - Stack trace serial
  - Shallow size
  - Object ID (8 bytes em JVM 64-bit)
  - Class ID
  - Field values (podem referenciar outros objetos por ID)
```

### 3.3 Eclipse MAT: estrutura de análise

**Paths to GC roots:** para um objeto suspeito, encontra quais GC roots o mantêm vivo. Responde: "por que esse objeto não foi coletado?"

**Dominator tree:** lista objetos ordenados por retained heap. O topo da lista = maiores retentores de memória.

**Histogram:** conta instâncias por classe com shallow e retained heap totais.

**OQL (Object Query Language):** SQL-like para consultas ad-hoc no heap.

### 3.4 OQL: Object Query Language

```sql
-- Encontrar todos os HashMap com > 10000 entries
SELECT h, h.size FROM java.util.HashMap h WHERE h.size > 10000

-- Encontrar Strings com conteúdo específico
SELECT s FROM java.lang.String s 
WHERE s.toString().contains("sessionId=")

-- Encontrar objetos de uma classe cujo campo específico é nulo
SELECT b FROM com.empresa.UserSession b WHERE b.userId = null

-- Tamanho de todos os arrays de char (StringBuilder internals)
SELECT SUM(sizeof(c)) FROM char[] c WHERE sizeof(c) > 1024

-- Encontrar ClassLoader com mais classes carregadas
SELECT cl, cl.@loadedClasses.size() 
FROM java.lang.ClassLoader cl 
ORDER BY cl.@loadedClasses.size() DESC
```

### 3.5 Análise de leak patterns comuns

**Pattern 1: Cache sem eviction**

```
Dominator tree:
  HashMap (retained: 2.5 GB) ← static field MyCache.cache
    └── Entry[] (2.5 GB)
          └── CacheEntry × 5M (500 bytes each)
                └── byte[] payload × 5M (500 bytes each)

Diagnóstico: cache cresceu indefinidamente sem eviction policy
Fix: Caffeine cache com maximumSize ou expireAfterWrite
```

**Pattern 2: ClassLoader leak**

```
Histogram:
  Class "com.empresa.Plugin$1" → 5000 instances (esperado: 1!)
  
Paths to GC root:
  Plugin$1 → ClassLoader (custom) → Thread.contextClassLoader
  
Diagnóstico: cada reload do plugin criou novo ClassLoader + classes
mas o antigo ClassLoader não foi desreferenciado
Fix: weak references para ClassLoaders; fechar explicitamente URLClassLoader
```

**Pattern 3: Listener leak**

```
Dominator tree:
  EventBus.listeners (HashMap) → 50K WeakReference-less listeners
    └── MyController × 50K → View × 50K → Model × 50K
    
Diagnóstico: cada request criou um listener registrado no EventBus
sem desregistro ao final. Controllers acumularam ao longo de horas.
Fix: sempre desregistrar listeners; usar WeakReference para listeners opcionais
```

---

## 4. Observar

### MAT: workflow de análise

```
1. Abrir arquivo .hprof no Eclipse MAT
2. "Overview" → ver retained heap total
3. "Leak Suspects" → análise automática (boa para início rápido)
4. "Dominator Tree" → maiores retentores de memória
5. Clicar com botão direito em objeto suspeito:
   - "List Objects" → ver instâncias
   - "Path to GC Roots" → por que não foi coletado?
   - "Show Retained Set" → o que seria liberado?
6. "Histogram" → contagem por classe
7. OQL para queries específicas
```

### Heap dump de container Docker

```bash
# Copiar jcmd para o container (se não estiver lá):
docker cp /usr/lib/jvm/java-21-openjdk/bin/jcmd container:/tmp/

# Executar heap dump de dentro do container:
docker exec container /tmp/jcmd <pid> GC.heap_dump /tmp/dump.hprof

# Copiar para host para análise:
docker cp container:/tmp/dump.hprof ./dump.hprof
```

---

## 5. Medir

### Checklist de análise sistemática

```
□ Tamanho do dump vs heap configurado (-Xmx)
  → dump = 95%+ de Xmx? Heap esgotado — leak real
  → dump = 60-70% de Xmx? Talvez spike temporário — verificar Xmx

□ Dominator tree: top 10 retentores
  → Um único objeto retendo > 30% do heap? Provável leak

□ Histogram: classes com instâncias anormalmente altas
  → Comparar com dump "saudável" do mesmo sistema

□ Paths to GC roots dos objetos suspeitos
  → Quantos GC roots existem? Muitos = muitas threads segurando
  → Static field no caminho? Provável cache ou singleton problemático

□ ClassLoader count
  → muitos ClassLoaders customizados? Provável deployment leak

□ Thread stacks no dump
  → MAT mostra stacks ativos — confirma quais threads retêm o quê
```

### Comparação de dois dumps (before/after)

```bash
# Gerar dois dumps com intervalo de 10 minutos
jcmd <pid> GC.heap_dump dump1.hprof; sleep 600; jcmd <pid> GC.heap_dump dump2.hprof

# No MAT: Compare Histograms
# Window → Heap Dump → Compare Baselines
# Mostra delta de instâncias entre dump1 e dump2
# Crescimento constante de uma classe = leak confirmado
```

---

## 6. Tuning

### Reduzir tempo de análise de dumps grandes

```bash
# MAT com mais heap para análise:
# Editar MemoryAnalyzer.ini:
-Xmx16g   # para dump de 8 GB, precisar de ~2× de memória

# Para heaps > 32 GB: usar ferramentas alternativas:
# JDK Mission Control (JMC) — mais eficiente em memória
# GCeasy.io — análise online de heap dumps
# VisualVM — mais leve que MAT para análise básica
```

### Heap dump parcial com filtros

```bash
# Dump apenas de objetos de uma classe específica (não suportado nativamente)
# Alternativa: usar JVMTI agent customizado ou:

# jmap com verbose output para análise rápida sem arquivo:
jmap -histo:live <pid> | head -50
# Mostra top 50 classes por número de instâncias (live = após GC)
# Muito mais rápido que full heap dump para triagem inicial
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Analisar dump sem filtrar objetos mortos

```bash
# Dump sem -live inclui objetos que seriam coletados na próxima GC
# Isso polui a análise com "leaks falsos"

# CORRETO: sempre usar dump live para análise de leak
jmap -dump:live,format=b,file=dump.hprof <pid>
# ou
jcmd <pid> GC.heap_dump filename=dump.hprof  # por padrão não inclui mortos
```

### Anti-pattern 2: Confundir shallow e retained heap

```java
// Shallow heap de ArrayList = ~24 bytes (header + length + elementData ref)
// Retained heap de ArrayList = 24 + sizeof(Object[] elementData) + sizeof(cada elemento)

// Histogram por shallow: ArrayList parece pequeno
// Histogram por retained: ArrayList pode ser o maior retentor!
// SEMPRE usar retained heap para identificar leaks reais
```

### Anti-pattern 3: Ignorar contexto de quando o dump foi gerado

```java
// Dump gerado em pico de carga vs em idle são completamente diferentes
// Pico: muitos objetos de requisição em processamento (normal!)
// Idle: se ainda há muitos objetos de requisição → leak real

// SEMPRE anotar contexto: horário, carga, uptime da JVM
```

### Anti-pattern 4: Não comparar com baseline saudável

```java
// Um sistema novo com 10K instâncias de UserSession pode ser normal
// ou pode ser um leak. Sem baseline, é impossível saber.

// FIX: gerar dump baseline no primeiro dia em produção (sistema saudável)
// Comparar com dumps problemáticos usando MAT "Compare Histograms"
```

---

## 8. War Stories

### "8 GB de dump para encontrar um WeakHashMap mal usado"

Um sistema de cache usava `WeakHashMap<String, byte[]>` esperando que chaves sem referências externas fossem coletadas automaticamente. Mas as chaves eram interned Strings (via `String.intern()`) — interned strings são GC roots permanentes! O cache nunca liberava nada.

Análise MAT:
- Dominator tree: `WeakHashMap` com 6 GB retained
- OQL: `SELECT s FROM java.lang.String s WHERE s.isInterned()` → 15M strings interned
- Path to GC root: cada String apontava para o string pool (GC root)

Fix: substituir por Caffeine cache com `maximumSize` e chaves não-interned.

### "ThreadLocal leak via framework de logging"

Sistema tinha memory leak gradual: +500 MB por hora de uptime. Cada restart corrigia. Dump mostrou:

```
Dominator tree:
  Thread "http-nio-8080-exec-1" (retained: 45 MB)
    └── ThreadLocalMap
          └── Entry[] → 90 entries
                └── LoggingContext (50 KB each × 900 threads = 45 MB)
```

O framework de logging populava um `ThreadLocal<LoggingContext>` com cada request. Mas quando threads do pool eram reutilizadas, o `LoggingContext` anterior (do request antigo) permanecia no ThreadLocal. Com 900 threads de pool e requests de alta frequência, cada thread acumulava um LoggingContext inchado.

Fix: `try { ... } finally { LoggingContext.clear(); }` em cada servlet filter.

---

## 9. Lab Prático

```java
import java.util.*;
import java.util.concurrent.*;
import java.lang.ref.*;

/**
 * Lab: Gera diferentes tipos de memory leak para análise com MAT
 *
 * Compile: javac HeapDumpLab.java
 * Run:     java -Xmx256m -XX:+HeapDumpOnOutOfMemoryError HeapDumpLab
 *
 * Quando OOM ocorrer, analise o .hprof gerado com Eclipse MAT
 */
public class HeapDumpLab {
    
    // ── Leak 1: Cache estático sem eviction ───────────────────────────────
    static final Map<String, byte[]> LEAKY_CACHE = new HashMap<>();
    
    static void leakStaticCache() {
        for (int i = 0; ; i++) {
            // Simula cache que nunca é evictiado
            String key = "session-" + UUID.randomUUID();
            byte[] value = new byte[1024];  // 1 KB por entrada
            LEAKY_CACHE.put(key, value);
            
            if (i % 1000 == 0) {
                System.out.printf("Cache size: %d entries (%.1f MB)%n",
                    LEAKY_CACHE.size(),
                    LEAKY_CACHE.size() * 1024.0 / (1024 * 1024));
            }
            
            try { Thread.sleep(1); } catch (InterruptedException e) { break; }
        }
    }
    
    // ── Leak 2: ThreadLocal não limpo ─────────────────────────────────────
    static final ThreadLocal<List<byte[]>> THREAD_LOCAL = 
        ThreadLocal.withInitial(ArrayList::new);
    
    static void leakThreadLocal() throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(10);
        
        for (int i = 0; ; i++) {
            final int id = i;
            pool.submit(() -> {
                // Adiciona ao ThreadLocal mas NUNCA limpa
                THREAD_LOCAL.get().add(new byte[10 * 1024]);  // 10 KB
                // Em um sistema real: THREAD_LOCAL.remove() deveria ser chamado
            });
            Thread.sleep(10);
            
            if (i % 100 == 0) {
                System.out.println("Tasks submitted: " + i);
            }
        }
    }
    
    // ── Leak 3: Listener sem desregistro ──────────────────────────────────
    static final List<Runnable> GLOBAL_LISTENERS = new ArrayList<>();
    
    static void leakListeners() throws Exception {
        for (int i = 0; ; i++) {
            // Simula request que registra listener mas não desregistra
            final byte[] requestData = new byte[5 * 1024];  // 5 KB por request
            Runnable listener = () -> {
                // Listener captura requestData em closure
                int len = requestData.length;
            };
            GLOBAL_LISTENERS.add(listener);  // NUNCA remove!
            
            if (i % 1000 == 0) {
                System.out.printf("Listeners: %d (%.1f MB)%n",
                    GLOBAL_LISTENERS.size(),
                    GLOBAL_LISTENERS.size() * 5.0 / 1024);
            }
            
            Thread.sleep(1);
        }
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== Heap Dump Lab ===");
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Xmx: 256 MB");
        System.out.println();
        
        String mode = args.length > 0 ? args[0] : "cache";
        
        System.out.println("Modo de leak: " + mode);
        System.out.println("O OOM vai gerar um arquivo .hprof — analise com Eclipse MAT");
        System.out.println();
        
        switch (mode) {
            case "cache"     -> leakStaticCache();
            case "tlocal"    -> leakThreadLocal();
            case "listeners" -> leakListeners();
            default -> {
                System.out.println("Modos: cache, tlocal, listeners");
                System.out.println("Uso: java HeapDumpLab <modo>");
            }
        }
    }
}
```

**Roteiro do Lab:**
1. Execute cada modo separadamente: `java -Xmx128m -XX:+HeapDumpOnOutOfMemoryError HeapDumpLab cache`
2. Quando o OOM ocorrer, abra o `.hprof` no Eclipse MAT
3. Para `cache`: use Dominator Tree → encontrar `LEAKY_CACHE` e seu retained heap
4. Para `tlocal`: usar "Histogram" → filtrar por `ArrayList` → Path to GC Roots
5. Para `listeners`: usar OQL: `SELECT l FROM java.lang.Runnable l`
6. Em todos os casos: verificar "Leak Suspects" report do MAT

---

## 10. Leitura Canônica

- **Eclipse MAT Documentation** — eclipse.dev/mat — guia completo incluindo OQL reference
- **Kirk Pepperdine** — "Diagnosing Memory Leaks" — talk clássico com exemplos práticos
- **Shipilëv** — "Safepoints: Meaning, Side Effects and Overheads" — contexto de por que dumps param a JVM
- **`jmap` e `jcmd` man pages** — flags e comportamentos detalhados

---

## 11. Auto-Avaliação

1. Qual é a diferença entre shallow heap e retained heap? Qual é mais relevante para detectar leaks?
2. O que é o dominator tree e por que ele é mais útil que o histogram para diagnosticar leaks?
3. Por que `ThreadLocal` pode causar memory leak em thread pools?
4. Quando você preferiria `jcmd GC.heap_dump` sobre `jmap -dump:live`?
5. O que significa "Paths to GC Roots" e por que é útil no diagnóstico de leak?

<details>
<summary>Gabarito</summary>

1. Shallow heap = tamanho do próprio objeto sem contar referências. Retained heap = shallow + tudo que só este objeto mantém vivo. Para leaks, retained heap é o que importa — um objeto pequeno (shallow = 24 bytes) pode reter gigabytes via referências.

2. O dominator tree agrupa objetos pelo que os retém, revelando a causa raiz. O histogram mostra contagens mas não explica por que os objetos existem. Dominator tree responde "o que está segurando essa memória?"; histogram responde "quantos objetos de cada tipo existem?".

3. Em thread pools, a thread persiste indefinidamente. Se um `ThreadLocal` é populado por código de negócio (ex: contexto de request) e nunca limpo com `remove()`, o valor permanece na thread para sempre. Com N threads no pool e valores grandes, isso resulta em N × tamanho_do_valor de memória permanentemente retida.

4. `jcmd GC.heap_dump` não força safepoint completo — a JVM continua respondendo com latência mínima afetada. `jmap -dump:live` força um GC completo antes do dump (para eliminar objetos mortos), o que para a JVM por tempo significativo. Em produção com SLA de latência, `jcmd` é preferível. Para análise mais precisa de leaks (sem ruído de objetos mortos), `jmap -dump:live` ou `jcmd` com follow-up GC.

5. "Paths to GC Roots" mostra a cadeia de referências que mantém um objeto vivo — desde o objeto suspeito até um GC root (thread stack, static field, JNI reference). Sem esse caminho, você sabe que o objeto existe mas não sabe por quê. Com o caminho, você encontra exatamente qual código está segurando a referência, o que indica onde adicionar o `remove()` ou liberar a referência.

</details>
