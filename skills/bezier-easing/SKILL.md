---
name: bezier-easing
description: Bézier Easing — cubic-bezier easing functions in JavaScript, exactly like CSS transition-timing-function. Two control points, full control over animation timing in JS/canvas/rAF loops. Use to fine-tune easing when CSS alone cannot drive the animation. Wrapper skill written from upstream docs; source https://github.com/gre/bezier-easing
---

# Bézier Easing (wrapper)

Wrapper skill — guidance only, no upstream code was run or copied at install
time. Source repo: https://github.com/gre/bezier-easing (MIT)

## When to use
- A JS-driven animation (rAF, canvas, WebGL, custom tween) needs the same
  curve as a CSS `cubic-bezier(...)`, or a precisely tuned custom curve.
- In pure CSS or Motion, use the native `cubic-bezier()` / ease array
  directly — no dependency needed. This lib is for when JS computes values.

## Install (per project, never globally)
```bash
npm install bezier-easing
```

## Minimal example
```js
import BezierEasing from 'bezier-easing'

const easeOut = BezierEasing(0.215, 0.61, 0.355, 1)

function animate(render, duration = 400) {
  const start = performance.now()
  function frame(now) {
    const t = Math.min(1, (now - start) / duration)
    render(easeOut(t))            // eased progress 0 → 1
    if (t < 1) requestAnimationFrame(frame)
  }
  requestAnimationFrame(frame)
}
```
`BezierEasing(x1, y1, x2, y2)` returns `(x) => y`; x outside [0,1] clamps.
It is the exact equivalent of CSS `cubic-bezier(x1, y1, x2, y2)`.

## Preset curves (control points)
- ease: `0.25, 0.1, 0.25, 1`
- ease-in: `0.42, 0, 1, 1` · ease-out: `0, 0, 0.58, 1` ·
  ease-in-out: `0.42, 0, 0.58, 1`
- easeOutCubic: `0.215, 0.61, 0.355, 1` — good default UI entrance
- easeOutQuart: `0.165, 0.84, 0.44, 1` — snappier settle
- easeInOutCubic: `0.645, 0.045, 0.355, 1`
- easeOutBack (overshoot): `0.34, 1.56, 0.64, 1` — y > 1 allowed; use
  sparingly for pop/toggle feels, never for large movement.

## Easing / fine-tune guidance
- Entrances: ease-out family (fast start, gentle land). Exits: ease-in,
  shorter duration. Move/reorder: ease-in-out.
- UI durations: 150–250ms micro (hover, toggle), 250–400ms panels/cards,
  400–700ms hero/page. Longer only for deliberate showcase motion.
- x1/x2 must stay in [0,1]; y can overshoot for back/anticipation effects.
- Tune visually (cubic-bezier.com style) against the actual element, not
  in the abstract; one shared curve set per project keeps motion coherent.
- Prefer springs (Motion) for gesture-driven/interruptible motion; bézier
  tweens restart awkwardly mid-flight.

## Pitfalls
- Do not add this dependency where CSS `cubic-bezier()` or Motion's
  `ease: [x1, y1, x2, y2]` already does the job.
- CommonJS and ESM both supported; browser global build exists for script
  tags. TypeScript types ship with the package.
