# Módulo 1.7.2 — Hardware Awareness: CPU Caches, NUMA e False Sharing

> **Pré-requisitos:** [Módulo 1.7.1 — Linux e OS para JVM], [Módulo 1.5.1 — JMM Foundations], [Módulo 1.2.1 — Mapa da JVM]
> **Tempo estimado:** 4–5 horas
> **Pilar:** 7 — Plataforma, OS & Hardware
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot) em x86-64. Diferenças em aarch64 são sinalizadas — e neste módulo elas importam mais do que de costume.

---

## 1. Contexto e Motivação

### Qual problema isso resolve

> **Caso composto para fins didáticos, baseado em padrões recorrentes.**

Um time refatorou a classe de métricas de um serviço de processamento de eventos. A mudança foi trivial: dois contadores novos, `errorCount` e `retryCount`, ao lado dos dois que já existiam. Nenhuma lógica alterada, nenhum lock novo, revisão aprovada em minutos.

O throughput caiu por um fator próximo de quatro. E, ao aumentar o número de threads de trabalho de quatro para oito, caiu mais — o oposto do que qualquer modelo de paralelismo previa.

Não havia bug de concorrência: os contadores eram independentes, cada thread escrevia no seu. Não havia lock. O flame graph de CPU mostrava o tempo concentrado em uma instrução de incremento que deveria custar um punhado de ciclos.

A causa era física. Os quatro contadores ficaram dentro dos mesmos 64 bytes de memória, e 64 bytes é a unidade indivisível com que o hardware opera. Cada escrita de cada thread invalidava a cópia da linha nos outros núcleos, e cada núcleo tinha de buscá-la de volta antes de conseguir escrever de novo.

O ponto do módulo: **abaixo da JVM existe uma camada que não conhece objetos, campos nem threads — só linhas de 64 bytes e um protocolo de coerência.** Quando o seu layout de dados briga com essa camada, o custo não aparece em nenhuma métrica de GC, de lock ou de I/O. Aparece como uma instrução simples que ficou cem vezes mais cara.

### A hierarquia, com números

**Tabela 1.7.2-1 — Latência por nível (ordem de grandeza; ciclos calculados a 4 GHz, onde 1 ciclo = 0,25 ns)**

| Origem do dado | Latência típica | Ciclos a 4 GHz |
|---|---|---|
| Registrador | — | 0 |
| L1 de dados (32–64 KB, por núcleo) | ~1 ns | ~4 |
| L2 (256 KB–2 MB, por núcleo) | ~4 ns | ~16 |
| L3 / LLC (8–64 MB, compartilhada) | ~20–40 ns | ~80–160 |
| DRAM local | ~80–100 ns | ~320–400 |
| DRAM remota (outro socket NUMA) | ~150–300 ns | ~600–1200 |

> **Armadilha:** a coluna de ciclos precisa ser **calculada** a partir da frequência, nunca copiada de outra tabela. Boa parte do material publicado traz colunas incoerentes entre si — porque foram montadas para frequências diferentes e depois misturadas. Refaça a conta para o seu hardware: `ciclos = latência_ns × frequência_GHz`. E note que os valores absolutos variam bastante por geração; o que é estável é a **razão** entre os níveis, que é o que sustenta as decisões de layout.

### Sintomas comuns

- Throughput que escala até duas ou três threads e depois **degrada** ao adicionar mais.
- Uma operação atômica simples com latência muito acima do custo teórico.
- `perf stat` com taxa alta de `LLC-load-misses` sem que o working set justifique.
- Flame graph de CPU concentrado em instruções triviais — o tempo está no *stall*, não na lógica.
- Latência inconsistente entre requisições em servidor multi-socket, com p99 muito distante da p50.
- Uma refatoração sem alteração de lógica que muda o desempenho de forma desproporcional.

---

## 2. Fundamentos Conceituais

### Linha de cache

A unidade mínima de transferência entre todos os níveis da hierarquia. Ler um único byte carrega a linha inteira; escrever um único byte marca a linha inteira como modificada. **Não existe acesso a byte individual na hierarquia de cache.**

O tamanho é **64 bytes** em x86-64 (Intel e AMD, todas as gerações relevantes). Em aarch64 varia: Graviton e a maioria dos servidores usam 64 bytes; **Apple Silicon usa 128 bytes**; POWER usa 128. Como o valor determina toda a aritmética de padding deste módulo, verifique em vez de assumir:

```bash
# Linux
cat /sys/devices/system/cpu/cpu0/cache/index0/coherency_line_size
# macOS
sysctl hw.cachelinesize
```

### Protocolo MESI

Cada linha, em cada cache de cada núcleo, está em um de quatro estados:

- **M (Modified):** este núcleo tem a única cópia válida e a modificou. A memória está desatualizada.
- **E (Exclusive):** este núcleo tem a única cópia, idêntica à memória.
- **S (Shared):** vários núcleos têm cópia; todas concordam.
- **I (Invalid):** a cópia local está obsoleta e não pode ser usada.

A transição que importa: **qualquer escrita leva a linha para M no núcleo que escreveu e para I em todos os outros que a tinham.** O protocolo opera sobre a linha inteira e não sabe distinguir quais bytes dentro dela cada núcleo usa.

### False sharing

Duas ou mais threads modificam variáveis **logicamente independentes** que residem na **mesma linha física**. O MESI invalida a linha inteira a cada escrita, e cada thread precisa readquiri-la antes da próxima. O custo de cada operação salta do L1 para o tráfego de coerência entre núcleos.

*Falso* porque não há dado compartilhado. *Sharing* porque as threads compartilham, sem saber, os mesmos 64 bytes.

**True sharing** é o contraste: várias threads acessam a **mesma** variável. Também há invalidação, mas ela é semanticamente necessária — existe contenção real, e a solução é algorítmica, não de layout.

> **Insight:** a distinção é o que decide a correção. False sharing se resolve **movendo os dados** — padding, separação em objetos distintos, um array por thread. True sharing não se resolve com padding nenhum: exige reduzir a frequência de acesso ao dado compartilhado (agregação local, `LongAdder`, particionamento) ou aceitar o custo. Aplicar padding a um caso de true sharing gasta memória e não muda nada, e é um erro comum de quem aprendeu só metade do conceito.

### NUMA

Em servidores multi-socket, cada socket tem memória local, acessada rapidamente, e acessa a memória dos outros sockets por uma interconexão (UPI na Intel, Infinity Fabric na AMD) com latência maior e banda menor. "Não-uniforme" é isso: a latência depende de **onde o dado está fisicamente**, não do que ele é.

### Prefetcher

Hardware que antecipa acessos. Detecta padrões regulares — sequência com passo constante — e carrega as linhas seguintes antes que sejam pedidas. Acesso sequencial a arrays primitivos é o caso ideal. Acesso por ponteiro (listas encadeadas, árvores, arrays de objetos) é o caso em que ele não tem como funcionar: o endereço seguinte só é conhecido depois que o atual chegou.

### Cache-friendly e cache-hostile

- **Amigável:** varredura sequencial, arrays de primitivos, objetos pequenos, dados quentes agrupados.
- **Hostil:** perseguição de ponteiros, boxing, arrays de objetos espalhados no heap, dados quentes e frios misturados na mesma estrutura.

---

## 3. Base Teórica

### Latência efetiva de memória

Modelando a hierarquia como uma cascata de tentativas:

```
T = h₁·t₁
  + (1−h₁)·h₂·t₂
  + (1−h₁)(1−h₂)·h₃·t₃
  + (1−h₁)(1−h₂)(1−h₃)·t_RAM

hₙ = taxa de acerto NO NÍVEL n, dado que os anteriores erraram
tₙ = latência do nível n
```

**Caso A — working set cabe na L3:** `h₁ = 0,90`, `h₂ = 0,90`, `h₃ = 0,95`

```
Pesos:  L1 = 0,90
        L2 = 0,10 × 0,90            = 0,090
        L3 = 0,10 × 0,10 × 0,95     = 0,0095
        RAM= 0,10 × 0,10 × 0,05     = 0,0005     (soma = 1,000 ✓)

T = 0,90×1 + 0,090×4 + 0,0095×30 + 0,0005×90 ≈ 0,90 + 0,36 + 0,29 + 0,05 ≈ 1,60 ns
```

**Caso B — working set excede a LLC:** o mesmo `h₁` e `h₂`, mas `h₃` cai para 0,20

```
Pesos:  L1 = 0,90
        L2 = 0,090
        L3 = 0,10 × 0,10 × 0,20     = 0,002
        RAM= 0,10 × 0,10 × 0,80     = 0,008      (soma = 1,000 ✓)

T = 0,90 + 0,36 + 0,06 + 0,72 ≈ 2,04 ns
```

A queda de acerto no nível mais caro domina o resultado, e é por isso que o tamanho do working set é uma das grandezas mais importantes de engenharia de performance. **Confira sempre que os pesos somam 1** — modelos hierárquicos aplicados de forma descuidada produzem pesos que somam mais que 100%, e um número plausível pelo motivo errado.

> **Armadilha:** o modelo é **serial** e por isso superestima. Processadores modernos têm *memory-level parallelism*: dezenas de faltas de cache ficam pendentes ao mesmo tempo, e suas latências se sobrepõem em vez de somar. Em código com boa taxa de acesso independente, a latência efetiva observada pode ser uma fração do que a fórmula prevê. Use o modelo para entender **qual nível domina**, não para prever tempo absoluto — para isso, meça.

