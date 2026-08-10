# Módulo 2.2.2 — Metaspace e Code Cache: Sizing, Monitoramento e Vazamentos

> **Pré-requisitos:** módulos 1.2.1 (Mapa da JVM), 1.2.2 (Class Loading), 2.2.1 (Bytecode Profundo)
> **Tempo estimado:** 5 horas
> **Pilar:** 2 — Arquitetura da JVM
> **Nível:** 2 — Practitioner
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra 21 e 17 são sinalizadas. Todos os defaults numéricos deste módulo foram conferidos com `-XX:+PrintFlagsFinal -version` em Temurin 25.0.3 (ver comandos reproduzíveis ao longo do texto).

---

## Objetivos de aprendizagem

Ao final deste módulo você será capaz de:

1. Medir Metaspace e Code Cache em produção com `jstat`, `jcmd` e Native Memory Tracking, distinguindo `reserved`, `committed` e `used` — e sabendo qual comando é confiável para cada pergunta.
2. Diagnosticar um ClassLoader leak a partir do sintoma (`OutOfMemoryError: Metaspace`), usando heap dump e "shortest path to GC root" para achar a referência retentora.
3. Dimensionar `-XX:MaxMetaspaceSize` e `-XX:ReservedCodeCacheSize` a partir de medição de steady-state — não de valores copiados de outra aplicação ou de documentação desatualizada.
4. Reconhecer os sinais de Code Cache sob pressão — o thrashing de flush e a desabilitação definitiva do compilador — antes que a aplicação degrade visivelmente em produção.
5. Explicar por que o Compressed Class Space é um teto separado do Metaspace total, e diagnosticar o `OutOfMemoryError` específico que ele produz.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um serviço de geração de relatórios entrava em crash todo fim de semana com `java.lang.OutOfMemoryError: Metaspace`. Durante a semana, ele processava relatórios parametrizados usando scripts Groovy compilados dinamicamente: cada relatório novo instanciava um `GroovyClassLoader`, que compilava o script em bytecode e o carregava. O heap estava saudável — 2 GB de 8 GB usados, sem tendência de crescimento. Mas o Metaspace crescia de forma linear desde o deploy, sem nunca recuar.

A causa não estava na geração de código em si — isso é um padrão legítimo e comum (motores de regras, templates, JIT SQL). Estava em um cache de scripts compilados que mantinha referência forte a cada `GroovyClassLoader`, "para evitar recompilar o mesmo script". O cache nunca expirava. Cada `ClassLoader` retido mantinha vivas todas as classes que carregou, e cada script processado uma única vez virava lixo que a JVM não tinha permissão de coletar. Depois de alguns dias, uma fração relevante do Metaspace comprometido pertencia a scripts que jamais seriam executados de novo.

O ponto central, que este módulo desenvolve: **Metaspace e Code Cache são regiões nativas, fora do heap gerenciado pelo GC.** Nenhum dos monitoramentos que observam `heap used` enxerga essas regiões — por isso o incidente acima levou dias para ser corretamente atribuído, e não seria detectado por nenhum dashboard que só olha heap.

### Por que isso importa

**Tabela 2.2.2-1 — O que degenera sem o modelo**

| Sintoma | Causa subjacente |
|---|---|
| `OutOfMemoryError: Metaspace` após dias de operação normal | ClassLoader retido por referência forte; nenhuma de suas classes pode ser descarregada (Módulo 1.2.2) |
| `OutOfMemoryError: Metaspace` mencionando `Compressed class space` | O **class space** (teto de 1 GB por default) esgotou, não o Metaspace total — aumentar `MaxMetaspaceSize` não tem efeito nenhum |
| Latência sobe e CPU sobe, sem aumento de carga, sem crash | Code Cache sob pressão: o JIT para de compilar código novo e/ou descompila código existente, empurrando execução de volta para o interpretador |
| `OOMKilled` do kernel, sem `OutOfMemoryError` da JVM | `MaxMetaspaceSize` não configurado em container: o Metaspace cresce até o limite de memória do cgroup, não até um teto da JVM |
| Degradação que só aparece após dezenas de minutos ou horas de warm-up | Code Cache preenchido gradualmente pelo JIT até o teto de `ReservedCodeCacheSize`; sintoma tardio por definição |

O lado positivo: o modelo mental desenvolvido aqui é pré-requisito direto para o Módulo 2.4.3 (Code Cache: fragmentação e tuning avançado) e para entender por que técnicas de startup do baseline — CDS e o AOT cache do Projeto Leyden (Módulo 1.2.2, Seção 4) — atacam exatamente o custo de popular essas regiões.

### Impacto real em produção

Metaspace e Code Cache compartilham uma característica perigosa: **nenhum dos dois é monitorado pelo GC**, então nenhuma métrica de "heap usage" os revela. Em Kubernetes, isso se combina com um erro de configuração comum — `-Xmx` dimensionado para quase todo o limite de memória do container — e o resultado é `OOMKilled` sem nenhuma mensagem Java, porque o processo morreu por pressão de memória nativa, não de heap.

O Code Cache tem um modo de falha ainda mais insidioso: **é silencioso por completo**. Não há exceção, não há entrada de log de aplicação, não há health check que falhe. O sintoma é puramente uma aplicação que fica mais lenta com o tempo, e cuja causa raiz frequentemente é atribuída a "vazamento de memória" (o que dispara uma investigação de heap, que não vai achar nada) ou a "aumento de carga" (que também não é a causa).

### Sintomas comuns

- Metaspace crescendo em degraus, tipicamente correlacionado com deploys, reloads de configuração ou processamento de um tipo específico de payload (scripts, templates, queries dinâmicas).
- CPU sobe e throughput cai, sem mudança perceptível na carga de entrada, e sem crash.
- Mensagem `CodeCache is full. Compiler has been disabled.` no log da JVM (stderr, não log de aplicação — fácil de não ver se stderr não é coletado).
- Performance que piora ao longo de horas de operação contínua e não volta ao normal sem restart.
- `OutOfMemoryError: Metaspace` com heap saudável — o sinal mais claro de que o problema não é o heap.

---

## 2. Fundamentos Conceituais

### O que Metaspace e Code Cache armazenam — e o que não armazenam

**Metaspace** guarda **metadados de classes**: as estruturas internas `InstanceKlass` (uma por classe carregada), bytecode dos métodos, constant pools, tabelas de anotações e descritores de campo. Ele **não armazena instâncias de objetos** — isso é papel do heap. Uma aplicação com muitas classes e poucos objetos pode ter Metaspace grande e heap pequeno; o inverso também é comum.

**Code Cache** guarda **código de máquina nativo** — o resultado da compilação JIT (C1 e C2) de bytecode Java, mais stubs de runtime e adaptadores de chamada. Ele não guarda bytecode (isso está no Metaspace) nem dados de perfil brutos (contadores de invocação vivem em estruturas próprias, referenciadas pelo método).

> **Insight:** a distinção que evita o erro de diagnóstico mais comum neste tópico é: **Metaspace cresce com quantas classes diferentes existem; Code Cache cresce com quanto código quente foi compilado.** Uma aplicação pode ter poucas classes e ainda assim esgotar o Code Cache, se poucas classes tiverem muitos métodos hot e complexos. E pode ter Metaspace enorme com Code Cache tranquilo, se gerar milhares de classes raramente executadas (o caso clássico de geração dinâmica: cada classe só roda uma vez, então nunca esquenta o suficiente para o JIT investir nela).

### A analogia central: ClassLoader como biblioteca compartilhada

O Módulo 1.2.2 estabeleceu que classes só podem ser descarregadas em grupo, junto com o ClassLoader inteiro que as definiu — nunca individualmente. A pergunta que essa regra deixa em aberto é **por quê**: por que não simplesmente remover a `InstanceKlass` de uma classe específica quando ela não é mais usada?

A resposta é estrutural, não uma escolha de implementação: pense num ClassLoader como uma **biblioteca compartilhada (`.so`/`.dll`)**, que só pode ser descarregada inteira, nunca símbolo por símbolo. As classes de um mesmo ClassLoader têm ponteiros internos entre si — a vtable de uma classe aponta para métodos de outra, a constant pool de uma referencia o `Klass*` de outra depois do linking. Remover uma única classe do meio desse grafo deixaria ponteiros pendentes (*dangling*) nas classes que ainda restam, exatamente como remover um símbolo do meio de uma `.so` carregada quebraria qualquer código que ainda a referencia. A única operação segura é descarregar o grafo inteiro de uma vez, quando nada mais o alcança — o que só é possível quando o **ClassLoader completo** se torna inalcançável.

### Layout de memória não-heap: onde Metaspace e Code Cache vivem

**Figura 2.2.2-1 — Regiões não-heap do processo JVM**

```
Processo JVM
│
├── Heap (gerenciado pelo GC — Módulo 1.3.1)
│
├── Metaspace (off-heap, nativo)
│   ├── Class space — Klass structures, teto de 1 GB por default (Seção 4)
│   └── Non-class space — bytecode, constant pools, anotações (sem teto próprio)
│
├── Code Cache (off-heap, nativo, segmentado desde JDK 9 — JEP 197)
│   ├── Non-nmethods — stubs de runtime, adaptadores
│   ├── Profiled nmethods — código C1
│   └── Non-profiled nmethods — código C2
│
├── Thread Stacks (off-heap, um por thread)
├── Direct Buffers (off-heap, ByteBuffer.allocateDirect())
└── Native Memory (JNI, bibliotecas nativas, estruturas internas da JVM)
```

Metaspace e Code Cache dividem uma propriedade que os separa de tudo mais nessa lista: ambos têm **ciclo de vida ligado ao runtime de execução de código**, não à alocação de dados pela aplicação. Isso explica por que os dois aparecem juntos neste módulo, e por que ambos escapam de qualquer monitoramento pensado apenas para heap.

---

## 3. Base Teórica

### Do PermGen ao Metaspace: JEP 122

Antes do Java 8, metadados de classe viviam na **PermGen** (Permanent Generation) — uma geração dentro do heap, com tamanho fixo (`-XX:MaxPermSize`) e gerenciada pelo mesmo GC do heap de objetos. Isso era uma fonte constante de `OutOfMemoryError: PermGen space` em aplicações com muitas classes — servidores de aplicação com múltiplos deploys eram o caso clássico.

