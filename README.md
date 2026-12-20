# RAG Text Query AI

Lightweight local retrieval-augmented generation (RAG) notebooks in VS Code/Jupyter for querying Markdown notes and logs.

## Stack
- **Vector Store:** ChromaDB (local persistence)
- **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2`
- **Synthesis:** Google Gemini via `langchain-google-genai` (`gemini-3.5-flash-lite`, Free tier)
- **Config:** `python-dotenv` (`.env` is excluded via `.gitignore`)

## Notebooks
- `query_acct_logs.ipynb` — Accounting log queries, AI model and textfiles stays strictly offline, this block of code contains a download of GPT2 model, offline prompt, so information and files stay private. 
![alt text](image.png)
- `query_books.ipynb` — online prompt with gemini, query original texts, also generates an answer from gemini. need to set up your own google api in .env 
![alt text](image-1.png)
![alt text](image-2.png)

## Setup
1. Create a `.env` file in the project root with `GOOGLE_API_KEY=your_key_here`.
2. Install dependencies into your active kernel (`langchain-google-genai`, `chromadb`, `sentence-transformers`, `python-dotenv`).
3. Run the retrieval and synthesis cells (relevance gate set to `0.2`).

