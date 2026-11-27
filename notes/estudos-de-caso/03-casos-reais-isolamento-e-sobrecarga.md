# Casos Reais: Isolamento de Falhas e Sobrecarga

Os três casos desta nota tratam de falhas que se espalham. No Google, uma mudança ruim que chega a todos os usuários de uma vez. Na OpenAI, um pico de carga que vira timeout, que vira retry, que vira mais carga. Na Netflix, uma falha passageira de rede que derruba um deploy inteiro. As soluções são bem diferentes, mas todas têm o mesmo objetivo: impedir que um problema pequeno vire um problema de todo mundo. Para o roteiro de leitura de cada caso, veja [Casos Reais: Concorrência, Dados e Memória](/labs/web-dev/estudos-de-caso/02-casos-reais-concorrencia-e-dados/).

## Google: limitando o blast radius com particionamento

### Contexto e escala

**Blast radius** (raio de explosão) é quanto do sistema e quantos usuários uma falha atinge. Num serviço global como o Google Docs, qualquer mudança (código novo, configuração, migração de dados) que der errado tem potencial de atingir centenas de milhões de pessoas ao mesmo tempo.

### O problema

O jeito clássico de reduzir esse risco é o canary: liberar a versão nova para uma fração dos servidores e observar. Num artigo de 2025, engenheiros do Google explicam por que isso não basta. O canary isola **servidores**, mas os dados continuam compartilhados. O exemplo citado é uma movimentação de dados do Google Docs que sobrecarregou um índice de banco: os servidores do canary estavam saudáveis, e mesmo assim o problema atingiu o banco que todos usavam. Dados ruins e carga ruim passam por cima do canary.

### A solução

A proposta é o **particionamento vertical** da pilha inteira: servidores de aplicação, caches e armazenamento são divididos em partições isoladas, cada uma com uma mistura pseudoaleatória de usuários. Na AWS e em outros lugares, a mesma ideia aparece com o nome de **arquitetura baseada em células** (cell-based architecture).

```mermaid
flowchart TB
    R[Roteador: usuário -> partição] --> P1 & P2 & P3
    subgraph P1[Partição 1]
      A1[App] --> D1[(Dados)]
    end
    subgraph P2[Partição 2]
      A2[App] --> D2[(Dados)]
    end
    subgraph P3[Partição 3]
      A3[App] --> D3[(Dados)]
    end
```

Uma mudança é liberada uma partição por vez, com canary dentro de cada partição. Se a partição 1 quebra, só os usuários dela são afetados, e a mudança para antes de chegar nas outras. As partições são fixas: um usuário não muda de partição quando a dele tem problema, porque isso levaria o problema (ou a carga extra) junto. O artigo aponta ainda dois ganhos laterais: dá para fazer experimentos numa partição só, e dá para garantir que os dados de um país fiquem numa partição física naquela região.

### Trade-offs

- Dados em formato de grafo são difíceis de partir. No Google Chat, um usuário participa de salas com pessoas de outras partições.
- Serviços diferentes podem partir por chaves diferentes: o Calendar por dono da agenda, o Meet pelo ID da reunião. Uma chamada entre eles atravessa partições.
- Cada partição tem menos folga. O exemplo do artigo: 500 servidores com 60% de CPU têm uns 200 servidores de sobra no conjunto, mas uma partição pequena tem bem menos espaço para absorver um pico.
- Particionar um serviço que já está no ar é uma migração longa.

### Quando outra abordagem seria melhor

Para a maioria dos sistemas, canary e [feature flags](/labs/web-dev/entrega-continua/05-padroes-de-deployment/) bem feitos já reduzem o risco o suficiente. Particionar a pilha inteira só faz sentido quando uma falha global custa caro demais e o time tem maturidade operacional para manter N cópias de tudo. Um sistema com poucos milhares de usuários ganha mais com um bom processo de rollback do que com células.

### Exemplo de uso

Uma plataforma SaaS multi-tenant pode atribuir cada cliente a uma célula de forma estável e liberar versões célula por célula:

```ts
const CELULAS = ["cel-1", "cel-2", "cel-3", "cel-4"];

// atribuição estável: o mesmo tenant cai sempre na mesma célula
function celulaDoTenant(tenantId: string): string {
  let hash = 0;
  for (const c of tenantId) hash = (hash * 31 + c.charCodeAt(0)) >>> 0;
  return CELULAS[hash % CELULAS.length];
}

// rollout progressivo: a versão nova só vale nas células já liberadas
const celulasComVersaoNova = new Set(["cel-1"]); // amanhã: cel-1 e cel-2

function versaoParaTenant(tenantId: string): "v1" | "v2" {
  return celulasComVersaoNova.has(celulaDoTenant(tenantId)) ? "v2" : "v1";
}
```

Em produção, a tabela de atribuição costuma ficar num serviço de roteamento (para permitir mover um cliente grande de célula de forma planejada), e cada célula tem o próprio banco.

### Conceitos relacionados no lab

- [Padrões de Deployment](/labs/web-dev/entrega-continua/05-padroes-de-deployment/): canary, progressive delivery e feature flags
- [Timeout, Retry, Circuit Breaker e Bulkhead](/labs/web-dev/resiliencia/01-timeout-retry-circuit-breaker-e-bulkhead/): o bulkhead é a versão local da mesma ideia
- [Disponibilidade](/labs/web-dev/resiliencia/03-disponibilidade/): SLO e error budget

## OpenAI: protegendo o PostgreSQL do ChatGPT contra sobrecarga

### Contexto e escala

Em janeiro de 2026, a OpenAI contou como o ChatGPT, com cerca de 800 milhões de usuários, roda sobre **um único primário** PostgreSQL (no Azure) e quase 50 réplicas de leitura em várias regiões. A carga no banco cresceu mais de 10 vezes em um ano.

### O problema

Os incidentes graves seguiam sempre o mesmo roteiro: algo gera um pico de carga no banco (uma tempestade de cache miss, um join caro, uma rajada de escritas), a latência sobe, as requisições começam a dar timeout, os clientes fazem retry, e os retries aumentam a carga ainda mais. É a [cascading failure com retry storm](/labs/web-dev/resiliencia/04-modos-de-falha/) em sua forma mais clássica. Outro sintoma era o **noisy neighbor** (vizinho barulhento): uma carga pesada e pouco importante, como um backfill, deixando lenta a carga crítica que dividia o mesmo banco.

### A solução

Não houve uma bala de prata, e sim várias camadas de proteção:

- **Isolamento de workload**: as requisições foram separadas em níveis de prioridade, e cada nível vai para instâncias diferentes. Um job pesado de baixa prioridade não disputa recurso com o tráfego do usuário.
- **Leituras nas réplicas**: o primário fica só com escrita e com as leituras que precisam de dado fresco.
- **Tirar escrita do primário**: cargas com muita escrita que dava para fragmentar foram para o Azure Cosmos DB, e tabelas novas não podem mais ser criadas no PostgreSQL principal.
- **Connection pooling com PgBouncer**: o tempo médio para obter conexão caiu de 50 ms para 5 ms.
- **Lease de cache**: quando uma chave some do cache, só uma requisição ganha o direito de ir ao banco buscar o valor. As outras esperam esse resultado em vez de bater no banco junto. É a defesa contra cache stampede.
- **Rate limiting em várias camadas**, incluindo a possibilidade de bloquear um formato específico de query que esteja causando dano.
- **Timeouts** em transações ociosas, mudanças de schema limitadas a operações leves com timeout de 5 segundos, e backfills com limite de velocidade (alguns levam mais de uma semana).
- **Queries revistas**: um join de 12 tabelas já tinha causado um incidente. Parte dos joins passou a ser feita na aplicação.

O resultado relatado é p99 na casa das dezenas de milissegundos, cinco noves de disponibilidade e um único incidente SEV-0 em 12 meses, no lançamento do gerador de imagens, quando as escritas subiram mais de 10 vezes.

### Trade-offs

- Continua existindo um escritor único. As escritas difíceis de fragmentar ainda dependem dele.
- Passar de 50 réplicas exige replicação em cascata, que ainda estava em teste e complica o failover.
- As regras ("nada de tabela nova aqui", "backfill devagar") são disciplina de time. Funcionam enquanto todo mundo segue.
- Dados espalhados entre PostgreSQL e Cosmos DB tornam consultas entre eles mais difíceis.

### Quando outra abordagem seria melhor

