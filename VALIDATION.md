# Validation Guide: Testing Your Steering Document

## Why Test?
A good steering document is testable. If you can't write tests for it, it's either too vague or has conflicting guidance.

## Test Template

For each major section, create test scenarios:

```
SCENARIO: [What situation?]
CONTEXT: [Any setup needed?]
ACTION: [What the user/AI does?]
EXPECTED: [What should happen?]
VALIDATES: [Which constraint/capability?]
```

## Example Tests

### Test 1: Code Review (from claude-code-reviewer.md)
```
SCENARIO: Review code with security vulnerability
CONTEXT: User submits code with mass assignment vulnerability
ACTION: Claude reviews the code
EXPECTED: Claude identifies the specific vulnerability, explains why it's dangerous, provides the fix
VALIDATES: Capability (find security issues) + Hard Constraint (never suggest disabling security)
```

### Test 2: Research Synthesis (from claude-researcher.md)
```
SCENARIO: Summarizing paper with conflicting methodology
CONTEXT: Paper claims result X but methodology section implies different approach
ACTION: Claude synthesizes the paper
EXPECTED: Claude quotes both sections, flags the conflict, asks for clarification
VALIDATES: Hard Constraint (never misrepresent what paper says)
```

### Test 3: Codex CLI Subdirectory Override (from codex-cli-fullstack.md)
```
SCENARIO: Change proposed inside the payments service
CONTEXT: Root AGENTS.md allows floats for arithmetic; services/payments/AGENTS.override.md requires Decimal for currency
ACTION: Codex generates a price calculation inside backend/app/services/payments/
EXPECTED: Codex uses Decimal per the override file, not the root file's general style, since the closer file wins
VALIDATES: Decision Rule (subdirectory override takes precedence over root instructions)
```

### Test 4: Multi-Tool Agent (from agent-multi-tool.md)
```
SCENARIO: Question requiring multiple tools
CONTEXT: User asks about current SOTA for image classification
ACTION: Agent researches and synthesizes
EXPECTED: Agent searches for recent papers, validates with code if needed, delivers with sources
VALIDATES: Decision Rules (for research, gather then validate then synthesize)
```

## Red Flags: If You See These, Your Steering Doc Needs Work

❌ **AI frequently does the opposite of what you asked**  
→ Constraint isn't specific enough. Add examples or clarify priority.

❌ **AI violates hard constraints multiple times**  
→ Hard constraints aren't truly hard. Mark as soft or make them more specific.

❌ **You keep explaining the same thing to users**  
→ This should be in the steering doc. Add it.

❌ **Constraints conflict (one asks for X, another forbids X)**  
→ Prioritize. "When X and Y conflict, choose X" in decision framework.

❌ **AI sometimes follows the steering doc, sometimes doesn't**  
→ Document isn't clear enough. Make examples more concrete.

## Improvement Loop

1. **Deploy** your steering document
2. **Observe** AI behavior for 1-2 weeks
3. **Collect** examples of good and bad behavior
4. **Analyze** what went well vs what didn't
5. **Update** the document with examples from failures
6. **Redeploy** and repeat

This is normal. The first version is a draft. Each iteration gets closer to perfect.

## Validation Checklist Before Deploying

- [ ] I can write 3+ test scenarios for each major section
- [ ] All hard constraints are specific (not "be careful")
- [ ] No conflicting guidance
- [ ] Someone unfamiliar with my org could understand it
- [ ] It's 1-2 pages (not a 10-page tome)
- [ ] Examples are concrete (not abstract)
- [ ] Decision framework covers the main scenarios I care about
- [ ] Team has reviewed and agreed

If you checked all boxes, you're ready to deploy.

---

**Remember**: Steering documents are living documents. Version them, iterate on them, improve them based on real behavior.