### O custo do false sharing

O ciclo, por operação, quando duas threads em núcleos distintos escrevem na mesma linha:

```
1. Núcleo A escreve  → linha vai para M em A, I em B
2. Núcleo B escreve  → B pede a linha; A a cede (write-back ou transferência
                       direta entre caches); linha vai para M em B, I em A
3. Repete indefinidamente — "ping-pong" de linha de cache
```

O custo de cada transferência é o de uma ida à L3 compartilhada (dezenas de ns) ou, entre sockets, o da interconexão (mais de 100 ns). Comparado ao ~1 ns de um acerto em L1, isso coloca a degradação **na faixa de uma a duas ordens de grandeza por operação**, e a degradação cresce com o número de núcleos disputando a linha.

Não adote um multiplicador fixo: ele depende de topologia, de frequência e do padrão de escrita. O número que vale é o que o laboratório da Seção 7 vai lhe dar, na sua máquina.

### Passo de acesso e prefetcher

```
Linha de cache = 64 bytes
long[]  → 8 bytes por elemento → 8 elementos por linha
int[]   → 4 bytes por elemento → 16 elementos por linha

Varredura sequencial de long[]:
  for (int i = 0; i < a.length; i++) s += a[i];
  → passo de 8 bytes; uma falta a cada 8 elementos; o prefetcher cobre o resto

Varredura por coluna de int[M][N] (Java é row-major):
  a[0][j], a[1][j], ...
  → passo de N×4 bytes
  → com N = 1000: passo de 4000 bytes = 62,5 linhas por acesso
  → uma linha inteira carregada por elemento útil: ~94% da banda desperdiçada
```

### NUMA: latência e banda

```
Local:  ~80–100 ns
Remoto: ~150–300 ns     → fator ~2–3×

Se metade dos acessos de uma thread for remota:
  T = 0,5 × 90 + 0,5 × 220 = 155 ns   contra 90 ns local → ~1,7×

Banda: cada socket tem seus próprios canais de memória.
       O acesso remoto compete pela interconexão, cuja banda é
       tipicamente uma fração da banda local agregada.
```

A matriz de distâncias reportada por `numactl --hardware` (tipicamente `10` local e `21` remoto) é uma razão relativa declarada pelo firmware, não uma latência em nanossegundos — útil para descobrir a topologia, inútil como número absoluto.

---

## 4. Funcionamento na JVM

### Layout de objeto no HotSpot

Um objeto tem cabeçalho seguido dos campos. Com *compressed class pointers* ativos (default em heaps abaixo de 32 GB), o cabeçalho tem **12 bytes**: 8 de mark word e 4 de ponteiro de classe.

O algoritmo de layout do HotSpot desde o **JDK 15** (JDK-8237767, *field layout computation overhaul*) agrupa campos por tamanho decrescente e **preenche os buracos de alinhamento com campos menores**. Cada tipo é alinhado ao seu tamanho: `long` e `double` em fronteiras de 8 bytes, `int` e `float` em 4, `short` em 2.

> **Específico de versão:** a flag `-XX:+CompactFields`, que aparece em material mais antigo como responsável por esse comportamento, foi **deprecada no JDK 14, obsoletada no 15 e expirada no 16** — ela não existe no baseline. A flag de compatibilidade `-XX:-UseEmptySlotsInSupers`, que restaurava o layout pré-15, foi **removida no JDK 23**. Não há nada a ligar ou desligar: o layout do JDK 15+ é o único.

```
class Counter {
    volatile long value;
    int id;
    boolean active;
}

Layout real (JOL, cabeçalho de 12 bytes):
  OFF  SZ      TIPO   CAMPO
    0   8             (mark word)
    8   4             (class pointer, comprimido)
   12   4       int   id          ← preenche o buraco de alinhamento
   16   8      long   value       ← alinhado a 8: NÃO cabe no offset 12
   24   1   boolean   active
   25   7             (padding até o alinhamento do objeto)
  Instance size: 32 bytes
```

> **Armadilha:** o erro mais comum ao raciocinar sobre layout é supor que o primeiro campo começa no offset 12 seja qual for o tipo. Um `long` **não pode** ficar no offset 12 — ele é alinhado a 8 bytes e vai para o 16. O buraco de 12 a 15 é preenchido por um campo de 4 bytes, se houver um; senão fica vazio. Errar isso desloca todos os offsets seguintes e leva a conclusões erradas sobre quais campos dividem a mesma linha. **Não calcule offsets de cabeça: rode o JOL.**

### Compact Object Headers — product no JDK 25

> **Específico de versão (JDK 25):** o **JEP 519** promoveu *Compact Object Headers* a recurso de produto (era experimental no 24, via JEP 450). Com `-XX:+UseCompactObjectHeaders`, o cabeçalho passa de 12 para **8 bytes**. A flag está **desligada por default** no JDK 25.

O efeito sobre este módulo é direto, e vale mais que a economia de memória: **mudam todos os offsets, e com eles quantos campos cabem na primeira linha de cache.**

```
class EventStats { volatile long p0..p7; }    // 8 contadores

Cabeçalho de 12 bytes (default no 25):
  0–7 mark | 8–11 klass | 12–15 vazio | p0=16 p1=24 p2=32 p3=40 p4=48 p5=56 | p6=64 p7=72
  Instance size: 80 bytes
  → linha 0 (bytes 0–63): p0, p1, p2, p3, p4, p5   →  SEIS contadores em conflito
  → linha 1 (bytes 64–127): p6, p7

Com -XX:+UseCompactObjectHeaders (8 bytes):
  0–7 header | p0=8 p1=16 p2=24 p3=32 p4=40 p5=48 p6=56 | p7=64
  Instance size: 72 bytes
  → linha 0: p0 a p6                              →  SETE contadores em conflito
  → linha 1: p7
```

O cabeçalho compacto melhora densidade e footprint — e, neste caso específico, **piora** o false sharing, por empacotar mais campos quentes na mesma linha. É um bom lembrete de que otimizações de memória e de coerência puxam em direções diferentes, e que a resposta é medir os dois cenários.

```bash
java -XX:+UseCompactObjectHeaders -cp ... org.openjdk.jol.Main internals lab.EventStats
```

### Um limite honesto: o objeto não está alinhado à linha de cache

O alinhamento default de objetos é de **8 bytes** (`-XX:ObjectAlignmentInBytes=8`), não 64. Isso significa que um objeto pode começar em qualquer múltiplo de 8, e portanto o "byte 0 do objeto" quase nunca coincide com o "byte 0 de uma linha de cache". Dois campos com offsets 56 e 64 **provavelmente** estão em linhas diferentes, mas não há garantia.

> **Armadilha:** e há um segundo limite, mais fundamental: **o GC move objetos.** Qualquer raciocínio baseado em endereço absoluto — alinhamento à linha, distância entre dois objetos, aliasing de conjunto de cache — é desfeito na primeira coleta que compacta. Em Java, a única mitigação estável é o padding **dentro** do objeto, porque ele acompanha o objeto quando ele se move. Separar dois objetos "por endereço" não é uma técnica disponível.

### `@Contended`

A anotação `jdk.internal.vm.annotation.@Contended` instrui a JVM a inserir padding ao redor do campo ou grupo anotado. A largura é controlada por `-XX:ContendedPaddingWidth`, **default 128 bytes**.

> **Insight:** 128 e não 64 — e a razão não é que exista L1 com linhas de 128 bytes em x86. É o **prefetcher de linha adjacente**: processadores Intel buscam linhas em pares, de modo que tocar uma linha traz a vizinha para a cache. Com padding de apenas 64 bytes, dois campos em linhas adjacentes ainda poderiam sofrer invalidação por esse mecanismo. Em plataformas com linha de 128 bytes (Apple Silicon), o default coincide com a linha por outro motivo.

Para usar em código de aplicação são necessárias **duas** coisas, e omitir a segunda é o erro que mais aparece:

```bash
# Compilação: o pacote é interno e não é exportado
javac --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED ...

# Execução: sem esta flag a anotação é IGNORADA em silêncio fora do java.base
java -XX:-RestrictContended --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED ...
```

Depender de API interna em código de produção é uma decisão com custo de manutenção. Na maior parte dos casos, `LongAdder` — que usa `@Contended` internamente, sem exigir nada de você — ou padding manual resolvem o mesmo problema sem acoplar o build a um pacote interno do JDK.

### JIT e acesso à memória

**Escape analysis e scalar replacement.** Se o C2 prova que um objeto não escapa, ele pode eliminar a alocação e manter os campos em registradores — pressão zero sobre a cache para objetos locais. Os limites dessa análise estão no Módulo 1.4.2.

**Manter valores em registrador.** Em um acumulador de laço não-`volatile`, o C2 mantém a soma em registrador e não toca a memória. Marcá-lo `volatile` obriga cada operação a ir à memória **e** impõe barreira — o que em um laço quente muda o custo em ordens de grandeza (Módulo 1.5.1).

### GC e localidade

Coletores que copiam (Serial, Parallel, G1, ZGC, Shenandoah) movem objetos, com dois efeitos opostos:

- **A favor:** a alocação sequencial em TLAB coloca objetos criados juntos em posições adjacentes, e a compactação preserva ou melhora isso.
- **Contra:** a promoção para a old gen pode afastar objetos que são usados juntos, e a thread que os consome pode acabar em outro nó NUMA.

