# Towerline Design System

Design tokens and foundations for **Towerline**, a browser ATC simulator where you work a real frequency with AI pilots.

Towerline should feel like **an air traffic control console at night**: dark glass, quiet text, data in a monospace you could read off a radar scope, and color only when something needs you.

- **Figma:** [Towerline · Design System page](https://www.figma.com/design/JCymsjWDkRlNN4eIVNKUGG?node-id=106-2) — 9 rows of slides: overview, typography, core colors, state colors, semantic colors, spacing and layout, shape and depth, iconography, motion
- **Code:** tokens live as CSS custom properties (`--tl-*`) in the prototype's `tokens.css`. Every file below maps each token to its code variable and Figma name.

---

## Principles

1. **Color is state, not decoration.** Green is live, amber is calling, red is conflict. Nothing else is colored.
2. **Hairlines before boxes.** Rows separated by a single rule are the default container.
3. **Square by default.** Only controls get a small radius.
4. **Data is mono.** Callsigns, frequencies, runways, times and scores are always IBM Plex Mono.
5. **No shadows.** Hierarchy comes from surface color and edges.
6. **Motion confirms, it doesn't perform.**

---

## Foundations

| File | What it defines |
|---|---|
| [`color.md`](color.md) | Core ramps (Neutral, Paper, Green, Amber, Red, Blue, Magenta, Brand) and semantic tokens (Surface, Text, Action, Icon, Border, State pairs, Paper, Airspace) |
| [`typography.md`](typography.md) | Three families and the Heading, Body, Interactive, Number and Eyebrow scales |
| [`spacing.md`](spacing.md) | 4px-base T-shirt scale, `Spacing - none` to `Spacing - XXXL` |
| [`grid.md`](grid.md) | App shell: sidebar plus one fluid column, and the inner layout grids |
| [`breakpoints.md`](breakpoints.md) | 520, 900, 1100 and 1200 |
| [`radius.md`](radius.md) | None, control and round, plus the clipped live button |
| [`elevation.md`](elevation.md) | Why there are no shadows, and the surface levels used instead |
| [`iconography.md`](iconography.md) | The custom 24-grid line icon set, sizes and colors |
| [`motion.md`](motion.md) | Duration and easing tokens, patterns and reduced motion |
| [`opacity.md`](opacity.md) | Washes, disabled, scrim and blink values |
| [`z-index.md`](z-index.md) | Stacking layers |

---

## Token layers

```
Core (primitive)      Neutral/950  #0E1110
        │
Semantic (role)       Surface Scope      ← components use this
        │
Code / Figma          --tl-scope  ·  surface/scope
```

Components consume **semantic** tokens only. Core ramps exist to build them.

---

## Structure

Every file follows the same shape:

1. **Intro** — what the foundation is for, in Towerline's terms, with the key idea in bold
2. **Tokens** — tables with token name, value and usage (and the code and Figma names where they differ)
3. **Behavior or notes** — how the tokens combine, where relevant
4. **Rules** — short, enforceable do and don't lines
5. **Caveat or future use** — known gaps, stated honestly
