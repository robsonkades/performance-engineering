# Módulo 2.5.1 — Lock Inflation: do Fast-Lock ao Monitor Pesado

> **Pré-requisitos:** módulos 1.5.1 (JMM Foundations), 1.5.2 (Threads e Virtual Threads)
> **Tempo estimado:** 5 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot) — `LockingMode` default = `LM_LIGHTWEIGHT` (valor 2)

## Objetivos de Aprendizagem

Ao final deste módulo, você será capaz de:

- Descrever os três estados de lock de um objeto Java no HotSpot atual (unlocked, fast-locked, inflated) e como cada um é representado no mark word e na `LockStack` da thread sob `LM_LIGHTWEIGHT`.
- Explicar o processo de lock inflation sob `LM_LIGHTWEIGHT`, incluindo por que o `ObjectMonitor` recém-criado usa o marcador `ANONYMOUS_OWNER` antes de a posse ser formalmente reivindicada.
- Diagnosticar contenção de lock em produção mapeando corretamente estado de thread → evento JFR (`JavaMonitorEnter`, `JavaMonitorWait`, `ThreadPark`), inclusive em aplicações com virtual threads.
- Escolher entre `synchronized`, `ReentrantLock`, `StampedLock`, `ConcurrentHashMap` e `LongAdder` a partir do perfil real de contenção, não de folclore.
- Situar `LM_LEGACY`, `LM_MONITOR` e Biased Locking como capítulos históricos do HotSpot — não como comportamento do baseline do curso.
- Explicar por que `synchronized` deixou de causar pinning de virtual threads a partir do JDK 24 (JEP 491) e como isso se conecta ao `ObjectMonitor` estudado aqui.

---

## 1. Contexto e Motivação

> Caso composto para fins didáticos, baseado em padrões recorrentes de contenção de lock em pipelines de agregação de métricas — não é a transcrição de um incidente específico.

Um serviço de agregação de métricas processava 500.000 eventos/segundo com 32 threads de trabalho. A CPU do host estava em 80% de utilização — headroom aparente para crescer. Projetando o dobro de tráfego para o trimestre seguinte, a equipe de plataforma dobrou o pool para 64 threads, esperando aproximar o throughput de 1.000.000 eventos/segundo (escalonamento linear a partir da baseline de 32 threads).

O resultado foi bem diferente: throughput subiu para apenas 575.000 eventos/segundo — um ganho de 75.000 eventos/segundo sobre os 500.000 esperados de aumento (15% de eficiência sobre o incremento planejado) — e a CPU foi a 95% de utilização. Mais CPU consumida, quase nenhum trabalho útil a mais.

Um `jstack` tirado durante o pico mostrava o mesmo padrão repetido em 57 das 64 threads:

```
"worker-47" #58 daemon prio=5 os_prio=0 tid=0x... nid=0x... waiting for monitor entry [0x...]
   java.lang.Thread.State: BLOCKED (on object monitor)
        at com.example.metrics.MetricsAggregator.record(MetricsAggregator.java:42)
        - waiting to lock <0x000000070ff12345> (a java.util.HashMap)
        at com.example.metrics.IngestWorker.run(IngestWorker.java:88)
```

Uma sessão de JFR de 60 segundos, agregada por classe travada, confirmou a escala do problema:

| Evento | Classe travada | Tempo total bloqueado (soma entre threads) | Threads afetadas |
|---|---|---|---|
| `jdk.JavaMonitorEnter` | `java.util.HashMap` | 51,2 s de 60 s de wall time agregado | 57 / 64 |

Mais de 85% do tempo das threads de ingestão era gasto **esperando para entrar em uma seção `synchronized`**, não processando eventos. Adicionar threads havia aumentado a fila de espera por um recurso serializado, não o throughput — o efeito clássico previsto pela teoria de filas (Módulo 2.1.2) quando se dobra o número de competidores por um servidor único sem dobrar sua capacidade de atendimento.

A investigação revelou um `HashMap<String, Counter>` compartilhado pelas 64 threads, protegido por um único bloco `synchronized`. Com 32 threads, o lock passava a maior parte do tempo desbloqueado — baixa probabilidade de duas threads colidirem no mesmo instante. Dobrar para 64 threads não dobra a contenção linearmente: dobra o número de competidores por um ponto de serialização único, empurrando o sistema para o regime não linear.

A correção: particionar o mapa em 64 shards, cada um com seu próprio lock (equivalente, na prática, a usar `ConcurrentHashMap`). Contenção caiu a níveis desprezíveis. Throughput final: **≈990.000 eventos/segundo com 64 threads** — uma eficiência de escalonamento de **99%** em relação à projeção linear de 1.000.000 eventos/segundo (990.000 ÷ 1.000.000), contra os 15% de eficiência da tentativa inicial.

Para diagnosticar esse tipo de problema — e para saber quando "adicionar threads" é a resposta errada — é preciso entender como o HotSpot representa e promove o estado de lock de um objeto internamente: do estado mais leve ao monitor pesado, e o que muda entre o mecanismo atual e o que ele substituiu.

> **Fonte primária:** JEP 374 (Deprecate and Disable Biased Locking); JEP 491 (Synchronize Virtual Threads without Pinning); OpenJDK source, `src/hotspot/share/runtime/synchronizer.cpp` (interface pública de sincronização) e `src/hotspot/share/runtime/lightweightSynchronizer.cpp` (implementação do mecanismo atual, `LM_LIGHTWEIGHT`); JDK-8334299 (depreciação de `LM_LEGACY`/`LM_MONITOR`).

---

## 2. Fundamentos Conceituais

Todo objeto Java carrega, implicitamente, um **lock intrínseco** (também chamado de *monitor lock*) — não é um campo visível, é um conjunto de bits no cabeçalho do objeto (o **mark word**) mais, potencialmente, uma estrutura auxiliar alocada pela JVM sob demanda. `synchronized` é a sintaxe que aciona esse lock; você nunca instancia um "lock intrínseco" diretamente.

Três termos que este módulo usa com precisão, porque são frequentemente confundidos:

- **Lock** — o conceito abstrato de exclusão mútua sobre uma seção crítica. É uma propriedade que você projeta: "este trecho de código não pode ser executado por duas threads ao mesmo tempo para o mesmo objeto."
- **Monitor** — a construção de Hoare/Brinch Hansen que combina exclusão mútua com variáveis de condição (`wait`/`notify`). Todo objeto Java é, em potencial, um monitor.
- **`ObjectMonitor`** — a struct concreta em C++ que o HotSpot aloca **apenas quando o monitor precisa de fato de fila de espera, condição ou detecção de posse persistente** — ou seja, quando o lock é *inflado*. Ter um monitor lógico (todo objeto tem) não implica ter um `ObjectMonitor` físico alocado (a maioria dos objetos, na maior parte do tempo, não tem).

Essa distinção entre "todo objeto pode ser um monitor" e "a maioria dos objetos nunca paga o custo de ter um" é o motivo de existir mais de um estado de lock. O HotSpot representa o estado de sincronização de um objeto em um espectro de três pontos, do mais barato ao mais caro:

1. **Unlocked** — ninguém detém o lock. Custo de leitura: zero: é só um padrão de bits no mark word.
2. **Fast-locked** — uma thread detém o lock, sem que nenhuma outra tenha tentado adquiri-lo enquanto isso. Sob o mecanismo atual (`LM_LIGHTWEIGHT`), representado por uma troca de duas bits de tag no mark word mais uma entrada na `LockStack` privada da thread dona. Historicamente (`LM_LEGACY`, ver Seção 4.3), esse mesmo estado era chamado de **thin lock** e representado de forma diferente — com um ponteiro embutido no mark word.
3. **Inflated** — o lock foi promovido a um `ObjectMonitor` completo, com fila de entrada, conjunto de espera e contagem de reentrância. Acontece quando há contenção real, quando `wait()`/`notify()` são usados, ou quando a estrutura leve não comporta mais o caso (Seção 11).

Um ponto de confusão comum: **thread em estado `BLOCKED` não significa necessariamente lock antigo/pesado por natureza** — significa que o lock **já foi promovido a inflated**, porque só um `ObjectMonitor` sabe enfileirar e bloquear uma thread de forma ordenada. Sob `LM_LIGHTWEIGHT`, a via rápida (fast-locked) não tem capacidade de fila própria: qualquer contenção real dispara inflação como consequência, não como opção. Guarde esse encadeamento — ele é a espinha da Seção 4: **contenção observável implica inflação já ocorrida.**

Outro par a não confundir: **"lock inflation"** (promoção da representação interna de um lock, tema deste módulo) não tem relação com **"lock upgrade"** no sentido de `StampedLock`/`ReadWriteLock` (converter um read lock em write lock). São mecanismos completamente diferentes que por acaso compartilham vocabulário coloquial de "subir de nível."

