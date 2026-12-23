---
name: handshake-campus-jobs-and-employer-showcase-extractor
description: "Scrape public Handshake jobs by keyword, role, city or URL, plus 40,000+ employer profiles with industry, size, website and reviews. Structured pay, locations, dates and full descriptions. No login. Output fields: title, company, location, salary, postedDate and more, as JSON rows. Use it for requests like \"Handshake campus jobs scraper\", or a CSV/JSON export of public Handshake data."
---

# Handshake Campus Jobs & Employer Showcase Extractor

Scrape public Handshake jobs by keyword, role, city or URL, plus 40,000+ employer profiles with industry, size, website and reviews. Structured pay, locations, dates and full descriptions. No login.

- Actor: https://apify.com/dataspryva/handshake-campus-jobs-and-employer-showcase (ID `dataspryva~handshake-campus-jobs-and-employer-showcase`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/handshake-campus-jobs-and-employer-showcase-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Build a campus salary sheet you can trust](https://www.youtube.com/shorts/P8pIw6mEL2I)

## When to use

Use this skill when the user wants:

- Handshake campus jobs scraper
- a repeatable export of public Handshake data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `company`: Company
- `location`: Location
- `employmentType`: Employment Type
- `salary`: Salary
- `postedDate`: Posted Date
- `jobUrl`: Job Url

All 13 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchJobs | What to scrape. |
| `searchQuery` | string | no |  | Words matched against job titles and descriptions (mode=searchJobs/bySearchUrls). Leave empty to browse. |
| `jobRole` | string | no | any | Handshake role category used for discovery (mode=searchJobs/bySearchUrls). |
| `internshipRole` | string | no | any | Internship role category from the public /internships/ pages (implies internshipsOnly; mode=searchJobs). |
| `location` | string | no | any | City with a published Handshake jobs page (mode=searchJobs/bySearchUrls). |
| `workplace` | string | no | any | Remote, hybrid or on-site filter. |
| `employmentType` | string | no | any | Full-time or part-time filter. |
| `internshipsOnly` | boolean | no | false | Keep jobs whose title or description mentions an internship or co-op. |
| `postedWithinDays` | integer | no |  | Keep jobs posted in the last N days (1-365). Leave empty for any date. |
| `companyFilter` | string | no |  | Keep jobs whose employer name contains this text. |
| `minSalary` | integer | no |  | Keep jobs whose published maximum pay is at least this amount. Compare with the pay period selected below. |
| `salaryPeriod` | string | no | any | Restrict to jobs with pay published per year, month or hour. |
| `jobIds` | array | no | [] | Handshake numeric job IDs (mode=byJobUrls). |
| `jobUrls` | array | no | [] | Public Handshake job or share-preview URLs (mode=byJobUrls). |

10 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "jobRole": "software-engineering",
  "includeDescriptions": false,
  "maxItems": 25,
  "maxEmployers": 1,
  "maxReviewsPerEmployer": 1,
  "mode": "searchJobs",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~handshake-campus-jobs-and-employer-showcase/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~handshake-campus-jobs-and-employer-showcase/runs" \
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
