# Módulo 2.4.2 — Deoptimização: Uncommon Traps, Triggers e Impacto em Produção

> **Pré-requisitos:** módulos 2.4.1 (PrintCompilation), 1.4.2 (Inlining e Escape Analysis)
> **Tempo estimado:** 5 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um serviço de processamento de pedidos tinha latência de p99 estável em 45ms por semanas. Após um deploy de uma nova versão de uma biblioteca de terceiros, o p99 saltou para 850ms intermitentemente. CPU aumentou 30%.

Não havia mudança no código de negócio. Não havia mudança de configuração. A biblioteca nova não aparecia em nenhum hot path.

O diagnóstico com `-Xlog:jit+deoptimization=info` revelou:

```
[jit+deopt] Deoptimization: reason=class_check action=reinterpret
  method=com.myapp.OrderProcessor::processItem
  pc=0x7f8a12345678
[jit+deopt] Deoptimization: reason=class_check action=reinterpret
  method=com.myapp.OrderProcessor::processItem
  ...
```

A nova versão da biblioteca introduzia uma subclasse de `PaymentGateway` — uma interface que era passada para `processItem`. O JIT havia compilado `processItem` assumindo que `PaymentGateway` tinha apenas uma implementação concreta (monomorphic). Com a nova subclasse, o JIT detectou que a suposição era falsa e deoptimizou o método.

O problema: a deoptimização acontecia milhares de vezes por segundo. Cada deoptimização revertia o método ao interpretador até uma recompilação, e o ciclo se repetia. A nova classe nunca era usada em runtime — apenas a sua presença (como subclasse carregada) invalidava a suposição do JIT.

> 📚 **Fonte primária:** Aleksey Shipilëv — "JVM Anatomy Quark #15: Just-In-Time Deoptimization" (2018, shipilev.net); OpenJDK source `hotspot/src/share/vm/runtime/deoptimization.cpp`.

---

## 2. Modelo mental

### 2.1 O ciclo de otimização especulativa

O JIT faz otimizações **especulativas** — assume que certas condições vão continuar sendo verdadeiras, compila código otimizado para esse caso, e coloca armadilhas (traps) para detectar quando a suposição falha:

```
JIT compila método M com suposição S:
  → Código rápido (assume S é verdade)
  → Código de trap (detecta quando S é falso)
         │
         ▼
Execução normal: S é verdade → trap nunca dispara → performance máxima
         │
         ▼ (S torna-se falsa em algum momento)
Trap dispara (uncommon trap):
  → Deoptimização: volta ao interpretador
  → Coleta novo perfil de tipos/condições
  → Recompila com nova suposição (ou sem a suposição)
  → Ciclo continua
```

### 2.2 Por que isso é correto mas potencialmente custoso

A deoptimização é um mecanismo de correção seguro — nunca produz resultado errado. O custo é:
1. **Uma deoptimização:** ~microsegundos (descarta código compilado, reconstrói estado no interpretador)
2. **Deoptimizações repetidas:** se a condição continua mudando, o método fica preso em um ciclo de compilação → deoptimização → recompilação

Em casos patológicos, um método pode nunca atingir o estado "stable" de compilação C2 completo.

---

## 3. Mecânica interna

### 3.1 Tipos de deoptimização e seus triggers

O JVM Specification define vários motivos de deoptimização ("reasons"):

| Reason | Trigger | Frequência típica |
|--------|---------|------------------|
| `class_check` | Tipo real != tipo especulado pelo JIT | Alta se novo tipo carregado |
| `null_check` | Campo/variável era null (JIT assumiu não-null) | Rara em código bem tipado |
| `range_check` | Acesso fora dos limites de array | Rara com bounds eliminados |
| `div0_check` | Divisão por zero | Muito rara |
| `age_limit` | Objeto mais velho que esperado | Rara |
| `speculate_class_check` | Tipo especulado a partir de perfil | Média |
| `unstable_if` | Branch tomado de forma diferente do perfil | Média em código com if |
| `intrinsic` | Método intrínseco não pode ser aplicado | Rara |
| `not_compiled_exception_handler` | Exception em código não compilado | Depende de exceptions |
| `unhandled` | Caso não mapeado | Rara |
| `constraint` | Restrição violada | Rara |

**Actions** (o que acontece após a deoptimização):

