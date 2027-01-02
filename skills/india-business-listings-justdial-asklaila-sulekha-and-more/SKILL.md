---
name: india-business-listings-justdial-asklaila-sulekha-and-more
description: "Search Indian local business listings on Justdial, AskLaila, Sulekha, Hotfrog and Grotal by category and city. Get phone numbers, addresses, hours, ratings, reviews, photos and geo coordinates for lead generation. Output fields: source, name, rating, reviewCount, phone and more, as JSON rows. Use it for requests like \"India business listings\", or a CSV/JSON export of public India data."
---

# India Business Listings: Justdial, AskLaila, Sulekha & More

Search Indian local business listings on Justdial, AskLaila, Sulekha, Hotfrog and Grotal by category and city. Get phone numbers, addresses, hours, ratings, reviews, photos and geo coordinates for lead generation.

- Actor: https://apify.com/crawlyth-forge/justdial-business-directory-scraper (ID `crawlyth-forge~justdial-business-directory-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/india-business-listings-justdial-asklaila-sulekha-and-more/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- India business listings
- a repeatable export of public India data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `primaryCategory`: Primary Category
- `city`: City
- `area`: Area
- `rating`: Rating
- `reviewCount`: Review Count
- `phone`: Phone
- `profileUrl`: Profile Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Search finds businesses by category and city, or replays category/search URLs; Details opens profile pages from business URLs or IDs; Reviews collects reviews for… |
| `source` | string | no | justdial | Which Indian directory to scrape. Pick one directory, or `all` to query every supported directory with the same city/category inputs. |
| `cities` | array | no |  | Indian cities to search, e.g. Mumbai, Delhi, Bengaluru, Pune. Every category is searched in every city, for every selected source. (mode=search) |
| `categories` | array | no |  | Business categories or free-text searches as you would type them on the directory, e.g. Restaurants, Dentists, Packers And Movers. Used for every city and source. (mode=search) |
| `areas` | array | no |  | Optional localities within each city, e.g. Andheri West, Koramangala. Supported by Justdial and AskLaila (expands each city/category into one search per locality). (mode=search) |
| `searchUrls` | array | no |  | Optional category/search URLs from Justdial, AskLaila, Sulekha, Hotfrog or Grotal. Each URL is routed to its own source. (mode=search) |
| `businessUrls` | array | no |  | Business profile URLs from any supported directory (Justdial _BZDET/DT- links, AskLaila listing URLs, Sulekha profile URLs, Hotfrog company URLs, Grotal reviews pages). |
| `businessIds` | array | no |  | Justdial business document IDs, dotted or dashed, e.g. 022PXX22.XX22.140804130028.J6U9. (mode=details or mode=reviews) |
| `sort` | string | no | relevance | Order of results. Distance requires latitude and longitude; without coordinates the source order is kept. (mode=search) |
| `minRating` | number | no |  | Keep businesses rated at or above this value (0-5). Businesses without a rating are kept. (mode=search, or details when filtered) |
| `minReviews` | integer | no |  | Keep businesses with at least this many ratings. Businesses without a count are kept. AskLaila legacy key minReviewCount maps here in code. (mode=search, or details when filtered) |
| `openNow` | boolean | no | false | Keep only businesses Justdial marks as open at collection time. (mode=search) |
| `verifiedOnly` | boolean | no | false | Keep only businesses with a Justdial verified or JD-verified badge. (mode=search) |
| `trustedOnly` | boolean | no | false | Keep only businesses with Justdial's trust badge. (mode=search) |

12 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "cities": [
    "Mumbai"
  ],
  "categories": [
    "Restaurants"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~justdial-business-directory-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~justdial-business-directory-scraper/runs" \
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
