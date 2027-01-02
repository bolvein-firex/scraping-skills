---
name: monster-jobs-salaries-and-company-careers-extractor
description: "Search Monster job postings by keyword and location, pull every open role at a company, or fetch full job details with salary, remote status, skills, benefits, provider and apply links. Output fields: title, company, salaryMin, salaryMax, salaryCurrency and more, as JSON rows. Use it for requests like \"Monster jobs, salaries scraper\", or a CSV/JSON export of public Monster data."
---

# Monster Jobs, Salaries & Company Careers Extractor

Search Monster job postings by keyword and location, pull every open role at a company, or fetch full job details with salary, remote status, skills, benefits, provider and apply links.

- Actor: https://apify.com/crawlyth-forge/monster-jobs-search-and-company-scraper (ID `crawlyth-forge~monster-jobs-search-and-company-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/monster-jobs-salaries-and-company-careers-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Monster jobs, salaries scraper
- a repeatable export of public Monster data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `company`: Company
- `location`: Location
- `salaryMin`: Salary Min
- `salaryMax`: Salary Max
- `salaryCurrency`: Salary Currency
- `workplaceType`: Workplace Type
- `datePosted`: Date Posted
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to scrape. Search needs a keyword; Company jobs needs a company name and a keyword; Search URLs and Job details accept pasted Monster links. |
| `searchQuery` | string | no | software engineer | Job title, skill or keyword. Used by the search and company-jobs modes. |
| `location` | string | no |  | City, state or ZIP code, e.g. Austin, TX. Leave empty for nationwide results. |
| `companyName` | string | no |  | Employer name filter, e.g. Google. Required in company-jobs mode and optional in search mode. |
| `searchUrls` | array | no | [] | One or more monster.com search result URLs. Job-detail URLs in this list are handled as details. |
| `jobUrls` | array | no | [] | Job detail links or UUIDs, e.g. `https://www.monster.com/job-openings/...--.` |
| `maxItems` | integer | no | 3 | Maximum number of job records to save. Monster's HTML search is walked page by page until this limit is reached. |
| `employmentTypes` | array | no | [] | Keep these employment types. Leave empty for all types. |
| `workplaceType` | string | no | any | Filter by remote, on-site or hybrid work when Monster publishes it. |
| `datePosted` | string | no | any | Keep jobs posted within this window. |
| `salaryMin` | integer | no | 0 | Keep jobs whose published salary reaches at least this amount. Jobs with no salary are excluded when this is set. |
| `salaryMax` | integer | no | 0 | Keep jobs whose published salary starts at or below this amount. Jobs with no salary are excluded when this is set. |
| `onlyWithSalary` | boolean | no | false | Drop listings where Monster publishes no numeric salary. |
| `radiusMiles` | string | no | 30 | Radius around the location. Monster's HTML search covers 30 miles; 5 and 10 are enforced by the actor, values above 30 are capped by the source. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 3, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~monster-jobs-search-and-company-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~monster-jobs-search-and-company-scraper/runs" \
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
