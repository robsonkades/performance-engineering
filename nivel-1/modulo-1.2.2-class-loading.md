# Módulo 1.2.2 — Class Loading: Delegação Hierárquica e Bootstrap/Platform/App ClassLoaders

> **Pré-requisitos:** [Módulo 1.2.1 — Mapa da JVM]
> **Tempo estimado:** 2 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 1 — Foundations

---

## 1. Contexto e Motivação

`ClassNotFoundException`, `NoClassDefFoundError`, `ClassCastException` entre classes "iguais", e `OutOfMemoryError: Metaspace` por ClassLoader leak são os problemas mais comuns em ambientes com múltiplos ClassLoaders — servidores de aplicação, OSGi, hot reload, geração dinâmica de classes. Todos têm a mesma causa raiz: violação da hierarquia de ClassLoaders ou incompreensão do ciclo de vida de uma classe dentro da JVM.

O impacto em performance é direto: class loading é síncrono e envolve I/O (leitura de `.class` do JAR), verificação de bytecode, alocação no Metaspace, e resolução de referências simbólicas. Durante o startup de uma aplicação Spring Boot típica, **2.000 a 8.000 classes são carregadas** — o tempo gasto nisso representa 30–70% do tempo total de startup. ClassLoader leaks acumulam Metaspace até provocar `OutOfMemoryError` após N redeploys.

Entender o modelo de delegação elimina horas de depuração e permite otimizar startup via CDS e AOT.

---

## 2. Fundamentos Conceituais

### 2.1 Hierarquia de ClassLoaders

```
Bootstrap ClassLoader (C++, não tem objeto Java)
  └── Platform ClassLoader  (JDK 9+, era ExtClassLoader)
        └── App ClassLoader  (System ClassLoader, seu classpath)
              └── Custom ClassLoader  (plugins, hot reload, OSGi)
```

**Regra de delegação (Parent-First):** quando um ClassLoader recebe a requisição de carregar a classe `X`:
1. Delega para o parent ClassLoader.
2. O parent delega para o seu parent, e assim por diante até o Bootstrap.
3. Se o Bootstrap não encontrar `X`, o Platform tenta. Se não encontrar, o App tenta.
4. Se nenhum encontrar: `ClassNotFoundException`.

Esta hierarquia garante que `java.lang.String` carregada pelo Bootstrap é sempre a mesma classe, independentemente do ClassLoader da aplicação.

### 2.2 As 3 Fases do Carregamento

| Fase | O que acontece |
|---|---|
| **Loading** | Lê os bytes do `.class`; cria a instância `Class<?>` no Metaspace |
| **Linking** | Verifica bytecode, prepara campos estáticos (valor zero/null), resolve referências simbólicas |
| **Initialization** | Executa `<clinit>` — bloco `static {}` e inicializações de campos estáticos |

A inicialização é **lazy**: ocorre na primeira vez que a classe é ativamente usada (primeira chamada a um método estático, acesso a um campo estático não-constante, ou instanciação). Isso é importante: uma classe pode estar **carregada** mas não **inicializada**.

### 2.3 Identidade de Classe: ClassLoader + Nome Binário

Na JVM, a identidade de uma classe é **{ClassLoader, nome binário}** — não apenas o nome binário.

```java
// Dois ClassLoaders carregam a mesma classe "lab.Produto"
ClassLoader cl1 = new URLClassLoader(new URL[]{new URL("file:./lib/")});
ClassLoader cl2 = new URLClassLoader(new URL[]{new URL("file:./lib/")});

Class<?> produto1 = cl1.loadClass("lab.Produto");
Class<?> produto2 = cl2.loadClass("lab.Produto");

System.out.println(produto1 == produto2);           // false! Instâncias diferentes
System.out.println(produto1.getName());              // "lab.Produto"
System.out.println(produto2.getName());              // "lab.Produto"

// Tentativa de cast entre as duas:
Object p1 = produto1.getDeclaredConstructor().newInstance();
produto2.cast(p1); // → ClassCastException: lab.Produto cannot be cast to lab.Produto
```

Esse é o `ClassCastException` misterioso: mesmo nome de classe, ClassLoaders diferentes → tipos incompatíveis.

---

## 3. Base Teórica

### 3.1 Pseudocódigo de `loadClass()`

```java
// Método loadClass() canônico de java.lang.ClassLoader
protected Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException {

    // 1. Verificar cache local (já foi carregada por este CL?)
    Class<?> c = findLoadedClass(name);
    if (c != null) return c;

    // 2. Delegar para parent (Parent-First)
    try {
        if (parent != null) {
            c = parent.loadClass(name, false);
        } else {
            // Bootstrap ClassLoader (implementado em C++)
            c = findBootstrapClassOrNull(name);
        }
    } catch (ClassNotFoundException e) {
        // Parent não encontrou — tenta localmente
    }

    // 3. Se parent não encontrou, tenta localmente
    if (c == null) {
        c = findClass(name); // lê .class do classpath, JAR, URL, ou memória
    }

    if (resolve) resolveClass(c);
    return c;
}
```

**O que `findClass()` faz:** lê os bytes do arquivo `.class` (de JAR, sistema de arquivos, rede, ou memória), invoca `defineClass()` para criar a instância `Class<?>` e registrá-la no Metaspace.

### 3.2 Custo de Carregamento por Fase

