# UI Motion Libraries

9 free, open-source UI libraries that take your interactions to apple.com level — plus agent skills so Muse / your coding agent actually knows how to use them.

Stop telling your AI to "make it more premium" or "the colors feel off". Without references, it will never get there. Feed it these instead 👇

## The 9 libraries

| # | Library | What it's for | Upstream |
|---|---------|---------------|----------|
| 1 | **affectUI** | 300+ React components with taste built in | [flohoeller/affectui](https://github.com/flohoeller/affectui) |
| 2 | **NumberFlow** | Number animations — digits roll smoothly, symbols stay aligned | [barvian/number-flow](https://github.com/barvian/number-flow) |
| 3 | **Magic UI** | Micro-interactions — copy buttons, progress bars, ready to use | [magicuidesign/magicui](https://github.com/magicuidesign/magicui) |
| 4 | **Liquid Glass React** | Apple-style glass that bends text at the edges | [rdev/liquid-glass-react](https://github.com/rdev/liquid-glass-react) |
| 5 | **dnd kit** | Drag & drop — cards make room as you drag, then settle naturally | [clauderic/dnd-kit](https://github.com/clauderic/dnd-kit) |
| 6 | **Bézier Easing** | Custom easing — two control points, full control over timing | [gre/bezier-easing](https://github.com/gre/bezier-easing) |
| 7 | **Motion** | Springs & layout — smooth layout shifts instead of hard jumps | [motiondivision/motion](https://github.com/motiondivision/motion) |
| 8 | **React Bits** | Text & backgrounds — letter-by-letter titles over subtle animated backgrounds | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) |
| 9 | **Animate UI** | Toggles & buttons — bouncy switches and built-in loading states | [imskyleen/animate-ui](https://github.com/imskyleen/animate-ui) |

## Agent skills in this repo

`skills/` contains a `SKILL.md` for 7 of the libraries — when to use it, the per-project install command, a minimal example, key props/API, pitfalls, and easing/fine-tuning guidance:

- [`skills/number-flow`](skills/number-flow/SKILL.md) — `npm install @number-flow/react`
- [`skills/magic-ui`](skills/magic-ui/SKILL.md) — `npx shadcn@latest add @magicui/<name>` (needs shadcn init + Tailwind + motion)
- [`skills/liquid-glass-react`](skills/liquid-glass-react/SKILL.md) — `npm install liquid-glass-react`
- [`skills/dnd-kit`](skills/dnd-kit/SKILL.md) — `@dnd-kit/core` + `@dnd-kit/sortable` + `@dnd-kit/utilities`
- [`skills/bezier-easing`](skills/bezier-easing/SKILL.md) — `npm install bezier-easing`
- [`skills/motion`](skills/motion/SKILL.md) — `npm install motion`, import from `motion/react`
- [`skills/animate-ui`](skills/animate-ui/SKILL.md) — shadcn registry `@animate-ui/...` / `@animate-ui/react`

For **affectUI** and **React Bits**, use their official skills from upstream instead of a copy here:

- affectUI: `skills/affectui/SKILL.md` in [flohoeller/affectui](https://github.com/flohoeller/affectui) (MIT)
- React Bits: [reactbits.dev](https://reactbits.dev) / [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits)

These skill files are guidance wrappers written for this collection — the actual packages install per project when you use them, nothing here is vendored library code.

## The prompt

Paste this into Muse (or your coding agent) with your project open:

> Learn the core usage of these 9 open-source UI animation libraries. Based on my current project, pick the best fits, implement them and fine-tune the easing.

## Demo

[`demo/index.html`](demo/index.html) is the 12-second "UI Motion" dashboard animation — toggle, NumberFlow gauge, copy-button morph, draggable list, easing curve and liquid-glass bubble all animating together on springy loops. Open it in a browser; `window.render(t)` drives the timeline deterministically (t in seconds, 0–12), which is how the video was frame-captured.

## Caveats

- **Liquid Glass React**: the edge-bending displacement only renders in Chromium — Safari/Firefox get a frosted-glass fallback.
- **Animate UI**: MIT + Commons Clause — use it in apps/products, but don't sell or redistribute the components themselves as a paid kit/template.
- **Magic UI / Animate UI** components are copied into your project via the shadcn registry; you own and can edit that code.
- **dnd kit**: `@dnd-kit/core` is the established API; a newer `@dnd-kit/react` exists — check upstream before starting fresh.

## Credits

All 9 libraries belong to their upstream authors (linked above). This repo only collects references, original skill guidance, and the demo. Check each upstream repo for its license before redistributing anything.
