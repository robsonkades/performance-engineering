# Módulo 2.5.3 — Virtual Threads Profundo

> **Pré-requisitos:** Módulo 1.5.2 — Threads, Thread Pools e Virtual Threads; Módulo 2.5.2 — ForkJoinPool e Work-Stealing; Módulo 2.5.1 — Lock Inflation
> **Tempo estimado:** 5–6 horas
> **Pilar:** 5 — Concorrência & Java Memory Model
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas — este módulo depende diretamente da virada do JDK 24 (JEP 491), então tratar a versão como nota de rodapé aqui é o próprio erro que o módulo existe para corrigir.

### Objetivos de aprendizagem

Ao final deste módulo você deve ser capaz de:

- Descrever o algoritmo de *freeze*/*thaw* de uma virtual thread e explicar onde e como o `StackChunk` vive no heap, inclusive as consequências para cada coletor.
- Diferenciar com precisão **pinning**, **starvation** e **compensação de carriers** — três efeitos que se parecem no sintoma (carriers ocupadas, throughput baixo) e têm causas e correções diferentes.
- Aplicar o JEP 491 corretamente: reconhecer que `synchronized` não pina mais desde o JDK 24, e identificar as duas causas residuais de pinning que sobrevivem no baseline.
- Instrumentar pinning em produção com o evento JFR `jdk.VirtualThreadPinned` via `RecordingStream`, sem depender de uma flag que foi removida.
- Escolher entre `synchronized` e `java.util.concurrent.locks` pela semântica que o código exige — não por um medo de pinning que não existe mais desde o JDK 24.
- Orquestrar concorrência com `StructuredTaskScope` (JEP 505) e propagar contexto com `ScopedValue` (JEP 506) usando a sintaxe atual de cada API, sabendo qual das duas ainda exige `--enable-preview`.
- Dimensionar `jdk.virtualThreadScheduler.parallelism` e `maxPoolSize` a partir de um modelo de risco de pinning residual — não de um palpite copiado de outro serviço.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Uma plataforma de leilão em tempo real migrou seu serviço de matching para virtual threads no JDK 25 seis meses antes do incidente. A migração tinha sido, nas palavras do time, "um sucesso silencioso": p99 caiu, o número de pods para o mesmo tráfego caiu junto, e o thread dump — agora coletado corretamente com `jcmd ... -format=json`, lição já incorporada do Módulo 1.5.2 — mostrava exatamente o que se esperava, milhares de virtual threads e um punhado de carriers.

No dia de um leilão de alto volume, o comportamento mudou sem nenhum deploy: latência subiu em degraus, não em rampa, e cada degrau coincidia com a ativação de um provedor de risco de crédito de terceiros, chamado via uma biblioteca C entregue como `.so` e acessada por JNI. O `top` do host mostrava dezenas de threads de sistema a mais do que o dia anterior — threads que a aplicação não tinha criado explicitamente. A CPU agregada estava alta, mas a CPU *útil* — a que o profiler atribuía a trabalho real — estava baixa.

A primeira hipótese do time foi a mesma que qualquer material de 2022 ensinaria: "tem `synchronized` pinando em algum lugar". A busca por `synchronized` no código da aplicação voltou vazia — não porque a hipótese estivesse certa, mas porque, no JDK 25, ela já nasce descartada: o JEP 491 fechou essa causa. O que ninguém tinha instrumentado era o evento `jdk.VirtualThreadPinned`, e o que ninguém tinha dimensionado conscientemente era `jdk.virtualThreadScheduler.maxPoolSize` — a propriedade que decide até onde o scheduler vai **compensar** um bloqueio que não consegue desmontar, criando carriers de plataforma adicionais. As threads extras que apareceram no `top` eram exatamente essa compensação, e o Caso 1 da Seção 8 reconstrói o diagnóstico completo.

Esse é o ponto deste módulo: o Módulo 1.5.2 já estabeleceu o modelo mental de mount/unmount e corrigiu o folclore de pinning por `synchronized`. Aqui a pergunta muda de "o que é pinning" para "o que o scheduler faz quando pinning acontece mesmo assim, e como isso consome exatamente o recurso que a migração para virtual threads deveria eliminar".

### Por que isso importa

**Tabela 2.5.3-1 — O que degenera sem o modelo aprofundado**

| Situação | Consequência |
|---|---|
| Confiar que "não há `synchronized`, logo não há pinning" | Ignora as duas causas residuais (JNI/FFM, `<clinit>`) que continuam existindo no JDK 25 |
| Não dimensionar `jdk.virtualThreadScheduler.maxPoolSize` conscientemente | O default (256) vira um teto de compensação silenciosa: sob pinning residual e alta concorrência, o processo recria o mesmo custo de memória de threads que a migração eliminou |
| Medir "sucesso" de virtual threads pela contagem de tarefas completadas | Uma tarefa que pina ainda **termina** — o sintoma não aparece em contadores de sucesso, só em eventos de scheduler |
| Copiar exemplo de `StructuredTaskScope` de material anterior a 2025 | `ShutdownOnFailure`/`ShutdownOnSuccess` foram removidas; o código não compila contra o JDK 25 |
| Presumir que o framework web já usa virtual threads | Spring Boot e Quarkus exigem opt-in explícito; presumir o default errado deixa a aplicação em threads de plataforma sem que ninguém perceba |

### Sintomas comuns

- Throughput que cai sob um subconjunto específico de operações, coincidindo com uma dependência nativa (driver, biblioteca de criptografia, compressão, imagem).
- Contagem de threads de sistema (`ps -eLf | wc -l` ou equivalente) crescendo sob carga, mesmo com o código usando exclusivamente `Executors.newVirtualThreadPerTaskExecutor()`.
- JFR com a configuração padrão (`profile.jfc`) sem nenhum evento `jdk.VirtualThreadPinned`, e o problema persistindo — o threshold default de 20 ms (Tabela 1.5.2-7) esconde exatamente o caso de pinning curto e frequente.
- Um `StructuredTaskScope` que não compila após atualizar o JDK, com erro apontando para classes que "sempre existiram" em tutoriais.
- Latência de p99 alta em um serviço com virtual threads onde `jstack` — usado por hábito, não por `jcmd` — mostra poucas threads e nenhuma pista.

---

## 2. Fundamentos Conceituais

Este módulo assume os termos já definidos no Módulo 1.5.2 — **carrier**, **mount/unmount**, **continuation**, **pinning** — e não os redefine. O que muda aqui é a resolução: de "o que acontece" para "como acontece, com quais estruturas, e o que três efeitos parecidos entre si na verdade são".

### Três efeitos que se parecem e não são o mesmo

**Tabela 2.5.3-2 — Pinning vs. starvation vs. compensação**

| Efeito | O que é | Onde se vê | Correção |
|---|---|---|---|
| **Pinning** | Uma virtual thread bloqueia sem poder liberar a carrier (frame nativo ou `<clinit>` na pilha) | Evento `jdk.VirtualThreadPinned`; a carrier fica ocupada sem produzir trabalho | Isolar a chamada bloqueante em pool de plataforma dedicado |
| **Starvation** | Há virtual threads prontas para rodar (`RUNNABLE`), mas todas as carriers estão ocupadas — com ou sem pinning | `jdk.ThreadPark`/`jdk.VirtualThreadSubmitFailed`; latência sobe sem nenhum evento de pinning | Aumentar `parallelism`, ou isolar o trabalho de CPU longo em outro executor |
| **Compensação** | O scheduler cria carriers de plataforma **extras** para absorver o efeito do pinning, até `maxPoolSize` | Número de threads de sistema cresce; thread dump mostra mais `ForkJoinPool` workers do que núcleos | Resolver a causa do pinning; `maxPoolSize` é rede de segurança, não solução |

> **Insight:** compensação é o scheduler tentando esconder o pinning de você. Funciona até o teto de `maxPoolSize` — e é exatamente por isso que um sistema com pinning residual pode operar "normalmente" por meses e degradar de repente quando a concorrência cruza o ponto em que a compensação satura. O Caso 1 da Seção 8 é esse cenário.

### `Continuation`: o nome certo e onde ela vive

A virtual thread não implementa sua própria máquina de suspensão — ela é construída sobre uma classe interna de propósito geral, **`jdk.internal.vm.Continuation`** (pacote `jdk.internal.vm`, não `java.lang`; a classe não é pública e não deve ser usada diretamente por código de aplicação). `VirtualThread` (mesmo pacote) é, na essência, uma `Continuation` mais um agendador. A `Continuation` roda dentro de um `ContinuationScope`, que delimita até onde a captura de pilha pode "descer" — o que importa aqui é que **freeze/thaw operam sobre frames Java geridos pela JVM**, e param na primeira barreira que a JVM não sabe atravessar: um frame nativo.

> **Fonte primária:** o código-fonte de `Continuation.java` e `VirtualThread.java` está em `src/java.base/share/classes/jdk/internal/vm/` no repositório do OpenJDK — é a referência definitiva para quem quiser ver a captura de continuation sem intermediários (ver Seção 14).

### `ThreadLocal` em virtual threads: o que realmente muda com a escala

Um mal-entendido específico deste nível de profundidade merece ser fechado aqui, porque soa como conhecimento avançado e é falso: **uma virtual thread não compartilha `ThreadLocal` com sua carrier, em nenhuma versão do JDK.** Cada `VirtualThread` mantém seu próprio mapa de `ThreadLocal`s, isolado, com a mesma semântica de uma thread de plataforma — não há vazamento de valor entre a VT e o carrier que a executa, nem entre VTs que compartilham a mesma carrier em momentos diferentes.

O efeito real, e a razão de o mito ser plausível, é numérico: um pool com HikariCP usa internamente um `FastList`/`ThreadLocal` por thread para acelerar o caminho comum de devolução de conexão (padrão usado por implementações de bag concorrente em geral). Com centenas de threads de plataforma, esse `ThreadLocal` por thread é quase sempre populado — é o caminho rápido, e é o caminho comum. Com milhões de virtual threads efêmeras, a mesma estrutura por-thread está quase sempre **vazia**, porque a maioria das VTs nunca usou aquele recurso antes. O caminho rápido deixa de ser o caminho comum — não porque o valor vaze para o carrier, mas porque a proporção de acertos despenca com o número de threads. É um efeito de escala, não de compartilhamento.

> **Checkpoint:** antes de seguir, confirme que você consegue explicar, sem consultar o texto: (1) a diferença entre pinning e starvation olhando dois thread dumps; (2) por que `jdk.internal.vm.Continuation` não é `java.lang.Continuation`; (3) por que `ThreadLocal` não vaza entre uma VT e seu carrier, mesmo com bilhões de trocas de contexto.

---

## 3. Base Teórica

### O custo de compensação como função do pinning residual

Seja `p` o `parallelism` configurado (número de carriers em regime normal) e `f` a fração do tempo de execução de uma tarefa gasta em uma seção pinada (frame nativo ou `<clinit>`). Sob concorrência `N` virtual threads ativas, o número de carriers **efetivamente produtivas** em regime de pinning constante tende a:

```
carriers_produtivas ≈ p × (1 − f)
```

Para manter o throughput agregado constante, o scheduler compensa criando carriers adicionais — até `maxPoolSize` — na proporção necessária para repor a capacidade perdida:

```
carriers_necessárias ≈ p / (1 − f)      sujeito a carriers_necessárias ≤ maxPoolSize

Exemplo: p = 8, f = 0,30 (30% do tempo de cada tarefa em downcall nativo bloqueante)
carriers_necessárias ≈ 8 / 0,70 ≈ 11,4 → o scheduler tende a operar com ~11-12 carriers
```

Isso é bom o suficiente enquanto `carriers_necessárias` fica abaixo de `maxPoolSize`. O problema do Caso 1 (Seção 8) acontece quando `f` sobe sob um tipo específico de carga (o provedor de risco de crédito, só ativo em determinados leilões): `carriers_necessárias` ultrapassa `maxPoolSize` (default 256), a compensação satura, e o comportamento regride para o de um pool de plataforma fixo em 256 — com todo o custo de memória de stack que a migração pretendia eliminar, e latência dominada pela fila que se forma atrás dele.

> **Armadilha:** este modelo é uma aproximação de regime estacionário, não uma fórmula certificada pelo JDK — a implementação real do compensador tem histerese (não cria e destrói carriers a cada flutuação) e a proporção exata depende de detalhes de agendamento não expostos publicamente. Use-o para **raciocinar sobre a ordem de grandeza**, e valide com o laboratório da Seção 7 e com JFR em produção — nunca substitua a medição pela fórmula.

### Diagrama: da pilha Java ao `StackChunk`

```
Carrier (thread de plataforma)                    Heap Java
┌────────────────────────────┐                    ┌──────────────────────────┐
│ native stack da carrier     │                    │ StackChunk (VT-A)         │
│                              │   freeze()         │  ┌─────────────────────┐ │
│  frame: handle()             │ ──────────────────▶│  │ frame: handle()      │ │
│  frame: fetchPrice()         │   (frames copiados  │  │ frame: fetchPrice()  │ │
│  frame: httpClient.send()    │    para o heap,     │  │ frame: httpClient... │ │
│  [ponto de bloqueio: NIO]    │    carrier liberada) │  └─────────────────────┘ │
└────────────────────────────┘                    │  bitmap de oops:          │
                                                    │  onde estão as refs      │
              ▲                                    │  Java dentro do chunk    │
              │   thaw()                           └──────────────────────────┘
              │   (frames copiados de volta,
              │    execução retoma no ponto exato)

Frame nativo no meio da pilha → freeze() PARA aqui.
A JVM não sabe serializar um frame de código C para o heap.
Resultado: pinning. A carrier não é liberada.
```

Esse diagrama carrega a informação central da Seção 4: pinning não é uma "falha" do runtime, é o limite físico do mecanismo — freeze só sabe copiar o que é frame Java gerido pela JVM.

---

## 4. Funcionamento na JVM

### O algoritmo de freeze, passo a passo

Quando uma virtual thread executa uma operação bloqueante interceptável (I/O NIO, `Thread.sleep`, aquisição de `j.u.c.locks`, e — desde o JEP 491 — `synchronized`/`Object.wait`):

```
1. A operação bloqueante chama internamente Continuation.yield(scope)
2. A JVM percorre a pilha nativa da carrier, do topo até o frame
   onde a Continuation foi montada
3. Para cada frame Java:
   a. Se é um frame interpretado ou compilado em formato "freezable",
      seus valores locais e o endereço de retorno são copiados para
      um StackChunk no heap
   b. Se é um frame compilado que NÃO está em formato seguro para
      congelar (ex.: no meio de uma otimização agressiva do C2),
      a JVM força uma DESOTIMIZAÇÃO desse frame antes de copiá-lo —
      ele volta a rodar interpretado dali em diante
   c. Se é um frame NATIVO (JNI, downcall FFM) — a cópia PARA.
      A JVM não tem representação portável de um frame de código C
      para guardar no heap. Este é o ponto de pinning.
4. Se o passo 3 completou sem encontrar frame nativo: os frames
   copiados formam o StackChunk; a carrier é liberada IMEDIATAMENTE
   e pega a próxima VT pronta da deque do scheduler
5. Se o passo 3 parou em um frame nativo: a carrier permanece
   ocupada até a chamada nativa retornar — a VT está PINNED
```

> **Específico de versão:** o passo 3b (desotimização forçada de frames não-freezable) é um custo real que só existe por causa de virtual threads — código C2 otimizado para rodar em uma thread de plataforma comum nem sempre está em um estado seguro para ser "fatiado" a meio caminho. É uma das razões pelas quais o custo de mount/unmount cresce com a profundidade e a "quentura" da pilha no momento da suspensão (ver Módulo 1.5.2, Seção 11 — "O custo de mount/unmount").

O `<clinit>` (inicializador estático de uma classe) é o segundo ponto de parada: o carregamento e a inicialização de uma classe são protegidos por um lock específico do `ClassLoader`/`Class`, e esse lock não foi migrado para o modelo de monitor "virtual-thread-aware" do JEP 491. Se uma virtual thread está executando o `<clinit>` de uma classe e bloqueia lá dentro, ela pina — mesmo que o bloqueio em si (um `Thread.sleep`, por exemplo) fosse, em qualquer outro contexto, perfeitamente desmontável.

```java
class SlowInit {
    static {
        // Ilustrativo — não faça isso. O ponto é mostrar a forma do problema:
        // qualquer bloqueio aqui acontece DENTRO da inicialização da classe,
        // e a VT que primeiro referenciar SlowInit não desmonta enquanto
        // o <clinit> não terminar, mesmo usando uma operação normalmente
        // interceptável.
        try { Thread.sleep(50); } catch (InterruptedException ignored) { }
    }
}
```

### O scheduler: um `ForkJoinPool` dedicado, não o `commonPool()`

O Módulo 2.5.2 já estabeleceu a mecânica de work-stealing de um `ForkJoinPool` genérico: dono trabalha em LIFO no topo da própria deque, ladrões roubam em FIFO da base. O scheduler de virtual threads reaproveita essa estrutura, mas com duas diferenças que valem a pena nomear:

**Tabela 2.5.3-3 — O `ForkJoinPool` do VT scheduler vs. um `ForkJoinPool` de aplicação**

| Aspecto | `ForkJoinPool.commonPool()` / instância de aplicação | Scheduler de virtual threads |
|---|---|---|
| Instância | Compartilhada (commonPool) ou criada pela aplicação | Instância própria da JVM, criada internamente, **nunca** é a mesma referência do `commonPool()` |
| `asyncMode` | Tipicamente `false` (LIFO) — pensado para fork/join clássico | **`true`** (FIFO) — não há relação de fork/join entre continuations, e FIFO reduz a chance de uma VT antiga nunca ser retomada |
| Compensação de bloqueio | Requer uso explícito de `ForkJoinPool.ManagedBlocker` pela aplicação | Acionada **automaticamente** pelo runtime quando uma VT pina, reaproveitando o mesmo mecanismo interno de compensação que `ManagedBlocker` expõe publicamente |
| Configuração | Construtor público (`new ForkJoinPool(...)`) | Propriedades de sistema `jdk.virtualThreadScheduler.*` (Tabela 1.5.2-9) |

> **Insight:** a compensação automática do scheduler de VTs não é um mecanismo novo inventado para Loom — é o mesmo protocolo de `ForkJoinPool.ManagedBlocker` que já existia para permitir que tarefas de um `ForkJoinPool` comum bloqueassem sem matar o paralelismo do pool. O JDK aplica esse protocolo internamente sempre que uma VT vai pinar, o que explica por que o comportamento sob pinning residual é "criar mais threads de plataforma até `maxPoolSize`" em vez de simplesmente travar: é literalmente o mesmo código de compensação do `ForkJoinPool`, reaproveitado.

### GC e o `StackChunk`: o que muda por coletor

Um `StackChunk` é um objeto Java comum do ponto de vista de alocação — vive em uma região do heap e é sujeito a coleta — mas contém referências internas (`derived pointers`, ponteiros calculados a partir de outra referência, comuns em código JIT-compilado) que a maioria dos GCs não precisa lidar em objetos normais. Isso obrigou cada coletor a ganhar um caminho de scan específico para `StackChunk`:

**Tabela 2.5.3-4 — Tratamento de `StackChunk` por coletor (baseline JDK 25)**

| Coletor | O que muda para `StackChunk` | Consequência prática |
|---|---|---|
| **G1** | Escaneado como uma região com bitmap próprio de localização de oops; participa do marking concorrente (SATB) como qualquer objeto referenciado, mas com um closure de scan dedicado para os ponteiros derivados dos frames | Muitas VTs bloqueadas por muito tempo aumentam o volume de objetos "grandes e cheios de referências" que o marking precisa atravessar — mais VTs suspensas, mais trabalho de marking, não só mais heap ocupado |
| **ZGC (generacional, default desde o JDK 23 — JEP 474)** | `StackChunk` é uma alocação comum sujeita a relocação concorrente; acessar frames dentro de um chunk que está sendo relocado passa pela mesma barreira de carga (load barrier via ponteiros coloridos) que qualquer outra referência | O custo de barreira já existe para todo acesso em ZGC — `StackChunk` não introduz uma barreira nova, mas adiciona volume de objetos monitorados durante a fase concorrente |
| **Shenandoah (generacional, product desde o JDK 25 — JEP 521)** | Mesma lógica conceitual do ZGC: forwarding pointers e barreiras de leitura/escrita cobrem o chunk como qualquer objeto realocável | Mesma consequência: volume, não mecanismo novo |

> **Armadilha:** nenhum dos três coletores tem um modo "otimizado para virtual threads" que você liga por flag. O ajuste real é indireto: reduzir o número de VTs suspensas simultaneamente (Semáforo — Módulo 1.5.2, Seção 6) reduz o volume de `StackChunk` vivo, e isso sim move a agulha no tempo de marking/scan. Comparar `-Xlog:gc*` antes e depois de uma migração para VTs (Módulo 1.3.2) continua sendo o único jeito honesto de saber se o perfil de GC mudou.

---

## 5. Ferramentas e Instrumentação

### O evento certo, sem a flag errada

O Módulo 1.5.2 já eliminou `-Djdk.tracePinnedThreads` (removida no JDK 24 junto com o JEP 491 — aceita na linha de comando, não faz absolutamente nada). A única fonte de verdade sobre pinning no baseline é o evento JFR **`jdk.VirtualThreadPinned`**, com o `stackTrace` do ponto de bloqueio.

**Tabela 2.5.3-5 — Campos relevantes de `jdk.VirtualThreadPinned`**

| Campo | Significado |
|---|---|
| `startTime` / `duration` | Quando começou e quanto tempo a VT ficou pinada |
| `eventThread` | A virtual thread que pinou (aparece com seu nome, se nomeada — ver anti-pattern 7, Módulo 1.5.2) |
| `stackTrace` | A pilha no momento do pin — é aqui que se vê o frame nativo ou o `<clinit>` |

### Instrumentação em tempo real com `RecordingStream`

Para produção — e para o laboratório desta seção — a forma correta de contar pinning **de verdade** é consumir o evento via `jdk.jfr.consumer.RecordingStream` (API de streaming do JFR, disponível desde o JDK 14), não inferir pinning a partir de contadores de sucesso de tarefa:

```java
import jdk.jfr.consumer.RecordingStream;
import java.time.Duration;
import java.util.concurrent.atomic.LongAdder;

LongAdder pinnedEvents = new LongAdder();

try (RecordingStream rs = new RecordingStream()) {
    // Threshold explícito — o default de profile.jfc é 20 ms e esconde
    // pinning curto e frequente (ver Módulo 1.5.2, Tabela 1.5.2-7).
    rs.enable("jdk.VirtualThreadPinned").withThreshold(Duration.ofMillis(1));

    rs.onEvent("jdk.VirtualThreadPinned", event -> {
        pinnedEvents.increment();
        System.out.println(event.getThread() + " pinned for "
                + event.getDuration().toMillis() + " ms at:\n"
                + event.getStackTrace());
    });

    rs.startAsync();

    // ... workload roda aqui ...

    rs.stop();
}

System.out.println("Total de eventos de pinning: " + pinnedEvents.sum());
```

> **Insight:** a diferença entre isto e "contar quantas tarefas terminaram com sucesso" (o erro do laboratório original deste módulo, corrigido na Seção 7) é categórica, não sutil. Uma tarefa pinada **também termina com sucesso** — ela só demorou mais e consumiu uma carrier inteira enquanto isso. Contar sucessos mede se o código funciona; contar eventos de `jdk.VirtualThreadPinned` mede se ele pina. São perguntas diferentes, e só a segunda é o assunto deste módulo.

### Monitorando a compensação de carriers

Não existe um evento JFR dedicado a "o scheduler compensou N carriers". O sinal indireto é a contagem de threads de sistema com nome `ForkJoinPool-<n>-worker-<m>` no thread dump (`jcmd <pid> Thread.dump_to_file -format=json`, nunca `jstack` — Módulo 1.5.2, Seção 5) crescendo além do `parallelism` configurado, em direção a `maxPoolSize`:

```bash
jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json

jq -r '.threadDump.threadContainers[].threads[]?.name' /tmp/threads.json \
  | grep -c 'ForkJoinPool-1-worker'
# Comparar esse número, ao longo do tempo, contra jdk.virtualThreadScheduler.parallelism.
# Crescimento sustentado em direção a maxPoolSize é compensação acontecendo AGORA.
```

### `async-profiler` em modo wall: onde o frame nativo aparece

O Módulo 1.5.2 já cobriu `asprof -e wall -t`. O detalhe específico deste módulo: quando o pinning é por downcall nativo, o flame graph de wall-clock mostra o frame do método nativo (JNI ou FFM) diretamente sob o frame Java que o invocou, **sem** um frame de `LockSupport.park` ou `Object.wait` acima dele — porque não houve desmonte. É essa ausência de frame de parking, combinada com um frame nativo largo, que diferencia pinning de espera legítima no flame graph (o Exercício A3 do Módulo 1.5.2 já treina essa distinção via thread dump; aqui o mesmo raciocínio se aplica lendo um flame graph).

---

## 6. Metodologia Prática

### Escolher entre `synchronized` e `j.u.c.locks` pela semântica

Esta é a seção que, na versão anterior deste módulo, prescrevia migrar `synchronized` para `ReentrantLock` "para eliminar pinning". No baseline (JDK 24+, JEP 491) essa migração **não tem efeito sobre pinning** — o monitor de `synchronized` já pertence à virtual thread. A escolha entre as duas formas de lock volta a ser puramente sobre **semântica**, que é como sempre deveria ter sido:

**Tabela 2.5.3-6 — `synchronized` vs. `java.util.concurrent.locks` no baseline**

| Necessidade | `synchronized` | `ReentrantLock` / `java.util.concurrent.locks` |
|---|---|---|
| Seção crítica simples, sem requisitos especiais | Suficiente e mais simples — menos código, sem risco de esquecer `unlock()` | Overkill |
| `tryLock()` com timeout | Não suportado | `tryLock(long, TimeUnit)` |
| Aquisição interrompível | Não suportado | `lockInterruptibly()` |
| *Fairness* (ordem de chegada garantida) | Não suportado | `new ReentrantLock(true)` |
| Múltiplas condições de espera (`Condition`) sobre o mesmo lock | Um único monitor, uma única `wait-set` | `newCondition()` — quantas forem necessárias |
| Introspecção (saber se está travado, por quem, fila de espera) | Não exposto pela API pública | `isLocked()`, `getQueueLength()`, etc. |
| Pinning sob virtual threads (JDK 24+) | **Não pina** — monitor pertence à VT (JEP 491) | Também não pina — nunca pinou |

> **Armadilha:** antes do JEP 491, a linha "pinning sob virtual threads" desta tabela era o critério decisivo, e dominava a decisão inteira. No baseline ela é **irrelevante para a escolha** — ambas as opções se comportam igual em relação a pinning. Decida pelas outras seis linhas. Se seu código já usa `synchronized` e nenhuma das necessidades de `Condition`/`tryLock`/`fairness` se aplica, **não há motivo para migrar** — trocar por trocar é custo de revisão e risco de bug sem benefício, o oposto do que YAGNI pediria.

### Dimensionando o scheduler para o risco de pinning residual

A Tabela 1.5.2-9 (Módulo 1.5.2) já lista `parallelism`, `maxPoolSize` e `minRunnable`. A pergunta de nível 2 é: **quanto de `maxPoolSize` você pode pagar se a compensação saturar?** Cada carrier de compensação é uma thread de plataforma real, com o custo completo descrito na Tabela 1.5.2-5 (~1 MB de stack reservado). Dimensionar `maxPoolSize` sem essa conta é repetir, por outra porta, o erro de `Executors.newFixedThreadPool` com fila ilimitada: um teto que existe no papel mas nunca foi pensado como orçamento de memória real.

```
Orçamento de memória para compensação total (pior caso):
maxPoolSize × ThreadStackSize + overhead de kernel por thread

Exemplo: maxPoolSize = 256, -Xss padrão (1 MB reservado)
256 × 1 MB ≈ 256 MB de espaço de endereçamento reservado
            (RSS real depende da profundidade de pilha efetivamente usada)
```

**Tabela 2.5.3-7 — Matriz de decisão para `maxPoolSize`**

| Cenário | Orientação |
|---|---|
| Nenhuma dependência com JNI/FFM bloqueante conhecida no caminho quente | Manter o default; monitorar `jdk.VirtualThreadPinned` mesmo assim — dependências transitivas mudam |
| Dependência nativa identificada, uso ocasional | Reduzir `maxPoolSize` para um valor que você consiga pagar em memória, e tratar sua saturação como alarme — não como rede de segurança infinita |
| Dependência nativa no caminho quente, uso constante | Não gerenciar via `maxPoolSize`: isolar a chamada nativa em um `ExecutorService` de plataforma dedicado e dimensionado por Little (Módulo 1.5.2, Seção 3), tirando-a do caminho das virtual threads por completo |

### Structured Concurrency como metodologia de orquestração

Fan-out/fan-in feito com `CompletableFuture.allOf`/`anyOf` tem os três problemas já listados no gabarito A2 do Módulo 1.5.2: cancelamento que não interrompe, ausência de relação estrutural entre escopo léxico e tempo de vida das tasks, e propagação de exceção por composição manual. A metodologia prática aqui é simples de enunciar e fácil de esquecer sob pressão de prazo: **toda vez que múltiplas subtarefas concorrentes precisam ser tratadas como uma unidade de falha/sucesso, a pergunta não é "uso `CompletableFuture` ou `StructuredTaskScope`" — é "qual `Joiner` descreve a política que eu preciso"**. A Seção 7 mostra os dois `Joiner`s mais comuns aplicados; a Seção 11 aprofunda como escrever um `Joiner` customizado quando nenhum dos dois serve.

---

## 7. Hands-on / Laboratório

### Objetivo

Substituir o laboratório original — que contava sucessos de tarefa e chamava isso de "detecção de pinning" — por instrumentação real via `RecordingStream`, demonstrar as duas causas residuais de pinning do JDK 25 (frame nativo via FFM; contraste explícito com `synchronized`, que não pina mais), e exercitar `StructuredTaskScope` e `ScopedValue` com a API atual.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25)
SO:       Linux x86-64 (o experimento de FFM usa usleep(3) da libc —
          em Windows, rode em WSL2 ou container Linux)
CPU:      mínimo 4 núcleos
RAM:      mínimo 2 GB disponíveis
Tempo:    ~3 min de execução + 30 min de análise
```

> **Armadilha de compilação:** este laboratório mistura APIs em três estágios de maturidade diferentes. Virtual threads (JEP 444) e a FFM API (JEP 454) são **finais** desde o JDK 21 e 22 respectivamente — nenhuma das duas precisa de `--enable-preview`. `ScopedValue` (JEP 506) é **final desde o JDK 25** — também sem `--enable-preview`. Só `StructuredTaskScope` (JEP 505) continua em preview (5ª rodada) e exige `--enable-preview --release 25` tanto para compilar quanto para executar. Como os experimentos deste laboratório estão no mesmo arquivo, a presença do Experimento 4 obriga a **compilação inteira** a usar `--enable-preview` — mesmo os Experimentos 1–3 não precisando disso isoladamente. Se quiser rodar só os três primeiros sem preview, separe-os em um arquivo à parte.

### Experimento 1 — Throughput: VT vs. platform threads sob I/O

**Listing 2.5.3-1 — `ThroughputComparison.java`**

```java
import java.util.concurrent.*;
import java.util.ArrayList;

public class ThroughputComparison {

    static final int TASKS = 10_000;
    static final int IO_MS = 10;

    public static void main(String[] args) throws Exception {
        var platformPool = Executors.newFixedThreadPool(200);
        long t0 = System.nanoTime();
        var futures = new ArrayList<Future<?>>();
        for (int i = 0; i < TASKS; i++) {
            futures.add(platformPool.submit(() -> {
                Thread.sleep(IO_MS);
                return null;
            }));
        }
        for (var f : futures) f.get();
        long platformMs = (System.nanoTime() - t0) / 1_000_000;
        platformPool.shutdown();

        t0 = System.nanoTime();
        try (var vtPool = Executors.newVirtualThreadPerTaskExecutor()) {
            futures = new ArrayList<>();
            for (int i = 0; i < TASKS; i++) {
                futures.add(vtPool.submit(() -> {
                    Thread.sleep(IO_MS);
                    return null;
                }));
            }
            for (var f : futures) f.get();
        }
        long vtMs = (System.nanoTime() - t0) / 1_000_000;

        long piso = (long) Math.ceil((double) TASKS / 200) * IO_MS;
        System.out.printf("Platform threads (200): %,d ms  (piso analítico: %,d ms)%n",
                platformMs, piso);
        System.out.printf("Virtual threads:        %,d ms  (piso analítico: ~%d ms)%n",
                vtMs, IO_MS);
    }
}
```

### Experimento 2 — Pinning real, contado por evento, não por sucesso

Este é o experimento que a versão anterior deste módulo fazia errado: contava `pinnedCount.incrementAndGet()` a partir de tarefas que **terminavam**, o que produz "100/100" em qualquer JDK, com ou sem pinning. A versão corrigida conta o evento `jdk.VirtualThreadPinned` de verdade, e contrasta duas causas: `synchronized` (não pina mais) e um downcall FFM bloqueante (pina — é uma das duas causas residuais).

**Listing 2.5.3-2 — `PinningStream.java`**

```java
import java.lang.foreign.*;
import java.lang.invoke.MethodHandle;
import java.util.concurrent.*;
import java.util.concurrent.atomic.LongAdder;
import java.time.Duration;
import jdk.jfr.consumer.RecordingStream;

public class PinningStream {

    static final int TASKS = 200;
    static final Object MONITOR = new Object();
    static final MethodHandle USLEEP;

    static {
        Linker linker = Linker.nativeLinker();
        SymbolLookup stdlib = linker.defaultLookup();
        USLEEP = linker.downcallHandle(
                stdlib.find("usleep").orElseThrow(),
                FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.JAVA_INT));
    }

    static void nativeSleep(int micros) {
        try {
            USLEEP.invoke(micros);
        } catch (Throwable t) {
            throw new RuntimeException(t);
        }
    }

    static long runWithPinningCount(Runnable perTask) throws Exception {
        LongAdder pinned = new LongAdder();
        try (RecordingStream rs = new RecordingStream()) {
            rs.enable("jdk.VirtualThreadPinned").withThreshold(Duration.ofMillis(1));
            rs.onEvent("jdk.VirtualThreadPinned", e -> pinned.increment());
            rs.startAsync();

            CountDownLatch latch = new CountDownLatch(TASKS);
            try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
                for (int i = 0; i < TASKS; i++) {
                    exec.submit(() -> {
                        perTask.run();
                        latch.countDown();
                    });
                }
            }
            latch.await();
            rs.stop();
        }
        return pinned.sum();
    }

    public static void main(String[] args) throws Exception {
        // Caso A — synchronized + Thread.sleep: JDK 24+ NÃO pina (JEP 491).
        long pinnedSync = runWithPinningCount(() -> {
            synchronized (MONITOR) {
                try { Thread.sleep(10); } catch (InterruptedException ignored) { }
            }
        });
        System.out.printf("synchronized + Thread.sleep: %d/%d eventos de pinning "
                + "(esperado: 0 no JDK 24+)%n", pinnedSync, TASKS);

        // Caso B — downcall FFM bloqueante: PINA (frame nativo na pilha).
        long pinnedNative = runWithPinningCount(() -> nativeSleep(10_000));
        System.out.printf("downcall FFM (usleep):        %d/%d eventos de pinning "
                + "(esperado: %d — cada task pina)%n", pinnedNative, TASKS, TASKS);
    }
}
```

```bash
javac --release 25 PinningStream.java
java --enable-native-access=ALL-UNNAMED PinningStream
```

> **Nota de compatibilidade:** `--enable-native-access=ALL-UNNAMED` evita o warning de acesso nativo restrito introduzido a partir do JEP 472 (JDK 24). Este experimento **não** usa `--enable-preview` — FFM é final desde o JDK 22.

> **Medido:** o resultado esperado do seu ambiente — não uma medição já colhida — é `pinnedSync = 0` e `pinnedNative = 200`. Se `pinnedSync` vier maior que zero, confira a versão do JDK (`java --version`); se for anterior ao 24, o resultado é o comportamento antigo e não um erro do laboratório. Se `pinnedNative` vier abaixo de 200, o `threshold` do `RecordingStream` pode estar alto demais para a duração real do downcall — reduza para `Duration.ofMicros(100)`.

### Experimento 3 — `StructuredTaskScope` (JEP 505, preview)

**Listing 2.5.3-3 — `FanOutScope.java`**

```java
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

public class FanOutScope {

    static String fetchPrice() throws InterruptedException {
        Thread.sleep(50);
        return "price=42.90";
    }

    static String fetchStock() throws InterruptedException {
        Thread.sleep(30);
        return "stock=17";
    }

    static String fetchReviews() throws InterruptedException {
        Thread.sleep(5);
        return "reviews=4.6";
    }

    public static void main(String[] args) throws Exception {
        long t0 = System.nanoTime();

        try (var scope = StructuredTaskScope.open(
                StructuredTaskScope.Joiner.<Object>allSuccessfulOrThrow())) {

            Subtask<String> price   = scope.fork(FanOutScope::fetchPrice);
            Subtask<String> stock   = scope.fork(FanOutScope::fetchStock);
            Subtask<String> reviews = scope.fork(FanOutScope::fetchReviews);

            scope.join();

            long ms = (System.nanoTime() - t0) / 1_000_000;
            System.out.printf("%s | %s | %s  (%,d ms — piso analítico: ~50 ms)%n",
                    price.get(), stock.get(), reviews.get(), ms);
        }
    }
}
```

```bash
javac --release 25 --enable-preview FanOutScope.java
java --enable-preview FanOutScope
```

> **Medido:** ordem de grandeza esperada, ~50 ms (o maior dos três tempos), não a soma (~85 ms). Se o resultado ficar próximo de 85 ms, as três chamadas não estão de fato concorrentes — confira se `scope.fork` foi chamado três vezes antes do `scope.join()`, e não em sequência com `join()` entre cada `fork()`.

### Experimento 4 — `ScopedValue` (JEP 506, final) propagado através do escopo estruturado

**Listing 2.5.3-4 — `ContextPropagation.java`**

```java
import java.util.concurrent.StructuredTaskScope;

public class ContextPropagation {

    static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

    static String handleSubTask() throws InterruptedException {
        Thread.sleep(10);
        // O valor está disponível aqui SEM ter sido passado como parâmetro —
        // herdado automaticamente pela subtask do StructuredTaskScope.
        return "processado por " + REQUEST_ID.get();
    }

    public static void main(String[] args) throws Exception {
        ScopedValue.where(REQUEST_ID, "REQ-001").run(() -> {
            try (var scope = StructuredTaskScope.open(
                    StructuredTaskScope.Joiner.<Object>allSuccessfulOrThrow())) {

                var sub = scope.fork(ContextPropagation::handleSubTask);
                scope.join();
                System.out.println(sub.get());
            } catch (Exception e) {
                throw new RuntimeException(e);
            }
        });
    }
}
```

```bash
# ScopedValue é final — mas o arquivo usa StructuredTaskScope, então
# a compilação da unidade inteira ainda exige --enable-preview.
javac --release 25 --enable-preview ContextPropagation.java
java --enable-preview ContextPropagation
```

### Critério de sucesso

- [ ] `ThroughputComparison`: virtual threads terminam próximo do piso de ~10 ms; platform threads (200), próximo de `⌈10000/200⌉ × 10 = 500 ms`.
- [ ] `PinningStream`: `synchronized` + `Thread.sleep` produz **0** eventos `jdk.VirtualThreadPinned`; o downcall FFM produz **200/200**.
- [ ] `FanOutScope`: conclui perto de 50 ms, não perto de 85 ms.
- [ ] `ContextPropagation`: a subtask imprime `REQ-001` sem que o valor tenha sido passado como argumento de método.
- [ ] Você sabe apontar, sem consultar o texto, por que o Experimento 2 é uma correção e não apenas uma reformulação do laboratório anterior.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.** Os números são ilustrativos da forma do problema, não medições colhidas.

### Caso 1 — A compensação que devolveu o custo que a migração eliminou

**Sintoma.** A plataforma de leilão descrita na Seção 1: latência em degraus, coincidindo com a ativação de um provedor de risco de crédito via JNI, e um número de threads de sistema visivelmente maior do que o esperado para uma aplicação inteiramente em virtual threads.

**Primeira hipótese, descartada rápido.** "`synchronized` está pinando" — busca no código não encontrou nenhum bloco `synchronized` no caminho do provedor de risco. Correto: em JDK 25, essa hipótese nem deveria ser a primeira.

**Medição.** JFR com `jdk.VirtualThreadPinned#threshold=1ms` mostrou milhares de eventos por minuto durante os leilões de alto volume, todos com o mesmo `stackTrace`: um frame JNI dentro da biblioteca do provedor de risco, chamado a partir de `RiskClient.score()`. Em paralelo, `jcmd <pid> Thread.dump_to_file -format=json` mostrou o número de workers `ForkJoinPool-1-worker-*` subindo de ~8 (o `parallelism` configurado) para mais de 200 durante os picos — a compensação automática do scheduler (Seção 4) tentando repor a capacidade perdida pelo pinning.

**Causa raiz.** `jdk.virtualThreadScheduler.maxPoolSize` estava no default (256), nunca dimensionado conscientemente. Sob o volume do leilão, a fração de tempo pinada (`f` no modelo da Seção 3) crescia o suficiente para empurrar `carriers_necessárias` para perto do teto — e com ele, o custo de memória de ~200 threads de plataforma reais, cada uma com stack reservada, exatamente o custo que a migração para virtual threads pretendia eliminar.

**Correção.** Isolar as chamadas ao `RiskClient` em um `ExecutorService` de plataforma pequeno e dedicado, dimensionado por Little's Law sobre a latência real do provedor (não pelo `maxPoolSize` do scheduler de VTs), tirando esse tráfego do caminho de compensação por completo. `maxPoolSize` foi reduzido de 256 para 32 — um valor que a equipe conseguia justificar em memória — e sua saturação virou alerta, não rede de segurança silenciosa.

**Lição metodológica.** Compensação de carriers é o scheduler absorvendo pinning residual às suas custas. Funciona até saturar — e quando satura, o sistema regride, sem aviso prévio no código, para o mesmo perfil de custo que existia antes da migração. Dimensionar `maxPoolSize` como um orçamento de memória, e não deixá-lo no default por omissão, é parte do trabalho de migrar para virtual threads — não um detalhe de tuning avançado opcional.

### Caso 2 — O `StructuredTaskScope` que não compilava, por um motivo diferente do esperado

**Sintoma.** Um time atualizou o JDK de um serviço de 21 para 25 e o build quebrou em uma classe de agregação que usava `StructuredTaskScope.ShutdownOnFailure`, copiada de um artigo técnico de 2023 durante a adoção original em JDK 21.

**Primeira hipótese, incompleta.** "É só uma classe que foi renomeada, deve ter um equivalente direto." A equipe procurou por `ShutdownOnFailure` na documentação do JDK 25 e não encontrou — nem renomeada, nem depreciada com aviso de migração automática.

**O que a investigação mostrou.** `StructuredTaskScope.ShutdownOnFailure` e `ShutdownOnSuccess` foram **removidas**, não renomeadas. Entre o JDK 21 (JEP 453, primeira preview) e o JDK 25 (JEP 505, quinta preview), a API foi redesenhada: o escopo passou a ser aberto por `StructuredTaskScope.open(...)`, e a política de tratamento de falha/sucesso — antes fixada em subclasses — passou a ser um objeto `Joiner` passado como argumento. Nenhuma versão intermediária manteve as duas formas simultaneamente com deprecação suave: cada preview de Structured Concurrency alterou a forma pública da API, porque é, precisamente, ainda uma preview.

**Causa raiz.** Depender de uma API em preview, referenciada a partir de conteúdo externo desatualizado, sem checar a preview em vigor no baseline do projeto antes de escrever o código.

**Correção.** Reescrita para `StructuredTaskScope.open(Joiner.allSuccessfulOrThrow())`, conforme a Seção 7. O comportamento funcional era equivalente ao que `ShutdownOnFailure` + `throwIfFailed()` ofereciam; a diferença foi inteiramente de forma de API.

**Lição metodológica.** "Preview" no changelog de uma JEP não é um aviso decorativo — é um contrato explícito de que a forma pública pode mudar entre versões, e mudou, quatro vezes, entre o JDK 21 e o JDK 25. Qualquer código de produção que dependa de uma API em preview precisa de um processo de revisão amarrado à versão do JDK em uso — não à data em que o exemplo foi copiado.

---

## 9. Anti-patterns

### 1. Migrar `synchronized` → `ReentrantLock` "para eliminar pinning"

```java
// Ação sem efeito no baseline (JDK 24+, JEP 491):
// trocar isto...
synchronized (this) { /* código com I/O bloqueante */ }
// ...por isto, esperando resolver pinning:
lock.lock();
try { /* mesmo código */ } finally { lock.unlock(); }
```

Ambas as formas se comportam **identicamente** em relação a pinning desde o JEP 491 — nenhuma pina por causa do bloqueio em si. Decida entre as duas pela Tabela 2.5.3-6 (fairness, `tryLock`, `Condition`, interruptibilidade) — nunca por pinning.

### 2. Presumir framework web com virtual threads habilitadas por default

```properties
# Isto NÃO acontece sozinho em nenhum destes frameworks:
# Spring Boot 3.2+: exige spring.threads.virtual.enabled=true
# Quarkus: exige @RunOnVirtualThread no endpoint/método
```

**Tabela 2.5.3-8 — Quem usa virtual threads por default**

| Framework | Comportamento default | Como habilitar |
|---|---|---|
| Spring Boot 3.2+ | **Desabilitado** — threads de plataforma | `spring.threads.virtual.enabled=true` |
| Quarkus | **Desabilitado**, por endpoint | Anotar o método com `@RunOnVirtualThread` |
| Helidon Nima | **Habilitado por default** | É o único dos três com esse default; não requer opt-in |

Presumir o default errado significa medir "virtual threads" em produção enquanto a aplicação inteira ainda roda em um pool de plataforma, sem qualquer erro que denuncie isso.

### 3. Confiar em contagem de sucesso de tarefa como prova de ausência de pinning

```java
// Não prova NADA sobre pinning — uma tarefa pinada também incrementa isto:
AtomicInteger done = new AtomicInteger();
// ...
done.incrementAndGet();
System.out.println(done.get() + "/100 tarefas concluídas"); // sempre "100/100"
```

O único jeito de saber se houve pinning é consumir o evento `jdk.VirtualThreadPinned` (Seção 5/7). "A tarefa terminou" e "a tarefa não pinou" são afirmações independentes.

### 4. Ignorar pinning residual de bibliotecas nativas por achar que o JEP 491 "resolveu tudo"

```java
// JDK 25 não elimina pinning por JNI/FFM — só por synchronized/wait.
virtualThread.start(() -> nativeCompress(buffer)); // ainda pina
```

O JEP 491 fechou uma causa específica. As duas causas residuais (frame nativo; `<clinit>`) continuam presentes em qualquer versão do baseline, e bibliotecas de compressão, criptografia e drivers legados são candidatas comuns.

### 5. CPU-bound em virtual threads

```java
// Sem ponto de unmount: idêntico a um pool fixo de N carriers, com
// overhead adicional de agendamento — sem ganho nenhum.
for (int i = 0; i < 1_000_000; i++) {
    Thread.ofVirtual().start(() -> heavyMatrixMultiplication());
}
```

### 6. `Thread.sleep()` como mecanismo de coordenação

```java
// Funciona, mas não é sincronização — é uma aposta em timing.
Thread.sleep(100); // "deve dar tempo da outra thread terminar"
```

Em virtual threads o `sleep` desmonta corretamente (não pina), mas isso não o torna uma primitiva de coordenação — use `CountDownLatch`, `Semaphore` ou `StructuredTaskScope.join()`.

---

## 10. Checklist Operacional

### Antes de produção

- [ ] `jdk.virtualThreadScheduler.parallelism` e `maxPoolSize` foram definidos conscientemente — não deixados no default por omissão — e `maxPoolSize` foi traduzido em orçamento de memória (Seção 6)?
- [ ] Todas as dependências com JNI/FFM no caminho quente foram mapeadas e, onde bloqueantes, isoladas em pool de plataforma dedicado?
- [ ] O framework HTTP em uso foi explicitamente configurado para virtual threads (Tabela 2.5.3-8) — e não presumido?
- [ ] Existe instrumentação de `jdk.VirtualThreadPinned` via `RecordingStream` (ou JFR contínuo) rodando em produção, com threshold ajustado — não só nos laboratórios?
- [ ] Todo uso de `synchronized`/`ReentrantLock` no código foi decidido pela Tabela 2.5.3-6, e nenhuma migração foi feita "por precaução contra pinning"?
- [ ] Código com `StructuredTaskScope` está compilado contra a preview correspondente ao JDK de produção, e não copiado de material anterior a 2025 (`ShutdownOnFailure`/`ShutdownOnSuccess`)?
- [ ] `ScopedValue` é usado apenas como contexto imutável — cache de recurso caro continua sendo responsabilidade de um pool explícito (Módulo 1.5.2, Anti-pattern 3)?

### Durante o incidente

- [ ] Coletado `jcmd <pid> Thread.dump_to_file -format=json` e contada a quantidade de workers `ForkJoinPool-*-worker-*` — está acima do `parallelism` configurado?
- [ ] JFR coletado com `jdk.VirtualThreadPinned#threshold` reduzido a 1 ms antes de concluir "não há pinning"?
- [ ] O `stackTrace` do evento aponta para frame nativo ou `<clinit>` — e não para uma suposição não verificada?
- [ ] Distinguido pinning (carriers ocupadas, eventos presentes) de starvation (VTs `RUNNABLE` esperando carrier livre, sem eventos de pinning) de espera legítima por recurso a jusante (Módulo 1.5.2, Caso 1)?
- [ ] Se a causa é compensação saturada: a correção aplicada foi isolar a chamada bloqueante, e não apenas subir `maxPoolSize` para "dar mais espaço" — o que apenas adia o mesmo teto?