| Fase | Operação dominante | Custo típico |
|---|---|---|
| Loading | I/O: leitura do `.class` no JAR | 0,1–2 ms por classe (I/O bound) |
| Linking — Verificação | CPU: verificação de bytecode | 0,05–0,5 ms por classe |
| Linking — Resolução | Simbólica: lookup de classes referenciadas | Cascata: carrega dependências |
| Initialization | `<clinit>`: código Java executado | Variável (pode ser 0 ou centenas de ms) |

Para uma aplicação com 5.000 classes: **2–15 segundos apenas em class loading**, dominados por I/O em JARs descompactados ou disco lento.

### 3.3 Class Unloading e Metaspace

Uma classe pode ser **descarregada** (e o Metaspace liberado) apenas quando:
1. O ClassLoader que a carregou é elegível para GC.
2. Não há mais referências fortes para a classe ou seus objetos.
3. O GC decide coletar o ClassLoader.

Classes carregadas pelo Bootstrap ou App ClassLoader **nunca são descarregadas** durante a vida da JVM — esses ClassLoaders são GC roots. Apenas classes carregadas por ClassLoaders customizados podem ser descarregadas.

```
ClassLoader leak típico:
  1. Framework cria novo URLClassLoader por deploy/request
  2. Carrega N classes neste ClassLoader
  3. ClassLoader termina, mas referência estática ainda aponta para ele
     (ex: ThreadLocal, logger estático, cache de reflection, JDBC driver)
  4. ClassLoader não pode ser GC → N classes ficam no Metaspace
  5. Após K deploys: Metaspace cheio → OutOfMemoryError: Metaspace
```

### 3.4 Os Três ClassLoaders Padrão (JDK 21)

**Bootstrap ClassLoader:** Implementado em C++. Carrega `java.base` e outros módulos do sistema. `String.class.getClassLoader()` retorna `null` por convenção.

```java
System.out.println(String.class.getClassLoader());         // null (Bootstrap)
System.out.println(Integer.class.getClassLoader());        // null (Bootstrap)
```

**Platform ClassLoader (JDK 9+, era ExtClassLoader):** Carrega módulos JDK não-base: `java.sql`, `java.desktop`, `jdk.management`.

```java
System.out.println(java.sql.DriverManager.class.getClassLoader());
// jdk.internal.loader.ClassLoaders$PlatformClassLoader@...
```

**App ClassLoader (System ClassLoader):** Carrega classes do classpath da aplicação.

```java
System.out.println(MyService.class.getClassLoader());
// jdk.internal.loader.ClassLoaders$AppClassLoader@...
```

---

## 4. Funcionamento na JVM (HotSpot Internals)

### 4.1 `defineClass()` e a Estrutura `InstanceKlass`

Quando `defineClass()` é invocado com os bytes do `.class`, o HotSpot executa:

1. **Parse:** lê o class file format, valida o magic number (`0xCAFEBABE`), extrai constant pool, campos, métodos, atributos.
2. **Criação da `InstanceKlass`:** aloca no **Metaspace não-classe** (non-class Metaspace) a estrutura C++ `InstanceKlass` que representa a classe. Contém vtable, itable, campos, tabela de métodos.
3. **Criação da `java.lang.Class`:** aloca no **heap Java** o objeto `Class<?>` que representa a classe no nível Java. Contém um ponteiro para a `InstanceKlass`.
4. **Registro no class dictionary:** insere o par `{nome binário → InstanceKlass*}` no dicionário do ClassLoader (uma hashtable em C++ privada de cada CL).

```
Metaspace (non-class):
  InstanceKlass[com.app.OrderService]
    ├── vtable (10 entradas)
    ├── itable (3 interfaces)
    ├── method[0]: processOrder → bytecode pointer
    ├── method[1]: validate → bytecode pointer
    └── fields: [orderId:long, status:int, ...]

Heap Java:
  java.lang.Class@0x7f3a4b00  ← mirror object
    └── _klass → InstanceKlass* (pointer para Metaspace)
```

### 4.2 Class Loading Lock (Paralelismo Controlado)

O carregamento de classes é thread-safe graças a um lock por nome de classe no sistema de loading. No JDK 21:

```
Thread A: loadClass("com.app.OrderService")
  → adquire lock("com.app.OrderService")
  → carrega...

Thread B: loadClass("com.app.OrderService")
  → tenta adquire lock("com.app.OrderService")
  → bloqueia até Thread A terminar
  → recebe a classe já carregada do cache
```

Este lock evita que a mesma classe seja carregada duas vezes, mas pode causar contenção durante startup quando múltiplas threads inicializam componentes que compartilham dependências.

### 4.3 `<clinit>`: Inicialização Thread-Safe e Deadlocks

A JVM garante que `<clinit>` é executado **exatamente uma vez** e de forma thread-safe. A especificação JVM define o protocolo LC (Lock Checking) para inicialização de classes:

```java
// Classe com inicialização estática cara
class HeavyConfig {
    static final Map<String, Object> CONFIG;
    static {
        // Executado exatamente uma vez, na primeira utilização
        CONFIG = loadFromDatabase(); // lento!
    }
}
```

**Deadlock de `<clinit>`:** pode ocorrer quando duas classes se referenciam mutuamente:

