# RepoGuard

AI-powered developer platform that indexes GitHub repositories with Tree-sitter AST parsing, answers codebase questions with Retrieval-Augmented Generation (RAG), and runs an autonomous 8-node LangGraph pull-request review agent with an isolated Docker test sandbox and a human approval gate.

## Stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pydantic v2, structlog |
| Parsing | Tree-sitter (`python`, `javascript`, `typescript`, `tsx`) |
| Search | PostgreSQL + `pgvector` (automatic JSON + cosine fallback when pgvector is unavailable) |
| Embeddings / LLM | Ollama (local), OpenAI-compatible API, or deterministic local hashing fallback |
| Agent | LangGraph 8-node `StateGraph` with persisted execution traces |
| Sandbox | Docker SDK, network disabled, non-root user, read-only filesystem, allow-listed test commands |
| Frontend | Next.js 14 (Pages Router), React 18, TypeScript, Tailwind CSS, Lucide icons |
| Rate limiting | Redis sliding/fixed window with in-memory fallback |

## Architecture

```
GitHub Webhook / Dashboard
          │
          ▼
FastAPI  ──► GitHubClient (trees/blobs/diff/comments)
   │
   ├──► Tree-sitter AST Parser ──► Chunks ──► Embeddings ──► PostgreSQL/pgvector
   │                                                       │
   ├──► RAG Retriever ──► LLM (Ollama / OpenAI) ──► Citations
   │
   └──► LangGraph Review Pipeline
          1. diff_analyzer
          2. context_retriever
          3. test_runner (Docker sandbox)
          4. security_reviewer
          5. logic_reviewer
          6. result_validator
          7. human_approval
          8. github_comment_publisher
                    │
                    ▼
        Next.js Dashboard (5 panels)
```

## Quick Start (Docker Compose)

Requirements: Docker Desktop running, 4 GB RAM, Ollama on the host (optional but recommended).

```powershell
Copy-Item .env.example .env
# Edit .env if you want GitHub PR reviews or OpenAI instead of Ollama.
docker compose up --build
```

- Dashboard: http://localhost:3000
- API docs: http://localhost:8000/docs
- Health: http://localhost:8000/health

Click **Load Sample Repo** in the dashboard to index the built-in Python/TypeScript fixture, ask questions in **Codebase Chat**, then run **Sample PR Review** to inspect findings, traces, and approval.

## Quick Start (Local Development)

Requirements: Python 3.12, Node 20+, PostgreSQL 15+ (or `pgvector/pgvector:pg16`), Redis, Ollama.

```powershell
# 1. Backend
python -m venv backend\.venv
backend\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
$env:DATABASE_URL="postgresql+psycopg://repoguard:repoguard@localhost:5432/repoguard"
python -m alembic upgrade head
uvicorn app.main:app --app-dir backend --reload --port 8000

# 2. Frontend (new terminal)
cd frontend
npm install
npm run dev
```

See `SETUP_GUIDE.txt` for beginner-friendly step-by-step commands and expected outputs.

## Configuration

Copy `.env.example` to `.env`. Key variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `postgresql+psycopg://repoguard:repoguard@localhost:5432/repoguard` | PostgreSQL connection (pgvector enabled automatically when installed) |
| `REDIS_URL` | `redis://localhost:6379/0` | Rate limiting and caching |
| `LLM_PROVIDER` | `local` | `local`, `ollama`, or `openai` |
| `LLM_MODEL` | `gpt-4o-mini` | Set `llama3.2` for Ollama |
| `EMBEDDING_PROVIDER` | `local` | `local`, `ollama`, or `openai` |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Set `nomic-embed-text` for Ollama |
| `EMBEDDING_DIMENSIONS` | `384` | Set `768` for `nomic-embed-text` |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Use `http://host.docker.internal:11434` inside Docker |
| `GITHUB_TOKEN` | empty | Required to fetch private repos and PR diffs |
| `GITHUB_WEBHOOK_SECRET` | `replace-with-random-secret` | HMAC verification for webhooks |
| `API_KEY` | empty | Optional `X-API-Key` protection for API routes |
| `REQUIRE_HUMAN_APPROVAL` | `true` | Never publish PR comments without approval |
| `SANDBOX_ENABLED` | `true` | Set `false` to skip Docker test execution |
| `RATE_LIMIT_PER_MINUTE` | `60` | Per-client API rate limit |

## Tests

```powershell
backend\.venv\Scripts\python.exe -m pytest -q
cd frontend; npm run typecheck; npm run build
```

The backend suite covers AST chunking, diff parsing, embeddings, RAG retrieval, security, GitHub client, sandbox policy, LangGraph compilation, and full API workflows.

## Security

- GitHub URLs are strictly validated to `https://github.com/{owner}/{repo}`.
- Webhooks are verified with constant-time HMAC-SHA256.
- Sandbox containers run non-root (`65532:65532`), `network_disabled=True`, `read_only=True`, `cap_drop=["ALL"]`, `no-new-privileges`, 512 MB memory, 1 vCPU, 128 PIDs, and only allow-listed test commands.
- Secrets are redacted from structured logs; `.env` is excluded from the release ZIP.
- AI findings are labeled `ai_suggestion` and confirmed test failures are labeled `test_failure`; comments are not published until a human approves.

## Known Environment Limitations

- Mounting `/var/run/docker.sock` is required to run the sandbox from inside the backend container; it is commented out in `docker-compose.yml` due to host-escalation risk. Enable only in trusted environments.
- On Windows, Next.js 14 fails to resolve CSS when the project path contains `#` (for example `Project #1`). Build via Docker (`/app`) or copy the `frontend` folder to a path without `#`. See `TROUBLESHOOTING.txt`.

## Documentation

- `SETUP_GUIDE.txt` — beginner-friendly installation and first-run walkthrough
- `PROJECT_EXPLANATION.txt` — detailed architecture and data flow
- `INTERVIEW_PREPARATION.txt` — 65+ technical/design/security/DB Q&A and future scope
- `API_DOCUMENTATION.txt` — endpoint reference with examples
- `TROUBLESHOOTING.txt` — common errors and fixes
- `DEPLOYMENT_GUIDE.txt` — production deployment checklist
