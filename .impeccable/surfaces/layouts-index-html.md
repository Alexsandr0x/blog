---
version: 1
slug: "layouts-index-html"
primary_target: "layouts/index.html"
related_targets: []
---

# Surface brief: alexsandro.dev (rebrand Cyberpunk 2077)

Escopo: todo o site (home, portfólio, currículo, posts, palestras, HEA, projetos, contato). Modo Experience na home e no portfólio, Read nas páginas de leitura. Código primeiro, sem comp de imagem. Hugo mantido, layouts próprios sobre o tema Risotto, URLs e conteúdo preservados, pt-br e en.

Referência: estudo "Cyberpunk 2077 — User Interface (Part 2)", de Vladimír Vilimovský (Behance 133185623), lido em 2026-12-29.

## Direction contract

THESIS: O site é uma tela cheia do jogo: a home é o Hub Menu, as listas são o Journal, a leitura é um verbete do Codex. Recusa o blog de dev genérico e também o terminal retro da versão anterior (CRT, scanlines, prompt, serifa).

OWN-WORLD: Azul quase preto #0E0E17 (o "darkest blue" do estudo), laranja #FB932E no papel que o vermelho tem no jogo, ciano #5EF6FF para seleção e dados, vermelho #F75049 só para erro. Rajdhani em tudo que se lê, Orbitron só na marca, JetBrains Mono só em código. Células translúcidas tingidas de laranja, borda de 1px, canto inferior direito chanfrado, aba sólida à esquerda separada da célula por um vão, estados por opacidade.

STORY: O visitante entende em segundos quem é Alex (Tech Lead de Dados, professor por vocação), vê as cinco frentes do site como as entradas de um menu de jogo e abre um conteúdo ou o portfólio.

FIRST VIEWPORT: Barra superior com a marca à esquerda, abas centralizadas com sublinhado ciano na ativa e idioma à direita. Abaixo, à esquerda, o nome em Rajdhani 700 caixa alta até 6rem, a frase e os dois botões; à direita, um painel com as palestras recentes em células de Journal. Fechando a dobra, a fileira do Hub: cinco células (Portfólio, Posts, Palestras, Projetos, HEA) com ícone ciano e contagem real de itens.

FORM: Telas cheias do Cyberpunk 2077 traduzidas para página. seed: none (pinned). Pin: "a inspiracao principal é CyberPunk, pega como referencia esse estudo", "quero mais parecido com o jogo e mais clean (exceto pelas cores que deve manter no laranja" e, nas respostas, "Só Cyberpunk 2077", "Ciano de apoio", "Site inteiro".

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Decisões
- Saem Shippori Mincho, Chakra Petch, monitor CRT, scanlines, prompt de terminal e o HUD animado do hero.
- Movimento: um glitch curto no h1 ao carregar e transições de estado nas células. Tudo para com prefers-reduced-motion.
- Sem kicker, sem numeração decorativa, sem WebGL.
- Assinatura do jogo que fica: opção em foco vira bloco ciano com texto escuro (botões e abas).
