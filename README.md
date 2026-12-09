# Hi, I'm Dmitry Nakhmanovich 👋

**Python Backend & AI Automation Developer** · 1st-year Software Engineering student at **HSE University (НИУ ВШЭ, Программная инжерия ДРИП)**, Moscow · English **B2**

I build practical backend services and AI automation pipelines using **Python, FastAPI, Asyncio, Pydantic, SQLite**, and **OpenAI-compatible LLMs** (DeepSeek, OpenRouter, Ollama, OpenAI). I actively use AI coding assistants in my workflow while keeping strict engineering standards: schema validation, prompt-injection isolation, cost/loop guardrails, Docker, and automated `pytest` suites.

---

### 🚀 Featured Projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**job-scout-ai**](https://github.com/rissk1z/job-scout-ai) | Two-stage AI job screener collecting vacancies from Habr Career, Remotive, RemoteOK & HH, scoring via LLM, deduplicating in SQLite & sending Telegram digests | `Python` `Asyncio` `DeepSeek` `SQLite` `Telegram` `Docker` |
| [**ai-task-agent**](https://github.com/rissk1z/ai-task-agent) | Guardrailed AI agent with native Tool Calling (`create_task`, `list_tasks`, `complete_task`, notes), Pydantic v2 argument validation, `MAX_STEPS` protection & FastAPI/CLI | `Python` `FastAPI` `Pydantic` `Tool Calling` `SQLite` `Pytest` |
| [**mini-rag-assistant**](https://github.com/rissk1z/mini-rag-assistant) | Grounded RAG API with overlapping chunking, TF-IDF cosine retrieval, inline `[doc#chunk]` citations & explicit refusal guardrail when context is missing | `Python` `FastAPI` `RAG` `TF-IDF` `SQLite` `Docker` |
| [**ai-lead-triage**](https://github.com/rissk1z/ai-lead-triage) | Webhook lead-qualification service: strict Pydantic JSON extraction, `X-Webhook-Secret` & prompt-injection guard, CSV export & Telegram manager alerts | `Python` `FastAPI` `Pydantic` `Webhooks` `SQLite` `Telegram` |
| **Polymarket Signal Bot** *(Private)* | Async market signal monitor with WebSockets, Claude API (`web_search`), on-chain Polygon data, shadow-mode evals & Telegram alerts (`212` tests) | `Python` `aiohttp` `WebSockets` `aiogram 3` `SQLite` |

---

### 🛠 Tech Stack

- **Backend & Async:** Python 3.11+, FastAPI, Pydantic v2, asyncio, aiohttp, REST APIs, Webhooks
- **AI & Automation:** DeepSeek / OpenAI / Claude APIs, Tool Calling, Structured Output, RAG, Prompt-Injection Isolation
- **Data & Infra:** SQLite (WAL), Docker, Docker Compose, Git, GitHub Actions CI, Pytest

---

### 📫 Contacts

- **Telegram:** [@risskiz](https://t.me/risskiz)
- **Email:** [ndmitry2406@gmail.com](mailto:ndmitry2406@gmail.com)
- **GitHub:** [github.com/rissk1z](https://github.com/rissk1z)
