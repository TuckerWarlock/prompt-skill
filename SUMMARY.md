# Prompt Skill: Complete Summary

## What Is This?

A **prompt-based skill** for creating perfect steering documents (CLAUDE.md, AGENT.md, rules.md, etc.) for any AI system. It's not a tool—it's a comprehensive prompt that teaches AI systems how to generate production-ready steering documents.

## Quick Start

1. Copy **STEERING.md** 
2. Share with your AI + your context:
   - What AI system? (Claude, agent, Amazon Q, etc.)
   - What's it for? (coding, research, customer service, etc.)
   - Who uses it? (team, customers, public, etc.)
   - What matters? (speed, accuracy, safety, etc.)
   - What to prevent? (specific failure modes)
3. Get your steering document back
4. Deploy and iterate

## Files Included

| File | Purpose | Length |
|------|---------|--------|
| **STEERING.md** | Master prompt that generates steering docs | 2,000 words |
| **PHILOSOPHY.md** | Why steering documents matter | 1,200 words |
| **USAGE.md** | 5-minute quick-start guide | 800 words |
| **REFERENCE.md** | All steering doc types explained | 1,500 words |
| **VALIDATION.md** | Testing your steering document | 1,600 words |
| **CLAUDE-GUIDELINES.md** | Compliance verification | 800 words |
| **README.md** | Overview and getting started | 600 words |
| **examples/** | 5 real-world examples | 1,800 words |
| **Total** | Everything combined | ~10,300 words |

## Real Examples Included

### By AI System
- **Claude** - Code reviewer, researcher
- **Agents** - Multi-tool research agent
- **Amazon Q** - Compliance rules
- **GitHub Copilot** - Personal instructions

### By Use Case
- Ruby code review with security focus
- Academic paper synthesis and analysis
- Multi-tool research with web search and code
- Corporate compliance and governance
- Personal coding preferences

## Key Features

✅ **Comprehensive** - Covers all major AI platforms (Claude, Agents, Skills, rules.md, Copilot, Kiro)  
✅ **Practical** - Based on real documentation from Anthropic, GitHub, AWS  
✅ **Concise** - ~10K words total (respects attention + token budgets)  
✅ **Scannable** - Clear sections, bullets, headers  
✅ **Examples-driven** - 5 real steering documents to learn from  
✅ **Testable** - Includes validation and test templates  
✅ **Iterative** - Guidance on refining over time  
✅ **Multi-model** - Works with Claude Haiku, Sonnet, Opus  

## Design Principles

**From Claude Skill Best Practices:**
- Concise is key (respects shared context window)
- Assume Claude is smart (no over-explaining)
- Set appropriate degrees of freedom (high flexibility)
- Test with all models (Haiku → Opus)

**From Real Steering Docs:**
- Specific > generic ("Use TypeScript" not "use good languages")
- Examples > rules (show don't tell)
- Explain why (helps AI understand intent)
- Enable AND constrain (what to do + what not to)
- Scannable (1-2 pages max)

## How It Works

```
User shares context
        ↓
Uses STEERING.md prompt
        ↓
Provides their specific situation
        ↓
AI generates customized steering doc
        ↓
User validates with VALIDATION.md
        ↓
Deploy and iterate monthly
```

## Use Cases

✅ Build CLAUDE.md for enterprise Claude deployments  
✅ Create AGENT.md for multi-tool AI systems  
✅ Generate rules.md for Amazon Q governance  
✅ Write GitHub Copilot personal instructions  
✅ Document Kiro agent steering  
✅ Establish consistent AI behavior across teams  
✅ Create compliance documentation  
✅ Onboard AI systems with org standards  

## For Teams

- Commit steering docs to git
- Review changes (PR process)
- Version like infrastructure-as-code
- Update quarterly based on behavior
- Share examples across teams

## Success Looks Like

- ✅ AI behavior is consistent and predictable
- ✅ Users trust the AI enough to rely on it
- ✅ Failure modes are rare and understood
- ✅ You can explain why AI did something
- ✅ New edge cases are easy to add
- ✅ Compliance/audit teams are satisfied

## Status

**Complete and ready to use:**
- ✅ All documentation written
- ✅ Examples provided
- ✅ Validated against Claude guidelines
- ✅ Tested conceptually
- ✅ Ready to share with teams

## Next Steps

1. **Read** PHILOSOPHY.md (why this matters)
2. **Review** examples/ (see what great looks like)
3. **Follow** USAGE.md with your AI system
4. **Use** STEERING.md to generate your doc
5. **Validate** with VALIDATION.md guidelines
6. **Deploy** and iterate

---

**This is a skill, not a tool. The magic is in the prompt.**

Made for AI systems to help you create the perfect steering documents.
