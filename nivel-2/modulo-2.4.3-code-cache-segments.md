# Módulo 2.4.3 — Code Cache: Segmentos, Fragmentação e CodeHeap Tuning

> **Pré-requisitos:** módulos 2.2.2 (Metaspace e Code Cache), 2.4.1 (PrintCompilation), 2.4.2 (Deoptimização)
> **Tempo estimado:** 4 horas
> **Pilar:** 4 — JIT Compilation & Otimizações
> **Nível:** 2 — Practitioner

---

## 1. Por que isto importa (motivação real)

Um serviço Java de processamento de stream estava operando bem durante dias. Então, sem aviso, a CPU subiu de 45% para 95% sem aumento de carga. O serviço não crashou. Não havia exceções. Os logs de aplicação estavam normais. Mas todas as operações ficaram 10× mais lentas.

O diagnóstico revelou:

```bash
jcmd <pid> Compiler.codecache
# CodeCache: size=245760Kb used=238947Kb max_used=239012Kb free=6813Kb
# 
# CodeHeap 'non-nmethods':  size=5700Kb  used=2834Kb  free=2865Kb
# CodeHeap 'profiled nmethods':  size=120064Kb  used=119834Kb  free=230Kb  ← CHEIO
# CodeHeap 'non-profiled nmethods':  size=120000Kb  used=116279Kb  free=3721Kb
```

O `profiled nmethods` heap estava com 230 KB livres — praticamente cheio. O JIT havia parado de compilar novas versões C1 de métodos. Com o fluxo de novos requests trazendo novos padrões de chamada, o sistema estava interpretando código que deveria estar compilado.

Aumentar `ReservedCodeCacheSize` de 240 MB para 512 MB e restartar o serviço resolveu o problema imediatamente.

> 📚 **Fonte primária:** JEP 197 (Segmented Code Cache); OpenJDK source `hotspot/src/share/vm/code/codeHeap.cpp`; Vladimir Kozlov — "Code Cache Overview" (OpenJDK wiki).

---

## 2. Modelo mental

### 2.1 Os três segmentos do Code Cache (JDK 9+)

```
Code Cache (total: ReservedCodeCacheSize)
│
├── Non-method code heap
│   ├── Runtime stubs (ex: arraycopy, safepoint)
│   ├── Interpreter dispatch tables
│   ├── Method adapters (interface entre interpreter e compiled)
│   └── Tamanho: ~5-7 MB, relativamente fixo
│
├── Profiled code heap (C1 compiled)
│   ├── Código de nível 1 (sem profiling)
│   ├── Código de nível 2 (com contadores de invocação)
│   ├── Código de nível 3 (com profiling completo de tipos)
│   ├── Métodos que ainda não atingiram nível 4
│   └── Tamanho: ~1/3 do total disponível
│
└── Non-profiled code heap (C2 compiled)
    ├── Código de nível 4 (C2 completo, mais otimizado)
    ├── Código intrínseco
    ├── Nível 1 de métodos pequenos (sem profiling necessário)
    └── Tamanho: ~2/3 do total disponível
```

**Por que a separação?**

Antes do JDK 9 (Code Cache monolítico), o JIT parava completamente quando o Code Cache enchia, independente de qual tipo de código tinha esgotado o espaço. Com a separação, a exaustão de um heap não afeta diretamente os outros — o sistema degrada de forma mais gradual e específica.

### 2.2 Ciclo de vida de um método no Code Cache

```
Método interpretado (sem Code Cache)
    │
    │ (invocações > CompileThreshold)
    ▼
Nível 1-3: profiled nmethods heap
    │
    │ (mais invocações + profiling coletado)
    ▼
Nível 4: non-profiled nmethods heap
    │
    │ (código de nível 1-3 fica "frio" — não mais necessário)
    ▼
Flushing de código frio (UseCodeCacheFlushing=true)
    ← código de nível 1-3 pode ser removido para liberar espaço
```

---

## 3. Mecânica interna

### 3.1 Alocação dentro do CodeHeap

Cada CodeHeap é um bloco contínuo de memória nativa dividido em **blocos de tamanho fixo** (default: 64 bytes). Cada método compilado ocupa um número inteiro de blocos.

