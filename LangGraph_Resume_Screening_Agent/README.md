# MCA – LangGraph Resume Screening Agent

An automated, human-in-the-loop resume screening pipeline built with **LangGraph**, **LangChain**, **Groq** (`openai/gpt-oss-20b`), **Docling**, **Chroma**, **Hugging Face Embeddings**, **Pydantic**, and **SQLite**.

> **Note:** This notebook uses ten fictional synthetic PDF resumes generated with ReportLab for reproducible testing and demonstration. It is an educational prototype, not an automated hiring decision system.

## Overview

The notebook (`mca-langgraph-resume-agent.ipynb`) implements a multi-branch LangGraph workflow for structured resume screening:

1. **Synthetic PDF Generation & Docling Extraction:** Generates 10 fictional PDF resumes across three target roles (`Python Developer`, `Java Developer`, `Data Analyst`), extracts text with `docling.document_converter.DocumentConverter`, validates required sections (`skills`, `experience`, `education`), computes SHA-256 hashes for deduplication, and redacts candidate names, gender, and age before scoring.
2. **Chroma Rubric RAG (`search_rubric` tool):** Stores must-have and nice-to-have skills for each role in a `Chroma` vector store using `sentence-transformers/all-MiniLM-L6-v2` embeddings and exposes a `@tool` named `search_rubric`.
3. **Parallel Analysis with `Send` Fan-Out:** After `validate`, the graph fans out using LangGraph `Send` to three concurrent branches:
   - `skills_match` (retrieves role rubric via `search_rubric` and scores 0–10)
   - `experience_match` (scores relevant professional experience 0–10)
   - `summary` (generates a concise factual summary)
4. **Structured Output & Conditional Retries:** Uses Pydantic models (`ScoreResult`, `SummaryResult`) with `with_structured_output(..., method="json_mode")`, rate-limit backoff (`invoke_with_retry`), and graph-level conditional retries (up to 3 attempts per branch before routing to `human_review`).
5. **Weighted Decision Routing & HITL Interrupt:** Synchronizes the three branches (`skills_done`, `experience_done`, `summary_done`) into `decision`, computes `0.6 * skills_score + 0.4 * experience_score`, and routes:
   - `>= 7.5` → `shortlist`
   - `< 5` → `reject`
   - `5.0` to `< 7.5` (or branch errors) → `human_review` via LangGraph `interrupt()` with `MemorySaver` checkpointing and `Command(resume=...)`.
6. **SQLite Persistence & Deduplication:** Saves results to `resume_screening.sqlite` (`results` table) keyed by `resume_hash` (`INSERT OR IGNORE`) to prevent duplicate entries.
7. **Evaluation & Identity-Swap Bias Test:** Evaluates batch predictions against illustrative labels (`Accuracy: 0.9`, `Precision: 0.875`, `Recall: 1.0` in the saved run) and runs an identity-swap anonymization check (`difference <= 0.5`).

## Setup & Usage

### Prerequisites
- Python 3.10+ (or Kaggle Notebook environment with Internet enabled)
- A **Groq API key** (`GROQ_API_KEY`)

### Environment Configuration
- **Local:** Create a `.env` file in the repository root containing `GROQ_API_KEY=your_key_here`.
- **Kaggle:** Add `GROQ_API_KEY` in **Add-ons → Secrets** and enable notebook access.

### Dependencies
Installed in the first notebook cell:
```bash
pip install langgraph langchain langchain-groq langchain-chroma chromadb docling pydantic python-dotenv pandas scikit-learn reportlab sentence-transformers langchain-huggingface
```

Open [`mca-langgraph-resume-agent.ipynb`](mca-langgraph-resume-agent.ipynb) and run cells in order.
