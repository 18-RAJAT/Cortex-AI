# Cortex AI

Multi-source RAG (Retrieval-Augmented Generation) stack with a FastAPI backend and Streamlit UI: ingest PDFs, web pages, YouTube, and Notion; query with grounded answers and citations.

## Quick start

1. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` (and optional keys).
2. Install dependencies: `pip install -r requirements.txt`
3. Run the UI: `python run.py ui` → open [http://localhost:8501](http://localhost:8501)
4. Run the API: `python run.py api` → docs at [http://localhost:8000/docs](http://localhost:8000/docs)

## Layout

- `api/` — FastAPI application
- `src/` — retrieval, chains, loaders, embeddings
- `ui/` — Streamlit chat interface

Do not commit `.env`; it stays local and gitignored.
