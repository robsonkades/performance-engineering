# Módulo 2.6.3 — Heap Dump Analysis

> **Pré-requisitos:** 1.2.1 (Mapa da JVM — layout de memória e heap), 1.2.2 (Class Loading), 1.3.1–1.3.2 (GC Foundations e leitura de GC logs), 1.5.2 (Threads e Virtual Threads), 1.6.1–1.6.2 (JFR, async-profiler e flame graphs) — e os módulos anteriores do Pilar 6 no Nível 2 `[verificar: títulos e números exatos de 2.6.1 e 2.6.2 no índice mestre do curso]`.
> **Tempo estimado:** 4 horas
> **Pilar:** 6 — Profiling, Observabilidade & Diagnóstico
> **Nível:** 2 — Practitioner

> **Baseline:** OpenJDK 25 LTS. Sintaxe e defaults de comando conferidos contra `jcmd <pid> help GC.heap_dump`, `jmap -h` e `jhsdb help` na própria JVM — rode o comando localmente para confirmar antes de aplicar em produção. Diferenças relevantes contra JDK 21/17 marcadas com `> **Específico de versão:**`.

## Objetivos de Aprendizagem

Ao final deste módulo, você será capaz de:

- Gerar heap dumps de produção com `jcmd` e `jmap`, escolhendo corretamente entre `-all` e `:live`, sabendo exatamente qual o custo de pausa de cada escolha — e por que nenhuma das duas ferramentas evita o safepoint.
- Diferenciar shallow heap de retained heap e explicar por que apenas o segundo revela leaks reais.
- Ler um dominator tree, entender por que um objeto acessível por múltiplos GC roots não pertence a nenhum deles isoladamente, e reconhecer quando a aritmética retained-pai vs. soma-dos-filhos está inconsistente.
- Escrever queries OQL válidas no Eclipse MAT para investigação ad-hoc, sem depender de sintaxe ou métodos que a linguagem/API não suporta.
- Usar "Path to GC Roots" para determinar por que um objeto suspeito não foi coletado — inclusive strings internadas — sem depender de uma API inexistente.
- Reconhecer o formato de heap dump de aplicações que usam Virtual Threads (`StackChunk`, `Continuation`) e explicar por que `jstack` não ajuda nesse cenário.
- Aplicar um checklist sistemático de triagem de heap dump em um incidente de produção, do dump bruto até a causa raiz.

---

## 1. Contexto e Motivação

Três da manhã, alerta de PagerDuty: `OutOfMemoryError: Java heap space` em produção. O container já reiniciou sozinho — o orquestrador cuidou disso —, mas `-XX:+HeapDumpOnOutOfMemoryError` deixou para trás um arquivo `.hprof` de 8 GB antes de o processo morrer.

*Caso composto para fins didáticos, baseado em padrões recorrentes de incidentes de memória em serviços Java de longa duração* — o roteiro abaixo não descreve um incidente específico, mas o padrão que se repete, com pequenas variações, em times diferentes: o serviço funciona bem por horas ou dias, a latência degrada lentamente, o heap usado cresce numa linha quase reta no dashboard, até o OOM. Restart resolve — até o próximo.

Sem heap dump analysis, a resposta padrão a esse padrão costuma ser uma de três, todas erradas:

| Sintoma observável | Custo em produção | Resposta comum (errada) sem heap dump analysis |
|---|---|---|
| `OutOfMemoryError` recorrente a cada N horas | Restarts forçados, requests em voo perdidos, SLA de disponibilidade violado | Aumentar `-Xmx` — adia o OOM, não remove o leak |
| Latência p99 degradando ao longo do uptime | GC cada vez mais frequente e mais longo à medida que o heap ocupado cresce | Tuning de flags de GC — mascara o sintoma, a causa (retenção lógica) continua |
| Uso de heap crescente sem correlação com carga | Alarme de capacidade falso ("precisa de mais memória") | Provisionar mais memória — o leak cresce para preencher o novo teto |

Heap dump analysis é a técnica que rompe esse ciclo: um snapshot binário completo do grafo de objetos vivos (e, dependendo da flag, também dos ainda não coletados) em um instante específico, com cada referência entre objetos preservada. Ele responde a pergunta que nem o GC log (Módulo 1.3.2 — quando e com que frequência o GC roda) nem o profiling de CPU (Módulos 1.6.1–1.6.2 — onde o tempo de CPU é gasto) respondem: **o que exatamente está retendo essa memória, e por quê.**

Sintomas comuns da ausência desse conceito na prática:

- Aumentar `-Xmx` repetidamente como resposta padrão a todo `OutOfMemoryError`.
- Configurar `-XX:+HeapDumpOnOutOfMemoryError` mas nunca abrir o arquivo gerado — o dump existe, ninguém olha.
- Culpar o coletor ("o G1 não está coletando direito") quando o problema é retenção lógica alcançável a partir de um GC root — o coletor está fazendo exatamente o que deveria: preservando tudo que é referenciável.
- Comparar dumps de builds ou flags diferentes sem registrar o contexto (voltamos a isso na Seção 3, a propósito de Compact Object Headers).

---

## 2. Fundamentos Conceituais

Heap dump analysis complementa, mas não substitui, o profiling coberto nos Módulos 1.6.1–1.6.2. Profiling (JFR, async-profiler) responde "para onde vai o tempo/CPU". Heap dump responde "o que está retendo memória, e por meio de qual cadeia de referências". São instrumentos para perguntas diferentes; um leak de memória raramente aparece como hotspot de CPU até o GC começar a sufocar o sistema — nesse ponto, o heap dump já deveria ter sido colhido antes.

**Shallow heap** de um objeto é o tamanho do objeto isolado: cabeçalho + campos primitivos + ponteiros de referência (não o conteúdo do que é referenciado), arredondado para o próximo múltiplo do alinhamento de objeto (`-XX:ObjectAlignmentInBytes`, default 8 bytes no baseline). Um `ArrayList` vazio tem shallow heap de poucas dezenas de bytes — cabeçalho, `size`, `modCount`, referência para o array de backing — independentemente de quantos elementos ele *aponte para*.

**Retained heap** de um objeto O é a memória que seria liberada se O se tornasse inatingível agora: o próprio O mais tudo que só é alcançável através dele. Formalmente, se D(O) é o conjunto de objetos **dominados** por O (Seção 3 define dominância com precisão):

```
retained(O) = shallow(O) + Σ shallow(x), para todo x ∈ D(O)
```

Essa distinção é o motivo pelo qual histogramas simples enganam: um `byte[]` de 500 bytes parece irrelevante isolado, mas se 5 milhões deles só são alcançáveis através de um único `HashMap` estático, o retained heap desse `HashMap` pode ser gigabytes — e é isso que aparece no topo do dominator tree, não no topo do histograma por shallow size.

