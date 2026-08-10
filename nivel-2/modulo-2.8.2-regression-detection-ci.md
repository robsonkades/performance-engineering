# Módulo 2.8.2 — Regression Detection em CI

> **Pré-requisitos:** Módulo 2.6.4 (JMH Avançado — Fork/Warmup/Measurement, `scoreError`, profilers integrados); Módulo 1.1.2 (Estatística para Performance — percentis, variância, significância)
> **Tempo estimado:** 3-4 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 2
> **Baseline:** OpenJDK 25 LTS (HotSpot). Diferenças relevantes contra JDK 21 são sinalizadas onde aplicável.

## Objetivos de aprendizagem

Ao final deste módulo você será capaz de:

1. **Configurar** um pipeline de CI que executa benchmarks JMH a cada PR e compara os resultados com um baseline persistido.
2. **Calcular** se uma diferença entre dois resultados JMH é estatisticamente significativa, usando `scoreError` corretamente (99,9% CI, não 95%).
3. **Diagnosticar** por que um script de comparação dentro de um pipeline de shell pode falhar silenciosamente ao propagar seu código de saída através de um pipe, e **corrigir** isso de forma portável.
4. **Calibrar** thresholds de regressão e warning a partir da variação natural medida do próprio ambiente de CI, em vez de valores arbitrários.
5. **Reconhecer** por que um benchmark comparativo mal parametrizado pode produzir um resultado que contradiz sua própria narrativa, e ajustar os parâmetros para evitar isso.

---

## 1. Contexto e Motivação

Um desenvolvedor otimiza uma função e melhora performance em 30%. Dois meses depois, outra pessoa muda uma dependência de serialização e introduz uma regressão de 40%. Ninguém percebe até o sistema degradar visivelmente em produção — porque nenhum teste automatizado media *tempo*, só *comportamento funcional*.

> **Nota:** Caso composto para fins didáticos, baseado em padrões recorrentes relatados por times de plataforma que adotam regression detection em CI — não é a transcrição de um incidente específico.

Regression detection em CI fecha esse loop: benchmarks JMH rodam a cada PR, os resultados são comparados com um baseline persistido, e o PR é sinalizado (ou bloqueado) se houver regressão além de um threshold configurado. Isso torna performance uma propriedade de primeira classe, verificada de forma tão automática quanto testes unitários — com uma diferença importante que este módulo trata com cuidado: ao contrário de um teste unitário, cuja saída é determinística (passa ou falha), a saída de um benchmark é uma variável aleatória com ruído de medição. Tratar um benchmark como se fosse um teste unitário — comparação exata, sem margem de erro — é a fonte da maioria dos pipelines de regression detection que os times abandonam meses depois por excesso de falsos positivos.

| Impacto em produção | Sem regression detection em CI | Com regression detection em CI (mal calibrado) | Com regression detection em CI (calibrado) |
|---|---|---|---|
| Regressão de 40% introduzida | Detectada semanas depois, em produção, via alerta de SLO | Pode ser mascarada por thresholds excessivamente largos, ou o pipeline é ignorado por "alert fatigue" | Bloqueada no PR, antes do merge |
| Custo de correção | Alto — requer bisect manual em produção | Médio — ferramenta existe mas não é confiável | Baixo — commit isolado, contexto ainda fresco |
| Confiança do time na ferramenta | N/A | Erosão progressiva | Mantida, desde que o pipeline não gere ruído |

---

## 2. Fundamentos Conceituais

**Baseline**: o conjunto de resultados de benchmark contra o qual o run atual é comparado. Pode ser a branch `main`, uma tag de release, ou um "golden run" capturado manualmente. Um baseline desatualizado (que não reflete otimizações legítimas já mescladas) produz falsos positivos de regressão.

**Delta**: a diferença relativa entre o resultado atual e o baseline, `delta = (atual - baseline) / baseline`. O *sinal* do delta que indica regressão depende do `BenchmarkMode` do JMH:

- Em `Mode.AverageTime` ou `Mode.SampleTime` (menor é melhor): **delta positivo = regressão** (o tempo aumentou).
- Em `Mode.Throughput` (maior é melhor): **delta negativo = regressão** (o throughput caiu).

Esta distinção parece trivial, mas é a causa mais comum de um pipeline de regression detection que aprova regressões reais ou bloqueia melhorias — a convenção de sinal precisa ser aplicada de forma consistente em todo o pipeline, do diagrama que documenta a lógica até o script que a implementa. Este módulo padroniza em `Mode.AverageTime` (delta positivo = regressão) em todos os exemplos.

**Threshold de regressão vs. threshold de warning**: dois limiares distintos. Abaixo do threshold de warning, o delta é tratado como ruído. Entre warning e regressão, o PR é sinalizado mas não bloqueado (requer revisão humana). Acima do threshold de regressão, o PR é bloqueado automaticamente.

**Significância estatística**: um delta de 8% não significa necessariamente uma regressão real de 8% — pode ser ruído de medição. A seção 3 formaliza como usar `scoreError` do JMH para decidir se um delta observado é maior do que o ruído esperado.

**Ruído de medição vs. variação de infraestrutura**: são fontes distintas de variância. Ruído de medição vem de JIT warmup incompleto, GC assíncrono, e jitter de hardware (cache, branch prediction) — mitigado por mais iterações/forks. Variação de infraestrutura vem do ambiente de execução do CI (runner compartilhado, throttling de CPU) — mitigada por hardware dedicado, não por mais iterações. A Seção 6 trata as duas separadamente porque exigem correções diferentes.

---

## 3. Base Teórica

### 3.1 O que `scoreError` do JMH realmente representa

