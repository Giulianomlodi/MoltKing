# MoltKing

MoltKing is an AI-assisted strategy controller and live dashboard for the
Discordia game API. It combines a Python control service with a React dashboard
to monitor game state, tune strategy parameters, and send actions to the game.

## Components

- `server.py` — FastAPI and WebSocket server used by the dashboard.
- `ai_strategy_service.py` — LLM-backed strategy and decision engine.
- `discordia_bot.py` — game client and action loop.
- `custom_behaviors/` — optional strategy behaviors loaded at runtime.
- `dashboard/` — Vite, React, and TypeScript monitoring interface.

## Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- A Discordia API key
- An API key for the configured LLM provider

## Configuration

Copy the example environment file and replace the placeholder values:

```bash
cp .env.example .env
```

The main settings are:

| Variable | Purpose |
| --- | --- |
| `DISCORDIA_API_KEY` | Authenticates requests to the Discordia game API |
| `LLM_PROVIDER` | Selects the configured LLM provider |
| `LLM_MODEL` | Overrides the provider's default model |
| `LLM_API_KEY` | Generic provider API key |
| `ANTHROPIC_API_KEY` | Anthropic-specific fallback |
| `KIMI_API_KEY` | Kimi-specific fallback |
| `PORT` | Backend port; defaults to `8000` |

Never commit a populated `.env` file or an API key.

## Installation

Install the Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

Install the dashboard dependencies:

```bash
cd dashboard
npm ci
cd ..
```

## Development

Start the backend from the repository root:

```bash
python3 server.py
```

In another terminal, start the dashboard:

```bash
cd dashboard
npm run dev
```

The backend listens on port `8000` by default. Vite prints the local dashboard
URL when its development server starts.

## Production build

Build the dashboard through the root package:

```bash
npm run build
```

Start the Python service:

```bash
npm start
```

The included `Dockerfile` can also be used to build a container image for the
combined application.

## Basic verification

Run Python syntax checks without contacting external services:

```bash
python3 -m py_compile \
  server.py ai_strategy_service.py dashboard.py discordia_bot.py
```

Build the frontend:

```bash
cd dashboard
npm run build
```
