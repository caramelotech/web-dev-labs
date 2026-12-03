# Métricas de performance em páginas web

## Por que medir a performance percebida

"A página carregou em 3 segundos" diz pouco. Três segundos de tela branca seguidos de tudo aparecendo de uma vez é uma experiência bem diferente de ver o título em 0,5 s e a imagem principal em 1,5 s, mesmo que o evento `load` dispare no mesmo instante nos dois casos. O que importa para quem usa é a **performance percebida**: quando algo aparece, quando o conteúdo principal está lá, se dá para clicar sem o botão fugir do lugar.

Por isso o Google definiu as **Core Web Vitals**, um conjunto pequeno de métricas centradas na experiência de quem usa:

| Métrica | Pergunta que responde                        |
| ------- | -------------------------------------------- |
| **LCP** | O conteúdo principal já apareceu?            |
| **INP** | A página responde rápido quando eu interajo? |
| **CLS** | A página fica parada ou os elementos pulam?  |

O INP (Interaction to Next Paint) substituiu o antigo FID (First Input Delay) em março de 2024. Ele não é o foco desta nota, mas vale saber que faz parte do trio. As Core Web Vitals entram como sinal de ranqueamento na busca do Google, então performance ruim também custa visibilidade, não só paciência do usuário. 🐢

Além das três principais, existem métricas de apoio que ajudam a **diagnosticar** por que uma Core Web Vital está ruim. As duas mais usadas são o **TTFB** e o **FCP**: se o LCP está lento, olhar para elas primeiro costuma mostrar se o problema está no servidor ou no navegador.

Dá para enxergar as métricas como marcos numa linha do tempo de carregamento:

```mermaid
flowchart LR
    A[Navegador faz a requisição] --> B[TTFB<br/>chega o primeiro byte]
    B --> C[FCP<br/>primeiro conteúdo pintado]
    C --> D[LCP<br/>maior elemento pintado]
    D --> E[Página estável e interativa<br/>CLS e INP medidos durante toda a visita]
```

O CLS e o INP não são um ponto na linha: eles são acumulados enquanto a pessoa está na página.

## TTFB (Time to First Byte)

O TTFB mede o tempo entre o início da navegação e a chegada do **primeiro byte** da resposta HTML. É a métrica mais "de backend" do grupo, e é a primeira peça do dominó: nada é pintado antes do HTML começar a chegar.

Entra na conta tudo o que acontece antes desse byte:

- redirecionamentos (cada `301`/`302` é uma ida e volta extra)
- consulta DNS para descobrir o IP do servidor
- abertura da conexão TCP e o handshake TLS (HTTPS)
- o tempo que o servidor leva para processar a requisição e começar a responder

```mermaid
flowchart LR
    R[Redirecionamentos] --> D[DNS] --> T[TCP + TLS] --> S[Processamento<br/>no servidor] --> B[Primeiro byte]
```

| Classificação   | TTFB              |
| --------------- | ----------------- |
| Bom             | até 0,8 s         |
| Precisa melhorar| de 0,8 s a 1,8 s  |
| Ruim            | acima de 1,8 s    |

Para melhorar:

- **CDN**: serve a resposta de um ponto perto do usuário e encurta DNS, conexão e rede (detalhes em [CDN](/labs/web-dev/escalabilidade/05-cdn/))
- **Cache no servidor**: se a página não muda a cada requisição, não faz sentido montar tudo de novo; guardar o HTML pronto ou os dados em cache corta o tempo de processamento (ver [Cache e Redis](/labs/web-dev/escalabilidade/10-cache-e-redis/))
- **Menos redirecionamentos**: link direto para `https://www.site.com/pagina` em vez de passar por `http://site.com` antes
- **Renderização no servidor eficiente**: evitar que o SSR espere todas as consultas terminarem antes de mandar qualquer coisa. Streaming de HTML com `Suspense` envia o "esqueleto" da página logo e completa o resto depois (ver [Data fetching com Suspense e use()](/labs/web-dev/frontend-avancado/01-data-fetching-com-suspense-e-use/))

O TTFB sozinho não diz se a página está boa: um site renderizado no cliente pode ter TTFB ótimo e entregar só um `<div id="root">` vazio. Por isso ele é métrica de apoio.

