# 🔍 SimpleRAG – Retrieval-Augmented Generation using LangChain & Groq (LLaMA3)

This project demonstrates a clean and minimal implementation of **Retrieval-Augmented Generation (RAG)** using [LangChain](https://www.langchain.com/), [Groq API](https://console.groq.com/), and **Meta’s LLaMA3-8B model**. It's designed for rapid prototyping, learning, and extending into document-based QnA systems with blazing-fast inference through Groq’s LPUs (Language Processing Units).

> 🧠 No OpenAI key required. 100% open-source LLM with GPU-free backend.

---

## 🚀 Features

- ✅ Query LLaMA3 via Groq API with LangChain integration
- ✅ Uses `getpass()` for secure API key handling (no hardcoded secrets)
- ✅ LangSmith-compatible for tracing/debugging
- ✅ Clean starter for integrating PDF/CSV/YouTube-based RAG
- ✅ Hosted model (no local GPU/downloads needed)

---

## 🧠 What is RAG?

**Retrieval-Augmented Generation (RAG)** combines:
- 🔹 **Document retrieval** from a knowledge base (e.g., PDFs)
- 🔹 **LLMs** to generate answers from retrieved context

In this starter project, we're focusing on the **LLM backend** powered by Groq + LangChain.

---

## ⚙️ Tech Stack

| Layer        | Tool/Service            |
|--------------|-------------------------|
| LLM Backend  | LLaMA3-8B (8192 tokens) |
| Provider     | Groq API                |
| Framework    | LangChain               |
| Dev Tools    | Google Colab, Python    |
| Tracing      | LangSmith (optional)    |

---

## 📦 Setup Instructions

### 1. 🔧 Clone or Open the Notebook

2. ✅ Install Dependencies

!pip install langchain langchain-groq

3. 🔑 Set Your API Keys Securely
import getpass
import os

# LangChain (LangSmith)
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = getpass.getpass("Enter LangChain API key: ")

# Groq
os.environ["GROQ_API_KEY"] = getpass.getpass("Enter Groq API key: ")
Create LangSmith API Key
Create Groq API Key

4. 🤖 Load LLM and Query

from langchain_groq import ChatGroq
llm = ChatGroq(model="llama3-8b-8192")
response = llm.invoke("What is Retrieval-Augmented Generation?")
print(response)
📁 Project Structure

📂 SimpleRAG
├── SimpleRAG.ipynb        # Main Google Colab notebook
├── README.md              # Project description and setup
└── requirements.txt       # (Optional) Package requirements
🛠️ Future Enhancements
📄 PDF/CSV/Text-based document loaders

🔍 Add vector store (FAISS, ChromaDB, Pinecone)

🌐 Streamlit/Flask UI interface for deployment

🧩 Integrate LangGraph for multi-step workflows

🙌 Contributing
Contributions are welcome! Please create an issue or submit a pull request if you'd like to improve this project or add features.

📜 License
This project is licensed under the MIT License — free to use, modify, and share.
