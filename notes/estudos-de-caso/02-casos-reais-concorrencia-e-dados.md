# Casos Reais: Concorrência, Dados e Memória

O [encurtador de URL](/labs/web-dev/estudos-de-caso/01-encurtador-de-url/) é um problema de entrevista: você parte de requisitos e desenha do zero. Os casos desta nota e das seguintes vão pelo caminho contrário. São sistemas que já estavam em produção, quebraram ou chegaram perto do limite, e as empresas contaram nos próprios blogs de engenharia o que mudaram. Ler esse material ensina uma coisa que entrevista nenhuma ensina: a solução bonita quase sempre tem um preço, e alguém decidiu pagar.

## Como ler um estudo de caso

Ler um artigo de engenharia e só guardar "a Shopify usa MySQL" não leva a lugar nenhum. Para cada caso, tente responder três perguntas:

1. **Que falha essa solução evita?** Todo desenho existe para impedir alguma coisa específica: overselling, timeout no pico, uma mudança ruim derrubando todos os usuários. Se você não consegue dizer qual é, ainda não entendeu o caso.
2. **Quais trade-offs ela traz?** Mais armazenamento, mais complexidade operacional, menos folga de capacidade, dados um pouco menos frescos. Sempre tem.
3. **Quando outra abordagem seria melhor?** A solução da empresa X foi feita para a escala, o time e as restrições da empresa X. Saber onde ela deixa de valer é o que diferencia quem estudou de quem decorou.

Cada caso abaixo segue esse roteiro, com um exemplo de como a ideia aparece num sistema menor e links para as notas do lab que explicam os conceitos.

```mermaid
flowchart LR
    A[Problema em produção] --> B[Falha que se quer evitar]
    B --> C[Solução escolhida]
    C --> D[Trade-offs aceitos]
    D --> E[Quando NÃO usar]
```

## Shopify: reservas de estoque sem lock contention

### Contexto e escala

Quando alguém entra no checkout da Shopify, o sistema reserva as unidades do carrinho por alguns minutos para que outra pessoa não compre o mesmo item enquanto o pagamento acontece. Na Black Friday de 2025 a plataforma chegou a 5,1 milhões de dólares em vendas por minuto. Em flash sales, milhares de pessoas disputam as mesmas poucas unidades de um mesmo produto no mesmo segundo.

### O problema

As reservas ficavam no Redis, com `DECR` e `INCR` num contador por item. Rápido, mas o estoque de verdade (o ledger) ficava no MySQL. Eram dois sistemas, então a etapa de "transformar a reserva em venda" não conseguia ser atômica entre eles: dava para decrementar num lado e falhar no outro. O Redis também não sabia nada sobre estoque distribuído em vários locais e exigia um cluster separado para operar.

A saída óbvia seria levar o contador para o MySQL: uma linha por item com uma coluna `quantidade`. Só que aí toda compra do mesmo produto precisa travar **a mesma linha**. Com mil pessoas comprando ao mesmo tempo, as transações fazem fila naquele lock, uma de cada vez, e o checkout começa a dar timeout. É isso que se chama **lock contention**: o gargalo não é CPU nem disco, é a espera pelo lock.

### A solução

Em 2026 a Shopify contou que trocou o Redis pelo MySQL 8, mas com um modelo diferente: **uma linha por unidade vendável**, e não uma linha por produto. Cada compra pega uma linha livre usando `SELECT ... FOR UPDATE SKIP LOCKED`.

O `SKIP LOCKED` muda o comportamento do lock: em vez de esperar uma linha que outra transação travou, o banco simplesmente pula para a próxima linha livre. Mil compradores simultâneos pegam mil linhas diferentes, sem fila.

Os outros detalhes do desenho:

- O pool de linhas é limitado (no máximo 1.000 por item e local) e reabastecido a partir do ledger. Um lock garante que só uma transação faça o reabastecimento por vez.
- A chave primária composta (`shop_id, inventory_item_id, inventory_group_id, id`) reduziu de dois para um o número de locks por reserva.
- Essas transações passaram a usar o nível de isolamento `READ COMMITTED`, para evitar os gap locks que o MySQL usa no `REPEATABLE READ`.
- Deadlocks apareceram porque dois fluxos travavam as mesmas tabelas em ordens diferentes. A correção foi padronizar a ordem dos locks.
- O gargalo mais difícil de achar nem era a reserva. Outro código do checkout segurava conexões do banco por tempo demais. O time marcou cada SQL com um comentário indicando o processo de negócio e mediu o tempo de conexão por processo no ProxySQL.
- A migração foi gradual: primeiro escrita dupla em modo sombra, com o Redis ainda sendo a fonte da verdade, depois a troca para o MySQL com um kill switch para voltar ao Redis, pod por pod.

