# AI Instructions

A reference guide and example library for writing AI instruction files — CLAUDE.md, AGENTS.md, GEMINI.md, `.cursor/rules/`, `.kiro/steering/`, `copilot-instructions.md`, and more.

## Overview

This skill is entirely **prompt-based** - a single, powerful prompt that guides AI systems to generate excellent:
- **CLAUDE.md** - Claude Code project context files
- **AGENTS.md** - Cross-platform agent instructions (Claude Code, Copilot, Cursor, Cline, Codex, Jules)
- **GEMINI.md** - Google Gemini CLI hierarchical project context
- **SKILL.md** - Vercel/Claude reusable agent capability packages
- **.cursor/rules/** - Cursor IDE project and user rules
- **.kiro/steering/** - Kiro IDE workspace steering files
- **copilot-instructions.md** - GitHub Copilot CLI custom instructions

## How It Works

1. User shares their AI system's purpose, role, and constraints
2. They invoke this skill with their context
3. The AI uses the master steering prompt to generate a customized, production-ready steering document
4. The output is immediately usable

## Contents

- **SKILL.md** - The installable skill manifest (frontmatter + master prompt)
- **STEERING.md** - The master prompt that teaches AI to create steering docs
- **examples/** - Real examples of excellent steering documents
- **USAGE.md** - How to use this skill effectively
- **PHILOSOPHY.md** - Why steering documents matter and design principles

## Quick Start

**As a Claude/agent skill**: drop this repo into your skills directory (e.g. `~/.claude/skills/ai-instructions/`) — `SKILL.md`'s frontmatter lets any compatible agent discover and invoke it automatically.

**As a manual prompt**: copy the prompt from `STEERING.md` and use it with your AI system directly:

```
I need to create a steering document for my AI system that [describe your use case].

[Copy the STEERING.md content and provide context about your system]
```

## Files Included

| File | Purpose |
|------|---------|
| SKILL.md | Installable skill manifest (frontmatter + entry point) |
| STEERING.md | Main prompt that generates steering docs |
| examples/claude-code-reviewer.md | Example: Claude code reviewer |
| examples/claude-researcher.md | Example: Research AI |
| examples/agent-multi-tool.md | Example: Tool-using agent |
| examples/cursor-rules-fullstack.md | Example: Cursor rules (Next.js project) |
| examples/kiro-steering-saas-app.md | Example: Kiro steering (SaaS app) |
| examples/copilot-cli-fullstack.md | Example: GitHub Copilot CLI (Node.js/TypeScript project) |
| examples/codex-cli-fullstack.md | Example: OpenAI Codex CLI (Python/TypeScript project) |
| examples/gemini-cli-fullstack.md | Example: Google Gemini CLI (hierarchical GEMINI.md) |
| examples/claude-behavioral-guidelines.md | Example: Behavioral guidelines (Karpathy-inspired) |
| PHILOSOPHY.md | Design principles and best practices |
| USAGE.md | Step-by-step usage guide |
| VALIDATION.md | How to test your steering document |

## Design Philosophy

This skill embodies key principles:

- **Clarity First** - Steering docs must be unambiguous and specific
- **Purpose-Driven** - Every section serves the AI's actual needs
- **Constraint-Based** - Clear boundaries enable better behavior
- **Practice-Based** - Based on real-world patterns that work
- **Iterative** - Designed to be refined and improved over time

## Use Cases

✅ Building CLAUDE.md for Claude Code projects  
✅ Creating AGENTS.md for Claude Code, Copilot, Cursor, Cline, Codex, Jules  
✅ Writing GEMINI.md for Google Gemini CLI  
✅ Generating Cursor `.cursor/rules/` for a team  
✅ Writing Kiro `.kiro/steering/` workspace files  
✅ Establishing consistent AI behavior across teams  
✅ Creating compliance documentation  

## Examples — By AI System

| System | File |
|--------|------|
| Claude (context) | `examples/claude-code-reviewer.md` — Ruby/Rails code reviewer |
| Claude (context) | `examples/claude-researcher.md` — Academic paper synthesizer |
| Claude (behavior) | `examples/claude-behavioral-guidelines.md` — Karpathy-inspired coding principles |
| Agents | `examples/agent-multi-tool.md` — Multi-tool research agent |
| Cursor | `examples/cursor-rules-fullstack.md` — Next.js/TypeScript project |
| Kiro | `examples/kiro-steering-saas-app.md` — SaaS team workspace |
| GitHub Copilot CLI | `examples/copilot-cli-fullstack.md` — Node.js/TypeScript project |
| OpenAI Codex CLI | `examples/codex-cli-fullstack.md` — Python/TypeScript project |
| Google Gemini CLI | `examples/gemini-cli-fullstack.md` — Hierarchical GEMINI.md setup |

## Getting Started

1. **Read PHILOSOPHY.md** to understand why steering docs matter
2. **Review examples/** to see what excellent looks like
3. **Follow USAGE.md** step-by-step with your AI system
4. **Use STEERING.md** prompt directly with your AI toolset
5. **Validate** using VALIDATION.md guidelines

---

This is a skill, not a tool. The magic is in the prompt. 🚀
