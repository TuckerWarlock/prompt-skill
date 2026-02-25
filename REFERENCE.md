# Real-World Steering Standards Reference

## CLAUDE.md (Anthropic)
**Purpose**: Context for Claude conversations  
**Location**: Project root, parent dirs, or `~/.claude`  
**Scope**: Architecture, conventions, commands  

**Key sections**:
- Project description & purpose
- Key directories  
- Code standards & patterns
- Common commands
- Project-specific warnings

**Example**:
```
# FastAPI Project

## About
REST API for user auth. SQLAlchemy + Pydantic.

## Directories
- `app/models/` - database models
- `app/api/` - routes

## Standards
- Type hints required
- pytest for testing
- PEP 8, 100 char lines

## Commands
uvicorn app.main:app --reload  # dev server
pytest tests/ -v               # tests
```

---

## AGENTS.md (Open Standard - Linux Foundation)
**Purpose**: Instructions for AI coding agents  
**Location**: Project root + nested subdirs  
**Scope**: Agent workflows, builds, code patterns  

**Key sections**:
- Build/test commands
- Code patterns agents should follow
- Directory structure guidance
- CI/CD information
- Project conventions

**Usage**: Used by Cursor, Cline, Google Jules, Factory  
**Adoption**: 60,000+ projects using it  
**Feature**: Hierarchical - subdir files override root

---

## SKILLS.md (Anthropic Agent Skills)
**Purpose**: Manifest for reusable agent capabilities  
**Location**: Inside skill folder  
**Scope**: Define skill functionality & usage  

**Key sections**:
- Skill description
- Resources needed
- Usage instructions
- Capabilities provided
- Example workflows

**Concept**: Skills are capability packages (instructions + scripts + resources) that agents discover and use

---

## rules.md (Amazon Q)
**Purpose**: Project coding standards & compliance  
**Location**: `.amazonq/rules/` folder (multiple files OK)  
**Scope**: Coding rules, security, patterns

**Example rule**:
```
# Encryption Rules

All S3 buckets must have encryption enabled, 
enforce SSL, and block public access.
All DynamoDB tables must have encryption enabled.
```

**Features**:
- Auto-applied in IDE chat
- Toggle on/off per session
- Created via chat UI or filesystem
- Markdown format

---

## GitHub Copilot Custom Instructions
**Purpose**: Personalize Copilot Chat responses  
**Location**: Personal settings (Copilot Chat on github.com)  
**Scope**: Response style, language, format preferences

**Levels** (priority order):
1. Personal instructions (highest)
2. Repository instructions
3. Organization instructions

**Examples**:
```
Always respond in Spanish.
Use helpful, collegial tone. Keep brief.
Always provide examples in TypeScript.
```

**Features**:
- Applies to all conversations on GitHub
- Templates available for common patterns
- Any format (single block, bullets, etc.)

---

## Kiro Steering
**Purpose**: Define AI behavior & decision-making  
**Scope**: Identity, constraints, decision frameworks  

**Key concepts**:
- Clear boundaries enable better decisions
- Explain the why behind constraints
- Identity + constraints + values
- Testable and iterative

---

## Common Pattern Across All

✅ **Specificity**: "Use TypeScript for examples" not "use good languages"  
✅ **Context**: Team/project-specific, not generic  
✅ **Brevity**: Scannable, not verbose  
✅ **Examples**: Show don't tell  
✅ **Clarity**: Both humans & AI can understand  
✅ **Purpose-driven**: Solves real problems  
✅ **Iterative**: Refined over time  

---

## Decision Matrix: Which to Use?

| Tool | Best For | Location |
|------|----------|----------|
| **CLAUDE.md** | Claude conversations in your project | Project root or `~/.claude` |
| **AGENTS.md** | Cursor, Cline, Jules, other coding agents | Project root + subdirs |
| **SKILLS.md** | Shareable reusable agent capabilities | Inside skill folder |
| **rules.md** | Amazon Q IDE compliance & standards | `.amazonq/rules/` |
| **Copilot Instructions** | Personal Copilot Chat preferences | GitHub profile settings |
| **Steering** | Custom AI systems, Kiro agents | As needed |

**You can have all of them.** They serve different AI tools and contexts but follow the same principles.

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