### Trade-offs

- O limite de 1.000 linhas foi calculado a partir dos picos observados. Se um produto muito disputado esvazia o pool, a reserva espera o reabastecimento e fica mais lenta.
- As reservas dividem o banco com o resto do checkout, então saturar o pool de conexões continua sendo um risco.
- Uma linha por unidade ocupa mais espaço e exige o processo de reabastecimento. Um contador é muito mais simples.

### Quando outra abordagem seria melhor

Se o produto tem estoque baixo e pouca concorrência, um `UPDATE estoque SET quantidade = quantidade - 1 WHERE id = ? AND quantidade > 0` resolve com uma linha só e sem pool nenhum. O modelo por unidade se paga quando muita gente disputa o mesmo item ao mesmo tempo. E se a reserva não precisa ser atômica com nenhum outro dado (um contador de curtidas, por exemplo), o Redis sozinho continua sendo uma ótima escolha.

### Exemplo de uso

Uma venda de ingressos com assentos numerados tem exatamente esse formato: cada assento é uma linha, e muita gente tenta comprar ao mesmo tempo.

```sql
-- tabela: uma linha por assento
CREATE TABLE assentos (
  id          BIGINT PRIMARY KEY,
  evento_id   BIGINT NOT NULL,
  status      VARCHAR(10) NOT NULL DEFAULT 'livre', -- livre | reservado | vendido
  reservado_ate TIMESTAMP NULL
);

-- reserva: pega o primeiro assento livre sem esperar quem está travado
BEGIN;
SELECT id FROM assentos
 WHERE evento_id = 42 AND status = 'livre'
 ORDER BY id
 LIMIT 1
 FOR UPDATE SKIP LOCKED;

UPDATE assentos
   SET status = 'reservado', reservado_ate = NOW() + INTERVAL 10 MINUTE
 WHERE id = :id_retornado;
COMMIT;
```

Sem o `SKIP LOCKED`, duas transações que leem o mesmo "primeiro assento livre" ficariam uma esperando a outra. Com ele, a segunda pega o assento seguinte. O mesmo padrão aparece em filas de jobs implementadas em banco: vários workers fazem `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 10` e cada um pega um lote diferente.

### Conceitos relacionados no lab

- [Controle de Concorrência e Race Conditions](/labs/web-dev/banco-de-dados/08-controle-de-concorrencia/): lock pessimista, deadlock e ordem de locks
- [ACID](/labs/web-dev/banco-de-dados/04-acid/): por que a atomicidade entre reserva e ledger importava
- [Connection Pooling](/labs/web-dev/banco-de-dados/20-connection-pooling/): o gargalo de conexões seguradas
- [Escrita Dupla](/labs/web-dev/transacoes-distribuidas/04-escrita-dupla/): o risco de manter dois sistemas em sincronia, que a Shopify usou só durante a migração

## Uber Eats: sharding e localidade de consulta na busca

### Contexto e escala

A busca do Uber Eats roda sobre Apache Lucene e atende dezenas de milhões de requisições por dia. Quando você digita "pizza", o sistema precisa achar restaurantes e itens que entregam no seu endereço, ordenar por relevância e responder em poucos milissegundos.

### O problema

Um índice único com todos os restaurantes do mundo não cabe numa máquina nem responde rápido. Ele precisa ser dividido em shards. A pergunta é: dividir por quê? Se o critério for, digamos, o hash do ID do restaurante, toda busca precisa perguntar para **todos** os shards, porque os restaurantes perto de você estão espalhados por eles. É o pior caso de fan-out.

### A solução

A Uber usa **geo-sharding**: todos os dados de uma região ficam no mesmo shard. Uma busca em São Paulo vai só para os shards que cobrem São Paulo. Cada partição do Kafka que alimenta o índice corresponde a exatamente um shard, e um agregador stateless recebe a consulta, manda para os shards certos e junta os resultados.

O time testou dois jeitos de cortar o mapa:

- **Faixas de latitude**: o mundo é dividido em faixas horizontais, calculadas offline com Spark para que cada shard tenha volume parecido. A vantagem é que a carga acompanha o sol: quando é noite na Ásia, os shards de lá estão tranquilos. A desvantagem é que cidades muito densas ficam numa faixa só e geram shards desequilibrados.
- **Hexágonos H3**: o H3 é um sistema de grade hexagonal que a própria Uber abriu como open source. Os shards viram conjuntos de hexágonos (normalmente nas resoluções 2 ou 3), o que equilibra melhor as cidades densas.

Nos dois casos, restaurantes perto da borda de um shard são indexados nos dois lados, para que uma busca bem na fronteira não perca resultados.

A localidade também foi aplicada **dentro** do índice. Os documentos foram reordenados por cidade, depois restaurante, depois item do cardápio. Como dados parecidos ficam lado a lado, a compressão melhorou (índice cerca de 20% menor) e a recuperação caiu de 145 ms para 60 ms. O time ainda criou um índice por faixa de tempo de entrega: cada restaurante aparece uma vez por faixa de ETA em cada hexágono, e as faixas são consultadas em paralelo.

### Trade-offs

- Duplicação: restaurantes de borda e o índice por ETA ocupam mais armazenamento, em troca de latência menor.
- Um shard por região concentra o risco: um pico de pedidos numa cidade sobrecarrega aquele shard específico, não a frota inteira.
- O mapeamento entre região e shard precisa ser recalculado conforme a demanda muda.

### Quando outra abordagem seria melhor

Geo-sharding funciona porque quase toda consulta do Uber Eats tem um filtro de localização. Num sistema onde a consulta típica é "pedidos do cliente X", a chave natural é o ID do cliente. E se o volume cabe numa máquina, um índice geoespacial simples no banco (como o PostGIS ou os índices `2dsphere` do MongoDB) resolve sem shard nenhum.

### Exemplo de uso

A regra geral é: **escolha a chave de particionamento pelo filtro que aparece em quase toda consulta**. Um app de delivery pequeno que usa geohash para rotear consultas faria algo assim:

```ts
import ngeohash from "ngeohash";

// geohash com 4 caracteres ~ uma célula de 39 km x 19 km
function shardDaCelula(celula: string, totalShards: number): number {
  let hash = 0;
  for (const c of celula) hash = (hash * 31 + c.charCodeAt(0)) >>> 0;
  return hash % totalShards;
}

// o restaurante é indexado no shard da célula onde ele está
function shardDoRestaurante(lat: number, lng: number, totalShards: number): number {
  return shardDaCelula(ngeohash.encode(lat, lng, 4), totalShards);
}

// a busca consulta só os shards da célula do usuário e das 8 vizinhas
function shardsParaBusca(lat: number, lng: number, totalShards: number): Set<number> {
  const celula = ngeohash.encode(lat, lng, 4);
  const vizinhas = ngeohash.neighbors(celula);
  return new Set([celula, ...vizinhas].map((c) => shardDaCelula(c, totalShards)));
}
```

Incluir as células vizinhas é a versão simples da duplicação de borda que a Uber faz no índice: sem isso, um usuário bem na divisa entre duas células veria só metade dos restaurantes próximos.

### Conceitos relacionados no lab

- [Stateless e Particionamento](/labs/web-dev/escalabilidade/02-stateless-e-particionamento/): como escolher a chave de partição
- [Escalando o Banco de Dados](/labs/web-dev/escalabilidade/04-escalando-o-banco-de-dados/): sharding e seus problemas
- [Tipos de Busca](/labs/web-dev/banco-de-dados/15-tipos-de-busca/) e [Busca Full-Text](/labs/web-dev/banco-de-dados/16-busca-full-text-search/): índice invertido, a base do Lucene

## Cloudflare: o formato do cache e a localidade de memória

### Contexto e escala

O resolvedor de DNS 1.1.1.1 da Cloudflare (e outros produtos de DNS da empresa) guarda mais de 250 bilhões de entradas em cache, espalhadas por milhares de servidores. Cada entrada é a resposta de um domínio: o nome, os registros (A, AAAA, MX...) e o TTL.

### O problema

Com 250 bilhões de entradas, cada byte desperdiçado por entrada vira centenas de gigabytes na frota. A estrutura original, em Rust, era a forma "natural" de modelar uma resposta DNS: listas (`Vec`) de registros, cada registro com seus campos, strings para os nomes. Cada uma dessas peças tem um custo escondido. Um `Vec` guarda ponteiro, tamanho e capacidade. Cada registro é uma alocação separada na memória. E dados espalhados em várias alocações também são mais lentos de ler, porque o processador precisa buscar cada pedaço num lugar diferente da RAM em vez de ler um bloco contínuo que já está no cache da CPU.

