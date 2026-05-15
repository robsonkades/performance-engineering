# Guia Profissional de VisualVM para Troubleshooting de JVM

> **Material técnico de referência interna** — Diagnóstico, profiling e análise de performance de aplicações Java em produção e desenvolvimento.
>
> Público-alvo: Desenvolvedores backend Java, Engenheiros de Performance, SREs e Arquitetos com conhecimento intermediário a avançado em JVM.

---

## Sumário

1. [Introdução ao VisualVM](#1-introdução-ao-visualvm)
2. [Instalação e Configuração](#2-instalação-e-configuração)
3. [Arquitetura da JVM (Pré-requisito Conceitual)](#3-arquitetura-da-jvm-pré-requisito-conceitual)
4. [Interface do VisualVM — Aba por Aba](#4-interface-do-visualvm--aba-por-aba)
5. [Monitoramento de Heap e Memória](#5-monitoramento-de-heap-e-memória)
6. [Heap Dumps — Investigação Profunda](#6-heap-dumps--investigação-profunda)
7. [Análise de Threads](#7-análise-de-threads)
8. [CPU Profiling](#8-cpu-profiling)
9. [Garbage Collector Analysis](#9-garbage-collector-analysis)
10. [Análise de Aplicações Spring Boot](#10-análise-de-aplicações-spring-boot)
11. [Investigação de Problemas Reais (Cenários End-to-End)](#11-investigação-de-problemas-reais-cenários-end-to-end)
12. [Estratégia Profissional de Troubleshooting JVM](#12-estratégia-profissional-de-troubleshooting-jvm)
13. [Boas Práticas](#13-boas-práticas)
14. [Cheatsheet Final](#14-cheatsheet-final)

---

## 1. Introdução ao VisualVM

### 1.1 O que é o VisualVM

O **VisualVM** é uma ferramenta de **monitoramento, profiling e troubleshooting** para aplicações Java em execução. Originalmente parte do JDK (`jvisualvm`, removido a partir do JDK 9), hoje é mantido como projeto independente em https://visualvm.github.io. Sua proposta é ser uma ferramenta **all-in-one**: combina capacidades antes espalhadas entre `jconsole`, `jstack`, `jmap`, `jstat` e `hprof`, expondo-as em uma interface gráfica unificada.

VisualVM permite, em tempo real:

- Visualizar consumo de **heap**, **metaspace**, **threads**, **classes carregadas** e **CPU**.
- Gerar **thread dumps** e **heap dumps** sob demanda.
- Realizar **CPU sampling/profiling** e **memory profiling**.
- Inspecionar **MBeans** via JMX.
- Acoplar-se a JVMs locais ou remotas.
- Estender funcionalidade via **plugins** (Visual GC, BTrace, Threads Inspector, etc.).

### 1.2 Como funciona internamente

VisualVM combina três mecanismos distintos para extrair informação da JVM-alvo:

```
┌────────────────────────────────────────────────────────────┐
│                       VisualVM                             │
│  ┌──────────┐   ┌──────────────┐   ┌─────────────────────┐ │
│  │   JMX    │   │  Attach API  │   │   Profiler Agent    │ │
│  │ (RMI/JSR)│   │ (HotSpot SA) │   │  (JVMTI / bytecode) │ │
│  └────┬─────┘   └──────┬───────┘   └──────────┬──────────┘ │
│       │                │                       │           │
└───────┼────────────────┼───────────────────────┼───────────┘
        │                │                       │
   ┌────▼────────────────▼───────────────────────▼────┐
   │              JVM-alvo (HotSpot)                  │
   │  MBeanServer • PerfData • JVMTI • SafePoints     │
   └──────────────────────────────────────────────────┘
```

**Três camadas de comunicação**, cada uma com características distintas:

| Mecanismo | Para quê | Custo | Requer agente? |
|-----------|----------|-------|----------------|
| **JMX (Java Management Extensions)** | Métricas de heap, threads count, GC count, MBeans | Muito baixo | Não (built-in) |
| **Attach API** | Carregar agentes em runtime, gerar heap/thread dumps, instrumentar bytecode | Baixo no idle, alto na operação | Sim (mas anexado dinamicamente) |
| **JVMTI (JVM Tool Interface)** | Profiling profundo (stack samples, allocation tracking) | Médio a alto | Sim — agente nativo |

### 1.3 Diferença entre JMX, Attach API, JVMTI e Profiling

Esta distinção é **fundamental** para entender por que algumas operações são "baratas" e outras "caras":

**JMX** é uma API Java para expor métricas e operações via `MBeanServer`. A JVM mantém MBeans nativos (`java.lang:type=Memory`, `java.lang:type=Threading`, `java.lang:type=GarbageCollector`, etc.) com contadores que são atualizados continuamente — ler esses contadores tem custo desprezível. JMX é o que alimenta a aba **Monitor**.

**Attach API** (`com.sun.tools.attach.VirtualMachine`) permite que um processo externo conecte-se a outra JVM rodando no mesmo host e injete agentes. É como o VisualVM consegue gerar heap dumps (`heapdump` operação) ou ativar profiling em processos que não foram iniciados com `-agentlib`. A conexão usa um socket Unix (Linux/macOS) em `/tmp/.java_pidNNN` ou named pipe no Windows — **por isso o Attach só funciona localmente**.

**JVMTI (JVM Tool Interface)** é uma interface nativa em C que permite a um agente registrar callbacks em eventos da JVM: alocação de objetos, entrada/saída de métodos, GC, carregamento de classes. É o motor por trás do **Profiler** do VisualVM. Como envolve callbacks nativos em pontos quentes (allocation, method entry), seu overhead pode ser **significativo**, dependendo dos eventos habilitados.

**Profiling** é um termo guarda-chuva. No VisualVM existem dois modos:

- **Sampler**: a cada N ms, captura o stack trace de todas as threads via `Thread.getAllStackTraces()` (ou JVMTI sampling). Overhead baixo (~5%), mas com viés estatístico — métodos abaixo de N ms podem ser invisíveis.
- **Profiler (instrumentation)**: reescreve bytecode para inserir contadores de entrada/saída em métodos selecionados. Precisão alta, overhead potencialmente **proibitivo** (10x–100x lento em piores casos). Nunca usar em produção sem entender o impacto.

### 1.4 Casos de uso reais

**Desenvolvimento**:
- Validar se um endpoint não cria objetos excessivos a cada request.
- Detectar `ThreadLocal` esquecido após teste de carga local.
- Encontrar o método dominante em uma operação de batch.

**Pré-produção / Staging**:
- Conectar ao serviço durante teste de carga (JMeter/Gatling) e observar comportamento de heap, GC e threads.
- Comparar duas versões (antes/depois de refactor) usando heap dumps.
- Detectar lock contention emergente em pools de banco.

**Produção (com cautela)**:
- Investigação de incidente: gerar heap dump para análise post-mortem.
- Tirar thread dump de aplicação travada para identificar deadlock.
- Monitoramento JMX de longa duração (custo desprezível).

### 1.5 Limitações da ferramenta

VisualVM não é bala de prata. Suas principais limitações:

1. **Não enxerga eventos abaixo da granularidade do sampler**: se você tem um método chamado milhões de vezes mas que executa em microssegundos, o sampler pode subestimá-lo enquanto o JFR capturaria o cenário fielmente.
2. **Heap dumps grandes (> 8 GB) frequentemente travam o VisualVM** — para esses casos, **Eclipse MAT** (Memory Analyzer Tool) é superior.
3. **Não tem timeline contínua de eventos GC** como o JFR/JMC têm — você vê contadores agregados.
4. **Conexão remota via JMX exige configuração explícita** e tem implicações de segurança.
5. **Não funciona bem com containers efêmeros**: se o pod morrer durante o profiling, você perde tudo.
6. **Profiling com instrumentação pode quebrar aplicações** com bytecode customizado (ex: alguns frameworks de AOP, Javassist, ASM rodando em paralelo).
7. **Não captura native memory** (off-heap, DirectByteBuffer, JNI) — para isso, NMT (Native Memory Tracking) ou async-profiler são necessários.

### 1.6 Impacto de profiling em performance

| Operação | Overhead típico | Seguro em prod? |
|----------|-----------------|------------------|
| Monitor (JMX) | < 1% | ✅ Sim |
| Visual GC (JMX/PerfCounters) | < 1% | ✅ Sim |
| Thread Dump pontual | spike de 50–500ms (safepoint) | ⚠️ Pontualmente sim |
| Heap Dump | **Pausa total** durante a serialização (segundos a minutos) | ❌ Apenas em janela de manutenção ou réplica isolada |
| Sampler CPU | 3–10% | ⚠️ Em staging, raramente em prod |
| Profiler (instrumentation) | 30%–10000% | ❌ Nunca em prod |
| Allocation tracking | 5–30% | ⚠️ Apenas em staging |

**Heap dump em produção merece destaque**: durante a operação a JVM atinge um *safepoint global* e percorre todo o heap. Em uma JVM com 16 GB de heap pode levar **30–90 segundos**, durante os quais a aplicação fica completamente parada. Healthchecks falham, requests timeout, conexões caem. **Sempre valide com SRE antes de gerar em produção.**

### 1.7 VisualVM vs JConsole vs JMC vs YourKit vs JProfiler

| Ferramenta | Pontos fortes | Pontos fracos | Licença |
|-----------|---------------|---------------|---------|
| **JConsole** | Leve, embutido no JDK, JMX puro | Sem profiling, sem heap dump analysis | Free (JDK) |
| **VisualVM** | Free, profiling, heap/thread dumps, plugins | Limitado em dumps grandes, sem timeline GC fina | Free (GPL+CE) |
| **Java Mission Control (JMC) + Java Flight Recorder (JFR)** | **Overhead < 1%**, timeline detalhada, allocation events, gravação contínua | Curva de aprendizado, foco em pós-análise | Free (Oracle) |
| **YourKit** | UI superior, agentes maduros, allocation tracking eficiente | Pago | Comercial |
| **JProfiler** | Excelente para JEE/Spring, telemetria de probes (JDBC, JPA) | Pago | Comercial |
| **async-profiler** | Profiling de baixíssimo overhead (perf_events), flame graphs nativos, captura kernel + JNI | CLI-only, sem GUI nativa | Free |
| **Eclipse MAT** | **Melhor analisador de heap dump existente**, OQL, Leak Suspects | Apenas heap dumps (não live) | Free |

**Recomendação prática do especialista sênior**:

- Use **VisualVM** para diagnóstico interativo em desenvolvimento e staging.
- Use **JFR + JMC** para observabilidade contínua em produção.
- Use **Eclipse MAT** para análise de heap dumps grandes.
- Use **async-profiler** para flame graphs em produção sem dor.
- Use **JConsole** quando só precisa de uma janela JMX rápida.

VisualVM ocupa o nicho do "canivete suíço gratuito de inspeção interativa" — é onde você começa, não necessariamente onde você termina.

---

## 2. Instalação e Configuração

### 2.1 Instalação por sistema operacional

#### Windows
1. Baixar o ZIP em https://visualvm.github.io/download.html.
2. Extrair em `C:\tools\visualvm`.
3. Editar `etc\visualvm.conf` para apontar `visualvm_jdkhome` para um JDK válido (idealmente o mesmo da aplicação-alvo, ou superior).
4. Executar `bin\visualvm.exe`.

#### Linux
```bash
# Download e extração
cd /opt
sudo wget https://github.com/oracle/visualvm/releases/download/2.1.10/visualvm_2110.zip
sudo unzip visualvm_2110.zip
sudo mv visualvm_2110 visualvm

# Configurar JDK (ajustar caminho conforme sua instalação)
echo "visualvm_jdkhome=\"/usr/lib/jvm/java-21-openjdk\"" | \
  sudo tee -a /opt/visualvm/etc/visualvm.conf

# Executar
/opt/visualvm/bin/visualvm
```

#### macOS
```bash
brew install --cask visualvm
# ou via download manual em visualvm.github.io
```

Em macOS recente (Apple Silicon) podem ser necessários ajustes em `visualvm.conf` para apontar para um JDK ARM nativo, evitando overhead do Rosetta.

### 2.2 Compatibilidade com versões da JVM

Regra de ouro: **o JDK do VisualVM deve ser igual ou superior ao da aplicação-alvo**. Se a aplicação roda em JDK 21 e o VisualVM está rodando sobre JDK 17, certas operações (heap dump parsing, attach) podem falhar silenciosamente.

| VisualVM JDK | Pode atacar | Não consegue atacar |
|--------------|-------------|---------------------|
| JDK 8 | JDK 8 | JDK 11+ (formato hprof e Attach API mudaram) |
| JDK 11 | JDK 8, 11 | JDK 17+ em alguns casos |
| JDK 17 | JDK 8, 11, 17 | Limitações com JDK 21 (virtual threads) |
| JDK 21 | JDK 8, 11, 17, 21 | — |

### 2.3 Conectando em aplicação local

Aplicações iniciadas pelo mesmo usuário e mesma máquina aparecem **automaticamente** na árvore "Local" do VisualVM, via descoberta via `/tmp/hsperfdata_<user>/<pid>` (Linux/macOS) ou registry equivalente no Windows.

Se sua aplicação **não aparece**:
- Confirme que está rodando com o **mesmo usuário** que o VisualVM.
- Verifique a JVM flag `-XX:-DisablePerfData` (se presente, remove a aplicação da descoberta).
- Em containers ou tmpfs separado, monte o `hsperfdata` adequadamente.

### 2.4 Conectando remotamente (JMX seguro)

Conexão remota requer habilitar **JMX-RMI** na aplicação-alvo. A configuração mínima (insegura, **apenas para dev**):

```bash
java \
  -Dcom.sun.management.jmxremote \
  -Dcom.sun.management.jmxremote.port=9010 \
  -Dcom.sun.management.jmxremote.rmi.port=9010 \
  -Dcom.sun.management.jmxremote.local.only=false \
  -Dcom.sun.management.jmxremote.authenticate=false \
  -Dcom.sun.management.jmxremote.ssl=false \
  -Djava.rmi.server.hostname=<IP_PUBLICO_DO_HOST> \
  -jar app.jar
```

> **`java.rmi.server.hostname` é o erro mais comum em conexão remota.** Sem ele, o servidor RMI retorna o hostname interno (ex: `localhost` ou IP de rede privada) e o cliente tenta resolvê-lo na sua máquina, falhando misteriosamente.

#### Configuração JMX **com autenticação e SSL** (produção)

```bash
# 1) Criar arquivos de senha e acesso
cat > /etc/jmx/jmxremote.password <<EOF
monitorRole readonly_pw_strong
controlRole readwrite_pw_strong
EOF
chmod 600 /etc/jmx/jmxremote.password

cat > /etc/jmx/jmxremote.access <<EOF
monitorRole readonly
controlRole readwrite
EOF

# 2) Iniciar JVM
java \
  -Dcom.sun.management.jmxremote \
  -Dcom.sun.management.jmxremote.port=9010 \
  -Dcom.sun.management.jmxremote.rmi.port=9010 \
  -Dcom.sun.management.jmxremote.authenticate=true \
  -Dcom.sun.management.jmxremote.password.file=/etc/jmx/jmxremote.password \
  -Dcom.sun.management.jmxremote.access.file=/etc/jmx/jmxremote.access \
  -Dcom.sun.management.jmxremote.ssl=true \
  -Djavax.net.ssl.keyStore=/etc/jmx/keystore.jks \
  -Djavax.net.ssl.keyStorePassword=changeit \
  -Djava.rmi.server.hostname=<HOSTNAME_PUBLICO> \
  -jar app.jar
```

No VisualVM: **File → Add JMX Connection → `host:9010`** com checkbox "Use security credentials".

### 2.5 Problemas comuns de conexão

| Sintoma | Causa típica | Solução |
|---------|--------------|---------|
| "Cannot connect" sem detalhe | Hostname RMI errado | Setar `java.rmi.server.hostname` |
| Conecta e cai em 30s | Firewall bloqueando porta RMI dinâmica | Setar `jmxremote.rmi.port` igual à `jmxremote.port` |
| "Authentication failed" | Senha errada ou permissões do arquivo | `chmod 600` no `jmxremote.password` |
| "Connection refused" | App não bindou na interface esperada | Verificar `-Djava.rmi.server.hostname` e bind real (`netstat -tnlp`) |
| Conexão local não aparece | `-XX:-DisablePerfData` ou usuários diferentes | Mesmo usuário, perf data habilitado |

### 2.6 Firewall e portas

JMX-RMI usa **duas portas**: a porta declarada (`jmxremote.port`) e uma porta dinâmica para o canal RMI. Se você não fixar a segunda com `jmxremote.rmi.port`, ela será aleatória e seu firewall irá bloquear. **Sempre fixe ambas e abra ambas no firewall.**

```bash
# iptables
sudo iptables -A INPUT -p tcp --dport 9010 -s <IP_VISUALVM> -j ACCEPT
```

### 2.7 Monitorando aplicações Docker / Kubernetes

#### Docker
```bash
docker run -d \
  -p 8080:8080 -p 9010:9010 \
  -e JAVA_TOOL_OPTIONS="\
    -Dcom.sun.management.jmxremote \
    -Dcom.sun.management.jmxremote.port=9010 \
    -Dcom.sun.management.jmxremote.rmi.port=9010 \
    -Dcom.sun.management.jmxremote.local.only=false \
    -Dcom.sun.management.jmxremote.authenticate=false \
    -Dcom.sun.management.jmxremote.ssl=false \
    -Djava.rmi.server.hostname=<HOST_DOCKER>" \
  myapp:latest
```

> Em Docker, `java.rmi.server.hostname` deve ser **o IP do host, não do container** — caso contrário, o RMI retorna IP interno do container que o VisualVM não consegue rotear.

#### Kubernetes — port-forward (mais simples)

```bash
kubectl port-forward pod/myapp-7b8 9010:9010
# No VisualVM: localhost:9010
# Setar -Djava.rmi.server.hostname=127.0.0.1 no pod
```

A flag `java.rmi.server.hostname=127.0.0.1` é o truque que faz o port-forward funcionar — força o RMI a anunciar-se como localhost, que no contexto do port-forward é o que o VisualVM enxerga.

#### Kubernetes — sidecar de observabilidade
Para profiling pontual sem expor JMX permanentemente, prefira:
- Um **Job** com async-profiler que faz `kubectl exec` no pod e gera flame graph.
- **JFR contínuo** com baixo overhead, dump periódico para PV.

### 2.8 Integração com Spring Boot

Spring Boot Actuator **não expõe JMX por padrão** desde a 2.2+. Para habilitar:

```yaml
# application.yml
spring:
  jmx:
    enabled: true
management:
  endpoints:
    jmx:
      exposure:
        include: "*"
```

Isso expõe **MBeans Spring** (`org.springframework.boot:type=Endpoint,name=Health`, etc.) acessíveis na aba MBeans do VisualVM. Você pode invocar operações como `restart`, `shutdown`, dump de `loggers`, `metrics`, etc.

> ⚠️ Em produção, restrinja `exposure.include` a um subconjunto seguro (`health, info, metrics`) — não exponha `shutdown` ou `env` indiscriminadamente.

---

## 3. Arquitetura da JVM (Pré-requisito Conceitual)

Esta seção é onde a maioria dos guias falha — eles ensinam botões sem ensinar **o que está sendo medido**. Vamos cobrir cada conceito **e** sua manifestação no VisualVM.

### 3.1 O modelo de memória da JVM

```
┌──────────────────────────────────────────────────────────────┐
│                     Processo JVM (RSS total)                 │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │                     HEAP (gerenciado)                  │  │
│  │  ┌──────────────────────────┐  ┌─────────────────────┐ │  │
│  │  │     Young Generation     │  │   Old Generation    │ │  │
│  │  │  ┌──────┐  ┌────┐ ┌────┐ │  │                     │ │  │
│  │  │  │ Eden │  │ S0 │ │ S1 │ │  │   Tenured objects   │ │  │
│  │  │  └──────┘  └────┘ └────┘ │  │                     │ │  │
│  │  └──────────────────────────┘  └─────────────────────┘ │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌─────────────────┐  ┌────────────┐  ┌──────────────────┐   │
│  │    Metaspace    │  │ Code Cache │  │  Thread Stacks   │   │
│  │ (class metadata)│  │ (JIT'd)    │  │  (1 por thread)  │   │
│  └─────────────────┘  └────────────┘  └──────────────────┘   │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │                  Native / Off-heap                     │  │
│  │  DirectByteBuffer • JNI • mmap • Netty buffers •       │  │
│  │  Compressed Class Space • Symbol/StringTable           │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 Heap

O heap é onde objetos Java vivem. Tudo que você faz `new` vai pra cá (com exceções modernas: escape analysis pode alocar em stack). Dividido em **gerações** baseadas na **hipótese geracional fraca**: a maioria dos objetos morre jovem.

- **Young Generation (Eden + S0 + S1)**: alocações novas vão para Eden. Quando Eden enche, ocorre **Minor GC**: objetos vivos são copiados para um Survivor space. Sobreviventes a múltiplos GCs são **promovidos** para Old.
- **Old Generation (Tenured)**: objetos longevos. GC aqui (**Major GC** ou **Mixed GC** no G1) é mais caro.
- **Eden**: tipicamente 80% da Young. É onde TLABs (Thread-Local Allocation Buffers) operam.
- **Survivor S0/S1**: pequenos buffers que se alternam (copy collection).

**No VisualVM** — aba **Monitor** mostra heap total como uma linha; aba **Visual GC** (plugin) detalha Eden/S0/S1/Old/Metaspace separadamente como barras coloridas em tempo real. **É no Visual GC que você diagnostica problemas de tuning de geração.**

### 3.3 Stack

Cada thread tem sua **stack** (default ~512KB–1MB). Armazena frames de chamada: variáveis locais, parâmetros, return addresses. Limite controlado por `-Xss`.

**Thread explosion** (criar dezenas de milhares de threads) consome RAM gigante via stacks: 10.000 threads × 1MB = **10GB** consumidos só em stacks, **invisível no heap**. Pode causar `OutOfMemoryError: unable to create new native thread` mesmo com heap saudável.

**No VisualVM**: aba **Threads** mostra contagem total. Crescimento contínuo com cada hora de uptime é alarme vermelho.

### 3.4 Metaspace

Substituiu o **PermGen** no JDK 8. Armazena **metadata de classes** (nomes, métodos, bytecode interpretado, etc.). Default: cresce ilimitadamente até `MaxMetaspaceSize` (sem limite por padrão até OS chiar).

Fonte de leaks: hot reload (Tomcat redeploy, JRebel), classloaders que não são liberados, geração dinâmica de classes (CGLIB, ASM).

**No VisualVM** — aba **Monitor** mostra "Metaspace" separado. Se cresce continuamente com cada deploy/redeploy → leak de classloader.

### 3.5 Code Cache

Onde o **JIT** (Just-In-Time Compiler) armazena bytecode compilado para código nativo. Default ~240MB. Se enche, JIT desliga (`CodeCache is full`) e a aplicação **degrada para interpretação**, ficando 5–10x mais lenta.

**No VisualVM**: visível em **MBeans → java.lang → MemoryPool → Code Cache**. Em sistemas com muitas classes geradas dinamicamente, monitorar é crítico.

### 3.6 Native Memory

Memória **fora do heap**, alocada via `malloc`, `mmap`, `JNI`, `DirectByteBuffer`. Não rastreada por GC, não aparece em heap dump.

Causas frequentes de OOM nativo:
- `ByteBuffer.allocateDirect()` em loops sem `cleanup()` adequado.
- Bibliotecas JNI (Netty Epoll, Tomcat APR, JNA) com leaks.
- Compressão (`zlib`), criptografia (`OpenSSL`), bibliotecas de imagem.

**VisualVM tem visibilidade limitada aqui**. Use:
```bash
# Habilitar Native Memory Tracking
java -XX:NativeMemoryTracking=summary ...
# Inspecionar
jcmd <pid> VM.native_memory summary
```

### 3.7 Threads

Cada thread Java é **mapeada 1:1 para uma thread do SO** (em JDK ≤ 19; virtual threads mudam isso). Possui:
- Stack própria.
- Estado: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.
- Prioridade (geralmente ignorada pelo SO).

**Virtual Threads (JDK 21+)**: threads gerenciadas pela JVM, multiplexadas em poucas threads do SO. Stacks pequenas, criação barata. **VisualVM básico não enumera todas as virtual threads** — você precisa de JFR ou versões recentes de VisualVM com plugin específico.

### 3.8 Garbage Collectors

Visão rápida (detalhada na §9):

| GC | Foco | Adequado para |
|----|------|---------------|
| **Serial** | Single-thread | Pequenos heaps (< 100MB), batch |
| **Parallel** | Throughput | Batch jobs |
| **CMS** (deprecated) | Latência | Legado |
| **G1** | Balanceado, default JDK 9+ | Heaps 4–32 GB |
| **ZGC** | Latência ultra-baixa (< 1ms) | Heaps grandes (TB), serviços latency-critical |
| **Shenandoah** | Latência baixa concorrente | Similar ao ZGC |

**No VisualVM**: aba **Monitor** mostra contagem e tempo total de GC. Aba **MBeans → GarbageCollector** detalha por collector. Visual GC mostra atividade em tempo real.

### 3.9 Safepoints

Pontos do bytecode onde a JVM consegue **parar todas as threads** simultaneamente. Necessários para GC, heap dump, deopt. Toda thread Java passa por safepoints regularmente (em loops, chamadas de método, alocação).

**Safepoint bias**: threads em loops apertados sem chamadas (loops de cálculo numérico) podem demorar a chegar a safepoint, atrasando GC. JDK 10+ tem **loop strip mining** para mitigar.

Logs úteis:
```bash
-Xlog:safepoint=info
```

### 3.10 TLAB (Thread-Local Allocation Buffer)

Cada thread tem um buffer dentro de Eden onde aloca **sem locks**. Quando enche, pega outro chunk. Por isso alocação em Java é tipicamente faster que `malloc` em C. Configurável via `-XX:TLABSize` mas geralmente **não mexer**.

### 3.11 Object Allocation, Young/Old, Eden, Survivor

Fluxo de vida de um objeto típico:

```
new Object()
   │
   ▼
TLAB em Eden  ──── Eden enche ────► Minor GC
                                        │
                                        │ vivos copiados
                                        ▼
                                 Survivor S0 (age=1)
                                        │
                                        │ próximo Minor GC
                                        ▼
                                 Survivor S1 (age=2)
                                        │
                                        │ idade > MaxTenuringThreshold
                                        ▼
                                 Old Generation
                                        │
                                        │ Old GC / Mixed GC
                                        ▼
                                 Coletado (ou promovido eternamente)
```

**Como visualizar**: ative o plugin Visual GC. Você verá Eden encher → reset súbito (Minor GC) → S0/S1 alternando → Old crescendo lentamente. Padrão saudável.

### 3.12 STW (Stop The World)

Pausa global das threads de aplicação. Toda fase de GC tem alguma componente STW, mesmo G1/ZGC (que minimizam, mas não eliminam totalmente). Durante STW:
- Aplicação para de processar.
- Healthchecks podem timeout.
- Filas internas crescem.
- Latência percentil P99/P99.9 dispara.

Métricas-chave:
- **Pause time** (duração de cada STW).
- **GC overhead** (% do tempo em GC).

### 3.13 CPU-bound vs I/O-bound

- **CPU-bound**: thread sempre RUNNABLE, fazendo cálculos. Métrica chave: **CPU%**.
- **I/O-bound**: thread em WAITING/TIMED_WAITING aguardando I/O (rede, disco, DB). Métrica chave: **tempo blocked vs tempo running**.

Confundir os dois é o erro #1 de iniciantes em performance. **Adicionar threads a um sistema CPU-bound piora performance** (mais context switching). **Adicionar threads a um sistema I/O-bound melhora throughput** (mais paralelismo de espera).

### 3.14 Context switching, lock contention, false sharing

- **Context switching**: SO troca thread executando. Custo ~1–10μs. Excessivo (> 100k/s) é sintoma de muitas threads ou contention.
- **Lock contention**: múltiplas threads disputando mesmo `synchronized`/`ReentrantLock`. Visível em thread dump (várias threads em BLOCKED na mesma monitor).
- **False sharing**: threads diferentes escrevendo em variáveis adjacentes que caem na mesma cache line da CPU, invalidando cache mutuamente. Diagnóstico requer perf nativo, **invisível em VisualVM**.

### 3.15 Memory leaks e thread starvation

- **Memory leak**: objetos retidos por GC roots indevidamente. No heap, manifesta como crescimento monotônico do Old Gen mesmo após GC.
- **Thread starvation**: thread que não consegue progredir por concorrência injusta com outras (pool saturado, lock guloso, prioridade baixa).

Cada um desses fenômenos será dissecado nas seções 5–9. **Voltar a esta seção sempre que um conceito reaparecer.**

---

## 4. Interface do VisualVM — Aba por Aba

Cada aplicação selecionada na árvore expõe abas. Vamos cobrir cada uma com profundidade operacional.

### 4.1 Aba Overview

Mostra metadata da JVM-alvo: versão, flags (`-Xmx`, `-Xms`, GC selecionado), classpath, system properties, PID, hostname.

**Quando usar**: primeiro check antes de qualquer análise. Confirme que está conectado na aplicação certa, com a JVM esperada e flags conscientes.

**Sinais de alerta na Overview**:
- `-Xmx` muito menor que a memória disponível do container.
- GC inesperado para a versão (ex: ParallelGC em JDK 21 quando se esperava G1).
- `-XX:+UseContainerSupport` ausente em ambientes containerizados antigos.

### 4.2 Aba Monitor

Quatro gráficos lado a lado:

```
┌─────────────────┬─────────────────┐
│  CPU            │  Heap           │
│  GC activity %  │  Used / Max     │
├─────────────────┼─────────────────┤
│  Classes        │  Threads        │
│  Loaded         │  Live / Daemon  │
└─────────────────┴─────────────────┘
```

**Como usar**: aba sempre aberta durante diagnóstico interativo. Quase tudo começa aqui — você observa a "saúde geral" e identifica a direção da investigação.

**Como interpretar**:

- **CPU spike + GC% spike** → pressão de GC. Vá pra Visual GC.
- **CPU spike sem GC%** → CPU-bound de aplicação. Vá pra Sampler.
- **Heap subindo continuamente sem queda pós-GC** → leak. Vá pra Heap Dump.
- **Threads subindo continuamente** → thread leak. Vá pra Threads + Thread Dump.
- **Classes loaded subindo continuamente** → classloader leak (frequente em hot reload).

**Limitações**: granularidade de ~1s, sem histórico além do que estiver na tela (~minutos), não exporta CSV nativamente.

### 4.3 Aba Threads

Lista de threads com timeline colorida:

| Cor | Estado | O que significa |
|-----|--------|-----------------|
| 🟢 Verde | RUNNABLE | Executando ou pronta para executar |
| 🔴 Vermelho | BLOCKED | Aguardando monitor (`synchronized`) |
| 🟡 Amarelo | WAITING / TIMED_WAITING | `wait()`, `park()`, `sleep()`, `join()` |
| 🟣 Roxo | PARK / CONDITION | LockSupport.park, futures |

**Como usar**: identifique padrões. Pool de 200 threads todas vermelhas? Provavelmente um deadlock ou contention severo. 1000 threads amarelas? Pool sobre-provisionado e maioria ociosa.

**Botão "Thread Dump"**: gera dump em uma janela nova (mais sobre dumps em §7).

**Cuidado**: a aba mostra o estado **atual amostrado**. Eventos rápidos (ms) podem não aparecer. Para análise séria, prefira múltiplos thread dumps espaçados.

### 4.4 Aba Sampler

Sampling não-instrumentado. Dois modos:

**CPU sampling**: a cada ~100ms (configurável), captura stack de todas as threads RUNNABLE. Acumula contagem por método. Após alguns minutos, você tem distribuição estatística de onde a CPU está sendo gasta.

**Memory sampling**: amostra alocações em intervalos. Mostra quais classes estão sendo mais alocadas e por quais métodos.

**Quando usar**:
- Suspeita de método caro.
- Quer ver hotspots sem reescrever bytecode (overhead 3–10%).
- Investigação inicial de CPU-bound.

**Como interpretar a tabela**:
- **Self Time**: tempo gasto **no próprio método** (excluindo sub-chamadas). É o número que importa para hotspots.
- **Total Time**: tempo no método **incluindo** chamadas filhas.

Um método com Self Time alto **é** o problema. Total Time alto pode só significar que ele coordena trabalho — olhe filhos.

**Limitações do Sampler**:
- Métodos muito rápidos podem nunca ser amostrados.
- Threads não-RUNNABLE não aparecem (operações I/O bloqueadas são invisíveis).
- Sem histograma de duração.

### 4.5 Aba Profiler

Instrumentação completa. **Pode quebrar aplicações em produção e tem overhead massivo.**

Modos:
- **CPU profiling**: insere contadores em métodos selecionados (root methods). Você define o escopo (ex: "apenas com.minhaempresa.*") para evitar instrumentar JDK inteiro.
- **Memory profiling**: rastreia toda alocação. Overhead alto (mas exato).

**Quando usar**: bancada de desenvolvimento, microbenchmark, validação de hipótese específica que sampler não conseguiu confirmar.

**Cuidado prático**: sempre defina **profile root** específico. Profilar `java.*` causa congelamento.

### 4.6 Aba MBeans (plugin)

Inspeção de MBeans expostos via JMX. Os MBeans nativos da HotSpot mais úteis:

| MBean | Útil para |
|-------|-----------|
| `java.lang:type=Memory` | Heap/Non-heap usage, gatilho de GC manual |
| `java.lang:type=GarbageCollector,name=*` | Estatísticas de cada GC |
| `java.lang:type=Threading` | Contagem total/peak/daemon, deadlocks (operação `findDeadlockedThreads`) |
| `java.lang:type=OperatingSystem` | CPU load, memória do SO, file descriptors abertos |
| `java.lang:type=ClassLoading` | Classes carregadas/descarregadas |
| `java.lang:type=Runtime` | Args da JVM, classpath, uptime |
| `java.lang:type=MemoryPool,name=*` | Cada pool individualmente (Eden, Old, Code Cache, etc.) |

Spring Boot adiciona MBeans próprios em `org.springframework.boot:*`.

**Operação útil**: `Threading.findDeadlockedThreads()` — retorna IDs de threads em deadlock. Cruzar com thread dump.

### 4.7 Aba Visual GC (plugin)

**O melhor plugin do VisualVM.** Mostra em tempo real cada espaço:

```
Eden:     ▓▓▓▓▓▓▓▓░░░░░░░░  60%   ↓ Minor GC ↓
S0:       ░░░░░░░░░░░░░░░░   0%
S1:       ▓▓▓░░░░░░░░░░░░░  20%
Old:      ▓▓▓▓░░░░░░░░░░░░  40%
Metaspace:▓▓▓▓▓▓▓░░░░░░░░░  70%
```

Você vê visualmente:
- A frequência de Minor GC (Eden enchendo e zerando).
- Promoção (Old subindo lentamente).
- Mistura saudável de S0/S1.
- Padrão patológico de Full GC (Old reseta inteiro).

### 4.8 Aba Heap Dump (gerada sob demanda)

Aparece quando você gera um dump (botão "Heap Dump"). Permite navegação:
- **Summary**: tamanho, número de classes/instâncias.
- **Classes**: histograma — quais classes têm mais instâncias e mais bytes retidos.
- **Instances**: drill down em objetos individuais.
- **OQL**: linguagem de consulta tipo SQL para o heap.

Detalhe profundo em §6.

### 4.9 Aba Thread Dump

Texto plano com stack traces de todas as threads. É o equivalente a `jstack <pid>`. Detalhe profundo em §7.

### 4.10 Plugins essenciais

Acessar via **Tools → Plugins**:

- **Visual GC** — obrigatório.
- **Threads Inspector** — agrega thread dumps.
- **BTrace Workbench** — instrumentação dinâmica avançada (uso especialista).
- **VisualVM-MBeans** — vem por padrão na maioria das builds, garantir habilitado.
- **Tracer** — gravação de séries temporais customizadas.

---

## 5. Monitoramento de Heap e Memória

### 5.1 Como interpretar o gráfico de heap

O gráfico de heap em **Monitor** tem duas linhas:
- **Heap size** (linha pontilhada): capacidade alocada pela JVM ao SO. Pode crescer até `-Xmx`.
- **Used heap** (linha sólida com preenchimento): quanto está em uso.

#### Padrão saudável: "dente de serra"

```
       ╱╲    ╱╲    ╱╲    ╱╲    ╱╲
      ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲
     ╱    ╲╱    ╲╱    ╲╱    ╲╱    ╲
___╱
```

- Subida gradual (alocações).
- Queda abrupta (Minor GC).
- Baseline pós-GC **estável** ao longo do tempo.

**Diagnóstico**: aplicação saudável, GC efetivo, sem leak.

#### Padrão problemático 1: dente de serra com baseline subindo

```
                                   ╱╲
                              ╱╲  ╱  ╲
                         ╱╲  ╱  ╲╱    ╲
                    ╱╲  ╱  ╲╱
               ╱╲  ╱  ╲╱
          ╱╲  ╱  ╲╱
     ╱╲  ╱  ╲╱
___╱  ╲╱
```

- Cada Minor GC libera menos.
- Baseline (vale após GC) sobe continuamente.
- Eventualmente Full GC dispara.

**Diagnóstico**: **memory leak provável**. Algo retém objetos que deveriam ser coletados.

#### Padrão problemático 2: GCs cada vez mais frequentes

```
   ╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲ (final: alta frequência)
                            ╱╲╱╲
            ╱╲    ╱╲   ╱╲ (início: baixa frequência)
___╱╲   ╱╲╱  ╲  ╱  ╲ ╱
```

**Diagnóstico**: heap pequeno demais OU pressão de alocação crescente. Olhar:
- **GC time %** subindo → estamos perdendo throughput em GC.
- **Eden ↓ frequência ↑** → alocação intensa.

#### Padrão problemático 3: Full GC repetido sem efeito

```
        ┌─┐       ┌─┐       ┌─┐
        │ │       │ │       │ │       ← Full GC (queda profunda)
       /│ │\_____/│ │\_____/│ │\_____
______/ └─┘     / └─┘     / └─┘
```

Se o pico atinge quase 100% do heap e Full GC mal libera 5%:

**Diagnóstico**: **leak severo, próximo ao OOM**. Há objetos ativos consumindo praticamente tudo. Heap dump **antes** do OOM final.

### 5.2 Como identificar memory leak

Roteiro investigativo:

1. **Estabelecer linha de base pós-GC**: anote `used heap` imediatamente após um GC (a linha sólida no vale do dente).
2. **Aguardar 30+ minutos** (ou um ciclo de carga).
3. **Verificar nova linha de base pós-GC**: ela subiu? Quanto?
4. Calcular **taxa de leak**: `(base2 - base1) / Δtempo`.
5. Se > 0 e consistente: **há leak**.

Exemplo numérico:
- T=0: baseline 800MB
- T=30min: baseline 950MB
- Taxa: 5MB/min → 7.2GB/dia
- Tempo até OOM (heap 4GB): ~10 horas

**Em produção**: este cálculo te dá tempo até reiniciar o serviço. Mitigação imediata é programar restart antes do estouro, enquanto investiga causa.

### 5.3 Como identificar retenção de objetos

A aba **Sampler → Memory** mostra **alocações** (taxa, classes), mas não retenção. Para retenção:

1. Tirar heap dump.
2. Aba **Classes** ordenada por **Retained Size** (descendente).
3. As classes no topo retêm o quê? Drill down em **Instances**.
4. Selecionar uma instância grande → **Show Nearest GC Root**.
5. O caminho até a GC Root revela quem está retendo.

(Detalhamento em §6.)

### 5.4 Como identificar crescimento anormal

"Anormal" é relativo à carga. Comparações úteis:

- **Heap após 1h vs após 8h sob mesma carga**: diferença significativa = anomalia.
- **Heap em ambiente de teste vs produção**: divergência pode indicar dado real disparando padrão.
- **Heap entre instâncias do mesmo cluster**: uma cresce mais que outras → bug específico àquela carga (ex: um cliente grande sempre cai naquele pod via affinity).

### 5.5 Diferença entre heap saudável e heap problemático

| Característica | Saudável | Problemático |
|----------------|----------|--------------|
| Forma | Dente de serra estável | Subida monotônica, ou serrote crescente |
| Baseline pós-GC | Estável | Crescente |
| GC time % | < 5% | > 10–15% |
| Frequência Minor GC | Constante | Acelerando |
| Frequência Full GC | Rara ou nunca (G1/ZGC) | Repetitiva |
| Old Gen | Cresce devagar, estabiliza | Cresce indefinidamente |
| Tempo de GC | Pequeno (10–100ms) | Longo (segundos) |
| Recuperação pós-GC | Cai significativamente | Mal cai |

### 5.6 Como identificar GC excessivo

Métricas de "excessivo":

- **GC overhead > 10%**: a aplicação está gastando mais de 10% do tempo total em GC. Em produção, isso causa degradação visível de latência P95+.
- **GC overhead > 98% por 5 segundos consecutivos**: a JVM dispara `OutOfMemoryError: GC overhead limit exceeded` (em ParallelGC; G1 não tem essa heurística direta mas comportamento equivalente).

**Como ver no VisualVM**: aba Monitor → painel CPU mostra "GC activity" como overlay. Picos sustentados em > 30% são alarme.

### 5.7 Como interpretar frequência de Full GC

Full GC ideal:
- **G1/ZGC/Shenandoah**: nunca (Full GC é fallback de emergência, indica **tuning errado** ou **leak**).
- **Parallel/Serial**: rara (uma vez por hora ou menos sob carga normal).

Frequência típica de problema:
- Full GC a cada poucos minutos → heap apertado ou leak.
- Full GC a cada poucos segundos → próximo do colapso.

Cada Full GC com G1 produz log:
```
[Full GC (Allocation Failure) 3845M->3801M(4096M), 8.3 secs]
```

Se `before → after` é mínimo, e `after` está perto de `max`: **leak confirmado**.

### 5.8 Correlação throughput vs GC

Throughput de aplicação = `tempo_aplicação / (tempo_aplicação + tempo_GC)`.

Se sua aplicação processa 1000 req/s normalmente e durante GC excessivo cai para 600 req/s:
- Verifique GC overhead na mesma janela: provavelmente subiu de 2% para 40%.
- Correlação visual: na aba Monitor, alinhe gráficos CPU + Heap. Picos de GC coincidem com latência P99 alta nas suas métricas externas (Prometheus/Grafana).

### 5.9 Estratégia investigativa: "Heap subindo" — receita prática

```
┌────────────────────────────────────────────────────────────┐
│  Sintoma: heap baseline crescendo                          │
└──────────────────┬─────────────────────────────────────────┘
                   │
         ┌─────────┴──────────┐
         │ Olhar Visual GC    │
         └─────────┬──────────┘
                   │
         ┌─────────┴──────────────────────┐
         │ Old Gen cresce sustentadamente?│
         └─┬───────────────────────────┬──┘
        Sim│                       Não │
           │                           │
           ▼                           ▼
  Possível leak no Old        Verificar Metaspace
  Tirar Heap Dump             Classes loaded subindo?
  Analisar dominators         Sim → leak de classloader
                              Não → false alarm
                                    (heap já estava alto antes,
                                     só está em equilíbrio)
```

### 5.10 Cenário comum: cache sem limite

**Sintoma**: aplicação processa requests, heap sobe linearmente com número de requests únicos, nunca cai.

**Causa frequente**: `HashMap` usado como cache sem expiração.

```java
// CÓDIGO PROBLEMÁTICO
private final Map<String, ExpensiveResult> cache = new HashMap<>();

public ExpensiveResult get(String key) {
    return cache.computeIfAbsent(key, this::compute);
}
```

**Como identificar no VisualVM**:
1. Heap dump.
2. Procurar `HashMap` com maior retained size.
3. Ver onde está alocado (Path to GC Root).
4. Você verá: `HashMap → field cache → MyService → singleton bean`.

**Solução**: substituir por Caffeine/Guava com `maximumSize` e `expireAfterWrite`.

---

## 6. Heap Dumps — Investigação Profunda

### 6.1 O que é um heap dump

Snapshot binário do heap em um instante. Contém **todos os objetos vivos** com seus campos, classes, e referências entre eles. Formato padrão: **HPROF** (`.hprof`).

Conteúdo:
- Lista de classes carregadas.
- Lista de instâncias com valores de campos primitivos e referências.
- Stack traces das threads (em alguns formatos).
- Estado do classloader hierarchy.
- **GC roots**: pontos de entrada de onde a coleta começa.

Não contém: código bytecode, valores de campos transientes não-vivos, alocação histórica, off-heap.

### 6.2 Quando gerar

Cenários legítimos:
- **Memory leak confirmado**: ter snapshot pré-OOM para post-mortem.
- **OOM recorrente**: usar `-XX:+HeapDumpOnOutOfMemoryError` e `-XX:HeapDumpPath=/var/log/heapdumps/`.
- **Comportamento estranho de cache**: validar quantas entradas reais tem.
- **Pré e pós refactor**: comparar overhead de objetos.

Cenários **ruins**:
- "Vou tirar um heap dump pra ver" sem hipótese — você gera 8GB de arquivo e fica perdido.
- Em produção sob carga, sem coordenação com SRE.

### 6.3 Impactos em produção

Durante a operação (HotSpot):
1. JVM atinge **safepoint global** (todas as threads param).
2. Percorre o heap inteiro escrevendo cada objeto.
3. Em 16GB de heap: **30s a 2min** de pausa total.

Mitigações:
- **Live mode**: `jmap -dump:live,format=b,file=heap.hprof <pid>` — força GC primeiro, dump apenas vivos. Reduz tamanho mas aumenta pausa total.
- **Split traffic**: tirar instância do load balancer **antes** do dump.
- **Réplica isolada**: clonar a JVM se possível (heap dump em produção real é sempre risco).

### 6.4 Geração

**No VisualVM**: botão direito na app → "Heap Dump". Salvo em diretório temporário do VisualVM.

**Via comando** (mais comum em produção):
```bash
jmap -dump:format=b,file=/tmp/heap.hprof <pid>

# Ou jcmd, mais moderno:
jcmd <pid> GC.heap_dump /tmp/heap.hprof

# Apenas vivos (força GC antes):
jmap -dump:live,format=b,file=/tmp/heap.hprof <pid>
```

Em containers:
```bash
kubectl exec myapp-pod -- jcmd 1 GC.heap_dump /tmp/heap.hprof
kubectl cp myapp-pod:/tmp/heap.hprof ./heap.hprof
```

**Trigger automático em OOM**:
```
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/heapdumps/
```

### 6.5 Como abrir dumps grandes

VisualVM começa a sofrer acima de 4GB. Para dumps grandes:

| Tamanho | Ferramenta recomendada |
|---------|------------------------|
| < 2GB | VisualVM |
| 2–8GB | Eclipse MAT (com `-Xmx12g`) |
| 8–32GB | MAT em servidor dedicado, ou parsing customizado via [Eclipse MAT batch mode](https://www.eclipse.org/mat/) |
| > 32GB | Reduzir antes (live dump, ou heap menor) |

Configurar MAT para abrir grandes dumps — editar `MemoryAnalyzer.ini`:
```
-vmargs
-Xmx16g
-XX:+UseG1GC
```

### 6.6 Conceitos-chave de análise

#### Shallow Size
Tamanho **direto** do objeto: cabeçalho + campos primitivos + referências (ponteiros). **Não inclui** o que as referências apontam.

`String s = "hello"`:
- Shallow do String: header (16B) + ref para char[] (8B) + hash (4B) + ... ≈ 24B
- Char array separadamente: 16B header + 5×2B chars + padding ≈ 32B
- **Shallow do String = 24B**, não 56B.

#### Retained Size
Memória que seria **liberada se este objeto fosse coletado**. Soma do shallow + tudo que seria liberado em cascata.

Para `String s`:
- Se ninguém mais aponta para o `char[]` interno, retained = 24 + 32 = 56B.
- Se outro objeto também aponta para o mesmo `char[]`, retained do String = só 24B (porque o char[] sobreviveria).

**Retained Size é a métrica crítica para encontrar leaks.**

#### Dominator Tree
Conceito de teoria de grafos: `A` **domina** `B` se **todo caminho** desde uma GC root até `B` passa por `A`. Logo, remover `A` libera `B`.

A árvore de dominadores é a hierarquia "se eu coletar isto, libero estas subárvores". O **objeto raiz com maior retained size é o dominator principal** — é onde o leak está concentrado.

#### GC Roots
Pontos de "verdade" — referências fora do heap que mantêm objetos vivos. Tipos:
- **Stack locals**: variáveis em frames de threads ativas.
- **Static fields**: referências em variáveis estáticas de classes.
- **JNI references**: objetos referenciados por código nativo.
- **Active threads**: threads vivas (e por extensão, ThreadLocals).
- **Monitors**: objetos com lock ativo.
- **ClassLoader / Class objects**: classes carregadas.

Um objeto está vivo **iff existe pelo menos um caminho de uma GC root até ele**.

#### Reference Chains (Path to GC Root)
A operação mais importante em análise de leak: dado um objeto suspeito, **mostrar o caminho mais curto** até uma GC root. Esse caminho identifica o *culpado*.

Exemplo de path:
```
GC Root: java.lang.Thread@0x7f0... [main]
  └─ field local: ApplicationContext@0x7f1...
       └─ field beanFactory: DefaultListableBeanFactory@0x7f2...
            └─ field singletonObjects: HashMap@0x7f3...
                 └─ entry "userCache": MyUserCache@0x7f4...
                      └─ field map: HashMap@0x7f5...   ← 3 GB aqui
```

Diagnóstico: `MyUserCache.map` está retendo 3GB. É um cache singleton sem limite.

#### Histogram (Classes view)
Lista plana: cada classe e número de instâncias, shallow total, retained total. Ordenar por retained mostra rapidamente "quem ocupa o heap".

### 6.7 Encontrando memory leaks na prática

Roteiro:

1. **Abrir dump no VisualVM**.
2. Aba **Classes** → ordenar por **Retained Size**.
3. Top 5 classes — alguma é suspeita?
   - `byte[]`, `char[]`, `Object[]` no topo é normal (estruturas de baixo nível).
   - Sua classe de domínio no topo é o culpado direto.
4. Drill down: **Instances**.
5. Selecionar a maior instância → **Show Nearest GC Root** (ou Path to GC Root).
6. Subir pela cadeia até identificar **quem segura essa estrutura**.
7. Cruzar com código.

#### Caso 1: Coleção crescendo infinitamente

**Sintoma**: `HashMap$Node[]` no topo do retained, milhões de entradas.

**Path típico**:
```
GC Root → static field RequestLog.entries → ConcurrentLinkedQueue → ...
```

**Diagnóstico**: `RequestLog` é static, acumula sem limite.

**Fix**: bounded queue ou TTL.

#### Caso 2: ThreadLocal leak (clássico)

**Sintoma**: heap cresce com volume de requests, especialmente em containers com thread pool.

**Path típico**:
```
GC Root: Thread[http-nio-8080-exec-23]
  └─ threadLocals (ThreadLocalMap)
       └─ entry: ThreadLocal@MyContextHolder → MyHeavyObject
```

**Causa**: alguém fez `threadLocal.set(big)` mas não `remove()` ao fim do request. Tomcat reusa a thread no próximo request, ThreadLocal antigo permanece. Multiplique por 200 threads × 24h.

**Fix**:
```java
try {
    threadLocal.set(value);
    // ... lógica
} finally {
    threadLocal.remove();  // SEMPRE
}
```

#### Caso 3: ClassLoader leak (hot reload)

**Sintoma**: Metaspace cresce sem limite. Cada redeploy aumenta `classes loaded`.

**Path típico**:
```
GC Root: Thread[Timer-3]
  └─ runnable: TimerTask@0x...
       └─ class: com.app.OldVersion.MyTimer (ClassLoader: webapp-v1)
            └─ classLoader → ... → todas as classes da v1
```

**Causa**: timer thread iniciada pelo webapp v1 não foi parada no `contextDestroyed()`. A thread mantém a classe → mantém o ClassLoader → mantém todas as classes da versão antiga.

**Fix**: `Timer.cancel()` em `ContextListener.contextDestroyed`. Ou usar Spring `@Scheduled` que o framework gerencia.

#### Caso 4: Cache mal-dimensionado

**Sintoma**: `Caffeine` ou `ConcurrentHashMap$Node[]` no top.

**Análise**: instâncias = 50.000.000.

**Diagnóstico**: cache configurado com `maximumSize(10_000_000)` mas sem `expireAfter`. Em workload com long-tail de chaves únicas, ele preenche e mantém.

**Fix**: revisar política. Talvez `expireAfterAccess(10, MINUTES)` resolva.

#### Caso 5: Pool de conexões com leak de prepared statements

**Sintoma**: HikariCP pool ok, mas `byte[]` cresce, prepared statements cacheados acumulam.

**Path típico**:
```
HikariPool → ConnectionPool → ProxyConnection → Connection (Postgres)
  → cache de PreparedStatement → 100.000 distintos
```

**Causa**: queries dinâmicas com strings interpoladas em vez de parâmetros, populando cache sem reuso.

**Fix**: usar `?` placeholders, ou desativar PS caching no driver.

#### Caso 6: Vazamento em aplicação reativa (Reactor/WebFlux)

**Sintoma**: `Subscription`/`Subscriber` proliferando, heap cresce com requests, raramente coletado.

**Path típico**:
```
Flux assembly chain → MonoCacheInvalidateIf → cached operator
  → Subscription nunca disposed
```

**Causa frequente**: `Mono.cache()` ou `replay()` em scope errado, ou subscribers sem cancel propagation.

**Fix**: revisar uso de operadores de cache reativo, garantir scope correto, usar `.share()` apenas quando necessário.

### 6.8 Estudo de caso completo: leak progressivo em microserviço

**Contexto**: serviço Spring Boot, 4 réplicas em K8s, heap 2GB cada. Todas reiniciam com OOMKilled aproximadamente a cada 18 horas.

**Investigação**:

1. **Monitor JMX (continuous)**: heap baseline cresce ~110MB/h consistentemente.
2. **Heap dump** ao atingir 1.8GB:
   - Total: 1.8GB.
   - Top retained: `java.util.LinkedHashMap` — 1.4GB (78% do heap!).
3. **Path to GC Root** da maior LinkedHashMap:
   ```
   Thread[scheduling-1] (GC Root)
     → field state: TaskScheduler
       → field cache: Map<TaskKey, TaskHistory>
         → entry value: TaskHistory
           → field events: LinkedHashMap   ← 1.4GB
   ```
4. **Análise da `TaskHistory`**: cada execução de task agendada acrescenta `events` com payload completo (request, response, log lines).
5. **Cruzar com código**:
   ```java
   @Component
   class TaskHistoryStore {
       private final Map<TaskKey, TaskHistory> cache = new ConcurrentHashMap<>();
       public void record(TaskKey k, Event e) {
           cache.computeIfAbsent(k, x -> new TaskHistory()).add(e);
       }
   }
   ```
6. **Causa raiz**: cache nunca é purgado. Cada execução grava sem limite.
7. **Hipótese validada**: contagem de entradas == número de execuções desde último restart.
8. **Fix**: substituir por Caffeine bounded + métrica de hit/miss + alerta de tamanho.

**Métrica de sucesso pós-fix**: heap baseline estabiliza em ~600MB. Pods deixam de reiniciar.

---

## 7. Análise de Threads

### 7.1 Estados de thread (revisão profunda)

| Estado | Quando ocorre | Equivalente em código |
|--------|---------------|------------------------|
| **NEW** | Thread criada, ainda não iniciada | `new Thread()` |
| **RUNNABLE** | Executando ou pronta para CPU | Loop ativo, cálculo |
| **BLOCKED** | Aguardando monitor (`synchronized`) | Outra thread tem o lock |
| **WAITING** | Aguarda outra thread sinalizar, sem timeout | `Object.wait()`, `Thread.join()`, `LockSupport.park()` |
| **TIMED_WAITING** | Aguarda com timeout | `Thread.sleep(N)`, `wait(N)`, `parkNanos(N)` |
| **TERMINATED** | Concluída | Saiu do `run()` |

#### RUNNABLE — sutileza importante

`RUNNABLE` em Java **não significa** que a thread está usando CPU. Inclui threads bloqueadas em I/O nativo (`socket.read()`)! O kernel pode bloquear a thread em uma chamada syscall enquanto Java a marca como RUNNABLE.

Por isso, ao ver 200 threads RUNNABLE em um thread dump, **não pressuma alta CPU**. Cruze com CPU% real.

#### PARKED (substring de WAITING)

`LockSupport.park()` e amigos. Usado por `ReentrantLock`, `CompletableFuture`, virtual threads (parking de carrier), filas concorrentes.

Em thread dump aparece como:
```
"thread-1" #42 prio=5 ... waiting on condition
   java.lang.Thread.State: WAITING (parking)
   at jdk.internal.misc.Unsafe.park(Native Method)
   ...
```

### 7.2 Como gerar thread dumps

**No VisualVM**: aba Threads → botão "Thread Dump". Gera dump em janela; salvar em arquivo via menu.

**Via CLI (mais robusto em produção)**:
```bash
jstack <pid> > /tmp/td-$(date +%s).txt

# Ou jcmd (preferível):
jcmd <pid> Thread.print > /tmp/td.txt
```

**Múltiplos dumps em sequência** (essencial para detectar progresso):
```bash
for i in 1 2 3; do
  jcmd <pid> Thread.print > /tmp/td-$i.txt
  sleep 5
done
```

**Por que múltiplos**: um único dump é uma fotografia. Se você ver thread `processOrder` em RUNNABLE, ela pode ser saudável (executando rapidamente) ou travada (presa há 10 minutos). **Apenas comparando dumps consecutivos** você sabe.

Regra: se a mesma thread aparece com o **mesmo stack trace** em 3 dumps espaçados de 5s, ela está **travada nesse ponto** ou em loop apertado.

### 7.3 Anatomia de um thread dump

```
"http-nio-8080-exec-3" #34 daemon prio=5 os_prio=0 cpu=124.50ms elapsed=8923.12s tid=0x00007f8b... nid=0x4523 runnable [0x00007f8a...]
   java.lang.Thread.State: RUNNABLE
        at java.net.SocketInputStream.socketRead0(java.base@21/Native Method)
        at java.net.SocketInputStream.socketRead(java.base@21/SocketInputStream.java:115)
        ...
        at com.app.OrderService.processOrder(OrderService.java:42)
        at com.app.OrderController.create(OrderController.java:88)
        ...
   Locked ownable synchronizers:
        - <0x00000007a1234567> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)
```

**Decompondo**:
- `"http-nio-8080-exec-3"`: nome da thread (Tomcat HTTP worker #3).
- `#34`: ID interno.
- `daemon`: thread daemon (não impede shutdown).
- `cpu=124.50ms`: CPU acumulada — útil para identificar threads "esfomeadas".
- `nid=0x4523`: native thread ID (em hex). Converter para decimal e cruzar com `top -H -p <pid>` revela CPU% por thread.
- `runnable`: estado.
- Stack trace: top é o frame mais interno (onde a thread está agora).
- `Locked ownable synchronizers`: locks que esta thread **detém**.

### 7.4 Interpretando stack traces

**Heurísticas rápidas**:

- Topo = `Native Method` em `SocketInputStream` ou `EpollEventArray.epollWait`: thread esperando I/O. Normal para workers ociosos.
- Topo = `Object.wait()`: aguardando notify. Verificar quem notifica.
- Topo = `Unsafe.park()`: aguardando condition/lock. Subir a stack até descobrir qual.
- Topo = método de aplicação em loop: provavelmente CPU-bound aqui.
- Topo = `sun.misc.Unsafe.compareAndSwap*`: contention em CAS (concorrência).

### 7.5 Identificando deadlocks

VisualVM **detecta deadlocks automaticamente** na aba Threads (banner amarelo "Deadlock detected") usando o MBean `Threading.findDeadlockedThreads()`.

Anatomia de deadlock no thread dump:
```
Found one Java-level deadlock:
=============================
"Thread-A":
  waiting to lock monitor 0x00007f1234... (object 0x000000076b1...),
  which is held by "Thread-B"
"Thread-B":
  waiting to lock monitor 0x00007f5678... (object 0x000000076b2...),
  which is held by "Thread-A"
```

**Diagnóstico**: clássico A→B / B→A.

**Detecção manual** (quando MBean não detecta — ex: deadlocks com `ReentrantLock` que não usa monitor):
1. Listar threads BLOCKED.
2. Para cada uma, ver "waiting to lock" / "parking to wait for".
3. Cruzar com "Locked synchronizers" — quem tem o lock que ela quer?
4. Se essa outra thread também está bloqueada esperando esta → deadlock.

**Anti-padrão comum que gera deadlock**:
```java
// Thread A
synchronized(resourceA) {
    synchronized(resourceB) { ... }
}

// Thread B
synchronized(resourceB) {
    synchronized(resourceA) { ... }
}
```

**Fix**: ordenação canônica de aquisição (sempre A antes de B), ou `tryLock` com timeout.

### 7.6 Identificando lock contention

**Sintoma**: muitas threads BLOCKED na mesma monitor address.

**Como ver no VisualVM**: aba Threads → muitas barras vermelhas alinhadas. Tirar dump.

**No dump**: agrupar threads por "waiting to lock 0x...". Se 50 threads esperam o mesmo address → contention.

**Análise**: identificar a thread que **possui** o lock (`Locked monitor 0x...` em outra thread). Ver o que ela está fazendo. Se está em I/O lento (DB), o lock é mantido durante I/O — anti-padrão.

```java
// PROBLEMA
public synchronized User findUser(String id) {
    return database.query(id);  // I/O bloqueado, todos os outros thread esperam
}

// FIX
public User findUser(String id) {
    User cached = cache.get(id);
    if (cached != null) return cached;
    User user = database.query(id);  // Sem lock
    cache.putIfAbsent(id, user);
    return user;
}
```

### 7.7 Identificando threads travadas

**Definição operacional**: thread cujo stack trace **não muda** entre dumps espaçados.

**Cenário 1: I/O hang**
```
java.lang.Thread.State: RUNNABLE
   at java.net.SocketInputStream.socketRead0(Native Method)
   ...
   at com.mysql.cj.protocol.a.NativeProtocol.readMessage(...)
   at com.app.repo.UserRepo.findById(UserRepo.java:32)
```

3 dumps consecutivos com mesmo stack → MySQL não responde. Investigar conexão / query slow.

**Cenário 2: Loop infinito**
```
java.lang.Thread.State: RUNNABLE
   at com.app.util.Slugify.normalize(Slugify.java:55)
   ...
```
Múltiplos dumps no mesmo método sem syscall + alta CPU = loop. Cruzar com `top -H` para confirmar.

**Cenário 3: Esperando recurso externo**
```
java.lang.Thread.State: TIMED_WAITING (sleeping)
   at java.lang.Thread.sleep(...)
```
Sleep dentro de retry loop. Possível backoff exponencial em recurso indisponível.

### 7.8 Identificando pool saturation

**Sintoma**: latência de aplicação cresce, mas CPU baixa. Filas de request acumulam.

**Análise**: thread pool worker tem tamanho fixo (Tomcat default 200, Hikari default 10). Se todos os workers estão **ocupados em I/O lento**, novos requests ficam na fila.

**Como detectar no VisualVM**:
1. Aba Threads: contar threads `http-nio-*-exec-*`. Se igual ao max e todas RUNNABLE/BLOCKED em I/O → saturado.
2. Aba MBeans → `Tomcat:type=ThreadPool` → `currentThreadsBusy`. Se igual a `maxThreads` → saturação.

**Causas comuns**:
- Downstream lento (banco com query lenta, API externa demorando).
- Conexão DB pool menor que threads — workers esperam conexão.
- Locks de aplicação serializando.

**Fix temporário**: aumentar pool. **Real**: corrigir downstream, adicionar timeouts, circuit breakers.

### 7.9 Problemas em CompletableFuture

`CompletableFuture` mal usado gera padrões específicos:

**Anti-padrão 1: bloqueio no callback**
```java
CompletableFuture.supplyAsync(this::loadData)
  .thenApply(data -> {
      return restTemplate.exchange(...);  // I/O bloqueante no ForkJoinPool common!
  });
```

No thread dump: threads `ForkJoinPool.commonPool-worker-*` em I/O. ForkJoinPool common tem só `Runtime.availableProcessors()-1` workers. Saturação rápida.

**Fix**: passar `Executor` explícito para `supplyAsync`/`thenApplyAsync`.

**Anti-padrão 2: chains profundas sem timeout**
```java
future.thenCompose(...).thenCompose(...).thenCompose(...);
```

Sem `orTimeout()`, hang infinito é possível. Aparece como threads ParkSelector aguardando para sempre.

### 7.10 Problemas em Virtual Threads (JDK 21+)

Virtual threads multiplexam-se em **carrier threads** (ForkJoinPool). Pinning ocorre quando virtual thread executa código que **não pode ceder** o carrier, principalmente:
- `synchronized` (até JDK 21; mudou em JDK 24).
- JNI calls.
- Native operations sem yield points.

**Como detectar pinning**:
```bash
java -Djdk.tracePinnedThreads=full -jar app.jar
```
Logs mostram callstack do pinning.

VisualVM 2.1.10+ tem suporte a virtual threads, mas listagem completa de milhões de virtual threads não é viável — use `jcmd <pid> Thread.dump_to_file` com formato JSON para análise programática.

### 7.11 Problemas em aplicações reativas (Reactor)

Reactor mantém poucos threads (Schedulers), reusados para muitos subscribers. Padrões problemáticos:

**Bloqueio em Schedulers.parallel()**:
```java
Mono.fromCallable(() -> blockingDbCall())  // BLOQUEIA o scheduler!
   .subscribeOn(Schedulers.parallel());
```
Thread dump: poucos `parallel-N` workers todos em I/O. Saturação imediata.

**Fix**: `subscribeOn(Schedulers.boundedElastic())` para operações bloqueantes.

**BlockHound** (`io.projectreactor.tools:blockhound`) detecta isso em runtime — habilitar em testes.

### 7.12 Estudo de caso: aplicação congelada intermitentemente

**Contexto**: e-commerce Spring Boot, intermitentemente trava por 30–90s, depois volta. Sem OOM. CPU baixa durante o trava.

**Investigação**:

1. **Monitor**: durante o congelamento, CPU < 5%, threads count estável.
2. **Thread dump (primeiro)**:
   - 198/200 workers Tomcat em BLOCKED.
   - Todos esperando lock 0x000000076b1...
3. **Quem tem o lock**? Procurar `Locked monitor 0x000000076b1`:
   ```
   "scheduler-worker-1" ...
      Locked monitor 0x000000076b1... (a com.app.cache.RefreshLock)
   ```
4. **Stack do scheduler-worker-1**:
   ```
   at java.net.SocketInputStream.socketRead0(...)
   ...
   at com.app.cache.GlobalCache.refreshAll(GlobalCache.java:88)
   ```
5. **Análise**: scheduler executa `refreshAll()` synchronized; durante I/O lento (consulta API externa), todos os workers que tentarem usar o cache ficam bloqueados.
6. **Causa raiz**: synchronized abrange operação de I/O.
7. **Fix**:
   - Remover synchronized da operação de I/O.
   - Usar `AtomicReference` para swap atômico do cache atualizado.
   - Adicionar timeout na chamada externa.

```java
// ANTES
public synchronized void refreshAll() {
    Map<K,V> fresh = externalApi.fetchAll();  // I/O bloqueante
    cache = fresh;
}

// DEPOIS
public void refreshAll() {
    Map<K,V> fresh = externalApi.fetchAll();  // sem lock
    cacheRef.set(fresh);  // swap atômico
}
```

### 7.13 Estudo de caso: thread explosion

**Contexto**: serviço cresce de 50 threads para 5000+ em uma hora. OOM nativo: "unable to create new native thread".

**Investigação**:

1. **Aba Threads**: contagem só sobe.
2. **Thread dump**: muitas threads chamadas `pool-N-thread-1`.
3. Padrão: muitos pools criados, com nomes `pool-1-...`, `pool-2-...`, `pool-3-...` até `pool-3500-...`.
4. **Hipótese**: cada execução cria um `Executors.newSingleThreadExecutor()` e nunca chama `shutdown()`.
5. **Análise de código**:
   ```java
   public void process(Job job) {
       ExecutorService pool = Executors.newSingleThreadExecutor();
       pool.submit(() -> doWork(job));
       // ESQUECEU pool.shutdown()
   }
   ```
6. **Fix**: usar pool global injetado, ou `try-with-resources` (JDK 19+ Executor é AutoCloseable).

---

## 8. CPU Profiling

### 8.1 Sampling vs Profiling (instrumentation)

| Característica | Sampling | Profiling |
|----------------|----------|-----------|
| Mecanismo | Captura stack a cada N ms | Insere contadores em bytecode |
| Overhead | 3–10% | 30%–10000% |
| Precisão | Estatística (viés Heisenberg) | Exata (mas distorce timing) |
| Métodos rápidos | Pode perder | Captura todos |
| Produção | Usável (cuidado) | **Nunca** |
| Thread state | Apenas RUNNABLE (alguns samplers) | Tudo |

**Regra prática**: **comece com sampling**. Só vá para profiling se sampling não conseguir resolver a hipótese.

### 8.2 Overhead — entendendo de verdade

Sampler overhead vem de:
1. Cada thread ser parada brevemente para captura (suspend → walk stack → resume).
2. Custo varia com **número de threads** e **profundidade média de stack**.

10 threads × stack 30 frames × sample a cada 100ms = barato.
2000 threads × stack 80 frames × sample a cada 20ms = caro.

Profiler (instrumentação) overhead vem de:
1. Cada método instrumentado tem prólogo/epílogo extra (timestamp, contador).
2. Métodos pequenos chamados milhões de vezes: overhead **multiplicado**.
3. Pode desabilitar otimizações JIT (inlining bloqueado pela instrumentação).

**Por isso async-profiler é tão melhor**: usa `perf_events` do kernel, captura sem suspender threads, sem instrumentação. Overhead < 1%.

### 8.3 Flame graphs

VisualVM **não gera flame graphs nativamente** (limitação importante). Você obtém:
- Tabela com Self/Total time por método.
- Call tree expansível.

Para flame graph real, exporte snapshot e use ferramentas externas, ou rode async-profiler em paralelo.

**Como ler um flame graph** (referência geral):
- Eixo X: largura proporcional ao tempo de CPU.
- Eixo Y: pilha de chamada (filhos acima dos pais).
- Cada caixa: um método. **Largura** = tempo. **Altura** = profundidade de stack.
- Plateaus largos no topo = onde a CPU está sendo gasta.

### 8.4 Hotspots — interpretando

Sampler do VisualVM ordena por **Total Time** ou **Self Time**.

**Self Time** é o que importa em 90% dos casos:
- Método A: Total 5000ms, Self 50ms → A não é hot, está só coordenando.
- Método B: Total 400ms, Self 380ms → B **é** o hot. 95% do tempo está nele.

**Padrão típico de hot real**: top 5 self-times somam > 60% do total → você tem hotspots claros.

**Padrão de aplicação saudável (sem hotspot)**: top 5 self-times somam < 10%, distribuição plana → trabalho está bem distribuído. Otimizar isso é difícil; geralmente requer mudança arquitetural.

### 8.5 Como identificar métodos lentos

Roteiro:
1. Reproduzir carga característica (`wrk`, `k6`, JMeter).
2. Iniciar Sampler CPU no VisualVM.
3. Esperar 2–5 minutos sob carga.
4. Stop sampler.
5. Ordenar por Self Time descendente.
6. Investigar top 10.

**Cuidado com JIT warmup**: nos primeiros 30s a JVM ainda está interpretando/compilando. Métodos parecem lentos artificialmente. Sampler **após** warmup dá foto realista.

### 8.6 Padrões problemáticos comuns

#### Loop com cálculo repetido
```java
for (Item i : items) {
    if (i.type.equals(getCurrentType().toUpperCase())) { ... }
    // getCurrentType().toUpperCase() reexecuta a cada iteração!
}
```
Sampler mostra `String.toUpperCase` com self time alto.

**Fix**: extrair para fora do loop.

#### Serialização cara repetida
```java
List<Order> orders = ...;
orders.forEach(o -> log.info("Order: " + objectMapper.writeValueAsString(o)));
```
Sampler aponta `ObjectMapper.writeValueAsString` no top, mesmo com TRACE level.

**Fix**: log lazy, formato textual simples, cache de serialização.

#### Reflection excessiva
```java
Method m = obj.getClass().getMethod(name);  // dentro de loop
m.invoke(obj, args);
```
Sampler: `Class.getMethod`, `Class.searchMethods` consumindo CPU.

**Fix**: cache de `Method` resolvido (`ConcurrentHashMap<String, Method>`).

#### XML / JSON parsing pesado
```java
documentBuilder.parse(new StringReader(xml));  // por request
```
Sampler: `XMLEventReaderImpl.next`, `XSAttributeDecl` etc. dominam.

**Fix**: schema cacheado, reuso de SAXParser, considerar binário (Avro/Protobuf).

### 8.7 Hibernate / JPA — gargalos clássicos

**Sintoma**: query simples, mas tempo total alto.

**Sampler**: `org.hibernate.engine.spi.PersistenceContext.flush` ou `EventListenerRegistry.fireEvent` no top.

**Diagnóstico**:
- **N+1 queries**: lazy loading disparando 100s de queries por request.
- **Flush automático**: `JPQL` + entity managers em modo AUTO causam flushes inesperados.
- **DirtyChecking caro**: muitos entities managed.

**Fix**:
- `JOIN FETCH` para evitar N+1.
- `setHibernateFlushMode(MANUAL)` em queries readonly.
- `@QueryHint(name = "org.hibernate.readOnly", value = "true")` em selects de relatório.
- `@DynamicUpdate` para reduzir SQL gerado.

### 8.8 Streams Java — armadilhas

```java
list.stream()
    .filter(this::expensive)
    .map(this::transform)
    .filter(this::another)
    .collect(Collectors.toList());
```

Streams têm overhead próprio: lambdas alocam, boxing/unboxing, virtual calls. Para coleções pequenas (<100), `for-each` é mais rápido.

Sampler: `Spliterators.IteratorSpliterator.tryAdvance`, lambdas (`$Lambda$NN.apply`) somam tempo significativo.

**Fix**: avaliar se streams é necessário. `parallelStream()` em ForkJoinPool common pode contender com outras tasks — usar com cuidado.

### 8.9 GC como hotspot

Se sampler mostra threads de GC (`G1 Conc#1`, `G1 Refine#0`) consumindo CPU significativo, ou métodos `oop_iterate`, `compact` no top:

**Diagnóstico**: GC pressure. Vá para §9.

### 8.10 Estudo de caso: latência alta sem CPU alta

**Contexto**: API REST, P99 = 3.5s, P50 = 50ms. CPU média 20%.

**Investigação**:

1. **Sampler CPU** mostra distribuição plana, sem hotspot real.
2. CPU baixa + latência alta → não é CPU-bound. É I/O.
3. **Thread dump** sob carga: 90% dos workers em I/O wait.
4. **Aba MBeans → HikariCP**: `pendingThreads` > 0, `activeConnections` = `maximumPoolSize` (10).
5. **Diagnóstico**: pool de DB saturado. Threads esperam conexão antes de fazer query.
6. **Métricas alinhadas**: tempos espelham `pool.acquireTimeout`.

**Fix**:
- Aumentar pool (15 → 30).
- Reduzir time-in-connection: queries lentas otimizadas.
- Ler-réplica para queries de relatório.

---

## 9. Garbage Collector Analysis

### 9.1 Os GCs em uso atualmente

#### G1GC (default JDK 9+)

Region-based: heap dividido em ~2048 regiões de 1–32MB. Cada região é Eden, Survivor, Old ou Humongous (objetos > 50% região).

Fases:
- **Young Collection**: copia Eden+Survivors ativos. STW.
- **Concurrent Marking**: percorre live set em background.
- **Mixed Collection**: coleta Young + algumas regiões Old. STW.
- **Full GC**: fallback (não deveria ocorrer em produção bem tunada).

Tuning chave:
- `-XX:MaxGCPauseMillis=200` (default): G1 tenta atingir esta pausa.
- `-XX:G1HeapRegionSize=N` (auto).
- `-XX:InitiatingHeapOccupancyPercent=45` (default): % de Old que dispara concurrent marking.

#### ZGC

Concurrent, sub-ms pause. Suporta heaps de TB. Move objetos enquanto aplicação roda (uses **load barriers**).

Trade-off: **maior throughput cost** (~10–15% pior que G1 em throughput puro), mas **latência ínfima e previsível**.

Habilitar (JDK 17+ generational):
```
-XX:+UseZGC
-XX:+ZGenerational  # JDK 21+
```

#### Shenandoah

Similar a ZGC: concurrent, low-pause. Origem RedHat. Default em RHEL OpenJDK builds.

#### Parallel GC

Throughput-oriented. STW para Young e Old. Default em JDK 8 server, **não recomendado** para serviços online em JDK 17+.

#### CMS (deprecated, removido JDK 14)

Parou de receber atualizações. Se sua app ainda usa, **migre para G1**.

#### Serial GC

Single-threaded. Para containers pequenos (< 100MB heap).

### 9.2 Como ver o GC em uso

```bash
java -XX:+PrintFlagsFinal -version | grep -E "Use.*GC"
# ou em runtime:
jcmd <pid> VM.flags | grep GC
```

Em VisualVM: aba **Overview** lista flags.

### 9.3 Logs de GC — fundamentais

GC log é a fonte de verdade. **Sempre habilitar em produção**:

```bash
-Xlog:gc*=info,gc+heap=debug:file=/var/log/gc.log:time,uptime,level,tags:filecount=10,filesize=50M
```

Saída típica G1:
```
[2024-03-15T10:23:01.234+0000][1234.567s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 1234M->456M(2048M) 23.456ms
```

Decompondo:
- `Pause Young (Normal)`: minor GC, normal.
- `(G1 Evacuation Pause)`: causa.
- `1234M->456M`: heap antes/depois.
- `(2048M)`: heap total.
- `23.456ms`: duração da pausa.

Padrões:
- `Pause Young (Mixed)` → coleta young + algumas regiões old.
- `Pause Full (Allocation Failure)` → **Full GC**, alarme.
- `Pause Full (Metadata GC Threshold)` → metaspace cheio.

### 9.4 Como interpretar comportamento do GC

#### Padrão saudável (G1, serviço online)
- Young pauses: 10–50ms.
- Frequência: a cada 1–10s.
- Mixed pauses: ocasionais, similar latência.
- Full GC: **zero**.
- GC overhead: < 5%.

#### Padrão problemático: pauses excessivas
GC pause de 2s — investigar:
- Heap muito grande para G1? (Considerar ZGC para > 32GB.)
- `MaxGCPauseMillis` baixo demais com heap saturado.
- IPC com referências cross-region (RSet humongous).

#### Promotion failure
```
[GC(N) To-space exhausted]
```
Significado: Young GC não conseguiu copiar tudo para Survivors → promoveu de emergência → Old encheu → degradou para Full GC.

**Causa**: Survivors muito pequenos OU pico de alocação OU Old quase cheio.

#### Fragmentation (G1 Humongous)
Objetos > 50% region size são alocados como **Humongous** diretamente em Old. Muitos humongous → fragmentação → Full GC.

Detecção:
```bash
-Xlog:gc+heap=debug
# procurar "humongous regions"
```

**Fix**: aumentar `G1HeapRegionSize` (e.g. de 4M para 32M).

#### Under-sized heap
Sintoma: GCs constantes, Old sempre próximo de 100%, throughput colapsa.

**Fix**: `-Xmx` maior. Mas sempre validar primeiro **se há leak**.

#### Over-sized heap
Sintoma: GCs raros (`-Xmx32g` em app que só usa 4g), mas quando ocorrem são longos (tempo proporcional ao heap).

**Fix**: reduzir `-Xmx` para algo entre `1.5x – 2x` do working set real.

### 9.5 Throughput vs latency

| Métrica | Throughput-oriented | Latency-oriented |
|---------|---------------------|------------------|
| GC | Parallel | G1, ZGC, Shenandoah |
| Pauses | Aceita longas | Minimiza |
| Overhead total | Mínimo | Maior |
| Caso de uso | Batch, ETL | Online, REST APIs |

Trade-off real: ZGC tem ~10% overhead de CPU dedicado a barreiras concorrentes, mas pause sub-ms. Em serviço com SLA P99.9 < 50ms, esses 10% valem a pena. Em batch noturno, não.

### 9.6 Visual GC plugin — leitura visual

```
                 [Visual GC]
Compile Time:  ▓▓░░░░░░░░░░░░░░░░░░  10ms total
Class Loader:  ▓░░░░░░░░░░░░░░░░░░░  3ms total
GC Time:       ▓▓▓▓▓░░░░░░░░░░░░░░░  450ms total

Eden Space:    ▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░  65% of 256MB
S0:            ▓░░░░░░░░░░░░░░░░░░░  5% of 32MB
S1:            ▓▓▓░░░░░░░░░░░░░░░░░  15% of 32MB  [active]
Old Gen:       ▓▓▓▓▓▓▓▓░░░░░░░░░░░░  40% of 1024MB
Metaspace:     ▓▓▓▓▓▓▓░░░░░░░░░░░░░  35% of 256MB
```

**Padrões a procurar**:

- **Eden subindo e zerando ritmadamente**: saudável.
- **S0/S1 alternando**: saudável.
- **Old subindo lentamente, estabilizando**: saudável.
- **Old subindo continuamente sem queda pós-Full**: leak.
- **Eden pequeno e enchendo várias vezes/s**: pressão de alocação. Aumentar Young.
- **Survivors sempre 100%**: tenuring threshold inadequado, promovendo direto.

### 9.7 Estudo de caso: GC excessivo

**Contexto**: serviço de pricing, picos diários degradam P99 de 80ms para 800ms.

**Investigação**:

1. **GC log durante pico**:
   ```
   ... Pause Young 1850M->1820M(2048M) 89ms
   ... Pause Young 1920M->1900M(2048M) 120ms
   ... Pause Young 1980M->1970M(2048M) 145ms
   ```
2. **Padrão**: Young GCs a cada ~1s, cada um liberando pouco. Old enche progressivamente.
3. **Visual GC**: Old quase 100%, Eden enchendo rápido demais para survivors absorverem.
4. **Hipótese**: heap pequeno demais OU promoção excessiva.
5. **Análise de allocation**: Sampler memory mostra `BigDecimal[]` sendo alocado massivamente.
6. **Causa raiz**: cálculo de pricing aloca arrays temporários gigantes em loop hot.
7. **Solução combinada**:
   - Aumentar `-Xmx` de 2g para 4g (mitigação imediata).
   - Otimizar código para reusar arrays (eliminar 70% das alocações).
   - Após otimização, heap voltou a 2g sem problema.

**Lições**:
- Aumentar heap **mascara** problemas de alocação. Sempre investigar a fonte.
- GC overhead alto + Old crescente + Young alocando muito = pressure de alocação, não leak.

### 9.8 Estudo de caso: Full GC repetido

**Contexto**: serviço Spring que rodava bem em dev, em prod faz Full GC a cada 5 minutos.

**Investigação**:

1. **GC log prod**:
   ```
   [Full GC (Ergonomics) 3950M->3940M(4096M) 4.5secs]
   ```
2. Full GC libera apenas 10MB → Old está cheio de objetos vivos.
3. **Heap dump**: top retained `byte[]` em `LogbackEvent` — buffers enormes.
4. **Análise**: Logback configurado em prod com nível DEBUG (esquecido após troubleshooting), gerando GB de eventos por minuto.
5. **Fix**: nível INFO + assíncrono.

**Lição**: nem todo problema de heap está em "código de aplicação" — bibliotecas e configuração de logging são fontes recorrentes.

---

## 10. Análise de Aplicações Spring Boot

Spring Boot adiciona padrões específicos ao diagnóstico. Esta seção é prática.

### 10.1 Memory leaks em beans singleton

**Sintoma**: heap cresce, retained dominado por bean Spring de scope singleton.

**Padrões frequentes**:

- **`Map` ou `List` como field de `@Component`**: acumulando entradas indefinidamente.
- **`@EventListener` retendo eventos**.
- **`ApplicationEventPublisher` com listeners não desregistrados**.

**Como ver no VisualVM**:
1. Heap dump.
2. Buscar pela classe do bean.
3. Path to GC root → ApplicationContext → BeanFactory.
4. Inspecionar fields → coleções suspeitas.

### 10.2 Problemas de cache (Caffeine, EhCache, Redis local)

**Cache desconfigurado**:
- `maximumSize` ausente → unbounded.
- `expireAfterWrite` ausente → entradas eternas.
- Chaves complexas (objetos sem `equals/hashCode` apropriado) → cache miss permanente, instâncias duplicadas.

**Diagnóstico via heap dump**:
- `BoundedLocalCache` instances no top.
- Examinar `data` (CHM interno) → contagem real de entradas.

**Diagnóstico via MBeans**:
```
javax.cache:type=CacheStatistics,name=usersCache
  → hitCount, missCount, hitPercentage
```
Se hitPercentage < 30% → cache não está ajudando, custo > benefício.

### 10.3 Hibernate — diagnóstico

**Sintomas comuns**:
- N+1 queries.
- Session aberta por longas operações.
- Flush automático em momento errado.
- Cache de segundo nível mal configurado.

**Como diagnosticar**:

1. **Habilitar SQL logging temporariamente**:
   ```yaml
   logging.level.org.hibernate.SQL: DEBUG
   logging.level.org.hibernate.type.descriptor.sql.BasicBinder: TRACE
   ```
2. **Sampler CPU**: se Hibernate aparece dominante → revisar mapping/queries.
3. **Heap dump**: muitos `org.hibernate.engine.spi.PersistenceContext` retidos → sessions não fechadas.

**Configuração de hint para queries readonly**:
```java
@QueryHints({
    @QueryHint(name = HINT_FETCH_SIZE, value = "100"),
    @QueryHint(name = HINT_READ_ONLY, value = "true")
})
List<Report> findReports();
```

### 10.4 Pool exhaustion

**HikariCP** é dominante hoje. Sintomas:

- `HikariPool-1 - Connection is not available, request timed out after 30000ms`.
- Latência de aplicação cresce mesmo com DB rápido.
- Threads HTTP em I/O wait.

**Diagnóstico**:
- MBean `com.zaxxer.hikari:type=Pool (HikariPool-1)` → `ActiveConnections`, `IdleConnections`, `ThreadsAwaitingConnection`.
- Se `ThreadsAwaitingConnection > 0` consistentemente → pool insuficiente OU connection leak.

**Connection leak** (conexão tomada e não devolvida):
```java
// LEAK
Connection c = dataSource.getConnection();
PreparedStatement ps = c.prepareStatement(sql);
// Esqueceu try-with-resources, exceção rapta a conexão
```

HikariCP detecta via `leakDetectionThreshold`:
```yaml
spring.datasource.hikari.leak-detection-threshold: 30000
```
Após 30s, log warning com stack do código que pegou a conexão.

### 10.5 Deadlocks em transações

**Cenário**: transação A faz UPDATE em ordem (orderId=1), transação B faz UPDATE em ordem (orderId=2). Depois A tenta orderId=2 e B tenta orderId=1 → deadlock no DB.

**No VisualVM**:
- Threads em `socketRead0` esperando resposta do DB.
- Não aparece como Java deadlock.
- Logs do DB mostram `Deadlock found when trying to get lock`.

**Fix**: ordenar acessos a recursos canonicamente.

### 10.6 WebClient leaks (Reactor / WebFlux)

**Sintoma**: `Native PollerThread` proliferando, FDs vazando.

**Causa**: `WebClient` instanciado por request:
```java
public Mono<X> call() {
    return WebClient.create("http://x").get()...;  // novo client a cada call
}
```

**Fix**: bean singleton:
```java
@Bean
public WebClient webClient(WebClient.Builder builder) {
    return builder.baseUrl("http://x").build();
}
```

### 10.7 Kafka consumers

**Padrões problemáticos**:

- **Consumer poll lento**: processamento por mensagem demora, partitions revoke.
- **OOM em batch grandes**: `max.poll.records=500` + payload pesado → heap pico.
- **Threads consumer crescendo**: cada `@KafkaListener` cria container.

**Diagnóstico**:
- VisualVM Threads: nomes `org.springframework.kafka.KafkaListenerEndpointContainer#0-N-C-1`.
- Sampler: `KafkaConsumer.poll` dominante? Tempo gasto em processamento ou na rede?
- Heap: `ConsumerRecord` retidos → processamento mais lento que pull.

### 10.8 Schedulers (`@Scheduled`)

Default Spring usa um único thread para todos os `@Scheduled`. Se uma task trava, **todas** atrasam.

**Diagnóstico**: thread dump mostra `scheduling-1` ocupada num método, outras tasks "atrasadas" não disparam.

**Fix**:
```java
@Bean
public TaskScheduler taskScheduler() {
    ThreadPoolTaskScheduler s = new ThreadPoolTaskScheduler();
    s.setPoolSize(5);
    s.setThreadNamePrefix("scheduler-");
    return s;
}
```

### 10.9 Aplicações reativas (WebFlux)

**Diagnóstico de pinning/blocking**:

1. **BlockHound** habilitado em testes:
   ```java
   BlockHound.install();
   ```
   Falha imediata se código bloqueante rodar em scheduler reativo.
2. **Thread count baixo**: bom, característico de WebFlux. `reactor-http-nio-N` com `N = #cores`.
3. **Se threads crescendo**: provavelmente `boundedElastic` em uso massivo (operações bloqueantes).

### 10.10 Serialização JSON/XML

Jackson é cara se mal usado. Padrões:

- **`new ObjectMapper()` por request**: `ObjectMapper` é thread-safe e caro de construir. Sempre singleton.
- **`@JsonView` complexos**: grande overhead reflexivo na primeira serialização (cacheado depois).
- **`writeValueAsString` em log**: ver §8.6.

**Diagnóstico**: Sampler CPU mostra `ObjectMapper.writeValue*`, `BeanSerializer.serialize*`. Se total significativo: revisar.

---

## 11. Investigação de Problemas Reais (Cenários End-to-End)

Esta seção é o coração operacional. Cada cenário segue: **Sintomas → Hipóteses → Estratégia → Como usar VisualVM → Evidências → Diagnóstico → Solução**.

### 11.1 Cenário: CPU em 100%

**Sintomas**:
- Container/host com CPU sustentada acima de 95%.
- Latência elevada.
- Healthchecks podem timeout.

**Hipóteses iniciais (em ordem de probabilidade)**:
1. Loop infinito em código de aplicação.
2. GC excessivo (CPU consumida pelo collector).
3. Concorrência ruim (CAS spinning, contention).
4. Compilação JIT massiva (cold start).
5. Native call em loop (serialização, regex).

**Estratégia**:
1. Confirmar **se é CPU de aplicação ou GC**: aba Monitor — GC overlay.
2. Identificar **qual thread** está consumindo: `top -H -p <pid>` e cruzar com thread dump.
3. Capturar Sampler CPU.
4. Tirar 3 thread dumps espaçados.

**Como usar VisualVM**:
- Monitor → ver split CPU vs GC%.
- Threads → identificar threads RUNNABLE persistentes.
- Sampler CPU → ver onde o tempo é gasto.

**Evidências típicas**:

Caso A — loop infinito:
- 1 thread RUNNABLE consumindo 100% de 1 core.
- Sampler: 95% do tempo no método `Validator.recursiveCheck`.
- Stack idêntico em 3 dumps.

Caso B — GC excessivo:
- Threads `G1 Concurrent`, `G1 Refine` no top.
- GC% > 30%.
- Heap quase cheio.

Caso C — contention:
- Múltiplas threads em `Unsafe.compareAndSwap*`.
- Self time alto em `ConcurrentHashMap.transfer`, `LongAdder` etc.

**Diagnóstico final**: combinação das evidências. Solução é específica:

| Caso | Solução |
|------|---------|
| Loop infinito | Adicionar break, validar entrada |
| GC excessivo | Aumentar heap (mitigação) + investigar alocação |
| Contention | Reduzir granularidade de locks, considerar estruturas lock-free |
| Cold start | Pre-warmup, AOT (`jlink`/Native Image), `-XX:CompileThreshold=` |

### 11.2 Cenário: OOMKilled

**Sintomas**:
- Pod K8s reiniciando com `OOMKilled`.
- `dmesg` mostra `oom-killer` matando o processo.
- **Importante**: pode ocorrer **sem** OOM Java (JVM heap saudável, mas total RSS estourou limite do container).

**Hipóteses**:
1. Heap Java cresceu até `-Xmx` e ainda extrapolou (off-heap).
2. Native memory leak (DirectByteBuffer, JNI, Netty).
3. Thread stacks consumindo (thread explosion).
4. Code cache ou metaspace estourando.
5. Limit do container menor que `-Xmx` + overhead.

**Estratégia**:
1. Calcular memory budget total: `-Xmx + Metaspace + Code Cache + ThreadCount × Xss + Direct Memory + native`.
2. Verificar se total > limit do container.
3. Habilitar Native Memory Tracking.
4. Tirar heap dump pré-OOM.

**Como usar VisualVM**:
- Monitor: ver heap usage real ao longo do tempo.
- MBean → MemoryPool: cada pool individualmente.
- Threads: contagem total. Crescente?

**Evidências**:

Caso A — heap normal, RSS alto:
- VisualVM mostra heap 1.8GB (de 2GB max), saudável.
- `kubectl top pod`: 4GB de uso.
- Diagnóstico: 2GB são off-heap.

Caso B — thread explosion:
- Thread count 5000 (era 50 ontem).
- 5000 × 1MB stack = 5GB.

Caso C — leak Java clássico:
- Heap subindo monotonicamente até OOM Java (exceção registrada antes do kill).

**Diagnóstico e solução**:

| Caso | Solução |
|------|---------|
| Heap-only | Investigar leak (§6) |
| Off-heap | NMT, async-profiler, revisar Netty/Tomcat APR |
| Thread explosion | Pool fixo, `Executors.newFixedThreadPool` |
| Container apertado | Ajustar `-Xmx` para `0.7 × limit` + tunar threads |

**Configuração recomendada**:
```bash
java \
  -XX:+UseContainerSupport \
  -XX:MaxRAMPercentage=75.0 \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/heapdumps/ \
  -XX:NativeMemoryTracking=summary \
  -jar app.jar
```

### 11.3 Cenário: Latência alta sem CPU alta

Visto em §8.10. Recapitulando o roteiro:

1. CPU baixa + latência alta = não é CPU-bound.
2. Thread dump → maioria em I/O wait?
3. Verificar pools: HTTP, DB connection, HTTP client.
4. Identificar downstream lento.
5. Adicionar timeout / circuit breaker.

### 11.4 Cenário: GC excessivo

Tratado em §9.7. Resumo do diagnóstico:

```
GC overhead alto?
├── Sim
│   ├── Old crescendo? → leak (heap dump)
│   ├── Old estável, Eden frenético? → pressão de alocação (Sampler memory)
│   └── Pause individual longa? → tuning de GC ou trocar collector
└── Não → problema é outro
```

### 11.5 Cenário: travamentos intermitentes

**Sintomas**:
- App responde normalmente, depois "congela" 30–90s, depois volta.
- Sem OOM, sem reinício.
- Recorrente.

**Hipóteses**:
1. Full GC longo (especialmente em heaps grandes com Parallel GC).
2. Lock global (synchronized abrangendo I/O).
3. Safepoint demorando para todas as threads chegarem.
4. STW por heap dump automático ou outro tooling externo.
5. Pause de container (CPU throttling em K8s).

**Estratégia**:
1. Habilitar GC log + safepoint log.
2. Capturar thread dumps **durante** o congelamento (script de monitoramento que dispare `jcmd Thread.print` se latência > X).
3. Cruzar timestamps com GC log.

**Como usar VisualVM**:
- Monitor durante o evento: heap pula? GC%?
- Visual GC: ver pause type.

**Evidências e diagnóstico**:

| Evidência | Diagnóstico |
|-----------|-------------|
| GC log: `Pause Full 89.5secs` | Full GC patológico |
| Thread dump: 200 threads BLOCKED no mesmo lock | Lock global (cf §7.12) |
| Safepoint log: `time-to-safepoint 45000ms` | Thread em loop sem safepoint |
| Sem nada óbvio + métricas K8s mostram throttling | CPU limit do container |

### 11.6 Cenário: aplicação congelada (não responde)

Diferença vs intermitente: **não volta**. Diagnóstico imediato:

1. **Thread dump** (`jstack` ou VisualVM).
2. Verificar deadlock automático.
3. Verificar lock contention massiva.
4. Verificar se main / scheduler está vivo.

Se thread dump não responde (`jstack` trava), a JVM pode estar em safepoint travado. Última saída: heap dump for force, ou kill -3 (que escreve thread dump em stderr) e analisar log.

### 11.7 Cenário: memory leak progressivo

Roteiro detalhado em §6. Marcos:

- **Identificar**: monitor JMX contínuo, baseline pós-GC subindo.
- **Quantificar**: taxa MB/h, time-to-OOM.
- **Capturar**: heap dump em momento representativo (heap > 50% do max).
- **Analisar**: dominator tree → top retained → path to GC root.
- **Validar hipótese**: heap dump segundo após algumas horas mostra a mesma estrutura crescida.
- **Corrigir**: cache bounded, remoção em lifecycle, etc.
- **Verificar fix**: post-deploy, baseline pós-GC estabiliza.

### 11.8 Cenário: thread explosion

Tratado em §7.13. Pontos-chave:

- Sintoma: thread count crescendo continuamente.
- Causa frequente: `ExecutorService` criado por request sem `shutdown()`.
- Outras: muitos `Timer`, schedulers não-singletons, libraries instanciando pools internos.

### 11.9 Cenário: pool saturation

Tratado em §7.8 e §10.4. Pontos-chave:

- HTTP workers ocupados em I/O lento.
- DB pool insuficiente.
- HTTP client pool insuficiente para downstream.

Métricas críticas:
- `currentThreadsBusy / maxThreads` > 0.9 sustentado.
- `HikariCP.ThreadsAwaitingConnection` > 0.

### 11.10 Cenário: throughput degradando

**Sintomas**: req/s caindo lentamente ao longo de horas/dias, sem mudança óbvia.

**Hipóteses**:
1. Memory leak progressivo causando GC overhead crescente.
2. Cache crescendo até virar lookup linear (degradação algorítmica).
3. Filas internas crescendo (consumer mais lento que producer).
4. DB com tabelas crescendo sem índices, queries cada vez mais lentas.
5. Thread pool saturando progressivamente.

**Estratégia**: monitoramento longitudinal (não pontual). Tirar:
- Heap snapshot a cada 1h (programaticamente via JMX).
- GC log analisado em janelas.
- Métricas de latência por endpoint.

**Como usar VisualVM**: este cenário precisa de Prometheus/Grafana mais que VisualVM. Use VisualVM para validar hipóteses pontuais (heap dump comparativo, sampler em janela degradada).

---

## 12. Estratégia Profissional de Troubleshooting JVM

### 12.1 O fluxo profissional

```
┌────────────────────────────────────────────────────────────┐
│  1. COLETAR EVIDÊNCIAS                                     │
│     Logs, métricas, dumps, timestamps de eventos           │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  2. ANÁLISE INICIAL                                        │
│     "O que mudou? Quando começou? Quem é afetado?"         │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  3. IDENTIFICAR SINTOMAS PRIMÁRIOS                         │
│     CPU? Heap? Threads? Latência? Throughput?              │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  4. CORRELACIONAR MÉTRICAS                                 │
│     Heap × Threads × CPU × GC × Métricas de negócio        │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  5. ISOLAR O PROBLEMA                                      │
│     Replicar em ambiente menor, isolar variável            │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  6. VALIDAR HIPÓTESE                                       │
│     "Se X é a causa, então Y deve ser observável"          │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  7. MITIGAR (curto prazo)                                  │
│     Restart, rollback, scale, feature flag                 │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  8. CORRIGIR DEFINITIVAMENTE                               │
│     Code fix, config, tuning, refactor                     │
└──────────────────────┬─────────────────────────────────────┘
                       ▼
┌────────────────────────────────────────────────────────────┐
│  9. VALIDAR FIX EM PRODUÇÃO                                │
│     Métricas pós-deploy comprovam resolução                │
└────────────────────────────────────────────────────────────┘
```

### 12.2 Como pensar como especialista JVM

Princípios:

**Sempre busque a causa raiz, não o sintoma.** Aumentar `-Xmx` faz OOM sumir hoje. Mas se há leak, ele volta. Pergunte sempre: "por quê?". Cinco vezes (`5 Whys`).

**Métricas mentem em isolamento.** "CPU em 80%" — ruim ou bom? Depende do que está fazendo. Sempre cruzar.

**Saiba a baseline.** Se você não conhece o comportamento normal, não consegue identificar anomalia. Capture métricas em estado saudável.

**Hipótese, não conclusão.** "Acho que é leak" → "se for leak, então retained de X subirá no segundo dump 2h depois". **Teste.**

**Custo do diagnóstico vs do bug.** Para um bug pequeno, gastar 8h em produção fazendo profile é desproporcional. Para um bug que custa $10k/h, fazer rollback rápido e investigar offline é racional.

**Prefira evidências post-mortem reproduzíveis.** Heap dump + thread dump + GC log capturados durante o evento valem mais que tentar replicar em dev semanas depois.

### 12.3 Como evitar conclusões erradas

**Erros comuns de análise**:

1. **Confundir RUNNABLE com CPU-bound**: thread em I/O nativo aparece RUNNABLE. Sempre cruze com CPU% real.
2. **Heap dump sob carga vs sob ócio**: carga determina o que está vivo. Tirar dump sem carga pode esconder o problema.
3. **Sampler com aplicação não-aquecida**: JIT ainda não otimizou. Métodos parecem mais caros.
4. **Olhar Total Time em vez de Self Time**: faz métodos coordenadores parecerem hot.
5. **"O heap é grande, deve ser leak"**: heap de 8GB pode ser saudável se a app tem cache de 6GB legítimo. Sempre olhe a **forma** (estável vs crescente).
6. **"GC frequente é ruim"**: GCs Young rápidos são saudáveis. Frequência por si só não é métrica.
7. **Heap dump sem `live` em produção**: inclui objetos coletáveis, infla análise. Use `live` (mas saiba que ele força Full GC).
8. **Comparar heap dumps tirados em momentos diferentes do ciclo**: um logo após GC e outro pré-GC parecem ter "leak" artificial.

### 12.4 Correlacionar CPU, heap e threads

Mapa mental:

```
CPU ↑ + Heap ↑ + GC% ↑ → pressão de alocação ou leak
CPU ↑ + Heap →  + GC% → → hot method (Sampler)
CPU → + Heap → + Threads ↑ I/O wait → pool/downstream issue
CPU ↑↑ + 1 thread em RUNNABLE → loop infinito
CPU →  + Threads ↑ + Heap ↑ → thread explosion + leak via stacks
GC% ↑↑ + Heap full + Old not freeing → leak
GC% ↑↑ + Eden frenético + Old estável → alocação excessiva
```

### 12.5 Causa vs sintoma

Exemplo:

**Sintoma**: API retornando 503.
**Sintoma intermediário**: Tomcat threads esgotadas.
**Sintoma intermediário**: HikariCP `ThreadsAwaitingConnection` alto.
**Sintoma intermediário**: queries lentas no DB.
**Causa raiz**: índice ausente em coluna usada em `WHERE`.

Cada nível parece "o problema" mas é só um sintoma. Subir até a causa toma disciplina.

### 12.6 Checklist de diagnóstico

Para cada incidente, responda:

- [ ] Qual o sintoma observável (métrica + valor)?
- [ ] Quando começou exatamente?
- [ ] O que mudou nas últimas 24h? (deploy, config, traffic, dado)
- [ ] É contínuo ou intermitente?
- [ ] Afeta todas as instâncias ou algumas?
- [ ] Outras dependências afetadas?
- [ ] Logs da JVM mostram algo? (GC, errors, warnings)
- [ ] Heap baseline pós-GC: estável?
- [ ] Thread count: estável?
- [ ] CPU é da app ou de GC?
- [ ] Sampler capturado?
- [ ] Thread dump durante o evento?
- [ ] Heap dump capturado?
- [ ] Hipótese formulada e testável?
- [ ] Mitigação em vigor?

---

## 13. Boas Práticas

### 13.1 Monitoramento contínuo de produção

**Sempre tenha**:
- GC log persistente com rotação (`-Xlog:gc*:file=...:filecount=10,filesize=50M`).
- JMX exposto em porta interna (não internet) com auth.
- Heap dump on OOM habilitado.
- JFR contínuo (custo < 1%): `-XX:StartFlightRecording=settings=profile,maxsize=512m,filename=...`.
- Prometheus metrics via Micrometer.
- Alertas em: heap baseline > X, GC overhead > 10%, thread count > Y, restart frequency.

### 13.2 Como evitar profiling destrutivo

Regras:
- **Nunca rode Profiler (instrumentation) em produção.**
- **Sampler em produção apenas em janela controlada e com plano de rollback.**
- **Heap dump apenas em instância isolada do load balancer.**
- **Use JFR em vez de VisualVM Sampler quando possível.** JFR foi desenhado para baixo overhead em produção.

### 13.3 Como gerar dumps com segurança

**Heap dump em produção**:
1. Avisar SRE/oncall.
2. Drenar tráfego da instância (load balancer).
3. Aguardar conexões em curso terminarem.
4. `jcmd <pid> GC.heap_dump /var/log/heap.hprof`.
5. Copiar para análise offline.
6. Restaurar tráfego.

**Thread dump**: muito menos invasivo. Pode ser feito em instância produtiva, mas múltiplos dumps em sequência (3 com 5s) ainda causam pequenas pausas. Nunca em loop apertado.

### 13.4 Análise de aplicações grandes

Heaps > 16GB:
- Use Eclipse MAT, não VisualVM.
- Pre-filter dump com `jhat` ou `mat`-batch-mode.
- Considere `-XX:+UseStringDeduplication` para reduzir.
- Trabalhe com sampling de objetos quando possível (`jmap -histo` em vez de full dump).

### 13.5 Microsserviços

- Monitorar agregadamente (Prometheus + Grafana) + drilldown individual via JMX.
- Quando um serviço tem problema: identificar o pod específico, port-forward, VisualVM nele.
- Evitar dumps sincronizados em todos os pods (tempestade de I/O).

### 13.6 Kubernetes

- Não use containers `slim` que removem `jcmd`/`jstack` — você vai precisar deles.
- Mount um `emptyDir` para dumps (`/var/log/heapdumps`).
- `terminationGracePeriodSeconds` longo o suficiente para dump on OOM completar.
- Considere sidecar de troubleshooting com tools (jcmd, async-profiler, mat-batch).

### 13.7 Observabilidade complementar

VisualVM é uma peça. Stack completa:

| Camada | Ferramentas |
|--------|-------------|
| Métricas | Prometheus + Micrometer |
| Logs | Loki / ELK |
| Tracing | OpenTelemetry, Jaeger, Tempo |
| Profiling contínuo | JFR, async-profiler, Pyroscope |
| Heap analysis | Eclipse MAT |
| Investigação interativa | VisualVM, JMC |
| Synthetic monitoring | Healthchecks externos |

---

## 14. Cheatsheet Final

### 14.1 Sintoma → Possível causa

| Sintoma | Causa provável | Próxima ação |
|---------|---------------|--------------|
| CPU 100% sustentada | Loop, GC, contention | Sampler + thread dump |
| OOM Java heap | Leak, undersized heap | Heap dump |
| OOMKilled (container) | Off-heap, threads, total RSS | NMT, thread count |
| Latência alta, CPU baixa | I/O, pool saturation | Thread dump + métricas pool |
| Travamento intermitente | Full GC, lock global | GC log + thread dump no evento |
| Heap monotonicamente crescente | Memory leak | Heap dump comparativo |
| Thread count crescendo | Thread leak | Thread dump |
| Metaspace crescendo | Classloader leak | Heap dump + classloader analysis |
| Throughput degradando | Cache crescendo, DB lento | Métricas + sampler longitudinal |
| Full GC repetido | Leak ou heap pequeno | Heap dump |
| Code cache cheio | Muitas classes geradas | MBean MemoryPool |

### 14.2 Métrica → Interpretação

| Métrica | Valor saudável | Sinal de alerta |
|---------|----------------|-----------------|
| GC overhead | < 5% | > 10% |
| Young GC pause | < 50ms | > 200ms |
| Old/Mixed GC pause | < 200ms | > 1s |
| Full GC frequency | 0/dia (G1/ZGC) | > 1/h |
| Heap baseline pós-GC | Estável | Crescente |
| Thread count | Estável, ~ pool sizes | Monotonicamente crescente |
| CPU GC vs app | < 10% GC | > 30% GC |
| `currentThreadsBusy / max` | < 0.7 | > 0.9 |
| HikariCP awaiting | 0 | > 0 sustentado |
| Code cache % | < 80% | > 90% |
| Metaspace % | Estável após warmup | Crescente após cada deploy |

### 14.3 Estado de thread → Significado

| Estado | Significado | Ação se muitas threads |
|--------|-------------|------------------------|
| RUNNABLE (app code) | Trabalhando ou em I/O nativo | Cruzar com CPU% |
| RUNNABLE (Native socket read) | Aguardando I/O | Verificar downstream |
| BLOCKED | Esperando monitor | Procurar contention/deadlock |
| WAITING | wait/park/join sem timeout | Verificar quem deveria notificar |
| TIMED_WAITING | sleep ou wait com timeout | Geralmente OK |
| TERMINATED | Concluída | Pode haver vazamento de Thread objects |

### 14.4 Padrão GC → Diagnóstico

| Padrão | Diagnóstico provável |
|--------|---------------------|
| Young pauses constantes 10–50ms, Old plano | Saudável |
| Young pauses crescendo | Survivors mal-dimensionados ou Old saturando |
| Full GC ocasional aliviando Old | Pressão de promoção |
| Full GC sem alívio | Leak severo |
| Pause > 1s em G1 com heap < 8GB | Tuning ruim ou STW por outro motivo (safepoint) |
| Promotion failure | Survivors pequenos ou alocação massiva |
| Humongous allocations frequentes | Objetos > 50% region; tunar G1HeapRegionSize |

### 14.5 Heap behavior → Problema provável

| Forma do gráfico | Diagnóstico |
|------------------|-------------|
| Dente de serra estável | Saudável |
| Dente de serra com baseline subindo | Memory leak |
| Subida monotônica sem queda | Leak severo ou pré-OOM |
| Picos seguidos de Full GC sem alívio | Leak crítico |
| Eden frenético (sub-segundo cycles) | Pressão de alocação |
| Old crescendo, Eden estável | Promoção excessiva |
| Metaspace crescendo após cada deploy | Classloader leak |

### 14.6 Comandos úteis (referência rápida)

```bash
# PID da app
jps -lvm

# Thread dump
jcmd <pid> Thread.print
jstack -l <pid>           # com locks

# Heap dump
jcmd <pid> GC.heap_dump /tmp/heap.hprof
jmap -dump:live,format=b,file=/tmp/heap.hprof <pid>

# GC info
jcmd <pid> GC.heap_info
jstat -gc <pid> 1000      # a cada 1s
jstat -gcutil <pid> 1000

# Native memory tracking (se -XX:NativeMemoryTracking=summary)
jcmd <pid> VM.native_memory summary
jcmd <pid> VM.native_memory baseline   # marca baseline
jcmd <pid> VM.native_memory summary.diff

# JFR
jcmd <pid> JFR.start name=profiling settings=profile duration=60s filename=/tmp/rec.jfr
jcmd <pid> JFR.dump name=profiling filename=/tmp/rec.jfr
jcmd <pid> JFR.stop name=profiling

# Flags da JVM em runtime
jcmd <pid> VM.flags

# CPU por thread (Linux)
top -H -p <pid>
# converter nid hex (do thread dump) para decimal e cruzar
```

### 14.7 Checklist do troubleshooter sênior

Antes de iniciar:
- [ ] Tenho métricas históricas (baseline)?
- [ ] Sei quando começou o problema?
- [ ] Tenho acesso à JVM (JMX, exec, kubectl)?
- [ ] Tenho permissão para ações invasivas?

Durante:
- [ ] Capturei evidências antes de mitigar?
- [ ] Formulei hipótese testável?
- [ ] Confirmei com pelo menos 2 fontes de evidência?
- [ ] Estou olhando causa ou sintoma?

Depois:
- [ ] Fix aplicado e validado em produção?
- [ ] Documentei o postmortem?
- [ ] Adicionei alerta para detectar recorrência?
- [ ] Lições compartilhadas com o time?

---

## Conclusão

VisualVM é uma ferramenta de tremendo valor quando empunhada por quem entende **o que está sendo medido**. A maior parte do retorno não vem da ferramenta, mas do **modelo mental da JVM** que ela ilumina: heap, threads, GC, allocation, contention.

A regra final do especialista: **toda investigação de performance é uma investigação de hipóteses, não de chutes**. Métricas são evidências. Dumps são fotografias. Logs são narrativa. VisualVM é o microscópio. **Você** é o cientista.

Use este guia como referência operacional. Volte a ele em cada incidente. Refine seu modelo a cada postmortem. Compartilhe lições com seu time.

Boa caça aos bugs.

---

*Versão do documento: 1.0 — material interno de engenharia. Revisões e contribuições são bem-vindas via processo padrão de docs internos.*
