---
name: klook-activity-search-and-city-browser-scraper
description: "Browse Klook tours and activities by city, search by keyword, or enrich specific activity pages. Get native-currency pricing, discounts, ratings, review counts, bookings, location, images and sold-out status with keyword, price, rating, sort and pagination controls. Output fields: title, city, price, originalPrice, rating and more, as JSON rows. Use it for requests like \"Klook activity search scraper\", or a CSV/JSON export of public Klook data."
---

# Klook Activity Search & City Browser Scraper

Browse Klook tours and activities by city, search by keyword, or enrich specific activity pages. Get native-currency pricing, discounts, ratings, review counts, bookings, location, images and sold-out status with keyword, price, rating, sort and pagination controls.

- Actor: https://apify.com/crawlyth-forge/klook-activity-search-and-city-browser-scraper (ID `crawlyth-forge~klook-activity-search-and-city-browser-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/klook-activity-search-and-city-browser-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Klook activity search scraper
- a repeatable export of public Klook data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `activityId`: Activity Id
- `title`: Title
- `city`: City
- `category`: Category
- `price`: Price
- `currency`: Currency
- `originalPrice`: Original Price
- `rating`: Rating
- `reviewCount`: Review Count
- `bookedCount`: Booked Count
- `isSoldOut`: Is Sold Out
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchActivities | Choose what to scrape. |
| `city` | string | no |  | City or destination to browse (mode=byCity). A Klook destination URL also works, for example Tokyo or `https://www.klook.com/en-US/destination/c28-tokyo/1-things-to-do/.` |
| `searchQuery` | string | no |  | Keyword to search across Klook (mode=searchActivities), for example snorkeling or food tour. |
| `startUrls` | array | no | [] | Klook activity page URLs to enrich (mode=byActivityUrls). |
| `sortBy` | string | no | most_relevant | Order of the results returned by Klook. |
| `minRating` | number | no |  | Keep only activities rated at or above this value (0 to 5). Activities without a rating are excluded when this is set. |
| `minPrice` | number | no |  | Keep only activities whose displayed selling price is at or above this amount. Use the same currency Klook shows in the output `currency` field. |
| `maxPrice` | number | no |  | Keep only activities whose displayed selling price is at or below this amount. |
| `maxItems` | integer | no | 50 | Maximum number of activities to return. Klook exposes at most 1,000 results per query. |
| `maxPages` | integer | no | 50 | Maximum search pages to walk (20 activities per page). Usually leave at 50. |

Example (`references/example-input.json`):

```json
{
  "city": "Tokyo",
  "searchQuery": "Tokyo",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "searchActivities"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~klook-activity-search-and-city-browser-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~klook-activity-search-and-city-browser-scraper/runs" \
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
