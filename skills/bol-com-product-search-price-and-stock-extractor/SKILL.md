---
name: bol-com-product-search-price-and-stock-extractor
description: "Search Bol.com, Coolblue, Alternate and Amazon.nl/Amazon.com.be products in the Netherlands and Belgium by keyword, category, EAN, ASIN or URL. Get prices, discounts, stock, sellers, ratings, images and specifications for Dutch and Belgian ecommerce research. Output fields: source, title, price, listPrice, rating and more, as JSON rows. Use it for requests like \"Bol.com & coolblue product price and stock scraper\", or a CSV/JSON export of public Bol.com data."
---

# Bol.com & Coolblue Product Price and Stock Extractor

Search Bol.com, Coolblue, Alternate and Amazon.nl/Amazon.com.be products in the Netherlands and Belgium by keyword, category, EAN, ASIN or URL. Get prices, discounts, stock, sellers, ratings, images and specifications for Dutch and Belgian ecommerce research.

- Actor: https://apify.com/dataspryva/bol-com-product-search-price-and-stock-extractor (ID `dataspryva~bol-com-product-search-price-and-stock-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/bol-com-product-search-price-and-stock-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Catch laptop price errors before you price](https://www.youtube.com/shorts/WJTdGkArWLY)

## When to use

Use this skill when the user wants:

- Bol.com & coolblue product price and stock scraper
- a repeatable export of public Bol.com data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `productId`: Product Id
- `title`: Title
- `brand`: Brand
- `price`: Price
- `currency`: Currency
- `listPrice`: List Price
- `rating`: Rating
- `reviewCount`: Review Count
- `inStock`: In Stock
- `productUrl`: Product Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect from Bol.com. |
| `searchQueries` | array | no | ["laptop"] | One or more keywords to search for (mode=search). |
| `productUrls` | array | no | [] | Bol.com product links, EAN-8/EAN-13 barcodes, or numeric product IDs (mode=productDetails). |
| `categoryUrls` | array | no | [] | Bol.com listing links or numeric category IDs (mode=categoryBrowse). |
| `marketplace` | string | no | nl | Which Bol.com shop to use for keyword searches and numeric category IDs. |
| `language` | string | no | nl | Shop language for keyword searches and numeric category IDs. |
| `sortBy` | string | no | RELEVANCE | Result ordering for search and browsing. Price sorts use the emitted numeric price; RATING_ASC follows Bol's rating score, not the visible average. |
| `minPrice` | integer | no |  | Only keep products at or above this price. |
| `maxPrice` | integer | no |  | Only keep products at or below this price. |
| `minRating` | number | no |  | Only keep products rated at or above this value (0-5). |
| `condition` | string | no | any | Only keep products with this offer condition. |
| `inStockOnly` | boolean | no | false | Only keep products that are currently in stock. |
| `includeSponsored` | boolean | no | true | Keep sponsored (advertised) products in search and browse results. |
| `includeDetails` | boolean | no | false | Visit each product page to add EAN, full description, specifications, all images, rating distribution, and recent reviews. Slower, but more complete. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~bol-com-product-search-price-and-stock-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~bol-com-product-search-price-and-stock-extractor/runs" \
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
