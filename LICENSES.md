# Licenses & attributions

Tracking every font, audio asset, image and dependency this repo distributes.
Update whenever one is added. Mirrors the credits in `src/layouts/base.astro`.

## Fonts

| Asset | Source | License |
|---|---|---|
| `public/fonts/SyrCOMUrhoy.otf`, `SyrCOMUrhoyBold.otf` (Meltho "Serto Urhoy", designed by Fr. Joseph Tarzi) | Beth Mardutho: The Syriac Institute, <https://bethmardutho.org/meltho/> | Bigelow & Holmes–derived license ([`public/fonts/meltho-license.txt`](public/fonts/meltho-license.txt)): free use and distribution of **unmodified** copies with the notice included; plus direct permission from the designer (2026-07-04, via syriac-dictionary). Notice linked from the site footer. **Never modify the files.** |

## Audio

| Asset | Source | License / credit |
|---|---|---|
| `public/demo/audio/*.mp3` (383 clips) | rendered by the syriac-dictionary tooling with the syriac-tts voice `syc_albert-m4s3`, trained on **Deacon Albert Tarzi's** recorded readings | Project-generated; the speaker consented to its use in the apps (2026-10-03). Every player on the site labels the audio "synthetic voice"; footer credit matches. |

## Images

| Asset | Source |
|---|---|
| `public/img/dictionary/*.webp`, `public/img/keyboard/*.webp`, `public/img/shehimo/*.webp` | Store screenshots captured from the app repos (`store-screenshots/`, keyboard `docs/screenshots/`); © Tarztech, shown here as marketing material. |
| App icons (`public/img/icons/`) and `public/favicon.svg` | © Tarztech. |

## Site source

© Tarztech. All rights reserved — site code and copy are not open source.
(Open-source licensing undecided; change this line if that changes.)

## Dependencies

| Package | Version | License |
|---|---|---|
| astro | ^7.4.13 | MIT |

Build tooling only; nothing from `node_modules` is shipped in `dist/` beyond
Astro's own output.