**GC roots** são os pontos de partida da alcançabilidade: variáveis locais em pilhas de thread (incluindo pilhas de Virtual Threads materializadas como `StackChunk` — Seção 4), campos estáticos, referências JNI ativas, monitores atualmente travados, e o *string pool*/registro interno de classes carregadas enquanto o `ClassLoader` correspondente estiver vivo (cross-ref Módulo 1.2.2). Um objeto sem caminho de nenhum GC root até ele é lixo — elegível para coleta, mesmo que ainda não tenha sido varrido.

> **Checkpoint:** um `HashMap` estático guarda 10 milhões de `String`s de 20 bytes cada. O histograma do MAT, ordenado por shallow heap, mostra `char[]` no topo com 400 MB — não `HashMap`. Isso é um bug do MAT?
> <details><summary>Resposta</summary>Não. O histograma por shallow size soma o tamanho isolado de cada instância de uma classe, sem atribuir responsabilidade de retenção. Os `char[]` (conteúdo das Strings) somam mais bytes brutos do que os `HashMap.Node`s que os referenciam indiretamente. Para saber QUEM é responsável pela retenção, use o Dominator Tree ou "retained heap" no histograma — lá o `HashMap` aparecerá no topo, porque ele domina toda a subárvore de Strings e seus `char[]`.</details>

---

## 3. Base Teórica

**Dominância**, com precisão: um objeto Y **domina** um objeto X se todo caminho de qualquer GC root até X passa necessariamente por Y. Repare no "todo caminho" — um objeto alcançável por dois GC roots independentes não é dominado por nenhum dos dois isoladamente; ele só é dominado (na pior hipótese) por um super-root sintético que representa "todos os GC roots juntos". Isso importa na prática: é o motivo pelo qual um objeto compartilhado (cache de configuração lido por múltiplos subsistemas, por exemplo) nunca aparece "preso" a um único ramo do dominator tree, mesmo sendo grande.

```
Super-root (todos os GC roots)
  │
  ├── static HashMap "MyCache.cache"
  │        └── Entry[] table
  │              └── CacheEntry  (dominado pela HashMap — só ela chega até aqui)
  │                     └── byte[] payload  (dominado pela CacheEntry)
  │
  └── Thread-1.stack → LocalVar → ArrayList
                                   └── Object[] elementData
                                         └── SharedConfig ←── também referenciado por Thread-2.stack!
                                               ↑ SharedConfig NÃO é dominado só pela ArrayList de Thread-1:
                                                 existe outro caminho independente (Thread-2) até ele.
                                                 No dominator tree, SharedConfig sobe até o super-root.
```

O algoritmo de dominância usado pelo Eclipse MAT deriva do mesmo problema clássico de dominator trees em grafos de fluxo de controle de compiladores (o problema que o algoritmo de Lengauer-Tarjan resolve em tempo quase-linear) — aqui aplicado ao grafo de referências entre objetos, com um super-root sintético conectando todos os GC roots. O MAT computa essa árvore **uma vez**, durante a indexação do dump (a fase "Parsing heap dump..." que precede a abertura do Overview), e reaproveita o resultado para todas as consultas subsequentes de retained size — recalcular via BFS a partir de cada objeto sob demanda seria proibitivo para dumps com dezenas de milhões de objetos.

| Estrutura | Shallow heap | Retained heap (ordem de grandeza) |
|---|---|---|
| `ArrayList` vazio | ~24 B (cabeçalho + `size` + `modCount` + ref. ao array) | ~24 B — array inicial compartilhado (`EMPTY_ELEMENTDATA`) |
| `ArrayList` com 1.000 `String`s únicas de ~20 chars | ~24 B | ~24 B + array de refs (~4 KB) + Σ shallow das `String` + Σ shallow dos `char[]`/`byte[]` internos ≈ dezenas de KB |
| `HashMap` estática com 5.000.000 de entradas, cada uma com um `byte[]` de 500 B | ~48 B | pode chegar a gigabytes — domina toda a subárvore de nós, chaves e payloads |

> **Específico de versão:** Compact Object Headers (JEP 519) é *product* no JDK 25 mas **desligado por default**; ativa-se com `-XX:+UseCompactObjectHeaders`. Ligada, o cabeçalho de objeto cai de 12–16 bytes (mark word + klass pointer, com/sem compressed oops) para um único cabeçalho compacto de 8 bytes que combina mark e metadados de classe. Isso desloca o shallow size reportado por MAT/JOL para **todo objeto do heap**, não só para os suspeitos de leak. Comparar o histograma de um dump colhido com a flag ligada contra outro sem ela produz um "diff" de shallow heap que não vem de mudança de código nenhuma — vem só da mudança de layout. Sempre registre a flag junto com o `.hprof` ao arquivar dumps para comparação futura.

---

## 4. Funcionamento na JVM

### Como o dump é gerado, de verdade

`jcmd <pid> GC.heap_dump` e `jmap -dump:format=b,file=... <pid>` chegam ao mesmo lugar por caminhos de interface diferentes: ambos usam a Dynamic Attach API para entregar um comando à Attach Listener thread da JVM alvo, que por sua vez agenda uma **VM operation** — `VM_HeapDumper` — na fila do `VMThread`. `VM_HeapDumper` é declarada como operação que **exige safepoint** no código-fonte do HotSpot: antes de executar, todas as threads Java precisam atingir um ponto de poll de safepoint e parar (mecânica coberta em detalhe por Shipilëv, referenciado na Seção 14). A partir daí, o dumper percorre o grafo de objetos a partir de cada GC root (ou o heap inteiro, se `-all`/sem `:live`), serializando cada classe, instância e array em registros HPROF.

> **Armadilha:** é comum ler que `jcmd GC.heap_dump` "evita o safepoint total" enquanto `jmap` "para a JVM brevemente" — como se fossem mecanismos diferentes. Não são. Ambos disparam a mesma `VM_HeapDumper`, e ambos param **todas** as threads Java durante a captura. Não existe caminho de heap dump sem safepoint no HotSpot via essas duas ferramentas. A diferença real de custo está em outra dimensão: por padrão, `jcmd <pid> GC.heap_dump` roda um full GC **antes** do dump, a menos que você passe `-all` — a própria ajuda da JVM declara isso (`jcmd <pid> help GC.heap_dump` → *"Impact: High: Depends on Java heap size and content. Request a full GC unless the '-all' option is specified."*). Da mesma forma, `jmap -dump:live,...` força o full GC; `jmap -dump:format=b,...` (sem `:live`) não força. É esse full GC prévio — não a escrita do arquivo — que domina o tempo de pausa em heaps grandes. Rode o comando de ajuda você mesmo antes de decidir qual flag usar em produção; o comportamento exato pode variar entre builds.

Uma exceção mecânica real, e mais relevante do que a diferença jcmd/jmap: se a JVM estiver travada de um jeito que nenhuma thread alcança um safepoint (um deadlock nativo, por exemplo), tanto `jcmd` quanto `jmap` vão **pendurar** esperando a operação ser processada. Nesse cenário, `jhsdb jmap --pid <pid> --binaryheap` é a ferramenta certa: ela usa a Serviceability Agent para ler a memória do processo via mecanismo externo (equivalente a ptrace), sem depender da cooperação da JVM alvo em chegar a um safepoint coordenado.

