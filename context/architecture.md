# Architecture Context

This is the backbone document — the one every other context file and
every implementation decision has to agree with. Not every section below
applies to every product: delete what doesn't (e.g. remove `Payments` if
there's no billing, remove `Background Jobs` if there's no async work)
rather than leaving it as a placeholder forever. `Stack`, `System
Boundaries`, `Auth and Access Model`, and `Invariants` apply to every
product — don't delete those.

## Framework Decision Guide

Pick the framework based on what `overview.md` says the product actually
needs — don't default to whatever is trending. Resolve this section
first; the stack table below records the outcome, it doesn't make the
decision for you.

| If the product needs...                                               | Choose                         |
| --------------------------------------------------------------------- | ------------------------------ |
| SSR/SSG, SEO, or one codebase for both pages and API routes           | Next.js (React)                |
| A pure client-side SPA behind auth (dashboard, internal tool), no SEO | React + Vite                   |
| A content-heavy marketing/docs site with light interactivity          | Astro                          |
| The team already standardizes on Vue                                  | Nuxt (SSR) or Vue + Vite (SPA) |
| A large enterprise app with an existing Angular/RxJS investment       | Angular                        |
| A native mobile app                                                   | React Native + Expo            |

## Stack

| Layer     | Technology                    | Role     |
| --------- | ----------------------------- | -------- |
| Framework | {{e.g. Next.js + TypeScript}} | {{Role}} |
| UI        | {{e.g. Tailwind + shadcn/ui}} | {{Role}} |
| Auth      | {{e.g. Supabase, NextAuth}}   | {{Role}} |
| Database  | {{e.g. Prisma + PostgreSQL}}  | {{Role}} |
| {{Layer}} | {{Technology}}                | {{Role}} |

Folder/file structure and naming conventions live in `code-standards.md`
— this file covers system-level decisions, not code organization.

## Packages & Dependencies

- **Package manager:** {{e.g. pnpm — why, e.g. workspace support and faster installs}}
- **Repo shape:** {{e.g. Single package}} or {{Monorepo via Turborepo/Nx — list the workspaces}}

| Concern          | Package                  |
| ---------------- | ------------------------ |
| Validation       | {{e.g. zod}}             |
| Data fetching    | {{e.g. TanStack Query}}  |
| Forms            | {{e.g. react-hook-form}} |
| State management | {{e.g. Zustand}}         |
| Testing (unit)   | {{e.g. Vitest}}          |
| Testing (e2e)    | {{e.g. Playwright}}      |

Adding a new dependency requires that it solves a problem hand-rolling
wouldn't solve better, that it's actively maintained, and that its
bundle-size/security footprint has been checked — don't add a library
for something the standard library or an existing dependency already
covers.

## System Boundaries

Ownership and responsibility — not folder naming or physical layout.
See `code-standards.md`'s Project Structure section for how folders are
actually organized and named.

| Folder/Module | Owns                                             | Must not do                                                    |
| ------------- | ------------------------------------------------ | -------------------------------------------------------------- |
| `{{folder}}`  | {{What this folder owns and is responsible for}} | {{What it must never do — e.g. talk to the database directly}} |
| `{{folder}}`  | {{What this folder owns and is responsible for}} | {{...}}                                                        |
| `{{folder}}`  | {{What this folder owns and is responsible for}} | {{...}}                                                        |
| `{{folder}}`  | {{What this folder owns and is responsible for}} | {{...}}                                                        |

```mermaid
flowchart LR
    Client[Client / UI] --> API[API Layer]
    API --> Auth[Auth]
    API --> Domain[Domain / Business Logic]
    Domain --> DB[(Database)]
    Domain --> Storage[(Blob / File Storage)]
    Domain --> ThirdParty[Third-Party Services]
```

Replace the nodes above with this product's actual boundaries once
they're decided — the diagram should describe the real system, not a
generic one.

## Storage Model

- **{{Storage type e.g. Database}}**: {{What lives here —
  e.g. metadata, ownership, relationships}}
- **{{Storage type e.g. Blob/File Storage}}**: {{What lives
  here — e.g. generated files, media, large artifacts}}

## Auth and Access Model

- **Authentication method:** {{How users prove identity — e.g. email +
  password via NextAuth, OAuth (Google/GitHub), or a magic link}}
- **Session strategy:** {{e.g. JWT in an httpOnly cookie, 7-day expiry,
  refreshed on activity}}
- **Authorization model:** {{e.g. Role-based (owner/admin/member) or
  ownership-based (every resource has exactly one owner)}}

