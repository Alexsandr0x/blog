---
name: alexsandro.dev
description: Interface do Cyberpunk 2077 em laranja e ciano sobre azul quase preto, com texto claro e didático.
colors:
  base: "#0e0e17"
  base-deep: "#08080e"
  surface: "#17141a"
  text: "#ebe7e0"
  muted: "#a69b90"
  orange: "#fb932e"
  orange-ink: "#160c02"
  cyan: "#5ef6ff"
  cyan-ink: "#04181b"
  alert-red: "#f75049"
  gold: "#f0b537"
typography:
  display:
    fontFamily: "Rajdhani, Chakra Petch, system-ui, sans-serif"
    fontSize: "6rem"
    fontWeight: 700
    lineHeight: 0.86
    letterSpacing: "0.01em"
  headline:
    fontFamily: "Rajdhani, Chakra Petch, system-ui, sans-serif"
    fontSize: "1.75rem"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "0.02em"
  title:
    fontFamily: "Rajdhani, Chakra Petch, system-ui, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0em"
  body:
    fontFamily: "Rajdhani, Chakra Petch, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 500
    lineHeight: 1.55
    letterSpacing: "0em"
  ui:
    fontFamily: "Rajdhani, Chakra Petch, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: "0em"
  label:
    fontFamily: "Rajdhani, Chakra Petch, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "0.12em"
  brand:
    fontFamily: "Orbitron, Rajdhani, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.1em"
  code:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0em"
rounded:
  none: "0px"
  chamfer: "14px"
spacing:
  xs: "0.5rem"
  sm: "0.75rem"
  md: "1.25rem"
  lg: "1.5rem"
  xl: "3rem"
components:
  button-primary:
    backgroundColor: "{colors.orange}"
    textColor: "{colors.orange-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.55rem 1.5rem 0.5rem 1.25rem"
    height: "2.75rem"
  button-primary-hover:
    backgroundColor: "{colors.cyan}"
    textColor: "{colors.cyan-ink}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.orange}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.55rem 1.5rem 0.5rem 1.25rem"
  panel:
    backgroundColor: "transparent"
    textColor: "{colors.text}"
    rounded: "{rounded.chamfer}"
    padding: "1.25rem 1.375rem 1.375rem"
  tag:
    backgroundColor: "transparent"
    textColor: "{colors.cyan}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.12rem 0.55rem 0.06rem"
---

# Design System: alexsandro.dev

## Referências visuais

O visual segue o estudo "Cyberpunk 2077 — User Interface (Part 2)", de Vladimír Vilimovský (Behance 133185623). Notas do estudo, capturas de todas as páginas e uma cópia do CSS ficam no Cloud Storage; o índice está em [docs/design-assets.md](docs/design-assets.md). Os moodboards listados lá são do visual anterior ("terminal de garagem"), substituído em 2026-12-29.

## Overview

**Direção visual: tela cheia do jogo**

O site imita as telas cheias do Cyberpunk 2077. A home é o Hub Menu, as listas são o Journal e a página de leitura é um verbete do Codex. O que o jogo faz em vermelho, o site faz em laranja. O texto continua simples: a estética não vale como desculpa para texto obscuro.

O mundo é só escuro, pensado para uma tela à noite. A densidade é média e a mesma em todas as páginas; leitura e vitrine usam os mesmos blocos.

**Key Characteristics:**
- Azul quase preto com um clarão laranja que desce do topo e uma malha fina de pontos.
- Uma fonte para tudo que se lê; caixa alta em estrutura, caixa normal em conteúdo.
- Células translúcidas com canto inferior direito chanfrado e, nas listas, aba sólida à esquerda.
- Em foco, a ação vira bloco ciano com texto escuro.

## Colors

Paleta tirada do estudo: o azul mais escuro, o ciano e o vermelho da paleta principal do jogo, e o laranja da secundária.

