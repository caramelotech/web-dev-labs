# Rate Limiting

## Conceito

**Rate limiting** é a prática de limitar quantas requisições uma origem específica (um usuário, um IP, uma aplicação parceira) pode fazer dentro de um intervalo de tempo.

Sem esse limite, um único cliente mal comportado (ou malicioso) pode consumir uma fatia desproporcional da capacidade do sistema, degradando a experiência de todo mundo. Os motivos mais comuns para limitar requisições:

- Proteger o sistema contra picos que ultrapassem sua capacidade planejada (veja [Capacity Planning](/labs/web-dev/system-design/03-capacity-planning/))
- Evitar abuso deliberado, como scraping agressivo ou tentativas de força bruta em login
- Garantir uso justo entre clientes de uma API paga, respeitando o plano contratado por cada um
- Proteger serviços internos mais frágeis (como um banco de dados) de receberem mais carga do que aguentam

## Token Bucket

Token Bucket (balde de tokens) é o algoritmo de rate limiting mais usado na prática, por equilibrar simplicidade com a capacidade de absorver picos curtos sem ser rígido demais.

A ideia: existe um **bucket** (balde) com capacidade para um número máximo de **tokens**. Cada requisição consome um token do balde; se não houver token disponível, a requisição é bloqueada. O balde é reabastecido continuamente a uma taxa fixa, o **refill rate**.

```mermaid
flowchart TB
    Refill["Refill rate:<br/>10 tokens/segundo"] --> Bucket["Bucket<br/>capacidade máxima: 50 tokens"]
    Req[Requisição chega] --> Check{Existe token<br/>disponível?}
    Bucket --> Check
    Check -->|Sim| OK["Request permitida<br/>(consome 1 token)"]
    Check -->|Não| Blocked["Request bloqueada"]
```

O detalhe importante desse algoritmo é o **burst**: como o bucket acumula tokens até sua capacidade máxima mesmo quando ninguém está fazendo requisições, um cliente que ficou inativo por um tempo consegue disparar uma rajada de requisições de uma vez (até o limite do bucket) sem ser bloqueado, mesmo que essa rajada, momentaneamente, ultrapasse a taxa média configurada. Isso reflete melhor o tráfego real, que raramente é perfeitamente constante.

## Outros algoritmos

- **Fixed Window**: conta requisições dentro de janelas de tempo fixas (ex: "no máximo 100 requisições por minuto", contando de 00 a 59 segundos). Simples de implementar, mas tem um problema conhecido nas bordas da janela: um cliente pode fazer 100 requisições no último segundo de uma janela e mais 100 no primeiro segundo da próxima, totalizando 200 requisições em 2 segundos, mesmo respeitando o limite "por minuto" em cada janela isoladamente.
- **Sliding Window**: em vez de janelas fixas que resetam de uma vez, considera uma janela de tempo que "desliza" continuamente (ex: sempre olhando para os últimos 60 segundos a partir de agora, não para o minuto do relógio). Resolve o problema de borda da Fixed Window, ao custo de mais complexidade de cálculo.
- **Sliding Window Log**: uma variação mais precisa da Sliding Window, que guarda o timestamp exato de cada requisição individual (o "log") para contar com exatidão quantas aconteceram na janela. Mais preciso, mas consome mais memória por cliente, já que precisa lembrar de cada requisição, não só um contador.
- **Sliding Window Counter**: um meio-termo entre a Fixed Window (barata) e a Sliding Window Log (precisa). Em vez de guardar o timestamp de cada requisição, mantém só dois contadores por origem: o da janela fixa atual e o da janela fixa anterior. A contagem estimada é `atual + anterior * (1 - fração_decorrida_da_janela_atual)`. Exemplo com limite de 100 req/min: a janela anterior teve 80 requisições, a atual já tem 30 e estamos a 25% do minuto atual; a estimativa é `30 + 80 * (1 - 0,25) = 90`, abaixo de 100, então a requisição passa. É uma aproximação porque assume que o tráfego da janela anterior foi distribuído por igual: quem concentrou uma rajada no fim da janela anterior é superestimado, quem ficou ocioso é subestimado. Na prática o erro é pequeno e o custo de memória é fixo (dois inteiros, não importa se a origem mandou 10 ou 10 mil requisições). É a abordagem que a Cloudflare usa no rate limiting de produção deles.
- **Leaky Bucket**: parecido com Token Bucket, mas pensado ao contrário: as requisições entram num balde e saem (são processadas) numa taxa fixa e constante, como um balde furado vazando numa velocidade constante. Se as requisições chegam mais rápido do que esse vazamento, o balde enche e transborda (requisições extras são descartadas). Diferente do Token Bucket, ele não permite burst, o processamento é sempre no mesmo ritmo, o que é útil quando o objetivo é suavizar o tráfego para um serviço de trás, não só bloquear excesso.

