# 📄 Document Q&A Chatbot

A **RAG (Retrieval-Augmented Generation)** based chatbot that lets you upload PDF documents and ask questions about them in natural language. Built using LangChain, Google Embeddings, Groq LLM, and Streamlit.

---

## 🚀 Features

- 📁 Upload **multiple PDF files** at once
- 🔍 Intelligent **context retrieval** using similarity search
- 🧠 **RAG pipeline** — retrieves relevant chunks before answering
- 💬 **Multi-turn conversation** memory across the session
- ⚡ Fast responses powered by **Groq LLM**
- 🔄 Reset and upload new documents anytime
- 🛡️ Error handling for smooth user experience

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Framework | LangChain, LangGraph |
| LLM | Groq (LLaMA3-70B) |
| Embeddings | GoogleGenerativeAIEmbeddings(gemini-embedding-001) |
| Vector Store | InMemoryVectorStore |
| Frontend | Streamlit |
| PDF Loader | PyPDFDirectoryLoader |
| Memory | LangGraph InMemorySaver |
| Environment | Python dotenv |

---

## 🏗️ Architecture

```
User Uploads PDF
       ↓
PyPDFDirectoryLoader → Load Documents
       ↓
RecursiveCharacterTextSplitter → Chunk (size=1000, overlap=200)
       ↓
Google Embeddings → Convert to Vectors
       ↓
InMemoryVectorStore → Store Vectors
       ↓
User Asks Question
       ↓
Similarity Search → Retrieve Top 3 Relevant Chunks
       ↓
Groq LLM Agent → Generate Answer
       ↓
Streamlit UI → Display Response
```

---

## 📁 Project Structure

```
document-qa-chatbot/
├── rag.py          # Main application
├── requirements.txt    # Dependencies
├── README.md           # Project documentation
├── .env                # API Keys (never push this)
├── .gitignore          # Git ignore rules
└── doc_files/          # Temporary PDF storage (auto-created)
```

---

## ⚙️ Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/surisettyrahul/document-qa-chatbot.git
cd document-qa-chatbot
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Set Up Environment Variables
Create a `.env` file in the root directory:
```
GOOGLE_API_KEY=your_google_api_key_here
GROQ_API_KEY=your_groq_api_key_here
```

### 4. Run the App
```bash
streamlit run rag_app.py
```

---

## 📸 How to Use

1. **Upload PDFs** — Click the file uploader and select one or more PDF files
2. **Wait for Processing** — The app will load, chunk, and embed your documents
3. **Start Chatting** — Ask any question related to your uploaded documents
4. **Reset** — Click the 🔄 Reset button to upload new documents

---

## 📦 Requirements

```
langchain
langchain-community
langchain-groq
langchain-google-genai
langchain-text-splitters
langgraph
streamlit
python-dotenv
pypdf
```

---

## 🔧 Key Implementation Details

- **Chunk Size:** 1000 characters with 200 character overlap for better context continuity
- **Retrieval:** Top 3 most similar chunks retrieved per query
- **Agent:** ReAct agent with custom retrieval tool for accurate, grounded responses
- **Memory:** Thread-based conversation memory for multi-turn interactions


