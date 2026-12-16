# AI Assistant Bot

A personal Telegram assistant that chats, sets reminders, keeps your task list, searches the web and reads your files.

**Live demo:** TODO: add the bot link (only if you want the bot to be public)

**Screenshot:** TODO: add a screenshot of a chat with the bot

## The problem it solves

Reminders, tasks, web search and AI chat are usually in different apps. This bot puts them in one Telegram chat, and you use normal language: "remind me to see the doctor at 9 tomorrow". It can also use several AI providers. If the first one reaches its limit or fails, the bot moves to the next one.

## Features

- **Chat:** answers questions, writes and translates text. Earlier chats are saved, and you can go back to them.
- **Reminders:** one time, daily or weekly. They are restored after the bot restarts.
- **Task list:** add, show, complete and delete tasks.
- **Web search:** uses DuckDuckGo, so no extra key is needed.
- **Files:** reads PDF, Word (`.docx`), Excel (`.xlsx`), text files and images.
- **Memory:** remembers facts about you. You can see and delete them.
- **Provider queue:** Gemini, OpenAI, Groq, OpenRouter, Ollama or your own OpenAI-compatible provider.
- **Private mode:** only the Telegram IDs that you allow can use the bot.

The bot cannot understand voice messages or videos.

## Tech stack

- Python
- python-telegram-bot
- OpenAI SDK (for all OpenAI-compatible providers)
- SQLite (`aiosqlite`)
- APScheduler (reminders)
- Docker

## How to run

You need a bot token from [@BotFather](https://t.me/BotFather) and a key for at least one AI provider. Gemini ([aistudio.google.com](https://aistudio.google.com)) and Groq ([console.groq.com](https://console.groq.com)) have free plans.

### On your computer

```bash
git clone https://github.com/wcoder077/Ai-assistant_bot.git
cd Ai-assistant_bot
python -m venv .venv
source .venv/bin/activate      # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env           # Windows: Copy-Item .env.example .env
```

Write your values in `.env`, then start the bot:

```bash
python -m assistant.bot
```

### With Docker

```bash
cp .env.example .env
docker compose up -d --build
docker compose logs -f
```

The data is saved in the `./data` folder.

### Make the bot private

Send `/id` to the bot and write the number in `ALLOWED_USER_IDS`. If this value is empty, **everybody** can use your bot, and you pay for the AI requests.

## Environment variables

| Name | Default | What it is |
| --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` | none | Required. Token from BotFather |
| `ALLOWED_USER_IDS` | empty | Allowed Telegram IDs, separated by commas |
| `PROVIDERS` | `gemini,openai` | Order of AI providers. The first one is the main one |
| `<NAME>_API_KEY` | none | Provider key, for example `GEMINI_API_KEY`. A provider without a key is skipped (Ollama does not need one) |
| `<NAME>_MODEL` | depends on provider | Model name, for example `GEMINI_MODEL` |
| `<NAME>_BASE_URL` | known providers are set | Needed only for your own provider |
| `BOT_MAX_TOKENS` | empty | Limit for the answer length |
| `BOT_REASONING_EFFORT` | empty | `minimal`, `low`, `medium` or `high`, only for reasoning models |
| `DEFAULT_TIMEZONE` | `Asia/Tashkent` | Time zone for reminders |
| `DB_PATH` | `data/assistant.db` | SQLite file |
| `HISTORY_LIMIT` | `40` | How many last messages the model gets |
| `SEARCH_RESULTS` | `5` | Results for one web search |

## Commands

| Command | What it does |
| --- | --- |
| `/start` | Start the bot |
| `/new` | Start a new chat |
| `/chats` | List of chats |
| `/reminders` | List of reminders |
| `/tasks` | List of tasks |
| `/memory` | What the bot remembers about you |
| `/help` | Help |
| `/id` | Your Telegram ID |

## Project structure

```text
assistant/
  bot.py          Telegram handlers and start of the bot
  agent.py        Conversation with the model, system prompt, provider fallback
  tools.py        Tools for the model: search, reminders, tasks, memory
  reminders.py    Plans and sends reminders
  files.py        Prepares Telegram files for the model
  formatting.py   Markdown to Telegram HTML
  db.py           SQLite database
  config.py       Settings from .env
```

## Status and roadmap

The main features are complete.

- [ ] Add automatic tests
- [ ] Add a screenshot
