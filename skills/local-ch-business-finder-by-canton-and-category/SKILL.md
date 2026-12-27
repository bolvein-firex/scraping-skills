---
name: local-ch-business-finder-by-canton-and-category
description: "Search local.ch by business category and Swiss city or canton, or fetch full business profiles by direct URL, for names, addresses, phone numbers, ratings, opening hours, coordinates and social links. Output fields: name, category, phone, rating, reviewCount and more, as JSON rows. Use it for requests like \"local.ch business\", or a CSV/JSON export of public local.ch data."
---

# local.ch Business Finder by Canton & Category

Search local.ch by business category and Swiss city or canton, or fetch full business profiles by direct URL, for names, addresses, phone numbers, ratings, opening hours, coordinates and social links.

- Actor: https://apify.com/nimbryxo-studio/local-ch-business-finder-by-canton-and-category (ID `nimbryxo-studio~local-ch-business-finder-by-canton-and-category`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/local-ch-business-finder-by-canton-and-category/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- local.ch business
- a repeatable export of public local.ch data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `category`: Category
- `city`: City
- `street`: Street
- `phone`: Phone
- `rating`: Rating
- `reviewCount`: Review Count
- `website`: Website

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: search a category + city/canton, or fetch full business profiles from direct local.ch URLs. |
| `category` | string | no | restaurant | Business category to search for. Pick a common category, or choose 'Custom category' and type your own below (mode=search). |
| `customCategory` | string | no |  | Free-text category not in the curated list above, e.g. 'Locksmith' or 'IT services' (mode=search). Takes priority over 'Category' when set. |
| `location` | string | no | Zurich | Swiss city or town to search in, e.g. Zurich, Geneva, Lugano, Basel. Use the Canton field for a whole-canton search (mode=search). |
| `canton` | string | no |  | Search an entire Swiss canton instead of a single city. Takes priority over 'City or canton' when set (mode=search). |
| `language` | string | no | en | Language edition of local.ch to scrape from. Same underlying business data; affects category/label translations in the raw page (does not change output field names). |
| `sortBy` | string | no | relevance | How to order search results after fetching (mode=search). local.ch itself only returns relevance order, so 'rating' and 'name' are applied client-side across the fetched batch. |
| `openNowOnly` | boolean | no | false | Only return businesses that are currently open, based on local.ch's own open/closed badge (mode=search). |
| `minRating` | integer | no | 0 | Only return businesses rated at least this many stars, e.g. 4 for 4.0+ (mode=search). 0 means no minimum. |
| `fetchDetails` | boolean | no | false | For each search result, also visit its business profile page to collect email, website, social links, precise coordinates, full opening hours, and photos. |
| `businessUrls` | array | no | [] | Direct local.ch business profile URLs to fetch, e.g. `https://www.local.ch/en/d/zurich/8001/restaurant/some-business-abc123.` Use the 'sourceUrl' field from search results. |
| `maxItems` | integer | no | 20 | Hard cap on the number of business records to return. |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~local-ch-business-finder-by-canton-and-category/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~local-ch-business-finder-by-canton-and-category/runs" \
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
