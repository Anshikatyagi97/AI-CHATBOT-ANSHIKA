# AI SkillNova Agentic RAG Chatbot Backend

Production-Grade Retrieval-Augmented Generation (RAG) Backend System with Reliability, Observability, and Real-Time Streaming Support.

---

# Project Overview

This project is an Agentic RAG-based AI chatbot backend developed during the Deep Learning Internship at UptoSkills.

The system retrieves relevant knowledge base documents using semantic vector search and generates grounded AI responses using Large Language Models (LLMs).

The backend focuses on:

- RAG Reliability
- Retrieval Filtering & Reranking
- Observability & Monitoring
- SSE Real-Time Streaming
- FastAPI REST APIs
- LangGraph Workflow Orchestration
- Multi-LLM Support
- Graceful Escalation Handling

---

# Features

## Core Features

- Agentic Retrieval-Augmented Generation (RAG)
- Semantic document retrieval using FAISS
- Dynamic document grading and reranking
- Confidence-aware response generation
- Multi-LLM support (Groq + Gemini)
- Session-based conversations
- FastAPI backend APIs
- SSE streaming responses

---

## Backend Enhancements Implemented

### Retrieval Observability
- Retrieval query logging
- Latency monitoring
- Retrieved document previews
- Debugging support

### Dynamic Document Grading
- Keyword-overlap relevance scoring
- Confidence-based filtering
- Document reranking

### Retrieval Filtering
- Low-quality chunk removal
- Improved grounding
- Reduced hallucination probability

### SSE Real-Time Streaming
- Incremental response streaming
- Event-based streaming
- Non-blocking asynchronous communication

### LLM Observability
- Provider tracking
- Token estimation
- Response latency monitoring
- Failure tracing

### Graceful Escalation Handling
- Fallback responses
- Confidence-aware escalation
- Stable error handling

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| FastAPI | REST API framework |
| LangGraph | Agentic workflow orchestration |
| FAISS | Vector similarity retrieval |
| HuggingFace Embeddings | Semantic embeddings |
| Groq API | LLM inference |
| Gemini API | Fallback LLM |
| LangChain | RAG utilities |
| SQLAlchemy | Database ORM |
| PostgreSQL | Session storage |
| Python | Core backend language |
| SSE | Real-time response streaming |

---

# Project Structure

```bash
backend/
│
├── agent/
│   ├── graph.py
│   ├── nodes.py
│   ├── prompts.py
│   └── state.py
│
├── retriever/
│   └── vectorstore.py
│
├── knowledge_base/
│
├── tools/
│
├── evaluation/
│
├── logs/
│
├── main.py
├── database.py
├── cache.py
├── guardrails.py
├── requirements.txt
├── .env.example
└── README.md
```

---

# API Endpoints

## Root Endpoint

```http
GET /
```

Returns API status.

---

## Create Session

```http
GET /api/session
```

Creates a chatbot session.

---

## Chat Endpoint

```http
POST /api/chat
```

Generates grounded AI responses.

### Sample Request

```json
{
  "message": "What is SkillNova AI?",
  "session_id": "test123"
}
```

---

## Streaming Chat Endpoint

```http
POST /api/chat/stream
```

Streams AI responses using Server-Sent Events (SSE).

---

## Health Check

```http
GET /api/health
```

Checks backend health status.

---

# Installation & Setup

## Step 1 — Download Project

Download the ZIP file and extract it.


---

## Step 2 — Create Virtual Environment

Open terminal inside backend folder.

### Windows

```bash
python -m venv venv
```

Activate environment:

```bash
venv\Scripts\activate
```

---

## Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

## Step 3.1 — Install Node Packages

If the project contains `package.json`, install Node dependencies using:

```bash
npm install
```

This will automatically install all required frontend/backend Node modules from `package.json`.

---

## Verify Node Installation

Check installed versions:

```bash
node -v
npm -v
```

If Node.js is not installed, download it from:

https://nodejs.org/

Install the LTS version.
---

## Step 4 — Configure Environment Variables

Create a `.env` file inside backend folder.

Add:

```env
GROQ_API_KEY=your_groq_api_key
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=your_database_url
OPENAI_API_KEY=your_openai_api_key
```

---

# Running the Project

Start the FastAPI server:

```bash
python main.py
```

OR

```bash
uvicorn main:app --reload
```

---

# Access Swagger UI

Open browser:

```text
http://127.0.0.1:8000/docs
```

---

# Sample Workflow

1. User sends query
2. FastAPI receives request
3. LangGraph routes workflow
4. FAISS retrieves document chunks
5. Grading filters weak chunks
6. Reranking improves relevance
7. LLM generates grounded response
8. SSE streams response
9. Logs are recorded

---

# Observability Features

The backend logs:

- Retrieval latency
- LLM latency
- Provider usage
- Token estimation
- Retrieval count
- Graph execution flow
- Streaming events

---

# Example SSE Stream Output

```text
event: message
data: SkillNova

event: message
data: AI

event: done
data: completed
```

---

# Outcomes Achieved

- Real-time streaming responses
- Production-style observability
- Dynamic retrieval filtering
- Improved response grounding
- Stable fallback handling
- FastAPI API deployment
- LangGraph orchestration
- FAISS vector retrieval integration

---

# Future Enhancements

- Redis distributed caching
- WebSocket streaming
- Persistent vector databases
- Admin observability dashboard
- Advanced reranking models
- Multi-user scalability
- Authentication & authorization

---

# Enhanced By

Renu K G  
Computer Science & Engineering  
Bapuji Institute of Engineering and Technology  
Davanagere, Karnataka  

Internship Organization: UptoSkills

