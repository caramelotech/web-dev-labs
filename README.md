# Web Dev Labs

Notas e exercícios em português para aprender desenvolvimento web, do HTML ao system design.

Você pode ler no [site do lab](https://caramelotech.com.br/labs/web-dev/) ou direto aqui, na pasta `notes/`.

## Conteúdo

| Seção                | Escopo                                                                   |
| -------------------- | ------------------------------------------------------------------------ |
| Fundamentos Web      | HTML, CSS e base da plataforma web                                       |
| Front-end e Design   | Atomic Design, front-end avançado e organização de interfaces            |
| Engenharia e Backend | Algoritmos, engenharia de software, APIs e bancos de dados               |
| Arquitetura e Escala | System design, mensageria, microsserviços, resiliência e observabilidade |
| Ferramentas          | Git, Conventional Commits, Pull Requests, fluxos e GPG                   |
| Prática              | Exercícios e projetos para aplicar os conteúdos do lab                   |

## Estrutura do repositório

```text
web-dev-labs/
├── notes/           -> Notas em Markdown puro publicadas no Caramelo Labs
│   └── pratica/     -> Exercícios e projetos propostos
├── examples/        -> Exemplos de código e projetos implementados de desenvolvimento web
├── sidebar.json     -> Ordem das seções no hub
├── .github/         -> Automações do repositório
└── LICENSE
```

O site é montado por outro repositório, o [hub dos labs](https://github.com/caramelotech/labs), que busca as notas daqui.

## Como estudar

1. Comece pelo [site do lab](https://caramelotech.com.br/labs/web-dev/) ou pelas notas em `notes/`
2. Siga a ordem sugerida em `sidebar.json`
3. Use `examples/` para ver implementações prontas
4. Pratique com os [exercícios](notes/pratica/01-exercicios.md)
5. Escolha um dos [projetos](notes/pratica/02-projetos.md) e construa o seu

## Escrevendo notas

As notas em `notes/` são Markdown puro, sem frontmatter (o bloco de metadados no topo do arquivo):

- A primeira linha da nota deve ser o título: `# Título da Nota`
- Use prefixo numérico no nome do arquivo para controlar a ordem: `01-introducao.md`, `02-conceitos.md`
- Agrupe conteúdos por tema em subpastas
- Imagens ficam junto das notas e usam caminho relativo
- Links internos publicados no hub usam o caminho completo: `/labs/web-dev/<secao>/<arquivo-com-prefixo>/`

Ao criar uma nova subpasta de tema, adicione a seção correspondente em `sidebar.json`.

## Lint

O Markdown é validado com o [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2), usando as regras de `.markdownlint-cli2.jsonc`. O mesmo lint roda no CI (`.github/workflows/lint-markdown.yml`) em todo pull request e push em `main`. É preciso ter o Node.js instalado; o `npx` baixa a ferramenta na hora, sem instalar nada no repositório.

Para corrigir automaticamente o que for possível:

```bash
npx --yes markdownlint-cli2 --fix
```

Para só verificar, sem alterar arquivos (é o que o CI executa):

```bash
npx --yes markdownlint-cli2
```

Algumas regras não têm correção automática, como os títulos duplicados (MD024). Elas continuam aparecendo na saída depois do `--fix` e precisam ser ajustadas à mão.

## Como contribuir

O [guia de contribuição](https://github.com/caramelotech/.github/blob/main/.github/CONTRIBUTING.md) da Caramelo Tech mostra o caminho do fork ao pull request. Neste lab, siga também estes pontos:

- Escreva em português, com exemplos curtos, e explique o porquê além do como
- Em cada exercício, informe o objetivo, o nível (iniciante, intermediário ou avançado) e os critérios de sucesso em checklist
- Em cada projeto, informe o objetivo, os requisitos em checklist e um exemplo de entregável

Dá para revisar as notas direto no GitHub. Se quiser ver como ficam no site, clone o [hub](https://github.com/caramelotech/labs) ao lado deste repositório e rode dentro dele:

```bash
npm install
npm run fetch:local
npm run dev
```

Um projeto [Caramelo Tech](https://caramelotech.com.br).