```
CodeHeap structure:
┌─────────┬─────────┬─────────┬─────┬─────────┐
│ Block 0 │ Block 1 │ Block 2 │ ... │ Block N │
│ (used)  │ (used)  │ (free)  │     │ (used)  │
└─────────┴─────────┴─────────┴─────┴─────────┘
                       ↑
                 Fragmentação: blocos livres entre métodos

Free list: lista encadeada de blocos livres
→ Nova alocação: procura bloco livre de tamanho suficiente
→ Se não encontrar: "Code Cache full"
```

**Fragmentação:** Quando código compilado é removido (deoptimizado, flushed), o espaço fica fragmentado. Um método grande pode não caber em blocos livres não contíguos. O CodeHeap **não compacta** — não move código compilado para desfragmentar.

### 3.2 Flushing de código (UseCodeCacheFlushing)

Quando o Code Cache está próximo da capacidade (`CodeCacheMinimumFreeSpace` = 500 KB por padrão), o JIT ativa o flushing:

1. **Identifica código "frio":** métodos compilados que não foram executados recentemente (medido por contadores de invocação resfriados)
2. **Decompila os candidatos:** os métodos são marcados como `not entrant`
3. **Libera o espaço:** blocos são devolvidos à free list
4. **Compila novas demandas:** o espaço liberado pode ser usado para novos métodos

> ⚠️ **Armadilha:** O flushing pode remover código útil. Métodos que eram "frios" podem tornar-se "quentes" novamente — levando a recompilação. Em sistemas com muitos métodos e Code Cache pequeno, o JIT fica em um loop de compilar → flush → recompilar.

### 3.3 Distribuição de tamanho dos métodos compilados

```
Método C1 típico: 100-500 bytes de código nativo (de ~10-50 bytes de bytecode)
Método C2 típico: 500-10.000 bytes de código nativo (de ~10-500 bytes de bytecode)
Fator de expansão C1: ~10×
Fator de expansão C2: ~20-50×
```

Aplicações Spring Boot típicas compilam 10.000-30.000 métodos:
- Em C1 (profiled heap): 10.000 × 300 bytes ≈ 3 MB
- Em C2 (non-profiled heap): 20.000 × 3.000 bytes ≈ 60 MB

O Code Cache padrão de 240 MB é generoso para aplicações típicas, mas pode ser insuficiente para aplicações grandes ou com alto volume de geração dinâmica de código.

---

## 4. Como observar (instrumentação)

### 4.1 Monitorando o Code Cache

```bash
# Snapshot instantâneo do Code Cache:
jcmd <pid> Compiler.codecache

# Monitoramento contínuo (a cada 5s):
while true; do
  jcmd <pid> Compiler.codecache | grep -E "used=|free="
  sleep 5
done

# Via jstat (mais leve):
jstat -compiler <pid> 5000
# Output: Compiled Failed Invalid Time FailedType FailedMethod
# Monitorar "Compiled" crescendo → JIT ativo
# "Failed" crescendo → problema de compilação

# Via JFR:
jcmd <pid> JFR.start duration=60s filename=codecache.jfr
# Evento: jdk.CodeCacheFull (quando o cache enche)
# Evento: jdk.CodeCacheStatistics (periódico)
```

### 4.2 Verificando utilização por segmento

```bash
jcmd <pid> Compiler.codecache

# Output detalhado:
# CodeCache: size=245760Kb used=181423Kb max_used=181423Kb free=64337Kb
# CodeHeap 'non-nmethods':     size=5700Kb  used=2834Kb  free=2865Kb
# CodeHeap 'profiled nmethods': size=120064Kb used=85634Kb free=34430Kb
# CodeHeap 'non-profiled nmethods': size=120000Kb used=92955Kb free=27045Kb

# Calcular percentual de uso:
# profiled: 85634/120064 = 71.3% → OK
# non-profiled: 92955/120000 = 77.5% → monitorar
```

### 4.3 Prometheus metrics para Code Cache

