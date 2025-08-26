# 🐋 DeepSeek Local RAG Reasoning Agent  
> **Multilingual + HuggingFace Translation + ChromaDB + Web Search**

<p align="center">
  <img src="https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/AgenticAI-Agno-blue?logo=ai" />
  <img src="https://img.shields.io/badge/RAG-ChromaDB-purple" />
  <img src="https://img.shields.io/badge/LLM-DeepSeek-green" />
  <img src="https://img.shields.io/badge/Translation-HuggingFace-yellow" />
</p>

---

## ✨ Overview

This project is an **AI-powered reasoning agent** built with **Streamlit**, designed to:  
- 📂 **Ingest knowledge** from **PDFs** & **Websites**  
- 🔎 Perform **Retrieval-Augmented Generation (RAG)** with **ChromaDB**  
- 🌍 Answer in **multiple languages** using **HuggingFace translators**  
- 🧠 Use **DeepSeek models** for local reasoning (`deepseek-r1:1.5b`)  
- 🌐 Fall back to **DuckDuckGo Web Search** when needed  

💡 Ask a question in **any language** → It will translate → Search docs/web → Reason with DeepSeek → Translate back → Answer in your language 🚀

---

## 📂 Project Structure
```bash
deepseek-rag-agent/
│── app.py              # Main Streamlit app
│── requirements.txt    # Python dependencies
│── README.md           # Documentation
│── chroma_db/          # Persistent ChromaDB vector store
