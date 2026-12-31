---
name: san-francisco-building-permit-lookup-scraper
description: "Search San Francisco's official building permit records by type, status, neighborhood, district, zip code, use, construction type, cost or date range, look up by permit number, address, or assessor block and lot, and optionally include contractor, architect and engineer contacts. Output fields: permitNumber, permitTypeDefinition, status, fullAddress, neighborhood and more, as JSON rows. Use it for requests like \"San francisco building permit scraper\", or a CSV/JSON export of public San data."
---

# San Francisco Building Permit Lookup Scraper

Search San Francisco's official building permit records by type, status, neighborhood, district, zip code, use, construction type, cost or date range, look up by permit number, address, or assessor block and lot, and optionally include contractor, architect and engineer contacts.

- Actor: https://apify.com/crawlyth-forge/san-francisco-building-permit-lookup-scraper (ID `crawlyth-forge~san-francisco-building-permit-lookup-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/san-francisco-building-permit-lookup-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- San francisco building permit scraper
- a repeatable export of public San data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `permitNumber`: Permit Number
- `permitTypeDefinition`: Permit Type Definition
- `status`: Status
- `fullAddress`: Full Address
- `neighborhood`: Neighborhood
- `filedDate`: Filed Date
- `issuedDate`: Issued Date
- `estimatedCost`: Estimated Cost
- `description`: Description

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no |  | Free-text search across permit description, address, and other text fields (mode=search). Leave blank to browse without a text query. |
| `descriptionKeyword` | string | no |  | Case-insensitive substring match on the permit's work description. Example: `kitchen remodel`. |
| `permitNumbers` | array | no | [] | Exact SF DBI permit numbers to fetch. Example: `201903226060`. |
| `streetNumber` | string | no |  | Building street number. Example: `760`. |
| `streetName` | string | no |  | Street name, without the suffix (St/Ave/Blvd). Example: `Market`. |
| `streetSuffix` | string | no |  | Optional street suffix to narrow the address match. Example: `St`. |
| `unit` | string | no |  | Optional unit/suite number to narrow the address match. |
| `block` | string | no |  | Assessor's block number. Example: `3537`. |
| `lot` | string | no |  | Assessor's lot number. Example: `027`. |
| `permitType` | string | no |  | Filter to a single DBI permit type. |
| `status` | string | no |  | Filter to a single current permit status. |
| `neighborhood` | string | no |  | Filter to a single SF analysis neighborhood. |
| `supervisorDistrict` | string | no |  | Filter to a single SF Board of Supervisors district (1-11). |

26 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "search",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~san-francisco-building-permit-lookup-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~san-francisco-building-permit-lookup-scraper/runs" \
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
