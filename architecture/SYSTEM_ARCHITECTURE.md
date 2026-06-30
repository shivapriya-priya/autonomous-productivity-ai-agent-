# System Architecture

## High-Level Design

```
                User
                  │
                  ▼
        React Frontend
                  │
                  ▼
          FastAPI Backend
                  │
        ┌─────────┴─────────┐
        │                   │
        ▼                   ▼
 Agent Controller      Memory Manager
        │                   │
        ├──────────────┐    │
        ▼              ▼    ▼
 Gmail API      Calendar API  FAISS
        │
        ▼
   Gemini LLM
```

---

## Components

### Frontend

- React
- Vite

### Backend

- FastAPI

### AI Layer

- Gemini
- LangGraph
- LangChain

### Storage

- SQLite
- FAISS

### External APIs

- Gmail API
- Google Calendar API
- Google Drive API