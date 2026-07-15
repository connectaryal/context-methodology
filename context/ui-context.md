# UI Context

## Theme

{{Describe the overall visual language — e.g. Dark only.
No light mode. The design language is a dark technical
workspace — near-black backgrounds, layered surfaces,
and vivid accent colors for interactive elements.}}

**Mode support:** {{e.g. Dark only}}, {{Light only}}, or {{Both, via
`prefers-color-scheme` with a manual toggle stored in localStorage}}.
If both, every token in `Colors` below needs a value for each mode —
delete the unused column if this product only ships one.

## Colors

{{Define your color tokens as CSS custom properties. All components
must use these tokens — no hardcoded hex values.}}

| Role            | CSS Variable       | Light       | Dark        |
| ---------------- | ------------------- | ----------- | ----------- |
| Page background  | `--bg-base`         | `{{#hex}}` | `{{#hex}}` |
| Surface          | `--bg-surface`      | `{{#hex}}` | `{{#hex}}` |
| Primary text     | `--text-primary`    | `{{#hex}}` | `{{#hex}}` |
| Muted text       | `--text-muted`      | `{{#hex}}` | `{{#hex}}` |
| Primary accent   | `--accent-primary`  | `{{#hex}}` | `{{#hex}}` |
| Border           | `--border-default`  | `{{#hex}}` | `{{#hex}}` |
| Error            | `--state-error`     | `{{#hex}}` | `{{#hex}}` |
| Success          | `--state-success`   | `{{#hex}}` | `{{#hex}}` |

Single-mode product? Delete whichever column doesn't apply. Whatever
values you pick, every text/background pairing must meet WCAG AA
contrast (4.5:1 for normal text, 3:1 for large text) — check this when
choosing the values, not after shipping.

## Spacing Scale

{{Define the base unit and scale — e.g. 4px base; use Tailwind's
default scale (1 = 4px, 2 = 8px, 4 = 16px, ...) rather than inventing a
custom one.}}

- Use scale tokens for all padding, margin, and gap — no arbitrary
  one-off values (e.g. `p-[13px]`) outside the scale
- {{Any product-specific step added to the default scale, and why}}

## Typography

| Role      | Font                | Variable      |
| --------- | -------------------- | ------------- |
| UI text   | {{e.g. Geist Sans}} | `--font-sans` |
| Code/mono | {{e.g. Geist Mono}} | `--font-mono` |

| Style     | Size          | Weight        | Line Height   | Use                     |
| ---------- | --------------- | --------------- | --------------- | --------------------------- |
| Heading 1 | {{e.g. 32px}} | {{e.g. 600}}  | {{e.g. 1.2}}  | {{e.g. Page titles}}       |
| Heading 2 | {{e.g. 24px}} | {{e.g. 600}}  | {{e.g. 1.3}}  | {{e.g. Section headers}}   |
| Body      | {{e.g. 16px}} | {{e.g. 400}}  | {{e.g. 1.5}}  | {{e.g. Default text}}      |
| Small     | {{e.g. 14px}} | {{e.g. 400}}  | {{e.g. 1.4}}  | {{e.g. Captions, metadata}}|

## Border Radius

| Context           | Class                |
| ------------------ | --------------------- |
| Inline / small UI  | `rounded-{{size}}`   |
| Cards / panels     | `rounded-{{size}}`   |
| Modals / overlays  | `rounded-{{size}}`   |

## Elevation & Shadows

{{Delete this section if the design language uses borders or flat
surfaces instead of shadows to show depth.}}

| Level   | Class / Token       | Use                            |
| -------- | --------------------- | ----------------------------------- |
| 1       | {{e.g. shadow-sm}}   | {{e.g. Cards at rest}}             |
| 2       | {{e.g. shadow-md}}   | {{e.g. Dropdowns, popovers}}       |
| 3       | {{e.g. shadow-lg}}   | {{e.g. Modals, dialogs}}           |

## Z-Index Scale

Pick these once and reuse them — magic z-index numbers scattered
through the codebase are how stacking bugs happen.

| Layer          | Value          |
| --------------- | ---------------- |
| Dropdown        | {{e.g. 10}}    |
| Sticky header   | {{e.g. 20}}    |
| Modal backdrop  | {{e.g. 40}}    |
| Modal           | {{e.g. 50}}    |
| Toast           | {{e.g. 60}}    |

## Motion & Animation

- **Duration:** {{e.g. 150ms for hover and small state changes, 250ms
  for panel/modal transitions}}
- **Easing:** {{e.g. ease-out for entrances, ease-in for exits}}
- Respect `prefers-reduced-motion` — disable non-essential motion for
  users who have it set, don't just shorten it

## Breakpoints

{{Delete this section if the product is a single fixed-layout surface
(e.g. an internal desktop-only dashboard) — state that explicitly in
`Theme` above instead.}}

| Name | Width           | Target                |
| ----- | ----------------- | ------------------------- |
| sm   | {{e.g. 640px}}   | {{e.g. Large phones}}    |
| md   | {{e.g. 768px}}   | {{e.g. Tablets}}         |
| lg   | {{e.g. 1024px}}  | {{e.g. Small laptops}}   |
| xl   | {{e.g. 1280px}}  | {{e.g. Desktops}}        |

Design mobile-first: base styles target the smallest breakpoint, larger
breakpoints override.

## Component Library

{{e.g. shadcn/ui on top of Tailwind. Components live
in components/ui/. Use the CLI to add new components
rather than writing from scratch.}}

## Component States

Every interactive component needs a defined look for each state — an
agent should never have to invent one ad hoc.

- **Hover:** {{e.g. Surface lightens one step}}
- **Focus:** {{e.g. 2px accent-colored ring, always visible — never
  `outline: none` without a replacement}}
- **Active/Pressed:** {{e.g. Surface darkens one step}}
- **Disabled:** {{e.g. 40% opacity, `cursor: not-allowed`, no hover
  state}}
- **Loading:** {{e.g. Skeleton for content, inline spinner for buttons}}

## Layout Patterns

- {{Pattern — e.g. Editor: full-viewport split with
  left sidebar, center canvas, right sidebar}}
- {{Pattern — e.g. Sidebars: fixed width with border separator}}
- {{Pattern — e.g. Modals: centered overlay with backdrop blur}}
- {{Pattern — e.g. Navbar: top bar with bottom border}}

## Icons

{{e.g. Lucide React. Stroke-based icons only. Sizes:
h-4 w-4 for inline, h-5 w-5 for buttons.}}

## Accessibility

- Target {{WCAG AA}} conformance at minimum
- Every interactive element must have a visible focus state — never
  remove the default outline without providing a replacement
- Every image and icon-only button needs alt text or an `aria-label` —
  purely decorative images get `alt=""`
- Every interactive element must be reachable and operable by keyboard
  alone, in a logical tab order
- Respect `prefers-reduced-motion` (see Motion & Animation above)
- Don't rely on color alone to convey meaning (errors, status, required
  fields) — pair it with text or an icon
