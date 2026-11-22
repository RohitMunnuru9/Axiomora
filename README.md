<a id="readme-top"></a>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B3D91,100:FF9933&height=220&section=header&text=Axiomora%20AI&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=The%20right%20Indian%20Standards%20for%20every%20public%20tender&descAlignY=58&descSize=18" width="100%" alt="Axiomora AI"/>
</p>

<div align="center">

# Axiomora AI

**Find the Indian Standards (IS) that apply to a public-procurement tender, and see the evidence behind every result. The model never invents a standard number.**

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 15"/>
  <img src="https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19"/>
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3"/>
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.13"/>
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI 0.115"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy 2.0"/>
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL 16"/>
  <img src="https://img.shields.io/badge/SQLite-dev_fallback-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite dev fallback"/>
  <img src="https://img.shields.io/badge/Ollama-Qwen_2.5-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama with Qwen 2.5"/>
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose"/>
  <img src="https://img.shields.io/badge/pytest-8.3-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest 8.3"/>
</p>
<p align="center">
  <img src="https://img.shields.io/github/last-commit/RohitMunnuru9/manaksetu?style=for-the-badge&color=FF9933" alt="Last commit"/>
  <img src="https://img.shields.io/github/repo-size/RohitMunnuru9/manaksetu?style=for-the-badge&color=0B3D91" alt="Repo size"/>
  <img src="https://img.shields.io/github/stars/RohitMunnuru9/manaksetu?style=for-the-badge&color=1E88E5" alt="Stars"/>
</p>

<p align="center">
  <a href="#-about"><b>About</b></a> •
  <a href="#-overview"><b>Overview</b></a> •
  <a href="#-key-features"><b>Features</b></a> •
  <a href="#-architecture"><b>Architecture</b></a> •
  <a href="#-getting-started"><b>Getting started</b></a> •
  <a href="#-usage"><b>Usage</b></a> •
  <a href="#-how-it-works"><b>How it works</b></a> •
  <a href="#-deployment"><b>Deployment</b></a> •
  <a href="#-known-limitations--future-work"><b>Limitations</b></a>
</p>

<br/>

<div align="center">
<table>
  <tr>
    <td align="center" width="20%"><h3>2,914</h3><sub>Indian Standards indexed</sub></td>
    <td align="center" width="20%"><h3>215</h3><sub>BIS sectors harvested</sub></td>
    <td align="center" width="20%"><h3>8</h3><sub>Indic scripts detected</sub></td>
    <td align="center" width="20%"><h3>6</h3><sub>roles, fail-closed RBAC</sub></td>
    <td align="center" width="20%"><h3>80+</h3><sub>backend tests</sub></td>
  </tr>
</table>
</div>

## 🎯 About

**Axiomora AI** helps the people who write public tenders in India cite the right Indian Standards, and it shows the evidence behind every recommendation. A procurement officer describes what they need to buy, or uploads the tender document itself. Axiomora returns a ranked list of the Bureau of Indian Standards (BIS) standards that apply, each with the reasons it was chosen and the tender passages that support it.

Getting this right by hand is hard. There are thousands of standards, editions are revised, amended or withdrawn, and some products fall under mandatory certification through Quality Control Orders. Keyword search misses tenders that describe the same product in different words, and general-purpose chatbots confidently invent IS numbers that look real.

Axiomora is built to be trustworthy first:
- Every recommendation comes from a **controlled catalogue of 2,914 standards**, found through hybrid keyword and multilingual semantic search. A tender written in Hindi or Telugu can still match English standard titles.
- A standards relationship graph adds closely related standards.
- **Deterministic rules**, not a language model, decide certification and version currency.
- Each record carries an evidence tier (verified, pending or demo), so reviewers can see how far to trust it.

A local language model can add a short prose briefing, but it is kept on a tight leash. The briefing is checked after it is written and **thrown away if it mentions any standard the search did not return**.

The rest of the workflow is covered too:
- OCR for scanned documents
- a 100-point tender completeness score
- clause drafting
- reports in PDF, DOCX, XLSX and JSON
- six user roles with role-based access, and an audit trail that records every action

The final decision always stays with an authorised human reviewer.

## 📖 Overview

### The problem

When procurement officers in Indian government departments and public-sector bodies write a tender, they have to cite the correct Indian Standards published by the Bureau of Indian Standards (BIS). This is hard to get right. There are thousands of standards, and editions get revised, amended or withdrawn. Some products also come under mandatory certification through Quality Control Orders (QCOs). Keyword search misses tenders that describe the same product in other words. A general-purpose chatbot is worse: it will confidently make up IS numbers that look plausible.

### The solution

