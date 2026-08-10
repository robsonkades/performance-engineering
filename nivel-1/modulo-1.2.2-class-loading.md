# Módulo 1.2.2 — Class Loading: Delegação Hierárquica e Bootstrap/Platform/App ClassLoaders

> **Pré-requisitos:** [Módulo 1.2.1 — Mapa da JVM]
> **Tempo estimado:** 2–3 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Uma plataforma de integrações carregava conectores de parceiros como plugins, cada um em seu próprio `URLClassLoader`, recarregáveis sem reiniciar o processo. Duas falhas apareceram na mesma semana, e a equipe as tratou como incidentes independentes.

A primeira foi um `ClassCastException` cuja mensagem era, literalmente, `class com.acme.Payload cannot be cast to class com.acme.Payload`. Dois dias de investigação partiram da premissa de que a mensagem estava truncada ou corrompida — porque a alternativa parecia absurda.

A segunda foi `OutOfMemoryError: Metaspace` após cerca de trinta recargas de conector, com o heap em 20% de uso o tempo todo.

As duas têm a mesma causa: **na JVM, uma classe não é identificada pelo seu nome.** Ela é identificada pelo par `{ClassLoader, nome binário}`. A partir dessa única regra, os dois sintomas deixam de ser mistério — o primeiro é a consequência direta, e o segundo é o que acontece quando um `ClassLoader` que deveria morrer continua vivo, carregando consigo todas as classes que definiu.

### Por que isso importa

**Tabela 1.2.2-1 — O que degenera sem o modelo**

| Sintoma | Causa subjacente |
|---|---|
| `ClassCastException` entre tipos de mesmo nome | Dois loaders definiram a mesma classe — tipos incompatíveis por definição |
| `OutOfMemoryError: Metaspace` após N recargas | ClassLoader retido por referência forte; nenhuma de suas classes pode ser descarregada |
| `ClassNotFoundException` em código que "existe" | A classe está no classpath, mas não no do loader que a requisitou |
| `NoClassDefFoundError` intermitente | O `<clinit>` da classe falhou antes; a JVM marca a classe como errônea permanentemente |
| Startup lento sem gargalo aparente | Milhares de classes carregadas, verificadas e ligadas de forma síncrona |

Há ainda o lado positivo: entender o ciclo de vida de uma classe é pré-requisito para as técnicas de startup do baseline — CDS e o AOT cache do Projeto Leyden (Seção 4), que atacam exatamente o custo de carregar e ligar classes.

### Impacto real em produção

O class loading é síncrono e caro: leitura de bytes do JAR, verificação de bytecode, alocação no Metaspace e resolução de referências simbólicas — que por sua vez dispara o carregamento de mais classes, em cascata. Uma aplicação Spring Boot típica carrega **milhares de classes** antes de atender a primeira requisição, e essa fase domina o startup.

Em Kubernetes, isso vira um problema operacional concreto: `readinessProbe` com timeout apertado provoca *flapping* de pods, e escalonamento horizontal fica lento justamente quando a carga sobe.

### Sintomas comuns

- Metaspace crescendo em degraus, um por deploy ou recarga, sem nunca recuar.
- `ClassCastException` com nomes idênticos dos dois lados da mensagem.
- Startup que piora ao adicionar um agente de instrumentação (APM, tracing, cobertura).
- Classes "fantasma": a versão antiga de uma classe continua sendo executada após uma recarga.

---

## 2. Fundamentos Conceituais

### A hierarquia de ClassLoaders

**Figura 1.2.2-1 — Hierarquia e delegação**

```
Bootstrap ClassLoader        (C++, sem objeto Java — getClassLoader() devolve null)
  └── Platform ClassLoader   (JDK 9+; sucedeu o ExtClassLoader)
        └── App ClassLoader  (System ClassLoader — o seu classpath)
              └── Custom ClassLoader  (plugins, hot reload, OSGi, servidores)
```

**Delegação parent-first.** Ao receber o pedido para carregar `X`, um ClassLoader:

1. Verifica se já carregou `X` (cache local).
2. Delega ao parent, que delega ao seu parent, até o Bootstrap.
3. Só se nenhum ancestral encontrar é que tenta carregar por conta própria.
4. Se ninguém encontrar: `ClassNotFoundException`.

> **Insight:** a delegação parent-first não é uma escolha de organização — é um **mecanismo de segurança**. Ela garante que `java.lang.String` sempre venha do Bootstrap, tornando impossível que um JAR no classpath forneça sua própria versão de uma classe do JDK e a substitua no sistema inteiro. Toda política alternativa (child-first, usada por Tomcat e OSGi) precisa reintroduzir essa proteção à mão, com uma lista de pacotes que nunca podem ser sobrescritos.

### As três fases do carregamento

**Tabela 1.2.2-2 — Fases**

| Fase | O que acontece |
|---|---|
| **Loading** | Lê os bytes do `.class`; cria a `InstanceKlass` no Metaspace e o objeto `Class<?>` no heap |
| **Linking** | Verificação de bytecode, preparação dos campos estáticos com valores default, resolução de referências simbólicas |
| **Initialization** | Executa `<clinit>` — blocos `static {}` e inicializadores de campos estáticos |

A inicialização é **preguiçosa**: acontece no primeiro uso ativo (instanciação, chamada de método estático, leitura de campo estático não-constante). Uma classe pode estar carregada e ligada, mas ainda não inicializada — distinção que o laboratório da Seção 7 torna visível.

### Identidade de classe: `{ClassLoader, nome binário}`

Esta é a regra central do módulo. Duas classes com o mesmo nome binário, definidas por loaders diferentes, são **tipos distintos e incompatíveis** para a JVM.

```java
// PRÉ-CONDIÇÃO que faz este exemplo funcionar: o parent é o Platform
// ClassLoader, NÃO o App ClassLoader. Se o parent fosse o App e
// "lab.Produto" estivesse no classpath da aplicação, a delegação
// parent-first devolveria a MESMA classe para os dois loaders,
// e a comparação abaixo daria true.
ClassLoader platform = ClassLoader.getPlatformClassLoader();
URL[] urls = { URI.create("file:./lib/").toURL() };

try (URLClassLoader cl1 = new URLClassLoader(urls, platform);
     URLClassLoader cl2 = new URLClassLoader(urls, platform)) {

    Class<?> produto1 = cl1.loadClass("lab.Produto");
    Class<?> produto2 = cl2.loadClass("lab.Produto");

    System.out.println(produto1 == produto2);   // false — tipos distintos
    System.out.println(produto1.getName());     // "lab.Produto"
    System.out.println(produto2.getName());     // "lab.Produto"  (nome idêntico!)

    Object p1 = produto1.getDeclaredConstructor().newInstance();
    produto2.cast(p1);   // ClassCastException: lab.Produto cannot be cast to lab.Produto
}
```

> **Armadilha:** a pré-condição do comentário acima é o erro mais comum ao tentar reproduzir este comportamento. `new URLClassLoader(urls)` — o construtor de um argumento — usa o **App ClassLoader** como parent. Se a classe também estiver no classpath da aplicação, a delegação a encontra lá e os dois loaders devolvem exatamente o mesmo objeto `Class`, fazendo o exemplo "falhar" ao não falhar. Isolar do App ClassLoader é o que torna a demonstração possível.

> **Específico de versão (JDK 20+):** os construtores de `java.net.URL` estão **deprecados** (JDK-8294241). Use `URI.create(...).toURL()`, como acima.

---

## 3. Base Teórica

### O algoritmo de `loadClass()`

```java
protected Class<?> loadClass(String name, boolean resolve)
        throws ClassNotFoundException {

    synchronized (getClassLoadingLock(name)) {     // ver Seção 4
        Class<?> c = findLoadedClass(name);        // 1. já carregada por ESTE loader?
        if (c != null) return c;

        try {                                       // 2. delega ao parent
            if (parent != null) {
                c = parent.loadClass(name, false);
            } else {
                c = findBootstrapClassOrNull(name); // Bootstrap é C++
            }
        } catch (ClassNotFoundException e) {
            // parent não encontrou — segue para a tentativa local
        }

        if (c == null) {
            c = findClass(name);                    // 3. tenta localmente
        }

        if (resolve) resolveClass(c);
        return c;
    }
}
```

