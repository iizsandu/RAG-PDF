# rag-tim

A Retrieval-Augmented Generation (RAG) pipeline that ingests PDFs and answers questions about them using vector search + an LLM.

## Stack

- **Embeddings** — Jina AI (`jina-embeddings-v2-base-en`)
- **Vector store** — Qdrant (local)
- **LLM** — OpenRouter (free tier)
- **Orchestration** — Inngest (event-driven, local dev)
- **API** — FastAPI + Uvicorn
- **UI** — Streamlit

## Setup

**1. Install dependencies**
```bash
uv sync
```

**2. Configure environment**

Create a `.env` file:
```
JINA_API_KEY=your_jina_api_key
OPEN_ROUTER=your_openrouter_api_key
```

Get keys at [jina.ai](https://jina.ai) and [openrouter.ai](https://openrouter.ai).

**3. Start Qdrant**
```bash
docker run -p 6333:6333 -v ./qdrant_storage:/qdrant/storage qdrant/qdrant
```

**4. Start the FastAPI server**
```bash
uvicorn main:app --reload
```

**5. Start the Inngest dev server**
```bash
npx inngest-cli@latest dev
```

**6. Start the Streamlit UI**
```bash
streamlit run streamlit_app.py
```

## Usage

Open `http://localhost:8501` in your browser.

- Upload a PDF to ingest it into the vector store
- Ask a question and get an answer grounded in the document's content

## Project Structure

```
main.py          # FastAPI app + Inngest event handlers
data_loader.py   # PDF loading, chunking, embedding
vector_db.py     # Qdrant wrapper (upsert + search)
custom_types.py  # Pydantic models
streamlit_app.py # UI
```

## Notes

- Re-ingesting the same PDF (same `source_id`) will overwrite existing vectors — no duplicates.
- Querying searches across all ingested PDFs. There is no per-document filtering by default.
- This setup is local-only. For production deployment, a hosted Qdrant instance and a real Inngest account are required.
