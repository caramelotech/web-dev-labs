# Casos Reais: Pré-computação e Processamento em Escala

Nem todo dado precisa ser calculado na hora em que alguém pede. Os dois casos desta nota mostram a decisão de **quando** processar. O Spotify calcula tudo antes, porque sabe o dia e a hora em que todo mundo vai abrir o app. O Pinterest fez o caminho inverso: tinha dados que chegavam com mais de um dia de atraso e passou a processar continuamente, sem abrir mão das garantias que o processamento em lote dava. O roteiro de leitura de cada caso está em [Casos Reais: Concorrência, Dados e Memória](/labs/web-dev/estudos-de-caso/02-casos-reais-concorrencia-e-dados/).

## Spotify: pré-computação e capacity planning no Wrapped

### Contexto e escala

O Wrapped é a retrospectiva anual do Spotify. Ele é liberado para todos no mesmo dia, com hora marcada e campanha de marketing. Na edição de 2025, uma das novidades foi o "Archive": até cinco dias marcantes do ano de cada usuário, cada um com um texto personalizado gerado por um modelo de linguagem. Eram cerca de 350 milhões de usuários elegíveis e 1,4 bilhão de relatórios.

### O problema

O formato de tráfego do Wrapped é um degrau, não uma rampa. Num minuto quase ninguém está olhando, no seguinte milhões de pessoas abrem o app. Auto-scaling funciona reagindo à carga observada: ele percebe o aumento, sobe novas instâncias, e elas levam um tempo para ficar prontas. Num degrau, esse tempo de reação vira erro e timeout justo no momento de maior visibilidade do ano.

Gerar o texto na hora seria ainda pior: cada relatório exige uma chamada a um modelo de linguagem. Bilhões de chamadas concentradas em poucas horas não caberiam em nenhuma capacidade razoável.

### A solução

O Spotify separou o trabalho em duas fases.

**Antes do lançamento, pré-computação em lote.** Um pipeline distribuído escolhe os dias marcantes de cada usuário a partir de heurísticas com ordem de prioridade, e um modelo menor, ajustado (fine-tuned) a partir de exemplos de referência gerados por um modelo maior, escreve os textos. Todo o 1,4 bilhão de relatórios foi gerado num lote só, ao longo de quatro dias, e gravado num banco chave-valor.

Dois detalhes de gravação evitam problemas de concorrência:

- Cada data é uma coluna separada na linha do usuário (no formato `AAAAMMDD`). Escritas paralelas de dias diferentes do mesmo usuário nunca disputam o mesmo campo, então não precisam de lock.
- O conteúdo do relatório é gravado antes do marcador de "concluído". Quem lê nunca encontra um relatório marcado como pronto e ainda vazio.

**No lançamento, só leitura.** O app busca um resultado já pronto. E mesmo assim o time não confiou no auto-scaling: os pods e a capacidade do banco foram aumentados horas antes, e carga sintética foi aplicada antes de abrir para o público.

A qualidade também foi verificada por amostragem. Um modelo avaliador (LLM-as-judge) leu cerca de 165 mil relatórios e deu notas de precisão, segurança, tom e formatação. Foi assim que apareceu um bug de fuso horário no cálculo dos dias, e os relatórios afetados foram apagados e gerados de novo.

```mermaid
flowchart LR
    subgraph Antes[Semanas antes]
      H[Histórico de 1 ano] --> P[Pipeline em lote]
      P --> M[Modelo gera textos]
      M --> KV[(Banco chave-valor)]
      KV --> Q[Avaliação por amostragem]
    end
    subgraph Dia[Dia do lançamento]
      U[App] -->|leitura simples| KV
    end
```

### Trade-offs

- Pré-computar significa calcular para quem nunca vai abrir o Wrapped. Parte desse custo é desperdício.
- O resultado é uma foto do momento do cálculo. Ouviu música nova depois do corte, não entra.
- Um erro no pipeline afeta milhões de relatórios de uma vez. O próprio Spotify lembra que 0,1% de falha seriam milhões de histórias ruins, e a avaliação cobre só uma amostra.
- Pré-escalar custa dinheiro: você paga por capacidade antes de ela ser usada.

### Quando outra abordagem seria melhor

Pré-computação faz sentido quando o resultado é previsível, o momento do acesso é concentrado e o dado pode ficar um pouco desatualizado. Para um feed que muda a cada minuto, ou um resultado que depende do que o usuário acabou de fazer, é melhor calcular sob demanda com cache. E para tráfego que cresce aos poucos ao longo do dia, auto-scaling reativo dá conta sem precisar pré-escalar.