---

## 11. Deep Dive

### Escrevendo um `Joiner` customizado

Os `Joiner`s prontos (`allSuccessfulOrThrow`, `anySuccessfulResultOrThrow`, entre outros expostos por `StructuredTaskScope.Joiner`) cobrem as políticas mais comuns de fan-out. Quando nenhuma serve — por exemplo, "espere todas, mas tolere até duas falhas, e componha o resultado parcial" — a interface `Joiner` permite uma implementação própria, decidindo, a cada subtask concluída, se o escopo deve cancelar as demais, e produzindo o resultado final quando o escopo se fecha.

> **Armadilha:** `Joiner` faz parte de uma API ainda em preview (JEP 505, 5ª rodada). A forma exata dos métodos que uma implementação customizada precisa sobrescrever **mudou entre revisões da preview** e pode mudar de novo antes da finalização. Trate qualquer exemplo de `Joiner` customizado — inclusive deste módulo — como ilustrativo da ideia, e confira a assinatura exata contra o JavaDoc da build em uso antes de levar a produção:

```java
// Esboço conceitual — confira a assinatura exata na build em uso.
class ToleratingJoiner<T> implements StructuredTaskScope.Joiner<T, java.util.List<T>> {
    private final int maxFailures;
    private final java.util.concurrent.atomic.AtomicInteger failures = new java.util.concurrent.atomic.AtomicInteger();
    private final java.util.List<T> results = java.util.Collections.synchronizedList(new java.util.ArrayList<>());

    ToleratingJoiner(int maxFailures) { this.maxFailures = maxFailures; }

    // Chamado a cada subtask concluída; retorno indica se o escopo deve
    // cancelar as subtasks restantes.
    public boolean onComplete(StructuredTaskScope.Subtask<? extends T> subtask) {
        if (subtask.state() == StructuredTaskScope.Subtask.State.SUCCESS) {
            results.add(subtask.get());
        } else if (failures.incrementAndGet() > maxFailures) {
            return true; // excedeu a tolerância: cancela o restante
        }
        return false;
    }

    public java.util.List<T> result() { return results; }
}
```

