# AGENTS.md

Notes for agents working in this repo.

## Rules

### Font selection

Use Vercel's **Geist** typeface family for all typography in this repo's web pages:

- `Geist` (Sans): display and headings.
- `Geist Mono`: body copy, labels, metadata, and code.
- Load both from Google Fonts:
  `https://fonts.googleapis.com/css2?family=Geist:wght@100..900&family=Geist+Mono:wght@100..900&display=swap`
- Fallback stacks: `-apple-system, "Helvetica Neue", Arial, sans-serif` for Geist;
  `ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace` for Geist Mono.
- Do not substitute Inter, Roboto, system-ui, or other default typefaces.
- Geist has no italic face. Emphasize with weight contrast (e.g. 580 vs 270), never `font-style: italic`.
- `Geist Pixel` is on Google Fonts (one weight, dot shapes via the `ELSH` axis) and is for decorative display only. `Geist Serif` is not on Google Fonts yet; if a page needs it, load it via the `geist` npm package or embed woff2 files.

### Theme

- Pages follow the device's light/dark setting (`prefers-color-scheme`) by default.
- A manual toggle may override the system setting. The override is persisted in `localStorage` and must be reversible back to auto (cycle: override, override, auto).