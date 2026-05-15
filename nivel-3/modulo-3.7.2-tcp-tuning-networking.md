# Módulo 3.7.2 — TCP Tuning e Networking para JVM

## 1. Motivação

Java developer típico trata a rede como uma caixa preta: abre socket, escreve, lê. Mas entre dois endpoints existe um stack de TCP com dezenas de parâmetros — buffers, timeouts, algoritmos de congestionamento, Nagle, TIME_WAIT — que afetam drasticamente latência e throughput.

Microsserviços Java em containers fazem dezenas de conexões simultâneas. Uma configuração errada de TCP (ex: Nagle habilitado com small writes, TIME_WAIT storm) pode causar latência adicional de 40ms por operação, tornando o P99 2-5× pior que o esperado.

---

## 2. Modelo Mental

```
STACK DE REDE JAVA → KERNEL:

  Java app:  write(buffer, 1KB) → Socket
  Java NIO:  → SocketChannel.write()
  JVM:       → JNI → sys_write() syscall
  Kernel:    → TCP stack
               ├── Nagle: aguarda ACK ou timeout antes de enviar pequenos segmentos?
               ├── Congestion control: cwnd, ssthresh
               ├── Send buffer (SO_SNDBUF)
               └── NIC queue
  
  Caminho de recebimento:
  NIC → hardware IRQ → softirq → sk_buff → TCP stack
       → Receive buffer (SO_RCVBUF) → read() syscall ← Java app

PROBLEMAS COMUNS:
  Nagle + delayed ACK: 40ms de latência em writes pequenos
  TIME_WAIT: esgotamento de portas em alta taxa de conexões curtas
  Buffer padrão: 87KB (Linux) → underutiliza 10GbE links
  TCP Retransmit: perda de pacote → 1+ RTT de latência extra
```

---

## 3. Mecânica Interna

### 3.1 Nagle vs TCP_NODELAY

```
Algoritmo de Nagle (padrão):
  - Se há dados pendentes de ACK: buffer pequenos writes
  - Enviar apenas quando: buffer cheio (MSS), ou ACK recebido, ou timeout

Problema Nagle + Delayed ACK (40ms):
  Server envia: Header (small packet, < MSS)
  Nagle: "tenho dados pendentes de ACK, aguardo"
  Client recebe header, envia Delayed ACK em 40ms (padrão Linux)
  Server recebe ACK, agora envia Body
  Resultado: 40ms de latência artificial por protocolo de request/response!

TCP_NODELAY: desabilita Nagle
  Cada write() é enviado imediatamente (sem buffering)
  Trade-off: mais pacotes pequenos (overhead), mas zero latência de Nagle

Java:
  // Socket tradicional
  socket.setTcpNoDelay(true);
  
  // NIO
  channel.setOption(StandardSocketOptions.TCP_NODELAY, true);
  
  // Netty
  .childOption(ChannelOption.TCP_NODELAY, true)

QUANDO USAR TCP_NODELAY:
  ✓ Protocolos request/response (HTTP, RPC, Redis)
  ✓ Latência crítica
  ✗ Bulk transfer (arquivo grande) — Nagle ajuda batching
  ✗ Streaming contínuo — dados nunca ficam pendentes
```

### 3.2 SO_RCVBUF e SO_SNDBUF

```
Buffers de socket: tamanho afeta throughput em links de alta latência

BDP (Bandwidth-Delay Product):
  BDP = bandwidth × RTT
  Para saturar um link: buffer ≥ BDP
  
  Exemplo: 10Gbps, RTT=20ms
  BDP = 10Gbps × 0.020s = 200 Mbits = 25MB
  Buffer padrão Linux (~87KB) << 25MB → throughput limitado a 87KB / 0.020s = 4.35MB/s
  (muito menos que os 1.25GB/s teóricos!)

Configuração:
  // Java (antes de connect/bind!)
  socket.setReceiveBufferSize(4 * 1024 * 1024);  // 4MB
  socket.setSendBufferSize(4 * 1024 * 1024);
  
  // Sistema Linux:
  sudo sysctl -w net.core.rmem_max=134217728      # max 128MB receive
  sudo sysctl -w net.core.wmem_max=134217728      # max 128MB send
  sudo sysctl -w net.ipv4.tcp_rmem="4096 87380 134217728"  # min/default/max
  sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 134217728"
  
  # Para autotuning (Linux padrão):
  sudo sysctl -w net.ipv4.tcp_moderate_rcvbuf=1  # kernel ajusta automaticamente
```

