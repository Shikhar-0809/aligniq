# ARCHITECTURE.md — How the system is built

## Layers (this is the law)

```
┌─────────────────────────────────────────────────────────────┐
│  pages/                                                     │
│  Route components. Server-side fetch via getServerSideProps │
│  for role-gated pages. Client components for forms.         │
├─────────────────────────────────────────────────────────────┤
│  components/                                                │
│  UI primitives (shadcn re-exports) and feature components.  │
│  No business logic. No direct DB calls.                     │
├─────────────────────────────────────────────────────────────┤
│  pages/api/*                                                │
│  HTTP handlers. Do exactly four things:                     │
│    1. Authenticate (verify Supabase session)                │
│    2. Validate input (Zod schema)                           │
│    3. Authorise (call domain function to check)             │
│    4. Delegate to domain function, return its result        │
│  No business logic in handlers. None.                       │
├─────────────────────────────────────────────────────────────┤
│  lib/domain/                                                │
│  Pure TypeScript. Validation, scoring, state machines.      │
│  No imports from `lib/db/`, `pages/`, or `components/`.     │
│  These functions are deterministic and unit-tested.         │
├─────────────────────────────────────────────────────────────┤
│  lib/db/                                                    │
│  Supabase client + typed query functions.                   │
│  Each table gets one file: goals.ts, checkins.ts, etc.      │
│  Query functions only. No validation, no scoring.           │
├─────────────────────────────────────────────────────────────┤
│  lib/copilot/                                               │
│  Claude API client, prompt template, response parser.       │
│  One entry point: `scoreGoal(draft) → SmartScore | null`.   │
│  Returns null on timeout, error, or kill switch.            │
├─────────────────────────────────────────────────────────────┤
│  Supabase (Postgres):                                       │
│  - Tables with RLS policies                                 │
│  - Audit triggers on every mutable table                    │
│  - No business logic in stored procedures (only audit)      │
└─────────────────────────────────────────────────────────────┘
```

## Dependency rules (enforced by code review, not tooling)

- `components/` may import from `lib/domain/` (for pure helpers like
  `validateWeightageTotal`) but never from `lib/db/`.
- `pages/api/*` may import from `lib/domain/`, `lib/db/`, `lib/copilot/`.
- `lib/domain/` imports from nothing except other `lib/domain/` files and
  TypeScript types.
- `lib/db/` imports only from the Supabase client and TypeScript types.
- `lib/copilot/` imports only from `@anthropic-ai/sdk`, Zod, and types.

If you find yourself wanting to break these rules, you have a design problem.
Stop and ask the user.

## Directory structure