`findClass()` é o ponto de extensão: ele lê os bytes de onde quer que seja — JAR, disco, rede, memória — e chama `defineClass()`, que entrega os bytes à JVM. **Inverter a política para child-first significa sobrescrever `loadClass()`**, não `findClass()` — trocar a ordem dos passos 2 e 3.

### Custo por fase

**Tabela 1.2.2-3 — Onde o tempo é gasto (ordem de grandeza)**

| Fase | Operação dominante | Natureza do custo |
|---|---|---|
| Loading | Leitura e descompressão do `.class` no JAR | I/O e CPU de inflate; sensível a page cache |
| Linking — verificação | Análise de fluxo de dados do bytecode | CPU pura; é o que o CDS e o AOT cache eliminam |
| Linking — resolução | Lookup de cada classe referenciada | **Cascata** — dispara o carregamento de dependências |
| Initialization | Execução do `<clinit>` | Arbitrário: zero, ou centenas de ms se tocar rede ou banco |

> **Insight:** a linha da resolução é a que explica por que o custo de startup não é linear no número de classes *suas*. Carregar uma classe força a resolução de suas referências, que carregam as delas, e assim por diante. Uma única anotação de framework pode arrastar dezenas de classes junto. É também por isso que medir "quantas classes minha aplicação tem" não prevê o tempo de startup — meça com `-Xlog:class+load` (Seção 5).

### Class unloading: quando o Metaspace é liberado

Uma classe só pode ser descarregada quando **o ClassLoader inteiro que a definiu** se torna inalcançável. Não existe descarregamento de classe individual.

```
Condições para descarregar:
  1. O ClassLoader é inalcançável a partir de GC roots
  2. Nenhuma instância de nenhuma de suas classes está viva
  3. Nenhum objeto Class<?> daquele loader está referenciado
  4. O GC executa um ciclo que processa class unloading
```

Classes carregadas por Bootstrap, Platform e App ClassLoader **nunca são descarregadas** — esses loaders vivem enquanto a JVM viver.

```
Anatomia do ClassLoader leak:

  1. Framework cria um URLClassLoader por deploy/plugin/tenant
  2. Carrega N classes nele
  3. O deploy termina, mas UMA referência forte sobrevive:
       ThreadLocal não limpo em thread de pool, listener registrado,
       driver JDBC, logger estático, cache de reflection
  4. O loader não pode ser coletado → suas N classes ficam no Metaspace
  5. Após K ciclos: OutOfMemoryError: Metaspace
```

> **Insight:** o detalhe que torna o leak tão difícil de perceber é a **assimetria**. Uma única referência esquecida retém *todo* o grafo de classes daquele loader — centenas ou milhares delas —, e a referência retentora costuma ser um objeto minúsculo e irrelevante. No heap dump, o culpado ocupa alguns bytes; o dano está no Metaspace, que heap dump nenhum mostra.

### Os loaders embutidos

**Bootstrap:** implementado em C++, carrega `java.base`. Por convenção, `getClassLoader()` devolve `null` para suas classes — não porque não haja loader, mas porque não existe objeto Java que o represente.

```java
System.out.println(String.class.getClassLoader());   // null → Bootstrap
```

**Platform:** carrega os demais módulos do JDK — `java.sql`, `java.desktop`, `java.xml`.

```java
System.out.println(java.sql.DriverManager.class.getClassLoader());
// jdk.internal.loader.ClassLoaders$PlatformClassLoader@...
```

**App (System):** carrega o classpath da aplicação.

```java
System.out.println(MyService.class.getClassLoader());
// jdk.internal.loader.ClassLoaders$AppClassLoader@...
```

### Módulos: a hierarquia não conta a história toda

Desde o JDK 9 (JEP 261), a resolução de classes passa também pelo **sistema de módulos**, e a hierarquia de três loaders deixou de ser o quadro completo.

Cada classe pertence a um módulo, e cada módulo declara o que exporta. Uma classe pode estar perfeitamente acessível ao seu ClassLoader e ainda assim ser inacessível ao seu código, porque o módulo dela não exporta aquele pacote:

```
java.lang.IllegalAccessError: class X cannot access class jdk.internal.Y
    (jdk.internal.Y is in module java.base of loader 'bootstrap',
     which does not export jdk.internal to unnamed module)
```

Este erro **não** é um problema de ClassLoader, e nenhuma manipulação de classpath o resolve — a correção é `--add-exports` ou `--add-opens`. Distinguir os dois eixos (quem *carrega* vs. quem *pode ver*) é o que separa um diagnóstico de cinco minutos de uma tarde perdida.

> **Insight:** aplicações que rodam no classpath (não no module path) ficam no *unnamed module*, que lê todos os outros — por isso a maioria dos projetos nunca encontra esse erro, até adicionar uma biblioteca que acessa internals do JDK. A partir do JDK 16 o acesso a internals passou a ser negado por default (JEP 396), o que transformou avisos antigos em falhas duras.

---

## 4. Funcionamento na JVM

### `defineClass()` e a `InstanceKlass`

Quando `defineClass()` recebe os bytes, o HotSpot:

1. **Parse:** valida o magic number `0xCAFEBABE`, extrai constant pool, campos, métodos e atributos.
2. **Cria a `InstanceKlass`** — a estrutura C++ que representa a classe — no **class space** do Metaspace.
3. **Cria o objeto `java.lang.Class`** correspondente, no **heap Java**, apontando para a `InstanceKlass`.
4. **Registra** o par `{nome binário → InstanceKlass*}` no dicionário do `ClassLoaderData` daquele loader.

```
Metaspace — class space (teto de 1 GB, ver Módulo 1.2.1 §11):
  InstanceKlass[com.app.OrderService]
    ├── vtable, itable
    └── ponteiros para métodos e campos

Metaspace — non-class space:
  bytecode dos métodos, constant pool, anotações

Heap Java:
  java.lang.Class@0x7f3a4b00        ← o "mirror"
    └── aponta para a InstanceKlass
```

> **Armadilha:** as estruturas `Klass` vivem no **class space**, não no espaço non-class — é justamente por isso que o class space existe e tem teto de 1 GB por default (`-XX:CompressedClassSpaceSize`), já que os ponteiros de classe são comprimidos em 32 bits. Uma aplicação que gera dezenas de milhares de proxies pode esgotar o class space com o Metaspace total ainda folgado, e o `OutOfMemoryError` resultante menciona `Compressed class space` — caso em que aumentar `MaxMetaspaceSize` não tem efeito algum.

### O lock de carregamento

O carregamento é thread-safe. A granularidade do lock depende de o loader ser *parallel capable*:

```
Loader parallel-capable (Bootstrap, Platform, App e qualquer um que chame
ClassLoader.registerAsParallelCapable() no seu <clinit>):
  → lock POR NOME DE CLASSE
  → duas threads podem carregar classes diferentes simultaneamente

Loader NÃO registrado:
  → lock no OBJETO ClassLoader inteiro
  → uma classe por vez, serializando todo o carregamento daquele loader
```

Os loaders embutidos são parallel-capable; loaders customizados **não são por default**. Um `URLClassLoader` customizado que esqueça o registro serializa todo o carregamento do seu subsistema — gargalo silencioso durante o startup de aplicações com muitos plugins.

```java
public class PluginClassLoader extends URLClassLoader {
    static {
        ClassLoader.registerAsParallelCapable();   // fácil de esquecer
    }
}
```

### `<clinit>`: exatamente uma vez, e o deadlock possível

