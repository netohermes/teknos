# Teknos

Revista digital sobre Tecnologia e Inteligência Artificial. Projeto final da disciplina de Introdução à Programação Web — FUMEC.

Construído com HTML5, CSS3 e JavaScript puro (vanilla). Sem frameworks, sem bundlers, sem build step.

## Como rodar

Basta abrir o arquivo `index.html` no navegador.

```
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Ou, dentro do VS Code, clicar com o botão direito em `index.html` e escolher "Open with Live Server" (recomendado para testar o scroll suave e o hot-reload durante o desenvolvimento).

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Home — hero + últimas notícias |
| `pages/pagina01.html` | Comparativo (IAs + Big Techs) |
| `pages/pagina02.html` | Notícias com busca e filtros dinâmicos |
| `pages/pagina03.html` | Inscrição na newsletter (com validação) |
| `pages/pagina04.html` | Mapas interativos do ecossistema tech |
| `pages/pagina05.html` | Landing de assinatura premium |
| `pages/pagina06.html` | Calculadora de custo de APIs de IA |
| `pages/pagina07.html` | Equipe |

## Estrutura

```
teknos/
├── index.html
├── README.md
├── css/
│   └── estilo.css           # folha de estilos global
├── js/
│   ├── script.js            # interações globais (menu hamburguer)
│   ├── pagina02.js          # filtros + busca de notícias
│   ├── pagina03.js          # validação do formulário
│   ├── pagina04.js          # mapas interativos
│   ├── pagina05.js          # FAQ accordion
│   └── pagina06.js          # cálculos da calculadora
├── document/
│   └── leiame.txt           # ficha do projeto
├── images/                  # assets visuais
└── pages/
    └── pagina01–07.html
```

## Stack

- **HTML5** semântico
- **CSS3** — Grid, Flexbox, custom properties, animações, media queries, `color-mix()`
- **JavaScript** vanilla (sem dependências)
- **Google Fonts** — Inter (corpo) e Space Grotesk (títulos)
- **SVG inline** para todos os ícones

## Equipe

- **Israel Caputo** — Tech Lead / Desenvolvedor Full-Stack
- **Arthur Peterson** — Desenvolvedor Front-End
- **Gabriel Lima** — Designer Gráfico / UI Designer
- **Hermes Silva** — Redator de Conteúdo / Copywriter
