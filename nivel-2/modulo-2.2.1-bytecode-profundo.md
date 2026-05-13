# Módulo 2.2.1 — Bytecode Profundo: Verifier, Constant Pool e JVMS

> **Pré-requisitos:** módulos 1.2.1 (Mapa da JVM), 1.2.2 (Class Loading), 1.4.1 (JIT Compilation)
> **Tempo estimado:** 5 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um time de segurança reportou que uma aplicação estava executando código que não estava nos JARs deployados. O agente APM mostrava métodos com nomes estranhos no stack trace. A causa: um agente Java estava usando manipulação de bytecode para injetar código — e a equipe não sabia como inspecionar ou auditar o bytecode gerado.

Em outro cenário: um desenvolvedor reportou que uma chamada de método idêntica ao código estava sendo deoptimizada pelo JIT repetidamente. `PrintCompilation` mostrava `uncommon_trap` com motivo `class_check`. A causa: o tipo real do objeto em runtime era uma subclasse inesperada, e o verifier havia aceitado o código (tipo compatível), mas o JIT havia especulado que o tipo era concreto — e estava errado.

Entender bytecode não é um exercício acadêmico. É necessário para:

1. **Auditar agentes e frameworks** que modificam bytecode em runtime (Spring AOP, Hibernate, ByteBuddy, ASM)
2. **Diagnosticar deoptimizações** — o JIT toma decisões baseado em informações de tipo que vêm do bytecode/verifier
3. **Entender o overhead de abstrações** — lambdas, records, sealed classes: o compilador Java as traduz em bytecode de formas não óbvias
4. **Investigar VerifyError e LinkageError** em produção — erros que ocorrem quando bytecode inválido ou incompatível é carregado

> 📚 **Fonte primária:** Java Virtual Machine Specification (JVMS), OpenJDK 21 — https://docs.oracle.com/javase/specs/jvms/se21/html/; Ben Evans, "The Well-Grounded Java Developer" (2nd ed., Manning 2022), Cap. 6-7.

---

## 2. Modelo mental

### 2.1 O pipeline de bytecode

```
Código Java
    │
    ▼ javac
Bytecode (.class)
  ├── Magic number (0xCAFEBABE)
  ├── Version (major/minor)
  ├── Constant Pool
  ├── Access flags
  ├── This class / Super class
  ├── Interfaces
  ├── Fields
  ├── Methods (cada método: bytecode + atributos)
  └── Attributes (SourceFile, LineNumberTable, etc.)
    │
    ▼ ClassLoader
Representação interna (klass* no HotSpot)
    │
    ▼ Verifier
Verificação de segurança (tipos, stack depth, etc.)
    │
    ▼ Linking (Preparation + Resolution)
Símbolos resolvidos, statics inicializados
    │
    ▼ Interpreter → C1 → C2
Execução
```

### 2.2 A Constant Pool como tabela de símbolos

A Constant Pool é a estrutura mais importante de um arquivo `.class`. Ela contém todos os valores literais, nomes de classe, nomes de métodos, descritores de tipo, e referências a campos e métodos — como strings indexadas.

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

Bytecode não contém nomes de classe diretamente — contém índices na Constant Pool. Isso permite lazy resolution: a JVM resolve as referências apenas quando o método é executado pela primeira vez.

---

## 3. Mecânica interna

### 3.1 Estrutura binária do .class

