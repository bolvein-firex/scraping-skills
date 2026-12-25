---
name: wallapop-listings-by-keyword-item-and-seller
description: "Scrape Wallapop listings by keyword, category, item URL or seller across Spain, Italy and Portugal. Returns prices, condition, images, location, shipping, views, favorites, seller ratings and profiles, with no login or proxy setup. Output fields: title, price, condition, city, views and more, as JSON rows. Use it for requests like \"Wallapop listings\", or a CSV/JSON export of public Wallapop data."
---

# Wallapop Listings by Keyword, Item & Seller

Scrape Wallapop listings by keyword, category, item URL or seller across Spain, Italy and Portugal. Returns prices, condition, images, location, shipping, views, favorites, seller ratings and profiles, with no login or proxy setup.

- Actor: https://apify.com/dataspryva/wallapop-listings-by-keyword-item-and-seller (ID `dataspryva~wallapop-listings-by-keyword-item-and-seller`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/wallapop-listings-by-keyword-item-and-seller/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Compare secondhand phone listings in one sheet](https://www.youtube.com/shorts/EJCzy_P_cWk)

## When to use

Use this skill when the user wants:

- Wallapop listings
- a repeatable export of public Wallapop data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `price`: Price
- `currency`: Currency
- `condition`: Condition
- `city`: City
- `country`: Country
- `seller`: Seller
- `views`: Views
- `itemUrl`: Item Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch from Wallapop. |
| `keywords` | array | no | ["iphone"] | One or more search phrases. Each keyword is searched separately and results are merged without duplicates (mode=search). |
| `itemUrls` | array | no | [] | Wallapop item URLs or raw item IDs (mode=itemDetails). |
| `sellerIds` | array | no | [] | Seller IDs, profile URLs or item URLs whose seller should be used (mode=sellerListings and sellerProfile). |
| `country` | string | no | ES | Market centre used when latitude and longitude are empty. |
| `latitude` | number | no |  | Optional search centre latitude. Leave empty to use the country centre. |
| `longitude` | number | no |  | Optional search centre longitude. Leave empty to use the country centre. |
| `category` | string | no |  | Top-level Wallapop category (mode=search). |
| `subcategory` | string | no |  | Optional subcategory. It can be used alone or together with a category (mode=search). |
| `orderBy` | string | no | most_relevance | Result order (mode=search). |
| `minPrice` | integer | no |  | Minimum asking price (mode=search). |
| `maxPrice` | integer | no |  | Maximum asking price (mode=search). |
| `condition` | string | no |  | Item condition (mode=search). |
| `timeFilter` | string | no |  | Only listings posted within this window (mode=search). |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "includeSellerDetails": false,
  "includeReviews": false,
  "maxReviews": 25,
  "maxItems": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~wallapop-listings-by-keyword-item-and-seller/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~wallapop-listings-by-keyword-item-and-seller/runs" \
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
