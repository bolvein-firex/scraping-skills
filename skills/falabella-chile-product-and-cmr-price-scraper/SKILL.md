---
name: falabella-chile-product-and-cmr-price-scraper
description: "Extract Falabella Chile products by keyword, category, or product ID: regular and CMR-card prices, discounts, ratings, seller details, images and specifications, with price, rating, brand and shipping filters. Output fields: title, brand, price, originalPrice, cmrPrice and more, as JSON rows. Use it for requests like \"Falabella chile product scraper\", or a CSV/JSON export of public Falabella data."
---

# Falabella Chile Product & CMR Price Scraper

Extract Falabella Chile products by keyword, category, or product ID: regular and CMR-card prices, discounts, ratings, seller details, images and specifications, with price, rating, brand and shipping filters.

- Actor: https://apify.com/crawlyth-forge/falabella-chile-product-and-cmr-price-scraper (ID `crawlyth-forge~falabella-chile-product-and-cmr-price-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/falabella-chile-product-and-cmr-price-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Falabella chile product scraper
- a repeatable export of public Falabella data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `brand`: Brand
- `price`: Price
- `originalPrice`: Original Price
- `cmrPrice`: Cmr Price
- `discountPercent`: Discount Percent
- `rating`: Rating
- `sellerName`: Seller Name
- `productUrl`: Product Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | search = keyword search. category = browse a category listing page. productDetails = fetch full detail for specific product IDs/URLs. |
| `searchQuery` | string | no | laptop | Keyword to search for on Falabella.com, e.g. 'laptop' or 'zapatillas'. |
| `categoryId` | string | no | cat70057 | Falabella category ID or full category URL, e.g. 'cat70057' (Notebooks) or `https://www.falabella.com/falabella-cl/category/cat70057/Notebooks.` |
| `productIds` | array | no | ["152414961"] | Falabella numeric product IDs or full product URLs to fetch full detail for. |
| `productUrls` | array | no |  | Full Falabella product URLs to fetch full detail for (alternative to productIds). |
| `sortBy` | string | no | relevance | How results are ordered by Falabella before client-side filters are applied. |
| `minPrice` | integer | no |  | Only include products priced at or above this amount, in Chilean pesos (CLP). |
| `maxPrice` | integer | no |  | Only include products priced at or below this amount, in Chilean pesos (CLP). |
| `minRating` | number | no |  | Only include products with a customer rating at or above this value (0-5). Products with no rating data are always included. |
| `minDiscountPercent` | integer | no |  | Only include products discounted by at least this percentage. Products with no discount data are always included. |
| `brand` | string | no |  | Only include products whose brand name contains this text (case-insensitive), e.g. 'samsung'. |
| `onlyBestSeller` | boolean | no | false | Only include products flagged as best-sellers by Falabella. |
| `freeShippingOnly` | boolean | no | false | Only include products tagged with free app shipping. |
| `newOnly` | boolean | no | false | Exclude listings tagged by Falabella as refurbished ('Reacondicionado') or open-box. Most listings have no condition tag at all, which means standard/new -- those are always… |

2 more optional fields on the Actor's Input tab.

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
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~falabella-chile-product-and-cmr-price-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~falabella-chile-product-and-cmr-price-scraper/runs" \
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