### 3.3 TIME_WAIT — O Storm Silencioso

```
TIME_WAIT: estado de socket após fechar conexão TCP (lado que envia FIN primeiro)
Duration: 2×MSL = 2 × 60s = 120 segundos (padrão)
Purpose: garantir que pacotes atrasados não confundam nova conexão no mesmo port

PROBLEMA: serviço que faz 1000 req/s com conexões curtas (REST calls)
  1000 conexões/s × 120 segundos = 120.000 sockets em TIME_WAIT!
  Porta local: 65535 - 1024 = 64511 portas disponíveis
  → Port exhaustion! Connection refused!

SOLUÇÕES:

1. SO_REUSEADDR (permite reusar porta em TIME_WAIT)
   socket.setReuseAddress(true);
   
2. tcp_tw_reuse (Linux kernel, reusa TIME_WAIT para novas conexões)
   sudo sysctl -w net.ipv4.tcp_tw_reuse=1  # safe para clientes
   
3. Conexões persistentes (HTTP/1.1 keep-alive, HTTP/2)
   → evita abrir/fechar conexão por request
   
4. Aumentar porta range
   sudo sysctl -w net.ipv4.ip_local_port_range="1024 65535"
   
5. HTTP/2 multiplexing
   → múltiplos requests na mesma conexão TCP → muito menos conexões
```

### 3.4 Keepalive e Timeout

```java
// TCP Keepalive: detecta conexões mortas
socket.setKeepAlive(true);  // habilita keepalive
// Mas parâmetros de keepalive são do sistema (kernel):
// net.ipv4.tcp_keepalive_time = 7200 (2h!) — muito tarde para detectar problemas
// net.ipv4.tcp_keepalive_intvl = 75
// net.ipv4.tcp_keepalive_probes = 9

// Para aplicações: implemente keepalive em nível de aplicação
// (ex: ping/pong em WebSocket, heartbeat em gRPC)
// Mais rápido e mais confiável que TCP keepalive

// Timeouts Java
socket.setSoTimeout(5000);           // read timeout: 5s
socket.connect(address, 3000);       // connect timeout: 3s

// Netty:
.childHandler(pipeline -> pipeline
    .addLast(new IdleStateHandler(30, 0, 0, TimeUnit.SECONDS))  // read idle: 30s
    .addLast(new HeartbeatHandler()));

// gRPC:
ManagedChannel channel = ManagedChannelBuilder
    .forTarget("service:443")
    .keepAliveTime(10, TimeUnit.SECONDS)
    .keepAliveTimeout(5, TimeUnit.SECONDS)
    .keepAliveWithoutCalls(true)
    .build();
```

### 3.5 Congestion Control

```bash
# Algoritmo de congestion control afeta throughput em links congestionados

# Ver algoritmo atual
sysctl net.ipv4.tcp_congestion_control
# → cubic (padrão Linux)

# Algoritmos disponíveis
sysctl net.ipv4.tcp_available_congestion_control
# → reno cubic bbr

# BBR (Bottleneck Bandwidth and RTT — Google, 2016)
# Melhor que cubic em links com perda de pacotes (wireless, WAN)
# Throughput 40-100% maior em links com ~1% perda
sudo modprobe tcp_bbr
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr

# Para latência ultra-baixa em datacenter:
# DCTCP (Data Center TCP) — Explicit Congestion Notification
sudo sysctl -w net.ipv4.tcp_ecn=1
sudo sysctl -w net.ipv4.tcp_congestion_control=dctcp
```

---

## 4. Observar

### 4.1 Ferramentas de Diagnóstico

