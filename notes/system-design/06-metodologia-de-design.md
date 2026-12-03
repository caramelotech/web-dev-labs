# Como Estruturar um System Design

Depois de estudar CDN, load balancer, cache, filas, réplicas e todos os outros componentes individualmente, falta a peça final: uma ordem de raciocínio para juntar tudo isso na hora de projetar um sistema do zero, seja numa entrevista, seja num projeto real. Esta nota reúne essa metodologia, em dez etapas, e um checklist de cenários de falha para testar o design no final. Para um mapa de todos os tópicos que costumam aparecer num design, veja o [Roadmap de System Design](/labs/web-dev/system-design/07-roadmap-de-system-design/).

## Etapa 1: Requisitos

Antes de desenhar qualquer componente, alinhe o que o sistema precisa fazer e sob quais condições (veja [System Design: Fundamentos](/labs/web-dev/system-design/01-o-que-e-system-design/)):

- **Requisitos funcionais**: o que o sistema faz, do ponto de vista de quem usa
- **Requisitos não funcionais**: escala esperada, disponibilidade exigida, latência aceitável

Pular essa etapa é o erro mais comum em entrevistas de system design: desenhar uma arquitetura elaborada para um problema que na verdade tinha requisitos simples, ou o oposto, subestimar a escala e propor algo que não aguentaria o tráfego real.

### Delimite o escopo

"Projete o Instagram" não é um requisito, é um tema. O Instagram tem feed, stories, reels, direct, busca, anúncios, notificações... ninguém desenha tudo isso em 45 minutos, e nem deveria tentar. O primeiro trabalho é transformar o enunciado vago num problema que cabe na conversa, e isso se faz com perguntas:

- **Quais são os casos de uso centrais?** Escolha dois ou três. Para o Instagram: publicar foto, seguir alguém, ver o feed de quem você segue.
- **Quem usa?** Usuário final pelo app, uma API pública para parceiros, um painel interno? Cada um muda o tráfego e a segurança.
- **O que fica de fora?** Diga em voz alta: "stories, direct e anúncios estão fora do escopo". Isso protege o tempo e mostra que a omissão foi escolha, não esquecimento.

Uma pergunta que costuma ficar para depois, e não deveria, é **qual garantia de consistência cada operação precisa**. Um pedido recém-criado precisa aparecer na hora para quem criou? Uma curtida pode levar alguns segundos para aparecer para os outros? A resposta decide banco, cache e o que pode virar processamento assíncrono, então ela é requisito, não detalhe de implementação. O vocabulário para essa conversa (forte, eventual, read-your-writes) está em [Consistência e Replicação](/labs/web-dev/sistemas-distribuidos/01-consistencia-e-replicacao/).

## Etapa 2: Capacity Planning

Transforme os requisitos não funcionais em números concretos, usando o método de [Capacity Planning](/labs/web-dev/system-design/03-capacity-planning/): DAU, requests por usuário, QPS médio e de pico, estimativa de storage e de bandwidth. Esses números são o que justifica cada decisão das próximas etapas, "precisa escalar" não diz nada, "precisa aguentar 20 mil QPS de pico" diz tudo.

### Os números que mudam o design

Além do QPS, alguns números pesam mais que outros na hora de decidir:

| Número                        | O que ele decide                                                                  |
| ----------------------------- | --------------------------------------------------------------------------------- |
| Proporção leitura/escrita     | 100:1 pede cache e réplicas de leitura; 1:1 pede atenção ao caminho de escrita    |
| Pico vs média                 | Pico de 10x num evento pede fila para absorver ou capacidade sobrando             |
| Crescimento dos dados por ano | Se o volume não cabe num servidor em 2 anos, sharding entra no desenho desde já   |
| Distribuição geográfica       | Usuários em vários continentes pedem CDN e, às vezes, dados em mais de uma região |

Os números não precisam ser exatos, precisam ter premissas razoáveis e ditas em voz alta: "vou assumir 10 milhões de usuários ativos por dia, cada um abrindo o feed 20 vezes". Se a premissa estiver errada, quem está do outro lado corrige e você ajusta.

