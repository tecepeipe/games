# Card art assets

This folder is Vite's `publicDir` (`assets/`), so files here are copied to the
web root as `./cards/...` in the build and are served relatively when the game
is hosted in a subfolder (e.g. `/race4galaxy/`).

## Contents

| Path | Count | Format / size |
|---|---|---|
| `cards/<card-id>.webp` | 94 | WebP, **372 × 520**, ~14–32 KB each |
| `cards/alien-robot-scout-ship.jpg` | 1 | JPEG, **356 × 500** (the only non-WebP card image) |
| `cards/thumbs/<card-id>.webp` | 95 | WebP, **186 × 260**, ~5–15 KB each |

- Card IDs are kebab-case slugs of the English card names (e.g.
  `galactic-federation.webp`, `earths-lost-colony.webp`).
- Every one of the **95 unique base-game card definitions** (5 start worlds +
  90 game cards) has a display image and a thumbnail. The references to these
  paths are generated into `src/data/gameData.ts` as `image` and `thumb`.
- `scripts/check-data.ts` (`npm run check:data`) is the release gate: it
  verifies every card's art and thumbnail exists, checks the expected
  dimensions (372×520 art, 356×500 for the JPG, 186×260 thumbs), and requires
  a non-trivial file size. A new card or missing file fails the check.

## Provenance

- **Card definitions and power codes**: the open-source
  [`bnordli/rftg`](https://github.com/bnordli/rftg) reference engine
  (`scripts/raw/reference-engine.c`, `reference-rftg.h`), extracted into
  `scripts/raw/bnordli_base.json`. Card rules were validated against the
  official second-edition rulebook (`rules/RFTG_2e_rules.pdf`).
- **Card names, costs, VP, and art**: the public
  [Listium Race for the Galaxy card list](https://listium.com/@Marc/110983/race-for-the-galaxy-card-list)
  (`scripts/raw/listium.json`, 94 entries with Cloudinary image URLs). Card
  names/costs/VP were checked against the rulebook and the reference engine.
- **Alien Robot Scout Ship**: the one base-game card not present in the
  Listium list; its art comes from the community
  [`gspindles/rftg-cards`](https://github.com/gspindles/rftg-cards) set and is
  kept as JPEG at its native 356×500 size.
- **Processing**: downloaded images were resized to 372×520 WebP (JPEG for
  Scout Ship) and 186×260 WebP thumbnails for the gallery/hand. The art is
  fan-exported card imagery for a non-commercial, playable adaptation; all
  trademarks and illustrations belong to their respective rights holders.

## Regenerating and checking

- `node scripts/generate-data.mjs` reads `scripts/raw/bnordli_base.json` and
  `scripts/raw/listium.json` and rewrites `src/data/gameData.ts` (never edit
  the generated data by hand).
- `npm run check:data` validates the resulting card count, copy distribution
  (114 physical: 5 starts + 59 worlds + 12 six-cost developments + 38 duplicate
  non-six-cost developments = 109 deck cards), effect coverage, six-cost
  scoring tables, and all 190 image/thumbnail files.
- The web icons (`icon-512.png`, `icon-180.png`, `icon-32.png`) are generated
  from **one master drawing** by `python3 scripts/make-icons.py`; the same
  master produces the Android mipmaps in
  `android/app/src/main/res/mipmap-*/ic_launcher*.png` (48/72/96/144/192 px).
  Re-run the script after changing the icon drawing and verify the PNGs are
  non-empty.