```bash
# Estado das conexões TCP
ss -tnp  # todas as conexões TCP com processo
ss -tnp state time-wait  # apenas TIME_WAIT
ss -tnp state established | wc -l  # quantas established

# Estatísticas TCP detalhadas
ss -s  # sumário: total por estado
cat /proc/net/tcp  # raw: todas as conexões (hexadecimal)

# Retransmits e erros
netstat -s | grep -E "retransmit|error|timeout"
cat /proc/net/snmp | grep Tcp

# Latência de rede com hping3
hping3 -S -p 80 target-host --tcp-timestamp  # SYN latency
ping -c 100 target-host | tail -2  # RTT distribution

# Monitor de conexões em tempo real
watch -n1 'ss -tnp | awk "{print \$1}" | sort | uniq -c | sort -rn'
```

### 4.2 Wireshark/tcpdump para Nagle Detection

```bash
# Capturar tráfego para análise de Nagle
sudo tcpdump -i eth0 -w /tmp/capture.pcap 'port 8080' &
# Executar workload
kill %1

# Analisar no Wireshark:
# 1. Filtrar: tcp.port == 8080
# 2. Procurar por: pacotes pequenos seguidos de 40ms delay
# 3. Em Wireshark: Statistics → TCP Stream Graphs → Time Sequence

# Automaticamente: verificar TCP_NODELAY
sudo ss -tnio | grep -E "ESTAB|nodelay"
# nodelay aparece se TCP_NODELAY está habilitado
```

---

## 5. Medir

### 5.1 TCPTuningLab

```java
// TCPTuningLab.java
// Demonstra impacto de TCP_NODELAY e buffer sizing

import java.net.*;
import java.nio.*;
import java.nio.channels.*;
import java.io.*;

public class TCPTuningLab {
    
    static final int PORT = 18080;
    static final int REQUESTS = 10_000;
    static final byte[] SMALL_REQUEST = "PING".getBytes();
    static final byte[] SMALL_RESPONSE = "PONG".getBytes();
    
    public static void main(String[] args) throws Exception {
        System.out.println("=== TCP Tuning Lab ===\n");
        
        // Com Nagle (padrão)
        System.out.println("1. Com Nagle habilitado (padrão):");
        long nagleMs = benchmarkPingPong(false);
        System.out.printf("  %,d requests: %,dms (%.2f req/s)%n%n",
            REQUESTS, nagleMs, REQUESTS * 1000.0 / nagleMs);
        
        // Com TCP_NODELAY
        System.out.println("2. Com TCP_NODELAY:");
        long noDelayMs = benchmarkPingPong(true);
        System.out.printf("  %,d requests: %,dms (%.2f req/s)%n%n",
            REQUESTS, noDelayMs, REQUESTS * 1000.0 / noDelayMs);
        
        System.out.printf("Speedup TCP_NODELAY: %.1f×%n", (double)nagleMs / noDelayMs);
    }
    
    static long benchmarkPingPong(boolean noDelay) throws Exception {
        // Servidor simples
        Thread serverThread = Thread.ofPlatform().start(() -> {
            try (ServerSocket server = new ServerSocket(PORT)) {
                Socket conn = server.accept();
                conn.setTcpNoDelay(noDelay);
                InputStream in = conn.getInputStream();
                OutputStream out = conn.getOutputStream();
                byte[] buf = new byte[4];
                while (true) {
                    if (in.read(buf) < 0) break;
                    out.write(SMALL_RESPONSE);
                    out.flush();
                }
            } catch (Exception e) { /* server closed */ }
        });
        
        Thread.sleep(100); // aguarda servidor iniciar
        
        // Cliente
        long start = System.currentTimeMillis();
        try (Socket client = new Socket("localhost", PORT)) {
            client.setTcpNoDelay(noDelay);
            InputStream in = client.getInputStream();
            OutputStream out = client.getOutputStream();
            byte[] buf = new byte[4];
            
            for (int i = 0; i < REQUESTS; i++) {
                out.write(SMALL_REQUEST);
                out.flush();
                in.read(buf); // aguarda PONG
            }
        }
        long elapsed = System.currentTimeMillis() - start;
        
        serverThread.interrupt();
        return elapsed;
    }
}
```

---

## 6. Tuning

### 6.1 Checklist de Configuração para Produção

