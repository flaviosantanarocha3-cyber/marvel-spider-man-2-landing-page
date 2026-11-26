# Landing Page Spider-Man 2

Landing page temática inspirada em **Marvel's Spider-Man 2** para PS5, com destaque para Peter Parker, Miles Morales e Venom, navegação por seções, carrossel interativo de gameplays e animações durante a rolagem.

![alt text](image.png)

## Demonstração

- **Site online:** [https://flaviosantanarocha3-cyber.github.io/marvel-spider-man-2-landing-page/](https://flaviosantanarocha3-cyber.github.io/marvel-spider-man-2-landing-page/)

## Prévia do projeto

![Captura de tela da Landing Page Spider-Man 2](./assets/preview.png)

## Tecnologias e bibliotecas utilizadas

- **HTML5** (estrutura semântica, meta tags SEO e Open Graph)
- **CSS3** (folhas de estilo separadas por seção e responsividade em `css/`)
- **JavaScript (ES6+)** (`script.js` para inicialização do carrossel e das animações de rolagem)
- **Swiper.js (`11`)** (carrossel responsivo de vídeos de gameplay com autoplay, paginação, setas e breakpoints)
- **AOS — Animate On Scroll (`2.3.1`)** (efeitos de transição nos elementos conforme a rolagem da página)
- **Google Fonts** (`Orbitron` e `Roboto`)

## Seções e funcionalidades

- **Cabeçalho (`<header>`):** logo do jogo e navegação rápida para as seções `Início`, `História` e `Vídeos`.
- **Hero (`#inicio`):** apresentação para PS5, logo da Marvel, chamada principal e botão com link para o trailer oficial no YouTube.
- **História (`#historia`):** sinopse da jornada de Peter Parker e Miles Morales em Nova York acompanhada de imagem ilustrativa.
- **Galeria de vídeos (`#videos`):** carrossel com cards de gameplays (`gameplay 1` a `gameplay 4`) abrindo os vídeos no YouTube em nova aba.
- **Destaque do vilão (`.s-vilao`):** seção dedicada à chegada de Venom e do simbionte com indicador de rolagem.
- **Rodapé (`<footer>`):** marca, créditos e links de navegação para as seções.

## Estrutura de pastas

```text
├── index.html
├── script.js
└── css/
    ├── geral.css
    ├── header.css
    ├── hero.css
    ├── section.css
    ├── footer.css
    └── responsive.css