```
ClassFile {
    u4             magic;              // 0xCAFEBABE
    u2             minor_version;      // sempre 0 para versões modernas
    u2             major_version;      // 65 = Java 21, 61 = Java 17, 55 = Java 11
    u2             constant_pool_count;
    cp_info        constant_pool[constant_pool_count - 1];
    u2             access_flags;       // public, final, abstract, etc.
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

**Versões de major_version:**

| Java | Major version |
|------|--------------|
| 8    | 52           |
| 11   | 55           |
| 17   | 61           |
| 21   | 65           |

Um `.class` com major_version 65 não executa em JDK 17 (`UnsupportedClassVersionError`).

### 3.2 O Verifier: o guarda da segurança de tipos

O Verifier é executado durante o loading (após definição da classe). Ele garante que o bytecode não pode violar a segurança de tipos da JVM — mesmo que seja bytecode gerado por ferramenta ou intencionalmente malicioso.

**Verificações realizadas:**

1. **Formato:** magic number correto, versão válida, estruturas bem formadas
2. **Tipos:** cada instrução opera em tipos compatíveis (ex: `iadd` espera dois `int`s no stack)
3. **Stack:** o operand stack não fica negativo nem excede `max_stack`
4. **Branches:** saltos vão para instruções válidas, não para meio de instrução
5. **Retornos:** todos os caminhos de execução retornam um tipo compatível
6. **Inicialização:** objetos são inicializados antes de usar (exceto `this` no construtor)
7. **Protected access:** subclasses não acessam membros protected de outras classes indevidamente

**Verificação de tipo por Data Flow Analysis:**

Para cada instrução, o verifier mantém o estado do operand stack e das variáveis locais como um conjunto de tipos. Em branches, usa a união dos tipos (o tipo mais geral — superclasse comum):

```
if (condition) {
    // stack: [String]
} else {
    // stack: [Integer]
}
// stack após merge: [Object] (superclasse comum de String e Integer)
```

> 🚧 **Específico de versão:** A partir do Java 6 (major_version 50), o verifier usa `StackMapTable` — anotações geradas pelo compilador que descrevem o tipo do stack em cada ponto de branch. Antes, o verifier fazia DFA completo em runtime. O `StackMapTable` acelera a verificação. Em JDK 21, `-XX:-UseSplitVerifier` não existe mais — sempre usa StackMapTable.

### 3.3 Instruções bytecode essenciais para performance

**Instruções de load/store:**
```
iload_0   // carrega int da variável local 0 para o operand stack
aload_1   // carrega referência da variável local 1
istore_2  // remove int do stack e armazena na variável local 2
```

**Instruções de campo:**
```
getfield  #5  // acessa campo de instância (via Constant Pool)
putfield  #5  // escreve campo de instância
getstatic #6  // acessa campo estático
putstatic #6  // escreve campo estático
```

**Instruções de invocação:**
```
invokevirtual  #7   // chamada polimórfica (despacho dinâmico)
invokespecial  #8   // construtores, super, private
invokestatic   #9   // métodos estáticos
invokeinterface #10 // chamada via interface
invokedynamic  #11  // lambda, method reference, String concat (JDK 9+)
```

> 💡 **Insight:** `invokevirtual` e `invokeinterface` são os mais custosos — requerem lookup na vtable ou itable. `invokespecial` e `invokestatic` são diretos (sem despacho). O JIT pode converter `invokevirtual` em call direta quando só há um implementador (monomorphic dispatch).

**Instruções de branch:**
```
ifeq    // salta se topo do stack == 0
ifne    // salta se topo do stack != 0
if_icmpeq  // salta se dois ints são iguais
goto    // salto incondicional
tableswitch   // switch com range contíguo de valores (O(1))
lookupswitch  // switch com valores esparsos (O(log n))
```

### 3.4 Descriptors e Signatures

Cada campo e método tem um **descriptor** — uma string que codifica seu tipo:

```
I   → int
J   → long
D   → double
F   → float
Z   → boolean
B   → byte
C   → char
S   → short
[I  → int[]
[[I → int[][]
Ljava/lang/String;  → String (sempre termina com ;)

Descriptor de método: (parâmetros)retorno
(Ljava/lang/String;I)V → void método(String, int)
(II)Ljava/lang/String; → String método(int, int)
()V → void método()
```

**Signatures** (diferente de descriptors): usado para generics. Armazenadas em atributo `Signature` separado (type erasure — o descriptor usa o tipo apagado, a signature preserva os genéricos para reflection).

### 3.5 Lambdas e invokedynamic

Em Java 8+, lambdas são compiladas usando `invokedynamic`. A instrução `invokedynamic` não especifica qual classe implementará a lambda — delega ao **bootstrap method** em runtime.

```java
// Java source:
Runnable r = () -> System.out.println("hello");

// Bytecode simplificado:
invokedynamic #1, 0  // "run":()Ljava/lang/Runnable;
// #1 aponta para: BootstrapMethods com LambdaMetafactory.metafactory
```

O `LambdaMetafactory.metafactory` gera uma classe em runtime (ou usa um handle de método direto) que implementa a interface funcional. A geração ocorre apenas na primeira invocação — subsequentes são rápidas.

> 💡 **Insight:** Lambdas sem captura de variáveis são "singleton" — a JVM cria uma única instância e reutiliza. Lambdas que capturam variáveis locais criam uma nova instância por invocação. Isso tem impacto em alocação.

```java
int x = 42;
// Captura: nova instância a cada chamada deste método
Supplier<Integer> capturing = () -> x;

// Sem captura: instância única (constante de classe)
Supplier<Integer> nonCapturing = () -> 42;
```

### 3.6 Records, sealed classes e pattern matching no bytecode

**Records (JDK 16+):**

```java
record Point(int x, int y) {}
```

Compila para classe final com:
- Campos privados `x` e `y` (acessores gerados)
- Construtor canônico
- `equals()`, `hashCode()`, `toString()` gerados
- Atributo `Record` no `.class` (lista dos componentes)

**Sealed classes (JDK 17+):**

```java
sealed interface Shape permits Circle, Rectangle {}
```

No bytecode: atributo `PermittedSubclasses` na interface. O verifier usa isso para garantir que nenhuma subclasse não-listada pode estender a interface.

---

## 4. Como observar (instrumentação)

### 4.1 javap: desassemblador de bytecode

```bash
# Compilar
javac -g MyClass.java

# Desassemblar (básico)
javap MyClass

# Desassemblar com bytecode completo
javap -c MyClass

# Desassemblar com constant pool e detalhe completo
javap -verbose MyClass

# Desassemblar classe dentro de JAR
javap -c -classpath myapp.jar com.example.MyClass
```

**Exemplo de output `javap -c -verbose`:**

```
Classfile /path/MyClass.class
  Last modified ...; size 487 bytes
  SHA-256 checksum ...
  Compiled from "MyClass.java"
public class MyClass
  minor version: 0
  major version: 65        ← Java 21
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
    stack=2, locals=3, args_size=3   ← max_stack, max_locals
    0: iload_1     ← carrega parâmetro 1 (int a)
    1: iload_2     ← carrega parâmetro 2 (int b)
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

### 4.2 Bibliotecas de manipulação e análise

**ASM (baixo nível, máxima performance):**
```java
// Leitura de bytecode com ASM
ClassReader cr = new ClassReader("com.example.MyClass");
ClassWriter cw = new ClassWriter(ClassWriter.COMPUTE_FRAMES);
ClassVisitor cv = new ClassVisitor(Opcodes.ASM9, cw) {
    @Override
    public MethodVisitor visitMethod(int access, String name,
                                     String descriptor, ...) {
        System.out.println("Método: " + name + descriptor);
        return super.visitMethod(access, name, descriptor, ...);
    }
};
cr.accept(cv, ClassReader.EXPAND_FRAMES);
```

**ByteBuddy (alto nível, mais legível):**
```java
// Interceptar método com ByteBuddy (como frameworks usam)
new ByteBuddy()
    .subclass(MyService.class)
    .method(ElementMatchers.named("process"))
    .intercept(MethodDelegation.to(MyInterceptor.class))
    .make()
    .load(MyService.class.getClassLoader())
    .getLoaded();
```

**Fernflower / CFR (decompiladores):**
```bash
# IntelliJ IDEA bundeia Fernflower
# CFR: decompila bytecode de volta para Java legível
java -jar cfr.jar MyClass.class
```

### 4.3 Verificando o bytecode gerado em runtime por agentes

```bash
# Dump de classes geradas dinamicamente (lambdas, proxies, agentes)
java -Djdk.internal.lambda.dumpProxyClasses=/tmp/lambdas \
     MyApplication

# Para classes geradas por CGLIB/ByteBuddy:
java -Dnet.bytebuddy.dump=/tmp/bytebuddy \
     MyApplication

# Inspecionar as classes dumped:
javap -c /tmp/lambdas/MyClass$$Lambda$1.class
```

---

## 5. Como medir corretamente

### 5.1 Impacto de performance das diferentes instruções

O custo relativo das instruções em HotSpot (após JIT):

| Instrução | Custo relativo | Nota |
|-----------|---------------|------|
| `iload/istore` | 0 (eliminado) | JIT usa registradores |
| `iadd/imul` | 1 ciclo | Instrução de CPU direta |
| `getfield/putfield` | 3-5 ciclos | Desreferência de memória |
| `invokestatic` | 5-10 ciclos | Direct call (após JIT) |
| `invokevirtual` (monomorphic) | 5-10 ciclos | JIT converte para direct |
| `invokevirtual` (bimorphic) | ~15 ciclos | JIT usa inline cache |
| `invokevirtual` (megamorphic) | 50-100+ ciclos | vtable dispatch real |
| `invokeinterface` | Similar a virtual | Itable em vez de vtable |
| `checkcast` | 5-20 ciclos | Pode eliminar se trivial |
| `instanceof` | 5-20 ciclos | Similar a checkcast |
| `new` (fast path) | 10-15 ciclos | Bump pointer em TLAB |
| `new` (slow path) | Centenas | Slow allocation path |

### 5.2 Inspecionando o bytecode para identificar ineficiências

```bash
# Exemplo: identificar boxing desnecessário
# O compilador gera invokestatic Integer.valueOf() para autoboxing
javap -c MyClass | grep "Integer.valueOf"

# Exemplo: identificar alocações de String em hot path
javap -c MyClass | grep -A2 "StringBuilder"

# Exemplo: verificar se switch usa tableswitch (O(1)) ou lookupswitch (O(log n))
javap -c MyClass | grep -E "tableswitch|lookupswitch"
```

### 5.3 JMH para medir custo de abstrações a nível de bytecode

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(2)
@State(Scope.Thread)
public class BytecodeCostBenchmark {
    
    int a = 42, b = 7;
    Integer boxedA = 42;
    
    @Benchmark
    public int primitiveAdd() {
        return a + b;   // iadd
    }
    
    @Benchmark
    public int boxedAdd() {
        return boxedA + b;  // Integer.intValue() + iadd — boxing overhead
    }
    
    interface Op { int apply(int x, int y); }
    static class AddOp implements Op {
        public int apply(int x, int y) { return x + y; }
    }
    Op op = new AddOp();
    
    @Benchmark
    public int virtualDispatch() {
        return op.apply(a, b);  // invokevirtual (monomorphic → JIT inline)
    }
    
    @Benchmark
    public int lambdaDispatch() {
        Op lambda = (x, y) -> x + y;  // invokedynamic + invokevirtual
        return lambda.apply(a, b);
    }
}
```

---

## 6. Tuning & decisões

### 6.1 Entendendo deoptimizações causadas por tipos

O JIT compila baseado em tipo observado em runtime. Se o tipo muda (nova subclasse carregada), deoptimiza:

```java
// JIT compila assumindo que list é sempre ArrayList
// Se um LinkedList for passado depois, deoptimiza
void process(List<String> list) {
    list.get(0);  // invokevirtual — JIT especula monomorphic
}
```

```bash
# Observar deoptimizações por class_check
java -XX:+PrintCompilation -XX:+TraceDeoptimization \
  -XX:+PrintDeoptimizationInfo MyApp 2>&1 | grep "class_check"
```

Para evitar: use tipos mais específicos no código crítico, ou marque classes como `final` quando possível — o JIT pode inline sem guardar verificação de tipo.

### 6.2 Escolha entre abstrações com implicações em bytecode

| Abstração | Bytecode gerado | Performance | Quando usar |
|-----------|----------------|-------------|-------------|
| Método direto | `invokevirtual`/static | Máxima (após JIT inline) | Sempre que possível |
| Interface | `invokeinterface` | Boa se monomorphic | APIs polimórficas |
| Lambda sem captura | `invokedynamic` singleton | Equivalente a método | Callbacks simples |
| Lambda com captura | `invokedynamic` + alocação | Overhead de alocação | Evitar em hot paths |
| Reflection | `Method.invoke()` | 10-100× mais lento | Nunca em hot path |
| MethodHandle | `invokeExact` | Próximo de direto | Alternativa à reflection |

### 6.3 `MethodHandle` vs Reflection

```java
// Reflection (lento em hot path):
Method m = MyClass.class.getDeclaredMethod("process", int.class);
m.invoke(obj, 42);  // overhead de boxing + segurança a cada chamada

// MethodHandle (rápido após JIT):
MethodHandle mh = MethodHandles.lookup()
    .findVirtual(MyClass.class, "process",
                 MethodType.methodType(void.class, int.class));
mh.invokeExact(obj, 42);  // JIT pode inline como chamada direta

// VarHandle (JDK 9+) para acesso a campos:
VarHandle vh = MethodHandles.lookup()
    .findVarHandle(MyClass.class, "value", int.class);
int val = (int) vh.getVolatile(obj);  // equivalente a volatile read
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Confiar que "mesmo código Java = mesmo bytecode"

O compilador `javac` pode gerar bytecode diferente para o mesmo código fonte em versões diferentes. O bytecode de Java 21 usa `invokedynamic` para string concatenation (JDK 9+), pattern matching para switch, e records — nada disso existe no bytecode de Java 8.

Jamais assumir que bytecode compilado em Java 8 terá o mesmo comportamento que compilado em Java 21.

### 7.2 Instrumentação com ASM gerando StackMapTable inválida

Ferramentas que manipulam bytecode (agentes Java, transformadores) precisam recalcular o `StackMapTable` após modificar o bytecode. ASM tem `ClassWriter.COMPUTE_FRAMES` para isso.

Agentes que modificam bytecode sem recalcular o `StackMapTable` causam `VerifyError` em runtime — às vezes somente para certas combinações de JDK.

```java
// CORRETO: pedir ao ASM para recomputar frames
ClassWriter cw = new ClassWriter(ClassWriter.COMPUTE_FRAMES | ClassWriter.COMPUTE_MAXS);
```

### 7.3 `instanceof` em cascata vs pattern matching

```java
// Antes (Java 14-): instanceof + cast + código
if (obj instanceof String) {
    String s = (String) obj;  // dois checkcast no bytecode
    return s.length();
} else if (obj instanceof Integer) { ... }

// Depois (Java 16+): pattern matching — um único checkcast
if (obj instanceof String s) {
    return s.length();  // sem cast adicional
}

// Melhor ainda (Java 21): switch com pattern matching
return switch (obj) {
    case String s -> s.length();
    case Integer i -> i;
    default -> -1;
};
// JIT pode usar tableswitch implícito baseado em tipo
```

---

## 8. Casos reais / war stories

### 8.1 O agente que quebrava só em produção

Um agente Java de monitoramento funcionava perfeitamente em desenvolvimento (JDK 17) mas causava `VerifyError` em produção (JDK 21). O agente usava ASM para adicionar timers aos métodos, mas não usava `COMPUTE_FRAMES`.

No JDK 17, o verifier era mais permissivo com `StackMapTable` incompletas. No JDK 21, o verifier tornou-se mais estrito após mudanças para suportar Project Valhalla (value types). O bytecode tecnicamente inválido que passava antes agora falhou.

Solução: atualizar ASM para versão com suporte a Java 21 + adicionar `COMPUTE_FRAMES`. O agente passou a funcionar corretamente em ambas as versões.

### 8.2 O switch que era 10× mais lento

Um desenvolvedor tinha um switch com 100 cases usando `String`. O código era lento. Análise do bytecode revelou `lookupswitch` em vez de `tableswitch`.

O problema: `tableswitch` requer valores inteiros contíguos. Para `String`, o compilador gera: primeiro um switch no `hashCode()` (que pode ser `tableswitch` se os hashes forem contíguos), depois uma comparação com `equals()`. Com 100 Strings com hashes esparsos, foi gerado `lookupswitch` → O(log 100) em vez de O(1).

Solução: para cases críticos de performance com String, considerar um `Map<String, Integer>` de código e um `switch(int)` — garante `tableswitch` com O(1).

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Analisar o bytecode de código Java real, identificar ineficiências, e medir o impacto com JMH.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Ferramentas: javap (incluso no JDK), JMH 1.37
Tempo esperado: 90 minutos
```

### 9.3 Exercícios de análise

**Exercício 1: Comparar boxing vs primitivo**
```java
// Compile e desassemble:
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
1. Onde `Integer.valueOf()` e `Integer.intValue()` aparecem no bytecode de `sumBoxed`
2. Quantas operações a mais o método boxed executa vs o primitivo

**Exercício 2: Lambda com e sem captura**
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
1. Compare o bytecode de `noCapture` vs `withCapture`
2. Use `-Djdk.internal.lambda.dumpProxyClasses=/tmp/lambda` para inspecionar a classe gerada
3. Meça com JMH a diferença de alocação entre os dois

**Exercício 3: switch tableswitch vs lookupswitch**
```java
public class SwitchTest {
    // Gera tableswitch (contíguo)
    public static String dayName(int day) {
        return switch (day) {
            case 1 -> "Segunda"; case 2 -> "Terça"; case 3 -> "Quarta";
            case 4 -> "Quinta"; case 5 -> "Sexta"; case 6 -> "Sábado";
            case 7 -> "Domingo"; default -> "Inválido";
        };
    }
    
    // Gera lookupswitch (esparso)
    public static String statusName(int code) {
        return switch (code) {
            case 200 -> "OK"; case 404 -> "Not Found";
            case 500 -> "Error"; case 301 -> "Redirect";
            default -> "Unknown";
        };
    }
}
```
Confirme no bytecode qual instrução é usada em cada método.

### 9.4 Critérios de sucesso

1. Identificar corretamente as instruções de boxing em `sumBoxed`
2. Confirmar que `noCapture` usa `getstatic` para obter o singleton lambda, enquanto `withCapture` usa `invokedynamic` com nova alocação
3. Confirmar `tableswitch` em `dayName` e `lookupswitch` em `statusName`
4. Medir com JMH: `sumBoxed` deve ser >5× mais lento que `sumPrimitive` para arrays de 1.000 elementos

---

## 10. Leitura adicional canônica

1. **Java Virtual Machine Specification, Java SE 21 — Oracle**
   - https://docs.oracle.com/javase/specs/jvms/se21/html/ — A especificação definitiva. Capítulos 4 (Class file format) e 6 (Instruction set) são os mais relevantes.

2. **Ben Evans, Martijn Verburg — "The Well-Grounded Java Developer" (2nd ed., Manning 2022)**
   - Capítulos 5-7 cobrem bytecode e performance de JVM com profundidade prática.

3. **Nikita Lipsky, Serguei Katkov — "Java Bytecode Fundamentals" (JPoint Conference)**
   - Apresentação excelente com exemplos de bytecode de features modernas do Java.

4. **ASM Framework — https://asm.ow2.io/**
   - Documentação e guia do usuário do ASM. Melhor biblioteca para análise e geração de bytecode.

5. **Aleksey Shipilëv — "Java Objects Inside Out" (blog.shipilev.net)**
   - Como objetos Java são representados na memória, com relação ao bytecode de acesso a campos.

6. **JEP 280: Indify String Concatenation**
   - https://openjdk.org/jeps/280 — Explica por que string concatenation usa `invokedynamic` desde Java 9.

---

## 11. Auto-avaliação

**Questão 1 — Leitura de bytecode:**
Dado o método abaixo, escreva o bytecode esperado (instruções principais) e explique o que cada instrução faz:
```java
public static int multiply(int a, int b) {
    return a * b;
}
```

**Questão 2 — Diagnóstico:**
Um `VerifyError` ocorre em produção quando um agente Java está ativo. O erro menciona "Expecting a stackmap frame at branch target". Que estrutura do `.class` está incorreta? O que causou o problema e como corrigi-lo?

**Questão 3 — Por que:**
Por que `invokevirtual` com dispatch megamorphic (muitos tipos diferentes passados para o mesmo método) é significativamente mais lento do que monomorphic? Descreva o que o JIT faz em cada caso.

**Questão 4 — O que aconteceria se:**
Uma lambda captura uma variável local `final int x = 42`. O que acontece com a alocação dessa lambda se o método que a cria é chamado 1 milhão de vezes? E se a variável fosse um campo de instância (`this.x`) em vez de local? Que diferença há no bytecode gerado?

**Questão 5 — Projeto:**
Você precisa implementar um dispatcher que, dado um código de operação (String), executa a operação correspondente — há 200 operações possíveis. Compare (em termos de bytecode gerado, complexidade assintótica do dispatch, e manutenibilidade) as seguintes abordagens: (a) `if-else` em cascata, (b) `switch` com String, (c) `Map<String, Runnable>`, (d) `Map<String, Integer>` + `switch(int)`. Qual você escolheria e por quê?

<details>
<summary>Gabarito comentado</summary>

**Q1:**
```
// descriptor: (II)I
// stack=2, locals=3
0: iload_1   // carrega parâmetro 'a' (variável local 1; local 0 é 'this' implícito em static → na verdade local 0 e 1)
// Correção: método static não tem 'this', então:
// local 0 = a, local 1 = b
0: iload_0   // carrega 'a'
1: iload_1   // carrega 'b'
2: imul      // multiplica (consome 2 ints, produz 1 int)
3: ireturn   // retorna o int do topo do stack
```

**Q2:**
A estrutura incorreta é o `StackMapTable`. Quando o agente modifica o bytecode (adiciona instruções, cria branches), o mapa de tipos para cada ponto de branch fica desatualizado. O verifier moderno (JDK 6+) valida o `StackMapTable` em vez de fazer DFA completo. Correção: usar `ClassWriter.COMPUTE_FRAMES | ClassWriter.COMPUTE_MAXS` no ASM, que recalcula o `StackMapTable` automaticamente após as modificações.

**Q3:**
Monomorphic: o JIT observa que `invokevirtual` sempre recebe o mesmo tipo concreto. Inline o método chamado diretamente — zero overhead de dispatch após compilação. Bimorphic: dois tipos, JIT gera `if (type == A) callA() else callB()` — pequeno overhead. Megamorphic: muitos tipos, JIT desiste de inline e usa a vtable real — lookup de ponteiro de função a cada chamada, não inlineável, sem benefício de branch prediction. O overhead pode ser 5-20× maior que monomorphic.

**Q4:**
Lambda capturando `final int x = 42` (constante de compilação): o compilador pode resolver `x` como constante e gerar uma lambda que não captura nada — singleton. 1 milhão de chamadas → 0 alocações adicionais. Lambda capturando `this.x` (campo de instância): captura `this` implicitamente, não o valor de `x`. A lambda armazena uma referência a `this` — cada invocação do método enclosing pode criar uma nova instância (se o compilador não otimizar). No bytecode: `aload_0` (carrega `this`) antes do `invokedynamic`, indicando captura.

**Q5:**
(a) `if-else` cascata: O(n) para n=200. Bytecode: série de `ifne/ifeq + goto`. Nenhum JIT pode tornar isso O(1). Manutenção ruim. (b) `switch(String)`: O(1) para hash lookup, O(k) para comparação de strings com mesmo hash. Bytecode usa `hashCode()` + `lookupswitch` + `equals()`. Bom, mas não perfeito para strings com colisões de hash. (c) `Map<String, Runnable>`: O(1) amortizado com HashMap. Overhead de boxing (String já é objeto) + alocação de lambda por entrada. Boa manutenção. Overhead de invokeinterface para Runnable.run(). (d) `Map<String, Integer>` + `switch(int)`: O(1) para HashMap + O(1) para `tableswitch` se códigos forem contíguos. Melhor performance, mas requer mapear strings → inteiros. **Escolha recomendada:** (c) para clareza e manutenção na maioria dos casos; (d) se o hot path for crítico e os códigos forem estáveis.

</details>