O valor de escrever um `Joiner` próprio não é sintático — é preservar a garantia estrutural (nenhuma subtask sobrevive ao escopo) mesmo para políticas de erro que a biblioteca padrão não previu.

### Herança de `ScopedValue` através de `StructuredTaskScope`

Quando uma subtask é criada com `scope.fork(...)` dentro de um bloco `ScopedValue.where(...).run(...)`, o valor vinculado é herdado automaticamente pela subtask — sem passagem explícita de parâmetro, como demonstrado no Experimento 4. Isso não é mágica de reflexão: o vínculo de um `ScopedValue` é, internamente, uma estrutura imutável associada à execução corrente, e o `StructuredTaskScope` propositalmente propaga essa associação para as virtual threads que ele cria, porque a garantia estrutural do escopo (a subtask não sobrevive ao bloco) torna seguro fazer essa herança sem risco de vazamento — a subtask nunca vive além do ponto em que o `ScopedValue` deixaria de ser válido de qualquer forma.

> **Insight:** essa propagação automática é a razão prática, e não apenas estilística, para preferir `ScopedValue` a `ThreadLocal` em código que usa `StructuredTaskScope`: `ThreadLocal` não tem esse comportamento de herança — cada subtask começa com seu próprio mapa vazio, e propagar contexto manualmente para dentro de cada `fork()` é exatamente o tipo de código repetitivo e fácil de esquecer que motivou a API.

