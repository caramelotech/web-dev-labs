# Consistência e Replicação

Todo banco distribuído precisa responder a uma pergunta incômoda: quando um dado é escrito num nó e replicado para outros, o que acontece com quem lê esse dado um instante depois? A resposta que o sistema escolhe dar é o seu **nível de consistência**, e ela define boa parte do comportamento (e das dores de cabeça) de qualquer aplicação que rode em mais de uma máquina.

Essa nota foca no espectro entre consistência forte e consistência eventual. O [Teorema de CAP](/labs/web-dev/banco-de-dados/05-teorema-de-cap/) já cobre o que acontece durante uma partição de rede, e o [PACELC](/labs/web-dev/banco-de-dados/06-teorema-de-pacelc/) cobre a troca entre consistência e latência no dia a dia. Aqui o objetivo é outro: entender, na prática, o que significa um sistema ser "fortemente consistente" ou "eventualmente consistente", e como a replicação entra nessa conta.

## Strong Consistency

Num sistema com **consistência forte** (strong consistency), toda leitura enxerga a escrita mais recente, sem exceção. Assim que uma escrita é confirmada, qualquer nó que for consultado depois disso retorna esse valor, nunca um valor antigo.

```mermaid
sequenceDiagram
    participant Cliente
    participant Primario as Nó primário
    participant Replica1
    participant Replica2

    Cliente->>Primario: escreve saldo = 100
    Primario->>Replica1: replica e espera confirmação
    Primario->>Replica2: replica e espera confirmação
    Replica1-->>Primario: ok
    Replica2-->>Primario: ok
    Primario-->>Cliente: escrita confirmada
    Cliente->>Replica1: lê saldo
    Replica1-->>Cliente: 100 (sempre o valor mais recente)
```

Para garantir isso, o nó que recebe a escrita precisa esperar a confirmação de outras réplicas antes de considerar a operação concluída (o que o PACELC chama de priorizar consistência sobre latência). É a garantia mais fácil de raciocinar, porque o sistema se comporta como se existisse uma única cópia dos dados, mesmo estando replicado.

O custo aparece em dois lugares:

- **Latência**: esperar a confirmação de réplicas leva tempo, principalmente se elas estão em regiões geográficas diferentes.
- **Disponibilidade**: se uma réplica necessária para confirmar a escrita estiver fora do ar ou inacessível, a escrita (ou a leitura) pode ter que esperar ou falhar, em vez de responder com um valor possivelmente desatualizado.

## Eventual Consistency

Num sistema com **consistência eventual** (eventual consistency), uma escrita não precisa ser vista imediatamente por todos os nós. Existe uma janela de tempo, geralmente de milissegundos a poucos segundos, em que réplicas diferentes podem responder valores diferentes para a mesma pergunta. Se nenhuma escrita nova acontecer, todas as réplicas eventualmente convergem para o mesmo valor.

```mermaid
sequenceDiagram
    participant Cliente
    participant NoA as Nó A
    participant NoB as Nó B

    Cliente->>NoA: escreve curtidas = 101
    NoA-->>Cliente: confirmado (não espera o Nó B)
    NoA->>NoB: replica em segundo plano
    Note over NoB: por um instante, Nó B ainda tem 100
    NoB-->>NoB: aplica a replicação
    Note over NoA,NoB: agora os dois nós concordam: 101
```

A vantagem é justamente o oposto da consistência forte: o nó responde na hora, sem esperar ninguém, o que deixa o sistema mais rápido e mais disponível mesmo quando parte da rede está instável. O trade-off é aceitar que, por um tempo curto, dois clientes lendo o mesmo dado em nós diferentes podem ver respostas diferentes.

Esse é o mesmo trade-off que aparece no CAP como a escolha AP (disponibilidade) e no PACELC como a escolha EL (latência): abrir mão de uma resposta sempre atualizada em troca de velocidade e resiliência.

## O espectro entre forte e eventual

"Forte" e "eventual" são as duas pontas, mas entre elas existe uma escada de modelos intermediários. Cada degrau abaixo promete um pouco menos e, em troca, exige menos coordenação entre os nós. Conhecer os degraus ajuda a pedir exatamente a garantia que o problema precisa, em vez de pagar pela mais cara por precaução.

```mermaid
flowchart TB
    L[Linearizabilidade] --> S[Consistência sequencial]
    S --> C[Consistência causal]
    C --> RYW[Read-your-writes]
    C --> MR[Monotonic reads]
    RYW --> E[Consistência eventual]
    MR --> E
```

A seta quer dizer "garante tudo o que o de baixo garante, e mais um pouco".

### Linearizabilidade