O **JEP 122** (JDK 8) removeu a PermGen e introduziu o **Metaspace**: metadados de classe passam a viver em memória nativa, fora do heap, com crescimento dinâmico até `-XX:MaxMetaspaceSize` — que, por default, **é ilimitado**.

> **Medido:** `java -XX:+PrintFlagsFinal -version | grep -i MaxMetaspaceSize` no baseline retorna `MaxMetaspaceSize = 18446744073709551615` — o valor `SIZE_MAX` de um `size_t` de 64 bits, a forma como a JVM representa "sem limite".

### JEP 387: Elastic Metaspace (JDK 16+)

Antes do JEP 387, a devolução de memória do Metaspace ao SO era grosseira: grandes blocos reservados permaneciam comprometidos mesmo depois que as classes que os ocupavam eram descarregadas, porque a granularidade de alocação era grande demais para devolver parcialmente.

**Desde o JDK 16** (JEP 387), a alocação passou a usar chunks menores e mais granulares, e o Metaspace devolve memória ao SO de forma muito mais agressiva quando um ClassLoader é coletado. Isso vale igualmente para JDK 21 e para o baseline 25 — não é um comportamento específico de nenhuma dessas versões, é o comportamento padrão desde o 16.

### Segmented Code Cache: JEP 197 e a divisão real dos três segmentos

**Desde o JDK 9** (JEP 197), o Code Cache é dividido em três `CodeHeap`s independentes, cada um com sua própria política de alocação:

**Tabela 2.2.2-2 — Os três segmentos (JDK 9+)**

| Segmento | Conteúdo | Fração do total (Tiered Compilation ativo, default) |
|---|---|---|
| `non-nmethods` | Stubs de runtime, tabelas de dispatch do interpretador, adaptadores de chamada | Fixo, não proporcional — ver valor medido abaixo |
| `profiled nmethods` | Código compilado por C1 com profiling (níveis 2 e 3 da tiered compilation) | **50% do restante** |
| `non-profiled nmethods` | Código compilado por C2 (nível 4) e C1 sem profiling (nível 1) | **50% do restante** |

> **Medido:** `java -XX:+PrintFlagsFinal -version` em Temurin 25.0.3, x86-64, com Tiered Compilation ativo (default): `NonNMethodCodeHeapSize = 7.667.712 bytes` (≈ 7,31 MB), `ProfiledCodeHeapSize = NonProfiledCodeHeapSize = 122.028.032 bytes` cada (≈ 116,4 MB cada). A soma bate exatamente com `ReservedCodeCacheSize = 251.723.776 bytes`: `7.667.712 + 122.028.032 + 122.028.032 = 251.723.776`. **A divisão entre profiled e non-profiled é 50%/50% exata**, não 1/3–2/3 como uma leitura apressada da tabela de três segmentos poderia sugerir.

> **Armadilha:** é fácil assumir que, como C2 produz código mais otimizado e (em geral) maior por método, o segmento non-profiled deveria ser proporcionalmente maior. A JVM não faz essa distinção — a divisão é balanceada 50/50 porque, ao longo do ciclo de vida da compilação tiered, todo método passa primeiro pelo `profiled` (níveis 1-3) antes de eventualmente ir para `non-profiled` (nível 4), e código profiled tende a coexistir em maior volume durante o warm-up. Quando `-XX:-TieredCompilation` desativa a compilação em camadas, `SegmentedCodeCache` permanece `true` mas os tamanhos ergonômicos mudam — e `ReservedCodeCacheSize` cai para **48 MB** (`50.331.648 bytes`, medido), porque sem tiered não há necessidade do mesmo volume de código profiled transitório.

> **Específico de versão:** a arquitetura de três segmentos vale para JDK 9 e posteriores, incluindo 17, 21 e o baseline 25 — não houve mudança estrutural desde o JEP 197. O que muda entre versões são valores ergonômicos específicos (dependentes do número de CPUs detectado e de outras flags), não a divisão 50/50 em si.

### Por que segmentar o Code Cache

A motivação do JEP 197 é reduzir fragmentação e melhorar a localidade: antes da segmentação (JDK 8 e anteriores), código de vida curta (profiled, frequentemente recompilado e descartado) e código de vida longa (C2, estável) compartilhavam o mesmo heap contíguo, fragmentando-o e degradando a localidade de instruction cache do processador ao misturar código "quente estável" com código "efêmero". Separar os dois em heaps distintos mantém código C2 estável agrupado, e permite que o sweep do código profiled não perturbe essa região.

---

## 4. Funcionamento na JVM

### Metaspace: estrutura interna de alocação

```
Metaspace
│
├── VirtualSpaceList — lista de regiões reservadas do SO
│   └── VirtualSpace (ex.: 64 MB) — reservado via mmap
│       └── Chunks (1 KB a 4 MB) — unidade de alocação do VirtualSpace
│           └── Metachunks — alocados a um ClassLoaderData específico
│               └── Metadata de cada classe daquele loader
│
└── ClassLoaderData (um por ClassLoader vivo)
    ├── Lista de Metachunks alocados para este loader
    └── Ponteiro para a próxima posição livre no chunk atual
```

Quando um ClassLoader é coletado, todos os seus Metachunks retornam ao pool de chunks livres do processo — e, desde o JEP 387 (JDK 16+), a memória correspondente é devolvida ao sistema operacional com granularidade fina, em vez de ficar presa em blocos grandes subutilizados.

### Compressed Class Space: o segundo teto que ninguém lê até bater nele

O Metaspace se divide internamente em duas partes com regras distintas, e essa divisão já foi introduzida no Módulo 1.2.1 (Seção 11) como parte do mapa geral de memória da JVM. Aqui o foco é o mecanismo, não apenas a existência.

```
Metaspace = Compressed Class Space + Non-class space

Class space:      guarda as InstanceKlass. Reservado com teto FIXO de
                   1 GB por default (-XX:CompressedClassSpaceSize),
                   porque os ponteiros para Klass são comprimidos em
                   32 bits quando UseCompressedClassPointers=true.

Non-class space:   bytecode de métodos, constant pools, anotações.
                   Sem teto próprio — cresce até MaxMetaspaceSize
                   (ou até o limite de memória do processo, se
                   MaxMetaspaceSize não estiver definido).
```

> **Medido:** `CompressedClassSpaceSize = 1.073.741.824 bytes` exatos (1024 MB) — default confirmado via `PrintFlagsFinal` no baseline. `UseCompressedClassPointers = true` por default em toda JVM de 64 bits (`lp64_product`).

> **Insight:** `UseCompressedClassPointers` é **independente** de `UseCompressedOops`. `UseCompressedOops` desliga automaticamente quando o heap ultrapassa ~32 GB (a referência comprimida deixa de caber em 32 bits com o fator de escala usado para ponteiros de objeto). Testado no baseline: com `-Xmx40g`, `UseCompressedOops` vira `false` ergonomicamente, mas `UseCompressedClassPointers` **permanece `true`** — porque o class space é uma região *separada e de tamanho fixo* (1 GB), não escalona com o heap, e o esquema de compressão de ponteiros de classe não depende do tamanho do heap. Um erro de diagnóstico comum é assumir que desligar oops comprimidos também afeta ponteiros de classe; são dois mecanismos independentes, com dois flags independentes.

> **Armadilha:** aplicações que geram muitos proxies dinâmicos (CGLIB, ByteBuddy, Hibernate) ou muitas classes via reflection podem esgotar o **class space** — o teto de 1 GB — enquanto o Metaspace total (non-class space incluído) ainda parece folgado. O `OutOfMemoryError` resultante menciona explicitamente `Compressed class space`, e a correção correta é `-XX:CompressedClassSpaceSize`, não `-XX:MaxMetaspaceSize`. Aumentar `MaxMetaspaceSize` neste caso não tem efeito nenhum — é um teto diferente, controlado por uma flag diferente.

### Code Cache: o que acontece quando ele enche

O comportamento depende de `-XX:+UseCodeCacheFlushing` (`true` por default):

**Com flushing habilitado (default):** ao se aproximar do limite, o HotSpot entra em um regime de **pressão de código** — dispara ciclos de "unloading" que descompilam métodos considerados frios (baixa taxa de invocação recente) para liberar espaço para código novo. Isso não é uma falha binária; é um estado de **thrashing sustentado**: compilar, ficar sob pressão, descompilar código frio, compilar de novo o que voltou a ficar quente. O efeito observável é CPU elevada e latência mais alta e mais variável, sem nenhuma mensagem de erro.

> **Medido (verificação desta reescrita):** rodando uma carga sintética de 3.000 métodos distintos sob `-XX:ReservedCodeCacheSize=8m` (ambiente descrito na Seção 7), o log `-Xlog:codecache=info` mostrou ciclos repetidos como:
> ```
> [18.666s][info][codecache] Triggering threshold (4.756%) GC due to allocating 9.962% since last unloading (58.333% used -> 68.295% used)
> [18.671s][info][codecache] Allocation rate: 35023.406 KB/s, time to aggressive unloading: 0.041 s, ...
> ```
> O uso oscilou entre ~58% e ~80% de forma sustentada, sem nunca estabilizar — o padrão de thrashing descrito acima, medido ao vivo.

**Com flushing desabilitado** (`-XX:-UseCodeCacheFlushing`, incomum em produção mas usado em diagnóstico) **ou quando mesmo o flushing não consegue liberar espaço contíguo suficiente**, o compilador é **desligado permanentemente** para o restante da execução do processo:

```
CodeCache is full. Compiler has been disabled.
Try increasing the code cache size using -XX:ReservedCodeCacheSize=
```

A partir desse ponto, todo método que ainda não foi compilado (e qualquer método futuramente descompilado, se algum mecanismo o forçar) executa **exclusivamente no interpretador**, para sempre — não há recuperação sem reiniciar o processo.

> **Medido (verificação desta reescrita):** o mesmo experimento, agora com `-XX:-UseCodeCacheFlushing`, produziu a mensagem exata acima, seguida por:
> ```
> Compilation: disabled (not enough contiguous free space left), stopped_count=0, restarted_count=0
> ```
> Note o motivo textual entre parênteses — "not enough contiguous free space left" — que é o diagnóstico direto: mesmo com bytes livres somados, a fragmentação pode impedir uma alocação contígua suficiente (aprofundado no Módulo 2.4.3).

### Checkpoint 1

> **Checkpoint:** se o Code Cache está 100% `committed` mas `used` está em 60%, o JIT já parou de compilar? Por quê?

