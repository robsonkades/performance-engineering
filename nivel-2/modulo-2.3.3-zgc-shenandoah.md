# Módulo 2.3.3 — ZGC e Shenandoah: Coletores Concorrentes de Baixa Pausa no JDK 25

> **Pré-requisitos:** módulos 2.3.1 (G1GC Internals), 2.2.3 (Safepoints), 1.3.1 (GC Foundations)
> **Tempo estimado:** 6 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra JDK 21 LTS e 17 LTS são sinalizadas explicitamente ao longo do texto.

## Objetivos de aprendizagem

Ao final deste módulo você será capaz de:

1. Configurar ZGC e Shenandoah no JDK 25 sem flags obsoletas, e explicar por que `-XX:+ZGenerational` não tem mais efeito algum.
2. Afirmar corretamente que, desde o JDK 24, ZGC **é geracional por definição** — citando os JEPs 474 e 490 como as duas mudanças que produziram esse estado.
3. Diferenciar o Shenandoah **default** (single-generation) do Shenandoah **geracional** (product no JDK 25, mas opt-in) e escolher corretamente entre eles.
4. Interpretar `-Xlog:gc*` de ambos os coletores, incluindo os marcadores de geração (Young/Old) que o ZGC geracional expõe.
5. Medir overhead de barreiras — load barrier do ZGC, Load Reference Barrier (LRB) do Shenandoah — com async-profiler e JMH, em vez de citar números de memória.
6. Escolher entre G1, ZGC e Shenandoah dado um SLO de p99 e CPU disponível, validando a escolha com medição reproduzível, não com folclore de blog.

---

## 1. Contexto e Motivação

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** O cenário abaixo não descreve uma empresa específica; ele sintetiza um padrão observado repetidamente em relatos de engenharia de times de e-commerce e catálogo ao migrar de G1 para ZGC.

Um serviço de catálogo, rodando com G1 e heap de dezenas de gigabytes, tem p99 de latência de resposta na casa de uma a duas centenas de milissegundos, com picos claramente correlacionados a eventos de GC no log. O time troca `-XX:+UseG1GC` por `-XX:+UseZGC` — nenhuma outra mudança de configuração, nenhuma mudança de código — e o p99 cai para poucos milissegundos. Throughput permanece equivalente. Esse é o padrão que motiva o módulo, e também o motivo pelo qual ele é perigoso de generalizar sem entender o mecanismo: a troca funciona **porque** o perfil de alocação e o SLO do serviço favorecem um coletor concorrente de baixa pausa — não porque ZGC seja "melhor" no sentido absoluto.

Não é mágica. É um desenho deliberado: ZGC e Shenandoah partem de uma premissa diferente dos coletores tradicionais (Serial, Parallel, G1) — em vez de minimizar o trabalho total de GC, minimizam o **tempo em que a aplicação fica parada**, mesmo que isso custe mais CPU e mais memória.

| Dimensão | G1 (tradicional) | ZGC / Shenandoah (concorrentes) |
|---|---|---|
| Pausa STW dominante | Proporcional ao trabalho de evacuação (região) | Fixa, independente do heap (root scanning) |
| CPU em steady state | Baixo — GC roda majoritariamente durante a pausa | Mais alto — fases concorrentes competem com a aplicação |
| Footprint de memória | Baixo overhead por objeto | Overhead por ponteiro (ZGC) ou por objeto (Shenandoah) |
| Melhor para | Throughput, batch, SLOs de dezenas de ms | SLOs de poucos ms, p99.9 crítico |

**Sintomas comuns de quem escolhe o coletor sem entender o mecanismo:**

- Trocar para ZGC/Shenandoah em um pod de 1–2 CPUs e ver o throughput **piorar**, porque as fases concorrentes roubam CPU que a aplicação precisa (ver Seção 9).
- Reaplicar flags de tuning do G1 (`-XX:MaxGCPauseMillis`, `-XX:G1HeapRegionSize`) que os outros coletores ignoram silenciosamente.
- Prescrever `-XX:+ZGenerational` no JDK 25 achando que isso "ativa" um recurso — a flag é aceita, mas não faz nada, porque o modo geracional já é o único que existe (Seção 4.1).
- Assumir que Shenandoah no JDK 25 já é geracional por padrão, quando na verdade continua single-generation salvo configuração explícita (Seção 4.3).

Este módulo cobre os dois coletores no baseline do curso, JDK 25, onde as duas armadilhas acima são particularmente fáceis de cometer porque **as flags obsoletas ainda compilam e a JVM sobe normalmente** — o erro é silencioso.

---

## 2. Fundamentos Conceituais

### 2.1 O problema que os dois coletores resolvem

Um coletor de mark-compact ou copying tradicional move objetos vivos para compactar o heap. Se a aplicação continuar rodando enquanto o objeto está sendo movido, existe uma janela em que uma thread pode ler um ponteiro para o endereço **antigo** do objeto — e esse endereço pode já estar contendo outra coisa, ou nada. A solução clássica (G1, Parallel, Serial) é parar completamente a aplicação (stop-the-world) durante a movimentação, o que garante correção às custas de latência.

**Relocação concorrente** é a técnica de mover objetos **enquanto a aplicação continua executando**, resolvendo o problema de leitura de endereço obsoleto por outro meio que não "parar tudo". ZGC e Shenandoah implementam essa ideia com dois mecanismos distintos:

- **Colored pointers** (ZGC): metadados de estado ficam embutidos nos bits do próprio ponteiro. Uma leitura de referência passa por uma **load barrier** que verifica se a "cor" do ponteiro ainda é válida; se não for, resolve o endereço correto no slow path.
- **Brooks forwarding pointers** (Shenandoah): cada objeto carrega uma palavra extra apontando para sua localização atual (para si mesmo, se não foi movido). Todo acesso ao objeto passa pela **Load Reference Barrier (LRB)**, que dereferencia esse ponteiro antes de usar o valor.

> **Armadilha:** tratar "pausa sub-milissegundo" como sinônimo de "sem custo". Nenhum dos dois mecanismos é grátis — ambos trocam pausa por overhead contínuo de CPU (barreiras em todo acesso de referência) e/ou memória (palavra extra por objeto, ou bits reservados no ponteiro). O trade-off é real, não cosmético.

### 2.2 Analogia: bilhete colado vs. endereço que muda de cor

Um jeito preciso de fixar a diferença mecânica: imagine que um objeto se mudou de casa.

- **Brooks pointer (Shenandoah)** é como deixar um bilhete colado na porta da casa antiga dizendo "mudei-me para o endereço X". Todo visitante que chega à casa antiga lê o bilhete antes de entrar — é uma indireção extra, sempre presente, custando o espaço do bilhete (8 bytes por objeto) e o tempo de lê-lo em **toda** leitura e escrita de referência.
- **Colored pointer (ZGC)** é como pintar o próprio envelope do endereço com uma cor que expira. O carteiro já sabe, pela cor, se aquele endereço ainda é válido — sem precisar visitar a casa antiga. Não há indireção de memória extra no caminho comum, mas o esquema exige reservar bits do próprio ponteiro e recalibrar quais cores são "boas" a cada fase do ciclo de GC — e, desde que o coletor ganhou gerações, precisa também diferenciar a que geração cada ponteiro pertence (Seção 4.1).

Nenhuma das duas é "sem custo": o bilhete custa espaço e uma dereferência extra sempre; a cor custa bits de endereçamento e uma checagem inline a cada leitura.

### 2.3 Distinção importante: pausa vs. trabalho concorrente vs. custo por acesso

Três eixos que o texto vai manter separados o tempo todo, porque confundi-los é a fonte mais comum de conclusão errada sobre esses coletores:

1. **Pausa STW** — tempo em que **todas** as threads da aplicação estão paradas. É o número que aparece como "< 1 ms" em marketing de ZGC.
2. **Trabalho concorrente** — CPU consumida por threads de GC **enquanto a aplicação roda**. Não aparece como "pausa", mas compete por núcleos.
3. **Custo por acesso** — overhead da barreira (load barrier / LRB) embutido em **cada** leitura ou escrita de referência no código compilado, presente mesmo quando não há ciclo de GC em andamento.

