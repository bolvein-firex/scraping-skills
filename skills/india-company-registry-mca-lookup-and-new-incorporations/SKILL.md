---
name: india-company-registry-mca-lookup-and-new-incorporations
description: "Look up Indian companies by CIN, LLPIN or name, resolve directors by DIN, filter the MCA register by state, ROC, industry, type, status or incorporation-date window, and monitor new incorporations. No login, API key or proxy setup. Output fields: cin, llpin, din, name, status and more, as JSON rows. Use it for requests like \"India company registry\", or a CSV/JSON export of public India data."
---

# India Company Registry (MCA) Lookup & New Incorporations

Look up Indian companies by CIN, LLPIN or name, resolve directors by DIN, filter the MCA register by state, ROC, industry, type, status or incorporation-date window, and monitor new incorporations. No login, API key or proxy setup.

- Actor: https://apify.com/xyrelith-data/india-company-registry-mca-lookup (ID `xyrelith-data~india-company-registry-mca-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/india-company-registry-mca-lookup-and-new-incorporations/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- India company registry
- a repeatable export of public India data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `cin`: Cin
- `llpin`: Llpin
- `din`: Din
- `name`: Name
- `status`: Status
- `rocCode`: Roc Code
- `incorporationDate`: Incorporation Date
- `registrationDate`: Registration Date
- `state`: State

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byCIN | What to fetch. `byCIN` looks up companies/LLPs by CIN or LLPIN, `byName` resolves company names, `byDIN` resolves a director, `browse` filters the register, `newIncorporations`… |
| `cins` | array | no | [] | Corporate Identification Numbers (21 characters, e.g. `L17110MH1973PLC019786`) or LLPINs (e.g. `AAA-1206`). Used by `mode=byCIN`. |
| `names` | array | no | [] | Full or partial company names to search, e.g. `Tata Consultancy`. Used by `mode=byName`. |
| `dins` | array | no | [] | 8-digit Director Identification Numbers, e.g. `00001623`. Used by `mode=byDIN`. |
| `state` | string | no |  | Restrict browse/new-incorporation results to one state or union territory. |
| `rocCode` | string | no |  | Restrict to one ROC office. Values follow the MCA/register labels, including the post-2026 split offices. |
| `industry` | string | no |  | Broad National Industrial Classification section used by the register's directory filter. |
| `nicCode` | string | no |  | Exact or prefix NIC activity code, e.g. `62013` or `62`. Filtered against the code embedded in each CIN. |
| `companyType` | string | no |  | Legal form filter, e.g. private limited, public limited, OPC, LLP or Section 8 company. |
| `status` | string | no |  | Registration status filter. |
| `ageCategory` | string | no |  | Age band filter for browse mode. |
| `paidUpCapitalRange` | string | no |  | Paid-up capital band filter for browse mode. |
| `listingStatus` | string | no |  | Listed or unlisted filter for browse mode. |
| `incorporatedFrom` | string | no |  | Start of the incorporation-date window (YYYY-MM-DD). When set, browse uses exact-date register pages. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "cins": [
    "L17110MH1973PLC019786"
  ],
  "includeDirectorAppointments": false,
  "maxItems": 25,
  "mode": "byCIN"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~india-company-registry-mca-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~india-company-registry-mca-lookup/runs" \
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