### Matriz de adoção por framework — o que verificar antes de declarar "estamos em virtual threads"

A Tabela 2.5.3-8 resume o default; a checagem operacional vai além disso:

**Tabela 2.5.3-9 — O que auditar por framework**

| Framework | Onde confirmar que VT está realmente ativo |
|---|---|
| Spring Boot 3.2+ | `ApplicationAvailability`/logs de startup citam `virtual`; ou inspecionar o `TaskExecutor` injetado e confirmar que é um `VirtualThreadTaskExecutor` |
| Quarkus | O método anotado com `@RunOnVirtualThread` — anotações ausentes silenciosamente mantêm o método no executor padrão |
| Helidon Nima | Comportamento default, mas ainda vale confirmar via thread dump (`jcmd`) que as threads que atendem requisições são `VirtualThread`, não `ForkJoinPool` workers do commonPool |

Em todos os três casos, a fonte de verdade final é a mesma: `jcmd <pid> Thread.dump_to_file -format=json` e observar se as threads que processam requisição aparecem como virtual threads agrupadas sob um container, e não como um pool fixo de threads de plataforma nomeadas pelo framework.

---

## 12. Exercícios

### Básico

**B1.** Explique, em uma frase cada, a diferença entre pinning, starvation e compensação de carriers (Tabela 2.5.3-2). Dê um sinal observável (evento JFR ou padrão de thread dump) que distingue cada um dos outros dois.

