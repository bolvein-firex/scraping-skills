---
name: jobicy-remote-tech-and-it-jobs-scraper
description: "Remote tech and IT jobs from Jobicy's public feed, with keyword, region, industry, type, seniority, salary, company, and date filters; ID/URL lookup, batch status checks, and taxonomy export. Pages the full 7-day feed. Output fields: title, companyName, salaryMin, salaryMax, salaryCurrency and more, as JSON rows. Use it for requests like \"Jobicy remote tech scraper\", or a CSV/JSON export of public Jobicy data."
---

# Jobicy Remote Tech and IT Jobs Scraper

Remote tech and IT jobs from Jobicy's public feed, with keyword, region, industry, type, seniority, salary, company, and date filters; ID/URL lookup, batch status checks, and taxonomy export. Pages the full 7-day feed.

- Actor: https://apify.com/nimbryxo-studio/jobicy-remote-tech-and-it-jobs-scraper (ID `nimbryxo-studio~jobicy-remote-tech-and-it-jobs-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/jobicy-remote-tech-and-it-jobs-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Track competing remote roles in one sheet](https://www.youtube.com/shorts/xrWHTI4sdVM)

## When to use

Use this skill when the user wants:

- Jobicy remote tech scraper
- a repeatable export of public Jobicy data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `companyName`: Company Name
- `sector`: Sector
- `location`: Location
- `jobTypes`: Job Types
- `levels`: Levels
- `salaryMin`: Salary Min
- `salaryMax`: Salary Max
- `salaryCurrency`: Salary Currency
- `salaryPeriod`: Salary Period
- `datePosted`: Date Posted
- `jobUrl`: Job Url

All 19 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | What to collect: search the live feed, look up specific jobs, check whether stored jobs are still open, or export the filter taxonomies. |
| `query` | string | no |  | Text searched across Jobicy job content, for example 'python developer', 'react', or 'customer success'. Use 2-50 characters. Multiple words are matched together. |
| `geo` | string | no |  | Jobs open to this region or country. Use 'Anywhere' for roles open worldwide. |
| `industry` | string | no |  | Jobicy category, such as Software Engineering, Data Science & Analytics, or Marketing & Sales. |
| `jobTypes` | array | no | [] | Keep jobs matching any selected employment type. Leave empty for all types. |
| `levels` | array | no | [] | Keep jobs matching any selected seniority level. Leave empty for all levels. Jobs tagged 'Any' are only returned when no level is selected. |
| `companies` | array | no | [] | Keep only jobs from these companies (case-insensitive exact names). Leave empty for all companies. |
| `locationContains` | string | no |  | Extra text filter on the displayed location after fetching, for example 'USA' or 'Germany'. Leave empty for all locations. |
| `minSalary` | integer | no |  | Keep jobs whose effective salary upper bound is at least this number. Set salary currency and period for an exact comparison. |
| `maxSalary` | integer | no |  | Keep jobs whose effective salary lower bound is at most this number. Set salary currency and period for an exact comparison. |
| `salaryCurrency` | string | no |  | Only compare salaries in this currency. Leave empty to compare the source numbers as-is. |
| `salaryPeriod` | string | no |  | Only compare salaries with this pay period. Leave empty to compare the source numbers as-is. |
| `includeNoSalary` | boolean | no | true | When a salary, currency, or period filter is set, also keep jobs that do not disclose pay. |
| `postedSince` | string | no |  | ISO date or timestamp, for example 2026-11-20. The Jobicy feed covers the last 7 days. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "query": "python",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~jobicy-remote-tech-and-it-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~jobicy-remote-tech-and-it-jobs-scraper/runs" \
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
