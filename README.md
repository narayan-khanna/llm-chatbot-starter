# 🤖 llm-chatbot-starter

> LangChain + FastAPI chatbot with multi-turn memory, streaming responses, and tool-use. A production-ready starter for enterprise GenAI projects.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

---

## Why This Starter Exists

Most LLM chatbot tutorials show you a 20-line demo that breaks the moment you add real users, conversation history, or tools. This starter is built around the patterns that actually hold up in production.

---

## Features

- **Multi-turn memory** — Conversation buffer with configurable window size; no context blowout
- **Streaming** — Token-by-token SSE streaming so the UI feels instant
- **Tool-use** — LangChain agent with pluggable tools (web search, calculator, custom APIs)
- **Async FastAPI** — Non-blocking endpoints, ready for horizontal scaling
- **LLM-agnostic** — Swap OpenAI for AWS Bedrock, Anthropic, or a local model in one line
- **Session management** — Per-user conversation state with Redis or in-memory store

---

## Architecture

```
User → FastAPI → LangChain Agent → LLM (OpenAI / Bedrock)
                      ↓
                Tool Router → [Web Search | Calculator | Custom Tool]
                      ↓
               Memory Store (Redis / In-Memory)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| API Framework | FastAPI (async) |
| LLM Orchestration | LangChain |
| Memory | ConversationBufferWindowMemory + Redis |
| Streaming | Server-Sent Events (SSE) |
| LLM | OpenAI GPT-4o / AWS Bedrock Claude |
| Deployment | Docker + AWS ECS |

---

## Quick Start

```bash
git clone https://github.com/narayan-khanna/llm-chatbot-starter
cd llm-chatbot-starter
pip install -r requirements.txt
cp .env.example .env  # Add your API keys
uvicorn app.main:app --reload
```

---

## Connect

Building something similar or want to collaborate?

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Narayan_Khanna-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/narayank07051993/)
