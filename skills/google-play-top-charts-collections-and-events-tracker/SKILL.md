---
name: google-play-top-charts-collections-and-events-tracker
description: "Track Google Play top free, grossing and paid charts by country, category and device, plus editorial collections and in-app live events. Returns ranks, app metadata, pricing, ratings, in-app purchase signals and rank movement between runs. Output fields: rank, title, developer, rating, price and more, as JSON rows. Use it for requests like \"Google Play top charts, collections\", or a CSV/JSON export of public Google Play data."
---

# Google Play Top Charts, Collections & Events Tracker

Track Google Play top free, grossing and paid charts by country, category and device, plus editorial collections and in-app live events. Returns ranks, app metadata, pricing, ratings, in-app purchase signals and rank movement between runs.

- Actor: https://apify.com/xyrelith-data/google-play-charts (ID `xyrelith-data~google-play-charts`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-play-top-charts-collections-and-events-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Play top charts, collections
- a repeatable export of public Google Play data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `rank`: Rank
- `title`: Title
- `developer`: Developer
- `categoryName`: Category Name
- `chart`: Chart
- `country`: Country
- `rating`: Rating
- `price`: Price

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | charts | What to collect: ranked charts, editorial collections, or in-app events. |
| `country` | string | no | us | Google Play storefront country. Affects chart rankings, prices and availability. |
| `language` | string | no | en | Language for app titles, genres and event text. |
| `section` | string | no | games | Apps, games or kid-friendly content. Category options are filtered by this section in the code. |
| `device` | string | no | phone | Store surface. Watch charts use watch-face/watch-app categories; collections use the device-specific App Store home. |
| `chart` | string | no | topFree | Which top chart to read. |
| `category` | string | no | all | Category to read. "All categories" uses the section default: all apps, all games or kids. |
| `maxRank` | integer | no | 100 | Highest chart position to return (1-200). Google publishes up to 200 ranked entries per chart. |
| `includeDetails` | boolean | no | true | Fetch each app page for rating count, installs range, developer ID/contact, version, update date, ads flag and summary. Adds one request per chart row. |
| `trackRankChanges` | boolean | no | true | Compare this run with the actor's previous run for the same country, section, device, category and chart. Adds previousRank, rankChange and rankMovement. |
| `maxClusters` | integer | no | 20 | Maximum editorial collections to return in collections mode (1-80). |
| `maxAppsPerCluster` | integer | no | 20 | Maximum apps to include in each editorial collection (1-60). |
| `appIds` | array | no | [] | Package names or Google Play app URLs to check for Events & offers (mode=events). |
| `maxEventsPerApp` | integer | no | 10 | Maximum Events & offers entries to return per app (1-50). |

Example (`references/example-input.json`):

```json
{
  "maxRank": 1,
  "includeDetails": false,
  "maxClusters": 3,
  "maxAppsPerCluster": 10,
  "appIds": [
    "com.supercell.clashofclans"
  ],
  "maxEventsPerApp": 3,
  "mode": "charts"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-play-charts/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-play-charts/runs" \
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
