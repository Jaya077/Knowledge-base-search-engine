
# Knowledge Base Search Engine

Know Vault is an AI-powered **Knowledge Base Search Engine** built using **Retrieval-Augmented Generation (RAG)**. It enables users to search across multiple PDF and text documents, retrieve relevant information, and generate context-aware answers using Large Language Models (LLMs).

The system combines document processing, semantic search, vector-based retrieval, and LLM-powered response generation to make information extraction faster and more efficient.

## 🎯 Key Features

- **Multi-Document Ingestion:** Upload and process multiple PDF and text files.
- **Document Parsing:** Extract and split document content into manageable chunks.
- **Semantic Search:** Retrieve relevant information using vector embeddings.
- **Vector Database:** FAISS for efficient similarity-based retrieval.
- **RAG Pipeline:** Combines retrieved document context with user queries.
- **LLM Integration:** Uses Gemini API to generate concise, context-aware answers.
- **Interactive Querying:** Ask questions across the uploaded knowledge base.
- **Context-Based Responses:** Grounds generated answers in retrieved document content to reduce hallucinations.

## ⚙️ Tech Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| RAG Framework | LangChain |
| Vector Database | FAISS |
| LLM | Google Gemini API |
| Document Processing | PDF / Text Parsing |
| Frontend | HTML, Tailwind CSS, JavaScript |
| Environment Management | Python Virtual Environment |

## 🏗️ System Architecture

```text
       PDF / TXT Documents
                |
                v
       Document Ingestion
                |
                v
        Text Extraction
                |
                v
         Text Chunking
                |
                v
      Embedding Generation
                |
                v
          FAISS Index
                |
                |
       User Query Input
                |
                v
       Query Embedding
                |
                v
      Semantic Retrieval
                |
                v
      Relevant Text Chunks
                |
                v
       Context + User Query
                |
                v
          Gemini API
                |
                v
       Generated Answer
```

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/know-vault.git
cd know-vault
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Key

Create a `.env` file in the root directory:

```env
LLM_API_KEY=your_gemini_api_key
```

### 5. Run the Application

```bash
python app.py
```

Open the application at:

```text
http://127.0.0.1:5000
```

## 💡 How It Works

1. Upload multiple PDF or text documents.
2. Extract and divide document content into smaller chunks.
3. Generate vector embeddings for the extracted text.
4. Store embeddings in the FAISS vector index.
5. Submit a natural-language query.
6. Retrieve the most relevant document chunks using semantic similarity.
7. Pass the retrieved context and query to the Gemini API.
8. Generate a concise, context-aware response based on the retrieved information.

## 📁 Project Structure

```text
Know-Vault/
│
├── app.py                  # Flask backend
├── requirements.txt        # Project dependencies
├── .env                    # API configuration
├── .gitignore              # Git ignored files
│
├── templates/
│   └── index.html          # Frontend template
│
├── static/
│   ├── css/
│   └── js/
│
├── uploads/                # Uploaded documents
│
└── README.md
```

## 🔮 Future Improvements

- Support for additional document formats.
- Source citations with page numbers in generated answers.
- Conversation history and multi-turn querying.
- Improved retrieval using hybrid search and reranking.
- User authentication and document management.
- Support for multiple LLM providers and locally hosted models.

## 🧠 Evaluation Metrics

- **Retrieval Accuracy:** Relevance of retrieved document chunks.
- **Response Quality:** Accuracy and contextual relevance of generated answers.
- **Response Time:** Efficiency of retrieval and answer generation.
- **Hallucination Control:** Ability to generate answers grounded in retrieved content.

## 👨‍💻 Author

**Jaya Pandey**

**Student & Developer**

---

⭐ If you find this project useful, consider giving it a star!