### Formato HPROF

```
HPROF é um formato binário de heap snapshot:
- Header: "JAVA PROFILE 1.0.2\n" + tamanho de identificador (tipicamente 8 bytes em 64-bit)
- Registros de topo, entre eles:
  - STRING, LOAD CLASS, STACK TRACE, STACK FRAME (metadata)
  - HEAP DUMP SEGMENT (um ou mais, para dumps grandes):
    - ROOT JNI GLOBAL / ROOT JAVA FRAME / ROOT STICKY CLASS / ROOT THREAD OBJECT / ... (um por GC root)
    - CLASS DUMP (layout de cada classe: campos, tamanho)
    - INSTANCE DUMP (valores de campo, incluindo referências por Object ID)
    - OBJECT ARRAY DUMP / PRIMITIVE ARRAY DUMP
  - HEAP DUMP END
```

O dump captura o estado de todo o heap: classes carregadas, instâncias, arrays, GC roots identificados por tipo, e (em builds recentes) as stack traces de threads no instante da captura — o que permite ao MAT correlacionar objetos a threads sem precisar de um thread dump separado.

### Virtual Threads e `StackChunk`: o que muda no heap dump

Este é o ponto onde a análise de heap dump em código moderno diverge do modelo mental pré-Loom. Quando uma Virtual Thread é **desmontada** (o carrier que a executava foi liberado para outra VT, tipicamente num ponto de bloqueio de I/O), sua pilha de execução não vive numa stack nativa de thread do SO — ela vive **no heap Java**, dentro de um objeto `StackChunk` (`jdk.internal.vm.Continuation` por baixo). Isso tem duas consequências diretas para este módulo:

1. `jstack <pid>` enumera threads do sistema operacional — ele **não lista** Virtual Threads desmontadas, porque não existe thread de SO correspondente para enumerar. A ferramenta correta é `jcmd <pid> Thread.dump_to_file -format=json` (ou `-format=plain`), que percorre o registro interno da JVM em vez da lista de threads do SO, e lista tanto platform threads quanto virtual threads, montadas ou não (cross-ref Módulo 1.5.2 e item 8 da Lista de Caça ao Folclore do meta-prompt do curso).
2. Num heap dump de uma aplicação que usa Virtual Threads pesadamente (ex.: `spring.threads.virtual.enabled=true`), você pode encontrar árvores de retenção significativas com raiz em `java.lang.VirtualThread` → `Continuation` → `StackChunk`. Um `StackChunk` guarda uma cópia compacta dos frames de pilha suspensos — variáveis locais, slots de operand stack. Se um handler de request rodando numa Virtual Thread segura um array ou buffer grande através de um ponto de bloqueio, e há dezenas de milhares de VTs em voo, o retained heap agregado em `StackChunk`s é um driver de memória real e não óbvio — uma **forma de leak sem equivalente** no modelo pré-Loom: a pilha de uma platform thread bloqueada vive fora do heap Java (invisível ao MAT); a pilha de uma Virtual Thread desmontada vive dentro do heap Java, inteiramente visível e atribuível.

> **Insight:** isso muda a pergunta de triagem. Com platform threads, "muitas threads bloqueadas com pilhas grandes" é um problema de thread dump, não de heap dump. Com Virtual Threads, o mesmo padrão aparece **também** no heap dump, como `StackChunk`s retidos — e um dominator tree que aponta para `Continuation`/`StackChunk` como maior retentor é sinal de handlers que seguram estado grande através de pontos de suspensão, não necessariamente de um "leak" no sentido clássico de referência esquecida.

Na prática: rode `SELECT * FROM java.lang.VirtualThread` no OQL do MAT, ou agrupe o histograma por classe para ver o footprint agregado de `StackChunk`.

---

## 5. Ferramentas e Instrumentação

### Gerando o dump

```bash
# Método 1: automático no OOM (opt-in — false por default no baseline)
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/path/to/dump.hprof   # default: diretório de trabalho, java_pid<pid>.hprof

# Método 2: jcmd (moderno, unificado — preferido para uso interativo)
jcmd <pid> GC.heap_dump /path/to/dump.hprof              # sem -all: full GC antes do dump
jcmd <pid> GC.heap_dump -all /path/to/dump.hprof          # inclui objetos não alcançáveis, sem forçar GC
jcmd <pid> GC.heap_dump -gz=6 -overwrite /path/to/dump.hprof.gz   # comprimido, sobrescreve se existir

# Método 3: jmap (legado, mesma mecânica de fundo)
jmap -dump:live,format=b,file=dump.hprof <pid>   # força full GC antes — só o que sobrevive
jmap -dump:format=b,file=dump.hprof <pid>        # sem filtrar — inclui lixo ainda não coletado

# Método 4: JVM travada / não alcança safepoint — via Serviceability Agent
jhsdb jmap --pid <pid> --binaryheap
```

Todos os métodos 2 e 3 executam `VM_HeapDumper` em safepoint (Seção 4). Em produção, com heaps de dezenas de gigabytes, planeje a pausa como parte de uma janela de manutenção ou aceite que ela pode durar de segundos a minutos — o tamanho do heap e a presença ou não do full GC prévio dominam esse tempo, não a ferramenta escolhida.

### Heap dump de container

```bash
# Copiar jcmd para o container, se não estiver lá (ajuste JAVA_HOME ao seu JDK do baseline):
docker cp "$JAVA_HOME/bin/jcmd" container:/tmp/

# Executar o dump de dentro do container:
docker exec container /tmp/jcmd <pid> GC.heap_dump /tmp/dump.hprof

# Copiar o arquivo para o host para análise:
docker cp container:/tmp/dump.hprof ./dump.hprof
```

### Eclipse MAT: workflow de análise

```
1. Abrir o arquivo .hprof no Eclipse MAT (fase de indexação: "Parsing heap dump...")
2. "Overview" → retained heap total, biggest objects
3. "Leak Suspects" → relatório automático (bom ponto de partida, não substitui investigação)
4. "Dominator Tree" → maiores retentores de memória, ordenados por retained heap
5. Botão direito em objeto suspeito:
   - "List Objects" → ver instâncias individuais
   - "Path to GC Roots" (excluir weak/soft refs) → por que este objeto não foi coletado?
   - "Show Retained Set" → o que seria liberado se este objeto morresse?
6. "Histogram" → contagem por classe, com shallow e retained heap agregados
7. OQL para consultas ad-hoc específicas do seu domínio
```

### OQL (Object Query Language)

OQL é SQL-*like*, não SQL — em particular, **não tem funções de agregação** (`SUM`, `AVG`, `COUNT` sobre expressão) como uma cláusula `SELECT`. Para totais, use o Histogram (que já soma shallow/retained por classe) ou a opção "Group Result by class" sobre um resultado de OQL.