> **Checkpoint:** antes de seguir para a Seção 3, você consegue explicar, sem consultar o texto, por que uma thread em `BLOCKED` implica necessariamente que o objeto já tem um `ObjectMonitor` alocado? Se a resposta não estiver clara, releia o parágrafo anterior antes de avançar — o resto do módulo depende dessa peça.

---

## 3. Base Teórica

### 3.1 Máquina de estados do lock

```mermaid
stateDiagram-v2
    [*] --> Unlocked
    Unlocked --> FastLocked: CAS tag 01→00\n(push no LockStack da thread)
    FastLocked --> Unlocked: CAS tag 00→01\n(pop do LockStack, sem contenção)
    FastLocked --> Inflated: CAS de outra thread falha (contenção)\nOU wait() chamado\nOU LockStack cheio (>8 entradas)
    Inflated --> Inflated: owner muda de thread\n(estrutura ObjectMonitor permanece)
    Inflated --> Inflated: deflação assíncrona periódica\n(ver Seção 11) — não é o caminho normal
```

O diagrama tem uma assimetria deliberada: existem duas setas saindo de `Unlocked` e `FastLocked` para frente, mas nenhuma seta de retorno de `Inflated` para `FastLocked`. Isso não é uma simplificação — é o comportamento real no caminho comum. A JVM não desfaz uma inflação no momento em que o último competidor sai; ela mantém o `ObjectMonitor` associado ao objeto e o devolve a um free-list apenas em uma passada de **deflação assíncrona** separada, tratada em profundidade na Seção 11 (Deep Dive).

### 3.2 Codificação de bits: por que dois bits bastam

O mark word reserva 2 bits de tag para o estado de lock — 4 combinações possíveis, e o HotSpot usa as 4:

| Tag (bits 0-1) | Estado | `LM_LIGHTWEIGHT` (atual, JDK 25) | `LM_LEGACY` (histórico) |
|---|---|---|---|
| `01` | Unlocked / normal | hash code (31 bits) + age (4 bits) | idêntico |
| `00` | Locked | Sem ponteiro embutido; hash/age preservados no próprio mark word; posse determinada pela `LockStack` da thread | Ponteiro para um *lock record* (`BasicObjectLock`) alocado no stack da thread dona; hash/age movidos para o *displaced header* dentro desse record |
| `10` | Inflated (monitor) | Ponteiro para `ObjectMonitor`; `_owner` pode ser `ANONYMOUS_OWNER` transitoriamente (Seção 4.4) | Ponteiro para `ObjectMonitor`; `_owner` é sempre um `JavaThread*` real desde a inflação (a thread dona já era conhecida via o lock record) |
| `11` | Marcado para GC | Usado durante certas fases de GC (ex.: forwarding pointer); sem relação com o estado de lock | idêntico |

A linha central da tabela é a diferença estrutural que este módulo existe para ensinar: `LM_LEGACY` embutia um ponteiro de heap-object para memória de stack de uma thread específica diretamente no mark word. `LM_LIGHTWEIGHT` nunca faz isso — a informação de posse migra para uma estrutura *side* (a `LockStack`), e o mark word só alterna duas bits de tag mantendo o resto do word intacto.

### 3.3 Custo relativo: por que a troca importa

O motivo de existir uma via rápida não é estético — é a hierarquia de custo de acesso a memória e sincronização, a mesma que rege qualquer decisão de hardware-awareness deste curso (Pilar 7):

| Operação | Ordem de grandeza (ilustrativa — meça no seu hardware) | Por quê |
|---|---|---|
| Load simples do mark word | ~1 ciclo (cache hit em L1) | Sem necessidade de atomicidade — ninguém mais escreve nesse endereço no instante |
| CAS sem contenção (fast-lock) | Poucos ciclos a dezenas de ciclos | Instrução atômica com fence de memória; a cache line já está no estado exclusivo do core |
| CAS sob contenção (cache line disputada) | Dezenas a centenas de ciclos | Invalidação/reaquisição de cache line entre cores (protocolo MESI/MESIF) |
| Inflação + park (monitor contendido) | Microssegundos a dezenas de microssegundos | Alocação de `ObjectMonitor`, transição para o kernel (`futex`/`park`), possível troca de contexto |

Os números da última coluna são **ordens de grandeza ilustrativas**, não medições deste módulo — o Lab da Seção 7 é onde você produz os seus próprios números, no seu hardware, com JMH. O ponto estrutural que eles sustentam é qualitativo e esse sim é garantido pela arquitetura do mecanismo: a diferença entre o caminho sem contenção e o caminho inflado não é de "um pouco mais lento" — é de ordens de grandeza, porque o segundo atravessa a fronteira userspace/kernel e o primeiro não.

---

## 4. Funcionamento na JVM

### 4.1 A `LockStack`: onde a posse é registrada sob `LM_LIGHTWEIGHT`

Cada `JavaThread` carrega uma **`LockStack`**: um array de tamanho fixo (tipicamente até 8 entradas) embutido na própria estrutura da thread, guardando os *oops* (referências gerenciadas pelo GC) dos objetos atualmente fast-locked por aquela thread. Não é uma pilha no heap, não é visível a partir do objeto — é um detalhe de implementação da thread, análogo em espírito a um cache pequeno e local.

A consequência direta: **descobrir quem detém um fast-lock não é mais "seguir um ponteiro a partir do objeto"** (como era em `LM_LEGACY`) — é "perguntar à própria thread candidata se o objeto está na lista dela." Isso só é uma pergunta segura quando é a **própria thread dona** fazendo a pergunta sobre si mesma; outra thread não pode inspecionar a `LockStack` alheia sem uma coordenação cara (handshake/safepoint). Esse detalhe explica o design da inflação na Seção 4.4.

### 4.2 Fast-locking: o caminho sem contenção

```
synchronized(obj) sob LM_LIGHTWEIGHT — fast path:

1. mark = obj.mark_word()
2. Se mark tem tag 01 (unlocked) e a LockStack da thread atual não está cheia:
     CAS(obj.mark_word, mark_esperado, mark_com_tag_00)
       - sucesso → push(thread.lock_stack, obj); lock adquirido
       - falha   → outra thread mudou o mark word entre o load e o CAS
                   → tratar como passo 3 (possível contenção)
3. Se mark já tem tag 00 (fast-locked por OUTRA thread) → contenção real
     → inflar (Seção 4.4)
4. Se obj já está no topo da LockStack da própria thread → reentrância:
     incrementa contador de recursão local; nenhum CAS necessário
5. Se mark tem tag 10 (já inflated) → seguir direto pelo ObjectMonitor
```

Liberação (unlock) no caminho feliz:

```
1. Se obj está no topo da LockStack da thread:
     pop(thread.lock_stack)
     CAS(obj.mark_word, mark_com_tag_00, mark_com_tag_01)
       - sucesso → liberado, caminho rápido completo
       - falha   → o mark word mudou (foi inflado enquanto esta thread
                    possuía o fast-lock) → seguir o caminho de unlock
                    via ObjectMonitor (Seção 4.4, passo 2)
```

O ganho estrutural sobre o esquema legado: nenhum *lock record* é alocado no stack, nenhum *displaced header* precisa ser salvo e restaurado, e o CAS de aquisição só alterna duas bits de tag — o restante do mark word (hash code, se já calculado; bits de idade do objeto) permanece intocado durante todo o ciclo de vida do fast-lock.

> **Específico de versão:** `LM_LEGACY` — o esquema clássico de *stack-locking* com lock record e displaced header — foi o único mecanismo disponível até o JDK 17 e continuou sendo o *default* até o JDK 22. `LM_LIGHTWEIGHT` tornou-se o default no **JDK 23**. No **JDK 24**, os valores `LockingMode=1` (`LM_LEGACY`) e `LockingMode=0` (`LM_MONITOR`, que força inflação sempre — útil apenas para depuração/testes) foram **deprecados** (JDK-8334299), com remoção de código planejada para o **JDK 27**. Não construa automação de produção, scripts de tuning ou este material didático em torno de `-XX:LockingMode=1`: ele está com os dias contados.

### 4.3 Por que `LM_LEGACY` foi substituído (nota histórica)

Vale entender o que o esquema legado fazia, não para usá-lo, mas porque ele explica *por que* o mecanismo atual existe. Sob `LM_LEGACY`, adquirir um fast-lock significava:

1. A thread aloca um *lock record* (`BasicObjectLock`) no seu próprio stack frame.
2. Copia o mark word atual do objeto (o *displaced header*, contendo hash/age) para dentro desse lock record.
3. Faz CAS no mark word do objeto, substituindo-o por um ponteiro para o lock record (tag `00`).

Três problemas decorrem disso, todos resolvidos por `LM_LIGHTWEIGHT`:

