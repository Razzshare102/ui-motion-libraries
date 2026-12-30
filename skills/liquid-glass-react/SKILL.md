---
name: liquid-glass-react
description: Apple-style Liquid Glass effect for React — glass that bends/refracts text at the edges (SVG displacement + backdrop-filter). Use for glass nav bars, floating buttons, cards over imagery. Wrapper skill written from upstream docs; source https://github.com/rdev/liquid-glass-react
---

# Liquid Glass React (wrapper)

Wrapper skill — guidance only, no upstream code was run or copied at install
time. Source repo: https://github.com/rdev/liquid-glass-react

## When to use
- A floating glass element over a photo/gradient/animated background where
  edge refraction sells the premium feel: nav pill, tab bar, glass button,
  hero card.
- Not on flat solid backgrounds — `backdrop-filter` shows nothing there.
- Not for dense text UI; refraction hurts readability.

## Install (per project, never globally)
```bash
npm install liquid-glass-react
```
React 18+ (check peer deps against the project's React version before
installing; some releases require React 19).

## Minimal example
```tsx
import LiquidGlass from 'liquid-glass-react'

export function GlassCard() {
  return (
    <LiquidGlass displacementScale={64} blurAmount={0.1} cornerRadius={24}>
      <div className="px-6 py-4">
        <h2>Your content here</h2>
        <p>This will have the liquid glass effect</p>
      </div>
    </LiquidGlass>
  )
}
```
Default import — a named `{ LiquidGlass }` import means the wrong package
(several look-alike npm names exist with different APIs).

## Key props
- `children` — content inside the glass.
- `displacementScale` — how strongly edges bend (default ~70; 40–80 sane).
- `blurAmount` — frost amount (default ~0.0625; small numbers).
- `cornerRadius` — px; 999 = fully rounded pill.
- `saturation` — backdrop saturation % (default ~140).
- `aberrationIntensity`, `elasticity` — chromatic edge / mouse elasticity.
- `mode` — refraction approach: `standard` | `polar` | `prominent` | `shader`.
- `mouseContainer` — a ref to a parent element, so the effect responds to
  mouse movement over a larger area (e.g. full-screen background).
- `padding`, `className`, `style`, `onClick` for button-like use.

## Easing / fine-tune
- The elastic mouse response is built in; tune `elasticity` down for calm
  UI, up only for playful heroes.
- Pair with Motion springs for enter/exit (scale 0.96→1, spring
  stiffness ~300, damping ~25) rather than CSS transitions on the glass.

## Pitfalls — flag these to Razz
- **Safari and Firefox only partially support the effect: the displacement
  (edge bending) will not be visible there** — it degrades to plain frosted
  glass. Chromium shows the full effect. Never promise identical visuals
  cross-browser; check the fallback still looks good.
- Next.js App Router: it uses mouse handlers/refs, so the component must be
  a client component (`"use client"`).
- Performance: each glass element is an SVG filter over backdrop — keep to a
  few elements per screen, never a grid of glass cards.
