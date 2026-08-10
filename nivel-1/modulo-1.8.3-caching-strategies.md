# Módulo 1.8.3 — Estratégias de Cache: Caffeine, Redis e Near-Cache

> **Pré-requisitos:** módulos 1.1.3 (Latência, Throughput e Little's Law), 1.3.1 (GC Foundations), 1.8.2 (Connection Pools e DB)
> **Tempo estimado:** 4 horas
> **Pilar:** 8 — Engenharia & Operação em Produção
> **Nível:** 1 — Foundations
> **Baseline:** OpenJDK 25 LTS (HotSpot). Caffeine 3.1+, Spring Boot 4.0.x, Spring Data Redis 3.4+/4.x, Redis 7.x, Micrometer 1.14+. Toda default citada declara a versão a que se refere.
> **Extensão:** `longo` — leia em duas sessões: seções 1–7 e depois 8–14.

---

## 1. Contexto e Motivação

### Cache é a única otimização que ataca o λ

O Módulo 1.8.2 fechou com uma observação que este começa: `L = λ × W`. Toda a caixa de ferramentas daquele módulo — transações curtas, eliminação de N+1, índices — ataca o `W`. Cache é a técnica que ataca o outro fator.

A diferença é qualitativa. Reduzir `W` torna cada operação mais barata; reduzir `λ_db` faz a operação **não acontecer**. Uma query que não é executada não consome conexão, não ocupa o planejador, não lê buffer, não gera I/O e não aparece em `pg_stat_statements`. É por isso que cache costuma ser a intervenção de maior retorno num serviço de leitura intensiva — e também por que ela é a mais perigosa quando malfeita: ela introduz uma segunda fonte de verdade.

> **Caso composto para fins didáticos**, baseado em padrões recorrentes de catálogo de produtos. Os números ilustram a mecânica da fórmula da Seção 3.1 e não correspondem a um sistema específico.

Um serviço de catálogo com latência dominada por uma query ao PostgreSQL. O banco estava corretamente indexado e as queries eram ótimas: não havia nada a otimizar na camada de banco. O que havia era uma distribuição de acesso fortemente concentrada — uma fração pequena dos produtos respondia pela maioria absoluta das requisições. Um cache in-process dimensionado para essa fração converteu a maior parte das leituras em acertos, e a carga sobre o banco caiu na mesma proporção. Nenhuma mudança de lógica de negócio, nenhum índice novo.

### Por que cache malfeito é pior que nenhum cache

Cache introduz estado duplicado. Duas fontes passam a ter versões do mesmo dado, e mantê-las coerentes é o problema que Phil Karlton descreveu como uma das duas coisas difíceis em ciência da computação — junto com nomear coisas.

Os modos de falha são especialmente insidiosos porque **nenhum deles produz uma exceção**:

| Modo de falha | Como se manifesta | Por que passa despercebido |
|---|---|---|
| **Cache stampede** | Expiração sincronizada de chaves populares dispara uma rajada de carregamentos simultâneos | O cache está "funcionando"; o pico é periódico e curto |
| **Stale data** | Usuário vê dado desatualizado | Nenhum erro é lançado; chega como ticket de suporte, não como alerta |
| **Vazamento silencioso** | Cache sem limite cresce até esgotar o heap | Latência ótima até o momento em que o GC domina |
| **Inconsistência entre instâncias** | N instâncias servem N versões diferentes do mesmo dado | O hit rate está excelente — com dados errados |

> **Insight:** os quatro compartilham uma propriedade que os torna difíceis de detectar: **um cache com defeito tem métricas melhores que um cache correto**. Sem limite de tamanho, o hit rate é maior. Sem TTL, é maior ainda. Sem invalidação, maior. Se a única métrica observada é hit rate, o sistema otimiza exatamente na direção do desastre. É por isso que a Seção 10 pede que hit rate seja monitorado **junto** com ocupação do Old Gen e idade máxima de entrada, nunca sozinho.

### Sintomas de cache mal configurado

- Ocupação do Old Gen após coleta completa com tendência de crescimento — cache sem limite efetivo.
- Histograma de latência bimodal com o modo lento no tempo da fonte — normal e esperado, mas precisa ser dimensionado, não ignorado.
- `hikaricp.connections.pending` fora de zero em horários regulares — stampede por expiração sincronizada.
- `evictionCount` do Caffeine crescendo rápido com hit rate baixo — `maximumSize` menor que o working set.
- Reclamações de dado desatualizado sem nenhum erro correspondente nos logs.

---

## 2. Fundamentos Conceituais

### 2.1 Terminologia

**Cache hit** — a requisição encontra o dado. Custo: a latência do cache (sub-microssegundo em heap; 0,2–2 ms para Redis na mesma rede).

**Cache miss** — o dado não está lá. Custo: a verificação **mais** a busca na fonte **mais** a escrita no cache. Um miss é sempre mais caro que não ter cache.

**Hit rate** — `hits / (hits + misses)`. É a métrica central, e é enganosa sozinha (ver o Insight acima).

**Cold cache** — cache vazio, logo após restart ou invalidação em massa. Todos os acessos são miss, e a carga sobre a fonte é a carga total. É o regime em que a maioria dos incidentes de cache acontece.

**Working set** — o conjunto de chaves efetivamente acessadas numa janela de tempo. Se o cache comporta o working set, o hit rate tende a 100%; se não, é a distribuição de acessos que determina o resultado (Seção 3.2).

### 2.2 Padrões de acesso

| Padrão | Quem busca na fonte | Quando usar |
|---|---|---|
| **Cache-aside** (lazy loading) | A aplicação, explicitamente, no miss | Default. Controle total sobre o que entra no cache |
| **Read-through** | O próprio cache, via loader | Quando a política de carregamento é uniforme. `LoadingCache` do Caffeine |
| **Write-through** | Escrita vai ao cache **e** à fonte, sincronamente | Consistência imediata; a latência de escrita inclui sempre a fonte |
| **Write-behind** | Escrita vai ao cache; a persistência é assíncrona | Latência de escrita baixa, ao custo de **perda de dados** se o processo morrer antes do flush |
| **Refresh-ahead** | O cache renova entradas quentes antes de expirarem | Elimina o miss observável para dados quentes. `refreshAfterWrite` do Caffeine |

> **Armadilha:** write-behind é frequentemente escolhido pela latência de escrita sem que a consequência seja declarada — se o processo cair entre a escrita no cache e o flush, os dados escritos nesse intervalo **desaparecem**, e a aplicação já respondeu "ok" ao cliente. É uma decisão de durabilidade disfarçada de decisão de performance. Só é aceitável quando a perda é tolerável por contrato (métricas, contadores, telemetria), nunca para dados transacionais.

### 2.3 Políticas de eviction

**LRU** remove o item acessado há mais tempo. É simples e barato, e tem uma vulnerabilidade estrutural: um scan — um acesso único a muitas chaves, como um relatório ou um crawler — expulsa todo o conteúdo quente, porque cada chave nova é, por definição, a mais recente.

**LFU** remove o item menos frequentemente acessado. Resiste a scans, mas acumula histórico: uma chave que foi muito popular no passado resiste à eviction mesmo depois de deixar de ser acessada.

**Window TinyLFU** (usado pelo Caffeine) combina os dois: uma janela LRU pequena admite os itens novos, e um filtro de frequência probabilístico decide se cada candidato merece entrar na região principal. Resiste a scan e se adapta a mudanças de popularidade via decaimento periódico dos contadores. Mecânica na Seção 11.1.

**TTL** não é uma política de eviction por espaço, mas por tempo, e é ortogonal às três acima — um cache normalmente usa uma de cada. TTL garante freshness ao custo de misses periódicos, e sincroniza expirações quando as entradas são criadas juntas (Seção 6.2).

> **Fonte primária:** Gil Einziger, Roy Friedman e Ben Manes, [*TinyLFU: A Highly Efficient Cache Admission Policy*](https://arxiv.org/abs/1512.00727) (2015; ACM TOS, 2017). O paper que fundamenta a política default do Caffeine, com as comparações contra LRU e ARC que justificam a escolha.

### 2.4 Os três modos de invalidação

| Modo | Consistência | Custo | Falha característica |
|---|---|---|---|
| **TTL** | Eventual, com janela = TTL | Zero código | Stampede quando TTLs sincronizam; janela de stale não controlável por evento |
| **Invalidação explícita** | Imediata na instância que escreve | Acoplamento entre o código de escrita e o de leitura | Um caminho de escrita esquecido = stale permanente |
| **Baseada em evento** (pub/sub, CDC) | Eventual rápida, tipicamente sub-segundo | Infraestrutura e operação | Evento perdido = inconsistência silenciosa, sem TTL para corrigir |

> **Insight:** os três não são alternativas excludentes — a combinação robusta é **evento como caminho rápido e TTL como rede de segurança**. O evento propaga a mudança em milissegundos; o TTL garante que, se um evento se perder, a inconsistência tem prazo de validade. Usar apenas evento troca uma janela de stale limitada por uma potencialmente infinita, que é o pior dos dois mundos.

---

## 3. Base Teórica

### 3.1 Latência efetiva

```
T_efetivo = h × T_cache + (1 − h) × (T_cache + T_fonte)
          = T_cache + (1 − h) × T_fonte

h        = hit rate
T_cache  = custo de consultar o cache (pago SEMPRE, inclusive no miss)
T_fonte  = custo de buscar na fonte
```

A segunda forma é mais reveladora: o custo do cache é pago em toda requisição, e o benefício é proporcional a `(1 − h)`.

Com `T_cache = 0,1 ms` (Caffeine) e `T_fonte = 50 ms`:

| h | T_efetivo | Ganho sobre não ter cache | Ganho marginal |
|---|---|---|---|
| 0,00 | 50,1 ms | — | — |
| 0,50 | 25,1 ms | 2,0× | — |
| 0,80 | 10,1 ms | 5,0× | +2,5× sobre h=0,50 |
| 0,95 | 2,6 ms | 19,3× | +3,9× sobre h=0,80 |
| 0,99 | 0,6 ms | 83,5× | +4,3× sobre h=0,95 |
| 0,999 | 0,15 ms | 334× | +4,0× sobre h=0,99 |

> **Insight:** o retorno **não** é decrescente — é o oposto. Cada redução do miss rate pela metade corta a latência efetiva quase pela metade, e isso continua valendo em hit rates altos. A intuição de "95% já está bom, não vale perseguir 99%" está errada em termos de latência: a diferença entre 95% e 99% é maior que a diferença entre 50% e 80%. O que decresce é o retorno em **carga sobre a fonte** por unidade de memória gasta, porque cada ponto percentual adicional exige cachear chaves progressivamente mais frias (Seção 3.2). São dois trade-offs distintos e frequentemente confundidos.

O efeito sobre a fonte é direto: `λ_fonte = λ_total × (1 − h)`. Com `h = 0,95`, o banco recebe 5% da carga. Combinando com o Módulo 1.8.2: `L = λ_db × W`, então cortar `λ_db` a um vigésimo corta as conexões necessárias na mesma proporção.

### 3.2 Distribuição de acessos e dimensionamento

Acessos a catálogos, timelines e conteúdo em geral seguem aproximadamente uma distribuição de Zipf: a frequência da k-ésima chave mais popular é proporcional a `1/k^s`, com `s` tipicamente entre 0,7 e 1,2.

A cobertura acumulada das `m` chaves mais populares num universo de `N`, para `s = 1`, é:

```
Cobertura(m) ≈ ln(m) / ln(N)      (aproximação para s = 1 e N grande)
```

Para `N = 1.000.000`, `ln(N) ≈ 13,8`:

| Cache (m) | % do universo | Cobertura estimada |
|---|---|---|
| 1.000 | 0,1% | ln(1.000)/13,8 ≈ **50%** |
| 10.000 | 1% | ln(10.000)/13,8 ≈ **67%** |
| 100.000 | 10% | ln(100.000)/13,8 ≈ **83%** |
| 500.000 | 50% | ln(500.000)/13,8 ≈ **95%** |

> **Armadilha:** os números acima são **derivados do modelo com `s = 1`**, não medidos, e a sensibilidade a `s` é grande — com `s = 0,7` a cauda é bem mais gorda e as mesmas 10.000 chaves cobrem consideravelmente menos. A regra "20% das chaves = 80% dos acessos", repetida como se fosse universal, é um caso particular. **Meça o seu `s`**: registre as chaves acessadas por uma hora, ordene por frequência e verifique se o log-log é aproximadamente linear; a inclinação é `−s`. Dimensionar cache com o `s` de outra pessoa é como dimensionar pool com o `W` de outra pessoa.

O que a tabela mostra de estruturalmente correto, e independe do valor exato de `s`: a cobertura cresce com o **logaritmo** do tamanho do cache. Dobrar o cache não dobra o hit rate; adiciona uma parcela constante. É a explicação matemática do fenômeno "cache pequeno, hit rate grande" — e também de por que os últimos pontos percentuais custam desproporcionalmente caro em memória.

### 3.3 Quando cache não compensa

```
Benefício por requisição = (1 − h_sem_cache) × T_fonte − T_cache
                         ≈ h × T_fonte          (quando T_cache << T_fonte)

Custos:
  Memória       maximumSize × tamanho_médio_da_entrada (+ overhead do cache)
  GC            objetos long-lived no Old Gen (Seção 4.2)
  Complexidade  invalidação, warm-up, coerência entre instâncias
  Risco         stale data, stampede, inconsistência
```

Duas regiões em que a decisão é clara, e a faixa intermediária em que ela exige medição:

- `h > 0,7` **e** `T_fonte > 10 ms`: compensa quase sempre. O benefício é grande e o custo de memória é modesto porque o working set é pequeno.
- `h < 0,3` **ou** `T_fonte < 1 ms`: raramente compensa. Com hit rate baixo você paga `T_cache` em toda requisição para evitar poucas idas à fonte; com fonte rápida, a economia não paga a complexidade.
- No meio: meça. O critério não é o hit rate isolado, é `h × T_fonte` comparado ao custo total — e o custo dominante costuma ser operacional, não computacional.

> **Armadilha:** um cache com `h = 0,2` e `T_fonte = 200 ms` (40 ms de economia média) pode valer mais que um com `h = 0,9` e `T_fonte = 2 ms` (1,8 ms de economia). Hit rate não é a métrica de valor — `h × T_fonte` é. Otimizar hit rate sem olhar `T_fonte` leva a cachear exatamente as coisas erradas.

### 3.4 Probabilistic Early Expiration

Para reduzir stampede sem serializar, a técnica XFetch dispara o recarregamento **antes** da expiração, com probabilidade que cresce à medida que o vencimento se aproxima:

```
Recarrega se:   now − δ · β · ln(U)  ≥  expiry           com U ~ Uniforme(0,1)

Equivalentemente, a probabilidade de disparar num acesso é:

    P = exp( −(expiry − now) / (β · δ) )

δ = tempo médio de recarga da fonte
β = fator de agressividade (β > 1 antecipa mais; β < 1 antecipa menos)
```

> **Armadilha:** a forma `P = exp(−β · (expiry − now) / δ)`, com o β no numerador, circula em vários textos e **inverte o significado do parâmetro**: com β no numerador, aumentar β *reduz* a probabilidade de recarga antecipada, o oposto de "agressividade". As duas formas coincidem em `β = 1`, que é o valor usado na maioria dos exemplos — e é por isso que o erro sobrevive. Confira contra o paper original.

Exemplo com `TTL = 60 s`, `δ = 2 s`, `β = 1,0`, faltando 3 s para expirar:

```
P = exp(−3 / (1 × 2)) = exp(−1,5) ≈ 0,22

Com 100 acessos concorrentes nesse instante, ~22 disparam recarga.
```

> **Armadilha:** 22 recargas concorrentes **não** é "zero stampede". PER é probabilístico e não coordena nada: os 22 vão à fonte ao mesmo tempo. O que ele faz é (a) espalhar o momento da recarga ao longo dos últimos segundos do TTL, em vez de concentrá-lo no instante da expiração, e (b) evitar que **todos** os acessos após a expiração encontrem miss. A magnitude do pico cai; ela não vai a zero. Quem leva a zero é o **singleflight**, que serializa as recargas concorrentes da mesma chave numa só (Seção 6.2). PER e singleflight são complementares, não alternativos: PER decide *quando* recarregar, singleflight garante que a recarga aconteça *uma vez*.

> **Fonte primária:** Andrea Vattani, Flavio Chierichetti e Keegan Lowenstein, [*Optimal Probabilistic Cache Stampede Prevention*](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf), VLDB 2015.

---

## 4. Funcionamento na JVM

### 4.1 `@Cacheable` — o proxy do Spring

```java
@Service
public class ProductService {
    @Cacheable(cacheNames = "products", key = "#id")
    public ProductDto findById(Long id) {
        return repository.findById(id).map(ProductDto::from).orElseThrow();
    }
}
```

O Spring envolve o bean num proxy (CGLIB por default no Spring Boot) que intercepta a chamada:

```java
// Aproximação do que o CacheInterceptor faz:
public ProductDto findById(Long id) {
    Object key = evaluateSpel("#id", id);                 // com key = "#id", a chave é o próprio id
    Cache cache = cacheManager.getCache("products");

    Cache.ValueWrapper hit = cache.get(key);
    if (hit != null) {
        return (ProductDto) hit.get();                    // hit: o método real NÃO é chamado
    }

    ProductDto value = invokeTarget(id);                  // miss: chama o método real
    cache.put(key, value);
    return value;
}
```

Três comportamentos que decidem se a anotação funciona:

**Self-invocation não é interceptada.** `this.findById(id)` de dentro da mesma classe chama o método diretamente, sem passar pelo proxy — nenhum cache é consultado nem populado. É o mesmo mecanismo de `@Transactional` (Módulo 1.8.2, Seção 4.2), e o mesmo remédio: bean separado ou auto-injeção.

**A chave default agrega todos os parâmetros.** Sem `key`, o `SimpleKeyGenerator` compõe uma `SimpleKey` com todos os argumentos — o que costuma ser o que se quer, mas produz chaves surpreendentes quando um argumento é um objeto sem `equals`/`hashCode` adequados.

**`null` é cacheado por default.** `@Cacheable` armazena o retorno `null`, o que é negative caching implícito (Seção 11.3) — desejável às vezes, e uma surpresa quando não é. Controle com `unless = "#result == null"`.

> **Armadilha:** `@Cacheable` e `@Transactional` interagem de forma não óbvia. Uma escrita transacional que faz `@CacheEvict` invalida o cache **antes** do commit, por default. Se a transação der rollback, o cache já foi limpo — o que é o erro *seguro* (um miss extra). Mas se o cache for repopulado por outra thread nesse intervalo, ele carrega o valor **pré-rollback correto** e tudo funciona; já `@CachePut` no mesmo cenário grava um valor que nunca foi commitado. Use `@CacheEvict(beforeInvocation = false)` (o default) e prefira evict a put em caminhos transacionais.

### 4.2 O custo de GC de um cache grande

Objetos num cache in-process são objetos Java comuns, com uma característica que importa para o coletor: eles são **long-lived por construção**. Depois de sobreviver a algumas coletas jovens, migram para o Old Gen e passam a ser trabalho de toda marcação.

```
Cache de 100.000 entradas × ~1 KB = ~100 MB de objetos vivos no Old Gen
```

Consequências no G1 (default no baseline 25):

- **Marcação concorrente mais longa.** O ciclo de marcação precisa percorrer o grafo vivo; 100 MB adicionais de objetos alcançáveis é trabalho adicional, ainda que concorrente.
- **Mixed collections menos eficientes.** O G1 escolhe regiões por razão entre lixo recuperável e custo de evacuação. Regiões densamente ocupadas por entradas de cache vivas rendem pouco e tendem a não ser escolhidas — o que é correto, mas significa que o heap útil efetivo diminui.
- **Churn de entradas gera lixo no Old Gen.** Um cache com TTL curto e alta rotatividade não apenas ocupa o Old Gen: produz lixo lá dentro, que é o tipo de lixo mais caro de recolher.

A métrica que decide é a ocupação **após coleta completa**, não a instantânea:

```bash
# Ocupação depois de cada coleta, ao longo do tempo:
-Xlog:gc,gc+heap=info:file=gc.log:time,uptime

# A ocupação pós-coleta deve ESTABILIZAR num patamar com o cache cheio.
# Se continua subindo depois de o cache atingir maximumSize, não é o cache:
# é vazamento em outro lugar.
```

> **Insight:** um cache **bounded** que estabilizou não é um problema de GC — é uma ocupação constante, e o coletor lida bem com isso. O que causa incidente é o cache **unbounded**, que é indistinguível de um vazamento porque é um vazamento. A pergunta diagnóstica não é "o cache é grande?", é "a ocupação pós-coleta estabiliza?". Um cache de 2 GB estável é mais saudável que um de 200 MB crescendo.

Quando o cache passa a competir seriamente com o heap da aplicação, as saídas são reduzir `maximumSize`, mover para fora do processo (Redis) ou mover para fora do heap (Seção 11.2).

### 4.3 Caffeine: `LoadingCache` e `AsyncLoadingCache`

```java
// Síncrono: a thread chamadora bloqueia durante o miss.
LoadingCache<Long, ProductDto> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(5))
        .recordStats()
        .build(id -> repository.findById(id).map(ProductDto::from).orElseThrow());

ProductDto dto = cache.get(productId);   // bloqueia no miss
```

O `LoadingCache` já resolve metade do problema de stampede: acessos concorrentes à **mesma chave ausente** são coalescidos — apenas um executa o loader, os demais esperam o resultado. É `ConcurrentHashMap.computeIfAbsent` por baixo, com a garantia de execução única por chave.

```java
// Assíncrono: devolve CompletableFuture imediatamente, sem bloquear a thread.
AsyncLoadingCache<Long, ProductDto> asyncCache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(5))
        .recordStats()
        // A interface funcional é AsyncCacheLoader.asyncLoad(K key, Executor executor):
        // DOIS parâmetros. Uma lambda de um argumento não compila aqui.
        .buildAsync((id, executor) -> CompletableFuture.supplyAsync(
                () -> repository.findById(id).map(ProductDto::from).orElseThrow(),
                dbExecutor));                    // pool dedicado para I/O de banco

CompletableFuture<ProductDto> future = asyncCache.get(productId);
```

> **Armadilha:** `.buildAsync(id -> CompletableFuture.supplyAsync(...))`, com lambda de **um** argumento, é o erro mais comum com `AsyncLoadingCache` e não compila. A assinatura é `CompletableFuture<? extends V> asyncLoad(K key, Executor executor)`. A sobrecarga `buildAsync(CacheLoader<K,V>)` também existe e aceita um argumento, mas o retorno dela é `V`, não `CompletableFuture<V>` — daí o erro de tipo. Use `(key, executor) -> ...`.

```java
// refreshAfterWrite: recarrega em background depois de N, sem miss observável.
Caffeine.newBuilder()
        .refreshAfterWrite(Duration.ofMinutes(4))   // recarga assíncrona a partir de 4 min
        .expireAfterWrite(Duration.ofMinutes(5))    // expiração dura aos 5 min
        .build(this::loadFromDb);
```

`refreshAfterWrite` é a defesa mais efetiva contra stampede em chaves quentes: no primeiro acesso após os 4 minutos, o valor **atual** é devolvido imediatamente e a recarga acontece em background. A chave quente nunca produz miss. Note a assimetria essencial: `refreshAfterWrite` só age **quando a chave é acessada** — uma chave fria não é recarregada e acaba expirando normalmente, que é o comportamento desejado.

> **Insight:** a combinação `refreshAfterWrite < expireAfterWrite` cria uma janela em que o valor é servido enquanto está sendo renovado. É deliberado: troca-se alguns segundos de staleness adicional pela eliminação completa do miss em chaves quentes. Se essa troca não for aceitável para o dado em questão, o problema não é de cache — é que o dado precisa de invalidação por evento.

### 4.4 Redis e serialização

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);

        // Configuração NECESSÁRIA, não opcional: sem ela o default se aplica.
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        GenericJackson2JsonRedisSerializer json = new GenericJackson2JsonRedisSerializer();
        template.setValueSerializer(json);
        template.setHashValueSerializer(json);

        template.afterPropertiesSet();
        return template;
    }
}
```

> **Armadilha:** o serializer default do `RedisTemplate` — e do `RedisCache` do Spring Cache — é o **`JdkSerializationRedisSerializer`**, não um serializer JSON. (`StringRedisTemplate` é a exceção, com `StringRedisSerializer`.) Isso significa que, sem configuração, o Redis armazena serialização Java nativa: ilegível fora da JVM, frágil a mudanças de classe (`InvalidClassException` quando o `serialVersionUID` diverge após um deploy), acoplada ao classpath e com histórico de problemas de segurança na desserialização. É exatamente o que todo material recomenda evitar — e é o que se obtém sem escrever nenhuma configuração.

Sobre a escolha do serializer:

| Serializer | Legível | Interoperável | Robusto a evolução de schema | Observação |
|---|---|---|---|---|
| `JdkSerializationRedisSerializer` (default) | Não | Não | Não | Evite explicitamente |
| `GenericJackson2JsonRedisSerializer` | Sim | Sim | Sim, com campos opcionais | Grava o tipo no JSON; permite desserializar polimórficos |
| `Jackson2JsonRedisSerializer<T>` | Sim | Sim | Sim | Tipado; **não** grava o tipo — não use com `Object.class` |
| Binário (Protobuf, Kryo) | Não | Depende | Com schema versionado | Menor e mais rápido; mais cerimônia |

> **Armadilha:** `new Jackson2JsonRedisSerializer<>(Object.class)` é uma combinação que aparece muito e falha de forma tardia. Como o tipo não é gravado, a desserialização devolve `LinkedHashMap` em vez do DTO, e o `ClassCastException` estoura no **primeiro cache hit** — que pode ser minutos depois do deploy, já em produção, e apenas para as chaves que foram populadas. Para valores heterogêneos, use `GenericJackson2JsonRedisSerializer`; para um tipo só, `Jackson2JsonRedisSerializer<ProductDto>` com o tipo concreto. (Nas versões recentes do Spring Data Redis, o construtor que recebe apenas a classe está deprecado em favor do que recebe um `ObjectMapper` explícito.)

O custo de serialização é parte de `T_cache` e não é desprezível para Redis: um objeto de alguns KB em JSON custa da ordem de centenas de microssegundos a poucos milissegundos para serializar e desserializar, contra sub-microssegundo para pegar uma referência de um cache em heap. É a razão estrutural pela qual near-cache (Seção 7) existe.

### 4.5 `SoftReference` — o cache que o GC gerencia

```java
// Um "cache" cujo tamanho é decidido pelo coletor:
Map<Long, SoftReference<ProductDto>> softCache = new ConcurrentHashMap<>();
```

`SoftReference` só é limpa quando há pressão de memória, o que soa como um cache que se ajusta sozinho. Na prática, três problemas:

**Não há política.** Sem tamanho máximo, sem TTL, sem noção de frequência. Quando o GC decide limpar, ele limpa de forma que a aplicação não controla nem prevê.

**O comportamento é tudo-ou-nada e tardio.** As referências tendem a ser limpas em massa, sob pressão, exatamente no pior momento — o que converte um problema de memória num pico de misses simultâneos.

**O mapa vaza.** As entradas `SoftReference` limpas continuam no `ConcurrentHashMap` como valores nulos; sem uma `ReferenceQueue` e uma rotina de limpeza, o mapa cresce indefinidamente mesmo com o heap sendo liberado.

> **Armadilha:** `SoftReference` não é substituto de um cache com política. Use `Caffeine` com `maximumSize` ou `maximumWeight`, que dá controle explícito, métricas e resistência a scan. O Caffeine inclusive oferece `softValues()` para quem realmente precisa dessa semântica — e a documentação dele recomenda evitá-la pelos mesmos motivos.

---

## 5. Ferramentas e Instrumentação

### 5.1 Estatísticas do Caffeine

```java
Cache<Long, ProductDto> cache = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(5))
        .recordStats()                                   // pré-requisito das métricas
        .build();

