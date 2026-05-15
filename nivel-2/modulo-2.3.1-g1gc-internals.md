# Módulo 2.3.1 — G1GC Internals: Regiões, Remembered Sets e Concurrent Marking

> **Pré-requisitos:** módulos 1.3.1 (GC Foundations), 1.3.2 (Lendo GC Logs), 2.2.3 (Safepoints)
> **Tempo estimado:** 6 horas
> **Pilar:** 3 — Garbage Collection
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um serviço de análise em tempo real usava G1GC com `MaxGCPauseMillis=200`. Os GC logs mostravam que a maioria das coleções era Young GC com 15-30ms. Mas o p99 de latência era 450ms.

A causa: Mixed GC collections ocorrendo a cada 3-4 minutos com pauses de 350-450ms. O G1 estava sendo forçado a coletar muita Old Generation em cada Mixed GC porque a **taxa de promoção** estava alta — objetos sobreviviam ao Young GC e eram promovidos para Old mais rápido do que o G1 conseguia coletá-los de volta.

O time tinha configurado apenas `MaxGCPauseMillis=200` e esperava que o G1 "se ajustasse automaticamente". O G1 tentava respeitar o limite de 200ms, mas quando a Old Generation estava quase cheia, era forçado a coletar mais regiões em um único Mixed GC — violando o limite.

Para resolver, era necessário entender:
1. Como o G1 divide o heap em regiões
2. Como ele decide quais regiões coletar (e qual o critério)
3. Como funciona o concurrent marking que informa essas decisões
4. Como o Remembered Set permite coletar regiões individualmente

Sem esse entendimento interno, tuning do G1 é adivinhar parâmetros.

> 📚 **Fonte primária:** Detlefs, D. et al. "Garbage-First Garbage Collection" (ISMM 2004); OpenJDK source `hotspot/src/share/vm/gc/g1/`; Aleksey Shipilëv — "G1 GC: The Details" (JVMLS 2016).

---

## 2. Modelo mental

### 2.1 O heap do G1: regiões, não gerações fixas

Ao contrário de GCs tradicionais com Young/Old de tamanhos fixos, o G1 divide o heap em **regiões** de tamanho fixo e uniforme:

```
G1 Heap (exemplo: 4 GB, regiões de 2 MB = 2048 regiões):

[E][E][E][S][S][O][O][E][H][H][O][E][E][O][O][F]...
 ↑               ↑  ↑  ↑        ↑              ↑
Eden           Surv Old Huge                 Free

E = Eden region (Young Gen)
S = Survivor region (Young Gen)
O = Old region (Old Gen)
H = Humongous region (para objetos grandes)
F = Free region (disponível para qualquer uso)
```

**Vantagens desta abordagem:**
- O tamanho relativo de Young/Old pode mudar dinamicamente
- Qualquer subconjunto de regiões pode ser coletado em um GC (não é tudo-ou-nada)
- O G1 pode coletar prioritariamente as regiões com mais lixo (Garbage-First)

### 2.2 Tamanho das regiões

```
Tamanho de região = max(1 MB, roundup_power_of_2(heap_size / 2048))

Exemplos:
- 1 GB heap: regiões de 1 MB (1024 regiões)
- 4 GB heap: regiões de 2 MB (2048 regiões)
- 8 GB heap: regiões de 4 MB (2048 regiões)
- 32 GB heap: regiões de 16 MB (2048 regiões)

Configuração manual: -XX:G1HeapRegionSize=N  (N deve ser potência de 2, entre 1-32 MB)
```

> ⚠️ **Armadilha:** Não alterar `G1HeapRegionSize` sem entender o impacto. Regiões menores = mais regiões = mais overhead de Remembered Set. Regiões maiores = menos granularidade para Garbage-First.

---

## 3. Mecânica interna

### 3.1 Young GC (Evacuation Pause)

A coleta Young no G1 é sempre **stop-the-world**. O G1 coleta TODAS as regiões Eden e copia sobreviventes para regiões Survivor (ou Old, se old enough).