| Action | Significado |
|--------|-------------|
| `reinterpret` | Volta ao interpretador, pode ser recompilado |
| `make_not_entrant` | Invalidar versão atual, recompilar imediatamente |
| `make_not_compilable` | Marcar método como não-compilável (last resort) |

### 3.2 O processo de deoptimização passo a passo

```
1. Thread está executando código C2 compilado de método M
2. Trap code detecta que suposição S é falsa
3. JVM captura o estado atual:
   a. Program counter (PC) atual
   b. Todos os registradores
   c. Stack locals (desmapeando registradores → variáveis locais Java)
4. JVM reconstrói o frame interpretado equivalente
   (isso é complexo: o C2 pode ter eliminado variáveis via scalar replacement,
    ou ter unrolled loops — o processo de reconstrução é chamado "deopt reconstruction")
5. Thread continua no interpretador a partir do ponto de deoptimização
6. JIT agenda recompilação de M com novo perfil
7. Quando recompilação completa, próximas invocações de M usam novo código
```

> ⚠️ **Armadilha:** O "deopt reconstruction" pode ser custoso para métodos com muito estado (muitas variáveis locais, loops unrolled). Em casos extremos, a deoptimização em si pode levar dezenas de milliseconds.

### 3.3 Uncommon Traps vs Deoptimização Contínua

**Uncommon trap** (normal, esperado):
- Ocorre raramente (< 1% das invocações)
- O JIT compila uma versão sem a trap (ou com a outra branch)
- Sistema converge para estado estável

**Deoptimização contínua** (problemática):
- O trigger ocorre frequentemente (> 0.1% das invocações)
- O JIT fica em loop: compila → deoptimiza → recompila
- O método nunca atinge nível 4 estável
- Performance degrada

### 3.4 Class loading e deoptimização

A causa mais comum de deoptimização inesperada é o carregamento de novas classes:

```
JIT compila processItem assumindo que List tem apenas ArrayList como implementação:
  → invokevirtual list.get() → inline direto de ArrayList.get()

Nova classe CustomList implements List é carregada:
  → JIT invalida suposição monomorphic
  → Todos os métodos que chamam list.get() especulativamente são deoptimizados
  → JIT recompila com bimorphic dispatch (ArrayList + CustomList)
  → Se mais implementações aparecerem → megamorphic (sem inline)
```

Isso explica o caso da introdução: a nova biblioteca adicionou uma subclasse → JIT deoptimizou todos os métodos que especulavam sobre o tipo base.

---

## 4. Como observar (instrumentação)

### 4.1 JDK 21: log de deoptimizações

```bash
# Método 1: -Xlog (recomendado JDK 21)
java -Xlog:jit+deoptimization=info:file=deopt.log \
  -jar app.jar

# Output:
# [jit+deoptimization] Deoptimization: reason=class_check action=reinterpret
#   method=com.myapp.Service::process, pc=0x7f1234abcdef
#   vframeArray: 1 thread(s) deoptimized

# Mais detalhes:
java -Xlog:jit+deoptimization=debug:file=deopt.log \
  -jar app.jar
```

```bash
# Método 2: JFR (menor overhead em produção)
jcmd <pid> JFR.start duration=60s filename=deopt.jfr settings=profile

# No JMC: aba "JVM Internals" → "Compilations" → "Deoptimizations"
# Eventos: jdk.Deoptimization (JDK 17+)
```

```bash
# Método 3: PrintCompilation (mostra "made not entrant")
java -XX:+PrintCompilation ... 2>&1 | grep "not entrant\|uncommon"
```

### 4.2 Contando deoptimizações por método

```bash
# Contar deoptimizações por motivo no log:
sort -k3 deopt.log | uniq -c | sort -rn | head -20

# Com JFR:
```

```java
// Análise de deoptimizações via JFR API
try (RecordingFile rf = new RecordingFile(Path.of("deopt.jfr"))) {
    Map<String, Map<String, Long>> deoptByMethodAndReason = new HashMap<>();
    
    rf.readAllEvents().stream()
        .filter(e -> e.getEventType().getName().equals("jdk.Deoptimization"))
        .forEach(e -> {
            String method = e.getString("topFrame.method.type.name") + "::"
                          + e.getString("topFrame.method.name");
            String reason = e.getString("reason");
            deoptByMethodAndReason
                .computeIfAbsent(method, k -> new HashMap<>())
                .merge(reason, 1L, Long::sum);
        });
    
    deoptByMethodAndReason.entrySet().stream()
        .sorted((a, b) -> Long.compare(
            b.getValue().values().stream().mapToLong(Long::longValue).sum(),
            a.getValue().values().stream().mapToLong(Long::longValue).sum()))
        .limit(10)
        .forEach(e -> {
            System.out.println(e.getKey());
            e.getValue().forEach((r, c) -> System.out.printf("  %s: %d%n", r, c));
        });
}
```

