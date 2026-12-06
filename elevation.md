# Elevation

> **Status:** No shadows. Deliberate.

Towerline does not use drop shadows to communicate surface hierarchy. A controller's scope is a flat sheet of glass, and shadows would add visual weight that means nothing in a dark, data-dense interface.

---

## How hierarchy is shown instead

| Level | Surface | Edge | Used for |
|---|---|---|---|
| 0 — Page | `Surface Scope` | — | Page background |
| 1 — Raised | `Surface Console` | `Border Subtle` hairline | Sidebar, panels, popovers, menus |
| 2 — Control | `Surface Console 2` | `Border Strong` | Inputs, hover, selected nav |
| Paper | `Paper Surface` | `Paper Rule` | Flight strips, debrief sheet |
| Overlay | `Scrim` (black at 55%) | — | Behind the mobile nav drawer |

See `color.md` for surface tokens.

- Rows separated by hairlines are the default container. Boxes are the exception
- Popovers and menus sit on `Surface Console` with a `Border Strong` edge, never a shadow
- Paper reads as "on top" because of its color, not a shadow

---

## Inset rings are not elevation

Two places use `box-shadow`, and neither is elevation:

| Use | Value |
|---|---|
| Focus ring on the live button | `inset 0 0 0 2px Action Live Text` |
| Selected radio dot | `inset 0 0 0 3px Surface Console 2` |

---

## Future use

If Towerline later adds floating surfaces that sit over moving content (for example a draggable strip over the map), shadow tokens would be added here. A starter scale, tuned for dark surfaces:

| Token | Value (illustrative) | Use |
|---|---|---|
| `shadow/sm` | `0 1px 2px rgba(0,0,0,0.4)` | Dragged strip |
| `shadow/md` | `0 8px 24px rgba(0,0,0,0.5)` | Floating panel over the map |

These are illustrative only and are not in use.
