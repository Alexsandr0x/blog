---
title: "Um agente que resolve regras de Magic, parte 1"
translationKey: "agente-regras-magic-parte-1"
date: 2026-12-29
draft: false
largo: true
---

## Você já jogou Magic: The Gathering?

Se você já jogou, sabe o quão comum é uma mesa de Commander de sexta à noite parar pra debater regras super complexas.

Pra quem não conhece: é o trading card game mais antigo ainda em funcionamento, com mais de 30 mil cartas únicas e regras tão complexas que já provaram que o sistema é [Turing completo](https://arxiv.org/abs/1904.09828).

Eu jogo há 16 anos e sempre tive dificuldade de resolver esses impasses na mesa.

Recentemente, tenho visto muita gente usar agentes pra identificar regras, principalmente na área jurídica. Como eu estava estudando pra certificação [Professional Agentic Architect](https://cloud.google.com/learn/certification/agentic-architect), do Google Cloud, pensei em juntar os dois universos: um agente que tira dúvidas de Magic e entende em qual fonte dá pra confiar mais.

Este texto é a parte 1 de provavelmente uma longa jornada...

## A meta: toda resposta vem com a regra original

Numa partida de Magic, só encontrar uma resposta no Reddit não basta: ela precisa estar embasada. O mesmo vale para o raciocínio do agente. Um post de blog ou o texto da própria carta ajudam no caminho, só que a resposta tem que terminar na regra oficial mais relevante pra aquela dúvida, e esse último passo tem se mostrado o maior desafio de todos.

Uma resposta certa, mas dada de memória e sem apontar a regra, deixa a mesa na mesma discussão, então pra minha meta ela conta como falha.

Também acontece de a conclusão estar certa e a regra não ser a melhor. Num dos testes, perguntei o que o terreno Gaea's Cradle gera com Blood Moon em campo, e o agente acertou: uma mana vermelha. Só que ele citou a 305.6, que fala da habilidade de mana dos tipos básicos. A que resolve a dúvida é a 305.7, porque ela explica por que o terreno perde a própria habilidade.

### Sobre as malditas camadas

E tem vez que o agente erra a própria conta. Antes de ler a resposta, tente você:

{{< mtg-peca nome="camadas" legenda="Jogo das camadas: dê o palpite e ligue ou desligue as cartas" alt="Jogo interativo: quanto fica o Grizzly Bears depois de Brute Strength, Turn to Frog e Twisted Image?" >}}

Perguntei ao meu agente quanto fica um Grizzly Bears, uma criatura 2/2, depois de Brute Strength, Turn to Frog e Twisted Image. Ele respondeu 2/5, e o certo é 2/4.

A conta depende da ordem em que as regras aplicam os efeitos, as famosas camadas:

1. Turn to Frog transforma a criatura em 1/1.
2. Brute Strength soma +3/+1, e ela vira 4/2.
3. Twisted Image inverte os dois valores, e ela termina 2/4.

{{< figure src="layers-brute-frog-twisted.gif" alt="Passo a passo do assistente com Grizzly Bears, Brute Strength, Turn to Frog e Twisted Image" caption="A mesma jogada no assistente, só que com um marcador +1/+1 no urso. Por isso aqui ele termina 3/5, e não 2/4." >}}

O modelo de linguagem escreve uma explicação convincente pra qualquer um dos dois resultados. Por isso, o trabalho foi cercar ele de fonte oficial e de medição, com um motor de regras pra conferir a jogada.

## Como funciona

É um agente no [Vertex AI](https://cloud.google.com/vertex-ai), com o [Gemini 3.5 Flash-Lite](https://deepmind.google/models/gemini/), e três serviços no [Cloud Run](https://cloud.google.com/run). A busca encontra as regras candidatas pra pergunta. O banco guarda 3.183 regras vigentes, com histórico, e 37 mil cartas do [Scryfall](https://scryfall.com), tudo ligado num grafo. E o simulador roda a jogada no [XMage](https://github.com/magefree/mage), um motor de Magic de código aberto.

{{< mtg-peca nome="arquitetura" legenda="Arquitetura: o agente e os três serviços" alt="Diagrama: você pergunta ao agente, que busca a regra na base e só roda o simulador com o seu aceite." >}}

O agente responde em português, e tudo escala a zero, então não pago computação quando ninguém pergunta.

Pra alguns exemplos, ele também mostra o campo de batalha passo a passo:

{{< figure src="stack-giant-growth-bolt.gif" alt="Passo a passo do assistente com Giant Growth em resposta a Lightning Bolt" caption="Giant Growth em resposta a Lightning Bolt: o que entrou por último na pilha resolve primeiro, e o urso sobrevive." >}}

### Por que o SurrealDB

Pra tirar uma dúvida de regra, eu precisava de busca por palavra, que acha o termo exato, e de busca por significado, com vetores, pra quando a pergunta usa outras palavras. Precisava também de um grafo ligando cartas, palavras-chave, termos e regras, e do histórico, pra saber qual versão da regra vale e desde quando. O SurrealDB atende tudo isso num banco só.

Tentei o [SurrealDB](https://surrealdb.com) no plano gratuito, o [Earth](https://surrealdb.com/docs/operate/instances/earth), mas ele estava temporariamente inativo naquela data, então segui com a versão self-hosted, de código disponível, e subi na minha GCP.

## Achar a regra certa foi o trabalho de verdade

Pergunta em português acha mal regra em inglês. Na primeira medição, a regra certa só aparecia entre os cinco primeiros resultados em 25% das perguntas, e pra melhorar isso fiz cinco mudanças, uma em cima da outra:

1. Comecei traduzindo a pergunta, porque as regras estão em inglês. Só que traduzir termo de jogo é traiçoeiro: às vezes, deathtouch aparecia como "toque mortal", quando o termo oficial em português é "toque mortífero". Nome de carta é pior, ainda mais quando é igual ao de uma regra. Lampejo (Flash), por exemplo, é habilidade e também é carta. Por isso, passei a esconder os nomes das cartas antes de traduzir.
2. Depois corrigi o pipeline, que via cartas onde não havia. O verbo "anular" virava a carta Annul, e a tradução ainda inventava marcadores de carta que não existiam.
3. Troquei o modelo de embedding, que compara o significado da pergunta com o de cada regra, por um maior.
4. Adicionei um reranqueador: um modelo de linguagem lê as 30 melhores candidatas e põe as mais relevantes na frente.
5. Por último veio o HyDE, que é imaginar a regra. O modelo escreve um parágrafo como se fosse a regra, e a busca procura textos parecidos com ele, o que traz regras que nem apareciam entre as candidatas.

Um exemplo do HyDE com uma carta real, Doubling Season:

| Etapa | Texto |
| --- | --- |
| Carta (trecho) | If an effect would put one or more counters on a permanent you control, it puts twice that many of those counters on that permanent instead. |
| Pergunta | Com Doubling Season, com quanta lealdade entra um planeswalker de lealdade inicial 3? |
| Pergunta traduzida, com a carta escondida | With ⟦C1⟧, with how much loyalty does a planeswalker with an initial loyalty of 3 enter? |
| Regra imaginada (trecho) | When a planeswalker enters the battlefield, it has a number of loyalty counters on it equal to its printed initial loyalty. |
| Regra oficial, 306.5b (trecho) | This permanent enters with a number of loyalty counters on it equal to its printed loyalty number. |

A pergunta não menciona marcadores, mas a regra imaginada fala em "loyalty counters", como a oficial, e é essa semelhança que a busca aproveita.

{{< mtg-peca nome="recall" legenda="140 perguntas de desenvolvimento, 23/12/2026" alt="Gráfico: regra certa entre os 5 primeiros resultados. Ponto de partida 25%, tradução 35%, pipeline 46%, embedding maior 54%, reranqueador 61%, HyDE 69%. Meta: 80%." >}}

As três últimas etapas ainda estão no laboratório: eu medi, mas a produção continua rodando um modelo menor, sem elas. Nas 60 perguntas reservadas, o mesmo caminho foi de 18% para 68%.

Também testei ideias que pareciam boas e ficaram de fora porque não deram ganho, como usar o grafo de palavras-chave e acrescentar o contexto da carta na busca.

## O que só a medição achou

Montei um conjunto de 200 perguntas, 140 pra desenvolver e 60 reservadas, e ele mostrou defeitos que eu não teria visto lendo respostas soltas. O modelo mandava um número como texto, e isso derrubava 40% das buscas. Colocar o exemplo do motor dentro da resposta custava 27 pontos na nota. Até "changeling" dava problema, porque era traduzido como "mutante", que em Magic é outro tipo de criatura.

## O motor confere, mas também erra

O simulador é o [XMage](https://github.com/magefree/mage), um projeto open source em que as regras do Magic estão no código: o programa sabe o que cada carta faz e aplica os efeitos sozinho.

A comunidade já implementou mais de 32 mil cartas e ainda tem cerca de 1.500 issues abertas: transformar essas regras em código é difícil até para quem faz isso há anos.

O modelo nunca roda o simulador sozinho. Ele propõe a jogada e, se você aceitar, o servidor roda só aquele cenário, uma única vez.

Só que o motor também erra. Dos 14 casos de camadas que simulei, 3 divergem da regra oficial, todos com a carta Humility. Por isso a regra vence o motor, e a simulação entra só como ilustração.

São as malditas camadas de novo. Humility tira as habilidades de todas as criaturas e deixa todas 1/1. Se Opalescence, que transforma encantamentos em criaturas, já está em campo, a própria Humility vira criatura.

Pela regra 613.6, ela deveria ser 1/1, mesmo perdendo a própria habilidade. O XMage responde 4/4, e o problema está [registrado no projeto desde 2023](https://github.com/magefree/mage/issues/11400).

E mesmo quando o motor acerta, o agente pode contar errado. No caso do Grizzly Bears, o motor devolveu a criatura sem habilidades, e ainda assim o agente escreveu que ela mantinha o atropelar. Aprendi que, além de dar a ferramenta certa, preciso conferir se ele relata o que ela respondeu.

Dá pra refazer esse teste aqui, um passo de cada vez:

{{< mtg-peca nome="caminho" legenda="Reconstituição do teste de 29/12/2026, passo a passo" alt="Simulação interativa do caminho de uma pergunta dentro do agente." >}}

## Onde estou hoje

Meço a distância até a meta com quatro perguntas:

- A resposta cita a regra esperada? Hoje: 56% das 200 perguntas. Meta: 80%.
- Quando cita, a explicação está certa? Hoje: 82%. Meta: 70%.
- Alguma regra foi inventada? Limite: 2%.
- Alguma simulação rodou sem aceite? Limite: zero.

Acertar sem fonte conta como falha. Foi o caso de um gatilho esquecido em torneio: o agente acertou, mas citou as regras de memória, porque elas ainda não estão na base.

Os 82% sozinhos enganam, porque as outras respostas não foram julgadas. Contando todas como erradas, o piso é 46%. O avaliador também é um modelo, e eu ainda não calibrei ele com julgamento humano: esse vai ser o próximo passo.

{{< mtg-peca nome="mapa200" legenda="Rodada v10, 24/12/2026 · 200 perguntas" alt="200 perguntas: 92 citaram a regra e explicaram certo, 20 citaram e explicaram errado, 58 citaram outra regra e 30 não citaram regra." >}}

Duas coisas já funcionam como eu queria: nenhuma regra inventada e nenhuma simulação sem aceite.

Pela minha estimativa, cada pergunta custa cerca de três centavos de real, e quinze quando tem simulação.

Comparei também com outros juízes de IA, em 8 perguntas. Um deles acertou as 7 que respondeu. O meu acertou 5 das 8 em português. A amostra é pequena e anterior a várias correções, mas eu perdi.

Uma das que errei foi Blood Moon com Urborg: o agente disse que as Planícies viravam Pântanos, e não viram.

{{< figure src="blood-moon-urborg.gif" alt="Passo a passo do assistente com Blood Moon e Urborg, Tomb of Yawgmoth" caption="Blood Moon transforma Urborg em Montanha, e ela perde a habilidade antes de dar o tipo Pântano aos outros terrenos." >}}

## O que vem agora

Esse texto nasce incompleto de propósito, porque vai ser um processo de aprendizado contínuo de meses e eu quero mostrar o caminho. Os próximos passos:

- Levar pra produção o que já funcionou no laboratório e subir a citação da regra certa de 56% para 80%.
- Ensinar o agente a montar os cenários de camadas, que hoje ele acerta em 7 de 14.
- Incluir as regras de torneio.
- Calibrar o avaliador com julgamento humano.

Se você joga e tem uma pergunta de regra cabeluda, manda, que ela vai pro conjunto de teste.

Imagens das cartas: [Scryfall](https://scryfall.com).