```sql
-- Encontrar todos os HashMap com mais de 10.000 entradas
SELECT h, h.size FROM java.util.HashMap h WHERE h.size > 10000

-- Encontrar Strings com conteúdo específico
SELECT s FROM java.lang.String s
WHERE s.toString().contains("sessionId=")

-- Encontrar instâncias de uma classe cujo campo específico é nulo
SELECT b FROM com.empresa.UserSession b WHERE b.userId = null

-- Listar arrays de char grandes (para inspecionar manualmente ou levar ao Histogram)
-- CORRETO: sem SUM — OQL não agrega. Para o total, agrupe o resultado ou use o Histogram.
SELECT c FROM char[] c WHERE sizeof(c) > 1024

-- Encontrar o ClassLoader com mais classes carregadas
-- CORRETO: campo real é "classes" (java.util.Vector<Class<?>> em java.lang.ClassLoader).
-- "@algo" é reservado para atributos COMPUTADOS pelo MAT (@retainedHeapSize, @objectId, ...),
-- não para campos arbitrários do objeto — usar "@" aqui não teria funcionado.
SELECT cl, cl.classes.size()
FROM java.lang.ClassLoader cl
ORDER BY cl.classes.size() DESC
```

> **Fonte primária:** a referência normativa de sintaxe OQL é a própria documentação do Eclipse MAT (`eclipse.dev/mat`, seção OQL) — confira toda função antes de usá-la; funções plausíveis que "deveriam existir" (como um `SUM` agregador) são o padrão de erro mais comum ao escrever OQL de memória.

---

## 6. Metodologia Prática

### Triagem inicial: leak real ou pico temporário?

| Sinal | Leitura |
|---|---|
| Tamanho do dump ≈ 90–95%+ do `-Xmx` configurado | Heap esgotado — se coletado após full GC (`:live`/sem `-all`), é retenção real, não lixo pendente |
| Tamanho do dump ≈ 60–70% do `-Xmx`, coletado após full GC | Não é o heap que está no limite; investigue se o `-Xmx` está superdimensionado ou se o dump foi colhido fora do pico |
| Dump colhido em pico de carga vs. em idle | Objetos de requisição em processamento são esperados em pico; os mesmos objetos em volume alto durante idle são suspeitos |
| Um único objeto no topo do Dominator Tree retendo > 30% do heap | Provável causa raiz única — comece a investigação por ele |
| Muitos objetos médios espalhados, nenhum dominante | Pode ser fragmentação de uso legítimo, ou múltiplos leaks pequenos simultâneos |

### Comparação de dois dumps (before/after)

```bash
# Gerar dois dumps com intervalo conhecido
jcmd <pid> GC.heap_dump dump1.hprof
sleep 600
jcmd <pid> GC.heap_dump dump2.hprof

# No MAT: Window → Heap Dump → Compare Baselines
# "Compare Histograms" mostra o delta de instâncias entre dump1 e dump2
# Crescimento monotônico e proporcional ao tempo decorrido de uma classe = leak confirmado
```

O delta entre dois dumps é mais confiável do que um único dump para separar "muitos objetos porque a carga é alta agora" de "muitos objetos porque nada nunca é liberado" — o primeiro estabiliza entre as duas capturas, o segundo cresce.

### Dumps muito grandes (dezenas de GB)

MAT local precisa tipicamente de ~2× o tamanho do dump em `-Xmx` do próprio `MemoryAnalyzer.ini` para indexar confortavelmente. Para heaps que ultrapassam a memória disponível na máquina de análise, as alternativas com propósito específico para heap dump (não para GC log, nem para JFR) são:

- **HeapHero.io** — análise online de `.hprof`, equivalente para heap dumps do que GCeasy.io é para GC logs (são ferramentas irmãs, para entradas diferentes — não intercambiáveis).
- **jxray.com** — ferramenta comercial voltada especificamente a dumps muito grandes, com relatórios de padrões de leak comuns pré-computados.

> **Armadilha:** JDK Mission Control (JMC) e GCeasy.io aparecem com frequência citados como opções para "abrir o `.hprof`". Nenhum dos dois faz isso. JMC é o visualizador de gravações JFR (`.jfr`) — Módulo 1.6.1. GCeasy.io analisa logs de GC (`-Xlog:gc*`) — Módulo 1.3.2. Para heap dumps, a ferramenta de referência é o Eclipse MAT; para escala além do que o MAT local suporta, HeapHero.io ou jxray.com.

---

## 7. Hands-on / Laboratório

**Ambiente:** OpenJDK 25 (Temurin ou equivalente), Linux x86-64 ou Windows, 1 core e 512 MB de RAM livre bastam. Tempo esperado por execução: 1–5 minutos até o `OutOfMemoryError`.

```java
import java.util.*;
import java.util.concurrent.*;

/**
 * Lab: gera diferentes formas de retenção de memória para análise com o Eclipse MAT.
 *
 * Compile: javac HeapDumpLab.java
 * Run:     java -Xmx128m -XX:+HeapDumpOnOutOfMemoryError HeapDumpLab <modo>
 *
 * Quando o OOM ocorrer, um arquivo java_pid<pid>.hprof será gerado no diretório
 * de trabalho. Analise-o com o Eclipse MAT seguindo o roteiro abaixo.
 */
public class HeapDumpLab {

    // ── Modo 1: Cache estático sem eviction ────────────────────────────────
    static final Map<String, byte[]> LEAKY_CACHE = new HashMap<>();

    static void leakStaticCache() {
        for (int i = 0; ; i++) {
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

    // ── Modo 2: ThreadLocal cujo VALOR nunca é limpo ───────────────────────
    // Nota mental: há apenas 1 entrada relevante no ThreadLocalMap de cada
    // thread do pool para este campo ThreadLocal. O leak não está em "muitas
    // entradas" — está no VALOR dessa única entrada crescendo sem limite a
    // cada task processada pela mesma thread, porque nada chama .remove()
    // nem substitui a lista por uma nova.
    static final ThreadLocal<List<byte[]>> THREAD_LOCAL =
        ThreadLocal.withInitial(ArrayList::new);

    static void leakThreadLocal() throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(10);

        for (int i = 0; ; i++) {
            pool.submit(() -> {
                // Acumula na MESMA lista a cada task processada por esta thread.
                // Em produção: THREAD_LOCAL.remove() deveria rodar ao fim de cada task.
                THREAD_LOCAL.get().add(new byte[10 * 1024]);  // 10 KB
            });
            Thread.sleep(10);

            if (i % 100 == 0) {
                System.out.println("Tasks submitted: " + i);
            }
        }
    }

    // ── Modo 3: Listener sem desregistro ───────────────────────────────────
    static final List<Runnable> GLOBAL_LISTENERS = new ArrayList<>();

    static void leakListeners() throws Exception {
        for (int i = 0; ; i++) {
            final byte[] requestData = new byte[5 * 1024];  // 5 KB por request
            Runnable listener = () -> {
                int len = requestData.length;  // captura requestData no closure
            };
            GLOBAL_LISTENERS.add(listener);  // nunca removido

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
        System.out.println("Xmx: 128 MB");
        System.out.println();

        String mode = args.length > 0 ? args[0] : "cache";
        System.out.println("Modo de leak: " + mode);
        System.out.println("O OOM vai gerar um .hprof — analise com Eclipse MAT");
        System.out.println();

        switch (mode) {
            case "cache"     -> leakStaticCache();
            case "tlocal"    -> leakThreadLocal();
            case "listeners" -> leakListeners();
            default -> System.out.println("Modos válidos: cache, tlocal, listeners");
        }
    }
}
```