```
alignIQ/
├── CLAUDE.md
├── SCOPE.md
├── ARCHITECTURE.md
├── DOMAIN_RULES.md
├── CODING_STANDARDS.md
├── DEMO_SCRIPT.md
├── README.md
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── components.json                  # shadcn config
├── .env.local.example
├── migrations/
│   ├── 001_initial_schema.sql
│   ├── 002_rls_policies.sql
│   ├── 003_audit_triggers.sql
│   └── 004_seed_data.sql
├── lib/
│   ├── db/
│   │   ├── client.ts                # Supabase client setup
│   │   ├── users.ts
│   │   ├── cycles.ts
│   │   ├── thrust-areas.ts
│   │   ├── goals.ts
│   │   ├── shared-goals.ts
│   │   ├── checkins.ts
│   │   └── audit.ts
│   ├── domain/
│   │   ├── weightage.ts             # validateWeightageTotal, validateGoalCount
│   │   ├── score-calculator.ts      # scoreGoal per UoM
│   │   ├── approval-state.ts        # state machine for goal lock/unlock
│   │   ├── window-enforcement.ts    # isCheckinWindowOpen
│   │   └── escalation.ts            # rules engine
│   ├── copilot/
│   │   ├── client.ts                # Anthropic SDK setup
│   │   ├── prompt.ts                # the prompt template
│   │   ├── parser.ts                # Zod schema for response
│   │   └── index.ts                 # scoreGoal() entry point
│   └── types.ts                     # shared TS types
├── pages/
│   ├── _app.tsx
│   ├── index.tsx                    # role-based redirect
│   ├── login.tsx
│   ├── employee/
│   │   ├── goals.tsx                # list + create
│   │   ├── goals/[id].tsx           # edit one goal
│   │   └── checkins.tsx             # quarterly entry
│   ├── manager/
│   │   ├── team.tsx                 # team's submitted sheets
│   │   ├── approve/[employeeId].tsx
│   │   └── checkins.tsx
│   ├── admin/
│   │   ├── dashboard.tsx            # completion tile, escalations
│   │   ├── cycles.tsx
│   │   ├── users.tsx
│   │   ├── thrust-areas.tsx
│   │   ├── audit.tsx
│   │   └── export.tsx
│   └── api/
│       ├── goals/
│       │   ├── index.ts             # GET (list), POST (create)
│       │   └── [id].ts              # GET, PATCH, DELETE
│       ├── goals/submit.ts          # employee submits sheet
│       ├── goals/approve.ts         # manager approves
│       ├── checkins/
│       │   └── [goalId].ts
│       ├── copilot/score.ts
│       ├── admin/
│       │   ├── unlock.ts
│       │   ├── escalations/run.ts
│       │   └── export.ts
│       └── auth/                    # Supabase-managed
├── components/
│   ├── ui/                          # shadcn primitives, do not modify
│   ├── shell/
│   │   ├── EmployeeShell.tsx
│   │   ├── ManagerShell.tsx
│   │   └── AdminShell.tsx
│   ├── goals/
│   │   ├── GoalForm.tsx
│   │   ├── GoalCard.tsx
│   │   ├── SmartScoreBadge.tsx
│   │   ├── WeightageBar.tsx
│   │   └── UomFormulaStrip.tsx
│   ├── checkins/
│   │   └── CheckinForm.tsx
│   └── audit/
│       └── AuditDiffViewer.tsx
└── tests/
    ├── domain/
    │   ├── weightage.test.ts
    │   ├── score-calculator.test.ts
    │   ├── approval-state.test.ts
    │   └── escalation.test.ts
    └── rls/
        └── policies.sql             # pgTAP-style assertions
```

## Data model

### Tables

```sql
users (
  id            uuid PK,
  email         text UNIQUE,
  name          text,
  manager_id    uuid REFERENCES users(id),
  role          text CHECK (role IN ('employee','manager','admin')),
  created_at    timestamptz
)

cycles (
  id            uuid PK,
  year          int,
  phase1_open   date,    -- 1st May
  q1_open       date,    -- July
  q2_open       date,    -- October
  q3_open       date,    -- January
  q4_open       date,    -- March/April
  status        text CHECK (status IN ('draft','active','closed')),
  UNIQUE(year)
)

thrust_areas (
  id            uuid PK,
  name          text,
  description   text
)

goals (
  id                    uuid PK,
  owner_id              uuid REFERENCES users(id),
  cycle_id              uuid REFERENCES cycles(id),
  thrust_area_id        uuid REFERENCES thrust_areas(id),
  title                 text,
  description           text,
  uom_type              text CHECK (uom_type IN
                          ('numeric_min','numeric_max',
                           'percent_min','percent_max',
                           'timeline','zero_based')),
  target                jsonb,    -- shape varies by uom_type, see DOMAIN_RULES.md
  weightage             numeric CHECK (weightage >= 10 AND weightage <= 100),
  status                text CHECK (status IN
                          ('draft','submitted','approved','rejected')),
  is_shared_template    boolean DEFAULT false,
  locked_at             timestamptz,
  created_at            timestamptz,
  updated_at            timestamptz
)

shared_goal_recipients (
  id                    uuid PK,
  template_goal_id      uuid REFERENCES goals(id),
  recipient_id          uuid REFERENCES users(id),
  recipient_weightage   numeric CHECK (recipient_weightage >= 10),
  status                text,
  locked_at             timestamptz,
  UNIQUE(template_goal_id, recipient_id)
)

checkins (
  id                    uuid PK,
  goal_id               uuid REFERENCES goals(id),
  recipient_id          uuid REFERENCES users(id),  -- NULL for non-shared
  quarter               text CHECK (quarter IN ('Q1','Q2','Q3','Q4')),
  actual                jsonb,
  status                text CHECK (status IN
                          ('not_started','on_track','completed')),
  employee_comment      text,
  manager_comment       text,
  created_at            timestamptz,
  updated_at            timestamptz,
  UNIQUE(goal_id, recipient_id, quarter)
)

audit_log (
  id           uuid PK,
  entity       text,           -- 'goal', 'checkin', 'approval', 'escalation'
  entity_id    uuid,
  actor_id     uuid,
  action       text,           -- 'create', 'update', 'delete', 'lock', 'unlock'
  before       jsonb,
  after        jsonb,
  created_at   timestamptz DEFAULT now()
)
```

