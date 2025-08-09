
# 🧠 RAG with Milvus (Lite) — Project 23

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![Milvus](https://img.shields.io/badge/Milvus-Lite-orange)
![HuggingFace](https://img.shields.io/badge/Deploy-HF_Spaces-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Overview
This project implements a **Retrieval-Augmented Generation (RAG)** pipeline using **Milvus Lite** as the vector database and **Streamlit** as the frontend.

It allows you to:
- Upload `.pdf` or `.txt` files
- Ingest and chunk documents
- Create embeddings using `BAAI/bge-m3`
- Store and search embeddings in **Milvus Lite**
- Optionally rerank results with a **CrossEncoder**
- Generate answers using OpenAI's API with citations

🚀 **Deployed Live on Hugging Face Spaces** → [Click here](YOUR_HF_SPACE_URL)

---

## ⚙️ Tech Stack
- **Frontend:** Streamlit
- **Vector DB:** Milvus Lite (can be switched to Zilliz Cloud)
- **Embeddings:** BAAI/bge-m3 (SentenceTransformers)
- **Reranker:** BAAI/bge-reranker-base
- **LLM:** OpenAI GPT (gpt-4o-mini by default)
- **Deployment:** Hugging Face Spaces

---

## 📂 Project Structure
```
project23_rag_milvus_streamlit/
│── app.py              # Main Streamlit app
│── milvus_io.py        # Milvus Lite/Zilliz wrapper
│── rag_utils.py        # Chunking, embeddings, reranking
│── config.py           # Configurations & model params
│── requirements.txt    # Python dependencies
│── .env.example        # Example for env variables
│── README.md           # Project documentation
│── LICENSE             # Open-source license
```

---

## 🚀 Setup Instructions

### 1️⃣ Clone Repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2️⃣ Install Requirements
```bash
pip install -r requirements.txt
```

### 3️⃣ Create `.env` file
```env
OPENAI_API_KEY=your_openai_api_key_here
MILVUS_URI=                         # leave blank for Milvus Lite
MILVUS_TOKEN=                       # leave blank for Milvus Lite
```

### 4️⃣ Run Locally
```bash
streamlit run app.py
```

---

## 🌐 Deployment on Hugging Face Spaces
- Create a **Streamlit Space** on Hugging Face
- Add `requirements.txt` & `.env` as secrets
- Push your code to the Space
- Set `OPENAI_API_KEY` in HF Secrets

---

## 📸 Screenshots
### Home Interface
![Screenshot1](screenshots/home.png)

### Upload & Ingest
![Screenshot2](screenshots/ingest.png)

### Query Answering
![Screenshot3](screenshots/qa.png)

---

## 📚 References
- [Milvus Documentation](https://milvus.io/docs)
- [SentenceTransformers](https://www.sbert.net/)
- [Streamlit Docs](https://docs.streamlit.io/)
- [Hugging Face Spaces](https://huggingface.co/spaces)

---

## 📜 License
This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
