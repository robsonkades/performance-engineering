# Módulo 2.8.2 — Regression Detection em CI

## 1. Motivação

Um desenvolvedor otimiza uma função e melhora performance em 30%. Dois meses depois, outro muda uma dependência e introduce regressão de 40%. Ninguém percebe até o sistema entrar em colapso em produção.

Regression detection em CI fecha o loop: benchmarks JMH rodam a cada PR, resultados são comparados com baseline, e o PR é bloqueado se houver regressão além de um threshold configurado. Isso torna performance uma propriedade de primeira classe, verificada automaticamente como testes unitários.

---

## 2. Modelo Mental

```
Pipeline de Regression Detection:

  PR abre
     │
     ▼
  CI: executar benchmarks
  (JMH -rff results.json -rf json)
     │
     ▼
  Comparar com baseline
  (baseline = branch main, tag de release, ou golden run)
     │
     ▼
  Calcular delta por benchmark
     ├── delta < threshold (-5%):  ✓ PR aprovado
     ├── delta entre (-5% a -20%): ⚠ warning, review manual
     └── delta > -20%:             ✗ PR bloqueado
     │
     ▼
  Publicar report no PR (comentário automático)
  Salvar resultados para trending histórico
```

---

## 3. Mecânica Interna

### 3.1 JMH em modo CI

```java
// BenchmarkSuite.java — benchmark formatado para CI
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 3, time = 2)       // warmup reduzido para CI (velocidade)
@Measurement(iterations = 5, time = 2)  // menos iterações mas suficiente para baseline
@Fork(value = 2, jvmArgsAppend = {      // 2 forks: equilíbrio velocidade/confiabilidade
    "-Xms512m", "-Xmx512m",            // heap fixo: sem GC ergonomics variável
    "-XX:+AlwaysPreTouch",
    "-XX:+UseG1GC"
})
@State(Scope.Benchmark)
public class CriticalPathBenchmarks {
    
    @Param({"100", "1000", "10000"})
    int dataSize;
    
    List<Integer> data;
    
    @Setup
    public void setup() {
        data = new ArrayList<>(dataSize);
        for (int i = 0; i < dataSize; i++) data.add(i);
    }
    
    @Benchmark
    public int sortAndSearch() {
        List<Integer> copy = new ArrayList<>(data);
        Collections.sort(copy);
        return Collections.binarySearch(copy, dataSize / 2);
    }
    
    @Benchmark
    public long streamSum() {
        return data.stream().mapToLong(Integer::longValue).sum();
    }
    
    @Benchmark
    public Map<Integer, Long> groupBy() {
        return data.stream()
            .collect(java.util.stream.Collectors.groupingBy(
                i -> i % 10, java.util.stream.Collectors.counting()));
    }
}
```

### 3.2 Executar e exportar em CI

```bash
#!/bin/bash
# run_benchmarks.sh

set -e

echo "=== Executando benchmarks JMH ==="

# Compilar
mvn clean package -DskipTests -q

# Executar benchmarks com output JSON
java -jar target/benchmarks.jar \
    -f 2 \
    -wi 3 -w 2s \
    -i 5  -r 2s \
    -rff results/benchmark-results.json \
    -rf json \
    -bm avgt \
    -tu us \
    ".*CriticalPath.*"  # filtrar só os benchmarks relevantes

echo "Resultados salvos em: results/benchmark-results.json"
```

### 3.3 Parser de resultados JMH JSON