// Exposição via Micrometer (requer recordStats() acima):
CaffeineCacheMetrics.monitor(meterRegistry, cache, "products");
```

| Métrica exposta | O que responde |
|---|---|
| `cache.gets{result="hit"}` / `{result="miss"}` | Hit rate |
| `cache.size` | Tamanho atual — compare com `maximumSize` |
| `cache.evictions` | Evictions por espaço. Alta com hit rate baixo = cache pequeno demais |
| `cache.eviction.weight` | Peso evictado, quando se usa `maximumWeight` |
| `cache.loads{result="success"\|"failure"}` | Carregamentos e falhas de loader |
| `cache.load.duration` | Tempo de carga — é o `T_fonte` da Seção 3.1, medido |

```java
CacheStats stats = cache.stats();
System.out.printf("hit=%.1f%%  evictions=%d  loadAvg=%.2f ms  loadFailures=%d%n",
        stats.hitRate() * 100,
        stats.evictionCount(),
        stats.averageLoadPenalty() / 1_000_000.0,        // nanos → ms
        stats.loadFailureCount());
```

> **Insight:** `cache.load.duration` é a métrica mais subutilizada do conjunto — ela mede `T_fonte` em produção, que é a variável que a Seção 3.3 exige para decidir se o cache vale a pena. Com ela e o hit rate, o benefício `h × T_fonte` sai direto dos dados, sem estimativa. E a derivada dela no tempo é um detector precoce de degradação da fonte: `load.duration` subindo com hit rate constante significa que o banco está piorando, mesmo que a latência do endpoint ainda esteja mascarada pelo cache.

Sobre o custo de `recordStats()`: são contadores atômicos por operação de cache — uma fração da própria operação, não uma fração da CPU do processo. Como as métricas do Micrometer **dependem** de `recordStats()`, é logicamente impossível que o par custe menos que a base. Mantenha ligado em produção; se houver dúvida no seu perfil de carga, meça com JMH em vez de aceitar qualquer percentual publicado.

### 5.2 Métricas de Redis

```bash
# Hit rate do keyspace:
redis-cli info stats | grep -E "keyspace_hits|keyspace_misses|evicted_keys|expired_keys"
# hit rate = keyspace_hits / (keyspace_hits + keyspace_misses)
# ATENÇÃO: é agregado do servidor INTEIRO, misturando todos os usos do Redis.
# Para hit rate por cache, instrumente na aplicação.

# Memória e fragmentação:
redis-cli info memory | grep -E "used_memory_human|maxmemory_human|maxmemory_policy|mem_fragmentation_ratio"
# mem_fragmentation_ratio próximo de 1,0 é saudável; muito acima indica
# fragmentação; ABAIXO de 1,0 indica swap — que é o pior cenário possível.

# Latência:
redis-cli --latency-history -i 5
redis-cli slowlog get 10

# Distribuição de chaves e TTLs:
redis-cli info keyspace
# db0:keys=1847293,expires=1843102,avg_ttl=287650
# keys ≈ expires é bom: quase toda chave tem TTL.
# Uma diferença grande significa chaves imortais acumulando.
```

> **Armadilha:** `evicted_keys` crescendo significa que o Redis está descartando chaves por pressão de memória, segundo a `maxmemory-policy`. Se a política for `noeviction` (o **default**), o Redis não descarta nada — ele passa a **rejeitar escritas** com `OOM command not allowed`. Para uso como cache, configure explicitamente `allkeys-lru` ou `allkeys-lfu`; o default é pensado para uso como banco de dados, não como cache, e a diferença aparece exatamente quando a memória acaba.

```bash
# MONITOR mostra todos os comandos em tempo real. Custa caro no servidor e
# afeta TODOS os clientes — não é uma ferramenta de produção.
redis-cli monitor   # apenas dev, e por poucos segundos
```

### 5.3 Métricas de cache no Spring Boot

O Spring Boot registra métricas para os caches gerenciados pelo `CacheManager` automaticamente, desde que as estatísticas estejam habilitadas no próprio cache:

```yaml
spring:
  cache:
    cache-names: products, prices
    caffeine:
      # recordStats é habilitado NO SPEC do Caffeine — é isto que liga as métricas.
      spec: maximumSize=10000,expireAfterWrite=5m,recordStats