E vale o contrário: se a conta não muda nenhuma decisão, não perca tempo com ela. Calcular storage com três casas decimais para um sistema que obviamente cabe num banco só é gastar minutos que vão fazer falta nas etapas seguintes.

## Etapa 3: Arquitetura inicial

Desenhe o esqueleto: cliente, CDN, load balancer, API Gateway, os serviços que compõem o sistema, cache, filas e banco de dados. A nota de [Arquitetura de uma Aplicação Distribuída](/labs/web-dev/system-design/02-arquitetura-de-referencia/) mostra esse esqueleto de referência, componente por componente.

Nem todo sistema precisa de todas as peças desse esqueleto desde o início, um sistema pequeno pode começar só com cliente, um serviço e um banco. A etapa 2 (capacity planning) é o que diz quais peças já se justificam desde a primeira versão.

### Esboce as entidades centrais

Antes da API e do desenho, liste os substantivos do problema: as coisas que o sistema guarda e troca. Para uma rede social, algo como:

```mermaid
erDiagram
    USER ||--o{ POST : publica
    POST ||--o{ COMMENT : recebe
    POST ||--o{ LIKE : recebe
    USER ||--o{ FOLLOW : segue
```

É uma lista curta, não um schema. Para cada entidade, três perguntas bastam neste momento:

- **O que precisa ser guardado?** Um post tem autor, legenda, URL da imagem e data. A imagem em si não vai para o banco.
- **Como vai ser consultado?** "Posts de quem eu sigo, mais recentes primeiro" é um padrão de acesso bem diferente de "post por id".
- **O que cresce mais rápido?** Curtidas crescem muito mais que usuários. É ali que o volume vai apertar primeiro.

Os campos completos, os índices e a escolha entre SQL e NoSQL ficam para a etapa 6. Aqui o objetivo é ter os nomes certos para usar na API e no desenho.

### Defina as APIs antes de escolher tecnologia

Antes de decidir banco, cache ou fila, liste as operações centrais que o sistema oferece. Num encurtador de URL, são duas: criar uma URL curta (`POST /urls`) e redirecionar (`GET /{shortCode}`). Só de escrever isso já aparece informação útil: uma operação é escrita e a outra é leitura, e a segunda vai ser chamada muito mais vezes que a primeira. A API mostra o que o sistema realmente precisa suportar, e evita infraestrutura para algo que ninguém vai chamar. Como definir contratos, códigos de resposta e versionamento está em [APIs](/labs/web-dev/apis/01-http-rest/).

Com a API na mão, resista à vontade de desenhar tudo de uma vez. Comece pela arquitetura mais simples que atende aos requisitos (cliente, load balancer, servidor de aplicação e banco) e faça uma pergunta: **onde isso quebra quando o tráfego crescer?** É dessa resposta que saem as decisões de escalabilidade da etapa 4, uma de cada vez, cada uma com um motivo. O contrário (começar por Redis, Kafka e Kubernetes) tende a produzir um desenho cheio de peças que ninguém sabe justificar.

Um exemplo completo desse raciocínio, com números, API, modelo de dados e evolução da arquitetura, está no estudo de caso [Encurtador de URL](/labs/web-dev/estudos-de-caso/01-encurtador-de-url/).

## Etapa 4: Escalabilidade

Com o esqueleto no lugar e os números da etapa 2 em mãos, decida como cada parte escala: horizontal scaling atrás do load balancer, replicação e sharding no banco, cache para tirar carga de leitura do banco, filas para absorver picos de escrita. Toda essa camada está detalhada em [Escalabilidade e Infraestrutura](/labs/web-dev/escalabilidade/01-escalabilidade/).

### Encontre o gargalo antes de escolher a solução

Cada componente que entra no desenho precisa responder a um problema que você apontou. A ordem é: olhar a arquitetura simples, perguntar onde ela quebra primeiro e só então escolher a peça. Os gargalos mais comuns e a resposta típica para cada um:

