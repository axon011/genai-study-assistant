# GenAI Study Assistant

Upload a PDF, get grounded summaries and answers streamed back token-by-token. A FastAPI + React application with server-sent-event (SSE) streaming and a retrieval-augmented (RAG) backend over your own documents.

## What it does
- Upload PDFs and turn them into a searchable knowledge base
- Ask questions or request summaries; responses stream live over SSE
- Retrieval-augmented generation grounds every answer in the uploaded material rather than the model's memory

## Stack
- **Backend:** FastAPI (Python), SSE streaming, RAG retrieval layer
- **Frontend:** React
- **LLM:** GPT-4o via the OpenAI API
- **Infra:** Docker + docker-compose

## Architecture
The design is documented in [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`RAG_IMPLEMENTATION_PLAN.md`](RAG_IMPLEMENTATION_PLAN.md).

## Run locally
1. Copy `.env.example` to `.env` and add your `OPENAI_API_KEY`.
2. `docker-compose up --build`
3. Frontend at `http://localhost:3000`, API at `http://localhost:8000`.

## Status
Active build — the upload, streaming, and retrieval flow are in place; see the planning docs for the roadmap.

## License
MIT — see [LICENSE](LICENSE).