```java
class A {
    static B b = new B(); // <clinit> de A chama new B()
}
class B {
    static A a = new A(); // <clinit> de B chama new A()
}
// Thread 1: inicializa A → bloqueia esperando inicialização de B
// Thread 2: inicializa B → bloqueia esperando inicialização de A
// → Deadlock de class initialization
```

### 4.4 Instrumentação: `ClassFileTransformer` e Agentes

Agentes de instrumentação (`-javaagent:agent.jar`) recebem os bytes brutos do `.class` antes de `defineClass()` ser invocado:

```
ClassLoader.findClass(name)
  → lê bytes do .class
  → invoca todos os ClassFileTransformers registrados
       (ByteBuddy, ASM, AspectJ, Jacoco, profilers...)
  → bytes modificados são passados para defineClass()
```

O custo de transformação pode ser significativo: frameworks como AspectJ ou ByteBuddy instrumentando 3.000 classes adicionam 1–3 segundos ao startup.

### 4.5 Class Data Sharing (CDS) e AppCDS

O CDS (Class Data Sharing) serializa metadados de classes em um arquivo `.jsa` (shared archive). No startup subsequente, o HotSpot **mmap** o arquivo diretamente, evitando as fases de loading e linking para classes no archive:

```bash
# Gerar o archive
java -Xshare:dump -XX:SharedClassListFile=classlist.txt \
     -XX:SharedArchiveFile=app.jsa -cp app.jar

# Usar o archive (startup reduzido)
java -Xshare:on -XX:SharedArchiveFile=app.jsa -jar app.jar
```

**Como funciona internamente:** o arquivo `.jsa` contém as `InstanceKlass` serializadas. Na inicialização, o HotSpot mapeia o arquivo em um endereço fixo em memória e atualiza os ponteiros internos. Classes no archive **não passam por verificação de bytecode** — a verificação foi feita no momento do dump.

**Ganho típico:** 200–800 ms de startup, dependendo do número de classes. Para microsserviços Spring Boot, pode reduzir startup de 3s para 1,5s.

### 4.6 Classes Dinâmicas: Lambdas e `invokedynamic`

Lambdas em Java não são apenas anonymous classes: elas usam `invokedynamic` + LambdaMetafactory para criar classes **em tempo de execução**:

```java
// Código Java
List<String> names = list.stream()
    .filter(s -> s.startsWith("A"))  // gera classe lambda em runtime
    .collect(Collectors.toList());
```

Quando o `invokedynamic` é executado pela primeira vez:
1. O bootstrap method `LambdaMetafactory.metafactory()` é invocado.
2. Uma nova classe anônima (ex: `MyClass$$Lambda$1/0x...`) é gerada em memória usando ASM.
3. `defineAnonymousClass()` (ou `Lookup.defineHiddenClass()` no JDK 15+) registra a classe no Metaspace.

**Implicação:** cada lambda distinto gera uma classe no Metaspace. Em aplicações com milhares de lambdas, isso contribui significativamente para o uso de Metaspace. No JDK 21, lambdas são implementadas via "hidden classes" que têm melhor suporte a GC.

---

## 5. Ferramentas e Instrumentação

### 5.1 `jcmd VM.classloader_stats`

```bash
jcmd $(pgrep -f MinhaApp) VM.classloader_stats

# Saída:
# ClassLoader         Parent              #Classes  #Anon  Size
# <bootstrap>                              8234      234  45.2 MB
# app                 platform              4521       12  23.1 MB
# URLClassLoader@1a2  app                    150        0   2.1 MB ← custom
# URLClassLoader@3b4  app                    150        0   2.1 MB ← leak!
# URLClassLoader@5c6  app                    150        0   2.1 MB ← leak!
```

Múltiplos `URLClassLoader` customizados com o mesmo número de classes indica ClassLoader leak por redeploy.

### 5.2 `-verbose:class`

```bash
java -verbose:class -jar app.jar 2>&1 | grep "Loaded" | head -20
# [Loaded java.lang.Object from /jdk/lib/server/classes.jsa]
# [Loaded lab.OrderService from file:/app/target/classes/]
```

**Atenção:** gera uma linha por classe. Com 8.000 classes, o volume de log degrada performance. Use apenas em desenvolvimento ou diagnóstico pontual.

### 5.3 `-Xlog:class+load`

```bash
# Log estruturado de class loading (JDK 9+)
java -Xlog:class+load=info:file=classload.log -jar app.jar

# Debug detalhado com timing
java -Xlog:class+load*=debug:file=classload-debug.log -jar app.jar
```

### 5.4 JFR: `jdk.ClassLoaderStatistics`

```bash
jcmd $(pgrep -f MinhaApp) JFR.start duration=300s \
    settings=profile filename=/tmp/classloaders.jfr

jfr print --events jdk.ClassLoaderStatistics /tmp/classloaders.jfr | \
    grep -v "^$" | head -30
```

O evento `jdk.ClassLoaderStatistics` é emitido periodicamente e mostra o número de classes por ClassLoader. Crescimento contínuo de ClassLoaders customizados indica leak.

### 5.5 VisualVM — Aba Classes

No VisualVM com plugin Visual GC: a aba **Classes** mostra o número de classes carregadas ao longo do tempo. Crescimento monotônico sem decréscimo é o indicador visual mais direto de ClassLoader leak.

---

## 6. Metodologia Prática

### 6.1 Diagnóstico de `ClassCastException` por ClassLoader