É o nome técnico da consistência forte descrita acima. O sistema se comporta como se existisse uma única cópia do dado, e cada operação acontece num instante entre o início e o fim da chamada. A consequência prática: assim que uma escrita termina, qualquer leitura que **começar depois**, em qualquer nó, enxerga o valor novo. É o que um lock distribuído ou a eleição de um líder precisam (veja [Consenso: Paxos e Raft](/labs/web-dev/sistemas-distribuidos/02-consenso-paxos-e-raft/)).

### Consistência sequencial

Todos os nós concordam sobre **uma mesma ordem** para todas as operações, e essa ordem respeita a sequência em que cada cliente fez as suas. O que se perde em relação à linearizabilidade é o relógio: a ordem combinada não precisa bater com o tempo real.

Um exemplo: Ana escreve `x = 1` e, um segundo depois, Bruno lê `x` e recebe o valor antigo. Num sistema linearizável isso é proibido, porque a escrita da Ana já tinha terminado. Num sistema sequencial é permitido, desde que **todo mundo** concorde que a leitura do Bruno veio "antes" da escrita da Ana. Uma confusão comum (inclusive em material que circula por aí) é dizer que, na consistência sequencial, clientes diferentes podem ver ordens diferentes. Não podem: a ordem é uma só para todos. Ela só não é obrigada a respeitar o relógio.

### Consistência causal

Aqui o sistema deixa de exigir uma ordem global e passa a proteger só o que tem relação de causa e efeito. Se uma operação pode ter influenciado outra, todo mundo vê as duas na mesma ordem. Operações independentes podem aparecer em ordens diferentes para clientes diferentes.

O exemplo clássico é um comentário respondendo a uma pergunta:

1. Ana posta "Alguém sabe o horário da reunião?"
2. Bruno lê a pergunta e responde "Às 15h".

A resposta do Bruno foi causada pela pergunta da Ana. Num sistema causal, ninguém vê "Às 15h" sem ver a pergunta antes. Mas se, ao mesmo tempo, Carla posta uma foto do almoço sem relação nenhuma, alguns leitores podem ver a foto antes da pergunta e outros depois, e tudo bem.

A vantagem: a consistência causal é dos modelos mais fortes que um sistema ainda consegue oferecer **sem parar de responder** durante uma partição de rede, desde que cada cliente continue falando com o mesmo servidor. É por isso que ela aparece em bancos que priorizam disponibilidade, como as sessões causais do MongoDB.

### Read-your-writes e monotonic reads

Esses dois são garantias de **sessão**: valem para o que um cliente vê das próprias operações, não para o sistema como um todo. A consistência causal já inclui os dois, mas eles aparecem muito sozinhos, como um reforço barato por cima de um sistema eventual.

