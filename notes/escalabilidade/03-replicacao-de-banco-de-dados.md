# Replicação e Escalabilidade do Banco de Dados

A nota anterior mostrou como dividir dados entre várias máquinas com [particionamento e sharding](/labs/web-dev/escalabilidade/02-stateless-e-particionamento/). Esta nota cobre a outra ferramenta de escala de banco de dados, que resolve um problema diferente: **replicação**, ou seja, manter cópias do mesmo dado em várias máquinas, principalmente para escalar leitura e sobreviver a falhas.

## Replicação

Replicar um banco significa manter uma ou mais cópias completas dos dados em máquinas diferentes, que ficam se sincronizando entre si.

O modelo mais comum é **Primary/Replica** (também chamado de master/slave em material mais antigo): existe um nó **primary**, que recebe todas as escritas, e um ou mais nós **replica**, que recebem cópias dos dados do primary e, tipicamente, atendem só leituras.

```mermaid
flowchart TB
    App[Aplicação] -->|escreve| Primary[(Primary)]
    Primary -->|replica os dados| R1[(Replica 1)]
    Primary -->|replica os dados| R2[(Replica 2)]
    App -->|lê| R1
    App -->|lê| R2
```

Read replicas (réplicas de leitura) são exatamente essas cópias: como a maioria dos sistemas lê muito mais do que escreve, distribuir as leituras entre várias réplicas tira carga do primary e permite escalar a leitura quase linearmente, só adicionando mais réplicas.

### Síncrona, assíncrona e semi-síncrona

Nos três modos, toda escrita acaba chegando às réplicas. A diferença está num detalhe só: **em que momento o primary responde "salvo" para a aplicação**. Parece pouco, mas é isso que decide quais escritas desaparecem se o primary cair antes de terminar de replicar.

E o primary cai: o disco morre, a máquina reinicia, a zona de disponibilidade inteira some. Quando isso acontece, uma réplica é promovida a novo primary (o **failover**, que depende de [Eleição de Líder](/labs/web-dev/sistemas-distribuidos/03-eleicao-de-lider/)), e tudo que essa réplica ainda não tinha recebido deixa de existir. A aplicação ouviu "salvo", o usuário viu "pedido confirmado", e o dado não está em lugar nenhum.

#### Assíncrona

O primary grava a escrita no próprio disco, responde para a aplicação e só depois manda a escrita para as réplicas:

```mermaid
sequenceDiagram
    participant App as Aplicação
    participant P as Primary
    participant R as Réplica
    App->>P: INSERT pedido
    P->>P: grava no próprio disco
    P-->>App: OK, salvo
    P->>R: envia a escrita (depois)
```

É o modo mais rápido para quem escreve, porque ninguém espera a rede até a réplica, e é o padrão tanto no PostgreSQL quanto no MySQL. Se você subiu uma réplica sem mexer em configuração nenhuma, é quase certo que ela é assíncrona.

O preço aparece no failover. Entre o "OK" e a chegada da escrita na réplica existe uma janela, o **replication lag**. Em condições normais ela fica em milissegundos, mas sob carga pesada ou com a rede ruim pode chegar a segundos ou minutos. Imagine que um cliente paga, recebe "pedido confirmado" e o primary morre 200 ms depois, antes de mandar aquela escrita adiante. A réplica promovida não tem o pedido. Para o cliente ele existe, para o banco não.

#### Síncrona

O primary só responde depois que a réplica confirma que gravou a escrita em disco:

```mermaid
sequenceDiagram
    participant App as Aplicação
    participant P as Primary
    participant R as Réplica síncrona
    App->>P: INSERT pedido
    P->>P: grava no próprio disco
    P->>R: envia a escrita
    R->>R: grava em disco
    R-->>P: confirmado
    P-->>App: OK, salvo
```

A garantia é que nada que a aplicação ouviu como "salvo" se perde num failover, **com uma ressalva importante: o failover precisa promover a réplica que estava síncrona**. Se você tem três réplicas, uma síncrona e duas assíncronas, e a ferramenta de failover promove uma das assíncronas, a perda acontece do mesmo jeito. Ferramentas como o Patroni, no PostgreSQL, têm um modo que só aceita promover réplicas síncronas justamente por causa disso.

