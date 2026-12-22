# Custom RAG-Based Document Question Answering System

A custom Retrieval-Augmented Generation (RAG) application built using Python, OpenAI API and FAISS to answer questions based on information retrieved from uploaded documents.

## Features
- Supports PDF, TXT and DOCX documents.
- Text chunking with overlapping segments.
- Embedding generation using OpenAI text-embedding-3-small.
- FAISS-based vector similarity search.
- Retrieves the top 4 relevant document chunks.
- Generates context-aware answers using GPT-4.1-mini.
- Displays source filenames with generated answers.
- Saves and reuses the FAISS index locally.

## Tech Stack
- Python
- OpenAI API
- FAISS
- NumPy
- pypdf
- python-docx
- python-dotenv

## Project Structure
- `rag.py` – Main RAG implementation
- `data/` – Input documents
- `vector_store/` – Saved FAISS index and chunk metadata
- `.env.example` – Environment variable template

## Installation

1. Clone the repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create a `.env` file and add your OpenAI API key:

```env
OPENAI_API_KEY=your_api_key
```

4. Create a `data` folder and add PDF, TXT or DOCX documents.

5. Run the application:

```bash
python rag.py
```

## How It Works

Document Loading → Text Chunking → Embedding Generation → FAISS Indexing → Similarity Search → Context Retrieval → LLM Answer Generation

## Note
An OpenAI API key is required for embedding generation and answer generation.