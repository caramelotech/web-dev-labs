# NoSQL e Bancos Especializados

Até aqui, as notas de banco de dados giram em torno do modelo relacional: tabelas, linhas, colunas fixas, chaves estrangeiras (veja [SQL](/labs/web-dev/banco-de-dados/01-sql/)). NoSQL é o nome guarda-chuva para bancos que abrem mão desse modelo rígido em troca de outra coisa, geralmente mais flexibilidade no formato dos dados ou mais facilidade para escalar horizontalmente.

O nome é enganoso: "NoSQL" não significa "sem SQL" ao pé da letra (vários bancos NoSQL têm sua própria linguagem de consulta parecida com SQL), o sentido mais aceito hoje é "not only SQL", um jeito diferente de modelar dados, não necessariamente a negação do relacional.

## Categorias de banco NoSQL

NoSQL não é um modelo único, é uma família de quatro modelos de dados diferentes, cada um resolvendo um problema específico. Depois delas vêm os bancos especializados, feitos para um padrão de acesso só.

### Key-value

O modelo mais simples: cada dado é guardado como um par chave/valor, parecido com um dicionário gigante. A aplicação só sabe fazer duas operações de verdade, buscar pela chave e gravar na chave, sem consultar o conteúdo do valor.

```text
chave: "sessao:usuario:42"
valor: { "logado": true, "carrinho": [12, 87] }
```

- **Quando usar:** cache, sessão de usuário, contadores, filas simples, qualquer dado que é sempre acessado por um identificador único e não precisa de busca por conteúdo.
- **Exemplos:** Redis, DynamoDB (também opera como key-value).

### Document

Guarda cada registro como um documento (geralmente JSON ou BSON), que pode ter estrutura aninhada e campos que variam de um documento para outro dentro da mesma coleção. Diferente do key-value, o banco consegue consultar e indexar campos dentro do documento, não só a chave.

```json
{
  "_id": "u42",
  "nome": "Ana",
  "enderecos": [
    { "tipo": "casa", "cidade": "São Paulo" },
    { "tipo": "trabalho", "cidade": "Campinas" }
  ]
}
```

- **Quando usar:** dados que naturalmente têm estrutura de objeto, com campos opcionais ou aninhados, como perfis de usuário, catálogos de produto ou conteúdo de CMS.
- **Exemplos:** MongoDB, Couchbase.

### Wide-column

Parece uma tabela à primeira vista (linhas e colunas), mas cada linha pode ter um conjunto diferente de colunas, e o banco é otimizado para escrever e ler colunas específicas de bilhões de linhas rapidamente, em vez de linhas inteiras. É desenhado para escala massiva de escrita, distribuída entre muitos nós.

```text
Linha: usuario_42
  coluna "nome"        -> "Ana"
  coluna "ultimo_login" -> "2026-08-20"
  (outra linha pode nem ter a coluna "ultimo_login")
```

- **Quando usar:** séries temporais, dados de sensores/IoT, catálogos gigantes, qualquer cenário com volume altíssimo de escrita distribuída globalmente.
- **Exemplos:** Cassandra, HBase.

### Graph

Modela os dados como nós (entidades) e arestas (relacionamentos entre elas), otimizado justamente para consultas que atravessam relacionamentos, algo que um banco relacional só consegue fazer com vários `JOIN`s encadeados, cada vez mais lentos conforme a profundidade da busca cresce.

```mermaid
graph LR
    Ana((Ana)) -->|segue| Bruno((Bruno))
    Bruno -->|segue| Carla((Carla))
    Ana -->|amigo de| Carla
```

- **Quando usar:** redes sociais (quem segue quem), sistemas de recomendação, detecção de fraude (encontrar padrões de conexão suspeitos), grafos de conhecimento.
- **Exemplos:** Neo4j, Amazon Neptune.

Os bancos já detalhados na nota de [Escolha de Banco de Dados na Prática](/labs/web-dev/banco-de-dados/07-escolha-de-banco-de-dados/) se encaixam nessas categorias: Redis e DynamoDB são key-value, MongoDB é document, Cassandra é wide-column.

## SQL vs NoSQL

A pergunta "SQL ou NoSQL" não tem uma resposta certa isolada, ela depende do que o sistema precisa em cada uma dessas frentes:

