# Módulo 2.2.1 — Bytecode Profundo: Verifier, Constant Pool e JVMS

> **Pré-requisitos:** módulos 1.2.1 (Mapa da JVM), 1.2.2 (Class Loading), 1.4.1 (JIT Compilation), 1.6.3 (JMH Microbenchmarks)
> **Tempo estimado:** 6 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas. JMH 1.37+, ASM 9.7+, ByteBuddy 1.15+ nas versões usadas nos exemplos.

---

## Objetivos de Aprendizagem

Ao final deste módulo você será capaz de:

1. Desmontar um `.class` com `javap -v`, localizar a constant pool, o `StackMapTable` e os atributos por nome, e explicar o que cada campo do cabeçalho (`magic`, `minor_version`, `major_version`) significa.
2. Diagnosticar a causa raiz de um `VerifyError` originado por instrumentação de bytecode sem `COMPUTE_FRAMES`, e corrigi-lo.
3. Medir com JMH — nunca com `System.currentTimeMillis()` — o custo de boxing, dispatch virtual/lambda e reflection, reportando alocação via `-prof gc` em vez de confiar em tabelas de terceiros.
4. Escolher, para um dispatcher com N operações, entre `if-else`, `switch(String)`, `Map<String,Runnable>` e `Map<String,Integer>+switch(int)`, justificando pela leitura do bytecode gerado e pela complexidade assintótica de cada instrução de dispatch.
5. Explicar por que lambdas em Java são compiladas para classes ocultas (*hidden classes*, JEP 371) em vez de classes nomeadas, e o que isso muda para quem audita ou instrumenta bytecode gerado em runtime.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Não corresponde a um incidente específico nem a uma empresa identificável — é uma composição de sintomas que aparecem repetidamente em relatos de engenharia sobre instrumentação de bytecode e sobre falsas correlações após deploy. Casos públicos com citação aparecem na Seção 14.

Um time de plataforma mantinha um agente Java de observabilidade instalado via `-javaagent` em todos os serviços. O agente usava manipulação de bytecode para injetar temporizadores no início e no fim de cada método público, sem exigir mudança de código nas aplicações instrumentadas. Funcionava havia meses.

Depois de uma atualização de rotina do JDK no ambiente de produção, o agente começou a lançar `VerifyError: Expecting a stackmap frame at branch target` em uma fração pequena, mas crescente, das classes carregadas — e apenas em produção; o ambiente de desenvolvimento, rodando a mesma versão de JDK, não reproduzia o erro com a mesma frequência. A equipe de segurança que investigou o sintoma inicial ("código executando que não estava nos JARs deployados", visto no APM como frames com nomes sintéticos) tinha, na verdade, encontrado apenas o efeito colateral visível de uma causa mais profunda: o agente reescrevia bytecode e nunca havia recomputado corretamente os frames de verificação depois da instrumentação — o problema estava dormente e só se manifestava para os métodos cuja forma de controle de fluxo (branches, tamanho de bytecode) cruzasse um limiar que tornava o `StackMapTable` desatualizado detectável pelo verifier mais recente.

Em um cenário relacionado, um desenvolvedor investigava por que uma chamada de método aparentemente estável no perfil de CPU sofria uma queda súbita de performance depois de rodar por horas. `-Xlog:deoptimization` (ou, de forma equivalente e mais verbosa para depuração pontual, `-XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation -XX:+TraceDeoptimization`) mostrava um `uncommon_trap` recorrente com motivo `class_check` no mesmo `compileId`. A causa raiz: o tipo real do objeto passado ao método em runtime era uma subclasse que só começava a aparecer sob uma condição de negócio rara — o verifier havia aceitado o bytecode (o tipo declarado era compatível), mas o compilador C2 havia especulado, a partir do perfil de tipos observado pelo interpretador e por C1, que o tipo era único — e a especulação, eventualmente, falhou.

Nenhum dos dois casos é sobre um bug do JDK. Ambos são sobre **não entender a camada de bytecode** — o formato binário que fica entre o código-fonte Java e a execução, e que carrega as regras de segurança de tipo que o restante da JVM assume como verdadeiras.

### Por que isto importa em produção

| Consequência de ignorar bytecode | Impacto observável |
|---|---|
| Agente/framework instrumenta sem `COMPUTE_FRAMES` | `VerifyError` intermitente, correlacionado com a forma do método, não com a carga |
| Ausência de leitura de bytecode ao investigar deoptimização | Investigação de "regressão de performance" sem causa, meses de suspeita infundada sobre GC ou hardware |
| Desconhecimento de como lambdas/records/sealed classes compilam | Decisões de design (capturar vs. não capturar, boxing implícito) tomadas sem noção do custo real |
| Comparar bytecode de JDKs diferentes sem checar `major_version` | `UnsupportedClassVersionError` em produção após deploy cruzado (build em uma versão, runtime em outra) |
| Tratar `invokevirtual`/`invokedynamic` como "mágica lenta" sem entender inline caching | Micro-otimizações prematuras que não atacam o gargalo real, ou o oposto: aceitar overhead real como "normal" |

### Sintomas de que este módulo se aplica ao seu problema

- Um agente Java (APM, profiler contínuo, mock de teste) causa `VerifyError` ou `LinkageError` apenas em certas versões de JDK ou apenas para certos métodos.
- Você precisa auditar o que um framework (Spring AOP, Hibernate, Mockito, ByteBuddy-based) realmente gera em bytecode, porque a documentação não é suficiente.
- Um método é deoptimizado repetidamente e você precisa entender, a partir do bytecode e do perfil de tipos, por que o compilador especulou errado.
- Uma revisão de código discute se uma lambda "aloca" ou se um `switch(String)` é tão rápido quanto um `switch(int)` — e ninguém consegue justificar a resposta além de "eu li em algum lugar".

Entender bytecode profundamente serve a quatro necessidades concretas: **auditar** agentes e frameworks que modificam bytecode em runtime; **diagnosticar deoptimizações**, cuja causa raiz frequentemente está em informação de tipo carregada desde o bytecode; **quantificar o overhead de abstrações modernas** (lambdas, records, sealed classes, pattern matching) a partir do que o compilador realmente gera, não do que parece razoável assumir; e **investigar `VerifyError`/`LinkageError`** em produção, que sem este modelo mental parecem aleatórios.

> **Fonte primária:** Java Virtual Machine Specification, Java SE 25 — <https://docs.oracle.com/javase/specs/jvms/se25/html/> (Capítulo 4, Class File Format; Capítulo 6, Instruction Set). Ben Evans, Martijn Verburg, Jason Clark — *The Well-Grounded Java Developer* (2nd ed., Manning 2022), capítulo sobre bytecode e classloading `[verificar: numeração exata de capítulo na edição impressa/eletrônica]`.

---

## 2. Fundamentos Conceituais

### 2.1 O que é bytecode, precisamente

**Bytecode** é a representação binária, independente de plataforma, de um programa Java compilado, definida pelo formato de arquivo `.class` da JVMS. Não é "assembly genérico" nem um formato intermediário informal — é um formato de arquivo com estrutura fixa, versionado, cuja semântica de cada instrução (opcode) é definida formalmente pela especificação. A JVM nunca executa código-fonte Java: `javac` traduz `.java` em `.class`, e é o `.class` — bytecode mais metadados — que a JVM carrega, verifica, liga e executa (via interpretador e, depois, via compilação JIT).

Duas confusões comuns que vale eliminar de saída:

- **Bytecode não é a mesma coisa que "linguagem intermediária" no sentido do CLR (.NET) ou LLVM IR.** O bytecode da JVM é fortemente tipado a nível de instrução (existem opcodes distintos para `int`, `long`, `float`, `double`, referência), tem uma máquina de pilha (stack machine) como modelo de execução — não uma máquina de registradores — e carrega verificação de segurança de tipo como parte do contrato de carregamento de classe, não como uma etapa opcional.
- **"Compilar" tem dois sentidos completamente diferentes neste módulo.** `javac` *compila* Java para bytecode (compilação estática, ahead-of-time, acontece uma vez). O JIT (C1/C2) *compila* bytecode para código de máquina nativo (compilação dinâmica, guiada por perfil, pode acontecer várias vezes para o mesmo método, com deoptimização revertendo o resultado). Este módulo trata do artefato produzido pelo primeiro; o Módulo 1.4.1 (pré-requisito) trata do segundo.

### 2.2 O pipeline de vida de uma classe

```mermaid
flowchart TD
    A["Código-fonte (.java)"] -->|javac| B[".class — bytecode + constant pool"]
    B --> C["ClassLoader: lê os bytes"]
    C --> D["Verifier: valida tipos, stack, branches"]
    D --> E["Linking: Preparation (statics) + Resolution (símbolos, lazy)"]
    E --> F["Initialization: executa &lt;clinit&gt;"]
    F --> G["Interpreter (Tier 0)"]
    G -->|método fica quente| H["C1 (Tiers 1-3, com profiling)"]
    H -->|método muito quente| I["C2 (Tier 4, otimizado)"]
    I -.->|especulação de tipo falha: uncommon trap| G
```

O laço de volta de C2 para o interpretador é deliberado no diagrama: é a **deoptimização**, mecanismo central do segundo caso da Seção 1. Ela existe porque o compilador otimiza com base em um perfil de tipos observado, e o bytecode — que descreve apenas o tipo *declarado*, não o tipo *real* de cada objeto em cada execução — não constrange essa especulação a priori. O verifier garante que o código é **seguro** (não viola invariantes de tipo do bytecode); ele não garante que o JIT vai adivinhar certo qual subtipo aparecerá.

### 2.3 A Constant Pool como tabela de símbolos

A **Constant Pool** é a estrutura mais importante de um `.class` além do próprio bytecode dos métodos. Ela contém todos os valores literais, nomes de classe, nomes de método, descritores de tipo e referências a campos/métodos, indexados por posição — nunca por nome direto no meio do bytecode.

```
Constant Pool (exemplo simplificado):
#1  = Methodref  #6.#20        // java/lang/Object."<init>":()V
#2  = Fieldref   #5.#21        // MyClass.value:I
#3  = String     #22           // "hello"
#4  = Integer    42
#5  = Class      #23           // MyClass
#6  = Class      #24           // java/lang/Object
...
#22 = Utf8       hello
#23 = Utf8       MyClass
#24 = Utf8       java/lang/Object
```

