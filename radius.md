## Radius

Towerline is **square by default**. Consoles, radar scopes and flight strips have hard edges, and square corners keep dense rows aligned. A small radius is allowed on controls only, so buttons and inputs feel touchable without turning soft. Fully round shapes are kept for things that are round in the real world: toggles, avatars and airspace rings.

| Token | Value | Code | Figma | Use |
|---|---|---|---|---|
| `radius-none` | 0 | `0` | `radius/none` | Default: panels, rows, cards, strips, tables, the live button |
| `radius-control` | 3 | `--tl-radius-control` | `radius/control` | Buttons, inputs, selects, segmented controls, tags, popovers |
| `radius-round` | 999 | `50%` / `1rem` | `radius/round` | Switch track and thumb, avatars, airspace class badges |

### Special shapes
| Shape | Where | How |
|---|---|---|
| Clipped corner | `Action Live` button | Square, with the bottom-right corner cut 9px (`clip-path`) — carried over from the sign-in screen |
| Key cap | `<kbd>` shortcuts | 2px radius with a 2px bottom border. Legacy one-off; move to `radius-control` |

**Rules**
- If it isn't a control, it is square
- Never mix radii inside one component
- Don't round containers to make them feel friendlier — use spacing and hairlines instead
