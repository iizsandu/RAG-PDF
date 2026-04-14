# CLAUDE.md — Rag_tim Project

## Project Overview

**rag-tim** is a Retrieval-Augmented Generation (RAG) pipeline built with Python 3.12. It ingests PDF documents, chunks and embeds them using OpenAI's embedding model, stores vectors in Qdrant, and exposes the ingestion pipeline via an Inngest-backed FastAPI server.

## Architecture

```
PDF file
  └─> data_loader.py       — load, chunk (LlamaIndex SentenceSplitter), embed (OpenAI)
        └─> vector_db.py   — upsert / search in Qdrant (local instance)
              └─> main.py  — FastAPI app + Inngest function (event-driven ingestion)
```

### Key Files

| File | Purpose |
|------|---------|
| [main.py](main.py) | FastAPI app; registers `rag/ingest_pdf` Inngest event handler |
| [data_loader.py](data_loader.py) | `load_and_chunk_pdf()` and `embed_texts()` using OpenAI |
| [vector_db.py](vector_db.py) | `QdrantStorage` class — wraps qdrant-client for upsert and cosine-similarity search |
| [custom_types.py](custom_types.py) | Pydantic models: `RAGChunkAndSrc`, `RAGUpsertResult`, `RAGSearchResult`, `RAGQueryResult` |
| [pyproject.toml](pyproject.toml) | Project metadata and dependencies (managed with `uv`) |

## Environment & Dependencies

- **Python**: 3.12 (see [.python-version](.python-version))
- **Package manager**: `uv` (lockfile: [uv.lock](uv.lock))
- **Virtual env**: `.venv/`

### Installing dependencies

```bash
uv sync
```

### Required environment variables (`.env`)

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | OpenAI API key for embeddings |

## Running the App

**Start Qdrant** (Docker required, default port 6333):

```bash
docker run -p 6333:6333 qdrant/qdrant
```

**Start the FastAPI + Inngest server**:

```bash
uvicorn main:app --reload
```

**Start the Inngest Dev Server** (to trigger events locally):

```bash
npx inngest-cli@latest dev
```

Then send a `rag/ingest_pdf` event with payload:

```json
{
  "data": {
    "pdf_path": "/path/to/document.pdf",
    "source_id": "optional-unique-id"
  }
}
```

## Key Design Decisions

- **Embedding model**: `text-embedding-3-large` (3072 dimensions) via OpenAI
- **Chunking**: `SentenceSplitter(chunk_size=1000, chunk_overlap=200)` from LlamaIndex
- **Vector store**: Qdrant, local instance at `http://localhost:6333`, collection `docs`
- **Chunk IDs**: Deterministic UUIDs derived from `uuid5(NAMESPACE_URL, "{source_id}:{index}")` — re-ingesting the same source will upsert (overwrite) existing vectors
- **Ingestion**: Async, event-driven via Inngest (`rag/ingest_pdf` event), with two steps: `load-and-chunk` and `embed-and-upsert`
- **Serialization**: Inngest client uses `PydanticSerializer` so step outputs are typed Pydantic models

## Known Bugs / TODO

Several bugs exist in the current code that need to be fixed before the pipeline is functional:

- [main.py:38](main.py#L38) — calls `embed_text(chunks)` but the function is named `embed_texts` (plural) in [data_loader.py](data_loader.py)
- [main.py:41](main.py#L41) — typo `paylods` should be `payloads`
- [main.py:44-45](main.py#L44) — invalid `lambda=` syntax; Inngest `ctx.step.run` signature needs a callable, not `lambda=`
- [vector_db.py:15](vector_db.py#L15) — missing closing parenthesis in `PointStruct(...)` list comprehension
- [vector_db.py:35](vector_db.py#L35) — `sources` is a `list`, but `.add()` is called (a `set` method); should be `.append()`
- [data_loader.py:8](data_loader.py#L8) — `client = OpenAI` should be `client = OpenAI()` (missing call)
- [data_loader.py:11](data_loader.py#L11) — embedding model name `"text_embedding-3-large"` has an underscore; should be `"text-embedding-3-large"`
- [custom_types.py:5](custom_types.py#L5) — `source_id = str = None` is invalid Pydantic syntax; should be `source_id: str = None`
- [custom_types.py:17](custom_types.py#L17) — `num_contexts: [int]` is not a valid type annotation; should be `num_contexts: int`