```python
#!/usr/bin/env python3
"""
compare_benchmarks.py — Compara dois resultados JMH e detecta regressões

Uso:
    python compare_benchmarks.py baseline.json current.json [--threshold 0.10]
    
Exit codes:
    0: sem regressão
    1: regressão detectada
    2: erro de parsing
"""
import json
import sys
import argparse
from dataclasses import dataclass
from typing import Optional

@dataclass
class BenchmarkResult:
    name: str
    params: dict[str, str]
    score: float       # valor médio
    score_error: float # 95% CI (± error)
    unit: str
    
    @property
    def full_name(self) -> str:
        if self.params:
            params_str = ", ".join(f"{k}={v}" for k, v in sorted(self.params.items()))
            return f"{self.name}({params_str})"
        return self.name

def parse_jmh_json(file_path: str) -> dict[str, BenchmarkResult]:
    """Parseia arquivo JSON do JMH e retorna dicionário por nome completo"""
    with open(file_path) as f:
        data = json.load(f)
    
    results = {}
    for entry in data:
        params = entry.get("params", {}) or {}
        result = BenchmarkResult(
            name=entry["benchmark"],
            params=params,
            score=entry["primaryMetric"]["score"],
            score_error=entry["primaryMetric"]["scoreError"],
            unit=entry["primaryMetric"]["scoreUnit"],
        )
        results[result.full_name] = result
    
    return results

def compare_benchmarks(
    baseline_file: str,
    current_file: str,
    regression_threshold: float = 0.10,  # 10% de degradação
    warning_threshold: float = 0.05,     # 5% de degradação
    noise_threshold: float = 0.03,       # < 3% = dentro do ruído
) -> int:
    """
    Compara baseline com current e reporta regressões.
    
    Retorna: 0 se OK, 1 se há regressão
    """
    baseline = parse_jmh_json(baseline_file)
    current = parse_jmh_json(current_file)
    
    regressions = []
    warnings = []
    improvements = []
    
    for name, curr in current.items():
        if name not in baseline:
            print(f"  NOVO:    {name} = {curr.score:.3f} {curr.unit}")
            continue
        
        base = baseline[name]
        
        # Calcular delta relativo (positivo = melhor para AverageTime, negativo = pior)
        # Para AverageTime: menor é melhor, então delta positivo = regressão!
        delta = (curr.score - base.score) / base.score
        
        # Considerar score_error para determinar significância estatística
        combined_noise = (base.score_error + curr.score_error) / base.score
        is_significant = abs(delta) > combined_noise and abs(delta) > noise_threshold
        
        if not is_significant:
            print(f"  ESTÁVEL: {name} = {curr.score:.3f} ± {curr.score_error:.3f} {curr.unit} "
                  f"(Δ {delta:+.1%} — dentro do ruído)")
        elif delta > regression_threshold:
            regressions.append((name, base, curr, delta))
            print(f"  ✗ REGRESS: {name}: {base.score:.3f} → {curr.score:.3f} {curr.unit} "
                  f"(Δ {delta:+.1%})")
        elif delta > warning_threshold:
            warnings.append((name, base, curr, delta))
            print(f"  ⚠ WARN:   {name}: {base.score:.3f} → {curr.score:.3f} {curr.unit} "
                  f"(Δ {delta:+.1%})")
        elif delta < -noise_threshold:
            improvements.append((name, base, curr, delta))
            print(f"  ✓ MELHORA: {name}: {base.score:.3f} → {curr.score:.3f} {curr.unit} "
                  f"(Δ {delta:+.1%})")
        else:
            print(f"  ESTÁVEL: {name} = {curr.score:.3f} ± {curr.score_error:.3f} {curr.unit}")
    
    print()
    print(f"Sumário: {len(improvements)} melhoras, "
          f"{len(warnings)} alertas, "
          f"{len(regressions)} regressões")
    
    if regressions:
        print("\nREGRESSÕES DETECTADAS:")
        for name, base, curr, delta in regressions:
            print(f"  - {name}: {delta:+.1%} (limite: {regression_threshold:.0%})")
        return 1
    
    return 0

def main():
    parser = argparse.ArgumentParser(description="Detectar regressões em benchmarks JMH")
    parser.add_argument("baseline", help="Arquivo JSON de baseline")
    parser.add_argument("current", help="Arquivo JSON do run atual")
    parser.add_argument("--threshold", type=float, default=0.10,
                        help="Threshold de regressão (default: 0.10 = 10%%)")
    parser.add_argument("--warning", type=float, default=0.05,
                        help="Threshold de warning (default: 0.05 = 5%%)")
    
    args = parser.parse_args()
    
    print(f"Comparando: {args.baseline} vs {args.current}")
    print(f"Threshold: regressão={args.threshold:.0%}, warning={args.warning:.0%}")
    print()
    
    exit_code = compare_benchmarks(
        args.baseline, args.current, 
        args.threshold, args.warning
    )
    sys.exit(exit_code)

if __name__ == "__main__":
    main()
```

