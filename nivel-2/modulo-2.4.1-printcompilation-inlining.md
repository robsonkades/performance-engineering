# Módulo 2.4.1 — PrintCompilation e PrintInlining: Lendo o Output do JIT

> **Pré-requisitos:** [Módulo 1.4.1 — Como o JIT Funciona], [Módulo 1.4.2 — Inlining e Escape Analysis]
> **Tempo estimado:** 5 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

## Objetivos de aprendizagem

Ao final deste módulo você deve ser capaz de:

- Ler uma linha completa de `-XX:+PrintCompilation` — as **seis colunas**, incluindo a coluna de **tier**, que costuma ser omitida em material desatualizado.
- Explicar por que a coluna de tier está sempre presente sob tiered compilation (o default no baseline) e por que ela **desaparece por completo** com `-XX:-TieredCompilation` — reconectando com o Anti-pattern 2 do Módulo 1.4.1.
- Ler uma árvore de `-XX:+PrintInlining` e mapear cada decisão ao limite (`MaxInlineSize`, `FreqInlineSize`, `MaxInlineLevel`) ou condição (polimorfismo, exclusão) que a determinou — sem confundir qual dos dois limites está em jogo.
- Escolher a ferramenta certa por contexto: `-XX:+PrintCompilation` para visão geral em desenvolvimento, `-XX:+PrintInlining` para uma decisão específica, `-XX:+LogCompilation` + JITWatch para análise offline profunda, JFR para produção contínua de baixo overhead.
- Medir corretamente o efeito de uma decisão de inlining com **JMH** — nunca com `System.nanoTime()` em loop.
- Diagnosticar, com evidência e não suposição, por que um método "sumiu" da compilação ou por que uma cadeia de otimizações se rompeu.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Uma equipe responsável por um processador de JSON leu, em um post de blog, que "métodos menores são melhores para o JIT" e dividiu um método de 200 bytes de bytecode em cinco métodos menores, cada um com uma responsabilidade única. O código ficou mais legível. O throughput, medido depois com JMH, **não mudou de forma perceptível para quatro dos cinco métodos** — mas um deles se tornou visivelmente mais lento sob carga.

Antes da refatoração, `-XX:+PrintInlining` mostrava:

```
@ 42   com.myapp.JsonProcessor::processValue (200 bytes)   inline (hot)
```

O método inteiro, com 200 bytes de bytecode, estava sendo embutido porque estava abaixo do limite de 325 bytes (`FreqInlineSize`) e era chamado com frequência ("hot"). Depois da divisão em cinco métodos:

```
@ 42   com.myapp.JsonProcessor::processMainLogic (45 bytes)    inline (hot)
@  8     com.myapp.JsonProcessor::validateInput (30 bytes)     inline (hot)
@  15    com.myapp.JsonProcessor::parseNumber (52 bytes)       inline (hot)
@  31    com.myapp.JsonProcessor::parseString (68 bytes)       inline (hot)
@  45    com.myapp.JsonProcessor::formatOutput (428 bytes)     too large
```

Quatro dos cinco métodos foram embutidos normalmente — `validateInput`, com 30 bytes, está abaixo de `MaxInlineSize` (35 bytes) e seria embutido **mesmo se fosse frio**; os outros três, entre 45 e 68 bytes, estão dentro da faixa que exige apenas que o call site seja quente para caber em `FreqInlineSize` (325 bytes), e são. Apenas `formatOutput`, com 428 bytes — a parte que monta a `StringBuilder` de saída em um laço —, ultrapassa `FreqInlineSize`. Acima desse limite, **a hotness deixa de importar**: o método não é embutido, esteja ele quente ou frio.

O efeito não foi "a refatoração quebrou o inlining" de forma difusa — foi um único método, o maior dos cinco, que rompeu uma fronteira específica. E o custo dessa fronteira não é apenas a chamada não embutida: como visto no Módulo 1.4.2, um `too large` no caminho quente fecha a porta para a escape analysis atravessar aquele ponto, e qualquer objeto de contexto passado para `formatOutput` passa a ser alocado.

A correção não foi reverter a refatoração — os outros quatro métodos são mais legíveis e não custaram nada. Foi extrair do `formatOutput` a parte que não precisa estar no caminho comum (por exemplo, a inicialização da `StringBuilder` com capacidade calculada) e simplificar o laço, trazendo o corpo do método para abaixo de 325 bytes. É a mesma técnica do caso "A fronteira que não foi atravessada", do Módulo 1.4.2, Seção 8, vista aqui pela lente do PrintCompilation em vez da alocação.

### Por que isso importa

**Tabela 2.4.1-1 — O que degenera sem saber ler o output do JIT**

| Situação | Consequência |
|---|---|
| Refatoração "por legibilidade" sem medir | Um método específico rompe um limite de inlining, e a equipe não sabe qual nem por quê |
| Ler PrintCompilation sem a coluna de tier | Conclui-se que um método está "compilado" quando na verdade está preso em nível 1 ou 3 — comparando maçãs com laranjas |
| Confundir `MaxInlineSize` com `FreqInlineSize` | Aumenta-se a flag errada, ou conclui-se erradamente que um método deveria ter sido embutido |
| Medir o efeito de inlining com `System.nanoTime()` | O resultado mistura interpretador, C1 e C2 na mesma amostra — a mesma armadilha do Módulo 1.4.1, Anti-pattern 1 |
| `-XX:+LogCompilation` esquecido ligado em produção | Overhead de I/O síncrono por compilação, distorcendo exatamente a latência que se queria entender |

### Sintomas comuns

- Um método específico do caminho quente que "ficou mais lento" depois de uma refatoração aparentemente inócua.
- `-XX:+PrintInlining` mostrando `too large` para um método que "não parece tão grande" — porque bytecode não é a mesma coisa que linhas de código-fonte.
- Confusão entre "este método está compilado" (aparece em qualquer nível) e "este método está otimizado" (nível 4).
- Scripts de grep sobre o log de compilação que não retornam nada — porque o padrão foi escrito para um formato que nunca existiu.

---

## 2. Fundamentos Conceituais

### Quatro ferramentas, quatro perguntas diferentes

O ponto de partida deste módulo é não tratar "ver o que o JIT está fazendo" como uma única atividade. São perguntas diferentes, com ferramentas diferentes:

**Tabela 2.4.1-2 — Qual ferramenta responde qual pergunta**

| Pergunta | Ferramenta | Granularidade |
|---|---|---|
| "Quando e em que nível cada método foi compilado?" | `-XX:+PrintCompilation` | Um evento por compilação, ao longo do tempo |
| "Por que esta chamada específica não foi embutida?" | `-XX:+PrintInlining` (requer `-XX:+UnlockDiagnosticVMOptions`) | Árvore de decisões de uma compilação específica |
| "Quero reconstruir tudo isso offline, com bytecode e assembly lado a lado" | `-XX:+LogCompilation` + JITWatch | Log XML completo, ferramenta de visualização |
| "Quero isso em produção, com overhead mínimo, continuamente" | JFR (`jdk.Compilation`, `jdk.CompilationFailure`) | Eventos amostrados/estruturados, consumíveis por streaming |

O erro mais comum não é usar a ferramenta errada — é não saber que a pergunta muda a ferramenta, e tentar extrair de `PrintCompilation` uma resposta que só `PrintInlining` tem, ou vice-versa. `PrintCompilation` diz **que** `formatOutput` foi compilado e em que nível; não diz nada sobre o que aconteceu com as chamadas dentro dele. Essa é a diferença de granularidade que organiza o módulo inteiro.

### "Compilado" não é "otimizado"

Um método pode aparecer em `PrintCompilation` em nível 1 (C1 sem profiling) e nunca sair de lá — e isso é o comportamento correto para métodos triviais, como o Módulo 1.4.1 estabeleceu. "Este método está compilado" é uma afirmação quase vazia: todo método executado o suficiente para sair do interpretador está "compilado" em algum nível. A pergunta que importa é **em qual nível**, e só a coluna de tier responde a ela — o que já indica por que essa coluna não pode faltar na leitura do log.

### "Inlineado" não é binário por método — é por call site

Um método pode ser embutido em um call site e não em outro. `PrintInlining` não descreve o método `formatOutput` de forma absoluta; descreve a decisão **naquele ponto específico da árvore de compilação de um método caller**. O mesmo `formatOutput`, se chamado de outro lugar com um perfil de tipos diferente ou tamanho de bytecode diferente após outra versão, pode ter uma decisão diferente. Tratar "foi embutido" como propriedade do método, e não do par (caller, call site), é a origem de boa parte da confusão ao ler esse output.

> **Checkpoint:** antes de seguir para a Seção 3, você consegue explicar por que uma linha de `PrintCompilation` sozinha nunca informa se as chamadas dentro daquele método foram embutidas? Se a resposta não estiver clara, releia a Tabela 2.4.1-2.

---

## 3. Base Teórica

### 3.1 As seis colunas de `-XX:+PrintCompilation`

Este é o ponto conceitual central do módulo. Sob **tiered compilation — o default no baseline e desde o JDK 8** —, toda linha de `PrintCompilation` tem seis campos, nesta ordem:

```
timestamp   compile_id   flags   tier   Classe::método (bytes)   [status adicional]
```

**Tabela 2.4.1-3 — As seis colunas**

