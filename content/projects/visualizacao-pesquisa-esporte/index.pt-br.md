---
title: "Visualização de dados para medicina do esporte"
translationKey: "visualizacao-pesquisa-esporte"
date: 2021-03-16
apenasAno: true
description: "Gráficos para um pesquisador comparar grupos de pacientes e apresentar os resultados."
portfolio:
  ordem: 6
  periodo: "mar 2021"
  destaque: false
  serve: "pesquisadores com os dados prontos e sem os gráficos."
  stack: ["Python", "Plotly", "Jupyter", "Sankey", "Boxplot"]
---

**Pedido.** Um pesquisador de medicina do esporte tinha os pacientes separados em grupos, precisava ver o que diferenciava cada um e tinha uma apresentação no dia seguinte. A ilustração acima usa dados inventados.

**Execução.** Em Python e Plotly, fiz um diagrama de Sankey interativo com o caminho dos pacientes por todas as características avaliadas, gráficos de barras com a contagem de cada resultado e boxplots das medidas numéricas. Notebooks Jupyter geram todas as imagens de uma vez, uma por combinação de filtros e grupo, e trocar o grupo ou a ordem das características não exige reescrever código.
