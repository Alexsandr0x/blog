---
title: "Distribuição automática de leads na AWS"
translationKey: "distribuicao-de-leads"
date: 2021-04-03
apenasAno: true
description: "Cada contato que chega pelo site é encaminhado sozinho, segundo as regras do time comercial."
portfolio:
  ordem: 5
  periodo: "abr–jul 2021"
  destaque: false
  serve: "times de vendas que ainda repartem contatos à mão."
  stack: ["Python", "AWS Lambda", "DynamoDB", "CloudWatch", "Webhooks", "OAuth 2.0"]
---

**Pedido.** Um time comercial recebia contatos pelos formulários do site e precisava que cada um chegasse à pessoa certa sem repartir a lista à mão. Entrei para mudar as regras de distribuição de uma automação já existente e fiquei no suporte.

**Execução.** O CRM avisa a AWS por webhook a cada novo contato. Uma função Lambda em Python aplica as regras (como o estado de origem) e devolve o contato ao CRM pela API, já como oportunidade. O DynamoDB guarda o token OAuth 2.0 do CRM, renovado por outra função, e alarmes do CloudWatch avisam quando algo falha.

Mudei as regras com o sistema no ar, depois de fazer backup de tudo. Quando os contatos pararam de virar oportunidade, os logs mostraram a causa: o token tinha expirado. Gerei uma nova autorização com o cliente, em chamada, para a equipe entender o problema.
