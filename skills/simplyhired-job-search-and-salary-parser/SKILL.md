---
name: simplyhired-job-search-and-salary-parser
description: "Search SimplyHired in 23 countries by keyword, location, pay, job type, remote work and skills — with parsed salaries, full descriptions, coordinates and company details for every job. Output fields: title, company, salary, salaryMin, salaryMax and more, as JSON rows. Use it for requests like \"SimplyHired job search\", or a CSV/JSON export of public SimplyHired data."
---

# SimplyHired Job Search & Salary Parser

Search SimplyHired in 23 countries by keyword, location, pay, job type, remote work and skills — with parsed salaries, full descriptions, coordinates and company details for every job.

- Actor: https://apify.com/dataspryva/simplyhired-job-search-and-salary-parser (ID `dataspryva~simplyhired-job-search-and-salary-parser`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/simplyhired-job-search-and-salary-parser/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Stop copying job salaries by hand](https://www.youtube.com/shorts/2DgY4KaZdxE)

## When to use

Use this skill when the user wants:

- SimplyHired job search
- a repeatable export of public SimplyHired data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `company`: Company
- `location`: Location
- `salary`: Salary
- `salaryMin`: Salary Min
- `salaryMax`: Salary Max
- `salaryCurrency`: Salary Currency
- `employmentType`: Employment Type
- `remoteType`: Remote Type
- `datePosted`: Date Posted
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: search jobs on SimplyHired, or scrape specific SimplyHired URLs you already have. |
| `searchQueries` | array | no | [] | One or more job titles, skills, or keywords. Each entry runs as its own search, e.g. `registered nurse` or `python developer, remote`. Ignored when Search URLs are provided. |
| `searchUrls` | array | no | [] | Full SimplyHired search URLs, including any filters and a country domain (e.g. `https://www.simplyhired.co.uk/search?q=nurse&l=London`). |
| `jobUrls` | array | no | [] | SimplyHired job URLs (`https://www.simplyhired.com/job/...`) or search URLs to scrape directly. Job IDs may also be pasted on their own. |
| `location` | string | no |  | City, state, ZIP code, or `remote`. Leave empty to search nationwide (mode=search). |
| `country` | string | no | united-states | Which SimplyHired site to search (mode=search). Choose the country that matches your location. |
| `radius` | string | no |  | Distance around the location (mode=search). Only applies when a location is set. |
| `sortBy` | string | no | relevance | Order of the search results (mode=search). |
| `datePosted` | string | no |  | Only include jobs added within this window (mode=search). |
| `employmentType` | string | no |  | Filter by employment type (mode=search). |
| `minSalary` | integer | no | 0 | Only jobs with pay at or above this amount, in the local currency of the selected country (e.g. 100000 = $100,000 a year on the US site). Leave 0 for no filter. |
| `remoteType` | string | no |  | Filter by remote work arrangement (mode=search). |
| `developerSkill` | string | no |  | Only jobs tagged with this software skill (mode=search). Applies mainly to tech roles; combine several skills with Developer skills below. |
| `developerSkills` | array | no | [] | Additional software skills to require together with the Developer skill above (mode=search). Use skill names such as `Python`, `SQL`, `React` (or their codes). |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "software engineer"
  ],
  "location": "New York",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~simplyhired-job-search-and-salary-parser/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~simplyhired-job-search-and-salary-parser/runs" \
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