> **Checkpoint 1:** Um serviço reporta "ZGC não tem pausas, então o GC não tem custo nesse sistema". Qual dos três eixos acima essa afirmação ignora, e por que isso é perigoso em um pod com poucas CPUs?
>
> <details><summary>Resposta</summary>
>
> Ignora os eixos 2 e 3. O trabalho concorrente (marcação, relocação) consome CPU real durante toda a fase concorrente — se a máquina tem poucos núcleos, esse consumo compete diretamente com as threads da aplicação e pode reduzir throughput, mesmo com pausas de sub-milissegundo. O custo por acesso (barreira) também está presente em every load de referência, gerando overhead de CPU constante que G1 simplesmente não tem. "Sem pausa" não é "sem custo" — é "custo redistribuído para fora da pausa".
> </details>

---

## 3. Base Teórica

### 3.1 Taxonomia dos três coletores no baseline

| Critério | G1 | ZGC | Shenandoah (default) |
|---|---|---|---|
| Pausa STW típica | Proporcional à região evacuada (ordem de dezenas de ms) | Fixa, independente do heap (ordem de sub-ms) — **ordem de grandeza esperada, meça no seu workload** | Fixa, independente do heap (ordem de poucos ms) — **ordem de grandeza esperada** |
| Mecanismo de relocação concorrente | Não tem — evacuação é STW | Colored pointers + load barrier | Brooks forwarding pointer + Load Reference Barrier (LRB) |
| Geracional por default no JDK 25 | Sim (desde sempre) | **Sim — único modo desde o JDK 24 (JEP 490)** | **Não** — geracional é opt-in (JEP 521, Seção 4.3) |
| Experimental → Product | Product desde origem; default do JVM desde o JDK 9 (JEP 248); suportado desde JDK 7u4 | Experimental no JDK 11 (JEP 333); product no JDK 15 (JEP 377) | Experimental no JDK 12 (JEP 189); product no JDK 15 (JEP 379) |
| Melhor perfil de uso | Throughput/mixed, SLO de dezenas de ms | SLO de poucos ms, heaps grandes | SLO de poucos ms, CPU mais restrita que ZGC exige |

> **Específico de versão:** a tabela acima descreve o **default** de cada coletor no JDK 25. "Geracional por default" não é a mesma pergunta que "geracional é possível" — Shenandoah suporta modo geracional desde o JDK 24 (experimental) e ele é *product* no JDK 25, mas isso não muda o valor default do coletor.

### 3.2 O esquema de colored pointers no ZGC geracional (baseline JDK 25)

A versão original do ZGC (JDK 11–20, não-geracional) reservava bits altos do ponteiro de 64 bits para metadados de cor e usava uma técnica de **multi-mapping**: a mesma página física de heap era mapeada em múltiplos endereços virtuais distintos — um por "vista" de cor (marked0, marked1, remapped). Essa arquitetura **foi removida** junto com o modo não-geracional (JEP 490, JDK 24). Ela aparece abaixo apenas como nota histórica, porque ainda é comum encontrá-la em material desatualizado:

```
[ARQUITETURA REMOVIDA NO JDK 24 — não representa o baseline]
Ponteiro de 64 bits, multi-mapping:
bit: 63 ... 46 45 44 43 42 ... 0
     ┌────────┬──┬──┬──┬──┬───────┐
     │ unused │Fi│Re│M1│M0│address│
     └────────┴──┴──┴──┴──┴───────┘
A mesma região física era mapeada 3-4 vezes (uma por bit de cor),
o que inflava o RSS reportado por `ps`/`top` em relação à memória
física de fato usada.
```

**O que existe de fato no baseline (ZGC geracional, único modo desde o JDK 24):** o esquema de colored pointers continua existindo — a marcação de estado do objeto (marcado no ciclo atual, marcado no ciclo anterior, remapeado) ainda vive nos bits do ponteiro, e a leitura de referência ainda passa por uma load barrier que testa esses bits. O que mudou estruturalmente:

- **O multi-mapping foi eliminado.** Não existe mais uma página física mapeada em múltiplos endereços virtuais por cor. Isso corrige o artefato de observabilidade em que `ps`/`top` reportavam RSS várias vezes maior que a memória física de fato residente — um sintoma que confundia times investigando footprint de ZGC em produção antes da mudança.
- **Os conjuntos de bits de metadado passam a ser tratados por geração.** Como agora existem duas gerações (young e old) com ciclos de coleta independentes, o coletor precisa saber a que geração cada referência pertence além do seu estado de marcação/remapeamento — informação de geração que **não** depende de reintroduzir multi-mapping.
- **Referências entre gerações (old → young) são rastreadas por store barriers, não por releitura de todo o heap.** Toda escrita de uma referência que aponta de um objeto old para um objeto young atualiza um **remembered set** por página, implementado com **double buffering** (um buffer para o conjunto sendo consumido pela marcação em andamento, outro para mutações concorrentes que chegam durante o ciclo) — o mesmo problema que G1 resolve com card tables, resolvido de forma compatível com concorrência total.

```
[BASELINE — ZGC geracional, JDK 25]
Ponteiro de 64 bits:
bit: 63 ...................... N N-1 ... 0
     ┌────────────────┬───────────┬────────┐
     │ metadados de    │  address  │        │
     │ estado (marcado,│           │        │
     │ remapeado)      │           │        │
     └────────────────┴───────────┴────────┘
- Sem multi-mapping: uma única página física, um único mapeamento.
- Geração (young/old) é propriedade da PÁGINA de memória, não de
  um bit extra reaproveitado do multi-mapping antigo.
- old → young: rastreado via remembered set por página, mantido
  por store barrier, com double buffering entre ciclos.

[verificar: layout exato de bits (largura de endereço suportada,
posição de cada bit de metadado) contra zAddress.hpp/zGlobals.hpp
da build específica do JDK 25 em uso — o layout evolui entre
releases e não deve ser citado de memória em material de produção]
```

> **Insight:** a remoção do multi-mapping não é só uma simplificação de código — ela elimina uma classe inteira de falso positivo em monitoramento de memória. Times que dimensionavam limites de container com base em RSS observado do ZGC pré-24 podiam estar reagindo a um artefato de mapeamento, não a uso real de memória física.

### 3.3 A dicotomia de solução, formalizada

Generalizando a Seção 2.1: qualquer coletor que relocaliza objetos concorrentemente precisa resolver o mesmo problema — "a thread da aplicação pode ler um endereço que o GC já invalidou" — por um de dois caminhos:

1. **Indireção sempre presente** (Brooks pointer / Shenandoah): custo fixo e uniforme em toda referência, independentemente de haver ciclo de GC ativo. Overhead previsível, mas nunca zero.
2. **Metadado codificado no próprio ponteiro** (colored pointer / ZGC): custo condicional — o caminho comum (`fast path`) é uma checagem inline (tipicamente um `AND` contra uma máscara de bits "boa" seguido de comparação) que quase sempre passa sem desvio; o `slow path` só executa quando a cor está desatualizada.

Isso explica por padrão observado (não medido neste módulo, ver Seção 7 para o lab que mede) por que benchmarks tendem a mostrar overhead de barreira mais baixo no ZGC que no Shenandoah em cargas com poucas relocações ativas: o fast path do ZGC é mais barato que a dereferência incondicional do Brooks pointer. A vantagem se reduz quando há relocação concorrente pesada, porque aí o slow path do ZGC entra em jogo com frequência.

> **Checkpoint 2:** Um material técnico compara "Shenandoah vs. ZGC" sem mencionar o modo geracional de nenhum dos dois. Que suposição implícita essa comparação está fazendo, e ela é válida no JDK 25?
>
> <details><summary>Resposta</summary>
>
> A comparação está, sem dizer, colocando o Shenandoah **default** (single-generation) contra o **único** modo do ZGC (geracional, desde o JEP 490). Isso é uma comparação desbalanceada que favorece artificialmente o ZGC em qualquer métrica sensível à hipótese geracional (throughput sob alta taxa de alocação de objetos jovens) — porque o Shenandoah, no default, ainda paga o custo de tratar todos os objetos com o mesmo algoritmo. A comparação só é justa se declarar explicitamente qual modo do Shenandoah está em jogo (Seção 4.3).
> </details>

---

## 4. Funcionamento na JVM

### 4.1 ZGC: por que "geracional" deixou de ser uma opção

O ZGC original (JDK 11–20) tratava todos os objetos da mesma forma — sem distinção entre jovens e velhos. Isso era simples, mas subótimo: gastava trabalho de marcação e relocação em objetos de vida curtíssima, que a hipótese geracional (Módulo 1.3.1) diz que deveriam morrer no primeiro ciclo sem custo de marcação.