management:
  endpoints:
    web:
      exposure:
        include: caches, metrics, health
```

> **Armadilha:** não existe propriedade `management.metrics.cache.caffeine.enabled` — escrevê-la não produz erro e não faz nada, o que é pior que falhar. As métricas de cache do Actuator vêm do `CacheMetricsRegistrar`, que instrumenta os caches do `CacheManager` no startup; para caches criados manualmente (fora do `CacheManager`), é preciso chamar `CaffeineCacheMetrics.monitor(...)` explicitamente, como na Seção 5.1. E, sem `recordStats` no spec, o cache é registrado mas as métricas vêm zeradas.

```bash
curl -s localhost:8080/actuator/caches | jq
curl -s "localhost:8080/actuator/metrics/cache.gets?tag=cache:products&tag=result:hit" | jq
```

### 5.4 Overhead das ferramentas

| Ferramenta | Custo | Uso recomendado |
|---|---|---|
| `recordStats()` do Caffeine | Contadores atômicos por operação — fração da operação, não da CPU do processo | Sempre, em produção |
| `CaffeineCacheMetrics` do Micrometer | Leitura periódica dos contadores que `recordStats` já mantém | Sempre, em produção |
| `INFO` do Redis | Nulo — lê contadores mantidos internamente | Contínuo |
| `SLOWLOG GET` do Redis | Nulo — buffer circular em memória | Diagnóstico periódico |
| `MONITOR` do Redis | Alto; afeta todos os clientes | Somente dev, poucos segundos |
| `--latency-history` | Baixo; envia `PING` periodicamente | Diagnóstico |

Os custos acima são qualitativos de propósito: percentuais publicados sem ambiente declarado não são transferíveis entre workloads. Se o número importar para uma decisão, meça no seu perfil com JMH (Módulo 1.6.3).

---

## 6. Metodologia Prática

### 6.1 Decidir e dimensionar

```
1. QUALIFICAR o candidato
   Meça, no log de acesso de uma janela representativa:
     - distribuição de frequência por chave (e o expoente s, Seção 3.2)
     - T_fonte real (p50 e p99)
   Estime h para alguns tamanhos de cache a partir da distribuição MEDIDA.
   Decida por h × T_fonte, não por h isolado.

2. ESCOLHER a camada
   Consistência forte entre instâncias é requisito?
     └─ Sim  → L2 (Redis) obrigatório; L1 só com invalidação por evento
     └─ Não  → L1 (Caffeine) resolve, com TTL como janela de inconsistência

   Working set cabe confortavelmente no heap?
     └─ Sim  → Caffeine
     └─ Não  → Redis, ou near-cache com L1 pequeno sobre L2 grande

3. DEFINIR o TTL
   TTL = min( tolerância_do_negócio_a_dado_velho ,
              intervalo_típico_entre_mudanças_do_dado )
   Se a tolerância for menor que segundos, TTL não é o mecanismo:
   é preciso invalidação por evento, com TTL apenas como rede de segurança.

4. DIMENSIONAR
   maximumSize a partir do h alvo e da distribuição medida
   Verifique: maximumSize × tamanho_médio ≤ ~25% do heap disponível
   Se não couber: Redis, off-heap, ou um h alvo menor

5. IMPLEMENTAR com defaults seguros
   - maximumSize ou maximumWeight SEMPRE definido
   - TTL sempre definido (ou invalidação explícita comprovada por teste)
   - jitter no TTL se as entradas são criadas em lote
   - recordStats() ligado
   - valores IMUTÁVEIS (records/DTOs), nunca entidades JPA

6. VALIDAR
   - hit rate atinge a meta após o warm-up previsto
   - ocupação do Old Gen APÓS coleta estabiliza com o cache cheio
   - cache.load.duration estável
   - teste de invalidação: escreva e confirme que toda instância vê o novo valor
```

> **Insight:** o passo 6 é onde a maioria das implementações para cedo. Hit rate alto prova que o cache está sendo usado; ele não prova que o cache está **correto**. O teste que importa é o de invalidação, e ele precisa ser automatizado — escrever, ler de outra instância, verificar. Sem ele, o primeiro sinal de que a invalidação nunca funcionou chega como reclamação de cliente.

### 6.2 Prevenir stampede

Quatro mecanismos, com escopos diferentes e complementares:

**1. Jitter no TTL** — resolve expiração **sincronizada**.

```java
long ttlMs = baseTtlMs + ThreadLocalRandom.current().nextLong(baseTtlMs / 5);
```

Necessário sempre que as entradas foram criadas juntas: pré-carregamento no startup, repopulação após invalidação em massa, ou o instante seguinte a um deploy. Sem jitter, elas expiram juntas.

**2. Singleflight** — resolve concorrência **na mesma chave**.

```java
public final class SingleFlight<K, V> {

    private final ConcurrentHashMap<K, CompletableFuture<V>> inFlight =
            new ConcurrentHashMap<>();

    public V get(K key, Function<K, V> loader) {
        CompletableFuture<V> future = inFlight.computeIfAbsent(key, k ->
                CompletableFuture.supplyAsync(() -> loader.apply(k)));
        try {
            return future.join();
        } finally {
            // Remove só o future que ESTE get instalou, para não descartar
            // um carregamento novo iniciado por outra thread nesse intervalo.
            inFlight.remove(key, future);
        }
    }
}
```

O `LoadingCache` do Caffeine já faz isso para você — a menos que você use `Cache` com `getIfPresent` e populate manualmente, caso em que a coalescência se perde.

**3. `refreshAfterWrite`** — resolve o miss em chaves **quentes**, recarregando em background antes da expiração (Seção 4.3). É o mecanismo mais efetivo, e só cobre chaves que continuam sendo acessadas.

**4. Recarga escalonada em vez de invalidação em massa** — resolve o **cold cache**.

```bash
# Em vez de FLUSHALL num deploy, o que produz cold cache global e simultâneo:
# reescalone os TTLs de forma distribuída, e deixe as chaves expirarem em ondas.
redis-cli --scan --pattern "products:*" | while read -r key; do
    redis-cli expire "$key" $(( 3600 + RANDOM % 1800 )) > /dev/null
done
```

> **Armadilha:** `FLUSHALL` (ou `FLUSHDB`) num pipeline de deploy é o gerador de stampede mais eficiente que existe: ele leva o hit rate a zero instantaneamente, em todas as instâncias ao mesmo tempo, e a carga inteira cai sobre a fonte. Além disso, `FLUSHALL` em Redis com dataset grande **bloqueia o servidor** durante a liberação de memória (use `ASYNC` para evitá-lo). Se o cache precisa ser limpo por mudança de formato, versione o prefixo das chaves (`products:v2:*`) — as chaves antigas expiram sozinhas e as novas são populadas gradualmente, sem descontinuidade.

### 6.3 Diagnosticar cache em incidente

| Sintoma | Métrica que confirma | Causa provável | Correção |
|---|---|---|---|
| Old Gen pós-coleta crescendo | `-Xlog:gc,gc+heap` | Cache sem limite efetivo | `maximumSize`/`maximumWeight`; verificar se estabiliza |
| Picos periódicos de latência e de carga na fonte | `cache.gets{result=miss}` com padrão temporal | Stampede por TTL sincronizado | Jitter + `refreshAfterWrite` |
| Hit rate caindo lentamente ao longo de semanas | `cache.size` no teto, `cache.evictions` alta | Working set cresceu além do `maximumSize` | Redimensionar a partir da distribuição atual |
| Instâncias servindo valores diferentes | Comparar a mesma chave em instâncias distintas | Invalidação entre instâncias ausente ou falhando | Pub/sub, com TTL como rede de segurança |
| Latência subindo com hit rate estável | `cache.load.duration` subindo | A **fonte** degradou; o cache está mascarando | Investigar o banco (Módulo 1.8.2) |
| `cache.loads{result=failure}` alto | idem | Loader lançando exceção | Verificar se falhas estão sendo cacheadas |

> **Insight:** a penúltima linha é a mais valiosa e a menos usada. Um cache com hit rate alto **esconde** a degradação da fonte: 95% das requisições não a tocam, então a latência do endpoint mal se move enquanto o banco piora. `cache.load.duration` é a única série que enxerga a fonte através do cache — e quando ela dobra, você tem 5% do tráfego avisando sobre um problema que atingirá 100% assim que o cache esfriar por qualquer motivo. Alerte sobre ela.

---

## 7. Hands-on / Laboratório

### Objetivo

Construir um cache correto e demonstrar, com asserções automatizadas, três propriedades que distinguem um cache seguro de um perigoso: o limite de tamanho é respeitado sob carga com chaves ilimitadas; o carregamento concorrente da mesma chave é coalescido; e a invalidação propaga entre instâncias.

### Ambiente

| Requisito | Valor |
|---|---|
| SO | Linux x86-64. macOS e WSL2 funcionam |
| JDK | OpenJDK 25 (Temurin 25.0.x) |
| Framework | Spring Boot 4.0.x (ou 3.5.5+) — suporte declarado a Java 25 |
| Infra | PostgreSQL 16 e Redis 7 via Docker |
| Bibliotecas | Caffeine 3.1+, Micrometer 1.14+ |
| Hardware mínimo | 2 cores, 4 GB de RAM |
| Tempo de execução | ~10 minutos |

`docker-compose.yaml`:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: cache_lab
      POSTGRES_USER: perf
      POSTGRES_PASSWORD: perf
    ports: ["5432:5432"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U perf -d cache_lab"]
      interval: 2s
      retries: 20

  redis:
    image: redis:7
    ports: ["6379:6379"]
    command:
      - redis-server
      - --maxmemory
      - 256mb
      - --maxmemory-policy
      - allkeys-lru        # default é noeviction: rejeita escrita quando lota
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 2s
      retries: 20
```

### Previsão analítica — calcule antes de rodar

```
Latência efetiva (Seção 3.1), com T_cache = 0,1 ms e T_fonte = 45 ms:
  h = 0,85 → T_efetivo = 0,1 + 0,15 × 45 = 6,85 ms   (6,6× melhor)
  h = 0,95 → T_efetivo = 0,1 + 0,05 × 45 = 2,35 ms   (19,2× melhor)

Carga sobre o banco:
  λ_db = λ_total × (1 − h). Com h = 0,85, o banco recebe 15% da carga.

Limite de tamanho:
  Com maximumSize = 1.000 e 50.000 chaves DISTINTAS acessadas,
  estimatedSize() deve estabilizar em ~1.000 — nunca crescer indefinidamente.
  (O Caffeine pode exceder transitoriamente: a eviction é assíncrona, e
   cleanUp() força a manutenção pendente antes de medir.)

Singleflight:
  100 threads pedindo a MESMA chave ausente → o loader executa 1 vez.
```

> **Medido:** os valores acima são **derivados** da fórmula da Seção 3.1 e da mecânica do Caffeine, não colhidos de uma execução. Os testes abaixo transformam cada afirmação numa asserção.

### ❌ Defeito 1 — cache sem limite, com entidade mutável e sem invalidação

```java
@Service
public class ProductServiceBad {

    // (1) sem maximumSize → cresce até o heap acabar
    // (2) sem TTL         → nada expira
    // (3) sem recordStats → nenhuma visibilidade
    private final Cache<Long, Product> cache = Caffeine.newBuilder().build();

    private final ProductRepository repository;

    ProductServiceBad(ProductRepository repository) { this.repository = repository; }

    public Product getProduct(Long id) {
        // (4) cacheia a ENTIDADE JPA — objeto mutável, compartilhado por referência
        return cache.get(id, key -> repository.findById(key).orElseThrow());
    }

    public void updatePrice(Long id, BigDecimal newPrice) {
        Product p = repository.findById(id).orElseThrow();
        p.setPrice(newPrice);
        repository.save(p);
        // (5) sem invalidação: o cache serve o preço antigo indefinidamente
    }
}
```

Os cinco defeitos, e por que cada um é pior do que parece:

**Sem `maximumSize`**, o cache é indistinguível de um vazamento. Com chaves de alta cardinalidade, o crescimento é linear no número de chaves distintas vistas desde o startup.

**Sem TTL**, a única forma de o dado ser atualizado é invalidação explícita — que o defeito (5) não faz.

**Sem `recordStats()`**, não há hit rate, nem `cache.load.duration`, nem contagem de eviction. O cache é uma caixa preta.

**Cachear a entidade JPA** é o mais sutil. A entidade é mutável e o cache guarda a **referência**: qualquer código que obtenha o objeto e chame um setter altera o conteúdo do cache, sem passar por `put`. Pior, se a entidade estiver gerenciada, o dirty checking pode persistir a alteração no commit — ou não persistir, deixando cache e banco divergentes na direção oposta.

**Sem invalidação após escrita**, cache e banco divergem no momento exato da escrita, e nada os reconcilia.

### ✅ Correção — cache completo

```java
package com.example.cachelab.product;

import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.Expiry;
import com.github.benmanes.caffeine.cache.LoadingCache;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.binder.cache.CaffeineCacheMetrics;
import org.checkerframework.checker.nullness.qual.NonNull;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Duration;
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;

@Service
public class ProductService {

    private static final Duration BASE_TTL = Duration.ofMinutes(5);
    private static final long JITTER_MS = 60_000;          // ±60 s

    private final LoadingCache<Long, ProductDto> cache;
    private final ProductRepository repository;

    public ProductService(ProductRepository repository, MeterRegistry meterRegistry) {
        this.repository = repository;

        this.cache = Caffeine.newBuilder()
                .maximumSize(5_000)                        // limite explícito
                .expireAfter(jitteredExpiry())             // TTL com jitter
                .refreshAfterWrite(Duration.ofMinutes(4))  // recarga antes de expirar
                .recordStats()                             // métricas
                .build(this::loadDto);                     // LoadingCache: coalesce por chave

        CaffeineCacheMetrics.monitor(meterRegistry, cache, "products");
    }

    public ProductDto getProduct(Long id) {
        return cache.get(id);
    }

    public void updatePrice(Long id, BigDecimal newPrice) {
        Product entity = repository.findById(id).orElseThrow();
        entity.setPrice(newPrice);
        repository.save(entity);

        // Invalidação após a escrita. Preferimos invalidate a put:
        // put grava um valor que ainda pode ser desfeito por rollback;
        // invalidate no máximo custa um miss.
        cache.invalidate(id);
    }

    private ProductDto loadDto(Long id) {
        return repository.findById(id)
                .map(ProductDto::from)
                .orElseThrow(() -> new ProductNotFoundException(id));
    }

    /**
     * Jitter aplicado na CRIAÇÃO: entradas criadas juntas (pré-carregamento,
     * repopulação após deploy) recebem prazos diferentes e não expiram em bloco.
     * Na atualização e na leitura, o prazo restante é preservado.
     */
    private static Expiry<Long, ProductDto> jitteredExpiry() {
        return new Expiry<>() {
            @Override
            public long expireAfterCreate(@NonNull Long key, @NonNull ProductDto value,
                                          long currentTime) {
                long jitter = ThreadLocalRandom.current()
                        .nextLong(-JITTER_MS, JITTER_MS + 1);
                return TimeUnit.MILLISECONDS.toNanos(BASE_TTL.toMillis() + jitter);
            }

            @Override
            public long expireAfterUpdate(@NonNull Long key, @NonNull ProductDto value,
                                          long currentTime, long currentDuration) {
                return currentDuration;
            }

            @Override
            public long expireAfterRead(@NonNull Long key, @NonNull ProductDto value,
                                        long currentTime, long currentDuration) {
                return currentDuration;
            }
        };
    }
}
```