### 4.3 TraceDeoptimization para debug profundo

```bash
# Muito verboso — apenas para debug pontual
java -XX:+TraceDeoptimization \
     -XX:+UnlockDiagnosticVMOptions \
  -jar app.jar 2>&1 | grep -A 10 "Deoptimizing"

# Output mostra: método, PC, razão, frame reconstruído
```

---

## 5. Como medir corretamente

### 5.1 Correlacionando deoptimizações com latência

```python
# Correlacionar timestamp de deoptimizações com spikes de latência
import re
from datetime import datetime

def parse_deopt_log(deopt_log_path, request_log_path):
    """
    Identifica se spikes de latência coincidem com deoptimizações.
    """
    # Parsear deoptimizações
    deopt_times = []
    with open(deopt_log_path) as f:
        for line in f:
            m = re.search(r'\[(\d+\.\d+)s\].*Deoptimization', line)
            if m:
                deopt_times.append(float(m.group(1)))
    
    # Parsear latências
    high_latency_times = []
    with open(request_log_path) as f:
        for line in f:
            m = re.search(r'ts=(\d+\.\d+).*latency=(\d+)', line)
            if m:
                ts, lat = float(m.group(1)), int(m.group(2))
                if lat > 500:  # > 500ms é spike
                    high_latency_times.append(ts)
    
    # Verificar correlação: spike ocorreu em 2s após deoptimização?
    correlated = 0
    for spike_ts in high_latency_times:
        for deopt_ts in deopt_times:
            if abs(spike_ts - deopt_ts) < 2.0:  # janela de 2 segundos
                correlated += 1
                break
    
    print(f"Spikes de latência: {len(high_latency_times)}")
    print(f"Deoptimizações: {len(deopt_times)}")
    print(f"Correlacionados (±2s): {correlated} ({correlated/len(high_latency_times)*100:.1f}%)")
```

### 5.2 Identificando deoptimização estável vs instável

**Estável (normal):**
```
# 3 deoptimizações no log, depois nenhuma (sistema estabilizou)
jdk.Deoptimization @ 12.3s  class_check  Service::process
jdk.Deoptimization @ 12.3s  class_check  Service::processItem
jdk.Deoptimization @ 12.4s  class_check  Service::validate
# ... silêncio por horas
```

**Instável (problema):**
```
# Deoptimizações repetidas do mesmo método
jdk.Deoptimization @ 10.0s  class_check  Service::process
jdk.Deoptimization @ 10.1s  class_check  Service::process
jdk.Deoptimization @ 10.2s  class_check  Service::process
jdk.Deoptimization @ 10.3s  class_check  Service::process
# ... continua indefinidamente
```

---

## 6. Tuning & decisões

### 6.1 Prevenindo deoptimizações por class_check

**Estratégia 1: Usar tipos `final`**

```java
// ANTES: polimórfico, sujeito a deoptimização
interface Processor { Result process(Request req); }

class DefaultProcessor implements Processor {
    public Result process(Request req) { ... }
}

// DEPOIS: final, JIT pode compilar sem especulação
final class DefaultProcessor implements Processor {
    public Result process(Request req) { ... }
}
```

**Estratégia 2: Aceitar que o sistema vai deoptimizar uma vez**

Para carregamento de novas classes que ocorre apenas no startup/deploy, a deoptimização inicial é aceitável. O JIT recompila e o sistema estabiliza.

**Estratégia 3: Warmup abrangente**

```java
// Se a deoptimização ocorre porque um tipo aparece pela primeira vez
// em produção, garantir que o warmup exercite todos os tipos esperados:

void warmup() {
    // Exercitar todos os implementadores conhecidos de Processor:
    process(new DefaultProcessor());    // carrega tipo, JIT aprende
    process(new CachedProcessor());     // carrega tipo, JIT recompila  
    process(new FallbackProcessor());   // carrega tipo, JIT recompila
    // Após warmup: sistema estabilizado com bimorphic ou megamorphic dispatch
}
```

