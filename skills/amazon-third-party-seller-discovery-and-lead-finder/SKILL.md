---
name: amazon-third-party-seller-discovery-and-lead-finder
description: "Find third-party Amazon sellers behind keywords, categories, best-seller lists, brands or ASINs. Each seller row carries the published business name, address, country, VAT/registration, phone and email where shown, ratings over 30 days to lifetime, offer and FBA context, and optional buyer feedback. Output fields: sellerName, marketplace, businessName, positiveRatingPercent, ratingCountLifetime and more, as JSON rows. Use it for requests like \"Amazon Third-Party seller discovery\", or a CSV/JSON export of public Amazon data."
---

# Amazon Third-Party Seller Discovery & Lead Finder

Find third-party Amazon sellers behind keywords, categories, best-seller lists, brands or ASINs. Each seller row carries the published business name, address, country, VAT/registration, phone and email where shown, ratings over 30 days to lifetime, offer and FBA context, and optional buyer feedback.

- Actor: https://apify.com/xyrelith-data/amazon-seller-discovery-leads (ID `xyrelith-data~amazon-seller-discovery-leads`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-third-party-seller-discovery-and-lead-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Amazon Third-Party seller discovery
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `sellerName`: Seller
- `sellerId`: Seller ID
- `marketplace`: Marketplace
- `businessName`: Business name
- `businessCountry`: Country
- `positiveRatingPercent`: Positive %
- `ratingCountLifetime`: Lifetime count
- `offerCount`: Offers
- `fbaSharePercent`: FBA %

All 23 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | keyword | How seller leads are discovered. Keyword search, category page, best-seller list, brand search or a list of ASINs. |
| `keywords` | array | no | [] | Product keywords to search on each selected marketplace. Each search is paged until the product limit is reached, then the offers behind every product are read and their sellers… |
| `categoryUrls` | array | no | [] | Amazon category pages or browse nodes, for example `https://www.amazon.com/b?node=172282,` `https://www.amazon.com/s?rh=n%3A172282` or just 172282. A URL keeps its own marketplace. |
| `bestSellerUrls` | array | no | [] | Amazon Best Sellers pages, for example `https://www.amazon.com/gp/bestsellers/electronics/` or an /zgbs/ path. The page's top-100 product ranking is read without a browser. |
| `brands` | array | no | [] | Brand names to search for, or Amazon brand-store URLs. A bare brand runs on every selected marketplace. |
| `asins` | array | no | [] | Product ASINs or product URLs whose every visible offer should be scanned. A URL keeps its own marketplace; a bare ASIN runs on the selected marketplaces. |
| `marketplaces` | array | no | ["amazon.com"] | Amazon stores to scan. Bare keywords, brands and ASINs run on every selected store; a pasted URL uses the store in the URL. |
| `maxProducts` | integer | no | 10 | How many product listings to inspect for each keyword, category, best-seller list, brand or ASIN input. Each product's offer list yields the sellers behind it. |
| `maxSellers` | integer | no | 50 | Hard cap on unique seller rows emitted across the whole run, after filters. The actor keeps reading products until this many sellers pass or the inputs are exhausted. |
| `maxOfferPages` | integer | no | 2 | How many pages of a product's All Offers Display to read. Each page holds up to 10 offers with their seller IDs. Two pages cover the featured offer plus 19 more. |
| `includeAllOffers` | boolean | no | false | When on, each product's offer list is paged until Amazon's own reported offer count is reached, instead of stopping at the offer-page limit. |
| `businessCountries` | array | no | [] | Keep only sellers whose published business address ends in one of these two-letter country codes, for example DE, GB or US. Leave empty to keep every country. |
| `excludeBusinessCountries` | array | no | [] | Drop sellers whose published business address ends in one of these two-letter country codes, for example CN or HK. |
| `minLifetimeRatings` | integer | no | 0 | Drop sellers below this lifetime rating count. Sellers Amazon shows no rating count for pass through. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "keywords": [
    "wireless charger"
  ],
  "maxProducts": 25,
  "maxSellers": 1,
  "maxOfferPages": 1,
  "maxFeedbackPerSeller": 0
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxProducts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-seller-discovery-leads/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-seller-discovery-leads/runs" \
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
