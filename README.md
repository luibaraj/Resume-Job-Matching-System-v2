# Resume-Job Matching System

A two-pipeline ML system that scrapes LinkedIn job listings, builds a semantic search index, and matches resumes to jobs with ranked results and LLM-generated explanations.

## Problem

Job searching is a time sink. A typical job seeker spends hours every day manually scanning job boards, reading descriptions, and deciding whether a role is actually a good fit — only to find out it isn't.

The root issue: most job boards treat matching as a **search problem** (keyword filters, title queries). But fit is a **retrieval problem** — you need to match your entire profile against a job's full requirements, not just match titles. Keyword search misses semantically similar roles and surfaces irrelevant ones.

This system treats it as retrieval: a resume is embedded as a query vector, candidate jobs are ranked by semantic similarity, then reranked by a cross-encoder that understands context. The result is a ranked list of roles where your background genuinely aligns with what the job requires — with a plain-English explanation of why each match works.

## System Architecture

```
LinkedIn
   │
   ▼
[Offline Pipeline]  ──── runs every 6h via GitHub Actions
   │  scrape → preprocess → extract → embed → index
   │
   ├──► jobs.db          (SQLite: cleaned descriptions + structured metadata)
   └──► chroma_index/    (ChromaDB HNSW: 1024-dim VoyageAI embeddings)
                │
                ▼
        [Online Pipeline]  ──── runs at inference time
           embed → retrieve → rerank → generate
                │
                ▼
           POST /match  →  ranked jobs + explanations
```

## How It Works

The **offline pipeline** runs on a schedule — it scrapes ~300 LinkedIn jobs per day, cleans and extracts structured fields via LLM, generates embeddings, and commits the updated ChromaDB index back to its repo. The **online pipeline** is a REST API that reads that pre-built index at inference time: it embeds an incoming resume, retrieves the top-100 candidates by cosine similarity, reranks them with a cross-encoder, and generates a 2–3 sentence explanation per match.

## Repositories

| Repo | Description | Stack |
|------|-------------|-------|
| [offline-data-pipeline](https://github.com/luibaraj/offline-data-pipeline) | Scrapes LinkedIn, extracts structured fields, generates embeddings, writes ChromaDB index | JobSpy, DeepSeek, VoyageAI, ChromaDB, SQLite, GitHub Actions |
| [resume-job-matching-online-pipeline](https://github.com/luibaraj/resume-job-matching-online-pipeline) | FastAPI service — embeds resume, retrieves candidates, reranks, generates explanations | FastAPI, VoyageAI, ChromaDB, Cohere, DeepSeek |
| [Resume-Job-Matching-System-v1](https://github.com/luibaraj/Resume-Job-Matching-System-v1) | Prior version — multi-source job aggregation (8 APIs) with regex+LLM extraction and local Ollama generation | JobSpy, Ollama, VoyageAI, ChromaDB, SQLite, GitHub Actions |

## End-to-End Flow

1. GitHub Actions triggers the offline pipeline every 6 hours
2. JobSpy scrapes ~300 LinkedIn job listings into `jobs.db`
3. DeepSeek V3 extracts qualifications, responsibilities, YOE, and education level per job
4. VoyageAI `voyage-3.5-lite` embeds each job description (1024-dim)
5. Embeddings are upserted into a ChromaDB HNSW index (`chroma_index/`) and committed to git
6. A client sends a resume to `POST /match` on the online pipeline
7. The resume is embedded with VoyageAI (`input_type="query"`)
8. ChromaDB returns the top-100 candidates by cosine similarity (with optional education/YOE filters)
9. Cohere `rerank-english-v3.0` reranks to top-k using cross-encoder scoring
10. DeepSeek generates a 2–3 sentence match explanation per job
11. API returns a ranked JSON array with scores, explanations, and job metadata

## Tech Stack

| Component | Tool |
|-----------|------|
| Scraping | [JobSpy](https://github.com/Bunsly/JobSpy) + Webshare residential proxies |
| LLM extraction & generation | DeepSeek V3 via OpenRouter |
| Embedding | VoyageAI `voyage-3.5-lite` (1024-dim) |
| Vector store | ChromaDB (HNSW, cosine similarity) |
| Reranking | Cohere `rerank-english-v3.0` |
| API framework | FastAPI |
| Scheduling | GitHub Actions (every 6 hours) |
| Storage | SQLite (`jobs.db`) + ChromaDB index |