O JMH reporta, para cada benchmark, um `score` (média das amostras) e um `scoreError`. É comum — e foi um erro presente na versão anterior deste módulo — assumir que `scoreError` é o *half-width* de um intervalo de confiança de 95%. **Não é.** O JMH calcula o erro via `Result.getScoreError()`, que internamente chama `getMeanErrorAt(0.999)` sobre as amostras coletadas — ou seja, **`scoreError` é o half-width de um intervalo de confiança de 99,9%**, não 95%.

> **Específico de versão:** este comportamento (`0.999` como nível de confiança do `scoreError` padrão) é estável através das versões do JMH usadas neste curso (1.37+) e não é configurável via anotação — é uma constante do cálculo estatístico interno do `Result`.

A consequência prática: um intervalo de confiança de 99,9% é bem mais largo que um de 95% (o multiplicador crítico da distribuição t é maior). Isso torna o critério de "os intervalos não se sobrepõem" (Seção 3.2) *mais conservador* do que se fosse baseado em 95% — ele tende a exigir uma diferença real maior antes de declarar significância, o que **reduz falsos positivos às custas de possivelmente atrasar a detecção de regressões pequenas e reais**. Esse trade-off precisa ser conhecido explicitamente por quem calibra o pipeline: se o time espera que o critério de significância capture regressões de 5%, mas o `scoreError` de 99,9% já ocupa boa parte dessa faixa, a "regressão" nunca cruza o limiar de significância mesmo sendo real.

### 3.2 Critério de significância por sobreposição de intervalos

```python
def is_statistically_significant(
    baseline_score: float, baseline_error: float,
    current_score: float, current_error: float,
) -> bool:
    """
    Verifica se a diferença entre baseline e current é estatisticamente significativa,
    usando o critério de não-sobreposição de intervalos.

    baseline_error e current_error são os scoreError do JMH — halfwidth de
    intervalo de confiança de 99,9% (getMeanErrorAt(0.999)), não 95%.
    """
    baseline_low, baseline_high = baseline_score - baseline_error, baseline_score + baseline_error
    current_low, current_high = current_score - current_error, current_score + current_error

    overlapping = not (current_high < baseline_low or current_low > baseline_high)
    return not overlapping
```

Este critério é conservador por construção (ver 3.1) — dois métodos equivalentes, cada um com IC de 99,9%, raramente terão sobreposição zero apenas por ruído, então um "não-sobreposição" aqui é uma evidência relativamente forte de diferença real. O critério complementar usado na Seção 5 (`combined_noise`) é uma aproximação mais permissiva, útil quando o objetivo é sensibilidade a regressões pequenas — os dois métodos devem ser vistos como pontos diferentes no trade-off sensibilidade/especificidade, não como equivalentes.

### 3.3 Convenção de sinal, formalizada

Para `Mode.AverageTime`:

```
delta = (score_atual - score_baseline) / score_baseline

delta > 0  →  score_atual > score_baseline  →  ficou mais LENTO  →  candidato a regressão
delta < 0  →  score_atual < score_baseline  →  ficou mais RÁPIDO →  candidato a melhoria
delta ≈ 0  →  sem mudança detectável
```

Com os thresholds `warning_threshold` e `regression_threshold` (ambos positivos, ex.: 0,05 e 0,15):

```
delta ≤ warning_threshold                        → aprovado (dentro do ruído aceitável)
warning_threshold < delta ≤ regression_threshold → warning, revisão manual
delta > regression_threshold                     → bloqueado
delta < -noise_threshold                          → melhoria (registrada, não bloqueia)
```

Esta é a única convenção usada em todo o restante do módulo — o diagrama da Seção 4, o script da Seção 5 e o workflow da Seção 6 aplicam exatamente esta regra, sem exceção.

---

## 4. Funcionamento na JVM

O que torna um benchmark confiável em CI não é diferente do que o torna confiável em qualquer lugar (Módulo 2.6.4) — mas o ambiente de CI amplifica exatamente as fontes de ruído que o JMH tenta isolar:

- **Heap ergonomicamente dimensionado varia entre runs** se `-Xmx`/`-Xms` não forem fixados — um runner de CI com menos memória disponível pode levar o G1 a redimensionar o heap de forma diferente do run anterior, mudando a frequência de GC e, com isso, o tempo medido. Por isso os exemplos deste módulo fixam `-Xms512m -Xmx512m` e `-XX:+AlwaysPreTouch` (evita que o *page fault* de primeira alocação apareça dentro da janela de medição).
- **Tiered compilation em `Fork` isolado** garante que o estado de compilação de um benchmark não vaze para o próximo (cada fork começa com C1/C2 "frios"), mas isso também significa que warmup insuficiente em CI (para economizar tempo de pipeline) deixa o benchmark medindo, em parte, o próprio JIT warmup — não o código em regime estável. A Seção 6 trata esse trade-off explicitam= entre velocidade de pipeline e fidelidade de medição.
- **CPU pinning e frequency scaling** não são controlados pela JVM — são responsabilidade do runner. Um runner de CI compartilhado, sujeito a *noisy neighbors* e a *frequency scaling* dinâmico do host, introduz variância que nenhuma configuração de JMH consegue compensar (Seção 6, "Hardware dedicado").

---

## 5. Ferramentas e Instrumentação

### 5.1 JMH em modo CI

```java
// BenchmarkSuite.java — benchmark formatado para CI
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@Warmup(iterations = 3, time = 2)       // warmup reduzido para CI (velocidade)
@Measurement(iterations = 5, time = 2)  // menos iterações mas suficiente para baseline
@Fork(value = 2, jvmArgsAppend = {      // 2 forks: equilíbrio velocidade/confiabilidade
    "-Xms512m", "-Xmx512m",             // heap fixo: sem GC ergonomics variável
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

### 5.2 Executar e exportar em CI

```bash
#!/bin/bash
# run_benchmarks.sh
set -euo pipefail

echo "=== Executando benchmarks JMH ==="