A JVM garante que `<clinit>` execute uma única vez, de forma thread-safe. O preço dessa garantia é que ela pode gerar deadlock quando duas classes se inicializam mutuamente:

```java
class A { static B b = new B(); }   // <clinit> de A precisa de B
class B { static A a = new A(); }   // <clinit> de B precisa de A

// Thread 1 inicia A → segura o lock de A → precisa de B
// Thread 2 inicia B → segura o lock de B → precisa de A
// → deadlock, e ele não aparece em thread dump como lock de monitor comum
```

> **Armadilha:** esse deadlock é particularmente traiçoeiro porque **não aparece como contenção de monitor** nos eventos JFR habituais — o lock de inicialização é interno da JVM. O sintoma é um startup que trava sem consumir CPU. Em thread dump, as threads aparecem em `Class.forName` ou no primeiro uso da classe, sem um `- waiting to lock` óbvio.

### Instrumentação: agentes e `ClassFileTransformer`

Agentes registrados com `-javaagent:` interceptam os bytes **antes** de `defineClass()`:

```
findClass(name)
  → lê os bytes do .class
  → cada ClassFileTransformer registrado transforma os bytes
       (ByteBuddy, ASM, AspectJ, JaCoCo, agentes de APM)
  → os bytes resultantes vão para defineClass()
```

O custo é proporcional ao **número de classes transformadas**, não ao número de classes usadas — e o default da maioria dos agentes é instrumentar tudo. Restringir o escopo por pacote é o ajuste de startup com melhor relação custo-benefício em aplicações instrumentadas (caso da Seção 8).

### CDS e o AOT cache do Leyden

O ponto de partida é o **Class Data Sharing**: serializar metadados de classes já parseadas e verificadas em um arquivo, que o HotSpot mapeia por `mmap` no startup seguinte. Classes vindas do arquivo **não passam por verificação de bytecode** — ela já foi feita no dump.

No baseline 25, porém, o CDS clássico foi absorvido por algo maior. O **Projeto Leyden** estendeu a ideia para um **AOT cache** que guarda não apenas metadados, mas classes já **carregadas e ligadas**, e perfis de método:

**Tabela 1.2.2-4 — Evolução do warm-up por versão**

| Mecanismo | JEP | Versão | O que guarda |
|---|---|---|---|
| CDS / AppCDS | 310, 341 | 10, 12 | Metadados de classes, parseados e verificados |
| Dynamic CDS | 350 | 13 | O mesmo, gerado na saída da JVM (`-XX:ArchiveClassesAtExit`) |
| **AOT class loading & linking** | **483** | **24** | Classes já carregadas **e ligadas** |
| **Ergonomia de linha de comando** | **514** | **25** | — (simplifica a criação para um único comando) |
| **AOT method profiling** | **515** | **25** | Perfis de execução, para o JIT partir aquecido |

> **Específico de versão (JDK 25):** a criação do cache passou a ter um **fluxo de um comando** graças à JEP 514:
>
> ```bash
> # Treino e criação em um passo: o cache é escrito no shutdown da JVM
> java -XX:AOTCacheOutput=app.aot -cp app.jar com.app.Main
>
> # Uso
> java -XX:AOTCache=app.aot -cp app.jar com.app.Main
> ```
>
> O fluxo de dois passos da JEP 483 continua válido e é o que você quer quando o treino roda em um ambiente diferente do build:
>
> ```bash
> java -XX:AOTMode=record -XX:AOTConfiguration=app.aotconf -cp app.jar com.app.Main
> java -XX:AOTMode=create -XX:AOTConfiguration=app.aotconf \
>      -XX:AOTCache=app.aot -cp app.jar
> ```
>
> A JEP 514 também introduziu a variável `JDK_AOT_VM_OPTIONS` e substituição de `%p` nos caminhos.

> **Armadilha:** o cache é **sensível ao classpath e à versão do JDK**. Mudou o JAR, mudou a ordem do classpath ou atualizou o JDK, o cache é silenciosamente ignorado e você volta ao startup normal sem nenhum erro. Em CI, gere o cache no mesmo passo que produz o artefato final e valide com `-Xlog:aot` que ele está realmente sendo usado — caso contrário, você terá um arquivo inútil e a falsa impressão de que otimizou o startup.

> **Pós-baseline:** a JEP 516 (JDK 26) estende o AOT cache para funcionar com qualquer coletor, removendo a restrição atual.

### Lambdas e hidden classes

Lambdas não são classes anônimas compiladas: são criadas em tempo de execução via `invokedynamic`.

```java
list.stream().filter(s -> s.startsWith("A")).toList();
```

Na primeira execução do `invokedynamic`, o *bootstrap method* `LambdaMetafactory.metafactory()` gera uma classe e a define como **hidden class** via `MethodHandles.Lookup.defineHiddenClass()`.

> **Específico de versão (JDK 17+):** a API antiga `sun.misc.Unsafe::defineAnonymousClass` foi deprecada no JDK 15, marcada para remoção no 16 e **removida no JDK 17** (JDK-8266760). No baseline 25 ela não existe — hidden classes (JEP 371) são o único caminho. Note que a substituição não é total: hidden classes não suportam *constant-pool patching*, o que afetou frameworks que dependiam disso.

Hidden classes não são visíveis por reflection nem pelo dicionário do loader, e são coletadas quando o `Lookup` que as criou se torna inalcançável — o que resolve a classe de vazamento que as antigas classes anônimas da VM produziam. Ainda assim, **cada lambda distinto ocupa espaço no Metaspace**, e aplicações com dezenas de milhares deles pagam por isso no footprint e no startup.

---

## 5. Ferramentas e Instrumentação

### `jcmd VM.classloader_stats` e `VM.classloaders`

```bash
jcmd $(pgrep -f MinhaApp) VM.classloader_stats
```

As colunas reais são:

```
ClassLoader        Parent             CLD*               Classes  ChunkSz  BlockSz  Type
0x0000000000000000 0x0000000000000000 0x00007f...        1234     ...      ...      <boot class loader>
0x000000061c0a1234 0x000000061c0a5678 0x00007f...         850     ...      ...      jdk.internal.loader.ClassLoaders$AppClassLoader
0x000000061c0b1111 0x000000061c0a1234 0x00007f...         150     ...      ...      lab.PluginClassLoader
0x000000061c0b2222 0x000000061c0a1234 0x00007f...         150     ...      ...      lab.PluginClassLoader   ← e mais um a cada recarga
```

- **`CLD*`** é o ponteiro para o `ClassLoaderData`, a estrutura que agrega tudo que o loader definiu.
- **`ChunkSz`/`BlockSz`** são o Metaspace reservado e efetivamente usado por aquele loader — é aqui que se vê o custo real do leak.

O sinal de leak é **múltiplas linhas do mesmo `Type`, com contagem de classes idêntica**, uma por ciclo de recarga.

```bash
# Hierarquia em árvore, mais legível para entender a topologia
jcmd $(pgrep -f MinhaApp) VM.classloaders
```

### Logging de carregamento

```bash
# Uma linha por classe carregada, com origem
java -Xlog:class+load=info:file=classload.log:time,uptime -jar app.jar

wc -l classload.log        # quantas classes
# e os timestamps da primeira e da última linha dão o tempo total da fase

# Carregamento do AOT cache / CDS
java -Xlog:aot -XX:AOTCache=app.aot -jar app.jar
```

> **Armadilha:** `-verbose:class` faz o mesmo que `-Xlog:class+load=info`, mas sem controle de destino ou formato — em produção, o volume de I/O de log de milhares de classes distorce a própria medição que você está tentando fazer. Prefira o unified logging com saída para arquivo.

### JFR

```bash
jcmd <PID> JFR.start duration=300s settings=profile filename=/tmp/cl.jfr

jfr print --events jdk.ClassLoaderStatistics /tmp/cl.jfr   # periódico: classes por loader
jfr print --events jdk.ClassLoad /tmp/cl.jfr               # carregamento individual
```