**Processo:**
1. **Stop-the-world:** todas as threads param
2. **Root scanning:** encontra todas as referências GC root (stacks, statics, JNI)
3. **Remembered Set scan:** encontra referências de Old → Young (inter-regional)
4. **Evacuation:** copia objetos vivos de Eden e Survivor para novas regiões
5. **Update references:** atualiza todas as referências para os novos endereços
6. **Resume:** threads retomam

**Por que Young GC é rápido:**
- O G1 dimensiona o Young Gen para que a pause target (`MaxGCPauseMillis`) seja respeitada
- Mais Eden regiões = GC menos frequente mas mais longo; menos Eden = mais frequente mas mais curto
- O G1 usa um preditor (modelo de tempo) para estimar quanto tempo levará o próximo Young GC e ajusta o número de regiões

### 3.2 Remembered Set (RSet)

O Remembered Set é o mecanismo que permite ao G1 coletar **apenas uma região** sem escanear todo o heap.

**O problema:** quando coletando a região R, precisamos saber quais objetos em R são referenciados por objetos fora de R (para não coletar objetos vivos). Sem RSet, seria necessário escanear todo o heap.

**A solução:** cada região mantém um RSet — um conjunto de cards (blocos de 512 bytes) de outras regiões que contêm referências para dentro desta região.

```
Região A (Old):
  Objeto X em A.offset=1024 tem campo que aponta para objeto Y em Região B

Região B:
  RSet de B contém: {(Região A, card contendo offset 1024)}
  = "Região A, card que cobre bytes 1024-1535, tem referência para mim"

Quando G1 coleta Região B:
  1. Escaneia os cards listados no RSet de B
  2. Em cada card, escaneia os ~512 bytes procurando referências para B
  3. Encontra referência de X → Y
  4. Atualiza a referência após mover Y
```

**Custo do RSet:**
- Espaço: cada entrada no RSet é ~8 bytes. Um heap com muitas inter-regional references tem RSets grandes.
- Manutenção: toda escrita de referência em código compilado gera um **write barrier** que registra o card no RSet.

### 3.3 Card Table e Write Barrier

O **Card Table** é uma tabela de bits/bytes onde cada entrada representa 512 bytes do heap. Quando um objeto é escrito (modificado), o G1 marca o card correspondente como "dirty".

```
Write barrier (inserido pelo JIT para toda store de referência):
  obj.field = newValue;
  // + instruções inseridas pelo JIT:
  card_table[address_of_obj >> 9] = dirty;  // marcar card como sujo
  // (>> 9 divide por 512, o tamanho do card)
```

Um **refinement thread** em background processa os dirty cards e atualiza os RSets das regiões alvo. Isso acontece **concorrentemente** — não para as threads da aplicação.

**Custo do write barrier:** ~2-5 instruções assembly por store de referência. Em hot paths com muitas escritas de referência, isso pode ser mensurável (1-5% de overhead tipicamente).

### 3.4 Concurrent Marking

O Concurrent Marking é o processo que identifica quais objetos na Old Generation estão vivos — informação necessária para decidir quais regiões coletar no Mixed GC.

**Fases do Concurrent Marking:**

```
1. Initial Mark (STW, piggyback no Young GC):
   - Marca os objetos GC root como vivos
   - Inicia o concurrent marking

2. Concurrent Mark (paralelo com aplicação):
   - Múltiplas threads de marcação percorrem o grafo de objetos
   - Usam SATB (Snapshot-At-The-Beginning) para consistência

3. Remark (STW, curto):
   - Processa o restante do SATB buffer
   - Finaliza a marcação

4. Cleanup (STW, muito curto):
   - Identifica regiões completamente lixo → recicla imediatamente
   - Calcula live data por região (para o Mixed GC planner)
   
5. Concurrent Cleanup:
   - Devolve regiões 100% lixo ao free pool
```

### 3.5 SATB: Snapshot-At-The-Beginning

