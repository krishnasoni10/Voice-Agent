<div align="center">

# Nova — Agentic Voice & Web AI Assistant

**By Krishna Soni · Delhi Technological University (DTU)**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama%203.3%2070B-F55036?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-RAG%20%26%20Memory-FF6B35?style=for-the-badge)
![Playwright](https://img.shields.io/badge/Playwright-Automation-2EAD33?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Author](https://img.shields.io/badge/Author-Krishna%20Soni%20%7C%20DTU-1f6feb?style=for-the-badge)

**An agentic, voice-first and web-enabled personal AI assistant built by Krishna Soni (DTU), powered by Groq inference with three-tier memory, hybrid PDF RAG, Playwright browser automation, Gmail/Calendar integration, scheduled tasks, and multi-agent orchestration.**

[Features](#-features) • [Architecture](#-architecture) • [Quick Start](#-quick-start) • [Tools](#-built-in-tools) • [API](#-api-overview) • [Configuration](#-configuration) • [Docker](#-docker)

</div>

---

## ✨ Features

| Category | Capabilities |
|---|---|
| 🖥️ **Web UI** | Multi-view web interface (`Chat`, `Memory`, `Documents`, `Automations`, `Agents`) served by FastAPI with WebSocket live updates, reasoning trace drawer, PDF upload, and browser mic push-to-talk |
| 🎙️ **CLI Voice Mode** | Local wake word detection (`alexa`, `hey jarvis` via `openwakeword`), VAD recording (`webrtcvad` + `sounddevice`), Groq Whisper STT (`whisper-large-v3`), and ElevenLabs TTS with offline `pyttsx3` fallback |
| 🧠 **Three-Tier Memory** | Short-term rolling conversation window (10 turns) · Long-term user facts & behavioral preferences (MongoDB or local `user_memory.json`) · Episodic semantic turn history (ChromaDB + `all-MiniLM-L6-v2`) |
| 🔍 **Hybrid RAG Pipeline** | PDF text extraction (`PyMuPDF`), chunking, and hybrid BM25 (`rank-bm25`) + semantic vector retrieval (ChromaDB) |
| 🤖 **Agentic Loop** | Iterative tool-calling loop (`AgentCore`, max 10 steps) with failed tool-call recovery and human-in-the-loop confirmation for high-risk actions |
| 🌐 **Multi-Agent Orchestrator** | LLM workflow planner delegating complex goals across specialist `research`, `browser`, `email`, `calendar`, `general`, and `nova` agents |
| 🛠️ **Integrations** | DuckDuckGo search, weather (`wttr.in`), sandboxed Python execution, Playwright web automation, Gmail (OAuth2 or App Password SMTP/IMAP), Google Calendar, reminders, and APScheduler background jobs |
| 🔒 **Guardrails & Auth** | Regex/heuristic prompt-injection screening, output secret scrubbing (`[redacted]`), tool confirmation modal/prompt, and optional JWT auth (`AUTH_ENABLED=true`) |

---

## 🏗️ Architecture

```text
Personal_AI_Assistant/
├── main.py                      # Voice CLI entry point (wake word → STT → AgentCore → TTS)
├── server.py                    # FastAPI web server (REST API, WebSocket /ws, serves ui/)
├── cli_test.py                  # Interactive text-only CLI tester
├── Dockerfile                   # Multi-stage Python 3.10-slim container build
├── requirements.txt             # Production dependencies
├── requirements-dev.txt         # Dev & test dependencies (pytest, mongomock)
├── TESTING_MANUAL.md            # Comprehensive manual & API testing guide
├── .github/workflows/test.yml   # GitHub Actions CI workflow (pytest src/ -v)
├── src/
│   ├── agent.py                 # AgentCore — iterative reasoning & tool-calling loop
│   ├── orchestrator.py          # Multi-agent workflow planner & executor
│   ├── memory.py                # UserMemory — facts & preferences (MongoDB / JSON fallback)
│   ├── memory_episodic.py       # EpisodicMemory — past-turn semantic recall (ChromaDB)
│   ├── guardrails.py            # Prompt-injection screening, secret scrubbing, HIGH_RISK_TOOLS
│   ├── auth.py                  # JWT + bcrypt auth helpers (PyJWT)
│   ├── database.py              # MongoDB connection manager
│   ├── models.py                # Auth Pydantic schemas
│   ├── scheduler.py             # Persistent background task scheduler (APScheduler)
│   ├── audio/
│   │   ├── mic.py               # EnhancedMicrophone (sounddevice + webrtcvad + openwakeword)
│   │   ├── wakeword.py          # openWakeWord & text wake-word detectors
│   │   ├── ring_buffer.py       # Audio ring buffer
│   │   └── tts.py               # TTSEngine (ElevenLabs + pyttsx3 fallback)
│   ├── rag/
│   │   └── retriever.py         # PDF ingestion, chunking, ChromaDB + BM25 hybrid retrieval
│   └── tools/
│       ├── __init__.py          # Tool & ToolRegistry (OpenAI/Groq tool schema adapter)
│       ├── builtins.py          # get_current_datetime, web_search, get_weather
│       ├── general_tools.py     # execute_python, http_fetch, read_file
│       ├── browser.py           # Playwright navigation, extraction, search & booking helpers
│       ├── plugin_adapter.py    # Plugin-style server wrapper for email & calendar tools
│       ├── google_auth.py       # Google OAuth2 flow (credentials.json → token.json)
│       ├── email_tool.py        # Gmail API + SMTP/IMAP App Password fallback
│       ├── calendar_tool.py     # Google Calendar API CRUD tools
│       ├── reminders.py         # ReminderService & set_reminder tool
│       ├── automation.py        # schedule_task, list_scheduled_tasks, cancel_task
│       └── rag_tool.py          # search_documents, list_documents
└── ui/
    ├── index.html               # Single-page web interface
    ├── app.js                   # Frontend client (REST + WebSocket + browser mic/TTS)
    └── styles.css               # UI styling
```

### Agent Reasoning Loop (`src/agent.py`)

```text
User Input
    │
    ▼
sanitize_input()   ──► Flags & logs potential prompt-injection patterns (non-blocking)
    │
    ▼
Assemble Context   ──► System prompt + user facts + behavioral preferences
    │                  + episodic recall + rolling history (last 10 turns)
    ▼
LLM Call (Groq)    ──► Default: llama-3.3-70b-versatile (configurable via GROQ_MODEL)
    │
    ├── Text Response ──► scrub_output() ──► User
    │
    └── Tool Call ──► Check confirmation (HIGH_RISK_TOOLS / booking / schedule_task)
                          │
                          ├── Confirmed ──► Execute Tool ──► Feed result back (max 10 steps)
                          └── Declined  ──► Return cancellation JSON to agent
```

### Multi-Agent Orchestrator (`src/orchestrator.py`)

Complex goals sent to `POST /api/workflow` are decomposed by the LLM planner across specialized tool subsets:

- **`research`**: `web_search`, `browser_search_web`, `search_documents`, `get_current_datetime`
- **`browser`**: `browser_navigate`, `browser_extract_text`, `browser_search_web`, `browser_search_and_book`
- **`email`**: `draft_email`, `send_email`, `list_emails`
- **`calendar`**: `create_calendar_event`, `list_calendar_events`, `delete_calendar_event`, `get_current_datetime`
- **`general`**: `execute_python`, `http_fetch`, `read_file`
- **`nova`**: Full tool access (fallback)

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.10+** (CI runs on Python 3.10)
- **[Groq API key](https://console.groq.com)** (required for LLM inference and Whisper STT)
- **MongoDB** (optional — used for user auth and cloud memory persistence; otherwise memory uses local `user_memory.json`)
- **Playwright Chromium** (optional — required for browser automation tools)

### 1. Clone & Install

```bash
git clone https://github.com/krishnasoni10/Voice-Agent.git
cd Voice-Agent

# Create and activate a virtual environment
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Optional: install Playwright Chromium for browser automation
playwright install chromium
```

### 2. Configure Environment

Copy `.env.example` to `.env` and fill in your keys:

```env
# Required
GROQ_API_KEY=your_groq_api_key_here

# Optional — LLM model
GROQ_MODEL=llama-3.3-70b-versatile

# Optional — ElevenLabs TTS (falls back to offline pyttsx3 if omitted)
ELEVENLABS_API_KEY=your_elevenlabs_api_key_here

# Optional — MongoDB for persistent user memory & JWT auth users
MONGODB_URI=mongodb://localhost:27017

# Optional — Gmail SMTP/IMAP fallback (used when credentials.json is absent)
EMAIL_ADDRESS=you@gmail.com
EMAIL_PASSWORD=your_16_char_app_password

# Optional — Browser automation headless mode ("true" or "false")
BROWSER_HEADLESS=false

# Optional — Web server JWT auth (disabled by default)
AUTH_ENABLED=false
SECRET_KEY=replace_with_a_strong_random_secret
```

> **Google OAuth Setup (optional, for Gmail API & Google Calendar):**
> Place your OAuth Client ID JSON from Google Cloud Console as `credentials.json` in the project root. Run `python verify_google.py` locally to complete the OAuth consent flow and generate `token.json`.

### 3. Run the Application

**Web UI mode (recommended):**
```bash
uvicorn server:app --reload --port 8000
# Open http://localhost:8000
```

**Voice assistant mode (CLI microphone + wake word):**
```bash
python main.py
# Say "hey jarvis" or "alexa" to wake Nova
```

**Text-only CLI mode:**
```bash
python cli_test.py
```

---

## 🛠️ Built-in Tools

All tools are registered in `ToolRegistry` (`src/tools/__init__.py`) and exposed in OpenAI-compatible function-calling format:

| Tool | Module | Description |
|---|---|---|
| `get_current_datetime` | `builtins.py` | Current local date, time, day of week, and timezone |
| `web_search` | `builtins.py` | Web search via DuckDuckGo (`ddgs`, no API key required) |
| `get_weather` | `builtins.py` | Current weather lookup via `wttr.in` |
| `execute_python` | `general_tools.py` | Run Python snippets in a subprocess with stripped env, static blacklist, and timeout |
| `http_fetch` | `general_tools.py` | Fetch raw text/JSON from an HTTP/HTTPS URL |
| `read_file` | `general_tools.py` | Read local text files |
| `browser_navigate` | `browser.py` | Navigate to a URL in Playwright Chromium |
| `browser_extract_text` | `browser.py` | Extract visible text from a webpage |
| `browser_search_web` | `browser.py` | Search DuckDuckGo in a real headless browser |
| `browser_search_and_book` | `browser.py` | Prepare search/booking flows on supported travel, shopping, and food sites (manual checkout required) |
| `draft_email` | `email_tool.py` | Save a Gmail draft (Gmail API or IMAP fallback) and return preview |
| `send_email` | `email_tool.py` | Send an email (Gmail API or Gmail SMTP fallback) |
| `list_emails` | `email_tool.py` | Fetch recent emails by label (Gmail API or IMAP fallback) |
| `create_calendar_event` | `calendar_tool.py` | Create a Google Calendar event |
| `list_calendar_events` | `calendar_tool.py` | List upcoming Google Calendar events |
| `delete_calendar_event` | `calendar_tool.py` | Delete a Google Calendar event by ID |
| `set_reminder` | `reminders.py` | Schedule a timed reminder persisted in `reminders.json` |
| `search_documents` | `rag_tool.py` | Hybrid semantic + BM25 search over indexed PDFs |
| `list_documents` | `rag_tool.py` | List all uploaded & indexed PDF documents |
| `schedule_task` | `automation.py` | Schedule recurring/one-shot agent tasks (`interval`, `cron`, `date`) |
| `list_scheduled_tasks` | `automation.py` | List active background scheduled tasks |
| `cancel_task` | `automation.py` | Cancel a scheduled task by ID |

### ⚠️ Confirmation Guardrails

Tools marked `requires_confirmation=True` (tracked in `src/guardrails.py` as `HIGH_RISK_TOOLS`), plus `browser_search_and_book` when `action="book"`, trigger a confirmation prompt before executing:

- `set_reminder` · `execute_python` · `read_file` · `send_email` · `create_calendar_event` · `delete_calendar_event` · `schedule_task` · `cancel_task` · `browser_search_and_book` (`action="book"`)

In Web Chat/Workflow mode, confirmations are pushed over WebSocket (`/ws`) to the UI confirmation modal and resolved via `POST /api/confirm` (30-second timeout).

---

## 📡 API Overview

`server.py` exposes the following endpoints alongside the UI at `/`:

| Endpoint | Method(s) | Purpose |
|---|---|---|
| `/` | `GET` | Serve the web UI (`ui/index.html`) |
| `/api/chat` | `POST` | Send a chat message with per-session history (`session_id`) |
| `/api/voice` | `POST` | Upload audio (`multipart/form-data`), transcribe with Whisper, and run agent |
| `/api/confirm` | `POST` | Approve or deny a pending high-risk tool confirmation |
| `/api/workflow` | `POST` | Execute a multi-agent workflow via `Orchestrator` |
| `/api/memory` | `GET`, `DELETE` | List or clear stored long-term user facts |
| `/api/memory/{index}` | `DELETE` | Delete a specific user fact by index |
| `/api/upload` | `POST` | Upload and index a PDF for RAG |
| `/api/documents` | `GET` | List indexed PDF documents |
| `/api/documents/{doc_id}` | `DELETE` | Remove an indexed PDF document |
| `/api/reminders` | `GET` | List reminders and pending count |
| `/api/tasks` | `GET`, `POST` | List or create scheduled background tasks |
| `/api/tasks/{task_id}` | `DELETE` | Cancel a scheduled task |
| `/api/plugins/servers` | `GET` | List plugin-style tool servers (`email`, `calendar`) |
| `/api/plugins/servers/{server}/tools` | `GET` | List tools on a plugin server |
| `/api/plugins/servers/{server}/tools/{tool}/execute` | `POST` | Execute a plugin tool directly |
| `/api/status` | `GET` | Check readiness of Browser, Email, Calendar, RAG, and Scheduler modules |
| `/api/auth/register`, `/api/auth/login`, `/api/auth/me` | `POST`, `POST`, `GET` | User registration, JWT login, and profile check |
| `/ws` | `WebSocket` | Real-time reminders, task notifications, and confirmation modals |

---

## 🧠 Memory System

Nova combines **three complementary memory layers**:

| Tier | Storage | Scope | Purpose |
|---|---|---|---|
| **Short-term** | In-memory per-session list | Active session | Rolling conversation window (last 10 turns) |
| **Long-term** | MongoDB (`MONGODB_URI`) or `user_memory.json` | Cross-session | Extracts and stores user facts (max 50) & behavioral preferences (max 20) via background LLM calls |
| **Episodic** | ChromaDB (`./nova_episodic_db`) | Cross-session | Semantic recall of older conversation turns using `all-MiniLM-L6-v2` (skips turns already in the rolling window) |

---

## ⚙️ Configuration

| Environment Variable | Default | Description |
|---|---|---|
| `GROQ_API_KEY` | — | **Required.** Groq API key for Llama inference & Whisper STT |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | Groq chat completion model |
| `ELEVENLABS_API_KEY` | — | Optional ElevenLabs TTS key (falls back to `pyttsx3`) |
| `MONGODB_URI` | `mongodb://localhost:27017` | Optional MongoDB connection URI (required if using `/api/auth/*`; `UserMemory` falls back to JSON when unset) |
| `EMAIL_ADDRESS` | — | Optional Gmail address for SMTP/IMAP fallback |
| `EMAIL_PASSWORD` | — | Optional Gmail App Password for SMTP/IMAP fallback |
| `BROWSER_HEADLESS` | `false` | Set `"true"` to force headless Chromium even during booking flows |
| `AUTH_ENABLED` | `false` | Set `"true"` to require JWT Bearer auth on `/api/chat` |
| `SECRET_KEY` | dev fallback | JWT signing key (must be set to a secure random string in production) |

---

## 🐳 Docker

The multi-stage `Dockerfile` builds a lightweight image running `server:app` on port `8000`:

```bash
# Build image
docker build -t nova-assistant .

# Run container
docker run -p 8000:8000 \
  -e GROQ_API_KEY=your_groq_api_key \
  -e SECRET_KEY=your_secure_secret \
  nova-assistant
```

> **Note:** Playwright Chromium binaries are excluded from the image in `Dockerfile` to keep size down. If you need browser automation inside Docker, run `playwright install chromium --with-deps` in the Dockerfile/container and set `BROWSER_HEADLESS=true`.

---

## 🧪 Testing

```bash
# Install dev/test dependencies
pip install -r requirements-dev.txt

# Run unit tests
pytest src/ -v
```

Automated CI runs `pytest src/ -v` on Python 3.10 via [`.github/workflows/test.yml`](.github/workflows/test.yml). See [TESTING_MANUAL.md](TESTING_MANUAL.md) for manual end-to-end and API testing steps.

---

## 📦 Tech Stack

| Layer | Technology |
|---|---|
| **LLM & STT** | [Groq](https://groq.com) (`llama-3.3-70b-versatile`, `whisper-large-v3`) |
| **TTS** | ElevenLabs + `pyttsx3` + `pygame` |
| **Voice Wake Word & VAD** | `openwakeword`, `webrtcvad-wheels`, `sounddevice` |
| **Web Backend** | FastAPI, Uvicorn, WebSockets |
| **Vector Store & Embeddings** | ChromaDB, `sentence-transformers` (`all-MiniLM-L6-v2`) |
| **RAG Parsing & Keyword Search** | `PyMuPDF` (`pymupdf`), `rank-bm25` |
| **Database** | MongoDB (`pymongo`) + local JSON fallbacks |
| **Browser Automation** | Playwright (Chromium) |
| **Google Integrations** | `google-api-python-client`, `google-auth-oauthlib` |
| **Task Scheduling** | APScheduler |
| **Authentication** | `PyJWT`, `bcrypt` |
| **Web Search** | `ddgs` (DuckDuckGo) |

---

## 👤 Author & License

**Krishna Soni** — Delhi Technological University (DTU)

Licensed under the [MIT License](LICENSE).
