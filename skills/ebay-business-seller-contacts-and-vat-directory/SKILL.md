---
name: ebay-business-seller-contacts-and-vat-directory
description: "Build deduplicated B2B lead lists from eBay UK and EU business seller disclosures: company name, registered address, phone, email, VAT number and company registration number, with feedback and store stats. Output fields: sellerUsername, businessName, companyName, email, phone and more, as JSON rows. Use it for requests like \"eBay business seller contacts\", or a CSV/JSON export of public eBay data."
---

# eBay Business Seller Contacts & VAT Directory

Build deduplicated B2B lead lists from eBay UK and EU business seller disclosures: company name, registered address, phone, email, VAT number and company registration number, with feedback and store stats.

- Actor: https://apify.com/crawlyth-forge/ebay-business-seller-directory (ID `crawlyth-forge~ebay-business-seller-directory`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/ebay-business-seller-contacts-and-vat-directory/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- eBay business seller contacts
- a repeatable export of public eBay data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `sellerUsername`: Seller Username
- `businessName`: Business Name
- `companyName`: Company Name
- `city`: City
- `postalCode`: Postal Code
- `countryCode`: Country Code
- `vatNumber`: Vat Number
- `tradeRegisterNumber`: Trade Register Number
- `email`: Email
- `phone`: Phone
- `matchingListingsCount`: Matching Listings Count
- `marketplace`: Marketplace
- `storeUrl`: Store Url

All 22 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find sellers: search live listings by keyword or category, look up seller usernames, read item IDs/URLs, or route a mixed list of eBay URLs. |
| `searchQueries` | array | no |  | (mode=search) Keywords to search on each selected marketplace. Every keyword is searched separately and sellers are deduplicated across them. |
| `categoryIds` | array | no |  | (mode=search) eBay category IDs to browse instead of, or together with, keywords. Paste numeric IDs such as 9355 (mobile phones) or a category URL. |
| `sellerUsernames` | array | no |  | (mode=sellers) eBay usernames or seller/store profile URLs. Each seller's feedback profile is checked, then one active listing is read for the legal contact block. |
| `itemIds` | array | no |  | (mode=items) eBay item IDs or full listing URLs. Bare IDs are read on the first selected marketplace; a listing URL is read on its own marketplace. |
| `startUrls` | array | no |  | (mode=urls) Mixed eBay listing, seller, store, search or category URLs. Each URL is routed to the matching lookup path. |
| `marketplaces` | array | no | ["ebay.co.uk"] | eBay sites to query (mode=search, sellers, items). EU and UK sites publish the business seller legal block; duplicates are kept once per marketplace. |
| `condition` | string | no | any | (mode=search) Restrict discovered listings to a condition group using eBay's own condition filter. |
| `minPrice` | number | no |  | (mode=search) Only discover listings at or above this price, in the marketplace currency. Leave empty for no minimum. |
| `maxPrice` | number | no |  | (mode=search) Only discover listings at or below this price, in the marketplace currency. Leave empty for no maximum. |
| `sortBy` | string | no | relevance | (mode=search) How eBay orders search results while discovering sellers. |
| `sellerCountries` | array | no |  | Keep only sellers whose registered business address is in these ISO country codes. Select from the list or type any code (for example GB, DE, FR, IT, ES, NL, PL, CN, US). |
| `minFeedbackScore` | integer | no | 0 | Skip sellers whose eBay feedback score is below this number. Sellers without a readable feedback score are skipped when this is above 0. |
| `minMatchingListings` | integer | no | 1 | Keep only sellers with at least this many listings in the scanned results. Raise it to focus on high-volume sellers. |

8 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "sellers",
  "searchQueries": [
    "iphone 13"
  ],
  "sellerUsernames": [
    "musicmagpie"
  ],
  "includeStoreDetails": false,
  "maxSellers": 1,
  "maxListingsToScan": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxListingsToScan` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~ebay-business-seller-directory/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~ebay-business-seller-directory/runs" \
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
