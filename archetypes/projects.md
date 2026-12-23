---
title: "{{ replace .Name "-" " " | title }}"
translationKey: "{{ .File.ContentBaseName }}"
date: {{ .Date }}
description: "O que é, em uma frase."
draft: true
portfolio:
  ordem: 10          # posição na página de portfólio (menor vem antes)
  periodo: "{{ dateFormat "2006" .Date }}"    # texto da data no card, ex.: "abr–jul 2021"
  destaque: false    # true = card grande; capa.svg na mesma pasta vira a imagem
  serve: "que tipo de cliente ou problema."
  stack: ["Python"]
---

Qual era o problema, em um parágrafo.

## Como funciona

## Decisões que importam em produção

## Próximo passo
