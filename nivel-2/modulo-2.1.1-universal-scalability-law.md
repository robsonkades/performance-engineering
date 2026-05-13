# Módulo 2.1.1 — Universal Scalability Law: Modelando Escalabilidade com Dados Reais

> **Pré-requisitos:** módulos 1.1.1 (Metodologia), 1.1.2 (Estatística), 1.1.3 (Little's Law)
> **Tempo estimado:** 5 horas
> **Pilar:** 1 — Fundamentos de Performance
> **Nível:** 2 — Practitioner

---

## 1. Contexto e Motivação

### O problema de justificar hardware sem um modelo

Um sistema de pagamentos processava 500 transações/segundo com 10 threads. A equipe de plataforma precisava justificar para o board um investimento de $2M em hardware para suportar 2.000 TPS durante o Black Friday. A pergunta óbvia: "Se dobrarmos os servidores, dobramos o throughput?"

A equipe rodou testes com 20, 40, 80 e 160 threads. Os resultados:

| Threads | TPS medido | TPS esperado (linear) | Eficiência |
|---------|-----------|----------------------|------------|
| 10      | 500       | 500                  | 100%       |
| 20      | 920       | 1.000                | 92%        |
| 40      | 1.580     | 2.000                | 79%        |
| 80      | 2.100     | 4.000                | 52%        |
| 160     | 1.900     | 8.000                | **24%**    |

Com 160 threads, o sistema ficou **mais lento** do que com 80. Dobrar os servidores custaria $2M e poderia *degradar* o sistema. Sem um modelo preditivo, é impossível saber onde está o pico de capacidade e por quê o sistema regride.

### Por que isso importa em produção

Toda decisão de escalonamento horizontal é uma aposta. Sem modelo, a aposta é cega:

- **Subescalonamento:** sistema colapsa no pico de carga (Black Friday, lançamento de produto)
- **Superescalonamento:** infraestrutura cara subutilizada — ou pior, ativa e degradando o sistema
- **Incapacidade de diagnosticar:** throughput estagna e ninguém sabe se o gargalo é serialização, coordenação, I/O ou algo else

**Universal Scalability Law (USL)**, desenvolvida por Neil Gunther nos anos 1990, resolve isso. Com apenas 5–8 pontos de medição de throughput, ela estima dois coeficientes físicos que descrevem todo o comportamento de escalabilidade do sistema — inclusive onde o throughput vai atingir pico e quanto vai regredir.

### Sintomas de que você precisa de USL

- Throughput para de crescer antes do previsto, sem causa óbvia
- Adicionar mais threads/pods/servidores piora a performance
- Equipe argumenta sobre "basta escalar horizontalmente" sem dados que confirmem
- Capacity planning baseado em "multiplicar os recursos atuais pelo fator de carga esperado"
- CPU em 40%, memória ok, latência estável — mas throughput estagnado

---

## 2. Fundamentos Conceituais

### 2.1 Escalabilidade — definição precisa

**Escalabilidade** é a capacidade de um sistema de aumentar seu throughput proporcionalmente ao aumento de recursos (threads, processos, nós). Escalabilidade **linear** significa que dobrar recursos dobra throughput — o ideal teórico que nenhum sistema real atinge.

**Throughput relativo (eficiência de escalabilidade):**
```
E(N) = X(N) / (N × X(1))

E(N) = 1.0: escalabilidade perfeita (linear)
E(N) > 1.0: super-linear (impossível em steady state — indica warming do cache)
E(N) < 1.0: sub-linear (sempre ocorre em sistemas reais)
E(N) decrescente com N crescente: regressão — adicionar recursos piora o sistema
```

### 2.2 A hierarquia de modelos de escalabilidade

**Escalabilidade linear (referência):** `X(N) = N × X(1)`. Impossível na prática.

**Lei de Amdahl (1967):** parte do trabalho é serial — não pode ser paralelizado. A fração serial `σ` limita o speedup máximo a `1/σ`, independente de quantos recursos você adicione.
```
X_Amdahl(N) = N / (1 + σ(N-1))
Speedup máximo (N → ∞) = 1/σ
```

**Universal Scalability Law (USL, 1993):** adiciona um segundo fator — **coerência** (custo de coordenação entre unidades paralelas). Com coerência suficiente, adicionar recursos *piora* o throughput (regressão).
```
X_USL(N) = N / (1 + σ(N-1) + κN(N-1))
```

A USL contém Amdahl como caso especial (κ = 0). Amdahl contém escalabilidade linear como caso especial (σ = 0).

### 2.3 Os dois coeficientes físicos

**σ (sigma) — Contenção / Serialização:**
- Representa a fração do trabalho que não pode ser paralelizada
- Mecanismos: locks exclusivos, filas de banco, seções críticas, I/O serial, GIL
- Efeito: throughput cresce sub-linearmente mas continua crescendo
- Analogia: um único caixa de banco que todos devem usar

**κ (kappa) — Coerência / Crosstalk:**
- Representa o custo de coordenação entre unidades paralelas
- Mecanismos: invalidação de cache L3 entre cores, protocolos de consenso distribuídos, gossip, sincronização de estado compartilhado
- Efeito: throughput atinge pico e regride — o sistema fica mais lento com mais recursos
- Analogia: cada caixa de banco deve verificar com todos os outros antes de qualquer transação

### 2.4 O ponto de capacidade máxima

O throughput máximo ocorre em N_max, após o qual adicionar recursos degrada o sistema:

```
N_max = sqrt((1 - σ) / κ)

Interpretação:
  σ = 0.05, κ = 0.01 → N_max = sqrt(0.95/0.01) = 9.7 threads/pods
  Operar com 20 threads: o sistema já está em regressão
  Operar com 10 threads: próximo do ótimo
  
  σ = 0.05, κ = 0.001 → N_max = sqrt(0.95/0.001) = 30.8 threads/pods
  Reduzir κ por 10× aumenta N_max por ~3.2× (raiz quadrada da redução)
```

---

## 3. Base Teórica

### 3.1 A fórmula USL — derivação intuitiva

Imagine N trabalhadores compartilhando um arquivo:

```
Sem coordenação (σ = 0, κ = 0):
  N trabalhadores, cada um 100% produtivo → X(N) = N × X(1) (linear)

Com serialização (σ > 0, κ = 0):
  Fração σ do tempo: trabalhador espera o arquivo exclusivo
  Fração (1-σ) do tempo: trabalho paralelo
  Throughput ≈ X(1) × N × (1-σ) / (1 + σ(N-1))
  = Amdahl's Law

Com coordenação adicional (κ > 0):
  Cada trabalhador verifica com todos os outros antes de agir
  N trabalhadores → N(N-1) verificações bilaterais
  Custo de verificação cresce como N² → termina dominando para N grande
  Throughput regride quando custo de verificação > ganho de paralelismo
```

### 3.2 A equação completa

$$X(N) = \frac{N}{1 + \sigma(N-1) + \kappa \cdot N \cdot (N-1)}$$

**Casos limite:**
```
κ = 0, σ = 0:  X(N) = N                        (linear perfeito)
κ = 0, σ > 0:  X(N) = N/(1+σ(N-1)) → 1/σ      (Amdahl)
κ > 0:         X(N) → 0 para N → ∞             (regressão garantida)
```

**Ponto de pico:**
```
dX/dN = 0 → N_max = sqrt((1-σ)/κ)
X_peak = X(1) × N_max / (1 + σ(N_max - 1) + κ·N_max·(N_max - 1))
```

### 3.3 Estimação de σ e κ — regressão polinomial

Dado conjunto de pares (N_i, X_i) medidos, σ e κ são estimados via mínimos quadrados não-linear.

**Linearização:** definindo `y = N / X_norm(N)` onde `X_norm = X/X(1)`:

```
y = N/X_norm = 1 + σ(N-1) + κN(N-1)
  = (1-σ) + (σ-κ)N + κN²

Isso é y = a + bN + cN² com:
  a = 1 - σ  → σ = 1 - a
  b = σ - κ  → κ = σ - b = (1-a) - b
  c = κ      (confirmação independente)
```

**Validação do ajuste:**

```python
residuals = X_norm - usl(N_vals, sigma, kappa)
r_squared = 1 - sum(r**2 for r in residuals) / sum((x - mean(X_norm))**2 for x in X_norm)

# R² < 0.95: ajuste ruim → dados com ruído ou modelo não se aplica
# c < 0: κ inválido → dados insuficientes na região regressiva
# a < 0: σ inválido → dados de warmup contaminando a medição
```

### 3.4 Exemplo numérico completo

Dados normalizados (X(1) = 500 TPS):

| N  | X_medido | X_norm | y = N/X_norm |
|----|----------|--------|--------------|
| 1  | 500      | 1.000  | 1.000        |
| 2  | 920      | 1.840  | 1.087        |
| 4  | 1.580    | 3.160  | 1.266        |
| 8  | 2.100    | 4.200  | 1.905        |
| 16 | 1.900    | 3.800  | 4.211        |

Regressão quadrática `y = a + bN + cN²`:
```
a ≈ 0.914  → σ = 1 - 0.914 = 0.086
b ≈ 0.021  → κ = (1 - 0.914) - 0.021 = 0.065
c ≈ 0.065  (confirma κ)

N_max = sqrt((1 - 0.086) / 0.065) = sqrt(14.06) ≈ 3.75 → pico em ~4 threads
X_peak = X(1) × usl(3.75, 0.086, 0.065) ≈ 500 × 3.2 = 1.600 TPS

Com 80 threads: X(80) = 80/(1 + 0.086×79 + 0.065×80×79) = 80/417 ≈ 0.19 × 500 = 96 TPS
                         (pior que com 1 thread!)
```

O κ de 0.065 é extremamente alto — indica coordenação quadrática severa (lock de contenção ou cache coherency muito intensa).

### 3.5 Relação com Little's Law

```
Little's Law: L = λ × W (usuários no sistema = throughput × tempo de resposta)
USL: X(N) = throughput sob N unidades de concorrência

Combinação:
  Região linear (N < N_max): X(N) cresce → com mesma fila L, W diminui
  Região de saturação (N = N_max): X é máximo → W é mínimo dado L
  Região regressiva (N > N_max): X(N) decresce → com mesma λ, L cresce (filas crescem)

O colapso de performance ocorre quando N > N_max:
  λ constante, X(N) decrescente → L = λ/X(N) cresce → fila infla → p99 explode
```

---

## 4. Funcionamento na JVM

### 4.1 Fontes de σ em aplicações Java

**`synchronized` e `ReentrantLock` em hot paths:**
```java
// Alto σ: lock global compartilhado por todos os threads
private static final Object LOCK = new Object();
private static long counter = 0;

public void increment() {
    synchronized (LOCK) {  // serializa todos os threads
        counter++;          // apenas 1 thread por vez → σ alto
    }
}

// Baixo σ: LongAdder usa cells por thread (N threads, N cells)
private static final LongAdder counter = new LongAdder();
public void increment() {
    counter.increment();  // cada thread tem sua cell → sem serialização
}
```

**Connection pool como gargalo serial:**
```
Pool com 10 conexões servindo 200 threads:
  10 conexões → somente 10 threads executando DB work simultaneamente
  190 threads esperando na fila do pool → σ efetivo ≈ 0.95!
  
  USL com pool subdimensionado:
    σ ≈ pool_size / thread_count
    κ ≈ lock_contention_no_pool
```

**GC Stop-the-World como serialização global:**
```
Durante GC STW: TODAS as threads param (σ = 1 por durante a pausa)
  G1GC com pausa de 100ms a cada 1s: σ_GC ≈ 0.1 (10% do tempo em STW)
  
  Impacto no USL:
    σ_efetivo = σ_código + σ_GC
    Se σ_GC = 0.1: mesmo código perfeitamente paralelo → speedup máximo = 10×
```

### 4.2 Fontes de κ em aplicações Java

**False sharing (cache line invalidation):**
```java
// κ alto: dois contadores na mesma cache line
class BadCounters {
    volatile long a = 0;  // offset 12
    volatile long b = 0;  // offset 20 — mesma cache line!
}
// Thread 0 escreve a → invalida linha em todos os cores → Thread 1 must reload
// Custo de coordenação: proporcional a N(N-1) pares de threads que escrevem
// → contribui para κ

// κ baixo: @Contended isola cada campo em sua cache line
class GoodCounters {
    @Contended volatile long a = 0;
    @Contended volatile long b = 0;
}
```

**Microserviços com estado compartilhado:**
```
N pods consultando Redis para feature flags a cada request:
  N pods × requests/s = N × λ queries ao Redis
  Redis tem throughput fixo de R queries/s
  
  Cada pod adicionado: aumenta carga no Redis shared state
  Custo de coordenação: cresce com N → contribui para κ
  
  Fix: cache local com TTL (Caffeine) → κ cai dramaticamente
       USL: κ_antes=0.01, κ_depois=0.0001 → N_max aumenta 10×
```

**JIT compilation durante warm-up:**
```
Durante os primeiros 60-120s:
  JIT compilando hot methods → overhead de CPU compartilhado
  Tier 1 → Tier 4: recompilações causam "jank" (latência irregular)
  Threads competindo por compilação de métodos → σ e κ artificialmente altos

Protocolo: descartar completamente dados dos primeiros 120s antes de coletar para USL
```

### 4.3 Medindo σ e κ via métricas JVM

```bash
# σ: medir tempo bloqueado em locks
jcmd <pid> Thread.print | grep "BLOCKED" | wc -l
# Se N threads e K estão BLOCKED: σ ≈ K/N

# κ: medir cache misses de L3 (hardware counter via async-profiler)
./asprof -e LLC-load-misses -d 30 <pid>
# Alto LLC-load-miss rate com N threads > 1 → suspeita de false sharing (κ)

# GC STW como σ:
java -Xlog:gc*:file=gc.log:time,uptime
grep "Pause" gc.log | awk '{sum += $NF} END {print "Total STW:", sum, "ms"}'
# STW total / elapsed time = σ_GC
```

---

## 5. Ferramentas e Instrumentação

### 5.1 Coleta de dados — protocolo correto

```bash
#!/bin/bash
# usl-collect.sh — coleta throughput por nível de concorrência

APP_URL="http://localhost:8080/api/endpoint"
OUTPUT="usl_data.csv"
echo "N,TPS" > $OUTPUT

for N in 1 2 4 8 16 32 64; do
    echo "=== Testando N=$N ==="

    # k6 com open-loop (arrival rate) — evita coordinated omission
    RESULT=$(k6 run \
        --env VUS=$N \
        --env RATE=$((N * 50)) \
        - << 'EOF'
import http from 'k6/http';
export const options = {
    scenarios: {
        test: {
            executor: 'constant-arrival-rate',
            rate: parseInt(__ENV.RATE),
            timeUnit: '1s',
            duration: '90s',     // 30s warmup + 60s medição
            preAllocatedVUs: parseInt(__ENV.VUS) * 2,
            maxVUs: parseInt(__ENV.VUS) * 4,
        },
    },
};
export default function() { http.get(__ENV.APP_URL); }
EOF
        2>&1 | grep "http_reqs" | tail -1 | awk '{print $2/90}')  # total / segundos

    # Usar apenas os últimos 60s (descartar primeiros 30s de warmup)
    # (refinamento: configurar k6 para separar fases)
    echo "$N,$RESULT" >> $OUTPUT
    sleep 10  # cooldown entre testes
done

echo "Dados coletados em $OUTPUT"
```

### 5.2 Ajuste USL — Python

```python
#!/usr/bin/env python3
# usl_fit.py

import csv
import numpy as np
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt

def load_data(filename):
    data = []
    with open(filename) as f:
        reader = csv.DictReader(f)
        for row in reader:
            data.append((int(row['N']), float(row['TPS'])))
    return data

def usl(N, sigma, kappa):
    return N / (1 + sigma * (N - 1) + kappa * N * (N - 1))

def fit_usl(data):
    N_vals = np.array([d[0] for d in data], dtype=float)
    X_vals = np.array([d[1] for d in data], dtype=float)
    X_norm = X_vals / X_vals[0]  # normalizar pelo baseline N=1

    popt, pcov = curve_fit(
        usl, N_vals, X_norm,
        p0=[0.1, 0.01],
        bounds=([0, 0], [1, 1])
    )
    sigma, kappa = popt
    std_errors = np.sqrt(np.diag(pcov))

    # R² para avaliar qualidade do ajuste
    residuals = X_norm - usl(N_vals, sigma, kappa)
    ss_res = np.sum(residuals ** 2)
    ss_tot = np.sum((X_norm - np.mean(X_norm)) ** 2)
    r_squared = 1 - (ss_res / ss_tot)

    return sigma, kappa, std_errors, r_squared, N_vals, X_vals, X_norm

def report(sigma, kappa, std_errors, r_squared, X_baseline):
    print(f"\n{'='*50}")
    print(f"USL FIT RESULTS")
    print(f"{'='*50}")
    print(f"σ (contenção)  = {sigma:.5f} ± {std_errors[0]:.5f}")
    print(f"κ (coerência)  = {kappa:.6f} ± {std_errors[1]:.6f}")
    print(f"R²             = {r_squared:.4f}")

    if r_squared < 0.95:
        print("⚠ AVISO: R² < 0.95 — ajuste ruim. Verifique qualidade dos dados.")

    if kappa > 0:
        N_max = np.sqrt((1 - sigma) / kappa)
        X_peak = usl(N_max, sigma, kappa) * X_baseline
        print(f"\nN_max          = {N_max:.1f} unidades")
        print(f"X_peak         = {X_peak:,.0f} TPS (throughput máximo)")
        print(f"Speedup máximo = {usl(N_max, sigma, kappa):.2f}×")

        if sigma < 0.05 and kappa < 0.005:
            print("\n✓ Sistema bem projetado — escala bem")
        elif sigma > 0.1:
            print("\n⚠ σ alto: gargalo de serialização → investigar locks e I/O serial")
        elif kappa > 0.01:
            print("\n⚠ κ alto: gargalo de coordenação → investigar false sharing e estado compartilhado")
        elif sigma > 0.1 and kappa > 0.01:
            print("\n✗ Ambos altos: redesign arquitetural necessário")
    else:
        max_speedup = 1 / sigma if sigma > 0 else float('inf')
        print(f"\nκ ≈ 0: modelo Amdahl (sem regressão)")
        print(f"Speedup máximo = {max_speedup:.1f}× (limitado por σ)")

def plot(sigma, kappa, N_vals, X_vals, X_norm):
    N_range = np.linspace(1, max(N_vals) * 1.5, 300)
    X_fitted = usl(N_range, sigma, kappa) * X_vals[0]
    N_max = np.sqrt((1 - sigma) / kappa) if kappa > 0 else None

    plt.figure(figsize=(10, 6))
    plt.plot(N_vals, X_vals, 'o', markersize=8, label='Medido')
    plt.plot(N_range, X_fitted, '-', label=f'USL (σ={sigma:.3f}, κ={kappa:.4f})')
    if N_max:
        plt.axvline(N_max, color='red', linestyle='--', alpha=0.7,
                    label=f'N_max = {N_max:.1f}')
    plt.xlabel('Concorrência N (threads/pods)')
    plt.ylabel('Throughput (TPS)')
    plt.title('Universal Scalability Law — Ajuste')
    plt.legend()
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig('usl_plot.png', dpi=150)
    print("\nGráfico salvo em usl_plot.png")

if __name__ == '__main__':
    data = load_data('usl_data.csv')
    sigma, kappa, std_errors, r_squared, N_vals, X_vals, X_norm = fit_usl(data)
    report(sigma, kappa, std_errors, r_squared, X_vals[0])
    plot(sigma, kappa, N_vals, X_vals, X_norm)
```

### 5.3 Ajuste alternativo — R (para análise estatística)

```r
# Instalar: install.packages("usl")
library(usl)

data <- data.frame(
  load = c(1, 2, 4, 8, 16, 32),
  throughput = c(500, 920, 1580, 2100, 1900, 1200)
)

model <- usl(throughput ~ load, data)
summary(model)
# Saída: sigma, kappa, N_max, R²

plot(model, main = "USL Fit")
scalability(model, c(64, 128))  # projetar para N=64 e N=128
```

### 5.4 Overhead das ferramentas

| Ferramenta | Overhead | Uso |
|------------|----------|-----|
| k6 (coletor) | Mínimo (máquina separada) | Coleta de dados |
| scipy.optimize | Zero (análise offline) | Ajuste e projeção |
| perf stat (coleta CPU) | < 1% | Diagnóstico de σ/κ |
| async-profiler (cache misses) | 1–3% | Diagnóstico de κ |

---

## 6. Metodologia Prática

### 6.1 Protocolo completo de análise USL

```
Fase 1 — Definir o escopo de medição (30 min):
  1. Identificar a "unidade de N": thread, pod, processo, ou conexão?
  2. Identificar a métrica de throughput: TPS, RPS, operações/s
  3. Definir o range de N: de 1 até pelo menos 2× o N_max estimado
  4. Confirmar ambiente controlado: máquina dedicada, CPU pinning se possível

Fase 2 — Coletar dados (2–4 horas):
  Para cada N em {1, 2, 4, 8, 16, 32, 64, ...}:
    1. Iniciar aplicação com N configurado
    2. Warmup: 60–120s com carga moderada (descartar)
    3. Coleta: 60s de carga open-loop, registrar throughput médio
    4. Cooldown: 10–30s antes do próximo N
  Mínimo 6 pontos de dados, ideal 8–10
  Incluir pontos na região regressiva (além do pico)

Fase 3 — Ajustar e validar (30 min):
  1. Normalizar: X_norm = X(N) / X(1)
  2. Ajustar: curve_fit(usl, N_vals, X_norm)
  3. Verificar R² > 0.95 (qualidade do ajuste)
  4. Verificar σ, κ ≥ 0 (parâmetros físicos válidos)
  5. Plotar: dados medidos vs. curva ajustada

Fase 4 — Interpretar e agir (30 min):
  1. Calcular N_max e X_peak
  2. Diagnosticar por tabela σ/κ (ver seção 6.2)
  3. Projetar para N_target desejado
  4. Identificar ação de maior impacto (reduzir σ vs. κ)
```

### 6.2 Tabela de diagnóstico por coeficiente

| σ | κ | Diagnóstico | Ação imediata | Ação estratégica |
|---|---|-------------|---------------|-----------------|
| < 0.05 | < 0.005 | Bem projetado | Continuar escalando | Monitorar κ conforme N cresce |
| > 0.10 | < 0.005 | Serialização dominante | Identificar o lock/I/O serial | Lock striping, lock-free, async I/O |
| < 0.05 | > 0.010 | Coordenação dominante | Reduzir estado compartilhado | Share-nothing, sharding, cache local |
| > 0.10 | > 0.010 | Ambos — sistêmico | Parar escalonamento horizontal | Redesign arquitetural |

**Mapeamento σ → mecanismo Java:**
- `synchronized` em hot path: `σ ≈ lock_hold_time / total_time`
- Connection pool subdimensionado: `σ ≈ (N_threads - pool_size) / N_threads`
- I/O bloqueante em thread único: `σ ≈ io_time / total_time`
- GC STW: `σ_GC ≈ total_pause_ms / elapsed_ms`

**Mapeamento κ → mecanismo Java:**
- False sharing em cache lines: `κ ∝ 1 / (N_cores × L3_bandwidth)`
- Estado compartilhado em Redis/DB: `κ ∝ latência_redis / throughput`
- Gossip/heartbeat protocols: `κ ∝ gossip_overhead / N`

---

## 7. Hands-on / Laboratório

### Cenário

Medir, ajustar e interpretar a USL de uma aplicação Java com diferentes graus de contenção e coerência. Comparar três implementações de contador concorrente e verificar que os coeficientes refletem os mecanismos físicos.

### ❌ Implementação com alto σ e κ (synchronized global)

```java
package com.example.usl;

import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

// Implementação 1: lock global — alto σ (serialização) e algum κ (cache invalidation do monitor)
public class ContentiousCounter {
    private static final Object LOCK = new Object();
    private static long counter = 0;

    public static void increment() {
        synchronized (LOCK) {
            // Todos os N threads serializam aqui
            // σ ≈ tempo_em_lock / tempo_total
            // Com N threads: tempo de espera ≈ (N-1) × hold_time → σ cresce com N
            counter++;
        }
    }

    public static long getCount() {
        synchronized (LOCK) { return counter; }
    }
}

// Benchmark de throughput por N:
public class USLBenchmark {
    public static long measureThroughput(int N, int opsPerThread, Runnable op)
            throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(N);
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(N);

        for (int t = 0; t < N; t++) {
            pool.submit(() -> {
                try {
                    start.await();
                    for (int i = 0; i < opsPerThread; i++) op.run();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    done.countDown();
                }
            });
        }

        long startNs = System.nanoTime();
        start.countDown();
        done.await();
        long elapsed = System.nanoTime() - startNs;

        pool.shutdown();
        return (long)((double)(N * opsPerThread) / (elapsed / 1e9));
    }
}
```

**Resultado esperado (synchronized global):**
```
N=1:   ~120M ops/s
N=2:   ~80M ops/s  ← já regressivo!
N=4:   ~40M ops/s
N=8:   ~25M ops/s
N=16:  ~15M ops/s  ← 8× menos que N=1 com 16× mais threads

USL fit: σ ≈ 0.40–0.60, κ ≈ 0.05–0.15, N_max ≈ 1–2
```

### ✅ Implementação com baixo σ e κ mínimo (LongAdder)

```java
package com.example.usl;

// Implementação 2: LongAdder — baixíssimo σ (cada thread tem sua cell)
//                              e κ mínimo (não há invalidação de linha compartilhada)
public class LowContentionCounter {
    // LongAdder: internamente usa @Contended Cell[] — uma cell por thread
    // Sem lock, sem estado compartilhado hot: σ ≈ 0, κ ≈ 0
    private static final LongAdder counter = new LongAdder();

    public static void increment() {
        // Cada thread escreve em sua própria cell (não compartilhada)
        // Sem falsa partilha, sem CAS contention
        counter.increment();
    }

    public static long getCount() {
        return counter.sum();  // varre todas as cells — apenas para leitura
    }
}

// Implementação 3: AtomicLong — baixo σ mas κ moderado (CAS contention)
public class AtomicCounter {
    private static final AtomicLong counter = new AtomicLong(0);

    public static void increment() {
        // CAS: sem lock, mas com retries quando contention alta
        // σ ≈ baixo (não há serialização estrita)
        // κ ≈ moderado (CAS retries crescem com N — custo de coerência)
        counter.incrementAndGet();
    }
}
```

### Script de coleta e análise

```bash
#!/bin/bash
# run_usl_lab.sh

javac -cp . com/example/usl/*.java

echo "=== Testando ContentiousCounter (synchronized) ==="
echo "N,TPS" > contention_data.csv
for N in 1 2 4 8 16 32; do
    # 3 rodadas, pegar mediana
    r1=$(java -server -Xms512m -Xmx512m com.example.usl.Main $N synchronized 2>/dev/null)
    r2=$(java -server -Xms512m -Xmx512m com.example.usl.Main $N synchronized 2>/dev/null)
    r3=$(java -server -Xms512m -Xmx512m com.example.usl.Main $N synchronized 2>/dev/null)
    median=$(echo -e "$r1\n$r2\n$r3" | sort -n | sed -n '2p')
    echo "$N,$median" >> contention_data.csv
    echo "N=$N: $median TPS"
done

echo ""
echo "=== Testando LongAdder ==="
echo "N,TPS" > adder_data.csv
for N in 1 2 4 8 16 32 64; do
    r1=$(java -server -Xms512m -Xmx512m com.example.usl.Main $N adder 2>/dev/null)
    r2=$(java -server -Xms512m -Xmx512m com.example.usl.Main $N adder 2>/dev/null)
    r3=$(java -server -Xms512m -Xmx512m com.example.usl.Main $N adder 2>/dev/null)
    median=$(echo -e "$r1\n$r2\n$r3" | sort -n | sed -n '2p')
    echo "$N,$median" >> adder_data.csv
    echo "N=$N: $median TPS"
done

echo ""
echo "=== Ajustando USL ==="
python3 usl_fit.py contention_data.csv
python3 usl_fit.py adder_data.csv
```

### Análise comparativa esperada

| Implementação | σ esperado | κ esperado | N_max esperado | Diagnóstico |
|---------------|-----------|-----------|----------------|-------------|
| `synchronized` global | 0.40–0.60 | 0.05–0.15 | 1–2 | Serialização extrema |
| `AtomicLong` | 0.05–0.15 | 0.001–0.01 | 10–30 | CAS contention moderada |
| `LongAdder` | < 0.02 | < 0.001 | > 100 | Quase linear |

---

## 8. Casos Reais

### Caso 1: Connection pool que piorava com mais conexões

**Problema:** Aplicação Spring Boot com HikariCP. Equipe aumentou `maximumPoolSize` de 10 para 50 acreditando que mais conexões = mais throughput. O p99 aumentou 3×.

**Sintomas:**
```
N (pool size) | TPS
10            | 1.200
20            | 1.950
30            | 2.300
40            | 2.100  ← pico
50            | 1.600  ← regressão
```

**Diagnóstico:**
```python
# Ajuste USL nos dados:
data = [(10,1200), (20,1950), (30,2300), (40,2100), (50,1600)]
# Resultado: σ = 0.12, κ = 0.008, N_max ≈ 34

# κ = 0.008 indica coordenação significativa
# Diagnóstico: cada conexão adicional aumenta lock contention no PostgreSQL
```

**Root cause:** Tabela de auditoria com `SELECT ... FOR UPDATE` em hot path. Com 50 conexões ativas, a probabilidade de deadlock entre transações aumentava quadraticamente. Cada deadlock forçava retry, aumentando a carga total — custo de coordenação κ claro.

**Solução:**
```sql
-- Substituir SELECT FOR UPDATE por optimistic locking com versão:
ALTER TABLE audit_log ADD COLUMN version BIGINT DEFAULT 0;

-- Java: @Version em JPA → sem FOR UPDATE, sem lock no banco
@Entity
public class AuditEntry {
    @Version Long version;  // Hibernate trata optimistic locking
}
```

**Impacto:** Após migração para optimistic locking: κ caiu de 0.008 para 0.0002. N_max subiu de 34 para > 200. Pool de 35 conexões passou a suportar 4.800 TPS vs. 2.300 TPS anterior.

---

### Caso 2: USL revelando gargalo invisível no monitoramento

**Problema:** Equipe adicionou 48 pods ao longo de 2 meses. CPU em 40%, latência estável. Mas throughput havia estagnado em 800 RPS total.

**Sintomas:**
- Dashboards normais: CPU 40%, p99 < 200ms, error rate 0%
- Mas: throughput não crescia com mais pods (adicionaram 48 → 800 RPS, mesmos 800 RPS com 32 pods)

**Diagnóstico:**
```python
# Dados históricos extraídos do Datadog:
data = [(8,200), (16,390), (24,560), (32,720), (40,790), (48,800)]
# σ = 0.03, κ = 0.002, N_max ≈ 22 pods

# Sistema operando em N=48, muito além de N_max=22
# Throughput com 48 < throughput com 22 — desperdiçando 26 pods
```

**Root cause:** Cada pod consultava um serviço de feature flags a cada request. Com 48 pods a 800 RPS: 38.400 queries/s ao serviço de flags — além de sua capacidade de ~35.000 queries/s. O serviço de flags tinha queue growing → latência crescia → degradava todos os pods → κ alto.

**Solução:**
```java
// Cache local de feature flags com TTL = 5s (95% hit rate):
private final Cache<String, Boolean> flagCache = Caffeine.newBuilder()
    .maximumSize(1_000)
    .expireAfterWrite(Duration.ofSeconds(5))
    .build();

public boolean isEnabled(String flagKey) {
    return flagCache.get(flagKey, k -> featureFlagClient.check(k));
}
// Cada pod agora consulta o serviço ~12× por segundo (1 miss/5s × 60 flags)
// ao invés de 800× por segundo (a cada request)
```

**Impacto:** κ caiu de 0.002 para 0.00002. N_max passou para > 200 pods. Throughput com 48 pods: 48 × 100 = 4.800 RPS (vs. 800 RPS antes).

---

## 9. Anti-patterns

### Anti-pattern 1: Coletar dados apenas no range linear e extrapolar

```
RUIM: coletar N = 1, 2, 4 apenas (todos no range linear onde throughput cresce)
      ajustar USL, projetar que sistema vai escalar bem até N = 128

Por quê é ruim:
  Se κ é não-trivial mas não há pontos na região regressiva,
  o ajuste estima κ ≈ 0 (sem dados que contradigam essa hipótese)
  A projeção para N=128 será otimista por ordens de grandeza

  Exemplo: κ_real = 0.005, N_max_real = 14
           Sem pontos além de N=4, o ajuste pode estimar κ ≈ 0
           Projeção para N=128: X(128) = 50× X(1) ← absurdo
           Realidade: X(128) = 0.8× X(1) ← pior que 1 thread

CORRETO: sempre coletar pontos na região regressiva
         Ir até pelo menos 2× o N_max suspeito
```

### Anti-pattern 2: Confundir σ com κ no diagnóstico

```
σ alto → adicionar parallelismo ajuda MAS com retorno decrescente
         Ainda faz sentido escalar, mas com rendimento menor
         Ação: quebrar o gargalo serial

κ alto → adicionar parallelismo PIORA o sistema
         Escalonamento horizontal é contra-produtivo
         Ação: eliminar estado compartilhado, não adicionar pods

São patologias opostas. Diagnosticar σ como κ leva a:
  "Vamos adicionar mais pods" → sistema fica pior → pânico
  
Diagnosticar κ como σ leva a:
  "Vamos otimizar o código serial" → melhora marginal, κ continua degradando
```

### Anti-pattern 3: Usar dados coletados com closed-loop

```
RUIM: coletar dados com JMeter Thread Group padrão (closed-loop)
  Quando sistema fica lento em N alto, VUs esperam → taxa cai automaticamente
  O sistema parece "escalar linearmente" até N alto
  Porque o gerador de carga alivia a pressão junto com o sistema!
  
  Resultado: σ ≈ 0, κ ≈ 0 aparentemente — linha reta
             Mas em produção com carga real (open-loop): colapsa

CORRETO: usar open-loop (k6 arrival-rate, Gatling constantUsersPerSec, wrk2)
         Mede o throughput que o sistema REALMENTE consegue sob carga fixa
```

### Anti-pattern 4: Negligenciar warm-up JIT

```java
// RUIM: medir throughput desde o primeiro segundo
long start = System.nanoTime();
for (int i = 0; i < N_OPS; i++) operation();  // primeiros ops com JIT em tier 1
long elapsed = System.nanoTime() - start;
// Throughput medido inclui interpretação lenta → σ e κ artificialmente altos

// CORRETO: warm-up separado da medição
// Fase 1: warmup (descartado)
for (int i = 0; i < WARMUP_OPS; i++) operation();
Thread.sleep(5000);  // deixar JIT compilar

// Fase 2: medição real
long start = System.nanoTime();
for (int i = 0; i < MEASURE_OPS; i++) operation();
// Agora JIT compilou os hot methods → medição representativa de produção
```

### Anti-pattern 5: Aplicar USL sem verificar homogeneidade

```
USL assume que todas as N unidades são homogêneas e têm o mesmo custo de
coordenação entre si. Violações comuns:

- Pods em máquinas de diferentes gerações (diferente throughput base)
- Cores NUMA com acesso não-uniforme à memória (κ varia por par de cores)
- Kubernetes pods com CPU throttling em horários diferentes
- JVM com warm-up diferente por instância (algumas mais rápidas que outras)

Sintoma: R² baixo (< 0.90) no ajuste USL
Diagnóstico: plotar dados — se curva tem múltiplos "degraus", há heterogeneidade

Mitigação: segmentar análise por tier homogêneo
           ou usar hardware idêntico e fixar clock de CPU
```

---

## 10. Checklist Operacional

**Antes de iniciar a coleta:**
- [ ] Ambiente controlado: máquina dedicada ao benchmark, sem workloads concorrentes
- [ ] CPU governor fixado em "performance" (`cpupower frequency-set -g performance`)
- [ ] JVM com warmup de ≥ 120s antes de qualquer medição (JIT tier 4)
- [ ] Load generator em máquina separada (não competindo por CPU com a app)
- [ ] Usar open-loop (k6 arrival-rate, Gatling, wrk2) — não closed-loop (JMeter padrão)
- [ ] Range de N definido: de 1 até pelo menos 2× o N_max estimado

**Durante a coleta:**
- [ ] Descartar primeiros 60–120s de cada teste (warmup JVM e OS)
- [ ] Coletar pelo menos 60s de dados estáveis por ponto N
- [ ] 10–30s de cooldown entre testes (deixar memória e conexões estabilizarem)
- [ ] Pelo menos 3 repetições por N (usar mediana, descartar outliers)
- [ ] Registrar: CPU, GC pauses, connection pool utilization para diagnóstico paralelo

**Após ajustar o modelo:**
- [ ] Verificar R² > 0.95 (ajuste de qualidade)
- [ ] Verificar σ ≥ 0 e κ ≥ 0 (parâmetros fisicamente válidos)
- [ ] Plotar curva USL vs. dados medidos — verificar visualmente
- [ ] Calcular N_max e verificar que há pontos medidos além de N_max
- [ ] Documentar: σ, κ, N_max, X_peak, R², e interpretação dos coeficientes

**Ao usar USL para capacity planning:**
- [ ] Nunca extrapolar mais de 2× o N máximo medido sem novos dados
- [ ] Re-ajustar após qualquer mudança arquitetural (σ e κ mudam com a arquitetura)
- [ ] Comparar projeção USL com medição real no ambiente de staging antes de produção
- [ ] Documentar qual gargalo limita o N_max atual para priorizar otimização

---

## 11. Deep Dive (Nível Expert)

### 11.1 USL para sistemas distribuídos com múltiplos recursos

Em sistemas reais, há múltiplos recursos que podem ser o gargalo (app server, DB, cache, network). A USL captura o comportamento **emergente** da combinação, mas não identifica diretamente qual recurso limita:

```
Análise de múltiplos recursos:
  1. Medir USL do sistema completo → obter σ_total, κ_total
  2. Medir USL da aplicação isolada (sem DB real, com mock) → σ_app, κ_app
  3. Medir USL do banco isolado → σ_db, κ_db
  
  Se σ_total >> σ_app: gargalo está no banco ou na interface app-DB
  Se κ_total >> κ_app + κ_db: gargalo está na coordenação entre app e DB
  
  Decomposição de σ:
    σ_total ≈ σ_app + σ_db + σ_network + σ_pool
    (para recursos em série, os σ se somam)
```

### 11.2 Estabilidade numérica do ajuste

```python
# O ajuste USL pode ser instável quando:
# 1. Poucos pontos de dados (< 5)
# 2. Dados apenas no range linear (κ não é observável)
# 3. Ruído excessivo nos dados

# Verificação de estabilidade via bootstrap:
from scipy.optimize import curve_fit
import numpy as np

def bootstrap_usl(N_vals, X_norm, n_bootstrap=1000):
    """Estima incerteza via bootstrap resampling"""
    sigmas, kappas = [], []
    for _ in range(n_bootstrap):
        # Resample com replacement
        idx = np.random.choice(len(N_vals), len(N_vals), replace=True)
        N_boot, X_boot = N_vals[idx], X_norm[idx]
        try:
            popt, _ = curve_fit(usl, N_boot, X_boot, p0=[0.1, 0.01],
                                bounds=([0,0],[1,1]))
            sigmas.append(popt[0])
            kappas.append(popt[1])
        except RuntimeError:
            pass  # ajuste falhou — dado inválido ignorado
    
    return {
        'sigma': (np.percentile(sigmas, 2.5), np.percentile(sigmas, 97.5)),
        'kappa': (np.percentile(kappas, 2.5), np.percentile(kappas, 97.5)),
    }

# Interpretar: IC 95% largo → alta incerteza → coletar mais dados
# IC 95% estreito → ajuste estável → projeções confiáveis
```

### 11.3 USL e Lei de Amdahl na JVM — relação com JIT

```
JIT compilation introduz um σ_JIT que decai com o tempo:

  t=0s:     código interpretado → σ alto (JIT ainda compilando)
  t=30s:    métodos hot compilados com C1 → σ moderado
  t=120s:   métodos hot compilados com C2 → σ mínimo (estado estável)

  Se coletar dados antes de t=120s:
    σ_medido = σ_real + σ_JIT (inflado)
    κ_medido pode ser inflado (mais contenção quando JIT está ativo)
  
  Protocolo: warmup mínimo de 120s por ponto de medição
             Verificar: JIT activity via -XX:+PrintCompilation cessou?
             Alternativa: JFR para ver se compilações ainda estão acontecendo
```

### 11.4 USL aplicada a bancos de dados — N como conexões

```python
# Caso PostgreSQL: N = número de conexões simultâneas
# Cada conexão usa 1 backend process no servidor DB
# κ vem de: shared buffer contention, WAL write contention, lock table

# Dados reais de PostgreSQL com OLTP workload:
db_data = [
    (1, 100),   # 1 conexão → 100 TPS
    (5, 450),
    (10, 820),
    (20, 1300),
    (40, 1600),
    (80, 1200),  # regressão: κ alto para PostgreSQL com WAL contention
    (160, 700),
]

# Fit típico de PostgreSQL: σ ≈ 0.02–0.05, κ ≈ 0.001–0.005
# N_max ≈ 20–60 conexões para servidores de 8–16 cores

# Implicação: pool de 200 conexões em PostgreSQL de 16 cores é destrutivo
# N_max ≈ sqrt(0.97/0.002) ≈ 22 conexões → 200 conexões = 10× além do ótimo
```

### 11.5 Comparação A/B com USL — validação de otimizações

```python
def compare_implementations(data_before, data_after):
    """
    Compara duas implementações via USL
    Retorna: melhora de N_max e X_peak
    """
    def fit(data):
        N_vals = np.array([d[0] for d in data], dtype=float)
        X_vals = np.array([d[1] for d in data], dtype=float)
        X_norm = X_vals / X_vals[0]
        popt, _ = curve_fit(usl, N_vals, X_norm, p0=[0.1, 0.01],
                            bounds=([0,0],[1,1]))
        sigma, kappa = popt
        N_max = np.sqrt((1-sigma)/kappa) if kappa > 0 else float('inf')
        X_peak = usl(N_max, sigma, kappa) * X_vals[0]
        return sigma, kappa, N_max, X_peak

    s_b, k_b, n_b, xp_b = fit(data_before)
    s_a, k_a, n_a, xp_a = fit(data_after)

    print(f"{'Metric':<15} {'Before':>10} {'After':>10} {'Change':>10}")
    print("-" * 47)
    print(f"{'σ':<15} {s_b:>10.4f} {s_a:>10.4f} {(s_a-s_b)/s_b*100:>+9.1f}%")
    print(f"{'κ':<15} {k_b:>10.5f} {k_a:>10.5f} {(k_a-k_b)/k_b*100:>+9.1f}%")
    print(f"{'N_max':<15} {n_b:>10.1f} {n_a:>10.1f} {(n_a-n_b)/n_b*100:>+9.1f}%")
    print(f"{'X_peak (TPS)':<15} {xp_b:>10.0f} {xp_a:>10.0f} {(xp_a-xp_b)/xp_b*100:>+9.1f}%")
```

---

## 12. Exercícios

### Básico

**1.** Um sistema tem σ = 0.05 e κ = 0.008. Calcule: (a) N_max, (b) o throughput relativo X_norm(N_max), (c) o throughput relativo X_norm(2 × N_max). Por que operar com 2 × N_max é pior que operar com N_max/2?

**2.** Sistema A tem σ = 0.20, κ = 0. Sistema B tem σ = 0.01, κ = 0.02. Para cada sistema: (a) identifique o gargalo dominante, (b) o que acontece com throughput para N muito grande, (c) que ação de engenharia teria maior impacto?

**3.** Explique em termos concretos de Java por que κ cresce com N², enquanto σ cresce com N. Use um exemplo de false sharing para κ e um exemplo de lock global para σ.

**4.** Um engenheiro argumenta: "CPU está em 40%, não há saturação, podemos adicionar mais load." Por que esse argumento pode estar errado mesmo se a USL mostrar N_max já atingido?

---

### Intermediário

**5.** Dado o seguinte conjunto de dados de throughput, ajuste manualmente a USL via regressão polinomial (sem scipy):

| N | TPS |
|---|-----|
| 1 | 200 |
| 2 | 370 |
| 4 | 620 |
| 8 | 840 |
| 16 | 780 |

Mostre: (a) a tabela com colunas N, X_norm, y=N/X_norm, N², (b) os coeficientes a, b, c da regressão quadrática, (c) σ, κ calculados de a, b, c, (d) N_max calculado.

**6.** Implemente o benchmark Java da seção de Hands-on para as 3 implementações (synchronized, AtomicLong, LongAdder) e use o script Python para ajustar a USL. Compare os coeficientes obtidos com os valores esperados da tabela da seção 7. O que o experimento revela sobre o custo relativo de cada mecanismo de sincronização?

**7.** Um sistema de microserviços tem 24 pods com σ = 0.04, κ = 0.003. O time quer escalar para 48 pods para o Black Friday. Calcule: (a) N_max atual, (b) throughput com 24 pods vs 48 pods, (c) recomendação com justificativa. Se você precisasse atingir 2× o throughput atual com os mesmos σ e κ, qual seria a estratégia?

**8.** Usando os dados históricos de um sistema real, você ajustou a USL com R² = 0.72. Liste 4 causas possíveis para um R² tão baixo e para cada uma, descreva como você verificaria a hipótese e como a corrigiria na coleta de dados.

---

### Avançado

**9.** Implemente um sistema de capacity planning automatizado em Python que: (a) lê dados de throughput de um CSV, (b) ajusta a USL com estimativa de incerteza via bootstrap (1000 amostras), (c) calcula IC 95% para σ, κ, N_max e X_peak, (d) projeta throughput para N_target fornecido pelo usuário com IC 95%, (e) gera relatório com diagnóstico automático baseado na tabela σ/κ.

**10.** Um serviço tem dois recursos em série: aplicação (σ_app=0.02, κ_app=0.001) e banco de dados (σ_db=0.08, κ_db=0.003). O sistema inteiro mede σ_total=0.10, κ_total=0.004. Explique matematicamente por que σ_total ≈ σ_app + σ_db, mas κ_total não é simplesmente κ_app + κ_db. O que determina a composição de κ em recursos em série vs. em paralelo?

**11.** Projete um experimento de USL para um sistema Kubernetes com 3 serviços em cadeia (API Gateway → Order Service → Payment Service). O objetivo é identificar qual serviço tem o κ dominante sem modificar o código. Descreva: (a) como variar N de forma controlada em cada serviço independentemente, (b) como separar a contribuição de cada serviço para σ_total e κ_total, (c) como usar os resultados para priorizar otimizações.

---

## 13. Resumo Executivo

- **USL** é o modelo preditivo de escalabilidade mais útil para engenheiros de performance: com 5–8 pontos de medição de throughput, estima dois coeficientes (σ, κ) que descrevem todo o comportamento de escalabilidade — inclusive onde o throughput atinge pico e quanto regride.
- **σ (contenção)** representa a fração serial do trabalho. Com σ > 0, throughput cresce sub-linearmente mas ainda cresce. Speedup máximo = 1/σ. Causas em Java: locks, connection pools subdimensionados, GC STW, I/O serial.
- **κ (coerência)** representa o custo de coordenação entre unidades paralelas — cresce quadraticamente com N. Com κ > 0, o throughput atinge pico e **regride**: adicionar mais threads/pods piora o sistema. Causas em Java: false sharing, estado compartilhado em Redis/DB a cada request, gossip protocols.
- **N_max = sqrt((1-σ)/κ)**: o número de unidades além do qual o throughput declina. Operar além de N_max é desperdiçar infraestrutura e degradar o sistema simultaneamente. Reduzir κ por 10× aumenta N_max por ~3.2× (raiz quadrada).
- **Regressão polinomial** nos pares (N, N/X_norm) lineariza a USL para ajuste por mínimos quadrados. R² > 0.95 indica ajuste de qualidade; R² < 0.90 indica dados com ruído, warmup insuficiente, ou coordinated omission.
- **Open-loop obrigatório na coleta**: closed-loop (JMeter padrão) mascara a regressão porque alivia a carga automaticamente quando o sistema fica lento, fazendo o throughput parecer estável além de N_max.
- **Warmup JIT mínimo de 120s** por ponto de medição: código interpretado (tier 1) tem σ e κ artificialmente altos. Dados coletados antes do steady-state JIT inflam os coeficientes.
- **Pontos na região regressiva são essenciais**: sem dados além de N_max, o ajuste subestima κ → projeções para N alto são otimistas por ordens de grandeza.
- **USL como comparação A/B quantitativa**: medir σ e κ antes e depois de uma otimização é mais informativo que medir latência absoluta, pois revela qual mecanismo físico a otimização atacou.
- **Reajustar após mudanças arquiteturais**: σ e κ mudam quando você adiciona caches, muda o padrão de locking, ou redefine fronteiras de serviço. O modelo é descritivo de uma arquitetura — não permanente.

---

## 14. Próximo Módulo

**Módulo 2.1.2 — Teoria de Filas: M/M/1, M/M/c e Aplicações Práticas**

A USL modela o throughput de um sistema sob concorrência crescente. O próximo módulo complementa esse modelo com teoria de filas — modelando a latência e o comprimento de fila sob diferentes cargas.

A progressão é direta:
- USL (2.1.1) responde: "qual o throughput máximo e como ele escala com N?"
- Teoria de Filas (2.1.2) responde: "qual a latência esperada e o tamanho da fila para uma dada carga?"

Combinados, os dois modelos permitem capacity planning completo: dado um SLO de latência (p99 < 200ms) e um throughput alvo (500 RPS), calcular o número mínimo de servidores necessários para atender ambos os requisitos simultaneamente — sem simulação, apenas com álgebra.

No módulo 2.1.2, você aprenderá:
- Modelo M/M/1: chegadas Poisson, serviço exponencial, fila infinita — quando usar e quando ele falha
- Modelo M/M/c: c servidores paralelos — modelando thread pools e connection pools com precisão
- Fórmula de Erlang C para calcular P(espera) e W_fila como função de utilização
- Little's Law como identidade que conecta throughput, latência e concorrência
- Como combinar USL + M/M/c para capacity planning end-to-end