O **SATB** garante que o concurrent marking não perca objetos que foram referenciados antes do marking começar mas cuja referência foi apagada durante o marking.

Sem SATB:
```
Antes do marking: A → B → C (B e C estão vivos)
Durante o marking (thread app):
  app: B.ref = null  (remove referência de B para C)
  app: A.ref = C     (adiciona referência de A para C — mas A já foi marcado!)
Marking thread: marca B mas não encontra C via B (referência removida)
Resultado: C é considerado morto — ERRADO. C foi movido para A.
```

Com SATB:
- Um **pre-write barrier** registra o valor ANTERIOR da referência antes da escrita
- O marking thread processa esses "valores anteriores" no buffer SATB
- Mesmo que a referência seja removida, o objeto é mantido vivo se estava vivo no snapshot inicial

```
Pre-write barrier (por toda store de referência):
  // Antes: obj.field = newValue
  old_value = obj.field;
  if (old_value != null) {
    satb_buffer.add(old_value);  // preserva valor anterior
  }
  obj.field = newValue;
```

**Custo do SATB barrier:** adiciona overhead em toda store de referência — similar ao card table write barrier, mas com checagem de null adicional.

### 3.6 Mixed GC

Após o Concurrent Marking, o G1 sabe quais regiões Old têm pouco lixo e quais têm muito. O **Mixed GC** coleta:
- Todas as regiões Young (como no Young GC)
- ALGUMAS regiões Old (as com mais lixo — Garbage-First)

**Critério de seleção de regiões Old:**
- Ordena regiões Old por percentual de lixo (descrescente)
- Seleciona as N primeiras, onde N é calculado para respeitar `MaxGCPauseMillis`
- Mínimo de `G1MixedGCCountTarget` Mixed GCs antes de parar

```
Exemplo: 100 regiões Old, 60% de lixo médio, MaxGCPauseMillis=200ms
G1 estima: cada região Old leva ~15ms para evacuar
→ coleta ~13 regiões por Mixed GC (13 × 15ms = 195ms < 200ms)
→ com G1MixedGCCountTarget=8, faz 8 Mixed GCs para coletar as 100 regiões
```

### 3.7 Humongous Objects

Objetos maiores que 50% do tamanho da região são alocados como **humongous objects** — em regiões dedicadas contíguas:

```
Objeto de 5 MB em heap com regiões de 2 MB:
[H][H][H]  ← 3 regiões humongous (6 MB alocados para 5 MB de objeto)
            ← 1 MB desperdiçado (fragmentação interna)
```

> ⚠️ **Armadilha:** Objetos humongous são alocados diretamente na Old Generation e só são coletados durante Concurrent Marking + Cleanup (não no Young GC). Muitos objetos humongous = pressão na Old Gen = mais Mixed GCs.

Identificar objetos humongous nos logs:
```
-Xlog:gc+humongous=info
# Output: "Humongous allocation: size=X bytes, region(s)=Y"
```

---

## 4. Como observar (instrumentação)

### 4.1 GC Logs para G1 (JDK 21)

```bash
java -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
     -XX:+UseG1GC \
  -jar app.jar

# Decodificando o log G1:
# [gc,start] GC(42) Pause Young (Normal) (G1 Evacuation Pause)
# [gc,heap] GC(42) Eden regions: 150->0(150)
# [gc,heap] GC(42) Survivor regions: 15->25(25)
# [gc,heap] GC(42) Old regions: 200->205(512)
# [gc,heap] GC(42) Humongous regions: 3->3
# [gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 512M->412M(2048M) 23.456ms

# Formato da linha de resumo:
# GC(N) <tipo> <heap_before>-><heap_after>(<heap_max>) <pause_ms>
```

### 4.2 Componentes de tempo do G1

