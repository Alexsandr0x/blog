---
title: "Foundry VTT e painel de controle na GCP"
translationKey: "foundry-vtt-gcp"
date: 2026-10-21
description: "Servidor de RPG de mesa que liga por um painel com login Google e se desliga sozinho quando ninguém está jogando."
portfolio:
  ordem: 4
  periodo: "out–dez 2026"
  destaque: false
  serve: "quem paga por servidor ligado o mês todo e usa poucas horas."
  stack: ["GCP", "Cloud Run", "FastAPI", "Pub/Sub"]
---

**Pedido.** O Foundry VTT, uma mesa virtual de RPG, precisa de servidor próprio, mas as sessões ocupam poucas horas do mês. A ideia era pagar só pelo tempo de jogo.

**Execução.** Um painel em FastAPI no Cloud Run, com login Google e lista de pessoas autorizadas, liga e desliga a máquina na GCP. Ele pede as tarefas por uma fila Pub/Sub, sem permissão para alterar como a máquina inicia. A cada minuto a máquina verifica se há alguém jogando e se desliga após 30 minutos sem uso. Mapas e imagens ficam no Cloud Storage, os mundos em disco com cópia diária guardada por 7 dias, e as anotações do Obsidian viram páginas dentro do jogo. Scripts criam rede, máquina, armazenamento e contas e podem rodar de novo sem duplicar nada.

O gasto fixo fica perto de US$ 11 por mês, e a máquina ligada custa cerca de US$ 0,034 por hora. O mesmo painel hoje também controla outros serviços pessoais.