```java
// Diagnóstico padrão ao encontrar ClassCastException misterioso
Object suspect = getObjectFromExternalSystem();

System.out.println("Tipo: " + suspect.getClass().getName());
System.out.println("CL do objeto: " + suspect.getClass().getClassLoader());
System.out.println("CL local:     " + TargetType.class.getClassLoader());

// Se forem diferentes → ClassLoaders distintos → incompatíveis
```

### 6.2 Diagnóstico de ClassLoader Leak

```bash
# Passo 1: identificar número de ClassLoaders crescendo
jcmd <PID> VM.classloader_stats
# Executar a cada 30s e comparar

# Passo 2: heap dump para encontrar as referências retidas
jmap -dump:live,format=b,file=heap.hprof <PID>
# Abrir no Eclipse MAT
# Leak Suspects → ClassLoader com muitos objetos retidos

# Passo 3: encontrar o GC root que retém o ClassLoader
# Eclipse MAT: Path to GC Roots → excluir soft/weak references
```

### 6.3 Medir Impacto de Class Loading no Startup

```bash
# Tempo total de class loading
java -Xlog:class+load=info:file=cl.log -jar app.jar
# Contar linhas: wc -l cl.log  →  número de classes
# Medir tempo: timestamp da primeira e última linha

# Com CDS vs sem CDS
time java -Xshare:off -jar app.jar   # sem CDS
time java -Xshare:on  -jar app.jar   # com CDS
```

### 6.4 Quando Criar ClassLoader Customizado

| Caso de uso | ClassLoader necessário | Por quê |
|---|---|---|
| Aplicação monolítica simples | App ClassLoader (padrão) | Sem necessidade de isolamento |
| Plugin system (Gradle, IntelliJ) | URLClassLoader por plugin | Isolamento de dependências entre plugins |
| Hot reload em desenvolvimento | URLClassLoader descartável | Recarregar classes sem reiniciar a JVM |
| Multi-tenant (classes por cliente) | ClassLoader por tenant | Isolamento de código entre clientes |
| OSGi bundles | ClassLoader por bundle | Controle fino de visibilidade entre bundles |

### 6.5 Evitando ClassLoader Leaks

```java
// ❌ Padrão que causa leak: ThreadLocal com referência para ClassLoader
static final ThreadLocal<MyContext> CTX = new ThreadLocal<>();
// MyContext referencia suas classes → retém o ClassLoader

// ✅ Sempre limpar ThreadLocals em thread pools
try {
    CTX.set(new MyContext());
    doWork();
} finally {
    CTX.remove(); // essencial: sem isso, o thread pool retém o ClassLoader
}

// ✅ URLClassLoader como recurso gerenciado
try (URLClassLoader cl = new URLClassLoader(urls)) {
    Class<?> clazz = cl.loadClass("com.plugin.Main");
    // ...
} // cl.close() chamado: fecha JARs e permite GC do ClassLoader
```

**Outras fontes comuns de leak:**
- `static` loggers que fazem referência para classes carregadas pelo ClassLoader customizado.
- Listeners e callbacks registrados em singletons (ex: `Runtime.addShutdownHook`).
- JDBC drivers registrados via `DriverManager.registerDriver`.
- `javax.imageio.spi.ServiceRegistry`.

---

## 7. Hands-on / Laboratório

### Objetivo

Observar a hierarquia de ClassLoaders na prática, reproduzir o `ClassCastException` com dois ClassLoaders distintos, e medir o impacto do CDS no startup.

```bash
mkdir -p lab-1.2.2/src/main/java/lab
cd lab-1.2.2
```

**`src/main/java/lab/ClassLoaderDemo.java`:**

```java
package lab;

import java.net.*;
import java.lang.reflect.*;

public class ClassLoaderDemo {

    public static void main(String[] args) throws Exception {
        System.out.println("=== HIERARQUIA DE CLASSLOADERS ===\n");

        // 1. Hierarquia padrão
        System.out.println("String ClassLoader: " +
            String.class.getClassLoader()); // null = Bootstrap
        System.out.println("Demo  ClassLoader: " +
            ClassLoaderDemo.class.getClassLoader());

        ClassLoader cl = ClassLoaderDemo.class.getClassLoader();
        System.out.print("\nHierarquia (App → Bootstrap): ");
        while (cl != null) {
            System.out.print(cl.getClass().getSimpleName() + " → ");
            cl = cl.getParent();
        }
        System.out.println("null (Bootstrap)\n");

        // 2. Dois ClassLoaders carregando a mesma classe
        URL[] urls = {ClassLoaderDemo.class.getProtectionDomain()
                .getCodeSource().getLocation()};

        // parent = Platform (pula o App ClassLoader)
        ClassLoader platform = ClassLoader.getSystemClassLoader().getParent();
        URLClassLoader cl1 = new URLClassLoader(urls, platform);
        URLClassLoader cl2 = new URLClassLoader(urls, platform);

        Class<?> demo1 = cl1.loadClass("lab.ClassLoaderDemo");
        Class<?> demo2 = cl2.loadClass("lab.ClassLoaderDemo");

        System.out.println("demo1 == demo2: " + (demo1 == demo2));  // false
        System.out.println("demo1 CL: " + demo1.getClassLoader());
        System.out.println("demo2 CL: " + demo2.getClassLoader());

        // 3. Demonstrar ClassCastException
        Object instance1 = demo1.getDeclaredConstructor().newInstance();
        try {
            demo2.cast(instance1);
            System.out.println("Cast OK (não deveria acontecer)");
        } catch (ClassCastException e) {
            System.out.println("\nClassCastException esperada!");
            System.out.println("Mensagem: " + e.getMessage());
            System.out.println("→ Mesmo nome, ClassLoaders diferentes = tipos incompatíveis");
        }

        // 4. Mostrar fases de loading vs initialization
        System.out.println("\n=== LOADING vs INITIALIZATION ===");
        // Carrega sem inicializar (false = não inicializar)
        Class<?> lazyClass = Class.forName("lab.LazyInit", false,
                ClassLoaderDemo.class.getClassLoader());
        System.out.println("Carregada: " + (lazyClass != null));
        System.out.println("(static block NÃO executou ainda)");
        // Forçar inicialização
        Class.forName("lab.LazyInit", true,
                ClassLoaderDemo.class.getClassLoader());
        System.out.println("(static block executou agora)");

        cl1.close();
        cl2.close();
    }
}
```

