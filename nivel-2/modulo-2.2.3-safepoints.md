# Módulo 2.2.3 — Safepoints: Anatomia, Bias e Como Minimizar STW Oculto

> **Pré-requisitos:** módulos 1.2.1 (Mapa da JVM), 1.3.1 (GC Foundations), 1.4.1 (JIT Compilation), 1.6.1 (JFR e Async-Profiler — Introdução), 2.2.1 (Bytecode Profundo)
> **Tempo estimado:** 5 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

### Objetivos de aprendizagem

Ao final deste módulo, você deve ser capaz de:

1. Explicar o protocolo de safepoint (sinalização → sincronização → operação → liberação) e por que o **sync time** raramente aparece nos logs de GC.
2. Diferenciar um safepoint global de um Thread-Local Handshake (JEP 312) e dizer, para uma operação dada, qual dos dois mecanismos ela usa.
3. Instrumentar e ler corretamente `-Xlog:safepoint` e os eventos JFR reais de safepoint — sem citar campos que não existem no evento.
4. Explicar o mecanismo de *loop strip mining* e a flag `-XX:+UseCountedLoopSafepoints` como a causa raiz real por trás da "armadilha dos loops counted" — e por que prescrevê-la como correção não muda nada, porque ela já é default.
5. Reconhecer safepoint bias em profiling e escolher a ferramenta certa para não introduzir o próprio artefato que se está tentando medir.
6. Aplicar técnicas de mitigação de TTSP (time-to-safepoint) em código JNI/nativo de longa duração, com validação mensurável do resultado.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de trading tinha SLO de `p99.9 ≤ 5 ms`. Os logs de GC mostravam pausas de G1 de no máximo 8 ms — acima do SLO, mas não dramaticamente. Uma análise de JFR, no entanto, mostrava p99.9 real de 45 ms. A diferença de 37 ms não aparecia em nenhum lugar óbvio: não em GC, não em CPU, não em nenhuma métrica de aplicação.

A equipe só encontrou a resposta ao habilitar o log de safepoints (Seção 5) e comparar, evento a evento, o tempo de sincronização com o tempo de operação de cada safepoint. Um deles tinha um tempo de sincronização de 28 ms — trinta e cinco vezes maior que os outros. A causa: uma thread presa em uma chamada JNI de longa duração, processando um lote de dados de mercado sem retornar ao código Java. Enquanto ela não retornava, **nenhuma outra thread da JVM podia prosseguir**, porque o GC pendente não conseguia começar sem que todas as threads estivessem paradas em um estado conhecido.

Esse é o ponto central do módulo: safepoints são o mecanismo de coordenação global da JVM. Toda operação que exige "mundo parado" — coleta de lixo, deoptimização em massa, heap dump, thread dump, redefinição de classe — passa por um safepoint, e o tempo gasto **chegando** a ele é tão real quanto o tempo gasto **executando** a operação. Só que apenas o segundo aparece nos logs de GC. O restante deste módulo mostra onde procurar o primeiro. O caso completo, com o processo de diagnóstico passo a passo, está na Seção 8.

### Por que isso importa

**Tabela 2.2.3-1 — O que degenera sem o modelo**

| Situação | Consequência |
|---|---|
| Medir STW só pelos logs de GC | Sync time invisível é atribuído a "ruído" ou a outra camada, e o SLO segue violado sem explicação |
| Thread em JNI/nativo de longa duração | Qualquer safepoint pendente espera por ela; o atraso se propaga para **todas** as outras threads |
| Profiling baseado em safepoint em produção | Resultado enviesado (Seção 3) e overhead adicional — cada amostra é, ela mesma, um novo safepoint |
| Prescrever flag que já é default (item 25 da Lista de Caça ao Folclore) | Sensação de correção sem efeito real; a causa raiz segue sem diagnóstico |
| Ignorar `RevokeBias` como história, não como preocupação atual | Confusão ao ler logs antigos (JDK 8–14) contra o comportamento do baseline 25 |

### Sintomas comuns

- Latência p99/p99.9 com picos que não correspondem a nenhuma pausa reportada no log de GC.
- `jstack`/`jcmd Thread.print` demorando visivelmente mais que o normal para retornar.
- Profilers diferentes (um baseado em safepoint, outro não) discordando sobre qual método é o hot path.
- Aplicações com código JNI ou FFM de longa duração apresentando latência de cauda inexplicada mesmo com GC saudável.

---

## 2. Fundamentos Conceituais

### O que é um safepoint

Um **safepoint** é um ponto de execução no qual a JVM conhece, para uma ou mais threads, o estado exato de todas as referências a objetos: quais estão em registradores, quais estão na pilha, qual é o *program counter*. Com essa informação, a JVM pode executar operações que exigem uma visão global e consistente da memória gerenciada — sem esse conhecimento, mover um objeto durante um GC concorrente com a aplicação corromperia referências.

```
Thread em execução:
    método A → método B → método C
                           ↑ safepoint aqui (entre instruções)
    A JVM conhece exatamente:
    - Quais objetos estão no stack de A e B
    - Quais estão em registradores salvos em C
    - Quais variáveis locais são referências vs. primitivos
    → GC pode examinar/mover objetos com segurança
```

### Safepoint não é sinônimo de "mundo parado"

Este é o primeiro ponto onde material desatualizado erra: antes do JEP 312 (JDK 10), praticamente toda operação de safepoint parava **todas** as threads Java, e por isso os dois termos eram usados como sinônimos. Desde então, a JVM distingue dois mecanismos:

- **Safepoint global:** todas as threads Java param. Necessário quando a operação precisa de uma visão consistente do heap ou do estado de execução como um todo (GC, deoptimização em massa).
- **Thread-Local Handshake:** apenas a(s) thread(s) alvo da operação param, enquanto as demais continuam executando normalmente. Introduzido para operações que, por natureza, dizem respeito a uma única thread.

A Seção 4.3 detalha esse mecanismo. O vocabulário correto: "operação de safepoint" é o termo genérico para qualquer coordenação desse tipo; "safepoint global" e "handshake" são os dois protocolos que a implementam.

### Time-to-safepoint (TTSP) vs. tempo de operação

Duas grandezas frequentemente confundidas:

| Grandeza | O que mede | Onde aparece |
|---|---|---|
| **TTSP / sync time** | Tempo até a última thread necessária chegar ao ponto de parada | `-Xlog:safepoint` (campo "Reaching safepoint"); **não** aparece no log de GC |
| **Tempo de operação** | Tempo de execução da operação em si (o GC, a deoptimização) | Log de GC **e** `-Xlog:safepoint` (campo "At safepoint") |

O **STW total sentido pela aplicação é a soma dos dois** (mais um pequeno tempo de limpeza/liberação). Um log de GC saudável não é evidência de que o sync time também é baixo — são medições de coisas diferentes, publicadas por partes diferentes do runtime.

> **Insight:** essa distinção é o motivo pelo qual "os logs de GC estão limpos, mas a latência da aplicação não bate" é um dos diagnósticos mais comuns em sistemas com JNI, FFM ou threads não-Java (drivers, bibliotecas nativas). O problema não está no GC — está no tempo que ele esperou para começar.

---

## 3. Base Teórica

### O protocolo de safepoint global

```
JVM quer executar uma operação global (ex.: GC):

1. VM Thread sinaliza: "safepoint requisitado"
   ↓
2. Cada thread Java verifica o pedido no próximo poll e reage:
   - Em código compilado (C1/C2): checa a polling page a cada poll inserido
   - Bloqueada (sleep, I/O, synchronized, park): já está, por definição, em estado seguro
   - Em código nativo (JNI/FFM): sinalizada; só é contabilizada quando RETORNA ao Java
   ↓
3. VM Thread aguarda até a ÚLTIMA thread necessária chegar (SYNC)
   ↓
4. VM Thread executa a operação (GC, deoptimização, dump, ...)
   ↓
5. VM Thread libera o safepoint
   ↓
6. Todas as threads retomam
```

