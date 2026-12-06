## Space

T-shirt sizing scale on a **4px base**. Towerline is a dense, data-heavy console, so the small end of the scale has more steps than a marketing system would: 4, 8 and 12 carry most of the rhythm inside rows, strips and controls. Above 16 the steps grow about 1.5× each time (24, 32, 48, 64) and are used to separate groups and sections.

| Token | Value | Step | Code | Figma |
|---|---|---|---|---|
| Spacing - none | 0 | — | `0` | — |
| Spacing - XXS | 4 | base | `--tl-s1` | `Spacing/XXS` |
| Spacing - XS | 8 | ×2 | `--tl-s2` | `Spacing/XS` |
| Spacing - S | 12 | +4 | `--tl-s3` | `Spacing/S` |
| Spacing - M | 16 | +4 | `--tl-s4` | `Spacing/M` |
| Spacing - L | 24 | ×1.5 | `--tl-s5` | `Spacing/L` |
| Spacing - XL | 32 | ×1.33 | `--tl-s6` | `Spacing/XL` |
| Spacing - XXL | 48 | ×1.5 | `--tl-s7` | `Spacing/XXL` |
| Spacing - XXXL | 64 | ×1.33 | `--tl-s8` | `Spacing/XXXL` |

### Where each step is used
| Token | Typical use |
|---|---|
| XXS (4) | Icon ↔ label in chips, gap between stacked mono lines, meter segments |
| XS (8) | Label ↔ input, button icon ↔ text, page top padding |
| S (12) | Row vertical padding, control horizontal padding, small button padding |
| M (16) | Button horizontal padding, mobile page margin, card padding |
| L (24) | Row key ↔ value column gap, sidebar padding, gaps between cards |
| XL (32) | Desktop page margin, mobile section gap, two-column gutter |
| XXL (48) | Desktop section gap, settings nav ↔ content |
| XXXL (64) | Page bottom padding, the largest break on a screen |

**Rules**
- Use for padding, margin and gap — never custom values
- `XXS/XS/S` for intra-component rhythm (label ↔ input, icon ↔ text, row padding)
- `M/L` for component-to-component spacing
- `XL+` for section breaks and layout-level structure
- If a value between two steps feels right, use the nearer token and adjust the surrounding spacing to match — don't introduce `20` or `40`
- Rows separated by hairlines are the default container. Prefer a `Border Subtle` hairline and `S` padding over a boxed card
