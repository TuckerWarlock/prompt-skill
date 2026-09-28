# Real-World Steering Standards Reference

*Sources: Official documentation from Anthropic, GitHub, OpenAI, Google, Cursor, Kiro, Vercel. Each section below carries its own "Verified" date — this space moves fast enough that a single doc-wide date goes stale unevenly across vendors (see the Amazon Q → Kiro sunset, which is exactly the kind of fact a blanket date would have hidden).*

---

## CLAUDE.md (Anthropic / Claude Code)
*Verified: Sep 2026*

**Purpose**: Persistent project context for Claude Code sessions  
**Location**: `~/.claude/CLAUDE.md` (user, all projects); `./CLAUDE.md` or `./.claude/CLAUDE.md` (project, committed); `./CLAUDE.local.md` (personal, gitignored); plus an OS-level managed policy file  
**Scope**: Architecture, commands, conventions, team workflows  
**Source**: https://code.claude.com/docs/en/memory

**Key sections**:
- Project summary and purpose
- Key directory structure (tree output works well)
- Common bash commands (dev server, test runner)
- Code standards and patterns
- Custom tools and MCP server usage
- Standard workflows (e.g., explore → plan → code → commit)

**How it works**:
- Files from the filesystem root down to the working directory are concatenated (not overridden); closer files are read last. Subdirectory `CLAUDE.md` files load on demand when Claude reads files there.
- `@path/to/file` imports another file (relative to the importing file, max 4 hops); wrap in backticks to keep it literal.
- `.claude/rules/*.md` (and `~/.claude/rules/`) split instructions into files; a `paths:` frontmatter list scopes a rule to matching files.
- **Reads `AGENTS.md` natively** (v2.1.277+) — but only when no project `CLAUDE.md` / `.claude/CLAUDE.md` / `CLAUDE.local.md` exists at or above the working directory. `~/.claude/CLAUDE.md` and `.claude/rules/` don't block it. To use both, have `CLAUDE.md` import `@AGENTS.md`.

