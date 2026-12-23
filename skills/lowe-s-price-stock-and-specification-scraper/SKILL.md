---
name: lowe-s-price-stock-and-specification-scraper
description: "Track home improvement prices and stock across Lowe's, Menards, Sutherlands, Toolstation UK, OBI Germany and Zoro by keyword, department, SKU or URL. Get sale prices, rebates, store stock, fulfilment, ratings, images and specs. Output fields: source, title, price, originalPrice, rating and more, as JSON rows. Use it for requests like \"Lowe's, menards, toolstation\", or a CSV/JSON export of public Lowe's data."
---

# Lowe's, Menards, Toolstation & OBI Home Improvement Prices

Track home improvement prices and stock across Lowe's, Menards, Sutherlands, Toolstation UK, OBI Germany and Zoro by keyword, department, SKU or URL. Get sale prices, rebates, store stock, fulfilment, ratings, images and specs.

- Actor: https://apify.com/dataspryva/lowes-price-stock-and-specification-scraper (ID `dataspryva~lowes-price-stock-and-specification-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/lowe-s-price-stock-and-specification-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [See Lowe's drill prices in one sheet](https://www.youtube.com/shorts/9XQOM-dOnq4)

## When to use

Use this skill when the user wants:

- Lowe's, menards, toolstation
- a repeatable export of public Lowe's data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `brand`: Brand
- `price`: Price
- `currency`: Currency
- `originalPrice`: Original Price
- `inStock`: In Stock
- `rating`: Rating
- `reviewCount`: Review Count
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | productDetails | What to look up. Use search for keywords, byCategory for a department or category, productDetails or bySku for exact IDs/URLs, byUrl for pasted links, and byBrand for a brand… |
| `source` | string | no | auto | Retailer to scrape. `auto` detects the retailer from pasted URLs and uses Lowe's when no URL is supplied, so existing Lowe's tasks keep working. |
| `searchQueries` | array | no | ["power drill"] | Keywords to search for (mode=search). Each query adds results; duplicates are removed. |
| `category` | string | no | tools | Department or category for mode=byCategory. Shared categories are mapped to each retailer's own taxonomy; use categoryCustom for a store-specific path, ID or URL. |
| `categoryCustom` | string | no |  | Overrides the category select with a retailer-specific department name, category ID or category URL (mode=byCategory). |
| `itemIds` | array | no | [] | Exact product identifiers or product URLs for mode=productDetails or mode=bySku. Lowe's item numbers, Menards item IDs, Sutherlands SKUs, Toolstation product codes and OBI/Zoro… |
| `startUrls` | array | no | [] | Product, search or category URLs for mode=byUrl. In auto mode the retailer is detected from each URL host, and mixed retailers can be supplied together. |
| `storeId` | string | no | 0208 | Four-digit Lowe's store number used for Lowe's price and stock context (source=lowes / auto). Default 0208 (La Quinta, CA). |
| `zipCode` | string | no | 92253 | Five-digit ZIP code used with the Lowe's store number for price and stock context (source=lowes / auto). Default 92253. |
| `sortBy` | string | no | featured | How to order the products returned in this run. |
| `inStockOnly` | boolean | no | false | Only emit products that the source marks as in stock. |
| `onSaleOnly` | boolean | no | false | Only emit products with a current sale, discount or rebate below the regular price. |
| `onShelfOnly` | boolean | no | false | Only emit products with pickup quantity above zero at the selected Lowe's store (source=lowes / auto). |
| `minPrice` | number | no |  | Drop products priced below this value in the retailer's currency. Products without a price are skipped when a price filter is set. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "itemIds": [
    "5013207487"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "productDetails"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~lowes-price-stock-and-specification-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~lowes-price-stock-and-specification-scraper/runs" \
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
