<div align="center">

# Muhammad Fayaz Khan

### AI Engineer · LangGraph, RAG & FastAPI

I architect and deploy stateful multi-agent workflows, hybrid RAG pipelines, and event-driven Python backends for production systems.

[Portfolio](https://mfayazkhan.vercel.app) · [LinkedIn](https://www.linkedin.com/in/mfayazkhan-ai) · [Email](mailto:muhammadfayazkhan50@gmail.com)

</div>

---

## Core Engineering Focus

- **Stateful Agent Orchestration:** Designing deterministic multi-agent workflows with **LangGraph**, structured **Pydantic** outputs, state persistence, and fallback escalation paths.
- **Production RAG Pipelines:** Building hybrid retrieval architectures combining dense vector search, BM25 keyword matching, and cross-encoder reranking for source-grounded generation.
- **Event-Driven AI Backends:** Engineering asynchronous **FastAPI** services integrating REST APIs, WhatsApp Cloud API, and third-party courier/system webhooks.

---

## Selected Systems

### PakkaOrder — Autonomous COD Order-Verification Agent *(Production / Private)*
Event-driven WhatsApp agent that verifies Cash-on-Delivery orders in real time and automatically holds or releases dispatches via courier webhooks.
- **Architecture:** FastAPI webhook ingestion → stateful LangGraph conversation graph → deterministic confirmation/cancellation routing → automated courier status sync.
- **Stack:** `Python` · `LangGraph` · `FastAPI` · `Pydantic` · `WhatsApp Cloud API` · `PostgreSQL`

### CompetiTrack AI — Autonomous Competitor Monitoring Agent
Multi-step agent that tracks product pricing and stock changes across web sources and dispatches structured alerts.
- **Stack:** `LangGraph` · `Playwright` · `FastAPI` · `Groq` · `Streamlit`
- **Code:** [github.com/mfayazkhan50-AI/competitrack-ai](https://github.com/mfayazkhan50-AI/competitrack-ai)

### BizBrain — Hybrid RAG Document Intelligence
Document Q&A system combining BM25 lexical search, ChromaDB vector retrieval, and Cohere reranking to deliver cited answers across PDFs.
- **Stack:** `FastAPI` · `LangChain` · `ChromaDB` · `Cohere Rerank` · `Groq`
- **Code:** [github.com/mfayazkhan50-AI/BizBrain](https://github.com/mfayazkhan50-AI/BizBrain)

### ClinicFlow AI — Autonomous Triage & Scheduling Backend
Asynchronous backend handling patient intake, intent routing, and appointment scheduling via structured LLM tool-calling and automated confirmation triggers.
- **Stack:** `Python` · `FastAPI` · `LLM Tool-Calling` · `Pydantic` · `Webhook Automation`

### UrduGPT — Domain LLM Post-Training
End-to-end post-training pipeline for Urdu language generation using Supervised Fine-Tuning (SFT) and Direct Preference Optimization (DPO).
- **Stack:** `PyTorch` · `Hugging Face` · `SFT` · `DPO`
- **Code:** [github.com/mfayazkhan50-AI/UrduGPT](https://github.com/mfayazkhan50-AI/UrduGPT)

---

## Technical Stack

| Layer | Technologies |
| --- | --- |
| **Agent & LLM Orchestration** | LangGraph, LangChain, Pydantic, LLM Tool-Calling, SFT / DPO |
| **Retrieval & Vector Stores** | Hybrid RAG (BM25 + Dense), ChromaDB, Qdrant, Cohere Rerank |
| **Backend & Infrastructure** | Python, FastAPI, REST & WhatsApp Webhooks, Docker, PostgreSQL |
| **Frontend & Automation** | React, Next.js, Playwright, Streamlit |

---

## Work With Me

Available for remote AI engineering contracts and backend builds with AI agencies and startups.

- **LinkedIn:** [linkedin.com/in/mfayazkhan-ai](https://www.linkedin.com/in/mfayazkhan-ai)
- **Portfolio:** [mfayazkhan.vercel.app](https://mfayazkhan.vercel.app)
- **Email:** [muhammadfayazkhan50@gmail.com](mailto:muhammadfayazkhan50@gmail.com)
