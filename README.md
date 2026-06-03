# 🚗 Car Manual RAG Chatbot

An LLM-powered chatbot that answers driver questions using Retrieval Augmented Generation (RAG) on a real car manual. Built as a proof of concept for integrating vehicle documentation with AI assistants — designed to be hooked up to text-to-speech for in-vehicle use.

## Overview

This project uses **LangChain** and **OpenAI** to build a context-aware assistant that answers questions about car warning messages based on the MG ZS automobile manual. Instead of relying on the model's general knowledge, the chatbot retrieves the most relevant sections from the manual and generates grounded, accurate responses.

## How It Works

1. The car manual (HTML format) is loaded using LangChain's `UnstructuredHTMLLoader`
2. The document is split into chunks with `RecursiveCharacterTextSplitter`
3. Chunks are embedded using OpenAI's `text-embedding-3-small` and stored in a **Chroma** vector database
4. At query time, the top-k most relevant chunks are retrieved
5. A prompt is constructed with the retrieved context and sent to `gpt-4o-mini`
6. The response is clear, practical, and grounded in the manual

## Example

**Query:** *"The Gasoline Particular Filter Full warning has appeared. What does this mean and what should I do about it?"*

**Response:** *"The Gasoline Particular Filter Full warning indicates that the gasoline particular filter is full. You should consult an MG Authorised Repairer as soon as possible."*

## Tech Stack

- [LangChain](https://www.langchain.com/) — document loading, splitting, retrieval chain
- [OpenAI API](https://platform.openai.com/) — embeddings (`text-embedding-3-small`) + chat (`gpt-4o-mini`)
- [Chroma](https://www.trychroma.com/) — vector store for semantic search
- Python / Jupyter Notebook

## Project Structure

```
├── notebook.ipynb                  # Main notebook
├── data/
│   └── mg-zs-warning-messages.html # Car manual source
└── images/
    └── dashboard.jpg
```

## Getting Started

1. Clone the repo and install dependencies:

```bash
pip install langchain langchain-openai langchain-community langchain-chroma unstructured
```

2. Set your OpenAI API key:

```bash
export OPENAI_API_KEY=your_key_here
```

3. Run `notebook.ipynb`

## Use Case

This is a proof of concept for an in-vehicle AI assistant. The RAG pipeline ensures answers are always grounded in the actual manual — reducing hallucinations and making the system safe and reliable for drivers. The output is designed to integrate with text-to-speech software for hands-free use.