**STW total = Sync time + Operation time + Cleanup time.**

```mermaid
sequenceDiagram
    participant VM as VM Thread
    participant T1 as Thread 1 (compilada)
    participant T2 as Thread 2 (bloqueada)
    participant T3 as Thread 3 (JNI)

    VM->>T1: sinaliza safepoint (polling page)
    VM->>T2: sinaliza safepoint
    VM->>T3: sinaliza safepoint
    T2-->>VM: já em estado seguro (bloqueada)
    T1-->>VM: chega ao próximo poll e para
    Note over T3: continua em código nativo — sem poll disponível
    T3-->>VM: só reporta ao RETORNAR ao Java
    Note over VM: Sync time = do sinal até a última confirmação (T3)
    VM->>VM: executa a operação (Operation time)
    VM-->>T1: libera
    VM-->>T2: libera
    VM-->>T3: libera
```

O diagrama mostra por que uma única thread (T3, em código nativo) dita o sync time inteiro: as demais já confirmaram, mas o safepoint só avança quando **todas** confirmam.

### Time-to-safepoint por situação da thread

**Tabela 2.2.3-2 — TTSP esperado por estado da thread**

| Situação da thread | TTSP típico | Razão |
|---|---|---|
| Bloqueada (sleep/wait/park/I/O) | ≈ 0 | Já está em estado seguro; a JVM só precisa constatar isso |
| Em código interpretado | Poucas instruções | O interpretador verifica o pedido de safepoint a cada bytecode de controle de fluxo |
| Em código C1/C2, loop comum | Uma iteração | Poll inserido no back-edge do loop |
| Em código C1/C2, loop *counted* (bound conhecido em compile time) | Uma "faixa" de iterações (ver Seção 4.2) | Loop strip mining insere o poll no back-edge do loop **externo**, não a cada iteração |
| Em código nativo (JNI/FFM) sem retorno | Até sair do código nativo | Não há poll possível dentro de código não gerenciado pela JVM |

> **Armadilha:** a linha de código nativo é a mais subestimada. Uma chamada JNI/FFM que processa um lote grande antes de retornar pode, sozinha, definir o pior caso de TTSP do processo inteiro — independentemente de qualquer flag de safepoint que você configure no lado Java.

### Checkpoint 1

> **Checkpoint:** o log de GC de um serviço mostra uma pausa `Pause Young (Normal)` de 12 ms. No mesmo instante, `-Xlog:safepoint` reporta, para o mesmo evento: `Reaching safepoint: 40000000 ns, At safepoint: 12000000 ns`. Qual foi o STW total sentido pela aplicação, e qual das duas fontes de log, isoladamente, esconderia isso?

<details>
<summary>Resposta</summary>

STW total ≈ 40 ms (sync) + 12 ms (operação) = **52 ms**, mais um cleanup tipicamente pequeno. O log de GC, isoladamente, reportaria apenas os 12 ms — os 40 ms de sync time ficam invisíveis para quem olha só `-Xlog:gc`. É exatamente o padrão do caso da Seção 1: log de GC "limpo", latência real muito maior.
</details>

---

## 4. Funcionamento na JVM

### 4.1 O mecanismo de polling

O HotSpot sinaliza um safepoint pendente através de uma **polling page**: uma página de memória que o JIT referencia em cada ponto de poll inserido no código compilado.

```
// Pseudo-assembly do poll inserido pelo JIT (x86_64):
mov rax, [rip + poll_page_addr]   // lê da polling page

// Safepoint NÃO ativo: página mapeada normalmente → leitura em L1, custo ~0
// Safepoint ATIVO: JVM protege a página (mprotect/VirtualProtect)
//   → a leitura gera falha de página (SIGSEGV no Linux)
//   → o signal handler da JVM captura a falha
//   → a thread desvia para o handler de safepoint em vez de continuar
```

O custo em regime normal é uma leitura de memória com alta probabilidade de acerto em cache L1 — próximo de zero. O custo só aparece quando o safepoint está de fato ativo, o que é raro comparado ao volume de polls executados.

### 4.2 Onde polls são inseridos — e a armadilha dos loops *counted*

O C2 insere polls de safepoint em dois lugares principais:

1. **Back-edges de loops** — ao final de cada iteração, o caso mais importante em termos de frequência.
2. **Retornos de método.**

A confusão recorrente é achar que loops com contagem de iterações conhecida em tempo de compilação ("*counted loops*", ex.: `for (int i = 0; i < n; i++)` com forma reconhecível pelo C2) simplesmente **não têm** poll, e que por isso um loop desses, se longo o bastante, pode travar um safepoint indefinidamente. Isso já foi verdade — mas não é o comportamento do baseline deste curso.

> **Armadilha:** o mecanismo real por trás disso chama-se **loop strip mining**, e ele resolve exatamente esse problema desde a JDK 10. O C2, ao reconhecer um loop *counted*, o reestrutura em dois loops aninhados: um loop **externo** que avança em "faixas" (*strips*) de `-XX:LoopStripMiningIter` iterações (default 1.000) e um loop **interno** que executa uma faixa inteira sem poll algum — permitindo vetorização e outras otimizações agressivas dentro da faixa. O poll de safepoint é movido para o back-edge do loop **externo**, ou seja, ele ocorre a cada faixa, não a cada iteração — mas ocorre. Esse comportamento é controlado por `-XX:+UseCountedLoopSafepoints`, que tem **default `true` desde a JDK 10** — junto com o próprio strip mining. Ele não é uma otimização opcional que você liga quando encontra TTSP alto: já está ligada. Prescrevê-la como correção é o item 25 da Lista de Caça ao Folclore do meta-prompt deste curso — a flag existe, aceita ser ligada, e não faz absolutamente nada além de confirmar um comportamento que já estava ativo.
>
> Se o TTSP de um loop *counted* ainda está alto no baseline 25, as causas prováveis são outras: **(a)** o corpo de cada iteração é caro o bastante para que mesmo 1.000 iterações (uma faixa inteira) consumam um tempo não desprezível — nesse caso, `-XX:LoopStripMiningIter` pode ser reduzido, com o trade-off de mais polls e menos oportunidade de vetorização; **(b)** o "loop" não é reconhecido como *counted* pelo C2 — controle de fluxo complexo, exceções no corpo, ou bounds que dependem de estado mutável impedem a forma que o strip mining exige; **(c)** o código nem é um loop Java — é uma chamada JNI/FFM ou uma cadeia de chamadas nativas, e strip mining é uma transformação do C2 sobre bytecode Java, não alcança código nativo.

```
Antes do strip mining (não é o comportamento no baseline 25):
  for (int i = 0; i < 2_000_000_000; i++) { ... }   // sem poll → TTSP = duração do loop inteiro

Com strip mining (comportamento real, default desde a JDK 10):
  faixa externa (poll aqui) {
      loop interno de até 1.000 iterações (sem poll, vetorizável)
  }
  → TTSP limitado ao tempo de UMA faixa, não do loop inteiro
```

### 4.3 Thread-Local Handshakes (JEP 312, JDK 10)

Antes do JEP 312, toda operação que precisava de "mundo parado" — mesmo que dissesse respeito a uma única thread — usava o mesmo protocolo de safepoint global, parando **todas** as threads.

Uma das motivações originais do JEP 312 foi tornar mais barata a revogação de biased locking, que na época (JDK 10) ainda era o caminho de lock ativo por default: revogar o bias de um objeto tocado por uma única thread não precisava mais parar a JVM inteira. Essa motivação específica perdeu relevância com a remoção do biased locking (Seção 4.4), mas o mecanismo de handshakes permanece central para várias operações de escopo único:

- Deoptimização de um único método/frame.
- Amostragem de pilha de uma thread específica.
- Diversas operações de JVMTI que dizem respeito a uma única thread (ex.: inspecionar variáveis locais).

```
Antes (pré-JDK 10): operação na thread 3 → para as threads 1, 2, 3, 4, 5
Depois (JDK 10+):   operação na thread 3 → para apenas a thread 3
```

O efeito prático é que profiling e deoptimização pontuais deixaram de impor custo em sistemas com muitas threads — cada operação afeta só quem precisa ser afetado.

> **Específico de versão:** `-XX:+UseThreadLocalHandshakes` foi a flag que permitia desligar esse mecanismo (voltando ao comportamento de safepoint global para tudo) entre a JDK 10 e a JDK 14. Ela foi **removida na JDK 15** — o handshake deixou de ser opcional. No baseline 25, essa flag **não existe**: passá-la na linha de comando produz `Unrecognized VM option` e a JVM **não sobe**. Isso é diferente do padrão do item 25 (flag que virou default e é aceita em silêncio) — aqui o erro é ruidoso, mais parecido com o item 13 da mesma lista (flag removida que impede o boot).

### 4.4 Operações que ainda exigem safepoint global

Mesmo com handshakes, algumas operações continuam exigindo que **todas** as threads parem, porque a operação precisa de uma visão simultânea e consistente de todo o estado gerenciado:

**Tabela 2.2.3-3 — Operações e o mecanismo que usam**

| Operação | Mecanismo | Por quê |
|---|---|---|
| GC (marcação/coleta) | Safepoint global | Precisa enumerar roots de todas as threads simultaneamente |
| Deoptimização em massa (ex.: invalidação de classe) | Safepoint global | Consistência do código compilado afeta todas as threads que o executam |
| Heap dump | Safepoint global | Snapshot consistente do heap inteiro |
| Thread dump (`jstack`/`jcmd Thread.print`) | Safepoint global | Snapshot simultâneo de todas as pilhas |
| Redefinição de classe (JVMTI/agentes) | Safepoint global | Bytecode em uso por qualquer thread precisa de consistência |
| Deoptimização/inspeção de um único frame | Handshake | Escopo de uma única thread |
| Amostragem de pilha pontual | Handshake | Escopo de uma única thread |

> **Específico de versão:** `RevokeBias`, presente nesta tabela em material anterior à JDK 18, **não existe mais** no baseline 25. O biased locking foi depreciado e desabilitado por default na **JDK 15** (JEP 374, `-XX:-UseBiasedLocking`) e teve o código de revogação **removido** na **JDK 18** (JDK-8256425) — a JEP 374 é só a depreciação; a remoção efetiva do mecanismo é um item separado, e confundir as duas datas é um erro recorrente o bastante para estar listado explicitamente na Lista de Caça ao Folclore deste curso (item 9). Se você encontrar `RevokeBias` em um log, ele é de uma JVM anterior à 18.

### Checkpoint 2

> **Checkpoint:** um colega sugere ligar `-XX:+UseCountedLoopSafepoints` para reduzir o TTSP de um loop *counted* que está atrasando os safepoints do seu serviço em produção (JDK 25). Isso vai ajudar?

<details>
<summary>Resposta</summary>

Não. Essa flag tem default `true` desde a JDK 10 — ligá-la explicitamente não muda nenhum comportamento, porque o strip mining já está ativo. Se o TTSP continua alto, procure em outro lugar: corpo de iteração caro dentro de uma faixa de 1.000 iterações (ajustável via `-XX:LoopStripMiningIter`), um loop que o C2 não está reconhecendo como *counted*, ou — o suspeito mais comum na prática — uma chamada JNI/FFM de longa duração que não é, e nunca será, alcançada por essa otimização.
</details>

---

## 5. Ferramentas e Instrumentação

### 5.1 Logs de safepoint

```bash
# Unified logging via -Xlog:safepoint — disponível desde a JDK 9 (JEP 158).
java -Xlog:safepoint=info:file=safepoint.log:time,uptime \
  -jar app.jar

# Exemplo de saída:
# [2.341s][info][safepoint] Safepoint "G1CollectForAllocation", Time since last: 1234560 ns, Reaching safepoint: 234 ns, At safepoint: 15678901 ns, Total: 15913461 ns
# [5.892s][info][safepoint] Safepoint "Deoptimize", Time since last: 3551000 ns, Reaching safepoint: 8934000 ns, At safepoint: 456000 ns, Total: 9390000 ns

# Componentes:
#   "Reaching safepoint" — sync time (TTSP da thread mais lenta)
#   "At safepoint"       — tempo da operação em si
#   "Total"               — impacto total sentido pela aplicação
```

> **Específico de versão:** a flag antiga `-XX:+PrintSafepointStatistics` foi **deprecada na JDK 11** e teve suas informações absorvidas pelo unified logging (`-Xlog:safepoint`) nas versões seguintes — não é uma novidade da JDK 17. Qualquer material que apresente `-Xlog:safepoint` como recurso "da JDK 17+" está datando a feature errada em oito versões majors; o unified logging como um todo (JEP 158) é da **JDK 9**.

```bash
# Todos os safepoints, com mais detalhe:
java -Xlog:safepoint*=trace:file=safepoint_trace.log:time,uptime \
  -jar app.jar
```

### 5.2 JFR para safepoints

```bash
jcmd <pid> JFR.start duration=60s filename=safepoints.jfr settings=profile

# No JMC: aba "JVM Internals" → visão de VM Operations / Safepoints.
```

Os eventos reais emitidos pela JVM para essa área são `jdk.SafepointBegin`, `jdk.SafepointStateSynchronization`, `jdk.SafepointCleanup`, `jdk.SafepointEnd` e `jdk.ExecuteVMOperation` — este último é onde vive o **nome da operação** (campo `operation`), não em `SafepointStateSynchronization`. `jdk.SafepointStateSynchronization` é emitido a cada iteração de espera durante a sincronização, e carrega o progresso da sincronização em si: `safepointId`, `initialThreadCount`, `runningThreadCount` e `iterations`.

```java
// Análise programática de safepoints via JFR API — campos conferidos contra os
// eventos reais da JVM (metadata.xml do OpenJDK), não inventados por plausibilidade.
try (RecordingFile rf = new RecordingFile(Path.of("safepoints.jfr"))) {
    Map<String, LongSummaryStatistics> operationMs = new HashMap<>();
    long piorSync = 0;

    for (RecordedEvent e : rf.readAllEvents()) {
        switch (e.getEventType().getName()) {
            case "jdk.ExecuteVMOperation" -> {
                String operation = e.getString("operation");
                long ms = e.getDuration().toMillis();
                operationMs.computeIfAbsent(operation, k -> new LongSummaryStatistics())
                           .accept(ms);
            }
            case "jdk.SafepointStateSynchronization" -> {
                long safepointId = e.getLong("safepointId");
                int running = e.getInt("runningThreadCount");
                int inicial = e.getInt("initialThreadCount");
                int iteracoes = e.getInt("iterations");
                long syncMs = e.getDuration().toMillis();
                piorSync = Math.max(piorSync, syncMs);
                System.out.printf(
                    "safepoint %d: %d/%d threads ainda rodando após %d iteração(ões) de espera, sync=%dms%n",
                    safepointId, running, inicial, iteracoes, syncMs);
            }
        }
    }

    operationMs.entrySet().stream()
        .sorted((a, b) -> Double.compare(b.getValue().getMax(), a.getValue().getMax()))
        .forEach(e -> System.out.printf("%-30s: max=%.0fms avg=%.1fms count=%d%n",
            e.getKey(), e.getValue().getMax(), e.getValue().getAverage(), e.getValue().getCount()));

    System.out.printf("Pior sync time observado: %dms%n", piorSync);
}
```

