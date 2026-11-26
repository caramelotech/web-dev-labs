# Funções Limpas

Antes de princípios de design e arquitetura, a qualidade do código aparece na menor unidade dele: a função. Uma função difícil de entender contamina tudo ao redor, porque quem chama precisa abrir o corpo dela para saber o que vai acontecer. As recomendações desta nota vêm principalmente do livro *Clean Code*, de Robert C. Martin, e do catálogo de refatorações de Martin Fowler. São heurísticas, não leis: servem para reconhecer cheiro de problema, não para contar linhas.

## Uma função, uma coisa

A regra mais repetida é que uma função deve fazer uma coisa só, e bem. Um teste prático: se dá para extrair um pedaço dela com um nome que não seja só a repetição do que ela já faz, ela estava fazendo mais de uma coisa.

```ts
// faz três coisas: valida, calcula e persiste
async function processarPedido(pedido: Pedido) {
  if (pedido.itens.length === 0) throw new Error("Pedido vazio");
  if (!pedido.clienteId) throw new Error("Sem cliente");

  let total = 0;
  for (const item of pedido.itens) total += item.preco * item.quantidade;
  if (total > 500) total *= 0.9;

  await db.pedidos.insert({ ...pedido, total });
}

// cada passo com nome próprio
async function processarPedido(pedido: Pedido) {
  validarPedido(pedido);
  const total = calcularTotalComDesconto(pedido.itens);
  await salvarPedido(pedido, total);
}
```

A segunda versão se lê como um índice. Quem quer saber como o desconto funciona abre `calcularTotalComDesconto` e não precisa passar pela validação nem pelo banco no caminho.

Funções curtas são consequência disso, não o objetivo. Uma função de 30 linhas que faz uma coisa só, num nível de abstração só, pode estar ótima. Uma de 8 linhas que mistura regra de negócio com montagem de SQL, não.

## Nomes que dizem o que acontece

O nome é a documentação que sempre está junto do código. Algumas convenções ajudam:

- verbos para funções que fazem algo (`enviarEmailDeBoasVindas`, `calcularFrete`), substantivos para as que só devolvem um valor (`totalDoCarrinho`);
- prefixos `is`/`has`/`pode` para funções que devolvem boolean (`podeCancelar(pedido)`);
- nome comprido e claro é melhor que nome curto e vago: `buscarPedidosPendentesDoCliente` diz mais que `getData`.

Se o nome certo precisa de um "e" (`validarESalvar`), é sinal de que a função faz duas coisas.

## Poucos parâmetros

Quanto mais parâmetros, mais difícil chamar a função certo e mais combinações para testar. O *Clean Code* coloca assim: zero é o ideal, um ou dois estão bem, três já pedem cuidado e mais que isso precisa de um motivo muito bom. Às vezes isso circula como "no máximo três parâmetros", mas a ideia não é ter um limite exato. O que interessa é perceber quando a lista cresce.

O problema piora quando vários parâmetros têm o mesmo tipo:

```ts
criarUsuario("Ana", "ana@email.com", "11999990000", "São Paulo", true, false);
```

Ninguém sabe o que são o `true` e o `false` sem abrir a assinatura, e trocar o telefone pela cidade de lugar compila sem erro. A refatoração mais comum é agrupar os dados num **objeto de parâmetros**:

```ts
criarUsuario({
  nome: "Ana",
  email: "ana@email.com",
  telefone: "11999990000",
  cidade: "São Paulo",
  receberNewsletter: true,
});
```

Em TypeScript isso ainda ganha um tipo nomeado (`NovoUsuario`), que documenta e valida a chamada.

## Guard clauses no lugar de ifs aninhados

Quando uma função tem vários casos especiais antes do caminho principal, os `if` aninhados empurram o que importa para a direita e para baixo:

```ts
function calcularReembolso(pedido: Pedido): number {
  if (pedido) {
    if (pedido.status === "entregue") {
      if (pedido.diasDesdeEntrega <= 7) {
        return pedido.total;
      } else {
        return 0;
      }
    } else {
      return 0;
    }
  } else {
    throw new Error("Pedido inexistente");
  }
}
```

Com **guard clauses**, cada caso especial é tratado e encerrado logo no início, e o caminho principal fica no fim, sem indentação:

```ts
function calcularReembolso(pedido: Pedido): number {
  if (!pedido) throw new Error("Pedido inexistente");
  if (pedido.status !== "entregue") return 0;
  if (pedido.diasDesdeEntrega > 7) return 0;

  return pedido.total;
}
```

Lendo de cima para baixo: "se não existe, erro; se não foi entregue, nada; se passou do prazo, nada; senão, reembolso total". É a refatoração *Replace Nested Conditional with Guard Clauses*, do catálogo de Fowler.

## Cuidado com flags booleanas

Um parâmetro boolean que muda o comportamento da função é um aviso de que ela faz duas coisas:

```ts
gerarRelatorio(dados, true); // true o quê?
```

Lá dentro, quase sempre existe um `if (resumido) { ... } else { ... }` com dois caminhos que pouco têm em comum. Há duas saídas comuns:

- **Duas funções com nomes claros**, que é a preferência de Martin Fowler: `gerarRelatorioResumido(dados)` e `gerarRelatorioCompleto(dados)`. Se as duas compartilham partes, as partes viram funções auxiliares.
- **Um tipo com valores nomeados**, quando existem mais de duas variações ou a escolha vem de configuração: `gerarRelatorio(dados, "resumido")`, com o parâmetro tipado como `"resumido" | "completo"` (ou um `enum`).

Nos dois casos, quem lê a chamada entende o que vai acontecer sem abrir a função.

## Sem efeitos colaterais escondidos

Uma função não deve fazer nada além do que o nome promete. O exemplo clássico:

```ts
async function verificarSenha(usuario: Usuario, senha: string): Promise<boolean> {
  const ok = await bcrypt.compare(senha, usuario.hashSenha);
  if (ok) await sessao.iniciar(usuario); // efeito escondido
  return ok;
}
```

Quem chama `verificarSenha` para confirmar a senha antes de uma operação sensível acaba iniciando uma sessão sem querer. Ou a função muda de nome (`autenticarEIniciarSessao`, que deixa explícito que faz duas coisas), ou, melhor, as duas responsabilidades se separam.

A mesma ideia vale para alterar o objeto recebido como argumento. Se `calcularTotal(pedido)` também preenche `pedido.total`, alguém vai ser pego de surpresa. Prefira devolver o valor e deixar quem chamou decidir o que fazer com ele.

Muitas dessas regras são a versão em pequena escala de princípios que aparecem em [Princípios SOLID](/labs/web-dev/engenharia-de-software/02-solid/), em especial a responsabilidade única.

## Referências

- [Substituir condicional aninhada por cláusulas de guarda](https://refactoring.guru/pt-br/replace-nested-conditional-with-guard-clauses) - Refactoring.Guru, pt-BR
- [Lista longa de parâmetros](https://refactoring.guru/pt-br/smells/long-parameter-list) - Refactoring.Guru, pt-BR
- [FlagArgument](https://martinfowler.com/bliki/FlagArgument.html) - Martin Fowler, en
- *Clean Code: A Handbook of Agile Software Craftsmanship*, cap. 3 "Functions" - Robert C. Martin, Prentice Hall, 2008, en
