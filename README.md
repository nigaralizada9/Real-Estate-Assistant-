# 🏡 Real Estate Research Assistant (RAG-powered)

An end-to-end **Retrieval-Augmented Generation (RAG)** application that analyzes real estate web content and answers user questions using modern LLM pipelines.

This project demonstrates practical skills in **LLM integration, document processing, vector databases, and production-ready app development**.

---

## 🚀 Overview

The Real Estate Research Assistant allows users to:

* Input multiple real estate URLs
* Automatically extract and process content
* Build a searchable knowledge base
* Ask natural language questions
* Receive **context-aware answers with sources**

---

## 🧠 Key Features

* 🔗 **Multi-URL ingestion**
* 🧹 **Automated web scraping & text cleaning**
* ✂️ **Smart text chunking**
* 🧬 **Semantic embeddings (HuggingFace)**
* 📦 **Vector storage using ChromaDB**
* 🤖 **LLM-powered Q&A (Groq / LLM integration)**
* 📚 **Source-backed answers**
* ⚡ **Fast, interactive UI with Streamlit**

---

## 🏗️ Architecture

```
User Input (URLs + Question)
        ↓
UnstructuredURLLoader
        ↓
Text Cleaning & Chunking
        ↓
Embeddings (HuggingFace)
        ↓
Vector Store (ChromaDB)
        ↓
Retriever
        ↓
LLM (ChatGroq / LLM)
        ↓
Answer + Sources
```

---

## 🛠️ Tech Stack

### Core

* Python 3.11
* Streamlit

### LLM & RAG

* LangChain (modular ecosystem)
* ChromaDB (vector database)
* HuggingFace Embeddings
* Groq LLM API

### Data Processing

* BeautifulSoup (HTML parsing)
* Unstructured (document loading)
* Recursive text splitting

---

## 📂 Project Structure

```
real-estate-assistant/
│── main.py              # Streamlit UI
│── rag.py               # RAG pipeline logic
│── requirements.txt     # Dependencies
│── resources/
│    └── vectorstore/    # Persistent embeddings
│── .env                 # API keys (not committed)
│── README.md
```

---

## ⚙️ Installation

```bash
git clone <your-repo-url>
cd real-estate-assistant

python -m venv .venv
.venv\Scripts\activate  # Windows

pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Run the Application

```bash
streamlit run main.py
```

Then open:

```
http://localhost:8501
```

---

## 💡 Example Use Case

1. Paste real estate listing URLs
2. Click **"Process URLs"**
3. Ask:

   * "What are the average prices?"
   * "Which property has the best location advantages?"
   * "Summarize key features across listings"

---

## 🧩 What This Project Demonstrates

* ✅ End-to-end RAG system design
* ✅ Real-world data ingestion (web scraping)
* ✅ Semantic search using embeddings
* ✅ LLM orchestration with LangChain
* ✅ Vector database integration
* ✅ Clean modular architecture
* ✅ Debugging complex dependency systems (LangChain ecosystem)

---

## ⚠️ Challenges & Learnings

* Handling LangChain’s modular package structure
* Managing Python virtual environments correctly
* Debugging import/version conflicts
* Optimizing chunking for better retrieval quality

---


---

> ⚡ Built as part of hands-on learning in LLM engineering and real-world AI systems.
