# RAG Builder

RAG Builder helps you design a **Retrieval-Augmented Generation (RAG) pipeline** for your own documents. You upload a document, and the app recommends how to chunk, embed and search it. It then generates ready-to-run Python code for that pipeline.

> The app **only generates code**. It never runs the pipeline itself.

## What it does

| Area                              | Description                                                                                                                                                                                                                                                                       |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Phase 1: Strategy Agent**       | Upload a document (PDF and others). The app reads its size and structure (pages, tables, language, text density) and recommends a **chunking strategy, embedding model and search method**. You can adjust chunk size, overlap and models, then generate Azure-based Python code. |
| **Phase 2: Provider Comparator**  | Pick a provider for each pipeline stage: **storage, document extraction, embedding and vector search** (Azure, AWS, Google, Pinecone, Weaviate, FAISS and more). The app shows the trade-offs and generates Python code or a Jupyter notebook wired to your choices.              |
| **History**                       | Lists past uploads with their Phase 1 and Phase 2 recommendations. Click a row to restore it without uploading again.                                                                                                                                                             |
| **Organizations / Users / Roles** | Multi-tenant management of organizations, their users and roles, with role-based visibility.                                                                                                                                                                                      |
| **Authentication**                | Passwordless login: email + organization code, then a one-time code (OTP) sent by SMS. A successful login returns a JWT.                                                                                                                                                          |

Recommendations come from **Azure OpenAI (GPT-4o-mini)** first. If it is not configured or fails, a deterministic rules engine takes over, so the app works without any cloud services.

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (`frontend/`)
- **Backend:** FastAPI, Python 3.11+, Pydantic v2, Jinja2 code templates (`backend/`)
- **Database:** PostgreSQL (optional; the app falls back to in-memory storage)
- **Optional cloud services:** Azure Document Intelligence, Azure OpenAI, Azure Communication Services (SMS)

## Getting started

### Prerequisites

- Python **3.11+**
- Node.js **18+** and npm
- PostgreSQL (optional, needed for data to persist across restarts)
- macOS/Linux: `libmagic` (`brew install libmagic` or `apt install libmagic1`). Windows uses `python-magic-bin`, which is installed automatically.

### 1. Clone the repository

```bash
git clone <repo-url>
cd rag-template
```

### 2. Configure the backend

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env`. Only **`JWT_SECRET` is required**: the backend refuses to start without it. Everything else is optional:

| Variable                                                               | Purpose                                                              | If unset                                    |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------- |
| `JWT_SECRET`                                                           | Signs login tokens. Use a long random string.                        | **App will not start**                      |
| `DATABASE_URL`                                                         | PostgreSQL connection, e.g. `postgresql://user:pass@localhost/ragdb` | In-memory storage (data is lost on restart) |
| `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_KEY`, `AZURE_OPENAI_DEPLOYMENT` | LLM-based recommendations                                            | Rules-based recommendations                 |
| `AZURE_DOCINT_ENDPOINT`                                                | Richer document analysis with Azure Document Intelligence            | Local analysis (PyMuPDF + pdfplumber)       |
| `AZURE_COMMUNICATION_ENDPOINT`, `AZURE_COMMUNICATION_KEY`              | Sends OTP codes by SMS                                               | OTP is **printed to the backend console**   |

Generate a secret quickly with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

### 3. Start the backend

**macOS / Linux**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**Windows (PowerShell)**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Check it is running: <http://localhost:8000/api/health>. Interactive API docs are at <http://localhost:8000/docs>.

When `DATABASE_URL` is set, tables are created and default roles (`Admin`, `Manager`, `User`, `Viewer`, `Super Admin`) are seeded automatically on startup. There is no separate migration step.

### 4. Start the frontend

In a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. The dev server forwards `/api` requests to the backend on port 8000.

### 5. Log in for the first time

Login needs an existing user that belongs to an organization and has a phone number. On a fresh database, create one directly in PostgreSQL:

```sql
INSERT INTO organizations (name, org_code, contact_person, plan_selected)
VALUES ('My Org', 'MYORG', 'Admin', 'free');

INSERT INTO users (name, email, phone_number, org_id, role_id, created_by)
SELECT 'Admin', 'admin@example.com', '+15555550123', o.id, r.id, 'system'
FROM organizations o, roles r
WHERE o.org_code = 'MYORG' AND r.name = 'Super Admin';
```

Then log in with email `admin@example.com` and org code `MYORG`. Without Azure Communication Services configured, the OTP appears in the backend terminal.

## Useful commands

| Command                                     | Where       | What it does                                         |
| ------------------------------------------- | ----------- | ---------------------------------------------------- |
| `uvicorn app.main:app --reload --port 8000` | `backend/`  | Run the API with auto-reload                         |
| `npm run dev`                               | `frontend/` | Run the dev server                                   |
| `npm run typecheck`                         | `frontend/` | TypeScript type check                                |
| `npm run build`                             | `frontend/` | Type check and production build into `frontend/dist` |

No automated test suite is configured yet.

## Project structure

```
rag-template/
├── backend/
│   ├── app/
│   │   ├── api/routes/     # Thin FastAPI routes (all under /api)
│   │   ├── services/       # Business logic: analysis, recommenders, database, auth
│   │   ├── models/         # Pydantic request/response models
│   │   ├── providers/      # Provider catalog per pipeline stage
│   │   └── templates/      # Jinja2 templates that produce the Python code
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   └── src/
│       ├── components/     # Pages and UI (shadcn/ui primitives in components/ui)
│       ├── contexts/       # Shared React state (upload, theme, auth)
│       ├── services/api.ts # All HTTP calls to the backend
│       └── types/          # Shared TypeScript types
├── _specs/                 # Feature specifications
└── _plans/                 # Implementation plans
```

## Adding a new provider

Each provider is defined in two files that must stay in sync:

1. `backend/app/providers/<stage>/<provider_id>.py`: display metadata (name, description, pricing, required environment variables).
2. `backend/app/templates/<stage>/<provider_id>.py.j2`: the code template.
3. Register `<provider_id>` in the stage's `CATALOG` in `backend/app/providers/<stage>/__init__.py`.

The provider then appears in the UI and in generated code without any route changes. Stages: `storage`, `document_extraction`, `embedding`, `vector_search`.

See [`CLAUDE.md`](CLAUDE.md) for a deeper architecture reference.

## Never commit secrets

`backend/.env` is gitignored. Keep real keys there and never commit them.
