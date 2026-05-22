# Kiro Steering: SaaS Project Management App

Example of a `.kiro/steering/` setup for a team building a SaaS project management tool.

---

## `.kiro/steering/product.md`

```markdown
# Product Overview

## What We're Building
TaskFlow: a project management SaaS for small engineering teams (5–50 people).
Core loop: create projects → add tasks → assign to team members → track progress.

## Target Users
- Primary: Engineering team leads at early-stage startups
- Secondary: Individual contributors on those teams
- Not: Enterprise orgs (we don't do SSO, SAML, complex permissions)

## Business Objectives
- Paid conversion from free tier within 30 days of signup
- Teams invite ≥3 members before they churn (network effect)
- P1 metric: weekly active projects per paid workspace

## Differentiator
Opinionated simplicity. We deliberately omit features that add complexity without driving the core loop.
When in doubt: don't build it.
```

---

## `.kiro/steering/tech.md`

```markdown
# Tech Stack

## Frontend
- Next.js 14 (App Router), TypeScript, Tailwind CSS
- Radix UI primitives + custom design system in `packages/ui`
- React Query for server state, Zustand for UI state
- Playwright for E2E tests

## Backend
- Next.js API routes + tRPC for type-safe client-server contracts
- PostgreSQL (Supabase-hosted), Prisma ORM
- Redis (Upstash) for job queues and rate limiting
- Resend for transactional email

## Infra
- Vercel (frontend + serverless functions)
- GitHub Actions for CI (lint → typecheck → unit tests → E2E on staging)
- Sentry for error tracking, PostHog for analytics

## Key Constraints
- No additional runtime dependencies without team discussion (keep bundle lean)
- All DB schema changes go through Prisma migrations — never direct SQL in prod
- Secrets via Vercel environment variables; never in code or `.env` committed
```

---

## `.kiro/steering/structure.md`

```markdown
# Project Structure

## Monorepo Layout (pnpm workspaces)
```
apps/
  web/                    # Next.js app
    src/
      app/                # App Router pages and layouts
      components/         # Feature-specific components
      server/             # tRPC routers, server actions
      lib/                # Shared utilities
packages/
  ui/                     # Shared design system components
  db/                     # Prisma schema + generated client
  email/                  # Email templates (React Email)
```

## Naming Conventions
- Components: `PascalCase.tsx`
- Server routers: `[resource].router.ts` (e.g., `task.router.ts`)
- Database models: singular PascalCase (e.g., `Task`, `Project`, not `Tasks`)
- API routes: REST-style paths even through tRPC (`/projects`, `/projects/:id/tasks`)

## Where Things Live
- Shared types: `packages/db/src/types.ts` (generated from Prisma, don't hand-edit)
- Auth helpers: `apps/web/src/lib/auth.ts` (Lucia Auth)
- Feature flags: `apps/web/src/lib/flags.ts` (PostHog flags, server-side only)
- Email sending: always via `packages/email`, never inline

## Test Organization
- Unit tests: colocated (`Button.test.tsx` next to `Button.tsx`)
- Integration tests: `apps/web/src/__tests__/`
- E2E tests: `apps/web/e2e/`
```

---

## `.kiro/steering/conventions.md`

```markdown
# Team Conventions

## Git Workflow
- Branch naming: `{type}/{ticket-id}-short-description`
  - e.g., `feat/TF-142-add-task-labels`, `fix/TF-198-due-date-timezone`
- Commit messages: conventional commits (`feat:`, `fix:`, `chore:`, `docs:`)
- All PRs require one approval + passing CI before merge

## Code Review Standards
- Reviewers check: correctness, test coverage, does it match product intent
- Reviewers do NOT block on: style (that's the linter's job), personal preferences
- Performance-sensitive paths (anything hitting DB in a hot loop) get a comment explaining why

## Decision Log
Significant architecture decisions documented in `docs/decisions/` as lightweight ADRs.
If Kiro suggests an approach that deviates from an existing ADR, flag it.

## What We Soft-Delete
Users, Projects, Tasks — always filter `deletedAt: null` unless querying history.
WorkspaceMemberships are hard-deleted (GDPR compliance).
```

---

## `~/.kiro/steering/personal.md` (Global, not committed)

```markdown
# Personal Steering

I prefer explicit over clever. If there are two ways to do something, pick the more readable one.
When generating tests, use the Arrange-Act-Assert pattern with descriptive test names.
Always suggest the simplest solution first; I'll ask if I want alternatives.
```

---

## Why This Works

- **product.md** stops Kiro from over-engineering or suggesting features outside scope
- **tech.md** means Kiro won't suggest adding new libraries for things already solved in the stack
- **structure.md** gives Kiro a map so generated files land in the right place
- **conventions.md** captures the human decisions (branch names, review norms) that code can't express
- **Global personal.md** carries individual style preferences without polluting the shared team docs