Axiomora AI is an explainable, human-in-the-loop recommendation system for tenders. You give it a tender description or upload a tender document, and it:

1. extracts the text, using OCR for scanned pages, and pulls out structured requirements (product, quantity, intended use, testing, marking, warranty, and the standards the tender already cites)
2. finds candidate standards in a **controlled catalogue** using hybrid lexical and semantic search across languages
3. adds related standards from a **standards relationship graph**
4. applies **deterministic rules** for certification (QCO) and version currency
5. shows every result with its evidence tier, confidence, reasons, source link and highlighted tender passages
6. leaves the final decision to an authorised reviewer and records every action in an audit trail

A local language model (Qwen via Ollama) is optional and only writes prose. Its output is checked after generation and thrown away if it mentions a standard identifier that retrieval did not return.

The project was built as a student hackathon prototype. `prompt.txt` holds its full product specification.

<!-- Screenshot placeholder: dashboard analysis view -->
<!-- Screenshot placeholder: standards network graph -->

## ✨ Key Features

**Evidence model**

<table>
  <tr>
    <td width="50%" valign="top">🏷️ <b>Three evidence tiers</b> on every record:
      <ul>
        <li><code>verified</code>: a person checked it against the official BIS entry</li>
        <li><code>pending</code>: imported from an official BIS source with a real number, but not yet confirmed</li>
        <li><code>demo</code>: illustrative only and carries no standard number</li>
      </ul>
    </td>
    <td width="50%" valign="top">🔒 The seeder <b>downgrades</b> any record marked <code>verified</code> that is missing the standard number, title, source URL, source organisation or check date (<code>backend/app/seed.py</code>).</td>
  </tr>
  <tr>
    <td valign="top">📉 Unverified records are <b>capped at 0.69 confidence</b>, so they never appear as high confidence.</td>
    <td valign="top">✅ A standards expert can promote a record to verified (<code>POST /standards/{id}/verify</code>) or revoke verification (<code>POST /standards/{id}/revoke</code>). Both actions are audited and record who did them.</td>
  </tr>
</table>

**Retrieval and analysis**

<table>
  <tr>
    <td width="33%" valign="top">🔎 <b>Hybrid retrieval</b><br/>SQL <code>ILIKE</code> keyword matching combined with local multilingual embeddings (fastembed / ONNX, <code>paraphrase-multilingual-MiniLM-L12-v2</code>, falling back to <code>BAAI/bge-small-en-v1.5</code>). If no embedding model loads, it falls back to lexical-only search.</td>
    <td width="33%" valign="top">🌐 <b>Cross-lingual search</b><br/>A Hindi or Telugu tender can match English catalogue titles. The language detector recognises Devanagari, Telugu, Tamil, Bengali, Gujarati, Gurmukhi, Kannada and Malayalam scripts.</td>
    <td width="33%" valign="top">🕸️ <b>Graph expansion</b><br/>One-hop traversal of <code>StandardRelationship</code> edges (<code>references</code>, <code>tested_by</code>, <code>safety</code>, <code>installation</code>, <code>terminology</code>) pulls in allied standards and labels why each was included.</td>
  </tr>
  <tr>
    <td valign="top">⚖️ <b>Deterministic QCO check</b><br/>A certification requirement is raised only when the QCO is verified, already in force, matches the product keyword, and no export exemption applies.</td>
    <td valign="top">🕰️ <b>Version and currency checks</b><br/>Flags revised or withdrawn records and names their replacement, lists amendments, and warns when the tender itself cites an outdated standard.</td>
    <td valign="top">🛡️ <b>Guardrail</b><br/>When no candidate passes the relevance floor, it returns <i>"No verified recommendation found. Expert review is required."</i> and shows the nearest catalogue records, clearly marked as not recommendations.</td>
  </tr>
</table>

**Documents and outputs**

<table>
  <tr>
    <td width="33%" valign="top">📄 <b>Document ingestion</b><br/>Digital PDF (PyMuPDF, with pdfplumber for tables), DOCX, XLSX, TXT, PNG and JPEG, up to 20 MB by default. Scanned pages go to local Tesseract OCR, and each OCR pass gets a quality score. If Tesseract is missing, the document is marked <code>ocr_required</code> instead of returning empty text.</td>
    <td width="33%" valign="top">🔍 <b>Clause traceability</b><br/>Highlights the exact tender passages that produced each match.</td>
    <td width="33%" valign="top">💯 <b>Specification scorecard</b><br/>A deterministic 100-point completeness check of the tender (product, quantity, cited standards, testing, certification, environment, warranty, delivery), graded <i>ready</i>, <i>needs work</i> or <i>incomplete</i>, with a concrete fix for each gap.</td>
  </tr>
  <tr>
    <td valign="top">✍️ <b>Clause drafting</b><br/>A deterministic template that cites only retrieved records with real numbers. The LLM may optionally polish the wording, and the same identifier check applies.</td>
    <td valign="top">📤 <b>Reports</b><br/>Export each analysis as JSON, PDF, DOCX or XLSX.</td>
    <td valign="top">📊 <b>Analytics</b><br/>Tier counts, tenders by language, most-used standards, top BIS sectors, and a currency watchlist (superseded, not current, or validity expiring within 180 days).</td>
  </tr>
