---
name: petrovich-and-lemanapro-building-materials-price-scraper
description: "Search Russian building materials and home improvement retailers Petrovich and Lemanapro by keyword, category, brand, SKU or URL: club and regular prices, discounts, specs, dimensions, per-store stock and delivery estimates. Output fields: source, title, price, brand, sku and more, as JSON rows. Use it for requests like \"Petrovich & lemanapro building materials price scraper\", or a CSV/JSON export of public Petrovich data."
---

# Petrovich & Lemanapro Building Materials Price Scraper

Search Russian building materials and home improvement retailers Petrovich and Lemanapro by keyword, category, brand, SKU or URL: club and regular prices, discounts, specs, dimensions, per-store stock and delivery estimates.

- Actor: https://apify.com/vexaloom-labs/petrovich-building-materials-scraper (ID `vexaloom-labs~petrovich-building-materials-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/petrovich-and-lemanapro-building-materials-price-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Petrovich & lemanapro building materials price scraper
- a repeatable export of public Petrovich data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `price`: Price
- `currency`: Currency
- `brand`: Brand
- `sku`: Sku
- `availability`: Availability
- `productUrl`: Product Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Search finds products by keyword; Browse a category pages through a catalog category; Product details fetches specific product pages; Reviews collects customer… |
| `source` | string | no | auto | Which retailer to query. `auto` detects the source from pasted URLs (petrovich.ru, lemanapro.ru, maxidom.ru) or legacy fields and otherwise uses Petrovich. |
| `searchQuery` | string | no |  | Free-text query (mode=search), e.g. `кабель`, `ламинат`, `дрель`. Lemanapro defaults to `ламинат` and Maxidom to `дрель` when omitted; Petrovich requires a query. |
| `searchQueries` | array | no | [] | Optional list of additional free-text queries for mode=search. Combined with `searchQuery`; useful for batch price checks across several terms. |
| `categoryUrls` | array | no | [] | Category inputs for mode=byCategory and categoryInfo. Petrovich: catalog URLs or numeric codes (e.g. `https://petrovich.ru/catalog/10042/` or 10042). |
| `category` | string | no |  | Curated Lemanapro top-level category. Use `customCategorySlug` for any other Lemanapro category slug from its catalogue URL. Only used for Lemanapro. |
| `customCategorySlug` | string | no |  | Any Lemanapro catalogue slug as it appears in `https://lemanapro.ru/catalogue//.` Overrides the curated `category` dropdown for Lemanapro. |
| `productUrls` | array | no | [] | Product pages for mode=productDetails and reviews. Petrovich: full URLs or numeric IDs (e.g. `https://petrovich.ru/product/1181179/` or 1181179). |
| `productSkus` | array | no | [] | Article/SKU numbers to look up directly. Petrovich numeric product codes, Lemanapro article numbers (LM codes) and Maxidom codes/article numbers are resolved through each source's… |
| `city` | string | no | spb | City or region for prices and stock. Petrovich supports spb, moscow, ekaterinburg and kazan. Lemanapro supports all 57 listed Russian regions for per-store stock and delivery. |
| `sortBy` | string | no | popular | Order for product listings. Petrovich uses its API's relevance and price sorts and applies rating/reviews/title/discount ordering client-side; Lemanapro maps to the site's sort… |
| `brand` | string | no |  | Optional brand filter (name or slug). Applied by Petrovich, Lemanapro and Maxidom to product listings and details. |
| `onSale` | boolean | no | false | Keep only products with an old price, discount percentage or sale badge. |
| `onlyNew` | boolean | no | false | Apply Petrovich's `Новинки` filter in mode=byCategory (and check new-arrival badges on product records). Petrovich-only. |

12 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "кабель",
  "maxReviewsPerProduct": 3,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~petrovich-building-materials-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~petrovich-building-materials-scraper/runs" \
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
