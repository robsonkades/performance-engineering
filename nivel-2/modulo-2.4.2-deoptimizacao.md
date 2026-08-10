# Módulo 2.4.2 — Deoptimização: Uncommon Traps, Triggers e Impacto em Produção

> **Pré-requisitos:** [Módulo 2.4.1 — PrintCompilation e PrintInlining], [Módulo 1.4.2 — Inlining e Escape Analysis]
> **Tempo estimado:** 5 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas.

## Objetivos de aprendizagem

Ao final deste módulo você deve ser capaz de:

- Explicar o que é um **uncommon trap** e por que ele é o mecanismo que permite ao C2 especular agressivamente sem nunca produzir um resultado incorreto.
- Ler um evento de deoptimização — via `-Xlog:deoptimization=debug` ou `jdk.Deoptimization` — e mapear `reason` e `action` para uma causa raiz concreta no código, sem depender de memória de nomes de campo.
- Distinguir as três ações de deoptimização (`reinterpret`, `make_not_entrant`, `make_not_compilable`) e a implicação operacional de cada uma.
- Diferenciar deoptimização **isolada** (normal, barata, uma vez por mudança real de sistema) de deoptimização **recorrente** (patológica, sintoma de perfil instável) — usando frequência e recorrência, não a mera presença do evento.
- Distinguir os dois mecanismos de invalidação que produzem deoptimização a partir de carregamento de classe: falha de guarda por invocação real vs. invalidação de dependência por análise de hierarquia (CHA), que dispara mesmo sem a nova classe jamais ser invocada.
- Instrumentar a leitura de `jdk.Deoptimization` via API de streaming/leitura de JFR usando os campos reais do evento — não campos inventados por analogia com outros eventos.
- Aplicar mitigações (tipos `final`, isolamento de feature flags, warmup representativo) e validar o efeito sem introduzir regressão em outro lugar do processo.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de processamento de pedidos tinha p99 estável em 45 ms havia semanas. Minutos depois de um deploy que só trocava a versão de uma biblioteca de terceiros — nenhuma mudança de código de negócio, nenhuma mudança de configuração —, o p99 saltou para 850 ms e a CPU subiu 30%. O sintoma durou poucos minutos e depois desapareceu sozinho, sem restart.

O diagnóstico com

```bash
java -Xlog:deoptimization=debug:file=deopt.log -jar app.jar
```

revelou, no arquivo `deopt.log`, dezenas de linhas como esta, espalhadas por métodos diferentes, todas concentradas nos primeiros segundos após o deploy:

```
[0.842s][debug][deoptimization] Uncommon trap: reason=class_check action=make_not_entrant
  method=com.myapp.OrderProcessor::processItem @ 12
[0.843s][debug][deoptimization] Uncommon trap: reason=class_check action=make_not_entrant
  method=com.myapp.PricingEngine::applyDiscount @ 8
[0.843s][debug][deoptimization] Uncommon trap: reason=class_check action=make_not_entrant
  method=com.myapp.FraudCheck::score @ 21
```

> **Armadilha:** o formato exato de cada linha (presença de timestamp, ordem dos campos, decorações) varia entre builds e entre o nível `debug` e `trace`. Trate o texto acima como ilustrativo da informação disponível — `reason`, `action`, `method`, ponto de bytecode — e confirme o formato real do seu ambiente antes de escrever qualquer parser contra ele. É o mesmo cuidado do item 27 da Lista de Caça ao Folclore, já visto no Módulo 2.4.1 para `PrintCompilation`: um padrão plausível que não casa com a saída real produz silêncio, não erro.

A nova versão da biblioteca introduzia uma nova subclasse de `PaymentGateway` — uma interface usada, direta ou indiretamente, por dezenas de métodos do domínio de pedidos. Antes do deploy, o C2 havia compilado esses métodos assumindo, via **análise de hierarquia de classes**, que `PaymentGateway` tinha um único implementador concreto — uma suposição forte o bastante para eliminar o dispatch virtual por completo em alguns pontos, sem sequer um guarda de tipo em tempo de execução. Essa suposição é registrada como uma **dependência** no nmethod (Seção 4). Quando o class loader do novo pod carregou a subclasse — no boot da aplicação, antes mesmo de qualquer pedido real ser processado —, a JVM invalidou de uma só vez **todo** nmethod que carregava aquela dependência.

O ponto central, que o resto do módulo desenvolve: essa invalidação **não dependeu de a nova classe ser efetivamente invocada**. Bastou ela existir no class loader para a suposição registrada deixar de valer. O resultado foi uma rajada concentrada de dezenas de métodos sendo desfeitos e recolocados na fila de compilação ao mesmo tempo — daí o pico simultâneo de CPU (threads de compilação trabalhando em paralelo) e de latência (chamadas temporariamente interpretadas até a recompilação terminar). Passados os primeiros minutos, a recompilação completou, os métodos estabilizaram em dispatch bimórfico, e o sistema voltou ao p99 de 45 ms sem qualquer intervenção — a assinatura que diferencia este caso do esgotamento de Code Cache do Módulo 1.4.1, que **não** se autorrecupera.

> **Fonte primária:** Aleksey Shipilëv — "JVM Anatomy Quark #29: Uncommon Traps" (shipilev.net/jvm/anatomy-quarks/29-uncommon-traps/).

### Por que isso importa

**Tabela 2.4.2-1 — O que degenera sem entender deoptimização**

| Situação | Consequência |
|---|---|
| Deploy que carrega uma nova implementação de uma interface amplamente especulada | Rajada de deoptimização simultânea em múltiplos métodos, confundida com "instabilidade aleatória" pós-deploy |
| Confundir deoptimização isolada com incidente | Alarme desnecessário para um evento normal e barato do ciclo de vida do JIT |
| Confundir deoptimização recorrente com ruído | O método nunca estabiliza em código otimizado; a degradação persiste indefinidamente, ao contrário do caso da Seção 1 |
| Ler o log de deoptimização sem confirmar a tag/nível corretos | Arquivo de log vazio interpretado como "nenhuma deoptimização ocorreu" |
| Instrumentar JFR com campos de evento inventados por analogia | Exceção em tempo de execução na primeira coleta, ou pior, silêncio se o campo por acaso existir com outro significado |

### Sintomas comuns

- Pico de CPU e latência concentrado nos primeiros segundos ou minutos após um deploy, que se resolve sozinho sem restart — diferente do padrão permanente de Code Cache esgotado (Módulo 1.4.1).
- `made not entrant` recorrente para o **mesmo** método, no mesmo ponto de bytecode, indefinidamente.
- Introdução de uma nova implementação de interface, biblioteca ou agente de instrumentação correlacionada temporalmente com degradação.
- Scripts de análise de log de deoptimização que retornam vazio — geralmente porque a tag ou o nível de log usados nunca existiram, ou porque o campo de evento JFR não existe com aquele nome.

---

## 2. Fundamentos Conceituais

### O que é um uncommon trap

O C2 faz otimizações **especulativas**: compila assumindo que uma condição observada durante o profiling vai continuar valendo (um tipo único num call site, um branch sempre tomado do mesmo lado, um valor nunca nulo), e embute no código compilado um ponto de checagem — o **uncommon trap** — que só é alcançado se a suposição se revelar falsa. Enquanto a suposição vale, o trap nunca dispara e não custa nada além de uma checagem barata (ou, em alguns casos de dependência de hierarquia de classes, nem isso). Quando a suposição deixa de valer, o trap dispara e a JVM precisa desfazer a otimização com segurança — esse desfazimento é a **deoptimização**.

