# AI Workflow Rules

## Approach

{{Describe the overall development approach — e.g. Build
this project incrementally using a spec-driven workflow.
The six context files define what to build, how to build it, and
the current state of progress. Always implement against
these specs — do not infer or invent behavior from scratch.}}

## Scoping Rules

- Work on one feature unit at a time
- Prefer small, verifiable increments over large
  speculative changes
- Do not combine unrelated system boundaries (see
  `architecture.md`) in a single implementation step

## When to Split Work

Split an implementation step if it combines:

- {{Concern one — e.g. UI changes and background task changes}}
- {{Concern two — e.g. Multiple unrelated API routes}}
- {{Concern three — e.g. A schema migration bundled with the
  feature that depends on it}}

If a change cannot be verified end to end quickly, the scope is too
broad — split it. If the real blocker is that the behavior itself isn't
defined, that's not a scoping problem — see "Handling Missing
Requirements" below instead of splitting around it.

## Handling Missing Requirements

- Do not invent product behavior not defined in the
  context files
- If a requirement is ambiguous, resolve it in the
  relevant context file before implementing
- If a requirement is missing, add it as an open question
  in `progress-tracker.md` before continuing
- If it can't be resolved from the context files alone, escalate to
  the decision owner named in `overview.md`'s Stakeholders section —
  see also "When to Stop and Ask" in `AGENTS.md`

## Protected Files

Do not modify the following unless explicitly instructed:

- {{e.g. components/ui/* — generated UI library components}}
- {{e.g. Any third-party library internals}}

## Keeping Docs in Sync

Update the relevant context file whenever implementation
changes:

- System architecture or boundaries
- Storage model decisions
- Code conventions or standards
- Feature scope

This is the canonical version of this rule — `AGENTS.md` points here
rather than repeating the list.

## Before Moving to the Next Unit

Don't start the next unit until all four are true. If one isn't, fix it
or revert — do not carry a failing unit forward into the next one.

1. The current unit works end to end within its defined scope
2. No invariant defined in `architecture.md` was violated
3. `progress-tracker.md` reflects the completed work — the claim has
   moved from "In Progress" to "Completed," not just been cleared
4. Every command in `AGENTS.md`'s Commands table passes — lint,
   typecheck, tests, and build, not just one of them
