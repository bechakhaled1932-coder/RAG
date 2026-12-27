# ENISo AI Pilot — Administrative Assistant (RAG)

A chat assistant that helps ENISo students find information about internships, the final-year project (PFE), registrations and other administrative procedures. It answers only from the school documents it has indexed, and shows the passages it used.

## Features

- **Answers grounded in documents:** the three most relevant passages are retrieved and given to the model as context.
- **Sources displayed:** each answer comes with the passages it is based on.
- **Several languages:** the question's language is detected (French, English, Arabic, Spanish, Italian, German, Russian, Chinese) and the model is asked to reply in the same one.
- **Local or cloud model:** Mistral 7B through Ollama when it is running, otherwise Llama 3.3 70B through the Groq API.
- **User feedback (optional):** 👍 / 👎 ratings stored in MongoDB. The app also works without MongoDB.

## How it works

```mermaid
flowchart LR
    D[Documents<br/>PDF, Word, text] --> S[Split into chunks<br/>500 characters, overlap 50]
    S --> E[Multilingual embeddings]
    E --> V[(ChromaDB)]
    Q[Question] --> L[Language detection]
    L --> R[Retrieve 3 passages]
    V --> R
    R --> M{Ollama running?}
    M -->|yes| O[Mistral 7B, local]
    M -->|no| G[Llama 3.3 70B, Groq API]
    O --> A[Answer and sources]
    G --> A
```

## Technology stack

| Part | Technologies |
| --- | --- |
| Language | Python |
| RAG pipeline | LangChain |
| Embeddings | Sentence Transformers (`paraphrase-multilingual-MiniLM-L12-v2`) |
| Vector database | ChromaDB |
| Models | Mistral 7B (Ollama), Llama 3.3 70B (Groq) |
| Interface | Streamlit |
| Feedback storage | MongoDB (optional) |

## Project structure

```text
├── app.py                # Streamlit application
├── front.py              # Page layout and styles
├── ingest.py             # Loads, splits and indexes the documents
├── rag_pipeline.py       # Retrieval, model choice, prompt, language detection
├── database.py           # Feedback storage in MongoDB
├── generate_dataset.py   # Builds a question/answer dataset with Groq
├── dataset_eniso.json    # Generated dataset
├── documents/            # Source documents
└── requirements.txt
```

## Getting started

```bash
git clone https://github.com/bechakhaled1932-coder/RAG.git
cd RAG
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Choose a model:

- **Local:** install [Ollama](https://ollama.com), then run `ollama pull mistral`.
- **Cloud:** create a `.env` file containing `GROQ_API_KEY=your_key`. This file is ignored by Git.

Start the app:

```bash
streamlit run app.py
```

The first start indexes the files in `documents/`. After adding or changing a document, delete the `vectordb/` folder and restart.

## Known limits

- No user accounts or authentication: to be added before any public deployment.
- No automated evaluation of answer quality yet.
- Small document base (four text files).

## Author

**Khaled Becha**, ICT engineering student at ENISo – [GitHub](https://github.com/bechakhaled1932-coder)
