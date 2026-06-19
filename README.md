# RAG Pipeline From Scratch

A Retrieval-Augmented Generation (RAG) pipeline built from scratch using LangChain, Sentence Transformers, ChromaDB, and Groq for context-aware question answering over PDF documents.

## Overview

This project implements a complete RAG workflow that allows users to query information from PDF documents using semantic search and Large Language Models (LLMs).

The pipeline:

1. Loads PDF documents
2. Splits documents into chunks
3. Generates embeddings using Sentence Transformers
4. Stores embeddings in ChromaDB
5. Retrieves relevant context for a query
6. Uses Groq LLM to generate answers

---

## Architecture

PDF Documents
→ Document Loading (PyPDFLoader)
→ Text Chunking
→ Embedding Generation
→ ChromaDB Vector Store
→ Semantic Retrieval
→ Groq LLM
→ Context-Aware Response

---

## Tech Stack

* Python
* LangChain
* PyPDFLoader
* Sentence Transformers
* ChromaDB
* Groq
* Qwen3-32B
* Scikit-learn

---

## Features

* PDF document ingestion
* Recursive text chunking
* Embedding generation using all-MiniLM-L6-v2
* ChromaDB vector storage
* Semantic similarity retrieval
* Context-aware answer generation
* Groq LLM integration

---

## Project Structure

```text
RAG-Pipeline-From-Scratch/
│
├── data/
│   └── pdfs/
│
├── rag-pipeline.ipynb
├── .gitignore
└── README.md
```

---

## Installation

```bash
pip install langchain
pip install langchain-community
pip install langchain-text-splitters
pip install sentence-transformers
pip install chromadb
pip install pypdf
pip install langchain-groq
pip install scikit-learn
```

---

## Environment Variables

Create a `.env` file and add:

```env
GROQ_API_KEY=your_groq_api_key
```

---

## Example Query

```python
generate_output(
    query="What is RAG?",
    retriever=rag_retriever,
    llm=llm
)
```

---

## Future Improvements

* Web interface using Streamlit
* Hybrid search (BM25 + Vector Search)
* Multi-document support
* Chat history and memory
* Evaluation metrics for retrieval quality

---

## Author

Riya Kandwal

AI/ML Enthusiast | Open Source Contributor | Building practical AI applications with LLMs and RAG systems.
