---
name: google-scholar-metrics-and-venue-rankings-scraper
description: "Export Google Scholar Metrics rankings by language, research category or subcategory, search publications by title, and collect the most-cited h5-core articles behind each venue with h5-index, h5-median, authors, years, citation counts and links. Output fields: rank, venue, title, h5Index, h5Median and more, as JSON rows. Use it for requests like \"Google Scholar metrics scraper\", or a CSV/JSON export of public Google Scholar data."
---

# Google Scholar Metrics & Venue Rankings Scraper

Export Google Scholar Metrics rankings by language, research category or subcategory, search publications by title, and collect the most-cited h5-core articles behind each venue with h5-index, h5-median, authors, years, citation counts and links.

- Actor: https://apify.com/xyrelith-data/google-scholar-caselaw-metrics (ID `xyrelith-data~google-scholar-caselaw-metrics`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-scholar-metrics-and-venue-rankings-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Scholar metrics scraper
- a repeatable export of public Google Scholar data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `rank`: Rank
- `venue`: Venue
- `title`: Article
- `h5Index`: h5-index
- `h5Median`: h5-median
- `citations`: Citations
- `year`: Year
- `authors`: Authors
- `metricsPeriod`: Metrics Period
- `editionYear`: Edition
- `category`: Category
- `subcategory`: Subcategory
- `articleUrl`: Article Link

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | topVenues | What to collect: top publications by language, category/subcategory rankings, publication search, or the h5-core articles for specific venues. |
| `language` | string | no | en | Language edition for the top-100 publication ranking (mode=topVenues). |
| `category` | string | no |  | Broad research area for category rankings (mode=categoryVenues). Ignored when a subcategory is selected. |
| `subcategory` | string | no |  | Optional subcategory for narrower rankings (mode=categoryVenues). Selecting one automatically uses its parent category. |
| `searchQueries` | array | no |  | Publication title keywords, abbreviated titles, or alternate titles to search in Scholar Metrics (mode=searchVenues). Each query returns up to 20 matching publications. |
| `venueIds` | array | no |  | Scholar Metrics venue IDs (for example H--JoiVp8x8J.2025) or any Scholar Metrics venue URL, such as the h5-index link from a ranking (mode=venueArticles). Duplicates are removed. |
| `maxItems` | integer | no | 100 | Maximum records per language, category, search query, or venue. Google shows up to 100 publications per language, 20 per category or search, and one row per h5-core article for a… |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "topVenues"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-scholar-caselaw-metrics/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-scholar-caselaw-metrics/runs" \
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