### Primary
- **Laranja** (#fb932e): títulos de seção (h2), abas das células, botão principal, links, marcador de lista. Contraste 8,5:1 sobre a base.

### Secondary
- **Ciano** (#5ef6ff): datas, tags, foco de teclado, hover, aba ativa do menu, seleção de texto. Contraste 15:1.

### Tertiary
- **Vermelho de Alerta** (#f75049): só erro e rascunho.
- **Ouro** (#f0b537): só números no realce de código.

### Neutral
- **Base** (#0e0e17): fundo de toda página.
- **Base Funda** (#08080e): blocos de código, campos de formulário, capas.
- **Superfície** (#17141a): preenchimento opaco de nós de diagrama.
- **Texto** (#ebe7e0): texto corrido (15:1).
- **Metadado** (#a69b90): descrições e rótulos secundários, cinza puxado para o laranja (6,9:1).
- **Tinta sobre Laranja** (#160c02) e **Tinta sobre Ciano** (#04181b): texto sobre os dois acentos.

### Translúcidos
Derivados do laranja e do ciano, definidos em `:root`:
- `--fill` laranja a 7% (célula em repouso), `--fill-2` a 15% (hover e faixa de título).
- `--line` laranja a 30% (borda de 1px), `--line-soft` a 15% (divisória interna).
- `--cyan-line` ciano a 35% (borda de tag e de código inline).
- No fundo: clarão a 16% e pontos a 10%.

### Named Rules
**The Three Signals Rule.** Laranja guia, ciano seleciona, vermelho avisa. Verde, roxo e magenta estão fora.

**The Opacity Is State Rule.** Estado se mostra por opacidade da mesma cor (7% em repouso, 15% em hover), nunca por cor nova.

**The Cyan Block Rule.** Botão, alternador e célula do Hub em hover ou foco ganham fundo ciano cheio com texto escuro. É a opção selecionada dos diálogos do jogo. Não substituir por brilho ou sombra.

## Typography

**Texto e interface:** Rajdhani 500, 600 e 700
**Marca:** Orbitron 600
**Código:** JetBrains Mono

**Character:** Rajdhani é a fonte principal do jogo: estreita, técnica e legível. Orbitron, a complementar do jogo, aparece só na marca do cabeçalho. Fontes hospedadas no próprio site (subconjunto latino, OFL).

### Hierarchy
- **Display** (700, clamp(3.25rem, 10vw, 6rem), 0.86, caixa alta): nome na home. O h1 de página usa clamp(2.25rem, 5.5vw, 3.5rem) com linha 1.
- **Headline** (700, 1.75rem, 1.15, caixa alta): h2 de leitura, em laranja.
- **Title** (600, 1.375rem, 1.2): título de item de lista; 1.1875rem na célula compacta. O h3 usa 1.4375rem em 700.
- **Body** (500, 1.25rem, 1.55): texto corrido, coluna de 56rem.
- **UI** (500, 1.125rem, 1.5): texto de interface e descrições.
- **Label** (700, 0.9375rem a 1rem, 0.09 a 0.12em, caixa alta): menu, botões, títulos de painel. Tags e datas pequenas descem a 0.8125rem.
- **Code** (400, 0.875rem, 1.6): blocos de código.

### Named Rules
**The One Voice Rule.** Rajdhani em tudo que se lê. Orbitron só na marca. Mono só em código, nunca como enfeite técnico.

**The Case Rule.** Caixa alta em estrutura (h1, h2, menu, rótulos, botões, tags). Título de item de lista e texto corrido ficam em caixa normal.

**The Small X-Height Rule.** Rajdhani é baixa: texto corrido em 1.25rem e nada abaixo de 0.8125rem.

**The No Kicker Rule.** Nenhum rótulo pequeno acima de um título e nenhuma numeração decorativa.

## Layout

Página de 76rem com margem fluida (1 a 2,5rem). A home usa grade de 12 colunas: nome e ações em 7, palestras recentes em 5, a fileira do Hub na largura toda e, abaixo, posts, HEA e lateral em 5, 4 e 3. Sem posts publicados, a coluna some e HEA e lateral ficam em 8 e 4. Leitura em coluna única de 68ch. Listas em células empilhadas com 0,5rem de vão, data à direita.

Quebras: 72rem (o menu desce para uma segunda linha), 68rem (home em duas colunas, Hub em três células por linha), 52rem (uma coluna, Hub em duas, data acima do título).

## Elevation & Depth

Sem sombras. A profundidade vem de camadas translúcidas sobre o fundo e de linhas de 1px. Não há brilho de texto nem halo.

## Shapes

Ângulos retos, sem arredondamento. A assinatura é o **canto inferior direito chanfrado**: 14px no painel, 12px na célula, 10px no botão, 9px na célula compacta, 22px na foto. Onde há borda, a diagonal é desenhada à parte em 1px, porque o `clip-path` corta a borda.

A célula de lista tem três partes, como no jogo: aba sólida de 6px, vão de 4px e célula. A aba é um `::before` e a célula um `::after`; não é `border-left`.

## Components

### Barra superior
Marca à esquerda em Orbitron, abas no centro, idioma à direita em caixinhas com borda. A aba ativa (`aria-current="page"`) fica em texto claro com sublinhado ciano de 2px que cresce da esquerda.

### Buttons
- **Primary:** fundo laranja, texto #160c02, label em caixa alta, canto chanfrado de 10px, altura mínima de 2.75rem.
- **Ghost:** célula translúcida (`--fill-2`) com borda interna de 1px e texto laranja.
- **Hover / Focus:** os dois viram bloco ciano com texto #04181b. Pressionado: branco.

### Panel
Preenchimento `--fill`, borda de 1px `--line`, chanfro de 14px com diagonal desenhada. O título é uma faixa colada no topo, em `--fill-2`, com label laranja. Variante `--hot`: borda laranja cheia.

### Célula de lista
Aba laranja a 45% que vai a 100% em hover; célula de `--fill` a `--fill-2`. Título em 600, descrição em metadado, data em ciano à direita.

### Célula do Hub
Mesma anatomia, com ícone ciano de traço único (1.5, caixa de 24, pontas quadradas), nome em caixa alta e contagem de itens. Em hover ou foco a célula inteira vira bloco ciano.

### Tag
Borda ciano a 35%, texto ciano em caixa alta. Com link, o hover preenche de ciano. Variante laranja para Slides e Gravação.

### Leitura
Cabeçalho com h1, data e tags, e linha embaixo. Citação é uma célula translúcida com borda, sem barra lateral. Código inline em caixa funda com borda ciano.

### Formulário
Campos em base funda com borda laranja a 30%; foco troca para ciano. Erro pinta a borda de vermelho e mostra a mensagem abaixo do campo.

## Motion

Um glitch de 0,6 s no h1 ao carregar (ciano e vermelho deslocados) e transições de 0,2 s nas células, com `cubic-bezier(0.16, 1, 0.3, 1)`. O sublinhado do menu leva 0,3 s. Tudo desliga com `prefers-reduced-motion`.

## Do's and Don'ts

### Do:
- **Do** usar as variáveis de `:root`; cor nova fora da paleta precisa de motivo.
- **Do** desenhar a diagonal de 1px em todo chanfro com borda.
- **Do** manter 4,5:1 de contraste mínimo em texto sobre #0e0e17.
- **Do** respeitar `prefers-reduced-motion` em todo efeito.

### Don't:
- **Don't** trazer de volta monitor CRT, scanlines, prompt de terminal, cursor piscando, HUD animado ou serifa.
- **Don't** usar kanji, listras de perigo, verde, roxo, magenta ou neon com vidro.
- **Don't** usar `border-left` colorido no lugar da aba, nem sombra ou brilho no lugar do bloco ciano.
- **Don't** exigir clique para mostrar conteúdo, nem WebGL ou bibliotecas externas.
