**Project Overview**
This project implements a Retrieval-Augmented Generation (RAG) system that acts as an intelligent research assistant. It reads multiple research papers in PDF format, builds a semantic vector database, and answers user questions with grounded, citation-backed responses — eliminating the hallucination problem common in standalone LLMs.
The system supports multilingual queries (English, Urdu, Hindi), generates structured paper summaries, and provides full citation tracking for every answer.

**System Architecture**
┌─────────────────────────────────────────────────────────────────┐
│                    RAG RESEARCH ASSISTANT                        │
├─────────────────────────────────────────────────────────────────┤
│  INGESTION PIPELINE                                              │
│                                                                  │
│  PDF Files  ──►  PyMuPDF  ──►  Text Cleaner  ──►  Chunker      │
│  (Drive)        Extractor                                        │
│                                                      │           │
│                                        sentence-transformers     │
│                                        (all-MiniLM-L6-v2)       │
│                                                      │           │
│                                              FAISS Vector DB     │
├─────────────────────────────────────────────────────────────────┤
│  QUERY PIPELINE                                                  │
│                                                                  │
│  User Query ──► [Translator] ──► Embed ──► FAISS Search         │
│                 (Urdu/Hindi)                    │                │
│                                          Top-K Chunks            │
│                                                │                 │
│                                    LLaMA3 via Groq API           │
│                                    (Context + Query)             │
│                                                │                 │
│                                    Grounded Answer + Citations   │
└─────────────────────────────────────────────────────────────────┘