### Why shared goals work this way

The template (`goals` row with `is_shared_template=true`) holds the definition:
title, description, thrust area, UoM type, target. These are shared and
read-only to recipients.

Each recipient gets a row in `shared_goal_recipients` with their own weightage
(which participates in *their* 100% total, not the template owner's).

Check-ins always have a `goal_id`. For non-shared goals, `recipient_id` is
NULL. For shared goals, `recipient_id` is the specific recipient, so each
recipient's actuals are isolated. The unique constraint
`(goal_id, recipient_id, quarter)` prevents duplicate check-ins.

This avoids cascading data contamination. The owner's progress does not become
B's progress.

## RLS policies (the security boundary)

RLS is enforced at the database. The app cannot bypass it because the Supabase
client uses anon-key + JWT.

### Policy summary

| Table                    | SELECT                                  | INSERT/UPDATE/DELETE                              |
|--------------------------|-----------------------------------------|---------------------------------------------------|
| users                    | self, manager sees reports, admin all   | admin only                                        |
| cycles                   | all authed                              | admin only                                        |
| thrust_areas             | all authed                              | admin only                                        |
| goals                    | owner, owner's manager, admin           | owner (when not locked), manager (during approval), admin |
| shared_goal_recipients   | recipient, recipient's manager, admin   | recipient (own weightage only), admin             |
| checkins                 | goal owner/recipient, their manager, admin | owner/recipient (in window), manager (own column), admin |
| audit_log                | admin only                              | trigger-only (no direct writes)                   |

### Test users (seeded)

| Email                     | Role     | Manager      |
|---------------------------|----------|--------------|
| admin@aligniq.test        | admin    | —            |
| manager.a@aligniq.test    | manager  | —            |
| manager.b@aligniq.test    | manager  | —            |
| emp.a1@aligniq.test       | employee | manager.a    |
| emp.a2@aligniq.test       | employee | manager.a    |
| emp.a3@aligniq.test       | employee | manager.a    |
| emp.b1@aligniq.test       | employee | manager.b    |
| emp.b2@aligniq.test       | employee | manager.b    |
| emp.b3@aligniq.test       | employee | manager.b    |

The RLS test suite (`tests/rls/policies.sql`) impersonates each of these and
asserts what they can and cannot see. Run before any UI work begins.

## Audit triggers

One PL/pgSQL function `record_audit()` is attached as an AFTER trigger to
`goals`, `shared_goal_recipients`, `checkins`. It writes to `audit_log` with
the row's `before` and `after` state and `auth.uid()` as the actor.

Application code does not write to `audit_log` directly. The trigger is the
single source of truth for changes.

## Co-pilot architecture

```
GoalForm component
  ↓ user clicks "Review before submit"
POST /api/copilot/score
  ↓ 1. Authenticate
  ↓ 2. Zod-validate goal draft
  ↓ 3. Call lib/copilot/scoreGoal(draft)
       ├─ build prompt from template
       ├─ Anthropic SDK call with AbortController (2s timeout)
       ├─ Zod-parse response
       └─ return SmartScore or null
  ↓ 4. Return result (200 with score, or 200 with score=null)
GoalForm renders side panel:
  - SmartScoreBadge with the score
  - Per-dimension issues
  - "Use suggestion" / "Keep mine" buttons
  - Submission button remains enabled regardless
```

The endpoint *never* returns an error to the client. Failure modes return
`{ score: null, reason: 'timeout' | 'parse_error' | 'disabled' }` and the UI
treats all three identically: skip the side panel, allow submission.

## Hosting

- Vercel (free tier) for Next.js
- Supabase (free tier) for Postgres + Auth
- Resend (free tier, 100/day) for emails
- Anthropic API for Claude Haiku (pay-as-you-go, ~$0.001 per goal)

Total infra cost: $0/month + Claude usage. Document this on the architecture
slide.