A linha do tempo exata, que este módulo trata como fato central e não como detalhe de rodapé:

- **JEP 439 — Generational ZGC** (entregue no JDK 21): introduz o modo geracional como **opção**, atrás da flag `-XX:+ZGenerational`. Nesse momento, o default ainda era o modo não-geracional.
- **JEP 474 — ZGC: Generational Mode by Default** (targeted/entregue no JDK 23): inverte o default. `-XX:+UseZGC` sozinho passa a ativar o modo geracional; o modo não-geracional ainda existia, mas exigia `-XX:-ZGenerational` para ser selecionado.
- **JEP 490 — ZGC: Remove the Non-Generational Mode** (targeted/integrado no JDK 24): **remove o código do modo não-geracional inteiramente**. A partir daqui não existe mais "desligar" o modo geracional — é a única arquitetura de ZGC que existe na JVM.

No baseline deste curso (JDK 25), a consequência prática é direta:

```bash
# Ativa ZGC no JDK 25 — já geracional, não há outro modo:
java -XX:+UseZGC -jar app.jar

# NÃO FAÇA (flag obsoleta desde o JDK 24):
java -XX:+UseZGC -XX:+ZGenerational -jar app.jar
```

> **Armadilha (item 25 da Lista de Caça ao Folclore):** `-XX:+ZGenerational` não falha, não emite erro que impeça a JVM de subir — ela é uma flag **obsoleta**, aceita na linha de comando (possivelmente com aviso) e **sem efeito**, porque o único modo existente já é geracional. Prescrever essa flag como "forma de habilitar geracional" no JDK 25 dá a falsa impressão de ter configurado algo — quando na prática nada mudou, porque não havia nada para mudar.

**Benefício prático de ser geracional por definição:** objetos jovens (que morrem rápido) são coletados em ciclos de Young Generation, mais frequentes e mais baratos, sem competir por atenção com a marcação de objetos velhos de vida longa, que ficam para ciclos de Old Generation menos frequentes. Isso recupera eficiência de throughput em cargas de alta taxa de alocação — o cenário em que o ZGC não-geracional era estruturalmente pior que G1 (ver Q3 na Seção 12).

### 4.2 Shenandoah (default): Brooks Pointers e Load Reference Barrier

O Shenandoah, no seu modo **default** (single-generation) do JDK 25, resolve o mesmo problema de relocação concorrente com uma técnica diferente: cada objeto carrega uma palavra extra — o **forwarding pointer** (Brooks pointer) — que aponta para si mesmo quando o objeto não foi movido, ou para a nova localização quando foi.

```
Objeto na memória (Shenandoah):
┌──────────────┐
│ mark word    │  ← header normal
├──────────────┤
│ forwarding * │  ← extra: self-pointer normalmente,
│              │    aponta para nova localização após relocação
├──────────────┤
│ class pointer│
├──────────────┤
│ fields...    │
└──────────────┘
```

**Custo fixo:** 1 word extra por objeto — 8 bytes de overhead de memória por objeto em JVM de 64 bits, presente **sempre**, com ou sem GC ativo.

**A barreira correta se chama Load Reference Barrier (LRB)**, não "read barrier"/"write barrier" genéricos — esse é o nome canônico usado no próprio OpenJDK e nos JEPs 189/404/521. A LRB é o código, inserido pelo JIT em toda leitura de uma referência de objeto, que resolve o forwarding pointer antes de a aplicação usar o valor:

```c
// Pseudocódigo da Load Reference Barrier (LRB) do Shenandoah
Object* shenandoah_lrb(Object* obj) {
    return obj->forwarding_pointer;
    // Objeto não relocado: forwarding_pointer == obj (self-pointer)
    // Objeto relocado: forwarding_pointer aponta para a nova localização
}

// Escritas passam pela LRB antes de gravar, para nunca persistir
// um ponteiro para uma localização obsoleta:
void shenandoah_store(Object* obj, int offset, Object* value) {
    obj = shenandoah_lrb(obj);
    value = shenandoah_lrb(value);
    obj[offset] = value;
}
```

> **Insight:** ao contrário do fast path do ZGC (checagem condicional, quase sempre "barata"), a LRB do Shenandoah **sempre** dereferencia o forwarding pointer — não existe caminho em que a leitura "pula" a indireção. É por isso que o overhead de barreira do Shenandoah tende a ser mais sensível ao volume de leituras de referência do que o do ZGC, independentemente de haver relocação concorrente em andamento (ver Seção 7 para medir isso empiricamente, em vez de aceitar o número de memória).

> **Específico de versão:** o símbolo exato exposto em flame graphs de async-profiler para a LRB varia por release. Os métodos documentados no header `shenandoahBarrierSet.hpp` incluem `need_load_reference_barrier` e `use_native_load_reference_barrier`. `[verificar: símbolo exato do LRB emitido pelo profiler na build específica em uso]` antes de citar um nome de frame como se fosse estável entre versões.

### 4.3 Shenandoah geracional (JEP 404 / JEP 521) — product no JDK 25, mas não é o default

Esta é a lacuna mais importante que este módulo precisa fechar: **Shenandoah também ganhou um modo geracional**, seguindo uma trajetória de amadurecimento paralela (mas não idêntica em timing) à do ZGC.

| Marco | JEP | Status | JDK |
|---|---|---|---|
| Generational Shenandoah (Experimental) | JEP 404 | Experimental — exige `-XX:+UnlockExperimentalVMOptions` | 24 |
| Generational Shenandoah | JEP 521 | **Product** — não exige mais unlock de opção experimental | 25 |

A diferença crucial em relação ao ZGC: **o JEP 521 torna o modo geracional do Shenandoah um recurso *product* (suportado, sem flag de unlock), mas não muda o valor default do coletor.** Shenandoah, no JDK 25, continua rodando em modo single-generation a menos que o modo geracional seja pedido explicitamente:

```bash
# JDK 24 — modo geracional do Shenandoah, ainda experimental:
java -XX:+UseShenandoahGC \
     -XX:+UnlockExperimentalVMOptions \
     -XX:ShenandoahGCMode=generational \
     -jar app.jar

# JDK 25 (baseline) — modo geracional é product, não precisa mais de unlock:
java -XX:+UseShenandoahGC \
     -XX:ShenandoahGCMode=generational \
     -jar app.jar

# JDK 25 — SEM a flag acima, o Shenandoah roda em modo single-generation
# (o default), mesmo estando disponível o modo geracional no mesmo build:
java -XX:+UseShenandoahGC -jar app.jar
```

> **Armadilha:** assumir que, por o modo geracional ter virado *product* no JDK 25, ele também virou *default*. Não virou. "Product" descreve maturidade e suporte oficial (sem necessidade de `UnlockExperimentalVMOptions`); "default" descreve o que roda quando você não especifica nada. São eixos independentes — confirme o valor efetivo com `-XX:+PrintFlagsFinal` no seu build antes de assumir qual modo está ativo.

**Por que isso importa para comparações de coletores:** qualquer benchmark ou tabela que compare "Shenandoah vs. ZGC" no JDK 25 sem declarar o `ShenandoahGCMode` está, por omissão, comparando o Shenandoah em desvantagem estrutural (sem hipótese geracional) contra o único modo do ZGC (que já tem hipótese geracional embutida). Ver Checkpoint 2, Seção 3.3.

> **Checkpoint 3:** O Shenandoah do JDK 25 é geracional por padrão?
>
> <details><summary>Resposta</summary>
>
> Não. O JEP 521 tornou o modo geracional *product* no JDK 25 — dispensa `-XX:+UnlockExperimentalVMOptions` — mas o **default** do Shenandoah continua single-generation. O modo geracional é opt-in via `-XX:ShenandoahGCMode=generational`.
> </details>

### 4.4 Fases dos dois coletores

**Fases do ZGC geracional** (ciclos de young e old são independentes e podem intercalar):

```
1. Pause Mark Start (STW, ordem de sub-ms):
   Marca GC roots; configura a "boa cor" para o ciclo de marcação.
2. Concurrent Mark:
   Threads da aplicação e de GC marcam objetos concorrentemente;
   load barrier marca objetos ao acessá-los.
3. Pause Mark End (STW, ordem de sub-ms):
   Finaliza marcação; configura a "boa cor" para relocação.
4. Concurrent Prepare for Relocate:
   Seleciona páginas candidatas a relocação (mais lixo primeiro).
5. Pause Relocate Start (STW, ordem de sub-ms):
   Inicia relocação concorrente.
6. Concurrent Relocate:
   Threads de GC movem objetos das páginas selecionadas; load
   barrier redireciona acessos concorrentes via forwarding table.
7. Concurrent Remap:
   Atualiza ponteiros que ainda apontam para endereços antigos
   (pode ser adiado para o próximo ciclo de marcação).
```

