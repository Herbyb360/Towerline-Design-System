## Opacity

| Token | Value | Use |
|---|---|---|
| `opacity-0` | 0 | Hidden state, pre-animation starting values |
| `opacity-10` | 0.10 | State washes — the background half of the Live, Calling and Conflict pairs |
| `opacity-25` | 0.25 | The "off" frame of the calling blink |
| `opacity-40` | 0.40 | Disabled buttons and controls |
| `opacity-55` | 0.55 | Scrim behind the mobile nav drawer (on black) |
| `opacity-100` | 1 | Full visibility (default) |

**Rules**
- Never rely on opacity alone to communicate state — always pair with a semantic change (color, label, or an explicit `disabled` attribute)
- Use `opacity-40` for disabled states, applied once to the whole control
- `opacity-10` is for washes only: a state color at 10% behind a row or badge, never on text
- Don't layer multiple opacities on nested elements — compound transparency rarely reads the way you expect
- One legacy value (0.85 on the aircraft altitude sub-label) should move to `Tertiary Text` color instead of opacity
