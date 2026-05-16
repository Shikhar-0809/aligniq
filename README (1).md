# AlignIQ

A Goal Setting & Tracking Portal built for the AtomQuest Hackathon 1.0.

## For the LLM assistant (Cursor / Claude Code) — start here

**Before generating any code, read these files in order:**

1. [`CLAUDE.md`](./CLAUDE.md) — your behavioural contract
2. [`SCOPE.md`](./SCOPE.md) — what's in and out of scope
3. [`ARCHITECTURE.md`](./ARCHITECTURE.md) — system design and layer rules
4. [`DOMAIN_RULES.md`](./DOMAIN_RULES.md) — every business rule
5. [`CODING_STANDARDS.md`](./CODING_STANDARDS.md) — how code is written
6. [`DEMO_SCRIPT.md`](./DEMO_SCRIPT.md) — what the system must do live

These six files take 10 minutes to read. They prevent 10 hours of drift.

## For a human reviewer / judge

AlignIQ implements every Phase 1 and Phase 2 requirement from the AtomQuest
BRD: goal creation with validated weightage, manager approval with lock,
quarterly check-ins across four UoM types, shared goals with per-recipient
data isolation, three-role separation, audit trail, CSV export, escalation
rules engine, and an inline SMART goal co-pilot.

### Stack
- Next.js 14 (Pages Router) + TypeScript + Tailwind + shadcn/ui
- Supabase (Postgres with RLS, Auth)
- Claude Haiku for the SMART co-pilot
- Resend for email
- Vercel hosting

### Cost
$0/month infrastructure (free tiers) + ~$0.001 per goal for AI co-pilot.

## Local development

```bash
# Prereqs: Node 20+, a Supabase project, an Anthropic API key, a Resend key

cp .env.local.example .env.local
# fill in:
#   NEXT_PUBLIC_SUPABASE_URL
#   NEXT_PUBLIC_SUPABASE_ANON_KEY
#   SUPABASE_SERVICE_ROLE_KEY
#   ANTHROPIC_API_KEY
#   RESEND_API_KEY
#   COPILOT_ENABLED=true

npm install
npm run db:migrate    # applies migrations/*.sql in order
npm run db:seed       # seeds test users and demo data
npm run dev
```

## Running tests

```bash
npm test                 # domain unit tests
npm run test:rls         # RLS policy assertions
```

## Demo reset

```bash
npm run demo:reset       # wipes data, reseeds known demo state
```

Used before each demo rehearsal and the live demo.

## Project structure

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the full directory layout and
layer rules.

## Team

- Shikhar
- (teammate name)
