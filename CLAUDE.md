# Ionly Website — project brief

This is the marketing site for Ionly (a local, password-protected,
multi-user file vault for macOS — the app itself lives in the sibling
`Ionly` repo, packaged separately). Static HTML/CSS/JS, no build step,
deployed from the `jadigitally/ionly-website` GitHub repo (public).

## Brand
Colors and the icon are defined in [BRAND.md](BRAND.md) — read it before
touching either. It's a copy of the same file in the `Ionly` app repo
(kept in sync manually; no cross-repo include mechanism exists), since the
site and the app share one brand.

## Design
`styles.css` keeps light/dark tokens as CSS custom properties, overridable
either by the OS (`prefers-color-scheme`) or by the header's manual theme
toggle (`:root[data-theme="light|dark"]`, written by `theme.js` to
`localStorage` key `ionly-theme`). Both paths are kept in sync by hand —
when changing one dark-mode block, change the other too.

## English only
Every string on the site is in English. No Finnish anywhere.
