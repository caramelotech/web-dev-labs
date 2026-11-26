# Cache e Redis

## O que é cache

Cache é uma cópia de um dado guardada num lugar de acesso mais rápido que a fonte original, para evitar refazer um trabalho caro (uma consulta pesada ao banco, uma chamada a uma API externa) toda vez que esse dado é pedido de novo.

**Redis** é o banco de dados em memória mais usado como cache em sistemas web. Por guardar tudo em memória RAM em vez de disco, ele responde em microssegundos, muito mais rápido que uma consulta a um banco relacional tradicional. Além de cache, Redis também é usado para filas simples, contadores, rate limiting (veja [Rate Limiting](/labs/web-dev/escalabilidade/12-rate-limiting/)) e armazenamento de sessão (veja [Stateless, Particionamento e Sharding](/labs/web-dev/escalabilidade/02-stateless-e-particionamento/)), mas o uso mais comum de todos é como cache. Esses outros papéis do Redis estão reunidos em [Casos de Uso do Redis](/labs/web-dev/escalabilidade/11-casos-de-uso-do-redis/).

Existem dois níveis de cache, e eles não são excludentes:

- **Cache local**: guardado na memória da própria instância da aplicação. É o mais rápido possível, porque nem sai da máquina, mas cada instância tem sua própria cópia, o que pode gerar dados diferentes entre réplicas (uma instância atualizou o cache, a outra ainda não sabe).
- **Cache distribuído**: guardado num serviço compartilhado (como o Redis), acessível por todas as instâncias da aplicação ao mesmo tempo. Um pouco mais lento que o cache local (precisa de uma chamada de rede), mas garante que todas as réplicas enxerguem o mesmo dado cacheado.

```mermaid
flowchart LR
    S1[Instância 1] --> R[(Redis: cache distribuído)]
    S2[Instância 2] --> R
    S3[Instância 3] --> R
    R -.cache miss.-> DB[(Banco de Dados)]
```

## Estratégias de cache

Existem cinco padrões clássicos que descrevem **quando** e **quem** atualiza o cache em relação ao banco. Os dois primeiros tratam de leitura; os três últimos, de escrita:

- **Cache-aside**: a aplicação é responsável por consultar o cache, e se não encontrar, buscar no banco e escrever no cache manualmente. É o padrão mais comum e mais simples de entender, detalhado na próxima seção.
- **Read-through**: parecido com cache-aside, mas a lógica de buscar no banco em caso de cache miss fica dentro da própria camada de cache, não na aplicação. A aplicação só fala com o cache, e ele decide ir ao banco quando necessário.
- **Write-through**: toda escrita passa primeiro pelo cache, que grava no banco de forma síncrona antes de confirmar a escrita. Garante que cache e banco nunca ficam dessincronizados, ao custo de toda escrita ficar um pouco mais lenta (paga o preço de escrever nos dois lugares).
- **Write-back** (ou write-behind): a escrita vai só para o cache primeiro, que confirma imediatamente, e a gravação no banco acontece depois, de forma assíncrona. Escritas ficam muito rápidas, mas existe uma janela de risco: se o cache falhar antes de persistir no banco, aquele dado se perde.
- **Write-around**: a escrita vai direto para o banco, sem passar pelo cache. A entrada só é cacheada quando alguém lê aquele dado depois. Evita encher o cache com dados que são escritos mas quase nunca lidos, mas em troca a primeira leitura depois de uma escrita é sempre um cache miss.

| Estratégia    | Quem escreve no banco                 | Risco principal                                  |
| ------------- | ------------------------------------- | ------------------------------------------------ |
| Cache-aside   | A aplicação, sob demanda              | Cache pode ficar temporariamente desatualizado   |
| Read-through  | A camada de cache, sob demanda        | Igual ao cache-aside, só muda quem implementa    |
| Write-through | A camada de cache, na hora da escrita | Escrita mais lenta                               |
| Write-back    | A camada de cache, depois, em lote    | Perda de dado se o cache cair antes de persistir |
| Write-around  | A aplicação, direto no banco          | Primeira leitura após a escrita é sempre um miss |

## Cache-aside em detalhe

Cache-aside é o padrão mais usado na prática porque é simples e dá controle total à aplicação. O fluxo de leitura é:

```mermaid
sequenceDiagram
    participant App as Aplicação
    participant Cache as Redis
    participant DB as Banco de Dados

    App->>Cache: Busca dado
    alt Cache hit
        Cache-->>App: Retorna dado
    else Cache miss
        Cache-->>App: Não encontrado
        App->>DB: Consulta banco
        DB-->>App: Retorna dado
        App->>Cache: Grava no cache (com TTL)
    end
```

1. A **aplicação consulta o cache** primeiro, antes de tocar no banco.
2. Se o dado está lá (**cache hit**), retorna direto, sem nunca chegar ao banco.
3. Se não está (**cache miss**), a aplicação faz a **consulta ao banco** normalmente.
4. Depois de obter o resultado, a aplicação faz a **atualização do cache**, salvando esse dado para a próxima leitura já ser um hit.

Escritas, nesse padrão, geralmente invalidam (removem) a entrada do cache em vez de atualizá-la diretamente, deixando a próxima leitura recriar o cache com o dado novo.

## Cache Stampede

**Cache stampede** (também chamado de **thundering herd**, "manada trovejante") é o que acontece quando uma chave de cache muito acessada expira, e um grande número de requisições simultâneas, todas em cache miss ao mesmo tempo, disparam a mesma consulta cara ao banco de uma vez só.

```mermaid
flowchart TB
    E[Chave expira] --> R1[Requisição 1: cache miss]
    E --> R2[Requisição 2: cache miss]
    E --> R3[Requisição 3: cache miss]
    E --> R4[... centenas de outras]
    R1 --> DB[(Banco de Dados)]
    R2 --> DB
    R3 --> DB
    R4 --> DB
```

Em vez de uma consulta cara acontecer de vez em quando, ela acontece centenas de vezes ao mesmo tempo, exatamente no instante em que o banco menos aguenta esse volume repentino. Isso pode derrubar o banco mesmo em sistemas que, no dia a dia, dependem pesadamente do cache para nem chegar perto desse limite.

## Estratégias contra Stampede

- **Lock**: quando uma chave expira, só a primeira requisição que perceber o cache miss é autorizada a consultar o banco e repopular o cache; as outras esperam esse resultado (ou recebem um valor levemente desatualizado enquanto isso) em vez de irem todas ao banco ao mesmo tempo.
- **Request coalescing**: parecido com o lock, mas em vez de bloquear as outras requisições, o sistema "junta" todas elas numa única consulta real ao banco, e distribui o mesmo resultado para todas as requisições que estavam esperando.
- **TTL com jitter**: em vez de todas as chaves relacionadas expirarem exatamente no mesmo segundo (o que cria um pico sincronizado), soma-se um valor aleatório pequeno ao TTL de cada uma (ex: `300 segundos + um valor aleatório entre 0 e 30`), espalhando as expirações ao longo do tempo.
- **Refresh antecipado**: em vez de esperar o cache expirar para então buscar o dado novo, um processo em segundo plano atualiza a chave um pouco antes do TTL vencer, para que ela nunca chegue a expirar de fato sob carga alta. Esse é o padrão refresh-ahead, detalhado na próxima seção.

## Refresh-ahead e stale-while-revalidate

O "refresh antecipado" da lista acima é tratado como um padrão próprio, o **refresh-ahead**, e resolve um incômodo que os outros não resolvem: mesmo com coalescing, quando uma chave expira, alguém tem que esperar o banco responder. Se a consulta leva 2 segundos, aquele usuário espera 2 segundos.

No refresh-ahead, a chave quente é recarregada **antes** de sumir, e quem lê durante a recarga recebe o valor antigo na hora. Ninguém fica esperando o banco. O preço é servir, por alguns segundos, um dado um pouco desatualizado.

Para isso funcionar, a chave tem dois prazos:

- **Prazo de refresh**: depois dele, o valor ainda é servido, mas já pode ser recarregado.
- **TTL (expiração)**: depois dele, o valor some de vez, e a próxima leitura é um miss normal.

```mermaid
flowchart LR
    A["0 a 1 min<br/>fresco: serve direto"] --> B["1 a 5 min<br/>elegível para refresh:<br/>serve o antigo e recarrega em segundo plano"]
    B --> C["depois de 5 min<br/>expirado: miss, espera o banco"]
```

