# Hybrid RAG setup

The assistant now supports:

- BM25 lexical retrieval for exact medicine names, abbreviations and citations.
- Optional dense retrieval with reciprocal-rank fusion.
- Optional grounded LLM answers with citation validation.
- Automatic extractive fallback when a provider is disabled, unavailable or invalid.

## Free Gemini setup

Set the same Gemini key for answer generation and embeddings:

```text
GEMINI_API_KEY=your-key
PHARMASTOCK_LLM_PROVIDER=gemini
PHARMASTOCK_LLM_MODEL=gemini-2.0-flash
PHARMASTOCK_EMBEDDING_PROVIDER=gemini
PHARMASTOCK_EMBEDDING_MODEL=gemini-embedding-001
PHARMASTOCK_EMBEDDING_DIMENSIONS=768
```

Build the document index once from a machine with the key configured:

```powershell
python -m src.rag.retrieve
```

This writes `data/processed/rag_embeddings.json`. Commit that artifact if the
hosted service should use semantic retrieval. Without the artifact, retrieval
continues to work in lexical mode.

For Render, set `PHARMASTOCK_RAG_EMBEDDINGS_PATH` to
`data/processed/rag_embeddings.json`. Keep `PHARMASTOCK_LIGHT_MODE=true` on the
free service so startup does not ingest every PDF into memory.

The LLM is not used by dispense checks, prescription gates, interactions,
expiry decisions or stock calculations. It only rewrites retrieved reference
passages and must return citations from the supplied evidence.