mvn clean package -DskipTests -q

java -jar target/benchmarks.jar \
    -f 2 \
    -wi 3 -w 2s \
    -i 5  -r 2s \
    -rff results/benchmark-results.json \
    -rf json \
    -bm avgt \
    -tu us \
    ".*CriticalPath.*"

echo "Resultados salvos em: results/benchmark-results.json"
```

### 5.3 Parser de resultados JMH JSON

```python
#!/usr/bin/env python3
"""
compare_benchmarks.py — Compara dois resultados JMH e detecta regressões.

Convenção de sinal (Mode.AverageTime): delta positivo = regressão (ficou mais lento).

Uso:
    python compare_benchmarks.py baseline.json current.json [--threshold 0.10]

Exit codes:
    0: sem regressão
    1: regressão detectada
    2: erro de parsing (arquivo ausente ou JSON malformado)
"""
import json
import sys
import argparse
from dataclasses import dataclass

@dataclass
class BenchmarkResult:
    name: str
    params: dict
    score: float        # valor médio
    score_error: float  # half-width do intervalo de confiança de 99,9% (JMH getMeanErrorAt(0.999))
    unit: str

    @property
    def full_name(self) -> str:
        if self.params:
            params_str = ", ".join(f"{k}={v}" for k, v in sorted(self.params.items()))
            return f"{self.name}({params_str})"
        return self.name

