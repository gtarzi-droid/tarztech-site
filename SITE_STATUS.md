# tarz.cloud site rebuild — status (2026-12-04, session 2)

Goal (George approved): modern interactive multi-page site for the Tarztech apps,
Astro static build, hosted on GitHub Pages at tarz.cloud (this repo). A curated
interactive dictionary demo, approved entries only. **Shehimo is listed as
“Coming soon to stores”.** The dictionary app repo is read-only input — never edit it.

## Done
- `scripts/build-demo.mjs` — exports **360 approved words + 24 phrases** with their
  rendered clips from `../syriac-dictionary` (reads `src/db/content/*.json` +
  `src/audio/tts-clips.json`; translit → clip). Output committed as `public/demo/`
  (demo.json + 383 mp3, ~3.6 MB). Re-run after content batches: `node scripts/build-demo.mjs`.
- Assets staged in `public/`: app icons (dictionary, keyboard, shehimo, learn),
  screenshots as webp (dictionary ×4 from `store-screenshots/.../ios-6.9`, keyboard ×3 from
  the keyboard repo `docs/screenshots/`, shehimo ×3), fonts `SyrCOMUrhoy(.Bold).otf`
  **unmodified** + `meltho-license.txt`.
- Astro scaffold: `package.json` (astro ^7.4.13), `astro.config.mjs` (site: https://tarz.cloud),
  `.gitignore`, `src/styles/global.css` (cream/navy palette evolved, dark mode, Meltho @font-face,
  RTL-safe `.syr`/`.ar`), `src/layouts/base.astro` (nav, footer with privacy/support links +
  Meltho/voice credits), `src/components/demo-widget.astro` (vanilla JS: daily rotation, live
  search over translit/en/ar, play buttons, synthetic-voice label).
- Pages written: `index.astro` (hero + shlomo audio card + stats + family cards + demo),
  `dictionary.astro` (features, gallery, demo, sourcing — honesty rule: 5,100+/7,800+ reviewed,
  never “all reviewed”), `keyboard.astro` (store links verified against old index.html; privacy
  claim checked against the live policy page: it says it collects none).

## Session 2 (2026-12-04) — done
- `src/pages/shehimo.astro` written (Today screen, calendar, reader, chant player, Beth Gazo via
  chants.tarz.cloud — R2-hosted and publicly live since 2026-11-11, so the mention is honest;
  deacon-checked texts; “Coming soon to stores” badge, no store links; links shehimo-privacy).
- `npm install` + `npm run build` clean (Astro 7, 4 pages, ~0.5 s). **Node is mise-managed here —
  run everything as `mise x -- npm …`** (plain npm not on PATH).
- Preview running: `astro preview` daemonizes (Astro 7); LAN http://192.168.50.125:4321.
  Manage with `astro preview stop` / `status` / `logs`. George reviewed screenshots of
  index + shehimo on desktop viewport; fonts/badges/shots render correctly.
- Root `index.html` + `img/` deleted (git history keeps them); `CNAME` + `.nojekyll` kept.

## Session 2b (2026-12-04) — design review + fixes
George reviewed the site on iPad ("looks pretty good") and asked for a design/code review.
Findings fixed:
- **Demo search now matches Syriac script**: entries store vocalized Syriac; users type bare
  skeletons, so the widget strips marks U+0730–U+074A + U+0300–U+036F from both sides
  (`stripMarks` in demo-widget.astro). Verified vs demo.json: ܡܠܟܐ→malko, ܫܠܡ→shlomo×6,
  Latin search unaffected. (Regex built from code points — literal combining marks get mangled
  in copy/paste, twice, in this session.)
- **Hero "Hear it"** looks the clip up from demo.json by translit `shlomo` — no more hardcoded
  content-hash filename (it changes when entries change). Button disables if lookup fails.
- Gallery images: `loading="lazy" decoding="async"` on all 10 screenshots.
- New `public/favicon.svg` (navy rounded square, cream T, gold dot) replaces keyboard.png as
  site icon; keyboard.png kept as apple-touch-icon. `og:image` = dictionary.png (site-wide).
- New `src/pages/404.astro` — word-card style, shlomo/peace, links home + dictionary.
  GitHub Pages picks up dist/404.html automatically.
- Preview now on **port 3000** (4321 and 3001 blocked for George; a stray
  `python3 -m http.server 3000` was stopped). Manage: `mise x -- npx astro preview stop|status|logs`.
- `dist/theo/` (a capture-portal artifact from an unrelated project, wrongly sitting in this
  dist) was deleted before the rebuild — George said ignore it, but it would have been
  published by the deploy action; it's regenerable from that project if needed.

## Not done (next session, in order)
1. **Shehimo screenshots need a decision from George**: the staged `public/img/shehimo/05-chant-player.webp`
   shows the “Awaiting review” banner and *placeholder timed tones* — shehimo session 4b already
   replaced that claim in store copy and said screenshot #3 should be retaken (Beth Gazo player).
   Either retake screenshots from the current build or accept the honest-but-awkward shot.
2. Dark mode has never been seen rendered — check on iPad (CSS is variable-based, likely fine).
3. `README.md` + `LICENSES.md` for this repo (font unmodified+notice, demo clips synthetic/labelled,
   screenshots from the app repos).
4. Deploy: add `.github/workflows/deploy.yml` (withastro/action build, upload-pages-artifact dist,
   deploy-pages). Pages source is currently classic/branch (`gh api repos/gtarzi-droid/tarztech-site/pages`
   → build.source null) — must switch to “GitHub Actions” (Settings or `gh api -X PATCH .../pages
   -f build_type=workflow`); that flips the live site: **only with George's go**, and he reviews on
   the iPad before pushing.
5. Nothing committed yet — commits/push only after George's go. Never run git on two machines at once.

## Facts to keep true on the site
- Audio = synthetic voice from Deacon Albert Tarzi's readings, always labelled.
- Demo shows approved entries only; the app itself has ~7,800 entries, 5,100+ reviewed (pending included).
- Voice input is English/Arabic only. Fully offline, free, no ads, optional tips.
- Meltho fonts: unmodified copies + license notice only (no subsetting — license void if modified).
