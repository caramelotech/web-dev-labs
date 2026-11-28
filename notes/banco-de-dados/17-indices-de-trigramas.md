# Índices de Trigramas

A caixa de busca do painel administrativo pede "qualquer pedaço do código do pedido". Alguém digita `7F3A` e o sistema precisa achar `PED-2026-07F3A9`. A primeira versão sai assim:

```sql
SELECT * FROM pedidos WHERE codigo LIKE '%7F3A%';
```

Funciona, e com 5 milhões de pedidos demora alguns segundos por busca. Full-text não ajuda aqui, porque `7F3A` não é uma palavra, é um pedaço de uma. Esse é o espaço do **índice de trigramas**: acelerar busca por substring em qualquer posição, e de quebra medir o quanto duas strings se parecem.

## O problema do curinga à esquerda

Um índice B-tree guarda os valores ordenados, como um dicionário. Achar tudo que **começa** com `PED-2026` é fácil: o banco pula direto para aquele trecho da ordem e lê em sequência. Achar tudo que **contém** `7F3A` no meio não tem como, porque a ordem alfabética não diz nada sobre o que está no meio da string. O resultado é o banco lendo a tabela inteira e testando linha por linha (o `Seq Scan` explicado em [Índices e Planos de Execução](/labs/web-dev/banco-de-dados/14-indices-e-planos-de-execucao/)).

O Full-Text Search também não resolve esse caso. Ele quebra o texto em **palavras** e indexa palavras inteiras (detalhes em [Busca Full-Text](/labs/web-dev/banco-de-dados/16-busca-full-text-search/)). Isso é ótimo para "anel de prata", mas inútil para:

- um pedaço de código de produto, placa ou número de protocolo
- parte de um e-mail (`%silva%` em `joao.silva@exemplo.com`)
- um trecho de nome que a pessoa lembra pela metade

O índice de trigramas não olha para palavras nem para a ordem dos valores. Ele indexa pedacinhos de 3 caracteres.

## O que é um trigrama

Um trigrama é uma sequência de três caracteres consecutivos de uma string. A palavra `anel` tem os trigramas `ane` e `nel`.

O PostgreSQL, com a extensão `pg_trgm`, faz mais um ajuste: antes de quebrar, ele coloca **dois espaços antes e um espaço depois de cada palavra**. Assim o começo e o fim da palavra também viram trigramas, o que ajuda a diferenciar `anel` de `panela`:

```text
"anel"  ->  "  anel "  ->  "  a", " an", "ane", "nel", "el "
```

Outros detalhes do `pg_trgm`:

- caracteres que não são letras ou números contam como separadores de palavra (`foo|bar` vira duas palavras, `foo` e `bar`)
- a comparação não diferencia maiúsculas de minúsculas (na build padrão)

Para ver isso funcionando, existe a função `show_trgm`:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

SELECT show_trgm('anel');
-- {"  a"," an",ane,"el ",nel}
```

## Como funciona o índice de trigramas

O índice é um **índice invertido**, a mesma ideia do full-text: em vez de "linha -> texto", ele guarda "trigrama -> linhas onde ele aparece".

Na busca, o banco faz três passos:

1. Quebra o padrão buscado em trigramas (`%7F3A%` vira `7f3`, `f3a`)
2. Pega no índice a lista de linhas de cada trigrama e cruza as listas: só sobram as linhas que têm **todos** eles
3. Reconfere o padrão original (`LIKE '%7F3A%'`) só nessas candidatas

```mermaid
flowchart LR
    Q["LIKE '%7F3A%'"] --> T["trigramas: 7f3, f3a"]
    T --> L1["7f3 -> linhas 12, 40, 81, 300"]
    T --> L2["f3a -> linhas 40, 81, 512"]
    L1 --> I["interseção: 40, 81"]
    L2 --> I
    I --> R["reconfere o LIKE em 40 e 81"]
    R --> F["resultado final"]
```

O passo 3 existe porque ter todos os trigramas não garante ter a sequência. A string `7f3 ... f3a` tem `7f3` e `f3a`, mas não tem `7F3A` junto. Isso é um **falso positivo**, e a reconferência elimina. O contrário não acontece: se a linha contém `7F3A`, ela obrigatoriamente contém os dois trigramas, então o índice nunca deixa um resultado certo de fora (não há **falso negativo**).

A vantagem é que a reconferência cara acontece em poucas linhas, não em milhões.

## Trigramas no PostgreSQL com pg_trgm

### Criando o índice

A extensão `pg_trgm` vem com o PostgreSQL, só precisa ser ativada. O índice usa um **operator class** (`opclass`) que diz ao banco como tratar a coluna como trigramas:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- GIN, a escolha mais comum
CREATE INDEX idx_pedidos_codigo_trgm
    ON pedidos USING GIN (codigo gin_trgm_ops);

-- GiST, alternativa (diferenças mais abaixo)
CREATE INDEX idx_clientes_nome_trgm
    ON clientes USING GIST (nome gist_trgm_ops);
```