A saída acima é ilustrativa da estrutura esperada, não um resultado medido — execute contra a sua própria gravação (Seção 7) para obter números reais.

### 5.3 Identificando a thread que atrasa o safepoint

```bash
# Log detalhado de safepoint, incluindo o motivo de cada thread ainda pendente:
java -Xlog:safepoint=debug:file=sp.log:time,uptime \
  -jar app.jar
```

```bash
# Habilita o log de threads que excedem um limite de tempo para chegar ao safepoint,
# incluindo stack trace da thread lenta:
java -XX:+SafepointTimeout -XX:SafepointTimeoutDelay=500 \
  -jar app.jar
# Loga a stack da(s) thread(s) que levam mais de 500 ms para chegar ao safepoint.
```

> **Insight:** `-XX:+SafepointTimeout` é a ferramenta certa quando você já sabe, pelo `-Xlog:safepoint`, que o sync time está alto, mas não sabe **qual** thread é a responsável. Ele imprime a stack exatamente da thread atrasada — geralmente presa em JNI, em um monitor nativo, ou em um loop que o C2 não conseguiu reconhecer como *counted* (Seção 4.2).

### 5.4 Verificando defaults no seu runtime

Antes de citar qualquer default de flag em um relatório de incidente, confira contra o binário em uso:

```bash
java -XX:+PrintFlagsFinal -version | grep -iE "GuaranteedSafepointInterval|UseCountedLoopSafepoints|LoopStripMiningIter|SafepointTimeout"
```

---

## 6. Metodologia Prática

### 6.1 Procedimento de triagem

```
p99/p99.9 pior que os logs de GC explicam
│
├── 1. Habilitar -Xlog:safepoint=info e correlacionar horário com o pico
│      → some "Total" de TODOS os safepoints no período; compare com o que -Xlog:gc reportou
│
├── 2. O sync time ("Reaching safepoint") domina, ou é a operação ("At safepoint")?
│      sync alto  → vá para o passo 3 (encontrar a thread lenta)
│      operação alta → não é problema de safepoint; é a operação em si (GC, deopt) — volte ao Módulo 1.3.2/2.4.2
│
├── 3. Qual thread está atrasando?
│      -XX:+SafepointTimeout -XX:SafepointTimeoutDelay=<N ms baixo> → stack da thread lenta
│
├── 4. Classificar a causa:
│      Thread em JNI/FFM sem retornar        → Seção 6.2 (mini-batching)
│      Loop counted não reconhecido pelo C2   → revisar forma do loop; conferir -XX:+PrintCompilation
│      Loop counted reconhecido, corpo caro   → considerar reduzir LoopStripMiningIter (custo: menos vetorização)
│      Operação não-GC frequente (Deoptimize) → investigar causa da deoptimização (Módulo 2.4.2)
│
└── 5. Corrigir UMA causa por vez e medir de novo com o mesmo procedimento (Módulo 1.1.1)
```

### 6.2 Reduzindo TTSP de código nativo

O caso mais comum e mais impactante na prática: uma thread em JNI ou FFM processa um lote inteiro antes de retornar ao código gerenciado, e por isso não pode ser contabilizada como "em safepoint" até terminar.

**Tabela 2.2.3-4 — Estratégias por causa**

| Causa | Estratégia | Trade-off |
|---|---|---|
| Chamada JNI/FFM de lote único e longo | Dividir em mini-lotes, retornando ao Java entre eles | Overhead de transição JNI/FFM por mini-lote (Módulo 1.2.1) |
| Loop *counted* com corpo caro por iteração | Reduzir `-XX:LoopStripMiningIter` | Mais polls, menos janela para vetorização |
| Loop não reconhecido como *counted* | Simplificar a forma do loop (evitar exceções/saltos complexos no corpo) | Pode exigir reestruturar o algoritmo |
| Profiler baseado em safepoint em produção | Trocar por profiler baseado em `perf_events`/JFR sem bias de safepoint | Nenhum — é estritamente melhor para este fim (Seção 11) |

```java
// ANTES: um lote de 100 ms inteiro em JNI — bloqueia qualquer safepoint pendente por até 100 ms
nativeProcessBatch(1_000_000);

// DEPOIS: mini-lotes de ~1 ms — a thread retorna ao Java com frequência,
// oferecendo pontos onde a JVM pode contabilizá-la como segura
for (int i = 0; i < 1000; i++) {
    nativeProcessMini(1_000);
    // ponto de retorno ao Java disponível aqui
}
```

O throughput total do trabalho nativo não muda — ainda são os mesmos 100 ms de processamento. O que muda é o **pior caso de TTSP**, que cai do tamanho do lote inteiro para o tamanho de um mini-lote.

### Checkpoint 3

> **Checkpoint:** durante uma investigação, você encontra em um relatório antigo a frase "o `RevokeBias` está causando os safepoints lentos do nosso serviço em JDK 25". Isso é plausível?

<details>
<summary>Resposta</summary>

Não. `RevokeBias` era a operação de revogação de biased locking. O biased locking foi desabilitado por default na JDK 15 (JEP 374) e teve seu código **removido** na JDK 18 (JDK-8256425). Em uma JVM JDK 25, essa operação não existe — não pode aparecer em nenhum log de safepoint. O relatório está descrevendo um comportamento de JDK 8–17, ou confundindo o nome da operação com outra coisa; a causa real precisa ser reinvestigada com `-Xlog:safepoint` no runtime atual.
</details>

---

## 7. Hands-on / Laboratório

### Objetivo

Observar e quantificar o impacto de safepoints em latência de aplicação, distinguindo sync time de tempo de operação, e observar diretamente o efeito do loop strip mining ao desligá-lo.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
CPU:      mínimo 2 núcleos
RAM:      mínimo 512 MB disponíveis
Tempo:    ~2 min por execução + 45 min de análise
```

### Aplicação de laboratório

**Listing 2.2.3-1 — `SafepointLab.java`**

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class SafepointLab {
    static volatile boolean stop = false;
    static final AtomicLong latencySum = new AtomicLong();
    static final AtomicLong latencyCount = new AtomicLong();
    static volatile long sink; // impede eliminação da soma por escape analysis

    // Simula JNI/FFM lento: nenhum ponto de retorno ao Java por ~50ms por iteração externa.
    static Thread nativeSimulator() {
        return new Thread(() -> {
            while (!stop) {
                long start = System.nanoTime();
                double acc = 0;
                while (System.nanoTime() - start < 50_000_000L) {
                    acc += Math.sqrt(Math.random()); // spin sem retorno — análogo a JNI sem poll
                }
                sink = (long) acc;
            }
        }, "native-simulator");
    }

    // Loop counted longo — para observar o efeito de -XX:-UseCountedLoopSafepoints.
    static Thread countedLoopThread() {
        return new Thread(() -> {
            while (!stop) {
                long sum = 0;
                for (int i = 0; i < Integer.MAX_VALUE; i++) {
                    sum += i;
                }
                sink = sum;
            }
        }, "counted-loop");
    }

    // Mede latência de uma operação trivial — qualquer atraso > 1ms é sinal de STW.
    static Thread latencyMeasurer() {
        return new Thread(() -> {
            while (!stop) {
                long t0 = System.nanoTime();
                try { Thread.sleep(1); } catch (InterruptedException e) { break; }
                long elapsed = System.nanoTime() - t0;
                latencySum.addAndGet(elapsed);
                latencyCount.incrementAndGet();
            }
        }, "latency-measurer");
    }

    public static void main(String[] args) throws Exception {
        String modo = args.length > 0 ? args[0] : "baseline";
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Modo: " + modo);

        Thread measurer = latencyMeasurer();
        measurer.start();

        Thread extra = switch (modo) {
            case "jni" -> nativeSimulator();
            case "counted-loop" -> countedLoopThread();
            default -> null;
        };
        if (extra != null) extra.start();

        // Força safepoints globais periódicos via thread dump (jcmd também serve).
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
        scheduler.scheduleAtFixedRate(() -> {
            try {
                java.lang.management.ManagementFactory.getThreadMXBean().getAllThreadIds();
            } catch (Exception ignored) { }
        }, 1, 1, TimeUnit.SECONDS);

        Thread.sleep(30_000);
        stop = true;
        scheduler.shutdown();
        if (extra != null) extra.join(2000);
        measurer.join(1000);

        long count = latencyCount.get();
        double avgMs = latencySum.get() / (double) count / 1e6;
        System.out.printf("Amostras: %d | Latência média: %.2fms (esperado sem STW: ~1.0ms)%n", count, avgMs);
    }
}
```