```java
// Valor IMUTÁVEL: nenhum caminho de mutação existe.
public record ProductDto(Long id, String name, BigDecimal price, String category) {
    public static ProductDto from(Product entity) {
        return new ProductDto(entity.getId(), entity.getName(),
                              entity.getPrice(), entity.getCategory());
    }
}
```

> **Armadilha:** `expireAfter(Expiry)` e `expireAfterWrite(Duration)` são **mutuamente exclusivos** no Caffeine — configurar os dois lança `IllegalStateException` no `build()`. `refreshAfterWrite` pode conviver com qualquer um dos dois, e deve ser menor que o TTL, ou nunca dispara.

### ✅ Near-cache: Caffeine (L1) sobre Redis (L2)

```java
@Service
public class NearCacheProductService {

    private static final Duration L1_TTL   = Duration.ofSeconds(30);
    private static final Duration L2_TTL   = Duration.ofMinutes(5);
    private static final String   CHANNEL  = "cache:invalidate:product";
    private static final String   PREFIX   = "product:";

    private final Cache<Long, ProductDto> l1;
    private final RedisTemplate<String, ProductDto> redis;
    private final ProductRepository repository;
    private final Counter l1Hits, l2Hits, dbHits;

    public NearCacheProductService(RedisTemplate<String, ProductDto> redis,
                                   ProductRepository repository,
                                   MeterRegistry registry) {
        this.redis = redis;
        this.repository = repository;
        this.l1 = Caffeine.newBuilder()
                .maximumSize(2_000)
                .expireAfterWrite(L1_TTL)      // L1 curto: é camada de velocidade
                .recordStats()
                .build();
        CaffeineCacheMetrics.monitor(registry, l1, "products-l1");

        // Métricas SEPARADAS por camada: um hit rate agregado esconde
        // se o L1 está funcionando ou se tudo está indo ao Redis.
        this.l1Hits = registry.counter("nearcache.hits", "layer", "l1");
        this.l2Hits = registry.counter("nearcache.hits", "layer", "l2");
        this.dbHits = registry.counter("nearcache.hits", "layer", "db");
    }

    public ProductDto getProduct(Long id) {
        ProductDto dto = l1.getIfPresent(id);
        if (dto != null) { l1Hits.increment(); return dto; }

        try {
            dto = redis.opsForValue().get(PREFIX + id);
            if (dto != null) {
                l1.put(id, dto);
                l2Hits.increment();
                return dto;
            }
        } catch (RedisConnectionFailureException e) {
            // Degradação graciosa: Redis indisponível NÃO derruba o serviço.
            // A causa é preservada no log, não engolida.
            log.warn("Redis indisponível; caindo para o banco", e);
        }

        dto = repository.findById(id).map(ProductDto::from).orElseThrow();
        dbHits.increment();

        try {
            redis.opsForValue().set(PREFIX + id, dto, L2_TTL);
        } catch (RedisConnectionFailureException e) {
            log.warn("Falha ao popular o L2; seguindo apenas com L1", e);
        }
        l1.put(id, dto);
        return dto;
    }

    /** Invalida as duas camadas locais e avisa as demais instâncias. */
    public void invalidate(Long id) {
        l1.invalidate(id);
        redis.delete(PREFIX + id);
        redis.convertAndSend(CHANNEL, id.toString());
    }

    void invalidateLocalOnly(Long id) {   // chamado pelo listener de pub/sub
        l1.invalidate(id);
    }
}
```

```java
@Component
public class ProductInvalidationListener implements MessageListener {

    private final NearCacheProductService service;

    ProductInvalidationListener(NearCacheProductService service) {
        this.service = service;
    }

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String body = new String(message.getBody(), StandardCharsets.UTF_8);
        try {
            service.invalidateLocalOnly(Long.valueOf(body.replace("\"", "")));
        } catch (NumberFormatException e) {
            // Falha rápido e visível: mensagem malformada indica bug de publicação.
            throw new IllegalStateException("payload de invalidação inválido: " + body, e);
        }
    }
}

@Configuration
class RedisPubSubConfig {
    @Bean
    RedisMessageListenerContainer container(RedisConnectionFactory factory,
                                            ProductInvalidationListener listener) {
        var container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(listener,
                new ChannelTopic("cache:invalidate:product"));
        return container;
    }
}
```

> **Armadilha:** o pub/sub do Redis é **fire-and-forget**, sem persistência nem confirmação. Uma instância desconectada no instante da publicação **perde** a mensagem e continua servindo o valor antigo do L1 até o TTL. Por isso o L1 precisa de um TTL curto mesmo com pub/sub: o evento é o caminho rápido, o TTL é a rede de segurança que limita o dano quando ele falha. Se a garantia precisar ser mais forte, o mecanismo é um log durável (Kafka) ou CDC, não pub/sub.

### Verificação — asserções, não inspeção visual

```java
@SpringBootTest
class CacheBehaviourTest {

    @Test
    void limiteDeTamanhoEhRespeitadoComChavesIlimitadas() {
        Cache<Long, String> cache = Caffeine.newBuilder()
                .maximumSize(1_000)
                .recordStats()
                .build();

        for (long i = 0; i < 50_000; i++) {
            cache.get(i, k -> "v" + k);
        }
        cache.cleanUp();   // força a manutenção pendente: a eviction é assíncrona

        assertThat(cache.estimatedSize()).isLessThanOrEqualTo(1_000);
        assertThat(cache.stats().evictionCount()).isGreaterThan(48_000);
    }

    @Test
    void loadingCacheCoalesceCarregamentosConcorrentesDaMesmaChave() throws Exception {
        AtomicInteger loaderCalls = new AtomicInteger();
        CountDownLatch start = new CountDownLatch(1);

        LoadingCache<Long, String> cache = Caffeine.newBuilder()
                .maximumSize(100)
                .build(key -> {
                    loaderCalls.incrementAndGet();
                    Thread.sleep(200);          // simula uma fonte lenta
                    return "v" + key;
                });

        int threads = 100;
        var pool = Executors.newVirtualThreadPerTaskExecutor();
        var futures = IntStream.range(0, threads)
                .mapToObj(i -> pool.submit(() -> {
                    start.await();
                    return cache.get(42L);
                }))
                .toList();

        start.countDown();
        for (var f : futures) {
            assertThat(f.get(10, TimeUnit.SECONDS)).isEqualTo("v42");
        }
        pool.close();

        // A propriedade central: 100 acessos concorrentes, 1 execução do loader.
        assertThat(loaderCalls.get()).isEqualTo(1);
    }

    @Test
    void jitterDistribuiAsExpiracoes() {
        // Entradas criadas no MESMO instante devem receber prazos DIFERENTES.
        var expiry = ProductService.jitteredExpiryForTest();
        Set<Long> prazos = LongStream.range(0, 200)
                .map(i -> expiry.expireAfterCreate(i, sampleDto(), 0L))
                .boxed()
                .collect(Collectors.toSet());

        // Sem jitter, todos os 200 prazos seriam idênticos.
        assertThat(prazos).hasSizeGreaterThan(150);
    }
}
```

```java
@SpringBootTest
@Testcontainers
class InvalidationPropagationTest {

    @Container static final GenericContainer<?> redis =
            new GenericContainer<>("redis:7").withExposedPorts(6379);

    @Autowired NearCacheProductService instanceA;
    @Autowired NearCacheProductService instanceB;   // segundo bean, simulando outra instância

    @Test
    void invalidacaoPropagaParaOL1DasDemaisInstancias() {
        Long id = seedProduct(new BigDecimal("100.00"));

        assertThat(instanceA.getProduct(id).price()).isEqualByComparingTo("100.00");
        assertThat(instanceB.getProduct(id).price()).isEqualByComparingTo("100.00");

        updatePriceInDatabase(id, new BigDecimal("89.90"));
        instanceA.invalidate(id);                   // publica no canal

        // Aguarda a propagação por CONDIÇÃO, não por sleep fixo:
        await().atMost(Duration.ofSeconds(2)).untilAsserted(() ->
                assertThat(instanceB.getProduct(id).price())
                        .isEqualByComparingTo("89.90"));
    }
}
```

### Critérios de sucesso — mensuráveis

| # | Critério | Como medir | Esperado |
|---|---|---|---|
| 1 | O limite de tamanho é respeitado | `estimatedSize()` após `cleanUp()`, com 50.000 chaves distintas | ≤ 1.000 |
| 2 | A eviction acontece de fato | `stats().evictionCount()` | > 48.000 |
| 3 | Carregamentos concorrentes são coalescidos | contador no loader, com 100 threads na mesma chave | exatamente 1 |
| 4 | O jitter distribui as expirações | prazos distintos entre 200 entradas criadas juntas | > 150 valores distintos |
| 5 | A invalidação propaga entre instâncias | preço lido na instância B após invalidar na A | novo valor em < 2 s |
| 6 | O cache não vaza | ocupação do Old Gen pós-coleta com o cache cheio | estabiliza num patamar |

```bash
# Critério 6: rode a aplicação sob carga com chaves aleatórias por 10 minutos e
# verifique que a ocupação PÓS-COLETA estabiliza em vez de crescer.
-Xlog:gc,gc+heap=info:file=gc.log:time,uptime
grep "Pause Young" gc.log | tail -30
```

### Extensões

1. Remova `maximumSize` do cache do critério 1 e observe `estimatedSize()` crescer sem limite. Meça quanto tempo leva para o heap de 512 MB acabar.
2. Troque o `LoadingCache` por `Cache` com `getIfPresent` + `put` manual e rode o teste do critério 3: ele passa a falhar, porque a coalescência por chave se perde.
3. Suba duas instâncias, pare o container do Redis e verifique que ambas continuam servindo do L1 e do banco — degradação graciosa. Reinicie o Redis e confirme a recuperação.

---

## 8. Casos Reais

> Os dois casos abaixo são **compostos para fins didáticos**, montados a partir de padrões recorrentes de incidente com cache. Os números são internamente consistentes e derivados da mecânica descrita, mas não correspondem a um sistema específico.

### Caso 1 — `FLUSHALL` no pipeline de deploy

**Sintoma.** Minutos após um deploy de rotina, a CPU do banco saturou, o pool de conexões esgotou e a taxa de erro subiu para dois dígitos. O incidente durou o tempo de o cache reaquecer e se resolveu sozinho, sem intervenção.

**Hipótese.** A autorresolução e a coincidência com o deploy apontam para cold cache, não para degradação do banco. A pergunta é o que zerou o cache.

**Medição.**

```bash
# Redis logo após o deploy:
redis-cli info stats | grep -E "keyspace_hits|keyspace_misses"
# hit rate praticamente zero, coincidindo com o horário do deploy
```

```
Aritmética do incidente:
  λ_total       = 2.000 req/s (carga do horário)
  h em regime   = 0,95  →  λ_db normal = 2.000 × 0,05 = 100 queries/s
  h após FLUSHALL = 0   →  λ_db = 2.000 queries/s
  Capacidade do banco medida em teste de carga: ~600 queries/s

  ρ = 2.000 / 600 ≈ 3,3   →  instável por um fator de 3,3×
  Pelo Módulo 1.8.2, com W_db ≈ 10 ms: L = 2.000 × 0,010 = 20 conexões
  necessárias, contra um pool de 20 — no limite exato, sem margem nenhuma
  para a latência que a saturação do banco imediatamente produziu.
```

O ponto que a conta revela: o sistema estava dimensionado para **5%** da sua carga de leitura. O cache não era uma otimização — era um componente estrutural, sem o qual o sistema não funcionava. E o pipeline de deploy o desligava a cada release.

**Causa raiz.** Um passo de `FLUSHALL` no pipeline, adicionado meses antes para "garantir cache limpo" após uma mudança de formato de serialização. O passo permaneceu depois que a necessidade passou. Ele nunca causou incidente porque, até então, os deploys aconteciam em janelas de baixo tráfego.

**Solução.**

```
1. Remover o FLUSHALL do pipeline.
2. Para mudanças de formato, versionar o prefixo das chaves (products:v2:*):
   as chaves antigas expiram sozinhas e as novas populam gradualmente,
   sem descontinuidade e sem coordenação.
3. Jitter no TTL, para que a repopulação gradual não recrie sincronia.
4. Alerta sobre hit rate abaixo do baseline, e não apenas sobre latência —
   o hit rate cai ANTES de a latência subir.
```

**Lição metodológica.** Um sistema que depende do cache para funcionar tem o cache como componente de disponibilidade, não de performance — e precisa ser tratado como tal no runbook, no pipeline e no plano de capacidade. A pergunta a fazer sobre qualquer cache é: *se ele esvaziar agora, o que acontece?* Se a resposta for "indisponibilidade", então o cache não é uma otimização e não pode ser esvaziado por um passo de script.

---

### Caso 2 — Near-cache servindo preço antigo durante promoção

**Sintoma.** Durante uma promoção por tempo limitado, clientes relatavam ver preços diferentes ao recarregar a página, e alguns pedidos foram processados com o preço anterior. O hit rate do cache estava excelente durante todo o período.

**Hipótese.** Divergência **entre instâncias**, não entre cache e banco: os relatos variavam com o recarregamento, o que aponta para o balanceador distribuindo entre instâncias com estados diferentes.

**Medição.**

```bash
# O Redis tinha o valor novo:
redis-cli get "product:12345"
# → preço atualizado

# Mas instâncias distintas respondiam valores distintos para a mesma chave:
for host in app-1 app-2 app-3; do
    curl -s "http://$host:8080/api/products/12345" | jq -r '"'"'\(.price) \(.instance)'"'"'
done
# → duas respostas com o preço antigo, uma com o novo
```

O L2 estava correto e o L1 de algumas instâncias, não. Isso localiza o defeito com precisão: a atualização chegou ao Redis e não chegou aos caches locais.

**Causa raiz.** O serviço de atualização de preços escrevia no banco e no Redis, mas não havia nenhum mecanismo de invalidação do L1. Cada instância continuava servindo o L1 até o TTL local vencer. Com TTL de L1 de 5 minutos e uma promoção de 10 minutos, metade da janela promocional foi servida com dados errados por parte da frota.

**Solução.** Invalidação por pub/sub, com dois cuidados que a versão ingênua não tinha:

```java
@Service
public class PriceUpdateService {

    private final ProductRepository repository;
    private final RedisTemplate<String, Object> redis;
    private final ApplicationEventPublisher events;

    @Transactional
    public void updatePrice(Long productId, BigDecimal newPrice) {
        repository.updatePrice(productId, newPrice);
        // Publica um evento de aplicação; a propagação externa acontece
        // APÓS o commit, não dentro da transação.
        events.publishEvent(new PriceChanged(productId));
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void propagate(PriceChanged event) {
        String key = "product:" + event.productId();
        redis.delete(key);                                    // invalida o L2
        redis.convertAndSend("cache:invalidate:product",       // invalida o L1 da frota
                             event.productId().toString());
    }
}
```

**Por que a propagação precisa ser após o commit.** Escrever no Redis dentro da transação cria um dual write: se o commit falhar depois do `delete`, o Redis já foi invalidado (custo baixo — um miss) mas, pior, se o código usasse `set` em vez de `delete`, o Redis passaria a servir um valor que **nunca foi commitado**. Com `AFTER_COMMIT`, a propagação só acontece se a escrita foi de fato persistida.

**E por que o TTL curto do L1 continua necessário.** O pub/sub do Redis não tem entrega garantida. Uma instância que esteja reconectando no instante da publicação perde o evento. O TTL do L1 é o que limita o dano nesse caso — e por isso ele deve ser dimensionado pela tolerância do negócio ao pior caso, não pelo caso comum.