### 3.4 GitHub Actions workflow

```yaml
# .github/workflows/performance.yml
name: Performance Regression Check

on:
  pull_request:
    paths:
      - 'src/**/*.java'
      - 'pom.xml'

jobs:
  benchmark:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0  # precisamos do histórico para baseline
    
    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        distribution: 'temurin'
    
    - name: Cache Maven
      uses: actions/cache@v4
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
    
    # ── Executar benchmarks do branch atual ──────────────────────────────
    - name: Run benchmarks (PR branch)
      run: |
        mvn clean package -DskipTests -q
        mkdir -p results
        java -jar target/benchmarks.jar \
          -f 2 -wi 3 -w 2s -i 5 -r 2s \
          -rff results/current.json -rf json \
          -bm avgt -tu us
    
    # ── Buscar baseline da main ───────────────────────────────────────────
    - name: Fetch baseline from main
      run: |
        # Baixar baseline do artifact storage (ou gerar do main branch)
        gh run download -n benchmark-baseline --dir results/ || true
        
        # Se não existe baseline: usar o run atual como baseline (primeiro run)
        if [ ! -f results/baseline.json ]; then
          echo "Nenhum baseline encontrado. Usando atual como baseline."
          cp results/current.json results/baseline.json
        fi
      env:
        GH_TOKEN: ${{ github.token }}
    
    # ── Comparar ──────────────────────────────────────────────────────────
    - name: Compare benchmarks
      id: compare
      run: |
        python3 scripts/compare_benchmarks.py \
          results/baseline.json \
          results/current.json \
          --threshold 0.15 \
          --warning 0.05 \
          2>&1 | tee results/comparison.txt
        echo "exit_code=$?" >> $GITHUB_OUTPUT
    
    # ── Comentar no PR ────────────────────────────────────────────────────
    - name: Comment PR
      uses: actions/github-script@v7
      with:
        script: |
          const fs = require('fs');
          const comparison = fs.readFileSync('results/comparison.txt', 'utf8');
          const exitCode = '${{ steps.compare.outputs.exit_code }}';
          const status = exitCode === '0' ? '✅ Sem Regressões' : '❌ Regressões Detectadas';
          
          github.rest.issues.createComment({
            issue_number: context.issue.number,
            owner: context.repo.owner,
            repo: context.repo.repo,
            body: `## Performance Benchmark Report\n\n${status}\n\n\`\`\`\n${comparison}\`\`\``
          });
    
    # ── Falhar PR se há regressão ─────────────────────────────────────────
    - name: Fail if regression
      if: steps.compare.outputs.exit_code != '0'
      run: exit 1
    
    # ── Salvar como novo baseline (somente em main) ───────────────────────
    - name: Save baseline (main branch only)
      if: github.ref == 'refs/heads/main'
      uses: actions/upload-artifact@v4
      with:
        name: benchmark-baseline
        path: results/current.json
        retention-days: 90
```

### 3.5 Estatística para comparação confiável

```python
def is_statistically_significant(
    baseline_score: float, baseline_error: float,
    current_score: float, current_error: float,
    confidence: float = 0.95
) -> bool:
    """
    Verifica se a diferença entre baseline e current é estatisticamente significativa.
    Usa o critério: se os intervalos de confiança não se sobrepõem, a diferença é real.
    
    JMH scoreError = half-width do 95% CI
    """
    baseline_low  = baseline_score - baseline_error
    baseline_high = baseline_score + baseline_error
    current_low   = current_score  - current_error
    current_high  = current_score  + current_error
    
    # Sem sobreposição = diferença estatisticamente significativa
    overlapping = not (current_high < baseline_low or current_low > baseline_high)
    return not overlapping
```

---

## 4. Observar

### Trending histórico de benchmarks

```python
#!/usr/bin/env python3
"""trending.py — Plot histórico de performance ao longo do tempo"""
import json
import glob
import re
from datetime import datetime
from pathlib import Path