`jdk.ClassLoaderStatistics` é um evento periódico — é a série temporal que transforma "o Metaspace está alto" em "o número de loaders cresce monotonicamente", que é o diagnóstico.

### Heap dump para achar o retentor

```bash
jcmd <PID> GC.heap_dump /tmp/heap.hprof
```

No Eclipse MAT: localizar o `ClassLoader` suspeito, então **Path to GC Roots → exclude weak/soft references**. O caminho resultante é literalmente a lista de referências que precisam ser removidas.

---

## 6. Metodologia Prática

### Diagnosticar `ClassCastException` de mesmo nome

```java
System.out.println("tipo do objeto : " + obj.getClass().getName());
System.out.println("loader do obj  : " + obj.getClass().getClassLoader());
System.out.println("loader esperado: " + TargetType.class.getClassLoader());
// loaders diferentes → tipos incompatíveis, por definição
```

A correção quase nunca é mexer no cast. É garantir que o tipo compartilhado venha de **um único loader** — tipicamente extraindo a interface ou o DTO para um artefato carregado pelo parent comum, importado por ambos os lados.

### Diagnosticar ClassLoader leak

```bash
# 1. Confirmar o crescimento (execute antes e depois de N recargas)
jcmd <PID> VM.classloader_stats

# 2. Se a contagem de loaders do mesmo Type cresce → leak confirmado
# 3. Achar o retentor
jcmd <PID> GC.heap_dump /tmp/heap.hprof
#    Eclipse MAT → Path to GC Roots, excluindo referências fracas
# 4. Corrigir e repetir o passo 1 para validar
```

O passo 4 é o que fecha o ciclo do Módulo 1.1.1: a correção só está validada quando a mesma medição que revelou o problema deixa de mostrá-lo.

### Medir o impacto do class loading no startup

```bash
# Baseline
java -Xlog:class+load=info:file=cl-base.log -jar app.jar

# Com AOT cache (JDK 25, fluxo de um comando)
java -XX:AOTCacheOutput=app.aot -jar app.jar     # treino
java -XX:AOTCache=app.aot -Xlog:aot -jar app.jar # uso, confirmando no log
```

Compare o tempo até a primeira requisição atendida — não o tempo até o processo subir. Como sempre, meça com percentis sobre várias execuções: startup tem variância alta.

### Quando criar um ClassLoader customizado

**Tabela 1.2.2-5 — Matriz de decisão**

| Caso | Precisa de loader próprio? | Por quê |
|---|---|---|
| Aplicação monolítica | Não | Sem necessidade de isolamento |
| Sistema de plugins | Sim, um por plugin | Isolar dependências conflitantes entre plugins |
| Hot reload em desenvolvimento | Sim, descartável | Recarregar sem reiniciar a JVM |
| Multi-tenant com código por cliente | Sim, um por tenant | Isolamento de código |
| Só quer "recarregar configuração" | **Não** | Um `ClassLoader` é a ferramenta errada — use um objeto de configuração recarregável |

A última linha existe porque é o erro mais comum: introduzir um ClassLoader customizado — e todo o risco de leak que vem com ele — para um problema que não exigia isolamento de tipos.

### Evitar leaks

```java
// ThreadLocal em pool de threads: sempre limpar
try {
    CTX.set(new MyContext());
    doWork();
} finally {
    CTX.remove();   // sem isto, a thread do pool retém o loader indefinidamente
}

// URLClassLoader é Closeable
try (URLClassLoader cl = new URLClassLoader(urls, parent)) {
    Class<?> plugin = cl.loadClass("com.plugin.Main");
    // ...
}   // fecha os JARs; o loader fica elegível para coleta se nada mais o referenciar
```

Outras fontes recorrentes: drivers JDBC registrados no `DriverManager`, shutdown hooks, listeners em singletons, caches de reflection, e `ServiceRegistry` do `javax.imageio`.

> **Armadilha:** `close()` **não** libera o Metaspace por si só. Ele fecha os arquivos JAR e impede novos carregamentos, mas o loader só é coletado quando nenhuma referência forte o alcança. Chamar `close()` e continuar guardando um objeto criado por ele não resolve nada — e essa é a razão mais comum para "eu fecho o ClassLoader e o Metaspace continua crescendo".

---

## 7. Hands-on / Laboratório

### Objetivo

Observar a hierarquia real, reproduzir o `ClassCastException` de mesmo nome, separar loading de initialization, e provocar um ClassLoader leak medindo o Metaspace.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      2 núcleos são suficientes
RAM:      mínimo 2 GB disponíveis
Tempo:    ~2 min de execução + 60 min de análise
```

Reaproveite o projeto do laboratório 1.1.1 — `pom.xml`, `Dockerfile` e o artefato `target/benchmarks.jar` já existem lá. Crie os arquivos abaixo em `src/main/java/lab/`.

```bash
cd lab-1.1.1
docker build -t lab-1.2.2 .
docker run --rm --cpus=2 --memory=2g --entrypoint java lab-1.2.2 \
    -cp target/benchmarks.jar lab.ClassLoaderDemo
```

### Parte 1 — Hierarquia, identidade e as fases

**Listing 1.2.2-1 — `src/main/java/lab/LazyInit.java`**

```java
package lab;

public class LazyInit {
    static {
        System.out.println("  → LazyInit.<clinit> executou AGORA");
    }
}
```

**Listing 1.2.2-2 — `src/main/java/lab/ClassLoaderDemo.java`**

```java
package lab;

import java.net.URL;
import java.net.URLClassLoader;

public class ClassLoaderDemo {

    public static void main(String[] args) throws Exception {
        System.out.println("=== HIERARQUIA ===");
        System.out.println("String  → " + String.class.getClassLoader() + "   (null = Bootstrap)");
        System.out.println("Demo    → " + ClassLoaderDemo.class.getClassLoader());

        System.out.print("\nCadeia (App → Bootstrap): ");
        for (ClassLoader cl = ClassLoaderDemo.class.getClassLoader(); cl != null; cl = cl.getParent()) {
            System.out.print(cl.getClass().getSimpleName() + " → ");
        }
        System.out.println("null (Bootstrap)");

        // --- Identidade de classe ---
        // O parent é o PLATFORM loader: isso isola do App ClassLoader e é o que
        // torna a demonstração possível (ver a Armadilha na Seção 2).
        URL[] urls = { ClassLoaderDemo.class.getProtectionDomain()
                           .getCodeSource().getLocation() };
        ClassLoader platform = ClassLoader.getPlatformClassLoader();

        try (URLClassLoader cl1 = new URLClassLoader(urls, platform);
             URLClassLoader cl2 = new URLClassLoader(urls, platform)) {

            Class<?> demo1 = cl1.loadClass("lab.ClassLoaderDemo");
            Class<?> demo2 = cl2.loadClass("lab.ClassLoaderDemo");

            System.out.println("\n=== IDENTIDADE ===");
            System.out.println("demo1 == demo2 : " + (demo1 == demo2));
            System.out.println("mesmo nome?    : " + demo1.getName().equals(demo2.getName()));
            System.out.println("loader demo1   : " + demo1.getClassLoader());
            System.out.println("loader demo2   : " + demo2.getClassLoader());

            Object inst1 = demo1.getDeclaredConstructor().newInstance();
            try {
                demo2.cast(inst1);
                System.out.println("Cast funcionou — algo está errado no setup do lab!");
            } catch (ClassCastException e) {
                System.out.println("\nClassCastException, como esperado:");
                System.out.println("  " + e.getMessage());
            }
        }

        // --- Loading vs. initialization ---
        System.out.println("\n=== LOADING vs. INITIALIZATION ===");
        ClassLoader app = ClassLoaderDemo.class.getClassLoader();

        Class<?> lazy = Class.forName("lab.LazyInit", false, app);   // carrega, NÃO inicializa
        System.out.println("Carregada: " + (lazy != null) + "  (o <clinit> ainda não rodou)");

        Class.forName("lab.LazyInit", true, app);                    // agora inicializa
        System.out.println("(a linha do <clinit> deve ter aparecido logo acima)");
    }
}
```

### Critério de sucesso — Parte 1

- A cadeia impressa é `AppClassLoader → PlatformClassLoader → null (Bootstrap)`.
- `demo1 == demo2` é `false` **e** `mesmo nome?` é `true` — as duas coisas ao mesmo tempo são o ponto do exercício.
- A mensagem do `ClassCastException` traz `lab.ClassLoaderDemo` dos dois lados.
- A linha do `<clinit>` aparece **entre** as duas chamadas a `Class.forName`, não antes.

### Parte 2 — Leak com Metaspace medido

**Listing 1.2.2-3 — `src/main/java/lab/LeakSimulator.java`**

```java
package lab;