- **Read-your-writes:** depois de escrever, o próprio cliente sempre lê o que escreveu, mesmo que os outros ainda vejam o valor antigo. É a mesma garantia descrita em [Read-after-write](#read-after-write), mais abaixo.
- **Monotonic reads:** depois que um cliente leu uma versão de um dado, ele nunca mais recebe uma versão mais antiga. Sem essa garantia, um usuário recarrega a página, a requisição cai numa réplica atrasada e o comentário que ele acabou de ver "some". As implementações mais comuns são prender o cliente a uma réplica ou guardar a última versão que ele viu e recusar réplicas que estejam atrás dela.

### Consistência eventual

É o degrau mais baixo, descrito na seção anterior: se as escritas pararem, as réplicas convergem, sem nenhuma promessa sobre quando. DNS funciona assim (uma mudança de registro leva tempo para se espalhar), e o DynamoDB e a Cassandra operam assim por padrão. Os dois deixam pedir mais quando precisa: o DynamoDB tem leitura fortemente consistente como opção, e a Cassandra permite escolher o nível de consistência a cada consulta (`ONE`, `QUORUM`, `ALL`), usando o mesmo raciocínio de [Quorum](#quorum).

| Modelo                     | O que garante                                         | Exemplo de uso                         |
| -------------------------- | ----------------------------------------------------- | -------------------------------------- |
| Linearizabilidade          | Uma cópia só, respeitando o tempo real                | Lock distribuído, saldo, estoque       |
| Consistência sequencial    | Uma ordem só para todos, sem olhar o relógio          | Sistemas de memória compartilhada      |
| Consistência causal        | Causa sempre antes do efeito                          | Comentários, chat, redes sociais       |
| Read-your-writes           | O cliente vê as próprias escritas                     | Editar o próprio perfil                |
| Monotonic reads            | O cliente não volta no tempo                          | Timeline, listas que recarregam        |
| Consistência eventual      | As réplicas convergem em algum momento                | Likes, contadores, DNS, cache          |

## Exemplos práticos

Nem todo dado merece o mesmo nível de rigor. Faz parte do trabalho de design escolher, dado por dado, se vale a pena pagar o custo da consistência forte ou se a eventual já é suficiente.

**Pede consistência forte:**

- **Pagamentos**: confirmar um pagamento duas vezes, ou perder o registro de uma cobrança, gera prejuízo direto e problema jurídico.
- **Saldo bancário**: um saldo desatualizado pode levar a um saque que deixa a conta negativa sem ninguém perceber a tempo.
- **Controle de estoque crítico**: vender duas vezes a última unidade de um produto porque duas réplicas achavam que ele ainda estava disponível é um erro caro de corrigir depois.

**Tolera consistência eventual:**

- **Contador de likes**: mostrar 1.204 curtidas em vez de 1.205 por alguns segundos não muda a experiência de ninguém.
- **Feed de rede social**: um post demorar alguns segundos a mais para aparecer para todo mundo é imperceptível na prática.
- **Métricas e dashboards**: números de monitoramento quase sempre toleram atraso, ninguém toma decisão de segundo a segundo em cima de uma métrica de uso.
- **Número de visualizações**: contagens agregadas (visualizações de vídeo, acessos a uma página) já são aproximações por natureza.

A regra prática: se um valor desatualizado pode causar prejuízo financeiro, violação de regra de negócio ou uma decisão errada e irreversível, ele pede consistência forte. Se o pior cenário é alguém ver um número levemente atrasado por segundos, consistência eventual é a escolha mais barata e mais rápida.

## Replicação e consistência

Consistência não existe no vácuo, ela é consequência direta de como a replicação entre os nós é feita. Três conceitos aparecem sempre que o assunto é "o que exatamente um cliente vê depois de escrever um dado":

### Read-after-write

É a garantia de que, depois que **um cliente específico** escreve um dado, esse mesmo cliente sempre lê o valor que acabou de escrever, mesmo que o sistema seja eventualmente consistente para outros clientes. Um caso clássico: você atualiza sua foto de perfil e, ao recarregar a página, ela precisa aparecer atualizada para você, mesmo que outro usuário ainda veja a foto antiga por mais alguns segundos.

Sistemas eventualmente consistentes costumam implementar essa garantia direcionando as leituras do próprio cliente para o nó que recebeu a escrita (ou para uma réplica já sincronizada), em vez de qualquer réplica aleatória.

### Replication lag

É o atraso entre o momento em que um dado é escrito no nó primário e o momento em que essa escrita chega em cada réplica. Quanto maior o lag, maior a janela em que uma leitura numa réplica pode retornar um valor desatualizado.

Lag alto costuma vir de réplicas geograficamente distantes, picos de escrita que saturam a replicação, ou réplicas sobrecarregadas de leitura. Monitorar o replication lag é rotina em qualquer sistema com réplicas de leitura, porque ele é o número que diz "o quão eventual é a sua consistência eventual" na prática.

### Quorum

Quando um sistema tem várias réplicas, ele não precisa esperar todas confirmarem uma escrita (nem depender de uma única réplica para responder uma leitura). Ele pode exigir apenas um **quorum**, um número mínimo de réplicas que concordam, para considerar a operação válida.

A fórmula mais comum usa duas variáveis: `W` (quantas réplicas precisam confirmar uma escrita) e `R` (quantas réplicas precisam ser consultadas numa leitura), sobre um total de `N` réplicas. Se `W + R > N`, o sistema garante que toda leitura vai enxergar pelo menos uma réplica com a escrita mais recente, porque o conjunto de réplicas lidas e o conjunto de réplicas escritas sempre se sobrepõem em pelo menos um nó.

```text
N = 3 réplicas
W = 2 (precisa de 2 confirmações para escrever)
R = 2 (precisa consultar 2 réplicas para ler)

W + R = 4 > N = 3 -> leitura sempre enxerga a escrita mais recente
```

Ajustar `W` e `R` é uma forma de escolher, na prática, entre consistência e latência sem precisar trocar de banco de dados: quóruns maiores aproximam o sistema da consistência forte (mais réplicas precisam responder, mais devagar); quóruns menores aproximam da consistência eventual (responde mais rápido, com menos garantia).

Esse mecanismo de replicação com réplicas primárias e secundárias é aprofundado, do ponto de vista de escalabilidade e performance do banco, em [Replicação e Escalabilidade do Banco de Dados](/labs/web-dev/escalabilidade/03-replicacao-de-banco-de-dados/).

## Referências

- [Consistency Models](https://jepsen.io/consistency) - Jepsen (Kyle Kingsbury), en
- [Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) - AWS, en

- [CAP twelve years later: How the "rules" have changed - Eric Brewer](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)
- [Designing Data-Intensive Applications - Martin Kleppmann (capítulo 5: Replication)](https://dataintensive.net/)