## FCP (First Contentful Paint)

O FCP marca o momento em que o navegador pinta o **primeiro conteúdo** na tela: um pedaço de texto, uma imagem, um SVG ou um `<canvas>` não branco. Cor de fundo não conta. É o instante em que a pessoa percebe "ok, está carregando alguma coisa".

| Classificação   | FCP               |
| --------------- | ----------------- |
| Bom             | até 1,8 s         |
| Precisa melhorar| de 1,8 s a 3,0 s  |
| Ruim            | acima de 3,0 s    |

O que costuma atrasar o FCP:

- **TTFB alto**: se o HTML demora a chegar, todo o resto atrasa junto
- **CSS bloqueante de renderização**: o navegador não pinta nada enquanto não terminar de baixar e processar os `<link rel="stylesheet">` do `<head>`
- **JavaScript bloqueante**: um `<script src>` sem `defer`/`async` no `<head>` para a leitura do HTML até ser baixado e executado
- **Fontes web**: por padrão, alguns navegadores deixam o texto invisível enquanto a fonte customizada não chega

Como melhorar:

```html
<head>
  <!-- CSS crítico (o necessário para a primeira dobra) direto no HTML -->
  <style>
    header { display: flex; padding: 1rem; }
    h1 { font-size: 2rem; }
  </style>

  <!-- O restante do CSS carregado sem bloquear a pintura -->
  <link rel="preload" href="/estilos.css" as="style" onload="this.rel='stylesheet'" />

  <!-- defer: baixa em paralelo e executa só depois do HTML ser lido -->
  <script src="/app.js" defer></script>
</head>
```

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  /* mostra o texto com a fonte do sistema até a customizada chegar */
  font-display: swap;
}
```

A diferença entre `defer` e `async`: os dois baixam o script em paralelo, mas `defer` executa na ordem e só depois do HTML pronto, enquanto `async` executa assim que termina de baixar, interrompendo o parser. Para scripts da própria aplicação, `defer` é o padrão mais seguro; `async` combina com scripts independentes, como analytics.

## LCP (Largest Contentful Paint)

O LCP mede quando o **maior elemento visível** na área inicial da tela termina de ser renderizado. A ideia é aproximar o momento em que o conteúdo principal da página apareceu, que é o que a pessoa veio ver.

Contam como candidatos ao LCP:

- elementos `<img>` (e `<image>` dentro de um `<svg>`)
- `<video>` (a imagem de `poster` ou o primeiro quadro exibido)
- elementos com imagem de fundo via `background-image: url(...)`
- elementos de bloco que contêm texto, como um `<h1>` ou um `<p>` grande

O navegador vai atualizando o candidato à medida que elementos maiores aparecem e para de registrar quando a pessoa interage (clique, tecla, rolagem). Em uma página de produto, o LCP costuma ser a foto principal; num blog, o título ou o primeiro parágrafo.

| Classificação   | LCP               |
| --------------- | ----------------- |
| Bom             | até 2,5 s         |
| Precisa melhorar| de 2,5 s a 4,0 s  |
| Ruim            | acima de 4,0 s    |

### As quatro partes do LCP

Quando o LCP é uma imagem, o tempo total pode ser quebrado em quatro partes. Saber qual delas está grande diz onde atacar:

```mermaid
flowchart LR
    A[1. TTFB<br/>HTML começa a chegar] --> B[2. Atraso de carregamento<br/>até o navegador começar a baixar a imagem]
    B --> C[3. Tempo de carregamento<br/>download da imagem]
    C --> D[4. Atraso de renderização<br/>até a imagem ser pintada]
```

1. **TTFB**: tudo o que já foi visto na seção de TTFB
2. **Atraso de carregamento do recurso**: tempo entre o primeiro byte e o início do download da imagem. Fica grande quando a imagem só é descoberta tarde, por exemplo quando é inserida por JavaScript ou está num `background-image` dentro de um CSS externo
3. **Tempo de carregamento do recurso**: o download em si. Cresce com imagens pesadas ou em formato antigo
4. **Atraso de renderização**: tempo entre a imagem chegar e aparecer. Acontece quando CSS ou JavaScript bloqueantes ainda estão segurando a pintura

Na prática, o atraso de carregamento costuma ser o vilão escondido: a imagem é leve, mas o navegador só fica sabendo que ela existe tarde demais.

### Como melhorar o LCP

```html
<!-- A imagem principal: prioridade alta, sem lazy loading -->
<img
  src="/hero-800.webp"
  srcset="/hero-400.webp 400w, /hero-800.webp 800w, /hero-1600.webp 1600w"
  sizes="(max-width: 600px) 100vw, 800px"
  width="800"
  height="450"
  fetchpriority="high"
  alt="Pessoa programando em um notebook"