Sem o `gin_trgm_ops`, um `USING GIN (codigo)` simplesmente não funciona numa coluna de texto. O opclass é o que transforma a coluna em trigramas.

As variações de sempre também valem aqui:

```sql
-- índice de expressão: a query precisa usar a mesma expressão
CREATE INDEX idx_usuarios_email_trgm
    ON usuarios USING GIN (lower(email) gin_trgm_ops);

-- índice parcial: só pedidos que ainda importam
CREATE INDEX idx_pedidos_abertos_trgm
    ON pedidos USING GIN (codigo gin_trgm_ops)
    WHERE status <> 'arquivado';
```

### LIKE, ILIKE e regex sem âncora

Desde o PostgreSQL 9.1, o índice de trigramas acelera `LIKE` e `ILIKE` com curinga em qualquer posição. Desde o 9.3, acelera também expressões regulares com `~` e `~*`.

```sql
SELECT * FROM pedidos WHERE codigo ILIKE '%7f3a%';
SELECT * FROM usuarios WHERE email ~ 'silva[0-9]+@';
```

O efeito aparece no `EXPLAIN ANALYZE`. Sem o índice, o plano mostra algo como:

```text
Seq Scan on pedidos  (actual time=0.031..1840.512 rows=3 loops=1)
  Filter: ((codigo)::text ~~ '%7F3A%'::text)
  Rows Removed by Filter: 4999997
```

Com o índice GIN de trigramas, o mesmo `SELECT` vira:

```text
Bitmap Heap Scan on pedidos  (actual time=0.210..0.243 rows=3 loops=1)
  Recheck Cond: ((codigo)::text ~~ '%7F3A%'::text)
  Rows Removed by Index Recheck: 1
  ->  Bitmap Index Scan on idx_pedidos_codigo_trgm
        Index Cond: ((codigo)::text ~~ '%7F3A%'::text)
```

O `Recheck Cond` é o passo 3 do diagrama, e o `Rows Removed by Index Recheck` mostra os falsos positivos sendo descartados. Os números acima são ilustrativos. O que importa é o formato: o tempo deixa de crescer junto com o tamanho da tabela.

O índice de trigramas também atende `=`, mas para igualdade pura um B-tree comum é mais eficiente. Se a coluna precisa das duas coisas (busca exata e por pedaço), crie os dois índices.

### Similaridade e busca fuzzy

O mesmo índice serve para outra coisa: medir o quanto duas strings se parecem. A função `similarity` conta os trigramas em comum e divide pelo total de trigramas distintos das duas, devolvendo um número entre 0 e 1:

```sql
SELECT similarity('anel', 'aneu');
-- 0.42857143
```

Dá para conferir na mão. `anel` tem `"  a"`, `" an"`, `ane`, `nel`, `"el "`, e `aneu` tem `"  a"`, `" an"`, `ane`, `neu`, `"eu "`. São 3 trigramas em comum num total de 7 distintos, e 3/7 dá 0,43.

O operador `%` responde "essas strings são parecidas o bastante?", usando o limiar `pg_trgm.similarity_threshold`, que vem em **0.3**. Isso é busca fuzzy: perdoar erro de digitação (o conceito geral está em [Tipos de Busca](/labs/web-dev/banco-de-dados/15-tipos-de-busca/)).

```sql
-- quem digitou "aneu" ainda encontra "anel"
SELECT nome, similarity(nome, 'aneu') AS score
FROM produtos
WHERE nome % 'aneu'
ORDER BY score DESC
LIMIT 10;

-- ajustar o limiar só para esta sessão
SET pg_trgm.similarity_threshold = 0.4;
```

Quando o texto da coluna é longo (uma descrição, um nome completo) e o termo buscado é curto, `similarity` sai baixo mesmo quando o termo está lá dentro, porque a string longa tem muitos trigramas que não batem. Para esse caso existem duas variações:

