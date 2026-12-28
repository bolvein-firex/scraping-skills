---
name: amazon-pharmacy-prescription-price-and-prime-discount-lookup
description: "Look up Amazon Pharmacy cash, Prime and average insurance prices for US prescriptions by drug name, product URL or a bulk drug/strength/quantity list. Rows include retail price, Prime discount, supply, form, strength, Rx flag and RxPass eligibility. Output fields: drugName, strength, dosageForm, retailPrice, primePrice and more, as JSON rows. Use it for requests like \"Amazon pharmacy prescription price\", or a CSV/JSON export of public Amazon data."
---

# Amazon Pharmacy Prescription Price & Prime Discount Lookup

Look up Amazon Pharmacy cash, Prime and average insurance prices for US prescriptions by drug name, product URL or a bulk drug/strength/quantity list. Rows include retail price, Prime discount, supply, form, strength, Rx flag and RxPass eligibility.

- Actor: https://apify.com/crawlyth-forge/amazon-pharmacy-price-lookup (ID `crawlyth-forge~amazon-pharmacy-price-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-pharmacy-prescription-price-and-prime-discount-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Amazon pharmacy prescription price
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `drugName`: Drug Name
- `strength`: Strength
- `dosageForm`: Dosage Form
- `quantityLabel`: Quantity Label
- `retailPrice`: Retail Price
- `primePrice`: Prime Price
- `primeDiscountPercent`: Prime Discount Percent
- `rxPassEligible`: Rx Pass Eligible

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find the medications to price. |
| `searchQueries` | array | no | ["atorvastatin"] | One or more generic or brand drug names, e.g. `atorvastatin`, `Lipitor`, `metformin ER`. Every query is searched and all matching products are priced. |
| `sortBy` | string | no | relevance | Order of the Amazon search result pages (mode=search). |
| `startUrls` | array | no | [] | Amazon Pharmacy product URLs, `pharmacy.amazon.com/dp/...` links or `amazon.com/dp/...` links (mode=byUrl). Use `asins` for bare IDs. |
| `asins` | array | no | [] | Bare Amazon ASINs such as `B0846GFL6G` (mode=byUrl). Combine with product URLs if you like. |
| `bulkDrugs` | array | no | [] | Each entry is a drug to resolve and price. Optional per-entry strength, form, quantity and days supply narrow the matching options. |
| `strength` | string | no |  | Only keep options whose strength contains this text, e.g. `80 MG`. Leave empty for all strengths. |
| `dosageForm` | string | no | any | Only keep options in this dosage form. Leave on Any for all forms. |
| `daysSupply` | integer | no |  | Only keep options for exactly this many days of supply, e.g. `30` or `90`. Leave empty for all supply lengths. |
| `dailyDose` | string | no | any | Only keep options for this many units per day. |
| `quantity` | integer | no |  | Only keep options with exactly this many units. Leave empty for all quantities. |
| `drugType` | string | no | any | Keep only generic products, only brand products, or both. |
| `includeRxPass` | boolean | no | true | Check Amazon's RxPass medication list and flag products included in the $5/month RxPass subscription. |
| `includeMedicationSummary` | boolean | no | true | Add the headings from the product page's medication summary (about, usage, side effects, interactions). |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "includeRxPass": false,
  "maxSearchPages": 1,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-pharmacy-price-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-pharmacy-price-lookup/runs" \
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
