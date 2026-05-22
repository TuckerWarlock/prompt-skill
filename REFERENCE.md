# Real-World Steering Standards Reference

*Sources: Official documentation from Anthropic, GitHub, OpenAI, Cursor, Kiro, Vercel — last verified May 2026.*

---

## CLAUDE.md (Anthropic / Claude Code)
**Purpose**: Persistent project context for Claude Code sessions  
**Location**: Project root, any parent directory, or `~/.claude` (global)  
**Scope**: Architecture, commands, conventions, team workflows  
**Source**: https://claude.com/blog/using-claude-md-files

**Key sections**:
- Project summary and purpose
- Key directory structure (tree output works well)
- Common bash commands (dev server, test runner)
- Code standards and patterns
- Custom tools and MCP server usage
- Standard workflows (e.g., explore → plan → code → commit)

**How it works**: Automatically injected into Claude's system prompt at the start of every conversation. Place in parent directories for monorepo setups.

**Auto-generation**: Run `/init` in any Claude Code session to generate a starter CLAUDE.md. Use `#` during a session to add instructions without interrupting your flow.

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

## AGENTS.md (Open Standard)
**Purpose**: Instructions for AI coding agents  
**Location**: Project root + nested subdirectories; `~/.codex/AGENTS.md` for global (Codex)  
**Scope**: Build/test commands, code patterns, CI/CD info, project conventions  
**Source**: https://agents.md — used by Cursor, Cline, Copilot, OpenAI Codex, Google Jules, Factory

**How it works**:
- Hierarchical: root file sets baseline, subdirectory files narrow scope
- Files are concatenated root → CWD; files closer to current directory take precedence
- Use `AGENTS.override.md` to temporarily override without deleting the base file
- Copilot CLI: also reads `CLAUDE.md` and `GEMINI.md` at root

**OpenAI Codex specifics** (https://developers.openai.com/codex/guides/agents-md):
- Global: `~/.codex/AGENTS.md` (or set `CODEX_HOME` for a custom profile)
- Discovery order per directory: `AGENTS.override.md` → `AGENTS.md` → fallback filenames
- Combined size limit: 32 KiB by default (`project_doc_max_bytes` in `~/.codex/config.toml`)
- Add custom fallbacks: `project_doc_fallback_filenames = ["TEAM_GUIDE.md"]`

**Example**:
```markdown
## Repository expectations
- Run `npm run lint` before opening a pull request.
- Document public utilities in `docs/` when you change behavior.
```

**Subdirectory override** (`services/payments/AGENTS.override.md`):
```markdown
## Payments service rules
- Use `make test-payments` instead of `npm test`.
- Never rotate API keys without notifying the security channel.
```

---

## SKILL.md (Vercel Agent Skills / Claude Skills)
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

## rules.md (Amazon Q)
**Purpose**: Project coding standards and compliance rules  
**Location**: `.amazonq/rules/` folder (multiple files OK)  
**Scope**: Security, coding patterns, governance

**Features**:
- Auto-applied in IDE chat
- Toggle on/off per session
- Created via chat UI or directly on filesystem
- Markdown format, plain prose or structured rules

**Example**:
```markdown
# Encryption Rules

All S3 buckets must have encryption enabled,
enforce SSL, and block public access.
All DynamoDB tables must have encryption enabled.
```

---

## GitHub Copilot Custom Instructions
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
| **AGENTS.md** | Copilot, Cursor, Cline, Codex, Jules | Project root + subdirs; `~/.codex/AGENTS.md` global |
| **SKILL.md** | Shareable, reusable agent capabilities | `skills/{skill-name}/SKILL.md` |
| **rules.md** | Amazon Q IDE compliance & standards | `.amazonq/rules/` |
| **copilot-instructions.md** | GitHub Copilot CLI (repo-wide) | `.github/copilot-instructions.md` |
| **.github/instructions/*.instructions.md** | Copilot per-file-type rules | `.github/instructions/` |
| **.cursor/rules/** | Cursor IDE (project or global) | `.cursor/rules/` |
| **.kiro/steering/** | Kiro IDE (workspace or global) | `.kiro/steering/` or `~/.kiro/steering/` |
| **ChatGPT Custom Instructions** | Personal ChatGPT preferences | ChatGPT Settings UI |

**You can have multiple.** They serve different tools and contexts but follow the same principles.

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