Uma instrução como `invokevirtual #7` não carrega o nome do método nem sua classe — carrega um índice. A resolução do símbolo (transformar `#7` num ponteiro real para o método) acontece **lazily**, na primeira execução daquele ponto do bytecode, e o resultado fica cacheado no próprio *constant pool cache* da JVM (estrutura interna do HotSpot, não parte do arquivo `.class`) para as chamadas seguintes. Esse desenho tem uma consequência direta e frequentemente ignorada: **carregar uma classe não implica resolver todos os símbolos que ela referencia** — só resolve o que efetivamente é executado.

**Checkpoint.** *Por que o bytecode referencia índices na constant pool em vez de nomes de classe diretamente?*

<details>
<summary>Resposta</summary>

Para permitir **lazy resolution**: a JVM só resolve o símbolo (procura a classe, verifica acessibilidade, localiza o método/campo) na primeira execução daquele ponto do bytecode — não no momento em que a classe é carregada. Isso significa que uma classe pode ser carregada com sucesso mesmo referenciando símbolos que nunca existirão em runtime, desde que o caminho de código que os usa nunca seja executado. É também o que torna prático carregar bibliotecas grandes: o custo de resolução é amortizado ao longo da execução, não pago de uma vez no `ClassLoader.loadClass`.

</details>

### 2.4 Verificação vs. validação vs. medição — três coisas que este módulo distingue

O restante do módulo depende de manter três noções separadas, porque a literatura as mistura com frequência:

- **Verificação (verification)** é o processo formal, executado pela JVM durante o carregamento, que garante que o bytecode não pode violar a segurança de tipo — é obrigatório, especificado pela JVMS, e roda para *todo* `.class`, gerado por `javac` ou por qualquer outra ferramenta.
- **Validação (validation)**, no sentido usado neste módulo, é uma checagem estrutural mais ampla e às vezes mais rígida do formato do arquivo — por exemplo, iniciativas como a `JDK-8267650` (ver Seção 11) endurecem regras estruturais do class file além do que o verifier clássico de tipos checa.
- **Medição (measurement)** é o que você faz com JMH para saber o custo real de uma instrução ou abstração no *seu* hardware, com o *seu* JDK. Nenhuma tabela de "ciclos por instrução" publicada substitui isso — ver a Seção 6 e o Protocolo de Veracidade do curso.

---

## 3. Base Teórica

### 3.1 A gramática formal do arquivo `.class`

A JVMS define o `.class` como uma estrutura binária fixa, expressa em notação `u1`/`u2`/`u4` (inteiros sem sinal de 1, 2 e 4 bytes):

```
ClassFile {
    u4             magic;              // sempre 0xCAFEBABE
    u2             minor_version;
    u2             major_version;
    u2             constant_pool_count;
    cp_info        constant_pool[constant_pool_count - 1];
    u2             access_flags;       // public, final, abstract, ...
    u2             this_class;         // índice na CP
    u2             super_class;        // índice na CP
    u2             interfaces_count;
    u2             interfaces[interfaces_count];
    u2             fields_count;
    field_info     fields[fields_count];
    u2             methods_count;
    method_info    methods[methods_count];
    u2             attributes_count;
    attribute_info attributes[attributes_count];
}
```

`magic = 0xCAFEBABE` é o único campo verdadeiramente imutável desde a JVMS 1.0. `minor_version` é `0` para a esmagadora maioria dos class files — a única exceção relevante ao baseline deste curso é discutida na Seção 11 (Deep Dive), envolvendo recursos em preview.

### 3.2 `major_version`: a fórmula e a tabela completa

A relação entre versão do JDK e `major_version` é uma fórmula simples e reproduzível, não uma lista arbitrária:

```
major_version = versão_do_JDK + 44
```

| JDK | `major_version` | Verificação |
|---|---|---|
| 8  | 52 | 8 + 44 = 52 |
| 11 | 55 | 11 + 44 = 55 |
| 17 | 61 | 17 + 44 = 61 |
| 21 | 65 | 21 + 44 = 65 |
| 24 | 68 | 24 + 44 = 68 |
| **25** | **69** | **25 + 44 = 69 (baseline deste módulo)** |

A JVMS SE 25 declara suporte a "class files with major version numbers 45 through 69" — ou seja, um runtime JDK 25 executa qualquer `.class` produzido desde a primeira JVMS até o próprio baseline (compatibilidade retroativa total), mas **não o inverso**: um `.class` com `major_version = 69` não carrega em um JDK 21 ou anterior. O erro observável é `UnsupportedClassVersionError`, e a mensagem inclui os dois números (`class file version 69.0, this version of the Java Runtime only recognizes class file versions up to 65.0`), o que já entrega o diagnóstico sem precisar de `javap`.

> **Armadilha:** builds que compilam com `--release 25` mas fazem deploy em uma imagem de runtime `eclipse-temurin:21-jre` falham no `main()` com `UnsupportedClassVersionError` — e o erro aparece como "a aplicação não sobe", não como um erro de bytecode óbvio. Confira sempre que a imagem de build e a imagem de runtime declaram a mesma major version, especialmente em pipelines com etapas de build e run separadas (multi-stage Docker).

### 3.3 Descriptors e signatures — gramática formal

Cada campo e método carrega um **descriptor**: uma string compacta que codifica seu tipo, sem espaços e sem nomes de parâmetro.

```
Tipos primitivos e void:
I  int      J  long      D  double    F  float
Z  boolean  B  byte       C  char      S  short
V  void (apenas como retorno)

Referências e arrays:
Ljava/lang/String;   → String (sempre prefixo L, sufixo ; )
[I                    → int[]
[[I                   → int[][]
[Ljava/lang/String;   → String[]

Descriptor de método: (parâmetros)retorno
(Ljava/lang/String;I)V   → void metodo(String, int)
(II)Ljava/lang/String;   → String metodo(int, int)
()V                      → void metodo()
```

**Signatures** são um atributo separado (`Signature`), introduzido para carregar informação de generics que o *type erasure* remove do descriptor. O descriptor de `List<String> getNames()` é `()Ljava/util/List;` — a informação de que a lista contém `String` já foi apagada; ela só sobrevive, para reflection e para o compilador em compilações subsequentes (ex.: bibliotecas que leem generics via reflection, como frameworks de serialização), no atributo `Signature`, com uma gramática mais rica que aceita parâmetros de tipo.

| Aspecto | Descriptor | Signature |
|---|---|---|
| Obrigatório? | Sim, todo campo/método tem um | Só existe se o elemento usa generics |
| Sobrevive a type erasure? | É o resultado do erasure | Carrega o tipo genérico original |
| Usado por | Verifier, resolução de overload, `invokevirtual`/`invokespecial` | Reflection (`Method.getGenericReturnType()`), ferramentas de análise estática |
| Atributo do class file | Faz parte da assinatura do `method_info`/`field_info` | Atributo `Signature` (JVMS 4.7.9) |

---

## 4. Funcionamento na JVM

### 4.1 O Verifier: mecânica, não mágica

O verifier roda durante o *linking* (mais precisamente, a etapa que a JVMS chama de *verification*, entre *loading* e *preparation*). Seu objetivo é provar, estaticamente, que o bytecode não pode violar a segurança de tipos da JVM em nenhuma execução possível — inclusive bytecode gerado por ferramenta, ou deliberadamente malicioso.

**O que o verifier checa, especificamente:**

1. **Formato estrutural** — magic number, contagens consistentes, índices de constant pool dentro dos limites.
2. **Correção de tipo por instrução** — cada opcode opera sobre tipos compatíveis (`iadd` exige dois `int` no topo do stack, não um `int` e uma referência).
3. **Consistência de stack** — o operand stack nunca fica negativo, nunca excede `max_stack`, e tem a mesma "forma" de tipos em qualquer ponto onde múltiplos caminhos de controle convergem.
4. **Validade de branches** — saltos (`goto`, `if*`) sempre apontam para o início de uma instrução, nunca para o meio de uma instrução multi-byte.
5. **Retorno consistente** — todo caminho de execução que retorna produz um valor do tipo declarado (ou nenhum, para `void`).
6. **Inicialização antes de uso** — um objeto não pode ser usado antes que seu construtor termine (com a exceção controlada de `this` dentro do próprio construtor, antes do `super()`/`this()`).
7. **Acesso `protected`** — subclasses de pacotes diferentes não podem acessar membros `protected` de instâncias que não sejam do próprio tipo ou de um subtipo dele.

**Mecanismo real — como o merge de tipos funciona em um branch:**

```
if (condition) {
    // stack: [String]
} else {
    // stack: [Integer]
}
// stack após o merge: [Object] — o supertipo comum de String e Integer
```

Isso não é uma regra ad-hoc: é a aplicação de uma função de *join* sobre a retícula (lattice) de tipos da JVM, que sobe pela hierarquia de superclasses até encontrar o ancestral comum. Se os dois ramos produzissem tipos sem ancestral comum além de `Object` (o que sempre existe, já que `Object` é raiz), o merge resultaria em `Object` — o que é seguro, mas descarta informação de tipo que o compilador da linguagem-fonte tinha e que o JIT não vai recuperar sozinho.

> **Específico de versão:** desde o Java 6 (`major_version 50`), o verifier usa o atributo `StackMapTable` — um conjunto de "fotografias" do tipo do stack e das variáveis locais em cada ponto que é alvo de branch, pré-computado por `javac` (ou por qualquer ferramenta de geração de bytecode que se preze). Antes disso, o verifier fazia *data-flow analysis* completo em runtime, recalculando o merge de tipos a cada carregamento de classe — mais lento e mais complexo de implementar corretamente. Desde o JDK 8, `-XX:-UseSplitVerifier` não tem mais efeito algum: o suporte à flag foi **removido no JDK 8** (JDK-8009595; a JVM ignora a opção e imprime aviso de que o suporte foi removido desde a 8.0). Não é, portanto, uma mudança "recente" em relação ao baseline 25 — é uma flag morta há mais de uma década, mencionada aqui apenas porque ainda aparece em material desatualizado.

**Checkpoint.** *Bytecode instrumentado por um agente passa sem erro em JDK 17 mas falha com `VerifyError` ao rodar em um JDK mais novo (21 ou 25). O que inspecionar primeiro?*

<details>
<summary>Resposta</summary>