| # | Coluna | Significado |
|---|---|---|
| 1 | `timestamp` | Milissegundos desde o início da JVM |
| 2 | `compile_id` | ID sequencial da tarefa de compilação |
| 3 | `flags` | Zero ou mais caracteres de atributo (Tabela 2.4.1-4); **em branco quando nenhum se aplica** — mas a coluna existe |
| 4 | `tier` | Nível de compilação, **1 a 4** (Módulo 1.4.1, Tabela 1.4.1-2) |
| 5 | `Classe::método (bytes)` | Método compilado e seu tamanho em bytes de bytecode; `@ N` antes do tamanho indica OSR, com `N` sendo o offset de entrada |
| 6 | status adicional | Presente só quando aplicável: `made not entrant`, `made zombie` |

Exemplo mínimo, como aparece de fato na saída (o exemplo do relatório de auditoria que motivou esta reescrita):

```
    81    68        3   Main::calculate (9 bytes)
```

Lendo coluna a coluna: timestamp `81`, compile ID `68`, flags em branco (nenhum atributo se aplica), **tier `3`** — C1 com profiling completo —, método `Main::calculate`, 9 bytes de bytecode. E, se esse método for invalidado depois:

```
    81    68        3   Main::calculate (9 bytes)
   103    71        4   Main::calculate (9 bytes)
   104    68            Main::calculate (9 bytes)   made not entrant
```

A compilação 68 (nível 3) foi seguida por uma recompilação mais otimizada (compilação 71, nível 4) — o caminho normal `0→3→4` do Módulo 1.4.1 —, e a versão de nível 3 foi marcada `made not entrant`: threads que já estavam executando o código antigo terminam nele, mas nenhuma invocação nova entra ali.

**Tabela 2.4.1-4 — Caracteres de flag**

| Flag | Significado |
|---|---|
| (em branco) | Nenhum atributo especial |
| `%` | OSR — a entrada é no meio do método, não no início |
| `s` | Método `synchronized` |
| `!` | Método tem tratador de exceção (`try`/`catch`) |
| `b` | Compilação bloqueante (síncrona) — incomum fora do startup ou de `-Xbatch` |
| `n` | Wrapper de método nativo (JNI) |

Um exemplo combinando várias colunas não vazias:

```
   456   312     b    4   com.myapp.Service::process (145 bytes)
   457   313          4   java.util.HashMap::get (56 bytes)
   458   311     n    1   java.lang.System::arraycopy (0 bytes)
   460   315   % !    4   com.myapp.HotLoop::compute @ 42 (200 bytes)
   475   316          3   com.myapp.HotLoop::compute (200 bytes)   made zombie
```

A última linha introduz um segundo status, distinto de `made not entrant`: **`made zombie`** significa que o código não apenas deixou de aceitar novas invocações, como **não tem mais nenhuma ativação viva na pilha de nenhuma thread** — está pronto para ser varrido do Code Cache pelo sweeper (Módulo 1.4.1, Seção 4; aprofundado no Módulo 2.4.3). Todo `made zombie` foi `made not entrant` antes; nem todo `made not entrant` chega a `made zombie` rapidamente, se alguma thread demorar a sair do código antigo.

> **Armadilha:** é comum ver material didático desenhar o formato como `timestamp / compile_id / flags / Classe::método (bytes)`, **sem a coluna de tier** — como se o nível de compilação fosse uma informação opcional que às vezes aparece dentro das flags. Não é. Sob tiered compilation, **a coluna de tier está presente em toda linha**, entre as flags e o nome do método. Um material que a omite ensina o leitor a interpretar tier 3 como "flag ausente" e tier 4 como "flag `4`" — o que é uma leitura estruturalmente errada da mesma informação, não uma simplificação inofensiva.

> **Específico de versão:** a coluna de tier só existe **porque** tiered compilation está ativa. Com `-XX:-TieredCompilation` — que, como o Módulo 1.4.1 estabeleceu, não desliga a compilação, apenas remove os níveis intermediários e manda tudo direto ao C2 —, `PrintCompilation` **não imprime coluna de tier alguma**: as linhas voltam a ter só timestamp, compile_id, flags e método. Isso não é uma segunda forma de ler a mesma coluna; é a ausência estrutural dela, porque não há mais "nível" a reportar — só C2. Reconhecer isso evita o erro simétrico ao da armadilha anterior: esperar uma coluna de tier que não vai aparecer porque o modo de compilação mudou.

### 3.2 O modelo de três faixas do inlining

**Tabela 2.4.1-5 — Limites de inlining do C2 (defaults confirmados no OpenJDK 25)**

| Faixa de tamanho (bytecode) | Condição para embutir | Flag do limite |
|---|---|---|
| ≤ 35 bytes | **Incondicional** — embutido mesmo se o call site nunca foi quente | `-XX:MaxInlineSize` |
| 36–325 bytes | Embutido **somente se o call site é quente** (frequência de invocação/backedge acima do limiar de profiling) | `-XX:FreqInlineSize` |
| > 325 bytes | **Nunca embutido** no caminho normal, quente ou não | — (teto de `FreqInlineSize`) |

O ponto que frequentemente escapa: a hotness **só decide alguma coisa na faixa do meio**. Abaixo de 35 bytes, ela é irrelevante — o método é embutido de qualquer forma. Acima de 325 bytes, ela também é irrelevante — nada o salva. É exatamente essa faixa do meio, mal compreendida, que produzia a inconsistência do exemplo da Seção 1 em versões anteriores deste material: atribuir uma falha de inlining a `MaxInlineSize` para um método hot de 67–71 bytes nunca poderia ter acontecido, porque um método hot naquela faixa é avaliado contra `FreqInlineSize` (325), não contra `MaxInlineSize` (35) — e 67–71 está confortavelmente abaixo dos dois limites relevantes que se aplicariam a ele.

Além do tamanho, dois outros fatores decidem, independentemente da faixa:

- **Grau de polimorfismo do call site** (Módulo 1.4.1, Seção 11): monomórfico e bimórfico ainda permitem inlining; megamórfico (3+ tipos) **impede o inlining por completo**, qualquer que seja o tamanho do callee.
- **Profundidade de aninhamento** (`-XX:MaxInlineLevel`): uma cadeia de inlining muito profunda para de se expandir, mesmo que cada método individual esteja dentro dos limites de tamanho.

`[verificar: o default de MaxInlineLevel no JDK 25 — o valor mudou entre releases. Confirme com java -XX:+PrintFlagsFinal -version | grep MaxInlineLevel antes de raciocinar sobre profundidade.]`

**Figura 2.4.1-1 — Árvore de decisão de inlining**

```mermaid
flowchart TD
    A[Call site candidato] --> B{Call site resolvido?<br/>mono ou bimórfico}
    B -- não, megamórfico --> Z[NÃO embutido<br/>dispatch por tabela]
    B -- sim --> C{Tamanho do bytecode do callee}
    C -- "menor ou igual a 35 bytes<br/>MaxInlineSize" --> D{Profundidade OK?<br/>MaxInlineLevel}
    C -- "36 a 325 bytes<br/>ate FreqInlineSize" --> E{Call site esta quente?}
    E -- sim --> D
    E -- nao --> Z
    C -- "maior que 325 bytes<br/>acima de FreqInlineSize" --> Z
    D -- sim --> Z
    D -- nao --> G[Embutido:<br/>nos inseridos no grafo do caller]
```

O diagrama torna visível o que a prosa esconde: **hotness só é consultada em um dos três ramos de tamanho**, e mesmo passando por tamanho e hotness, a profundidade de aninhamento ainda pode barrar o inlining. São três portas independentes, não uma escala única de "quão inlineável" um método é.

> **Checkpoint:** usando a Figura 2.4.1-1, decida: um método de 40 bytes, chamado em um call site megamórfico com 4 tipos concretos, que está sendo invocado milhões de vezes por segundo — é embutido? (Resposta: não. O megamorfismo barra antes mesmo de o tamanho ser avaliado — a ordem dos ramos importa.)

---

## 4. Funcionamento na JVM

### Como a linha de `PrintCompilation` é montada

A tabela impressa por `PrintCompilation` não é um log de aplicação formatado por conveniência — é a projeção direta de campos que o `CompileBroker` já mantém para cada `CompileTask`: o timestamp de quando a tarefa foi processada, o ID sequencial atribuído na submissão, os atributos do método (`synchronized`, presença de exception handler, se é wrapper nativo) obtidos do `Method`, o nível vindo da própria política de compilação em camadas (`CompilationPolicy`, o mesmo mecanismo que decide as transições do Módulo 1.4.1, Seção 4), e o tamanho de bytecode do `ConstMethod`. É por isso que a coluna de tier não pode ser opcional: ela é literalmente o campo que registra qual compilador gerou aquele código, e o `CompileTask` sempre sabe disso quando tiered está ativo.

### Por que a árvore de inlining aparece "dentro" de um evento de compilação

`PrintInlining` não gera eventos próprios e independentes na linha do tempo. A árvore impressa está amarrada à compilação de um método **raiz** — o método que efetivamente se tornará um `nmethod` autônomo. Cada chamada que o C2 decide embutir insere os nós do callee diretamente no grafo do caller (o Sea of Nodes do Módulo 1.4.2, Seção 4); esse callee **não gera uma entrada própria em `PrintCompilation`** para aquele caminho, porque ele nunca existiu como uma unidade de compilação separada ali — foi absorvido antes de o C2 terminar.

Isso explica um comportamento que confunde quem só olha `PrintCompilation`: um método pequeno e extremamente quente pode **nunca aparecer sozinho** na tabela, porque toda vez que é chamado do único call site relevante, ele é embutido no caller. Ele só ganharia uma linha própria se também fosse chamado de outro lugar onde não é embutido (call site frio, ou onde o caller já atingiu `MaxInlineLevel`), ou se for grande demais para ser embutido em qualquer call site.