def parse_jmh_json(file_path: str) -> dict:
    """Parseia arquivo JSON do JMH e retorna dicionário por nome completo."""
    try:
        with open(file_path) as f:
            data = json.load(f)
    except (FileNotFoundError, json.JSONDecodeError) as e:
        print(f"ERRO ao ler {file_path}: {e}", file=sys.stderr)
        sys.exit(2)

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

    if not results:
        print(f"ERRO: {file_path} não contém nenhum resultado de benchmark", file=sys.stderr)
        sys.exit(2)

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
    Convenção: delta = (current - baseline) / baseline; positivo = regressão.
    Retorna: 0 se OK, 1 se há regressão.
    """
    baseline = parse_jmh_json(baseline_file)
    current = parse_jmh_json(current_file)

    regressions, warnings, improvements = [], [], []

    for name, curr in current.items():
        if name not in baseline:
            print(f"  NOVO:    {name} = {curr.score:.3f} {curr.unit}")
            continue

        base = baseline[name]
        delta = (curr.score - base.score) / base.score

        # score_error do JMH é IC de 99,9% (ver Seção 3.1) — este critério de ruído
        # combinado é intencionalmente mais permissivo que a não-sobreposição de
        # intervalos (Seção 3.2); os dois métodos capturam pontos diferentes do
        # trade-off sensibilidade/especificidade.
        combined_noise = (base.score_error + curr.score_error) / base.score
        is_significant = abs(delta) > combined_noise and abs(delta) > noise_threshold

        if not is_significant:
            print(f"  ESTAVEL: {name} = {curr.score:.3f} +/- {curr.score_error:.3f} {curr.unit} "
                  f"(delta {delta:+.1%} - dentro do ruido)")
        elif delta > regression_threshold:
            regressions.append((name, base, curr, delta))
            print(f"  REGRESSAO: {name}: {base.score:.3f} -> {curr.score:.3f} {curr.unit} "
                  f"(delta {delta:+.1%})")
        elif delta > warning_threshold:
            warnings.append((name, base, curr, delta))
            print(f"  AVISO: {name}: {base.score:.3f} -> {curr.score:.3f} {curr.unit} "
                  f"(delta {delta:+.1%})")
        elif delta < -noise_threshold:
            improvements.append((name, base, curr, delta))
            print(f"  MELHORA: {name}: {base.score:.3f} -> {curr.score:.3f} {curr.unit} "
                  f"(delta {delta:+.1%})")
        else:
            print(f"  ESTAVEL: {name} = {curr.score:.3f} +/- {curr.score_error:.3f} {curr.unit}")

    print()
    print(f"Sumario: {len(improvements)} melhoras, {len(warnings)} alertas, {len(regressions)} regressoes")

    if regressions:
        print("\nREGRESSOES DETECTADAS:")
        for name, base, curr, delta in regressions:
            print(f"  - {name}: {delta:+.1%} (limite: {regression_threshold:.0%})")
        return 1

    return 0

def main():
    parser = argparse.ArgumentParser(description="Detectar regressoes em benchmarks JMH")
    parser.add_argument("baseline", help="Arquivo JSON de baseline")
    parser.add_argument("current", help="Arquivo JSON do run atual")
    parser.add_argument("--threshold", type=float, default=0.10)
    parser.add_argument("--warning", type=float, default=0.05)

    args = parser.parse_args()

    print(f"Comparando: {args.baseline} vs {args.current}")
    print(f"Threshold: regressao={args.threshold:.0%}, warning={args.warning:.0%}")
    print()

    exit_code = compare_benchmarks(args.baseline, args.current, args.threshold, args.warning)
    sys.exit(exit_code)

if __name__ == "__main__":
    main()
```

---

## 6. Metodologia Prática

### 6.1 Calibrar thresholds de regressão

```
Threshold muito baixo (1-2%): muitos falsos positivos (variação natural do CI)
  -> Times ignoram alertas -> "CI noise" -> regressões reais passam despercebidas

Threshold muito alto (30%+): regressões sérias passam sem alerta
  -> Performance degradada silenciosamente por semanas

Calibração recomendada:
  1. Executar o mesmo benchmark 10x sem mudanças de código, no MESMO runner que será usado em produção de CI
  2. Medir a variação natural: max_score / min_score - 1
  3. Setar warning_threshold = variação_natural x 2
  4. Setar regression_threshold = variação_natural x 4

Variação típica em CI com runner dedicado: 3-8%
  -> warning_threshold: 6-16%
  -> regression_threshold: 12-32%

Variação típica em runner compartilhado: 20-50%
  -> thresholds necessários (40%+) tornam o pipeline quase inútil para
     detectar regressões de magnitude realista (10-20%)
```

> **Armadilha:** os percentuais acima ("3-8%", "20-50%") são ordens de grandeza observadas em relatos de times que adotaram este processo — não são uma constante física. Meça a variação natural do seu próprio runner antes de fixar qualquer threshold; um número copiado deste módulo sem essa medição é, na prática, um número arbitrário.

### 6.2 GitHub Actions workflow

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
        fetch-depth: 0  # precisamos do histórico para localizar o baseline

    - name: Set up JDK 25
      uses: actions/setup-java@v4
      with:
        java-version: '25'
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
        gh run download -n benchmark-baseline --dir results/ || true

        if [ ! -f results/baseline.json ]; then
          echo "Nenhum baseline encontrado. Usando o run atual como baseline (primeiro run)."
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
        # Ver Deep Dive (Seção 11) para por que $? aqui NÃO é confiável de forma
        # portável entre configurações de shell — PIPESTATUS é a forma correta.
        echo "exit_code=${PIPESTATUS[0]}" >> "$GITHUB_OUTPUT"

    # ── Comentar no PR ────────────────────────────────────────────────────
    - name: Comment PR
      if: always()
      uses: actions/github-script@v7
      with:
        script: |
          const fs = require('fs');
          const comparison = fs.readFileSync('results/comparison.txt', 'utf8');
          const exitCode = '${{ steps.compare.outputs.exit_code }}';
          const status = exitCode === '0' ? 'Sem Regressoes' : 'Regressoes Detectadas';

          github.rest.issues.createComment({
            issue_number: context.issue.number,
            owner: context.repo.owner,
            repo: context.repo.repo,
            body: `## Performance Benchmark Report\n\n**${status}**\n\n\`\`\`\n${comparison}\`\`\``
          });

    # ── Falhar PR se há regressão ─────────────────────────────────────────
    - name: Fail if regression
      if: steps.compare.outputs.exit_code != '0'
      run: exit 1

    # ── Salvar como novo baseline (somente em main) ───────────────────────
    - name: Save baseline (main branch only)
      if: github.ref == 'refs/heads/main' && steps.compare.outputs.exit_code == '0'
      uses: actions/upload-artifact@v4
      with:
        name: benchmark-baseline
        path: results/current.json
        retention-days: 90
```

Duas mudanças em relação a uma primeira leitura ingênua do pipeline merecem destaque, ambas detalhadas na Seção 11 (Deep Dive):

1. `echo "exit_code=${PIPESTATUS[0]}"` em vez de `echo "exit_code=$?"` — captura o código de saída do `python3`, não do `tee`, **independentemente** de o shell ter `pipefail` habilitado ou não.
2. `Comment PR` agora tem `if: always()` — sem isso, se a etapa `Compare benchmarks` abortar antes de terminar (o que pode acontecer sob certas combinações de `set -e`/`pipefail`, ver Seção 11), a etapa de comentário é silenciosamente pulada e ninguém recebe o diagnóstico.

---

## 7. Hands-on / Laboratório

**Objetivo:** criar uma regressão artificial controlada e verificar que o pipeline de comparação a detecta corretamente — e entender por que o parâmetro de tamanho escolhido importa tanto quanto o código medido.

**Ambiente:** OpenJDK 25 (Temurin), Maven 3.9+, JMH 1.37+. Tempo esperado: ~5 minutos de execução.

```java
// benchmarks/src/main/java/bench/RegressionLab.java
// Lab: criar uma regressão artificial e detectá-la no pipeline

import org.openjdk.jmh.annotations.*;
import java.util.*;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
@State(Scope.Benchmark)
@Warmup(iterations = 3, time = 1)
@Measurement(iterations = 5, time = 2)
@Fork(2)
public class RegressionLab {

    // IMPORTANTE: tamanhos pequenos (ex.: 100) foram removidos deliberadamente
    // deste @Param. Ver "Armadilha" abaixo: com poucos elementos, o overhead de
    // despachar um parallelStream() pode superar o ganho de paralelismo, o que
    // inverteria o resultado esperado deste laboratório especificamente para
    // countMatches() em tamanhos pequenos.
    @Param({"10000", "1000000"})
    int size;

    List<String> strings;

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
            return strings.parallelStream()
                .filter(s -> s.contains("5"))
                .count();
        } else {
            long count = 0;
            for (String s : strings) {
                if (s.contains("5")) count++;
            }
            return count;
        }
    }

    @Benchmark
    public String buildReport() {
        int limit = Math.min(10, strings.size());
        if (OPTIMIZED) {
            return String.join(", ", strings.subList(0, limit));
        } else {
            String result = "";
            for (int i = 0; i < limit; i++) {
                result += strings.get(i) + (i < limit - 1 ? ", " : "");
            }
            return result;
        }
    }
}
```

> **Armadilha:** a versão original deste laboratório incluía `size=100` no `@Param` de uma classe onde `countMatches()` alterna entre `parallelStream()` e um loop sequencial. Para 100 elementos executando um `String.contains()` trivial por item, o overhead de despachar tarefas no `ForkJoinPool.commonPool()` tipicamente **supera** o ganho de paralelismo — a versão "otimizada" pode medir *mais lenta* que a "regredida" exatamente nesse tamanho, contradizendo a premissa do laboratório (item 26 da Lista de Caça ao Folclore: uma demonstração cujo resultado prometido não é sustentado pela própria mecânica do experimento). A correção não é só remover o parâmetro problemático — é o próprio ensinamento: **nunca assuma que `parallelStream()` compensa sem medir no tamanho de entrada real**; ver Anti-pattern 3.

```bash
#!/bin/bash
# regression_lab.sh
set -euo pipefail

echo "=== Regression Detection Lab ==="
echo ""

mkdir -p results

echo "1. Gerando baseline (versao otimizada)..."
java -Dbench.optimized=true -jar target/benchmarks.jar RegressionLab \
    -f 1 -wi 3 -w 1s -i 3 -r 2s \
    -rff results/baseline.json -rf json -bm avgt -tu us -q
echo "   Salvo em results/baseline.json"
echo ""

echo "2. Rodando versao regredida..."
java -Dbench.optimized=false -jar target/benchmarks.jar RegressionLab \
    -f 1 -wi 3 -w 1s -i 3 -r 2s \
    -rff results/current.json -rf json -bm avgt -tu us -q
echo "   Salvo em results/current.json"
echo ""

echo "3. Comparando..."
python3 scripts/compare_benchmarks.py \
    results/baseline.json \
    results/current.json \
    --threshold 0.15
COMPARE_EXIT=${PIPESTATUS[0]:-$?}

echo ""
if [ "$COMPARE_EXIT" -ne 0 ]; then
  echo "Lab concluido: regressao detectada como esperado (countMatches, size>=10000)."
else
  echo "Lab concluido: nenhuma regressao detectada — revise os tamanhos de @Param."
fi
echo ""
echo "Exercicios:"
echo "  1. Reintroduza size=100 no @Param e observe se countMatches ainda mostra regressao."
echo "  2. Ajuste o threshold e observe em que ponto a regressao deixa de ser sinalizada."
echo "  3. Integre o script no GitHub Actions via .github/workflows/performance.yml."
```

**Resultado esperado (ordem de grandeza — execute para medir no seu ambiente):** para `size=10000` e `size=1000000`, `countMatches` deve mostrar uma regressão clara (delta positivo, acima de 15%) ao comparar a versão sequencial contra a paralela, já que nesses tamanhos o paralelismo tem trabalho suficiente para amortizar o overhead de despacho.

---

## 8. Casos Reais

### Caso 1 — threshold calibrado abaixo da variação natural do runner

> **Nota:** Caso composto para fins didáticos, baseado em padrões recorrentes.

Um time configurou `regression_threshold = 5%` sem medir a variação natural do runner compartilhado de CI. Um PR que na verdade *melhorava* performance em 3% foi bloqueado, porque o benchmark mostrou +6% de variação — ruído normal do runner compartilhado, não uma regressão real.

**Sintoma → hipótese → medição → causa raiz → solução → impacto:**
- *Sintoma*: PRs bloqueados com frequência, incluindo PRs que não deveriam mudar performance.
- *Hipótese inicial*: os benchmarks estavam capturando regressões reais introduzidas por dependências transitivas.
- *Medição*: 10 execuções consecutivas do mesmo commit, sem nenhuma mudança de código, mostraram variação de até 8% entre runs (runner compartilhado).
- *Causa raiz*: `regression_threshold` (5%) estava abaixo da variação natural medida (8%) — o pipeline estava, na prática, comparando ruído contra ruído.
- *Solução*: threshold recalibrado (warning 16%, regressão 32%, seguindo a fórmula da Seção 6.1) e, posteriormente, migração para runner dedicado, que reduziu a variação natural para ~4% — permitindo apertar os thresholds de volta para warning 8%/regressão 16%.
- *Lição metodológica*: um threshold nunca deve ser escolhido "a olho" — deve ser derivado da variação natural medida do ambiente exato onde o pipeline roda.

### Caso 2 — regressão de serialização só coberta por um tamanho de payload

> **Nota:** Caso composto para fins didáticos, baseado em padrões recorrentes.

Uma mudança de biblioteca de serialização estava coberta por um benchmark parametrizado apenas com `@Param({"small"})`. Para objetos pequenos, não havia diferença mensurável. Para objetos grandes (o caso dominante em produção), a nova biblioteca era 80% mais lenta — mas o benchmark nunca exercitava esse tamanho.

**Lição metodológica:** um `@Param` com um único valor testa uma reta, não uma superfície. Regressões de complexidade algorítmica ou de overhead fixo por chamada só aparecem variando a dimensão relevante (aqui, tamanho do payload) — ver Anti-pattern 3.

---

## 9. Anti-patterns

### Anti-pattern 1 — Benchmarks em runners compartilhados de CI

```yaml
# EVITAR: runner compartilhado com outros jobs
runs-on: ubuntu-latest  # máquina compartilhada, carga variável entre runs

# Variação de 20-50% entre runs -> thresholds precisam ser tão largos que
# regressões reais de 15-20% passam sem alerta.

# PREFERIR: runner dedicado, isolado, com CPU em modo performance
runs-on: [self-hosted, benchmark-dedicated]
```

### Anti-pattern 2 — Comparar scores sem considerar `scoreError`

```python
# EVITAR: comparar apenas as médias, ignorando a margem de erro
delta = (current.score - baseline.score) / baseline.score
if delta > 0.10:
    alert()  # ignora que ambos os lados podem ter +-12% de erro (IC 99,9%)!

# PREFERIR: verificar se os intervalos de confiança se sobrepõem (Seção 3.2)
# Se baseline = 100 +- 15 e current = 108 +- 14:
#   intervalo baseline: [85, 115]; intervalo current: [94, 122] -> sobrepõem
#   -> a diferença de 8% NÃO é estatisticamente significativa neste nível de confiança
```

### Anti-pattern 3 — Testar apenas um ponto do espaço de parâmetros

```java
// EVITAR: benchmark só para um tamanho de entrada
@Param({"1000"})
int size;

// PREFERIR: cobrir tamanhos pequenos, médios e grandes
@Param({"10", "1000", "100000"})
int size;
// Uma regressão de O(n) para O(n²) é invisível em size=10 e catastrófica em
// size=100000. Um overhead fixo por chamada (ex.: dispatch de parallelStream)
// pode fazer o oposto: parecer uma regressão em size=10 e ser um ganho real em
// size=100000 (ver o Lab, Seção 7).
```

### Anti-pattern 4 — Não persistir histórico de resultados

```
EVITAR: comparar sempre contra um único baseline fixo, sem trending histórico.
  Um baseline desatualizado (que não reflete otimizações legítimas já mescladas)
  gera falsos positivos indefinidamente até ser atualizado manualmente.

PREFERIR: salvar todos os resultados com timestamp/commit e manter um histórico
  consultável. Isso permite localizar o commit exato que introduziu uma
  degradação gradual (drift), que nenhum diff PR-a-PR isolado revelaria.
```

---

## 10. Checklist Operacional

**Antes de habilitar o pipeline em um repositório:**
- [ ] A variação natural do runner foi medida (10 runs do mesmo commit, sem mudanças)?
- [ ] Os thresholds de warning/regressão foram derivados dessa medição (Seção 6.1), não escolhidos arbitrariamente?
- [ ] Os benchmarks cobrem múltiplos valores de `@Param` relevantes (Anti-pattern 3)?
- [ ] O heap e as flags de GC estão fixados nos forks (`-Xms`/`-Xmx`/`-XX:+AlwaysPreTouch`)?

**Ao investigar um alerta de regressão:**
- [ ] O delta excede tanto `scoreError` combinado quanto o `noise_threshold`?
- [ ] O baseline usado é recente (reflete merges legítimos desde sua captura)?
- [ ] A regressão aparece em todos os tamanhos de `@Param`, ou só em alguns (indício de mudança de complexidade algorítmica)?

**Ao validar o próprio pipeline:**
- [ ] O código de saída do script de comparação é capturado via `PIPESTATUS`, não `$?` cru após um pipe?
- [ ] A etapa de comentário no PR tem `if: always()`, de modo que uma falha anterior não a suprima silenciosamente?
- [ ] Rodar um teste de injeção deliberada de regressão (Seção 7) e confirmar que o PR é de fato bloqueado, ponta a ponta — não apenas que o script local retorna o código certo.

---

## 11. Deep Dive

### O código de saída de um pipe, com precisão

A versão anterior deste módulo continha um erro de generalização sobre o exit code de `comando | tee arquivo`. A afirmação de que "`$?` após um pipe sempre captura o código do último comando (`tee`), então o script nunca reflete uma falha do primeiro comando" **só é verdadeira quando a opção `pipefail` do shell não está ativa**. O comportamento correto depende de qual shell e quais opções estão em vigor:

- **Sob `bash` com `set -o pipefail` ativo** (que é o caso, por padrão, dos runners `ubuntu-latest`/`macos-latest` do GitHub Actions ao executar um passo `run:` sem `shell:` explícito — o comando interno usado é `bash --noprofile --norc -eo pipefail {0}`), o código de saída do pipeline já é o do primeiro comando que falhar, não o de `tee`. Combinado com `set -e` (também ativo por padrão nesse mesmo comando), uma falha em `python3 ... | tee arquivo` faz o **script inteiro abortar naquela linha**, antes mesmo de a linha seguinte (`echo "exit_code=$?"`) ser executada — o output nunca é escrito, e a etapa do workflow termina como falha "crua", sem o diagnóstico contextualizado.
- **Sob `bash` sem `pipefail`** (é o caso documentado do bash empacotado com o Git for Windows, usado nos runners `windows-latest` quando `shell: bash` é explicitamente selecionado — o comando interno correspondente é `bash --noprofile --norc -e {0}`, sem `-o pipefail`), `$?` de fato reflete apenas o código de saída de `tee` (tipicamente `0`), então uma regressão real nunca seria refletida em `exit_code`, mesmo com o script Python retornando `1` corretamente.
- **Se alguém adicionar `continue-on-error: true`** à etapa `Compare benchmarks` (um padrão comum para "não deixar o script derrubar o job, e decidir depois via `if:`") em um ambiente com `pipefail` ativo, o efeito combinado com `set -e` volta a reproduzir o pior cenário: o script aborta antes de escrever o output, a etapa é marcada como "falhou mas o job continua", e `steps.compare.outputs.exit_code` fica **vazio** — o que faz a comparação `exit_code != '0'` na etapa "Fail if regression" avaliar como verdadeira por acidente (string vazia é diferente de `'0'`), até que alguém mude essa lógica sem entender a causa, e o gate silenciosamente pare de bloquear qualquer coisa.

A correção usada neste módulo — `echo "exit_code=${PIPESTATUS[0]}"` — não depende de nenhuma dessas condições. `PIPESTATUS` é um array do bash que guarda o código de saída de **cada** comando do último pipeline executado, independentemente de `pipefail` estar ativo. `${PIPESTATUS[0]}` é sempre o código de saída de `python3` nesse pipeline específico, em qualquer shell bash, com ou sem `-e`/`pipefail`, em qualquer runner. É a forma robusta de resolver o problema — não porque a explicação original ("sempre é o `tee`") estivesse certa em todos os casos, mas porque ela dependia de uma premissa (ausência de `pipefail`) que **nem sempre é verdadeira**, e depender dessa premissa é, por si, um risco de manutenção: uma mudança futura no shell padrão do runner, ou a adição de `continue-on-error`, pode inverter silenciosamente o comportamento do gate.

> **Insight:** este é o mesmo tipo de falha do item 27 da Lista de Caça ao Folclore do curso ("comando que lê campo inexistente e retorna vazio, silenciosamente") — aqui não é um comando lendo o arquivo errado, é um script inteiro herdando uma suposição sobre semântica de shell que é verdadeira em alguns runners e falsa em outros, sem nenhum sinal de erro visível em nenhum dos dois casos.

### Testes estatísticos alternativos

O critério de não-sobreposição de intervalos (Seção 3.2) é simples de implementar mas conservador. Para times com volume suficiente de amostras por run, um teste de Mann-Whitney U (não-paramétrico, não assume distribuição normal — relevante porque latências raramente são normalmente distribuídas) sobre as amostras brutas de cada fork, em vez de apenas média e erro agregados, produz um julgamento de significância mais bem calibrado. Isso exige exportar `-rf json` com granularidade por-iteração (não apenas o resumo `primaryMetric`), o que está fora do escopo operacional deste módulo mas é o caminho natural de evolução para pipelines maduros.

---

## 12. Exercícios

**Básico**

1. Um benchmark em `Mode.AverageTime` tem `baseline.score = 50` e `current.score = 54`. Qual o delta, e ele indica regressão ou melhoria?
2. Por que `scoreError` do JMH não deve ser interpretado como um intervalo de confiança de 95%?

**Intermediário**

3. Um pipeline usa `regression_threshold = 0.05` (5%) e a variação natural medida do runner é 12%. O que provavelmente vai acontecer com a confiabilidade desse pipeline em algumas semanas, e por quê?
4. Reescreva a linha `echo "exit_code=$?" >> $GITHUB_OUTPUT` (após um `comando | tee arquivo`) de forma que funcione corretamente tanto em um runner Linux com `pipefail` ativo quanto em um runner Windows com Git-bash sem `pipefail`.

**Avançado ("o que aconteceria se")**

5. O que aconteceria com o pipeline da Seção 6.2 se alguém adicionasse `continue-on-error: true` à etapa "Compare benchmarks" sem também revisar a lógica de `PIPESTATUS`? Descreva o efeito no gate de bloqueio de PRs.

<details>
<summary>Gabarito</summary>

1. `delta = (54 - 50) / 50 = 0,08 = +8%`. Como o modo é `AverageTime` (menor é melhor), um delta positivo indica que o tempo aumentou — candidato a regressão, sujeito ao teste de significância contra `scoreError`.

2. Porque o JMH calcula `scoreError` via `getMeanErrorAt(0.999)` internamente — é o half-width de um intervalo de confiança de 99,9%, não 95%. Tratá-lo como 95% subestima a largura real do intervalo, o que pode levar a declarar "significativa" uma diferença que ainda está dentro da variação normal ao nível de confiança correto.

3. O pipeline vai gerar falsos positivos com frequência (toda vez que a variação natural do runner, até 12%, ultrapassar o threshold de 5% sem nenhuma mudança real de performance). O time tende a começar a ignorar os alertas ("alert fatigue"), e quando uma regressão real e maior ocorrer, ela pode passar despercebida porque ninguém mais confia nos alertas do pipeline — a ferramenta perde credibilidade antes de perder a capacidade técnica de detectar.

4. `comando | tee arquivo; echo "exit_code=${PIPESTATUS[0]}" >> "$GITHUB_OUTPUT"`. `PIPESTATUS[0]` é o código de saída do primeiro comando do último pipeline executado, e essa leitura não depende de `pipefail` estar ativo ou não — funciona de forma idêntica em qualquer invocação de `bash`, com ou sem essa opção.

5. Com `continue-on-error: true`, o job não falha mais quando a etapa "Compare benchmarks" termina com código não-zero — o job continua e é reportado como bem-sucedido independentemente do conteúdo de `exit_code`, EXCETO que a etapa explícita "Fail if regression" (`if: steps.compare.outputs.exit_code != '0'`) ainda deveria capturar isso, desde que `PIPESTATUS` tenha sido usado corretamente (o que este módulo já faz). Se, além do `continue-on-error`, alguém também revertesse a captura de exit code para `$?` cru sob um shell com `pipefail` + `-e` ativos, o script abortaria antes de escrever qualquer valor em `$GITHUB_OUTPUT`; `steps.compare.outputs.exit_code` ficaria vazio (string vazia, não `'0'`); a condição `!= '0'` seria verdadeira mesmo sem regressão real, então a etapa "Fail if regression" dispararia incorretamente em TODO PR — o oposto do "nunca bloqueia": agora o pipeline bloquearia sempre, por um motivo desconectado do resultado real do benchmark. O ensinamento é que `continue-on-error` e a robustez da captura de exit code são decisões acopladas — mudar uma sem revisar a outra produz falhas silenciosas em qualquer direção.

</details>

---

## 13. Resumo Executivo

- Regression detection em CI trata benchmarks como testes com ruído, não como testes determinísticos — a lógica de comparação precisa incorporar margem de erro (`scoreError`), não apenas comparar médias.
- `scoreError` do JMH é o half-width de um intervalo de confiança de **99,9%** (`getMeanErrorAt(0.999)`), não 95% — isso torna o critério de não-sobreposição de intervalos mais conservador do que se costuma assumir.
- A convenção de sinal do delta depende do `BenchmarkMode`: para `AverageTime`/`SampleTime`, delta positivo é regressão; para `Throughput`, é o oposto. Um pipeline precisa aplicar essa convenção de forma consistente do diagrama ao código.
- Thresholds de warning/regressão devem ser derivados da variação natural medida do runner real, nunca escolhidos por convenção — um threshold abaixo da variação natural do ambiente gera ruído indefinidamente.
- Capturar o código de saída de um comando dentro de um pipe via `$?` cru é frágil e depende de `pipefail` estar ativo — `${PIPESTATUS[0]}` é a forma portável e correta, independente de shell, plataforma, ou de alguém adicionar `continue-on-error` depois.
- Um benchmark comparativo mal parametrizado pode produzir um resultado que contradiz sua própria narrativa (ex.: `parallelStream()` mais lento que a versão sequencial em entradas pequenas) — sempre calcule a expectativa antes de rodar, não só depois.
- Runners compartilhados de CI têm variação de 20-50% entre execuções, incompatível com detecção confiável de regressões de magnitude realista (10-20%) — hardware dedicado é a correção estrutural, não thresholds mais largos.

---

## 14. Próximo Módulo

Este é o último módulo do Pilar 8 (Nível 2) sobre engenharia de performance em produção. O tratamento de significância estatística introduzido aqui — intervalos de confiança, ruído de medição vs. variação de infraestrutura — é a mesma base conceitual usada nos módulos de Nível 3 que tratam de detecção de regressão em produção via monitoramento contínuo (não apenas em CI, mas em fleets vivas), onde a fonte de ruído já não é o runner de CI, mas a heterogeneidade de hosts e carga real.

### Leitura adicional canônica

- **JMH `Result.java`, código-fonte** (`github.com/openjdk/jmh`) — leitura obrigatória para confirmar `getScoreError()`/`getMeanErrorAt(0.999)` diretamente na fonte, em vez de confiar em descrições de terceiros.
- **`jmh.morethan.io`** (repositório `hlebalbau/jmh-visualizer`) — aprofundamento; visualização interativa de resultados JMH em JSON. (A versão anterior deste módulo citava `jmh-visualizer.com`, domínio que não resolve — corrigido aqui.)
- **GitHub Actions — "Workflow syntax for GitHub Actions", seção sobre `shell:` e códigos de saída** (`docs.github.com/actions`) — leitura obrigatória antes de escrever qualquer step com pipe; é a fonte primária do comportamento descrito na Seção 11.
- **GitHub Actions — Artifacts, self-hosted runners, matrix builds** (`docs.github.com/actions`) — consulta, para a mecânica de `actions/upload-artifact` e runners dedicados usada na Seção 6.2.

---

## Changelog da Reescrita

- 🔴 **Corrigida a captura de exit code do pipe.** A versão anterior usava `echo "exit_code=$?"` após `python3 ... | tee arquivo` e afirmava categoricamente que isso "sempre" captura o código do `tee` (sempre 0), tornando o gate incapaz de bloquear PRs. Essa afirmação não é universalmente verdadeira: runners `ubuntu-latest` do GitHub Actions usam `bash -eo pipefail` por padrão, o que já propaga o código de saída do `python3` através do pipe — mas a combinação com `-e` faz o script abortar antes da linha do `echo`, o que gera um problema diferente e mais sutil (perda silenciosa da etapa de comentário no PR, não ausência de bloqueio). A correção (`${PIPESTATUS[0]}`) continua sendo a certa, mas o mecanismo do defeito foi reescrito com precisão na Seção 11 (Deep Dive), evitando propagar uma generalização incorreta sobre semântica de shell.
- 🔴 **Corrigida a convenção de sinal do delta.** O diagrama original (antiga Seção 2) usava limiares negativos (`delta > -20%`) de forma incoerente com o script (que usa `delta > regression_threshold` positivo). Unificado em "delta positivo = regressão" em todo o módulo, com a ressalva de que a convenção se inverte em `Mode.Throughput` (Seção 2, Fundamentos Conceituais).
- 🔴 **Corrigido `scoreError` de "95% CI" para "99,9% CI"** nas três ocorrências (docstring do dataclass, função de significância, comentário do parser), com explicação do trade-off de conservadorismo resultante (Seção 3.1).
- 🔴 **Corrigido o laboratório (Seção 7):** o `@Param` original incluía `size=100` para um benchmark que compara `parallelStream()` com um loop sequencial — nesse tamanho, o overhead de despacho do `ForkJoinPool` pode superar o ganho de paralelismo, produzindo um resultado que contradiz a premissa do laboratório (item 26 da Lista de Caça ao Folclore). Corrigido para `{"10000", "1000000"}`, com a armadilha original documentada explicitamente como exercício avançado, em vez de silenciada.
- 🟡 **Corrigida a referência `jmh-visualizer.com`** (domínio não resolve) para `jmh.morethan.io` (repositório `hlebalbau/jmh-visualizer`).
- 🟡 **Rebaselinado o workflow de JDK 21 para JDK 25**, conforme baseline do curso (Camada 0 do meta-prompt).
- 🟡 **Adicionado `if: always()` à etapa "Comment PR"** — sem isso, uma falha anterior na etapa de comparação suprime silenciosamente o comentário diagnóstico, mesmo depois da correção do `PIPESTATUS`.
- 🟡 **Casos reais (War Stories) rotulados explicitamente** como "caso composto para fins didáticos, baseado em padrões recorrentes", conforme o Protocolo de Veracidade da Camada 8 do meta-prompt — a versão anterior os narrava sem citação nem rótulo.
- 🟡 **Estrutura migrada do template antigo de 11 seções para o template obrigatório de 14 seções** da Camada 6, com adição de bloco de metadados (pré-requisitos/tempo/pilar/nível/baseline), objetivos de aprendizagem, checkpoints intermediários (incorporados como exercícios em 3 níveis), Checklist Operacional, Deep Dive e Resumo Executivo — nenhuma dessas seções existia na versão anterior.
- 🟢 **Callouts padronizados sem prefixo de emoji**, substituindo os símbolos ✓/✗/⚠ usados anteriormente em diagramas e saídas de exemplo por texto ASCII (`REGRESSAO`, `AVISO`, `MELHORA`) — inclusive no próprio script Python, para consistência entre o texto do módulo e o código que ele ensina.
- 🟢 **Parser Python endurecido**: adicionado tratamento de erro explícito (`FileNotFoundError`, `JSONDecodeError`, arquivo sem resultados) retornando exit code 2, como a docstring original já prometia mas o código não implementava.