O `StackMapTable` da classe **gerada pelo agente**, via `javap -v` na classe já instrumentada (não na classe original). A causa mais provável é que a ferramenta de instrumentação (ASM, ByteBuddy, cglib) modificou o bytecode — inseriu instruções, criou ou removeu branches — sem recalcular o `StackMapTable`, e o verifier de uma versão mais nova (ou apenas mais rigorosa quanto a inconsistências que antes passavam por acidente de implementação) rejeita o frame desatualizado. A correção do lado da instrumentação é sempre a mesma: usar `ClassWriter.COMPUTE_FRAMES` (ASM) ou o equivalente na ferramenta em uso, para que os frames sejam recomputados a partir do bytecode final, não copiados do bytecode original.

</details>

### 4.2 Instruções essenciais e a mecânica de dispatch

**Load/store** movem valores entre variáveis locais e o operand stack:

```
iload_0   // carrega int da variável local 0 para o stack
aload_1   // carrega referência da variável local 1
istore_2  // remove int do stack, armazena na variável local 2
```

**Acesso a campo**, sempre via índice de constant pool:

```
getfield  #5  // campo de instância
putfield  #5  // escreve campo de instância
getstatic #6  // campo estático
putstatic #6  // escreve campo estático
```

**Invocação** — a família mais relevante para entender custo de abstração:

```
invokevirtual   #7   // despacho polimórfico (dynamic dispatch)
invokespecial   #8   // construtores, super, métodos private
invokestatic    #9   // métodos estáticos — sem despacho
invokeinterface #10  // chamada via tipo de interface
invokedynamic   #11  // lambda, method reference, string concat (JDK 9+)
```

`invokestatic` e `invokespecial` resolvem para um único método concreto conhecido em tempo de link — não há despacho, apenas uma chamada direta. `invokevirtual` e `invokeinterface`, ao contrário, resolvem para um **ponto de entrada que depende do tipo real do receptor em runtime** — é aqui que o mecanismo de *inline caching* do HotSpot entra, e vale explicar o algoritmo em vez de tratá-lo como mágica:

1. **Call site "unlinked"** — a primeira execução de um `invokevirtual` não tem cache; a JVM faz o lookup completo na vtable do tipo real do receptor.
2. **Monomorphic inline cache (IC)** — depois da primeira chamada, o call site é reescrito para apontar diretamente ao método resolvido, guardado por uma checagem rápida do ponteiro de klass do receptor (`se klass == X, salte direto para X.metodo`). Se o guard sempre passa, o JIT pode eventualmente **inlinar** o corpo do método, eliminando a chamada por completo.
3. **Bimorphic** — quando um segundo tipo concreto aparece no mesmo call site, o HotSpot expande o guard para uma checagem de duas vias (`se klass == X, chame X; senão se klass == Y, chame Y`) — ainda inlinável nos dois ramos, mas sem eliminar o branch.
4. **Megamorphic** — acima de um pequeno número de tipos distintos no mesmo call site, o HotSpot desiste de manter um cache polimórfico pequeno e volta ao **dispatch real via vtable/itable**: um lookup indexado pelo ponteiro de klass, sem inlining, sem previsão de branch confiável, repetido a cada chamada.

Esse é o mecanismo — não "megamorphic é mágico e lento", mas "megamorphic força um lookup indexado que o processador não consegue prever, e que o compilador não pode inlinar porque não há um único alvo estável para especializar". O perfil de tipo que alimenta essa decisão vem do próprio interpretador e de C1 (tiers com profiling), que contam, por call site, quais klasses concretas passaram por ali — é esse contador que o C2 usa para decidir se vale a pena especular monomórfico.

**Branches e switch:**

```
ifeq / ifne        // salta se topo do stack == / != 0
if_icmpeq           // salta se dois ints são iguais
goto                // salto incondicional
tableswitch         // switch com range contíguo de valores — O(1), indexado
lookupswitch        // switch com valores esparsos — O(log n), busca binária
```

A escolha entre `tableswitch` e `lookupswitch` não é feita pelo runtime — é decidida por `javac` em tempo de compilação, a partir da densidade dos valores de `case`. Isso importa diretamente para `switch(String)`, tratado na Seção 6.

### 4.3 `invokedynamic`, bootstrap methods e lambdas

Desde o Java 8, lambdas e method references são compilados usando `invokedynamic` — a única família de instrução cuja resolução não é feita pela própria JVM de forma fixa, mas delegada a um **bootstrap method** especificado pelo compilador.

```java
// Java source:
Runnable r = () -> System.out.println("hello");
```

```
// Bytecode simplificado:
invokedynamic #1, 0   // "run":()Ljava/lang/Runnable;
// #1 aponta para um BootstrapMethods attribute que referencia
// java.lang.invoke.LambdaMetafactory.metafactory
```

Na primeira execução daquele `invokedynamic`, a JVM invoca `LambdaMetafactory.metafactory` (via `MethodHandle`), que gera — em runtime — uma classe que implementa a interface funcional alvo (`Runnable`, no exemplo). O resultado da primeira invocação é cacheado no *call site* (um `CallSite` real, objeto do pacote `java.lang.invoke`); todas as invocações seguintes daquele mesmo ponto de código reusam o `CallSite` já linkado, sem repetir o custo de geração de classe. A classe gerada por esse processo, desde o JDK 15, é uma **hidden class** — mecanismo aprofundado na Seção 11, porque é diretamente relevante para quem audita bytecode gerado dinamicamente.

> **Insight:** lambdas sem captura de variáveis livres tendem a virar uma única instância reutilizada — o compilador consegue provar que o objeto é imutável e sem estado, então não há razão para recriar. Lambdas que capturam variáveis locais (ou `this`) recebem esses valores como argumentos extras do método sintético gerado por `javac`, e cada invocação do método que as cria produz, em geral, uma nova instância. A palavra-chave é "em geral": isso é uma decisão do `LambdaMetafactory` e não uma garantia formal da JVMS — meça com `-prof gc`, não assuma (ver Seção 6 e o Laboratório da Seção 7).

```java
int x = 42;
// Captura: nova instância a cada chamada deste método (em geral)
Supplier<Integer> capturing = () -> x;

// Sem captura: instância única reaproveitada
Supplier<Integer> nonCapturing = () -> 42;
```

### 4.4 Records, sealed classes e pattern matching no bytecode

**Records** (JEP 395, final no JDK 16) compilam para uma classe `final` com campos privados por componente, construtor canônico, `equals()`/`hashCode()`/`toString()` gerados a partir dos componentes, e um atributo `Record` (JVMS 4.7.30) que lista os componentes para reflection — sem esse atributo, `RecordComponent[]` via reflection não teria como enumerar os campos que compõem o record.

```java
record Point(int x, int y) {}
```

**Sealed classes** (JEP 409, final no JDK 17) adicionam o atributo `PermittedSubclasses` (JVMS 4.7.31) à classe ou interface seladora — uma lista, na própria constant pool, dos únicos tipos autorizados a estendê-la ou implementá-la. O verifier usa esse atributo para impedir, em tempo de carregamento, que uma subclasse não listada seja resolvida contra a superclasse selada — a restrição é reforçada pela JVM, não apenas pelo compilador.

```java
sealed interface Shape permits Circle, Rectangle {}
```

**Pattern matching para `switch`** (final no JDK 21, JEP 441) compila, quando os *patterns* são tipos de uma hierarquia selada exaustivamente coberta, sem `default` implícito de erro — o compilador consegue provar exaustividade estaticamente a partir do `PermittedSubclasses`, e o bytecode gerado combina `instanceof`/`checkcast` com, tipicamente, um dispatch auxiliar baseado em um `typeSwitch` do `SwitchBootstraps` (mecanismo próprio, também via `invokedynamic`) — não um `tableswitch`/`lookupswitch` clássico sobre um valor inteiro.

---

## 5. Ferramentas e Instrumentação

### 5.1 `javap`: o desassemblador padrão

```bash
# Compilar com informação de debug (nomes de variável local no desassemblado)
javac -g MyClass.java

# Desassemblar (assinatura, sem bytecode)
javap MyClass

# Desassemblar com bytecode completo
javap -c MyClass

# Desassemblar com constant pool e todos os atributos
javap -v MyClass       # -v é sinônimo de -verbose

# Desassemblar classe dentro de um JAR
javap -c -classpath myapp.jar com.example.MyClass
```

**Saída de `javap -v` no baseline (JDK 25), comentada linha a linha:**

```
Classfile /path/MyClass.class
  Last modified ...; size 487 bytes
  SHA-256 checksum ...
  Compiled from "MyClass.java"
public class MyClass
  minor version: 0
  major version: 69        ← JDK 25 (69 = 25 + 44)
  flags: (0x0021) ACC_PUBLIC, ACC_SUPER
  this_class: #5           // MyClass
  super_class: #6          // java/lang/Object
  interfaces: 0, fields: 1, methods: 2, attributes: 1
Constant pool:
   #1 = Methodref  #6.#20  // java/lang/Object."<init>":()V
   ...

public int add(int, int);
  descriptor: (II)I
  flags: (0x0001) ACC_PUBLIC
  Code:
    stack=2, locals=3, args_size=3   ← max_stack, max_locals (inclui 'this')
    0: iload_1     ← carrega parâmetro 1 ('a'; local 0 é 'this' em método de instância)
    1: iload_2     ← carrega parâmetro 2 ('b')
    2: iadd        ← soma
    3: ireturn     ← retorna int
    LineNumberTable:
      line 5: 0
    LocalVariableTable:
      Start  Length  Slot  Name   Signature
          0       4     0  this   LMyClass;
          0       4     1     a   I
          0       4     2     b   I
```

> **Armadilha:** o índice do primeiro parâmetro em um método de **instância** é o slot local **1**, não 0 — o slot 0 é sempre `this`. Em um método **`static`**, não existe `this`, e o primeiro parâmetro ocupa o slot **0**. Esse detalhe, aparentemente trivial, é exatamente onde o gabarito original deste módulo errou (ver Seção 12, Questão 1) — e é um erro comum de quem lê bytecode de cabeça sem checar `LocalVariableTable`.

### 5.2 Bibliotecas de manipulação e análise de bytecode

**ASM** (baixo nível, foco em performance de geração/leitura):

```java
ClassReader cr = new ClassReader("com.example.MyClass");
ClassWriter cw = new ClassWriter(ClassWriter.COMPUTE_FRAMES | ClassWriter.COMPUTE_MAXS);
ClassVisitor cv = new ClassVisitor(Opcodes.ASM9, cw) {
    @Override
    public MethodVisitor visitMethod(int access, String name,
                                      String descriptor, String signature,
                                      String[] exceptions) {
        System.out.println("Método: " + name + descriptor);
        return super.visitMethod(access, name, descriptor, signature, exceptions);
    }
};
cr.accept(cv, ClassReader.EXPAND_FRAMES);
```