<details>
<summary>Resposta</summary>

Não necessariamente. `committed` é memória que o SO já alocou fisicamente para a região; `used` é quanto dela está de fato ocupado por código compilado. Ter `committed = size` e `used = 60%` só significa que a região inteira já foi reservada/comprometida — não diz nada sobre pressão de compilação. O que determina se o JIT vai parar é a relação entre `free` (o restante do `size` menos `used`) e a lógica de flushing/pressão interna do HotSpot, não uma leitura direta do percentual de `used`. É perfeitamente possível estar em 60% de uso e longe de qualquer pressão — ou estar em 60% e já em thrashing, se a taxa de alocação recente for alta o suficiente para dominar a métrica de pressão (como visto no log medido acima, que dispara em ~70-80% de uso, não em 100%).
</details>

### GraalVM: por que este módulo não se aplica ao native-image

O `STACK_FOCUS` deste curso inclui GraalVM. Vale uma nota de escopo: os conceitos de Metaspace e Code Cache **não têm o mesmo sentido** em uma imagem nativa gerada pelo GraalVM `native-image`. A compilação é **ahead-of-time**: não há JIT em runtime por default, então não existe um Code Cache que cresce dinamicamente sob pressão de compilação, nem um Metaspace populado por class loading em runtime — as classes alcançáveis são resolvidas e "congeladas" no momento do build. Os problemas deste módulo (ClassLoader leak, Code Cache saturado) simplesmente não existem na mesma forma em `native-image`; o runtime tem seu próprio modelo de heap, sem as regiões de metadados de classe e código JIT que dominam este módulo. Quando o GraalVM roda como JIT alternativo sobre a JVM HotSpot (modo JIT do Graal, não `native-image`), Metaspace e Code Cache voltam a existir com a mesma semântica geral descrita aqui.

---

## 5. Ferramentas e Instrumentação

### `jstat -gcmetacapacity`: série temporal de capacidade do Metaspace

```bash
jstat -gcmetacapacity <pid> 1000   # amostra a cada 1s
```

**Listing 2.2.2-1 — Saída real (Temurin 25.0.3, processo recém-iniciado)**

```
   MCMN       MCMX        MC       CCSMN     CCSMX     CCSC     YGC    FGC    FGCT     CGC    CGCT       GCT
       0.0  1048576.0        0.0       0.0 1048576.0       0.0      0     0     0.000     0     0.000     0.000
```

- `MCMN` / `MCMX`: capacidade mínima/máxima do Metaspace (non-class), em KB. `MCMX = 0.0` quando `MaxMetaspaceSize` não está definido normalmente aparece como um valor muito grande — aqui o processo de verificação usava um `-Xmx` pequeno; confira sempre contra `PrintFlagsFinal` se o número parecer baixo demais.
- `MC`: capacidade **committed** atual do Metaspace non-class, em KB — não é uso, é capacidade.
- `CCSMN` / `CCSMX` / **`CCSC`**: os mesmos três campos, para o **Compressed Class Space**. O nome real da coluna é **`CCSC`** — não `CCS`.

> **Armadilha:** `MC` e `CCSC` podem ler `0.0` nos primeiros instantes após o start, mesmo com `jcmd <pid> VM.metaspace` mostrando memória já comprometida (verificado: um processo recém-iniciado mostrava `committed 9792K` via `VM.metaspace` no mesmo instante em que `jstat -gcmetacapacity` reportava `MC = 0.0`). Os contadores de `jstat` para Metaspace são atualizados por eventos internos de contabilidade de GC, não em tempo real a cada alocação. Se `MC`/`CCSC` persistirem em zero por mais tempo do que o esperado, prefira `jcmd <pid> VM.metaspace` para uma leitura garantidamente atual.

### `jcmd Compiler.codecache`: o sinal mais direto de saúde do Code Cache

```bash
jcmd <pid> Compiler.codecache
```

**Listing 2.2.2-2 — Saída real, JVM saudável (Temurin 25.0.3, processo ocioso após startup)**

```
CodeHeap 'non-profiled nmethods': size=119168Kb used=436Kb max_used=436Kb free=118731Kb
 bounds [0x00000190430e0000, 0x0000019043350000, 0x000001904a540000]
CodeHeap 'profiled nmethods': size=119168Kb used=2190Kb max_used=2190Kb free=116978Kb
 bounds [0x000001903b530000, 0x000001903b7a0000, 0x0000019042990000]
CodeHeap 'non-nmethods': size=7488Kb used=2470Kb max_used=3083Kb free=5017Kb
 bounds [0x0000019042990000, 0x0000019042ca0000, 0x00000190430e0000]
CodeCache: size=245824Kb, used=5096Kb, max_used=5709Kb, free=240726Kb
 total_blobs=2042, nmethods=1575, adapters=368, full_count=0
Compilation: enabled, stopped_count=0, restarted_count=0
```

Lendo linha a linha: os três `CodeHeap` aparecem **antes** do total consolidado `CodeCache:` — não depois. `full_count=0` conta quantas vezes o Code Cache já ficou cheio desde o start (um contador cumulativo útil em monitoramento contínuo). A última linha, **`Compilation:`**, é o sinal mais direto de todos: `enabled` significa que o JIT está funcionando normalmente; quando ele muda para `disabled`, é a evidência conclusiva de que o compilador parou.

**Listing 2.2.2-3 — Saída real, Code Cache esgotado (`-XX:ReservedCodeCacheSize=8m -XX:-UseCodeCacheFlushing`)**

```
CodeCache: size=8192Kb used=8137Kb max_used=8187Kb free=55Kb
 bounds [0x000001cb77e40000, 0x000001cb78640000, 0x000001cb78640000]
 total_blobs=6803, nmethods=6385, adapters=322, full_count=1
Compilation: disabled (not enough contiguous free space left), stopped_count=0, restarted_count=0
```

Note que, com `ReservedCodeCacheSize` muito pequeno, os três `CodeHeap`s nomeados **não aparecem separadamente** — só a linha `CodeCache:` consolidada.

> **Insight:** isso não é uma omissão do comando. Confirmado via `PrintFlagsFinal`: com `-XX:ReservedCodeCacheSize=8m`, a própria JVM desliga `SegmentedCodeCache` ergonomicamente (`SegmentedCodeCache = false {product} {default}`, contra `true` no tamanho default). Abaixo de um certo teto, três segmentos seriam pequenos demais para serem úteis individualmente, e o HotSpot volta a um único heap unificado — um detalhe verificável e surpreendente na primeira vez que se reduz `ReservedCodeCacheSize` para diagnosticar algo em ambiente de teste.

### `jcmd VM.native_memory`: a visão completa, com Metaspace e Code Cache lado a lado

```bash
java -XX:NativeMemoryTracking=summary -jar app.jar   # overhead ~5-10% de CPU, precisa estar habilitado desde o start
jcmd <pid> VM.native_memory summary
```

**Listing 2.2.2-4 — Saída real (formato nativo, não achatado), trecho relevante**

```
-                     Class (reserved=1048774KB, committed=1478KB)
                            (classes #2890)
                            (  instance classes #2583, array classes #307)
                            (malloc=198KB tag=Class #4912) (peak=199KB #4918)
                            (mmap: reserved=1048576KB, committed=1280KB, at peak)
                            (  Metadata:   )
                            (    reserved=65536KB, committed=8512KB)
                            (    used=8409KB)
                            (    waste=103KB =1.21%)
                            (  Class space:)
                            (    reserved=1048576KB, committed=1280KB)
                            (    used=1155KB)
                            (    waste=125KB =9.77%)

-                      Code (reserved=249016KB, committed=9404KB)
                            (malloc=1207KB tag=Code #7935) (peak=1207KB #7936)
                            (mmap: reserved=247808KB, committed=8196KB, at peak)

-        Shared class space (reserved=16384KB, committed=14144KB, readonly=0KB)
                            (mmap: reserved=16384KB, committed=14144KB, peak=14400KB)
```

A saída real é **aninhada**, não uma lista achatada de categorias: a categoria `Class` contém as subseções `Metadata:` (non-class Metaspace) e `Class space:` (o Compressed Class Space), cada uma com seu próprio `reserved`/`committed`/`used`/`waste`. A categoria `Code` é onde vive o Code Cache. E `Shared class space`, ao final, é a contribuição do CDS/AppCDS — classes vindas do arquivo compartilhado (Módulo 1.2.2), que **reduzem** a pressão sobre o Metaspace non-class porque não precisam ser parseadas e materializadas do zero.

> **Armadilha:** o campo `waste` dentro de `Class space:` (aqui, 9,77%) mede fragmentação interna dos chunks do class space — espaço comprometido mas não utilizável para a próxima alocação. Em aplicações que geram muitas classes pequenas (proxies, lambdas, hidden classes), esse percentual tende a subir; é um sinal cedo de que o **class space**, não o Metaspace non-class, é o teto que vai ser atingido primeiro.

### `jcmd VM.metaspace`: detalhe de chunks e espaço virtual

```bash
jcmd <pid> VM.metaspace
```

Produz um relatório mais granular que `VM.native_memory`, com contagem de `chunks`, capacidade, `committed`, `used`, `free` e `waste` separados para `Non-Class`, `Class` e o total `Both` — além do detalhe de `Virtual space` (quanto foi de fato reservado do SO) e das `Chunk freelists` (chunks livres disponíveis para reuso sem nova alocação do SO). É o comando certo quando `VM.native_memory` não estiver habilitado (NMT tem overhead e é comum estar desligado em produção) ou quando a pergunta é especificamente sobre fragmentação de chunks.

### `jcmd VM.classloaders` e `VM.classloader_stats`: contagem por loader

```bash
jcmd <pid> VM.classloader_stats     # tabela: loader, parent, classes, ChunkSz, BlockSz
jcmd <pid> VM.classloaders          # hierarquia em árvore
```

O sinal de ClassLoader leak é **múltiplas linhas do mesmo tipo de loader** em `VM.classloader_stats`, com contagens de classe semelhantes — um padrão desenvolvido em detalhe no Módulo 1.2.2, Seção 5, e que se aplica sem alteração aqui.

### JFR: eventos verificados contra o `metadata.xml` do baseline

Toda afirmação sobre nome de evento JFR neste módulo foi conferida contra `jfr metadata` rodado no baseline — não citada de memória (a Lista de Caça ao Folclore, item 19, existe exatamente porque nomes de evento plausíveis e inexistentes são um erro recorrente em material gerado).