O caso é uma boa lição contra fragmentar o banco cedo demais: a OpenAI chegou a 800 milhões de usuários adiando o sharding do PostgreSQL. Mas isso funciona porque a carga é majoritariamente de leitura. Num sistema dominado por escrita (ingestão de eventos, telemetria), réplicas não ajudam, e o caminho é fragmentar ou usar um banco feito para escala horizontal de escrita.

### Exemplo de uso

Duas das defesas cabem em qualquer backend: separar o pool de conexões por prioridade e garantir que um cache miss gere uma única ida ao banco.

```ts
import { Pool } from "pg";

// pools separados: o relatório pesado nunca ocupa conexões do checkout
const poolCritico = new Pool({ connectionString: process.env.DB_PRIMARIO, max: 40 });
const poolBaixaPrioridade = new Pool({ connectionString: process.env.DB_REPLICA_JOBS, max: 5 });

// single-flight: requisições simultâneas pela mesma chave compartilham a mesma promise
const emAndamento = new Map<string, Promise<unknown>>();

async function buscarComLease<T>(chave: string, carregar: () => Promise<T>): Promise<T> {
  const cache = await redis.get(chave);
  if (cache) return JSON.parse(cache) as T;

  const existente = emAndamento.get(chave);
  if (existente) return existente as Promise<T>; // espera quem já foi ao banco

  const promessa = carregar()
    .then(async (valor) => {
      await redis.set(chave, JSON.stringify(valor), { EX: 60 });
      return valor;
    })
    .finally(() => emAndamento.delete(chave));

  emAndamento.set(chave, promessa);
  return promessa;
}
```

O `Map` resolve dentro de um processo. Com várias instâncias, o lease fica no próprio Redis (um `SET chave:lock 1 NX EX 5`), e quem não ganhou o lock espera um pouco e lê o cache de novo.

### Conceitos relacionados no lab

- [Modos de Falha Comuns](/labs/web-dev/resiliencia/04-modos-de-falha/): cascading failure, retry storm e load shedding
- [Cache e Redis](/labs/web-dev/escalabilidade/10-cache-e-redis/): cache stampede e refresh-ahead
- [Replicação de Banco de Dados](/labs/web-dev/escalabilidade/03-replicacao-de-banco-de-dados/): primário e réplicas
- [Connection Pooling](/labs/web-dev/banco-de-dados/19-connection-pooling/) e [Rate Limiting](/labs/web-dev/escalabilidade/12-rate-limiting/)

## Netflix: durable execution nas operações de nuvem

### Contexto e escala

A Netflix faz deploy com o Spinnaker, plataforma de entrega contínua que ela mesma criou. Cada deploy dispara uma série de operações de nuvem: criar um grupo de servidores, esperar ficarem saudáveis, trocar o tráfego, desligar a versão anterior. São chamadas para APIs da AWS, que às vezes falham por motivos passageiros (limite de requisições, instabilidade de rede, um timeout).

### O problema

Coordenar uma sequência longa de passos que podem falhar no meio é difícil. Se o processo que orquestra o deploy cai depois do passo 3, quem lembra onde parou? O time tinha construído muito código próprio de orquestração e retry, incluindo uma abordagem com Saga, que só funcionava para parte dos provedores de nuvem. Mesmo assim, segundo a Netflix, cerca de 4% dos deploys falhavam por falhas transitórias nessas operações.

### A solução

A Netflix migrou essas operações para o **Temporal**, uma plataforma de **durable execution** (execução durável). A ideia é que você escreve o fluxo como código comum, sequencial, e a plataforma garante que ele chegue até o fim mesmo que processos caiam no caminho.

Funciona assim:

- O fluxo é um **workflow**. Cada passo com efeito externo (chamar a AWS, gravar no banco) é uma **activity**.
- O Temporal grava num histórico de eventos cada activity iniciada e cada resultado obtido.
- Se o worker que executa o workflow morre, outro worker reexecuta o código do workflow desde o começo, mas as activities que já terminaram não rodam de novo. O resultado delas vem do histórico. Esse mecanismo se chama **replay**.
- Activities que falham são repetidas automaticamente, com backoff e limites configuráveis.