É importante não confundir uncommon trap com exceção Java: uma exceção é um evento de fluxo de controle da linguagem, visível e tratável pelo programa; um uncommon trap é um mecanismo interno do compilador, invisível ao bytecode da aplicação, cujo único efeito observável é a transição do método para um estado de execução diferente (interpretado) e, possivelmente, uma recompilação subsequente.

### Deoptimização não é um bug — é o preço da especulação

A deoptimização é o mecanismo que torna a especulação **segura**: ela nunca produz um resultado semanticamente incorreto, porque a JVM reconstrói fielmente o estado do programa no ponto exato em que a suposição falhou, e a execução continua a partir dali no interpretador — como se o código nunca tivesse sido otimizado daquela forma. O custo não está em estar errado; está em pagar de novo o preço de reaprender o que já havia sido aprendido uma vez.

> **Checkpoint:** antes de seguir, você consegue explicar por que uma deoptimização isolada é diferente, em kind e não apenas em grau, de um bug de compilação? (Se a resposta não estiver clara: um bug de compilação produz um resultado errado sem avisar; uma deoptimização é o mecanismo que garante que isso **nunca** aconteça, ao custo de reverter para um caminho mais lento quando a aposta falha.)

### Duas fontes distintas de invalidação por carregamento de classe

Um erro comum é tratar "carregar uma nova classe causa deoptimização" como um único mecanismo. Na prática há dois, com assinaturas temporais diferentes:

**Tabela 2.4.2-2 — Duas rotas para o mesmo sintoma**

| Mecanismo | Quando dispara | Precisa que a nova classe seja invocada? | Assinatura observável |
|---|---|---|---|
| Falha de guarda por invocação real | Na próxima vez que o call site especulativo recebe efetivamente um objeto do tipo novo | Sim | Um `uncommon trap` por call site afetado, na primeira invocação com o tipo novo — pode se repetir se o tráfego alterna entre tipos e o dispatch ainda não estabilizou |
| Invalidação de dependência (análise de hierarquia de classes, CHA) | No momento em que o class loader torna a nova classe visível | **Não** | Rajada simultânea, em todos os nmethods que registraram aquela dependência, no instante do carregamento — mesmo que a nova classe nunca seja instanciada |

O caso da Seção 1 é do segundo tipo. A distinção importa porque a mitigação é diferente: para o primeiro tipo, a resposta é warmup representativo (exercitar os tipos reais antes do tráfego de produção, Seção 6); para o segundo, não há warmup que evite — a invalidação acontece no carregamento, independentemente de profiling. A única alavanca é reduzir o **raio de dependências** especulativas em call sites críticos (tipos `final`, hierarquias fechadas), o que a Seção 6 também trata.

---

## 3. Base Teórica

### 3.1 Reasons: por que o trap disparou

Os motivos de deoptimização são um detalhe de implementação do **HotSpot** — do enum interno `DeoptReason` —, não parte da especificação da JVM (JVMS): outra implementação (OpenJ9, GraalVM como runtime completo) não é obrigada a ter os mesmos motivos com os mesmos nomes. Os nomes abaixo são os que aparecem no campo `reason` do log unificado e do evento JFR no HotSpot; use-os como vocabulário de diagnóstico, não como parte formal da linguagem.

**Tabela 2.4.2-3 — Reasons mais frequentes em produção**

| Reason | Trigger | Assinatura temporal esperada |
|---|---|---|
| `class_check` | Tipo real do objeto difere do tipo especulado no call site | Rajada única (dependência) ou recorrente (guarda por invocação), conforme Tabela 2.4.2-2 |
| `null_check` | Valor nulo onde o profiling indicava "nunca nulo" | Tipicamente isolada — um evento upstream real introduzindo o null |
| `range_check` | Acesso fora dos limites de um array, com bounds check eliminado especulativamente | Rara em código com bounds já estáveis |
| `div0_check` | Divisão por zero onde o profiling indicava "nunca zero" | Muito rara |
| `unstable_if` | Um branch tomado de forma diferente do perfil que o C2 usou para eliminar o outro lado | Recorrente se a condição realmente oscila em produção — ver Seção 6.2 |
| `speculate_class_check` | Tipo inferido por profiling (não por CHA) se revela errado | Similar a `class_check`, mas partindo de uma suposição mais fraca |
| `intrinsic` | Um método intrínseco não pôde ser aplicado nas condições atuais | Rara, específica de bibliotecas com intrínsecos (`Arrays`, criptografia, `String`) |

> **Armadilha:** esta tabela não é exaustiva, e nomes de `reason` podem variar em detalhes entre atualizações do HotSpot. Antes de basear um alerta ou um script de triagem em um nome específico, confirme-o contra uma coleta real do seu runtime: `jfr print --events jdk.Deoptimization <arquivo> | grep reason` (Seção 5). É o mesmo princípio do item 19 da Lista de Caça ao Folclore aplicado a valores de campo, não apenas a nomes de evento.

### 3.2 Actions: o que a JVM faz depois

**Tabela 2.4.2-4 — As três ações**

| Action | O que acontece | Custo relativo |
|---|---|---|
| `reinterpret` | O frame é reconstruído no interpretador para a thread atual; o nmethod continua existindo e outras threads podem continuar usando-o | Mais barato — reversão pontual |
| `make_not_entrant` | Além de reconstruir o frame atual, o nmethod é marcado como não-aceitável para novas invocações; threads já em execução nele terminam normalmente, mas o método é imediatamente reagendado para recompilação | Custo do agendamento de recompilação, amortizado no próximo pico de tráfego para aquele método |
| `make_not_compilable` | O método é excluído permanentemente da compilação — toda execução futura é interpretada | Alto e **permanente** até restart; ver Seção 6.3 |

`make_not_compilable` só é atingido depois que um método acumula deoptimizações acima de um limiar interno (Seção 6.3) — é a JVM desistindo de encontrar uma versão compilada estável para aquele método, não uma primeira reação a uma única falha de suposição.

### 3.3 Isolada vs. recorrente: o critério é frequência, não presença

Uma deoptimização isolada é o custo normal e esperado de qualquer sistema que especula: a suposição valeu por um tempo, parou de valer uma vez, o sistema se ajusta e segue. O problema real aparece quando o **mesmo ponto** (mesmo método, mesmo bytecode index) deoptimiza repetidamente sem nunca estabilizar — sinal de que a condição observada continua mudando mais rápido do que o JIT consegue se adaptar a ela. Não há um limiar numérico universal e documentado que separe os dois casos; o diagnóstico correto é observar a **taxa** de deoptimização por método ao longo do tempo (Seção 6.1) e verificar se ela cai a zero após a recompilação ou se persiste.

**Figura 2.4.2-1 — O ciclo de vida de uma suposição especulativa**

```mermaid
flowchart TD
    A["C2 compila M com suposicao S<br/>guarda/uncommon trap embutido, ou<br/>dependencia registrada sem guarda"] --> B{Suposicao S continua valendo?}
    B -- sim --> A
    B -- nao: guarda falha OU classe nova carregada --> C[Uncommon trap dispara]
    C --> D["Reason registrado<br/>class_check, null_check, unstable_if..."]
    D --> E{Action}
    E -- reinterpret --> F["Frame reconstruido no interpretador<br/>nmethod continua existindo"]
    E -- make_not_entrant --> G["nmethod invalidado<br/>recompilacao agendada"]
    F --> H[Reperfilamento no interpretador]
    G --> H
    H --> I{Nova compilacao}
    I -- perfil estabilizou --> A
    I -- mesmo ponto deoptimiza de novo --> J{Cutoff de recompilacao atingido?}
    J -- nao --> A
    J -- sim --> K["make_not_compilable<br/>permanentemente interpretado"]
```

