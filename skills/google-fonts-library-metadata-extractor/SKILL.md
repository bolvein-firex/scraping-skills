---
name: google-fonts-library-metadata-extractor
description: "Search and export Google Fonts metadata — categories, weights, variable axes, subsets, designers, popularity and icons — plus DaFont, Fontsource, Fontshare and 1001 Fonts by keyword, theme, category or author, with licenses, download stats, CSS/woff2/TTF files and detail-page fields. Output fields: source, family, category, isVariable, weights and more, as JSON rows. Use it for requests like \"Google fonts\", or a CSV/JSON export of public Google data."
---

# Google Fonts & DaFont Typeface Library Explorer

Search and export Google Fonts metadata — categories, weights, variable axes, subsets, designers, popularity and icons — plus DaFont, Fontsource, Fontshare and 1001 Fonts by keyword, theme, category or author, with licenses, download stats, CSS/woff2/TTF files and detail-page fields.

- Actor: https://apify.com/nimbryxo-studio/google-fonts-library-metadata-extractor (ID `nimbryxo-studio~google-fonts-library-metadata-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-fonts-library-metadata-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Build a font shortlist without copying pages](https://www.youtube.com/shorts/tM3zUR3niAc)

## When to use

Use this skill when the user wants:

- Google fonts
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `family`: Family
- `category`: Category
- `isVariable`: Is Variable
- `weights`: Weights
- `subsets`: Subsets
- `designers`: Designers
- `popularity`: Popularity
- `trending`: Trending
- `dateAdded`: Date Added
- `license`: License
- `googleFontsUrl`: Google Fonts Url
- `css2UrlFull`: Css2 Url Full
- `fileCount`: File Count

All 27 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byFamily | What to fetch from Google Fonts. `icons` fetches the separate Material icon metadata document once and emits icon records; it does not return font-family records. |
| `families` | array | no | ["Roboto"] | Font family names, e.g. `Roboto`, `Open Sans`, `Lora`, `Playfair Display`. Case-insensitive; `displayName` aliases and duplicates are handled. Defaults to `Roboto` when empty. |
| `category` | string | no | Sans Serif | Filter the library to a single font category. Defaults to `Sans Serif` when empty. An unknown category emits a typed `invalid_category` error record. |
| `maxItems` | integer | no | 5000 | Hard cap on records emitted per run (1-5000). Defaults to 5000 so the whole font catalog (~1,959 families) fits without truncation. |
| `search` | string | no |  | Free-text search over family, display name, category, classifications, subsets, designers, and primary script/language. |
| `subsets` | array | no | [] | Only keep families that include every listed subset, e.g. `latin`, `cyrillic`, `greek`, `vietnamese`. The synthetic `menu` subset is present on every family. |
| `designers` | array | no | [] | Only keep families whose designer/foundry list contains every listed value (case-insensitive substring match). |
| `variableOnly` | boolean | no | false | Keep only families that ship a variable font with one or more axes. |
| `colorOnly` | boolean | no | false | Keep only families with color font capabilities (COLRV0/COLRV1/OTSVG). |
| `brandOnly` | boolean | no | false | Keep only families where the upstream `isBrandFont` flag is true. In the current catalog this flag equals `isNoto`; it is not a generic brand filter. |
| `notoOnly` | boolean | no | false | Keep only families in the Noto collection. |
| `sortBy` | string | no | default | Order the matched families. `popularity` and `trending` are sparse upstream snapshot ranks where lower is better (not dense 1..N positions); `dateAdded` and `lastModified` put… |
| `includeLicense` | boolean | no | false | Enrich each family with license, license URL, copyright, source repository, source date, languages, unicode coverage, and description. |
| `includeFiles` | boolean | no | false | Fetch the full CSS2 stylesheet (woff2/unicode-range) and the download manifest (TTF URLs). Capped by `maxFilesPerFamily`. |

1 more optional field on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "maxFilesPerFamily": 10,
  "mode": "byFamily",
  "search": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-fonts-library-metadata-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-fonts-library-metadata-extractor/runs" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d @references/example-input.json)
RUN_ID=$(echo "$RUN" | jq -r '.data.id'); DATASET=$(echo "$RUN" | jq -r '.data.defaultDatasetId')
curl -s "https://api.apify.com/v2/actor-runs/$RUN_ID?waitForFinish=60" -H "Authorization: Bearer $APIFY_TOKEN" | jq -r '.data.status'
curl -s "https://api.apify.com/v2/datasets/$DATASET/items?format=json" -H "Authorization: Bearer $APIFY_TOKEN" > output.json
```

## Cost and limits

- Apify bills the Actor's usage on your account; the Actor's Pricing tab shows the current price.
- Keep the limit in the input small for a first run.

## Guardrails

- Public data only. Do not pass cookies, sessions or private account data.
- Do not use the output for spam, harassment or unlawful discrimination.
- Check the target site's terms and local law before running at scale.
