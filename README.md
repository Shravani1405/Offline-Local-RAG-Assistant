# RAGENG – Offline Local RAG Assistant

An offline, CPU-only AI assistant that helps users ask questions about technical documents and receive context-based answers with page and chunk citations.

## About

RAGENG uses Retrieval-Augmented Generation (RAG) to make searching through large technical documents easier. It runs entirely locally, without cloud APIs or internet dependency, ensuring data privacy and confidentiality.

## Features

- Offline document question answering.
- Supports PDF, DOCX, PPTX, and XLSX.
- Android application built with Kotlin and Jetpack Compose.
- Semantic search using MiniLM and FAISS.
- Local Llama 2 7B inference using llama.cpp.
- Answers with page and chunk citations.
- CPU-only execution without requiring a GPU.

## Tech Stack

**Android:** Kotlin, Jetpack Compose, MVVM  
**Backend:** Python, FastAPI  
**Embeddings:** Sentence Transformers (MiniLM)  
**Vector Search:** FAISS  
**LLM:** Llama 2 7B (Q2_K), llama.cpp

## Performance

- 12 technical documents indexed.
- 1,931 chunks processed.
- 91.67% citation precision.
- 85.7% substantive answer accuracy.
- 7/7 unit tests passed.

## Future Scope

OCR support, improved retrieval accuracy, faster inference, and enhanced document handling.

---

**RAGENG – Making technical knowledge accessible, privately and locally.**