```bash
-Xlog:gc+phases=info:file=gc_phases.log

# Output mostra breakdown de cada fase:
# [gc,phases] GC(42)   Pre Evacuate Collection Set: 0.3ms
# [gc,phases] GC(42)   Merge Heap Roots: 1.2ms
# [gc,phases] GC(42)   Evacuate Collection Set: 18.7ms  ← maior parte
# [gc,phases] GC(42)   Post Evacuate Collection Set: 2.1ms
# [gc,phases] GC(42)   Other: 0.9ms
```

### 4.3 Monitorando RSets e Concurrent Marking

```bash
# RSets e card table:
-Xlog:gc+remset=trace:file=gc_remset.log

# Concurrent marking:
-Xlog:gc+marking=debug:file=gc_mark.log

# Resumed output:
# [gc,marking] GC(42) Concurrent Mark From Roots
# [gc,marking] GC(42)   Concurrent Mark From Roots 234.5ms
# [gc,marking] GC(42) Concurrent Preclean
# ...
```

### 4.4 JFR para G1

```bash
jcmd <pid> JFR.start settings=profile duration=120s filename=g1.jfr

# Eventos G1 relevantes no JMC:
# jdk.G1HeapRegionTypeChange: quando regiões mudam de tipo
# jdk.G1GarbageCollection: detalhes de cada coleta
# jdk.GCHeapSummary: estado do heap antes/depois
# jdk.OldObjectSample: objetos antigos (para diagnóstico de promotion)
```

---

## 5. Como medir corretamente

### 5.1 Métricas chave do G1

**Taxa de alocação (allocation rate):**
```
Allocation rate = bytes alocados / tempo
= (Eden size antes do GC) / (intervalo entre GCs)
```

Alta taxa de alocação → GCs Young mais frequentes → mais STW por unidade de tempo.

**Taxa de promoção (promotion rate):**
```
Promotion rate = bytes sobrevivendo para Old / tempo
= (Old size após GC - Old size antes do GC) / tempo
```

Alta taxa de promoção → Old enche mais rápido → mais Mixed GCs.

```python
# Análise de logs G1
import re
import sys

def analyze_g1_log(log_path):
    pattern_young = re.compile(
        r'\[(\d+\.\d+)s\].*GC\(\d+\) Pause Young.*?(\d+)M->(\d+)M\((\d+)M\) (\d+\.\d+)ms'
    )
    pattern_old = re.compile(r'Old regions: (\d+)->(\d+)')
    
    events = []
    with open(log_path) as f:
        for line in f:
            m = pattern_young.search(line)
            if m:
                events.append({
                    'time': float(m.group(1)),
                    'before_mb': int(m.group(2)),
                    'after_mb': int(m.group(3)),
                    'pause_ms': float(m.group(5))
                })
    
    if len(events) < 2:
        print("Poucos eventos para análise")
        return
    
    total_time = events[-1]['time'] - events[0]['time']
    total_allocated = sum(e['before_mb'] - events[i-1]['after_mb']
                         for i, e in enumerate(events[1:], 1))
    
    print(f"Período analisado: {total_time:.1f}s")
    print(f"Taxa de alocação: {total_allocated / total_time:.1f} MB/s")
    pauses = [e['pause_ms'] for e in events]
    print(f"Pause p50: {sorted(pauses)[len(pauses)//2]:.1f}ms")
    print(f"Pause p99: {sorted(pauses)[int(len(pauses)*0.99)]:.1f}ms")
    print(f"Pause MAX: {max(pauses):.1f}ms")

analyze_g1_log(sys.argv[1])
```

### 5.2 Identificando regiões problemáticas

```bash
# Ver ocupação das regiões (para identificar fragmentação):
jcmd <pid> GC.heap_info

# Ver histograma de objetos por tipo (quem está ocupando Old):
jcmd <pid> GC.class_histogram

# Output:
#  num     #instances         #bytes  class name
#    1:        523141       41851280  byte[]
#    2:        248324       19865920  java.lang.String
#    3:         45231       15678432  com.myapp.LargeObject
```

---

## 6. Tuning & decisões

### 6.1 Parâmetros fundamentais do G1

