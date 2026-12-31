---
name: get-in-it-jobs-and-employer-directory-scraper
description: "Pull German IT job listings from get-in-it.de by career field, degree, state or keyword, fetch full job postings with salary and requirements, or browse the employer directory with full company profiles. Output fields: title, companyName, primaryLocation, careerFields, homeOffice and more, as JSON rows. Use it for requests like \"Get-in-IT jobs scraper\", or a CSV/JSON export of public Get-in-IT data."
---

# Get-in-IT Jobs & Employer Directory Scraper

Pull German IT job listings from get-in-it.de by career field, degree, state or keyword, fetch full job postings with salary and requirements, or browse the employer directory with full company profiles.

- Actor: https://apify.com/crawlyth-forge/get-in-it-jobs-and-employer-directory-scraper (ID `crawlyth-forge~get-in-it-jobs-and-employer-directory-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/get-in-it-jobs-and-employer-directory-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Get-in-IT jobs scraper
- a repeatable export of public Get-in-IT data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `companyName`: Company Name
- `primaryLocation`: Primary Location
- `careerFields`: Career Fields
- `homeOffice`: Home Office
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `careerFields` | array | no | [] | Filter jobs by one or more IT career fields (mode=search). Leave empty for all career fields; select several to match ANY of them. |
| `studySubjects` | array | no | [] | Filter jobs by the study subject(s) they target (mode=search). Leave empty for all subjects; select several to match ANY of them. |
| `degrees` | array | no | [] | Filter jobs by required degree level(s) (mode=search). Leave empty for all levels; select several to match ANY of them. |
| `states` | array | no | [] | Filter jobs (mode=search) or companies (mode=companies) by one or more German federal states. Leave empty for all states; select several to match ANY of them. |
| `cities` | array | no | [] | Only jobs (mode=search) or companies (mode=companies) within `radiusKm` of one or more German cities. Enter city names as shown on get-in-it.de, e.g. Berlin, München, Köln. |
| `radiusKm` | integer | no | 25 | Search radius around each selected city (mode=search or mode=companies; used only when `cities` is set). |
| `branches` | array | no | [] | Filter companies by one or more industries (mode=companies). Leave empty for all industries; select several to match ANY of them. |
| `companySizes` | array | no | [] | Filter companies by size category (mode=companies). Leave empty for all sizes; select several to match ANY of them. |
| `keyword` | string | no |  | mode=search: only keep jobs matching every word of this text against title, company name, location, or career field (case-insensitive). |
| `homeOfficeOnly` | boolean | no | false | Only keep jobs that offer home-office / remote work (mode=search). |
| `companyIds` | array | no | [] | mode=search: only keep jobs from these employers' numeric company IDs (matches ANY of the listed IDs). |
| `companyNames` | array | no | [] | Restrict to one or more employers by name (mode=search and mode=companyDetails), or keep only matching companies (mode=companies). |
| `jobIds` | array | no | [] | Job IDs, `p` slugs, or full job URLs (e.g. `310856`, `p310856`, `https://www.get-in-it.de/jobsuche/p310856`). |

1 more optional field on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "careerFields": [
    "anwendungsentwicklung"
  ],
  "maxItems": 25,
  "mode": "search",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~get-in-it-jobs-and-employer-directory-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~get-in-it-jobs-and-employer-directory-scraper/runs" \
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
