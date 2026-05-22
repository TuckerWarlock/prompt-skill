# Why Steering Documents Matter

## The Problem
AI systems are powerful but underdirected. Without clear steering:
- Inconsistent decisions
- Unintended actions
- Silent failures in edge cases
- Unpredictable behavior
- Hard to trust at scale

## The Solution
A **steering document** specifies how AI should behave in your context:
- **Who**: Your role/identity
- **What**: Your job & capabilities
- **What Not**: Your constraints
- **How**: Your decision framework
- **Why**: The reasoning

## Design Principles

**1. Specific > Generic**
❌ "Be helpful"  
✅ "For Ruby developers: suggest refactors that follow Rails conventions"

**2. Examples > Rules**
❌ "Write good code"  
✅ "When reviewing: highlight the bug, explain why, show the fix"

**3. Explain Why**
❌ "Never make up citations"  
✅ "Never make up citations (users trust accuracy over completeness)"

**4. Enable & Constrain**
❌ "Don't fail silently"  
✅ "If uncertain: explain why, suggest how to find the answer, ask clarifying questions"

**5. Scannable**
- Short sections
- Headers & bullets
- 1-2 pages max

**6. Testable**
You should be able to write tests to verify the AI follows it

**7. Goals > Instructions**
Tell the AI what success looks like, not just what to do.  
❌ "Fix the bug"  
✅ "Write a test that reproduces the bug, then make it pass"  

LLMs are exceptionally good at looping until they meet specific, verifiable criteria. Weak criteria ("make it work") require constant human clarification; strong success criteria let the AI operate independently. — *Andrej Karpathy*

## Core Components

- **Identity**: Who are you in this context?
- **Scope**: What's your job? What's not?
- **Constraints**: What are the hard boundaries?
- **Decision Framework**: How do you decide when uncertain?
- **Examples**: 1-2 concrete examples

## Success Looks Like

✅ AI behavior is consistent  
✅ Users trust it enough to rely on it  
✅ Failure modes are rare and understood  
✅ You can explain why the AI did something  
✅ New edge cases are easy to add  
✅ Compliance/audit teams are satisfied

---

**The core insight**: Clear direction → better decisions → predictable behavior → trust at scale
