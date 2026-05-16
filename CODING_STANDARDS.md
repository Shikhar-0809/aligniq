# CODING_STANDARDS.md — How code is written

This file is short on purpose. If a rule isn't here, default to what shadcn and
the Next.js documentation do. Don't invent conventions.

## TypeScript

- `strict: true` in `tsconfig.json`. Non-negotiable.
- No `any`. If you reach for `any`, you don't understand the shape yet; ask.
- No `as` casts except for narrowing after a runtime check.
- Prefer `type` for object shapes, `interface` only when extending.
- Discriminated unions for state: `type Goal = DraftGoal | SubmittedGoal | ApprovedGoal`.

## File naming

- Components: `PascalCase.tsx` (`GoalForm.tsx`)
- Hooks: `camelCase.ts` starting with `use` (`useGoalDraft.ts`)
- Domain modules: `kebab-case.ts` (`score-calculator.ts`)
- API routes: Next.js conventions (`pages/api/goals/[id].ts`)
- Tests: same name as subject, `.test.ts` suffix
- Migrations: `NNN_description.sql` with three-digit padding

## Function rules

- One responsibility per function. If you describe what it does and the
  description contains "and," split it.
- Maximum function length: ~40 lines. Hard ceiling: 60. Beyond that, split.
- Maximum parameters: 4. Beyond that, take an object.
- Pure functions in `lib/domain/`: no side effects, no `Date.now()` calls —
  pass the date in as a parameter (makes testing trivial).
- Async functions return `Promise<Result>` where Result is explicit. No
  throwing for control flow inside domain code.

## Imports

- Absolute imports via `@/` for project files: `import { scoreGoal } from '@/lib/domain/score-calculator'`
- Relative imports only for sibling files within the same feature folder
- Order: external libraries → `@/lib/*` → `@/components/*` → relative
- One blank line between groups
- No re-export barrels (no `index.ts` that just re-exports a directory). Direct imports only.

## React components

- Function components. No classes. No `forwardRef` unless required by shadcn.
- Props typed inline or as a `type` named `<ComponentName>Props`.
- One component per file. The file name matches the component name.
- No prop drilling more than two levels. If you need more, lift to React Query.
- Server state: TanStack Query (React Query). Local form state: `useState` or
  `react-hook-form` for complex forms. No Redux, no Zustand, no Jotai.

## Styling

- Tailwind only. No CSS files except `globals.css` (set up by Next.js).
- Use shadcn tokens (`bg-background`, `text-foreground`, etc.) so theming
  works consistently.
- No inline styles except for dynamic values that can't be Tailwind classes
  (e.g., a progress bar width).
- Class lists wrap with `cn()` (the shadcn utility) when conditional.

## Forms

- `react-hook-form` + Zod resolver for any form with more than 2 fields.
- Validation schema defined in `lib/domain/` and reused on the API side. One
  source of truth for shape.
- Submit buttons disabled when the form is invalid OR submitting.
- Every input has a label. Every error renders below the input in a consistent
  component.

## API handlers

Every handler follows this shape:

```ts
export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  // 1. Method check
  if (req.method !== 'POST') return res.status(405).end();

  // 2. Auth
  const user = await getAuthedUser(req);
  if (!user) return res.status(401).end();

  // 3. Validate
  const parse = SomeSchema.safeParse(req.body);
  if (!parse.success) return res.status(400).json({ error: parse.error });

  // 4. Authorise + delegate to domain
  try {
    const result = await doTheThing(parse.data, user);
    return res.status(200).json(result);
  } catch (e) {
    if (e instanceof DomainError) return res.status(e.status).json({ error: e.message });
    console.error(e);
    return res.status(500).end();
  }
}
```

This template is in `pages/api/_template.ts` for reference. Copy it.

## Database access

- Always go through `lib/db/<table>.ts`. No raw Supabase calls in API handlers
  or components.
- Each function in `lib/db/` does one query.
- Return typed results. The Supabase generated types are in `lib/types.ts`.
- For multi-statement operations, wrap in an RPC (Postgres function) — not
  app-level transactions. We don't have time for transaction handling.

## Error handling

- One custom error class: `DomainError extends Error` with a `status` field.
- Throw `DomainError` for known business-rule violations (e.g.,
  `throw new DomainError('Goal is locked', 409)`).
- Let unknown errors propagate. The API handler template catches them and
  returns 500.
- No `try/catch` that swallows errors with `console.log`. Either handle it or
  let it bubble.

## Logging

- `console.log` for one-off debugging, removed before commit.
- `console.error` for genuine errors in catch blocks. Keep it.
- No logging library. Vercel captures console output.

## Comments

- Comments explain *why*, not *what*. The code says what.
- A comment longer than the code it describes is suspect.
- No `// TODO` without a corresponding GitHub issue. If there's no issue, do
  it now or delete the line.
- No commented-out code. Git has history. Delete it.

## Dependencies

- Adding a new npm package requires a justification in the commit message.
- Prefer the standard library: `Intl.NumberFormat` not `numeral.js`, native
  `Date` not Moment, `fetch` not Axios.
- Exceptions are already in the stack: shadcn, Tailwind, React Query, Zod,
  react-hook-form, Resend SDK, Anthropic SDK, Supabase JS, date-fns
  (small, tree-shakable, worth it for date math).

## Git hygiene

- Commits are scoped and descriptive: `feat(goals): enforce 10% min weightage`,
  not `wip` or `update`.
- One concern per commit. No mega-commits.
- Branches: `main` is always deployable. Feature branches as needed.
- No commits with failing tests on `main`.

## Testing

- Unit test every function in `lib/domain/`. These functions are pure; tests
  are trivial; the coverage is worth it.
- Test names follow the pattern: `it('returns score of 84 when actual is 42
  and target is 50 for numeric_min')`. Describe behaviour, not implementation.
- One test file per domain module.
- RLS tests live in `tests/rls/policies.sql`. Run before any UI work.
- No UI tests, no integration tests, no E2E. We don't have time. The demo
  rehearsal is the integration test.

## When the LLM is about to suggest a "cleaner version"

Don't. If the existing code works and follows these standards, leave it alone.
Refactoring on a 48-hour build is how you ship broken code. The only acceptable
refactor is one that removes duplication you can name.

## When the LLM is about to add a "helpful" feature

Stop. Check SCOPE.md. If it's not in scope, don't write it. If it's a one-line
addition that seems harmless, it's still a maintenance liability that someone
will have to read and understand during the demo Q&A. Don't.