O diagrama carrega uma informação que a prosa sozinha esconde: existem **dois** caminhos de entrada no topo (guarda por invocação e dependência por carregamento de classe), e o ciclo só termina em `make_not_compilable` depois de repetidas voltas ao mesmo ponto — nunca na primeira passagem.

> **Checkpoint:** usando a Figura 2.4.2-1, explique por que uma dependência de CHA invalidada no boot (Seção 1) não tem risco de chegar a `make_not_compilable` sozinha, enquanto um `unstable_if` recorrente tem.

---

## 4. Funcionamento na JVM

### O processo de deoptimização passo a passo

```
1. Thread executa nmethod compilado de M, que contém um uncommon trap para a suposição S
   (ou M não tem guarda algum, apenas uma dependência registrada sobre S)
2. S deixa de valer: o trap é atingido, OU o class loader invalida a dependência
3. A JVM captura o estado da execução naquele ponto exato:
   a. Program counter dentro do código compilado
   b. Conteúdo de registradores relevante para reconstruir variáveis locais Java
   c. Estado de objetos que foram eliminados por scalar replacement (Módulo 1.4.2)
      e agora precisam ser "rematerializados" como objetos reais no heap
4. A JVM reconstrói o(s) frame(s) interpretado(s) equivalente(s) a partir desse estado
5. A execução da thread continua no interpretador a partir do ponto de deoptimização
6. O método é reperfilado; quando o novo perfil é suficiente, o C2 recompila
```

O código responsável por esse processo vive em `src/hotspot/share/runtime/deoptimization.cpp`, na árvore de código pós-unificação de módulos do JDK 9 em diante (a reorganização de `hotspot/src/share/vm/...` para `src/hotspot/share/...` é anterior ao baseline deste curso, mas material antigo ainda referencia o caminho pré-JDK9 — vale conferir qual caminho seu material de referência usa antes de procurar no repositório).

> **Insight:** o passo 3c conecta este módulo diretamente ao Módulo 1.4.2. Um método com muitos objetos eliminados por scalar replacement tem uma deoptimização **mais cara** que um método equivalente sem essa otimização, porque cada objeto scalar-replaced precisa ser recriado como objeto real de heap no momento da reconstrução — não é motivo para desligar `EliminateAllocations`, é motivo para não tratar deoptimização recorrente como um problema apenas de CPU de recompilação: ela também paga o custo de materializar objetos que, no caminho feliz, nunca existiriam.

### Class loading, dependências e o alcance da invalidação

Quando o C2 compila um call site assumindo que uma interface tem um único implementador concreto (ou que uma hierarquia de classes está "fechada" o bastante para eliminar dispatch virtual), ele registra uma **dependência** associada ao nmethod: "este código só é válido enquanto a hierarquia de `PaymentGateway` continuar tendo exatamente esta forma". O carregamento de qualquer classe que viole essa suposição — mesmo sem jamais ser instanciada ou invocada — faz a JVM varrer as dependências registradas e invalidar todo nmethod que dependia dela. É o mecanismo que produziu a rajada da Seção 1, e é categoricamente diferente de um uncommon trap disparado por uma invocação real: não há execução de bytecode de aplicação envolvida no gatilho, apenas o evento de linkage da nova classe.

### O que muda com HotSwap (redefinição de classe em runtime)

Um mecanismo relacionado, mas distinto, é a redefinição de classe via JVMTI (`RedefineClasses`, usada por HotSwap de debugger e por alguns agentes de instrumentação). Redefinir uma classe força a invalidação de **todo** nmethod que referencia aquela classe — incluindo qualquer método que a tenha inlineado — de uma vez, de forma ainda mais ampla que uma dependência de CHA isolada, porque não há uma suposição específica sendo violada: é a identidade da própria classe que muda. A Seção 8, Caso 1, trata desse cenário em detalhe.

---

## 5. Ferramentas e Instrumentação

### 5.1 Log unificado: `-Xlog:deoptimization`

```bash
java -Xlog:deoptimization=debug:file=deopt.log -jar app.jar
```

Diferente do log de compilação (`-XX:+PrintCompilation`, Módulo 2.4.1), que nunca foi migrado para o logging unificado, a deoptimização **tem** uma tag própria em `-Xlog`: `deoptimization`. O erro comum não é achar que ela não existe — é compô-la com uma tag `jit` que nunca existiu (`-Xlog:jit+deoptimization`), ou pedir o nível `info`, quando as mensagens relevantes de uncommon trap só são emitidas no nível `debug`.

> **Armadilha:** `-Xlog:jit+deoptimization=info` não produz saída alguma — não porque a JVM recusa subir (ela sobe normalmente, silenciando o que seria um erro de tag mal formada em alguns builds, ou simplesmente não casando nenhuma mensagem), mas porque a combinação de tag não corresponde a nenhuma categoria real de log e o nível `info` fica acima do que o subsistema de deoptimização de fato emite. O comando correto é `-Xlog:deoptimization=debug:file=deopt.log`. Confirme sempre com uma execução de teste que o arquivo produzido não está vazio antes de depender dele — item 27 da Lista de Caça ao Folclore.

Para adicionar decoradores de tempo (recomendado para correlacionar com outros logs, Seção 6.1):

```bash
java -Xlog:deoptimization=debug:file=deopt.log:time,uptime -jar app.jar
```

### 5.2 JFR: `jdk.Deoptimization`

```bash
jcmd <pid> JFR.start duration=60s filename=deopt.jfr settings=profile
```

O evento `jdk.Deoptimization` está disponível desde o **JDK 14** — presente, portanto, em todo o intervalo de baselines relevantes deste curso (17, 21 e 25). No JMC, aparece sob "JVM Internals" → "Compiler" → "Deoptimizations".

Para confirmar o nome e os campos exatos disponíveis no seu runtime antes de escrever qualquer script contra eles:

```bash
jfr print --events jdk.Deoptimization deopt.jfr | head -30
```

```java
// Análise de deoptimizações via API de leitura de JFR.
try (RecordingFile rf = new RecordingFile(Path.of("deopt.jfr"))) {
    Map<String, Map<String, Long>> deoptByMethodAndReason = new HashMap<>();

    rf.readAllEvents().stream()
        .filter(e -> e.getEventType().getName().equals("jdk.Deoptimization"))
        .forEach(e -> {
            String method = e.getString("method.type.name") + "::"
                          + e.getString("method.name");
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

> **Armadilha:** o evento `jdk.Deoptimization` **não** tem um campo aninhado `topFrame` — essa estrutura não existe neste evento. O campo do método é direto: `method`, do tipo `jdk.types.Method`, acessado com a notação de ponto padrão da API (`method.type.name` para a classe, `method.name` para o método). Um `e.getString("topFrame.method.type.name")` não falha em silêncio: `RecordedObject.getString` com um caminho de campo que não existe lança `IllegalArgumentException` em tempo de execução — uma falha barulhenta, ao menos, diferente do padrão silencioso do item 27 da Lista de Caça ao Folclore. Mas ela só aparece na primeira execução real do script contra dados reais, o que reforça por que todo comando de coleta deve ser exercitado contra um `.jfr` de verdade antes de ser publicado.

### 5.3 `-XX:+PrintCompilation` como sinal indireto

```bash
java -XX:+PrintCompilation -jar app.jar 2>&1 | grep "made not entrant\|made zombie"
```

Como estabelecido no Módulo 2.4.1, `made not entrant` é a assinatura de uma deoptimização com ação `make_not_entrant` vista pela ótica do log de compilação. É um sinal indireto — não diz o `reason`, apenas confirma que uma invalidação ocorreu — mas é útil quando os dois logs são coletados na mesma sessão para correlação cruzada.

### 5.4 `-XX:+TraceDeoptimization` para debug pontual

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+TraceDeoptimization \
  -jar app.jar 2>&1 | grep -A 10 "Deoptimizing"
```