```bash
# /etc/sysctl.d/99-java-performance.conf

# === BUFFER SIZES ===
# Aumenta buffers para links de alta capacidade
net.core.rmem_max = 134217728        # 128MB max receive buffer
net.core.wmem_max = 134217728        # 128MB max send buffer
net.ipv4.tcp_rmem = 4096 87380 134217728  # min/default/max
net.ipv4.tcp_wmem = 4096 65536 134217728

# === TIME_WAIT ===
net.ipv4.tcp_tw_reuse = 1            # reusa TIME_WAIT para novas conexões (safe)
net.ipv4.ip_local_port_range = 1024 65535  # mais portas disponíveis

# === CONNECTIONS ===
net.core.somaxconn = 65535           # max queue de accept (padrão: 128!)
net.ipv4.tcp_max_syn_backlog = 65535 # max SYN em espera
net.core.netdev_max_backlog = 65536  # max pacotes em fila antes do softirq

# === KEEPALIVE ===
net.ipv4.tcp_keepalive_time = 60     # 60s (padrão: 7200s = 2h)
net.ipv4.tcp_keepalive_intvl = 10    # 10s entre probes
net.ipv4.tcp_keepalive_probes = 6    # 6 probes antes de desconectar

# Aplicar:
sudo sysctl --system
```

### 6.2 HTTP Client Java com Pool Otimizado

```java
// Java 11+ HttpClient — configuração para alto throughput
import java.net.http.*;
import java.time.*;

HttpClient httpClient = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(5))
    .executor(Executors.newVirtualThreadPerTaskExecutor())  // Virtual Threads para I/O
    .version(HttpClient.Version.HTTP_2)  // HTTP/2 multiplexing → menos conexões TCP
    // Keepalive configurado automaticamente para HTTP/2
    .build();

// Para alto volume de chamadas a mesmo serviço:
// HTTP/2 multiplexing significa: N requests → 1 TCP connection
// Elimina TIME_WAIT storm e connection overhead
```

---

## 7. Anti-Patterns

### 7.1 Abrir/Fechar Conexão por Request (REST sem Pool)

```java
// RUIM: nova conexão por request
for (String url : urls) {
    HttpURLConnection conn = (HttpURLConnection) new URL(url).openConnection();
    // handshake TCP: ~1ms
    // handshake TLS: ~5ms
    // request: ~1ms
    conn.disconnect(); // → TIME_WAIT!
}
// Com 1000 req/s: 1000 handshakes/s + TIME_WAIT storm

// BOM: connection pool / keep-alive
HttpClient client = HttpClient.newHttpClient(); // pools connections automaticamente
// Uma vez aberta a conexão TCP/TLS, reutiliza para múltiplos requests
```

### 7.2 Não Configurar Timeout de Socket

```java
// RUIM: sem timeout → thread pode bloquear indefinidamente
Socket socket = new Socket("remote-host", 80);
InputStream in = socket.getInputStream();
in.read(buffer);  // bloqueia para sempre se remote host travar!

// BOM: sempre configurar timeouts
Socket socket = new Socket();
socket.connect(new InetSocketAddress("remote-host", 80), 3000);  // 3s connect
socket.setSoTimeout(10_000);  // 10s read timeout
```

---

## 8. War Stories

### 8.1 O Cluster que Travava a Cada 40ms

**Contexto:** Cluster de microsserviços Java. Latência de chamadas internas: P50=2ms, P99=42ms. Padrão suspeito: P99 sempre próximo de 40ms.

**Diagnóstico com tcpdump:**
```
wireshark analysis:
  [0.000ms] client → server: HTTP request (256 bytes)
  [0.041ms] server → client: TCP ACK  ← DELAYED ACK de 40ms!
  [0.041ms] server → client: HTTP response (body)
  
  Total: 42ms (2ms de latência real + 40ms de Nagle+DelayedACK)
```

**Root cause:** `TCP_NODELAY=false` (padrão) em clientes HTTP Java + Delayed ACK padrão nos servidores.

**Fix:**
```java
// Em todos os clientes HTTP internos:
socket.setTcpNoDelay(true);
// Nota: não existe sysctl para ativar TCP_NODELAY globalmente —
// deve ser configurado por socket na aplicação (ou via Netty childOption).
```

**Resultado:** P99 caiu de 42ms para 2ms. Sem mudança de código de negócio.

---

## 9. Lab Prático

