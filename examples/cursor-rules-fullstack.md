# Cursor Rules: Full-Stack Next.js App

Example of a `.cursor/rules/` setup for a Next.js + TypeScript + Prisma project.

---

## `.cursor/rules/general.mdc`

```markdown
---
description: General project conventions for this Next.js app
alwaysApply: true
---

## Stack
- Next.js 14 App Router, TypeScript, Tailwind CSS
- Prisma ORM with PostgreSQL
- tRPC for type-safe API layer
- Vitest for unit tests, Playwright for E2E

## Code Style
- Prefer `const` over `let`. Never use `var`.
- All functions must have explicit TypeScript return types.
- Use named exports only; no default exports except for Next.js pages.
- Zod for all runtime validation (never `any` or type assertions at boundaries).

## File Naming
- Components: `PascalCase.tsx`
- Utilities/hooks: `camelCase.ts`
- Server actions: `camelCase.action.ts`
- Route handlers: `route.ts` (Next.js convention)

## When Making Changes
Before touching shared utilities or Prisma schema, check what imports them — changes ripple.
Run `pnpm typecheck` before assuming a change is safe.
```

---

## `.cursor/rules/frontend/components.mdc`

```markdown
---
description: React component patterns for this project
globs: ["src/components/**/*.tsx", "src/app/**/*.tsx"]
alwaysApply: false
---

## Component Rules
- Use Server Components by default. Add `"use client"` only when needed (event handlers, hooks, browser APIs).
- Props interfaces: name them `{ComponentName}Props`, defined in the same file.
- No inline styles. Use Tailwind utility classes only.
- Use `cn()` from `src/lib/utils` for conditional class merging (not template literals).

## State Management
- Local state: `useState` / `useReducer`
- Server state: tRPC queries (via `@tanstack/react-query`)
- Global UI state: Zustand store in `src/stores/`
- No prop drilling beyond 2 levels — extract to context or store.

## Example: Good component structure
```tsx
interface UserCardProps {
  userId: string;
  showEmail?: boolean;
}

export function UserCard({ userId, showEmail = false }: UserCardProps) {
  const { data: user } = trpc.user.getById.useQuery({ id: userId });
  if (!user) return <Skeleton />;
  return (
    <div className={cn("rounded-lg border p-4", showEmail && "pb-6")}>
      <p className="font-medium">{user.name}</p>
      {showEmail && <p className="text-sm text-muted">{user.email}</p>}
    </div>
  );
}
```

---

## `.cursor/rules/backend/prisma.mdc`

```markdown
---
description: Database and Prisma conventions
globs: ["prisma/**", "src/server/**/*.ts"]
alwaysApply: false
---

## Prisma Rules
- Never use `prisma.findFirst` when you expect at most one result — use `findUnique`.
- Always select only needed fields in queries (no bare `findMany` on large tables).
- Wrap multi-step writes in `prisma.$transaction([...])`.
- Migration naming: `pnpm prisma migrate dev --name add_user_role_field` (snake_case, descriptive).

## Error Handling
- Catch `Prisma.PrismaClientKnownRequestError` for constraint violations (code `P2002` = unique).
- Never expose raw Prisma errors to the client — map to user-friendly tRPC errors.

## Soft Deletes
This project uses soft deletes. Always filter `where: { deletedAt: null }` unless intentionally querying deleted records.
```

---

## User Rules (Cursor Settings → Rules)

```
I prefer TypeScript. Show me full file content when making edits, not just the diff.
When I ask about performance, consider both runtime and bundle size.
If suggesting a library I'm not already using, flag it — I prefer to minimize dependencies.
```

---

## Why This Works

- `alwaysApply: true` on `general.mdc` means stack context is always present
- `globs` on component/backend rules means they load only for relevant files (saves context)
- User rules capture personal preferences that aren't appropriate to commit to the repo
- Each rule file is focused — easy to update one area without touching others
