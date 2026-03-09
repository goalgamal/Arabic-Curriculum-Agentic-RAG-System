# Arabic Curriculum Agentic RAG System

This project is a sophisticated **Retrieval-Augmented Generation (RAG)** system tailored for the **Arabic Language Curriculum** (3rd Grade Secondary). It leverages state-of-the-art open-source LLMs and embedding models to provide clear, helpful, and context-aware educational support.

## 🚀 Key Features

* **Specialized Knowledge Base**: Comprehensive retrieval across multiple curriculum domains, including Grammar (النحو), Literature (الأدب والنصوص), Rhetoric (البلاغة), and Reading (القراءة).
* **Dual-Model Architecture**: Support for low-cost, high-efficiency models like `gpt-4o-mini` and `gemini-2.5-flash-lite`.
* **Custom Arabic Embeddings**: Optimized for the Arabic language using `GATE-AraBert-v1` from Omartificial Intelligence Space.
* **Agentic Persona**: A system prompt that defines the AI as a "Professional Arabic Teacher" who simplifies complex rules, provides numbered examples, and handles MCQ examination questions with reasoning.
* **Interactive UI**: A web interface built with **Gradio** for seamless user interaction.

## 🛠️ Technical Stack

* **Framework**: LangChain
* **Vector Store**: ChromaDB
* **Embeddings**: HuggingFace (`GATE-AraBert-v1`)
* **LLMs**: GPT-4o-mini, Gemini 1.5 Flash, and Open Source alternatives
* **Quantization**: BitsAndBytes (for optimized local inference)
* **Orchestration**: Python (dotenv, glob, pysqlite3)

## 📋 System Architecture

1. **Document Ingestion**: Loads `.md` files from organized curriculum sub-folders.
2. **Chunking Strategy**: Uses `RecursiveCharacterTextSplitter` with a chunk size of 500 and overlap of 50 to maintain context across paragraphs.
3. **Vectorization**: Documents are converted into 768-dimensional vectors.
4. **Retrieval & Generation**:
* Finds relevant context using similarity search.
* Constructs a teacher-persona response based on the retrieved context or general linguistic knowledge if context is unavailable.



## 📦 Installation & Setup

To run the notebooks, you will need the following dependencies:

```bash
pip install torch transformers bitsandbytes accelerate
pip install langchain-community langchain-huggingface langchain-chroma chromadb
pip install gradio sentence-transformers

```

## 🖥️ Usage

The repository contains two primary notebooks:

* `RAG_Model_Open_Source_V3.ipynb`: Focuses on the open-source pipeline, including vector database extraction and model loading.
* `RAGModelWithLangchain-OpenSource.ipynb`: Implements the LangChain workflow, visualization of the vector store using TSNE/Plotly, and the Gradio chat interface.
