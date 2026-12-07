# 🚀 Enterprise Multimodal RAG & Agentic Engine

[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115.6-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.41.1-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.2.62-1C3C3C?logo=langchain&logoColor=white)](https://www.langchain.com/langgraph)
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector_DB-DC244C)](https://qdrant.tech/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)


 📌 About the Project

Enterprise Multimodal RAG & Agentic Engine is a production-grade AI document intelligence platform engineered to ingest, parse, index, and query complex multi-page enterprise PDFs containing unstructured text, embedded charts/diagrams, and structured financial or operational KPI tables.


 📝 Description

Standard Retrieval-Augmented Generation (RAG) pipelines rely exclusively on plain-text chunking—causing them to miss visual insights inside charts and lose exact numerical precision across tables. 

This system solves both limitations by unifying Vision-LLM chart analysis, dense vector search, and relational SQL analytics under a self-correcting LangGraph agent. During ingestion, PDFs are parsed into text chunks, visual figures (interpreted via GPT-4o Vision), and structured relational rows in PostgreSQL (`document_registry` and `extracted_metrics`). At query time, an autonomous agent routes user questions across vector retrieval, read-only SQL queries, or hybrid execution, grades retrieved context for relevance, rewrites low-confidence queries automatically, and returns grounded responses with inline page/chart citations and full execution traces.


 🌟 Project Overview

1. 📥 Multimodal Ingestion: Extracts raw text, renders embedded visual figures to `./extracted_assets`, and parses structured KPIs from multi-page PDF documents.
2. 🧠 Dual-Store Indexing: Stores semantic text and Vision-LLM figure embeddings in Qdrant (`enterprise_multimodal_kb`) while persisting document metadata and numerical metrics in PostgreSQL.
3. 🤖 Agentic Query Execution: Uses a stateful LangGraph workflow to route queries (`vector`, `sql`, or `hybrid`), grade chunk relevance, self-correct via query    rewriting, and synthesize cited answers.
4. 🐳 Flexible Deployment: Runs as a 4-container microservice stack via Docker Compose (`qdrant`, `postgres`, `backend`, `frontend`) or in zero-Docker local mode (`:memory:` Qdrant + SQLite) via Jupyter Notebook.


 ✨ Features

* 📄 Multimodal PDF Parsing: Extracts page-level text alongside embedded charts, graphs, and diagrams using PyMuPDF (`fitz`) and Pillow.
  
* 👁️ GPT-4o Vision Chart Intelligence: Converts visual charts and figures into rich semantic descriptions indexed alongside text embeddings.

* 🔍 Hybrid Retrieval (Vector + Read-Only SQL):
  * Semantic Vector Search: Powered by Qdrant and OpenAI `text-embedding-3-small` for conceptual and visual queries.
  * Structured SQL Analytics: Executes safe, read-only SQL queries over `document_registry` and `extracted_metrics` tables for exact numerical aggregations.

* 🔄 Self-Correcting LangGraph Agent:
  * Dynamic Intent Routing: Automatically chooses between `vector`, `sql`, or `hybrid` retrieval paths.
  * Relevance Grading & Retry Loop: Evaluates retrieved chunks before generation and rewrites queries automatically when relevance scores fall short.
  * Full Traceability & Citations: Displays inline `[Page X, Chart Y]` citations, agent execution `trace_logs`, and raw SQL output tables.

* ⚡ Dual Runtime Modes: Supports full containerized deployment (Docker Compose) as well as instant standalone execution (SQLite + in-memory Qdrant).

---

 🏗️ System Architecture

┌─────────────────────────┐      HTTP / REST       ┌──────────────────────────────────────────────┐
│   Streamlit Frontend    │ ─────────────────────► │   FastAPI Backend (:8000)                    │
│   (:8501)               │ ◄───────────────────── │   • Multimodal PDF Ingestion Pipeline        │
└─────────────────────────┘   Cited Answer, Trace  │   • LangGraph Self-Correcting Agent          │
                              & SQL Output Table   └──────────────────────┬───────────────────────┘
                                                                          │
                                           ┌──────────────────────────────┴──────────────────────────────┐
                                           ▼                                                             ▼
                           ┌───────────────────────────────┐                             ┌───────────────────────────────┐
                           │   Qdrant Vector DB (:6333)    │                             │   PostgreSQL 16 (:5432)       │
                           │   • Semantic Text Chunks      │                             │   • document_registry         │
                           │   • GPT-4o Vision Summaries   │                             │   • extracted_metrics (KPIs)  │
                           └───────────────────────────────┘                             └───────────────────────────────┘



🔄 LangGraph Execution Flow


[User Question]
       │
       ▼
┌──────────────┐     SQL Route      ┌────────────────────────┐
│ Query Router │ ─────────────────► │ Execute Read-Only SQL  │ ──┐
└──────┬───────┘                    └────────────────────────┘   │
       │ Vector / Hybrid Route                                   │
       ▼                                                         │
┌─────────────────────┐                                          │
│ Qdrant Vector Search│                                          │
└──────┬──────────────┘                                          │
       │                                                         │
       ▼                                                         │
┌─────────────────────┐   Not Relevant (Retries < Max)           │
│ Relevance Grader    │ ──────────────────► [Rewrite Query] ──┐  │
└──────┬──────────────┘                                       │  │
       │ Relevant                                             │  │
       ▼                                                      ▼  ▼
┌─────────────────────────────────────────────────────────────────┐
│ Synthesize Final Cited Answer + Attach SQL Analytics & Trace    │
└─────────────────────────────────────────────────────────────────┘

                           
