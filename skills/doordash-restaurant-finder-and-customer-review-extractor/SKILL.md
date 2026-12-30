---
name: doordash-restaurant-finder-and-customer-review-extractor
description: "Find DoorDash restaurants by city, address or search keyword, or pull store details and public customer reviews from store URLs and IDs. Returns cuisines, ratings, review distribution, price range, delivery fee, ETA, distance, DashPass and open-now flags, promotions, addresses and review text. Output fields: storeName, averageRating, ratingCount, cuisines, priceRange and more, as JSON rows. Use it for requests like \"DoorDash restaurant scraper\", or a CSV/JSON export of public DoorDash data."
---

# DoorDash Restaurant Finder & Customer Review Extractor

Find DoorDash restaurants by city, address or search keyword, or pull store details and public customer reviews from store URLs and IDs. Returns cuisines, ratings, review distribution, price range, delivery fee, ETA, distance, DashPass and open-now flags, promotions, addresses and review text.

- Actor: https://apify.com/crawlyth-forge/doordash-restaurant-finder-customer-reviews (ID `crawlyth-forge~doordash-restaurant-finder-customer-reviews`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/doordash-restaurant-finder-and-customer-review-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- DoorDash restaurant scraper
- a repeatable export of public DoorDash data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `storeName`: Store Name
- `averageRating`: Average Rating
- `ratingCount`: Rating Count
- `cuisines`: Cuisines
- `priceRange`: Price Range
- `deliveryFee`: Delivery Fee
- `etaMinutes`: Eta Minutes
- `distance`: Distance
- `isDashPass`: Is Dash Pass
- `isOpenNow`: Is Open Now
- `reviewerName`: Reviewer Name
- `starRating`: Star Rating
- `reviewDate`: Review Date
- `reviewText`: Review Text

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | discover | What to collect. Discover searches around a city or delivery address. City directory lists every store DoorDash shows for a city. |
| `location` | string | no | New York, NY 10001 | City or full delivery address for discover mode, for example 'New York, NY 10001' or '350 5th Ave, New York, NY 10118'. |
| `city` | string | no | new-york-ny-restaurants | City name, DoorDash city slug or city page URL for cityDirectory mode, for example 'new-york-ny-restaurants', 'New York, NY', or… |
| `searchQuery` | string | no |  | Optional keyword for discover mode, for example 'pizza', 'sushi' or 'McDonald's'. Leave empty to list every store around the location. |
| `cuisine` | string | no |  | Optional cuisine filter using one of DoorDash's common cuisine labels. Leave on Any cuisine to use only the keyword above. |
| `storeUrls` | array | no |  | DoorDash store links or numeric store IDs for stores/reviews mode. Accepts `https://www.doordash.com/store/-/,` bare store URLs, /reviews/store// links, locale-prefixed links and… |
| `maxStores` | integer | no | 20 | Maximum store records to return in discover/cityDirectory/stores mode. In reviews mode it is the maximum number of stores whose reviews are read. |
| `maxReviewsPerStore` | integer | no | 5 | Maximum public reviews to keep per store. DoorDash shows about five recent public reviews to a signed-out visitor; the full written review history is only available after signing… |
| `minRating` | number | no | 0 | Keep stores rated at least this many stars (0 means no minimum). Stores without a published rating pass through unless 'Rated stores only' is on. |
| `ratedOnly` | boolean | no | false | Drop stores that do not publish an average rating. |
| `dashPassOnly` | boolean | no | false | Keep only stores marked as DashPass partners. Store details are fetched automatically when this is on. |
| `openNowOnly` | boolean | no | false | Keep only stores DoorDash currently shows as open/available. |
| `includeRetail` | boolean | no | false | Include convenience, grocery and retail stores in discover/cityDirectory results. Off by default so the actor stays a restaurant finder. |
| `reviewsSince` | string | no |  | Optional date (YYYY-MM-DD). Only reviews written on or after this date are kept. Reviews are returned in DoorDash's own display order, which is roughly newest first. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxStores": 3,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviewsPerStore` = 5, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~doordash-restaurant-finder-customer-reviews/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~doordash-restaurant-finder-customer-reviews/runs" \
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
