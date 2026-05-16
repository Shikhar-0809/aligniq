# DOMAIN_RULES.md — Every business rule, in one place

If a rule exists, it's here. If a rule isn't here, it doesn't exist. When in
doubt about how something should behave, this file decides.

## 1. Goal sheet validation

A goal sheet is the collection of goals owned by one employee in one cycle.

- **Weightage total**: the sum of all goal weightages on a sheet equals 100%.
  Submission is blocked until this holds.
- **Per-goal minimum**: each goal weightage is at least 10%.
- **Per-goal maximum**: no explicit max (95% is allowed if the other goal is
  5%, but the 10% minimum rules that out — effectively 90% max in practice).
- **Goal count**: at most 8 goals per employee per cycle.
- **Shared goal weightages**: a recipient's weightage on a shared goal counts
  toward *their* 100%, not the template owner's. The template owner's 100%
  validation is over their own non-shared goals plus any shared templates
  they own with their own weightage on them.

Implementation: `lib/domain/weightage.ts`, single function
`validateGoalSheet(goals: GoalDraft[]) → ValidationResult`.

## 2. Score formulas (the four UoM types)

All formulas return a percentage in `[0, 150]`. We cap at 150% to prevent
absurd numbers from breaking the UI. The cap is documented and intentional.

### 2.1 Numeric Min / Percent Min (higher is better)

```
score = clamp(actual / target * 100, 0, 150)
```

- `target = 50`, `actual = 42` → `84.0%`
- `target = 50`, `actual = 75` → `150.0%` (capped)
- `target = 0` → error: target cannot be zero for this UoM (validation catches)
- `actual < 0` → treated as 0

### 2.2 Numeric Max / Percent Max (lower is better)

```
if actual == 0:
  score = 150  (perfect, capped)
else:
  score = clamp(target / actual * 100, 0, 150)
```

- `target = 24`, `actual = 19` → `126.3%`
- `target = 24`, `actual = 30` → `80.0%`
- `target = 24`, `actual = 0` → `150%` (no errors at all — perfect, capped)
- `actual < 0` → treated as 0

### 2.3 Timeline (date-based)

Stored target shape: `{ deadline: 'YYYY-MM-DD' }`.
Stored actual shape: `{ completion_date: 'YYYY-MM-DD' | null }`.

```
if completion_date is null:
  score = "Pending"  (not a number; rendered separately)
elif completion_date <= deadline:
  score = 100
else:
  days_late = completion_date - deadline
  score = max(0, 100 - days_late * 5)
```

- Deadline 1 Jun, completion 30 May → `100%` (early ≠ bonus)
- Deadline 1 Jun, completion 1 Jun → `100%`
- Deadline 1 Jun, completion 4 Jun → `85%` (3 days × 5 = 15 off)
- Deadline 1 Jun, completion 21 Jun → `0%` (20 days × 5 = 100 off, floored)
- Deadline 1 Jun, no completion → `Pending`

The `5` penalty per day is a project constant: `TIMELINE_PENALTY_PER_DAY = 5`.
Define it once in `lib/domain/score-calculator.ts`.

### 2.4 Zero-based (binary)

Stored target shape: `{ tolerance: 0 }` (always 0 for the brief, but kept
generic in case of "≤ 2 safety incidents" in future).
Stored actual shape: `{ count: number }`.

```
if count <= tolerance:
  score = 100
else:
  score = 0
```

- Target 0, actual 0 → `100%`
- Target 0, actual 1 → `0%`
- Target 0, actual -1 → `0%` (negative treated as non-zero, fails)

## 3. Approval state machine

Goal lifecycle states: `draft → submitted → approved` (terminal until unlock)
                       `draft → submitted → rejected → draft` (returned for rework)

Transitions:

| From      | To         | Who         | Condition                          |
|-----------|------------|-------------|-------------------------------------|
| draft     | submitted  | owner       | sheet validates (100%, ≤8, etc.)   |
| submitted | approved   | owner's mgr | manager clicks Approve              |
| submitted | rejected   | owner's mgr | manager clicks Return for Rework    |
| rejected  | draft      | owner       | owner re-opens for editing          |
| approved  | draft      | admin       | admin unlock (logged to audit)      |

Locking: when a goal transitions to `approved`, `locked_at` is set. While
`locked_at IS NOT NULL`, no field on the goal can be modified except via the
admin unlock path. This is enforced by:
- RLS UPDATE policy (no update if locked, except by admin)
- Domain function `assertEditable(goal, actor)` called by API handlers

Both layers must enforce it. Defense in depth.

## 4. Shared goals — data ownership

A shared goal exists as one row in `goals` with `is_shared_template = true`.
Recipients are rows in `shared_goal_recipients`.

### What's shared (read-only for recipients)
- Title
- Description
- Thrust area
- UoM type
- Target value

### What's per-recipient (isolated)
- `recipient_weightage` — recipient's contribution to their own 100%
- `status` — each recipient's lock state (their manager approves them
  independently as part of the recipient's own goal sheet)
- `locked_at`
- Check-in actuals — `(goal_id, recipient_id, quarter)` row in `checkins`

### Editing rules
- Template owner can edit title/description/thrust area while their own copy
  is still in `draft`. Edits propagate to all recipients automatically (it's
  one row).
- Template owner cannot edit after their copy is `approved` (locked).
- A recipient can edit *only* their `recipient_weightage`, and only while
  their copy is in `draft`.
- An admin can unlock any party's copy independently.