### O que acontece quando o modo de compilação muda

Reforçando a Seção 3: quando `-XX:-TieredCompilation` está ativo, todo método compilado passa a ir direto ao C2, e o `CompileTask` correspondente não carrega mais um "nível" no sentido de tiered — só existe um compilador possível. A coluna desaparece porque a informação que ela reportava deixou de existir, não porque foi ocultada. É a mesma distinção de camada que o Módulo 1.4.1 fez entre "sem tiered" e "sem compilação": aqui ela se manifesta como a diferença entre "sem coluna de tier" (ainda compilado, só que sem níveis) e "sem nenhuma linha de PrintCompilation para este método" (nunca compilado, ainda interpretado — o que só ocorreria com `-Xint`).

### Falhas de compilação

Nem toda tentativa de compilação termina em um `nmethod`. O C2 pode desistir de um método por bytecode que ele não sabe compilar com segurança, por estouro de um limite interno de complexidade, ou por erro de implementação do próprio compilador. Esse evento é distinto de "não foi inlineado" (que é uma decisão sobre uma chamada) e de "made not entrant" (que é a invalidação de um código já gerado): é a compilação do método **inteiro** que não produziu resultado algum, e o método permanece no nível anterior (tipicamente interpretado, ou preso em C1). É o assunto da Seção 5.

---

## 5. Ferramentas e Instrumentação

### 5.1 `-XX:+PrintCompilation`

```bash
java -XX:+PrintCompilation -jar app.jar
```

Um flag de produto comum, sem necessidade de desbloquear opções diagnósticas. **Não faz parte do logging unificado** (`-Xlog`) — ao contrário de GC (Módulo 1.3.2), a tabela de compilação nunca foi migrada para lá, e não existe uma tag `-Xlog:jit*` ou `-Xlog:compilation*` que produza esta saída.

> **Armadilha:** buscar por algo como `-Xlog:jit+compilation=debug` é procurar uma tag que não existe no conjunto de tags do logging unificado do HotSpot. O comando não falha ruidosamente — na melhor das hipóteses a JVM rejeita a tag na inicialização e recusa a subir (o que ao menos avisa); na pior, se o comando for montado por script sem checar o código de saída, a ausência de log é silenciosamente confundida com "nada para reportar". É o mesmo padrão do item 27 da Lista de Caça ao Folclore: comando plausível, campo/tag inexistente, saída vazia interpretada como normalidade.

Para filtrar o volume:

```bash
java -XX:+PrintCompilation -jar app.jar 2>&1 | grep "com.myapp"

# Apenas nível 4 (C2 pleno) — a coluna de tier é o 4º campo, não o 3º:
java -XX:+PrintCompilation -jar app.jar 2>&1 | awk '$4 == 4 && /com.myapp/'

# Deoptimizações:
java -XX:+PrintCompilation -jar app.jar 2>&1 | grep -E "made not entrant|made zombie"
```

> **Insight:** o filtro por nível com `grep -v " [123] "` (comum em material antigo) depende da posição exata do campo e quebra silenciosamente se qualquer coluna anterior mudar de largura — por exemplo, um `compile_id` de 5 dígitos. `awk` referenciando a coluna pelo índice (`$4`) é mais robusto, mas só funciona se você souber que a coluna de flags está sempre presente como campo próprio (mesmo em branco ela ocupa uma posição — o que só é verdade quando algum flag é impresso; em branco puro ela não gera um token separado). Na prática, para scripts de produção, prefira extrair pelo formato com uma expressão regular ancorada, e **sempre valide contra uma saída real antes de confiar no script** — a lição do item 27 da Lista de Caça ao Folclore.

### 5.2 `-XX:+PrintInlining`

Diagnóstico, requer desbloqueio explícito:

```bash
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining \
     -jar app.jar 2>&1 | grep -A 20 "YourClass::yourMethod"
```

Saída, para o método `Calculator::compute`:

```
316   4   com.myapp.Calculator::compute (78 bytes)
                @ 5   java.lang.Math::abs (8 bytes)              inline (hot)
                @ 15  com.myapp.Utils::normalize (45 bytes)      inline (hot)
                @ 28  com.myapp.BigHelper::doHeavyWork (156 bytes)   too large
                @ 45  com.myapp.Utils::format (28 bytes)         inline (hot)
                @ 61  java.lang.String::valueOf (5 bytes)        inline (hot)
```

**Tabela 2.4.1-6 — Categorias de não-inlining e onde investigar**

| Categoria | Causa | O que fazer |
|---|---|---|
| Tamanho acima de `FreqInlineSize`, hot | Bytecode > 325 bytes | Extrair do caminho comum a parte rara; ver Seção 1 |
| Tamanho acima de `MaxInlineSize`, frio | Bytecode entre 36–325, call site não é quente ainda | Aguardar warmup, ou verificar se o caminho é realmente executado |
| Nunca executado | Path frio, sem profile | Normal — não é um problema a corrigir |
| Call site megamórfico | 3+ tipos concretos observados | Reduzir polimorfismo, ou aceitar o custo conscientemente |
| Profundidade excedida | `MaxInlineLevel` atingido em uma cadeia | Raramente vale a pena mexer — geralmente sintoma de outra coisa |
| Método excluído | `@DontInline`, `CompilerOracle`/`Compiler.directives_add`, ou não compilável | Conferir anotações e diretivas ativas |

> **Armadilha:** os textos exatos que o C2 imprime para "tamanho excedido" **não distinguem literalmente** qual dos dois limites (`MaxInlineSize` ou `FreqInlineSize`) foi violado — a mensagem tende a ser genérica (algo como `too large`), e a redação precisa pode variar entre builds. Descobrir qual limite se aplica é trabalho seu: meça o bytecode do callee (`javap -c`, ou o próprio número entre parênteses na saída) e cruze com o fato de o call site estar ou não quente. Não escreva um `grep` esperando encontrar o nome do limite por extenso na linha — é o mesmo erro do item 27: o texto plausível pode não existir naquela forma.

### 5.3 `-XX:+LogCompilation` e JITWatch

Para análise offline detalhada — bytecode, árvore de inlining e (em módulos avançados, com `hsdis`) assembly, lado a lado:

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation \
     -XX:LogFile=/tmp/jit.log \
     -jar app.jar
```

O arquivo resultante mistura texto e XML e é consumido pelo **JITWatch**, que reconstrói a árvore de inlining, o histórico de compilação por método e o bytecode anotado. É a ferramenta certa para responder "por que exatamente este método não foi embutido", quando `PrintInlining` sozinho não é suficiente.

> **Armadilha:** `LogCompilation` tem overhead sensivelmente maior que `PrintCompilation` (I/O síncrono, granularidade muito mais fina) e é uma ferramenta de **sessão de diagnóstico**, nunca de produção contínua — ver Anti-pattern 5.

### 5.4 JFR: eventos de compilação para produção

```bash
jcmd <PID> JFR.start duration=60s filename=jit.jfr settings=profile

jfr print --events jdk.Compilation jit.jfr           # cada compilação concluída
jfr print --events jdk.CompilationFailure jit.jfr     # falhas de compilação
jfr print --events jdk.CompilerStatistics jit.jfr     # agregado do subsistema
jfr print --events jdk.Deoptimization jit.jfr         # invalidações (Módulo 1.4.1 / 2.4.2)
jfr print --events jdk.CodeCacheFull jit.jfr          # esgotamento do Code Cache
```

> **Armadilha:** o evento correto para falhas de compilação é **`jdk.CompilationFailure`**. Um nome plausível e frequentemente reproduzido incorretamente é `jdk.CompilerFailure` — que **não existe** em nenhuma versão. É exatamente o padrão do item 19 da Lista de Caça ao Folclore: o nome soa certo porque seria um nome razoável de se escolher, e por isso escapa de revisões superficiais. Antes de citar qualquer nome de evento JFR, confira contra `jfr print --events help` no seu runtime, ou contra a JFR Event Collection do OpenJDK.

```bash
# Confirmar o nome exato do evento no seu runtime, antes de usá-lo em qualquer script:
jfr summary jit.jfr | grep -i compil
```

`PrintInlining` **não tem equivalente em JFR** — decisões de inlining por call site não são expostas como evento estruturado no baseline; para esse nível de detalhe, a ferramenta é `PrintInlining` ou `LogCompilation`, ambas de sessão, não de monitoramento contínuo.

```java
// Analisar eventos de compilação via API de streaming/leitura de JFR:
try (RecordingFile rf = new RecordingFile(Path.of("jit.jfr"))) {
    rf.readAllEvents().stream()
        .filter(e -> e.getEventType().getName().equals("jdk.Compilation"))
        .sorted(Comparator.comparingLong(e -> e.getDuration().toMillis()))
        .limit(20)
        .forEach(e -> System.out.printf("%-60s  %dms%n",
            e.getString("method.type.name") + "::" + e.getString("method.name"),
            e.getDuration().toMillis()));
}
```

### 5.5 Diretivas de compilador para diagnóstico cirúrgico

Ligar `PrintInlining` globalmente é ruidoso. Uma alternativa mais cirúrgica:

```bash
jcmd <PID> Compiler.directives_add directives.json
```

```json
[
  {
    "match": "com/myapp/Service.process(*)",
    "c2": {
      "PrintInlining": true
    }
  }
]
```

Isso ativa `PrintInlining` **apenas** para o método casado pelo padrão, sem o custo e o ruído de habilitá-lo para toda a JVM. `jcmd <PID> Compiler.directives_clear` remove as diretivas ativas.

### 5.6 Inventário rápido de outros comandos

```bash
jstat -compiler <pid>
# Compiled Failed Invalid   Time   FailedType FailedMethod
#     3421      0       0  42.31          0