def load_historical_results(results_dir: str) -> list[tuple[datetime, dict]]:
    """Carrega todos os resultados ordenados por data"""
    results = []
    
    for file in sorted(glob.glob(f"{results_dir}/*.json")):
        # Extrair data do nome do arquivo: results-2024-01-15.json
        match = re.search(r'(\d{4}-\d{2}-\d{2})', file)
        if match:
            date = datetime.strptime(match.group(1), "%Y-%m-%d")
        else:
            date = datetime.fromtimestamp(Path(file).stat().st_mtime)
        
        with open(file) as f:
            data = json.load(f)
        results.append((date, data))
    
    return sorted(results, key=lambda x: x[0])

def plot_trend(benchmark_name: str, results: list[tuple[datetime, dict]]):
    """Imprime trending em ASCII"""
    scores = []
    for date, data in results:
        for entry in data:
            if benchmark_name in entry["benchmark"]:
                scores.append((date, entry["primaryMetric"]["score"]))
                break
    
    if not scores:
        return
    
    print(f"\nTrending: {benchmark_name}")
    print(f"{'Data':<12} {'Score (μs)':>12} {'Trend'}")
    print("-" * 50)
    
    baseline = scores[0][1]
    for date, score in scores:
        delta = (score - baseline) / baseline
        bar = "█" * int(score / baseline * 20)
        trend = f"▲{delta:+.1%}" if delta > 0.05 else (
                f"▼{delta:+.1%}" if delta < -0.05 else "─ stable")
        print(f"{date.strftime('%Y-%m-%d'):<12} {score:>12.3f} {trend}")
```

---

## 5. Medir

### Calibrar thresholds de regressão

```
Threshold muito baixo (1-2%): muitos falsos positivos (variação natural do CI)
  → Times ignoram alerts → CI noise → regressões reais passam despercebidas

Threshold muito alto (30%+): regressões sérias passam sem alerta
  → Performance degradada silenciosamente por semanas

Calibração recomendada:
  1. Executar o mesmo benchmark 10× sem mudanças de código
  2. Medir variação natural: max_score / min_score - 1
  3. Setar warning_threshold = variação_natural × 2
  4. Setar regression_threshold = variação_natural × 4

Variação típica em CI bem configurado: 3-8%
→ warning_threshold: 8-15%
→ regression_threshold: 15-25%
```

---

## 6. Tuning do Pipeline

### Reduzir duração de benchmarks em CI

```java
// Para CI: menos iterações, warmup curto
// Para investigação local: mais iterações, warmup longo

// CI config (5-10 min total):
@Warmup(iterations = 2, time = 1)
@Measurement(iterations = 3, time = 2)
@Fork(2)

// Local investigation config (30-60 min total):
@Warmup(iterations = 10, time = 2)
@Measurement(iterations = 10, time = 3)
@Fork(5)
```

### Hardware dedicado para benchmarks

```yaml
# GitHub Actions: usar runner dedicado (não compartilhado!)
# Runners compartilhados têm variação de 20-50% entre runs
# Runners dedicados: variação de 3-8%

runs-on: [self-hosted, benchmark]  # runner dedicado

# Configurar runner dedicado:
# - Fixar em cores específicos (CPU affinity)
# - Desabilitar frequency scaling: cpupower frequency-set -g performance
# - Desabilitar turbo boost: echo 1 > /sys/devices/system/cpu/intel_pstate/no_turbo
# - Isolar de outros processos de CI
```

### Paralelizar benchmarks independentes

```yaml
# Executar suites de benchmarks em paralelo (diferentes jobs):
jobs:
  bench-core:
    runs-on: [self-hosted, benchmark]
    steps:
      - run: java -jar benchmarks.jar ".*CoreBench.*" -rff core.json
      
  bench-io:
    runs-on: [self-hosted, benchmark]
    steps:
      - run: java -jar benchmarks.jar ".*IOBench.*" -rff io.json
      
  compare:
    needs: [bench-core, bench-io]
    steps:
      - run: python compare_benchmarks.py ...
```

---

## 7. Anti-Patterns

### Anti-pattern 1: Benchmarks em runners compartilhados de CI

```yaml
# ERRADO: runner compartilhado com outros jobs
runs-on: ubuntu-latest  # máquinas compartilhadas, carga variável