Ciclos de **Young Generation** rodam com muito mais frequência que ciclos de **Old Generation**, e o rastreamento de referências old→young usa o remembered set descrito na Seção 3.2 — um ciclo de Young não precisa escanear todo o Old como raiz.

**Fases do Shenandoah** (idênticas em estrutura para o modo default e o geracional; a diferença geracional está em *quais* regiões cada ciclo considera, análoga à distinção Young/Old do ZGC):

```
1. Init Mark (STW, ordem de poucos ms):
   Scan de GC roots; estabelece snapshot inicial (SATB).
2. Concurrent Marking:
   Marca objetos vivos com SATB; a LRB garante marcação correta
   mesmo com mutações concorrentes.
3. Final Mark (STW, ordem de poucos ms):
   Finaliza marcação, processa buffers SATB restantes, decide
   quais regiões evacuar (collection set).
4. Concurrent Evacuation:
   Copia objetos das regiões do collection set; a LRB redireciona
   todo acesso concorrente via forwarding pointer.
5. Init Update References (STW, ordem de sub-ms):
   Handshake para iniciar a fase de atualização de referências.
6. Concurrent Update References:
   Atualiza todos os ponteiros para os novos endereços.
7. Final Update References (STW, ordem de poucos ms):
   Finaliza atualizações; libera as regiões evacuadas.
```

---

## 5. Ferramentas e Instrumentação

### 5.1 GC logs do ZGC geracional

```bash
java -XX:+UseZGC \
     -Xlog:gc*:file=zgc.log:time,uptime,level,tags \
     -jar app.jar
```

```
# Exemplo ILUSTRATIVO — ordem de grandeza esperada; capture o formato
# exato da sua build antes de publicar como referência definitiva.
# O log unificado do ZGC geracional distingue eventos por geração
# com os marcadores "Young Generation" / "Old Generation":
[gc,heap] GC(12) Young Generation: 512M(25%)->128M(6%)
[gc,heap] GC(12) Old Generation: 2048M(64%)->2048M(64%)
[gc,phases] GC(12) Pause Mark Start 0.234ms
[gc,phases] GC(12) Concurrent Mark 45.678ms
[gc,phases] GC(12) Pause Mark End 0.178ms
[gc,phases] GC(12) Concurrent Relocate 12.345ms
```

```python
# Análise de logs ZGC — extrai pausas STW e fases concorrentes
import re

def analyze_zgc_log(path):
    pauses, concurrent_times = [], {}
    pause_pattern = re.compile(r'Pause \w+ \w+\s+(\d+\.\d+)ms')
    concurrent_pattern = re.compile(r'Concurrent (\w+(?:\s+\w+)*)\s+(\d+\.\d+)ms')

    with open(path) as f:
        for line in f:
            m = pause_pattern.search(line)
            if m:
                pauses.append(float(m.group(1)))
            m = concurrent_pattern.search(line)
            if m:
                concurrent_times.setdefault(m.group(1), []).append(float(m.group(2)))

    pauses.sort()
    print(f"STW Pauses: p50={pauses[len(pauses)//2]:.3f}ms | "
          f"p99={pauses[int(len(pauses)*0.99)]:.3f}ms | max={max(pauses):.3f}ms")
    for phase, times in sorted(concurrent_times.items()):
        print(f"  {phase}: avg={sum(times)/len(times):.1f}ms")

# Assertividade mínima antes de confiar no output: garanta que len(pauses) > 0
# antes de indexar — um regex que não casa nada produz uma lista vazia,
# não um erro, e IndexError vira o único sinal de que algo está errado.
```

### 5.2 GC logs do Shenandoah (default e geracional)

```bash
java -XX:+UseShenandoahGC \
     -Xlog:gc*:file=shen.log:time,uptime,level,tags \
     -jar app.jar
```

```
# Exemplo ILUSTRATIVO — modo default (single-generation):
[gc] Trigger: Learning 1 of 5. Free (3068M) is below initial threshold (3277M)
[gc] GC(1) Concurrent reset 12.345ms
[gc] GC(1) Pause Init Mark (process weakrefs) 2.456ms
[gc] GC(1) Concurrent marking 234.567ms
[gc] GC(1) Pause Final Mark (process weakrefs) 3.789ms
[gc] GC(1) Concurrent evacuation 45.678ms
[gc] GC(1) Pause Init Update Refs 0.234ms
[gc] GC(1) Concurrent update references 89.012ms
[gc] GC(1) Pause Final Update Refs 1.234ms
```

Com `-XX:ShenandoahGCMode=generational`, o log passa a rotular os ciclos por geração de forma análoga ao ZGC — confirme o formato exato na sua build antes de escrever qualquer parser contra ele, pois o rótulo textual está sujeito a mudar entre releases.

### 5.3 Monitorando overhead de barreira com async-profiler

```bash
./profiler.sh -e cpu -d 30 -o flamegraph -f cpu.html <pid>

# Frames a buscar (async-profiler 3.x+, symbols podem variar por build):
# ZBarrierSetAssembler::load_barrier_on_oop_field_preloaded   (ZGC)
# ShenandoahBarrierSet::need_load_reference_barrier            (Shenandoah)
# [verificar: nome exato do símbolo LRB emitido pelo profiler na sua build —
#  não citar de memória em relatório de incidente]
```

### 5.4 jcmd para inspeção rápida

```bash
jcmd <pid> GC.heap_info
jcmd <pid> VM.flags -all | grep -i -E "zgc|shenandoah"
```

---

## 6. Metodologia Prática

### 6.1 Quando escolher cada coletor

| Critério | Escolha |
|---|---|
| SLO p99 ≤ 10 ms, CPU disponível confortável (8+ cores) | ZGC (geracional — único modo desde JDK 24) |
| SLO p99 ≤ 50 ms, throughput importa tanto quanto latência | Shenandoah (avaliar modo geracional se alta taxa de alocação jovem) |
| SLO p99 ≤ 200 ms, throughput máximo | G1 |
| Batch, latência não é critério | Parallel GC ou G1 com pausa alvo alta |
| CPU muito restrita (1–2 cores) | G1 — fases concorrentes de ZGC/Shenandoah competem diretamente com a aplicação (Seção 9.1) |
| Alta taxa de alocação de objetos jovens + Shenandoah | Considerar `-XX:ShenandoahGCMode=generational` (product no JDK 25) antes de descartar o coletor por throughput |

### 6.2 Tuning do ZGC

```bash
-XX:ConcGCThreads=N                # threads de GC concorrente (default: auto)
-XX:ZCollectionInterval=N          # intervalo mínimo entre ciclos, em segundos
                                    # (default 0 — confirme com -XX:+PrintFlagsFinal
                                    # na sua build; é um valor sensível a mudança
                                    # entre releases)
-XX:ZAllocationSpikeTolerance=N    # tolerância a picos de alocação (default 2.0)
-XX:ZFragmentationLimit=N          # % máximo de fragmentação antes de compactar
                                    # (relevante para heaps muito grandes)
-Xlog:gc*:file=zgc_detail.log
```

> **Insight:** o ZGC auto-calibra parâmetros internos com base na taxa de alocação observada. Na prática, raramente é necessário — ou recomendado — ajustar parâmetros do ZGC além do tamanho do heap e do número de threads de GC concorrente.

### 6.3 Tuning do Shenandoah

```bash
-XX:ShenandoahGCHeuristics=adaptive     # default: adapta com base na alocação
-XX:ShenandoahGCHeuristics=static       # threshold fixo
-XX:ShenandoahGCHeuristics=compact      # agressivo: mais GC, sacrifica throughput
-XX:ShenandoahGCHeuristics=aggressive   # concurrent GC quase contínuo

-XX:ShenandoahMinFreeThreshold=10       # % mínimo de espaço livre antes de GC
-XX:ShenandoahInitFreeThreshold=70      # % inicial de threshold
-XX:ShenandoahMaxSATBBufferSize=1024    # buffer SATB

# Modo geracional (product no JDK 25, JEP 521):
-XX:ShenandoahGCMode=generational
```

