# GC MIX — Design Tokens

Source of truth for the color system in `index.html` (`:root` block). Promote new colors here before using them inline; recurring literals have been migrated to tokens.

## Palette

### Brand (navy)

| Token | Value | Usage |
|---|---|---|
| `--y` | `#1c3572` | Primary brand: buttons, strip, stats band, selection, icon color |
| `--y2` | `#7ea0e6` | Accent on dark: `h1 em`, card category arrow |
| `--y-hover` | `#2a4b92` | Primary button hover |
| `--navy-dark` | `#152a5e` | Topbar background |
| `--navy-deep` | `#0f2049` | Topbar bottom border |
| `--navy-hover` | `#172554` | Card category bar hover |

### Neutrals (ink & surfaces)

| Token | Value | Usage |
|---|---|---|
| `--ink` | `#0b0e13` | Body text, card category bar background |
| `--ink-dark` | `#0b0f16` | Dark surfaces: hero fallback, footer |
| `--muted` | `#5c6470` | Secondary text (leads, small print, tab sublabels) — 5.98:1 on white |
| `--pale` | `#f1f4f8` | Pale section background, map background |
| `--surface` | `#ffffff` | White surfaces |

### Borders

| Token | Value | Usage | Contrast on white |
|---|---|---|---|
| `--border` | `#e3e7ee` | Decorative dividers (header, map head) | decorative — exempt |
| `--border-soft` | `#dfe4ec` | Subtle dividers (FAQ rows, photo placeholder) | decorative — exempt |
| `--border-input` | `#7d8698` | **Control boundaries**: inputs, textarea, location tabs (WCAG 1.4.11 ≥3:1) | 3.66:1 |
| `--border-field-hover` | `#4d6bb0` | Location-tab hover border | 5.19:1 |

### Text on dark

| Token | Value | Usage |
|---|---|---|
| `--text-on-dark` | `#d5def0` | Topbar text |
| `--text-on-dark-muted` | `#c2cad6` | Footer body text |

### Feedback & states

| Token | Value | Usage | Contrast on white |
|---|---|---|---|
| `--focus` | `#4d76c4` | Global `:focus-visible` outline | 4.46:1 |
| `--focus-hero` | `#b9cdf7` | Focus outline on the dark hero | — |
| `--focus-footer` | `#9db9f5` | Focus outline in the footer | — |
| `--err` | `#b3261e` | Form validation error text | 6.54:1 |
| `--wpp` | `#16a34a` | WhatsApp float background — deepened from brand `#25d366` so the white glyph clears 3:1 | 3.30:1 (white glyph) |
| `--wpp-focus` | `#128c7e` | WhatsApp float focus outline (≥3:1 on white) | 4.13:1 |

## Rules

1. **Control borders ≥3:1** on their background (WCAG 1.4.11). Decorative dividers may stay lighter (`--border`, `--border-soft`).
2. **Focus indicators ≥3:1** against the adjacent background; override per-section (`--focus-hero`, `--focus-footer`) when the surface changes.
3. **Body/secondary text ≥4.5:1** (`--ink` on white = 18.9:1, `--muted` = 5.98:1).
4. New recurring colors get a token here first; one-off alpha overlays (e.g. `#ffffff33` dividers on navy) may stay inline.

## Typography

- **Barlow** (400, 600, 700, 800) — body and UI. Weights 500/900 removed (unused).
- **Barlow Condensed** (600, 700, 800) — display headings (`h1`, `h2`, `.stat strong`, `.cat b`), uppercase.
- Scale is **rem-based** (root 16px) so text-only browser settings scale text; `clamp()` on display sizes (vw keeps them fluid). `text-wrap: balance` on headings, `text-wrap: pretty` on `.lead`.

## Motion

- Reveal: 0.65s `cubic-bezier(.22,1,.36,1)`, opt-in via `.reveal-ready` (no-JS safe).
- WhatsApp pulse: 3 entrance cycles then stops (`wpp-pulse`, 2s ease-out ×3) — never infinite at rest.
- `prefers-reduced-motion`: transitions removed (state changes stay instant), reveals shown, pulse off, smooth scroll → `auto`, hero video never starts (poster shown).

## Hero media

- One `<video>` on every breakpoint (WebM + MP4; desktop ~355/408 KB, mobile ~204/209 KB), `preload="none"` with a `poster`: it plays **once** (no `loop`) when the hero enters the viewport via `IntersectionObserver` and rests on the final frame (truck parked). Pauses when the hero leaves the viewport or the tab hides; never starts under `prefers-reduced-motion` or save-data/2G.
- Static `poster` + `.heroimg` cover the interim and any failure; no-JS shows the poster.
- Cost: was ~95 requests / 2.18 MB per visit; now 1 request.