**Tooling**: `/init` generates a starter CLAUDE.md (and folds in other tools' instruction files). `/memory` browses loaded files and auto memory. `/doctor prompt-audit` flags stale, contradictory, or dangling instructions across CLAUDE.md, AGENTS.md, and `.claude/`.

**Example**:
```markdown
# FastAPI Auth API

REST API for user auth. SQLAlchemy + Pydantic.

## Directories
- `app/models/` - database models
- `app/api/` - route handlers

## Standards
- Type hints required on all functions
- pytest (fixtures in `tests/conftest.py`)
- PEP 8, 100 char lines

## Commands
uvicorn app.main:app --reload  # dev server
pytest tests/ -v               # run tests
```

---

## GEMINI.md (Google Gemini CLI)
*Verified: Jul 2026*

**Purpose**: Hierarchical instructional context for the Gemini CLI  
**Location**: `~/.gemini/GEMINI.md` (global) plus `GEMINI.md` in the workspace directory and its parent/child directories  
**Scope**: Persona, coding style, project-specific instructions  
**Source**: https://geminicli.com/docs/cli/gemini-md/

**How it works**:
- Hierarchical: global file loads first, then project-level files are discovered by walking the directory tree
- All discovered files are concatenated and sent to the model with every prompt
- `@path/to/file.md` import syntax pulls in additional files (relative or absolute paths) — lets a root `GEMINI.md` stay short while including subdirectory detail
- `/memory show` prints the exact concatenated context currently in effect; `/memory reload` re-scans all files without restarting the session

**Example**:
```markdown
# Project Context

Backend: Go 1.23, gRPC. Frontend: none (headless service).

@services/orders/GEMINI.md

## Conventions
- Wrap errors with %w, never swallow silently
- Table-driven tests only
```

---

## AGENTS.md (Open Standard)
*Verified: May 2026*

**Purpose**: Instructions for AI coding agents  
**Location**: Project root + nested subdirectories. The standard defines **no global/user-level location** — each harness has its own (see per-harness notes below).  
**Scope**: Build/test commands, code patterns, CI/CD info, project conventions  
**Source**: https://agents.md — used by Claude Code, Cursor, Cline, Copilot, OpenAI Codex, Google Jules, Factory

**How it works**:
- Hierarchical: root file sets baseline, subdirectory files narrow scope
- Files are concatenated root → CWD; files closer to current directory come later and take precedence

**Per-harness notes**:
- **Claude Code** — reads `AGENTS.md` only when there's no project `CLAUDE.md`; see the CLAUDE.md section. User-level equivalent: `~/.claude/CLAUDE.md`.
- **Copilot CLI** — also reads `CLAUDE.md` and `GEMINI.md` at root. User-level equivalent: `~/.copilot/copilot-instructions.md`.
- **OpenAI Codex** (https://learn.chatgpt.com/docs/agent-configuration/agents-md) — *Verified: Sep 2026*:
  - Global: `~/.codex/AGENTS.md` (or `$CODEX_HOME`)
  - Per directory, checks `AGENTS.override.md` → `AGENTS.md` → fallback filenames and includes **at most one**. An override replaces only the `AGENTS.md` in its own directory; parent files are still concatenated.
  - Combined size limit: 32 KiB by default (`project_doc_max_bytes` in `~/.codex/config.toml`)
  - Add custom fallbacks: `project_doc_fallback_filenames = ["TEAM_GUIDE.md"]`

**Example**:
```markdown
## Repository expectations
- Run `npm run lint` before opening a pull request.
- Document public utilities in `docs/` when you change behavior.
```

**Subdirectory file** (`services/payments/AGENTS.md` — portable across harnesses; Codex also accepts `AGENTS.override.md` here):
```markdown
## Payments service rules
- Use `make test-payments` instead of `npm test`.
- Never rotate API keys without notifying the security channel.
```

---

## SKILL.md (Vercel Agent Skills / Claude Skills)
*Verified: Jul 2026 — now also consumed by Cursor, Gemini CLI, Codex CLI, and Antigravity, not just Claude*

**Purpose**: Manifest for reusable, packaged agent capabilities  
**Location**: `skills/{skill-name}/SKILL.md` inside a skill repository  
**Scope**: Define when to invoke the skill, how it works, what scripts to run  
**Source**: https://github.com/vercel-labs/agent-skills

**Directory structure**:
```
skills/
  {skill-name}/
    SKILL.md              # Required: frontmatter + instructions
    scripts/
      {script}.sh         # Bash: #!/bin/bash + set -e
      {script}.mjs        # Node: #!/usr/bin/env node
    references/           # Supporting docs, loaded on demand
    lib/                  # Shared code for scripts
```

**SKILL.md frontmatter**:
```markdown
---
name: {skill-name}
description: One sentence with trigger phrases. E.g. "Deploy my app", "Check logs"
---
```

**Context efficiency rules**:
- Only name + description load at startup; full SKILL.md loads only when activated
- Keep under 500 lines; put reference material in `references/`
- Prefer scripts over inline code — execution doesn't consume context, only output does
- Scripts: write status to stderr, JSON output to stdout

**Naming**: `kebab-case` directories, `SKILL.md` always uppercase

---

## GitHub Copilot Custom Instructions
*Verified: May 2026*

**Purpose**: Tailor Copilot responses to your project and workflow  
**Source**: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions

**Four types** (priority order: local > personal > repo > org):

| Type | Location | Scope |
|------|----------|-------|
| Local | `$HOME/.copilot/copilot-instructions.md` | Your environment only |
| Repository-wide | `.github/copilot-instructions.md` | All requests in the repo |
| Path-specific | `.github/instructions/NAME.instructions.md` | Files matching a glob pattern |
| Agent (AGENTS.md) | `AGENTS.md` at root or `CLAUDE.md` / `GEMINI.md` | Used by Copilot coding agent |

**Path-specific instructions** use frontmatter:
```markdown
---
applyTo: "app/models/**/*.rb"
---
Your instructions here...
```

Optionally exclude from code review or cloud agent:
```markdown
---
applyTo: "**"
excludeAgent: "code-review"
---
```

**`COPILOT_CUSTOM_INSTRUCTIONS_DIRS`**: Comma-separated list of directories; Copilot CLI looks for `AGENTS.md` and `.github/instructions/**/*.instructions.md` in each.

---

## Cursor Rules
*Verified: May 2026*

**Purpose**: Persistent AI coding instructions for Cursor IDE  
**Source**: https://cursor.com/docs/rules

**Three levels**:

| Level | Location | Scope |
|-------|----------|-------|
| Project | `.cursor/rules/` | Repo-specific, version-controlled |
| User | Cursor Settings → Rules | Global to your Cursor install |
| Team | Dashboard (Team/Enterprise plan) | Organization-wide |

**Rule file formats**: `.md` or `.mdc` (supports frontmatter)

**Frontmatter options**:
```markdown
---
description: Enforces React component patterns
globs: ["frontend/components/**/*.tsx"]
alwaysApply: false
---
Use functional components. Avoid class components.
```

**Application modes**:
- `alwaysApply: true` — always included in context
- Glob-scoped — only when matching files are open
- Description-only — AI decides relevance ("Apply Intelligently")
- Manual — invoked explicitly with `@rule-name`

**Folder organization**: `.cursor/rules/frontend/components.mdc` works fine.

---

## Kiro Steering
*Verified: May 2026*

**Purpose**: Give Kiro persistent knowledge of workspace conventions and architecture  
**Source**: https://kiro.dev/docs/steering/

**Two scopes**:

| Scope | Location | Applies To |
|-------|----------|------------|
| Workspace | `<repo>/.kiro/steering/` | Current project only |
| Global | `~/.kiro/steering/` | All workspaces |

Workspace steering overrides global on conflicts. All `.md` files in the folder are auto-detected — no extra config needed.

**Three foundational files** (generated by Kiro's init command):
- **product.md** — Product purpose, target users, business objectives
- **tech.md** — Tech stack, frameworks, libraries, dev tools
- **structure.md** — Directory layout, naming conventions, file organization

Add custom files freely (e.g., `testing.md`, `deployment.md`, `security.md`).

**How it works**: Kiro reads all steering files at the start of every session (chat, code gen, or autonomous agent task) and uses them to shape code generation, naming, and architectural choices.

---

## ChatGPT Custom Instructions (OpenAI)
*Verified: May 2026*

**Purpose**: Personalize ChatGPT responses globally across all conversations  
**Location**: ChatGPT Settings → Custom Instructions  
**Scope**: Personal preferences only (not project-specific, not file-based)

**Two fields**:
1. **What ChatGPT should know about you** — profession, expertise level, goals, context
2. **How you'd like ChatGPT to respond** — tone, format, length, style

**Example**:
```
Know about me: Senior backend engineer working in Go and Postgres. I prefer terse answers.
Response style: Lead with the answer, put explanation after. Use code blocks for all examples.
```

**Note**: Not version-controllable. Not project-scoped. Applies universally to every ChatGPT conversation.

---

## Common Pattern Across All

✅ **Specificity**: "Use TypeScript for examples" not "use good languages"  
✅ **Context**: Team/project-specific, not generic  
✅ **Brevity**: Scannable, not verbose  
✅ **Examples**: Show don't tell  
✅ **Explain why**: Helps AI understand intent when edge cases arise  
✅ **Iterative**: Refined over time based on observed behavior  

---

## Decision Matrix: Which to Use?

| Tool | Best For | Location |
|------|----------|----------|
| **CLAUDE.md** | Claude Code sessions | Project root, parent dirs, or `~/.claude` |
| **AGENTS.md** | Cross-harness: Claude Code, Copilot, Cursor, Cline, Codex, Jules | Project root + subdirs; no standard global location |
| **GEMINI.md** | Google Gemini CLI | `~/.gemini/GEMINI.md` global; per-directory in workspace |
| **SKILL.md** | Shareable, reusable agent capabilities (Claude, Cursor, Gemini CLI, Codex CLI) | `skills/{skill-name}/SKILL.md` |
| **copilot-instructions.md** | GitHub Copilot CLI (repo-wide) | `.github/copilot-instructions.md` |
| **.github/instructions/*.instructions.md** | Copilot per-file-type rules | `.github/instructions/` |
| **.cursor/rules/** | Cursor IDE (project or global) | `.cursor/rules/` |
| **.kiro/steering/** | Kiro IDE (workspace or global) | `.kiro/steering/` or `~/.kiro/steering/` |
| **ChatGPT Custom Instructions** | Personal ChatGPT preferences | ChatGPT Settings UI |

**You can have multiple.** They serve different tools and contexts but follow the same principles.

### Harness-agnostic setup (one source of truth)

- **Project**: put shared instructions in root `AGENTS.md`. Claude Code, Copilot, Codex, and Cursor read it directly. Add a `CLAUDE.md` only if you need Claude-only content — and then make it import `@AGENTS.md`, or Claude Code stops reading `AGENTS.md`. For Gemini CLI, a `GEMINI.md` can `@AGENTS.md` the same way.
- **User/global**: there is no shared file — each harness reads its own (`~/.claude/CLAUDE.md`, `~/.copilot/copilot-instructions.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`). Only maintain the ones for harnesses you actually use.
- **Avoid copies**: duplicated content across `CLAUDE.md` / `copilot-instructions.md` / `AGENTS.md` drifts. Import or delete instead.

---

## Quick Checklist: Is My Steering Doc Good?

- ✅ Specific to my context (not generic)
- ✅ Includes what to do AND what not to do
- ✅ Has concrete examples
- ✅ Explains the "why" behind constraints
- ✅ Scannable (headers, bullets, short sentences)
- ✅ Could I write tests for it?
- ✅ Would someone unfamiliar understand it?
- ✅ Short enough to actually use (1-2 pages max)
