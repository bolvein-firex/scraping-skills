---
name: german-company-register-and-annual-accounts-lookup
description: "Search German companies in the commercial register by name, register number, court, city or legal form, open profiles with address, purpose, capital, officers and history, and list Bundesanzeiger annual-account filings with fiscal years and dates. Output fields: companyName, legalForm, registerNumber, registerCourt, city and more, as JSON rows. Use it for requests like \"German company register\", or a CSV/JSON export of public German data."
---

# German Company Register & Annual Accounts Lookup

Search German companies in the commercial register by name, register number, court, city or legal form, open profiles with address, purpose, capital, officers and history, and list Bundesanzeiger annual-account filings with fiscal years and dates.

- Actor: https://apify.com/crawlyth-forge/german-company-register-annual-accounts (ID `crawlyth-forge~german-company-register-annual-accounts`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/german-company-register-and-annual-accounts-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- German company register
- a repeatable export of public German data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `companyName`: Company Name
- `legalForm`: Legal Form
- `registerType`: Register Type
- `registerNumber`: Register Number
- `registerCourt`: Register Court
- `city`: City
- `status`: Status
- `publicationTitle`: Publication Title
- `publicationDate`: Publication Date
- `fiscalYear`: Fiscal Year

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: register search, one company profile, a filing list, or annual accounts for one company. |
| `companyName` | string | no |  | Registered company name or part of it (mode=search/details/filings/accounts). Example: `Siemens Aktiengesellschaft`, `Muster Maschinenbau GmbH`. |
| `companyUrl` | string | no |  | A Handelsregister or Unternehmensregister URL for the company (mode=details). Register number, court and name are read from the URL. |
| `registerNumber` | string | no |  | Register number with or without type, e.g. `HRB 123456`, `HRA 4321`, `PR 123`, `VR 4567`, `GnR 89`. |
| `registerCourt` | string | no |  | Court name or court code, e.g. `München`, `Amtsgericht München`, `D2601`. |
| `city` | string | no |  | Filter companies by registered seat or search by city when no company name is given. |
| `federalState` | string | no | any | Restrict Handelsregister searches to one federal state. |
| `legalForm` | string | no | any | Filter by legal form. Applied to register search results and used in Handelsregister search. |
| `status` | string | no | any | Keep current companies, deleted companies, or both. |
| `includeDeleted` | boolean | no | false | Include deleted register entries in Handelsregister searches. |
| `publicationArea` | string | no | all | Bundesanzeiger/Unternehmensregister publication area. `accounting` returns annual accounts and financial reports. |
| `dateFrom` | string | no |  | Earliest publication date in `YYYY-MM-DD` format (mode=filings/accounts). |
| `dateTo` | string | no |  | Latest publication date in `YYYY-MM-DD` format (mode=filings/accounts). |
| `companyNameMustMatch` | boolean | no | false | Keep only publications whose company name matches `companyName` exactly (mode=filings/accounts). |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "companyName": "Siemens Aktiengesellschaft",
  "maxItems": 25,
  "includeOfficers": false,
  "includeHistory": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~german-company-register-annual-accounts/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~german-company-register-annual-accounts/runs" \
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