**`src/main/java/lab/LazyInit.java`:**

```java
package lab;

public class LazyInit {
    static {
        System.out.println("  → LazyInit.<clinit> executando!");
    }
}
```

**Executar:**

```bash
mvn clean package -q
java -cp target/benchmarks.jar lab.ClassLoaderDemo
```

### Critério de Sucesso

- Você vê a hierarquia `AppClassLoader → PlatformClassLoader → null (Bootstrap)`.
- `demo1 == demo2` retorna `false`.
- O `ClassCastException` ocorre com a mensagem `lab.ClassLoaderDemo cannot be cast to class lab.ClassLoaderDemo`.
- `LazyInit.<clinit>` só executa após o segundo `Class.forName` com `initialize=true`.

### Lab Extra: ClassLoader Leak Simulado

```java
// LeakSimulator.java — simula N redeploys com ClassLoader leak
import java.net.*;
import java.util.*;

public class LeakSimulator {
    // Lista estática que retém referências para ClassLoaders (o leak)
    static List<Object> retainedObjects = new ArrayList<>();

    public static void main(String[] args) throws Exception {
        URL[] urls = {new URL("file:./target/benchmarks.jar")};
        int deploys = 20;

        for (int i = 0; i < deploys; i++) {
            URLClassLoader cl = new URLClassLoader(urls,
                    ClassLoader.getSystemClassLoader());
            Class<?> clazz = cl.loadClass("lab.LazyInit");
            Object instance = clazz.getDeclaredConstructor().newInstance();

            // ❌ Retendo referência — o ClassLoader não pode ser GC
            retainedObjects.add(instance);

            // Não chamamos cl.close() — simula o leak

            if (i % 5 == 0) {
                System.gc();
                Runtime rt = Runtime.getRuntime();
                System.out.printf("Deploy %2d: Metaspace em uso: %s%n",
                        i, getMetaspaceUsed());
            }
        }
    }

    static String getMetaspaceUsed() {
        // Use: jcmd <PID> VM.classloader_stats para ver o crescimento
        return "ver jcmd output";
    }
}
```

Monitorar durante execução:
```bash
# Em outro terminal
watch -n1 'jcmd $(pgrep -f LeakSimulator) VM.classloader_stats 2>/dev/null | head -20'
```

> **Medido em:** OpenJDK 21.0.3, Linux. `ClassCastException` reproduzível instantaneamente.

---

## 8. Casos Reais

### "ClassCastException: MyClass cannot be cast to MyClass" (OSGi)

*Sistema: servidor OSGi (Apache Felix), microserviços em bundles separados.*

Um bundle de relatórios recebia um objeto `Pedido` de um bundle de pedidos e tentava fazer cast. O `ClassCastException` com a mensagem idêntica nos dois lados confundiu a equipe por 2 dias.

**Diagnóstico:**
```java
System.out.println(pedido.getClass().getClassLoader());
// → bundle-pedidos_1.0@ClassLoader@3a7f2b

System.out.println(Pedido.class.getClassLoader());
// → bundle-relatorios_1.0@ClassLoader@9c4e1d
// ClassLoaders DIFERENTES → tipos incompatíveis
```

A causa: dois bundles OSGi incluíam a classe `Pedido` em seus próprios JARs. A solução: extrair `Pedido` para um bundle de API compartilhado, importado por ambos.

### Metaspace OOM após Redeploys (Tomcat)

*Sistema: Tomcat 9, aplicação Spring MVC, redeploy via Manager GUI.*

Após ~15 redeploys, a JVM lançava `OutOfMemoryError: Metaspace`. `jcmd VM.classloader_stats` mostrava 15 `WebAppClassLoader` com ~3.000 classes cada.

**Causa raiz:** o driver JDBC (`mysql-connector-java.jar`) dentro do WAR era registrado com `DriverManager.registerDriver()` durante o startup, e `DriverManager` é carregado pelo Bootstrap ClassLoader. A referência ao driver (carregado pelo `WebAppClassLoader`) ficava no Bootstrap → ClassLoader antigo nunca era GC.

**Solução:** mover o JAR do driver para `$CATALINA_HOME/lib/` (carregado pelo AppClassLoader compartilhado) e registrar/desregistrar explicitamente no `contextDestroyed()` do `ServletContextListener`.