# Variação de 30-50% entre runs → thresholds de 50%+ para evitar falsos positivos
# → regressões reais de 40% passam sem alerta!

# CORRETO: runner dedicado, isolado, com CPU performance mode
runs-on: [self-hosted, benchmark-dedicated]
```

### Anti-pattern 2: Comparar sem considerar score_error

```python
# ERRADO: comparar apenas scores médios sem considerar variância
delta = (current.score - baseline.score) / baseline.score
if delta > 0.10: alert()  # ignora que ambos têm ± 12% de erro!

# CORRETO: verificar se os intervalos de confiança se sobrepõem
# Se baseline = 100 ± 15 e current = 108 ± 14:
# Range baseline: [85, 115]
# Range current:  [94, 122]
# Sobreposição: sim → diferença NÃO é estatisticamente significativa
```

### Anti-pattern 3: Testar apenas o happy path

```java
// ERRADO: benchmark só para input "normal"
@Param({"1000"})
int size;

// CORRETO: testar múltiplos tamanhos e casos de borda
@Param({"10", "100", "1000", "100000"})
int size;
// Uma regressão pode aparecer apenas em sizes grandes (ex: alocação O(n) oculta)
```

### Anti-pattern 4: Não salvar histórico de resultados

```bash
# ERRADO: comparar só com baseline fixo sem trending histórico
# Um baseline antigo pode não refletir mudanças legítimas de performance

# CORRETO: salvar todos os resultados com timestamp e plotar trending
# Trending revela: drift gradual, regressões, melhorias ao longo do tempo
```

---

## 8. War Stories

### "Benchmark CI bloqueou um PR que era melhoria real"

Um time configurou threshold de 5% (muito baixo para variação natural do CI). Um PR que melhorava performance em 3% foi bloqueado pois o benchmark mostrava +6% de variação — ruído normal do runner compartilhado.

Resultado: times começaram a ignorar o CI de performance, e a ferramenta perdeu confiança. Uma regressão real de 25% passou semanas depois sem alerta.

Fix: medir variação natural (10 runs sem mudanças) — 8% de variação. Setar threshold em 20% para warning, 30% para regressão. Mover para runner dedicado → variação caiu para 4% → threshold de 10%/15%.

### "Regressão de serialização de 80% só foi detectada em produção"

Uma mudança de Jackson ObjectMapper para Gson estava em `@Param({"small"})` only. Objetos pequenos: sem diferença. Mas objetos grandes (casos de produção): 80% mais lentos. O benchmark nunca testava objetos grandes.

Após o incidente: `@Param({"10b", "1kb", "100kb", "1mb"})` adicionado. A próxima mudança de serialização foi bloqueada em CI por regressão de 45% em payloads de 1 MB.

---

## 9. Lab Prático

```java
// benchmarks/src/main/java/bench/RegressionLab.java
// Lab: criar uma regressão artificial e detectá-la no pipeline

import org.openjdk.jmh.annotations.*;
import java.util.*;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 2, time = 1)
@Measurement(iterations = 3, time = 2)
@Fork(1)
public class RegressionLab {
    
    @Param({"100", "10000"})
    int size;
    
    List<String> strings;
    
    // Simular uma "feature flag" de configuração
    static final boolean OPTIMIZED = Boolean.getBoolean("bench.optimized");
    
    @Setup
    public void setup() {
        strings = new ArrayList<>(size);
        for (int i = 0; i < size; i++) {
            strings.add("item-" + i + "-value-" + UUID.randomUUID());
        }
    }
    
    @Benchmark
    public long countMatches() {
        if (OPTIMIZED) {
            // Versão otimizada: evita String.contains() em loop
            return strings.parallelStream()
                .filter(s -> s.contains("5"))
                .count();
        } else {
            // Versão original (ou "regredida"):
            long count = 0;
            for (String s : strings) {
                if (s.contains("5")) count++;
            }
            return count;
        }
    }
    
