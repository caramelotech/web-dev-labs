# Casos Reais: Observabilidade e Testes com Tráfego Real

Os dois últimos casos tratam de enxergar o sistema antes e durante o problema. O Discord precisava entender por que alguns servidores ficavam lentos, mas instrumentar tudo derrubava o próprio sistema que ele queria observar. O Airbnb queria descobrir gargalos antes da produção, e para isso precisava de testes de carga que se comportassem como a produção. O roteiro de leitura está em [Casos Reais: Concorrência, Dados e Memória](/labs/web-dev/estudos-de-caso/02-casos-reais-concorrencia-e-dados/).

## Discord: distributed tracing sem derrubar o sistema

### Contexto e escala

Boa parte do backend de tempo real do Discord é escrita em Elixir, que roda na máquina virtual do Erlang. Nesse modelo, cada servidor do Discord (chamado de guild) é um processo leve, e cada conexão de usuário (session) é outro. Quando alguém manda uma mensagem num servidor com milhões de membros, o processo da guild envia essa mensagem para os processos de sessão de todos os membros online. É um **fan-out** que pode chegar a dezenas de milhares de destinatários por evento.

### O problema

Algumas guilds ficavam lentas, e o time não conseguia descobrir por quê. Os dados de tempo que existiam eram volumosos demais para guardar e não mostravam o que acontecia rio abaixo, nas sessões. Num incidente, as sessões de um usuário levaram quase 16 minutos para conectar a uma guild degradada.

A resposta padrão seria [distributed tracing](/labs/web-dev/observabilidade/01-logs-metrics-e-traces/) com OpenTelemetry. Só que o tracing depende de propagar um contexto (o trace ID e o span ID) de um serviço para o outro, normalmente num header HTTP. Mensagens entre processos Elixir não têm header: são só valores enviados de um processo para outro. Não havia onde colocar o contexto.

O segundo problema era o custo. Se uma mensagem para 10 mil sessões gera 10 mil spans, o tracing vira a maior carga do sistema.

### A solução

O time criou uma biblioteca interna, chamada Transport, que embrulha cada mensagem num **envelope** com um campo para o contexto do trace. Os detalhes que tornaram isso viável:

- O código que recebe aceita tanto mensagens embrulhadas quanto mensagens comuns. Nós com a versão nova e nós com a versão antiga conversam entre si durante o rollout.
- A biblioteca oferece substitutos diretos para as funções `call` e `cast` do Elixir, então trocar o código existente é mudar uma chamada.
- Um interruptor em tempo de execução liga e desliga o envelope, o que permitiu fazer o rollout sem downtime.

Para o custo, o Discord usou duas camadas de amostragem (sampling). A primeira é a amostragem de cabeça (head sampling): a decisão de rastrear ou não é tomada no começo da requisição e segue junto com ela. A segunda depende do tamanho do fan-out: uma mensagem para um destinatário é rastreada sempre, para 100 destinatários em 10% dos casos, e para 10 mil ou mais em 0,1%. Contextos não amostrados nem são propagados.

Dois ajustes de performance vieram depois de medir o próprio tracing:

- As sessões deixaram de criar spans raiz depois de um fan-out. O uso de CPU das sessões caiu de 55% para 45%.
- Desempacotar o contexto chegou a consumir 75% do tempo de tratamento das chamadas gRPC. A correção foi olhar primeiro um único bit (a flag "sampled", no último byte do contexto) e só desempacotar o resto se o trace estiver amostrado.

```mermaid
flowchart LR
    G[Processo da guild] -->|envelope + contexto| D{Quantos destinatários?}
    D -->|1| S1[100% rastreado]
    D -->|~100| S2[10% rastreado]
    D -->|10.000+| S3[0,1% rastreado]
```

### Trade-offs

- Serviços intermediários que não propagam o contexto geram traces incompletos, e o time aceitou isso.
- Com a amostragem por fan-out, um fan-out grande aparece em muito menos traces. Um problema raro que só acontece nas guilds gigantes pode demorar a ser capturado.
- Envelope, compatibilidade com mensagens antigas e interruptor são código a mais para manter.

### Quando outra abordagem seria melhor