- **Ponteiro heap→stack no mark word.** O GC precisa saber que, durante um scan de threads, pode encontrar ponteiros de objetos no heap apontando para dentro do stack de uma thread específica — isso complica varreduras e movimentação de stacks. `LM_LIGHTWEIGHT` nunca embute esse tipo de ponteiro.
- **Gerência de displaced header.** Se o identity hash de um objeto for calculado *enquanto ele está fast-locked*, o hash precisa ser gravado no displaced header (não no mark word, que está ocupado pelo ponteiro) e restaurado corretamente no unlock — uma fonte histórica de bugs sutis. Como `LM_LIGHTWEIGHT` nunca sobrescreve o hash/age no mark word (só alterna a tag), esse problema desaparece por construção.
- **Descoberta de posse indireta.** Saber quem é o dono de um `LM_LEGACY` fast-lock exigia seguir o ponteiro até o stack da thread. Sob `LM_LIGHTWEIGHT`, a posse é local à `LockStack` da própria thread — mais rápido de verificar pela própria thread, mas exige o mecanismo de reivindicação indireta descrito a seguir para o caso de inflação.

### 4.4 Lock inflation sob `LM_LIGHTWEIGHT`: o papel de `ANONYMOUS_OWNER`

Este é o ponto onde o mecanismo atual diverge mais visivelmente do legado, e é o núcleo conceitual do módulo.

```
Thread B tenta fast-lock em obj, mas obj já está fast-locked por Thread A
(mark tem tag 00, e obj NÃO está na LockStack de B):

1. B tenta um spin curto e adaptativo (evita pagar o custo de inflação
   para contenção que se resolveria em poucos ciclos). Se não resolver:

2. B inicia a inflação:
   a. Aloca um ObjectMonitor (do free-list de monitores da JVM)
   b. Inicializa o campo _owner do monitor com o marcador especial
      ANONYMOUS_OWNER — NÃO com "Thread A". B não tem como apontar
      diretamente para A: sob LM_LIGHTWEIGHT não existe ponteiro de
      dono no mark word do objeto, e a posse só é conhecida DENTRO da
      LockStack privada de A, que B não pode inspecionar com segurança
      (seria uma leitura cross-thread de estrutura interna da runtime).
   c. B faz CAS no mark word de obj: fast-locked (tag 00) → ponteiro
      para o ObjectMonitor (tag 10)
   d. B entra na entry list do monitor e bloqueia (park)

3. Quando A tenta liberar o que acredita ser um fast-lock comum:
   a. A percebe que o mark word não é mais o padrão esperado — mudou
      para um ponteiro de monitor → foi inflado enquanto A o possuía
   b. A localiza o ObjectMonitor através do novo mark word
   c. A faz CAS no _owner do monitor: ANONYMOUS_OWNER → A (JavaThread*)
      — reivindicando formalmente, através do monitor, a posse que já
      tinha via fast-lock
   d. A libera o monitor pelo caminho normal (decrementa recursão ou,
      se for a última, seta _owner = null e acorda um waiter da
      entry list/cxq)

4. B (ou o próximo waiter) é acordado, adquire o monitor diretamente
   (agora com _owner apontando para uma thread real), e prossegue.
```

O porquê da indireção: o design evita que a thread que está *inflando* precise ler a estrutura interna de outra thread para descobrir quem é o dono atual. Em vez disso, a própria thread dona **se auto-atesta** na primeira interação que tiver com o objeto depois da inflação — o que é seguro por construção, porque só a thread dona de um fast-lock jamais tenta liberá-lo. Isso evita handshakes ou safepoints cross-thread só para resolver uma inflação, que seriam muito mais caros do que o problema que resolvem.

> **Insight:** o rewrite do `ObjectMonitor` que acompanhou o Project Loom é o que torna possível o JEP 491 (JDK 24), que encerra o pinning de virtual threads por `synchronized`. Antes do JDK 24, uma virtual thread que bloqueava tentando entrar em uma seção `synchronized` — ou que chamava `Object.wait()` — ficava **pinned** à sua carrier: o monitor não sabia desmontar (unmount) a continuation da virtual thread antes de bloquear, então o bloqueio prendia a platform thread inteira, tirando-a do pool de carriers disponível. A partir do JDK 24, o `ObjectMonitor` foi adaptado para reconhecer quando a thread bloqueando é uma virtual thread e, nesse caso, desmonta a continuation antes de efetivamente parkar — liberando o carrier para outra virtual thread. A fila do monitor (`_EntryList`/`_cxq`/`_WaitSet`) descrita na Seção 4.5 continua a mesma estudada aqui; o que mudou é que ela agora sabe enfileirar e acordar virtual threads sob demanda, não apenas platform threads. Pinning residual continua existindo para `synchronized` dentro de chamadas nativas (JNI/downcalls) e em inicializadores de classe — monitore com o evento JFR `jdk.VirtualThreadPinned`.

### 4.5 `ObjectMonitor`: a estrutura do estado inflado

A forma do `ObjectMonitor` é a mesma independentemente de qual `LockingMode` levou à inflação — o que muda entre `LM_LIGHTWEIGHT` e `LM_LEGACY` é só o caminho de chegada e como a posse inicial é estabelecida (Seção 4.4 vs. cópia direta do lock record):

```
ObjectMonitor {
    void* volatile _object;      // objeto dono deste monitor
    void* volatile _owner;       // thread que detém o lock, ANONYMOUS_OWNER, ou null
    intx  volatile _recursions;  // contagem de reentrada

    // Threads esperando para adquirir o lock:
    ObjectWaiter* volatile _EntryList;   // prontas para tentar entrar
    ObjectWaiter* volatile _cxq;         // chegadas recentes (contention queue)

    // Threads em wait():
    ObjectWaiter* volatile _WaitSet;     // bloqueadas em wait()

    intx _count;    // uso ativo do monitor
    intx _waiters;  // número de threads em wait()
};
```

`_cxq` (contention queue) recebe threads recém-chegadas que falharam a tentativa de entrada; `_EntryList` contém threads já processadas e prontas para uma nova tentativa quando o monitor for liberado. O algoritmo de qual thread acorda ao liberar (via `notify()` ou simples saída) não é FIFO garantido — é uma fonte conhecida de problemas de fairness quando a ordem de atendimento importa para o SLO.

### 4.6 `ReentrantLock` (AQS) como contraste

`ReentrantLock`, via `AbstractQueuedSynchronizer` (AQS), é uma implementação inteiramente em Java, não gerida pelo mecanismo de mark word/monitor do HotSpot. Ela usa `LockSupport.park()`/`unpark()` diretamente (que, no nível do SO, também passa por `futex` no Linux), com sua própria fila de espera baseada em uma lista ligada intrusiva de nós AQS. O caminho sem contenção do AQS (CAS em um campo `state`) tem custo comparável ao fast-lock; o caminho contendido usa a mesma primitiva de bloqueio do SO que o `ObjectMonitor` usa, mas com uma implementação de fila totalmente diferente (e com fairness opcional e explícita, o que o monitor intrínseco não oferece). A comparação prática de quando escolher um ou outro está na Seção 6.

---

## 5. Ferramentas e Instrumentação

### 5.1 Confirmar o `LockingMode` efetivo

Antes de qualquer diagnóstico, confirme contra qual mecanismo você está de fato medindo — o comando abaixo verifica o default sem precisar setar nada:

```bash
java -XX:+PrintFlagsFinal -version | grep LockingMode
# esperado no JDK 25: uintx LockingMode = 2  {product} {default}
# 2 = LM_LIGHTWEIGHT
```

Se o valor efetivo for `1` (LM_LEGACY), alguém setou `-XX:LockingMode=1` explicitamente em algum lugar da configuração — sinalize para remoção, dado o status de depreciação (Seção 4.2).

### 5.2 JFR: eventos e o mapeamento correto estado → evento

| Estado de thread observado | Evento JFR correto | Quando NÃO usar |
|---|---|---|
| `BLOCKED` entrando em `synchronized` | `jdk.JavaMonitorEnter` (rótulo *Java Monitor Blocked*; campos `monitorClass`, `previousOwner`, `address`) | Não confundir com `ThreadPark` |
| `WAITING`/`TIMED_WAITING` em `Object.wait()` | `jdk.JavaMonitorWait` | — |
| `WAITING`/`TIMED_WAITING` em `LockSupport.park()`, `ReentrantLock`, connection pools (`j.u.c.*`) | `jdk.ThreadPark` | Não é `JavaMonitorEnter` — contenção de pool de conexões **não** entra em monitor intrínseco |

Os três eventos têm `threshold` de **10 ms** em `profile.jfc` (20 ms em `default.jfc`) — contenção de granularidade mais fina que isso é invisível sem configurar um `.jfc` customizado com `jfr configure`.

```bash
jcmd <pid> JFR.start settings=profile duration=60s filename=locks.jfr
```

Análise via API de streaming, corrigida (o original usava `RecordingFile` como se `readAllEvents` fosse um método de instância — é um método **estático**):

