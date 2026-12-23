---
title: "Personal RAG on GCP"
translationKey: "rag-pessoal"
date: 2026-11-20
description: "Search over books and notes that combines meaning and exact words, and hands sourced passages to AI agents."
portfolio:
  ordem: 3
  periodo: "Nov 2026"
  destaque: true
  serve: "companies that want to query internal documents with AI."
  stack: ["Python", "Firestore", "Vertex AI", "Cloud Run", "MCP"]
---

**Request.** I wanted my AI agents to query my books and remember past decisions, citing the source.

**What I did.** A Python pipeline converts PDF, EPUB, DOCX and HTML to Markdown, splits it into chunks and indexes them in Firestore. Each question goes through vector search (Vertex AI embeddings) and BM25, and the two lists are merged with Reciprocal Rank Fusion. The service runs on Cloud Run and hands the chunks to agents through MCP, with the surrounding context for each one.

A daily job reindexes only what changed. If more than 25% of documents vanish at once, the sync stops without deleting anything. Memory written by agents comes back marked as unverified, and sync and query use separate service accounts. Next step: measure search quality with a fixed set of questions and answers.
