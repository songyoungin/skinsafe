# SkinSafe

AI-powered skincare advisor for sensitive skin — finds products, analyzes ingredients, and summarizes reviews through natural language conversations.

## Tech Stack

- **Backend**: FastAPI (Python 3.14+)
- **Frontend**: Streamlit (MVP)
- **LLM**: Claude API (Sonnet) with tool-use
- **Web Search**: Tavily API
- **Database**: PostgreSQL (cache)
- **Package Manager**: uv

## Prerequisites

- Python 3.14+
- [uv](https://docs.astral.sh/uv/)
- Docker & Docker Compose (for PostgreSQL)

## Getting Started

```bash
# Install dependencies
uv sync

# Start PostgreSQL
docker compose up -d

# Run backend
uv run uvicorn src.main:app --reload

# Run frontend (in a separate terminal)
uv run streamlit run frontend/app.py
```

## Development

```bash
# Run tests
uv run pytest

# Run all lint/format checks
uv run pre-commit run --all-files

# Install pre-commit git hooks (first time only)
uv run pre-commit install
```

## Project Structure

```
src/
├── agent/       # Agent orchestrator, tool definitions, prompts, schemas
├── search/      # Web search wrappers (product, ingredient, review)
├── cache/       # Cache managers (product ingredients, ingredient analysis)
├── db/          # SQLAlchemy models and session management
└── api/         # FastAPI route handlers
frontend/        # Streamlit chat UI
tests/           # Test suite
docs/            # Design documents
```

See [docs/DESIGN.md](docs/DESIGN.md) for the full design document.
