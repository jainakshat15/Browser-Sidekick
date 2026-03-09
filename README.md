# Browser Sidekick (LangGraph Operator-style)

A LangGraph-based personal co-worker: graph architecture, persistent state, Playwright browser automation, tool nodes, conditional edges, and worker–evaluator feedback loops.

## Features

- **StateGraph** – LangGraph with message state and success criteria
- **Worker node** – LLM with tools (browser, search, file, Python REPL, Wikipedia, push)
- **Evaluator node** – Structured output (Pydantic) to decide if the task is done or needs another turn
- **Conditional edges** – worker → tools or evaluator; evaluator → worker or END
- **Playwright** – Browser automation via LangChain PlayWright toolkit
- **Gradio UI** – Chat + success criteria + reset

## Setup

### 1. Prerequisites

- Python 3.10+
- [UV](https://docs.astral.sh/uv/)
- Playwright browsers: `uv run playwright install chromium`

### 2. Install

```bash
cd browser-sidekick
uv sync
uv run playwright install chromium
```

### 3. Environment

```bash
cp .env.example .env
```

- `OPENAI_API_KEY` – Required
- `SERPER_API_KEY` – For web search
- `PUSHOVER_TOKEN` / `PUSHOVER_USER` – Optional; for push notifications

### 4. Run

```bash
uv run python app.py
```

Open the Gradio URL. Enter a request and success criteria; the sidekick will loop until criteria are met or it asks for input.

## Project structure

```
browser-sidekick/
├── README.md
├── pyproject.toml
├── .env.example
├── app.py
├── sidekick.py      # Graph, worker, evaluator
├── sidekick_tools.py
└── sandbox/         # File tools working directory
```

## License

MIT
