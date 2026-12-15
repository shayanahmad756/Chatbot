# Chatbot

A chatbot built with LangGraph and Groq. It has a React + Vite frontend, a FastAPI backend, and a Streamlit app that still works.

## Features

- Streamed replies
- Conversations saved to SQLite, separated by chat name, and kept across restarts
- Temporary chats that are not saved
- DuckDuckGo web search with a five-minute in-memory cache
- Optional LangSmith tracing

## Tech stack

| Part | Tool |
|---|---|
| Workflow | LangGraph |
| Model | `openai/gpt-oss-120b` on Groq |
| Frontend | React + Vite (Streamlit also available) |
| API | FastAPI |
| Memory | SQLite |
| Tracing | LangSmith |

## Screenshot

<img width="959" height="434" alt="Conversation memory screenshot" src="https://github.com/user-attachments/assets/cc8f19f7-accc-464f-a3cd-9ec51ff88948" />

## Getting started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git
- A Groq API key
- A LangSmith API key (optional)

### Install (Windows PowerShell)

```powershell
git clone https://github.com/shayanahmad756/chatbot.git
cd chatbot
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Configure

Create a `.env` file in the project root:

```
GROQ_API_KEY=your_groq_key

# Optional: LangSmith tracing
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_key
LANGSMITH_PROJECT=chatbot
```

Omit the LangSmith lines to disable tracing. Do not commit this file.

## Run

### React + FastAPI

Start the API from the project root:

```powershell
python -m uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000
```

In a second terminal, start the frontend:

```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```

Open the URL Vite prints (usually http://localhost:5173). It proxies API requests to `http://127.0.0.1:8000`.

Production build, from `frontend/`:

```powershell
npm.cmd run build
```

Backend tests, from the project root:

```powershell
python -m unittest discover -s backend/tests -v
```

### Streamlit

```powershell
python -m streamlit run app.py
```

Then open http://localhost:8501.

### Terminal

```powershell
python chatbot.py
```

Type `exit` to quit.

## Project structure

```
chatbot/
├── backend/
│   ├── app/
│   │   ├── controllers/   # Route handlers
│   │   ├── core/          # Config and environment
│   │   ├── models/        # Request/response schemas
│   │   ├── repositories/  # LangGraph checkpoint access
│   │   ├── services/      # Chat logic and graph
│   │   └── main.py        # FastAPI app
│   └── tests/
├── frontend/              # React + Vite app
├── api.py                 # Compatibility entry point
├── app.py                 # Streamlit app
├── chatbot.py             # Compatibility exports and CLI
├── requirements.txt
└── README.md
```

## How it works

```
START → chat → END
```

The `chat` node sends the conversation history to the model. LangGraph stores each conversation in `chat_memory.db`, keyed by chat name.

## Limitations

- The full history is sent with every message, so long chats can hit token limits.
- There is no login. Anyone can open any chat by name.