### Validation interaction
When a recipient's sheet is validated, their goals consist of:
- Their own non-shared goals (rows where `owner_id = them` and
  `is_shared_template = false`)
- Their `shared_goal_recipients` rows, where the weightage is
  `recipient_weightage`

These together must sum to 100% with each ≥ 10%, and total ≤ 8.

## 5. Check-in windows

A check-in is allowed only when the relevant window is open.

- **Phase 1 (goal setting)**: opens on `cycle.phase1_open`, closes when the
  employee submits and the manager approves. No fixed end date.
- **Q1**: opens on `cycle.q1_open`, closes at `cycle.q2_open`.
- **Q2**: opens on `cycle.q2_open`, closes at `cycle.q3_open`.
- **Q3**: opens on `cycle.q3_open`, closes at `cycle.q4_open`.
- **Q4 / Annual**: opens on `cycle.q4_open`, closes at end of cycle year.

Window-open logic lives in `lib/domain/window-enforcement.ts`:
`isCheckinWindowOpen(cycle, quarter, now: Date) → boolean`.

For demo purposes, the admin can override the current date via a "simulate
date" feature. This is a `localStorage` value read by the window function on
the client and a request header server-side. Document this clearly — judges
will ask.

## 6. Audit trail

Every change to `goals`, `shared_goal_recipients`, and `checkins` produces a
row in `audit_log`. Captured fields:

- `entity`: table name
- `entity_id`: primary key of the row
- `actor_id`: `auth.uid()` from the JWT (NULL if no JWT, e.g. server jobs)
- `action`: 'create' | 'update' | 'delete' | 'lock' | 'unlock'
- `before`: row state before, NULL on insert
- `after`: row state after, NULL on delete
- `created_at`: now()

The trigger function `record_audit()` is the only writer to this table.

## 7. SMART co-pilot rules

The co-pilot evaluates a goal draft against five dimensions:

| Dimension   | What it checks |
|-------------|----------------|
| Specific    | Does the title/description name a concrete outcome? |
| Measurable  | Is there a quantifiable target with a clear UoM?    |
| Achievable  | Does the target look reasonable for the timeframe?  |
| Relevant    | Does the goal connect to the chosen thrust area?    |
| Time-bound  | For Timeline UoM: is a deadline set?                |

Output schema (Zod-enforced):

```ts
{
  smart_score: number,           // 0-100
  dimensions: {
    specific:   { score: 0-20, comment: string },
    measurable: { score: 0-20, comment: string },
    achievable: { score: 0-20, comment: string },
    relevant:   { score: 0-20, comment: string },
    time_bound: { score: 0-20, comment: string }
  },
  rewrite_suggestion: string | null,  // null if the goal scores 80+
  weightage_sanity: 'appropriate' | 'high' | 'low'
}
```

- The endpoint times out at **2000ms**. AbortController in `lib/copilot/index.ts`.
- On timeout, parse error, API error, or `COPILOT_ENABLED=false`, the function
  returns `null` and the UI skips the panel.
- The prompt is in `lib/copilot/prompt.ts` as a single exported constant. Do
  not assemble prompts ad hoc anywhere else.
- The model is `claude-haiku-4-5-20251001`. Max tokens 600.

## 8. Escalation rules

Three rules. Defined in `lib/domain/escalation.ts` as one function that takes
the current date and returns a list of escalation events.

### Rule 1: Employee hasn't submitted
- Trigger: `cycle.phase1_open + 14 days` has passed AND employee has no goals
  in `submitted` or `approved` state for this cycle
- Action: log to `audit_log` with entity='escalation', after notification to
  employee, manager, and HR

### Rule 2: Manager hasn't approved
- Trigger: any goal in `submitted` state for more than 7 days
- Action: log to `audit_log` with entity='escalation'

### Rule 3: Quarterly check-in missed
- Trigger: a quarter's window has been open for 14 days AND the employee has
  no check-in row for that quarter
- Action: log to `audit_log` with entity='escalation'

The day thresholds are constants in `lib/domain/escalation.ts`:
- `ESCALATION_SUBMISSION_DAYS = 14`
- `ESCALATION_APPROVAL_DAYS = 7`
- `ESCALATION_CHECKIN_DAYS = 14`

The admin "Run escalation check" button calls
`POST /api/admin/escalations/run`, which calls the pure function with `now()`
and writes the resulting events to `audit_log`. The admin dashboard reads them
back from there.

## 9. Email triggers

| Event                       | Recipient       | Trigger location                  |
|-----------------------------|-----------------|-----------------------------------|
| Goal sheet submitted        | Owner's manager | `pages/api/goals/submit.ts`       |
| Goal sheet approved         | Owner           | `pages/api/goals/approve.ts`      |
| Goal sheet returned         | Owner           | `pages/api/goals/approve.ts`      |

Emails are sent via Resend. The send is fire-and-forget — if Resend fails, the
API call still succeeds. Email failures log to console but do not block.

## 10. Things that look like rules but aren't

If you find yourself adding behaviour not described above, it's out of scope.
Examples that have come up before and were rejected:

- "Should we email the employee when they submit, as a receipt?" — No. Only
  the three events listed in §9.
- "Should the manager get a daily digest?" — No. Per-event only.
- "Should we show pending approvals as a count badge in the navbar?" — No.
  Out of scope.
- "Should we let admins bulk-unlock?" — No. One at a time.
- "Should the score show as a colour-coded ring instead of a number?" — No.
  Number plus a chip. Don't redesign.
