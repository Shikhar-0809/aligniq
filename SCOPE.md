# SCOPE.md — What's in, what's out

This file is the single source of truth for project scope. If something is not
listed under "In Scope," it does not exist. Do not add to it without an explicit
decision recorded at the bottom of this file.

## In scope — must ship

### Authentication & roles
- Magic-link login via Supabase Auth
- Three roles: Employee, Manager (L1), Admin
- Manager-employee reporting line stored on the `users` table
- Role-aware navigation and page access

### Goal creation (Phase 1)
- Goal sheet creation by employees
- Fields: Thrust Area, Title, Description, UoM type, Target, Weightage
- UoM types: Numeric (min/max), Percentage (min/max), Timeline, Zero-based
- Validation: total weightage equals 100%, min 10% per goal, max 8 goals
- Draft and Submitted states
- Submission triggers SMART co-pilot review (advisory only)

### Approval workflow
- Manager sees their team's submitted goal sheets
- Manager can edit target/weightage inline before approval
- Manager can approve or return for rework
- On approval, all goals on the sheet lock (immutable without admin unlock)

### Shared goals
- Admin or manager can create a shared goal template
- Template definition (title, description, thrust area, UoM, target) is owned
  by the template — read-only for recipients
- Each recipient sets their own weightage (validated into their own 100%)
- Each recipient logs their own actuals at check-in
- See DOMAIN_RULES.md §4 for the exact data model

### Quarterly check-ins (Phase 2)
- Q1 (July), Q2 (October), Q3 (January), Q4/Annual (March/April) windows
- Window enforcement: actuals can only be entered when the window is open
- Employee enters Actual Achievement and Status (Not Started/On Track/Completed)
- Manager check-in: views planned vs actual, adds a structured comment
- Auto-computed score per UoM type, displayed inline (never affects rating)

### Audit trail
- All changes to goals, check-ins, and approvals are logged
- Implemented via Postgres triggers on every mutable table
- Captures: entity, entity_id, actor_id, before-state, after-state, timestamp
- Visible to Admin in an audit log viewer with filtering

### Admin capabilities
- Configure the cycle (set quarterly window dates)
- Manage org hierarchy (CRUD on users and reporting lines)
- Unlock a locked goal sheet for an employee (logs to audit trail)
- View completion dashboard (one stat tile, see ARCHITECTURE.md)
- Run escalation check (button, not cron)
- CSV export of Planned vs Actual for all employees

### SMART Goal Co-pilot
- Triggered when employee clicks "Review before submitting"
- Calls Claude Haiku with a tightly-scoped prompt
- Returns structured JSON: SMART score, dimension flags, rewrite suggestion
- Hard 2-second timeout; on timeout or error, silently skips
- Never blocks submission
- SMART score badge displayed on goal cards across all views
- Goal Quality stat tile on admin dashboard

### Email notifications (only these events)
- Goal submitted → email to manager
- Goal approved → email to employee
- Goal returned for rework → email to employee
- Sent via Resend. No other notifications.

### Escalation engine
- Pure-function rules engine in `lib/domain/escalation.ts`
- Three rules:
  1. Employee hasn't submitted N days after cycle open
  2. Manager hasn't approved N days after submission
  3. Quarterly check-in not done in the active window
- Triggered by admin "Run escalation check" button (not cron)
- Results written to `audit_log` with `entity='escalation'`
- Displayed in a list on the admin dashboard

## Out of scope — do not build

- Microsoft Entra ID / Azure AD SSO
- Microsoft Teams integration (adaptive cards, deep links, bot)
- Real-time subscriptions / live dashboards
- Analytics: heatmaps, QoQ trend charts, manager effectiveness comparisons,
  goal distribution charts. **One stat tile is the entire analytics surface.**
- Mobile app, mobile-optimised view (desktop demo only)
- Multi-tenancy
- Internationalisation
- A chatbot, conversational AI, or any AI surface beyond the co-pilot
- AI for thrust area suggestion, goal categorisation, or anything else
- Public API
- File uploads / attachments on goals
- Custom rating engines (we score, we don't rate — per BRD)
- Performance reviews, appraisal workflows
- Notifications inside the app (in-app notification bell)
- Push notifications, SMS
- Dark mode
- User profile pages, avatars
- Search across goals (filtering on dashboards is sufficient)
- Bulk operations (bulk approve, bulk unlock, etc.)
- Versioning of goals (the audit log is the version history)
- Comments/discussion threads (single comment per check-in is enough)
- Tags or labels on goals beyond Thrust Area

## Deferred — only if hour 28 arrives with everything else done

Listed in priority order. Do not start any of these before hour 28. Do not
start one if the previous one is not complete.

1. Entra ID SSO as a replacement for magic link (high risk, high reward)
2. A second analytics tile: "Avg goal quality score across the org"
3. Cleaner shared-goal management UI for admins

## Scope changes log

Record any scope change here with a one-line justification and timestamp. If
this section is empty, scope has not changed. Both team members must agree
before adding an entry.

<!-- format: YYYY-MM-DD HH:MM — change — reason -->