| Critério                 | SQL (relacional)                                                                                      | NoSQL                                                                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Consistência             | Forte por padrão, com garantias [ACID](/labs/web-dev/banco-de-dados/04-acid/) completas em transações | Varia por banco e por configuração; muitos priorizam disponibilidade (veja [CAP](/labs/web-dev/banco-de-dados/05-teorema-de-cap/))         |
| Escalabilidade           | Verticalmente fácil, horizontalmente exige esforço extra (sharding manual, ferramentas externas)      | Pensado para escalar horizontalmente desde o design                                                                                        |
| Flexibilidade do esquema | Esquema fixo, definido antes de gravar dados (`CREATE TABLE`), alterar depois custa uma migração      | Esquema flexível ou inexistente, cada registro pode ter formato próprio                                                                    |
| Modelo de dados          | Tabelas normalizadas, relacionamentos via chave estrangeira e `JOIN`                                  | Depende da categoria: chave-valor, documento, colunar ou grafo                                                                             |
| Casos de uso típicos     | Dados com relacionamentos claros e regras de negócio rígidas: financeiro, estoque, pedidos            | Dados de alto volume, formato variável ou fortemente ligados a um padrão de acesso específico: sessões, catálogos, feeds, séries temporais |

Na prática, a escolha segue o mesmo raciocínio já visto na nota de [Escolha de Banco de Dados](/labs/web-dev/banco-de-dados/07-escolha-de-banco-de-dados/): comece pela pergunta "que tipo de garantia esse dado específico precisa, e que formato ele naturalmente tem", não pela preferência por uma tecnologia. Um sistema real frequentemente usa os dois ao mesmo tempo, um banco relacional para pedidos e pagamentos, e um banco key-value ao lado só para sessão e cache.

## Bancos especializados

As quatro famílias acima são as que costumam aparecer sob o nome NoSQL, mas a lista de tipos de banco não para nelas. Alguns bancos são feitos para um único padrão de acesso e fazem isso muito melhor que um banco de uso geral. Vários nem são "NoSQL" no sentido estrito: o TimescaleDB é PostgreSQL com uma extensão, e o SQLite é relacional.

### Time-series

Bancos de séries temporais guardam medições com um carimbo de tempo: uso de CPU a cada 10 segundos, temperatura de um sensor, cotação de uma ação, número de pedidos por minuto. Esse dado tem um formato muito previsível. Quase toda escrita é um insert com o horário atual, quase nunca há update, e as consultas são sempre por intervalo de tempo ("média da última hora", "pico da semana").

Os bancos dessa família aproveitam isso de algumas formas:

- Particionam por tempo automaticamente. No TimescaleDB, uma tabela vira uma *hypertable* dividida em pedaços (chunks) por intervalo, e uma consulta da última hora só lê os chunks recentes.
- Aplicam políticas de retenção que apagam dados velhos em blocos inteiros. Derrubar um chunk é muito mais barato que um `DELETE` linha a linha.
- Fazem downsampling: os dados brutos dos últimos 7 dias ficam com resolução de segundos, e os mais antigos são resumidos em médias por hora, ocupando uma fração do espaço.
- Comprimem bem, porque valores vizinhos no tempo costumam ser parecidos.

```sql
-- TimescaleDB: uma tabela comum vira hypertable particionada por tempo
CREATE TABLE metricas (
  horario     TIMESTAMPTZ NOT NULL,
  servico     TEXT NOT NULL,
  latencia_ms DOUBLE PRECISION
);
SELECT create_hypertable('metricas', 'horario');

-- p99 de latência por serviço em janelas de 5 minutos, na última hora
SELECT time_bucket('5 minutes', horario) AS janela, servico,
       percentile_cont(0.99) WITHIN GROUP (ORDER BY latencia_ms) AS p99
  FROM metricas
 WHERE horario > now() - INTERVAL '1 hour'
 GROUP BY janela, servico
 ORDER BY janela;
```

- **Quando usar:** métricas de observabilidade, IoT, dados financeiros por instante, qualquer coisa em que a pergunta principal é "como isso variou no tempo".
- **Exemplos:** TimescaleDB (extensão do PostgreSQL), InfluxDB, Prometheus (que tem o próprio armazenamento de séries temporais).

### Search

Bancos de busca são construídos em cima de um **índice invertido**: em vez de "documento -> palavras", guardam "palavra -> documentos onde ela aparece". Isso permite encontrar textos por palavras, tolerar erros de digitação e ordenar os resultados por relevância, coisas que um `LIKE '%termo%'` não faz bem. Os detalhes estão em [Tipos de Busca](/labs/web-dev/banco-de-dados/15-tipos-de-busca/) e [Busca Full-Text](/labs/web-dev/banco-de-dados/16-busca-full-text-search/).

