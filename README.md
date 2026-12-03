# Akoll Bet — X50 V5 repair bundle

## Files
- `index.html` — lightweight entry point.
- `core.html` — original user-supplied application, preserved intact.
- `x49-historical-core.js` — read-only archive drawer for the existing IndexedDB and local backup keys.
- `x49-2hr-performance.js` — two-hour archive bridge/shortcut; the primary two-hour generator and performance logic remain in `core.html`.
- `x49-2hr-performance.css` — extracted accumulator styling from the supplied HTML.
- `x49-accumulator-studio.html` — read-only two-hour archive viewer with JSON export.
- `netlify.toml` — static publish configuration.

## Deploy
Publish the repository root on Netlify. No build command is required. Keep `.netlify/` out of Git.

## Data safety
`core.html` is copied from the supplied `AKOLL_BET_X50_V5.html` without editing its application logic or embedded datasets. The new archive viewers are read-only and do not overwrite saved predictions or scores.
