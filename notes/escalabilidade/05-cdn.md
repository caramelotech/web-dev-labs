# CDN (Content Delivery Network)

## Conceitos

Uma **CDN** (Content Delivery Network, rede de distribuição de conteúdo) é uma rede de servidores espalhados geograficamente que guarda cópias de arquivos e entrega essas cópias a partir do servidor mais próximo de quem está pedindo.

Sem CDN, todo pedido de um arquivo estático (uma imagem, um script) viaja até o servidor de origem, não importa onde ele esteja no mundo. Se o servidor fica em São Paulo e o usuário está no Japão, cada byte percorre esse caminho inteiro, e a velocidade da luz numa fibra óptica já impõe um limite físico de quanto isso pode ser rápido.

```mermaid
flowchart LR
    subgraph SemCDN["Sem CDN"]
        U1[Usuário no Japão] -.longa distância.-> S1[Servidor em São Paulo]
    end
    subgraph ComCDN["Com CDN"]
        U2[Usuário no Japão] --> E2[Edge Location em Tóquio]
        E2 -.só na primeira vez.-> S2[Servidor em São Paulo]
    end
```

As **edge locations** são esses pontos de presença da CDN espalhados pelo mundo (dezenas ou centenas deles, dependendo do provedor). Quando um usuário pede um arquivo, a requisição vai para a edge location mais próxima geograficamente dele, não direto para o servidor de origem.

Na primeira vez que uma edge location recebe um pedido de um arquivo que ainda não tem guardado, ela busca esse arquivo no servidor de origem, guarda uma cópia localmente (isso é o **cache de conteúdo**) e entrega ao usuário. Nas próximas vezes, ela entrega direto da cópia local, sem nem precisar consultar a origem de novo.

## O que colocar em uma CDN

CDN funciona bem para conteúdo que não muda por usuário, ou seja, **conteúdo cacheável**: o mesmo arquivo pode ser servido para milhares de pessoas diferentes sem alteração nenhuma.

Os candidatos mais comuns:

- **Imagens** (fotos de produto, avatares, banners)
- **JavaScript** (bundles da aplicação front-end)
- **CSS** (folhas de estilo)
- **Vídeos** (incluindo streaming, com técnicas específicas de segmentação)
- **Arquivos estáticos em geral**: fontes, PDFs, ícones, arquivos de download

O que normalmente **não** vai para uma CDN é conteúdo dinâmico e personalizado por usuário, como o resultado de um `GET /pedidos/meus-pedidos`, porque cada usuário vê algo diferente, e cachear isso incorretamente pode vazar dado de um usuário para outro. Existem exceções (CDNs modernas oferecem cache de API com regras bem específicas por parâmetro), mas a regra geral é: estático e igual para todo mundo vai pra CDN, dinâmico e pessoal não vai.

## Benefícios

- **Redução de latência**: o usuário busca o arquivo na edge location mais próxima, não do outro lado do mundo.
- **Redução de carga no backend**: cada requisição atendida pela CDN é uma requisição que nunca chega ao servidor de origem. Para um site com muito tráfego de conteúdo estático, isso pode ser a maior parte do tráfego total.
- **Escalabilidade**: a CDN absorve picos de tráfego (por exemplo, um vídeo viralizando) sem que o backend precise crescer para aguentar esse pico, porque a maior parte das requisições nem chega até ele.
- **Disponibilidade**: como a CDN guarda cópias, ela pode continuar servindo conteúdo já cacheado mesmo que o servidor de origem fique temporariamente fora do ar.

## Cache na CDN

O comportamento de cache de uma CDN é controlado principalmente pelo header HTTP `Cache-Control`, enviado pelo servidor de origem junto com a resposta:

```http
Cache-Control: public, max-age=86400
```

- `public`: a resposta pode ser cacheada por qualquer intermediário (CDN, proxy), não só pelo navegador do usuário.
- `max-age=86400`: por quanto tempo, em segundos, o conteúdo pode ficar cacheado antes de ser considerado desatualizado. Esse tempo de vida é o **TTL** (Time To Live).

Enquanto o TTL não expira, a edge location entrega a cópia local sem consultar a origem (**cache hit**). Quando o TTL expira, ou quando o arquivo nunca foi pedido antes naquela edge location, ela precisa buscar (ou revalidar) o conteúdo na origem (**cache miss**).

```mermaid
sequenceDiagram
    participant U as Usuário
    participant E as Edge Location
    participant O as Origem

    U->>E: GET /logo.png
    alt Cache hit (dentro do TTL)
        E-->>U: Retorna cópia local
    else Cache miss (TTL expirado ou primeira vez)
        E->>O: Busca o arquivo
        O-->>E: Retorna e a edge guarda uma cópia
        E-->>U: Retorna ao usuário
    end
```