### Startup Lento por `-javaagent` (Kubernetes)

*Sistema: Spring Boot, APM agent (Elastic APM), pods com startup timeout de 30s.*

Startup estava em 28–32s, causando flapping de pods. Profiling com `-Xlog:class+load=info` revelou:
- 12.000 classes carregadas (normal: ~7.000 para a aplicação)
- 5.000 classes extras instrumentadas pelo agent

**Solução:** configurar o agent para instrumentar apenas pacotes da aplicação (`application_packages=com.myapp`), reduzindo classes instrumentadas de 5.000 para 1.200 → startup caiu para 18s.

---

## 9. Anti-patterns

### Anti-pattern 1 — Assumir que Mesmo Nome de Classe = Mesmo Tipo

Em ambientes com múltiplos ClassLoaders, o nome binário não identifica o tipo. Sempre verifique `clazz.getClassLoader()` ao depurar `ClassCastException` misterioso.

```java
// Diagnóstico padrão
System.out.println(obj.getClass().getClassLoader());
System.out.println(TargetType.class.getClassLoader());
```

### Anti-pattern 2 — `URLClassLoader` sem Fechar

```java
// ❌ Leak: URLClassLoader não fechado
URLClassLoader cl = new URLClassLoader(urls);
// ... usa cl ...
// cl.close() nunca chamado → JARs permanecem abertos + Metaspace não liberado

// ✅ Usar try-with-resources
try (URLClassLoader cl = new URLClassLoader(urls)) {
    Class<?> clazz = cl.loadClass("com.plugin.Main");
    // ...
} // cl.close() chamado automaticamente
```

### Anti-pattern 3 — `-verbose:class` em Produção

Gera uma linha de log para cada classe carregada — com milhares de classes, o volume degrada performance. Use apenas em desenvolvimento ou diagnóstico pontual.

### Anti-pattern 4 — `Class.forName()` sem Especificar ClassLoader

```java
// ❌ Usa o ClassLoader da classe que chama — pode não encontrar a classe
Class<?> clazz = Class.forName("com.plugin.Main");

// ✅ Especificar o ClassLoader correto para o contexto
ClassLoader contextCL = Thread.currentThread().getContextClassLoader();
Class<?> clazz = Class.forName("com.plugin.Main", true, contextCL);
```

### Anti-pattern 5 — `<clinit>` com Lógica Pesada

```java
// ❌ Inicialização estática cara bloqueia a thread na primeira utilização
class Config {
    static final Map<String, String> VALUES = loadFromDatabase(); // lento!
}

// ✅ Inicialização lazy explícita (com controle de quando acontece)
class Config {
    private static volatile Map<String, String> VALUES;
    static Map<String, String> get() {
        if (VALUES == null) {
            synchronized (Config.class) {
                if (VALUES == null) VALUES = loadFromDatabase();
            }
        }
        return VALUES;
    }
}
```

---

## 10. Checklist Operacional

### Antes do Deploy

- [ ] Verificar se JARs de JDBC drivers estão em classpath compartilhado (não dentro do WAR/EAR) para evitar leaks via `DriverManager`.
- [ ] Se usar hot reload ou plugin system, auditar que ClassLoaders customizados são fechados via `close()` ao descarregar.
- [ ] Avaliar se CDS/AppCDS está habilitado para reduzir tempo de startup.
- [ ] Verificar se agentes de instrumentação têm filtros de pacotes configurados (`application_packages` ou equivalente).

### Diagnóstico de `ClassNotFoundException` / `NoClassDefFoundError`

- [ ] Verificar se a classe está no classpath correto para o ClassLoader que a requisita.
- [ ] Se houver módulos JPMS: verificar `--add-opens` e `--add-exports` necessários.
- [ ] Checar se o ClassLoader correto está sendo usado (especialmente em ambientes com múltiplos ClassLoaders).
- [ ] Diferenciar `ClassNotFoundException` (CL não encontrou) de `NoClassDefFoundError` (CL encontrou mas `<clinit>` falhou anteriormente).

### Diagnóstico de ClassLoader Leak

- [ ] Executar `jcmd <PID> VM.classloader_stats` antes e após N operações/redeploys.
- [ ] Se número de ClassLoaders customizados crescer monotonicamente → leak confirmado.
- [ ] Fazer heap dump e abrir no Eclipse MAT: Leak Suspects → localizar ClassLoader retido.
- [ ] Seguir Path to GC Roots do ClassLoader → identificar a referência retentora.
- [ ] Corrigir e verificar com `jcmd VM.classloader_stats` novamente.

### Monitoramento em Produção

- [ ] Expor via JMX/JFR o número de classes carregadas (`java.lang:type=ClassLoading,LoadedClassCount`).
- [ ] Alertar se `LoadedClassCount` crescer mais de X% por hora (indica leak).
- [ ] Monitorar uso de Metaspace com alerta antes de atingir `-XX:MaxMetaspaceSize`.
- [ ] Incluir `jdk.ClassLoaderStatistics` em recordings JFR contínuos.

---

## 11. Deep Dive

### 11.1 Thread.currentThread().getContextClassLoader()

O "Context ClassLoader" foi introduzido para resolver o problema de ClassLoaders em frameworks com inversão de controle. O Bootstrap ClassLoader carrega `java.util.ServiceLoader`, mas os arquivos `META-INF/services/` estão nos JARs carregados pelo App ClassLoader.