```java
// Micrometer (Spring Boot Actuator) exporta Code Cache automaticamente:
// jvm_memory_used_bytes{area="nonheap",id="CodeHeap 'non-profiled nmethods'"}
// jvm_memory_max_bytes{area="nonheap",id="CodeHeap 'non-profiled nmethods'"}

// Dashboard Grafana: alertar quando qualquer heap > 80% da capacidade
```

---

## 5. Como medir corretamente

### 5.1 Baseline de Code Cache por tipo de aplicação

Execute a aplicação por 30 minutos com carga representativa e meça:

```bash
# Coletar baseline:
jcmd <pid> Compiler.codecache > codecache_baseline.txt

# Após 30 min de carga:
jcmd <pid> Compiler.codecache > codecache_30min.txt

# Comparar:
diff codecache_baseline.txt codecache_30min.txt
```

| Tipo de aplicação | Uso esperado de Code Cache |
|-------------------|---------------------------|
| Microserviço simples | 20-50 MB |
| Spring Boot + JPA | 60-120 MB |
| Spring Boot + Hibernate + Web + Security | 100-180 MB |
| App com geração dinâmica de código | 180-240 MB ou mais |
| Sistema com muitos plugins/ClassLoaders | Pode ultrapassar 240 MB |

### 5.2 Identificando pressão de Code Cache antes do esgotamento

```bash
# Sinais de Code Cache sob pressão:
# 1. Taxa de crescimento do "used" diminuindo após carga estável
#    → Flushing está ativo (removendo código antigo)
# 2. "Compiled" em jstat para de crescer mas carga continua
#    → JIT parou de compilar novos métodos
# 3. CPU cresce sem aumento de carga
#    → Interpretação de código que deveria estar compilado

# Verificar se flushing está ativo:
java -Xlog:codecache+sweep=info:file=cc_sweep.log
# Eventos de sweep (limpeza do Code Cache)
```

---

## 6. Tuning & decisões

### 6.1 Calculando o tamanho correto de Code Cache

**Fórmula aproximada:**

```
CodeCacheSize = profiled_methods × avg_c1_size + c2_methods × avg_c2_size + non_method_overhead

Onde:
- profiled_methods ≈ total de métodos únicos chamados durante a vida da aplicação
- avg_c1_size ≈ 300 bytes
- c2_methods ≈ 30-50% dos métodos (os mais hot)
- avg_c2_size ≈ 3000 bytes
- non_method_overhead ≈ 6 MB

Exemplo: 30.000 métodos únicos, 10.000 em C2
= 30.000 × 300 + 10.000 × 3000 + 6.000.000
= 9 MB + 30 MB + 6 MB = 45 MB

→ Com margem de segurança (2×): 90 MB
→ Configurar: -XX:ReservedCodeCacheSize=128m
```

**Abordagem empírica (mais confiável):**
1. Executar com Code Cache grande (512 MB)
2. Medir o pico de `max_used` após carga representativa
3. Configurar `ReservedCodeCacheSize = max_used × 1.5`

### 6.2 Configurações por segmento

```bash
# Não há flags públicas para configurar o tamanho de cada segmento individualmente
# A divisão é: non-method ≈ 5-7 MB fixo, restante dividido entre profiled e non-profiled
# Proporção padrão: profiled ≈ 1/3, non-profiled ≈ 2/3

# Para mudar proporção (diagnóstico avançado — flags internas):
java -XX:+UnlockDiagnosticVMOptions \
     -XX:NonProfiledCodeHeapSize=200m \
     -XX:ProfiledCodeHeapSize=100m \
  -jar app.jar

# Quando usar: se profiled heap esgota mas non-profiled está vazio
# (ou vice-versa) → rebalancear
```

### 6.3 UseCodeCacheFlushing: quando desabilitar

```bash
# Padrão: flushing ativado
java -XX:+UseCodeCacheFlushing ...

# Desabilitar flushing (para análise ou em sistemas com Code Cache grande):
java -XX:-UseCodeCacheFlushing ...
# Com flushing desabilitado: Code Cache enche e JIT para completamente
# Mais previsível para diagnóstico, mas requer Code Cache generoso

# Em produção: sempre manter flushing ativo (default)
# Se flushing está causando problemas: aumentar ReservedCodeCacheSize
```

### 6.4 Code Cache e containers