| Algoritmo              | Permite burst?             | Precisão   | Custo de memória           |
| ---------------------- | -------------------------- | ---------- | -------------------------- |
| Fixed Window           | Sim (no problema de borda) | Baixa      | Baixo                      |
| Sliding Window         | Não                        | Média/Alta | Médio                      |
| Sliding Window Log     | Não                        | Alta       | Alto (guarda cada request) |
| Sliding Window Counter | Pouco (nas bordas)         | Média/Alta | Baixo (dois contadores)    |
| Leaky Bucket           | Não                        | Alta       | Baixo                      |
| Token Bucket           | Sim (controlado)           | Alta       | Baixo                      |

## Onde aplicar

Rate limiting pode ser configurado em vários níveis, e sistemas maduros normalmente combinam mais de um:

- **API Gateway**: o ponto mais comum de aplicar, porque centraliza todo o tráfego que entra no sistema (veja [API Gateway](/labs/web-dev/escalabilidade/09-api-gateway/)).
- **Serviço**: um limite específico de um microsserviço particularmente sensível a carga, além do limite geral do gateway.
- **Usuário**: limite por conta autenticada, o mais justo quando o sistema já sabe quem está fazendo a requisição.
- **IP**: útil antes mesmo de autenticação existir (ex: proteção contra força bruta no próprio endpoint de login), mas menos preciso, porque vários usuários podem compartilhar o mesmo IP (ex: numa rede corporativa).
- **API Key**: comum em APIs públicas, onde cada chave representa um cliente ou aplicação integradora.
- **Tenant**: em sistemas multi-inquilino (multi-tenant), o limite é aplicado por cliente empresarial, garantindo que o uso pesado de um tenant não afete os outros que compartilham a mesma infraestrutura.

### Atrás de uma CDN ou proxy

Quando existe uma CDN, um load balancer ou um proxy na frente da aplicação, quem abre a conexão com o seu servidor é ele, não o usuário. Para o rate limiter, todas as requisições parecem vir do mesmo punhado de IPs (os da CDN). Um limite de "100 requisições por minuto por IP" vira, na prática, um limite de 100 por minuto **para todos os usuários juntos** que passam por aquela edge.

Há duas formas de lidar com isso, e normalmente se usa as duas.

A primeira é recuperar o IP real do cliente. A CDN e os proxies repassam o IP original em headers como `X-Forwarded-For` ou um header próprio (a Cloudflare usa `CF-Connecting-IP`, por exemplo). O cuidado é só confiar nesses headers quando a requisição veio de um proxy seu: qualquer cliente consegue mandar um `X-Forwarded-For` inventado, e se você confiar cegamente, cada requisição de um atacante "vem" de um IP diferente e escapa do limite. No NGINX, isso se configura com `set_real_ip_from` listando os IPs da CDN (veja [Casos de Uso do NGINX](/labs/web-dev/escalabilidade/13-casos-de-uso-do-nginx/)).

A segunda é ter também um limite **por rota**, independente de quem chama: "no máximo 500 requisições por segundo em `/api/busca`". Esse limite não é sobre justiça entre clientes, é sobre proteger a origem como um todo, inclusive no cenário de [cache stampede na CDN](/labs/web-dev/escalabilidade/05-cdn/). O limite por cliente impede que um usuário abuse; o limite por rota impede que a soma de todos derrube o serviço.

## Respondendo ao cliente: 429 e Retry-After

Bloquear não basta, o cliente precisa saber o que aconteceu e quando tentar de novo. A resposta padrão é o status **429 Too Many Requests**, com o header `Retry-After` (o significado do 429 e dos outros códigos está em [Status Codes e Tratamento de Erros](/labs/web-dev/apis/02-status-codes-e-tratamento-de-erros/)). Pela RFC 9110, o `Retry-After` aceita um número de segundos ou uma data HTTP:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/problem+json

