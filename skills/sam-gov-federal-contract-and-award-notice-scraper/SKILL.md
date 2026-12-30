---
name: sam-gov-federal-contract-and-award-notice-scraper
description: "Search US federal contract opportunities and award notices on SAM.gov by keyword, NAICS/PSC code, set-aside, state, agency, award number and date range, or fetch specific notices by ID or URL. No API key, account or cookie required; returns full details, contacts and attachment links. Output fields: title, department, agency, postedDate, responseDeadline and more, as JSON rows. Use it for requests like \"SAM.gov federal contract scraper\", or a CSV/JSON export of public SAM.gov data."
---

# SAM.gov Federal Contract & Award Notice Scraper

Search US federal contract opportunities and award notices on SAM.gov by keyword, NAICS/PSC code, set-aside, state, agency, award number and date range, or fetch specific notices by ID or URL. No API key, account or cookie required; returns full details, contacts and attachment links.

- Actor: https://apify.com/crawlyth-forge/sam-gov-federal-contract-and-award-notice-scraper (ID `crawlyth-forge~sam-gov-federal-contract-and-award-notice-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/sam-gov-federal-contract-and-award-notice-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- SAM.gov federal contract scraper
- a repeatable export of public SAM.gov data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `noticeId`: Notice Id
- `title`: Title
- `department`: Department
- `agency`: Agency
- `postedDate`: Posted Date
- `responseDeadline`: Response Deadline
- `naicsCode`: Naics Code
- `setAside`: Set Aside
- `awardAmount`: Award Amount
- `awardeeName`: Awardee Name

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `operation` | string | no | search | Search notices with filters, or fetch specific notices by ID or sam.gov URL. |
| `mode` | string | no |  | Legacy mode value accepted for backward compatibility. Use `operation` instead. |
| `searchQuery` | string | no |  | Words to match in notice titles and descriptions. Leave empty to browse by filters only. |
| `matchMode` | string | no | ALL | How multiple keywords must match. Best match sorting uses relevance when keywords are set. |
| `noticeType` | string | no |  | Restrict results to one notice type, such as solicitations or award notices. |
| `naicsCode` | string | no |  | One or more NAICS codes, comma-separated. Ranges are accepted, e.g. 541511,541512 or 561730-561740. |
| `pscCode` | string | no |  | One or more PSC codes, comma-separated, e.g. D302 or 7A21. |
| `setAside` | string | no |  | Small-business and socioeconomic set-aside designation. |
| `organizationId` | string | no |  | Optional SAM.gov federal organization ID, or a comma-separated list, to restrict results to specific departments, agencies or offices. |
| `placeOfPerformanceState` | string | no |  | US state or territory where the work will be performed. |
| `placeOfPerformanceCountry` | string | no |  | Three-letter country code, e.g. USA. Leave empty for all countries. |
| `postedFrom` | string | no |  | Only notices published on or after this date (YYYY-MM-DD). |
| `postedTo` | string | no |  | Only notices published on or before this date (YYYY-MM-DD). |
| `responseFrom` | string | no |  | Only notices whose response deadline is on or after this date (YYYY-MM-DD). |

11 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "software",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~sam-gov-federal-contract-and-award-notice-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~sam-gov-federal-contract-and-award-notice-scraper/runs" \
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