```bash
# Em containers com memória limitada:
# ReservedCodeCacheSize é reservado do espaço de endereços virtual
# mas só faz commit (usa RAM física) conforme cresce

# Verificar: Reserved vs Committed são diferentes
jcmd <pid> VM.native_memory summary | grep "Code"
# Code (reserved=245760KB, committed=183456KB)
# → 245 MB reservados, 183 MB efetivamente usando RAM

# Para containers com <512 MB de RAM total:
java -XX:ReservedCodeCacheSize=64m  # reduzir se necessário
# Risco: Code Cache enche mais cedo sob carga
```

---

## 7. Anti-patterns & armadilhas

### 7.1 Não monitorar Code Cache em produção

Code Cache cheio é silencioso. O serviço fica lento mas sem erro óbvio. Adicionar métricas de Code Cache ao dashboard de monitoramento é obrigatório.

### 7.2 Code Cache grande demais em containers

`ReservedCodeCacheSize` reserva espaço de endereços virtual. Em sistemas Linux de 64-bit, não há custo real de RAM para memória reservada mas não committed. Porém, em alguns ambientes de container com configurações estritas de `vm.overcommit_memory=2`, a reserva excessiva pode causar falhas de alocação.

Calibrar para o necessário + margem, não para o máximo possível.

### 7.3 Confundir Code Cache com heap

Código compilado não está no heap gerenciado pelo GC. Não é contabilizado em `-Xmx`. Ferramentas que medem apenas heap usage não capturam o Code Cache. Use `jcmd VM.native_memory` para visão completa.

### 7.4 Reiniciar a JVM como solução para Code Cache cheio

Reiniciar resolve o problema imediatamente mas é apenas um paliativo. Após o reinício, a JVM precisa reconcompilar todos os métodos (perda de JIT warmup). A solução correta é aumentar `ReservedCodeCacheSize`.

---

## 8. Casos reais / war stories

### 8.1 O serviço que degradava toda madrugada

Um serviço de batch processava dados à meia-noite. Durante o dia, ficava ocioso. À meia-noite, o processamento começava mas a performance era 5× pior do que o esperado — e melhorava progressivamente nas primeiras horas.

A causa: durante o período de ociosidade, o JIT flushing removia código "frio". Quando o batch começava, milhares de métodos precisavam ser recompilados sob alta carga simultânea — o compilador JIT estava saturado.

Solução: executar um "warmup sintético" às 23h30, 30 minutos antes do batch. Chamadas sintéticas exercitavam os métodos críticos, mantendo o código compilado no Code Cache. O batch começava com o JIT já aquecido.

### 8.2 App com geração dinâmica de templates

Um sistema de geração de relatórios usava Groovy para templates dinâmicos. Cada template único compilava ~20 classes Java. Com 500 templates diferentes, isso era 10.000 classes novas geradas durante o dia de trabalho.

O Code Cache padrão de 240 MB esgotou após 6 horas. Sintoma: relatórios lentos progressivamente, sem erro.

Solução permanente: aumentar Code Cache para 512 MB e implementar cache de templates compilados (evitar recompilar o mesmo template mais de uma vez).

---

## 9. Lab prático (hands-on)

### 9.1 Objetivo

Monitorar o crescimento do Code Cache durante warmup e sob carga, identificar quando o flushing é ativado, e calcular o tamanho ideal para o sistema.

### 9.2 Ambiente

```
JDK: OpenJDK 21 LTS
Tempo esperado: 45 minutos
```

### 9.3 Script de monitoramento de Code Cache

```bash
#!/bin/bash
# monitor_codecache.sh
PID=$1

if [ -z "$PID" ]; then
  echo "Uso: $0 <pid>"
  exit 1
fi

echo "timestamp,total_used_kb,profiled_used_kb,nonprofiled_used_kb,free_kb"

while kill -0 $PID 2>/dev/null; do
  TS=$(date +%s)
  OUTPUT=$(jcmd $PID Compiler.codecache 2>/dev/null)
  
  TOTAL=$(echo "$OUTPUT" | grep "^CodeCache:" | grep -oP 'used=\K\d+')
  PROF=$(echo "$OUTPUT" | grep "profiled nmethods" | grep -oP 'used=\K\d+')
  NOPROF=$(echo "$OUTPUT" | grep "non-profiled nmethods" | grep -oP 'used=\K\d+')
  FREE=$(echo "$OUTPUT" | grep "^CodeCache:" | grep -oP 'free=\K\d+')
  
  echo "$TS,$TOTAL,$PROF,$NOPROF,$FREE"
  sleep 5
done
```

