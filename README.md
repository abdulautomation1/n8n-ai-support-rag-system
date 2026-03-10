# AI-Powered Support & RAG System

## Overview
Traditional support bots are often too rigid or too hallucination-prone. This system solves that by using **RAG (Retrieval-Augmented Generation)**. By grounding the AI in a specific technical knowledge base (Pinecone), the system ensures that responses are accurate, documented, and professional.

## Architecture & Logic
- **Intent-Based Routing:** A Switch node identifies if a query is 'General' or 'Technical' to optimize compute costs.
- **AI Agent Orchestration:** Uses OpenAI's GPT-4o (via LangChain nodes) to act as a reasoning engine.
- **Vector Retrieval:** Queries a Pinecone index with a **Top-K of 3**, ensuring the AI has the most relevant context without token bloat.
- **Conversation Persistence:** Implements a Window Buffer Memory to maintain context over multiple customer interactions.
- **Human-in-the-Loop:** Instead of sending emails automatically, the system creates a **Gmail Draft**, allowing a human agent to review and refine before hitting send.



## Tech Stack
- **n8n:** Workflow Orchestration
- **OpenAI:** LLM (GPT-4o) & Embeddings
- **Pinecone:** Vector Database for long-term technical memory
- **Gmail API:** Communication interface