### Execução

```bash
javac SafepointLab.java

# Teste 1 — baseline, sem interferência
java -Xlog:safepoint=info:file=sp_baseline.log:uptime SafepointLab baseline

# Teste 2 — thread simulando JNI/FFM lento
java -Xlog:safepoint=info:file=sp_jni.log:uptime SafepointLab jni

# Teste 3 — loop counted longo, COM strip mining (default)
java -Xlog:safepoint=info:file=sp_loop_default.log:uptime SafepointLab counted-loop

# Teste 4 — o mesmo loop counted, SEM strip mining
java -XX:-UseCountedLoopSafepoints \
     -Xlog:safepoint=info:file=sp_loop_disabled.log:uptime \
     SafepointLab counted-loop
```

### Análise

```bash
for f in sp_baseline.log sp_jni.log sp_loop_default.log sp_loop_disabled.log; do
  echo "=== $f ==="
  grep "Reaching safepoint" "$f" | sed -E 's/.*Reaching safepoint: ([0-9]+) ns.*/\1/' | sort -n | tail -5
done
```

### O que esperar

Números absolutos dependem do hardware — o que importa é a **forma** do resultado, não o valor exato (Protocolo de Veracidade):

1. **Teste 1 (baseline):** sync time máximo baixo, na casa de poucos milissegundos.
2. **Teste 2 (JNI simulado):** sync time máximo próximo de 50 ms — o tamanho do spin sem retorno ao Java, e a latência média do `latency-measurer` visivelmente maior.
3. **Teste 3 (loop counted, strip mining ativo — default):** sync time máximo **baixo**, comparável ao baseline, mesmo com um loop de até ~2,1 bilhões de iterações rodando continuamente. Isto demonstra o mecanismo da Seção 4.2 na prática.
4. **Teste 4 (loop counted, `-XX:-UseCountedLoopSafepoints`):** sync time máximo **muito maior** que no Teste 3 — potencialmente a duração de uma passagem inteira do loop externo `while (!stop)`, já que o loop interno perde o poll no back-edge. A comparação 3 vs. 4 isola exatamente o efeito da flag.

> **Medido:** os números são o que **você** vai obter, não medições pré-colhidas. O ponto pedagógico do laboratório é a **comparação relativa** entre os testes 3 e 4 — ela é a evidência direta de que o strip mining, e não a ausência dele, é o comportamento do baseline 25.

### Critérios de sucesso

1. Teste 1: sync time máximo abaixo de alguns milissegundos.
2. Teste 2: sync time máximo próximo da duração do spin simulado (~50 ms).
3. Teste 3 vs. Teste 4: diferença de pelo menos uma ordem de grandeza no sync time máximo, com o Teste 4 sendo o pior caso.
4. Identificar corretamente, via `-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=<N>`, qual thread nomeada (`native-simulator` ou `counted-loop`) aparece na stack de threads lentas em cada cenário.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### 8.1 O safepoint invisível que quebrava o SLO de trading

*Sintoma:* SLO de `p99.9 ≤ 5 ms`; logs de G1 mostravam pausas máximas de 8 ms; JFR mostrava p99.9 real de 45 ms.

*Hipótese inicial:* GC mal ajustado — descartada rapidamente, porque nenhuma pausa individual de GC chegava perto de 37 ms.

*Medição:* habilitado `-Xlog:safepoint=info`. Comparando os safepoints do período do pico com os logs de GC do mesmo intervalo:

```
41.123: RevokeBias            [sync: 0ms  cleanup: 0ms  vmop: 1ms]     (histórico — pré-JDK18)
47.891: G1Evacuation          [sync: 3ms  cleanup: 1ms  vmop: 22ms]
52.456: RevokeBias            [sync: 28ms cleanup: 0ms  vmop: 0ms]  ← aqui
```

*Causa raiz:* uma das threads de processamento estava em uma chamada JNI de lote único, processando ~100 ms de dados de mercado sem retornar ao código Java. O safepoint pendente (naquele runtime, ainda pré-JDK 18, uma revogação de biased locking) precisou esperar essa thread inteira.

*Solução:* reestruturação do processamento nativo em mini-lotes de ~1 ms, retornando ao Java entre eles (padrão da Seção 6.2).

*Impacto medido:* TTSP máximo caiu de 28 ms para menos de 1 ms; p99.9 do serviço caiu de 45 ms para 6 ms.

*Lição metodológica:* o log de GC só reporta o que o GC fez, não quanto tempo ele esperou para começar. Quando a diferença entre p99 medido e o que o GC log explica é grande, `-Xlog:safepoint` é o próximo passo — antes de qualquer ajuste de heap ou coletor.

### 8.2 O profiler que mentiu sobre o hot path

*Sintoma:* um time otimizando um serviço de serialização via profiler baseado em amostragem em safepoint via `jstack` periódico via reportava 60% do tempo em `JsonParser.readValue()`. Duas semanas de otimização no parser Jackson não moveram o ponteiro de latência.

*Hipótese revisada:* um colega suspeitou de safepoint bias e rodou async-profiler (baseado em `perf_events`, sem depender de safepoint) sobre a mesma carga:

```
60% → StringBuffer.append()   (concatenação em loop — hot path real)
25% → JsonParser.readValue()
15% → outros
```

*Causa raiz:* o loop de concatenação de strings era compilado como um loop *counted* extremamente apertado. Com poucos polls por unidade de tempo (agrupados por faixa, Seção 4.2), o profiler baseado em safepoint amostrava desproporcionalmente pouco esse trecho — ele só "vê" código no instante em que a thread já está parada em um safepoint, e esse instante coincidia sistematicamente com o `JsonParser`, que tinha polls mais frequentes por chamar métodos com mais frequência.

*Solução:* substituição da concatenação por `StringBuilder` pré-alocado.

*Impacto medido:* redução de 55% no tempo total de processamento — o ganho estava exatamente onde o profiler correto apontou, e não onde o profiler enviesado apontava.

*Lição metodológica:* qualquer profiler cuja amostragem dependa de a thread estar parada em um safepoint sofre do mesmo viés estrutural, independentemente de quão preciso pareça o percentual reportado. A ferramenta certa (Seção 11) evita o problema por construção, não por calibração.

---

## 9. Anti-patterns

### 9.1 Confiar apenas nos logs de GC para medir STW

Logs de GC reportam a operação, não o sync time. Em sistemas com threads JNI/FFM lentas, o sync time pode dominar o STW total.