```java
// Como ServiceLoader resolve o problema:
public static <S> ServiceLoader<S> load(Class<S> service) {
    ClassLoader cl = Thread.currentThread().getContextClassLoader();
    return ServiceLoader.load(service, cl);
}
```

Por padrão, o Context ClassLoader de novas threads herda o Context ClassLoader da thread criadora. Em frameworks como Jakarta EE, o servidor seta o Context ClassLoader para o ClassLoader do deployment antes de invocar código da aplicação.

**Armadilha:** em thread pools, o Context ClassLoader pode "vazar" entre tasks se não for restaurado:

```java
// ✅ Padrão correto para frameworks
ClassLoader original = Thread.currentThread().getContextClassLoader();
try {
    Thread.currentThread().setContextClassLoader(pluginClassLoader);
    plugin.execute();
} finally {
    Thread.currentThread().setContextClassLoader(original);
}
```

### 11.2 Serialização e ClassLoaders

`ObjectInputStream.resolveClass()` usa o ClassLoader do caller por padrão, o que pode falhar em ambientes multi-ClassLoader:

```java
// Problema: deserializar um objeto cujos .class estão em outro ClassLoader
ObjectInputStream ois = new ObjectInputStream(bytes) {
    @Override
    protected Class<?> resolveClass(ObjectStreamClass desc)
            throws IOException, ClassNotFoundException {
        // Usar o ClassLoader correto para a deserialização
        return Class.forName(desc.getName(), false, pluginClassLoader);
    }
};
```

Este problema é comum em frameworks que fazem serialização/deserialização cruzando boundaries de ClassLoaders (ex: caches distribuídos, sessões HTTP).

### 11.3 Hidden Classes (JDK 15+, JEP 371)

O JDK 15 introduziu "hidden classes" como substituto para `Unsafe.defineAnonymousClass()`, usadas internamente para lambdas e `invokedynamic`:

```java
// Criar uma hidden class (API interna para frameworks)
MethodHandles.Lookup lookup = MethodHandles.lookup();
byte[] classBytes = generateClassBytes();
MethodHandles.Lookup hiddenLookup = lookup.defineHiddenClass(
    classBytes,
    true, // initialize
    MethodHandles.Lookup.ClassOption.NESTMATE
);
Class<?> hiddenClass = hiddenLookup.lookupClass();
```

Hidden classes não são descobertas por reflection e são GC'd quando o `Lookup` que as criou se torna inacessível — resolvendo problemas de vazamento que anonymous classes tinham.

### 11.4 Parallel Class Loading (JDK 7+)

ClassLoaders podem registrar-se como "parallel capable" via `ClassLoader.registerAsParallelCapable()`, permitindo que múltiplas classes sejam carregadas concorrentemente (com lock por nome de classe, não por ClassLoader inteiro):

```java
public class MyClassLoader extends URLClassLoader {
    static {
        ClassLoader.registerAsParallelCapable();
    }
    // ...
}
```

Sem `registerAsParallelCapable`, o lock é no nível do ClassLoader inteiro — apenas uma classe carregada por vez. Para aplicações com startup pesado e muitos JARs, `parallel class loading` pode reduzir o startup em 20–40%.

### 11.5 JVMTI e Class Retransformation

A JVMTI permite **retransformação** de classes já carregadas via `ClassFileTransformer.retransform()`. Isso é usado por debuggers e profilers para adicionar breakpoints e instrumentação sem restart:

```
Bytecode original em Metaspace
  → retransform() invocado
  → ClassFileTransformer transforma os bytes
  → Nova versão do bytecode substituída na Metaspace
  → Métodos existentes são recompilados (JIT descarta versão anterior)
```

A retransformação tem limites: não pode alterar campos, métodos ou a hierarquia de herança — apenas o corpo dos métodos.

---

## 12. Exercícios

### Básico

**B1:** Execute `System.out.println(X.class.getClassLoader())` para pelo menos 5 classes diferentes: uma de `java.lang`, uma de `java.sql`, uma de `java.desktop` (ex: `javax.swing.JFrame`) e duas do seu código. Identifique qual ClassLoader carrega cada uma.

**B2:** Escreva um programa que imprima a hierarquia completa de ClassLoaders (Bootstrap → Platform → App) percorrendo `getParent()` até retornar `null`. Por que o Bootstrap aparece como `null`?

**B3:** Usando `Class.forName("lab.LazyInit", false, ...)` e depois `Class.forName("lab.LazyInit", true, ...)`, demonstre a diferença entre loading e initialization observando quando o bloco `static {}` executa.

### Intermediário

**I1:** Escreva um `ClassLoader` customizado que inverte o modelo de delegação (Child-First): tenta carregar localmente primeiro, só delegando para o parent se não encontrar. Teste com uma classe que existe tanto no classpath da aplicação quanto no classpath do ClassLoader customizado — observe qual versão vence.

**I2:** Simule um ClassLoader leak: crie 10 `URLClassLoader`, carregue 5 classes em cada, e mantenha referências aos objetos instanciados em uma lista estática. Monitore com `jcmd VM.classloader_stats` e confirme que os 10 ClassLoaders permanecem vivos. Então remova as referências da lista, force GC, e observe o que acontece.

