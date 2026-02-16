# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SkinSafe is an AI-powered skincare advisor web app for sensitive skin users. It combines real-time web search-based ingredient analysis with review summarization to provide evidence-based product recommendations through a conversational interface.

See `docs/DESIGN.md` for the full design document.

## Language Policy

- **All code, comments, variable names, commit messages, and documentation must be written in English.**
- The only exception is user-facing content (system prompts, response templates) that targets Korean end-users.

## Tech Stack

- **Python 3.14+** (see `.python-version`)
- **FastAPI** — async backend API server
- **Streamlit** — frontend (MVP)
- **Claude API (Sonnet)** — LLM with tool-use for agent orchestrator
- **Tavily API** — web search
- **PostgreSQL** — cache DB (product ingredients + ingredient safety analysis)
- **SQLAlchemy** — ORM
- **Docker Compose** — local infrastructure

## Development Commands

```bash
# Install dependencies
uv sync

# Run backend server
uv run uvicorn src.main:app --reload

# Run frontend
uv run streamlit run frontend/app.py

# Run all tests
uv run pytest

# Run a single test file
uv run pytest tests/test_cache.py

# Run a specific test
uv run pytest tests/test_cache.py::test_product_cache_hit -v

# Start infrastructure (PostgreSQL)
docker compose up -d

# Lint and format (runs all pre-commit hooks)
uv run pre-commit run --all-files

# Add a dependency
uv add <package>
uv add --dev <package>
```

## Linting and Formatting

All code quality checks run through **pre-commit hooks** — do not run ruff or mypy directly.

- **ruff**: linting (E, F, I, UP, B, SIM, N rules) + formatting (replaces black/isort)
- **mypy**: static type checking, runs as a **local hook** (`uv run mypy`) to access project dependencies — do not switch to `mirrors-mypy`
- **General hooks**: trailing-whitespace, end-of-file-fixer, check-yaml, check-toml, check-merge-conflict, detect-private-key, check-added-large-files
- **CI**: GitHub Actions runs `pre-commit run --all-files` on every PR and push to main

## Architecture

The system follows a **cache-first, web-fallback** pattern:

```
Streamlit UI → FastAPI → Agent Orchestrator (Claude tool-use)
                              ├── search_products        (Tavily → product candidates)
                              ├── get_product_ingredients (Cache DB → Tavily fallback)
                              ├── search_ingredient_safety(Cache DB → Tavily fallback)
                              ├── analyze_ingredients     (LLM judgment on collected data)
                              ├── search_reviews          (Tavily → review summaries)
                              └── compare_products        (comparison analysis)
                                        │
                              ┌─────────┴─────────┐
                          PostgreSQL Cache      Tavily API
```

**Key data flow**: Every cache miss triggers a web search → LLM parsing → cache storage. The DB is never pre-seeded; it grows organically from user queries.

### Source Layout

- `src/agent/` — orchestrator, tool definitions, system prompts, schemas
- `src/search/` — web search wrappers (product, ingredient, review)
- `src/cache/` — cache managers (product ingredients, ingredient analysis)
- `src/db/` — SQLAlchemy models and session management
- `src/api/` — FastAPI route handlers
- `frontend/` — Streamlit chat UI

## Pull Request Policy

- **Every PR must have at least one label** (e.g., `documentation`, `feature`, `bugfix`, `chore`, `refactor`). Use `gh pr edit --add-label` when creating or updating PRs.

## Key Design Decisions

- **No pre-built ingredient database.** The agent discovers and caches everything via web search at query time.
- **Cache TTLs**: product ingredients = 180 days, ingredient safety analysis = 90 days. Expired entries are refreshed on next access.
- **Ingredient normalization**: always use INCI names as the canonical key.
- **Safety judgments must cite web-sourced references** (EWG, PubMed, KFDA, etc.). Never guess safety without evidence.
