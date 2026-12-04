# STOREGUARD AI — Multilingual Retail Incident Intelligence & Early Warning System

Built for **ZENITH 2K26** (Problem Statement **RT-05**: *"Turning Store Chatter Into Action: The Voice-of-Store Engine"*).

STOREGUARD AI is a full-stack retail operational intelligence platform that ingests omnichannel, multilingual feedback (Online Reviews, In-App Feedback, Store Staff Shift Notes, Call-Centre Tickets, and Live Customer Portal submissions), runs a 6-stage AI processing pipeline, links cross-channel reports into deduplicated incidents, detects store-normalized emerging spikes, proposes evidence-backed root cause hypotheses, routes department tasks, tracks verified resolution, and exports executive weekly regional PDF briefs.

---

## Architecture Overview

- **Frontend:** React 18, Vite, TypeScript, Tailwind CSS, React Router, Recharts, Lucide React, Axios
- **Backend:** Python 3.12, FastAPI, Pydantic, SQLAlchemy, Alembic, ReportLab
- **Database:** SQLite (`backend/storeguard.db`) by default; PostgreSQL-compatible SQLAlchemy models and Alembic migrations
- **AI / Processing Engine (`backend/app/ml/`):**
  1. **Text Cleaning:** Preserves raw `original_text` immutably while storing `cleaned_text` separately (emoji semantic tags, punctuation/whitespace normalization, typo normalization, truncation detection).
  2. **Language Handling:** Detects English, Hinglish, Transliterated Tamil, Transliterated Marathi, Devanagari/Tamil scripts, and Code-Mixed text without silently discarding or overwriting original text.
  3. **Issue Classification:** Supports 30 configurable retail operational issue categories mapped to owning departments, using a TF-IDF + Logistic Regression baseline (`tfidf-logreg-v1`) when trained on labelled data and a transparent `rule-based-fallback-v1` when unlabelled.
  4. **Severity Detection Policy:** Independent safety policy rule automatically classifies mentions of **allergens, hygiene/pests, physical safety, and staff misconduct** as `High` severity regardless of volume or ML output—explicitly flagged as requiring urgent human verification rather than claiming proven fact.
  5. **Actionability Detection:** Distinguishes concrete operational issues from generic remarks, routing uncertain predictions (`needs_human_review = True`) for human review.
  6. **Incident Deduplication & Linking:** Combines store ID matching, time proximity, issue category, TF-IDF cosine similarity, and retail domain concept overlap across channels (e.g., linking `"ice cream melted"` review with `"freezer not cooling"` staff shift note).

---

## Project Structure

```
storeguard-ai/
├── frontend/                  # React + Vite + TypeScript + Tailwind CSS UI
│   ├── src/
│   │   ├── components/        # Status badges, IncidentDetailModal (timeline & verification)
│   │   ├── context/           # AuthContext (JWT session state)
│   │   ├── layouts/           # Public CustomerLayout & Dark-Navy DashboardLayout
│   │   ├── pages/             # Customer Portal + Login + 10 Management Dashboard pages
│   │   ├── services/          # Axios API client
│   │   └── types/             # Shared TypeScript interfaces
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── api/               # Auth, Feedback, Dashboard, Incidents, Intelligence, Admin/Import
│   │   ├── core/              # Settings & JWT/bcrypt security helpers
│   │   ├── database/          # SQLAlchemy engine & session setup
│   │   ├── ml/                # Cleaner, language detector, classifier, severity policy, deduplicator
│   │   ├── models/            # 17 relational SQLAlchemy tables
│   │   ├── schemas/           # Pydantic request/response contracts
│   │   ├── services/          # Early Warning Engine, Root Cause Detective, Store Health, PDF Reports, Seed
│   │   └── main.py            # FastAPI entrypoint
│   ├── migrations/            # Alembic migrations
│   ├── tests/                 # End-to-end pytest integration suite
│   ├── evaluate.py            # Model & incident detection evaluation CLI
│   └── requirements.txt
├── data/
│   ├── demo/                  # Sample CSV for testing import workflow
│   └── uploads/               # Runtime CSV upload staging (gitignored)
└── reports/                   # Generated report directory
```

---

## Setup & Local Execution

### 1. Backend Setup

```powershell
cd backend
.\venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

On first startup, the backend automatically seeds regions, 5 stores (`CBE-01`, `CBE-02`, `TPR-01`, `ERO-01`, `MAA-01`), 5 departments, 30 configurable issue categories, demo accounts, and clearly labelled `DEMO DATA` across all 4 channels.

### 2. Frontend Setup

```powershell
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser:
- **Customer Portal:** `http://localhost:5173/` (Home, About, Submit Feedback, Track Feedback — no login required)
- **Management Portal:** `http://localhost:5173/login`

---

## Demo Management Accounts

All seeded accounts are for demonstration only. Do not use these credentials in production.

| Role | Scope | Email | Password |
| :--- | :--- | :--- | :--- |
| **Administrator** | System-wide + CSV Import + Settings | `admin@storeguard.demo` | `Admin@2026!` |
| **Regional Manager** | Tamil Nadu West Region | `regional.tnw@storeguard.demo` | `Region@2026!` |
| **Store Manager** | Store `CBE-01` only | `manager.cbe01@storeguard.demo` | `Store@2026!` |
| **Department Team Member** | Store Operations Queue | `ops.team@storeguard.demo` | `Team@2026!` |
| **Department Team Member** | Merchandising Queue | `merch.team@storeguard.demo` | `Team@2026!` |
| **Department Team Member** | Human Resources Queue | `hr.team@storeguard.demo` | `Team@2026!` |

---

## Running Tests & Evaluation

### Integration & Workflow Tests (`pytest`)
```powershell
cd backend
.\venv\Scripts\pytest.exe -v
```

### Model Evaluation CLI (`evaluate.py`)
Evaluate against any labelled hackathon CSV dataset (supports precision, recall, F1, macro-F1, escalated issue precision, and optional deduplication pairs):
```powershell
cd backend
.\venv\Scripts\python.exe evaluate.py --csv ..\data\demo\sample_hackathon_demo.csv --text-col feedback_text --category-col category_hint --no-train
```
