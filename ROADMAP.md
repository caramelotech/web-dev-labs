# Roadmap de conteúdo

Backlog do Web Dev Labs, organizado para estudo de entrevista de backend pleno. Baseado na trilha Engenharia de Software → System Design definida em conversa com o usuário. Não é publicado no site (só `notes/` e `sidebar.json` são publicados).

Este arquivo lista o **escopo de cada seção** e o **que ainda falta cobrir** (itens ⬜). O que já existe está em `notes/` - não replicamos aqui a lista de notas prontas, e adicionar uma nota dentro de um escopo já descrito não exige atualizar este arquivo, só remover o item do backlog se ele estava lá.

Algumas notas em `notes/` ainda são esqueleto (só headings, sem conteúdo). Para completá-las de uma vez, rode `/labs-fill notes/`.

## Trilha 1: Engenharia de Software

### `fundamentos/`

Escopo: fundamentos de front-end (HTML e CSS). Fundamentos de programação (algoritmos, estruturas de dados, complexidade) ficam em `algoritmos-e-estruturas-de-dados/`.

Sem lacunas planejadas no momento.

### `typescript/`

Escopo: TypeScript do básico ao avançado - sistema de tipos, narrowing, generics, tipos avançados, módulos, tsconfig e padrões para projetos reais.

- ⬜ Decorators (padrão do TS 5.0 vs `experimentalDecorators`)
- ⬜ TypeScript com React em profundidade (hooks, context, componentes genéricos)
- ⬜ TypeScript no back-end com Node (ex: NestJS)
- ⬜ Declaration merging e module augmentation em detalhe
- ⬜ Recursos recentes: `NoInfer`, `using` e explicit resource management

### `algoritmos-e-estruturas-de-dados/`

Escopo: base para resolver problemas - pilares de estudo, lógica e pensamento computacional, estruturas de dados, complexidade (Big O), paradigmas de projeto de algoritmos e padrões de resolução de problemas.

Sem lacunas planejadas no momento.

### `engenharia-de-software/`

Escopo: design e qualidade de código, princípios, padrões de projeto e testes.

- ⬜ DRY, KISS, YAGNI
- ⬜ Code smells (funções limpas já estão em `01-funcoes-limpas`)
- ⬜ Refactoring
- ⬜ Cohesion, Coupling, Separation of Concerns
- ⬜ Composition vs Inheritance
- ⬜ Design Patterns - Creational (Factory, Builder, Singleton)
- ⬜ Design Patterns - Structural (Adapter, Decorator, Facade, Proxy)
- ⬜ Design Patterns - Behavioral (Strategy, Observer, Command, Template Method, Chain of Responsibility)
- ⬜ Padrões de backend: Repository, Service Layer, Dependency Injection, Unit of Work
- ⬜ Domain-Driven Design (Bounded Context, Aggregates, Entities, Value Objects)
- ⬜ Modular Monolith
- ⬜ Test doubles (mock, stub, spy, fake) em detalhe
- ⬜ TDD

### `apis/`

Escopo: projeto de APIs - protocolos, estilos de comunicação, segurança e evolução.

- ⬜ Ataques web comuns: DDoS (XSS, CSRF e injeção já estão em `09-seguranca-de-apis-na-pratica`)
- ⬜ TLS/SSL em detalhe (handshake, certificados, cadeia de confiança)

### `banco-de-dados/`

Escopo: bancos relacionais e NoSQL - modelo, garantias transacionais, concorrência, arquitetura interna das engines, performance de consultas (índices, planos de execução, diagnóstico de queries lentas), busca (tipos de busca, full-text) e operação em produção (connection pooling, migrations, backup e recuperação).

- ⬜ Armazenamento distribuído (HDFS) e processamento distribuído com Spark

## Trilha 2: System Design

### `system-design/`

Escopo: projeto de sistemas - fundamentos, capacity planning, latência, trade-offs, metodologia e o roadmap de tópicos.

- ⬜ Usuários e padrões de uso (tipos, roles, demografia, picos, web vs mobile)
- ⬜ Fundamentos de rede: TCP vs UDP, RTT
- ⬜ Threads e capacidade de um servidor (concorrência vs paralelismo já está em `04-latencia-e-performance`)

### `sistemas-distribuidos/`

Escopo: consistência, replicação e coordenação entre nós. CAP e PACELC ficam em `banco-de-dados/`.

Sem lacunas planejadas no momento.

### `transacoes-distribuidas/`

Escopo: manter dados coerentes entre serviços sem uma transação única - consistência transacional, 2PC, Saga, dual-write, Outbox, CDC, Event Sourcing, CQRS.

Sem lacunas planejadas no momento.

### `mensageria/`

Escopo: comunicação assíncrona - arquitetura orientada a eventos, filas, brokers (Kafka, RabbitMQ), comparação de plataformas (Kafka, RabbitMQ, SQS, Solace), evolução de schema, garantias de entrega, idempotência e casos de uso.

- ⬜ SQS/SNS em detalhe (só há um comparativo de alto nível por enquanto)

### `resiliencia/`

Escopo: padrões para o sistema aguentar falha - timeout, retry, circuit breaker, bulkhead, idempotência, disponibilidade (SLA/SLO/SLI, failover, DR).

Sem lacunas planejadas no momento.

### `microsservicos/`

Escopo: arquitetura de microsserviços - fundamentos, decomposição/bounded context, comunicação entre serviços, config server e endpoints operacionais.

Sem lacunas planejadas no momento.

### `observabilidade/`

Escopo: enxergar o sistema em produção - logs, métricas, traces, correlação e ferramentas (Zipkin, Prometheus, Grafana, ELK, OpenTelemetry).

Sem lacunas planejadas no momento.

### `entrega-continua/`

Escopo: empacotar, entregar e hospedar - virtualização e containers, Docker, Kubernetes, CI/CD para microsserviços e categorias de serviço em nuvem.

- ⬜ IaC (Terraform)

### `estudos-de-caso/`

Escopo: system design na prática, problemas resolvidos ponta a ponta e casos reais de produção.

- ⬜ Rate Limiter
- ⬜ Notification System
- ⬜ Payment System
- ⬜ Sistema de feed / rede social
- ⬜ Plataforma de streaming

## Notas de escopo

- Segurança (authn/authz, OWASP, OAuth2, JWT) tem uma primeira cobertura em `apis/02-seguranca-e-evolucao-de-apis.md`, com JWT aprofundado em `apis/06-jwt.md`. Performance aparece espalhada nas notas que já a usam na prática (ex: índices dentro de Databases).
- Prioridade sugerida: fechar os esqueletos pendentes de `/labs-fill` antes de abrir seções novas.