Num sistema de microsserviços HTTP comum, nada disso é necessário: o SDK do OpenTelemetry propaga o contexto no header `traceparent` sozinho, e uma taxa de amostragem fixa resolve. O trabalho do Discord se justifica pelo modelo de atores e pelo fan-out gigante. Se o problema é só saber **quanto** tempo uma operação leva, e não **onde** ele é gasto, métricas com histograma custam muito menos que traces.

### Exemplo de uso

O mesmo envelope funciona em qualquer comunicação que não tem header nativo, como mensagens numa fila. Com o OpenTelemetry em Node.js:

```ts
import { context, propagation, trace } from "@opentelemetry/api";

type Envelope<T> = { payload: T; trace?: Record<string, string> };

// produtor: injeta o contexto atual no envelope
function embrulhar<T>(payload: T): Envelope<T> {
  const carrier: Record<string, string> = {};
  propagation.inject(context.active(), carrier); // gera o campo traceparent
  return { payload, trace: carrier };
}

// consumidor: aceita mensagem antiga (sem envelope) e nova (com envelope)
function processar(msg: unknown) {
  const env = (msg as Envelope<unknown>).payload !== undefined
    ? (msg as Envelope<unknown>)
    : { payload: msg };

  const ctx = env.trace ? propagation.extract(context.active(), env.trace) : context.active();
  const tracer = trace.getTracer("consumidor");

  context.with(ctx, () => {
    tracer.startActiveSpan("processar-mensagem", (span) => {
      tratar(env.payload);
      span.end();
    });
  });
}

// amostragem que diminui conforme o fan-out cresce
function deveRastrear(destinatarios: number): boolean {
  const taxa = destinatarios <= 1 ? 1 : destinatarios <= 100 ? 0.1 : 0.001;
  return Math.random() < taxa;
}
```

A regra de amostragem do exemplo é uma simplificação dos pontos que o Discord publicou. Repare que `deveRastrear` é chamada uma vez por fan-out, antes de enviar, e não uma vez por destinatário: se o fan-out não foi sorteado, nenhum destinatário recebe o contexto.

### Conceitos relacionados no lab

- [Logs, Metrics e Traces](/labs/web-dev/observabilidade/01-logs-metrics-e-traces/): o que é um trace e como ele se correlaciona com logs
- [Ferramentas de Observabilidade](/labs/web-dev/observabilidade/02-ferramentas-de-observabilidade/): OpenTelemetry, Jaeger e companhia
- [Concorrência vs paralelismo](/labs/web-dev/system-design/04-latencia-e-performance/): o modelo de processos leves do Elixir

## Airbnb: testes de carga com replay de produção

### Contexto e escala

O Airbnb tem centenas de serviços, e cada um depende de vários outros. Antes de uma data de pico, ou antes de liberar uma mudança grande, os times precisam saber quanto cada serviço aguenta e onde ele quebra.

### O problema

Um teste de carga que dispara a mesma requisição milhares de vezes mede pouca coisa útil. O tráfego real tem uma mistura de endpoints, tamanhos de payload e padrões de acesso que o teste sintético não reproduz. Além disso, o serviço testado chama outros serviços: se o teste bater nas dependências reais, ele sobrecarrega serviços de outros times, e se trocar tudo por stubs que respondem na hora, a latência medida fica irrealmente baixa.

E se cada time tiver que montar a própria infraestrutura de teste, ninguém testa.

### A solução

O Airbnb criou o **Impulse**, um framework de teste de carga como serviço, com quatro peças:

- **Gerador de carga**: os casos de teste são código Java ou Kotlin, executados em containers temporários, em fases (aquecimento, carga estável, pico) com uma meta de requisições por segundo por caso. A carga é distribuída entre os data centers.
- **Mock de dependências**: um processo separado finge ser cada dependência, com a latência configurada a partir do p95 ou p99 real. As respostas podem ser escritas à mão ou vir de gravações da produção.
- **Coletor de tráfego**: grava o tráfego real que chega ao serviço e o que ele envia às dependências, mantendo a relação entre os dois. É isso que permite o **replay**: reproduzir requisições reais, com respostas reais das dependências.
- **Gerador de API de teste**: fluxos assíncronos (filas, jobs agendados) ganham uma API HTTP sintética, só no ambiente de teste, para poderem ser exercitados pelo gerador de carga.

