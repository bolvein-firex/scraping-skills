---
name: michigan-lara-and-multi-state-professional-license-lookup
description: "Verify professional and business licenses in Michigan, Illinois, Pennsylvania, New Jersey, New York, Virginia and California, plus Chicago and NYC business licenses, by name, number, type or location, with status, expiry and discipline. Output fields: source, licenseNumber, name, licenseStatus, licenseExpirationDate and more, as JSON rows. Use it for requests like \"Michigan LARA\", or a CSV/JSON export of public Michigan data."
---

# Michigan LARA & Multi-State Professional License Lookup

Verify professional and business licenses in Michigan, Illinois, Pennsylvania, New Jersey, New York, Virginia and California, plus Chicago and NYC business licenses, by name, number, type or location, with status, expiry and discipline.

- Actor: https://apify.com/crawlyth-forge/michigan-lara-professional-license-verification (ID `crawlyth-forge~michigan-lara-professional-license-verification`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/michigan-lara-and-multi-state-professional-license-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Michigan LARA
- a repeatable export of public Michigan data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `licenseNumber`: License Number
- `name`: Name
- `licenseType`: License Type
- `licenseStatus`: License Status
- `licenseExpirationDate`: License Expiration Date
- `county`: County
- `state`: State

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | michigan | Which public licence registry to query. Defaults to Michigan LARA so existing tasks keep working unchanged. |
| `mode` | string | no | search | Lookup mode. Each source uses its own supported modes; unsupported values fall back to that source's default mode. |
| `licenseType` | string | no |  | Licence / credential type. Values cover Michigan LARA, Illinois IDFPR, California DRE, NYC DCWP and Texas TDLR; other sources use profession/occupation fields. |
| `licenseNumber` | string | no |  | Exact licence number. Used for direct lookups where the source exposes one. |
| `licenseNumbers` | array | no | [] | One or more licence numbers for bulk lookup modes (Chicago profiles, Illinois, NYC, Virginia, Texas, CSLB, Washington DOL). |
| `formerLicenseNumber` | string | no |  | Older/legacy license number on file (Michigan LARA). |
| `firstName` | string | no |  | Licensee first name where the source supports name search. |
| `middleName` | string | no |  | Licensee middle name (Pennsylvania PALS). |
| `middleInitial` | string | no |  | Licensee middle initial (Michigan LARA). |
| `lastName` | string | no |  | Licensee last name where the source supports name search. |
| `organizationName` | string | no |  | Business, organization or facility name. Also accepts legacy businessName / businessEntityName keys in code. |
| `dbaTradeName` | string | no |  | Doing-business-as or trade name on file (Michigan LARA). |
| `county` | string | no |  | County name where the source supports county filtering (Michigan, Pennsylvania, Washington, Illinois, Texas). Case-insensitive. |
| `state` | string | no |  | US state (two-letter code). Used by Illinois, Pennsylvania and Virginia filters. |

54 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "licenseType": "Registered Nurse",
  "maxItems": 25,
  "keyword": "coffee shop",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~michigan-lara-professional-license-verification/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~michigan-lara-professional-license-verification/runs" \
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
