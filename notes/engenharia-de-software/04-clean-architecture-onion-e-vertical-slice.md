# Clean Architecture, Onion e Vertical Slice

[Arquitetura em Camadas](/labs/web-dev/engenharia-de-software/03-arquitetura-em-camadas/) terminou na arquitetura hexagonal: a regra de negócio no centro, sem depender de nada externo, e a infraestrutura plugada por fora. Onion e Clean Architecture são variações dessa mesma ideia, com nomes e desenhos diferentes. Vertical Slice vai por outro caminho: em vez de discutir em quantas camadas fatiar o sistema, ela fatia por funcionalidade.

## A ideia em comum: dependências apontam para dentro

Hexagonal (Alistair Cockburn, 2005), Onion (Jeffrey Palermo, 2008) e Clean Architecture (Robert C. Martin, 2012) dizem praticamente a mesma coisa:

- o domínio, isto é, as regras de negócio, fica no centro;
- o centro não conhece banco de dados, framework web, fila ou biblioteca de e-mail;
- quem está fora conhece quem está dentro, nunca o contrário.

O próprio Robert Martin apresentou a Clean Architecture como uma tentativa de juntar hexagonal, Onion e outras propostas parecidas numa só. Por isso, numa entrevista, vale mais mostrar que entende a regra comum do que decorar os desenhos.

## Onion Architecture

A Onion desenha o sistema como camadas concêntricas de uma cebola:

```mermaid
flowchart TB
    subgraph Infra[Infraestrutura, UI e testes]
      subgraph App[Serviços de aplicação]
        subgraph DS[Serviços de domínio]
          DM[Modelo de domínio]
        end
      end
    end
```

- **Modelo de domínio** no núcleo: entidades e regras, como `Pedido` sabendo calcular o próprio total.
- **Serviços de domínio**: regras que envolvem mais de uma entidade e as interfaces de repositório (`PedidoRepository`), que o domínio define mas não implementa.
- **Serviços de aplicação**: os casos de uso, que orquestram o domínio.
- **Infraestrutura, UI e testes** na casca: a implementação do repositório com o ORM, os controllers e as integrações.

A diferença para as camadas tradicionais está no banco. No modelo clássico, a camada de dados fica no fundo e todo mundo depende dela. Na Onion, o acesso a dados vai para a casca de fora, e o núcleo só conhece a interface.

## Clean Architecture

A Clean Architecture usa quatro círculos e dá nomes mais orientados a casos de uso:

```mermaid
flowchart TB
    subgraph F[Frameworks e drivers: web, banco, UI]
      subgraph A[Interface adapters: controllers, presenters, gateways]
        subgraph U[Use cases: regras da aplicação]
          E[Entities: regras de negócio]
        end
      end
    end
```

- **Entities**: as regras de negócio mais estáveis, que existiriam mesmo sem o sistema (um juro calculado de um certo jeito).
- **Use cases**: o que a aplicação faz, como `CriarPedido` ou `CancelarAssinatura`. Cada caso de uso é uma classe ou função com uma entrada e uma saída claras.
- **Interface adapters**: traduzem entre o formato que o caso de uso entende e o formato do mundo de fora (HTTP, SQL, JSON).
- **Frameworks e drivers**: Express, NestJS, Prisma, PostgreSQL. Ficam na borda, para poderem ser trocados.

A **regra de dependência** resume tudo: código de um círculo só pode depender de círculos mais internos. Nada que é declarado num círculo de fora (nome de classe, função, formato de dado) pode aparecer num de dentro.

Um caso de uso em TypeScript fica mais ou menos assim:

```ts
// use-cases/criar-pedido.ts - não importa nada de Express nem de Prisma
export interface PedidoRepository {
  salvar(pedido: Pedido): Promise<void>;
}

export class CriarPedido {
  constructor(private readonly pedidos: PedidoRepository) {}

  async executar(entrada: { clienteId: string; itens: Item[] }): Promise<{ pedidoId: string }> {
    const pedido = Pedido.criar(entrada.clienteId, entrada.itens); // regra fica na entidade
    await this.pedidos.salvar(pedido);
    return { pedidoId: pedido.id };
  }
}
```

