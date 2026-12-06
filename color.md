## Color

Towerline's color system is built to feel like **an air traffic control console at night: dark glass, quiet text and color only when something needs you**. A controller's eye goes to color first, so color is spent on state and nothing else. Neutrals lean slightly green, like console glass, and are never navy. The paper tones come from real flight strips, and the airspace colors come from sectional charts.

The system is structured in two layers:

- **Core Colors** — raw palette primitives. Never used directly in UI.
- **Semantic Colors** — role-based tokens (Surface, Text, Border, Action, State, Paper, Airspace) that reference Core Colors. These are what components consume.

Towerline is **dark only**. There is one mode, `Dark`. Semantic tokens are still the layer components use, so a light mode could be added later without touching components.

**Accent colors are states, not decoration.** If a color does not mean live, calling or conflict, it should not be there.

---

## Core Colors (primitive)

Do **not** use raw palette values directly in UI — they exist only to build semantic tokens.

Ramps run from 50 (lightest) to 950 (darkest). Each ramp is built so the value already used in the product sits on a fixed step. Contrast is measured against Scope (`Neutral/950`, `#0E1110`), the page background. Neutral adds a `0` step (pure white, used only for the primary button hover) and an `850` step (the input surface).

### Neutral
| Step | Value | On Scope | In code |
|---|---|---|---|
| 0 | `#FFFFFF` | 18.98:1 | Primary button hover |
| 50 | `#F4F7F5` | 17.6:1 |  |
| 100 | `#E4E9E6` | 15.45:1 | `--tl-ink` |
| 200 | `#C9D1CD` | 12.19:1 |  |
| 300 | `#AEB8B3` | 9.32:1 | `--tl-ink-2` |
| 400 | `#7C8781` | 5.1:1 | `--tl-ink-3` |
| 500 | `#5F6A64` | 3.37:1 |  |
| 600 | `#4A534E` | 2.38:1 |  |
| 700 | `#38403C` | 1.78:1 | `--tl-rule-strong` |
| 800 | `#262C29` | 1.33:1 | `--tl-rule` |
| 850 | `#1A1F1D` | 1.14:1 | `--tl-console-2` |
| 900 | `#141817` | 1.06:1 | `--tl-console` |
| 950 | `#0E1110` | 1.0:1 | `--tl-scope` |

### Paper
| Step | Value | On Scope | In code |
|---|---|---|---|
| 50 | `#F5F1E4` | 16.8:1 |  |
| 100 | `#E8E0C6` | 14.38:1 | `--tl-strip` |
| 200 | `#D2C9AB` | 11.46:1 |  |
| 300 | `#B9AF90` | 8.68:1 | `--tl-strip-rule` |
| 400 | `#9A9173` | 6.03:1 |  |
| 500 | `#7C755B` | 4.12:1 |  |
| 600 | `#5E5845` | 2.67:1 | `--tl-strip-muted` |
| 700 | `#474233` | 1.89:1 |  |
| 800 | `#312E23` | 1.4:1 |  |
| 900 | `#1B1A14` | 1.09:1 | `--tl-strip-ink` |
| 950 | `#100F0B` | 1.01:1 |  |

### Green
| Step | Value | On Scope | In code |
|---|---|---|---|
| 50 | `#EEFBF0` | 17.8:1 |  |
| 100 | `#D5F6DA` | 16.29:1 |  |
| 200 | `#B0EEBA` | 14.27:1 |  |
| 300 | `#86E596` | 12.35:1 | `--tl-live` |
| 400 | `#5FD173` | 9.81:1 |  |
| 500 | `#3FB257` | 6.98:1 |  |
| 600 | `#318C45` | 4.49:1 |  |
| 700 | `#2E6B3D` | 2.97:1 | `--tl-strip-pass` |
| 800 | `#1F4629` | 1.78:1 |  |
| 900 | `#132B19` | 1.25:1 |  |
| 950 | `#08160C` | 1.02:1 | `--tl-live-ink` |

### Amber
| Step | Value | On Scope | In code |
|---|---|---|---|
| 50 | `#FDF7EC` | 17.8:1 |  |
| 100 | `#FAEACB` | 16.0:1 |  |
| 200 | `#F4D59E` | 13.43:1 |  |
| 300 | `#EDC27A` | 11.39:1 |  |
| 400 | `#E2AE55` | 9.42:1 | `--tl-calling` |
| 500 | `#CC9235` | 6.99:1 |  |
| 600 | `#A87526` | 4.73:1 |  |
| 700 | `#80581C` | 3.01:1 |  |
| 800 | `#573C14` | 1.86:1 |  |
| 900 | `#33230C` | 1.25:1 |  |
| 950 | `#1C1306` | 1.04:1 |  |