/>
```

- **`fetchpriority="high"`** avisa o navegador que essa imagem passa na frente das outras na fila de download
- **`<link rel="preload">`** resolve o caso da imagem descoberta tarde (fundo em CSS, imagem renderizada por JS):

  ```html
  <link rel="preload" as="image" href="/hero-800.webp" fetchpriority="high" />
  ```

- **Imagens otimizadas e responsivas**: formatos modernos (WebP, AVIF), compressão e `srcset`/`sizes` para o celular não baixar a versão de 1600 px
- **Nunca usar `loading="lazy"` na imagem principal**: lazy loading adia o download até o navegador calcular o layout e ver que a imagem está na tela, o que aumenta justamente o atraso de carregamento. Use lazy só nas imagens abaixo da primeira dobra

## CLS (Cumulative Layout Shift)

Sabe quando você vai clicar em um link e, um instante antes, um banner carrega em cima e você acaba clicando no anúncio? 😤 Isso é **layout shift**, e o CLS mede o quanto isso acontece: o quanto elementos visíveis mudam de posição sem a pessoa ter provocado.

Diferente das outras métricas, o CLS **não é medido em segundos**, é uma pontuação sem unidade.

### Como a pontuação é calculada

Cada mudança inesperada de layout gera uma pontuação:

```text
pontuação do shift = fração de impacto x fração de distância
```

- **Fração de impacto**: quanto da área visível (viewport) foi afetada pelos elementos que se moveram, somando a posição antes e depois
- **Fração de distância**: o quanto o elemento se deslocou, em relação à maior dimensão da viewport

Exemplo: um bloco que ocupa metade da tela desce 25% da altura da tela. A área afetada (antes + depois) é 75% da tela, então a fração de impacto é 0,75. A fração de distância é 0,25. Pontuação: `0,75 x 0,25 = 0,1875`.

Os shifts são agrupados em **janelas de sessão**: shifts que acontecem com menos de 1 s entre um e outro entram na mesma janela, e cada janela dura no máximo 5 s. O CLS da página é a soma da **pior janela**, não a soma de tudo desde que a página abriu. Assim, uma página que fica aberta por horas não é punida por pequenos movimentos espalhados ao longo do tempo.

Mudanças que acontecem até 500 ms depois de uma interação da pessoa (clicar em "ver mais" e o conteúdo expandir) não contam: elas são esperadas.

| Classificação   | CLS              |
| --------------- | ---------------- |
| Bom             | até 0,1          |
| Precisa melhorar| de 0,1 a 0,25    |
| Ruim            | acima de 0,25    |

### Causas comuns e como evitar

- **Imagens e vídeos sem dimensões**: o navegador não sabe quanto espaço reservar e empurra o conteúdo quando a imagem chega. Declarar `width` e `height` no HTML, ou `aspect-ratio` no CSS, resolve:

  ```css
  .thumb {
    width: 100%;
    aspect-ratio: 16 / 9;
  }
  ```

- **Anúncios, embeds e iframes**: reservar o espaço do container com `min-height` antes do conteúdo carregar
- **Fontes trocando**: quando a fonte customizada chega com tamanho diferente da fonte de fallback, o texto reflui. Usar fontes de fallback com métricas parecidas, fazer `preload` da fonte principal ou ajustar com `size-adjust` no `@font-face` reduz o salto
- **Conteúdo injetado acima do que já existe**: banner de cookies ou aviso que empurra a página para baixo. Prefira sobrepor (posição fixa) ou reservar o espaço desde o início
- **Animações que mexem no layout**: animar `top`, `left`, `width` ou `height` move vizinhos. Animar com `transform` (`translate`, `scale`) não dispara layout e não conta como shift

## Como medir na prática

### Laboratório vs campo

Existem duas formas de coletar essas métricas, e os números delas raramente batem:

- **Dados de laboratório**: um teste controlado, em uma máquina e rede simuladas (Lighthouse, painel Performance). Bom para depurar e comparar antes e depois de uma mudança
- **Dados de campo (RUM, Real User Monitoring)**: coletados dos navegadores de usuários reais, com celulares lentos, 4G instável, extensões instaladas e gente rolando a página no meio do carregamento. É o que reflete a experiência de verdade

A diferença é natural: o laboratório testa uma situação, o campo mostra milhares delas. O CLS em laboratório, por exemplo, só mede o carregamento inicial, enquanto no campo ele inclui shifts que acontecem durante a rolagem. E o INP nem pode ser medido em laboratório sem interação real. Quando os dois divergem, o dado de campo é o que vale para dizer se a página está boa.

### Ferramentas

- **Lighthouse**: embutido no DevTools do Chrome (aba Lighthouse), roda uma auditoria de laboratório e sugere correções
- **PageSpeed Insights** ([pagespeed.web.dev](https://pagespeed.web.dev)): mostra lado a lado os dados de campo (quando o site tem tráfego suficiente) e o relatório do Lighthouse
- **Painel Performance do DevTools**: grava o carregamento e marca TTFB, FCP e LCP na linha do tempo, além de destacar qual elemento foi o LCP e quais elementos se moveram
- **Chrome UX Report (CrUX)**: base pública com dados de campo de usuários do Chrome, agregados por origem e URL. É a fonte dos dados de campo do PageSpeed Insights e do Search Console

### Coletando dados reais com `web-vitals`

A biblioteca [`web-vitals`](https://github.com/GoogleChrome/web-vitals), mantida pelo time do Chrome, mede as métricas do mesmo jeito que o Chrome mede e deixa você mandar os valores para o seu próprio backend ou ferramenta de analytics:

```bash
npm install web-vitals
```

```js
import { onCLS, onFCP, onINP, onLCP, onTTFB } from "web-vitals";