### 6.2 Deoptimização por `unstable_if`

Ocorre quando o JIT compila um branch assumindo que uma condição é sempre verdadeira (ou falsa), e depois ela muda:

```java
// JIT vê que isFeatureEnabled() sempre retorna false durante warmup
// Compila eliminando o branch "if (isFeatureEnabled())"
// Quando o feature é habilitado em runtime: deoptimização

// SOLUÇÃO: separar o check de configuração do hot path
// Em vez de verificar dentro do método hot, verificar no nível acima
// e despachar para implementações diferentes:

if (featureEnabled) {
    processWithFeature(data);   // método diferente — JIT compila separadamente
} else {
    processDefault(data);       // método diferente — JIT compila separadamente
}
```

### 6.3 Configurando limiares de recompilação

```bash
# Após quantas deoptimizações o método é marcado como "não compilável":
# Default: método é tentado N vezes antes de ser abandonado para compilação

# Para ver método "made not compilable":
java -XX:+PrintCompilation ... 2>&1 | grep "not compilable"

# Para controlar: (raramente necessário)
java -XX:PerMethodRecompilationCutoff=400   # default: 400 recompilações max por método
java -XX:PerBytecodeRecompilationCutoff=200 # default: 200 recompilações por instrução
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Feature flags que mudam em runtime

```java
// ANTI-PADRÃO: feature flag consultada dentro de método hot
// O JIT pode especular que o valor é sempre false/true
// Quando a flag muda: deoptimização de todos os callers

public boolean isEnabled(String featureName) {
    return featureStore.get(featureName);  // acesso ao store sempre
}

// Se o JIT inlinear isEnabled() e especular sobre o resultado,
// uma mudança na flag provoca deoptimização

// MELHOR: cache local com TTL + separação de implementação por flag
```

### 7.2 Monitoramento que carrega novos tipos

```java
// Um agente de monitoramento que usa reflection para inspecionar objetos
// pode carregar tipos que o JIT não esperava:

// Agent code:
field.get(obj);  // acessa campo via reflection
// → pode forçar carregamento de tipo do campo
// → deoptimiza todos os métodos que especulam sobre aquele tipo

// Especialmente problemático com agentes APM que instrumentam em runtime
```

### 7.3 Strings e `intern()` causando deoptimização

```java
// String.intern() acessa o String Pool — uma estrutura global
// Em casos raros, pode interagir com suposições do JIT sobre
// comparações de strings (equals vs ==)

// Não usar intern() como otimização — é uma fonte de bugs sutis
// e pode interferir com otimizações do JIT
```

---

## 8. Casos reais / war stories

### 8.1 O hotfix que quebrou o JIT

Um time aplicou um hotfix em produção via `HotSwap` (JDWP class redefinition). O hotfix corrigia um bug em `OrderProcessor.calculateDiscount()`. Após o hotfix:
- Latência disparou de 30ms para 300ms
- CPU aumentou 40%
- Não havia mudança de lógica significativa

Diagnóstico: `HotSwap` invalida o código compilado do método redefinido e de todos os métodos que o inlineram. Com o JIT recompilando dezenas de métodos ao mesmo tempo, o serviço ficou degradado por 2-3 minutos.

Solução: aplicar hotfixes apenas durante janelas de baixo tráfego, ou usar rolling deploy em vez de HotSwap. Após o período de recompilação, o sistema voltou ao normal.

### 8.2 O `null` que deoptimizava tudo

```java
// Código legado com verificação de null "defensiva":
public Result process(Data data) {
    if (data == null) return Result.EMPTY;  // "não deveria acontecer"
    return doProcess(data);
}
```

Durante 3 meses, `data` nunca era null — o JIT otimizou assumindo que a branch `null` nunca era tomada. Um dia, um bug em código upstream enviou `null` inesperadamente.

O JIT detectou null sendo passado (violação do `null_check` especulativo), deoptimizou `process`, e todos os métodos que o inlineram. Como `process` era chamado por centenas de métodos via inlining profundo, as deoptimizações em cascata causaram pico de CPU de 95% por 45 segundos.

Lição: código defensivo de null-check em hot paths pode ser interpretado pelo JIT como "nunca vai ser null" e gerar suposições que falham catastroficamente quando o null finalmente aparece.

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Provocar e observar deoptimizações em código controlado, identificar o tipo e frequência, e aplicar mitigações.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Tempo esperado: 60 minutos
```

