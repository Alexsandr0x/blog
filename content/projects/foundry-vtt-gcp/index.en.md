---
title: "Foundry VTT and control panel on GCP"
translationKey: "foundry-vtt-gcp"
date: 2026-10-21
description: "A tabletop RPG server that starts from a panel with Google login and shuts itself down when nobody is playing."
portfolio:
  ordem: 4
  periodo: "Oct–Dec 2026"
  destaque: false
  serve: "anyone paying for an always-on server they use a few hours a month."
  stack: ["GCP", "Cloud Run", "FastAPI", "Pub/Sub"]
---

**Request.** Foundry VTT, a virtual tabletop for RPGs, needs its own server, but sessions take only a few hours a month. The goal was to pay only for play time.

**What I did.** A FastAPI panel on Cloud Run, with Google login and an allow list, turns the GCP machine on and off. It sends tasks through a Pub/Sub queue, with no permission to change how the machine boots. Every minute the machine checks whether anyone is playing and shuts down after 30 minutes idle. Maps and images live in Cloud Storage, worlds on disk with a daily backup kept for 7 days, and Obsidian notes become in-game pages. Scripts create the network, machine, storage and accounts and can run again without duplicating anything.

The fixed cost is around US$ 11 a month, and the running machine costs about US$ 0.034 an hour. The same panel now also controls other personal services.
