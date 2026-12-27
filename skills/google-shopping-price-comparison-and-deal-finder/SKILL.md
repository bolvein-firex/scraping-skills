---
name: google-shopping-price-comparison-and-deal-finder
description: "Compare product prices across Google Shopping, PriceRunner, PriceSpy, Geizhals and Kakaku by keyword or product URL. Collect seller offers, shipping and totals, price ranges, specifications and price history. Output fields: source, title, price, rating, reviewCount and more, as JSON rows. Use it for requests like \"Google Shopping price comparison\", \"price monitoring\", \"deal tracking\", or a CSV/JSON export of public Google Shopping data."
---

# Google Shopping & Multi-Source Price Comparison Scraper

Compare product prices across Google Shopping, PriceRunner, PriceSpy, Geizhals and Kakaku by keyword or product URL. Collect seller offers, shipping and totals, price ranges, specifications and price history.

- Actor: https://apify.com/vexaloom-labs/google-shopping-price-comparison-and-deal-finder (ID `vexaloom-labs~google-shopping-price-comparison-and-deal-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-shopping-price-comparison-and-deal-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Shopping price comparison
- price monitoring
- deal tracking
- a repeatable export of public Google Shopping data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Product
- `price`: Price
- `currency`: Currency
- `merchant`: Merchant
- `rating`: Rating
- `reviewCount`: Reviews

All 54 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which price comparison source to query. Auto-detect picks PriceRunner for legacy PriceRunner fields or pasted product URLs and Google Shopping otherwise. |
| `mode` | string | no | search | What to collect: keyword search, product lookup by ID/URL, deals, or category browse. productPrices/productDetails and categoryBrowse are accepted aliases. |
| `queries` | array | no |  | Product keywords for search, deals and category mode. Legacy keyword/query keys are mapped in code. |
| `productIds` | array | no |  | Product or catalog IDs, viewer URLs, or product comparison page URLs. Google accepts IDs or viewer URLs; PriceRunner, PriceSpy, Geizhals and Kakaku accept their product URLs… |
| `category` | string | no |  | Department for category mode. Google and PriceRunner share consumer departments; Geizhals uses geizhalsCategory. |
| `geizhalsCategory` | string | no |  | Product category for Geizhals category mode (source=geizhals, mode=category). |
| `countryCode` | string | no | us | Market used for the domain, location hint and default price currency. Google supports 48 countries; PriceRunner uses uk/se/dk; PriceSpy uses uk/se/dk/no; Geizhals uses de/at… |
| `languageCode` | string | no | en | Interface and result language for Google Shopping (hl parameter). |
| `sortBy` | string | no |  | Client-side sort of the collected rows. Google ignores server-side sort on this page; other sources are sorted the same way after collection. |
| `condition` | string | no |  | Condition hint sent to Google and verified when the result card shows a condition. |
| `minPrice` | integer | no |  | Minimum price in the detected local currency. Applied through a Google shoprs filter where supported and verified on every output row. |
| `maxPrice` | integer | no |  | Maximum price in the detected local currency. Applied through a Google shoprs filter where supported and verified on every output row. |
| `onSale` | boolean | no | false | Ask Google for discounted products and keep rows with an observed original price or discount. |
| `freeShipping` | boolean | no | false | Ask Google for free-shipping products and keep rows whose delivery text says free. |

5 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "search",
  "queries": [
    "wireless earbuds"
  ],
  "countryCode": "us",
  "maxResultsPerQuery": 25,
  "includePriceHistory": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResultsPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~google-shopping-price-comparison-and-deal-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~google-shopping-price-comparison-and-deal-finder/runs" \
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