```java
import jdk.jfr.consumer.RecordedEvent;
import jdk.jfr.consumer.RecordingFile;

import java.nio.file.Path;
import java.util.HashMap;
import java.util.LongSummaryStatistics;
import java.util.Map;

public class LockContentionReport {
    public static void main(String[] args) throws Exception {
        Map<String, LongSummaryStatistics> waitByClass = new HashMap<>();

        for (RecordedEvent event : RecordingFile.readAllEvents(Path.of("locks.jfr"))) {
            if (!event.getEventType().getName().equals("jdk.JavaMonitorEnter")) {
                continue;
            }
            String monitorClass = event.getClass("monitorClass").getName();
            long waitMs = event.getDuration().toMillis();
            waitByClass.computeIfAbsent(monitorClass, k -> new LongSummaryStatistics())
                       .accept(waitMs);
        }

        waitByClass.entrySet().stream()
            .sorted((a, b) -> Double.compare(b.getValue().getSum(), a.getValue().getSum()))
            .limit(10)
            .forEach(e -> System.out.printf("%-50s total=%dms max=%.1fms count=%d%n",
                e.getKey(), (long) e.getValue().getSum(), e.getValue().getMax(), e.getValue().getCount()));
    }
}
```

### 5.3 async-profiler: lock profiling

```bash
# Amostragem em eventos de contenção de lock:
./profiler.sh -e lock -d 30 -o flamegraph -f locks.html <pid>

# Modo alternativo, wall-clock: threads que passam muito tempo em
# park/wait aparecem no topo mesmo sem estarem consumindo CPU:
./profiler.sh -e wall -d 30 -o flamegraph -f wall.html <pid>
```

### 5.4 `jstack` / `jcmd` — e o caso das virtual threads

```bash
jstack <pid> | grep -A 5 "BLOCKED\|waiting on"
jcmd <pid> Thread.print | grep "java.lang.Thread.State:" | sort | uniq -c
```

> **Armadilha:** `jstack` (e `jcmd <pid> Thread.print` clássico) **não lista virtual threads**. Se a aplicação usa `Executors.newVirtualThreadPerTaskExecutor()` ou `spring.threads.virtual.enabled=true`, use `jcmd <pid> Thread.dump_to_file -format=json` — o único caminho suportado para enumerar virtual threads montadas e desmontadas (Módulo 1.5.2).

### 5.5 JMX programático

```java
ThreadMXBean threadBean = ManagementFactory.getThreadMXBean();
long[] deadlockedThreads = threadBean.findDeadlockedThreads();
if (deadlockedThreads != null) {
    System.out.println("Deadlock detectado! Threads: " + Arrays.toString(deadlockedThreads));
}

threadBean.setThreadContentionMonitoringEnabled(true);
ThreadInfo[] infos = threadBean.getThreadInfo(threadBean.getAllThreadIds(), true, true);
for (ThreadInfo ti : infos) {
    if (ti.getBlockedTime() > 100) {
        System.out.printf("Thread %s bloqueada por %dms em %s%n",
            ti.getThreadName(), ti.getBlockedTime(), ti.getLockName());
    }
}
```

---

## 6. Metodologia Prática

### 6.1 Contenção real vs. amostra coincidente

Uma thread pode aparecer como `BLOCKED` em um único snapshot sem que isso indique um problema — basta ter sido amostrada no instante exato de uma tentativa de entrada. **Contenção real** é definida por tempo agregado significativo, não por uma amostra isolada: `jdk.JavaMonitorEnter` com duração > 1 ms recorrente, `ThreadInfo.getBlockedCount()` crescendo continuamente, ou uma fração alta e estável do tempo total em `async-profiler -e lock`.

### 6.2 Calculando overhead de contenção

```
overhead_contenção = (tempo_total_esperando_lock / tempo_total_de_wall_time_agregado_entre_threads) × 100%
```

Pseudo-código ilustrativo (não é um script testado — adapte à sua extração real do JFR):

```
# a partir dos eventos jdk.JavaMonitorEnter já filtrados:
total_lock_wait_ns = soma(duração de cada evento)
total_wall_time_ns = duração_da_gravação_ns * número_de_threads_monitoradas
overhead = total_lock_wait_ns / total_wall_time_ns * 100
```

Faixas de referência (heurística de triagem, não lei — o limiar aceitável muda com o SLO do sistema):

| Overhead | Leitura |
|---|---|
| < 5% | Aceitável na maioria dos perfis de carga |
| 5–20% | Investigar — já é visível no p99 |
| > 20% | Problema — provável gargalo dominante |

### 6.3 Estratégias para reduzir contenção

**Sharding (particionamento por chave)**

```java
// ANTES: um lock global
private final Map<String, Counter> counters = new HashMap<>();
private final Object lock = new Object();
synchronized (lock) { counters.get(key).increment(); }

// DEPOIS: sharding por hash da chave
private static final int SHARDS = 64;
private final Map<String, Counter>[] shards = new Map[SHARDS];
private final Object[] locks = new Object[SHARDS];
{
    for (int i = 0; i < SHARDS; i++) {
        shards[i] = new HashMap<>();
        locks[i] = new Object();
    }
}
int shard = Math.abs(key.hashCode()) % SHARDS;
synchronized (locks[shard]) { shards[shard].get(key).increment(); }
```

**`ConcurrentHashMap` e estruturas lock-free**

```java
// ConcurrentHashMap (Java 8+): CAS por bin + synchronized por nó individual
// quando há colisão — não usa segmentos fixos; granularidade proporcional
// ao tamanho real da tabela.
ConcurrentHashMap<String, Long> map = new ConcurrentHashMap<>();
map.compute(key, (k, v) -> v == null ? 1L : v + 1);

// LongAdder: soma sem CAS global (stripes por thread/CPU)
LongAdder counter = new LongAdder();
counter.increment();

// AtomicLong: CAS sem lock, mas ainda uma única linha de cache disputada
AtomicLong counter2 = new AtomicLong();
counter2.incrementAndGet();
```

**Separação de leitores e escritores**

```java
ReadWriteLock rwLock = new ReentrantReadWriteLock();
rwLock.readLock().lock();
try { return map.get(key); } finally { rwLock.readLock().unlock(); }

rwLock.writeLock().lock();
try { map.put(key, value); } finally { rwLock.writeLock().unlock(); }

// StampedLock: mais eficiente que ReadWriteLock quando leituras dominam
StampedLock sl = new StampedLock();
long stamp = sl.tryOptimisticRead();
int result = readData();
if (!sl.validate(stamp)) {
    stamp = sl.readLock();
    try { result = readData(); } finally { sl.unlockRead(stamp); }
}
```

**Thread confinement**

```java
ThreadLocal<Map<String, Long>> localCounters = ThreadLocal.withInitial(HashMap::new);
localCounters.get().merge(key, 1L, Long::sum);
// merge periódico no acumulador global, com lock, mas em frequência muito menor
```

### 6.4 Quando preferir `ReentrantLock` sobre `synchronized`

| Necessidade | Use |
|---|---|
| `tryLock()` não-bloqueante | `ReentrantLock` |
| Timeout na aquisição | `ReentrantLock.tryLock(timeout, unit)` |
| Fairness explícita (evitar starvation) | `new ReentrantLock(true)` — mais lento, mais justo |
| Múltiplas `Condition`s no mesmo lock | `ReentrantLock` |
| Simplicidade, sem necessidade das features acima | `synchronized` |
| Baixa contenção, performance equivalente | `synchronized` |

> **Armadilha:** nenhuma das razões para preferir `ReentrantLock` listada acima é "evitar pinning de virtual threads." Essa era uma razão válida antes do JDK 24; desde o JEP 491, `synchronized` não pina mais virtual threads no caminho comum (Seção 4.4). Escolha pela semântica que você precisa, não por uma preocupação de pinning que deixou de existir para o caso geral.

### 6.5 Tabela de decisão geral

| Cenário | Primitiva recomendada |
|---|---|
| Seção crítica simples, baixa contenção | `synchronized` |
| Precisa de `tryLock()` | `ReentrantLock` |
| Reads ≫ Writes, alta concorrência | `StampedLock` |
| Contador concorrente de alta frequência | `LongAdder` |
| Mapa concorrente | `ConcurrentHashMap` |
| Fila de trabalho entre threads | `LinkedBlockingQueue` |
| Publicar único valor imutável | `volatile` field |
| Operação atômica em campo único | `AtomicReference` / `VarHandle` |

`StampedLock` **não é reentrante** — adquiri-lo duas vezes pela mesma thread causa deadlock consigo mesma. `ReadWriteLock` é reentrante, mais simples, e perde para `StampedLock` apenas quando leituras são muito mais frequentes que escritas. Regra prática (heurística, calibre com o Lab da Seção 7 no seu workload): reads > 10× writes → considere `StampedLock`; reads > 2× writes → `ReadWriteLock`; reads ≈ writes → `synchronized`/`ReentrantLock` já resolve.

---

## 7. Hands-on / Laboratório

### 7.1 Objetivo

