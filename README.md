# 📡 Telecom AI Advisor

**An AI-powered RAG assistant for comparing and recommending telecom offers in Morocco.**

Telecom AI Advisor is an intelligent application that helps users explore, compare, and find suitable telecommunications offers from **Inwi, Orange Maroc, and Maroc Telecom**.

It uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from telecom catalogs and generate contextual answers using an LLM.

## ✨ Features

- **AI Assistant:** Ask questions about telecom offers using natural language.
- **Offer Comparison:** Compare offers from different operators.
- **Smart Recommendations:** Get suggestions based on your needs and budget.
- **Semantic Search:** Retrieve relevant information from CSV and PDF documents.
- **Source Traceability:** Display references to the original documents.

## 🛠️ Tech Stack

- Python
- Streamlit
- LangChain
- ChromaDB
- Hugging Face / Sentence Transformers
- Google Gemini / Ollama
- PyMuPDF

## 🏗️ How It Works

The project follows a RAG architecture:

1. **Data Ingestion:** Extract telecom information from CSV and PDF files.
2. **Processing:** Clean and split documents into smaller chunks.
3. **Embeddings:** Convert text into vectors using a multilingual embedding model.
4. **Vector Storage:** Store embeddings in ChromaDB.
5. **Retrieval:** Search for relevant information based on the user's question.
6. **Generation:** Send the retrieved context to an LLM to generate an answer.

## 📂 Project Structure

```text
telecom-ai-advisor-off/
│
├── app.py             # Streamlit user interface
├── ingest.py          # Data processing and indexing
├── rag.py             # RAG pipeline and LLM interaction
├── requirements.txt   # Project dependencies
├── config.toml        # Streamlit configuration
├── .env               # Environment variables
│
├── data/              # CSV and PDF datasets (required)
└── chroma_db/         # Generated vector database
```

## 🚀 Installation & Execution

**1. Clone the repository**

```bash
git clone https://github.com/10ve-jaafar/telecom-ai-advisor-off.git
cd telecom-ai-advisor-off
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
```

Windows:
```bash
venv\Scripts\activate
```

Linux / macOS:
```bash
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file:

```env
GOOGLE_API_KEY=your_api_key
MODEL=gemini-flash-lite-latest
```

Alternatively, configure Ollama if you want to use a local LLM.

**5. Add your datasets**

Place the telecom CSV file at `data/offres.csv` and PDF catalogs inside `data/pdfs/`.

**6. Build the vector database**

```bash
python ingest.py
```

**7. Run the application**

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

## 👨‍💻 Author

**Jaafar Lamnayi**

Engineering Student – Telecommunications & Networks

[GitHub Profile](https://github.com/10ve-jaafar) · [Project Repository](https://github.com/10ve-jaafar/telecom-ai-advisor-off)

---

*Developed as an AI-powered application combining RAG, semantic search, and Large Language Models for the Moroccan telecommunications sector.*