</table>

**Access, interface and data**

<table>
  <tr>
    <td width="33%" valign="top">👥 <b>Access control</b><br/>JWT (HS256) with Argon2 password hashing and a role-to-permission matrix (six roles, six permissions) enforced on every endpoint. Unknown roles are denied all permissions.</td>
    <td width="33%" valign="top">🖥️ <b>Dashboard</b><br/>A Next.js app with views for overview, analysis, standards catalogue, network graph, analytics, reports and audit history. The interface comes in 10 languages. English, Hindi, Telugu and Tamil are complete; the other six cover the landing and navigation layer.</td>
    <td width="33%" valign="top">📚 <b>Bundled catalogue</b><br/>34 curated records (<code>backend/app/data/catalogue.json</code>) and 2,880 standards harvested from the public BIS catalogue (<code>backend/app/data/bis_harvest.json</code>), 2,914 records in total.</td>
  </tr>
</table>

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,py,fastapi,postgres,sqlite,docker,vercel,cloudflare,powershell&theme=dark" alt="Tech stack icons"/>
</p>

| Layer | Technology |
|---|---|
| Frontend | Next.js `^15.1.3`, React `^19.0.0`, TypeScript `^5.7.2`, Tailwind CSS `^3.4.17`, lucide-react, Radix Tooltip |
| Backend API | FastAPI `0.115.12`, Uvicorn `0.34.2`, Pydantic Settings `2.9.1` |
| Database / ORM | SQLAlchemy `2.0.40`; SQLite by default, PostgreSQL through `psycopg[binary] 3.2.6` (Compose uses the `pgvector/pgvector:pg16` image) |
| Migrations | Alembic `1.15.2` (the initial revision runs `create_all`) |
| Auth | PyJWT `2.10.1`, pwdlib\[argon2\] `0.2.1` |
| Embeddings | fastembed `0.8.0` (ONNX runtime, CPU, no PyTorch) |
| Local LLM (optional) | Ollama + `qwen2.5:7b` (configurable), called over HTTP with httpx `0.28.1` |
| Document processing | PyMuPDF `1.25.5`, pdfplumber `0.11.6`, python-docx `1.1.2`, openpyxl `3.1.5`, pytesseract `0.3.13` + Tesseract binary |
| Reports | reportlab `4.3.1`, python-docx, openpyxl |
| Testing | pytest `8.3.5` |
| Containers / hosting | Docker (Node 22 Alpine, Python 3.13 slim), Docker Compose, Vercel config for the dashboard |

## 🧩 Architecture

```mermaid
flowchart LR
    subgraph Browser
        UI[Next.js dashboard<br/>app/page.tsx + components]
    end

    UI -- "/api/v1/*" --> RW[Next.js rewrite<br/>next.config.mjs]
    RW --> API[FastAPI<br/>backend/app/main.py]

    subgraph Backend
        API --> AUTH[security.py<br/>JWT + RBAC]
        API --> DOC[documents.py<br/>PDF/DOCX/XLSX/TXT/image + OCR]
        DOC --> REQ[requirements.py + subject.py<br/>language, product, requirements]
        REQ --> RET[recommendation.py<br/>hybrid retrieval + ranking]
        RET --> EMB[embeddings.py<br/>fastembed multilingual]
        RET --> GRAPH[graph expansion<br/>StandardRelationship edges]
        GRAPH --> RULES[QCO rule engine<br/>versions.py currency checks]
        RULES --> OUT[scorecard / traceability /<br/>summary / reports / drafting]
        OUT -. optional .-> LLM[explanation.py<br/>Ollama briefing + validator]
    end

    API <--> DB[(SQLite or PostgreSQL<br/>standards, tenders, audit)]
    LLM <-. HTTP .-> OLLAMA[Ollama<br/>qwen2.5]
    SEED[catalogue.json +<br/>bis_harvest.json] -- seeded at startup --> DB

    classDef web fill:#1E88E5,stroke:#0B3D91,stroke-width:2px,color:#ffffff
    classDef core fill:#0B3D91,stroke:#FF9933,stroke-width:2px,color:#ffffff
    classDef ai fill:#FF9933,stroke:#0B3D91,stroke-width:2px,color:#1A1A1A
    classDef data fill:#138808,stroke:#FF9933,stroke-width:2px,color:#ffffff
    class UI,RW web
    class API,AUTH,DOC,REQ,RET,EMB,GRAPH,RULES,OUT core
    class LLM,OLLAMA ai
    class DB,SEED data
    style Browser fill:#1E88E51A,stroke:#1E88E5,stroke-width:2px,color:#1E88E5
    style Backend fill:#FF99331A,stroke:#FF9933,stroke-width:2px,color:#1E88E5
```

