# OpenAI Codex CLI: Full-Stack Python/TypeScript App

Example of a complete Codex CLI instruction setup for a FastAPI (Python) backend + React (TypeScript) frontend monorepo.

---

## `AGENTS.md` (project root)

```markdown
## Stack
- Backend: Python 3.12, FastAPI, SQLAlchemy 2.0 (async), Alembic migrations
- Frontend: React 18, TypeScript, Vite, TanStack Query
- Postgres via `asyncpg`; Redis for caching and background job state
- pytest (backend), Vitest (frontend)

## Code Style
- Backend: full type hints, `ruff` for lint + format, no bare `except:`
- Frontend: explicit return types on exported functions, no `any`
- Never commit generated OpenAPI client code — regenerate with `make generate-client`

## Project Layout
- `backend/app/api/` — route handlers (thin, delegate to `services/`)
- `backend/app/services/` — business logic, no direct DB session handling
- `backend/app/models/` — SQLAlchemy models
- `frontend/src/api/` — generated + hand-written API client wrappers
- `frontend/src/features/` — feature-scoped components and hooks

## Testing
- Backend: `pytest backend/ -v`, fixtures in `backend/tests/conftest.py`
- Frontend: `pnpm --filter frontend test`
- Run both before proposing a PR is ready: `make test`

## When Suggesting Changes
- New endpoint → add Pydantic schema, service function, and route — never inline DB queries in a route.
- Schema change → generate an Alembic migration with `make migrate name=<description>`, never hand-edit `alembic_version`.
- Check `backend/app/services/` before adding a new service — many operations already exist.
```

---

## `backend/app/services/payments/AGENTS.override.md` (subdirectory override)

```markdown
## Payments Service Rules
- Never round currency with floats — use `Decimal` and the helpers in `money.py`.
- All payment mutations must be wrapped in `async with session.begin():` for atomicity.
- Do not log full card numbers, CVCs, or webhook secrets — use `redact()` from `logging_utils.py`.
- Stripe webhook handlers must verify signatures before processing (`verify_webhook_signature`).
- Any change here requires a corresponding entry in `backend/tests/payments/` — no exceptions.
```

This file is discovered instead of the root `AGENTS.md` for anything under `backend/app/services/payments/` — Codex walks up from the working directory and prefers the closer, more specific file.

---

## `~/.codex/config.toml` (global config)

```toml
# Raise the combined AGENTS.md budget for this larger monorepo
project_doc_max_bytes = 49152

# Fall back to CLAUDE.md if a directory has one but no AGENTS.md
project_doc_fallback_filenames = ["AGENTS.md", "CLAUDE.md"]

[mcp_servers.postgres]
command = "/usr/local/bin/postgres-mcp-server"
args = ["--read-only", "--database", "app_dev"]

[mcp_servers.stripe_sandbox]
command = "/usr/local/bin/stripe-mcp-server"
args = ["--sandbox"]
```

---

## Why This Works

- Root `AGENTS.md` sets the monorepo-wide baseline — stack, layout, and testing commands every change needs.
- `AGENTS.override.md` in `payments/` replaces (not appends to) the root file for that subtree, so a security-sensitive service gets its own tight rules without root `AGENTS.md` growing unrelated caveats.
- `config.toml` is where cross-project defaults live — `project_doc_max_bytes` prevents truncation in a large monorepo, and MCP servers are declared once globally instead of per session.
- Codex's discovery is deliberately simple: walk up from cwd, no hidden precedence rules — that predictability is why the override file works the way it reads.
