---
name: global-b2b-supplier-finder-by-product-and-country
description: "Find B2B suppliers, manufacturers and wholesalers on Kompass, TradeKey, IQS Directory, TradeIndia, ExportersIndia and GLEIF by product, keyword or country, with contacts, MOQ, prices, certifications and company details. Output fields: source, companyName, phone, email, price and more, as JSON rows. Use it for requests like \"Global B2B supplier\", or a CSV/JSON export of public Global data."
---

# Global B2B Supplier Finder: Kompass, TradeKey & IQS

Find B2B suppliers, manufacturers and wholesalers on Kompass, TradeKey, IQS Directory, TradeIndia, ExportersIndia and GLEIF by product, keyword or country, with contacts, MOQ, prices, certifications and company details.

- Actor: https://apify.com/dataspryva/global-b2b-supplier-finder-by-product-and-country (ID `dataspryva~global-b2b-supplier-finder-by-product-and-country`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/global-b2b-supplier-finder-by-product-and-country/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find pump suppliers beyond your usual contact](https://www.youtube.com/shorts/DtERq3LcfPg)

## When to use

Use this skill when the user wants:

- Global B2B supplier
- a repeatable export of public Global data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `companyName`: Company Name
- `title`: Title
- `country`: Country
- `city`: City
- `phone`: Phone
- `email`: Email
- `price`: Price
- `productUrl`: Product Url
- `companyUrl`: Company Url

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchCompanies | Choose what to do: search by keyword, browse a country/type directory, browse activity/region URLs, or fetch profile URLs. |
| `query` | string | no | pumps | Company name, product, or service keyword (mode=searchCompanies). |
| `searchType` | string | no | all | Match all text, company names only, or products/services only (mode=searchCompanies). |
| `country` | string | no | DE | Kompass market used for search and directory browsing, and to filter records to that country. |
| `companyType` | string | no | any | Filter by company role. Directory mode opens the matching country path; search mode filters card roles. |
| `sector` | string | no | any | Kompass sector used by mode=browseDirectory. Choose any to skip the sector path. |
| `directoryUrls` | array | no | [] | Activity, region, sector, producer, distributor, service, importer, or exporter URLs (mode=browseCategoryOrRegion). Paste page URLs from any Kompass country site. |
| `companyUrls` | array | no | [] | Kompass company profile URLs or bare Kompass IDs such as IT0050676 (mode=companyDetails). |
| `includeDetails` | boolean | no | true | Fetch each company profile for contacts, address, legal IDs, executives, products, and catalogues. Turn this off for cheaper card-only searches. |
| `maxItems` | integer | no | 100 | Maximum number of company records to return. Status rows do not count toward this limit. |
| `maxPages` | integer | no | 5 | Maximum live keyword-search pages to read (mode=searchCompanies). Kompass exposes about five pages per keyword. |
| `archivePages` | integer | no | 8 | Wayback CDX index pages to scan per market when live pages are blocked (mode=searchCompanies). Each page holds about 1,700 archived company URLs. |

Example (`references/example-input.json`):

```json
{
  "includeDetails": false,
  "maxItems": 25,
  "maxPages": 1,
  "archivePages": 1,
  "mode": "searchCompanies"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~global-b2b-supplier-finder-by-product-and-country/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~global-b2b-supplier-finder-by-product-and-country/runs" \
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