### 6.4 ZGC vs. Shenandoah: comparação com o modo geracional declarado

| Aspecto | ZGC (geracional — único modo) | Shenandoah (default, single-gen) | Shenandoah (geracional, opt-in) |
|---|---|---|---|
| Pausas STW | Ordem de sub-ms | Ordem de poucos ms | Ordem de poucos ms |
| Overhead de CPU | Moderado — **ordem de grandeza esperada, meça no seu workload** | Alto — barreira incondicional (LRB) em toda referência | Alto, mas throughput melhora em cargas de alta alocação jovem |
| Overhead de memória | Bits no ponteiro; sem word extra por objeto | +8 bytes/objeto (forwarding pointer) | +8 bytes/objeto, mesma estrutura |
| Sensível à hipótese geracional | Sim — desde JEP 439/474/490 | Não — trata todos os objetos igual | Sim — JEP 404/521 |
| Maturidade no JDK 25 | Production-ready (único modo) | Production-ready | Product desde JEP 521, mas menos battle-tested em produção que o default por ser mais recente |

> **Checkpoint 4:** Um time decide comparar G1, ZGC e Shenandoah e reporta que "Shenandoah perdeu para ZGC em throughput sob alta taxa de alocação". Antes de aceitar essa conclusão, que pergunta este módulo ensina você a fazer?
>
> <details><summary>Resposta</summary>
>
> Perguntar qual `ShenandoahGCMode` foi usado. Se o teste rodou com o default (single-generation), a comparação está estruturalmente desbalanceada contra o Shenandoah em cargas de alta alocação jovem — o resultado pode simplesmente refletir a ausência da hipótese geracional, não uma limitação intrínseca do coletor. Refazer com `-XX:ShenandoahGCMode=generational` antes de generalizar a conclusão.
> </details>

---

## 7. Hands-on / Laboratório

### 7.1 Objetivo

Comparar empiricamente G1, ZGC e Shenandoah (modo default) em latência e throughput, usando um workload com alocação de objetos de vida curta e alguns objetos retidos — o perfil onde a hipótese geracional mais importa.

### 7.2 Ambiente

```
JDK: OpenJDK 25 (Temurin ou equivalente) — baseline do curso
Heap: 2 GB (-Xmx2g -Xms2g)
Ferramenta de carga: wrk2 (https://github.com/giltene/wrk2) — open-loop,
                     evita coordinated omission (módulo 2.1.3)
Hardware mínimo: 4 cores, 4 GB RAM livres para o processo + ferramenta
Tempo esperado de execução: ~90 minutos
```

### 7.3 Servidor de teste

```java
// GCComparisonServer.java — servidor HTTP com alocação realista
import com.sun.net.httpserver.*;
import java.io.*;
import java.net.*;
import java.util.*;
import java.util.concurrent.*;

public class GCComparisonServer {
    static final Map<String, byte[]> CACHE = new ConcurrentHashMap<>();

    public static void main(String[] args) throws Exception {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 1000);
        server.createContext("/api", exchange -> {
            // Objetos temporários (morrem rápido) — exercitam a hipótese geracional
            List<byte[]> temps = new ArrayList<>();
            for (int i = 0; i < 10; i++) {
                temps.add(new byte[10_000]);  // 100 KB total por request
            }

            // Objetos retidos no "cache" (vivem mais)
            String key = UUID.randomUUID().toString().substring(0, 8);
            CACHE.put(key, new byte[1_000]);  // 1 KB no cache

            if (CACHE.size() > 5000) {
                Iterator<String> it = CACHE.keySet().iterator();
                if (it.hasNext()) { it.next(); it.remove(); }
            }

            Thread.sleep(2);  // simula processamento

            byte[] resp = "ok".getBytes();
            exchange.sendResponseHeaders(200, resp.length);
            exchange.getResponseBody().write(resp);
            exchange.getResponseBody().close();
        });
        server.setExecutor(Executors.newFixedThreadPool(50));
        server.start();
        System.out.println("Server started: http://localhost:8080/api");
    }
}
```

### 7.4 Script de comparação (JDK 25 — sem flags obsoletas)

```bash
#!/bin/bash
# gc_comparison.sh
set -euo pipefail

RESULTS_DIR="gc_results"
mkdir -p "$RESULTS_DIR"

run_test() {
  local GC_FLAGS="$1"
  local GC_NAME="$2"

  echo "=== Testando: $GC_NAME ==="

  java $GC_FLAGS \
       -Xmx2g -Xms2g \
       -Xlog:gc:file="$RESULTS_DIR/gc_${GC_NAME}.log" \
       GCComparisonServer &
  SERVER_PID=$!

  sleep 15  # warmup

  wrk2 -t4 -c50 -d60s -R1000 --latency \
    http://localhost:8080/api \
    > "$RESULTS_DIR/latency_${GC_NAME}.txt"

  kill "$SERVER_PID"
  wait "$SERVER_PID" 2>/dev/null || true
  sleep 5

  echo "Resultado para $GC_NAME:"
  grep -E "99\.000%|99\.900%|Latency" "$RESULTS_DIR/latency_${GC_NAME}.txt"
  echo "---"
}

javac GCComparisonServer.java

run_test "-XX:+UseG1GC -XX:MaxGCPauseMillis=50" "g1"
run_test "-XX:+UseZGC" "zgc"
run_test "-XX:+UseShenandoahGC" "shenandoah"

echo "=== Comparação final ==="
for name in g1 zgc shenandoah; do
  echo -n "$name: "
  grep "99.000%" "$RESULTS_DIR/latency_${name}.txt" | head -1
done
```

> **Extensão opcional (não obrigatória para o critério de sucesso abaixo):** para exercitar a Seção 4.3 na prática, adicione um quarto braço com `-XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational` e compare throughput contra o Shenandoah default sob a mesma carga — é a forma mais direta de transformar o Checkpoint 4 em algo medido com as próprias mãos, em vez de só lido.

### 7.5 Critérios de sucesso

Os números abaixo são **ordem de grandeza esperada** para o workload descrito — não resultados garantidos; o objetivo do lab é você produzir os seus e confrontar contra essa expectativa, não reproduzir números de terceiros:

1. ZGC deve apresentar p99 sensivelmente mais baixo que G1 no mesmo workload.
2. Shenandoah deve apresentar p99 entre G1 e ZGC.
3. G1 deve refletir aproximadamente o `MaxGCPauseMillis` configurado no p99, com alguma variância.
4. Throughput (req/s) de ZGC e Shenandoah deve ficar moderadamente abaixo do G1 neste workload de baixa taxa de alocação — a diferença tende a diminuir ou inverter em cargas de alocação mais agressiva (é isso que a Seção 4.1 prevê para o ZGC geracional).
5. Confirme nos logs de GC que as pausas STW do ZGC realmente ficam na casa de sub-ms — se não ficarem, meça o overhead de CPU disponível antes de suspeitar do coletor (Seção 9.1).

---

## 8. Casos Reais

> **Caso composto para fins didáticos, baseado em padrões recorrentes.** Os dois cenários abaixo não descrevem uma empresa específica; eles sintetizam padrões observados repetidamente em migrações de coletor documentadas por times de plataforma, sem constituir uma citação de incidente único e verificável.

### 8.1 Eliminando jitter em distribuição de dados sensível a latência

Um sistema que distribui atualizações de estado para centenas de consumidores simultâneos, rodando com G1, apresentava p99.9 de dezenas de milissegundos, com "congelamentos" periódicos correlacionados a pausas de GC no log — visíveis o suficiente para gerar reclamações recorrentes de consumidores.

Após migração para ZGC (geracional):

- p99.9 caiu para a casa de unidades de milissegundos — **ordem de grandeza esperada para esse tipo de migração; meça no seu ambiente**.
- Overhead de CPU adicional: uma fração de um dígito percentual a baixa dezena, atribuível às fases concorrentes — valor tipicamente aceitável dado o ganho de latência, mas que precisa ser orçado explicitamente na capacidade do cluster.
- Overhead de memória: heap precisou de headroom adicional (dezena de %) para acomodar bits de metadado e páginas de trabalho do coletor concorrente.

**Lição metodológica:** a migração só faz sentido quando o time consegue orçar CPU e memória extras *antes* da mudança — decidir isso depois, quando o SLO de latência já melhorou mas o custo de infraestrutura surpreende, é o padrão mais comum de reversão de uma migração de coletor bem-sucedida em latência.

