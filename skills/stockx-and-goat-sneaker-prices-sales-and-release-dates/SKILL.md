---
name: stockx-and-goat-sneaker-prices-sales-and-release-dates
description: "Collect sneaker and streetwear market data from StockX, GOAT and Stadium Goods: lowest asks, highest bids, per-size prices, sales history and trending items, plus SneakerFiles and Nice Kicks release dates, style codes, colorways and retail prices. Output fields: source, siteName, lowestAskPrice, price, retailPrice and more, as JSON rows. Use it for requests like \"StockX & GOAT sneaker prices, sales & release dates\", or a CSV/JSON export of public StockX data."
---

# StockX & GOAT Sneaker Prices, Sales & Release Dates

Collect sneaker and streetwear market data from StockX, GOAT and Stadium Goods: lowest asks, highest bids, per-size prices, sales history and trending items, plus SneakerFiles and Nice Kicks release dates, style codes, colorways and retail prices.

- Actor: https://apify.com/xyrelith-data/stockx-market-price-and-sales-history-finder (ID `xyrelith-data~stockx-market-price-and-sales-history-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/stockx-and-goat-sneaker-prices-sales-and-release-dates/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- StockX & GOAT sneaker prices, sales & release dates
- a repeatable export of public StockX data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `siteName`: Site Name
- `title`: Title
- `name`: Name
- `brand`: Brand
- `category`: Category
- `sku`: Sku
- `lowestAsk`: Lowest Ask
- `lowestAskPrice`: Lowest Ask Price
- `highestBid`: Highest Bid
- `lastSale`: Last Sale
- `salesLast72Hours`: Sales Last72 Hours
- `price`: Price
- `retailPrice`: Retail Price
- `releaseDate`: Release Date
- `styleCode`: Style Code
- `colorway`: Colorway
- `currency`: Currency
- `productUrl`: URL

All 21 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Search, brand, category, product, URL, trending and release-calendar modes work across sources; salesHistory is StockX-only. |
| `source` | string | no | stockx | Marketplace or release calendar to read: StockX, GOAT, Stadium Goods, SneakerFiles or Nice Kicks. |
| `searchQueries` | array | no | ["jordan"] | One or more keywords for mode=search, e.g. 'jordan 4 retro', 'yeezy 350', 'rolex submariner'. |
| `productSlugs` | array | no | [] | Products for mode=byProduct or mode=salesHistory. Paste a StockX, GOAT or Stadium Goods product URL or the slug/handle after the product path. |
| `startUrls` | array | no | [] | Search, category, brand, browse, collection, release-calendar or product URLs for mode=byUrl. |
| `brand` | string | no |  | Brand alias for mode=byBrand, e.g. 'jordan', 'nike', 'new-balance', 'casio'. When set in other marketplace modes it narrows results to that brand. |
| `category` | string | no |  | Category for mode=byCategory or to narrow marketplace results. GOAT supports sneakers, apparel, accessories, watches and collectibles; Stadium Goods supports sneakers, apparel… |
| `gender` | string | no |  | Optional audience filter for StockX and GOAT search/brand/category modes; Stadium Goods matches audience tags where present. |
| `color` | string | no |  | Optional color filter for StockX and GOAT search/brand/category modes; release calendars match colorways where published. |
| `sortBy` | string | no | featured | Order of results: StockX sorts, GOAT sorts, or price/date sorting on other sources. |
| `condition` | string | no |  | Optional condition filter for GOAT marketplace records. |
| `releaseBrand` | string | no | all | Only include releases from this brand on SneakerFiles or Nice Kicks. 'all' includes every brand. |
| `dateFrom` | string | no |  | Only include releases or products on or after this date (filters records that publish a release date). |
| `dateTo` | string | no |  | Only include releases or products on or before this date (filters records that publish a release date). |

13 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "includeProductDetails": false,
  "includeVariants": false,
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~stockx-market-price-and-sales-history-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~stockx-market-price-and-sales-history-finder/runs" \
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
