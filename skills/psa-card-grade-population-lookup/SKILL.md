---
name: psa-card-grade-population-lookup
description: "Look up graded collectible populations across PSA cards, NGC coins, CGC cards and comics, and PMG banknotes. Search by keyword, set or series URL, or ID for grade-by-grade counts, totals and gem rates. Output fields: subject, cardNumber, variety, setName, setYear and more, as JSON rows. Use it for requests like \"PSA, NGC, CGC\", or a CSV/JSON export of public PSA, data."
---

# PSA, NGC, CGC & PMG Graded Collectible Population Lookup

Look up graded collectible populations across PSA cards, NGC coins, CGC cards and comics, and PMG banknotes. Search by keyword, set or series URL, or ID for grade-by-grade counts, totals and gem rates.

- Actor: https://apify.com/dataspryva/psa-card-grade-population-lookup (ID `dataspryva~psa-card-grade-population-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/psa-card-grade-population-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put card grade counts in your content sheet](https://www.youtube.com/shorts/DGsjqR6TqJM)

## When to use

Use this skill when the user wants:

- PSA, NGC, CGC
- a repeatable export of public PSA, data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `specId`: Spec Id
- `subject`: Subject
- `cardNumber`: Card Number
- `variety`: Variety
- `setName`: Set Name
- `setYear`: Set Year
- `grade10Count`: Grade10 Count
- `grade9Count`: Grade9 Count
- `totalGraded`: Total Graded
- `gemRate`: Gem Rate
- `popUrl`: Pop Url

All 38 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchCards | search finds cards/coins/notes by keyword; population reads a set, series or category report; lookup resolves exact IDs; listCategories, listSubcategories and listSeries show the… |
| `source` | string | no | auto | Which population report to read: PSA cards (default when no source or URL decides), NGC coins, CGC Cards (trading/sports/non-sports), CGC Comics (comics/magazines/pulps/concert… |
| `query` | string | no | 1952 Topps Mickey Mantle | Player, card, coin, comic, note, set or series keyword, for example "1952 Topps Mickey Mantle", "Morgan Dollar", "Charizard" or "morgan". |
| `setUrls` | array | no | [] | Pasted population-report page URLs. Supported hosts: psacard.com/pop, ngccoin.com/population-report, cgccards.com/population-report, cgccomics.com/population-report and… |
| `headingIds` | array | no | [] | Numeric PSA set heading IDs (last path segment of a PSA pop URL). For NGC/CGC, numeric series/group IDs are also accepted here when seriesId is empty. |
| `seriesId` | integer | no |  | NGC research group ID or CGC research group/set ID (population/listSeries). Use listSeries to discover IDs. |
| `categoryId` | integer | no |  | NGC coin category ID, CGC card category ID, or PMG note category ID (with countryId). Use listCategories/listSubcategories to discover IDs. |
| `subcategoryId` | integer | no |  | NGC subcategory ID, CGC set-family subcategory ID, or PMG denomination subcategory ID. |
| `countryId` | integer | no |  | PMG country ID from listCategories; use it to list that country's note categories or, together with categoryId, its denominations. |
| `populationIds` | array | no | [] | Exact NGC population IDs, CGC population IDs or PMG note IDs for mode=lookup. The legacy populationId key is accepted in code. |
| `specNumbers` | array | no | [] | PSA spec IDs to pick out of the supplied set (mode=cardPopulation or lookup). Also accepts comma-separated values. |
| `vertical` | string | no | auto | CGC Cards vertical (trading-cards, sports-cards, non-sports-cards) or CGC Comics vertical (comics, magazines, pulps, concert-posters, lobby-cards). |
| `category` | string | no | all | Limit PSA search results and label PSA records with the collectible category. Choose All to search every PSA category. Legacy sport is accepted in code. |
| `subjectContains` | string | no |  | Keep only records whose player, character, coin, comic, note, set or category text contains this value (case-insensitive). |

17 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 3,
  "mode": "searchCards",
  "maxTotal": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxTotal` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~psa-card-grade-population-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~psa-card-grade-population-lookup/runs" \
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