**Lição metodológica.** Hit rate alto com dados errados é o pior estado possível de um cache, e nenhuma métrica de cache o detecta — hit rate, eviction e load duration estavam todos ótimos. O único teste que pega isso é o de **propagação**: escrever, ler de outra instância, verificar. Ele precisa ser automatizado e rodar em CI, como o `InvalidationPropagationTest` da Seção 7. Caso contrário, a primeira detecção é sempre um cliente.

---

## 9. Anti-patterns

### 1. Cachear entidade JPA mutável

```java
// RUIM: a entidade é mutável e o cache guarda a REFERÊNCIA.
Cache<Long, Product> cache = Caffeine.newBuilder().maximumSize(1_000).build();
Product p = cache.get(id, productRepo::findById);
p.setDiscount(new BigDecimal("0.20"));   // altera o objeto DENTRO do cache
```

Qualquer código com a referência altera o conteúdo do cache sem passar por `put`. E, se a entidade estiver gerenciada, o dirty checking pode persistir a mudança no commit — ou não persistir, deixando cache e banco divergentes.

**Correto:** cachear DTOs imutáveis (`record`), convertidos na fronteira. Nenhum caminho de mutação existe.

### 2. Cache sem limite

```java
// RUIM: cresce com o número de chaves distintas vistas desde o startup.
Cache<String, byte[]> cache = Caffeine.newBuilder().build();

// CORRETO: limite por PESO quando as entradas têm tamanhos muito diferentes.
Cache<String, byte[]> cache = Caffeine.newBuilder()
        .maximumWeight(200L * 1024 * 1024)                  // 200 MB
        .weigher((String url, byte[] bytes) -> bytes.length)
        .expireAfterWrite(Duration.ofMinutes(10))
        .recordStats()
        .build();
```

`maximumSize` conta entradas e assume que elas têm custo semelhante. Quando o tamanho varia por ordens de grandeza — respostas HTTP, listas, documentos — `maximumWeight` é o controle correto, porque é a memória que importa, não a contagem.

### 3. `@Cacheable` em chamada interna

```java
@Service
public class ProductService {
    @Cacheable(cacheNames = "products", key = "#id")
    public ProductDto getProduct(Long id) { /* ... */ }

    public List<ProductDto> getBatch(List<Long> ids) {
        return ids.stream()
                  .map(this::getProduct)     // this → não passa pelo proxy → sem cache
                  .toList();
    }
}
```

O mesmo mecanismo de `@Transactional` (Módulo 1.8.2, Seção 4.2). Nenhum erro é lançado; o cache simplesmente nunca é consultado.

**Correto:** extrair o método cacheado para um bean separado, ou injetar a si mesmo (`@Autowired @Lazy ProductService self`) e chamar via `self`. A extração é mais legível e não depende de proxy circular.

### 4. TTL sem jitter em entradas criadas em lote

```java
// RUIM: 10.000 entradas pré-carregadas com o mesmo prazo expiram juntas.
for (Product p : allProducts) {
    cache.put(p.getId(), ProductDto.from(p));      // mesmo instante, mesmo TTL
}

// CORRETO: jitter na criação (ver a implementação de Expiry na Seção 7).
```

O jitter não é necessário quando as entradas entram naturalmente, uma a uma, ao longo do tempo — elas já estão dessincronizadas. Ele é necessário exatamente quando entram juntas: pré-carregamento, repopulação pós-deploy, recuperação após invalidação em massa.

### 5. Cachear operação com efeito colateral

```java
// RUIM: @Cacheable numa operação que CRIA algo.
@Cacheable(cacheNames = "orderCreation", key = "#request.idempotencyKey")
public Order createOrder(CreateOrderRequest request) {
    return orderRepository.save(new Order(request));
}
// Num hit, o pedido NÃO é criado e o cache afirma que foi.
// O cache virou a fonte de verdade de um fato que só o banco pode atestar.
```

**Correto:** idempotência é responsabilidade do armazenamento durável — uma tabela de chaves de idempotência com constraint única. Cache pode acelerar a **consulta** a essa tabela, nunca substituí-la.

### 6. Tratar hit rate como métrica de qualidade

Um cache sem limite, sem TTL e sem invalidação tem o **melhor** hit rate possível. Otimizar hit rate isoladamente leva exatamente na direção do cache mais perigoso.

**Correto:** hit rate sempre junto de três outras séries — ocupação do Old Gen após coleta (o cache está limitado?), `cache.load.duration` (a fonte está saudável?) e um teste de propagação de invalidação em CI (o cache está correto?).

### 7. Cachear sem medir `T_fonte`

Cachear algo que custa 0,5 ms adiciona complexidade, risco de staleness e consumo de memória em troca de quase nada. O critério é `h × T_fonte` (Seção 3.3), e `T_fonte` precisa ser medido — `cache.load.duration` dá isso de graça depois que o cache existe, mas antes disso é preciso instrumentar a fonte.

---

## 10. Checklist Operacional

**Antes de implementar**
- [ ] `T_fonte` **medido** (p50 e p99), não estimado
- [ ] Distribuição de acessos medida, com o expoente de Zipf estimado dos dados reais
- [ ] `h` projetado a partir dessa distribuição, para o `maximumSize` pretendido
- [ ] Decisão tomada por `h × T_fonte`, não por `h` isolado
- [ ] `maximumSize` ou `maximumWeight` definido — `maximumWeight` se o tamanho das entradas varia muito
- [ ] `maximumSize × tamanho_médio` ≤ ~25% do heap disponível
- [ ] TTL definido a partir da tolerância do negócio a dado velho
- [ ] Jitter no TTL se as entradas são criadas em lote
- [ ] Valores são DTOs imutáveis, nunca entidades JPA
- [ ] `recordStats()` (ou `recordStats` no spec do Spring) ligado
- [ ] Estratégia de invalidação definida **e** com teste automatizado

**Monitoramento em produção**
- [ ] Hit rate, com alerta relativo ao **baseline** do próprio serviço, não a um número universal
- [ ] `cache.evictions` — alta com hit rate baixo significa cache pequeno demais
- [ ] `cache.load.duration` — **alerta sobre a derivada**: é o detector precoce de degradação da fonte
- [ ] `cache.loads{result="failure"}` — loader falhando
- [ ] Ocupação do Old Gen **após coleta** — deve estabilizar, não crescer
- [ ] Redis: `maxmemory-policy` explicitamente configurada (o default `noeviction` rejeita escritas)
- [ ] Redis: `evicted_keys` e `mem_fragmentation_ratio` (abaixo de 1,0 indica swap)

**Near-cache (L1 + L2)**
- [ ] Invalidação entre instâncias implementada (pub/sub, Kafka ou CDC)
- [ ] TTL do L1 **curto**, como rede de segurança para eventos perdidos
- [ ] `TTL_L1 < TTL_L2`
- [ ] Métricas separadas por camada (L1, L2, fonte) — um hit rate agregado esconde qual camada está funcionando
- [ ] Degradação graciosa testada: com o L2 fora, o serviço continua respondendo
- [ ] Teste de propagação de invalidação rodando em CI

**Diagnóstico de incidente**
- [ ] Old Gen pós-coleta crescendo → cache sem limite efetivo
- [ ] Picos periódicos de miss e de carga na fonte → stampede por TTL sincronizado
- [ ] Hit rate caindo lentamente → working set cresceu além do `maximumSize`
- [ ] Valores divergentes entre instâncias → invalidação entre instâncias falhando
- [ ] `load.duration` subindo com hit rate estável → a fonte degradou; o cache está mascarando
- [ ] Hit rate zero e súbito → cold cache: restart, `FLUSHALL` ou expiração em bloco

---

## 11. Deep Dive

### 11.1 Window TinyLFU — como o Caffeine decide o que entra

O problema que o W-TinyLFU resolve: LRU é vulnerável a scan (um acesso único a muitas chaves expulsa tudo o que é quente), e LFU é vulnerável a envelhecimento (uma chave popular no passado resiste indefinidamente). A solução é separar **admissão** de **eviction**.

```
Estrutura (frações default do Caffeine):

  Window (1% do total)   → LRU. Todo item NOVO entra aqui.
  Main   (99% do total)  → SLRU, dividido internamente:
        Probation (20% da main)  → recém-admitidos, candidatos a eviction
        Protected (80% da main)  → itens que foram acessados de novo

Fluxo de admissão:
  1. Item novo entra na Window.
  2. Quando a Window enche, o item mais antigo dela é o CANDIDATO.
  3. O candidato disputa com a VÍTIMA (o mais antigo da Probation):
       se freq(candidato) > freq(vítima)  → candidato entra, vítima sai
       caso contrário                     → candidato é descartado
  4. Item na Probation que é acessado de novo é promovido a Protected.
```

O passo 3 é o que confere resistência a scan: uma chave vista pela primeira vez tem frequência estimada 1 e perde a disputa contra qualquer chave quente. Um scan de um milhão de chaves distintas não desloca nada — ele passa pela Window e é descartado na porta da Main.

A frequência é estimada por um **CountMinSketch** de contadores de 4 bits:

```
Estrutura: uma tabela de long[], vista como contadores de 4 bits,
           com 4 funções de hash por chave.

increment(key): incrementa as 4 posições (saturando em 15)
frequency(key): devolve o MÍNIMO das 4 posições
                (o mínimo limita o erro por colisão: uma colisão só
                 pode INFLAR um contador, então o menor é o mais confiável)

Envelhecimento: quando o número de incrementos atinge ~10 × maximumSize,
                TODOS os contadores são divididos por 2.
                Isso mantém a estimativa adaptativa: popularidade antiga
                decai, e a estrutura acompanha mudanças de padrão.
```

O custo total é da ordem de um byte por entrada do cache, para uma estimativa de frequência com erro pequeno — bem mais barato que manter contadores exatos.

> **Insight:** o Caffeine ainda ajusta dinamicamente o tamanho da Window (o "adaptive" do W-TinyLFU), medindo o hit rate e deslocando capacidade entre Window e Main. Cargas dominadas por recência ganham Window maior; cargas dominadas por frequência ganham Main maior. É por isso que, na prática, o Caffeine raramente perde para um LRU bem ajustado mesmo em cargas que deveriam favorecer o LRU.

