# pdf-chat-gemini

A Retrieval-Augmented Generation (RAG) app that lets you upload PDF documents and ask natural language questions about their content. Built with Streamlit, LangChain, FAISS, and Google Gemini Pro. Answers are grounded strictly in your uploaded documents — no hallucination, no guessing.

---

## Demo

> Upload any PDF → Ask anything → Get precise, context-aware answers powered by Gemini Pro.

---

## Features

- Upload single or multiple PDFs simultaneously
- Semantic search across all uploaded content using FAISS
- Answers grounded strictly in document context — refuses to guess if the answer isn't there
- Fully local vector store — no external database required
- Clean sidebar UI via Streamlit

---

## Tech Stack

| Layer | Tool |
|---|---|
| UI | Streamlit |
| PDF Parsing | PyPDF2 |
| Text Splitting | LangChain `RecursiveCharacterTextSplitter` |
| Embeddings | Google Generative AI `embedding-001` |
| Vector Store | FAISS (local) |
| LLM | Gemini Pro via `langchain-google-genai` |
| Config | `python-dotenv` |

---

## How It Works

```
PDF Upload
    │
    ▼
Text Extraction (PyPDF2)
    │
    ▼
Chunking — 10,000 chars, 1,000 overlap (LangChain)
    │
    ▼
Embedding + FAISS Index (Google embedding-001)
    │
    ▼
User Question ──► Similarity Search ──► Gemini Pro ──► Answer
```

1. **Extract** — PyPDF2 reads every page of every uploaded PDF and concatenates the raw text
2. **Chunk** — LangChain splits the text into overlapping segments so context is never lost at boundaries
3. **Embed & Index** — Google's `embedding-001` model converts chunks to vectors; FAISS stores them locally
4. **Retrieve & Answer** — On each question, the most relevant chunks are fetched and passed to Gemini Pro with a strict prompt: if the answer isn't in the document, say so

---

## Project Structure

```
pdf-chat-gemini/
│
├── app.py                  # Streamlit app — all core logic
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.9+
- A Google API key — get one free at [Google AI Studio](https://makersuite.google.com/app/apikey)

### 1. Clone the repo

```bash
git clone https://github.com/vedanshu-singh/pdf-chat-gemini.git
cd pdf-chat-gemini
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up your API key

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_api_key_here
```

### 5. Run the app

```bash
streamlit run app.py
```

Then open `http://localhost:8501` in your browser.

---

## Usage

1. Use the **sidebar** to upload one or more PDF files
2. Click **Submit & Process** and wait for the ✅ success confirmation
3. Type your question in the main input field and press Enter
4. Read the answer — sourced directly from your documents

---

## Key Design Decisions

- **Strict grounding** — the system prompt explicitly instructs Gemini to respond with *"answer is not available in the context"* rather than fabricate anything outside the uploaded content
- **Chunking with overlap** — a 1,000-character overlap between 10,000-character chunks ensures that answers split across chunk boundaries are never missed
- **Local vector store** — FAISS runs entirely on your machine after the initial embedding step; no cloud vector DB or additional API is needed

---

## License

MIT — free to use, fork, and adapt.
