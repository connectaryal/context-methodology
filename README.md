# Context Methodology

A six-file context rule for briefing an AI coding agent before it writes a
single line of code. Instead of a prompt that gets re-explained every
session, the spec lives in six files under `context/` — the agent (Claude
Code, Cursor, Codex, or otherwise) reads them in order before implementing
anything or making an architectural decision, and updates them as the
build progresses. It forces you to step back, design the system, and think
like a senior engineer before an agent writes a single line — so it stops
guessing and starts executing your vision cleanly.

## How it works

1. The agent's entry point is [`AGENTS.md`](AGENTS.md) — [`CLAUDE.md`](CLAUDE.md)
   and other tool-specific files just point to it, so there is one place
   to update the rules.
2. `AGENTS.md` tells the agent to read six files, in order, before doing
   anything else:

   | # | File                           | Defines                                         |
   | - | ------------------------------- | ------------------------------------------------ |
   | 1 | `context/overview.md`         | What you're building, for whom, and why           |
   | 2 | `context/architecture.md`     | Stack, boundaries, auth, integrations, deployment, invariants |
   | 3 | `context/ui-context.md`       | Design tokens, component states, layout, accessibility |
   | 4 | `context/code-standards.md`   | Folder structure, naming, and lint/style conventions |
   | 5 | `context/ai-workflow-rules.md`| How work gets scoped, split, and delivered        |
   | 6 | `context/progress-tracker.md` | Current phase, active claims, open questions      |

3. The agent implements against these specs only — it doesn't infer or
   invent behavior, structure, or style that isn't written down.
4. `progress-tracker.md` gets updated after every meaningful change, and
   its "In Progress" table doubles as a claim system so two agents (or an
   agent and a human) don't collide on the same feature.

## Using this template

This repo ships with the six files as templates — every `{{double-curly}}`
placeholder is a required field. To use it on a new project:

1. Copy `context/`, `AGENTS.md`, and `CLAUDE.md` into your project
2. Fill in every `{{placeholder}}`, starting with `overview.md` and
   `architecture.md` — the other files depend on decisions made there
3. Point your agent at `AGENTS.md` (or your tool's equivalent) and start
   building
