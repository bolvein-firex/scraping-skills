---
name: grabfood-restaurants-menus-and-delivery-fees-scraper
description: "Scrape GrabFood restaurants, menus and delivery details across Southeast Asia. Search by location, keyword or cuisine, open merchant menus, and get ratings, fees, hours, addresses, promos and menu items. Output fields: name, cuisineText, rating, voteCount, distanceKm and more, as JSON rows. Use it for requests like \"GrabFood restaurants, menus scraper\", or a CSV/JSON export of public GrabFood data."
---

# GrabFood Restaurants, Menus & Delivery Fees Scraper

Scrape GrabFood restaurants, menus and delivery details across Southeast Asia. Search by location, keyword or cuisine, open merchant menus, and get ratings, fees, hours, addresses, promos and menu items.

- Actor: https://apify.com/crawlyth-forge/grab-food-scraper (ID `crawlyth-forge~grab-food-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/grabfood-restaurants-menus-and-delivery-fees-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- GrabFood restaurants, menus scraper
- a repeatable export of public GrabFood data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `merchantId`: Merchant Id
- `name`: Name
- `cuisineText`: Cuisine Text
- `rating`: Rating
- `voteCount`: Vote Count
- `distanceKm`: Distance Km
- `estimatedDeliveryTimeMinutes`: Estimated Delivery Time Minutes
- `deliveryFeeDisplay`: Delivery Fee Display
- `address`: Address

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `country` | string | no | SG | GrabFood market to search. Thailand is supported for restaurant discovery; its web menu endpoint is disabled by Grab and menu lookups return a clear status instead. |
| `locations` | array | no | [] | Delivery points as 'latitude,longitude' or free-text addresses (for example '1.287953,103.851784' or 'Orchard Road, Singapore'). |
| `searchQueries` | array | no | [] | Restaurant names, dishes or keywords (for example 'pizza', 'sushi', 'chicken rice'). Leave empty to list everything delivering nearby. |
| `cuisines` | array | no | [] | Cuisine terms searched separately and merged with your queries, such as 'Chinese', 'Malay', 'Indian', 'Japanese', 'Korean', 'Thai', 'Western', 'Burgers', 'Pizza', 'Halal' or… |
| `merchantUrls` | array | no | [] | Menu lookup mode. Paste GrabFood restaurant URLs or merchant IDs; the country is detected from each URL. When filled, location search is skipped. |
| `maxItems` | integer | no | 50 | Stop after this many restaurants. Menus are nested inside each restaurant record. |
| `includeMenu` | boolean | no | false | Fetch the complete menu for every restaurant: categories, item names, descriptions, prices, discounts, availability, images and top-seller labels. |
| `includeDetails` | boolean | no | true | Fetch each restaurant's detail page for the full street address, opening hours, dietary tags and canonical URL. Turn off for the fastest, cheapest run. |
| `minRating` | number | no |  | Drop restaurants rated below this value (Grab scale, 0-5). Restaurants without a rating are kept. |
| `maxDeliveryFee` | number | no |  | Drop restaurants whose effective delivery fee exceeds this amount in local currency units (for example 5 for S$5.00). Free delivery counts as 0. |
| `halalOnly` | boolean | no | false | Keep only restaurants labelled halal by GrabFood. |
| `vegetarianOnly` | boolean | no | false | Keep only restaurants with a vegetarian label. This forces restaurant detail lookups. |
| `openNowOnly` | boolean | no | false | Keep only restaurants whose delivery listing is currently open. |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "includeDetails": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~grab-food-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~grab-food-scraper/runs" \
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
