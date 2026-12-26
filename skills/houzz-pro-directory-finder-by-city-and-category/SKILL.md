---
name: houzz-pro-directory-finder-by-city-and-category
description: "Find contractors and home service pros on Houzz, HomeGuide, Bark, GuildQuality, Expertise.com and Snupit by city and category, with contacts, ratings and reviews, plus movers with USDOT licences, solar costs, dumpster pricing and pest control firms. Output fields: source, companyName, ratingValue, reviewCount, phoneNumber and more, as JSON rows. Use it for requests like \"Houzz & home service pro directory\", or a CSV/JSON export of public Houzz data."
---

# Houzz & Home Service Pro Directory: Reviews and Contacts

Find contractors and home service pros on Houzz, HomeGuide, Bark, GuildQuality, Expertise.com and Snupit by city and category, with contacts, ratings and reviews, plus movers with USDOT licences, solar costs, dumpster pricing and pest control firms.

- Actor: https://apify.com/dataspryva/houzz-pro-directory-finder-by-city-and-category (ID `dataspryva~houzz-pro-directory-finder-by-city-and-category`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/houzz-pro-directory-finder-by-city-and-category/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Houzz & home service pro directory
- a repeatable export of public Houzz data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `companyName`: Company Name
- `title`: Title
- `category`: Category
- `city`: City
- `state`: State
- `ratingValue`: Rating Value
- `reviewCount`: Review Count
- `phoneNumber`: Phone Number

All 21 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no |  | Which directory or data source to query. `houzz` is the default; selecting another source uses that source's default mode unless you also pick one of its modes. |
| `mode` | string | no |  | What to fetch. Every mode name identifies its source; legacy bare mode names (for example `search`, `byCity`, `browse`) are auto-mapped in code. |
| `country` | string | no | us | Market country code for Houzz and Bark (e.g. `us`, `uk`, `gb`, `de`). PestWorld countries use the PestWorld country field below. |
| `city` | string | no |  | City name or `City, ST` used by the selected source (Houzz search, HomeGuide location, MoveBuddha/Great Guys city, Snupit search, etc.). |
| `state` | string | no |  | US state code used by state-aware sources. Full names and slugs from legacy inputs are normalised automatically. |
| `keyword` | string | no |  | Text filter for the selected source: Houzz keyword/photo term, Bark service-name filter, GuildQuality company-name filter, or Budget Dumpster keyword. |
| `maxItems` | integer | no | 25 | Hard cap on emitted records. |
| `maxPages` | integer | no | 0 | Optional page cap for paginated sources. `0` uses the source's own ceiling. |
| `minRating` | number | no | 0 | Drop records below this rating (0–5). Sources with no rating omit the field; `0` keeps everything. |
| `minReviewCount` | integer | no | 0 | Drop records with fewer reviews. `0` keeps everything. |
| `minRecommendPercentage` | number | no | 0 | GuildQuality only: drop contractors whose customers recommend them below this percentage (0–100). |
| `minScore` | integer | no | 0 | Great Guys only: drop companies with an overall score below this (0–10). |
| `maxScore` | integer | no | 10 | Great Guys only: drop companies with an overall score above this (0–10). |
| `ratingAdjective` | string | no |  | Great Guys only: keep companies whose rating tier matches exactly. |

66 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "source": "houzz",
  "mode": "houzzSearch",
  "city": "Los Angeles, CA",
  "maxItems": 25,
  "locationSlug": "chicago-il",
  "size": "20",
  "wasteType": "construction-dumpster-rental",
  "homeGuideCategory": "house-cleaning",
  "zipCode": "90210",
  "pestWorldCountry": "Canada",
  "snupitCategory": "builders",
  "snupitCity": "johannesburg",
  "budgetDumpsterLocation": "dallas-tx",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~houzz-pro-directory-finder-by-city-and-category/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~houzz-pro-directory-finder-by-city-and-category/runs" \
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
