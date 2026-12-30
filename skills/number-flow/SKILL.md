---
name: number-flow
description: NumberFlow animated number transitions for React — digits roll smoothly when a value changes, symbols stay aligned. Use for pricing toggles, cart totals, counters, live stats/KPIs, crypto/stock tickers, and any number that updates in place. Wrapper skill written from upstream docs; source https://github.com/barvian/number-flow
---

# NumberFlow (wrapper)

Wrapper skill — guidance only, no upstream code was run or copied at install
time. Source repo: https://github.com/barvian/number-flow · Docs:
https://number-flow.barvian.me

## When to use
- A displayed number changes and should roll to the new value instead of
  swapping: price monthly/yearly toggle, cart total, quantity stepper,
  dashboard KPI, live price ticker.
- Skip for values redrawn every frame (stopwatch, 60fps counter) — use plain
  `tabular-nums` text. Skip for a one-off count-up stat where formatting does
  not matter — Motion `animate()` is enough.

## Install (per project, never globally)
```bash
npm install @number-flow/react
```
Other frameworks: `@number-flow/vue`, `@number-flow/svelte`, vanilla
`number-flow` web component.

## Minimal example
```tsx
import NumberFlow from '@number-flow/react'

export function Price({ value }: { value: number }) {
  return (
    <NumberFlow
      value={value}
      format={{ style: 'currency', currency: 'USD', maximumFractionDigits: 0 }}
    />
  )
}
```
It transitions automatically whenever `value` changes.

## Key props / API
- `value: number` (required)
- `format: Intl.NumberFormatOptions` — currency, percent, compact notation
  (`{ notation: 'compact' }`), fraction digits, grouping.
- `locales: Intl.LocalesArgument`
- `prefix` / `suffix: string` — e.g. `$` handled by format, `/mo` as suffix.
- Timings: `transformTiming`, `spinTiming`, `opacityTiming` — each an
  `EffectTiming` (`{ duration, easing }`).
- `trend` — direction digits roll; default `Math.sign(value - oldValue)`.
- `animated: boolean` (default true), `isolate`, `digits` (per-digit max),
  `willChange` (use sparingly — memory cost), `respectMotionPreference`.
- `plugins` — e.g. `continuous` passes through in-between numbers.
- `NumberFlowGroup` — wrap several NumberFlows that affect each other's
  position so transitions sync. Renders no element, takes no props.
- `useCanAnimate()` hook; `onAnimationsStart` / `onAnimationsFinish`.
- SSR: `renderInnerHTML` from `number-flow`; pass the same
  locales/format/nonce on server and client. `nonce` prop for CSP.

## Easing / fine-tune
- Default timing is already spring-tuned; only override when the feel is off.
- Calmer: `transformTiming={{ duration: 750, easing: 'ease-out' }}`.
- Spring-like CSS easing strings (`linear(...)`) work in the timing props;
  generate them with easing.dev rather than guessing.
- Keep duration ~400–800ms for UI numbers; longer feels laggy on tickers.

## Pitfalls
- Changing digit `font-size` is hard due to its CSS technique; style via
  `::part(...)` and CSS vars `--number-flow-mask-height/width`.
- `::part` styles can flash unstyled in old browsers without Declarative
  Shadow DOM — feature-detect before relying on them.
- Do not feed it a string; `value` is a number, formatting is its job.