**B2.** Por que `jdk.internal.vm.Continuation` não é uma classe que você deveria importar ou usar diretamente em código de aplicação, mesmo sabendo agora que ela existe?

**B3.** Um colega propõe migrar todo `synchronized` de um serviço para `ReentrantLock` "porque estamos indo para virtual threads e isso evita pinning". O serviço já roda em JDK 25. O que está errado no raciocínio, e que pergunta você faria antes de aprovar o PR?

### Intermediário

**I1.** Um JFR de produção, coletado com o `profile.jfc` padrão, não mostra nenhum evento `jdk.VirtualThreadPinned`, mas o throughput sob uma dependência nativa específica está abaixo do esperado. Isso é suficiente para descartar pinning como causa? Justifique usando a Tabela 1.5.2-7.

**I2.** Reescreva este trecho para não depender de uma API removida do JDK 25, preservando o comportamento (cancelar as demais subtarefas na primeira falha):

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var a = scope.fork(this::fetchA);
    var b = scope.fork(this::fetchB);
    scope.join();
    scope.throwIfFailed();
    return combine(a.get(), b.get());
}
```

**I3.** Um serviço define `jdk.virtualThreadScheduler.maxPoolSize=32` sem nenhuma análise prévia, "porque parecia um número razoável". Que pergunta da Seção 6 essa decisão pulou, e que consequência ela pode ter tanto se o valor for baixo demais quanto alto demais?

### Avançado

**A1.** Usando o modelo da Seção 3 (`carriers_necessárias ≈ p / (1 − f)`), calcule `f` máximo tolerável para `p = 16` sem estourar `maxPoolSize = 64`. Em seguida, descreva como você mediria `f` de verdade em produção, sem depender só da fórmula.

**A2.** Implemente um `Joiner` customizado (esboço da Seção 11 como ponto de partida) que produza um resultado parcial quando pelo menos metade das subtarefas tiver sucesso, e cancele o restante quando isso for atingido. Explique por que a garantia estrutural do `StructuredTaskScope` (nenhuma subtask sobrevive ao escopo) continua valendo mesmo com essa política não-padrão.

**A3.** Um time relata que, após migrar para virtual threads, o footprint de heap cresceu de forma consistente com o número de conexões simultâneas de longa duração (WebSocket), mesmo sem nenhum `synchronized` nem dependência nativa envolvida. Usando a Tabela 2.5.3-4, explique o mecanismo mais provável, e proponha duas medições (uma de JFR, uma de GC log) que confirmariam ou descartariam a hipótese antes de qualquer mudança de código.

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1:** *Pinning:* uma VT bloqueia sem liberar a carrier — sinal: evento `jdk.VirtualThreadPinned` com stack trace apontando para frame nativo ou `<clinit>`. *Starvation:* há VTs prontas (`RUNNABLE`) mas nenhuma carrier livre para executá-las, com ou sem pinning envolvido — sinal: acúmulo em `jdk.ThreadPark`/`jdk.VirtualThreadSubmitFailed`, sem necessariamente nenhum evento de pinning. *Compensação:* o scheduler cria carriers de plataforma extras para absorver pinning — sinal: contagem de workers `ForkJoinPool-*-worker-*` no thread dump crescendo além do `parallelism` configurado. A diferença central: pinning é causa, compensação é a reação do runtime a essa causa, e starvation pode acontecer mesmo sem nenhuma das duas (simplesmente não há carriers suficientes para a demanda).

**B2:** Porque é uma classe **interna** (`jdk.internal.vm`, não exportada pelo módulo `java.base` para uso público) — não faz parte da API suportada, pode mudar de forma sem aviso entre versões, e não tem nenhuma garantia de compatibilidade. Ela existe para implementar `VirtualThread`, não para ser consumida por código de aplicação. Saber que ela existe ajuda a entender o mecanismo (Seção 4); usá-la diretamente é acoplar seu código a um detalhe de implementação da JVM.

**B3:** O raciocínio erra a premissa: em JDK 25 (JEP 491), `synchronized` **já não pina** — a migração para `ReentrantLock` não muda nada em relação a pinning, porque não havia mais pinning por `synchronized` para eliminar. A pergunta a fazer: "qual necessidade de `tryLock`, `Condition`, fairness ou interrupção estamos resolvendo com essa migração?" (Tabela 2.5.3-6). Se a resposta for só "pinning", o PR deve ser rejeitado — ele reintroduz custo de revisão e risco sem nenhum ganho, o oposto do que uma migração deveria entregar.

**I1:** Não é suficiente. `jdk.VirtualThreadPinned` no `profile.jfc` tem threshold de 20 ms (Tabela 1.5.2-7) — pinning mais curto, que sob alta frequência é exatamente o que arruína throughput agregado, não produz evento nenhum nessa configuração. Antes de descartar pinning, é preciso refazer a coleta com `jfr configure jdk.VirtualThreadPinned#threshold=1ms` (ou menor) e só então concluir. Ausência de evento com o threshold ajustado é evidência válida; ausência com o threshold default não é.