jcmd <pid> Compiler.queue       # fila de compilação em andamento
jcmd <pid> Compiler.codecache   # ocupação do Code Cache por segmento (Módulo 1.4.1)
```

---

## 6. Metodologia Prática

### Verificando se um método chegou ao nível esperado

```
Método suspeito de não estar otimizado
│
├── 1. Aparece em PrintCompilation com tier 4?
│      não → ainda aquecendo (Módulo 1.4.1) ou preso em nível 1 (trivial, correto)
│
├── 2. Aparece, some, e reaparece com "made not entrant" recorrente?
│      sim → deoptimização em loop — ver Módulo 2.4.2
│
├── 3. Nunca aparece, em nenhum nível?
│      Compiler.queue mostra fila persistente? → possível esgotamento de threads de compilação
│      CodeCacheFull no JFR? → JIT desligado (Módulo 1.4.1)
│      jdk.CompilationFailure presente para esse método? → o C2 desistiu — ver Seção 8, Caso 1
│
└── 4. Está em tier 4, mas o caminho quente ainda é lento?
       O problema não é nível de compilação — é inlining dentro do método.
       Vá para PrintInlining.
```

### Verificando por que uma chamada específica não foi embutida

```
PrintInlining mostra "too large" ou similar para uma chamada quente
│
├── 1. Calcule o bytecode real do callee: javap -c, ou o número já impresso
│      ≤ 35 bytes  → não deveria falhar por tamanho; investigue polimorfismo/profundidade
│      36–325 bytes → só falha se NÃO estiver quente — confirme com profiling
│      > 325 bytes  → falha por tamanho é esperada, quente ou não
│
├── 2. O call site é polimórfico? (Módulo 1.4.1, Tabela 1.4.1-6)
│      3+ tipos → megamórfico, inlining não ocorre, tamanho é irrelevante
│
└── 3. Refatore o caminho comum para caber, meça de novo com PrintInlining
       antes de aumentar qualquer flag globalmente (próxima subseção).
```

### Quando (não) mexer nos limites

**Tabela 2.4.1-7 — Opções, em ordem de preferência**

| Opção | Efeito | Quando usar |
|---|---|---|
| Refatorar o método para caber no limite | Resolve na origem, sem efeito colateral | Preferida na quase totalidade dos casos |
| `@CompilerControl(Mode.INLINE)` (JMH) / diretiva `Inline` (produção) | Força a tentativa de inlining para um método específico | Isolar um call site em benchmark; raro em produção |
| Aumentar `-XX:FreqInlineSize` globalmente | Afeta **todo** o processo | Só com medição antes/depois — ver Armadilha abaixo |
| Aumentar `-XX:MaxInlineSize` globalmente | Afeta **todo** o processo, inclusive métodos frios | Raramente justificável |

> **Armadilha:** aumentar `FreqInlineSize`/`MaxInlineSize` globalmente para resolver um método específico é uma correção não localizada — o novo limite vale para toda chamada no processo, não só a que você queria consertar. O efeito colateral é o mesmo do Módulo 1.4.1: métodos maiores embutidos incham o código gerado, o que pode piorar a localidade do cache de instrução (I-cache) e, paradoxalmente, reduzir o throughput agregado mesmo tendo "corrigido" o método-alvo. Meça o processo inteiro, não só o método, antes e depois.

### O limiar que muda sob tiered compilation

Um erro recorrente é prescrever `-XX:CompileThreshold` como o controle de "quando compilar". Esse flag só é honrado quando `-XX:-TieredCompilation` está ativo. Sob tiered — o default no baseline —, os limiares reais são por nível (`Tier3InvocationThreshold`, `Tier4InvocationThreshold`, e variantes de contagem de backedge para OSR), e mexer em `CompileThreshold` **não tem efeito algum** sob o modo default: a flag é aceita silenciosamente e ignorada. É o mesmo padrão do item 25 da Lista de Caça ao Folclore — uma flag que existe, é aceita, e não faz nada no seu contexto atual, dando a falsa sensação de ter agido.

```bash
java -XX:+PrintFlagsFinal -version | grep -E "Tier[0-9](Invocation|Compile)Threshold|CompileThreshold"
```

`[verificar: os valores numéricos de Tier3InvocationThreshold/Tier4InvocationThreshold no JDK 25 mudam entre releases — confirme sempre com o comando acima antes de raciocinar sobre "quantas invocações até compilar".]`

---

## 7. Hands-on / Laboratório

### Objetivo

Observar as seis colunas de `PrintCompilation` em código real, provocar deliberadamente uma falha de inlining por tamanho, e **medir corretamente** o custo dessa falha com JMH — não com cronômetro manual.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos
RAM:      mínimo 2 GB disponíveis
Tempo:    ~10 min de execução + 60 min de análise
```

Reaproveite o projeto de laboratório do Módulo 1.1.1 (`pom.xml`, `Dockerfile`, JMH já configurados).

### Parte 1 — Lendo as seis colunas ao vivo

**Listing 2.4.1-1 — `src/main/java/lab/CompilationColumns.java`**

```java
package lab;

public class CompilationColumns {

    // Trivial: deve ficar preso em tier 1 (Módulo 1.4.1).
    static int getId(int x) {
        return x;
    }

    // Faixa intermediária: precisa ser hot para ser embutido em quem o chamar.
    static int medium(int x, int y) {
        if (x < 0) x = -x;
        if (y < 0) y = -y;
        return x + y;
    }

    // Acima de FreqInlineSize: não embutido, quente ou não.
    static String large(int x) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 10; i++) {
            sb.append("item").append(i).append('=').append(x * i).append(';');
        }
        return sb.toString();
    }

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        int sum = 0;
        for (int i = 0; i < 100_000; i++) {
            sum += getId(i);
            sum += medium(i, i + 1);
            sum += large(i).length();
        }
        System.out.println("sum=" + sum);
    }
}
```

```bash
mvn clean package -q

java -XX:+PrintCompilation -cp target/benchmarks.jar lab.CompilationColumns \
  2>&1 | grep -E "CompilationColumns"
```

**O que procurar:**

1. `getId` deve aparecer em **tier 1** e nunca mudar — confirmação do Módulo 1.4.1.
2. `medium` deve progredir de tier 3 para tier 4.
3. `large` deve aparecer comprometido em algum tier, mas nunca aparece **dentro** da árvore de outro método via `PrintCompilation` — para ver se ele é ou não embutido em algum call site, é preciso `PrintInlining` (Parte 2).

### Parte 2 — Confirmando a decisão de inlining

```bash
java -XX:+PrintCompilation \
     -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining \
     -cp target/benchmarks.jar lab.CompilationColumns 2>&1 \
     | grep -A 5 "main"
```

Procure, na árvore do `main`, as três chamadas (`getId`, `medium`, `large`) e confirme a decisão de cada uma contra a Tabela 2.4.1-5.

### Parte 3 — Medindo com JMH, não com `nanoTime()`

Esta é a substituição direta da medição ad-hoc. Um `-XX:+CompilerControl` força deterministicamente a decisão de inlining de um dos dois métodos, permitindo uma comparação A/B limpa sem depender de o call site "acontecer" de ficar quente ou frio.

**Listing 2.4.1-2 — `src/main/java/lab/InliningCostBenchmark.java`**

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;

import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Thread)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(1)
public class InliningCostBenchmark {

    private int value = 41;

    /** 8 bytes de bytecode: abaixo de MaxInlineSize, embutido incondicionalmente. */
    static int small(int x) {
        return x * 2 + 1;
    }

    /**
     * Corpo equivalente ao "large()" da Parte 1: acima de FreqInlineSize.
     * @CompilerControl(DONT_INLINE) torna a decisão determinística — não
     * depende de o call site atingir ou não o limiar de hotness no fork.
     */
    @CompilerControl(CompilerControl.Mode.DONT_INLINE)
    static String forcedNotInlined(int x) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 10; i++) {
            sb.append("item").append(i).append('=').append(x * i).append(';');
        }
        return sb.toString();
    }

    /** Mesmo corpo de forcedNotInlined, mas sem a diretiva — deixa o C2 decidir. */
    static String naturalDecision(int x) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 10; i++) {
            sb.append("item").append(i).append('=').append(x * i).append(';');
        }
        return sb.toString();
    }

    @Benchmark
    public int callSmall() {
        return small(value);
    }

    @Benchmark
    public int callForcedNotInlined(Blackhole bh) {
        bh.consume(forcedNotInlined(value));
        return value;
    }

    @Benchmark
    public int callNaturalDecision(Blackhole bh) {
        bh.consume(naturalDecision(value));
        return value;
    }
}
```

```bash
java -jar target/benchmarks.jar InliningCostBenchmark \
     -rf json -rff /tmp/inlining.json

# Correlacionar com a decisão real do compilador:
java -XX:+PrintCompilation -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining \
     -jar target/benchmarks.jar InliningCostBenchmark -f 1 -wi 3 -i 1 2>&1 \
     | grep -E "small|forcedNotInlined|naturalDecision"