### Exemplo de uso

Um e-commerce que manda um "resumo do mês" para cada cliente no dia 1º pode fazer o mesmo em pequena escala: um job noturno grava os resumos prontos, e a API só lê.

```ts
// job noturno, roda no último dia do mês: processa em lotes, grava o resumo e depois o marcador
async function gerarResumosDoMes(mes: string) {
  for await (const lote of clientesEmLotes(1000)) {
    await Promise.all(lote.map(async (cliente) => {
      const resumo = await calcularResumo(cliente.id, mes); // consultas pesadas, fora do horário de pico
      await redis.hSet(`resumo:${cliente.id}`, mes, JSON.stringify(resumo));
      await redis.hSet(`resumo:${cliente.id}:status`, mes, "pronto"); // marcador por último
    }));
  }
}

// API: leitura simples, sem cálculo no caminho da requisição
app.get("/resumo/:mes", async (req, res) => {
  const pronto = await redis.hGet(`resumo:${req.user.id}:status`, req.params.mes);
  if (pronto !== "pronto") return res.status(404).json({ erro: "Resumo ainda não disponível" });
  res.json(JSON.parse((await redis.hGet(`resumo:${req.user.id}`, req.params.mes))!));
});
```

A conta de capacidade muda completamente: em vez de dimensionar o banco para milhões de cálculos às 9h do dia 1º, você dimensiona para milhões de leituras chave-valor, que são baratas.

### Conceitos relacionados no lab

- [Capacity Planning](/labs/web-dev/system-design/03-capacity-planning/): estimar a carga do pico
- [Trade-offs Arquiteturais](/labs/web-dev/system-design/05-trade-offs-arquiteturais/): pré-computar vs calcular sob demanda
- [Cache e Redis](/labs/web-dev/escalabilidade/10-cache-e-redis/): refresh-ahead, a versão contínua da mesma ideia

## Pinterest: batch e stream na ingestão de dados

### Contexto e escala

O Pinterest tem milhares de pipelines que levam dados dos bancos de produção (MySQL, TiDB) para o data lake, onde times de análise e de machine learning consultam. São petabytes de dados.

### O problema

A ingestão era feita com dumps completos das tabelas em lote. Uma tabela inteira era copiada todo dia, mesmo que menos de 5% das linhas tivessem mudado. Os dados chegavam com mais de 24 horas de atraso, e linhas apagadas no banco de origem não eram removidas direito no destino.

Trocar tudo por streaming resolve o atraso, mas cria outro problema. No lote, existe um momento claro em que "o dia está completo": o job terminou. Num fluxo contínuo, o job nunca termina. Um time que quer rodar o relatório de ontem não sabe se todos os dados de ontem já chegaram, porque um evento atrasado pode aparecer a qualquer momento.

### A solução

A arquitetura combina streaming e lote, cada um onde é melhor:

```mermaid
flowchart LR
    DB[(MySQL / TiDB)] -->|CDC| K[Kafka]
    K --> F[Flink]
    F --> C[(Tabela CDC no Iceberg<br/>append-only)]
    C -->|MERGE INTO a cada 15-60 min| S[Spark]
    S --> B[(Tabela base no Iceberg)]
```

- **Change Data Capture (CDC)** com Debezium e TiCDC lê o log de alterações do banco e publica cada inserção, atualização e exclusão no Kafka. Só o que mudou trafega.
- O **Flink** grava essas mudanças numa tabela CDC no Apache Iceberg (um formato de tabela para data lakes), apenas acrescentando linhas. Isso leva poucos minutos.
- Um job **Spark** em lote faz `MERGE INTO` periódico, de 15 minutos a 1 hora, aplicando as mudanças na tabela base, que é o que os analistas consultam. O time escolheu o modo Merge on Read do Iceberg, que grava as alterações em arquivos à parte e junta na leitura, porque reescrever arquivos a cada merge (Copy on Write) custava caro em armazenamento.

A latência caiu de mais de 24 horas para cerca de 15 minutos.

