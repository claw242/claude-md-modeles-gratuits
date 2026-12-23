# CLAUDE.md: Python / FastAPI service

## Context
- HTTP API built with FastAPI, Pydantic v2 and SQLAlchemy 2 (async), PostgreSQL in production, SQLite in tests.
- Python 3.12, dependencies managed with `uv` (`pyproject.toml` and `uv.lock`).
- Layout: `app/api/` (routers), `app/schemas/` (Pydantic models), `app/models/` (database models), `app/services/` (business logic), `tests/`.
- Replace the bracketed values and `<service-name>` with your own before the first session.

## Commands (build, test, lint)
- Install: `uv sync`
- Run locally: `uv run fastapi dev app/main.py`
- Tests: `uv run pytest -q`. One test: `uv run pytest tests/test_orders.py::test_create_order -q`
- Lint and format: `uv run ruff check .` then `uv run ruff format .`
- Types: `uv run mypy app`
- Migrations: `uv run alembic revision --autogenerate -m "<message>"` then `uv run alembic upgrade head`
- Before saying a change is finished: pytest, ruff and mypy all pass.

## Conventions
- Routers stay thin: parse input, call a service, return a schema. Business rules live in `app/services/`.
- Every endpoint declares `response_model` and explicit status codes. Request and response schemas are separate classes.
- Use `async def` and the async session; never call blocking code (requests, time.sleep, sync DB drivers) inside an async path.
- Dependencies (database session, current user) come from `Depends`, never from globals.
- Type hints everywhere, `from __future__ import annotations` not needed on 3.12. Prefer `X | None` to `Optional[X]`.
- Errors: raise `HTTPException` with a clear detail in routers, domain exceptions in services.
- Tests use `httpx.AsyncClient` against the app and a fresh database per test. Each bug fix adds a test first.

## Never do
- Never write raw SQL with string formatting. Use bound parameters or the ORM.
- Never edit an applied Alembic migration; create a new one.
- Never catch a bare `except:` or swallow exceptions silently.
- Never add `# type: ignore` or `# noqa` without a one-line reason.
- Never change `uv.lock` by hand or install packages with `pip` in this project.
- Never disable a failing test; fix it or ask.

## Security
- Configuration comes from environment variables read once in `app/config.py` (pydantic-settings). Never hard-code a secret, a token or a password.
- Do not open, print or edit `.env` files. Add new variables to `.env.example` with fake values.
- Passwords are hashed (argon2 or bcrypt); tokens have an expiry; authorization is checked on every protected route.
- Do not log request bodies, tokens or personal data.
- CORS origins are an explicit list, never `*` in production.

## Updating this file
- Keep it under 100 lines. If you correct the same mistake twice, add one line here.
- Remove rules that ruff or mypy already enforce.
- When a command changes, update the Commands section in the same commit.

<!-- Created with AI assistance by Loupe & Lettres (créé avec l'aide de l'IA) -->