`Opcodes.ASM9` continua sendo o valor estável e recomendado nas versões atuais do ASM (9.7+); a constante não mudou de nome com o avanço de versão menor da biblioteca — apenas passou a reconhecer major versions de class file mais recentes internamente.

**ByteBuddy** (alto nível, API fluente, usado por Mockito, Hibernate, Micronaut):

```java
new ByteBuddy()
    .subclass(MyService.class)
    .method(ElementMatchers.named("process"))
    .intercept(MethodDelegation.to(MyInterceptor.class))
    .make()
    .load(MyService.class.getClassLoader())
    .getLoaded();
```

**Decompiladores** (CFR, Vineflower/Fernflower) reconstroem uma aproximação do código-fonte a partir do bytecode — úteis para entender rapidamente o que uma dependência de terceiros faz, mas não substituem `javap` quando a pergunta é "que instrução exata está sendo executada" (o decompilador já fez escolhas de reconstrução que escondem detalhes de baixo nível, como boxing implícito ou a forma exata do dispatch).

### 5.3 Auditando bytecode gerado dinamicamente por agentes

```bash
# Dump de classes de proxy geradas por LambdaMetafactory (hidden classes de lambda)
java -Djdk.internal.lambda.dumpProxyClasses=/tmp/lambdas MyApplication

# Dump de classes geradas por ByteBuddy
java -Dnet.bytebuddy.dump=/tmp/bytebuddy MyApplication

# Inspecionar o que foi gerado
javap -c /tmp/lambdas/MyClass\$\$Lambda*.class
```

Essas duas propriedades de sistema continuam válidas no baseline 25 e são a primeira ferramenta a usar sempre que a pergunta for "o que este framework realmente gerou" — sem elas, você só vê o efeito (comportamento em runtime, ou um `VerifyError`), nunca a causa.

---

## 6. Metodologia Prática

### 6.1 Como (não) medir custo de instrução — e como medir de verdade

É comum encontrar tabelas de "custo em ciclos por instrução bytecode" circulando em material de treinamento. A tentação de reproduzir uma tabela assim aqui é grande porque ela é didaticamente conveniente — mas apresentar números de ciclos sem hardware declarado, sem metodologia e sem fonte citável violaria diretamente o Protocolo de Veracidade deste curso.

A tabela abaixo é mantida **apenas como intuição de ordem relativa**, com o rótulo explícito de que ela não é um resultado medido:

> **Ordem de grandeza ilustrativa — não medida.** Os valores abaixo não vêm de nenhuma medição realizada para este módulo, nem de uma fonte citável verificada. Servem só para dar uma noção qualitativa de "o que tende a ser mais caro que o quê" depois de compilação JIT — nunca use estes números em uma decisão de engenharia. A única forma correta de obter esses números é o exercício guiado logo abaixo, no seu próprio hardware, com o seu próprio JDK.

| Instrução/situação | Ordem relativa esperada | Por que essa ordem, qualitativamente |
|---|---|---|
| `iload`/`istore` | Tende a desaparecer | Após JIT, valores vivem em registrador; a instrução não sobrevive à compilação |
| `iadd`/`imul` | Baixíssimo | Mapeia quase 1:1 para uma instrução aritmética de CPU |
| `getfield`/`putfield` | Baixo | Desreferência de memória, tipicamente L1/L2 se o objeto está quente no cache |
| `invokestatic`/`invokespecial` | Baixo | Sem despacho — alvo único resolvido em tempo de link |
| `invokevirtual` monomórfico | Baixo (pode ir a zero com inlining) | Guard de klass previsível + possível inlining |
| `invokevirtual` megamórfico | Sensivelmente mais alto | Lookup indexado em vtable, sem inlining, branch imprevisível |
| `new` (fast path, TLAB com espaço) | Baixo | Incremento de ponteiro (bump allocation) |
| `new` (slow path, TLAB cheia) | Mais alto, variável | Dispara lógica de alocação fora do fast path — potencialmente contribui para uma coleta |

**Exercício guiado — produza os seus próprios números com `-prof perfasm`:**

```bash
# Requer hsdis instalado para o seu JDK (ver Módulo 1.6.3, §3.7, onde
# perfasm já foi introduzido, e Módulo 3.4.1 para a instalação detalhada)
java -jar benchmarks.jar BytecodeCostBenchmark -prof perfasm -f 1 -wi 5 -i 5
```

O output anotado do `perfasm` mostra o assembly x86/aarch64 real gerado por C2 para cada benchmark, com o percentual de amostras de tempo por instrução. É a única forma legítima, neste curso, de afirmar "instrução X custa aproximadamente Y no meu hardware" — porque o número vem com hardware, JDK e workload declarados, exatamente como o Protocolo de Veracidade exige.

**Checkpoint.** *Antes de aceitar qualquer número de "custo em ciclos" como o da tabela acima, o que fazer?*

<details>
<summary>Resposta</summary>

Reproduzir a medição você mesmo, com JMH e `-prof perfasm` (ou, no mínimo, `-prof gc`/`-prof perfnorm` quando o interesse é alocação ou contadores de hardware) no seu próprio hardware. Custo pós-JIT depende de microarquitetura do processador, do tier de compilação atingido, do estado do inline cache no call site, e de detalhes de layout de memória (alinhamento, localidade de cache) que uma tabela genérica não pode capturar. Uma tabela sem essas variáveis declaradas é, na melhor das hipóteses, uma heurística de ordem de grandeza — nunca um número de engenharia.

</details>

### 6.2 Inspecionando bytecode para localizar ineficiências

```bash
# Boxing implícito: javac gera invokestatic para Integer.valueOf()/intValue()
javap -c MyClass | grep "Integer.valueOf\|Integer.intValue"

# Alocação de StringBuilder em concatenação dentro de loop
javap -c MyClass | grep -A2 "StringBuilder"

# Confirmar se um switch(String) virou tableswitch (denso) ou lookupswitch (esparso)
javap -c MyClass | grep -E "tableswitch|lookupswitch"
```

### 6.3 Diagnosticando deoptimizações causadas por informação de tipo

O JIT compila com base no tipo observado em runtime pelo profiling do interpretador/C1. Se um tipo novo, não visto antes naquele call site, aparece depois da compilação especulativa, o compilador **deoptimiza**: descarta o código nativo gerado e volta ao interpretador até acumular perfil suficiente para recompilar com uma estratégia mais genérica (ou a mesma especulação, se o tipo novo for raro o bastante).

```java
// C2 pode compilar assumindo que 'list' é sempre ArrayList, se foi o único
// tipo visto no perfil até aquele ponto — mesmo sem qualquer garantia estática disso
void process(List<String> list) {
    list.get(0);  // invokevirtual — alvo especulado monomórfico
}
```

```bash
# Correto: -XX:+TraceDeoptimization é uma flag DIAGNÓSTICA — exige
# -XX:+UnlockDiagnosticVMOptions, senão a JVM recusa a linha de comando.
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation -XX:+TraceDeoptimization \
     MyApp 2>&1 | grep class_check

# Alternativa mais limpa para produção — unified logging, sem flags diagnósticas:
java -Xlog:deoptimization=info:file=deopt.log:time,uptime MyApp

# Ou, preferencialmente, via JFR (correlaciona com o resto da gravação):
jfr print --events jdk.Deoptimization rec.jfr
```

> **Armadilha:** o comando original deste módulo, antes da revisão, incluía uma flag adicional (`-XX:+PrintDeoptimizationInfo`) que não foi localizada em nenhuma fonte confiável do HotSpot como uma flag de produto válida — usá-la, como escrita, tende a produzir "Unrecognized VM option" em um JDK padrão. Sempre confira uma flag suspeita com `java -XX:+PrintFlagsFinal -version | grep -i <termo>` antes de publicá-la ou de colar em um runbook.

Para reduzir deoptimizações causadas por tipo em código crítico: use tipos concretos (não interfaces genéricas) quando o design permitir, ou marque classes como `final` — isso remove a possibilidade de subtipos e dá ao JIT uma garantia estática que dispensa o guard de tipo em certos casos.

### 6.4 Escolha entre abstrações com implicações diretas em bytecode

| Abstração | Bytecode gerado | Comportamento após JIT | Quando preferir |
|---|---|---|---|
| Método direto (`invokestatic`/`invokespecial`) | Sem despacho | Inlining trivial quando pequeno | Sempre que a abstração não for necessária |
| Interface com poucos implementadores | `invokeinterface` | Bom se o call site fica monomórfico/bimórfico na prática | APIs polimórficas com cardinalidade baixa de tipos |
| Lambda sem captura | `invokedynamic` → instância reutilizada (em geral) | Equivalente, em geral, a uma chamada de método | Callbacks simples, sem estado |
| Lambda com captura | `invokedynamic` + possível alocação por invocação | Depende de escape analysis conseguir eliminar a alocação | Evitar criar em hot loops sem medir |
| Reflection (`Method.invoke`) | Chamada indireta com checagem de acesso | Mais lenta que chamada direta; melhora após o limiar de inflação do `MethodAccessor` (histórico: 15 invocações), mas ainda carrega overhead de boxing de argumentos/retorno | Evitar em hot path; aceitável fora dele |
| `MethodHandle` | `invokedynamic`/`invokeExact` | Pode aproximar-se de chamada direta quando o `MethodHandle` é mantido `static final` e o JIT consegue tratá-lo como constante | Alternativa de baixo overhead à reflection quando a API permite |

> **Insight (qualificando a linha de reflection):** a afirmação genérica "reflection é 10-100× mais lento" só faz sentido com baseline explícito: comparado a uma chamada `invokevirtual` já inlinada pelo JIT, no mesmo JDK, no mesmo call site, depois de warmup suficiente para que o `MethodAccessor` gerado dinamicamente (o mecanismo que substitui a reflection nativa via JNI depois de um número de invocações) também tenha sido acionado. Sem essas condições — comparação a frio, sem warmup, contra um método que o JIT ainda não conseguiu inlinar de qualquer forma — a diferença observada pode ser bem menor. Meça com JMH no seu cenário antes de tratar isso como regra fixa.

### 6.5 `MethodHandle` e `VarHandle` na prática

