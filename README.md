# PZ Crop Calendar

Static, single-file month-by-month planting calendar for Project Zomboid Build 42 crops.
Data merged from the [PZwiki Agriculture crop table](https://pzwiki.net/wiki/Agriculture#Crop_table)
(page last edited 12 Aug 2026, tagged for build 42.18.0).

## Contents

```text
pz-crop-calendar/
├── public/
│   └── index.html            # everything — markup, CSS, data, JS. No build step, no dependencies.
├── wrangler.toml             # Cloudflare Pages project name + output dir
└── .github/workflows/
    └── deploy.yml            # deploys public/ on every push to master
```

## Features

- One row per crop, one column per month; coloured bars span planting season
  (teal), best months (green) and poor months (amber). Bad months take the same
  bar but hollow — a red outline over a faint fill — since they are the
  largest region on the page (precedence: bad > best > poor > planting).
- Bars are hatched and knocked back where the crop is *practically too late*:
  sow on the last day of that month and it is still standing when something
  curses it. Two mechanics can end a season, and the calendar takes whichever
  lands first &mdash; a **bad month**, or **winter** if the crop isn't cold hardy.
  Growth is a plain calendar clock that winter never pauses, so cold-hardy
  Garlic sown 1 Aug really does harvest the next 29 March, while Hemp and Hops
  (240 days, not cold hardy) are cursed on 1 December from any sowing in their
  whole Aug&ndash;Oct window. Hover a hatched cell for the dates, the mechanic to
  blame, and the last day of the month that still makes it.
- Winter shading (Dec&ndash;Feb) is per row, not a solid column: the icy fill is
  drawn only for crops without cold hardiness, since those are the only ones
  winter can curse. Nine crops come through clear.
- Sortable `Crop`, `Cat`, `Min water` and `Growth (d)` columns.
- Click any month header to show only crops plantable that month, ordered
  best month → plain planting season → poor month, with too-late-to-mature
  crops sunk below each. Click again (or press `Esc`)
  to clear. No month is filtered by default.
- Hardiness toggles (`❄ BM A S F`) under the `Hardy` header narrow the list to
  crops with *all* the selected traits; combines with the month filter.
- Text filter, sticky header and sticky crop column, icy shading on the winter
  months (Dec–Feb), hardiness badges (cold hardy, bad-month hardy level,
  aphid/slug/fly immunity), and a full legend for season colours, V/H categories
  and hardiness badges. `Esc` or the Clear button resets month + trait filters.

## Deploy to Cloudflare Pages

Hosted as a Cloudflare Pages **direct upload** project — no build step, `public/`
is uploaded as-is.

Every push to `master` deploys automatically via
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). The workflow needs
two repository secrets:

| Secret | Value |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | An API token with **Cloudflare Pages: Edit** |
| `CLOUDFLARE_ACCOUNT_ID` | The Cloudflare account id |

To deploy by hand from a checkout:

```bash
CLOUDFLARE_API_TOKEN=... npx wrangler pages deploy --branch=master
```

`wrangler.toml` supplies both the project name (`pz-crop-calendar`) and the
output directory (`public`), so no flags are needed beyond the branch.

## Where the data comes from

Two layers:

The season and curse rules encoded here were verified directly against the
game's Lua in `media/lua/server/Farming/` (build 42.20.3), not just the wiki.
Two places where the wiki is inaccurate and this calendar follows the code:
both the bad-month and winter curses are re-checked **every 2 in-game hours**
for as long as the condition holds rather than firing once on day 1, and both
are gated on the plant being outdoors. Growth scheduling never consults the
season, the temperature, or cold hardiness.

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