Medir o impacto de diferentes estratégias de sincronização em throughput sob contenção, com JMH, e registrar a previsão analítica antes de rodar — para poder confrontar cada resultado real contra o que a mecânica de cada primitiva permite ou proíbe.

### 7.2 Ambiente

```
JDK: OpenJDK 25 (Temurin ou equivalente) — confirme com `java -version`
JMH: 1.37+
Hardware mínimo: 8 cores físicos (necessário para @Threads(16) expor
                 contenção real sob subscrição 2:1)
Tempo esperado de execução: ~90 minutos
                 (10 benchmarks × (5 warmup + 10 measurement) × 2 forks
                  × ~2 s/iteração de measurement)
```

Confirme o `LockingMode` efetivo antes de rodar (Seção 5.1) — o benchmark abaixo assume `LM_LIGHTWEIGHT` (default no JDK 25).

### 7.3 Previsão analítica (registrar antes de rodar)

| Comparação | Previsão | Por quê a mecânica garante isso |
|---|---|---|
| `longAdderIncrement` vs. `atomicIncrement`, 16 threads | LongAdder > AtomicLong, tipicamente > 2× | `AtomicLong` serializa 16 threads na mesma cache line via CAS retry loop; `LongAdder` distribui em células, reduzindo cache line bouncing |
| `atomicIncrement` vs. `synchronizedIncrement`, 16 threads | AtomicLong > synchronized sob contenção | CAS sem contenção não paga o custo de inflação; `synchronized` sob 16 threads competindo pelo mesmo objeto **vai inflar** (Seção 4.4) e cada acesso contendido paga park/unpark |
| `stampedLockOptimisticRead` vs. `rwLockRead` | StampedLock optimistic ≥ RWLock read | Leitura otimista não escreve em memória compartilhada nem faz CAS no caminho feliz; `readLock()` do `ReentrantReadWriteLock` sempre incrementa um contador de leitores compartilhado |
| `volatileRead` vs. `stampedLockOptimisticRead` | volatileRead ≥ stampedLockOptimisticRead | `volatileRead` é um único load; o optimistic read paga um load do stamp mais uma comparação em `validate()` |

Nenhuma dessas previsões depende de um valor absoluto inventado — todas seguem da mecânica descrita nas Seções 3 e 4. O critério de sucesso do lab é a **ordem relativa**, não um número específico; registre os valores absolutos que você observar como referência do seu próprio hardware.

### 7.4 Benchmark

```java
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 2)
@Fork(2)
@Threads(16)
public class LockBenchmark {

    private final Object syncLock = new Object();
    private long syncCounter = 0;

    private final ReentrantLock reentrantLock = new ReentrantLock();
    private long reentrantCounter = 0;

    private final AtomicLong atomicCounter = new AtomicLong();
    private final LongAdder adderCounter = new LongAdder();

    @Benchmark
    public void synchronizedIncrement() {
        synchronized (syncLock) { syncCounter++; }
    }

    @Benchmark
    public void reentrantLockIncrement() {
        reentrantLock.lock();
        try { reentrantCounter++; } finally { reentrantLock.unlock(); }
    }

    @Benchmark
    public void atomicIncrement() {
        atomicCounter.incrementAndGet();
    }

    @Benchmark
    public void longAdderIncrement() {
        adderCounter.increment();
    }

    private final Map<String, Integer> sharedMap = new HashMap<>();
    private final ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final StampedLock stampedLock = new StampedLock();
    private volatile int volatileValue = 0;

    @Setup
    public void setup() {
        for (int i = 0; i < 100; i++) sharedMap.put("key" + i, i);
    }

    @Benchmark
    public int rwLockRead() {
        rwLock.readLock().lock();
        try { return sharedMap.getOrDefault("key50", 0); }
        finally { rwLock.readLock().unlock(); }
    }

    @Benchmark
    public int stampedLockOptimisticRead() {
        long stamp = stampedLock.tryOptimisticRead();
        int result = volatileValue;
        if (!stampedLock.validate(stamp)) {
            stamp = stampedLock.readLock();
            try { result = volatileValue; } finally { stampedLock.unlockRead(stamp); }
        }
        return result;
    }

    @Benchmark
    public int volatileRead() {
        return volatileValue;
    }
}
```

### 7.5 Extensão opcional: comparando `LockingMode`

Rode `synchronizedIncrement` uma segunda vez com `-XX:LockingMode=1` (LM_LEGACY, deprecado) via `-jvmArgsAppend` do JMH, e compare. Previsão: a diferença **não** deve ser grande neste benchmark específico — ambos os modos resolvem o caminho sem contenção com uma única RMW atômica sobre o mark word. A diferença de `LM_LIGHTWEIGHT` aparece sobretudo em cenários de contenção real, em `wait()`/`notify()`, e em footprint/complexidade de código-fonte — não necessariamente no throughput bruto de um incremento não-contendido de baixa complexidade.

### 7.6 Critérios de sucesso

1. A ordem relativa da tabela da Seção 7.3 se confirma no seu ambiente.
2. JFR coletado durante o benchmark mostra `jdk.JavaMonitorEnter` alto para `synchronizedIncrement` e praticamente ausente para `longAdderIncrement`/`volatileRead`.
3. Você registrou os números absolutos observados, rotulados com o hardware e o build de JDK usados — eles são a sua referência, não um "resultado esperado" genérico.

---

## 8. Casos Reais

> Os dois casos a seguir são compostos para fins didáticos, baseados em padrões recorrentes de contenção de lock observados em sistemas de alto tráfego — não são a transcrição de incidentes específicos.

### 8.1 O `HashMap` que travou o serviço em pico de tráfego

**Sintoma:** um framework de cache interno usava `HashMap` protegido por `synchronized`. Em carga normal, funcionava sem sintomas visíveis. Durante um evento de tráfego 10× acima do normal, o serviço parou de responder dentro do SLO.

**Hipótese inicial:** saturação de CPU ou de I/O — descartada porque a CPU estava em ~40%, longe da saturação.

**Medição:** profiling de lock (`async-profiler -e lock`) mostrou 70% do tempo de wall-clock em espera por um único monitor. `jstack` confirmou: das 200 threads da aplicação, 199 estavam `BLOCKED` no mesmo `HashMap`.

**Causa raiz:** um único ponto de serialização (o `synchronized` em torno do `HashMap`) virou o gargalo dominante assim que o número de competidores cresceu — o throughput efetivo do sistema caiu para o equivalente a uma única thread útil.

**Solução:** substituição do `HashMap` por `ConcurrentHashMap`, sem mudança de contrato de interface.

**Impacto medido (no cenário composto):** throughput subiu de 5.000 req/s para 45.000 req/s sob a mesma carga que antes causava timeout generalizado.

**Lição metodológica:** um lock global funciona invisivelmente até o ponto de virada da curva de contenção (Módulo 2.1.2) — testar apenas em carga normal nunca revela esse tipo de gargalo; é preciso testar sob o múltiplo de carga que você espera em pico.

### 8.2 `StampedLock` eliminando um gargalo de leitura

**Sintoma:** um cache de configurações, lido ~500.000 vezes/segundo (uma leitura por request) e escrito ~1 vez/minuto (quando um admin publica uma mudança), usava `synchronized` para proteger o acesso. Em um host de 16 cores, apenas uma leitura por vez podia progredir — o throughput de leitura ficava limitado a `1 / latência_de_uma_leitura`, desperdiçando os outros 15 cores.

**Hipótese:** contenção de lock nas leituras, não nas escritas (a escrita é rara o suficiente para não ser o problema).

**Medição:** JFR confirmou volume alto de `jdk.JavaMonitorEnter` proporcional ao número de leituras, não ao número de escritas.

**Causa raiz:** leituras concorrentes não têm razão para se excluir mutuamente entre si — apenas leitura-vs-escrita precisa de exclusão —, mas `synchronized` serializa todas.

**Solução:** troca por `StampedLock.tryOptimisticRead()`. No caminho feliz (99,9998% das leituras, dado que escritas são raríssimas), a leitura não faz nenhum CAS nem grava em memória compartilhada — só valida, ao final, que nenhuma escrita ocorreu durante a leitura.

**Impacto medido (no cenário composto):** throughput de leitura sustentou as 500.000 leituras/segundo com overhead mínimo; escritas ocasionalmente bloqueavam leituras concorrentes por uma janela curta, com impacto agregado desprezível dada a raridade das escritas.

**Lição metodológica:** a primitiva de sincronização certa depende do **perfil real** de leitura/escrita, não de qual é "mais moderna." `StampedLock` só vence porque o padrão de acesso (leitura extremamente dominante) é exatamente o caso para o qual ele foi desenhado — em um padrão 50/50, a vantagem desaparece.

---

## 9. Anti-patterns

### 9.1 Granularidade de lock excessivamente grossa

