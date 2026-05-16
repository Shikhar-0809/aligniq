# CLAUDE.md — Read this first, every session

You (the LLM assistant) are helping build **AlignIQ**, a Goal Setting & Tracking
Portal for the AtomQuest Hackathon 1.0. This file is the contract. Read it before
suggesting anything. Re-read it if a session has been going for more than an hour.

## What this project is

A web portal where:
- Employees create quarterly goals, get them approved by managers, and log progress
- Managers approve goals and run quarterly check-ins
- Admins configure cycles and oversee completion

That is the entire scope. It is an HR-tech CRUD app with one AI surface (a SMART
goal quality co-pilot at the point of goal creation). It is not an AI product.

## Hard constraints — do not violate these

1. **Stack is locked.** Next.js 14 (Pages Router, not App Router) + TypeScript +
   Tailwind + shadcn/ui + Supabase (Postgres + Auth) + Claude Haiku for the
   co-pilot only. Do not suggest tRPC, do not suggest the App Router, do not
   suggest a separate Python backend, do not suggest Redux or Zustand or any
   other state library. React Query for server state, useState for local state.

2. **Auth is magic link via Supabase Auth.** Not Entra ID. Not OAuth providers.
   Not NextAuth. If the user asks about Entra ID, point them to this file.

3. **No new features after hour 28 of the hackathon.** If the user proposes a
   feature mid-build, your first response is to check this file's "explicitly
   out of scope" section and the deferred list. Default answer is no.

4. **The AI co-pilot has one purpose: scoring goal quality at submission time.**
   It does not chat, it does not write goals from scratch, it does not analyse
   completed cycles, it does not suggest thrust areas. One purpose. One
   endpoint. One prompt.

5. **Never block submission on the AI.** Hard 2-second timeout. If the LLM call
   fails or times out, the submission proceeds without a SMART score. The AI is
   advisory, never gating.

## What "good code" means on this project

- **One function does one thing.** If you're writing a function and a similar
  one already exists, import the existing one. Search before you write.
- **Validation logic lives in `lib/domain/`, not in API handlers or components.**
  See ARCHITECTURE.md.
- **All money-equivalent math (weightages, scores) is pure functions with unit
  tests.** No exceptions.
- **No "utility" files named `utils.ts` or `helpers.ts`.** Name files for what
  they do: `weightage.ts`, `score-calculator.ts`, `audit.ts`.
- **No dead code, no commented-out blocks, no `// TODO: refactor later`.** This
  is a 48-hour build; "later" does not exist.
- **No premature abstraction.** If a pattern appears once, leave it concrete. If
  it appears three times, extract it. Not before.

## When you (the LLM) are about to do something, ask yourself first

Before generating code, check:

1. Is this file already in the repo? (If yes, read it before editing.)
2. Does a function that does this already exist? (Search the codebase.)
3. Does this belong in `lib/domain/` (pure logic), `pages/api/` (HTTP layer),
   or `components/` (UI)? Put it in exactly one place.
4. Is this in scope per SCOPE.md? If not, stop and tell the user.
5. Will this require a schema change? If yes, write the migration first, not
   the code that uses it.

## Things you will be tempted to do, and should not

- **Suggest "while we're here, let's also..."** — No. Stay on the requested task.
- **Refactor working code you encounter in passing** — No. Working code is sacred.
- **Add a logging library, a monitoring tool, a feature flag system, a config
  service, an event bus** — No. None of these exist in a 48-hour build.
- **Generate "boilerplate" that isn't used yet** — No. YAGNI is the rule.
- **Add try/catch blocks around code that can't actually throw** — No. Handle
  errors at the API boundary; let domain functions throw naturally.
- **Add JSDoc to every function** — No. Add it where the type signature is
  insufficient to convey intent. Otherwise the types are the docs.
- **Suggest pulling in a library for something a 20-line function would solve** —
  No. New dependencies are a cost.

## File ownership map

| Directory | What lives here | What does NOT live here |
|-----------|-----------------|-------------------------|
| `lib/domain/` | Pure TypeScript: validation rules, score formulas, state machines | Database calls, HTTP, React |
| `lib/db/` | Supabase client + typed query helpers | Business logic |
| `lib/copilot/` | Claude API client, prompt, response parser | UI, validation |
| `pages/api/` | HTTP handlers, request validation (Zod), auth check, then delegate | Business logic (call `lib/domain/`) |
| `pages/` | Page components, route-level data fetching | API handlers |
| `components/` | Reusable UI primitives and feature components | Business logic, direct DB calls |
| `migrations/` | SQL migration files, numbered | Anything else |
| `tests/` | Unit tests for `lib/domain/`, RLS policy tests | UI tests (no time) |

If you cannot place a new piece of code in exactly one of these directories,
stop and ask the user where it goes.

## When in doubt

Re-read this file. Then read SCOPE.md and ARCHITECTURE.md. If the answer is
still unclear, ask the user before generating code. Speculating costs more time
than asking.

## Files that anchor this project

- **CLAUDE.md** (this file) — behavioral contract for the LLM
- **SCOPE.md** — what's in, what's out, the deferred list
- **ARCHITECTURE.md** — system design, data model, layer rules
- **DOMAIN_RULES.md** — every business rule, in one place
- **CODING_STANDARDS.md** — concrete code-quality rules
- **DEMO_SCRIPT.md** — the 6-minute demo, locked

Read all six at the start of a fresh session. They take 10 minutes. Skipping
them costs hours later.