### 8.2 Shenandoah vs. ZGC em ambiente com CPU restrita (Kubernetes)

Uma equipe comparando os dois coletores em pods de poucas CPUs observou o padrão descrito na Seção 6.1: com G1, o SLO de p99 era sistematicamente violado; ZGC e Shenandoah reduziam drasticamente a latência de cauda, mas a CPU consumida pelas fases concorrentes se tornava o fator limitante de throughput — mais evidente quanto menor o número de CPUs do pod.

**Processo investigativo (sintoma → hipótese → medição → causa raiz):**

- **Sintoma:** throughput menor que o esperado ao trocar G1 por ZGC/Shenandoah, apesar da melhora de p99.
- **Hipótese inicial (errada):** "o coletor concorrente é mais lento".
- **Medição:** CPU médio do processo subiu de forma proporcional ao número de fases concorrentes ativas; não havia CPU ociosa sobrando para a aplicação processar mais requisições.
- **Causa raiz:** o pod tinha CPU insuficiente para sustentar tanto a aplicação quanto o trabalho concorrente do coletor ao mesmo tempo — não uma ineficiência do algoritmo em si.
- **Solução:** aumento da quota de CPU do pod (não da flag de GC) resolveu o gargalo, confirmando a causa raiz.
- **Lição metodológica:** ver Anti-pattern 9.1 — coletores concorrentes trocam pausa por CPU contínua, e essa troca só é vantajosa quando há CPU sobrando para pagá-la.

---

## 9. Anti-patterns

### 9.1 "Sub-ms pauses" não significa zero overhead

ZGC tem pausas STW de sub-ms, mas suas **fases concorrentes** consomem CPU real durante dezenas a centenas de milissegundos por ciclo. Em sistemas com poucos núcleos (2–4), esse trabalho concorrente compete diretamente com a aplicação. Em containers de 1–2 CPUs, G1 pode superar ZGC em throughput justamente porque G1 concentra o custo na pausa (que some rápido) em vez de espalhá-lo continuamente.

### 9.2 ZGC não elimina Full GC

Em alocação suficientemente agressiva, o ZGC pode não conseguir coletar espaço rápido o bastante e entra em **allocation stall** — threads da aplicação bloqueiam esperando espaço:

```
[gc] GC(42) Garbage Collection (Allocation Stall)
```

Esse é o sinal de que a taxa de alocação superou a capacidade de coleta concorrente. Solução: aumentar o heap ou reduzir a taxa de alocação — não existe flag que torne o ZGC imune a esse cenário.

### 9.3 Shenandoah em heaps com muitos objetos pequenos

O forwarding pointer (8 bytes por objeto) tem impacto proporcionalmente maior quando o workload tem muitos objetos pequenos. Um heap com dezenas de milhões de objetos pequenos pode gastar uma fração de dois dígitos percentuais do heap só em forwarding pointers — vale medir com JOL (Módulo 2.2.x) antes de descartar essa hipótese em uma investigação de footprint.

### 9.4 Esperar comportamento idêntico ao G1

Configurações tunadas para G1 (`-XX:MaxGCPauseMillis`, `-XX:G1HeapRegionSize` etc.) são majoritariamente ignoradas por ZGC e Shenandoah — os dois coletores usam seu próprio conjunto de flags (Seções 6.2 e 6.3). Migrar sem revisar a configuração é reter flags mortas, não uma otimização carregada.

### 9.5 Achar que "product" significa "default"

Repetindo o Checkpoint 3 como anti-pattern explícito: o modo geracional do Shenandoah virou *product* no JDK 25 (JEP 521), mas isso não o torna o comportamento padrão. Rodar `-XX:+UseShenandoahGC` sem mais nada continua ativando o modo single-generation. Quem projetou um teste "com Shenandoah geracional" sem passar `-XX:ShenandoahGCMode=generational` explicitamente testou o modo errado.

---

## 10. Checklist Operacional

**Antes de trocar de coletor:**
- [ ] O SLO de latência (p99/p99.9) está declarado numericamente, não como "mais rápido"?
- [ ] A CPU disponível no ambiente de produção (não no ambiente de dev) foi medida, incluindo headroom para fases concorrentes?
- [ ] A taxa de alocação (bytes/s) do workload é conhecida, ainda que aproximada?
- [ ] Se Shenandoah for candidato: o `ShenandoahGCMode` desejado (default ou `generational`) foi decidido explicitamente, e não deixado no default por omissão?

**Durante a observação:**
- [ ] `-Xlog:gc*,gc+phases=debug` está ativo para capturar pausas e fases concorrentes separadamente?
- [ ] Os logs estão sendo lidos por geração (Young/Old para ZGC; regiões/collection set para Shenandoah), não só como um agregado?
- [ ] O overhead de CPU das fases concorrentes está sendo medido separadamente do overhead de barreira por acesso (Seção 2.3)?

**Ao medir:**
- [ ] O benchmark usa geração de carga open-loop (wrk2 ou equivalente), evitando coordinated omission (Módulo 2.1.3)?
- [ ] Percentis (p50/p99/p99.9/max) estão sendo reportados, não só médias?
- [ ] O overhead de barreira foi isolado com JMH, não inferido de números de blog?

**Ao validar:**
- [ ] O ambiente de validação tem a mesma quota de CPU/memória do ambiente de produção alvo?
- [ ] Nenhuma flag obsoleta (`-XX:+ZGenerational`) sobrou de configuração legada?
- [ ] Se o objetivo era testar Shenandoah geracional, `-XX:ShenandoahGCMode=generational` foi de fato confirmado ativo via `jcmd <pid> VM.flags`?

---

## 11. Deep Dive

### 11.1 Remembered sets com double buffering no ZGC geracional

O rastreamento de referências old→young no ZGC geracional não pode simplesmente "parar o mundo para escanear o old gen" a cada ciclo de young — isso destruiria a proposta de valor do coletor. A solução é manter, por página de memória, um **remembered set** que registra quais referências dentro daquela página apontam para objetos na geração jovem. Como threads de aplicação continuam escrevendo referências durante a marcação concorrente, o remembered set usa **double buffering**: um buffer representa o conjunto "estável" que o ciclo de marcação em andamento está consumindo, e um segundo buffer acumula mutações concorrentes que chegam via store barrier durante esse mesmo ciclo — evitando tanto perda de referências quanto necessidade de lock entre a thread mutadora e a thread de GC.

Esse mecanismo desempenha, para o ZGC geracional, o mesmo papel que as card tables desempenham para o G1 — mas implementado de forma compatível com concorrência total, sem pausas para reconciliar os buffers.

### 11.2 Por que a store barrier existe além da load barrier

O ZGC não-geracional dependia quase inteiramente de uma **load barrier** (na leitura). O modo geracional precisa, adicionalmente, de uma **store barrier** (na escrita) especificamente para manter os remembered sets atualizados: toda escrita de uma referência que cria um ponteiro old→young precisa ser capturada no momento da escrita, não pode esperar a próxima leitura. Isso é uma mudança estrutural real em relação ao ZGC pré-geracional, e explica parte do overhead adicional por acesso que o modo geracional introduz em troca do ganho de throughput em cargas de alta alocação jovem.

### 11.3 A LRB do Shenandoah e o custo de "sempre indireto"

Diferente da store barrier condicional do ZGC, a LRB do Shenandoah não distingue "precisa resolver" de "não precisa" no fast path — ela sempre dereferencia o forwarding pointer. Builds recentes do Shenandoah otimizam esse caminho (por exemplo, evitando redundância quando o compilador já provou que o ponteiro não pode ter sido movido dentro do mesmo método), mas a barreira em si continua presente estruturalmente em toda leitura de referência de heap, com ou sem GC em andamento — ao contrário do ZGC, cujo fast path é uma checagem que passa "de graça" na ausência de ciclo ativo.

`[verificar: detalhes exatos de otimização de LRB redundante na versão de C2 usada na sua build — o comportamento de eliminação de barreiras redundantes evolui entre releases e depende de escape analysis/aliasing local, cross-ref Módulo 1.4.2]`

---

## 12. Exercícios

**Questão 1 — Mecanismo (Básico):**
Explique como o ZGC usa colored pointers para mover objetos enquanto a aplicação está rodando. O que acontece, no caminho comum (não a exceção), quando uma thread da aplicação lê uma referência para um objeto que está sendo movido?