### A solução

Em 2026 a Cloudflare descreveu cinco mudanças no formato da entrada:

- Trocar `Vec<T>` e `String` por `Box<[T]>` e `Box<str>`. Como o cache não cresce a lista depois de criada, o campo de capacidade é inútil. Foram 64 bytes a menos por entrada.
- Juntar três listas (as seções da resposta DNS) numa só, com offsets de 2 bytes indicando onde cada seção começa.
- Guardar o nome do dono do registro só quando ele é diferente do nome consultado, o que é raro.
- Colocar numa caixa (`Box`) as variantes grandes de registro, para que as pequenas e comuns (A e AAAA) não paguem pelo tamanho da maior.
- Por fim, guardar os registros como bytes crus no formato de rede do DNS, num único buffer contínuo, com 2 bytes de tamanho antes de cada registro.

O último passo é o que mais conversa com localidade de memória. Os dados de uma resposta ficam lado a lado numa só alocação, e a maior parte dos tipos de registro pode ser copiada direto do buffer para a resposta, sem montar campo por campo.

No benchmark, a entrada caiu de 953 para 420 bytes (56% menor), a inserção ficou 43% mais rápida e a consulta 19% mais rápida. Em produção, o p99 de memória por processo caiu de 9,3 GB para 5,3 GB. Somando a frota, foram cerca de 100 TB de RAM liberados, o equivalente à memória de uns 130 servidores.

### Trade-offs

- Colocar variantes numa caixa adiciona uma alocação e piora a localidade. Num tipo de registro (NAPTR), a entrada até ficou um pouco maior.
- Bytes crus não permitem acessar o registro N direto: para alternar a ordem das respostas (round-robin), agora é preciso percorrer o buffer. A Cloudflare considerou o custo desprezível.
- O código fica menos óbvio. Quem lê `Box<[u8]>` não vê mais a estrutura de uma resposta DNS.
- O ganho em produção foi menor que no benchmark, que usava dados sintéticos.

### Quando outra abordagem seria melhor

Esse nível de otimização só se paga quando a estrutura se repete bilhões de vezes. Num cache de aplicação com alguns milhões de chaves no Redis, o ganho de cortar 500 bytes por entrada é de poucos gigabytes, e a legibilidade do código vale mais. A lição geral, que serve para qualquer escala, é medir o tamanho real de cada entrada antes de comprar mais memória.

### Exemplo de uso

O mesmo raciocínio aparece em qualquer linguagem quando você guarda muitos objetos pequenos. Em JavaScript, um array de objetos espalha cada objeto pela memória. Uma estrutura em colunas, com arrays tipados, guarda os valores lado a lado:

```ts
// 1 milhão de objetos: cada um é uma alocação separada, com cabeçalho e ponteiros
const pontos = Array.from({ length: 1_000_000 }, (_, i) => ({ x: i, y: i * 2 }));

// mesma informação em colunas contínuas: 8 MB no total, sem objeto por item
const xs = new Float32Array(1_000_000);
const ys = new Float32Array(1_000_000);
for (let i = 0; i < xs.length; i++) { xs[i] = i; ys[i] = i * 2; }

// somar todos os x lê um bloco contínuo de memória, o que a CPU adora
let soma = 0;
for (let i = 0; i < xs.length; i++) soma += xs[i];
```

Bancos colunares (como ClickHouse e o formato Parquet) aplicam essa mesma ideia em disco: guardar junto o que é lido junto.

### Conceitos relacionados no lab

- [Cache e Redis](/labs/web-dev/escalabilidade/10-cache-e-redis/): políticas de cache e TTL
- [Latência, Throughput e Performance](/labs/web-dev/system-design/04-latencia-e-performance/): memória como gargalo

## Referências

- [We replaced Redis with MySQL for inventory reservations - and it scaled](https://shopify.engineering/scaling-inventory-reservations) - Emilie Noel, Shopify Engineering, en
- [SELECT - The Locking Clause](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE) - PostgreSQL, en
- [Optimizing Search Systems](https://www.infoq.com/articles/optimizing-search-systems) - Janani Narayanan e Karthik Ramasamy, InfoQ, en
- [H3: introdução](https://h3geo.org/docs/) - documentação oficial do H3, en
- [How we saved 100 terabytes of memory by optimizing 1.1.1.1's DNS cache](https://blog.cloudflare.com/dns-cache-memory-optimization-1111/) - Cloudflare, en