Flag de diagnóstico, muito mais verbosa que o log unificado — mostra o processo de reconstrução de frame em detalhe. Reservada para sessões pontuais de investigação profunda, nunca para produção contínua, pelo mesmo motivo que `-XX:+LogCompilation` é desaconselhado para uso permanente no Módulo 2.4.1: overhead de I/O proporcional ao volume, não ao que se quer efetivamente observar.

**Tabela 2.4.2-5 — Qual ferramenta usar**

| Necessidade | Ferramenta |
|---|---|
| Monitoramento contínuo em produção, baixo overhead | JFR (`jdk.Deoptimization`) |
| Sessão de investigação, correlacionar com `PrintCompilation` | `-Xlog:deoptimization=debug` |
| Entender o mecanismo de reconstrução de frame em detalhe | `-XX:+TraceDeoptimization` (sessão pontual apenas) |
| Confirmar se um `made not entrant` observado foi deoptimização | Cruzar com qualquer um dos dois logs acima |

---

## 6. Metodologia Prática

### 6.1 Correlacionando deoptimização com latência

O padrão de investigação é: extrair os timestamps de deoptimização do log, extrair os timestamps de spikes de latência dos logs de requisição, e verificar se há correlação temporal dentro de uma janela razoável.

```python
# Ilustrativo — adapte os padrões de regex ao formato real dos seus logs
# antes de usar. Não foi executado contra dados de produção; valide contra
# uma amostra real e confirme que as listas de timestamps não ficam vazias
# antes de confiar no resultado (item 27 da Lista de Caça ao Folclore).
import re

def parse_deopt_log(deopt_log_path, request_log_path, window_s=2.0, spike_threshold_ms=500):
    deopt_times = []
    with open(deopt_log_path) as f:
        for line in f:
            m = re.search(r'\[(\d+\.\d+)s\].*[Dd]eoptimization', line)
            if m:
                deopt_times.append(float(m.group(1)))

    high_latency_times = []
    with open(request_log_path) as f:
        for line in f:
            m = re.search(r'ts=(\d+\.\d+).*latency=(\d+)', line)
            if m:
                ts, lat = float(m.group(1)), int(m.group(2))
                if lat > spike_threshold_ms:
                    high_latency_times.append(ts)

    correlated = sum(
        1 for spike_ts in high_latency_times
        if any(abs(spike_ts - deopt_ts) < window_s for deopt_ts in deopt_times)
    )

    print(f"Spikes de latência: {len(high_latency_times)}")
    print(f"Deoptimizações: {len(deopt_times)}")
    if high_latency_times:
        print(f"Correlacionados (±{window_s}s): {correlated} "
              f"({correlated / len(high_latency_times) * 100:.1f}%)")
```

### 6.2 Prevenindo `class_check` recorrente

**Tabela 2.4.2-6 — Estratégias por causa raiz, em ordem de preferência**

| Estratégia | Efeito | Quando usar |
|---|---|---|
| Tipos `final` em call sites de caminho crítico | Remove a possibilidade de nova implementação surgir depois — a dependência de CHA nunca pode ser violada | Preferida quando o design permite |
| Warmup exercitando todos os tipos concretos esperados | Evita que o *primeiro* encontro com um tipo aconteça sob tráfego de produção | Quando os tipos são conhecidos de antemão (ex.: implementações registradas em Spring) |
| Aceitar a deoptimização única do deploy | Não requer mudança de código | Quando a nova classe é carregada apenas no boot, não durante o regime estacionário — como no caso da Seção 1 |
| Isolar o call site problemático em método próprio | Limita o raio de recompilação a um método menor | Quando o método afetado é grande e caro de recompilar |

### 6.3 `unstable_if`: quando a condição realmente oscila

```java
// O C2 observa, durante o warmup, que isFeatureEnabled() retorna sempre false
// e elimina o branch "if (isFeatureEnabled())" do caminho compilado.
// Se o valor mudar em runtime de forma instável, cada mudança de lado
// dispara reason=unstable_if.

if (featureEnabled) {
    processWithFeature(data);   // método próprio — compilado separadamente
} else {
    processDefault(data);       // método próprio — compilado separadamente
}
```

Separar o branch em métodos distintos, despachados a partir de uma checagem no nível acima, limita o dano: cada método é compilado e reperfilado de forma independente, em vez de o C2 tentar (e falhar repetidamente) manter um único método estável com um branch que realmente varia.

### 6.4 Limiares de recompilação

```bash
java -XX:+PrintFlagsFinal -version | grep -E "RecompilationCutoff"
```

`[verificar: os valores numéricos de PerMethodRecompilationCutoff e PerBytecodeRecompilationCutoff mudam entre releases — confirme sempre com o comando acima antes de raciocinar sobre "quantas deoptimizações até make_not_compilable" em um ambiente específico.]`

Esses limiares existem para impedir que um método fundamentalmente instável consuma recursos de compilação indefinidamente. Aumentá-los sem investigar a causa raiz da instabilidade apenas adia `make_not_compilable` — o método continua sem estabilizar, só demora mais para a JVM desistir dele. É a mesma categoria do item 25 da Lista de Caça ao Folclore: a flag é aceita, não resolve o problema real, e dá a falsa sensação de progresso.

### 6.5 Identificando estável vs. instável

O critério prático não é um limiar de porcentagem — não existe um valor documentado que separe "normal" de "patológico" de forma universal. É a **tendência ao longo do tempo**: agrupe eventos de `jdk.Deoptimization` por método e por janela de tempo (com o código da Seção 5.2) e observe se a contagem cai a zero após a primeira rajada de recompilação, ou se persiste indefinidamente. O primeiro padrão é o ciclo normal da Figura 2.4.2-1 convergindo; o segundo é o mesmo ciclo nunca saindo do laço central.

---

## 7. Hands-on / Laboratório

### Objetivo

Provocar deliberadamente uma deoptimização por `class_check`, observar `reason`/`action` corretamente, e confirmar a recompilação e estabilização subsequentes — sem repetir o bug de redirecionamento que motivou parte desta reescrita.

### Ambiente

```
JDK:    OpenJDK 25 (Temurin 25 ou equivalente)
Build:  javac direto (sem dependências externas)
CPU:    mínimo 2 núcleos
RAM:    mínimo 1 GB disponível
Tempo:  ~15 min de execução + 30 min de análise
```

### Código para provocar deoptimização

**Listing 2.4.2-1 — `DeoptLab.java`**

```java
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

    static double totalArea(Shape[] shapes) {
        double total = 0;
        for (Shape s : shapes) {
            total += s.area();   // call site especulado monomórfico, depois bimórfico
        }
        return total;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());

        Shape[] circles = new Shape[1000];
        for (int i = 0; i < circles.length; i++) {
            circles[i] = new Circle(i + 1.0);
        }

        System.out.println("Warmup monomorphic...");
        for (int i = 0; i < 20_000; i++) {
            totalArea(circles);
        }
        System.out.println("Warmup concluído — call site especulado para Circle.area().");
        Thread.sleep(2000);

        System.out.println("Introduzindo Square — espere deoptimização...");
        Shape[] mixed = new Shape[1000];
        for (int i = 0; i < mixed.length; i++) {
            mixed[i] = (i % 2 == 0) ? new Circle(i + 1.0) : new Square(i + 1.0);
        }

        for (int i = 0; i < 100; i++) {
            totalArea(mixed);
            Thread.sleep(10);
        }

        System.out.println("Sistema deve ter estabilizado — dispatch bimórfico.");
        Thread.sleep(5000);
    }
}
```