function enviarMetrica(metrica) {
  const corpo = JSON.stringify({
    nome: metrica.name, // "LCP", "CLS", ...
    valor: metrica.value,
    classificacao: metrica.rating, // "good" | "needs-improvement" | "poor"
    pagina: location.pathname,
  });

  // sendBeacon continua funcionando mesmo se a pessoa fechar a aba
  navigator.sendBeacon("/api/metricas", corpo);
}

onTTFB(enviarMetrica);
onFCP(enviarMetrica);
onLCP(enviarMetrica);
onCLS(enviarMetrica);
onINP(enviarMetrica);
```

Com esses dados guardados, dá para montar painéis e alertas como qualquer outra métrica de produção (ver [Logs, métricas e traces](/labs/web-dev/observabilidade/01-logs-metrics-e-traces/)).

### Percentil 75

Para dizer se uma página "passa" nas Core Web Vitals, a referência é o **percentil 75 (p75)** das visitas: 75% das experiências precisam estar dentro do limite "bom". Média esconde problema, porque meia dúzia de visitas muito rápidas compensa várias lentas. O p75 garante que a grande maioria das pessoas tenha uma boa experiência, sem ser tão sensível a casos extremos quanto um p99 seria.

Na prática: se o p75 do seu LCP é 2,3 s, a página está "boa" nesse quesito, mesmo que algumas visitas tenham passado de 4 s.

## Referências

- [Web Vitals](https://web.dev/articles/vitals?hl=pt-br) - web.dev (Google), português
- [Largest Contentful Paint (LCP)](https://web.dev/articles/lcp?hl=pt-br) - web.dev (Google), português
- [Otimizar a Largest Contentful Paint](https://web.dev/articles/optimize-lcp?hl=pt-br) - web.dev (Google), português
- [Cumulative Layout Shift (CLS)](https://web.dev/articles/cls?hl=pt-br) - web.dev (Google), português
- [First Contentful Paint (FCP)](https://web.dev/articles/fcp?hl=pt-br) e [Time to First Byte (TTFB)](https://web.dev/articles/ttfb?hl=pt-br) - web.dev (Google), português