Existem dois jeitos de disparar a recarga, e a diferença importa:

- **Por leitura (lazy)**: a recarga só começa quando alguém lê a chave depois do prazo de refresh. Chave que ninguém lê não gasta nada, e acaba expirando pelo TTL. É assim que o Caffeine faz, como mostra a próxima seção.
- **Por timer**: um job recarrega as chaves da lista antes do prazo, leia alguém ou não. Garante que a chave nunca expira, mas gasta consultas com chaves que podem nem ser pedidas.

O refresh-ahead compensa para **poucas chaves, muito lidas e caras de carregar**, cujo valor tolera alguns segundos de atraso: a página inicial de uma loja, a cotação do dólar exibida no site, a configuração global que toda requisição consulta. Para dado que precisa estar sempre exato (saldo, estoque no checkout), servir valor antigo é exatamente o que você não quer.

### A mesma ideia no HTTP

O protocolo HTTP tem essa ideia padronizada na RFC 5861, como a diretiva `stale-while-revalidate` do header `Cache-Control`:

```http
Cache-Control: max-age=60, stale-while-revalidate=300
```

Lendo: a resposta fica fresca por 60 segundos. Depois disso, por mais 300 segundos, o cache (navegador, CDN ou proxy) pode entregar a versão antiga imediatamente enquanto busca a nova em segundo plano. A mesma RFC define o `stale-if-error`, que permite servir a versão antiga quando a origem está respondendo com erro.

O `max-age` faz o papel do prazo de refresh e o `max-age` somado ao `stale-while-revalidate` faz o papel do TTL. No NGINX, as diretivas `proxy_cache_use_stale updating` e `proxy_cache_background_update` implementam o mesmo comportamento (veja [Casos de Uso do NGINX](/labs/web-dev/escalabilidade/13-casos-de-uso-do-nginx/)).

## Os padrões no código

Nem sempre você implementa esses padrões na mão. Em Java, por exemplo, as duas bibliotecas de cache mais comuns já trazem vários deles prontos, só que com nomes que não mencionam o padrão. E alguns detalhes mudam o comportamento de um jeito que a documentação deixa claro, mas os tutoriais nem sempre.

### Spring: `@Cacheable`, `@CachePut` e `@CacheEvict`

O `@Cacheable` do Spring é **cache-aside** declarativo: antes de executar o método, o Spring procura o resultado no cache usando os argumentos como chave. Se acha, devolve sem executar o método. Se não acha, executa, guarda o retorno e devolve.

```java
@Cacheable(cacheNames = "produtos", key = "#id")
public Produto buscarProduto(long id) {
    return repositorio.findById(id).orElseThrow(); // só roda em cache miss
}
```

A pegadinha: **por padrão, o Spring não trava nada**. Se 100 requisições chegam juntas com a mesma chave em miss, o método roda 100 vezes, e você tem o cache stampede descrito mais acima. Para ligar o request coalescing, use `sync = true`. Com ele, só uma thread executa o método e as outras ficam bloqueadas esperando o resultado entrar no cache:

```java
@Cacheable(cacheNames = "produtos", key = "#id", sync = true)
public Produto buscarProduto(long id) { ... }
```

O suporte ao `sync` depende do provedor de cache (todos os `CacheManager` do próprio Spring suportam). Na maioria dos casos o bloqueio acontece **dentro da instância**: com 10 instâncias da aplicação, ainda podem sair 10 consultas ao banco, uma por instância. Costuma ser aceitável. Se não for, a saída é um lock distribuído (veja [Casos de Uso do Redis](/labs/web-dev/escalabilidade/11-casos-de-uso-do-redis/)).