### Red
| Step | Value | On Scope | In code |
|---|---|---|---|
| 50 | `#FEF1EF` | 17.21:1 |  |
| 100 | `#FCDAD6` | 14.59:1 |  |
| 200 | `#F8B9B2` | 11.37:1 |  |
| 300 | `#F49A90` | 8.92:1 |  |
| 400 | `#F07C70` | 7.07:1 | `--tl-conflict` |
| 500 | `#DD5446` | 4.91:1 |  |
| 600 | `#C23A2D` | 3.56:1 |  |
| 700 | `#A3291F` | 2.62:1 | `--tl-strip-fail` |
| 800 | `#721C15` | 1.71:1 |  |
| 900 | `#44110D` | 1.2:1 |  |
| 950 | `#250806` | 1.01:1 |  |

### Blue
| Step | Value | On Scope | In code |
|---|---|---|---|
| 50 | `#EFF4FD` | 17.2:1 |  |
| 100 | `#D9E6FA` | 15.05:1 |  |
| 200 | `#B6CEF5` | 11.87:1 |  |
| 300 | `#91B4EE` | 9.01:1 |  |
| 400 | `#6E9CE7` | 6.84:1 |  |
| 500 | `#4E86E0` | 5.25:1 | `--tl-class-b`, `--tl-class-d` |
| 600 | `#3A6CC2` | 3.71:1 |  |
| 700 | `#2F559A` | 2.61:1 |  |
| 800 | `#223D6E` | 1.77:1 |  |
| 900 | `#152643` | 1.26:1 |  |
| 950 | `#0B1424` | 1.03:1 |  |

### Magenta
| Step | Value | On Scope | In code |
|---|---|---|---|
| 50 | `#FBF0F7` | 17.09:1 |  |
| 100 | `#F5D9EA` | 14.46:1 |  |
| 200 | `#EBB5D5` | 10.94:1 |  |
| 300 | `#DF8FC0` | 7.98:1 |  |
| 400 | `#D171AD` | 6.03:1 |  |
| 500 | `#C2559A` | 4.57:1 | `--tl-class-c` |
| 600 | `#A3427F` | 3.29:1 |  |
| 700 | `#7F3463` | 2.33:1 |  |
| 800 | `#592446` | 1.6:1 |  |
| 900 | `#35152A` | 1.17:1 |  |
| 950 | `#1D0B17` | 1.01:1 |  |
### Brand (logo only)
These belong to the Towerline logo and stay outside the UI system. Never use them for UI states.

| Token | Value | Use |
|---|---|---|
| `brand/cream` | `#F4EFE6` | Wordmark, beacon housing |
| `brand/orange` | `#FF8A3D` | Beacon light in the mark |
| `brand/slate` | `#9AA3B2` | "ATC SIMULATOR" sub-line |
| `brand/rule` | `#5C6577` | Divider inside the lockup |

---

## Semantic Colors

Every semantic token is an alias to a Core Colors value. Use these in UI — never the primitives.

### Surfaces
| Token | Value | Code | Use |
|---|---|---|---|
| Surface Scope | `Neutral/950` · `#0E1110` | `--tl-scope` | Page background |
| Surface Console | `Neutral/900` · `#141817` | `--tl-console` | Sidebar, raised panels, popovers |
| Surface Console 2 | `Neutral/850` · `#1A1F1D` | `--tl-console-2` | Inputs, hover, selected nav |
| Scrim | `#000000` at 55% | — | Behind the mobile nav drawer |

### Text
| Token | Value | Code | Use |
|---|---|---|---|
| Primary Text | `Neutral/100` · `#E4E9E6` | `--tl-ink` | Headings, body, values (15.5:1) |
| Secondary Text | `Neutral/300` · `#AEB8B3` | `--tl-ink-2` | Supporting copy, row labels (9.3:1) |
| Tertiary Text | `Neutral/400` · `#7C8781` | `--tl-ink-3` | Data keys, placeholders, metadata (5.1:1) |
| Link | `Primary Text` + underline in `Tertiary Text` | — | Inline links; underline turns Primary on hover |