| Flag | Default | Descrição | Quando ajustar |
|------|---------|-----------|----------------|
| `-XX:MaxGCPauseMillis` | 200ms | Pause target | Ajuste para seu SLO |
| `-XX:G1NewSizePercent` | 5 | % mínimo do heap para Young | Se Young GCs muito frequentes |
| `-XX:G1MaxNewSizePercent` | 60 | % máximo do heap para Young | Limitar se promoção excessiva |
| `-XX:G1MixedGCLiveThresholdPercent` | 85 | Região é coletável se dados vivos ≤ X% (lixo ≥ 100-X%) | Aumentar para coletar regiões com mais dados vivos |
| `-XX:G1HeapWastePercent` | 5 | % de lixo tolerável sem Mixed GC | Aumentar para reduzir frequência de Mixed GC |
| `-XX:G1MixedGCCountTarget` | 8 | Max de Mixed GCs antes de parar | Reduzir para coletar mais por Mixed GC |
| `-XX:G1OldCSetRegionThresholdPercent` | 10 | % máximo de regiões Old por Mixed GC | Controla duração de Mixed GC |
| `-XX:InitiatingHeapOccupancyPercent` | 45 | % do heap que dispara concurrent marking | Reduzir se Old enche antes do marking completar |

### 6.2 Processo de tuning sistemático

**Passo 1: Analisar pauses e suas causas**
```bash
# Separar Young GC de Mixed GC nos logs:
grep "Pause Young" gc.log | awk '{print $NF}' | sort -n  # Young pauses
grep "Pause Mixed" gc.log | awk '{print $NF}' | sort -n  # Mixed pauses
```

**Passo 2: Se Young GCs violam o SLO**
- Reduzir `MaxGCPauseMillis` → G1 reduz tamanho do Young Gen
- Ou aumentar heap para dar mais espaço ao Young Gen

**Passo 3: Se Mixed GCs violam o SLO**
- Aumentar `G1MixedGCCountTarget` → mais Mixed GCs menores
- Reduzir `G1OldCSetRegionThresholdPercent` → menos regiões Old por Mixed GC
- Reduzir `InitiatingHeapOccupancyPercent` → marking começa mais cedo (Old fica menos cheia)

**Passo 4: Se há Allocation Failure GCs**
- `GC(N) Pause Young (Allocation Failure)` → heap insuficiente ou taxa de alocação muito alta
- Aumentar heap ou reduzir taxa de alocação (profiling de allocations necessário)

**Passo 5: Se há objetos humongous excessivos**
- Aumentar `G1HeapRegionSize` para que objetos grandes não sejam humongous
- Ou: redesenhar objetos para evitar alocação de grandes arrays temporários

### 6.3 Diagnóstico de "to-space exhausted"

```
[gc] GC(42) To-space exhausted
```

Este erro indica que o G1 não tem regiões livres suficientes para evacuar os sobreviventes do Young GC. Causa uma Full GC de emergência (stop-the-world longo).

**Causas:**
1. Heap muito pequeno para a taxa de alocação
2. Objetos humongous consumindo muitas regiões
3. RSets muito grandes consumindo memória extra
4. Taxa de promoção muito alta (Old enche rápido)