**How a request flows**

1. The browser calls relative `/api/v1/...` URLs. `next.config.mjs` forwards `/api/*` to `MANAKSETU_API_ORIGIN` (default `http://127.0.0.1:8000`), so one origin serves both the dashboard and the API. Setting `NEXT_PUBLIC_API_URL` overrides this when the API runs on a different host.
2. On startup the API creates the tables, adds a few missing columns to older SQLite files, seeds demo users and the curated catalogue, imports the BIS harvest (computing embeddings for new records), and warms the Ollama model in a background thread.
3. `POST /tenders/analyse` (or the upload variant) runs this chain: language detection → requirement extraction → hybrid retrieval → graph expansion → QCO and currency checks → scorecard and at-a-glance summary. It then saves the recommendations and an audit entry.
4. The dashboard fetches the LLM briefing in a **separate** request (`GET /tenders/{id}/briefing`). A slow or missing model therefore never delays the results.

## 📂 Project Structure

<details>
<summary><b>📂 Full project tree</b></summary>

```text
manaksetu/
├── app/                              # Next.js App Router frontend
│   ├── page.tsx                      # Main dashboard (views, i18n strings, network graph, analysis UI)
│   ├── layout.tsx                    # Root layout and fonts
│   ├── globals.css                   # Design system styles
│   └── components/
│       ├── analytics.tsx             # Analytics + currency watchlist view
│       ├── catalogue.tsx             # Paged standards browser + expert verification
│       ├── charts.tsx                # Hand-rolled bar/tier/meter chart primitives
│       ├── draft.tsx                 # Draft tender clauses panel
│       ├── history.tsx               # Past analyses + audit trail
│       └── scorecard.tsx             # Specification scorecard panel
├── lib/api.ts                        # Typed API client (token stored in localStorage)
├── backend/
│   ├── app/
│   │   ├── main.py                   # FastAPI app, startup lifecycle, all endpoints
│   │   ├── config.py                 # Settings (env vars), JWT secret policy
│   │   ├── security.py               # Password hashing, JWT, role -> permission matrix
│   │   ├── models.py                 # SQLAlchemy models
│   │   ├── schemas.py                # Pydantic request/response models
│   │   ├── seed.py                   # Seeds demo users + curated catalogue (verification rule enforced)
│   │   ├── bis_import.py             # Imports bis_harvest.json as "pending" records
│   │   ├── data/
│   │   │   ├── catalogue.json        # 34 curated records, relationships, QCOs
│   │   │   └── bis_harvest.json      # 2,880 records harvested from the public BIS catalogue
│   │   └── services/
│   │       ├── recommendation.py     # Hybrid retrieval, scoring, graph expansion, QCO rules
│   │       ├── embeddings.py         # fastembed semantic index (lazy, safe fallback)
│   │       ├── explanation.py        # Ollama briefing + identifier/claim validator
│   │       ├── drafting.py           # Deterministic clause template + validated LLM polish
│   │       ├── documents.py          # Text/table extraction, OCR with quality scoring
│   │       ├── requirements.py       # Language detection, structured requirement extraction
│   │       ├── subject.py            # Finds the tender's stated subject line
│   │       ├── versions.py           # Supersession / amendment / outdated-citation checks
│   │       ├── scorecard.py          # Deterministic specification completeness score
│   │       ├── traceability.py       # Evidence spans with character offsets
│   │       ├── summary.py            # Deterministic "document at a glance"
│   │       ├── reports.py            # JSON / PDF / DOCX / XLSX report builders
│   │       └── vocabulary.py         # Shared stop-word list
│   ├── alembic/ + alembic.ini        # Migration scaffolding
│   ├── scripts/harvest_bis.py        # Refreshes bis_harvest.json from the public BIS catalogue
│   ├── tests/                        # Pytest suite (10 modules) + sample tender fixture
│   ├── requirements.txt
│   ├── Dockerfile                    # API image (Tesseract included, LLM off)
│   └── .env.example
├── compose.yaml                      # db (pgvector), backend, frontend; optional neo4j / ollama profiles
├── Dockerfile                        # Frontend image (pnpm build)
├── vercel.json, .vercelignore        # Dashboard-only Vercel deployment
├── start-demo.ps1                    # Windows one-command launcher
├── go-public.ps1                     # Supervised Cloudflare / ngrok tunnel for the dashboard
├── RUNNING.md, DEPLOY.md             # Detailed run and deployment guides
└── prompt.txt                        # Full product specification
```

