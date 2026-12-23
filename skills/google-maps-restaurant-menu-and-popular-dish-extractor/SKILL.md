---
name: google-maps-restaurant-menu-and-popular-dish-extractor
description: "Extract restaurant dishes, sections, descriptions, prices and place context from Google Maps and the restaurant's own menu page. Batch places or search by cuisine and city. Output fields: businessName, placeUrl, priceText, price, placeRating and more, as JSON rows. Use it for requests like \"Google Maps restaurant menu scraper\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Restaurant Menu & Price Scraper

Extract restaurant dishes, sections, descriptions, prices and place context from Google Maps and the restaurant's own menu page. Batch places or search by cuisine and city.

- Actor: https://apify.com/dataspryva/google-maps-restaurant-menu-and-popular-dish (ID `dataspryva~google-maps-restaurant-menu-and-popular-dish`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-restaurant-menu-and-popular-dish-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your restaurant menu leads are in tabs](https://www.youtube.com/shorts/4QaUxl0V_kY)

## When to use

Use this skill when the user wants:

- Google Maps restaurant menu scraper
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `businessName`: Business
- `placeId`: Place ID
- `featureId`: Feature ID
- `placeUrl`: Google Maps URL
- `menuFound`: Menu Found
- `menuSource`: Menu Source
- `menuProvider`: Menu Provider
- `menuSurfaceRendered`: Google Menu Surface Rendered
- `itemCount`: Item Count
- `totalItems`: Total Items
- `itemName`: Item
- `menuSection`: Menu Section
- `itemDescription`: Description
- `priceText`: Price
- `price`: Price Value
- `currency`: Currency
- `isPopular`: Popular
- `itemImage`: Photo
- `rank`: Rank
- `menuUrl`: Menu URL

All 33 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byPlace | How to choose restaurants: paste place URLs/IDs or run a Google Maps search query. |
| `placeUrls` | array | no | [] | One restaurant per line (mode=byPlace). Accepts Google Maps place URLs, short maps.app.goo.gl links, canonical ChIJ Place IDs, and 0x…:0x… feature IDs. |
| `searchQueries` | array | no | [] | Cuisine + city queries, e.g. `italian restaurant, New York` or `sushi in Austin` (mode=bySearch). Each query returns up to Max places per query. |
| `maxPlacesPerQuery` | integer | no | 20 | Maximum restaurants to process from each search query (mode=bySearch). |
| `maxItemsPerPlace` | integer | no | 100 | Maximum menu rows to return for each restaurant. |
| `language` | string | no | en | Language used for Google Maps place lookups and search results. |
| `includePlacesWithoutMenu` | boolean | no | true | Return one summary row for a restaurant whose menu cannot be read, so every input place is accounted for. |
| `includePopularDishes` | boolean | no | false | Also check Google's own inline menu when it is available and mark dishes Google labels Popular. This uses a browser and is slower. |

Example (`references/example-input.json`):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/Sicily+Osteria/@40.7601601,-73.9891863,17z/data=!3m1!4b1!4m6!3m5!1s0x89c25932322b79d3:0x7c085aeae6751161!8m2!3d40.7601601!4d-73.9891863"
  ],
  "maxPlacesPerQuery": 25,
  "maxItemsPerPlace": 3
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPlacesPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~google-maps-restaurant-menu-and-popular-dish/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~google-maps-restaurant-menu-and-popular-dish/runs" \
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
