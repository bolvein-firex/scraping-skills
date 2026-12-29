---
name: kleinanzeigen-classifieds-listing-and-attribute-scraper
description: "Scrape Kleinanzeigen.de classified ads by keyword, category, location or search URL. Returns price, price type, location, category, seller, dates, images, shipping and category-specific attributes. HTTP-only and cookieless. Output fields: title, price, priceCurrency, postalCode, city and more, as JSON rows. Use it for requests like \"Kleinanzeigen classifieds listing scraper\", or a CSV/JSON export of public Kleinanzeigen data."
---

# Kleinanzeigen Classifieds Listing & Attribute Scraper

Scrape Kleinanzeigen.de classified ads by keyword, category, location or search URL. Returns price, price type, location, category, seller, dates, images, shipping and category-specific attributes. HTTP-only and cookieless.

- Actor: https://apify.com/crawlyth-forge/kleinanzeigen-classifieds-listing-and-attribute (ID `crawlyth-forge~kleinanzeigen-classifieds-listing-and-attribute`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/kleinanzeigen-classifieds-listing-and-attribute-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Kleinanzeigen classifieds listing scraper
- a repeatable export of public Kleinanzeigen data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `listingId`: ID
- `title`: Title
- `price`: Price
- `priceCurrency`: Currency
- `priceType`: Price type
- `postalCode`: Postal code
- `city`: City
- `region`: Region
- `category`: Category
- `sellerName`: Seller
- `sellerType`: Seller type
- `datePostedISO`: Posted
- `imageCount`: Images
- `shippingAvailable`: Shipping
- `listingUrl`: Listing URL

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchUrls` | array | no |  | Kleinanzeigen search-result URLs. Paste any search, category or filtered search from the site. The actor adds its own filters and walks the pages. |
| `searchKeywords` | string | no |  | Search Kleinanzeigen by keyword, for example "BMW E61" or "iPhone 15 Pro". Combine with category, location and the filters below. |
| `category` | string | no |  | Restrict a keyword search to one top-level Kleinanzeigen category. |
| `location` | string | no |  | City, district or German postal code for a keyword search, for example "Berlin" or "10115". |
| `radiusKm` | string | no | 0 | Search radius around the location. Only used when a location is set. |
| `listingUrls` | array | no |  | Full Kleinanzeigen ad URLs to fetch individually without a search. Expired or removed ads are skipped. |
| `minPrice` | integer | no |  | Only return listings at or above this price. Applied on Kleinanzeigen and again on the returned records. |
| `maxPrice` | integer | no |  | Only return listings at or below this price. |
| `sellerType` | string | no |  | Show only private sellers, only commercial sellers, or both. |
| `adType` | string | no |  | Show only sale offers, only wanted ads, or both. |
| `sortBy` | string | no |  | Order used by Kleinanzeigen for the search results. |
| `shipping` | string | no |  | Show only ads that can be shipped, only local pickup, or both. |
| `buyNowOnly` | boolean | no | false | Keep only ads that can be bought directly through Kleinanzeigen. |
| `photosOnly` | boolean | no | false | Skip ads without a photo. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchUrls": [
    "https://www.kleinanzeigen.de/s-autos/k0c216"
  ],
  "maxItems": 25,
  "maxPages": 1,
  "scrapeDetails": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~kleinanzeigen-classifieds-listing-and-attribute/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~kleinanzeigen-classifieds-listing-and-attribute/runs" \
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