`-XX:+UseNUMA` melhora a localidade de **alocação** (TLABs por nó) em Parallel GC e, desde o JDK 14, em G1 (JEP 345, apenas Linux). Com Serial, ZGC ou Shenandoah, a flag é aceita e não faz o que se espera — o ZGC tem tratamento próprio de NUMA, não controlado por ela. Nenhuma delas impede a perda de localidade após promoção.

### Arrays: o que é contíguo e o que não é

```java
long[] valores = new long[1000];
// [cabeçalho][length][v0][v1]...[v999]  — 100% contíguo
// 8000 bytes = 125 linhas; varredura sequencial é o caso ideal do prefetcher

Long[] boxed = new Long[1000];
// [cabeçalho][length][ref0][ref1]...[ref999]  — só as REFERÊNCIAS são contíguas
// cada ref aponta para um objeto Long em algum lugar do heap
// ler boxed[i].longValue() é perseguição de ponteiro: o prefetcher não ajuda
```

Essa é a diferença que faz `long[]` ser categoricamente mais rápido que `Long[]` para varredura — o custo do boxing é secundário frente ao da indireção.

---

## 5. Ferramentas e Instrumentação

### JOL — Java Object Layout

A ferramenta que responde "quais campos estão na mesma linha", e a única resposta confiável para essa pergunta.

```xml
<dependency>
  <groupId>org.openjdk.jol</groupId>
  <artifactId>jol-core</artifactId>
  <version>0.17</version>
</dependency>
```

```java
System.out.println(ClassLayout.parseClass(EventStats.class).toPrintable());
System.out.println(ClassLayout.parseInstance(new EventStats()).toPrintable());
```

Pela linha de comando, a classe `Main` está no artefato **`jol-cli`** (não no `jol-core`), e em JDK 17+ o JOL precisa de aberturas de módulo para inspecionar tudo:

```bash
java --add-opens java.base/java.lang=ALL-UNNAMED \
     -cp jol-cli.jar:target/classes \
     org.openjdk.jol.Main internals lab.EventStats

# E o mesmo com o cabeçalho compacto, para comparar:
java -XX:+UseCompactObjectHeaders --add-opens java.base/java.lang=ALL-UNNAMED \
     -cp jol-cli.jar:target/classes \
     org.openjdk.jol.Main internals lab.EventStats
```

Sem as aberturas o JOL ainda roda, mas degrada para estimativas — e uma estimativa apresentada como layout é pior que nenhuma informação.

### `perf stat` — e por que a taxa relativa não basta

```bash
perf stat -e instructions,cycles \
          -e cache-references,cache-misses \
          -e LLC-loads,LLC-load-misses \
          -e L1-dcache-loads,L1-dcache-load-misses \
          -p <pid> -- sleep 10
```

> **Armadilha:** limiares do tipo "abaixo de 1% está saudável" circulam muito e não decidem nada sozinhos. Uma taxa de 20% de miss sobre um milhão de acessos por segundo é irrelevante; 2% sobre dez bilhões é catastrófico. A grandeza que se compara entre workloads é **normalizada por instrução** — MPKI, *misses per kilo-instruction*:
>
> ```
> MPKI = (LLC-load-misses / instructions) × 1000
> ```
>
> Como referência de ordem de grandeza: MPKI abaixo de ~1 costuma indicar um working set confortável; acima de ~10, o programa está limitado por memória. Mas o número que vale é o **seu baseline**: meça a mesma aplicação antes e depois da mudança, com a mesma carga.

Para false sharing especificamente, o sinal mais direto não é o miss em si — é a razão entre throughput com N threads e N vezes o throughput com uma thread. Eficiência abaixo de 0,5 com trabalho supostamente independente é a evidência que inicia a investigação.

### async-profiler com eventos de hardware

```bash
./asprof -e cache-misses      -d 30 -f cache.html <pid>
./asprof -e LLC-load-misses   -d 30 -f llc.html   <pid>
./asprof -e branch-misses     -d 30 -f branch.html <pid>

# Requer, no host:
#   sysctl kernel.perf_event_paranoid=1
#   sysctl kernel.kptr_restrict=0        (para símbolos de kernel)
# Em container: docker run --cap-add SYS_ADMIN ...
```

A saída atribui os misses a stacks Java, o que localiza o trecho responsável. A precisão da atribuição é limitada pela amostragem por interrupção — a Seção 11 discute PEBS, que é mais preciso e mais específico de plataforma.

### `numactl` e `numastat`

```bash
numactl --hardware
# available: 2 nodes (0-1)
# node 0 cpus: 0-11   node 0 size: 64432 MB
# node 1 cpus: 12-23  node 1 size: 64508 MB
# node distances:  0: 10 21   ← razão relativa declarada pelo firmware

numastat -p <pid>
# numa_hit / numa_miss / local_node / other_node

numactl --cpunodebind=0 --membind=0 java -jar app.jar   # confinar
java -XX:+UseNUMA -jar app.jar                          # distribuir (Parallel/G1)
```

**Tabela 1.7.2-2 — Custo das ferramentas**

| Ferramenta | Momento de uso | Observação |
|---|---|---|
| JOL | Desenvolvimento e revisão | Análise estática; não roda em produção |
| `perf stat -p` | Diagnóstico pontual | Contadores de hardware; sobrecarga baixa |
| async-profiler com evento de hardware | Diagnóstico pontual | Sobrecarga proporcional à frequência de amostragem — calibre |
| `numastat` | Monitoramento contínuo | Leitura de `/proc`; custo desprezível |
| JMH com `@Group` | Validação de correção | Ambiente de teste; é a prova, não o diagnóstico |

Medir a sobrecarga de cada uma no seu ambiente é parte do Módulo 1.6.1 — não aceite os números de tabela alguma, inclusive esta.

---

## 6. Metodologia Prática

### Diagnóstico de false sharing

```
1. SUSPEITAR — o sinal é de escalabilidade, não de latência
   eficiência = (throughput_N / throughput_1) / N
   └─ abaixo de 0,5 com trabalho independente → investigar

2. DESCARTAR as causas mais prováveis primeiro
   ├── Há lock? ................. contenção, não false sharing (§9, anti-pattern 5)
   ├── Há true sharing? ......... mesma variável → padding não resolve
   └── Working set > LLC? ....... problema de capacidade, não de coerência

3. CONFIRMAR com contadores
   perf stat -e instructions,LLC-load-misses -p <pid> -- sleep 5
   └─ compare MPKI com o baseline da própria aplicação

4. LOCALIZAR
   ./asprof -e LLC-load-misses -d 30 -f misses.html <pid>
   └─ as stacks dominantes apontam a estrutura suspeita

5. PROVAR o layout — sem isto é palpite
   ClassLayout.parseClass(Suspeita.class).toPrintable()
   └─ os campos quentes caem dentro dos mesmos 64 bytes?

6. CORRIGIR (ver matriz abaixo) e MEDIR de novo com o mesmo benchmark
```

### Escolhendo a correção

**Tabela 1.7.2-3 — Matriz de decisão**

| Situação | Correção | Por quê |
|---|---|---|
| Contadores por thread ou por partição | `LongAdder` (ou `LongAdder[]`) | Já resolve por dentro, sem API interna nem flags |
| Campos quentes em objeto de vida longa, criado raramente | `@Contended` ou padding manual | O custo de memória é pago uma vez |
| Campos quentes em objeto alocado no caminho quente | **Não** aplicar padding | Padding multiplica o footprint e a pressão de GC — repense a estrutura |
| Array com um slot por thread | Espaçar os índices (padding de índice) | Não depende de API interna e sobrevive à movimentação pelo GC |
| Mesma variável escrita por todos | Nenhuma das acima | É true sharing: agregue localmente ou particione |
| Campos quentes e frios misturados | Separar em objetos distintos | Melhora densidade de cache além de resolver o conflito |

### Diagnóstico NUMA

```
1. numactl --hardware  → há mais de um nó? Se não, encerre: NUMA não é o problema.
2. numastat -p <pid>   → other_node acima de ~10% do total merece atenção
3. Qual coletor? ....... UseNUMA só é implementado por Parallel e G1 (JEP 345)
4. Decidir:
   ├── O processo cabe em um nó? → numactl --cpunodebind --membind
   │   (latência mais determinística; abre mão de metade da banda de memória)
   └── Não cabe? → -XX:+UseNUMA, se o coletor suportar
5. Validar: numastat antes e depois, e -Xlog:gc+heap+numa
```

---

## 7. Hands-on / Laboratório

### Objetivo

Ver o layout real dos seus objetos, medir o custo do false sharing na sua máquina, e comprovar que a correção funciona — com o piso analítico calculado antes de rodar.

### Ambiente

```
JDK:      OpenJDK 25 (Temurin 25 ou equivalente)
Build:    Maven 3.9+
CPU:      mínimo 4 núcleos FÍSICOS (hyperthreads no mesmo núcleo
          compartilham L1 e mascaram o efeito)
RAM:      mínimo 2 GB disponíveis
Tempo:    ~12 min de execução + 60 min de análise
```

Reaproveite o `pom.xml` do laboratório 1.1.1 e acrescente o JOL:

```xml
<dependency>
  <groupId>org.openjdk.jol</groupId>
  <artifactId>jol-core</artifactId>
  <version>0.17</version>
</dependency>
```

### Parte 1 — O layout real

**Listing 1.7.2-1 — `src/main/java/lab/EventStats.java`**

