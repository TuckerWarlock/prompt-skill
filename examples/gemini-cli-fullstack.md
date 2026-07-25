# Google Gemini CLI: Hierarchical GEMINI.md Setup

Example of a `GEMINI.md` setup for a team building Go microservices, showing the hierarchical memory system (global → project → subdirectory) plus modular imports.

---

## `~/.gemini/GEMINI.md` (global, not committed)

```markdown
# Personal Defaults

I prefer explicit error handling over panics. Never suggest `panic()` outside `main()`.
When generating tests, use table-driven tests (Go convention) with descriptive case names.
Lead with the code change; keep explanation brief and after the diff.
```

---

## `GEMINI.md` (project root)

```markdown
# Orderflow: Order Processing Microservices

## Stack
- Go 1.23, gRPC + Protocol Buffers for inter-service calls
- PostgreSQL per service (database-per-service pattern, no shared schemas)
- NATS for async events between services
- `sqlc` for generated, type-safe query code — never hand-write scan logic

## Repo Layout
@services/orders/GEMINI.md
@services/billing/GEMINI.md

- `proto/` — shared `.proto` definitions, regenerate with `make proto`
- `services/*/internal/` — service-private code, never imported cross-service
- `pkg/` — code intentionally shared across services

## Conventions
- Errors: wrap with `fmt.Errorf("doing X: %w", err)`, never swallow silently
- Every exported function has a doc comment starting with the function name
- Migrations: `goose` in `services/*/migrations/`, always reversible (write the `Down`)

## Testing
- `make test` runs all services; `make test SERVICE=orders` scopes to one
- Integration tests spin up real Postgres via `testcontainers-go` — no mocked DB
```

The `@services/orders/GEMINI.md` lines import that service's file inline, so the root file stays short while still pulling in service-specific detail when the CLI concatenates context.

---

## `services/orders/GEMINI.md` (subdirectory, imported by root)

```markdown
## Orders Service

- Owns the `orders` and `order_items` tables — no other service queries these directly.
- Publishes `order.created`, `order.cancelled` on NATS; never call billing's API directly from here.
- State machine: `pending → confirmed → shipped → delivered` (or `→ cancelled` from `pending`/`confirmed` only).
- `internal/pricing/` is legacy — new pricing logic goes through the `pricing-engine` service instead.
```

---

## Working with hierarchical memory

- `/memory show` — prints the fully concatenated context (global + root + imported subdirectory files) exactly as the model sees it. Use this when a suggestion seems to be missing context you expected it to have.
- `/memory reload` — re-scans all `GEMINI.md` files without restarting the session. Use after editing any steering file mid-session.

---

## Why This Works

- **Global `~/.gemini/GEMINI.md`** carries personal style preferences (table-driven tests, panic policy) across every project without polluting the shared repo file.
- **Root `GEMINI.md`** sets cross-service invariants (proto-first, database-per-service) that every service must respect.
- **`@file.md` imports** let subdirectory files (`services/orders/GEMINI.md`) stay owned by the team working in that service, while still being pulled into the root context automatically — no copy-pasting shared conventions into each service file.
- **`/memory show`** makes the hierarchy debuggable: if Gemini suggests something that violates a service boundary, checking the concatenated memory is the first move, not guessing which file won.
