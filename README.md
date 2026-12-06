# WhiteCrow

A zero-UI, crash-proof personal action agent that lives inside Telegram.

Most AI agent demos break the moment a task takes longer than 30 seconds or requires a hard approval boundary. WhiteCrow is an open-source runtime built to solve two core reliability problems for autonomous assistants: **durable state across server restarts** and **deterministic human-in-the-loop approvals** directly inside chat.

## Architecture

WhiteCrow replaces traditional web dashboards with a messenger-first webhook architecture backed by PostgreSQL checkpointing.

`Telegram Bot -> FastAPI Webhook -> LangGraph State Machine -> PostgreSQL (AsyncPostgresSaver) -> Tools`

*(Add your Excalidraw architecture diagram here: `![Architecture](./docs/architecture.png)`)*

### How It Works
1. **Zero-UI Interface:** You send a task directly in Telegram. No dashboard or web app required.
2. **Webhook Receiver:** FastAPI receives the incoming Telegram update, maps the chat session to a persistent `thread_id`, and invokes the agent.
3. **Stateful Execution:** LangGraph runs the reasoning loop and calls safe, read-only tools (such as web search) automatically.
4. **Hard Approval Gate:** Before executing any risky or hard-to-reverse action (such as sending an external email or confirming a booking), the graph hits `interrupt()`, persists its exact state to PostgreSQL, and asks for confirmation in Telegram.
5. **Crash Recovery:** Because every step is checkpointed via `AsyncPostgresSaver`, the server can crash or restart while waiting for your reply. Once you approve or reject in chat, FastAPI resumes the exact `thread_id` using `Command(resume=...)`.

## Tech Stack

- **Agent Runtime:** Python, LangGraph (`StateGraph`, `interrupt()`, `Command`)
- **Persistence:** PostgreSQL, `langgraph-checkpoint-postgres` (`AsyncPostgresSaver`), `psycopg_pool`
- **Backend & Webhooks:** FastAPI, Uvicorn
- **Interface:** Telegram Bot API
- **Deployment:** Docker, Docker Compose

## Core Features (MVP)

- **Zero-UI Messenger Control:** Trigger tasks, monitor progress, and approve actions entirely from Telegram.
- **Crash-Proof Checkpointing:** Full state persistence in PostgreSQL so multi-hour tasks survive process restarts.
- **Deterministic Risk Boundaries:** Strict separation between auto-approved read tools and gated write/action tools.
- **Bounded Execution:** Automatic retry limits with clean `NEEDS_HUMAN` escalation when tools fail repeatedly.

## Quick Start

### Prerequisites
- Python 3.11+
- PostgreSQL 15+ (or Docker)
- A Telegram Bot Token (from `@BotFather`)
- LLM API Key

### 1. Clone the repository
```bash
git clone [https://github.com/vrushabhsgit/WhiteCrow.git](https://github.com/vrushabhsgit/WhiteCrow.git)
cd WhiteCrow
```

### 2. Configure environment variables
Create a `.env` file in the root directory:
```env
OPENAI_API_KEY=your_llm_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
DATABASE_URL=postgresql://user:password@localhost:5432/whitecrow
WEBHOOK_URL=https://your-public-url/webhook/telegram
```

### 3. Run with Docker (Recommended)
```bash
docker-compose up --build
```

### 4. Local Development Setup
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Roadmap

- [x] Architecture spec and zero-UI webhook design
- [ ] Core LangGraph state machine with `interrupt()` approval gate
- [ ] PostgreSQL durability with `AsyncPostgresSaver` and crash-recovery test
- [ ] FastAPI Telegram webhook integration
- [ ] Dockerized deployment and stress-test post-mortem
- [ ] v2: Reflexion self-correction loop on rejected actions and automated eval suite

## Engineering Log

Detailed architecture decisions, crash-recovery logs, and failure post-mortems are documented in the companion engineering teardown *(link coming soon)*.

## License

MIT