**I3:** Configure CDS (Class Data Sharing) para uma aplicação Spring Boot:
1. Gere o class list: `java -XX:DumpLoadedClassList=classlist.txt -jar app.jar`
2. Crie o archive: `java -Xshare:dump -XX:SharedClassListFile=classlist.txt -XX:SharedArchiveFile=app.jsa -jar app.jar`
3. Meça o startup com e sem o archive via `time java -Xshare:on ...` vs `time java -Xshare:off ...`
4. Reporte a diferença em ms e em percentual.

### Avançado

**A1:** Implemente um sistema de plugin simples: uma interface `Plugin` carregada pelo App ClassLoader, e plugins concretos carregados por `URLClassLoader` separados (um por JAR). O sistema principal deve poder carregar/descarregar plugins em runtime. Confirme que ao "descarregar" um plugin (fechar o `URLClassLoader`), após forçar GC, o ClassLoader do plugin não aparece mais em `VM.classloader_stats`.

**A2:** Usando JVMTI ou `java.lang.instrument`, escreva um agente que intercepta o carregamento de classes cujo nome começa com `com.myapp` e loga o nome da classe + ClassLoader + thread atual. Meça o overhead do agente no startup (classes/segundo com e sem o agente).

**A3:** Investigue como o Tomcat implementa o isolamento de WARs via `WebAppClassLoader`. Leia o código-fonte de `org.apache.catalina.loader.WebappClassLoader.loadClass()` e responda: (a) Tomcat usa Parent-First ou Child-First por padrão? (b) Por que essa escolha? (c) Quais classes são sempre delegadas para o parent independentemente da política? Escreva um resumo de 1 página com sua análise.

---

## 13. Resumo Executivo

- A hierarquia Bootstrap → Platform → App ClassLoader garante que classes do sistema (`java.lang.*`) são sempre as mesmas instâncias, independentemente de qual código as requisita.
- A identidade de uma classe na JVM é **{ClassLoader, nome binário}**: dois ClassLoaders carregando o mesmo `.class` produzem tipos incompatíveis, causando `ClassCastException` mesmo com nomes idênticos.
- As 3 fases são **loading** (lê bytes, cria `InstanceKlass` no Metaspace), **linking** (verifica e prepara), e **initialization** (executa `<clinit>` — lazy, na primeira utilização ativa).
- Classes carregadas pelo Bootstrap ou App ClassLoader **nunca são descarregadas**; apenas ClassLoaders customizados e suas classes são elegíveis para GC.
- ClassLoader leaks ocorrem quando referências fortes (ThreadLocals, listeners, JDBC drivers) impedem que ClassLoaders customizados sejam coletados, acumulando Metaspace até `OutOfMemoryError`.
- O CDS (Class Data Sharing) serializa `InstanceKlass` em um arquivo `.jsa` que é mmap'd no startup, evitando I/O e verificação de bytecode → redução típica de 200–800ms de startup.
- Lambdas usam `invokedynamic` + geração de hidden classes em runtime; cada lambda distinto ocupa espaço no Metaspace.
- `Thread.currentThread().getContextClassLoader()` é o mecanismo padrão para frameworks (ServiceLoader, JNDI, JDBC) resolverem classes em contextos de inversão de controle.
- O diagnóstico de ClassLoader leak segue: `jcmd VM.classloader_stats` → heap dump → Eclipse MAT "Path to GC Roots".
- `URLClassLoader.close()` deve sempre ser chamado (idealmente via try-with-resources) para liberar handles de JARs e permitir GC do ClassLoader.

---

## 14. Próximo Módulo

**[Módulo 1.3.1 — GC Foundations: Generational Hypothesis e Algoritmos Base]**

### O que você aprenderá

- Por que a hipótese geracional ("a maioria dos objetos morre jovem") fundamenta todos os GCs modernos da JVM.
- Como o heap é dividido em Young (Eden + Survivors) e Old Generation, e o fluxo de objetos entre elas.
- Os algoritmos base: Mark-Sweep, Mark-Compact, e Copying — trade-offs de throughput vs. pausa.
- Como o Minor GC (Young), Major GC (Old), e Full GC diferem em escopo, custo e frequência.
- Como habilitar e interpretar GC logs no JDK 21 com `-Xlog:gc*`.

### Evolução de conhecimento

No módulo atual você entendeu que o Metaspace armazena metadados de classes e que ClassLoaders controlam o ciclo de vida das classes. No 1.3.1, o foco se move para o **heap Java** — onde os objetos criados pelas classes vivem e morrem. O GC é o mecanismo que recupera memória do heap, e sua interação com o Metaspace (Metaspace GC é trigado por Full GC) se tornará clara. O conceito de GC como fonte de latência introduzido em 1.1.1 será agora explicado mecanicamente.

| Conceito de 1.2.2 | Como evolui em 1.3.1 |
|---|---|
| Metaspace: onde classes vivem | Heap: onde objetos vivem |
| ClassLoader leak → Metaspace cheio | Object retention → Heap cheio → GC overhead |
| `defineClass()` aloca no Metaspace | `new Object()` aloca via TLAB no Eden |
| Classes nunca coletadas (Bootstrap/App) | Objetos coletados conforme geração e acessibilidade |

---

*Referências: JEP 261 (Module System), JEP 371 (Hidden Classes), JEP 444 (Virtual Threads), OpenJDK source — `classLoader.cpp`, `instanceKlass.cpp`, Tomcat ClassLoader HOW-TO.*