**Diagnóstico:**
```bash
-Xlog:gc*:file=gc_full.log:time,uptime
# Procurar "Full GC" imediatamente antes ou depois de "To-space exhausted"
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Confiar que `MaxGCPauseMillis` é um hard limit

`MaxGCPauseMillis` é um **objetivo de melhor esforço**, não um hard limit. O G1 tentará respeitá-lo, mas situações de "allocation failure" ou "to-space exhausted" forçam GCs que violam o objetivo.

Em carga extrema, o G1 pode não conseguir coletar rápido o suficiente independente do `MaxGCPauseMillis`.

### 7.2 Definir `-Xmn` com G1

`-Xmn` (tamanho fixo do Young Gen) desabilita o auto-sizing dinâmico do G1. Com tamanho fixo, o G1 não pode ajustar o Young Gen para respeitar `MaxGCPauseMillis`. Sempre usar `G1NewSizePercent` e `G1MaxNewSizePercent` em vez de `-Xmn`.

### 7.3 `-XX:+DisableExplicitGC` vs `System.gc()`

`System.gc()` dispara um Full GC no G1 por padrão. Em aplicações que chamam `System.gc()` (como frameworks ou código legado), isso causa pauses longas inesperadas.

Opções:
```bash
-XX:+ExplicitGCInvokesConcurrent  # System.gc() → concurrent GC (mais suave)
-XX:+DisableExplicitGC            # Ignora System.gc() completamente
```

### 7.4 Ignorar o overhead do RSet

Em sistemas com muitas referências inter-regionais (ex: grafos complexos, caches com muitas referências), o tamanho dos RSets pode crescer dramaticamente, consumindo memória extra e aumentando o tempo de Merge Heap Roots nas GC pauses.

```bash
# Verificar tamanho dos RSets:
-Xlog:gc+remset=debug
# "Remembered Set sizes:" no log mostra o tamanho por tipo de região
```

---

## 8. Casos reais / war stories

### 8.1 Mixed GC quebrando SLO de processamento de eventos

Um pipeline de processamento de eventos tinha Mixed GCs de 800ms a cada 5 minutos. O `MaxGCPauseMillis=200` estava sendo completamente ignorado.

Análise dos logs:
```
[gc,phases] GC(89) Evacuate Collection Set: 789.3ms
[gc,phases] GC(89)   Parallel Time: 775.1ms, GC Workers: 8
[gc,phases] GC(89)     Ext Root Scanning (ms): min=0.1, avg=0.2, max=0.3
[gc,phases] GC(89)     Merge RS (ms): min=0.8, avg=3.1, max=9.2
[gc,phases] GC(89)     Object Copy (ms): min=720.3, avg=753.2, max=775.0  ← aqui!
```

"Object Copy" de 753ms médio — o G1 estava copiando 180 regiões Old em um único Mixed GC (muito mais que o usual). Por quê?

O `G1OldCSetRegionThresholdPercent=10` estava configurado, mas o heap era de 32 GB = 2.048 regiões. 10% = 204 regiões por Mixed GC. Com regiões de 16 MB e dados densos, evacuar 204 regiões levava 800ms.

Solução:
1. Reduzir `G1OldCSetRegionThresholdPercent=3` (3% × 2048 = ~61 regiões por Mixed GC)
2. Aumentar `G1MixedGCCountTarget=20` (mais Mixed GCs, cada um menor)
3. Reduzir `InitiatingHeapOccupancyPercent=35` (marking começa mais cedo)

Resultado: Mixed GCs caíram para 150-180ms (respeitando o SLO de 200ms).

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Diagnosticar um sistema com G1GC mal configurado, identificar a causa raiz das pauses longas, e aplicar o tuning correto.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Heap: 2 GB (-Xms2g -Xmx2g)
Tempo esperado: 90 minutos
```

### 9.3 Aplicação para tuning

```java
// G1TuningLab.java — simula workload com promoção alta
import java.util.*;
import java.util.concurrent.*;

public class G1TuningLab {
    // Cache simulando retenção de objetos no Old Gen
    static final List<byte[]> oldGenRetainer = new ArrayList<>();
    static volatile boolean running = true;
    
    public static void main(String[] args) throws Exception {
        System.out.println("PID: " + ProcessHandle.current().pid());
        
        // Thread que retém objetos no Old Gen (simula cache de longa vida)
        Thread retainer = new Thread(() -> {
            while (running) {
                // Adiciona 10 MB a cada 100ms — taxa de promoção ~100 MB/s
                oldGenRetainer.add(new byte[10 * 1024 * 1024]);
                if (oldGenRetainer.size() > 100) {
                    oldGenRetainer.remove(0);  // remove o mais antigo
                }
                try { Thread.sleep(100); } catch (InterruptedException e) { break; }
            }
        }, "old-gen-retainer");
        
        // Threads de processamento que alocam muito no Young Gen
        ExecutorService workers = Executors.newFixedThreadPool(8);
        for (int i = 0; i < 8; i++) {
            workers.submit(() -> {
                while (running) {
                    // Aloca arrays temporários (morrem rápido — ficam no Young)
                    byte[] temp = new byte[1024 * 1024];  // 1 MB
                    Arrays.fill(temp, (byte) 1);
                    // Processa e descarta — object fica temporariamente referenciado
                    processData(temp);
                }
            });
        }
        
        retainer.start();
        Thread.sleep(120_000);  // 2 minutos
        running = false;
        workers.shutdown();
        retainer.join();
    }
    
    static int processData(byte[] data) {
        int sum = 0;
        for (byte b : data) sum += b;
        return sum;
    }
}
```

