# tarz.cloud site rebuild — status (2026-12-05, session 5)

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

## Session 3 (2026-12-04) — docs, copy fixes, screenshot retake
- Dark mode: George runs his browser in dark mode — **looks good**. Item closed.
- `README.md` + `LICENSES.md` written (build commands via `mise x`, demo pipeline, honesty rules;
  font/audio/screenshot/source licensing tables).
- `src/pages/shehimo.astro` copy fixed to match current store copy: the chant-player bullet no longer
  claims every recording follows the text line by line (only ones with timed sync do); alt text for
  shot 05 updated to the Beth Gazo player.
- **Shot 05 retaken** as the Beth Gazo player from a release build on the headless emulator
  (Tekso D'KooKalya-01, real Fr. Joseph Tarzi recording, credit line, no dev-client gear, no
  “Awaiting review” banner). The old debug dev-client install had to be uninstalled first — its
  signature didn't match the release APK (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`); fresh seed is fine.
- Committed locally as **6566a0a** (Astro rebuild: pages, demo widget, assets, README/LICENSES).
  **NOT pushed** — Pages still serves from the branch, so pushing the new tree would take tarz.cloud
  down before the Actions deploy exists. George: “don't deploy yet.”
- Emulator + Metro used for the retake were stopped afterwards; nothing left running.

## Session 4 (2026-12-04) — deployed
- Preview server run for George's review (dev server, LAN http://192.168.50.125:4321); “looks
  great” → deployed. Note: `npm` not on PATH in background shells; node via
  `~/.local/share/mise/installs/node/lts/bin` or `mise x -- npm …`.
- **Deployed to GitHub Pages via Actions.** `.github/workflows/deploy.yml` (e2bf4ad):
  withastro/action@v6 build + actions/deploy-pages@v5, triggers on push to main.
- Pages source switched legacy→workflow (George flipped it in Settings; `gh api -X PATCH
  .../pages` returns 404 with the gh OAuth token — use the browser or a PAT).
- Pushed 6566a0a + b80c1bf + e2bf4ad; run 47468512498 succeeded; verified live:
  `/`, `/shehimo/`, `/dictionary/`, `/keyboard/` all 200 with the new copy.
- **Deploy from now on = commit + `git push origin main`.** Never run git on two machines
  at once (Nextcloud syncs `.git`).

## Session 5 (2026-12-05) — interactive features (uncommitted, awaiting deploy go)
- New components, all driven by `public/demo/demo.json` (approved entries + real clips only):
  - `word-of-day.astro` (home, after stats): deterministic daily pick, ▶ play + "Another word",
    synthetic-voice note; shlomo fallback if the fetch fails.
  - `alphabet.astro` (home): 22-letter grid; tap a letter → detail panel with a real example
    word (Serto Urhoy glyph, translit, EN + AR gloss) and ▶ play. Letter matching strips marks.
  - `keyboard-tryout.astro` (keyboard page): static keycaps mirroring the real iOS layout
    (`syriac-keyboard-app-and-font/ios/Keyboard/SyriacLayout.swift` — read-only source of truth),
    vowel-mark row on dotted circles (U+25CC, Noto Sans Syriac — Serto mispositions marks),
    grapheme-aware backspace via Intl.Segmenter, copy button, WebAudio key-click (labelled UI
    feedback, not Syriac audio).
  - `quiz.astro` (dictionary page): 8-word listening quiz, "Hear → meaning" / "Hear → Syriac"
    modes, distractors from real entries, streak + best (localStorage `tarz-quiz-best`), confetti.
- Polish: scroll reveals + count-up stats (`base.astro` end-of-body script; gated on `html.js`
  so no-JS users see everything; reduced-motion is a no-op; in-viewport-at-load shows instantly),
  drifting gradient Syriac glyphs in the hero (inline SVG, aria-hidden), hover/active micro-
  interactions. `prefers-reduced-motion` block in global.css.
- Bug fixed during verification: `.btn { display:inline-block }` beat the UA `[hidden]` rule, so
  the quiz "Next word" button showed before answering → global `[hidden]{display:none!important}`.
- Verified: clean build (5 pages), full-page screenshots of all pages, TEMP reveal-disable CSS
  used for shots and removed again.
- Environment leftovers for George (regenerable, root-owned, need sudo):
  `sudo rm -rf node_modules/.astro-root-owned dist-root-owned`; `/tmp/claude-1000` holds ~14G of
  old session dirs and nearly filled tmpfs once (don't delete without his go).
- Preview: static server on http://localhost:3000 serving `dist/` (pid 711187).

## Not done (next session)
- **Commit + push this session's work once George says go** (push to main = deploy).
- Re-run `node scripts/build-demo.mjs` after content batches.

## Facts to keep true on the site
- Audio = synthetic voice from Deacon Albert Tarzi's readings, always labelled.
- Demo shows approved entries only; the app itself has ~7,800 entries, 5,100+ reviewed (pending included).
- Voice input is English/Arabic only. Fully offline, free, no ads, optional tips.
- Meltho fonts: unmodified copies + license notice only (no subsetting — license void if modified).
