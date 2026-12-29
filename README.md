# 🛡️ Enterprise Technical SOP & Architecture Assistant

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.3-646CFF?logo=vite&logoColor=white)
![Groq](https://img.shields.io/badge/AI-Groq%20%7C%20Gemini-orange?logo=data:image/svg+xml;base64,)

An AI-powered **Enterprise Technical SOP & Architecture Assistant** built with **FastAPI**, **React**, and **Hybrid RAG**. It helps engineering and operations teams manage technical documentation, ask grounded questions with verifiable citations, understand software architectures, detect cross-document conflicts, analyze change impact, investigate root causes, and evaluate RAG retrieval quality.

---

## ✨ Key Features

- **📚 Enterprise Document Management**: Organize technical documents with `doc_type` (`SOP`, `Architecture`, `Technical Guide`, `Runbook`, `Other`), `doc_version`, and `system_name` metadata and filterable Knowledge Base views.
- **📄 Multi-Format Document Upload**: Supports **PDF, DOCX, PPTX, TXT**, plus multimodal image/diagram uploads (**PNG, JPG, JPEG, WEBP**) with Gemini Vision analysis and graceful OCR fallback.
- **🎯 Automatic Topic Extraction**: Extracts structured topics, subtopics, key definitions, principles, and page references into the **Document Insights** view.
- **💬 AI Assistant Q&A with Source Citations**: Grounded multi-document Q&A with Markdown formatting, `[N]` inline citations, expandable excerpts, SQLite-backed chat history (Rename, Delete, Branch), and direct `.pdf` export.
- **📋 Intelligent SOP Analysis**: Generates executive summaries, ordered procedures, rules & approval thresholds, roles & responsibilities, and risk/compliance insights with direct PDF export.
- **🏗️ Software Architecture Understanding & Diagram Generation**: Extracts system overviews, components, APIs, databases, workflows, dependencies, and renders a tiered SVG architecture diagram with PDF export.
- **⚠️ Cross-Document Technical Conflict Detection**: Compares two or more documents to detect API, database, authentication, business rule, architecture, configuration, and workflow contradictions with severity levels and AI resolution recommendations.
- **🔄 Change Impact Analysis**: Evaluates proposed technical changes across indexed documents to identify affected components, dependency chains, recommended actions, and regression tests.
- **🔎 Technical Root Cause Investigation**: Investigates reported technical problems, separates `Documented Fact` from `AI Hypothesis` and `Unverified` items, maps investigation flows, and recommends troubleshooting steps.
- **📊 RAG Evaluation & Optimization**: Benchmarks FAISS, BM25Okapi, and Hybrid RRF (Precision@K, Recall@K, MRR, NDCG, and latency) against a 22-question ground-truth dataset.
- **📈 Enterprise Dashboard**: Live metrics for Total Documents, Indexed & Ready Documents, Documents Processing (auto-refreshing), Searchable Chunks, Document Distribution, and Quick Access navigation.

---

## 🛠️ Technology Stack

### Backend 🐍
| Layer | Technology |
|---|---|
| Framework | Python 3.12, FastAPI, Uvicorn |
| Database | SQLite + SQLAlchemy Async (`aiosqlite`) |
| AI Providers | Groq (`qwen/qwen3.8-27b`) · Google Gemini (`gemini-3.5-flash-lite`) with automatic fallback |
| RAG | FAISS (`faiss-cpu`) + BM25Okapi (`rank-bm25`) + Reciprocal Rank Fusion (RRF) |
| Embeddings | `sentence-transformers` (`all-MiniLM-L6-v2`) |
| Document Parsing | `PyPDF2`, `python-docx`, `python-pptx`, `Pillow` |
| Validation | Pydantic v2 + `pydantic-settings` |

### Frontend ⚛️
| Layer | Technology |
|---|---|
| Framework | React 18, Vite 5 |
| Styling | Custom dark enterprise CSS system (navy, blue, purple, cyan) |
| PDF Export | Zero-dependency client-side PDF 1.4 generators (direct download, no print preview) |
| API | Native `fetch` / `XMLHttpRequest` (proxied via Vite to FastAPI) |

---

## 💡 System Architecture

The core RAG and analysis pipeline follows a single unified workflow:

```text
Document Upload → Text / Vision Extraction → Chunking → Embeddings (all-MiniLM-L6-v2)
       → FAISS Vector Index + BM25Okapi Index → Hybrid RRF Retrieval
       → Grounded LLM (Groq / Gemini) → Evidence-Based Response with Citations
```

- **Strict Grounding:** Answers and analysis reports map inline `[N]` references back to actual database chunks and page/slide/section metadata.
- **Insufficient Evidence Guardrail:** When uploaded documents do not support an answer, the assistant explicitly states that sufficient supporting information was not found.

---

## 📁 Project Structure

```text
adaptive-quiz-generator/
│
├── backend/                              # Python FastAPI REST API
│   ├── app/
│   │   ├── core/                         # Config (Pydantic Settings), Async SQLite DB
│   │   ├── models/
│   │   │   ├── db/                       # ORM models (user.py, document.py, conversation.py)
│   │   │   └── schemas/                  # Pydantic schemas (document, assistant, sop, architecture, conflict, impact, root_cause, rag_evaluation)
│   │   ├── rag/                          # document_loader, chunker, embeddings, vector_store, retriever, rag_pipeline
│   │   ├── repositories/                 # DocumentRepository, UserRepository
│   │   ├── routers/                      # FastAPI routers for all 9 phases
│   │   ├── services/                     # LLMService, Multimodal, Topic, Assistant, SOP, Architecture, Conflict, Impact, RootCause, Evaluation
│   │   └── main.py                       # FastAPI app + lifespan + router mounts
│   ├── evaluation/
│   │   └── rag_test_dataset.json         # 22-question ShopSphere evaluation dataset
│   ├── data/
│   │   ├── uploads/                      # Uploaded files (gitignored)
│   │   └── vector_store/                 # FAISS indices & metadata (gitignored)
│   ├── .env.example                      # Environment variable template
│   ├── requirements.txt                  # Python dependencies
│   └── test_*.py                         # Phase 1–10 verification & regression test suites
│
├── frontend/                             # React 18 + Vite UI application
│   ├── src/
│   │   ├── components/                   # Navbar, MarkdownRenderer, ArchitectureDiagram
│   │   ├── pages/                        # Home, EnterpriseDashboard, Documents, DocumentTopics, AssistantQA, AnalysisTools
│   │   ├── services/                     # api.js (supports optional VITE_API_BASE_URL)
│   │   ├── styles/                       # global, home, dashboard, documents, documentTopics, assistant, analysis
│   │   ├── utils/                        # Direct PDF exporters (Chat, SOP, Architecture, Conflict, Impact, RootCause)
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── routes.jsx
│   └── package.json
│
├── docs/
│   ├── phase-reports/                    # Phase 4–10 completion, dashboard fix, and audit reports
│   └── PROJECT_CLEANUP_REPORT.md         # Repository organization summary
│
├── .gitignore
└── README.md
```

---

## 🚀 Installation and Setup (Windows)

### 1. Prerequisites
- **Python**: v3.12+
- **Node.js**: v18.0+
- **API Keys**: Groq API key from [console.groq.com](https://console.groq.com) and/or Google Gemini API key from [aistudio.google.com](https://aistudio.google.com)

### 2. Clone & Backend Setup

```powershell
git clone <repository-url>
cd adaptive-quiz-generator\backend

# Create and activate a virtual environment (recommended)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install Python dependencies
pip install -r requirements.txt

# Configure your environment
copy .env.example .env
# Edit .env and add your GROQ_API_KEY and/or GEMINI_API_KEY

# Start the FastAPI server
python -m uvicorn app.main:app --host 0.0.0.0 --port 5000 --reload
```

> The backend runs on `http://localhost:5000`.

### 3. Frontend Setup

```powershell
cd ..\frontend

# Install Node dependencies
npm install

# Start the Vite development server
npm run dev
```

> The frontend runs on `http://localhost:5173` and proxies `/api` requests to `http://localhost:5000`.

---

## ⚙️ Environment Variables

Copy `backend/.env.example` to `backend/.env` and configure:

| Variable | Required | Default | Description |
|---|---|---|---|
| `GROQ_API_KEY` | ✅ (or Gemini) | — | Groq API key |
| `GEMINI_API_KEY` | ✅ (or Groq) | — | Google Gemini API key |
| `LLM_PROVIDER` | No | `groq` | Primary provider: `groq` or `gemini` |
| `GROQ_MODEL` | No | `qwen/qwen3.8-27b` | Groq model identifier |
| `GEMINI_MODEL` | No | `gemini-3.5-flash-lite` | Gemini text model identifier |
| `GEMINI_VISION_MODEL` | No | `gemini-3.5-flash-lite` | Gemini vision model for diagrams/images |
| `LLM_TIMEOUT_SECONDS` | No | `60` | Per-request LLM timeout |
| `VISION_TIMEOUT_SECONDS` | No | `45` | Per-request Vision timeout |
| `ALLOWED_ORIGINS` | No | `http://localhost:5173,...` | Comma-separated CORS origins |
| `MAX_FILE_SIZE_BYTES` | No | `26214400` | Max upload size (25 MB) |

---

## 📖 API Documentation

Interactive Swagger UI and OpenAPI documentation are served automatically by FastAPI when the backend is running:

- **Swagger UI:** `http://localhost:5000/docs`
- **Health Check:** `GET http://localhost:5000/api/health`

---

## 🧪 Testing

### Backend Test Suites

```powershell
cd backend
python test_all_formats.py
python test_phase9_rag_evaluation.py
python test_phase10_regression.py
```

Additional phase-specific suites available in `backend/`: `test_phase2_documents.py`, `test_phase2_metadata.py`, `test_phase3_topics.py`, `test_phase3_assistant.py`, `test_phase4_sop.py`, `test_phase5_architecture.py`, `test_phase6_conflicts.py`, `test_phase7_impact.py`, `test_phase8_root_cause.py`, and `test_multimodal.py`.

### Frontend Production Build

```powershell
cd frontend
npm run build
```

---

## 📚 Project Development

This application was evolved and stabilized across **10 structured development phases** (from initial stabilization and quiz cleanup through Multimodal RAG, Assistant Q&A, Analysis Tools, RAG Evaluation, and Production Readiness).

All detailed phase completion and audit reports are organized in [`docs/phase-reports/`](docs/phase-reports/).

---

## 🔮 Future Improvements

- Install optional `pypdfium2` and `rapidocr-onnxruntime` packages for full offline OCR on multi-page scanned PDFs.
- Add optional user authentication and role/department-based document access control.
- Persist historical RAG evaluation runs in SQLite for long-term trend tracking.

---

*Built for grounded, verifiable enterprise technical knowledge management.*
