---
name: food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more
description: "Scrape restaurants, grocery and pharmacy vendors with full menus, prices, ratings, fees and ETAs from Foodpanda, Talabat, Rappi, Chowdeck, Glovo and Swiggy across Asia, the Middle East, Latin America, Africa and Europe. Output fields: source, name, cuisines, rating, isOpen and more, as JSON rows. Use it for requests like \"Food delivery menu scraper\", or a CSV/JSON export of public Food data."
---

# Food Delivery Menu Scraper: Foodpanda, Talabat, Rappi & More

Scrape restaurants, grocery and pharmacy vendors with full menus, prices, ratings, fees and ETAs from Foodpanda, Talabat, Rappi, Chowdeck, Glovo and Swiggy across Asia, the Middle East, Latin America, Africa and Europe.

- Actor: https://apify.com/crawlyth-forge/foodpanda-restaurant-discovery-and-full-menu (ID `crawlyth-forge~foodpanda-restaurant-discovery-and-full-menu`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Food delivery menu scraper
- a repeatable export of public Food data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Platform
- `name`: Vendor
- `cuisines`: Cuisines
- `rating`: Rating
- `vendorType`: Type
- `isOpen`: Open
- `deliveryFee`: Delivery Fee
- `minimumOrder`: Min Order
- `estimatedDeliveryTime`: ETA
- `city`: City
- `country`: Country

All 73 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which delivery platform to scrape. Leave on auto to detect the platform from pasted URLs (defaults to Foodpanda when no URL is given). |
| `restaurantUrls` | array | no |  | URL mode: one or more restaurant or vendor page URLs. Supported hosts are foodpanda.*, talabat.com, rappi.com.*, chowdeck.com, glovoapp.com and swiggy.com. |
| `vendorIds` | array | no |  | Menu or detail mode by ID: Foodpanda vendor codes are also accepted as URLs; Talabat branch IDs, Rappi store IDs, Chowdeck vendor IDs, Glovo or Swiggy IDs work when their platform… |
| `cityPageUrl` | string | no |  | Foodpanda discovery mode: a Foodpanda city or listing URL (for example `https://www.foodpanda.sg/restaurants/new/`). Country and coordinates are extracted automatically. |
| `areas` | array | no |  | Talabat discovery mode: delivery area IDs, slugs, names or Talabat area URLs. Example: jumeirah-lakes-towers-jlt, 1308 or… |
| `searchQueries` | array | no |  | Keyword search: platform-specific search on Talabat, Swiggy, Rappi and Glovo; vendor-name and cuisine matching on Foodpanda and Chowdeck. Leave empty to browse without a keyword. |
| `city` | string | no |  | Discovery mode: city, locality or micro-zone name. Works with the selected platform (for example Singapore or Karachi for Foodpanda; Lima, Ciudad de Mexico or Sao Paulo for Rappi… |
| `country` | string | no |  | Market code. Foodpanda: sg, bd, pk, hk, my, ph, tw, kh, mm, la. Talabat: uae, kuwait, ksa, qatar, bahrain, oman, jordan, egypt. Rappi: mx, pe, ar, cl, uy, ec, br, co, cr. |
| `latitude` | number | no |  | Discovery mode: decimal latitude of the search centre for Foodpanda, Rappi or Swiggy. Use with longitude (and country for Foodpanda). |
| `longitude` | number | no |  | Discovery mode: decimal longitude of the search centre for Foodpanda, Rappi or Swiggy. Use with latitude. |
| `radiusKm` | number | no | 3 | Foodpanda discovery mode: radius around the resolved location in kilometres. |
| `cuisines` | array | no |  | Keep only vendors matching these cuisines. Accepts cuisine names, slugs or Foodpanda cuisine IDs; multiple values are matched against the vendor's cuisine list. |
| `minRating` | number | no |  | Keep vendors rated at least this value on a 0-5 star scale. Leave empty for no rating threshold. |
| `openNowOnly` | boolean | no | false | Keep only vendors that are currently open for delivery. |

18 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "restaurantUrls": [
    "https://www.foodpanda.sg/restaurant/m3jj/mcdonalds-ang-mo-kio"
  ],
  "maxItemsPerRestaurant": 25,
  "maxRestaurants": 5,
  "searchQueries": [
    "restaurants in New York, NY"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItemsPerRestaurant` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~foodpanda-restaurant-discovery-and-full-menu/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~foodpanda-restaurant-discovery-and-full-menu/runs" \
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
