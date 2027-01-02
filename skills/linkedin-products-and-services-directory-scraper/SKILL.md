---
name: linkedin-products-and-services-directory-scraper
description: "Scrape LinkedIn's public Services marketplace and Products catalog. Get service providers by category and US city, or products by category, search and URL, with ratings, reviews, vendors, target roles, customers and related products. No login needed. Output fields: providerName, productName, serviceCategoryName, category, rating and more, as JSON rows. Use it for requests like \"LinkedIn products scraper\", or a CSV/JSON export of public LinkedIn data."
---

# LinkedIn Products & Services Directory Scraper

Scrape LinkedIn's public Services marketplace and Products catalog. Get service providers by category and US city, or products by category, search and URL, with ratings, reviews, vendors, target roles, customers and related products. No login needed.

- Actor: https://apify.com/xyrelith-data/linkedin-products-services-directory (ID `xyrelith-data~linkedin-products-services-directory`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/linkedin-products-and-services-directory-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- LinkedIn products scraper
- a repeatable export of public LinkedIn data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `providerName`: Provider Name
- `productName`: Product Name
- `serviceCategoryName`: Service Category Name
- `category`: Category
- `location`: Location
- `rating`: Rating
- `vendorName`: Vendor Name

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | services | Which LinkedIn public directory to scrape. |
| `serviceCategories` | array | no | [] | Service categories as slugs, display names or URLs, e.g. `accountants`, `Graphic Design`, or `https://www.linkedin.com/services/graphic-designers`. |
| `serviceCities` | array | no | [] | Optional city pages per category, e.g. `us/newark-nj`, `newark-nj`, or a full `/services/accountants/us/newark-nj` URL. LinkedIn's guest city index currently lists US cities only. |
| `serviceKeyword` | string | no |  | Keep only providers whose name, services, summary or location contains this text (case-insensitive). |
| `minRating` | number | no |  | Drop rated providers below this average rating (0-5). Providers with no displayed rating are kept. |
| `hasReviewsOnly` | boolean | no | false | Keep only providers with at least one displayed review. |
| `productCategories` | array | no | [] | Product categories as slugs, display names or URLs, e.g. `customer-relationship-management-software` or `Recruiting Software`. |
| `productSearchQueries` | array | no | [] | Keywords for LinkedIn's public product search, e.g. `crm`, `payroll`, `analytics`. |
| `productUrls` | array | no | [] | Direct product pages, e.g. `https://www.linkedin.com/products/salesforce-sales-cloud/` or `salesforce-sales-cloud`. |
| `includeAllProductCategories` | boolean | no | false | When no product target is supplied, walk every category in the public browse index instead of the products home page. |
| `includeProductDetails` | boolean | no | true | Enrich each product with its public detail page: intended roles, website, media titles, featured customers, similar products and the vendor portfolio. |
| `includeCategoryInsights` | boolean | no | true | Attach the category's total product count and its 'Used by' job-title counts to each product. |
| `includeRelatedProducts` | boolean | no | false | Follow similar-product and vendor-portfolio links to reach products beyond a category's top 10 guest cards. |
| `relatedDepth` | string | no | 1 | How many hops to follow when related-product crawling is enabled (mode=products). |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "serviceCategories": [
    "accountants"
  ],
  "includeProductDetails": false,
  "includeCategoryInsights": false,
  "maxItems": 25,
  "rehostImages": false,
  "mode": "services"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~linkedin-products-services-directory/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~linkedin-products-services-directory/runs" \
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