**Questão 2 — Comparação (Intermediário):**
Um serviço tem os seguintes requisitos: p99 ≤ 5 ms, CPU disponível limitada (2 cores), heap de 4 GB, throughput de 5.000 req/s. Qual coletor você escolheria e por quê? Que trade-offs essa escolha implica?

**Questão 3 — Por que (Intermediário):**
Antes do JEP 474/490, o ZGC podia ser executado em modo não-geracional. Por que esse modo tendia a ter throughput inferior ao G1 em cargas com alta taxa de alocação de objetos de vida curta? Como o modo geracional (hoje o único existente) resolve esse problema?

**Questão 4 — O que aconteceria se (Intermediário):**
Você usa ZGC em um serviço com taxa de alocação de 8 GB/s e heap de 4 GB. O que acontece quando a taxa de alocação excede a capacidade de coleta do ZGC? Quais sinais no log indicam esse problema?

**Questão 5 — Projeto (Avançado):**
Você precisa decidir entre G1 e ZGC para um serviço com: 16 CPUs, 32 GB de heap, 10.000 req/s, SLO de p99 ≤ 20 ms e p99.9 ≤ 100 ms. Taxa de alocação medida: 2 GB/s. Descreva: (a) o comportamento esperado do G1 com `MaxGCPauseMillis=20` (calcule Young Gen size e frequência de GC, declarando toda premissa numérica usada); (b) o overhead esperado do ZGC (CPU e memória); (c) sua recomendação final com justificativa.

<details>
<summary>Gabarito comentado</summary>

**Q1:** O ZGC reserva bits de metadado no próprio ponteiro de 64 bits (Seção 3.2 — sem multi-mapping no baseline). Quando um objeto está sendo movido, o coletor muda qual "cor" é considerada válida para a fase atual. No caminho comum, a load barrier inserida pelo JIT executa uma checagem inline (tipicamente um `AND` contra uma máscara de bits "boa" seguido de comparação) — **não uma trap de hardware**; nenhuma falha de página (SIGSEGV) está envolvida no fast/slow path padrão. Quando a checagem indica cor desatualizada, a thread entra no slow path, consulta a forwarding table (endereço antigo → novo) e retorna o ponteiro atualizado, de forma transparente para o código da aplicação.

**Q2:** Com apenas 2 cores, tanto ZGC quanto Shenandoah (default ou geracional) são problemáticos: as fases concorrentes consomem 1+ core continuamente, competindo diretamente com a aplicação por CPU (Seção 9.1) — o overhead não desaparece por se tratar do modo geracional, porque o gargalo aqui é núcleos disponíveis, não hipótese geracional. Melhor escolha realista: G1 com `MaxGCPauseMillis=5`, aceitando que o SLO de 5 ms provavelmente não será cumprido de forma consistente (mais realista: 15–30 ms) — o que deve ser levado de volta ao dono do SLO como um trade-off explícito, não silenciosamente absorvido. Alternativa real: aumentar a alocação de CPU do serviço antes de insistir em um coletor concorrente.

**Q3:** O ZGC não-geracional (removível apenas historicamente — Seção 4.1) tratava todo objeto da mesma forma: mesmo um objeto que morreria no primeiro Young GC de um coletor geracional ainda precisava ser marcado no Concurrent Mark e potencialmente considerado para relocação. Isso desperdiça trabalho em objetos que a hipótese geracional prevê que morrerão rápido. O modo geracional (JEP 439, default desde JEP 474, único modo desde JEP 490) introduz uma Young Generation coletada em ciclos concorrentes mais frequentes e mais baratos, deixando objetos de vida longa para ciclos de Old Generation menos frequentes — recuperando a eficiência de throughput sem abrir mão das garantias de latência do ZGC.

**Q4:** Quando a taxa de alocação excede a capacidade de coleta, o ZGC entra em **allocation stall** — threads da aplicação bloqueiam esperando o coletor liberar espaço. Sinal no log: `GC(N) Garbage Collection (Allocation Stall)` (ciclo disparado por pressão de alocação, não por timer). Em volume crescente, o padrão se repete com intervalos cada vez menores entre ciclos. A latência observada sobe abruptamente enquanto requests ficam bloqueados. Solução: aumentar o heap (dar mais headroom ao coletor) ou reduzir a taxa de alocação — não há flag que elimine estruturalmente esse limite.

**Q5:**
(a) **Premissa pedagógica explícita (não é uma constante do G1):** copy bandwidth ≈ 3 GB/s para 16 CPUs — meça a sua com o próprio hardware antes de usar este número em produção. Young Gen máx. = 20 ms × 3 MB/ms = 60 MB. Com heap de 32 GB e regiões de 16 MB (derivável pela heurística padrão do G1: heap/2048 = 32768 MB/2048 = 16 MB, potência de 2 dentro da faixa [1, 32] MB): 60 MB / 16 MB ≈ 4 regiões de Young. Com taxa de alocação de 2 GB/s, intervalo entre GCs = 60 MB / 2000 MB/s = 30 ms. Overhead de GC = 20 ms / (30 ms + 20 ms) = 40% — inaceitável para a maioria dos SLOs de throughput. Aumentar `MaxGCPauseMillis` para 50 ms dá Young Gen de 150 MB, intervalo de 75 ms, overhead de 50/125 = 40% — **o overhead não muda**, porque neste modelo overhead = 1/(1 + bandwidth/taxa), uma razão que não depende do alvo de pausa: aumentar a pausa aumenta proporcionalmente também o intervalo entre GCs. Para 2 GB/s de alocação, G1 não consegue sair de ~40% de overhead só ajustando o alvo de pausa.
(b) Overhead de CPU do ZGC: **ordem de grandeza esperada, meça no seu workload** — algo como 1 a 2 dos 16 cores em trabalho concorrente. Overhead de memória: também ordem de grandeza esperada, faixa aproximada de 10–15% adicionais sobre os 32 GB (≈35–37 GB de RAM necessária) — declarar a faixa inteira, não só o limite superior.
(c) Recomendação: ZGC (geracional — único modo no baseline). Justificativa: o overhead de 40% do G1 é estrutural para essa taxa de alocação e não se resolve ajustando `MaxGCPauseMillis`; o ZGC não tem esse acoplamento entre pausa-alvo e overhead, porque sua pausa STW não escala com o tamanho da região evacuada. Com 16 CPUs, o overhead de CPU do ZGC é absorvível; o overhead de memória exige orçar RAM adicional, o que deve ser validado com o dono do orçamento de infraestrutura antes de confirmar a migração — não depois.

</details>

---

## 13. Resumo Executivo

- Desde o JDK 24, o ZGC **é geracional por definição** — não existe mais um "modo não-geracional" para escolher ou desligar. O JEP 474 tornou o modo geracional default no JDK 23; o JEP 490 removeu o código do modo não-geracional no JDK 24.
- `-XX:+ZGenerational` é uma flag **obsoleta** desde o JDK 24: continua sendo aceita na linha de comando, mas não tem efeito algum, porque o único modo existente já é geracional. No baseline (JDK 25), ative ZGC apenas com `-XX:+UseZGC`.
- O esquema de colored pointers do ZGC geracional **não usa mais multi-mapping** — a mesma página física não é mais mapeada em múltiplos endereços virtuais por cor, o que elimina um artefato antigo de RSS inflado em `ps`/`top`.
- Referências old→young no ZGC geracional são rastreadas por remembered sets com double buffering, mantidos via store barrier — mecanismo adicional que o ZGC não-geracional não precisava ter.
- Shenandoah também ganhou modo geracional: **experimental no JDK 24 (JEP 404)**, **product no JDK 25 (JEP 521)** — mas o **default continua single-generation**. Geracional é opt-in via `-XX:ShenandoahGCMode=generational`; "product" não é sinônimo de "default".
- A barreira do Shenandoah se chama **Load Reference Barrier (LRB)**, não "read barrier"/"write barrier" — ela sempre dereferencia o forwarding pointer (Brooks pointer), ao contrário do fast path condicional (e mais barato no caminho comum) da load barrier do ZGC.
- Nenhum dos dois coletores é "sem custo": pausas sub-ms trocam por CPU contínua nas fases concorrentes e por overhead fixo de barreira em cada acesso a referência — em CPU restrita (1–2 cores), G1 pode superar ambos em throughput.
- Qualquer comparação ZGC-vs-Shenandoah que não declare o `ShenandoahGCMode` está, por omissão, comparando o modo default do Shenandoah (sem hipótese geracional) contra o único modo do ZGC (com hipótese geracional) — uma comparação estruturalmente desbalanceada.