**I2:** `ShutdownOnFailure` foi removida; a forma equivalente com a API atual (JEP 505) usa `Joiner.allSuccessfulOrThrow()`, que já cancela as demais subtarefas e propaga a primeira falha via `scope.join()`:

```java
try (var scope = StructuredTaskScope.open(
                     StructuredTaskScope.Joiner.<Object>allSuccessfulOrThrow())) {
    var a = scope.fork(this::fetchA);
    var b = scope.fork(this::fetchB);
    scope.join();
    return combine(a.get(), b.get());
}
```

Note que `throwIfFailed()` desaparece — a propagação de exceção já acontece dentro de `join()` com este `Joiner`.

**I3:** A decisão pulou a pergunta "que orçamento de memória este `maxPoolSize` representa, e é isso que eu quero pagar?" (Seção 6). Se **baixo demais** para o pinning residual real do sistema: a compensação satura cedo, e a partir daí throughput cai como se `maxPoolSize` fosse o tamanho de um pool de plataforma fixo — o pior dos dois mundos, porque a aplicação "acha" que está em virtual threads mas se comporta como se não estivesse. Se **alto demais** sem necessidade: nenhum efeito na maior parte do tempo, mas remove o sinal de alarme — um pinning residual que cresce lentamente não é percebido até consumir memória suficiente para afetar o processo por outra via (ex.: pressão em `-Xmx` compartilhado com heap).

