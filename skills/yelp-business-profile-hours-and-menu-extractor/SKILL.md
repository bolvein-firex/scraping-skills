---
name: yelp-business-profile-hours-and-menu-extractor
description: "Collect Yelp business profiles, weekly opening hours, full menus with prices, photo galleries, owner replies, contact details, and reviews by keyword search or direct business URL. Output fields: name, aggregatedRating, reviewCount, priceRange, phone and more, as JSON rows. Use it for requests like \"Yelp business profile, hours scraper\", or a CSV/JSON export of public Yelp data."
---

# Yelp Business Profile, Hours & Menu Extractor

Collect Yelp business profiles, weekly opening hours, full menus with prices, photo galleries, owner replies, contact details, and reviews by keyword search or direct business URL.

- Actor: https://apify.com/dataspryva/yelp-business-profile-hours-and-menu-extractor (ID `dataspryva~yelp-business-profile-hours-and-menu-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/yelp-business-profile-hours-and-menu-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Stop building restaurant lists one tab at a time](https://www.youtube.com/shorts/DgvlRzMA0Bo)

## When to use

Use this skill when the user wants:

- Yelp business profile, hours scraper
- a repeatable export of public Yelp data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `aggregatedRating`: Rating
- `reviewCount`: Reviews
- `priceRange`: Price
- `phone`: Phone
- `claimStatus`: Claim Status
- `menu`: Menu

All 25 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search Yelp by keyword and location, or look up specific business URLs, aliases, or 22-character business IDs. |
| `searchQueries` | array | no | [] | Keywords to search for in mode=search, for example 'pizza', 'plumber', or 'coffee shop'. Each query is combined with each location. |
| `locations` | array | no | [] | Cities, neighborhoods, or ZIP codes to search in mode=search, for example 'New York, NY' or '10012'. |
| `startUrls` | array | no | [] | In mode=search, paste Yelp search URLs. In mode=direct, paste business URLs, aliases, or 22-character business IDs. |
| `categories` | array | no | [] | Optional Yelp category aliases or names used to narrow search results, for example 'pizza', 'coffee', or 'home_services'. |
| `sortBy` | string | no | recommended | Ordering for mode=search result pages. |
| `price` | array | no | [] | Optional price levels for mode=search. Leave empty for every price level. |
| `minRating` | number | no | 0 | Drop businesses rated below this value. Set to 0 to keep every rating. |
| `maxItems` | integer | no | 50 | Hard cap on business records in the dataset. Search is limited to Yelp's 240-result ceiling per query. |
| `includeReviews` | boolean | no | true | Turn off to collect only business profiles, hours, and menus and skip the review feed. |
| `maxReviewsPerBusiness` | integer | no | 20 | Maximum reviews collected for each business. Reviews are paged 49 at a time from Yelp's public review feed. |
| `reviewSort` | string | no | DATE_DESC | Ordering applied to each business's review feed. |
| `reviewRatings` | array | no | ["5","4","3","2","1"] | Only collect reviews with these star ratings. Choose one or more values. |
| `reviewLanguage` | string | no | en | Language for the review feed. Choose 'all' to page through every language Yelp reports for the business. |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "direct",
  "startUrls": [
    "https://www.yelp.com/biz/prince-street-pizza-new-york-2"
  ],
  "maxItems": 25,
  "maxReviewsPerBusiness": 3,
  "maxPhotos": 20
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~yelp-business-profile-hours-and-menu-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~yelp-business-profile-hours-and-menu-extractor/runs" \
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