---

## 14. Próximo Módulo

Este módulo tratou a **taxa de alocação** como um parâmetro externo, dado como conhecido nos exercícios e no lab (Seção 6.1, gabarito da Questão 5). Na prática, essa taxa raramente é conhecida de antemão — ela precisa ser **medida**. O Módulo 2.3.4 (Allocation Profiling) ensina exatamente isso: como usar async-profiler em modo `-e alloc` e os eventos JFR de alocação (`jdk.ObjectAllocationSample`, `jdk.ObjectAllocationInNewTLAB`, `jdk.ObjectAllocationOutsideTLAB`) para medir, por tipo de objeto e por call site, de onde vem a pressão de alocação que determina se G1, ZGC ou Shenandoah geracional é a escolha certa para o seu workload — fechando o ciclo entre "escolher o coletor certo" (este módulo) e "saber os números reais para escolher" (o próximo).

### Leitura adicional canônica

1. **JEP 333 — Z Garbage Collector (Experimental)** — https://openjdk.org/jeps/333 — Especificação original do ZGC, integrada no JDK 11.
2. **JEP 377 — ZGC: A Scalable Low-Latency Garbage Collector (Production)** — promove o ZGC a *product* no JDK 15, encerrando a exigência de `-XX:+UnlockExperimentalVMOptions`.
3. **JEP 439 — Generational ZGC** — https://openjdk.org/jeps/439 — Introduz o modo geracional como opção no JDK 21.
4. **JEP 474 — ZGC: Generational Mode by Default** — torna o modo geracional o default no JDK 23. Leitura obrigatória para este módulo.
5. **JEP 490 — ZGC: Remove the Non-Generational Mode** — remove o código do modo não-geracional no JDK 24, obsoletando `-XX:ZGenerational`. Leitura obrigatória para este módulo.
6. **JEP 189 — Shenandoah: A Low-Pause-Time Garbage Collector (Experimental)** — https://openjdk.org/jeps/189 — Especificação original, JDK 12.
7. **JEP 379 — Shenandoah: A Low-Pause-Time Garbage Collector (Production)** — promove o Shenandoah a *product* no JDK 15.
8. **JEP 404 — Generational Shenandoah (Experimental)** — introduz o modo geracional experimental no JDK 24. Leitura obrigatória para este módulo.
9. **JEP 521 — Generational Shenandoah** — torna o modo geracional *product* no JDK 25, sem alterar o default do coletor. Leitura obrigatória para este módulo.
10. **Per Lidén, Stefan Karlsson — apresentação sobre ZGC no JVM Language Summit** — explica colored pointers em detalhe pelos próprios autores do coletor. `[verificar: ano e título exatos da edição citada antes de referenciar em material publicado]`
11. **Christine Flood, Roman Kennke — apresentação sobre Shenandoah no FOSDEM** — pelos autores/mantenedores do coletor. `[verificar: ano e título exatos antes de referenciar]`
12. **Aleksey Shipilëv — blog.shipilev.net** — posts sobre evolução de ZGC e JVM Anatomy Quarks. `[verificar: URL e título do post específico antes de citar]`
13. **The Garbage Collection Handbook (Jones, Hosking, Moss), 2ª ed.** — referência canônica de teoria de coletores concorrentes. `[verificar: número exato do capítulo que cobre ZGC/Shenandoah na edição usada, antes de citar o número]`

---

## Changelog da Reescrita

Reescrita completa (`MODO = Reescrever`, Camada 12) a partir do relatório de auditoria do Módulo 2.3.3, que classificou o documento original como **Reescrever** (critério de ≥3 achados 🔴 ultrapassado com folga). Alterações aplicadas, por severidade original:

**🔴 Bloqueantes:**
- **Item 3/25 da Lista de Caça ao Folclore (JEPs 474/490 ausentes; `-XX:+ZGenerational` prescrito como forma de "habilitar" geracional).** Seção 4.1 reescrita do zero afirmando que ZGC é geracional por definição desde o JDK 24, com os dois JEPs citados explicitamente. Toda ocorrência de `-XX:+ZGenerational` foi removida dos exemplos e do lab (Seção 7.4); a flag agora só aparece explicada como obsoleta, na Seção 4.1.
- **Item 4 da Lista de Caça ao Folclore (Shenandoah geracional integralmente ausente).** Nova Seção 4.3 dedicada, cobrindo JEP 404 (experimental, JDK 24) e JEP 521 (product, JDK 25), com a ressalva central de que "product" não significa "default" — reforçada em Checkpoint 3, Anti-pattern 9.5 e na tabela comparativa da Seção 6.4.
- **Referências centrais ausentes.** JEPs 474, 490, 404 e 521 adicionados à Leitura Adicional (itens 4, 5, 8, 9), junto com JEP 377 e 379 (datas de *product* de ZGC e Shenandoah, ausentes do original).
- **Três "casos reais" sem citação nem rótulo.** O caso de abertura (Seção 1) foi reescrito como cenário composto explicitamente rotulado, removendo a atribuição a uma empresa específica não verificável nesta revisão. Os dois casos da Seção 8 (trading e Kubernetes) receberam o mesmo rótulo explícito no topo da seção.
- **Template de 11 seções em vez de 14.** Documento inteiro reestruturado nas 14 seções da Camada 6, incluindo as 4 que faltavam por completo: Checklist Operacional (10), Deep Dive (11), Resumo Executivo (13) e Próximo Módulo (14).
- **Diagrama de colored pointers desatualizado (multi-mapping).** Seção 3.2 substituída: o layout antigo com multi-mapping aparece apenas rotulado como "arquitetura removida no JDK 24"; o esquema atual (sem multi-mapping, remembered sets com double buffering, store barriers entre gerações) é o conteúdo principal.
- **Terminologia da barreira do Shenandoah ("read/write barrier") e símbolo não localizado (`ShenandoahBarrierSet::read_barrier`).** Renomeada para Load Reference Barrier (LRB) em todo o documento (Seções 2, 4.2, 5.3, 11.3); símbolo de profiler substituído pelos métodos documentados (`need_load_reference_barrier`, `use_native_load_reference_barrier`), com marcador `[verificar]` para o nome exato exposto pelo profiler.
- **Gabarito da Q1 atribuindo o mecanismo a uma "trap de hardware".** Corrigido para descrever o caminho comum como checagem inline (AND+CMP) inserida pelo JIT, sem trap de hardware envolvida no fast/slow path padrão.
- **Ambiente do lab declarado como JDK 21.** Rebaselinado para OpenJDK 25 (Seção 7.2); script de comparação (Seção 7.4) atualizado para usar apenas `-XX:+UseZGC`.

**🟡 Importantes:**
- Objetivos de aprendizagem mensuráveis adicionados logo após o cabeçalho.
- Quatro checkpoints intermediários com resposta em `<details>`, distribuídos ao longo das Seções 2–6.
- Callouts com prefixo de emoji (`📚`, `💡`) substituídos pelo padrão sem emoji da Camada 9.
- "JDK 8+" para G1 corrigido para "suportado desde 7u4; default desde o JDK 9 (JEP 248)".
- Números de overhead (CPU, memória, throughput relativo) rotulados como "ordem de grandeza esperada" onde não havia fonte citável, conforme Protocolo de Veracidade.
- Premissa numérica do gabarito da Q5 (copy bandwidth ≈ 3 GB/s) explicitada como hipótese pedagógica, não constante do G1; insight sobre invariância do overhead de GC ao alvo de pausa, antes implícito, agora explicado.
- Comando `pidstat`/`awk` da Seção 5 original removido do fluxo principal (a indexação de coluna do `pidstat -u` varia por versão/flags); substituído por `jcmd <pid> VM.flags` e orientação a validar cabeçalho antes de automatizar extração.
- Fontes secundárias não verificáveis nesta revisão (talks de conferência, posts de blog, capítulo do GC Handbook) marcadas com `[verificar: ...]` em vez de apresentadas como confirmadas.

**🟢 Refinamentos:**
- Analogia adicionada na Seção 2.2 (bilhete colado vs. endereço que muda de cor) para ancorar o mecanismo central em intuição antes do detalhe técnico.
- Exemplos de log de GC rotulados explicitamente como ilustrativos, com nota para capturar o formato real antes de publicar como referência.