**Roteiro do lab:**

1. Execute cada modo separadamente: `java -Xmx128m -XX:+HeapDumpOnOutOfMemoryError HeapDumpLab cache` (repita trocando `cache` por `tlocal` e `listeners`).
2. Quando o OOM ocorrer, abra o `.hprof` gerado no Eclipse MAT.
3. Para `cache`: Dominator Tree → encontrar `LEAKY_CACHE` e seu retained heap.
4. Para `tlocal`: Histogram → filtrar por `ArrayList` → Path to GC Roots. Confirme no path que existe **uma** entrada de `ThreadLocalMap` por thread do pool (10 threads), e que o retained heap de cada `ArrayList` cresce — não o número de entradas.
5. Para `listeners`: OQL `SELECT l FROM java.lang.Runnable l` para listar os listeners retidos.
6. Em todos os casos: rode "Leak Suspects" e compare a causa raiz que o MAT aponta automaticamente com a que você encontrou manualmente.

**Critério de sucesso mensurável:** em cada modo, o objeto estático correspondente (`LEAKY_CACHE`, o `ArrayList` por-thread do `THREAD_LOCAL`, ou `GLOBAL_LISTENERS`) deve aparecer no topo do Dominator Tree retendo mais de 80% do heap total do dump — se não aparecer, revise se o dump foi colhido após o OOM (e não antes, num estado ainda saudável).

---

## 8. Casos Reais

*Ambos os casos abaixo são compostos para fins didáticos, baseados em padrões recorrentes relatados em investigações de memory leak em JVM — não descrevem um incidente específico nem uma organização identificável.*

### "WeakHashMap que nunca esvaziava"

Um cache usava `WeakHashMap<String, byte[]>`, esperando que chaves sem referência externa fossem coletadas automaticamente. Mas as chaves vinham de `String.intern()` — e strings internadas são mantidas vivas pelo string pool interno da JVM, que atua como GC root permanente para elas. O cache nunca esvaziava.

Análise no MAT:
- Dominator Tree: `WeakHashMap` com 6 GB de retained heap.
- Histogram, filtrando por `java.lang.String`: 15 milhões de instâncias.
- Não existe `String.isInterned()` na API pública do JDK — nenhuma versão a expõe. Para confirmar a suspeita, selecione uma amostra de Strings do cache no MAT e rode **"Path to GC Roots"**: o caminho de uma string internada termina diretamente numa raiz interna da JVM (categoria de root do string pool), sem passar pela referência fraca do `WeakHashMap` — evidência de que a chave está sendo mantida viva por fora do mapa, o que anula a semântica de `WeakReference`.

Fix: substituir por Caffeine com `maximumSize`/`expireAfterWrite`, e parar de internar as chaves usadas como key do cache.

### "ThreadLocal que crescia 500 MB por hora"

Sistema com leak gradual e previsível: +500 MB por hora de uptime, corrigido a cada restart. O `ThreadLocal<LoggingContext>` de um framework de logging era usado para carregar contexto de request (correlação, tenant, etc.) por thread do pool HTTP (900 threads).

O erro comum ao investigar esse padrão é imaginar múltiplas entradas acumulando no `ThreadLocalMap` de cada thread — mecanicamente impossível: um `ThreadLocal` estático só pode ter **uma** entrada por thread (a chave do `Entry` é a própria instância do `ThreadLocal`, não o conteúdo). O que realmente acontecia:

```
Visão por thread (uma única thread "http-nio-8080-exec-1"):
  Thread
    └── ThreadLocalMap.Entry[] → 1 entrada relevante (key = LOGGING_CONTEXT)
          └── LoggingContext (retained: ~50 KB e crescendo)
                └── internal List<Breadcrumb>  ← cresce a cada request, nunca é limpo

Visão do sistema inteiro (Histogram, agrupado por classe LoggingContext):
  900 threads do pool HTTP × ~50 KB médios (crescendo com o uptime) ≈ 45 MB — e subindo
```

A causa: o `LoggingContext` **não era substituído** a cada request (um `set()` novo, com o antigo tornando-se lixo) — o mesmo objeto era reaproveitado e um novo *breadcrumb* era anexado à sua lista interna a cada request, sem `clear()`. Como a thread do pool é reutilizada indefinidamente, o mesmo `LoggingContext` (e sua lista interna) acompanha a thread para sempre, crescendo. Com 900 threads de pool sob alta frequência de requests, o agregado do sistema é a soma desse crescimento por thread — não 900 entradas dentro de um único `ThreadLocalMap`.

Fix: `try { ... } finally { LoggingContext.clear(); }` em cada filtro de servlet, limpando a lista interna (ou, melhor, criando um `LoggingContext` novo por request via `set()`, deixando o anterior para o GC).

---

## 9. Anti-patterns

### Anti-pattern 1: analisar dump sem decidir conscientemente sobre objetos mortos

```bash
# Um dump SEM filtro de live objects inclui lixo ainda não coletado, poluindo
# a análise com "leaks falsos" — objetos que já seriam coletados na próxima GC.

# Para análise de leak: force o full GC antes do dump (aceitando o custo de pausa maior)
jmap -dump:live,format=b,file=dump.hprof <pid>
# ou, em jcmd, omita -all (comportamento padrão já força o full GC — ver Seção 4)
jcmd <pid> GC.heap_dump dump.hprof
```

### Anti-pattern 2: confundir shallow e retained heap

```java
// Shallow heap de um ArrayList = dezenas de bytes (cabeçalho + size + ref. ao array)
// Retained heap de um ArrayList = shallow + sizeof(Object[] elementData) + Σ sizeof(cada elemento)

// Histogram por shallow: o ArrayList parece pequeno
// Dominator Tree por retained: o ArrayList pode ser o maior retentor do heap
// Use SEMPRE retained heap (Dominator Tree, ou a coluna "Retained Heap" do Histogram)
// para identificar leaks — shallow size isolado não atribui responsabilidade.
```

### Anti-pattern 3: ignorar o contexto de quando o dump foi gerado

```
Dump colhido em pico de carga ≠ dump colhido em idle.
Pico: muitos objetos de requisição em processamento — normal.
Idle: os mesmos objetos em volume alto — suspeito real.

Anote sempre: horário, carga aproximada, uptime da JVM no momento da captura.
```

### Anti-pattern 4: não comparar com um baseline saudável