### 9.4 Experimentos de configuração

**Configuração 1: Default problemático**
```bash
java -XX:+UseG1GC \
     -Xms2g -Xmx2g \
     -Xlog:gc*:file=gc_default.log:time,uptime,level,tags \
     -XX:MaxGCPauseMillis=50 \
     G1TuningLab
```

**Configuração 2: Tuning aplicado**
```bash
java -XX:+UseG1GC \
     -Xms2g -Xmx2g \
     -Xlog:gc*:file=gc_tuned.log:time,uptime,level,tags \
     -XX:MaxGCPauseMillis=50 \
     -XX:InitiatingHeapOccupancyPercent=35 \
     -XX:G1MixedGCCountTarget=12 \
     -XX:G1OldCSetRegionThresholdPercent=5 \
     -XX:G1MixedGCLiveThresholdPercent=85 \
     G1TuningLab
```

### 9.5 Critérios de sucesso

Comparar os logs das duas configurações:
1. Identificar a frequência e duração das Mixed GC pauses em cada configuração
2. Confirmar que a Configuração 2 tem Mixed GC pauses menores (mais próximas de 50ms)
3. Identificar no log de fases (`gc+phases`) qual componente da pause é o maior em cada caso
4. Calcular a taxa de promoção aproximada (crescimento da Old entre GCs consecutivos)

---

## 10. Leitura adicional canônica

1. **Detlefs et al. — "Garbage-First Garbage Collection" (ISMM 2004)**
   - Paper original do G1GC. Algoritmos fundamentais descritos pelos próprios autores.

2. **Aleksey Shipilëv — "G1GC: The Details" (JVMLS 2016)**
   - Palestra técnica mais completa sobre os internals do G1. Disponível no YouTube.

3. **Monica Beckwith — "G1 GC: Latest and Greatest" (JavaOne 2016)**
   - Apresentação de evolução do G1 e melhores práticas de tuning.

