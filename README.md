# Kenyan Constitution RAG Chatbot

## Overview
This project implements a Retrieval-Augmented Generation (RAG) chatbot that answers questions based on the **Kenyan Constitution**. By combining document retrieval with a powerful LLM, the chatbot provides contextually accurate answers sourced directly from the constitution.

## Features
- PDF Loader → Extracts text from the Constitution.
- Text Chunking → Splits text into manageable chunks for retrieval.
- Embeddings → Creates semantic vector representations using HuggingFace (MiniLM).
- Vector Database → Stores chunks in FAISS for fast similarity search.
- Groq LLM → Uses Groq’s Llama 3 models for generating accurate answers.
- RAG Pipeline → Combines document retrieval with LLM reasoning.
## Workflow
1. **Load Document** – The constitution is loaded from PDF using `PyPDFLoader`.  
2. **Chunking** – Text is split into overlapping chunks using `RecursiveCharacterTextSplitter`.  
3. **Embedding** – Each chunk is converted into a dense vector using `HuggingFaceEmbeddings`.  
4. **Vector Store** – Embeddings are stored in a FAISS index for similarity search.  
5. **User Query** – A user asks a question about the constitution.  
6. **Retrieval** – The most relevant chunks are retrieved from FAISS.  
7. **Response Generation** – `ChatGroq` (LLM) combines the retrieved text with the query to generate an answer.  

## Tech Stack
- **Python** – Core programming language  
- **LangChain** – Orchestration framework  
- **LangChain Community** – For PDF loading and FAISS vector store  
- **HuggingFace Embeddings** – For semantic representation of text  
- **Groq API (ChatGroq)** – LLM for natural language responses  

## Example
**User**: *"What does the Kenyan Constitution say about freedom of speech?"*  
**Bot**: *"According to Article 33 of the Constitution, every person has the right to freedom of expression, including freedom to seek, receive, or impart information and ideas."*