```java
package lab;

public class EventStats {
    public volatile long p0, p1, p2, p3, p4, p5, p6, p7;
}
```

**Listing 1.7.2-2 — `src/main/java/lab/LayoutDump.java`**

```java
package lab;

import org.openjdk.jol.info.ClassLayout;
import org.openjdk.jol.vm.VM;

public class LayoutDump {
    public static void main(String[] args) {
        System.out.println(VM.current().details());
        System.out.println(ClassLayout.parseClass(EventStats.class).toPrintable());
    }
}
```

```bash
mvn -q clean package

java --add-opens java.base/java.lang=ALL-UNNAMED \
     -cp target/benchmarks.jar lab.LayoutDump

java -XX:+UseCompactObjectHeaders --add-opens java.base/java.lang=ALL-UNNAMED \
     -cp target/benchmarks.jar lab.LayoutDump
```

> **Medido:** anote os offsets das duas execuções e calcule, para cada uma, quais campos caem em `offset / 64 == 0`. Com o cabeçalho default de 12 bytes, você deve encontrar `p0` no offset **16** (não 12 — `long` é alinhado a 8) e **seis** contadores na primeira linha. Com `-XX:+UseCompactObjectHeaders`, `p0` no offset 8 e **sete** contadores na primeira linha. Essa comparação é o exercício central da Parte 1: o cabeçalho menor economiza memória e **agrava** o conflito.

### Parte 2 — Medindo o custo

O benchmark evita `@Contended` de propósito: padding por índice de array produz o mesmo efeito, não depende de API interna e não exige flag alguma.

**Listing 1.7.2-3 — `src/main/java/lab/FalseSharingBenchmark.java`**

```java
package lab;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.ThreadParams;

import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.LongAdder;

@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 2)
@Fork(value = 3, jvmArgs = {"-Xms256m", "-Xmx256m"})
@Threads(8)
@State(Scope.Benchmark)
public class FalseSharingBenchmark {

    static final int THREADS = 8;
    /** 16 longs = 128 bytes: cobre linha de 64 e o prefetcher de linha adjacente. */
    static final int PAD = 16;

    long[] adjacentes;   // um long por thread — todos em 1 ou 2 linhas
    long[] espacados;    // um long por thread, 128 bytes de distância
    LongAdder[] adders;

    @Setup
    public void setup() {
        adjacentes = new long[THREADS];
        espacados  = new long[THREADS * PAD];
        adders     = new LongAdder[THREADS];
        for (int i = 0; i < THREADS; i++) adders[i] = new LongAdder();
    }

    @Benchmark
    public void a_adjacente(ThreadParams tp) {
        adjacentes[tp.getThreadIndex()]++;
    }

    @Benchmark
    public void b_espacado(ThreadParams tp) {
        espacados[tp.getThreadIndex() * PAD]++;
    }

    @Benchmark
    public void c_longAdder(ThreadParams tp) {
        adders[tp.getThreadIndex()].increment();
    }
}
```

```bash
java -jar target/benchmarks.jar FalseSharingBenchmark -rf json -rff resultados.json

# Para ver a causa e não apenas o efeito:
java -jar target/benchmarks.jar FalseSharingBenchmark.a_adjacente -prof perfnorm
java -jar target/benchmarks.jar FalseSharingBenchmark.b_espacado  -prof perfnorm
```

**Antes de executar, calcule o piso.** Um incremento de `long` em L1, sem contenção, custa poucos ciclos; com oito threads em núcleos distintos, o throughput agregado do caso `b_espacado` deve ser aproximadamente oito vezes o de uma thread. O caso `a_adjacente` não pode superar a taxa de transferência da linha entre núcleos, que é ordens de grandeza menor.

> **Medido:** os números são os que **você** vai obter. O que observar: (i) `b_espacado` supera `a_adjacente` por uma a duas ordens de grandeza — se a diferença for pequena, verifique se as 8 threads estão em núcleos físicos distintos; (ii) `c_longAdder` fica próximo de `b_espacado`, porque as `Cell` do `LongAdder` já são padded por dentro; (iii) no `-prof perfnorm`, `a_adjacente` mostra `L1-dcache-load-misses` por operação muito mais alto — é a assinatura direta do ping-pong de linha. Repita com `-t 2` e `-t 4` e monte a curva de eficiência: o caso adjacente **piora** com mais threads, e é esse formato, não o valor absoluto, que caracteriza false sharing.

### Parte 3 — Confirmando na fonte

```bash
# Compare o MPKI dos dois casos:
java -jar target/benchmarks.jar FalseSharingBenchmark -prof perfnorm \
  | grep -E "instructions|L1-dcache-load-misses|LLC-load-misses"
```

### Critério de sucesso

- [ ] Você tem a saída do JOL para `EventStats` nos dois modos de cabeçalho e identificou corretamente quantos contadores caem na primeira linha em cada um.
- [ ] `b_espacado` é ao menos uma ordem de grandeza mais rápido que `a_adjacente` na sua máquina.
- [ ] `c_longAdder` fica na mesma ordem de grandeza de `b_espacado`.
- [ ] A curva com 2, 4 e 8 threads mostra o caso adjacente **degradando** com mais threads.
- [ ] O `perfnorm` mostra diferença de misses por operação coerente com a diferença de throughput.
- [ ] Você consegue explicar por que aumentar `PAD` de 8 para 16 muda o resultado em x86 (dica: prefetcher de linha adjacente).

---

## 8. Casos Reais

> **Casos compostos para fins didáticos, baseados em padrões recorrentes.** Os números são ilustrativos da forma do problema, não medições colhidas.

### Caso 1 — Dois contadores novos e um quarto do throughput

**Sintoma.** Após uma refatoração puramente aditiva na classe de métricas de um sistema de processamento de eventos, o throughput caiu por um fator próximo de quatro. A CPU subiu de moderada para quase saturada com o mesmo volume de entrada. Aumentar as threads de quatro para oito **piorou**.

**O que a evidência mostrou.** O `perf stat` trouxe uma taxa de miss de LLC muito acima do baseline da própria aplicação — a comparação com o baseline anterior foi o que tornou o número interpretável. O flame graph com `LLC-load-misses` concentrou-se nas stacks de atualização de métrica. O JOL fechou o caso: os contadores quentes ocupavam offsets dentro dos mesmos 64 bytes.

**Causa raiz.** A refatoração acrescentou dois `long` ao lado de dois já existentes. Com seis contadores quentes agora dentro da primeira linha de cache do objeto, e uma thread escrevendo em cada, o MESI invalidava a linha a cada escrita. O sinal de que era coerência e não capacidade foi a degradação **com mais threads**: um problema de working set não piora ao adicionar paralelismo — um de coerência sim, porque cada núcleo a mais é mais um participante no ping-pong.

**Correção.** Os contadores viraram um `LongAdder[]`, um por partição de trabalho. A escolha evitou depender de `@Contended` — que exigiria `--add-exports` e `-XX:-RestrictContended` no build e no runtime — e resolveu o mesmo problema, já que as `Cell` internas do `LongAdder` são padded por construção.

**Lição metodológica.** A mudança que causou o incidente era invisível em revisão de código: dois campos a mais, sem lógica nova. O que teria pego é a verificação que o checklist da Seção 10 propõe — **rodar o JOL ao acrescentar campos a uma classe compartilhada entre threads**. Custa segundos e é a única forma de ver o que a linguagem esconde.

### Caso 2 — Escala que invertia depois de doze threads

**Sintoma.** Um serviço de indexação escalava linearmente até doze threads e degradava depois. Com vinte e quatro threads, o throughput era menor do que com dezesseis.

**O que a evidência mostrou.** `numactl --hardware` revelou dois nós NUMA, com os núcleos 0–11 no nó 0 e 12–23 no nó 1 — o joelho da curva coincidia exatamente com o limite do primeiro nó. `numastat -p <pid>` mostrou proporção alta de `other_node`. A distribuição bimodal da latência (p99 muito distante da p50) reforçava: parte das requisições pagava acesso remoto, parte não.

**Causa raiz.** O heap fora alocado majoritariamente no nó em que o processo iniciou. Enquanto o trabalho coube nos núcleos daquele nó, todos os acessos eram locais. Ao ultrapassar doze threads, o escalonador passou a usar núcleos do nó 1, cujos acessos ao heap atravessavam a interconexão — com latência de duas a três vezes maior e competindo por uma banda menor.

**Correção.** Duas opções foram medidas em vez de discutidas. **(a)** `-XX:+UseNUMA`, depois de confirmar que o coletor em uso era o G1 e que a versão do JDK era posterior ao 14 (JEP 345) — sem essa verificação, a flag seria aceita e não faria nada. **(b)** Confinar o processo a um nó com `numactl --cpunodebind=0 --membind=0` e rodar duas instâncias, uma por nó. A opção (b) venceu neste caso: latência mais determinística e melhor uso da banda local, ao custo de operar dois processos.

**Lição metodológica.** O joelho da curva de escalabilidade coincidindo com um limite de topologia física é evidência forte, e barata de obter. Antes de investigar contenção de lock ou de estrutura de dados, compare o ponto de inflexão com `numactl --hardware` e com o número de núcleos físicos — o hardware frequentemente já respondeu.

---

## 9. Anti-patterns

### 1. Achar que `volatile` "faz flush da cache"

```java
class Config {
    volatile long requestCount;      // escrito por todas as threads de request
    volatile double avgLatency;
    volatile int activeConnections;
}
```

