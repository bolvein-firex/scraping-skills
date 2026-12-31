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
| `source` | string | no | auto | Which site to collect from. Auto picks SHEIN for the feed modes (featured/homeFeed/all), ROMWE for legacy search/byCategory/byUrl tasks, or the site named in pasted URLs. |
| `mode` | string | no | featured | SHEIN supports featured (root homepage), homeFeed (richer /home feed, available for US, UK, AU, BR, CA, MX, PH, SG, MY, NZ and ZA; other markets fall back to their root homepage)… |
| `countries` | array | no | ["US"] | SHEIN storefronts to read (32 markets, each with local currency and USD comparison prices). ROMWE, DAZY and LUVLETTE currently support the US storefront only. |
| `searchQuery` | string | no | phone case | Keyword for mode=search on ROMWE, DAZY or LUVLETTE (for example `summer dress`, `phone case`). Not used by SHEIN feed modes. |
| `sortBy` | string | no | recommend | Ordering for ROMWE search and category results. Other sources keep their default listing order. |
| `categoryUrl` | string | no |  | Pick a curated category/collection for mode=byCategory. Leave as "Custom URL(s) below" and use `categoryUrls` for any other category page. |
| `categoryUrls` | array | no | [] | Any ROMWE `...-c-.html` category URL or DAZY/LUVLETTE `/category/...` / `/collection/...` URL. Combined with `categoryUrl` when both are set. |
| `productUrls` | array | no | [] | ROMWE, DAZY or LUVLETTE product page URLs to fetch in mode=byUrl (for example `https://us.romwe.com/Some-Product-p-123.html`). |
| `enrichWithPrice` | boolean | no | true | When on, ROMWE/DAZY/LUVLETTE search and category results get a product-page fetch for full details (description, attributes, all variants, size chart, reviews and stock). |
| `minPrice` | number | no |  | Only emit products whose sale price in USD is at least this value. Works across all sources (SHEIN uses its USD equivalent). |
| `maxPrice` | number | no |  | Only emit products whose sale price in USD is at most this value. |
| `minRating` | number | no |  | Only emit products rated at least this value (0-5). Products without a rating yet are always kept. |
| `inStockOnly` | boolean | no | false | Only emit products proven in stock. Requires stock data (ROMWE/DAZY/LUVLETTE product detail; SHEIN feeds do not expose stock). |
| `onSaleOnly` | boolean | no | false | Only emit products explicitly marked as on sale / discounted. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "enrichWithPrice": false,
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
