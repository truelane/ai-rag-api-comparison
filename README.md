# AI RAG API: Vector DB + LLM Orchestration Patterns

Compare 6 RAG patterns across 8 vector DBs and 12 LLMs.

## What is RAG API

Retrieval-augmented generation. The pattern of: embed query → search vector DB → feed top-K to LLM.

## Patterns tested

Naive cosine, hybrid search (BM25 + vector), re-ranking, HyDE, multi-query, agentic.

## Vector DBs

Pinecone, Weaviate, Qdrant, Chroma, pgvector, Milvus, LanceDB, Vespa.

## LLM orchestration

Which LLM to use for final answer. We tested 12.

## Code

Working RAG pipeline in `pipeline.py`.

## Network

apiguider.com has the full network. See [apex.apiguider.com](https://apex.apiguider.com) for the editorial home.

---

Part of the apiguider.com network:
- Apex (editorial home): https://apex.apiguider.com
- All 22 stations: https://apex.apiguider.com/22-stations/
- Editorial standards: https://apex.apiguider.com/editorial-standards/

**Author**: apiguider.com editorial team (see apex.apiguider.com/about/)

Topics: ai-api, rag, vector-db, embeddings