### Procedimento de observação

```bash
javac DeoptLab.java

# -XX:+PrintCompilation escreve em STDOUT, não em STDERR — o redirecionamento
# tem que capturar o descritor certo. Usar "2>" aqui deixaria compile.log
# permanentemente vazio, o mesmo padrão do item 27 da Lista de Caça ao Folclore.
java -Xlog:deoptimization=debug:file=deopt.log \
     -XX:+PrintCompilation \
  DeoptLab 1> compile.log &

PID=$!

tail -f deopt.log &
tail -f compile.log | grep "DeoptLab\|not entrant"

wait $PID
```

> **Armadilha (a que este passo corrige):** um script anterior deste laboratório redirecionava com `2> compile.log`, capturando apenas stderr. Como `-XX:+PrintCompilation` escreve em stdout, `compile.log` ficava vazio mesmo com a JVM compilando normalmente — o comando não falha, apenas produz um arquivo vazio que é fácil de interpretar como "nenhuma compilação ocorreu". O fluxo correto é `1> compile.log` (ou `> compile.log`, equivalente). Sempre confira, com um `wc -l compile.log` depois da execução, que o arquivo não está vazio antes de seguir para a análise.

### Critérios de sucesso

1. Nenhuma linha em `deopt.log` durante a fase de warmup monomórfico.
2. Linhas com `reason=class_check` aparecendo em `deopt.log` logo após a introdução de `Square`.
3. `made not entrant` aparecendo em `compile.log` para a versão monomórfica de `totalArea` — confirme que o arquivo não está vazio antes de concluir qualquer coisa a partir da ausência de linhas.
4. Nova entrada de compilação para `totalArea` após as deoptimizações, em nível igual ou superior ao anterior.
5. Ausência de novas linhas em `deopt.log` nas últimas iterações do laço — confirma estabilização em dispatch bimórfico, fechando o ciclo da Figura 2.4.2-1 no ramo "perfil estabilizou".

### Extensão opcional — quantificando com JMH

Medir "quanto custou" a deoptimização em milissegundos de parede não é reprodutível de forma confiável (depende de agendamento de threads de compilação, carga da máquina). O que **é** mensurável de forma reprodutível é o custo em regime estacionário, antes e depois da introdução do segundo tipo — ou seja, o custo do dispatch bimórfico estabilizado comparado ao monomórfico original, não o custo da transição em si. Isso é exatamente o experimento de call site polimórfico do Módulo 1.4.2 (Seção 7, exercício de megamorfismo); não repita esse laboratório aqui — ele já responde essa pergunta com JMH corretamente configurado.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### Caso 1 — O hotfix que invalidou meio serviço

Um time aplicou, via HotSwap (redefinição de classe por JVMTI, tipicamente através de um debugger anexado ou de uma ferramenta de "live reload"), a correção de um bug em `OrderProcessor.calculateDiscount()`. Minutos depois: latência de 30 ms para 300 ms, CPU +40%, sem mudança de lógica de negócio significativa o bastante para explicar a magnitude.

Como visto na Seção 4, `RedefineClasses` invalida **todo** nmethod que referencia a classe redefinida — incluindo qualquer método que a tenha inlineado, mesmo que só chame um método diferente da mesma classe. Com dezenas de métodos recompilando ao mesmo tempo, o serviço operou degradado por dois a três minutos, até a fila de compilação esvaziar.

**Correção:** restringir hotfixes via HotSwap a janelas de baixo tráfego, ou preferir rolling deploy — que paga o mesmo custo de reaquecimento, mas distribuído entre instâncias em vez de concentrado em uma única.

**Lição metodológica:** a invalidação de HotSwap não é um uncommon trap comum — é mais próxima, em alcance, da invalidação de dependência de CHA da Seção 1 do que de uma falha de guarda pontual. Subestimar esse alcance ("é só um método pequeno") é o erro central deste caso.

### Caso 2 — O `null` defensivo que virou incidente

```java
public Result process(Data data) {
    if (data == null) return Result.EMPTY;   // "não deveria acontecer"
    return doProcess(data);
}
```

Durante meses, `data` nunca era nulo — o C2 especulou (reason `null_check`) que o branch de null nunca é tomado e otimizou o caminho comum de acordo. Um bug em código upstream começou, um dia, a enviar `null`. A deoptimização de `process` — e de todo método que o havia inlineado, dado o volume de chamadas via inlining profundo — coincidiu com um pico de CPU de curta duração enquanto a recompilação absorvia o novo perfil.

**Lição metodológica:** checagem defensiva de null em caminho quente não é grátis do ponto de vista do JIT — se o branch nunca é exercitado, ele é tratado como código morto especulativamente, e a primeira vez que for exercitado paga o preço de uma deoptimização em cascata, proporcional a quantos métodos o inlinearam.

---

## 9. Anti-patterns

### Anti-pattern 1 — Tratar toda deoptimização como incidente

Uma deoptimização isolada, seguida de recompilação e estabilização, é o funcionamento correto e esperado do JIT especulativo (Figura 2.4.2-1, ramo "perfil estabilizou"). Alertar para toda ocorrência de `jdk.Deoptimization` sem considerar recorrência produz fadiga de alerta e obscurece os casos que de fato importam.

### Anti-pattern 2 — Feature flags mutáveis avaliadas dentro do hot path

```java
public boolean isEnabled(String featureName) {
    return featureStore.get(featureName);
}
```

Se o C2 especula sobre o resultado desta chamada (via inlining) e o valor muda em produção, o resultado é `unstable_if` recorrente se a mudança continuar acontecendo. Separar a leitura da flag do caminho quente — cache local com invalidação explícita, ou dispatch por implementação (Seção 6.3) — evita o padrão.

### Anti-pattern 3 — Instrumentação via reflection carregando tipos inesperados

Agentes de APM ou monitoramento que usam reflection para inspecionar objetos podem forçar o carregamento de tipos que o JIT não esperava, invalidando dependências de CHA em call sites não relacionados ao código que o agente pretendia observar. O efeito colateral aparece longe da causa, o que torna esse padrão particularmente difícil de diagnosticar sem olhar para `jdk.Deoptimization` explicitamente.

### Anti-pattern 4 — Aumentar `PerMethodRecompilationCutoff` sem investigar a causa raiz

Adiar `make_not_compilable` não resolve a instabilidade subjacente — apenas posterga o ponto em que a JVM desiste. O método continua sem convergir para código otimizado; investigar por que a suposição continua mudando (Seção 6) é a única correção real.

### Anti-pattern 5 — Confundir deoptimização com falha de compilação

Como estabelecido no Módulo 2.4.1, `jdk.CompilationFailure` (o compilador nunca conseguiu gerar código para o método) e `jdk.Deoptimization` (o compilador gerou código, e ele foi invalidado depois) são diagnósticos distintos, com causas e correções diferentes. Ver os dois eventos juntos para o mesmo método sugere um padrão mais sério — bytecode patologicamente complexo, possivelmente gerado dinamicamente — do que qualquer um dos dois isoladamente.

### Anti-pattern 6 — Compor tags de log unificado por analogia

`-Xlog:jit+deoptimization` (Seção 5.1) é o exemplo canônico: uma tag que soa razoável, não existe, e a JVM não necessariamente recusa a inicialização de forma óbvia. Toda tag de `-Xlog` usada em um script de diagnóstico permanente deve ser confirmada contra uma execução real antes de ser incorporada — item 27 da Lista de Caça ao Folclore.