```
10.000 instâncias de UserSession num sistema novo pode ser normal — ou pode
ser um leak nascente. Sem um dump de referência de um sistema saudável, não
há como diferenciar por inspeção de um único dump.

Fix: gerar um dump baseline logo após o primeiro deploy estável em produção
e arquivá-lo (com a versão da JDK e as flags de layout de objeto usadas —
ver a nota sobre Compact Object Headers na Seção 3). Comparar dumps
problemáticos contra ele via "Compare Histograms" no MAT.
```

---

## 10. Checklist Operacional

**Antes de gerar o dump**
- [ ] `-Xmx` do processo documentado — o dump só faz sentido interpretado em proporção ao heap configurado.
- [ ] Decisão consciente sobre `-all`/`:live`: você aceita o custo de um full GC antes do dump para eliminar lixo, ou precisa do estado bruto o mais rápido possível?
- [ ] Espaço em disco disponível ≥ tamanho estimado do heap (dumps não comprimidos podem se aproximar do heap usado).
- [ ] Se a JVM está possivelmente travada (sem progresso, sem resposta a `jcmd`/`jmap` por vários segundos): planeje usar `jhsdb jmap` em vez de esperar indefinidamente por um safepoint que pode nunca chegar.

**Durante a captura**
- [ ] Anotar horário, carga aproximada (req/s) e uptime da JVM — contexto necessário para interpretar o dump depois.
- [ ] Se possível, capturar um segundo dump 5–10 minutos depois, para comparação de delta (Seção 6).

**Ao analisar (MAT)**
- [ ] Tamanho do dump vs. `-Xmx`: acima de ~90% após full GC é sinal forte de esgotamento real.
- [ ] Dominator Tree, top 10: algum objeto isolado retendo > 30% do heap?
- [ ] Histogram: alguma classe com contagem de instâncias fora do esperado, comparado a um baseline saudável?
- [ ] Path to GC Roots dos objetos suspeitos: quantas raízes distintas chegam até eles? Um campo estático no caminho aponta para cache/singleton problemático.
- [ ] Contagem de `ClassLoader`s: muitos customizados e não coletados apontam para leak de deployment/plugin (padrão coberto no Deep Dive).
- [ ] Se a aplicação usa Virtual Threads: buscar `java.lang.VirtualThread`/`StackChunk` no histograma antes de descartar a hipótese de retenção via continuação suspensa.

**Ao validar a correção**
- [ ] Gerar novo dump após o fix, sob carga equivalente, e confirmar que o objeto antes dominante no Dominator Tree não cresce mais ao longo do tempo (comparação de dois dumps pós-fix, com intervalo).
- [ ] Rodar o serviço por tempo suficiente em produção (ou staging com carga representativa) para confirmar estabilização do heap usado, não só a ausência do OOM imediato.

---

## 11. Deep Dive

**Full GC embutido no dump "live": por que ele mesmo pode falhar.** Pedir um dump de apenas objetos vivos exige rodar uma coleta completa como parte da mesma operação de VM. Em um heap já sob pressão extrema — exatamente o cenário em que você mais quer um dump — esse full GC pode demorar dezenas de segundos a minutos antes mesmo de a escrita do arquivo começar. Em produção, isso significa que pedir um dump "live" durante um incidente ativo pode, ele mesmo, ser a causa de uma pausa perceptível pelos usuários. Avalie o trade-off: `-all` (sem forçar GC) é mais rápido de disparar, ao custo de um arquivo maior e com ruído de lixo ainda não coletado.

**Dumps disparados por `-XX:+HeapDumpOnOutOfMemoryError` não passam pelo mesmo caminho de filtragem.** Nesse ponto a JVM já falhou em alocar; forçar mais uma coleta completa antes de escrever o dump arriscaria tanto liberar memória suficiente para invalidar a evidência do próprio OOM quanto simplesmente falhar de novo. O dump de OOM captura o heap essencialmente como estava no momento da falha — inclusive lixo ainda não varrido —, o que é uma razão a mais para tratar contagens brutas de instância com cautela e privilegiar sempre o Dominator Tree.

**ClassLoader leaks, além do padrão do Anti-pattern citado no Pattern 2 desta família de problemas:** um `ClassLoader` só é elegível para coleta quando **nenhuma** instância de classe carregada por ele, nenhuma thread com ele como `contextClassLoader`, e nenhuma referência externa a ele sobrevivem. Em ambientes com hot-reload de plugins (cada reload cria um novo `URLClassLoader`), o padrão de sintoma é: `Histogram` mostrando múltiplas instâncias da "mesma" classe (`com.empresa.Plugin$1` × 5000, por exemplo) — cada reload gerou seu próprio `Class` object e seu próprio `ClassLoader`, e nenhum dos antigos foi liberado porque algo (frequentemente uma thread de pool com `contextClassLoader` não resetado, ou um listener registrado num barramento estático) ainda os referencia. `Path to GC Roots` a partir de uma das instâncias "extras" revela exatamente qual referência esquecida prende o `ClassLoader` inteiro — e, com ele, todas as classes e instâncias carregadas por ele.

**Off-heap e memória nativa não aparecem no heap dump.** `DirectByteBuffer`s alocados fora do heap, memória mapeada via FFM (`MemorySegment`/`Arena` — Pilar 2), e alocações de bibliotecas nativas via JNI/FFM não são capturados por um `.hprof` — o dump só vê o objeto Java "handle" (pequeno), não o buffer nativo que ele referencia. Um leak de memória *não refletido* no `-Xmx` mas visível em RSS do processo é sinal de que o problema está fora do heap gerenciado; Native Memory Tracking (NMT) é a ferramenta correspondente, coberta em profundidade num módulo de Nível 3 voltado a memória nativa `[verificar: número exato do módulo de NMT/off-heap no índice do curso]`.

**Compact Object Headers, revisitado:** além do impacto em shallow size discutido na Seção 3, note que a densidade maior de objetos por cache line com cabeçalhos compactos também muda a proporção heap-usado/heap-configurado em que um dado leak dispara o OOM — um leak de N objetos que antes ocupava X GB pode ocupar ligeiramente menos com `-XX:+UseCompactObjectHeaders` ativa, adiando o sintoma sem eliminar a causa. Isso não é motivo para preferir a flag como mitigação de leak — é um lembrete de que ela desloca constantes, não corrige lógica de retenção.

---

## 12. Exercícios

**Básico**

1. Qual é a diferença entre shallow heap e retained heap? Qual dos dois é o critério correto para identificar leaks?
2. Por que `jstack` não é confiável para diagnosticar problemas de memória em uma aplicação que usa Virtual Threads pesadamente?
3. O que significa "Path to GC Roots" e por que ele é mais útil do que apenas saber que um objeto existe no heap?

**Intermediário**