| Role            | Can do                                       | Cannot do                                   |
| --------------- | -------------------------------------------- | ------------------------------------------- |
| {{e.g. Owner}}  | {{e.g. Everything within their own project}} | {{e.g. Access other users' projects}}       |
| {{e.g. Member}} | {{e.g. Read and edit shared resources}}      | {{e.g. Delete the project, manage billing}} |

- **Multi-tenancy:** {{e.g. Single-tenant per user account — no
  cross-account data sharing}} or {{Multi-tenant, with a `workspace_id`
  scoping every query}}
- **Where enforcement happens:** {{e.g. Every mutation checks ownership
  server-side before running — never trust a client-supplied role}}

## Third-Party Integrations

| Service         | Purpose                      | Called from              | If it's down                                       |
| --------------- | ---------------------------- | ------------------------ | -------------------------------------------------- |
| {{e.g. Resend}} | {{e.g. Transactional email}} | {{e.g. Server only}}     | {{e.g. Queue and retry — never block the request}} |
| {{e.g. Sentry}} | {{e.g. Error tracking}}      | {{e.g. Client + server}} | {{e.g. Fail silently — never block the user}}      |
| {{Service}}     | {{Purpose}}                  | {{Called from}}          | {{Failure behavior}}                               |

Never call a third-party API with a secret key from client-side code —
server-only, always.

## Payments

{{Delete this section if the product has no billing.}}

- **Provider:** {{e.g. Stripe}}
- **Billing model:** {{e.g. Subscription with monthly/annual tiers}},
  {{usage-based}}, or {{one-time purchase}}
- **Source of truth for entitlements:** {{e.g. The database, kept in
  sync via webhooks — never trust client-side subscription state}}
- **Webhook handling:** {{e.g. `/api/webhooks/stripe` — verifies the
  signature, is idempotent against replayed events}}
- **Test mode:** {{e.g. Test keys in development, live keys only in the
  production environment}}

## API Contract

The external shape of the API — every consumer depends on this, so it's
a system decision, not a style preference. Implementation-level
enforcement (validation, auth checks, response consistency) lives in
`code-standards.md`'s API Routes section instead.

- **Style:** {{e.g. REST}}, {{GraphQL}}, or {{tRPC / RPC-style}}
- **Versioning:** {{e.g. None yet — breaking changes require a new
  route}} or {{URL-versioned, e.g. `/api/v1/`}}
- **Response envelope:** {{e.g. `{ data, error }` — never a bare array
  or object at the top level}}
- **Error format:** {{e.g. `{ error: { code, message } }`, consistent
  across every route}}
- **Pagination:** {{e.g. Cursor-based — `{ items, nextCursor }`}}

## Background Jobs & Async Work

{{Delete this section if the product has no background/async work.}}

- **Queue/scheduler:** {{e.g. Inngest, BullMQ + Redis, or a
  cron-triggered serverless function}}
- **What runs in the background:** {{e.g. Email sending, report
  generation, webhook processing}}
- **Retry policy:** {{e.g. 3 retries with exponential backoff, then
  dead-letter}}
- This is what keeps the invariant below true: request handlers stay
  fast because long-running work never happens inline.

## Caching Strategy

{{Delete or simplify if the product doesn't need caching beyond
framework defaults.}}

- **What's cached:** {{e.g. Read-heavy, rarely-changing data — user
  profile, public listings}}
- **Where:** {{e.g. CDN edge cache for static assets, Redis for
  computed results, framework-level cache for data fetches}}
- **Invalidation:** {{e.g. Tag-based — invalidate on write, not on a
  timer}}

## Observability

- **Logging:** {{e.g. Structured JSON logs to stdout, collected by the
  hosting platform}}
- **Error tracking:** {{e.g. Sentry, alerts the team on new error
  types}}
- **Metrics/analytics:** {{e.g. PostHog for product analytics,
  {{provider}} for infra metrics}}
- **What must never be logged:** passwords, tokens, full payment card
  numbers, or raw request bodies containing PII

## Environments & Configuration

- **Environments:** {{e.g. local, preview (per-PR), staging, production}}
- **Config source:** environment variables only — no config files with
  secrets committed to the repo
- **Secrets management:** {{e.g. the host's env var UI in production,
  `.env.local` (gitignored) in development}}
- **Config validation:** {{e.g. validate all required env vars at boot
  with a schema — fail fast, not at first use}}

## Hosting & Deployment

- **Hosting:** {{e.g. Vercel}}
- **CI/CD:** {{e.g. GitHub Actions runs lint/typecheck/tests on every
  PR; merging to main auto-deploys}}
- **Rollback:** {{e.g. redeploy the previous build from the host's
  dashboard — deploys are immutable}}
- **Database migrations:** {{e.g. run automatically pre-deploy via
  {{tool}}, and stay backward-compatible with the previous release}}

## Invariants

1. {{Rule the codebase must never violate — e.g. Request
   handlers do not run long-lived background work}}
2. {{Invariant two}}
3. {{Invariant three}}
4. {{Invariant four}}