Há dois problemas, e o segundo costuma vir acompanhado de uma explicação errada.

O problema real de layout: três campos quentes, escritos por muitas threads, dentro da mesma linha — false sharing triplo, agravado por `volatile` tornar cada escrita obrigatoriamente visível.

> **Armadilha:** a explicação frequentemente dada — "a escrita `volatile` faz flush da cache para todos os núcleos" — está errada. Uma escrita `volatile` **não faz flush de cache nenhuma**: ela impede reordenamento e drena o *store buffer* local. A propagação é feita pelo protocolo de coerência, que **invalida** as cópias nos outros núcleos. E a leitura `volatile` não "vai à memória principal": ela é servida pelo L1 se a linha estiver válida — o que se proíbe é manter o valor em registrador. A distinção importa porque leva a correções diferentes: contra o custo de coerência, separar os dados; contra o custo de barreira, reduzir o número de acessos ordenados (Módulo 1.5.1, Seção 11).

A correção aqui é separar em objetos distintos ou usar `LongAdder` para os contadores — e revisar se os três campos precisam mesmo ser `volatile`.

### 2. Array de objetos onde um array primitivo bastaria

```java
// Ruim: cada acesso é perseguição de ponteiro
Long[] precos = new Long[1_000_000];
long soma = 0;
for (Long p : precos) soma += p;

// Bom: contíguo, prefetchável, sem indireção
long[] precos = new long[1_000_000];
long soma = 0;
for (long p : precos) soma += p;
```

A diferença não é apenas o boxing: é que o array de objetos guarda **referências**, e os objetos apontados estão espalhados pelo heap. O prefetcher não tem como antecipar o próximo endereço, porque ele só é conhecido depois que a referência chega.

### 3. Acrescentar campos a classes compartilhadas sem olhar o layout

```java
class ConnectionPool {
    volatile int available;      // estado, escrito pelas threads de aplicação
    volatile int inUse;
    volatile long totalBorrows;  // métrica acrescentada "por conveniência"
    // os três dentro dos mesmos 64 bytes: cada empréstimo invalida o estado
}
```

A correção depende do caso (Tabela 1.7.2-3): mover a métrica para um objeto separado é quase sempre melhor que aplicar padding, porque resolve o conflito **e** melhora a densidade de cache do estado quente. E, seja qual for a escolha, confirme com o JOL — não com aritmética mental.

### 4. `-XX:+UseNUMA` sem verificar topologia nem coletor

```bash
java -XX:+UseNUMA -jar app.jar
```

Duas verificações antes:

```bash
numactl --hardware        # se houver apenas 1 nó, a flag não tem o que fazer
# e o coletor: UseNUMA é implementado por Parallel GC e por G1 (JEP 345, JDK 14,
# só Linux). Com Serial, ZGC ou Shenandoah, é aceita e não produz o efeito.
```

Em máquina virtual com um único nó apresentado ao convidado, a flag fragmenta a alocação de TLAB sem nenhum ganho de localidade. É o padrão de "flag que é aceita em silêncio e não faz nada" — a pior classe de configuração, porque produz a sensação de ter resolvido.

### 5. Confundir false sharing com contenção de lock

**Tabela 1.7.2-4 — Como distinguir**

| | False sharing | Contenção de lock |
|---|---|---|
| Sincronização no código | Nenhuma | `synchronized` / `Lock` explícito |
| Corretude | Correto e determinístico | Correto, porém serializado |
| Sinal em `perf` | Misses de cache e coerência altos | Trocas de contexto e `futex` altos |
| Sinal no profiler | Tempo na instrução de acesso | Tempo em `park` / `monitorenter` |
| Sinal no JFR | **Nenhum** | `jdk.JavaMonitorEnter`, `jdk.ThreadPark` |
| Correção | Separar fisicamente os dados | Reduzir escopo do lock, particionar, lock-free |

A linha do JFR é a mais útil na prática: **false sharing não gera evento nenhum**. Um sistema com throughput arruinado por coerência de cache aparece perfeitamente saudável em qualquer ferramenta que meça bloqueio.

---

## 10. Checklist Operacional

### Ao acrescentar campos a uma classe compartilhada entre threads

- [ ] Rodou `ClassLayout.parseClass(...)` **antes** de commitar?
- [ ] Os campos novos caem dentro dos mesmos 64 bytes de campos quentes existentes?
- [ ] Campos escritos por threads diferentes estão fisicamente separados?
- [ ] Métricas e estado operacional estão em objetos distintos?
- [ ] Contadores com contenção usam `LongAdder` em vez de `AtomicLong`?
- [ ] Se usou `@Contended`: as duas flags estão no build **e** no runtime (`--add-exports` e `-XX:-RestrictContended`)?
- [ ] Se o objeto é alocado no caminho quente, você verificou que o padding não está multiplicando a pressão de GC?

### Ao suspeitar de false sharing

- [ ] Mediu a eficiência de escala — `(thr_N / thr_1) / N` — e ela está abaixo de 0,5?
- [ ] O throughput **piora** ao adicionar threads? (Assinatura de coerência; capacidade não faz isso.)
- [ ] Descartou lock e true sharing antes de investigar layout?
- [ ] Comparou MPKI com o **baseline da própria aplicação**, e não com um limiar genérico?
- [ ] Localizou a stack com `asprof -e LLC-load-misses`?
- [ ] Provou o layout com JOL, em vez de calcular offsets de cabeça?
- [ ] Validou a correção com JMH, sob o mesmo número de threads?

### Em sistemas multi-socket

- [ ] `numactl --hardware` confirma mais de um nó?
- [ ] O joelho da curva de escalabilidade coincide com o limite de núcleos de um nó?
- [ ] `numastat -p <pid>` mostra `other_node` abaixo de ~10%?
- [ ] O coletor em uso suporta `-XX:+UseNUMA` (Parallel ou G1)?
- [ ] Avaliou confinar com `numactl` como alternativa a distribuir?
- [ ] Mediu `numastat` antes e depois da mudança?

### Para layout de dados em caminho quente

- [ ] Arrays primitivos em vez de arrays de objetos onde possível?
- [ ] Varredura sequencial em vez de aleatória em coleções grandes?
- [ ] Campos quentes e frios separados, para não desperdiçar linha?
- [ ] Working set do laço quente comparado com o tamanho da LLC?
- [ ] Você lembrou que **o GC move os objetos** e não construiu nenhuma otimização sobre endereço absoluto?

---

## 11. Deep Dive

### Prefetcher: os dois padrões que ele reconhece

**Prefetcher de passo constante** detecta acessos em `A`, `A+S`, `A+2S` e carrega `A+3S` antecipadamente. Funciona para passos regulares dentro de um limite de algumas páginas.

**Prefetcher de fluxo** detecta sequências crescentes e carrega as próximas linhas — ideal para varredura pura.

**Prefetcher de linha adjacente**, em processadores Intel, busca linhas em pares. É a razão do padding de 128 bytes ser o default de `@Contended`, e a razão de `PAD = 8` (64 bytes) produzir resultado pior que `PAD = 16` no laboratório.

```java
for (int i = 0; i < n; i++) s += a[i];        // passo 8 B — ideal
for (int i = 0; i < n; i += 64) s += a[i];    // passo 512 B — detectado, menos eficaz
for (int i : permutacaoAleatoria) s += a[i];  // sem padrão — o prefetcher não ajuda
```

Nenhum prefetcher ajuda em perseguição de ponteiro, e a razão é estrutural, não de sofisticação: o endereço do próximo nó só existe **depois** que o nó atual chegou. A dependência é serial por construção.

### Predição de desvio

Uma predição errada custa o esvaziamento do pipeline especulativo — tipicamente 15–20 ciclos em processadores modernos.

```java
// Difícil de prever: ~50% de erro se os dados forem aleatórios
if (valor % 2 == 0) par(); else impar();

// Fácil: quase sempre na mesma direção, custo próximo de zero
if (contador < limite) continue;
```

A técnica clássica de remover o desvio com aritmética:

```java
// Com desvio, dados aleatórios:
for (int i = 0; i < n; i++) if (a[i] > 0) s += a[i];

// Sem desvio: para a[i] >= 0, a[i]>>31 == 0 e ~0 == -1 (todos os bits),
// então a máscara preserva o valor; para a[i] < 0, ~(-1) == 0 e soma zero.
for (int i = 0; i < n; i++) s += a[i] & ~(a[i] >> 31);
```

> **Armadilha:** essa transformação é frequentemente apresentada com um multiplicador fixo de ganho, e **o C2 já converte muitos desvios imprevisíveis em `CMOV`** por conta própria. Na prática o ganho varia de substancial a zero, e a versão manual pode ser **mais lenta** por impedir outras otimizações. Trate como hipótese a ser medida com JMH e `-prof perfasm`: verifique se o assembly gerado pela versão original já contém `cmov` antes de reescrever qualquer coisa.

### PEBS: atribuição precisa de misses

A amostragem por interrupção atribui o evento a uma instrução próxima, não à exata. O PEBS (*Precise Event Based Sampling*) da Intel registra o estado no momento do evento, com precisão de instrução:

```bash
# Prefira o nome simbólico ao encoding cru — o encoding varia por microarquitetura
perf list | grep -i mem_load_retired
perf record -e mem_load_retired.l3_miss:pp --call-graph dwarf -p <pid> -- sleep 10
perf report --stdio
```

