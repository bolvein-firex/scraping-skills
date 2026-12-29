---
name: linkedin-job-demand-and-salary-index
description: "Turn public LinkedIn job search into labour-market metrics per keyword and location: open-role counts, 24-hour and weekly new postings, hiring-company concentration, seniority mix and disclosed pay percentiles. No login. Output fields: keyword, location, companyName, openRoles, hiringVelocityScore and more, as JSON rows. Use it for requests like \"LinkedIn job demand\", or a CSV/JSON export of public LinkedIn data."
---

# LinkedIn Job Demand & Salary Index

Turn public LinkedIn job search into labour-market metrics per keyword and location: open-role counts, 24-hour and weekly new postings, hiring-company concentration, seniority mix and disclosed pay percentiles. No login.

- Actor: https://apify.com/crawlyth-forge/linkedin-job-demand-salary-index (ID `crawlyth-forge~linkedin-job-demand-salary-index`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/linkedin-job-demand-and-salary-index/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- LinkedIn job demand
- a repeatable export of public LinkedIn data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `keyword`: Keyword
- `location`: Location
- `companyName`: Company
- `openRoles`: Open roles
- `newRoles24h`: New 24h
- `newRoles7d`: New 7d
- `hiringVelocityScore`: Velocity

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | marketIndex | marketIndex builds one row per keyword x location cell; companyBenchmark builds one row per company with sample diffing against the previous run. |
| `keywords` | array | no | [] | (mode=marketIndex) Role or skill keywords, one search per keyword x location. Example: "data engineer". |
| `locations` | array | no | [] | (mode=marketIndex) Countries, regions or cities in any language or a LinkedIn geoId (e.g. "Germany", "New York, NY", "geoId:103644278"). |
| `companies` | array | no | [] | (mode=companyBenchmark) Company names, LinkedIn company URLs/slugs, or numeric company IDs. Example: "Amazon" or "`https://www.linkedin.com/company/microsoft".` |
| `timePosted` | string | no | any | (mode=marketIndex) Base open-role count window. Company benchmarks always count all open roles and report 24-hour and 7-day counts separately. |
| `easyApply` | boolean | no | false | Restrict counts and samples to postings accepting Easy Apply. |
| `under10Applicants` | boolean | no | false | Restrict counts and samples to postings with fewer than 10 applicants at query time. |
| `companyIds` | array | no | [] | (mode=marketIndex) Optional numeric LinkedIn company IDs; every cell is then restricted to those employers. |
| `maxCells` | integer | no | 50 | Hard cap on output rows (keyword x location cells, or companies). |
| `maxSampledJobsPerCell` | integer | no | 60 | How many search-result cards to collect per cell, from 10 to 200. They feed the company, location, workplace and posting-age shares. |
| `maxJobDetailsPerCell` | integer | no | 20 | How many sampled postings to open for seniority, employment type, industry and disclosed salary. 0 disables detail enrichment. |
| `topCompaniesCount` | integer | no | 10 | How many hiring companies to list per market cell. |
| `includeSalaryStats` | boolean | no | true | Compute disclosed-salary percentiles from sampled postings. Turn off to skip salary parsing. |

Example (`references/example-input.json`):

```json
{
  "keywords": [
    "data engineer"
  ],
  "locations": [
    "Germany"
  ],
  "companies": [
    "Amazon"
  ],
  "maxCells": 1,
  "maxSampledJobsPerCell": 20,
  "maxJobDetailsPerCell": 5,
  "topCompaniesCount": 5,
  "mode": "marketIndex"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxSampledJobsPerCell` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~linkedin-job-demand-salary-index/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~linkedin-job-demand-salary-index/runs" \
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
