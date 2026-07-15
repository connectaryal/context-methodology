# Agent Instructions

This project uses the **six-file context rule**: six files under `context/`
are the single source of truth for what to build, how to build it, and what
state the build is in. Read them in order, in full, before writing code or
making any architectural decision. Do not infer or invent behavior,
structure, or style that isn't defined in these files — if something is
missing, resolve it in the relevant context file first, rather than guessing
past it.

## Read Order

Read these in full, in this order — each file assumes you already know
what came before it.

1. **`context/overview.md`** — product definition. What this builds, who
   it's for, and why it exists: the target audience, goals, core user
   flow, feature set, in/out of scope, and success criteria. Read this
   first because every decision downstream (stack, UI, standards) only
   makes sense in service of what the product is actually for.

2. **`context/architecture.md`** — the backbone of the system: chosen
   stack, package decisions, what each module owns, the storage model,
   the auth and access model, third-party integrations and payments (if
   any), API conventions, background jobs, caching, observability,
   environments, deployment, and the invariants the codebase must never
   violate. Read this before writing any code — it determines where new
   code lives and which patterns are and aren't allowed.

3. **`context/ui-context.md`** — visual language: theme and mode
   support, design tokens (color, spacing, typography, radius,
   elevation, z-index, motion), breakpoints, component library
   conventions, component states, layout patterns, icon rules, and
   accessibility minimums. Read this before touching any UI
   code so new components reuse existing design tokens instead of
   inventing new ones.

4. **`context/code-standards.md`** — implementation rules. Folder
   structure strategy and naming conventions, the lint/style baseline
   (Airbnb plus the framework's official rules), TypeScript conventions,
   framework-specific conventions, API route rules, and data/storage
   rules. This is what "correct code" means in this project, independent
   of whatever feature you're building.

5. **`context/ai-workflow-rules.md`** — how work gets scoped, split, and
   delivered. The development approach, when a step needs to be split
   into smaller units, how to handle missing or ambiguous requirements,
   which files are protected from casual edits, and the checklist to
   clear before moving to the next unit of work.

6. **`context/progress-tracker.md`** — current state. What phase the
   project is in, what's been completed, what's actively claimed (and by
   whom), what's next, and any open questions or architecture decisions
   made along the way. Read this last, right before you start work — it's
   the file most likely to have changed since you last read it.

## Commands

Fill this in as soon as `architecture.md` records a stack — an agent
should never have to guess how to run this project.

| Task              | Command                    |
| ------------------ | ----------------------------- |
| Install deps       | `{{e.g. npm install}}`      |
| Run dev server      | `{{e.g. npm run dev}}`      |
| Build               | `{{e.g. npm run build}}`    |
| Test                | `{{e.g. npm test}}`         |
| Lint / typecheck    | `{{e.g. npm run lint}}`     |

Run lint, typecheck, and the full test suite before considering any unit
of work done — not just the build command, and not just the ones
`ai-workflow-rules.md` happens to mention.

## Rules

- **Update `context/progress-tracker.md` after every meaningful
  implementation change** — completed work, new open questions, and any
  architecture decisions made along the way.
- **Before starting a unit of work, check the claims table in the "In
  Progress" section of `progress-tracker.md`.** If nobody has claimed it,
  add a row before you start, and move it to "Completed" when the unit
  is done. This is what keeps two agents — or an agent and a human —
  from silently colliding on the same feature.
- **If implementation changes the architecture, scope, or standards
  documented in the context files, update the relevant file before
  continuing** — see "Keeping Docs in Sync" in `ai-workflow-rules.md`
  for the full checklist. The context files must never drift out of
  sync with the actual system.
- Treat every `{{double-curly}}` placeholder in the context files as a
  required field. Resolve it with the user before treating a file as
  final — do not implement against a file that still has unresolved
  placeholders in the section you depend on.

## Conflict Resolution

Context files will occasionally pull in different directions as a
project grows. Resolve conflicts in this order instead of silently
picking whichever file you read most recently:

1. **`architecture.md` invariants win outright.** They're rules the
   system must never violate, by definition — no feature request or
   convention in another file overrides one.
2. **`overview.md` scope wins over a feature request that expands it.**
   If a task implies building something out of scope, update
   `overview.md` first and get it confirmed, then build — don't build it
   and document the scope change after the fact.
3. **Anything else that conflicts:** stop and record it as an open
   question in `progress-tracker.md` rather than guessing which file is
   "more right."

## Security

- Never commit secrets, API keys, tokens, or credentials — they belong
  in environment variables or a secrets manager, never in code, config,
  or the context files
- Validate and sanitize all external input at system boundaries (API
  routes, form submissions, file uploads, query params) before it
  reaches business logic or storage — see `code-standards.md`
- Do not disable, weaken, or route around a security control (auth
  middleware, CSP, input validation, a lint security rule) to unblock a
  task — fix the root cause, or stop and ask if that's not possible in
  scope

## Git & Commits

- {{Commit message convention — e.g. Conventional Commits
  (feat/fix/chore/refactor)}}
- {{Branch naming convention — e.g. type/short-description}}
- Run lint, typecheck, and tests before committing — never commit a red
  build
- {{Direct-push vs. PR policy — e.g. Always open a PR; never push
  directly to main}}

## When to Stop and Ask

Stop and ask rather than guess when:

- A requirement is ambiguous or missing from the context files (see
  "Handling Missing Requirements" in `ai-workflow-rules.md`)
- A change would touch a protected file (see "Protected Files" in
  `ai-workflow-rules.md`)
- A change is destructive or hard to reverse — deleting data, dropping a
  table, force-pushing, removing a dependency
- Two context files conflict in a way the "Conflict Resolution" section
  above doesn't already settle

## Tool-Specific Entry Points

`AGENTS.md` (this file) is the canonical instruction set. Tool-specific
entry points — `CLAUDE.md`, `.cursorrules`, `.windsurfrules`, and similar —
should point here rather than duplicate these rules, so there is exactly
one place to update when the process changes.