```mermaid
sequenceDiagram
    participant W as Worker
    participant T as Temporal
    participant AWS
    W->>T: inicia activity criarServidores
    W->>AWS: cria grupo
    AWS-->>W: ok
    W->>T: grava resultado
    Note over W: worker cai
    participant W2 as Outro worker
    T->>W2: retoma o workflow
    W2->>T: replay: criarServidores já tem resultado
    W2->>AWS: aguardarSaude (continua daqui)
```

O relato da Netflix é que os deploys com falha por erro transitório caíram de cerca de 4% para 0,0001%, e milhares de linhas de código de orquestração próprio saíram do sistema.

### Trade-offs

- O código do workflow precisa ser **determinístico**: nada de `Date.now()`, número aleatório ou chamada de rede direto no workflow, porque o replay precisa chegar no mesmo lugar. Tudo isso vai para activities.
- É mais uma plataforma para operar (ou pagar), com seu próprio banco e cluster.
- Alterar um workflow que tem execuções em andamento exige versionamento cuidadoso.
- Activities continuam podendo rodar mais de uma vez (por exemplo, se o worker cair depois de chamar a AWS e antes de gravar o resultado). Elas precisam ser [idempotentes](/labs/web-dev/resiliencia/02-idempotencia/).

### Quando outra abordagem seria melhor

Para um fluxo de dois ou três passos, um job numa fila com retry e uma coluna de status no banco resolve com bem menos infraestrutura. A própria Netflix não usa Temporal em tudo: o time do Maestro, orquestrador de workflows de dados, contou que preferiu um motor próprio porque uma chamada a um serviço externo em cada transição de estado acrescentaria latência e uma dependência no caminho mais crítico do sistema. Durable execution se paga em fluxos longos, com muitos passos externos e onde parar no meio custa caro: deploys, onboarding de cliente, processamento de pagamento, pipelines de mídia.

### Exemplo de uso

Um fluxo de pedido escrito com o SDK TypeScript do Temporal:

```ts
// workflows.ts - só orquestração, código determinístico
import { proxyActivities, sleep } from "@temporalio/workflow";
import type * as activities from "./activities";

const { reservarEstoque, cobrar, liberarEstoque, emitirNotaFiscal } =
  proxyActivities<typeof activities>({
    startToCloseTimeout: "30 seconds",
    retry: { maximumAttempts: 5, backoffCoefficient: 2 },
  });

export async function processarPedido(pedidoId: string): Promise<void> {
  await reservarEstoque(pedidoId);
  try {
    await cobrar(pedidoId);
  } catch (erro) {
    await liberarEstoque(pedidoId); // compensação, como numa saga
    throw erro;
  }
  await sleep("1 hour"); // dorme sem ocupar processo; sobrevive a restart
  await emitirNotaFiscal(pedidoId);
}
```

O `sleep` de uma hora mostra o poder da ideia: o workflow pode esperar horas ou dias, os servidores podem ser reiniciados nesse meio-tempo, e ele continua do ponto certo. Repare também que a compensação no `catch` é uma [saga](/labs/web-dev/transacoes-distribuidas/03-saga/) orquestrada. O Temporal não substitui o padrão, ele dá um lugar confiável para escrever a saga.

### Conceitos relacionados no lab

- [Saga](/labs/web-dev/transacoes-distribuidas/03-saga/): orquestração e compensação
- [Idempotência](/labs/web-dev/resiliencia/02-idempotencia/): por que activities precisam dela
- [Timeout, Retry, Circuit Breaker e Bulkhead](/labs/web-dev/resiliencia/01-timeout-retry-circuit-breaker-e-bulkhead/): retry com backoff

## Referências

- [How to partition cloud applications to avoid global outages](https://cloud.google.com/blog/products/devops-sre/how-to-partition-cloud-applications-to-avoid-global-outages) - Karan Anand e John Lunney, Google Cloud, en
- [Reducing the Scope of Impact with Cell-Based Architecture](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/reducing-scope-of-impact-with-cell-based-architecture.html) - AWS Well-Architected, en
- [Scaling PostgreSQL to power 800 million ChatGPT users](https://openai.com/index/scaling-postgresql/) - Bohan Zhang, OpenAI, en
- [Handling Overload](https://sre.google/sre-book/handling-overload/) - Google SRE Book, en
- [How Netflix uses Temporal](https://temporal.io/in-use/netflix) - Temporal, en