O custo vem em duas partes:

- **Latência em toda escrita.** Cada commit agora espera uma ida e volta pela rede mais a gravação em disco na réplica. Com a réplica no mesmo datacenter isso custa pouco, com a réplica em outra região pode somar dezenas de milissegundos a cada commit.
- **A disponibilidade passa a depender da réplica.** Se a réplica síncrona para de responder, o primary fica esperando a confirmação e as escritas param. Você trocou risco de perder dado por risco de ficar fora do ar, que é o trade-off que o [Teorema de PACELC](/labs/web-dev/banco-de-dados/06-teorema-de-pacelc/) descreve.

No PostgreSQL, o jeito de amenizar o segundo problema é o **quorum commit**. Em vez de apontar uma réplica síncrona fixa, você lista várias e diz quantas precisam confirmar:

```ini
# postgresql.conf do primary
synchronous_standby_names = 'ANY 1 (replica_a, replica_b)'
```

Com isso o primary espera a confirmação de qualquer uma das duas. Se a `replica_a` cair, a `replica_b` continua confirmando e as escritas seguem. A outra forma, `FIRST 1 (replica_a, replica_b)`, usa prioridade: espera a primeira da lista que estiver disponível.

O PostgreSQL também deixa escolher **o quanto** a réplica precisa ter feito antes de confirmar, pelo parâmetro `synchronous_commit`:

| Valor          | O primary responde quando a réplica...                       | O que isso garante                                                             |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `remote_write` | recebeu a escrita e a passou para o sistema operacional      | Sobrevive a uma queda do PostgreSQL na réplica, mas não a uma queda da máquina |
| `on` (padrão)  | gravou a escrita no WAL em disco                             | Sobrevive à queda da réplica também                                            |
| `remote_apply` | aplicou a escrita, que já aparece em consultas feitas nela   | Read-your-writes: quem escreveu e lê da réplica logo depois enxerga o dado     |

Esse parâmetro vale por sessão e até por transação, então dá para pagar o custo só onde importa:

```sql
BEGIN;
SET LOCAL synchronous_commit = remote_apply;
INSERT INTO pagamentos (pedido_id, valor) VALUES (42, 199.90);
COMMIT;
```

#### Semi-síncrona (MySQL)

A replicação semi-síncrona do MySQL fica no meio do caminho. O primary espera **pelo menos uma réplica confirmar que recebeu** a escrita, mas não espera ela aplicar. A réplica grava a escrita no **relay log** (o arquivo onde ela enfileira o que veio do primary), garante que isso foi para o disco, confirma, e aplica a escrita nas tabelas depois, no seu ritmo:

```mermaid
sequenceDiagram
    participant App as Aplicação
    participant P as Primary
    participant R as Réplica
    App->>P: INSERT pedido
    P->>P: grava no binlog
    P->>R: envia a escrita
    R->>R: grava no relay log (disco)
    R-->>P: recebido
    P-->>App: OK, salvo
    R->>R: aplica nas tabelas (depois)
```

A escrita confirmada já está no disco de outra máquina, então sobrevive a um failover para essa réplica, e a espera é menor do que esperar a aplicação completa.

O detalhe que pega muita gente é o **timeout**. Se nenhuma réplica confirmar dentro de `rpl_semi_sync_source_timeout` (padrão de 10000 ms, ou seja, 10 segundos), o primary **volta a operar como assíncrono** e segue respondendo "salvo" normalmente. Ele registra um aviso no log do MySQL, mas a aplicação não recebe erro nenhum. Quando uma réplica alcança o primary de novo, o modo semi-síncrono volta sozinho. Na prática, você pode passar horas achando que está protegido sem estar. Por isso vale um alerta na variável de status:

```sql
SHOW STATUS LIKE 'Rpl_semi_sync_source_status';
-- ON  = semi-síncrono funcionando
-- OFF = caiu para assíncrono
```

A configuração no primary (MySQL 8.4) fica assim:

```sql
INSTALL PLUGIN rpl_semi_sync_source SONAME 'semisync_source.so';
SET GLOBAL rpl_semi_sync_source_enabled = 1;
SET GLOBAL rpl_semi_sync_source_timeout = 10000; -- em milissegundos
```

