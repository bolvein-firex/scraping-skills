---
name: commercialrealestate-com-au-sold-lease-listing-finder
description: "Search Australian commercial property listings by state and category across for-sale, for-lease, sold and business-for-sale, with price, address, agency and GPS details per listing. Output fields: displayableAddress, suburb, state, price, mainCategory and more, as JSON rows. Use it for requests like \"CommercialRealEstate.com.au sold, lease listing\", or a CSV/JSON export of public CommercialRealEstate.com.au data."
---

# CommercialRealEstate.com.au Sold, Lease Listing Finder

Search Australian commercial property listings by state and category across for-sale, for-lease, sold and business-for-sale, with price, address, agency and GPS details per listing.

- Actor: https://apify.com/crawlyth-forge/commercialrealestate-com-au-sold-lease-listing (ID `crawlyth-forge~commercialrealestate-com-au-sold-lease-listing`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/commercialrealestate-com-au-sold-lease-listing-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- CommercialRealEstate.com.au sold, lease listing
- a repeatable export of public CommercialRealEstate.com.au data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `displayableAddress`: Displayable Address
- `suburb`: Suburb
- `state`: State
- `price`: Price
- `saleType`: Sale Type
- `mainCategory`: Main Category
- `areaDisplay`: Area Display
- `agencyName`: Agency Name
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Choose how to find listings: build a search from filters, or provide specific URLs. |
| `listingMode` | string | no | sold | Which type of listings to scrape (used in Search mode). |
| `states` | array | no |  | Limit results to one or more Australian states/territories (used in Search mode). Leave empty for all of Australia. |
| `propertyType` | string | no |  | Filter by commercial property category (used in Search mode; business listings use their own categories and ignore this). Leave empty for all types. |
| `locationSlug` | string | no |  | Specific location slug from a CRE URL, e.g. 'sydney-nsw', 'melbourne-vic-3000', or 'brisbane-qld'. Overrides States filter. |
| `keyword` | string | no |  | Keyword to search for in listing titles and descriptions, e.g. 'warehouse', 'childcare', 'petrol station'. |
| `startUrls` | array | no |  | List of commercialrealestate.com.au search-result or individual property URLs to scrape (used in Start URLs mode). |
| `maxItems` | integer | no | 20 | Maximum number of listings to return. Results are fetched 20 per page and pagination is followed automatically, up to the site’s 10,000-listing limit per search. |
| `proxyConfiguration` | object | no |  | Optional custom proxy. Leave empty: the actor uses direct requests and switches to an Australian residential Apify proxy automatically only when the site blocks a listing type… |

Example (`references/example-input.json`):

```json
{
  "states": [
    "NSW"
  ],
  "startUrls": [
    {
      "url": "https://www.commercialrealestate.com.au/sold/nsw/offices/"
    }
  ],
  "maxItems": 25,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~commercialrealestate-com-au-sold-lease-listing/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~commercialrealestate-com-au-sold-lease-listing/runs" \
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