    @Benchmark
    public String buildReport() {
        if (OPTIMIZED) {
            // String.join é mais eficiente que concatenação em loop
            return String.join(", ", strings.subList(0, Math.min(10, strings.size())));
        } else {
            // Versão "regredida": cria N objetos String intermediários
            String result = "";
            for (int i = 0; i < Math.min(10, strings.size()); i++) {
                result += strings.get(i) + (i < 9 ? ", " : "");
            }
            return result;
        }
    }
}
```

```bash
#!/bin/bash
# regression_lab.sh

echo "=== Regression Detection Lab ==="
echo ""

mkdir -p results

# Baseline: versão "otimizada"
echo "1. Gerando baseline (versão otimizada)..."
java -Dbench.optimized=true -jar target/benchmarks.jar RegressionLab \
    -f 1 -wi 2 -w 1s -i 3 -r 2s \
    -rff results/baseline.json -rf json -bm avgt -tu us -q
echo "   ✓ Salvo em results/baseline.json"
echo ""

# Current: versão "regredida"
echo "2. Rodando versão regredida..."
java -Dbench.optimized=false -jar target/benchmarks.jar RegressionLab \
    -f 1 -wi 2 -w 1s -i 3 -r 2s \
    -rff results/current.json -rf json -bm avgt -tu us -q
echo "   ✓ Salvo em results/current.json"
echo ""

# Comparar
echo "3. Comparando..."
python3 scripts/compare_benchmarks.py \
    results/baseline.json \
    results/current.json \
    --threshold 0.15

echo ""
echo "✓ Lab concluído."
echo ""
echo "Exercícios:"
echo "  1. Ajustar threshold e observar quando regressão é detectada"
echo "  2. Adicionar novo @Param e verificar que aparece no report"
echo "  3. Integrar o script no GitHub Actions via .github/workflows/performance.yml"
```

---

## 10. Leitura Canônica

- **JMH Docs** — `-rff` e `-rf json` — opções de output para machine-readable results
- **jmh-visualizer.com** — visualização interativa de resultados JMH JSON
- **Shipilëv** — "Benchmarking in CI" — estratégias e armadilhas específicas para CI
- **GitHub Actions docs** — Artifacts, self-hosted runners, matrix builds

---

## 11. Auto-Avaliação

1. Por que runners compartilhados de CI são problemáticos para benchmarks de performance?
2. Como `scoreError` do JMH deve influenciar a comparação entre baseline e current?
3. Qual é a consequência de setar thresholds de regressão muito baixos (1-2%)?
4. Por que é importante testar com múltiplos valores de `@Param` em vez de apenas um?
5. O que é trending histórico e qual problema específico ele resolve?

<details>
<summary>Gabarito</summary>

1. Runners compartilhados têm carga variável de outros jobs rodando em paralelo, frequency scaling de CPU, e recursos de memória que mudam entre runs. Isso introduz variação de 20-50% nos resultados. Para detectar regressões de 10-15%, você precisa de variação < 5% — impossível em runners compartilhados.

2. `scoreError` é o half-width do intervalo de confiança de 95%. Se `baseline.score = 100 ± 15` e `current.score = 112 ± 13`, os intervalos `[85, 115]` e `[99, 125]` se sobrepõem — a diferença de 12% pode ser ruído estatístico. Só há regressão confirmada quando os intervalos de confiança não se sobrepõem, ou quando o delta excede a soma dos erros.

3. Thresholds muito baixos geram muitos falsos positivos: mudanças benignas ou variação natural disparam alertas. Times começam a ignorar ("alert fatigue"). Quando uma regressão real ocorre, ela passa despercebida porque os alertas são tratados como ruído. A ferramenta de regression detection perde credibilidade e efetividade.

4. Regressões frequentemente aparecem apenas em escalas específicas. Uma mudança de O(n) para O(n²) é imperceptível em `size=10` mas cria uma regressão de 1000× em `size=10000`. Testar apenas um tamanho pode mascarar problemas de complexidade algorítmica que só aparecem em produção com datasets grandes.

5. Trending histórico é o registro de resultados de benchmarks ao longo do tempo com timestamps. Ele resolve o problema de "quando a regressão foi introduzida?" — permite pinpointing do exato commit que causou degradação. Também detecta drift gradual: degradação acumulada de 3% por mês (imperceptível commit a commit) que totaliza 36% em um ano.

</details>