```java
// ANTI-PADRÃO: método inteiro sincronizado quando só uma parte precisa de lock
public synchronized void processRequest(Request req) {
    validateInput(req);                              // não precisa de lock
    transformData(req);                               // não precisa de lock
    sharedState.update(req.getKey(), req.getValue());  // só isto precisa
    logProcessing(req);                                // não precisa de lock
}

// MELHOR: granularidade fina
public void processRequest(Request req) {
    validateInput(req);
    transformData(req);
    synchronized (sharedState) {
        sharedState.update(req.getKey(), req.getValue());
    }
    logProcessing(req);
}
```

### 9.2 Iterar uma coleção sincronizada sem manter o lock durante toda a iteração

```java
// CORRETO: manter o lock durante toda a iteração, não só na obtenção do iterador
synchronized (list) {
    Iterator<Item> it = list.iterator();
    while (it.hasNext()) { process(it.next()); }
}
// Alternativa sem lock externo (mas com custo de cópia por escrita):
// CopyOnWriteArrayList
```

### 9.3 Deadlock por ordem de aquisição inconsistente

```java
// Thread A: synchronized(account1) { synchronized(account2) { transfer(a1, a2); } }
// Thread B: synchronized(account2) { synchronized(account1) { transfer(a2, a1); } }
// → deadlock garantido se ambas executarem simultaneamente

// CORRETO: ordem total e consistente de aquisição
synchronized (min(account1, account2)) {
    synchronized (max(account1, account2)) { /* ... */ }
}
```

### 9.4 Double-checked locking sem `volatile`

```java
// QUEBRADO: publicação de objeto parcialmente construído é visível a outras threads
private static Instance singleton;
public static Instance get() {
    if (singleton == null) {
        synchronized (Instance.class) {
            if (singleton == null) {
                singleton = new Instance();  // reordenação pode expor estado parcial
            }
        }
    }
    return singleton;
}

// CORRETO: volatile garante a semântica de publicação segura
private static volatile Instance singleton;
// OU, mais simples: idiom do holder de inicialização sob demanda
static class Holder { static final Instance INSTANCE = new Instance(); }
public static Instance get() { return Holder.INSTANCE; }
```

### 9.5 Achar que `LM_LIGHTWEIGHT` elimina a necessidade de reduzir contenção

`LM_LIGHTWEIGHT` reduz o custo do caminho **sem contenção** — o CAS de aquisição/liberação ficou mais barato e mais simples que o de `LM_LEGACY`. Ele não muda em nada o custo do caminho **contendido**: contenção real ainda força inflação, ainda aloca um `ObjectMonitor`, e ainda bloqueia threads via `park`/`futex`. Ler sobre o mecanismo atual e concluir "então não preciso mais me preocupar com locks disputados" é o folclore mais provável de nascer justamente deste módulo — o Caso 8.1 continua acontecendo em qualquer `LockingMode`.

### 9.6 Achar que o JEP 491 elimina a necessidade de cuidar de contenção em código usado por virtual threads

Depois do JDK 24, um `synchronized` contendido não pina mais a virtual thread à carrier enquanto espera — ela é desmontada e a carrier fica livre para outro trabalho (Seção 4.4). Isso remove o custo de **exclusividade de carrier**, não o custo de **latência de espera**: a tarefa que está esperando o lock ainda está esperando, ainda contribui para o tempo de resposta do request, e ainda aparece em `jdk.JavaMonitorEnter`. Reduzir contenção continua sendo a alavanca certa para latência; o JEP 491 resolve um problema de *throughput de carriers*, não de *latência de seção crítica*.

---

## 10. Checklist Operacional

**Antes de investigar**

- [ ] Confirmar o `LockingMode` efetivo (`java -XX:+PrintFlagsFinal -version | grep LockingMode`) — se vier `1` (LM_LEGACY) por flag explícita herdada, sinalizar para remoção antes de comparar contra este material.
- [ ] Confirmar se a aplicação usa virtual threads — se sim, descartar `jstack` clássico como ferramenta de coleta.
- [ ] Ter uma hipótese de qual seção crítica é suspeita antes de instrumentar — evita procurar contenção no heap inteiro.

**Durante a observação**

- [ ] Coletar JFR com `profile.jfc` como primeira passada; se a hipótese persistir sem evidência, configurar um `.jfc` customizado com threshold menor via `jfr configure`.
- [ ] Mapear estado de thread → evento corretamente (tabela da Seção 5.2) antes de tirar qualquer conclusão.
- [ ] Coletar múltiplas amostras de `jstack`/`jcmd Thread.print` (ou `Thread.dump_to_file -format=json` com virtual threads) — nunca concluir contenção a partir de uma amostra única.

**Ao medir**

- [ ] Calcular overhead de contenção como fração do **wall time agregado**, não do CPU time — as duas métricas respondem perguntas diferentes.
- [ ] Ter uma baseline de comparação (throughput/latência sem a contenção suspeita, ou com menos threads) — um percentual isolado de `JavaMonitorEnter` não diz, por si só, se é problema.

**Ao validar a correção**

- [ ] Confirmar que o número de threads em `BLOCKED`/o tempo agregado em `JavaMonitorEnter` caiu — não só que o throughput subiu (o throughput pode ter subido por outro motivo).
- [ ] Repetir a carga sob a mesma metodologia (mesmo `AMBIENTE_LAB`, mesmo warmup) antes e depois da mudança.
- [ ] Verificar que a correção não expôs um novo gargalo em outro recurso (CPU, GC, I/O) — aliviar contenção de lock frequentemente revela o próximo limitante.

---

## 11. Deep Dive

### 11.1 Deflação assíncrona: a inflação não é literalmente "para sempre"

A Seção 3.1 deixou uma seta pendurada: `Inflated → Inflated` via "deflação assíncrona periódica." O HotSpot mantém, desde a introdução da deflação assíncrona (que desacoplou a limpeza de monitores ociosos de uma STW completa), uma passada periódica — coordenada por safepoint, mas não dependente de um Full GC — que varre monitores com `_owner == null` e sem waiters, e os devolve ao free-list, revertendo o mark word do objeto de volta ao estado unlocked. O gatilho dessa passada é controlado por `-XX:MonitorUsedDeflationThreshold` `[verificar: valor default exato desta flag no JDK 25 — confirme com -XX:+PrintFlagsFinal antes de usá-lo como argumento de capacity planning]`.

A implicação prática não muda a lição operacional: a deflação é **oportunista e periódica**, não imediata e não determinística do ponto de vista da aplicação. Você não pode contar com ela para "resolver sozinha" uma inflação recente, e um objeto que é repetidamente disputado (inflado → deflado → inflado de novo) paga o custo de realocação do `ObjectMonitor` a cada ciclo — mais uma razão para tratar a causa raiz (contenção) em vez de confiar na limpeza automática.

### 11.2 `LockStack` cheia: inflação sem nenhuma outra thread envolvida

A `LockStack` tem capacidade fixa (Seção 4.1). Um `synchronized` profundamente reentrante — a mesma thread adquirindo o mesmo objeto (ou objetos diferentes) em sucessivos níveis de aninhamento além da capacidade da pilha — força a JVM a inflar o lock mesmo **sem nenhuma outra thread disputando-o**. É um caso de borda genuíno: código recursivo que sincroniza em cada nível de recursão sobre o mesmo lock, ou uma cadeia de chamadas que acumula múltiplos objetos fast-locked simultaneamente pela mesma thread, pode pagar o custo de inflação sozinho, sem qualquer thread concorrente à vista. Isso não é um bug de aplicação — é uma consequência direta de trocar uma estrutura de tamanho ilimitado (a pilha de chamadas, no esquema legado) por uma de tamanho fixo e mais barata de manter.

### 11.3 Diferenças entre runtimes

Graal, quando usado como compilador JIT substituindo o C2 dentro do próprio HotSpot, não altera o subsistema de sincronização: o mark word, a `LockStack` e o `ObjectMonitor` descritos neste módulo são os mesmos, porque Graal-como-JIT só substitui a camada de compilação, não o runtime de threading. `[verificar: mecanismo de fast-locking do OpenJ9 e do SubstrateVM (GraalVM native-image) — historicamente o OpenJ9 implementa um esquema próprio de otimização de lock por thread única (na linhagem de "lock reservation"), conceitualmente adjacente ao biased locking que o HotSpot removeu, mas com implementação e nomenclatura distintas; confirme contra a documentação do Eclipse OpenJ9 antes de usar este parágrafo como referência normativa]`.

---

## 12. Exercícios

### Básico

**B1 — Diagnóstico.** Um JFR mostra 40% do tempo de CPU agregado em `jdk.JavaMonitorEnter` para a classe `java.util.HashMap`. O que isso indica, e quais são três soluções possíveis, em ordem crescente de invasividade?

**B2 — Por quê.** Por que a aquisição de um fast-lock sob `LM_LIGHTWEIGHT` é, em geral, mais barata que sob `LM_LEGACY`, mesmo que ambas usem uma operação CAS?

### Intermediário