- **Quando usar:** busca de produtos, busca em documentos, análise de logs.
- **Exemplos:** Elasticsearch e OpenSearch (um fork do Elasticsearch criado em 2021).

### Vector

Um **embedding** é uma lista de números (um vetor, normalmente com centenas de dimensões) gerada por um modelo de machine learning para representar o significado de um texto, imagem ou áudio. Dois textos com sentido parecido geram vetores próximos, mesmo sem nenhuma palavra em comum. Bancos vetoriais guardam esses vetores e respondem à pergunta "quais são os itens mais parecidos com este?".

Comparar o vetor da consulta com milhões de vetores, um a um, seria lento demais. Por isso esses bancos usam índices de **vizinho mais próximo aproximado** (ANN, de *approximate nearest neighbor*), como HNSW e IVFFlat. Eles encontram quase sempre os itens mais parecidos, muito mais rápido, aceitando errar um ou outro.

```sql
-- pgvector: vetores dentro do PostgreSQL
CREATE EXTENSION vector;
CREATE TABLE documentos (
  id        BIGSERIAL PRIMARY KEY,
  conteudo  TEXT,
  embedding VECTOR(1536)
);
CREATE INDEX ON documentos USING hnsw (embedding vector_cosine_ops);

-- os 5 documentos mais próximos do vetor da pergunta (<=> é a distância de cosseno)
SELECT id, conteudo
  FROM documentos
 ORDER BY embedding <=> :vetor_da_pergunta
 LIMIT 5;
```

- **Quando usar:** busca semântica (explicada em [Tipos de Busca](/labs/web-dev/banco-de-dados/15-tipos-de-busca/)), recomendação por similaridade, RAG (buscar trechos relevantes para entregar a um modelo de linguagem).
- **Exemplos:** pgvector (extensão do PostgreSQL), Pinecone, Qdrant, Milvus.

### Analítico (OLAP)

Os bancos vistos até aqui são feitos para **OLTP** (processamento de transações): muitas operações pequenas, cada uma lendo ou gravando poucas linhas, como "grava este pedido" ou "busca o usuário 42". Bancos analíticos são feitos para **OLAP** (processamento analítico): poucas consultas, mas cada uma varrendo bilhões de linhas para calcular agregados, como "faturamento por estado e por mês nos últimos três anos".

O truque principal é o **armazenamento colunar**. Num banco orientado a linha, os dados de cada pedido ficam juntos no disco. Num banco colunar, os valores de cada coluna ficam juntos: todos os valores de `valor`, depois todos os de `estado`, e assim por diante.

```text
Orientado a linha (OLTP)          Colunar (OLAP)
[1, SP, 120.00, 2026-01-03]       id:     [1, 2, 3, ...]
[2, RJ,  89.90, 2026-01-03]       estado: [SP, RJ, SP, ...]
[3, SP,  45.50, 2026-01-04]       valor:  [120.00, 89.90, 45.50, ...]
                                  data:   [2026-01-03, 2026-01-03, ...]
```

Um `SELECT estado, SUM(valor) ... GROUP BY estado` só precisa ler duas colunas, e não as linhas inteiras. Valores parecidos lado a lado também comprimem muito bem.

Não confunda com o wide-column visto acima. O Cassandra organiza os dados por linha (com colunas flexíveis) e é feito para escrita em massa e leitura por chave, não para agregações sobre a tabela inteira.

- **Quando usar:** dashboards de negócio, relatórios, análise de eventos de produto, data warehouse. Não serve como banco principal da aplicação, porque atualizar uma linha específica é caro.
- **Exemplos:** ClickHouse (instalável ou gerenciado), BigQuery e Snowflake (data warehouses gerenciados na nuvem).

### Embarcado

Um banco embarcado não é um servidor: é uma biblioteca que roda dentro do processo da aplicação e grava num arquivo local. Não tem rede, porta, usuário nem senha. A aplicação abre o arquivo e consulta.

- **SQLite** é o banco embarcado relacional (OLTP). Está em todo celular, navegador e em muitos apps de desktop. Para sites com pouca escrita concorrente, aguenta bem mais do que costuma se imaginar.
- **DuckDB** é o equivalente analítico (OLAP), colunar, ótimo para consultar arquivos CSV e Parquet grandes direto de um script ou notebook.