```bash
# INCOMPLETO — só mostra o tempo de operação
-Xlog:gc

# COMPLETO — mostra sync + operação + cleanup
-Xlog:safepoint=info:file=sp.log:uptime
```

### 9.2 Profilers baseados em safepoint em produção

Ferramentas que amostram pilhas via safepoint (incluindo variações de `jstack` periódico) introduzem dois problemas simultâneos: o resultado sofre de safepoint bias (Seção 8.2), e cada amostra é, ela própria, um novo safepoint — o profiler afeta o que está medindo. Em produção, prefira async-profiler (`perf_events`) ou, no baseline 25, o JFR com amostragem que não dependa de parar a thread em um poll (Seção 11).

### 9.3 Prescrever `-XX:+UseCountedLoopSafepoints` como correção

Já default `true` desde a JDK 10 (Seção 4.2). Recomendá-la como correção para TTSP alto não muda nenhum comportamento — é exatamente o item 25 da Lista de Caça ao Folclore do meta-prompt deste curso, e o risco é pior do que uma flag que simplesmente não existe: ela é aceita em silêncio, dá a sensação de que algo foi corrigido, e a causa real segue sem diagnóstico.

### 9.4 Citar `UseThreadLocalHandshakes` ou `RevokeBias` como comportamento atual

Ambos pertencem a versões anteriores à JDK 15 e à JDK 18, respectivamente (Seções 4.3 e 4.4). No baseline 25, a primeira derruba o boot da JVM se usada; a segunda não existe como operação. Qualquer diagnóstico apoiado nelas está datando o material errado.

### 9.5 `Thread.sleep(0)` como substituto de checagem de safepoint

```java
// Thread.sleep(0): comportamento NÃO especificado quanto a checar safepoint —
//                  não conte com isso para "forçar" um ponto seguro.
// Thread.yield():  garante checagem de safepoint e permite outras threads executarem.
// Thread.onSpinWait(): hint de spin-wait para a CPU — não é ponto de safepoint.
```

### 9.6 Tratar `-XX:GuaranteedSafepointInterval` como estava documentado em material pré-23

Em versões anteriores à JDK 23, um safepoint era forçado periodicamente a cada `GuaranteedSafepointInterval` (default 1.000 ms), mesmo sem nenhuma operação pendente. **Desde a JDK 23, o default é `0`** — sem forçamento periódico. Um sistema migrado de uma JDK anterior para o baseline 25 pode apresentar um padrão de safepoints diferente do observado antes, e isso não é, por si só, sinal de regressão.

---

## 10. Checklist Operacional

### Instrumentação

- [ ] `-Xlog:safepoint=info` habilitado com rotação, `time` **e** `uptime` (mesma prática do Módulo 1.3.1)
- [ ] JFR configurado com `settings=profile` ao investigar, capturando `jdk.ExecuteVMOperation` e `jdk.SafepointStateSynchronization`
- [ ] Defaults de flag conferidos no runtime real via `-XX:+PrintFlagsFinal -version`, nunca assumidos de memória

### Diagnóstico

- [ ] Sync time somado separadamente do tempo de operação para o período do incidente
- [ ] Comparação entre o que `-Xlog:gc` reporta e o que `-Xlog:safepoint` reporta para o mesmo intervalo
- [ ] `-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=<N baixo>` usado para identificar a thread específica que atrasa
- [ ] Verificado se a thread lenta está em JNI/FFM, em um loop não reconhecido como *counted*, ou em um loop *counted* com corpo caro por faixa

### Antes de propor uma correção

- [ ] Confirmado que a flag proposta **não** é já o default (Seção 9.3) — `-XX:+PrintFlagsFinal` no runtime alvo
- [ ] Se a causa é JNI/FFM, desenhado o mini-batching com tamanho de lote mensurável antes/depois
- [ ] Se a causa é profiling, confirmado que a ferramenta usada em produção não depende de amostragem em safepoint

---

## 11. Deep Dive

### Por que async-profiler não sofre de safepoint bias

Async-profiler amostra via `perf_events` do Linux (`SIGPROF` ou `perf_event_open`), que interrompe a thread em **qualquer** instrução, independentemente de haver um poll de safepoint ali. Isso elimina o viés estrutural descrito na Seção 8.2 — o profiler não depende de a JVM já estar parada para observar onde a thread está.

```bash
./profiler.sh -e cpu -d 30 -f cpu_profile.html <pid>
```

> **Específico de versão (JDK 25):** o JFR ganhou, neste baseline, o **CPU-Time Profiling** (JEP 509), experimental e restrito a Linux, que amostra por tempo de CPU da thread em vez de depender de safepoints — na mesma família de solução do async-profiler, mas entregue como parte do próprio JDK. Por ser experimental, ele exige habilitação explícita e não substitui a validação em produção com uma ferramenta madura; trate-o como uma opção emergente a acompanhar, não como o padrão do módulo. `[verificar: nome exato do evento JFR exposto por essa feature na build específica que você estiver usando — confira com `jfr configure` ou `jfr metadata` no seu runtime antes de depender de um nome de campo.]`

### O custo residual de um safepoint "vazio"

Mesmo quando nenhuma operação de safepoint está pendente, cada poll inserido pelo JIT tem um custo — uma leitura de memória. Em código extremamente quente, esse custo é mensurável, ainda que pequeno (ordem de um ciclo, com alta probabilidade de acerto em L1). É exatamente esse custo residual, multiplicado por bilhões de iterações, que motivou o loop strip mining: mover o poll para fora do loop interno reduz esse overhead junto de reduzir o TTSP — os dois objetivos coincidem, o que explica por que a otimização foi adotada como default e não como opt-in.

### O papel de `-XX:LoopStripMiningIterShortLoop`

Loops muito curtos (poucas iterações por natureza) não se beneficiam de strip mining — o overhead de gerenciar duas faixas aninhadas supera o ganho. `-XX:LoopStripMiningIterShortLoop` (default 10) define o limiar abaixo do qual o C2 não aplica a transformação, mantendo o comportamento simples de poll por iteração para loops que, de qualquer forma, terminam rápido.

---

## 12. Exercícios

### Básico

**B1 — Lendo o log de safepoint**

Rode o `SafepointLab` no modo `jni` e extraia, do `sp_jni.log`, os cinco maiores valores de "Reaching safepoint". Eles se aproximam do valor esperado (~50 ms)? Por quê esse é o valor esperado, e não o tempo total de execução do programa?

**B2 — Distinguindo sync de operação**

Para uma linha qualquer do log gerado no Teste 1 (baseline), identifique os três componentes (`Time since last`, `Reaching safepoint`, `At safepoint`, `Total`) e explique o que cada um mede.

### Intermediário

**I1 — Strip mining na prática**

Compare os logs dos Testes 3 e 4 do laboratório (Seção 7). Quantas vezes maior é o sync time máximo do Teste 4 em relação ao Teste 3? O resultado é consistente com o mecanismo descrito na Seção 4.2?

**I2 — Por quê**

Por que uma thread em código JNI pode atrasar um GC pendente, mesmo que o GC não tenha nada a ver com o que aquela thread está processando?

**I3 — O que aconteceria se**

Um desenvolvedor adiciona `nativeProcessMini()` a cada 10.000 iterações em vez de a cada 1.000 num loop de processamento nativo de longa duração, dobrando o tamanho de cada mini-lote em relação ao recomendado. O que acontece com: (a) o TTSP máximo contribuído por essa thread; (b) o overhead de transição JNI/FFM por segundo de processamento?

### Avançado

**A1 — Diagnóstico completo**

Você tem um serviço com SLO de `p99 ≤ 10 ms`, usando FFM para processamento de dados em lotes de 150 ms. Descreva: (a) por que esse desenho viola o SLO mesmo com pausas de GC de 5 ms; (b) o procedimento exato de diagnóstico em produção (comandos, nesta ordem); (c) como você reestruturaria o código nativo sem sacrificar o throughput total.