import java.lang.management.ManagementFactory;
import java.lang.management.MemoryPoolMXBean;
import java.net.URL;
import java.net.URLClassLoader;
import java.util.ArrayList;
import java.util.List;

public class LeakSimulator {

    // O leak: uma referência forte a objetos criados por cada loader.
    static final List<Object> retidos = new ArrayList<>();

    public static void main(String[] args) throws Exception {
        boolean vazar = args.length == 0 || !"clean".equals(args[0]);
        System.out.println("Modo: " + (vazar ? "COM leak" : "SEM leak") + "\n");

        URL[] urls = { LeakSimulator.class.getProtectionDomain()
                           .getCodeSource().getLocation() };
        ClassLoader platform = ClassLoader.getPlatformClassLoader();

        for (int i = 1; i <= 30; i++) {
            URLClassLoader cl = new URLClassLoader(urls, platform);
            Class<?> c = cl.loadClass("lab.LazyInit");
            Object instancia = c.getDeclaredConstructor().newInstance();

            if (vazar) {
                retidos.add(instancia);   // impede a coleta do loader
            } else {
                cl.close();               // e nada retém a instância
            }

            if (i % 10 == 0) {
                System.gc();
                Thread.sleep(200);        // dá tempo ao ciclo de unloading
                System.out.printf("Ciclo %2d → Metaspace usado: %6.1f MB%n",
                    i, metaspaceUsadoMB());
            }
        }

        System.out.println("\nConfirme com: jcmd <PID> VM.classloader_stats");
        System.out.println("Pressione Enter para encerrar...");
        System.in.read();
    }

    static double metaspaceUsadoMB() {
        for (MemoryPoolMXBean pool : ManagementFactory.getMemoryPoolMXBeans()) {
            if ("Metaspace".equals(pool.getName())) {
                return pool.getUsage().getUsed() / (1024.0 * 1024.0);
            }
        }
        return -1;
    }
}
```

```bash
java -cp target/benchmarks.jar lab.LeakSimulator          # com leak
java -cp target/benchmarks.jar lab.LeakSimulator clean    # sem leak

# Em outro terminal, enquanto o programa aguarda o Enter:
jcmd $(pgrep -f LeakSimulator) VM.classloader_stats | grep -c URLClassLoader
```

**O que esperar.** Com leak, a contagem de `URLClassLoader` no `VM.classloader_stats` deve ficar próxima de 30 e o Metaspace não recua entre os ciclos. Sem leak, a contagem deve cair após o `System.gc()`, porque nada retém os loaders.

> **Armadilha:** `System.gc()` é uma *sugestão*, e o descarregamento de classes só acontece em ciclos que o processam. Se a contagem não cair no modo `clean`, isso não invalida o exercício — repita com `-XX:+UnlockDiagnosticVMOptions -XX:+ExplicitGCInvokesConcurrent` ou aumente o número de ciclos. O comportamento a observar é a **diferença entre os dois modos**, não o valor absoluto de nenhum deles.

### Exercícios de extensão

1. No modo `clean`, remova o `cl.close()` mas continue sem reter a instância. A contagem ainda cai? O que isso diz sobre o papel de `close()` versus o papel da alcançabilidade?
2. Rode com `-XX:MaxMetaspaceSize=32m` no modo com leak. Em qual ciclo aparece o `OutOfMemoryError`, e qual é exatamente a mensagem?
3. Gere um AOT cache do `ClassLoaderDemo` com `-XX:AOTCacheOutput` e compare o tempo de startup com e sem ele, usando `-Xlog:aot` para confirmar que o cache foi de fato usado.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### `ClassCastException` entre bundles OSGi

*Sistema: servidor OSGi, módulos de negócio em bundles separados.*

Um bundle de relatórios recebia um objeto `Pedido` de um bundle de pedidos e o cast falhava com o nome idêntico dos dois lados. Dois dias de investigação.

```java
System.out.println(pedido.getClass().getClassLoader());  // loader do bundle-pedidos
System.out.println(Pedido.class.getClassLoader());       // loader do bundle-relatorios
```

**Causa:** ambos os bundles empacotavam a própria cópia de `Pedido.class`. Cada um definiu a classe no seu loader, e os tipos resultantes são incompatíveis.

**Correção:** extrair `Pedido` para um bundle de API, exportado por ele e importado pelos dois — de modo que exista **uma única definição**, em um único loader. A lição generaliza para qualquer arquitetura com isolamento de classes: os tipos que cruzam a fronteira precisam vir do ancestral comum.

### Metaspace crescendo a cada redeploy

*Sistema: servidor de aplicação Java EE, aplicação Spring MVC, redeploy pela interface administrativa.*

Depois de cerca de quinze redeploys, `OutOfMemoryError: Metaspace`. O `VM.classloader_stats` mostrava quinze loaders de aplicação vivos, cada um com alguns milhares de classes.

**Causa:** o driver JDBC estava empacotado **dentro** do WAR e se registrava no `DriverManager` no startup. O `DriverManager` pertence ao módulo `java.sql`, carregado pelo **Platform ClassLoader**, que vive enquanto a JVM viver. A referência ao driver — uma classe do loader da aplicação — ficava pendurada nesse registro, e bastava ela para reter o loader inteiro.

> **Insight:** este é o padrão de leak mais instrutivo que existe, porque a referência retentora aponta na direção "errada": de um componente de vida longa do JDK para uma classe de vida curta da aplicação. Sempre que um objeto de escopo global aceita registro — driver, shutdown hook, listener, `ThreadLocal` de pool — ele é um candidato a reter o loader de quem se registrou.

**Correção:** mover o JAR do driver para o classpath compartilhado do servidor, e desregistrá-lo explicitamente no `contextDestroyed()` do `ServletContextListener`.

### Startup degradado por agente de instrumentação

*Sistema: Spring Boot em Kubernetes, agente de APM, `readinessProbe` com timeout de 30 s.*

O startup ficou próximo do timeout, causando *flapping* de pods. O `-Xlog:class+load=info` revelou um número de classes carregadas muito acima do esperado para a aplicação — a diferença era instrumentação, aplicada a tudo que passava pelo `ClassFileTransformer`, incluindo bibliotecas e classes do próprio JDK.

**Correção:** restringir o agente aos pacotes da aplicação. O startup voltou à faixa normal sem perda de observabilidade relevante, porque os spans que importavam eram os do código próprio.

**Lição metodológica:** o custo de um agente é proporcional ao número de classes que ele **transforma**, não ao número que a aplicação **usa**. O default costuma ser "tudo", e quase nenhuma equipe revisa esse default.

---

## 9. Anti-patterns

### Anti-pattern 1 — Assumir que mesmo nome é mesmo tipo

Em qualquer ambiente com mais de um ClassLoader, o nome binário não identifica o tipo. Ao ver um `ClassCastException` com nomes idênticos, imprima os loaders dos dois lados antes de qualquer outra hipótese.

### Anti-pattern 2 — `URLClassLoader` sem `close()` — e achar que `close()` basta

```java
// ❌ JARs ficam abertos, e o loader nunca é liberado
URLClassLoader cl = new URLClassLoader(urls, parent);