O sufixo `:pp` pede amostragem precisa. Isso é específico de Intel; AMD tem o IBS e aarch64 tem o SPE, com nomes e semântica próprios. Para stacks Java integradas é preciso `-XX:+PreserveFramePointer` e um mapa de símbolos — tema do Módulo 1.6.1.

### SoA e AoS em Java — e por que a analogia com C engana

Em C, um array de structs é memória contígua e faz sentido falar em passo igual a `sizeof(struct)`. **Em Java isso não se aplica a objetos:**

```java
// "AoS" em Java NÃO é contíguo
class Particula { float x, y, z, massa; }
Particula[] ps = new Particula[N];
// ps guarda N REFERÊNCIAS; cada Particula é um objeto separado no heap,
// com cabeçalho próprio (12 ou 8 bytes) e alinhamento próprio.
// Somar todos os x é perseguição de ponteiro, não varredura com passo largo.

// SoA em Java é contíguo de verdade:
float[] xs = new float[N];
float[] ys = new float[N];
float[] zs = new float[N];
float[] massas = new float[N];
// Somar xs: passo de 4 bytes, 16 valores úteis por linha, prefetch ideal,
// e é a forma que a Vector API consegue vetorizar.
```

> **Armadilha:** dizer que o passo de um `Particula[]` é `sizeof(Particula) = 16 bytes` transporta um raciocínio de C para a JVM, onde ele é falso duas vezes: o array não contém os objetos, e o objeto não tem 16 bytes (tem 32, com cabeçalho e alinhamento). A conclusão prática também muda: o problema do AoS em Java não é "desperdiçar banda", é **indireção**.

> **Pós-baseline / futuro:** o Projeto Valhalla, com *value classes*, pretende permitir arrays achatados em que os objetos ficam realmente embutidos — o que aproximaria o AoS de Java do de C. Não está disponível no baseline; a Vector API, que se beneficiaria disso, segue em **incubação (JEP 508, décimo incubator no JDK 25)** e exige `--add-modules jdk.incubator.vector`.

### Aliasing de conjunto de cache — e por que é difícil explorar em Java

Caches são associativas por conjunto. Endereços cuja diferença é múltipla do produto `tamanho_da_linha × número_de_conjuntos` mapeiam para o **mesmo conjunto** e competem pelas mesmas vias:

```
L1 de 32 KB, 8 vias, linha de 64 B → 32768 / (8 × 64) = 64 conjuntos
índice do conjunto = (endereço / 64) mod 64
→ endereços separados por múltiplos de 4096 bytes colidem no mesmo conjunto
```

Dois arrays com exatamente 4 KB de distância podem, em varredura simultânea, expulsar um ao outro mesmo cabendo folgadamente na L1 juntos.

> **Armadilha:** em C isso se mitiga controlando o endereço de alocação. **Em Java não existe essa alavanca:** você não escolhe o endereço, e o GC move os objetos — a distância entre dois arrays muda a cada compactação. As mitigações disponíveis são as que sobrevivem à movimentação: alterar o **tamanho** das estruturas (um array de 1024+8 elementos em vez de 1024 muda a relação de passo), intercalar os dados em uma única estrutura, ou fazer *tiling* do laço para reduzir o working set ativo. Conheça o fenômeno para reconhecê-lo em um perfil; não escreva código que dependa de endereços.

---

## 12. Exercícios

### Básico

**B1.** Para a classe abaixo, prediga os offsets de cada campo e o tamanho da instância com cabeçalho de 12 bytes. Depois confirme com o JOL. Quantas linhas de cache os campos ocupam? Há risco de false sharing entre `writes` e `reads` se forem atualizados por threads diferentes?

```java
class Counters {
    volatile long writes;
    volatile long reads;
    volatile long errors;
    int bufferSize;
}
```

**B2.** Qual a diferença entre `AtomicLong` e `LongAdder` do ponto de vista de coerência de cache? Em que cenário cada um é preferível — e por que a resposta se inverte com o número de threads?

**B3.** Explique por que `Long[]` tem desempenho de leitura pior que `long[]` com os mesmos mil valores. Cite as **duas** causas e diga qual delas domina para arrays grandes.

**B4.** `numastat -p <pid>` mostra 40% de `numa_miss`. Liste, em ordem, as três verificações que você faria antes de adicionar qualquer flag — e explique por que adicionar `-XX:+UseNUMA` imediatamente pode não produzir efeito nenhum.

### Intermediário

**I1.** Estenda o benchmark da Seção 7 com uma quarta variante usando `@Contended`, incluindo as flags necessárias de compilação e de execução. Compare com `b_espacado` e explique qualquer diferença. Depois argumente: em um serviço de produção, qual das duas você escolheria e por quê?

**I2.** Usando o JOL, demonstre que dois campos específicos de uma classe estão na mesma linha de cache. Depois explique por que essa demonstração é **aproximada** e não uma prova — cite os dois motivos discutidos na Seção 4.

**I3.** Uma aplicação usa `ConcurrentHashMap<String, AtomicLong>` para contadores, acessado com altíssima frequência. Identifique os problemas de cache dessa estrutura — há pelo menos três, em camadas diferentes — e proponha uma alternativa, justificando o que cada mudança resolve.

**I4.** Explique, em termos de linha de cache e prefetcher, por que a versão "por coluna" é mais lenta em Java, e calcule quantas linhas são tocadas em cada versão para `M = N = 1000` com `int[][]`.

```java
// por linha                        // por coluna
for (int i = 0; i < M; i++)         for (int j = 0; j < N; j++)
  for (int j = 0; j < N; j++)         for (int i = 0; i < M; i++)
    s += m[i][j];                       s += m[i][j];
```

### Avançado

**A1.** Projete uma classe `PartitionedCounter` para 64 partições e 64 threads, com estes requisitos: (a) throughput máximo de incremento; (b) leitura da soma total com no máximo 5% de impacto no throughput de escrita; (c) objetos de vida longa, não criados no caminho quente. Justifique a escolha entre `@Contended`, `LongAdder` e padding manual, e entre SoA e AoS. Inclua o cálculo de footprint de cada alternativa.

**A2.** Em um servidor de 2 nós NUMA (24 núcleos cada), um serviço tem 8 threads produtoras e 24 consumidoras, que podem estar em nós diferentes. Explique como `-XX:+UseNUMA` se comporta neste cenário — inclusive se ele **se aplica**, dado o coletor — e por que ele pode não ajudar. Proponha uma arquitetura de alocação que minimize acessos remotos, discutindo o trade-off com a banda total de memória.

**A3.** Escreva um procedimento de diagnóstico automatizado que detecte false sharing em uma aplicação JVM: colete a curva de eficiência de escala, o MPKI relativo ao baseline e as stacks dominantes de `LLC-load-misses`, e produza um relatório com os cinco candidatos mais prováveis. Explique explicitamente como o seu procedimento **descarta** contenção de lock e limitação por working set — sem isso, ele vai apontar false sharing em toda aplicação com muitos misses.

<details>
<summary><strong>Gabarito comentado</strong></summary>

**B1:** *Predição:* cabeçalho ocupa 0–11. O `int bufferSize` (4 bytes) preenche o buraco de alinhamento em **12**. Os três `long`, alinhados a 8, ficam em **16, 24 e 32**. Tamanho da instância: 40 bytes. *Linhas de cache:* todos os campos estão entre os offsets 12 e 39, ou seja, **dentro dos primeiros 64 bytes — uma única linha**. *Risco de false sharing entre `writes` e `reads`:* **sim, e alto** — dois `long` em offsets 16 e 24, na mesma linha, escritos por threads diferentes é o caso canônico. Note que a resposta intuitiva "estão em offsets diferentes, então estão separados" é exatamente o erro: separação lógica não é separação física. *Verificação:* rode `ClassLayout.parseClass(Counters.class).toPrintable()` e compare — e repita com `-XX:+UseCompactObjectHeaders`, onde o cabeçalho de 8 bytes desloca tudo em 4.

**B2:** `AtomicLong` mantém **um** campo `volatile long`: todas as threads fazem CAS sobre a **mesma linha de cache**. Cada CAS bem-sucedido invalida a linha nos demais núcleos, e cada CAS que falha exige readquiri-la — o custo cresce mais que linearmente com o número de threads em disputa. `LongAdder` mantém um array de `Cell`, cada uma padded com `@Contended` internamente: threads diferentes escrevem em linhas diferentes, e o `sum()` percorre as células apenas na leitura. *Quando cada um:* com **uma ou poucas threads**, `AtomicLong` vence — é uma única operação atômica, sem indireção e sem lógica de expansão de células, e o `LongAdder` paga um pequeno custo fixo por operação. Com **muitas threads escrevendo**, a ordem se inverte, e a inversão é acentuada: o `AtomicLong` degrada com a contenção enquanto o `LongAdder` escala quase linearmente. O outro fator é a frequência de leitura: `LongAdder.sum()` percorre todas as células e não é atômico em relação a atualizações concorrentes, então um contador lido a cada operação é caso de `AtomicLong`.