**A2 — JFR programático**

Usando o esqueleto de código da Seção 5.2, escreva a extensão que calcula, por operação (`jdk.ExecuteVMOperation`), o percentual do tempo total de safepoint atribuível a cada uma. Que decisão de investigação essa distribuição orienta?

---

<details>
<summary>Gabarito comentado</summary>

**B1:** Os valores devem se aproximar de 50.000.000 ns (50 ms) — o tamanho do spin sem retorno ao Java simulado em `nativeSimulator()`. O valor esperado não é o tempo total do programa (30 s) porque "Reaching safepoint" mede apenas o tempo de **uma** sincronização — do pedido de safepoint até a thread lenta retornar e ser contabilizada —, não o tempo acumulado de todas as sincronizações do programa inteiro.

**B2:** `Time since last` é o intervalo desde o safepoint anterior (indica frequência, não custo); `Reaching safepoint` é o sync time (TTSP da thread mais lenta); `At safepoint` é o tempo de execução da operação em si; `Total` é a soma sentida pela aplicação (aproximadamente `Reaching safepoint + At safepoint`, mais um cleanup tipicamente pequeno).

**I1:** Espera-se uma diferença de pelo menos uma ordem de grandeza, com o Teste 4 (`-XX:-UseCountedLoopSafepoints`) apresentando sync time muito maior — potencialmente a duração de uma passagem quase completa do loop de `Integer.MAX_VALUE` iterações, já que sem a flag o poll deixa de estar disponível no back-edge do loop interno. O resultado é consistente com a Seção 4.2: o strip mining move o poll para o loop externo (por faixa), e desligá-lo remove essa garantia, expondo o comportamento pré-JDK 10 sob demanda.

**I2:** O protocolo de safepoint exige que **todas** as threads necessárias confirmem estar em estado seguro antes de a operação (o GC, neste caso) começar — é assim que a JVM garante uma visão consistente do heap para enumerar roots. Uma thread em código nativo não tem poll disponível: o código é opaco para o JIT, que não pode inserir instruções ali. A JVM sinaliza a intenção, mas só pode contabilizar aquela thread como seguraquando ela **retorna** ao código gerenciado. Enquanto isso não acontece, todas as outras threads que já confirmaram ficam esperando — mesmo que o trabalho da thread JNI não tenha relação nenhuma com o objeto sendo coletado.

**I3:** (a) O TTSP máximo contribuído por essa thread tende a **dobrar**, porque o pior caso passa a ser o tempo de processar 10.000 unidades de trabalho nativo em vez de 1.000, antes do próximo retorno ao Java. (b) O overhead de transição JNI/FFM por segundo **cai pela metade**, porque há metade das transições no mesmo volume total de trabalho. É o mesmo trade-off da Tabela 2.2.3-4: lotes maiores reduzem overhead de transição e aumentam o pior caso de TTSP; a escolha do tamanho de lote é uma negociação entre os dois, calibrada pelo SLO de latência do sistema, não por um valor universal.

**A1:** (a) Durante os 150 ms de cada lote FFM, qualquer safepoint pendente (incluindo GC) tem sync time de até 150 ms, porque a thread FFM não retorna ao Java nesse intervalo. Esse sync time se soma ao p99 de **todas** as requisições em voo naquele momento — mesmo que a pausa de GC reportada seja de apenas 5 ms, o STW total sentido é 5 ms + até 150 ms de sync. (b) Procedimento: `-Xlog:safepoint=info:file=sp.log:uptime` para confirmar que o sync time domina; `-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=<valor baixo, ex. 20ms>` para capturar a stack da thread FFM especificamente; correlacionar os timestamps de sync alto com os timestamps de início/fim dos lotes de 150 ms na aplicação. (c) Reestruturar o lote de 150 ms em mini-lotes de ~1–2 ms, seguindo o padrão da Seção 6.2 — o throughput total do processamento nativo permanece o mesmo (150 ms de trabalho por lote lógico), mas o TTSP máximo cai para a ordem de um mini-lote, e o p99 passa a ser dominado pela pausa de GC (5 ms) mais um mini-lote (1–2 ms), dentro do SLO de 10 ms.

**A2:** A extensão acumula, por `operation`, a soma das durações (`getDuration().toMillis()`) num `Map<String, Long>` separado do `LongSummaryStatistics` já usado para max/avg, e divide cada soma pela soma total de todas as operações para obter o percentual. A decisão que essa distribuição orienta é **onde investir a investigação primeiro**: se `G1CollectForAllocation` domina o tempo total de safepoint, o problema é de GC (volte ao Módulo 1.3.1/2.3.1); se `Deoptimize` domina, o problema é de estabilidade de compilação (Módulo 2.4.2); se nenhuma operação de VM domina, mas o sync time é alto mesmo assim, a causa provavelmente não está na operação — está numa thread específica atrasando a sincronização, e o próximo passo é `-XX:+SafepointTimeout`, não mais análise de JFR por operação.

</details>

---

## 13. Resumo Executivo

- **STW total = sync time + tempo de operação + cleanup.** O log de GC só reporta o segundo termo. Quando a latência sentida excede o que o log de GC explica, `-Xlog:safepoint` é o próximo passo.
- **Safepoint global e Thread-Local Handshake (JEP 312, JDK 10) são mecanismos diferentes.** GC, deoptimização em massa, heap dump e thread dump exigem safepoint global; deoptimização/inspeção de uma única thread usa handshake e não afeta as demais.
- **Loop strip mining, com `-XX:+UseCountedLoopSafepoints` default `true` desde a JDK 10, é o mecanismo real por trás da "armadilha dos loops counted".** Loops *counted* reconhecidos pelo C2 têm o poll movido para o back-edge do loop externo, em faixas de `-XX:LoopStripMiningIter` (default 1.000) iterações — não a ausência de poll. Prescrever a flag como correção não faz nada, porque ela já está ligada.
- **`-XX:+UseThreadLocalHandshakes` não existe no baseline 25** — foi removida na JDK 15. **`RevokeBias` também não existe** — biased locking foi desabilitado por default na JDK 15 (JEP 374) e removido do código na JDK 18 (JDK-8256425); as duas datas são frequentemente confundidas.
- **`-XX:GuaranteedSafepointInterval` mudou de default 1.000 ms para `0` na JDK 23** — sistemas migrados de JDKs anteriores podem ver um padrão de safepoints periódicos diferente, sem que isso seja regressão.
- **Os campos reais dos eventos JFR de safepoint** estão em `jdk.SafepointStateSynchronization` (`safepointId`, `initialThreadCount`, `runningThreadCount`, `iterations`) e `jdk.ExecuteVMOperation` (`operation`, mais a duração padrão do evento) — não em um único evento com campos combinados inventados por plausibilidade.
- **Profilers baseados em safepoint sofrem de safepoint bias:** código com polls infrequentes (loops *counted*, por faixa) fica sub-representado. async-profiler (`perf_events`) e, experimentalmente na JDK 25, o JFR CPU-Time Profiling (JEP 509, Linux) evitam esse viés por não dependerem de a thread estar parada em um safepoint.
- **A causa mais comum e mais impactante de TTSP alto em produção é código JNI/FFM que processa um lote inteiro sem retornar ao Java.** Mini-batching reduz o pior caso de TTSP ao custo de mais transições JNI/FFM — um trade-off explícito, calibrado pelo SLO de latência.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.3.1

