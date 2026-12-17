# RAG document Q&A

* **Status:** In Progress
* **Workflow Files:** [indexing-workflow.json](./indexing-workflow.json) · [query-workflow.json](./query-workflow.json)

## Overview
Two-pipeline Retrieval-Augmented Generation (RAG) prototype designed to chunk local PDFs into vector embeddings stored in **Pinecone** and answer webhook questions grounded in retrieved document context.

## Workflow Architecture
* **Indexing Pipeline:** `Manual / Folder Trigger` → `Read Binary File` & `Read PDF` → `Recursive Character Text Splitter` (chunk `1000`, overlap `200`) → `Embeddings Ollama` (`all-minilm`) → `Pinecone Vector Store` (`Insert`)
* **Query Pipeline:** `Webhook (POST)` → `AI Agent` (Groq + `Pinecone Vector Store` tool) → `Respond to Webhook`

## Key Nodes & Stack
Read Binary File, Read PDF, Recursive Character Text Splitter, Embeddings Ollama (`all-minilm`), Pinecone Vector Store, AI Agent (Groq), Webhook, Respond to Webhook.

## Remaining Steps
* `[Edit as needed]` Complete Docker volume mounting for local PDF access and verify Ollama (`all-minilm`) connectivity.
* Configure Pinecone index credentials and test both indexing and live query webhook responses.

![RAG document Q&A canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