// ✅ Fecha os JARs...
try (URLClassLoader cl = new URLClassLoader(urls, parent)) { /* ... */ }
```

Mas atenção ao segundo erro, mais sutil: `close()` libera os arquivos, **não** o Metaspace. Se qualquer objeto criado por aquele loader continuar alcançável, o loader permanece vivo e nenhuma classe é descarregada.

### Anti-pattern 3 — `Class.forName()` sem loader explícito

```java
// ❌ Usa o loader da classe chamadora — em framework, raramente é o certo
Class<?> c = Class.forName("com.plugin.Main");

// ✅ Explicitar o loader do contexto
ClassLoader ctx = Thread.currentThread().getContextClassLoader();
Class<?> c = Class.forName("com.plugin.Main", true, ctx);
```

### Anti-pattern 4 — `<clinit>` com trabalho pesado

```java
// ❌ A primeira thread a tocar a classe paga o custo, segurando o lock de
//    inicialização — e qualquer outra thread que toque a classe fica bloqueada
class Config {
    static final Map<String, String> VALUES = loadFromDatabase();
}
```

Além da latência imprevisível, isso é exatamente o ingrediente do deadlock de inicialização da Seção 4. Prefira inicialização explícita e controlada, em um ponto do ciclo de vida que você escolhe.

### Anti-pattern 5 — ClassLoader customizado como solução para recarregar configuração

Se o objetivo é recarregar *dados*, um ClassLoader é a ferramenta errada: ele traz isolamento de tipos que você não pediu e risco de leak que você não precisa. Use um objeto de configuração recarregável e reserve loaders customizados para quando você realmente precisa de **código** isolado.

### Anti-pattern 6 — Confundir visibilidade de módulo com problema de ClassLoader

`IllegalAccessError` mencionando "does not export" é um problema de **módulo**, não de classpath. Nenhuma reorganização de JARs resolve; a correção é `--add-exports` ou `--add-opens` — ou, melhor, parar de acessar internals do JDK.

---

## 10. Checklist Operacional

### Antes do deploy

- [ ] Drivers JDBC e bibliotecas que se auto-registram estão no classpath compartilhado, não dentro do artefato recarregável
- [ ] Todo ClassLoader customizado chama `registerAsParallelCapable()` no seu `<clinit>`
- [ ] Todo ClassLoader descartável é fechado **e** não deixa objetos alcançáveis para trás
- [ ] Agentes de instrumentação têm filtro de pacotes configurado
- [ ] AOT cache (ou CDS) avaliado para o startup, e validado com `-Xlog:aot`
- [ ] `-XX:MaxMetaspaceSize` definido (Módulo 1.2.1: é flag de diagnóstico)

### Diagnóstico de `ClassNotFoundException` / `NoClassDefFoundError`

- [ ] Distinguir os dois: `ClassNotFoundException` = não encontrada; `NoClassDefFoundError` = encontrada, mas o `<clinit>` falhou antes (procure a exceção **original**, mais acima no log)
- [ ] Confirmar qual loader fez o pedido e se a classe está no classpath **dele**
- [ ] Se a mensagem menciona módulo ou "does not export", o problema é JPMS, não ClassLoader

### Diagnóstico de ClassLoader leak

- [ ] `jcmd <PID> VM.classloader_stats` antes e depois de N ciclos
- [ ] Contagem de loaders do mesmo `Type` crescendo monotonicamente → confirmado
- [ ] `jcmd <PID> GC.heap_dump` e, no Eclipse MAT, *Path to GC Roots* excluindo referências fracas
- [ ] Suspeitos habituais verificados: `ThreadLocal` em pool, driver JDBC, shutdown hook, listener em singleton, cache de reflection
- [ ] Correção validada repetindo a **mesma** medição do primeiro passo

### Monitoramento em produção

- [ ] `LoadedClassCount` (`java.lang:type=ClassLoading`) exposto e com alerta de crescimento sustentado
- [ ] Metaspace monitorado com alerta antes de `MaxMetaspaceSize`
- [ ] `jdk.ClassLoaderStatistics` incluído em gravações JFR contínuas

---

## 11. Deep Dive

### Context ClassLoader: a saída de emergência da delegação

A delegação parent-first tem um ponto cego: código carregado por um loader **alto** na hierarquia precisa instanciar classes que só existem **abaixo** dele. `ServiceLoader` é o exemplo canônico — a classe está em `java.base`, mas os provedores em `META-INF/services/` estão nos JARs da aplicação.

A solução é o *context ClassLoader*, um campo por thread que o código de infraestrutura consulta:

```java
ClassLoader cl = Thread.currentThread().getContextClassLoader();
```

Novas threads herdam o context ClassLoader de quem as criou. Servidores de aplicação o ajustam para o loader do deployment antes de chamar código da aplicação.

> **Armadilha:** em pools de threads, o context ClassLoader **vaza entre tasks** — uma task que o troca e não restaura entrega à próxima um contexto errado, e o bug resultante é intermitente e dependente de ordem de execução. Pior: manter um loader de plugin no context de uma thread de pool é, por si só, um leak. Sempre restaure no `finally`:
>
> ```java
> ClassLoader original = Thread.currentThread().getContextClassLoader();
> try {
>     Thread.currentThread().setContextClassLoader(pluginLoader);
>     plugin.execute();
> } finally {
>     Thread.currentThread().setContextClassLoader(original);
> }
> ```

### Desserialização através de fronteiras de loader

`ObjectInputStream` resolve classes pelo loader do caller, o que falha quando os bytes descrevem tipos de outro loader:

```java
ObjectInputStream ois = new ObjectInputStream(in) {
    @Override
    protected Class<?> resolveClass(ObjectStreamClass desc)
            throws IOException, ClassNotFoundException {
        return Class.forName(desc.getName(), false, pluginLoader);
    }
};
```

Aparece em caches distribuídos e replicação de sessão HTTP — qualquer lugar onde bytes atravessam a fronteira que os tipos não atravessam.

### Hidden classes

```java
MethodHandles.Lookup lookup = MethodHandles.lookup();
Class<?> hidden = lookup.defineHiddenClass(classBytes, true,
        MethodHandles.Lookup.ClassOption.NESTMATE).lookupClass();