---

## 10. Checklist Operacional

### Antes de investigar

- [ ] Confirmou se a hipótese é sobre um método específico ou sobre um padrão amplo pós-deploy
- [ ] Decidiu entre log unificado (sessão) e JFR (contínuo) antes de instrumentar
- [ ] Tem uma janela de tempo de referência (deploy, mudança de configuração, rollout de biblioteca) para correlacionar

### Durante a observação

- [ ] Confirmou a tag e o nível corretos: `-Xlog:deoptimization=debug`, não `jit+deoptimization=info`
- [ ] Para JFR: confirmou os nomes de campo reais com `jfr print --events jdk.Deoptimization | head` antes de escrever qualquer script
- [ ] Distinguiu, para cada evento `class_check`, se é rajada simultânea (dependência de CHA) ou recorrência no mesmo call site (guarda por invocação)

### Ao medir

- [ ] Agrupou eventos por método e por janela de tempo antes de classificar como estável ou instável
- [ ] Confirmou que a contagem de deoptimizações cai a zero após a recompilação, não apenas que uma recompilação ocorreu
- [ ] Correlacionou timestamps de deoptimização com spikes de latência usando uma janela explícita, não impressão visual do log

### Ao validar uma correção

- [ ] Confirmou, via `jdk.Deoptimization` ou `-Xlog:deoptimization`, que o método-alvo parou de deoptimizar — não apenas que a latência melhorou
- [ ] Se a correção envolveu tornar um tipo `final`, confirmou que nenhum outro ponto do código dependia de subclassificação
- [ ] Nenhuma flag de diagnóstico (`TraceDeoptimization`) ficou ativa fora da sessão de investigação

---

## 11. Deep Dive

### Rematerialização e o custo escondido em métodos com muito scalar replacement

A Seção 4 já apontou que objetos eliminados por scalar replacement (Módulo 1.4.2) precisam ser recriados como objetos reais de heap no momento de uma deoptimização. Isso significa que dois métodos com o mesmo "custo de reason" (por exemplo, ambos `class_check`) podem ter custos de deoptimização muito diferentes na prática: um método que não elimina alocação alguma paga apenas o custo de reconstrução de frame; um método que elimina agressivamente vários objetos paga isso mais a materialização de cada um deles. Não é motivo para desabilitar a otimização — é motivo para, ao investigar deoptimização recorrente em um método assim, considerar o custo de materialização como parte do problema, não só a recompilação.

### Por que uma dependência de CHA pode invalidar métodos que nunca chamaram o tipo novo

O ponto mais contraintuitivo do módulo, retomado aqui: a dependência registrada por CHA não é "este método chama exatamente este tipo" — é "esta hierarquia de classes tem esta forma". Um método que nunca menciona a nova subclasse no seu próprio bytecode ainda pode compartilhar uma dependência sobre a mesma interface, e portanto ainda é invalidado quando a hierarquia muda. É por isso que a rajada da Seção 1 atingiu dezenas de métodos, não apenas o único método que de fato viria a usar a nova implementação.

### GraalVM e Partial Escape Analysis

O Módulo 1.4.2 já mencionou que o compilador Graal implementa uma forma de escape analysis parcial, capaz de evitar alocação em caminhos onde o C2 desistiria. O mesmo princípio se aplica, com nuance diferente, à deoptimização: o mecanismo geral (uncommon trap, reconstrução de estado) é conceitualmente equivalente entre C2 e Graal, mas os detalhes de quando cada compilador decide especular — e portanto a frequência relativa de deoptimização para o mesmo código-fonte — podem diferir. Como o Módulo 1.4.1 já estabeleceu, usar Graal como JIT hoje exige a distribuição GraalVM (o plugin JVMCI saiu do JDK padrão no JEP 410, JDK 17); esse detalhe não muda o vocabulário deste módulo, mas vale not fazer suposições cruzadas de comportamento entre os dois compiladores sem medir.

### Por que este módulo não cobre assembly gerado

Ver exatamente o código nativo antes e depois de uma deoptimização — o guarda em si, em instruções de máquina — é o próximo nível de profundidade, tratado no Nível 3 do curso junto com `-XX:+PrintAssembly`/`hsdis`. Aqui, o objetivo é o vocabulário operacional (`reason`, `action`, as duas rotas de invalidação) suficiente para triagem de incidente sem precisar descer a esse nível.

---

## 12. Exercícios

### Básico

**B1 — Reason vs. Action**

Um evento de deoptimização mostra `reason=class_check action=make_not_entrant`. Explique, em uma frase cada, o que o `reason` diz sobre a causa e o que a `action` diz sobre a consequência — e por que as duas informações não são redundantes.

**B2 — Por quê**

Por que carregar uma nova subclasse de uma interface pode causar deoptimização em métodos que nunca usam essa subclasse? Descreva o mecanismo (Seção 2 e Seção 4).

**B3 — Duas rotas**

Cite as duas formas distintas pelas quais o carregamento de uma classe pode levar a `class_check`, e a diferença na assinatura temporal observável de cada uma (Tabela 2.4.2-2).

---

### Intermediário

**I1 — Diagnóstico**

O log de deoptimização mostra 10.000 eventos `unstable_if` por segundo no método `FeatureService::isEnabled`. Que padrão de código está causando isso? Descreva duas soluções.

**I2 — Reinterpret vs. make_not_entrant**

Qual é a diferença entre `action=reinterpret` e `action=make_not_entrant`? Em que situação a JVM tende a escolher cada uma?

**I3 — O que aconteceria se**

Um método é deoptimizado 401 vezes, acima de um `PerMethodRecompilationCutoff` hipotético de 400. O que acontece com o método a partir daí? Que impacto isso tem em produção, e por que reiniciar a JVM é a única forma de reverter?

---

### Avançado

**A1 — Refatoração sob megamorfismo**

Você mantém um serviço com uma interface `Parser` de três implementações (`JsonParser`, `XmlParser`, `CsvParser`), chamada 100.000 vezes/segundo via `parseData(String content, Parser parser)`. JFR mostra deoptimizações recorrentes por `class_check`. O tráfego é 85% `JsonParser`, 10% `XmlParser`, 5% `CsvParser`. Descreva uma refatoração que minimize as deoptimizações mantendo o design de três implementações.

**A2 — Rajada vs. recorrência**

Projete um experimento (pode ser conceitual, sem precisar rodar) que distinga, usando apenas os timestamps de eventos `jdk.Deoptimization`, se uma onda de deoptimizações observada após um deploy foi causada por invalidação de dependência de CHA ou por múltiplos call sites individualmente encontrando um tipo novo ao longo do tempo. Que padrão temporal você esperaria em cada caso?

---

<details>
<summary>Gabarito comentado</summary>

**B1:** O `reason` identifica **qual suposição específica falhou** (o tipo do objeto era diferente do especulado) — é a informação de causa raiz, útil para decidir a mitigação (Seção 6). A `action` identifica **o que a JVM decidiu fazer com o nmethod** como consequência — reverter só a execução atual, ou invalidar o nmethod inteiro para novas invocações. Duas suposições com o mesmo `reason` podem ter `action` diferente dependendo de quantas vezes aquele ponto já falhou antes; não são redundantes porque uma descreve a causa e a outra descreve a resposta do runtime a essa causa.

