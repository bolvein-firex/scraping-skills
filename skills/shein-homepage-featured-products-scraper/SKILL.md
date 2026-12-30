---
name: shein-homepage-featured-products-scraper
description: "Collect featured products from SHEIN homepages and home feeds across markets, plus search, category and product pages from ROMWE, DAZY and LUVLETTE: prices, discounts, ratings, reviews, sold counts, variants, stock and images. Output fields: source, title, salePrice, salePriceText, retailPrice and more, as JSON rows. Use it for requests like \"Shein home feed scraper\", or a CSV/JSON export of public Shein data."
---

# Shein Home Feed & ROMWE Fashion Product Scraper

Collect featured products from SHEIN homepages and home feeds across markets, plus search, category and product pages from ROMWE, DAZY and LUVLETTE: prices, discounts, ratings, reviews, sold counts, variants, stock and images.

- Actor: https://apify.com/vexaloom-labs/shein-homepage-featured-products-scraper (ID `vexaloom-labs~shein-homepage-featured-products-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/shein-homepage-featured-products-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Track Shein featured prices in one sheet](https://www.youtube.com/shorts/v49XzsQ6pEg)

## When to use

Use this skill when the user wants:

- Shein home feed scraper
- a repeatable export of public Shein data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `productId`: Product Id
- `title`: Title
- `url`: Url
- `productUrl`: Product Url
- `countryCode`: Country Code
- `currency`: Currency
- `currencySymbol`: Currency Symbol
- `mainImage`: Main Image
- `images`: Images
- `imageUrl`: Image Url
- `imageUrls`: Image Urls
- `thumbnailUrl`: Thumbnail Url
- `salePrice`: Sale Price
- `salePriceText`: Sale Price Text
- `retailPrice`: Retail Price
- `retailPriceText`: Retail Price Text
- `priceUsd`: Price Usd
- `retailPriceUsd`: Retail Price Usd
- `discountPercentage`: Discount Percentage

All 48 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | featured | Which server-rendered SHEIN feed to collect. The home feed is richer (20 products with SKU, SPU, brand, rating, sold count) and is available for US, UK, AU, BR, CA, MX, PH, SG… |
| `countries` | array | no | ["US"] | One or more SHEIN storefronts to read. Each storefront returns its own products, local currency and USD comparison prices. |
| `maxItems` | integer | no | 100 | Hard cap on records across all selected storefronts. A root homepage carries 6-14 products and a home feed carries 20; the cap trims records after each storefront is read and… |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~shein-homepage-featured-products-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~shein-homepage-featured-products-scraper/runs" \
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