```bash
jcmd <pid> JFR.start settings=profile duration=300s filename=metaspace-cc.jfr
jfr print --events jdk.ClassLoadingStatistics,jdk.MetaspaceSummary,jdk.CodeCacheStatistics metaspace-cc.jfr
```

**Tabela 2.2.2-3 — Eventos JFR relevantes (confirmados via `jfr metadata`, JDK 25)**

| Evento | Tipo | Campos-chave | Uso |
|---|---|---|---|
| `jdk.ClassLoad` / `jdk.ClassUnload` | Pontual | classe, loader | Ver carregamento/descarregamento individual (volume alto — use com filtro) |
| `jdk.ClassLoadingStatistics` | Periódico | `loadedClassCount`, `unloadedClassCount` | Série temporal agregada — a forma mais barata de ver "o total de classes só cresce" |
| `jdk.ClassLoaderStatistics` | Periódico | `classLoader`, `parentClassLoader` | Estatística por loader — cruza com o padrão de leak da Seção 1.2.2 |
| `jdk.MetaspaceSummary` | Periódico | uso e capacidade agregados, por `gcId` | A série temporal mais direta para "Metaspace está crescendo sem limite" |
| `jdk.MetaspaceAllocationFailure` | Pontual | **`stackTrace`**, `classLoader` | Dispara quando uma alocação de Metaspace falha — o `stackTrace` aponta exatamente para o código que estava carregando a classe que faltou espaço |
| `jdk.MetaspaceOOM` | Pontual | `stackTrace`, `classLoader` | Dispara no `OutOfMemoryError: Metaspace` propriamente dito — mais específico que `MetaspaceAllocationFailure` |
| `jdk.CodeCacheFull` | Pontual | `codeBlobType`, `eventThread` | Dispara **uma vez**, quando um segmento específico do Code Cache esgota — efeito permanente na sessão |
| `jdk.CodeCacheStatistics` | Periódico | uso por `codeBlobType` | Série temporal de ocupação de cada `CodeHeap` |
| `jdk.CodeCacheConfiguration` | Único (no start) | tamanhos configurados | Confirma os tamanhos ergonômicos reais sem precisar de `PrintFlagsFinal` |
| `jdk.Compilation` | Pontual (por compilação) | método, nível, duração | Taxa de compilação — útil para correlacionar picos de CPU com atividade do JIT |

> **Correção de folclore (item 19 da Camada 12):** o módulo original desta reescrita citava `jdk.MetaspaceAllocationFailure` e `jdk.CodeCacheFull` corretamente, mas sem verificação explícita. Ambos existem e foram confirmados aqui. O evento que **não existe em nenhuma versão do JDK** é `jdk.ThreadBlocking` — não citado neste módulo, mas vale o alerta: todo nome de evento neste curso é conferido contra `jfr metadata` antes de ser citado, exatamente por esse tipo de risco.

---

## 6. Metodologia Prática

### Dimensionando `MaxMetaspaceSize`

1. Rode a aplicação em staging **sem** `MaxMetaspaceSize`, com carga representativa por 30-60 minutos.
2. Meça o Metaspace no steady-state com `jcmd <pid> VM.metaspace` (campo `committed` da seção `Both`) ou o evento periódico `jdk.MetaspaceSummary`.
3. Configure `MaxMetaspaceSize = steady_state × 1.5` como ponto de partida — a margem cobre variação normal de carga, não vazamento.
4. Valide repetindo a mesma medição sob a mesma carga: se o Metaspace platôs no valor esperado, o dimensionamento está correto. Se continuar crescendo, o problema é um leak, não um sizing insuficiente — voltar ao Módulo 1.2.2 para o diagnóstico.

> **Armadilha:** em containers, **nunca** deixe `MaxMetaspaceSize` sem valor. Sem limite, um ClassLoader leak consome memória do container até o kernel disparar o OOM killer — sem `OutOfMemoryError` da JVM, sem heap dump, sem stack trace. Configurar o limite não elimina o leak; converte uma falha silenciosa (`OOMKilled`, processo simplesmente desaparece) em uma falha diagnosticável (`OutOfMemoryError: Metaspace`, com stack trace e a possibilidade de gerar heap dump automático via `-XX:+HeapDumpOnOutOfMemoryError`). O mesmo princípio já apareceu no Módulo 1.2.1 para o heap — aqui ele se repete porque o mecanismo do kernel é o mesmo, independente de qual região da JVM causou a pressão.

**Tabela 2.2.2-4 — Flags de Metaspace (OpenJDK 25, confirmadas via `PrintFlagsFinal`)**

| Flag | Default medido | Descrição |
|---|---|---|
| `-XX:MetaspaceSize` | 22.020.096 bytes (≈ 21,0 MB) | Limiar inicial que dispara a primeira coleta orientada a Metaspace — não é um limite de tamanho |
| `-XX:MaxMetaspaceSize` | `18446744073709551615` (`SIZE_MAX`) — **sem limite** | Teto máximo; sempre definir explicitamente fora de desenvolvimento local |
| `-XX:MinMetaspaceFreeRatio` | 40 | % mínimo livre após uma coleta de Metaspace, abaixo do qual o Metaspace se expande |
| `-XX:MaxMetaspaceFreeRatio` | 70 | % máximo livre acima do qual o Metaspace pode encolher |
| `-XX:MinMetaspaceExpansion` | 327.680 bytes (320 KB) | Incremento **mínimo** por expansão |
| `-XX:MaxMetaspaceExpansion` | 5.439.488 bytes (≈ 5,19 MB) | Incremento **máximo** por expansão |
| `-XX:CompressedClassSpaceSize` | 1.073.741.824 bytes (1024 MB) | Teto do Compressed Class Space (Seção 4) |

> **Correção de flag inventada:** versões anteriores deste material citavam `-XX:MetaspaceExpansionSize=5MB` como uma única flag de incremento. **Essa flag não existe.** Confirmado por execução real: `java -XX:MetaspaceExpansionSize=5m -version` produz `Unrecognized VM option 'MetaspaceExpansionSize=5m'. Did you mean 'MinMetaspaceExpansion=<value>'?`. As flags reais são duas — `MinMetaspaceExpansion` e `MaxMetaspaceExpansion` —, ambas na tabela acima com seus defaults medidos.

### Dimensionando `ReservedCodeCacheSize`

**Tabela 2.2.2-5 — Flags de Code Cache (OpenJDK 25, confirmadas via `PrintFlagsFinal`)**

| Flag | Default medido (Tiered Compilation ativo) | Descrição |
|---|---|---|
| `-XX:ReservedCodeCacheSize` | 251.723.776 bytes (≈ 240,06 MB; 245.824 KB via `jcmd`) | Tamanho total reservado, somando os três `CodeHeap`s. Sem tiered (`-XX:-TieredCompilation`): **48 MB** (50.331.648 bytes), medido |
| `-XX:InitialCodeCacheSize` | 2.555.904 bytes (≈ 2,44 MB) | Tamanho inicial comprometido |
| `-XX:CodeCacheExpansionSize` | 65.536 bytes (64 KB) | Incremento por expansão |
| `-XX:+UseCodeCacheFlushing` | `true` | Descompila código frio sob pressão, antes de desabilitar o compilador |
| `-XX:CodeCacheMinimumUseSpace` | *(ver nota abaixo)* | Espaço mínimo de uso antes de acionar flushing agressivo |

> **Correção de flag inventada:** citações anteriores a `-XX:CodeCacheMinimumFreeSpace=500KB` estão erradas — essa flag **não existe**. Confirmado: `java -XX:CodeCacheMinimumFreeSpace=500k -version` retorna `Unrecognized VM option... Did you mean 'CodeCacheMinimumUseSpace=<value>'?`. O nome real é **`CodeCacheMinimumUseSpace`** — mas há uma nuance adicional que a correção óbvia (só trocar o nome) perderia: essa flag é `develop`, não `product`. Testado: `java -XX:CodeCacheMinimumUseSpace=500k -version` retorna `Error: VM option 'CodeCacheMinimumUseSpace' is develop and is available only in debug version of VM`. **Ela não é ajustável em builds de produção do HotSpot** — só existe em builds de debug do próprio OpenJDK, usados por quem desenvolve a JVM, não por quem a opera. Para efeito prático de tuning em produção, essa flag não está disponível; o controle real de sizing continua sendo `ReservedCodeCacheSize`.

**Regra prática de sizing** (ordem de grandeza, não fórmula):

- Aplicações pequenas, poucas dependências: 64-128 MB costuma bastar.
- Aplicações Spring Boot/Quarkus típicas: o default do baseline (~240 MB, com tiered) geralmente é suficiente.
- Aplicações grandes, muitas classes, muita geração dinâmica (proxies, SQL/expressões compiladas em runtime): considerar 256-512 MB, **validado por medição**, não por regra de bolo.

```bash
jcmd <pid> Compiler.codecache | grep "Compilation:"
# "Compilation: enabled" → saudável
# "Compilation: disabled" → já esgotado, ação imediata necessária

jcmd <pid> Compiler.codecache | grep "CodeCache:"
# se used/size > 80% de forma sustentada (não um pico isolado): investigar antes de aumentar cegamente
```

### Checkpoint 2

> **Checkpoint:** por que aumentar `ReservedCodeCacheSize` não resolve, se a causa raiz é geração excessiva de classes por um motor de scripts (Groovy, Janino) ou biblioteca de proxies?

<details>
<summary>Resposta</summary>

Aumentar o Code Cache (ou o Metaspace) adia o sintoma, mas não ataca a causa: se cada script/proxy gerado é uma classe nova e um método novo que eventualmente esquenta o suficiente para compilar, o consumo de Code Cache e Metaspace continua crescendo proporcionalmente ao volume de geração dinâmica — só leva mais tempo para bater no novo teto, maior. O fix estrutural é reduzir a geração: cachear expressões/scripts compilados (reutilizar a mesma classe para a mesma expressão, em vez de gerar uma nova a cada execução), ou usar uma estratégia que não gere uma classe Java por instância de script. Isso é exatamente o padrão do caso da Seção 8.1 — aumentar `ReservedCodeCacheSize` fez o sintoma sumir temporariamente; a correção definitiva veio de cachear expressões compiladas, atacando a taxa de geração, não o teto.
</details>

---