| Onde quebra | Resposta típica |
| --- | --- |
| Banco não aguenta o volume de leitura | [Cache](/labs/web-dev/escalabilidade/10-cache-e-redis/) e [réplicas de leitura](/labs/web-dev/escalabilidade/03-replicacao-de-banco-de-dados/) |
| Volume de escrita alto ou em picos | [Fila](/labs/web-dev/mensageria/01-filas-e-mensageria/) para absorver, [sharding](/labs/web-dev/escalabilidade/02-stateless-e-particionamento/) para dividir |
| Hot key (uma chave recebendo muito mais acesso que as outras) | Cache local, réplicas da chave ou chave composta para espalhar a carga |
| Arquivos grandes (imagem, vídeo) | Object storage (S3, GCS) e [CDN](/labs/web-dev/escalabilidade/05-cdn/), fora do banco e do servidor de aplicação |
| Latência de rede para usuários distantes | [CDN](/labs/web-dev/escalabilidade/05-cdn/) e, se preciso, dados em mais de uma região |
| Ponto único de falha (uma instância, um banco) | Mais instâncias atrás de [load balancer](/labs/web-dev/escalabilidade/07-load-balancer/), réplica com failover |

Se você não consegue dizer qual linha dessa tabela justifica um componente, provavelmente ele ainda não precisa estar lá.

## Etapa 5: Confiabilidade

Um sistema que escala mas cai na primeira falha de rede não está pronto. Aplique os padrões de [Resiliência](/labs/web-dev/resiliencia/01-timeout-retry-circuit-breaker-e-bulkhead/): retry com backoff, timeout em toda chamada entre serviços, circuit breaker nas dependências instáveis, idempotência em qualquer operação que pode ser reenviada, e dead letter queue para mensagens que falham repetidamente.

## Etapa 6: Dados

Volte para a camada de dados com mais detalhe: SQL ou NoSQL (veja [NoSQL](/labs/web-dev/banco-de-dados/11-nosql/)), como modelar as entidades, quais índices o padrão de consulta exige, como a replicação está configurada e qual nível de consistência cada tipo de dado exige (veja [Consistência e Replicação](/labs/web-dev/sistemas-distribuidos/01-consistencia-e-replicacao/)).

## Etapa 7: Performance

Revise o orçamento de latência do caminho crítico (veja [Latência, Throughput e Performance](/labs/web-dev/system-design/04-latencia-e-performance/)): qual o p99 esperado, onde o cache reduz esse número, o que pode sair do caminho síncrono e virar processamento assíncrono via fila.

## Etapa 8: Observabilidade

Um sistema em produção sem observabilidade é uma caixa preta. Defina que logs, métricas e traces (veja [Observabilidade](/labs/web-dev/observabilidade/01-logs-metrics-e-traces/)) o sistema vai expor, quais alertas disparam em cima dessas métricas, e quais SLOs (veja [Disponibilidade](/labs/web-dev/resiliencia/03-disponibilidade/)) definem "o sistema está saudável".

## Etapa 9: Failure Scenarios

A etapa final é atacar o próprio design com perguntas de "e se". Um design só está completo depois de responder, para cada componente crítico, o que acontece quando ele falha:

- E se o banco cair?
- E se o Redis cair?
- E se o Kafka ficar indisponível?
- E se uma instância morrer?
- E se houver um pico de 10x no tráfego?
- E se houver uma partição de rede entre dois serviços?
- E se uma mensagem for processada duas vezes?
- E se uma requisição ficar lenta, sem chegar a falhar de vez?
- E se uma região inteira cair?

Não existe sistema imune a todos esses cenários ao mesmo tempo, o objetivo não é ter resposta perfeita para cada um, é mostrar que cada cenário foi considerado conscientemente, e que a resposta ("o sistema degrada graciosamente", "perdemos disponibilidade mas não dados", "esse cenário é aceitável dado o SLA") foi uma escolha, não um ponto cego.

## Etapa 10: Trade-offs e fechamento

