# LogMind — Multi-Modal Graph RAG Incident Assistant

> Upload logs, metrics, change events, dependency manifests, and dashboard screenshots. Ask natural-language questions and get verified, citation-backed root cause analysis.

---

## Architecture

```mermaid
flowchart TD
    UI[React + Vite Workspace] -->|/api/*| API[FastAPI Backend]
    API --> DB[(Supabase Postgres / Local Disk)]
    API --> O[Observations & Dependencies SQLite]
    O --> G[Temporal & Dependency Graph]
    O --> V[Deterministic Hypothesis Verifier]
    O --> CR[Unsupervised Causal Ranker]
    API --> R[Keyword + Graph + Pinecone Retrieval]
    V --> C[Claim-Audited Grounded Chat]
    R --> C
    C --> UI
```

---

## Key Capabilities

- **Incident Workspace & Grounded Chat**: Multi-modal ingestion (`.log`, `.txt`, `.json`, `.csv`, `.png`, `.jpg`), inline evidence citations (`[1]`), post-generation Claim Auditor checks, and Markdown postmortem export.
- **Right Inspector (Overlay Drawer or Docked Split-Pane)**:
  - **Sources**: Full record inspection, excerpt copy, and verified evidence cards.
  - **Graph**: Interactive service dependency & temporal propagation graph (`precedes`, `propagates_to`, `supports`, `contradicts`).
  - **Metrics**: Interactive SVG sparklines for latency, CPU, memory, queue depth, and error rate.
  - **Timeline**: Filterable chronological events by category, service, and UTC range.
  - **Checks**: 4-point deterministic hypothesis verification results.
  - **Ranking**: Unsupervised temporal-causal origin ranking + counterfactual remediation simulation.
  - **Trace**: Step-by-step retrieval and verification trace.
- **Workspace Views**:
  - **Dashboard**: Cross-incident KPIs, frequent origin services, search & status filtering.
  - **Benchmarks & Novelty Lab**: Reproducible retrieval ablation, deterministic gate matrix, and auditor metrics from `evaluation_results.json`.
  - **Settings**: Theme toggle, default split-pane preference, Groq/Pinecone connectivity tests, and runtime anomaly thresholds.
- **Command Palette (`Ctrl+K` / `⌘K`)**: Instant navigation across incidents, views, inspector tabs, and actions.

---

## Local Development Setup

### Prerequisites
- Python **3.12+**
- Node.js **18+**

### 1. Clone & Configure Environment
```bash
git clone https://github.com/vedhcet-07/logmind-x.git
cd logmind-x
cp .env.example .env
```

Edit `.env` with your keys:
- `GEMINI_API_KEY` — Gemini LLM, Vision (screenshot parsing), and embeddings
- `GROQ_API_KEY` — Fast text RCA inference
- `PINECONE_API_KEY` & `PINECONE_INDEX_NAME` — Vector retrieval (optional for local keyword/graph mode)
- `SUPABASE_URL` & `SUPABASE_SERVICE_ROLE_KEY` — Optional locally (uses `backend/data/` when unset; required on Vercel)

### 2. Backend (FastAPI)

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements-dev.txt
cd backend
..\.venv\Scripts\python.exe -m uvicorn main:app --reload --port 8000 --env-file ..\.env
```

**Linux / macOS:**
```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements-dev.txt
.venv/bin/python -m uvicorn main:app --app-dir backend --host 127.0.0.1 --port 8000 --reload
```

### 3. Frontend (React + Vite)
```bash
cd frontend
npm ci
npm run dev
# Opens at http://localhost:5173 (proxies /api/* -> http://127.0.0.1:8000)
```

---

## Deploying on Vercel + Supabase

This repository is configured for **Vercel Services** mode via [vercel.json](vercel.json):
- `backend` service (`root: "backend"`, `framework: "fastapi"`, `entrypoint: "main.py"`) mounted at `/api/(.*)`
- `frontend` service (`root: "frontend"`, `framework: "vite"`) mounted at `/(.*)`

### Required Vercel Environment Variables
Set these in **Vercel Project → Settings → Environment Variables**:
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `GROQ_API_KEY`
- `GEMINI_API_KEY`
- `PINECONE_API_KEY`
- `PINECONE_INDEX_NAME`

> [!NOTE]
> Vercel serverless functions enforce a `4.5 MB` request payload limit; the frontend validates total upload size (`<= 4 MB`) before sending files to `/api/sessions/{id}/ingest`.

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Liveness probe |
| `GET` | `/api/dashboard` | Cross-incident verification summary & origin stats |
| `GET` | `/api/benchmarks` | Evaluation & ablation metrics |
| `GET` / `PATCH` | `/api/settings`, `/api/settings/thresholds` | Runtime provider status & anomaly thresholds |
| `POST` | `/api/settings/test` | Live Groq & Pinecone connectivity test (rate-limited) |
| `GET` / `POST` | `/api/sessions` | List or create isolated incident sessions |
| `POST` | `/api/sessions/{id}/ingest` | Upload logs, metrics, context JSON, or screenshots |
| `POST` | `/api/sessions/{id}/verification` | Run deterministic 4-point root-cause verification |
| `POST` | `/api/sessions/{id}/query` | Ask a grounded question with citation & claim audit |
| `GET` | `/api/sessions/{id}/graph` | Knowledge graph JSON with temporal & dependency edges |
| `GET` | `/api/sessions/{id}/observations` | Paginated, filterable timeline & metric observations |
| `GET` | `/api/sessions/{id}/causal-ranking` | Unsupervised temporal-causal origin ranking |
| `POST` | `/api/sessions/{id}/remediate` | Counterfactual remediation simulation |

Interactive OpenAPI docs: `http://localhost:8000/docs`

---

## Verification & Testing

```powershell
# Backend unit & integration tests (isolated temp storage)
$env:PYTHONPATH='backend'; .\.venv\Scripts\python.exe -m pytest backend/tests/ -q

# Frontend lint & production build
cd frontend
npm run lint
npm run build
```

---

## Project Structure

```text
logmind-x/
├── frontend/               React + Vite + Tailwind + Chakra UI + Tabler Icons
├── backend/
│   ├── api/                FastAPI routes (sessions, investigation, system, legacy)
│   ├── services/           Parsers, graph store, verifier, claim auditor, Supabase client
│   ├── agents/             Legacy Graph RAG orchestration
│   ├── tests/              Pytest suite
│   ├── data/demo/          Synthetic demo logs, metrics, changes, dependencies
│   ├── main.py             FastAPI entrypoint
│   └── requirements.txt    Lean serverless runtime dependencies
├── vercel.json             Vercel Services configuration (backend + frontend)
├── docker-compose.yml      Optional local Docker setup
├── .env.example            Environment template
├── TESTING.md              Detailed verification guide
└── LITERATURE.md           Research references
```