{ "title": "Limite de requisições excedido", "detail": "Tente novamente em 30 segundos." }
```

Muitas APIs também informam o estado do limite em toda resposta, não só quando bloqueiam, para o cliente desacelerar antes de bater no teto. Por muito tempo isso foi feito com headers não padronizados, como `X-RateLimit-Limit`, `X-RateLimit-Remaining` e `X-RateLimit-Reset`, que você encontra em APIs como a do GitHub. A IETF tem um rascunho para padronizar o formato, com os headers `RateLimit-Policy` (qual é a regra) e `RateLimit` (quanto ainda resta e em quanto tempo renova). Como ainda não virou RFC, a sintaxe pode mudar; se for adotar, acompanhe a versão do rascunho.

Do lado de quem chama, a regra é respeitar o `Retry-After`. Se ele não vier, use backoff exponencial com jitter (veja [Retry](/labs/web-dev/resiliencia/01-timeout-retry-circuit-breaker-e-bulkhead/)). Um cliente que recebe 429 e tenta de novo no mesmo milissegundo só piora a situação dele e a de todo mundo.

## Rate limiting distribuído

Com uma única instância do gateway, o contador vive na memória dela e tudo é simples. Com 10 instâncias atrás de um load balancer, surge a pergunta: onde fica o contador?

```mermaid
flowchart LR
    subgraph Central[Contador central]
        G1[Gateway 1] --> R[(Redis)]
        G2[Gateway 2] --> R
        G3[Gateway 3] --> R
    end
    subgraph Local[Bucket local]
        L1[Gateway 1<br/>bucket próprio]
        L2[Gateway 2<br/>bucket próprio]
        L3[Gateway 3<br/>bucket próprio]
    end
```

**Contador central** (normalmente no Redis): todas as instâncias consultam e incrementam o mesmo contador, então o limite é exato para o sistema inteiro. O preço é uma ida ao Redis a cada requisição, o que soma latência e transforma o Redis numa dependência de toda chamada. Por que o Redis é a peça usada e como fazer a operação atômica (`INCR` + `EXPIRE`, ou um script Lua para algoritmos de vários passos) está em [Casos de Uso do Redis](/labs/web-dev/escalabilidade/11-casos-de-uso-do-redis/).

**Bucket local**: cada instância tem seu próprio contador em memória. É rápido e não depende de nada externo, mas o limite real vira "limite x número de instâncias". Com 10 instâncias e limite de 100, um cliente consegue até 1.000. Dividir o limite pelo número de instâncias ajuda, mas fica impreciso quando o load balancer não distribui de forma uniforme ou quando o autoscaling muda o número de instâncias.

Na prática, a escolha depende de quanto a precisão importa. Para limite de plano pago ("seu plano dá 10 mil chamadas por dia"), contador central. Para proteção contra sobrecarga, em que passar 20% do limite não é grave, o bucket local resolve. Existem também abordagens híbridas, em que cada instância conta localmente e sincroniza com o contador central de tempos em tempos, trocando um pouco de precisão por menos idas ao Redis.

Sobra uma decisão: o que fazer se o Redis cair?

- **Fail open**: deixar todas as requisições passarem sem limite. O serviço continua respondendo, mas fica desprotegido justamente durante uma falha.
- **Fail closed**: bloquear tudo. Protege a origem, mas derruba a API inteira por causa de um componente auxiliar.

A maioria dos sistemas escolhe fail open com um limite local de emergência: se o Redis não responde, cada instância passa a usar seu próprio bucket, mais conservador, até o Redis voltar.

## Backpressure

Rate limiting rejeita requisições que ultrapassam um limite definido de antemão. **Backpressure** é um mecanismo complementar: em vez de um limite fixo decidido com antecedência, o próprio sistema sinaliza, em tempo real, que está sobrecarregado e que quem está mandando trabalho para ele precisa desacelerar. Isso aparece, por exemplo, quando uma fila cresce além de um limite saudável e passa a rejeitar novas mensagens até os consumers darem conta do que já está acumulado (veja [Filas e Mensageria](/labs/web-dev/mensageria/01-filas-e-mensageria/)), em vez de aceitar mensagens indefinidamente até a memória do broker se esgotar.

## Referências

- [APIs performáticas: Rate Limiting e Caching em Redis](https://www.rocketseat.com.br/blog/artigos/post/apis-performaticas-rate-limiting-caching-redis) - Rocketseat, pt-BR
- [Rate Limiting](https://algomaster.io/learn/system-design/rate-limiting) - AlgoMaster (Ashish Pratap Singh), en
- [Rate Limiting Algorithms: Token Bucket vs Sliding Window vs Fixed Window](https://blog.arcjet.com/rate-limiting-algorithms-token-bucket-vs-sliding-window-vs-fixed-window/) - Arcjet, en
- [How we built rate limiting capable of scaling to millions of domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) - Cloudflare, en
- [Build 5 Rate Limiters with Redis: Fixed Window, Sliding Window, Token Bucket](https://redis.io/tutorials/howtos/ratelimiting/) - Redis, en
- [RFC 9110, seção 10.2.3: Retry-After](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3) - IETF, en
- [RateLimit header fields for HTTP (rascunho)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) - IETF HTTPAPI WG, en
