# HESLB SQL-RAG Chatbot

A hybrid retrieval-augmented chatbot that answers questions about student loans and loan policies. It combines **structured data from PostgreSQL** (students, loan amounts, statuses) with **semantic search over policy documents in Qdrant**, then generates a grounded answer with **Azure OpenAI**. It is served by **FastAPI**, containerized with **Docker**, traced with **LangSmith**, and built and pushed to **Azure Container Registry** by a GitHub Actions pipeline.

## Features

- **Hybrid context:** each question is answered from both SQL records and vector-retrieved policy text. The prompt tells the model to prefer SQL facts over policy text when both apply, and to answer only from the supplied context.
- **Semantic policy search:** policy documents are embedded with an Azure OpenAI embedding deployment and stored in Qdrant (3072-dimension vectors, cosine distance).
- **REST API:** `POST /chat` for questions, plus `GET /health` and `GET /` for monitoring.
- **Observability:** every stage (SQL retrieval, vector retrieval, hybrid context building, the full question flow) is traced with LangSmith's `@traceable`.
- **Containerized:** a `Dockerfile` and a `docker-compose.yml` that starts PostgreSQL, Qdrant, and the chatbot together.
- **CI/CD:** a GitHub Actions workflow builds the image and pushes it to Azure Container Registry on every push to `main`.

## Architecture

```mermaid
flowchart LR
    U["User / Client"] -->|"POST /chat"| API["FastAPI app<br/>app/main.py"]
    API --> BOT["Chatbot<br/>ask_question()"]
    BOT --> CTX["Context builder<br/>hybrid context"]

    CTX --> VR["Vector retrieval<br/>retriever.py"]
    CTX --> SR["SQL retrieval<br/>sql_service.py"]

    VR -->|"query embedding"| EMB["Azure OpenAI<br/>embeddings"]
    VR -->|"top 3 matches"| QD[("Qdrant<br/>policy documents")]
    SR --> PG[("PostgreSQL<br/>students table")]

    CTX -->|"VECTOR CONTEXT + SQL CONTEXT"| BOT
    BOT -->|"grounded prompt"| LLM["Azure OpenAI<br/>chat completion"]
    LLM -->|"answer"| API
    API --> U

    BOT -. "traces" .-> LS["LangSmith"]
    CTX -. "traces" .-> LS
```

### Request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI
    participant B as Chatbot
    participant Q as Qdrant
    participant P as PostgreSQL
    participant O as Azure OpenAI

    C->>A: POST /chat {question}
    A->>B: ask_question(question)
    B->>O: embed question
    O-->>B: query vector
    B->>Q: search top 3 policy chunks
    Q-->>B: VECTOR CONTEXT
    B->>P: SELECT * FROM students
    P-->>B: SQL CONTEXT
    B->>O: prompt with both contexts
    O-->>B: answer
    B-->>A: answer
    A-->>C: {question, answer}
```

### CI/CD

```mermaid
flowchart LR
    G["git push to main"] --> GH["GitHub Actions"]
    GH --> B["docker build"]
    B --> ACR["Azure Container Registry<br/>tagged with commit SHA"]
```

## Tech stack

| Layer | Technology |
|---|---|
| API | FastAPI, Uvicorn, Pydantic |
| LLM and embeddings | Azure OpenAI |
| Vector database | Qdrant |
| Relational database | PostgreSQL 16 |
| Observability | LangSmith |
| Packaging | Docker, Docker Compose |
| CI/CD | GitHub Actions, Azure Container Registry |
| Language | Python 3.12 |

## Project structure

```
app/
  main.py                  FastAPI app and routes
  api/                     API package
  core/
    config.py              Environment-based settings
    tracing.py             LangSmith tracing helper
  database/
    postgres.py            PostgreSQL connection
    student_repository.py  Student queries
    qdrant.py              Qdrant client
  models/
    chat_request.py        Request schema
    llm_client.py          Azure OpenAI chat and embedding calls
  rag/
    chatbot.py             Prompt and answer generation
    context_builder.py     Combines vector and SQL context
    retriever.py           Vector search over policy documents
    sql_service.py         Builds SQL context from student records
  vectorstore/             Qdrant helper
data/                      Sample policy documents
.github/workflows/         Build and push pipeline
Dockerfile
docker-compose.yml
```

## Getting started

### Prerequisites

- Docker and Docker Compose
- An Azure OpenAI resource with a chat deployment and an embedding deployment

### 1. Configure environment variables

Copy `.env.example` to `.env` and fill in your values.

| Variable | Description |
|---|---|
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint URL |
| `AZURE_OPENAI_CHAT_DEPLOYMENT` | Chat model deployment name |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT` | Embedding model deployment name |
| `QDRANT_URL` | Qdrant URL, default `http://localhost:6333` |
| `POSTGRES_HOST`, `POSTGRES_PORT` | PostgreSQL host and port |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | PostgreSQL credentials |
| `LANGSMITH_TRACING`, `LANGSMITH_API_KEY` | Optional, enable LangSmith tracing |

### 2. Start the services

```bash
docker compose up --build
```

This starts PostgreSQL (port 5432), Qdrant (ports 6333 and 6334), and the chatbot API (port 8000).

### 3. Prepare the data

```bash
python create_tables.py          # create the students table
python insert_student.py         # insert a sample student
python test_create_collection.py # create the Qdrant collection (3072 dimensions)
python test_insert_vector.py     # embed and insert a sample policy text
```

### 4. Ask a question

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "How is loan repayment done?"}'
```

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Service message |
| `GET` | `/health` | Health check |
| `POST` | `/chat` | Body `{"question": "..."}`, returns `{"question", "answer"}` |

Interactive documentation is available at `http://localhost:8000/docs`.

## Roadmap

- Replace the full-table student read with parameterized, per-student queries so only relevant records reach the prompt.
- Add an ingestion script that chunks and embeds every file in `data/`.
- Move the one-off `test_*.py` scripts into `scripts/` and add a proper `pytest` suite.
- Add authentication and per-user access control to the chat endpoint.
- Add a deployment job that rolls the new image out to Azure Container Apps.

## Author

Saema Ambareen Qazi, AI engineer and Microsoft Certified Trainer.
