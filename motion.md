# Motion Tokens

Reusable variables for animation duration and easing curves. Towerline's motion is **functional and short: a console reacts, it doesn't perform**. Motion confirms that something changed (a switch flips, a drawer opens) or pulls the eye to traffic (a calling aircraft blinks). Nothing bounces, and nothing animates on page load.

---

## Duration

| Token | Value | In use | Use |
|---|---|---|---|
| `duration-none` | 0ms | Yes | Instant changes — tab swaps, segmented controls, hover colors |
| `duration-short` | 150ms | Yes | Toggles and small controls — the switch thumb |
| `duration-normal` | 200ms | Yes | Panels entering — the mobile nav drawer |
| `duration-slow` | 300ms | Reserved | Larger reveals, such as a sheet opening over the map |
| `duration-blink` | 1200ms | Yes | One full blink cycle of a calling aircraft symbol |

---

## Acceleration (easing)

Four curves cover everything. Use these, not one-off curves.

| Token | Value | In use | Use |
|---|---|---|---|
| `ease-standard` | `ease` · `cubic-bezier(0.25, 0.1, 0.25, 1)` | Yes | Default for small controls and the drawer |
| `ease-out-cubic` | `cubic-bezier(0.215, 0.61, 0.355, 1)` | Reserved | Things entering the screen: popovers, sheets |
| `ease-in-cubic` | `cubic-bezier(0.55, 0.055, 0.675, 0.19)` | Reserved | Things leaving the screen |
| `ease-step` | `steps(2, start)` | Yes | On/off blinking, like a radar return or a lamp |

---

## Composing tokens

Every motion uses one duration and one easing token:

```css
transition: transform var(--duration-normal) var(--ease-standard);
animation: tl-blink var(--duration-blink) var(--ease-step) infinite;
```

---

## Patterns in the product

| Pattern | Property | Tokens |
|---|---|---|
| Switch toggles | `transform` on the thumb | `duration-short` · `ease-standard` |
| Mobile nav drawer opens | `transform: translateX` | `duration-normal` · `ease-standard` |
| Aircraft calling | `opacity` 1 → 0.25 | `duration-blink` · `ease-step`, infinite |

---

## Reduced motion

- Under `prefers-reduced-motion: reduce`, all transitions are turned off
- The calling blink only runs under `prefers-reduced-motion: no-preference`. Without it, the calling aircraft keeps its amber color and label, so the state still reads

---

## Rules

- Animate `transform` and `opacity` only
- Nothing over 300ms except the blink
- Blink is reserved for aircraft that need the controller. Never blink UI chrome
- Every animated state must also be readable with motion off
