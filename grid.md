# Grid

Towerline is an app shell, not a marketing page, so it does not use a 12- or 16-column grid. The layout is a **fixed sidebar plus one fluid content column** with a capped reading width. Inside the column, components lay out with their own small grids (key/value rows, two-column pairs, card grids). Those always use spacing tokens for gaps.

---

## Tokens

| Breakpoint | Structure | Sidebar | Content max width | Margin | Section gap | Type |
|---|---|---|---|---|---|---|
| Desktop (1100+) | Sidebar + 1 fluid column | 240 (fixed, sticky) | 1152 (`72rem`) | 32 (`Spacing - XL`) | 48 (`Spacing - XXL`) | Stretch, centered |
| Tablet (900–1099) | Sidebar + 1 fluid column; side panels stack | 240 | 1152 | 32 | 48 | Stretch |
| Mobile (below 900) | 1 column; sidebar becomes a drawer | 272 drawer, off-canvas | Full width | 16 (`Spacing - M`) | 32 (`Spacing - XL`) | Stretch |

---

## Inner layout grids

| Pattern | Columns | Gap | Collapses |
|---|---|---|---|
| Key/value row | 192 key + fluid value | 8 / 24 | Below 900: key above value |
| Two-column pair | 1.15fr + 1fr | 32 rows / 48 columns | Below 900 (setup pair below 1200) |
| Settings | 176 nav + fluid content | 48 | Below 900: nav becomes wrapped chips |
| Airport cards | Auto-fill cards | 24 | Below 520: 1 column, map beside text |
| Facts | 4 columns | 16 | Below 520: 2 columns |

---

## Behavior

- **Stretch** — the content column fills the space next to the sidebar up to 1152, then centers
- The sidebar is the only fixed-width region. Everything else is fluid with `minmax(0, 1fr)` so long callsigns and METAR lines never push the layout wider
- On mobile the sidebar leaves the layout entirely and opens over a scrim as a 272-wide drawer
- Figma design frames: desktop 1440 wide, mobile 375 wide

---

## Rules

- Use the shell to anchor layout — don't freehand page widths
- Components consume the grid through the page container, not by setting their own outer margin
- Use `minmax(0, 1fr)` for fluid tracks so data can't overflow
- Gaps come from the spacing scale only