Um TTL alto reduz a carga na origem, mas atrasa a propagação de mudanças (se você trocar a imagem, usuários podem continuar vendo a antiga até o TTL expirar). É por isso que **invalidation** (invalidação de cache) existe: um comando explícito para forçar a CDN a descartar uma cópia específica antes do TTL natural expirar, geralmente usado logo depois de publicar uma nova versão de um arquivo importante (ex: depois de um deploy que trocou o `main.js`).

Uma prática comum para evitar até precisar invalidar: incluir um hash do conteúdo no nome do arquivo (`main.a1b2c3.js`). Como o nome muda sempre que o conteúdo muda, o arquivo antigo simplesmente para de ser referenciado, sem precisar limpar cache nenhum.

## Cache stampede na origem

A CDN absorve tráfego enquanto o conteúdo está no cache. O momento perigoso é quando um objeto muito acessado expira: a home de um portal durante uma notícia grande, o JSON de preços durante uma promoção. Aí acontece o [cache stampede](/labs/web-dev/escalabilidade/10-cache-e-redis/), só que multiplicado pela geografia. Cada edge location tem sua própria cópia, então quando o TTL vence, cada uma das dezenas (ou centenas) de edges manda requisições para a origem, e dentro de cada edge podem chegar milhares de pedidos pelo mesmo objeto antes de a primeira resposta voltar.

```mermaid
flowchart LR
    U1[Milhares de usuários] --> E1[Edge São Paulo]
    U2[Milhares de usuários] --> E2[Edge Lisboa]
    U3[Milhares de usuários] --> E3[Edge Tóquio]
    E1 -->|miss| O[(Origem)]
    E2 -->|miss| O
    E3 -->|miss| O
```

A origem, que no dia a dia recebe uma fração mínima do tráfego (é para isso que a CDN existe), de repente recebe um pico que nunca foi dimensionada para aguentar. As defesas vêm em camadas.

### Request collapsing na edge

A primeira camada fica dentro de cada edge. Quando várias requisições pelo mesmo objeto chegam juntas e ele não está no cache, a edge manda **uma** requisição para a origem e segura as outras esperando a resposta. Quando ela volta, serve todo mundo com o mesmo conteúdo. É o request coalescing da nota de cache, só que feito pela CDN.

A CloudFront faz isso por padrão para requisições com a mesma chave de cache, e a Fastly chama o recurso exatamente de *request collapsing*. Um detalhe: só junta requisições com a mesma chave de cache. Se a chave inclui um cookie ou uma query string que varia por usuário, cada requisição é diferente para a CDN, e o collapsing não acontece.

### Origin shield e tiered cache

Request collapsing reduz para uma requisição **por edge**. Com 200 edges, ainda são 200 requisições simultâneas na origem. A segunda camada resolve isso colocando um nível intermediário de cache entre as edges e a origem:

```mermaid
flowchart LR
    E1[Edge São Paulo] --> S[Origin shield<br/>uma região]
    E2[Edge Lisboa] --> S
    E3[Edge Tóquio] --> S
    S -->|uma requisição| O[(Origem)]
```

As edges buscam no shield, e só o shield pode ir à origem. Como ele também faz collapsing, a origem recebe, no limite, uma requisição por objeto. Na AWS isso se chama **Origin Shield**; na Cloudflare, **Tiered Cache**. O custo é um salto a mais nos misses (a edge vai até o shield antes da origem) e, em alguns provedores, uma cobrança extra. Para origens frágeis ou caras, compensa.

### Servir conteúdo vencido de propósito

A terceira camada é não deixar o miss acontecer. Com `stale-while-revalidate`, a edge entrega a cópia vencida na hora e busca a nova em segundo plano. Com `stale-if-error`, ela continua servindo a cópia antiga se a origem responder com erro ou estiver fora do ar. Os dois detalhes estão na seção de [refresh-ahead e stale-while-revalidate](/labs/web-dev/escalabilidade/10-cache-e-redis/):

```http
Cache-Control: public, max-age=60, stale-while-revalidate=300, stale-if-error=86400
```

Para objetos diferentes que vencem juntos (todas as páginas de produto publicadas no mesmo deploy, com o mesmo TTL), vale a mesma ideia de **TTL com jitter**: variar um pouco o `max-age` de cada um para que as expirações se espalhem.

### E o rate limiter?

Um rate limiter na frente da origem (no gateway, no NGINX) é a última barreira: se tudo acima falhar, ele impede que a origem caia. Só que ele não resolve o stampede, só muda o sintoma. Em vez de a origem cair, os usuários recebem uma parede de `429`. Ele é uma proteção necessária, mas a solução do stampede é não deixar as requisições duplicadas chegarem lá. Como configurar limites quando todo o tráfego vem da CDN está em [Rate Limiting](/labs/web-dev/escalabilidade/12-rate-limiting/).

## Referências

- [Request and response behavior for custom origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorCustomOrigin.html) - AWS, en
- [Use Amazon CloudFront Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html) - AWS, en
- [Request collapsing](https://www.fastly.com/documentation/guides/concepts/edge-state/cache/request-collapsing/) - Fastly, en
- [Tiered Cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/) - Cloudflare, en
