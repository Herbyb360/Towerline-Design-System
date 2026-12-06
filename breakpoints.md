# Breakpoints

Four named breakpoints define responsive layout behavior. Towerline's CSS is written **desktop-first**: each value is the `max-width` at or below which the smaller layout takes over.

---

## Tokens

| Token | Value | Range below it | What changes |
|---|---|---|---|
| `breakpoint-sm` | 520px | Phone (below 520) | Cards go single column, facts go 2 across, the wordmark hides in the top bar |
| `breakpoint-md` | 900px | Mobile (520 – 899) | Sidebar becomes a drawer, margins drop to 16, page title drops to 36, two-column pairs stack |
| `breakpoint-lg` | 1100px | Tablet (900 – 1099) | Side panels stack: next-shift weather, simulator side rail, controller card |
| `breakpoint-xl` | 1200px | Small desktop (1100 – 1199) | The simulate setup pair stacks |

Desktop is 1200 and up.

---

## Notes

- 900 is where a 240 sidebar plus a usable content column stops fitting
- 1100 is where the simulator map and its side rail stop fitting side by side
- `breakpoint-xl` is used by one layout only. Fold it into `breakpoint-lg` if the setup pair can stack at 1100 without harm

---

## Rules

- Layout shifts happen at system-defined breakpoints only
- Avoid component-specific custom breakpoints
- Design at 1440 (desktop) and 375 (mobile), and check 900 and 1100 where panels stack

---

## Caveat

There is no breakpoint below 520px. Devices from 320 to 519 share the phone layout. Pressure-test the simulator and the plans table at 360px; the plans table scrolls sideways inside its own frame below 640.
