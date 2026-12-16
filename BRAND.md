# Ionly brand reference

The standing source of truth for Ionly's color palette and icon, for both
this repo (the app) and the `Ionly Website` repo (the marketing site). Read
this before changing a color or the icon in either project. The two repos
each keep their own copy of this file (no cross-repo include mechanism
exists); update both together when something here changes.

## Icon
Source artwork: `packaging/icon-1024.png` (1024×1024). Exported copies:
- `ionly/static/icon.png` (256×256) — in-app logo/wordmark badge
- macOS `.icns`, generated at build time by `packaging/build_mac.sh` from
  `icon-1024.png` via `sips`/`iconutil` (see its "Building the app icon" step)
- Website: `Ionly Website/assets/icon.png` (512×512) and `assets/icon.svg`
  (a hand-drawn flat vector matching the PNG, for crisp small sizes)

Design: a rounded-square Evergreen shell, a white rounded "i" stem, and an
Aquamarine circle with a dark Evergreen checkmark. Flat colors only — no
gradients, no drop shadows, no rotation (an earlier placeholder icon used
a green gradient and a lime circle; that's retired).

## Color tokens
Five colors, used as the default across both projects. Other colors (red
for errors, yellow for warnings, the app's per-file-type tile tints) are
fine where the brand palette doesn't apply — the five below are the rule,
not the only colors that may ever appear.

| Name | Hex | Role |
|---|---|---|
| White | `#FFFFFF` | Light-mode card/surface background; dark-mode heading emphasis |
| White Smoke | `#F5F5F6` | Light-mode page background; dark-mode body text |
| Mint Cream | `#E6EFEC` | Light-mode highlight/tint background (badges, selected state) |
| Aquamarine | `#75DEB5` | Theme-invariant accent — small details only: dots, small icons, links, checkmarks. Never body text on a light background (only 1.5:1 contrast there) |
| Evergreen | `#142822` | Light-mode buttons/headings/body text; dark-mode **secondary** background — a deliberate contrast block, used rarely/only when needed (e.g. the website's fixed panel), never the page background |

Dark mode's **primary** background is a neutral `#252525` (not a brand
color — a plain dark gray, same role as `#F5F5F6` in light mode). Evergreen
is the secondary/occasional dark background only — this was corrected in
round 10 after an initial pass wrongly made Evergreen the primary dark
background everywhere; see History below.

### Derived tokens (not literal brand colors, but computed from the table
above using the same WCAG-aware mix ratios already established in the code)

**Light theme** — `ionly/static/app.css` `:root`/`[data-theme="light"]`,
website `styles.css` `:root`/`[data-theme="light"]`:
- `bg: #F5F5F6`, `surface: #FFFFFF`, `surface-2: #EBEBEF`
- `border: #E2E2E7`, `border-strong: #7C878E` (utility grays, not part of
  the 5-color system — used for dividers/input outlines where a brand color
  doesn't fit)
- `text`/`heading`: `#142822`, `muted: #62676A` (~4.7:1 on bg/surface)
- `green` (buttons): `#142822`, `green-hover: #0F1E1A`, `on-green` (button
  text): `#FFFFFF`
- `green-tint` (highlights): `#E6EFEC`
- `bright-green`/accent: `#75DEB5`

**Dark theme** — same files' `[data-theme="dark"]` blocks:
- `bg: #252525` (neutral dark gray — the primary dark background, **not**
  Evergreen), `surface: #2C2C2E`, `surface-2: #333335`
- `border: #3B3B3E`, `border-strong: #6C787F` (3.07:1 on surface, passes
  the 3:1 UI-element bar)
- `text: #F5F5F6` (14.1:1 on bg), `heading: #FFFFFF` (15.3:1 on bg),
  `muted: #A2A2A2` (6.0:1 on bg)
- `green` (buttons): `#75DEB5` — dark mode **keeps** the bright accent as
  the button color (confirmed with the user during the round-10 rebrand;
  do not switch dark-mode buttons to a light background), `green-hover:
  #8AE3C0`, `on-green` (button text): `#142822` (9.49:1 on the green button)
- `green-tint` (highlights): `#303F39`
- Evergreen `#142822` as a **background** is reserved for a rare, deliberate
  contrast block, not everyday UI chrome — today that's only the website's
  fixed `--panel-bg` (same `#142822` in both themes, by design "regardless
  of site theme"). The app has no such block currently; don't apply
  Evergreen to `--surface`/`--surface-2` or other commonly-used backgrounds.

All text pairings above are ≥4.5:1 (normal text, WCAG AA), all UI-element
pairings (borders, focus rings) are ≥3:1 — verified with a small relative-
luminance contrast script when these values were set (round 10).

## History
This exact palette/icon was introduced in round 10 (2026-12-16), replacing
a placeholder green/shield icon and a dark theme that used an unrelated
dark-gray scheme. See `CLAUDE.md`'s "Decisions, round 10" entry for the
full story of what changed and why.

The first round-10 pass made Evergreen (`#142822`) the dark-mode **page**
background everywhere. The user corrected this the same day: the primary
dark background is a neutral `#252525`; Evergreen is the secondary
background, used rarely/only when necessary (the table above and the dark
theme's token list reflect the corrected version).