O controller HTTP e a implementação `PedidoRepositoryPrisma` ficam em pastas de fora, e é o ponto de montagem da aplicação (o `main.ts` ou o container de injeção de dependência) que liga uma coisa na outra. É a inversão de dependência do [SOLID](/labs/web-dev/engenharia-de-software/02-solid/) aplicada ao sistema inteiro.

## Vertical Slice Architecture

Todas as anteriores organizam o código **por camada técnica**. Para adicionar o campo "cupom de desconto" no fluxo de criar pedido, você mexe no controller, no DTO, no caso de uso, na entidade, no repositório e no mapper, cada um numa pasta diferente.

A Vertical Slice Architecture, popularizada por Jimmy Bogard, inverte o eixo: o código é organizado **por funcionalidade**. Cada fatia contém tudo o que uma requisição precisa, da entrada ao banco.

```text
Por camada                       Por fatia vertical
src/                             src/features/
  controllers/                     pedidos/
    pedido.controller.ts             criar-pedido/
  services/                            criar-pedido.handler.ts
    pedido.service.ts                  criar-pedido.schema.ts
  repositories/                        criar-pedido.test.ts
    pedido.repository.ts             cancelar-pedido/
  dtos/                                cancelar-pedido.handler.ts
    criar-pedido.dto.ts                cancelar-pedido.test.ts
```

A ideia de fundo é que funcionalidades diferentes mudam por motivos diferentes. Então o acoplamento deve ser alto **dentro** de uma fatia e baixo **entre** fatias. Cada fatia pode até escolher a própria abordagem: a listagem de pedidos faz uma query SQL direta, enquanto a criação passa por uma entidade com regras.

O custo aparece quando as fatias começam a duplicar regra de negócio. Se três fatias calculam o total do pedido cada uma do seu jeito, é hora de mover esse cálculo para uma entidade ou um serviço compartilhado. Vertical Slice não proíbe um domínio comum, só evita criar camadas antes de existir motivo.

## Comparando as abordagens

| Abordagem          | Organiza o código por     | Bom para                                                          | Cuidado com                                       |
| ------------------ | ------------------------- | ----------------------------------------------------------------- | ------------------------------------------------- |
| Camadas            | Camada técnica            | CRUDs e regras diretas                                            | Regra de negócio presa ao banco                   |
| Hexagonal / Onion  | Domínio no centro, portas | Domínio rico com integrações que mudam                            | Interfaces demais para pouca regra                |
| Clean Architecture | Círculos e casos de uso   | Sistemas grandes e de vida longa                                  | Cerimônia (DTO e mapper para tudo) em app pequeno |
| Vertical Slice     | Funcionalidade            | Times que entregam por feature, muitos casos de uso independentes | Regra de negócio duplicada entre fatias           |

Elas também se combinam. Um arranjo comum em projetos .NET e Node é organizar as pastas por fatia vertical e, dentro de cada uma, manter a regra de dependência da Clean Architecture: o handler conhece o domínio, e o domínio não conhece o handler.

Na dúvida, comece simples. Um serviço pequeno com camadas bem separadas já resolve muita coisa, e dá para extrair um domínio isolado quando a regra de negócio crescer. Pagar o custo de quatro círculos num CRUD de cinco endpoints é a forma mais comum de errar com essas arquiteturas. Quando o sistema cresce a ponto de cada área precisar de autonomia de deploy, a conversa passa a ser a de [Fundamentos de Microsserviços](/labs/web-dev/microsservicos/01-fundamentos-de-microsservicos/), que trata também do monólito modular como caminho intermediário.

## Referências

- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) - Robert C. Martin, en
- [The Onion Architecture: part 1](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/) - Jeffrey Palermo, en
- [Vertical Slice Architecture](https://www.jimmybogard.com/vertical-slice-architecture/) - Jimmy Bogard, en
- [Arquiteturas comuns de aplicativos da Web](https://learn.microsoft.com/pt-br/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) - Microsoft Learn, pt-BR
