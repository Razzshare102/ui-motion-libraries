---
name: motion
description: Motion (formerly Framer Motion) — springs, layout animations, gestures and exit animations for React. Smooth layout shifts instead of hard jumps, shared-element transitions, scroll-linked effects. Use as the default animation library in React projects. Wrapper skill written from upstream docs; source https://github.com/motiondivision/motion
---

# Motion (wrapper)

Wrapper skill — guidance only, no upstream code was run or copied at install
time. Source repo: https://github.com/motiondivision/motion · Docs:
https://motion.dev

Motion is the successor to Framer Motion. New code uses the `motion`
package; the legacy `framer-motion` package remains for compatibility.

## When to use
- Enter/exit transitions (modals, toasts, dropdowns, page transitions),
  layout shifts when elements reorder/resize, shared-element morphs,
  hover/tap/drag micro-interactions, staggered lists, scroll reveals.
- Default choice for component-level animation in React. For complex
  timeline/sequenced showcase animation, GSAP may fit better; for number
  rolling use NumberFlow; for drag-sort lists use dnd kit.

## Install (per project, never globally)
```bash
npm install motion
```
React 18.2+. Next.js App Router: motion components are client components
(`"use client"`).

## Minimal example
```tsx
import { motion, AnimatePresence } from 'motion/react'

export function Card({ open }: { open: boolean }) {
  return (
    <AnimatePresence>
      {open && (
        <motion.div
          key="card"
          initial={{ opacity: 0, y: 16, scale: 0.98 }}
          animate={{ opacity: 1, y: 0, scale: 1 }}
          exit={{ opacity: 0, y: 8, scale: 0.98 }}
          transition={{ type: 'spring', stiffness: 300, damping: 28 }}
        />
      )}
    </AnimatePresence>
  )
}
```

## Key API
- `motion.div` etc. — `initial` / `animate` / `exit`, `whileHover`,
  `whileTap`, `whileInView` (+ `viewport={{ once: true }}`), `drag`.
- `AnimatePresence` — exit animations; direct children need stable `key`s.
- `layout` — animate position/size changes automatically;
  `layout="position"` when content should not distort.
- `layoutId` — shared-element transition between two components.
- `variants` — named states, orchestrated children (`staggerChildren`,
  `delayChildren`).
- Hooks: `useScroll` + `useTransform` (scroll-linked), `useSpring`,
  `useMotionValue`, `useAnimate` (imperative sequences), `useInView`.
- `MotionConfig reducedMotion="user"` — respect OS reduced-motion;
  `useReducedMotion()` for custom handling.
- Bundle: `LazyMotion` + `m` component with `domAnimation`/`domMax`
  features when size matters.

## Easing / fine-tune
- Springs are the default for physical values and feel Apple-like when
  tuned: snappy UI `stiffness 400, damping 32`; calm/premium
  `stiffness 260, damping 30`; playful overshoot `stiffness 300,
  damping 18`. Mass ~0.8–1.
- Tweens for opacity/colour: `duration 0.25–0.4, ease [0.22, 1, 0.36, 1]`
  (easeOutQuint-ish) or `[0.215, 0.61, 0.355, 1]` (easeOutCubic).
- Hover scale 1.02–1.03, tap scale 0.97–0.98 — subtle beats bouncy.
- Layout animations: spring `stiffness 350, damping 32` avoids wobble.

## Pitfalls
- Import from `'motion/react'`, not `'framer-motion'`, in new code.
- Exit animations silently do nothing without `AnimatePresence` + keys.
- Animating width/height/top/left is janky — animate `transform`/`opacity`,
  or use `layout` and let Motion measure.
- `layout` on huge lists is expensive; scope it to the moving elements.
- Always wire reduced-motion on real sites (MotionConfig above).