**Exercícios:**
1. Execute `TCPTuningLab` — qual o speedup de TCP_NODELAY em sua máquina?
2. Use `ss -tnp` para contar conexões TIME_WAIT após o benchmark
3. Verifique configuração atual de TCP buffers: `sysctl net.ipv4.tcp_rmem`
4. Calcule o BDP do seu link de rede e compare com o buffer atual
5. Use `netstat -s | grep retransmit` antes/depois de um benchmark intenso

---

## 10. Leitura Canônica

- **W. Richard Stevens — TCP/IP Illustrated Vol. 1** (fundação de TCP)
- **Brendan Gregg — Systems Performance, 2nd Edition** — capítulo de networking
- **Ilya Grigorik — High Performance Browser Networking** (cap. sobre TCP, grátis online)
- **Google BBR paper:** queue.acm.org/detail.cfm?id=3022184
- **Linux Networking documentation:** kernel.org/doc/html/latest/networking/

---

## 11. Auto-Avaliação

1. O que é o problema de Nagle + Delayed ACK e por que causa 40ms de latência?
2. O que é BDP e por que ele determina o tamanho necessário dos buffers TCP?
3. Por que TIME_WAIT pode causar "Connection refused" em serviços de alta carga?
4. Quando `TCP_NODELAY` prejudica (em vez de ajudar) o throughput?
5. Por que HTTP/2 reduz o problema de TIME_WAIT vs HTTP/1.1?

<details>
<summary>Gabarito</summary>

1. **Nagle**: quando o TCP tem dados aguardando ACK, aguarda antes de enviar novos segmentos pequenos (para evitar pacotes minúsculos). **Delayed ACK**: por padrão, o receptor não envia ACK imediatamente — aguarda 40ms (esperando ter dados para enviar junto). Quando o cliente envia uma requisição pequena (header HTTP de 200 bytes), o algoritmo de Nagle mantém o corpo aguardando o ACK. O servidor recebe o header, envia Delayed ACK em 40ms. O cliente recebe o ACK, agora envia o corpo. Resultado: 40ms artificiais por operação de request/response.

2. BDP (Bandwidth-Delay Product) = bandwidth × RTT. Representa a quantidade de dados "em voo" na rede em um dado instante. Para saturar um link (usar toda sua capacidade), os buffers TCP devem ser ≥ BDP. Com buffer menor que BDP, o emissor fica aguardando ACKs antes de enviar mais dados, deixando o link ocioso. Exemplo: link de 10Gbps com RTT de 50ms tem BDP de 62.5MB — o buffer padrão Linux de ~87KB seria 700× insuficiente.

3. TIME_WAIT é um estado que dura 120 segundos (2×MSL) após fechar uma conexão. Em serviços que abrem/fecham muitas conexões por segundo (ex: chamadas REST sem keep-alive a 1000 req/s), o número de sockets em TIME_WAIT pode exceder o limite de portas locais disponíveis (~64K). Quando todas as portas estão em uso (ocupadas por TIME_WAIT), novas tentativas de conectar falham com EADDRINUSE, que se manifesta como "Connection refused" do ponto de vista do cliente.

4. `TCP_NODELAY` desabilita Nagle, enviando cada write imediatamente. Para bulk transfers (enviando arquivo grande em chunks), Nagle ajuda batching: combina pequenos writes em segmentos maiores (próximos do MSS de ~1460 bytes), reduzindo overhead de headers e syscalls. Com TCP_NODELAY em bulk transfer, cada write gera um pacote imediato — mais overhead de headers TCP/IP por byte transmitido, mais syscalls, mais interrupções na NIC. Para streaming ou file transfer, Nagle habilitado pode ter melhor throughput.

5. HTTP/1.1 abre uma conexão TCP por request (ou série de requests em pipeline, mas limitado). Cada conexão fechada pelo lado do cliente fica em TIME_WAIT por 120 segundos. Com 1000 req/s, isso cria 120.000 conexões em TIME_WAIT. HTTP/2 multiplexa múltiplos requests na mesma conexão TCP — em teoria, apenas 1 conexão TCP para todo o tráfego com um servidor. Muito menos conexões TCP sendo abertas/fechadas → muito menos TIME_WAIT. Mesmo em prática (limitações de max_concurrent_streams), HTTP/2 resulta em ordens de magnitude menos conexões que HTTP/1.1 para o mesmo throughput.

</details>