Para a escrita, há duas anotações. O `@CachePut` sempre executa o método e grava o retorno no cache, o que aproxima o comportamento de um write-through feito pela aplicação. O `@CacheEvict` remove a entrada, que é a invalidação típica do cache-aside descrita na seção [Cache-aside em detalhe](#cache-aside-em-detalhe):

```java
@CachePut(cacheNames = "produtos", key = "#produto.id")
public Produto atualizar(Produto produto) {
    return repositorio.save(produto);
}

@CacheEvict(cacheNames = "produtos", key = "#id")
public void remover(long id) {
    repositorio.deleteById(id);
}
```

Por padrão, o `@CacheEvict` remove a entrada depois que o método termina com sucesso. Se o método lança exceção, o cache fica como estava.

### Caffeine: `LoadingCache` e `refreshAfterWrite`

O Caffeine é um cache local (na memória da JVM) muito usado, inclusive como provedor por trás das anotações do Spring. Um `LoadingCache` é um cache com uma função de carga acoplada. A aplicação só pede ao cache, e ele mesmo chama a função quando a chave não está lá. Isso é **read-through**:

```java
LoadingCache<Long, Produto> produtos = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .build(id -> repositorio.findById(id).orElseThrow());

Produto p = produtos.get(42L); // carrega do banco se não estiver no cache
```

O `get` calcula e insere o valor de forma atômica: várias threads pedindo a mesma chave ausente ao mesmo tempo resultam numa só carga, e as outras esperam. Você ganha coalescing sem configurar nada.

O refresh-ahead vem do `refreshAfterWrite`, combinado com o `expireAfterWrite`:

```java
LoadingCache<String, Cotacao> cotacoes = Caffeine.newBuilder()
    .refreshAfterWrite(Duration.ofMinutes(1)) // elegível para refresh após 1 min
    .expireAfterWrite(Duration.ofMinutes(5))  // some de vez após 5 min
    .build(moeda -> apiDeCotacao.buscar(moeda));
```

Aqui está o detalhe que muitos resumos erram. O `refreshAfterWrite` não recarrega a chave sozinho quando o prazo vence. Ele só a torna **elegível**, e a recarga começa na primeira leitura depois disso. Essa leitura recebe o valor antigo na hora, e a recarga roda em outra thread. Se ninguém ler a chave entre 1 e 5 minutos, ela simplesmente expira. Se a recarga falhar, o valor antigo é mantido e o erro vai para o log. É o modo "por leitura" da seção anterior.

### Request coalescing em Node.js

Sem uma biblioteca, o coalescing é um mapa de Promises em andamento: a primeira requisição que dá miss cria a Promise da consulta e a guarda no mapa, e as seguintes reaproveitam a mesma Promise em vez de ir ao banco.

```ts
const emAndamento = new Map<string, Promise<Produto>>();

async function buscarProduto(id: number): Promise<Produto> {
  const chave = `produto:${id}`;

  const cacheado = await redis.get(chave);
  if (cacheado) return JSON.parse(cacheado);

  const pendente = emAndamento.get(chave);
  if (pendente) return pendente; // alguém já está buscando: espera junto

  const busca = (async () => {
    try {
      const produto = await db.produtos.buscarPorId(id);
      await redis.set(chave, JSON.stringify(produto), "EX", 300);
      return produto;
    } finally {
      emAndamento.delete(chave); // libera para a próxima expiração
    }
  })();

  emAndamento.set(chave, busca);
  return busca;
}
```

Como o Node roda o JavaScript numa thread só, não há condição de corrida entre o `get` e o `set` do mapa. A limitação é a mesma do `sync = true` do Spring: o mapa vive na memória de uma instância, então o coalescing é por instância.

| Padrão            | Spring                                 | Caffeine                                       |
| ----------------- | -------------------------------------- | ---------------------------------------------- |
| Cache-aside       | `@Cacheable`                           | `cache.get(chave, k -> ...)` num `Cache` comum |
| Read-through      | (via provedor, ex: Caffeine)           | `LoadingCache`                                 |
| Invalidação       | `@CacheEvict`                          | `cache.invalidate(chave)`                      |
| Atualizar na hora | `@CachePut`                            | `cache.put(chave, valor)`                      |
| Coalescing        | `sync = true` (desligado por padrão)   | Automático no `get`                            |
| Refresh-ahead     | (via provedor)                         | `refreshAfterWrite`                            |

## Problemas de cache

Cache resolve performance, mas introduz uma categoria de problemas própria:

- **Cache invalidation**: decidir quando um dado cacheado deixou de ser válido é, segundo a piada clássica da computação, um dos dois problemas realmente difíceis. Esquecer de invalidar gera dado errado sendo servido; invalidar cedo demais anula o benefício do cache.
- **Stale data**: dado cacheado que ficou desatualizado em relação à fonte real, seja porque o TTL ainda não expirou, seja porque uma invalidação falhou silenciosamente.
- **Cache eviction**: quando o cache está cheio e precisa liberar espaço para novos dados, ele remove entradas segundo alguma política. As opções e os trade-offs de cada uma estão na seção seguinte.
- **TTL**: escolher um TTL certo é um equilíbrio: muito curto e o cache quase não ajuda (muitos misses); muito longo e o risco de servir dado desatualizado cresce.
- **Hot keys**: quando uma chave específica concentra uma fração desproporcional dos acessos (ex: o produto em promoção do dia), ela pode sobrecarregar um único nó do cache mesmo com o resto do cluster tranquilo, um problema parecido com o de hot partitions em bancos de dados (veja [Replicação e Escalabilidade do Banco de Dados](/labs/web-dev/escalabilidade/03-replicacao-de-banco-de-dados/)).

## Políticas de eviction

Antes de mais nada, dois mecanismos que parecem a mesma coisa mas não são:

- **Expiração por TTL**: cada entrada tem um prazo de validade, e some sozinha quando o prazo vence, independente de o cache estar cheio ou vazio.
- **Eviction**: quando o cache atinge o limite de memória e ainda chega dado novo, ele é obrigado a jogar fora alguma entrada que ainda estaria válida, para abrir espaço.

TTL é sobre idade; eviction é sobre pressão de memória. Um cache bem dimensionado, com TTLs razoáveis, quase não precisa recorrer à eviction, porque as entradas expiram antes de a memória encher. A eviction é a rede de segurança para quando isso não acontece.

Quando precisa evictar, o cache escolhe a vítima por uma política:

| Política                    | Quem sai                               | Bom quando                                                                     |
| --------------------------- | -------------------------------------- | ------------------------------------------------------------------------------ |
| LRU (Least Recently Used)   | A entrada acessada há mais tempo       | Um subconjunto de dados é acessado muito mais que o resto (o caso mais comum)  |
| LFU (Least Frequently Used) | A entrada com menos acessos no total   | Popularidade é estável ao longo do tempo, não só "acessado agora há pouco"     |
| FIFO (First In, First Out)  | A entrada mais antiga, sem olhar o uso | Raramente é a melhor escolha; simples de implementar                           |
| Random                      | Uma entrada qualquer, sorteada         | Todos os dados são acessados com frequência parecida, e você quer custo mínimo |

LRU é a escolha padrão na maioria dos casos: costuma acompanhar bem o princípio de Pareto (poucas chaves concentram a maioria dos acessos).

No Redis, a política é definida em `maxmemory-policy`, e só entra em ação depois que você configura um limite de memória com `maxmemory` (por padrão não há limite em sistemas de 64 bits). As opções combinam a política com o alvo:

- `noeviction`: não remove nada; escritas que precisariam de espaço passam a dar erro.
- `allkeys-lru`, `allkeys-lfu`, `allkeys-random`: aplicam a política a qualquer chave.
- `volatile-lru`, `volatile-lfu`, `volatile-random`, `volatile-ttl`: só mexem em chaves que têm TTL definido. O `volatile-ttl` remove primeiro as que estão mais perto de expirar.

Dois detalhes de implementação que valem saber: o LRU do Redis é **aproximado** (ele amostra algumas chaves aleatórias e evicta a mais antiga entre elas, em vez de manter uma ordenação exata de tudo, que custaria memória), e o LFU só existe a partir do Redis 4.0, usando um contador aproximado que decai com o tempo para não deixar uma chave "famosa no passado" ocupar espaço para sempre.

## Referências

- [Padrão de Cache-Aside](https://learn.microsoft.com/pt-br/azure/architecture/patterns/cache-aside) - Microsoft Learn, pt-BR
- [APIs performáticas: Rate Limiting e Caching em Redis](https://www.rocketseat.com.br/blog/artigos/post/apis-performaticas-rate-limiting-caching-redis) - Rocketseat, pt-BR
- [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) - Redis, en
- [Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) - Amazon Builders' Library (Matt Brinkley, Jas Chhabra), en
- [Declarative Annotation-based Caching](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html) - Spring Framework, en
- [Caffeine: Population](https://github.com/ben-manes/caffeine/wiki/Population) e [Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh) - Ben Manes, en
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861) - M. Nottingham, en
