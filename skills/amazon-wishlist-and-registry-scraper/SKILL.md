---
name: amazon-wishlist-and-registry-scraper
description: "Scrape public/shareable Amazon wishlists, gift lists, baby registries, and wedding registries from URLs or bare wishlist IDs. Get list metadata, event dates, item ASINs, prices, quantities needed/purchased, priority, ratings, and comments. Output fields: title, accessClassification, asin, price, rating and more, as JSON rows. Use it for requests like \"Amazon wishlist scraper\", or a CSV/JSON export of public Amazon data."
---

# Amazon Wishlist & Registry Scraper

Scrape public/shareable Amazon wishlists, gift lists, baby registries, and wedding registries from URLs or bare wishlist IDs. Get list metadata, event dates, item ASINs, prices, quantities needed/purchased, priority, ratings, and comments.

- Actor: https://apify.com/dataspryva/amazon-wishlist-and-registry-scraper (ID `dataspryva~amazon-wishlist-and-registry-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-wishlist-and-registry-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Compare public registry prices in one sheet](https://www.youtube.com/shorts/iUm8vtUsx-4)

## When to use

Use this skill when the user wants:

- Amazon wishlist scraper
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `accessClassification`: Access Classification
- `asin`: Asin
- `price`: Price
- `requestedQuantity`: Requested Quantity
- `purchasedQuantity`: Purchased Quantity
- `eventDate`: Event Date
- `description`: Description
- `rating`: Rating

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `listUrls` | array | no |  | Direct, public/shareable Amazon list URLs. Accepted shapes: `/hz/wishlist/ls/`, the mobile `/gp/aw/ls?lid=`, `/gp/registry/wishlist/`, `/baby-reg//`, `/wedding/guest-view/` (or… |
| `listIds` | array | no |  | Bare wishlist IDs copied from a list URL (for example `2PBHI0DGWAAAF` from `/hz/wishlist/ls/2PBHI0DGWAAAF`). Each ID is opened on the marketplace selected below. |
| `marketplace` | string | no | amazon.com | Amazon marketplace used to build URLs from `listIds`. Ignored for `listUrls` because each URL already carries its own marketplace. |
| `maxItems` | integer | no | 100 | Hard cap on the number of list items scraped per list URL. The full list is followed through Amazon's own pagination until this cap is reached or the list ends. |
| `sortBy` | string | no |  | Sort order for wishlist items, matching the sort control shown on the live wishlist page. Registry pages expose their own fixed sort set; unsupported values fall back to the… |
| `proxyConfiguration` | object | no | {"useApifyProxy":true} | Apify proxy used to fetch list pages. Defaults to the free AUTO (datacenter) group; the actor escalates to a residential session automatically only if a block is detected. |

Example (`references/example-input.json`):

```json
{
  "listUrls": [
    "https://www.amazon.com/hz/wishlist/ls/2PBHI0DGWAAAF"
  ],
  "maxItems": 20
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~amazon-wishlist-and-registry-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~amazon-wishlist-and-registry-scraper/runs" \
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