### Action
| Token | Value | Code | Use |
|---|---|---|---|
| Action Primary | `Neutral/100` · `#E4E9E6` | `--tl-ink` | Primary button fill |
| Action Primary Hover | `Neutral/0` · `#FFFFFF` | — | Primary button hover |
| Action Primary Text | `Neutral/950` · `#0E1110` | `--tl-scope` | Text and icons on the primary button |
| Action Ghost Border | `Border Strong` | `--tl-rule-strong` | Ghost (secondary) button border |
| Action Ghost Hover | `Surface Console 2` + `Neutral/400` border | — | Ghost button hover |
| Action Live | `Green/300` · `#86E596` | `--tl-live` | The one "take the frequency" button per screen |
| Action Live Text | `Green/950` · `#08160C` | `--tl-live-ink` | Text on the live button (12.1:1) |
| Action Disabled | Any action at `opacity-40` | — | Disabled buttons (see `opacity.md`) |

### Icon
| Token | Value | Use |
|---|---|---|
| Icon Primary | `Primary Text` | Default; icons inherit `currentColor` |
| Icon Secondary | `Secondary Text` | Nav icons, row icons |
| Icon Muted | `Tertiary Text` | Chevrons, metadata icons |

### Border
| Token | Value | Code | Use |
|---|---|---|---|
| Border Subtle | `Neutral/800` · `#262C29` | `--tl-rule` | Hairlines between rows, the default divider |
| Border Strong | `Neutral/700` · `#38403C` | `--tl-rule-strong` | Control borders, table headers, section rules |
| Border Hover | `Neutral/400` · `#7C8781` | `--tl-ink-3` | Input and ghost button hover |
| Border Focus | `Primary Text` · `#E4E9E6` | `--tl-ink` | 2px focus ring |

### State pairs
Each state ships with a foreground and a 10% wash intended to be used together. These are the **only** accent colors in the UI.

| Pair | Foreground / Wash | Code | Means |
|---|---|---|---|
| Live | `Green/300` · `#86E596` / `#86E596` at 10% | `--tl-live`, `--tl-live-wash` | Your active frequency or position; pass; success |
| Calling | `Amber/400` · `#E2AE55` / `#E2AE55` at 10% | `--tl-calling`, `--tl-calling-wash` | A pilot is calling; something needs you; usage running low |
| Conflict | `Red/400` · `#F07C70` / `#F07C70` at 10% | `--tl-conflict`, `--tl-conflict-wash` | Loss of separation; errors; a failed shift |

### Paper
Flight strips and the debrief sheet are printed on paper. Text on paper uses these, never the console text tokens.

| Token | Value | Code | Use |
|---|---|---|---|
| Paper Surface | `Paper/100` · `#E8E0C6` | `--tl-strip` | Strip and debrief background |
| Paper Ink | `Paper/900` · `#1B1A14` | `--tl-strip-ink` | Text on paper (13.2:1) |
| Paper Muted | `Paper/600` · `#5E5845` | `--tl-strip-muted` | Secondary text on paper (5.4:1) |
| Paper Rule | `Paper/300` · `#B9AF90` | `--tl-strip-rule` | Lines on paper |
| Paper Pass | `Green/700` · `#2E6B3D` | `--tl-strip-pass` | Live green, darkened for paper (4.8:1) |
| Paper Fail | `Red/700` · `#A3291F` | `--tl-strip-fail` | Conflict red, darkened for paper (5.5:1) |

### Airspace
Sectional-chart convention. These appear **only inside airspace-class symbols** on the map and the airport picker.

| Token | Value | Code | Symbol |
|---|---|---|---|
| Airspace Class B | `Blue/500` · `#4E86E0` | `--tl-class-b` | Solid blue ring |
| Airspace Class C | `Magenta/500` · `#C2559A` | `--tl-class-c` | Solid magenta ring |
| Airspace Class D | `Blue/500` · `#4E86E0` | `--tl-class-d` | Dashed blue ring |

---

## Rules

- Components consume semantic tokens only — never a Core step, never a raw hex
- One state color per meaning: green is live, amber is calling, red is conflict. Never swap them for decoration or branding
- One `Action Live` button per screen. Everything else is Primary or Ghost
- Never put console text tokens on paper, or paper tokens on the console
- Airspace colors stay inside airspace symbols
- Body text must reach 4.5:1 on the surface it sits on. `Tertiary Text` is the lowest text step allowed on Scope and Console
- Don't rely on color alone for state — pair it with a label, an icon or a pattern (the Class D ring is dashed for this reason)
