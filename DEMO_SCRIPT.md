# DEMO_SCRIPT.md — The 6-minute demo, locked

This is the demo. It is rehearsed verbatim. No improvisation during the core
flow. Improvisation is for Q&A only.

## Pre-demo setup (do this 15 minutes before going on stage)

1. Run the panic-reset script: `npm run demo:reset`. This populates a known
   state: cycle FY26 active, 6 employees, 2 managers, 1 admin, 3 deliberately
   bad goals pre-loaded as drafts for emp.a1.
2. Open three browser windows side by side:
   - Window 1: logged in as `emp.a1@aligniq.test` on the "My Goals" page
   - Window 2: logged in as `manager.a@aligniq.test` on the "Team Approvals" page
   - Window 3: logged in as `admin@aligniq.test` on the Admin Dashboard
3. Open a fourth window with the Resend inbox or a Mailtrap inbox showing the
   manager's email view, pre-cleared.
4. Open dev tools in Window 1, Network tab filtered to `copilot/score`.
5. Verify wifi works. Have phone hotspot as backup.
6. Take a sip of water. Breathe.

## The script

### [0:00 – 0:30] Open with the problem, not the product

> "Organisations lose alignment when goal-setting is fragmented across
> spreadsheets and email. Managers can't see progress, employees write vague
> goals, and HR pieces it together at appraisal. We built AlignIQ, a portal
> that handles the full goal lifecycle — creation, approval, quarterly
> check-ins — with one specific intervention: catching vague goals at the
> point of entry, before they pollute the entire performance cycle."

No clicks yet. Just the problem framing. The judges have heard 14 demos today;
the first 30 seconds are about waking them up.

### [0:30 – 1:30] Employee creates goals — the SMART co-pilot moment

Switch to Window 1.

> "I'm logged in as Anita, an employee. I've drafted three goals for this
> cycle. The first two are well-written. Watch what happens when I review
> this third one."

Click the third goal: title reads *"Make the website better soon."*

Click "Review before submitting."

Pause for the co-pilot response (will arrive in <2s).

> "The co-pilot flagged this as 32 out of 100. Notice it didn't just say it's
> bad. It identified that 'Measurable' is missing — there's no target — and
> 'Relevant' is weak because the goal doesn't connect to the chosen thrust
> area. Here's the rewrite suggestion."

Briefly flip to the dev tools Network tab.

> "That's a live call to Claude Haiku. Two-second hard timeout. If it ever
> fails, submission proceeds without the score. The AI is advisory, never
> gating."

Click "Use suggestion." The title updates to a SMART version.

Now show the weightage validator. The total reads 95%.

> "I try to submit. The validator blocks me — total weightage is 95%, not 100%."

Adjust one goal to fix the total. Submit.

> "Submitted. An email just went to my manager."

### [1:30 – 2:30] Manager approves

Switch to Window 4 briefly. Show the email arrived.

Switch to Window 2.

> "I'm logged in as Anita's manager. I see her submitted sheet. I can edit any
> target inline before approving."

Click into one goal, change the target slightly, click out.

> "And approve."

Click Approve. Show the sheet locking — the UI changes state visibly.

> "Locked. No further edits without admin intervention. And the audit trail
> has already captured the target I just changed."

### [2:30 – 4:00] Quarterly check-ins — show all four UoM types working

Switch to Window 3 (admin). Click "Simulate date: July 15."

> "We can advance the system clock to demonstrate the quarterly windows.
> Q1 is now open."

Switch back to Window 1 (employee). Open the check-in page.

> "I have four goals across four different UoM types. Each computes
> differently."

Type actuals into each goal one by one. **As you type, the formula strip
below each field updates live.**

- Numeric Min (sales): target 50, type 42 → strip shows `Score: 84.0% (42 ÷ 50)`
- Numeric Max (TAT): target 24, type 19 → strip shows `Score: 126.3% (24 ÷ 19, capped at 150%)`
- Timeline: deadline 1 June, type 4 June → strip shows `3 days late · Score: 85%`
- Zero-based (incidents): target 0, type 0 → strip shows `Score: 100% (Achieved)`

> "The formula is visible at the point of entry. Judges can read exactly what
> the system is computing. The math lives in a pure-function module with unit
> tests for every edge case — divide-by-zero, dates before deadlines, negative
> values."

### [4:00 – 4:30] Shared goals — the data isolation point

Stay in Window 1.

> "One goal on Anita's sheet is a shared department-wide KPI. Her manager
> pushed it to three employees."

Show the shared goal card, which has a small "shared" indicator.

> "Anita sets her own weightage on it — counted into her own 100%. She logs
> her own actuals. Her teammate's progress doesn't contaminate hers. We treat
> the parent goal as a library reference, but individual targets and
> performance metrics are isolated per employee."

