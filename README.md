# 📄 RAG-Based AI Agent for Students 🎓🤖

A **Retrieval Augmented Generation (RAG) AI Agent** built to help students get **accurate, syllabus-focused answers directly from their study materials**.  
This project was developed as a **Capstone Project** after completing the **5-Day AI Agentic Workshop conducted by Google Kaggle**.

---

## 🚀 Project Overview

General AI tools often provide:
- Answers that are **not aligned with the academic syllabus**
- Explanations that can cause **confusion during exam preparation**
- Sometimes even result in **loss of marks**

### ✅ This project solves that problem by:
- Allowing students to **upload their own PDFs (notes, textbooks, syllabus)**
- Using **RAG (Retrieval Augmented Generation)** to:
  - Search only within the uploaded documents
  - Generate **accurate, exam-focused answers**
- Providing a **ChatGPT-style UI** for easy interaction

---

## 🎯 Key Features

- 📂 Upload multiple PDF documents
- 🔍 Semantic search using **FAISS Vector Database**
- 🧠 Intelligent answers powered by **RAG architecture**
- 🤖 Gemini LLM integration (with fallback support)
- 💬 ChatGPT-style interface using **Gradio**
- ✅ Syllabus-aligned, source-based answers
- ⚡ Fast and efficient retrieval
- 🛑 Out-of-syllabus answers prevention

---

## 🛠️ Tech Stack

- **Python**
- **Google Gemini API**
- **FAISS (Vector Database)**
- **Sentence Transformers (Embeddings)**
- **PDFPlumber (PDF Parsing)**
- **Gradio (UI)**
- **Kaggle Notebooks**

---

## 🧠 Workshop Concepts Implemented

This project applies key concepts learned from the **Google Kaggle 5-Day AI Agentic Workshop**:

- AI Agent Creation
- Building & Testing Agents using Kaggle Notebooks
- Agent-to-Agent Communication
- Multimodal Agents
- Memory Management & Sessions
- Agent Observability & Logs
- Retrieval Augmented Generation (RAG)

---

## 🏗️ Project Architecture (High Level)

1. **PDF Upload**
2. **Text Extraction from PDFs**
3. **Chunking & Embedding Generation**
4. **Vector Storage using FAISS**
5. **Semantic Retrieval**
6. **Prompt Construction**
7. **LLM Answer Generation (Gemini)**
8. **Chat Interface using Gradio**

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