## 7. Hands-on / Laboratório

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    javac direto (sem build tool obrigatório para este lab)
CPU:      2 núcleos são suficientes
RAM:      mínimo 2 GB disponíveis
Tempo:    Lab A ~30 min, Lab B ~30 min
```

### Lab A — ClassLoader leak com Metaspace medido

**Objetivo:** provocar e diagnosticar um ClassLoader leak, distinguindo o modo "com leak" do modo "sem leak" pela mesma medição.

**Listing 2.2.2-5 — `ClassLoaderLeak.java`**

```java
import java.net.URL;
import java.net.URLClassLoader;
import java.util.HashMap;
import java.util.Map;

public class ClassLoaderLeak {

    // O leak: cache sem eviction, com referência forte a cada ClassLoader.
    static final Map<String, ClassLoader> CACHE = new HashMap<>();

    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        System.out.println("Execute em outro terminal: jstat -gcmetacapacity <pid> 2000");

        URL[] urls = { ClassLoaderLeak.class.getProtectionDomain()
                           .getCodeSource().getLocation() };

        for (int i = 0; i < 3000; i++) {
            String key = "config-" + i;

            URLClassLoader cl = new URLClassLoader(urls, null);
            try {
                cl.loadClass("ClassLoaderLeak");   // força metadados no Metaspace
            } catch (Exception e) {
                throw new IllegalStateException("classe base não encontrada no classpath do lab", e);
            }

            CACHE.put(key, cl);   // referência forte — nunca será GC'd

            if (i % 100 == 0) {
                System.out.printf("Iteração %d — ClassLoaders em cache: %d%n", i, CACHE.size());
                Thread.sleep(200);
            }
        }

        System.out.println("Pressione ENTER para limpar o cache e observar a liberação...");
        System.in.read();
        CACHE.clear();
        System.gc();
        Thread.sleep(5000);
        System.out.println("Após clear + GC — confira o Metaspace novamente.");
    }
}
```

```bash
javac ClassLoaderLeak.java
java -XX:NativeMemoryTracking=summary -Xmx256m -XX:MaxMetaspaceSize=256m ClassLoaderLeak

# Em outro terminal:
jstat -gcmetacapacity <pid> 2000
jcmd <pid> VM.classloader_stats | grep -c URLClassLoader
```

**Critérios de sucesso:**

1. `VM.classloader_stats` mostra a contagem de `URLClassLoader` subindo em direção a 3000 enquanto o loop roda.
2. `jstat -gcmetacapacity` mostra `MC`/`CCSC` crescendo de forma monotônica durante a geração (se os valores lerem `0.0` no início, aguarde — ver Armadilha da Seção 5).
3. Após `ENTER` (clear + `System.gc()`), a contagem de `URLClassLoader` cai e o Metaspace para de crescer — a demonstração de que a liberação depende de alcançabilidade, não de uma chamada explícita.

> **Armadilha:** `System.gc()` é uma sugestão, não uma garantia — se a contagem não cair de imediato, repita a chamada ou aumente o tempo de espera. O comportamento a observar é a **diferença de tendência** entre antes e depois do clear, não um número exato.

### Lab B — Code Cache: reproduzindo e medindo o esgotamento

**Objetivo:** esgotar deliberadamente o Code Cache com um `ReservedCodeCacheSize` pequeno, observar as duas formas de falha (thrashing com flushing habilitado; desabilitação definitiva com flushing desligado), e medir o impacto no tempo de execução.

**Setup — gerar 3.000 classes compiláveis.** Cada classe tem um método com um loop numérico simples, suficiente para acionar compilação C1/C2 sob invocação repetida.

```bash
mkdir -p ccachelab/src && cd ccachelab/src
for i in $(seq -w 0 2999); do
cat > "C$i.java" << EOF
public class C$i {
    public static long run(long x) {
        long s = x;
        for (int i = 0; i < 400; i++) {
            s += (i * x) ^ (s << 2);
            s -= (s >>> 3);
        }
        return s;
    }
}
EOF
done
ls *.java > ../sources.txt
```

**Listing 2.2.2-6 — `Driver.java`: invoca as 3.000 classes repetidamente**

```java
import java.lang.reflect.Method;

public class Driver {
    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        int n = 3000;
        Method[] methods = new Method[n];
        for (int i = 0; i < n; i++) {
            Class<?> c = Class.forName(String.format("C%04d", i));
            methods[i] = c.getMethod("run", long.class);
        }
        long acc = 0;
        long start = System.nanoTime();
        for (int pass = 0; pass < 400; pass++) {
            for (int i = 0; i < n; i++) {
                acc += (long) methods[i].invoke(null, (long) (i + pass));
            }
        }
        System.out.println("done acc=" + acc + " totalMs=" +
            (System.nanoTime() - start) / 1_000_000);
    }
}
```

```bash
javac -d ../out @../sources.txt ../Driver.java   # ajuste o caminho de Driver.java conforme onde foi salvo
cd ..

# 1) Baseline — ReservedCodeCacheSize default
java -cp out Driver

# 2) Cache pequeno, flushing HABILITADO (default) — observa thrashing
java -XX:ReservedCodeCacheSize=8m -Xlog:codecache=info -cp out Driver

# 3) Cache pequeno, flushing DESABILITADO — observa desabilitação definitiva
java -XX:ReservedCodeCacheSize=8m -XX:-UseCodeCacheFlushing -cp out Driver
```

> **Medido (verificação desta reescrita, ambiente: Windows, Temurin 25.0.3, execução única — reproduza no `AMBIENTE_LAB` padrão do curso para seus próprios números):**
>
> | Configuração | Tempo total (mesma carga: 3.000 métodos × 400 passes) | Razão vs. baseline |
> |---|---|---|
> | Baseline (`ReservedCodeCacheSize` default, ≈240 MB) | 2.864 ms | 1,0× |
> | 8 MB, flushing habilitado (thrashing) | 4.905 ms | ≈1,71× |
> | 8 MB, flushing desabilitado (desabilitação definitiva) | 5.236 ms | ≈1,83× |
>
> Os números absolutos variam com hardware, SO e ruído de execução única — **execute pelo menos 5 repetições e reporte mediana** ao reproduzir este lab (Módulo 1.1.2). O que deve se repetir qualitativamente é a **ordem**: baseline mais rápido que thrashing, thrashing mais rápido ou comparável ao hard-disable, ambos os cenários de cache pequeno claramente mais lentos que o baseline.

**Critérios de sucesso:**

1. A execução (2) produz linhas `[...][info][codecache] Triggering threshold (...) GC due to allocating...` repetidas no log — o padrão de thrashing.
2. A execução (3) produz, no stderr, exatamente:
   ```
   CodeCache is full. Compiler has been disabled.
   Try increasing the code cache size using -XX:ReservedCodeCacheSize=
   ```
   seguido por `Compilation: disabled (not enough contiguous free space left), ...` quando consultado via `jcmd <pid> Compiler.codecache` antes do processo terminar.
3. O tempo total da execução (3) e/ou (2) é mensuravelmente maior que o da execução (1) — a evidência quantitativa do custo de rodar no interpretador.

> **Insight:** repare que `jcmd <pid> Compiler.codecache`, quando rodado durante a execução (2) ou (3), mostra **um único bloco `CodeCache:`**, sem os três `CodeHeap`s nomeados separadamente — porque `SegmentedCodeCache` se desliga ergonomicamente com `ReservedCodeCacheSize=8m` (Seção 5). É um comportamento real, não um artefato do lab.

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.**

### O relatório semanal que enchia o Code Cache toda terça

**Sintoma:** um serviço de análise de dados ficava progressivamente lento a partir das 14h toda terça-feira. Às 18h estava praticamente inutilizável. Restart manual às 20h resolvia até a terça seguinte.

**Hipótese inicial:** a equipe suspeitou de GC — pausas longas explicariam degradação gradual. Os logs de GC não mostravam nada fora do padrão.

**Medição:**

```
CodeCache: size=245760Kb used=238412Kb max_used=238973Kb free=7348Kb
Compilation: enabled, stopped_count=0, restarted_count=0
```

Code Cache em `238412/245760 ≈ 96,99%`. `Compilation` ainda `enabled`, mas à beira do limite — o serviço estava na fase de thrashing sustentado, não ainda em desabilitação total.

**Causa raiz:** o serviço processava centenas de queries SQL analíticas às terças (relatório semanal), compiladas em runtime via Janino. Cada query distinta gerava uma nova classe Java com aproximadamente dez métodos, todos candidatos a compilação JIT assim que executados repetidamente dentro da mesma query.

**Solução:** duas ações, nessa ordem de prioridade. Primeiro, aumentar `ReservedCodeCacheSize` de ~240 MB para 512 MB — mitigação imediata, sintomática. Segundo (a correção estrutural, conforme o Checkpoint 2 desta seção 6), introduzir um cache de expressões SQL já compiladas, para que a mesma query executada repetidas vezes ao longo do dia reutilize a mesma classe em vez de gerar uma nova a cada execução.

**Impacto medido:** após a segunda correção, o número de classes geradas por dia de processamento caiu para uma fração do valor anterior, e o Code Cache estabilizou bem abaixo de 50% de uso mesmo nos picos de terça.

**Lição metodológica:** aumentar o teto sem atacar a taxa de geração teria adiado o mesmo incidente para um volume de carga futuro maior — o padrão geral do Checkpoint 2.

### O ClassLoader leak escondido atrás de um `ThreadLocal`

**Sintoma:** um serviço de integração que carregava plugins em runtime (cada plugin com seu próprio `ClassLoader`) apresentava crescimento constante de Metaspace — cerca de 300 MB por dia — mesmo sem novos plugins sendo instalados, apenas reloads periódicos de configuração.

**Hipótese inicial:** vazamento no cache de plugins em si — a equipe revisou o registro de plugins e não achou referências óbvias retidas após um reload.

**Medição:** heap dump analisado no Eclipse MAT mostrou 150+ instâncias vivas de `URLClassLoader`, cada uma retendo aproximadamente 2 MB de classes no Metaspace — consistente com `150 × 2 MB ≈ 300 MB`, o valor observado de crescimento diário.

**Causa raiz:** "Shortest path to GC root" revelou a cadeia `ThreadLocal → Thread (de um pool reutilizável) → CustomPlugin → ClassLoader`. Threads de um `ThreadPoolExecutor` sobrevivem indefinidamente entre tasks; um `ThreadLocal` não limpo ao final do processamento mantinha uma referência a um objeto do plugin recém-recarregado, e esse objeto mantinha vivo o `ClassLoader` inteiro do plugin anterior.

**Solução:** limpar explicitamente o `ThreadLocal` em `finally`, ao final de cada unidade de processamento:

```java
try {
    CTX.set(currentPluginContext);
    process();
} finally {
    CTX.remove();   // sem isto, a thread do pool retém o loader indefinidamente
}
```

**Impacto medido:** o Metaspace estabilizou em um valor constante após a correção, sem crescimento sustentado ao longo de múltiplos ciclos de reload.

**Lição metodológica:** o padrão "objeto de vida longa (thread de pool) retendo objeto de vida curta (ClassLoader de plugin)" é o mesmo já descrito no Módulo 1.2.2 para drivers JDBC registrados em `DriverManager` — a direção da referência, de componente duradouro para componente descartável, é o que torna esses leaks difíceis de achar por inspeção de código do lado "certo".

---

## 9. Anti-patterns

### Anti-pattern 1 — `MaxMetaspaceSize` copiado de outra aplicação

Configurar `MaxMetaspaceSize=64m` "porque funcionou em outro serviço" em uma aplicação Spring Boot típica (dezenas de milhares de classes) produz `OutOfMemoryError: Metaspace` já no startup. O valor correto depende do número real de classes carregadas pela aplicação específica — meça (Seção 6), não copie.

### Anti-pattern 2 — Não monitorar Code Cache em produção

Code Cache sob pressão não gera exceção, não falha health check, não aparece em log de aplicação. Sem monitoramento ativo (`Compiler.codecache`, ou os eventos JFR `jdk.CodeCacheStatistics`/`jdk.CodeCacheFull` em coleta contínua), o thrashing pode se sustentar por horas antes de alguém notar — e quando notado, geralmente é atribuído erroneamente a "aumento de carga" ou a "vazamento de heap".

```
Métricas mínimas de dashboard:
  code_cache_used_bytes{codeheap="profiled|non-profiled|non-nmethods"}
  code_cache_used_ratio = used / size
  alerta se ratio > 0.80 sustentado (não pico isolado)
