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
| `mode` | string | yes | searchCards | Search cards by keyword, fetch a full set population report, or look up specific spec numbers. |
| `query` | string | no | 1952 Topps Mickey Mantle | Player, card, set or year to search, for example "1952 Topps Mickey Mantle" or "Charizard". |
| `setUrls` | array | no | [] | PSA population set links, for example `https://www.psacard.com/pop/baseball-cards/1952/topps/49722.` Used by setPopulation and as the set context for cardPopulation. |
| `headingIds` | array | no | [] | Numeric PSA set IDs from a population URL's last path segment. Use when you already store set IDs. |
| `specNumbers` | array | no | [] | PSA spec IDs to pick out of the supplied set (mode=cardPopulation). Also accepts comma-separated values. |
| `category` | string | no | all | Limit search results and label records with the collectible category. Choose All to search every category. |
| `subjectContains` | string | no |  | Keep only cards whose player, character or subject contains this text. |
| `varietyContains` | string | no |  | Keep only cards whose variety, parallel or pedigree contains this text. |
| `minTotal` | integer | no |  | Keep cards with at least this many graded copies. |
| `maxTotal` | integer | no |  | Keep cards with at most this many graded copies. |
| `minGrade10` | integer | no |  | Keep cards with at least this many PSA 10 copies. |
| `maxGrade10` | integer | no |  | Keep cards with at most this many PSA 10 copies. |
| `isPsaDna` | boolean | no | false | Use the PSA/DNA certified population line instead of the standard card population. |
| `includeSetTotal` | boolean | no | false | Emit one extra row with the set-wide grade census (mode=setPopulation). |

5 more optional fields on the Actor's Input tab.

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