Tudo é self-service e integrado ao CI. O artigo não traz números de ganho, mas cita um exemplo do tipo de problema que aparece: um esgotamento do pool de threads do cliente HTTP, que só se manifestava sob carga.

```mermaid
flowchart LR
    P[Produção] -->|grava requisições e respostas| C[(Coletor de tráfego)]
    C --> G[Gerador de carga<br/>aquecimento, estável, pico]
    G --> S[Serviço sob teste]
    S --> M[Mock de dependências<br/>latência p95/p99]
    C --> M
```

### Trade-offs

- Gravar tráfego de produção exige cuidado com dados pessoais: payloads precisam ser anonimizados ou filtrados antes de ir para o ambiente de teste.
- Respostas gravadas envelhecem. Se a API de uma dependência muda, o replay passa a testar um comportamento que não existe mais.
- Mocks com latência de p99 reproduzem a média dos dias ruins, mas não reproduzem falhas reais da dependência (erros, timeouts em sequência). Isso continua sendo papel de testes de caos.
- Manter uma plataforma interna desse tamanho só se paga com muitos times usando.

### Quando outra abordagem seria melhor

Um time só, com poucos serviços, consegue resultado parecido com k6 ou Gatling e um ambiente de staging. Quando a pergunta é "a versão nova responde igual à antiga?", o caminho é o [shadow deployment](/labs/web-dev/entrega-continua/05-padroes-de-deployment/), que espelha o tráfego real para a versão nova em produção e compara as respostas, sem precisar gravar nada. Teste de carga com replay responde outra pergunta: "quanto isso aguenta antes de quebrar?".

### Exemplo de uso

Um replay simples pode partir dos logs de acesso. O script abaixo, com k6, lê requisições gravadas (já sem dados pessoais) e as reproduz em fases, como o Impulse faz:

```js
// replay.js - rode com: k6 run replay.js
import http from "k6/http";
import { SharedArray } from "k6/data";

// requisições gravadas da produção, uma por linha: {"method":"GET","path":"/listings?city=rio"}
const gravadas = new SharedArray("trafego", () =>
  open("./trafego-anonimizado.jsonl").trim().split("\n").map((l) => JSON.parse(l))
);

export const options = {
  scenarios: {
    replay: {
      executor: "ramping-arrival-rate",
      startRate: 10,
      timeUnit: "1s",
      preAllocatedVUs: 200,
      stages: [
        { target: 50, duration: "2m" },   // aquecimento
        { target: 200, duration: "10m" }, // carga estável
        { target: 600, duration: "3m" },  // pico
      ],
    },
  },
  thresholds: { http_req_duration: ["p(99)<300"] }, // falha o teste se o p99 passar de 300 ms
};

export default function () {
  const req = gravadas[Math.floor(Math.random() * gravadas.length)];
  http.request(req.method, `${__ENV.ALVO}${req.path}`, req.body ?? null);
}
```

Sortear da lista mantém a proporção real entre endpoints. Para reproduzir também a ordem e o ritmo originais, o script precisaria percorrer a lista em sequência, respeitando os intervalos gravados.

### Conceitos relacionados no lab

- [Capacity Planning](/labs/web-dev/system-design/03-capacity-planning/): o que fazer com os números do teste
- [Padrões de Deployment](/labs/web-dev/entrega-continua/05-padroes-de-deployment/): shadow e canary
- [Latência, Throughput e Performance](/labs/web-dev/system-design/04-latencia-e-performance/): percentis e gargalos
- [Testes em Microsserviços](/labs/web-dev/engenharia-de-software/06-testes-em-microsservicos/): onde o teste de carga entra na pirâmide

## Referências

- [Tracing Discord's Elixir Systems (Without Melting Everything)](https://discord.com/blog/tracing-discords-elixir-systems-without-melting-everything) - Nick Krichevsky, Discord, en
- [Amostragem](https://opentelemetry.io/pt/docs/concepts/sampling/) - OpenTelemetry, pt-BR
- [Load Testing with Impulse at Airbnb](https://airbnb.tech/infrastructure/load-testing-with-impulse-at-airbnb/) - Airbnb Engineering, en
- [Ramping arrival rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-arrival-rate/) - Grafana k6, en