Quase nunca existe a arquitetura perfeita, existe a que faz sentido para estes requisitos. Por isso, mais do que o desenho, o que conta é conseguir explicar o porquê de cada escolha e o que ela custa:

- **Por que esse banco?** "Postgres, porque pedidos e pagamentos precisam de transação, e o volume cabe com réplicas de leitura."
- **Por que cache aqui?** "A leitura de perfil é 100 vezes mais frequente que a escrita, e mostrar um perfil com alguns segundos de atraso não prejudica ninguém."
- **Por que assíncrono?** "Mandar o e-mail de confirmação não precisa segurar a resposta do checkout."
- **Por que consistência eventual?** "Contador de curtidas atrasado não prejudica ninguém; saldo de conta atrasado prejudica."

Repare que cada resposta liga a decisão a um requisito ou a um número das etapas anteriores. Citar mais tecnologias não deixa a resposta mais forte, justificar cada decisão deixa. O catálogo de trade-offs para essa conversa está em [Trade-offs Arquiteturais](/labs/web-dev/system-design/05-trade-offs-arquiteturais/).

Para fechar, não diga que o design está perfeito. Aponte o que sobrou: qual é o próximo gargalo se o tráfego crescer 10x, o que você melhoraria com mais tempo, que cenário de falha da etapa 9 ficou com a resposta mais fraca. Isso mostra que você enxerga os limites do próprio desenho, que é o que se espera de quem vai operar o sistema depois. 🧭

## Catálogo de padrões para sistemas distribuídos

Ao longo de todas as notas de system design deste lab, um conjunto recorrente de padrões aparece repetidas vezes, atacando os mesmos problemas de formas diferentes. Em vez de repetir a explicação de cada um aqui, esta lista serve como índice de onde cada padrão é coberto em profundidade:

| Padrão                                    | Onde é coberto                                                                                                                                                                                                  |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Retry, Timeout, Circuit Breaker, Bulkhead | [Timeout, Retry, Circuit Breaker e Bulkhead](/labs/web-dev/resiliencia/01-timeout-retry-circuit-breaker-e-bulkhead/)                                                                                            |
| Idempotency                               | [Idempotência](/labs/web-dev/resiliencia/02-idempotencia/)                                                                                                                                                      |
| Rate Limiting, Backpressure               | [Rate Limiting](/labs/web-dev/escalabilidade/12-rate-limiting/)                                                                                                                                                 |
| Cache                                     | [Cache e Redis](/labs/web-dev/escalabilidade/10-cache-e-redis/)                                                                                                                                                 |
| Queue, Pub/Sub                            | [Filas e Mensageria](/labs/web-dev/mensageria/01-filas-e-mensageria/)                                                                                                                                           |
| Replication                               | [Replicação e Escalabilidade do Banco de Dados](/labs/web-dev/escalabilidade/03-replicacao-de-banco-de-dados/) e [Consistência e Replicação](/labs/web-dev/sistemas-distribuidos/01-consistencia-e-replicacao/) |
| Sharding                                  | [Stateless, Particionamento e Sharding](/labs/web-dev/escalabilidade/02-stateless-e-particionamento/)                                                                                                           |
| Load Balancing                            | [Load Balancer](/labs/web-dev/escalabilidade/07-load-balancer/)                                                                                                                                                 |
| Health Check                              | [Load Balancer](/labs/web-dev/escalabilidade/07-load-balancer/) (seção Health Checks)                                                                                                                           |
| Failover                                  | [Load Balancer](/labs/web-dev/escalabilidade/07-load-balancer/) e [Disponibilidade](/labs/web-dev/resiliencia/03-disponibilidade/)                                                                              |

Uma boa resposta de system design, na prática, é reconhecer qual desses padrões resolve qual dos "e se" da etapa anterior, e justificar por que ele se encaixa (ou não vale a complexidade) para o problema específico em mãos.

## Referências

- [System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) - Hello Interview, en
- [A Framework For System Design Interviews](https://bytebytego.com/courses/system-design-interview/a-framework-for-system-design-interviews) - ByteByteGo (Alex Xu), en
