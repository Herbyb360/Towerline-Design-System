# Z-index

Stacking order across surfaces and overlays.

---

## Tokens

| Token | Value | Use |
|---|---|---|
| `z-base` | 0 | Default stacking context |
| `z-dropdown` | 100 | Popovers, the account menu, the base picker |
| `z-sticky` | 200 | Sticky sidebar, sticky table headers |
| `z-overlay` | 300 | Scrim behind the mobile nav drawer |
| `z-drawer` | 400 | Mobile nav drawer, modals |
| `z-toast` | 500 | Transient notifications |
| `z-tooltip` | 600 | Tooltips — always above everything |

---

## Current code

The prototype uses raw values in the same order. Map them to tokens when the CSS moves to variables:

| Element | Today | Token |
|---|---|---|
| Base picker popover | 5 | `z-dropdown` |
| Account menu | 20 | `z-dropdown` |
| Nav scrim | 30 | `z-overlay` |
| Nav drawer | 40 | `z-drawer` |

---

## Rules

- Use system layers only — no arbitrary z-index values
- Nothing higher than `z-tooltip`
- 100-unit gaps between layers leave room to slot new layers in later without renumbering
