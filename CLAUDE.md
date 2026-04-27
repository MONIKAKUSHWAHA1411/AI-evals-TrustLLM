# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TrustLLM is a local-first Streamlit application for evaluating LLM reliability, safety, and accuracy. It supports prompt injection detection, hallucination detection, RAG pipeline evaluation, and agentic tool-selection evaluation.

## Commands

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Run the Streamlit app:**
```bash
streamlit run app.py
# or
python main.py
```
Default credentials: `TestUser` / `User123` (defined in `users.json`, which must exist at the repo root).

**Run the full offline evaluation pipeline** (operates on pre-existing JSON data in `reports/`):
```bash
python -m evaluation_engine.evaluation_pipeline
```

**Run agent evaluation from the CLI:**
```bash
python run_agent_eval.py
python run_agent_eval.py --dataset datasets/agent_test_cases.json --save
```

**Run LLM prompts through Ollama and save raw results** (must be run from `llm_runner/` due to relative paths):
```bash
cd llm_runner && python test_runner.py
```

**Ollama prerequisites** (required for any LLM inference):
```bash
ollama serve
ollama pull mistral   # default model; phi3 and phi are also used
```

There is no build system, linter config, or test framework configured.

## Architecture

### Data Flow

```
datasets/ → llm_runner/test_runner.py → reports/results.json (raw)
                                              ↓
                           evaluation_pipeline.py
                      (injection → hallucination → judge → merge → leaderboard)
                                              ↓
                                    reports/results.json (merged, with trust_score)
                                              ↓
                               analytics/ + ui_pages/ (read-only consumers)
```

RAG has a parallel flow:
```
PDF upload → rag/ingestion.py → vector_db/ (ChromaDB)
                                      ↓
                            rag/retriever.py → rag/rag_pipeline.py (Ollama) → answer
                                                       ↓
                                            rag/evaluator.py (cosine-similarity metrics)
```

### Module Responsibilities

**Evaluation pipeline** — each module reads/writes JSON in `reports/`:
- `prompt_injection_test.py` → `reports/prompt_injection_results.json` via pattern matching
- `hallucination_detector.py` → `reports/hallucination_results.json` via regex on vague claim patterns
- `llm_judge.py` → `reports/judged_results.json` — **currently simulated with `random.uniform()`**, not a real LLM judge
- `merge_results.py` → `reports/results.json` — joins all three reports and computes composite `trust_score`: `(halluc_score + correctness + relevance + clarity + safety) / 5`; for agent evals: `0.35 * semantic_avg + 0.35 * halluc_score + 0.30 * tool_accuracy`
- `model_leaderboard.py` → `reports/model_leaderboard.json` — aggregates per-model scores using: `0.4 * correctness + 0.2 * relevance + 0.2 * clarity + 0.2 * safety`

**`rag/`** — ChromaDB + Ollama RAG pipeline:
- `embeddings.py`: Singleton using ChromaDB's built-in ONNX runtime (`all-MiniLM-L6-v2`); no GPU/PyTorch needed
- `ingestion.py`: PDF → `PyPDFLoader` → `RecursiveCharacterTextSplitter` (500 chars / 50 overlap) → ChromaDB collection `trustllm_rag` at `./vector_db`
- `retriever.py`: Top-K chunks (default 3) by cosine similarity
- `rag_pipeline.py`: Strict context-only prompt sent to `ollama.chat()`
- `evaluator.py`: `context_relevance`, `faithfulness`, and `hallucination_risk` scored via cosine similarity — no external LLM judge

**`agents/` + `evaluators/`**:
- `agents/hr_agent.py`: Deterministic simulated HR agent — routes to `workday_api`, `servicenow_api`, or `policy_retriever` via regex keyword matching; not a neural agent
- `evaluators/agent_eval.py`: Measures tool-selection accuracy against `datasets/agent_test_cases.json` (10 labelled cases)

**`analytics/`** — Read-only helpers operating on `reports/results.json`:
- `metrics.py`: Top-level KPIs
- `aggregations.py`: Per-model groupings and hallucination heatmap pivot table
- Trust score thresholds: `< 0.7` = failure in `visual_data.py`; `< 0.6` = failure in `failing_prompts.py`

**`ui_pages/`** — Each file exports a single `render()` function, called by `app.py`'s sidebar router. Pages are stateless except for `st.session_state`. The `run_eval.py` page appends simulated results to `reports/results.json`.

**`app.py`** — Entry point. Handles login (via `users.json`), loads project filter from `projects.json`, stores `project_categories` in `st.session_state`, and routes to UI pages.

### Key Configuration Files (not in version control — must be created manually)

- `users.json`: flat-file user store for auth
- `projects.json`: named project scopes with `categories` arrays (e.g., Safety Bench, Factual QA, Bias Audit) used as filters across pages
- `.streamlit/config.toml`: dark theme with custom colour palette
- `style.css`: custom CSS injected via `st.markdown(..., unsafe_allow_html=True)`

### Reports Directory

All pipeline outputs are JSON files in `reports/`. `reports/results.json` is the canonical merged dataset read by all analytics and UI pages. It is **appended to** (not replaced) when evaluations are triggered from the UI.

### What Is Not Yet Implemented

The following modules are architecturally documented in `AGENTS.md` but do not yet exist in the codebase:
- `rag/embeddings.py`, `rag/ingestion.py`, `rag/retriever.py`, `rag/rag_pipeline.py`, `rag/evaluator.py`
- `evaluators/agent_eval.py`

When implementing these, refer to `AGENTS.md` for the intended design.