```python
import duckdb

# consulta um Parquet de alguns GB sem subir servidor nenhum
duckdb.sql("""
    SELECT estado, SUM(valor) AS total
      FROM 'pedidos-2026.parquet'
     GROUP BY estado
     ORDER BY total DESC
""").show()
```

- **Quando usar:** apps mobile e desktop, testes automatizados, ferramentas de linha de comando, análise local de dados.
- **Limitação:** como tudo fica num arquivo de uma máquina, vários servidores não conseguem escrever no mesmo banco. O SQLite, em particular, aceita um escritor por vez.

## Mapa dos tipos de banco

| Tipo        | Pergunta que ele responde bem                   | Exemplos                        |
| ----------- | ----------------------------------------------- | ------------------------------- |
| Relacional  | "Quais pedidos deste cliente, com seus itens?"  | PostgreSQL, MySQL               |
| Document    | "Me dá o perfil inteiro deste usuário"          | MongoDB                         |
| Key-value   | "Qual o valor desta chave?"                     | Redis, DynamoDB                 |
| Wide-column | "Grava milhões de eventos por segundo"          | Cassandra                       |
| Graph       | "Quem são os amigos dos amigos de Ana?"         | Neo4j                           |
| Time-series | "Como esta métrica variou na última hora?"      | TimescaleDB, InfluxDB           |
| Search      | "Quais produtos combinam com 'tênis corrida'?"  | Elasticsearch, OpenSearch       |
| Vector      | "Quais textos têm sentido parecido com este?"   | pgvector, Pinecone              |
| Analítico   | "Faturamento por estado nos últimos três anos?" | ClickHouse, BigQuery, Snowflake |
| Embarcado   | "Preciso de um banco sem servidor nenhum"       | SQLite, DuckDB                  |

## Um banco ou vários?

Com tantas opções, a tentação é escolher um banco para cada tipo de dado logo no começo. Na maioria dos sistemas, isso é um erro. O conselho mais seguro é: **comece com um banco relacional e só adicione outro quando um padrão de consulta real, medido, exigir**.

O PostgreSQL, em especial, cobre boa parte da lista sozinho, com recursos nativos ou extensões:

- `JSONB` para dados com formato de documento, com índices dentro do JSON;
- busca full-text nativa (`tsvector`) para buscas simples;
- pgvector para busca vetorial;
- TimescaleDB para séries temporais.

Isso não quer dizer que ele substitui um Elasticsearch numa busca de catálogo com milhões de produtos e regras de relevância sofisticadas, nem um ClickHouse varrendo bilhões de linhas. Quer dizer que dá para ir longe antes de precisar deles.

O custo de um segundo banco raramente está em instalá-lo. Está em mantê-lo **em sincronia** com o primeiro. O jeito ingênuo é a aplicação gravar nos dois:

```ts
await postgres.query("INSERT INTO produtos ...", dados);
await elasticsearch.index({ index: "produtos", document: dados }); // e se esta chamada falhar?
```

Se a segunda chamada falhar, os dois bancos passam a discordar, e ninguém percebe até um cliente reclamar que o produto não aparece na busca. É o problema da [escrita dupla](/labs/web-dev/transacoes-distribuidas/04-escrita-dupla/). A solução mais comum é ter uma única fonte da verdade (o banco relacional) e propagar as mudanças para os outros de forma assíncrona e confiável, com o [Outbox Pattern](/labs/web-dev/transacoes-distribuidas/05-outbox-pattern/) ou com CDC (change data capture), que lê o log de alterações do banco. Os outros bancos viram cópias derivadas, que podem ser reconstruídas do zero se algo der errado.

Na prática, cada banco a mais precisa se pagar com um ganho que dá para medir (latência, custo, uma funcionalidade que o banco principal não oferece), porque ele cobra em operação, monitoramento, backup e sincronização enquanto existir.

## Referências

- [Appropriate Uses For SQLite](https://www.sqlite.org/whentouse.html) - SQLite, en
- [Why DuckDB](https://duckdb.org/why_duckdb) - DuckDB, en
- [pgvector](https://github.com/pgvector/pgvector) - repositório oficial, en
- [TimescaleDB documentation](https://docs.timescale.com/) - Timescale, en
- [What is ClickHouse?](https://clickhouse.com/docs/intro) - ClickHouse, en
