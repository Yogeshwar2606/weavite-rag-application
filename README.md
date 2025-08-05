# Retrieval-Augmented Generation (RAG) Pipeline with LangChain, HuggingFace, and Weaviate

A production-ready RAG pipeline that enables semantic search and question answering over PDF documents using modern AI frameworks and vector databases.

## 🚀 Features

- **Document Processing**: PDF ingestion and intelligent text chunking
- **Vector Embeddings**: Semantic embeddings using HuggingFace sentence-transformers
- **Vector Database**: Document storage and retrieval using Weaviate
- **RAG Pipeline**: End-to-end question answering with context retrieval
- **Modern AI Stack**: LangChain, HuggingFace Transformers, Weaviate

## 🛠️ Technologies Used

- **LangChain**: Framework for building LLM applications and RAG pipelines
- **HuggingFace Transformers**: Sentence embeddings and text generation
- **Weaviate**: Vector database for semantic search
- **PyPDF**: PDF document processing
- **FastAPI**: (Optional) API endpoint creation
- **Python**: Core programming language

## 📋 Prerequisites

- Python 3.8+
- Weaviate Cloud instance (or local setup)
- HuggingFace account (optional, for model access)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-name>
   ```

2. **Install dependencies**
   ```bash
   pip install weaviate-client langchain tiktoken pypdf rapidocr-onnxruntime
   pip install sentence-transformers langchain-huggingface
   pip install transformers torch
   ```

3. **Set up Weaviate**
   - Create a Weaviate Cloud instance
   - Get your API key and URL
   - Update the configuration in the notebook

## 📖 Usage

### 1. Setup and Configuration
```python
# Configure Weaviate connection
weaviate_url = "your-weaviate-url"
weaviate_API_KEY = "your-api-key"

# Initialize embedding model
embedding_model = 'sentence-transformers/all-MiniLM-L6-v2'
```

### 2. Document Ingestion
```python
# Load PDF document
loader = PyPDFLoader("path/to/your/document.pdf")
pages = loader.load()

# Split into chunks
text_splitter = RecursiveCharacterTextSplitter(chunk_size=300, chunk_overlap=20)
docs = text_splitter.split_documents(pages)
```

### 3. Vector Database Setup
```python
# Store documents in Weaviate
vector_db = Weaviate.from_documents(docs, embedding, client=client, by_text=False)
```

### 4. Question Answering
```python
# Perform semantic search
results = vector_db.similarity_search("your question here", k=3)

# Generate answers using RAG pipeline
response = rag_chain.invoke("your question here")
```

## 🔧 Project Structure

```
├── weaviate.ipynb          # Main Jupyter notebook with RAG pipeline
├── README.md              # This file
├── requirements.txt       # Python dependencies
└── examples/             # Example documents and outputs
```

## 🎯 Key Components

### 1. **Document Processing**
- PDF loading and text extraction
- Intelligent text chunking with overlap
- Metadata preservation

### 2. **Embedding Generation**
- Sentence transformers for semantic embeddings
- 384-dimensional vector space
- Optimized for clustering and semantic search

### 3. **Vector Database**
- Weaviate integration for scalable storage
- Efficient similarity search
- Real-time document retrieval

### 4. **RAG Pipeline**
- Context retrieval from vector database
- Prompt engineering for question answering
- Language model integration for answer generation

## 🚀 Advanced Features

- **Semantic Search**: Find relevant documents using natural language queries
- **Context-Aware Answers**: Generate answers based on retrieved context
- **Scalable Architecture**: Handle large document collections
- **Production Ready**: Error handling and optimization

## 📊 Example Output

```
Question: "What is cast iron?"
Answer: "Cast iron is a group of iron-carbon alloys with a carbon content greater than 2%. 
The types of cast iron include gray cast iron, white cast iron, malleable cast iron, 
and ductile cast iron..."
```

## 🔮 Future Enhancements

- [ ] FastAPI endpoint for web API
- [ ] Multi-modal document support (images, tables)
- [ ] Advanced prompt engineering
- [ ] Memory systems for conversation context
- [ ] Docker containerization
- [ ] Performance optimization

## 🤝 Contributing

This project demonstrates modern AI/ML techniques including:
- RAG pipeline development
- Vector database integration
- LangChain framework usage
- HuggingFace transformers
- Production-ready AI systems

## 📝 License

This project is created for educational and demonstration purposes.

## 👨‍💻 Author

Built as part of AI/ML internship application showcasing expertise in:
- Autonomous AI agents
- RAG pipeline development
- Vector database systems
- Modern AI frameworks

---

**Note**: This project demonstrates the core skills required for building production-ready AI systems and RAG pipelines, making it an excellent portfolio piece for AI/ML roles. 