# GitHub Copilot CLI: Full-Stack Node.js App

Example of a complete Copilot CLI instruction setup for a Node.js + TypeScript + Express project.

---

## `.github/copilot-instructions.md` (repo-wide)

```markdown
## Stack
- Node.js 20, TypeScript, Express 5
- PostgreSQL via `pg` (no ORM — raw SQL with typed query wrappers in `src/db/`)
- Jest for unit and integration tests
- ESLint + Prettier; run `npm run lint` before committing

## Code Style
- All functions and methods must have explicit TypeScript return types.
- Use `async/await` everywhere. Never mix with `.then()/.catch()`.
- Error handling: throw typed errors from `src/errors.ts`, never raw `Error('message')`.
- Never use `any`. If a type is genuinely unknown, use `unknown` and narrow it.

## Project Layout
- `src/routes/` — Express route handlers (thin, delegate to services)
- `src/services/` — Business logic (no direct DB access)
- `src/db/` — All database queries (no business logic)
- `src/errors.ts` — Shared typed error classes
- `tests/` — Mirrors `src/` structure

## Testing
- Unit tests mock `src/db/` — never hit a real database.
- Integration tests use the `test` DB (set via `DATABASE_URL_TEST` env var).
- Test files: `*.test.ts` co-located or under `tests/`.
- Run: `npm test` (unit) or `npm run test:integration` (integration).

## When Suggesting Changes
- Check `src/errors.ts` before creating new error types — reuse existing ones.
- If adding a route, add a corresponding service and db layer — never put SQL in a route handler.
- Migrations live in `db/migrations/` — use `npm run migrate:new` to scaffold.
```

---

## `.github/instructions/routes.instructions.md` (path-scoped)

```markdown
---
applyTo: "src/routes/**/*.ts"
---

## Route Handler Rules
- Route handlers must only: validate input, call a service, return a response.
- Use `req.body`, `req.params`, `req.query` — always validate with `zod` schemas defined in `src/schemas/`.
- Return consistent shapes: `{ data: T }` for success, `{ error: string }` for client errors.
- Use `next(err)` to forward errors to the global error handler — never call `res.status(500)` directly.

## Example: Good route handler
```ts
export async function getUser(req: Request, res: Response, next: NextFunction): Promise<void> {
  const parsed = getUserSchema.safeParse(req.params);
  if (!parsed.success) {
    res.status(400).json({ error: parsed.error.message });
    return;
  }
  try {
    const user = await userService.getById(parsed.data.id);
    res.json({ data: user });
  } catch (err) {
    next(err);
  }
}
```
```

---

## `.github/instructions/tests.instructions.md` (path-scoped)

```markdown
---
applyTo: "**/*.test.ts"
---

## Test Rules
- Use `describe` blocks that mirror the function/module name.
- Each `it` description should complete the sentence: "it should..."
- Mock all external dependencies at the top of the test file with `jest.mock()`.
- Use `beforeEach` to reset mocks — never rely on test order.
- Prefer `toMatchObject` over `toEqual` for partial matching on large objects.

## Example: Good unit test
```ts
jest.mock('../../src/db/users');

describe('userService.getById', () => {
  beforeEach(() => jest.resetAllMocks());

  it('should return a user when found', async () => {
    (db.getUserById as jest.Mock).mockResolvedValue({ id: '1', name: 'Alice' });
    const result = await userService.getById('1');
    expect(result).toMatchObject({ id: '1', name: 'Alice' });
  });

  it('should throw NotFoundError when user does not exist', async () => {
    (db.getUserById as jest.Mock).mockResolvedValue(null);
    await expect(userService.getById('999')).rejects.toThrow(NotFoundError);
  });
});
```
```

---

## `$HOME/.copilot/copilot-instructions.md` (personal / local only)

```markdown
## My Preferences
- I work in TypeScript. If you suggest JavaScript, convert it to TypeScript.
- Lead with the code change, put explanation after.
- When I ask to "refactor", don't change behavior — only improve structure/readability.
- Flag dependency additions — I prefer to minimize `package.json` bloat.
- When suggesting SQL queries, include the index that should support the query.
```

---

## Why This Works

- **Repo-wide instructions** set the non-negotiables (stack, error handling, structure) visible to every contributor.
- **Path-scoped instructions** load only for relevant files — routes rules don't pollute test context and vice versa.
- **Personal instructions** capture workflow preferences that shouldn't be committed (e.g., "lead with code").
- **Priority order**: local > repo-wide > path-scoped means personal preferences always win without overwriting shared standards.
- Each file stays under one page — Copilot reads all of them; brevity keeps them effective.