```

Hidden classes não entram no dicionário do loader, não são encontráveis por `Class.forName` e são coletadas quando o `Lookup` que as criou fica inalcançável. É o mecanismo por trás de lambdas e da maior parte da geração de bytecode moderna — e a razão de essa geração não vazar como vazava com as antigas classes anônimas da VM.

### Carregamento paralelo

Sem `registerAsParallelCapable()`, o lock é o objeto ClassLoader inteiro, e todo o carregamento daquele loader serializa. Com o registro, o lock é por nome de classe. Para aplicações que carregam muitas classes de muitos JARs no startup, a diferença é mensurável — meça a sua com `-Xlog:class+load` antes e depois.

### Retransformação de classes

A JVMTI permite **retransformar** classes já carregadas, substituindo o corpo dos métodos sem restart. É o que permite a debuggers e profilers instrumentarem código em execução.

Os limites são rígidos: não é possível adicionar ou remover campos, métodos, ou alterar a hierarquia de herança — apenas trocar corpos de método. É por isso que ferramentas de hot reload "de verdade" precisam de ClassLoaders descartáveis: mudanças estruturais exigem uma classe nova, e uma classe nova exige um loader novo.

---

## 12. Exercícios

### Básico

**B1 — Identificando loaders**

Imprima `getClassLoader()` para cinco classes: uma de `java.lang`, uma de `java.sql`, uma de `java.desktop` (ex.: `javax.swing.JFrame`), uma do seu código e uma de uma biblioteca de terceiros. Identifique o loader de cada uma e explique o resultado de `java.lang`.

**B2 — A cadeia**

Escreva um programa que percorra `getParent()` até `null` e imprima a hierarquia. Por que o Bootstrap aparece como `null` em vez de um objeto?

**B3 — Loading vs. initialization**

Usando `Class.forName(nome, false, loader)` e depois com `true`, demonstre em que momento o bloco `static {}` executa. Que consequência prática essa distinção tem para o custo de startup?

---

### Intermediário

**I1 — Child-first**

Escreva um ClassLoader com delegação invertida (tenta local antes de delegar). Qual método você precisa sobrescrever, e por quê? Que categoria de classe você **nunca** deve carregar localmente, mesmo em child-first — e o que acontece se você fizer isso?

**I2 — Provocando e curando um leak**

Usando o `LeakSimulator` da Seção 7, execute nos dois modos e compare a contagem de loaders. Depois, no modo com leak, limpe a lista `retidos`, force GC e meça de novo. A contagem cai? Por quê?

**I3 — Medindo o AOT cache**

Gere um AOT cache para uma aplicação com o fluxo de um comando do JDK 25 e meça o startup com e sem ele. Reporte a diferença em ms e em percentual, sobre pelo menos 10 execuções de cada. Como você confirma que o cache foi realmente usado?

---

### Avançado

**A1 — Sistema de plugins com descarga real**

Implemente uma interface `Plugin` carregada pelo App ClassLoader e plugins concretos em `URLClassLoader` separados. Ao "descarregar" um plugin, comprove com `VM.classloader_stats` que o loader desapareceu. Liste três armadilhas que impediriam a descarga mesmo com o código aparentemente correto.

**A2 — Custo de um agente**

Escreva um agente `java.lang.instrument` que registre nome da classe, loader e thread para classes de um prefixo. Meça o overhead no startup. Como você isolaria o custo de *transformar* do custo de *observar*?

**A3 — Análise de política de delegação**

Investigue como um servidor de aplicação (Tomcat, por exemplo) implementa isolamento de WARs. Responda: (a) a política é parent-first ou child-first? (b) por que essa escolha? (c) que classes são sempre delegadas ao parent, independentemente da política, e o que aconteceria se não fossem?

---

<details>
<summary>Gabarito — clique para expandir</summary>

**B1:** `java.lang.String` → `null`, o Bootstrap. `java.sql.DriverManager` → `PlatformClassLoader` (o módulo `java.sql` não é `java.base`). `javax.swing.JFrame` → `PlatformClassLoader` (módulo `java.desktop`). Sua classe e a biblioteca de terceiros → `AppClassLoader`, porque ambas vêm do classpath. O `null` de `java.lang` **não** significa ausência de loader: o Bootstrap é implementado em C++ e não possui um objeto Java que o represente, então a API devolve `null` por convenção. Consequência prática: `String.class.getClassLoader().loadClass(...)` lança `NullPointerException` — um erro comum em código genérico que assume que todo loader é um objeto.

**B2:** Percorrendo `getParent()` a partir de uma classe da aplicação: `AppClassLoader → PlatformClassLoader → null`. O `null` marca o Bootstrap pela mesma razão do B1. Note que a cadeia tem **dois** objetos, não três — o terceiro nível existe conceitualmente mas não como objeto Java. Por isso o laço deve terminar em `null` e imprimir o Bootstrap à parte, em vez de tentar chamar um método nele.

**B3:** Com `initialize = false` a classe é carregada e ligada, mas o `<clinit>` não roda; ele só executa na chamada com `initialize = true` (ou no primeiro uso ativo). A consequência prática é grande: **o custo de carregar não é o custo de inicializar**. Uma aplicação pode carregar milhares de classes rapidamente e depois pagar centenas de milissegundos em um punhado de `<clinit>` que tocam disco, rede ou banco. Ao investigar startup lento, separe as duas fases — `-Xlog:class+load` mostra a primeira, mas não a segunda. Isso também explica por que CDS e AOT cache aceleram o startup sem eliminar todo o custo: eles atacam loading e linking, não a inicialização, que é código Java arbitrário e precisa rodar.

**I1:** É preciso sobrescrever **`loadClass()`**, não `findClass()`. `findClass()` é chamado pelo `loadClass()` padrão *depois* da delegação; alterá-lo não muda a ordem. A inversão consiste em tentar `findLoadedClass` → `findClass` local → e só então delegar ao parent. As classes que você **nunca** deve carregar localmente são as do JDK — `java.*`, `javax.*`, `jdk.*` e afins. Duas coisas acontecem se tentar: para pacotes `java.*` a própria JVM recusa a definição com `SecurityException` ("Prohibited package name"); para os demais, você consegue definir uma cópia e cria dois tipos incompatíveis para uma classe do sistema, o que produz `ClassCastException` em qualquer fronteira e pode quebrar invariantes internos do runtime. Por isso toda implementação child-first real (Tomcat, OSGi) mantém uma lista de prefixos sempre delegados ao parent.

**I2:** No modo com leak, a contagem fica próxima de 30, porque cada instância em `retidos` mantém vivo o objeto `Class`, que mantém vivo o loader. No modo `clean` a contagem cai, já que nada referencia os loaders. Ao limpar `retidos` e forçar GC no modo com leak, **a contagem deve cair** — é a demonstração de que o leak nunca esteve nas classes em si, e sim na alcançabilidade do loader. Se não cair imediatamente, é porque o descarregamento de classes só ocorre em ciclos de GC que o processam, e `System.gc()` é apenas uma sugestão: repita, ou use um coletor/flags que garantam o ciclo. O aprendizado é que "liberar Metaspace" nunca é uma operação direta — é uma consequência de tornar um loader inalcançável.

**I3:** Fluxo de um comando (JDK 25, JEP 514):

```bash
java -XX:AOTCacheOutput=app.aot -cp app.jar com.app.Main   # treino: escreve no shutdown
java -XX:AOTCache=app.aot -cp app.jar com.app.Main         # uso
```

Meça o tempo **até a primeira requisição atendida com sucesso**, não até o processo subir — são coisas diferentes e só a primeira é o que o `readinessProbe` observa. Rode ao menos 10 vezes cada configuração e reporte mediana e p90, não a média: startup tem variância alta por causa de page cache e escalonamento (Módulo 1.1.2). *Como confirmar que o cache foi usado:* `-Xlog:aot` mostra o mapeamento do cache; sem ele, você não tem como distinguir "o cache não ajudou" de "o cache foi silenciosamente ignorado". Essa distinção é essencial porque o cache é **invalidado sem aviso** por mudança de classpath, de ordem do classpath ou de versão do JDK — o modo de falha default é degradar em silêncio, não errar.

**A1:** O esqueleto: `Plugin` é uma interface no App ClassLoader (o ancestral comum), e cada plugin concreto vive em um `URLClassLoader` cujo parent é o App. Isso é o que permite ao host conversar com o plugin — o tipo `Plugin` vem de um único loader, então é um único tipo (Seção 8, caso OSGi). Para descarregar: soltar todas as referências a instâncias e a objetos `Class`, fechar o loader, forçar GC, e verificar com `VM.classloader_stats`. *Três armadilhas que impedem a descarga mesmo com código correto:* (1) **`ThreadLocal` em thread de pool** — a thread sobrevive ao plugin e retém o contexto, e portanto o loader; (2) **registro em objeto de escopo global** — shutdown hook, listener em singleton, driver JDBC, timer: a referência aponta do componente de vida longa para a classe de vida curta, exatamente o padrão do caso da Seção 8; (3) **context ClassLoader não restaurado** em uma thread de pool, que é uma variante da primeira e a mais difícil de encontrar, porque o campo não é visível no código da aplicação. Vale acrescentar uma quarta, específica de ferramentas: um profiler ou debugger anexado pode reter objetos `Class` e mascarar o teste.

**A2:** O agente implementa `ClassFileTransformer` e, em `transform()`, registra `className`, o `ClassLoader` recebido como parâmetro e `Thread.currentThread()` — devolvendo `null` para não modificar os bytes. Registre-o no `premain()`. *Medição do overhead:* compare o tempo de startup com e sem `-javaagent`, com pelo menos 10 execuções de cada, reportando mediana e p90; e use `-Xlog:class+load` para obter o número de classes, derivando um custo por classe. *Como isolar transformar de observar* — este é o ponto do exercício: rode **três** configurações, não duas. (i) Sem agente. (ii) Com o agente devolvendo `null` (apenas observa: paga o custo de ser chamado para cada classe, mas não o de reescrever bytes). (iii) Com o agente devolvendo um array de bytes reescrito, ainda que a transformação seja identidade — o que força a JVM pelo caminho de redefinição. A diferença entre (i) e (ii) é o custo de observação; entre (ii) e (iii), o custo de transformação. Sem essa separação, é fácil atribuir ao seu código de instrumentação um custo que é, na verdade, do mecanismo de reescrita da JVM.

**A3:** (a) **Child-first** (na terminologia do Tomcat, o `WebappClassLoader` procura primeiro nos seus próprios repositórios, com exceções). (b) A escolha existe para dar **isolamento de versão**: cada aplicação web precisa poder trazer sua própria versão de uma biblioteca sem que a versão do servidor prevaleça. Com parent-first estrito, o JAR do servidor sempre venceria e duas aplicações no mesmo container não poderiam usar versões diferentes da mesma dependência. (c) São sempre delegadas ao parent: as classes do JDK (`java.*`, `javax.*` do próprio runtime) e as classes das APIs de contrato entre container e aplicação — Servlet, JSP e afins. O motivo é o mesmo do I1: se a aplicação carregasse sua própria cópia de `jakarta.servlet.http.HttpServletRequest`, o objeto que o container passa para o `service()` da aplicação seria de um tipo incompatível com o que a aplicação declara receber, e toda requisição falharia com `ClassCastException` — ou, mais provavelmente, um `NoSuchMethodError` na ligação. A regra geral que emerge: **os tipos que atravessam a fronteira precisam vir do ancestral comum**, e a política child-first só é segura quando essa exceção é explicitamente preservada.

</details>

---

## 13. Resumo Executivo

- **A identidade de uma classe é `{ClassLoader, nome binário}`, não o nome.** Duas definições da mesma classe por loaders diferentes são tipos incompatíveis — daí o `ClassCastException` com nomes idênticos dos dois lados.
- **A delegação parent-first é um mecanismo de segurança, não de organização:** ela impede que um JAR do classpath substitua uma classe do JDK. Toda política child-first precisa reintroduzir essa proteção à mão, com uma lista de pacotes sempre delegados.
- **Só se descarrega ClassLoader inteiro, nunca classe individual.** Uma única referência forte esquecida retém todo o grafo de classes daquele loader — e o objeto retentor costuma ser minúsculo, enquanto o dano fica no Metaspace, que nenhum heap dump mostra.
- **`close()` não libera Metaspace.** Ele fecha os JARs; a liberação só ocorre quando nada mais alcança o loader. Confundir os dois é a causa mais comum de "eu fecho o loader e o Metaspace continua crescendo".
- **`InstanceKlass` vive no class space do Metaspace**, com teto default de 1 GB — não no espaço non-class. Aplicações que geram muitos proxies podem esgotá-lo com o Metaspace total ainda folgado, e aí `MaxMetaspaceSize` não tem efeito.
- **Carregar não é inicializar.** Uma classe pode estar carregada e ligada com o `<clinit>` ainda por rodar. CDS e AOT cache aceleram loading e linking, mas **não** a inicialização, que é código Java arbitrário.
- **No baseline 25, o warm-up é AOT cache, não apenas CDS:** JEP 483 (JDK 24) guarda classes carregadas e ligadas; JEP 514 (JDK 25) reduziu a criação a um comando (`-XX:AOTCacheOutput`); JEP 515 acrescenta perfis de método. O cache é invalidado em silêncio por mudança de classpath ou de JDK — valide com `-Xlog:aot`.
- **Loaders customizados não são parallel-capable por default:** sem `registerAsParallelCapable()`, o lock é o loader inteiro e todo o carregamento daquele subsistema serializa.
- **`Unsafe::defineAnonymousClass` foi removida no JDK 17.** Lambdas e geração de bytecode usam hidden classes (JEP 371), que são coletadas com o `Lookup` que as criou — mas cada lambda distinto ainda ocupa Metaspace.
- **Visibilidade de módulo é um eixo separado do ClassLoader:** `IllegalAccessError` com "does not export" não se resolve mexendo em classpath. A correção é `--add-exports`/`--add-opens`.
- **O diagnóstico de leak é sempre o mesmo:** `VM.classloader_stats` para confirmar o crescimento, heap dump e *Path to GC Roots* para achar o retentor, e a **mesma medição** repetida para validar a correção.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.3.1

Os módulos 1.2.x mapearam onde as coisas vivem e como as classes chegam lá. O **Módulo 1.3.1 — GC Foundations: Generational Hypothesis e Algoritmos Base** muda o foco do Metaspace para o **heap**, e do ciclo de vida de *classes* para o de *objetos*.

### O que você aprenderá

- Por que a hipótese geracional sustenta todos os coletores modernos — e em que workloads ela falha.
- Como os objetos fluem entre Eden, survivors e old generation, e o que decide a promoção.
- Os algoritmos base — mark-sweep, mark-compact e copying — e seus trade-offs de throughput contra pausa.
- A diferença real entre minor, major e full GC em escopo, custo e frequência.
- Como habilitar e ler GC logs com `-Xlog:gc*` no baseline 25.

### Evolução de conhecimento

**Tabela 1.2.2-6 — Do class loading ao GC**

| Conceito em 1.2.2 | Como evolui em 1.3.1 |
|---|---|
| Metaspace: onde as classes vivem | Heap: onde os objetos vivem |
| Descarregar exige loader inalcançável | Coletar exige objeto inalcançável — mesma regra, outro grafo |
| ClassLoader leak → Metaspace cheio | Retenção de objetos → heap cheio → GC overhead |
| `defineClass()` aloca no Metaspace | `new` aloca via TLAB no Eden |
| Classes de Bootstrap/App nunca coletadas | Objetos coletados conforme geração e alcançabilidade |

A continuidade conceitual é maior do que parece: em ambos os casos, a pergunta é **o que ainda alcança isto a partir de uma raiz**. O que muda é o grafo e o custo de percorrê-lo.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| JEP 483 — "Ahead-of-Time Class Loading & Linking" | JEP | O AOT cache do Leyden: o que significa guardar classes já ligadas e por que isso ataca a fase mais cara do startup. |
| JEP 514 — "Ahead-of-Time Command-Line Ergonomics" | JEP | O fluxo de um comando do baseline 25 e as opções (`AOTCacheOutput`, `JDK_AOT_VM_OPTIONS`). |
| JEP 371 — "Hidden Classes" | JEP | A mecânica das hidden classes e por que substituíram `Unsafe::defineAnonymousClass`. |
| JEP 261 — "Module System" | JEP | Como os módulos introduzem um eixo de acessibilidade independente do ClassLoader — a distinção da Seção 3. |
| JEP 350 — "Dynamic CDS Archives" | JEP | O passo intermediário entre AppCDS manual e o AOT cache atual. |
| OpenJDK source — `classLoaderData.cpp`, `instanceKlass.cpp` | Código | A implementação real do `ClassLoaderData` e da `InstanceKlass` — as estruturas por trás do `VM.classloader_stats`. |
| Apache Tomcat — "Class Loader HOW-TO" | Docs | A política de delegação de um container real, com a lista de pacotes sempre delegados ao parent — base do exercício A3. |
| Aleksey Shipilëv — "JVM Anatomy Quark #12: Native Memory Tracking" | Blog | Como ler o consumo de memória por categoria, incluindo o efeito do CDS nas tabelas internas de símbolos. |
