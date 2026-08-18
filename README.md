# PZ Crop Calendar

Static, single-file month-by-month planting calendar for Project Zomboid Build 42 crops.
Data merged from the [PZwiki Agriculture crop table](https://pzwiki.net/wiki/Agriculture#Crop_table)
(page last edited 12 Aug 2026, tagged for build 42.18.0).

## Contents

```
pz-crop-calendar/
└── index.html   # everything — markup, CSS, data, JS. No build step, no dependencies.
```

## Features

- One row per crop, one column per month; coloured bars span planting season,
  best months, poor months and bad months (precedence: bad > best > poor > planting).
- Sortable `Crop`, `Cat`, `Min water` and `Growth (d)` columns.
- Click any month header to show only crops plantable that month, ordered
  best month → plain planting season → poor month. Click again (or press `Esc`)
  to clear. No month is filtered by default.
- Hardiness toggles (`❄ BM A S F`) under the `Hardy` header narrow the list to
  crops with *all* the selected traits; combines with the month filter.
- Text filter, sticky header and sticky crop column, icy shading on the winter
  months (Dec–Feb), hardiness badges (cold hardy, bad-month hardy level,
  aphid/slug/fly immunity), and a full legend for season colours, V/H categories
  and hardiness badges. `Esc` or the Clear button resets month + trait filters.

## Deploy to Cloudflare Pages

Direct upload of this directory — `index.html` is already at the root:

```bash
npx wrangler pages deploy pz-crop-calendar --project-name pz-crop-calendar
```

Or connect the repo in the Cloudflare dashboard with build command empty and
output directory set to `pz-crop-calendar`.

## Where the data comes from

Two layers:

1. **Bundled snapshot** — the `CROPS` array in `index.html`. Renders instantly,
   works offline, and is what you see if anything below fails.
2. **Live wiki fetch** — on load the page calls the MediaWiki API
   (`pzwiki.net/w/api.php?action=parse&page=Agriculture&prop=wikitext|revid`),
   parses the crop wikitable and swaps the data in. The API sends
   `Access-Control-Allow-Origin: *`, so this works straight from the browser
   with no proxy or Worker.

The swap only happens if the parse yields at least 40 valid rows, so a
malformed wiki edit leaves the snapshot in place. Results are cached in
`localStorage` for 24 h. The byline under the title reports which layer is in
use, the wiki revision id, and offers a refresh link that bypasses the cache.

The parser was checked against the live page and reproduces all 55 rows of the
bundled snapshot exactly, including the `[[File:UI_Tick.png]]` columns.

## Updating the data

The live fetch keeps itself current, so this is only needed to refresh the
offline fallback. Snapshot rows live in the `CROPS` array near the top of the
`<script>` block, in the same order and wording as the wiki table:

```js
["Barley","Vegetable",30,108,"Aug-Oct","Jun, July","Sept","Oct",{c:1}],
//  name    category  water days planting   bad      best  poor  traits
```

Month strings accept `"Aug-Oct"`, `"Oct to Mar"` (wraps past December),
`"Jun, July"` or `""`. Traits: `c` cold hardy, `b` bad-month hardy level,
`a` aphid proof, `s` slug proof, `f` fly proof.
