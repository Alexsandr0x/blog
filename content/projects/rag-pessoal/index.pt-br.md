---
title: "RAG pessoal na GCP"
translationKey: "rag-pessoal"
date: 2026-11-20
description: "Busca em livros e anotações que combina significado e palavra exata, e entrega os trechos com a fonte para agentes de IA."
portfolio:
  ordem: 3
  periodo: "nov 2026"
  destaque: true
  serve: "empresas que querem consultar documentos internos com IA."
  stack: ["Python", "Firestore", "Vertex AI", "Cloud Run", "MCP"]
---

**Pedido.** Eu queria que meus agentes de IA consultassem meus livros e lembrassem de decisões antigas, citando a fonte.

**Execução.** Um pipeline em Python converte PDF, EPUB, DOCX e HTML em Markdown, divide em trechos e indexa no Firestore. A pergunta passa por busca vetorial (embeddings do Vertex AI) e por BM25, e as duas listas são combinadas com Reciprocal Rank Fusion. O serviço roda no Cloud Run e entrega os trechos aos agentes por MCP, com o contexto ao redor de cada um.

Um job diário reindexa só o que mudou. Se mais de 25% dos documentos sumirem de uma vez, a sincronização para sem apagar nada. A memória gravada por agentes volta marcada como não verificada, e sincronização e consulta usam contas de serviço separadas. O diagrama está no HEA [Meu primeiro RAG :D]({{< ref "/hea/sistemas/meu-primeiro-rag/index.md" >}}). Próximo passo: medir a qualidade da busca com perguntas e respostas fixas.