```java
// Reflection clássica — overhead de checagem de acesso e boxing a cada chamada
Method m = MyClass.class.getDeclaredMethod("process", int.class);
m.invoke(obj, 42);   // argumento 42 é boxed para Integer/Object[] internamente

// MethodHandle — resolvido uma vez, pode se aproximar de chamada direta
// 'obj' precisa ter o tipo estático MyClass no ponto de chamada, porque
// invokeExact exige correspondência EXATA de tipos estáticos com o MethodType.
MethodHandle mh = MethodHandles.lookup()
    .findVirtual(MyClass.class, "process",
                 MethodType.methodType(void.class, int.class));
mh.invokeExact(obj, 42);

// VarHandle (JDK 9+) para acesso a campo com modos de memória explícitos
VarHandle vh = MethodHandles.lookup()
    .findVarHandle(MyClass.class, "value", int.class);
int val = (int) vh.getVolatile(obj);   // equivalente a leitura de campo volatile
```

---

## 7. Hands-on / Laboratório

### 7.1 Objetivo

Analisar bytecode de código Java real, confirmar hipóteses sobre boxing, captura de lambda e forma de switch usando `javap`, e medir o impacto real com JMH — incluindo alocação, via `-prof gc`.

### 7.2 Ambiente

```
JDK: OpenJDK 25 LTS (Temurin ou equivalente) — build declarado no seu relatório de lab
Ferramentas: javap (incluso no JDK), JMH 1.37+
Hardware mínimo: 2 cores, 2 GB RAM livres para a JVM do benchmark
Tempo esperado: 90-120 minutos
```

### 7.3 Exercício 1 — Boxing vs. primitivo

```java
public class BoxingTest {
    public static int sumPrimitive(int[] arr) {
        int sum = 0;
        for (int x : arr) sum += x;
        return sum;
    }

    public static Integer sumBoxed(Integer[] arr) {
        Integer sum = 0;
        for (Integer x : arr) sum += x;
        return sum;
    }
}
```

Execute `javap -c BoxingTest` e identifique:

1. Onde `Integer.valueOf()` e `Integer.intValue()` aparecem no bytecode de `sumBoxed`.
2. Quantas operações a mais `sumBoxed` executa por iteração de loop, comparado a `sumPrimitive`.

### 7.4 Exercício 2 — Lambda com e sem captura, medido com JMH `-prof gc`

```java
public class LambdaTest {
    public static Runnable noCapture() {
        return () -> System.out.println("no capture");
    }

    public static Runnable withCapture(String msg) {
        return () -> System.out.println(msg);
    }
}
```

Passos:

1. Compare `javap -c LambdaTest` para `noCapture` vs. `withCapture`. Localize a diferença na forma como o argumento do `invokedynamic` é preparado (procure por um `aload`/`getstatic` antes do `invokedynamic` em um dos dois métodos e não no outro).
2. Rode com `-Djdk.internal.lambda.dumpProxyClasses=/tmp/lambda` e inspecione as classes de proxy geradas com `javap -c`.
3. Meça a diferença de alocação com o benchmark JMH completo abaixo — este é o par capturing/non-capturing que o laboratório exige, com `-prof gc` reportando bytes alocados por operação.

```java
import org.openjdk.jmh.annotations.*;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Fork(value = 2, jvmArgs = {"-Xms512m", "-Xmx512m"})
@State(Scope.Thread)
public class LambdaCaptureBenchmark {

    interface IntSupplier2 {
        int get();
    }

    private int field = 42;

    @Benchmark
    public IntSupplier2 createNonCapturing() {
        return () -> 42;                 // constante de compilação — sem captura real
    }

    @Benchmark
    public IntSupplier2 createCapturing() {
        int local = field;                // captura de variável local por valor
        return () -> local;
    }

    @Benchmark
    public int invokeNonCapturing() {
        IntSupplier2 s = () -> 42;
        return s.get();
    }

    @Benchmark
    public int invokeCapturing() {
        int local = field;
        IntSupplier2 s = () -> local;
        return s.get();
    }
}
```

Execução:

```bash
java -jar target/benchmarks.jar LambdaCaptureBenchmark -prof gc
```

> **Medido:** os números que você obterá são o resultado do **seu** lab, não uma medição pré-colhida aqui. Ordem de grandeza esperada: `createNonCapturing` e `invokeNonCapturing` devem reportar `gc.alloc.rate.norm` próximo de zero (a instância reutilizada, quando o `LambdaMetafactory` a mantém como singleton, não é recriada a cada chamada, e o JIT pode inclusive eliminar a criação por escape analysis se a instância não escapar visivelmente do método); `createCapturing` e `invokeCapturing` devem reportar alocação não-nula, tipicamente da ordem de uma dezena de bytes por operação — a instância da lambda mais o slot para o valor capturado. A diferença exata depende de o compilador conseguir aplicar escape analysis + scalar replacement (Módulo 1.4.2) quando a lambda capturante não escapa do método — se você medir zero alocação também na versão capturante, é sinal de que a lambda foi completamente escalarizada, não de que a captura "não aloca por natureza".

### 7.5 Exercício 3 — `tableswitch` vs. `lookupswitch`

```java
public class SwitchTest {
    // Espera-se tableswitch: valores contíguos
    public static String dayName(int day) {
        return switch (day) {
            case 1 -> "Segunda"; case 2 -> "Terça"; case 3 -> "Quarta";
            case 4 -> "Quinta"; case 5 -> "Sexta"; case 6 -> "Sábado";
            case 7 -> "Domingo"; default -> "Inválido";
        };
    }

    // Espera-se lookupswitch: valores esparsos
    public static String statusName(int code) {
        return switch (code) {
            case 200 -> "OK"; case 404 -> "Not Found";
            case 500 -> "Error"; case 301 -> "Redirect";
            default -> "Unknown";
        };
    }
}
```

Confirme no bytecode (`javap -c SwitchTest`) qual instrução cada método usa.

### 7.6 Critérios de sucesso

| # | Critério |
|---|---|
| 1 | Localizar corretamente as instruções de boxing (`Integer.valueOf`/`intValue`) em `sumBoxed` |
| 2 | Confirmar que `noCapture` prepara o `invokedynamic` sem carregar argumento extra, enquanto `withCapture` carrega o parâmetro capturado antes do `invokedynamic` |
| 3 | Confirmar `tableswitch` em `dayName` e `lookupswitch` em `statusName` |
| 4 | JMH: `sumBoxed` deve ser **mais lento** que `sumPrimitive` para arrays de 1.000 elementos — ordem de grandeza esperada de pelo menos 5×, frequentemente entre 10× e 40× dependendo do hardware, porque cada `+=` fora do intervalo do `Integer` cache (-128 a 127) força uma nova alocação via `Integer.valueOf`. Confirme a causa com `-prof gc`: espere algo na faixa de ~16 bytes alocados por `Integer` (cabeçalho de objeto de 12 bytes com compressed oops habilitado por padrão no baseline 25, mais 4 bytes do campo `int`, arredondado ao alinhamento de 8 bytes) — verificável com JOL (`ClassLayout.parseClass(Integer.class).toPrintable()`) se você quiser confirmar o layout exato no seu JDK |
| 5 | `createCapturing`/`invokeCapturing` no Exercício 2 reportam `gc.alloc.rate.norm` mensuravelmente maior que `createNonCapturing`/`invokeNonCapturing` |

---

## 8. Casos Reais

### 8.1 O agente que quebrava só em produção

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Não corresponde a um incidente específico nem a uma empresa identificável.

**Sintomas.** Um agente Java de monitoramento, ativo via `-javaagent`, funcionava sem erro em desenvolvimento, mas causava `VerifyError: Expecting a stackmap frame at branch target` de forma intermitente em produção — sempre para as mesmas poucas classes, nunca para a maioria.

**Hipótese inicial (descartada).** A primeira suspeita foi de incompatibilidade de versão de JDK entre ambientes. Descartada rapidamente: `java -version` reportava a mesma build em ambos.

**Investigação.** O bytecode das classes afetadas foi extraído com `-Djdk.internal.lambda.dumpProxyClasses`/`-Dnet.bytebuddy.dump` (dependendo de qual componente gerava cada classe) e inspecionado com `javap -v`. O `StackMapTable` das classes rejeitadas estava presente, mas inconsistente com o bytecode real do método — sinal claro de instrumentação que alterou o corpo do método sem recalcular os frames.

**Causa raiz.** O agente usava uma versão do ASM anterior ao suporte da major version do JDK em produção, com um `ClassWriter` criado **sem** `COMPUTE_FRAMES`. Enquanto os métodos instrumentados eram simples (poucos branches), o `StackMapTable` original — copiado do bytecode não instrumentado — continuava, por coincidência de forma, compatível o suficiente para passar. Métodos com controle de fluxo mais complexo expunham a inconsistência.

**Solução.** Atualizar a biblioteca de instrumentação para uma versão com suporte confirmado à major version do ambiente-alvo, e adicionar `ClassWriter.COMPUTE_FRAMES | ClassWriter.COMPUTE_MAXS` na criação do `ClassWriter` — eliminando a dependência de que os frames antigos continuassem "compatíveis por acidente".

**Lição metodológica.** `VerifyError` intermitente e correlacionado com a forma do método (não com carga, nem com dados de entrada) é quase sempre um problema de `StackMapTable` desatualizado. O primeiro comando a rodar é `javap -v` na classe **instrumentada**, não na original — comparar as duas revela exatamente onde o frame diverge do bytecode real.

### 8.2 O switch que parecia 10× mais lento

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** A ordem de grandeza citada (~10×) é ilustrativa de uma comparação informal relatada pelo desenvolvedor do caso, não uma medição reproduzida com JMH neste texto — trate como hipótese a confirmar, não como fato.

**Sintomas.** Um dispatcher com cerca de 100 `case` de `String` foi apontado, em profiling informal, como consumindo uma fração desproporcional de CPU comparado ao volume de chamadas.

**Investigação.** `javap -c` no método revelou `lookupswitch`, não `tableswitch`.

**Causa raiz.** Para `switch(String)`, `javac` gera, em duas etapas: primeiro um switch sobre `hashCode()` das strings dos `case` (que pode virar `tableswitch` se os hashes, coincidentemente, forem densos o suficiente) e depois uma cadeia de `equals()` para desambiguar colisões de hash; segundo, o switch de despacho real sobre o índice resultante. Com 100 strings cujos hashes eram esparsos, o primeiro switch virou `lookupswitch` — busca O(log n) em vez de O(1).