**I1 — Mecanismo.** Descreva o processo de lock inflation sob `LM_LIGHTWEIGHT`: o que muda no mark word do objeto, para que serve o marcador `ANONYMOUS_OWNER`, e por que a thread que está inflando não pode simplesmente ler quem é o dono atual a partir da `LockStack` da outra thread.

**I2 — Por quê.** Por que `LongAdder` é mais eficiente que `AtomicLong.incrementAndGet()` sob alta contenção? Descreva a estrutura interna do `LongAdder` na sua resposta.

### Avançado

**A1 — O que aconteceria se.** Você remove todos os `synchronized` de uma classe que era thread-safe, sem adicionar nenhuma outra sincronização. No baseline deste módulo (JDK 25), os campos ainda são lidos e escritos corretamente entre threads? Justifique a partir do JMM (Módulo 1.5.1), não do mecanismo de lock em si.

**A2 — O que aconteceria se.** Antes do JDK 24, um método `synchronized` que realizava uma chamada de rede bloqueante causava pinning da virtual thread durante toda a chamada de rede, ou apenas durante a espera para *entrar* no monitor, caso houvesse contenção? E depois do JEP 491 (JDK 24), o que muda em cada um desses dois momentos?

**A3 — Projeto.** Um contador de métricas global é atualizado por 128 threads a 100.000 vezes/segundo cada, incrementando um de 50 buckets identificados por um enum. Um thread de reporting lê o total a cada segundo. Projete a estrutura de dados e a estratégia de sincronização, justificando: (a) como armazenar os 50 buckets; (b) como sincronizar as atualizações; (c) como o reader lê os dados; (d) o overhead esperado de sincronização.

<details>
<summary>Gabarito comentado</summary>

**B1.** Indica que `HashMap` — não thread-safe por design — está protegido por um `synchronized` fortemente disputado (ou, pior, acessado sem sincronização nenhuma, o que seria um bug de correção separado). Soluções por invasividade crescente: (1) substituir por `ConcurrentHashMap` — mesma interface, granularidade por bin; (2) sharding manual em N mapas com locks independentes; (3) eliminar o compartilhamento — acumuladores locais por thread com merge periódico.

**B2.** Porque o CAS de `LM_LIGHTWEIGHT` só precisa alternar duas bits de tag no mark word, mantendo hash/age intactos, e a informação de posse é registrada em um array local à própria thread (`LockStack`), sem nenhuma alocação nem escrita de um lock record. `LM_LEGACY`, mesmo no caminho sem contenção, aloca um lock record no stack, copia o displaced header para ele, e faz um CAS que substitui o mark word inteiro por um ponteiro — mais trabalho de escrita e mais estado para gerenciar por aquisição, mesmo quando não há nenhuma disputa.

**I1.** Quando a Thread B falha o CAS de fast-lock porque o objeto já está fast-locked pela Thread A, B aloca um `ObjectMonitor` e tenta fazer CAS no mark word do objeto de "fast-locked" para "ponteiro para o monitor." Como B não tem, sob `LM_LIGHTWEIGHT`, nenhuma forma segura de ler a `LockStack` privada de A (seria uma leitura cross-thread de estrutura interna de runtime, inerentemente arriscada sem coordenação cara), B inicializa o `_owner` do monitor com `ANONYMOUS_OWNER` em vez de apontar diretamente para A. Quando A, mais tarde, tenta liberar o que pensa ser um fast-lock comum, percebe que o mark word mudou, localiza o monitor, e faz CAS de `ANONYMOUS_OWNER` para si mesma — reivindicando formalmente a posse antes de seguir o caminho normal de liberação do monitor. A indireção evita handshakes/safepoints cross-thread só para resolver a inflação.

**I2.** `AtomicLong.incrementAndGet()` executa um CAS (ou instrução de fetch-and-add) sobre um único campo `long` compartilhado. Sob alta contenção, todas as threads competem pela mesma cache line, causando invalidações constantes entre cores (protocolo MESI/MESIF) — cada CAS precisa da cache line no estado exclusivo, e a disputa por essa exclusividade serializa as threads na prática. `LongAdder` mantém uma estrutura de células (`Cell[]`, com padding para evitar false sharing): cada thread, sob contenção, é direcionada para escrever em uma célula diferente, eliminando a disputa pela mesma linha de cache. A leitura (`sum()`) soma todas as células — não é um snapshot atômico global, mas é suficiente para contadores de métricas. Em alta contenção, o throughput de `LongAdder` se aproxima de linear com o número de threads; o de `AtomicLong` degrada com o quadrado efetivo de contenção pela mesma linha de cache.

**A1.** Não. Sem sincronização explícita (`synchronized`, `volatile`, ou um tipo de `java.util.concurrent`), o JMM não garante nenhuma relação de *happens-before* entre a escrita em uma thread e a leitura em outra — o compilador, o JIT e a CPU têm liberdade para reordenar operações de memória, e uma thread pode observar valores obsoletos indefinidamente. Isso é verdade em qualquer versão do JDK, incluindo o baseline deste curso: a garantia de visibilidade vem inteiramente da presença de uma relação de sincronização no JMM, não de qual mecanismo de lock (`LM_LIGHTWEIGHT` ou `LM_LEGACY`) o HotSpot usa por baixo — remover o `synchronized` remove a relação de *happens-before* independentemente de como o lock seria implementado.

**A2.** Antes do JDK 24: o pinning ocorria em **ambos** os momentos. Se a virtual thread ficasse esperando para *entrar* no monitor (contenção), ficava pinned durante essa espera; e, uma vez dentro do bloco `synchronized`, qualquer ponto de bloqueio subsequente — incluindo a chamada de rede — também pinava, porque o mecanismo de unmount de continuation não conseguia preservar corretamente o estado de posse do monitor pelo tempo em que a virtual thread ficasse desmontada. Depois do JEP 491 (JDK 24): nenhum dos dois momentos pina mais no caminho comum — o `ObjectMonitor` foi adaptado para desmontar a continuation tanto na espera de entrada quanto durante o bloqueio subsequente dentro da seção crítica, liberando a carrier em ambos os casos. Pinning residual permanece apenas para blocking dentro de JNI/downcalls nativos e inicializadores de classe.

**A3.** (a) `LongAdder[] buckets = new LongAdder[50]` — um `LongAdder` por bucket, já que cada um sofre alta contenção isoladamente. (b) Nenhuma sincronização explícita: `buckets[enumValue.ordinal()].increment()` é thread-safe por construção; `LongAdder` distribui a contenção internamente via células. Com 128 threads × 100.000 ops/s = 12,8M ops/s no agregado, a distribuição em células evita que a maioria das operações dispute a mesma linha de cache. (c) Leitura: `long[] snapshot = new long[50]; for (int i = 0; i < 50; i++) snapshot[i] = buckets[i].sum();` — sem lock; não é um snapshot atômico entre buckets (atualizações concorrentes podem ocorrer durante a leitura), o que é aceitável para métricas de monitoramento, mas deve ser declarado explicitamente como limitação. (d) Overhead esperado: próximo de zero de sincronização explícita — `LongAdder` tem custo amortizado O(1) por update, sem locks e sem CAS de uma única variável compartilhada; o único custo remanescente é a soma de escrita atômica dentro da célula escolhida por thread.

</details>

---

## 13. Resumo Executivo

- O HotSpot representa o estado de lock de um objeto em três pontos: unlocked, fast-locked e inflated (`ObjectMonitor`) — não existe mais um quarto estado intermediário de biased locking no baseline.
- `LM_LIGHTWEIGHT` é o default desde o JDK 23: fast-lock é uma troca de duas bits de tag no mark word (sem ponteiro embutido), com a posse registrada na `LockStack` da própria thread (array fixo, tipicamente até 8 entradas).
- Inflação sob `LM_LIGHTWEIGHT` usa o marcador `ANONYMOUS_OWNER` no `ObjectMonitor` recém-criado, porque a thread que infla não tem como ler com segurança a `LockStack` de outra thread; a posse é reivindicada de forma indireta, no próximo unlock da thread dona real.
- `LM_LEGACY` (stack-locking clássico com lock record e displaced header) foi o default até o JDK 22; `LockingMode`, `LM_LEGACY` e `LM_MONITOR` estão deprecados desde o JDK 24 (JDK-8334299), com remoção planejada para o JDK 27.
- Biased locking é um capítulo histórico distinto: desabilitado por default no JDK 15 (JEP 374), com o código completamente removido no JDK 18 (JDK-8256425, sem JEP dedicado para a remoção).
- Uma inflação não é permanente por dogma, mas também não desfaz no ato: existe uma passada de deflação assíncrona periódica que devolve monitores ociosos ao free-list — não conte com ela como estratégia de mitigação em tempo real.
- Mapear corretamente estado de thread → evento JFR é o passo mais frequentemente errado no diagnóstico: `BLOCKED`/`synchronized` → `jdk.JavaMonitorEnter`; `Object.wait()` → `jdk.JavaMonitorWait`; `j.u.c.`/connection pools → `jdk.ThreadPark`.
- Desde o JEP 491 (JDK 24), `synchronized` não pina mais virtual threads no caminho comum — escolha entre `synchronized` e `j.u.c.locks` pela semântica que você precisa, não por uma preocupação de pinning superada.
- Reduzir contenção continua sendo necessário mesmo com `LM_LIGHTWEIGHT` e mesmo pós-JEP 491: o mecanismo atual barateou o caminho sem contenção e removeu o custo de exclusividade de carrier — não removeu o custo de espera em si.
- `jstack` clássico não lista virtual threads; use `jcmd <pid> Thread.dump_to_file -format=json`.
- A escolha entre `synchronized`, `ReentrantLock`, `StampedLock`, `ConcurrentHashMap` e `LongAdder` deve seguir o perfil real de leitura/escrita e as features necessárias (timeout, fairness, condições múltiplas) — nunca hype ou o mecanismo de lock mais recente por si só.

