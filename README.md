# tarz.cloud — Tarztech organization site

Static marketing site for the Tarztech apps (Syriac Dictionary, Syriac Keyboard,
Shehimo, Learn Syriac), built with [Astro](https://astro.dev) and hosted on
GitHub Pages at <https://tarz.cloud>.

## Build

Node is mise-managed in this repo — run everything through `mise x`:

```sh
mise x -- npm install        # once
mise x -- npm run build      # → dist/
mise x -- npm run preview    # local preview; use port 3000 (4321/3001 blocked)
```

The interactive dictionary demo is **generated**, not hand-written:

```sh
mise x -- node scripts/build-demo.mjs   # → public/demo/{demo.json,audio/*.mp3}
```

It exports the approved words + phrases and their rendered clips from the
sibling `../syriac-dictionary` repo (read-only input — never edit it). Re-run
after any content batch lands in the dictionary.

## Layout

- `src/pages/` — one page per app + 404; `src/layouts/base.astro` (nav/footer),
  `src/components/demo-widget.astro` (vanilla JS search + playback).
- `src/styles/global.css` — palette, dark mode, Meltho `@font-face`, RTL rules.
- `public/` — fonts (unmodified Meltho + license), app icons, store screenshots
  (webp), `demo/` generated data, `favicon.svg`.
- `scripts/build-demo.mjs` — demo exporter (see above).

## Facts that must stay true on the site

- All Syriac audio is a **synthetic voice** trained on Deacon Albert Tarzi's
  recorded readings; every player labels it.
- The demo shows **approved entries only**. The dictionary app itself has
  ~7,800 entries, 5,100+ reviewed (pending included) — never claim "all
  reviewed".
- Shehimo is "Coming soon to stores" — no store links until it ships.
- Meltho fonts ship **unmodified** with their license notice; the license is
  void if the files are altered.

## Deployment

GitHub Pages, deployed via GitHub Actions (`.github/workflows/deploy.yml`,
withastro/action build + deploy-pages). Pages source is "GitHub Actions" —
deploying is just `git push origin main`; the workflow builds `dist/` and
publishes it to tarz.cloud.

See `LICENSES.md` for font/audio/screenshot credits, and `SITE_STATUS.md` for
working state.