**Solução proposta.** Para dispatchers de alta cardinalidade em hot path, mapear a `String` para um código `int` estável (por exemplo, um `enum` ordinal ou um `Map<String,Integer>` de carga única) e usar `switch(int)` no caminho quente — isso garante `tableswitch` quando os códigos forem densos, eliminando a etapa de hashing + equals do despacho por string.

**Lição metodológica.** A afirmação "switch(String) com 100 cases é O(log n)" é sobre o **hashing**, não sobre o despacho final — e mesmo essa complexidade só se manifesta de fato quando os hashes das strings envolvidas são esparsos o bastante para não caber em um `tableswitch`. Antes de reescrever um dispatcher por suspeita de lentidão, confirme com `javap -c` qual instrução foi realmente gerada, e meça com JMH antes e depois da mudança — "10× mais lento" citado de memória, sem medição reproduzível, não é uma base de decisão de engenharia.

---

## 9. Anti-patterns

### 9.1 Assumir que "mesmo código Java = mesmo bytecode" entre versões

`javac` pode (e frequentemente faz) gerar bytecode diferente para o mesmo código-fonte em versões diferentes do JDK. O bytecode compilado no baseline 25 usa `invokedynamic` para concatenação de string (desde o JDK 9, JEP 280), pode usar `SwitchBootstraps` para pattern matching em `switch` (desde o JDK 21), e nada disso existe no bytecode compilado para JDK 8. Jamais assuma que bytecode compilado para uma major version antiga se comporta de forma idêntica ao recompilado no baseline atual — a forma pode mudar mesmo quando o comportamento observável em Java permanece o mesmo.

### 9.2 Instrumentação sem `COMPUTE_FRAMES`

Ferramentas que manipulam bytecode (agentes, proxies, mocks) precisam recalcular o `StackMapTable` sempre que alteram o corpo de um método. Sem isso, o resultado é um `VerifyError` que só se manifesta para certas formas de método ou certas combinações de JDK — exatamente o padrão do Caso 8.1.

```java
// Correto: pedir ao ASM para recomputar frames a partir do bytecode final
ClassWriter cw = new ClassWriter(ClassWriter.COMPUTE_FRAMES | ClassWriter.COMPUTE_MAXS);
```

### 9.3 `instanceof` em cascata em vez de pattern matching

```java
// Antes (Java 14 e anteriores): instanceof + cast redundante
if (obj instanceof String) {
    String s = (String) obj;  // um checkcast adicional, redundante com o instanceof
    return s.length();
} else if (obj instanceof Integer) { /* ... */ }

// Java 16+: pattern matching de instanceof — um único checkcast
if (obj instanceof String s) {
    return s.length();
}

// Java 21+: switch com pattern matching, exaustivo se a hierarquia for sealed
return switch (obj) {
    case String s -> s.length();
    case Integer i -> i;
    default -> -1;
};
```

### 9.4 Tratar `invokevirtual` megamórfico como um problema de "lentidão do Java"

O overhead de dispatch megamórfico é real, mas é uma consequência de **forma de código** (call site que vê muitos tipos concretos), não uma propriedade intrínseca da linguagem. A correção correta, quando o call site é identificado via profiling como quente e megamórfico, é reduzir a cardinalidade de tipos naquele ponto (ex.: especializar o caminho quente) — não assumir de antemão que despacho polimórfico deve ser evitado em geral.

### 9.5 Confiar em decompiladores para entender custo

Decompiladores (CFR, Vineflower) reconstroem uma aproximação legível do código-fonte, mas fazem escolhas de reconstrução (açúcar sintático reintroduzido, boxing escondido atrás de autoboxing aparente) que escondem exatamente os detalhes que importam para performance. Para perguntas de custo, leia o bytecode com `javap`, não a saída de um decompilador.

---

## 10. Checklist Operacional

### Antes de instrumentar bytecode com ASM/ByteBuddy

- [ ] `ClassWriter` usa `COMPUTE_FRAMES | COMPUTE_MAXS` (ASM) ou o equivalente da ferramenta
- [ ] A versão da biblioteca de instrumentação declara suporte confirmado à `major_version` do ambiente-alvo (produção pode diferir de desenvolvimento)
- [ ] Testado contra a **mesma** major version do JDK que vai rodar em produção, não apenas contra a de desenvolvimento

### Ao investigar um `VerifyError`

- [ ] Rodar `javap -v` na classe **rejeitada** (não na original, se ela foi instrumentada) e conferir se o `StackMapTable` existe e é consistente com o bytecode
- [ ] Identificar se a classe foi gerada dinamicamente (agente, proxy, lambda) e fazer o dump: `-Djdk.internal.lambda.dumpProxyClasses` ou `-Dnet.bytebuddy.dump`
- [ ] Isolar a versão exata da biblioteca de geração de bytecode em uso e conferir compatibilidade com a major version do JDK-alvo

### Ao investigar uma deoptimização

- [ ] Confirmar via `jfr print --events jdk.Deoptimization` (ou `-Xlog:deoptimization`) qual `compileId`/método está sendo deoptimizado e com qual `reason`
- [ ] Descartar a hipótese concorrente de warmup frio antes de assumir deoptimização (uptime do processo, tier de compilação no início da janela)
- [ ] Se usar `-XX:+TraceDeoptimization`, sempre acompanhado de `-XX:+UnlockDiagnosticVMOptions`

### Ao medir custo de uma instrução/abstração

- [ ] JMH, nunca `System.currentTimeMillis()`/`nanoTime()` em loop isolado
- [ ] `-prof gc` sempre que a pergunta envolver alocação, não apenas tempo
- [ ] Reportar ordem de grandeza obtida no próprio hardware — nunca copiar uma tabela de terceiros como fato
- [ ] Declarar hardware, JDK e flags usadas — custo pós-JIT depende de microarquitetura e de tier de compilação

---

## 11. Deep Dive

### 11.1 Hidden Classes (JEP 371, JDK 15) — o mecanismo real por trás de lambdas e proxies dinâmicos

Antes do JDK 15, o `LambdaMetafactory` (e vários frameworks, incluindo versões antigas de geradores de proxy) definiam classes geradas dinamicamente usando `sun.misc.Unsafe::defineAnonymousClass` — uma API interna, não especificada pela JVMS, com semântica própria de "classe anônima de VM" que nunca foi um cidadão de primeira classe do modelo de classloading padrão.

O **JEP 371** substitui esse mecanismo por uma API pública e padronizada: `java.lang.invoke.MethodHandles.Lookup::defineHiddenClass`. Desde então, **toda classe de proxy gerada pelo `LambdaMetafactory` para uma expressão lambda é uma hidden class**, não uma classe nomeada normal. As propriedades que isso implica, e que importam diretamente para quem audita bytecode gerado em runtime:

- **Não é descobrível por nome.** Uma hidden class não pode ser encontrada via `Class.forName()`, não aparece em `getClasses()`/`getDeclaredClasses()` da classe que a originou, e não é resolvível por outra classe através da constant pool por nome simples — ela só é alcançável através da referência ao próprio objeto `Class` retornado no momento da definição.
- **Nome sintético com identidade, não sequência.** O nome que aparece em stack traces e em `javap` para uma classe de proxy de lambda muda de formato: antes do JEP 371, era algo como `MyClass$$Lambda$1` (sufixo sequencial); com hidden classes, o padrão passa a incluir um sufixo hexadecimal ligado à identidade do `Class` em runtime (ex.: `MyClass$$Lambda/0x0000000800c0c440`) — o sufixo não é um índice estável entre execuções, é derivado da identidade do objeto de classe.
- **Ciclo de vida próprio.** Hidden classes podem ser marcadas, na criação, com `ClassOption.NESTMATE` (para participar do nest de acesso da classe que a criou — relevante para acessar campos `private` do enclosing sem gerar métodos-ponte sintéticos) e podem ser coletadas independentemente do seu `ClassLoader` de origem quando não fortemente referenciadas, dependendo das opções de criação — diferente do modelo clássico, em que uma classe só é elegível a descarregamento quando seu `ClassLoader` inteiro se torna inalcançável.

> **Insight:** o dump via `-Djdk.internal.lambda.dumpProxyClasses` (Seção 5.3) continua funcionando exatamente porque grava os bytes da hidden class no disco antes de ela ser definida — sem esse dump, não há outra forma simples de obter o `.class` de uma lambda para inspeção com `javap`, já que a classe não é descobrível por nome em runtime.

> **Fonte primária:** JEP 371 — <https://openjdk.org/jeps/371>.

### 11.2 `JDK-8267650` — endurecimento da validação de class file, e sua ligação com Valhalla

`[verificar: se já ativo, e em qual escopo exato, no baseline JDK 25]` O item de rastreamento `JDK-8267650` ("Better-defined JVM class file validation") documenta um esforço real, ligado ao trabalho de fundação para o Projeto Valhalla (tipos de valor), para tornar mais precisas e mais rígidas certas regras estruturais de validação do class file — indo além do que o verifier clássico de tipos checa. A motivação declarada é reduzir a ambiguidade sobre o que constitui um class file estruturalmente válido antes de a JVM precisar raciocinar sobre tipos de valor, cuja representação em memória impõe restrições adicionais sobre identidade e mutabilidade que o modelo de verificação atual não precisa considerar.

O ponto didático aqui não é memorizar o número do issue — é o hábito: sempre que uma explicação técnica menciona "o verifier ficou mais rígido entre a versão X e a versão Y" sem uma referência a um JEP, uma release note ou um issue específico, trate a afirmação como não confirmada e marque-a com `[verificar: ...]`, exatamente como esta seção faz.

### 11.3 `minor_version = 0xFFFF` — o marcador de recursos em preview

A JVMS reserva o valor `0xFFFF` para `minor_version` com um significado especial: um class file com esse `minor_version` depende de recursos **em preview** da JDK feature release indicada pelo `major_version`, e só pode ser carregado por exatamente aquela mesma feature release, com a flag `--enable-preview` habilitada também em runtime — nunca por uma release anterior, e (em geral) nunca por uma posterior sem recompilação, porque recursos em preview não têm garantia de estabilidade binária entre releases.

