# Iconography

The system uses a **custom line icon set** drawn for Towerline: thin, round-capped strokes on a 24 grid, stored as an inline SVG sprite and referenced by id. The thin stroke matches IBM Plex Sans at body sizes and stays quiet next to data.

---

## Icon library

- **Family:** Towerline line icons (custom)
- **Grid:** 24 × 24 `viewBox`, 2px safe padding
- **Source:** inline `<svg>` sprite at the top of the page, one `<symbol id="i-…">` per icon
- **Usage:** `<svg class="i"><use href="#i-play"/></svg>`

The symbol id is the canonical icon identifier. Components reference icons by id; do not wrap them in abstractions that lose the id.

---

## Drawing spec

| Property | Value | Notes |
|---|---|---|
| `fill` | none | Outlined by default |
| `stroke` | `currentColor` | Icons take the color of the text next to them |
| `stroke-width` | 1.6 | At 18px rendered size |
| `stroke-linecap` | round | |
| `stroke-linejoin` | round | |

### When to override

- `fill: currentColor` — active or selected state only (a favourited star)
- Never change stroke width per icon; change the size token instead

---

## Sizes

| Token | Size | Use |
|---|---|---|
| `icon/size/xs` | 14 | Vote arrows, inline with `Number - 04` |
| `icon/size/sm` | 16 | Inside buttons |
| `icon/size/md` | 18 | Default — nav, rows, top bar |
| `icon/size/lg` | 22 | Brand mark area, empty states |

---

## Set

| Id | Meaning |
|---|---|
| `i-play` | Simulate, start |
| `i-book` | Training |
| `i-layers` | Scenarios |
| `i-chart` | Progress |
| `i-chat` | Community |
| `i-users` | Friends |
| `i-user` | Profile |
| `i-gear` | Settings |
| `i-help` | Support |
| `i-bell` | Notifications |
| `i-star` | Favourite |
| `i-menu` | Open navigation |
| `i-arrow` | Continue, go |
| `i-up` | Upvote, collapse |
| `i-tower` | Tower, airport |

`tl-mark` is the logo, not an icon. It keeps its brand colors.

---

## Color

Icons consume semantic color tokens through `currentColor` — never raw palette values.

| Token | Use |
|---|---|
| `Icon Primary` | Default, next to Primary Text |
| `Icon Secondary` | Nav and row icons |
| `Icon Muted` | Chevrons, metadata |
| `Action Primary Text` | Icons inside Primary buttons |
| `Action Live Text` | Icons inside the Live button |
| State foregrounds | Status icons (live, calling, conflict) |

---

## Base CSS

```css
.i {
  width: 18px;
  height: 18px;
  flex: none;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}
.btn .i { width: 16px; height: 16px; }
```

---

## Rules

- Use the Towerline set exclusively — don't mix icon libraries or paste one-off SVGs
- New icons follow the drawing spec: 24 grid, 1.6 stroke, round caps, no fill
- Filled icons are reserved for active or selected states
- Reference icons by symbol id
- Don't rely on an icon alone for meaning — always pair with a label or `aria-label`