</details>

## 🚀 Getting Started

> [!NOTE]
> The codebase, environment variables and the app's own UI still use the original name `manaksetu`/ManakSetu.

### Prerequisites

| Requirement | Needed for | Notes |
|---|---|---|
| Python 3.13 (the version the Dockerfile uses) | API | Required |
| Node.js 22 (the version the Dockerfile uses) | Dashboard | Required |
| [Ollama](https://ollama.com) + `qwen2.5:7b` | Prose briefing, clause polishing | Optional. Without it, everything else still works. |
| [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) | Scanned PDFs and images | Optional. Without it, scans are reported as `ocr_required` or unreadable. |
| Docker Desktop | Compose stack | Optional |

> [!NOTE]
> On first analysis the embedding model (about 220 MB) downloads into `backend/.model-cache`. The first API start also embeds the 2,880 harvested records, which can take a few minutes.

### 1. Backend

```bash
python -m venv backend/.venv

# Windows
backend/.venv/Scripts/python.exe -m pip install -r backend/requirements.txt
# macOS / Linux
backend/.venv/bin/python -m pip install -r backend/requirements.txt

cd backend
# Windows: .venv/Scripts/python.exe -m uvicorn app.main:app --reload
.venv/bin/python -m uvicorn app.main:app --reload
```

> [!IMPORTANT]
> Run the API from inside `backend/`. Settings are read from `.env` in the current directory, and the default SQLite file (`./manaksetu.db`) is created there.

### 2. Frontend

```bash
npm install
npm run dev
```

| | URL |
|---|---|
| Dashboard | http://localhost:3000 |
| API | http://localhost:8000 |
| OpenAPI docs | http://localhost:8000/docs |

### 3. Optional services

```bash
ollama pull qwen2.5:7b          # ~4.7 GB; qwen2.5:3b is smaller
```

### One-command launcher (Windows)

```powershell
powershell -ExecutionPolicy Bypass -File start-demo.ps1
```

The script expects `backend/.venv` to exist already. It then:
- writes a random `JWT_SECRET` to `backend/.env` if that file is missing
- frees ports 3000 and 8000
- starts Ollama if it is installed
- launches the API and the dashboard, and waits until both respond

| Flag | Effect |
|---|---|
| `-Fresh` | Delete `.next` and `backend/manaksetu.db` before starting |
| `-SkipModel` | Don't start Ollama |
| `-SkipWeb` | Start only the API, leaving port 3000 free |
| `-Public` | Also open Cloudflare quick tunnels (needs `cloudflared`) |

`go-public.ps1` publishes the running dashboard through a supervised Cloudflare quick tunnel, or `-Ngrok <domain>` for a reserved ngrok domain. It restarts the tunnel if it drops.

### Docker Compose

```bash
docker compose up --build
# optional profiles
docker compose --profile ai --profile graph up --build
```

This starts PostgreSQL (`pgvector/pgvector:pg16`), the API on `:8000` and the dashboard on `:3000`. The `ai` profile adds an `ollama` container. The `graph` profile adds Neo4j Community, but the application code does not use Neo4j yet; the graph currently lives in PostgreSQL or SQLite tables.

> [!NOTE]
> The dashboard proxies `/api/*` to `MANAKSETU_API_ORIGIN`, which defaults to `http://127.0.0.1:8000`. Next.js resolves that rewrite, and any `NEXT_PUBLIC_*` value, at **build** time. If the containerised dashboard cannot reach the API, check that the frontend image was built with an API origin it can actually reach.

### Environment variables

Copy `backend/.env.example` to `backend/.env` and adjust it. **Never commit real values.** The example's `DATABASE_URL` uses the Compose hostname `db`. For a plain local run, remove that line to use SQLite, or point it at your own PostgreSQL server.

```dotenv
# backend/.env
ENVIRONMENT=development            # anything else requires a real JWT_SECRET
DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<db>   # omit for SQLite
JWT_SECRET=<random string, at least 32 chars>
JWT_ALGORITHM=HS256
ACCESS_TOKEN_MINUTES=60
UPLOAD_DIR=./data/uploads
MAX_UPLOAD_MB=20
CORS_ORIGINS=http://localhost:3000
SEED_DEMO_USERS=true               # set false for any shared deployment
DEMO_USER_EMAIL=<officer email>
DEMO_USER_PASSWORD=<demo password>
ENABLE_LLM_EXPLANATIONS=true
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5:7b
OLLAMA_TIMEOUT_SECONDS=120
```

<details>
<summary><b>⚙️ All environment variables (backend and frontend)</b></summary>

**Backend** (`backend/app/config.py` and services)

| Variable | Default | Purpose |
|---|---|---|
| `ENVIRONMENT` | `development` | Any value other than `development`, `dev`, `local` or `test` makes the API refuse to start without a valid `JWT_SECRET`. |
| `DATABASE_URL` | `sqlite:///./manaksetu.db` | SQLAlchemy URL (SQLite or `postgresql+psycopg://…`). |
| `JWT_SECRET` | *(none)* | Must be at least 32 characters and not a known placeholder. If unset in development, a random secret is generated each start, so sessions end on restart. |
| `JWT_ALGORITHM` | `HS256` | JWT signing algorithm. |
| `ACCESS_TOKEN_MINUTES` | `60` | Token lifetime. |
| `UPLOAD_DIR` | `./data/uploads` | Where uploaded tenders are stored. |
| `MAX_UPLOAD_MB` | `20` | Upload size limit. |
| `CORS_ORIGINS` | `http://localhost:3000,http://127.0.0.1:3000` | Comma-separated allowed origins. |
| `CORS_ORIGIN_REGEX` | `https://[a-z0-9-]+\.vercel\.app` | Additional allowed origins (Vercel previews). |
| `SEED_DEMO_USERS` | `true` | Seeds the demo accounts. |
| `DEMO_USER_EMAIL` / `DEMO_USER_PASSWORD` | see `config.py` | Demo officer credentials; the same password is used for all demo accounts. |
| `ENABLE_LLM_EXPLANATIONS` | `true` | Turns the Ollama briefing and clause polishing on or off. |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama endpoint. |
| `OLLAMA_MODEL` | `qwen2.5:7b` | Model name. |
| `OLLAMA_TIMEOUT_SECONDS` | `120` | Per-request timeout. |
| `OLLAMA_KEEP_ALIVE` | `30m` | How long Ollama keeps the model loaded. |
| `OLLAMA_WARM_ON_STARTUP` | `true` | Preloads the model in a background thread. |
| `TESSERACT_CMD` | *(auto)* | Explicit path to the Tesseract binary. Otherwise the API checks `PATH` and common install locations. |
| `MANAKSETU_MODEL_CACHE` | `backend/.model-cache` | Where the embedding model is cached. |

**Frontend**

| Variable | Default | Purpose |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | `/api/v1` | Absolute API base URL for split deployments (must be `https` when the dashboard is served over `https`). |
| `MANAKSETU_API_ORIGIN` | `http://127.0.0.1:8000` | Target of the `/api/*` rewrite. |
| `MANAKSETU_DIST_DIR` | `.next` | Alternative build directory, so you can run a verification build without disturbing a running dev server. |

</details>

## 💻 Usage

### Demo accounts

With `SEED_DEMO_USERS=true`, three local demo accounts are seeded, all sharing the configured demo password (see `backend/app/config.py` or `RUNNING.md`):

| Email | Role | Permissions |
|---|---|---|
| `officer@manaksetu.gov.in` | `procurement_officer` | read, create tenders, review, export, audit |
| `expert@manaksetu.gov.in` | `standards_expert` | read, review, export, audit, **verify standards** |
| `supplier@example.in` | `supplier` | read only; review, export and audit return **403** |

The dashboard signs in automatically as the demo officer if those accounts exist. You can switch roles from the profile chip.

### Example tender descriptions

The existing project docs suggest these inputs:

| Input | What to look for |
|---|---|
| `Purchase 1,000 industrial safety helmet units for construction workers with impact testing and permanent marking.` | IS 2925:1984 as primary (`verified`), with a mandatory-certification flag from the 2023 helmet QCO. |
| `Procurement of head protection gear for labourers working at elevated building sites.` | The same standard, even though the word "helmet" never appears (semantic match). |
| `औद्योगिक सुरक्षा हेलमेट निर्माण श्रमिकों के लिए खरीद` | A Hindi query matching an English-titled standard. |
| `Supply of 500 tonnes ordinary portland cement for structural concrete works.` | A real IS number shown as *pending* ("needs checking"). |
| `Procurement of artisanal sourdough starter cultures for the canteen.` | Zero recommendations and the guardrail message. |

### API endpoints

All routes are prefixed with `/api/v1`. Interactive docs are at `/docs`.

<details>
<summary><b>🔌 Full endpoint table (22 routes)</b></summary>

| Method | Path | Permission | Description |
|---|---|---|---|
| GET | `/health` | public | Health and database check |
| POST | `/auth/login` | public | JSON login, returns a bearer token |
| POST | `/auth/token` | public | OAuth2 password-form login |
| GET | `/auth/me` | authenticated | Current user and their permissions |
| GET | `/dashboard` | authenticated | Headline counts |
| GET | `/standards` | `tender:read` | Paged catalogue with filters `q`, `tier`, `sector`, `page`, `page_size` (max 100) |
| GET | `/standards/{id}` | `tender:read` | Full record detail, amendments, linked count, QCOs |
| GET | `/standards/{id}/network` | `tender:read` | Nodes and edges for the relationship graph |
| POST | `/standards/{id}/verify` | `standard:verify` | Promote a record to `verified` (audited) |
| POST | `/standards/{id}/revoke` | `standard:verify` | Revoke verification with a reason (audited) |
| GET | `/categories` | `tender:read` | Categories with record and verified counts |
| GET | `/tenders` | `tender:read` | Latest 100 tenders |
| POST | `/tenders/analyse` | `tender:create` | Analyse a typed description (`title`, `description`, `language`) |
| POST | `/tenders/upload` | `tender:create` | Upload a file without analysing it |
| POST | `/tenders/upload/analyse` | `tender:create` | Upload and analyse a PDF, DOCX, XLSX, TXT, PNG or JPEG file |
| GET | `/tenders/{id}` | `tender:read` | Replay a saved analysis |
| GET | `/tenders/{id}/briefing` | `tender:read` | Generate the validated LLM briefing |
| POST | `/tenders/{id}/draft` | `tender:create` | Draft tender clauses |
| POST | `/tenders/{id}/review` | `review:submit` | Record a decision: `approved`, `rejected` or `expert_review` |
| GET | `/tenders/{id}/report/{format}` | `report:export` | Download the report as `json`, `pdf`, `docx` or `xlsx` |
| GET | `/analytics/overview` | `tender:read` | Aggregates and the currency watchlist |
| GET | `/audit` | `audit:read` | Audit trail with actor details (`action` filter, `limit` up to 500) |

</details>

**Roles → permissions** (`backend/app/security.py`)

| Role | read | create | review | export | audit | verify |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| `procurement_officer` | ✓ | ✓ | ✓ | ✓ | ✓ | |
| `technical_evaluator` | ✓ | | ✓ | ✓ | ✓ | |
| `standards_expert` | ✓ | | ✓ | ✓ | ✓ | ✓ |
| `department_admin` | ✓ | | | ✓ | ✓ | |
| `system_admin` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `supplier` | ✓ | | | | | |

## 🧠 How It Works

### Ranking (`backend/app/services/recommendation.py`)

- **Query terms**: stop words and tender boilerplate are removed. The remaining words are weighted by how rare they are among catalogue titles (damped IDF), and at most 80 terms are kept. For documents longer than 4,000 characters, the most distinctive terms are embedded instead of the opening page.
- **Relevance** = `0.45 × semantic + 0.35 × lexical`. Semantic is the cosine similarity of the embeddings. Lexical is the fraction of query terms found in the title or scope.
- **Trust multiplier** = `1 + 0.30 (if verified) + 0.08 (if a check date exists)`. It multiplies relevance rather than adding to it, so being verified cannot make a weak match look strong.
- **Caps and filters**:
  - scores are capped at 0.99, and unverified records at **0.69**
  - a candidate must reach a semantic similarity of **0.52** (when a vector exists) unless the tender cites its IS number explicitly
  - demo records always rank below records with real numbers
- **Confidence levels**: high ≥ 0.80, medium ≥ 0.60, otherwise low.
- **Graph expansion**: one-hop edges from the primary standard re-label existing candidates or add linked records at 0.85 × the primary's score.

The weights are untuned starting values, as the code comments note.

### Hallucination guard (`backend/app/services/explanation.py`)

The model gets only the retrieved records, each labelled with its tier and the rule engine's certification verdict. After generation, a regular expression finds every `IS …` identifier in the output. If any identifier is not among the retrieved or already-cited numbers, **the whole explanation is discarded**. It is also discarded if it claims mandatory certification that the rule engine did not confirm. Clause polishing in `drafting.py` uses the same validator. `backend/tests/test_explanation.py` covers this with Ollama stubbed out.

### Document reading (`backend/app/services/documents.py`)

- PyMuPDF reads the text layer.
- pdfplumber extracts tables from the first 25 pages.
- Pages without text are rendered at 300 DPI and OCR'd with Tesseract, limited to 40 pages and 90 seconds. Each OCR pass gets a confidence score and a quality label, which are stored with the tender.
- Very long documents are sampled down to 600,000 characters.

### Refreshing the BIS harvest

```bash
backend/.venv/Scripts/python.exe backend/scripts/harvest_bis.py            # --delay <seconds> to slow it down
```

The script queries the public BIS catalogue service (215 sectors) and rewrites `backend/app/data/bis_harvest.json`. On the next start, standards not already in the database are imported as `pending`.

## 🧪 Testing

```bash
cd backend
.venv/Scripts/python.exe -m pytest      # Windows
.venv/bin/python -m pytest              # macOS / Linux
```

The suite has 10 modules (`backend/tests/`) covering:
- auth and RBAC
- the secret policy
- seeding rules
- requirement extraction
- retrieval and the graph
- version checks
- document extraction and the OCR handoff
- report generation
- the LLM validator

To check the frontend production build without overwriting a running dev server's `.next`:

```bash
MANAKSETU_DIST_DIR=.next-verify npm run build
```

## 🚢 Deployment

See [`DEPLOY.md`](DEPLOY.md) for details. In short:
- **Dashboard**: deploy to Vercel (`vercel.json`, region `bom1`). `.vercelignore` excludes `backend/`. Set `NEXT_PUBLIC_API_URL=https://<api-host>/api/v1`.
- **API**: run it on your own machine behind a tunnel (`start-demo.ps1 -Public -SkipWeb`), or deploy `backend/Dockerfile` to a container host with about 2 GB RAM. In that case set `ENVIRONMENT=production`, a real `JWT_SECRET`, a managed PostgreSQL `DATABASE_URL`, `CORS_ORIGINS`, and `ENABLE_LLM_EXPLANATIONS=false`. Also set `SEED_DEMO_USERS=false` for any shared deployment.

> [!CAUTION]
> **Demo accounts are seeded by default (`SEED_DEMO_USERS=true`), and the dashboard automatically signs in as the demo officer when they exist.** Their credentials are public in the source code. For **any** public or shared deployment, including Vercel, a container host, or a tunnel opened with `-Public` or `go-public.ps1`, set `SEED_DEMO_USERS=false` on a fresh database (the flag stops seeding; it does not delete accounts that already exist) and run with `ENVIRONMENT=production` and a real `JWT_SECRET`.

## 🧭 Known Limitations & Future Work

These are documented in the code and the existing docs:

- **Data:**
  - Only **IS 2925:1984** and its 2023 helmet QCO are officer-verified.
  - The other curated records are either demo records or imported (`pending`).
  - The superseded record and amendment data used to demonstrate version checks are demo data.
- **Schema and migrations:**
  - Embeddings are stored as a JSON column and compared in Python. Moving them to a pgvector column is the stated upgrade path, even though Compose already uses the pgvector image.
  - The relationship graph lives in relational tables. The Neo4j Compose profile is not wired into the code.
  - The single Alembic revision runs `Base.metadata.create_all`, and a small startup routine adds missing columns. A model change may require recreating the database.
- **Ranking:**
  - Weights and the 0.52 relevance floor are untuned. They were measured against this catalogue only.
  - The quality targets in `prompt.txt` have not been evaluated against an expert-labelled dataset.
- **OCR:** only Tesseract is supported; PaddleOCR is not implemented.
- **Interface languages:** six of the ten languages cover only the landing and navigation strings and fall back to English elsewhere.

## 🤝 Contributing

Contributions are welcome:

1. Fork the repository and create a feature branch.
2. Keep the core rule intact: **no code path may produce a standard identifier that retrieval did not return**, and only deterministic code may claim a certification requirement.
3. Add or update tests in `backend/tests/` and run `pytest` before opening a pull request.
4. To add a real standard to `catalogue.json`, fill in every field required for `verified` from an official BIS source. Otherwise leave it `pending` or `demo` (see the `_README` block at the top of that file).

## 📜 License

No license specified. The repository has no LICENSE file, so default copyright applies.

## 👤 Author

**Rohit Munnuru**: [github.com/RohitMunnuru9](https://github.com/RohitMunnuru9)

<br/>

<p align="center">
  Built with ❤️ by <a href="https://github.com/RohitMunnuru9"><b>Rohit Munnuru</b></a><br/>
  <sub>If this project helped or impressed you, drop a ⭐ — it really helps!</sub>
</p>
<p align="center"><a href="#readme-top">⬆ Back to top</a></p>
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF9933,100:0B3D91&height=120&section=footer" width="100%" alt=""/>
</p>