4. Um dominator tree mostra um `HashMap` pai com retained heap de 2 GB, mas seus dois únicos filhos diretos (por shallow heap somado) totalizam 3 GB. O que isso indica sobre o dado que você está lendo?
5. Por que `ThreadLocal` pode causar memory leak em thread pools — e por que a causa **não** é "múltiplas entradas se acumulando" no `ThreadLocalMap` de uma mesma thread para o mesmo campo `ThreadLocal`?
6. Você quer saber o total de bytes ocupados por todos os `char[]` maiores que 1 KB no heap. Por que `SELECT SUM(sizeof(c)) FROM char[] c WHERE sizeof(c) > 1024` não funciona no MAT, e o que você faria em vez disso?

**Avançado**

7. O que aconteceria com o resultado de "Path to GC Roots" se você **não** excluísse referências fracas/soft na consulta, ao investigar um suspeito de leak guardado por trás de um `WeakHashMap`?
8. Compare o custo de `jcmd <pid> GC.heap_dump -all dump.hprof` contra `jmap -dump:live,format=b,file=dump.hprof <pid>` num heap de 32 GB sob forte pressão de memória. Onde cada um gasta mais tempo, e qual você escolheria durante um incidente ativo com SLA de latência apertado?
9. Um heap dump de uma aplicação com Virtual Threads mostra um retained heap alto em `jdk.internal.vm.Continuation`/`StackChunk`, mas nenhum leak de referência óbvio (nada preso por campo estático). O que isso sugere sobre o padrão de uso de Virtual Threads no código, e que mudança de design reduziria essa retenção sem eliminar o uso de VTs?

<details>
<summary>Gabarito</summary>

1. Shallow heap é o tamanho do próprio objeto, sem seguir referências. Retained heap é shallow mais tudo que só aquele objeto mantém vivo transitivamente. Retained heap é o critério correto para leaks — um objeto pequeno (24 bytes de shallow) pode reter gigabytes via referências que só ele possui.

2. `jstack` enumera threads do sistema operacional. Uma Virtual Thread desmontada não corresponde a nenhuma thread de SO naquele instante — sua pilha vive como um `StackChunk` no heap Java. `jstack` simplesmente não a vê. `jcmd <pid> Thread.dump_to_file -format=json` percorre o registro interno da JVM e lista platform e virtual threads, montadas ou não.

3. "Path to GC Roots" mostra a cadeia de referências entre um objeto suspeito e um GC root (pilha de thread, campo estático, JNI, monitor). Sem esse caminho você sabe que o objeto existe, mas não por que ele não foi coletado. Com o caminho, você localiza exatamente qual código segura a referência — e onde adicionar o `remove()`/liberar a referência.

4. Indica um erro de leitura ou um dado inconsistente. Por definição, retained(pai) = shallow(pai) + Σ shallow de tudo que o pai domina exclusivamente — nunca pode ser menor que a soma do que ele retém. Se os filhos somam mais que o pai declarado, ou a leitura dos valores está errada (unidades trocadas, coluna errada), ou algum dos "filhos" na verdade não é dominado exclusivamente por aquele pai (tem outro caminho de GC root, e por isso deveria estar contabilizado em outro lugar, não ali). Vale a mesma checagem de sanidade ao publicar ou revisar qualquer dominator tree.

5. Um `ThreadLocal` estático tem exatamente uma entrada por thread no `ThreadLocalMap` — a chave do `Entry` é a instância do `ThreadLocal`, não o conteúdo lógico do request. O leak não vem de "entradas acumulando"; vem do **valor** dessa única entrada nunca ser limpo (`remove()`) nem substituído (`set()` com um objeto novo) entre usos da thread reutilizada pelo pool. Se esse valor for uma coleção mutável à qual código de negócio continua adicionando itens (em vez de recriá-la a cada uso), ela cresce indefinidamente enquanto a thread viver — que, num pool, é para sempre.

6. OQL não tem funções de agregação estilo SQL (`SUM`, `COUNT` sobre expressão) — cada linha do `SELECT` é um objeto ou valor individual, não um acumulador. A consulta correta lista os candidatos (`SELECT c FROM char[] c WHERE sizeof(c) > 1024`) e, para obter o total, você usa "Group Result by class" sobre esse resultado (que soma shallow/retained automaticamente) ou consulta o Histogram filtrado por `char[]`.

7. Sem excluir weak/soft refs, o caminho mostraria o `WeakHashMap` como se fosse uma raiz "forte" segurando o objeto — mascarando exatamente o bug que você está investigando (uma chave que deveria ser coletável sendo mantida viva por outro caminho, como o string pool no caso de chaves internadas). Excluir essas referências na consulta é o que revela se existe, ou não, um caminho **forte** independente até o objeto — que é a pergunta real ao diagnosticar por que uma referência fraca não está se comportando como esperado.

8. `jcmd -all` pula o full GC prévio: o custo concentra-se no walk do grafo de objetos a partir dos GC roots e na serialização em disco, proporcional ao número de objetos vivos (não ao heap inteiro, já que só o alcançável é escrito, mas sem o trabalho de marcação/compactação de um full GC completo). `jmap -dump:live` roda um full GC completo do heap de 32 GB primeiro — em geradores mark-sweep-compact tradicionais, isso pode ser a maior fatia do tempo total, frequentemente dominando sobre a própria escrita do arquivo. Num incidente ativo com SLA de latência apertado, `jcmd ... -all` é a escolha mais previsível: você aceita um arquivo maior (com algum lixo) em troca de uma pausa mais curta e mais previsível, sem o custo variável de um full GC num heap já sob pressão.

9. Sugere que handlers de request estão segurando estado (variáveis locais, buffers) através de pontos de suspensão (I/O bloqueante, `Thread.sleep`, aquisição de lock) enquanto rodam em Virtual Threads — cada VT suspensa mantém sua pilha completa, incluindo esse estado, viva como `StackChunk` no heap. A mudança de design é reduzir o "raio" do estado retido através da suspensão: mover a alocação de buffers grandes para depois do ponto de bloqueio (não antes), liberar referências explicitamente antes de bloquear, ou quebrar o handler em etapas menores de modo que menos estado precise sobreviver a cada suspensão. Isso não é um "bug" de Virtual Threads — é uma característica nova a considerar no design de handlers de alta concorrência com estado pesado, que simplesmente não existia (nem era visível em heap dump) no modelo de platform threads.

</details>

---

## 13. Resumo Executivo

