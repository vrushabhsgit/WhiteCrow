# WhiteCrow

**A personal AI assistant that lives in Telegram and actually gets things done.**

No new app to download. No bloated web dashboard to babysit. Just text WhiteCrow like you would text a real assistant, and let it handle the work.

## Why WhiteCrow Exists

Most AI tools today are just glorified chatbots. They give you a wall of text and still expect you to do the actual work. 

Real life does not happen in a browser tab. When you need something researched, drafted, or sent, you should be able to fire off a quick message in Telegram and move on with your day.

WhiteCrow is built from day one to be a real, daily-driver personal assistant for myself and eventually for everyone else. That means solving the two things that break almost every AI agent in the wild:
1. **Memory that never dies:** Real tasks take minutes or hours, not seconds. If a server restarts mid-task, your assistant should not forget what it was doing.
2. **Trust before action:** An assistant should be autonomous on the boring stuff (searching, reading, drafting) and pause to ask you directly in chat before doing anything irreversible (like sending an email or confirming a booking).

## How It Works

WhiteCrow runs as a zero-UI action loop anchored inside Telegram:

`Telegram -> FastAPI Webhook -> LangGraph Runtime -> PostgreSQL State -> Tools`

*(Add your Excalidraw architecture diagram here: `![WhiteCrow Architecture](./docs/architecture.png)`)*

1. **You text a task:** Send a message in Telegram just like you would to a human assistant.
2. **It does the legwork:** WhiteCrow plans the steps and runs safe tools (like web search) automatically in the background.
3. **It asks when it matters:** Before executing a high-stakes action, WhiteCrow pauses its execution graph, saves its exact state to PostgreSQL, and sends you a quick confirmation in Telegram.
4. **It recovers from anything:** Even if the backend crashes or restarts while waiting for your reply, WhiteCrow picks up the exact conversation thread the second you reply and finishes the job.

## Under the Hood

Built to be simple, fast, and hard to break:

- **Interface:** Telegram Bot API (zero-UI)
- **Brain & Control Flow:** Python, LangGraph (`StateGraph`, `interrupt()`, `Command`)
- **Durable Memory:** PostgreSQL with `AsyncPostgresSaver` (`langgraph-checkpoint-postgres`)
- **Backend:** FastAPI, Uvicorn
- **Deployment:** Docker, Docker Compose

## Run It Yourself

### Requirements
- Python 3.11+
- PostgreSQL 15+ (or Docker)
- A Telegram Bot Token (via `@BotFather`)
- An LLM API Key

### 1. Clone the repo
```bash
git clone [https://github.com/vrushabhsgit/WhiteCrow.git](https://github.com/vrushabhsgit/WhiteCrow.git)
cd WhiteCrow
```

### 2. Set up your `.env`
```env
OPENAI_API_KEY=your_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
DATABASE_URL=postgresql://user:password@localhost:5432/whitecrow
WEBHOOK_URL=[https://your-domain.com/webhook/telegram](https://your-domain.com/webhook/telegram)
```

### 3. Boot it up with Docker
```bash
docker-compose up --build
```

Or run locally:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## What's Next

WhiteCrow is being built in public, one working milestone at a time:

- [x] Zero-UI Telegram architecture and spec
- [ ] Core reasoning loop with hard approval pauses (`interrupt()`)
- [ ] Crash-proof PostgreSQL state persistence
- [ ] Live Telegram webhook integration
- [ ] Self-correction loop (if you reject a draft with feedback, WhiteCrow rewrites and retries)
- [ ] Real-world browser actions and expanded tool integrations

## Building in Public

I am documenting the architecture, real failure modes, and engineering trade-offs as I build this. Follow the build log here *(link coming soon)*.

## License

MIT