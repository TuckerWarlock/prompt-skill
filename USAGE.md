# Usage Guide: 5-Minute Start

## What You're Getting

A prompt-based skill that teaches AI to create perfect steering documents. Copy the prompt + provide context = get a production-ready steering doc.

## Three Ways to Use

### 1. Direct Prompt (Easiest)
```
[Copy full STEERING.md prompt]

I need a steering document for: [your AI system]

Context:
- Purpose: [what is it for?]
- Users: [who uses it?]
- Success: [what matters?]
- Failure modes: [what to prevent?]
- Constraints: [legal/safety/brand?]

[Any additional details about your org/domain]
```

### 2. With Examples
Add examples of:
- Good behavior you've seen
- Bad behavior to prevent
- Edge cases

These help the AI understand your context better.

### 3. Iterative
- Get draft → Review → Refine
- Ask AI to adjust tone, length, specificity
- Redeploy after each iteration

## Before You Start: Quick Checklist

- [ ] Know what AI system you're steering (Claude, Copilot, Cursor, Gemini CLI, custom agent, etc.)
- [ ] Know its primary use (coding, research, customer service, etc.)
- [ ] Know who uses it (internal team, customers, etc.)
- [ ] Know what success looks like (3-5 examples)
- [ ] Know what failure looks like (3-5 things to prevent)

## Validation Checklist

After getting your draft, verify:
- ✅ It's specific to my context (not generic)
- ✅ It addresses my failure modes
- ✅ It matches my org's tone
- ✅ Each section is clear
- ✅ Examples are concrete
- ✅ It's scannable (not a wall of text)
- ✅ Someone unfamiliar could understand it

If any are "no," refine before deploying.

## Real Examples (See examples/ folder)

- `claude-code-reviewer.md` - Ruby/Rails code reviewer
- `claude-researcher.md` - Research AI
- `agent-multi-tool.md` - Multi-tool agent
- `cursor-rules-fullstack.md` - Cursor rules for Next.js/TypeScript project
- `kiro-steering-saas-app.md` - Kiro steering for a SaaS team
- `copilot-cli-fullstack.md` - GitHub Copilot CLI for a Node.js/TypeScript project
- `codex-cli-fullstack.md` - OpenAI Codex CLI for a Python/TypeScript project
- `gemini-cli-fullstack.md` - Google Gemini CLI hierarchical GEMINI.md setup
- `claude-behavioral-guidelines.md` - Behavioral guidelines (Karpathy-inspired: think first, simplicity, surgical edits, goal-driven)

## After Deployment

1. **Monitor**: Watch how the AI actually behaves
2. **Iterate**: Refine based on observations (monthly)
3. **Version**: Keep in git, review changes
4. **Improve**: Add examples as you find edge cases

## Troubleshooting

**"My steering doc isn't specific enough"**
→ Add examples. More concrete = better.

**"The AI isn't following my constraints"**
→ Make them more specific. Add test cases. Clarify priority order.

**"I'm not sure if it's good"**
→ Deploy to a small group. Ask for feedback. Compare before/after.

**"My constraints conflict"**
→ Prioritize: "Speed matters, but not at cost of accuracy"

---

**Key insight**: The best steering documents are discovered through use, not written perfectly upfront. Plan to iterate.
