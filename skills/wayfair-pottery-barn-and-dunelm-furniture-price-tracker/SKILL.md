---
name: wayfair-pottery-barn-and-dunelm-furniture-price-tracker
description: "Track furniture, home decor, mattress and bedding prices across Wayfair, Pottery Barn, West Elm, Dunelm, Article, At Home, Casper, Floyd and Brooklinen, with sale prices, stock, ratings, reviews, dimensions, materials and variants. Output fields: source, siteName, price, previousPrice, ratingValue and more, as JSON rows. Use it for requests like \"Wayfair, pottery barn\", or a CSV/JSON export of public Wayfair, data."
---

# Wayfair, Pottery Barn & Dunelm Furniture Price Tracker

Track furniture, home decor, mattress and bedding prices across Wayfair, Pottery Barn, West Elm, Dunelm, Article, At Home, Casper, Floyd and Brooklinen, with sale prices, stock, ratings, reviews, dimensions, materials and variants.

- Actor: https://apify.com/xyrelith-data/wayfair-furniture-price-stock-and-review-extractor (ID `xyrelith-data~wayfair-furniture-price-stock-and-review-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/wayfair-pottery-barn-and-dunelm-furniture-price-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your sofa price sheet is ready to refresh](https://www.youtube.com/shorts/pz8LDjzt3jw)

## When to use

Use this skill when the user wants:

- Wayfair, pottery barn
- a repeatable export of public Wayfair, data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `siteName`: Site Name
- `title`: Title
- `name`: Name
- `sku`: Sku
- `brand`: Brand
- `price`: Price
- `previousPrice`: Previous Price
- `currency`: Currency
- `stockStatus`: Stock Status
- `isPurchasable`: Is Purchasable
- `ratingValue`: Rating Value
- `reviewCount`: Review Count
- `category`: Category
- `subCategory`: Sub Category
- `country`: Country
- `productUrl`: Product Url
- `reviewId`: Review Id
- `rating`: Rating
- `date`: Date

All 24 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | How to find products. search: keyword search. byUrl: paste any supported storefront search, category, brand, collection, or product URL(s) — source is auto-detected from the URL… |
| `source` | string | no | wayfair | Which retailer to scrape. wayfair (wayfair.com/.ca/.co.uk/.ie), article (article.com), athome (athome.com), casper (casper.com), dunelm (dunelm.com), potterybarn… |
| `country` | string | no | com | Wayfair regional domain. com=US, ca=Canada, co.uk=UK, ie=Ireland. (Wayfair.de shut down in 2020 and is not supported.) Any other value falls back to wayfair.com and the run log… |
| `text` | string | no | sofa | Free-text keyword used in search mode (all sources). Examples: "sofa", "office chair", "throw pillow", "area rug". |
| `category` | string | no | furniture | Category, department or collection family to browse in byCategory mode. Values are storefront-specific: the list includes every supported category of every source (for example… |
| `urls` | array | no | [] | Direct URLs for any supported storefront (search results, category, collection, brand, or product detail page). |
| `brand` | string | no |  | Brand or manufacturer name, exactly as it appears on Wayfair (e.g. "Latitude Run", "Wade Logan", "Hokku Designs"). Results are filtered to that brand. |
| `skus` | array | no | [] | Product identifiers for byProduct or reviews mode: Wayfair SKUs (e.g. "W117431613"), Article numeric product IDs, or Casper/Floyd/Brooklinen product handles. |
| `collectionId` | string | no |  | Article named furniture collection/line to browse in byCollection mode, in `/` format (e.g. `228/timber`, `9/ceni`) or a full collection URL. Article publishes 300+ collections. |
| `sortBy` | string | no | relevance | Result ordering. Wayfair supports all values; other storefronts map shared meanings (price, rating, newest, title, biggest discount) and fall back to their native relevance order… |
| `priceMin` | integer | no |  | Drop products priced below this value (in the selected storefront's currency: USD for US sites, GBP for Dunelm). Leave empty for no lower bound. |
| `priceMax` | integer | no |  | Drop products priced above this value (in the selected storefront's currency). Leave empty for no upper bound. |
| `ratingMin` | number | no |  | Drop products with a known rating below this value (0.0-5.0). Products without a rating are kept unless another filter requires it. |
| `onSaleOnly` | boolean | no | false | Only emit discounted products (Wayfair struck-through previous price; Article sale/clearance states; At Home markdown price; Casper compare-at price; Dunelm was-price; Pottery… |

14 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "priceMin": 0,
  "priceMax": 500,
  "ratingMin": 4,
  "maxReviews": 25,
  "maxItems": 5,
  "maxPagesPerListing": 2
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~wayfair-furniture-price-stock-and-review-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~wayfair-furniture-price-stock-and-review-extractor/runs" \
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