### 9.4 Exercício prático

```bash
# 1. Iniciar qualquer aplicação Java com Code Cache pequeno:
java -XX:ReservedCodeCacheSize=32m \
     -Xlog:codecache+sweep=info:file=sweep.log \
     -jar myapp.jar &
PID=$!

# 2. Monitorar em tempo real:
./monitor_codecache.sh $PID | tee codecache_data.csv

# 3. Aplicar carga:
# (enquanto monitora)
wrk2 -t2 -c20 -d120s -R500 http://localhost:8080/api

# 4. Identificar:
# - Quando Code Cache atingiu 80% de capacidade
# - Se flushing foi ativado (grep "sweep.log" para eventos)
# - Se JIT parou de compilar (jstat -compiler $PID)

# 5. Repetir com Code Cache adequado:
# Usar o max_used observado × 1.5 como novo tamanho
kill $PID
java -XX:ReservedCodeCacheSize=<calculado> ... -jar myapp.jar
```

### 9.5 Critérios de sucesso

1. Observar crescimento do Code Cache durante warmup (primeiros 2 minutos)
2. Observar estabilização após warmup (taxa de crescimento diminui)
3. Com Code Cache pequeno (32 MB): observar flushing sendo ativado ou JIT parando
4. Calcular tamanho ideal baseado no `max_used` observado
5. Verificar que com o tamanho ideal não há flushing durante operação normal

---

## 10. Leitura adicional canônica

1. **JEP 197 — Segmented Code Cache**
   - https://openjdk.org/jeps/197 — Motivação e design da separação em segmentos.

2. **Vladimir Kozlov — "Code Cache Overview" (OpenJDK Wiki)**
   - https://wiki.openjdk.org/display/HotSpot/Code+Cache — Documentação técnica interna.

3. **OpenJDK — codeCache.cpp e codeHeap.cpp**
   - Implementação do Code Cache com comentários extensivos.

4. **Nitsan Wakart — "Code Cache Management" (psy-lob-saw.blogspot.com)**
   - Análise prática do comportamento do Code Cache sob diferentes cargas.

5. **Aleksey Shipilëv — "JVM Anatomy Quarks: Code Cache" (shipilev.net)**
   - Série de micro-análises sobre o comportamento do Code Cache.

---

## 11. Auto-avaliação

**Questão 1 — Diagnóstico:**
O `jcmd Compiler.codecache` mostra: profiled nmethods heap 99% cheio, non-profiled nmethods heap 40% cheio. Que impacto isso tem no comportamento do JIT? O que você faria?

**Questão 2 — Sizing:**
Uma aplicação tem 25.000 métodos únicos, dos quais estima-se que 8.000 atingem nível C2. Usando as estimativas de tamanho médio (C1: 300 bytes, C2: 3.000 bytes), calcule o tamanho mínimo de Code Cache necessário e o tamanho recomendado com margem de segurança.

**Questão 3 — Por que:**
Por que o Code Cache tem fragmentação e não pode ser compactado? Que implicação isso tem para sistemas de longa execução (> 30 dias)?

**Questão 4 — O que aconteceria se:**
Você configura `-XX:-UseCodeCacheFlushing` (desabilita flushing) em um sistema com `ReservedCodeCacheSize=128m` e uma aplicação que normalmente precisaria de 150 MB de Code Cache. Descreva o que acontece progressivamente ao longo do tempo.

**Questão 5 — Projeto:**
Você tem um sistema de plugins que carrega e descarrega plugins dinamicamente. Cada plugin ao ser carregado adiciona 50-100 novos métodos que são compilados. O sistema tem 20 plugins ativos simultaneamente, mas ao longo de uma semana pode processar 200 plugins diferentes (carregando e descarregando). Calcule o impacto no Code Cache e descreva uma estratégia para gerenciá-lo.

