---
name: ikea-multi-country-product-catalog-extractor
description: "Search, browse, or fetch IKEA products across 50+ country storefronts, with paged results, price history, stock availability, designer, materials, measurements, ratings, images, variants, and category breadcrumbs. No API key or proxy needed. Output fields: name, typeName, price, rating, ratingCount and more, as JSON rows. Use it for requests like \"IKEA Multi-Country product catalog scraper\", or a CSV/JSON export of public IKEA data."
---

# IKEA Multi-Country Product Catalog Extractor

Search, browse, or fetch IKEA products across 50+ country storefronts, with paged results, price history, stock availability, designer, materials, measurements, ratings, images, variants, and category breadcrumbs. No API key or proxy needed.

- Actor: https://apify.com/vexaloom-labs/ikea-multi-country-product-catalog-extractor (ID `vexaloom-labs~ikea-multi-country-product-catalog-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/ikea-multi-country-product-catalog-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Check bookcase prices in one sheet](https://www.youtube.com/shorts/xa7JuBJ6dZQ)

## When to use

Use this skill when the user wants:

- IKEA Multi-Country product catalog scraper
- a repeatable export of public IKEA data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `productId`: Product Id
- `name`: Name
- `typeName`: Type Name
- `price`: Price
- `rating`: Rating
- `ratingCount`: Rating Count
- `availability`: Availability
- `stockStatus`: Stock Status
- `categoryPath`: Category Path
- `country`: Country
- `productUrl`: Product Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find products. |
| `searchQuery` | string | no | bookcase | Free-text query, e.g. `bookcase`, `BILLY`, `sofa`, `kallax`. Used by Search by keyword. Results are paged from IKEA's own listing API. |
| `productIds` | array | no | [] | IKEA article numbers (e.g. `20522046`). Dots, spaces, and full product URLs are accepted and normalized. One per line. |
| `productUrls` | array | no | [] | Full IKEA product-page URLs, e.g. `https://www.ikea.com/us/en/p/billy-bookcase-white-20522046/`. One per line. The country and language in each URL are used for that product. |
| `category` | string | no |  | IKEA category key. Required by Browse a category; ignored by the other modes. |
| `country` | string | no | us | IKEA market storefront (ISO 3166-1 alpha-2 code). Prices use this market's currency. |
| `language` | string | no | en | Storefront language; falls back to the country's primary language when the combination is not served. |
| `sortBy` | string | no | RELEVANCE | Sort order applied by IKEA's listing API. |
| `minPrice` | integer | no |  | Exclude products priced below this value (storefront currency). Products with no listed price are excluded when this filter is set. |
| `maxPrice` | integer | no |  | Exclude products priced above this value (storefront currency). Products with no listed price are excluded when this filter is set. |
| `minRating` | integer | no |  | Exclude products rated below this value (0-5). Unrated products are kept. |
| `inStockOnly` | boolean | no | false | Exclude products that IKEA marks as out of stock or not sellable online. |
| `containsKeyword` | string | no |  | Only keep products whose name, description, color, material, or category path contains this text (case-insensitive). |
| `enrichFromPDP` | boolean | no | false | Fetch each product's own page for designer, materials, care instructions, package measurements, availability, and a full description. Slower and more request-heavy. |

5 more optional fields on the Actor's Input tab.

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
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~ikea-multi-country-product-catalog-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~ikea-multi-country-product-catalog-extractor/runs" \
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