**B3:** *Causa 1 — boxing:* cada elemento é um objeto `Long` com cabeçalho, e há custo de desempacotamento. *Causa 2 — indireção e localidade:* o array guarda referências; os objetos apontados estão espalhados pelo heap, então cada acesso é uma potencial falta de cache e o prefetcher não tem como antecipar o próximo endereço, que só é conhecido depois de a referência chegar. *Qual domina em arrays grandes:* **a segunda, com folga**. O desempacotamento custa alguns ciclos; uma falta que vai à DRAM custa centenas. Para arrays pequenos, que cabem na cache, a diferença encolhe muito — o que é uma boa ilustração de que "mais rápido" depende do tamanho do working set. Ressalva: se os valores estiverem dentro do cache de `Long` (−128 a 127) ou se os objetos tiverem sido alocados em sequência e ainda não movidos pelo GC, a localidade pode ser acidentalmente boa — e essa é justamente uma medição que não se deve generalizar.

**B4:** *As três verificações, nesta ordem:* **(1) `numactl --hardware`** — há de fato mais de um nó? Em VM com topologia plana apresentada ao convidado, `numa_miss` pode ser contabilizado sem que exista NUMA real a explorar. **(2) Qual é o coletor?** `-XX:+UseNUMA` é implementado por Parallel GC e, desde o JDK 14, por G1 (JEP 345, apenas Linux). Com ZGC, Shenandoah ou Serial a flag é aceita e **não produz o particionamento** — é o caso clássico de flag silenciosamente inócua. **(3) O processo está confinado?** `taskset`/`numactl` já em uso, ou o escalonador está migrando threads entre nós? Se as threads migram, a localidade de alocação é desfeita pelo próprio escalonamento, e a resposta pode ser fixar afinidade em vez de distribuir o heap. *Por que a flag pode não ter efeito:* além do coletor errado, `UseNUMA` atua sobre a localidade de **alocação** (TLABs por nó). Se o padrão da aplicação é alocar em uma thread e consumir em outra, ou se os objetos são promovidos para a old gen e movidos, a localidade se perde de qualquer forma.

**I1:** A variante exige `--add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED` na compilação **e** `-XX:-RestrictContended` mais o mesmo `--add-exports` na execução (no JMH, via `jvmArgsAppend`). Sem `-XX:-RestrictContended`, a anotação é **ignorada em silêncio** fora do `java.base` e o benchmark mede exatamente o caso não-padded, com a conclusão errada de que "`@Contended` não funciona". *Resultado esperado:* desempenho equivalente ao `b_espacado`, já que ambos garantem uma linha exclusiva por contador. *Escolha em produção:* na maior parte dos casos, **não** `@Contended` — ele acopla o build e o runtime a um pacote interno do JDK, exige flags que alguém removerá em uma migração futura, e falha de modo silencioso quando isso acontecer. Padding por índice de array ou `LongAdder` obtêm o mesmo efeito sem essa dívida. `@Contended` se justifica quando você precisa de padding em um campo específico de uma classe existente cuja estrutura não pode mudar — e, mesmo aí, vale documentar as flags junto do código.

**I2:** A demonstração é `ClassLayout.parseClass(...)`, verificando se os offsets dos dois campos satisfazem `offsetA / 64 == offsetB / 64`. *Por que é aproximada e não prova:* **(1) o objeto não está alinhado à linha de cache** — o alinhamento default é de 8 bytes (`ObjectAlignmentInBytes`), então o byte 0 do objeto pode cair em qualquer múltiplo de 8, e dois campos com offsets 56 e 64 podem acabar na mesma linha se o objeto começar deslocado. **(2) o GC move objetos** — o endereço muda a cada compactação, e com ele o deslocamento relativo à linha. A conclusão correta é probabilística: campos com offsets dentro dos mesmos 64 bytes estão **quase sempre** na mesma linha, e campos separados por 128 bytes estão **quase sempre** em linhas distintas — que é precisamente por que o padding padrão é de 128 e não de 64. A prova definitiva de que o false sharing existe não é o layout: é a medição de escalabilidade da Seção 7.

**I3:** Três problemas, em camadas diferentes. **(1) Indireção dupla:** buscar o contador exige percorrer a tabela do mapa (uma falta), chegar ao nó (outra), e alcançar o `AtomicLong` (outra) — três potenciais faltas antes de qualquer trabalho útil. **(2) `AtomicLong` sob contenção:** se um contador é quente, todas as threads fazem CAS na mesma linha (ver B2). **(3) Chaves `String`:** o `hashCode` é cacheado, mas o `equals` em colisão percorre os caracteres, e as `String` são objetos espalhados — mais perseguição de ponteiro no caminho quente. *Alternativa:* se o conjunto de contadores é **conhecido e fixo**, substitua o mapa por um `enum` ou índices inteiros com um `LongAdder[]`, eliminando de uma vez a indireção do mapa, o hashing e a contenção. Se o conjunto é dinâmico, mantenha o `ConcurrentHashMap` mas troque o valor por `LongAdder` e **cacheie a referência** ao contador do lado do chamador, para tirar a busca do caminho quente — pagando o custo de lookup uma vez por thread e não uma vez por evento.

**I4:** Em Java, `int[][]` é um array de referências para arrays de `int`, e cada linha é contígua internamente (*row-major* na prática). *Por linha:* percorre-se `m[i]` inteiro antes de passar ao próximo — passo de 4 bytes, 16 elementos por linha de cache, prefetcher ideal. Para 1000×1000 `int`: cada linha do array tem 4000 bytes = 62,5 linhas de cache; total ≈ 1000 × 62,5 = **62.500 linhas tocadas**, cada uma inteiramente aproveitada. *Por coluna:* cada acesso `m[i][j]` com `i` variando salta para outro array. Cada acesso traz uma linha de 64 bytes da qual **apenas 4 bytes são usados** antes de o laço ir para outro lugar. Total ≈ 1.000.000 acessos, cada um potencialmente uma linha nova = **até 1.000.000 linhas tocadas** — dezesseis vezes mais tráfego de memória para o mesmo trabalho lógico. Ainda: com 1000 linhas de 4000 bytes, o working set da varredura por coluna é de 4 MB, que pode não caber na L2 e talvez nem na L3, agravando o efeito. E o prefetcher não ajuda, porque cada salto vai para um array diferente, sem passo constante entre eles.

**A1:** *Escolha:* `LongAdder[64]` como padrão, e padding manual apenas se a medição mostrar que as próprias referências do array sofrem conflito. *Justificativa item a item.* **(a) Throughput:** o `LongAdder` já resolve o false sharing por dentro (`Cell` com `@Contended`) e é lock-free; com 64 threads em 64 partições, não há linha compartilhada entre escritores. **(b) Leitura com ≤5% de impacto:** `sum()` percorre as 64 células, tocando ~64 linhas — barato em termos absolutos, e não bloqueia nem invalida linhas dos escritores (é leitura). O requisito se cumpre desde que a leitura não seja feita a cada operação; se for, `AtomicLong` com leitura direta pode ser preferível apesar da contenção de escrita, e isso precisa ser medido. **(c) Vida longa:** o footprint de padding é pago uma vez, então a objeção usual a `@Contended` (pressão de GC em objetos de caminho quente) não se aplica. *SoA versus AoS:* **SoA**, ou seja, `LongAdder[]` indexado por partição, e não um array de objetos "partição" contendo contador mais metadados. Motivo: no AoS, os metadados frios ficariam na mesma linha dos contadores quentes, desperdiçando linha e reintroduzindo conflito. *Footprint aproximado:* `LongAdder[64]` com uma `Cell` ativa por adder ≈ 64 × (objeto `LongAdder` + `Cell` padded) — dezenas de KB, desprezível. Um `long[64]` com padding de 16 (`long[1024]`) = 8 KB, ainda menor, e é a alternativa se você quiser evitar a alocação de células e não precisar da expansão dinâmica. Um `@Contended long[64]` em campos separados de uma classe ≈ 64 × 136 bytes ≈ 8,7 KB mais o custo das flags de build.

**A2:** *Primeiro, se aplica?* Verifique o coletor: com ZGC ou Shenandoah, `-XX:+UseNUMA` não produz o efeito descrito e a discussão termina aí. Com G1 (JDK 14+) ou Parallel, prossegue. *Comportamento:* `UseNUMA` faz a JVM alocar TLABs no nó da thread que aloca. No cenário descrito, as **produtoras** alocam os objetos, então os objetos nascem nos nós das produtoras. As **consumidoras**, em número três vezes maior e espalhadas pelos dois nós, acessam esses objetos — e boa parte desses acessos será remota. `UseNUMA` otimiza a localidade de **alocação**, e o padrão produtor-consumidor separa quem aloca de quem consome: **a flag ajuda pouco, e pode até prejudicar**, ao concentrar os objetos nos nós das 8 produtoras enquanto 24 consumidoras os leem de todos os lados. Some a isso a promoção para a old gen, que move objetos sem consideração pelo nó da consumidora. *Arquitetura proposta:* **particionar por nó, e não distribuir**. Duas instâncias lógicas independentes, cada uma confinada a um nó com `numactl --cpunodebind --membind`, com produtoras e consumidoras da mesma partição no mesmo nó, e o particionamento do trabalho feito a montante (por hash da chave, por exemplo). Cada acesso passa a ser local por construção. *Trade-off:* você abre mão de metade da banda agregada de memória por instância e ganha determinismo de latência; passa a operar dois processos ou duas partições lógicas, com o custo operacional correspondente; e o balanceamento entre partições vira sua responsabilidade — se a carga for assimétrica, um nó satura enquanto o outro fica ocioso. Meça as duas configurações: em cargas com boa afinidade de partição, o confinamento costuma vencer; em cargas com acesso realmente global, distribuir é a única opção viável.

