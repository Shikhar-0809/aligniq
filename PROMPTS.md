# PROMPTS.md — Reusable prompts for Cursor / Claude Code

These are tested prompts for common build tasks. Paste them as-is and fill in
the bracketed parts. Each one starts by anchoring the LLM to the project's
context files, which prevents drift.

---

## Prompt: Start of every new session

Use this as the first message in any fresh Cursor or Claude Code conversation.

```
Read these files before doing anything:
1. CLAUDE.md
2. SCOPE.md
3. ARCHITECTURE.md
4. DOMAIN_RULES.md
5. CODING_STANDARDS.md

Then confirm in one sentence what stack we're using and what is currently
out of scope. Do not write any code yet — wait for my next message.
```

This forces a context load. If the LLM tries to skip the read, it will fail
the confirmation step.

---

## Prompt: Build a new feature

```
Re-read CLAUDE.md and the relevant section of DOMAIN_RULES.md.

I need to build [feature name].

Per ARCHITECTURE.md, this code lives in:
- Domain logic: [path]
- API handler: [path]
- UI component: [path]
- DB queries: [path]

Per DOMAIN_RULES.md §[N], the business rules are:
[paste relevant rules]

Before writing code:
1. List the files you will create or modify.
2. For each, write one sentence on what it will do.
3. Wait for my approval before writing any code.

When you do write code, follow CODING_STANDARDS.md strictly.
```

---

## Prompt: Fix a bug

```
Re-read CLAUDE.md.

There is a bug: [exact description, including how to reproduce].

Before suggesting a fix:
1. Identify the file(s) where the bug lives.
2. Explain the root cause in two sentences.
3. Propose the minimal fix.
4. Confirm the fix doesn't violate any rule in DOMAIN_RULES.md.

Do not refactor surrounding code. Do not add tests unless I ask. Minimal
change only.
```

The "minimal change only" line is critical. Without it, LLMs will helpfully
"clean up" three files while fixing one bug.

---

## Prompt: Write a domain function

```
Re-read DOMAIN_RULES.md §[N] and CODING_STANDARDS.md.

Write the function `[functionName]` in `lib/domain/[file].ts`.

Signature:
[paste TS signature]

Behaviour: [paste the exact rules from DOMAIN_RULES.md]

Constraints:
- Pure function. No side effects. No `Date.now()` — accept date as a parameter.
- Throws `DomainError` for business-rule violations with appropriate status codes.
- Return type explicit.

Also write the unit tests in `tests/domain/[file].test.ts` covering:
- The happy path
- Every edge case listed in DOMAIN_RULES.md for this function
- One test per behaviour
```

---

## Prompt: Write a Supabase migration

```
Re-read ARCHITECTURE.md (data model section).

Write a Postgres migration in `migrations/[NNN]_[description].sql`.

[Describe the schema change.]

Constraints:
- Idempotent where possible (`CREATE TABLE IF NOT EXISTS`, etc.)
- Include RLS policy changes if the table is new
- Include the audit trigger attachment if the table is mutable
- Do not modify existing migrations — write a new one

Show me the SQL. Don't apply it.
```

---

## Prompt: Write an API handler

```
Re-read CODING_STANDARDS.md (the API handler template).

Write `pages/api/[path].ts` following the template exactly.

Endpoint: [METHOD] [path]
Auth: [required role(s)]
Request body schema: [paste Zod schema or describe]
Response: [shape]

The handler must:
1. Method check
2. Auth (use `getAuthedUser`)
3. Validate body with Zod
4. Authorise: [the specific check]
5. Delegate to `lib/domain/[function]` and `lib/db/[function]`
6. Return result

No business logic in the handler. Delegate.
```

---

## Prompt: Build a UI component

```
Re-read CODING_STANDARDS.md (React rules) and look at an existing component
in components/ for the file conventions.

Build `components/[path]/[ComponentName].tsx`.

Purpose: [one sentence]

Props:
[paste prop types]

Behaviour:
[describe]

Constraints:
- shadcn primitives only. Don't import raw `<button>` etc.
- Tailwind classes only. No CSS files.
- Form? Use react-hook-form + Zod resolver from `lib/domain/`.
- Server data? Use React Query. Don't fetch in useEffect.
- Loading state, empty state, error state all required.
- Disabled buttons must have a tooltip explaining why.
```

---

## Prompt: When the LLM suggests something out of scope

Sometimes the LLM will propose adding a feature that isn't on the plan. Use
this to redirect:

```
Stop. Check SCOPE.md. Is what you just proposed in the "In scope" list?

If no, explain why you proposed it and then drop it. We're not adding it.

If yes, point me to the specific line in SCOPE.md so I can confirm.
```

---

## Prompt: Demo seed data

```
Re-read DEMO_SCRIPT.md.

Generate a SQL seed script in `migrations/004_seed_data.sql` that creates
the exact state needed for the demo script.

Required state after running:
- Cycle FY26, active, with all four quarter dates set
- 9 users (see ARCHITECTURE.md test users table)
- 4 thrust areas: Customer Excellence, Operational Efficiency, Innovation,
  People & Culture
- For emp.a1: three goals in 'approved' state across different UoM types
  for the live check-in demo, plus three deliberately bad goals in 'draft'
  state for the SMART co-pilot demo:
  - "Make the website better soon" (no measurability, no timeline)
  - "Improve team productivity" (no metric, no target)
  - "Increase sales somehow" (no number, no UoM)
- For emp.a2: a submitted but unapproved goal sheet (so the manager has
  something to approve live)
- One shared goal owned by manager.a, distributed to emp.a1, emp.a2, emp.a3

Make the data realistic — names, titles, descriptions. This is what judges
see.
```

---

## Prompt: Pre-demo health check

Run this against the deployed site 30 minutes before the demo:

```
Walk through every step of DEMO_SCRIPT.md in production. For each step,
either confirm it works or describe what's broken. Do not fix anything —
just report.

After the walkthrough, run `npm run demo:reset` and confirm the seed state
is restored.

If anything is broken, we triage. Don't start fixing without my go-ahead.
```

---

## Anti-prompts: things to never tell the LLM

These prompts have caused drift in past projects. Don't use them.

- ❌ "Make this better" — too vague, results in random refactoring
- ❌ "Add tests for everything" — results in trivial tests that test nothing
- ❌ "Make it production-ready" — opens the floodgates to feature creep
- ❌ "Add error handling" — without specifics, results in try/catch everywhere
- ❌ "Optimise this" — premature optimisation in a 48-hour build
- ❌ "Clean up the codebase" — guaranteed regression risk

Always be specific. Always anchor to a file. Always state what's out of scope.
