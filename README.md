**Universal Multimodal RAG Pipeline**

**Overview:**
- **What:** A local, modular Retrieval‑Augmented Generation (RAG) project that ingests text, tables, and images, stores multi-vector embeddings, and generates grounded answers using local LLMs (via Ollama).
- **Why:** Build a reusable, testable pipeline for search + generation across documents and multimodal content on an M4 Mac.
- **Status:** Requirements and DEV plan in place; core dependencies targeted for Python 3.14.

**Quick Start**
- **Prerequisites:** macOS (Apple Silicon M4), Python 3.14, Ollama installed and running, Poppler for PDF parsing (system-level).
- **Install Python deps:**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

- **Start Ollama server & pull models** (in a separate terminal):

```bash
# Start Ollama (follow local Ollama instructions)
ollama serve
# Pull recommended models (examples)
ollama pull batiai/qwen3-vl-embed-2b:q8
ollama pull qwen3:14b
ollama pull llama3.2-vision:11b
```

**Project structure (planned)**
- **Core:** parsers, embeddings, vector_store, ingestion, retrieval, generation (modular, testable).
- **CLI:** `cli/` (Click-based) for Phase 1 quick workflows.
- **UI:** `ui/` (Streamlit) for Phase 3 interactive apps (optional install).
- **API:** `api/` (FastAPI + Uvicorn) for Phase 4 production endpoints.

See the full development plan: [docs/DEV_PLAN.md](docs/DEV_PLAN.md)
See current dependencies: [requirements.txt](requirements.txt)

**How the README maps to DEV_PLAN**
- Phase 1 (Core RAG, CLI): supported by `click`, `langchain`, `ollama`, `qdrant-client`, `pydantic`, `pyyaml`.
- Phase 2 (Multimodal ingestion): supported by `unstructured[pdf]`, `llamaparse`, `pandas`, `numpy`, `pillow`.
- Phase 3 (Streamlit UI): optional; uncomment `streamlit` in `requirements.txt` when ready.
- Phase 4 (Production API): `fastapi` and `uvicorn` are included for API deployment.

**Configuration**
- Provide a `config.yaml` (example in DEV_PLAN) with STORAGE, MODELS, INGESTION, RETRIEVAL, and VECTOR_DB sections.

**Usage Examples**
- CLI (Phase 1):

```bash
# Ingest a folder of documents (example script to be implemented)
python -m cli.ingest --path ./data/documents

# Query (CLI)
python -m cli.query --question "What was Q3 revenue?"
```

- Streamlit (Phase 3, optional):

```bash
streamlit run ui/streamlit_app.py
```

- FastAPI (Phase 4):

```bash
uvicorn api.fastapi_app:app --reload --host 0.0.0.0 --port 8000
```

**Developer Notes & Next Steps**
- The repository follows the modular design in `docs/DEV_PLAN.md`; next practical steps:
	- scaffold `core/`, `cli/`, `ui/`, `api/`, `utils/`, `tests/` directories
	- implement `core/parsers.py`, `core/embeddings.py`, `core/vector_store.py` thin interfaces
	- add example `config.yaml` and `.env.example` for API keys and Ollama URL

**Troubleshooting**
- If installation of `unstructured` or other binary-heavy deps fail on macOS M4, ensure system packages (Poppler, libjpeg) are installed and try `pip install --upgrade --upgrade-strategy eager -r requirements.txt`.

**License & Contributing**
- Add a license and contributing guide when ready. For now, open issues or pull requests according to the roadmap in `docs/DEV_PLAN.md`.

---

Created from the project development plan. Ask me to scaffold the project files next (core/cli/ui/api) or to add a `config.yaml` and example scripts.
