---
name: linkedin-news-annual-rankings-extractor
description: "Extract structured rows from LinkedIn News annual rankings — Top Companies, Top Startups, Top MBA and Top Colleges — with rank, LinkedIn page URL and slug, industry, locations, skills, job titles, headcount, funding and article metadata across country, metro and language editions. Output fields: listName, year, edition, rank, entityName and more, as JSON rows. Use it for requests like \"LinkedIn news annual rankings scraper\", or a CSV/JSON export of public LinkedIn data."
---

# LinkedIn News Annual Rankings Extractor

Extract structured rows from LinkedIn News annual rankings — Top Companies, Top Startups, Top MBA and Top Colleges — with rank, LinkedIn page URL and slug, industry, locations, skills, job titles, headcount, funding and article metadata across country, metro and language editions.

- Actor: https://apify.com/xyrelith-data/linkedin-annual-rankings-scraper (ID `xyrelith-data~linkedin-annual-rankings-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/linkedin-news-annual-rankings-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- LinkedIn news annual rankings scraper
- a repeatable export of public LinkedIn data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `listName`: List Name
- `year`: Year
- `edition`: Edition
- `rank`: Rank
- `entityName`: Entity Name
- `industry`: Industry
- `linkedinUrl`: Linkedin Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byUrls | What to fetch. |
| `articleUrls` | array | no | [] | LinkedIn News ranking article URLs. Accepts full linkedin.com/pulse/ links, with or without a country subdomain or tracking query. |
| `seedUrls` | array | no | [] | Optional starting URLs for discovery. Leave empty to use the built-in 2024-2026 seed registry. Cross-links to sibling editions are followed one hop. |
| `listFamilies` | array | no | [] | Restrict discovery to one or more ranking families. Leave empty for all families. |
| `years` | array | no | [] | Restrict discovery to one or more years. Leave empty for all available years. Structured lists are available for 2024-2026. |
| `countries` | array | no | [] | Restrict discovery to one or more country or regional editions. Leave empty for all editions. |
| `metroAreas` | array | no | [] | Restrict discovery to one or more city editions. Leave empty for all editions. |
| `maxArticles` | integer | no | 50 | Hard cap on articles fetched in any mode; discover and catalog also stop crawling when it is reached. |
| `maxItems` | integer | no | 500 | Hard cap on emitted dataset records. |

Example (`references/example-input.json`):

```json
{
  "articleUrls": [
    "https://www.linkedin.com/pulse/linkedin-top-companies-2026-50-best-large-employers-grow-zupfe"
  ],
  "maxArticles": 1,
  "maxItems": 25,
  "mode": "byUrls"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~linkedin-annual-rankings-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~linkedin-annual-rankings-scraper/runs" \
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