4. **OpenJDK G1GC source — hotspot/src/share/vm/gc/g1/**
   - Código fonte do G1 no OpenJDK. Comentários extensivos.

5. **GCEasy — https://gceasy.io**
   - Ferramenta online de análise de GC logs com visualizações e recomendações.

6. **JVM GC Tuning Guide — Oracle/Amazon**
   - Guias práticos de tuning do G1 para cargas específicas.

---

## 11. Auto-avaliação

**Questão 1 — Mecanismo:**
Explique por que o G1GC precisa do Remembered Set para coletar apenas uma região sem escanear todo o heap. O que aconteceria sem o RSet?

**Questão 2 — Diagnóstico:**
Nos logs G1, você vê `To-space exhausted` seguido de um Full GC de 8 segundos. Liste 3 causas possíveis e como você identificaria qual delas está ocorrendo.

**Questão 3 — Por que:**
Por que objetos humongous são problemáticos para o G1? Por que eles são alocados diretamente na Old Generation e não no Young Gen?

**Questão 4 — O que aconteceria se:**
Você aumenta `InitiatingHeapOccupancyPercent` de 45 para 70. Que efeito isso tem na frequência do Concurrent Marking? Na ocupação da Old Generation quando o Marking começa? No risco de "allocation failure"?

**Questão 5 — Tuning:**
Um serviço tem p99 de pause de 500ms com G1. Os logs mostram que as Mixed GC pauses são a causa, com "Object Copy" de 450ms. O heap é de 16 GB com G1HeapRegionSize=8MB e G1MixedGCCountTarget=8. Calcule quantas regiões Old o G1 está tentando evacuar por Mixed GC (usando o default de G1OldCSetRegionThresholdPercent=10), e proponha configurações para reduzir a pause para < 100ms sem aumentar o heap.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
Sem RSet: para coletar região R, seria necessário escanear TODO o heap para encontrar referências externas para objetos em R (caso contrário, um objeto em R poderia ser considerado lixo mesmo sendo referenciado de fora de R). Com N regiões, isso seria O(N) de custo por coleta. Com RSet: cada região mantém um índice de quais cards em outras regiões têm referências para ela. O scan é O(|RSet|), proporcional ao número de referências inter-regionais — muito menor que escanear todo o heap.

**Q2:**
Causas: (1) Heap insuficiente: o espaço disponível para evacuar sobreviventes acabou porque o heap está muito cheio. Identificação: verificar `heap_used/heap_max` antes do evento — se > 90%, o heap está subcalibrado. (2) Taxa de promoção muito alta: Old Gen enchendo mais rápido que o Concurrent Marking consegue liberar espaço. Identificação: medir crescimento de Old entre Young GCs consecutivos (taxa de promoção). (3) Objetos humongous excessivos: consumindo muitas regiões, deixando poucas para evacuação. Identificação: `-Xlog:gc+humongous=info` mostra alocações humongous; se frequentes e grandes, esse é o problema.

**Q3:**
Objetos humongous são problemáticos porque: (1) Desperdiçam espaço (fragmentação interna — um objeto de 5 MB em regiões de 4 MB usa 2 regiões = 8 MB alocados); (2) São alocados na Old Gen, que só é coletada durante Mixed GC (após Concurrent Marking) — não durante os Young GCs frequentes; (3) Um único objeto pode consumir múltiplas regiões, reduzindo a granularidade do Garbage-First. São alocados na Old Gen porque o Young Gen usa regiões de tamanho uniforme e não pode spans múltiplas regiões — a lógica de cópia do Young GC não suporta objetos que excedem o tamanho de uma região.

**Q4:**
Com IHOP=70 (versus 45): O Concurrent Marking começa mais tarde (quando Old Gen está 70% cheia). Isso significa: (1) Menos frequent Concurrent Markings (bem, começa quando Old está mais cheia); (2) Maior risco de "allocation failure" — se a Old Gen encher completamente antes do marking terminar, o G1 não tem informação suficiente para Mixed GC e pode ser forçado a fazer Full GC; (3) Mixed GCs terão mais regiões para coletar (Old Gen mais cheia quando marking começa). Para sistemas com alta taxa de promoção, IHOP alto é arriscado.

**Q5:**
Com G1OldCSetRegionThresholdPercent=10 e 16 GB heap + 8 MB regiões = 2048 regiões totais: 10% de 2048 = 204 regiões Old por Mixed GC. Se cada região demora ~450ms/204 ≈ 2.2ms para evacuar, reduzir para 45 regiões por Mixed GC (≈ ~100ms) requer OldCSetRegionThresholdPercent ≈ 45/2048 ≈ 2.2%. Configurações propostas:
- `G1OldCSetRegionThresholdPercent=2` → ~40 regiões por Mixed GC → ~88ms de Object Copy
- `G1MixedGCCountTarget=20` → mais Mixed GCs para cobrir as mesmas regiões (20 GCs × 40 regiões = 800 regiões por ciclo de marking)
- `InitiatingHeapOccupancyPercent=35` → marking começa mais cedo, menos lixo acumulado por ciclo
- Resultado esperado: Mixed GC pauses de ~100ms com mais frequência mas abaixo do SLO

</details>
