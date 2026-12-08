# KnowledgePilot AI

An AI-powered knowledge management platform for organizing documents, finding relevant information, and interacting with your knowledge base through natural-language conversations.

KnowledgePilot combines document processing, semantic retrieval, and LLM-powered workflows in a full-stack application built with **FastAPI**, **Next.js**, and **PostgreSQL with pgvector**.

## Overview

KnowledgePilot is designed to make personal and workspace knowledge easier to manage and explore. It brings document organization, semantic search, summaries, and conversational access together in one application.

### Core capabilities

- **Document management** — upload and organize knowledge documents.
- **Workspaces, folders, and collections** — structure content into manageable spaces.
- **Document processing** — parse supported document formats and prepare content for retrieval.
- **Semantic search** — retrieve relevant content using embeddings and vector similarity.
- **AI-powered chat** — ask questions and interact with your knowledge through conversational workflows.
- **Document summaries** — generate concise summaries from stored content.
- **Notes and highlights** — capture useful information while working with documents.
- **Background processing** — handle asynchronous workloads with Celery and Redis.
- **Authentication and administration** — API support for user access and administrative workflows.

## Architecture

The backend follows **Clean Architecture**, keeping domain logic separate from infrastructure and external services.

```text
knowledge-pilot/
├── backend/
│   ├── app/
│   │   ├── application/      # Use cases and interfaces
│   │   ├── domain/           # Core business rules
│   │   ├── infrastructure/   # Database, AI, embeddings, retrieval, tasks
│   │   └── presentation/     # FastAPI routes and API layer
│   ├── alembic/              # Database migrations
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── app/              # Next.js App Router
│       ├── components/
│       ├── hooks/
│       ├── lib/
│       └── store/
├── docker-compose.yml
├── Makefile
└── README.md
```

The dependency direction is kept inward:

```text
Presentation → Application → Domain
Infrastructure → implements application/domain interfaces
```

This structure helps isolate business rules from databases, AI providers, and other external dependencies.

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS |
| Backend | Python 3.12, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy, Alembic |
| Vector search | pgvector |
| Embeddings | Sentence Transformers |
| LLM integration | Provider integration (Groq implementation; configurable provider settings) |
| Background jobs | Celery, Redis |
| Infrastructure | Docker, Docker Compose |
| Quality tools | Pytest, Ruff |

## Getting started

### Prerequisites

- Docker and Docker Compose
- Node.js and npm
- An AI provider API key for LLM-powered features

### 1. Clone the repository

```bash
git clone https://github.com/farhannaeem00/knowledge-pilot.git
cd knowledge-pilot
```

### 2. Configure the backend

Create your environment file:

```bash
cp .env.example .env
```

Update the required values in `.env`, especially:

- `JWT_SECRET_KEY` — replace the example value with a strong secret.
- Database settings, if you are changing the defaults.
- The API key for the AI provider you intend to use.

### 3. Start backend services

From the repository root:

```bash
make up
```

This starts the backend, PostgreSQL with pgvector, Redis, and the Celery worker.

The backend API will be available at:

- Swagger documentation: http://localhost:8000/docs
- Health endpoint: http://localhost:8000/api/v1/health
- Readiness endpoint: http://localhost:8000/api/v1/ready

### 4. Configure and run the frontend

Open a second terminal:

```bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev
```

The frontend development server runs at http://localhost:3000.

Make sure `NEXT_PUBLIC_API_URL` in `frontend/.env.local` points to the backend API. The example value is:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

## Useful commands

Run these from the repository root:

| Command | Purpose |
|---|---|
| `make up` | Build and start backend services |
| `make down` | Stop backend services |
| `make build` | Build Docker images |
| `make logs` | Follow backend logs |
| `make shell` | Open a shell in the backend container |
| `make test` | Run backend tests |
| `make lint` | Run Ruff checks |
| `make fmt` | Format backend code |
| `make migrate` | Apply database migrations |
| `make revision m="message"` | Generate a migration |

## Engineering notes

- **Separation of concerns:** business rules are kept independent of infrastructure implementations.
- **Persistence:** PostgreSQL stores application data, with pgvector supporting vector-based retrieval.
- **Asynchronous work:** Celery workers use Redis for background task processing.
- **Database evolution:** Alembic manages schema migrations.
- **Provider integration:** AI provider implementations are isolated behind the backend architecture to support maintainability.

## Project status

KnowledgePilot is currently provided as a source-code project for local development. A publicly hosted demo is not currently listed.

For setup or API exploration, run the application locally and use the Swagger documentation at `http://localhost:8000/docs`.

## Author

**Farhan Naeem** — AI Engineer

- GitHub: [@farhannaeem00](https://github.com/farhannaeem00)
- LinkedIn: [Farhan Naeem](https://www.linkedin.com/in/farhan-naeem-297bb1373/)

---

If you find the project interesting, consider giving the repository a star.