Isso se aplica tanto a recursos de **linguagem** em preview quanto a **APIs** marcadas como preview (anotadas internamente com `@PreviewFeature`) — é o caso de `StructuredTaskScope` (Structured Concurrency, JEP 505, ainda em preview no baseline 25, quinta rodada). Compilar código que usa `StructuredTaskScope.open()` exige `--release 25 --enable-preview` em `javac`, e o `.class` resultante carrega `minor_version = 0xFFFF` mesmo que nenhum recurso de *sintaxe* em preview tenha sido usado — a dependência de uma API em preview já é suficiente para marcar o arquivo.

```bash
# Compilar código que usa uma API/feature em preview do baseline 25
javac --release 25 --enable-preview Main.java

# Executar exige a mesma flag — sem ela, LinkageError referenciando
# a exigência de "class file has wrong version" para preview features
java --enable-preview Main
```

> **Específico de versão:** o Módulo 3.x que trata Structured Concurrency em profundidade cobre o ciclo de vida completo de uma feature em preview até sua finalização; aqui, o ponto é apenas a mecânica de marcação no class file, que é genuinamente parte do "bytecode profundo" deste módulo.

---

## 12. Exercícios

### Básico

**B1 — Leitura de bytecode**

Dado o método abaixo, escreva o bytecode esperado (instruções principais, com o número do slot local de cada operando) e explique o que cada instrução faz:

```java
public static int multiply(int a, int b) {
    return a * b;
}
```

### Intermediário

**I1 — Diagnóstico de `VerifyError`**

Um `VerifyError` ocorre em produção quando um agente Java está ativo. A mensagem menciona "Expecting a stackmap frame at branch target". Que estrutura do `.class` está incorreta? O que tipicamente causa o problema e como corrigi-lo na ferramenta de instrumentação?

**I2 — Por quê**

Por que `invokevirtual` com dispatch megamórfico (muitos tipos concretos diferentes passando pelo mesmo call site) é significativamente mais lento do que dispatch monomórfico? Descreva, em termos do mecanismo de inline caching, o que o JIT faz em cada um dos três estágios (monomorphic, bimorphic, megamorphic).

### Avançado

**A1 — O que aconteceria se**

Uma lambda captura uma variável local `final int x = 42`. O que se espera da alocação dessa lambda se o método que a cria é invocado 1 milhão de vezes? E se, em vez disso, a lambda capturasse um campo de instância (`this.x`)? Que diferença aparece no bytecode gerado em cada caso, e por que a resposta não deveria ser dada sem medir com `-prof gc`?

**A2 — Projeto de dispatcher**

Você precisa implementar um dispatcher que, dado um código de operação (`String`), executa a operação correspondente, entre 200 operações possíveis. Compare — em bytecode gerado, complexidade assintótica do despacho e manutenibilidade — as abordagens: (a) `if-else` em cascata; (b) `switch(String)`; (c) `Map<String, Runnable>`; (d) `Map<String, Integer>` seguido de `switch(int)`. Qual você escolheria, e sob qual condição a resposta mudaria?

---

<details>
<summary>Gabarito comentado</summary>

**B1:**

```
// descriptor: (II)I
// método static: sem 'this' — local 0 = a, local 1 = b
// stack=2, locals=2
0: iload_0   // carrega 'a' (slot local 0 — não há 'this' em método static)
1: iload_1   // carrega 'b' (slot local 1)
2: imul      // consome dois ints do stack, produz um int (a * b)
3: ireturn   // retorna o int do topo do stack
```

O erro mais comum ao responder esta pergunta de memória é assumir que o slot 0 é sempre o primeiro parâmetro — isso só vale para métodos `static`. Em um método de **instância**, o slot 0 é `this`, e o primeiro parâmetro começa no slot 1 (ver Seção 5.1, o callout sobre esse mesmo ponto).

**I1:** A estrutura incorreta é o `StackMapTable`. Quando uma ferramenta de instrumentação modifica o bytecode (insere instruções, cria ou reorganiza branches) sem recalcular os frames, o mapa de tipos esperado em cada ponto de branch fica desatualizado em relação ao bytecode real. O verifier moderno valida o `StackMapTable` diretamente, em vez de refazer data-flow analysis completo — e rejeita qualquer inconsistência. Correção: usar `ClassWriter.COMPUTE_FRAMES | ClassWriter.COMPUTE_MAXS` (ASM) ou o equivalente, para que os frames sejam recomputados a partir do bytecode final gerado, não herdados do bytecode original.

**I2:** Monomórfico: o call site guarda um único ponteiro de klass observado; a checagem é um único `if` previsível, e o JIT pode inlinar o método chamado diretamente, eliminando a chamada. Bimórfico: dois tipos concretos aparecem; o HotSpot expande o guard para uma checagem de duas vias, ainda potencialmente inlinável nos dois ramos, mas com um branch adicional. Megamórfico: acima de um pequeno número de tipos no mesmo call site, o cache polimórfico deixa de compensar, e a JVM volta ao **dispatch real via vtable/itable** — um lookup indexado pelo ponteiro de klass do receptor, sem inlining possível (não há um único alvo para especializar) e sem padrão de branch previsível pelo preditor de desvio da CPU. O overhead adicional é real, mas seu valor exato depende de hardware e workload — meça, não assuma um multiplicador fixo.

**A1:** Lambda capturando `final int x = 42` (uma constante de compilação): o compilador pode, em muitos casos, tratar o valor como parte do estado imutável da lambda de forma que o `LambdaMetafactory` produza uma única instância reutilizada — mas essa é uma decisão de implementação do metafactory e do escape analysis do JIT, não uma garantia da JVMS. Ao invocar 1 milhão de vezes, o resultado esperado é zero ou poucas alocações adicionais, a confirmar com `-prof gc`. Lambda capturando `this.x` (campo de instância): a lambda captura implicitamente a referência `this`, não o valor de `x` — no bytecode, aparece um `aload_0` (carregando `this`) antes do `invokedynamic`, indicando que o objeto capturado é o receptor, e cada invocação do método que cria a lambda pode gerar uma nova instância se o compilador/JIT não conseguir provar que ela não escapa. A resposta certa em qualquer um dos dois casos é "meça" — o Exercício 2 da Seção 7 existe exatamente para isso.

**A2:** (a) `if-else` cascata: O(n) para n=200, bytecode em série de `ifne`/`ifeq` + `goto`; nenhuma otimização do JIT torna isso O(1); manutenção ruim (adicionar uma operação exige editar uma cadeia longa). (b) `switch(String)`: hashing O(1) amortizado + comparação `equals()` O(k) para colisões; bytecode combina um switch sobre `hashCode()` (denso o bastante vira `tableswitch`, esparso vira `lookupswitch`) com uma cadeia de `equals()`; boa legibilidade, mas o pior caso degrada com muitas colisões de hash. (c) `Map<String, Runnable>`: O(1) amortizado via `HashMap`, com overhead de uma alocação de lambda por entrada de dispatch (pagas uma vez, na inicialização) e uma chamada `invokeinterface` por despacho; boa manutenibilidade. (d) `Map<String,Integer>` + `switch(int)`: O(1) para o lookup no mapa mais O(1) para o `tableswitch` se os códigos inteiros forem densos; melhor caminho de performance entre as quatro opções, ao custo de manter a tabela de mapeamento `String → int`. **Escolha recomendada:** (c) para a maioria dos casos, pela clareza e pela ausência de uma camada extra de mapeamento; (d) apenas se o profiling mostrar que este dispatcher específico é um hot path relevante e os 200 códigos forem estáveis o suficiente para justificar a manutenção extra — decisão condicionada a medição, não a preferência a priori.

</details>

---

## 13. Resumo Executivo

- Um `.class` é constant pool (tabela de símbolos) mais bytecode indexado por ela — nomes de classe/método/campo nunca aparecem diretamente no bytecode, o que habilita resolução preguiçosa (*lazy resolution*) de símbolos.
- `major_version = versão_do_JDK + 44`; o baseline deste curso (JDK 25) usa `major_version 69`. Um `.class` mais novo nunca roda em um JDK mais antigo — o erro é `UnsupportedClassVersionError`, com os dois números na mensagem.
- Desde o JDK 6, o verifier valida via `StackMapTable` pré-computado por `javac` (ou por qualquer gerador de bytecode) — não mais data-flow analysis completo em tempo de carregamento. Instrumentação de bytecode que não recalcula esse atributo é a causa mais comum de `VerifyError` intermitente.
- `invokedynamic` para lambdas, method references e concatenação de string existe desde o JDK 9 (JEP 280) — não é "lento por natureza"; é uma indireção resolvida uma vez e cacheada no `CallSite` a partir da primeira execução.
- Desde o JDK 15 (JEP 371), as classes de proxy geradas para lambdas são **hidden classes**, não classes nomeadas comuns — não descobríveis por nome, com ciclo de vida próprio, geradas via `MethodHandles.Lookup::defineHiddenClass` em vez do antigo `Unsafe::defineAnonymousClass`.
- Lambdas sem captura tendem a ser instância única reutilizada; lambdas que capturam variáveis locais ou `this` tendem a alocar por invocação — mas isso é comportamento de implementação, não garantia formal. Meça com `-prof gc`, nunca assuma.
- Dispatch `invokevirtual`/`invokeinterface` custa conforme o estágio de inline caching do call site (monomórfico, bimórfico, megamórfico) — o overhead megamórfico é real, mas é causado pela forma do código (muitos tipos concretos no mesmo ponto), não uma propriedade fixa da linguagem.
- Boxing, reflection e dispatch megamórfico têm custo real e mensurável, mas o multiplicador exato depende de hardware, JDK, e do quanto o JIT já aqueceu aquele call site especificamente — trate qualquer número deste ou de qualquer outro módulo como ponto de partida a confirmar no seu próprio laboratório, nunca como fato memorizável.
- `-XX:+TraceDeoptimization` exige `-XX:+UnlockDiagnosticVMOptions` — sem essa flag, a JVM recusa a linha de comando. Prefira `-Xlog:deoptimization` ou o evento JFR `jdk.Deoptimization` para diagnóstico em produção.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.2.2

Este módulo tratou o `.class` como artefato — sua estrutura binária, o que o verifier garante sobre ele, e como o bytecode que ele carrega se relaciona com dispatch, lambdas e tipos modernos da linguagem. Mas um artefato precisa de um lugar para existir em runtime: a Constant Pool, os metadados de classe (`klass` structures no HotSpot) e o próprio bytecode dos métodos residem em **Metaspace** depois que a classe é carregada; e o código de máquina que C1/C2 geram a partir desse bytecode ocupa o **Code Cache**. O **Módulo 2.2.2 — Metaspace e Code Cache: Sizing, Monitoramento e Vazamentos** trata exatamente essas duas regiões de memória fora do heap, que ficam invisíveis para o GC do heap e que, sem monitoramento próprio, causam `OutOfMemoryError: Metaspace` (tipicamente por vazamento de `ClassLoader`) e code cache cheio (o JIT para de compilar, e tudo cai de volta no interpretador — 10-50× mais lento, sem qualquer exceção visível).