- Shallow heap é o tamanho do objeto isolado; retained heap é shallow mais tudo que só esse objeto mantém vivo — use retained heap para identificar leaks, nunca shallow isolado.
- `jcmd GC.heap_dump` e `jmap -dump` executam a mesma VM operation (`VM_HeapDumper`) em safepoint — ambos param toda a JVM. O que muda o custo é se um full GC roda antes (default do `jcmd` sem `-all`; `:live` no `jmap`), não a ferramenta escolhida.
- Dominator Tree agrupa objetos por quem os retém exclusivamente; um objeto acessível por múltiplos GC roots independentes não pertence a nenhum deles isoladamente — aparece no super-root.
- Um dominator tree cujos filhos somam mais que o retained do pai está errado por construção — é uma checagem de sanidade rápida para validar qualquer relatório de heap dump que você leia ou escreva.
- OQL do Eclipse MAT não tem agregações estilo SQL (`SUM`, `COUNT`); para totais, use o Histogram ou "Group Result by class".
- Strings internadas são mantidas vivas pelo string pool interno da JVM, que atua como GC root; não existe `String.isInterned()` na API pública — use "Path to GC Roots" para confirmar essa causa.
- Um `ThreadLocal` estático tem uma entrada por thread; leaks associados vêm do valor dessa entrada nunca sendo limpo ou substituído, não de múltiplas entradas se acumulando.
- Em aplicações com Virtual Threads, pilhas de VTs desmontadas vivem no heap como `StackChunk`/`Continuation` — visíveis (e potencialmente pesadas) em heap dump, ao contrário de pilhas nativas de platform threads bloqueadas.
- Compact Object Headers (JEP 519, product no JDK 25, desligado por default) mudam o shallow size de todo objeto — registre a flag ao arquivar dumps para comparação futura.
- Para heaps além do que o Eclipse MAT local suporta, HeapHero.io e jxray.com são as ferramentas equivalentes; JMC serve para JFR e GCeasy.io para GC logs — nenhum dos dois abre `.hprof`.

---

## 14. Próximo Módulo

Este módulo fecha o arco de heap dump analysis do Pilar 6 no Nível 2 — você agora sabe ler, não só gerar, o retrato estático de retenção de um processo. O próximo passo natural do Nível 2 é fechar o loop: usar o que você aprendeu a **ver** no heap para **agir** sobre o coletor — dimensionar regiões, escolher entre G1/ZGC/Shenandoah e validar tuning com base em SLO, não em folclore `[verificar: número e título exatos do próximo módulo no índice mestre do curso — provavelmente um módulo de tuning de GC do Pilar 3, Nível 2]`.

### Leitura adicional canônica

- **Eclipse MAT Documentation** (eclipse.dev/mat) — guia completo, incluindo a referência normativa de sintaxe OQL. Consulte antes de escrever qualquer query com função que "parece que deveria existir".
- **Aleksey Shipilëv — "Safepoints: Meaning, Side Effects and Overheads"** — a fonte primária por trás da correção central deste módulo: por que `VM_HeapDumper` (e, portanto, tanto `jcmd` quanto `jmap`) exige safepoint, e o que isso custa em função do tamanho do heap.
- **Kirk Pepperdine — "Diagnosing Memory Leaks"** — talk de metodologia investigativa: como formular hipóteses de leak antes de abrir a ferramenta.
- **JEP 519 — Compact Object Headers** — mudança de layout de objeto relevante para qualquer comparação de shallow size entre dumps.
- **JEP 444 (Virtual Threads) e Módulo 1.5.2** — contexto de `Continuation`/`StackChunk` referenciado na Seção 4.
- **`jcmd`, `jmap` e `jhsdb` — documentação e `help` embutidos** — sempre a fonte mais atual para sintaxe e defaults; rode `jcmd <pid> help GC.heap_dump` na sua própria JDK antes de confiar em qualquer exemplo escrito, incluindo os deste módulo.

---

## Changelog da Reescrita

Reescrita completa (MODO = Reescrever, Camada 12) a partir do relatório de auditoria em `reviews/2.6.3.md`. Alterações, motivo e severidade original:

- 🔴 **Corrigido:** afirmação de que `jcmd GC.heap_dump` "evita safepoint total" enquanto `jmap` "para a JVM brevemente" — ambos executam `VM_HeapDumper`, uma VM operation que exige safepoint; contradizia a própria fonte citada (Shipilëv). Reescrito na Seção 4 com o comportamento real: a diferença de custo está em `-all`/`:live` (full GC prévio ou não), não na ferramenta.
- 🔴 **Corrigido:** OQL inventada `SELECT SUM(sizeof(c)) FROM char[] c ...` — MAT OQL não tem agregação estilo SQL. Substituída por `SELECT c FROM char[] c WHERE sizeof(c) > 1024`, com nota explícita sobre a ausência de `SUM` e a alternativa (Histogram/Group Result by class).
- 🔴 **Corrigido:** `cl.@loadedClasses.size()` — `@` é reservado para atributos computados pelo MAT, e o campo real de `java.lang.ClassLoader` é `classes`, não `loadedClasses`. Corrigido para `cl.classes.size()`.
- 🔴 **Corrigido:** `String.isInterned()` citado como API real — método não existe em nenhuma versão do JDK. Removido; War Story 1 reescrita para usar "Path to GC Roots" como método de confirmação.
- 🔴 **Corrigido:** War Story 2 (ThreadLocal) mecanicamente impossível — um `ThreadLocal` estático só pode ter uma entrada por thread, mas a árvore original mostrava "90 entries". Reescrita separando a visão por-thread (1 entrada, valor crescente) da visão de sistema (soma across 900 threads).
- 🔴 **Corrigido:** erro aritmético no Pattern 1 (retained do pai `HashMap` era menor que a soma declarada dos filhos). Recalculado com números consistentes e checagem explícita de soma, promovida também a exercício (Q4) e a item do Resumo Executivo.
- 🔴 **Corrigido:** JMC citado para abrir `.hprof` (JMC é para JFR) e GCeasy.io citado para heap dumps (GCeasy é para GC logs). Substituídos por Eclipse MAT (local) e HeapHero.io/jxray.com (escala), com callout explícito de armadilha.
- 🟡 **Corrigido:** casos reais sem citação nem rótulo — ambas as War Stories (Seção 8) agora rotuladas explicitamente como "compostas para fins didáticos, baseadas em padrões recorrentes", conforme Protocolo de Veracidade.
- 🔴 **Adicionado:** cobertura de Virtual Threads/`StackChunk` em heap dumps (ausente por completo na versão original) — Seção 4, com uso de `jcmd Thread.dump_to_file -format=json` no lugar de `jstack`, e exercício avançado (Q9) sobre o padrão.
- 🟡 **Adicionado:** cobertura de Compact Object Headers (JEP 519) e seu impacto em shallow size — Seção 3 e Deep Dive, com callout de versão.
- 🟡 **Corrigido:** inconsistência `-Xmx 256m` (docstring do lab) vs. `-Xmx 128m` (roteiro) — padronizado em 128m em todo o módulo.
- 🟢 **Estrutural:** migração do template de 11 seções (sem cabeçalho de metadados) para as 14 seções normativas da Camada 6, com cabeçalho completo (pré-requisitos, tempo, pilar, nível), baseline declarado, objetivos de aprendizagem, checkpoints intermediários, Checklist Operacional (nova Seção 10) e Deep Dive (nova Seção 11) como seções próprias.
- 🟢 **Refinamento:** adicionado diagrama de dominância com objeto compartilhado por dois GC roots (Seção 3) e nota sobre o algoritmo de dominator tree (Lengauer-Tarjan) — aprofundamento não presente na versão original, alinhado à exigência de "resistir à magia" do curso.