This sentence is verbatim. Do not paraphrase.

### [4:30 – 5:00] Audit trail and admin unlock

Switch to Window 3.

> "Every change after lock is captured. Here's the audit log."

Open the audit viewer. Show the diff of the manager's pre-approval edit.

> "Captured: who, what, before, after, when. Implemented at the database
> trigger layer, so application code cannot bypass it."

Click "Unlock goal" on a locked goal.

> "Admin unlock is itself audited."

Show the new audit row.

### [5:00 – 5:30] Escalation engine

Stay in Window 3.

> "We have a rule-based escalation engine. Three rules: submission not done,
> approval not done, check-in not done."

Click "Run escalation check now."

> "Triggered manually for demo. In production this runs nightly via a
> scheduled function. The rules engine is a pure function — testable, no
> side effects, no surprises."

Show the resulting list of escalations.

### [5:30 – 6:00] Close

> "CSV export here." (Click, show the file downloads.)
>
> "Built on Next.js, Supabase Postgres with row-level security, and Claude
> Haiku for the co-pilot. Total infrastructure cost: zero on free tiers, plus
> roughly one-tenth of a cent per employee per cycle for the AI. Every Phase 1
> and Phase 2 requirement from the BRD is implemented. The audit trail, role
> isolation, and lock enforcement all run at the database layer — not the
> application — so they cannot be bypassed."
>
> "Thanks. Happy to take questions."

## Q&A preparation — answers to expected questions

### "Why is AI necessary here?"

> "Organisations fail alignment because goals are written ambiguously. Vague
> goals can't be measured, which means appraisals become subjective. Our
> co-pilot improves measurability and specificity at the point of entry,
> reducing downstream appraisal ambiguity. We deliberately scoped the AI to
> one moment in the workflow — not a chatbot, not analytics, not auto-generation.
> One job: catch vague goals before they enter the system."

### "What happens if Claude is down?"

> "Submission proceeds. The co-pilot has a two-second hard timeout. On any
> failure — timeout, parse error, API down — the side panel doesn't render
> and the submit button works normally. The AI cannot block a deterministic
> business process."

### "How do you handle shared goal weightage?"

> "The template owns the definition — title, target, UoM. Each recipient has
> their own row with their own weightage and their own check-in actuals.
> Recipient A's weightage counts into recipient A's 100%. Recipient B's
> actuals don't contaminate recipient A. The schema enforces this with a
> unique constraint on (goal_id, recipient_id, quarter) for check-ins."

### "What about scale?"

> "The portal is built on Supabase Postgres, which scales horizontally. The
> co-pilot is a single API call per goal submission — roughly eight calls per
> employee per year. For a thousand employees, that's eight thousand calls
> annually, or about eight dollars total at current Haiku pricing."

### "Is the audit trail tamper-proof?"

> "The audit log is written by a Postgres trigger function. Application code
> has no direct INSERT permission on `audit_log` — RLS forbids it. The only
> path that writes to it is the trigger fired by changes to the audited
> tables. To tamper with it, you'd need direct database access, which is a
> different security problem."

### "What if a judge asks something you don't know?"

> "That's a good question. We didn't implement that in this build — it would
> be a natural next addition." Don't bluff. Don't claim things that aren't
> there. The judges have heard 14 demos; they know.

## What to do if something breaks during demo

| Failure                         | Response                                                          |
|---------------------------------|-------------------------------------------------------------------|
| Page won't load                 | "Let me show you that flow on the second window" — switch.        |
| Co-pilot doesn't respond        | "The timeout just fired — see, submission still works." Move on.  |
| You misclick                    | Don't acknowledge. Navigate to the right place naturally.         |
| Wifi drops                      | Phone hotspot. You have it ready.                                 |
| Vercel deployment is down       | Have a screen recording of the full demo as backup. Show that.    |
| You forget your line            | Pause. Look at the screen. Describe what's there. Move forward.   |

## Rehearsal schedule

- Hour 44: solo run-through by primary speaker. Time it. Aim under 7 minutes.
- Hour 45: solo run again. Aim 6:30.
- Hour 46: full team run-through. Backup speaker watches and notes.
- Hour 47: run with a stranger (anyone outside the team) as fake judge. They
  ask three questions at the end. You answer.
- Hour 47:30: one final timed solo run. Aim 6:00 sharp.

If you can't get under 7 minutes by rehearsal #3, the demo is too long. Cut.

## Primary speaker / backup speaker

Decided before hour 36. Document here:

- Primary: ___________
- Backup: ___________

Backup runs the screens (clicks, window switches) so primary can focus on
narration. Backup is silent during the core demo unless primary explicitly
hands off.
