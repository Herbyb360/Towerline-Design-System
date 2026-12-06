## Typography

Towerline's typography system expresses **the calm precision of a control tower: loud labels, quiet sentences and exact data**. Three faces each do one job. A condensed display face names things the way signage in a tower cab does. A plain grotesk carries everything the user reads. A monospace carries everything the user hears on the radio.

**Display (Barlow Condensed)** is used for page titles, section headers, airport codes and large stats. It is always Bold and always uppercase, except stats. Its narrow width fits long names like "SCOTTSDALE GROUND" into tight headers. Barlow Condensed stands in for the condensed face on the original sign-in screen.

**Primary Sans-Serif (IBM Plex Sans)** is used for all interface copy: body text, buttons, navigation and form labels. It is plain and neutral, so the display face and the data can do the talking.

**Secondary Mono (IBM Plex Mono)** is the simulator's face. It is used for every callsign, frequency, runway, METAR, time, score and key label. Fixed-width digits keep columns of data aligned, and the face reads like a radio log.

### Font families
| Token | Value | Fallback | Usage |
|---|---|---|---|
| `font/family/display` | Barlow Condensed | "Arial Narrow", Arial, sans-serif | Headings, airport codes, big stats |
| `font/family/base` | IBM Plex Sans | system-ui, -apple-system, "Segoe UI", sans-serif | All UI copy: body, buttons, links, nav |
| `font/family/mono` | IBM Plex Mono | ui-monospace, Menlo, Consolas, monospace | Callsigns, frequencies, METAR, scores, data keys |

Code: `--tl-display`, `--tl-body`, `--tl-mono`. Load weights Barlow Condensed 600/700, IBM Plex Sans 400/500/600 and IBM Plex Mono 400/500/600 from Google Fonts.

### Heading
All headings: Barlow Condensed, Bold, uppercase.

| Token | Font | Weight | Size | Line height | Letter spacing | Used for |
|---|---|---|---|---|---|---|
| `Heading - 01` | Barlow Condensed | Bold | 84 | 86% | 0.5% | Hero lines on the first screen, the debrief score |
| `Heading - 02` | Barlow Condensed | Bold | 72 | 90% | 0.5% | Onboarding questions |
| `Heading - 03` | Barlow Condensed | Bold | 48 | 95% | 0.5% | Page titles (`h1`) |
| `Heading - 04` | Barlow Condensed | Bold | 32 | 100% | 1% | Airport codes (KSDL), card titles |
| `Heading - 05` | Barlow Condensed | Bold | 24 | 100% | 2% | Section headers (`h2`) |

### Body
| Token | Font | Weight | Size | Line height | Letter spacing | Used for |
|---|---|---|---|---|---|---|
| `Body - 01` | IBM Plex Sans | Regular | 19 | 145% | 0 | Lead paragraphs under a page title |
| `Body - 02` | IBM Plex Sans | Regular | 16 | 155% | 0 | Default body copy, form values |
| `Body - 03` | IBM Plex Sans | Regular | 14 | 150% | 0 | Table cells, row copy, hints |

### Interactive
Shared scale for buttons, links and navigation.

| Token | Font | Weight | Size | Line height | Letter spacing | Used for |
|---|---|---|---|---|---|---|
| `Interactive - 01` | IBM Plex Sans | SemiBold | 15 | 100% | 0 | Default buttons, option cards |
| `Interactive - 02` | IBM Plex Sans | SemiBold | 13 | 100% | 0 | Small buttons, inline actions |
| `Interactive - 03` | IBM Plex Sans | Medium | 15 | 100% | 0 | Sidebar navigation, tabs |

### Number
Mono data and stats. Use for anything a controller would read off a screen or hear on the radio.

| Token | Font | Weight | Size | Line height | Letter spacing | Used for |
|---|---|---|---|---|---|---|
| `Number - 01` | Barlow Condensed | Bold | 28 | 100% | 0 | Big stats (hours, scores, streaks), tabular figures |
| `Number - 02` | IBM Plex Mono | SemiBold | 13 | 130% | 0 | Emphasised data: your callsign, handle, points |
| `Number - 03` | IBM Plex Mono | Regular | 13 | 145% | 0 | Radio log lines, frequencies, chips |
| `Number - 04` | IBM Plex Mono | Regular | 12 | 140% | 0 | METAR, airport facts, timestamps |

### Eyebrow
| Token | Font | Weight | Size | Line height | Letter spacing | Case | Used for |
|---|---|---|---|---|---|---|---|
| `Eyebrow - 01` | IBM Plex Mono | Medium | 11 | 100% | 8% | Uppercase | Kickers, data keys, table headers, tags |

### Brand (logo only)
| Token | Font | Weight | Size | Letter spacing | Case | Used for |
|---|---|---|---|---|---|---|
| `Brand - Wordmark` | General Sans (Plex Sans in Figma) | Medium | 16 | 22% | Uppercase | "TOWERLINE" in the lockup |
| `Brand - Sub` | General Sans (Plex Sans in Figma) | Medium | 8 | 24% | Uppercase | "ATC SIMULATOR" sub-line |

### Figma styles
Figma text styles use the same names with a slash: `Heading/01`, `Body/02`, `Interactive/01`, `Number/03`, `Eyebrow/01`, `Brand/Wordmark`.

### Rules
- Use predefined text styles only — no raw sizes or weights in components
- Headings are always Barlow Condensed Bold and uppercase. Never set body copy in the display face
- Use `Number` styles for every callsign, frequency, runway, time, score and amount — never Body. Turn on tabular figures for columns
- Use `Eyebrow - 01` for keys and table headers; it is the only uppercase Plex style
- Sentence case everywhere else: buttons, labels, headings in the source text (uppercase is applied by the style)
- Limit a screen to one `Heading - 01`/`02`/`03`, then `Heading - 05` for sections
- Don't override line height unless necessary