```

### Anti-pattern 3 — Confundir `reserved` com `committed`, e ambos com `used`

- **Reserved:** espaço de endereços virtuais reservado — não ocupa RAM física até ser tocado.
- **Committed:** memória de fato comprometida com o SO — o que conta para `ulimit` e para o OOM killer do cgroup.
- **Used:** fração do `committed` de fato ocupada por dados/código.

`jcmd VM.native_memory` e `VM.metaspace` mostram os três separadamente. Dimensionar limites de container olhando `reserved` superestima o risco; olhar `used` sem considerar `committed` subestima o RSS real do processo.

### Anti-pattern 4 — `System.gc()` como estratégia de liberação de ClassLoader

```java
// INEFICAZ isoladamente: força um ciclo, mas não garante que o ClassLoader
// vire lixo se ainda houver uma referência forte a qualquer classe/instância dele
System.gc();

// CORRETO: remover a referência primeiro
cache.remove(key);
// o GC coleta o ClassLoader na próxima oportunidade em que ele estiver
// genuinamente inalcançável
```

### Anti-pattern 5 — Prescrever uma flag `develop` como se fosse ajustável em produção

`-XX:CodeCacheMinimumUseSpace` é um flag `develop`, disponível apenas em builds de debug do OpenJDK (Seção 6). Uma equipe que tenta configurá-lo em produção recebe `Error: VM option '...' is develop and is available only in debug version of VM` e a JVM não sobe — um modo de falha barulhento, mas que já causou incidentes de deploy quando a flag foi copiada de material desatualizado sem verificação prévia contra `PrintFlagsFinal` ou uma tentativa real de start.

### Anti-pattern 6 — Aumentar `ReservedCodeCacheSize` sem investigar a causa da geração de código

Como no caso da Seção 8.1: aumentar o teto resolve o sintoma imediato, mas se a causa é geração dinâmica de classes sem cache (scripts, expressões, proxies recriados desnecessariamente), o mesmo teto maior será atingido, mais tarde, sob mais carga. Trate o aumento de `ReservedCodeCacheSize` como mitigação, e a redução da taxa de geração como a correção.

---

## 10. Checklist Operacional

### Antes de investigar

- [ ] Confirmar que o heap está saudável (se estiver, a hipótese se desloca para Metaspace/Code Cache/outra memória nativa)
- [ ] Identificar se o sintoma é "crash com mensagem" (`OutOfMemoryError`) ou "degradação silenciosa" (aponta para Code Cache ou `OOMKilled`)
- [ ] Confirmar se `MaxMetaspaceSize` e `ReservedCodeCacheSize` estão configurados explicitamente

### Durante a observação

- [ ] `jcmd <pid> VM.metaspace` e `jcmd <pid> Compiler.codecache` capturados **antes** de qualquer mudança de configuração
- [ ] Verificar especificamente a linha `Compilation:` — `enabled` vs `disabled` decide o rumo da investigação
- [ ] Se a mensagem do OOM menciona `Compressed class space`, a flag a ajustar é `CompressedClassSpaceSize`, não `MaxMetaspaceSize`
- [ ] `jcmd <pid> VM.classloader_stats` para contagem de loaders por tipo, se a suspeita for ClassLoader leak

### Ao medir

- [ ] Repetir a mesma medição ao longo do tempo (série temporal), não uma amostra única — crescimento monotônico é o sinal, não o valor absoluto em um instante
- [ ] Usar `jdk.MetaspaceSummary`/`jdk.CodeCacheStatistics` (JFR) para coleta contínua de baixo overhead, em vez de amostragem manual repetida
- [ ] Ao suspeitar de leak, tirar heap dump e usar "shortest path to GC root", excluindo referências fracas/soft

### Ao validar a correção

- [ ] Repetir a **mesma** medição do início da investigação sob a **mesma** carga
- [ ] Confirmar que o crescimento parou (Metaspace) ou que `Compilation: enabled` se manteve estável sob carga sustentada (Code Cache)
- [ ] Se a correção foi aumentar um teto (`MaxMetaspaceSize`/`ReservedCodeCacheSize`), registrar explicitamente que isso é mitigação, não correção, quando a causa raiz for geração excessiva de código/classes

---

## 11. Deep Dive

### Por que `CodeCacheMinimumUseSpace` é `develop`-only — e o que isso implica

A maioria das flags de tuning do HotSpot são `product` — disponíveis em qualquer build, incluindo os binários que qualquer JDK público distribui. Flags marcadas `develop` só existem em builds de **debug** do próprio OpenJDK, compilados por quem trabalha no runtime, com asserts adicionais e sem várias otimizações de release. `CodeCacheMinimumUseSpace` cair nessa categoria significa que o parâmetro que controla quando o flushing agressivo começa a atuar **não é ajustável por quem opera a JVM em produção** — só é inspecionável/ajustável por quem constrói o próprio OpenJDK a partir do source em modo debug. Para efeitos de tuning de produção, a lição prática é: o controle disponível é indireto, via `ReservedCodeCacheSize` (aumentar o teto total) e `UseCodeCacheFlushing` (ligar/desligar o mecanismo), não via o limiar interno específico.

### A relação entre CDS/AppCDS e a pressão sobre o Metaspace

A linha `Shared class space` na saída de `VM.native_memory` (Seção 5) não é decorativa: classes carregadas a partir de um arquivo CDS (Módulo 1.2.2) não precisam ser parseadas e verificadas do zero, e sua representação materializada consome uma fração do espaço que consumiriam se carregadas normalmente. Em aplicações com AppCDS ou o AOT cache do Projeto Leyden configurados, uma parte do que apareceria como pressão sobre o Metaspace non-class e o class space é, em vez disso, mapeada por `mmap` a partir do arquivo compartilhado — reduzindo tanto o tempo de carregamento quanto (secundariamente) a pressão de alocação nova sobre o Metaspace comprometido pelo processo.

### `UseCompressedClassPointers` é sempre `true` em builds de 64 bits — até quando não é

Confirmado por medição: `UseCompressedClassPointers` permanece `true` mesmo com heaps que excedem o ponto em que `UseCompressedOops` desliga (~32 GB). A única forma comum de vê-lo `false` na prática é combinação explícita com `-XX:-UseCompressedClassPointers` (raro, e sem benefício conhecido para workloads típicos) ou em plataformas de 32 bits (fora do escopo deste curso, que assume `lp64_product`). Isso significa que, na prática, todo processo HotSpot 64-bit do baseline reserva os mesmos 1024 MB de class space, quer o heap seja de 512 MB ou de 64 GB — o dimensionamento do heap não influencia esse teto.

### O que `full_count` em `Compiler.codecache` realmente conta

O campo `full_count` na linha consolidada `CodeCache:` é um contador cumulativo de quantas vezes, desde o início do processo, algum segmento do Code Cache atingiu a condição de "cheio" e disparou uma ação de gerenciamento (flush agressivo ou desabilitação). Um processo saudável de longa duração deve manter `full_count=0` indefinidamente; qualquer incremento é, por definição, um evento que merece investigação — mesmo que o flushing tenha, na sequência, recuperado espaço e a aplicação pareça ter "se recuperado sozinha". A recuperação por flushing não é gratuita: ela envolve descompilar e potencialmente recompilar código, com o custo de CPU correspondente.

---

## 12. Exercícios

### Básico

**B1 — Onde mora o quê**

Classifique cada item como pertencente ao heap, ao Metaspace (e a qual parte: class space ou non-class), ou ao Code Cache: (a) o bytecode do método `main`; (b) uma instância de `ArrayList`; (c) o código de máquina C2 gerado para um hot loop; (d) a `InstanceKlass` de `java.lang.String`; (e) a constant pool de uma classe carregada.

**B2 — Lendo `Compiler.codecache`**

Dado `CodeCache: size=245824Kb, used=238412Kb, ... Compilation: enabled, stopped_count=0`, essa JVM já desabilitou o JIT? Que ação você tomaria a seguir, e com qual comando confirmaria a tendência (não apenas o instante atual)?

**B3 — `MaxMetaspaceSize` em container**

Por que definir `-XX:MaxMetaspaceSize` explicitamente em um container **não evita** um ClassLoader leak, mas ainda assim é considerado uma boa prática obrigatória? O que exatamente muda com e sem a flag, do ponto de vista de diagnóstico?

---

### Intermediário

**I1 — Diagnóstico com Groovy**

Um serviço tem `MaxMetaspaceSize=128m`. Após 2 dias em produção, crasha com `OutOfMemoryError: Metaspace`. O heap dump mostra 200 instâncias de `groovy.lang.GroovyClassLoader`. Descreva o processo de confirmação (ferramentas e o que cada uma revela) e a correção.

**I2 — Compressed class space vs Metaspace total**

Uma aplicação recebe `OutOfMemoryError: Metaspace` mencionando explicitamente `Compressed class space` no texto da exceção, mas `jcmd VM.native_memory` mostra o Metaspace total (`Class`, `reserved`) com folga em relação a `MaxMetaspaceSize`. Explique por que aumentar `MaxMetaspaceSize` não resolveria, e qual é a correção certa.

**I3 — Code Cache: thrashing vs. desabilitação**

Execute o Lab B (Seção 7) nas três configurações. Compare os logs de `-Xlog:codecache=info` das execuções (2) e (3). Que diferença qualitativa você observa no padrão de mensagens entre "thrashing sustentado" e "desabilitação definitiva"? Que consequência prática essa diferença tem para decidir se um restart é urgente?

---

### Avançado

**A1 — Projetando descarga segura de plugins**

Um sistema de plugins carrega código de usuário dinamicamente, um `ClassLoader` por plugin. É preciso garantir que, ao "desinstalar" um plugin, toda a sua memória (Metaspace e heap) seja liberada. Descreva: (a) como detectar referências que impedem a coleta; (b) os padrões comuns de leak em frameworks (pelo menos três); (c) como validar automaticamente, em teste de integração, que o leak foi resolvido.

**A2 — Sizing sob incerteza**

Você herda um serviço sem `MaxMetaspaceSize` nem `ReservedCodeCacheSize` configurados, rodando em um container com 2 GiB de limite e `-Xmx=1200m`. Não há acesso a staging com carga representativa. Descreva uma estratégia seno-and-adjust segura para produção: como introduzir os limites sem arriscar um `OutOfMemoryError` prematuro, e como validar ao longo de dias reais de tráfego.

**A3 — Code Cache e Compressed Class Space sob GraalVM Native Image**

Uma equipe migra um serviço para `native-image` do GraalVM esperando eliminar os incidentes de Code Cache full descritos neste módulo. Explique por que essa expectativa está parcialmente correta e parcialmente equivocada — que classe de problemas desaparece, e que classe de problema (ainda que com outro nome) pode persistir no runtime de uma imagem nativa.

---

<details>
<summary>Gabarito comentado</summary>

**B1:** (a) bytecode do `main` → Metaspace, non-class space. (b) instância de `ArrayList` → heap. (c) código de máquina C2 → Code Cache (segmento non-profiled nmethods). (d) `InstanceKlass` de `String` → Metaspace, **class space** (é uma estrutura `Klass`). (e) constant pool → Metaspace, non-class space.

**B2:** Não — `Compilation: enabled` diz explicitamente que o JIT segue ativo, mesmo com `used/size ≈ 97%`. A ação correta é tratar isso como sinal de alerta (thrashing iminente ou já em curso, não confirmado só por esse instante) e acompanhar a **tendência**: rodar `Compiler.codecache` novamente após alguns minutos, ou consultar `jdk.CodeCacheStatistics` via JFR para ver se o `used` está subindo, estável ou já oscilando (padrão de thrashing, Seção 4). Um único instante em 97% não distingue "prestes a estabilizar" de "prestes a desabilitar" — só a série temporal distingue.

**B3:** O leak em si não é evitado — a causa (referência forte a um ClassLoader) continua existindo com ou sem o limite. O que muda é o **modo de falha**: sem `MaxMetaspaceSize`, o Metaspace cresce até o limite do container inteiro, e o kernel mata o processo com `OOMKilled`, sem nenhuma mensagem da JVM, sem stack trace, sem heap dump — o processo "só desaparece". Com o limite definido, a JVM lança `OutOfMemoryError: Metaspace`, imprime stack trace, e pode gerar heap dump automaticamente com `-XX:+HeapDumpOnOutOfMemoryError` — transformando uma falha silenciosa em uma diagnosticável. É uma flag de diagnóstico, não de contenção.

**I1:** Confirmação: (1) `jcmd VM.classloader_stats` mostrando 200 instâncias de `GroovyClassLoader` como linhas separadas do mesmo `Type`, com contagens de classes consistentes entre elas — o padrão de leak, não coincidência. (2) Heap dump + Eclipse MAT → "Path to GC Roots", excluindo referências fracas/soft, para cada `GroovyClassLoader` suspeito — revela a estrutura (cache, coleção, `ThreadLocal`) que retém a referência. Correção: `WeakReference<GroovyClassLoader>` ou cache com eviction (ex.: Caffeine com `expireAfterAccess`), fechando o ClassLoader (se `Closeable`) no `removalListener`.

**I2:** O Metaspace total ter folga não é contraditório: o `OutOfMemoryError` está reportando o esgotamento de uma sub-região específica — o **class space**, teto fixo de 1 GB via `CompressedClassSpaceSize`, independente de `MaxMetaspaceSize`. Uma aplicação que gera muitas classes pequenas (cada uma contribuindo pouco para o non-class space, mas uma `InstanceKlass` inteira para o class space) pode esgotar esse teto de 1 GB com o Metaspace non-class ainda folgado. Aumentar `MaxMetaspaceSize` não afeta o class space; a correção é aumentar `-XX:CompressedClassSpaceSize` (ao custo de perder parte da compressão de ponteiro se ultrapassar o limite em que a compressão deixa de ser possível) ou, preferencialmente, reduzir a taxa de geração de classes novas.

**I3:** No thrashing (execução 2), o log mostra ciclos repetidos de `Triggering threshold (...) GC due to allocating...` intercalados com `used` oscilando dentro de uma faixa (ex.: 58%-80%), sem nunca cravar 100% nem produzir a mensagem de desabilitação — o sistema está gastando CPU extra em ciclos de descompilação/recompilação, mas o compilador continua `enabled`. Na desabilitação definitiva (execução 3), aparece uma vez só a mensagem `CodeCache is full. Compiler has been disabled.`, seguida por `Compilation: disabled` permanente pelo resto da execução do processo. A consequência prática: no cenário de thrashing, o sistema está degradado mas **ainda compilando código novo quando há espaço** — não há urgência de restart imediato, mas há uma janela decrescente até a situação piorar. No cenário de desabilitação, não há recuperação possível sem restart — todo código futuro roda interpretado para sempre, e a urgência é imediata.

**A1:** (a) Detecção: tirar heap dump após "desinstalar" o plugin, localizar as instâncias do `ClassLoader` do plugin no MAT, e rodar "Path to GC Roots" excluindo referências fracas/soft — o caminho resultante é exatamente a lista de referências a remover. (b) Padrões comuns: `ThreadLocal` em thread de pool reutilizável (a thread sobrevive ao plugin); registro em objeto de escopo global sem desregistro simétrico (listener em event bus, shutdown hook, driver JDBC via `DriverManager`); static fields em classes de vida longa apontando de volta para objetos do plugin (inverte a direção esperada do leak). (c) Validação automatizada: manter uma `WeakReference` para o `ClassLoader` do plugin no momento da "desinstalação"; após remover todas as referências conhecidas e forçar `System.gc()` algumas vezes, verificar `weakRef.get() == null`. Se permanecer não-nulo após múltiplas tentativas, o teste falha e aponta o leak antes que chegue a produção.

**A2:** Estratégia segura, em passos: (1) Ativar `NativeMemoryTracking=summary` e observar `Class`/`Code` por pelo menos alguns dias de tráfego real de produção, sem ainda impor limites — apenas medindo. (2) A partir do `committed` observado no platô (não no pico transitório de startup), definir `MaxMetaspaceSize` e `ReservedCodeCacheSize` com margem de 50-100% acima do platô medido — suficiente para absorver variação de carga sem ficar tão folgado a ponto de não proteger o container. (3) Verificar que a soma de heap (`-Xmx`) + Metaspace + Code Cache + stacks + overhead nativo estimado fica com folga confortável (ordem de 20-25%) abaixo do limite do container de 2 GiB — não coladas nele. (4) Após aplicar os limites, continuar monitorando por mais alguns dias: se `OutOfMemoryError: Metaspace` ou `Compilation: disabled` aparecerem, os limites foram subdimensionados para o steady-state real e precisam subir — o objetivo aqui é diagnosticabilidade, não um valor perfeito na primeira tentativa.

**A3:** Correta: no `native-image`, não há JIT em runtime por default, então a classe de incidente "Code Cache esgotou e o compilador foi desabilitado" simplesmente não existe — não há um Code Cache que cresce sob pressão de compilação porque a compilação já aconteceu ahead-of-time, no build. Equivocada: a expectativa de que "elimina os problemas deste módulo" por completo. O runtime de uma imagem nativa ainda tem seus próprios limites de memória e suas próprias formas de esgotamento (heap da imagem, metadados internos do runtime do GraalVM), e problemas de dimensionamento de memória não desaparecem — apenas mudam de forma e de ferramentas de diagnóstico. A lição geral é: trocar de runtime elimina uma classe específica de mecanismo de falha, não a necessidade de entender o orçamento de memória do novo runtime.

</details>

---

## 13. Resumo Executivo

- **Metaspace guarda metadados de classe; Code Cache guarda código de máquina compilado.** Nenhum dos dois é gerenciado pelo GC do heap, e nenhuma métrica de "heap usage" os revela — daí a dificuldade de diagnóstico quando um dos dois é a causa raiz.
- **`-XX:MaxMetaspaceSize` é `SIZE_MAX` por default — sem limite.** Sempre defini-lo explicitamente converte um `OOMKilled` silencioso do kernel em um `OutOfMemoryError: Metaspace` diagnosticável, com stack trace e heap dump possível.
- **O Compressed Class Space é um teto separado, fixo em 1 GB por default (`-XX:CompressedClassSpaceSize`), independente do Metaspace total.** Um `OutOfMemoryError` mencionando `Compressed class space` não se resolve aumentando `MaxMetaspaceSize`.
- **A divisão do Code Cache entre `profiled` e `non-profiled` é 50%/50% exata** com Tiered Compilation ativo (default) — confirmado por medição, não 1/3-2/3.
- **`-XX:MetaspaceExpansionSize` e `-XX:CodeCacheMinimumFreeSpace` não existem.** Os nomes reais são `-XX:MinMetaspaceExpansion`/`-XX:MaxMetaspaceExpansion` e `-XX:CodeCacheMinimumUseSpace` — sendo que este último é uma flag `develop`, indisponível em builds de produção.
- **Code Cache cheio tem dois modos de falha distintos:** com `UseCodeCacheFlushing=true` (default), um regime de thrashing sustentado (compilar-descompilar-recompilar, CPU elevada, sem erro); sem flushing efetivo, a desabilitação definitiva do compilador, com a mensagem `CodeCache is full. Compiler has been disabled.` — sem recuperação sem restart.
- **`jcmd <pid> Compiler.codecache` já traz o diagnóstico mais direto na linha `Compilation: enabled/disabled`.** Não existe o diagnostic command `VM.compilation status` — é `Compiler.codecache`, `Compiler.codelist`, `Compiler.memory` e afins.
- **Com `ReservedCodeCacheSize` muito pequeno, a JVM desliga `SegmentedCodeCache` ergonomicamente**, voltando a um único heap consolidado — um comportamento verificável, não documentado com destaque.
- **O diagnóstico de ClassLoader leak é sempre o mesmo, desde o Módulo 1.2.2:** confirmar crescimento com `VM.classloader_stats`, achar o retentor com heap dump e "Path to GC Roots", corrigir, e validar repetindo a mesma medição.

---

## 14. Próximo Módulo

### Conexão com o Módulo 2.2.3

Este módulo tratou de **onde** o runtime guarda metadados de classe e código compilado, e do que acontece quando esses espaços se esgotam. O **Módulo 2.2.3 — Safepoints: Anatomia, Bias e Como Minimizar STW Oculto** muda o foco para **quando** a JVM precisa parar todas as threads de aplicação — e mostra que a mesma infraestrutura que aloca e desaloca Metaspace (coleta de ClassLoader) e gerencia o Code Cache (desotimização, recompilação) depende de levar o processo inteiro a um safepoint para operar com segurança.

### O que você aprenderá

- Por que operações como descarregamento de classe, desotimização de método e até `System.gc()` exigem um safepoint — um ponto em que todas as threads Java param simultaneamente.
- Como medir o tempo até o safepoint (time-to-safepoint) e por que ele pode dominar a latência de cauda mesmo quando os logs de GC parecem saudáveis.
- Os mecanismos de polling do interpretador e do código compilado, e por que threads "rodando" demoram mais para parar do que threads já bloqueadas.

### Evolução de conhecimento

**Tabela 2.2.2-6 — De Metaspace/Code Cache a Safepoints**

| Conceito em 2.2.2 | Como evolui em 2.2.3 |
|---|---|
| ClassLoader coletado exige que nada mais o alcance | A própria coleta do ClassLoader é uma operação de safepoint — todas as threads param para ela ocorrer com segurança |
| Code Cache sob pressão dispara descompilação de métodos frios | Descompilar um método em uso por uma thread exige levar essa thread a um safepoint primeiro |
| `Compilation: disabled` é um estado permanente e silencioso | Um `RevokeBias`/desotimização mal diagnosticado é um estado *transitório* e igualmente silencioso nos logs de GC |
| Medição via `jcmd`/JFR, pontual ou periódica | Medição via `-Xlog:safepoint` e eventos `jdk.SafepointBegin`/`SafepointEnd`, no nível de cada pausa individual |

A continuidade conceitual: em ambos os módulos, uma operação que parece "instantânea" do ponto de vista da aplicação (carregar uma classe, compilar um método, coletar um ClassLoader) tem um custo de coordenação entre todas as threads que só se torna visível quando alguém mede na granularidade certa.

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| JEP 122 — "Remove the Permanent Generation" | JEP | A motivação original da criação do Metaspace e o que se perdeu/ganhou na troca do PermGen. |
| JEP 387 — "Elastic Metaspace" | JEP | O mecanismo de chunks granulares que permite devolução agressiva de memória ao SO desde o JDK 16. |
| JEP 197 — "Segmented Code Cache" | JEP | A motivação de dividir o Code Cache em três `CodeHeap`s e o problema de fragmentação/localidade que resolve. |
| Native Memory Tracking — OpenJDK Wiki (`wiki.openjdk.org/display/HotSpot/Native+Memory+Tracking`) | Docs | Referência completa das categorias de NMT e como interpretar a saída aninhada real. |
| Aleksey Shipilëv — "JVM Anatomy Quark #12: Native Memory Tracking" (shipilev.net) | Blog | Leitura de consumo de memória por categoria, incluindo como CDS afeta as tabelas internas de símbolos — complementa a seção de NMT deste módulo. |
| OpenJDK source — `metaspace/metaspaceArena.cpp`, `code/codeCache.cpp` | Código | A implementação real dos Metachunks e da lógica de flushing do Code Cache, para quem quer ir além do comportamento observável. |
| Módulo 1.2.2 — Class Loading | Módulo do curso | Pré-requisito direto: a regra `{ClassLoader, nome binário}` e o mecanismo de descarregamento em grupo, sobre os quais este módulo constrói o sizing e o diagnóstico. |

---

## Changelog da Reescrita

Este módulo foi integralmente reescrito a partir de um veredito de auditoria **"PRECISA REESCRITA"**. Lista do que mudou, por quê, e com qual severidade original (Camada 12):

- **🔴 Flags inventadas removidas.** `-XX:MetaspaceExpansionSize` e `-XX:CodeCacheMinimumFreeSpace` não existem — confirmado por execução real contra a JVM (`Unrecognized VM option`). Substituídas por `-XX:MinMetaspaceExpansion`/`-XX:MaxMetaspaceExpansion` e `-XX:CodeCacheMinimumUseSpace`, com seus defaults medidos e, no caso da última, a descoberta adicional de que é uma flag `develop`-only, não ajustável em produção.
- **🔴 Comando `jcmd` inventado removido.** `jcmd <pid> VM.compilation status` não é um diagnostic command válido (`Unknown diagnostic command`, confirmado). Substituído pela orientação de usar `Compiler.codecache`, cuja linha `Compilation:` já é o sinal direto necessário.
- **🔴 Split Profiled/Non-profiled corrigido de "1/3–2/3" para 50%/50% exato**, medido via `PrintFlagsFinal` e confirmado por soma exata com `ReservedCodeCacheSize`. A tabela original contradizia inclusive o próprio exemplo do módulo antigo, duas seções depois.
- **🔴 Baseline rebaselinado de JDK 21 para JDK 25** em todo o documento, com todos os valores numéricos reconferidos contra Temurin 25.0.3 (não herdados de versões anteriores por suposição).
- **🔴 "Hello World ~2.000 classes" corrigido para 438 classes**, medido reproduzindo exatamente o comando citado (`javac` + `java -Xlog:class+load` + `wc -l`) — rotulado como "seu ambiente pode variar" na tabela correspondente.
- **🔴 Três casos "reais" sem citação, relabelados como "caso composto para fins didáticos, baseado em padrões recorrentes"** (Seções 1, 8.1 e 8.2), conforme o Protocolo de Veracidade — nenhum tinha fonte pública verificável.
- **🔴 Estrutura migrada de 11 seções para as 14 seções mandatórias** da Camada 6, incluindo as quatro seções antes inteiramente ausentes: Checklist Operacional, Deep Dive, Resumo Executivo e Próximo Módulo.
- **🔴 Referências não verificáveis removidas.** "Jon Masamitsu — Java's Metaspace (Oracle Blog, 2015)" e "Kirk Pepperdine — Memory Leaks in ClassLoaders (JFokus 2016)" não foram localizadas por busca; substituídas por fontes primárias confirmadas (JEPs, OpenJDK Wiki, Shipilëv).
- **🟡 Exemplos de `jcmd Compiler.codecache` e `VM.native_memory` substituídos por saídas reais capturadas** em Temurin 25.0.3 — formato aninhado correto para NMT, ordem correta dos `CodeHeap`s e presença da linha `Compilation:` no exemplo de Code Cache.
- **🟡 Coluna `CCS` corrigida para `CCSC`** no exemplo de `jstat -gcmetacapacity`, com o achado adicional (verificado ao vivo) de que `MC`/`CCSC` podem ler `0.0` nos primeiros instantes mesmo com memória já comprometida — documentado como armadilha.
- **🟡 `ReservedCodeCacheSize` "240-256 MB" substituído pelo valor exato medido** (≈240,06 MB) e pela variação real sem tiered compilation (48 MB), ambos medidos.
- **🟡 Lacuna de Code Cache no laboratório corrigida.** O módulo original tinha lab apenas para Metaspace/ClassLoader leak; foi adicionado o Lab B completo (Seção 7), com geração de 3.000 classes compiláveis, `-XX:ReservedCodeCacheSize=8m`, reprodução real da mensagem `CodeCache is full. Compiler has been disabled.` e medição comparativa de impacto (baseline vs. thrashing vs. desabilitação), com números de uma execução de verificação real, rotulados como tal.
- **🟡 Compressed Class Space promovido a subseção própria** (Seção 4), com o default medido (1024 MB), sua independência de `UseCompressedOops` (verificada com `-Xmx40g`), e o `OutOfMemoryError` específico que produz.
- **🟢 Callouts com emoji removidos**, substituídos pelo padrão sem emoji da Camada 9 (`Armadilha`, `Insight`, `Medido`, `Fonte primária`, `Específico de versão`).
- **🟢 Método morto `generateClass()` removido do lab de ClassLoader leak** — o placeholder nunca era chamado e descrevia um comportamento ("carrega de um JAR externo") que o código não implementava.
- **🟢 Reordenação estrutural:** Hands-on/Laboratório agora precede Casos Reais e Anti-patterns, conforme a ordem do template (antes vinha depois).
- **Adicionados, não presentes na versão anterior:** bloco de Objetivos de Aprendizagem; dois checkpoints intermediários com resposta em `<details>`; nota de escopo sobre GraalVM `native-image`; tabela de eventos JFR verificados contra `jfr metadata` (incluindo `jdk.MetaspaceOOM` e `jdk.MetaspaceSummary`, não citados na versão anterior); exercícios em três níveis (Básico/Intermediário/Avançado) com gabarito comentado completo.
