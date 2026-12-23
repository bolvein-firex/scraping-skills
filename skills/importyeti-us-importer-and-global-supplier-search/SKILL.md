---
name: importyeti-us-importer-and-global-supplier-search
description: "Search US importers and suppliers by company, product, or HS code, or load US import, US export, and Mexico profiles with partners, lanes, carriers, HS/HTS data, contacts, and optional BOL shipment rows. Output fields: companyName, dataset, country, address, totalShipments and more, as JSON rows. Use it for requests like \"ImportYeti US importer\", or a CSV/JSON export of public ImportYeti data."
---

# ImportYeti US Importer & Global Supplier Search

Search US importers and suppliers by company, product, or HS code, or load US import, US export, and Mexico profiles with partners, lanes, carriers, HS/HTS data, contacts, and optional BOL shipment rows.

- Actor: https://apify.com/nimbryxo-studio/importyeti-us-importer-and-global-supplier-search (ID `nimbryxo-studio~importyeti-us-importer-and-global-supplier-search`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/importyeti-us-importer-and-global-supplier-search/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [The importer profiles your shortlist misses](https://www.youtube.com/shorts/tova28w1KgU)

## When to use

Use this skill when the user wants:

- ImportYeti US importer
- a repeatable export of public ImportYeti data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `companyName`: Company Name
- `dataset`: Dataset
- `country`: Country
- `address`: Address
- `totalShipments`: Total Shipments
- `shipments12m`: Shipments12m
- `mostRecentShipment`: Most Recent Shipment
- `bol`: Bol
- `date`: Date
- `counterpartyName`: Counterparty Name
- `hsCode`: Hs Code
- `companyUrl`: Company Url

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchImporters | What to do. Search by keyword, load specific company/supplier profiles, or explore an HS code. |
| `query` | string | no | electronics | Company name or product keyword for searchImporters/searchSuppliers. Optional in companyProfile (a profile URL here is used when startUrls is empty) and in searchByHsCode (a… |
| `startUrls` | array | no | [] | For companyProfile: ImportYeti profile URLs or paths. Accepts company/..., supplier/..., us-export/company/..., mx/company/..., and mx/supplier/... (e.g. |
| `hsCode` | string | no |  | For searchByHsCode: 2-10 digits. 2-digit chapters (84) and 4-digit headings (8418) load their page directly; 6+ digit subheadings use the HS search API (e.g. 841810 or 8418.10). |
| `maxItems` | integer | no | 20 | Maximum number of dataset records across companies, HS summaries, and shipment rows. |
| `includeShipments` | boolean | no | false | Add one record per recent bill of lading with recordType=shipment. US import profiles expose up to 100 recent BOLs (two 50-row views merged by BOL); US export and Mexico profiles… |
| `since` | string | no |  | Optional recency filter, YYYY-MM-DD or DD/MM/YYYY. Applies to shipment dates and to a company's most recent shipment date. Records without a date are excluded when this is set. |
| `addressContains` | string | no |  | Optional case-insensitive filter on the company or supplier address, e.g. a state, city, or street keyword. |
| `proxyConfiguration` | object | no | {"useApifyProxy":true} | Optional proxy settings. ImportYeti allows about 25 requests per IP before a login wall; Apify Proxy AUTO (included in the plan) rotates exit IPs. No residential proxy is required. |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "searchImporters"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~importyeti-us-importer-and-global-supplier-search/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~importyeti-us-importer-and-global-supplier-search/runs" \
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
