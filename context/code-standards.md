# Code Standards

## General

- Follow the Airbnb JavaScript/TypeScript Style Guide as the project
  baseline, enforced via ESLint (`eslint-config-airbnb`, or
  `eslint-config-airbnb-typescript` for TypeScript projects)
- Follow the official style guide and recommended lint rules for the
  framework chosen in `architecture.md` on top of Airbnb — e.g.
  `eslint-config-next` for Next.js, the official Vue Style Guide +
  `eslint-plugin-vue` for Vue, or the official Angular Style Guide +
  `angular-eslint` for Angular
- Keep modules small and single-purpose
- Fix root causes, do not layer workarounds
- Do not mix unrelated concerns in one component or route

## Comments

- Write a comment only when the code can't explain itself — a
  non-obvious constraint, a workaround for a specific bug, or a subtle
  invariant a future reader would otherwise miss
- Do not describe what the code does — a well-named function or
  variable already says that; comments explain why, not what
- Keep them to one line; a comment that needs a paragraph is a sign the
  code needs a better name or a simpler shape instead

## Project Structure

Pick a folder strategy deliberately — don't let it emerge by accident as
files pile up.

| Strategy                                           | Structure                                                         | Best when                                                                    |
| -------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Feature-based** (vertical slice)                 | `features/{{feature}}/{components,hooks,api,types}`               | Most products — features grow independently, teams can own a slice           |
| **Layer-based** (horizontal/technical)             | `components/`, `services/`, `hooks/`, `types/` at the root        | Small apps, or a team that thinks in technical layers first                  |
| **Domain-driven** (bounded contexts)               | `domains/{{domain}}/{application,domain,infrastructure}`          | Large systems with distinct business domains and complex rules               |
| **Framework convention** (e.g. Next.js App Router) | Routing dictates top-level structure; features nest inside `app/` | The framework's own file-system routing is opinionated enough to just follow |

**Chosen strategy:** {{Name the strategy and why — e.g. Feature-based,
because features in this product rarely share logic}}

{{Replace with the project's actual top-level tree once the strategy
above is chosen. Keep this in sync with reality — a stale tree is worse
than no tree.}}

```
{{project-root}}/
├── {{app or src}}/
│   ├── {{features or components}}/
│   │   └── {{feature-name}}/
│   │       ├── {{components}}/
│   │       ├── {{hooks}}/
│   │       ├── {{api or actions}}/
│   │       └── {{types}}/
│   ├── {{shared or lib}}/
│   └── {{config}}/
├── {{tests}}/
├── {{public or static assets}}/
└── {{root config files — package.json, tsconfig.json, etc.}}
```

## Naming Conventions

| What                    | Convention                              | Example                          |
| ----------------------- | --------------------------------------- | -------------------------------- |
| Component files         | {{e.g. PascalCase}}                     | `{{UserCard.tsx}}`               |
| Non-component files     | {{e.g. kebab-case}}                     | `{{use-auth.ts}}`                |
| Folders                 | {{e.g. kebab-case}}                     | `{{user-settings/}}`             |
| React components        | {{e.g. PascalCase, named export}}       | `{{export function UserCard()}}` |
| Variables / functions   | {{e.g. camelCase}}                      | `{{getUserById}}`                |
| Types / interfaces      | {{e.g. PascalCase, no "I" prefix}}      | `{{User, CreateUserInput}}`      |
| Constants               | {{e.g. UPPER_SNAKE_CASE}}               | `{{MAX_RETRY_COUNT}}`            |
| API routes              | {{e.g. plural, kebab-case resources}}   | `{{/api/users/:id}}`             |
| Database tables/columns | {{e.g. snake_case, plural table names}} | `{{user_accounts.created_at}}`   |
| Environment variables   | {{e.g. UPPER_SNAKE_CASE, prefixed}}     | `{{NEXT_PUBLIC_API_URL}}`        |

Branch naming and commit conventions live in `AGENTS.md`, not here.

## TypeScript

- Strict mode is required throughout the project
- Avoid `any` — use explicit interfaces or narrowly scoped types
- Parse unknown external input into a typed shape at the boundary
  (e.g. with a schema validator) — never silence the compiler with a
  type assertion (`as`) on data you don't control

## {{Framework — e.g. Next.js}}

- {{Convention — e.g. Default to server components}}
- {{Convention — e.g. Add "use client" only when browser
  interactivity requires it}}
- {{Convention — e.g. Colocate data fetching with the component that
  needs it}}

## Styling

- Use the CSS custom property tokens defined in `ui-context.md` — no
  hardcoded hex values
- Follow the border radius scale defined in `ui-context.md`

## API Routes

Follow the contract shape defined in `architecture.md`'s API Contract
section (response envelope, error format, pagination) — the rules below
are about enforcing it, not redefining it.

- Validate and parse request input before any logic runs
- Enforce auth and ownership before any mutation
- Return consistent, predictable response shapes

## Data and Storage

- Follow the storage model defined in `architecture.md` — don't give
  data a new home without updating it there first
- Access storage through a single data-access layer ({{e.g. an ORM or
  repository module}}) — no raw queries scattered through feature code
- {{Rule — e.g. Encrypt PII at rest}}

## Error Handling

- Do not swallow errors silently — an empty `catch` block is a bug, not
  a fix; log or rethrow
- Fail fast on an unexpected or invalid state instead of continuing
  with partial data
- Errors returned from an API route follow the format defined in
  `architecture.md`'s API Contract section

## Testing

- {{Test file naming/location — e.g. co-located as
  `Component.test.tsx` next to `Component.tsx`, or mirrored under a
  top-level `tests/` directory}}
- {{Coverage expectation — e.g. new logic ships with a test; 100%
  coverage is not a goal in itself}}
- Use the testing tools recorded in `architecture.md`'s Packages &
  Dependencies table — don't introduce a second framework for the same
  layer (e.g. two competing unit-test runners)
