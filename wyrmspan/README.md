# Wyrmspan card & tile images

382 JPGs rendered from the card data and React card components of
[`navarog/wyrmsearch`](https://github.com/navarog/wyrmsearch) at commit
`fe97b81` (2026-12-05). The site renders cards in the browser; each image
here is a screenshot of one card/tile element at 900 px slot width
(≈400 DPI at the physical 57 × 87 mm card size) on a plain white ground.

## Layout

| Folder | Contents | Count | Size |
|---|---|---|---|
| `dragons/` | `dragon-###-<name>.jpg` | 263 | 902 × 1376/1377 |
| `caves/` | `cave-###.jpg` | 100 | 902 × 903 |
| `tiles/` | `guild-<name>.jpg` | 8 | 900 × 567–841 |
| `tiles/` | `objective-<name>.jpg` | 11 | 810 × 811 |

`manifest.json` maps every file to its type, number, name, expansion and
pixel size.

## Important: dragon artwork

The `wyrmsearch` repository does **not** contain the publisher's painted
card art. On the site, the dragon's art area holds a grey silhouette (or is
empty when no silhouette exists). These exports reproduce that:

- **229 of 263** dragons have a grey silhouette.
- **34** dragons have an empty art area.
- Cave cards, guild tiles and objective tiles are complete, since they are
  built from text, icons and backgrounds.

If you need the retail painted artwork, it is not obtainable from this
repository and is not part of this export.

## Regenerating

The pipeline used was:

1. Clone `https://github.com/navarog/wyrmsearch`.
2. `npm ci && npm run build`.
3. Serve the build under `/wyrmsearch/` and use Playwright (Chromium) to
   widen every card slot to 900 px, load all 382 entries, wait for fonts and
   images, then screenshot each `.dragon-card`, `.cave-card`, `.guild-tile`
   and `.objective-tile` as JPEG (quality 95).

The export script is `/tmp/opencode/wyrmsearch/scripts/export-cards.mjs` in
the build environment where these assets were generated.