**A1:** `carriers_necessárias = p / (1 − f) ≤ maxPoolSize` → `16 / (1 − f) ≤ 64` → `1 − f ≥ 16/64 = 0,25` → `f ≤ 0,75`. Ou seja, o modelo tolera até 75% do tempo de cada tarefa em seção pinada antes de estourar o teto — um número alto porque `maxPoolSize` está generoso frente a `p`. *Medir `f` de verdade:* somar a `duration` de todos os eventos `jdk.VirtualThreadPinned` em uma janela de tempo e dividir pelo tempo total de CPU-carrier disponível na mesma janela (`parallelism × duração_da_janela`) dá uma estimativa direta de `f` — mais confiável que inferir da fórmula isolada, que é uma aproximação de regime estacionário (ver Armadilha da Seção 3).

**A2:** Esboço: manter contador de sucessos e total; em `onComplete`, se `state() == SUCCESS`, incrementar sucessos e adicionar ao resultado parcial; quando `sucessos ≥ ceil(total/2)`, retornar `true` para cancelar as subtarefas restantes; `result()` retorna a lista parcial acumulada. A garantia estrutural do `StructuredTaskScope` não depende da política do `Joiner` — ela é implementada pelo próprio `close()` do escopo, que sempre aguarda e cancela as subtarefas remanescentes ao sair do bloco `try`, **independentemente** de qual `Joiner` foi usado ou de quando ele decidiu cancelar. O `Joiner` decide *quando* cancelar; o escopo garante que o cancelamento *sempre* acontece antes de o bloco terminar.

**A3:** O mecanismo mais provável, pela Tabela 2.5.3-4: cada conexão WebSocket de longa duração mantém uma virtual thread suspensa (aguardando o próximo evento), e cada uma dessas VTs suspensas tem seu `StackChunk` vivo no heap, sujeito a scan de GC como qualquer objeto referenciado — sem nenhuma relação com `synchronized` ou bibliotecas nativas, que não são a causa aqui. *Medição 1 (JFR):* habilitar `jdk.VirtualThreadStart`/`End` com amostragem, ou simplesmente contar VTs ativas simultâneas via `jcmd Thread.dump_to_file`, e correlacionar o número com o tamanho do heap ocupado ao longo do tempo. *Medição 2 (GC log):* comparar `-Xlog:gc*` antes e depois do crescimento de conexões — se o heap ocupado após GC (`used after GC`) cresce proporcionalmente ao número de conexões simultâneas, e não ao tráfego de mensagens, a hipótese de `StackChunk` acumulado se sustenta; se o crescimento acompanhar mensagens processadas em vez de conexões abertas, a causa é outra (provavelmente alocação normal no fluxo de processamento, não VTs suspensas).

</details>

---

## 13. Resumo Executivo

- **Pinning, starvation e compensação são três efeitos diferentes** que se parecem no sintoma (throughput baixo, carriers ocupadas) e exigem diagnóstico e correção diferentes — confundi-los leva a corrigir a causa errada.
- **O algoritmo de freeze copia frames Java para um `StackChunk` no heap e para exatamente no primeiro frame nativo.** É um limite físico do mecanismo, não uma falha: a JVM não sabe serializar código C para o heap.
- **`jdk.internal.vm.Continuation`, não `java.lang.Continuation`.** É uma classe interna, não pública, e não deve ser usada por código de aplicação.
- **O scheduler de virtual threads é um `ForkJoinPool` dedicado**, distinto do `commonPool()`, rodando em `asyncMode=true` (FIFO), com compensação automática que reaproveita o mesmo protocolo de `ForkJoinPool.ManagedBlocker`.
- **`jdk.virtualThreadScheduler.maxPoolSize` é um orçamento de memória, não uma rede de segurança infinita.** Sob pinning residual e alta concorrência, a compensação pode devolver o custo de memória de threads que a migração para virtual threads pretendia eliminar.
- **No baseline (JDK 24+, JEP 491), `synchronized` não pina.** As causas residuais são frame nativo (JNI/FFM) e `<clinit>` em execução — nenhuma delas se resolve trocando `synchronized` por `ReentrantLock`. Escolha entre as duas formas pela semântica (Tabela 2.5.3-6), não por medo de pinning.
- **A única fonte de verdade sobre pinning é o evento JFR `jdk.VirtualThreadPinned`**, consumido via `RecordingStream` com threshold ajustado. `-Djdk.tracePinnedThreads` foi removida no JDK 24 e não deve aparecer em nenhum runbook.
- **Contar sucesso de tarefa não mede pinning.** Uma tarefa pinada também termina — o sintoma só aparece no evento de scheduler, nunca em um contador de conclusão.
- **`StructuredTaskScope` (JEP 505) ainda é preview no JDK 25** — 5ª rodada, API construída em torno de `open(Joiner)`. `ShutdownOnFailure`/`ShutdownOnSuccess` foram removidas, não renomeadas.
- **`ScopedValue` (JEP 506) é final desde o JDK 25** e é herdado automaticamente por subtasks de `StructuredTaskScope`, sem passagem explícita — diferença prática, não apenas estilística, frente a `ThreadLocal`.
- **Nenhum dos três frameworks web populares habilita virtual threads sem opt-in explícito, exceto Helidon Nima.** Spring Boot 3.2+ exige `spring.threads.virtual.enabled=true`; Quarkus exige `@RunOnVirtualThread` por método.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.5.4

