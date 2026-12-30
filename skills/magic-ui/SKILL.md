---
name: magic-ui
description: Magic UI animated React components (marquee, number ticker, shimmer button, bento grid, globe, meteors, sparkles text, confetti) copied into the project via the shadcn registry. Use for landing-page heroes, micro-interactions, copy buttons, progress bars, logo rails and visual effects in React + Tailwind + shadcn/ui projects. Wrapper skill written from upstream docs; source https://github.com/magicuidesign/magicui
---

# Magic UI (wrapper)

Wrapper skill — guidance only, no upstream code was run or copied at install
time. Source repo: https://github.com/magicuidesign/magicui · Docs:
https://magicui.design/docs/components · LLM index:
https://magicui.design/llms.txt

Magic UI is copy-the-source, not an npm library: one command copies a
component's `.tsx` into your project and you own/edit it.

## When to use
- Landing page polish: marquee logo/testimonial rails, bento grids, animated
  beams, globes, particle/meteor backgrounds, sparkles/shiny text, shimmer
  buttons, number tickers, confetti, copy buttons, progress bars.
- Only in React projects. Not for plain HTML, Vue/Svelte/Angular.

## Prerequisites
- React 18/19 (Next.js, Vite, Remix, Astro islands), Tailwind CSS (v4
  preferred, v3 works), shadcn/ui initialised (`components.json` exists):
```bash
npx shadcn@latest init
```

## Install (per project, per component)
```bash
npx shadcn@latest add @magicui/marquee
npx shadcn@latest add @magicui/number-ticker @magicui/shimmer-button
npx shadcn@latest view @magicui/globe   # inspect source/deps first
```
The CLI copies the file to `components/ui/<name>.tsx` and installs its
dependencies (e.g. `motion`, `canvas-confetti`, `cobe`) plus any CSS
keyframes. The `@magicui` namespace is known to the shadcn CLI; no registry
entry needed in `components.json` for the free library.

## Minimal example
```tsx
import { Marquee } from "@/components/ui/marquee"

export function LogoRail({ children }: { children: React.ReactNode }) {
  return (
    <Marquee pauseOnHover className="[--duration:30s] [--gap:2rem]">
      {children}
    </Marquee>
  )
}
```

## Key components / props (verify in the copied source — you own it)
- `Marquee` — `reverse`, `pauseOnHover`, `vertical`, `repeat`; speed via
  `--duration` / `--gap` CSS vars.
- `NumberTicker` — `value`, `startValue`, `direction`, `delay`,
  `decimalPlaces`; counts when scrolled into view. For a value that keeps
  changing, prefer NumberFlow instead.
- `ShimmerButton` — `shimmerColor`, `shimmerSize`, `shimmerDuration`,
  `borderRadius`, `background`.
- `SparklesText` — text as children, `sparklesCount`, `colors={{first,second}}`.
- `Ripple` / `Meteors` backgrounds — parent needs `relative overflow-hidden`,
  content raised with `z-10`.
- `Confetti` — canvas + ref; use `manualstart` and call `fire()`.

## Easing / fine-tune
- Components animate with Motion springs/tweens internally; tune via the
  exposed props/CSS vars first (`--duration`, `shimmerDuration`), then edit
  the copied source's transition (stiffness/damping) if still off.
- One hero effect per section; stacking marquee + meteors + sparkles reads
  as slop, not premium.

## Pitfalls
- The old `magicui-cli` npm package is retired — do not use it; the shadcn
  registry command above is the install path.
- Magic UI Pro sections/templates are paid, private-registry — never assume
  access; free components only unless Razz confirms a purchase.
- Check the copied file's imports after install; alias `@/` must resolve.
- Respect `prefers-reduced-motion` for background effects on real sites.
