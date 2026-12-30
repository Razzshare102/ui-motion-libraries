---
name: animate-ui
description: Animate UI — animated React primitives and components (bouncy switches/toggles, buttons with loading states, dialogs, tabs, accordions, tooltips, animated icons) built on Radix/Base UI/React Aria with Motion, installed via the shadcn registry or the @animate-ui CLI. Wrapper skill written from upstream docs; source https://github.com/imskyleen/animate-ui
---

# Animate UI (wrapper)

Wrapper skill — guidance only, no upstream code was run or copied at install
time. Source repo: https://github.com/imskyleen/animate-ui · Docs:
https://animate-ui.com/docs

**Licence flag: MIT with Commons Clause** — use it in any application,
website or product, commercial or not, but do **not sell or redistribute
the components themselves** (no bundling them into a paid UI kit/template).
Flag this to Razz before any template/kit use.

## When to use
- A shadcn/ui project where the stock primitives feel static: animated
  switch/checkbox/radio, button loading states, dialog/popover/tooltip/
  dropdown entrances, tabs with sliding indicator, accordion, animated
  Lucide icons.
- Pick the flavour matching the project's primitive library (Radix for
  default shadcn/ui, Base UI, or React Aria). Vue version exists separately
  (`@animate-ui/vue`) — check the component exists there before choosing.

## Install paths (per project, never globally)
Registry (copy-the-source, shadcn CLI). Item names are long —
`<section>-<group>-<name>`; check docs for the exact name:
```bash
npx shadcn@latest add @animate-ui/primitives-texts-sliding-number
npx shadcn@latest add @animate-ui/components-radix-tooltip
```
Files land in `components/animate-ui/<section>/<group>/<name>.tsx`; import
from `@/components/animate-ui/<section>/<group>/<name>`. Components pull
their primitive as a registry dependency.

Package + CLI (animate an existing shadcn/ui project in place):
```bash
npm install @animate-ui/react motion
npx @animate-ui/cli@latest animate <component> --dry-run   # preview first
npx @animate-ui/cli@latest animate all                     # or one by one
```
The CLI swaps primitive imports (e.g. `radix-ui` →
`@animate-ui/react/primitives/radix-ui`) keeping the same API, so existing
shadcn components gain Motion springs without markup changes. Neither the
CLI nor an import swap installs packages for you — add `@animate-ui/react`
and `motion` with the project's package manager first.

## Minimal example (registry switch)
```bash
npx shadcn@latest add @animate-ui/components-radix-switch
```
```tsx
import { Switch } from "@/components/animate-ui/components/radix/switch"
// exact import path = wherever the CLI placed the file; read it, don't guess
export function Setting() {
  return <Switch />
}
```

## Key points
- Layers: animated **primitives** (headless, motion baked in), styled
  **components** on top, animated **icons** (Lucide-based, beta).
- Prefer styled components first; drop to primitives for custom composition.
- Trigger components (Tooltip, Popover, Dialog, Menu) follow their upstream
  primitive's composition hierarchy — same JSX shape as Radix/Base UI.
- Do not invent props: after install you own the source, so reading the
  installed file (or its docs page) is authoritative.

## Easing / fine-tune
- Springs come from Motion; tune in the copied source: switch thumb
  `stiffness ~500, damping ~30` feels bouncy-but-controlled; dialog/popover
  entrances calmer `stiffness 300, damping 28`, scale from 0.96 + fade.
- Keep one motion level per app: if everything bounces, nothing feels
  premium. Calm by default, bounce only on toggles/likes.

## Pitfalls
- Commons Clause (above) — never sell/redistribute the components.
- Registry item names must be exact; a guessed slug fails or installs the
  wrong flavour. Verify on animate-ui.com docs first.
- v1 projects (`components/animate-ui/...` from the old registry) have a
  migrate path in the CLI — check before mixing versions.
- Requires Tailwind + Motion in the project; React 19 / Tailwind v4 for
  current releases — verify against the project's versions.