Este módulo aprofundou o scheduler, o mecanismo de freeze/thaw e a interação com GC das virtual threads — todos fenômenos que acontecem **entre** threads e recursos compartilhados (locks, monitores, o próprio heap). O Módulo 2.5.4 — **False Sharing e `@Contended`** — muda a lente para dentro de uma única linha de cache: o que acontece quando threads genuinamente independentes, sem nenhum lock entre elas, ainda destroem o desempenho umas das outras por dividirem a mesma linha de 64 bytes.

### O que você aprenderá

- Por que dois contadores "independentes" em campos adjacentes de uma classe podem gerar 5× de degradação sob concorrência, sem nenhuma exceção nem contenção de lock visível.
- O protocolo MESI de coerência de cache e como um `Thread.sleep` ou um `synchronized` não têm nada a ver com esse tipo de degradação — é uma camada abaixo de qualquer sincronização de aplicação.
- `@jdk.internal.vm.annotation.Contended` e o padding manual como alternativa.
- Como flame graphs e contadores de hardware (`perf stat`) tornam false sharing visível quando o profiling em nível de método não mostra nada de anormal.

### Evolução de conhecimento

**Tabela 2.5.3-10 — Da compensação de threads ao hardware de cache**

| Conceito em 2.5.3 | Como evolui em 2.5.4 |
|---|---|
| `StackChunk` como objeto no heap sujeito a GC | Layout de campos dentro de um objeto e sua relação com linhas de cache de 64 bytes |
| Compensação de carriers como custo invisível até saturar | False sharing como custo invisível até o profiling certo (contadores de hardware) revelar |
| `jdk.VirtualThreadPinned` como único sinal confiável | `perf stat` / `perf c2c` como sinal confiável para contenção de cache, onde JFR não ajuda |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| [JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491) | JEP | A mudança central deste módulo: o que foi alterado no runtime, o que continua pinando, e a remoção de `jdk.tracePinnedThreads`. |
| [JEP 505 — Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505) | JEP | A API atual de `StructuredTaskScope`/`Joiner`, e por que ela foi redesenhada a partir da geração `ShutdownOnFailure`. |
| [JEP 506 — Scoped Values](https://openjdk.org/jeps/506) | JEP | Final no JDK 25. A semântica de herança por `StructuredTaskScope` explorada na Seção 11. |
| [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444) | JEP | A especificação original (JDK 21) do modelo de scheduler e do mecanismo de mount/unmount que este módulo aprofunda. |
| [JEP 454 — Foreign Function & Memory API](https://openjdk.org/jeps/454) | JEP | Base da API usada no Experimento 2 (Seção 7) para demonstrar pinning residual por downcall nativo. |
| [OpenJDK — `Continuation.java`, `VirtualThread.java`](https://github.com/openjdk/jdk/tree/master/src/java.base/share/classes/jdk/internal/vm) | Código | Fonte primária para freeze/thaw e `StackChunk`, sem intermediários. |
| Módulo 1.5.2 — Threads, Thread Pools e Virtual Threads | Módulo do curso | Pré-requisito direto: modelo mental de mount/unmount, dimensionamento de pool, JFR básico de VT. |
| Módulo 2.5.2 — ForkJoinPool e Work-Stealing | Módulo do curso | Pré-requisito direto: a estrutura de deque e work-stealing que o scheduler de VTs reaproveita. |

---

## Changelog da Reescrita

Lista do que mudou nesta reescrita, por quê, e a severidade original do achado (classificação da Camada 12 do meta-prompt: Bloqueante / Importante / Refinamento).

- **[Bloqueante]** Diagrama e todo o texto de pinning rotulavam `synchronized` como causa de pinning sem qualificador de versão — folclore obsoleto desde o JEP 491 (JDK 24). Reescrito com o antes/depois explícito (JDK 21–23 vs. JDK 24+) e as duas causas residuais reais (frame nativo, `<clinit>`).
- **[Bloqueante]** "ForkJoinPool scheduler = `ForkJoinPool.commonPool()`" era factualmente falso. Corrigido em toda a Seção 4: o scheduler é uma instância dedicada, com `asyncMode=true` e compensação automática — nunca o `commonPool()`.
- **[Bloqueante]** `java.lang.Continuation` — pacote incorreto. Corrigido para `jdk.internal.vm.Continuation` em todas as menções, com nota explícita de que é classe interna, não pública.
- **[Bloqueante]** Propriedades inventadas `-Djava.lang.virtualThreads.maxPoolSize`/`parallelism`. Corrigidas para `jdk.virtualThreadScheduler.parallelism`/`maxPoolSize` (as reais), com tabela de propriedades.
- **[Bloqueante]** `-Djdk.tracePinnedThreads` apresentada como ferramenta funcional — foi removida no JDK 24. Removida toda prescrição; substituída integralmente por instrumentação do evento JFR `jdk.VirtualThreadPinned` via `RecordingStream`.
- **[Bloqueante]** Structured Concurrency documentada com `ShutdownOnFailure`/`ShutdownOnSuccess` (API removida). Reescrita para `StructuredTaskScope.open(Joiner...)` (JEP 505, 5ª preview), com um War Story (Caso 2) dedicado exatamente a essa armadilha de migração.
- **[Bloqueante]** Seção inteira "Eliminar pinning: migrar synchronized→ReentrantLock" — folclore morto no baseline. Substituída por "Escolher entre `synchronized` e `j.u.c.locks` pela semântica" (Tabela 2.5.3-6: fairness, `tryLock`, `Condition`, interruptibilidade).
- **[Bloqueante]** Lab "Experimento 2" contava sucessos de tarefa (`pinnedCount.incrementAndGet()` dentro da tarefa) e nunca mediu pinning de fato — sempre "100/100" independente do JDK. Reescrito para instrumentar via `RecordingStream` filtrando `jdk.VirtualThreadPinned`, contando eventos reais, contrastando `synchronized` (0 eventos no JDK 25) com um downcall FFM bloqueante (pinning real, mensurável).
- **[Bloqueante]** Gabarito da autoavaliação ensinava o folclore pré-JEP 491 como resposta correta. Reescrito integralmente refletindo o estado pós-JEP 491 em todas as questões que tocam pinning.
- **[Bloqueante]** JEPs citados desatualizados (453/446 em vez de 505/506) e ausência do JEP 491. Corrigido: JEP 505 (Structured Concurrency, 5ª preview), JEP 506 (Scoped Values, final), JEP 491 (fim do pinning por `synchronized`) citados explicitamente na Seção 14 e ao longo do texto.
- **[Bloqueante]** Afirmação de que Spring Boot/Quarkus/Helidon habilitam virtual threads por default — falsa para dois dos três. Corrigido com matriz precisa: Spring Boot 3.2+ e Quarkus são opt-in; só Helidon Nima usa VT por padrão.
- **[Importante]** War Stories sem citação nem rótulo de caso composto. Rotuladas explicitamente como "caso composto para fins didáticos, baseado em padrões recorrentes" na abertura da Seção 1 e da Seção 8.
- **[Importante]** Instruções de compilação incorretas (`--enable-preview --release 21` para todo o laboratório, incluindo virtual threads, que são final desde o JDK 21). Corrigidas: virtual threads e FFM sem preview; `ScopedValue` final sem preview desde o JDK 25; apenas `StructuredTaskScope` exige `--enable-preview --release 25`, com nota explicando por que a mistura no mesmo arquivo obriga a preview inteira.
- **[Importante]** Template de 11 seções, sem callouts padronizados, sem Checklist Operacional nem Deep Dive. Reestruturado para as 14 seções da Camada 6, com callouts padronizados sem emoji (`Armadilha`, `Insight`, `Medido`, `Fonte primária`, `Específico de versão`), Objetivos de Aprendizagem, Checkpoints intermediários, Checklist Operacional, Deep Dive, Resumo Executivo e Próximo Módulo.
- **[Refinamento]** Módulo não construía sobre os pré-requisitos do próprio curso (1.5.2, 2.5.2). Reescrito para se apoiar explicitamente neles — mount/unmount e work-stealing não são redefinidos, apenas referenciados e aprofundados (freeze/thaw detalhado, compensação, `StackChunk` por coletor, `ThreadLocal` vs. escala).