**A3:** *Estrutura em três estágios, e o valor está no terceiro.* **Estágio 1 — curva de eficiência:** executar a carga com 1, 2, 4, 8 e 16 threads e calcular `E(N) = (thr_N / thr_1) / N`. A assinatura de false sharing é `E` **decrescente**, chegando a throughput absoluto menor com mais threads. **Estágio 2 — contadores:** `perf stat -e instructions,LLC-load-misses,L1-dcache-load-misses` em cada ponto da curva, computando MPKI e comparando **com o ponto de 1 thread da mesma aplicação**, não com um limiar externo. False sharing tem uma assinatura peculiar: o MPKI **cresce com o número de threads** para o mesmo trabalho lógico por thread. **Estágio 3 — descartes, que é o que separa um detector de um gerador de falsos positivos:** *(i) contenção de lock* — colete JFR e conte `jdk.JavaMonitorEnter` e `jdk.ThreadPark`; se houver volume relevante, o diagnóstico é lock, e a ausência deles é forte evidência a favor de false sharing, porque coerência de cache **não gera evento nenhum** (Tabela 1.7.2-4); confirme com a taxa de trocas de contexto, que é alta em contenção e baixa em false sharing. *(ii) limitação por working set* — meça o MPKI com **uma** thread: se já for alto com uma só, o problema é capacidade, e o crescimento com N é apenas competição pela LLC, não coerência; o teste decisivo é que capacidade **não piora o throughput absoluto** ao adicionar threads, enquanto coerência piora. *(iii) confirmação de layout* — para os candidatos que sobrarem, rodar JOL nas classes das stacks dominantes de `asprof -e LLC-load-misses` e verificar se há campos escritos por threads distintas dentro dos mesmos 64 bytes. *Relatório:* cinco candidatos ordenados por (queda de eficiência × MPKI relativo), cada um com a evidência dos três estágios e o veredito dos dois descartes explícito. Sem o estágio 3, o procedimento aponta false sharing em qualquer aplicação limitada por memória — que é a maioria delas.

</details>

---

## 13. Resumo Executivo

- **A linha de cache é a unidade indivisível do hardware:** 64 bytes em x86-64, mas **128 em Apple Silicon e POWER**. Verifique em vez de assumir — o valor determina toda a aritmética de padding.
- **Qualquer escrita invalida a linha inteira em todos os outros núcleos.** O MESI não sabe quais bytes cada núcleo usa, e é dessa ignorância que nasce o false sharing.
- **False sharing degrada em ordens de grandeza e não gera evento em nenhuma ferramenta de bloqueio.** A assinatura é de escalabilidade: o throughput **piora** ao adicionar threads.
- **Não calcule offsets de cabeça — rode o JOL.** `long` e `double` são alinhados a 8 bytes: com cabeçalho de 12, o primeiro `long` fica no offset **16**, e o buraco de 12 a 15 é preenchido por um campo de 4 bytes, se houver.
- **Compact Object Headers (JEP 519) é product no JDK 25**, com `-XX:+UseCompactObjectHeaders` e header de 8 bytes, desligado por default. Ele desloca todos os offsets — e, ao empacotar mais campos por linha, pode **agravar** o false sharing enquanto melhora o footprint.
- **`-XX:+CompactFields` não existe no baseline** (obsoleta no 15, expirada no 16), e `-XX:-UseEmptySlotsInSupers` foi removida no 23. O layout do JDK 15+ é o único.
- **O GC move objetos, e o alinhamento default é de 8 bytes — não 64.** Qualquer otimização baseada em endereço absoluto é desfeita na primeira compactação; só o padding **dentro** do objeto é estável.
- **`@Contended` usa 128 bytes por causa do prefetcher de linha adjacente**, não porque exista L1 de 128 bytes em x86. Em código de aplicação exige `--add-exports` **e** `-XX:-RestrictContended`; sem a segunda, é ignorada em silêncio.
- **`LongAdder` resolve o mesmo problema sem API interna** — suas `Cell` já são padded. Com poucas threads, `AtomicLong` vence; com muitas, a ordem se inverte.
- **Taxa relativa de miss não diagnostica nada sozinha.** Normalize por instrução (MPKI) e compare com o baseline da própria aplicação, não com um limiar publicado.
- **Em Java, `Particula[]` não é contíguo:** o array guarda referências. O problema do AoS aqui é indireção, não desperdício de banda — e transportar o raciocínio de `sizeof(struct)` do C leva à conclusão errada.
- **DRAM local custa ~80–100 ns e remota ~150–300 ns** (fator 2–3×). `-XX:+UseNUMA` só é implementado por Parallel GC e G1 (JEP 345, JDK 14, Linux) e melhora apenas a localidade de **alocação**.
- **Uma escrita `volatile` não faz flush de cache.** Ela drena o store buffer e proíbe reordenamento; a propagação é por invalidação do MESI. A confusão leva à correção errada.
- **Distinga false sharing de contenção de lock antes de agir:** lock aparece no JFR e em trocas de contexto; false sharing não aparece em lugar nenhum além dos contadores de hardware e da curva de escalabilidade.

---

## 14. Próximo Módulo

### Conexão com o Módulo 1.8.1

Este módulo encerra o Pilar 7 no Nível 1. Você percorreu a pilha inteira de baixo para cima: o kernel em 1.7.1, o silício aqui. Sabe medir latência de uma operação individual, ver o layout de um objeto e reconhecer quando o hardware — e não o seu algoritmo — é o limite.

O **Módulo 1.8.1 — Load Testing: Fundamentos, JMeter e k6** abre o Pilar 8 (Engenharia & Operação em Produção) e muda a escala de observação: do nanossegundo de uma linha de cache para o comportamento do sistema completo sob carga sustentada.

A ligação é direta e nos dois sentidos. Os tetos que você aprendeu a identificar aqui — coerência de cache, banda de memória, latência NUMA — determinam o throughput máximo alcançável de um serviço. O teste de carga é o que revela se você chegou perto desse teto ou se parou muito antes por outro motivo. E é onde a estatística do Módulo 1.1.2 e a Lei de Little do 1.1.3 voltam a ser exigidas.

### O que você aprenderá

- A diferença entre load, stress, soak e spike testing — e qual pergunta cada um responde.
- JMeter para cenários HTTP com think time e ramp-up; k6 para scripting e métricas customizadas.
- *Coordinated omission*: por que a maioria das ferramentas mente sobre a cauda de latência, e como corrigir.
- Little's Law aplicada à interpretação de resultados, incluindo o cálculo de concorrência a partir de throughput e latência.
- Como correlacionar o resultado do teste com métricas de JVM: pausa de GC, saturação de pool, taxa de cache miss.

### Evolução de conhecimento

**Tabela 1.7.2-5 — Do nanossegundo ao sistema**

| Conceito em 1.7.2 | Como evolui em 1.8.1 |
|---|---|
| Latência de uma operação (ns) | Latência de uma requisição (ms) e sua distribuição |
| Curva de eficiência de escala com threads | Curva de throughput × concorrência do sistema |
| MPKI comparado ao baseline | Regressão de performance detectada em CI |
| "Meça, não estime" aplicado a uma classe | O mesmo princípio aplicado ao sistema completo |
| O hardware como teto | Descobrir se o teto atingido é o do hardware ou outro |

---

### Leitura adicional canônica

| Fonte | Tipo | Por que ler |
|---|---|---|
| [Ulrich Drepper — "What Every Programmer Should Know About Memory" (2007)](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) | Paper | Ainda a explicação mais completa de hierarquia de cache, associatividade e coerência. Os números de latência envelheceram; os mecanismos, não. |
| [JEP 519 — Compact Object Headers](https://openjdk.org/jeps/519) | JEP | Product no JDK 25: o header de 8 bytes, a motivação e as implicações de footprint e densidade. |
| [JEP 450 — Compact Object Headers (Experimental)](https://openjdk.org/jeps/450) | JEP | O detalhamento técnico do novo formato de mark word, mais completo que o da JEP 519. |
| [JOL — Java Object Layout](https://github.com/openjdk/jol) | Ferramenta | A ferramenta e, sobretudo, os [samples](https://github.com/openjdk/jol/tree/master/jol-samples): cada um demonstra um aspecto do layout, inclusive false sharing e `@Contended`. |
| [Aleksey Shipilëv — "JVM Anatomy Quarks"](https://shipilev.net/jvm/anatomy-quarks/) | Blog | Vários quarks tratam diretamente deste módulo: layout de objeto, alinhamento, `@Contended` e o custo de compartilhar linha. Metodologia reproduzível em todos. |
| [JEP 345 — NUMA-Aware Memory Allocation for G1](https://openjdk.org/jeps/345) | JEP | O escopo real de `-XX:+UseNUMA`: quais coletores, qual plataforma, e o que ele faz de fato. |
| [JEP 508 — Vector API (Tenth Incubator)](https://openjdk.org/jeps/508) | JEP | O estado da vetorização no baseline — ainda em incubação, e por que depende do Valhalla. |
| [`java.util.concurrent.atomic.LongAdder` — JavaDoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html) | Documentação | A justificativa de projeto está no próprio JavaDoc: quando preferir a `AtomicLong` e por quê. |
| Intel — *64 and IA-32 Architectures Optimization Reference Manual* | Manual | A fonte para prefetchers, PEBS e o comportamento de linha adjacente. Denso; consulte por tópico. |