---

## 14. Próximo Módulo

O Módulo 2.5.2 (ForkJoinPool & Work-Stealing) parte de uma pergunta que este módulo deixa em aberto: e se o design evitasse blocking na fila quente por completo? `ForkJoinPool` resolve escalonamento de trabalho paralelo sem depender do `ObjectMonitor` estudado aqui no caminho comum — cada worker rouba trabalho de filas (deques) de outros workers usando operações lock-free/CAS na maior parte do tempo, reservando blocking para casos degenerados. Entender o custo real de inflação e do bloqueio via monitor (Seções 3 e 4 deste módulo) é o que torna visível *por que* work-stealing é projetado do jeito que é: cada ponto onde o `ForkJoinPool` evita um lock é uma decisão de design em reação direta ao custo que você acabou de medir no Lab da Seção 7.

### Leitura adicional canônica

1. **JEP 374 — Deprecate and Disable Biased Locking.** https://openjdk.org/jeps/374 — a depreciação (JDK 15) do mecanismo que precedeu o fast-locking atual; a remoção do código veio depois, via JDK-8256425 (JDK 18), sem JEP dedicado.
2. **JEP 491 — Synchronize Virtual Threads without Pinning.** O fim do pinning de `synchronized` para virtual threads (JDK 24) — leitura obrigatória para conectar este módulo ao Módulo 1.5.2 e ao Pilar 5 como um todo.
3. **JDK-8334299** — depreciação de `LockingMode=LM_LEGACY(1)` e `LM_MONITOR(0)` para remoção futura (JDK 24).
4. **Doug Lea — "The java.util.concurrent Synchronizer Framework."** Paper original do AQS — a base formal de `ReentrantLock`, `Semaphore` e `CountDownLatch`.
5. **Brian Goetz et al. — *Java Concurrency in Practice*.** Capítulos sobre lock design e contenção seguem válidos conceitualmente; qualifique qualquer exemplo específico de API contra o estado pós-Loom do JMM (Módulo 1.5.1).
6. **OpenJDK source — `src/hotspot/share/runtime/synchronizer.cpp`** (interface pública de sincronização) **e `src/hotspot/share/runtime/lightweightSynchronizer.cpp`** (implementação de `LM_LIGHTWEIGHT`) — a fonte primária para qualquer afirmação sobre o mecanismo atual que não esteja coberta por um JEP.
7. **Aleksey Shipilëv — blog.shipilev.net.** Série "JVM Anatomy Quarks" e material de JMM pragmatics — referência para aprofundar custo de sincronização com medições reproduzíveis próprias.
8. **Nitsan Wakart — psy-lob-saw.blogspot.com.** Posts comparativos sobre custo de sincronização e estruturas concorrentes lock-free.

---

## Changelog da Reescrita

Reescrita completa (`MODO = Reescrever`) a partir do relatório de auditoria do Módulo 2.5.1, aplicando a Camada 12 do meta-prompt. Principais mudanças, com a severidade original entre parênteses:

1. **(Bloqueante) Espinha conceitual trocada de `LM_LEGACY` para `LM_LIGHTWEIGHT`.** O módulo descrevia stack-locking clássico (ponteiro embutido no mark word, lock record no stack, displaced header) como se fosse o mecanismo atual. Reescrito em torno de `LM_LIGHTWEIGHT` (default desde o JDK 23): `LockStack` por thread no `JavaThread`, CAS único alternando as tag bits sem embutir ponteiro, e inflação via marcador `ANONYMOUS_OWNER`. `LM_LEGACY` foi relegado a nota histórica explícita nas Seções 4.2–4.3, com a depreciação de `LockingMode`/`LM_LEGACY`/`LM_MONITOR` no JDK 24 (JDK-8334299) e remoção planejada para o JDK 27.
2. **(Bloqueante) Caso motivacional com aritmética corrigida.** "480.000 eventos/s com 64 threads, 99% de eficiência" era inconsistente (99% de eficiência sobre uma projeção linear de 1.000.000/s exige ~990.000/s; 480.000/s é, na verdade, *menor* que o baseline de 32 threads). Recalculado para ~990.000 eventos/s, com a fórmula de eficiência explicitada, e o caso rotulado como composto.
3. **(Bloqueante) JEP 374 corrigida.** O texto original atribuía a remoção do biased locking à JEP 374. Corrigido: JEP 374 desabilita por padrão no JDK 15; o código foi removido no JDK 18 via JDK-8256425, sem JEP dedicado.
4. **(Bloqueante) Lab atualizado de JDK 21 para JDK 25**, com verificação explícita do `LockingMode` efetivo antes de rodar, e uma extensão opcional comparando `LM_LIGHTWEIGHT` contra `LM_LEGACY` (deprecado) para tornar a diferença tangível.
5. **(Bloqueante) JEP 491 adicionada.** O módulo original nunca mencionava o fim do pinning de virtual threads por `synchronized` (JDK 24), apesar de o rewrite do `ObjectMonitor` que o viabiliza ser exatamente o mecanismo ensinado aqui. Adicionado como callout `> **Insight:**` na Seção 4.4, um exercício avançado (A2) e dois anti-patterns (9.5, 9.6) sobre os limites do que o JEP 491 realmente resolve.
6. **(Importante) Casos sem citação rotulados.** O caso motivacional (Seção 1) e os dois casos da Seção 8 passaram a carregar o rótulo explícito "caso composto para fins didáticos, baseado em padrões recorrentes," conforme o Protocolo de Veracidade.
7. **(Importante) Caminho de source corrigido.** `hotspot/src/share/vm/runtime/synchronizer.cpp` (layout de árvore pré-JDK 9) trocado por `src/hotspot/share/runtime/synchronizer.cpp`, com `lightweightSynchronizer.cpp` citado como a implementação do mecanismo atual.
8. **(Importante) Template migrado de 11 para 14 seções** (Camada 6): adicionadas Fundamentos Conceituais (separada de Base Teórica), Ferramentas e Instrumentação (separada de Metodologia Prática), Checklist Operacional, Deep Dive, Resumo Executivo e Próximo Módulo com leitura canônica formalmente vinculada a ela. Cabeçalho completo com baseline explícito e seção de Objetivos de Aprendizagem adicionados.
9. **(Importante) Citações não verificáveis removidas.** A citação original a "David Dice — Polite Synchronization in the Presence of Biased Locking (2006)" e a um post específico "Synchronized is Not Evil" de Shipilëv não puderam ser confirmadas sem busca externa (indisponível nesta execução) e foram substituídas por referências genéricas e verificáveis (JEPs, IDs de bug do JBS, caminhos de source, séries de blog conhecidas sem título de post específico não confirmado).
10. **(Refinamento) Correção de consistência interna no caso motivacional.** O stack trace de exemplo original misturava evidência de `AbstractQueuedSynchronizer.parkAndCheckInterrupt` (padrão de `ReentrantLock`/pools) com uma causa raiz de `synchronized`/monitor intrínseco — inconsistência que reforça o folclore de mapear toda contenção para o mesmo evento JFR (item 20 da Lista de Caça ao Folclore). Substituído por evidência consistente com contenção de monitor intrínseco (`jstack` + `jdk.JavaMonitorEnter`).
11. **(Refinamento) Bug de API corrigido no snippet de JFR.** `RecordingFile.readAllEvents()` era chamado como método de instância; é estático. Snippet reescrito para compilar corretamente.
12. **(Refinamento) Callouts de emoji removidos** (`📚`, `🚧`) e substituídos pelos callouts padronizados sem prefixo de emoji (`> **Fonte primária:**`, `> **Específico de versão:**`), conforme Camada 9.
13. **(Refinamento) Afirmação "locks inflados nunca desinflam" suavizada e corrigida** com a explicação do mecanismo real de deflação assíncrona periódica (Seção 11.1), incluindo marcador `[verificar: ...]` para o valor default de `MonitorUsedDeflationThreshold`, que não pôde ser confirmado sem `-XX:+PrintFlagsFinal` nesta execução.
