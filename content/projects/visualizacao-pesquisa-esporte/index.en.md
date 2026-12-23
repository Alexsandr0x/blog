---
title: "Data visualization for sports medicine"
translationKey: "visualizacao-pesquisa-esporte"
date: 2021-03-16
apenasAno: true
description: "Charts that helped a researcher compare groups of patients and present the results."
portfolio:
  ordem: 6
  periodo: "Mar 2021"
  destaque: false
  serve: "researchers who have the data but not the charts."
  stack: ["Python", "Plotly", "Jupyter", "Sankey", "Box plot"]
---

**Request.** A sports medicine researcher had patients split into groups, needed to see what set each one apart, and had a presentation the next day. The illustration above uses made-up data.

**What I did.** In Python and Plotly, I built an interactive Sankey diagram of the patients' path through every evaluated trait, bar charts with the count of each result and boxplots of the numeric measures. Jupyter notebooks generate all images at once, one per combination of filters and group, and changing the group or the order of traits requires no code rewrite.