### O que você aprenderá

- Como o ciclo de vida de um `ClassLoader` determina quando as classes que ele carregou — e a metadata que este módulo descreveu — podem ser descarregadas do Metaspace.
- Por que scripts compilados dinamicamente (Groovy, agentes com muitas classes geradas, e as próprias hidden classes de lambda vistas na Seção 11 deste módulo) são a causa mais comum de vazamento de Metaspace.
- Como o Code Cache é segmentado (non-method, profiled, non-profiled) desde o JDK 9, e o que acontece quando cada segmento enche.
- Como monitorar as duas regiões com `jcmd` e JFR, e como dimensioná-las com margem de segurança.

### Evolução de conhecimento

Neste módulo você aprendeu **o que é** bytecode e **como** ele é verificado e interpretado/compilado. No 2.2.2 você aprenderá **onde** esse bytecode e seus metadados vivem fisicamente na memória do processo, e por que essas regiões — normalmente invisíveis para quem só monitora o heap — são uma causa recorrente de instabilidade que nada tem a ver com o GC de heap tratado nos módulos do Pilar 3.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Java Virtual Machine Specification, SE 25 — <https://docs.oracle.com/javase/specs/jvms/se25/html/> | Especificação | Fonte primária absoluta. Capítulos 4 (Class File Format) e 6 (Instruction Set) são a base de todo este módulo. |
| JEP 371 — Hidden Classes — <https://openjdk.org/jeps/371> | JEP | Motivação e mecânica completa por trás da Seção 11.1 — leitura obrigatória para quem instrumenta ou audita bytecode gerado em runtime. |
| JEP 280 — Indify String Concatenation — <https://openjdk.org/jeps/280> | JEP | Por que concatenação de string usa `invokedynamic` desde o JDK 9 — referenciado nas Seções 4.3 e 9.1. |
| JEP 505 — Structured Concurrency (preview, JDK 25) — <https://openjdk.org/jeps/505> | JEP | Contexto para o marcador `minor_version = 0xFFFF` da Seção 11.3. |
| ASM Framework — <https://asm.ow2.io/> | Documentação | Biblioteca de referência para leitura e geração de bytecode; `Opcodes.ASM9` segue estável nas versões atuais. |
| Aleksey Shipilëv — "Java Objects Inside Out" — <https://shipilev.net/jvm/objects-inside-out/> | Post técnico | Layout de objeto e seu vínculo com as instruções de acesso a campo (`getfield`/`putfield`) discutidas na Seção 4.2. |
| Ben Evans, Martijn Verburg, Jason Clark — *The Well-Grounded Java Developer* (2nd ed., Manning 2022) | Livro | Aprofundamento sobre bytecode e classloading. `[verificar: numeração exata de capítulo]` antes de citar um número específico em material derivado. |
| `JDK-8267650` — Better-defined JVM class file validation — bug tracker do OpenJDK | Issue | Contexto da Seção 11.2. `[verificar: escopo exato ativo no baseline 25]`. |

---

## Changelog da Reescrita

Reescrita completa aplicando os achados da auditoria registrada em `reviews/2.2.1.md` (`MODO = Auditar` → `MODO = Reescrever`, `JDK_BASELINE = 25`).

| # | Mudança | Por quê | Sev. original |
|---|---|---|---|
| 1 | Rebaselinado o documento inteiro para JDK 25: `major_version` 69 acrescentado à tabela (com a fórmula `versão + 44` explicitada), JVMS referenciada como SE 25, ambiente de lab declarado como OpenJDK 25 LTS, exemplos de `javap` atualizados para `major version: 69` | O módulo estava escrito inteiramente contra JDK 21, violando a Camada 0 (`JDK_BASELINE = 25`) | 🔴 |
| 2 | Tabela de "custo relativo das instruções" (antiga Seção 5.1) reescrita com rótulo explícito "ordem de grandeza ilustrativa — não medida", disclaimer de hardware/tier, e substituição dos números de ciclos por ordem relativa qualitativa; acrescentado exercício guiado com JMH `-prof perfasm` para o leitor produzir seus próprios números | Tabela de ciclos de CPU apresentada como fato, sem hardware, fonte ou metodologia — violação direta do Protocolo de Veracidade | 🔴 |
| 3 | Comando de deoptimização corrigido para `-XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation -XX:+TraceDeoptimization`; `-XX:+PrintDeoptimizationInfo` removido (não confirmável como flag de produto válida); alternativas via `-Xlog:deoptimization` e evento JFR `jdk.Deoptimization` acrescentadas | `-XX:+TraceDeoptimization` é diagnóstica e exige `UnlockDiagnosticVMOptions`; a flag adicional provavelmente causava "Unrecognized VM option" | 🔴 |
| 4 | Os dois "casos reais" (agente quebrando em produção; switch 10× mais lento) rotulados explicitamente como "caso composto para fins didáticos, baseado em padrões recorrentes"; a alegação não verificável sobre o verifier ter ficado "mais estrito entre JDK 17 e 21 por causa de Valhalla" foi removida do caso e substituída por uma causa raiz defensável (versão de ASM sem suporte à major version-alvo); a menção a Valhalla foi realocada para o Deep Dive (Seção 11.2), qualificada com `[verificar: ...]` e citando `JDK-8267650` explicitamente | Casos narrados com detalhe específico sem citação nem rótulo, e uma afirmação técnica não verificável apresentada como fato | 🔴 |
| 5 | URL de Shipilëv corrigida para `https://shipilev.net/jvm/objects-inside-out/`; citação de "Nikita Lipsky, Serguei Katkov — JPoint" removida por não ser verificável; citação de *The Well-Grounded Java Developer* unificada (três autores, capítulo marcado `[verificar]`) | URL errada; citação de talk não confirmável (padrão da Lista de Caça ao Folclore, item 24); inconsistência interna de citação | 🔴 / 🟡 |
| 6 | Framing de `-XX:-UseSplitVerifier` corrigido: "removida no JDK 8 (JDK-8009595)", não apresentada como mudança recente em relação a JDK 21 | O suporte foi removido há mais de uma década; o texto original sugeria mudança recente | 🟡 |
| 7 | Estrutura completa migrada do template antigo de 11 seções para o template de 14 seções da Camada 6: acrescentadas as seções 10 (Checklist Operacional), 11 (Deep Dive), 13 (Resumo Executivo) e 14 (Próximo Módulo); a antiga Seção 9 (Lab) movida para antes de Casos Reais, conforme o template | Ausência de 4 das 14 seções obrigatórias, sem justificativa de N/A | 🔴 |
| 8 | Deep Dive (Seção 11) construído do zero: Hidden Classes (JEP 371, JDK 15) com mecânica completa de `defineHiddenClass`, mudança de naming de classes de proxy de lambda, `NESTMATE`; `JDK-8267650` qualificado com `[verificar]`; `minor_version = 0xFFFF` conectado ao JEP 505 (Structured Concurrency, preview no 25) | Seção inexistente no documento original | 🔴 |
| 9 | Gabarito da Questão 1 (agora B1, Seção 12) reescrito sem o rascunho errado inline: bytecode correto direto, com nota explícita sobre a diferença entre método `static` (sem `this`, slot 0 = primeiro parâmetro) e método de instância (slot 0 = `this`) | O gabarito misturava uma tentativa errada com a "correção" no mesmo bloco de código | 🔴 |
| 10 | Acrescentado bloco "Objetivos de Aprendizagem" com verbos mensuráveis, logo após o cabeçalho; pré-requisito 1.6.3 (JMH Microbenchmarks) adicionado, já que o módulo usa `@Benchmark`/`@Fork`/`-prof gc` sem declarar essa dependência antes | Ausência total de objetivos explícitos; dependência não declarada, violando a Camada 3 | 🔴 / 🟡 |
| 11 | Três checkpoints intermediários acrescentados (após a Seção 2.3, após o verifier na Seção 4.1, após a tabela de custo na Seção 6.1), cada um com pergunta e resposta em `<details>` | Toda verificação de entendimento estava concentrada no final, sem checkpoints intermediários | 🟡 |
| 12 | Exercício 2 do laboratório (Seção 7.4) reescrito com benchmark JMH completo comparando lambda capturante vs. não-capturante, com `-prof gc`, e resultado rotulado como "ordem de grandeza esperada" via callout `Medido:` | O benchmark original (Seção 5.3 antiga) não continha o par capturing/non-capturing pedido no próprio exercício, e nenhuma seção mencionava `-prof gc` | 🔴 |
| 13 | Critério de sucesso do lab sobre `sumBoxed` reformulado de "deve ser >5× mais lento" fixo para uma faixa esperada (≥5×, tipicamente 10-40×), com estimativa de alocação por `Integer` (~16 bytes, cabeçalho + campo, com nota sobre compressed oops/compact object headers) verificável via JOL | Resultado apresentado como fato fixo, não como ordem de grandeza esperada — violação da Camada 6, Seção 7 | 🟡 |
| 14 | Linha "Reflection: 10-100× mais lento" qualificada com baseline explícito (comparado a `invokevirtual` já inlinado, após warmup, após o limiar de inflação do `MethodAccessor`) | Afirmação sem qualificador — Anti-pattern 1 da Camada 10 | 🟡 |
| 15 | Callouts com emoji (📚, 🚧, 💡) substituídos pelos callouts padronizados sem prefixo de emoji da Camada 9 (`Fonte primária`, `Armadilha`, `Insight`, `Medido`, `Específico de versão`) em todo o documento | A Camada 9 exige callouts sem prefixo de emoji | 🟡 |
| 16 | Cabeçalho ganhou a linha `Baseline: OpenJDK 25 LTS...`, ausente no original | Falta o elemento presente nos módulos já migrados (1.1.1, 2.1.1) | 🟡 |
| 17 | Extensão do documento expandida substancialmente (o original tinha ~4.046 palavras) para se aproximar da mediana do curso (~9.000-12.000 palavras), com conteúdo técnico novo em todas as seções, não apenas preenchimento estrutural | Extensão muito abaixo do padrão calibrado do curso | 🔴 |