Para o problema de "o dia já está completo?", o Pinterest descreveu em outubro de 2026 a **finalização de partição por event time**. O Flink extrai de cada registro o horário em que o evento aconteceu (event time, diferente do horário em que chegou) e, a cada checkpoint, guarda estatísticas desses horários no próprio snapshot do Iceberg. Depois de cada commit, calcula uma marca d'água (watermark): por padrão, o menor event time visto nos últimos commits, arredondado para baixo na hora cheia. Tudo antes dessa marca é considerado completo. A marca só avança e fica gravada como propriedade da tabela, então os jobs que dependem dela só precisam ler esse valor, sem um serviço extra de coordenação.

### Trade-offs

- A entrega é at-least-once: um registro pode chegar duas vezes, e o merge precisa lidar com isso.
- São muitas peças para operar: conectores de CDC, Kafka, Flink, Spark e Iceberg.
- A watermark troca completude por frescor. Uma política mais agressiva (um percentil em vez do mínimo) libera os dados antes, mas aceita que alguns atrasados fiquem de fora daquela partição.
- Merge on Read deixa a escrita barata e a leitura mais cara, até a próxima compactação.

### Quando outra abordagem seria melhor

Se o time de análise consulta os dados uma vez por dia, um dump noturno é mais simples e suficiente. CDC se paga quando as tabelas são grandes, a fração que muda é pequena e alguém precisa do dado em minutos. Na outra ponta, se o consumidor precisa reagir em segundos (detectar fraude, atualizar um contador ao vivo), o lugar certo é processar o próprio stream no Kafka ou no Flink, sem esperar o merge no data lake.

### Exemplo de uso

O padrão "log de mudanças append-only + merge periódico" funciona até dentro de um único PostgreSQL, para manter uma tabela de análise atualizada sem tocar na tabela de produção a cada escrita:

```sql
-- 1. mudanças chegam (via trigger, CDC ou a aplicação) numa tabela append-only
CREATE TABLE pedidos_mudancas (
  pedido_id   BIGINT,
  status      TEXT,
  valor       NUMERIC,
  operacao    CHAR(1),        -- I, U ou D
  ocorrido_em TIMESTAMPTZ,    -- event time
  recebido_em TIMESTAMPTZ DEFAULT now()
);

-- 2. job a cada 15 minutos aplica a última mudança de cada pedido (PostgreSQL 15+)
MERGE INTO pedidos_analise a
USING (
  SELECT DISTINCT ON (pedido_id) *
    FROM pedidos_mudancas
   WHERE recebido_em > :ultimo_merge
   ORDER BY pedido_id, ocorrido_em DESC
) m ON a.pedido_id = m.pedido_id
WHEN MATCHED AND m.operacao = 'D' THEN DELETE
WHEN MATCHED THEN UPDATE SET status = m.status, valor = m.valor
WHEN NOT MATCHED AND m.operacao <> 'D' THEN
  INSERT (pedido_id, status, valor) VALUES (m.pedido_id, m.status, m.valor);
```

O `DISTINCT ON ... ORDER BY ocorrido_em DESC` é o que torna o merge seguro contra duplicatas e mudanças fora de ordem: só a mais recente de cada pedido é aplicada.

### Conceitos relacionados no lab

- [Kafka](/labs/web-dev/mensageria/03-kafka/) e [Kafka Streams](/labs/web-dev/mensageria/09-kafka-streams/): o transporte e o processamento de streams
- [Casos de Uso do Kafka](/labs/web-dev/mensageria/08-casos-de-uso-do-kafka/): CDC entre eles
- [Garantias de Entrega](/labs/web-dev/mensageria/05-garantias-de-entrega/): at-least-once e suas consequências
- [Outbox Pattern](/labs/web-dev/transacoes-distribuidas/05-outbox-pattern/): outro uso de CDC para publicar eventos de forma confiável

## Referências

- [Inside the Archive: The Tech Behind Your 2025 Wrapped Highlights](https://engineering.atspotify.com/2026/3/inside-the-archive-2025-wrapped) - Spotify Engineering, en
- [Load Testing for 2022 Wrapped](https://engineering.atspotify.com/2023/3/load-testing-for-2022-wrapped) - Spotify Engineering, en
- [Pinterest's CDC-Powered Ingestion Slashes Database Latency from 24 Hours to 15 Minutes](https://www.infoq.com/news/2026/02/pinterest-cdc-db-ingestion/) - Leela Kumili, InfoQ, en
- [Pinterest Uses Event Time Watermarks to Finalize Petabyte Scale Data Partitions](https://www.infoq.com/news/2026/10/pinterest-event-time-partition) - Leela Kumili, InfoQ, en
- [MERGE](https://www.postgresql.org/docs/current/sql-merge.html) - PostgreSQL, en