**B2:** O C2, ao compilar um call site que assume um único implementador concreto de uma interface (via análise de hierarquia de classes), registra essa suposição como uma **dependência** do nmethod — não como uma checagem de tipo em tempo de execução, em muitos casos, mas como uma condição sobre a forma da hierarquia de classes inteira. Quando uma nova subclasse é carregada, a JVM verifica todas as dependências registradas contra a nova hierarquia e invalida todo nmethod cuja suposição foi violada — mesmo que a nova classe nunca seja instanciada ou passada para aquele método. O gatilho é o evento de linkage da classe, não uma execução de bytecode que a use.

**B3:** (1) Falha de guarda por invocação real: um call site com um guarda de tipo explícito recebe, em algum momento, um objeto do tipo novo — dispara na primeira invocação real com aquele tipo, e só nos call sites que efetivamente processam o tipo novo. (2) Invalidação de dependência por CHA: o carregamento da nova classe, por si só, invalida todos os nmethods com uma dependência sobre aquela hierarquia — dispara no instante do carregamento, simultaneamente em todos os métodos afetados, independentemente de qualquer invocação. A primeira produz eventos espalhados no tempo, correlacionados com o tráfego real; a segunda produz uma rajada concentrada no momento do deploy/class loading.

**I1:** O padrão: `isEnabled` é consultada no caminho quente, e o C2 especulou (durante o warmup) que o resultado era estável — sempre `false` ou sempre `true`. Em produção, o valor real oscila, e cada mudança de lado do branch dispara `unstable_if`. 10.000/s indica oscilação contínua, não uma mudança pontual de configuração. Solução 1: cache local (variável observável, atualizada por uma thread de background com TTL) para que o C2 volte a ver um valor estável do ponto de vista do call site. Solução 2: separar as duas implementações em métodos distintos, despachados por uma checagem no nível acima (Seção 6.3) — cada método compila de forma independente, sem depender de um branch instável dentro do mesmo corpo.

**I2:** `reinterpret` reconstrói o frame apenas para a thread atual e deixa o nmethod intacto para as demais — usado quando a suposição falhou de um jeito que ainda pode não invalidar o código para chamadas futuras (ex.: um caso raro dentro de um perfil que ainda é majoritariamente válido). `make_not_entrant` invalida o nmethod inteiro para novas invocações e agenda recompilação imediata — usado quando a suposição falhou de um jeito que compromete a validade do código compilado para qualquer chamada futura semelhante, não apenas para a execução atual.

**I3:** O método passa para `make_not_compilable` — excluído permanentemente da fila de compilação. Toda execução futura roda no interpretador, ordens de grandeza mais lenta que qualquer nível compilado. Em produção, isso é uma degradação permanente e localizada a esse método específico, que só é revertida reiniciando a JVM (o estado de compilação vive no processo, não é persistido). A causa real — por que o método deoptimizou tantas vezes — precisa ser investigada e corrigida antes do restart, ou o padrão se repete.

**A1:** Com três implementações, o call site é megamórfico e o C2 não consegue especular tipo algum ali — todo o tráfego paga dispatch por tabela, sem chance de inlining nem de deoptimização adicional (megamórfico já não tenta mais especular). A refatoração: extrair um caminho `parseJson` chamado diretamente para o caso majoritário (85%), com o caller decidindo via `if (parser instanceof JsonParser jp) { return parseJson(content, jp); } else { return parseOther(content, parser); }`. O caminho `parseJson` volta a ser monomórfico e elegível a inlining completo; `parseOther` fica bimórfico entre `XmlParser` e `CsvParser` — dispatch mais barato que o megamórfico original, e ainda elegível a otimização especulativa em separado.

**A2:** Um experimento conceitual: agrupar os timestamps de `jdk.Deoptimization` por segundo e observar a forma da distribuição. Invalidação por dependência de CHA produziria uma **rajada estreita**, concentrada em uma janela muito curta (idealmente o instante do carregamento da classe, correlacionável com o log de class loading), envolvendo **múltiplos métodos diferentes** ao mesmo tempo. Falha de guarda por invocação real produziria uma distribuição **espalhada** ao longo do tempo, cada evento correlacionado com o momento em que aquele call site específico recebeu o tipo novo pela primeira vez — tipicamente um único método (ou poucos) por evento, não uma rajada multi-método simultânea.

</details>

---

## 13. Resumo Executivo

- **Um uncommon trap é o mecanismo que torna a especulação do JIT segura**: o C2 aposta em uma suposição observada por profiling, embute um ponto de checagem, e desfaz a otimização (deoptimização) sem nunca produzir resultado incorreto quando a aposta falha.
- **Existem duas rotas distintas para deoptimização por carregamento de classe**: falha de guarda por invocação real (por método, espalhada no tempo, precisa que o tipo novo seja efetivamente usado) e invalidação de dependência por CHA (simultânea em múltiplos métodos, dispara no carregamento, independe de uso real). Confundir as duas leva a diagnósticos e mitigações erradas.
- **`reason` e `action` respondem perguntas diferentes**: `reason` é a causa (`class_check`, `null_check`, `unstable_if`...); `action` (`reinterpret`, `make_not_entrant`, `make_not_compilable`) é a resposta do runtime, de custo crescente.
- **`make_not_compilable` é permanente até restart** — atingido só depois de repetidas deoptimizações no mesmo ponto, nunca na primeira falha de suposição.
- **O critério para "problema" é recorrência, não presença**: uma deoptimização isolada é o funcionamento correto do JIT; a mesma ocorrendo indefinidamente no mesmo ponto é sintoma de perfil instável.
- **O comando de log correto é `-Xlog:deoptimization=debug:file=deopt.log`** — a tag `jit+deoptimization` não existe, e o nível `info` não emite as mensagens relevantes.
- **O evento JFR é `jdk.Deoptimization` (desde o JDK 14)**, com o método acessível via `method.type.name`/`method.name` — não há campo `topFrame` neste evento.
- **Deoptimização de métodos com scalar replacement agressivo é mais cara**: objetos eliminados precisam ser rematerializados no heap durante a reconstrução do frame — conexão direta com o Módulo 1.4.2.
- **Mitigações eficazes (tipos `final`, warmup representativo, isolamento de flags mutáveis) atacam a causa raiz**; aumentar limiares de recompilação apenas adia o sintoma.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.4.3

Este módulo tratou do que acontece quando uma suposição especulativa falha e o código compilado precisa ser desfeito. O **Módulo 2.4.3 — Code Cache: Segmentos, Fragmentação e CodeHeap Tuning** trata de onde esse código compilado vive fisicamente, o que acontece quando o espaço se esgota, e como o ciclo `made not entrant → made zombie` (mencionado no Módulo 2.4.1 e retomado aqui) termina: a varredura do Code Cache.

### O que você aprenderá

- Os três segmentos do Code Cache (non-method, profiled, non-profiled) e por que a separação existe.
- Como um nmethod `made not entrant` — produzido por deoptimização, como visto aqui — se torna `made zombie` e é elegível a flushing.
- Por que rajadas de recompilação como a da Seção 1 podem, em volume suficiente, pressionar a ocupação do Code Cache além do esperado.
- Como diagnosticar esgotamento de Code Cache antes que ele silencie o compilador por completo — o modo de falha permanente que este módulo distinguiu do padrão autorrecuperável da deoptimização.

### Evolução de conhecimento

**Tabela 2.4.2-7 — De invalidação a onde o código vive**

