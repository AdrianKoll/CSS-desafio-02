# Chatterbox — Desafio de Responsividade (DIO)

Landing page de uma plataforma fictícia de comunidades (texto, voz e vídeo), criada em **HTML e CSS puros** para o Desafio de Responsividade da DIO.

Protótipo de referência do desafio: [Figma — Desafio de Responsividade](https://www.figma.com/file/NRBYrG5d4DSzObv7dpTqoM/Desafio-Responsividade---DIO)

> Identidade visual própria (nome, cores, ícones e mockup): o projeto segue a ideia do desafio, mas não copia marca, logo ou mascote de nenhum produto existente.

## Responsividade

Abordagem **mobile-first**: o CSS base é o celular, e `min-width` amplia o layout.

| Breakpoint | O que muda |
|---|---|
| Base (celular) | Menu hambúrguer, tudo em coluna única, botões em largura total |
| ≥ 768px (tablet) | Botões lado a lado, tiles em 2 colunas, rodapé em 3 colunas |
| ≥ 1024px (desktop) | Menu horizontal, hero em 2 colunas, features alternadas, tiles em 4 colunas |

## Conceitos aplicados

Mobile-first · media queries · Flexbox · CSS Grid · `clamp()` para tipografia fluida · variáveis CSS · menu hambúrguer sem JavaScript (checkbox hack) · transições · `prefers-reduced-motion` · HTML semântico e acessibilidade (skip link, `:focus-visible`, `aria-label`)

## Como rodar

Abra o `index.html` no navegador e redimensione a janela (ou use o modo responsivo do DevTools, `F12`) para ver os breakpoints.

## Publicar no GitHub Pages

1. Crie o repositório e envie os arquivos
2. Em **Settings → Pages**, selecione a branch `main` e a pasta raiz

## Ideias de evolução

- Modo claro/escuro com `prefers-color-scheme`
- Seção de depoimentos e FAQ com `<details>`
- Imagens reais com `<picture>` e `srcset`

## Autor

Adrian · [github.com/AdrianKoll](https://github.com/AdrianKoll)