<details>
<summary>Gabarito comentado</summary>

**Q1:**
Com profiled heap 99% cheio: o JIT não consegue compilar novos métodos para níveis C1 (1-3). Métodos novos ficam no interpretador. Métodos que precisariam de profiling antes de atingir C2 ficam parados sem poder progredir. O non-profiled heap ainda tem espaço → métodos C2 podem continuar sendo compilados, mas apenas os que já têm profiling completo. Impacto: novos métodos ficam mais lentos (interpretador ou C1 mínimo). Ação: (1) verificar `jcmd Compiler.codecache` para confirmar; (2) aumentar `ReservedCodeCacheSize` — a divisão profiled/non-profiled se ajusta proporcionalmente; (3) reiniciar o serviço após a mudança de configuração.

**Q2:**
Cálculo:
- C1: 25.000 × 300 bytes = 7.500.000 bytes = 7.5 MB
- C2: 8.000 × 3.000 bytes = 24.000.000 bytes = 24 MB
- Non-method overhead: 6 MB
- Total mínimo: 7.5 + 24 + 6 = 37.5 MB
- Recomendado (2× de margem): 75 MB → arredondar para 96 MB (próxima potência de 2 conveniente)
- Configuração: `-XX:ReservedCodeCacheSize=96m`
- Alternativa conservadora: 128m (inclui margem para picos de compilação temporária)

**Q3:**
O Code Cache não pode ser compactado porque o código compilado contém ponteiros absolutos internos (call sites, data references). Mover código para desfragmentar exigiria atualizar todos esses ponteiros — uma operação complexa que requeria parar todos os threads. Para código nativo, isso é significativamente mais difícil que mover objetos Java (que têm metadados de offset). Implicação para sistemas de longa execução: ao longo de meses, o Code Cache acumula fragmentação. Deoptimizações frequentes (que liberam blocos) fragmentam o espaço. Eventualmente, pode não haver um bloco contíguo suficientemente grande para um método grande, mesmo com espaço total "livre" suficiente. Solução: programar reinícios periódicos (ex: semanais) em sistemas de longa execução críticos, ou usar Code Cache suficientemente grande que a fragmentação nunca cause problemas.

**Q4:**
Progressivamente: (1) Code Cache cresce normalmente até 128 MB. (2) Quando atinge 128 MB, sem flushing, o JIT para de compilar novos métodos. (3) Mensagem no log: "CodeCache is full. Compiler has been disabled." (4) Todo código que ainda não foi compilado fica no interpretador. (5) Código que foi compilado continua compilado (funciona). (6) Novos padrões de código (novos ClassLoaders, lambdas dinamicamente carregadas) ficam permanentemente no interpretador. (7) A performance se degrada progressivamente conforme mais código que precisaria ser compilado fica no interpretador. (8) Sem restart, o problema é permanente. Moral: com Code Cache insuficiente, SEMPRE manter flushing ativo.

**Q5:**
Com 200 plugins × 75 métodos médios = 15.000 métodos no total (mas apenas 20 plugins × 75 = 1.500 métodos ativos simultaneamente). O problema: quando um plugin é descarregado, seu ClassLoader é GC'd e as classes deixam de existir. O código compilado desses métodos no Code Cache é invalidado (made not entrant). O espaço é devolvido ao Code Cache, mas com fragmentação. Ao longo de uma semana: 200 plugins carregados/descarregados × 1.500 métodos × compilação × decompilação → muita fragmentação. Estratégia: (1) Code Cache generoso: 200 plugins × 75 × 3 KB (C2 médio) = 45 MB extra + 20 MB para plugins ativos = 65 MB adicional. Total Code Cache: 120 MB para a aplicação base + 65 MB = 185 MB → configurar 256 MB. (2) Programar reinícios semanais para desfragmentar. (3) Cache de compilação (JEP 288 - Attach Mechanism): não aplicável diretamente, mas considerar CDS (Class Data Sharing) para plugins estáticos. (4) Monitorar fragmentação: `jcmd Compiler.codecache` diariamente e alertar se free < 20% mesmo com used < 80%.

</details>