| Conceito em 2.4.2 | Como evolui em 2.4.3 |
|---|---|
| `make_not_entrant` como ação de deoptimização | O destino físico do nmethod invalidado: fica ocupando espaço até virar zombie e ser varrido |
| Rajada de recompilação simultânea | Pressão momentânea sobre a ocupação dos segmentos de Code Cache |
| Deoptimização como evento autorrecuperável | Esgotamento de Code Cache como o contraponto **não** autorrecuperável |
| `jdk.Deoptimization` | `jdk.CodeCacheFull`, `Compiler.codecache` |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| Aleksey Shipilëv — "JVM Anatomy Quark #29: Uncommon Traps" (shipilev.net) | Blog | Fonte primária deste módulo — mecanismo de uncommon trap com exemplos reproduzíveis e leitura de log. |
| OpenJDK source — `src/hotspot/share/runtime/deoptimization.cpp` | Código | A implementação real do processo descrito na Seção 4: reconstrução de frame, rematerialização de objetos scalar-replaced. |
| Módulo 1.4.2 — Inlining e Escape Analysis, Seção 8 | Interno | O caso "A fronteira que não foi atravessada" e a mecânica de scalar replacement retomada na Seção 4/11 deste módulo. |
| Módulo 2.4.1 — PrintCompilation e PrintInlining | Interno | `made not entrant`/`made zombie` como observados pelo log de compilação; a distinção entre falha de compilação e deoptimização. |
| JFR Event Collection do OpenJDK / `jfr print --events help` | Referência | Forma correta de confirmar nomes e campos de evento antes de citá-los em qualquer script — disciplina usada em toda a Seção 5 deste módulo. |

---

## Changelog da Reescrita

Reescrita completa (`MODO = Reescrever`) motivada pelo relatório de auditoria em `reviews/2.4.2.md`, veredito **PRECISA REESCRITA**. Mudanças aplicadas, com a severidade original entre parênteses quando aplicável:

- **Comando de logging corrigido (🔴):** `-Xlog:jit+deoptimization=info` (tag inexistente, sem saída) substituído por `-Xlog:deoptimization=debug:file=deopt.log` em toda a Seção 1, 5.1 e 7, com Armadilha explícita sobre a combinação de tag inválida e o nível insuficiente.
- **Código JFR corrigido (🔴):** o campo inexistente `topFrame.method.type.name`/`topFrame.method.name` substituído por `method.type.name`/`method.name` (o evento `jdk.Deoptimization` não tem estrutura `topFrame`) na Seção 5.2, com nota de que o acesso incorreto lança `IllegalArgumentException` em tempo de execução — falha barulhenta, mas só detectável na primeira execução real.
- **Bug de redirecionamento corrigido no lab (🔴):** `DeoptLab 2> compile.log` (captura só stderr; `-XX:+PrintCompilation` escreve em stdout, arquivo ficava vazio) corrigido para `DeoptLab 1> compile.log` na Seção 7, com Armadilha explícita conectando ao item 27 da Lista de Caça ao Folclore.
- **Citação de Shipilëv corrigida nas duas ocorrências (🔴):** "JVM Anatomy Quark #15: Just-In-Time Deoptimization" (Quark #15 é sobre Just-In-Time Constants, assunto diferente) substituída por "JVM Anatomy Quark #29: Uncommon Traps" na Seção 1 (Fonte primária) e na Seção 14 (Leitura adicional canônica).
- **Caminho de source corrigido (🟡):** `hotspot/src/share/vm/runtime/deoptimization.cpp` (pré-JDK9) substituído por `src/hotspot/share/runtime/deoptimization.cpp` na Seção 4 e na Seção 14, com nota explícita sobre a reorganização de árvore de módulos anterior ao baseline.
- **JEP 315 removida (🟡):** referência a "JEP 315 — Improve Aarch64 Intrinsics (JDK 10)" eliminada da leitura adicional — irrelevante ao tópico do módulo, e a atribuição de versão também estava incorreta (o JEP foi entregue no JDK 11, não no JDK 10).
- **Data do evento JFR corrigida (🔴):** `jdk.Deoptimization` descrito como "JDK 17+" corrigido para "disponível desde o JDK 14" na Seção 5.2 e no Resumo Executivo.
- **Baseline rebaselinado para OpenJDK 25 LTS (🔴):** cabeçalho, ambiente de laboratório e toda referência de versão; nota explícita de que o mecanismo central não muda entre 17/21/25 — apenas a disponibilidade do evento JFR (14+) é relevante para o intervalo coberto.
- **Casos sem citação rotulados (🟡):** o caso motivador da Seção 1, e os dois casos da Seção 8 ("O hotfix que invalidou meio serviço", "O `null` defensivo que virou incidente"), agora explicitamente marcados como "caso composto para fins didáticos, baseado em padrões recorrentes".
- **Template expandido de 11 para 14 seções (🟡):** adicionadas Objetivos de aprendizagem, checkpoints intermediários, Checklist Operacional, Deep Dive, Resumo Executivo e Próximo Módulo completo com tabela de evolução e leitura adicional separada.
- **Callouts sem emoji (🟢):** removidos os prefixos `📚` e `⚠️`; todos os callouts seguem o padrão textual da Camada 9.
- **Inconsistência mecânica do caso motivador corrigida (🟡, não listada no relatório original, mesma classe de erro):** a narrativa original descrevia a mesma subclasse como "nunca usada em runtime" e, ao mesmo tempo, causando deoptimização "milhares de vezes por segundo" indefinidamente — as duas afirmações são mecanicamente incompatíveis (invalidação por dependência de CHA, consistente com "nunca usada", é um evento único no carregamento, não uma recorrência por invocação). Reescrita como uma rajada concentrada e autorrecuperável no boot, com a distinção formal entre as duas rotas de invalidação promovida a conceito central do módulo (Tabela 2.4.2-2), o que também corrigiu a alegação implícita de que o sistema não se recuperava sozinho.
- **Enquadramento de camada corrigido (🟡):** "o JVM Specification define vários motivos de deoptimização" corrigido para atribuir os `reason`s ao enum interno do HotSpot (`DeoptReason`), não à especificação da JVM — evita confundir uma decisão de implementação do HotSpot com um requisito formal da JVMS (Camada 10, anti-pattern de confusão de camadas).
- **Limiares numéricos sem fonte suavizados (🟡):** os percentuais fixos "< 1%" e "> 0.1%" de invocações para diferenciar uncommon trap normal de deoptimização contínua, apresentados sem fonte no original, foram substituídos por um critério qualitativo (tendência da taxa ao longo do tempo, Seção 6.5) — não existe limiar documentado universal, e apresentar números inventados como se fossem oficiais viola o Protocolo de Veracidade.
- **Anti-pattern vago removido (🟢):** a subseção original sobre `String.intern()` "podendo interagir com suposições do JIT" não apresentava mecanismo concreto nem era verificável; removida e substituída por dois anti-patterns mecanicamente específicos (aumentar `PerMethodRecompilationCutoff` sem investigar causa raiz; compor tags de `-Xlog` por analogia).
- **Citações não verificáveis removidas por precaução (🟡, padrão do item 24 da Lista de Caça ao Folclore):** "Charles Nutter — JVM Deoptimization (blog.headius.com)" e "Vladimir Kozlov — JIT Compilation and Optimization (JPoint 2015)" não puderam ser confirmadas (autor plausível, tema plausível, combinação fonte/evento não verificada) e foram removidas da leitura adicional em vez de mantidas sob suspeita — mesmo critério já aplicado na reescrita do Módulo 2.4.1.
- **Defaults numéricos marcados para verificação (🟢):** `PerMethodRecompilationCutoff`/`PerBytecodeRecompilationCutoff`, mantidos por não terem sido contestados pelo relatório original, agora acompanhados de `[verificar: ...]` e do comando `PrintFlagsFinal` correspondente, em vez de apresentados como valores fixos memorizados.