Este módulo aprofundou o protocolo de safepoint que o Módulo 1.3.1 introduziu apenas como pré-requisito para entender pausas de GC. O **Módulo 2.3.1 — G1GC Internals** retoma esse vocabulário no contexto específico do G1: como as fases de marcação concorrente (`Concurrent Start`, `Remark`, `Cleanup`) usam safepoints globais curtos intercalados com trabalho concorrente, e como o sync time investigado aqui se soma diretamente ao tempo de pausa reportado no log de GC.

### O que você aprenderá

- Como o G1 minimiza o número e a duração dos safepoints globais que precisa, movendo o máximo de trabalho possível para fases concorrentes.
- A relação entre regiões, humongous objects e o tempo de uma pausa de evacuação — e onde o sync time investigado neste módulo se encaixa nessa conta.
- Como `-XX:MaxGCPauseMillis` interage com o tamanho da young generation, e por que reduzir o alvo pode ter efeito contraintuitivo.

### Evolução de conhecimento

**Tabela 2.2.3-5 — Do mecanismo à aplicação em G1**

| Conceito em 2.2.3 | Como evolui em 2.3.1 |
|---|---|
| Sync time vs. tempo de operação | Decomposto por fase da pausa de G1 (`-Xlog:gc+phases`) |
| Safepoint global para GC | Contextualizado dentro do ciclo completo de marcação concorrente do G1 |
| TTSP e threads JNI/FFM lentas | Reconhecido como componente do `Evacuate Collection Set` quando presente |
| `-XX:+SafepointTimeout` | Complementado por métricas específicas de G1 para achar a causa de uma pausa longa |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Nitsan Wakart — "Safepoints: Meaning, Side Effects and Overheads" (2015), psy-lob-saw.blogspot.com/2015/12/safepoints.html | Blog | A análise mais completa e citada sobre o mecanismo de safepoint em HotSpot; fonte primária deste módulo. |
| JEP 158 — "Unified JVM Logging" | JEP | A base do `-Xlog:safepoint` usado ao longo de todo o módulo, disponível desde a JDK 9. |
| JEP 312 — "Thread-Local Handshakes" | JEP | Design e motivação original dos handshakes por thread, incluindo o contexto histórico de biased locking. |
| JEP 374 — "Deprecate and Disable Biased Locking" | JEP | A depreciação (JDK 15) — não a remoção, que é JDK-8256425 (JDK 18). Ler os dois lado a lado evita a confusão do item 9 da Lista de Caça ao Folclore. |
| Gil Tene — talk "How NOT to Measure Latency" e material de HdrHistogram | Talk/ferramenta | Distinção entre pausa reportada e latência sentida — o mesmo princípio metodológico aplicado a safepoints neste módulo. |
| Brendan Gregg — *async-profiler* (GitHub) | Ferramenta | Documentação do profiler sem safepoint bias citado na Seção 11. |
| OpenJDK — `src/hotspot/share/runtime/safepoint.cpp` | Source | Implementação do protocolo de safepoint global descrito na Seção 3 (layout de repositório pós-JDK 9). |

---

## Changelog da Reescrita

Lista do que mudou nesta reescrita, por quê, e a severidade do achado original (relatório de auditoria completo em `reviews/2.2.3.md`):

- **Referência canônica do topo corrigida.** Estava atribuída a Aleksey Shipilëv com URL `blog.shipilev.net` (404). A fonte real é **Nitsan Wakart**, "Safepoints: Meaning, Side Effects and Overheads", `psy-lob-saw.blogspot.com/2015/12/safepoints.html`. — **Bloqueante.**
- **Código JFR da Seção 5.2 reescrito com campos reais.** O original lia `operation` e `totalTimeToReachSafepoint` do evento `jdk.SafepointStateSynchronization` — nenhum dos dois campos existe nesse evento; o código lançaria `NoSuchFieldException` em runtime. Corrigido para usar `jdk.ExecuteVMOperation` (campo `operation` + duração padrão do evento) e `jdk.SafepointStateSynchronization` (campos reais: `safepointId`, `initialThreadCount`, `runningThreadCount`, `iterations`). — **Bloqueante.**
- **Datação de `-Xlog:safepoint` corrigida de "JDK 17+" para "JDK 9+"** (unified logging, JEP 158), com nota sobre a deprecação de `-XX:+PrintSafepointStatistics` na JDK 11 e sua conversão na JDK 12. — **Bloqueante.**
- **Default de `-XX:GuaranteedSafepointInterval` corrigido:** a mudança de 1.000 ms para `0` ocorreu na **JDK 23**, não na JDK 15 — erro de quatro versões majors, relevante porque o baseline do curso é a JDK 25. — **Bloqueante.**
- **Remoção da apresentação de `-XX:+UseThreadLocalHandshakes` como flag configurável na JDK 21/25.** Ela foi removida na JDK 15; usá-la impede a JVM de subir (`Unrecognized VM option`). A tabela de flags da Seção 6.2 original foi eliminada e substituída pela Tabela 2.2.3-4, orientada a causas, não a uma lista de flags obsoletas. — **Bloqueante.**
- **Atribuição de JEP 374 corrigida.** A JEP 374 é a **depreciação e desabilitação por default** do biased locking (JDK 15); a **remoção efetiva do código** é JDK-8256425 (JDK 18) — exatamente o par de datas usado como contraexemplo canônico no próprio meta-prompt deste curso (Camada 8). O módulo original atribuía a remoção à JEP 374. — **Bloqueante.**
- **Adicionado o mecanismo de loop strip mining + `-XX:+UseCountedLoopSafepoints`** (Seção 4.2) como causa raiz real por trás da "armadilha dos loops counted", com callout de Armadilha dedicado, checkpoint de verificação e um cenário de laboratório novo (Testes 3 e 4 da Seção 7) que isola o efeito da flag na prática. O módulo original mencionava a armadilha sem nomear o mecanismo — item 25 da Lista de Caça ao Folclore do meta-prompt (flag que virou default, JDK 10). — **Bloqueante — ausência de conteúdo central do módulo.**
- **Caminho de source do OpenJDK corrigido** de `hotspot/src/share/vm/runtime/safepoint.cpp` (layout pré-JDK 9) para `src/hotspot/share/runtime/safepoint.cpp` (layout do repositório unificado, vigente desde a JDK 9 e no baseline 25). — **Bloqueante.**
- **Os dois casos reais da Seção 8 rotulados explicitamente** como "caso composto para fins didáticos, baseado em padrões recorrentes", conforme o Protocolo de Veracidade — não tinham citação nem rótulo no original. — **Bloqueante.**
- **Citação "Gil Tene — Understanding Pause Times (QCon 2012)" removida.** Evento e ano não puderam ser confirmados e a combinação é do mesmo padrão de risco do item 24 da Lista de Caça ao Folclore (citação de talk/conferência com dados fabricados). Substituída pela citação genérica e já verificada no Anexo B do meta-prompt ("How NOT to Measure Latency"). — **Refinamento preventivo, não listado nos 8 achados originais.**
- **Estrutura migrada do template de 11 seções para as 14 seções da Camada 6** (Contexto e Motivação, Fundamentos Conceituais, Base Teórica, Funcionamento na JVM, Ferramentas e Instrumentação, Metodologia Prática, Hands-on, Casos Reais, Anti-patterns, Checklist Operacional, Deep Dive, Exercícios, Resumo Executivo, Próximo Módulo). — **Importante — estrutural.**
- **Callouts convertidos para o padrão sem emoji da Camada 9** (`Armadilha`, `Insight`, `Medido`, `Específico de versão`, `Fonte primária`), substituindo os prefixos de emoji (`📚`, `⚠️`) do original. — **Refinamento.**
- **Adicionados objetivos de aprendizagem e três checkpoints intermediários com resposta**, não exigidos pelos achados originais, mas incluídos a pedido para melhorar a navegação pedagógica do módulo.