> **Fonte primária:** Einziger, Friedman & Manes, [*TinyLFU: A Highly Efficient Cache Admission Policy*](https://arxiv.org/abs/1512.00727), e a [documentação de Efficiency do Caffeine](https://github.com/ben-manes/caffeine/wiki/Efficiency), com traces reais comparando as políticas.

### 11.2 Cache fora do heap

Quando o cache é grande o bastante para que o custo de GC seja o fator dominante, há três saídas, com trade-offs distintos.

**Redis ou Memcached (out-of-process).** O cache sai do heap e do processo. Ganha-se compartilhamento entre instâncias e sobrevivência a restart; paga-se serialização e rede a cada acesso — `T_cache` sai de sub-microssegundo para a casa do milissegundo.

**Off-heap no mesmo processo.** A memória fica fora do heap Java, então o coletor não a percorre. O custo é serialização para atravessar a fronteira.

```xml
<!-- Ehcache 3 com tier off-heap: -->
<cache alias="bigCache">
    <heap unit="entries">10000</heap>
    <offheap unit="MB">2048</offheap>
</cache>
```

```java
// Chronicle Map: mapa off-heap, opcionalmente persistido em arquivo mapeado.
ChronicleMap<Long, ProductDto> offHeap = ChronicleMap
        .of(Long.class, ProductDto.class)
        .entries(1_000_000)
        .averageValueSize(1024)
        .create();
```

> **Específico de versão:** bibliotecas off-heap tradicionalmente usam `sun.misc.Unsafe` para acesso direto à memória. Os métodos de memory-access de `sun.misc.Unsafe` foram **terminalmente deprecados no JDK 23 (JEP 471)** e **emitem warning na primeira invocação desde o JDK 24 (JEP 498)**; a remoção está prevista para versões posteriores ao JDK 26. O substituto padrão é a **FFM API** — `MemorySegment` e `Arena`, final no JDK 22 pelo JEP 454 — que oferece acesso off-heap com liberação determinística e verificação de limites, sem os riscos do `Unsafe`. Ao escolher uma biblioteca off-heap no baseline 25, verifique se ela já migrou; se não, você herda uma dependência com prazo de validade e warnings no log desde o startup.

**Quando escolher qual:**

| Situação | Escolha |
|---|---|
| Cache pequeno, uma instância, latência crítica | Caffeine em heap |
| Precisa ser compartilhado entre instâncias | Redis, ou near-cache |
| Grande, uma instância, GC é o gargalo comprovado | Off-heap (FFM) ou Redis local |
| Precisa sobreviver a restart | Redis com persistência, ou Chronicle Map com arquivo mapeado |

O critério para "GC é o gargalo comprovado" é medível: a ocupação pós-coleta estabilizou (não é vazamento) **e** as pausas ou o custo de marcação concorrente cresceram de forma atribuível ao cache — o que se verifica reduzindo `maximumSize` e observando o efeito.

### 11.3 Negative caching

```java
// O problema: consultas por chaves inexistentes vão SEMPRE à fonte.
// Se as chaves vêm de entrada externa, isso é uma superfície de abuso —
// e também um custo real em cargas legítimas com muitos "não encontrado".

private final Cache<String, Optional<UserDto>> byEmail = Caffeine.newBuilder()
        .maximumSize(100_000)                          // SEPARADO do cache principal
        .expireAfterWrite(Duration.ofMinutes(2))       // TTL curto: ausências mudam
        .recordStats()
        .build();

public Optional<UserDto> findByEmail(String email) {
    return byEmail.get(email, key ->
            userRepository.findByEmail(key).map(UserDto::from));
}
```

Duas decisões de projeto que precisam ser explícitas:

**TTL curto.** Uma ausência é transitória por natureza — o usuário pode se cadastrar no minuto seguinte. Um TTL longo em cache negativo produz o pior tipo de stale: o sistema afirma que algo não existe quando existe.

**Cache separado, com `maximumSize` próprio.** E aqui está a razão que costuma não ser dita: o cache negativo é **preenchível por quem faz as consultas**. Se ele compartilhar espaço com o cache positivo, um fluxo de chaves inexistentes — legítimo ou não — evicta o conteúdo quente e transforma uma defesa em um vetor de degradação. Separar os dois limita o dano ao cache que ele mesmo preenche.

> **Insight:** quando a cardinalidade de chaves inexistentes é muito alta, o cache negativo não escala — nenhum `maximumSize` cobre um espaço de chaves arbitrário. A estrutura adequada aí é um **filtro de Bloom** sobre as chaves que existem: consulta em tempo constante, memória proporcional ao número de chaves reais (não de consultas), e sem falsos negativos. Um "não está no filtro" é uma resposta definitiva; um "está" ainda exige consultar a fonte. É a mesma estratégia que o RocksDB e o Cassandra usam para evitar leituras de SSTables.

### 11.4 Redis Cluster e a localidade de chaves

```
O Redis Cluster particiona o espaço de chaves em 16.384 hash slots:
    slot = CRC16(key) mod 16384

Com 3 nós:  nó A: 0–5460   nó B: 5461–10922   nó C: 10923–16383
```

Duas consequências operacionais:

**Operações multi-chave exigem o mesmo slot.** `MGET`, `MSET` e transações só funcionam se todas as chaves caírem no mesmo slot. Para forçar isso, use **hash tags**: apenas a parte entre chaves é usada no hash.

```
product:12345  e  product:67890   → slots diferentes; MGET falha
{product}:12345 e {product}:67890 → mesmo slot (hash de "product"); MGET funciona
```

> **Armadilha:** hash tags resolvem a atomicidade e criam um problema novo — todas as chaves com a mesma tag ficam no **mesmo nó**. Uma tag usada para todo o catálogo concentra o catálogo inteiro num nó, anulando o particionamento. Use tags com granularidade que preserve a distribuição: `{tenant:42}` distribui entre tenants, `{product}` não distribui nada.

**Redirecionamentos custam round-trip.** Um cliente que peça uma chave ao nó errado recebe `MOVED` e precisa repetir no nó certo — dois round-trips em vez de um. Clientes maduros (Lettuce, Jedis) mantêm um mapa da topologia e acertam de primeira; o custo aparece durante resharding, quando o mapa fica temporariamente desatualizado e o servidor responde `ASK`.

### 11.5 Warm-up

Depois de um restart, o cache está frio e a fonte recebe a carga total (Caso 1 da Seção 8). Três estratégias, em ordem crescente de robustez.

```java
// 1. Pré-carregamento assíncrono, com limitação de taxa.
//    Síncrono no startup também é possível, mas atrasa o readiness — e, num
//    rolling deploy, atrasar o readiness concentra o tráfego nas instâncias
//    antigas, que é o efeito oposto do desejado.
@EventListener(ApplicationReadyEvent.class)
public void warmUpAsync() {
    List<Long> hotIds = analytics.topProductIds(5_000);

    Thread.ofVirtual().name("cache-warmup").start(() -> {
        RateLimiter limiter = RateLimiter.create(200);   // 200 cargas/s: teto explícito
        for (Long id : hotIds) {
            limiter.acquire();
            try {
                productCache.get(id);
            } catch (RuntimeException e) {
                // Falha de uma chave não pode abortar o warm-up inteiro;
                // mas também não pode ser silenciosa.
                log.warn("Falha ao pré-carregar produto {}", id, e);
            }
        }
        log.info("Warm-up concluído: {} produtos", hotIds.size());
    });
}
```

> **Armadilha:** um warm-up sem limitação de taxa é ele próprio um stampede — especialmente num rolling deploy, em que várias instâncias sobem e aquecem simultaneamente. O `RateLimiter` acima não é opcional; e o teto precisa ser calculado a partir da capacidade da fonte, não escolhido por conveniência.

**2. L2 persistente como fonte de aquecimento.** Com Redis configurado com AOF ou RDB, o L2 sobrevive ao restart da aplicação. O L1 sobe frio, mas os misses do L1 são atendidos pelo Redis, não pelo banco — e o L1 aquece organicamente, sem que a fonte perceba. É a estratégia mais robusta porque não requer nenhuma lista de "chaves quentes" nem coordenação.

**3. Deploy escalonado.** Subir as instâncias em ondas, esperando cada uma aquecer antes da próxima, distribui a carga de aquecimento no tempo. É o mecanismo que impede que o warm-up de N instâncias vire uma carga de N× sobre a fonte.

> **Insight:** as três estratégias são complementares e atacam janelas diferentes. O L2 persistente cobre o restart de rotina; o pré-carregamento cobre o caso em que o L2 também está frio; o deploy escalonado cobre o efeito de escala. Um sistema em que o cache é componente de disponibilidade (Caso 1) precisa das três, e precisa que elas sejam testadas — reiniciar em produção e torcer não é um plano.

---

## 12. Exercícios

### Básico

**1.** Com `T_cache = 0,5 ms` e `T_fonte = 80 ms`, calcule `T_efetivo` para hit rates de 50%, 80%, 95% e 99%. Em termos de **latência**, o ganho de subir de 95% para 99% é marginal? E em termos de **carga sobre a fonte por MB de memória adicional**? Explique por que as duas respostas divergem.

**2.** Explique cache-aside, read-through e write-through com um exemplo de cada. Para qual perfil de acesso (leitura intensiva, escrita intensiva, balanceado) cada um se adequa melhor, e qual risco cada um introduz?

**3.** Um engenheiro configurou `Caffeine.newBuilder().maximumSize(1_000_000).expireAfterWrite(Duration.ofDays(1))` para sessões de ~2 KB. (a) Qual o consumo máximo de heap? (b) Qual o risco para o GC? (c) O que você mediria antes de afirmar que há problema?

**4.** O que é cache stampede? Por que jitter no TTL reduz mas não elimina o problema? O que o singleflight garante que o jitter não garante, e por que PER sozinho também não resolve?

<details>
<summary><strong>Gabarito — Básico</strong></summary>

**1.** `T_efetivo = T_cache + (1 − h) × T_fonte`:

| h | T_efetivo | Ganho sobre sem cache (80,5 ms) |
|---|---|---|
| 0,50 | 0,5 + 40,0 = **40,5 ms** | 2,0× |
| 0,80 | 0,5 + 16,0 = **16,5 ms** | 4,9× |
| 0,95 | 0,5 + 4,0 = **4,5 ms** | 17,9× |
| 0,99 | 0,5 + 0,8 = **1,3 ms** | 61,9× |

**Em latência, o ganho não é marginal — é o maior de todos.** De 95% para 99%, `T_efetivo` cai de 4,5 ms para 1,3 ms: 3,5×. De 50% para 80%, cai 2,5×. Cada vez que o miss rate é dividido por 5, a latência efetiva cai quase na mesma proporção, e isso continua valendo em hit rates altos porque o termo `(1 − h) × T_fonte` domina até muito perto de 1.

**Em carga sobre a fonte por MB adicional, o ganho é fortemente decrescente.** Pela Seção 3.2, a cobertura cresce com o logaritmo do tamanho do cache: sair de 95% para 99% exige cachear chaves progressivamente mais frias, e o número de entradas necessárias cresce muito mais rápido que os 4 pontos percentuais ganhos.

**Por que divergem:** são duas funções diferentes da mesma variável. A latência é **linear** em `(1 − h)` — cada ponto de miss rate removido vale o mesmo em milissegundos. O custo de memória é **exponencial** em `h` — cada ponto adicional custa muito mais que o anterior. O ponto ótimo está onde a derivada do benefício iguala a do custo, e ele depende de quanto vale um milissegundo para o seu negócio. A confusão comum é aplicar a intuição de "retorno decrescente" (que vale para o custo) à latência (onde não vale).

**2.**

| Padrão | Exemplo | Perfil ideal | Risco introduzido |
|---|---|---|---|
| **Cache-aside** | `getIfPresent`; no miss, busca no banco e faz `put` | Leitura intensiva, com política de carregamento variável por caso | Código de leitura e de escrita precisam concordar sobre invalidação; é fácil esquecer um caminho de escrita |
| **Read-through** | `LoadingCache` do Caffeine com loader | Leitura intensiva com carregamento uniforme | O loader vira ponto único: uma exceção nele afeta todos os acessos àquela chave; e é preciso decidir se falhas são cacheadas |
| **Write-through** | Escrita vai ao cache e à fonte na mesma operação | Balanceado, com exigência de consistência forte | A latência de escrita passa a incluir sempre a fonte **e** o cache; e é preciso definir o que acontece se um dos dois falhar (a operação não é atômica) |

Para escrita intensiva, nenhum dos três é uma boa escolha: cada escrita invalida ou atualiza o cache, o hit rate despenca e sobra a complexidade sem o benefício. Write-behind existe para esse caso, ao custo explícito de durabilidade (Seção 2.2).

**3.** (a) `1.000.000 × 2 KB = ~2 GB` de dados, mais o overhead de cada entrada do Caffeine (nó, chave, ponteiros — dezenas de bytes por entrada, algo como 50–100 MB no total). Ordem de grandeza: **~2 GB**.

(b) São 2 GB de objetos **long-lived** no Old Gen, com TTL de 1 dia. Todo ciclo de marcação concorrente do G1 percorre esse grafo; as regiões ocupadas por eles rendem pouco em mixed collections e o heap útil efetivo diminui na mesma proporção. Se o `-Xmx` for de 4 GB, metade do heap é cache e a aplicação opera no restante — o que provavelmente força ciclos de marcação frequentes.

(c) Antes de afirmar que há problema, eu mediria três coisas, nesta ordem:
- **A ocupação pós-coleta estabiliza?** Se sim, é ocupação constante, e o G1 lida bem com isso. Se cresce, o `maximumSize` não está limitando na prática (chaves além do esperado) ou há vazamento em outro lugar.
- **`cache.size` chega perto de 1.000.000?** Se o working set real é de 50.000 sessões, o `maximumSize` de 1M é apenas um teto que nunca é atingido, e o problema é hipotético.
- **O custo de GC é atribuível ao cache?** Reduza `maximumSize` pela metade e verifique se as pausas e o tempo de marcação caem proporcionalmente. Sem esse teste, "o cache está causando GC" é hipótese, não diagnóstico.

O erro comum aqui é olhar `maximumSize` e concluir. O número configurado é um teto; o que importa é a ocupação real.

**4.** **Cache stampede** é a rajada de carregamentos simultâneos que ocorre quando uma ou muitas chaves populares expiram e vários clientes encontram miss ao mesmo tempo. A carga sobre a fonte pode ser ordens de grandeza acima do normal — e, se a fonte estava dimensionada assumindo o cache, ela satura.

**Jitter** ataca a **sincronia entre chaves**: entradas criadas juntas deixam de expirar juntas. Ele não faz nada por **uma única chave muito quente** — quando ela expira, todos os acessos concorrentes àquela chave encontram miss no mesmo instante, independentemente de quando as outras chaves expiram.

**Singleflight** ataca exatamente esse caso: garante que, entre N acessos concorrentes à mesma chave ausente, o loader executa **uma vez** e os demais aguardam o resultado. É a garantia que o jitter não dá, porque são problemas ortogonais: jitter é sobre *quando* as chaves expiram, singleflight é sobre *quantas* recargas acontecem por chave.

**PER** ataca um terceiro aspecto: em vez de esperar a expiração, alguns acessos disparam a recarga antes dela, com probabilidade crescente. Isso espalha o momento da recarga no tempo. Mas PER **não coordena** — dos 100 acessos, os ~22 que sortearem recarga vão à fonte simultaneamente. Ele reduz a magnitude do pico; não o elimina.

A combinação completa: **jitter** (dessincroniza chaves) + **singleflight ou `LoadingCache`** (uma recarga por chave) + **`refreshAfterWrite`** (chaves quentes nunca produzem miss observável). Os três cobrem escopos diferentes e nenhum substitui os outros.
</details>

---

### Intermediário

**5.** Implemente um `ProductCacheService` com Caffeine que: (a) armazene `record`s imutáveis; (b) use TTL de 5 minutos com jitter de ±30 s; (c) tenha `maximumSize` de 10.000; (d) exponha métricas via Micrometer; (e) invalide explicitamente na atualização. Escreva o teste que prova que a invalidação funciona — e explique por que verificar apenas `getIfPresent() == null` é insuficiente.

**6.** Implemente medição de hit rate **por categoria** de produto usando tags do Micrometer, de modo que `findByCategory("electronics")` seja medido separadamente de `findByCategory("clothing")`. Qual o risco de usar a categoria como tag, e como você o limitaria?

**7.** Um Redis reporta `keyspace_hits=5.000.000` e `keyspace_misses=2.500.000`. (a) Calcule o hit rate. (b) Com `T_fonte = 30 ms` e `T_cache = 1 ms`, calcule a latência efetiva. (c) Se dobrar o TTL de 300 s para 600 s elevar o hit rate para 90%, calcule a nova latência efetiva e descreva precisamente o que se perde em consistência. (d) Por que esse hit rate agregado pode ser enganoso?

**8.** Identifique todos os problemas do código abaixo e corrija-os:

```java
@Service
public class UserService {
    private Map<Long, User> cache = new HashMap<>();

    @Cacheable("users")
    public User getUser(Long id) {
        return userRepo.findById(id);
    }

    public void updateUser(Long id, UserUpdate update) {
        User u = userRepo.findById(id);
        u.setEmail(update.email());
        userRepo.save(u);
    }
}
```

<details>
<summary><strong>Gabarito — Intermediário</strong></summary>

**5.** A implementação é a `ProductService` da Seção 7. O teste de invalidação:

```java
@Test
void invalidacaoForcaRecargaDoBanco() {
    Long id = seedProduct(new BigDecimal("100.00"));

    assertThat(service.getProduct(id).price()).isEqualByComparingTo("100.00");
    assertThat(cacheStats().hitCount()).isZero();      // primeira leitura é miss

    service.getProduct(id);
    assertThat(cacheStats().hitCount()).isEqualTo(1);  // segunda é hit

    service.updatePrice(id, new BigDecimal("89.90"));

    // O que REALMENTE importa: a próxima leitura devolve o valor NOVO.
    assertThat(service.getProduct(id).price()).isEqualByComparingTo("89.90");
    assertThat(cacheStats().loadCount()).isEqualTo(2);  // recarregou do banco
}
```

**Por que `getIfPresent() == null` é insuficiente.** Esse assert prova apenas que a entrada saiu do cache — que é um passo intermediário, não o resultado. Ele passaria em pelo menos três implementações quebradas: uma que invalida mas não escreve no banco (a recarga traz o valor antigo); uma que invalida a chave errada por um bug no `keyGenerator` (a chave certa continua lá, mas a asserção olha a errada); e uma em que a escrita no banco não foi commitada (a recarga traz o valor pré-commit).

O que prova a correção é a asserção **fim a fim**: escrever, ler, e verificar que o valor lido é o novo. Num sistema com múltiplas instâncias, a asserção precisa ainda ser feita a partir de **outra** instância — é o `InvalidationPropagationTest` da Seção 7. Testar o mecanismo em vez do resultado é o erro que faz caches "testados" servirem dados velhos em produção.

**6.**

```java
@Service
public class CategoryProductService {

    private static final Set<String> KNOWN_CATEGORIES =
            Set.of("electronics", "clothing", "books", "home", "sports");

    private final Cache<CategoryKey, List<ProductDto>> cache;
    private final MeterRegistry registry;

    public CategoryProductService(MeterRegistry registry, ProductRepository repo) {
        this.registry = registry;
        this.cache = Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(5))
                .recordStats()
                .build();
    }

    public List<ProductDto> findByCategory(String category) {
        String tag = normalizeTag(category);          // ← limita a cardinalidade
        var key = new CategoryKey(category);

        List<ProductDto> cached = cache.getIfPresent(key);
        if (cached != null) {
            registry.counter("product.cache.access",
                             "category", tag, "result", "hit").increment();
            return cached;
        }

        registry.counter("product.cache.access",
                         "category", tag, "result", "miss").increment();

        var timer = Timer.start(registry);
        List<ProductDto> loaded = repo.findByCategory(category).stream()
                .map(ProductDto::from).toList();
        timer.stop(registry.timer("product.cache.load", "category", tag));

        cache.put(key, loaded);
        return loaded;
    }

    /** Categorias desconhecidas colapsam em "other": a cardinalidade fica limitada. */
    private static String normalizeTag(String category) {
        return KNOWN_CATEGORIES.contains(category) ? category : "other";
    }
}
```

Dashboard: `sum by (category) (rate(product_cache_access_total{result="hit"}[5m])) / sum by (category) (rate(product_cache_access_total[5m]))`.

**O risco: explosão de cardinalidade.** Cada valor distinto de tag cria uma **série temporal nova** no sistema de métricas. Se `category` vier de entrada do usuário — um query parameter, por exemplo — um cliente pode gerar milhões de séries, e o resultado é o backend de métricas ficando sem memória. É um dos modos de falha mais comuns em observabilidade, e o mais desagradável, porque derruba justamente a ferramenta que você usaria para diagnosticar.

**Como limitar:** nunca use valor de entrada externa como tag sem normalização. As defesas, em ordem de preferência: alocar tags apenas a partir de um conjunto conhecido e fechado (como acima); colapsar o resto em `other`; e, como rede de segurança, configurar um `MeterFilter` com `maximumAllowableTags` no Micrometer, que descarta séries além do limite em vez de aceitar tudo.

**7.** (a) `h = 5.000.000 / 7.500.000 = 0,667` (66,7%).

(b) `T_efetivo = 1 + (1 − 0,667) × 30 = 1 + 10,0 = 11,0 ms`.

(c) Com `h = 0,90`: `T_efetivo = 1 + 0,10 × 30 = 4,0 ms` — quase 3× melhor.
O que se perde, precisamente: a **janela máxima de staleness dobra**, de 300 s para 600 s. Isso não significa que os dados fiquem, em média, duas vezes mais velhos — a idade média de uma entrada lida é aproximadamente metade do TTL, então ela vai de ~150 s para ~300 s. O que importa para o negócio é o **pior caso**: se a regra é "o preço não pode estar mais de 5 minutos desatualizado", 600 s viola o requisito e a discussão acabou, independentemente do ganho de latência.
Há um segundo efeito, menos óbvio: dobrar o TTL dobra o intervalo entre recargas de cada chave, o que **reduz** a frequência de stampedes mas **aumenta** a magnitude de cada um, porque mais chaves acumulam expiração no mesmo período. Vale reavaliar o jitter ao mexer no TTL.

(d) O hit rate de `INFO stats` é **agregado do servidor inteiro**: ele mistura todos os usos daquele Redis — caches diferentes, filas, locks distribuídos, sessões. Um cache de produtos com 95% de acerto e um cache de busca com 20% produzem uma média que não descreve nenhum dos dois, e a decisão de ajuste tomada sobre essa média fatalmente ajusta o cache errado. Para decisões por cache, instrumente na aplicação, com tags por cache — como no exercício 6.

**8.** Seis problemas.

| # | Problema | Consequência |
|---|---|---|
| 1 | `HashMap` como campo, não thread-safe | Corrupção estrutural sob acesso concorrente. Pior: é código **morto** — nada o lê nem o escreve, já que o cache real é o do `@Cacheable`. Um campo assim indica uma migração incompleta e engana o próximo leitor |
| 2 | Cacheia a entidade JPA `User` | Objeto mutável compartilhado por referência (anti-pattern 1) |
| 3 | Sem invalidação em `updateUser` | Cache serve o e-mail antigo indefinidamente |
| 4 | `findById` devolve `Optional` no Spring Data | Não compila como escrito; e, se resolvido com `.orElse(null)`, `@Cacheable` cacheia o `null` |
| 5 | Nenhum limite nem TTL configurado para o cache `"users"` | Depende inteiramente de configuração externa; sem ela, o comportamento é o default do provider — que pode ser ilimitado |
| 6 | Duas leituras do banco em `updateUser` sem transação declarada | Cada operação em sua própria transação implícita; sem atomicidade entre leitura e escrita |

```java
@Service
public class UserService {

    private final UserRepository userRepo;
    private final UserTxService tx;    // bean separado: evita self-invocation

    UserService(UserRepository userRepo, UserTxService tx) {
        this.userRepo = userRepo;
        this.tx = tx;
    }

    @Cacheable(cacheNames = "users", key = "#id", unless = "#result == null")
    public UserDto getUser(Long id) {
        return userRepo.findById(id).map(UserDto::from).orElse(null);
    }

    @CacheEvict(cacheNames = "users", key = "#id")
    public void updateUser(Long id, UserUpdate update) {
        tx.applyUpdate(id, update);    // transação curta, em outro bean
    }
}

@Service
class UserTxService {
    private final UserRepository userRepo;
    UserTxService(UserRepository userRepo) { this.userRepo = userRepo; }

    @Transactional
    public void applyUpdate(Long id, UserUpdate update) {
        User u = userRepo.findById(id).orElseThrow();
        u.setEmail(update.email());    // dirty checking no commit
    }
}

public record UserDto(Long id, String name, String email) {
    static UserDto from(User u) { return new UserDto(u.getId(), u.getName(), u.getEmail()); }
}
```

```yaml
spring:
  cache:
    cache-names: users
    caffeine:
      spec: maximumSize=10000,expireAfterWrite=5m,recordStats
```

Uma nuance que vale explicitar: `@CacheEvict` sem `beforeInvocation=true` (o default) remove a entrada **depois** que o método retorna com sucesso. Se `applyUpdate` lançar exceção, o cache não é invalidado — e como a transação também deu rollback, cache e banco continuam coerentes. É o comportamento correto, e é acidental o bastante para merecer um teste.
</details>

---

### Avançado

**9.** Implemente singleflight completo com `ConcurrentHashMap<K, CompletableFuture<V>>`. O método `getOrLoad(K, Function<K,V>)` deve: (a) devolver do cache no hit; (b) no miss, compartilhar um carregamento já em andamento para a mesma chave; (c) remover o future ao completar, sem descartar um carregamento novo iniciado nesse intervalo. Escreva um teste com 100 threads na mesma chave verificando execução única do loader, e outro verificando que uma exceção no loader não deixa o mapa envenenado.

**10.** Projete um near-cache (Caffeine L1 + Redis L2) com invalidação entre 8 instâncias via pub/sub, atendendo: (a) propagação em menos de 100 ms; (b) degradação graciosa se o Redis cair; (c) métricas separadas de L1, L2 e fonte. Explique por que o TTL do L1 continua necessário mesmo com pub/sub funcionando.

**11.** Analise o impacto de um cache Caffeine de 2 GB numa JVM com `-Xmx4g` e G1. (a) O que acontece com a frequência de mixed collections? (b) Como o `G1HeapRegionSize` afeta o tratamento das entradas? (c) Quais flags você ajustaria, e o que mediria antes de ajustar qualquer uma? (d) A partir de que ponto migrar para Redis ou off-heap, e com que evidência?

<details>
<summary><strong>Gabarito — Avançado</strong></summary>

**9.**

```java
public final class SingleFlightCache<K, V> {

    private final ConcurrentHashMap<K, V> values = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<K, CompletableFuture<V>> inFlight =
            new ConcurrentHashMap<>();

    public V getOrLoad(K key, Function<K, V> loader) {
        V cached = values.get(key);
        if (cached != null) return cached;                       // (a) hit

        // (b) computeIfAbsent garante que apenas UMA thread cria o future.
        CompletableFuture<V> future = inFlight.computeIfAbsent(key, k -> {
            CompletableFuture<V> f = new CompletableFuture<>();
            // O carregamento roda FORA do computeIfAbsent: executá-lo dentro
            // seguraria o lock do bin do mapa durante toda a I/O, serializando
            // carregamentos de chaves DIFERENTES que caiam no mesmo bin.
            CompletableFuture.runAsync(() -> {
                try {
                    V loaded = loader.apply(k);
                    values.put(k, loaded);
                    f.complete(loaded);
                } catch (Throwable t) {
                    f.completeExceptionally(t);
                }
            });
            return f;
        });

        try {
            return future.join();
        } finally {
            // (c) remove(key, future) só remove SE o mapeamento ainda for este
            // future. Um remove(key) simples descartaria um carregamento novo
            // que outra thread tenha instalado após a conclusão deste.
            inFlight.remove(key, future);
        }
    }

    public void invalidate(K key) { values.remove(key); }
}
```

```java
class SingleFlightCacheTest {

    @Test
    void cemThreadsNaMesmaChaveExecutamOLoaderUmaVez() throws Exception {
        var cache = new SingleFlightCache<String, String>();
        var calls = new AtomicInteger();
        var start = new CountDownLatch(1);

        Function<String, String> loader = k -> {
            calls.incrementAndGet();
            try { Thread.sleep(200); } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            return "value-" + k;
        };

        try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
            var futures = IntStream.range(0, 100)
                    .mapToObj(i -> pool.submit(() -> {
                        start.await();
                        return cache.getOrLoad("k", loader);
                    }))
                    .toList();

            start.countDown();
            for (var f : futures) {
                assertThat(f.get(10, TimeUnit.SECONDS)).isEqualTo("value-k");
            }
        }

        assertThat(calls.get()).isEqualTo(1);
    }

    @Test
    void excecaoNoLoaderNaoEnvenenaOMapa() {
        var cache = new SingleFlightCache<String, String>();
        var attempts = new AtomicInteger();

        Function<String, String> falhaUmaVez = k -> {
            if (attempts.incrementAndGet() == 1) throw new IllegalStateException("boom");
            return "ok";
        };

        assertThatThrownBy(() -> cache.getOrLoad("k", falhaUmaVez))
                .hasRootCauseInstanceOf(IllegalStateException.class);

        // A chave precisa estar limpa: a próxima tentativa deve REEXECUTAR.
        assertThat(cache.getOrLoad("k", falhaUmaVez)).isEqualTo("ok");
        assertThat(attempts.get()).isEqualTo(2);
    }
}
```

O segundo teste cobre o defeito mais comum dessa estrutura: se o `finally` não removesse o future em caso de exceção, o mapa guardaria um future já completado excepcionalmente e **toda** requisição subsequente àquela chave falharia para sempre, sem nunca tentar de novo. É um vazamento de falha, e é silencioso — o serviço passa a rejeitar uma chave específica indefinidamente.

Dois refinamentos para produção: um timeout no `join()` (senão uma fonte travada prende todos os chamadores) e o registro do tempo de carregamento por chave, que é a métrica `cache.load.duration` da Seção 5.1.

**10.** A implementação está na Seção 7 (`NearCacheProductService`, `ProductInvalidationListener`, `RedisPubSubConfig`). Os três requisitos:

**(a) Propagação em menos de 100 ms.** O pub/sub do Redis entrega em rede local em poucos milissegundos; o gargalo prático é o `RedisMessageListenerContainer` e o pool de threads dele. Para garantir o requisito: dimensionar o executor do container acima do número de canais; medir a latência fim a fim publicando um timestamp no payload e registrando `now − timestamp` no listener; e alertar sobre a métrica, não presumir.

**(b) Degradação graciosa.** Toda interação com o Redis fica em `try/catch` de `RedisConnectionFailureException`, com fallback para a fonte e log preservando a causa. Duas armadilhas: o timeout do cliente Redis precisa ser **curto** (poucas centenas de ms), ou o fallback demora mais que ir direto ao banco; e é preciso um circuit breaker, porque tentar o Redis a cada requisição durante uma indisponibilidade prolongada adiciona o timeout a toda requisição. Com o Redis fora, o L1 continua servindo e a fonte absorve os misses — o que significa que a **capacidade da fonte precisa comportar o tráfego de L1-miss**, e isso é um requisito de capacity planning, não de código.

**(c) Métricas por camada.** Três contadores com tag `layer` (`l1`, `l2`, `db`), como na Seção 7. O motivo de separar: um hit rate agregado de 97% pode ser 97% de L1 (ótimo) ou 5% de L1 e 92% de L2 (o L1 não está funcionando, e cada requisição paga rede e serialização desnecessariamente). Os dois cenários são indistinguíveis na métrica agregada e exigem ações opostas.

**Por que o TTL do L1 continua necessário com pub/sub funcionando.** Porque o pub/sub do Redis é **fire-and-forget**, sem persistência, sem confirmação e sem replay. Uma instância desconectada no instante da publicação — durante um restart, uma partição de rede, uma pausa de GC longa, um failover do Redis — simplesmente não recebe a mensagem, e nada no sistema detecta isso. Sem TTL, essa instância serve o valor antigo **para sempre**, e a inconsistência é permanente e silenciosa.

O TTL do L1 é o que converte "inconsistência permanente" em "inconsistência com prazo". Ele deve ser dimensionado pela tolerância do negócio ao **pior caso**, não pelo caso comum — o caso comum já é coberto pelo pub/sub. Se a tolerância for menor que alguns segundos, o mecanismo adequado não é pub/sub: é um log durável com replay (Kafka) ou CDC, onde uma instância que perdeu mensagens pode recuperá-las ao reconectar.

**11.** (a) **Mixed collections.** Com 2 GB de cache num heap de 4 GB, metade do heap é ocupada por objetos vivos long-lived. O efeito no G1 se dá por dois caminhos:
- O ciclo de **marcação concorrente** precisa percorrer esse grafo. O custo é concorrente (não é pausa), mas consome CPU e prolonga o ciclo.
- As **mixed collections** ficam menos produtivas. O G1 escolhe regiões old por razão entre lixo recuperável e custo de evacuação; regiões densamente ocupadas por entradas vivas rendem pouco e tendem a ser preteridas. Isso é o comportamento correto, e a consequência é que o heap efetivamente reutilizável encolhe.

A frequência não sobe por causa da ocupação em si — sobe se a **taxa de alocação** for alta em relação ao espaço livre restante. Com 2 GB indisponíveis, a mesma taxa de alocação produz ciclos mais frequentes. E se o cache tiver rotatividade (TTL curto), ele produz lixo **no Old Gen**, que é o mais caro de recolher.

(b) **`G1HeapRegionSize`.** O G1 divide o heap em regiões cujo tamanho é ergonomicamente escolhido para dar ~2.048 regiões (com `-Xmx4g`, tipicamente 2 MB). O parâmetro importa por dois motivos:
- **Humongous objects.** Um objeto maior que metade da região é alocado como humongous, em regiões contíguas dedicadas, com tratamento especial e menos flexibilidade de coleta. Entradas individuais de cache raramente chegam a 1 MB, mas **arrays internos** podem: a tabela do `ConcurrentHashMap` interno do Caffeine, com milhões de entradas, é um `Object[]` de vários MB e será humongous. Regiões maiores reduzem esse efeito.
- **Granularidade da coleta.** Regiões menores dão escolha mais fina ao G1, ao custo de mais remembered sets. Com muitos objetos long-lived, regiões maiores tendem a reduzir o overhead de metadados.

(c) **O que medir antes de ajustar qualquer flag** — esta é a parte da resposta que importa mais que a lista de flags:
1. A ocupação **pós-coleta** estabiliza? Se cresce, não é problema de tuning, é vazamento, e nenhuma flag resolve.
2. Qual fração do tempo de pausa é atribuível ao cache? Teste reduzindo `maximumSize` pela metade e medindo o efeito. Se as pausas não mudarem, o cache não era a causa.
3. As pausas violam o SLO? Se `MaxGCPauseMillis` está sendo cumprido, não há problema a resolver.
4. Há humongous allocations? `-Xlog:gc+humongous=debug` responde.

Só depois disso, e uma flag por vez, medindo entre cada mudança:
- `-Xmx` maior é a primeira opção, e a mais frequentemente correta: o problema é falta de espaço, não configuração.
- `-XX:G1HeapRegionSize=8m` se houver humongous allocations relevantes.
- `-XX:MaxGCPauseMillis` ajustado ao SLO real (o default é 200 ms) — mas note que baixá-lo faz o G1 encolher o young gen, o que aumenta a frequência de coletas.
- ZGC como alternativa se as pausas forem o requisito dominante: pausas sub-milissegundo independentes do tamanho do heap, ao custo de mais CPU em trabalho concorrente. Um cache grande é justamente o perfil em que o ZGC costuma ganhar.

(d) **Quando migrar, e com que evidência.** O gatilho não é um tamanho absoluto, é a conjunção de três evidências:
1. A ocupação pós-coleta **estabilizou** (portanto não é vazamento — migrar um vazamento apenas o move de lugar).
2. O custo de GC é **atribuível ao cache**, comprovado pelo teste de reduzir `maximumSize`.
3. O SLO de latência está sendo violado por pausas, ou o `-Xmx` necessário excede o que a plataforma oferece.

Com as três presentes, a escolha entre Redis e off-heap depende de outra pergunta: **o cache precisa ser compartilhado?** Se sim, Redis, e o ganho de coerência entre instâncias vem junto. Se não, off-heap com FFM (`MemorySegment`/`Arena`) mantém a latência sub-milissegundo e evita a rede, ao custo de serialização na fronteira.

Como referência prática: um cache de 2 GB num `-Xmx4g` é desconfortável e um forte candidato; o mesmo cache num `-Xmx16g` costuma ser irrelevante. É a **razão** entre cache e heap que importa, não o valor absoluto — e a Seção 6.1 sugere manter o cache abaixo de ~25% do heap justamente por isso.
</details>

---

## 13. Resumo Executivo

- **Cache é a única técnica que ataca o `λ` em `L = λ × W`.** Uma query que não acontece não consome conexão, não ocupa planejador e não gera I/O. Com hit rate de 95%, o banco recebe 5% da carga de leitura — e, pelo Módulo 1.8.2, precisa de um vigésimo das conexões.
- **`T_efetivo = T_cache + (1 − h) × T_fonte`.** O custo do cache é pago em toda requisição; o benefício é proporcional ao miss rate eliminado. Em latência, o retorno **não** é decrescente: a diferença entre 95% e 99% é maior que entre 50% e 80%. O que decresce é o retorno em memória, porque a cobertura cresce com o logaritmo do tamanho do cache.
- **A métrica de valor é `h × T_fonte`, não `h`.** Um cache com 20% de acerto sobre uma fonte de 200 ms vale mais que um com 90% sobre uma fonte de 2 ms. Otimizar hit rate sem olhar `T_fonte` leva a cachear as coisas erradas.
- **Um cache com defeito tem métricas melhores que um cache correto.** Sem limite, sem TTL e sem invalidação, o hit rate é máximo. Por isso hit rate nunca vai sozinho: acompanhe-o de ocupação do Old Gen após coleta, `cache.load.duration` e um teste de propagação de invalidação em CI.
- **Cachear entidade JPA é cachear uma referência mutável.** Qualquer código com o objeto altera o conteúdo do cache sem passar por `put`, e o dirty checking pode persistir — ou não — a mudança. Cacheie `record`s imutáveis, convertidos na fronteira.
- **Stampede tem quatro escopos e quatro remédios distintos.** Jitter dessincroniza chaves criadas em lote; singleflight (ou `LoadingCache`) garante uma recarga por chave; `refreshAfterWrite` elimina o miss em chaves quentes; recarga escalonada evita o cold cache global. **PER reduz o pico, não o elimina** — a forma correta é `P = exp(−(expiry−now)/(β·δ))`, com β no denominador.
- **`FLUSHALL` num pipeline de deploy é um gerador de stampede.** Se o serviço depende do cache para atender a carga, o cache é componente de **disponibilidade**, não de performance. Para mudança de formato, versione o prefixo das chaves.
- **O serializer default do `RedisTemplate` é `JdkSerializationRedisSerializer`**, não JSON: ilegível fora da JVM, frágil a evolução de classe e com histórico de problemas de desserialização. Configurar `GenericJackson2JsonRedisSerializer` é necessário, não opcional. E `Jackson2JsonRedisSerializer<>(Object.class)` falha com `ClassCastException` no primeiro hit, porque não grava o tipo.
- **`AsyncCacheLoader.asyncLoad` recebe `(K key, Executor executor)` — dois parâmetros.** Uma lambda de um argumento em `buildAsync` não compila. E `expireAfter(Expiry)` é mutuamente exclusivo com `expireAfterWrite`.
- **Pub/sub do Redis é fire-and-forget: o TTL do L1 é a rede de segurança, não redundância.** Uma instância desconectada no instante da publicação perde a mensagem e serve dado velho até o TTL. Sem TTL, a inconsistência é permanente e silenciosa. E a propagação deve acontecer **após o commit** (`@TransactionalEventListener(AFTER_COMMIT)`), nunca dentro da transação.
- **`sun.misc.Unsafe` para off-heap tem prazo de validade.** Os métodos de memory-access foram terminalmente deprecados no JDK 23 (JEP 471) e emitem warning desde o JDK 24 (JEP 498). O substituto padrão é a FFM API (`MemorySegment`/`Arena`, JEP 454, final no 22) — verifique se a biblioteca off-heap escolhida já migrou.

---

## 14. Próximo Módulo

**Este módulo conclui o Nível 1 — Foundations.**

Ao longo dos módulos 1.1 a 1.8, a base foi construída em oito frentes:

- **Fundamentos** (1.1.1–1.1.3): metodologia, estatística para performance, latência × throughput e Little's Law
- **Arquitetura da JVM** (1.2.1–1.2.2): mapa do runtime e class loading
- **Garbage Collection** (1.3.1–1.3.2): fundamentos e leitura de GC logs
- **JIT** (1.4.1–1.4.2): compilação em tiers, inlining e escape analysis
- **Concorrência** (1.5.1–1.5.2): JMM e virtual threads
- **Profiling** (1.6.1–1.6.3): JFR, async-profiler, flame graphs e JMH
- **Plataforma** (1.7.1–1.7.2): Linux para a JVM e consciência de hardware
- **Produção** (1.8.1–1.8.3): load testing, connection pools e caching

### Projeto integrador do Nível 1

Antes de avançar, o Nível 1 se fecha com um **projeto integrador** que exercita os oito pilares cumulativamente sobre uma única aplicação — o serviço de pedidos que apareceu nos laboratórios de 1.8.1 a 1.8.3, agora com banco, cache e carga realista.

A entrega esperada, com rubrica de avaliação mensurável:

| Entregável | Critério de aceite |
|---|---|
| Plano de load test em open-loop | `dropped_iterations == 0`; previsão analítica registrada antes da execução |
| Baseline de capacidade | Carga máxima sustentável documentada com p50/p99/p99.9, recurso limitante identificado e evidência |
| Dimensionamento de pool | `L = λ × W` com `W` medido em `hikaricp.connections.usage`; `pending == 0` no pico |
| Cache dimensionado | Hit rate alvo justificado pela distribuição **medida**; ocupação do Old Gen pós-coleta estável |
| Análise de GC | Degraus de latência correlacionados por timestamp com `-Xlog:gc*,safepoint` |
| Perfil de CPU | Flame graph do caminho quente, com o hotspot identificado e justificado |
| Microbenchmark | Um JMH sobre a otimização escolhida, sem as armadilhas do Módulo 1.6.3 |
| Relatório | Toda afirmação com número acompanhada da forma de reproduzi-la |

O critério que atravessa todos: **nenhum número sem procedimento de reprodução**. É o mesmo Protocolo de Veracidade que rege este material, aplicado ao trabalho do aluno.

### O que vem no Nível 2 — Practitioner

O Nível 2 revisita os oito pilares em profundidade maior, agora com decisões de tuning baseadas em SLO: GC tuning comparativo entre G1, ZGC e Shenandoah para perfis de carga específicos; análise de heap dump e diagnóstico de vazamentos complexos; contenção de lock e leitura de flame graphs off-CPU; escrita de microbenchmarks corretos em cenários difíceis; virtual threads na prática, com o que muda e o que não muda depois do JEP 491; e GraalVM com native-image desde o início, não como apêndice.

O pré-requisito implícito é fluência, não familiaridade: você deve conseguir ler um GC log sem consultar a legenda, dimensionar um pool sem procurar a fórmula, interpretar um flame graph sem hesitar sobre o eixo, e desconfiar de um número antes de usá-lo.

### Leitura adicional canônica

- **Einziger, Friedman & Manes — [*TinyLFU: A Highly Efficient Cache Admission Policy*](https://arxiv.org/abs/1512.00727)** (2015). O fundamento da política default do Caffeine, com as comparações contra LRU e ARC que justificam a escolha.
- **[Caffeine — wiki de Efficiency e de Design](https://github.com/ben-manes/caffeine/wiki/Efficiency)**. Traces reais comparando políticas, e a explicação do autor sobre o ajuste adaptativo da janela.
- **Vattani, Chierichetti & Lowenstein — [*Optimal Probabilistic Cache Stampede Prevention*](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf)**, VLDB 2015. A derivação do XFetch, e a fonte para conferir a posição de β na fórmula.
- **[Redis — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)** e **[Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)**. As políticas de `maxmemory`, incluindo o comportamento do default `noeviction`, e a mecânica de hash slots e hash tags.
- **[Spring Data Redis — Serializers](https://docs.spring.io/spring-data/redis/reference/redis/template.html)**. A documentação que declara o serializer default — vale a leitura antes de assumir qualquer coisa sobre ele.
- **[JEP 471](https://openjdk.org/jeps/471)**, **[JEP 498](https://openjdk.org/jeps/498)** e **[JEP 454](https://openjdk.org/jeps/454)**. A depreciação dos métodos de memory-access de `sun.misc.Unsafe` e a FFM API como substituto padrão — relevantes para qualquer escolha de biblioteca off-heap.
- **Martin Kleppmann — *Designing Data-Intensive Applications* (O'Reilly, 2017)**, capítulos 5 e 11. Replicação, consistência eventual e sistemas orientados a evento: o enquadramento teórico da invalidação entre instâncias.
- **Charity Majors, Liz Fong-Jones & George Miranda — *Observability Engineering* (O'Reilly, 2022)**, sobre cardinalidade de tags — o modo de falha do exercício 6, tratado em profundidade.

---

## Changelog do módulo

Reescrita completa aplicando os 27 achados da auditoria de 2026-07-26 (`MODO = Auditar`, `JDK_BASELINE = 25`).

| # | Mudança | Por quê | Sev. original |
|---|---|---|---|
| 1 | §4.4: corrigido o serializer default do `RedisTemplate` para `JdkSerializationRedisSerializer`, com armadilha explicando que a configuração JSON é **necessária**, não opcional, e tabela comparando os serializers | A afirmação anterior ("o default é `Jackson2JsonRedisSerializer`") era falsa, e contradizia o próprio texto três linhas abaixo | 🔴 |
| 2 | §4.3: `buildAsync` corrigido para `(id, executor) -> ...`, com armadilha explicando a assinatura de `AsyncCacheLoader.asyncLoad(K, Executor)` e por que a sobrecarga de um argumento não serve | O código anterior **não compilava** — conferido contra o source do Caffeine | 🔴 |
| 3 | §3.4: fórmula do PER corrigida para `P = exp(−(expiry−now)/(β·δ))`, com β no denominador, citação do paper VLDB 2015 e armadilha sobre a forma invertida | Com β no numerador, aumentar β *reduz* a recarga — o oposto de "agressividade". As formas coincidem só em β=1, o valor do exemplo | 🔴 |
| 4 | §3.4: reescrita a conclusão — PER **reduz** a magnitude do pico e não o elimina; a coalescência é do singleflight, e os dois são complementares | O texto afirmava "zero stampede" com PER sozinho, ensinando o oposto do que a técnica faz | 🔴 |
| 5 | §8, Caso 1 refeito: carga declarada uma vez e todos os números derivados dela (λ_db, ρ, L), com a aritmética explícita | O caso anterior era impossível três vezes: 100 req/s produzindo 100.000 queries/s, 847k misses em 30 s, e 847 conexões ativas com `max_connections` de 100 | 🔴 |
| 6 | §§1 e 8: casos rotulados como compostos e reestruturados em sintoma → hipótese → medição → causa raiz → solução → lição metodológica | Protocolo de Veracidade, Camada 8, regra 3 | 🔴 |
| 7 | §7: tabela comparativa fabricada removida; substituída por previsão analítica rotulada e por seis critérios de sucesso verificados por asserção | Resultados apresentados como medição colhida | 🔴 |
| 8 | §7 reconstruída: `docker-compose.yaml` com Redis configurado (`allkeys-lru`), `ProductService` completo com `Expiry` jitterado, near-cache com métricas por camada e degradação graciosa, listener de pub/sub, e testes cobrindo limite de tamanho, coalescência, jitter e propagação | Lab sem projeto executável, sem carga e sem critério de sucesso mensurável | 🔴 |
| 9 | §8, Caso 2: propagação movida para `@TransactionalEventListener(AFTER_COMMIT)`, com explicação do dual write que a versão anterior introduzia | A solução anterior escrevia no Redis e publicava dentro da transação — o problema que o caso dizia resolver | 🟡 |
| 10 | §5.1 e §5.4: percentuais de overhead sem fonte removidos; substituídos por descrição qualitativa e pelo argumento de que o Micrometer não pode custar menos que `recordStats()`, do qual depende | "3–5% de CPU" era sem fonte, implausível, e contradizia a linha seguinte | 🟡 |
| 11 | §4.4: `Jackson2JsonRedisSerializer<>(Object.class)` substituído por `GenericJackson2JsonRedisSerializer`, com o modo de falha declarado (`ClassCastException` no primeiro hit) | Construtor deprecado e perda de tipo na desserialização | 🟡 |
| 12 | §5.3: removida a propriedade inexistente `management.metrics.cache.caffeine.enabled`; substituída por `spring.cache.caffeine.spec=...,recordStats` com explicação do `CacheMetricsRegistrar` | Item 27 aplicado a configuração: ignorada em silêncio, o que é pior que falhar | 🟡 |
| 13 | §11.2: acrescentado callout `> **Específico de versão:**` com JEP 471 (JDK 23), JEP 498 (JDK 24) e a FFM API (JEP 454) como substituto | `sun.misc.Unsafe` citado sem qualificador de baseline | 🟡 |
| 14 | §3.2: números de Zipf substituídos por derivação explícita com `s = 1`, tabela de cobertura logarítmica e instrução de **medir o próprio `s`** | Percentuais específicos apresentados como propriedade universal | 🟡 |
| 15 | §7: `productCache.get(id, repository::findById)` corrigido — o `Optional` do Spring Data não compila como `Function<K,V>` | Erro acidental que não estava entre os defeitos didáticos pretendidos | 🟡 |
| 16 | §11.5: warm-up assíncrono reescrito com virtual thread, `RateLimiter` explícito e tratamento de falha por chave | O código anterior não compilava (`InterruptedException` checada em lambda `Runnable`) e não limitava a taxa | 🟡 |
| 17 | Gabaritos acrescentados em `<details>` para os 11 exercícios, com contas desenvolvidas, código completo e discussão dos modos de falha | Camada 6, §12 | 🟡 |
| 18 | Callouts da Camada 9 aplicados ao módulo inteiro; baseline declarado no cabeçalho com versões de Caffeine, Spring Data Redis, Micrometer e Redis | Ausência total de callouts e de declaração de baseline | 🟡 |
| 19 | §14: acrescentada "Leitura adicional canônica" com 8 fontes primárias; Nível 2 renomeado de "Intermediate" para **Practitioner**; módulos listados com a numeração real | Nomenclatura divergente da Camada 5 e ausência de fontes | 🟡 |
| 20 | §11.3: conectado explicitamente o `maximumSize` separado ao fato de o cache negativo ser preenchível por quem consulta; acrescentado filtro de Bloom como alternativa para cardinalidade alta | O texto pedia cache separado sem dizer por quê | 🟡 |
| 21 | §11.1: frações corrigidas — Window 1% do total, Main 99%, com Protected 80% e Probation 20% **da Main** | Como estava, somava 101% | 🟢 |
| 22 | §11.2: bloco XML do Ehcache movido para cerca ```` ```xml ```` e separado do Chronicle Map | Linguagem declarada errada | 🟢 |
| 23 | §§2.1, 3.3 e 10: limiar de hit rate unificado e qualificado por `T_fonte`; o alerta passou a ser relativo ao baseline do próprio serviço | Três limiares inconsistentes no mesmo módulo | 🟢 |
| 24 | §2.3: TinyLFU datado pela fonte (Einziger, Friedman & Manes) em vez de "estado da arte em 2024" | Ano solto sem fonte | 🟢 |
| 25 | §14: acrescentado o **projeto integrador do Nível 1** com rubrica de avaliação mensurável | Camada 11, fase 3, item 9 | 🟢 |
| 26 | Blocos de pseudo-texto convertidos em prosa e tabelas; linguagem declarada em todas as cercas | Camada 9 e Anexo A | 🟢 |
| 27 | Extensão reclassificada como `longo` no cabeçalho, com sugestão de leitura em duas partes | Camada 0 e Camada 11 | 🟢 |

Acréscimos que não vieram de achado, incluídos por lacuna detectada durante a reescrita: a interação entre `@Cacheable` e `@Transactional` (§4.1); a natureza fire-and-forget do pub/sub do Redis e a consequência para o TTL do L1 (§7 e §8); o default `noeviction` do `maxmemory-policy` (§5.2); a exclusividade mútua entre `expireAfter(Expiry)` e `expireAfterWrite` (§7); os anti-patterns 6 (hit rate como métrica de qualidade) e 7 (cachear sem medir `T_fonte`); o risco de cardinalidade de tags (exercício 6); e o alerta sobre a derivada de `cache.load.duration` como detector precoce de degradação da fonte (§5.1 e §6.3).
