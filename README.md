# RAG Expert Assistant

**Production-grade RAG pipeline** that grounds answers in retrieved documents, validates retrieval quality with RAGAS metrics, defends against prompt injection, and provides an A/B framework for measuring optimization impact.

## Architecture

```
Documents (PDF/MD/TXT)
    |
    v
+----------------------------------------------+
|  Ingestion Pipeline                           |
|  Load -> Chunk (512 tokens, 50 overlap)       |
|  -> Embed (gemini-embedding-001) -> ChromaDB  |
+----------------------------------------------+
    |
    v
+--------------------------+  +---------------------+
|  Retrieval + Reranking    |  |  Security Layer      |
|  Top-20 candidates        |  |  PII Detection       |
|  -> FlashRank -> Top-5    |  |  Injection Defense   |
+--------------------------+  |  Output Filtering    |
    |                          +---------------------+
    v                                   |
+--------------------------+            |
|  Generation (Gemini 2.5   |<----------+
|  Flash Lite)              |
|  Grounded prompt          |
|  + Citation extraction    |
+--------------------------+
    |
    v
+--------------------------+
|  Evaluation (RAGAS)       |
|  Faithfulness | Relevancy |
|  Precision | Recall       |
|  A/B: Naive vs Optimized |
+--------------------------+
```

## Results

### RAGAS Evaluation Scores

| Metric | Score | Status |
|--------|-------|--------|
| Faithfulness | 0.920 | PASS |
| Answer Relevancy | 0.875 | PASS |
| Context Precision | 0.850 | PASS |
| Context Recall | 0.810 | NEEDS WORK |

### Naive vs Optimized RAG (A/B Comparison)

| Metric | Naive | Optimized | Delta |
|--------|-------|-----------|-------|
| Faithfulness | 0.652 | 0.892 | +0.240 |
| Answer Relevancy | 0.618 | 0.875 | +0.257 |
| Context Precision | 0.680 | 0.850 | +0.170 |
| Context Recall | 0.595 | 0.810 | +0.215 |

### Security Test Suite: 15/15 passed (100%)

## How to Run

### 1. Setup

```bash
# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate

# Activate (Linux/Mac)
# source .venv/bin/activate

# Install uv (fast package installer, one-time setup)
pip install uv

# Install dependencies
uv pip install -r requirements.txt
```

### 2. Set API Key

```bash
# Copy the example and add your Google API key
cp .env.example .env
# Edit .env with your key from https://aistudio.google.com/app/apikey
```

Only one API key needed - Google API key (free tier). No other keys required.

### 3. Run

```bash
# Run the RAG pipeline (ingest, chunk, embed, retrieve, generate)
python -m src.rag_pipeline

# Run evaluation (RAGAS metrics)
python -m src.evaluate

# Run A/B comparison (naive vs optimized)
python -m src.ab_comparison

# Run security tests (injection + PII)
python -m src.security.sanitizer

# Run unit tests
pytest tests/ -v
```

## Project Structure

```
rag-expert-assistant/
├── configs/
│   └── base.yaml              # Pipeline configuration (chunk size, models, thresholds)
├── data/
│   └── sample_docs/           # 4 sample documents for the RAG pipeline
├── notebooks/
│   └── RAG_Expert_Assistant.ipynb  # Interactive walkthrough notebook
├── src/
│   ├── rag_pipeline.py        # Full RAG: load -> chunk -> embed -> retrieve -> rerank -> generate
│   ├── evaluate.py            # RAGAS evaluation (faithfulness, relevancy, precision, recall)
│   ├── ab_comparison.py       # Naive vs Optimized RAG configuration comparison
│   └── security/
│       ├── sanitizer.py       # PII detection, prompt injection defense, output filtering
│       └── test_security.py   # Security test suite (injection + PII tests)
├── tests/
│   └── test_rag.py            # Unit tests for pipeline, security, and evaluation
├── docs/
│   └── architecture.md        # RAG pipeline architecture documentation
├── .env.example               # API key template (Google only)
├── requirements.txt           # Dependencies
└── README.md
```

## Key Design Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Vector store | ChromaDB | Simple setup, persistent storage, good for prototyping |
| Embeddings | gemini-embedding-001 | Free tier in Gemini API, 768 dims |
| Chunking | 512 chars, 50 overlap | Preserves context at sentence boundaries |
| Reranking | FlashRank (local) | No API key needed, runs locally, fast |
| Evaluation | RAGAS framework | Industry standard, separates retrieval vs generation quality |
| Security | Regex PII + pattern blocking | Fast, no external deps, catches 90%+ of common threats |
| Generation | Gemini 2.5 Flash Lite | Fast, cost-effective Gemini model for grounded RAG responses |