| Função                   | Operador | Limiar padrão | O que mede                                                                  |
| ------------------------ | -------- | ------------- | --------------------------------------------------------------------------- |
| `similarity`             | `%`      | 0.3           | semelhança entre as duas strings inteiras                                   |
| `word_similarity`        | `<%`     | 0.6           | o quanto o termo bate com algum trecho contínuo do texto                    |
| `strict_word_similarity` | `<<%`    | 0.5           | igual ao anterior, mas respeitando o começo e o fim das palavras            |

Para ordenar pelos mais parecidos, existe o operador de distância `<->`, que vale `1 - similarity`:

```sql
SELECT nome FROM produtos ORDER BY nome <-> 'aneu' LIMIT 5;
```

Esse `ORDER BY ... LIMIT` com `<->` só usa índice se ele for **GiST** (é a chamada busca KNN, "os K vizinhos mais próximos"). Com GIN, o banco filtra pelo índice mas ordena na mão.

#### Combinando com full-text

Trigrama e full-text se completam. O full-text não perdoa erro de digitação, e o trigrama não entende plural nem radical. A documentação do `pg_trgm` sugere um caminho para o clássico "você quis dizer...":

```sql
-- 1. tabela com todas as palavras do acervo (sem stemming, por isso 'simple')
CREATE TABLE palavras AS
SELECT word FROM ts_stat('SELECT to_tsvector(''simple'', descricao) FROM produtos');

-- 2. índice de trigramas nas palavras
CREATE INDEX idx_palavras_trgm ON palavras USING GIN (word gin_trgm_ops);

-- 3. sugestão para o termo digitado errado
SELECT word FROM palavras WHERE word % 'camies' ORDER BY similarity(word, 'camies') DESC LIMIT 3;
```

A busca principal continua no full-text; a tabela de palavras serve só para corrigir o termo antes. Ela é estática, então precisa ser regerada de tempos em tempos.

### GIN ou GiST

Os dois tipos de índice aceitam `LIKE`, `ILIKE`, regex, `=` e os operadores de similaridade. A diferença está no resto:

| Ponto                         | GIN (`gin_trgm_ops`)                 | GiST (`gist_trgm_ops`)                                 |
| ----------------------------- | ------------------------------------ | ------------------------------------------------------ |
| Velocidade de busca           | mais rápido, costuma ser o padrão    | mais lento, faz mais rechecagem                        |
| Custo de escrita e de criação | mais alto                            | mais baixo                                             |
| Ordenação por `<->` (KNN)     | não usa o índice                     | usa o índice                                           |
| Ajuste fino                   | -                                    | `siglen` (tamanho da assinatura, padrão 12 bytes)      |

O `siglen` do GiST troca tamanho por precisão: `gist_trgm_ops(siglen=32)` gera um índice maior, com menos falsos positivos.

Regra prática: GIN para filtrar (`LIKE`, `%`), GiST quando o caso principal é "me dê os 10 mais parecidos" com `ORDER BY <->`. 🎯

## Trigramas em outros bancos

O suporte varia bastante:

- **CockroachDB** tem índice de trigramas compatível com a sintaxe do Postgres (`USING GIN (coluna gin_trgm_ops)`) e também uma forma própria: `CREATE INVERTED INDEX ON tabela (coluna gin_trgm_ops)`. Lá, GIN e GiST são implementados do mesmo jeito, então os nomes são sinônimos. Acelera `=`, `LIKE`, `ILIKE` e `%`, mas não tem `word_similarity`, os operadores de distância `<->` nem aceleração de regex.
- **MySQL** não tem índice de trigramas. O mais próximo é o parser `ngram` do índice `FULLTEXT`, que quebra o texto em pedaços de tamanho fixo (2 caracteres por padrão, configurável por `ngram_token_size`). Ele foi pensado para chinês, japonês e coreano, idiomas sem espaço entre palavras, e funciona pela sintaxe de full-text (`MATCH ... AGAINST`), não pelo `LIKE`.
- **SQL Server** não tem nada nativo. Quem precisa monta na mão, como na próxima seção.

## Implementando na mão: o caso do SQL Server

Em 2017, Paul White publicou no SQLPerformance.com uma implementação completa de trigramas no SQL Server. Mesmo que você nunca use SQL Server, ela mostra por dentro tudo que o `pg_trgm` faz sozinho.

A estrutura tem quatro peças:

1. **Uma função que gera os trigramas** de uma string (só os alfanuméricos, sem repetição)
2. **Uma tabela auxiliar** `(trigrama, id)` com uma linha para cada trigrama de cada registro, e um índice clusterizado nessa ordem para buscar trigrama rápido
3. **Uma contagem por trigrama** (uma view indexada com `COUNT` agrupado por trigrama), para saber quais trigramas são raros
4. **A busca**, que junta tudo:

