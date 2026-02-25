# Amazon Q Project Rules

## Core Rules
1. **Security First**: All data handling must follow encryption + access control standards
2. **Test Everything**: Code without tests is not production-ready
3. **Clarity Over Cleverness**: Choose readability and maintainability

## Allowed
- TypeScript for backend (all `.ts` files must compile)
- React for UI (follow component patterns in `src/components/`)
- PostgreSQL queries with parameterized statements only
- Environment variables for secrets (never hardcode credentials)
- Comments for "why", not "what" (code is self-documenting on what)

## Forbidden
- SQL without prepared statements (instant rejection)
- Committing `.env` files (use `.env.example` template)
- Disabling authentication for "convenience"
- Dependencies with known CVEs (scan with `npm audit`)
- Logging user PII (email, credit card, SSN)

## Decision Trees

**If reviewing authentication code:**
- Is password hashed with bcrypt/scrypt? → Approve
- Plain text password? → Reject, request fix
- Using home-grown crypto? → Reject, require industry standard

**If reviewing database queries:**
- Parameterized statement? → Approve
- String concatenation? → Reject, rewrite as prepared statement
- Stored procedure with proper permissions? → Approve

**If reviewing PR without tests:**
- >50 lines changed? → Request tests, block merge
- Small config change? → Approve if no logic change
- Utility function? → Require unit tests

## Escalation Paths
- If security issue found → Notify security team, hold merge
- If architecture question → Loop in tech lead for approval
- If unclear if rule applies → Add to RULES.md and document decision

## What Gets Logged
- All rule violations + who created the code
- Weekly report: Top 3 violation types
- Monthly trend: Are violations increasing or decreasing?