### 9.3 Código para provocar deoptimização

```java
// DeoptLab.java
public class DeoptLab {
    
    interface Shape { double area(); }
    
    static final class Circle implements Shape {
        final double radius;
        Circle(double r) { this.radius = r; }
        public double area() { return Math.PI * radius * radius; }
    }
    
    static final class Square implements Shape {
        final double side;
        Square(double s) { this.side = s; }
        public double area() { return side * side; }
    }
    
    // Método que pode deoptimizar
    static double totalArea(Shape[] shapes) {
        double total = 0;
        for (Shape s : shapes) {
            total += s.area();  // JIT especula sobre tipo concreto
        }
        return total;
    }
    
    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        
        // Fase 1: warmup com apenas Circle (JIT especula monomorphic)
        Shape[] circles = new Shape[1000];
        for (int i = 0; i < circles.length; i++) {
            circles[i] = new Circle(i + 1.0);
        }
        
        System.out.println("Warmup monomorphic...");
        for (int i = 0; i < 20_000; i++) {
            totalArea(circles);
        }
        System.out.println("Warmup concluído — JIT compilou para Circle.area() diretamente");
        Thread.sleep(2000);
        
        // Fase 2: introduzir Square (causa deoptimização)
        System.out.println("Introduzindo Square — espere deoptimização...");
        Shape[] mixed = new Shape[1000];
        for (int i = 0; i < mixed.length; i++) {
            mixed[i] = (i % 2 == 0) ? new Circle(i + 1.0) : new Square(i + 1.0);
        }
        
        for (int i = 0; i < 100; i++) {
            totalArea(mixed);  // primeiras chamadas deoptimizam
            Thread.sleep(10);
        }
        
        System.out.println("Sistema estabilizado — JIT recompilou para bimorphic");
        Thread.sleep(5000);
    }
}
```

### 9.4 Procedimento de observação

```bash
javac DeoptLab.java

# Executar com logs de deoptimização
java -Xlog:jit+deoptimization=info:file=deopt.log \
     -XX:+PrintCompilation \
  DeoptLab 2> compile.log &

PID=$!

# Aguardar e observar:
tail -f deopt.log &
tail -f compile.log | grep "DeoptLab\|not entrant"

wait $PID
```

### 9.5 Critérios de sucesso

1. Observar ausência de deoptimizações durante o warmup (apenas Circle)
2. Observar `class_check` deoptimizações imediatamente após introduzir Square
3. Observar "made not entrant" no compile.log para a versão monomorphic de `totalArea`
4. Observar nova compilação (bimorphic) de `totalArea` após as deoptimizações
5. Confirmar que as deoptimizações param após a recompilação bimorphic

---

## 10. Leitura adicional canônica

1. **Aleksey Shipilëv — "JVM Anatomy Quark #15: Deoptimization" (shipilev.net, 2018)**
   - Análise profunda com exemplos de código e disassembly.

2. **Charles Nutter — "JVM Deoptimization" (blog.headius.com)**
   - Perspectiva prática com casos de JRuby e Kotlin no JVM.

3. **Vladimir Kozlov — "JIT Compilation and Optimization" (JPoint 2015)**
   - Slides técnicos do engenheiro do HotSpot sobre especulação e deoptimização.

4. **OpenJDK — deoptimization.cpp**
   - `hotspot/src/share/vm/runtime/deoptimization.cpp` — O código de deoptimização com comentários.

5. **JEP 315 — Improve Aarch64 Intrinsics (JDK 10)**
   - Contexto sobre como intrínsicos JIT interagem com deoptimização.

---

## 11. Auto-avaliação

**Questão 1 — Diagnóstico:**
O log de deoptimização mostra 10.000 eventos `unstable_if` por segundo no método `FeatureService::isEnabled`. Que padrão de código está causando isso? Descreva duas soluções.

**Questão 2 — Mecanismo:**
Por que carregar uma nova subclasse de uma interface pode causar deoptimização em métodos que nunca usam essa subclasse? Descreva o mecanismo.

**Questão 3 — Por que:**
Qual é a diferença entre `action=reinterpret` e `action=make_not_entrant` em um evento de deoptimização? Quando o JIT escolhe um vs o outro?

