# GenAI Study Assistant

> **Unfinished prototype, not maintained.** It is not verified end to end and has no tests, CI or
> deployment. Expect missing pieces.

A FastAPI + React app meant to turn uploaded study material (PDF, TXT, Markdown) into summaries,
flashcards and quizzes, streamed back over server-sent events (SSE). The backend has upload, session,
chat and study-mode routes, a chunking service, a Chroma vector store wrapper and a reranker. These
parts have not been tested together.

## Stack
- **Backend:** FastAPI (async), PostgreSQL via SQLAlchemy and Alembic, Redis, ChromaDB, SSE streaming
- **Frontend:** React 18, TypeScript, Vite
- **LLM:** any OpenAI-compatible API. The default model is `glm-4.5` through the base URL in
  `.env.example`; set `LLM_MODEL` and `LLM_BASE_URL` to use another provider.
- **Infra:** Docker and docker-compose (local only; no cloud deployment exists)

## Run locally
1. Copy `.env.example` to `.env` and set `LLM_API_KEY` (and `LLM_BASE_URL` / `LLM_MODEL` if you are not
   using the defaults).
2. `docker-compose up --build`
3. Frontend at `http://localhost:3000`, API at `http://localhost:8000`.

## Known gaps
- The initial migration creates only part of the data model.
- No authentication or per-user separation: anyone who can reach the API can list and delete everything.
- No automated tests and no CI.

## Planning documents
`ARCHITECTURE.md`, `RAG_IMPLEMENTATION_PLAN.md` and `RAG_LEARNING_GUIDE.md` are design and study notes.
They describe plans (GPT-4o, Azure App Service, GitHub Actions) that were never built.

## License
MIT, see [LICENSE](LICENSE).