```mermaid
flowchart TD
    A["termo: %1234%5678%"] --> B["gera os trigramas do termo"]
    B --> C{"tem algum trigrama?"}
    C -->|não, menos de 3 caracteres| D["fallback: scan com LIKE"]
    C -->|sim| E["escolhe os 3 mais raros pela contagem"]
    E --> F["busca os ids de cada um e faz a interseção"]
    F --> G["LIKE original só nesses ids"]
```

O truque de escolher os trigramas **mais seletivos** é o que deixa a busca rápida. No exemplo do artigo, cada um dos três trigramas escolhidos aparecia em cerca de 11 mil linhas; a primeira interseção deixou 1.004, a segunda deixou 7. O `LIKE` final rodou em 7 linhas.

Manter a tabela auxiliar em dia é responsabilidade sua. O artigo usa triggers (assunto de [Views e Triggers](/labs/web-dev/banco-de-dados/03-views-e-triggers/)): no `INSERT`, gera e insere os trigramas das linhas novas; no `DELETE`, remove; no `UPDATE`, remove e insere de novo. Se os dados quase não mudam, ou se tolera atraso, um rebuild agendado resolve com menos complexidade.

Os números, numa tabela de 1 milhão de strings de 20 caracteres num notebook:

- a busca por `%1234%5678%` caiu de cerca de 2,1 s com `LIKE` para cerca de 15 ms
- a tabela de trigramas ficou com quase 18 milhões de linhas e 190 MB (já comprimida), contra 32 MB da tabela original

Esse segundo número é o preço de qualquer índice de trigramas, nativo ou feito na mão.

## Trade-offs e quando não usar

Trigrama resolve bem um problema específico e cobra por isso:

- **Ocupa espaço.** Cada string vira vários trigramas, e o índice pode ficar maior que a própria tabela, como no exemplo acima.
- **Escrita fica mais cara.** Todo `INSERT` e `UPDATE` na coluna precisa atualizar muitas entradas do índice. Em tabela com escrita pesada, isso aparece.
- **Termo curto não aproveita o índice.** Com menos de 3 caracteres, não sai trigrama nenhum. No Postgres, um padrão sem trigramas extraíveis vira uma varredura do índice inteiro, que pode ser mais lenta que a da tabela. Vale exigir um mínimo de caracteres na caixa de busca.
- **Termo pouco seletivo pode piorar.** Se o termo aparece em boa parte da tabela (`%a%`, `%com%` numa coluna de e-mails), o índice devolve quase tudo como candidato e ainda tem a rechecagem. Leitores do artigo do SQL Server relataram buscas amplas mais lentas que o `LIKE` puro.
- **Tabela pequena não compensa.** Com alguns milhares de linhas, o `LIKE` com scan já responde rápido. Meça antes com [Diagnóstico de Queries Lentas](/labs/web-dev/banco-de-dados/19-diagnostico-de-queries-lentas/).

Para escolher entre as opções de busca textual:

| Situação                                                  | Use                                                    |
| --------------------------------------------------------- | ------------------------------------------------------ |
| Busca pelo começo (`LIKE 'PED-2026%'`)                    | B-tree comum                                           |
| Pedaço de string em qualquer posição (código, e-mail)     | Índice de trigramas                                    |
| Tolerar erro de digitação em nomes curtos                 | Trigrama com `%` ou `<->`                              |
| Texto livre com relevância, plural e radical              | Full-Text Search                                       |
| Full-text que também perdoa erro de digitação             | Full-text + tabela de palavras com trigrama            |
| Volume muito grande, facetas, autocomplete sofisticado    | Motor de busca dedicado (Elasticsearch, OpenSearch)    |

## Referências

- [PostgreSQL: pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html) - PostgreSQL Global Development Group, en
- [Trigram Indexes](https://docs.cockroachlabs.com/docs/stable/trigram-indexes) - Cockroach Labs, en
- [Use cases for trigram indexes (when not to use Full Text Search)](https://www.cockroachlabs.com/blog/use-cases-trigram-indexes/) - Cockroach Labs, en
- [Trigram Wildcard String Search in SQL Server](https://sqlperformance.com/2017/09/sql-performance/sql-server-trigram-wildcard-search) - Paul White, en
- [MySQL: ngram Full-Text Parser](https://dev.mysql.com/doc/refman/8.4/en/fulltext-search-ngram.html) - Oracle, en