**Questão 4 — O que aconteceria se:**
Um método é deoptimizado 401 vezes (acima de `PerMethodRecompilationCutoff=400`). O que acontece com o método? Que impacto isso tem em produção?

**Questão 5 — Projeto:**
Você mantém um serviço que usa um `Parser` interface com 3 implementações: `JsonParser`, `XmlParser`, `CsvParser`. O método `parseData(String content, Parser parser)` é chamado 100.000 vezes/segundo. Em uma análise JFR, você vê que ele sofre deoptimizações recorrentes por `class_check`. A análise do tráfego mostra que 85% das chamadas usam `JsonParser`, 10% usam `XmlParser`, e 5% usam `CsvParser`. Descreva uma refatoração que minimiza as deoptimizações mantendo o design atual.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
Padrão: `isEnabled` é chamado muito frequentemente no hot path. O JIT especulou que o resultado era sempre `false` (ou `true`) durante o warmup. Quando o feature é ativado/desativado em runtime (a `condition` muda), o JIT detecta que o branch "raro" foi tomado e deoptimiza. 10.000/s indica que isso está acontecendo continuamente — possivelmente o valor está oscillando. Solução 1: cache local com TTL: armazenar o resultado em uma variável `volatile boolean` que é lida no hot path, e atualizar via background thread com TTL. O JIT compila otimizando para o valor atual, e quando muda, só deoptimiza uma vez até estabilizar. Solução 2: separar as implementações por flag: em vez de verificar a flag dentro do método hot, injetar implementações diferentes (Strategy pattern) e trocar a implementação quando a flag muda. O JIT compila cada implementação separadamente sem suposições sobre flags.

**Q2:**
O JIT faz suposições sobre a hierarquia de tipos. Quando compila um método que chama `interface.method()` e observa que apenas `ConcreteA` implementa a interface (monomorphic), inline direto de `ConcreteA.method()`. Essa suposição é registrada como uma dependência no código compilado. Quando uma nova subclasse `ConcreteB` é carregada (mesmo sem ser usada), o ClassLoader notifica a JVM que a hierarquia de tipos mudou. A JVM invalida todos os códigos compilados que dependem da suposição "interface tem apenas ConcreteA". Isso inclui todos os métodos que inlineram `ConcreteA.method()` especulativamente — mesmo que o novo `ConcreteB` nunca seja invocado em runtime.

**Q3:**
`action=reinterpret`: o frame de execução atual é reconstruído no interpretador e a execução continua do ponto de deoptimização. O código compilado ainda existe mas não é usado para a thread atual. Usado para deoptimizações "suaves" onde o estado é reconstruível. `action=make_not_entrant`: além de reverter ao interpretador, a versão compilada é marcada como "não-entrant" — nenhuma nova invocação pode entrar nela. O JIT agenda imediatamente uma recompilação. Threads que já estão dentro do método continuam até terminar, mas novas invocações vão para a nova versão. Usado quando a suposição foi falsificada de forma que a versão compilada atual não é mais válida para nenhum caso futuro.

**Q4:**
O método é marcado como `made not compilable` — permanentemente excluído da compilação JIT. Toda execução futura vai para o interpretador (10-50× mais lento). Em produção, isso pode causar degradação severa e permanente para o método específico. A única solução é reiniciar a JVM (reinitializar o estado do JIT). Para evitar: investigar por que há tantas deoptimizações (> 400) e resolver a causa raiz. O limiar padrão de 400 existe para evitar que o JIT gaste recursos infinitos tentando compilar um método fundamentalmente instável.

**Q5:**
Com 3 implementações, o call site é megamorphic — o JIT não consegue inline nenhuma (sem suposições válidas). Refatoração: (1) Criar um método `parseJson` chamado diretamente para o caso majoritário (85%), sem dispatch polimórfico. O JIT compila esse caminho com inlining total de `JsonParser`. (2) Para os 15% restantes, mantém o dispatch polimórfico mas em um método separado `parseOther()`. (3) No caller: `if (parser instanceof JsonParser jp) { return parseJson(content, jp); } else { return parseOther(content, parser); }`. Com esse design: 85% das chamadas vão para `parseJson` (monomorphic, totalmente inlineado), 15% vão para `parseOther` (bimorphic entre Xml e Csv, otimizável). As deoptimizações cessam porque cada call site tem no máximo 2 tipos concretos estáveis.

</details>