```

> **Armadilha (a que este laboratório substitui):** medir isso com `System.nanoTime()` em torno de uma única chamada, sem warmup controlado, mistura três regimes de execução na mesma amostra — interpretador, C1 com profiling, e C2 — exatamente o erro que o Módulo 1.4.1 já identificou para benchmarks em geral. O JMH resolve isso com iterações de warmup declaradas, forks isolados e a garantia de que a medição só começa depois de as iterações de warmup serem descontadas. `callNaturalDecision` e `callForcedNotInlined` devem convergir para números parecidos — a diretiva só torna a decisão **determinística**, ela não cria um cenário artificial diferente do que o C2 já faria sozinho para um método desse tamanho.

### Critério de sucesso

| Benchmark | ns/op | Observação esperada |
|---|---|---|
| `callSmall` | | O mais rápido dos três — chamada eliminada por inlining |
| `callForcedNotInlined` | | Paga o frame de chamada real |
| `callNaturalDecision` | | Deve ficar próximo de `callForcedNotInlined` — confirma que o C2, por conta própria, também não embutiria este corpo |

> **Medido:** os números são os que **você** vai obter — não estão pré-preenchidos. A forma esperada é: `callSmall` mais rápido, e os outros dois estatisticamente indistinguíveis entre si. Se `callNaturalDecision` for muito mais lento que `callForcedNotInlined`, o call site pode não ter atingido o limiar de hotness no seu ambiente — confirme com `PrintInlining` antes de interpretar a diferença como algo além disso.

> **Checkpoint:** se `callSmall` e `callNaturalDecision` derem números parecidos no seu ambiente, o que isso sugeriria sobre a decisão do C2 para `naturalDecision`? (Sugestão: confirme com `PrintInlining` antes de concluir — pode ser que o JIT ainda não tenha tomado a decisão esperada no seu fork, ou que o corpo do método tenha ficado, na prática, abaixo do limite após otimizações do próprio `javac`.)

### Exercícios de extensão

1. Reduza o laço de `forcedNotInlined`/`naturalDecision` de 10 para 3 iterações e recalcule o bytecode com `javap -c`. Em que faixa da Tabela 2.4.1-5 ele cai agora? A medição muda de forma?
2. Remova o `@CompilerControl(DONT_INLINE)` e rode em um fork com `-XX:FreqInlineSize=500`. O `PrintInlining` muda a decisão? O throughput muda?
3. Adicione um quarto benchmark que chama `small()` através de uma interface com três implementações alternadas (megamórfico). Compare com `callSmall`.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### Caso 1 — O método que "sumiu" da compilação

*Serviço de validação de pedidos, biblioteca de terceiros para anotações de validação.*

Uma equipe notou, via JFR, que um método aparecia consumindo cerca de 40% do tempo de CPU amostrado — mas `-XX:+PrintCompilation` não mostrava **nenhuma** linha para ele, em nenhum nível.

`jfr print --events jdk.CompilationFailure` confirmou: o C2 havia tentado compilar o método e desistido. O bytecode, depois de um agente Java instrumentar as anotações de validação em tempo de carregamento, incluía um bloco `try`/`catch` que interagia mal com uma estrutura de controle gerada por outra transformação do mesmo agente — o C2 não conseguia provar propriedades suficientes sobre o fluxo para compilar com segurança e abandonava a tentativa, deixando o método permanentemente interpretado.

**Diagnóstico adicional**, com `-XX:+PrintInlining` em outro método que chamava este:

```
@ 42  com.myapp.Service::process (450 bytes)   too large
```

O bytecode pós-instrumentação também havia crescido para 450 bytes — acima de `FreqInlineSize` mesmo que a compilação tivesse sucesso —, mas a causa raiz do consumo de CPU era mais grave que "não embutido": era **nunca compilado**, rodando permanentemente no interpretador.

**Correção:** isolar a lógica de validação instrumentada pelo agente em um método `separado`, chamado a partir de `process`, deixando o corpo principal livre da estrutura de controle problemática e abaixo de 150 bytes. Após a mudança, `process` voltou a aparecer em `PrintCompilation` progredindo normalmente até o nível 4.

**Lição metodológica:** "não aparece na compilação" e "não é embutido" são diagnósticos diferentes, e só `jdk.CompilationFailure` (ou `PrintCompilation` mostrando ausência total) distingue um do outro. Confundir os dois leva a mexer em `FreqInlineSize` quando o problema real é uma falha de compilação do método inteiro.

### Caso 2 — OSR mascarando o gargalo real

*Processamento em lote, laço principal de longa duração.*

Um job em lote era "rápido no início, lento no meio", sem explicação aparente em métricas de CPU ou GC. `PrintCompilation` revelou:

```
1234   789   %      4   com.myapp.Batch::process @ 156 (500 bytes)
```

O símbolo `%` confirmou OSR: o laço principal, um `while (hasNext())` sem retorno por centenas de milissegundos por invocação, nunca dava ao método a chance de retornar e acumular contagem de invocação — apenas o contador de backedge do laço acionava a compilação, com entrada no meio do bytecode (offset 156). Código gerado via OSR é válido e ainda assim mais lento que uma compilação normal, porque parte das otimizações que dependeriam de conhecer o estado completo do método desde a entrada não se aplicam da mesma forma quando a entrada é reconstituída no meio da execução.

**Correção:** reestruturar o laço para processar em lotes menores, com o método retornando e sendo reinvocado periodicamente, permitindo compilação normal (entrada no início do bytecode) em vez de depender de OSR.

**Lição metodológica:** o símbolo `%` na coluna de flags não é ruído — é o sintoma direto de um laço que não retorna. Tratá-lo como curiosidade do log, em vez de como pista de arquitetura de processamento, é perder o diagnóstico mais barato disponível.

### Caso 3 — `LogCompilation` esquecido em produção

*Plataforma de pagamentos, sessão de diagnóstico que virou configuração permanente.*

Durante uma investigação pontual, um engenheiro adicionou `-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation -XX:LogFile=/var/log/app/jit.log` à configuração de inicialização para depurar uma regressão específica. A regressão foi resolvida, mas a flag permaneceu no script de deploy usado por todas as instâncias seguintes.

Semanas depois, uma auditoria de latência de cauda encontrou p99.9 sistematicamente pior do que o esperado para a carga, sem relação óbvia com nenhuma mudança de código recente. O consumo de I/O em disco por instância estava anormalmente alto, e o log de compilação — nunca rotacionado, nunca analisado — havia crescido para gigabytes por dia.

`LogCompilation` gera muito mais volume que `PrintCompilation` (a árvore de inlining completa de cada compilação, em formato XML-ish) e grava de forma mais custosa. Sob carga de compilação intensa (deploys frequentes, JIT reaquecendo a cada rollout — Módulo 1.4.1), a escrita síncrona do log competia por I/O com o restante da aplicação, distorcendo exatamente a cauda de latência que a equipe tentava entender em outra investigação.

**Correção:** remover a flag do script de deploy; padronizar sessões de diagnóstico com `LogCompilation` como algo explicitamente temporário, habilitado por instância isolada e por tempo limitado, nunca herdado por template de configuração compartilhado.

**Lição metodológica:** ferramentas de sessão de diagnóstico (`PrintInlining`, `LogCompilation`) têm overhead proporcional ao volume que produzem, e esse overhead não aparece nas métricas óbvias (CPU, heap) — aparece em I/O e, por efeito colateral, em latência de cauda. É o Anti-pattern 5 desta seção, e a razão de a Seção 5.4 recomendar JFR para qualquer coisa que precise rodar continuamente.

---

## 9. Anti-patterns

### Anti-pattern 1 — Medir o efeito de inlining com `System.nanoTime()` em loop

```java
// ERRADO: mistura interpretador, C1 e C2 na mesma amostra
long start = System.nanoTime();
String r = large(x);
long elapsed = System.nanoTime() - start;
```

Sem warmup controlado e sem isolamento de fork, a amostra não diz a que regime de execução ela pertence. A Seção 7, Parte 3, é a substituição direta: JMH, com `@CompilerControl` quando a decisão de inlining precisa ser determinística para a comparação fazer sentido.

### Anti-pattern 2 — Ler `PrintCompilation` sem a coluna de tier

Tratar `s`/`!`/`b`/`n`/`%` e o número do nível como se fossem parte do mesmo campo de "flags" leva a conclusões erradas sobre em que estágio um método está. A tier é uma coluna própria (Seção 3.1); confundi-la com uma flag é o erro estrutural que motivou a reescrita deste módulo.

### Anti-pattern 3 — Assumir que "método pequeno" é sinônimo de "sempre embutido"

Abaixo de `MaxInlineSize` (35 bytes), o inlining é incondicional **em relação à hotness** — mas não incondicional em relação a tudo. As exceções reais não incluem "call site frio" (que não importa nessa faixa); incluem:

- Call site **megamórfico** (3+ tipos concretos) — o dispatch por tabela ocorre independentemente do tamanho do callee.
- Profundidade de aninhamento acima de `MaxInlineLevel`.
- Exclusão explícita (`@DontInline`, diretiva de compilador, `not compilable`).
- Classes do assinatura do método ainda não carregadas (`unloaded signature classes`).

Um método de 8 bytes em um call site megamórfico não é embutido — e isso não contradiz "métodos pequenos são embutidos incondicionalmente pela hotness"; apenas mostra que tamanho é uma entre várias portas independentes (Figura 2.4.1-1), não a única.

### Anti-pattern 4 — Prescrever `-XX:CompileThreshold` sob tiered compilation

Como discutido na Seção 6, esse flag só é honrado com `-XX:-TieredCompilation`. Sob o default do baseline, ele é aceito e ignorado — a mesma categoria do item 25 da Lista de Caça ao Folclore.

### Anti-pattern 5 — `PrintInlining`/`LogCompilation` em produção contínua

Ambos são ferramentas de sessão, com overhead proporcional ao volume de compilação. O Caso 3 da Seção 8 é o efeito real desse anti-pattern. Para monitoramento contínuo, use JFR (`jdk.Compilation`, `jdk.CompilationFailure`, `jdk.CompilerStatistics`), com overhead ordens de grandeza menor.

### Anti-pattern 6 — Confundir "compilado" com "otimizado"

Um método em tier 1 ou tier 3 está compilado e ainda assim muito distante do código que o tier 4 produziria. Buscar métodos hot presos abaixo do tier 4 é uma verificação legítima; assumir que "aparece em `PrintCompilation`" já significa "está rápido" não é.

### Anti-pattern 7 — Escrever `grep`/`awk` contra um formato de log não conferido

Um padrão de busca plausível (por nome de flag, por posição de coluna, por texto exato de motivo de não-inlining) pode simplesmente não casar com o formato real do seu build e retornar vazio sem erro. Antes de incorporar qualquer comando de extração a um script de diagnóstico permanente, rode-o contra uma saída real e confirme que o resultado não é vazio — a mesma exigência do item 27 da Lista de Caça ao Folclore, aplicada aqui ao output do compilador em vez de `/proc` ou `cgroup`.

---

## 10. Checklist Operacional

### Antes de investigar

- [ ] Você sabe qual das quatro perguntas da Tabela 2.4.1-2 está tentando responder — isso decide a ferramenta
- [ ] Confirmou que `TieredCompilation` está no default (`true`) antes de esperar uma coluna de tier
- [ ] Tem um método ou call site específico em mente — "ver o que o JIT está fazendo" sem alvo produz ruído

### Durante a leitura do log

- [ ] Identificou as seis colunas de cada linha de `PrintCompilation`, não cinco
- [ ] Não confundiu flags (`s`, `!`, `b`, `n`, `%`) com o número de tier
- [ ] Para uma falha de inlining: calculou o bytecode real do callee antes de decidir qual limite (`MaxInlineSize` ou `FreqInlineSize`) se aplica
- [ ] Verificou o grau de polimorfismo do call site antes de atribuir a falha só ao tamanho

### Ao medir

- [ ] A medição usa JMH, com warmup e forks — não `System.nanoTime()` em loop
- [ ] Se a comparação depende de uma decisão específica de inlining, ela foi tornada determinística com `@CompilerControl`
- [ ] O resultado foi correlacionado com `PrintInlining`/`PrintCompilation` da mesma execução, não assumido

### Ao validar uma correção

- [ ] Confirmou com `PrintInlining` que a chamada-alvo passou a ser embutida (ou que o método passou a compilar, se o problema era falha de compilação)
- [ ] Mediu o processo inteiro, não só o método corrigido, se a mudança envolveu aumentar um limite global
- [ ] Nenhuma flag de diagnóstico (`LogCompilation`, `PrintInlining` global) ficou ativa fora da sessão de investigação

---

## 11. Deep Dive

### A estrutura do log de `LogCompilation` e o que o JITWatch extrai dele

O arquivo gerado por `-XX:+LogCompilation` intercala elementos XML (`<task>`, `<parse>`, `<inline_fail>`, `<uncommon_trap>`) com o texto equivalente ao de `PrintCompilation`. O JITWatch faz o parsing desses elementos para reconstruir, por método, a linha do tempo completa de compilações, a árvore de inlining anotada com bytecode, e — quando `hsdis` está disponível (Nível 3) — o assembly gerado. Para investigações profundas de uma única decisão de compilação, é a ferramenta que vai além do que `PrintInlining` imprime em texto simples, porque preserva a estrutura da árvore em vez de uma listagem linear.

### `jdk.CompilationFailure`: o que o evento carrega

O evento captura o método que falhou, a fase em que a falha ocorreu e uma mensagem descritiva — suficiente para diferenciar "o compilador desistiu deste método" de "o compilador nunca tentou" (que exigiria olhar se há alguma linha de `PrintCompilation` para ele) ou de "o compilador tentou, conseguiu, e depois invalidou" (`jdk.Deoptimization`, Módulo 2.4.2). Falhas de compilação são raras em código de aplicação comum; quando aparecem de forma recorrente para o mesmo método, valem investigação como bug do compilador ou como padrão de bytecode patologicamente complexo (geração de código dinâmico mal comportada é uma causa frequente).

### O que muda quando o Graal entra em cena

O Módulo 1.4.2, Seção 4, já estabeleceu que o compilador Graal **saiu do JDK** (JEP 410, JDK 17) como opção de JIT plugável via `-XX:+UseJVMCICompiler`; usá-lo hoje exige a distribuição GraalVM. Vale reforçar aqui, no contexto deste módulo: a distribuição GraalVM tem suas próprias flags de diagnóstico de compilação (`-Dgraal.PrintCompilation`, entre outras), com formato de saída **diferente** do HotSpot C2 — não são intercambiáveis, e um script escrito contra o formato do C2 não funciona sem adaptação contra o Graal.

### Diretivas de compilador além de `PrintInlining`

O mesmo mecanismo de `Compiler.directives_add` usado na Seção 5.5 para ativar `PrintInlining` cirurgicamente também permite forçar exclusão de compilação (`Exclude`) ou forçar compilação imediata (`ForceCompile`) por padrão de método, sem recompilar a aplicação nem reiniciar a JVM com flags globais diferentes. É a ferramenta certa para testar uma hipótese ("este método está lento porque não compila") em produção, de forma reversível e sem o custo de `-Xcomp` (Módulo 1.4.1, Anti-pattern 4), que forçaria compilação imediata de **tudo**.

### Por que este módulo não cobre assembly

Ler o código nativo gerado (`-XX:+PrintAssembly`, `hsdis`) é o próximo nível de profundidade depois de dominar `PrintCompilation` e `PrintInlining` — e depende de ferramentas (desassemblador) não instaladas por padrão. O Nível 3 do curso trata disso; aqui, o objetivo é o vocabulário e a leitura correta dos dois logs que já respondem à maioria das perguntas de practitioner sem precisar descer a esse nível.

---

## 12. Exercícios

### Básico

**B1 — As seis colunas**

Dada a linha `456   312   b    4   com.myapp.Service::process (145 bytes)`, identifique cada uma das seis colunas (incluindo a que está em branco, se houver) e explique o que o flag `b` significa neste contexto.

**B2 — Qual ferramenta**

Para cada pergunta, diga qual ferramenta da Tabela 2.4.1-2 você usaria: (a) "quantos métodos da minha aplicação chegaram ao nível 4 nos primeiros 30 segundos?"; (b) "por que esta chamada específica dentro de `OrderService::checkout` não foi embutida?"; (c) "quero saber, em produção, se há falhas de compilação acontecendo, com o menor overhead possível."

**B3 — Por que**

Por que a coluna de tier em `PrintCompilation` desaparece completamente sob `-XX:-TieredCompilation`, em vez de aparecer sempre com o valor "4"?

---

### Intermediário

**I1 — Qual limite se aplica**

Um método de 90 bytes de bytecode aparece com `too large` em `PrintInlining`, no mesmo call site em que aparecia `inline (hot)` na semana anterior. O que mudou provavelmente — o tamanho do método ou a hotness do call site? Como você confirmaria qual das duas hipóteses é a correta?

**I2 — Megamorfismo vs. tamanho**

Você reduz um método de 400 bytes para 300 bytes (abaixo de `FreqInlineSize`), mas ele continua não sendo embutido no call site problemático. Que verificação da Tabela 2.4.1-5 você ainda não fez, e como a faria?

**I3 — O que aconteceria se**

O que aconteceria com a leitura de `PrintCompilation` se você rodasse a mesma aplicação com `-Xint`? Ela mostraria os métodos em tier 0? Justifique a partir do que a Seção 4 explica sobre a origem dos campos da tabela.

---

### Avançado

**A1 — Reproduzindo o Caso 1**

Escreva um método com um `try`/`catch` aninhado dentro de uma estrutura de controle deliberadamente complexa (por exemplo, múltiplos `finally` aninhados manipulando o mesmo recurso) e verifique, com `jfr print --events jdk.CompilationFailure`, se consegue provocar uma falha de compilação real. Se não conseguir, o que isso diz sobre a robustez atual do C2 comparado ao caso composto da Seção 8?

**A2 — Isolando o custo de OSR**

Usando o `Batch::process` do Caso 2 como inspiração, construa dois benchmarks JMH equivalentes — um com um laço que nunca retorna dentro do método medido (forçando OSR) e outro reestruturado para retornar e ser reinvocado. Meça a diferença e correlacione com a presença do símbolo `%` em `PrintCompilation`.

**A3 — Diretiva cirúrgica**

Use `jcmd Compiler.directives_add` para ativar `PrintInlining` apenas para um método de uma aplicação rodando, sem reiniciá-la. Confirme com `Compiler.directives_print` que a diretiva está ativa, capture a árvore de inlining, e depois remova a diretiva com `Compiler.directives_clear`. Compare o volume de saída desse método contra o que `-XX:+PrintInlining` global teria produzido para a aplicação inteira.

---

<details>
<summary>Gabarito comentado</summary>

**B1:** Timestamp `456`; compile ID `312`; flags `b` (compilação bloqueante/síncrona); tier `4` (C2 pleno); método `com.myapp.Service::process`, 145 bytes de bytecode; sem status adicional (nem "made not entrant" nem "made zombie"). O flag `b` indica que esta compilação específica foi feita de forma síncrona — o thread que a solicitou esperou por ela, em vez de seguir executando o código anterior enquanto a compilação acontecia em background. É incomum em regime estacionário; mais comum durante o startup ou sob `-Xbatch`.

**B2:** (a) `-XX:+PrintCompilation`, filtrando por tier 4 e pela janela de tempo — é exatamente a granularidade "quando/em que nível cada método foi compilado" da Tabela 2.4.1-2. (b) `-XX:+PrintInlining` (com `-XX:+UnlockDiagnosticVMOptions`), possivelmente restrito via `Compiler.directives_add` para não gerar ruído — é uma pergunta sobre uma decisão específica dentro de uma árvore de compilação. (c) JFR com `jdk.CompilationFailure` (e, se quiser cobrir mais terreno, `jdk.Compilation` e `jdk.CompilerStatistics`) — é o único conjunto de ferramentas desta lista pensado para rodar continuamente com overhead baixo.

**B3:** Porque a coluna de tier não é um rótulo decorativo — ela reporta **qual compilador e com que nível de profiling** gerou aquele código, informação que só existe porque a política de tiered compilation escolhe entre cinco caminhos possíveis (Módulo 1.4.1). Com `-XX:-TieredCompilation`, não há mais escolha: todo método compilado vai para o C2 diretamente, sem os estágios C1 intermediários. Não há "nível" a reportar porque não há mais níveis — apenas compilado ou não. Preencher a coluna com "4" fixo seria inventar uma informação que deixou de existir, em vez de simplesmente omiti-la, que é o que a JVM de fato faz.

**I1:** As duas hipóteses são: (a) o bytecode do método cresceu (por exemplo, uma mudança de código que adicionou lógica) e ultrapassou 325 bytes, caso em que a falha ocorreria independentemente de hotness; ou (b) o call site esfriou — passou a ser chamado com menos frequência, por exemplo por uma mudança de padrão de tráfego ou por um `if` que passou a desviar mais chamadas para outro caminho —, caso em que, estando entre 36 e 325 bytes, a falta de hotness sozinha já explica a mudança. Para confirmar: primeiro, `javap -c` no método atual para obter o tamanho exato de bytecode; se estiver acima de 325, a hipótese (a) está confirmada e a hotness é irrelevante. Se estiver abaixo, é preciso confirmar (b) com profiling de frequência de chamada (JFR `jdk.ExecutionSample` filtrado, ou contadores de aplicação) comparando o período em que o inlining ocorria com o período atual.

**I2:** Falta verificar o **grau de polimorfismo do call site** (Tabela 2.4.1-5 e Figura 2.4.1-1) — reduzir o tamanho do callee não ajuda em nada se o call site já é megamórfico, porque esse ramo da árvore de decisão barra o inlining antes mesmo de o tamanho ser avaliado. A verificação: `-XX:+PrintInlining` deve mostrar um motivo relacionado a dispatch/virtualidade (não a tamanho) se essa for a causa real; e, de forma independente, um profiler de CPU ou o próprio código pode revelar quantas implementações concretas passam por aquele call site em produção. Se houver três ou mais, a correção é reduzir o polimorfismo (tipo mais específico no call site, ou `final`), não reduzir mais ainda o tamanho do método.

**I3:** Não, ela não mostraria tier 0 — `-Xint` desliga o JIT por completo (Módulo 1.4.1, Anti-pattern 2), e sem compilação **não há `CompileTask`, e portanto não há linha de `PrintCompilation`** para nenhum método. A tabela inteira ficaria vazia, porque o que ela reporta é a atividade do `CompileBroker`, e sob `-Xint` esse subsistema nunca é acionado. Isso reforça a distinção da Seção 4: a coluna de tier existe porque o `CompileTask` carrega essa informação; sob `-Xint`, não existe `CompileTask` algum a reportar — é um patamar de ausência mais radical do que o de `-XX:-TieredCompilation`, que ainda compila (só que sem níveis).

**A1:** Construir um caso realista de falha de compilação é genuinamente difícil — o C2 é robusto contra a maioria dos padrões de bytecode gerados por `javac` a partir de Java idiomático, mesmo com estruturas de controle complexas. É provável que a tentativa **não** produza uma falha real, e isso é o resultado esperado e informativo: falhas de compilação no HotSpot moderno tendem a vir de bytecode gerado dinamicamente (bibliotecas de proxy, geração de bytecode em runtime, transformação de agentes Java) com formas que `javac` nunca produziria, não de Java escrito à mão por mais aninhado que seja. Isso é consistente com o Caso 1 da Seção 8 ser atribuído especificamente a um **agente** transformando bytecode, não ao código de aplicação original. Se o exercício não reproduzir a falha, a lição correta não é "o caso da Seção 8 está errado" — é que reproduzir esse tipo de falha exige a mesma classe de causa (geração/transformação de bytecode fora do padrão de `javac`), não apenas complexidade sintática em Java.

**A2:** O benchmark com o laço que não retorna deve mostrar, em `PrintCompilation`, uma linha com `%` e um offset de entrada diferente de zero (`@ N`). O benchmark reestruturado, com o método retornando e sendo reinvocado, deve compilar sem OSR — sem `%`, offset de entrada no início. A diferença de desempenho esperada é modesta por invocação individual, mas pode ser mensurável em throughput agregado, porque a compilação OSR parte de um estado de execução já em andamento e tem menos liberdade para otimizar com base em conhecimento completo do início do método. Se a diferença não aparecer clara no seu ambiente, isso é informação válida também: nem todo OSR é igualmente custoso — depende de quanto do corpo do método está antes vs. depois do ponto de entrada OSR.

**A3:** `Compiler.directives_add` com um JSON casando o método-alvo e `"PrintInlining": true` sob `"c2"` ativa a impressão apenas para aquele padrão de método; `Compiler.directives_print` lista as diretivas ativas e permite confirmar que a sua foi aceita; a saída de `PrintInlining` para aquele método aparece na saída padrão/erro da JVM já em execução (não em um arquivo separado, a menos que redirecionado na inicialização — o que levanta a questão prática de como capturá-la de um processo já rodando, tipicamente via redirecionamento configurado no início ou via `jcmd <PID> VM.log` se disponível). `Compiler.directives_clear` remove todas as diretivas customizadas, voltando ao comportamento default. O volume comparado a `-XX:+PrintInlining` global é ordens de grandeza menor, porque a árvore só é impressa para as compilações do método casado, não para toda a aplicação — exatamente a diferença entre um bisturi e ligar o flag inteiro, como a Seção 5.5 descreve.

</details>

---

## 13. Resumo Executivo

- **`PrintCompilation` tem seis colunas, e a coluna de tier nunca está ausente sob tiered compilation** (o default do baseline): timestamp, compile ID, flags, tier, método (bytes), e um status opcional (`made not entrant` / `made zombie`). Tratar o tier como parte da coluna de flags é o erro estrutural mais caro ao ler esse log.
- **A coluna de tier desaparece por completo, não vira "4" fixo, sob `-XX:-TieredCompilation`** — porque nesse modo não há mais níveis a reportar, só C2. É a mesma distinção de camada que separa "sem tiered" de "sem compilação" (`-Xint`) no Módulo 1.4.1.
- **O inlining decide por três portas independentes**: tamanho de bytecode (com hotness só relevante na faixa intermediária entre `MaxInlineSize`=35 e `FreqInlineSize`=325 bytes), grau de polimorfismo do call site, e profundidade de aninhamento (`MaxInlineLevel`). Um método pequeno pode não ser embutido por megamorfismo, sem que isso contradiga a regra de tamanho.
- **`PrintCompilation` e `PrintInlining` respondem perguntas de granularidade diferente**: uma é sobre quando/como um método vira código nativo; a outra é sobre decisões dentro de uma árvore de compilação específica. Um método pode nunca ter linha própria em `PrintCompilation` porque é sempre embutido em quem o chama.
- **O evento JFR correto para falhas de compilação é `jdk.CompilationFailure`**, não `jdk.CompilerFailure` — este último não existe em versão alguma e é o tipo de erro que sobrevive a revisões por soar plausível.
- **Falha de compilação, não-inlining e deoptimização são três diagnósticos distintos**: o método nunca virou código nativo; uma chamada específica não foi embutida numa árvore que compilou normalmente; ou um código já compilado foi invalidado depois de gerado. Confundi-los leva a mexer na flag errada.
- **Meça o efeito de decisões de inlining com JMH**, não com `System.nanoTime()` em loop — e use `@CompilerControl` quando a comparação exigir que a decisão de inlining seja determinística, não dependente de o call site atingir hotness por acaso naquele fork.
- **`PrintInlining`/`LogCompilation` são ferramentas de sessão**, com overhead que aparece em I/O e latência de cauda, não nas métricas óbvias. Para produção contínua, JFR é a ferramenta certa.
- **`-XX:CompileThreshold` não faz nada sob tiered compilation** (o default) — os limiares reais são por tier. Prescrevê-lo é aceito em silêncio e não resolve o problema real.
- **Diretivas de compilador (`jcmd Compiler.directives_add`) permitem diagnóstico cirúrgico** — ativar `PrintInlining` para um único método em produção, sem reiniciar a JVM nem pagar o custo de ligá-lo globalmente.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.4.2

Este módulo ensinou a ler **o que** o JIT fez com um método: em que nível, se uma chamada foi embutida, se a compilação sequer teve sucesso. O **Módulo 2.4.2 — Deoptimização: Uncommon Traps, Triggers e Impacto em Produção** trata do que acontece quando uma dessas decisões, tomada com base em profiling, se revela errada em runtime — e o código precisa ser desfeito. O símbolo `made not entrant` que apareceu várias vezes neste módulo é, no próximo, o objeto central de estudo.

### O que você aprenderá

- Os motivos formais de deoptimização (`uncommon trap`) e como distingui-los uns dos outros.
- Por que uma deoptimização isolada é barata e uma recorrente no mesmo ponto é um sintoma sério.
- Como uma única implementação nova de uma interface pode custar uma cadeia inteira de otimizações — o mesmo efeito visto na Seção 8, Caso 1, deste módulo, por outro ângulo.
- Como medir o impacto de deoptimização em produção sem reproduzir o Anti-pattern 5 deste módulo.

### Evolução de conhecimento

**Tabela 2.4.1-8 — De ler a compilação a entender sua invalidação**

| Conceito em 2.4.1 | Como evolui em 2.4.2 |
|---|---|
| `made not entrant` como status observado | O evento que o causa, e como distinguir os motivos |
| Falha de compilação (`jdk.CompilationFailure`) | Deoptimização: código que compilou e depois foi invalidado |
| Megamorfismo bloqueia inlining | Megamorfismo **introduzido depois** de uma compilação monomórfica dispara deoptimização |
| `PrintInlining` como ferramenta de sessão | `-Xlog:deoptimization` e `jdk.Deoptimization` como equivalentes de sessão/produção |
| Diretivas de compilador para diagnóstico cirúrgico | As mesmas diretivas aplicadas a forçar ou impedir recompilação |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Michael Paleczny, Christopher Vick, Cliff Click — "The Java HotSpot Server Compiler" (USENIX JVM'01) | Paper | Descreve o C2 pelos próprios autores — a base de por que ele decide inlining e compilação como decide. |
| Cliff Click, Michael Paleczny — "A Simple Graph-Based Intermediate Representation" (IR'95) | Paper | O paper real por trás do Sea of Nodes citado no Módulo 1.4.2. **Não existe** um paper de Cliff Click sobre Sea of Nodes na PLDI 2004 — essa citação, presente em versões anteriores deste módulo, foi removida por não ter sido localizada. |
| Aleksey Shipilëv — "Nanotrusting the Nanotime" (2014, shipilev.net) | Blog | Por que medição com `System.nanoTime()` isolado é traiçoeira mesmo fora do contexto de JIT — fundamenta o Anti-pattern 1 e a substituição por JMH na Seção 7. |
| Chris Newland — JITWatch (repositório e wiki, GitHub) | Ferramenta | Visualização de `LogCompilation`: árvore de inlining, bytecode e histórico de tier lado a lado. |
| JEP 410 — "Remove the Experimental AOT and JIT Compiler" | JEP | Contexto para a Seção 11 sobre por que o Graal não é mais um JIT plugável no JDK padrão. |
| OpenJDK source — `compileBroker.cpp`, `compilerOracle.cpp`, `directivesParser.cpp` | Código | A origem real dos campos impressos por `PrintCompilation`/`PrintInlining` e o mecanismo por trás de `Compiler.directives_add`. |

---

## Changelog da Reescrita

Reescrita completa (`MODO = Reescrever`) motivada pelo relatório de auditoria em `reviews/2.4.1.md`, veredito **PRECISA REESCRITA** (10 achados críticos). Mudanças aplicadas, com a severidade original entre parênteses:

- **Espinha conceitual corrigida (🔴 bloqueante):** a Seção 2.2 original descrevia `PrintCompilation` com cinco campos, sem coluna de tier — tratando os dígitos 1/2/3 como "flags" em vez de reconhecer a coluna de nível própria. Reescrito na nova Seção 3.1 com o formato real de seis colunas, incluindo a explicação de por que a coluna desaparece (não vira "4" fixo) sob `-XX:-TieredCompilation`.
- **Baseline corrigido de JDK 21 para OpenJDK 25 LTS (🔴):** cabeçalho, ambiente de laboratório e toda referência a versão rebaselinadas; diferenças contra 21/17 sinalizadas onde relevantes.
- **Comandos de logging corrigidos (🔴):** removida a referência a `-Xlog:jit+compilation=debug` (tag inexistente no logging unificado); `-XX:+PrintCompilation` e `-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation` mantidos como os comandos corretos, com uma Armadilha explícita sobre a ausência de migração desse subsistema para `-Xlog`.
- **Evento JFR corrigido (🔴):** `jdk.CompilerFailure` (inexistente) substituído por `jdk.CompilationFailure` em toda a Seção 5.4, Seção 8 (Caso 1) e Seção 11, com recomendação explícita de conferir nomes de evento contra `jfr summary`/a JFR Event Collection antes de citá-los.
- **Citação fabricada removida (🔴):** "Cliff Click — Sea of Nodes (PLDI 2004)" eliminada de toda referência; mantido apenas Click & Paleczny, "A Simple Graph-Based Intermediate Representation" (IR'95), com nota explícita na tabela de leitura adicional sobre a remoção.
- **Medição ad-hoc substituída por JMH (🔴):** a Seção 7.1 original apresentava `System.nanoTime()` em loop como exemplo "CORRETO" após warmup manual, violando o anti-pattern do curso contra benchmarks fora do JMH. Substituída por um laboratório completo com `InliningCostBenchmark` (JMH, `@CompilerControl(DONT_INLINE)` para tornar a comparação determinística).
- **Autocontradição resolvida (🔴):** a Seção 9.3 original afirmava que método pequeno é "SEMPRE inlineado", enquanto a Seção 7.2 listava "call site não é hot" como exceção válida — o que é logicamente incompatível com o próprio papel de `MaxInlineSize` (hotness é irrelevante abaixo desse limite). Reescrito com o modelo de três portas independentes (tamanho, polimorfismo, profundidade), removendo "não hot" da lista de exceções válidas para métodos ≤ 35 bytes e mantendo apenas as exceções reais (megamorfismo, `MaxInlineLevel`, exclusão explícita, classes não carregadas).
- **Inconsistência aritmética do exemplo motivador corrigida (🔴):** os tamanhos de bytecode do exemplo da Seção 1 (67 e 71 bytes, ambos hot, marcados como falha por `MaxInlineSize`) eram inconsistentes com o próprio modelo de limites do módulo — hot e abaixo de 325 bytes deveriam ter sido embutidos. Redesenhado com números consistentes: quatro dos cinco métodos pós-refatoração ficam dentro dos limites e são embutidos; apenas um (428 bytes) excede `FreqInlineSize` e falha, independentemente de hotness — conectado ao caso análogo do Módulo 1.4.2, Seção 8.
- **Dois casos sem citação rotulados (🟡→ resolvido):** "O método que sumiu do JIT" e "OSR mascarando bottleneck" agora explicitamente marcados como "caso composto para fins didáticos, baseado em padrões recorrentes"; um terceiro caso composto (LogCompilation esquecido em produção) adicionado para cobrir o Anti-pattern 5 com um cenário investigativo completo.
- **Template expandido de 11 para 14 seções (🟡):** adicionadas as seções Checklist Operacional, Deep Dive, Resumo Executivo e a estrutura completa de Próximo Módulo com tabela de evolução de conceitos e leitura adicional canônica separada — nenhuma dessas existia na versão anterior.
- **Objetivos de aprendizagem e checkpoints adicionados (🟡):** bloco de objetivos após o cabeçalho; três callouts `Checkpoint` intermediários (fim da Seção 2, Seção 3.2, Seção 7).
- **Callouts sem emoji (🟢):** removido o prefixo `📚` do callout de fonte primária original; todos os callouts do módulo seguem o padrão textual da Camada 9 (`> **Armadilha:**`, `> **Insight:**`, `> **Medido:**`, `> **Fonte primária:**`, `> **Específico de versão:**`).
- **Correção adicional não listada no relatório original, mas da mesma classe de erro (🟡, item 25 da Lista de Caça ao Folclore):** a Seção 6.2 original prescrevia `-XX:CompileThreshold=500` com o default "10000 (server) / 1500 (client)" como se ainda governasse quando um método compila. Sob tiered compilation (default desde o JDK 8), esse flag só é honrado com `-XX:-TieredCompilation` — corrigido na nova Seção 6, com referência aos limiares reais por tier e recomendação de conferir com `PrintFlagsFinal`.
- **Caractere de flag `*` removido (🟢, não verificável):** a tabela original de flags de `PrintCompilation` incluía `*` como "geração de código nativo sem profiling" — caractere não encontrado em nenhuma fonte confiável durante a reescrita. Removido da Tabela 2.4.1-4 em vez de mantido sem verificação.
- **Citação de talk removida por precaução (🟡, padrão do item 24 da Lista de Caça ao Folclore):** "Vladimir Ivanov — JIT Compilation in OpenJDK (JPoint 2016)" não pôde ser verificada (autor real, tema plausível, combinação evento/ano não confirmada) e foi removida da leitura adicional em vez de mantida sob suspeita.
- **Status "made zombie" adicionado (🟢, aprofundamento):** a versão original só explicava "made not entrant". Acrescentado "made zombie" como o estágio seguinte (nenhuma ativação viva, elegível para varredura do Code Cache), conectando com o Módulo 1.4.1 e antecipando o Módulo 2.4.3.