Em versões anteriores à 8.0.26 os nomes usavam `master` e `slave` (por exemplo, `rpl_semi_sync_master_timeout`), e é com esses nomes que eles aparecem em muito material antigo.

Outro parâmetro que muda a garantia é o **ponto de espera**, `rpl_semi_sync_source_wait_point`:

- `AFTER_SYNC` (padrão desde o MySQL 5.7): o primary espera a confirmação da réplica **antes** de efetivar o commit no storage engine. Nenhuma outra sessão enxerga a escrita até a réplica confirmar.
- `AFTER_COMMIT`: o primary efetiva o commit e só depois espera a réplica. Nesse intervalo, outras sessões já leem a escrita. Se o primary cair antes da confirmação, outros usuários viram um dado que, depois do failover, nunca existiu.

Deixe no padrão, a não ser que tenha um motivo muito específico.

#### Comparando os três

| Modo          | O primary responde quando...           | Latência de escrita | Perde escrita confirmada no failover?          | Se a réplica para de responder           |
| ------------- | -------------------------------------- | ------------------- | ---------------------------------------------- | ---------------------------------------- |
| Assíncrona    | gravou no próprio disco                | Menor               | Sim, o que estava dentro do replication lag    | Nada muda para as escritas               |
| Semi-síncrona | uma réplica gravou no relay log        | Média               | Não, enquanto não tiver caído para assíncrona  | Depois do timeout, vira assíncrona       |
| Síncrona      | a réplica gravou em disco (ou aplicou) | Maior               | Não, se o failover promover a réplica síncrona | As escritas travam (sem quorum)          |

O MongoDB resolve a mesma questão de outro jeito, com o write concern (`w: "majority"`), explicado em [MongoDB: replicação, sharding e transações](/labs/web-dev/banco-de-dados/28-mongodb-replicacao-sharding-e-transacoes/).

#### Como escolher

A pergunta certa não é "qual modo é melhor", e sim **"se o primary cair agora, quanto de escrita eu aceito perder?"**

- Se perder alguns segundos de escrita é tolerável, assíncrona resolve. Analytics, eventos de clique, feed, logs e contadores de visualização entram aqui: ninguém vai reclamar de uma curtida que sumiu.
- Para pagamentos, pedidos, saldo e tudo que foi prometido ao usuário com um "confirmado", use síncrona ou semi-síncrona.

Não precisa ser uma escolha para o banco inteiro. No PostgreSQL, o `synchronous_commit` por transação deixa o pagamento esperar a réplica enquanto o log de eventos segue no modo rápido.

E se você não sabe responder a pergunta acima para o seu banco de hoje, comece medindo. No PostgreSQL, esta consulta no primary mostra o modo de cada réplica e quanto ela está atrasada:

```sql
SELECT application_name, sync_state, write_lag, flush_lag, replay_lag
FROM pg_stat_replication;
```

`sync_state` diz se a réplica é `async`, `sync` ou `quorum`. Já `write_lag`, `flush_lag` e `replay_lag` mostram há quanto tempo a escrita mais recente está esperando em cada etapa. Para uma réplica assíncrona, esse atraso é a quantidade de escrita que um failover perderia agora.

Fora o risco no failover, a replicação assíncrona também é a raiz do problema de leitura desatualizada explicado em [Consistência e Replicação](/labs/web-dev/sistemas-distribuidos/01-consistencia-e-replicacao/): se um usuário escreve um dado e imediatamente lê de uma réplica que ainda não recebeu essa escrita, ele enxerga uma versão antiga do próprio dado que acabou de salvar.

## Escalabilidade do banco

Read replicas resolvem o gargalo de leitura, mas não resolvem o gargalo de escrita, porque todo write continua passando pelo mesmo primary. Quando o volume de escrita ultrapassa o que uma única máquina aguenta, entram as técnicas de particionamento vistas na nota anterior, agora aplicadas especificamente ao banco:

- **Sharding**: dividir as linhas de uma tabela entre vários bancos primary independentes, cada um responsável pelas escritas da sua fatia de dados (detalhado em [Stateless, Particionamento e Sharding](/labs/web-dev/escalabilidade/02-stateless-e-particionamento/)).
- **Partitioning**: em muitos bancos relacionais (Postgres, MySQL), é possível particionar uma tabela grande em pedaços menores **dentro da mesma instância**, por exemplo, por data (`pedidos_2024_01`, `pedidos_2024_02`). Isso melhora a performance de consultas e manutenção, mas ainda não distribui a carga entre máquinas diferentes.
- **Federation**: dividir um banco único em vários bancos menores por **domínio de negócio**, em vez de por linha. Por exemplo, separar o banco de `usuarios` do banco de `pagamentos` do banco de `catálogo`, cada um numa instância própria. Cada domínio escala de forma independente, e a falha em um banco não afeta os outros diretamente.

| Técnica       | O que divide                                 | Resolve gargalo de                  |
| ------------- | -------------------------------------------- | ----------------------------------- |
| Read replicas | Cópias completas dos dados                   | Leitura                             |
| Sharding      | Linhas de uma tabela                         | Escrita                             |
| Partitioning  | Linhas de uma tabela, mas na mesma instância | Performance de consulta/manutenção  |
| Federation    | Tabelas/domínios inteiros                    | Escrita e isolamento entre domínios |

Na prática, sistemas grandes combinam essas técnicas: federation para separar domínios de negócio, sharding dentro de um domínio que cresceu demais, e read replicas em cada shard para absorver leitura. Em que ordem adotar cada uma está em [Escalando o Banco de Dados Passo a Passo](/labs/web-dev/escalabilidade/04-escalando-o-banco-de-dados/).

## Database bottlenecks

Mesmo com replicação e sharding bem configurados, um banco de dados pode continuar sendo o gargalo do sistema por motivos que não têm nada a ver com "faltam mais máquinas":

- **Queries lentas**: uma consulta mal escrita (um `SELECT *` sem filtro, um `JOIN` sem índice) pode travar o banco inteiro sozinha, mesmo com pouco tráfego. Nenhuma quantidade de réplicas compensa uma query ruim, elas só multiplicam o problema.
- **Índices**: a ausência de um índice na coluna certa faz o banco escanear a tabela inteira a cada consulta (um _full table scan_), o que fica proibitivamente lento conforme os dados crescem. Índices em excesso também têm custo, cada escrita precisa atualizar todos os índices da tabela.
- **Connection pool**: cada instância da aplicação abre conexões com o banco, e bancos têm um limite máximo de conexões simultâneas. Sem um pool de conexões bem dimensionado (compartilhado e reutilizado, em vez de abrir uma conexão nova a cada requisição), é fácil esgotar esse limite conforme o número de instâncias da aplicação cresce.
- **Lock contention**: quando muitas transações competem pelo mesmo lock (veja [Controle de Concorrência](/labs/web-dev/banco-de-dados/08-controle-de-concorrencia/)), elas ficam na fila esperando, e o tempo de resposta do banco sobe mesmo que a CPU esteja ociosa.
- **Hot partitions**: um shard específico recebendo desproporcionalmente mais tráfego que os outros, geralmente porque a chave de particionamento escolhida não distribui a carga de forma uniforme (ex: particionar por região quando 80% dos usuários estão numa única região).

O ponto em comum entre todos esses gargalos é que eles não aparecem no papel, só aparecem sob carga real, e é por isso que [Observabilidade](/labs/web-dev/observabilidade/01-logs-metrics-e-traces/) e testes de capacidade (veja [Capacity Planning](/labs/web-dev/system-design/03-capacity-planning/)) importam tanto quanto a escolha da arquitetura em si.

## Referências

- [Log-Shipping Standby Servers: Synchronous Replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION) - documentação oficial do PostgreSQL, en
- [Replication: synchronous_standby_names](https://www.postgresql.org/docs/current/runtime-config-replication.html) - documentação oficial do PostgreSQL, en
- [Semisynchronous Replication](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html) - documentação oficial do MySQL, en
- [Configuring Semisynchronous Replication](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync-interface.html) - documentação oficial do MySQL, en
- Projetando Aplicações Orientadas a Dados, capítulo 5 (Replicação) - Martin Kleppmann, Novatec, pt-BR
